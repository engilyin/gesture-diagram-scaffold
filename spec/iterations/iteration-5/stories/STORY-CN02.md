---
id: STORY-CN02
title: "Implement drag-to-connect between shapes with route rendering"
iteration: 5
phase: 1
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-CN01]
status: done
---

## Story

**As a** diagram author,  
**I want** to drag from a port on one shape and drop it on another shape to create a connector,  
**So that** I can build connected diagrams with correctly routed edges.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-cn02.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYCN02(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Dragging from a port renders a live connector preview that follows the cursor.

**SC-2:** Dropping on a valid target shape connects the two shapes; the connector is stored with `connector.fromId` and `connector.toId` in the YAML model.

**SC-3:** Dragging with an active connector over valid targets highlights them.

**SC-4:** The connector follows the default routing (straight) and stays connected when either shape is moved.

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
git add . && git commit -m "feat(STORY-CN02): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
