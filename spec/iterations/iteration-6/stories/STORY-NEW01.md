---
id: STORY-NEW01
title: "Implement radial (pie) context menu for shape quick actions"
iteration: 6
phase: 3
type: ux
agent: react-frontend-developer
project: gesture-diagram
points: 8
priority: must-have
dependencies: [STORY-NEW05]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW01
branch: feature/STORY-NEW01-radial-pie-menu
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 3 — Wait for STORY-NEW05 to merge to `develop` before starting implementation.**
> After NEW05 merges, rebase: `git -C solutions/worktrees/gesture-diagram/STORY-NEW01 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW01`
> **Branch:** `feature/STORY-NEW01-radial-pie-menu`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author,
**I want** a radial/pie menu to appear near my cursor when I place or select a shape,
**So that** I can access the most relevant actions instantly in a natural, gesture-compatible interface.

## Context

The existing editor uses a flat-button toolbar palette — a row of generic buttons appended to shapes. This is both hard to use quickly and visually poor. Pie menus are established HCI patterns for this interaction: segments radiate from the action point, so the user moves the cursor in the direction of the desired action — minimal motor distance, maximum speed. This story replaces the old flat toolbar palette entirely with a `RadialMenu` component driven by a segment configuration object (so profiles can supply their own segments). It must work for both mouse (hover to highlight) and touch (long-press opens menu at touch point).

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Component | `src/ui/palette/RadialMenu.tsx` | Radial pie menu: segment list, open/close animation, mouse and touch support |
| Component | `src/ui/palette/RadialMenu.css` | Pie menu CSS: radial layout, segment highlight, expand animation |
| Component | `src/ui/palette/PieSegment.tsx` | Individual segment: icon, label, hover state |
| Types | `src/ui/palette/types.ts` | `RadialMenuConfig`, `PieSegmentDef` interfaces |
| Hook | `src/ui/palette/useRadialMenu.ts` | Hook: manages open/close state, position, keyboard dismiss |
| Test | `src/ui/palette/__tests__/RadialMenu.test.tsx` | Render tests: segments visible, keyboard dismiss, touch open |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/App.tsx` | Replace old flat-button palette with `<RadialMenu>` triggered on selection |
| `src/ui/sidebar/LeftSidebar.css` | Remove any old palette-related styles |

## Code Skeleton

### `src/ui/palette/types.ts`

```ts
export interface PieSegmentDef {
  id: string
  /** Icon: SVG string or emoji character */
  icon: string
  label: string
  description: string
  /** Keyboard shortcut hint shown in tooltip */
  shortcut?: string
  /** If true, renders as a "secondary" (smaller) segment */
  secondary?: boolean
  /** If set, clicking opens a submenu with this list of segments */
  submenu?: PieSegmentDef[]
  disabled?: boolean
}

export interface RadialMenuConfig {
  /** Segments arranged clockwise from the top (12 o'clock) */
  segments: PieSegmentDef[]
  /** Radius from center to segment center, in px */
  radius?: number
  /** Segment arc angle in degrees; default = 360 / segments.length */
  segmentAngle?: number
}
```

### `src/ui/palette/RadialMenu.tsx`

```tsx
import { useEffect, useRef } from 'react'
import { PieSegment } from './PieSegment'
import type { RadialMenuConfig, PieSegmentDef } from './types'
import './RadialMenu.css'

interface RadialMenuProps {
  config: RadialMenuConfig
  /** Position in viewport coordinates where the menu should open */
  position: { x: number; y: number }
  isOpen: boolean
  onAction: (segmentId: string) => void
  onClose: () => void
}

