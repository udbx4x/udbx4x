# M5 工具生态建设 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 M4 跨语言一致性最小基线已完成的基础上，把 `udbx4go-viewer`、`udbx-copilot`、validator 和 converter 的工具生态边界、优先级和验收门禁固化为可执行路线。

**Architecture:** 工具层只能依赖 SDK 和 `udbx4spec` 合规资产，不复制 SQLite 系统表解析、GAIA / GeoText / CAD 编解码或字段映射。实施顺序先稳定已有工具，再新增只读 validator，最后设计 converter 的安全导出路径。

**Tech Stack:** Markdown、Go / Wails / React、TypeScript / Node.js、`udbx4go`、`udbx4ts`、`udbx4spec` 合规资产。

---

## 当前 M4 前置状态

M4 最小跨语言一致性已完成：

- Java 写，TypeScript 读：`udbx4j-roundtrip.udbx` 由 TypeScript 读取验证。
- Java 写，Go 读：`udbx4j-roundtrip.udbx` 由 Go 读取验证。
- TypeScript 写，Java 读：`udbx4ts-roundtrip.udbx` 由 Java 读取验证。
- TypeScript 写，Go 读：`udbx4ts-roundtrip.udbx` 由 Go 读取验证。
- Go 写，Java 读：`udbx4go-roundtrip.udbx` 由 Java 读取验证。
- Go 写，TypeScript 读：`udbx4go-roundtrip.udbx` 由 TypeScript 读取验证。

M5 不重新实现 SDK 格式能力。若工具需求暴露 SDK 缺口，必须先回到 `udbx4spec` 和对应 SDK。

## 文件结构

- Modify: `docs/architecture/tool-backlog.md`，维护工具生态待办和边界。
- Modify: `docs/architecture/compatibility-matrix.md`，维护工具能力状态。
- Modify: `docs/architecture/risk-register.md`，维护工具风险。
- Modify: `docs/guides/local-development.md`，补工具本地验证入口。
- Modify: `udbx4go/cmd/udbx4go-viewer/README.md`，细化 viewer 当前支持范围和验证命令。
- Modify: `udbx-copilot/README.md`，细化 inspect-first fallback、缓存和 planner 行为。
- Future Create: `validator/README.md` 或独立工具仓库入口，定义 validator CLI。
- Future Create: `converter/README.md` 或独立工具仓库入口，定义 converter CLI。

## Task 1: 固化 M4 到 M5 的门槛

**Files:**
- Modify: `udbx4spec/compliance/roundtrip-matrix.md`
- Modify: `docs/architecture/compatibility-matrix.md`

- [x] **Step 1: 明确 M4 六组合状态**

在 `udbx4spec/compliance/roundtrip-matrix.md` 中维护 M4 六组合状态表，必须包含写出实现、读取实现、夹具、自动化证据和状态。

- [x] **Step 2: 更新能力矩阵**

在 `docs/architecture/compatibility-matrix.md` 中说明 M4 最小跨语言一致性已完成，并声明新增复杂能力时必须扩展 roundtrip 矩阵。

- [x] **Step 3: 验证合规资产**

Run:

```bash
cd udbx4spec
node tools/check-fixtures.mjs
```

Expected:

```text
合规资产检查通过。
```

## Task 2: 稳定 `udbx4go-viewer`

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/README.md`
- Modify: `udbx4go/cmd/udbx4go-viewer/app.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/src/App.tsx`
- Test: `udbx4go/cmd/udbx4go-viewer/...`

- [x] **Step 1: 确认只读边界**

README 必须说明 viewer 当前只读，支持打开文件、列出数据集、分页查看记录、显示错误和关闭文件。

- [x] **Step 2: 后端测试打开真实样本**

为后端补充测试，覆盖 `data/SampleData.udbx`：

```text
OpenUDBXFile(path) 返回 datasetCount > 0；
ListDatasets() 包含 BaseMap_P、County_T、CADDT；
LoadDatasetPage("BaseMap_P", 1) 返回非空 rows 和 columns；
CloseUDBXFile() 后再次 ListDatasets() 返回错误。
```

- [x] **Step 3: 后端错误状态测试**

补充测试：

```text
打开不存在文件返回错误；
打开新文件前释放旧 DataSource；
page < 1 被归一到 1；
page > totalPages 被归一到 totalPages。
```

- [x] **Step 4: 前端状态验收**

前端至少通过单元测试或手工脚本覆盖：

```text
无文件时关闭按钮 disabled；
加载时 StatusBar 显示 loading；
错误 Snackbar 显示后可关闭；
选择数据集后触发第一页加载。
```

- [x] **Step 5: 验证 viewer**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer
go test ./...
cd frontend
npm test -- --run
```

