# Objectives and create calls

| Goal | `objective_type` | `promotion_type` | `optimization_goal` | `billing_event` | Needs |
| --- | --- | --- | --- | --- | --- |
| Sales, website leads | `WEB_CONVERSIONS` | `WEBSITE` | `CONVERT` | `OCPM` | Pixel, event, landing page |
| TikTok form | `LEAD_GENERATION` | `LEAD_GENERATION` | `LEAD_GENERATION` | `OCPM` | Form page id |
| App installs | `APP_PROMOTION` | `APP` | `INSTALL` | `OCPM` | App id |
| App re-engagement | `APP_PROMOTION` | `APP` | `IN_APP_EVENT` or `CLICK` | `OCPM`, `CPC` for clicks | App id, in-app event |
| Clicks | `TRAFFIC` | `WEBSITE` | `CLICK` | `CPC` | Landing page |
| Page views | `TRAFFIC` | `WEBSITE` | `TRAFFIC_LANDING_PAGE_VIEW` | `OCPM` | Pixel, landing page |
| Reach | `REACH` | `WEBSITE` | `REACH` | `CPM` | Optional `frequency`, `frequency_schedule` |
| Video views | `VIDEO_VIEWS` | None | `ENGAGED_VIEW`, then `VIDEO_VIEW` | `CPV` | Video |
| Followers, engagement | `ENGAGEMENT` | None | `FOLLOWERS` | `OCPM` | Spark Ad advised |

Never use the old objectives `CONVERSIONS` and `APP_INSTALL`, though the tool accepts them. `PRODUCT_SALES` can't be built here.

TikTok renames goal values. First copy `optimization_goal`, `billing_event`, `promotion_type` and `optimization_event` from an earlier ad group with the same objective. Otherwise use the table. If rejected, correct once from the error and tell the user.

## Pixel events

- Values, deepest first. Sales: `COMPLETE_PAYMENT`, `INITIATE_CHECKOUT`, `ADD_TO_CART`, `VIEW_CONTENT`. Leads: `FORM` (or `SUBMIT_FORM`), `COMPLETE_REGISTRATION` or `CONTACT`, `CLICK_BUTTON`, `VIEW_CONTENT`. Others: `PLACE_AN_ORDER`, `ADD_PAYMENT_INFO`, `ADD_TO_WISHLIST`, `SEARCH`, `SUBSCRIBE`, `START_TRIAL`, `DOWNLOAD`. Apps: `LAUNCH_APP`, `SPEND_CREDITS`, `ACHIEVE_LEVEL`, `CREATE_GROUP`.
- Pick the deepest with about 50 a week per ad group. It must already fire on the page. No tool confirms this, so ask.
- Send `pixel_id` and `optimization_event` together, on the ad group. Never use `tracking_pixel_id` on the ad, which loses digits.
- Check: `last_fired_time`, then 30-day `conversion` of ad groups using the pixel (`tiktok-get-insights`, `AUCTION_ADGROUP`, `filtering` by `adgroup_ids`). Not fired in 7 days or no conversions in 30 is quiet. Warn and offer a higher-funnel event.

## Campaign

`campaign_name`, `objective_type`, `budget_optimize_on`, `operation_status`.

- Ad group budgets: `budget_optimize_on` false, no budget. If TikTok insists on a mode, `BUDGET_MODE_INFINITE` with no amount, since ad group budgets still cap spend.
- CBO: `budget_optimize_on` true, `budget_mode` `BUDGET_MODE_DAY` only, `budget`.
- Apps: `app_id`, `app_promotion_type` (`APP_INSTALL` or `APP_RETARGETING`).

## Ad group

Required: `campaign_id`, `adgroup_name`, `billing_event`, `budget`, `budget_mode`, `optimization_goal`, `pacing`, `schedule_type`, `schedule_start_time`. Also send `promotion_type`, placement, `location_ids`, `age_groups`, `gender`, `languages`, `bid_type`, `operation_status`.

- Audiences: `audience_ids`, `excluded_audience_ids`.
- Target cost: `conversion_bid_price` for `OCPM`, otherwise `bid_price`.
- `dayparting`: 336 characters, one per half hour from Monday 00:00, 1 on, 0 off.
- If Broad's smart settings are rejected, leave both out.
- **CBO:** `budget_mode` `BUDGET_MODE_INFINITE`, `budget` 0. Unconfirmed on some accounts, so create one and read it back. If rejected, tell the user. Options are a new campaign with ad group budgets (needs approval) or adding groups in TikTok Ads Manager.
- **Apps:** same `app_id`, matching `operating_systems` (`["IOS"]` or `["ANDROID"]`), no pixel. For `IN_APP_EVENT`, put the event in `optimization_event`; it must already reach TikTok from the app or its measurement partner. If TikTok wants a dedicated iOS 14 campaign, the user sets it up in TikTok Ads Manager.
- **TikTok form:** may need `promotion_target_type` `INSTANT_PAGE`. A page id here is dropped without an error.

## Ad

```json
{"adgroup_id": "ID", "creatives": [{
  "ad_name": "UGC_15s | AR", "ad_format": "SINGLE_VIDEO",
  "video_id": "ID", "image_ids": ["COVER_ID"],
  "ad_text": "TEXT", "call_to_action": "SHOP_NOW",
  "landing_page_url": "ADDRESS",
  "identity_id": "ID", "identity_type": "TT_USER",
  "operation_status": "DISABLE"}]}
```

- Every creative needs its own `operation_status`.
- Image: `SINGLE_IMAGE`, `image_ids`, no `video_id`.
- Spark: `tiktok_item_id` and the owner's identity. No `video_id`, `image_ids` or `display_name`.
- App: `app_name`, `deeplink` for re-engagement.
- **TikTok form:** `page_id` as a string inside each creative, no pixel or landing page. This field is undocumented, so read the first ad with `tiktok-get-ad-details`. If the id is missing or wrong, stop, leave all paused, and have the user attach the form in TikTok Ads Manager. Leads stay in TikTok unless connected elsewhere.
