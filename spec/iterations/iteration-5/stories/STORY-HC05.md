---
id: STORY-HC05
title: "Add outline/tree view panel for layer → group → shape hierarchy"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-LY01, STORY-HC01]
status: done
---

## Story

**As a** diagram author,  
**I want** an outline panel showing the entire document tree (layers → groups → shapes),  
**So that** I can navigate, rename, reorder, and hide/lock elements from a structured list view.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-hc05.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYHC05(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** An outline panel lists all layers with collapsible children (groups → shapes).

**SC-2:** Clicking an item in the outline selects it on the canvas.

**SC-3:** Dragging items in the outline reorders or reparents them.

**SC-4:** Outline rows have inline visibility/lock toggles and a search/filter field.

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
git add . && git commit -m "feat(STORY-HC05): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
