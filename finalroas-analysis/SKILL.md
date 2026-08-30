---
name: finalroas-analysis
description: Use when analysing Whop ad performance, ROAS, CAC, churn-adjusted return, or deciding which ads to scale, hold or kill. Reads the FinalROAS MCP server (final_roas, churn_cohorts, attribution_coverage, attribution_trace). Enforces the order of operations that stops a confident conclusion being drawn from bad data.
---

# Analysing Final ROAS

The failure mode this skill exists to prevent: an agent calls `final_roas`, sees
`1.4x` on an ad, and tells the creator to kill it — when attribution coverage was
40% and the real number was 3.1x. A wrong kill decision on a scaling ad costs
more than any insight this tool provides.

## Order of operations — not optional

1. **`attribution_coverage` first. Always.** It returns a `verdict`:
   - `do_not_trust_roas` (<60%) → **stop**. Report the tracking problem. Do not
     produce ROAS numbers; they will be quoted back at you later as fact.
   - `usable_with_caution` (60–85%) → relative ranking between ads is valid,
     absolute ROAS is understated roughly uniformly. Say both, every time.
   - `trustworthy` (≥85%) → proceed normally.
2. **`pipeline_health`** if any number looks impossible (revenue collapsed to
   zero, an ad with spend and no conversions at all). A backlogged ingestion
   pipeline looks exactly like a dead ad.
3. **`final_roas`** with `minSpendCents` set high enough to cut the long tail —
   typically one week of the creator's smallest real ad budget.
4. **`churn_cohorts`** before any scale recommendation. This is the whole point
   of the product.

## Reading the three ladders

`final_roas` returns three ratios on every row, each stricter than the last:

| Field | What it is | Who else reports it |
|---|---|---|
| `grossRoas` | first charge, gross | Meta, Google, Triple Whale |
| `netRoas` | all payments, after fees and refunds | almost nobody |
| `finalRoas` | net, minus revenue whose membership already ended | only us |

`inflationVsReported` is the headline for a creator: the fraction of the ad
platform's claimed return that has already evaporated. On a Whop trading group
with fast churn this is routinely 0.4–0.6. That number is the sales pitch and
the product at the same time.

## The judgement rules

- **Never recommend on `lowConfidence: true` rows alone** (<10 conversions).
  Aggregate them up a level — adset, then campaign — until the count clears.
- **A high `grossRoas` with a low `finalRoas` is the money finding.** That ad is
  buying churners. It is not a good ad having a bad month; the creative or the
  targeting is attracting people who do not stay.
- **Check the cohort before scaling.** An ad with `finalRoas` 2.5x and a 30-day
  survival rate of 45% will not hold that ratio at 3x spend.
- **Compare cohorts of equal age only.** `survival_rate` is measured at today,
  so last week's cohort always looks healthier than March's. Comparing them is
  the most common way to reach a confidently wrong conclusion here.
- **Zero revenue on a spending ad means "unattributed" until proven otherwise.**
  Run `attribution_trace` on a recent buyer before calling it a loser.

## Reporting

Lead with the decision, then the number, then the caveat. Money in the
creator's currency with two decimals, never in cents. Always carry the
`caveats` array from the tool into the answer — it is there because the data
has real limits, not as boilerplate.
