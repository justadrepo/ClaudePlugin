---
name: create-snapchat-campaign
description: Build a new Snapchat ad campaign with the JustAd tools, created paused for review. Use when the user says "create a Snapchat campaign", "launch Snap ads", "run ads on Snapchat", "promote my Snap" or "turn my Spotlight into an ad". Not for audits (performance-audit), comparing accounts (compare-accounts), changing or pausing existing ads (justad) or other platforms (create-facebook-campaign, create-tiktok-campaign, create-google-campaign).
---

# Create a Snapchat campaign

Read [references/build-payloads.md](references/build-payloads.md) (fields, targeting, errors) before writing `targeting`, before building, and when a call fails.

## Rules

- Create the campaign, every ad squad and every ad with `status: "PAUSED"`, passed explicitly.
- Get a clear yes to the full current plan before any write, including uploads and claiming a Snap. Get a separate yes before activating.
- Take every id from a tool. Never invent ids, numbers or benchmarks. Use account data or say it's a default.
- Amounts are in micro: 1 unit of account currency = 1,000,000.
- Reuse what the user already said. Batch questions, with defaults.

## 1. Account and path

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill first. Then call it and confirm the advertiser.
2. Call `snapchat-get-organizations` with `with_ad_accounts: true` (status, currency, timezone, user's role).
3. Snapchat tools take no ad account id: they use the account connected to the selected advertiser. Match `ad_account_id` from any campaign, pixel, media or creative record to the list. If there are none and several accounts, ask the user to check the JustAd app.
4. Confirm account, currency and timezone. Never continue in the wrong account: use `justad_switch_advertiser`, or the user changes the connected account in the JustAd app.
5. Stop if the account isn't `ACTIVE` or the role is read-only or reporting only.
6. Ask once: **quick** (default when unsure; you draft, the user edits) or **detailed** (sections 2 to 6 step by step). Both meet at section 7.

**Quick path:** ask first for creatives and destination page, and always for the copy pick. Infer the rest from the last 90 days (`snapchat-get-ad-squads` shows the targeting, budget and goal of past winners) and label each value's source. A winner has real conversions at or below the account's own median cost per result (cost per swipe for traffic, CPM for awareness). One or two conversions in total means no winners.

| Decision | Infer | Ask when |
| --- | --- | --- |
| Goal | Objective of at least half of campaigns, if the page fits | No majority, or they disagree |
| Industry | Campaign names, profile category, page | No strong signal |
| Audience | Winner's locations, ages, gender, languages. Else the market named by user or page, then organization `country`; 18 to 44, all genders, page language | Country or language unclear (currency is only a hint) |
| Structure | All three with a usable segment and 3 winners, else broad | Never |
| Profile | Name matches the advertiser | No clear match; never pick by size alone |
| Pixel | Only active one, else highest `purchase_volume_l7_snapshot` | Close or missing volumes, or different sites |
| Budget | Median daily spend of winning squads (not campaign totals), else about 30 US dollars' worth, converted, rate labelled approximate | Never |

## 2. Goal

| Goal | `objective_v2_type` | `objective` | Default `optimization_goal` | Creative / ad `type` |
| --- | --- | --- | --- | --- |
| Website sales | `SALES` | `WEB_CONVERSION` | `PIXEL_PURCHASE` | `WEB_VIEW` / `REMOTE_WEBPAGE` |
| Website leads | `LEADS` | `WEB_CONVERSION` | `PIXEL_SIGNUP` | Same |
| Traffic | `TRAFFIC` | `WEB_CONVERSION` | `LANDING_PAGE_VIEW` with a pixel, else `SWIPES` | Same |
| App installs | `APP_PROMOTION` + `APP_INSTALL` | `APP_INSTALL` | `APP_INSTALLS` | `APP_INSTALL` both |
| App re-engagement | `APP_PROMOTION` + `APP_REENGAGEMENT` | `APP_CONVERSION` | `APP_PURCHASE` | `DEEP_LINK` both |
| Awareness | `AWARENESS_AND_ENGAGEMENT` | `BRAND_AWARENESS` | `IMPRESSIONS` | `SNAP_AD` both |
| Video views | `AWARENESS_AND_ENGAGEMENT` | `VIDEO_VIEW` | `VIDEO_VIEWS_15_SEC` | `SNAP_AD` both |

The second app value is `promotion_type`. Raise limits now:

- **Instant-form leads and collection ads can't be built here** (no creative field for them). Offer website leads (create-landing-page builds the page), or the user builds it in Snapchat Ads Manager.
- **Sales or website leads need a website and pixel.** Otherwise stop, and offer `SWIPES` traffic if they have a page.
- **Apps:** collect iOS app id and/or Android store address, app name, icon, and in-app address for re-engagement. If Snapchat rejects the goal for a missing Snap App ID, the user sets it up in Snapchat Ads Manager.

## 3. Audience and structure

- `snapchat-get-campaigns` has no date filter: page with `cursor` and filter `created_at`. Confirm the industry. Get benchmarks from `snapchat-get-insights`.
- Ask locations, ages (13 minimum, recommend 18 or older), gender, languages. There's no city level (use region or metro, and say it's wider) and no reach estimate.
- For acquisition, offer to exclude customers with a `snapchat-get-segments` segment. New segments or lookalikes are made in Snapchat Ads Manager, or JustAd Audiences with Tracking.
- Structures: broad (new accounts, small budgets), custom segment + interests, or all three. At most 3 per language and about 6 squads unless the budget feeds more.
- With several languages, repeat each structure per language (`Broad - AR`), each with native copy.
- Housing, credit or employment: search interests with `is_hec: true` and warn about targeting restrictions. Flag ad policy limits for health, finance, crypto, alcohol and gambling.

