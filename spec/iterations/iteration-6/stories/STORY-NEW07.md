---
id: STORY-NEW07
title: "Style system: theme tokens, style presets, and sticky-style inheritance"
iteration: 6
phase: 3
type: feature
agent: react-frontend-developer
project: gesture-diagram
points: 5
priority: must-have
dependencies: [STORY-NEW05]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW07
branch: feature/STORY-NEW07-style-system
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 3 — Wait for STORY-NEW05 to merge to `develop` before starting implementation.**
> After NEW05 merges, rebase: `git -C solutions/worktrees/gesture-diagram/STORY-NEW07 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW07`
> **Branch:** `feature/STORY-NEW07-style-system`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author,
**I want** to change a shape's style in one or two clicks and have my choice carry forward to new shapes of the same type,
**So that** I can build consistent, good-looking diagrams quickly without tedious per-shape configuration.

## Context

Currently every shape is created with the same hardcoded default style and there is no easy way to restyle it. This story adds a **Style** section in the right inspector, 6 curated one-click style presets, and a sticky-style context so new shapes inherit the last applied style for their type. All style changes are applied as `Op` objects through the operations model and are undoable. Style values in the YAML document may reference named theme tokens (e.g. `fill: "@accent-100"`) so a future theme change updates all shapes that use the token.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Component | `src/ui/inspector/StyleSection.tsx` | Fill swatch row, stroke color, stroke width, opacity, corner radius, style presets |
| Component | `src/ui/inspector/StyleSection.css` | Style section CSS |
| Component | `src/ui/inspector/StylePresets.tsx` | 6 preset buttons with live shape previews |
| State | `src/core/model/stickyStyle.ts` | `StickyStyleContext`: stores last-used style per shape kind, provides `getStyle(kind)` / `setStyle(kind, style)` |
| Test | `src/core/model/__tests__/stickyStyle.test.ts` | Unit tests for sticky-style context |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/ui/inspector/RightInspector.tsx` | Render `<StyleSection>` when a node is selected |
| `src/App.tsx` | Use `stickyStyleContext.getStyle(kind)` when creating new shapes |

## Code Skeleton

### `src/core/model/stickyStyle.ts`

```ts
import type { StyleRef } from '../../types/diagram'

class StickyStyleContext {
  private readonly lastStyle = new Map<string, StyleRef>()
  private enabled = true

  get isEnabled(): boolean { return this.enabled }
  toggle(): void { this.enabled = !this.enabled }

  /** Get the sticky style for a shape kind, or the shape's defaultStyle if none stored */
  getStyle(kind: string, fallback: StyleRef = {}): StyleRef {
    if (!this.enabled) return fallback
    return this.lastStyle.get(kind) ?? fallback
  }

  /** Record a style as the last-used for this kind */
  setStyle(kind: string, style: StyleRef): void {
    this.lastStyle.set(kind, { ...style })
  }

  reset(kind: string): void {
    this.lastStyle.delete(kind)
  }

  resetAll(): void {
    this.lastStyle.clear()
  }
}

export const stickyStyleContext = new StickyStyleContext()
```

### `src/ui/inspector/StyleSection.tsx`

```tsx
import { useState } from 'react'
import { StylePresets } from './StylePresets'
import type { StyleRef } from '../../types/diagram'
import './StyleSection.css'

const THEME_SWATCHES = [
  '#ffffff', '#f1f5f9', '#dde6ff', '#a5b4fc', '#5b8cff',
  '#818cf8', '#6366f1', '#fef9c3', '#fde68a', '#86efac',
  '#34d399', '#f87171',
]

interface StyleSectionProps {
  style: StyleRef
  kind: string
  onChange: (patch: Partial<StyleRef>) => void
}

