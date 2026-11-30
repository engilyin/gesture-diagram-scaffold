---
id: STORY-05
title: "Show a ranked contextual palette for the current selection"
iteration: 2
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 3
dependencies: [STORY-03]
status: done
---

## Story

**As a** diagram author,
**I want** likely next actions to appear near the item I selected,
**So that** I can refine or convert diagrams without hunting through menus.

## Context

Once a diagram object is inserted, the next interaction is usually to refine it or choose a related action. A contextual palette helps the user act quickly on the selected shape, connector, or pointer state without forcing a separate tool panel. This is a lightweight next-step experience that supports the editor’s gesture-first workflow.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| UI | `src/components/ContextPalette.tsx` | Floating action palette for the selection |
| Test | `src/components/__tests__/ContextPalette.test.tsx` | Verify palette rendering and ranking |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/components/EditorSurface.tsx` | Attach palette to selected elements |
| `src/editor/selection.ts` | Surface selection metadata needed by the palette |

## Code Skeleton

### `src/components/ContextPalette.tsx`

```tsx
export type PaletteAction = {
  id: string;
  label: string;
  kind: 'convert' | 'style' | 'duplicate' | 'delete';
  rank: number;
};

export function ContextPalette({ actions }: { actions: PaletteAction[] }) {
  return (
    <div aria-label="Context actions" role="toolbar">
      {actions
        .slice()
        .sort((a, b) => a.rank - b.rank)
        .map((action) => (
          <button key={action.id} type="button" aria-label={action.label}>
            {action.label}
          </button>
        ))}
    </div>
  );
}
```

### `src/components/EditorSurface.tsx` (selection integration)

```tsx
const [selectedActions, setSelectedActions] = useState<PaletteAction[]>([]);

useEffect(() => {
  if (selection.ids.length === 0) {
    setSelectedActions([]);
    return;
  }

  const nextActions: PaletteAction[] = [
    { id: 'convert', label: 'Convert', kind: 'convert', rank: 1 },
    { id: 'duplicate', label: 'Duplicate', kind: 'duplicate', rank: 2 },
    { id: 'delete', label: 'Delete', kind: 'delete', rank: 3 },
  ];

  setSelectedActions(nextActions);
}, [selection.ids]);
```

### `src/components/__tests__/ContextPalette.test.tsx`

```tsx
import { render, screen } from '@testing-library/react';
import { ContextPalette } from '../ContextPalette';

describe('ContextPalette', () => {
  it('renders ranked actions in order', () => {
    render(
      <ContextPalette
        actions={[
          { id: 'delete', label: 'Delete', kind: 'delete', rank: 3 },
          { id: 'convert', label: 'Convert', kind: 'convert', rank: 1 },
        ]}
      />,
    );

    // TODO: assert action order and keyboard accessibility
  });
});
```

## Acceptance Criteria

**SC-1: Palette opens on selection**
- Given a recognized diagram object is selected
- When the selection state updates
- Then a contextual palette appears with ranked actions relevant to that object

**SC-2: Ranked actions are stable**
- Given multiple actions are available for the current selection
- When the palette renders
- Then the actions are sorted by relevance and remain keyboard navigable

**SC-3: No palette for empty selection**
- Given no object is selected
- When the editor updates state
- Then no contextual actions are displayed

## Mandatory Rules (Inline)

1. Palette actions are derived from selection state, not from global app state.
2. The palette must never block the canvas selection interaction.
3. Keep action ranking deterministic and explainable.
4. Use only a small, clearly defined action set in the first iteration.
5. Keyboard navigation must work without a mouse.
6. No `any` types in palette props or action definitions.
7. Render the palette adjacent to the selected element, not as a global modal.
8. If no item is selected, the palette must hide.
9. Keep the contextual action model extensible for later profiles and smart suggestions.
10. Use the current selection metadata as the single source of truth.

## Validation Commands

```bash
npx prettier --write src/
npx eslint src/
npx tsc --noEmit
npm run build
npx vitest run
```

## Commit Command

```bash
git add . && git commit -m "feat(STORY-05): add contextual selection palette"
```

## Definition of Done

- [ ] Context palette appears when an element is selected
- [ ] Ranked actions are visible and keyboard accessible
- [ ] Palette hides when selection is empty
- [ ] Tests cover rendering and action ordering
- [ ] Build/lint checks pass
