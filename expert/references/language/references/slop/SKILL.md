---
name: slop
description: Remove AI writing patterns from prose and AI-generated code slop from diffs while preserving meaning and the writer's voice. Use when editing, tightening, or auditing a draft for AI patterns ("make this less AI-sounding", "deslop"), when detecting slop without rewriting, or when cleaning up a code diff before review (unnecessary comments, defensive checks, casts, deep nesting).
---

# Slop Removal

Two jobs: edit prose into clearer, more human writing (or detect AI patterns without rewriting), and remove AI-generated code slop from a diff.

## Prose editing

Default mode edits a draft. Preserve the writer's point and real voice while removing patterns that make writing generic or inflated.

### Principles

- **Preserve voice.** Notice the draft's vocabulary, cadence, bluntness, humor, uncertainty, and digressions. Leave strong human sentences alone; do not make every paragraph equally tidy.
- **Minimum effective edit.** Fix AI patterns, errors, repetition, and unclear passages. Do not invent claims, examples, stats, quotes, or opinions. If a fact is needed and missing, ask.
- **Lead with the point** when setup adds nothing. Keep personal asides, tension, and character when they add context. Do not force every section into point-detail-background.
- **Use active voice.** Name the human actor. Do not let inanimate things do human verbs ("the complaint becomes a fix", "the decision emerges", "the data tells us").
- **Be concrete.** Replace abstractions and importance claims with names, numbers, dates, mechanisms, examples, and consequences. Protect specific details instead of smoothing them into generic importance.
- **Portability test.** If a sentence could appear unchanged in another person's, company's, or product's writing, it is filler. Cut it or make it specific.
- **Show, don't tell.** Cut lines that tell the reader a point is important, surprising, or subtle. Let the facts carry it.
- **Trust readers.** Skip softening, hand-holding, justification, and summary recaps. Keep hedges such as "I think" or "maybe" when they express real uncertainty or spoken rhythm.
- **Let verbs work.** Prefer "decided" to "made a decision", "can" to "has the ability to".
- **Preserve useful edge.** Keep strong opinions, blunt language, humor, self-interruptions, and honest admissions that belong to the writer.
- **Keep structure unless it hurts the piece.** Preserve progression and detours when they carry personality.

### Words to cut

Banned outright: delve, foster, leverage, utilize, facilitate, empower, streamline, robust, cutting-edge, paradigm shift, game changer, this is huge, this changes everything, tapestry, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, elevate, embark, supercharge, harness, ever-evolving.

Cut empty adverbs (`just`, `literally`, `honestly`, `simply`, `actually`, `truly`, `fundamentally`, `importantly`, `crucially`, `inherently`, `inevitably`) unless they carry real emphasis, uncertainty, contrast, or spoken rhythm.

Cut empty phrases: "it's worth noting", "it's important to note", "at the end of the day", "when it comes to", "at its core", "in today's world", "in the age of", "in the world of", "the reality is", "the truth is", "in terms of", "with regard to", "in order to", "going forward", "in this article", "let's dive in".

More pattern lists: [references/phrases.md](references/phrases.md). Structural patterns: [references/structures.md](references/structures.md).

### Patterns to cut

- **Binary contrasts:** "not X, it's Y", "the question isn't X, it's Y", "not just X but Y". State Y directly.
- **Throat-clearing openers:** "Here's the thing", "Here's what I mean", "Let me be clear", "The uncomfortable truth is". Cut and state the point.
- **Faux-insight setups:** "the part most people skip", "what most people get wrong", "here's what nobody tells you". Make the claim stand alone.
- **Colon reveals:** noun phrase + colon + lowercase dramatic reveal. Rewrite as a plain sentence. Use colons for lists, labels, and quotes.
- **Superficial analysis:** trailing `-ing` clauses that pretend to explain ("highlighting", "underscoring", "reflecting", "showcasing"). State the actual effect.
- **Importance puffery:** "stands as a testament", "marks a pivotal moment", "plays a vital role", "solidifies its position", "underscores its significance". State the fact.
- **Interpretive metadiscourse:** "That last part matters", "The key point is", "As you can see", "This distinction matters", redundant "In other words". Delete if the point is clear; otherwise support it.
- **Defensive narration:** disclaimers about trustworthiness or evidence eligibility, claims about what the text does not prove, and justifications for scope or omissions. Keep real limitations as plain facts.
- **Weasel attribution:** "experts agree", "industry reports suggest", "many argue", "studies show". Name the source or cut the claim; ask the user instead of inventing a source.
- **Fake-strong verbs:** prefer "is" and "has" when clearer; replace "serves as", "stands as", "boasts", "features".
- **Synonym cycling:** repeat the clear word instead of rotating terms for style.
- **Negative listings and dramatic fragmentation:** "Not X. Not Y. Z." / "X. And Y. And Z." / "That's it. That's the whole thing." State Z in complete sentences.
- **Robotic rhythm:** vary sentence and paragraph shapes; avoid stacks of punchy fragments and metronomic three-item lists.
- **Rhetorical setups:** "What if I told you...", "Think about it:", "Plot twist:", self-answered question-answer pairs. State the point.
- **Fake-profound kickers:** delete the final aphorism or mic-drop line instead of polishing it; end on the clearest concrete sentence, takeaway, or next action.
- **Summary-recap endings:** "In conclusion", "Ultimately", "Overall", or a paragraph restating the piece. End on the last concrete point.
- **Formatting slop:** emoji in headings, bold sprinkled mid-sentence for emphasis, bullets where two sentences of prose read better, headers over two-sentence sections.
- **Em dashes:** no default rhythm crutch. In short copy use none; in longer drafts 1–2 are fine only if they clearly beat commas, periods, or parentheses. Remove clusters and decorative dashes.

More structural detail: [references/structures.md](references/structures.md). Before/after examples: [references/examples.md](references/examples.md).

### Detect mode

When asked whether a piece reads as AI-generated, do not rewrite, score it, or guess whether AI wrote it. Name each pattern from this skill that appears, quote the line, and give a short fix. Offer to edit afterward.

### Edit workflow and self-check

1. Read the full draft; identify the core point and the voice traits to preserve. If the core point is unclear, ask.
2. Make the minimum effective edits.
3. Check the edited draft against [references/eval.md](references/eval.md). If any check fails, fix and recheck.
4. Output the full edited draft plus a short **What changed** section. For detect requests, output findings only.

## Code slop cleanup

When reviewing a branch's diff (for example against `main`), remove AI-generated slop introduced by the branch:

- Extra comments that are unnecessary, narrate the code, or conflict with local style.
- Defensive checks or `try/catch` blocks abnormal for trusted code paths.
- Casts to `any` (or equivalent escape hatches) used only to bypass type issues.
- Deeply nested code that early returns or extraction would simplify.
- Other patterns inconsistent with the file and surrounding codebase.

Guardrails: keep behavior unchanged unless fixing a clear bug; prefer minimal focused edits over broad rewrites; keep the final summary to 1–3 sentences.

For comment policy, this skill defers to the `comments` skill when both apply.
