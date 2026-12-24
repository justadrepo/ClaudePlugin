# Data recipes per platform

Contents: shared rules, Meta, TikTok, Google Ads, Snapchat. Everything here is a read.

## Shared rules

- Run each recipe for the primary and the comparison window with identical settings. Search terms and tracking checks need only the primary one.
- Dates are `YYYY-MM-DD` in the account's timezone.
- Every platform uses the account linked to the selected advertiser. For another client, use `justad_switch_advertiser` first.
- Rank from insights rows, not entity lists, which include dead entities.
- CTR is a percent on Meta and TikTok (1.8), a fraction on Google (0.018), and not returned on Snapchat.
- Money is in currency units on Meta and TikTok (Meta budgets are in minor units), and in micros on Google and Snapchat (divide by 1,000,000, Snapchat purchase value included).

## Meta

**Account.** `facebook-get-ad-accounts-list` returns id, name, currency, `timezone_name` and `account_status` (1 is active) for every account the login can see. To find the linked one, take a campaign from `facebook-get-ad-campaigns` and read `account_id` from `facebook-get-ad-sets-list`. A disabled account can still be audited.

**Main tool: `facebook-get-insights`**

```
objectID:   act_<account id> | <campaign id> | <ad set id> | <ad id>
level:      account | campaign | adset | ad
time_range: { since, until }     required, no date presets
breakdowns: [ ... ]              optional
limit:      default 100, page with after = next_cursor
```

- For `level` use `adset` and `account`, not the `ad_set` and `ad_account` in the tool description: the value goes to Meta unchanged.
- Fields are fixed: spend, impressions, reach, clicks, ctr, cpc, cpm, actions, action_values, cost_per_action_type, purchase_roas, video quartiles, names and ids.
- Derive the rest: frequency = impressions ÷ reach. Link CTR = `link_click` ÷ impressions (`ctr` counts all clicks). ThruPlays = spend ÷ cost_per_thruplay. Hook rate = `video_view` (3 seconds) ÷ impressions.
- Counts are in `actions[]`, revenue in `action_values[]`. Use one type per event, never the sum of overlapping ones: `omni_purchase` or else `purchase`, `omni_add_to_cart` or else `add_to_cart`, `omni_initiated_checkout` or else `initiate_checkout`, `lead`, `landing_page_view`, `link_click`, `omni_app_install` or else `mobile_app_install`, `post_engagement`.
- Leave attribution at the default (7-day click, 1-day view) and state it.

| Section | Call |
| --- | --- |
| Snapshot, Funnel | Scope object and level, no breakdown |
| Entities | Scope object, `level` one step down. One row per entity |
| Demographics | `["age","gender"]` |
| Placement | `["publisher_platform","platform_position"]` (position is not valid alone) |
| Geography | `["country"]` |
| Device | `["impression_device"]`. If rejected, add `publisher_platform` and sum by device |
| Hours | `["hourly_stats_aggregated_by_advertiser_time_zone"]`. Ignore reach. No weekday breakdown exists, so no day by hour grid |
| Format | `level: ad`, joined with the creative read below |

If a breakdown returns spend but no conversions, judge it on CPC and link CTR, and say so.

**Daily series.** The insights tool has no daily option.

- Whole account: `facebook-get-ad-entities` with `ad_account_id`, `level: "account"`, `time_range`, `time_increment: "1"`, `fields: ["spend","impressions","reach","frequency","clicks","ctr","cpm","cost_per_action_type","purchase_roas"]`. Results = spend ÷ cost per action. Revenue = spend × ROAS. Plain `actions` and `action_values` are dropped here without an error.
- Below the account: one insights call per day (`since` equal to `until`) up to 14 days. For longer windows, one call per 7-day block for Trend and one per weekend for Days (weekday = total − weekend, counts and spend only).

**Limits of `facebook-get-ad-entities`.** Do not use it for campaign, ad set or ad metrics. It merges two reads by id, so metrics can be missing, and with a breakdown or time increment only one row per entity survives. Filters do not reach the metrics. It is fine for settings:

- Learning state: `level: "adset"`, `fields: ["id","name","effective_status","daily_budget","bid_strategy","optimization_goal","learning_stage_info"]`
- Creative type: `level: "ad"`, `fields: ["id","name","creative{object_type,object_story_spec,asset_feed_spec}"]`. `child_attachments` is a carousel, `video_data` or `object_type` VIDEO is video, a single image is image, anything else is "dynamic or other". If the read fails, ads with `video_play_actions` are video and the rest "image or other".

