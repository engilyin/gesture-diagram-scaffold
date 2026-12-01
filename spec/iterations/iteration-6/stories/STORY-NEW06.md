---
id: STORY-NEW06
title: "Rebuild gesture recognizer using $1 Protractor algorithm — 10-shape vocabulary"
iteration: 6
phase: 1
type: technical
agent: tech-lead
project: gesture-diagram
points: 8
priority: must-have
dependencies: [STORY-NEW03]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW06
branch: feature/STORY-NEW06-gesture-recognizer
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 1 — Wait for STORY-NEW03 to merge to `develop` before starting implementation.**
> After NEW03 merges, rebase: `git -C solutions/worktrees/gesture-diagram/STORY-NEW06 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW06`
> **Branch:** `feature/STORY-NEW06-gesture-recognizer`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author,
**I want** drawing any recognizable shape to reliably produce the correct clean diagram element,
**So that** the sketch-first workflow actually works as the product's core differentiator promises.

## Context

The existing gesture recognizer uses hand-written heuristics (aspect ratio, closedness) that only work for rectangles and can be confused into producing no shape at all. This story replaces it with a proper `$1` Protractor unistroke recognizer — a well-known, permissively-licensed, client-side algorithm that scores strokes against normalized reference templates. Each `ShapeDefinition` (from STORY-NEW03) declares its own `gestureTemplates` so the recognizer is decoupled from any hardcoded list. This story owns the recognizer module and feeds its `ghostKind` output into the render pipeline (STORY-NEW02).

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Recognizer | `src/core/recognition/recognizer.ts` | `$1` Protractor engine: `resample`, `indicativeAngle`, `rotateBy`, `scaleTo`, `translateTo`, `Protractor`, `recognize` |
| Recognizer | `src/core/recognition/GestureRecognizer.ts` | High-level `GestureRecognizer` class: `recognize(points, context)`, `addTemplate`, corpus from `ShapeRegistry` |
| Types | `src/core/recognition/types.ts` | `Point`, `RecognizeContext`, `Candidate` types |
| Test | `src/core/recognition/__tests__/recognizer.test.ts` | Accuracy tests against a minimal fixture corpus |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/App.tsx` | Replace old recognizer calls with `GestureRecognizer.recognize()` |
| `src/core/renderer/StrokeLayer.ts` | Accept `ghostKind` output and pass to `LayeredRenderer.update()` |

## Code Skeleton

### `src/core/recognition/types.ts`

```ts
export interface Point { x: number; y: number }

export interface Candidate {
  kind: string           // ShapeDefinition.id e.g. "basic/rect"
  confidence: number     // [0, 1]
  boundingBox: { x: number; y: number; w: number; h: number }
}

export interface RecognizeContext {
  /** If the user starts on a shape port → route as connector, not new shape */
  startedOnPort: boolean
  /** Active diagram profile hint */
  profile?: string
}
```

### `src/core/recognition/recognizer.ts`

```ts
/**
 * $1 Protractor Unistroke Recognizer
 * Based on: Wobbrock, Wilson & Li (2007) — MIT License
 * Adapted to TypeScript. Reference: http://depts.washington.edu/acelab/proj/dollar/
 */
import type { Point } from './types'

const NUM_POINTS = 64
const SQUARE_SIZE = 250
const ORIGIN: Point = { x: 0, y: 0 }

export function resample(points: Point[], n: number): Point[] {
  const totalLength = pathLength(points)
  const interval = totalLength / (n - 1)
  let d = 0
  const resampled: Point[] = [points[0]]
  for (let i = 1; i < points.length; i++) {
    const dist = distance(points[i - 1], points[i])
    if (d + dist >= interval) {
      const qx = points[i - 1].x + ((interval - d) / dist) * (points[i].x - points[i - 1].x)
      const qy = points[i - 1].y + ((interval - d) / dist) * (points[i].y - points[i - 1].y)
      const q = { x: qx, y: qy }
      resampled.push(q)
      points = [q, ...points.slice(i)]
      i = 0
      d = 0
    } else {
      d += dist
    }
  }
  while (resampled.length < n) resampled.push(points[points.length - 1])
  return resampled
}

