---
id: STORY-LB02
title: "Add image loading and use as shape fill or standalone node"
iteration: 5
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-LB01]
status: done
---

## Story

**As a** diagram author,  
**I want** to import images by drag-drop, paste, or file upload and use them inside shapes or as standalone nodes,  
**So that** I can annotate diagrams with screenshots, logos, or icons.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-lb02.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYLB02(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Dragging or pasting an image file onto the canvas creates a standalone image node.

**SC-2:** An image can be set as the fill/background of any shape via the palette.

**SC-3:** Images are stored by content hash reference in the YAML document.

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
git add . && git commit -m "feat(STORY-LB02): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
