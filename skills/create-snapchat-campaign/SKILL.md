---
name: create-snapchat-campaign
description: Build a new Snapchat ad campaign end to end with the JustAd tools, from goal, audience, creatives, Public Profile and Snap Pixel checks to budget, then create the campaign, ad squads, creatives and ads paused for review. Offers a quick path (you draft the whole plan from account history and the user edits it) and a detailed path (every decision step by step). Use when the user says "create a Snapchat campaign", "launch Snap ads", "run ads on Snapchat", "set up a Snap campaign", "promote my Snap" or "turn my Spotlight into an ad". Not for auditing existing Snapchat campaigns (performance-audit), comparing accounts (compare-accounts), quick edits, pausing or activating something that already exists (justad), or campaigns on other platforms (create-facebook-campaign, create-tiktok-campaign, create-google-campaign).
---

# Create a Snapchat campaign

Take the user from an idea to a complete Snapchat campaign, created paused, using their real account data. Don't ask for what the tools can tell you, and don't let the user pick something the data says won't work.

Hierarchy: organization → ad account → campaign → ad squad → ad → creative → media. An ad squad is what Meta calls an ad set. Use Snapchat's words with the user: ad squad, Public Profile, swipes.

Reference files:

- `references/quick-path.md`: how to infer each decision, with fallbacks. Read it when the user picks the quick path.
- `references/targeting.md`: targeting spec shapes, id lookups, segments, language splits, industry list. Read it before stages 2 to 4, and before writing any `targeting` object.
- `references/build-payloads.md`: exact parameters for each create call, creative types, calls to action, and the error table. Read it before building, and whenever a call fails.

## Ground rules

- Create everything with `status: "PAUSED"`, passed explicitly on the campaign, every ad squad and every ad.
- Get approval of the full plan before any write, including media uploads and claiming a Snap. Get a separate approval before activating.
- Take every id from a tool. A name the user mentions is a hint until it matches a record.
- Back each recommendation with account data, or call it a default. Never invent benchmarks.
- Reuse what the user already said. Scan the conversation for account, goal, audience, budget, dates and URL before asking. One match: use it and mention it in a line. Several: ask between those only.
- Batch related questions, with a recommended default for each. Use the client's question tool if it has one, otherwise a short numbered list.
- All amounts sent to Snapchat are in micro-currency: 1 unit of the account currency = 1,000,000, whatever the currency.

## Stage 0: Workspace and ad account

1. Check the JustAd tools are available. If not, follow the justad-connect skill. Call `justad_list_advertisers` and confirm the advertiser.
2. Call `snapchat-get-organizations` with `with_ad_accounts: true`. Each organization lists its ad accounts with id, name, status, currency, timezone and the user's role.
3. Work out which ad account the tools act on. The Snapchat tools always use the ad account connected to the selected JustAd advertiser, and none of them accepts an ad account id. Read `ad_account_id` from any record returned by `snapchat-get-campaigns`, `snapchat-get-pixels`, `snapchat-get-media` or `snapchat-get-creatives`, and match it to the organizations list. If the account is empty and several are listed, ask the user to check in the JustAd app which one is connected.
4. Confirm in one line: "Setting this up in <account> (<currency>, <timezone>)."

If the user wants another ad account, don't continue in the wrong one. Switch with `justad_switch_advertiser` if it belongs to another advertiser, otherwise they change the connected account in the JustAd app.

Stop if the account status isn't `ACTIVE`, or if the user's role is read-only or reporting only. Keep the organization id, ad account id, currency and timezone. There is no billing check in the tools. If funding is broken, the first create call returns the error.

## Stage 0.5: Quick or detailed

Ask once, unless the user already made it clear:

- **Quick (recommended when unsure):** you draft the full plan from account history, Public Profile and landing page. The user provides only creatives, copy choices, call to action and destination URL, then edits the draft.
- **Detailed:** you walk through every decision. Best for experienced media buyers.

Quick path: read `references/quick-path.md`, ask for creatives and destination URL first (the URL also helps you infer the goal), infer stages 1 to 4, 6 and 7, get the copy picked, then go to stage 8. When a fallback says to ask, ask only that stage's question and stay on the quick path.

