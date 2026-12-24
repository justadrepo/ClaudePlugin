# Build payloads and errors

Parameters for each create call. The tools add the ad account themselves, so never pass one. Fields not listed in a tool's schema may be dropped silently, so don't rely on extra ones. Names can be up to 375 characters.

## 1. Campaign: `snapchat-create-campaign`

```json
{
  "name": "<campaign name>",
  "status": "PAUSED",
  "start_time": "<ISO 8601>",
  "objective": "WEB_CONVERSION",
  "objective_v2_properties": { "objective_v2_type": "SALES" }
}
```

Required: `name`, `status`, `start_time`. Optional: `end_time`, `daily_budget_micro` (a daily cap), `lifetime_spend_cap_micro`, `buy_model` (default `AUCTION`), `measurement_spec`.

`objective_v2_properties` is the current field and `objective` the older one. If `objective` is left out, Snapchat uses `BRAND_AWARENESS`, so send the matching pair:

| `objective_v2_type` | `promotion_type` | `objective` |
| --- | --- | --- |
| `SALES` | | `WEB_CONVERSION` |
| `LEADS`, website | | `WEB_CONVERSION` |
| `LEADS`, instant form | | `LEAD_GENERATION` |
| `TRAFFIC` | | `WEB_CONVERSION` |
| `APP_PROMOTION` | `APP_INSTALL` | `APP_INSTALL` |
| `APP_PROMOTION` | `APP_REENGAGEMENT` | `APP_CONVERSION` |
| `AWARENESS_AND_ENGAGEMENT` | | `BRAND_AWARENESS`, or `VIDEO_VIEW` for video views, or `ENGAGEMENT` |

If Snapchat rejects the pair, retry once with only `objective_v2_properties`.

For app campaigns add `measurement_spec` with `ios_app_id` and/or `android_app_url`. Without it, installs aren't tracked.

## 2. Media

**Upload:** `snapchat-upload-media` with `url`, `name` and `type` (`VIDEO` or `IMAGE`). The server downloads the file from the link, and large files are split automatically. A link that opens a web page instead of the file gives a broken upload. Keep the returned media id.

**Claim:** `snapchat-claim-snap` with either:

- `snap_id` alone, from a Spotlight or story Snap. The connected user needs access to both the profile and the ad account.
- `ad_code` and `profile_id`, the advertiser's own Public Profile.

Never send both `snap_id` and `ad_code`. Keep the returned `media_entity_id`: it's the media id for the creative.

Both start as `PENDING_UPLOAD`. Check `snapchat-get-media` until `media_status` is `READY` before creating the creative. This is usually quick, but allow 5 minutes. The list also gives `duration_in_seconds` and video or image metadata, useful for checking specs.

## 3. Creative: `snapchat-create-creative`

```json
{
  "name": "<asset>_AR",
  "type": "WEB_VIEW",
  "headline": "<34 characters or fewer>",
  "brand_name": "<32 or fewer, optional with a profile>",
  "top_snap_media_id": "<media id>",
  "call_to_action": "SHOP_NOW",
  "profile_properties": { "profile_id": "<public profile id>" },
  "web_view_properties": { "url": "<landing page URL>" },
  "shareable": true
}
```

Required for every type: `name`, `type`, `headline`, `top_snap_media_id`. Without a profile, include `brand_name` and leave out `profile_properties`.

| Creative `type` | Extra block | Ad `type` |
| --- | --- | --- |
| `SNAP_AD` | None | `SNAP_AD` |
| `WEB_VIEW` | `web_view_properties`: `url` | `REMOTE_WEBPAGE` |
| `APP_INSTALL` | `app_install_properties`: `app_name`, `icon_media_id`, `ios_app_id` and/or `android_app_url` | `APP_INSTALL` |
| `DEEP_LINK` | `deep_link_properties`: `deep_link_uri`, `app_name`, `icon_media_id`, `ios_app_id` and/or `android_app_url` | `DEEP_LINK` |

`icon_media_id` comes from uploading the app icon as an `IMAGE`, and it must be `READY` too.

`LEAD_GENERATION` and `COLLECTION` exist as types, but the tool has no field for the lead form or the product tiles, so build those in Snapchat Ads Manager.

**Calls to action.** The tool accepts any text and Snapchat checks it against the creative type.

| Creative type | Good choices |
| --- | --- |
| `WEB_VIEW` | `SHOP_NOW`, `VIEW`, `SIGN_UP`, `LEARN_MORE`, `BOOK_NOW`, `APPLY_NOW`, `DOWNLOAD`, `WATCH`, `LISTEN`, `READ` |
| `APP_INSTALL` | `INSTALL_NOW`, `GET_NOW` |
| `DEEP_LINK` | `VIEW`, `PLAY`, `LEARN_MORE` |
| `SNAP_AD` | None: leave it out |

