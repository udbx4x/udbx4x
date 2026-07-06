# Validator / Converter M6 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 M5 已固化工具边界之后，实现基于 SDK 的只读 validator，并为 converter 建立安全只读导出基线。

**Architecture:** validator 和 converter 首先落在 `udbx4go` 独立仓库内，作为 Go CLI 消费 `udbx4go` 公开 API。工具不得直接维护 SQLite 系统表、GAIA、GeoText、CAD 或字段映射解析逻辑；如果缺少诊断能力，先给 `udbx4go` 增加只读公开 API，再由工具调用。

**Tech Stack:** Go 1.21+、`udbx4go`、`encoding/json`、`flag`、`testing`、真实样本 `data/SampleData.udbx`、`udbx4spec` 合规资产。

---

## 文件结构

- Create: `udbx4go/cmd/udbx-validator/main.go`，validator CLI 入口。
- Create: `udbx4go/cmd/udbx-validator/report.go`，validator JSON / Markdown 报告模型和渲染。
- Create: `udbx4go/cmd/udbx-validator/validate.go`，只读验证流程。
- Create: `udbx4go/cmd/udbx-validator/validate_test.go`，validator 行为测试。
- Create: `udbx4go/cmd/udbx-validator/README.md`，validator 使用说明和边界。
- Future Create: `udbx4go/cmd/udbx-converter/main.go`，converter CLI 入口。
- Future Create: `udbx4go/cmd/udbx-converter/export.go`，只读导出流程。
- Future Create: `udbx4go/cmd/udbx-converter/export_test.go`，converter 行为测试。
- Future Create: `udbx4go/cmd/udbx-converter/README.md`，converter 使用说明和安全规则。
- Modify: `docs/architecture/compatibility-matrix.md`，记录 validator / converter 实现状态。
- Modify: `docs/architecture/tool-backlog.md`，同步工具实施进度。
- Modify: `docs/guides/local-development.md`，补充新 CLI 本地验证命令。

## Task 1: 建立 validator 报告模型

**Files:**
- Create: `udbx4go/cmd/udbx-validator/report.go`
- Create: `udbx4go/cmd/udbx-validator/validate_test.go`

- [ ] **Step 1: 写入报告模型测试**

Create `udbx4go/cmd/udbx-validator/validate_test.go`:

```go
package main

import (
	"encoding/json"
	"strings"
	"testing"
)

func TestReportJSONAndMarkdownUseSameChecks(t *testing.T) {
	report := Report{
		File: FileInfo{Path: "sample.udbx", Size: 128},
		Summary: Summary{DatasetCount: 1, Pass: 1, Warn: 1, Fail: 0},
		Checks: []Check{
			{ID: "open-file", Level: "error", Status: "pass", Message: "file opened"},
			{ID: "unsupported-kind", Level: "warning", Status: "warn", Dataset: "Network", Message: "unsupported dataset kind"},
		},
		Unsupported: []Unsupported{{Dataset: "Network", Reason: "not in v1 baseline"}},
	}

	payload, err := json.Marshal(report)
	if err != nil {
		t.Fatalf("marshal report: %v", err)
	}
	if !strings.Contains(string(payload), `"open-file"`) {
		t.Fatalf("json report did not include check id: %s", payload)
	}

	markdown := RenderMarkdown(report)
	if !strings.Contains(markdown, "open-file") || !strings.Contains(markdown, "unsupported-kind") {
		t.Fatalf("markdown report did not include checks:\n%s", markdown)
	}
}
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-validator
```

Expected: 失败，错误包含 `undefined: Report` 或 `stat .../cmd/udbx-validator`。

- [ ] **Step 3: 实现报告模型和 Markdown 渲染**

Create `udbx4go/cmd/udbx-validator/report.go`:

```go
package main

import (
	"fmt"
	"strings"
)

type Report struct {
	File        FileInfo      `json:"file"`
	Summary     Summary       `json:"summary"`
	Checks      []Check       `json:"checks"`
	Unsupported []Unsupported `json:"unsupported"`
}

type FileInfo struct {
	Path     string `json:"path"`
	RealPath string `json:"realPath,omitempty"`
	Size     int64  `json:"size"`
}

type Summary struct {
	DatasetCount int `json:"datasetCount"`
	ObjectCount  int `json:"objectCount"`
	Pass         int `json:"pass"`
	Warn         int `json:"warn"`
	Fail         int `json:"fail"`
}

type Check struct {
	ID       string         `json:"id"`
	Level    string         `json:"level"`
	Status   string         `json:"status"`
	Message  string         `json:"message"`
	Dataset  string         `json:"dataset,omitempty"`
	Evidence map[string]any `json:"evidence,omitempty"`
}

type Unsupported struct {
	Dataset string `json:"dataset"`
	Kind    string `json:"kind,omitempty"`
	Reason  string `json:"reason"`
}

func RenderMarkdown(report Report) string {
	var b strings.Builder
	fmt.Fprintf(&b, "# UDBX Validation Report\n\n")
	fmt.Fprintf(&b, "- File: `%s`\n", report.File.Path)
	fmt.Fprintf(&b, "- Datasets: `%d`\n", report.Summary.DatasetCount)
	fmt.Fprintf(&b, "- Objects: `%d`\n", report.Summary.ObjectCount)
	fmt.Fprintf(&b, "- Pass/Warn/Fail: `%d` / `%d` / `%d`\n\n", report.Summary.Pass, report.Summary.Warn, report.Summary.Fail)
	fmt.Fprintf(&b, "| ID | Status | Level | Dataset | Message |\n")
	fmt.Fprintf(&b, "|---|---|---|---|---|\n")
	for _, check := range report.Checks {
		fmt.Fprintf(&b, "| `%s` | `%s` | `%s` | `%s` | %s |\n", check.ID, check.Status, check.Level, check.Dataset, check.Message)
	}
	return b.String()
}
```

- [ ] **Step 4: 验证报告模型测试通过**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-validator
```

Expected: `ok  	github.com/udbx4x/udbx4go/cmd/udbx-validator`。

## Task 2: 实现 validator 只读检查

**Files:**
- Modify: `udbx4go/cmd/udbx-validator/validate.go`
- Modify: `udbx4go/cmd/udbx-validator/validate_test.go`

- [ ] **Step 1: 写入真实样本验证测试**

Append to `udbx4go/cmd/udbx-validator/validate_test.go`:

```go
func TestValidateSampleDataProducesPassReport(t *testing.T) {
	report, exitCode := ValidateFile("../../../data/SampleData.udbx")
	if exitCode != 0 {
		t.Fatalf("expected exit code 0, got %d: %#v", exitCode, report)
	}
	if report.Summary.DatasetCount == 0 {
		t.Fatalf("expected datasets in SampleData.udbx")
	}
	if report.Summary.Pass == 0 {
		t.Fatalf("expected at least one passing check")
	}
}

func TestValidateMissingFileReturnsExitCode2(t *testing.T) {
	report, exitCode := ValidateFile("../../../data/missing.udbx")
	if exitCode != 2 {
		t.Fatalf("expected exit code 2, got %d: %#v", exitCode, report)
	}
	if report.Summary.Fail == 0 {
		t.Fatalf("expected failed check for missing file")
	}
}
```

- [ ] **Step 2: 运行测试确认失败**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-validator
```

Expected: 失败，错误包含 `undefined: ValidateFile`。

- [ ] **Step 3: 实现 `ValidateFile`**

Create `udbx4go/cmd/udbx-validator/validate.go`:

```go
package main

import (
	"os"
	"path/filepath"

	"github.com/udbx4x/udbx4go"
	"github.com/udbx4x/udbx4go/pkg/types"
)

func ValidateFile(path string) (Report, int) {
	report := Report{File: FileInfo{Path: path}}
	if stat, err := os.Stat(path); err == nil {
		report.File.Size = stat.Size()
		if realPath, err := filepath.Abs(path); err == nil {
			report.File.RealPath = realPath
		}
	}

	ds, err := udbx4go.Open(path)
	if err != nil {
		report.Checks = append(report.Checks, Check{ID: "open-file", Level: "error", Status: "fail", Message: err.Error()})
		report.Summary.Fail = 1
		return report, 2
	}
	defer ds.Close()

	addCheck := func(check Check) {
		report.Checks = append(report.Checks, check)
		switch check.Status {
		case "pass":
			report.Summary.Pass++
		case "warn":
			report.Summary.Warn++
		case "fail":
			report.Summary.Fail++
		}
	}

	addCheck(Check{ID: "open-file", Level: "error", Status: "pass", Message: "file opened"})
	datasets, err := ds.ListDatasets()
	if err != nil {
		addCheck(Check{ID: "list-datasets", Level: "error", Status: "fail", Message: err.Error()})
		return report, 1
	}
	report.Summary.DatasetCount = len(datasets)
	addCheck(Check{ID: "list-datasets", Level: "error", Status: "pass", Message: "datasets listed"})

	for _, info := range datasets {
		validateDataset(ds, info, &report, addCheck)
	}
	if report.Summary.Fail > 0 {
		return report, 1
	}
	return report, 0
}

func validateDataset(ds *udbx4go.DataSource, info *types.DatasetInfo, report *Report, addCheck func(Check)) {
	datasetName := info.Name
	if info.Kind.String() == "unknown" {
		addCheck(Check{ID: "dataset-kind", Level: "warning", Status: "warn", Dataset: datasetName, Message: "unsupported dataset kind"})
		report.Unsupported = append(report.Unsupported, Unsupported{Dataset: datasetName, Kind: info.Kind.String(), Reason: "not in validator v1 baseline"})
		return
	}
	addCheck(Check{ID: "dataset-kind", Level: "error", Status: "pass", Dataset: datasetName, Message: "dataset kind is in v1 baseline"})

	d, err := ds.GetDataset(datasetName)
	if err != nil {
		addCheck(Check{ID: "open-dataset", Level: "warning", Status: "warn", Dataset: datasetName, Message: err.Error()})
		return
	}
	fields, err := d.GetFields()
	if err != nil {
		addCheck(Check{ID: "field-list", Level: "error", Status: "fail", Dataset: datasetName, Message: err.Error()})
		return
	}
	for _, field := range fields {
		if field.FieldType.String() == "unknown" {
			addCheck(Check{ID: "field-type", Level: "error", Status: "fail", Dataset: datasetName, Message: "unknown field type"})
		}
	}
	addCheck(Check{ID: "field-list", Level: "error", Status: "pass", Dataset: datasetName, Message: "fields listed"})

	count, err := d.Count()
	if err != nil {
		addCheck(Check{ID: "object-count", Level: "error", Status: "fail", Dataset: datasetName, Message: err.Error()})
		return
	}
	report.Summary.ObjectCount += count
	addCheck(Check{ID: "object-count", Level: "error", Status: "pass", Dataset: datasetName, Message: "object count read"})
}
```

- [ ] **Step 4: 验证 validator 检查通过**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-validator
```

Expected: validator 测试通过。

## Task 3: 实现 validator CLI 输出和退出码

**Files:**
- Create: `udbx4go/cmd/udbx-validator/main.go`
- Modify: `udbx4go/cmd/udbx-validator/validate_test.go`
- Create: `udbx4go/cmd/udbx-validator/README.md`

- [ ] **Step 1: 写入 CLI smoke test**

Append to `udbx4go/cmd/udbx-validator/validate_test.go`:

```go
func TestMainJSONOutput(t *testing.T) {
	t.Setenv("UDBX_VALIDATOR_TEST_MODE", "1")
	code := run([]string{"--format", "json", "../../../data/SampleData.udbx"})
	if code != 0 {
		t.Fatalf("expected code 0, got %d", code)
	}
}
```

- [ ] **Step 2: 实现 CLI**

Create `udbx4go/cmd/udbx-validator/main.go`:

```go
package main

import (
	"encoding/json"
	"flag"
	"fmt"
	"io"
	"os"
)

