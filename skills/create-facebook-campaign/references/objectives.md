# Objectives, ad set settings and payloads

## Valid combinations

Use `billing_event: "IMPRESSIONS"` for every row. The tool also accepts `LINK_CLICKS`, `POST_ENGAGEMENT` and `VIDEO_VIEWS`, but impressions works with all of these goals.

| Goal | `objective` | `optimization_goal` | `destination_type` | `promoted_object` |
| --- | --- | --- | --- | --- |
| Website sales | `OUTCOME_SALES` | `OFFSITE_CONVERSIONS` | `WEBSITE` | `pixel_id`, `custom_event_type` (required) |
| Website sales by value | `OUTCOME_SALES` | `VALUE` | `WEBSITE` | `pixel_id`, `custom_event_type: "PURCHASE"` (required) |
| Website sales, thin data | `OUTCOME_SALES` | `LANDING_PAGE_VIEWS` | `WEBSITE` | `pixel_id` (required) |
| Website leads | `OUTCOME_LEADS` | `OFFSITE_CONVERSIONS` | `WEBSITE` | `pixel_id`, `custom_event_type: "LEAD"` (required) |
| Instant form leads | `OUTCOME_LEADS` | `LEAD_GENERATION` | `ON_AD` | `page_id` (required), `lead_gen_form_id` |
| Instant form, CRM-qualified | `OUTCOME_LEADS` | `QUALITY_LEAD` | `ON_AD` | `page_id` (required), `lead_gen_form_id` |
| Traffic | `OUTCOME_TRAFFIC` | `LANDING_PAGE_VIEWS` or `LINK_CLICKS` | `WEBSITE` | None needed |
| Post engagement | `OUTCOME_ENGAGEMENT` | `POST_ENGAGEMENT` | `ON_POST` | None needed; add `page_id` if Meta asks |
| Video views | `OUTCOME_ENGAGEMENT` | `THRUPLAY` | `ON_VIDEO` | None needed; add `page_id` if Meta asks |
| Page likes | `OUTCOME_ENGAGEMENT` | `PAGE_LIKES` | `ON_PAGE` | `page_id` (required) |
| Messages | `OUTCOME_ENGAGEMENT`, `OUTCOME_LEADS` or `OUTCOME_SALES` | `CONVERSATIONS` | `WHATSAPP`, `MESSENGER` or `INSTAGRAM_DIRECT` | `page_id` (required) |
| App installs | `OUTCOME_APP_PROMOTION` | `APP_INSTALLS` | `APP` | `application_id`, `object_store_url` (required) |
| Awareness | `OUTCOME_AWARENESS` | `REACH` or `IMPRESSIONS` | Omit | `page_id` |

Notes:

- The optimization goal must suit the campaign's objective. If Meta rejects a combination, look at a working ad set in the same account with `facebook-get-ad-set-details` and copy its goal, destination and promoted object.
- `QUALITY_LEAD` needs CRM feedback connected to Meta. Use it only if the user has that.
- `VALUE` needs purchase events with values, in reasonable volume.
- WhatsApp needs a number connected to the page. Confirm it with the user first.
- Catalog sales aren't covered: the catalog tools aren't enabled. Build those in Ads Manager.

`custom_event_type` values: `PURCHASE`, `INITIATE_CHECKOUT`, `ADD_TO_CART`, `ADD_PAYMENT_INFO`, `ADD_TO_WISHLIST`, `VIEW_CONTENT`, `LEAD`, `COMPLETE_REGISTRATION`, `CONTACT`, `SCHEDULE`, `SUBMIT_APPLICATION`, `START_TRIAL`, `SUBSCRIBE`, `SEARCH`, `FIND_LOCATION`, `CUSTOMIZE_PRODUCT`, `DONATE`, `OTHER`. Pixel stats use the other spelling (`AddToCart`, `InitiateCheckout`), so convert. For a custom conversion, pass `custom_conversion_id` instead.

## Campaign

Campaign budget (CBO):

```json
{
  "name": "<campaign name>",
  "objective": "OUTCOME_SALES",
  "special_ad_categories": [],
  "daily_budget": 8000,
  "bid_strategy": "LOWEST_COST_WITHOUT_CAP",
  "budget_rebalance_flag": true,
  "is_adset_budget_sharing_enabled": true,
  "status": "PAUSED"
}
```

The campaign budget is what makes it CBO. If Meta rejects either of the two flags, leave that flag out and send it again.

Ad set budgets (ABO):

```json
{
  "name": "<campaign name>",
  "objective": "OUTCOME_SALES",
  "special_ad_categories": [],
  "is_adset_budget_sharing_enabled": false,
  "status": "PAUSED"
}
```

`is_adset_budget_sharing_enabled` is required when the campaign has no budget.

## Ad set

ABO example, website sales:

