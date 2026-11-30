---
id: STORY-C02
title: "Add snap-to-grid and snap-to-shapes behavior"
iteration: 5
phase: 0
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,  
**I want** shapes to snap to a grid and to edges/centers of other shapes when I move them,  
**So that** my diagrams stay aligned and look professional without manual effort.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-c02.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYC02(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Given snap-to-grid is enabled, when a shape is moved or placed, it aligns to the nearest grid point.

**SC-2:** Given a shape is dragged near another shape's edge or center, a smart guide appears and the moving shape snaps to the alignment guide.

**SC-3:** Snap can be temporarily disabled by holding a modifier key (e.g. Alt).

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
git add . && git commit -m "feat(STORY-C02): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
