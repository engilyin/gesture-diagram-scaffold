---
id: STORY-NEW02
title: "Eliminate rendering flicker — establish stable 4-layer Canvas 2D pipeline"
iteration: 6
phase: 1
type: technical
agent: tech-lead
project: gesture-diagram
points: 8
priority: must-have
dependencies: [STORY-NEW03]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW02
branch: feature/STORY-NEW02-layered-renderer
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 1 — Wait for STORY-NEW03 to merge to `develop` before starting implementation.**
> After NEW03 merges, rebase this worktree: `git -C solutions/worktrees/gesture-diagram/STORY-NEW02 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW02`
> **Branch:** `feature/STORY-NEW02-layered-renderer`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author,
**I want** the canvas to never flicker, flash, or stutter while drawing, panning, zooming, or selecting,
**So that** the editor feels solid and professional rather than fragile.

## Context

The current editor re-renders the entire canvas on every React state change, causing visible flicker during stroke drawing and shape placement. The fix is a strict 4-layer architecture where each layer redraws only when its own inputs change, all driven by a single `requestAnimationFrame` loop. Layer 0 is the static grid (redraws only on zoom/theme change). Layer 1 is shape geometry (Canvas 2D, redraws on model mutations). Layer 2 is selection and gizmo overlays (SVG/DOM, driven by selection state). Layer 3 is the active stroke ink (Canvas 2D, redraws on every pointer event at full rate). The ghost preview from STORY-NEW06 hooks into Layer 3. This story owns the render pipeline; STORY-NEW06 owns the recognizer that feeds into it.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Renderer | `src/core/renderer/LayeredRenderer.ts` | Main `requestAnimationFrame` loop, dirty-region tracking, 4-layer coordination |
| Renderer | `src/core/renderer/GridLayer.ts` | Layer 0: dot-grid background, redraws on zoom or theme change only |
| Renderer | `src/core/renderer/ShapeLayer.ts` | Layer 1: renders all shapes via `ShapeDefinition.renderPath` |
| Renderer | `src/core/renderer/StrokeLayer.ts` | Layer 3: live ink during drawing, ghost preview overlay |
| UI | `src/ui/canvas/CanvasHost.tsx` | React component that hosts the 4-layer canvas stack and pointer event dispatch |
| UI | `src/ui/canvas/useCanvasPointer.ts` | Hook: normalizes pointer/touch/pen events into `PointerEvent` stream |
| Test | `src/core/renderer/__tests__/LayeredRenderer.test.ts` | Unit tests for dirty-flag logic |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/App.tsx` | Replace inline SVG canvas with `<CanvasHost>` component |

## Code Skeleton

### `src/core/renderer/LayeredRenderer.ts`

```ts
import type { Diagram } from '../../types/diagram'
import { shapeRegistry } from '../registry/ShapeRegistry'

export interface RenderState {
  diagram: Diagram
  viewportX: number
  viewportY: number
  zoom: number
  selectedIds: Set<string>
  activeStroke: Array<{ x: number; y: number }> | null
  ghostKind: string | null   // from recognizer — shape to preview while drawing
}

type DirtyFlag = 'grid' | 'shapes' | 'stroke' | 'all'

export class LayeredRenderer {
  private gridCanvas!: HTMLCanvasElement
  private shapeCanvas!: HTMLCanvasElement
  private strokeCanvas!: HTMLCanvasElement
  private state: RenderState | null = null
  private dirty = new Set<DirtyFlag>()
  private rafHandle = 0

  /** Attach to 3 stacked <canvas> elements (grid, shapes, stroke) */
  attach(grid: HTMLCanvasElement, shapes: HTMLCanvasElement, stroke: HTMLCanvasElement): void {
    this.gridCanvas = grid
    this.shapeCanvas = shapes
    this.strokeCanvas = stroke
    this.startLoop()
  }

  detach(): void {
    cancelAnimationFrame(this.rafHandle)
  }

  /** Call this whenever state changes; pass which layers are affected */
  update(state: RenderState, dirty: DirtyFlag[]): void {
    this.state = state
    dirty.forEach(d => this.dirty.add(d))
  }

