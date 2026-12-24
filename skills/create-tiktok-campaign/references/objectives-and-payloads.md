# Objectives, events and create calls

Read this when the goal is chosen, and again before creating anything.

## Objective mapping

| Goal | `objective_type` | `promotion_type` | `optimization_goal` | `billing_event` | Needs |
| --- | --- | --- | --- | --- | --- |
| Website sales | `WEB_CONVERSIONS` | `WEBSITE` | `CONVERT` | `OCPM` | Pixel, event, URL |
| Website leads | `WEB_CONVERSIONS` | `WEBSITE` | `CONVERT` | `OCPM` | Pixel, `FORM` or `COMPLETE_REGISTRATION`, URL |
| TikTok form leads | `LEAD_GENERATION` | `LEAD_GENERATION` | `LEAD_GENERATION` | `OCPM` | Form page id |
| App installs | `APP_PROMOTION` + `app_promotion_type` `APP_INSTALL` | `APP` | `INSTALL` | `OCPM` | App id |
| App re-engagement | `APP_PROMOTION` + `app_promotion_type` `APP_RETARGETING` | `APP` | `IN_APP_EVENT` or `CLICK` | `OCPM`, or `CPC` for clicks | App id, in-app event, usually an audience |
| Traffic, clicks | `TRAFFIC` | `WEBSITE` | `CLICK` | `CPC` | URL |
| Traffic, landing page views | `TRAFFIC` | `WEBSITE` | Landing page view goal, see below | `OCPM` | Pixel, URL |
| Reach | `REACH` | `WEBSITE` | `REACH` | `CPM` | URL if the ad links out |
| Video views | `VIDEO_VIEWS` | Leave out | 6-second view goal, see below | `CPV` | Video |
| Followers or engagement | `ENGAGEMENT` | Leave out | `FOLLOWERS` | `OCPM` | Spark Ad strongly advised |

`optimization_goal` is free text in the tool, and TikTok renames values between API versions. Before relying on one:

1. Look for an existing ad group with the same objective (`tiktok-get-campaigns` filtered by `objective_type`, then `tiktok-get-adgroups`), and copy its `optimization_goal`, `billing_event`, `promotion_type` and `optimization_event` exactly.
2. With no such ad group, use the table. For landing page views try `TRAFFIC_LANDING_PAGE_VIEW`. For 6-second views try `ENGAGED_VIEW`, then `VIDEO_VIEW`.
3. If TikTok rejects the value, its error normally lists the valid ones. Correct it once and tell the user what changed.

For Reach, `frequency` and `frequency_schedule` set the cap. 3 impressions per 7 days is a sensible start.

## Pixel events

Values the tool documents for `optimization_event`:

`COMPLETE_PAYMENT`, `PLACE_AN_ORDER`, `ADD_PAYMENT_INFO`, `INITIATE_CHECKOUT`, `ADD_TO_CART`, `ADD_TO_WISHLIST`, `VIEW_CONTENT`, `SEARCH`, `FORM` (or `SUBMIT_FORM`), `COMPLETE_REGISTRATION`, `CONTACT`, `SUBSCRIBE`, `START_TRIAL`, `DOWNLOAD`, `CLICK_BUTTON`. For apps and games: `LAUNCH_APP`, `SPEND_CREDITS`, `ACHIEVE_LEVEL`, `CREATE_GROUP`.

Rules:

- `pixel_id` and `optimization_event` go together on the ad group. One without the other fails or optimizes for nothing useful.
- The event must already fire on the landing page. No tool can confirm this, so ask the user, or have them check TikTok Events Manager.
- If TikTok rejects an event name, copy the `optimization_event` of an earlier ad group that used the same pixel. Stored names can differ from the ones above.
- `external_action` is optional. Leave it out unless an earlier working ad group in the account uses it, then copy that value.
- Don't use `tracking_pixel_id` on the ad for this. It is a numeric field, and long ids lose digits as numbers. The pixel belongs on the ad group.

Pick the deepest event with enough volume. About 50 a week per ad group is the learning target.

