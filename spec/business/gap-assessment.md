---
spec_id: SPEC-GAP-001
title: "Gesture Diagram — Phase 1–4 Gap Assessment"
version: "1.0.0"
status: active
type: analysis
created: 2026-10-30
authors:
  - Solution Architect Agent
related_specs:
  - SPEC-001 (gesture-diagram-widget-spec.md)
  - SPEC-003 (backlog.md)
---

# Gap Assessment: Spec vs. What Was Actually Built

> This document compares the original product specification (`gesture-diagram-widget-spec.md`) against the 15 stories implemented across Iterations 1–4 and identifies the significant gaps that must be addressed before the product can honestly be called a v1 diagram editor.

---

## Overall Verdict

The four completed iterations delivered a **proof-of-concept prototype** — not the product described in the specification. Approximately **25–30% of the Phase 1 MVP requirements** from the spec are implemented; nearly all Phase 2–5 requirements remain untouched. Critically, several *core differentiators* of the product (inline text, working connectors, gesture preview, touch gizmos) are missing, making the current build feel like an unfinished skeleton.

**What was built well:**
- Canvas pan/zoom and basic viewport rendering
- Basic stroke recognition (rectangle + line only)
- YAML document model with versioning
- Browser storage and file persistence
- Basic SVG/PNG export and draw.io/Mermaid import stubs
- Web component and React wrapper API boundaries
- Collaboration adapter contracts (interface only, no real sync)
- Smoke test and CI gate

**What is critically missing (spec Phase 1 MVP):**
- Inline text editing inside shapes
- Working connectors (drag-from-port → connect to target)
- More than 2 recognized shape types
- Undo/redo exposed in the UI
- Clipboard (copy/cut/paste/duplicate)
- Gizmos beyond resize handles (rotate, connect ports, hover zones)
- Layer panel with any UI
- Container shapes with auto-size/auto-layout
- Grid snap and shape snapping
- Any professional visual design

---

## Gap-by-Gap Breakdown

### E1 — Canvas and Viewport

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-CAN-1: Pan/zoom (wheel, pinch, keyboard) | ✅ Partial | Mouse wheel and buttons only; no keyboard shortcuts; no pinch-to-zoom |
| FR-CAN-2: 5k elements at 60fps with culling | ⚠️ Basic | Viewport culling implemented but no spatial index; untested at scale |
| FR-CAN-3: Grid, snap-to-grid, snap to shapes, smart guides | ❌ Missing | Visual grid CSS background only; no snap behavior |
| FR-CAN-4: Minimap, fit-to-content | ❌ Missing | |
| FR-CAN-5: Undo/redo | ❌ Missing | No undo/redo in the editor (critical gap) |
| FR-CAN-6: Rulers, page/frame boundaries | ❌ Missing | |
| FR-CAN-7: Full selection model (marquee, lasso, select-by-type) | ⚠️ Partial | Click-to-select and shift-click only; no marquee/lasso |
| FR-DOC-1: Document properties (title, size, background) | ❌ Missing | |
| FR-CAN-8: Clipboard (copy/cut/paste/duplicate) | ❌ Missing | |

### E2 — Gesture Recognition

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-GES-1: Full shape set (ellipse, diamond, triangle, cylinder, cloud, actor, text) | ❌ Missing | Only rectangle and rough-line recognized |
| FR-GES-2: Clean shape placed at stroke bounds | ✅ Done | Basic; no rotation |
| FR-GES-3: Ghost preview while drawing + debounce | ❌ Missing | No ghost preview during stroke |
| FR-GES-4: Ambiguity handling with alternatives | ✅ Partial | Confidence fallback panel exists; no ranked alternatives in palette |
| FR-GES-5: Freehand ink escape hatch | ✅ Done | "Keep as Ink" in fallback panel |
| FR-GES-6: Gesture disambiguation by context | ❌ Missing | All strokes create new shapes; no context-dependent routing |
| FR-GES-7: Command gestures (scribble-to-delete, lasso, two-finger undo) | ❌ Missing | |
| FR-GES-8: Pen vs finger vs mouse differentiation | ❌ Missing | |
| FR-GES-9: Pluggable recognizer interface | ❌ Missing | Hard-coded heuristic, no interface |
| FR-GES-11: ≥95% recognition accuracy on corpus | ❌ Missing | No corpus; accuracy untested |

