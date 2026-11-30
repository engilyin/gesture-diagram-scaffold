---
id: STORY-CN01
title: "Render connection ports on shapes and hover-activate them"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,  
**I want** to see connection ports appear on a shape when I hover over it,  
**So that** I know where I can start a connector without trial and error.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-cn01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYCN01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Hovering a shape shows 4 port handles (top, right, bottom, left) at its edge midpoints.

**SC-2:** Port handles are styled distinctly from resize handles; they are at least 12px touch targets.

**SC-3:** Port positions are stored in the shape type definition and can be overridden per shape.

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
git add . && git commit -m "feat(STORY-CN01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