var stdout io.Writer = os.Stdout
var stderr io.Writer = os.Stderr

func main() {
	os.Exit(run(os.Args[1:]))
}

func run(args []string) int {
	fs := flag.NewFlagSet("udbx-validator", flag.ContinueOnError)
	fs.SetOutput(stderr)
	format := fs.String("format", "markdown", "output format: markdown or json")
	if err := fs.Parse(args); err != nil {
		return 2
	}
	if fs.NArg() != 1 {
		fmt.Fprintln(stderr, "usage: udbx-validator [--format markdown|json] <file.udbx>")
		return 2
	}

	report, code := ValidateFile(fs.Arg(0))
	switch *format {
	case "json":
		encoder := json.NewEncoder(stdout)
		encoder.SetIndent("", "  ")
		if err := encoder.Encode(report); err != nil {
			fmt.Fprintf(stderr, "failed to write json report: %v\n", err)
			return 2
		}
	case "markdown":
		fmt.Fprint(stdout, RenderMarkdown(report))
	default:
		fmt.Fprintf(stderr, "unsupported format: %s\n", *format)
		return 2
	}
	return code
}
```

- [ ] **Step 3: 写入 README**

Create `udbx4go/cmd/udbx-validator/README.md`:

```markdown
# udbx-validator

`udbx-validator` 是只读 UDBX 合规验证 CLI，基于 `udbx4go` SDK 实现。

## 用法

```bash
go run ./cmd/udbx-validator --format markdown ../data/SampleData.udbx
go run ./cmd/udbx-validator --format json ../data/SampleData.udbx
```

## Exit Code

- `0`：完成验证且没有 fail。
- `1`：完成验证但存在 validation fail。
- `2`：CLI 参数错误、文件不可读、无法打开文件或运行环境错误。

## 边界

- 只读，不修改输入文件。
- 不复制 SQLite 系统表解析、GAIA、GeoText、CAD 或字段映射逻辑。
- SDK 缺失的诊断能力先补 `udbx4go` 公开 API。
```

- [ ] **Step 4: 验证 CLI**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-validator
go run ./cmd/udbx-validator --format json ../data/SampleData.udbx >/tmp/udbx-validator-report.json
go run ./cmd/udbx-validator --format markdown ../data/SampleData.udbx >/tmp/udbx-validator-report.md
```

Expected: 三个命令退出码为 `0`，两个报告文件非空。

## Task 4: 设计 converter 只读导出最小实现

**Files:**
- Future Create: `udbx4go/cmd/udbx-converter/main.go`
- Future Create: `udbx4go/cmd/udbx-converter/export.go`
- Future Create: `udbx4go/cmd/udbx-converter/export_test.go`
- Future Create: `udbx4go/cmd/udbx-converter/README.md`

- [ ] **Step 1: 写入 inventory 导出测试**

Create `udbx4go/cmd/udbx-converter/export_test.go`:

```go
package main

import (
	"encoding/json"
	"os"
	"path/filepath"
	"testing"
)

func TestExportInventoryRequiresOutput(t *testing.T) {
	code := run([]string{"inventory", "../../../data/SampleData.udbx"})
	if code != 2 {
		t.Fatalf("expected missing --output to return 2, got %d", code)
	}
}

func TestExportInventoryWritesJSON(t *testing.T) {
	output := filepath.Join(t.TempDir(), "inventory.json")
	code := run([]string{"inventory", "--output", output, "../../../data/SampleData.udbx"})
	if code != 0 {
		t.Fatalf("expected export to return 0, got %d", code)
	}
	payload, err := os.ReadFile(output)
	if err != nil {
		t.Fatalf("read output: %v", err)
	}
	var inventory Inventory
	if err := json.Unmarshal(payload, &inventory); err != nil {
		t.Fatalf("parse output json: %v", err)
	}
	if len(inventory.Datasets) == 0 {
		t.Fatalf("expected exported datasets")
	}
}
```

- [ ] **Step 2: 实现 inventory 导出**

Create `udbx4go/cmd/udbx-converter/export.go` and `main.go` with:

```go
package main

import (
	"encoding/json"
	"flag"
	"fmt"
	"os"
	"path/filepath"

	"github.com/udbx4x/udbx4go"
)

type Inventory struct {
	File     string            `json:"file"`
	Datasets []InventoryDataset `json:"datasets"`
}

type InventoryDataset struct {
	Name        string `json:"name"`
	Kind        string `json:"kind"`
	TableName   string `json:"tableName"`
	ObjectCount int    `json:"objectCount"`
}

func main() {
	os.Exit(run(os.Args[1:]))
}

func run(args []string) int {
	if len(args) == 0 || args[0] != "inventory" {
		fmt.Fprintln(os.Stderr, "usage: udbx-converter inventory --output <inventory.json> [--overwrite] <file.udbx>")
		return 2
	}
	fs := flag.NewFlagSet("inventory", flag.ContinueOnError)
	output := fs.String("output", "", "output JSON path")
	overwrite := fs.Bool("overwrite", false, "overwrite existing output")
	if err := fs.Parse(args[1:]); err != nil {
		return 2
	}
	if *output == "" || fs.NArg() != 1 {
		fmt.Fprintln(os.Stderr, "usage: udbx-converter inventory --output <inventory.json> [--overwrite] <file.udbx>")
		return 2
	}
	if _, err := os.Stat(*output); err == nil && !*overwrite {
		fmt.Fprintf(os.Stderr, "output already exists: %s\n", *output)
		return 2
	}
	if err := ExportInventory(fs.Arg(0), *output); err != nil {
		fmt.Fprintln(os.Stderr, err)
		return 1
	}
	return 0
}

func ExportInventory(inputPath, outputPath string) error {
	ds, err := udbx4go.Open(inputPath)
	if err != nil {
		return err
	}
	defer ds.Close()

	infos, err := ds.ListDatasets()
	if err != nil {
		return err
	}
	inventory := Inventory{File: inputPath}
	for _, info := range infos {
		inventory.Datasets = append(inventory.Datasets, InventoryDataset{
			Name: info.Name, Kind: info.Kind.String(), TableName: info.TableName, ObjectCount: info.ObjectCount,
		})
	}
	payload, err := json.MarshalIndent(inventory, "", "  ")
	if err != nil {
		return err
	}
	if err := os.MkdirAll(filepath.Dir(outputPath), 0o755); err != nil {
		return err
	}
	tmp := outputPath + ".tmp"
	if err := os.WriteFile(tmp, payload, 0o644); err != nil {
		return err
	}
	return os.Rename(tmp, outputPath)
}
```

- [ ] **Step 3: 验证 converter 最小导出**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-converter
go run ./cmd/udbx-converter inventory --output /tmp/sampledata-inventory.json ../data/SampleData.udbx
```

Expected: 测试通过，`/tmp/sampledata-inventory.json` 存在且包含 `datasets`。

## Task 5: 更新根仓库状态文档

**Files:**
- Modify: `docs/architecture/compatibility-matrix.md`
- Modify: `docs/architecture/tool-backlog.md`
- Modify: `docs/guides/local-development.md`
- Modify: `docs/superpowers/plans/2026-07-06-validator-converter-m6-plan.md`

- [ ] **Step 1: 更新工具能力矩阵**

将 validator 状态更新为：

```text
validator | `udbx4go` | ⚠️ | v1 只读 CLI 已实现 JSON/Markdown 报告、exit code 和真实样本 smoke test；后续补更多检查项和发布门禁
```

converter 仅在 Task 4 完成后更新为：

```text
converter | `udbx4go` | ⚠️ | v1 inventory JSON 只读导出已实现；CSV、GeoJSON / JSON Lines 后续扩展
```

- [ ] **Step 2: 更新本地开发命令**

在 `docs/guides/local-development.md` 增加：

```bash
cd udbx4go
go test ./cmd/udbx-validator
go run ./cmd/udbx-validator --format json ../data/SampleData.udbx
```

converter 完成后增加：

```bash
cd udbx4go
go test ./cmd/udbx-converter
go run ./cmd/udbx-converter inventory --output /tmp/sampledata-inventory.json ../data/SampleData.udbx
```

- [ ] **Step 3: 运行根仓库文档一致性扫描**

Run:

```bash
rg -n "直接解析|复制 SDK|validator|converter|udbx-validator|udbx-converter" README.md ROADMAP.md docs
```

Expected: 命中内容不鼓励工具复制 SDK 底层解析逻辑。

## Task 6: 最终验证和提交

**Files:**
- Read: `udbx4go`
- Read: root `udbx4x`

- [ ] **Step 1: 运行 Go 工具测试**

Run:

```bash
cd udbx4go
go test ./cmd/udbx-validator
go test ./cmd/udbx-converter
go test ./...
```

Expected: 所有命令退出码为 `0`。若 converter 尚未实施，只运行 validator 和 `go test ./...`。

- [ ] **Step 2: 检查独立仓库状态**

Run:

```bash
git -C udbx4go status --short --branch
git status --short --branch
```

Expected: `udbx4go` 和根仓库只包含本计划相关变更。

- [ ] **Step 3: 分仓库提交**

Run:

```bash
cd udbx4go
git add cmd/udbx-validator
git commit -m "feat: add read-only udbx validator"

