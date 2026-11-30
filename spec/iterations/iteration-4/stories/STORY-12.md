---
id: STORY-12
title: "Expose a web component and React wrapper for host embedding"
iteration: 4
phase: 2
agent: react-frontend-developer
project: gesture-diagram
points: 5
dependencies: [STORY-08, STORY-09]
status: preprocessed
---

## Story

**As a** host application,  
**I want** embeddable web component and React APIs,  
**So that** I can integrate the editor without custom glue code.

## Context

The editor currently runs as a standalone app. This story exposes stable embedding surfaces that support load/save events, read-only mode, and controlled initialization.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| Integration | `src/embed/web-component.ts` | Custom element wrapper around editor runtime |
| Integration | `src/embed/react-wrapper.tsx` | `<GestureDiagram />` component with ref API |
| Types | `src/embed/types.ts` | Host config and event contracts |
| Test | `src/embed/__tests__/embedding.test.tsx` | Embedding and API behavior tests |

### Files to Modify

| File Path | What Changes |
|---|---|
| `src/main.tsx` | Register embedding entry points for demo/testing |
| `src/editor/index.ts` | Export embedding contracts |
| `src/components/EditorSurface.tsx` | Support external document/config control hooks |

## Code Skeleton

```tsx
// src/embed/react-wrapper.tsx
export function GestureDiagram() {
  return null;
}
```

## Acceptance Criteria

**SC-1: Web component integration**
- Given a host page loads the web component
- When payload/config are provided
- Then diagram renders and supports load/save/read-only without backend

**SC-2: React integration**
- Given a React page renders `<GestureDiagram />`
- When initialized with props/ref
- Then the host API behaves consistently with web component integration

## Mandatory Rules (Inline)

1. Keep host contracts typed and versionable.
2. Preserve existing standalone app behavior.
3. Expose read-only mode as first-class configuration.
4. Avoid direct DOM mutation outside React/custom-element boundary.
5. No `any` in host API types.
6. Emit deterministic lifecycle events.
7. Keep persistence and import/export reusable by host wrappers.
8. Ensure keyboard accessibility remains intact in embedded mode.
9. Add tests for both web component and React wrapper.
10. Do not couple wrappers to internal implementation-only state.

## Validation Commands

```bash
npx prettier --write src/
npx eslint src/
npx tsc --noEmit
npx vitest run
npm run build
```

## Commit Command

```bash
git add . && git commit -m "feat(STORY-12): add web component and react embedding wrapper"
```

## Definition of Done

- [ ] Web component API implemented
- [ ] React wrapper with typed ref API implemented
- [ ] Embedding tests pass
- [ ] Demo wiring validates host integration usage
- [ ] Lint/test/build gates pass
