---
id: STORY-FIX03
title: "Add ellipse, diamond, and text-block shape types"
iteration: 5
phase: 0
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-03]
status: done
---

## Story

**As a** diagram author,  
**I want** to draw ovals, diamonds (decision nodes), and text blocks,  
**So that** I can build standard flowcharts and diagrams with the correct symbols.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-fix03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYFIX03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** `createEllipse(x, y, w, h)` creates a shape with `kind: "ellipse"` rendered as an SVG `<ellipse>`.

**SC-2:** `createDiamond(x, y, w, h)` creates a shape with `kind: "diamond"` rendered as a rotated rectangle / polygon.

**SC-3:** `createText(x, y, w, h)` creates a shape with `kind: "text"` rendered as a transparent rectangle — immediately entering text edit mode.

**SC-4:** All three shapes are available in the shape picker (FIX01) and are selectable, moveable, resizable, and deletable.

**SC-5:** Gesture recognizer attempts to recognize ellipses (closed oval strokes) and diamonds (4-corner closed strokes) in addition to rectangles.

**SC-6:** YAML model stores these as `kind: ellipse`, `kind: diamond`, `kind: text` — never as `ink`.

## Mandatory Rules (Inline)

1. Preserve compatibility with existing saved documents.
2. Keep TypeScript strict typing; no `any`.
3. Reuse existing editor abstractions and helpers.
4. Add focused automated tests for changed behavior.
5. Keep UI behavior keyboard and pointer accessible.
6. Avoid unrelated refactors in the same commit.
7. Keep serialization/deserialization round-trip stable.
8. Update only impacted modules and tests.
9. Maintain lint/test/build passing.
10. Follow dependency order before implementation.

## Validation Commands

```bash
npm run lint
npm test -- --run
npm run build
```

## Commit Command

```bash
git add . && git commit -m "feat(STORY-FIX03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
