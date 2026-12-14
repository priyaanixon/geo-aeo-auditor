---
name: geo-aeo-auditor
description: Audit product pages, comparison pages, and docs for AI search visibility (GEO/AEO) and build extractable comparison tables, JSON-LD FAQs, and third-party proof angles.
---

# GEO / AEO Auditor

## Step 1: Load entity facts and inspect the page
1. Read `context/entity-profile.md` and `context/geo-guardrails.md` if available. If either is missing, proceed but flag it in the citation check.
2. Read the user's page copy, doc excerpt, and any pasted AI assistant responses.
   - **Ask up to 2 short questions first if:** the target buyer query is missing, or the page's category/segment is ambiguous.
   - **Do not ask** if the input is sufficient — make a reasonable call and note it.
3. **Evaluate extractability** across four dimensions. For each, record what's present, what's missing, and the exact quote (or absence) that supports the score:
   - **Category definition and best-fit segment** — can an answer engine state what this is and who it's for in one sentence pulled from the page?
   - **Pricing floor, setup time, and hard limitations** — is there a number, and is there a "not built for" statement?
   - **Named integrations, security certifications, and verifiable numbers** — are they named, or gestured at ("integrates with your stack")?
   - **Clear differences against named alternatives** — are competitors named, and is at least one difference stated with a source?

4. **Record the target buyer query.** Every scoring decision and every citation asset should be tested against this one query. If the input has several, pick the primary one and note the others.
5. **Source inventory** — name what's in the input and what isn't:
   - Page copy / doc excerpt / pasted AI responses — count by type
   - Named competitors (with source for each claim)
   - Numbers, certifications, and prices stated in the input
   - **What the input does not contain:** [e.g., "no SOC 2 date," "no pricing" — these become `[VERIFY]` tags, not inventions]

## Step 2: Build the 3 deliverables
Apply `context/geo-guardrails.md` and the repo's global rules — especially *no invented metrics or citations*, *balanced comparisons*, and *valid JSON-LD*.

### 2a. AI search visibility audit (`templates/visibility-audit.md`)
- **Score each of the four extractability dimensions** on a band: **Strong / Workable / Weak / Absent.** A score without a band is an opinion.
- **Quote the page** for every score — the sentence that earns it, or the absence that costs it.
- **Diagnose why competitors get recommended instead.** Name the competitor, the page that gets cited, and the specific thing they have that the audited page lacks.
- **Missing entity facts** are listed as `[VERIFY: specific fact]` — never filled with a plausible guess.

### 2b. Citation-ready on-page assets (`templates/citation-assets.md`)
- **2-sentence entity summary:** what it is, who it's for. No slogans, no "leading," no "next-generation."
- **Balanced comparison table:**
  - **At least one row where a competitor is stronger**, with a source or `[VERIFY]`.
  - Use **Yes / No / Partial / Unclear** — a binary table forces false precision and reads as an ad.
  - No editorializing in cells. "Yes — best in class" is a claim dressed as a fact.
  - **Separate features from positioning.** A feature row compares what products do; a positioning row compares what they say about themselves.
- **4 buyer Q&As with matching `FAQPage` JSON-LD:**
  - Write the visible Q&A **first**, then build the JSON-LD from it.
  - The JSON-LD must mirror the visible text word for word — no paraphrased schema.
  - Validate the JSON syntax before output. Note the validation method or `[CONFIRM: validate before publish]`.
  - **No Q&A about content that isn't on the page** — that's a policy violation.

### 2c. Third-party proof & citation plan (`templates/third-party-proof-plan.md`)
- **Map off-site surfaces** where third-party consensus can reinforce the same category claims — review sites, industry reports, community threads, partner docs.
- **Each surface names the specific claim it reinforces** and the asset needed to reinforce it.
- **Distinguish owned proof from earned proof.** Our case studies are owned; a G2 review is earned. Answer engines weigh them differently.
- **No invented third-party evidence.** If the input doesn't show a review or a report, the plan says "target this surface" — it doesn't claim the surface already says it.

## Step 3: Output
- **In Claude web / Projects:** Return all 3 deliverables plus the citation check in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-visibility-audit.md`
  - `02-citation-assets.md`
  - `03-third-party-proof-plan.md`
  - `00-citation-check.md` (the Step 4 check, written to file)

## Step 4: Citation quality check
Before finishing, verify and record:
- **Fact traceability:** every factual claim in the summary, comparison table, FAQ, and JSON-LD traces to `context/entity-profile.md` or the input. Count `[VERIFY]` items and list them.
- **Balanced comparison test:** list the row(s) where a competitor wins. If there are none, the table failed — revise before shipping.
- **Cell honesty:** scan comparison cells for editorializing ("best in class," "industry-leading"). Quote any and rewrite as a source or `[VERIFY]`.
- **Slogan scan:** quote any vague filler in the entity summary ("leading," "next-generation," "revolutionary"). There should be none.
- **JSON-LD validity:** confirm the schema parses, mirrors the visible Q&A word for word, and contains no content absent from the page. State the validation method.
- **Query alignment:** does the audit score the page against the target buyer query, and does at least one Q&A answer that query directly?
- **The 2 prioritized actions:**
  1. **The single on-page edit to ship this week** — and which extractability dimension it improves.
  2. **One buyer prompt to re-test** across ChatGPT, Claude, Perplexity, and Google AI Overviews after indexing — written verbatim, so the test is repeatable.

## Rules
- **No invented metrics or citations.** Only input or `context/entity-profile.md`. Mark gaps `[VERIFY: specific fact]`.
- **Balanced comparisons only.** At least one row where a competitor wins, with a source.
- **Valid JSON-LD that mirrors the page.** Schema follows the visible Q&A, never the reverse.
- **Flag, don't fill.** When a fact is missing, tag it — don't write something plausible.
