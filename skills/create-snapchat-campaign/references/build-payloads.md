# Payloads, targeting and errors

The tools add the ad account. Fields outside a tool's schema may be dropped silently.

## Create calls

**`snapchat-create-campaign`**: required `name`, `status`, `start_time`. Send `objective` and `objective_v2_properties` (`objective_v2_type`, plus `promotion_type` for apps); without `objective`, Snapchat uses `BRAND_AWARENESS`. If the pair is rejected, retry once with only `objective_v2_properties`. Optional `end_time`, `daily_budget_micro` (daily cap), `lifetime_spend_cap_micro`. Apps need `measurement_spec` with `ios_app_id` and/or `android_app_url`, or installs aren't tracked.

**`snapchat-upload-media`**: `url`, `name`, `type` (`VIDEO` or `IMAGE`).

**`snapchat-claim-snap`**: `snap_id` alone, or `ad_code` with `profile_id`. Never both `snap_id` and `ad_code`. The media id is `media_entity_id`.

**`snapchat-create-creative`**: required `name`, `type`, `headline`, `top_snap_media_id` (`media_status` must be `READY`). Add `profile_properties` (`profile_id`), or `brand_name` without a profile.

| `type` | Extra block | `call_to_action` |
| --- | --- | --- |
| `SNAP_AD` | None | Leave out |
| `WEB_VIEW` | `web_view_properties`: `url` | `SHOP_NOW`, `VIEW`, `SIGN_UP`, `LEARN_MORE`, `BOOK_NOW`, `APPLY_NOW` |
| `APP_INSTALL` | `app_install_properties`: `app_name`, `icon_media_id` (a `READY` image), `ios_app_id` and/or `android_app_url` | `INSTALL_NOW`, `GET_NOW` |
| `DEEP_LINK` | `deep_link_properties`: the same plus `deep_link_uri` | `VIEW`, `PLAY`, `LEARN_MORE` |

**`snapchat-create-ad-squad`**:

```json
{
  "campaign_id": "<id>", "name": "Broad - AR", "status": "PAUSED",
  "type": "SNAP_ADS", "billing_event": "IMPRESSION",
  "optimization_goal": "PIXEL_PURCHASE", "pixel_id": "<id>",
  "bid_strategy": "AUTO_BID", "daily_budget_micro": 80000000,
  "start_time": "<ISO 8601>", "pacing_type": "STANDARD",
  "placement_v2": { "config": "AUTOMATIC" },
  "targeting": {
    "geos": [{ "country_code": "ae" }],
    "demographics": [{ "min_age": "18", "max_age": "44", "languages": ["ar"] }],
    "segments": [{ "segment_id": ["<id>"], "operation": "EXCLUDE" }]
  }
}
```

Send `daily_budget_micro` or `lifetime_budget_micro`, not both, as numbers. Leave `bid_micro` out for `AUTO_BID`, and `pixel_id` out for app goals.

**`snapchat-create-ad`**: `ad_squad_id`, `creative_id`, `name`, `type`, `status`, all required.

## Targeting

The tool doesn't check `targeting`, so read the squad back.

- `geos` is required; country codes are lowercase. Ages are strings. `gender` is `"MALE"` or `"FEMALE"`; for everyone leave it out, never `"ALL"`. `languages` goes only inside `demographics`.
- Interest squads add `"interests": [{ "category_id": ["<id>"] }]`. Segment squads use `"operation": "INCLUDE"`. Broad squads have neither.
- `snapchat-search-geos`: `level`, `country_code`, `name_contains`, `limit`, `cursor`. Beside `country_code` add `"region_id": ["16"]`, `"metro": ["641"]` or `"postal_code": ["10001"]` (the code itself). Countries need no lookup.
- `snapchat-search-targeting-categories`: `category_type`, `country_code`, `name_contains`, `limit` (minimum 50). Default `SCLS`; also `VAC` (places visited), `SHP` (shoppers), `NLN` (Nielsen, no country). `DLXS`, `DLXC`, `DLXP` are retired. Keep 2 to 5 ids that exist in every country of the squad.
- `name_contains` filters only the fetched page. If `matched_after_filter` is 0 and `pagination.has_next` is true, raise `limit` (up to 1000) and follow `next_cursor`. Search in English.
- Skip inactive or very small segments. Confirm `EXCLUDE` in the read-back; if it's missing or wrong, tell the user before activation.

## Insights

`snapchat-get-insights` levels: `campaign`, `adsquad`, `ad` (the status tool uses `ad_squad`). `TOTAL`, `DAY` and `HOUR` `granularity` need `start_time` and `end_time` in whole account-timezone days; `LIFETIME` doesn't allow them. `DAY` with `entity_id` shows days with spend. Metrics: `impressions`, `spend`, `swipes`, `conversion_purchases`, `conversion_purchases_value`, `conversion_sign_ups`, `conversion_add_carts`, `conversion_app_installs`. Spend and purchase value are in micro.

## Errors

| Problem | Do |
| --- | --- |
| E1008, below minimum | Show the minimum, get a yes to the higher amount, retry |
| E3017, goal ineligible | Check eligibility again, step down, get a yes, retry |
| Non-existent creative | It's in another ad account: create it here |
| 403 on Snaps or claiming | Use an Ad Code or the original file |
| 403 on Public Profiles | Use a brand name, or an organization admin gives access |
| 401 or no credentials | The user reconnects Snapchat in the JustAd app |
| Call to action rejected | Use one from the account's approved creatives and tell the user |
| Media stuck or rejected | Report it and ask for a new Ad Code, address or asset |
| Invalid targeting id | Look it up for that country, else drop it and tell the user |
| Billing or funding | Stop. The user fixes payment in Snapchat Ads Manager |
| Ad `DISAPPROVED` | Give the reason. It needs a new creative and ad |
