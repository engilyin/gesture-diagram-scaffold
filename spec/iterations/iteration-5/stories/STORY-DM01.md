---
id: STORY-DM01
title: "Introduce operations-based mutation model (all edits as serializable ops)"
iteration: 5
phase: 1
agent: tech-lead
project: gesture-diagram
points: 8
dependencies: [STORY-08, STORY-C01]
status: done
---

## Story

**As a** developer preparing for collaboration,  
**I want** all model mutations to go through a typed, serializable op layer,  
**So that** the collaboration adapter and history system have a stable foundation.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-dm01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYDM01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** All shape create/delete/move/resize/style changes are expressed as `Op` objects (set-property, create, delete, reparent, reorder, text-edit, asset-ref).

**SC-2:** Ops are applied through a single `applyOp(op)` function; no direct model mutation outside this path.

**SC-3:** The undo stack is implemented as a list of inverse ops.

**SC-4:** Ops are serializable to JSON (required for future collaboration).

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
git add . && git commit -m "feat(STORY-DM01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
