---
iteration: 5
title: "P0 gesture-to-shape flow recovery"
goal: "By the end of Iteration 5, we will restore a usable gesture-first diagram flow where strokes reliably become semantic shapes, users can correct shape/type inline, and saved YAML remains diagram-centric."
velocity_target: 22
mode: dark_factory
status: preprocessed
---

## Iteration Goal

Restore the broken core authoring experience reported in the amendment by making shape creation deterministic, broadening base shape support, replacing blocking fallback UX with an inline picker, and persisting semantic diagram output by default.

## Selection Assumptions

- Used backlog grooming metadata plus the approved P0 amendment as planning input.
- Set this iteration to a focused **P0 recovery sprint** (22 points) to ship the full corrective slice together instead of partially fixing the flow.
- Execution mode is layered Dark Factory to preserve dependency order while still allowing limited parallelism.
- Scope was expanded by explicit user request to include all remaining backlog stories in Iteration 5 tracking.

## Selected Stories

| Story | Title | Agent | Points | Phase | Dependencies |
|-------|-------|-------|--------|-------|-------------|
| STORY-FIX03 | Add ellipse, diamond, and text-block shape types | tech-lead | 5 | 0 | STORY-03 (done) |
| STORY-FIX02 | Fix gesture recognition to always place a shape (lower thresholds) | tech-lead | 3 | 1 | STORY-FIX03 |
| STORY-FIX04 | Redesign context palette as a shape customizer (type, color, style) | react-frontend-developer | 5 | 2 | STORY-FIX03 |
| STORY-FIX01 | Replace blocking fallback panel with an inline floating shape picker | react-frontend-developer | 5 | 3 | STORY-FIX02, STORY-FIX03 |
| STORY-FIX05 | Remove ink as a primary YAML output; store shapes semantically | tech-lead | 4 | 3 | STORY-FIX02, STORY-FIX03 |

**Execution tranche total:** 5 stories, 22 story points

## Expanded Iteration Scope (tracking override)

All remaining not-done stories were moved into Iteration 5 tracking in `spec/business/backlog.md`.

| Scope bucket | Story count |
|---|---:|
| Execution tranche (detailed specs in this iteration folder) | 5 |
| Additional queued stories moved from backlog ready pool | 77 |
| **Total in Iteration 5 tracking** | **82** |

The 77 additional stories are included in Iteration 5 backlog status and now have generated story specs in this folder; the execution order below still prioritizes the P0 tranche first.

## Execution Phases

### Phase 0 — Foundation
- STORY-FIX03

### Phase 1 — Recognition behavior
- STORY-FIX02

### Phase 2 — Selection customization UX
- STORY-FIX04

### Phase 3 — Inline correction + persistence hardening
- STORY-FIX01
- STORY-FIX05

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
    terraform_validate: if_changed
  auto_merge_on_pass: true
  time_box_hours: 3
```

## Success Criteria

The iteration is successful when:
- [ ] All selected stories pass acceptance criteria
- [ ] Stroke-to-shape flow no longer routes users to a blocking fallback banner
- [ ] Inline shape picker and context palette cover shape type + color + style correction
- [ ] YAML output is semantic by default (`rect|ellipse|diamond|text|line`) and ink remains opt-in
- [ ] Lint/test/build gates pass on integrated `develop`


## Full Open Scope Inclusion

All non-done backlog stories are now included in Iteration 5 with story specs under `spec/iterations/iteration-5/stories/` (**82 stories total**).
