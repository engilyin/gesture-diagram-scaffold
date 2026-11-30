---
id: STORY-10
title: "Import draw.io and Mermaid-compatible diagrams"
iteration: 4
phase: 1
agent: solution-architect
project: gesture-diagram
points: 5
dependencies: [STORY-08]
status: preprocessed
---

## Story

**As a** diagram author,  
**I want** to import draw.io and Mermaid diagrams,  
**So that** I can reuse existing diagrams in this editor.

## Context

The YAML model now exists, so import adapters can map external formats into canonical document structures. This story adds import pipelines with explicit fidelity boundaries and warnings for unsupported constructs.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Import | `src/editor/import/drawio.ts` | draw.io parsing and mapping to internal model |
| Import | `src/editor/import/mermaid.ts` | Mermaid flowchart parser and mapping |
| Import | `src/editor/import/fidelity.ts` | Unsupported-feature tracking and summaries |
| Test | `src/editor/__tests__/import.test.ts` | Import mapping and fidelity behavior |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/editor/index.ts` | Export import APIs |
| `src/components/DocumentPersistenceControls.tsx` | Add import entry points for supported formats |
| `src/components/EditorSurface.tsx` | Apply imported document safely |

## Code Skeleton

```ts
// src/editor/import/drawio.ts
import type { DiagramDocument } from '../types';

export function importDrawIo(source: string): DiagramDocument {
  throw new Error('Not implemented');
}
```

## Acceptance Criteria

**SC-1: draw.io import**
- Given a basic draw.io file
- When import is executed
- Then shapes and edges are created and unsupported items are reported

**SC-2: Mermaid import**
- Given a Mermaid flowchart
- When import runs
- Then the internal diagram model is created with automatic layout

## Mandatory Rules (Inline)

1. Reuse canonical YAML document model types.
2. Validate parsed input before mutating editor state.
3. Expose explicit fidelity report output.
4. Avoid silent data loss.
5. Keep format adapters isolated from UI rendering internals.
6. No network calls in import pipeline.
7. No `any` in parser and mapping layers.
8. Fail with actionable messages for malformed input.
9. Add tests for supported and unsupported features.
10. Keep mapping deterministic for identical input.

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
git add . && git commit -m "feat(STORY-10): add drawio and mermaid import adapters"
```

## Definition of Done

- [ ] draw.io import path implemented
- [ ] Mermaid import path implemented
- [ ] Fidelity reporting included
- [ ] Import tests pass
- [ ] Lint/test/build gates pass