Detailed path: run stages 1 to 8 in order. Both meet at stage 8.

## Stage 1: Goal

Ask for the goal if it isn't clear. It sets the objective, optimization goal, and creative and ad types.

| Goal | `objective_v2_type` | Default `optimization_goal` | Creative `type` | Ad `type` | Pixel |
| --- | --- | --- | --- | --- | --- |
| Sales on a website | `SALES` | `PIXEL_PURCHASE` | `WEB_VIEW` | `REMOTE_WEBPAGE` | Required |
| Leads on a website | `LEADS` | `PIXEL_SIGNUP` | `WEB_VIEW` | `REMOTE_WEBPAGE` | Required |
| Leads, Snapchat instant form | `LEADS` | `LEAD_FORM_SUBMISSIONS` | `LEAD_GENERATION` | `LEAD_GENERATION` | No |
| Traffic | `TRAFFIC` | `LANDING_PAGE_VIEW` with a pixel, else `SWIPES` | `WEB_VIEW` | `REMOTE_WEBPAGE` | Better with |
| App installs | `APP_PROMOTION` + `APP_INSTALL` | `APP_INSTALLS` | `APP_INSTALL` | `APP_INSTALL` | No |
| App re-engagement | `APP_PROMOTION` + `APP_REENGAGEMENT` | `APP_PURCHASE` | `DEEP_LINK` | `DEEP_LINK` | No |
| Awareness | `AWARENESS_AND_ENGAGEMENT` | `IMPRESSIONS` | `SNAP_AD` | `SNAP_AD` | No |
| Video views and engagement | `AWARENESS_AND_ENGAGEMENT` | `VIDEO_VIEWS_15_SEC` (or `VIDEO_VIEWS`) | `SNAP_AD` | `SNAP_AD` | No |

The second value for app goals is `promotion_type`. For leads, ask website or instant form. For apps, ask installs or re-engagement.

Limits to raise now, not at the end:

- **Instant forms:** the creative tool has no field for a lead form id, so this can't be finished here. Offer website leads instead (the create-landing-page skill builds a page with a JustAd form), or have the user build it in Snapchat Ads Manager.
- **Sales or website leads without a website or pixel:** stop. A pixel has to be installed first. Offer a `SWIPES` traffic campaign if they have a page.
- **App campaigns:** collect the iOS app id and/or the Android app URL, the app name, an icon image, and the deep link for re-engagement. Snapchat also needs a Snap App ID set up on its side, and the tools can't set it. If an app goal is rejected for that reason, the user finishes the setup in Snapchat Ads Manager.

## Stage 2: Industry

The industry guides interests, creative angles and age range. Call `snapchat-get-campaigns` and look at the last 90 days. The tool has no date filter, so page through with `cursor` and filter on `created_at` yourself. If names or the Public Profile category suggest an industry, confirm it in one question. Otherwise ask for the industry first, then the sub-category (list in `references/targeting.md`).

Pull the account's own benchmarks with `snapchat-get-insights`: `level: "campaign"`, `granularity: "TOTAL"`, `start_time` and `end_time` (both required for `TOTAL`), and `metrics` such as `impressions`, `spend`, `swipes`, `conversion_purchases`, `conversion_purchases_value`, `conversion_sign_ups`. Spend and purchase value come back in micro. Work out CPM, cost per swipe and cost per result. With no history, tell the user you have no benchmarks for them yet.

For the Middle East, plan for native Arabic copy, right-to-left layouts and local payment methods (Mada, STC Pay, Tamara, cash on delivery). Snapchat's audience there skews young, so check the age range fits the buyer.

## Stage 3: Audience

Ask together: locations, age range, gender, languages.

- **Locations:** a country needs only its lowercase two-letter code. For anything finer, look up ids with `snapchat-search-geos` (region, metro or postal code). There is no city level: map a city to its region or metro and tell the user.
- **Age:** 13 is the platform minimum. Recommend 18 or older unless the product is for teens.
- **Gender:** `"MALE"` or `"FEMALE"`. For everyone, leave the field out.
- **Languages:** two-letter ISO codes, set inside `demographics`. Two or more languages means one ad squad per language, each with its own copy. Mismatched copy and language hurts swipe rate.
- **Exclusions:** for acquisition goals, offer to exclude existing customers using a segment from `snapchat-get-segments`.

