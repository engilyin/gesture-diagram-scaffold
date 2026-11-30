---
iteration: 2
title: "Connector reliability and direct editing"
goal: "By the end of Iteration 2, we will have a reliable editing loop that allows users to manipulate shapes directly, recover from ambiguous gestures, and keep connector relationships valid while editing."
velocity_target: 12
mode: dark_factory
status: preprocessed
---

## Iteration Goal

By the end of Iteration 2, the editor will support a robust direct-manipulation workflow in which users can move, resize, and refine recognized shapes without losing intent, while ambiguous or unsupported gestures degrade gracefully instead of producing incorrect elements. This will close the biggest gap from Iteration 1: the editor will behave like a real authoring surface rather than a proof-of-concept recognition demo.

## Selected Stories

| Story | Title | Agent | Points | Phase | Dependencies |
|-------|-------|-------|--------|-------|-------------|
| STORY-04 | Surfaces ambiguity handling and freehand fallback for gestures | tech-lead | 5 | 1 | STORY-03 |
| STORY-05 | Show a ranked contextual palette for the current selection | react-frontend-developer | 3 | 2 | STORY-03 |
| STORY-06 | Support direct manipulation for move, resize, and style updates | react-frontend-developer | 5 | 2 | STORY-01, STORY-03 |

**Total:** 3 stories, 13 points

## Execution Phases

### Phase 1 — Gesture safety and recovery
- STORY-04: make ambiguous gestures degrade gracefully and allow freehand fallback.

### Phase 2 — Direct editing and contextual actions
- STORY-05: expose the selection palette and ranked actions
- STORY-06: implement move, resize, and style updates on recognized objects

## Dark Factory Configuration

```yaml
dark_factory:
  enabled: true
  mode: layered
  max_parallel_agents: 2
  quality_gates:
    unit_tests: required
    linter: required
    build: required
    security_scan: required
  auto_merge_on_pass: false
  time_box_hours: 1
```

## Success Criteria

The iteration is successful when:
- [ ] Ambiguous or low-confidence gestures are handled without converting the wrong object
- [ ] Selected diagram elements expose useful context actions and keyboard-safe interactions
- [ ] Users can move and resize recognized objects directly on the canvas
- [ ] The editor feels stable enough for interactive authoring rather than raw prototype recognition
- [ ] All selected stories pass their acceptance criteria and quality gates
