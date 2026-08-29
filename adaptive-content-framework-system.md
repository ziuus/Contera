# Adaptive Content Framework Intelligence System

**Technical Specification and Research Foundation**
**Version 0.1.0 — Initial spec**

---

## 1. Problem Definition

### 1.1 The Problem

Content creators and organizations face a persistent gap between intent and outcome. A post, article, or video is created with a specific objective — to educate, persuade, convert, or build community — but the actual audience response is unpredictable, often disappointing, and rarely explained.

Current approaches to content creation fall into several categories, none of which solve the problem systematically:

**Intuitive creation.** The creator relies on taste, experience, or imitation. This works inconsistently and does not improve predictably over time because it lacks a feedback mechanism.

**Formula copying.** The creator finds a "viral post template" or "engagement hack" and applies it mechanically. This ignores audience, topic, and context, and produces content that may match the surface form of successful posts while failing to capture their underlying mechanism.

**A/B testing of headlines or thumbnails.** This is valuable but narrow — it optimizes surface-level variables without building a causal understanding of why something worked. The learning does not generalize.

**Platform algorithm chasing.** The creator tries to satisfy an opaque, changing ranking signal. This produces short-term gains at the cost of audience trust, brand coherence, and durable strategy.

**Expert prescription.** The creator follows advice from a guru, course, or agency. This transfers someone else's context and may not apply to the creator's audience, topic, or objective.

The underlying problem is this:

> **There is no systematic, repeatable method for selecting a content framework based on objective, audience, and context, executing it, measuring the outcome, and using the result to improve future selections.**

The absence of such a method means content creation remains largely artisanal — effective in the hands of exceptional practitioners, unreliable at scale, and difficult to teach or automate.

### 1.2 What Would Count as a Solution

A solution would provide:

1. **A library of reusable content frameworks**, each documented with its objective, psychological mechanism, structure, constraints, and known evidence or lack thereof.
2. **A selection method** that takes an objective, audience, desired reaction, and context and returns candidate frameworks ranked by fit and expected performance.
3. **An execution capability** that generates content using a selected framework with sufficient fidelity to test the framework's hypothesized effect.
4. **A measurement system** that records actual outcomes and distinguishes attention from meaningful outcomes aligned to the objective.
5. **A learning loop** that compares predictions to outcomes and updates framework knowledge — including promoting, downgrading, or retiring frameworks based on evidence.
6. **A discovery capability** that can propose new frameworks when patterns emerge across experiments, and test those proposals.

The solution is not a prompt library. It is a **closed-loop content experimentation and learning system** whose object of study and improvement is the set of frameworks itself.

### 1.3 Scope Boundaries

This document defines the research and architectural foundation. It does not specify:

- A particular content generation model or prompt strategy (the system should be model-agnostic where possible).
- A particular platform (social media, blog, video, email — the framework should be platform-flexible, with platform-specific scoring).
- A particular metric instrumentation stack.
- A particular deployment environment or agent framework.

## 2. Hypothesis

### 2.1 Central Hypothesis

> **Content performance can be improved by systematically selecting and evolving reusable content frameworks based on audience psychology and empirical performance data.**

The hypothesis asserts that:

1. There exist **reusable patterns** — frameworks — that recur across successful content and that can be described in terms of their objective, structure, and psychological mechanism.
2. These frameworks are **not equally effective in all contexts**. Their effectiveness depends on the interaction between framework characteristics, audience characteristics, topic, and platform.
3. The effectiveness of a framework is **partially predictable** from its description and the context, prior to execution — meaning selection can be better than random.
4. The effectiveness of a framework is **measurable** through well-designed experiments, producing data that can update beliefs about the framework.
5. **New frameworks can be discovered** by analyzing patterns across experiments, rather than relying exclusively on an initial library.
6. Over time, the system's ability to select and compose frameworks should **improve** as the body of experimental evidence grows.

### 2.2 Secondary Hypotheses

- **Framework composition** — combining two or more frameworks — is useful when frameworks address different layers of the audience's response (e.g., one drives attention, another drives conviction), but over-composition degrades execution clarity and should be bounded.
- **Prediction accuracy** will improve over time as the system accumulates experiments in a given audience-context domain, and tracking prediction accuracy provides a meaningful measure of system competence independent of raw performance.
- **Audience-specific framework rankings** will diverge meaningfully from global or generic rankings, validating the need for audience-conditional selection.

