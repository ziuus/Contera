# Adaptive Content Framework Intelligence System — Foundation Summary

**Date:** August 2026
**Status:** Research foundation complete. Validation phase pending.

---

## 1. What Was Discovered

### 1.1 The Problem Is Real and Under-Served

Content creation remains largely artisanal. The gap between intent and outcome is persistent, and current approaches — intuitive creation, formula copying, A/B testing of surface variables, algorithm chasing, expert prescription — do not provide a systematic, repeatable method for selecting frameworks, executing, measuring, and learning.

The absence is not a missing prompt library. It is a missing **closed-loop system** whose object of improvement is the set of content frameworks itself.

### 1.2 Frameworks Are a Useful Abstraction

Treating reusable content patterns as "frameworks" — objects with objective, psychological mechanism, structure, constraints, and evidence level — provides a workable intermediate level of abstraction between vague principles and specific templates. This level is what makes selection, comparison, composition, and evaluation possible.

### 1.3 The Taxonomy Organizes by Objective, Not Surface Form

The initial library is organized into four categories by the primary objective each framework serves:

- **Engagement** — attention, interaction, discussion
- **Conversion** — moving the audience toward a commitment or action
- **Authority** — establishing or reinforcing expertise and credibility
- **Storytelling** — narrative engagement and connection

This is intentional. The same surface form (e.g., a numbered list) can serve different objectives; what matters for selection is the objective, not the form.

### 1.4 Most Frameworks Are Untested in the Target Domain

The library contains 36 frameworks across four categories. Virtually all are classified as **Unvalidated** or **Promising** for the target domain (technology / AI / developer professionals). A few have stronger general evidence (social proof, risk reversal, case study, PAS), but none have been tested in the specific audience-context that the validation plan targets.

This is not a weakness of the library; it is the reason for the validation plan. The library is a set of hypotheses, not a set of conclusions.

### 1.5 Psychological Mechanisms Are Attributable but Need Validation

The system attributes psychological mechanisms to frameworks (curiosity, identity conflict, social proof, loss aversion, prediction error, narrative transportation, etc.). These attributions are based on established psychology but have not been validated against actual content performance in the target domain.

The risk is that mechanism attributions become post-hoc storytelling rather than predictive tools. The experiment system is designed to test this.

### 1.6 Composition Is a Hypothesis, Not a Given

Combining frameworks is assumed to be useful when frameworks address different response layers, but over-composition degrades execution clarity. This is a hypothesis that the validation plan should test, not an assumption to build infrastructure around.

### 1.7 Discovery Is the High-Value Unknown

The ability to discover new frameworks from experiment patterns is what distinguishes a learning system from a static library. Whether this is feasible in practice — whether meaningful patterns emerge from 30-50 experiments — is an open question that the validation plan is designed to answer.

---

## 2. The Strongest Initial Frameworks

Based on theoretical strength, general evidence, and relevance to the target audience, the following frameworks are the strongest initial candidates for the validation plan:

### Engagement

1. **Contrarian** — Strong theoretical basis (cognitive dissonance, prediction error). Well-suited to technical audiences that value re-examination of assumptions. Medium execution difficulty. Risk: backlash if the challenge is perceived as shallow or hostile.

2. **Curiosity Gap** — High-confidence mechanism (Loewenstein, Zeigarnik). Works well as a hook. Low risk. Weakness: effect on downstream outcomes depends on what follows the hook.

3. **Counterintuitive Insight** — High-confidence mechanism when the insight is correct. Strong fit for educational audiences. Risk: correctness. A wrong counterintuitive claim damages credibility.

### Conversion

4. **Problem → Agitation → Solution (PAS)** — One of the most durable conversion frameworks. Well-understood mechanism. Strong fit when the audience has a recognized problem. Risk: perceived fear-mongering if agitation is overdone.

5. **Case Study** — Broadly effective across B2B and professional audiences. Combines evidence with narrative. Risk: unrepresentative or cherry-picked cases.