Expected: 后端和前端测试均通过。若当前前端没有测试框架，本步骤先在 README 记录手工验证脚本，并新增测试框架作为后续任务。

**执行记录（2026-07-04）：**

- `udbx4go/cmd/udbx4go-viewer/README.md` 已声明 viewer 当前只读边界、关闭/切换文件释放 `DataSource`、不提供编辑/保存/转换/投影变换、不绕过 SDK 解析系统表或二进制几何。
- 新增 `udbx4go/cmd/udbx4go-viewer/app_test.go`，覆盖打开 `data/SampleData.udbx`、列出 `BaseMap_P` / `County_T` / `CADDT`、分页读取 `BaseMap_P`、关闭文件后拒绝继续读取、打开不存在文件后清理旧数据源状态、页码上下界归一。
- `udbx4go/cmd/udbx4go-viewer/app.go` 已修复打开新文件前关闭旧 `DataSource` 后未清空状态的问题，避免失败打开后保留已关闭 datasource。
- 已运行 `cd udbx4go/cmd/udbx4go-viewer && go test ./...`，退出码 `0`。
- 已运行 `cd udbx4go && GOCACHE=/private/tmp/udbx4go-gocache go test ./...`，退出码 `0`。
- 已运行 `cd udbx4go/cmd/udbx4go-viewer/frontend && npm run build`，退出码 `0`；仍有 Vite/MUI `use client` 和 chunk size 警告。
- 已运行 `cd udbx4go/cmd/udbx4go-viewer/frontend && npm test -- --run`，当前失败原因为 `frontend/package.json` 缺少 `test` script；README 已记录手工验收脚本，前端测试框架列为后续任务。

## Task 3: 稳定 `udbx-copilot`

**Files:**
- Modify: `udbx-copilot/README.md`
- Modify: `udbx-copilot/src/plan-generator.ts`
- Modify: `udbx-copilot/src/cli.ts`
- Modify: `udbx-copilot/src/state.ts`
- Test: `udbx-copilot/tests/*.spec.ts`

- [ ] **Step 1: 文档化 inspect-first fallback**

README 必须说明：

```text
默认 planner=heuristic，可离线运行；
openai/glm 缺少 API key 时 ask 返回 unsupported，并建议 inspect；
远程 planner 网络失败时返回非零退出码；
inspect/list_fields/preview_rows 是售前降级路径。
```

- [ ] **Step 2: 测试远程 planner 缺失 key**

现有 `planner-provider.spec.ts` 已覆盖 GLM 缺失 key；补齐 OpenAI 缺失 key 同等测试。

- [ ] **Step 3: 测试 ask CLI 非零退出**

CLI 测试应覆盖：

```text
--planner openai 且 OPENAI_API_KEY 缺失时 runCli(...) 返回 1；
错误信息包含 OPENAI_API_KEY；
错误信息建议使用 inspect。
```

- [ ] **Step 4: 收紧摘要缓存说明**

`StateStore` 当前已有基于 realPath、mtimeMs、size 的 summary cache。文档必须说明缓存键、缓存上限、失效规则，以及敏感字段值不会作为默认摘要缓存目标。

- [ ] **Step 5: 验证 copilot**

Run:

```bash
cd udbx-copilot
npm run typecheck
npm test
npm run build
```

Expected: 三个命令均退出码为 `0`。

**执行记录（2026-07-04）：**

