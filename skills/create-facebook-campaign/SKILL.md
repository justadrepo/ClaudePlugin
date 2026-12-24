---
name: create-facebook-campaign
description: Build a new Meta (Facebook and Instagram) campaign with JustAd, created paused after plan approval. Use for "create a Facebook campaign", "launch Meta ads", "run Instagram ads", "set up a lead form campaign" or "boost this post as an ad". Not for existing campaigns (justad), analysis (performance-audit), other platforms (create-google-campaign, create-tiktok-campaign, create-snapchat-campaign) or landing pages (create-landing-page).
---

# Create a Facebook campaign

Don't ask for what the user said or a tool can show. Give each recommendation a reason: a number from this account, or "default, no history". Never invent ids or numbers. Batch related questions.

Read [references/objectives.md](references/objectives.md) before drafting the plan (valid combinations, ad set fields, special categories, errors) and [references/creatives.md](references/creatives.md) once the creative source is known (payloads).

## 1. Account

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill first. Then call it and confirm the advertiser.
2. `facebook-get-ad-accounts-list` gives `id`, `currency`, `timezone_name`, `account_status`. Stop if the status isn't 1 (active).
3. `facebook-create-campaign` and `facebook-get-ad-campaigns` take no account parameter: they use the Meta account connected to the selected advertiser. The list can show others. Identify it from `account_id` in `facebook-get-campaign-details` of an existing campaign, or ask.
4. For another account, use `justad_switch_advertiser` or have the user connect it in the JustAd app. Never mix accounts.

Use this id as `ad_account_id`, with this currency and timezone.

## 2. Path

Ask once, unless clear. **Quick** (recommended): you draft from history, page and landing page, and the user reviews. **Detailed**: you decide each stage together. Every gate below applies to both.

In Quick, always ask for creatives, copy choice and destination address. Infer the rest and show each value's source:

- Goal: at least half of recent campaigns share an objective and the landing page agrees. Otherwise ask.
- Special category: none only if clearly outside all, and the user confirms it in the plan. Otherwise ask.
- Audience: the best winner's. Otherwise market from the message, landing page or timezone, ages 25 to 65, all genders, page language. Ask if market or language is unclear.
- Page and pixel: those of recent winners, otherwise the pixel with most events in 7 days. Ask if two are equally likely.
- Budget: winners' median daily spend, otherwise about 30 USD a day.

## 3. Goal and history

- Leads: ask instant or website form. No tool lists or creates forms; the user creates it in Meta and gives the form id.
- Apps: ask for the Meta app id and store address.
- Website sales and leads need a working pixel. Without one, stop and suggest installing it, an instant form, or traffic.
- Ask about special ad categories now: housing (including property), jobs, credit or financial products, politics or social issues, gambling or gaming. Never guess or skip.

Read `facebook-get-ad-campaigns`, `facebook-get-insights` for 90 days (`objectID` the ad account, `level` `campaign`, `time_range` with `since` and `until`) and `facebook-get-ad-sets-list` for the best campaigns. A "winner" has the same objective, meaningful spend and results, and cost per result at or below the account median or user's target.

## 4. Audience and structure

- Locations: two-letter country codes, or `key` values from `facebook-search-geo-locations` (`q`, `location_types` of `country`, `region`, `city`, `zip`).
- Languages: numeric `locales`. English (US) is 6, Arabic is 28. For others, copy from an existing ad set or have the user set them in Ads Manager.
- Custom audiences and lookalikes: no tool lists or creates them. Reuse ids from past ad sets or ask for the id from Ads Manager. Without one, drop it and say so.
- Interests: only ids from `facebook-search-interests` (`q`, `locale` such as `ar_AR`).

Default to 1 broad ad set. Add lookalike and interest ad sets when a lookalike exists and there are at least 3 winners. Use at most 3 per language, each with about 20 to 30 USD a day (rule of thumb). Give each language its own ad sets, with one `locales` id and its own copy.

## 5. Creatives and copy

- Ask for new media or an existing post. No tool lists posts, so ask for the post id. A post keeps its own text.
- Recommend 3 creatives per ad set. With fewer, continue only if the user agrees.
- Every video needs a poster image in the same ratio. Don't continue without it.
- Offer 3 to 5 numbered options for primary text and headline in each language. The user chooses. Use only facts from the user or their site.
- Always ask for the destination of website ads, including boosted posts: a full secure address. Add UTMs.

