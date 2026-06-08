# DataR 插件系统设计规范

> **版本**: 2.1.0 | **最后更新**: 2026-06-08
> **适用范围**: 插件开发者、引擎开发者、前端 UI 开发者

---

## 1. 概述

### 1.1 插件是什么

插件是 DataR **对账流程的头和尾**——数据从哪来，结果到哪去。

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  插件（输入）  │ →  │  技能（处理）  │ →  │  插件（输出）  │
│              │     │              │     │              │
│ MySQL       │     │ CSV 差异对比  │     │ PDF 报告     │
│ FTP         │     │ 字段校验      │     │ 邮件发送     │
│ SQLite      │     │ 分组汇总      │     │ 写回数据库   │
└──────────────┘     └──────────────┘     └──────────────┘
    数据来源              对账逻辑              结果去向
```

### 1.2 插件 vs 技能

| | 插件 | 技能 |
|------|------|------|
| 作用域 | 输入/输出 | 处理 |
| 在哪管理 | 插件页面 | 技能页面 |
| 在哪使用 | **自动化流程编辑器** | 手动会话 + 自动化流程编辑器 |
| 用户心智 | 「我去插件取数据」「我把结果导出」 | 「我对比这两份数据」 |

### 1.3 插件类型

| 类型 | `type` | 做什么 | v1 |
|------|------|------|-----|
| **数据源插件** | `source` | 从外部获取数据，输出本地文件，作为流程输入 | ✅ |
| **通知插件** | `action` | 接收流程结果（差异统计），推送通知到外部系统 | ✅ |
| **输出插件** | `output` | 接收流程结果，生成报告/分发 | v2 |

---

## 2. 插件包结构

```
plugins/{plugin_id}/
├── manifest.json        # 插件元信息 & 连接配置 schema
├── loader.py            # 引擎侧入口
├── requirements.txt     # Python 依赖
└── icon.png             # 图标
```

### 2.1 manifest.json

```json
{
  "id": "mysql_connector",
  "type": "source",
  "name": "MySQL 连接器",
  "description": "连接本地或内网 MySQL 数据库，执行查询并导出为对账输入",
  "version": "1.0.0",
  "author": "DataR",
  "minAppVersion": "1.0.0",
  "dependencies": {
    "python": ["pymysql>=1.1"]
  },
  "configSchema": {
    "host":     { "type": "string",  "label": "主机地址", "default": "127.0.0.1" },
    "port":     { "type": "number",  "label": "端口",     "default": 3306 },
    "database": { "type": "string",  "label": "数据库名", "default": "" },
    "username": { "type": "string",  "label": "用户名",   "default": "root" },
    "password": { "type": "password","label": "密码",     "default": "" }
  }
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | string | ✅ | 唯一标识 |
| `type` | string | ✅ | `"source"` \| `"action"` \| `"output"` |
| `name` | string | ✅ | 显示名称 |
| `description` | string | ✅ | 一句话描述 |
| `version` | string | ✅ | 语义化版本 |
| `author` | string | ✅ | 作者 |
| `minAppVersion` | string | 否 | 最低 DataR 版本要求 |
| `configSchema` | object | source 必填 | 连接参数字段定义 |
| `dependencies` | object | 否 | Python 包依赖 |

### 2.2 configSchema 支持的字段类型

| type | 前端渲染 | 说明 |
|------|---------|------|
| `string` | `<input type="text">` | 文本输入 |
| `number` | `<input type="number">` | 数字输入 |
| `password` | `<input type="password">` | 密码输入（加密存储） |
| `select` | `<select>` | 下拉选择（需 `options` 字段） |

---

## 3. 引擎侧接口

### 3.1 loader.py

```python
def register() -> dict:
    """引擎加载时调用，返回能力注册表"""
    return {
        "type": "source",
        "actions": {
            "test": test_connection,
            "preview": preview_data,
            "execute": execute_query,
        }
    }

def test_connection(config: dict) -> dict:
    """测试连接，返回 { ok: bool, message?: string }"""

def preview_data(config: dict, query: str, limit: int = 100) -> dict:
    """预览数据，返回 { columns, rows, total_rows, truncated }"""

def execute_query(config: dict, query: str) -> dict:
    """执行查询，结果写入文件，返回 { local_path, filename, rows, columns, size_bytes }"""
```

### 3.2 接口约定

| 函数 | 说明 |
|------|------|
| `test_connection(config)` | 测试连接是否可用，用于「测试连接」按钮 |
| `preview_data(config, query, limit)` | 在编辑器中预览数据，默认 100 行 |
| `execute_query(config, query)` | 完整查询，返回本地文件路径 |

- `query` 对于 MySQL 是 SQL，对于 FTP 是文件路径
- `config` 是用户在插件页面保存的连接配置
- `execute_query` 必须返回 `local_path`，引擎接管后续传递

---

## 4. 插件页面

**定位：管理中心。不直接使用插件，使用在自动化里。**

```
页面结构:
  Tab [已安装] [市场(v2)]
  
  已安装 Tab:
    每个 source 插件卡片:
      - 名称、版本、描述
      - 连接配置列表（可展开）
        - 每条连接: 名称 + 状态 ●/○ + [测试] [删除]
        - [+ 添加连接] 按钮 → 弹出配置表单
      - [启用/禁用] [卸载]
  
  空状态:
    "暂无插件，从本地安装或在市场中浏览"
    [+ 从本地安装]
```

---

## 5. 插件生命周期

### 5.1 安装

```
点击 [+ 从本地安装]
  → 系统文件选择器（过滤器: *.datar-plugin）
  → 读取文件 → Base64
  → engineCall('plugins.install', { package })
  → 引擎: 解压 → pip install → register() → 注册到 ROUTES
  → 返回 { plugin } → 刷新列表
```

### 5.2 配置连接

```
点击 [+ 添加连接]
  → 弹出表单（由 configSchema 动态生成）
  → 填写 → [测试连接]
    → engineCall('plugins.config.test', { plugin_id, config })
    → ● 已连接 / ❌ 失败
  → [保存]
    → engineCall('plugins.config.create', { plugin_id, config })
```

### 5.3 卸载

```
点击 [卸载]
  → 确认弹窗
  → engineCall('plugins.uninstall', { plugin_id })
  → 已引用该插件的自动化任务提示「插件不可用」
```

---

## 6. 安全约束

1. 连接密码加密存储（AES）
2. source 插件禁止写入原始数据目录
3. 查询超时：preview 10s，execute 300s
4. 网络访问仅限内网地址段（默认 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16）
5. Python 依赖独立 venv，与引擎隔离

---

## 7. Action 通知插件

### 7.1 概述

Action 插件用于流程末尾——接收前一步结果，推送到外部系统。典型场景：钉钉通知、邮件发送、Webhook 回调。

### 7.2 manifest.json 示例（钉钉通知）

```json
{
  "id": "dingtalk_notify",
  "type": "action",
  "name": "钉钉通知",
  "description": "发送钉钉群机器人消息，支持 Markdown 格式",
  "version": "1.0.0",
  "author": "DataR",
  "connectionSchema": {
    "fields": [
      { "name": "webhook_url", "label": "Webhook 地址", "type": "string", "required": true },
      { "name": "secret", "label": "加签密钥", "type": "password", "required": false },
      { "name": "keyword", "label": "自定义关键词", "type": "string", "required": false, "default": "对账" }
    ]
  },
  "dependencies": { "python": ["requests>=2.28"] }
}
```

### 7.3 loader.py 契约

```python
def execute(config: dict, query: str = "", **extra: Any) -> dict:
    """extra 包含 prev_summary, prev_output_files, step_name"""
    return {"sent": True, "message": "发送成功"}

def test(config: dict) -> dict:
    """测试连接"""
    return {"ok": True, "message": "连接成功"}

def register() -> dict:
    return { "actions": { "execute": execute, "test": test } }
```

### 7.4 管道集成

- 引擎自动传递 `prev_summary`（差异统计）和 `prev_output_files`
- Action 插件不产生新输出文件，透传前一步输出
- 画板左侧「📢 通知」分区拖入使用

### 7.5 前端 UI

- 插件页面：「通知配置」区域，添加/编辑/测试 webhook 连接
- 流程画板：右侧「🔌 插件」tab → 「📢 通知」分区，可拖拽

---

## 8. v1 → v2

| 版本 | 内容 |
|------|------|
| **v1** | source 插件框架 + action 通知插件 + MySQL + FTP + 连接配置管理 |
| **v2** | output 插件（PDF 报告、邮件发送）+ 插件市场 |

---

**最后更新**: 2026-06-05

---

## 9. 插件市场（v1）

### 8.1 云端接口

插件市场由云端服务 (`cloud_server.py`) 提供，与技能市场共用同一个服务。

| 接口 | 方法 | 说明 |
|------|------|------|
| `GET /api/v1/marketplace/plugins` | GET | 列出可安装插件，支持 `?category=source` 过滤 |
| `GET /api/v1/marketplace/plugins/:id` | GET | 获取单个插件详情 |
| `POST /api/v1/marketplace/plugins/:id/install` | POST | 返回插件包 (Base64 zip)，由前端转发给引擎安装 |

### 8.2 MarketplacePlugin 类型

```typescript
interface MarketplacePlugin {
  id: string              // 唯一标识，如 "ftp_source"
  name: string            // 显示名称
  description: string     // 一句话描述
  version: string         // 语义化版本
  author: string          // 作者
  category: string        // "source" | "output"
  icon: string            // 图标标识
  downloads: number       // 下载量
  rating: number          // 评分 (0-5)
  sizeBytes: number       // 包大小
  minAppVersion: string   // 最低 DataR 版本要求
  updatedAt: string       // 最后更新时间
}
```

### 8.3 安装流程

```
用户点 [安装] → 前端调 engineCall('marketplace.plugins.install', { plugin_id })
  → 引擎调云端 POST /api/v1/marketplace/plugins/:id/install
  → 云端返回 { package (Base64 zip), deps: ["pymysql>=1.1"] }
  → 引擎调 deps.check → deps.install 安装缺失依赖
  → 引擎调 plugins.install 解包注册
  → 返回 { plugin, action, deps_installed }
  → 前端刷新列表，显示「安装成功」
```

### 8.4 前端组件

```
PluginsPage → MarketplaceTab
├── SearchBar
├── CategoryFilter     # "全部" / "数据源" / "输出"
├── PluginCard[]
│   ├── Icon + Name + Version
│   ├── Description
│   ├── Stats: ↓下载量 · ★评分
│   └── ActionButton   # [安装] / [已安装 ✓]
└── Pagination
```

已安装的插件在市场中标记「已安装 ✓」，不可重复安装。版本更新时显示「更新」按钮。

---

## 10. 依赖管理

### 9.1 统一声明格式

插件和技能使用相同的依赖声明格式：

```json
{
  "dependencies": {
    "python": ["pymysql>=1.1", "paramiko>=3.4"]
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `dependencies` | object | 依赖声明（可选） |
| `dependencies.python` | string[] | Python 包名，支持 pip 兼容的版本约束 |

### 9.2 安装时自动处理

```
安装插件/技能:
  → 读取 manifest.json / skill.json 中的 dependencies.python
  → 调用 deps.check(packages) 检查哪些缺失
  → 缺失列表非空 → 调用 deps.install(packages) 安装
  → 安装失败 → 回滚，返回 { ok: false, deps_errors: [...] }
  → 安装成功 → 继续注册流程
```

### 9.3 引擎实现

```python
# py_engine/deps_manager.py

def check_deps(packages: list[str]) -> dict:
    """检查 Python 包是否已安装"""
    import importlib.metadata
    installed = []
    missing = []
    for pkg in packages:
        name = pkg.split(">=")[0].split("==")[0].split("<")[0].strip()
        try:
            version = importlib.metadata.version(name)
            installed.append(f"{name}=={version}")
        except importlib.metadata.PackageNotFoundError:
            missing.append(pkg)
    return {"installed": installed, "missing": missing}

def install_deps(packages: list[str], target: str = None, timeout: int = 120) -> dict:
    """安装缺失的 Python 依赖到引擎 venv"""
    import subprocess, sys
    installed = []
    errors = []
    skipped = []
    for pkg in packages:
        try:
            import importlib.metadata
            name = pkg.split(">=")[0].split("==")[0].strip()
            importlib.metadata.version(name)
            skipped.append(pkg)
        except importlib.metadata.PackageNotFoundError:
            try:
                result = subprocess.run(
                    [sys.executable, "-m", "pip", "install", pkg],
                    capture_output=True, text=True, timeout=timeout
                )
                if result.returncode == 0:
                    installed.append(pkg)
                else:
                    errors.append(f"{pkg}: {result.stderr.strip()}")
            except Exception as e:
                errors.append(f"{pkg}: {str(e)}")
    return {"installed": installed, "errors": errors, "skipped": skipped}

def list_deps() -> dict:
    """列出所有已安装包"""
    import importlib.metadata
    packages = {}
    for dist in importlib.metadata.distributions():
        packages[dist.metadata["Name"]] = dist.version
    return {"packages": packages}
```

### 9.4 安全约束

| 约束 | 说明 |
|------|------|
| 安装超时 | 单个包 120s，可通过 `timeout` 参数调整 |
| 网络限制 | 仅允许 pip 默认源（PyPI），不执行任意脚本 |
| 版本锁定 | 安装后记录精确版本号，用于问题追溯 |
| 回滚保护 | 任一包安装失败时停止，已安装包保留（不回滚） |
| 日志记录 | 每次安装记录包名、版本、耗时到引擎日志 |

### 9.5 前端反馈

前端安装进度应向用户展示：

```
安装中...
  ✅ pymysql==1.1.1 — 已安装（跳过）
  ⏳ paramiko>=3.4 — 安装中...
  ⏸ pyarrow>=12.0 — 等待中

完成！2 个包已就绪，0 个失败
```
