---
id: STORY-NEW03
title: "Define pluggable ShapeDefinition architecture and migrate built-in shapes"
iteration: 6
phase: 0
type: foundation
agent: tech-lead
project: gesture-diagram
points: 8
priority: must-have
dependencies: []
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW03
branch: feature/STORY-NEW03-shape-definition-architecture
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 0 — MUST MERGE TO `develop` BEFORE ANY OTHER STORY STARTS**
> No Phase 1 branch may begin implementation until this story's PR is merged.
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW03`
> **Branch:** `feature/STORY-NEW03-shape-definition-architecture`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** developer or shape library author,
**I want** every shape to be a fully self-contained `ShapeDefinition` plugin loaded through a typed `ShapeRegistry`,
**So that** new shapes can be added, removed, or extended without touching any core editor code.

## Context

The current editor hardcodes shape types (rect, ellipse, diamond, text, ink) in switch/if chains scattered across the renderer, recognizer, and palette. This makes adding new shapes expensive and error-prone. This story introduces a `ShapeDefinition` interface as the single contract all shapes must fulfill, a `ShapeRegistry` singleton that manages them, and migrates the existing built-in shapes to this model. It also bumps the YAML schema version and ships a migration function. This story is Phase 0 and must be merged to `develop` before any other Phase 1+ branch is created.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Types | `src/types/shapes.ts` | `ShapeDefinition`, `Port`, `ShapePackManifest`, `RenderPath` interfaces |
| Types | `src/types/diagram.ts` | `Diagram`, `Node`, `Edge`, `Layer`, `Style`, `StyleRef`, `Op` core interfaces |
| Registry | `src/core/registry/ShapeRegistry.ts` | Singleton registry with `register`, `registerPack`, `get`, `getAll` |
| Shape pack | `src/shapes/basic/index.ts` | Built-in basic shapes: rect, rounded-rect, ellipse, circle, diamond, triangle, cylinder, actor, hexagon, cloud, text, note |
| Shape pack | `src/shapes/flowchart/index.ts` | Flowchart shapes: process, decision, terminator, data, document, delay |
| Migration | `src/core/model/migrations.ts` | `migrateDocument(doc): Diagram` runner; v1→v2 migration (renames `kind: "rect"` → `"basic/rect"` etc.) |
| Test | `src/core/registry/__tests__/ShapeRegistry.test.ts` | Registry unit tests |
| Test | `src/core/model/__tests__/migrations.test.ts` | Migration unit tests |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/App.tsx` | Import and initialize `ShapeRegistry` with built-in packs on startup |
| `src/types/index.ts` | Re-export all types (create if missing) |

## Code Skeleton

### `src/types/shapes.ts`

```ts
/** Normalized 2D point [x, y] in [0,1] coordinate space (for gesture templates) */
export type NormalizedPoint = [number, number]

/** Axis-aligned bounding box */
export interface Rect { x: number; y: number; w: number; h: number }

/** A named connection point on a shape */
export interface Port {
  id: string
  /** Relative position [0,1] on the shape bounding box */
  x: number
  y: number
  label?: string
}

/** Minimal render description returned by ShapeDefinition.renderPath */
export interface RenderPath {
  /** SVG path data string, relative to (0,0)→(w,h) bounding box */
  svgPath: string
  /** Whether the path should be filled (closed shapes) */
  fill: boolean
}

export interface ShapeDefinition {
  /** Globally unique identifier, e.g. "basic/rect", "flowchart/decision" */
  id: string
  displayName: string
  category: string
  /** Returns the SVG path description scaled to the given w×h bounding box */
  renderPath(w: number, h: number, params?: Record<string, unknown>): RenderPath
  defaultPorts: Port[]
  defaultStyle: Partial<import('./diagram').Style>
  /** JSON Schema for shape-specific params (corner radius, cylinder depth, etc.) */
  paramSchema?: object
  /** Normalized reference stroke templates for $1 recognition */
  gestureTemplates: NormalizedPoint[][]
  /** Bounding rect for the text area, relative to (0,0)→(1,1) */
  textArea: Rect | null
}

export interface ShapePackManifest {
  name: string
  version: string
  license: string
  author?: string
  shapes: ShapeDefinition[]
}
```

### `src/types/diagram.ts`

