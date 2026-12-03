# Ghirbal | غربال

In Syria, when you want to know if the wheat is clean, you pass it through the ghirbal. The sieve. What falls through is dust. What stays is grain.

This is the ghirbal for writing. Pass any AI-generated or AI-assisted text through it. What survives is publishable. What doesn't needs another pass.

The ghirbal has 8 holes, like the 8 points of the Damascene star (النجمة الشامية). Each one checks a different dimension of the writing. A piece has to pass through all 8 to be clean.

---

## How to Run the Ghirbal

1. Take the output you want to review
2. Load the writer's **nafas file** (their voice reference, built using `nafas.md`)
3. Pass the output through all 8 angles below
4. Rate: **ردّه (send it back)**, **قريب (close)**, or **تمام (ships)**
5. If below تمام: fix the issues, run again
6. 3 passes maximum. After that, the best version ships with a note on what to watch for

---

## Before the Sieve: Whose Wheat Is This?

Ask one question before the 8 angles: who composed these sentences?

- Mark each sentence as the writer's own (copied from their answers or their bank, see `baydar.md`) or as glue the AI added.
- If more than about a fifth of the words are glue, send it back to the baydar. The writer answers another question or two, and the piece is assembled again.
- A draft the AI wrote from the nafas file alone can pass every angle below and still read as machine-made, to a detector and to a friend. We tested this; the result is in `baydar.md`.

The 8 angles check quality. This step checks whose it is. Do it first.

---

## The 8 Angles | ثمان زوايا

### 1. الصوت | Voice

Does this sound like the person whose nafas file you're checking against?

