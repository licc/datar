# DataR 技能开发规范

> **版本**: 1.0.0 | **最后更新**: 2026-06-03  
> **适用范围**: 所有 DataR 技能开发者—编写可安装、可执行的 `run.py` 技能脚本

---

## 1. 概述

### 1.1 技能是什么

技能是 DataR 的核心数据处理单元。每个技能是一个独立的 Python 脚本（`run.py`），继承 `SkillProcessor` 基类，定义输入约束、处理逻辑和输出格式，由引擎统一调度执行。

### 1.2 技能生命周期

```
用户选择技能 → 拖入文件 → 配置参数 → 校验(validate) → 执行(process) → 展示结果
                                    ↓ 失败                ↓ yield Progress
                              提示错误信息              实时进度推送
```

### 1.3 两大接口契约

| 契约方 | 接口 | 说明 |
|--------|------|------|
| **技能 ↔ 引擎** | `SkillProcessor` 基类 | `validate()` / `process()` |
| **技能 ↔ 前端** | `InputSchema` + `OutputSchema` + `OutputType` | 决定 UI 形态 |

---

## 2. 目录结构

### 2.1 技能目录

```
skills/{skill_id}/
├── run.py              # 技能入口（必需）
├── skill.json          # 技能元信息（v2，推荐）
└── requirements.txt    # Python 依赖（v1 兼容，引擎自动安装）
```

- `skill_id` = 目录名 = 技能唯一标识（如 `csv_diff`）
- 安装时整个目录被复制到 `~/.datar/skills/{skill_id}/`

### 2.2 skill.json（v2 元信息）

推荐使用 `skill.json` 替代纯 `requirements.txt`，统一声明依赖：

```json
{
  "id": "csv_diff",
  "name": "CSV 差异对比",
  "version": "1.0.0",
  "description": "对比两个 CSV 文件的差异",
  "author": "DataR",
  "dependencies": {
    "python": ["pandas>=2.0", "openpyxl>=3.1"]
  }
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | string | ✅ | 唯一标识 |
| `name` | string | ✅ | 显示名称 |
| `version` | string | ✅ | 语义化版本 |
| `description` | string | ✅ | 一句话描述 |
| `author` | string | ✅ | 作者 |
| `dependencies` | object | 否 | 依赖声明 |
| `dependencies.python` | string[] | 否 | Python 包名 + 版本约束 |

> **v1 兼容**: 引擎优先读取 `skill.json`，不存在时回退读取 `requirements.txt`（每行一个包名，无版本约束）。

### 2.3 安装来源

| 来源 | 目录 | 说明 |
|------|------|------|
| 技能市场下载 | `~/.datar/skills/{skill_id}/` | 用户安装，可删除 |
| 应用捆绑 | `{app}/Contents/Resources/skills/{skill_id}/` | 预装，只读 |

引擎扫描顺序：用户目录 > 捆绑目录（同名技能用户优先）。

---

## 3. SkillProcessor 基类

```python
from py_engine.base import SkillProcessor, Progress, Result, InputSchema, OutputSchema

class MySkill(SkillProcessor):
    # ── 元信息 ──
    name: str = "技能显示名称"
    description: str = "技能功能描述"
    version: str = "1.0.0"
    icon: str = "⚡"          # emoji，显示在技能列表

    # ── Schema ──
    input_schema: InputSchema = InputSchema(...)
    output_schema: OutputSchema = OutputSchema(...)

    # ── 方法 ──
    def validate(self, files: dict[str, Path], params: dict) -> tuple[bool, str]:
        ...

    def process(self, files: dict[str, Path], params: dict) -> Generator[Progress, None, Result]:
        ...
```

### 3.1 元信息字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | str | ✅ | 技能显示名称（中文） |
| `description` | str | ✅ | 功能描述（一句话） |
| `version` | str | 否 | 版本号，默认 `"1.0.0"` |
| `icon` | str | 否 | emoji 图标，默认 `"⚡"` |

---

## 4. InputSchema（输入声明）

定义技能的输入界面，直接决定前端渲染的表单结构。

### 4.1 字段说明

```python
@dataclass
class InputSchema:
    input_mode: str                    # "single" | "pair" | "multiple"
    files: list[FileField]             # 文件输入字段
    params: list[ParamField]           # 参数输入字段
