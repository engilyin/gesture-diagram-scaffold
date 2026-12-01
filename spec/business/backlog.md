---
spec_id: SPEC-003
title: "Gesture Diagram — Product Backlog"
version: "2.2.0"
status: active
type: business
created: 2026-10-29
updated: 2026-11-30
authors:
  - Business Analyst Agent
  - Scrum Master Agent
  - Tech Lead Agent
  - Solution Architect Agent
related_specs:
  - SPEC-001
  - SPEC-GAP-001 (gap-assessment.md)
  - AMEND-001 (user-feedback-amendment-001.md)
  - SPEC-005
  - SPEC-006
  - SPEC-008
---

## Grooming Metadata

- **Last Groomed:** 2026-11-30 (v2.2 — added Phase 0.5 Quality Foundation stories from second user feedback round; rendering flicker, pie menu, pluggable shape architecture, design system, rebuilt recognizer, style system, library pack loader)
- **Estimated Velocity:** 12–15 points/iteration
- **Forecasted Scope:** Phase 0.5 quality foundation: ~2 iterations (must do before Phase 1 is meaningful); Phase 1 critical gaps: ~3 iterations; Phase 2 structure: ~3 iterations; Phase 3 intelligence: ~2 iterations; Phase 4 platform: ~2 iterations

## Backlog Summary (v2.2)

Stories STORY-01 through STORY-15 are **done** (Iterations 1–4; skeleton/proof-of-concept level only — see `gap-assessment.md`).
Stories STORY-FIX01–05 are **P0 UX regressions** from first user feedback (done in a remediation iteration).
Stories STORY-NEW01–08 are **Phase 0.5 quality & architecture** stories from second user feedback — these are the _next_ iteration priority.
Stories STORY-C* onwards are remaining product scope.

| Priority tier | Count | Points |
|---|---|---|
| Shipped (STORY-01–15) | 15 | 61 |
| P0 UX fixes (FIX01–05) | 5 | ~22 |
| **Phase 0.5 Quality Foundation (NEW01–08)** | **8** | **~60** | **In Iteration 6** |
| Phase 1 critical gaps | 17 | 72 |
| Phase 2 structure | 18 | 74 |
| Phase 3 intelligence | 13 | 57 |
| Phase 4 platform | 16 | 66 |
| **Total remaining** | **77** | **~351** |

---

# P0 Priority — Critical UX Fixes (Next Iteration)

> These stories fix the core gesture-to-shape flow being broken. See `user-feedback-amendment-001.md` for full analysis.

---

## STORY-FIX01: Replace blocking fallback panel with an inline floating shape picker

**As a** diagram author,
**I want** a small floating popup near my stroke that shows shape type options and colors,
**So that** I can instantly choose what shape my gesture becomes — without a blocking banner interrupting my flow.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | **P0 — must-have (next iteration)** |
| Assigned Agent | react-frontend-developer |
| Type | bug-fix / ux |
| Dependencies | STORY-FIX02, STORY-FIX03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** After any stroke, a small floating panel appears directly next to the placed (or tentative) shape — not as a top banner. It contains icon buttons for each available shape type (rect, oval, diamond, text, line, ink).

**SC-2:** The recognized shape type is pre-selected/highlighted in the picker. Clicking a different type replaces the shape immediately.

**SC-3:** A row of 5–6 color swatches is shown; clicking one applies the color to the shape.

**SC-4:** Clicking outside the picker or pressing Escape dismisses it and keeps the current shape.

**SC-5:** "Keep as Ink" is a small secondary option (last in the picker), not a prominent button. Choosing it replaces the placed shape with the raw stroke.

**SC-6:** The old `GestureFallbackPanel` component is removed.

---

## STORY-FIX02: Fix gesture recognition to always place a shape (lower thresholds)

**As a** diagram author,
**I want** drawing any stroke on empty canvas to always produce a clean diagram shape,
**So that** I never get stuck in a blocking confirmation dialog just because my freehand drawing wasn't perfect.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | **P0 — must-have (next iteration)** |
| Assigned Agent | tech-lead |
| Type | bug-fix |
| Dependencies | STORY-FIX03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A stroke that could plausibly be any diagram shape (rect, ellipse, diamond, line) always results in a clean shape being placed on canvas — the fallback "ink blob" path is only used if the stroke is trivially short (< 20px bounding box) or explicitly requested via the shape picker.

**SC-2:** Recognition threshold for auto-placement is lowered to 0.40 (instead of 0.75); the shape picker handles the "wrong guess" recovery.

**SC-3:** `evaluateAmbiguity` is simplified: its sole responsibility is to rank alternatives for the shape picker; it no longer acts as a gate that sends strokes to the ink fallback.

**SC-4:** The condition `shouldConfirmFallback` is replaced by `shouldShowShapePicker` (always true for valid strokes); the blocking panel is eliminated.

**SC-5:** Existing gesture recognition tests still pass with updated threshold expectations.

---

## STORY-FIX03: Add ellipse, diamond, and text-block shape types

**As a** diagram author,
**I want** to draw ovals, diamonds (decision nodes), and text blocks,
**So that** I can build standard flowcharts and diagrams with the correct symbols.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | **P0 — must-have (next iteration)** |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** `createEllipse(x, y, w, h)` creates a shape with `kind: "ellipse"` rendered as an SVG `<ellipse>`.

**SC-2:** `createDiamond(x, y, w, h)` creates a shape with `kind: "diamond"` rendered as a rotated rectangle / polygon.

**SC-3:** `createText(x, y, w, h)` creates a shape with `kind: "text"` rendered as a transparent rectangle — immediately entering text edit mode.

**SC-4:** All three shapes are available in the shape picker (FIX01) and are selectable, moveable, resizable, and deletable.

**SC-5:** Gesture recognizer attempts to recognize ellipses (closed oval strokes) and diamonds (4-corner closed strokes) in addition to rectangles.

**SC-6:** YAML model stores these as `kind: ellipse`, `kind: diamond`, `kind: text` — never as `ink`.

---

## STORY-FIX04: Redesign context palette as a shape customizer (type, color, style)

**As a** diagram author,
**I want** the context palette to show the current shape type, a color picker, and style options,
**So that** I can customize any placed shape in one click without hunting through menus.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | **P0 — must-have (next iteration)** |
| Assigned Agent | react-frontend-developer |
| Type | ux / feature |
| Dependencies | STORY-FIX03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** The context palette for a selected shape shows: shape type icon buttons (to convert the shape), a row of color swatches, and a style toggle (filled / outlined / dashed border).

**SC-2:** Clicking a different shape type icon converts the selected shape while preserving its position, size, text, and connections.

**SC-3:** Clicking a color swatch immediately changes the shape's fill/stroke color; the color is persisted in the YAML model.

**SC-4:** "Style" action is replaced by explicit visual toggles; there is no hidden cycling behavior.

**SC-5:** The palette still contains Duplicate and Delete as secondary actions.

**SC-6:** The palette is positioned adjacent to the selected shape (floating, not in a fixed sidebar location).

---

## STORY-FIX05: Remove ink as a primary YAML output; store shapes semantically

**As a** diagram author,
**I want** the YAML document to contain only clean semantic shapes,
**So that** the file is readable, diffable, and looks like a diagram file — not a raw coordinate dump.

| Field | Value |
|---|---|
| Story Points | 4 |
| Priority | **P0 — must-have (next iteration)** |
| Assigned Agent | tech-lead |
| Type | bug-fix / technical |
| Dependencies | STORY-FIX02, STORY-FIX03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** In a typical diagram workflow (draw shapes, connect them, save), the YAML output contains only `kind: rect | ellipse | diamond | text | line` elements with clean `x, y, width, height` properties.

**SC-2:** `kind: ink` elements are only created when the user explicitly chooses "Keep as Ink" from the shape picker — never automatically.

**SC-3:** The YAML for a 3-node, 2-connector flowchart is human-readable and contains no raw point arrays.

**SC-4:** Existing YAML documents with `kind: ink` elements continue to load and render correctly (backwards compatible).

---

# Phase 0.5 — Foundation Quality & Architecture (v2.2 User Feedback)

> These stories address root-cause quality and architectural problems identified in the second user review. They must be completed **before** Phase 1 stories are meaningful, because Phase 1 work built on a flicker-prone renderer, hardcoded shape types, and a flat-button palette will only reproduce the same problems.
>
> User feedback summary: *"The quality of the drawing is bad. It blinks, does not work even what it should work. The design is poor. The context window should look as a nicely designed professional context menu, maybe like a pie menu. Gestures should really work. There should be true pluggable architecture and ability to add more shape libs. Shapes should be easy to change. Styling should be easy."*

---

## STORY-NEW01: Implement radial (pie) context menu for shape quick actions

