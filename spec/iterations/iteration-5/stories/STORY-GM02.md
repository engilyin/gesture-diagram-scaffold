---
id: STORY-GM02
title: "Add rotate gizmo with snap angles"
iteration: 5
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-GM01]
status: done
---

## Story

**As a** diagram author,  
**I want** to rotate shapes by dragging a rotate handle with angle snapping,  
**So that** I can place rotated shapes that look clean and consistent.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-gm02.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYGM02(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Dragging the rotate handle outside a shape's corner rotates the shape freely.

**SC-2:** Holding Shift snaps rotation to 15-degree increments.

**SC-3:** Rotation angle is stored in the YAML model and restored on load.

**SC-4:** Connected connectors re-route when a connected shape is rotated.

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
git add . && git commit -m "feat(STORY-GM02): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
