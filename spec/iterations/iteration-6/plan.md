---
iteration: 6
title: "Phase 0.5 — Foundation Quality & Architecture"
goal: "By the end of Iteration 6, the gesture-diagram editor will have a stable layered renderer with no flicker, a fully pluggable shape definition architecture, a rebuilt $1/$N gesture recognizer covering 10+ shape types, a professional design system with a radial pie context menu, a runtime-loadable shape pack system, a style system with presets and sticky-style, and a searchable shape library panel — establishing the architectural foundation every subsequent iteration depends on."
start_date: 2026-11-30
end_date: 2026-12-21
velocity_target: 60
mode: dark_factory
status: planned
---

## Iteration Goal

By the end of Iteration 6, the gesture-diagram editor will have:
- **A stable, flicker-free layered render pipeline** (4-layer Canvas 2D architecture driven by `requestAnimationFrame`)
- **A fully pluggable `ShapeDefinition` architecture** so every shape is a self-contained plugin — zero hardcoded switch/if chains in the renderer or recognizer
- **A runtime-loadable shape pack system** (`loadShapePack(url)`) enabling third-party shape libraries
- **A rebuilt `$1`/`$N` gesture recognizer** covering 10+ shape types with ≥92% top-1 accuracy, running fully client-side
- **A professional design system** (design tokens, 3-panel layout, polished gizmos, dark mode)
- **A radial (pie) context menu** replacing the flat-button palette — the product's signature interaction
- **A style system** with named theme tokens, 6 style presets, and sticky-style inheritance
- **A searchable shape library sidebar panel** with drag-to-place support

This iteration eliminates the root-cause quality and architectural problems that made the previous 4 iterations produce a low-quality proof-of-concept. All Phase 1 stories (connectors, text editing, layers, etc.) must be re-implemented on top of this foundation.

---

## Selected Stories

| Story | Title | Agent | Points | Phase | Dependencies |
|-------|-------|-------|--------|-------|--------------|
| STORY-NEW03 | Pluggable shape definition architecture | tech-lead | 8 | 0 | STORY-DM01 |
| STORY-NEW02 | Eliminate rendering flicker — stable layered pipeline | tech-lead | 8 | 1 | STORY-NEW03 |
| STORY-NEW04 | Shape library pack loader | tech-lead | 5 | 1 | STORY-NEW03 |
| STORY-NEW06 | Rebuild gesture recognizer ($1/$N, 10 shapes) | tech-lead | 8 | 1 | STORY-NEW03 |
| STORY-NEW05 | Professional design system + editor chrome overhaul | react-frontend-developer | 13 | 2 | STORY-NEW02 |
| STORY-NEW01 | Radial (pie) context menu for shape quick actions | react-frontend-developer | 8 | 3 | STORY-NEW05 |
| STORY-NEW07 | Style system: tokens, presets, sticky-style | react-frontend-developer | 5 | 3 | STORY-NEW05 |
| STORY-NEW08 | Shape library panel (searchable, drag-to-place) | react-frontend-developer | 5 | 3 | STORY-NEW04 |

**Total:** 8 stories, 60 story points

---

## Execution Phases

### Phase 0 — Shape Architecture Foundation
> **Must merge to `develop` before any other story branch is created.**

| Story | Description |
|-------|-------------|
| STORY-NEW03 | Define `ShapeDefinition` interface, `ShapeRegistry`, migrate all built-in shapes to the new model, bump YAML schema version |

This is the structural underpinning. The renderer, recognizer, library panel, and pack loader all depend on `ShapeDefinition` existing as a stable contract. No other story should start until this is merged.

### Phase 1 — Core Engine (parallel after Phase 0)

| Story | Description |
|-------|-------------|
| STORY-NEW02 | 4-layer Canvas 2D render pipeline, `requestAnimationFrame` loop, dirty-region tracking, debug overlays |
| STORY-NEW04 | `loadShapePack(url)` API, `ShapePackManifest` schema, built-in `basic` and `flowchart` packs, host config integration |
| STORY-NEW06 | `$1` Protractor recognizer, 10-shape template library, ghost preview hook, ≥92% corpus accuracy |

