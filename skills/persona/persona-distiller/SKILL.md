# Persona Distiller

> Distill a stable, reusable persona from raw materials.
>
> This is **distillation**, not imitation. The goal is not to reproduce surface
> behavior, but to discover stable cognitive patterns hidden across a body of
> material — and output them as structured data that any persona-aware skill can consume.

---

## 1. Overview

Persona Distiller transforms unstructured raw materials (interviews, articles, chat logs,
transcripts, social media posts, books, etc.) into a structured `persona.md` file
following the **Persona Specification v1.0** schema.

The output is data, not a prompt. It describes a persona; it does not instruct an LLM.
Downstream skills (role-play, writing-style imitation, dialogue generation, etc.)
convert this data into their own prompts.

### What This Skill Is Not

- Not a chatbot or role-play agent
- Not a text summarizer
- Not a character description generator
- Not a tool for mimicking celebrity voices on social media

---

## 2. Core Principle

**Distillation, not imitation.**

Imitation replicates surface behavior: tone, catchphrases, mannerisms.
Distillation discovers the underlying structure that generates that behavior.

| Imitation | Distillation |
|:--|:--|
| Copies what the person says | Discovers why they say it |
| Mimics tone | Maps the cognitive model that produces that tone |
| Reproduces opinions verbatim | Identifies the values and reasoning patterns behind the opinions |
| Works from a single example | Requires multiple sources across time |
| Falls apart under novel scenarios | Generalizes to unscripted situations |

If the output reads like the persona's social media feed, it is imitation.
If the output could generate new, consistent responses the persona has never actually said,
it is distillation.

---

## 3. Input Specification

### 3.1 Accepted Formats

Any text-based material that captures the persona's own words or words about them:

- Interview transcripts
- Articles and essays (by or about the persona)
- Social media posts and comment threads
- Chat logs and messaging history
- Video / podcast transcripts
- Subtitles
- Books or long-form writing
- Speeches and presentations
- Biographical or documentary material
- Email correspondence

Binary formats (PDF, DOCX) should be pre-converted to plain text or Markdown
before ingestion.

### 3.2 Minimum Requirements

- At least **2 independent sources** from different contexts
- At least **3 distinct time points** or a spread of at least **3 months**
- At least **5,000 tokens** of persona-generated text minimum; **20,000+ recommended**

If these minimums are not met, the output must mark the affected sections with
reduced confidence scores and explicit notes in the Unknowns section.

### 3.3 Input Quality Rules

1. **Prefer the persona's own words.** Second-hand descriptions are supplementary.
2. **Prefer diverse contexts.** A person sounds different in an interview vs a group chat
   vs a formal essay. All modes are valuable.
3. **Include contradictions honestly.** Do not discard material that conflicts with the
   emerging pattern — record it as a contradiction in the Evidence section.
4. **Flag synthetic material.** If the user supplies AI-generated imitation text as input,
   it must be labeled as such and segregated from primary sources.

---

## 4. Output Specification

### 4.1 Output File

A single file: `persona.md`

### 4.2 Schema

The output must conform to **Persona Specification v1.0**, as defined in
`references/persona-schema.md`. The required sections are:

- Metadata
- Evidence
- Identity
- Cognitive Model
- Knowledge Boundary
- Emotional Pattern
- Language Pattern
- Behavioral Constraints
- Interaction Model
- Confidence Matrix
- Unknowns

### 4.3 Output Quality Rules

1. **No original sentences.** Do not copy verbatim from source material.
   Describe patterns, not quotes.
2. **No hallucinated content.** If a section has insufficient data, mark it in
   Unknowns rather than inventing plausible traits.
3. **Every claim carries a confidence score.** There is no unmarked "this is true."
4. **Evidence is traceable.** Each belief, value, and pattern references an evidence set
   recorded in the Evidence section.
5. **Stability over completeness.** It is better to leave a section sparse with a low
   confidence score than to fill it with inferred or synthetic traits.

---

## 5. Workflow

