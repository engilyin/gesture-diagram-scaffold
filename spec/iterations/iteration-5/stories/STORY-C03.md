---
id: STORY-C03
title: "Add clipboard operations (copy/cut/paste/duplicate)"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-07]
status: done
---

## Story

**As a** diagram author,  
**I want** to copy, cut, paste, and duplicate shapes using standard keyboard shortcuts,  
**So that** I can reuse elements and build diagrams faster.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-c03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYC03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Given a shape is selected, Ctrl+C copies it, Ctrl+X cuts it, and Ctrl+V pastes a copy offset from the original.

**SC-2:** Given a shape is selected, Ctrl+D duplicates it in-place with a small offset.

**SC-3:** Pasted/duplicated shapes have new stable IDs and are immediately selected.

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
git add . && git commit -m "feat(STORY-C03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
