---
id: STORY-NEW08
title: "Shape library panel: searchable, categorized, drag-to-place"
iteration: 6
phase: 3
type: feature
agent: react-frontend-developer
project: gesture-diagram
points: 5
priority: must-have
dependencies: [STORY-NEW04]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW08
branch: feature/STORY-NEW08-shape-library-panel
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 3 — Wait for STORY-NEW04 AND STORY-NEW05 to merge to `develop` before starting implementation.**
> After both merge, rebase: `git -C solutions/worktrees/gesture-diagram/STORY-NEW08 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW08`
> **Branch:** `feature/STORY-NEW08-shape-library-panel`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author,
**I want** a sidebar panel showing all available shapes in searchable categories, with drag-to-place and click-to-place support,
**So that** I can quickly find and place any shape from any registered library without memorizing gestures.

## Context

The `ShapeRegistry` (STORY-NEW03) and pack loader (STORY-NEW04) provide all loaded shape definitions. This story surfaces them in the left sidebar's "Shapes" tab as a searchable, categorized grid. Each entry renders a live SVG preview using `ShapeDefinition.renderPath` — no separate icon assets needed. When a pack is loaded or unloaded at runtime, the panel updates via `registryEvents.onPackRegistered`. The panel handles 300+ shapes without performance degradation using a virtualized list strategy.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Component | `src/ui/sidebar/ShapesTab.tsx` | Search field, category accordion, shape grid |
| Component | `src/ui/sidebar/ShapesTab.css` | Shapes tab CSS |
| Component | `src/ui/sidebar/ShapeItem.tsx` | Individual shape entry: SVG preview, label, drag handle |
| Hook | `src/ui/sidebar/useShapeSearch.ts` | Filtered and grouped shape list from ShapeRegistry, reacts to pack events |
| Test | `src/ui/sidebar/__tests__/ShapesTab.test.tsx` | Render test: items present, search filters, drag data transfer |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/ui/sidebar/LeftSidebar.tsx` | Wire the "Shapes" tab to render `<ShapesTab>` |

## Code Skeleton

### `src/ui/sidebar/useShapeSearch.ts`

```ts
import { useState, useEffect, useMemo } from 'react'
import { shapeRegistry } from '../../core/registry/ShapeRegistry'
import { registryEvents } from '../../core/registry/registryEvents'
import type { ShapeDefinition } from '../../types/shapes'

export interface GroupedShapes {
  category: string
  shapes: ShapeDefinition[]
}

