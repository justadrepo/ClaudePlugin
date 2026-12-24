# Data recipes

- Use identical settings for both windows, with `YYYY-MM-DD` dates in the account's timezone.
- Tools read the selected advertiser's account. For another client, use `justad_switch_advertiser` first.
- Rank from insights rows, not entity lists.
- CTR is a percent on Meta and TikTok, a fraction on Google, not returned on Snapchat.
- Money is in currency units on Meta and TikTok (Meta budgets in minor units), in micros on Google and Snapchat (divide by 1,000,000, purchase value included).

## Meta

`facebook-get-ad-accounts-list` gives currency and `timezone_name` for every account the login sees. The connected one is `account_id` in `facebook-get-ad-sets-list`.

**`facebook-get-insights`:** `objectID` (`act_<id>` or entity id), `level` (`account`, `campaign`, `adset`, `ad`, not `ad_set` or `ad_account`), `time_range` {since, until}, `breakdowns`, `limit`, `after` = `next_cursor`. Fields are fixed.

- Frequency = impressions / reach. Link CTR = `link_click` / impressions. Hook rate = `video_view` / impressions.
- Counts are in `actions`, revenue in `action_values`. Use one type per event, never a sum: `omni_purchase` or else `purchase`, `omni_add_to_cart` or else `add_to_cart`, `omni_initiated_checkout` or else `initiate_checkout`, `lead`, `landing_page_view`, `omni_app_install` or else `mobile_app_install`, `post_engagement`.
- State the default attribution (7-day click, 1-day view).
- Breakdowns: `age`, `gender`; `publisher_platform` with `platform_position` (not valid alone); `country`; `impression_device`; `hourly_stats_aggregated_by_advertiser_time_zone` (ignore reach). If one returns no conversions, judge on CPC and link CTR and say so.
- Daily below account: one call per day up to 14 days, then per 7-day block.

**`facebook-get-ad-entities`:** never use it for metrics below account level, because metrics and rows go missing. Two uses:

- Daily account series: `ad_account_id`, `level: "account"`, `time_range`, `time_increment: "1"`, `fields` such as spend, cost_per_action_type, purchase_roas. `actions` and `action_values` are dropped silently, so results = spend / cost per action and revenue = spend x ROAS.
- Settings: `learning_stage_info` at `adset`, `creative{object_type,object_story_spec,asset_feed_spec}` at `ad`.

Audience type and language come from `targeting` in `facebook-get-ad-sets-list`.

**Tracking:** `facebook-get-errors` (`entity_ids`), `ad_review_feedback` in `facebook-get-ads-list`, `facebook-get-pixels`, then `facebook-get-dataset-stats` (`dataset_id`, Unix timestamps, 28 days at most) and `facebook-get-dataset-quality`. Flag no main event while clicks arrive, no `SERVER_ONLY` events, or Event Match Quality under about 6.

## TikTok

No tool returns currency or timezone, so ask once. Structure: `tiktok-get-campaigns`, `tiktok-get-adgroups`, `tiktok-get-ads` (`ad_format`; `tiktok_item_id` marks a Spark Ad).

**`tiktok-get-insights`:** `report_type`, `data_level` (AUCTION_CAMPAIGN, AUCTION_ADGROUP, AUCTION_AD), `dimensions` [id, breakdown], `metrics`, `start_date`, `end_date`, `filtering` (`campaign_ids`, `adgroup_ids`, `ad_ids` only), `page_size`.

- No account level: add up campaigns and recompute ratios. Report reach and frequency per campaign.
- Metrics: `spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, `reach`, `frequency`, `conversion`, `cost_per_conversion`, `conversion_rate`, `complete_payment_roas`, `total_purchase_value`, `video_play_actions`, `video_watched_2s`.
- The result is `conversion`, which follows each ad group's optimization event. Never add it across goals.
- Undocumented, so request separately: `total_landing_page_view`, `web_event_add_to_cart`, `initiate_checkout`, `complete_payment`.
- BASIC: id plus `stat_time_day` (30 days per call) or `stat_time_hour` (one day per call).
- AUDIENCE: id plus `gender` and `age`, `country_code`, `language`, `platform`, or `placement` (skip if rejected). No reach, frequency or video metrics.

**Tracking:** `tiktok-get-pixels` shows no event quality. Compare conversions with clicks and read `secondary_status`.

## Google Ads

`google_ads_get_customer_profile` gives currency, time zone and `customer.manager`. A manager account has no metrics: ask the user to connect the client account.

**`google_ads_query`:** one GAQL `query` per call. Row keys are camelCase, some numbers are strings. No `OR`, functions or joins. Segments in `WHERE` must be in `SELECT`, except `segments.date`.

```sql
SELECT <fields>, metrics.cost_micros, metrics.impressions, metrics.clicks,
  metrics.conversions, metrics.conversions_value