**Audience type and language.** `facebook-get-ad-sets-list` with `campaignID` returns `targeting`, budgets and optimization goal. No tool lists custom audiences, so tell lookalike from retargeting by the audience names inside `targeting`, or ask. Languages are in `targeting.locales`.

**Tracking and delivery check**

1. `facebook-get-errors` with `entity_ids` (campaigns, or the account to cover its children). It lists blocking issues and recommendations only. Rejected ads show in `ad_review_feedback` from `facebook-get-ads-list`.
2. `facebook-get-pixels` with `ad_account_id`. For the pixel in the ad sets' `promoted_object`, call `facebook-get-dataset-stats` (`dataset_id`, last 28 days at most, Unix timestamps) and `facebook-get-dataset-quality`.
3. Flag no volume on the main event while clicks arrive, a drop on the day results fell, no server events (`event_source: "SERVER_ONLY"`), or Event Match Quality under about 6 (rule of thumb).

## TikTok

**Account and structure.** No tool returns the account's currency or timezone, so ask the user once. `tiktok-get-campaigns` (objective, budget), `tiktok-get-adgroups` (`campaign_id`; targeting, placements, dayparting), `tiktok-get-ads` (`campaign_id` or `adgroup_id`; `ad_format`, `tiktok_item_id`).

**Main tool: `tiktok-get-insights`**

```
report_type: BASIC | AUDIENCE
data_level:  AUCTION_CAMPAIGN | AUCTION_ADGROUP | AUCTION_AD
dimensions:  [ entity id, breakdown ]
metrics:     [ ... ]
start_date, end_date
filtering:   { campaign_ids | adgroup_ids | ad_ids: [ ... ] }     ids only
order_field: "spend", order_type: "DESC", page_size: 1000
```

- No account level: add up campaign rows and recompute ratios. Reach and frequency cannot be added, so report them per campaign.
- Base metrics: `spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, `reach`, `frequency`, `conversion`, `cost_per_conversion`, `conversion_rate`. `conversion` follows each ad group's optimization event, so never add it across goals.
- Sales: `complete_payment_roas`, `total_purchase_value`. Video: `video_play_actions`, `video_watched_2s`, `video_views_p25` to `video_views_p100`. Hook rate = `video_watched_2s` ÷ `video_play_actions`.
- Funnel steps (`total_landing_page_view`, `web_event_add_to_cart`, `initiate_checkout`, `complete_payment`) are not in the tool's description. Request them separately, so a rejected name does not lose the main read.

| Section | Report | Dimensions |
| --- | --- | --- |
| Snapshot, Entities | BASIC | `campaign_id`, `adgroup_id` or `ad_id`, matching `data_level` |
| Trend, Days, Frequency | BASIC | id + `stat_time_day` (split windows over 30 days) |
| Hours | BASIC | id + `stat_time_hour`, one day per call, last 7 days |
| Demographics | AUDIENCE | id + `gender` + `age` |
| Geography, Language | AUDIENCE | id + `country_code`, id + `language` |
| Device | AUDIENCE | id + `platform` (iOS or Android only) |
| Placement | AUDIENCE | id + `placement`. Not in the tool's description, so skip if rejected |

Leave reach, frequency and video metrics out of AUDIENCE reports.

**Format.** `ad_format` SINGLE_VIDEO, SINGLE_IMAGE or a carousel value. A `tiktok_item_id` marks a Spark Ad: compare Spark with the rest.

**Tracking and delivery.** `tiktok-get-pixels` lists pixels, not event quality: compare conversions with clicks, and point to TikTok Events Manager. `secondary_status` on campaigns, ad groups and ads shows review, budget and delivery problems.

## Google Ads

**Account.** `google_ads_get_customer_profile` returns currency, time zone and `customer.manager`. A manager account has no metrics of its own: ask the user to link the client account in the JustAd app.

**Main tool: `google_ads_query`** with one GAQL `query` per call. Row keys are camelCase (`metrics.costMicros`) and some numbers are strings.

- No `OR`, functions, joins or parentheses for grouping. Segments in `WHERE` must be in `SELECT`, except `segments.date`.
- Revenue is `metrics.conversions_value` (with the s), cost is `metrics.cost_micros`, CPA is `metrics.cost_per_conversion`. If a field is rejected, fix it once, then drop it.
- To narrow the scope, query `campaign` or lower and add `AND campaign.id IN (<ids>)` or `AND ad_group.id = <id>` before any `ORDER BY`.

Shorthand to expand:

- `<M>`: `metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.conversions, metrics.conversions_value`
- `<D>`: `segments.date BETWEEN '<since>' AND '<until>'`
- `<TOP>`: `AND metrics.impressions > 0 ORDER BY metrics.cost_micros DESC LIMIT 500`

Simple breakdowns follow `SELECT <field>, <M> FROM <resource> WHERE <D>`. "Scope" is `customer` for the account, else `campaign`:

| Section | Field | Resource |
| --- | --- | --- |
| Trend, Days | `segments.date, segments.day_of_week` | Scope |
| Hours, day by hour | `segments.day_of_week, segments.hour` | Scope |
| Device | `segments.device` | Scope |
| Placement, network | `segments.ad_network_type` | Scope |
| Placement, sites and apps | `group_placement_view.display_name, group_placement_view.placement_type` | `group_placement_view` + `<TOP>` |
| Age | `ad_group_criterion.age_range.type` | `age_range_view` |
| Gender | `ad_group_criterion.gender.type` | `gender_view` |
| Geography | `geographic_view.country_criterion_id` | `geographic_view` |
| Entities, ad groups | `ad_group.id, ad_group.name, campaign.name` | `ad_group` + `<TOP>` |
| Entities, Performance Max | `asset_group.id, asset_group.name, asset_group.ad_strength` | `asset_group` |

```sql
-- Country names
SELECT geo_target_constant.id, geo_target_constant.name FROM geo_target_constant
WHERE geo_target_constant.id IN (<ids>)