cd ..
git add docs/architecture/compatibility-matrix.md docs/architecture/tool-backlog.md docs/guides/local-development.md docs/superpowers/plans/2026-07-06-validator-converter-m6-plan.md
git commit -m "docs: plan validator and converter implementation"
```

Expected: `udbx4go` 源码提交和根仓库文档提交分开，不把独立仓库源码提交到根仓库。

## Execution Record

- 2026-07-06: 已在 `udbx4go/cmd/udbx-validator` 实现最小只读 validator CLI，支持 JSON / Markdown 报告、exit code `0` / `1` / `2` 和 `data/SampleData.udbx` smoke test。
- 2026-07-06: 已在 `udbx4go/cmd/udbx-converter` 实现最小 inventory JSON 只读导出，支持 `--output`、`--overwrite`、已有输出拒绝和临时文件写入后 rename。
- 2026-07-06: 已运行 `cd udbx4go && go test ./cmd/udbx-validator && go test ./cmd/udbx-converter`，两个命令均退出码 `0`。
- 2026-07-06: 已运行 `cd udbx4go && go run ./cmd/udbx-validator --format json ../data/SampleData.udbx` 和 `go run ./cmd/udbx-validator --format markdown ../data/SampleData.udbx`，报告可生成。
- 2026-07-06: 已运行 `cd udbx4go && go run ./cmd/udbx-converter inventory --output /tmp/sampledata-inventory.json --overwrite ../data/SampleData.udbx`，inventory JSON 可生成。
- 2026-07-06: review 发现 SQLite 打开缺失路径会创建空文件、validator 参数校验顺序和 converter 非覆盖写入存在 TOCTOU 风险；已补回归测试并修复为打开前 `os.Stat`、先校验 `--format`、非覆盖写入使用临时文件加 `os.Link` 发布。
- 2026-07-06: 已用临时二进制验证缺失输入不会被创建，validator 缺失输入和 unsupported format 均返回 exit code `2`，converter 缺失输入返回 exit code `1` 且不创建输入或输出。
- 2026-07-06: 已运行 `cd udbx4go && go vet ./cmd/udbx-validator ./cmd/udbx-converter`，退出码 `0`。
- 2026-07-06: 已运行 `cd udbx4go && go test ./...`，退出码 `0`。

## Self-Review

- Spec coverage: 覆盖 validator v1 输入输出、exit code、JSON/Markdown 报告、SDK 依赖边界，以及 converter v1 只读 inventory 导出和写操作安全规则。
- Placeholder scan: 本计划没有使用 TBD/TODO；Future 仅用于明确后续独立任务，不作为当前步骤的缺失细节。
- Type consistency: `Report`、`Check`、`Unsupported`、`ValidateFile`、`Inventory`、`ExportInventory` 在测试和实现步骤中名称一致。
