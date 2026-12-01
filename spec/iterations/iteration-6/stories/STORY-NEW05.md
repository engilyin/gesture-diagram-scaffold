---
id: STORY-NEW05
title: "Establish professional design system and overhaul editor chrome"
iteration: 6
phase: 2
type: ux
agent: react-frontend-developer
project: gesture-diagram
points: 13
priority: must-have
dependencies: [STORY-NEW02]
status: preprocessed
worktree: solutions/worktrees/gesture-diagram/STORY-NEW05
branch: feature/STORY-NEW05-design-system
base_branch: develop
author: "Alex I <engilyin@gmail.com>"
---

> **⚠ PHASE 2 — Wait for ALL Phase 1 PRs (NEW02, NEW04, NEW06) to merge to `develop` before starting.**
> After Phase 1 merges, rebase: `git -C solutions/worktrees/gesture-diagram/STORY-NEW05 rebase origin/develop`
>
> **Working directory:** `solutions/worktrees/gesture-diagram/STORY-NEW05`
> **Branch:** `feature/STORY-NEW05-design-system`
> **Git author configured:** Alex I &lt;engilyin@gmail.com&gt;


## Story

**As a** diagram author,
**I want** the editor to look and behave like a professional diagramming tool — not a demo page,
**So that** I trust it with real work and can show it to colleagues without embarrassment.

## Context

The current editor is a proof-of-concept with an ad-hoc layout, mixed inline styles, and no visual consistency. This story establishes a full design token system (CSS custom properties), a 3-panel editor layout (left sidebar / center canvas / right inspector), a minimal top toolbar, polished gizmo design, a dot-grid canvas background, and dark mode. It does not implement the content inside the panels (pie menu is STORY-NEW01, shapes tab is STORY-NEW08, style section is STORY-NEW07) — it establishes the shell and token system those stories depend on.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Tokens | `src/tokens/tokens.css` | All CSS custom properties: colors, spacing, radii, shadows, z-index, typography |
| Tokens | `src/tokens/tokens.ts` | TypeScript token constants for use in Canvas 2D rendering (non-CSS contexts) |
| Layout | `src/ui/layout/EditorShell.tsx` | 3-panel layout component with resizable sidebar widths |
| Layout | `src/ui/layout/EditorShell.css` | Panel layout, resize handles, responsive breakpoints |
| Toolbar | `src/ui/toolbar/TopToolbar.tsx` | Logo, undo/redo, zoom controls, fit-to-content, export, theme toggle |
| Toolbar | `src/ui/toolbar/TopToolbar.css` | Toolbar styling |
| Sidebar | `src/ui/sidebar/LeftSidebar.tsx` | Tab host: Layers tab + Shapes tab (tab content provided by later stories) |
| Sidebar | `src/ui/sidebar/LeftSidebar.css` | Sidebar styling |
| Inspector | `src/ui/inspector/RightInspector.tsx` | Property panel host: empty state + selection info slot |
| Inspector | `src/ui/inspector/RightInspector.css` | Inspector styling |
| Gizmos | `src/ui/gizmos/GizmoLayer.tsx` | SVG layer for resize handles, rotate handle, port handles |
| Gizmos | `src/ui/gizmos/GizmoLayer.css` | Gizmo handle CSS: 10px circles, 2px white outline, hover fill |
| Demo | `src/demo/DemoPage.tsx` | Updated demo page using `<EditorShell>` |
| Test | `src/ui/layout/__tests__/EditorShell.test.tsx` | Render test: 3 panels present, dark mode toggle works |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/index.css` | Import `tokens.css`; remove all old ad-hoc variables |
| `src/App.tsx` | Replace inline layout with `<EditorShell>` |
| `src/App.css` | Remove app-shell styles (now in `EditorShell.css`) |

## Code Skeleton

### `src/tokens/tokens.css`

```css
:root {
  /* Neutral palette */
  --neutral-50: #f8faff;
  --neutral-100: #eef3ff;
  --neutral-200: #dde6ff;
  --neutral-300: #b8c8f0;
  --neutral-400: #8899cc;
  --neutral-500: #5166ad;
  --neutral-600: #3a4d8a;
  --neutral-700: #2a3866;
  --neutral-800: #1a2444;
  --neutral-900: #0d1222;

  /* Accent palette */
  --accent-100: #eef2ff;
  --accent-200: #c7d2fe;
  --accent-300: #a5b4fc;
  --accent-400: #818cf8;
  --accent-500: #5b8cff;   /* primary accent */
  --accent-600: #4040e8;
  --accent-700: #3730a3;

  /* Semantic colors (light mode defaults) */
  --color-bg: var(--neutral-50);
  --color-surface: #ffffff;
  --color-surface-raised: #ffffff;
  --color-border: var(--neutral-200);
  --color-text: var(--neutral-800);
  --color-text-secondary: var(--neutral-500);
  --color-accent: var(--accent-500);
  --color-accent-bg: var(--accent-100);
  --color-danger: #ef4444;
  --color-success: #22c55e;

  /* Canvas */
  --canvas-bg: var(--neutral-100);
  --canvas-grid: rgba(99, 115, 165, 0.18);
  --canvas-grid-size: 28px;

  /* Typography */
  --font-sans: Inter, 'Segoe UI', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;
  --font-size-xs: 0.72rem;
  --font-size-sm: 0.85rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.2rem;
  --font-size-xl: 1.5rem;

  /* Spacing (8px grid) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;

  /* Border radius */
  --radius-sm: 6px;
  --radius-md: 12px;
  --radius-lg: 18px;
  --radius-xl: 24px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 2px 6px rgba(26, 36, 81, 0.08);
  --shadow-md: 0 8px 24px rgba(26, 36, 81, 0.12);
  --shadow-lg: 0 16px 48px rgba(26, 36, 81, 0.16);

  /* Z-index register */
  --z-canvas: 1;
  --z-gizmo: 100;
  --z-palette: 200;
  --z-toolbar: 300;
  --z-modal: 400;
  --z-tooltip: 500;

  /* Layout */
  --sidebar-width: 260px;
  --inspector-width: 280px;
  --toolbar-height: 52px;

  /* Gizmos */
  --gizmo-size: 10px;
  --gizmo-color: var(--color-accent);
  --gizmo-outline: 2px solid white;
}

