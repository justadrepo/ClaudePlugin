---
name: create-google-campaign
description: Build a new Google Ads campaign with the JustAd tools, created paused for review. Covers Search and Demand Gen, plus a build sheet for Performance Max, Shopping, Display and App. Use for "create a Google campaign", "launch Google ads", "YouTube ads", "Performance Max". Not for audits (performance-audit), planning only (justad-strategy) or other platforms (create-facebook-campaign, create-tiktok-campaign, create-snapchat-campaign).
---

# Create a Google Ads campaign

Get facts from the account before asking. Back recommendations with a number or call them estimates. Never invent ids, volumes, costs or claims. Create nothing until the user approves the full plan.

- [references/keyword-research.md](references/keyword-research.md): read before choosing Search keywords.
- [references/build-and-errors.md](references/build-and-errors.md): read before creating anything, for Demand Gen, for build sheets, and when a call fails.

## What can be built here

- **Search**: everything except the settings listed in step 3.
- **Demand Gen**: one ad group and one ad per campaign. Audiences, age, gender and extra ads are added in Google Ads.
- **Display**: an empty campaign and ad group. **Performance Max**: an empty campaign and budget at most.
- **Shopping, App, classic Video**: nothing. For YouTube, offer Demand Gen.

If the type can't be completed here, say so first, then offer Search or Demand Gen, or a build sheet to finish in Google Ads.

## 1. Account

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill. Otherwise confirm the advertiser; change it with `justad_switch_advertiser`.
2. Call `google_ads_get_customer_profile` and state account name, currency and time zone.
3. Stop if `manager` is true (a manager account) or status is not `ENABLED`. Test accounts never serve: warn and ask.

`google_ads_query` takes no `OR`, brackets around conditions, functions or joins, and returns field names in camelCase.

No tool takes a customer or manager id. For a wrong account, check `google_list_accessible_customers`, then have the user select the right one in the integrations area of the JustAd app, or switch advertiser.

## 2. Path, goal and page

Ask once, unless already answered:

- **Quick** (recommended): infer what you can and show one full draft with the source of each value.
- **Detailed**: the user decides each step, your recommendation first.

Never re-ask what the user said. In both, the user confirms landing page, keywords and ad copy.

Query 90 days of campaigns (type, bidding, cost, conversions). Winners converted at or below the target cost or account median. Quick path: reuse their type, locations, languages, structure and budget; start tomorrow, no end date. Without history, default to Search and mark guessed locations and languages as guesses. Ask only about what you can't infer.

Settle goal, type, landing page (HTTPS; if none, offer the create-landing-page skill) and offer. Bidding:

- Sales: `MAXIMIZE_CONVERSION_VALUE`, or `TARGET_ROAS` with a known target
- Leads: `MAXIMIZE_CONVERSIONS`, or `TARGET_CPA` with a known target
- Search only: `MANUAL_CPC` or `TARGET_SPEND` for traffic, `TARGET_SPEND` for awareness

## 3. Locations and languages

At least one of each is required.

- Locations: 2784 UAE, 2682 Saudi Arabia, 2414 Kuwait, 2048 Bahrain, 2634 Qatar, 2512 Oman, 2818 Egypt.
- Languages: 1000 English, 1019 Arabic.

Look up all others, including cities, with `google_ads_query` on `geo_target_constant` (`id`, `canonical_name`, `status`) or `language_constant` (`id`, `name`, `code`). If several match, the user picks.

Language is set on the campaign. Search: one ad group per language, or separate campaigns for separate budgets. Never mix languages in an ad group or translate keyword lists. Demand Gen: one campaign per language.

The tools can't set presence-only targeting (Google's default includes people interested in a place), radius, ad schedule, devices, age, gender or audiences. Mention relevant ones at handoff.

## 4. Keywords and ads (Search)

One ad group per theme: one for a new account, at most three per language, about six in total, each with 5 or more keywords (ideally 8 to 15).

One responsive search ad per ad group, in its language: `headlines` 3 to 15 (30 characters), `descriptions` 2 to 4 (90), optional `path1` and `path2` (15), `final_urls` (HTTPS).

