# Research — Experimentation Methodology

*Principles for designing, running, and analyzing content experiments, drawn from A/B testing, growth experimentation, and scientific methodology.*

---

## 1. What Makes a Content Experiment Valid

A content experiment is valid to the extent that:

1. **The input is documented.** Framework, variant, topic, audience, objective, hook, visual strategy, prediction — all recorded before publication.
2. **The output is measurable.** Metrics are recorded at a consistent time window, from a consistent source, with known limitations.
3. **Confounders are acknowledged.** Timing, distribution, prior audience size, platform state, and other external factors are noted where possible.
4. **The sample size is sufficient for the claim being made.** A single experiment can suggest direction but not establish generalizability.
5. **The result is attributable with known confidence.** We know what we can and cannot conclude from the experiment.

---

## 2. Controls and Comparisons

The strongest experiments include some form of comparison:

- **Framework vs. framework.** Two pieces using different frameworks for similar topic/audience/objective.
- **Variant vs. variant.** Two pieces using the same framework with one variable changed (hook, visual, degree of controversy).
- **Framework vs. baseline.** A framework piece compared to a non-framework or generic piece.

Comparisons are not always feasible — publishing cadence, audience size, and practical constraints may limit the ability to run paired experiments. When comparisons are not feasible, single experiments are still useful for prediction calibration and pattern detection, but their evidentiary value is lower.

---

## 3. Metric Selection

The metric hierarchy (Section 12 of the spec) defines four levels:

- **Level 1 — Attention:** impressions, reach, view rate.
- **Level 2 — Engagement:** comments, shares, saves, reactions.
- **Level 3 — Intent:** profile visits, link clicks, replies, DMs.
- **Level 4 — Outcome:** leads, signups, sales, customers.

The optimization target must match the objective. Optimizing for comments when the objective is conversion is a category error.

---

## 4. Prediction and Calibration

Every experiment should include a prediction — a pre-execution estimate of the likely outcome range. Predictions serve three purposes:

1. **They force explicit reasoning.** The predictor must articulate why they expect a particular outcome.
2. **They enable calibration.** Comparing predicted to actual over time measures the system's predictive competence.
3. **They distinguish luck from skill.** A single successful experiment is ambiguous; a series of accurate predictions is evidence of understanding.

Prediction accuracy is a system-level metric, distinct from content performance. A system can have accurate predictions even when some content underperforms, and vice versa.

---

## 5. Statistical Cautions

- **Small sample sizes are the norm.** Content experiments on a single platform with a modest audience will have small samples relative to the noise in the system. Interpret results as directional signals, not definitive conclusions.
- **Multiple comparisons inflate false positives.** If you test many frameworks and many variants, some will appear to work by chance. Track this and avoid over-interpreting single results.
- **Correlation is not causation.** A framework that coincides with high performance may not be the cause. Confounders (topic, timing, visual, hook, audience state) must be considered.
- **Selection bias.** If you only publish frameworks you believe will work, the results will be biased toward your beliefs. The system should include some exploration — testing frameworks you are less confident about.
- **Platform effects.** Algorithm changes, distribution anomalies, and timing effects can dominate framework effects. The system must track platform state and interpret results with caution.

---

## 6. Qualitative Data

Quantitative metrics are necessary but not sufficient. Qualitative reactions — comments, replies, DMs, sentiment — provide context that metrics alone do not. The experiment record should capture qualitative observations where available.

Qualitative data is harder to aggregate and compare than quantitative data, but it is often the source of framework discovery — a pattern of unexpected comments may reveal a framework effect that metrics alone would miss.

---

## 7. Documentation Standards

Every experiment record should answer:

- What was the objective?
- What framework and variant were used?
- What was the topic and audience?
- What was the prediction?
- What were the results, and when were they measured?
- What qualitative reactions were observed?
- What was learned?
- What should change in the framework, the selection, or the next experiment?

The experiment schema in `schemas/experiment.schema.md` defines the standard fields.

---

## 8. Throughput and Cadence

The realistic experiment throughput depends on:

- Publishing cadence on the chosen platform.
- Audience size and measurement reliability.
- Available content creation capacity.
- willingness to publish exploration experiments (frameworks with low confidence).

The initial validation plan targets 30-50 experiments. The time to complete this depends on cadence. If the cadence is one piece per week, the validation phase takes 30-50 weeks. If higher, it takes less. The plan should be realistic about cadence and not assume a pace that will not be sustained.

---

## 9. What to Do With Results

Results feed three processes:

1. **Framework performance update.** Update the performance history and confidence for the framework used.
2. **Prediction calibration.** Update the prediction accuracy record.
3. **Pattern detection.** Scan for patterns across experiments — outliers, recurring combinations, unexpected results — that may suggest framework evolution or discovery.

Results do not immediately change the library. They accumulate until a threshold of evidence justifies a revision. The threshold is a judgment call, not a fixed number, but it should be made explicit per framework.
