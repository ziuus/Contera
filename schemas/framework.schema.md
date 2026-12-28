# Framework Schema

Every framework in the library is represented as a machine-readable document conforming to this schema.

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Canonical name of the framework. Used as the primary identifier. |
| `category` | enum | One of: `engagement`, `conversion`, `authority`, `storytelling`. The primary objective category. Frameworks may serve multiple categories; the category field is the primary, not exclusive. |
| `objective` | string | What the framework is intended to achieve. Specific and testable. |
| `psychological_mechanism` | string | The psychological or behavioral mechanism the framework leverages. A hypothesis, not a claim of proven causation. |
| `target_audiences` | string | Description of the audiences for whom the framework is most likely to apply. |
| `best_use_cases` | string | Contexts where the framework is most likely to be effective. |
| `required_inputs` | list of strings | What must be known or available to use the framework effectively. |
| `generation_process` | string | How to think through producing content with this framework. Not a prompt; a reasoning process. |
| `structure` | list of strings | The structural sequence or elements of the framework, in order where order matters. |
| `constraints` | string | Conditions that must be respected for the framework to function as intended and to avoid harm. |
| `examples` | list of strings | Illustrative examples of how the framework might be used. Concrete, not abstract. |
| `anti_patterns` | list of strings | Ways of using the framework that undermine it or create risk. |
| `failure_modes` | list of strings | Ways the framework can fail or produce negative outcomes. |
| `recommended_metrics` | list of strings | Metrics most relevant to evaluating the framework's effect, drawn from the metric hierarchy. |
| `variants` | list of strings or objects | Recognizable variants or sub-types of the framework. |
| `composable_with` | list of strings | Framework names this framework can be combined with, where each addresses a distinct response layer. |
| `incompatible_with` | list of strings or string | Frameworks or conditions that conflict with this framework or negate its value. |
| `evidence` | string | Structured evidence statement covering theory, direct evidence, and hypothesis. See evidence standard. |
| `confidence` | enum | One of: `Unvalidated`, `Weak Evidence`, `Promising`, `Validated`, `Strongly Validated`. Domain- and objective-conditional. |
| `performance_history` | string | Summary of observed performance in experiments, or `none` if no experiments yet. |
| `status` | string | Current status: e.g., `Untested`, `Untested in target domain`, `Testing`, `Retired`. |

## Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `agent_notes` | string | **Guidance specifically for the agent reading this framework.** How to reason about it, what to verify, when to use it, when to avoid it. This field is instructions for the agent, not part of the framework's knowledge content. |
| `confidence_notes` | string | Optional scope and caveats retained alongside the domain-specific `confidence` enum. Use the enum for filtering, and read this note before interpreting it. |

## Evidence Statement Format

The `evidence` field should follow this internal structure, expressed as a single string:

```
theory: <theoretical basis>
evidence: <direct evidence or absence thereof>
hypothesis: <the specific hypothesis being tested>
```

This is a convention for the content of the string, not a nested object, to keep the schema flat and machine-readable.

## Confidence Levels

| Level | Meaning |
|-------|---------|
| `Unvalidated` | Proposed or inherited framework with no direct experimental evidence in the target domain. May have theoretical support. |
| `Weak Evidence` | One or a small number of experiments, or indirect evidence, insufficient for reliable prediction. |
| `Promising` | Multiple experiments or corroborating evidence suggesting positive effect, but sample size or controls insufficient for high confidence. |
| `Validated` | Sufficient experiments with appropriate controls, consistent results, and observed effect size that supports reasonable prediction. |
| `Strongly Validated` | Large body of evidence across varied contexts within the domain, high observed consistency, and tracked prediction accuracy that confirms reliability. |

Confidence is domain- and objective-conditional. A framework strongly validated for engagement with audience A may be unvalidated for conversion with audience B.

## File Convention

Each framework is stored as a YAML file named `<snake_case_name>.yaml` within the appropriate subdirectory of `frameworks/`:

- `frameworks/engagement/<name>.yaml`
- `frameworks/conversion/<name>.yaml`
- `frameworks/authority/<name>.yaml`
- `frameworks/storytelling/<name>.yaml`

The file name should match the `name` field in snake_case. Multiple words use underscores.

## Agent Reasoning Fields

The agent reasons with frameworks using these fields in priority order:

1. **`objective`** — Does this framework serve the human's objective?
2. **`target_audiences`** — Does the audience match?
3. **`best_use_cases`** — Does the context fit?
4. **`psychological_mechanism`** — What mechanism drives this? Does it fit the topic?
5. **`constraints`** — What must be true for this to work?
6. **`anti_patterns`** — How is this commonly misused? Am I doing that?
7. **`failure_modes`** — How can this fail? Is that risk acceptable?
8. **`composable_with` / `incompatible_with`** — What can this combine with? What conflicts?
9. **`confidence`** — How much evidence supports this? Should I weight it accordingly?
10. **`agent_notes`** — Specific guidance for the agent. Follow it.

The agent should never select a framework based on name alone or surface similarity. It should read the full YAML and reason through the fields.

## Agent-First Workflow

When the agent receives a content objective, it should follow this workflow:

1. **Read relevant skills** — Use `skills/framework-selection.md` to understand how to reason about framework selection.
2. **Read playbooks** — Check if a relevant pipeline exists in `playbooks/` (e.g., `high-engagement.yaml`, `high-conversion.yaml`, `authority.yaml`).
3. **Read framework library** — Read the relevant frameworks from `frameworks/` based on the objective and audience.
4. **Reason with frameworks** — Use the Agent Reasoning Fields to evaluate candidate frameworks.
5. **Combine frameworks if appropriate** — Check `composable_with` and `incompatible_with` fields.
6. **Generate content** — Use `skills/content-generation.md` to create content using the selected framework(s).
7. **Critique content** — Use `skills/content-critique.md` to evaluate the generated content against framework constraints.
8. **Present recommendation** — Return a structured recommendation to the human for approval.

## Validation

A framework document is valid when:

1. All required fields are present.
2. `category` is one of the four allowed values.
3. `confidence` is one of the five allowed values.
4. `composable_with` and `incompatible_with` reference existing framework names or are empty.
5. The evidence string follows the theory / evidence / hypothesis convention or is marked `none`.
6. If `agent_notes` is present, it provides actionable guidance for the agent — not just restatement of the framework content.

## Agent Reasoning Fields

The agent reasons with frameworks using these fields in priority order:

1. **`objective`** — Does this framework serve the human's objective?
2. **`target_audiences`** — Does the audience match?
3. **`best_use_cases`** — Does the context fit?
4. **`psychological_mechanism`** — What mechanism drives this? Does it fit the topic?
5. **`constraints`** — What must be true for this to work?
6. **`anti_patterns`** — How is this commonly misused? Am I doing that?
7. **`failure_modes`** — How can this fail? Is that risk acceptable?
8. **`composable_with` / `incompatible_with`** — What can this combine with? What conflicts?
9. **`confidence`** — How much evidence supports this? Should I weight it accordingly?
10. **`agent_notes`** — Specific guidance for the agent. Follow it.

The agent should never select a framework based on name alone or surface similarity. It should read the full YAML and reason through the fields.
