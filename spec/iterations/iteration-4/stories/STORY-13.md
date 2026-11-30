---
id: STORY-13
title: "Deliver a stable demo and smoke test suite for the editor"
iteration: 4
phase: 3
agent: qa-engineer
project: gesture-diagram
points: 3
dependencies: [STORY-03, STORY-08, STORY-12]
status: done
---

## Story

**As a** maintainer,  
**I want** a stable demo and smoke suite,  
**So that** regressions are detected before merges.

## Context

After interoperability and embedding work, QA needs repeatable guardrails. This story adds smoke scenarios aligned to core user outcomes and validates demo reliability.

## Implementation Target

### Files to Create

| Layer | File Path | Description |
|---|---|---|
| QA | `src/test/smoke/editorSmoke.test.ts` | End-to-end smoke checks for core demo flows |
| QA | `src/test/smoke/fixtures/` | Sample test fixtures for import/export/load |
| CI | `.github/workflows/smoke.yml` | Smoke test workflow |

### Files to Modify

| File Path | What Changes |
|---|---|
| `README.md` | Demo run and smoke run instructions |
| `package.json` | Add smoke test script |
| `src/components/__tests__/EditorSurface.test.tsx` | Expand critical interaction checks |

## Code Skeleton

```ts
// src/test/smoke/editorSmoke.test.ts
import { describe, it } from 'vitest';

describe('editor smoke', () => {
  it('loads demo and performs core flow', async () => {
    // TODO
  });
});
```

## Acceptance Criteria

**SC-1: Demo loads**
- Given the demo starts in supported browser
- When the page loads
- Then user can create, save, and reopen a document

**SC-2: CI smoke validation**
- Given code is committed
- When pipeline runs
- Then smoke suite flags major regressions before merge

## Mandatory Rules (Inline)

1. Smoke tests must be deterministic and non-flaky.
2. Cover create/save/load minimum path.
3. Cover at least one import or export path.
4. Keep runtime short enough for PR gate usage.
5. No hardcoded secrets or external environment dependency.
6. Provide clear failure diagnostics in CI output.
7. Avoid brittle selectors in UI tests.
8. Keep smoke scripts documented in README.
9. No `any` in test helpers.
10. Preserve existing unit/integration test pipeline behavior.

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
git add . && git commit -m "feat(STORY-13): add demo smoke suite and CI gate"
```

## Definition of Done

- [ ] Demo flow scenarios are smoke-tested
- [ ] CI smoke workflow executes on PRs
- [ ] Failure output is actionable
- [ ] README documents smoke usage
- [ ] Lint/test/build gates pass
