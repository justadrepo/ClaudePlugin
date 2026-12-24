# Fetching both sides

Read this before the first performance call. `<since>` and `<until>` are the agreed dates, the same for both accounts. If the accounts sit under two advertisers, follow the one-side-at-a-time sequence in SKILL.md.

## Units and definitions

Normalize before comparing. These differ silently between platforms.

| | Meta | TikTok | Google Ads | Snapchat |
| --- | --- | --- | --- | --- |
| Money | Account currency | Account currency | Micros, divide by 1,000,000 | Micros, divide by 1,000,000 (spend and purchase value) |
| CTR | Percent, all clicks | Percent | Fraction, multiply by 100 | Calculate: swipes ÷ impressions |
| Link clicks | `link_click` in `actions` | `clicks` | `metrics.clicks` | `swipes` |
| Purchases | One purchase type in `actions` | `conversion` or `result`, depends on the campaign goal | Conversions in the purchase category | `conversion_purchases` |
| Revenue | The same type in `action_values` | `total_purchase_value` | `metrics.conversions_value` | `conversion_purchases_value` |

- Recalculate rates from totals when you add rows: CPA = spend ÷ conversions, ROAS = value ÷ spend, CPM = spend ÷ impressions × 1,000. Never average CPAs, CTRs or ROAS across rows.
- Reach can't be added across campaigns, days or segments, because the same person is counted again. If there is no account-level figure, say it isn't available.
- Use one conversion event per side and name it in the report.
- Read all pages before ranking or adding up. Drop rows with no impressions.

## Objective mapping

For the one-objective scope and for suggesting a lens.

| Lens | Meta `objective` | TikTok `objective_type` | Snapchat `objective` or newer type | Google Ads |
| --- | --- | --- | --- | --- |
| Sales | `OUTCOME_SALES`, `CONVERSIONS`, `PRODUCT_CATALOG_SALES` | `WEB_CONVERSIONS`, `CONVERSIONS`, `PRODUCT_SALES`, `CATALOG_SALES`, `SHOP_PURCHASES` | `WEB_CONVERSION`, `CATALOG_SALES`, `SALES` | Conversion category `PURCHASE` |
| Leads | `OUTCOME_LEADS`, `LEAD_GENERATION` | `LEAD_GENERATION` | `LEAD_GENERATION`, `LEADS` | Lead categories, such as `SUBMIT_LEAD_FORM` |
| App installs | `APP_INSTALLS`, `MOBILE_APP_INSTALLS`, `OUTCOME_APP_PROMOTION` | `APP_PROMOTION`, `APP_INSTALL`, `RF_APP_INSTALL` | `APP_INSTALL`, `APP_CONVERSION`, `APP_PROMOTION` | Channel type `MULTI_CHANNEL` |
| Awareness | `OUTCOME_AWARENESS`, `BRAND_AWARENESS`, `REACH`, `VIDEO_VIEWS` | `REACH`, `RF_REACH`, `VIDEO_VIEWS` | `BRAND_AWARENESS`, `VIDEO_VIEW`, `AWARENESS_AND_ENGAGEMENT` | Video or display campaigns without conversion goals |
| Traffic | `OUTCOME_TRAFFIC`, `LINK_CLICKS` | `TRAFFIC` | `TRAFFIC` | Campaigns bidding for clicks |
| Engagement | `OUTCOME_ENGAGEMENT`, `POST_ENGAGEMENT`, `PAGE_LIKES`, `MESSAGES` | `ENGAGEMENT`, `RF_ENGAGEMENT` | `ENGAGEMENT` | No direct match |

A Google campaign has no objective field here. Infer it from the conversion categories it records and its bidding strategy, and tell the user it's inferred. A TikTok or Snapchat web conversion campaign can be optimizing for leads, so check the event before calling it sales.

## Meta

Use the `act_` id for whichever account you are reading, attached or not.

**Totals, campaigns and breakdowns:** `facebook-get-insights`

- `objectID`: `act_<id>` or a campaign id. A bare number only works for the attached account.
- `time_range`: `{ since, until }`, required.
- `level`: `account`, `campaign`, `adset` or `ad`. The tool description says `ad_account` and `ad_set`, but the value goes straight to Meta, which expects these.
- `breakdowns`: an array. `limit` defaults to 100. Page with `after`.
- Fields are fixed. `frequency` isn't returned: use impressions ÷ reach. Link CTR = `link_click` ÷ impressions. Cost per link click is `cost_per_inline_link_click`.
- There is no daily option.

