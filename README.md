# Contera - Content Framework System

**Agent-native content research and experimentation system.**

This repository contains the knowledge and instructions for an adaptive content framework intelligence system. The agent is the orchestrator. Files contain the knowledge and instructions. Tools provide capabilities.

## What This Is

A closed-loop content experimentation and learning system whose object of study and improvement is the set of content frameworks itself.

- **Not** a prompt library.
- **Not** a collection of viral post formulas.
- **Not** a dashboard or publishing tool.
- **Not** an application with services, databases, or APIs.

It is a framework ontology + experiment methodology + agent-readable skills + pipeline playbooks, designed so that an AI coding agent can read the files, reason through the workflow, select frameworks, generate content, critique it, and present recommendations for human approval.

## Architecture Philosophy

This system follows the OpenMontage-inspired, agent-first, instruction-driven architecture:

```
Agent + content knowledge + frameworks + pipelines + research → content
```

The intelligence lives in the files, not in code. The agent reads the framework library, skills, and playbooks, then reasons through the workflow. There is no orchestration layer, no services, no database, no MCP server at V1.

## How to Use This Repository

Tell the agent:

1. **What you want to achieve** (objective: engagement, conversion, authority, or a combination)
2. **Who you're targeting** (audience)
3. **What topic or angle** you have in mind
4. **What platform** you're publishing to

The agent will:

1. Read the relevant pipeline from `playbooks/`
2. Read the framework library in `frameworks/`
3. Read the relevant skills from `skills/`
4. Research the topic if needed
5. Select and combine frameworks
6. Generate content concepts
7. Critique the concepts
8. Present recommendations for your approval

After publishing, record the experiment in `experiments/` with predicted vs. actual results. Over time, the experiment files become the learning layer the agent reads to improve future selections and propose new frameworks.

## Repository Structure

```
contera/
├── AGENTS.md                  # Agent instructions — how to use this repo
├── contera.md                 # Full technical specification
├── README.md                  # This file
├── roadmap.md                 # Foundation summary and phase plan
│
├── frameworks/                # Content framework knowledge library (36 YAML files)
│   ├── engagement/            # 10 engagement frameworks
│   ├── conversion/            # 10 conversion frameworks
│   ├── authority/             # 9 authority frameworks
│   └── storytelling/          # 7 storytelling frameworks
│
├── skills/                    # Agent-readable workflow skills
│   ├── framework-selection.md # How to select frameworks based on objective, audience, topic, platform, and constraints. Includes a 10-step process and output format.
│   ├── engagement-engineering.md  # How to engineer content for meaningful engagement, including hook design, controversy calibration, visual strategy, and engagement quality vs. quantity.
│   ├── content-generation.md  # How to generate content from a selected framework with fidelity to the mechanism, varying surface elements to avoid formula fatigue.
│   ├── content-critique.md    # How to critique generated content before presenting — framework fidelity, constraint check, audience fit, objective alignment, credibility, risk, platform fit.
│   └── framework-discovery.md # How to propose new frameworks from experiment patterns, including when to trigger discovery, how to evaluate patterns, and when not to propose.
│
├── playbooks/                 # Content pipeline definitions (YAML)
│   ├── high-engagement.yaml   # Pipeline for engagement-focused content
│   ├── high-conversion.yaml   # Pipeline for conversion-focused content
│   └── authority.yaml         # Pipeline for authority-building content
│
├── experiments/               # Experiment records (learning layer)
│   └── README.md
│
├── research/                  # Research notes
│   ├── psychology.md          # Psychological mechanisms and sources
│   ├── persuasion.md          # Copywriting and persuasion foundations
│   ├── experimentation.md     # Experiment methodology
│   └── sources.md             # Source list and evidence notes
│
└── schemas/                   # Machine-readable document standards
    ├── framework.schema.md    # Standard framework document schema
    └── experiment.schema.md   # Standard experiment record schema
```

## Framework Library

The initial library contains 36 frameworks across four categories:

- **Engagement:** Contrarian, Identity Conflict, Tribalism, Curiosity Gap, Pattern Interruption, Controversial-but-Defensible Claim, Debate Trigger, Unexpected Comparison, Prediction, Counterintuitive Insight.
- **Conversion:** Problem → Agitation → Solution, Pain → Proof → Solution, Before → After, Case Study, ROI-Driven Argument, Social Proof, Objection → Rebuttal, Demonstration, Offer/Value Stack, Risk Reversal.
- **Authority:** Original Insight, Data-Driven Revelation, Research Breakdown, Framework Explanation, Technical Analysis, Industry Prediction, Myth Busting, Failure Analysis, Contrarian Expertise.
- **Storytelling:** Story → Lesson, Failure → Insight, Transformation, Journey, Conflict → Resolution, Discovery, Behind-the-Scenes.

Each framework YAML includes `agent_notes` — guidance specifically for the agent on how to reason about the framework, when to use it, and when to avoid it.

Frameworks are initial hypotheses, not validated truths. Confidence levels range from Unvalidated to Validated, and most are Untested in the target domain.

## Skills

Skills are agent-readable workflow instructions. They tell the agent how to approach specific tasks:

- **framework-selection.md** — How to select frameworks based on objective, audience, topic, platform, and constraints. Includes a 10-step process and output format.
- **engagement-engineering.md** — How to engineer content for meaningful engagement, including hook design, controversy calibration, visual strategy, and engagement quality vs. quantity.
- **content-generation.md** — How to generate content from a selected framework with fidelity to the mechanism, varying surface elements to avoid formula fatigue.
- **content-critique.md** — How to critique generated content before presenting — framework fidelity, constraint check, audience fit, objective alignment, credibility, risk, platform fit.
- **framework-discovery.md** — How to propose new frameworks from experiment patterns, including when to trigger discovery, how to evaluate patterns, and when not to propose.

## Playbooks (Pipelines)

Playbooks define the stages an agent should work through for a given content objective:

- **high-engagement.yaml** — 9 stages: research, topic angle, framework selection, hook design, visual design, concept generation, critique, refine, present.
- **high-conversion.yaml** — 11 stages: understand offer, identify pain, research audience, framework selection, hook design, concept generation, objection check, conversion review, critique, refine, present.
- **authority.yaml** — 10 stages: research, identify insight, framework selection, construct argument, evidence check, hook design, concept generation, critique, refine, present.

## Status

| Component | Status |
|-----------|--------|
| Research foundation | Complete |
| Framework library (36 YAML) | Complete |
| Schemas (framework + experiment) | Complete |
| Skills (5 Markdown) | Complete |
| Playbooks (3 YAML pipelines) | Complete |
| Research notes (4 Markdown) | Complete |
| Specification (Sections 1-21) | Complete |
| AGENTS.md | Complete |
| Experiment template | Complete |

**Validation phase: pending.** See `roadmap.md` for the minimum viable experiment and phase plan.

## Phase Plan

- **Phase 1:** Agent + Markdown + YAML + lightweight tools + persistent experiment files. (Current phase.)
- **Phase 2:** Research and analytics tools the agent can use.
- **Phase 3:** Structured experiment store with metadata.
- **Phase 4:** MCP interface for external capabilities (only if needed).
- **Phase 5:** Automated framework discovery from experiment patterns.
- **Phase 6:** Statistical/ML optimization only if evidence warrants it.

Do not skip ahead. Validate the loop first.

## License

Internal research and development.
