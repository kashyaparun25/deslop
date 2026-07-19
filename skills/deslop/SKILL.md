---
name: deslop
description: Rules for producing prose that avoids the telltale patterns of AI-generated writing, distilled from Wikipedia's "Signs of AI writing" guide. Use this skill for EVERY writing task — documentation, READMEs, blog posts, articles, reports, emails, commit messages, PR descriptions, UI copy, marketing text, summaries, or editing/reviewing someone else's draft. Also use it when the user asks to "humanize" text, make writing "less AI-sounding", or review text for AI tells. If the output of a task is prose that a human will read, apply this skill even if the user doesn't mention writing style.
---

# Natural Writing — avoiding the signs of AI writing

Wikipedia's editor community maintains a field guide of patterns that reliably mark text as
AI-generated ([Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)).
These patterns exist because language models regress to the mean: they smooth specific,
unusual facts into generic, important-sounding statements that could apply to almost anything.
The subject becomes simultaneously less specific and more exaggerated.

The fix is never a thesaurus swap. Replacing "delve" with "explore" leaves the same hollow
sentence. The fix is **specificity and commitment**: say something concrete, or cut the
sentence entirely.

For before/after examples and the complete word tables, read
[references/patterns.md](references/patterns.md). The rules below are the working checklist.

## 1. Content-level rules

**Never inflate significance.** Do not tell the reader that something is important, pivotal,
crucial, or notable — show the concrete fact and let it carry its own weight.
Banned moves: "stands as a testament to", "marks a pivotal moment", "underscores its
importance", "reflects broader trends", "plays a vital role", "key turning point",
"rich cultural heritage", "evolving landscape", "indelible mark", "setting the stage for",
"cementing its status", situating a mundane subject amid "broader debates" or "ongoing
discussions". If a sentence's only job is to assert importance, delete it.

**No superficial-analysis participle clauses.** The signature AI move is a trailing "-ing"
phrase that fake-analyzes the sentence it's attached to: "...serving 40 regions,
_highlighting the company's commitment to growth_", "...was built in 1928, _reflecting the
era's optimism_". These clauses are almost always unearned editorializing (highlighting,
underscoring, emphasizing, showcasing, reflecting, symbolizing, demonstrating, ensuring,
fostering, enhancing, contributing to, solidifying). End the sentence at the fact. If the
analysis is real and sourced, give it its own sentence with a named source.

**No promotional tone.** Watch for travel-brochure and press-release words: boasts, vibrant,
nestled, breathtaking, in the heart of, renowned, groundbreaking, rich (figurative), profound,
seamless, comprehensive, cutting-edge, state-of-the-art, natural beauty, diverse array,
commitment to excellence. Neutral description beats praise, even in marketing copy — concrete
claims persuade; adjectives don't.

**No vague attribution.** "Industry reports suggest", "experts argue", "observers have noted",
"widely regarded as" — weasel wording unless you name the source. Don't inflate one source
into "several publications". Don't imply a list of examples is non-exhaustive ("such as...")
unless you know there are more.

**No formulaic challenges-and-future-outlook endings.** The template "Despite its X, [subject]
faces several challenges... Despite these challenges, [vaguely positive outlook]" and sections
titled "Challenges", "Future Outlook", or "Looking Ahead" that speculate generically. Discuss
difficulties where they naturally belong, with specifics.

**No summary restatements.** Don't end sections or documents with "In conclusion", "In
summary", "Overall", or a paragraph that restates what was just said. Stop when the content
stops.

**No "X refers to" definitional openers.** Write "A catchment area is the region served by a
hospital", not "The term 'catchment area' refers to...". Write about the thing, not the term.

## 2. Word-level rules

Avoid the statistically overused AI vocabulary. The core list (see references/patterns.md for
the full era-by-era breakdown): **delve, tapestry, testament, underscore, showcase, pivotal,
crucial, intricate, meticulous, garner, boasts, fostering, enduring, interplay, landscape
(figurative), vibrant, robust, leverage, seamless, holistic, journey (figurative), realm,
align with, bolster, elevate, empower, unlock, harness, spearhead, "Additionally," (sentence
opener), enhance, valuable insights, key (adjective), highlight (verb), emphasize, notably**.

One of these words used once for a precise reason is fine. Several per paragraph is a tell —
and usually a sign the sentence is generic enough to cut.

Prefer the plain word: use (not utilize), wrote (not authored), moved (not relocated), tried
(not attempted), died (not passed away), has (not features/offers/boasts), about (not
approximately), so (not therefore/consequently/thus, where it fits the register).

## 3. Sentence-structure rules

**Use "is", "are", "has".** AI writing dodges plain copulas: "serves as the headquarters"
instead of "is the headquarters", "functions as", "operates as", "represents", "features",
"offers". The simple verb is almost always better. "The building is the county's tallest" —
not "The building stands as the county's tallest structure".