| Need | Call |
| --- | --- |
| Account totals | `level: "account"` |
| Top campaigns, or filter by objective | `level: "campaign"`. Rows include `objective` and only cover campaigns that delivered |
| Age and gender | `breakdowns: ["age","gender"]` |
| Placement | `breakdowns: ["publisher_platform","platform_position"]` |
| Country | `breakdowns: ["country"]` |
| Device | `breakdowns: ["impression_device"]` |
| Hour | `breakdowns: ["hourly_stats_aggregated_by_advertiser_time_zone"]` |
| Creative format | `level: "ad"`, joined by ad id to `facebook-get-ads-list` with the same `objectID`, reading the format from `adcreatives` |

For one objective with a breakdown, use `level: "campaign"` with the breakdown and add up the campaigns that match.

**Purchases are repeated under several action types.** Use `omni_purchase` if present, otherwise `purchase`, and never add them together. The same goes for leads: use `lead`.

**Daily series:** `facebook-get-ad-entities`

- `ad_account_id`, `level: "account"`, `time_range`, `time_increment: "1"`, `limit` at least the number of days.
- `fields`: `spend`, `impressions`, `reach`, `frequency`, `inline_link_clicks`, `ctr`, `cpc`, `cpm`, `purchase_roas`, `cost_per_action_type`.
- Use `spend`, not `amount_spent`. `actions` and `action_values` are dropped without an error in this tool. Get daily purchases as spend ÷ the purchase entry in `cost_per_action_type`, and daily revenue as `purchase_roas` × spend.
- Only use `time_increment` or `breakdowns` here at account level. At campaign, ad set or ad level the tool keeps one row per id, so you would get a single day or segment that looks like a total.
- `filtering` doesn't filter the metrics at account level.

