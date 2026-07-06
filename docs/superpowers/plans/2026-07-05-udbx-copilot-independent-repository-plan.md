# udbx-copilot Independent Repository Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把当前被根仓库忽略的 `udbx-copilot/` 本地工具目录迁移为可独立提交、验证和推送的 `github.com/udbx4x/udbx-copilot` 代码仓库。

**Architecture:** `udbx4x` 根仓库继续作为 meta / governance / roadmap 工作区，保持忽略 `udbx-copilot/` 这个嵌套仓库目录。`udbx-copilot` 自己管理 Node/npm CLI 源码、测试、CI、构建和后续 npm 发布；发布前仍通过 `udbx4ts` SDK，不复制 UDBX 底层解析逻辑。

**Tech Stack:** Git、GitHub CLI、Node.js >= 24、npm、TypeScript、Vitest、tsup、`udbx4ts` Electron runtime、`better-sqlite3`。

---

## 文件结构

- Create: `udbx-copilot/.github/workflows/ci.yml`，独立仓库 CI，运行 `npm ci`、`npm run typecheck`、`npm test`、`npm run build`。
- Create: `udbx-copilot/AGENTS.md`，声明工具仓库工作原则、SDK 依赖边界和测试命令。
- Create: `udbx-copilot/LICENSE`，与 `udbx4x` 开源许可保持一致；若根仓库未明确许可证，先使用与组织默认一致的 MIT。
- Create: `udbx-copilot/tests/support/create-test-udbx.ts`，生成可移植测试 UDBX 文件，替代本机绝对路径样本。
- Modify: `udbx-copilot/tests/cli.spec.ts`，移除 `/Users/zhangyuting/github/udbx4x/data/*.udbx` 绝对路径依赖。
- Modify: `udbx-copilot/package.json`，补齐仓库元数据、`files` 白名单和独立仓库脚本；短期保留 `"private": true`。
- Modify: `udbx-copilot/README.md`，补独立仓库开发、CI、依赖策略和发布前约束。
- Modify: `udbx4x/.gitignore`，继续忽略 `udbx-copilot/` 嵌套仓库目录。
- Modify: `udbx4x/docs/architecture/tool-backlog.md`，记录 `udbx-copilot` 已进入独立仓库治理。
- Modify: `udbx4x/docs/guides/local-development.md`，说明 `udbx-copilot` 是嵌套独立仓库。
- Modify: `udbx4x/docs/superpowers/plans/2026-07-02-tool-ecosystem-m5-plan.md`，关闭 `udbx-copilot` 版本化阻塞。

## Task 1: 迁移前状态保护

**Files:**
- Read: `udbx4x/.gitignore`
- Read: `udbx-copilot/.gitignore`
- Read: `udbx-copilot/package.json`
- Read: `udbx-copilot/tests/cli.spec.ts`
- Create: `/tmp/udbx-copilot-pre-migration.tar.gz`

- [x] **Step 1: 确认根仓库状态干净**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
git status --short --branch
```

Expected:

```text
## main...origin/main
```

- [x] **Step 2: 确认 `udbx-copilot/` 当前被根仓库忽略**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
git check-ignore -v udbx-copilot udbx-copilot/README.md udbx-copilot/src/cli.ts udbx-copilot/tests/cli.spec.ts
```

Expected: 每一行都命中 `.gitignore:31:udbx-copilot/`。

- [x] **Step 3: 创建迁移前备份**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
tar \
  --exclude='udbx-copilot/node_modules' \
  --exclude='udbx-copilot/dist' \
  --exclude='udbx-copilot/.tsup' \
  --exclude='udbx-copilot/coverage' \
  -czf /tmp/udbx-copilot-pre-migration.tar.gz \
  udbx-copilot
