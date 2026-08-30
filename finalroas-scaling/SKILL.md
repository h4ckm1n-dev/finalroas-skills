---
name: finalroas-scaling
description: Use when deciding how to reallocate Whop ad budget — which ads to scale, hold, cut or kill — based on churn-adjusted return rather than reported ROAS. Turns FinalROAS MCP output into a concrete budget recommendation with the risk stated.
---

# Budget decisions from Final ROAS

Prerequisite: run `finalroas-analysis` first. If coverage was
`do_not_trust_roas`, there is no budget recommendation to make — the answer is
"fix tracking", and saying anything else is worse than saying nothing.

## The decision matrix is CODE, not this document

Call `guardian_run`. It computes every verdict deterministically in
`src/skills/guardian/decide.ts`, files an auditable proposal per ad, and returns
the reasoning already written out.

Do not re-derive the matrix from prose here. It used to live in this file as a
table, and a table in a prompt is a threshold that drifts every time a model
reads it — which is the exact failure this product exists to remove from ad
buying. The thresholds now have names, tests and a diff history:

| Constant | Meaning |
|---|---|
| `MIN_COVERAGE` | below this, every verdict is `INSUFFICIENT_DATA` |
| `MIN_CONVERSIONS` | below this, a ratio is noise |
| `MIN_COHORT_AGE_DAYS` | survival measured earlier than this is measuring the trial |
| `SCALE_MULTIPLE` | multiple of break-even that justifies more money |
| `SCALE_STEP_PCT` | one step, because fatigue appears at the NEW spend level |

**Your job is the half the code cannot do:** explain each verdict to the
creator, in their language, with the one fact that would change it — then call
`approve_action` or `reject_action` with the human's name. Never restate a
verdict you disagree with as a different verdict; say you disagree and why, and
let the human decide.

`SCALE` on an ad whose `currentDailyBudget` is `null` cannot be executed by us —
no ad-platform write connector is wired. Say that plainly instead of implying
the change will happen by itself.

## Rules that override the matrix

- **Never act on a `lowConfidence` row.** Aggregate to adset or campaign first.
- **Never kill on one week of data** for an ad whose billing cycle is monthly.
  You have not yet observed a single renewal, so `finalRoas` is structurally
  understated for anything younger than ~35 days.
- **Never scale more than one variable at a time.** Budget or creative, not both.
- **Cutting spend on a learning-phase ad restarts the learning phase.** For Meta,
  a cut below ~20% of current spend usually costs more than it saves.

## Feeding the algorithm back

The CAPI outbox (`capi_outbox`) is the long game: sending Refund and Churn back
to Meta and Google teaches their bidding to stop finding the audience that
leaves. Until the transport is enabled, outbox rows sit at `skipped` — say so
plainly when a creator asks whether the optimisation loop is live. Do not
describe a stubbed transport as if it were shipping.

## Output shape

Give the creator: the call, the number it rests on, the confidence, and the one
thing that would change the call. Four lines per ad. A table of twelve metrics
is not a decision.