[data-theme="dark"] {
  --color-bg: #0f1117;
  --color-surface: #1a1f2e;
  --color-surface-raised: #252b3b;
  --color-border: #2e3448;
  --color-text: #e2e8f0;
  --color-text-secondary: #94a3b8;
  --canvas-bg: #0f1117;
  --canvas-grid: rgba(148, 163, 184, 0.12);
}
```

### `src/tokens/tokens.ts`

```ts
/** Design token values for Canvas 2D rendering (non-CSS contexts). */
export const tokens = {
  colors: {
    accent: '#5b8cff',
    accentBg: '#eef2ff',
    text: '#1a2444',
    textSecondary: '#5166ad',
    border: '#dde6ff',
    canvasBg: '#eef3ff',
    canvasGrid: 'rgba(99, 115, 165, 0.18)',
    danger: '#ef4444',
    success: '#22c55e',
  },
  dark: {
    accent: '#818cf8',
    accentBg: '#1a1f2e',
    text: '#e2e8f0',
    textSecondary: '#94a3b8',
    border: '#2e3448',
    canvasBg: '#0f1117',
    canvasGrid: 'rgba(148, 163, 184, 0.12)',
  },
  fontSizes: { xs: 11, sm: 13, base: 16, lg: 20, xl: 24 },
  fontFamily: "Inter, 'Segoe UI', system-ui, sans-serif",
  space: { 1: 4, 2: 8, 3: 12, 4: 16, 5: 20, 6: 24, 8: 32 },
  radius: { sm: 6, md: 12, lg: 18, xl: 24 },
  gizmoSize: 10,
} as const
```

### `src/ui/layout/EditorShell.tsx`

```tsx
import { useRef, useState } from 'react'
import { TopToolbar } from '../toolbar/TopToolbar'
import { LeftSidebar } from '../sidebar/LeftSidebar'
import { RightInspector } from '../inspector/RightInspector'
import './EditorShell.css'

interface EditorShellProps {
  /** Center canvas area — provide a <CanvasHost> here */
  canvas: React.ReactNode
  /** Optional node to render in the inspector when something is selected */
  inspectorContent?: React.ReactNode
}

