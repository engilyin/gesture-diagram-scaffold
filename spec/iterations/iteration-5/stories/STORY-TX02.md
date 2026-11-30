---
id: STORY-TX02
title: "Add text alignment and position control"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-TX01]
status: done
---

## Story

**As a** diagram author,  
**I want** text inside a shape to align where I tell it to,  
**So that** I can place title text at the top, descriptions in the middle, and labels anywhere.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-tx02.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYTX02(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** The palette for a selected shape offers horizontal (left/center/right) and vertical (top/middle/bottom) text alignment options.

**SC-2:** Clicking inside the shape near a corner aligns text to that corner (top-left → top-left align) as spec'd in FR-MAN-5.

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
git add . && git commit -m "feat(STORY-TX02): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
