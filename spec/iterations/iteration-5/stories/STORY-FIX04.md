---
id: STORY-FIX04
title: "Redesign context palette as a shape customizer (type, color, style)"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-FIX03]
status: done
---

## Story

**As a** diagram author,  
**I want** the context palette to show the current shape type, a color picker, and style options,  
**So that** I can customize any placed shape in one click without hunting through menus.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-fix04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYFIX04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** The context palette for a selected shape shows: shape type icon buttons (to convert the shape), a row of color swatches, and a style toggle (filled / outlined / dashed border).

**SC-2:** Clicking a different shape type icon converts the selected shape while preserving its position, size, text, and connections.

**SC-3:** Clicking a color swatch immediately changes the shape's fill/stroke color; the color is persisted in the YAML model.

**SC-4:** "Style" action is replaced by explicit visual toggles; there is no hidden cycling behavior.

**SC-5:** The palette still contains Duplicate and Delete as secondary actions.

**SC-6:** The palette is positioned adjacent to the selected shape (floating, not in a fixed sidebar location).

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
git add . && git commit -m "feat(STORY-FIX04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
