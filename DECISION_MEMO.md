# Decision Memo: Should We Cap Discounts?

**To:** Commercial and pricing management · **Based on:** the causal-reasoning analysis in this repository (fictional training data) · **Prepared:** November 2026

## Decision needed
Should discounts be cut, given that heavily discounted lines earn less profit?

## Recommendation
**Run a controlled pilot before changing policy.** Cap discounts at 5% in some regions for one quarter, keep current practice elsewhere, and compare profit per line. Apply approval rules to **big-ticket lines first**, where the losses are concentrated.

## Expected impact
If the association is causal, current discounting costs about **$584K of profit over four years** (95% CI $309K–$859K), roughly 45% of total profit. The pilot would cost one quarter of a regional discount cap, which is small next to that potential loss.

## Evidence
- Each extra 10 points of discount is associated with **$125 less profit per line** (95% CI −$184 to −$66).
- The estimate does not move when adjusting for department, 17 sub-categories, base margin, unit price, region, segment and year; high- and low-discount lines are balanced on all of these.
- Discounts do not buy volume: order quantity does not rise with discount (p = 0.17).
- The median line loses only about $20 per 10 points, so large orders drive the average.

## Risks and limits
- Evidence covers only **0–10% discounts**; nothing can be said about larger promotions.
- Observational data cannot rule out unrecorded confounders.
- The data appears synthetic, so this is a method demonstration rather than evidence about a real retailer.

## Pilot design
- **Unit:** region (or store), randomly assigned to cap vs no cap.
- **Primary metric:** profit per order line. **Guardrails:** order volume and customer count.
- **Duration:** one quarter, with the decision rule written down before the pilot starts.
