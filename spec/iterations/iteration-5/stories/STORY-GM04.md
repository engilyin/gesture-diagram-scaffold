---
id: STORY-GM04
title: "Add touch-friendly gizmo targets (≥44px, tap-zone mode)"
iteration: 5
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-GM01]
status: done
---

## Story

**As a** tablet user,  
**I want** gizmos to be large enough to tap accurately and activate correctly via tap zones,  
**So that** I can edit diagrams on a large-screen touch device without a mouse.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-gm04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYGM04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** All interactive gizmo handles are at least 44×44px touch targets.

**SC-2:** Tapping a shape reveals large touch-gizmo handles around its perimeter; tapping a corner zone triggers resize mode.

**SC-3:** Double-tap on a shape starts inline text editing.

**SC-4:** Two-finger pinch zooms the canvas; one-finger drag on empty canvas pans.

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
git add . && git commit -m "feat(STORY-GM04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
