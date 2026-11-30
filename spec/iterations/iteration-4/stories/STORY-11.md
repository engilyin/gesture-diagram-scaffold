---
id: STORY-11
title: "Export to SVG and PNG with explicit fidelity reporting"
iteration: 4
phase: 1
agent: solution-architect
project: gesture-diagram
points: 3
dependencies: [STORY-08]
status: preprocessed
---

## Story

**As a** diagram author,  
**I want** to export diagrams as SVG and PNG,  
**So that** I can share diagrams outside the editor.

## Context

Current persistence is internal-focused. This story adds outward-facing exports while documenting fidelity gaps and keeping export behavior deterministic.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Export | `src/editor/export/svg.ts` | Generate SVG content from document model |
| Export | `src/editor/export/png.ts` | Rasterize view to PNG blob |
| Export | `src/editor/export/fidelity.ts` | Export fidelity report generation |
| Test | `src/editor/__tests__/export.test.ts` | SVG/PNG export behavior tests |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/DocumentPersistenceControls.tsx` | Add export options and user actions |
| `src/components/EditorSurface.tsx` | Wire export workflow and feedback |
| `src/editor/index.ts` | Export new export APIs |

## Code Skeleton

```ts
// src/editor/export/svg.ts
import type { DiagramDocument } from '../types';

export function exportSvg(document: DiagramDocument): string {
  return '<svg xmlns="http://www.w3.org/2000/svg"></svg>';
}
```

## Acceptance Criteria

**SC-1: SVG export**
- Given an editable diagram
- When the user exports to SVG
- Then a valid SVG is generated preserving visible diagram content

**SC-2: PNG export**
- Given a diagram ready for export
- When user chooses PNG
- Then a PNG is generated with expected dimensions and visual state

## Mandatory Rules (Inline)

1. Keep export logic independent from React components.
2. Include fidelity report for unsupported export features.
3. Preserve element ordering/layer semantics in SVG.
4. Avoid lossy coordinate transforms without explicit handling.
5. No `any` in export contracts.
6. Ensure PNG export uses deterministic canvas sizing.
7. Surface export failures with actionable error messages.
8. Keep exports local-only with no backend dependency.
9. Add tests for both format paths.
10. Do not regress existing YAML persistence workflows.

## Validation Commands

```bash
npx prettier --write src/
npx eslint src/
npx tsc --noEmit
npx vitest run
npm run build
```

## Commit Command

```bash
git add . && git commit -m "feat(STORY-11): add svg and png export workflows"
```

## Definition of Done

- [ ] SVG export path implemented
- [ ] PNG export path implemented
- [ ] Fidelity reporting exposed
- [ ] Export tests pass
- [ ] Lint/test/build gates pass