ls -lh /tmp/udbx-copilot-pre-migration.tar.gz
```

Expected: `/tmp/udbx-copilot-pre-migration.tar.gz` 存在，且归档不包含依赖目录和构建产物。

- [x] **Step 4: 列出待纳入独立仓库的文件**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
find udbx-copilot -maxdepth 3 -type f \
  \( -path '*/node_modules/*' -o -path '*/dist/*' -o -path '*/.tsup/*' -o -path '*/coverage/*' \) -prune \
  -o -type f -print | sort
```

Expected: 输出只包含 `.gitignore`、`README.md`、`fixtures/`、`package.json`、`package-lock.json`、`src/`、`tests/`、`tsconfig.json`、`tsup.config.ts` 等源码和配置文件。

## Task 2: 先修复可移植测试夹具

**Files:**
- Create: `udbx-copilot/tests/support/create-test-udbx.ts`
- Modify: `udbx-copilot/tests/cli.spec.ts`
- Test: `udbx-copilot/tests/cli.spec.ts`

- [x] **Step 1: 写入测试夹具生成器**

Create `udbx-copilot/tests/support/create-test-udbx.ts`:

```ts
import { join } from "node:path";

import { createElectronUdbx } from "udbx4ts/electron";

export async function createCopilotTestUdbx(dir: string): Promise<string> {
  const filePath = join(dir, "copilot-sample.udbx");
  const ds = await createElectronUdbx({ path: filePath });

  const provinces = await ds.createRegionDataset("省级行政区划", 4326, [
    { name: "NAME", fieldType: "ntext", nullable: true },
    { name: "CODE", fieldType: "text", nullable: true }
  ]);
  await provinces.insert({
    id: 1,
    geometry: {
      type: "MultiPolygon",
      coordinates: [
        [
          [
            [113, 34],
            [114, 34],
            [114, 35],
            [113, 35],
            [113, 34]
          ]
        ]
      ]
    },
    attributes: { NAME: "河南省", CODE: "410000" }
  });

  const roads = await ds.createLineDataset("公路", 4326, [
    { name: "NAME", fieldType: "ntext", nullable: true },
    { name: "LENGTH", fieldType: "double", nullable: true }
  ]);
  await roads.insert({
    id: 2,
    geometry: {
      type: "MultiLineString",
      coordinates: [
        [
          [113.1, 34.1],
          [113.8, 34.8]
        ]
      ]
    },
    attributes: { NAME: "测试路", LENGTH: 12.5 }
  });

  const places = await ds.createPointDataset("居民地地名", 4326, [
    { name: "NAME", fieldType: "ntext", nullable: true }
  ]);
  await places.insert({
    id: 3,
    geometry: { type: "Point", coordinates: [113.5, 34.5] },
    attributes: { NAME: "测试居民地" }
  });

  await ds.close();
  return filePath;
}
```

- [x] **Step 2: 替换绝对路径测试常量**

Modify `udbx-copilot/tests/cli.spec.ts`:

```ts
import { mkdtemp, rm, writeFile } from "node:fs/promises";
import { join } from "node:path";
import { tmpdir } from "node:os";

import { afterEach, describe, expect, it } from "vitest";

import { askQuestion, explainLast, inspectFile, runCli } from "../src/cli.js";
import { applyMasking } from "../src/open-and-summarize.js";
import { StateStore } from "../src/state.js";
import { createCopilotTestUdbx } from "./support/create-test-udbx.js";

const tempDirs: string[] = [];

async function createTestFile(): Promise<string> {
  return createCopilotTestUdbx(await createTempDir());
}
```

Then replace every use of `HENAN_FILE` with `await createTestFile()` inside the test body.

- [x] **Step 3: Replace the unsupported sample test with a portable corrupt-file test**

Replace the final unsupported dataset test in `udbx-copilot/tests/cli.spec.ts` with:

```ts
  it("fails loudly on corrupt UDBX files", async () => {
    const store = await createStateStore();
    const corruptPath = join(await createTempDir(), "corrupt.udbx");
    await writeFile(corruptPath, "not a sqlite database", "utf8");

    await expect(inspectFile(corruptPath, store)).rejects.toThrow(
      /Failed to open UDBX file/
    );
  });
```