### E3 — Contextual Palette and Context Engine

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-PAL-1: Ranked contextual palette near selection | ⚠️ Partial | Palette shows hardcoded action buttons; not ranked by context |
| FR-PAL-2: Context engine drives palette content | ❌ Missing | Fixed action list; no engine |
| FR-PAL-3: Convert any shape to any other type | ❌ Missing | "Convert" button exists but does nothing meaningful |
| FR-PAL-4: Searchable, keyboard-nav palette | ❌ Missing | |
| FR-PAL-5: Palette adapts for touch vs desktop | ❌ Missing | |
| FR-CTX-1: Context state tracking | ❌ Missing | No persistent context state |
| FR-CTX-2: Style inheritance for new shapes ("sticky style") | ❌ Missing | Each shape created with default style |
| FR-CTX-3: Next-shape prediction | ❌ Missing | |
| FR-CTX-6: Label-driven shape guessing | ❌ Missing | |

### E4 — Shape Manipulation and Gizmos

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-MAN-1: Hover-zone gizmos (resize/rotate/connect/text zones) | ⚠️ Partial | Resize handles only; no rotate, no connect ports, no hover zones |
| FR-MAN-2: Touch-friendly gizmos (≥44px targets) | ❌ Missing | |
| FR-MAN-3: Resize/rotate/scale/flip/nudge | ⚠️ Partial | Resize and drag-move only; no rotate, flip, nudge |
| FR-MAN-4: Lock/unlock per element, group, layer | ❌ Missing | |
| **FR-MAN-5: Inline text editing** | **❌ CRITICAL** | **Shapes cannot have text typed into them** |
| FR-MAN-6: Rich text, auto-fit, RTL/IME | ❌ Missing | |
| FR-MAN-7: Multi-selection manipulation (align, distribute, format painter) | ❌ Missing | |
| FR-MAN-8: Full keyboard operability | ❌ Missing | No keyboard shortcuts |
| FR-MAN-9: Custom shape parameters via gizmo handles | ❌ Missing | |

### E5 — Connectors

| Requirement | Status | Notes |
|-------------|--------|-------|
| **FR-CON-1: Connection gizmos at ports; drag to start a connector** | **❌ CRITICAL** | **No connection gizmos exist on shapes** |
| **FR-CON-2: Drop on shape to connect; drop on canvas to create target** | **❌ CRITICAL** | **Connector is a freehand line, not a semantic edge** |
| FR-CON-3: Post-connection palette (style, arrows, labels) | ❌ Missing | |
| FR-CON-4: Routing (straight/orthogonal/curved), waypoints, auto-reroute | ❌ Missing | Only straight lines |
| FR-CON-5: Connectors across layers, hidden indicator | ❌ Missing | |
| FR-CON-6: Connect into containers/collapsed groups | ❌ Missing | |
| FR-CON-7: Semantic edge types (profile constraints) | ❌ Missing | |
| FR-CON-8: Edge labels (start/middle/end) | ❌ Missing | |

### E6 — Layers, Groups, Containers

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-LAY-1: Layer panel (create/rename/reorder/delete, visibility/lock) | ❌ Missing | Layer data in model only; no UI |
| FR-LAY-2: Move shapes between layers | ❌ Missing | |
| FR-LAY-3: Cross-layer connections | ❌ Missing | |
| FR-LAY-4: Layer behaviors (dim others, solo, per-layer snapping) | ❌ Missing | |
| FR-GRP-1: Enter-group editing, nested groups | ⚠️ Partial | Group/ungroup exists; no enter-group edit mode |
| FR-HIE-1: Container shapes with child ownership | ❌ Missing | |
| FR-HIE-2: Auto-size, auto-layout inside containers | ❌ Missing | |
| FR-HIE-3: Drag into/out of containers with re-parenting | ❌ Missing | |
| FR-HIE-4: Collapse/expand containers | ❌ Missing | |
| FR-TOL-1: Outline/tree view panel | ❌ Missing | |
| FR-TOL-2: Align/distribute/tidy-up tools | ❌ Missing | |
| FR-TOL-3: Auto-layout algorithms | ❌ Missing | |

### E7 — Libraries, Icons, Images

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-LIB-1: Shape/icon library browser | ❌ Missing | |
| FR-LIB-2: Load libraries from host/URL/file | ❌ Missing | |
| FR-LIB-3: Custom library authoring | ❌ Missing | |
| FR-IMG-1: Image loading (upload, drag-drop, paste, URL) | ❌ Missing | |
| FR-IMG-2: Asset store with content hashing | ❌ Missing | |
| FR-IMG-3: Image as shape fill, icon inside node | ❌ Missing | |

### E8 — Document Model

| Requirement | Status | Notes |
|-------------|--------|-------|
| FR-DOC-1: Document properties (title, size, background, active profile) | ❌ Missing | |
| Operations-based mutation model | ❌ Missing | Direct state mutation, not op-based |
| Fractional ordering for z-order | ❌ Missing | |
| Named style tokens/themes | ❌ Missing | Inline styles per-element only |
| Schema migrations | ⚠️ Partial | Version number exists; no actual migration logic |