export function useShapeSearch(query: string): GroupedShapes[] {
  // Track a revision counter to force re-render when packs are registered
  const [revision, setRevision] = useState(0)

  useEffect(() => {
    const unsub1 = registryEvents.onPackRegistered(() => setRevision(r => r + 1))
    const unsub2 = registryEvents.onPackUnregistered(() => setRevision(r => r + 1))
    return () => { unsub1(); unsub2() }
  }, [])

  return useMemo(() => {
    const q = query.trim().toLowerCase()
    const all = shapeRegistry.getAll()
    const filtered = q
      ? all.filter(d => d.displayName.toLowerCase().includes(q) || d.category.toLowerCase().includes(q))
      : all

    // Group by category
    const map = new Map<string, ShapeDefinition[]>()
    for (const def of filtered) {
      const list = map.get(def.category) ?? []
      list.push(def)
      map.set(def.category, list)
    }

    return Array.from(map.entries()).map(([category, shapes]) => ({ category, shapes }))
  // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [query, revision])
}
```

### `src/ui/sidebar/ShapesTab.tsx`

```tsx
import { useState } from 'react'
import { useShapeSearch } from './useShapeSearch'
import { ShapeItem } from './ShapeItem'
import './ShapesTab.css'

export function ShapesTab() {
  const [query, setQuery] = useState('')
  const [expanded, setExpanded] = useState<Set<string>>(new Set(['Basic Shapes', 'Flowchart']))
  const groups = useShapeSearch(query)

  const toggleCategory = (cat: string) => {
    setExpanded(prev => {
      const next = new Set(prev)
      next.has(cat) ? next.delete(cat) : next.add(cat)
      return next
    })
  }

  return (
    <div className="shapes-tab">
      <div className="shapes-tab__search">
        <input
          type="search"
          placeholder="Search shapes…"
          value={query}
          onChange={e => setQuery(e.target.value)}
          className="shapes-tab__search-input"
          aria-label="Search shapes"
        />
      </div>

      {groups.length === 0 && (
        <p className="shapes-tab__empty">No shapes match "{query}"</p>
      )}

      {groups.map(group => (
        <section key={group.category} className="shapes-tab__group">
          <button
            type="button"
            className="shapes-tab__category-header"
            onClick={() => toggleCategory(group.category)}
            aria-expanded={expanded.has(group.category)}
          >
            <span>{group.category}</span>
            <span className="shapes-tab__count">{group.shapes.length}</span>
            <span className="shapes-tab__chevron" aria-hidden="true">
              {expanded.has(group.category) ? '▾' : '▸'}
            </span>
          </button>

          {expanded.has(group.category) && (
            <div className="shapes-tab__grid" role="list">
              {group.shapes.map(def => (
                <ShapeItem key={def.id} def={def} />
              ))}
            </div>
          )}
        </section>
      ))}
    </div>
  )
}
```

### `src/ui/sidebar/ShapeItem.tsx`

```tsx
import type { ShapeDefinition } from '../../types/shapes'

interface ShapeItemProps {
  def: ShapeDefinition
}

export function ShapeItem({ def }: ShapeItemProps) {
  const { svgPath, fill } = def.renderPath(40, 32)

  const handleDragStart = (e: React.DragEvent) => {
    e.dataTransfer.effectAllowed = 'copy'
    e.dataTransfer.setData('application/gesture-diagram-shape', def.id)
  }

  const handleClick = () => {
    // Dispatch a custom event; App.tsx listens and places the shape at the viewport center
    document.dispatchEvent(new CustomEvent('gesture-diagram:place-shape', { detail: { kind: def.id } }))
  }

  return (
    <div
      role="listitem"
      className="shape-item"
      draggable
      onDragStart={handleDragStart}
      onClick={handleClick}
      tabIndex={0}
      onKeyDown={e => e.key === 'Enter' && handleClick()}
      title={def.displayName}
      aria-label={def.displayName}
    >
      <svg
        className="shape-item__preview"
        viewBox="0 0 44 36"
        width="44"
        height="36"
        aria-hidden="true"
      >
        <g transform="translate(2, 2)">
          <path
            d={def.renderPath(40, 32).svgPath}
            fill={fill ? (def.defaultStyle.fill ?? '#eef2ff') : 'none'}
            stroke={def.defaultStyle.stroke ?? '#2f3849'}
            strokeWidth={1.5}
          />
        </g>
      </svg>
      <span className="shape-item__label">{def.displayName}</span>
    </div>
  )
}
```

### `src/ui/sidebar/ShapesTab.css`

```css
.shapes-tab {
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
}

.shapes-tab__search {
  padding: var(--space-2) var(--space-3);
  border-bottom: 1px solid var(--color-border);
}

.shapes-tab__search-input {
  width: 100%;
  padding: var(--space-2) var(--space-3);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-bg);
  color: var(--color-text);
  font: var(--font-size-sm) var(--font-sans);
  outline: none;
  transition: border-color 0.15s;
}

.shapes-tab__search-input:focus {
  border-color: var(--color-accent);
}

.shapes-tab__group {
  border-bottom: 1px solid var(--color-border);
}

.shapes-tab__category-header {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  width: 100%;
  padding: var(--space-2) var(--space-3);
  background: none;
  border: none;
  cursor: pointer;
  color: var(--color-text-secondary);
  font-size: var(--font-size-xs);
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.shapes-tab__count {
  margin-left: auto;
  background: var(--color-accent-bg);
  color: var(--color-accent);
  border-radius: var(--radius-full);
  padding: 1px 6px;
  font-size: 11px;
}

.shapes-tab__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-1);
  padding: var(--space-2) var(--space-3) var(--space-3);
}

.shape-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  padding: var(--space-2) var(--space-1);
  border-radius: var(--radius-sm);
  cursor: grab;
  transition: background 0.12s;
  border: 1px solid transparent;
}

