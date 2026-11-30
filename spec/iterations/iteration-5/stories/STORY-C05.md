---
id: STORY-C05
title: "Add marquee (drag-box) selection and keyboard navigation"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,  
**I want** to drag-select multiple shapes at once and navigate with the keyboard,  
**So that** I can select and manipulate groups of elements without manually shift-clicking each one.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-c05.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYC05(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Dragging on an empty canvas area draws a selection rectangle; shapes fully inside are selected when the drag ends.

**SC-2:** Arrow keys nudge the selected element(s) by one grid unit; Shift+Arrow nudges by a larger step.

**SC-3:** Tab/Shift+Tab cycles focus through shapes in order.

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
git add . && git commit -m "feat(STORY-C05): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
