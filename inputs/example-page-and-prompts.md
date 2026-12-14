# Input Batch: TrustFill Product Page & AI Prompt Check

**Source type:** Product page copy + internal verified facts + observed AI response
**Page URL:** [URL — `[VERIFY: live page]`]
**Target buyer prompt:** `"What is the best security questionnaire automation tool for a 150-person B2B SaaS team?"`
**AI surfaces tested:** [ChatGPT / Claude / Perplexity / Google AI Overviews — name which]
**Test date:** [YYYY-MM-DD] — *AI answers change; an undated response is a rumor*
**Entity profile:** [Provided / `[VERIFY: no entity profile supplied — facts below used as source]`]

> **Fidelity note:** the page copy and AI response are preserved verbatim. Extraction, tags, and interpretation are in the sections after them.

---

## 1. Current product page copy (verbatim)
> "TrustFill supercharges trust across the modern enterprise. Our seamless AI platform eliminates questionnaire friction so teams close faster and unlock revenue."

**What's extractable from this copy:** essentially nothing.
- **No category named.** "Trust" and "questionnaire friction" gesture at the category without stating it. An answer engine can't retrieve a category the page doesn't name.
- **No best-fit segment.** "Modern enterprise" is the opposite of a segment — it includes everyone and excludes no one.
- **No pricing, no setup time, no integrations, no proof.**
- **Banned words present:** "supercharges," "seamless," "unlock." Three of the guardrails' banned phrases in two sentences.
- **No "not built for" boundary.** Nothing tells a buyer to disqualify.
- **Net:** the page cannot be cited for the target prompt, because it contains no fact an answer engine could quote.

## 2. Verified product facts (internal notes)

These are the facts the citation assets must be built from. Each one is the source of truth for a claim.

| Fact | Value | Note |
|---|---|---|
| Category | Security questionnaire automation software | Plain, queryable |
| Best for | Mid-market B2B SaaS teams (50–300 employees) without a full GRC suite | Narrow, excludes enterprise |
| Not built for | Full SOC 2 / ISO 27001 continuous audit management | A real boundary — names who should look elsewhere |
| Pricing | $149/mo (Starter), $499/mo (Growth), billed annually | Growth is the likely best-fit price for a 150-person team — note both |
| Setup | Import 3 past Excel questionnaires; live in 1 afternoon | Specific and citable |
| Key workflow | Auto-drafts answers from verified docs, pings owners in Slack for 1-click sign-off before export | The differentiating mechanism |

**Extraction notes:**
- **Best-fit price floor for the prompt's buyer:** a 150-person team will likely need Growth ($499/mo), not Starter. The citation assets should say so rather than quoting $149 as the entry price. `[CONFIRM: is Growth the realistic tier for 150 employees?]`
- **No proof point is stated.** No customer count, no time-saved metric, no certification. → `[PROOF NEEDED]` for every proof claim in the assets.
- **Setup is "1 afternoon"** — specific, but not yet measured. `[CONFIRM: is this measured or estimated?]`

## 3. Sample AI assistant output (observed)

**What it recommends:**
- **ShieldVault** — enterprise GRC suite, starts ~$42,000/year, 10-week onboarding.
- **QuickComply** — $299/month flat PLG tool.

**Why it doesn't mention TrustFill** (stated in the observation): no public page states pricing, setup time, or the Slack approval workflow.

**Extraction:**
- **The three missing facts the answer engine needed** are exactly the three facts in the internal notes: pricing, setup time, and the Slack workflow. That's the gap this audit closes.
- **The competitors bracket TrustFill on both sides:** ShieldVault is enterprise (too heavy, 10-week onboarding), QuickComply is PLG (flat $299, likely too light for a 150-person team's approval needs). TrustFill's wedge is between them.
- **Source:** [Which AI surface, which date — `[VERIFY]` if not captured]
- **The response is a snapshot, not a baseline.** One test on one surface isn't a citation status; it's an observation. Re-test after the page ships.

## 4. What this input gives the audit

| Audit dimension | What the input supplies | What it lacks |
|---|---|---|
| **Entity & category definition** | Category stated in internal notes | Page doesn't state it — absent on-page |
| **Best-fit vs. not-fit boundaries** | Both stated in internal notes | Page has neither — absent on-page |
| **Pricing & setup facts** | Both stated in internal notes | Page has neither — absent on-page |
| **Named comparisons & trade-offs** | Two competitors named in the AI output | Page names none — absent on-page |
| **Verifiable proof & specs** | Nothing | No proof anywhere → `[PROOF NEEDED]` |

**Every on-page dimension is Absent.** The internal notes have the facts; the page doesn't publish them. That's the entire finding: this isn't an extractability problem in the writing, it's a missing-facts problem on the page.

## 5. Diagnostic summary (for the audit)

- **Primary finding:** the page is uncitable for the target prompt because it publishes zero facts. The fix isn't better writing — it's adding the facts that already exist internally.
- **Weakest dimension:** all five are Absent on-page. The highest-leverage fix is the entity definition plus pricing and setup, because those are the three facts the answer engine needed and didn't find.
- **Strongest dimension:** none on-page. The internal notes are strong; the page is empty.
- **Competitor diagnosis:** ShieldVault wins on enterprise completeness; QuickComply wins on transparent pricing. TrustFill's uncited wedge is "mid-market fit with a human approval step" — which is a real position, and it's completely absent from the page.
- **What would change the diagnosis:** a page that publishes pricing, setup, and the Slack workflow — then re-testing the prompt.

## 6. Flags for the skill

- **`[FLAG: page copy is 100% slogans]`** — three banned phrases in two sentences, and no extractable fact. Don't try to salvage the copy; replace it with fact blocks from the internal notes.
- **`[FLAG: internal facts are the source of truth]`** — every citation asset must trace to section 2, not to the page copy.
- **`[FLAG: no proof points anywhere]`** — every proof claim in the assets becomes `[PROOF NEEDED]`. Do not invent a customer count or a time-saved metric.
- **`[FLAG: pricing tier ambiguity]`** — $149 is the entry price, but a 150-person team likely needs Growth at $499. State both, and confirm which is the realistic floor for the prompt's buyer.
- **`[FLAG: no "not built for" on-page]`** — the internal boundary (no continuous audit management) is a strong citation signal that the page never states.
- **`[FLAG: single-surface AI test]`** — one observation isn't a citation status. Re-test across surfaces after the page ships.
- **`[FLAG: competitors are bracketing us]`** — ShieldVault (too heavy) and QuickComply (too light) leave a mid-market gap. The page should claim that gap explicitly.

## 7. Entity profile gaps
The following fields a full `context/entity-profile.md` would need are missing from this input:
- Named integrations (Slack is mentioned as a workflow, but no integration list)
- Security certifications (SOC 2? ISO 27001? none stated)
- Customer count or logos
- Proof metrics (time saved, error reduction)
- Named alternatives beyond the two the AI mentioned

Each becomes `[VERIFY]` or `[PROOF NEEDED]` in the assets.