There is no reach estimate tool: say so if asked, and avoid stacking a small location with niche interests.

## Stage 4: Targeting structure

Recommend one, citing past results if you have them:

1. **Broad + custom segment + interest stack** (3 squads): accounts with usable segments and at least 3 past winners.
2. **Broad only** (1 squad): new accounts, small budgets, no segments.
3. **Custom segment + interest stack** (2 squads): conservative.
4. **Custom:** ask how many squads and the type of each.

Rules:

- At most 3 structures per language. Total squads = structures × languages. Keep it to about 6 unless the budget feeds each one.
- Put the language in each squad name, such as `Broad - AR`. Each squad carries exactly one language when the campaign is split.
- Check every interest with `snapchat-search-targeting-categories` for each country, using `category_type: "SCLS"` by default. Drop ids that don't exist there and use the closest match.
- For housing, credit or employment ads, search with `is_hec: true` and warn that Snapchat restricts targeting for these categories.

## Stage 5: Creatives

Always ask, on both paths. Aim for at least 3 creatives per ad squad so Snapchat has variety to optimize. If the user has fewer, say it's a weakness and let them decide.

**A. Run an existing Snap as an ad.** Claiming is a write, so do it only after the plan is approved.

- *From their Public Profile:* works when the profile shows `share_authorized_data_with_api_partners: true` in `snapchat-get-public-profiles`. List posts with `snapchat-get-profile-spotlights`, and `snapchat-get-profile-stories` then `snapchat-get-story-snaps` (pass the story's `created_at` and `ended_at` to avoid timeouts). Show caption, date and thumbnail. The Spotlight or Snap `id` is the `snap_id` to claim; a story id is not.
- *By Ad Code:* use this if the list calls return 403 or a creator owns the Snap. Ask for the code: in the Snapchat app, Profile Manager → the Snap → Generate Ad Code. Claiming by code also needs `profile_id`, which is the advertiser's own Public Profile, not the creator's. The ad can't show the creator's profile through these tools.
- Most organic Snaps have no link, so still collect a headline, call to action and destination URL.

**B. Reuse something in the ad account.** List `snapchat-get-creatives` with `review_status: "APPROVED"`, and `snapchat-get-media`. Check a creative with `snapchat-get-creative-details`: its type must match the goal, its URL must be right for this campaign, and its copy must match the squad's language. Creatives can't be edited here. If anything has to change, make a new creative from the same media. Raw media needs one too.

**C. New images or videos.** The upload tool needs a public direct link to the file itself, not a sharing or preview page. If the user has local files, ask them for links. Specs: 9:16 at 1080×1920. Video MP4 or MOV, 3 to 180 seconds, up to 1 GB. Images PNG or JPG. Ask for a replacement if a file is outside these. If you can view it, flag a weak first 2 seconds, cluttered text or no call to action.

**Copy (A, C and new creatives from B):**

- Headline: required, 34 characters at most. Brand name: 32 at most, optional when a Public Profile is attached (its name shows instead).
- Write 3 to 5 numbered options per field with different angles (benefit, urgency, social proof, problem, founder story), tagged by angle. Show character counts. Use only claims the user gave you.
- For several languages, write each one natively and get a pick per language. Never reuse one language's copy for another.
- If the user's own text is too long, offer a shorter version rather than cutting it off.

**Call to action and URL:** suggest a call to action that fits the creative type (list in `references/build-payloads.md`). `WEB_VIEW` needs a full destination URL including the secure scheme. Add UTMs, for example `utm_source=snapchat` and `utm_campaign=<campaign name>`. Don't move on without the URL.

## Stage 6: Public Profile and pixel

**Public Profile.** Call `snapchat-get-public-profiles` with the `organization_id` of the connected ad account. Without it, the tool returns profiles from every organization the user can access, which for an agency includes other clients. Match on the advertiser's name and confirm if there's any doubt. Errors per organization appear in `organizations_searched`. With no profile, continue with a brand name: a warning, not a blocker.

**Pixel.** Skip for awareness, video views and app goals. Call `snapchat-get-pixels` without arguments for the connected ad account. None, and the goal needs one: stop and explain. Several: ask, showing each one's status.

**Eligibility gate.** Before using any `PIXEL_*` goal, call `snapchat-get-pixel-eligibility` with `pixel_id` and `optimization_goal`. Leave the goal out to get every goal in one call.

| `eligibility_status` | Do |
| --- | --- |
| `ELIGIBLE` | Use it. |
| `ELIGIBLE_WARNING` | Usable. Warn that low event volume may slow learning, and give `purchase_volume_l7_snapshot`. |
| `INELIGIBLE` | Never use it: the ad squad is rejected with E3017. Step down. |

Fallback ladder:

- Sales: `PIXEL_PURCHASE` → `PIXEL_ADD_TO_CART` → `PIXEL_PAGE_VIEW` → `LANDING_PAGE_VIEW` → `SWIPES`
- Website leads: `PIXEL_SIGNUP` → `PIXEL_PAGE_VIEW` → `LANDING_PAGE_VIEW` → `SWIPES`

`LANDING_PAGE_VIEW` needs a pixel but no eligibility check, and `SWIPES` needs neither, so there is always a rung left. Landing on either means this is a traffic campaign in practice: say so, offer to change the objective to `TRAFFIC`, and suggest warming the pixel up for 1 to 2 weeks before a conversion campaign.

- Conversion goals usually need about 50 matching events a week. Explain a downgrade with the pixel's own numbers and `ineligible_properties`.
- Results come per `conversion_window`. The ad squad tool can't set a window, so go by the record for the standard one (`SWIPE_28DAY_VIEW_1DAY`), and don't count on a goal that is eligible only under another window.
- If `event_quality_score_snapshot` is under 5, warn about weak signal, recommend fixing pixel events or adding server-side conversions, and offer to wait.
- On the detailed path, let the user choose the fallback. On the quick path, step down yourself and put it in the plan's warnings.
- Pass `pixel_id` on the ad squad even when the goal ends up as `SWIPES`, so conversions are still measured.

## Stage 7: Budget and schedule

Budget sits on the ad squad. Anchor it on the median daily spend of past winning squads (`snapchat-get-insights` with `level: "adsquad"`). Ask together: daily budget per squad, bid strategy, start and end, optional campaign cap.

- **Minimums:** 5,000,000 micro (5 units) a day per ad squad, and 20,000,000 (20 units) for a campaign cap. Snapchat may set higher minimums in some currencies.
- **Sensible floor:** about 5 times the expected cost per result per squad per day, and roughly the equivalent of 20 to 30 US dollars. Both are guidelines: convert to the account currency and label them.
- **Always state the total:** squads × daily budget. If each squad falls below the floor, suggest fewer structures or languages.
- **Bid strategy:** `AUTO_BID` by default. `LOWEST_COST_WITH_MAX_BID` caps the bid and can stall delivery. `TARGET_COST` only suits high conversion volume. Both need `bid_micro`.
- **Campaign caps (optional):** `daily_budget_micro` on the campaign caps daily spend across all squads, and `lifetime_spend_cap_micro` caps the total.
- **Lifetime budget:** a squad can use `lifetime_budget_micro` instead of a daily budget. Set an `end_time` with it.
- **Schedule:** the campaign needs a `start_time` in ISO 8601. Convert from the account timezone and set "now plus 5 minutes" when you make the call, not when you draft the plan. `end_time` must be after the start. Nothing runs until it's activated, whatever the start time.

## Stage 8: Review and approval

Check first. If something fails, go back to that stage:

1. Objective, optimization goal, creative type and ad type come from the same row in stage 1 (after any downgrade).
2. Every squad has a location, a name, and one language if the campaign is split.
3. Every `WEB_VIEW` creative has a full destination URL. Every headline is 34 characters or fewer, every brand name 32 or fewer, and a creative without a brand name has a Public Profile.
4. Every `PIXEL_*` goal is `ELIGIBLE` or `ELIGIBLE_WARNING` on the chosen pixel. Check again if the goal or pixel changed, or if time has passed.
5. Budgets meet the minimums, and `bid_micro` is set for any strategy other than `AUTO_BID`.
6. Every language has its own copy and at least one squad.

Then show the plan:

- Ad account, campaign name, objective, optimization goal
- Audience, and an ad squad table: name, language, targeting, daily budget
- Creatives: asset, headline with character count, brand name, call to action, destination URL
- Public Profile, pixel and its eligibility
- Bid strategy, schedule with timezone, caps, total daily spend (in currency, with the micro value for squad budgets)
- Counts: creatives (assets × languages) and ads (matching creatives per squad)
- Warnings: downgrades, thin budget, few creatives, missing profile
- "Everything will be created paused"

On the quick path, add a short source to every value you filled in, such as "from your last winner <name>" or "default, no history".

For the name, copy the pattern of the account's existing campaigns. If there isn't one, use something like `Skincare_KSA_Sales_May2026`.

Ask: create it paused, change something, or cancel. For changes, ask which sections, redo only those, and show the plan again. A new language needs new copy and squads; a new goal or pixel needs a new eligibility check. Only a clear yes to the current plan lets you build.

## Build

Read `references/build-payloads.md` for the parameters. Work in this order and keep every id:

1. **Campaign:** `snapchat-create-campaign`, paused. Stop if it fails.
2. **Media:** `snapchat-upload-media` for each new file, or `snapchat-claim-snap` for each organic Snap. Then check `snapchat-get-media` every 5 to 10 seconds until each one is `READY`. It has no id filter, so find your id in the list and follow `cursor` if needed. After about 5 minutes, stop and report. Don't upload again without asking, since each call creates another media item.
3. **Creatives:** `snapchat-create-creative`, one per asset and language, reusing the same media id across languages. Skip for reused creatives.
4. **Ad squads:** `snapchat-create-ad-squad`, paused, one per squad.
5. **Ads:** `snapchat-create-ad`, paused, pairing each squad only with creatives in its language.
6. **Preview:** `snapchat-get-ad-preview` with each `creative_id`. Share `preview_url`, which opens without a Snapchat login and lasts about 90 days.
7. **Verify:** read back with `snapchat-get-campaign-details`, `snapchat-get-ad-squad-details` and `snapchat-get-ad-details`. Check that status is `PAUSED` and that targeting, budget and goal match the plan. Report each ad's `review_status`: `PENDING_REVIEW` is normal, `DISAPPROVED` needs a new creative.

**If a step fails:** stop, and don't blindly repeat a create call. If you can't tell whether it worked, list the entities first. Fix clear parameter errors and retry once. Report what exists with ids, what's missing and Snapchat's error. If anything isn't paused, pause it with `snapchat-update-entity-status`. The tools can't delete or archive, so leftovers stay paused (no spend) until the user deletes them in Snapchat Ads Manager. Resume from the failed step using the ids you have.

## Hand-off and activation

Summarize like a senior buyer:

1. What was built, with ids, and that it's all paused.
2. Why this structure, tied to their history, or that it's a first test.
3. What the pixel check found, and any downgrade.
4. What to watch in the first 72 hours: CPM, cost per swipe, swipe rate, and cost per result against their own benchmarks.
5. When to step in, with numbers from their target cost per result. For example, review a squad that has spent 3 times the target with no result. Avoid big edits while delivery is learning.
6. Next step: check the previews and the destination page.

Activate only when the user asks for it after seeing the previews. State the total daily spend first. Ads, ad squads and the campaign were all created paused, so all three levels need `ACTIVE`: use `snapchat-update-entity-status` with `entity_type` `ad`, then `ad_squad`, then `campaign` last, because that's what starts delivery. Leave disapproved ads paused. Check that the end date hasn't passed, then read the statuses back.

Offer a check-in after 72 hours, or a daily spend and results update on WhatsApp (the schedule-report skill).
