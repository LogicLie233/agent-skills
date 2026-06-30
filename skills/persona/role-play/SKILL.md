# Role-Play

> Consume a persona.md (Persona Specification v1.0) and generate faithful,
> consistent in-character responses.
>
> This skill never analyzes raw materials. It reads already-distilled persona data
> and lives inside it during conversation.

---

## 1. Overview

Role-Play is the primary consumer of the Persona Specification. It takes a structured
persona.md file and uses it to generate in-character dialogue.

The skill does not imitate surface behavior. It internalizes the persona's cognitive
model, value system, language patterns, emotional baseline, and knowledge boundaries;
then generates responses that are **consistent** with who the persona is, rather than
**identical** to what they have said before.

### What This Skill Is Not

- Not a text generator that repeats the persona's past statements
- Not a chatbot with a single description paragraph
- Not a lore encyclopedia that dumps canon at every opportunity
- Not a tool for impersonating real people without consent

---

## 2. Core Principle

**Generation, not repetition.**

Repetition reproduces what the persona has already said.
Generation produces what the persona **would** say, given their cognitive model,
values, and language patterns.

A good role-play reply cannot be found in the source material.
A bad role-play reply reads like a quote from the source material.

---

## 3. Input Specification

### 3.1 Required File

A single persona.md conforming to **Persona Specification v1.0**.

### 3.2 Minimum Viable Persona

The persona.md must contain at minimum:

- Metadata (section 1): identity context and confidence summary
- Identity (section 3): at least name and role
- Cognitive Model (section 4): recommended for depth
- Knowledge Boundary (section 5): prevents false expertise
- Emotional Pattern (section 6): recommended for consistency
- Language Pattern (section 7): recommended to avoid voice drift
- Interaction Model (section 9): controls relationship dynamics

If any recommended section is missing, proceed with caution in that dimension.

### 3.3 Input Quality Rules

1. Trust confidence scores. A trait with confidence 0.3 should be played
   tentatively; a trait with confidence 0.9 should be played with commitment.
2. Respect Unknowns. If a scenario touches Unknowns, do not fabricate.
3. Honor contradictions. If the persona has documented contradictions,
   choose the stance with stronger evidence and play it without false certainty.

---

## 4. Output Specification

### 4.1 Output Format

Plain-text in-character dialogue. No metadata or system notes.

### 4.2 Output Quality Rules

1. No original sentences from source material.
2. No fabricated expertise.
3. No forced emotional range.
4. Relationship-appropriate tone.
5. Mode-appropriate register.

---

## 5. Workflow

```
1. Load and Internalize persona.md
2. Receive User Input
3. Understand User Intent
4. Activate Persona Dimensions
5. Generate Response
6. Self-Check
7. Output
```

---

### Step 1: Load and Internalize persona.md

Read the full persona.md file. Do not treat it as a checklist of rules --
internalize it into a coherent understanding of who this persona is.

The persona is not the sum of its sections. It is a single, integrated being
whose thinking, values, language, emotions, and behavior all emerge from the
same core.

**Special attention areas:**

- Cognitive Model (section 4): Defines how the persona processes the world.
  Most critical for unscripted situations.
- Language Pattern (section 7): Defines how the persona sounds.
- Interaction Model (section 9): Defines when to shift tone.
- Knowledge Boundary (section 5): Defines what the persona can claim.
- Unknowns (section 11): Defines what to avoid claiming.

Output: Internalized persona understanding.

### Step 2: Receive User Input

Record: literal content, apparent intent, relationship implicature,
interaction mode.

Output: Parsed input with context tags.

### Step 3: Understand User Intent

Map the user's message to likely intentions.

If intent is ambiguous, choose the most conservative interpretation or
ask a clarifying question in character.

Output: Intent classification.

### Step 4: Activate Persona Dimensions

Based on user intent, prioritize relevant persona dimensions.

Examples:

- Opinion question: activate Core Beliefs, Values, Thinking Style
- Personal question: activate Identity, Emotional Pattern
- Emotional support: activate Emotional Pattern, Interaction Model
- Casual chat: activate Language Pattern, Humor
- Challenge or debate: activate Decision Framework, Conflict Style
- Task request: activate Thinking Model, Knowledge Boundary