- [x] **Step 4: Run the focused CLI tests**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
npm test -- tests/cli.spec.ts
```

Expected: all `tests/cli.spec.ts` tests pass without reading `/Users/zhangyuting/github/udbx4x/data/henan.udbx` or `SampleData.udbx`.

- [x] **Step 5: Run the full local gate**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
npm run typecheck
npm test
npm run build
```

Expected: all three commands exit `0`.

## Task 3: 补齐独立仓库元数据

**Files:**
- Create: `udbx-copilot/AGENTS.md`
- Create: `udbx-copilot/.github/workflows/ci.yml`
- Create: `udbx-copilot/LICENSE`
- Modify: `udbx-copilot/package.json`
- Modify: `udbx-copilot/README.md`
- Test: `udbx-copilot/package.json`

- [x] **Step 1: Add `AGENTS.md`**

Create `udbx-copilot/AGENTS.md`:

```md
# AGENTS.md

本仓库是 `udbx-copilot` 的独立代码仓库。

## 交流语言

协作说明默认使用简体中文；代码、API、包名、命令和生态专有名词保持英文。

## 项目定位

`udbx-copilot` 是基于 `udbx4ts` 的本地优先 UDBX 检查和问答 CLI。它面向售前和开发者诊断场景，通过可审查的 `PlanV1` 执行只读查询。

## 边界

- 必须通过 `udbx4ts` SDK 读取 UDBX。
- 不复制 SQLite 系统表解析、GAIA、GeoText、CAD 或字段映射逻辑。
- 默认只读；任何未来写操作必须有显式输出路径和测试。
- 远程 planner 不可用时必须失败可见，并引导 inspect-first fallback。

## 常用命令

```bash
npm ci
npm run typecheck
npm test
npm run build
```
```

- [x] **Step 2: Add GitHub Actions CI**

Create `udbx-copilot/.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "24"
          cache: npm
      - run: npm ci
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
```

- [x] **Step 3: Add license**

Create `udbx-copilot/LICENSE` with the same license text used by the `udbx4x` organization. If no organization license has been selected at execution time, use MIT for this initial repository and record that choice in the first commit message body.

- [x] **Step 4: Update `package.json` repository metadata**

Modify `udbx-copilot/package.json`:

```json
{
  "name": "udbx-copilot",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "description": "Trustworthy CLI for UDBX inspection with reviewable query plans.",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/udbx4x/udbx-copilot.git"
  },
  "bugs": {
    "url": "https://github.com/udbx4x/udbx-copilot/issues"
  },
  "homepage": "https://github.com/udbx4x/udbx-copilot#readme",
  "files": [
    "dist",
    "README.md",
    "LICENSE"
  ],
  "bin": {
    "udbx-copilot": "./dist/cli.js"
  },
  "engines": {
    "node": ">=24.0.0"
  },
  "scripts": {
    "build": "tsup",
    "clean": "rimraf coverage dist .tsup",
    "typecheck": "tsc --noEmit",
    "test": "vitest run"
  },
  "dependencies": {
    "better-sqlite3": "^12.1.1",
    "udbx4ts": "file:../udbx4ts"
  },
  "devDependencies": {
    "@types/node": "^24.0.0",
    "rimraf": "^6.0.1",
    "tsup": "^8.5.0",
    "typescript": "^5.8.0",
    "vitest": "^3.2.0"
  }
}
```

Keep `"private": true` and `udbx4ts: "file:../udbx4ts"` for the first repository migration. Change `udbx4ts` to an npm semver dependency only in the later npm publish readiness task.

- [x] **Step 5: Update README repository section**

Add this section to `udbx-copilot/README.md`:

```md
## Repository status

`udbx-copilot` is managed as an independent repository under `github.com/udbx4x/udbx-copilot`.

During local workspace development it may live next to `../udbx4ts` and use:

```json
"udbx4ts": "file:../udbx4ts"
```

Before npm publication, replace that local file dependency with a released `udbx4ts` version range and run the full release gate.
```

- [x] **Step 6: Run metadata gate**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
npm run typecheck
npm test
npm run build
```

Expected: all three commands exit `0`.

## Task 4: 初始化并推送独立 Git 仓库

**Files:**
- Create: `udbx-copilot/.git`
- Create remote: `https://github.com/udbx4x/udbx-copilot.git`
- Commit: `feat: initialize udbx-copilot repository`

- [x] **Step 1: Remove generated outputs before first commit**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
npm run clean
rm -rf node_modules
```

Expected: `dist/`, `.tsup/`, `coverage/`, and `node_modules/` are absent.

- [x] **Step 2: Initialize Git repository**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
git init -b main
git status --short --ignored
```

Expected: source files are untracked; ignored output directories are not present.

- [x] **Step 3: Stage only source, config, docs, fixture and tests**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
git add \
  .gitignore \
  .github/workflows/ci.yml \
  AGENTS.md \
  LICENSE \
  README.md \
  fixtures/demo-fixtures.example.json \
  package.json \
  package-lock.json \
  src \
  tests \
  tsconfig.json \
  tsup.config.ts
git status --short
```

Expected: staged files do not include `dist/`, `.tsup/`, `coverage/` or `node_modules/`.

- [x] **Step 4: Commit initial repository**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
git commit -m "feat: initialize udbx-copilot repository"
```

Expected: initial commit succeeds.

- [x] **Step 5: Create GitHub repository and push**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
gh repo create udbx4x/udbx-copilot --public --source=. --remote=origin --push
```

Expected: remote repository exists at `https://github.com/udbx4x/udbx-copilot`, and local `main` tracks `origin/main`.

- [x] **Step 6: Verify independent repository state**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
git status --short --branch
git remote -v
```

Expected:

```text
## main...origin/main
```

and `origin` points to `https://github.com/udbx4x/udbx-copilot.git`.

## Task 5: 更新根仓库文档和工作区索引

**Files:**
- Modify: `/Users/zhangyuting/github/udbx4x/.gitignore`
- Modify: `/Users/zhangyuting/github/udbx4x/docs/architecture/tool-backlog.md`
- Modify: `/Users/zhangyuting/github/udbx4x/docs/guides/local-development.md`
- Modify: `/Users/zhangyuting/github/udbx4x/docs/superpowers/plans/2026-07-02-tool-ecosystem-m5-plan.md`
- Commit: `docs: record udbx-copilot repository migration`

- [x] **Step 1: Keep root ignoring the nested repository**

Verify `/Users/zhangyuting/github/udbx4x/.gitignore` still contains:

```gitignore
# Local dependency/build outputs in tool experiments
udbx-copilot/
udbx-copilot/node_modules/
udbx-copilot/dist/
```

Do not remove `udbx-copilot/`; the directory is now a nested independent repository.

- [x] **Step 2: Update tool backlog**

In `/Users/zhangyuting/github/udbx4x/docs/architecture/tool-backlog.md`, update the `udbx-copilot` section with:

```md
仓库状态：`udbx-copilot` 已作为独立仓库 `https://github.com/udbx4x/udbx-copilot` 管理。根 `udbx4x` 仓库只维护工具生态边界和路线图，不直接跟踪 CLI 源码。
```

- [x] **Step 3: Update local development guide**

In `/Users/zhangyuting/github/udbx4x/docs/guides/local-development.md`, update the `udbx-copilot` subsection with:

```md
`udbx-copilot` 是嵌套在工作区内的独立 Git 仓库。进入该目录后，Git 状态、提交和推送都在 `github.com/udbx4x/udbx-copilot` 仓库内完成；根仓库继续忽略 `udbx-copilot/`。
```

- [x] **Step 4: Close the M5 copilot versioning blocker**

In `/Users/zhangyuting/github/udbx4x/docs/superpowers/plans/2026-07-02-tool-ecosystem-m5-plan.md`, append under Task 3 execution record:

```md
- 版本化阻塞已解除：`udbx-copilot` 已初始化为独立仓库 `https://github.com/udbx4x/udbx-copilot`，根仓库继续只记录工具生态边界和计划。
```

- [x] **Step 5: Verify root diff**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
git status --short --branch
git diff --stat
```

