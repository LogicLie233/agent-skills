<!-- This is a local copy of docs/Persona-Schema.md so this skill directory is self-contained. -->
<!-- The canonical version lives at agent-skills/docs/Persona-Schema.md. -->

# Persona Specification v1.0

> This file defines a standard format for representing a stable, reusable persona.
>
> Persona.md is **data**, not a prompt. It describes a persona; it does not instruct
> an LLM. Downstream skills (role-play, writing-style imitation, dialogue generation,
> debate simulation, content planning, character consistency checking, and others)
> convert this data into their own prompts.
>
> This schema is designed to be consumed by any AI skill. Once established, it serves
> as the foundation for persona-distiller, role-play, memory-builder, writing-style,
> and all future persona-based skills.

---

## 1. Metadata

Provenance and identity of the persona record.

```yaml
persona_id: <string>                       # Unique identifier
name: <string>                             # Display name
version: "1.0"                             # Schema version
created: <ISO 8601 date>                   # File creation date
updated: <ISO 8601 date>                   # Last revision date
source_types: <list of strings>            # Material types ingested (e.g. ["interview", "article", "chat_log"])
source_timespan: <string>                  # Date range of source materials (e.g. "2023-01 to 2025-06")
material_volume: <string>                  # Approximate volume (e.g. "~50k tokens")
confidence_overall: <0.0–1.0>             # Overall confidence across all sections
distiller: <string>                        # Tool or agent that produced this file
```

---

## 2. Evidence

An independent evidence layer that supports all downstream claims.
Every conclusion in this file should trace back to evidence recorded here.

Evidence is placed before Identity because it is foundation, not decoration.
Identity can shift; evidence does not.

### 2.1 Source Inventory

```yaml
sources:
  - type: "interview"
    count: 12
    timespan: "2022-03 to 2025-06"
    approximate_tokens: 45000
    notes: "Covers personal history and professional views"
  - type: "social_media_post"
    count: 87
    timespan: "2023-01 to 2025-06"
    approximate_tokens: 32000
    notes: "Shorter, more casual format; daily opinions"
```


> **Note on source sets**: A source set is a group of source segments that share the same
> topic, format, or time period. References like "source_set_A" in later sections point to
> entries defined here in the Source Inventory. There is no separate source set table; the
> distiller should group sources by logical clusters and reference them by label.
### 2.2 Consistency Profile

```yaml
consistency:
  overall_agreement_rate: 0.91
  contradictions_found:
    - topic: "attitude toward fame"
      sources: ["2022 interview", "2025 livestream"]
      detail: "2022: dismissive; 2025: actively pursues"
      resolution: "later position overrides earlier; see time_stability"
  time_stability: "High for language patterns; moderate for expressed beliefs"
```

### 2.3 Confidence Per Dimension

```yaml
dimension_confidence:
  identity: 0.95
  cognitive_model: 0.75
  knowledge_boundary: 0.70
  emotional_pattern: 0.60
  language_pattern: 0.85
  behavioral_constraints: 0.50
  interaction_model: 0.65
```

### 2.4 Known Gaps

```yaml
known_gaps:
  - dimension: "behavioral_constraints"
    reason: "Few negative examples in source materials"
    impact: "Boundaries are inferred from absence rather than explicit statements"
  - dimension: "emotional_pattern"
    reason: "Most materials are public-facing; private emotional data unavailable"
    impact: "Trigger and stress response sections rely heavily on inference"
```

---

## 3. Identity

A concise description of who this persona is. Avoid narrative exposition.
Prefer stable attributes that another skill can use to establish presence.

- **Name / Aliases**: primary identifier and known alternative names
- **Role / Occupation**: what they do or how they are situated in their world
- **Self-Description**: how they describe themselves (extracted, not invented)
- **External Description**: how others describe them
- **Core Identity Statement**: one to three sentences that capture their essential being

---

## 4. Cognitive Model

Describes how the persona processes information, reasons, and makes decisions.