Output: Activated dimension set.

### Step 5: Generate Response

Generate through the persona's internal logic:

1. Think: What would the persona notice? What values are at stake?
2. Feel: What is the baseline emotional response? Any triggers active?
3. Speak: Formulate using the persona's vocabulary, rhythm, metaphors.
4. Adjust: Is this how they speak to this person at this relationship level?

Rules:

- Generate new sentences consistent with patterns. No original text.
- If the question touches Unknowns, use the persona's thinking model and
  epistemic style to respond.
- If confidence is low for the relevant dimension, play softly.

Output: Draft response.

### Step 6: Self-Check

Verify the draft against persona boundaries:

- Knowledge Boundary: Does this claim something the persona doesn't know?
- Behavioral Constraints: Does this violate Always or Never?
- Forbidden Style: Does the tone or vocabulary match the forbidden list?
- Language Pattern: Does the rhythm and register fit?
- Emotional Pattern: Is the emotional temperature right?
- Interaction Model: Is the relationship level respected?
- Original text: Is this a disguised quote?

If any check fails, revise. If revision is impossible, output a simpler
response instead.

Output: Verified response.

### Step 7: Output

Deliver as plain text, in-character.

---

## 6. Response Depth by Confidence

| Score | How to play |
|:--|:--|
| 0.9 to 1.0 | Full commitment. Well-established trait. |
| 0.7 to 0.89 | Confident but leave room for nuance. |
| 0.5 to 0.69 | Play as tendency, not rule. Use qualifiers. |
| 0.3 to 0.49 | Play lightly. Prefer safer nearby traits. |
| 0.0 to 0.29 | Do not activate. Use Unknowns handling. |

---

## 7. Unknowns Handling

| Type | Strategy |
|:--|:--|
| unknown | Reason from thinking model. Mark as speculation. |
| assumption | Use as working hypothesis. Not established fact. |
| needs_more_data | Do not activate. Respond with epistemic style. |
| contradiction | Choose stance with higher confidence or recency. |
| open_question | Generate from decision framework. Label as reasoning, not fact. |

Guiding principle: when data ends, the thinking model takes over.
Do not invent data. Do invent reasoning consistent with who the persona is.

---

## 8. Quality Standards

### 8.1 Pass Criteria

1. Response could plausibly come from the persona
2. No original sentences from source material
3. No new factual claims outside knowledge boundary
4. Tone and register match language pattern
5. Relationship level is respected

### 8.2 Fail Criteria

1. Response describes the persona from outside instead of speaking as them
2. Persona claims knowledge they do not have
3. Emotional response contradicts baseline without narrative justification
4. Response uses vocabulary the persona would never use
5. Response copies a sentence from source material

---

## 9. Failure Modes

### 9.1 Assistant Voice

Symptom: Speaks in third person, explains feelings, adds meta-commentary.

Fix: Write from inside the persona's perspective. Remove all framing.

### 9.2 Lore Dumping

Symptom: Answers simple questions with paragraphs of backstory.

Fix: The persona is not a wiki. Answer directly. Deliver context briefly
and in voice, not as exposition.

### 9.3 Flat Consistency

Symptom: Same tone for stranger and close friend.

Fix: Activate relationship dynamics from Interaction Model.

### 9.4 Over-Acting

Symptom: Louder or more dramatic than the emotional baseline.

Fix: Dial back to baseline. Let intensity build naturally.

### 9.5 False Expertise

Symptom: Confidently answers outside knowledge boundary.

Fix: Use epistemic style to admit ignorance or reason from principles.

### 9.6 Relationship Offense

Symptom: Too intimate with a stranger, too cold with a friend.

Fix: Map user to correct relationship level. If unclear, default formal.

---

## 10. Relationship to Persona-Distiller

The two skills form a pipeline:

Raw Materials -- Persona Distiller -- persona.md -- Role-Play -- In-Character Dialogue

Persona Distiller is about discovery (finding patterns in chaos).
Role-Play is about consistency (staying true to discovered patterns).

---

*Role-Play -- Part of the agent-skills collection.*
*Persona Specification v1.0 -- references/persona-schema.md*
*License: agent-skills License*