```json
{
  "ad_account_id": "act_<id>",
  "ad_set_name": "Broad - AR",
  "campaign_id": "<campaign id>",
  "billing_event": "IMPRESSIONS",
  "optimization_goal": "OFFSITE_CONVERSIONS",
  "destination_type": "WEBSITE",
  "promoted_object": { "pixel_id": "<pixel id>", "custom_event_type": "PURCHASE" },
  "targeting": {
    "geo_locations": { "countries": ["<ISO code>"], "location_types": ["home", "recent"] },
    "age_min": 25,
    "age_max": 65,
    "locales": [28],
    "targeting_automation": { "advantage_audience": 1 }
  },
  "daily_budget": 4000,
  "bid_strategy": "LOWEST_COST_WITHOUT_CAP",
  "status": "PAUSED"
}
```

For CBO, leave out `daily_budget`, `lifetime_budget` and `bid_strategy`. They belong to the campaign.

Targeting fields to add as needed:

- Regions or cities: `"regions": [{ "key": "<key>" }]`, `"cities": [{ "key": "<key>", "radius": 20, "distance_unit": "kilometer" }]`, inside `geo_locations`.
- Interests: `"interests": [{ "id": "<id>", "name": "<name>" }]`. To require a match in two groups at once, use `flexible_spec`, an array of groups: any match within a group, all groups together.
- Lookalike or retargeting: `"custom_audiences": [{ "id": "<id>" }]`. Exclude customers with `"excluded_custom_audiences": [{ "id": "<id>" }]`.
- Placements: leave them out to use automatic placements, the recommended default. To limit them, use `publisher_platforms` with `facebook_positions` and `instagram_positions`. For Facebook only, set `"publisher_platforms": ["facebook"]`.

### Schedule

- `start_time` and `end_time` in ISO 8601 with the account's UTC offset, for example `2027-02-01T00:00:00+0400`. Leave out `start_time` to start on activation.
- `lifetime_budget` needs `end_time`, on the ad sets even when the budget is on the campaign.
- To run only at certain hours, use a lifetime budget with `pacing_type: ["day_parting"]` and `adset_schedule`: `start_minute` and `end_minute` from midnight, `days` with 0 as Sunday.

### Bids

`facebook-create-campaign` has no bid amount, so caps always go on the ad sets, even with CBO:

- `LOWEST_COST_WITH_BID_CAP` and `COST_CAP`: `bid_amount` in minor units on every ad set.
- `LOWEST_COST_WITH_MIN_ROAS`: `optimization_goal: "VALUE"` and `"bid_constraints": { "roas_average_floor": 20000 }` on every ad set, where 10000 means a ROAS of 1.0, so 20000 is 2.0. If Meta still asks for `bid_amount`, show the user the error before changing the bid.

### European Union

Ads reaching the EU must name who benefits and who pays: `dsa_beneficiary` and `dsa_payor` on each ad set. Ask the user for the legal names.

## Special ad categories

Pass the confirmed category in `special_ad_categories` on the campaign: `HOUSING`, `EMPLOYMENT`, `CREDIT` (financial products), `ISSUES_ELECTIONS_POLITICS`, `ONLINE_GAMBLING_AND_GAMING`. Also set `tune_for_category` on each ad set to the same value. It accepts all of them except gambling.

- **Housing, employment and credit:** Meta restricts targeting, and how much depends on the countries involved. Plan for ages 18 to 65, all genders, no postal codes, a wide radius around cities, few interests and no lookalikes. Use broad only and let the creative do the targeting.
- **Politics and social issues:** the advertiser must be authorized by Meta in that country, with a disclaimer on the page. Ask before building.
- **Gambling and gaming:** needs Meta's written permission for each country. Ask before building.
- Meta may also want the countries the category applies to. `facebook-create-campaign` has no field for this. If it's asked for, set `special_ad_category_country` on the paused campaign with `facebook-update-entity`. If the campaign can't be created at all, have the user create it in Ads Manager, then add the ad sets and ads here.

Declaring no category when one applies can get ads rejected or the account restricted. When in doubt, tell the user and let them decide.

## Errors

Fix the first error in the chain; later ones are usually side effects.

| Error | Cause and fix |
| --- | --- |
| Subcode 2061015, website URL required | The creative has no link. Get the URL, rebuild the creative, then create the ad again. |
| Subcode 1885737, no budget for campaign | ABO campaign sent with a bid strategy. Move it to the ad sets. |
| Subcode 1815148, invalid campaign ID | An earlier create failed, or the ad set used another account. Fix the first error. |
| Incompatible optimization goal | Use a valid row from the objectives table. |
| Age rejected with Advantage audience | Widen the age range or set `advantage_audience` to 0. |
| Video not ready | Videos process for a few minutes after upload. Wait, then retry that creative. |
| Missing permission, or expired or revoked token | The user reconnects Facebook in the JustAd app and approves every permission. |