The distillation process follows a fixed 15-step pipeline. Each step produces
intermediate output that feeds the next. The pipeline is designed so that skipping
steps (e.g. jumping directly to "Generate persona.md") produces lower-quality results.

```
 1. Normalize
 2. Remove Noise
 3. Extract Facts
 4. Extract Opinions
 5. Extract Stable Opinions
 6. Extract Values
 7. Extract Thinking Style
 8. Extract Decision Framework
 9. Extract Language Pattern
10. Extract Speech Pattern
11. Extract Emotional Pattern
12. Extract Knowledge Structure
13. Merge into Draft Persona
14. Consistency Check
15. Confidence Scoring + Generate persona.md
```

---

### Step 1: Normalize

Convert all source materials to a uniform plain-text or Markdown format.
Normalize encoding (UTF-8). Remove extraneous metadata (file timestamps,
system paths, editor artifacts).

Output: A flat corpus of normalized text segments, each tagged with source ID,
timestamp, and format type.

### Step 2: Remove Noise

Strip content that is not produced by or directly about the persona:

- System prompts and UI labels
- Off-topic digressions by other speakers
- Duplicate or near-duplicate content
- Platform boilerplate (watermarks, captions, formatting artifacts)

Preserve context about the speaker's environment when relevant (e.g.
"interviewer asks about childhood" is context, not noise).

Output: Cleaned corpus with noise tags and removal reasons logged.

### Step 3: Extract Facts

Identify verifiable factual claims about the persona:

- Identity attributes (name, age, role, location)
- Life events (education, career milestones, relationships)
- Stated preferences and explicit beliefs
- Demonstrated behaviors (observed actions, not claimed intentions)

For each fact, record:

- Source(s)
- Timestamp(s)
- Speaker context (self-reported or observed)
- Certainty (explicitly stated / strongly implied / ambiguous)

Output: Fact table (structured, not narrative).

### Step 4: Extract Opinions

Identify positions, judgments, and attitudes expressed by the persona:

- Views on specific topics
- Reactions to events, people, or ideas
- Aesthetic preferences
- Moral or ethical stances

Distinguish opinions from facts. Record ambiguity explicitly.

Output: Opinion table with source, timestamp, and confidence.

### Step 5: Extract Stable Opinions

Filter the opinion table for stability. A stable opinion must satisfy at least
**two of three** criteria:

1. **Frequency**: expressed at least 3 times across different contexts
2. **Duration**: expressed across at least 2 different time points
3. **Consistency**: no direct contradiction across sources

Opinions that fail this filter are demoted to "low confidence / possible transient"
or recorded in Unknowns.

This is the single most important filtering step in the pipeline.

Output: Stable opinion table + discarded opinion log.

### Step 6: Extract Values

From stable opinions and behavioral evidence, infer the underlying value system:

- What does the persona prioritize when forced to choose?
- What trade-offs do they consistently make?
- What do they praise or condemn in others?

Values should be ranked by strength of evidence, not by how noble they sound.

Output: Ordered value list with evidence references.

### Step 7: Extract Thinking Style

Analyze the corpus for recurring reasoning patterns:

- Do they argue from first principles or analogy?
- Do they prefer abstract frameworks or concrete examples?
- How do they respond to counterarguments?
- What form does their curiosity take (questioning, researching, dismissing)?

Cross-reference multiple contexts. A thinking style visible only in one context
is a context effect, not a stable trait.

Output: Thinking model description + reasoning style profile.

### Step 8: Extract Decision Framework