## 6. Page and pixel

Call `facebook-get-pages-and-instagram-accounts` and `facebook-get-pixels` (`ad_account_id`). Page `tasks` should include `ADVERTISE`. Never show the page access tokens returned. If it's unclear which Instagram account fits the page, ask or run on Facebook only.

For website conversions or landing page views, check the pixel:

1. `facebook-get-dataset-details` (`dataset_id` is the pixel id): `is_unavailable`, `last_fired_time`.
2. `facebook-get-dataset-stats` (`aggregation` `event`, `start_time` 7 days ago as a Unix timestamp string). Sum time buckets per event.
3. `facebook-get-dataset-quality`: `composite_score` per event.

Then:

- Unavailable, never fired, or not in this account's list: stop.
- Chosen event under 50 in 7 days: show counts and ask. Options are the deepest event with 50 (`INITIATE_CHECKOUT`, `ADD_TO_CART`, `VIEW_CONTENT`, then `LANDING_PAGE_VIEWS`; for leads, instant form or landing page views), traffic first, or slower learning.
- Match quality under 5: warn and ask whether to continue.
- Only warnings returned: say quality couldn't be checked.

PageView can't be a conversion event.

## 7. Budget

- Daily floor: 5 times the expected cost per result.
- Ad set budgets (ABO) for a new pixel or first campaign. Campaign budget (CBO) with at least 3 winners that used one.
- Start with `LOWEST_COST_WITHOUT_CAP`.
- Amounts are integers in minor units: 80.00 USD is `8000`. JPY and KRW use whole numbers. For KWD, BHD, OMR and JOD the multiplier (100 or 1000) is unconfirmed: compare an existing `daily_budget` with Ads Manager. Otherwise use 100 and have the user check the paused budget before activation.

## 8. Plan and approval

Show one summary: account, campaign name, objective and event, special category, budget (amount and integer) and level, bid, schedule, audience, ad sets, creatives, copy, destination, page, Instagram, pixel, object counts, sources and warnings.

Create only after a clear yes to this plan. After any change, show it again.

## 9. Create, in this order

Create everything paused: pass `status: "PAUSED"` explicitly on every campaign, ad set and ad.

1. `facebook-create-campaign`: `name`, `objective`, `special_ad_categories` (`[]` if none), `status`.
   - CBO: add `daily_budget` or `lifetime_budget`, `bid_strategy`, `budget_rebalance_flag: true`, `is_adset_budget_sharing_enabled: true`. If Meta rejects a flag, resend without it.
   - ABO: add `is_adset_budget_sharing_enabled: false`, with no budget or bid strategy.
   - Check `account_id` with `facebook-get-campaign-details`. Stop if it isn't the planned account.
2. `facebook-upload-ad-image` (returns `image_hash`), including posters, and `facebook-upload-ad-video` with `file_url` (returns `video_id`).
3. `facebook-create-ad-creative`, one per asset and language, with `account_id`, not `ad_account_id`. Lead form, messaging and carousel creatives go inline in step 5.
4. `facebook-create-ad-set`, fields in the objectives reference.
5. `facebook-create-ad`: `ad_account_id`, `ad_name`, `ad_set_id`, `creative` (`{"creative_id": "ID"}` or inline), `status`, and for website ads `conversion_domain` (root domain only). Match languages.
6. `facebook-get-errors` with all new ids. It misses review rejections, so read `issues_info` and `ad_review_feedback` with `facebook-get-ad-details`, and share `preview_shareable_link`.

**If a step fails, stop.** Report what exists with ids, the exact error and the likely fix. After a timeout or unclear error, list the parent's children before retrying. Continue from the failed step; never recreate what exists. To start over, offer to archive with `facebook-update-entity` (`ad_account_id`, `entity_id`, `entity_type: "campaign"`, `fields: {"status": "ARCHIVED"}`).

## 10. Activate

Report ids, that everything is paused and spending nothing, and the pixel findings.

Then ask separately whether to go live. Plan approval isn't approval to spend. After a clear yes, call `facebook-activate-entity` (`ad_account_id`, `entity_id`, `entity_type`) on the campaign, each ad set, then each ad; a parent doesn't activate its children. Read the statuses back.

Offer regular updates (schedule-report skill) and a review after 72 hours (performance-audit skill).