export function StyleSection({ style, kind, onChange }: StyleSectionProps) {
  const [showCustom, setShowCustom] = useState(false)
  void showCustom

  return (
    <section className="style-section" aria-label="Style">
      <h3 className="style-section__heading">Style</h3>

      <StylePresets kind={kind} onApply={onChange} />

      <div className="style-section__group">
        <label className="style-section__label">Fill</label>
        <div className="swatch-row">
          {THEME_SWATCHES.map(color => (
            <button
              key={color}
              type="button"
              className={`swatch ${style.fill === color ? 'swatch--active' : ''}`}
              style={{ background: color }}
              onClick={() => onChange({ fill: color })}
              aria-label={color}
              title={color}
            />
          ))}
          <button
            type="button"
            className="swatch swatch--custom"
            onClick={() => setShowCustom(v => !v)}
            title="Custom color"
          >
            ✦
          </button>
        </div>
      </div>

      <div className="style-section__group">
        <label className="style-section__label">Stroke</label>
        <div className="style-section__row">
          <div className="swatch-row swatch-row--small">
            {['#1a2444', '#5166ad', '#5b8cff', '#ef4444', '#22c55e', 'transparent'].map(color => (
              <button
                key={color}
                type="button"
                className={`swatch ${style.stroke === color ? 'swatch--active' : ''}`}
                style={{ background: color === 'transparent' ? 'linear-gradient(135deg, #fff 45%, #ef4444 55%)' : color }}
                onClick={() => onChange({ stroke: color })}
                aria-label={color}
              />
            ))}
          </div>
          <select
            className="style-section__select"
            value={style.strokeWidth ?? 2}
            onChange={e => onChange({ strokeWidth: Number(e.target.value) })}
            aria-label="Stroke width"
          >
            <option value={1}>Thin</option>
            <option value={2}>Medium</option>
            <option value={4}>Thick</option>
          </select>
        </div>
      </div>

      <div className="style-section__group">
        <label className="style-section__label" htmlFor="opacity-slider">Opacity</label>
        <input
          id="opacity-slider"
          type="range" min={0.1} max={1} step={0.05}
          value={style.opacity ?? 1}
          onChange={e => onChange({ opacity: Number(e.target.value) })}
          className="style-section__slider"
        />
        <span className="style-section__value">{Math.round((style.opacity ?? 1) * 100)}%</span>
      </div>
    </section>
  )
}
```

### `src/ui/inspector/StylePresets.tsx`

```tsx
import type { StyleRef } from '../../types/diagram'

export const STYLE_PRESETS: Array<{ id: string; label: string; preview: StyleRef }> = [
  { id: 'minimal',  label: 'Minimal',  preview: { fill: '#ffffff', stroke: '#8899cc', strokeWidth: 1.5, opacity: 1 } },
  { id: 'filled',   label: 'Filled',   preview: { fill: '#5b8cff', stroke: 'transparent', strokeWidth: 0, opacity: 1 } },
  { id: 'outline',  label: 'Outline',  preview: { fill: 'transparent', stroke: '#5b8cff', strokeWidth: 2, opacity: 1 } },
  { id: 'shadow',   label: 'Shadow',   preview: { fill: '#ffffff', stroke: '#dde6ff', strokeWidth: 1.5, shadow: true, opacity: 1 } },
  { id: 'dashed',   label: 'Dashed',   preview: { fill: '#ffffff', stroke: '#8899cc', strokeWidth: 1.5, dash: [6, 4], opacity: 1 } },
  { id: 'vibrant',  label: 'Vibrant',  preview: { fill: '#6366f1', stroke: 'transparent', strokeWidth: 0, opacity: 0.9 } },
]

interface StylePresetsProps {
  kind: string
  onApply: (style: StyleRef) => void
}

