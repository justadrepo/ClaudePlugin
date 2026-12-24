---
name: create-tiktok-campaign
description: Build a new TikTok ad campaign end to end with the JustAd tools, from goal and audience to paused campaign, ad groups and ads, using the advertiser's own TikTok history for defaults. Offers a quick path (Claude drafts the plan, the user edits it) and a detailed path (the user decides each step). Use when the user says "create a TikTok campaign", "run TikTok ads", "launch on TikTok", "set up a TikTok lead gen campaign", "promote my app on TikTok", "boost a TikTok post" or "run a Spark Ad". Not for reviewing or fixing existing campaigns (performance-audit), comparing accounts (compare-accounts), or other platforms (create-facebook-campaign, create-snapchat-campaign, create-google-campaign). For small edits to a live TikTok campaign use the justad skill.
---

# Create a TikTok campaign

Take the user from a goal to a complete TikTok campaign, created disabled, then activated only when they say so. TikTok's hierarchy is advertiser, campaign, ad group, ad. Say "ad group", not "ad set".

Principles:

- Don't ask for anything the tools or the conversation already answer.
- Back each recommendation with the account's own data. If there is none, say so and label the default as a default.
- Never invent ids. Pixels, identities, apps, locations, interests and media ids come from tools, or from the user when no tool lists them.
- Nothing is written to the account until the plan is approved (step 8). The one exception is a new pixel, which needs its own yes.

Reference files:

- [references/quick-path.md](references/quick-path.md): what to infer and when to ask instead. Read it when the user picks the quick path.
- [references/objectives-and-payloads.md](references/objectives-and-payloads.md): objective mapping, pixel event rules, app and lead recipes, and the create calls. Read it when the goal is chosen, and again before creating.
- [references/creative-and-spark-ads.md](references/creative-and-spark-ads.md): Spark Ads, asset specs, covers, copy rules, calls to action, multi-language copy. Read it at step 5.
- [references/troubleshooting.md](references/troubleshooting.md): failures and recovery, tool limits. Read it when a call fails or the user asks for something the tools can't do.

## Start

