---
name: create-tiktok-campaign
description: Build a new TikTok ad campaign with JustAd, from goal to paused campaign, ad groups and ads. Use for "create a TikTok campaign", "run TikTok ads", "TikTok lead gen", "promote my app on TikTok", "boost a TikTok post" or "Spark Ad". Not for reviews (performance-audit), comparing accounts (compare-accounts), small live edits (justad) or other platforms (create-facebook-campaign, create-snapchat-campaign, create-google-campaign).
---

# Create a TikTok campaign

Always:

- Don't ask what the tools or conversation already answer. Group questions and recommend a default from the account's own data. Without data, say it is only a default.
- Never invent ids, numbers or benchmarks. Ids come from tools, or from the user when no tool lists them. Send ids as strings.
- Write nothing before the plan is approved (step 5). Only a new pixel can come earlier, with its own yes.
- Create everything paused. Pass `operation_status` `DISABLE` explicitly. If it is missing, TikTok uses `ENABLE` and can spend at once.

Read [references/objectives-and-payloads.md](references/objectives-and-payloads.md) (objectives, events, create fields) when the goal is chosen and again before creating. Read [references/creative-and-spark-ads.md](references/creative-and-spark-ads.md) (Spark Ads, media, covers, copy, buttons) at step 3.

## Start

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill first.
2. Call it and say which advertiser and agency are selected. Use `justad_switch_advertiser` only on request.
3. In parallel, call `tiktok-get-campaigns` (`page_size` 50), `tiktok-get-identities` and `tiktok-get-insights` (`data_level` `AUCTION_CAMPAIGN`, last 90 days, metrics `spend`, `ctr`, `cpc`, `cpm`, `conversion`, `cost_per_conversion`, `result`, `cost_per_result`). If the user is resuming, look for what already exists.
4. On "no credentials" or a token error, stop. The user reconnects TikTok in the JustAd app.
5. No tool returns the account's currency or timezone. Ask once, never guess.

If a name in the request matches several tool results or none, ask.

## Path

Ask once, unless obvious. **Quick (recommended):** you draft the plan and the user edits it. **Detailed:** the user decides each step with your recommendation.

Quick path always asks for the creative, a choice of copy, landing page (website goals), form page id (TikTok forms), currency and timezone, and countries if there is no history. Infer the rest and tag each value in the plan with its source. A winner is a past campaign with the same objective, real results, and cost per result at or below the account's median.

| Decision | Infer | Otherwise |
| --- | --- | --- |
| Goal | Shared by half of 90-day campaigns, landing page agrees | Ask |
| Audience | Latest winner's ad groups | Ask countries and languages. Ages 18 to 44, all genders |
| Structure | 3+ winners, one with interests or keywords: all three groups | Broad |
| Identity, pixel, app | The only one or clearly most used | Ask |
| Budget level | 3+ winners used CBO | Ad group budgets |
| Amount | Winners' median daily spend | Higher of minimum and learning rule |
| Bid, dates | No cap, smooth, no end | |

## Step 1. Goal and audience

Settle the goal. For leads, ask TikTok form or website form (create-landing-page can build the page). For apps, installs or re-engagement. For housing, jobs or credit in the US or Canada, set `special_industries` (`HOUSING`, `EMPLOYMENT`, `CREDIT`) on the campaign.

- **Locations:** `tiktok-search-targeting` with `search_type` `FUZZY_SEARCH`, one keyword per call, `geo_types` (`COUNTRY`, `CITY`), `objective_type`, `placements`, and `promotion_type` unless the objective is `REACH`, `VIDEO_VIEWS` or `ENGAGEMENT`. Fall back to `tiktok-get-regions`. Never drop an unmatched place silently.
- **US and Canada postal codes:** `BATCH_ZIPCODE_SEARCH`, `region_codes` `["US"]` or `["CA"]`, results in `zipcode_ids`.
- **Ages:** only `AGE_13_17`, `AGE_18_24`, `AGE_25_34`, `AGE_35_44`, `AGE_45_54`, `AGE_55_100`. Use 13 to 17 only for teen products on request.
- **Gender:** always `GENDER_UNLIMITED`, `GENDER_FEMALE` or `GENDER_MALE`.
- **Custom audiences:** no tool lists them. Ask for the id.
- **Languages:** two-letter codes. Each language gets its own ad groups and copy.

## Step 2. Structure

- **Broad:** `smart_audience_enabled` and `smart_interest_behavior_enabled` true. Use alone for new accounts or small budgets.
- **Interests:** both false. `tiktok-get-interest-categories` (`version` 2, `placements`), ids in `interest_category_ids`.
- **Keywords:** both false. `tiktok-recommend-interest-keywords` per language (seed keyword, `mode` `SEMANTIC_RECOMMEND`, `audience_type` `GENERAL_INTEREST`, `limit` 20), best 5 to 10 in `interest_keyword_ids`. For sales also `PURCHASE_INTENTION`, ids in `purchase_intention_keyword_ids`.