export function StylePresets({ kind, onApply }: StylePresetsProps) {
  void kind
  return (
    <div className="style-presets" aria-label="Style presets">
      {STYLE_PRESETS.map(preset => (
        <button
          key={preset.id}
          type="button"
          className="preset-btn"
          onClick={() => onApply(preset.preview)}
          title={preset.label}
          aria-label={preset.label}
        >
          {/* Mini shape preview */}
          <svg width="32" height="24" viewBox="0 0 32 24">
            <rect
              x="4" y="4" width="24" height="16"
              fill={preset.preview.fill}
              stroke={preset.preview.stroke === 'transparent' ? 'none' : preset.preview.stroke}
              strokeWidth={preset.preview.strokeWidth}
              strokeDasharray={preset.preview.dash?.join(' ')}
              rx="3"
            />
          </svg>
          <span>{preset.label}</span>
        </button>
      ))}
    </div>
  )
}
```

## Acceptance Criteria

**SC-1: Fill color changes immediately**
- Given a shape is selected and the inspector shows its style
- When the user clicks a swatch in the Fill row
- Then the shape's fill color updates on canvas within one frame and the YAML model reflects the change

**SC-2: Style presets apply in one click**
- Given a shape is selected
- When the user clicks the "Filled" preset
- Then the shape's fill becomes the accent color, stroke is removed, and the inspector reflects the new values

**SC-3: Sticky style carries forward to new shapes**
- Given the user applied a blue-filled style to a `basic/rect`
- When the user draws a new rectangle on canvas
- Then the new rectangle starts with the same blue-filled style without any extra action

**SC-4: Sticky style toggle is visible and working**
- Given the inspector is showing a shape's style
- When the user clicks "Inherited · Reset"
- Then sticky style for that shape kind is cleared and new shapes of that kind revert to the shape's defaultStyle

**SC-5: Style changes are undoable**
- Given the user changed a shape's fill color
- When Ctrl+Z is pressed
- Then the shape reverts to its previous fill color

**SC-6: Named token references persist in YAML**
- Given the user applies the "Accent fill" style (which uses `fill: "@accent-500"`)
- When the YAML document is inspected
- Then the fill value is `"@accent-500"`, not a resolved hex color

## Mandatory Rules (Inline)

1. All style changes are applied via the operations model (`Op` from `src/types/diagram.ts`) — no direct mutation of React state.
2. `StickyStyleContext` is a module-level singleton — no React context, no prop-drilling.
3. The `setStyle(kind, style)` call happens **after** the op is applied — not before.
4. `StyleSection` is stateless (all values come from props) — it fires `onChange` callbacks only.
5. The 12 theme swatches in the fill row are the same colors as defined in `tokens.css` — no independent color lists.
6. Stroke width presets use labeled options (Thin/Medium/Thick) with numeric values 1/2/4.
7. The opacity slider step is 0.05 and the display is in percentage (0–100%), not 0–1.
8. `dash` in `StyleRef` is a `number[]` — the CSS `stroke-dasharray` values.
9. Style preset SVG previews use a plain `<rect>` and are 32×24px — no custom `ShapeDefinition.renderPath` calls needed.
10. Sticky style is opt-out (default on) with a persistent toggle stored in `localStorage` under `gesture-diagram-sticky-style`.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW07
git add .
git commit -m "feat(STORY-NEW07): style section, 6 presets, sticky-style inheritance per shape kind"
git push origin feature/STORY-NEW07-style-system
gh pr create \
  --base develop \
  --head feature/STORY-NEW07-style-system \
  --title "feat(STORY-NEW07): style section, 6 presets, sticky-style inheritance per shape kind" \
  --body "Implements STORY-NEW07. Adds StyleSection (fill swatches, stroke, opacity), 6 curated style presets, StickyStyleContext singleton. All changes via Op model. Depends on STORY-NEW05 design tokens." \
  --repo engilyin/gesture-diagram
```


## Definition of Done

- [ ] `StyleSection` renders in `RightInspector` when a node is selected
- [ ] 12 fill swatches + 6 stroke swatches + stroke-width select
- [ ] 6 style presets with mini SVG previews
- [ ] `StickyStyleContext` stores and applies last-used style per shape kind
- [ ] New shapes created with sticky-style applied
- [ ] Sticky-style toggle clears the stored style for a kind
- [ ] Style changes go through `Op` model and are undoable
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
