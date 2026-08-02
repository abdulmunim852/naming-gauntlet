---
name: naming-gauntlet
description: Use when naming a company, product, brand, studio, character, place, faction, feature, or ability — when name candidates keep getting rejected and nobody can say why — when a shortlist needs trademark, domain, handle, or cross-language screening — when someone asks whether a name is any good — or when deliberating over a name whose job is to be found rather than owned, such as a skill, public API, or schema.
---

# Naming Gauntlet

## Overview

Generating plausible names is easy and agents already do it well. **What gets skipped is the part that decides outcomes:** volume, honest phonetics, trademark strength, verified availability, and knowing whose taste is being served.

This skill exists to close those five gaps. It is not a naming tutorial.

## When to use

- Naming anything: company, product, studio, feature, character, place, faction, ability
- A shortlist exists and needs screening
- Candidates keep being rejected and nobody can say why
- Someone asks "is this name good?"

**Not for:** renaming an established brand with real equity. That is a write-off decision, not a naming decision — read `references/screening.md` §8 first, where Consignia, Tronc, X and Max all made the same mistake.

## First: is this a differentiation name or a retrieval name?

Ask before anything else, because the two invert.

| | **Differentiation name** | **Retrieval name** |
|---|---|---|
| Examples | company, product, brand, studio, character, place | skill, function, variable, file, table, config key, API endpoint, ticket title |
| Its job | be distinctive, ownable, defensible | be **found** by someone searching for it |
| Target on the distinctiveness spectrum | suggestive → arbitrary → fanciful | **generic or descriptive** |
| Cleverness | an asset | a **defect** |
| Volume generation | essential | usually overkill |
| Trademark, domains, handles, linguistic screening | required | irrelevant |

**Everything below this section is written for differentiation names.** For a retrieval name, invert the trademark advice — descriptiveness is a liability in commerce and the entire objective here. Match the house style of the surrounding names, put the word a searcher would type in the name itself, and stop. Being memorable at the cost of being findable makes it worse.

## The three gates — apply before any phonetic reasoning

Skipping these produces confident nonsense.

1. **No sound is globally good.** Lowrey & Shrum (2007): the *same* nonword was preferred for a convertible and dispreferred for an SUV. "Plosives are strong, so use plosives" is meaningless without a category argument. Decide the target attribute and check category fit *first*.
2. **Effect sizes are small.** A 2022 replication of ten influential sensory-marketing findings: two survived, at roughly **half** the original size (r ≈ .25). Phonetics is a tiebreaker between viable names, never a strategy.
3. **Most naming folklore is fabricated.** Chevy Nova "no va" is debunked. Ford Pinto→Corcel is chronologically impossible. The K-effect failed to replicate in 2016. Never repeat a naming anecdote without checking `references/screening.md` §10.

## Generate at volume — the number matters

Professional funnels, from firms' own published figures:

| Firm | Generated | Shortlist | To legal | Ships |
|---|---|---|---|---|
| Lexicon | 1,000–1,500 min; typically 2,000–3,000 | ~250 → 50–100 | ~40 presented | 1 |
| Catchword | ~2,000 | 10% (~200) | a handful | 1 |
| Ford Edsel | 18,000 | — | — | 1 |

**Trademark clearance alone kills 60–70% of candidates.** A shortlist of eight has no survivors to spare.

Catchword's Law of Name Availability: **"The more you like a name, the less likely it is to be available."** People like what feels familiar; it feels familiar because someone is already using it.

**Generate 40+ before judging anything.** The professional figure is thousands; 40 is the floor at which a *single pass* stops being a shortlist. It is not a target — it is the point below which you are choosing, not generating. Judging during generation caps the pool at whatever you thought of first.

Use `references/structure.md` §3 for formation techniques and §5 for the root glossary. **Map the competitive set first and target its empty cells** — `references/industry.md` §1 and §4.

**When one lexicon keeps failing, the lexicon is the problem, not the names.** A category's obvious vocabulary is the one every competitor fished first. Move to an adjacent field that shares the concept but not the industry — a video studio mining pigment and coatings rather than cinematography, a finance app mining navigation rather than money.

## The five things that get skipped

**1. Volume.** Eight candidates is a shortlist, not a generation round. Judgment during generation caps the pool.

**2. Phonetic reasoning — gated.** Sound is real but weak and category-relative. `references/phonetics.md` has the sourced mappings with confidence tags. Two errors to avoid: /l/ and /r/ are opposites (/l/ round and feminine, /r/ spiky and masculine), and *Thanos* has no voiced obstruents — "hard consonants = power" is too crude to be useful.