```ts
export interface Style {
  fill: string
  stroke: string
  strokeWidth: number
  opacity: number
  fontSize: number
  fontFamily: string
  textColor: string
  cornerRadius: number
  dash: number[]
  shadow: boolean
}

export type StyleRef = Partial<Style> & { token?: string }

export interface Node {
  id: string
  kind: string          // references ShapeDefinition.id e.g. "basic/rect"
  x: number; y: number
  width: number; height: number
  rotation: number
  label: string
  style: StyleRef
  parentId: string | null
  layerId: string
  locked: boolean
  params: Record<string, unknown>
}

export interface Edge {
  id: string
  fromId: string; fromPort?: string
  toId: string;   toPort?: string
  routing: 'straight' | 'orthogonal' | 'curved'
  waypoints: Array<{ x: number; y: number }>
  style: StyleRef
  labels: Array<{ position: 'start' | 'mid' | 'end'; text: string }>
  semanticType?: string
}

export interface Layer {
  id: string
  name: string
  visible: boolean
  locked: boolean
  opacity: number
  order: number
}

export interface Diagram {
  schemaVersion: number
  id: string
  profile: string
  meta: { title: string; width?: number; height?: number; background?: string }
  layers: Layer[]
  nodes: Node[]
  edges: Edge[]
  assets: Array<{ id: string; hash: string; mime: string; src: string }>
  styleTokens: Record<string, StyleRef>
}

/** Atomic model mutation */
export type Op =
  | { type: 'create-node'; node: Node }
  | { type: 'delete-node'; id: string }
  | { type: 'set-property'; id: string; key: keyof Node; value: unknown }
  | { type: 'create-edge'; edge: Edge }
  | { type: 'delete-edge'; id: string }
  | { type: 'reparent'; id: string; newParentId: string | null }
```

### `src/core/registry/ShapeRegistry.ts`

```ts
import type { ShapeDefinition, ShapePackManifest } from '../../types/shapes'

class ShapeRegistry {
  private readonly defs = new Map<string, ShapeDefinition>()

  register(def: ShapeDefinition): void {
    this.defs.set(def.id, def)
  }

  registerPack(pack: ShapePackManifest): void {
    pack.shapes.forEach(def => this.register(def))
  }

  get(id: string): ShapeDefinition | undefined {
    return this.defs.get(id)
  }

  getAll(): ShapeDefinition[] {
    return Array.from(this.defs.values())
  }

  getByCategory(category: string): ShapeDefinition[] {
    return this.getAll().filter(d => d.category === category)
  }

  has(id: string): boolean {
    return this.defs.has(id)
  }

  unregisterPack(packName: string): void {
    for (const [id, def] of this.defs) {
      if (id.startsWith(`${packName}/`)) this.defs.delete(id)
      void def
    }
  }
}

/** Global singleton. Import this in App.tsx to initialize. */
export const shapeRegistry = new ShapeRegistry()
```

### `src/shapes/basic/index.ts`

