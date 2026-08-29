# Content Generation Skill

## Purpose
Guide the agent in generating content from a selected framework — instantiating the framework with enough fidelity to test its hypothesized effect, while varying the surface elements to avoid formula fatigue.

## What "generation" means here

At V1, generation means producing content concepts — drafts, outlines, or full pieces — that the human reviews and approves. The agent does not publish autonomously.

Generation is not prompting. It is reasoning through the framework's structure and instantiating it for a specific audience, topic, and platform.

## The generation process

### Step 1: Understand the framework
Read the framework YAML carefully. Understand:
- The objective it serves.
- The psychological mechanism.
- The structural sequence (the `structure` field).
- The constraints (what must be true for it to work).
- The anti-patterns (how it's commonly misused).
- The signature move (the distinctive element that makes it this framework, not another).

### Step 2: Understand the audience and topic
Before generating, make sure you understand:
- Who the audience is (from the human's description).
- What the topic is and what angle the human wants.
- What the audience already believes or cares about related to this topic.
- What platform this is for.

### Step 3: Design the hook
Choose a hook type that matches the framework's mechanism and the platform. The hook is the first structural element — it sets up the psychological tension the framework will resolve or exploit.

Document your hook choice and why it fits.

### Step 4: Instantiate the structure
Go through the framework's `structure` field step by step. For each step, decide:
- What specifically goes here for this audience, topic, and platform.
- How long or short each section should be for the platform.
- What tone or voice to use.

Do not skip steps. The structure exists for a reason — it's how the psychological mechanism unfolds.

### Step 5: Vary the surface elements
To avoid formula fatigue, vary:
- **Hook type:** Don't use the same hook every time, even with the same framework.
- **Visual:** Different visual strategies for different pieces.
- **Tone:** Can range from analytical to provocative to narrative, within the framework's constraints.
- **Length:** Vary for the platform and the content's purpose.
- **Specificity:** Sometimes specific and concrete, sometimes broader.

The framework stays constant. The surface varies. This is how you test whether the framework works across variations.

### Step 6: Maintain framework fidelity
Check that the generated content actually uses the framework as intended:
- Does the psychological mechanism actually operate in this piece?
- Are the structural steps present and in the right order?
- Are the constraints respected?
- Are the anti-patterns avoided?

If the content doesn't actually use the framework, it's not a valid test of the framework.

### Step 7: Generate variations
For testing purposes, generate 2-3 variations of the same framework + topic combination, varying:
- Hook (different hook types).
- Degree of controversy or intensity.
- Visual approach.
- Length or format.

This lets the human choose, and it creates variation for future comparison.

### Step 8: Document the generation
For each generated piece, note:
- Which framework and variant was used.
- Which hook type.
- Which visual strategy.
- Any intentional variations from the standard structure.

This documentation becomes part of the experiment record if the piece is published.

## Output format

Present generated concepts clearly:

```
## Content Concept: <title or descriptor>

**Framework:** <name>
**Hook type:** <type>
**Visual strategy:** <approach>
**Platform:** <platform>

<content draft or outline>

### Variation notes
- <what varies from the standard framework instantiation>
- <why>
```

## Anti-patterns

- Generating content that doesn't actually use the framework (framework drift).
- Using the same hook and visual every time (formula fatigue).
- Generating without understanding the audience or topic first.
- Ignoring platform constraints (e.g., LinkedIn length vs. X length).
- Generating only one variation when testing would benefit from comparison.
- Producing content that violates the framework's constraints or anti-patterns.
- Generating without documenting what was produced and how.
