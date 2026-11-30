---
id: STORY-HC01
title: "Add container shapes with child ownership and auto-size"
iteration: 5
phase: 0
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-07]
status: done
---

## Story

**As a** diagram author,  
**I want** to create container shapes (frames/swimlanes) that own child shapes and auto-resize around them,  
**So that** I can visually group elements into bounded domains.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-hc01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYHC01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A container shape type is available; creating shapes inside it or dragging shapes into it re-parents them.

**SC-2:** The container auto-resizes to wrap all children with configurable padding.

**SC-3:** Moving the container moves all children; deleting the container asks whether to delete or release children.

**SC-4:** Container and children are stored with parent references in the YAML model.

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
git add . && git commit -m "feat(STORY-HC01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