export function RadialMenu({ config, position, isOpen, onAction, onClose }: RadialMenuProps) {
  const menuRef = useRef<HTMLDivElement>(null)
  const radius = config.radius ?? 72
  const count = config.segments.length
  const segmentAngle = config.segmentAngle ?? (360 / count)

  // Close on click-outside or Escape
  useEffect(() => {
    if (!isOpen) return
    const onKey = (e: KeyboardEvent) => { if (e.key === 'Escape') onClose() }
    const onOutside = (e: MouseEvent) => {
      if (menuRef.current && !menuRef.current.contains(e.target as Node)) onClose()
    }
    document.addEventListener('keydown', onKey)
    document.addEventListener('mousedown', onOutside)
    return () => {
      document.removeEventListener('keydown', onKey)
      document.removeEventListener('mousedown', onOutside)
    }
  }, [isOpen, onClose])

  if (!isOpen) return null

  const handleAction = (seg: PieSegmentDef) => {
    if (seg.disabled) return
    onAction(seg.id)
    if (!seg.submenu) onClose()
  }

  return (
    <div
      ref={menuRef}
      className={`radial-menu ${isOpen ? 'radial-menu--open' : ''}`}
      style={{ left: position.x, top: position.y }}
      role="menu"
      aria-label="Shape quick actions"
    >
      {/* Center dot */}
      <div className="radial-menu__center" />

      {config.segments.map((seg, i) => {
        const angle = (segmentAngle * i - 90) * (Math.PI / 180) // start at 12 o'clock
        const x = Math.cos(angle) * radius
        const y = Math.sin(angle) * radius

        return (
          <PieSegment
            key={seg.id}
            def={seg}
            style={{
              transform: `translate(${x}px, ${y}px)`,
              animationDelay: `${i * 18}ms`,
            }}
            onClick={() => handleAction(seg)}
          />
        )
      })}
    </div>
  )
}
```

### `src/ui/palette/RadialMenu.css`

```css
.radial-menu {
  position: fixed;
  transform: translate(-50%, -50%);
  z-index: var(--z-palette);
  pointer-events: auto;
}

.radial-menu__center {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  width: 10px; height: 10px;
  border-radius: 50%;
  background: var(--color-accent);
  opacity: 0.6;
}

/* Each segment starts at center and animates outward */
.pie-segment {
  position: absolute;
  top: 50%; left: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  margin-left: -28px;
  margin-top: -28px;
  width: 56px;
  height: 56px;
  border-radius: var(--radius-md);
  background: var(--color-surface-raised);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-md);
  cursor: pointer;
  transition: background 0.15s, transform 0.15s, box-shadow 0.15s;
  justify-content: center;
  user-select: none;
  animation: segment-enter 160ms ease-out both;
}

.pie-segment:hover,
.pie-segment:focus-visible {
  background: var(--color-accent-bg);
  border-color: var(--color-accent);
  transform: v-bind(transform) scale(1.12);
  box-shadow: var(--shadow-lg);
  outline: none;
}

.pie-segment__icon {
  font-size: 20px;
  line-height: 1;
}

.pie-segment__label {
  font-size: var(--font-size-xs);
  font-weight: 600;
  color: var(--color-text-secondary);
  text-align: center;
  white-space: nowrap;
}

.pie-segment--secondary {
  width: 44px;
  height: 44px;
  margin-left: -22px;
  margin-top: -22px;
  opacity: 0.75;
}

@keyframes segment-enter {
  from { opacity: 0; transform: v-bind(transform) scale(0.4); }
  to   { opacity: 1; transform: v-bind(transform) scale(1); }
}

/* Note: v-bind(transform) is a placeholder — set transform via inline style in React */
```

### `src/ui/palette/PieSegment.tsx`

```tsx
import type { PieSegmentDef } from './types'

interface PieSegmentProps {
  def: PieSegmentDef
  style: React.CSSProperties
  onClick: () => void
}

export function PieSegment({ def, style, onClick }: PieSegmentProps) {
  return (
    <button
      type="button"
      role="menuitem"
      className={`pie-segment ${def.secondary ? 'pie-segment--secondary' : ''} ${def.disabled ? 'pie-segment--disabled' : ''}`}
      style={style}
      onClick={onClick}
      disabled={def.disabled}
      title={`${def.label}${def.shortcut ? ` (${def.shortcut})` : ''}`}
      aria-label={def.description}
    >
      <span className="pie-segment__icon" aria-hidden="true">{def.icon}</span>
      <span className="pie-segment__label">{def.label}</span>
    </button>
  )
}
```

### `src/ui/palette/useRadialMenu.ts`

```ts
import { useState, useCallback } from 'react'

interface RadialMenuState {
  isOpen: boolean
  position: { x: number; y: number }
}

export function useRadialMenu() {
  const [state, setState] = useState<RadialMenuState>({ isOpen: false, position: { x: 0, y: 0 } })

  const open = useCallback((x: number, y: number) => {
    setState({ isOpen: true, position: { x, y } })
  }, [])

  const close = useCallback(() => {
    setState(s => ({ ...s, isOpen: false }))
  }, [])

  return { isOpen: state.isOpen, position: state.position, open, close }
}
```

### Default segment config (in `App.tsx` or a constants file)

```ts
import type { RadialMenuConfig } from './ui/palette/types'