**3. Trademark strength, not just conflict.** Place every finalist on the distinctiveness spectrum: **generic → descriptive → suggestive → arbitrary → fanciful**. Descriptive marks are barely registrable and let competitors use near-identical names. Suggestive is the commercial sweet spot. **Forming a company confers no trademark rights.** See `references/screening.md` §1.

**4. Verify, never guess — and grade the verification.** Say "I did not check" rather than "probably taken." Sound counts as much as spelling in confusion analysis — respelling a taken name does not clear it. Run the ordered checklist in `references/screening.md` §9, cheapest-kill-first.

Screening is graded, not binary. State which of the three you achieved:

| Level | Means |
|---|---|
| **Found a conflict** | Definitive. Kill it. |
| **Partial pass, nothing found** | *Weak evidence of clearance.* Name the sources you ran **and the ones you didn't.** Never call this "clear". |
| **Full Tier 2, nothing found** | Strong preliminary. Still not a legal opinion. |

A partial pass that reports itself as a full one is worse than no pass, because it stops anyone else from looking.

**5. Whose taste?** Two situations, and the second is more common.

**If a person is available:** elicit their taste before generating, or you will burn candidates on a register they were never going to accept. Use `references/taste.md` — ask for *artefacts they love*, never adjectives. Asking which names they already like reveals phonetic preference without requiring them to know any phonetics.

**If nobody is available — the usual case — reverse-engineer the brief from their rejects.** A list of names someone generated and abandoned is **behavioural data, and therefore better evidence than an interview** (`taste.md` §1). Read it for:

- **What they reach for** — the shared phonetic shape across their own inventions (syllable count, onset class, coda hardness, coinage vs real word)
- **What lexicon they were mining** — if the rejects cluster in one semantic field, that field is exhausted and is the actual problem
- **Which constraint they never violated** — the thing every candidate has in common is a constraint they hold unconsciously; keep it unless it's the cause of failure
- **What they added to compensate** — a suffix bolted on ("Studio", "Labs", "Co") means the root wasn't carrying meaning

Then state the inferred brief back explicitly before generating, marked as inference. It is falsifiable and they can correct it — which is more than an unstated assumption offers.

## Presenting and deciding

**80% of professional naming effort is not generation — it is getting a group to make a subjective decision.** Design for that.

- Ask whether a name is **suitable**, not whether they **like** it.
- Positive reactions first; one early "I don't like it" poisons the set.
- Judge against the brief, not against taste. Triage each objection: personal, arbitrary, or legitimate.
- **Do not seek consensus.** Lexicon: *"If your team is comfortable with a name, you probably don't have the right name yet."* Intel's executives split over *Pentium*; Andy Grove read the split as a signal of strength.
- Never ask consumers which name they prefer. They pick the literal one — *Coffee Connection* over *Starbucks*, every time.
- Code-name the project something deliberately unusable ("Provolone", "Room 102") so nobody gets attached before legal clearance.

Before killing an evocative name, check the objection against `references/industry.md` §7 — the same reasoning would have killed Virgin, Caterpillar, Yahoo, Oracle, The Gap and Banana Republic.

## Reference files

| File | Contains |
|---|---|
| `references/phonetics.md` | Sound symbolism with confidence tags, effect sizes, replication scorecard, worked decompositions |
| `references/structure.md` | Stress and rhythm, length, formation techniques, suffix inventory, Latin/Greek roots, phonotactics, orthography traps |
| `references/psychology.md` | Why names feel inevitable; memorability vs fluency; the fluency/distinctiveness optimum; how to test names |
| `references/industry.md` | The 7-step professional process, funnel numbers, briefs, taxonomies, scorecards, costs, case studies |
| `references/screening.md` | Trademark, clearance, domains and handles, cross-linguistic failure, SEO, the ordered validation checklist |
| `references/fiction.md` | Characters, heroes, villains, places, naming systems, game abilities, failure modes |
| `references/taste.md` | Taste elicitation instrument, aesthetic-cluster → phonetics mapping, archetypes, handling taste-vs-function conflict |

## Common mistakes

| Mistake | Reality |
|---|---|
| Judging candidates one at a time | Every rejection teaches nothing without an agreed brief. Write constraints first. |
| Hunting short abstract coinages | The most contested namespace on the internet. Two-word compounds are wide open. |
| "Different trademark class, so we're safe" | Classes are administrative. The test is relatedness of goods and channels. |
| Changing the spelling to clear a conflict | Phonetic equivalents are confusingly similar. Respelling clears nothing. |
| Assuming availability | Check it. A guessed availability claim is worse than no claim. |
| Treating an existing name as a constraint on growth | It is usually the reason people pay. Consignia, Tronc, Max, X all learned this. |
| Optimising for zero objections | Produces the lowest common denominator. Find a name a few people will fight for. |
