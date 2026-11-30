---
id: STORY-HC03
title: "Add container auto-layout (row/column/grid)"
iteration: 5
phase: 1
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-HC01]
status: done
---

## Story

**As a** diagram author,  
**I want** a container to automatically arrange its children in rows, columns, or a grid,  
**So that** I can build neat structured layouts without manually positioning each child.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-hc03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYHC03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A container can be set to a layout mode (free, row, column, grid) via the palette.

**SC-2:** In row/column/grid mode, children are automatically positioned; adding or removing children triggers a re-layout.

**SC-3:** Layout changes are undoable.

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
git add . && git commit -m "feat(STORY-HC03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
