---
id: STORY-LB01
title: "Add shape library browser panel and basic built-in library"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-TX01]
status: done
---

## Story

**As a** diagram author,  
**I want** to browse a panel of library shapes and drag them onto the canvas,  
**So that** I can place complex shapes without drawing them from scratch.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-lb01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYLB01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A library panel shows searchable categories of shapes (Basic Shapes, Flowchart, etc.).

**SC-2:** Dragging a shape from the library panel onto the canvas places it as a diagram element.

**SC-3:** The built-in library includes at least 20 commonly-used shapes across 2 categories.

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
git add . && git commit -m "feat(STORY-LB01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
