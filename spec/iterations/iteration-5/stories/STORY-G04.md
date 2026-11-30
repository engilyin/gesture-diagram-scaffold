---
id: STORY-G04
title: "Add command gestures (scribble-to-delete, lasso selection)"
iteration: 5
phase: 2
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-G03]
status: done
---

## Story

**As a** diagram author,  
**I want** to scribble over a shape to delete it and draw a loop around multiple shapes to select them,  
**So that** I can edit quickly using only natural gestures.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-g04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYG04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Drawing a fast zig-zag scribble over a shape and releasing selects that shape for deletion; the palette confirms with a "Delete?" action.

**SC-2:** Drawing a closed loop around multiple shapes selects them all (lasso selection).

**SC-3:** Both gestures are undoable.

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
git add . && git commit -m "feat(STORY-G04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