  private startLoop(): void {
    const loop = () => {
      this.flush()
      this.rafHandle = requestAnimationFrame(loop)
    }
    this.rafHandle = requestAnimationFrame(loop)
  }

  private flush(): void {
    if (!this.state || this.dirty.size === 0) return
    const flags = this.dirty
    this.dirty = new Set()

    if (flags.has('all') || flags.has('grid')) this.renderGrid()
    if (flags.has('all') || flags.has('shapes')) this.renderShapes()
    if (flags.has('all') || flags.has('stroke')) this.renderStroke()
  }

  private renderGrid(): void {
    // TODO: draw dot grid on this.gridCanvas using this.state.zoom and design tokens
    const ctx = this.gridCanvas.getContext('2d')
    if (!ctx) return
    ctx.clearRect(0, 0, this.gridCanvas.width, this.gridCanvas.height)
    // Draw 28px grid dots scaled by zoom; color from CSS var(--canvas-grid)
  }

  private renderShapes(): void {
    const ctx = this.shapeCanvas.getContext('2d')
    if (!ctx || !this.state) return
    ctx.clearRect(0, 0, this.shapeCanvas.width, this.shapeCanvas.height)

    const { diagram, viewportX, viewportY, zoom, selectedIds } = this.state
    ctx.save()
    ctx.translate(-viewportX, -viewportY)
    ctx.scale(zoom, zoom)

    for (const node of diagram.nodes) {
      const def = shapeRegistry.get(node.kind)
      if (!def) {
        // Fallback: dashed rectangle
        ctx.setLineDash([6, 4])
        ctx.strokeRect(node.x, node.y, node.width, node.height)
        ctx.fillText('⚠ ' + node.kind, node.x + 4, node.y + 16)
        ctx.setLineDash([])
        continue
      }

      const { svgPath, fill } = def.renderPath(node.width, node.height, node.params)
      const path = new Path2D(svgPath)
      ctx.save()
      ctx.translate(node.x, node.y)
      ctx.rotate((node.rotation ?? 0) * Math.PI / 180)

      // Apply style
      ctx.fillStyle = node.style.fill ?? def.defaultStyle.fill ?? '#fff'
      ctx.strokeStyle = selectedIds.has(node.id)
        ? 'var(--accent)' : (node.style.stroke ?? def.defaultStyle.stroke ?? '#333')
      ctx.lineWidth = selectedIds.has(node.id) ? 3 : (node.style.strokeWidth ?? def.defaultStyle.strokeWidth ?? 2)

      if (fill) ctx.fill(path)
      ctx.stroke(path)

      // Label
      if (node.label) {
        ctx.fillStyle = node.style.textColor ?? '#1f2937'
        ctx.font = `${node.style.fontSize ?? 14}px ${node.style.fontFamily ?? 'Inter, sans-serif'}`
        ctx.textAlign = 'center'
        ctx.textBaseline = 'middle'
        ctx.fillText(node.label, node.width / 2, node.height / 2)
      }

      ctx.restore()
    }
    ctx.restore()
  }

  private renderStroke(): void {
    const ctx = this.strokeCanvas.getContext('2d')
    if (!ctx || !this.state) return
    ctx.clearRect(0, 0, this.strokeCanvas.width, this.strokeCanvas.height)

    const { activeStroke, ghostKind, viewportX, viewportY, zoom } = this.state
    if (!activeStroke || activeStroke.length < 2) return

    ctx.save()
    ctx.translate(-viewportX, -viewportY)
    ctx.scale(zoom, zoom)

    // Draw raw ink
    ctx.beginPath()
    ctx.strokeStyle = 'rgba(99, 102, 241, 0.6)'
    ctx.lineWidth = 2
    activeStroke.forEach((pt, i) => i === 0 ? ctx.moveTo(pt.x, pt.y) : ctx.lineTo(pt.x, pt.y))
    ctx.stroke()

    // Draw ghost preview shape if recognizer has a candidate
    if (ghostKind) {
      const def = shapeRegistry.get(ghostKind)
      if (def) {
        const xs = activeStroke.map(p => p.x)
        const ys = activeStroke.map(p => p.y)
        const minX = Math.min(...xs), maxX = Math.max(...xs)
        const minY = Math.min(...ys), maxY = Math.max(...ys)
        const w = maxX - minX, h = maxY - minY
        const { svgPath, fill } = def.renderPath(w, h)
        const path = new Path2D(svgPath)
        ctx.save()
        ctx.translate(minX, minY)
        ctx.globalAlpha = 0.35
        ctx.strokeStyle = 'var(--accent, #5b8cff)'
        ctx.lineWidth = 2.5
        if (fill) { ctx.fillStyle = 'rgba(91,140,255,0.08)'; ctx.fill(path) }
        ctx.stroke(path)
        ctx.restore()
      }
    }

    ctx.restore()
  }
}
```

### `src/ui/canvas/CanvasHost.tsx`

```tsx
import { useEffect, useRef, useState } from 'react'
import { LayeredRenderer } from '../../core/renderer/LayeredRenderer'
import { useCanvasPointer } from './useCanvasPointer'
import type { RenderState } from '../../core/renderer/LayeredRenderer'