At most 3 groups per language and about 6 in total. Follow the account's naming pattern, or `Broad | AR`. Use `placement_type` `PLACEMENT_TYPE_NORMAL` and `placements` `["PLACEMENT_TIKTOK"]` unless asked otherwise.

## Step 3. Creative and identity

Offer a Spark Ad (existing post), library media or new files. Recommend 3 or more ads per ad group. One is enough, 20 is the limit. Website goals need a final https landing page with UTM parameters.

Every ad needs `identity_id` and `identity_type`:

- `TT_USER`: connected account, preferred.
- `BC_AUTH_TT`: Business Center account. Also needs `identity_authorized_bc_id`. If missing, ask for it and reload identities with both fields.
- `AUTH_CODE`: creator post, expires.
- `CUSTOMIZED_USER`: rejected. Never pick it.

If none is usable, stop. The user connects an account in TikTok Ads Manager or Business Center.

- **Pixel:** `tiktok-get-pixels`. If none, offer `tiktok-create-pixel`, Traffic, or stopping. Wait until the user confirms the new pixel is installed. A quiet pixel is a warning, not a block.
- **App:** `tiktok-get-apps`. iOS and Android need separate campaigns. If none, stop. The user registers it in TikTok Ads Manager.
- **TikTok form:** the user publishes it in TikTok Ads Manager, one per language, and sends the page id. Never create a lead campaign without it.

## Step 4. Budget and schedule

- Amounts are whole currency units. 80 means 80, not cents.
- Usual minimums are the equivalent of 20 USD a day per ad group (times the days for a lifetime budget) and 50 USD per campaign. A rejection states the exact minimum.
- Learning rule: 5 times the expected cost per result per ad group per day. If too thin, cut groups. State the daily total.
- Ad group budgets are the default. Campaign budget (CBO) is for 3+ winners that used it, or on request. The level can't be switched later.
- `BUDGET_MODE_DAY` by default. `BUDGET_MODE_TOTAL` needs an end date and doesn't work with CBO. Never use `BUDGET_MODE_INFINITE` to run uncapped.
- `BID_TYPE_NO_BID` by default. `BID_TYPE_CUSTOM` only for a target cost, which can stop delivery. `PACING_MODE_SMOOTH`, or `PACING_MODE_FAST` for short urgent flights.
- `schedule_start_time` is always required, in the future, as `YYYY-MM-DD HH:MM:SS`. TikTok reads it as UTC, though the tool doesn't say so. Convert from account time and show both. Start at least 30 minutes out, preferably next day, to allow for review.
- `SCHEDULE_FROM_NOW` has no end. `SCHEDULE_START_END` needs `schedule_end_time`.

## Step 5. Plan approval

Check the required fields for the goal. Show the full plan: advertiser, goal and event, budget per group and daily total, bid, start in both times, audience, ad groups, identity, pixel, app or form, each ad (media, text, button, landing page), sources and warnings. Say everything is created paused.

Only a clear yes to creating counts. After a change, redo what depends on it and show the plan again.

## Step 6. Create, all paused

1. **Media:** uploads, then covers.
2. **Campaign:** `tiktok-create-campaign`.
3. **Ad groups:** `tiktok-create-adgroup`. Create one, check it with `tiktok-get-adgroup-details`, then the rest. Ask the user to compare the start time in TikTok Ads Manager. Fix it with `tiktok-update-adgroup`.
4. **Ads:** `tiktok-create-ad`, one call per ad group.
5. **Verify:** `tiktok-get-campaign-details`, `tiktok-get-adgroups`, `tiktok-get-ads`. If anything is `ENABLE`, disable it at once and say so.

If a step fails, read the message, which often names valid values. Before any retry, look for the object, since a timed-out call may have worked. Fix and retry once, then stop and report the error and what exists, with ids. Continue in the same campaign and never recreate what exists. Nothing can be deleted here. The user deletes leftovers in TikTok Ads Manager.

## Step 7. Go live

Report what was built, why, and the pixel result. Advise no edits before about 50 conversions per ad group. Then ask whether to go live. This needs its own explicit yes, separate from the plan.

1. If the start time has passed or is close, agree a new one and update the ad groups.
2. Check `secondary_status`. `AD_STATUS_AUDIT` is in review. `AD_STATUS_DISABLE_BY_AUDIT_FAILED` is rejected and needs a changed ad, not a retry.
3. Set `ENABLE` with `tiktok-update-ad-status`, then `tiktok-update-adgroup-status`, then `tiktok-update-campaign-status`. All three are needed.
4. Read the statuses back and report them.

Offer a daily WhatsApp check (schedule-report) and a review after 72 hours (performance-audit).

Only in TikTok Ads Manager: Shop, catalog and Smart+ campaigns, forms, identities, Spark codes, custom audiences, audience size, app registration, deletion. Pixel event volume is in TikTok Events Manager.