FROM <resource> WHERE segments.date BETWEEN '<since>' AND '<until>'
ORDER BY metrics.cost_micros DESC LIMIT 500
```

The result is `metrics.conversions`. Narrow with `AND campaign.id IN (<ids>)` on `campaign` or lower.

| Resource | Fields |
| --- | --- |
| `customer`, `campaign` | `segments.date`, `segments.day_of_week`, `segments.hour`, `segments.device`, `segments.ad_network_type` |
| `campaign` | `campaign.bidding_strategy_type`, `metrics.search_impression_share`, `metrics.search_rank_lost_impression_share`, `metrics.search_budget_lost_impression_share` |
| `ad_group_ad` | `ad_group_ad.ad.id`, `ad_group_ad.ad.type`, `ad_group_ad.policy_summary.approval_status` |
| `age_range_view`, `gender_view` | `ad_group_criterion.age_range.type`, `ad_group_criterion.gender.type` |
| `geographic_view` | `geographic_view.country_criterion_id` |
| `keyword_view` | `ad_group_criterion.keyword.text`, `ad_group_criterion.keyword.match_type`, `ad_group_criterion.system_serving_status`, `ad_group_criterion.quality_info.quality_score`, rank-lost share |
| `search_term_view` | `search_term_view.search_term`, `search_term_view.status` |

Also `ad_group`, `asset_group` (Performance Max) and `group_placement_view` (sites and apps). Without cost or clicks:

- Funnel: `segments.conversion_action_name`, `metrics.conversions` from `campaign`.
- Negatives: `campaign_criterion` and `ad_group_criterion` with `negative = TRUE`, `shared_criterion`, `campaign_shared_set`.
- Disapproved keywords: `ad_group_criterion.approval_status` from `ad_group_criterion`, since `keyword_view` misses them.
- Tracking: `conversion_action.status`, `conversion_action.primary_for_goal`. Flag no enabled primary action, or two counting one sale.
- Edits: `change_event`, last 30 days, `LIMIT` required.

Budget-lost share exists only on campaigns. Shares are fractions: 0.0999 means under 10%, 0.9001 over 90%. Skip Frequency.

## Snapchat

`snapchat-get-campaigns` gives `ad_account_id`, `snapchat-get-organizations` (`with_ad_accounts: true`) currency and timezone. Then `snapchat-get-ad-squads`, `snapchat-get-ads`.

**`snapchat-get-insights`:** `level` (`campaign`, `adsquad`, `ad`), `entity_id` (omit for all), `granularity` (TOTAL, DAY up to 31 days, HOUR up to 7), `start_time`, `end_time`, `breakdown` (`country`, `"age,gender"`, `make`), `metrics`.

- No account level: add up campaigns. Times are midnight with the account's offset, `end_time` is exclusive.
- Metrics: `impressions`, `spend`, `swipes` (the clicks), `conversion_purchases`, `conversion_purchases_value`, `conversion_sign_ups` (leads), `conversion_app_installs`, `conversion_page_views`, `conversion_add_carts`. The result is the event matching the goal.
- Undocumented, so request separately: `uniques`, `frequency`, `video_views`.
- State the default attribution (28-day swipe, 1-day view).
- No placement breakdown exists. Say so.
- Format: `creative_id`, `snapchat-get-creatives` (`top_snap_media_id`), `snapchat-get-media`.

**Tracking:** `snapchat-get-pixels`, `snapchat-get-pixel-eligibility` (INELIGIBLE or ELIGIBLE_WARNING means weak events), `review_status`, `delivery_status`.
