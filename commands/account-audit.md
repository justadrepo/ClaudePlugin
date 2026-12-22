---
description: Audit every connected ad account for wasted spend, tracking gaps and missed opportunities, with a prioritized fix list
argument-hint: "[period, e.g. last 30 days] [platforms]"
---

Run a full account audit following the "Full account audit" playbook in the justad-strategy skill.

Scope: $ARGUMENTS (if empty, use the last 30 days on every connected platform).

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and state which advertiser and agency you are auditing.
2. Pull performance and structure from every connected platform, and note any that aren't connected.
3. Score structure, tracking, delivery, targeting, creative, bidding and budget, and landing experience as good, needs work or critical. Back each score with numbers.
4. Estimate wasted spend and the upside where the data supports it, and label estimates.
5. Deliver an executive summary, the scorecard, and a prioritized fix list split into quick wins this week and structural fixes this month.
6. Do not change anything in the ad accounts. Offer to apply the fixes one by one, with confirmation for each, and offer a weekly WhatsApp health check.
