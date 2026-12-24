# Building, verifying and errors

## Before creating

- Check the campaign name is free. A duplicate fails only after the budget is created.
- Query campaigns `WHERE campaign.missing_eu_political_advertising_declaration = true`; they can block changes account-wide. Ask before declaring each with `google_ads_update_campaign` (only `campaign_id` and `contains_eu_political_advertising`).

Ids are the last part of a resource name: `customers/123/campaigns/456` is 456; `customers/123/adGroupAds/789~1011` is ad group 789, ad 1011.

## Search: `google_ads_create_full_campaign`

```json
{
  "budget": { "name": "", "amount_micros": 80000000, "delivery_method": "STANDARD" },
  "campaign": {
    "name": "", "advertising_channel_type": "SEARCH", "status": "PAUSED",
    "bidding_strategy": "MANUAL_CPC", "start_date": "YYYY-MM-DD",
    "network_settings": { "target_google_search": true, "target_search_network": true, "target_content_network": false },
    "contains_eu_political_advertising": "DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING"
  },
  "ad_groups": [{
    "name": "", "type": "SEARCH_STANDARD", "cpc_bid_micros": 1500000,
    "ads": [{ "headlines": [], "descriptions": [], "final_urls": [], "path1": "", "path2": "" }],
    "keywords": [{ "text": "", "match_type": "EXACT" }]
  }],
  "targeting": { "location_ids": ["2784"], "language_ids": ["1000"] }
}
```

`target_cpa_micros` and `target_roas` go inside `campaign`. `cpc_bid_micros` is for `MANUAL_CPC` only. `target_search_network` is search partners. Keep `target_content_network` false.

**Step by step**, to finish a partial build (daily budgets only):

1. `google_ads_create_budget`: budget fields, `explicitly_shared: false`
2. `google_ads_create_campaign`: campaign fields, `budget_id`
3. `google_ads_set_campaign_targeting`: `campaign_id`, `location_ids`, `language_ids`
4. `google_ads_create_ad_group`: `campaign_id`, `name`, `type`, `cpc_bid_micros`, `status: "PAUSED"`
5. `google_ads_create_responsive_search_ad`: `ad_group_id`, ad fields, `status: "PAUSED"`
6. `google_ads_add_keywords`: `ad_group_id`, `keywords`

Steps 4 and 5 default to `ENABLED`.

## Demand Gen: `google_ads_create_demand_gen_campaign`

Tell the user to add an audience in Google Ads before going live.

Pass `budget` (`name`, daily `amount_micros`), `campaign` (`name`, `status`, `bidding_strategy`, target, EU declaration), `ad_group` (`name`, `channel_controls`), `ad_format`, its ad object, `targeting`, `final_urls`. Every ad object needs `name` and `business_name`.

| `ad_format` | Ad object |
| --- | --- |
| `VIDEO_RESPONSIVE` | `video_ad`: `youtube_video_id` (11 characters), `headlines`, `long_headlines`, `descriptions` (1 to 5 each), `logo_image_asset_id`, and `call_to_action` or `call_to_action_asset_id`, never both |
| `MULTI_ASSET` | `multi_asset_ad`: `headlines`, `descriptions` (1 to 5 each), `marketing_image_asset_ids`, `square_marketing_image_asset_ids` (optional), `logo_image_asset_ids`, `call_to_action_text` |
| `CAROUSEL` | `carousel_ad`: `headline`, `description`, `logo_image_asset_id`, `carousel_cards` (2 to 10, each `marketing_image_asset_id`, `headline`, `call_to_action_text`, `final_url`) |

- The tool doesn't check lengths: headlines 40, long headlines and descriptions 90, business name 25.
- `call_to_action`: `LEARN_MORE`, `GET_QUOTE`, `APPLY_NOW`, `SIGN_UP`, `CONTACT_US`, `SUBSCRIBE`, `DOWNLOAD`, `BOOK_NOW`, `SHOP_NOW`, `BUY_NOW`, `DONATE_NOW`, `ORDER_NOW`, `PLAY_NOW`, `SEE_MORE`, `START_NOW`, `VISIT_SITE`, `WATCH_NOW`. `call_to_action_text` is plain text ("Shop now").
- `channel_controls`: `channel_strategy` (`ALL_CHANNELS` or `ALL_OWNED_AND_OPERATED_CHANNELS`) or `selected_channels` (`youtube_in_stream`, `youtube_in_feed`, `youtube_shorts`, `discover`, `gmail`, `display`, `maps`; omitted means off). Change later with `google_ads_update_demand_gen_ad_group_channels`.
- Images: `google_ads_create_image_asset` (public `image_url`, `name`), JPEG, PNG or GIF. Landscape 1.91:1, minimum 600 × 314; square 1:1, 300 × 300; logo 1:1, 128 × 128. Check ratios first: a wrong one fails only after the campaign exists.
- Videos must already be on YouTube, public or unlisted.

## Verify

Query `campaign`, `ad_group`, `ad_group_ad` (with `ad_group_ad.policy_summary.approval_status`), `ad_group_criterion` and `campaign_criterion` by `campaign.id`; counts must match the plan. If the campaign isn't `PAUSED`, pause it at once and tell the user. Without locations it targets everywhere: never activate before confirming them.

## Partial builds

Nothing is rolled back, and the error omits created ids. Search order: budget, campaign, ad groups, ads, keywords, targeting. Ads, keywords and targeting are one batch each; one bad item rejects its batch.

1. Find the campaign by name, run the verify queries, and report what exists.
2. Fix the cause and add only what is missing with the single-step tools.
3. If only a daily budget exists, continue from step 2 with its id.
4. Demand Gen ad missing: the user adds it in Google Ads, or you build under a new name and they remove the incomplete campaign.

The tools can't delete anything, edit ad text or keywords, remove locations, languages or negatives, or change a flight total. That is done in Google Ads.

## Errors

Fix the cause and retry a single-step call once. If it fails again, stop and let the user decide.

| Error | Fix |
| --- | --- |
| `OPERATION_NOT_PERMITTED_FOR_CONTEXT` | Manager account, or older campaigns missing the EU declaration |
| `USER_PERMISSION_DENIED` | Reconnect in the JustAd app with a login that has direct access |
| `CUSTOMER_NOT_ENABLED` | Billing or suspension; fix in Google Ads |
| `CANNOT_SET_DATE_TO_PAST` | Use tomorrow; the tool compares with the UTC date |
| `DUPLICATE_CAMPAIGN_NAME` | New name; reuse or mention the stray budget |
| `RESOURCE_NOT_FOUND` | Id from another account |
| `RESOURCE_EXHAUSTED` | Daily quota used up; continue later |
| Policy violation | Propose compliant wording, resend the batch |

## Build sheets

List goal and conversion action, type and name, bidding, daily budget, dates, locations, languages, EU answer, assets and copy with character counts, audiences, negatives, and checks before launch.

- **Performance Max**: under 30 conversions in 30 days, recommend Search first. Empty shell only on request, step by step: `PERFORMANCE_MAX`, `PAUSED`, conversion bidding, no `network_settings`, ad groups or end date. Never the all-in-one tool. If Google rejects it, use the sheet.
- **Shopping**: never create it here. Once the user has created it paused, you can add negatives and locations.
- **Display**: shell on request with `google_ads_create_full_campaign`: `DISPLAY`, `PAUSED`, only `target_content_network` true, one `DISPLAY_STANDARD` ad group without `ads` or `keywords`.
- **App**: include store, target cost and countries. Conversion tracking must be connected first.

Give a shell's ids, say it is incomplete, and verify it before discussing activation.