```ts
import type { ShapePackManifest } from '../../types/shapes'

export const basicShapesPack: ShapePackManifest = {
  name: 'basic',
  version: '1.0.0',
  license: 'Apache-2.0',
  author: 'gesture-diagram',
  shapes: [
    {
      id: 'basic/rect',
      displayName: 'Rectangle',
      category: 'Basic Shapes',
      renderPath: (w, h) => ({ svgPath: `M0 0 H${w} V${h} H0 Z`, fill: true }),
      defaultPorts: [
        { id: 'top', x: 0.5, y: 0 }, { id: 'right', x: 1, y: 0.5 },
        { id: 'bottom', x: 0.5, y: 1 }, { id: 'left', x: 0, y: 0.5 },
      ],
      defaultStyle: { fill: '#eef2ff', stroke: '#2f3849', strokeWidth: 2 },
      gestureTemplates: [
        // Normalized [0,1] clockwise rectangle stroke
        [[0,0],[1,0],[1,1],[0,1],[0,0]],
        [[0.1,0.1],[0.9,0.1],[0.9,0.9],[0.1,0.9],[0.1,0.1]],
      ],
      textArea: { x: 0.05, y: 0.05, w: 0.9, h: 0.9 },
    },
    {
      id: 'basic/ellipse',
      displayName: 'Ellipse',
      category: 'Basic Shapes',
      renderPath: (w, h) => ({
        svgPath: `M${w/2} 0 A${w/2} ${h/2} 0 1 1 ${w/2-0.001} 0 Z`,
        fill: true,
      }),
      defaultPorts: [
        { id: 'top', x: 0.5, y: 0 }, { id: 'right', x: 1, y: 0.5 },
        { id: 'bottom', x: 0.5, y: 1 }, { id: 'left', x: 0, y: 0.5 },
      ],
      defaultStyle: { fill: '#edf7f2', stroke: '#2f3849', strokeWidth: 2 },
      gestureTemplates: [
        // Normalized oval/circle strokes
        [[0.5,0],[1,0.5],[0.5,1],[0,0.5],[0.5,0]],
      ],
      textArea: { x: 0.15, y: 0.15, w: 0.7, h: 0.7 },
    },
    {
      id: 'basic/diamond',
      displayName: 'Diamond',
      category: 'Basic Shapes',
      renderPath: (w, h) => ({
        svgPath: `M${w/2} 0 L${w} ${h/2} L${w/2} ${h} L0 ${h/2} Z`,
        fill: true,
      }),
      defaultPorts: [
        { id: 'top', x: 0.5, y: 0 }, { id: 'right', x: 1, y: 0.5 },
        { id: 'bottom', x: 0.5, y: 1 }, { id: 'left', x: 0, y: 0.5 },
      ],
      defaultStyle: { fill: '#ecfdf5', stroke: '#2f3849', strokeWidth: 2 },
      gestureTemplates: [
        [[0.5,0],[1,0.5],[0.5,1],[0,0.5],[0.5,0]],
        [[0.5,0.05],[0.95,0.5],[0.5,0.95],[0.05,0.5],[0.5,0.05]],
      ],
      textArea: { x: 0.2, y: 0.2, w: 0.6, h: 0.6 },
    },
    // TODO: add remaining shapes: triangle, cylinder, actor, hexagon, cloud, text, note, rounded-rect
    // Follow the same pattern. Each shape needs: id, displayName, category, renderPath, defaultPorts,
    // defaultStyle, gestureTemplates (at least 2 normalized reference strokes), textArea
  ],
}
```

### `src/core/model/migrations.ts`

```ts
import type { Diagram } from '../../types/diagram'

type LegacyNode = { kind: string; [key: string]: unknown }

const KIND_MAP: Record<string, string> = {
  rect: 'basic/rect',
  ellipse: 'basic/ellipse',
  diamond: 'basic/diamond',
  text: 'basic/text',
  note: 'basic/note',
  actor: 'basic/actor',
  gateway: 'basic/diamond',
  process: 'flowchart/process',
  database: 'basic/cylinder',
}

/** Run all applicable schema migrations in sequence. Returns schema version 2. */
export function migrateDocument(raw: Record<string, unknown>): Diagram {
  const version = (raw.schemaVersion as number | undefined) ?? 1
  let doc = raw as Diagram

  if (version < 2) {
    doc = migrateV1toV2(doc)
  }

  return doc
}

function migrateV1toV2(doc: Diagram): Diagram {
  return {
    ...doc,
    schemaVersion: 2,
    nodes: doc.nodes.map((n: LegacyNode) => ({
      ...n,
      kind: KIND_MAP[n.kind] ?? n.kind,
    })),
  }
}
```

### `src/core/registry/__tests__/ShapeRegistry.test.ts`

```ts
import { describe, it, expect, beforeEach } from 'vitest'
import { ShapeRegistry } from '../ShapeRegistry'
import type { ShapePackManifest } from '../../../types/shapes'

// Note: test against a local instance, not the singleton
let registry: ShapeRegistry

beforeEach(() => { registry = new (ShapeRegistry as unknown as new () => ShapeRegistry)() })

// TODO: export ShapeRegistry class (not just the singleton) for testability

describe('ShapeRegistry', () => {
  it('SC-1: registers and retrieves a shape definition', () => {
    // TODO
  })
  it('SC-2: registerPack registers all shapes in the pack', () => {
    // TODO
  })
  it('SC-3: unknown id returns undefined gracefully', () => {
    // TODO
  })
  it('SC-4: unregisterPack removes shapes with matching prefix', () => {
    // TODO
  })
})
```

## Acceptance Criteria

**SC-1: ShapeDefinition interface is published and stable**
- Given the `src/types/shapes.ts` file
- When `npx tsc --noEmit` runs
- Then zero TypeScript errors and all required interface members are present

**SC-2: ShapeRegistry registers and retrieves shapes**
- Given a fresh `ShapeRegistry` instance
- When `register(def)` is called with a valid `ShapeDefinition`
- Then `get(def.id)` returns the same definition and `getAll()` includes it

