# udbx4go-viewer Spatial Preview PoC Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and verify a narrow spatial preview PoC for `udbx4go-viewer` that proves the renderer-neutral data contract, backend preview limits, and frontend OpenLayers/MapLibre adapter boundary.

**Architecture:** The Go viewer backend exposes spatial summary and preview APIs backed by `udbx4go` SDK feature reads. The React frontend receives renderer-neutral `PreviewFeature` objects and validates OpenLayers / MapLibre adapter boundaries through typed adapters and build checks. A PoC report records measured results and the next decision.

**Tech Stack:** Go, Wails v2 backend bindings, React, TypeScript, OpenLayers, MapLibre GL JS, local UDBX samples.

---

### Task 1: Backend Spatial Preview Contract

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/app_test.go`
- Modify: `udbx4go/cmd/udbx4go-viewer/app.go`

- [x] **Step 1: Write failing backend tests**

Add tests that call `GetDatasetSpatialSummary`, `LoadSpatialPreview`, and assert tabular unsupported behavior.

- [x] **Step 2: Run backend test and verify failure**

Run: `cd udbx4go/cmd/udbx4go-viewer && go test ./...`

Expected: FAIL because spatial preview methods/types do not exist.

- [x] **Step 3: Implement minimal backend contract**

Add `BoundingBoxDTO`, `SpatialSummaryDTO`, `SpatialPreviewRequestDTO`, `PreviewGeometryDTO`, `PreviewFeatureDTO`, `SpatialPreviewDTO`, `GetDatasetSpatialSummary`, and `LoadSpatialPreview` to `app.go`.

- [x] **Step 4: Run backend tests and verify pass**

Run: `cd udbx4go/cmd/udbx4go-viewer && go test ./...`

Expected: PASS.

### Task 2: Frontend Renderer Adapter Boundary

**Files:**
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/package.json`
- Modify: `udbx4go/cmd/udbx4go-viewer/frontend/package-lock.json`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/types.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/SpatialRendererAdapter.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/OpenLayersSpatialRendererAdapter.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/MapLibreSpatialRendererAdapter.ts`
- Create: `udbx4go/cmd/udbx4go-viewer/frontend/src/spatial/adapterSmoke.ts`

- [x] **Step 1: Add OpenLayers and MapLibre dependencies**

Run: `cd udbx4go/cmd/udbx4go-viewer/frontend && npm install ol maplibre-gl`

- [x] **Step 2: Write adapter contract and smoke entry**

Create TypeScript files defining a renderer-neutral adapter interface and two minimal implementations.

- [x] **Step 3: Run frontend build**

Run: `cd udbx4go/cmd/udbx4go-viewer/frontend && npm run build`

Expected: PASS, proving both renderer SDKs compile inside the Wails/Vite frontend.

### Task 3: PoC Report and Decision Record

**Files:**
- Create: `docs/superpowers/reports/2026-07-07-udbx-viewer-spatial-preview-poc-report.md`
- Modify: `docs/superpowers/plans/2026-07-07-udbx-viewer-spatial-preview-poc-plan.md`

- [x] **Step 1: Record verification results**

Write the backend and frontend command results, API boundary, and observed risks.

- [x] **Step 2: Record next decision**

State whether OpenLayers remains the first implementation candidate, whether MapLibre remains a second candidate, and what must be implemented before UI integration.

- [x] **Step 3: Run final verification**

Run:

```bash
cd udbx4go/cmd/udbx4go-viewer && go test ./...
cd udbx4go/cmd/udbx4go-viewer/frontend && npm run build
```

Expected: both commands exit 0.