- Read the writing samples in the nafas file. Compare rhythm, sentence length, formality
- Does it use words and phrases from their natural vocabulary list?
- Would someone who knows this person recognize the writing as theirs?
- Is the register right for the context? (A tweet shouldn't read like a cover letter)

**How to check**: Read the output aloud. Then read one of the nafas writing samples aloud. Do they feel like the same speaker?

### 2. الإيقاع | Rhythm

Is the text alive or metronomic?

- Sentence length variation: are there fragments mixed with long sentences, or is everything 15-25 words?
- Paragraph length variation: some short (1 sentence), some longer (2-3), or all the same?
- Does the rhythm break when it should? (A short sentence after a long buildup creates impact)
- Are transitions natural or scaffolded? (Every paragraph starting with "Moreover" is a tell)

**How to check**: Count the words in 5 consecutive sentences. If they're all within 5 words of each other, the rhythm is flat. Human burstiness scores are 0.65-0.85; AI is 0.18-0.30.

### 3. الجسد | Body

Is the writing grounded in physical reality or floating in abstraction?

- Are metaphors drawn from the writer's actual domains (listed in their nafas)?
- Are claims specific: names, numbers, places, dates? Or vague: "many people," "significant impact," "various stakeholders"?
- Can you picture what's being described? Or is it corporate air?

**How to check**: Highlight every concrete detail (a number, a name, a place, a physical description). Then highlight every abstraction. If the abstractions outnumber the concretes, the body is missing.

### 4. النقاء | Purity

Is the text clean of AI contamination?

- Scan every word against the kill list in the nafas file
- Check every phrase pattern: -ing padding, copula avoidance, synonym cycling, false ranges, rule of three
- Check structural patterns: uniform paragraphs, transition scaffolding, linear progression
- Check for the fatal pattern: "This isn't X. This is Y." (any negation-then-correction)

**How to check**: This is the mechanical pass. Go through the kill list category by category. Every hit gets flagged with the exact word/phrase and which category it falls under. No exceptions, no "it works here." If it's on the list, it goes.

### 5. المادة | Substance

Does the output actually say something?

- Does it answer what was asked, or an adjacent, easier version of the question?
- Is anything padded? (The same idea restated in different words to seem thorough)
- Are there throat-clearing openings? ("In today's rapidly evolving..." = throat-clearing)
- Are there summary closings that restate the thesis? (The reader can remember what you said 4 paragraphs ago)
- If you deleted 30% of the text, would the meaning change? If not, 30% is padding.

**How to check**: Try to cut every paragraph in half. If you can do it without losing meaning, the original was padded.

### 6. البنية | Structure

Does the architecture feel human?

- Opening: Does it start with a scene, fact, or question? Or with a thesis statement / "In today's world"?
- Closing: Does it end with an image or direct statement? Or with a neat summary and motivational flourish?
- Paragraph architecture: Does every paragraph follow the same template? (Topic sentence → support → summary = AI template)
- Are there any single-sentence paragraphs? (Humans use these. AI rarely does.)
- Does the piece take a position, or does it "on the other hand" everything into neutrality?

**How to check**: Look at the first sentence of every paragraph. If they all follow the same pattern (topic sentence stating what the paragraph will be about), the structure is templated.

### 7. الروح | Soul

Is there a human in this text?

- Is the author present? First-person markers, subjective reactions, traces of the thinking process?
- Are there parenthetical asides, self-corrections, moments of uncertainty?
- Does the emotional register shift, or does it maintain one flat tone throughout?
- Is there humor where the writer would normally use humor?
- Does the text model the reader? (Anticipating objections, assuming shared knowledge, adjusting tone for the audience)

**How to check**: Look for the word "I." Look for parentheses. Look for questions. Look for moments where the writer admits uncertainty or reacts to their own argument. If none of these are present, the soul is missing.

### 8. الأرض | Ground

Is the writing rooted in lived experience or assembled from general knowledge?

- Does the writer's personal perspective appear where it should?
- Are stories specific (one person, one moment, one detail) or generic ("many people experience...")?
- Is there a signature move from the nafas file (the writer's characteristic rhetorical pattern)?
- For multilingual writers: do code-switches appear naturally where the nafas says they should?
- Does the text feel remembered or constructed?

**How to check**: Find the most personal sentence in the output. Does it feel like something this specific human would say from their specific life? Or could it have come from anyone?

---

## Rating

### ردّه | Ruddoh (send it back)
Multiple angles failing. AI vocabulary present. Flat rhythm. No author visible. Generic claims. Templated structure. The text could have been written by anyone about anything. Start over with the nafas file open.

### قريب | Qarib (close)
Most angles passing but 1-3 have specific fixable issues. Maybe a banned phrase slipped through, or the closing summarizes instead of landing, or the rhythm went flat in one section. Fix the specific issues and run again.

### تمام | Tamam (ships)
All 8 angles pass. The text sounds like the person. The rhythm breathes. The body is grounded. The kill list is clean. There's substance. The structure is human. The soul is present. The ground is specific. Would the writer send this without editing? If yes: tamam.

---

## Feedback Format

When reporting results, be specific. "The tone is off" tells the writer nothing. Name the angle, quote the text, cite the rule.

```
RATING: [ردّه / قريب / تمام]

PROVENANCE: [share of words that are the writer's own] — [glue sentences, quoted]

ANGLE 1 (الصوت): [pass/fail] — [specific observation]
ANGLE 2 (الإيقاع): [pass/fail] — [specific observation]
ANGLE 3 (الجسد): [pass/fail] — [specific observation]
ANGLE 4 (النقاء): [pass/fail] — [specific observation]
ANGLE 5 (المادة): [pass/fail] — [specific observation]
ANGLE 6 (البنية): [pass/fail] — [specific observation]
ANGLE 7 (الروح): [pass/fail] — [specific observation]
ANGLE 8 (الأرض): [pass/fail] — [specific observation]

ISSUES:
1. [Exact quote] — [Which angle, which rule from the nafas]
2. ...

WHAT SURVIVED THE SIEVE:
- [What's working well — acknowledge it]

FIXES:
1. [Concrete rewrite direction for each issue]
```

---

## For Teams and Multi-Agent Systems

If you're running multiple AI agents that write on behalf of the same person or brand:

1. Every agent gets the same nafas file as persistent context
2. Every agent's output gets passed through the ghirbal before it ships
3. The ghirbal agent should be independent from the writing agent (you don't grade your own wheat)
4. Store ghirbal results. Patterns in repeated failures reveal which aspects of the nafas need sharper definition

---

## A Note on Imperfection

The ghirbal is not a polish machine. Human writing has rough edges, false starts, and casual language. Those are features. If the output passes all 8 angles but feels too clean, too balanced, too symmetrical: that's the uncanny valley. A real voice has asymmetries. Protect them.

The goal is not perfect text. The goal is text that breathes.

نَفَس.