### 2.3 What Would Falsify the Hypothesis

The hypothesis would be meaningfully challenged if:

- Framework selection performs no better than random or intuitive selection on the same objectives and audiences, after controlling for execution quality.
- Prediction accuracy does not improve with experience, suggesting that framework effects are too noisy or context-dependent to model.
- The system cannot discover frameworks that outperform its initial library by a detectable margin, suggesting the initial library already captures the actionable space (which would still be a useful finding, but would limit the discovery value proposition).
- Framework performance is dominated by factors the system cannot control — such as distribution, timing, or prior audience size — to the extent that framework choice is negligible.

## 3. Assumptions Requiring Validation

The following assumptions underlie the design. Each should be tested, not assumed.

1. **Frameworks exist and are extractable.** The patterns we call frameworks are not merely retrospective descriptions of individual successful pieces but recur in a detectable, reusable form. Validation: can we describe frameworks that predict outcomes better than chance?

2. **Psychological mechanisms can be attributed to frameworks.** We can say *why* a framework should work in terms of identifiable mechanisms (curiosity, identity, social proof, loss aversion, etc.) without post-hoc rationalization. Validation: do attributed mechanisms correspond to differences in outcomes, or are they just storytelling?

3. **The same framework behaves differently across audiences.** Audience-conditional selection is worth the added complexity. Validation: do framework rankings differ by audience segment?

4. **Experiments are feasible at sufficient scale and quality.** The target audience and platform allow enough content publication to accumulate meaningful data without prohibitive cost or risk. Validation: what is the realistic experiment throughput?

5. **Execution quality is controllable enough to isolate framework effects.** If execution varies wildly, framework effects are confounded. Validation: can we hold execution quality roughly constant across framework variants, or measure and control for it?

6. **Platform metrics are sufficiently reliable and attributable.** We can trust that measured outcomes reflect the content's performance and not external factors (timing, algorithm changes, distribution anomalies). Validation: what attribution confidence does the platform provide?

7. **Ethical and brand boundaries are manageable.** The frameworks and experiments can be executed without damaging audience trust, brand reputation, or ethical standing. Validation: which frameworks carry unacceptable risk for a given brand or audience?

8. **Learning generalizes within a domain.** Results from experiments in one topic area transfer to related topics for the same audience. Validation: test transferability explicitly.

9. **Framework performance is stable enough over time to be useful.** Frameworks do not degrade so rapidly that the library is always stale. Validation: track performance drift.

10. **The system can be built without premature infrastructure.** The core value — framework ontology, selection, experimentation, learning — can be validated before investing in dashboards, vector databases, or multi-agent orchestration. Validation: the initial validation plan is designed to test this.

## 4. Terminology

Precise terminology is essential. Inconsistent usage leads to confused evaluation and false conclusions.

### 4.1 Content Framework

A **content framework** is a reusable structural and psychological pattern for producing content toward a specific objective for a specific audience. A framework describes:

- The objective it serves.
- The psychological mechanism it leverages.
- A structural template or sequence of elements.
- Constraints on use.
- Known evidence or lack thereof.

A framework is **not** a prompt, a template, or a checklist. It is a hypothesis about how a particular structure, combined with a particular psychological trigger, produces a particular audience response.

A framework is **more abstract than a single piece of content** and **more specific than a general principle**. It sits between "tell a story" and "write this exact post."

### 4.2 Content Objective

A **content objective** is the intended outcome of a specific content piece. Objectives are differentiated by the level of the metric hierarchy they target:

- **Awareness objective:** maximize attention and reach.
- **Engagement objective:** maximize comments, shares, saves, reactions.
- **Intent objective:** maximize profile visits, clicks, replies, DMs.
- **Conversion objective:** maximize leads, signups, sales, customers.

An objective must be specified before framework selection, because a framework optimized for attention may be poor for conversion, and vice versa.

### 4.3 Audience

An **audience** is a defined group of people characterized by relevant attributes for content response: demographics, interests, expertise level, existing beliefs or assumptions, relationship to the creator or brand, and platform usage patterns.

Audience is a primary input to framework selection. The same framework may be effective for one audience and ineffective or harmful for another.

