---
id: STORY-08
title: "Define and persist the YAML document model with schema versioning"
iteration: 3
phase: 1
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-06]
status: done
---

## Story

**As a** diagram author,
**I want** my diagram to save as a readable, versioned document,
**So that** I can trust the file format and keep a stable history of my work.

## Context

Iteration 2 added richer editing interactions but still lacks durable persistence. This story defines the canonical YAML representation with schema versioning and stable identity handling so document state can round-trip without semantic drift. The model must remain local-first and deterministic.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Schema | `src/editor/schema.ts` | Versioned document schema and guards |
| Codec | `src/editor/persistence/yamlCodec.ts` | Serialize and deserialize YAML documents |
| Test | `src/editor/__tests__/yamlCodec.test.ts` | Round-trip and schema-version tests |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/editor/types.ts` | Add stable ID and metadata fields required for persisted documents |
| `src/editor/document.ts` | Add document create/load/save helpers for persisted model |
| `src/editor/index.ts` | Export schema/codec surface for integration |

## Code Skeleton

### `src/editor/schema.ts`

```ts
import type { DiagramDocument } from './types';

export const CURRENT_SCHEMA_VERSION = '1.0.0';

export type PersistedDiagramDocument = DiagramDocument & {
  schemaVersion: string;
  updatedAt: string;
};

export function toPersistedDocument(document: DiagramDocument): PersistedDiagramDocument {
  return {
    ...document,
    schemaVersion: CURRENT_SCHEMA_VERSION,
    updatedAt: new Date().toISOString(),
  };
}

export function isSupportedSchemaVersion(version: string): boolean {
  return version === CURRENT_SCHEMA_VERSION;
}
```

### `src/editor/persistence/yamlCodec.ts`

```ts
import yaml from 'js-yaml';
import type { DiagramDocument } from '../types';
import { isSupportedSchemaVersion, toPersistedDocument } from '../schema';

export function serializeDocument(document: DiagramDocument): string {
  const persisted = toPersistedDocument(document);
  return yaml.dump(persisted, { lineWidth: 120, noRefs: true });
}

export function deserializeDocument(source: string): DiagramDocument {
  const parsed = yaml.load(source) as Record<string, unknown>;
  // TODO: validate schemaVersion and shape before casting
  const version = String(parsed.schemaVersion ?? '');
  if (!isSupportedSchemaVersion(version)) {
    throw new Error(`Unsupported schema version: ${version}`);
  }

  // TODO: construct strongly-typed DiagramDocument from parsed object
  return parsed as unknown as DiagramDocument;
}
```

## Acceptance Criteria

**SC-1: Save file**
- Given a valid diagram exists
- When the document is saved
- Then the output is valid YAML with version metadata and stable IDs for all major entities

**SC-2: Load file**
- Given a YAML document created by the editor
- When it is reopened
- Then the diagram reconstructs the same semantic structure and can be edited again

## Mandatory Rules (Inline)

1. YAML serialization must be deterministic for equivalent document state.
2. Persisted documents must include explicit schema version metadata.
3. Stable IDs must be preserved through save/load round-trips.
4. No `any` types in codec or schema guards.
5. Fail fast on unsupported or malformed schema versions.
6. Keep persistence code independent from rendering components.
7. Model invariants must be validated at decode boundaries.
8. Do not silently drop unknown top-level fields without explicit policy.
9. Round-trip tests must include both structure and identifiers.
10. Serialization utilities must be exported through editor index.
11. Error messages for invalid documents must be actionable.
12. Keep the format adapter-ready for future import/export plugins.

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
git add . && git commit -m "feat(STORY-08): add versioned YAML document persistence"
```

## Definition of Done

- [ ] YAML save output includes schema version and stable IDs
- [ ] YAML load reconstructs editable document state
- [ ] Invalid schema versions fail with explicit error
- [ ] Round-trip tests pass for representative documents
- [ ] Lint/build/test gates pass
