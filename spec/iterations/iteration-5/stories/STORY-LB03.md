---
id: STORY-LB03
title: "Sanitize embedded SVG content and asset references"
iteration: 5
phase: 3
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-LB02]
status: done
---

## Story

**As a** security-conscious developer,  
**I want** all imported SVG and HTML label content to be sanitized before rendering,  
**So that** the editor cannot be used as an XSS vector in host applications.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-lb03.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYLB03(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** Imported SVG content strips `<script>`, event handlers, `<foreignObject>`, and external URL references before rendering.

**SC-2:** HTML in shape labels is sanitized (only allowed safe tags/attributes).

**SC-3:** A test suite covers known XSS vectors (inline script, data: URIs, javascript: hrefs).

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
git add . && git commit -m "feat(STORY-LB03): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
