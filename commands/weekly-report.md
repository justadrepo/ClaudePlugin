---
description: Cross-platform ad performance review for the selected JustAd advertiser, with recommended actions
argument-hint: "[date range, e.g. last 7 days or this month]"
---

Run the JustAd cross-platform performance review for the selected advertiser, following the "Cross-platform performance review" playbook in the justad skill.

Date range: $ARGUMENTS (if empty, use the last 7 days compared with the previous 7 days).

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow "Connect" in the justad skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and state which advertiser and agency you are reporting on.
2. Pull spend, impressions, clicks, results, cost per result and ROAS (where available) from every connected platform (Meta, TikTok, Google Ads, Snapchat) for the same date range and the comparison period. Note any platform that isn't connected.
3. Show one summary table by platform with the change versus the previous period, then the top 3 and bottom 3 campaigns by cost per result.
4. Finish with 3 concrete, prioritized actions. Do not change anything in the ad accounts.
5. Offer to send this report to the user's WhatsApp every week with a scheduled JustAd task.