- Count characters yourself; Chinese, Japanese and Korean count double.
- Use only facts from the user or page.
- Ad text can't be edited later; a change means a new ad and pausing the old one.
- Add UTM parameters unless the account uses a tracking template.
- Recommend up to 6 sitelinks (`link_text` 25, two description lines of 35, both or neither) and 4 to 6 callouts (25). They show campaign-wide, in every language.

## 5. Conversions and EU declaration

Query enabled `conversion_action` rows (`name`, `category`, `primary_for_goal`), then 30-day counts from `customer`: the segment `conversion_action_name` with the metrics `conversions` and `conversions_value`.

- 30 or more on a relevant action: conversion bidding.
- Under 30: `MANUAL_CPC` (Search) or `MAXIMIZE_CONVERSIONS` with no target, with a warning.
- No values: no `MAXIMIZE_CONVERSION_VALUE` or `TARGET_ROAS`.
- No actions: `MANUAL_CPC` or `TARGET_SPEND` for Search; stop for Demand Gen.

Google optimizes to the account's primary goals; the tools can't choose an action per campaign.

Always pass `contains_eu_political_advertising`: `DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING` for normal campaigns, shown in the plan as the user's declaration. If political (`CONTAINS_EU_POLITICAL_ADVERTISING`), stop and have the user check Google's rules.

## 6. Budget, bids and dates

Daily budget, from the first that applies:

1. Median daily spend of winners of the same type
2. Search: median high top-of-page bid of chosen keywords × 20
3. Labeled rule of thumb: 30 to 50 US dollars per Search ad group, 50 to 100 for Demand Gen, in account currency

Aim for 5 times the expected cost per conversion; otherwise cut ad groups. A day can spend twice the daily budget.

All amounts, sent and reported, are micros: amount × 1,000,000 in any currency (80 is `80000000`).

- `MANUAL_CPC`: `cpc_bid_micros` on every ad group, between its keywords' low and high top-of-page bids.
- `TARGET_CPA` requires `target_cpa_micros` (optional with `MAXIMIZE_CONVERSIONS`).
- `TARGET_ROAS` requires `target_roas`, where 2.0 is 200% (optional with `MAXIMIZE_CONVERSION_VALUE`).

Dates are `YYYY-MM-DD` in the account time zone, tomorrow or later. For Search with both start and end dates, the budget's `amount_micros` is the total for the whole flight (daily figure × days), and only `google_ads_create_full_campaign` supports it. Demand Gen takes no dates at creation; set them with `google_ads_update_campaign` while paused.

## 7. Plan and approval

Show account, unique campaign name, paused status, bidding, budget (readable and micros, daily or total), dates, locations and languages with ids, networks, each ad group's page, keywords, bid and copy, negatives, sitelinks, callouts, conversion count, EU declaration, warnings, and what remains for Google Ads.

Ask: create paused, change, or cancel. After a change, redo what depends on it and show the plan again. Create only on a clear yes to the full plan.

## 8. Create paused

Pass `status: "PAUSED"` explicitly on the campaign. The all-in-one tools always create ad groups and ads `ENABLED`, so the paused campaign is what prevents spending.

Search:

1. `google_ads_create_full_campaign`
2. Negatives (keyword reference)
3. `google_ads_create_sitelink_asset`, `google_ads_create_callout_asset`: one call per item, with `campaign_id`
4. Excluded locations: `google_ads_set_campaign_targeting` with `negative_location_ids`

Demand Gen: upload images, then `google_ads_create_demand_gen_campaign`.

If a step fails, stop and follow "Partial builds" in the build reference. Never rerun an all-in-one tool over a partial build; it creates duplicates. Afterwards verify and report disapproved ads.

## 9. Hand off and activate

Report ids, paused status, what is left in Google Ads, and what to watch in the first 72 hours.

Ask separately whether to go live, stating the budget. Plan approval is not approval to spend. On a clear yes:

1. Enable paused ad groups and ads with `google_ads_update_ad_group` and `google_ads_update_ad`.
2. Enable the campaign last: `google_ads_update_campaign`, `status: "ENABLED"`.
3. Read it back.

Offer regular reports through the schedule-report skill.