**As a** diagram author,
**I want** a radial/pie menu to appear near my cursor when I place or select a shape,
**So that** I can access the most relevant actions instantly in a natural, professional gesture-compatible interface.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | **must-have** |
| Assigned Agent | react-frontend-developer |
| Type | ux / feature |
| Dependencies | STORY-FIX01 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** When a shape is placed or selected, a pie menu opens near the shape with 6–8 primary action segments arranged in a circle. It never appears in a sidebar — always adjacent to the interaction point.

**SC-2:** Each segment contains an icon and a short label (shown on hover). Segments are evenly distributed around the circle and sized for legibility.

**SC-3:** The pie menu opens with a smooth radial-expand animation (120–180ms) and closes with a matching collapse. No jarring instant-appear/disappear.

**SC-4:** Hovering a segment highlights it with a color fill and shows a tooltip with the full action description.

**SC-5:** Clicking a segment performs the action and closes the menu. Pressing Escape closes without any action.

**SC-6:** On touch, the pie menu opens at the touch point with each segment at least 44×44px. Long-press on empty canvas also opens the pie menu for "create shape" actions.

**SC-7:** Secondary/less-common actions are grouped in a "More…" segment that expands to a small radial submenu or a compact linear list.

**SC-8:** Pie menu segments and colors are defined by a configuration object (not hardcoded JSX) so profiles can supply their own segment sets.

**SC-9:** The old flat-button toolbar palette is fully replaced. No mix of old and new styles remains.

---

## STORY-NEW02: Eliminate rendering flicker and establish a stable layered render pipeline

**As a** diagram author,
**I want** the canvas to never flicker, flash, or stutter while drawing, panning, zooming, or selecting,
**So that** the editor feels solid and professional rather than fragile.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | **must-have** |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-02 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** Drawing a stroke on the canvas produces no visible flicker or partial shape flash at any point from stroke start to committed placement.

**SC-2:** Panning and zooming at 5k elements maintains ≥60 fps on a mid-range laptop with no white flash, gray flash, or partial-render artifact visible.

**SC-3:** The render loop is driven exclusively by `requestAnimationFrame`. No synchronous DOM reads that cause forced layout reflow exist in the hot path.

**SC-4:** The canvas uses a strict layered architecture with independent redraw budgets:
  - Layer 0: static grid/background (redraws only on zoom or theme change)
  - Layer 1: shape geometry (Canvas 2D, redraws on model changes)
  - Layer 2: selection and gizmo overlays (SVG/DOM, redraws on selection change)
  - Layer 3: active stroke ink (Canvas 2D, redraws on every pointer event)

**SC-5:** The stroke input pipeline debounces recognition, but the raw ink layer is always rendered at pointer-event rate (no recognition delay visible to the eye).

**SC-6:** A `--debug-fps` mode overlays a live FPS counter. A `--debug-dirty` mode shades each dirty region per frame in a translucent color.

**SC-7:** A Playwright test verifies that a 300-stroke/15-shape creation workflow produces no measurable frame time above 32ms (p95).

---

## STORY-NEW03: Define and implement pluggable shape definition architecture

**As a** developer or shape library author,
**I want** shapes to be fully self-contained plugins with a typed contract,
**So that** new shape types can be added, removed, or extended without modifying any core editor code.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | **must-have** |
| Assigned Agent | tech-lead |
| Type | technical / architecture |
| Dependencies | STORY-DM01 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** A `ShapeDefinition` interface is published from `@gesture-diagram/core`. It declares: `id: string`, `displayName: string`, `category: string`, `renderGeometry(params, style): RenderPath | SVGPath`, `defaultPorts: Port[]`, `defaultStyle: Style`, `paramSchema: JSONSchema`, `gestureTemplates: Point[][]`, `textArea: Rect | null`.

**SC-2:** Every built-in shape (rect, rounded-rect, ellipse, circle, diamond, triangle, cylinder, actor, hexagon, cloud, text, note, arrow) is implemented as a `ShapeDefinition` object in a `basic-shapes` pack. Zero shape logic lives in switch/if-chains in the renderer or recognizer.

**SC-3:** A `ShapeRegistry` singleton accepts `ShapeDefinition` objects via `register(def)` and `registerPack(pack)`. Registering a shape makes it immediately available for placement, recognition, and serialization.

**SC-4:** Removing a shape type from the registry degrades gracefully: existing document nodes of that type render with a dashed-border fallback rectangle and a "⚠ Unknown shape type" label — no crash, no silent data loss.

**SC-5:** A shape pack (a collection of `ShapeDefinition` objects) is a plain TypeScript/JavaScript object or JSON file. It can be published as an npm package or loaded from a URL.

**SC-6:** The YAML document stores shapes by their definition `id` (e.g. `kind: "basic/rect"`, `kind: "flowchart/decision"`). The registry resolves the definition at render time; unknown kinds use the fallback.

**SC-7:** The existing hardcoded shape types (`rect`, `ellipse`, `diamond`, `text`, `ink`) are migrated to the new `ShapeDefinition` model. The YAML schema version is bumped; a migration function upgrades old documents.

---

## STORY-NEW04: Build shape library pack loader (runtime-loadable shape packs)

**As a** diagram author or host developer,
**I want** to load additional shape library packs at runtime from a URL, file, or import,
**So that** the editor can be extended with domain-specific shapes (AWS, UML, C4, Kubernetes) without rebuilding the tool.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | **must-have** |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-NEW03 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** A `loadShapePack(urlOrManifest: string | ShapePackManifest): Promise<void>` API accepts a URL to a pack manifest or an inline manifest object and registers all included shape definitions.

**SC-2:** The library panel (STORY-NEW08) reflects newly loaded packs immediately, without a page reload.

**SC-3:** A `ShapePackManifest` declares: `name`, `version`, `license`, `author`, `shapes: ShapeDefinition[]`.

**SC-4:** Two built-in packs ship with the core: `basic` (rect, rounded-rect, ellipse, diamond, triangle, cylinder, actor, hexagon, cloud) and `flowchart` (process, decision, terminator, data, document, delay). Both are lazy-loaded.

**SC-5:** Pack loading validates the manifest against the `ShapePackManifest` schema before registration; malformed or oversized payloads are rejected with a descriptive error.

**SC-6:** The host embedding API exposes `config.shapePacks: string[]` to declare packs to auto-load on initialization.

**SC-7:** A pack-loading sample in the demo app demonstrates loading a third-party pack from a URL.

---

## STORY-NEW05: Establish a professional design system and overhaul the editor chrome

**As a** diagram author,
**I want** the editor to look and behave like a professional diagramming tool — not a demo page or a proof-of-concept,
**So that** I trust it with real work and can show it to colleagues without embarrassment.

| Field | Value |
|---|---|
| Story Points | 13 |
| Priority | **must-have** |
| Assigned Agent | react-frontend-developer |
| Type | ux / design |
| Dependencies | STORY-NEW01, STORY-LY01 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** A design token file (`tokens.ts` or `tokens.css`) defines the full visual vocabulary: 5 neutral tones + 5 accent tones with light/dark variants, a 4-step typographic scale, an 8px spacing grid, a 4-step border-radius scale, 3 shadow levels, and a z-index register.

**SC-2:** Every UI component (panel, toolbar, button, gizmo) consumes design tokens exclusively — no hardcoded hex colors, pixel values, or font sizes exist in component styles.

**SC-3:** The editor uses a strict three-panel layout: left sidebar (layer panel + shape library), center canvas (fills remaining space), right inspector (properties of the current selection). Panel widths are user-resizable and remember their last size in localStorage.

**SC-4:** The top toolbar is minimal and contains exactly: logo/brand mark, undo/redo with keyboard-shortcut tooltip, zoom level control, fit-to-content, export, profile selector, and a help icon. All canvas operations live in the pie menu or inspector — not the toolbar.

**SC-5:** Gizmos (resize handles, rotate handle, connection ports, corner radius handles) use a consistent, polished design: 10px circles or squares with a 2px white outline, colored fill on hover, and a soft drop-shadow. No mix of native browser controls, ad-hoc `<div>` elements, or inconsistent sizes.

**SC-6:** The canvas background is a subtle dot grid that scales with zoom; grid colors use design tokens and adapt to light/dark theme.

**SC-7:** Shape rendering uses the same design tokens for default styles: neutral fill, accent stroke, consistent font size and weight. First-time shapes look clean without the user needing to restyle them.

**SC-8:** Dark mode is supported: toggling `data-theme="dark"` on the editor root switches the full editor chrome and canvas tokens without a reload.

**SC-9:** The editor passes visual regression snapshots (from STORY-QA03) so future changes are measured against this baseline.

---

## STORY-NEW06: Rebuild gesture recognizer with a $1/$N algorithm and 10-shape vocabulary

