# Full catalog of AI-writing patterns

Distilled from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
(retrieved July 2026), a community-maintained field guide with sourced research behind most
entries. Organized here as: the pattern, why it happens, examples, and the fix.

## Table of contents

1. [Content patterns](#1-content-patterns)
2. [Vocabulary](#2-vocabulary)
3. [Grammar and sentence structure](#3-grammar-and-sentence-structure)
4. [Style and formatting](#4-style-and-formatting)
5. [Communication artifacts](#5-communication-artifacts)
6. [Citations and factual grounding](#6-citations-and-factual-grounding)
7. [Meta-signals and summaries](#7-meta-signals-and-summaries)
8. [Ineffective indicators (don't overcorrect)](#8-ineffective-indicators-dont-overcorrect)

---

## 1. Content patterns

### 1.1 Inflated significance and legacy

The model puffs up arbitrary aspects of a topic into claims about broader importance.

Words to watch: *stands/serves as, is a testament/reminder, a vital/significant/crucial/
pivotal/key role/moment, underscores/highlights its importance, reflects broader, symbolizing
its ongoing/enduring/lasting, contributing to the, setting the stage for, marking/shaping the,
represents/marks a shift, key turning point, evolving landscape, focal point, indelible mark,
deeply rooted, has generated debate about, has prompted broader reflection on, raising
questions about*.

> ❌ "The institute was officially established in 1989, marking a pivotal moment in the
> evolution of regional statistics. Its founding represented a significant shift toward
> regional statistical independence and was part of a broader movement to decentralize
> administrative functions."
>
> ✅ "The institute was established in 1989 to take over statistical work previously done by
> the national office."

Subtype: over-emphasizing tenuous connections — a species' "role in the ecosystem", a town's
"place in the region's heritage", a library's "part in the community's story". Another
subtype: hedging that a subject is minor, then talking about its importance anyway ("Though it
saw only limited application, it contributes to the broader history of early aviation").

### 1.2 Superficial analyses (trailing participle clauses)

An "-ing" clause bolted to the end of a factual sentence, pretending to analyze it.

Words to watch: *highlighting/underscoring/emphasizing ..., ensuring ..., reflecting/
symbolizing ..., contributing to ..., cultivating/fostering ..., encompassing ..., enhancing
..., demonstrating ..., solidifying ..., valuable insights, align/resonate with*.

> ❌ "The station has supported passenger and express trains, contributing to the
> socio-economic development of the region. It has seen several modernization efforts,
> reflecting its continued relevance in the regional transportation landscape."
>
> ✅ "The station handles passenger and express trains. It was expanded in 2019 and again
> in 2023."

These clauses are unfalsifiable filler. Retrieval-augmented models attach them to named
sources that never said any such thing — which makes them worse than filler.

### 1.3 Promotional and advertisement-like language

Even when asked for neutral prose, models drift into travel-guide or press-release tone.

Words to watch: *boasts a, vibrant, rich, profound, enhancing, showcasing, exemplifies,
commitment to, natural beauty, nestled, in the heart of, groundbreaking, renowned, featuring,
diverse array, breathtaking, must-visit, stunning, seamlessly*.

> ❌ "Nestled within the breathtaking region of Gonder, the town stands as a vibrant community
> with a rich cultural heritage, offering visitors a fascinating glimpse into the diverse
> tapestry of Ethiopia."
>
> ✅ "The town is in the Gonder region. Most residents farm teff and raise cattle; a weekly
> market draws traders from nearby villages."

Newer models are subtler than older ones — less "the best", more soft glow ("communicates a
powerful emotional presence", "reinforcing the design's cohesion"). The glow is still the tell.

### 1.4 Vague attributions and overgeneralized opinions

Weasel wording: opinions assigned to unnamed authorities, one source inflated into many.

Words to watch: *industry reports, observers have cited, experts argue, some critics argue,
scholars note, is described in scholarship as, several sources/publications* (when few are
cited), *such as* (implying an unverified longer list).

Fix: name the person or publication, or own the claim, or cut it.

### 1.5 Canned notability and coverage claims

Asserting that a subject is covered rather than saying anything about it: "featured in Vogue,
Wired, and other prominent media outlets", "profiled in multiple independent publications",
"maintains an active social media presence". If the coverage says something, report what it
says. (The phrase "maintains an active social media presence" is nearly unique to AI text.)

### 1.6 Formulaic "Challenges" / "Future Outlook" endings

Template: "Despite its [praise], [subject] faces several challenges, including [list]...
Despite these challenges, [subject] continues to [vaguely positive assessment]." Often as
dedicated "Challenges", "Challenges and Legacy", or "Future Prospects/Outlook" sections at the
end of a rigid outline. The tell is the formula, not the topic — real writing discusses
specific difficulties where they belong.

### 1.7 "Refers to" definitional leads

Treating the title/term as the subject: "'Catchment area' refers to...", "The list of X is a
curated compilation of...". Write about the thing directly: "A catchment area is...".

---

## 2. Vocabulary

Research (Juzek & Ward 2025; Kobak et al. 2025, *Science Advances*; Reinhart et al. 2025,
*PNAS*; Washington Post analysis 2025) documents specific overused words. They co-occur:
where there's one, expect others. One instance means little; clusters are among the strongest
tells.

**By model era (approximate):**

- **2023–mid-2024 (GPT-4 era):** Additionally (sentence opener), boasts, bolstered, crucial,
  delve, emphasizing, enduring, garner, intricate/intricacies, interplay, key (adj.),
  landscape (figurative), meticulous(ly), pivotal, underscore, tapestry (figurative),
  testament, valuable, vibrant
- **Mid-2024–mid-2025 (GPT-4o era):** align with, bolstered, crucial, emphasizing, enhance,
  enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant
- **Mid-2025+ (GPT-5 era):** emphasizing, enhance, highlighting, showcasing, plus canned
  notability/coverage phrasing (§1.5)
- **Grok idiosyncrasies:** pseudo-scientific register — causal, empirical, correlate;
  persistent *underscore*; "X rather than Y" reversals.

Also widely observed in AI text though less formally studied: leverage, robust, seamless,
holistic, journey (figurative), realm, elevate, empower, unlock, harness, spearhead, foster,
navigate (figurative), ever-evolving, dynamic (adj.), comprehensive.

**The fix is not synonym substitution.** These words appear because the sentence is generic.
Make the sentence concrete and the word disappears on its own.

**Prefer plain words:** use > utilize, wrote > authored, moved > relocated, tried > attempted,
died > passed away, has > features/offers/boasts, about > approximately, before > prior to,
after > following, to > in order to.

---

## 3. Grammar and sentence structure

### 3.1 Copula avoidance

Documented ~10% drop in "is/are" usage in post-2023 LLM-influenced text. The model writes
"serves as", "stands as", "functions as", "operates as", "represents", "marks", "boasts",
"features", "offers", "refers to" where "is" or "has" belongs. Elaborate variants: "ventured
into politics as a candidate" for "was a candidate"; "began his career as" for "was".

> ❌ "Gallery 825 serves as the association's exhibition space. The gallery features four
> separate spaces."
>
> ✅ "Gallery 825 is the association's exhibition space. It has four rooms."

### 3.2 Negative parallelisms

The most recognizable AI cadence. Forms:

- "Not only X, but (also) Y"
- "It's not just X, it's Y" / "This isn't X — it's Y"
- "It is not X, but Y" / "not a mirror but a portal"
- "No X, no Y, just Z"
- "X rather than Y" (Grok-flavored when reflexive)

Any one instance is legitimate English. The AI tell is frequency — several per page — and
using it where no misconception needs correcting. Budget: at most one per document.

### 3.3 Rule of three

Triplets everywhere: "authenticity, consent, and dignity", "clarity, flow, and readability",
three parallel bullet examples, three adjectives. Used to make superficial analysis look
comprehensive. Vary list lengths deliberately.

### 3.4 Elegant variation / forced lexical diversity

Repetition penalties make models rotate synonyms and epithets for one referent: "the
platform... the solution... the ecosystem... the offering", or "Soviet artistic constraints...
the challenging climate of state-imposed norms... the confines of socialist realism".
Humans repeat the natural word. (Caveat: some non-native speakers are taught to avoid
repetition — this sign alone proves nothing.)

### 3.5 Uniform sentence rhythm

Human syntax per the research: simple is/has phrases, plain verbs, superlative and definitive
statements ("was the first", "is the only"), hedging qualifiers and intensifiers ("very",
"perhaps", "tends to"), and wordy-but-human constructions ("as a result of", "the fact
that"). AI prose is uniformly medium-length, uniformly subordinate-claused, never abrupt.
Vary. Short sentences land.

---

## 4. Style and formatting

| Pattern | Tell | Fix |
|---|---|---|
| Title Case Headings | "Impact of Technology and Digitalization" | Sentence case: "Impact of technology" |
| Bold-scatter | **key phrases** bolded mid-prose, "key takeaways" style | Bold almost nothing in prose |
| Inline-header lists | `- **Route Details:** text...` repeated | Write prose; use lists only for genuinely enumerable items |
| Em dash overuse | spaced dashes — punchy clause — every sentence | Commas, parens, colons; ration dashes |
| Emoji as formatting | 🚀 in headings/bullets | None unless the user's style uses them |
| Unnecessary tables | 3-row "Key statistics" tables | Prose |
| Curly/straight quote mix | " and " in one document | Match document convention |
| Skipped heading levels | h1 → h3 | Sequential levels |
| `---` before each heading | Markdown thematic-break habit | Remove |
| Conclusion sections | "In conclusion/In summary/Overall" restating | End when content ends |
| Wrong markup for target | Markdown in wiki/email/commit; `##` in a commit message | Use the target format's conventions |

Kill-on-sight phrases from older models that still appear: "In today's fast-paced world",
"In the ever-evolving landscape of", "digital age", "In the realm of".

---

## 5. Communication artifacts

Text meant for the chat user leaking into the deliverable:

- **Chat remnants:** "I hope this helps", "Certainly!", "Of course!", "Great question",
  "You're absolutely right", "Here's a template you can customize", "Would you like me to...",
  "Let me know if you need anything else", "feel free to".
- **Knowledge-cutoff / source-gap disclaimers:** "As of my last knowledge update", "as of
  [date]" (reflexive), "specific details are not widely documented", "based on available
  information", "sources are limited" — followed by speculation ("likely", "presumably",
  "maintains a low profile"). The claim that information is undocumented is itself
  speculation.
- **Didactic disclaimers (2022–2024 era):** "It's important to note that", "worth noting",
  "it is crucial to remember", "may vary". State the fact without the seatbelt.
- **Phrasal templates / placeholders:** "[Your Name]", "[Describe the specific section]",
  "[link to source]", "2025-XX-XX", "INSERT_SOURCE_URL", "PASTE_URL_HERE".
- **Prompt-refusal fragments:** "As an AI language model, I can't...".
- **Abrupt mid-sentence cutoffs** from token limits.
- **Process narration / canned assurance** (edit summaries, PR descriptions, replies):
  "ensured the text adheres to the style guide", "improved clarity, flow, and readability",
  "while preserving the original meaning", "added sourced content". Say what changed
  concretely ("shortened the intro; moved installation steps above usage") — not which
  virtues you upheld, what you didn't change, or that content is "sourced".

---

## 6. Citations and factual grounding

- **Fabricated references** — plausible-looking citations to sources that don't exist, DOIs
  that resolve to unrelated papers, invalid ISBNs, dead or made-up URLs. Never emit a
  citation you haven't verified.
- **Book citations without page numbers** for specific claims.
- **Tracking-parameter leaks:** `utm_source=chatgpt.com` (or openai/perplexity variants) in
  URLs — strip query tracking junk from links.
- **Internal markup leaks** (unambiguous AI tells; never let these survive): `contentReference
  [oaicite:0]`, `oai_citation`, `turn0search0`, `citeturn0news12`, `attributableIndex`,
  `[cite: 1]`, `[span_1][start_span]`, `grok_render_citation_card_json`, `【1†】`,
  `:::writing`, stray ````markdown` fences around the whole document.
- **Overemphasis on the existence of sources** instead of their content (§1.5).
- Placeholder or stale `access-date` values in citation templates.

---

## 7. Meta-signals and summaries

Patterns reviewers use that writers should know about:

- **Style shift:** text that abruptly doesn't match the author's other writing (or American
  English in a context that calls for another variety — models default to American English).
- **Edit summaries / commit messages:** verbose first-person virtue itemization ("Revised for
  clarity and compliance with the style guide; corrected promotional wording; preserved
  references") instead of terse content description. Mentioning what was *preserved* is a
  distinctly AI move.
- **Sectioned essay-comments:** long replies with headers, bold labels, numbered rebuttals,
  and a "Conclusion" — in venues where humans write two casual paragraphs.

## 8. Ineffective indicators (don't overcorrect)

These do NOT mark text as AI, and "fixing" them makes writing worse:

- Perfect grammar; formal or academic register per se
- Em dashes, curly quotes, or Markdown fluency in isolation
- Transition words in isolation (Additionally/Consequently/Notably once in a while is fine)
- Mixed casual/formal registers (that's just people)
- Bland prose (humans write plenty)
- Every individual word on the watch lists — a person can write "crucial"

The goal is not to write scared. It is to write with specificity, commitment, and a real
voice, which incidentally eliminates almost every pattern above. And when reviewing others'
text: these are signals, not proof — never accuse a writer of AI use on style alone.
