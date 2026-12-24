# Pulling dashboard data per platform

Read the section for each platform in scope before the first insights call. Everything here is read only. Replace placeholders in angle brackets.

## Meta

### Main tool: `facebook-get-insights`

Parameters: `objectID` (campaign, ad set or ad id, or the account id with its `act_` prefix), `time_range` with `since` and `until` (required, `YYYY-MM-DD`), `level`, `breakdowns` (array), `action_attribution_windows`, `action_report_time`, `limit` (default 100), `after`.

- The field list is fixed. There is no `fields` parameter, no date preset and no time increment.
- Use `account`, `campaign`, `adset` or `ad` for `level`. Without it you get the total for the object.
- Entity rows: pass the parent as `objectID` and the child as `level`. A campaign id with `level: "adset"` gives one row per ad set with ids and names. The account id with `level: "campaign"` gives every campaign that delivered.
- For lifetime, use the campaign's start date from `facebook-get-campaign-details` as `since` and yesterday as `until`.
- Follow `pagination.next_cursor` with `after` while `has_next` is true.

Reading the result:

- Numbers arrive as strings. `spend`, `cpc` and `cpm` are in whole currency units, and `ctr` is already a percentage.
- `ctr`, `cpc` and `clicks` count all clicks. For link clicks use the `link_click` action and `cost_per_inline_link_click`, and label which one you show.
- Frequency isn't returned. Calculate impressions ÷ reach for a single row. Don't add reach across rows.
- `actions`, `action_values` and `cost_per_action_type` are lists by `action_type`. The same purchase can appear as `purchase`, `omni_purchase` and `offsite_conversion.fb_pixel_purchase`. Pick one type, usually `omni_purchase` when present, and use it everywhere. Never add them together. Leads normally use `lead`.
- `purchase_roas` is a list too; take the value for the same purchase type.
- 3-second video plays are the `video_view` action. Quartiles are `video_p25_watched_actions` to `video_p100_watched_actions`.
- If a cost for the chosen action isn't in the response, there were no results. Show "—".

### Breakdowns

| Section | `breakdowns` |
| --- | --- |
| Age and gender | `["age","gender"]` |
| Country | `["country"]` |
| Region | `["region"]`, or `["dma"]` for US metro areas |
| Placement | `["publisher_platform","platform_position"]` |
| Device | `["impression_device"]` or `["device_platform"]` |
| Hour of day | `["hourly_stats_aggregated_by_advertiser_time_zone"]` |

- There is no day-of-week or date breakdown. Build day of week from the daily series.
- Region, DMA and hourly rows often come back without website conversions. If results are missing there while the totals have them, show delivery metrics only and say why. It doesn't mean zero sales.
- Reach isn't meaningful in hourly rows.

### Daily series

- **One campaign, ad set or ad, or several campaigns:** call `facebook-get-insights` once per day with `since` and `until` set to the same date. For several campaigns, use the account id with `level: "campaign"`, so one call per day covers them all.
- **Whole account:** `facebook-get-ad-entities` with `ad_account_id`, `level: "account"`, `time_increment: "1"`, `time_range`, and `fields` such as `["spend","impressions","reach","frequency","clicks","ctr","cpc","cpm","purchase_roas","cost_per_action_type"]` returns a row per day in one call. It can't return `actions`, so use the per-day calls when the trend needs results.
- Windows over 31 days for a single campaign: pull weekly ranges for the trend, and leave out the weekend split and day of week unless the user wants the extra calls.
- Pull daily data for the comparison window only when it's cheap (whole account, or 14 days or fewer). Otherwise compare totals.

Don't use `facebook-get-ad-entities` for daily or breakdown rows at campaign, ad set or ad level. It merges rows by entity id, so all but one row per entity is lost, and it can return entities with no metrics. Its `filtering` doesn't narrow the metrics either. Use `spend` in `fields`, not `amount_spent`.

### Lists and extras

- Campaigns: `facebook-get-ad-campaigns` with `limit`, `after` and `filter` (`status`, `objective`). It has no spend, so pair it with an insights call at `level: "campaign"`.
- Ad sets: `facebook-get-ad-sets-list` with `campaignID`. Ads: `facebook-get-ads-list` with `objectID`.
- Verify an id with `facebook-get-campaign-details` (`id`), `facebook-get-ad-set-details` (`adSetID`) or `facebook-get-ad-details` (`adID`).
- **Audience type:** read `targeting` on each ad set. Interests or behaviors are Interest. Custom audiences are Custom audience, and only call one Lookalike or Retargeting when its name in the targeting makes that clear, because no tool returns the audience's type. Neither is Broad. Group the ad set insights by that label.
- **Creative format:** an ad with `video_play_actions` is video, the rest are image or carousel. Label them "Video" and "Image or carousel".
- **Funnel:** impressions, `link_click`, `landing_page_view`, `add_to_cart`, `initiate_checkout`, purchase, or `lead` for lead campaigns. A step with no events while later steps have some is a tracking gap: show it as "not firing".