-- Campaigns: Snapshot, Entities, impression share, bid strategy
SELECT campaign.id, campaign.name, campaign.status, campaign.advertising_channel_type,
  campaign.bidding_strategy_type, campaign.target_cpa.target_cpa_micros,
  campaign.maximize_conversions.target_cpa_micros, campaign.target_roas.target_roas,
  campaign.maximize_conversion_value.target_roas, campaign_budget.amount_micros, <M>,
  metrics.search_impression_share, metrics.search_rank_lost_impression_share,
  metrics.search_budget_lost_impression_share
FROM campaign WHERE <D> <TOP>

-- Ads and format
SELECT ad_group_ad.ad.id, ad_group_ad.ad.name, ad_group_ad.ad.type, ad_group_ad.ad_strength,
  ad_group_ad.policy_summary.approval_status, ad_group.name, campaign.name, <M>
FROM ad_group_ad WHERE <D> <TOP>

-- Funnel (cost and clicks cannot be selected with this segment)
SELECT segments.conversion_action_name, segments.conversion_action_category,
  metrics.conversions, metrics.all_conversions FROM campaign WHERE <D>

-- Keywords
SELECT campaign.id, campaign.name, ad_group.id, ad_group.name,
  ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type,
  ad_group_criterion.status, ad_group_criterion.approval_status,
  ad_group_criterion.system_serving_status, ad_group_criterion.effective_cpc_bid_micros,
  ad_group_criterion.position_estimates.first_page_cpc_micros,
  ad_group_criterion.quality_info.quality_score,
  ad_group_criterion.quality_info.search_predicted_ctr,
  ad_group_criterion.quality_info.creative_quality_score,
  ad_group_criterion.quality_info.post_click_quality_score, <M>,
  metrics.search_impression_share, metrics.search_rank_lost_impression_share
FROM keyword_view WHERE <D> <TOP>

-- Disapproved keywords (no impressions, so the query above misses them)
SELECT campaign.name, ad_group.name, ad_group_criterion.keyword.text FROM ad_group_criterion
WHERE ad_group_criterion.type = 'KEYWORD' AND ad_group_criterion.status = 'ENABLED'
  AND campaign.status = 'ENABLED' AND ad_group_criterion.approval_status = 'DISAPPROVED'

-- Search terms
SELECT search_term_view.search_term, search_term_view.status, segments.keyword.info.text,
  segments.search_term_match_type, campaign.id, campaign.name, ad_group.id, ad_group.name, <M>
FROM search_term_view WHERE <D> <TOP>

-- Existing negatives, four queries: campaign, ad group, shared lists, list attachments
SELECT campaign.id, campaign_criterion.keyword.text, campaign_criterion.keyword.match_type
FROM campaign_criterion WHERE campaign_criterion.negative = TRUE AND campaign_criterion.type = 'KEYWORD'