6. **Risk Reversal** — Strongly validated in conversion contexts. Mechanism (loss aversion) is robust. Risk: fake or unenforceable guarantees destroy trust.

### Authority

7. **Original Insight** — High potential, high cost. Establishes distinctive authority if the insight is real and valuable. Risk: shallow or wrong insights damage credibility more than they help.

8. **Research Breakdown** — Strong fit for technical audiences that value evidence. Builds authority through demonstrated rigor. Risk: misreading or Oversimplified analysis.

9. **Data-Driven Revelation** — High potential for attention and authority simultaneously. Risk: data quality and interpretation.

### Storytelling

10. **Story → Lesson** — Classic narrative structure with a clear payoff. Strong for building receptivity. Risk: stories that feel padded or inauthentic.

11. **Failure → Insight** — Trust-building through honesty. Strong fit for technical/learning audiences. Risk: failures that feel performative or self-indulgent.

---

## 3. Major Uncertainties

### 3.1 Audience-Specific Rankings

Do framework rankings differ meaningfully across audience segments? The hypothesis says yes, but this is untested. The validation plan should compare results across sub-segments if sample size permits.

### 3.2 Execution Quality Confounds

If execution quality varies across experiments, framework effects are confounded. The validation plan must hold execution quality roughly constant or measure it, or the results will be ambiguous.

### 3.3 Platform and Timing Effects

Are measured outcomes attributable to the framework or to distribution, timing, algorithm state, or prior audience size? The validation plan must track these variables and interpret results with appropriate caution.

### 3.4 Prediction Accuracy

Can the system predict outcomes better than chance? This is the core competence claim. The validation plan must track prediction accuracy separately from raw performance.

### 3.5 Discovery Feasibility

Will 30-50 experiments produce enough signal to identify patterns that justify proposing new frameworks? Or will the noise be too high? This is unknown and is one of the most important questions the validation plan should answer.

### 3.6 Composition Effectiveness

Does combining frameworks produce synergistic effects, or does it degrade execution clarity? The validation plan should include some composed experiments to test this.

### 3.7 Ethical and Brand Boundaries

Which frameworks carry unacceptable risk for the specific brand or audience? The system should assess this before recommending high-risk frameworks like tribalism.

### 3.8 Generalizability

Do results from one topic area transfer to related topics for the same audience? The validation plan should test transferability explicitly.

---

## 4. The Proposed Architecture

### 4.1 Component Model

```
Research Agent          — gathers and evaluates sources; updates research notes.
Framework Librarian     — maintains the framework library; versioning, metadata, status.
Framework Selector      — scores and ranks frameworks for a given objective/audience/context.
Content Generator       — produces content from a selected framework with sufficient fidelity.
Critic                  — reviews generated content against framework constraints before publishing.
Experiment Manager      — records experiment design, inputs, prediction, and results.
Analytics Collector     — gathers platform metrics and qualitative reactions.
Performance Analyzer    — compares predicted vs. actual; updates framework performance data.
Framework Discovery Engine — analyzes experiment patterns; proposes new frameworks.
Learning Engine         — coordinates updates across the library based on analysis results.
Knowledge Store         — persistent storage for frameworks, experiments, performance, research.
```

### 4.2 Data Flow

```
CONTENT OBJECTIVE
        ↓
TARGET AUDIENCE
        ↓
DESIRED REACTION
        ↓
CONTEXT / PLATFORM
        ↓
CANDIDATE FRAMEWORKS  (Framework Selector → Librarian)
        ↓
FRAMEWORK SCORING    (Selector applies scoring model)
        ↓
SELECT / COMBINE     (decision; composition if appropriate)
        ↓
GENERATE             (Content Generator uses framework)
        ↓
CRITIQUE              (Critic checks constraints, quality)
        ↓
TEST                 (publish; Experiment Manager records)
        ↓
METRICS              (Analytics Collector gathers)
        ↓
OUTCOME ANALYSIS     (Performance Analyzer: predicted vs. actual)
        ↓
FRAMEWORK EVALUATION (update performance, confidence, status)
        ↓
KNOWLEDGE UPDATE     (Librarian persists; Discovery Engine scans for patterns)
        ↓
BETTER FUTURE SELECTION
```

