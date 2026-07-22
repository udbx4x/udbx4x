# 能力矩阵

本文档记录 `udbx4spec`、`udbx4j`、`udbx4ts`、`udbx4go` 和主要工具的能力状态。

状态含义：

- ✅ 已实现或已定义；运行时是否已测试以单元格和说明列为准。
- ⚠️ 部分实现、存在已知缺口或需要进一步验证。
- ❌ 尚未实现。
- N/A 不适用。

## 总体状态

| 能力 | `udbx4spec` | `udbx4j` | `udbx4ts` | `udbx4go` | 说明 |
|---|---|---|---|---|---|
| 跨语言命名规范 | ✅ | ✅ | ✅ | ✅ | 以 `udbx4spec/docs/01-naming-conventions.md` 为准 |
| GeoJSON-like 几何模型 | ✅ | ✅ | ✅ | ✅ | Java/TS/Go 可使用语言内原生适配 |
| `DatasetKind` | ✅ | ✅ | ✅ | ✅ | `tabular`、2D/3D 矢量、`text`、`cad` 的最小规范值已三端对齐 |
| `FieldType` 14 种 | ✅ | ✅ | ✅ | ✅ | 需持续同步 |
| 错误分类 | ✅ | ✅ | ✅ | ✅ | Go 报告显示错误体系完整 |
| 视口空间查询公共契约 | ✅ defined/tested | ⚠️ reference-only | ⚠️ reference-only | ✅ implemented/tested（SDK/packaged） | JSON Schema、TypeScript 与 Java 参考类型已对齐；Java/TypeScript SDK 运行时未实现；Go 已实现闭区间 MBR、`hasMore`、required ID、`rtree \| envelope_cache` 两种 SDK 成功策略和六种错误/capability 原因码；Viewer 私有 `bounded_sample` 不属于 SDK 成功结果 |
| 合规夹具 | ✅ | N/A | N/A | N/A | 已包含 Golden GAIA Bytes、Golden GeoText Bytes、`compliance.udbx`、manifest、三端 roundtrip 夹具和首批 T3 source-derived 夹具 |
| 跨语言 roundtrip | ✅ | ✅ | ✅ | ✅ | Java、TypeScript、Go 三端已接入同一合规矩阵；M4 六个有向读写组合已在 `udbx4spec/compliance/roundtrip-matrix.md` 明确记录 |

## DatasetKind 支持

| DatasetKind | 值 | `udbx4spec` | `udbx4j` | `udbx4ts` | `udbx4go` | 说明 |
|---|---:|---|---|---|---|---|
| `tabular` | 0 | ✅ | ✅ | ✅ | ✅ | 纯属性表 |
| `point` | 1 | ✅ | ✅ | ✅ | ✅ | 2D 点 |
| `line` | 3 | ✅ | ✅ | ✅ | ✅ | 2D 线 |
| `region` | 5 | ✅ | ✅ | ✅ | ✅ | 2D 面 |
| `text` | 7 | ✅ | ✅ | ✅ | ✅ | 三端已实现最小 GeoText 读写、`SmIndexKey` 写出与 `test_text` roundtrip；`SampleData.udbx` / `County_T` 异常字节已有 T3 夹具和三端真实样本验证；后续继续扩展真实样本文本样式兼容范围 |
| `pointZ` | 101 | ✅ | ✅ | ✅ | ✅ | 3D 点；`SampleData.udbx` 中 `SmSRID=0` 与 GAIA 3D header 共存已由 T3 metadata-json 和三端真实样本验证覆盖 |
| `lineZ` | 103 | ✅ | ✅ | ✅ | ✅ | 3D 线；`SampleData.udbx` 中 `SmSRID=0` 与 GAIA 3D header 共存已由 T3 metadata-json 和三端真实样本验证覆盖 |
| `regionZ` | 105 | ✅ | ✅ | ✅ | ✅ | 3D 面；`SampleData.udbx` 中 `SmSRID=0` 与 GAIA 3D header 共存已由 T3 metadata-json 和三端真实样本验证覆盖 |
| `cad` | 149 | ✅ | ✅ | ✅ | ✅ | 当前合规基线覆盖最小 GeoHeader：`GeoPoint`、`GeoLine`、`GeoRegion` |
| `network` | 4 | ⚠️ 已归档 | ❌ | ❌ | ❌ | 白皮书定义为二维网络数据集；当前仅作为真实样本观察证据，不属于最小合规基线 |
| `network3D` | 205 | ⚠️ 已归档 | ❌ | ❌ | ❌ | 白皮书定义为三维网络数据集；需与二维网络一并设计拓扑模型 |
| `model` | 203 | ⚠️ 已归档 | ❌ | ❌ | ❌ | 白皮书定义为三维模型数据集；需先补 `GeoModel3D` 二进制规范 |
| 模型资源表 | 204 | ⚠️ 已归档 | ❌ | ❌ | ❌ | 表 1 未列为顶层数据集类型；`SampleData.udbx` 中以 `modeldt_Texture` 出现，暂按模型子表证据处理 |