For the initial validation, the audience is **technology / AI / developer professionals** — people who work in or adjacent to software development, data science, infrastructure, or AI, who consume content about these topics on professional and social platforms.

### 4.4 Psychological Mechanism

A **psychological mechanism** is a identifiable cognitive or emotional process that influences how a person responds to content. Examples include:

- Curiosity and the Zeigarnik effect (unfinished patterns create tension).
- Identity reinforcement and identity threat.
- Social proof and conformity.
- Loss aversion and scarcity.
- Surprise and prediction error.
- Authority and expertise deference.
- Narrative transportation.
- Cognitive dissonance.
- Reactive devaluation.

A framework's attributed mechanism is a hypothesis. It may be correct, partially correct, or incorrect. Mechanisms are attributed at the framework level to enable comparison and composition, but attribution is revisable based on evidence.

### 4.5 Hook

A **hook** is the initial element or sequence that captures attention and creates a reason to continue. A hook is audience-dependent and mechanism-dependent. A framework may suggest hook types, but the specific hook is a content-level decision.

### 4.6 Content Pattern

A **content pattern** is a recurring surface-structure element — a headline shape, a visual arrangement, a sequence of beats. Patterns are more concrete than frameworks. A framework may be realized through multiple patterns.

Distinguishing patterns from frameworks prevents the error of treating a specific format (e.g., "numbered list post") as a framework when its effectiveness depends on underlying mechanism, not format alone.

### 4.7 Experiment

An **experiment** is a content publication with documented inputs (framework, variant, topic, audience, objective, prediction) and measured outputs (metrics, qualitative reactions), designed so that its results can be attributed — with known confidence — to the framework being tested.

An experiment is the unit of learning. Experiments are not merely posts; they are posts instrumented for evaluation.

### 4.8 Variant

A **variant** is a specific instantiation of a framework, differing in a controlled way from other variants of the same framework. Variants may differ in hook, visual, tone, length, or degree of a property (e.g., degree of controversy), holding the framework constant, to test whether the framework's effect is sensitive to that property.

### 4.9 Prediction

A **prediction** is a pre-execution estimate of the likely outcome range for a given experiment, expressed in terms of the metric hierarchy appropriate to the objective. Predictions are attributed to a framework or framework combination and a specific context.

Predictions are the basis for learning: comparing predicted to actual outcomes is the core feedback signal.

### 4.10 Outcome

An **outcome** is the measured result of an experiment, recorded against the metric hierarchy. Outcomes are platform- and time-dependent and must be attributed with appropriate caution.

### 4.11 Framework Performance

**Framework performance** is the observed effectiveness of a framework, in a given audience-context, measured against the relevant objective, aggregated across experiments. Performance is always conditional: a framework's performance for audience A on platform X for objective Y may differ from its performance for audience B on platform Z for objective W.

### 4.12 Framework Confidence

**Framework confidence** is a qualitative or quantitative assessment of how much evidence supports the belief that a framework performs as characterized in a given context. Confidence is distinct from performance: a framework can have high measured performance in a small sample (low confidence) or moderate performance in a large sample (higher confidence).

Confidence levels are defined in Section 5.

### 4.13 Framework Discovery

**Framework discovery** is the process by which the system identifies candidate new frameworks from patterns across experiments — particularly from outliers and cross-experiment patterns — abstracts them into a framework description, and subjects them to testing.

Discovery is what distinguishes a learning system from a static library. Without discovery, the system can only select among known frameworks; with discovery, it can expand the library.

### 4.14 Framework Evolution

**Framework evolution** is the revision of an existing framework's description, constraints, or scoring based on accumulated evidence. Evolution may include:

- Tightening or loosening constraints.
- Adjusting the attributed mechanism.
- Adding or removing variants.
- Changing the confidence level.
- Retiring the framework.

Evolution is not the same as replacement. A framework can evolve without becoming a different framework.

### 4.15 Framework Composition

**Framework composition** is the intentional combination of two or more frameworks in a single content piece, where each framework addresses a distinct layer of the intended audience response. Composition is a hypothesis that the combined effect exceeds the effect of either framework alone and that the frameworks are compatible.

Composition is not mere stacking. A genuine composition addresses different response layers; a mere stack duplicates effort or creates conflict.

### 4.16 Confidence Levels

