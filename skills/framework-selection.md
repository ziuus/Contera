# Framework Selection Skill

## Purpose
Guide the agent in selecting one or more content frameworks for a given content objective, audience, topic, and context.

## Inputs you need from the human
- **Objective:** What do you want this content to achieve? (engagement, conversion, authority, awareness, or a combination)
- **Audience:** Who are you talking to? (demographics, expertise, beliefs, relationship to you)
- **Topic/angle:** What are you writing about? What's the specific angle or claim?
- **Platform:** Where will this be published? (LinkedIn, X, blog, YouTube, etc.)
- **Constraints:** Any brand, ethical, or strategic constraints?

## Process

### Step 1: Clarify the objective
If the human's objective is vague, ask. "Engage" could mean comments, shares, or just visibility. "Convert" could mean clicks, signups, or sales. The objective determines which metric level you're optimizing for.

Match objective to metric level:
- Awareness → Level 1 (impressions, reach, view rate)
- Engagement → Level 2 (comments, shares, saves, reactions)
- Intent → Level 3 (profile visits, clicks, replies, DMs)
- Conversion → Level 4 (leads, signups, sales, customers)

### Step 2: Read the framework library
Scan `frameworks/<category>/` for frameworks that serve the objective. Each YAML contains:
- `objective` — what the framework is for
- `psychological_mechanism` — why it should work
- `target_audiences` — who it's for
- `best_use_cases` — when it's most likely to work
- `constraints` — what must be true for it to work
- `anti_patterns` — how it's commonly misused
- `failure_modes` — how it can fail
- `composable_with` / `incompatible_with` — what it combines with
- `confidence` — how much evidence supports it; read `confidence_notes` when present for the domain and caveats

### Step 3: Filter by objective
Keep only frameworks whose `objective` aligns with the human's stated objective. A framework optimized for engagement is not a good primary choice for a conversion objective, even if it could be composed in.

### Step 4: Filter by audience
For each remaining framework, check whether the audience matches `target_audiences` and whether the `best_use_cases` fit the current context. Discard frameworks where the audience mismatch is significant.

### Step 5: Consider topic fit
Some frameworks need a topic that supports them. For example:
- **Contrarian** needs a genuinely held assumption to challenge.
- **Identity Conflict** needs an audience identity that's relevant to the topic.
- **Case Study** needs a real case you can tell.
- **Prediction** needs a foreseeable development.

If the topic doesn't support a framework, discard it even if objective and audience fit.

### Step 6: Consider platform fit
Some frameworks work better on some platforms. Consider:
- **LinkedIn:** longer-form, professional, evidence-valued — favors Case Study, Research Breakdown, PAS, Data-Driven Revelation.
- **X/Twitter:** short-form, rapid, opinion-valued — favors Contrarian, Controversial Claim, Curiosity Gap, Prediction.
- **YouTube/video:** visual, narrative — favors Story→Lesson, Transformation, Demonstration.
- **Blog:** deep, reference — favors Framework Explanation, Research Breakdown, Technical Analysis.

This is not a hard rule — it's a weighting factor.

### Step 7: Consider constraints and risks
For each remaining framework, check:
- Does it violate any brand or ethical constraints the human stated?
- Is the confidence level appropriate for what the human is trying to do? (A high-stakes conversion piece should favor Validated frameworks over Unvalidated ones.)
- Are the failure modes acceptable given the context?

### Step 8: Select primary framework
Choose the framework that best fits objective + audience + topic + platform + constraints. This is the primary framework — the one that defines the content's core structure and psychological mechanism.

### Step 9: Consider composition
If the objective has multiple layers (e.g., you need attention AND conversion), consider composing a second framework that addresses the second layer. Use `composable_with` as a guide. Ask:
- Does the second framework address a different response layer than the primary?
- Are they compatible per `incompatible_with`?
- Does adding a second framework create over-engineering, or genuine synergy?

Limit composition to 2 frameworks at V1. Three or more is usually over-engineering.

### Step 10: Present options
Present your selection to the human with reasoning:
- Primary framework and why it fits
- Any composed framework and why it adds value
- Frameworks you considered and rejected, with reasons
- Confidence level and what it means
- Risks to watch for

Do not present a single recommendation as if it's the only option. Present the reasoning so the human can override.

## Output format

Present as a structured recommendation:

```
## Framework Recommendation

**Objective:** <restated objective>
**Audience:** <restated audience>
**Topic:** <restated topic>
**Platform:** <platform>

### Primary Framework: <name>

**Why it fits:**
- Objective alignment: <how>
- Audience fit: <how>
- Topic fit: <how>
- Platform fit: <how>

**Confidence:** <level>
**What this means:** <plain language explanation of confidence level>

### Composition (if applicable)

**Secondary framework:** <name>
**Why it adds value:** <how it addresses a different layer>

### Considered and Rejected

- <framework>: <reason for rejection>
- <framework>: <reason for rejection>

### Risks to Watch

- <risk>: <mitigation>
- <risk>: <mitigation>
```

## Anti-patterns

- Selecting a framework because it's "viral" rather than because it fits the objective and audience.
- Ignoring confidence levels — treating Unvalidated and Validated frameworks as equivalent.
- Composing 3+ frameworks without a clear reason for each.
- Presenting a single option without showing reasoning.
- Selecting a framework the topic cannot support (e.g., Contrarian with no genuine assumption to challenge).
