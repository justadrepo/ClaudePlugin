---
description: Turn a budget and goal into a cross-platform media plan with allocation, forecast, phases and KPIs
argument-hint: "[budget] [period] [goal]"
---

Build a media plan following the "Media plan and budget allocation" playbook in the justad-strategy skill.

Brief: $ARGUMENTS

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and confirm the advertiser.
2. Ask for anything missing: total budget and period, goal, target CPA or ROAS (or margin and average order value so you can work them out), markets, and any must-have platforms.
3. Pull the advertiser's historical performance per platform to ground the forecast. Use keyword CPCs and audience sizes where there's no history, and label assumptions.
4. Allocate the budget by platform and funnel stage, and forecast impressions, clicks, conversions, cost per result and revenue per channel.
5. Lay out the test, learn and scale phases, the KPIs and checkpoints for each, and the rules for moving budget.
6. Deliver the plan as tables by platform and phase. Do not change anything in the ad accounts.
7. Offer to build the campaigns paused, and to set up a WhatsApp budget pacing alert.