export function EditorShell({ canvas, inspectorContent }: EditorShellProps) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light')
  const [sidebarWidth, setSidebarWidth] = useState(260)
  const [inspectorWidth, setInspectorWidth] = useState(280)

  // TODO: persist sidebarWidth and inspectorWidth in localStorage
  void setSidebarWidth; void setInspectorWidth

  return (
    <div
      className="editor-shell"
      data-theme={theme}
      style={{
        '--sidebar-width': `${sidebarWidth}px`,
        '--inspector-width': `${inspectorWidth}px`,
      } as React.CSSProperties}
    >
      <TopToolbar onThemeToggle={() => setTheme(t => t === 'light' ? 'dark' : 'light')} />

      <div className="editor-workspace">
        <LeftSidebar />

        <main className="editor-canvas-area">
          {canvas}
        </main>

        <RightInspector>
          {inspectorContent}
        </RightInspector>
      </div>
    </div>
  )
}
```

### `src/ui/gizmos/GizmoLayer.tsx`

```tsx
interface GizmoLayerProps {
  /** Selected node bounds in screen coordinates */
  selection: { x: number; y: number; w: number; h: number } | null
  zoom: number
}

/** SVG overlay at z-index --z-gizmo; rendered at Layer 2 inside CanvasHost */
export function GizmoLayer({ selection, zoom }: GizmoLayerProps) {
  if (!selection) return null
  void zoom

  const { x, y, w, h } = selection
  const handles = [
    { cx: x,       cy: y,       cursor: 'nw-resize', role: 'resize-nw' },
    { cx: x + w/2, cy: y,       cursor: 'n-resize',  role: 'resize-n' },
    { cx: x + w,   cy: y,       cursor: 'ne-resize', role: 'resize-ne' },
    { cx: x + w,   cy: y + h/2, cursor: 'e-resize',  role: 'resize-e' },
    { cx: x + w,   cy: y + h,   cursor: 'se-resize', role: 'resize-se' },
    { cx: x + w/2, cy: y + h,   cursor: 's-resize',  role: 'resize-s' },
    { cx: x,       cy: y + h,   cursor: 'sw-resize', role: 'resize-sw' },
    { cx: x,       cy: y + h/2, cursor: 'w-resize',  role: 'resize-w' },
  ]

  return (
    <svg className="gizmo-layer" aria-hidden="true">
      {/* Selection outline */}
      <rect
        x={x} y={y} width={w} height={h}
        fill="none"
        stroke="var(--color-accent)"
        strokeWidth="2"
        strokeDasharray="6 3"
      />
      {/* Resize handles */}
      {handles.map(handle => (
        <circle
          key={handle.role}
          cx={handle.cx} cy={handle.cy} r={5}
          className="gizmo-handle resize-handle"
          data-role={handle.role}
          style={{ cursor: handle.cursor }}
        />
      ))}
      {/* Rotate handle (above top center) */}
      <line x1={x + w/2} y1={y} x2={x + w/2} y2={y - 24} stroke="var(--color-accent)" strokeWidth="1.5" />
      <circle cx={x + w/2} cy={y - 28} r={5} className="gizmo-handle rotate-handle" />
      {/* Connection port handles (edge midpoints) */}
      {[
        { cx: x + w/2, cy: y,       role: 'port-top' },
        { cx: x + w,   cy: y + h/2, role: 'port-right' },
        { cx: x + w/2, cy: y + h,   role: 'port-bottom' },
        { cx: x,       cy: y + h/2, role: 'port-left' },
      ].map(port => (
        <circle
          key={port.role}
          cx={port.cx} cy={port.cy} r={5}
          className="gizmo-handle port-handle"
          data-role={port.role}
        />
      ))}
    </svg>
  )
}
```

## Acceptance Criteria

**SC-1: Design tokens are the single source of truth**
- Given the editor is rendered
- When all CSS files are reviewed
- Then no hardcoded hex colors, pixel values, or font sizes exist outside `tokens.css` and `tokens.ts`

**SC-2: 3-panel layout is correct**
- Given the editor is open
- When reviewed
- Then a left sidebar (260px default), central canvas (fills remaining space), and right inspector (280px default) are present — no content overflows

**SC-3: Dark mode switches all tokens**
- Given the editor is in light mode
- When `data-theme="dark"` is set on the editor root
- Then all panel backgrounds, text colors, and canvas grid colors switch without a reload and no element retains a light-mode color

**SC-4: Gizmo handles are polished**
- Given a shape is selected
- When the gizmo layer renders
- Then 8 resize handles, 1 rotate handle, and 4 port handles are shown — all 10px circles with 2px white outline and accent fill on hover

**SC-5: Canvas background is a dot grid**
- Given the editor is open
- When the grid layer renders
- Then a subtle dot grid is visible at the standard zoom level, using `--canvas-grid` color and scaling with zoom

**SC-6: Top toolbar is minimal**
- Given the editor is open
- When the toolbar is reviewed
- Then it contains only: brand mark, undo, redo, zoom level, fit-to-content, theme toggle — no other controls

## Mandatory Rules (Inline)

1. Every CSS value in component stylesheets references a `var(--token-name)` — no raw hex or pixel values.
2. `tokens.css` is imported in `src/index.css` only — not in individual components.
3. The `EditorShell` component is **layout-only** — zero business logic, zero gesture handling.
4. Panel widths are stored in `localStorage` under `gesture-diagram-sidebar-width` and `gesture-diagram-inspector-width`.
5. Sidebar and inspector panel borders use `var(--color-border)` — not hard-coded colors.
6. The gizmo SVG layer has `pointer-events: none` by default; individual handles set `pointer-events: all`.
7. The `[data-theme="dark"]` override **must redefine every semantic color** listed in `:root` — no semantic token may fall back to the light value in dark mode.
8. Toolbar height is `var(--toolbar-height)` = 52px; workspace area fills `calc(100vh - var(--toolbar-height))`.
9. `EditorShell` accepts `canvas: React.ReactNode` as a slot — it does NOT create the canvas itself.
10. All CSS class names follow BEM-lite: `editor-shell`, `editor-workspace`, `editor-canvas-area`, `gizmo-layer`, `gizmo-handle`.
11. The gizmo layer is an SVG element positioned absolutely inside `CanvasHost` at z-index `var(--z-gizmo)`.

## Validation Commands

```bash
cd solutions/gesture-diagram

