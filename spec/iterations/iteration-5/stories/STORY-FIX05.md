---
id: STORY-FIX05
title: "Remove ink as a primary YAML output; store shapes semantically"
iteration: 5
phase: 2
agent: tech-lead
project: gesture-diagram
points: 4
dependencies: [STORY-FIX02, STORY-FIX03]
status: done
---

## Story

**As a** diagram author,  
**I want** the YAML document to contain only clean semantic shapes,  
**So that** the file is readable, diffable, and looks like a diagram file — not a raw coordinate dump.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-fix05.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYFIX05(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** In a typical diagram workflow (draw shapes, connect them, save), the YAML output contains only `kind: rect | ellipse | diamond | text | line` elements with clean `x, y, width, height` properties.

**SC-2:** `kind: ink` elements are only created when the user explicitly chooses "Keep as Ink" from the shape picker — never automatically.

**SC-3:** The YAML for a 3-node, 2-connector flowchart is human-readable and contains no raw point arrays.

**SC-4:** Existing YAML documents with `kind: ink` elements continue to load and render correctly (backwards compatible).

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
git add . && git commit -m "feat(STORY-FIX05): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
