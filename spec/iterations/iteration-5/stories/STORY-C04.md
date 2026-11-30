---
id: STORY-C04
title: "Add minimap and fit-to-content navigation"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-02]
status: done
---

## Story

**As a** diagram author,  
**I want** a minimap showing my position on the canvas and a "fit to content" button,  
**So that** I never lose my diagram when working on large canvases.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-c04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYC04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A minimap in a corner of the canvas shows all elements and a viewport indicator; clicking/dragging the minimap pans the viewport.

**SC-2:** A "Fit to content" button resets the viewport to show all elements at the maximum zoom that fits the canvas.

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
git add . && git commit -m "feat(STORY-C04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