## 4. Creatives

Aim for 3 per squad.

- **Snap from the Public Profile:** needs `share_authorized_data_with_api_partners: true` on the profile. List `snapchat-get-profile-spotlights`, or `snapchat-get-profile-stories` then `snapchat-get-story-snaps` (pass the story's `created_at` and `ended_at`). Claim the Spotlight or Snap `id`, never a story id.
- **Ad Code**, for a 403 or a creator's Snap: in the Snapchat app, Profile Manager, the Snap, Generate Ad Code. Also needs the advertiser's own `profile_id`, not the creator's.
- **Reuse:** `snapchat-get-creatives` with `review_status: "APPROVED"`, or `snapchat-get-media`. Check type, destination and language with `snapchat-get-creative-details`. Creatives can't be edited: make a new one from the same media.
- **New file:** public direct address of the file, not a preview page. 9:16, 1080x1920; MP4 or MOV, 3 to 180 seconds, up to 1 GB; PNG or JPG.

Headline: required, at most 34 characters. Brand name: at most 32, optional with a profile. Offer 3 to 5 options using only the user's claims. `WEB_VIEW` needs the full destination address with secure scheme.

## 5. Public Profile and pixel

**Profile:** call `snapchat-get-public-profiles` with the connected account's `organization_id`, or you also get other clients' profiles. Match by name and confirm doubts. With none, warn and use a brand name.

**Pixel** (website goals): call `snapchat-get-pixels`. If several, ask (quick path: see table). Before any `PIXEL_*` goal, call `snapchat-get-pixel-eligibility` with `pixel_id` and `optimization_goal`. Use the `SWIPE_28DAY_VIEW_1DAY` record: the squad tool can't set a window.

- `ELIGIBLE`: use it. `ELIGIBLE_WARNING`: usable, warn about slow learning.
- `INELIGIBLE`: never use it (E3017). Step down in order:
  - Sales: `PIXEL_PURCHASE`, `PIXEL_ADD_TO_CART`, `PIXEL_PAGE_VIEW`, `LANDING_PAGE_VIEW`, `SWIPES`
  - Leads: `PIXEL_SIGNUP`, `PIXEL_PAGE_VIEW`, `LANDING_PAGE_VIEW`, `SWIPES`

The last two need no check (`LANDING_PAGE_VIEW` needs a pixel) but are really traffic: say so and offer `TRAFFIC`. On the detailed path the user picks the fallback; on the quick path put it in the warnings. Explain with `ineligible_properties`. Warn if `event_quality_score_snapshot` is under 5. Pass `pixel_id` even with `SWIPES`.

## 6. Budget and schedule

- Minimums: 5,000,000 micro a day per squad, 20,000,000 for a campaign cap, higher in some currencies.
- Guideline: 5 times expected cost per result, and 20 to 30 US dollars' worth, per squad per day. State squads x daily budget; if thin, use fewer squads.
- `AUTO_BID` by default. `LOWEST_COST_WITH_MAX_BID` (can stall delivery) and `TARGET_COST` (high volume only) need `bid_micro`.
- A lifetime budget needs `end_time`, which must be after the start.
- `start_time`: ISO 8601, converted from account timezone, "now plus 5 minutes" set at call time.

## 7. Plan and approval

Recheck types against one goal row, text limits, budgets and pixel eligibility. Show account, name (follow the account's pattern), objective, goal; squad table (name, language, targeting, daily budget); creatives, copy, call to action, destination; profile, pixel, eligibility; bid, schedule, caps, total daily spend; creative and ad counts; warnings; "Everything will be created paused".

Ask: create it paused, change something, or cancel. After changes, show the plan again. A new goal or pixel needs a new eligibility check.

## 8. Build

1. `snapchat-create-campaign`.
2. `snapchat-upload-media` or `snapchat-claim-snap`, then check `snapchat-get-media` every 5 to 10 seconds until `READY` (no id filter: follow `cursor`). After 5 minutes, stop and report. Don't upload again without asking.
3. `snapchat-create-creative`, one per asset and language, same media id. Skip reused ones.
4. `snapchat-create-ad-squad`.
5. `snapchat-create-ad`, only pairing matching languages.
6. `snapchat-get-ad-preview` per `creative_id`: share `preview_url` (no login, about 90 days).
7. Read back with `snapchat-get-campaign-details`, `snapchat-get-ad-squad-details`, `snapchat-get-ad-details`. Confirm `PAUSED`, targeting, budget, goal; report `review_status`.

**If a step fails,** stop. If unsure it worked, list entities before repeating a create. Fix clear parameter errors and retry once; a budget or goal change needs a yes first. Report what exists with ids, what's missing and the error. Resume from the failed step; never recreate what exists. Pause anything not paused with `snapchat-update-entity-status`. The tools can't delete or archive: the user deletes leftovers in Snapchat Ads Manager.

## 9. Activation

Summarize what was built, that it's paused, and any downgrade. Ask the user to check previews and the destination page.

Activate only when asked after that. First state total daily spend and check the end date. Call `snapchat-update-entity-status` with `ACTIVE` for `entity_type` `ad`, then `ad_squad`, then `campaign` last (starts delivery). Leave disapproved ads paused. Read statuses back. Offer regular updates (schedule-report).