For a daily view of one campaign or one objective, call `facebook-get-insights` once per week of the window (once per day if it's 7 days or fewer) and label the trend weekly.

**Attribution:** leave `action_attribution_windows` out for Meta's default of 7-day click and 1-day view.

## TikTok

Everything reads the attached account.

**Currency and timezone:** there is no account info tool. Add `currency` to the `metrics` of a campaign report. If TikTok refuses it, ask the user. Ask for the timezone only if it matters.

**All performance:** `tiktok-get-insights`

- Required: `data_level`, `start_date`, `end_date`. Always pass `dimensions`, `metrics` and `page_size: 1000`, because the default page is small. Continue with `page` until `page_info` says you're done.
- There is no account level. Use `AUCTION_CAMPAIGN` and add up the campaigns. Reservation campaigns need a second call with `RESERVATION_CAMPAIGN`.
- Account reach and frequency aren't available. Report them per campaign, or skip them.
- Rows carry ids only. Get names and objectives from `tiktok-get-campaigns` (`page_size` up to 1000).
- Filter to campaigns with `filtering: { campaign_ids: [...] }`.

| Need | `report_type` | `dimensions` |
| --- | --- | --- |
| Totals and top campaigns | `BASIC` | `["campaign_id"]` |
| Daily | `BASIC` | `["campaign_id","stat_time_day"]`. If a long range is refused, split it into 30-day pieces |
| Country | `BASIC` or `AUDIENCE` | `["campaign_id","country_code"]` |
| Age and gender | `AUDIENCE` | `["campaign_id","age","gender"]` |
| Device system | `AUDIENCE` | `["campaign_id","platform"]` (iOS or Android) |
| Creative format | `BASIC`, `data_level: "AUCTION_AD"` | `["ad_id"]`, joined to `ad_format` in `tiktok-get-ads` |

- Metrics: `spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, `conversion`, `cost_per_conversion`, `result`, `cost_per_result`. For sales add `total_purchase_value` and `complete_payment_roas`.
- `AUDIENCE` reports accept fewer metrics. Always list them yourself and leave out `reach` and `frequency`: the tool's defaults include reach.
- `conversion` counts each campaign's own goal. In an account with mixed goals, don't add purchases and leads into one CPA.
- Placement isn't among the documented dimensions. TikTok mostly serves on TikTok itself, so skip that section.

## Google Ads

Everything goes through `google_ads_query` on the attached customer. Response keys come back in camelCase, for example `metrics.costMicros`.

Common metrics: `metrics.cost_micros, metrics.impressions, metrics.clicks, metrics.ctr, metrics.average_cpc, metrics.conversions, metrics.conversions_value`.

Totals:

```
SELECT customer.currency_code, metrics.cost_micros, metrics.impressions, metrics.clicks,
       metrics.conversions, metrics.conversions_value
FROM customer
WHERE segments.date BETWEEN '<since>' AND '<until>'
```

| Need | Select, plus the common metrics | From |
| --- | --- | --- |
| Daily | `segments.date` | `customer` |
| Top campaigns | `campaign.id, campaign.name, campaign.status, campaign.advertising_channel_type, campaign.bidding_strategy_type` | `campaign`, `ORDER BY metrics.cost_micros DESC` |
| Network (placement) | `segments.ad_network_type` | `customer` |
| Device | `segments.device` | `customer` |
| Hour | `segments.hour` | `customer` |
| Age | `ad_group_criterion.age_range.type` | `age_range_view` |
| Gender | `ad_group_criterion.gender.type` | `gender_view` |
| Country | `geographic_view.country_criterion_id` | `geographic_view` |
| Ad format | `ad_group_ad.ad.id, ad_group_ad.ad.type` | `ad_group_ad` |

- For one campaign, use `FROM campaign` and add `AND campaign.id = <id>`.
- Add `AND metrics.impressions > 0` on the views and on `ad_group_ad`, or the result fills with inactive rows.
- Age and gender are separate reports, never crossed. The views return a row per ad group: add them up.
- Performance Max doesn't appear in the ad, age or gender reports. Report its share of spend from the campaign query, so the breakdowns don't seem to be the whole account.
- Country ids need names: `SELECT geo_target_constant.id, geo_target_constant.name FROM geo_target_constant WHERE geo_target_constant.id IN (...)`.
- Reach and frequency don't exist for search campaigns. Skip those sections for Google.

What the conversions are (cost can't be selected in the same query):

```
SELECT campaign.id, segments.conversion_action_name, segments.conversion_action_category,
       metrics.conversions, metrics.conversions_value
FROM campaign
WHERE segments.date BETWEEN '<since>' AND '<until>' AND metrics.conversions > 0
```

Always run it. If the account counts calls, page views and purchases together, `metrics.conversions` isn't comparable with purchases on the other side. Use only the matching category, and calculate CPA as total cost ÷ those conversions.

GAQL has no `OR`, no functions and no brackets in `WHERE`. The fields are `metrics.cost_micros` and `metrics.conversions_value`, not cost, spend or conversion_value. Fix a rejected field once, then go on without it.

## Snapchat

Everything reads the attached account.

**All performance:** `snapchat-get-insights`

- `level`: `campaign`, `adsquad` or `ad`. There is no account level: leave out `entity_id` to get every campaign, then add them up.
- `start_time` and `end_time` are required unless `granularity` is `LIFETIME`. Treat the end as exclusive: pass the day after `<until>`, at midnight in the account's timezone, then check that the days returned match the window.
- `granularity`: `TOTAL` for totals, `DAY` for the daily series. If a long daily range is refused, split it into 30-day pieces.
- `metrics`: always list them. The default is only impressions, spend and swipes. For sales add `conversion_purchases` and `conversion_purchases_value`, for leads `conversion_sign_ups`, for installs `conversion_app_installs`, and for the funnel `conversion_page_views`, `conversion_view_content` and `conversion_add_carts`.
- `swipe_up_attribution_window` defaults to `28_DAY` and `view_attribution_window` to `1_DAY`. Against Meta, pass `7_DAY` for swipe-ups.
- `breakdown`: `country`, `region`, `dma`, `age`, `gender`, `age,gender`, `lifestyle_category`, `make` or `model`. If a breakdown is refused for the whole account, repeat it with `entity_id` for each of the top campaigns and state the share of spend covered.
- No placement breakdown, and device only as phone make and model. Skip those sections.
- Reach and frequency aren't among the documented metrics. You can try `uniques` and `frequency` for a single campaign, but never add them up.

Names and objectives come from `snapchat-get-campaigns`. For creative format, use `level: "ad"` and join to `type` in `snapchat-get-ads`. That is the ad type (web view, app install, collection), not video against image.

## Before analysis

- Breakdown rows should add up to roughly the account total. Say so if a breakdown covers clearly less, as with unknown age or Performance Max.
- Both sides cover the same dates and the same scope.
- Each block of data is labeled with the account name or id it was read from.