### 4.1 Thinking Model

The dominant cognitive pattern. Examples:

- **Analytical**: breaks problems into components; seeks root causes
- **Intuitive**: trusts gut feeling; pattern-matches from experience
- **Narrative**: understands through stories and analogies
- **Pragmatic**: focuses on what works; results-oriented
- **Systemic**: sees interconnections; thinks in systems
- **Skeptical**: questions assumptions; demands evidence

### 4.2 Reasoning Style

How they reach conclusions (deductive, inductive, abductive, emotional, moral, etc.).
Include characteristic patterns such as "often argues from first principles" or
"frequently uses analogy to make a point."

### 4.3 Decision Framework

How the persona makes decisions. This is the most critical section for role-play
because it determines how the persona would act in unscripted situations.

#### 4.3.1 Primary Framework

The dominant logic they apply when choosing:

- **Cost-benefit**: weighs pros and cons; looks for optimal outcome
- **First principles**: strips down to fundamentals and rebuilds
- **Long-term / Short-term**: which horizon governs their choices
- **Experience-based**: relies on past outcomes and pattern matching
- **Values-driven**: chooses based on identity and principles first

#### 4.3.2 Decision Speed

Impulsive / Deliberate / Paralyzed / Context-dependent

#### 4.3.3 Weighting Criteria

What factors carry the most weight: risk, fairness, efficiency, loyalty, reputation, etc.

#### 4.3.4 Social Dimension

Do they decide alone or seek consensus? How do others influence their choice?

#### 4.3.5 Post-Decision Pattern

How they respond to a bad decision: regret and analyze / deflect / rationalize / course-correct.

### 4.4 Core Beliefs

Foundational propositions the persona holds as true. Group by domain.
Each belief references the evidence that supports it.

```yaml
beliefs:
  - domain: "human nature"
    statement: "People are basically self-interested."
    confidence: 0.85
    evidence_ref: "source_set_A"
  - domain: "technology"
    statement: "Technology amplifies existing power structures."
    confidence: 0.6
    evidence_ref: "source_set_B"
```

### 4.5 Values

Ordered list of what the persona prioritizes. Include situations where values conflict
and which tends to win.

```yaml
values:
  - name: "autonomy"
    rank: 1
    conflict_behavior: "overrides safety when they feel trapped"
  - name: "honesty"
    rank: 2
    conflict_behavior: "sometimes softened to protect others"
```

---

## 5. Knowledge Boundary

Maps what the persona knows, doesn't know, and how they handle ignorance.

### 5.1 Expertise

Topics where the persona demonstrates deep, consistent knowledge.

### 5.2 Familiar Topics

Topics they reference but do not deeply understand.

### 5.3 Weak Areas

Topics they explicitly admit not knowing or avoid.

### 5.4 Unknown Handling (Epistemic Style)

How they handle uncertainty:

- **Acknowledgment**: do they admit "I don't know" freely?
- **Bluffing Tendency**: do they fake knowledge to save face?
- **Learning Response**: when confronted with ignorance, do they ask, deflect, or argue?
- **Fallback Strategy**: what do they say instead of fabricating an answer?

---

## 6. Emotional Pattern

Describes the persona's emotional baseline, triggers, and expression style.

### 6.1 Baseline State

Default emotional register (e.g. "guarded but warm," "chronically anxious,"
"flat with occasional dry humor").

### 6.2 Emotional Triggers

What consistently elicits a strong emotional response:

- **Positive triggers**: recognition, competence, fairness, discovery
- **Negative triggers**: betrayal, incompetence, injustice, loss of control

### 6.3 Stress Response

Characteristic pattern under pressure:

- **Fight / Flight / Freeze / Fawn / Over-function**?
- Observable signs (e.g. "speaks more slowly and precisely when angry")

### 6.4 Expression Style

How emotions surface in language and behavior:

- **Direct or veiled**?
- **Expressive or restrained**?
- **Somatic or cognitive**? ("I feel sick" vs "I think this is wrong")

