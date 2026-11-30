---
id: STORY-CN03
title: "Add drag-to-create-target flow (drop on empty canvas creates a new node)"
iteration: 5
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-CN02]
status: done
---

## Story

**As a** diagram author,  
**I want** to drag a connector onto empty canvas and have the palette appear so I can create the target shape,  
**So that** I can build diagrams by extending flows without first placing shapes.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-cn03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYCN03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Dropping an active connector on empty canvas places a placeholder shape and opens the palette with shape-type options.

**SC-2:** Choosing a shape type from the palette converts the placeholder and finalizes the connector.

**SC-3:** The new shape's position is where the drag ended, adjusted to align to the grid.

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
git add . && git commit -m "feat(STORY-CN03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
