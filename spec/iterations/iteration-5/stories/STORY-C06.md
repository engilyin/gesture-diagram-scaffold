---
id: STORY-C06
title: "Add document properties (title, background, canvas size hint)"
iteration: 5
phase: 0
agent: react-frontend-developer
project: gesture-diagram
points: 2
dependencies: [STORY-08]
status: done
---

## Story

**As a** diagram author,  
**I want** to name my diagram, set its background color, and optionally define a canvas size,  
**So that** exported documents look intentional and can be embedded with predictable framing.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-c06.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYC06(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** A document settings panel lets the user set a title, background color, and optional width/height hint.

**SC-2:** These properties are saved in and loaded from the YAML document.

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
git add . && git commit -m "feat(STORY-C06): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
