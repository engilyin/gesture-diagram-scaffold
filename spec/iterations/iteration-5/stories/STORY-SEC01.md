---
id: STORY-SEC01
title: "Defend against malicious import files (XML entity expansion, bombs)"
iteration: 5
phase: 1
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-IE03]
status: done
---

## Story

**As a** developer,  
**I want** the import parsers to defend against XML entity expansion attacks, decompression bombs, and circular structures,  
**So that** the editor cannot be crashed or exploited via a crafted import file.

## Context

This story is part of the expanded Iteration 5 scope and is sourced from the approved backlog. Implement it in alignment with existing editor architecture, preserving behavior from completed stories and respecting listed dependencies.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Test | `src/**/__tests__/story-sec01.test.ts` | Focused regression coverage for this story |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/components/*` | UI/interaction changes needed for this story |
| `src/editor/*` | Model/logic updates needed for this story |

## Code Skeleton

```ts
export function implementSTORYSEC01(input: unknown) {
  return input;
}
```

## Acceptance Criteria

**SC-1:** XML parser rejects documents with entity expansion exceeding a safe limit.

**SC-2:** Compressed draw.io files are size-checked before decompression; payloads exceeding 10 MB are rejected.

**SC-3:** Recursive/circular parent references in imported documents are detected and rejected.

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
git add . && git commit -m "feat(STORY-SEC01): implement backlog story"
```

## Definition of Done

- [ ] Acceptance criteria implemented
- [ ] Tests added/updated and passing
- [ ] Lint/test/build pass
- [ ] Story ready for PR review