**As a** diagram author,
**I want** drawing any recognizable shape to reliably produce the correct clean diagram element,
**So that** the sketch-first workflow actually works as the product's core differentiator promises.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | **must-have** |
| Assigned Agent | tech-lead |
| Type | technical / feature |
| Dependencies | STORY-NEW03, STORY-G02 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** The gesture recognizer is implemented using the `$1` unistroke recognizer (or `$N` for multi-stroke shapes) with Protractor scoring, running fully client-side. No network round trips for recognition.

**SC-2:** The recognizer is published as an isolated module with the interface `recognize(points: Point[], context: RecognizeContext): Candidate[]` where `Candidate = { kind: string, confidence: number, boundingBox: Rect }`. The editor core calls this interface; the recognizer has zero dependency on React, the canvas, or the document model.

**SC-3:** The recognized vocabulary covers at minimum 10 shape types: rectangle, rounded rectangle, ellipse/circle, diamond, triangle (upward and downward), line/arrow, cylinder, actor (stick figure), cloud, text scribble (horizontal zig-zag → text box).

**SC-4:** Each `ShapeDefinition` (from STORY-NEW03) may declare `gestureTemplates: Point[][]` — a list of normalized reference strokes for that shape type. The recognizer uses these templates rather than a separate hard-coded template file.

**SC-5:** Recognition of a 300-point stroke completes in ≤15ms p95 on mid-range hardware.

**SC-6:** Top-1 accuracy on the project gesture corpus is ≥92% for the 10-shape vocabulary (target ≥95% at corpus maturity with ≥50 samples per shape type).

**SC-7:** While the user is drawing, a ghost preview of the current top-candidate shape updates in real time on every pointer event (delegated to the render pipeline in STORY-NEW02).

**SC-8:** The recognizer exposes a `addTemplate(kind, points)` API for user-trainable gestures (future STORY-GES-10); the interface is designed for extension.

---

## STORY-NEW07: Implement style system with theme tokens, style presets, and sticky-style inheritance

**As a** diagram author,
**I want** to change a shape's style in one or two clicks and have my choice carry forward to new shapes of the same type,
**So that** I can build consistent, good-looking diagrams quickly without tedious per-shape configuration.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | **must-have** |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-DM02, STORY-NEW05 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** The right inspector panel (STORY-NEW05) contains a **Style** section showing: fill color (12 theme swatches + a custom color picker), stroke color, stroke width (thin/medium/thick presets + custom), opacity slider, and corner radius (rect/rounded-rect only).

**SC-2:** A **Style Presets** row shows 6 curated one-click presets: Minimal (white fill, gray border), Filled (accent fill, no border), Outline (transparent fill, accent border), Shadow (white fill, soft drop shadow), Dashed (white fill, dashed stroke), Vibrant (saturated accent fill, contrasting text).

**SC-3:** "Sticky style" is on by default: when a new shape of type X is created, it inherits the last applied style for type X. A small indicator in the inspector shows "Style: inherited · Reset" with a one-click reset to the shape type's default.

**SC-4:** Style changes are applied as a single op via the operations model (STORY-DM01). They are undoable and reflected in the YAML model immediately.

**SC-5:** Style changes apply within one frame — no visible lag at 60fps.

**SC-6:** The style values in the YAML document reference named theme tokens where applicable (e.g. `fill: "@accent-100"`) so a theme change updates all shapes that use the token.

---

## STORY-NEW08: Implement accessible shape library panel with search and drag-to-place

**As a** diagram author,
**I want** a sidebar panel showing all available shapes in searchable categories, with drag-to-place and click-to-place support,
**So that** I can quickly find and place any shape from any registered library without memorizing gestures or hunting through menus.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | **must-have** |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-NEW04, STORY-LB01 |
| Status | in-iteration-6 |

**Acceptance Criteria:**

**SC-1:** The left sidebar (STORY-NEW05) contains a "Shapes" tab showing all loaded shape packs as collapsible category groups. Each shape is rendered as a small SVG preview using `ShapeDefinition.renderGeometry` — no separate icon assets.

**SC-2:** A search field at the top of the tab filters shapes across all packs in real time by `displayName` and `category`.

**SC-3:** Clicking a shape in the panel places it at the center of the viewport; dragging from the panel to the canvas places it at the drop position, snapped to grid.

**SC-4:** When a shape pack is loaded or unloaded at runtime (STORY-NEW04), the panel updates instantly without a full component remount.

**SC-5:** Keyboard users can focus the search field, navigate the shape grid with arrow keys, and press Enter to place the focused shape.

**SC-6:** Each shape entry shows its display name on hover and a category tag. The panel handles 300+ shapes without performance degradation (virtualized list).

---

## Epic Summary (full scope)

| Epic | Spec ref | Remaining stories |
|---|---|---|
| **EPIC-00: Phase 0.5 Quality Foundation** | **NEW01–NEW08** | **8 stories — do next (pending)** |
| EPIC-01: Canvas and viewport | E1/FR-CAN | C01–C07 |
| EPIC-02: Gesture recognition | E2/FR-GES | G01–G06 |
| EPIC-03: Contextual palette and context engine | E3/FR-PAL,FR-CTX | P01–P05 |
| EPIC-04: Inline text and rich text | E4/FR-MAN-5,6 | TX01–TX05 |
| EPIC-05: Connectors (full) | E5/FR-CON | CN01–CN07 |
| EPIC-06: Gizmos and direct manipulation | E4/FR-MAN | GM01–GM06 |
| EPIC-07: Layers | E6/FR-LAY | LY01–LY04 |
| EPIC-08: Groups, containers, hierarchies | E6/FR-GRP,FR-HIE,FR-TOL | HC01–HC06 |
| EPIC-09: Libraries, icons, images | E7/FR-LIB,FR-IMG | LB01–LB05 |
| EPIC-10: Document model hardening | E8 | DM01–DM03 |
| EPIC-11: Import/export improvements | E9 | IE01–IE04 |
| EPIC-12: Collaboration | E10/FR-COL | COL01–COL05 |
| EPIC-13: History and versioning | E11/FR-VER | VER01–VER04 |
| EPIC-14: Diagram profiles | E12 | PR01–PR06 |
| EPIC-15: Embedding and hosting | E13/FR-EMB | EMB01–EMB04 |
| EPIC-16: Accessibility and i18n | E14 | A11Y01–A11Y03 |
| EPIC-17: Security | E15 | SEC01–SEC02 |
| EPIC-18: Quality, performance, design | E16 | QA01–QA05 |

## Stories by Epic

### EPIC-01: Canvas, rendering, and viewport

#### STORY-01: Render an editable canvas with pan, zoom, and selection

**As a** diagram author,
**I want** to pan, zoom, and select elements on a large interactive canvas,
**So that** I can work comfortably with diagrams larger than the viewport.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | none |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Pan and zoom**
- **Given** a diagram is loaded in the editor
- **When** the user pans or zooms using mouse wheel, touch, or trackpad input
- **Then** the viewport changes smoothly and the diagram remains interactive without blocking editing

**Scenario 2: Selection**
- **Given** multiple diagram objects are visible on the canvas
- **When** the user selects one or several objects using click or marquee selection
- **Then** the editor shows the selection state and only the selected objects are manipulated by subsequent actions

#### STORY-02: Support large-diagram performance with viewport culling and layout-aware rendering

**As a** diagram author,
**I want** the editor to stay responsive even as the diagram grows,
**So that** large architecture diagrams remain usable and fast to navigate.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-01 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Rendering remains smooth**
- **Given** a diagram with thousands of elements is rendered in the editor
- **When** the user scrolls, pans, and drags content
- **Then** frame responsiveness stays within the defined interactive budget for supported hardware

**Scenario 2: Virtualized behavior**
- **Given** nodes outside the viewport are present in the diagram
- **When** the view changes
- **Then** only relevant regions are rendered and offscreen elements do not block interaction

### EPIC-02: Gesture recognition and shape placement

#### STORY-03: Recognize core shapes and connectors from stroke input

**As a** diagram author,
**I want** to draw rough shapes and connectors on an empty canvas,
**So that** I can create structured diagram content without selecting a tool first.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-01 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Rectangle recognition**
- **Given** a user draws a closed rectangular stroke on an empty canvas
- **When** the stroke is recognized
- **Then** the system creates a fitted rectangle and selects it for immediate editing

**Scenario 2: Connector recognition**
- **Given** a user draws a line from an anchor of one shape to another valid target
- **When** the recognition completes
- **Then** the system creates a connector and preserves the relationship between the two shapes

#### STORY-04: Surfaces ambiguity handling and freehand fallback for gestures

**As a** diagram author,
**I want** low-confidence or ambiguous gestures to degrade gracefully,
**So that** I can recover from mistakes without losing my work or getting stuck.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-03 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Ambiguous result**
- **Given** a stroke matches multiple candidates with similar confidence
- **When** recognition occurs
- **Then** the editor chooses the best candidate, exposes alternatives in the palette, and keeps the gesture recoverable

**Scenario 2: Freehand fallback**
- **Given** the user explicitly chooses to keep a stroke as ink or a freehand mark
- **When** the gesture ends
- **Then** the system stores it as an ink element instead of forcing a shape conversion

