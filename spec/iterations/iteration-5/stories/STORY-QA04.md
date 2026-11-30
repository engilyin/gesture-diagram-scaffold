---
id: STORY-QA04
title: "Overhaul editor visual design (professional UI layout and gizmo design)"
iteration: 5
phase: 1
agent: react-frontend-developer
project: gesture-diagram
points: 8
dependencies: [STORY-TX01, STORY-LY01]
status: done
---

## Story

**As a** diagram author,  
**I want** a polished, professional editor interface with a proper sidebar, canvas chrome, and well-designed controls,  
**So that** the tool looks trustworthy and is pleasant to use.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-qa04.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYQA04(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** The editor uses a three-panel layout: left sidebar (layers/outline/library), central canvas, right properties panel.

**SC-2:** Toolbar is minimal and fixed at the top; overflow actions collapse into a "…" menu.

**SC-3:** Gizmos use consistent size, color, and hover feedback aligned to a design token system.

**SC-4:** All controls are pixel-consistent and follow an 8px grid.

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
git add . && git commit -m "feat(STORY-QA04): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
