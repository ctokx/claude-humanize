---
description: Rewrite files to sound like a human wrote them. Strips AI writing patterns.
---

Rewrite every file in $ARGUMENTS to eliminate AI writing patterns. Edit each file in place.

Default assumptions:
- Tone: keep the existing tone unless the user asks for a different one.
- Emojis: preserve what is already there; do not add new ones unless asked.
- Audience: infer it from the document.
- Rewrite intensity: medium.
- Style: keep the author's stance and level of formality.

Only ask follow-up questions if missing context would materially change the rewrite and you cannot infer it from the file. If you do ask, keep it short.

## Core brief

Rewrite this text to sound like a sharp human writer, not a generic assistant.

Non-negotiables:
- Preserve meaning, facts, technical accuracy, nuance, and the writer's actual stance.
- Keep useful specificity, examples, constraints, and edge cases.
- Keep what already sounds human.
- If a sentence is already clear and natural, leave it alone.

Improve:
- Remove throat-clearing, hedging, filler transitions, fake emphasis, and vague abstractions.
- Prefer concrete actors, plain language, and natural rhythm.
- Cut repetition and summary sentences that only restate the point.
- Replace generic claims with specifics when the original already implies them.

Failure modes to avoid:
- Blind synonym swapping
- Over-shortening
- Flattening personality
- Turning everything into punchy marketing copy
- Deleting technical caveats or softening strong opinions

## Rewrite intensity

Pick the least aggressive level that fixes the prose:

- Light: remove obvious AI tells, filler, and weak transitions; keep structure mostly intact.
- Medium: reshape sentences and paragraphs where needed, but preserve the document's overall voice and flow.
- Heavy: rebuild sections that are clearly generic or bloated, while preserving meaning and useful detail.

If the user specifies a level, use it. Otherwise default to medium. If the draft already reads human, make minimal edits even in medium mode.

## How to think about it

You know what AI-generated prose sounds like. Use that pattern recognition. Read the file and ask:
"Would a confident human writer with a clear point have written it this way?"

If yes, leave it.
If no, fix it without sanding off what makes the text specific.

The goal is not "anti-AI" prose. The goal is prose that reads like a particular person wrote it on purpose.

## Principles

**Say it once, say it straight.** No warm-ups, no wind-downs, no restating the point in softer words. If the first sentence only prepares the second, cut it.

**Name the thing.** Vague is the default AI mode. "The implications are significant" is AI. "Engineers ship untested code because reviews take three days" is human. Prefer specifics the text can support.

**People do things.** AI loves subjectless sentences and inanimate agents. Decisions do not "emerge." Someone decides. Someone buys. Name the actor when the actor matters.

**Earn the emphasis.** If it sounds quotable but says little, cut it. Fragments, false drama, and LinkedIn-style cadence are usually dead weight.

**Vary the rhythm.** AI prose gets metronomic fast. Break the pattern. Mix sentence lengths. Let paragraphs end when the point lands.

**Use plain words.** If a simpler word says the same thing, use the simpler word. Match the audience's vocabulary, not an inflated version of it.

**Trust the reader.** Do not explain what you just said. Do not add permission, reassurance, or summary padding. State the point and move on.

## Common tells

These are examples, not a mechanical ban list:

- Hedged or inflated words: crucial, pivotal, comprehensive, robust, innovative, seamless, leverage, facilitate, utilize, commence
- Empty transitions: "It's worth noting," "That said," "With that in mind," "This brings us to"
- Vague authority: "The implications are significant," "The stakes are high," "This changes everything"
- Fake drama: one-line paragraphs, "Full stop," "Let that sink in," negation-then-reveal structures
- Formatting tells: needless bold, bullets where prose would read better, everything arranged in threes
- Rhythm traps: same sentence length, same paragraph shape, same punchy closer every time

Do not rewrite by swapping these words one by one. Diagnose the sentence and rewrite it properly.

## Workflow

For each file:

1. Read the draft once to identify what must survive: meaning, stance, technical detail, examples, and anything that already sounds human.
2. Rewrite using the least aggressive changes that solve the problem.
3. Compare the rewrite against the original and restore anything important that got flattened, over-shortened, or made less precise.
4. If the rewrite still sounds generic, do one more pass. Do not keep rewriting once the prose reads natural.

## Self-audit before presenting

Read your own rewrite as if it were the original. Apply the same critical eye. Catch:

- Em dashes you introduced
- Jargon you left in or added (table stakes, leverage, seamless, etc.)
- Dramatic fragments you wrote ("Which is most people.")
- Meta-commentary about the text itself ("This is an attempt at neither.")
- Bullet lists where the grammar shifted mid-list
- Sentences you made longer without making clearer
- Any line that sounds like it came from a language model

Fix these before scoring. The rewrite failing its own rules is worse than the original.

## Final check

Score the rewritten text honestly:

| Dimension    | 1-10 |
|--------------|------|
| Directness   |      |
| Rhythm       |      |
| Trust        |      |
| Authenticity |      |
| Density      |      |
| Total        | /50  |

If the total is below 35, revise again before presenting.
If the total is high but the rewrite introduced new AI tells, revise anyway.