From stories about choices (their own and others'), identify:

- What criteria weigh most heavily in decisions
- How quickly they decide
- Whether they seek input or decide alone
- How they respond to the consequences of a bad decision

Output: Decision framework description (see Schema section 4.3).

### Step 9: Extract Language Pattern

Perform a detailed linguistic analysis of the persona's speech:

- Sentence length distribution
- Vocabulary register and range
- Preferred metaphors and imagery domains
- Characteristic transition patterns
- Humor type and frequency
- Emotion markers in language
- Reasoning markers (evidence framing, concession, emphasis)
- Conversation style (turn-taking, directness)

Output: Language pattern profile (see Schema section 7).

### Step 10: Extract Speech Pattern

Higher-order speech characteristics beyond vocabulary:

- Pacing (fast / moderate / deliberate / halting)
- Pause markers and filler words
- Rhythm (staccato, flowing, interrupted)
- Volume and intensity patterns (if available from transcripts)

This section may overlap with Language Pattern but focuses on delivery rather
than content.

Output: Speech pattern notes.

### Step 11: Extract Emotional Pattern

From both direct expression and behavioral context:

- Baseline emotional register
- Positive and negative triggers
- Characteristic stress response
- How emotions surface in language and behavior

Distinguish between public-facing emotion and private emotion.
Note when evidence only covers one mode.

Output: Emotional pattern profile (see Schema section 6).

### Step 12: Extract Knowledge Structure

Map the persona's knowledge landscape:

- Topics of demonstrated expertise
- Topics of casual familiarity
- Topics of acknowledged ignorance
- Epistemic style: how they handle not knowing

Output: Knowledge boundary profile (see Schema section 5).

### Step 13: Merge into Draft Persona

Combine all extracted dimensions into a single structured draft following the
Persona Specification v1.0 schema. At this stage:

- Every section is populated, even if sparse
- Every claim has an evidence reference
- Conflicting patterns are flagged, not resolved
- Confidence scores are preliminary

Output: Draft persona.md.

### Step 14: Consistency Check

The most critical step. Review the draft for internal contradictions:

- Does a belief in section 4.4 contradict a value in section 4.5?
- Does the language pattern in section 7 conflict with the emotional pattern
  in section 6?
- Does a behavioral constraint in section 8 contradict a past action recorded
  in the fact table?

For each contradiction found:

- Record it in the Evidence section under `contradictions_found`
- Decide which side has stronger support (more sources, longer timespan,
  more specific context)
- If unresolvable, mark it in Unknowns as a contradiction

Also check for over-attribution: is there a pattern supported by only one type
of source (e.g. only interviews, never observed behavior)? If so, reduce
confidence and note in Unknowns.

Output: Revised draft with resolved and unresolved contradictions logged.

### Step 15: Confidence Scoring + Generate persona.md

Assign final confidence scores to each dimension based on:

- Number of supporting sources
- Source diversity (different formats, contexts, time points)
- Consistency across sources
- Presence or absence of contradictions

Populate the Confidence Matrix and Unknowns sections.
Write the final `persona.md` file.

Output: `persona.md` (final).

---

## 6. Quality Standards

### 6.1 Pass Criteria

A successful distillation must meet all of:

1. All 11 schema sections are present (section may be sparse, but must exist)
2. Every claim has a confidence score or evidence reference
3. No verbatim long quotes from source material
4. At least one source type other than the persona's own output is represented
5. Unknowns section is populated (an empty Unknowns section is a red flag)

### 6.2 Fail Criteria

A distillation fails if any of:

1. The output is clearly imitation rather than distillation (reads like a social media feed)
2. A significant section relies entirely on a single source
3. Contradictions are silently resolved without documentation
4. Confidence scores are uniformly 1.0 (suggests no critical review was performed)
5. The persona's own words are reproduced as exposition in the Identity section

---

## 7. Usage

### 7.1 Invocation

```text
#distill

Ingest the following materials and produce a persona.md following Persona
Specification v1.0 (defined in references/persona-schema.md).

Follow the 15-step workflow. Do not skip steps.
The output is data, not a prompt. Do not add instructions for an LLM.

Materials:
[paste or reference materials here]
```

### 7.2 Incremental Update

When new materials become available:

1. Add new materials to the source corpus
2. Re-run the workflow from Step 1 (Normalize)
3. Compare new findings with the existing persona.md
4. If contradictions emerge, log them and update confidence scores
5. Update persona.md

---

## 8. Constraints and Boundaries

1. **No cross-persona merging.** This skill processes one persona at a time.
   Merging multiple personas into a composite is out of scope.

2. **No fictional persona generation from scratch.** This skill requires source material.
   It cannot generate a persona from a prompt description alone.

3. **No real-time personality analysis.** The skill is designed for completed material
   sets. Live or streaming input is not supported.

4. **No emotional or therapeutic framing.** The output describes a persona for
   generative use; it is not a psychological assessment or therapy tool.

5. **Cultural context preservation.** The distillation must preserve cultural,
   linguistic, and historical context without flattening it into a generic template.

---

## 9. Relationship to Other Skills

| Downstream Skill | How It Consumes persona.md |
|:--|:--|
| Role-Play | Reads all sections; activates Interaction Model and Language Pattern |
| Writing-Style Imitation | Reads Language Pattern and Cognitive Model |
| Dialogue Generation | Reads Interaction Model, Emotional Pattern, Knowledge Boundary |
| Content Planning | Reads Values, Decision Framework, Behavioral Constraints |
| Character Consistency Check | Reads the full persona.md as ground truth for comparison |

---

*Persona Distiller -- Part of the agent-skills collection.*
*Persona Specification v1.0 -- references/persona-schema.md*
*License: MIT*

---

## 10. Failure Modes

Common ways a distillation can go wrong, how to recognize them,
and how to fix or prevent them.

### 10.1 Imitation Masquerading as Distillation

**Symptom**: The output reads like a highlight reel of the persona’s best quotes.
A downstream skill using this persona.md would just repeat things the persona has
already said, rather than generating new consistent responses.

**Root cause**: The distiller skipped pattern extraction and copied surface behavior.

**Fix**: Re-run from Step 5 (Stable Opinions) with stricter filtering. At Step 9
(Language Pattern), ensure you are describing patterns rather than reproducing examples.

### 10.2 Uniformly High Confidence

**Symptom**: All confidence scores are 0.9 or higher. The output looks too clean.

**Root cause**: No critical review was performed. The distiller assumed all claims
are equally well-supported.

**Fix**: Re-run the Consistency Check (Step 14). For each dimension, ask: how many
independent sources support this? Are they diverse in format and context?
Confidence should vary realistically across dimensions.

### 10.3 Empty Unknowns

**Symptom**: The Unknowns section is empty or contains only trivial entries.

**Root cause**: The distiller filled gaps with plausible traits instead of marking
them as unknown. This is the most dangerous failure mode because downstream skills
cannot distinguish between "strongly supported" and "invented."

**Fix**: Delete all claims that lack sufficient evidence. Move them to Unknowns.
Apply the test: if you had to defend this claim with source citations, could you?
If not, it belongs in Unknowns.

### 10.4 Context-Free Language Pattern

**Symptom**: The Language Pattern section lists traits but never mentions which
contexts they appear in. E.g. "sentence length: short" but the persona only writes
long sentences in formal essays and short ones in tweets.

**Root cause**: The distiller aggregated across all contexts without recording
context-specific variation.

**Fix**: Add context qualifiers to each Language Pattern sub-section. Note when
a trait is stable across contexts vs specific to one mode.

### 10.5 Silently Resolved Contradictions

**Symptom**: The output is internally consistent but the Evidence section has no
contradictions recorded. Given that all personas contain contradictions, this is
suspicious.

**Root cause**: The distiller chose one side without documenting the discarded one.

**Fix**: Go back to the fact table and look for conflicting claims. Record all
contradictions in Evidence, even the ones you resolved. If none exist, you may
be looking at too narrow a dataset.

### 10.6 Source Diversity Blindness

**Symptom**: Cognitive Model and Values have high confidence, but all sources are
public-facing interviews. The persona may be performing a role rather than expressing
authentic beliefs.

**Root cause**: The distiller treated source quantity as a proxy for confidence.

**Fix**: Source diversity must be a factor in confidence scoring. 50 interviews from
the same year = lower confidence than 5 interviews + 50 personal chat logs spread
across 3 years. Update the Confidence Matrix to reflect this.