**SC-3: Built-in basic shapes are all registered on app startup**
- Given `App.tsx` calls `shapeRegistry.registerPack(basicShapesPack)`
- When `shapeRegistry.getAll()` is called
- Then at least 10 shapes are present, each with a valid `id`, `renderPath`, `gestureTemplates`, and `textArea`

**SC-4: Unknown shape kind degrades gracefully**
- Given a `Node` in the document with `kind: "unknown/xyz"`
- When the renderer attempts to render it
- Then a dashed fallback rectangle with a "⚠ Unknown shape type" label is rendered — no crash

**SC-5: Document migration upgrades v1 YAML to v2**
- Given a v1 document with `kind: "rect"` nodes
- When `migrateDocument(doc)` is called
- Then the returned document has `schemaVersion: 2` and `kind: "basic/rect"` on those nodes

**SC-6: Zero switch/if chains remain in core**
- Given the renderer and recognizer source files
- When reviewed
- Then no `switch(node.kind)` or `if(node.kind === "rect")` patterns exist — shape logic lives exclusively in `ShapeDefinition.renderPath`

## Mandatory Rules (Inline)

1. **Phase 0 rule:** This story is merged to `develop` before ANY other story branch is created.
2. `ShapeDefinition.renderPath` must return a **pure SVG path string** — no DOM/Canvas APIs in the definition object.
3. All `ShapeDefinition` objects are **plain data** (no class instances, no closures that capture mutable state).
4. `ShapeRegistry` is a singleton exported as `shapeRegistry`. The class must also be exported for unit testing with fresh instances.
5. The `id` field uses a `"namespace/name"` format (e.g. `"basic/rect"`, `"flowchart/decision"`) — never a bare string.
6. `gestureTemplates` must contain at least 2 normalized reference strokes per shape (coordinates in [0,1]).
7. No existing document round-trip must be broken: all old `kind` values must be handled by the migration.
8. The migration runner is a pure function — no side effects, no network calls.
9. `src/types/diagram.ts` and `src/types/shapes.ts` must have zero `any` types.
10. The `ShapeRegistry` unregister operation must be safe to call multiple times without throwing.

## Validation Commands

```bash
cd solutions/gesture-diagram

# 1. Lint
npm run lint

# 2. Type check (zero errors required)
npx tsc --noEmit

# 3. Build
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW03
git add .
git commit -m "feat(STORY-NEW03): pluggable ShapeDefinition architecture and built-in shape migration"
git push origin feature/STORY-NEW03-shape-definition-architecture
gh pr create \
  --base develop \
  --head feature/STORY-NEW03-shape-definition-architecture \
  --title "feat(STORY-NEW03): pluggable ShapeDefinition architecture and built-in shape migration" \
  --body "Implements STORY-NEW03. Phase 0 foundation — introduces ShapeDefinition interface, ShapeRegistry singleton, built-in basic and flowchart shape packs, and v1→v2 YAML migration. Must be merged before any Phase 1 branch starts." \
  --repo engilyin/gesture-diagram
```

> **⚠ After PR is approved and merged to `develop`:** rebase Phase 1 worktrees (NEW02, NEW04, NEW06) onto the updated `develop` before they begin implementation:
> ```bash
> git -C solutions/gesture-diagram fetch origin
> git -C solutions/worktrees/gesture-diagram/STORY-NEW02 rebase origin/develop
> git -C solutions/worktrees/gesture-diagram/STORY-NEW04 rebase origin/develop
> git -C solutions/worktrees/gesture-diagram/STORY-NEW06 rebase origin/develop
> ```


## Definition of Done

- [ ] `src/types/shapes.ts` exports `ShapeDefinition`, `Port`, `RenderPath`, `ShapePackManifest`
- [ ] `src/types/diagram.ts` exports `Diagram`, `Node`, `Edge`, `Layer`, `Style`, `Op`
- [ ] `ShapeRegistry` singleton exported from `src/core/registry/ShapeRegistry.ts`
- [ ] `basicShapesPack` registered in `App.tsx` on startup (at least 10 shapes)
- [ ] `flowchartShapesPack` registered in `App.tsx` on startup (at least 5 shapes)
- [ ] `migrateDocument` function runs v1→v2 migration
- [ ] No `switch(node.kind)` or `if(node.kind === "rect")` patterns in renderer or recognizer
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
- [ ] Merged to `develop` BEFORE any other Phase 1 branch is created
