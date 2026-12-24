# Fetching both sides

Read all pages. Recalculate rates from totals, never average them. Never add reach across rows. Use one named conversion event per side. Say if a breakdown covers clearly less than the total.

## Objectives by lens

Values of Meta and Snapchat `objective` and TikTok `objective_type`.

- Sales: OUTCOME_SALES, CONVERSIONS, PRODUCT_CATALOG_SALES, WEB_CONVERSIONS, WEB_CONVERSION, PRODUCT_SALES, CATALOG_SALES, SHOP_PURCHASES, SALES
- Leads: OUTCOME_LEADS, LEAD_GENERATION, LEADS
- App installs: APP_INSTALLS, MOBILE_APP_INSTALLS, OUTCOME_APP_PROMOTION, APP_PROMOTION, APP_INSTALL, RF_APP_INSTALL, APP_CONVERSION
- Awareness: OUTCOME_AWARENESS, BRAND_AWARENESS, REACH, RF_REACH, VIDEO_VIEWS, VIDEO_VIEW, AWARENESS_AND_ENGAGEMENT
- Traffic: OUTCOME_TRAFFIC, LINK_CLICKS, TRAFFIC
- Engagement: OUTCOME_ENGAGEMENT, POST_ENGAGEMENT, PAGE_LIKES, MESSAGES, ENGAGEMENT, RF_ENGAGEMENT

Google has none. Infer it from conversion category (PURCHASE, SUBMIT_LEAD_FORM), channel type (MULTI_CHANNEL is app) and bidding, and say so. TikTok and Snapchat web conversion campaigns may optimize for leads: check the event.

## Meta

`facebook-get-insights` for totals and breakdowns: `objectID` (`act_<id>` or campaign id), `time_range` `{ since, until }`, `level` (`account`, `campaign`, `adset`, `ad`, not the `ad_account` and `ad_set` in the tool description), `breakdowns`, `limit` (default 100), `after`.

- Breakdowns: `["age","gender"]`, `["publisher_platform","platform_position"]`, `["country"]`, `["impression_device"]`, `["hourly_stats_aggregated_by_advertiser_time_zone"]`.
- Fixed fields, no daily option. Frequency = impressions / reach. Link CTR = `link_click` / impressions (`ctr` counts all clicks).
- Purchases are in `actions`, revenue in `action_values`. Use `omni_purchase`, else `purchase`, never both. For leads use `lead`.
- Format: `level: "ad"` joined to `adcreatives` from `facebook-get-ads-list` (same `objectID`).

`facebook-get-ad-entities` for daily account data: `ad_account_id`, `level: "account"`, `time_range`, `time_increment: "1"`, `limit` at least the number of days, `fields` `spend, impressions, reach, frequency, inline_link_clicks, purchase_roas, cost_per_action_type`. It silently drops `actions` and `action_values`: purchases = spend / purchase cost, revenue = `purchase_roas` x spend. Below account level it keeps one row per id, which looks like a total, so for a campaign or objective trend call insights per week.

## TikTok

`tiktok-get-insights`: `data_level`, `report_type`, `start_date`, `end_date`, `dimensions`, `metrics`, `page_size: 1000`, `page`. No account level: add up `AUCTION_CAMPAIGN`, plus `RESERVATION_CAMPAIGN` in a second call.

- `BASIC`: `["campaign_id"]`, plus `"stat_time_day"` (30-day pieces if refused) or `"country_code"`. Format: `AUCTION_AD` with `["ad_id"]`, joined to `ad_format` in `tiktok-get-ads`.
- `AUDIENCE`: `["campaign_id","age","gender"]` or `["campaign_id","platform"]`. Always list metrics, without `reach` and `frequency`.
- Metrics: `spend, impressions, clicks, conversion, result, total_purchase_value, complete_payment_roas`.
- For certain campaigns only, add `filtering: { campaign_ids: [...] }`.
- `conversion` follows each campaign's goal, so don't mix goals in one CPA.
- Names and objectives: `tiktok-get-campaigns`. Currency: add `currency` to the metrics, or ask. Ask for the timezone.
- No account reach, frequency or placement.

## Google Ads

`google_ads_query` takes one GAQL query and returns camelCase keys. Cost is in micros: divide by 1,000,000. The `ctr` metric is a fraction.

Every query selects the metrics `cost_micros`, `impressions`, `clicks`, `conversions` and `conversions_value`, filters the date segment to the exact dates with `BETWEEN`, and adds fields by resource. Write each field in full GAQL form, with its resource, `metrics` or `segments` in front.

- `customer`: `currency_code`, or one of the segments `date`, `device`, `hour`, `ad_network_type`
- `campaign`: `id`, `name`, `advertising_channel_type`, `bidding_strategy_type`
- `age_range_view`, `gender_view`: the `type` of `age_range` or `gender` on `ad_group_criterion`
- `geographic_view`: `country_criterion_id` (names in `geo_target_constant`)
- `ad_group_ad`: the `id` and `type` of its `ad`

Rules:

- Always also query the segments `conversion_action_name` and `conversion_action_category` with the conversion metrics from `campaign`, without cost. CPA = total cost / conversions in the matching category.
- For one campaign, query `campaign` or lower and filter by campaign id.
- On views and `ad_group_ad`, keep only rows with impressions above 0.
- Performance Max is missing from ad, age and gender reports. State its spend share.
- No `OR`, functions or brackets in `WHERE`. Fix a rejected field once, then skip it. No reach or frequency.

## Snapchat

`snapchat-get-insights`: `level` `campaign`, `adsquad` or `ad`. No account level: omit `entity_id` and add up campaigns. Spend and purchase value are in micros. CTR = swipes / impressions.

- `start_time`, `end_time`: the end is exclusive, so pass midnight (account timezone) of the day after the last date and check the days returned.
- `granularity`: `TOTAL` or `DAY` (30-day pieces if refused).
- Always list `metrics`: `impressions, spend, swipes`, and `conversion_` with `purchases`, `purchases_value`, `sign_ups` (leads), `app_installs`, `page_views`, `view_content` or `add_carts`.
- Against Meta pass `swipe_up_attribution_window: 7_DAY` (default `28_DAY`) and say so.
- `breakdown`: `country`, `age`, `gender` or `age,gender`. If refused, repeat per top campaign with `entity_id` and state the spend covered.
- No placement, device, reach or frequency.
- Names and objectives: `snapchat-get-campaigns`. Format: `level: "ad"` joined to `type` in `snapchat-get-ads`.
