---
id: STORY-TX01
title: "Add inline text editing inside shapes (click-to-type)"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,  
**I want** to double-click any shape to type a label directly inside it,  
**So that** I can name every element without a separate text tool or property panel.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-tx01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYTX01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Double-clicking a shape enters edit mode; a cursor appears inside the shape and the user can type.

**SC-2:** Pressing Enter or clicking outside exits edit mode and persists the label in the YAML model.

**SC-3:** The label is rendered centered inside the shape by default and wraps if it exceeds the shape width.

**SC-4:** A newly drawn shape immediately enters text edit mode after recognition (opt-in, can be dismissed with Escape).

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
git add . && git commit -m "feat(STORY-TX01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
