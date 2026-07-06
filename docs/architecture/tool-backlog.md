# 工具生态待办

本文档记录 SDK 之上的工具生态待办事项。工具层必须依赖 SDK，不得复制 UDBX 底层解析逻辑。

## `udbx-copilot`

仓库状态：`udbx-copilot` 已作为独立仓库 `https://github.com/udbx4x/udbx-copilot` 管理。根 `udbx4x` 仓库只维护工具生态边界和路线图，不直接跟踪 CLI 源码。

M5 状态：inspect-first fallback、远程 planner 缺 key 非零退出、summary cache 文档和 CI 已完成。后续工作进入真实任务验证、发布节奏和更完整的 planner 能力建设。

### 远程 planner 不可用时的降级模式

目标：当 planner 模型不可用时，提供 inspect-first 的明确降级路径。

背景：

- 当前 `ask` 流程依赖 `PlanGenerator -> plan JSON -> validatePlan() -> executor`。
- 当 API key 缺失、网络不可用或服务端错误时，用户仍应能检查客户文件。
- 降级模式不应伪装成成功问答，应明确失败原因并引导用户使用非 LLM 流程。

验收标准：

- `ask` 在缺失 API key 时返回清晰错误。
- 错误信息建议使用 `inspect <file.udbx>`。
- 远程规划失败时进程返回非零退出码。
- 本地 heuristic 模式不依赖网络。
- 文档说明 `inspect`、`list_fields`、bounded preview 等替代路径。

### 持久摘要缓存或轻量索引

目标：为频繁打开的大文件提供更稳定的重复检查体验。

背景：

- v1 可先使用会话级缓存。
- 大文件或重复打开场景可能需要持久摘要缓存。

验收标准：

- 缓存必须包含文件变更检测。
- 缓存失效规则清晰。
- 不缓存私有敏感字段值，除非用户明确允许。
- 性能收益通过真实样本验证。

## `udbx4go-viewer`

### 当前技术栈文档化

目标：以 `cmd/udbx4go-viewer` 中的 Wails v2 + React/TypeScript 实现为准，清理与当前实现冲突的历史方案文档。

状态：已完成。早期 viewer 长期方案文档已删除，当前 viewer 文档入口为 `udbx4go/cmd/udbx4go-viewer/README.md`。

验收标准：

- `udbx4go/cmd/udbx4go-viewer/README.md` 描述当前实现。
- 不再保留与当前实现冲突的长期方案文档。
- `udbx4go/AGENTS.md` 指向当前 viewer 文档。

### Viewer 功能稳定化

目标：把 viewer 从可运行原型推进到可验证工具。

M5 状态：后端已覆盖 `data/SampleData.udbx` 打开、数据集列表、分页读取、关闭文件和错误状态；前端仍缺自动化 UI 测试，当前按 README 手工脚本验收。

验收标准：

- 能打开 `.udbx` 文件。
- 能列出数据集。
- 能分页展示记录。
- 能显示加载状态和错误。
- 能在关闭或切换文件时释放资源。

建议优先级：

1. 以 `data/SampleData.udbx` 建立只读打开、数据集列表和分页读取的后端测试。
2. 补齐前端状态测试或轻量端到端手工脚本，覆盖打开文件、选择数据集、翻页、关闭文件、打开损坏文件失败。
3. 明确 viewer 当前只读，不提供编辑、保存、转换或投影变换。

边界：

- viewer 只消费 `udbx4go` 公开 API。
- viewer 不直接读取 SQLite 系统表，不直接解析 GAIA、GeoText 或 CAD BLOB。
- viewer 需要的新能力必须先进入 `udbx4go` 或 `udbx4spec`。

## validator

目标：提供只读的 UDBX 合规验证工具，输出机器可读和人类可读报告。

M6 状态：`udbx4go/cmd/udbx-validator` 已实现最小只读 CLI，支持 JSON / Markdown 报告、exit code `0` / `1` / `2` 和 `data/SampleData.udbx` smoke test。后续重点是扩展更多检查项、接入发布门禁和报告稳定性测试。

v1 输入输出契约：

- 输入：本地 `.udbx` 文件路径。
- 输出：JSON report 和 Markdown report。
- Exit code `0`：完成验证且没有 fail。
- Exit code `1`：完成验证但存在 validation fail。
- Exit code `2`：CLI 参数错误、文件不可读、无法打开文件或运行环境错误。

v1 报告结构：

