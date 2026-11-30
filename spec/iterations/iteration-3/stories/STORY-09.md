---
id: STORY-09
title: "Support local persistence through browser storage and file-based workflows"
iteration: 3
phase: 2
agent: tech-lead
project: gesture-diagram
points: 3
dependencies: [STORY-08]
status: done
---

## Story

**As a** diagram author,
**I want** my work to persist locally without requiring a backend,
**So that** I can keep editing even when disconnected or working inside a host page.

## Context

Once YAML persistence exists, users need practical local workflows to save and recover work. This story adds browser-storage and file-based adapters for the current web demo without introducing backend dependencies. Persistence actions should be explicit and recoverable.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Adapter | `src/editor/persistence/browserStorage.ts` | Save/load adapter for localStorage-backed documents |
| Adapter | `src/editor/persistence/fileWorkflow.ts` | Import/export workflow utilities for YAML files |
| UI | `src/components/DocumentPersistenceControls.tsx` | Toolbar controls for save/load actions |
| Test | `src/editor/__tests__/browserStorage.test.ts` | Adapter and recovery behavior tests |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/components/EditorSurface.tsx` | Wire persistence controls into current editor surface |
| `src/editor/document.ts` | Add adapter-facing read/write helper functions |
| `src/main.tsx` | Ensure persistence controls are mounted in the demo app |

## Code Skeleton

### `src/editor/persistence/browserStorage.ts`

```ts
import type { DiagramDocument } from '../types';
import { deserializeDocument, serializeDocument } from './yamlCodec';

const STORAGE_KEY = 'gesture-diagram.document.v1';

export function saveToBrowserStorage(document: DiagramDocument): void {
  const payload = serializeDocument(document);
  localStorage.setItem(STORAGE_KEY, payload);
}

export function loadFromBrowserStorage(): DiagramDocument | null {
  const payload = localStorage.getItem(STORAGE_KEY);
  if (!payload) {
    return null;
  }

  return deserializeDocument(payload);
}
```

### `src/components/DocumentPersistenceControls.tsx`

```tsx
interface DocumentPersistenceControlsProps {
  onSave: () => void;
  onLoad: () => void;
  onExport: () => void;
  onImport: (content: string) => void;
}

export function DocumentPersistenceControls(props: DocumentPersistenceControlsProps) {
  // TODO: wire file input + action buttons
  return (
    <div aria-label="Document persistence controls">
      <button type="button" onClick={props.onSave}>Save</button>
      <button type="button" onClick={props.onLoad}>Load</button>
      <button type="button" onClick={props.onExport}>Export YAML</button>
    </div>
  );
}
```

## Acceptance Criteria

**SC-1: Browser storage**
- Given a browser storage adapter is enabled
- When a document is saved locally
- Then it reopens successfully and preserves the last valid state

**SC-2: File workflow**
- Given a file-based adapter is selected
- When the user saves and later opens a file
- Then the document is restored with matching structure and metadata

## Mandatory Rules (Inline)

1. Local persistence must reuse the YAML codec from STORY-08.
2. Persistence operations must be explicit user actions.
3. No backend/network dependency may be introduced.
4. Adapter errors must be surfaced to the user as actionable messages.
5. Browser storage keys must be versioned and namespaced.
6. Imports must validate schema before mutating active state.
7. Do not overwrite in-memory state when load/import fails.
8. No `any` types in persistence adapters or control props.
9. File workflow must support UTF-8 text safely.
10. Save/load controls must be keyboard accessible.
11. Unit tests must cover empty-storage and malformed-document cases.
12. Keep adapter contracts compatible with future host integration APIs.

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
git add . && git commit -m "feat(STORY-09): add local storage and file persistence workflows"
```

## Definition of Done

- [ ] Browser storage save/load workflow restores last valid document
- [ ] File export/import workflow round-trips document metadata and elements
- [ ] Failed imports do not corrupt active editor state
- [ ] Persistence tests cover success and failure paths
- [ ] Lint/build/test gates pass