SELECT ad_group.id, ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type
FROM ad_group_criterion WHERE ad_group_criterion.negative = TRUE AND ad_group_criterion.type = 'KEYWORD'

SELECT shared_set.id, shared_criterion.keyword.text, shared_criterion.keyword.match_type
FROM shared_criterion WHERE shared_set.type = 'NEGATIVE_KEYWORDS'

SELECT campaign.id, shared_set.id FROM campaign_shared_set WHERE shared_set.type = 'NEGATIVE_KEYWORDS'

-- Tracking: which conversion actions count
SELECT conversion_action.name, conversion_action.category, conversion_action.status,
  conversion_action.primary_for_goal FROM conversion_action

-- Recent edits, for week over week (last 30 days only, LIMIT required)
SELECT change_event.change_date_time, change_event.change_resource_type,
  change_event.resource_change_operation, change_event.changed_fields, campaign.name
FROM change_event WHERE change_event.change_date_time >= '<since>'
  AND change_event.change_date_time <= '<until>'
ORDER BY change_event.change_date_time DESC LIMIT 200
```

- Budget-lost impression share exists on campaigns, not on `keyword_view`. Shares are fractions with capped ends: 0.0999 means under 10%, 0.9001 over 90%.
- Quality components: `search_predicted_ctr` is expected CTR, `creative_quality_score` ad relevance, `post_click_quality_score` landing page experience.
- `system_serving_status` is ELIGIBLE or RARELY_SERVED. A keyword is below first-page bid when its effective bid is under the first-page estimate (manual bidding only).
- Format from ad type: RESPONSIVE_SEARCH_AD is Search, RESPONSIVE_DISPLAY_AD and IMAGE_AD Display, names starting with DEMAND_GEN Demand Gen, other names containing VIDEO Video.
- No age by gender cross. Skip Frequency.
- Tracking flags: no enabled primary conversion action for the goal, page views counted as primary, two primary actions counting the same sale, disapproved ads or keywords.

## Snapchat

**Account and structure.** `snapchat-get-campaigns` gives the linked `ad_account_id`. `snapchat-get-organizations` with `with_ad_accounts: true` gives its currency and timezone. Then `snapchat-get-ad-squads` (`campaign_id`) and `snapchat-get-ads` (`ad_squad_id`).

**Main tool: `snapchat-get-insights`**

```
level:       campaign | adsquad | ad
entity_id:   omit to get every entity at that level in the account
granularity: TOTAL | DAY | HOUR | LIFETIME
start_time, end_time: required, but left out for LIFETIME
breakdown:   country | region | dma | gender | age | "age,gender" | lifestyle_category | make | model
metrics:     ["impressions","spend","swipes","conversion_purchases","conversion_purchases_value"]
```

- No account level: omit `entity_id` at `level: campaign` and add up. For the ad squads of one campaign, fetch `level: adsquad` and keep the ids from `snapchat-get-ad-squads`.
- Send midnight in the account's timezone with its offset. `end_time` is exclusive: use the midnight after the last day. Keep DAY requests to 31 days and HOUR to 7.
- Swipes are the clicks. Swipe rate = swipes ÷ impressions.
- Events: `conversion_page_views`, `conversion_add_carts`, `conversion_purchases`, `conversion_sign_ups` (leads), `conversion_app_installs`.
- `uniques`, `frequency`, `video_views` and `quartile_1` to `quartile_3` are not in the tool's description. Request them separately and skip what is rejected.
- Default attribution is 28-day swipe and 1-day view, longer than Meta's. State it, or set `swipe_up_attribution_window: "7_DAY"` for a closer comparison.

| Section | Call |
| --- | --- |
| Snapshot, Funnel, Entities | TOTAL, scope entity, or one level down for Entities |
| Trend, Days | DAY |
| Hours | HOUR |
| Demographics, Geography, Device | `breakdown` `"age,gender"`, `"country"`, `"make"` (phone make only), per campaign |
| Placement | No breakdown exists. Say so, and compare ad squads with different `placement` settings if there are any |

**Format.** `snapchat-get-ads` gives `creative_id`, `snapchat-get-creatives` gives `top_snap_media_id`, `snapchat-get-media` gives VIDEO or IMAGE.

**Tracking and delivery.** `snapchat-get-pixels`, then `snapchat-get-pixel-eligibility` for the goal in use: INELIGIBLE or ELIGIBLE_WARNING means thin or weak events. Check `review_status` on ads and `delivery_status` on campaigns.
