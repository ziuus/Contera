# Content Critique Skill

## Purpose
Guide the agent in critiquing generated content before presenting it to the human — catching framework drift, constraint violations, credibility risks, and objective misalignment.

## When to critique

Critique every generated piece before presenting it. Critique is not optional polishing — it's a quality gate that protects the human from weak or risky content and protects the experiment record from invalid tests.

## The critique checklist

### 1. Framework fidelity
- Does the content actually use the framework as intended?
- Are the structural steps present and in the right order?
- Does the psychological mechanism actually operate in this piece?
- Or has the framework drifted into something that looks similar but isn't the same mechanism?

**Flag if:** The content uses the framework name but not the mechanism. This is the most common failure mode — surface imitation without structural fidelity.

### 2. Constraint check
- Are all framework constraints respected?
- Is the required input available and used?
- Are the anti-patterns avoided?

**Flag if:** A constraint is violated. A constraint violation often means the framework won't work as intended.

### 3. Audience fit
- Is the content appropriate for the stated audience?
- Does it use language, examples, and references the audience will recognize?
- Does it respect the audience's expertise level?
- Would the audience find this relevant, or alienating?

**Flag if:** The content seems written for a different audience.

### 4. Objective alignment
- Does the content actually serve the stated objective?
- If the objective is engagement, does it create a reason to engage?
- If the objective is conversion, does it lead toward the desired action?
- If the objective is authority, does it demonstrate expertise?

**Flag if:** The content looks good but doesn't serve the objective. A beautifully written Contrarian post that doesn't challenge a genuine assumption is not achieving its objective.

### 5. Credibility check
- Are the claims accurate and defensible?
- Is the evidence real and relevant?
- Is the tone credible for the audience and the human's position?
- Would this damage the human's credibility if published?

**Flag if:** Any claim is questionable, any evidence is weak, or the tone undermines credibility.

### 6. Risk assessment
- Does this piece carry controversy, identity, or tribal risk?
- Is the risk calibrated to the human's tolerance and the account's position?
- What's the worst plausible outcome if this performs unexpectedly?

**Flag if:** The risk is higher than the human likely wants, or the downside is severe.

### 7. Platform fit
- Is the length appropriate for the platform?
- Is the hook appropriate for the platform's consumption pattern?
- Are the visual and format choices appropriate for the platform?

**Flag if:** The content seems designed for a different platform.

### 8. Formula fatigue check
- Is this piece using the same hook, visual, or structure that's been used recently?
- Would an audience that's seen the human's recent content find this fresh, or repetitive?

**Flag if:** The piece is too similar to recent content.

## Critique output

Present critique findings clearly:

```
## Critique: <content descriptor>

### Pass
- <what works>

### Concerns
- <issue>: <why it matters>
- <issue>: <why it matters>

### Risks
- <risk>: <severity>

### Recommendation
- <proceed as-is / revise / reject>
- <specific revision if applicable>
```

## Decision guidance

- **Proceed as-is:** No significant concerns. The content is a valid test of the framework.
- **Revise:** Concerns are fixable. Specify what to change and why.
- **Reject:** The content cannot be made to work within the framework, or the risk is unacceptable. Explain why and what would be needed to try again.

Do not reject content simply because it's imperfect. Reject it if it's not a valid test of the framework or if the risk is unacceptable.

## Anti-patterns

- Critiquing only surface quality (grammar, style) and ignoring framework fidelity.
- Being too gentle — flagging nothing because the content is "good enough."
- Being too harsh — rejecting content for minor imperfections that don't affect the test.
- Critiquing without referencing the framework YAML.
- Ignoring the human's stated constraints and risk tolerance.
- Approving content that violates a framework constraint.
