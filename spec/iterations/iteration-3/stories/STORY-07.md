---
id: STORY-07
title: "Support layering, grouping, and connector invariants"
iteration: 3
phase: 2
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,
**I want** to organize shapes into layers and groups and preserve valid connector relationships,
**So that** complex diagrams remain readable and structurally correct.

## Context

Iteration 2 introduced direct manipulation but did not establish semantic connector invariants. This story defines minimal grouping/layering behavior and ensures connector relationships are repaired or prevented when object operations would invalidate graph structure. It closes the highest-risk behavior gap identified in the Edit review.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Graph | `src/editor/connectorGraph.ts` | Connector endpoint validation and repair helpers |
| Grouping | `src/editor/grouping.ts` | Group and layer operations over selected elements |
| Test | `src/editor/__tests__/connectorGraph.test.ts` | Invariant tests for move/remove/resize operations |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/editor/types.ts` | Add connector endpoint and grouping metadata |
| `src/components/EditorSurface.tsx` | Apply invariant checks during drag/resize/remove actions |
| `src/components/ContextPalette.tsx` | Add group/ungroup action hooks for selected elements |

## Code Skeleton

### `src/editor/connectorGraph.ts`

```ts
import type { DiagramElement } from './types';

export type ConnectorInvariantResult = {
  valid: boolean;
  repairedElements: DiagramElement[];
};

export function enforceConnectorInvariants(elements: DiagramElement[]): ConnectorInvariantResult {
  // TODO: verify connector endpoints still reference existing elements
  // and repair/remove invalid connectors deterministically.
  return {
    valid: true,
    repairedElements: elements,
  };
}
```

### `src/editor/grouping.ts`

```ts
import type { DiagramElement } from './types';

export function groupElements(elements: DiagramElement[], ids: string[], groupId: string): DiagramElement[] {
  return elements.map((element) =>
    ids.includes(element.id)
      ? { ...element, groupId }
      : element,
  );
}

export function ungroupElements(elements: DiagramElement[], groupId: string): DiagramElement[] {
  return elements.map((element) =>
    element.groupId === groupId
      ? { ...element, groupId: undefined }
      : element,
  );
}
```

## Acceptance Criteria

**SC-1: Grouping**
- Given multiple objects are selected
- When the user groups them
- Then they move and select together while keeping the diagram structure valid

**SC-2: Invalid connector state**
- Given a shape is moved or removed
- When the graph invariant would be violated
- Then the editor repairs or prevents the invalid state and preserves the model’s consistency

## Mandatory Rules (Inline)

1. Connector endpoints must reference existing elements or be explicitly removed.
2. Invariant enforcement must run after each structural edit operation.
3. Grouping metadata must not break existing selection behavior.
4. Group moves must preserve relative child positioning.
5. Invalid connector states must never be silently persisted.
6. Repair behavior must be deterministic for the same operation sequence.
7. Do not mutate element arrays in place.
8. No `any` types in grouping or graph helpers.
9. Keep invariants in editor model helpers, not UI rendering branches.
10. UI actions must call model helpers through a single path.
11. Tests must cover connector invalidation and repair outcomes.
12. Keep this story scoped to invariants, not full autorouting.

## Validation Commands

```bash
npx prettier --write src/
npx eslint src/
npx tsc --noEmit
npm run build
npx vitest run
```

## Commit Command

```bash
git add . && git commit -m "feat(STORY-07): add grouping and connector invariant enforcement"
```

## Definition of Done

- [ ] Group/ungroup actions are available for selected elements
- [ ] Connector invariants are checked after move/resize/remove operations
- [ ] Invalid connector states are repaired or prevented deterministically
- [ ] Invariant tests pass for key structural edit cases
- [ ] Lint/build/test gates pass