Values the account already uses on approved creatives (`snapchat-get-creatives`) are the safest. If one is rejected, suggest a replacement such as `VIEW` or `INSTALL_NOW` and tell the user what changed.

## 4. Ad squad: `snapchat-create-ad-squad`

```json
{
  "campaign_id": "<campaign id>",
  "name": "Broad - AR",
  "status": "PAUSED",
  "type": "SNAP_ADS",
  "billing_event": "IMPRESSION",
  "optimization_goal": "PIXEL_ADD_TO_CART",
  "bid_strategy": "AUTO_BID",
  "daily_budget_micro": 80000000,
  "start_time": "<ISO 8601>",
  "targeting": {
    "geos": [{ "country_code": "ae" }],
    "demographics": [{ "min_age": "18", "max_age": "44", "languages": ["ar"] }]
  },
  "placement_v2": { "config": "AUTOMATIC" },
  "pacing_type": "STANDARD",
  "pixel_id": "<pixel id>"
}
```

- `status` is optional in the schema. Always send it.
- `daily_budget_micro` or `lifetime_budget_micro`, not both. The example is 80 units a day. Send numbers, not text.
- `bid_micro` is required for `LOWEST_COST_WITH_MAX_BID` and `TARGET_COST`. Leave it out for `AUTO_BID`.
- `pixel_id` is for website goals. App goals don't use it.
- `end_time` is optional with a daily budget.
- `cap_and_exclusion_config` (frequency cap) and `brand_safety_config` (`inventory_option`: `FULL_INVENTORY` or `LIMITED_INVENTORY`) are optional. Add them only if the user asks.

Valid goals: `IMPRESSIONS`, `SWIPES`, `VIDEO_VIEWS`, `VIDEO_VIEWS_15_SEC`, `LANDING_PAGE_VIEW`, `PIXEL_PAGE_VIEW`, `PIXEL_ADD_TO_CART`, `PIXEL_PURCHASE`, `PIXEL_SIGNUP`, `LEAD_FORM_SUBMISSIONS`, `APP_INSTALLS`, `APP_PURCHASE`, `APP_SIGNUP`, `APP_ADD_TO_CART`, `STORY_OPENS`, `USES`.

## 5. Ad: `snapchat-create-ad`

```json
{
  "ad_squad_id": "<ad squad id>",
  "creative_id": "<creative id in the squad's language>",
  "name": "<asset>_AR_Broad",
  "type": "REMOTE_WEBPAGE",
  "status": "PAUSED"
}
```

All five fields are required, and `type` must pair with the creative type in the table above. With 3 assets, 2 languages and 3 structures: 6 creatives, 6 squads and 18 ads.

## Level names differ between tools

`snapchat-get-insights` uses `campaign`, `adsquad`, `ad`. `snapchat-update-entity-status` uses `campaign`, `ad_squad`, `ad`.

## Errors

| Problem | What to do |
| --- | --- |
| E1008, spend cap below minimum | Show the minimum (5,000,000 for a squad's daily budget, 20,000,000 for a campaign cap, more in some currencies). Get the user's yes to the higher amount, then retry. |
| E3017, ad squad ineligible for a goal | The pixel isn't eligible for it. Run `snapchat-get-pixel-eligibility` again, step down the ladder, tell the user, then retry. |
| Non-existent creative on ad creation | The creative belongs to another ad account. Find it with `snapchat-get-creatives`; if it isn't there, create it again. |
| Ad and creative type mismatch | Take the ad type from the creative type table. |
| 403 on Spotlights, stories or story Snaps | The profile hasn't shared access. Use an Ad Code instead, or upload the original file. |
| 403 when claiming by `snap_id` | No permission on that profile. Use an Ad Code. |
| 403 or an error in `organizations_searched` for Public Profiles | The connected user has no access to that organization's profiles. Continue with a brand name, or ask an organization admin for access. |
| 401, or no credentials | The Snapchat connection expired or is missing. The user reconnects it in the JustAd app. |
| Media still `PENDING_UPLOAD` after 5 minutes | Report it. Offer a fresh Ad Code, a different link or another asset. |
| Creative rejected for its media | Check it's `READY`. If it is, the file may break the specs or policy: show the error and ask for another asset. |
| Invalid targeting id | Look it up again for that country. Drop it if it's gone, and tell the user. |
| Billing or funding error | Stop. The user fixes payment in Snapchat Ads Manager. |
| Ad `DISAPPROVED` | Report it with the reason if one is returned. It usually needs a new creative and a new ad, so don't resubmit the same one. |
| Insights call rejected | `start_time` and `end_time` are required for `TOTAL`, `DAY` and `HOUR`, and not allowed for `LIFETIME`. Use whole days in the account timezone, and shorten the range if needed. |

There's no single call that lists delivery problems for the whole campaign, so check each ad with `snapchat-get-ad-details`.
