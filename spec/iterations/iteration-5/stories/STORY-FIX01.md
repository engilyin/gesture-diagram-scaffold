---
id: STORY-FIX01
title: "Replace blocking fallback panel with an inline floating shape picker"
iteration: 5
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-FIX02, STORY-FIX03]
status: done
---

## Story

**As a** diagram author,  
**I want** a small floating popup near my stroke that shows shape type options and colors,  
**So that** I can instantly choose what shape my gesture becomes — without a blocking banner interrupting my flow.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-fix01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYFIX01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** After any stroke, a small floating panel appears directly next to the placed (or tentative) shape — not as a top banner. It contains icon buttons for each available shape type (rect, oval, diamond, text, line, ink).

**SC-2:** The recognized shape type is pre-selected/highlighted in the picker. Clicking a different type replaces the shape immediately.

**SC-3:** A row of 5–6 color swatches is shown; clicking one applies the color to the shape.

**SC-4:** Clicking outside the picker or pressing Escape dismisses it and keeps the current shape.

**SC-5:** "Keep as Ink" is a small secondary option (last in the picker), not a prominent button. Choosing it replaces the placed shape with the raw stroke.

**SC-6:** The old `GestureFallbackPanel` component is removed.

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
git add . && git commit -m "feat(STORY-FIX01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
