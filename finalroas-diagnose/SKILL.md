---
name: finalroas-diagnose
description: Use when FinalROAS numbers look wrong, attribution coverage is low, a purchase is unattributed, revenue appears to have dropped to zero, or a creator reports the dashboard disagrees with Whop. Diagnoses the ingestion and attribution pipeline end to end before anyone changes an ad budget.
---

# Diagnosing the pipeline

Numbers disagree with Whop, or coverage is low. Work down this list in order —
each step is cheaper than the next, and the common causes are near the top.

## 1. Is the data even arriving?

`pipeline_health`:

- `unprocessedEvents` climbing → the worker is down, or a job is failing and
  retrying. Check the failed set at `GET /internal/queues`.
- `erroredEvents > 0` → a payload shape the normaliser does not recognise. The
  raw body is in `whop_events.payload`; the parser is
  `src/domain/whop-payload.ts` and it is deliberately tolerant, so a new error
  usually means a genuinely new field name.
- `lastEventAt` hours stale → the webhook is not reaching us at all. Whop
  dashboard → Developer → Webhooks shows delivery failures. A 401 there means
  the signing secret rotated and `WHOP_WEBHOOK_SECRET` was not updated.

## 2. Is attribution being captured?

`attribution_coverage`, then `attribution_trace` on a recent unattributed buyer.

`unattributed: true` on a trace means the checkout carried no `froas_vid`. In
descending order of likelihood:

1. **The tracker is not on the page that produced the click.** The most common
   cause by a wide margin. A creator installs it on the homepage and not on the
   landing pages the ads actually point at.
2. **The checkout link was not decorated.** A hard-coded `whop.com` URL rendered
   by a framework after our click handler bound, or a button that opens the
   checkout with `window.open` instead of an `<a href>`. Fix: call
   `window.FinalROAS.decorate(url)` explicitly.
3. **The buyer's storage was cleared** between click and purchase. Irreducible;
   it sets the ceiling on coverage, typically 90–95%, not 100%.
4. **An ad blocker ate the beacon.** The first-party endpoint on the creator's
   own domain avoids most of this — if the endpoint is on a shared domain,
   that is the fix.

## 3. Do the totals match Whop?

Ours is deliberately not Whop's number:

- We store **net** (after Whop's fee); Whop's dashboard shows **gross**. Compare
  `grossRevenue`, not `keptRevenue`.
- We subtract refunds from the day of the **original payment**; Whop reports the
  refund on the day it happened. Month boundaries will differ.
- We only count payments whose company id we could resolve. A mismatch here
  shows up as a missing tenant, not as a wrong total.

If gross still disagrees after accounting for those three, it is a real bug:
count rows in `whop_events` for `payment.succeeded` in the window and compare
against `payments`. A gap means normalisation dropped an event, and the raw
payload is still there to prove what shape it had.

## What not to do

Do not "fix" a number by adjusting a query. Every figure in this system is
derived from an append-only fact table on purpose — if the derived number is
wrong, either a fact is missing or the derivation is wrong, and patching the
output hides which.
