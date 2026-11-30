---
id: STORY-LY01
title: "Implement layer panel (create, rename, reorder, toggle visibility/lock)"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-07]
status: done
---

## Story

**As a** diagram author,  
**I want** a layer panel where I can create, reorder, rename, and toggle layers,  
**So that** I can organize complex diagrams into separate, controllable visual planes.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-ly01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYLY01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A layer panel lists all layers; each row has visibility, lock, and color-tag controls.

**SC-2:** Layers can be created, renamed inline, reordered by drag, and deleted (with a confirmation if they have content).

**SC-3:** All changes persist in the YAML model and restore on load.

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
git add . && git commit -m "feat(STORY-LY01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
