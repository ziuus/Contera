# Framework Discovery Skill

## Purpose
Guide the agent in proposing new content frameworks based on patterns observed across experiments — the mechanism by which the system expands its framework library beyond the initial set.

## When discovery is triggered

Discovery is triggered by patterns in experiment results, not by a schedule. Look for:

1. **Outliers:** Experiments that performed significantly better or worse than predicted, where the reason isn't explained by the framework used.
2. **Recurring combinations:** The same two or more frameworks combined across multiple experiments, with consistently strong or weak results.
3. **Unexpected success:** A piece that performed well without a clear framework explanation.
4. **Unexpected failure:** A piece that performed poorly despite a well-supported framework, suggesting a missing factor.
5. **Audience-specific patterns:** Results that consistently differ for a specific audience segment, suggesting a framework variant or new framework.

Discovery is not triggered by a single experiment. One outlier is a signal to investigate, not a framework.

## The discovery process

### Step 1: Collect relevant experiments
Gather the experiments that seem related to the pattern you're investigating. Read their full records — not just metrics, but observations, lessons, and context.

### Step 2: Identify the pattern
Ask:
- What do these experiments have in common that other experiments don't?
- Is the pattern about the framework, the combination, the hook, the visual, the audience, the topic, or something else?
- Is the pattern consistent enough to abstract, or is it noise?

Be skeptical. The goal is to find a real pattern, not to justify a hunch.

### Step 3: Abstract the pattern into a mechanism
If the pattern seems real, ask:
- What psychological or structural mechanism might explain it?
- Is this mechanism already covered by an existing framework, or is it something new?
- If it's new, what objective does it serve? What audience? What structure?

The mechanism is the core of the framework. Without a plausible mechanism, you have a pattern but not a framework.

### Step 4: Draft the framework spec
Use the framework schema (see `schemas/framework.schema.md`) to draft a new framework document. The minimum viable spec includes:
- `name`
- `category`
- `objective`
- `psychological_mechanism`
- `target_audiences`
- `best_use_cases`
- `structure` (at least the core sequence)
- `constraints`
- `confidence: Unvalidated`
- `status: Proposed`

Fill in what you can. Mark the rest as TBD or omit if truly unknown.

### Step 5: Name it clearly
Give the framework a name that describes what it does, not what it looks like. "Visual-Claim Contradiction" is better than "Red Image Blue Text." The name should help the agent reason about when to use it.

### Step 6: Evaluate whether it's a new framework or a variant
Ask:
- Is this a genuinely new mechanism, or a variant of an existing framework?
- If it's a variant, should it be added to the existing framework's `variants` field, or stand alone?
- If it's a combination, is it just a combination, or does the combination create a new emergent mechanism?

A genuine new framework has a mechanism that isn't fully captured by existing frameworks. A variant is a specific way of using an existing framework. A combination is two frameworks used together.

### Step 7: Propose for testing
Present the proposed framework to the human with:
- The pattern that triggered discovery.
- The proposed mechanism.
- The draft spec.
- A suggested test: what experiment would validate or falsify this framework?
- The risk of testing it (if any).

Do not add the framework to the library without human approval. Discovery proposes; the human disposes.

## Discovery output format

Present as:

```
## Proposed New Framework: <name>

### Pattern observed
<description of the pattern across experiments>

### Proposed mechanism
<psychological or structural mechanism>

### Draft spec
<framework YAML fields>

### Suggested test
<experiment design to validate or falsify>

### Relationship to existing frameworks
- <existing framework>: <how this relates or differs>
```

## When NOT to propose a new framework

- The pattern is based on one experiment.
- The pattern can be explained by an existing framework with different parameters.
- The mechanism is vague or unfalsifiable.
- The pattern is more about execution quality than framework effect.
- The human doesn't have the capacity to test it soon.

In these cases, note the observation in the relevant experiment record and wait for more data.

## Anti-patterns

- Proposing a framework from a single experiment.
- Proposing a framework with no clear mechanism.
- Confusing a combination with a new framework.
- Adding frameworks to the library without human approval.
- Proposing frameworks that are too vague to test.
- Discarding observations that don't immediately become frameworks — log them instead.
