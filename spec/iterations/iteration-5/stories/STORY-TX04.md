---
id: STORY-TX04
title: "Add basic rich text formatting (bold, italic, links)"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-TX01]
status: done
---

## Story

**As a** diagram author,  
**I want** to bold, italicize, or add hyperlinks to text inside shapes,  
**So that** key terms stand out and shapes can link to external resources.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-tx04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYTX04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** While editing text, Ctrl+B toggles bold, Ctrl+I toggles italic, and Ctrl+K adds a hyperlink.

**SC-2:** Formatted text is serialized in the YAML model and renders correctly on load.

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
git add . && git commit -m "feat(STORY-TX04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