export const DEFAULT_SHAPE_MENU: RadialMenuConfig = {
  radius: 76,
  segments: [
    { id: 'convert',   icon: '⬡', label: 'Convert',   description: 'Change the shape type' },
    { id: 'connect',   icon: '→', label: 'Connect',   description: 'Draw a connector from this shape' },
    { id: 'style',     icon: '🎨', label: 'Style',    description: 'Change fill color and stroke' },
    { id: 'duplicate', icon: '⧉',  label: 'Duplicate', description: 'Duplicate this shape' },
    { id: 'text',      icon: 'T',  label: 'Label',     description: 'Edit shape text' },
    { id: 'delete',    icon: '✕',  label: 'Delete',    description: 'Delete this shape', secondary: true },
    { id: 'more',      icon: '…',  label: 'More',      description: 'More actions', secondary: true,
      submenu: [
        { id: 'lock',     icon: '🔒', label: 'Lock',   description: 'Lock this shape' },
        { id: 'layer',    icon: '⊕',  label: 'Layer',  description: 'Move to another layer' },
        { id: 'link',     icon: '🔗', label: 'Link',   description: 'Add a hyperlink' },
      ],
    },
  ],
}
```

## Acceptance Criteria

**SC-1: Pie menu opens adjacent to the shape with a radial-expand animation**
- Given a shape is placed or selected on the canvas
- When the selection occurs
- Then a pie menu opens near the shape's bounding box with a smooth radial-expand animation (≤180ms) — not in a sidebar

**SC-2: Segments are arranged in a circle and are large enough to click**
- Given the pie menu is open with 7 segments
- When reviewed
- Then all segments are radially arranged at equal angular spacing, each at least 44×44px

**SC-3: Hover highlights the segment**
- Given the pie menu is open
- When the user hovers over a segment
- Then it scales up slightly and shows an accent-colored background and tooltip description

**SC-4: Escape closes the menu without action**
- Given the pie menu is open
- When Escape is pressed or the user clicks outside
- Then the menu closes and no action is performed

**SC-5: Touch support — menu opens at touch point**
- Given the user long-presses a shape on a touch screen
- When the long-press triggers (after 400ms)
- Then the pie menu opens centered at the touch point with touch-sized (≥44px) segments

**SC-6: Segment config is a data object, not hardcoded JSX**
- Given a diagram profile supplies a custom `RadialMenuConfig`
- When that config is passed to `<RadialMenu config={...}>`
- Then the menu renders with the custom segments without any code change

**SC-7: Old flat-button palette is gone**
- Given the editor is open
- When reviewed in the DOM
- Then no `.action-button`, `.action-list`, or old flat-palette elements exist anywhere

## Mandatory Rules (Inline)

1. The `RadialMenu` component has **zero knowledge of the diagram model** — it receives a config object and an `onAction(id)` callback. The model mutation happens in the caller.
2. Segments animate with `animation-delay` staggered by 18ms per segment (creates a "fan open" effect).
3. The menu position uses `position: fixed` and `transform: translate(-50%, -50%)` so it always opens centered at the given viewport coordinates.
4. The long-press delay for touch is 400ms, implemented via `setTimeout` cleared on `touchend` or `touchmove`.
5. The `PieSegment` component renders a `<button type="button" role="menuitem">` — not a `<div>`.
6. The `secondary: true` flag reduces segment size to 44×44px and 75% opacity — for less-common actions.
7. Submenu segments open as a secondary ring at a smaller radius — they do not replace the primary ring.
8. All animation timings use `animation-delay` and CSS `@keyframes` — no `setTimeout`-based position changes.
9. The menu must dismiss when any segment action is taken (unless it opens a submenu).
10. `RadialMenuConfig` is the only way segments are defined — no inline JSX shape fallback.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW01
git add .
git commit -m "feat(STORY-NEW01): radial pie context menu with animation, touch support, and segment config"
git push origin feature/STORY-NEW01-radial-pie-menu
gh pr create \
  --base develop \
  --head feature/STORY-NEW01-radial-pie-menu \
  --title "feat(STORY-NEW01): radial pie context menu with animation, touch support, and segment config" \
  --body "Implements STORY-NEW01. Replaces flat-button toolbar palette with a RadialMenu component (pie segments, radial-expand animation, touch long-press). Segment list is config-driven. Depends on STORY-NEW05 design tokens." \
  --repo engilyin/gesture-diagram
```


## Definition of Done

- [ ] `RadialMenu` component renders segments in a circle at correct radius and angles
- [ ] Open/close animation runs in ≤180ms using CSS keyframes
- [ ] Escape and click-outside close the menu
- [ ] Touch long-press (400ms) opens the menu at touch coordinates
- [ ] Segment config object drives rendering — not hardcoded JSX
- [ ] Submenu ring works for the "More…" segment
- [ ] Old flat-button palette completely removed from DOM
- [ ] All segments are `<button role="menuitem">` elements
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