- `file`：输入路径、真实路径、文件大小、mtime、可选 sha256。
- `summary`：数据集数量、对象总数、pass / warn / fail 计数。
- `checks[]`：每条检查的 `id`、`level`、`status`、`message`、`dataset`、`evidence`。
- `unsupported[]`：当前 SDK 或 `udbx4spec` 最小基线外的能力，必须以 warning 呈现，不得伪装成通过。
- Markdown report 必须与 JSON report 使用同一检查结果生成。

v1 检查项：

- 打开 UDBX 文件。
- 可列出数据集。
- `DatasetKind` 属于 `udbx4spec` 当前最小基线；基线外类型输出 unsupported warning。
- `FieldType` 属于 `udbx4spec` 当前字段集合；未知字段类型输出 fail。
- 对象数可读取。
- 空间数据集有几何列，或存在由 SDK 解释后的 `SmIndexKey` / 空间元信息证据。
- Text / CAD 按最小基线验证：Text 关注 GeoText 最小结构，CAD 关注最小 GeoHeader。
- 对照 `udbx4spec` 当前 stable T3 规则输出 pass / warn / fail。
- 输出 JSON 和 Markdown 报告。

暂不纳入：

- 自动修复文件。
- 深度空间拓扑校验。
- 投影合法性判定。
- Network / Model 等未进入最小合规基线的复杂数据集验证。

边界：

- validator 必须基于 SDK 和 `udbx4spec` 合规资产。
- validator 不复制 SQLite 系统表解析、GAIA 编解码或字段映射。
- SDK 缺失的验证能力应先补 SDK，再由 validator 调用。
- v1 优先基于 `udbx4go` 实现 CLI，服务跨平台命令行和后续桌面工具集成。
- 若检查项需要 SDK 尚未公开的系统表信息，先在 `udbx4go` 增加只读诊断 API；validator 不直接查询系统表。
- validator 不修复、不写回、不生成补丁文件。

## converter

目标：提供明确边界的转换工具，用于把 SDK 已支持的数据集导出到常见中间格式或从中间格式导入 UDBX。

M6 状态：`udbx4go/cmd/udbx-converter` 已实现最小 inventory JSON 只读导出，覆盖 `--output`、`--overwrite`、已有输出拒绝和临时文件写入后 rename。后续按 CSV、GeoJSON / JSON Lines 顺序扩展。

v1 范围：

- UDBX -> dataset inventory JSON。
- UDBX tabular -> CSV。
- UDBX vector -> GeoJSON 或 JSON Lines。
- UDBX Text / CAD -> JSON Lines with SDK geometry model。
- 只支持 SDK 当前最小合规基线内的数据集：2D/3D vector、tabular、Text 最小结构、CAD 最小 GeoHeader。
- 优先实现只读导出，不覆盖输入文件。
- 输出格式必须是开发者可检查格式，避免产生不可解释的二进制中间产物。

写操作安全规则：

- 必须显式传入 `--output`。
- 默认不覆盖已有输出。
- 覆盖已有输出必须显式使用 `--overwrite`。
- 失败不得修改输入 UDBX。
- 日志必须说明导出数据集、行数和跳过原因。
- 输出目录不存在时可以创建目录，但必须在日志中说明。
- 写入临时文件后原子替换目标文件；若平台不支持原子替换，必须保留失败清理逻辑。

暂不纳入：

- 复杂 CAD 编辑。
- 复杂 Text 样式完整保真。
- Network / Model 转换。
- 坐标投影转换。
- 写回原 UDBX 文件。

边界：

- converter 通过 SDK 读写 UDBX。
- converter 不实现私有格式解析分支。
- 如果目标格式需要表达 SDK 尚未公开的能力，应先扩展 `udbx4spec` 和 SDK。
- converter 不绕过 SDK 读取系统表、字段映射、GAIA、GeoText 或 CAD BLOB。

## 工具生态实施顺序

1. 已稳定 `udbx4go-viewer` 后端只读基线；下一步补前端自动化测试。
2. 已稳定 `udbx-copilot` inspect-first 降级路径、缓存说明和独立仓库 CI。
3. 已实现 validator 最小只读 CLI；下一步扩展检查项并纳入发布门禁。
4. 已实现 converter inventory JSON 只读导出；下一步扩展 CSV、GeoJSON / JSON Lines。

统一验收门禁：

- 工具必须有独立 README。
- 工具必须声明依赖 SDK 版本和支持范围。
- 工具必须有本地测试命令。
- 默认只读；任何写操作都必须显式指定输出路径。
- 不得复制 SDK 内部解析逻辑。