npm run lint
npx tsc --noEmit
npm run build
```

## Commit Command

```bash
cd solutions/worktrees/gesture-diagram/STORY-NEW05
git add .
git commit -m "feat(STORY-NEW05): professional design system, 3-panel editor shell, dark mode, gizmo layer"
git push origin feature/STORY-NEW05-design-system
gh pr create \
  --base develop \
  --head feature/STORY-NEW05-design-system \
  --title "feat(STORY-NEW05): professional design system, 3-panel editor shell, dark mode, gizmo layer" \
  --body "Implements STORY-NEW05. Establishes CSS design token system, 3-panel EditorShell layout (sidebar/canvas/inspector), TopToolbar, GizmoLayer SVG, dot-grid canvas background, dark mode via data-theme. Depends on STORY-NEW02." \
  --repo engilyin/gesture-diagram
```

> After this PR merges to `develop`: Phase 3 worktrees (NEW01, NEW07, NEW08) must rebase onto updated `develop` before starting.


## Definition of Done

- [ ] `tokens.css` defines all semantic colors, spacing, radii, shadows, z-index, layout dimensions
- [ ] `tokens.ts` exports canvas-safe token values for Canvas 2D rendering
- [ ] `EditorShell` renders 3-panel layout (sidebar / canvas / inspector)
- [ ] `TopToolbar` with undo/redo/zoom/fit/theme toggle
- [ ] `LeftSidebar` with tab structure (Layers + Shapes tabs empty — filled by other stories)
- [ ] `RightInspector` with empty state and selection info slot
- [ ] `GizmoLayer` SVG with 8 resize + 1 rotate + 4 port handles, polished design
- [ ] Dark mode works via `data-theme="dark"`
- [ ] Canvas dot-grid background uses `--canvas-grid` token
- [ ] No hardcoded colors or pixels anywhere outside `tokens.css`
- [ ] `npm run lint` clean
- [ ] `npx tsc --noEmit` clean
- [ ] `npm run build` succeeds