### EPIC-03: Contextual palette and intelligence

#### STORY-05: Show a ranked contextual palette for the current selection

**As a** diagram author,
**I want** likely next actions to appear near the item I selected,
**So that** I can refine or convert diagrams without hunting through menus.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-03 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Palette opens**
- **Given** a diagram object is selected
- **When** the selection state updates
- **Then** a contextual palette appears with ranked actions related to the object type and recent context

**Scenario 2: Search and keyboard navigation**
- **Given** the palette is open
- **When** the user types or navigates via keyboard
- **Then** the selection narrows to matching actions and remains keyboard accessible

### EPIC-04: Editing, connectors, and grouping

#### STORY-06: Support direct manipulation for move, resize, and style updates

**As a** diagram author,
**I want** to move, resize, and restyle objects directly on the canvas,
**So that** I can refine the diagram without using a separate property panel.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-01, STORY-03 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Move**
- **Given** a selected shape is visible on the canvas
- **When** the user drags it to a new position
- **Then** the shape updates immediately and the move is undoable

**Scenario 2: Resize**
- **Given** a selected shape has resize handles
- **When** the user drags a handle
- **Then** the shape geometry updates without corrupting its other properties

#### STORY-07: Support layering, grouping, and connector invariants

**As a** diagram author,
**I want** to organize shapes into layers and groups and preserve valid connector relationships,
**So that** complex diagrams remain readable and structurally correct.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Grouping**
- **Given** multiple objects are selected
- **When** the user groups them
- **Then** they move and select together while keeping the diagram structure valid

**Scenario 2: Invalid connector state**
- **Given** a shape is moved or removed
- **When** the graph invariant would be violated
- **Then** the editor repairs or prevents the invalid state and preserves the model’s consistency

### EPIC-05: Document model and storage

#### STORY-08: Define and persist the YAML document model with schema versioning

**As a** diagram author,
**I want** my diagram to save as a readable, versioned document,
**So that** I can trust the file format and keep a stable history of my work.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Save file**
- **Given** a valid diagram exists
- **When** the document is saved
- **Then** the output is valid YAML with version metadata and stable IDs for all major entities

**Scenario 2: Load file**
- **Given** a YAML document created by the editor
- **When** it is reopened
- **Then** the diagram reconstructs the same semantic structure and can be edited again

#### STORY-09: Support local persistence through browser storage and file-based workflows

**As a** diagram author,
**I want** my work to persist locally without requiring a backend,
**So that** I can keep editing even when disconnected or working inside a host page.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-08 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Browser storage**
- **Given** a browser storage adapter is enabled
- **When** a document is saved locally
- **Then** it reopens successfully and preserves the last valid state

**Scenario 2: File workflow**
- **Given** a file-based adapter is selected
- **When** the user saves and later opens a file
- **Then** the document is restored with matching structure and metadata

### EPIC-06: Import/export and interoperability

#### STORY-10: Import draw.io and Mermaid-compatible diagrams

**As a** diagram author,
**I want** to reuse diagrams created in common tools,
**So that** I can transition existing work into the editor without starting from scratch.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-08 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: draw.io import**
- **Given** a basic draw.io file is available
- **When** the import is executed
- **Then** shapes and edges are created in the editor and unsupported items are flagged in a fidelity summary

**Scenario 2: Mermaid import**
- **Given** a Mermaid flowchart is provided
- **When** import runs
- **Then** the editor creates the internal diagram model and applies automatic layout

#### STORY-11: Export to SVG and PNG with explicit fidelity reporting

**As a** diagram author,
**I want** to export my diagram to common image formats,
**So that** I can share, publish, or review it outside the editor.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-08 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: SVG export**
- **Given** a diagram is editable and visible
- **When** the user exports to SVG
- **Then** a valid SVG file is generated that preserves the diagram content

**Scenario 2: PNG export**
- **Given** the diagram is ready for export
- **When** the user chooses PNG
- **Then** a PNG image is generated with the expected dimensions and visual state

### EPIC-07: Embedding and host integration

#### STORY-12: Expose a web component and React wrapper for host embedding

**As a** host application,
**I want** a simple integration contract for the editor,
**So that** I can embed the widget in a page or React app without custom integration work.

| Field | Value |
|-------|-------|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-08, STORY-09 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Web component integration**
- **Given** a host page loads the web component
- **When** the document payload and configuration are set
- **Then** the diagram renders and supports load/save and read-only mode without a backend

**Scenario 2: React integration**
- **Given** a React page renders `<GestureDiagram />`
- **When** it is initialized with props and a ref
- **Then** it exposes a supported host API and behaves consistently with the web component

### EPIC-08: Quality, accessibility, and demo validation

#### STORY-13: Deliver a stable demo and smoke test suite for the editor

**As a** maintainer,
**I want** the project to have a stable demo and smoke validation,
**So that** the editor remains releasable and regressions are caught early.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | qa-engineer |
| Type | technical |
| Dependencies | STORY-03, STORY-08, STORY-12 |
| Status | done |

**Acceptance Criteria:**

**Scenario 1: Demo loads**
- **Given** the demo app is started in a supported browser
- **When** the page loads
- **Then** the editor renders and a user can create, save, and reopen a document

**Scenario 2: CI smoke validation**
- **Given** a code change is committed
- **When** the pipeline runs
- **Then** the smoke suite flags major regressions before the merge is accepted

## Deferred / Could-Have Stories

### STORY-14: Add richer profile support for architecture-specific libraries

**As a** diagram author,
**I want** architecture-specific libraries and profile behavior,
**So that** domain-specific shape vocabulary matches my workflows.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-05 |
| Status | done |

### STORY-15: Prepare for collaboration adapters and future server-backed document sync

**As a** host application,
**I want** the editor to expose clear collaboration boundaries,
**So that** future shared editing can be added without rewriting the core product.

| Field | Value |
|-------|-------|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-08 |
| Status | done |

---

# Phase 1 Critical Gaps — EPIC-01 Canvas and Viewport

These stories fill the most glaring Phase 1 gaps identified in `gap-assessment.md`.

---

## EPIC-01: Canvas and Viewport (remaining)

### STORY-C01: Add undo/redo with keyboard shortcuts

**As a** diagram author,
**I want** to undo and redo every action using Ctrl+Z / Ctrl+Y,
**So that** I can recover from mistakes, bad recognitions, and accidental deletions.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Given an edit has been made, when Ctrl+Z is pressed, the last action is reversed and the canvas reflects the previous state.

**SC-2:** Given an undo has been applied, when Ctrl+Y or Ctrl+Shift+Z is pressed, the action is re-applied.

**SC-3:** The undo/redo buttons in the toolbar reflect the current stack state (enabled/disabled).

---

### STORY-C02: Add snap-to-grid and snap-to-shapes behavior

**As a** diagram author,
**I want** shapes to snap to a grid and to edges/centers of other shapes when I move them,
**So that** my diagrams stay aligned and look professional without manual effort.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Given snap-to-grid is enabled, when a shape is moved or placed, it aligns to the nearest grid point.

**SC-2:** Given a shape is dragged near another shape's edge or center, a smart guide appears and the moving shape snaps to the alignment guide.

**SC-3:** Snap can be temporarily disabled by holding a modifier key (e.g. Alt).

---

### STORY-C03: Add clipboard operations (copy/cut/paste/duplicate)

**As a** diagram author,
**I want** to copy, cut, paste, and duplicate shapes using standard keyboard shortcuts,
**So that** I can reuse elements and build diagrams faster.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-07 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Given a shape is selected, Ctrl+C copies it, Ctrl+X cuts it, and Ctrl+V pastes a copy offset from the original.

**SC-2:** Given a shape is selected, Ctrl+D duplicates it in-place with a small offset.

**SC-3:** Pasted/duplicated shapes have new stable IDs and are immediately selected.

---

### STORY-C04: Add minimap and fit-to-content navigation

**As a** diagram author,
**I want** a minimap showing my position on the canvas and a "fit to content" button,
**So that** I never lose my diagram when working on large canvases.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-02 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A minimap in a corner of the canvas shows all elements and a viewport indicator; clicking/dragging the minimap pans the viewport.

**SC-2:** A "Fit to content" button resets the viewport to show all elements at the maximum zoom that fits the canvas.

---

### STORY-C05: Add marquee (drag-box) selection and keyboard navigation

**As a** diagram author,
**I want** to drag-select multiple shapes at once and navigate with the keyboard,
**So that** I can select and manipulate groups of elements without manually shift-clicking each one.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dragging on an empty canvas area draws a selection rectangle; shapes fully inside are selected when the drag ends.

**SC-2:** Arrow keys nudge the selected element(s) by one grid unit; Shift+Arrow nudges by a larger step.

**SC-3:** Tab/Shift+Tab cycles focus through shapes in order.