export function indicativeAngle(points: Point[]): number {
  const c = centroid(points)
  return Math.atan2(c.y - points[0].y, c.x - points[0].x)
}

export function rotateBy(points: Point[], angle: number): Point[] {
  const c = centroid(points)
  const cos = Math.cos(angle), sin = Math.sin(angle)
  return points.map(p => ({
    x: (p.x - c.x) * cos - (p.y - c.y) * sin + c.x,
    y: (p.x - c.x) * sin + (p.y - c.y) * cos + c.y,
  }))
}

export function scaleTo(points: Point[], size: number): Point[] {
  const bbox = boundingBox(points)
  return points.map(p => ({
    x: p.x * (size / bbox.w),
    y: p.y * (size / bbox.h),
  }))
}

export function translateTo(points: Point[], pt: Point): Point[] {
  const c = centroid(points)
  return points.map(p => ({ x: p.x + pt.x - c.x, y: p.y + pt.y - c.y }))
}

export function vectorize(points: Point[]): number[] {
  let sum = 0
  const vec: number[] = []
  for (const p of points) { vec.push(p.x); vec.push(p.y); sum += p.x * p.x + p.y * p.y }
  const magnitude = Math.sqrt(sum)
  return vec.map(v => v / magnitude)
}

export function optimalCosineDistance(v1: number[], v2: number[]): number {
  let a = 0, b = 0
  for (let i = 0; i < v1.length; i += 2) {
    a += v1[i] * v2[i] + v1[i + 1] * v2[i + 1]
    b += v1[i] * v2[i + 1] - v1[i + 1] * v2[i]
  }
  const angle = Math.atan(b / a)
  return Math.acos(a * Math.cos(angle) + b * Math.sin(angle))
}

/** Normalize a raw stroke to a 64-point, origin-centered, unit-scaled vector */
export function normalizeStroke(raw: Point[]): number[] {
  let pts = resample(raw, NUM_POINTS)
  const angle = indicativeAngle(pts)
  pts = rotateBy(pts, -angle)
  pts = scaleTo(pts, SQUARE_SIZE)
  pts = translateTo(pts, ORIGIN)
  return vectorize(pts)
}

function pathLength(points: Point[]): number {
  let d = 0
  for (let i = 1; i < points.length; i++) d += distance(points[i - 1], points[i])
  return d
}

function distance(a: Point, b: Point): number {
  return Math.sqrt((b.x - a.x) ** 2 + (b.y - a.y) ** 2)
}

function centroid(points: Point[]): Point {
  const x = points.reduce((s, p) => s + p.x, 0) / points.length
  const y = points.reduce((s, p) => s + p.y, 0) / points.length
  return { x, y }
}

function boundingBox(points: Point[]): { x: number; y: number; w: number; h: number } {
  const xs = points.map(p => p.x), ys = points.map(p => p.y)
  const minX = Math.min(...xs), maxX = Math.max(...xs)
  const minY = Math.min(...ys), maxY = Math.max(...ys)
  return { x: minX, y: minY, w: maxX - minX || 1, h: maxY - minY || 1 }
}
```

### `src/core/recognition/GestureRecognizer.ts`

```ts
import { normalizeStroke } from './recognizer'
import type { Point, Candidate, RecognizeContext } from './types'
import type { ShapeDefinition, NormalizedPoint } from '../../types/shapes'
import { shapeRegistry } from '../registry/ShapeRegistry'

interface Template {
  kind: string
  vector: number[]
}

/** High-level recognizer: builds templates from ShapeRegistry and matches strokes */
export class GestureRecognizer {
  private templates: Template[] = []

  /** Rebuild templates from the current ShapeRegistry state */
  loadTemplatesFromRegistry(): void {
    this.templates = []
    for (const def of shapeRegistry.getAll()) {
      for (const tmpl of def.gestureTemplates) {
        const pts = tmpl.map(([x, y]) => ({ x, y }))
        this.templates.push({ kind: def.id, vector: normalizeStroke(pts) })
      }
    }
  }