| Level | Meaning |
|-------|---------|
| **Unvalidated** | Proposed or inherited framework with no direct experimental evidence in the target domain. May have theoretical support. |
| **Weak Evidence** | One or a small number of experiments, or indirect evidence, insufficient for reliable prediction. |
| **Promising** | Multiple experiments or corroborating evidence suggesting positive effect, but sample size or controls insufficient for high confidence. |
| **Validated** | Sufficient experiments with appropriate controls, consistent results, and observed effect size that supports reasonable prediction. |
| **Strongly Validated** | Large body of evidence across varied contexts within the domain, high observed consistency, and tracked prediction accuracy that confirms reliability. |

These levels are domain- and objective-conditional. A framework strongly validated for engagement with audience A may be unvalidated for conversion with audience B.

## 5. Framework Taxonomy

The initial framework library is organized by the primary objective the framework serves. Frameworks may serve multiple objectives and may be used in combination; the category indicates the primary use, not an exclusive property.

Frameworks in this library are **initial hypotheses**, not established truths. Their inclusion reflects a reasonable basis — theoretical, anecdotal, or evidence-based — for testing, not a claim of validated effectiveness.

### 5.1 Engagement Frameworks

---

## 15. Agent Architecture — Agent-First, Instruction-Driven

### 15.1 Design Philosophy

The system is agent-first and instruction-driven, not application-orchestrated. The agent reads files — frameworks, skills, playbooks, experiments — and reasons through the workflow. There is no hard-coded orchestration layer, no services, no database, no API server, no MCP interface at V1.

This architecture is inspired by the OpenMontage philosophy: the agent is the orchestrator; files contain the knowledge and instructions; tools provide capabilities. The intelligence lives in the files, not in code.

```
Agent + content knowledge + frameworks + pipelines + research → content
```

### 15.2 Role of Each Component

**Human**
- Defines the content objective, audience, topic, platform, and constraints.
- Approves or rejects the agent's recommendations.
- Publishes content (or delegates publishing).
- Records experiments after publishing.

**Agent**
- Reads the relevant pipeline from `playbooks/`.
- Reads the framework library in `frameworks/`.
- Reads the relevant skills from `skills/`.
- Researches the topic if needed.
- Selects and combines frameworks based on objective, audience, topic, platform, and constraints.
- Generates content concepts using the selected framework(s).
- Critiques the concepts against framework fidelity, audience fit, objective alignment, credibility, and risk.
- Presents recommendations for human approval.
- Reads past experiments from `experiments/` to inform selection and discovery.

**Framework Library (`frameworks/`)**
- Contains 37 YAML documents across 4 categories.
- Each document is knowledge the agent reasons with, not a template the agent fills in.
- Frameworks include `agent_notes` fields that guide agent reasoning — when to use, when to avoid, what to verify.

**Skills (`skills/`)**
- Contains agent-readable workflow instructions: framework-selection, engagement-engineering, content-generation, content-critique, framework-discovery.
- Skills are instructions the agent follows, not code the agent executes.

**Playbooks (`playbooks/`)**
- Contains pipeline definitions: high-engagement.yaml, high-conversion.yaml, authority.yaml.
- Each pipeline defines the stages an agent should work through for a given content objective.
- Pipelines are YAML, not code. They describe the process; the agent executes the process by reading skills and frameworks.

**Research (`research/`)**
- Contains psychology.md, persuasion.md, experimentation.md, sources.md.
- Provides the agent with grounding in the mechanisms and evidence behind the frameworks.

**Experiments (`experiments/`)**
- Contains experiment records — files documenting inputs, predictions, results, observations, lessons.
- Over time, these become the learning layer the agent reads to improve selection and propose new frameworks.

**Schemas (`schemas/`)**
- Contains framework.schema.md and experiment.schema.md.
- Define the machine-readable structure of frameworks and experiments.

### 15.3 What Is Not Built at V1

- No application orchestrator or services.
- No database.
- No API.
- No MCP server.
- No autonomous publishing.
- No ML models or statistical optimization.
- No vector database.
- No complex dashboard.

### 15.4 What Is Built at V1

- Framework library (YAML) — done.
- Skills (Markdown) — done.
- Playbooks (YAML) — done.
- Research notes (Markdown) — done.
- Experiment recording template and schema — done.
- AGENTS.md — the file that tells the agent how to use this repository.
- Updated specification reflecting this architecture.

