---
id: STORY-06
title: "Support direct manipulation for move, resize, and style updates"
iteration: 2
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-01, STORY-03]
status: done
---

## Story

**As a** diagram author,
**I want** to move, resize, and restyle objects directly on the canvas,
**So that** I can refine the diagram without using a separate property panel.

## Context

After a gesture produces a rectangle or line, the next natural step is direct editing. Users should be able to move elements around the canvas and resize them through handles or drag gestures. This story creates the core editing loop for object manipulation and establishes the foundation for more advanced connector logic later in the project.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Editor | `src/editor/transform.ts` | Shared geometry helpers for move and resize |
| UI | `src/components/SelectionHandles.tsx` | Resize handles for active element |
| Test | `src/editor/__tests__/transform.test.ts` | Unit tests for move/resize geometry |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/components/EditorSurface.tsx` | Add drag movement and resize behavior |
| `src/editor/types.ts` | Extend element shape metadata for style and transform state |
| `src/editor/selection.ts` | Support active selection and update handlers |

## Code Skeleton

### `src/editor/transform.ts`

```ts
export type TransformableElement = {
  x: number;
  y: number;
  width: number;
  height: number;
};

export function moveElement(element: TransformableElement, dx: number, dy: number): TransformableElement {
  return {
    ...element,
    x: element.x + dx,
    y: element.y + dy,
  };
}

export function resizeElement(
  element: TransformableElement,
  dx: number,
  dy: number,
): TransformableElement {
  return {
    ...element,
    width: Math.max(20, element.width + dx),
    height: Math.max(20, element.height + dy),
  };
}
```

### `src/components/SelectionHandles.tsx`

```tsx
interface SelectionHandlesProps {
  onResizeStart: (handle: 'nw' | 'ne' | 'se' | 'sw') => void;
}

export function SelectionHandles({ onResizeStart }: SelectionHandlesProps) {
  return (
    <div aria-label="Selection handles">
      <button type="button" aria-label="Resize north-west" onClick={() => onResizeStart('nw')} />
      <button type="button" aria-label="Resize north-east" onClick={() => onResizeStart('ne')} />
      <button type="button" aria-label="Resize south-east" onClick={() => onResizeStart('se')} />
      <button type="button" aria-label="Resize south-west" onClick={() => onResizeStart('sw')} />
    </div>
  );
}
```

### `src/components/EditorSurface.tsx` (interaction flow)

```tsx
const [dragMode, setDragMode] = useState<'move' | 'resize' | null>(null);
const [resizeHandle, setResizeHandle] = useState<'nw' | 'ne' | 'se' | 'sw' | null>(null);

const handlePointerMove = (event: ReactPointerEvent<HTMLDivElement>) => {
  if (!dragMode || !selection.ids.length) {
    return;
  }

  // TODO: convert pointer delta to world-space delta and apply move/resize logic.
};

const handlePointerUp = () => {
  setDragMode(null);
  setResizeHandle(null);
};
```

## Acceptance Criteria

**SC-1: Move selected object**
- Given a diagram object is selected
- When the user drags it on the canvas
- Then the object updates position immediately and remains selectable

**SC-2: Resize selected object**
- Given a selected object displays resize handles
- When the user drags a resize handle
- Then the geometry updates without corrupting other properties

**SC-3: Style updates remain visual and deterministic**
- Given a selected object has a set of display options
- When the user modifies the style or color state
- Then the object remains valid and the canvas reflects the update immediately

## Mandatory Rules (Inline)

1. Selection state is the source of truth for current editing operations.
2. Direct manipulation must update the model immediately but remain undoable.
3. Resize operations must preserve the element’s origin semantics.
4. No mutation of the source element object during interaction.
5. Keep geometry updates in a shared transform layer rather than inline in the component.
6. Disallow invalid or negative sizes during resize.
7. Selected object behavior must remain deterministic when dragging across the canvas.
8. The editing model must remain independent from the visual DOM.
9. Do not broaden the scope to connector anchoring in this story; this is direct manipulation only.
10. Constrained drag behavior must be consistent across pointer events and touch input.
11. All interaction state must be reset when the pointer ends.
12. Tests must cover at least one move and one resize scenario.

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
git add . && git commit -m "feat(STORY-06): add direct object manipulation"
```

## Definition of Done

- [ ] Selected objects can be dragged across the canvas
- [ ] Resize handles produce valid geometry on drag
- [ ] Style updates are reflected immediately in the editor
- [ ] Direct-manipulation logic is covered by unit tests
- [ ] Lint/build/test checks pass
