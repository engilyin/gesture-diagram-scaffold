---
id: STORY-04
title: "Surfaces ambiguity handling and freehand fallback for gestures"
iteration: 2
phase: 1
agent: tech-lead
project: gesture-diagram
points: 5
dependencies: [STORY-03]
status: done
---

## Story

**As a** diagram author,
**I want** low-confidence or ambiguous gestures to degrade gracefully,
**So that** I can recover from mistakes without losing my work or getting stuck.

## Context

The first gesture recognizer is intentionally conservative, but it still needs a user-safe fallback path. When a stroke is ambiguous or unsupported, the editor should keep the action recoverable instead of forcing a wrong shape or connector object. This story improves confidence handling and makes the gesture system feel robust in real use.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|-------|-----------|-------------|
| Recognition | `src/editor/ambiguity.ts` | Evaluate confidence and generate fallback recommendations |
| UI | `src/components/GestureFallbackPanel.tsx` | Minimal UI for ambiguous-gesture choices |
| Test | `src/editor/__tests__/ambiguity.test.ts` | Unit coverage for fallback decisions |

### Files to Modify

| File Path | What Changes |
|-----------|-------------|
| `src/editor/recognition.ts` | Add ambiguity and fallback state handling |
| `src/components/EditorSurface.tsx` | Surface recovery actions after uncertain recognition |

## Code Skeleton

### `src/editor/ambiguity.ts`

```ts
export type GestureCandidate = 'rect' | 'line' | 'ink';

export type AmbiguityDecision = {
  kind: GestureCandidate;
  confidence: number;
  alternatives: Array<{ kind: GestureCandidate; confidence: number }>;
};

export function evaluateAmbiguity(points: Array<{ x: number; y: number }>): AmbiguityDecision {
  // TODO: compute bounding box, path length, endpoint closure, and compare against thresholds.
  // Keep the decision deterministic for any given point sequence.
  const confidence = 0.34;

  return {
    kind: 'ink',
    confidence,
    alternatives: [
      { kind: 'line', confidence: 0.33 },
      { kind: 'rect', confidence: 0.29 },
    ],
  };
}
```

### `src/components/GestureFallbackPanel.tsx`

```tsx
interface GestureFallbackPanelProps {
  onKeepInk: () => void;
  onRetryRecognition: () => void;
  message?: string;
}

export function GestureFallbackPanel({
  onKeepInk,
  onRetryRecognition,
  message = 'This stroke is ambiguous. Keep it as ink or retry recognition.',
}: GestureFallbackPanelProps) {
  return (
    <div role="dialog" aria-label="Gesture fallback options">
      <p>{message}</p>
      <button type="button" onClick={onKeepInk}>Keep as Ink</button>
      <button type="button" onClick={onRetryRecognition}>Try Again</button>
    </div>
  );
}
```

### `src/components/EditorSurface.tsx` (relevant patch section)

```tsx
const [pendingDecision, setPendingDecision] = useState<AmbiguityDecision | null>(null);

const handlePointerUp = () => {
  if (stroke.length === 0) {
    return;
  }

  const normalized = normalizeStroke(stroke);
  const decision = evaluateAmbiguity(normalized);

  if (decision.confidence < 0.5) {
    setPendingDecision(decision);
    setStroke([]);
    return;
  }

  // TODO: continue with normal recognition and insertion flow
};
```

## Acceptance Criteria

**SC-1: Ambiguous input remains recoverable**
- Given a stroke that is near the confidence threshold
- When recognition evaluates the gesture
- Then the editor keeps the result in a recoverable state instead of committing a likely wrong object

**SC-2: Freehand fallback**
- Given the user chooses to keep a stroke as ink
- When the gesture ends
- Then the editor stores it as an ink element and does not convert it into a shape

**SC-3: Explicit retry path**
- Given an unsupported or ambiguous gesture
- When the user selects retry or dismisses the suggestion
- Then the editor clears the pending recognition state and returns the user to a clean editing state

## Mandatory Rules (Inline)

1. Recognizer must fail closed on uncertain input.
2. Ambiguous strokes must never be silently converted into a rectangle or connector.
3. Keep recognition logic independent from rendering logic.
4. Maintain deterministic output for a given stroke sequence.
5. Preserve a visible fallback route for unsupported gestures.
6. Keep confidence values simple and explainable.
7. No `any` types in recognition or fallback helpers.
8. Keep gesture metadata in the editing model for future undo and review.
9. Freehand ink must remain selectable and editable after insertion.
10. Recovery actions must require an explicit user choice.
11. The fallback UI must be keyboard accessible.
12. Ambiguity handling must not break the existing rectangle and connector recognition paths.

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
git add . && git commit -m "feat(STORY-04): add ambiguity handling and ink fallback"
```

## Definition of Done

- [ ] Low-confidence strokes are not auto-converted into wrong object types
- [ ] Users can explicitly keep ambiguous gestures as ink
- [ ] Recovery flow is visible and clear
- [ ] Tests cover confidence thresholds and fallback cases
- [ ] Build and lint checks pass
