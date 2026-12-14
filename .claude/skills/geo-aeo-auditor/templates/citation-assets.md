# Citation-Ready On-Page Assets: [Page Name]

**Target prompt:** `"[Prompt buyers ask AI assistants]"`
**Entity profile:** `context/entity-profile.md`
**Competitors compared:** [Names]
**Assets below are ready to paste** — every factual claim traces to the entity profile or the input, or is tagged.

> **Rules before you fill this in:**
> - **Summary: two sentences, no slogans.** Sentence one: what it is and who it's for. Sentence two: the boundary or the differentiating trade-off.
> - **Comparison: at least one row where a competitor wins.** A table with no competitor-winning row reads as an ad and gets cited less.
> - **Cells use Yes / No / Partial / Unclear** where the dimension is binary, or a sourced value where it's not. No editorializing.
> - **Write the visible Q&A first, then build the JSON-LD from it.** Schema mirrors the page, never the reverse.
> - **No fact that isn't in `entity-profile.md` or the input.** Missing → `[VERIFY: specific fact]`.

## 1. Extractable entity summary block (45–60 words)

[Plain, factual overview naming the product, category, best-fit buyer, setup time, pricing floor, and main trade-off.]

**Build checks:**
- **Sentence 1 — what and who:** [Product] is a [category] for [best-fit segment].
- **Sentence 2 — the trade-off or boundary:** [e.g., "It's built for mid-market teams that need X; enterprises requiring Y should look elsewhere."]
- **Names the product once, the category once, the buyer once, the constraint once.**
- **No adjective a competitor couldn't also claim.** "Leading," "trusted," "powerful," "all-in-one" — banned.
- **Extraction test:** read it with no heading and no page around it. Does it still make sense?
- **Word count:** [N] — target 45–60.

## 2. Balanced comparison table

| Dimension | [Our Product] | [Competitor A] | [Competitor B] | Source |
|---|---|---|---|---|
| **Best for** | [Segment & use case] | [Segment & use case or `[VERIFY]`] | [Segment & use case or `[VERIFY]`] | [Source per column] |
| **Starting price** | [Price] | [Price or `[VERIFY: price]`] | [Price or `[VERIFY]`] | [Price list / their page + date] |
| **Typical setup time** | [Number + unit] | [Number + unit or `[VERIFY]`] | [Number or `[VERIFY]`] | [Source] |
| **Key trade-off** | [Honest limit] | [Documented limit or `[VERIFY]`] | [Documented limit or `[VERIFY]`] | [Source] |
| **[Competitor-winning dimension]** | [Our value — weaker] | [Their value — stronger] | [Their value or `[VERIFY]`] | [Source] |

**Table checks:**
- [ ] **At least one row where a competitor wins.** Name it: [which row, which competitor].
- [ ] Every cell has a source or a `[VERIFY]` tag. No cell is an untagged guess.
- [ ] No editorializing in cells — no "best in class," no "industry-leading."
- [ ] Features and positioning are in separate tables or clearly separate rows.
- [ ] **"Do nothing" appears if it's a real alternative** — for many mid-market buyers, the status quo is the actual competitor.

## 3. Buyer FAQs (visible copy)

The four questions should come from the target prompt and its close variants — what a buyer would actually type into an AI assistant.

1. **[Question 1 — from the target prompt]**
   [Concise 2-sentence factual answer. Every fact sourced or `[VERIFY]`.]
2. **[Question 2 — a close variant]**
   [2-sentence answer.]
3. **[Question 3 — pricing, setup, or fit]**
   [2-sentence answer.]
4. **[Question 4 — the objection the page usually loses on]**
   [2-sentence answer — honest, not evasive.]

**FAQ checks:**
- [ ] Each question is phrased the way a buyer would ask it, not the way the page would title a section.
- [ ] Each answer is 2 sentences and stands alone.
- [ ] No answer contains a slogan or an unsourced number.
- [ ] The fourth question is the hardest one — the one the page would rather skip.

## 4. Matching `FAQPage` JSON-LD

Built from the visible Q&A above, character for character.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "[Question 1 — exact match to the visible question]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer 1 — exact match to the visible answer]"
      }
    },
    {
      "@type": "Question",
      "name": "[Question 2 — exact match]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer 2 — exact match]"
      }
    },
    {
      "@type": "Question",
      "name": "[Question 3 — exact match]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer 3 — exact match]"
      }
    },
    {
      "@type": "Question",
      "name": "[Question 4 — exact match]",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "[Answer 4 — exact match]"
      }
    }
  ]
}