### 4.3 State Management

State is divided into:

- **Framework library** — versioned documents with metadata, status, performance history.
- **Experiment records** — immutable records of each experiment's inputs and outputs.
- **Performance data** — aggregated per-framework, per-audience, per-objective, with provenance.
- **Research notes** — sourced research, evidence notes, source quality assessments.
- **Scoring configuration** — weights and dimensions, adjustable without code changes.

---

## 5. What Should Be Built First

### 5.1 Priority Order

1. **Framework library (YAML documents + schema).** Done. 40 frameworks across 4 categories, each with the full schema. This is the foundation.

2. **Experiment schema and recording template.** Done. The experiment schema defines what to record; the template makes it practical.

3. **Scoring model specification.** Done in the spec (Section 6). Weights are configurable; dimensions are defined. The next step is to operationalize it — make it computable so the selector can rank frameworks for a given input.

4. **Selection logic (simple, not infrastructured).** A function that takes objective, audience, desired reaction, context, and a framework library, and returns ranked candidates with scores and reasoning. Start simple: rule-based filtering plus weighted scoring. No vector database, no ML.

5. **Experiment execution template.** A template for designing and recording a single experiment — inputs, prediction, post-execution results, analysis. Make it easy to use so experiments actually get recorded.

6. **Performance tracking (simple aggregation).** Aggregate per-framework results across experiments. Track predicted vs. actual. Compute basic accuracy metrics. No dashboard yet — a table or summary is enough.

7. **Discovery scan (manual-first, then automated).** Periodically review experiment results for patterns — outliers, recurring combinations, unexpected successes. Propose new frameworks manually at first. Automate the scan only after the pattern is understood.

### 5.2 What "Built" Means at This Stage

Built means: a person (or agent) can take an objective, audience, and context, select a framework using the library and scoring model, generate content, publish it as an experiment, record results, and update the library. It does not mean: dashboards, autonomous publishing, ML models, vector databases, or multi-agent orchestration.

---

## 6. What Should Explicitly NOT Be Built Yet

### 6.1 Do Not Build

- **A dashboard.** A summary table or document is sufficient for the validation phase. Build a dashboard only if it becomes a genuine bottleneck.
- **Autonomous publishing.** The system should recommend and record, not publish autonomously, at least until the selection and prediction competence is validated.
- **Complex ML models.** Start with weighted scoring and rule-based filtering. If evidence shows that more complex models would help, add them later. Do not premeditate complexity.
- **Vector databases.** The framework library is small enough for direct search and scoring. Add vector search only if scaling or semantic retrieval becomes a demonstrated need.
- **MCP infrastructure.** MCP may be useful later as a standardized interface between the agent and external capabilities (search, analytics, publishing). Do not build MCP infrastructure before the underlying system is validated. The capability set can be defined as plain functions or tools first.
- **Multi-agent orchestration.** A single agent with the right tools and logic can execute the full loop at this scale. Add orchestration only if the workload or complexity justifies it.
- **Cross-platform aggregation infrastructure.** Start with one platform. Add others when there is evidence that cross-platform learning is valuable and feasible.
- **Real-time feedback loops.** Batch analysis is fine for the validation phase. Real-time loops add complexity and should be justified by a demonstrated need.

### 6.2 Why These Are Deferred

Each deferred item is a potential amplification of a system whose core value is not yet validated. Building them prematurely risks:

- Investing in infrastructure for a system that may not work as hypothesized.
- Adding complexity that obscures whether the core loop is functioning.
- Creating components that are difficult to change when the underlying model is revised based on evidence.

The principle: validate the loop first, then amplify it.

---

## 7. The Minimum Viable Experiment

### 7.1 Scope

