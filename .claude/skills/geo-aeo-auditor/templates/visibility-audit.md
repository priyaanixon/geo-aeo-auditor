# GEO / AEO Visibility Audit: [Page or Doc Name]

**Page URL / source:** [URL or pasted copy]
**Target buyer prompt:** `"[Prompt buyers ask AI assistants]"`
**Primary citation target:** [Which AI surfaces were tested — ChatGPT / Claude / Perplexity / Google AI Overviews]
**Current citation status:** [Cited accurately / Cited vaguely / Omitted in favor of competitors / `[NOT TESTED]`]
**Last tested:** [YYYY-MM-DD] — *AI answers change; an undated citation status is a rumor*

> **Rules before you fill this in:**
> - **Quote the page for every score** — the sentence that earns it, or the absence that costs it. A score without a quote is an opinion.
> - **Use the bands from `context/geo-guardrails.md`:** Strong / Workable / Weak / Absent. "Mixed" is not a band.
> - **Missing facts become `[VERIFY: specific fact]`** — never a plausible guess.
> - **The audit scores against the target prompt**, not against a general sense of page quality.

## What answer engines currently say

Quote the actual AI response, if one was pasted. This is the baseline the diagnosis is built on.

- **The response:** "[Quote the assistant's answer, or `[NOT TESTED: paste an AI response to enable diagnosis]`]"
- **Who it recommends:** [Named products, or "none — it didn't recommend a tool"]
- **What it says about us:** [Accurate / Vague / Wrong / Absent]
- **What the response is missing that our page could supply:** [The fact or framing the answer engine lacks]

## Extractability scorecard

| Signal | Rating | What answer engines see today (quote it) | Fix needed |
|---|---|---|---|
| **Entity & category definition** | [Strong / Workable / Weak / Absent] | "[Quote the page sentence, or 'no sentence states what this is']" | [Specific edit + where it goes] |
| **Best-fit vs. not-fit boundaries** | [Band] | "[Quote the 'best for' line, and note whether a 'skip if' exists]" | [Specific edit] |
| **Pricing & setup facts** | [Band] | "[Quote the price and setup number — or note the absence]" | [Specific edit] |
| **Named comparisons & trade-offs** | [Band] | "[Quote the comparison, or note that competitors are unnamed]" | [Specific edit] |
| **Verifiable proof & specs** | [Band] | "[Quote the metric or certification, with its source and date]" | [Specific edit] |

**Scoring notes:**
- **Strong** — an answer engine can lift a self-contained fact block naming product, category, buyer, and constraint.
- **Workable** — extractable, but the reader has to assemble two paragraphs, or the fact is implied rather than stated.
- **Weak** — the fact exists but is buried in marketing copy or a PDF, or stated without a number.
- **Absent** — the fact isn't on the page at all.

**Weakest dimension:** [Name it — this is where the single highest-leverage fix goes.]
**Strongest dimension:** [Name it — don't lose it in the rewrite.]

## Missing entity facts

Every fact the page needs and doesn't have, tagged for follow-up. Not a wish list — each one blocks a specific citation.

| Missing fact | Why it blocks citation | Tag |
|---|---|---|
| [e.g., SOC 2 certification date] | [Answer engines can't cite a compliance claim without a date] | `[VERIFY: SOC 2 report date]` |
| [e.g., setup time] | [No number means no citable fact — "fast" isn't quotable] | `[VERIFY: setup time]` |
| [e.g., named competitor comparison] | ["Unlike other tools" is unextractable] | `[VERIFY: which competitors]` |

## Why competitors win the recommendation today

Each gap names a competitor, the page that gets cited, and the specific thing that page has that ours lacks.

- **Competitor:** [Name]
  - **What they get cited for:** [The claim or fact the answer engine uses]
  - **Where it comes from:** [Their page / a review / a third-party list — with source]
  - **What our page lacks:** [The specific missing fact or framing]
  - **What it would take to be cited instead:** [The on-page edit, or the third-party surface we'd need]

- **Competitor:** [Name]
  - [same structure]

**If no competitor was recommended:** [Say so — the gap may be that the answer engine has no tool to recommend for this prompt, which is a category-definition problem, not a competitive one.]

## Prompt coverage check

- **Does the page directly answer the target prompt in one extractable block?** [Yes / No — quote it or note the absence]
- **Which secondary prompts does the page also answer?** [List, or "none"]
- **Which related prompts does the page not address at all?** [List — these are content gaps, not extractability gaps]

## What this audit could not determine
- **No AI baseline:** [`[NOT TESTED]` — the diagnosis is a hypothesis, not a finding]
- **Missing input:** [`[VERIFY]` items above]
- **What would change the diagnosis:** [The 1–2 data points that would most move the scores]
