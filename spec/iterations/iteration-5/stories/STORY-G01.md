---
id: STORY-G01
title: "Expand recognized shape vocabulary (ellipse, diamond, text, triangle)"
iteration: 5
phase: 0
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-03]
status: done
---

## Story

**As a** diagram author,  
**I want** to draw ellipses, diamonds, text blocks, and triangles by gesture,  
**So that** I can create flowcharts and diagrams without selecting tools.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-g01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYG01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Drawing a closed, roughly oval stroke recognizes as an ellipse/circle and places a clean ellipse.

**SC-2:** Drawing a closed, roughly diamond-shaped stroke (rotated square) recognizes as a diamond and places it.

**SC-3:** Drawing a quick horizontal scribble or tapping empty space opens an inline text element for immediate typing.

**SC-4:** Recognition accuracy for the full 6-shape set (rect, ellipse, diamond, triangle, line, text) is ≥ 85% on a recorded test corpus.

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
git add . && git commit -m "feat(STORY-G01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