- 已在本地 `udbx-copilot` 工作区补充 OpenAI 缺少 `OPENAI_API_KEY` 时的 provider 测试。
- 已在本地 `udbx-copilot` 工作区补充 `runCli(...)` 测试，覆盖 `--planner openai` 且缺少 `OPENAI_API_KEY` 时返回退出码 `1`，错误信息包含 `OPENAI_API_KEY` 并建议使用 inspect-first fallback。
- 已在本地 `udbx-copilot` 工作区调整 CLI 行为：`failed`、`unsupported`、`ambiguous` 的 `ask` 结果返回非零退出码，并输出 fallback 建议。
- 已在本地 `udbx-copilot/README.md` 补充默认 `heuristic`、远程 planner 缺 key/HTTP 失败行为、inspect-first fallback、summary cache 键和缓存上限说明。
- 已运行 `cd udbx4ts && npm rebuild better-sqlite3` 修复当前 Node 版本下的本地原生模块 ABI 不匹配。
- 已运行 `cd udbx-copilot && npm run typecheck`，退出码 `0`。
- 已运行 `cd udbx-copilot && npm test`，退出码 `0`，共 `13` 个测试通过。
- 已运行 `cd udbx-copilot && npm run build`，退出码 `0`。
- 当前阻塞：根仓库 `.gitignore` 明确忽略 `udbx-copilot/`，且该目录没有独立 `.git`；本地改动无法按常规方式提交。需要先决定 `udbx-copilot` 是进入根仓库跟踪、恢复为独立仓库，还是继续作为本地实验目录维护。
- 版本化阻塞已解除：`udbx-copilot` 已初始化为独立仓库 `https://github.com/udbx4x/udbx-copilot`，根仓库继续只记录工具生态边界和计划。

## Task 4: 设计 validator 边界

**Files:**
- Create or Modify: `docs/architecture/tool-backlog.md`
- Future Create: `validator/README.md`
- Future Test: validator CLI tests

- [x] **Step 1: 定义 validator v1 输入输出**

validator v1 必须是只读工具：

```text
Input: local .udbx file path
Output: JSON report and Markdown report
Exit code 0: no fail
Exit code 1: validation fail
Exit code 2: cannot open file or invalid CLI usage
```

- [x] **Step 2: 定义 validator v1 检查项**

v1 检查项：

```text
可打开文件；
可列出数据集；
DatasetKind 属于 udbx4spec 当前最小基线或输出 unsupported warning；
FieldType 属于 udbx4spec 当前字段集合；
对象数可读取；
空间数据集有几何列或可解释的 SmIndexKey 行为；
Text/CAD 标记为最小基线支持范围。
```

- [x] **Step 3: 定义 validator SDK 依赖**

优先基于 `udbx4go` 实现 CLI。若某项检查需要 SDK 未公开的系统表信息，先补 `udbx4go` 公开只读诊断 API，不在 validator 中直接查系统表。

**执行记录（2026-07-04）：**

- `docs/architecture/tool-backlog.md` 已定义 validator v1 输入、JSON/Markdown 输出、exit code `0` / `1` / `2`。
- 已定义 validator v1 报告结构：`file`、`summary`、`checks[]`、`unsupported[]`。
- 已定义 v1 检查项：可打开文件、列出数据集、DatasetKind / FieldType 基线匹配、对象数读取、空间元信息、Text / CAD 最小基线。
- 已明确 validator v1 优先基于 `udbx4go` 实现；需要系统表信息时先补 `udbx4go` 只读诊断 API，不在 validator 中直接查系统表。

## Task 5: 设计 converter 边界

**Files:**
- Create or Modify: `docs/architecture/tool-backlog.md`
- Future Create: `converter/README.md`
- Future Test: converter CLI tests

- [x] **Step 1: 定义 converter v1 范围**

converter v1 优先只读导出：

```text
UDBX -> dataset inventory JSON
UDBX tabular -> CSV
UDBX vector -> GeoJSON / JSON Lines
UDBX Text/CAD -> JSON Lines with SDK geometry model
```

- [x] **Step 2: 定义写操作安全规则**

写操作必须满足：

```text
必须显式传入 --output；
默认不覆盖已有输出；
覆盖必须使用 --overwrite；
失败不得修改输入 UDBX；
日志必须说明导出数据集、行数和跳过原因。
```

- [x] **Step 3: 定义暂不支持范围**

明确暂不支持：

```text
投影转换；
复杂 CAD 保真编辑；
复杂 Text 样式完整保真；
Network / Network3D / Model 转换；
写回原 UDBX 文件。
```