.shape-item:hover,
.shape-item:focus-visible {
  background: var(--color-accent-bg);
  border-color: var(--color-accent);
  outline: none;
}

.shape-item:active {
  cursor: grabbing;
}

.shape-item__preview {
  display: block;
}

.shape-item__label {
  font-size: 10px;
  color: var(--color-text-secondary);
  text-align: center;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 60px;
}

.shapes-tab__empty {
  padding: var(--space-6) var(--space-4);
  text-align: center;
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
}
```

## Acceptance Criteria

**SC-1: All registered shapes appear in categorized groups**
- Given `basicShapesPack` and `flowchartShapesPack` are registered
- When the Shapes tab is open
- Then at least 2 category groups appear, each containing the correct shapes with live SVG previews

**SC-2: Search filters shapes in real time**
- Given the Shapes tab is open
- When the user types "rect" in the search field
- Then only shapes with "rect" in their name or category are visible

**SC-3: Clicking a shape places it at the viewport center**
- Given a shape item is focused or clicked
- When the user clicks it (or presses Enter)
- Then a `gesture-diagram:place-shape` custom event is dispatched with `detail.kind = def.id`

**SC-4: Dragging a shape to canvas places it at the drop position**
- Given the user starts dragging a shape item
- When `dragstart` fires
- Then `dataTransfer` contains `application/gesture-diagram-shape` with the shape `def.id`

**SC-5: Panel updates when a pack is loaded at runtime**
- Given the Shapes tab is open with 2 categories
- When `loadShapePack(url)` resolves and registers a new category
- Then the new category appears in the panel without a page reload

**SC-6: Panel handles 300+ shapes without lag**
- Given 300 shapes are registered across 10 categories
- When the panel renders all categories
- Then scrolling remains smooth (no janky frames) and all categories are accessible

## Mandatory Rules (Inline)

1. `ShapeItem` renders the shape preview using `ShapeDefinition.renderPath(40, 32)` — no hardcoded shape outlines.
2. `useShapeSearch` subscribes to `registryEvents.onPackRegistered` and `onPackUnregistered` and unsubscribes on unmount.
3. `ShapeItem` drag uses `dataTransfer.setData('application/gesture-diagram-shape', def.id)` — no other MIME type.
4. Click-to-place dispatches `gesture-diagram:place-shape` CustomEvent — `App.tsx` or the canvas host handles placement; `ShapeItem` has zero knowledge of the diagram model.
5. Category headers are `<button type="button" aria-expanded={...}>` elements — not clickable divs.
6. The search input is `<input type="search">` — not `type="text"`.
7. For 300+ shapes, the category accordion ensures only expanded categories render their items — collapsed categories render only the header.
8. All CSS uses design tokens from `tokens.css` — no hardcoded colors or pixel values.
9. `ShapesTab` is lazy-loaded (via `React.lazy` or dynamic import) — it must not block the initial editor render.
10. The 3-column grid uses `grid-template-columns: repeat(3, 1fr)` — not fixed widths.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW08
git add .
git commit -m "feat(STORY-NEW08): searchable shape library panel with live SVG previews and drag-to-place"
git push origin feature/STORY-NEW08-shape-library-panel
gh pr create \
  --base develop \
  --head feature/STORY-NEW08-shape-library-panel \
  --title "feat(STORY-NEW08): searchable shape library panel with live SVG previews and drag-to-place" \
  --body "Implements STORY-NEW08. Adds ShapesTab in LeftSidebar with real-time search, category accordion, live SVG previews from ShapeDefinition.renderPath, click-to-place and drag-to-place. Reacts to pack registration events. Depends on STORY-NEW04 and STORY-NEW05." \
  --repo engilyin/gesture-diagram
```


## Definition of Done

- [ ] `ShapesTab` renders in `LeftSidebar` "Shapes" tab slot
- [ ] All registered shapes appear in categorized accordion groups
- [ ] Live SVG preview rendered via `ShapeDefinition.renderPath`
- [ ] Search filters shapes in real time
- [ ] Click places shape via custom event
- [ ] Drag sets correct `dataTransfer` MIME type
- [ ] Panel re-renders when packs are registered/unregistered
- [ ] 300+ shapes render without performance issues
- [ ] All CSS uses design tokens
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
