---
id: STORY-G05
title: "Build gesture accuracy test corpus and harness"
iteration: 5
phase: 1
agent: qa-engineer
project: gesture-diagram
points: 3
dependencies: [STORY-G01]
status: done
---

## Story

**As a** developer,  
**I want** a labeled corpus of recorded strokes and an accuracy harness,  
**So that** recognition improvements can be measured and regressions detected automatically.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-g05.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYG05(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** At least 50 labeled strokes per shape type (rect, ellipse, diamond, triangle, line, text) are recorded and committed.

**SC-2:** A vitest-based accuracy harness runs over the corpus and reports top-1 hit rate; a 85% threshold is enforced.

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
git add . && git commit -m "feat(STORY-G05): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
