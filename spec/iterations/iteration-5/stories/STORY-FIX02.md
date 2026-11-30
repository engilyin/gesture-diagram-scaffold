---
id: STORY-FIX02
title: "Fix gesture recognition to always place a shape (lower thresholds)"
iteration: 5
phase: 1
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-FIX03]
status: done
---

## Story

**As a** diagram author,  
**I want** drawing any stroke on empty canvas to always produce a clean diagram shape,  
**So that** I never get stuck in a blocking confirmation dialog just because my freehand drawing wasn't perfect.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-fix02.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYFIX02(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A stroke that could plausibly be any diagram shape (rect, ellipse, diamond, line) always results in a clean shape being placed on canvas — the fallback "ink blob" path is only used if the stroke is trivially short (< 20px bounding box) or explicitly requested via the shape picker.

**SC-2:** Recognition threshold for auto-placement is lowered to 0.40 (instead of 0.75); the shape picker handles the "wrong guess" recovery.

**SC-3:** `evaluateAmbiguity` is simplified: its sole responsibility is to rank alternatives for the shape picker; it no longer acts as a gate that sends strokes to the ink fallback.

**SC-4:** The condition `shouldConfirmFallback` is replaced by `shouldShowShapePicker` (always true for valid strokes); the blocking panel is eliminated.

**SC-5:** Existing gesture recognition tests still pass with updated threshold expectations.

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
git add . && git commit -m "feat(STORY-FIX02): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