interface CanvasHostProps {
  renderState: RenderState
  onStrokeStart?: (x: number, y: number) => void
  onStrokeMove?: (x: number, y: number) => void
  onStrokeEnd?: () => void
}

export function CanvasHost({ renderState, onStrokeStart, onStrokeMove, onStrokeEnd }: CanvasHostProps) {
  const gridRef = useRef<HTMLCanvasElement>(null)
  const shapeRef = useRef<HTMLCanvasElement>(null)
  const strokeRef = useRef<HTMLCanvasElement>(null)
  const rendererRef = useRef<LayeredRenderer | null>(null)

  // Initialize renderer
  useEffect(() => {
    if (!gridRef.current || !shapeRef.current || !strokeRef.current) return
    const renderer = new LayeredRenderer()
    renderer.attach(gridRef.current, shapeRef.current, strokeRef.current)
    rendererRef.current = renderer
    return () => renderer.detach()
  }, [])

  // Push state changes to renderer
  useEffect(() => {
    rendererRef.current?.update(renderState, ['all'])
  }, [renderState])

  useCanvasPointer(strokeRef, { onStrokeStart, onStrokeMove, onStrokeEnd })

  const canvasStyle: React.CSSProperties = {
    position: 'absolute', top: 0, left: 0, width: '100%', height: '100%',
  }

  return (
    <div style={{ position: 'relative', width: '100%', height: '100%', background: 'var(--canvas-bg)' }}>
      <canvas ref={gridRef} style={{ ...canvasStyle, zIndex: 0 }} />
      <canvas ref={shapeRef} style={{ ...canvasStyle, zIndex: 1 }} />
      {/* Layer 2: gizmo SVG overlay — rendered by React (separate from Canvas) */}
      <svg style={{ ...canvasStyle, zIndex: 2, pointerEvents: 'none' }} />
      <canvas ref={strokeRef} style={{ ...canvasStyle, zIndex: 3, cursor: 'crosshair' }} />
    </div>
  )
}
```

### `src/ui/canvas/useCanvasPointer.ts`

```ts
import { useEffect, type RefObject } from 'react'

interface PointerHandlers {
  onStrokeStart?: (x: number, y: number) => void
  onStrokeMove?: (x: number, y: number) => void
  onStrokeEnd?: () => void
}

