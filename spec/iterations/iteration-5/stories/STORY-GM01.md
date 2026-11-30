---
id: STORY-GM01
title: "Implement hover-zone gizmo system (resize / rotate / connect zones)"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-CN01]
status: done
---

## Story

**As a** diagram author,  
**I want** contextual gizmos to appear based on where I hover over a shape,  
**So that** I can resize, rotate, or connect without clicking through a toolbar.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-gm01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYGM01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Hovering over a shape corner shows resize cursor and handles; dragging resizes.

**SC-2:** Hovering just outside a shape corner shows rotate cursor; dragging rotates the shape.

**SC-3:** Hovering over a shape's edge midpoint shows the connect-port cursor.

**SC-4:** Cursor changes accurately reflect the active zone.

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
git add . && git commit -m "feat(STORY-GM01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
