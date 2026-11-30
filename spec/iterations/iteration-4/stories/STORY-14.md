---
id: STORY-14
title: "Add richer profile support for architecture-specific libraries"
iteration: 4
phase: 2
agent: solution-architect
project: gesture-diagram
points: 3
dependencies: [STORY-05]
status: done
---

## Story

**As a** diagram author,  
**I want** architecture-specific profile libraries,  
**So that** shape vocabulary matches architecture modeling workflows.

## Context

Context actions and core editing exist, but profile semantics are still generic. This story introduces profile metadata and libraries for architecture-focused authoring.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Profile | `src/editor/profiles/architecture.ts` | Architecture profile definition and libraries |
| Profile | `src/editor/profiles/registry.ts` | Profile registry and lookup APIs |
| Test | `src/editor/__tests__/profiles.test.ts` | Profile registration and selection tests |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/editor/types.ts` | Add profile metadata types |
| `src/components/ContextPalette.tsx` | Surface profile-informed actions |
| `src/editor/index.ts` | Export profile APIs |

## Code Skeleton

```ts
// src/editor/profiles/registry.ts
export function listProfiles(): string[] {
  return [];
}
```

## Acceptance Criteria

**SC-1: Architecture profile availability**
- Given architecture profile support is enabled
- When the user selects the profile
- Then architecture-specific libraries and actions are available

**SC-2: Profile-aware behavior**
- Given a profile is active
- When contextual actions are shown
- Then suggestions align to the profile vocabulary and constraints

## Mandatory Rules (Inline)

1. Keep profile APIs pluggable and typed.
2. Avoid hard-coding profile behavior in rendering paths.
3. Preserve default profile behavior when no profile is selected.
4. Ensure profile metadata is serializable.
5. No `any` in profile contracts.
6. Keep profile suggestions deterministic.
7. Maintain backward compatibility for existing documents.
8. Add tests for registry selection and fallback.
9. Keep profile logic separate from persistence adapters.
10. Surface unsupported profile actions clearly.

## Validation Commands

```bash
npx prettier --write src/
npx eslint src/
npx tsc --noEmit
npx vitest run
npm run build
```

## Commit Command

```bash
git add . && git commit -m "feat(STORY-14): add architecture profile registry and libraries"
```

## Definition of Done

- [ ] Architecture profile is registered and selectable
- [ ] Profile influences contextual suggestions
- [ ] Profile tests pass
- [ ] Lint/test/build gates pass