---

### STORY-C06: Add document properties (title, background, canvas size hint)

**As a** diagram author,
**I want** to name my diagram, set its background color, and optionally define a canvas size,
**So that** exported documents look intentional and can be embedded with predictable framing.

| Field | Value |
|---|---|
| Story Points | 2 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-08 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A document settings panel lets the user set a title, background color, and optional width/height hint.

**SC-2:** These properties are saved in and loaded from the YAML document.

---

## EPIC-02: Gesture Recognition (remaining)

### STORY-G01: Expand recognized shape vocabulary (ellipse, diamond, text, triangle)

**As a** diagram author,
**I want** to draw ellipses, diamonds, text blocks, and triangles by gesture,
**So that** I can create flowcharts and diagrams without selecting tools.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Drawing a closed, roughly oval stroke recognizes as an ellipse/circle and places a clean ellipse.

**SC-2:** Drawing a closed, roughly diamond-shaped stroke (rotated square) recognizes as a diamond and places it.

**SC-3:** Drawing a quick horizontal scribble or tapping empty space opens an inline text element for immediate typing.

**SC-4:** Recognition accuracy for the full 6-shape set (rect, ellipse, diamond, triangle, line, text) is ≥ 85% on a recorded test corpus.

---

### STORY-G02: Add stroke ghost preview during drawing

**As a** diagram author,
**I want** to see a faint ghost of the recognized shape while I draw,
**So that** I can adjust the stroke before releasing and avoid surprises.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-G01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** While drawing a stroke, a semi-transparent preview of the current best-match shape appears in real time.

**SC-2:** If the recognition result changes during drawing (e.g. from line to ellipse), the ghost updates immediately.

**SC-3:** The ghost disappears when the stroke is committed or cancelled.

---

### STORY-G03: Implement context-aware gesture routing (create vs move vs connector)

**As a** diagram author,
**I want** the editor to understand whether I'm drawing a new shape, moving an existing one, or drawing a connector,
**So that** strokes behave as intended without a separate "mode" button.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-G01, STORY-CN01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Starting a stroke on an existing shape's connection port initiates a connector, not a new shape.

**SC-2:** Starting a stroke inside an existing shape with the move zone active initiates a move, not a new shape.

**SC-3:** Starting a stroke on empty canvas creates a new shape.

---

### STORY-G04: Add command gestures (scribble-to-delete, lasso selection)

**As a** diagram author,
**I want** to scribble over a shape to delete it and draw a loop around multiple shapes to select them,
**So that** I can edit quickly using only natural gestures.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-G03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Drawing a fast zig-zag scribble over a shape and releasing selects that shape for deletion; the palette confirms with a "Delete?" action.

**SC-2:** Drawing a closed loop around multiple shapes selects them all (lasso selection).

**SC-3:** Both gestures are undoable.

---

### STORY-G05: Build gesture accuracy test corpus and harness

**As a** developer,
**I want** a labeled corpus of recorded strokes and an accuracy harness,
**So that** recognition improvements can be measured and regressions detected automatically.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | qa-engineer |
| Type | technical |
| Dependencies | STORY-G01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** At least 50 labeled strokes per shape type (rect, ellipse, diamond, triangle, line, text) are recorded and committed.

**SC-2:** A vitest-based accuracy harness runs over the corpus and reports top-1 hit rate; a 85% threshold is enforced.

---

## EPIC-04: Inline Text Editing

### STORY-TX01: Add inline text editing inside shapes (click-to-type)

**As a** diagram author,
**I want** to double-click any shape to type a label directly inside it,
**So that** I can name every element without a separate text tool or property panel.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Double-clicking a shape enters edit mode; a cursor appears inside the shape and the user can type.

**SC-2:** Pressing Enter or clicking outside exits edit mode and persists the label in the YAML model.

**SC-3:** The label is rendered centered inside the shape by default and wraps if it exceeds the shape width.

**SC-4:** A newly drawn shape immediately enters text edit mode after recognition (opt-in, can be dismissed with Escape).

---

### STORY-TX02: Add text alignment and position control

**As a** diagram author,
**I want** text inside a shape to align where I tell it to,
**So that** I can place title text at the top, descriptions in the middle, and labels anywhere.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** The palette for a selected shape offers horizontal (left/center/right) and vertical (top/middle/bottom) text alignment options.

**SC-2:** Clicking inside the shape near a corner aligns text to that corner (top-left → top-left align) as spec'd in FR-MAN-5.

---

### STORY-TX03: Add connector labels (mid-label, start/end labels)

**As a** diagram author,
**I want** to add labels on connectors at the middle, start, and end,
**So that** I can annotate edge semantics (e.g. "yes/no", cardinalities, message names).

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01, STORY-CN02 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Double-clicking a connector adds a label at the midpoint.

**SC-2:** The palette for a selected connector offers separate label fields for start, middle, and end positions.

**SC-3:** Labels persist in the YAML model and render along the connector path.

---

### STORY-TX04: Add basic rich text formatting (bold, italic, links)

**As a** diagram author,
**I want** to bold, italicize, or add hyperlinks to text inside shapes,
**So that** key terms stand out and shapes can link to external resources.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** While editing text, Ctrl+B toggles bold, Ctrl+I toggles italic, and Ctrl+K adds a hyperlink.

**SC-2:** Formatted text is serialized in the YAML model and renders correctly on load.

---

### STORY-TX05: Add auto-fit text (shrink-to-fit and grow-shape modes)

**As a** diagram author,
**I want** shapes to automatically resize to fit their text or for text to shrink to fit,
**So that** labels never overflow or hide behind shape borders.

| Field | Value |
|---|---|
| Story Points | 2 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Each shape has an overflow mode property: "grow shape" (default) or "shrink text"; the palette allows switching.

**SC-2:** In "grow shape" mode, typing more text than fits expands the shape height automatically.

---

## EPIC-05: Connectors (full implementation)

### STORY-CN01: Render connection ports on shapes and hover-activate them

**As a** diagram author,
**I want** to see connection ports appear on a shape when I hover over it,
**So that** I know where I can start a connector without trial and error.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Hovering a shape shows 4 port handles (top, right, bottom, left) at its edge midpoints.

**SC-2:** Port handles are styled distinctly from resize handles; they are at least 12px touch targets.

**SC-3:** Port positions are stored in the shape type definition and can be overridden per shape.

---

### STORY-CN02: Implement drag-to-connect between shapes with route rendering

**As a** diagram author,
**I want** to drag from a port on one shape and drop it on another shape to create a connector,
**So that** I can build connected diagrams with correctly routed edges.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-CN01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dragging from a port renders a live connector preview that follows the cursor.

**SC-2:** Dropping on a valid target shape connects the two shapes; the connector is stored with `connector.fromId` and `connector.toId` in the YAML model.

**SC-3:** Dragging with an active connector over valid targets highlights them.

**SC-4:** The connector follows the default routing (straight) and stays connected when either shape is moved.

---

### STORY-CN03: Add drag-to-create-target flow (drop on empty canvas creates a new node)

**As a** diagram author,
**I want** to drag a connector onto empty canvas and have the palette appear so I can create the target shape,
**So that** I can build diagrams by extending flows without first placing shapes.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-CN02 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dropping an active connector on empty canvas places a placeholder shape and opens the palette with shape-type options.

**SC-2:** Choosing a shape type from the palette converts the placeholder and finalizes the connector.

**SC-3:** The new shape's position is where the drag ended, adjusted to align to the grid.

---

### STORY-CN04: Add orthogonal connector routing with obstacle avoidance

**As a** diagram author,
**I want** connectors to route around shapes and align to a grid,
**So that** my diagrams are readable without manually adjusting every connector.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-CN02 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A connector can be configured as "straight", "orthogonal", or "curved" via the palette.

**SC-2:** Orthogonal connectors route with right-angle bends and avoid overlapping connected shapes.

**SC-3:** Moving a connected shape re-routes the connector automatically.

---

### STORY-CN05: Add manual connector waypoints

**As a** diagram author,
**I want** to drag mid-points on connectors to add waypoints and customize routing,
**So that** I can override automatic routing when needed for clarity.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-CN04 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dragging the middle of a connector segment adds a waypoint and bends the connector.

**SC-2:** Waypoints are serialized in the YAML model and restored on load.

**SC-3:** Double-clicking a waypoint removes it.

---

### STORY-CN06: Add connector styling palette (arrowhead, dash, color, line style)

**As a** diagram author,
**I want** to configure the visual style of each connector from the palette,
**So that** I can distinguish different edge semantics visually.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-CN02, STORY-TX03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Selecting a connector opens the palette with: arrowhead style (none/open/filled), line dash pattern (solid/dashed/dotted), color, and line width.

**SC-2:** Changes update immediately and persist in the model.

---

### STORY-CN07: Handle connectors to hidden/deleted endpoints gracefully

