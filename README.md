# Naming Gauntlet

A **[Claude Code](https://claude.com/claude-code) skill** for naming things — and, more to the point, for killing the names that shouldn't survive.

Generating plausible names is easy, and language models already do it well. What gets skipped is the part that actually decides outcomes: generating at real volume, honest phonetics, trademark strength, verified availability, and knowing whose taste is being served. This skill exists to close those five gaps.

It is not a naming tutorial.

## Why "gauntlet"

Because that's the shape of the work. From the naming industry's own published figures:

| Firm | Generated | Shortlist | To legal | Ships |
|---|---|---|---|---|
| Lexicon | 2,000–3,000 | ~250 → 50–100 | ~40 | 1 |
| Catchword | ~2,000 | ~200 | a handful | 1 |
| Ford Edsel | 18,000 | — | — | 1 |

Trademark clearance alone kills 60–70% of candidates. A shortlist of eight has no survivors to spare.

## Install

Clone directly into your skills directory:

```bash
git clone https://github.com/abdulmunim852/naming-gauntlet.git ~/.claude/skills/naming-gauntlet
```

For a single project instead of globally, clone into `.claude/skills/` at the project root.

That's the whole skill install. There is nothing to register or configure — Claude Code discovers any folder in `.claude/skills/` that contains a `SKILL.md`.

Verify it loaded by asking Claude to list its skills, or just invoke it:

```
/naming-gauntlet
```

### Install as plugins

The repository also includes plugin packages and marketplaces for Codex and Claude Code.

For Codex, add the repository marketplace, then install **Naming Gauntlet** from the Plugins Directory:

```bash
codex plugin marketplace add .
```

For Claude Code, add this repository as a marketplace and install the plugin:

```text
/plugin marketplace add <owner>/<repo>
/plugin install naming-gauntlet@naming-gauntlet-marketplace
```

## How this skill is structured

Skills use **progressive disclosure** — different parts load at different times, so a large skill costs almost nothing until you actually use it.

```
naming-gauntlet/
├── SKILL.md          ← required, exact filename, must sit at the root
└── references/       ← optional deep material, loaded on demand
```

| Stage | What loads | Size here |
|---|---|---|
| Every session starts | Only the `description:` field from `SKILL.md` | one line |
| Skill is invoked | The body of `SKILL.md` | 10.5 KB |
| Only when relevant | A single `references/` file | 27–47 KB each |

`SKILL.md` is deliberately small. It holds the rules and the decision-making, and points at the deep files; the `references/` folder holds ~250 KB that is never read unless the task calls for it. A naming job that turns out not to need trademark screening never pays for `screening.md`.

This is also why `description:` in the frontmatter matters more than the skill's name — it is the only part present at all times, and it's what determines whether the skill gets found.

## What's inside

| File | Contains |
|---|---|
| `SKILL.md` | The gates, the funnel, the five skipped steps, presenting and deciding |
| `references/phonetics.md` | Sound symbolism with confidence tags, effect sizes, replication scorecard |
| `references/structure.md` | Stress and rhythm, length, formation techniques, roots, phonotactics |
| `references/psychology.md` | Why names feel inevitable; the fluency/distinctiveness optimum; testing |
| `references/industry.md` | The 7-step professional process, funnel numbers, briefs, scorecards, costs |
| `references/screening.md` | Trademark, clearance, domains and handles, cross-linguistic failure, SEO |
| `references/fiction.md` | Characters, heroes, villains, places, naming systems, game abilities |
| `references/taste.md` | Taste elicitation instrument, aesthetic → phonetics mapping, archetypes |

## The first thing it asks

Before anything else, the skill splits the problem in two, because the two invert completely:

|  | **Differentiation name** | **Retrieval name** |
|---|---|---|
| Examples | company, product, brand, character | skill, function, API endpoint, schema |
| Its job | be distinctive, ownable, defensible | be **found** by someone searching |
| Cleverness | an asset | a **defect** |
| Volume generation | essential | usually overkill |
| Trademark screening | required | irrelevant |

Getting this wrong is the most common failure — most naming advice on the internet is written for the left column and applied to the right.

This repository's own name was chosen by running the skill on itself.

## A sample of what it enforces

- **No sound is globally good.** The same nonword tested well for a convertible and badly for an SUV. "Plosives are strong" is meaningless without a category argument.
- **Effect sizes are small.** Of ten influential sensory-marketing findings, two survived replication at roughly half the original size. Phonetics is a tiebreaker, never a strategy.
- **Most naming folklore is fabricated.** The Chevy Nova "no va" story is debunked. The Ford Pinto one is chronologically impossible.
- **Verify, never guess.** "I did not check" beats "probably taken." Screening is graded, and a partial pass reporting itself as a full one is worse than no pass at all.
- **Don't seek consensus.** Intel's executives split over *Pentium*. Andy Grove read the split as a signal of strength.

## License

[MIT](LICENSE) © 2026 Abdul Munim — use it, fork it, ship it.