export function useCanvasPointer(
  canvasRef: RefObject<HTMLCanvasElement | null>,
  handlers: PointerHandlers,
): void {
  useEffect(() => {
    const el = canvasRef.current
    if (!el) return

    const toCanvasCoords = (e: PointerEvent) => {
      const rect = el.getBoundingClientRect()
      return { x: e.clientX - rect.left, y: e.clientY - rect.top }
    }

    const onDown = (e: PointerEvent) => {
      el.setPointerCapture(e.pointerId)
      const { x, y } = toCanvasCoords(e)
      handlers.onStrokeStart?.(x, y)
    }
    const onMove = (e: PointerEvent) => {
      if (e.buttons === 0) return
      const { x, y } = toCanvasCoords(e)
      handlers.onStrokeMove?.(x, y)
    }
    const onUp = () => handlers.onStrokeEnd?.()

    el.addEventListener('pointerdown', onDown)
    el.addEventListener('pointermove', onMove)
    el.addEventListener('pointerup', onUp)
    el.addEventListener('pointercancel', onUp)
    return () => {
      el.removeEventListener('pointerdown', onDown)
      el.removeEventListener('pointermove', onMove)
      el.removeEventListener('pointerup', onUp)
      el.removeEventListener('pointercancel', onUp)
    }
  }, [canvasRef, handlers])
}
```

## Acceptance Criteria

**SC-1: No flicker during stroke drawing**
- Given the editor is open and the user draws a stroke
- When the pointer moves between points
- Then no white flash, gray flash, or partial-render artifact is visible at any point

**SC-2: RAF loop drives all rendering**
- Given the `LayeredRenderer` is attached
- When reviewed in source
- Then no `ctx.clearRect` or `ctx.drawImage` calls exist outside the `flush()` method and no synchronous layout reads (`getBoundingClientRect` in hot path) are present

**SC-3: Grid layer redraws only on zoom or theme change**
- Given the user moves shapes on canvas
- When the grid layer's dirty flag is inspected
- Then it was not marked dirty unless zoom changed

**SC-4: Stroke layer updates at pointer rate**
- Given the user is drawing a stroke
- When a pointer move event fires
- Then the stroke canvas shows the updated ink within the same animation frame

**SC-5: Ghost preview visible during drawing**
- Given the recognizer emits a `ghostKind`
- When the user is mid-stroke
- Then a semi-transparent preview of the ghost shape overlays the ink at the correct bounding box

**SC-6: 60 fps at 5k shapes during pan**
- Given a diagram with 5,000 `basic/rect` shapes is rendered
- When the user pans the viewport
- Then no frame exceeds 32ms (measured via `--debug-fps` overlay)

## Mandatory Rules (Inline)

1. The render loop runs in a **single `requestAnimationFrame` loop per renderer instance** — no nested RAF calls, no `setInterval`.
2. Each canvas layer is a **separate `<canvas>` element** — never draw gizmos/overlays on the shape layer.
3. The gizmo/selection overlay is an **SVG element** (not Canvas) so React controls it — place it at z-index 2 between shape and stroke layers.
4. **No React re-renders inside the RAF loop.** The renderer is a pure imperative class; React only passes state in via `update()`.
5. `useCanvasPointer` must call `setPointerCapture` on `pointerdown` to track stylus/touch correctly.
6. Canvas size must be synchronized with the container's `ResizeObserver` — use a `ResizeObserver` in `CanvasHost` to update `canvas.width/height`.
7. **Never use `canvas.style.width/height` for rendering** — always set `canvas.width` and `canvas.height` attributes.
8. The `ShapeLayer` renderer reads shape geometry exclusively through `ShapeDefinition.renderPath` — zero direct coordinate math in the renderer.
9. Fallback rendering for unknown shapes must not throw — catch all errors per shape.
10. `--debug-fps` and `--debug-dirty` modes are activated via URL param `?debug=fps` and `?debug=dirty`.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW02
git add .
git commit -m "feat(STORY-NEW02): stable 4-layer Canvas 2D render pipeline, eliminate flicker"
git push origin feature/STORY-NEW02-layered-renderer
gh pr create \
  --base develop \
  --head feature/STORY-NEW02-layered-renderer \
  --title "feat(STORY-NEW02): stable 4-layer Canvas 2D render pipeline, eliminate flicker" \
  --body "Implements STORY-NEW02. Establishes LayeredRenderer (RAF loop, 4-layer dirty tracking), CanvasHost component, useCanvasPointer hook, and ghost preview integration. Depends on STORY-NEW03." \
  --repo engilyin/gesture-diagram
```

> After this PR merges to `develop`: Phase 2 worktree (STORY-NEW05) must rebase onto updated `develop` before starting.


## Definition of Done

- [ ] `LayeredRenderer` class with 4 dirty flags and RAF loop
- [ ] `CanvasHost` component with 3 stacked canvas elements + SVG overlay
- [ ] `useCanvasPointer` hook with pointer capture and pen/touch awareness
- [ ] Grid layer draws dot grid scaled to zoom
- [ ] Shape layer renders all shapes via `ShapeDefinition.renderPath` with fallback
- [ ] Stroke layer draws raw ink + ghost preview at pointer rate
- [ ] No visible flicker when drawing a shape from scratch
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