**As a** diagram author,
**I want** the editor to clearly indicate and repair invalid connector states,
**So that** my diagram never enters a broken state after deleting or hiding connected shapes.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-CN02, STORY-LY01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** If a connector's source or target is deleted, the connector is also removed or flagged as dangling.

**SC-2:** If a connector's source or target is on a hidden layer, the connector is hidden and a "hidden connections" indicator appears on the visible endpoint.

---

## EPIC-06: Gizmos and Direct Manipulation

### STORY-GM01: Implement hover-zone gizmo system (resize / rotate / connect zones)

**As a** diagram author,
**I want** contextual gizmos to appear based on where I hover over a shape,
**So that** I can resize, rotate, or connect without clicking through a toolbar.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-CN01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Hovering over a shape corner shows resize cursor and handles; dragging resizes.

**SC-2:** Hovering just outside a shape corner shows rotate cursor; dragging rotates the shape.

**SC-3:** Hovering over a shape's edge midpoint shows the connect-port cursor.

**SC-4:** Cursor changes accurately reflect the active zone.

---

### STORY-GM02: Add rotate gizmo with snap angles

**As a** diagram author,
**I want** to rotate shapes by dragging a rotate handle with angle snapping,
**So that** I can place rotated shapes that look clean and consistent.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-GM01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dragging the rotate handle outside a shape's corner rotates the shape freely.

**SC-2:** Holding Shift snaps rotation to 15-degree increments.

**SC-3:** Rotation angle is stored in the YAML model and restored on load.

**SC-4:** Connected connectors re-route when a connected shape is rotated.

---

### STORY-GM03: Add element lock/unlock per shape, group, and layer

**As a** diagram author,
**I want** to lock individual shapes or entire layers so they cannot be accidentally moved,
**So that** background or reference elements stay put while I work.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-06 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** The palette for a selected shape includes "Lock" and "Unlock" actions.

**SC-2:** Locked shapes cannot be moved, resized, or deleted by direct manipulation; they are visually distinguished (lock icon overlay).

**SC-3:** Lock state is persisted in the YAML model.

---

### STORY-GM04: Add touch-friendly gizmo targets (≥44px, tap-zone mode)

**As a** tablet user,
**I want** gizmos to be large enough to tap accurately and activate correctly via tap zones,
**So that** I can edit diagrams on a large-screen touch device without a mouse.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-GM01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** All interactive gizmo handles are at least 44×44px touch targets.

**SC-2:** Tapping a shape reveals large touch-gizmo handles around its perimeter; tapping a corner zone triggers resize mode.

**SC-3:** Double-tap on a shape starts inline text editing.

**SC-4:** Two-finger pinch zooms the canvas; one-finger drag on empty canvas pans.

---

### STORY-GM05: Add multi-selection manipulation tools (align, distribute, match size)

**As a** diagram author,
**I want** alignment and distribution commands for multi-selected shapes,
**So that** I can lay out complex diagrams cleanly without manual position arithmetic.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-C05 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** With ≥2 shapes selected, the toolbar shows: align left/center/right/top/middle/bottom, distribute horizontally/vertically, and match width/height.

**SC-2:** Each operation is applied atomically and is undoable.

---

### STORY-GM06: Add format painter (copy style to other shapes)

**As a** diagram author,
**I want** to copy the style from one shape and apply it to others with one click,
**So that** I can quickly make shapes look consistent.

| Field | Value |
|---|---|
| Story Points | 2 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Clicking "Copy Style" in the palette stores the current shape's style; then clicking other shapes applies that style.

---

## EPIC-07: Layers Panel

### STORY-LY01: Implement layer panel (create, rename, reorder, toggle visibility/lock)

**As a** diagram author,
**I want** a layer panel where I can create, reorder, rename, and toggle layers,
**So that** I can organize complex diagrams into separate, controllable visual planes.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-07 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A layer panel lists all layers; each row has visibility, lock, and color-tag controls.

**SC-2:** Layers can be created, renamed inline, reordered by drag, and deleted (with a confirmation if they have content).

**SC-3:** All changes persist in the YAML model and restore on load.

---

### STORY-LY02: Move shapes between layers from the palette and outline

**As a** diagram author,
**I want** to move any shape to a different layer via the context palette or a "send to layer" command,
**So that** I can reorganize without deleting and recreating shapes.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-LY01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** The palette for a selected shape includes a "Send to Layer" submenu showing available layers.

**SC-2:** Connectors that cross layers remain valid after the move.

---

### STORY-LY03: Add layer focus and solo modes

**As a** diagram author,
**I want** to "solo" one layer or "dim" all other layers,
**So that** I can focus on editing one layer without visual distraction.

| Field | Value |
|---|---|
| Story Points | 2 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-LY01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Holding Alt and clicking a layer's visibility icon enters "solo mode": all other layers dim to 20% opacity.

**SC-2:** Clicking any layer's visibility icon again exits solo mode.

---

### STORY-LY04: Cross-layer connector rendering and hidden-endpoint indicator

**As a** diagram author,
**I want** connectors to remain visible when they cross layers, and to see an indicator when an endpoint is on a hidden layer,
**So that** cross-layer relationships are clear and I never lose track of connections.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-LY01, STORY-CN07 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Connectors between visible shapes on different layers render normally.

**SC-2:** If a connector endpoint's layer is hidden, the connector is hidden and a small "hidden connection" dot indicator appears on the visible endpoint.

---

## EPIC-08: Groups, Containers, and Hierarchies

### STORY-HC01: Add container shapes with child ownership and auto-size

**As a** diagram author,
**I want** to create container shapes (frames/swimlanes) that own child shapes and auto-resize around them,
**So that** I can visually group elements into bounded domains.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-07 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A container shape type is available; creating shapes inside it or dragging shapes into it re-parents them.

**SC-2:** The container auto-resizes to wrap all children with configurable padding.

**SC-3:** Moving the container moves all children; deleting the container asks whether to delete or release children.

**SC-4:** Container and children are stored with parent references in the YAML model.

---

### STORY-HC02: Add drag-to-reparent (drag into/out of containers)

**As a** diagram author,
**I want** to drag any shape into a container to nest it, or drag it out to un-nest it,
**So that** I can restructure diagrams without deleting and recreating hierarchies.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-HC01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dragging a shape over a container highlights the container as a drop target.

**SC-2:** Dropping a shape inside a container re-parents it (model `parentId` updated, layer inherited).

**SC-3:** Dragging a shape from a container to empty canvas releases it from the parent.

---

### STORY-HC03: Add container auto-layout (row/column/grid)

**As a** diagram author,
**I want** a container to automatically arrange its children in rows, columns, or a grid,
**So that** I can build neat structured layouts without manually positioning each child.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-HC01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A container can be set to a layout mode (free, row, column, grid) via the palette.

**SC-2:** In row/column/grid mode, children are automatically positioned; adding or removing children triggers a re-layout.

**SC-3:** Layout changes are undoable.

---

### STORY-HC04: Add collapse/expand for containers

**As a** diagram author,
**I want** to collapse a container into its title header and expand it back,
**So that** I can declutter complex diagrams without losing content.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-HC01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Clicking a collapse toggle on a container hides its children and shrinks the container to a title-only bar.

**SC-2:** Connectors that reach into a collapsed container re-route to the container border.

---

### STORY-HC05: Add outline/tree view panel for layer → group → shape hierarchy

**As a** diagram author,
**I want** an outline panel showing the entire document tree (layers → groups → shapes),
**So that** I can navigate, rename, reorder, and hide/lock elements from a structured list view.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-LY01, STORY-HC01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** An outline panel lists all layers with collapsible children (groups → shapes).

**SC-2:** Clicking an item in the outline selects it on the canvas.

**SC-3:** Dragging items in the outline reorders or reparents them.

**SC-4:** Outline rows have inline visibility/lock toggles and a search/filter field.

---

### STORY-HC06: Add global auto-layout ("apply layout" command)

**As a** diagram author,
**I want** to apply an automatic layout algorithm (layered/DAG, tree, radial) to my whole diagram or a selection,
**So that** I can quickly clean up tangled imported diagrams or rough sketches.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-HC01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A "Layout" command in the toolbar opens a dialog to choose an algorithm (layered, tree, radial, grid).

**SC-2:** Applying a layout repositions all shapes and re-routes all connectors; hand-locked elements are not moved.

**SC-3:** Layout application is undoable.

---

## EPIC-09: Libraries, Icons, and Images

### STORY-LB01: Add shape library browser panel and basic built-in library

**As a** diagram author,
**I want** to browse a panel of library shapes and drag them onto the canvas,
**So that** I can place complex shapes without drawing them from scratch.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A library panel shows searchable categories of shapes (Basic Shapes, Flowchart, etc.).

**SC-2:** Dragging a shape from the library panel onto the canvas places it as a diagram element.

**SC-3:** The built-in library includes at least 20 commonly-used shapes across 2 categories.

