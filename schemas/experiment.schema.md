# Experiment Schema

Every content experiment is recorded as a machine-readable document conforming to this schema.

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `experiment_id` | string | Unique identifier for the experiment. Convention: `EXP-YYYY-NNN` or similar. |
| `date` | string | Date the content was published, ISO 8601 date (YYYY-MM-DD). |
| `platform` | string | Platform where the content was published (e.g., LinkedIn, X, blog, YouTube). |
| `audience` | string | Target audience for this experiment. Should match audience definitions used in framework selection. |
| `objective` | string | The content objective for this experiment. Should match one of the objective levels: awareness, engagement, intent, conversion. |
| `topic` | string | The topic or subject of the content. |
| `framework` | string | Primary framework used. Should match a framework name in the library. |
| `framework_variant` | string | Variant of the framework used, if any. |
| `framework_combination` | list of strings or string | Additional frameworks combined, if any. Empty or omitted if single-framework. |
| `hook` | string | Description of the hook used, including its type and content. |
| `visual_strategy` | string | Description of the visual approach, including format, style, and any visual frameworks used. |
| `prediction` | string | Pre-execution prediction of likely outcome, expressed in terms of the relevant metric hierarchy. Should include the basis for the prediction. |
| `actual_results` | object or string | Post-experiment measured results. Structure depends on platform and metric availability. Should reference the metric hierarchy. |
| `qualitative_reactions` | string | Qualitative observations: comments themes, reactions, sentiment, notable responses. |
| `lessons` | string | What was learned from this experiment. Should include what worked, what did not, and implications for framework knowledge. |

## Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Title or headline of the content. |
| `content_type` | string | Format of the content (e.g., text post, image, video, article, thread). |
| `duration` | string | How long the content was observed before recording results. |
| `control_or_comparison` | string | If the experiment included a comparison or control, describe it. |
| `execution_notes` | string | Notes on execution quality, deviations, or context that may affect attribution. |
| `tags` | list of strings | Tags for retrieval and grouping. |
| `framework_confidence_before` | string | Confidence level in the framework before the experiment. |
| `framework_confidence_after` | string | Confidence level in the framework after the experiment, if changed. |
| `outcome_analysis` | string | Analysis of how the outcome compares to the prediction and what it implies. |
| `prediction_accuracy` | string | Assessment of prediction accuracy: e.g., `accurate`, `over-predicted`, `under-predicted`, `wrong direction`. |
| `updated` | string | Date of last update, ISO 8601. |

## Metrics Structure

`actual_results` should be a structured object where possible, with metric names as keys and values as observed measurements. For example:

```yaml
actual_results:
  impressions: 12000
  reach: 8500
  comments: 42
  shares: 8
  saves: 15
  reactions: 210
  profile_visits: 34
  link_clicks: 12
  likes: 180
```

Where platform data is unavailable or incomplete, `actual_results` may be a qualitative summary with a note on data limitations.

## Metric Hierarchy Reference

Experiments should record metrics across the hierarchy where available:

- **Level 1 — Attention:** impressions, reach, view_rate, completion_rate
- **Level 2 — Engagement:** comments, shares, saves, reactions, likes
- **Level 3 — Intent:** profile_visits, link_clicks, replies, dms
- **Level 4 — Outcome:** leads, signups, sales, customers

The experiment's objective determines which level is primary. The system should record available metrics at all levels where possible, to enable multi-level analysis.

## File Convention

Each experiment is stored as a YAML file named `<experiment_id>.yaml` within `experiments/`.

## Validation

An experiment document is valid when:

1. All required fields are present.
2. `framework` matches a name in the framework library, or is marked as a discovery framework with a note.
3. `objective` is one of the defined objective levels.
4. `prediction` and `actual_results` are both present, enabling comparison.
5. `lessons` is non-empty, ensuring the experiment has a learning output.

## Attribution Caveats

Every experiment should acknowledge attribution limitations. Common caveats include:

- Single data point; not statistically significant alone.
- Timing, distribution, or external factors may have influenced results.
- Execution quality may have varied from the intended framework.
- Platform metrics may be incomplete or delayed.

These caveats do not invalidate the experiment; they bound the confidence of the conclusions.