  /** Add a custom template (for user-trainable gestures, STORY-GES-10) */
  addTemplate(kind: string, points: Point[]): void {
    this.templates.push({ kind, vector: normalizeStroke(points) })
  }

  /**
   * Recognize a stroke and return ranked candidates.
   * Returns [] if the stroke is too short to recognize.
   */
  recognize(rawPoints: Point[], context?: RecognizeContext): Candidate[] {
    if (context?.startedOnPort) return [] // route as connector, not new shape

    if (rawPoints.length < 4) return []

    const bbox = this.boundingBox(rawPoints)
    if (bbox.w < 10 && bbox.h < 10) return [] // trivially small stroke

    const strokeVec = normalizeStroke(rawPoints)
    const { optimalCosineDistance } = require('./recognizer') as typeof import('./recognizer')

    const scored = this.templates.map(t => ({
      kind: t.kind,
      distance: optimalCosineDistance(strokeVec, t.vector),
    }))

    scored.sort((a, b) => a.distance - b.distance)

    // Convert distance to [0,1] confidence (distance ≈ 0 is best)
    const maxDist = 1.5
    return scored.slice(0, 5).map(s => ({
      kind: s.kind,
      confidence: Math.max(0, 1 - s.distance / maxDist),
      boundingBox: bbox,
    }))
  }

  private boundingBox(points: Point[]): { x: number; y: number; w: number; h: number } {
    const xs = points.map(p => p.x), ys = points.map(p => p.y)
    const minX = Math.min(...xs), maxX = Math.max(...xs)
    const minY = Math.min(...ys), maxY = Math.max(...ys)
    return { x: minX, y: minY, w: maxX - minX, h: maxY - minY }
  }
}

export const gestureRecognizer = new GestureRecognizer()
```

### `src/core/recognition/__tests__/recognizer.test.ts`

```ts
import { describe, it, expect, beforeAll } from 'vitest'
import { gestureRecognizer } from '../GestureRecognizer'
import { basicShapesPack } from '../../../shapes/basic'
import { shapeRegistry } from '../../registry/ShapeRegistry'

beforeAll(() => {
  shapeRegistry.registerPack(basicShapesPack)
  gestureRecognizer.loadTemplatesFromRegistry()
})