---

### STORY-LB02: Add image loading and use as shape fill or standalone node

**As a** diagram author,
**I want** to import images by drag-drop, paste, or file upload and use them inside shapes or as standalone nodes,
**So that** I can annotate diagrams with screenshots, logos, or icons.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-LB01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Dragging or pasting an image file onto the canvas creates a standalone image node.

**SC-2:** An image can be set as the fill/background of any shape via the palette.

**SC-3:** Images are stored by content hash reference in the YAML document.

---

### STORY-LB03: Sanitize embedded SVG content and asset references

**As a** security-conscious developer,
**I want** all imported SVG and HTML label content to be sanitized before rendering,
**So that** the editor cannot be used as an XSS vector in host applications.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-LB02 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Imported SVG content strips `<script>`, event handlers, `<foreignObject>`, and external URL references before rendering.

**SC-2:** HTML in shape labels is sanitized (only allowed safe tags/attributes).

**SC-3:** A test suite covers known XSS vectors (inline script, data: URIs, javascript: hrefs).

---

## EPIC-10: Document Model Hardening

### STORY-DM01: Introduce operations-based mutation model (all edits as serializable ops)

**As a** developer preparing for collaboration,
**I want** all model mutations to go through a typed, serializable op layer,
**So that** the collaboration adapter and history system have a stable foundation.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-08, STORY-C01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** All shape create/delete/move/resize/style changes are expressed as `Op` objects (set-property, create, delete, reparent, reorder, text-edit, asset-ref).

**SC-2:** Ops are applied through a single `applyOp(op)` function; no direct model mutation outside this path.

**SC-3:** The undo stack is implemented as a list of inverse ops.

**SC-4:** Ops are serializable to JSON (required for future collaboration).

---

### STORY-DM02: Add named style tokens/themes

**As a** diagram author,
**I want** to define named style tokens (e.g. "primary color") and apply them to multiple shapes,
**So that** I can restyle my entire diagram in one place.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-DM01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** The document model supports named style tokens (color, font, stroke-width).

**SC-2:** Shapes can reference a token by name; updating the token updates all shapes that reference it.

---

### STORY-DM03: Add schema migration runner for document versions

**As a** developer,
**I want** documents from older schema versions to automatically migrate when opened,
**So that** users never lose saved work after an upgrade.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-08 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Each schema version bump ships a migration function; opening an older document runs all applicable migrations in sequence.

**SC-2:** Fixture files for each past schema version are stored as regression test inputs.

---

## EPIC-11: Import/Export Improvements

### STORY-IE01: Add Mermaid sequence diagram import

**As a** diagram author,
**I want** to import Mermaid sequence diagrams,
**So that** I can visualize message flows from existing documentation.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-10 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A valid Mermaid `sequenceDiagram` source is imported as nodes (actors/lifelines) and connectors (messages).

**SC-2:** Auto-layout arranges actors in a row and messages in vertical sequence order.

---

### STORY-IE02: Add PDF export

**As a** diagram author,
**I want** to export my diagram as a PDF file,
**So that** I can include it in reports and documents.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-11 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** A "Export PDF" action in the persistence controls generates and downloads a PDF of the current diagram.

**SC-2:** The PDF respects the document size hint if set; otherwise frames the content.

---

### STORY-IE03: Improve draw.io import fidelity (layers, groups, compressed XML)

**As a** diagram author,
**I want** richer draw.io import (layers, groups, compressed files),
**So that** complex draw.io diagrams import with their structure intact.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-10 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** Compressed draw.io files (base64 + deflate) are detected and decompressed before parsing.

**SC-2:** draw.io layers map to diagram layers.

**SC-3:** draw.io groups and containers map to grouped elements.

---

### STORY-IE04: Add draw.io export (round-trip support)

**As a** diagram author,
**I want** to export diagrams back to draw.io format,
**So that** I can share with colleagues who use draw.io and round-trip edits.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-IE03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** An "Export draw.io" action generates a valid `.drawio` XML file.

**SC-2:** A round-trip test verifies that importing and re-exporting a corpus of sample draw.io files produces semantically equivalent output.

---

## EPIC-12: Collaboration

### STORY-COL01: Harden the document model with per-property LWW operation semantics

**As a** developer,
**I want** all shape property changes to be expressed as per-property LWW ops with hybrid logical clocks,
**So that** concurrent edits to different properties of the same shape merge cleanly.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-DM01 |
| Status | done |

---

### STORY-COL02: Build a reference WebSocket collaboration server and sync adapter

**As a** developer,
**I want** a reference WebSocket server that sequences ops and relays them to connected clients,
**So that** multiple users can edit the same diagram in real time.

| Field | Value |
|---|---|
| Story Points | 13 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-COL01 |
| Status | done |

---

### STORY-COL03: Add real-time presence (cursors, selections, who is editing)

**As a** collaborating author,
**I want** to see where other users are on the canvas and what they have selected,
**So that** I can coordinate editing without talking out of band.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-COL02 |
| Status | done |

---

### STORY-COL04: Add multi-user undo (per-user inverse op stack)

**As a** collaborating author,
**I want** my undo to only undo my own edits,
**So that** I do not accidentally undo a collaborator's work.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-COL01 |
| Status | done |

---

### STORY-COL05: Add offline op queue for disconnected editing

**As a** user in an unstable network,
**I want** to keep editing while offline and have my changes sync when reconnected,
**So that** I never lose work due to connectivity issues.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-COL02 |
| Status | done |

---

## EPIC-13: History and Versioning

### STORY-VER01: Add named version/commit checkpoints

**As a** diagram author,
**I want** to create named snapshots of the current diagram state,
**So that** I can bookmark "approved" versions and return to them.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-DM01 |
| Status | done |

---

### STORY-VER02: Add version history panel and visual diff

**As a** diagram author,
**I want** to see a timeline of versions and visually compare any two,
**So that** I can track how the diagram evolved and identify who changed what.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-VER01 |
| Status | done |

---

### STORY-VER03: Add per-element history and attribution ("blame")

**As a** diagram author,
**I want** to hover any shape and see who created or last modified it,
**So that** I can trace the origin of decisions in collaborative diagrams.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-VER01 |
| Status | done |

---

### STORY-VER04: Add restore-as-new-commit

**As a** diagram author,
**I want** to restore any past version as a new commit without rewriting history,
**So that** I can roll back safely.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-VER01 |
| Status | done |

---

## EPIC-14: Diagram Profiles (full SDK)

### STORY-PR01: Build profile SDK and manifest schema

**As a** developer,
**I want** a typed profile SDK (vocabulary, grammar rules, layout, gesture extensions, I/O mappers),
**So that** new diagram types can be added as plugins without modifying core code.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | solution-architect |
| Type | technical |
| Dependencies | STORY-G03 |
| Status | done |

---

### STORY-PR02: Implement a complete flowchart profile

**As a** diagram author,
**I want** a flowchart profile that provides labeled shapes (Decision, Process, Terminator, etc.), valid connection rules, and a Mermaid export mapper,
**So that** I can build standard flowcharts with auto-validation.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-PR01 |
| Status | done |

---

### STORY-PR03: Implement an architecture/AWS profile with shape library

**As a** developer,
**I want** an AWS architecture profile with service shapes, VPC/Subnet containers, and constraint rules,
**So that** I can draw AWS diagrams with correct vocabulary and instant feedback.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | could-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-PR01, STORY-LB01 |
| Status | done |

---

### STORY-PR04: Implement a whiteboard/sticky-note profile

**As a** team,
**I want** a simple sticky-note/whiteboard profile with quick shape creation and free-form text,
**So that** I can run brainstorming sessions using the same tool as for architecture diagrams.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-PR01 |
| Status | done |

---

### STORY-PR05: Implement a UML class diagram profile

**As a** developer,
**I want** a UML class diagram profile (Class, Interface, Abstract, Enum, associations/inheritance edges, member notation),
**So that** I can document class hierarchies with standard UML notation.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | solution-architect |
| Type | feature |
| Dependencies | STORY-PR01 |
| Status | done |

---

### STORY-PR06: Add profile auto-detection and profile picker

**As a** diagram author,
**I want** the editor to suggest a profile based on what I draw and provide a profile switcher,
**So that** I get context-specific shape suggestions without manually configuring profiles.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | could-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-PR01 |
| Status | done |

---

## EPIC-15: Embedding and Hosting

### STORY-EMB01: Add comprehensive CSS custom property theming and dark mode

**As a** portal developer,
**I want** to theme the editor using CSS custom properties and switch to dark mode,
**So that** the editor matches my host application's design system.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-12 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** All editor colors, fonts, border-radius, and spacing are defined via CSS custom properties documented with defaults.

**SC-2:** Setting `data-theme="dark"` or the OS prefers-color-scheme switches the editor to a dark palette.

---

### STORY-EMB02: Add iFrame postMessage embedding protocol

