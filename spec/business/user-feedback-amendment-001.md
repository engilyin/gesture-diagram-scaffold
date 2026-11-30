---
spec_id: AMEND-001
title: "User Feedback Amendment — Critical UX Defects in Gesture Flow"
version: "1.0.0"
status: active
type: amendment
created: 2026-10-30
authors:
  - User feedback (consolidated by Solution Architect Agent)
---

# User Feedback Amendment: Gesture → Shape Flow Is Broken

## Feedback received (verbatim summary)

> "Shapes are not created at all! Instead it asks a stupid dialog on top — gives 2 unclear options and leaves the gesture as a random ink blob. The YAML is weird, storing random shape coordinates. We are building a vector graphics editor instead of a diagram editor. Other shapes not supported at all. Connectors must exist. The context menu should let you define color, type (according to profile), change the shape using gizmos, move it, and pick the shape type from available options."

---

## Root-Cause Analysis

### Problem 1: Recognition confidence thresholds are set to fail

In `EditorSurface.tsx`, the `shouldConfirmFallback` flag is `true` when:
- `result.confidence < 0.75` — the recognizer only gives `0.84` for a well-drawn rectangle; any imperfect stroke falls through
- `decision.kind === "ink"` — `evaluateAmbiguity` returns `"ink"` for anything with rect score < 0.78 OR gap-from-second < 0.12; these are unrealistically strict for freehand input

**Net effect:** Nearly every real-user stroke triggers the fallback panel instead of placing a shape. The editor effectively refuses to recognize gestures.

### Problem 2: The fallback panel is the wrong affordance

`GestureFallbackPanel` is a **blocking banner** with two unclear options:
- "Keep as Ink" → stores a blob of raw point coordinates in YAML (looks like garbage)
- "Dismiss" → discards the stroke entirely

This is not a diagram editor flow. The user loses the stroke and has nothing to show for their gesture. The intent was: *place a shape and let the user refine it*, not *fail to place anything and ask a binary question*.

### Problem 3: Only rect and line shapes exist

The recognizer and shape factory only support `rect`, `line`, and `ink`. A diagram editor must have at minimum: `rect`, `ellipse/oval`, `diamond/decision`, `text block`, and `line/connector`. Without these, the tool cannot draw standard flowcharts or any common diagram type.

### Problem 4: Context palette does not offer shape customization

`ContextPalette` shows: Convert, Duplicate, Style (cycles colors), Group, Ungroup, Delete. There is no shape type picker, no color picker UI, no way to change a rectangle to a diamond.

### Problem 5: YAML stores raw ink point arrays

When the user "Keeps as Ink", the YAML stores hundreds of raw `[x, y]` coordinate pairs for a single stroke. This makes the file unreadable and is semantically wrong for a diagram editor.

---

## Desired Behavior (UX Redesign)

### Correct gesture flow

```
User draws stroke
      │
      ▼
Always recognize → pick best-guess shape type
      │
      ▼
Immediately place clean shape on canvas (rect / ellipse / diamond / text / line)
      │
      ▼
Show FLOATING SHAPE PICKER near the placed shape (not a blocking banner):
  ┌─────────────────────────────────────┐
  │  [■ Rect] [● Oval] [◆ Diamond]      │
  │  [T Text] [→ Arrow]  ···  [~ Ink]   │
  │  ─────────────────────────────────  │
  │  Color: [■][■][■][■][■]  [+ custom] │
  └─────────────────────────────────────┘
  Clicking a shape type converts the placed shape immediately.
  Picking a color applies it immediately.
  Clicking "~ Ink" is the escape hatch; it replaces the shape with the raw stroke.
  Clicking elsewhere dismisses the picker.
      │
      ▼
Shape stays on canvas. User can continue drawing next shape or open palette to further configure.
```

### Shape placement rules

- **Confidence ≥ 0.45:** place the best-guess shape automatically; show the shape picker.
- **Confidence < 0.45 (tiny unclear scribble):** show shape picker in "create" mode (no auto-placed shape; picker acts as a mini palette to pick what to create).
- **"Keep as Ink" is never the primary flow.** It is a small secondary option in the shape picker, not a banner. Ink should be rare (annotation only).

### Context palette on existing selection

When a shape is already placed and selected:
- Shows: [shape type icons to convert to] + [color swatches] + [Delete] + [Duplicate] + [style: filled / outlined / dashed]
- Does NOT show "Style" as an opaque cycling action — show the actual colors

---

## Immediate Actionable Stories

These stories should be in the **next iteration** (priority P0):

| ID | Title | Impact |
|----|-------|--------|
| STORY-FIX01 | Replace blocking fallback panel with inline floating shape picker | Fixes the core UX regression |
| STORY-FIX02 | Lower recognition thresholds so gestures always produce a shape | Fixes shapes not being created |
| STORY-FIX03 | Add ellipse, diamond, and text shape types | Fixes "only rect recognized" |
| STORY-FIX04 | Redesign context palette to show shape type picker and color swatches | Fixes useless palette |
| STORY-FIX05 | Remove ink as a primary output; relegate to annotation fallback | Fixes weird YAML |
