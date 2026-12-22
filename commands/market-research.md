---
description: Research demand, audience size and competition for a product in a market, with a recommended entry plan
argument-hint: "[product or service] in [countries or cities]"
---

Run market research following the "Market research and sizing" playbook in the justad-strategy skill.

Brief: $ARGUMENTS

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and confirm the advertiser.
2. Ask for anything missing: product or service, target countries and cities, languages, customer type, price point, and any competitor names or URLs.
3. Measure search demand with `google_ads_generate_keyword_ideas` and `google_ads_generate_keyword_historical_metrics` per country and language. Group the results into themes with monthly volumes, trends, cost-per-click ranges and competition.
4. Size the social audiences with the Meta, TikTok and Snapchat interest, targeting and geo tools.
5. Ground the estimates in the advertiser's own past performance in the market if there is any.
6. Research competitors with web tools if you have them. Otherwise ask the user for competitor links or ad library screenshots.
7. Deliver demand by theme and country, audience sizes, the competition picture, the best entry angle, recommended channels and a starter test budget. Label every estimate. Do not change anything in the ad accounts.
8. Offer next steps: a keyword plan, a media plan or a launch.