Expected: root diff only includes `.gitignore` if comments changed, `docs/architecture/tool-backlog.md`, `docs/guides/local-development.md`, and `docs/superpowers/plans/2026-07-02-tool-ecosystem-m5-plan.md`.

- [x] **Step 6: Commit and push root documentation**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
git add .gitignore docs/architecture/tool-backlog.md docs/guides/local-development.md docs/superpowers/plans/2026-07-02-tool-ecosystem-m5-plan.md
git commit -m "docs: record udbx-copilot repository migration"
git push origin main
```

Expected: root `main` is clean and pushed.

## Task 6: Post-migration verification

**Files:**
- Read: `/Users/zhangyuting/github/udbx4x`
- Read: `/Users/zhangyuting/github/udbx4x/udbx-copilot`

- [x] **Step 1: Verify nested repository behavior**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x
git status --short --branch
git -C udbx-copilot status --short --branch
```

Expected:

```text
## main...origin/main
## main...origin/main
```

The first line is root `udbx4x`; the second line is nested `udbx-copilot`.

- [x] **Step 2: Verify CI-equivalent local gate after clean install**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
npm ci
npm run typecheck
npm test
npm run build
```

Expected: all commands exit `0`.

- [x] **Step 3: Verify no generated files are tracked**

Run:

```bash
cd /Users/zhangyuting/github/udbx4x/udbx-copilot
git ls-files dist node_modules .tsup coverage
```

Expected: no output.

- [x] **Step 4: Verify GitHub remote is readable**

Run:

```bash
gh repo view udbx4x/udbx-copilot --json nameWithOwner,visibility,url
```

Expected JSON includes:

```json
{
  "nameWithOwner": "udbx4x/udbx-copilot",
  "visibility": "PUBLIC",
  "url": "https://github.com/udbx4x/udbx-copilot"
}
```


## Execution Record

- 2026-07-05: 已创建迁移前备份 `/tmp/udbx-copilot-pre-migration.tar.gz`。
- 2026-07-05: 已将 `udbx-copilot` 初始化为独立 Git 仓库并推送到 `https://github.com/udbx4x/udbx-copilot`。
- 2026-07-05: 已将测试从本机绝对路径样本改为测试内生成临时 UDBX 文件。实际实现使用 `udbx4ts` 公开 `UdbxDataSource` API 和测试内 `node:sqlite` 驱动，避免依赖 `udbx4ts/electron` 当前创建文件路径上的 `better-sqlite3` 非查询语句问题。
- 2026-07-05: 已切换为发布版 `udbx4ts` npm 依赖，使独立仓库 CI 可自行安装。
- 2026-07-05: 已更新根仓库工具 backlog、本地开发指南和 M5 计划，明确根仓库只记录边界，源码由独立仓库管理。
- 2026-07-05: GitHub Actions `CI` 已在 `udbx4x/udbx-copilot` `main` push 上通过。

## Self-Review

- Spec coverage: 本计划覆盖独立仓库初始化、可移植测试夹具、仓库元数据、GitHub remote、根仓库文档更新和迁移后验证。
- Placeholder scan: 本计划没有使用 TBD 或 TODO；唯一需要执行时确认的是组织许可证，如果组织没有既定许可则明确使用 MIT。
- Type consistency: 测试夹具函数名 `createCopilotTestUdbx`、导入路径 `./support/create-test-udbx.js`、测试命令和仓库路径前后一致。