1. Check that the JustAd tools are available. If they aren't, follow the justad-connect skill.
2. Call `justad_list_advertisers`, and tell the user which advertiser and agency are selected. Switch with `justad_switch_advertiser` only if they want another one.
3. Load context in parallel, without asking anything:
   - `tiktok-get-campaigns` with `page_size` 50. This also proves the TikTok connection works.
   - `tiktok-get-identities`.
   - `tiktok-get-insights` at `data_level` `AUCTION_CAMPAIGN` for the last 90 days, with metrics `spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, `conversion`, `cost_per_conversion`, `result`, `cost_per_result`.
4. If TikTok returns "no credentials" or a token error, stop. The user must connect or reconnect TikTok in the JustAd app.
5. No tool returns the TikTok account's currency or timezone. If the user hasn't said, ask for both once. Every budget and start time depends on them. Never guess them from the brand or country.

A past winner, wherever this skill mentions one, is a campaign with the same objective, real results, and a cost per result at or below the account's median for that objective. With only one or two campaigns to compare, say the evidence is thin.

### Read what the user already said

Scan the request for goal, product, identity or handle, pixel, countries, age, gender, language, budget, dates, landing page and post links. Match names against the tool results:

- One match: use it, and mention it in one line.
- Several matches: ask, showing only those candidates.
- No match: treat it as a hint and ask. Don't use it as an id.

## Choose the path

Ask once, unless the user already made it obvious:

1. **Quick (recommended):** Claude drafts the campaign from the account's history and the user edits the plan before anything is created. Best for beginners and fast launches.
2. **Detailed:** the user decides each step, with a recommendation each time. Best for experienced buyers who want control.

Both paths use the same steps and end at the same plan review. In either path, group related questions into one message, recommend a default, and use an interactive question tool if the client has one.

What the quick path always asks, because it can't be inferred:

- the creative source and the media or post
- a choice of ad copy
- the destination URL, for website goals
- the lead form page id, for TikTok lead forms
- the currency and timezone, and the target countries when there is no history

Infer everything else using `references/quick-path.md`, and tag each inferred value in the plan with its source, so the user can see what to check.

## Step 1. Goal

Offer these goals: website sales, leads, app promotion, traffic, reach, video views, and engagement or followers. Then settle the follow-up:

- **Leads:** TikTok instant form (fast, native, usually more leads at lower intent) or the user's website form (needs a working pixel and a form event). A landing page can be built with the create-landing-page skill.
- **App:** installs (`APP_INSTALL`) or re-engagement (`APP_RETARGETING`).

Map the goal with the table in `references/objectives-and-payloads.md`. The rules that shape the rest of the flow:

- Sales and website leads use `WEB_CONVERSIONS`. They need a pixel, an optimization event and a landing page URL.
- Use `PRODUCT_SALES` only for a TikTok Shop or catalog, and send the user to TikTok Ads Manager for it. The tools have no fields for the shop or catalog.
- `APP_PROMOTION` needs an app already registered in TikTok, with the app id on both the campaign and the ad group.
- TikTok instant forms use `LEAD_GENERATION` and need a form page id from TikTok Ads Manager.
- Engagement works poorly on plain uploaded videos. Recommend a Spark Ad.
- Never use the old objective names `CONVERSIONS` and `APP_INSTALL`, even though the tool accepts them.

If the user wants Sales but has no website, say so now. A missing pixel is handled in step 6.

## Step 2. Industry

Infer the industry and sub-category from campaign names and the landing page. If nothing is clear, ask in one question. Use it to choose interests, copy angles and expectations.

Compute the account's own benchmarks from the 90-day insights: CPM, CPC, CTR, conversion rate, cost per result. If there is no relevant history, say this is the first campaign of its kind here and that you have no benchmark. Don't fill the gap with made-up numbers.

For housing, jobs or credit offers in the US or Canada, set `special_industries` on the campaign (`HOUSING`, `EMPLOYMENT`, `CREDIT`), and expect limits on age, gender and location targeting.

## Step 3. Audience

Ask for locations, age, gender and languages together.

- **Locations:** resolve each name with `tiktok-search-targeting`, using `search_type` `FUZZY_SEARCH`, one keyword per call, `geo_types` such as `COUNTRY` or `CITY`, the campaign's `objective_type`, and `placements` `["PLACEMENT_TIKTOK"]`. Add `promotion_type` unless the objective is `REACH`, `VIDEO_VIEWS` or `ENGAGEMENT`. `tiktok-get-regions` returns the full list if search finds nothing. Pass ids as strings. If a place has no match, ask. Never drop it silently.
- **US and Canada postal codes:** `search_type` `BATCH_ZIPCODE_SEARCH` with `region_codes` `["US"]` or `["CA"]`. Put the results in `zipcode_ids`.
- **Age:** `AGE_13_17`, `AGE_18_24`, `AGE_25_34`, `AGE_35_44`, `AGE_45_54`, `AGE_55_100`. There are no custom ranges. Include 13 to 17 only when the product is meant for teens and the user asks. TikTok restricts teen targeting in some markets.
- **Gender:** always pass one of `GENDER_UNLIMITED`, `GENDER_FEMALE`, `GENDER_MALE`.
- **Languages:** two-letter codes such as `en` or `ar`.
- **Custom audiences:** no tool lists them. If the user wants a lookalike, retargeting or a customer exclusion, ask for the audience id from the Audiences section of TikTok Ads Manager. For Sales, recommend excluding recent buyers when they have that id.

**More than one language means one set of ad groups per language**, each with a single `languages` value and its own copy. Never run Arabic copy in an English ad group or the reverse.

## Step 4. Structure and targeting

Recommend one of these:

| Structure | Ad groups | Use when |
| --- | --- | --- |
| Broad | 1 | New account, small budget, or no interest data |
| Broad + Interests + Keywords | 3 | Past winners used interests, and the budget can feed three groups |
| Interests + Keywords | 2 | The user wants tight control or a niche product |
| Custom | User decides | For each group: broad, interest category, interest keyword, or custom audience |

- **Broad:** `smart_audience_enabled` and `smart_interest_behavior_enabled` true. Location, age, gender and language only.
- **Interests:** call `tiktok-get-interest-categories` once with `version` 2 and `placements` `["PLACEMENT_TIKTOK"]`. Match your ideas by name, take the closest real category, and put the ids in `interest_category_ids`.
- **Keywords:** call `tiktok-recommend-interest-keywords` once per language with a seed keyword, `mode` `SEMANTIC_RECOMMEND`, `audience_type` `GENERAL_INTEREST`, `limit` 20. Take the best 5 to 10 that are both relevant and large by `audience_coverage`, and put them in `interest_keyword_ids`. For Sales, also try `audience_type` `PURCHASE_INTENTION` and put those ids in `purchase_intention_keyword_ids`.
- Keep both smart settings false for Interests and Keywords groups so the test stays clean.
- Placement is TikTok only: `placement_type` `PLACEMENT_TYPE_NORMAL`, `placements` `["PLACEMENT_TIKTOK"]`. Add Pangle or automatic placement only if the user asks.

Limits: at most 3 structures per language, and about 6 ad groups in total. Structures times languages gives the count. Check it against the budget in step 7 before settling, and simplify to Broad per language if the budget is too thin.

Name each group with its structure and language, for example `Broad | AR`. If past campaigns follow a naming pattern, or the agency uses Guard, copy that pattern.

## Step 5. Creative

Read `references/creative-and-spark-ads.md`, then ask where the creative comes from:

1. **Spark Ad:** boost an existing TikTok post, the brand's or a creator's. The post must be authorized for ads first.
2. **Library:** reuse a video or image already in the account. List them with `tiktok-get-videos` or `tiktok-get-images`.
3. **New media:** public links to the files. The upload tools only take a URL, so ask for a link if the user has a local file.

Essentials:

- **Number of ads:** recommend 3 or more distinct ads per ad group, so TikTok has something to compare. One is enough to launch, so don't block on it. The limit is 20 per ad group.
- **Video:** vertical 9:16, 1080 x 1920, MP4 or MOV, 5 to 60 seconds, a hook in the first 2 seconds, no watermark from another platform.
- **Cover:** every non-Spark video ad needs a cover image id with the same aspect ratio. Take the video's own automatic cover, so the user has nothing to do.
- **Ad text:** 1 to 100 characters. Write 3 to 5 numbered options with different angles, in one language at a time.
- **Display name:** optional, up to 30 characters. The TikTok handle normally shows instead.
- **Call to action:** pick one valid for the goal.
- **Destination URL:** required for website goals. It must start with https and be the final page. Add UTM parameters, with `utm_source` set to `tiktok` and `utm_campaign` set to the campaign name.

Mention real problems you see in the assets. The user can still proceed.

## Step 6. Identity, pixel, app, lead form

### Identity

Every ad needs an `identity_id` and `identity_type`:

| Type | Use |
| --- | --- |
| `TT_USER` | A TikTok account linked to the ad account. Preferred. |
| `BC_AUTH_TT` | A TikTok account shared through a Business Center. Also needs `identity_authorized_bc_id`. |
| `AUTH_CODE` | A creator's post authorized by code. Expires, so check the end date against the flight. |
| `CUSTOMIZED_USER` | A name and picture with no TikTok account. Deprecated and rejected when creating ads. Never pick it. |

Take the one the user named, or the only usable one, or the one most used in past ads (`tiktok-get-ads`). Say which you picked. If a Business Center identity comes back without its Business Center id, ask the user for that id, then call `tiktok-get-identities` with `identity_type` `BC_AUTH_TT` and `identity_authorized_bc_id`.

If there is no usable identity, stop. No tool can create one. The user has to link a TikTok account in TikTok Ads Manager or Business Center, then you reload the list.

### Pixel (Sales, website leads, optional for Traffic)

Call `tiktok-get-pixels`. Use the only one or the clear most-used one, otherwise ask.

- **No pixel:** offer to create one with `tiktok-create-pixel` (name up to 128 characters), switch to Traffic, or stop. A new pixel must be installed on the site and fire the chosen event before conversion ads can learn. Give the user the pixel code and wait for them to confirm it is installed.
- **Event:** optimize for the event that matches the goal, if it has volume. If purchases are rare, move up the funnel. The ladder is in `references/objectives-and-payloads.md`.
- **Health check:** no tool shows event counts, so run the check in the payload reference. If the pixel looks quiet, warn the user in the plan and suggest TikTok Events Manager or a higher-funnel event. It's a warning, not a block.
- Always send `optimization_event` together with `pixel_id`.

### App

Call `tiktok-get-apps`. iOS and Android are separate apps, and each needs its own campaign. If there are none, stop: the user must register the app in TikTok Ads Manager first.

### TikTok lead form

Forms can't be created or listed here. Ask the user to:

1. Build the form in TikTok Ads Manager (instant forms, in the lead generation tools), with a privacy policy link, and publish it.
2. Send you its page id.

Don't create a lead campaign without the page id. If the user doesn't want a form, offer website leads instead. For two languages, recommend one form per language. Form advice and where the leads go are in the payload reference.

## Step 7. Budget, bid and schedule

### Budget

Amounts are whole units of the account currency: 80 means 80, not cents.

- **Minimums:** TikTok's usual floors are the equivalent of 20 USD a day per ad group and 50 USD at campaign level. For a total budget, the ad group floor is the daily floor times the number of days. Other currencies have their own equivalents. If TikTok rejects the amount, the error states the exact minimum.
- **Enough to learn:** give each ad group at least 5 times the expected cost per result a day where possible. A 14 USD cost per purchase needs about 70 USD a day.
- **Total:** daily spend is the number of ad groups times the budget per group. State it. If the split leaves a group under the floor, cut groups or languages.

| | Ad group budget (ABO) | Campaign budget (CBO) |
| --- | --- | --- |
| Use for | First campaigns, new pixels, fair tests. Default. | Accounts with 3 or more winners that already used CBO, or when the user asks |
| Campaign | `budget_optimize_on` false, no budget | `budget_optimize_on` true, `budget_mode` `BUDGET_MODE_DAY`, `budget` |
| Ad group | `budget` and `budget_mode` | Budget lives on the campaign. See the CBO note in the payload reference. |

Budget modes: `BUDGET_MODE_DAY` (daily, the default), `BUDGET_MODE_TOTAL` (lifetime, needs an end date, not available with CBO), `BUDGET_MODE_INFINITE` (no limit; don't use it as a way to run without a cap).

The budget level can't be switched later with these tools, so settle it now.

### Bid and pacing

- `BID_TYPE_NO_BID` by default. TikTok gets the most results for the budget.
- `BID_TYPE_CUSTOM` only when the user has a target cost. Warn that a tight cap can stop delivery.
- `PACING_MODE_SMOOTH` by default. Use `PACING_MODE_FAST` only for a short, urgent flight.

### Schedule

- `schedule_start_time` is always required, as `YYYY-MM-DD HH:MM:SS`, and must be in the future.
- **Timezone:** the tool doesn't state one. TikTok's API treats these times as UTC, while the user thinks in the account's timezone. Convert, and show both in the plan: "starts 5 March 09:00 Dubai, sent as 05:00". After creating the first ad group, ask the user to compare the start time shown in TikTok Ads Manager, and fix it with `tiktok-update-adgroup` if it is off.
- Ongoing: `SCHEDULE_FROM_NOW`, no end. Fixed dates: `SCHEDULE_START_END` with `schedule_end_time`.
- Leave time for ad review. It often clears within hours, but can take a day or more. Start at least 30 minutes out, and preferably the next day at the start of the day.
- For limited hours, see `dayparting` in the payload reference.

## Step 8. Review the plan

Check before showing it. If anything fails, go back to that step:

- Every ad group has locations, one language set, an optimization goal and a billing event.
- Website goals: every ad has an https URL. Conversion goals: pixel and event are set.
- App goals: app id and promotion type are set. Lead form goals: a page id for every language used.
- Every ad has a usable identity, plus the Business Center id for `BC_AUTH_TT`.
- Every ad has a post id, a video or an image, and text of 100 characters or fewer.
- Every language has at least one ad group and its own copy.
- Budgets sit at the right level only, meet the minimum, and the start time is in the future.

Then show the full plan:

```
TikTok campaign plan: <campaign name>
Advertiser: <name> (<currency>, <timezone>)
Goal: <plain goal> (<objective_type>, optimizing for <goal or event>)   [source]
Budget: <amount> per day per ad group, <total> per day in total   [source]
Bid and pacing: <no cap | target cost>, <smooth>
Schedule: <start in account time> (sent as <UTC time>), <end or ongoing>

