---
id: STORY-GM03
title: "Add element lock/unlock per shape, group, and layer"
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
**I want** to lock individual shapes or entire layers so they cannot be accidentally moved,  
**So that** background or reference elements stay put while I work.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-gm03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYGM03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** The palette for a selected shape includes "Lock" and "Unlock" actions.

**SC-2:** Locked shapes cannot be moved, resized, or deleted by direct manipulation; they are visually distinguished (lock icon overlay).

**SC-3:** Lock state is persisted in the YAML model.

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
git add . && git commit -m "feat(STORY-GM03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