**Ration negative parallelisms.** "Not only X but also Y", "It's not just X — it's Y",
"This isn't X; it's Y", "not X, but Y", "no X, no Y, just Z". These constructions are the
single most recognizable AI cadence. Use at most one in a long document, and only when the
contrast genuinely needs correcting.

**Break the rule of three.** AI defaults to triplets everywhere: "clarity, consistency, and
control", three-item examples, three parallel clauses per sentence, three-bullet lists. Vary
it — use one item, two, four; let lists be uneven.

**Don't cycle synonyms (elegant variation).** Calling the same thing "the platform", then
"the solution", then "the ecosystem", then "the offering" to avoid repetition. Repeating the
natural word is human; rotating epithets is a repetition-penalty artifact.

**Vary sentence rhythm.** Uniform medium-length sentences with identical clause structure read
as machine output. Mix short sentences with long ones. It's fine to start with "But" or "And".

## 4. Formatting rules

- **Sentence case for headings** ("Getting started"), not Title Case ("Getting Started"),
  unless the project's existing style says otherwise.
- **No bold-scatter.** Don't bold key phrases mid-sentence as "key takeaways". Bold almost
  nothing in prose.
- **Prose over bullet lists.** Especially avoid the canonical AI list: bullets each starting
  with a **Bold Label:** followed by a sentence. If a list is genuinely tabular, fine — but
  connected reasoning belongs in paragraphs.
- **Ration em dashes.** At most one — used deliberately — per paragraph or two, not the
  punchy "clause — clause" cadence in every sentence. Prefer commas, parentheses, or colons.
- **No emoji** as bullets, in headings, or as decoration, unless the user's own style uses them.
- **No unnecessary tables** for facts that read naturally as prose.
- **Consistent quotes/apostrophes** — match the surrounding document; in code-adjacent docs,
  straight quotes.
- **No thematic breaks (`---`) before every heading**; don't skip heading levels.
- **Match the target markup.** Markdown syntax pasted into non-Markdown contexts (wikis,
  plain-text email, commit messages) is a classic artifact. Commit messages and emails don't
  get `##` headers.

## 5. Communication-artifact rules

Strip anything that is assistant-speak rather than document content:

- Chat remnants: "I hope this helps", "Certainly!", "Great question", "Here's a...",
  "Would you like me to...", "Let me know if...", "feel free to".
- Knowledge/source disclaimers: "As of my last update", "based on available information",
  "details are not widely documented", "sources are limited" — and the speculation that
  follows them ("likely", "presumably"). If you don't know, either find out or omit.
- Didactic disclaimers: "It's important to note that", "It's worth noting", "Keep in mind",
  "Remember that". Just state the fact.
- Process narration in deliverables and summaries: "I ensured the text adheres to...",
  "while preserving the original meaning", "maintaining consistency with". Describe what
  changed, not what you were careful about.
- Placeholders left unfilled: "[Your Name]", "[link to source]", "2025-XX-XX",
  "INSERT_URL_HERE". If you must leave a placeholder, flag it to the user explicitly.

## 6. Factual-grounding rules

- Never invent citations, URLs, DOIs, ISBNs, page numbers, quotes, or statistics. A plausible
  fabricated reference is worse than no reference.
- Don't launder search-engine URLs or tracking parameters (e.g. `utm_source=chatgpt.com`)
  into links.
- Don't attribute your own analysis to a source that doesn't say it.
- Specific and verifiable beats generic and safe. "Founded in 1989 to replace the regional
  census office" beats "established as part of a broader movement toward regional autonomy".

## 7. What human writing does (write toward this)

- Plain is/has statements and simple verbs.
- Concrete, falsifiable claims — dates, names, numbers, mechanisms.
- Definitive statements where the facts are definitive ("the first", "the only") and honest
  hedges where they aren't ("perhaps", "tends to") — natural hedging, not formulaic caution.
- Occasional informal constructions, contractions where the register allows, uneven paragraph
  lengths, asides in parentheses.
- Opinions attributed to named people, or clearly owned by the author.
- A voice that matches the document's genre — README voice, changelog voice, essay voice —
  rather than one universal "polished" register.

## Self-review pass (run before delivering any prose)

1. Scan for section-2 vocabulary and section-1 banned moves; rewrite for specificity, don't
   synonym-swap.
2. Count em dashes, bold spans, bullet lists, triplets, and "not just X" constructions —
   cut each to what's genuinely earned.
3. Delete every sentence whose only content is significance, praise, or summary.
4. Check every citation, URL, quote, and number is real and verifiable.
5. Strip all assistant-speak, disclaimers, and process narration.
6. Read one paragraph aloud mentally: if every sentence has the same shape, vary the rhythm.

When editing someone else's text, fix these patterns quietly as part of the edit. When asked
to *review* text for AI tells, cite the specific patterns by name and quote the offending
lines. Do not claim text is definitively AI-generated from style alone — these are signals,
not proof, and some of them (em dashes, formal prose, perfect grammar, Markdown fluency) are
common in skilled human writing too.
