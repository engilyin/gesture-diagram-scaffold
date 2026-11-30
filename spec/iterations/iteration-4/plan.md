---
iteration: 4
title: "Interoperability, embedding, and release hardening"
goal: "By the end of Iteration 4, we will complete the remaining existing backlog scope by delivering import/export interoperability, host embedding APIs, large-canvas performance improvements, and demo/QA hardening."
velocity_target: 27
mode: dark_factory
status: done
---

## Iteration Goal

Deliver the rest of the currently defined backlog scope from existing stories only, enabling the editor to import/export common formats, embed in host apps, and pass demo-level readiness checks.

## Selection Note

Per your instruction (`force_20_from_existing_only`), this plan includes the **maximum available existing non-completed stories**. Only **7** such stories currently exist, so the plan cannot reach 20 without creating new stories.

## Selected Stories

| Story | Title | Agent | Points | Phase | Dependencies |
|-------|-------|-------|--------|-------|-------------|
| STORY-02 | Support large-diagram performance with viewport culling and layout-aware rendering | tech-lead | 5 | 1 | STORY-01 (done) |
| STORY-10 | Import draw.io and Mermaid-compatible diagrams | solution-architect | 5 | 1 | STORY-08 (done) |
| STORY-11 | Export to SVG and PNG with explicit fidelity reporting | solution-architect | 3 | 1 | STORY-08 (done) |
| STORY-12 | Expose a web component and React wrapper for host embedding | react-frontend-developer | 5 | 2 | STORY-08, STORY-09 (done) |
| STORY-14 | Add richer profile support for architecture-specific libraries | solution-architect | 3 | 2 | STORY-05 (done) |
| STORY-15 | Prepare for collaboration adapters and future server-backed document sync | tech-lead | 3 | 2 | STORY-08 (done) |
| STORY-13 | Deliver a stable demo and smoke test suite for the editor | qa-engineer | 3 | 3 | STORY-03, STORY-08, STORY-12 |

**Total:** 7 stories, 27 story points

## Execution Phases

### Phase 1 — Platform + interoperability base
- STORY-02
- STORY-10
- STORY-11

### Phase 2 — Host integration + extensibility
- STORY-12
- STORY-14
- STORY-15

### Phase 3 — Demo and quality hardening
- STORY-13

## Dark Factory Configuration

```yaml
dark_factory:
  enabled: true
  mode: layered
  max_parallel_agents: 3
  quality_gates:
    unit_tests: required
    linter: required
    build: required
    security_scan: required
    terraform_validate: if_changed
  auto_merge_on_pass: true
  time_box_hours: 2
```

## Success Criteria

The iteration is successful when:
- [ ] All selected stories pass acceptance criteria
- [ ] Import/export round-trips are documented with explicit fidelity limits
- [ ] Host embedding contract (web component + React wrapper) is usable in the demo
- [ ] Smoke validation catches high-impact regressions in CI
- [ ] Lint/test/build gates pass on integrated `develop`
