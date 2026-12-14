
# GEO / AEO Auditor (Claude)

Audit product pages, comparison pages, and docs for Generative Engine Optimization (GEO) and Answer Engine Optimization (AEO), then build structured comparison tables, JSON-LD FAQ blocks, and third-party citation angles.

## What you get
- **AI search visibility audit** — a four-dimension extractability scorecard (entity definition, fit boundaries, pricing/setup facts, named comparisons, proof) with a quote from the page for every score and a competitor-citation diagnosis.
- **Citation-ready on-page assets** — a 2-sentence entity summary, a balanced comparison table with at least one competitor-winning row, and four buyer Q&As with matching `FAQPage` JSON-LD.
- **Third-party proof plan** — a surface-by-surface map that separates owned proof (docs, case studies) from earned proof (reviews, analyst notes) and sequences them.
- **A citation check** — fact traceability, balanced-comparison test, slogan scan, JSON-LD validity, and two prioritized actions, saved as `00-citation-check.md`.
- **Evidence discipline** — every factual claim traces to `context/entity-profile.md` or the input, or is tagged `[VERIFY: specific fact]`. Missing facts are never filled with plausible guesses.

## What this showcases (Product Marketing)
- **Entity clarity for LLMs:** Ensures AI assistants (ChatGPT, Claude, Perplexity, Google AI Overviews) can state who your product is for, when it wins, and when it is the wrong fit — with a "not built for" boundary that makes the page discreditable in a good way.
- **Citation-ready page structure:** Replaces vague hero slogans with extractable facts, pricing boundaries, and balanced competitor comparison tables — including at least one row where a competitor wins.
- **Off-site authority planning:** Maps the independent sources that reinforce brand recommendations, and distinguishes owned from earned proof so the sequence is owned-first, earned-second.
- **Honest extraction:** A page that publishes zero facts gets diagnosed as a missing-facts problem, not a writing problem. The audit says which.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/entity-profile.md` and `context/geo-guardrails.md` (templates included).
- **A pasted AI assistant response is optional but strongly recommended.** Without one, the competitor diagnosis is a hypothesis, not a finding.

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `GEO & AEO Auditor`.
2. Open `.claude/skills/geo-aeo-auditor/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/entity-profile.md`
   - `context/geo-guardrails.md`
   - All 3 files inside `.claude/skills/geo-aeo-auditor/templates/`
4. Start a chat in that project and paste a product page, comparison page, or doc excerpt plus sample AI answers (or test with `inputs/example-page-and-prompts.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the three templates into a normal chat along with your page copy — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/geo-aeo-auditor.git
   cd geo-aeo-auditor
