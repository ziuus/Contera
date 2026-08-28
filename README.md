# Adaptive Content Framework Intelligence System

**Technical Specification and Research Foundation**

This repository contains the research foundation, framework taxonomy, schemas, and architectural specification for an adaptive content framework intelligence system.

## What This Is

A closed-loop content experimentation and learning system whose object of study and improvement is the set of content frameworks itself.

- **Not** a prompt library.
- **Not** a collection of viral post formulas.
- **Not** a dashboard or publishing tool.

It is a framework ontology + experiment methodology + learning architecture, designed so that a future agent can select frameworks, create content, measure outcomes, learn from experiments, and propose and validate new frameworks over time.

## Repository Structure

```
adaptive-content-framework-system/
├── adaptive-content-framework-system.md   # Canonical technical specification
├── README.md                              # This file
├── roadmap.md                             # Summary and phase plan
│
├── frameworks/
│   ├── engagement/    # 10 engagement frameworks (YAML)
│   ├── conversion/    # 10 conversion frameworks (YAML)
│   ├── authority/     # 10 authority frameworks (YAML + 1 MD)
│   └── storytelling/  # 7 storytelling frameworks (YAML)
│
├── schemas/
│   ├── framework.schema.md    # Standard framework document schema
│   └── experiment.schema.md   # Standard experiment record schema
│
├── research/
│   ├── psychology.md          # Psychological mechanisms and sources
│   ├── persuasion.md          # Copywriting and persuasion foundations
│   ├── experimentation.md     # Experiment methodology
│   └── sources.md             # Source list and evidence notes
│
└── experiments/
    └── README.md              # Experiment record standards
```

## Framework Library

The initial library contains 37 frameworks across four categories:

- **Engagement:** Contrarian, Identity Conflict, Tribalism, Curiosity Gap, Pattern Interruption, Controversial-but-Defensible Claim, Debate Trigger, Unexpected Comparison, Prediction, Counterintuitive Insight.
- **Conversion:** Problem → Agitation → Solution, Pain → Proof → Solution, Before → After, Case Study, ROI-Driven Argument, Social Proof, Objection → Rebuttal, Demonstration, Offer/Value Stack, Risk Reversal.
- **Authority:** Original Insight, Data-Driven Revelation, Research Breakdown, Framework Explanation, Technical Analysis, Industry Prediction, Myth Busting, Failure Analysis, Contrarian Expertise.
- **Storytelling:** Story → Lesson, Failure → Insight, Transformation, Journey, Conflict → Resolution, Discovery, Behind-the-Scenes.

Frameworks are initial hypotheses, not validated truths. Confidence levels range from Unvalidated to Validated, and most are Untested in the target domain.

## Documentation

- **`adaptive-content-framework-system.md`** — The full technical specification: problem definition, hypothesis, assumptions, terminology, taxonomy, selection engine, composition, experiment system, learning loop, discovery, lifecycle, metrics, failure modes, agent architecture, MCP evaluation, and validation plan.
- **`roadmap.md`** — Summary of what was discovered, strongest initial frameworks, major uncertainties, proposed architecture, build priorities, what not to build yet, and the minimum viable experiment.
- **`research/`** — Research notes on psychology, persuasion, experimentation methodology, and sources.

## Status

Research foundation: complete.
Framework library: 37 frameworks documented in YAML.
Schemas: framework and experiment schemas defined.
Specification: complete (Sections 1-19).

Validation phase: pending. See `roadmap.md`.

## License

Internal research and development.