### 15.5 Human Approval Gate

At V1, the agent does not publish autonomously. The agent presents content concepts and recommendations to the human. The human approves, edits, or rejects. This preserves human judgment and prevents the agent from publishing low-quality or risky content.

The approval gate is not a temporary convenience. It is a design decision: the system learns from human choices as well as from experimental outcomes. The human's rejections and edits are data about what the agent got wrong.

---

## 16. Refactored Component Model

The component model from Section 15.2 replaces the service-oriented model described earlier in this document. The earlier model — Framework Selector service, Framework Generator service, Critic service, Learning service, Database, API, MCP server — is not built at V1.

The refactored model is:

```
Human
  ↓
Agent (reads files, reasons, generates, critiques, presents)
  ↓
Human approves or rejects
  ↓
Human publishes (or delegates)
  ↓
Agent or human records experiment
  ↓
Agent reads experiments for learning and discovery
  ↓
Loop repeats
```

Each cycle, the agent:
1. Reads the pipeline for the objective.
2. Reads the frameworks relevant to the objective, audience, topic, and platform.
3. Reads the skills relevant to the stage.
4. Reasons through the selection, generation, and critique.
5. Presents to the human.
6. After publishing, records or reviews the experiment.

The agent does not need a "Framework Selector service" because it can read and reason about the framework library directly. It does not need a "Critic service" because it can apply the content-critique skill to its own output. It does not need a "Learning service" because the experiments are files it can read.

The intelligence is in the files. The reasoning is in the agent.

---

## 17. Refactored Experiment System

The experiment system is unchanged in purpose but simplified in implementation. Experiments are files, not database records. The agent reads them to learn.

### 17.1 Experiment Record

An experiment record is a file in `experiments/` following the experiment schema. At minimum, it contains:

```yaml
experiment_id: <unique identifier>
date: <date>
platform: <platform>
audience: <audience description>
objective: <objective>
topic: <topic>
framework: <framework name>
framework_variant: <variant, if any>
framework_combination: <combined frameworks, if any>
hook: <hook type and approach>
visual_strategy: <visual approach>
prediction:
  <metric>: <predicted range or value>
actual_results:
  <metric>: <actual value>
qualitative_reactions: <observations>
lessons: <what was learned>
```

### 17.2 Learning from Experiments

The agent reads experiment records when:
- Selecting frameworks for a new piece (to inform selection based on past results).
- Critiquing its own predictions (to calibrate prediction accuracy).
- Proposing new frameworks (to identify patterns across experiments).

The learning is not automated statistical inference. It is the agent reading files and reasoning about patterns. At V1, this is sufficient. If the experiment corpus grows large and patterns become hard to detect by reading, the system can add structured analysis tools in a later phase.

### 17.3 Experiment Naming

Experiments are named with a date and descriptor:

```
experiments/
├── 2026-08-28-linux-windows-identity-conflict.md
├── 2026-09-02-ai-coding-agents-contrarian.md
└── ...
```

Or, if YAML is preferred:

```
experiments/
├── 2026-08-28-linux-windows.yaml
├── 2026-09-02-ai-coding-agents.yaml
└── ...
```

---

## 18. Refactored Framework Discovery

Framework discovery is unchanged in purpose — the system should be able to propose new frameworks from experiment patterns — but simplified in implementation.

### 18.1 Discovery Process

1. The agent reads experiment records, looking for patterns — outliers, recurring combinations, unexpected successes or failures.
2. When a pattern suggests a candidate new framework, the agent drafts a framework spec using the framework schema.
3. The agent presents the proposed framework to the human with the pattern evidence and a suggested test.
4. The human approves, modifies, or rejects the proposal.
5. If approved, the framework is added to the library as a YAML file with `status: Proposed` and `confidence: Unvalidated`.
6. The framework is tested in future experiments. If it performs well, its status and confidence are updated.

### 18.2 Discovery Skill

The `skills/framework-discovery.md` skill guides the agent through this process. It defines when discovery is triggered, how to evaluate patterns, how to draft a framework spec, and when not to propose a new framework.

### 18.3 Discovery Is Not Automated

At V1, discovery is not an automated process that runs in the background. It is a reasoning process the agent engages in when it observes patterns in experiments. The agent proposes; the human disposes. This keeps discovery grounded in human judgment and prevents the system from proliferating weak frameworks.

