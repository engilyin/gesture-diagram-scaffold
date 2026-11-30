---
iteration: 3
title: "Persistence and connector invariants"
goal: "By the end of Iteration 3, we will preserve connector relationships during editing and support durable save/load workflows so diagrams can be safely edited and reopened."
velocity_target: 12
mode: dark_factory
status: done
---

## Iteration Goal

By the end of Iteration 3, the editor will move from interaction-only prototype behavior to durable document behavior. Connector relationships will be validated during edits, and users will be able to save and reopen diagrams with stable identities and metadata through local persistence workflows.

## Selected Stories

| Story | Title | Agent | Points | Phase | Dependencies |
|-------|-------|-------|--------|-------|-------------|
| STORY-08 | Define and persist the YAML document model with schema versioning | tech-lead | 5 | 1 | STORY-06 |
| STORY-09 | Support local persistence through browser storage and file-based workflows | tech-lead | 3 | 2 | STORY-08 |
| STORY-07 | Support layering, grouping, and connector invariants | tech-lead | 3 | 2 | STORY-06 |

**Total:** 3 stories, 11 story points

## Execution Phases

### Phase 1 — Durable document model
- STORY-08: establish schema-versioned YAML persistence and round-trip safety.

### Phase 2 — Local durability + structural integrity
- STORY-09: add browser/file persistence adapters over the YAML model.
- STORY-07: enforce grouping/layering and connector relationship invariants during edits.

## Story Selection Rationale

- STORY-08 and STORY-09 are must-have backlog dependencies for any real save/load and future embedding milestones.
- STORY-07 is included as a targeted carry-forward from Iteration 2 Edit findings to close the connector-invariants gap before stronger release claims.
- The plan stays within velocity while prioritizing durability and correctness over breadth.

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
  time_box_hours: 1
```

## Success Criteria

The iteration is successful when:
- [x] YAML save/load round-trips preserve diagram semantics and stable IDs
- [x] Browser storage and file workflows can restore the last valid document state
- [x] Grouping/layering operations preserve connector validity or repair invalid states
- [x] All selected stories pass acceptance criteria and quality gates
