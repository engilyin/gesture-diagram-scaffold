---
id: STORY-NEW04
title: "Shape library pack loader (runtime-loadable shape packs)"
iteration: 6
phase: 1
type: feature
agent: tech-lead
project: gesture-diagram
points: 5
priority: must-have
dependencies: [STORY-NEW03]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW04
branch: feature/STORY-NEW04-pack-loader
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 1 — Wait for STORY-NEW03 to merge to `develop` before starting implementation.**
> After NEW03 merges, rebase: `git -C solutions/worktrees/gesture-diagram/STORY-NEW04 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW04`
> **Branch:** `feature/STORY-NEW04-pack-loader`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author or host developer,
**I want** to load additional shape library packs at runtime from a URL, file, or import,
**So that** the editor can be extended with domain-specific shapes (AWS, UML, Kubernetes) without rebuilding the tool.

## Context

`ShapeRegistry` (from STORY-NEW03) already accepts `ShapeDefinition` objects synchronously. This story adds the asynchronous layer: `loadShapePack(url)` fetches a pack manifest from a URL, validates it, and registers the shapes. It also defines the two built-in lazy-loaded packs (`basic` and `flowchart`) and exposes a host config API so an embedding deployment can declare which packs to auto-load. The library panel (STORY-NEW08) subscribes to pack registration events to update the UI.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Loader | `src/core/registry/packLoader.ts` | `loadShapePack(url)`, `loadShapePackFromManifest(manifest)`, event emitter for pack changes |
| Event | `src/core/registry/registryEvents.ts` | Simple event emitter: `onPackRegistered`, `onPackUnregistered` |
| Test | `src/core/registry/__tests__/packLoader.test.ts` | Loader unit tests with mocked fetch |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/App.tsx` | Add `config.shapePacks` auto-load logic on init |
| `src/shapes/basic/index.ts` | Ensure it exports `basicShapesPack` (from STORY-NEW03) |
| `src/shapes/flowchart/index.ts` | Ensure it exports `flowchartShapesPack` |

## Code Skeleton

### `src/core/registry/registryEvents.ts`

```ts
type PackListener = (packName: string) => void

class RegistryEventEmitter {
  private registeredListeners: PackListener[] = []
  private unregisteredListeners: PackListener[] = []

  onPackRegistered(fn: PackListener): () => void {
    this.registeredListeners.push(fn)
    return () => { this.registeredListeners = this.registeredListeners.filter(l => l !== fn) }
  }

  onPackUnregistered(fn: PackListener): () => void {
    this.unregisteredListeners.push(fn)
    return () => { this.unregisteredListeners = this.unregisteredListeners.filter(l => l !== fn) }
  }

  emitRegistered(packName: string): void {
    this.registeredListeners.forEach(fn => fn(packName))
  }

  emitUnregistered(packName: string): void {
    this.unregisteredListeners.forEach(fn => fn(packName))
  }
}

export const registryEvents = new RegistryEventEmitter()
```

### `src/core/registry/packLoader.ts`

```ts
import { shapeRegistry } from './ShapeRegistry'
import { registryEvents } from './registryEvents'
import type { ShapePackManifest } from '../../types/shapes'

const MAX_MANIFEST_BYTES = 2 * 1024 * 1024 // 2 MB

/** Load and register a shape pack from a URL */
export async function loadShapePack(url: string): Promise<void> {
  const response = await fetch(url)
  if (!response.ok) throw new Error(`Failed to fetch shape pack: ${response.status} ${url}`)

  const contentLength = response.headers.get('content-length')
  if (contentLength && parseInt(contentLength, 10) > MAX_MANIFEST_BYTES) {
    throw new Error(`Shape pack too large (>${MAX_MANIFEST_BYTES} bytes): ${url}`)
  }

  const manifest = await response.json() as unknown
  await loadShapePackFromManifest(manifest)
}

/** Validate and register a shape pack from an inline manifest object */
export async function loadShapePackFromManifest(raw: unknown): Promise<void> {
  const manifest = validateManifest(raw)
  shapeRegistry.registerPack(manifest)
  registryEvents.emitRegistered(manifest.name)
}

/** Unregister all shapes from a named pack */
export function unloadShapePack(packName: string): void {
  shapeRegistry.unregisterPack(packName)
  registryEvents.emitUnregistered(packName)
}

function validateManifest(raw: unknown): ShapePackManifest {
  if (typeof raw !== 'object' || raw === null) throw new Error('Shape pack manifest must be an object')
  const m = raw as Record<string, unknown>

  if (typeof m.name !== 'string') throw new Error('Shape pack manifest missing "name" string')
  if (typeof m.version !== 'string') throw new Error('Shape pack manifest missing "version" string')
  if (typeof m.license !== 'string') throw new Error('Shape pack manifest missing "license" string')
  if (!Array.isArray(m.shapes)) throw new Error('Shape pack manifest missing "shapes" array')
  if (m.shapes.length === 0) throw new Error('Shape pack manifest has empty "shapes" array')

  for (const shape of m.shapes as unknown[]) {
    validateShapeDefinition(shape, m.name as string)
  }

  return m as unknown as ShapePackManifest
}

