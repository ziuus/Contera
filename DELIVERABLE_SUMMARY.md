# Adaptive Content Framework Intelligence System
## Deliverable Summary

**36 frameworks** across 4 categories. All YAMLs validate. All have `agent_notes`.

### Counts

| Category | Count |
|----------|-------|
| Engagement | 10 |
| Conversion | 10 |
| Authority | 9 |
| Storytelling | 7 |
| **Total** | **36** |

### Agent-native layer added

| Component | Files | Status |
|-----------|-------|--------|
| AGENTS.md | 1 | Written — agent instructions |
| skills/ | 5 | Written — selection, engagement, generation, critique, discovery |
| playbooks/ | 3 | Written — engagement, conversion, authority pipelines |
| research/ | 4 | Existing — psychology, persuasion, experimentation, sources |
| schemas/ | 2 | Updated — framework schema now includes agent_notes and reasoning fields |

### Architecture

Agent-first, instruction-driven, OpenMontage-inspired.

```
Agent + content knowledge + frameworks + pipelines + research → content
```

No orchestration layer. No services. No database. No MCP server at V1.

The agent reads files and reasons through the workflow. The intelligence lives in the files.

### What was refactored

1. Removed 2 orphaned .md framework files (framework-explanation.md, research-breakdown.md) — YAML versions are canonical.
2. Added `agent_notes` to all 36 framework YAMLs — concise guidance for agent reasoning.
3. Updated framework.schema.md — added Agent Reasoning Fields section.
4. Created skills/ — 5 agent-readable workflow instructions.
5. Created playbooks/ — 3 YAML pipeline definitions.
6. Created AGENTS.md — agent instructions for using this repository.
7. Updated README.md — reflects agent-native architecture.
8. Updated adaptive-content-framework-system.md — sections 15-21 reflect refactored architecture.

### What was NOT built (intentionally)

- Application orchestrator
- Services
- Database
- API
- MCP server
- Autonomous publishing
- ML models
- Vector database
- Dashboard

These are deferred to future phases, if ever needed.

### Next phase

Validation: run 30-50 controlled experiments using the agent-native workflow, record results in `experiments/`, and evaluate whether the framework selection and learning loop produces measurably better outcomes than intuition alone.
