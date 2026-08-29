# Adaptive Content Framework Intelligence System

**Agent-native content research and experimentation system.**

## Philosophy

This system does not contain an application orchestrator, services, or databases. It contains **knowledge and instructions** that the AI coding agent reads and reasons through.

The agent is the orchestrator. Files contain the knowledge and instructions. Tools provide capabilities.

This is the OpenMontage philosophy applied to content:

```
Agent + content knowledge + frameworks + pipelines + research → content
```

## How to use this repository

When you want to create content, tell the agent:

1. **What you want to achieve** (objective: engagement, conversion, authority, or a combination)
2. **Who you're targeting** (audience)
3. **What topic or angle** you have in mind
4. **What platform** you're publishing to

The agent will:

1. Read the relevant pipeline from `playbooks/`
2. Read the framework library in `frameworks/`
3. Read the relevant skills from `skills/`
4. Research the topic if needed
5. Select and combine frameworks using the framework-selection skill
6. Generate content concepts using the content-generation skill
7. Critique the concepts using the content-critique skill
8. Present recommendations for your approval

After publishing, you or the agent record the experiment in `experiments/` with predicted vs. actual results. Over time, the experiment files become the learning layer.

## Repository structure

```
adaptive-content-framework-system/
├── AGENTS.md                  # This file — agent instructions
├── adaptive-content-framework-system.md   # Full technical specification
├── README.md                  # Project overview
├── roadmap.md                 # Foundation summary and phase plan
│
├── frameworks/                # Content framework knowledge library (36 YAML files)
│   ├── engagement/            # 10 engagement frameworks
│   ├── conversion/            # 10 conversion frameworks
│   ├── authority/             # 9 authority frameworks
│   └── storytelling/          # 7 storytelling frameworks
│
├── skills/                    # Agent-readable workflow skills (5 Markdown files)
│   ├── framework-selection.md
│   ├── engagement-engineering.md
│   ├── content-generation.md
│   ├── content-critique.md
│   └── framework-discovery.md
│
├── playbooks/                 # Content pipeline definitions (3 YAML files)
│   ├── high-engagement.yaml
│   ├── high-conversion.yaml
│   └── authority.yaml
│
├── experiments/               # Experiment records (learning layer)
│   └── README.md
│
├── research/                  # Research notes (4 Markdown files)
│   ├── psychology.md
│   ├── persuasion.md
│   ├── experimentation.md
│   └── sources.md
│
└── schemas/                   # Machine-readable document standards
    ├── framework.schema.md
    └── experiment.schema.md
```

## Design principles

1. **Agent-first.** The agent reads files and thinks through the workflow. There is no hard-coded orchestration code.
2. **Files are knowledge.** Framework YAMLs are not templates — they are knowledge the agent reasons with. Skills are instructions the agent follows.
3. **Pipelines are YAML.** Content workflows are defined as pipeline manifests in `playbooks/`, not as code.
4. **Learning is files.** Experiments are recorded as files. The learning layer accumulates over time as the agent reads past experiments.
5. **No premature infrastructure.** No databases, no services, no API, no MCP server, no ML models until the core loop proves useful.
6. **Human approval gate.** The agent presents recommendations. The human approves. The agent does not publish autonomously at V1.

## Phase plan

- **Phase 1:** Agent + Markdown + YAML + lightweight tools + persistent experiment files. (Current phase.)
- **Phase 2:** Research and analytics tools the agent can use.
- **Phase 3:** Structured experiment store with metadata.
- **Phase 4:** MCP interface for external capabilities.
- **Phase 5:** Automated framework discovery from experiment patterns.
- **Phase 6:** Statistical/ML optimization if warranted by evidence.

Do not skip ahead. Validate the loop first.

## What this system is not

- It is not a content generation service.
- It is not a prompt library.
- It is not a dashboard or analytics platform.
- It is not an autonomous publishing system.
- It is not a viral post formula collection.

It is a **closed-loop content experimentation and learning system** whose object of study and improvement is the set of content frameworks itself.