## FieldType 支持

| FieldType | 值 | SQLite 类型 | `udbx4j` | `udbx4ts` | `udbx4go` |
|---|---:|---|---|---|---|
| `boolean` | 1 | INTEGER | ✅ | ✅ | ✅ |
| `byte` | 2 | INTEGER | ✅ | ✅ | ✅ |
| `int16` | 3 | INTEGER | ✅ | ✅ | ✅ |
| `int32` | 4 | INTEGER | ✅ | ✅ | ✅ |
| `int64` | 5 | INTEGER | ✅ | ✅ | ✅ |
| `single` | 6 | REAL | ✅ | ✅ | ✅ |
| `double` | 7 | REAL | ✅ | ✅ | ✅ |
| `date` | 8 | TEXT | ✅ | ✅ | ✅ |
| `binary` | 9 | BLOB | ✅ | ✅ | ✅ |
| `geometry` | 10 | BLOB | ✅ | ✅ | ✅ |
| `char` | 11 | TEXT | ✅ | ✅ | ✅ |
| `time` | 16 | TEXT | ✅ | ✅ | ✅ |
| `ntext` | 127 | TEXT | ✅ | ✅ | ✅ |
| `text` | 128 | TEXT | ✅ | ✅ | ✅ |

## API 能力

| 能力 | `udbx4j` | `udbx4ts` | `udbx4go` | 说明 |
|---|---|---|---|---|
| 打开现有 UDBX | ✅ | ✅ | ✅ | `open` / `Open` |
| 创建 UDBX | ✅ | ✅ | ✅ | `create` / `Create` |
| 列出数据集 | ✅ | ✅ | ✅ | `listDatasets` / `ListDatasets` |
| 获取数据集 | ✅ | ✅ | ✅ | `getDataset` / `GetDataset` |
| 分页查询 | ✅ | ✅ | ✅ | 通过 QueryOptions 或等价结构 |
| 视口空间查询 | ⚠️ reference-only | ⚠️ reference-only | ✅ implemented/tested（SDK/packaged） | Go 覆盖 Point/Line/Region 与 Z 类型，macOS packaged 30 轮门禁通过；Text/CAD、投影转换和精确拓扑谓词后续实现 |
| 流式读取 | ✅ | ✅ | ⚠️ | Go 可考虑 iterator/channel 风格 |
| `count()` | ✅ | ✅ | ✅ | Go 由 BaseDataset 提供 |
| `insert()` | ✅ | ✅ | ✅ | 2D/3D 矢量、tabular、Text / GeoText 最小基线和 CAD 最小 GeoHeader 均已接入 |
| `insertMany()` | ✅ | ✅ | ✅ | 三端已覆盖批量写入；批量写必须保持事务语义 |
| `update()` | ✅ | ✅ | ✅ | 三端已支持最小合规基线更新；后续继续扩展复杂 CAD/Text 对象变更覆盖 |
| `delete()` | ✅ | ✅ | ✅ | 三端已支持最小合规基线删除，并同步对象计数 |