### E9 — Import/Export

| Requirement | Status | Notes |
|-------------|--------|-------|
| draw.io: compressed XML variant | ❌ Missing | Uncompressed only |
| draw.io: multi-page, advanced styles, stencil mapping | ❌ Missing | |
| Mermaid: sequence, class, state diagrams | ❌ Missing | Flowchart edges only |
| PDF export | ❌ Missing | |
| Round-trip fidelity test suite | ❌ Missing | |
| Import: SVG as shape/library | ❌ Missing | |

### E10 — Collaboration

| Requirement | Status | Notes |
|-------------|--------|-------|
| Real-time sync (any mode) | ❌ Missing | Adapter interfaces only |
| Reference WebSocket server | ❌ Missing | |
| Presence (cursors, selections) | ❌ Missing | |
| Multi-user undo | ❌ Missing | |
| Offline queue | ❌ Missing | |

### E11 — History/Versioning

| Requirement | Status | Notes |
|-------------|--------|-------|
| Named commits/versions | ❌ Missing | |
| Visual diff between versions | ❌ Missing | |
| Per-element blame/attribution | ❌ Missing | |
| Restore as new commit | ❌ Missing | |

### E12 — Diagram Profiles

| Requirement | Status | Notes |
|-------------|--------|-------|
| Profile SDK with manifest schema | ❌ Missing | Typed structs only, no SDK |
| Flowchart profile (vocab, rules, layout, Mermaid mapper) | ❌ Missing | |
| Architecture/AWS profile (shapes, icons, constraints) | ⚠️ Stub | Registry and library list exist; no actual shapes/icons |
| Whiteboard/sticky-note profile | ❌ Missing | |
| UML class diagram profile | ❌ Missing | |
| Profile-driven gesture context | ❌ Missing | |

### E13 — Embedding

| Requirement | Status | Notes |
|-------------|--------|-------|
| Web Component + React wrapper | ✅ Done | |
| Embeddable read-only viewer mode | ⚠️ Partial | readOnly prop; no viewer-specific rendering |
| Headless/Node rendering | ❌ Missing | |
| iFrame postMessage protocol | ❌ Missing | |
| Theming via CSS custom properties | ⚠️ Partial | Some CSS vars; no comprehensive design token system |
| Dark mode | ❌ Missing | |
| Plugin/adapter registry | ❌ Missing | Hard-coded adapters |

### E14 — Accessibility

| Requirement | Status | Notes |
|-------------|--------|-------|
| Keyboard create/connect/navigate shapes | ❌ Missing | |
| Screen-reader semantics for diagram content | ❌ Missing | |
| Onboarding / gesture cheat-sheet | ❌ Missing | |
| RTL layout, IME support | ❌ Missing | |

### E15 — Security

| Requirement | Status | Notes |
|-------------|--------|-------|
| SVG/HTML label sanitization | ❌ Missing | |
| Import file size/entity-expansion defense | ❌ Missing | |

### E16 — Quality

| Requirement | Status | Notes |
|-------------|--------|-------|
| Gesture accuracy corpus and harness | ❌ Missing | |
| Visual regression tests | ❌ Missing | |
| E2E Playwright tests for main flows | ⚠️ Partial | Smoke test only; no full E2E suite |
| Performance benchmark at 5k elements | ❌ Missing | |

---

## Priority Rebuild Plan

### Immediate: Restore expected Phase 1 functionality

These are **critical gaps** that make the editor unusable as a diagram tool:

1. **Inline text editing in shapes** (users cannot label their shapes)
2. **Working connectors** (drag from port → connect to shape or create new shape)
3. **Undo/redo in UI** (users cannot undo recognition mistakes)
4. **Ghost preview while drawing** (the spec's core UX differentiator)
5. **Rotate gizmo** (fundamental shape manipulation)
6. **Wider shape set** (at minimum: ellipse, diamond, text block)

### Near-term: Phase 2 features

1. Layer panel with UI
2. Container shapes with auto-layout
3. Grid and snap-to-grid
4. Clipboard operations
5. Outline view

### Medium-term: Differentiation features

1. Shape library browser
2. Context engine with style inheritance and next-shape prediction
3. Auto-layout algorithms
4. Flowchart and architecture profiles (real ones, not stubs)

### Long-term: Platform features

1. Collaboration, history/versioning
2. Advanced accessibility
3. Security hardening
4. White-labeling and theming

---

## Story Count Estimate

The original 15 stories covered approximately 25% of Phase 1 requirements.
A full Phase 1–4 scope requires approximately **75–90 well-sized stories** (2–5 pts each).
The updated backlog targets this range.
