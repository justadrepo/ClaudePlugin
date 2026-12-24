# Dashboard data per platform

Use the sections in scope. All calls are read only. Dates are `YYYY-MM-DD`.

## Meta

Account, currency, timezone: `facebook-get-ad-accounts-list`. Ask if it's unclear which account.

`facebook-get-insights`: `objectID` (campaign, ad set, ad, or account id with `act_`), `time_range` (`since, until`), `level` (`account, campaign, adset, ad`), `breakdowns, action_attribution_windows, limit, after`.

- No `fields`, date preset or time increment. For child rows, pass the parent id and child `level`. Page with `pagination.next_cursor`.
- `spend, cpc, cpm` are whole currency units; `ctr` is a percentage. `clicks, ctr, cpc` count all clicks; site clicks are `link_click`. Label which.
- Frequency is impressions ÷ reach, single rows only.
- `actions, action_values, cost_per_action_type, purchase_roas` are lists by type. Use one purchase type, usually `omni_purchase`; never add `purchase` or `offsite_conversion.fb_pixel_purchase`. Leads use `lead`. No cost for it means no results: show a dash.
- Breakdowns: `["age","gender"]`, `["country"]`, `["region"]`, `["dma"]`, `["publisher_platform","platform_position"]`, `["impression_device"]`, `["hourly_stats_aggregated_by_advertiser_time_zone"]`. Region, DMA and hourly rows often lack website conversions: show delivery only and say why.
- Daily: one insights call per day (several campaigns: account id with `level: "campaign"`). Over 31 days, pull weeks and skip weekday sections.
- Daily for a whole account: `facebook-get-ad-entities` with `ad_account_id`, `level: "account"`, `time_increment: "1"`, `time_range`, `fields` (`spend`, not `amount_spent`). It can't return `actions`.
- Never use `facebook-get-ad-entities` for metrics below account level: it merges rows and loses data.
- Lists: `facebook-get-ad-campaigns`, `facebook-get-ad-sets-list` (`campaignID`), `facebook-get-ads-list` (`objectID`). Details: `facebook-get-campaign-details` (`id`), `facebook-get-ad-set-details` (`adSetID`), `facebook-get-ad-details` (`adID`).
- Audience type comes from ad set `targeting`: Interest, Custom audience or Broad. Say Lookalike or Retargeting only if the name makes it clear.
- Video ads have `video_play_actions`; 3-second plays are `video_view`.
- Funnel: `link_click, landing_page_view, add_to_cart, initiate_checkout`, then purchase or lead. An empty step before a filled one is "not firing".

## TikTok

No tool returns currency or timezone: ask once.

`tiktok-get-insights`: `data_level` (`AUCTION_CAMPAIGN, AUCTION_ADGROUP, AUCTION_AD`), `start_date, end_date`, `report_type` (`BASIC, AUDIENCE`), `dimensions, metrics`, `filtering` (`campaign_ids, adgroup_ids, ad_ids`), `page`, `page_size` (1000; check `page_info.total_page`).

- Always pass `metrics` and the matching id dimension: `campaign_id`, `adgroup_id` or `ad_id`.
- `BASIC` adds `stat_time_day` (about 30 days per call) or `stat_time_hour` (one day per call).
- `AUDIENCE` adds `age, gender` (two calls if refused), `country_code`, `province_id`, `platform` or `placement` (try once). If metrics are refused, drop reach, video and purchase value.
- Metrics: `spend, impressions, clicks, ctr, cpc, cpm, conversion, cost_per_conversion, conversion_rate, result, cost_per_result, total_purchase_value, complete_payment_roas, video_play_actions`; `reach, frequency` only without a time dimension.
- `spend` is whole currency units; `ctr` is a percentage. Account totals: sum campaigns, omit reach and frequency.
- Names and `ad_format`: `tiktok-get-campaigns`, `tiktok-get-adgroups`, `tiktok-get-ads`.
- Funnel: impressions, clicks, conversions.

## Google Ads

Account: `google_ads_get_customer_profile`. A manager account has no campaign data.

`google_ads_query` takes one GAQL `query`. Always filter `segments.date BETWEEN 'SINCE' AND 'UNTIL'`, plus `campaign.id IN (IDS)` if narrower. Results are camelCase, such as `metrics.costMicros`.

Metrics, each prefixed `metrics.`: `cost_micros, impressions, clicks, ctr, average_cpc, conversions, conversions_value, cost_per_conversion`.

| From | Select with metrics |
| --- | --- |
| `customer` | Nothing else, for account totals |
| `campaign` | `campaign.id, campaign.name, campaign.status`, or one of `segments.date, segments.device, segments.ad_network_type, segments.day_of_week, segments.hour` |
| `age_range_view` | `ad_group_criterion.age_range.type` |
| `gender_view` | `ad_group_criterion.gender.type` |
| `geographic_view` | `geographic_view.country_criterion_id`, `segments.geo_target_region` or `segments.geo_target_city` |
| `ad_group` | `ad_group.id, ad_group.name` |
| `ad_group_ad` | `ad_group_ad.ad.id, ad_group_ad.ad.name, ad_group_ad.ad.type` |

- `cost_micros, average_cpc, average_cpm, cost_per_conversion` are micros: divide by 1,000,000. `conversions_value` isn't. `ctr` is a fraction: multiply by 100. ROAS is value ÷ cost.
- Rows repeat per campaign or ad group: sum, then recompute ratios.
- No dependable reach or frequency. Age and gender can't be crossed.
- Query `segments.conversion_action_name` from `campaign` with conversions and value only, never cost, clicks or impressions.
- Resolve places with `geo_target_constant.id, geo_target_constant.name` from `geo_target_constant`.
- Performance Max has no ad groups and little demographic data: skip and say so. Show `UNDETERMINED` as Unknown.

## Snapchat

Account: `snapchat-get-organizations` with `with_ad_accounts: true`; match `ad_account_id`.

`snapchat-get-insights`: `level` (`campaign, adsquad, ad`), `entity_id, start_time, end_time`, `granularity` (`TOTAL, DAY, HOUR, LIFETIME`), `breakdown, metrics, swipe_up_attribution_window, view_attribution_window, limit, cursor`.

- Always pass `metrics`: `impressions, spend, swipes, conversion_purchases, conversion_purchases_value`, or the goal's `conversion_sign_ups, conversion_add_carts, conversion_page_views, conversion_app_installs`.
- Without `entity_id` you get every entity at that level, or account-wide rows with `breakdown`. Within one campaign, keep only ids from `snapchat-get-ad-squads` or `snapchat-get-ads`.
- Times are ISO 8601 midnights in the account's timezone; `end_time` is exclusive. `LIFETIME` takes none.
- Breakdowns: `age,gender`, `country`, `region`, `dma`, `make`, `model`, `lifestyle_category` (shares overlap). No placement.
- `spend` and purchase value are micros: divide by 1,000,000. Calculate ratios from parts. Call swipes "Swipe-ups".
- Names: `snapchat-get-campaigns` and the tools above. Ad `type` is the format.
- Attribution defaults to `28_DAY` swipe and `1_DAY` view, longer than Meta's 7 and 1. Say so in the notes.