## 运行时能力

| 能力 | `udbx4j` | `udbx4ts` | `udbx4go` | 说明 |
|---|---|---|---|---|
| JVM 服务端 | ✅ | N/A | N/A | Java SDK |
| 浏览器 | N/A | ✅ | N/A | SQLite WASM + Worker |
| OPFS | N/A | ✅ | N/A | 浏览器持久化主路线 |
| 无 OPFS fallback | N/A | ✅ | N/A | 需持续测试 |
| Electron | N/A | ✅ | N/A | `better-sqlite3` |
| Node.js | N/A | ✅ | N/A | 依赖运行时入口 |
| Go CLI | N/A | N/A | ✅ | Go SDK |
| 桌面 viewer 后端 | N/A | N/A | ✅ | Wails viewer |

## 工具生态能力

| 工具 | 依赖 SDK | 状态 | 说明 |
|---|---|---|---|
| `udbx-copilot` | `udbx4ts` | ⚠️ | 已迁移为独立仓库；本地 heuristic planner、远程 planner 缺 key 失败、inspect-first fallback、summary cache 和 CI 已验证；后续重点是更多真实问答任务和发布节奏 |
| `udbx4go-viewer` | `udbx4go` | ✅ 视口查询已实现并完成 packaged 验收 | Wails + React 视口查询、稳定 `moveend`、多图层协调、选择联动和自动测试已完成；并发候选校准后最终并发为 1，universal app 三场景各 cold 5 + warm 5 共 30 轮通过，陈旧结果、白屏和 pending 门禁逐轮通过；当前 packaged app 的人工 Smoke Test 见 [验收报告](../superpowers/reports/2026-07-16-udbx-viewer-viewport-spatial-query-acceptance.md) |
| validator | `udbx4go` | ⚠️ | v1 只读 CLI 已实现 JSON/Markdown 报告、exit code、真实样本 smoke test 和 SDK 依赖边界；后续补更多检查项和发布门禁 |
| converter | `udbx4go` | ⚠️ | v1 inventory JSON 只读导出已实现；CSV、GeoJSON / JSON Lines 后续扩展 |

## 当前关键缺口

1. Text / GeoText 三端最小合规闭环已完成，下一阶段重点是扩大真实 SuperMap 主流 UDBX 样本覆盖。
2. `udbx4spec` 合规夹具分层和 manifest 校验已标准化，首批 T3 `stable` source-derived 夹具已接入；仍需按 T3 准入规则扩展更多真实样本、异常样本与复杂文本/CAD 几何夹具。
3. `SmDatasetType=4/203/204/205` 已按白皮书和 `SampleData.udbx` 形成支持边界决策，见 [数据集类型支持边界决策](./dataset-type-boundary-decisions.md)。
4. M4 最小跨语言一致性已完成；新增复杂 Text/CAD、Network、Model 或新 T3 stable 夹具时必须同步扩展 roundtrip 矩阵。
5. `udbx4go-viewer` 视口查询实现、并发候选和 packaged runtime 30 轮门禁已完成；发布候选版本仍应执行可追溯的人工 smoke test，并继续区分自动、人工和组合证据。
6. `udbx-copilot` 已明确无 LLM 或远程 planner 不可用时的降级行为，并已作为独立仓库运行 CI；下一缺口是发布节奏和更多真实售前任务验证。
7. validator / converter 已进入最小 Go CLI 实现阶段；后续扩展检查项和导出格式时仍不得复制 SDK 底层解析逻辑。
8. 视口空间查询下一阶段是 Text/CAD 支持、坐标投影转换和精确拓扑谓词；跨语言运行时扩展时 Java/TypeScript 必须从 reference-only 转为独立实现和测试状态。
