---
id: STORY-C01
title: "Add undo/redo with keyboard shortcuts"
iteration: 5
phase: 0
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,  
**I want** to undo and redo every action using Ctrl+Z / Ctrl+Y,  
**So that** I can recover from mistakes, bad recognitions, and accidental deletions.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-c01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYC01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Given an edit has been made, when Ctrl+Z is pressed, the last action is reversed and the canvas reflects the previous state.

**SC-2:** Given an undo has been applied, when Ctrl+Y or Ctrl+Shift+Z is pressed, the action is re-applied.

**SC-3:** The undo/redo buttons in the toolbar reflect the current stack state (enabled/disabled).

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
git add . && git commit -m "feat(STORY-C01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