```

### 4.2 input_mode（输入模式）

| 值 | 说明 | 前端 UI | 使用场景 |
|-----|------|---------|----------|
| `"single"` | 单个文件输入 | 1 个文件拖放框 | 分组汇总、列求和、文件拆分 |
| `"pair"` | 两个文件对比 | 2 个文件拖放框 | CSV 对比、JSON 对比、文本对比 |
| `"multiple"` | 多文件/目录 | 1 个目录拖放框 + 文件名匹配 | 批量 CSV 汇总 |

### 4.3 FileField（文件字段）

```python
{
    "name": "source",          # 参数名（process 中通过 files["source"] 获取）
    "label": "源文件 (基准)",    # 前端显示标签
    "accept": ".csv,.tsv"      # 接受的文件扩展名（逗号分隔），空字符串表示接受目录
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | str | ✅ | 参数名，process() 中 `files[name]` 获取 |
| `label` | str | ✅ | 前端显示标签 |
| `accept` | str | 否 | 接受的文件扩展名，如 `".csv,.tsv"`，空 `""` 表示目录 |

### 4.4 ParamField（参数字段）

```python
{
    "name": "key_column",             # 参数名（process 中通过 params["key_column"] 获取）
    "label": "主键列名",               # 前端显示标签
    "type": "columns",                # 类型
    "sourceField": "source",          # 关联的文件字段名（columns 类型必需）
    "default": "",                    # 默认值
    "options": ["utf-8", "gbk"],      # select 类型的选项
}
```

#### 支持的类型

| type | 说明 | 前端渲染 | 额外字段 |
|------|------|----------|----------|
| `"string"` | 文本输入 | `<input type="text">` | `default` |
| `"number"` | 数字输入 | `<input type="number">` | `default`, `min`, `max` |
| `"select"` | 下拉选择 | `<select>` | `options`, `default` |
| `"columns"` | 列名选择（勾选） | 读取文件列名，渲染复选框 | `sourceField`（关联哪个文件字段） |
| `"boolean"` | 开关 | `<input type="checkbox">` | `default` |

> **`columns` 类型特殊行为**: 前端读取 `sourceField` 关联文件的列名，渲染为多选复选框。选中的值以逗号分隔字符串传给 `params`。

### 4.5 完整示例

**单文件 + 列名选择（csv_group_sum）:**
```python
input_schema = InputSchema(
    input_mode="multiple",
    files=[
        {"name": "directory", "label": "CSV 目录", "accept": ""},
    ],
    params=[
        {"name": "sum_columns", "label": "求和列名", "type": "columns", "sourceField": "directory"},
        {"name": "group_columns", "label": "分组列名", "type": "columns", "sourceField": "directory"},
        {"name": "encoding", "label": "文件编码", "type": "select", "options": ["utf-8", "gbk", "gb18030"], "default": "utf-8"},
        {"name": "decimal", "label": "小数位数", "type": "number", "min": 0, "max": 10, "default": 3},
    ],
)
```

**双文件对比 + 列名选择（csv_diff）:**
```python
input_schema = InputSchema(
    input_mode="pair",
    files=[
        {"name": "source", "label": "源文件 (基准)", "accept": ".csv,.tsv"},
        {"name": "target", "label": "目标文件 (对比)", "accept": ".csv,.tsv"},
    ],
    params=[
        {"name": "key_column", "label": "主键列名", "type": "columns", "sourceField": "source"},
        {"name": "delimiter", "label": "分隔符", "type": "select", "options": [",", "\\t", "|"], "default": ","},
        {"name": "encoding", "label": "文件编码", "type": "select", "options": ["utf-8", "gbk"], "default": "utf-8"},
    ],
)
```

---

## 5. OutputSchema（输出声明）

```python
output_schema = OutputSchema(files=["diff_report.xlsx"])
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `files` | list[str] | 预期输出的文件名列表（信息性，不影响实际输出） |

> **注意**: `outputSchema.files` 目前主要用于声明预期输出，实际输出由 `Result.output_files` 决定。前端根据 `OutputType` 决定渲染方式。

---

## 6. OutputType（输出类型）

**这是技能与前端最重要的数据契约**。`Result.summary` 中必须包含 `output_type` 字段。

### 6.1 类型定义

```python
class OutputType:
    TABLE = "table"           # CSV 表格 → 前端渲染为 <table>
    METRIC = "metric"         # 指标卡片 → 前端渲染为统计卡片
    FILE_LIST = "file_list"   # 多文件列表 → 逐一渲染表格
    TEXT = "text"             # 文本输出 → 前端渲染为 <pre>
    DIFF = "diff"             # 对比结果 → 前端渲染为差异视图
```

### 6.2 各类型 summary 规范

#### TABLE — 数据表格
```python
summary={
    "output_type": "table",
    "title": "对比结果",
    "stats": {                         # 可选：显示为统计徽章
        "总行数": 10000,
        "差异行数": 23,
    },
}
# 前端从 output_files 读取 CSV/XLSX 渲染为表格
```

#### METRIC — 指标卡片
```python
summary={
    "output_type": "metric",
    "title": "JSON 差异对比完成",
    "metrics": {                       # 必填：显示为指标卡片
        "新增": 5,
        "删除": 3,
        "变更": 12,
        "相同": 980,
    },
    "stats": {                         # 可选：附加统计
        "总键数": 1000,
    },
}
```

#### FILE_LIST — 多文件列表
```python
summary={
    "output_type": "file_list",
    "title": "拆分完成",
    "stats": {
        "拆分文件数": 10,
    },
}
# 前端遍历 output_files，每个文件独立渲染为表格
```

#### TEXT — 纯文本
```python
summary={
    "output_type": "text",
    "title": "文本对比结果",
    "text": "第 3 行: 'hello' → 'world'\n第 7 行: 新增内容",
}
```

#### DIFF — 差异视图
```python
summary={
    "output_type": "diff",
    "title": "文本差异",
    "text": "--- 源文件\n+++ 目标文件\n@@ -1,3 +1,4 @@\n...",
}
```

### 6.3 当前技能使用情况

| 技能 | OutputType | 说明 |
|------|------------|------|
| `csv_diff` | `table` | Excel 差异报告 |
| `csv_group_sum` | `table` | 分组汇总 CSV |
| `csv_sum` | `table` | 单文件求和 CSV |
| `csv_split` | `file_list` | 拆分多个文件 |
| `excel_reconcile` | `table` | Excel 表格对比 |
| `json_diff` | `metric` | JSON 差异指标 |
| `text_diff` | `file_list` | 文本差异报告 |

---

## 7. Progress（进度推送）

### 7.1 数据结构

```python
@dataclass
class Progress:
    percent: float        # 0-100，当前进度百分比
    message: str          # 进度描述文字
    stage: str            # "loading" | "processing" | "writing" | "done"
```

### 7.2 Stage 语义

| Stage | 说明 | 典型消息 | percent 范围 |
|-------|------|----------|-------------|
| `"loading"` | 加载文件/初始化 | "读取源文件建立索引..." | 0-25 |
| `"processing"` | 核心数据处理 | "对比中: 5000/10000" | 25-90 |
| `"writing"` | 写入输出文件 | "生成报告中..." | 90-98 |
| `"done"` | 处理完成 | "完成" | 100 |

### 7.3 实时推送

**Pro 模式**: 通过 Electron IPC `engine:progress` 实时推送
```typescript
api.onEngineProgress(({ percent, message, stage }) => {
  setProgress(percent)
  setStatusMessage(message)
})
```

**Dev 模式**: process() 完成后一次性返回 progress 数组

### 7.4 最佳实践

```python
def process(self, files, params):
    # 1. 加载阶段
    yield Progress(percent=0, message="读取源文件中...", stage="loading")
    source = load_file(files["source"])
    
    yield Progress(percent=25, message="读取目标文件中...", stage="loading")
    target = load_file(files["target"])
    
    # 2. 处理阶段 - 分块推进
    for i, chunk in enumerate(chunks):
        pct = 25 + 65 * (i / len(chunks))
        yield Progress(percent=pct, message=f"对比中: {i}/{len(chunks)}", stage="processing")
    
    # 3. 写入阶段
    yield Progress(percent=95, message="生成报告中...", stage="writing")
    save_output(result)
    
    # 4. 返回结果
    return Result(
        output_files=[out_path],
        summary={...},
    )
```

---

## 8. Result（返回结果）

### 8.1 数据结构

```python
@dataclass
class Result:
    output_files: list[Path] = []     # 输出文件路径列表
    summary: dict[str, Any] = {}       # 结果摘要（必须含 output_type）
    errors: list[str] = []             # 非致命错误列表
```

### 8.2 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `output_files` | list[Path] | 否 | 输出文件的绝对路径列表 |
| `summary` | dict | ✅ | 必须包含 `output_type`，其余字段按 OutputType 规范 |
| `errors` | list[str] | 否 | 非致命错误信息 |

### 8.3 致命错误处理

如果处理完全失败，**抛出异常**而非返回 errors：
```python
def process(self, files, params):
    if not files.get("source").exists():
        raise ValueError(f"源文件不存在: {files['source']}")
```

引擎捕获异常后标记会话为 `error`，前端显示错误信息。

---

## 9. validate() 方法

### 9.1 签名

```python
def validate(self, files: dict[str, Path], params: dict) -> tuple[bool, str]:
```

### 9.2 返回值

| 返回 | 说明 |
|------|------|
| `(True, "")` | 校验通过 |
| `(False, "错误原因")` | 校验失败，显示错误信息 |

### 9.3 校验内容建议

```python
def validate(self, files, params):
    # 1. 检查文件存在性
    for name, path in files.items():
        if not path.exists():
            return False, f"文件不存在: {path}"
        if path.stat().st_size == 0:
            return False, f"文件为空: {path}"

    # 2. 检查必填参数
    key = params.get("key_column", "").strip()
    if not key:
        return False, "请指定主键列名"

    # 3. 检查格式兼容性
    ext = files["source"].suffix.lower()
    if ext not in (".csv", ".tsv"):
        return False, f"不支持的文件格式: {ext}"

    return True, ""
```

---

## 10. 完整模板

以下是最小可运行技能模板：

```python
"""我的技能 — 简短描述"""
from pathlib import Path
from py_engine.base import SkillProcessor, Progress, Result, InputSchema, OutputSchema


class MySkill(SkillProcessor):
    name = "我的技能"
    description = "一句话描述这个技能做什么"
    version = "1.0.0"
    icon = "⚡"

    input_schema = InputSchema(
        input_mode="single",
        files=[
            {"name": "source", "label": "数据文件", "accept": ".csv,.tsv"},
        ],
        params=[
            {"name": "column", "label": "处理列", "type": "columns", "sourceField": "source"},
            {"name": "encoding", "label": "文件编码", "type": "select", "options": ["utf-8", "gbk"], "default": "utf-8"},
        ],
    )

    output_schema = OutputSchema(files=["output.csv"])

    def validate(self, files: dict[str, Path], params: dict) -> tuple[bool, str]:
        for name, path in files.items():
            if not path.exists():
                return False, f"文件不存在: {path}"
        return True, ""

    def process(self, files: dict[str, Path], params: dict):
        source = files["source"]
        column = params.get("column", "")
        encoding = params.get("encoding", "utf-8")

        # Phase 1: Load
        yield Progress(percent=0, message="加载文件中...", stage="loading")
        data = load_data(source, encoding)

        # Phase 2: Process
        yield Progress(percent=30, message="处理中...", stage="processing")
        result = process_data(data, column)

        # Phase 3: Write
        yield Progress(percent=90, message="写入结果...", stage="writing")
        out_path = Path(params.get("_output_dir", str(source.parent))) / "output.csv"
        save_result(result, out_path)

        yield Progress(percent=100, message="完成", stage="done")

        return Result(
            output_files=[out_path],
            summary={
                "output_type": "table",
                "title": "处理完成",
                "stats": {"总行数": len(data)},
            },
        )
```

---

## 11. 服务端发布规范

### 11.1 技能市场注册

在 `cloud_server.py` 的 `MARKETPLACE_SKILLS` 列表中注册：

```python
{
    "id": "my_skill",                    # 与目录名一致
    "name": "我的技能",                   # 显示名称
    "description": "功能描述",
    "version": "1.0.0",
    "category": "数据处理",               # 数据处理 | 文本处理 | 格式转换 | 对比校验
    "icon": "⚡",
    "tags": ["csv", "处理"],
    "inputMode": "single",               # single | pair | multiple
    "inputFiles": [
        {"name": "source", "label": "数据文件", "accept": ".csv,.tsv"},
    ],
    "params": [
        {"name": "column", "label": "处理列", "type": "columns", "sourceField": "source"},
    ],
}
```

### 11.2 安装包准备

```bash
# 打包技能为 zip
cd skills
zip -r ../deploy/packages/my_skill.zip my_skill/

# 部署到服务器
scp deploy/packages/my_skill.zip root@139.196.206.7:/data/datar/deploy/packages/
```

### 11.3 安装流程

```
客户端点击安装
  → GET /api/v1/marketplace/skills/{id}/install
  → 服务端返回: { skill, package(base64 zip), payload }
  → 客户端调用: engineCall('skills.create', { id, package, ... })
  → 引擎解压 zip 到 ~/.datar/skills/{id}/
  → 刷新技能列表
```

---

## 12. 注意事项

1. **文件编码自检测**: 不要假设文件一定是 UTF-8，使用多编码探测（utf-8 → gbk → gb18030）
2. **大文件支持**: 使用 `ChunkedReader` 分块读取，避免将整个文件加载到内存
3. **输出目录**: 引擎自动传入 `_output_dir` 参数，技能应将输出文件写入该目录
4. **工作空间**: 引擎自动为每个会话创建 `~/DataR/projects/{project}/{session_id}/` 工作目录
5. **异常处理**: 致命错误抛异常，非致命错误放入 `Result.errors`
6. **幂等性**: 同一会话多次执行应产生相同结果
7. **进度不阻塞**: `yield Progress` 频率不宜过高（建议每 1-5% 一次），避免消息风暴