function validateShapeDefinition(raw: unknown, packName: string): void {
  if (typeof raw !== 'object' || raw === null) throw new Error(`Shape in pack "${packName}" is not an object`)
  const s = raw as Record<string, unknown>
  if (typeof s.id !== 'string') throw new Error(`Shape in pack "${packName}" missing "id" string`)
  if (typeof s.renderPath !== 'function') throw new Error(`Shape "${s.id}" missing "renderPath" function`)
  if (!Array.isArray(s.gestureTemplates)) throw new Error(`Shape "${s.id}" missing "gestureTemplates" array`)
}
```

### `src/core/registry/__tests__/packLoader.test.ts`

```ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { loadShapePack, loadShapePackFromManifest } from '../packLoader'

describe('packLoader', () => {
  beforeEach(() => vi.restoreAllMocks())

  it('SC-1: loads and registers shapes from a valid manifest URL', async () => {
    // TODO: mock fetch, verify shapeRegistry.getAll() includes the new shapes
  })

  it('SC-2: rejects manifest exceeding size limit', async () => {
    // TODO: mock fetch with large content-length header, verify rejection
  })

  it('SC-3: rejects malformed manifest (missing name)', async () => {
    // TODO: loadShapePackFromManifest({ version: '1' }) should throw
  })

  it('SC-4: emits registryEvents.onPackRegistered after successful load', async () => {
    // TODO: subscribe to event, load valid manifest, verify event fired with pack name
  })
})
```

## Acceptance Criteria

**SC-1: Load from URL registers shapes**
- Given a valid `ShapePackManifest` JSON served at a URL
- When `loadShapePack(url)` is called
- Then all shapes in the manifest are available via `shapeRegistry.get(shape.id)`

**SC-2: Library panel reacts to pack load**
- Given the shapes tab is open in the sidebar
- When `loadShapePack(url)` resolves
- Then the new shapes appear in the panel immediately without a page reload (via `registryEvents.onPackRegistered`)

**SC-3: Malformed or oversized packs are rejected**
- Given a pack manifest missing required fields or exceeding 2 MB
- When `loadShapePackFromManifest` is called
- Then it throws a descriptive error and no partial registration occurs

**SC-4: Built-in packs are lazy-loaded on startup**
- Given the editor initializes with no explicit pack config
- When `shapeRegistry.getAll()` is called after mount
- Then at least 10 `basic/*` shapes and 5 `flowchart/*` shapes are present

**SC-5: Host config declares packs to auto-load**
- Given `config.shapePacks: ['https://example.com/my-pack.json']` is set on the editor
- When the editor initializes
- Then `loadShapePack` is called for each URL in the array

## Mandatory Rules (Inline)

1. `loadShapePack` must handle fetch errors gracefully — a failed URL must throw with the status code and URL in the message.
2. Manifest validation must run before any shape is registered — no partial registration on a malformed manifest.
3. `registryEvents` is a module-level singleton — React components subscribe on mount and unsubscribe on unmount.
4. The pack loader has zero React dependency — it's a pure TypeScript module usable in Node or worker contexts.
5. `unloadShapePack` must emit `onPackUnregistered` so UI panels can remove those shapes.
6. The 2 MB size limit applies to the raw response bytes, not the parsed object.
7. Shape `id` values must include the pack `name` as a namespace prefix (enforced in validation).
8. No `any` types in the loader or event emitter.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW04
git add .
git commit -m "feat(STORY-NEW04): runtime shape pack loader with event emitter and manifest validation"
git push origin feature/STORY-NEW04-pack-loader
gh pr create \
  --base develop \
  --head feature/STORY-NEW04-pack-loader \
  --title "feat(STORY-NEW04): runtime shape pack loader with event emitter and manifest validation" \
  --body "Implements STORY-NEW04. Adds loadShapePack(url), loadShapePackFromManifest, registryEvents emitter, and built-in basic/flowchart pack auto-load. Depends on STORY-NEW03." \
  --repo engilyin/gesture-diagram
```

> After this PR merges to `develop`: STORY-NEW08 (shape library panel) must rebase onto updated `develop` before starting.


## Definition of Done

- [ ] `loadShapePack(url)` fetches, validates, and registers shapes
- [ ] `loadShapePackFromManifest(manifest)` validates inline manifests
- [ ] `registryEvents` emits `onPackRegistered` / `onPackUnregistered`
- [ ] Built-in `basic` and `flowchart` packs auto-load on startup
- [ ] Host config `shapePacks` array triggers auto-load
- [ ] Malformed or oversized manifests throw descriptive errors
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