- **Audience:** Technology / AI / developer professionals (the defined target audience).
- **Platform:** One primary platform (e.g., LinkedIn or X, whichever is the primary content surface for the audience).
- **Duration:** Enough to complete 30-50 experiments, which will depend on publishing cadence.
- **Frameworks in scope:** A subset of the library — the strongest candidates plus a sampling of others for comparison. Not all 40 frameworks need to be tested in the first phase.

### 7.2 Experiment Design

For each experiment:

1. **Define inputs:** objective, audience (sub-segment if applicable), topic, framework, variant (if testing a property), hook, visual strategy, prediction.
2. **Record prediction:** what outcome range is expected, in terms of the metric hierarchy appropriate to the objective.
3. **Publish.**
4. **Record results:** platform metrics at a consistent time window, qualitative reactions if available.
5. **Analyze:** compare predicted to actual. Note surprises, failures, qualitative patterns.
6. **Update:** adjust framework performance data, confidence, and any proposed revisions.

### 7.3 Variables to Cover

Vary across experiments:

- Framework (primary variable)
- Topic (to test generalizability within the domain)
- Hook (to test whether hook affects outcome independently of framework)
- Visual strategy (where applicable)
- Degree of controversy or identity trigger (to test sensitivity)
- Audience sub-segment (if identifiable)
- Content objective (attention vs. engagement vs. intent vs. conversion)

### 7.4 Success Criteria for the Phase

The phase is successful if it produces:

1. **A body of instrumented experiments** with recorded inputs, predictions, and outcomes.
2. **Evidence about which framework characteristics correlate with desired outcomes** for the target audience — even if preliminary.
3. **A prediction accuracy estimate** — can the system predict better than chance?
4. **At least one candidate for framework evolution** — a revision to an existing framework based on evidence.
5. **At least one candidate for framework discovery** — a pattern across experiments that suggests a new framework, even if not yet validated.
6. **A clear read on whether the core loop is viable** — whether framework selection, execution, measurement, and learning can be done systematically enough to justify further investment.

The phase is not successful merely if some posts perform well. The goal is learning about frameworks, not maximizing individual post performance. Performance is data for learning, not the objective of the phase.

---

## 8. Open Questions for the Next Decision

Before building the operational layer (selection logic, experiment execution, performance tracking), resolve:

1. **Who executes the experiments?** A person, an agent, or a combination? This affects the design of the execution template and the degree of automation appropriate.

2. **What is the realistic experiment throughput?** How often can content be published to the target platform? This determines how long the validation phase will take and whether the sample size will be sufficient.

3. **Which platform metrics are available and reliable?** What can actually be measured at the end of each experiment? This affects which frameworks can be properly evaluated.

4. **What are the brand and ethical boundaries?** Which frameworks are off-limits or high-risk for this specific context? The scoring model should encode these as hard constraints.

5. **What does "good enough" selection look like?** Is the bar "better than random," "better than intuitive," or something more specific? This affects how the validation phase interprets its results.

---

## 9. Immediate Next Steps

1. **Agent-first execution.** Use `AGENTS.md`, `skills/`, and `playbooks/` with an AI coding agent to execute initial content research, framework selection, generation, and critique.

2. **Conduct initial 30-50 controlled experiments.** Select initial framework candidates, generate concepts using the agent pipeline, record predicted outcomes, publish, and record actual outcomes in `experiments/`.

3. **Evaluate learning loop.** Assess whether the agent-driven framework selection and post-hoc experiment recording produce measurably better content decisions over time.

4. **Iterate frameworks & skills.** Refine `agent_notes` in framework YAMLs and update markdown skills based on experiment evidence.

5. **Set up the experiment log.** A place to record experiments as they are run — could be a directory of experiment documents using the experiment schema, or a structured document.

6. **Run the first experiment.** Pick a strong candidate framework, define inputs and prediction, publish, record, analyze. Use it to validate the process end-to-end before scaling to 30-50.

---

*This summary closes the research foundation phase. The specification, library, schemas, and research notes are in place. The next phase is operational: make the system usable for selection, execution, measurement, and learning, then validate whether the loop works.*