Audience: <locations>, <ages>, <gender>, <languages>   [source]
Ad groups:
  1. Broad | AR
  2. Interests | AR: <interest names>
Identity: <handle> (<type>)   [source]
Pixel / App / Lead form: <name and id, health note>   [source]

Ads (per ad group): <n>
  <asset or post link>, cover <automatic | custom>
  Text (<n>/100): "<text>"
  Button: <CTA>   URL: <full URL with UTMs>

Everything is created disabled. Nothing spends until you approve going live.
Warnings: <thin budget, quiet pixel, wrong ratio, few ads>
```

Show source tags in the quick path. In the detailed path tag only defaults the user didn't choose.

Ask: create it (disabled), change something, or cancel. Only a clear yes to creating counts. If they want changes, redo only those steps, mark the values as edited, and show the plan again. Watch for knock-on effects:

- A new language needs new ad groups, new copy and possibly another lead form.
- A new goal resets the event, the call to action, and the pixel, app or form.
- A new structure or language changes the total daily spend.

## Step 9. Create, everything disabled

TikTok creates objects as `ENABLE` when the status is left out, and they can start spending at once. Pass `operation_status` `DISABLE` on the campaign, on every ad group, and inside every item of `creatives` on every ad. Use the call templates in `references/objectives-and-payloads.md`.

1. **Media:** `tiktok-upload-video` and `tiktok-upload-image` for new files, then covers. Doing this first means a broken file can't leave a half-built campaign.
2. **Campaign:** `tiktok-create-campaign`. Keep the `campaign_id`. If it fails, stop and fix it.
3. **Ad groups:** `tiktok-create-adgroup`. Create the first, read it back with `tiktok-get-adgroup-details`, check the status, budget, targeting, event and start time, then create the rest.
4. **Ads:** `tiktok-create-ad`, one call per ad group with all its creatives in the array. Pair creatives with ad groups of the same language.
5. **Verify:** read back with `tiktok-get-campaign-details`, `tiktok-get-adgroups` and `tiktok-get-ads`. Confirm that every object is `DISABLE` and that the text, URL and identity are right. Report the review state from `secondary_status`.

If a step fails:

- Stop. List what exists, with ids. Everything already created is disabled and can't spend.
- Before any retry, look for the object with the matching `get` tool. A call that timed out may have worked, and repeating it makes a duplicate.
- Fix the cause and continue in the same campaign. Don't start a second one.
- The tools can't delete. Leftovers stay disabled until the user deletes them in TikTok Ads Manager.

## Step 10. Hand over

Report briefly:

1. **What was built:** names, ids, structure, daily spend, start time, and that everything is disabled.
2. **Why:** the account evidence behind the structure and budget, or that these are starting defaults.
3. **Tracking:** what the pixel check showed, and what to verify.
4. **What to watch in the first 72 hours**, using the account's own numbers where they exist. Rough guides, to be labelled as such:
   - CTR around 1%.
   - 6-second view rate (`video_watched_6s` divided by `video_play_actions`): under 30% points to the creative, under 25% means replace it.
   - Don't edit during the learning phase, around 50 conversions per ad group, unless something is broken.
5. **When to step in:** concrete triggers in the user's currency, such as "pause a group that has spent 3 times the target cost per result with no result".

Then ask whether to go live. Activation needs its own explicit yes, separate from the plan approval. When you get it:

1. If the start time has passed or is too close, agree a new one and update the ad groups.
2. Check that no ad was rejected in review.
3. Enable the ads with `tiktok-update-ad-status`, then the ad groups with `tiktok-update-adgroup-status`, then the campaign last with `tiktok-update-campaign-status`. All three levels must be `ENABLE` to deliver.
4. Read the statuses back and report them.

Finally, offer a daily WhatsApp check on spend and cost per result (the schedule-report skill), and a review after the first 72 hours (the performance-audit skill).