## TikTok

### Main tool: `tiktok-get-insights`

Parameters: `data_level` (required: `AUCTION_CAMPAIGN`, `AUCTION_ADGROUP` or `AUCTION_AD`, and `RESERVATION_` versions), `start_date` and `end_date` (required, `YYYY-MM-DD`), `report_type` (`BASIC` by default, `AUDIENCE` for demographics), `dimensions`, `metrics`, `filtering` (`campaign_ids`, `adgroup_ids`, `ad_ids`), `order_field`, `order_type`, `page`, `page_size` (up to 1000).

- Always include the id dimension that matches `data_level`: `campaign_id`, `adgroup_id` or `ad_id`.
- Always pass `metrics`. The default leaves out results, purchase value and video.
- Set `page_size` to 1000 and check `page_info.total_page`.
- There is no account level. For account totals, sum the campaign rows and recompute ratios. Reach can't be summed, so leave reach and frequency out of account totals.
- Rows have ids, not names. Get names from `tiktok-get-campaigns`, `tiktok-get-adgroups` and `tiktok-get-ads`.

| Need | Call |
| --- | --- |
| Totals | `BASIC`, `dimensions: ["campaign_id"]` |
| Daily | `BASIC`, `["campaign_id","stat_time_day"]` |
| Hourly | `BASIC`, `["campaign_id","stat_time_hour"]`, one day per call |
| Ad groups in a campaign | `AUCTION_ADGROUP`, `["adgroup_id"]`, filter by `campaign_ids` |
| Ads | `AUCTION_AD`, `["ad_id"]` |
| Age and gender | `AUDIENCE`, `["campaign_id","age","gender"]`; if refused, two calls |
| Country, province | `AUDIENCE`, `["campaign_id","country_code"]` or `["campaign_id","province_id"]` |
| Operating system | `AUDIENCE`, `["campaign_id","platform"]` |
| Placement | `AUDIENCE`, `["campaign_id","placement"]`. Not in the tool's documented list, so try once and skip it if refused |

Metrics to ask for:

- Core: `spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, `conversion`, `cost_per_conversion`, `conversion_rate`, `result`, `cost_per_result`. Add `reach` and `frequency` in `BASIC` reports without a time dimension.
- Sales: `total_purchase_value`, `complete_payment_roas`, `value_per_complete_payment`
- Video: `video_play_actions`, `video_watched_2s`, `video_watched_6s`, `video_views_p25` to `video_views_p100`

Quirks:

- TikTok limits the dates per call: about 30 days with `stat_time_day` and one day with `stat_time_hour`. Split longer ranges and join them. Keep an hourly section to windows of 14 days or fewer.
- Demographic reports accept fewer metrics. If one is refused, drop reach, video and purchase value first.
- `spend` is in whole currency units and `ctr` is a percentage. No tool returns the account's currency or timezone, so ask the user.
- Age values look like `AGE_25_34`. Show "25–34", and `AGE_55_100` as "55+". `province_id` is an id; leave the section out if you can't name the provinces (`tiktok-get-regions` may help).
- Creative format comes from `ad_format` in `tiktok-get-ads`.
- Funnel: impressions, clicks, conversions. The tool doesn't list landing page or cart steps.

## Google Ads

### Main tool: `google_ads_query`

One parameter, `query`, in GAQL. Results come back flattened with camelCase keys, for example `metrics.costMicros` and `segments.dayOfWeek`. Deeper objects stay nested.

- `cost_micros`, `average_cpc`, `average_cpm` and `cost_per_conversion` are in micros. Divide by 1,000,000. `conversions_value` isn't.
- `ctr` is a fraction. Multiply by 100.
- ROAS = `conversions_value` ÷ cost.
- Conversions can be fractional. Show 1 decimal when they are.
- There is no dependable reach or frequency. Leave them out.
- Always set the dates: `WHERE segments.date BETWEEN '<since>' AND '<until>'`.

In the queries below, `<METRICS>` stands for `metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.ctr, metrics.average_cpc, metrics.conversions, metrics.conversions_value, metrics.cost_per_conversion`, and `<WHERE>` for the date condition, plus `AND campaign.id = <id>` or `AND campaign.id IN (<ids>)` when the scope is narrower than the account.

| Need | Query |
| --- | --- |
| Campaign rows and totals | `SELECT campaign.id, campaign.name, campaign.status, campaign.advertising_channel_type, <METRICS> FROM campaign WHERE <WHERE> AND metrics.cost_micros > 0 ORDER BY metrics.cost_micros DESC` |
| Account totals | `SELECT <METRICS> FROM customer WHERE <WHERE>` |
| Daily | `SELECT segments.date, <METRICS> FROM campaign WHERE <WHERE> ORDER BY segments.date` |
| Device | `SELECT segments.device, <METRICS> FROM campaign WHERE <WHERE>` |
| Network | `SELECT segments.ad_network_type, <METRICS> FROM campaign WHERE <WHERE>` |
| Day and hour | `SELECT segments.day_of_week, segments.hour, <METRICS> FROM campaign WHERE <WHERE>` |
| Age | `SELECT ad_group_criterion.age_range.type, <METRICS> FROM age_range_view WHERE <WHERE>` |
| Gender | `SELECT ad_group_criterion.gender.type, <METRICS> FROM gender_view WHERE <WHERE>` |
| Country | `SELECT geographic_view.country_criterion_id, <METRICS> FROM geographic_view WHERE <WHERE>` |
| Region or city | `SELECT segments.geo_target_region, <METRICS> FROM geographic_view WHERE <WHERE>` (or `segments.geo_target_city`) |
| Ad groups | `SELECT ad_group.id, ad_group.name, ad_group.status, <METRICS> FROM ad_group WHERE <WHERE>` |
| Ads | `SELECT ad_group_ad.ad.id, ad_group_ad.ad.name, ad_group_ad.ad.type, ad_group_ad.status, ad_group.name, <METRICS> FROM ad_group_ad WHERE <WHERE>` |
| Conversion actions | `SELECT segments.conversion_action_name, metrics.conversions, metrics.conversions_value FROM campaign WHERE <WHERE>` |

Quirks:

- Most of these return several rows per value, one per campaign or ad group. Add them up, then recompute ratios from the sums.
- Age and gender can't be crossed. Show two charts.
- Country and region come back as ids or resource names. Resolve them with `SELECT geo_target_constant.id, geo_target_constant.name, geo_target_constant.country_code FROM geo_target_constant WHERE geo_target_constant.id IN (<ids>)`.
- Conversion action names can't be combined with cost, clicks or impressions. Run that query on its own.
- Performance Max has no ad groups or keywords and little demographic data. Leave those sections out and say so.
- Responsive search ads often have no name. Label them with the ad group name and the last digits of the ad id.
- `UNDETERMINED` age or gender is a real group. Show it as "Unknown".

## Snapchat

### Main tool: `snapchat-get-insights`

Parameters: `level` (required: `campaign`, `adsquad` or `ad`), `entity_id`, `start_time`, `end_time`, `granularity` (`TOTAL`, `DAY`, `HOUR`, `LIFETIME`), `breakdown`, `metrics`, `swipe_up_attribution_window` (default `28_DAY`), `view_attribution_window` (default `1_DAY`), `limit`, `cursor`.

- Always pass `metrics`. The default is only impressions, spend and swipes. Ask for `impressions`, `spend`, `swipes`, `conversion_purchases`, `conversion_purchases_value`, and whichever of `conversion_sign_ups`, `conversion_add_carts`, `conversion_page_views`, `conversion_view_content` or `conversion_app_installs` fits the goal.
- With `entity_id`, you get that entity. Without it and without `breakdown`, you get every entity at that `level` in the account. Without it but with `breakdown`, you get account-wide rows for that dimension.
- For ad squads inside one campaign, query `level: "adsquad"` without `entity_id` and keep the ids returned by `snapchat-get-ad-squads` for that `campaign_id`. Do the same for ads with `snapchat-get-ads` and `ad_squad_id`.
- `LIFETIME` must not have start or end times. The others need both.
- Pass times as ISO 8601 at midnight in the account's timezone, for example `2026-05-03T00:00:00+03:00`. Treat `end_time` as exclusive: use midnight after the last day. Check that the returned range matches.
- If a long range is refused for `DAY` or `HOUR`, split it.

| Section | Setting |
| --- | --- |
| Age and gender | `breakdown: "age,gender"` |
| Country, region, metro | `country`, `region`, `dma` |
| Device | `make` or `model` |
| Interests | `lifestyle_category` (people can be in several, so shares don't add up to 100%) |
| Daily | `granularity: "DAY"` |
| Hour of day | `granularity: "HOUR"`, then add up by hour in the account's timezone |

There is no placement or operating system breakdown.

Reading the result:

- `spend` and purchase value are in micros. Divide by 1,000,000 and check that the result is plausible against the budget.
- Swipes are Snapchat's clicks. Label them "Swipe-ups". Swipe rate = swipes ÷ impressions. CPM, cost per swipe, cost per result and ROAS are calculated from the parts.
- Results are nested by entity and time under `total_stats`, `timeseries_stats` or `lifetime_stats`.
- Names come from `snapchat-get-campaigns`, `snapchat-get-ad-squads` and `snapchat-get-ads`. The ad's `type` serves as the creative format.
- Funnel: impressions, swipes, page views, add to cart, purchases. Show only steps with a metric.
- Attribution defaults to 28 days after a swipe and 1 day after a view, longer than Meta's default of 7 and 1. Say so in the data notes of a multi-platform dashboard.