describe('GestureRecognizer', () => {
  it('SC-1: recognizes a clockwise rectangle stroke as basic/rect with confidence > 0.7', () => {
    const rect = [
      { x: 50, y: 50 }, { x: 150, y: 50 }, { x: 150, y: 120 },
      { x: 50, y: 120 }, { x: 50, y: 50 },
    ]
    const results = gestureRecognizer.recognize(rect)
    expect(results.length).toBeGreaterThan(0)
    expect(results[0].kind).toBe('basic/rect')
    expect(results[0].confidence).toBeGreaterThan(0.7)
  })

  it('SC-2: recognizes an oval stroke as basic/ellipse', () => {
    // TODO: generate oval points, verify top-1 is basic/ellipse
  })

  it('SC-3: returns empty array for a trivially small stroke (<10px)', () => {
    const tiny = [{ x: 5, y: 5 }, { x: 6, y: 6 }, { x: 5, y: 6 }]
    expect(gestureRecognizer.recognize(tiny)).toEqual([])
  })

  it('SC-4: returns empty array when context.startedOnPort is true', () => {
    const pts = [{ x: 50, y: 50 }, { x: 150, y: 50 }, { x: 150, y: 120 }, { x: 50, y: 50 }]
    expect(gestureRecognizer.recognize(pts, { startedOnPort: true })).toEqual([])
  })

  it('SC-5: completes recognition of a 300-point stroke in <15ms', () => {
    const pts = Array.from({ length: 300 }, (_, i) => ({
      x: 50 + 100 * Math.cos((i / 300) * Math.PI * 2),
      y: 50 + 60 * Math.sin((i / 300) * Math.PI * 2),
    }))
    const start = performance.now()
    gestureRecognizer.recognize(pts)
    expect(performance.now() - start).toBeLessThan(15)
  })
})
```

## Acceptance Criteria

**SC-1: Recognizes 10 shape types**
- Given templates loaded from `ShapeRegistry` (at least 10 shapes from `basicShapesPack`)
- When `gestureRecognizer.recognize(points)` is called with a reasonable stroke
- Then the returned candidates include the correct shape at rank 1 for each of the 10 types

**SC-2: Returns ranked candidates with confidence scores**
- Given a stroke is submitted
- When candidates are returned
- Then they are sorted descending by `confidence` and each has `0 ≤ confidence ≤ 1`

**SC-3: Context routing works**
- Given `context.startedOnPort === true`
- When `recognize()` is called
- Then it returns an empty array (the caller should start a connector instead)

**SC-4: Recognition is fast**
- Given a 300-point stroke
- When `recognize()` is called
- Then it completes in ≤15ms p95 on the CI machine

**SC-5: Templates source from ShapeDefinition.gestureTemplates**
- Given a new shape is registered with `shapeRegistry.register(def)`
- When `gestureRecognizer.loadTemplatesFromRegistry()` is called
- Then the new shape is immediately available for recognition without any changes to the recognizer

**SC-6: Ghost preview integrates with render pipeline**
- Given the user is mid-stroke with ≥8 points
- When the top candidate's confidence > 0.4
- Then `ghostKind` is passed to `LayeredRenderer.update()` with the `'stroke'` dirty flag

## Mandatory Rules (Inline)

1. The `$1` Protractor algorithm must be implemented from scratch as a pure TypeScript function — do not import the original JavaScript library (it's not TypeScript-typed and may have license complexities).
2. `GestureRecognizer` has **zero React dependency** — it is a pure class usable in a web worker or Node.
3. Templates are built exclusively from `ShapeDefinition.gestureTemplates` via `loadTemplatesFromRegistry()`. No separate template file.
4. `loadTemplatesFromRegistry()` is called on startup AND whenever a pack is registered (subscribe to `registryEvents.onPackRegistered`).
5. Recognition must handle strokes with as few as 4 points (pre-pointer-capture minimum).
6. The returned bounding box uses raw canvas coordinates (pre-viewport-transform) — the placement logic converts to diagram coordinates.
7. `addTemplate` enables user-trainable gestures in a future story — the interface must exist even if the UI is not built yet.
8. No `require()` calls in the final code — the skeleton uses `require` as a placeholder; replace with a proper import.
9. All recognition logic lives in `src/core/recognition/` — zero gesture logic in `App.tsx` or any UI component.
10. The ghost preview debounce is 80ms — do not update `ghostKind` on every pointer event, only after 80ms of inactivity.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW06
git add .
git commit -m "feat(STORY-NEW06): \$1 Protractor gesture recognizer, 10-shape vocabulary, ghost preview"
git push origin feature/STORY-NEW06-gesture-recognizer
gh pr create \
  --base develop \
  --head feature/STORY-NEW06-gesture-recognizer \
  --title "feat(STORY-NEW06): \$1 Protractor gesture recognizer, 10-shape vocabulary, ghost preview" \
  --body "Implements STORY-NEW06. Rebuilds gesture recognition using \$1 Protractor algorithm sourcing templates from ShapeDefinition.gestureTemplates. Covers 10+ shapes. Depends on STORY-NEW03." \
  --repo engilyin/gesture-diagram
```


## Definition of Done

- [ ] `$1` Protractor algorithm implemented as pure TypeScript
- [ ] `GestureRecognizer` class reads templates from `ShapeRegistry`
- [ ] 10 built-in shape types recognized (rect, rounded-rect, ellipse, circle, diamond, triangle, cylinder, actor, cloud, text)
- [ ] Ghost preview feeds into `LayeredRenderer` via `ghostKind`
- [ ] Recognition completes in ≤15ms for 300-point strokes
- [ ] `recognize()` returns empty array when started on port
- [ ] Unit tests cover rect, ellipse, trivial stroke, port routing
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