Stories NEW02, NEW04, and NEW06 touch separate files and can run in parallel. No Phase 1 story should modify `ShapeDefinition` — that's frozen after Phase 0.

### Phase 2 — Design System (after Phase 1)

| Story | Description |
|-------|-------------|
| STORY-NEW05 | Design token file, 3-panel layout (sidebar/canvas/inspector), top toolbar, gizmo design system, dark mode, 8px grid canvas background |

NEW05 sets the visual baseline. NEW01, NEW07, and NEW08 all build on its token system and 3-panel layout.

### Phase 3 — UX Layer (parallel after Phase 2)

| Story | Description |
|-------|-------------|
| STORY-NEW01 | Radial pie menu component, segment configuration, touch support, radial-expand animation, replace flat toolbar palette |
| STORY-NEW07 | Style inspector section, 6 style presets, sticky-style context, theme token references in YAML |
| STORY-NEW08 | Shapes sidebar tab, searchable shape grid, drag-to-place, virtualized list for 300+ shapes |

Stories NEW01, NEW07, and NEW08 touch separate components and can run in parallel.

---

## Dark Factory Configuration

```yaml
dark_factory:
  enabled: true
  mode: layered
  max_parallel_agents: 3
  quality_gates:
    lint: required        # npm run lint (oxlint)
    type_check: required  # npx tsc --noEmit
    build: required       # npm run build
    unit_tests: if_present
  auto_merge_on_pass: false
  time_box_hours: 48
  story_delay_seconds: 30
```

---

## Project Context

**Repository:** `solutions/gesture-diagram/`
**Stack:** TypeScript 7, Vite 8, React 19, Canvas 2D, no backend
**Package manager:** npm
**Lint:** oxlint (`npm run lint`)
**Build:** `npm run build` → `tsc -b && vite build`
**Type check:** `npx tsc --noEmit`

**Key source structure after this iteration:**

```
solutions/gesture-diagram/src/
  core/
    model/           # Document model: Diagram, Node, Edge, Layer, Style
    operations/      # Op-based mutations (applyOp, inverse)
    renderer/        # LayeredRenderer — 4-layer Canvas 2D
    recognition/     # GestureRecognizer — $1 Protractor
    registry/        # ShapeRegistry singleton
  shapes/
    basic/           # rect, rounded-rect, ellipse, diamond, triangle, cylinder, actor, hexagon, cloud, text
    flowchart/       # process, decision, terminator, data, document
  ui/
    canvas/          # CanvasHost, CanvasLayer components
    palette/         # RadialMenu, PieSegment components
    toolbar/         # TopToolbar
    sidebar/         # LeftSidebar, ShapesTab, LayersTab
    inspector/       # RightInspector, StyleSection
    gizmos/          # ResizeHandle, RotateHandle, PortHandle
  tokens/
    tokens.ts        # Design token definitions
    tokens.css       # CSS custom properties
  demo/
    DemoPage.tsx     # Updated demo app
  types/
    diagram.ts       # Core TypeScript interfaces
    shapes.ts        # ShapeDefinition, ShapePackManifest
```

---

## Success Criteria

The iteration is successful when:

- [ ] `npm run lint` clean (zero oxlint errors) for all new code
- [ ] `npx tsc --noEmit` clean (zero type errors)
- [ ] `npm run build` succeeds (Vite production build)
- [ ] Demo page loads in browser with no flicker during stroke drawing or canvas pan/zoom
- [ ] Drawing a rectangle, ellipse, diamond, triangle, circle, cylinder, actor, cloud, text, or line places the correct clean shape
- [ ] The radial pie menu opens with animation on shape placement and selection
- [ ] A shape pack can be loaded from a URL and shapes appear in the library panel immediately
- [ ] Dark mode toggle switches the entire editor chrome and canvas tokens
- [ ] The 3-panel layout (sidebar / canvas / inspector) is stable and resizable
- [ ] All acceptance criteria in each story spec pass
