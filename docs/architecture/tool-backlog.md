# 工具生态待办

本文档记录 SDK 之上的工具生态待办事项。工具层必须依赖 SDK，不得复制 UDBX 底层解析逻辑。

## `udbx-copilot`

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

第一阶段范围：

- 打开 UDBX 文件。
- 检查必需系统表是否存在。
- 调用 SDK 列出数据集、字段、对象数和空间元信息。
- 对照 `udbx4spec` 当前 DatasetKind / FieldType / stable T3 规则输出 pass / warn / fail。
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

## converter

目标：提供明确边界的转换工具，用于把 SDK 已支持的数据集导出到常见中间格式或从中间格式导入 UDBX。

第一阶段范围：

- 只支持 SDK 当前最小合规基线内的数据集：2D/3D vector、tabular、Text 最小结构、CAD 最小 GeoHeader。
- 优先实现只读导出，不覆盖输入文件。
- 输出格式优先选择 GeoJSON / JSON Lines / CSV 这类开发者可检查格式。
- 每次写操作必须写入新路径，并给出清晰覆盖策略。

暂不纳入：

- 复杂 CAD 编辑。
- 复杂 Text 样式完整保真。
- Network / Model 转换。
- 坐标投影转换。

边界：

- converter 通过 SDK 读写 UDBX。
- converter 不实现私有格式解析分支。
- 如果目标格式需要表达 SDK 尚未公开的能力，应先扩展 `udbx4spec` 和 SDK。

## 工具生态实施顺序

1. 先稳定 `udbx4go-viewer`，把已存在工具从原型变成可验证只读查看器。
2. 再稳定 `udbx-copilot`，补齐 planner 不可用时的 inspect-first 降级路径和缓存策略。
3. 然后设计 validator，优先做只读合规报告，作为 SDK 发布和用户文件诊断工具。
4. 最后设计 converter，先做安全只读导出，再考虑受控写入。

统一验收门禁：

- 工具必须有独立 README。
- 工具必须声明依赖 SDK 版本和支持范围。
- 工具必须有本地测试命令。
- 默认只读；任何写操作都必须显式指定输出路径。
- 不得复制 SDK 内部解析逻辑。
