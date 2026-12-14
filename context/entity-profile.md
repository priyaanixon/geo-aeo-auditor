# Canonical Entity Profile

Read on every run by the geo-aeo-auditor skill. This file is the source of truth for every factual claim in the audit, the comparison table, and the JSON-LD. **If a fact isn't here and isn't in the input, it doesn't go on the page** — it becomes `[VERIFY: specific fact]`.

## Identity
- **Product name:** [Your Product Name]
- **Market category:** [Plain 3–5 word category buyers ask AI tools about]
  - *Test:* a buyer would type this into ChatGPT. "AI-powered questionnaire orchestration platform" is not a category; "security questionnaire automation tool" is.
  - *Note:* if the category is new, say so — an answer engine can't retrieve a category that doesn't exist yet, and the page needs to define it.
- **One-sentence definition:** [What it is and who it's for, no slogans]
  - *Test:* no adjectives that a competitor couldn't also claim. "Leading" and "next-generation" are banned here.

## Fit & boundaries
- **Best-fit segment:** [Company size, team role, and workflow trigger]
  - *Test:* narrow enough that some buyers are excluded. "Mid-market B2B" is too broad.
- **Not built for (explicit boundary):** [Who should pick another tool instead]
  - *Test:* a real buyer could read this and decide not to buy. If nobody would be deterred, it's not a boundary.
  - *Why it matters:* explicit boundaries are one of the strongest citation signals — answer engines reward pages that help users disqualify.
- **Common misfit:** [The buyer type that most often tries the product and shouldn't]
  - *Why it's useful:* names the real boundary, not the polite one.

## Pricing & entry
- **Starting price:** [$X/mo or $X/yr] — *source:* [price list / `[VERIFY: current price]`]
- **Billing model:** [Per seat / usage / flat / custom]
- **Trial availability:** [Free tier / 14-day trial / demo-only]
  - *Note:* "demo-only" is a friction point; answer engines and buyers both treat it as a gating signal.
- **Price floor for the best-fit segment:** [What the target buyer actually pays — not the entry tier if they'll outgrow it]

## Setup & integrations
- **Verified setup window:** [e.g., "under 1 day," "10 weeks"] — *source:* [customer data / `[VERIFY]`]
  - *Test:* a number, not "fast" or "quick." An answer engine can cite a number and can't cite an adjective.
- **Named integrations:** [Specific tools — e.g., Jira, Slack, HubSpot, Salesforce]
  - *Rule:* name them. "Integrates with your stack" is unextractable.
  - *Per integration:* [Native / via API / via Zapier — the distinction matters to buyers]
- **Implementation effort:** [Hours or days of buyer-side work, with who does it]

## Verified proof points
- **Only confirmed metrics, certifications, or customer counts.** Each line: [claim] — [source] — [date].
  - e.g., "SOC 2 Type II — auditor report, 2024-06" / "82% less prep time — beta cohort of 12, Q4 2024" / "240 customers — CRM export, 2024-12"
- **Certifications:** [SOC 2, ISO 27001, HIPAA, GDPR — with status and date, or `[VERIFY]`]
- **Proof gaps:** [Claims we want to make but can't source — e.g., "no uptime data," "no enterprise logos"]

## Competitive frame
- **Named alternatives:** [The 3–5 tools buyers actually compare against, including "do nothing"]
- **Where we're stronger:** [Dimension + source or `[VERIFY]`]
- **Where a competitor is stronger:** [Dimension + source or `[VERIFY]`]
  - *Rule:* this field is required. A comparison page with no competitor-winning row reads as an ad and gets cited less.
- **Category claim we're making:** [The position we want answer engines to associate with the category — one sentence]

## Query targets
- **Primary buyer query:** [e.g., "best security questionnaire automation for mid-market SaaS"]
- **Secondary queries:** [2–3 related queries the page should also answer]
- **What answer engines currently say:** [If known from pasted AI responses — quote it, and note the model and date]

## Constraints
- **Claims we must not make:** [e.g., "can't announce SOC 2 until certified," "can't name the partner before their PR"]
- **Legal / review required for:** [Pricing changes, competitor comparisons, customer names]
- **Embargoed or coordinated dates:** [Partner launches, conference timing]

## Last validated
- **Date:** [YYYY-MM-DD]
- **Owner:** [Who keeps this current]
- **Confidence:** [High / Medium / Low — and why]
