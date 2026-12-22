---
description: Build a Google Ads keyword plan with intent, themes, match types, negatives and a budget check
argument-hint: "[product, website URL or seed keywords] [market]"
---

Build a keyword plan following the "Keyword planning" playbook in the justad-strategy skill.

Input: $ARGUMENTS

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and confirm the advertiser and Google Ads customer.
2. Ask for anything missing: seed terms or website URL, competitor URLs, countries, languages and the daily budget.
3. Generate ideas with `google_ads_generate_keyword_ideas` per market and language, then check the final list with `google_ads_generate_keyword_historical_metrics`.
4. Classify keywords by intent, cluster them into tight ad group themes, and assign match types.
5. Build a negative keyword list. If the account has live search campaigns, also mine `search_term_view` with `google_ads_query` for new keywords and wasted spend.
6. Check that the budget buys enough clicks per ad group, and cut themes if it doesn't.
7. Deliver a keyword plan table (theme, keyword, match type, monthly volume, CPC range, intent, priority), the negative list and the ad group structure, plus draft responsive search ad headlines and descriptions per theme.
8. Offer to build it as a paused campaign with `google_ads_create_full_campaign`. Do not create anything without confirmation.