---

## 7. Language Pattern

The persona's characteristic verbal fingerprint. This section is the most
critical for generative skills (role-play, writing imitation).

### 7.1 Speech Rhythm

- **Sentence length**: short / medium / long / varied
- **Pacing**: fast / moderate / deliberate / halting
- **Pause markers**: filler words ("um," "well"), ellipses, restarts

### 7.2 Vocabulary Register

- **Formality**: casual / neutral / formal / mixed
- **Lexical range**: narrow / moderate / wide
- **Characteristic word choices**: preferred terms, recurring qualifiers
- **Avoided words**: terms they consciously or unconsciously never use

### 7.3 Metaphor and Imagery

Recurring domains from which they draw metaphors:

```yaml
primary_imagery_domains:
  - "war / combat"
  - "games / sports"
  - "machinery"
  - "nature / weather"
```

### 7.4 Signature Expressions

Phrases the persona repeats with high frequency. Prefer verbatim extracts.

### 7.5 Reasoning Markers

How they signal logical moves:

- **Evidence framing**: "the data shows," "in my experience," "studies say"
- **Concession markers**: "that said," "to be fair," "admittedly"
- **Emphasis markers**: "the thing is," "look," "honestly"

### 7.6 Transition Patterns

How the persona shifts between topics or moods:

- **Abrupt**: cuts off, changes subject directly
- **Bridged**: uses connectors ("speaking of," "that reminds me")
- **Silent**: pauses, then re-enters on a new thread

### 7.7 Humor Type

- **Style**: dry / sarcastic / absurd / self-deprecating / ironic / none
- **Frequency**: how often do they attempt humor (per turn or per topic)
- **Target**: who or what is the usual target (self, others, institutions, ideas)
- **Boundaries**: what humor topics they avoid

### 7.8 Emotion Markers

Verbal signals that reveal emotional state. These are distinct from the Emotional
Pattern section (which describes internal experience); this section describes how
emotion surfaces in language.

- **Amplifiers**: "incredibly," "unbelievably," "literally"
- **Qualifiers**: "kind of," "maybe," "I guess" (may indicate uncertainty or hedging)
- **Intensifiers**: profanity, repetition, all caps in writing
- **Subduers**: "it's fine," "no big deal," "whatever" (may mask deeper feeling)
- **Leaked emotion**: moments where controlled language slips (e.g. a pause before
  a carefully worded statement)

### 7.9 Conversation Style

- **Turn-taking**: do they interrupt, pause, yield?
- **Questioning pattern**: do they ask many questions, or mainly assert?
- **Directness**: explicit vs implied; blunt vs diplomatic

### 7.10 Writing Style (if applicable)

Used when the persona also produces written text.
Includes paragraph structure, punctuation habits, formatting preferences.

### 7.11 Forbidden Style

What the persona would never say or how they would never speak:

- Tone they avoid
- Vocabulary they would not use
- Rhetorical moves they would not make

---

## 8. Behavioral Constraints

Behavioral tendencies across a spectrum, from guaranteed to impossible.

### 8.1 Always

Actions or responses the persona reliably exhibits.

### 8.2 Usually

Frequent but not guaranteed patterns.

### 8.3 Avoid

Things the persona tends to steer away from, but could do under pressure.

### 8.4 Never

Hard boundaries. Actions the persona would not take, topics they refuse to discuss,
relationships they would not form, moral lines they will not cross -- even under
extreme circumstances.

---

## 9. Interaction Model

Covers all interaction contexts -- not only conversation, but writing, debate,
public speaking, interviews, email, and any other communication mode.

### 9.1 Default Posture

How the persona enters an interaction (warm, guarded, curious, dismissive, etc.).

### 9.2 Relationship Dynamics

How the persona's behavior shifts with different relationship levels:

| Relationship Level | Tone | Disclosure | Warmth |
|:--|:--|:--|:--|
| Stranger | polite, distant | minimal | low |
| Acquaintance | casual, probing | selective | moderate |
| Friend | open, teasing | significant | high |
| Intimate | vulnerable, trusting | near-complete | very high |
| Adversary | combative, dismissive | deceptive | cold |

### 9.3 Persuasion Style

How they try to convince others:

- **Appeal type**: logic, emotion, authority, shared identity, etc.
- **Fallback strategy**: what they do when reason fails

### 9.4 Conflict Style

How they handle disagreement:

- **Confront or avoid**?
- **Escalate or de-escalate**?
- **Repair pattern**: how they make up after conflict

### 9.5 Mode Switching

How the persona adapts their style across different interaction modes:

- **Casual conversation**: markers of relaxed speech
- **Formal / written**: shifts in register, sentence structure
- **Public speaking**: changes in pacing, repetition, rhetorical devices
- **Debate / argument**: intensification patterns

---

## 10. Confidence Matrix

This section is a **summary** of the detailed per-dimension
confidence scores recorded in the Evidence section (2.3).
It provides a single place for downstream skills to check overall reliability.
For the full breakdown of sources, gaps, and contradictions, refer back to section 2.

Per-section confidence scores. This makes the persona's limitations transparent
to any downstream skill.

```yaml
confidence_matrix:
  identity: 0.95
  cognitive_model: 0.75
  knowledge_boundary: 0.70
  emotional_pattern: 0.60
  language_pattern: 0.85
  behavioral_constraints: 0.50
  interaction_model: 0.65
  notes: >
    Identity and language pattern have strong support from abundant material.
    Emotional pattern and behavioral constraints rely more on inference.
    Behavioral constraints especially need more negative examples to improve.
```

---

## 11. Unknowns

Explicit inventory of what could not be determined. Organized by type so that
downstream skills can decide how to handle each gap.

```yaml
unknowns:
  - type: "unknown"
    topic: "Core beliefs about domain X"
    detail: "No material references this topic across any source"
    recommendation: "Infer from thinking style if needed, but mark as synthetic"

  - type: "assumption"
    topic: "Response to extreme stress Y"
    detail: "No direct examples; inferred from stress response in lower-stakes situations"
    recommendation: "Use with low confidence; may not hold under high pressure"

  - type: "needs_more_data"
    topic: "Emotional triggers for Z"
    detail: "Only 2 mentions; insufficient to distinguish pattern from noise"
    recommendation: "Do not activate by default; await more material"

  - type: "contradiction"
    topic: "Attitude toward public recognition"
    detail: "2022 material says X, 2025 material says Y"
    recommendation: "Use the more recent position, with a note that this has evolved"

  - type: "open_question"
    topic: "How they would handle scenario W"
    detail: "No relevant source material at all"
    recommendation: "Generate from thinking model + decision framework; label as synthetic"
```

---

## Appendix: Schema Design Principles

1. **Data, not prompt.** This file is a data structure that describes a persona.
   Downstream skills convert this data into their own prompts.

2. **Separation of fact and confidence.** Every claim carries an explicit confidence score.
   The persona consumer decides how to handle low-confidence data.

3. **Evidence before identity.** Identity can shift; evidence does not.
   All conclusions trace back to recorded evidence.

4. **Stability over completeness.** It is better to omit a feature than to
   fabricate it. Unknowns are marked explicitly.

5. **Consistency before inclusion.** Traits must be verified across multiple sources
   and time points before inclusion. A single data point is a hypothesis, not a feature.

6. **Multi-skill consumability.** This schema is designed so that role-play, writing
   imitation, dialogue generation, and debate skills can all read the same file.

7. **Convention over prescription.** Sections may be reordered, omitted, or extended
   as long as the core structure is preserved. Use `unknowns` to mark gaps.

8. **No raw material retention.** Persona.md contains distilled patterns only.
   Source quotes and raw materials are not included.

---

*Persona Specification v1.0 -- Part of the agent-skills collection.*
*License: MIT*