- Sales: `COMPLETE_PAYMENT`, then `INITIATE_CHECKOUT`, then `ADD_TO_CART`, then `VIEW_CONTENT`.
- Website leads: `FORM`, then `COMPLETE_REGISTRATION` or `CONTACT`, then `CLICK_BUTTON`, then `VIEW_CONTENT`.

Health check, using what the tools do return:

1. `last_fired_time` from `tiktok-get-pixels`, if present.
2. Find earlier ad groups with this `pixel_id` in `tiktok-get-adgroups`, then get their last 30 days of `conversion` from `tiktok-get-insights` at `AUCTION_ADGROUP`, with `filtering` by `adgroup_ids`.
3. Not fired in 7 days, or no conversions in 30, means a quiet pixel. This is a rough signal, since those ad groups may simply not have been running.

With a new or quiet pixel, tell the user that learning is slower and early costs are higher. Offer the higher-funnel event as a first phase, and say when to move deeper.

## Campaign call

`tiktok-create-campaign`, ad group budgets (default):

```json
{
  "campaign_name": "<name>",
  "objective_type": "WEB_CONVERSIONS",
  "budget_optimize_on": false,
  "operation_status": "DISABLE"
}
```

Don't put a budget here. If TikTok insists on a budget mode, use `BUDGET_MODE_INFINITE` with no amount. The ad group budgets still cap the spend.

Campaign budget (CBO):

```json
{
  "campaign_name": "<name>",
  "objective_type": "WEB_CONVERSIONS",
  "budget_optimize_on": true,
  "budget_mode": "BUDGET_MODE_DAY",
  "budget": 200,
  "operation_status": "DISABLE"
}
```

Only `BUDGET_MODE_DAY` works with CBO.

Add when relevant:

- App: `app_promotion_type` and `app_id`.
- Housing, jobs or credit in the US or Canada: `special_industries`.

## Ad group call

`tiktok-create-adgroup`. The tool requires `campaign_id`, `adgroup_name`, `billing_event`, `budget`, `budget_mode`, `optimization_goal`, `pacing`, `schedule_type` and `schedule_start_time`.

```json
{
  "campaign_id": "<campaign id>",
  "adgroup_name": "Broad | AR",
  "promotion_type": "WEBSITE",
  "placement_type": "PLACEMENT_TYPE_NORMAL",
  "placements": ["PLACEMENT_TIKTOK"],
  "location_ids": ["<location id>"],
  "age_groups": ["AGE_18_24", "AGE_25_34", "AGE_35_44"],
  "gender": "GENDER_UNLIMITED",
  "languages": ["ar"],
  "smart_audience_enabled": true,
  "smart_interest_behavior_enabled": true,
  "budget_mode": "BUDGET_MODE_DAY",
  "budget": 70,
  "billing_event": "OCPM",
  "optimization_goal": "CONVERT",
  "pixel_id": "<pixel id>",
  "optimization_event": "COMPLETE_PAYMENT",
  "bid_type": "BID_TYPE_NO_BID",
  "pacing": "PACING_MODE_SMOOTH",
  "schedule_type": "SCHEDULE_FROM_NOW",
  "schedule_start_time": "2027-03-05 05:00:00",
  "operation_status": "DISABLE"
}
```

Variations:

- **Interests group:** both smart settings false, plus `interest_category_ids`.
- **Keywords group:** both smart settings false, plus `interest_keyword_ids`, and `purchase_intention_keyword_ids` if used.
- **Audiences:** `audience_ids` and `excluded_audience_ids`, from the user.
- **Fixed dates:** `SCHEDULE_START_END` with `schedule_end_time`. A lifetime budget (`BUDGET_MODE_TOTAL`) needs this.
- **Target cost:** `bid_type` `BID_TYPE_CUSTOM`, with `conversion_bid_price` for `OCPM` or `bid_price` for the other billing events.
- **Limited hours:** `dayparting` is a string of 336 characters, one per half hour from Monday 00:00, with 1 for on and 0 for off. Leave it out to run all day. Use it only when the user has a reason, such as a call center's opening hours.
- **Devices:** `operating_systems` `["IOS"]` or `["ANDROID"]`, `min_ios_version`, `min_android_version`.
- If TikTok rejects the smart settings on a Broad group, leave both out.