**执行记录（2026-07-04）：**

- `docs/architecture/tool-backlog.md` 已定义 converter v1 范围：dataset inventory JSON、tabular CSV、vector GeoJSON / JSON Lines、Text / CAD JSON Lines with SDK geometry model。
- 已定义写操作安全规则：必须显式 `--output`，默认不覆盖，覆盖需 `--overwrite`，失败不得修改输入 UDBX，日志必须说明导出数据集、行数和跳过原因。
- 已明确暂不支持投影转换、复杂 CAD 保真编辑、复杂 Text 样式完整保真、Network / Network3D / Model 转换、写回原 UDBX 文件。

## Task 6: 更新风险和本地开发入口

**Files:**
- Modify: `docs/architecture/risk-register.md`
- Modify: `docs/guides/local-development.md`
- Modify: `docs/standards/deployment.md`

- [x] **Step 1: 更新风险登记**

新增或更新工具风险：

```text
viewer 缺少自动化 UI 验证；
copilot 远程 planner 失败降级路径不清；
validator/converter 边界未固化前容易复制 SDK 解析逻辑；
converter 写操作有误写输入文件风险。
```

- [x] **Step 2: 更新本地开发命令**

`docs/guides/local-development.md` 应列出：

```bash
cd udbx4go/cmd/udbx4go-viewer && go test ./...
cd udbx-copilot && npm run typecheck && npm test && npm run build
```

- [x] **Step 3: 更新工具发布约束**

`docs/standards/deployment.md` 应说明 viewer、copilot、validator、converter 发布前必须声明依赖 SDK 版本、只读/写入行为和支持范围。

**执行记录（2026-07-04）：**

- `docs/architecture/risk-register.md` 已更新 viewer 前端自动化 UI 验证缺口、copilot 远程 planner 降级路径、validator / converter 边界和 converter 写操作风险。
- `docs/guides/local-development.md` 已列出 `udbx4go-viewer` 后端快速验证命令和 `udbx-copilot` typecheck / test / build 快速验证命令。
- `docs/standards/deployment.md` 已明确工具发布必须声明依赖 SDK 版本、只读/写入行为和支持范围。

## Task 7: 最终验证

**Files:**
- Read: repository root

- [x] **Step 1: 文档一致性扫描**

Run:

```bash
rg -n "复制 SDK|直接解析|validator|converter|udbx4go-viewer|udbx-copilot|M4|M5" README.md ROADMAP.md docs udbx4spec/compliance/roundtrip-matrix.md
```

Expected: 工具边界一致，未出现鼓励工具复制底层解析的表述。

- [x] **Step 2: 合规资产检查**

Run:

```bash
cd udbx4spec
node tools/check-fixtures.mjs
```

Expected:

```text
合规资产检查通过。
```

- [x] **Step 3: 提交计划和文档**

Run:

```bash
git add udbx4spec/compliance/roundtrip-matrix.md docs/architecture/compatibility-matrix.md docs/architecture/tool-backlog.md docs/superpowers/plans/2026-07-02-tool-ecosystem-m5-plan.md
git diff --cached --stat
git commit -m "docs: define M5 tool ecosystem plan"
```

Expected: 生成一个只包含 M4 状态记录和 M5 工具生态计划的文档提交。

**执行记录（2026-07-04）：**

- 已运行文档一致性扫描，命中内容为路线图、工具边界、风险、禁止复制 SDK 底层解析逻辑和 M5 执行记录，未发现鼓励工具直接解析底层格式的表述。
- 已运行 `cd udbx4spec && node tools/check-fixtures.mjs`，输出 `合规资产检查通过。`
- 本轮提交范围限定为 M5 工具生态边界、能力矩阵、风险、本地开发入口、发布约束和计划进度文档。

## Self-Review

- Spec coverage: 本计划覆盖 M4 状态固化、viewer、copilot、validator、converter、风险、本地验证和最终验收。
- Placeholder scan: 本计划没有使用 TBD 或 TODO；validator/converter 标记为 Future 是因为本计划先定义边界和实施顺序，不在本提交直接创建工具实现。
- Type consistency: 工具名、路径名、SDK 依赖和命令与当前工作区一致。
