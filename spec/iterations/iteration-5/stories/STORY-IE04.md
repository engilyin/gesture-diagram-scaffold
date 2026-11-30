---
id: STORY-IE04
title: "Add draw.io export (round-trip support)"
iteration: 5
phase: 1
agent: solution-architect
project: gesture-diagram
points: 5
dependencies: [STORY-IE03]
status: done
---

## Story

**As a** diagram author,  
**I want** to export diagrams back to draw.io format,  
**So that** I can share with colleagues who use draw.io and round-trip edits.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-ie04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYIE04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** An "Export draw.io" action generates a valid `.drawio` XML file.

**SC-2:** A round-trip test verifies that importing and re-exporting a corpus of sample draw.io files produces semantically equivalent output.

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
git add . && git commit -m "feat(STORY-IE04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
