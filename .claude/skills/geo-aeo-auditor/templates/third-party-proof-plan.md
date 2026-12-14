# Third-Party Proof & Citation Plan

**Target prompt:** `"[Prompt buyers ask AI assistants]"`
**Entity profile:** `context/entity-profile.md`
**Claims being reinforced:** [List the 2–4 category claims this plan is built around]
**Last validated:** [YYYY-MM-DD]

> **Rules before you fill this in:**
> - **No invented third-party evidence.** If the input doesn't show a review, a report, or a mention, the plan says "target this surface" — it doesn't claim the surface already says it.
> - **Owned proof ≠ earned proof.** Our case studies and docs are owned; a G2 review or an analyst note is earned. Answer engines weigh them differently, and the plan must label which is which.
> - **Every claim traces to `context/entity-profile.md`.** If the entity profile can't support it, it isn't a claim to reinforce — it's a claim to earn first.
> - **Each surface names the specific asset needed**, not just the channel.

## The plan

| # | Surface type | Target publication / channel | Claim to reinforce | Proof type | Status today | Concrete asset or angle to contribute | Owner | Effort |
|---|---|---|---|---|---|---|---|---|
| 1 | **Software review sites** | [e.g., G2, Capterra] | [e.g., Same-day setup] | Earned | [Existing / Thin / None] | [Review prompt asking customers to state team size & setup time] | [Owner] | [S / M / L] |
| 2 | **Public documentation** | [Help center / security page] | [e.g., Approval audit trail] | Owned | [Existing / Thin / None] | [Indexable spec page with export columns & role rules] | [Owner] | [S / M / L] |
| 3 | **Peer communities & podcasts** | [e.g., InfoSec Slack / B2B podcasts] | [e.g., Human-in-the-loop sign-off] | Earned | [Existing / Thin / None] | [Non-promotional teardown sharing real failure modes] | [Owner] | [S / M / L] |
| 4 | **Independent comparisons** | [Category newsletter / analyst note] | [e.g., Mid-market fit vs. GRC suites] | Earned | [Existing / Thin / None] | [Offer transparent pricing sheet & sandbox walkthrough] | [Owner] | [S / M / L] |
| 5 | **[Additional surface]** | [same] | [same] | [Owned / Earned] | [status] | [asset] | [Owner] | [S / M / L] |

**Column notes:**
- **Proof type:** Owned = we control it (docs, blog, case study). Earned = a third party controls it (reviews, analyst notes, community mentions). Answer engines treat these differently — an earned mention carries more weight, but it's also slower and can't be scripted.
- **Status today:** Existing = we can point to it now. Thin = exists but doesn't reinforce the claim clearly. None = doesn't exist yet.
- **Effort:** S = under a week, M = 1–4 weeks, L = over a month or requires a third party.

## Proof gap analysis

The surfaces where the claim is **not yet reinforced** — these are the real work.

| Claim | Where it's supported today | Where it isn't | The gap that matters most |
|---|---|---|---|
| [Claim 1] | [Owned page / review / none] | [Surface with no evidence] | [Why this gap blocks citation] |
| [Claim 2] | [same] | [same] | [same] |

- **The claim with the weakest third-party support:** [Name it — this is the highest-leverage gap]
- **The claim we can reinforce fastest:** [Name it — owned surfaces are faster than earned ones]

## Owned vs. earned breakdown

| Proof type | What we have today | What we can build this quarter | What requires a third party |
|---|---|---|---|
| **Owned** | [Existing docs, case studies] | [Assets we can ship] | — |
| **Earned** | [Existing reviews, mentions] | — | [Surfaces that must come from others] |

- **Owned proof is the fast lever.** It's the only kind we can ship this month, and it's what the on-page citation assets are built from.
- **Earned proof is the durable lever.** It's slower, but an answer engine that finds a third-party review will cite it over our own page.
- **The plan should sequence owned first, earned second.** Ship the doc and the case study, then use them to prompt the reviews.

## What this plan does not claim
- **It does not claim any surface already says what we want.** "Target this surface" is a plan; "this review says X" is a claim that needs a link.
- **It does not invent reviews, analyst notes, or community mentions.** If the input doesn't have them, the plan is a to-do, not evidence.
- **It does not count owned proof as third-party validation.** Our own case study is useful, but it isn't independent.

## Verification checklist
- [ ] Every claim in the "Claim to reinforce" column traces to `context/entity-profile.md` or the input.
- [ ] Every "Existing" status has a link or a specific citation.
- [ ] Every "Earned" surface is marked as needing a third party — none are claimed as already secured.
- [ ] No row claims a third-party surface already mentions the product unless the input shows it.
- [ ] The highest-leverage gap is named, and it has an owner and an effort estimate.
- [ ] The owned-first, earned-second sequence is stated, so the plan is actionable in order.

## Open items
- `[VERIFY: current G2 review count and rating]`
- `[VERIFY: whether any analyst note covers this category]`
- `[CONFIRM: owner for the peer-community teardown]`