### CBO note

The tool requires `budget` and `budget_mode` on every ad group, but under CBO the money sits on the campaign and TikTok can reject an ad group budget. Send `budget_mode` `BUDGET_MODE_INFINITE` with `budget` 0. This hasn't been confirmed on every account, so create one ad group and read it back before building the others. If it is rejected, tell the user. CBO can't be turned off on an existing campaign with these tools, so the options are a new campaign with ad group budgets (needs their approval, and leaves the first one disabled and empty) or adding the ad groups in TikTok Ads Manager.

## App promotion

- Campaign: `objective_type` `APP_PROMOTION`, `app_promotion_type`, `app_id`.
- Ad group: `promotion_type` `APP`, the same `app_id`, `operating_systems` matching the app. No pixel.
- In-app event goal: `optimization_goal` `IN_APP_EVENT` with the event in `optimization_event`. The event must already reach TikTok from the app or its measurement partner.
- Ad: `app_name`, and a call to action such as `INSTALL_NOW` or `DOWNLOAD_NOW`. Use `deeplink` for re-engagement, to open the right screen. `landing_page_url` isn't needed.
- iOS installs may need a dedicated iOS 14 campaign, which has limits on the number of campaigns and slower reporting. If TikTok returns an error about this, have the user set it up in TikTok Ads Manager.
- Start with installs. Move to in-app events once there is steady volume.

## TikTok lead form

- Campaign: `objective_type` `LEAD_GENERATION`.
- Ad group: `promotion_type` `LEAD_GENERATION`, `optimization_goal` `LEAD_GENERATION`, `billing_event` `OCPM`. TikTok may also want `promotion_target_type` set to `INSTANT_PAGE`. Copy it from an earlier lead ad group if there is one.
- The ad group tool has no field for the form. An unknown field there is dropped without an error, so don't put the page id on the ad group.
- Ad: put the form's `page_id` inside the item in `creatives`. The tool passes extra creative fields through to TikTok, although it doesn't document this one. Send the id as a string, since long ids lose digits as numbers.
- After creating the first ad, read it with `tiktok-get-ad-details` and confirm the page id is there and correct. If it is missing or rejected, stop. Leave the campaign and ad groups disabled, and have the user attach the form to the ads in TikTok Ads Manager.
- No pixel or landing page URL.
- Two languages: one form per language, matched to that language's ad groups.
- Suggest a short form: name, phone or email, and one qualifying question.
- Leads from a TikTok form stay in TikTok unless the user connects them elsewhere. Leads from a page hosted by JustAd with a JustAd form go to Lead Center. Tell the user where to look, and to call leads quickly.

## Ad call

`tiktok-create-ad`, new or library video:

```json
{
  "adgroup_id": "<ad group id>",
  "creatives": [
    {
      "ad_name": "UGC_15s | AR",
      "ad_format": "SINGLE_VIDEO",
      "video_id": "<video id>",
      "image_ids": ["<cover image id>"],
      "ad_text": "<1 to 100 characters>",
      "call_to_action": "SHOP_NOW",
      "landing_page_url": "<landing page URL>",
      "identity_id": "<identity id>",
      "identity_type": "TT_USER",
      "operation_status": "DISABLE"
    }
  ]
}
```

Variations:

- **Business Center identity:** `identity_type` `BC_AUTH_TT` plus `identity_authorized_bc_id`.
- **Image ad:** `ad_format` `SINGLE_IMAGE`, `image_ids` with the ad image, no `video_id`.
- **Spark Ad:** `tiktok_item_id` with the post id, and the identity that owns the post. Leave out `video_id`, `image_ids` and `display_name`.
- Put up to 20 creatives in the array, each with its own `operation_status`.
- `ad_name` allows 512 characters. Include the asset and the language, so reports can be read later.
