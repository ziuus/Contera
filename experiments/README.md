# Experiments

This directory is the record of content experiments run by the Adaptive Content Framework Intelligence System.

## Purpose

Experiments are the unit of learning. Each experiment is a content publication instrumented to evaluate a framework, variant, or combination — with documented inputs (framework, prediction) and measured outputs (metrics, qualitative reactions).

The goal is not to maximize individual post performance. The goal is to build a body of evidence about which framework characteristics correlate with desired outcomes for a specific audience, and to calibrate the system's prediction accuracy.

## Structure

Each experiment is recorded as a document following the experiment schema defined in `schemas/experiment.schema.md`.

Suggested file naming:

```
experiments/
├── exp-001-topic-framework-date.md
├── exp-002-...
└── ...
```

Or, if using YAML:

```
experiments/
├── exp-001.yaml
├── exp-002.yaml
└── ...
```

Choose one format and use it consistently. Markdown is recommended for readability; YAML is recommended for machine readability.

## What to Record

For each experiment, record:

1. **Experiment ID and date.**
2. **Platform and audience.**
3. **Content objective** (awareness, engagement, intent, conversion — match the metric target).
4. **Topic.**
5. **Framework and variant** used.
6. **Framework combination** if multiple frameworks were composed.
7. **Hook and visual strategy.**
8. **Prediction** — what outcome range was expected, in terms of the metric hierarchy.
9. **Actual results** — metrics at a consistent time window, from a consistent source.
10. **Qualitative reactions** — comments, replies, sentiment, notable observations.
11. **Lessons learned** — what this experiment suggests about the framework, the prediction, the audience, or the next experiment.

## Metric Levels

Use the metric hierarchy defined in the spec:

- **Level 1 — Attention:** impressions, reach, view rate.
- **Level 2 — Engagement:** comments, shares, saves, reactions.
- **Level 3 — Intent:** profile visits, link clicks, replies, DMs.
- **Level 4 — Outcome:** leads, signups, sales, customers.

Record metrics at the level appropriate to the objective. Do not optimize for comments alone when the objective is conversion.

## Prediction Record

Every experiment should include a prediction. Predictions are the basis for learning — comparing predicted to actual is the core feedback signal.

Record:

- The predicted outcome range (not a single number; a range with reasoning).
- The reasoning behind the prediction.
- The confidence level of the prediction.

## Analysis Standards

After recording results:

1. Compare predicted to actual.
2. Note surprises — results that were better or worse than predicted.
3. Identify possible confounders — timing, distribution, topic effects, platform state, audience factors.
4. Note qualitative patterns — recurring themes in comments, unexpected reactions, sentiment shifts.
5. Record what this experiment suggests about the framework and about the next experiment.

## Anti-Patterns

- **Publishing without a prediction.** The experiment becomes a data point without a learning signal.
- **Optimizing for the wrong metric.** Comments when the objective is conversion.
- **Cherry-picking results.** Reporting only the experiments that "worked."
- **Over-interpreting a single experiment.** One result is a signal, not a conclusion.
- **Ignoring confounders.** Attributing all outcome variation to the framework.
- **Not recording qualitative reactions.** Missing the source of framework discovery.

## How to Use This Directory

- **For the Framework Librarian:** scan experiment records for framework performance patterns.
- **For the Performance Analyzer:** compare predicted vs. actual across experiments.
- **For the Discovery Engine:** look for outliers, recurring combinations, and unexpected patterns.
- **For the human operator:** review experiments periodically to assess whether the system is learning and whether the framework library is improving.

## Status

This directory is initially empty. Experiments will be added as the validation phase begins.

See `roadmap.md` for the validation plan and experiment targets.
