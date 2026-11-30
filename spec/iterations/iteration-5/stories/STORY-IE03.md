---
id: STORY-IE03
title: "Improve draw.io import fidelity (layers, groups, compressed XML)"
iteration: 5
phase: 0
agent: solution-architect
project: gesture-diagram
points: 5
dependencies: [STORY-10]
status: done
---

## Story

**As a** diagram author,  
**I want** richer draw.io import (layers, groups, compressed files),  
**So that** complex draw.io diagrams import with their structure intact.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-ie03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYIE03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Compressed draw.io files (base64 + deflate) are detected and decompressed before parsing.

**SC-2:** draw.io layers map to diagram layers.

**SC-3:** draw.io groups and containers map to grouped elements.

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
git add . && git commit -m "feat(STORY-IE03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
