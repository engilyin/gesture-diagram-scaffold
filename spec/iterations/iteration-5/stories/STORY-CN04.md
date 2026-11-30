---
id: STORY-CN04
title: "Add orthogonal connector routing with obstacle avoidance"
iteration: 5
phase: 2
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-CN02]
status: done
---

## Story

**As a** diagram author,  
**I want** connectors to route around shapes and align to a grid,  
**So that** my diagrams are readable without manually adjusting every connector.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-cn04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYCN04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A connector can be configured as "straight", "orthogonal", or "curved" via the palette.

**SC-2:** Orthogonal connectors route with right-angle bends and avoid overlapping connected shapes.

**SC-3:** Moving a connected shape re-routes the connector automatically.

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
git add . && git commit -m "feat(STORY-CN04): implement backlog story"
```

## Definition of Done

- [x] Acceptance criteria implemented
- [x] Tests added/updated and passing
- [x] Lint/test/build pass
- [x] Story ready for PR review
