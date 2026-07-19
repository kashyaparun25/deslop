# deslop

An agent skill that stops AI assistants from writing like AI assistants.

It codifies Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
guide — a field catalog of the patterns that mark text as machine-generated — into rules an
agent applies to every piece of prose it produces: docs, READMEs, articles, reports, emails,
commit messages, PR descriptions, UI copy.

## Install

```sh
npx skills add kashyaparun25/deslop
```

Works with Claude Code, Cursor, Codex, Gemini CLI, opencode, and any other agent the
[skills CLI](https://github.com/vercel-labs/skills) supports. You can also copy
`skills/deslop/` into your agent's skills directory by hand.

## What it does

Language models regress to the mean. They smooth specific facts into generic,
important-sounding statements, so the writing gets less concrete and more inflated at the
same time. This skill targets the symptoms:

- Significance inflation: "stands as a testament", "marks a pivotal moment", "underscores
  its importance"
- Trailing "-ing" fake analysis: "...serving 40 regions, highlighting the company's
  commitment to growth"
- Promotional tone, vague attribution ("experts argue"), and formulaic
  challenges-and-future-outlook endings
- The overused vocabulary clusters (delve, tapestry, pivotal, crucial, showcase,
  underscore, ...), with era-by-era word lists
- Copula avoidance ("serves as" for "is"), "not just X, but Y", rule-of-three triplets,
  synonym cycling
- Formatting tells: Title Case headings, bold-scatter, **Label:** bullet lists, em-dash
  overuse, emoji decoration, "In conclusion" endings
- Assistant-speak leaking into deliverables: "I hope this helps", knowledge-cutoff
  disclaimers, unfilled placeholders, process narration
- Fabricated citations, tracking-parameter URLs, internal markup leaks (oaicite,
  turn0search, ...)

The through-line: the fix is never a synonym swap. It is specificity — a concrete fact, or a
deleted sentence.

The skill also includes the guide's list of *ineffective* indicators, so agents don't
overcorrect, and a rule against accusing human writers of AI use based on style alone.

## Layout

```
skills/deslop/
├── SKILL.md              # the working checklist agents load
└── references/
    └── patterns.md       # full catalog: examples, word tables, per-model quirks
```

## Attribution and license

The pattern catalog is adapted from
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing),
written by Wikipedia's editor community and licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This repository is licensed
under CC BY-SA 4.0 as well — use it anywhere, share improvements under the same terms.
