---
id: STORY-LY04
title: "Cross-layer connector rendering and hidden-endpoint indicator"
iteration: 5
phase: 3
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-LY01, STORY-CN07]
status: done
---

## Story

**As a** diagram author,  
**I want** connectors to remain visible when they cross layers, and to see an indicator when an endpoint is on a hidden layer,  
**So that** cross-layer relationships are clear and I never lose track of connections.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-ly04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYLY04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Connectors between visible shapes on different layers render normally.

**SC-2:** If a connector endpoint's layer is hidden, the connector is hidden and a small "hidden connection" dot indicator appears on the visible endpoint.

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
git add . && git commit -m "feat(STORY-LY04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