---

## 19. MCP Architecture Evaluation

### 19.1 MCP Is Not the System

MCP (Model Context Protocol) is not the content framework intelligence system. MCP is a possible standardized tool interface between the agent and external capabilities. It is infrastructure, not the core value.

### 19.2 When MCP Is Useful

MCP may be useful when the system needs to interact with external tools or services in a standardized way. Potential MCP tools include:

- `search_frameworks()` — search the framework library by objective, mechanism, or tag.
- `get_framework(name)` — retrieve a single framework document.
- `compare_frameworks(names)` — compare two or more frameworks on specified dimensions.
- `create_experiment(record)` — record a new experiment.
- `get_performance_history(framework)` — retrieve past experiment results for a framework.
- `analyze_results()` — analyze experiment results for patterns.
- `propose_framework(spec)` — propose a new framework for human review.
- `validate_framework(spec)` — validate a framework document against the schema.

### 19.3 What Should Remain Internal

The following should remain internal agent reasoning, not exposed as MCP tools:

- Framework selection reasoning — the agent reasons through the framework library using skills and the selection skill. This is not a tool call; it's reasoning.
- Content generation — the agent generates content using frameworks and skills. This is not a tool call.
- Critique — the agent critiques content using the critique skill. This is not a tool call.
- Discovery reasoning — the agent identifies patterns and proposes frameworks by reading experiments. This is not a tool call.

MCP tools should expose capabilities that benefit from standardization or external access, not the core reasoning processes.

### 19.4 When to Add MCP

Add MCP only when:
- There is a demonstrated need for external tool access that benefits from standardization.
- There is a demonstrated need for other agents or systems to access the framework library or experiment data.
- The underlying system has been validated and the core loop is functioning.

Do not build MCP infrastructure before the system has proven its value. The framework library, skills, playbooks, and experiment files are sufficient for V1.

---

## 20. Research Quality Standards

### 20.1 Skepticism as a Default

Be skeptical. Do not claim:

> "This is proven to go viral."

Instead use:

> "This hypothesis predicts X because Y. Evidence currently available: Z."

### 20.2 Knowledge Classification

Separate knowledge into four categories:

- **Known** — established fact or widely accepted principle with strong evidence.
- **Supported** — reasonable evidence exists, but not definitive.
- **Hypothesized** — plausible but not yet tested or supported by direct evidence.
- **Unknown** — not enough information to classify.

Every framework, mechanism attribution, and claim should be classified accordingly.

### 20.3 Uncertainty Explicit

Identify uncertainty explicitly. If a framework's effectiveness depends on a variable that has not been tested, say so. If a mechanism attribution is a hypothesis, label it as a hypothesis. Do not bury uncertainty in caveats at the end.

### 20.4 Sources

Use credible sources where possible. Distinguish:

- **Research-backed principle** — supported by credible studies or established theory.
- **Marketing folklore** — widely repeated but not well-supported.
- **Our hypothesis** — our own claim, not yet tested.

---

## 21. Deliverables

The repository at `adaptive-content-framework-system/` contains:

```
adaptive-content-framework-system/
├── README.md
├── adaptive-content-framework-system.md    # This specification
├── AGENTS.md                               # Agent instructions
├── roadmap.md                              # Foundation summary
│
├── frameworks/
│   ├── engagement/                         # 10 YAML frameworks
│   ├── conversion/                         # 10 YAML frameworks
│   ├── authority/                          # 9 YAML frameworks
│   └── storytelling/                       # 7 YAML frameworks
│
├── skills/
│   ├── framework-selection.md
│   ├── engagement-engineering.md
│   ├── content-generation.md
│   ├── content-critique.md
│   └── framework-discovery.md
│
├── playbooks/
│   ├── high-engagement.yaml
│   ├── high-conversion.yaml
│   └── authority.yaml
│
├── experiments/
│   └── README.md
│
├── research/
│   ├── psychology.md
│   ├── persuasion.md
│   ├── experimentation.md
│   └── sources.md
│
└── schemas/
    ├── framework.schema.md
    └── experiment.schema.md
```

All framework YAMLs include `agent_notes` fields. All schemas include agent-reasoning guidance. The specification has been updated to reflect the agent-first architecture.

---

*End of specification.*
