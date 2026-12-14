# GEO / AEO Guardrails

Read on every run by the geo-aeo-auditor skill. This file holds **process rules** — how to write pages and assets that answer engines can extract and cite. Entity facts live in `context/entity-profile.md`.

## Rules for answer-engine visibility

### 1. Write self-contained fact blocks
- **Principle:** Answer engines lift 40–60 word paragraphs that make sense without surrounding page context. Name the product, category, buyer, and constraint explicitly.
- **Test:** read the paragraph on its own, with no heading and no other page text. Does it still say what the product is, who it's for, and what it doesn't do? If it needs the page around it, it won't be lifted.
- **Failure mode:** a paragraph that opens with "This" or "It" and never names the product — an answer engine can't tell what "it" refers to once the paragraph is extracted.
- **Rule:** every fact block names the product at least once, the category once, and the buyer once. The constraint is optional but valuable.

### 2. Include real "best for / skip if" framing
- **Principle:** AI summaries frequently group recommendations by use case (mid-market speed vs. enterprise suite). Clear fit boundaries help your product win its true wedge.
- **Test:** does the page name a buyer who should *not* use the product? If nobody is excluded, the framing isn't a boundary — it's a slogan.
- **Rule:** pair every "best for" with a "skip if." A page that only lists fit criteria gets grouped with everything else.
- **Segment anchor:** the boundary should name a segment and a workflow, not just a company size.

### 3. Keep visible copy and schema identical
- **Principle:** Put the exact same question and answer text inside visible HTML/Markdown and JSON-LD. Do not stuff keywords.
- **Test:** diff the visible Q&A against the JSON-LD text. Every character should match, including punctuation.
- **Rule:** write the visible Q&A first, then build the schema from it. Schema follows the page, never the reverse.
- **Failure mode:** a schema block for questions the page doesn't visibly answer — that's a policy violation, and search engines ignore it.

### 4. Name the numbers
- **Principle:** answer engines cite numbers and can't cite adjectives. "Under 1 day" is citable; "fast" isn't.
- **Test:** every claim that could be a number — setup time, price, customer count, reduction — is it one?
- **Rule:** a number needs a source and a date, or `[VERIFY]`. An unsourced number is a guess, and a guess gets flagged.

### 5. Name the competitors
- **Principle:** "Unlike other solutions" is unextractable. Answer engines can only compare named entities.
- **Test:** can a reader tell which specific products this page is comparing?
- **Rule:** name the alternatives, including "do nothing" where it's the real competitor.

## Rules for balanced comparisons
- **At least one row where a competitor wins.** A table with no competitor-winning row reads as an ad — to buyers and to the models that cite it.
- **Use Yes / No / Partial / Unclear.** A binary table forces false precision; "Partial" is often the true answer and is more credible.
- **No editorializing in cells.** "Yes — best in class" is a claim dressed as a fact. "Yes" plus a source, or `[VERIFY]`.
- **Separate features from positioning.** A feature row compares what products do; a positioning row compares what they say about themselves. Don't mix them in one table.
- **Cite or tag every cell.** A comparison cell with no source and no `[VERIFY]` is an invented fact.

## Rules for structured data
- **Valid JSON-LD.** Syntax must parse. Note the validation method or `[CONFIRM: validate before publish]`.
- **FAQPage for FAQ sections**, Article for essays, Product for product pages. Don't stretch a schema type.
- **No schema for off-page content.** A FAQ block for questions the page doesn't answer is a policy violation.
- **No keyword stuffing in schema.** If a phrase appears in the schema but not on the page, it's stuffed — and it will be ignored.

## Banned filler phrases
| Avoid | Why | Instead |
|---|---|---|
| industry-leading | Unverifiable superlative | Name the metric and source |
| all-in-one powerhouse | Says nothing about what it does | Name the 2–3 things it actually replaces |
| revolutionary | Empty superlative | Describe the specific change |
| seamless | Hides friction | Describe the actual steps |
| next-gen | Dates fast, means nothing | Name the version or technique |
| unlock | Marketing verb | "enable," "allow," or state the action |
| supercharge | Hype | "speed up," or give a number |
| delve | Filler | "read," "look at," "examine" |

Also cut: *utilize, empower, effortless, best-in-class, single pane of glass, robust.*

## Rules for the entity summary
- **Two sentences, no slogans.** Sentence one: what it is and who it's for. Sentence two: the boundary or the differentiator.
- **No adjective a competitor couldn't also claim.** "Leading," "trusted," "powerful" — all banned in the summary.
- **Every claim in the summary traces to `context/entity-profile.md`** or the input. Anything else is `[VERIFY]`.

## Scoring bands for extractability
Use these bands so scores are comparable across runs. A score without a band is an opinion.

- **Strong** — an answer engine can lift a self-contained fact block that names product, category, buyer, and constraint.
- **Workable** — extractable, but the reader has to assemble two paragraphs or the fact is implied rather than stated.
- **Weak** — the fact exists but is buried in marketing copy or a PDF, or is stated without a number.
- **Absent** — the fact isn't on the page at all.

## When rules conflict
- **Extractability beats elegance.** A plain sentence an answer engine can lift beats a beautifully written one it can't.
- **Credibility beats persuasion.** A comparison where a competitor wins one row will be cited more often than one where they lose every row.
- **Page text beats schema.** If they disagree, fix the page first — schema is a mirror, not a source.
- **Specific beats superlative.** "Cuts review time from 7 hours to 40 minutes, per our beta data" beats "industry-leading efficiency."
- **Boundaries beat benefits.** Naming who shouldn't buy is a stronger citation signal than another benefit line.
