# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and credibility.

## Accuracy
- **No invented metrics or citations.** Use only pricing, benchmarks, certifications, and competitor details provided in the input or `context/entity-profile.md`.
- **Mark missing facts `[VERIFY: what to check]`** — with the specific thing, e.g., `[VERIFY: SOC 2 certification date]`, not a bare `[VERIFY]`.
- **Cite the source for every factual claim.** A number without a source is an invention, even if it happens to be right. If the input doesn't supply the source, tag it.
- **Distinguish our claim from an external one.** "We're the fastest" is a claim. "G2 reviewers rank us fastest" is a citation. They belong in different columns.
- **Preserve the source's confidence.** "Most reviewers mention X" stays that — don't upgrade to "reviewers overwhelmingly agree" without a count.
- **No invented competitor weaknesses.** A competitor gap is only usable if it's stated in their own copy, a review, or the input. Otherwise it's a guess about a competitor, and answer engines treat guesses as noise.

## Balanced comparisons
- **Never mark every row "Yes" for us and "No" for competitors.** State real trade-offs so the page reads as credible to buyers and answer engines.
- **The test:** if a comparison table has no row where a competitor wins, the table will be read as an ad — by buyers and by the models that cite it.
- **Name at least one dimension where a competitor is stronger**, with a source or `[VERIFY]`.
- **Use "Partial" and "Unclear" where they're true.** A binary Yes/No table forces false precision; a three-value table is more credible and more citable.
- **Don't editorialize in comparison cells.** "Yes — best in class" is a claim dressed as a fact. "Yes" plus a source, or `[VERIFY]`.
- **Separate features from positioning.** A feature grid compares what each product does. A positioning claim compares what each product *says* about itself. They belong in different sections.

## Structured data
- **Valid JSON-LD output.** Ensure FAQ schema blocks use valid JSON syntax and mirror the visible on-page Q&A text word for word.
- **Schema mirrors the page, not the other way around.** Write the visible Q&A first, then build the JSON-LD from it. If the schema and the page diverge, search engines will ignore the schema.
- **Validate before shipping.** Note the validation method in the output — e.g., "validated with Google's Rich Results Test" or `[CONFIRM: validate before publish]`.
- **No schema for content that isn't on the page.** A FAQ schema block for questions the page doesn't answer is a policy violation, not a shortcut.
- **Use the right schema type.** FAQPage for FAQ sections; Article for essays; Product for product pages. Don't stretch a type to cover content it wasn't designed for.

## Format
- **Match templates.** Keep the exact headings and tables from `.claude/skills/geo-aeo-auditor/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-visibility-audit.md`
  - `02-citation-assets.md`
  - `03-third-party-proof-plan.md`
- **Always include the audit/checklist** when the skill defines one — saved as `00-audit-check.md` in Code/Cowork, or a final section in chat.

## When rules conflict
- **Accuracy beats completeness.** A comparison table with a `[VERIFY]` in a cell is better than one with a plausible guess.
- **Credibility beats persuasion.** A comparison where a competitor wins one row will be cited more often than one where they lose every row.
- **Page text beats schema.** If the JSON-LD and the visible Q&A disagree, fix the page first — schema is a mirror, not a source.
- **Specific beats superlative.** "Cuts review time from 7 hours to 40 minutes, per our beta data" beats "industry-leading efficiency."
