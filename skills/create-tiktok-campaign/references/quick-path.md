# Quick path: what to infer

Read this when the user picks the quick path. Infer each decision silently when the evidence is there. When it isn't, ask only about that decision and carry on in the quick path.

| Decision | Infer from | Use it when | Otherwise |
| --- | --- | --- | --- |
| Goal | Objectives of the last 90 days, landing page path | At least half of the campaigns share one objective and the landing page doesn't contradict it | Ask |
| Industry | Campaign names, identity name, landing page | One clear signal | Ask |
| Audience | Ad groups of the most recent winner (`tiktok-get-adgroups` with its `campaign_id`) | There is a winner: copy locations, ages, gender, languages | Ask for countries and languages; default to ages 18 to 44, all genders |
| Structure | Ad groups of past winners | 3 or more winners, at least one using interests or keywords: Broad + Interests + Keywords | Broad only |
| Identity | Most used in past ads | It is a usable type (step 6) | Ask |
| Pixel or app | Most used in past ad groups, or the only one | One clear leader | Ask |
| Budget level | `budget_optimize_on` on past winners | 3 or more winners used campaign budgets | Ad group budgets |
| Budget amount | Median daily spend of past winners, rounded to the nearest 10 | There is a winner | The TikTok minimum or the cost-per-result rule in step 7, whichever is higher |
| Bid, pacing, schedule | None | Always: no bid cap, smooth pacing, start after review time, no end date | |

Landing page hints:

- Cart or checkout paths suggest Sales.
- Contact, booking, quote, apply or sign-up paths suggest Leads on the website.
- An app store link suggests App promotion.
- No conversion path suggests Traffic, Reach or Video views.

If past campaigns ran in several languages with no clear winner, use the main one and say so in the plan.

Tag every inferred value in the plan with its source:

- "copied from your winner Skincare_Q1_Sales"
- "median of your last 4 winners"
- "most-used pixel, 4 of the last 6 campaigns"
- "default, no history in this account"