**As a** host developer with strict CSP,
**I want** to embed the editor in an iFrame and communicate via postMessage,
**So that** I can isolate the editor from my host page's security context.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | feature |
| Dependencies | STORY-12 |
| Status | done |

---

### STORY-EMB03: Add headless/Node.js server-side rendering and export

**As a** CI pipeline or export service,
**I want** to render diagrams and export SVG/PNG without a browser,
**So that** I can generate thumbnails and documentation assets in a build pipeline.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-11 |
| Status | done |

---

### STORY-EMB04: Add plugin/adapter registry for host configuration

**As a** host developer,
**I want** to declaratively register which persistence, collaboration, history, and profile adapters are active for my embedding,
**So that** I can configure the editor's capabilities without modifying its code.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-12, STORY-PR01 |
| Status | done |

---

## EPIC-16: Accessibility and Onboarding

### STORY-A11Y01: Add keyboard navigation and creation (keyboard-first editing)

**As a** keyboard-only user,
**I want** to create, select, connect, and edit shapes entirely with the keyboard,
**So that** I can use the editor without a mouse or touch.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | technical |
| Dependencies | STORY-GM01 |
| Status | done |

---

### STORY-A11Y02: Add screen-reader semantics for diagram content

**As a** visually impaired user,
**I want** the diagram canvas to expose its structure (shapes, labels, connections) to assistive technology,
**So that** I can navigate and understand the diagram without vision.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | technical |
| Dependencies | STORY-HC05 |
| Status | done |

---

### STORY-A11Y03: Add onboarding/gesture cheat-sheet overlay

**As a** new user,
**I want** an interactive cheat-sheet showing available gestures, keyboard shortcuts, and interaction patterns,
**So that** I can discover the tool's capabilities without reading documentation.

| Field | Value |
|---|---|
| Story Points | 2 |
| Priority | should-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-G01 |
| Status | done |

---

## EPIC-17: Security

### STORY-SEC01: Defend against malicious import files (XML entity expansion, bombs)

**As a** developer,
**I want** the import parsers to defend against XML entity expansion attacks, decompression bombs, and circular structures,
**So that** the editor cannot be crashed or exploited via a crafted import file.

| Field | Value |
|---|---|
| Story Points | 3 |
| Priority | must-have |
| Assigned Agent | tech-lead |
| Type | technical |
| Dependencies | STORY-IE03 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** XML parser rejects documents with entity expansion exceeding a safe limit.

**SC-2:** Compressed draw.io files are size-checked before decompression; payloads exceeding 10 MB are rejected.

**SC-3:** Recursive/circular parent references in imported documents are detected and rejected.

---

## EPIC-18: Quality, Performance, and Design

### STORY-QA01: Establish a performance benchmark at 5k elements

**As a** developer,
**I want** an automated benchmark that measures FPS during panning/zooming with 5k elements,
**So that** rendering regressions are detected before they reach users.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | qa-engineer |
| Type | technical |
| Dependencies | STORY-02 |
| Status | done |

---

### STORY-QA02: Add Playwright E2E tests for main user flows

**As a** developer,
**I want** Playwright-based E2E tests covering draw, connect, label, save, load, and import flows,
**So that** regressions in user-facing behaviors are caught automatically.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | should-have |
| Assigned Agent | qa-engineer |
| Type | technical |
| Dependencies | STORY-CN02, STORY-TX01 |
| Status | done |

---

### STORY-QA03: Add visual regression test suite

**As a** developer,
**I want** screenshot-based visual regression tests for each shape type, gizmo state, and connector style,
**So that** unintended rendering changes are flagged before merge.

| Field | Value |
|---|---|
| Story Points | 5 |
| Priority | could-have |
| Assigned Agent | qa-engineer |
| Type | technical |
| Dependencies | STORY-G01, STORY-CN06 |
| Status | done |

---

### STORY-QA04: Overhaul editor visual design (professional UI layout and gizmo design)

**As a** diagram author,
**I want** a polished, professional editor interface with a proper sidebar, canvas chrome, and well-designed controls,
**So that** the tool looks trustworthy and is pleasant to use.

| Field | Value |
|---|---|
| Story Points | 8 |
| Priority | must-have |
| Assigned Agent | react-frontend-developer |
| Type | feature |
| Dependencies | STORY-TX01, STORY-LY01 |
| Status | done |

**Acceptance Criteria:**

**SC-1:** The editor uses a three-panel layout: left sidebar (layers/outline/library), central canvas, right properties panel.

**SC-2:** Toolbar is minimal and fixed at the top; overflow actions collapse into a "…" menu.

**SC-3:** Gizmos use consistent size, color, and hover feedback aligned to a design token system.

**SC-4:** All controls are pixel-consistent and follow an 8px grid.

---

### STORY-QA05: Implement license audit in CI (NFR-LIC-1)

**As a** project maintainer,
**I want** automated license auditing in CI that flags non-permissive dependencies,
**So that** the Apache-2.0 license commitment is maintained as the dependency tree grows.

| Field | Value |
|---|---|
| Story Points | 2 |
| Priority | should-have |
| Assigned Agent | devops-engineer |
| Type | technical |
| Dependencies | none |
| Status | done |

---

## Dependency Highlights (full scope)

### Critical path for a real Phase 1 MVP (in order)

1. `STORY-C01` (undo/redo) → all story groups depend on undoability
2. `STORY-TX01` (inline text) → connectors, labels, profiles
3. `STORY-CN01` (ports) → `STORY-CN02` (connect) → `STORY-CN03` (drag-to-create)
4. `STORY-G01` (shape set) → `STORY-G02` (ghost preview) → `STORY-G03` (routing)
5. `STORY-GM01` (hover zones) → `STORY-GM02` (rotate) → `STORY-GM04` (touch)
6. `STORY-QA04` (visual design overhaul) — should run in parallel with the above

### Phase 0.5 Quality Foundation critical path (NEW stories — do this first)

These eight new stories form a dependency cluster that underpins everything else. The order within Phase 0.5:

1. `STORY-NEW03` (shape definition architecture) — foundational; NEW04, NEW06, NEW08 all depend on it
2. `STORY-NEW02` (render pipeline) — foundational; NEW06's ghost preview and NEW01's pie menu animation both depend on it
3. `STORY-NEW04` (shape pack loader) → `STORY-NEW08` (library panel)
4. `STORY-NEW06` (rebuilt recognizer) — requires NEW03 to source gesture templates from ShapeDefinition
5. `STORY-NEW05` (design system) → `STORY-NEW01` (pie menu) → `STORY-NEW07` (style system)

Recommended parallelism:
- Iteration A: NEW03 + NEW02 (architecture + rendering — same engineer pair)
- Iteration B: NEW04 + NEW06 + NEW05 (packs + recognizer + design system bootstrap)
- Iteration C: NEW01 + NEW07 + NEW08 (pie menu + styles + library panel)

### Phase 1 prerequisites (unchanged, now after Phase 0.5)

1. `STORY-C01` (undo/redo) → all story groups depend on undoability
2. `STORY-TX01` (inline text) → connectors, labels, profiles
3. `STORY-CN01` (ports) → `STORY-CN02` (connect) → `STORY-CN03` (drag-to-create)
4. `STORY-G01` (shape set) → `STORY-G02` (ghost preview) → `STORY-G03` (routing)
5. `STORY-GM01` (hover zones) → `STORY-GM02` (rotate) → `STORY-GM04` (touch)

### Phase 2 prerequisites

- `STORY-LY01` (layers) → `STORY-LY02` → `STORY-HC01` (containers) → `STORY-HC05` (outline)
- `STORY-DM01` (ops model) → `STORY-C01`, `STORY-COL01`, `STORY-VER01`

### Phase 3/4 prerequisites

- `STORY-PR01` (profile SDK) → all profile stories
- `STORY-COL01` (op semantics) → `STORY-COL02` (server) → `STORY-COL03/04/05`

## Notes

- The gap analysis (`spec/business/gap-assessment.md`) establishes that Iterations 1–4 delivered ~25% of Phase 1 MVP requirements. STORY-01–15 are done at skeleton/stub level.
- **v2.2 update (2026-11-30):** STORY-NEW01–08 (Phase 0.5 Quality Foundation) were added based on second user feedback review. These address: rendering flicker, hardcoded shape architecture, flat-button palette design, missing professional design system, shallow gesture recognizer, and no style system. These 8 stories must be completed before Phase 1 work is re-attempted.
- The Phase 1 stories (C01–C06, G01–G06, TX01–TX05, CN01–CN07, GM01–GM06) remain valid but should be re-implemented on top of the Phase 0.5 architecture (ShapeDefinition, stable render pipeline, design tokens).
- STORY-QA04 (visual design overhaul, originally a Phase 1 story) is **superseded by STORY-NEW05**, which is more comprehensive and architecturally grounded. QA04 can be closed once NEW05 is accepted.
