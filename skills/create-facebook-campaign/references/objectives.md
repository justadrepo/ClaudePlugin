# Objectives and ad set fields

## Valid combinations

| Goal | `objective` | `optimization_goal` | `destination_type` | `promoted_object` |
| --- | --- | --- | --- | --- |
| Website sales | `OUTCOME_SALES` | `OFFSITE_CONVERSIONS`, or `VALUE` (needs purchase values) | `WEBSITE` | `pixel_id`, `custom_event_type` (`PURCHASE` for `VALUE`) |
| Sales, thin data | `OUTCOME_SALES` | `LANDING_PAGE_VIEWS` | `WEBSITE` | `pixel_id` |
| Website leads | `OUTCOME_LEADS` | `OFFSITE_CONVERSIONS` | `WEBSITE` | `pixel_id`, `custom_event_type: "LEAD"` |
| Instant form | `OUTCOME_LEADS` | `LEAD_GENERATION`, or `QUALITY_LEAD` (needs CRM feedback) | `ON_AD` | `page_id`, optional `lead_gen_form_id` |
| Traffic | `OUTCOME_TRAFFIC` | `LANDING_PAGE_VIEWS` (healthy pixel) or `LINK_CLICKS` | `WEBSITE` | None |
| Post engagement | `OUTCOME_ENGAGEMENT` | `POST_ENGAGEMENT` | `ON_POST` | `page_id` if asked |
| Video views | `OUTCOME_ENGAGEMENT` | `THRUPLAY` | `ON_VIDEO` | `page_id` if asked |
| Page likes | `OUTCOME_ENGAGEMENT` | `PAGE_LIKES` | `ON_PAGE` | `page_id` |
| Messages | `OUTCOME_ENGAGEMENT`, `OUTCOME_LEADS`, `OUTCOME_SALES` | `CONVERSATIONS` | `WHATSAPP`, `MESSENGER`, `INSTAGRAM_DIRECT` | `page_id` |
| App installs | `OUTCOME_APP_PROMOTION` | `APP_INSTALLS` | `APP` | `application_id`, `object_store_url` |
| Awareness | `OUTCOME_AWARENESS` | `REACH` or `IMPRESSIONS` | Omit | `page_id` |

WhatsApp needs a number connected to the page. Catalog sales can't be built here; use Ads Manager. Pixel stats spell events `AddToCart`; `custom_event_type` uses `ADD_TO_CART`.

## Ad set fields

Always: `ad_account_id` (`act_ID`), `ad_set_name`, `campaign_id`, `billing_event: "IMPRESSIONS"`, `optimization_goal`, `targeting`, `status`, and the table's last two columns. ABO only: `daily_budget` or `lifetime_budget`, and `bid_strategy`.

`targeting`:

- `geo_locations`: `countries`, `regions` (`key`), `cities` (`key`, `radius`, `distance_unit: "kilometer"`).
- `age_min`, `age_max`, `locales`, `genders` (`[1]` men, `[2]` women, omit for all).
- `interests` (`id`, `name`), `custom_audiences`, `excluded_custom_audiences` (`id`): arrays of objects.
- `targeting_automation` with `advantage_audience` is required: 1 for broad, 0 for lookalike, retargeting and precise interests. With 1, Meta may reject a minimum age above 25 or a maximum below 65; use 0 for a strict range.
- Omit placements for automatic. Facebook only: `publisher_platforms: ["facebook"]`.

Schedule: ISO 8601 with the account's offset (`2027-02-01T00:00:00+0400`). Omit `start_time` to start on activation. A lifetime budget needs `end_time` on the ad sets, even with CBO.

Bid limits go on every ad set, even with CBO: `bid_amount` in minor units for `LOWEST_COST_WITH_BID_CAP` and `COST_CAP`. `LOWEST_COST_WITH_MIN_ROAS` needs goal `VALUE` and `bid_constraints` with `roas_average_floor` (10000 is a ROAS of 1.0).

Ads reaching the EU need `dsa_beneficiary` and `dsa_payor` on each ad set. Ask for the legal names.

## Special ad categories

Set `special_ad_categories` on the campaign: `HOUSING`, `EMPLOYMENT`, `CREDIT`, `ISSUES_ELECTIONS_POLITICS`, `ONLINE_GAMBLING_AND_GAMING`. Set `tune_for_category` on each ad set to the same value, except for gambling.

- Housing, employment, credit: ages 18 to 65, all genders, no postal codes, wide city radius, no lookalikes, broad only.
- Politics needs Meta authorization in that country and a disclaimer; gambling needs Meta's written permission per country. Ask before building.
- If Meta asks for countries, set `special_ad_category_country` on the paused campaign with `facebook-update-entity`. If creation fails, the user creates the campaign in Ads Manager.

## Errors

Fix the first error; later ones are usually side effects.

- 2061015: website address missing. Rebuild the creative, then the ad.
- 1885737: ABO campaign has a bid strategy. Move it to the ad sets.
- 1815148: an earlier create failed or accounts are mixed.
- Incompatible goal: use a table row, or copy a working ad set (`facebook-get-ad-set-details`).
- Video not ready: wait a few minutes and retry that creative.
- Permission or token: the user reconnects Facebook in the JustAd app.
