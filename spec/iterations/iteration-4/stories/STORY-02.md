---
id: STORY-02
title: "Support large-diagram performance with viewport culling and layout-aware rendering"
iteration: 4
phase: 1
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-01]
status: preprocessed
---

## Story

**As a** diagram author,  
**I want** the editor to remain responsive on large diagrams,  
**So that** panning, zooming, and editing remain smooth.

## Context

The current editor renders all elements directly and lacks viewport-aware culling. This story introduces culling and performance-focused rendering paths to keep interaction responsive as element counts grow.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Performance | `src/editor/culling.ts` | Visible-region filtering and viewport-window helpers |
| Test | `src/editor/__tests__/culling.test.ts` | Unit tests for visibility and culling behavior |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/EditorSurface.tsx` | Render only viewport-relevant elements and preserve interactions |
| `src/editor/viewport.ts` | Add helper APIs for culling bounds and expansion windows |

## Code Skeleton

```ts
// src/editor/culling.ts
import type { DiagramElement } from './types';
import type { ViewState } from './viewport';

export function getVisibleElements(elements: DiagramElement[], view: ViewState): DiagramElement[] {
  return elements;
}
```

## Acceptance Criteria

**SC-1: Rendering remains smooth**
- Given a diagram with thousands of elements
- When the user pans, zooms, and drags
- Then interaction remains within the defined responsiveness budget

**SC-2: Virtualized behavior**
- Given many offscreen elements
- When the viewport changes
- Then only relevant regions are rendered and offscreen elements do not block interaction

## Mandatory Rules (Inline)

1. Preserve current selection behavior while culling.
2. Do not mutate the original element array.
3. Keep culling pure and deterministic.
4. No `any` in performance helpers.
5. Include safety padding around viewport bounds.
6. Keep line/connector hit testing accurate after culling.
7. Avoid introducing layout thrash in React rendering.
8. Maintain keyboard and pointer accessibility behavior.
9. Add tests for empty and high-density element sets.
10. Ensure no regressions to existing gesture creation flow.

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
git add . && git commit -m "feat(STORY-02): add viewport culling for large-diagram performance"
```

## Definition of Done

- [ ] Culling is applied to element rendering
- [ ] Interaction remains functionally correct for selection and editing
- [ ] Performance tests/benchmarks are documented
- [ ] Lint/test/build gates pass
