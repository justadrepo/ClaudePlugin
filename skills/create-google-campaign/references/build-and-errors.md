# Building, verifying and fixing errors

## Before the first create

Check that the campaign name is free. A duplicate name fails only after the budget has been created, leaving a stray budget behind.

```
SELECT campaign.id, campaign.name, campaign.status FROM campaign
WHERE campaign.name = '<campaign name>' AND campaign.status IN ('ENABLED', 'PAUSED')
```

Look for older campaigns without the EU political advertising declaration, which can block changes across the account:

```
SELECT campaign.id, campaign.name FROM campaign
WHERE campaign.missing_eu_political_advertising_declaration = true
```

If there are any, list them and ask before declaring each with `google_ads_update_campaign`, passing only `campaign_id` and `contains_eu_political_advertising`.

Create tools return resource names. The id is the last part: `customers/123/campaigns/456` is campaign 456. For ads, `customers/123/adGroupAds/789~1011` means ad group 789, ad 1011.

## Search in one call

`google_ads_create_full_campaign`:

```json
{
  "budget": {
    "name": "AC Repair - Search - budget",
    "amount_micros": 80000000,
    "delivery_method": "STANDARD"
  },
  "campaign": {
    "name": "AC Repair - Search",
    "advertising_channel_type": "SEARCH",
    "status": "PAUSED",
    "bidding_strategy": "MANUAL_CPC",
    "network_settings": {
      "target_google_search": true,
      "target_search_network": true,
      "target_content_network": false
    },
    "start_date": "<YYYY-MM-DD>",
    "contains_eu_political_advertising": "DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING"
  },
  "ad_groups": [
    {
      "name": "AC Repair - EN",
      "type": "SEARCH_STANDARD",
      "cpc_bid_micros": 1500000,
      "ads": [
        {
          "headlines": ["<3 to 15, up to 30 characters each>"],
          "descriptions": ["<2 to 4, up to 90 characters each>"],
          "final_urls": ["<landing page URL>"],
          "path1": "AC-Repair",
          "path2": "Riyadh"
        }
      ],
      "keywords": [
        { "text": "ac repair near me", "match_type": "EXACT" },
        { "text": "ac repair service", "match_type": "PHRASE" }
      ]
    }
  ],
  "targeting": { "location_ids": ["<id>"], "language_ids": ["1000"] }
}
```

- `status`, `bidding_strategy`, networks and the EU declaration: always pass them, even where a default exists.
- `target_cpa_micros` and `target_roas` go inside `campaign`, only with the matching strategy.
- `target_search_network` is Google's search partners. For a small or strictly controlled test, set it to false.
- `target_content_network` stays false for Search, or text ads run on display sites.
- `cpc_bid_micros` on the ad group is for `MANUAL_CPC`. Leave it out for automated bidding. A keyword can carry its own `cpc_bid_micros` too.
- With both `start_date` and `end_date`, `amount_micros` is the total for the whole flight.
- Ad groups and ads are created `ENABLED` with no option to change it. The paused campaign is the safeguard.
- No field exists for negatives, excluded locations, sitelinks or callouts. Add them afterwards.

## Search step by step

Use this to finish a partial build, or when the all-in-one tool doesn't fit. Not for campaigns with both dates, which need a total budget.

1. `google_ads_create_budget`: `name`, `amount_micros` (daily), `delivery_method: "STANDARD"`, `explicitly_shared: false`
2. `google_ads_create_campaign`: `name`, `advertising_channel_type`, `budget_id`, `status: "PAUSED"`, `bidding_strategy`, target if needed, `network_settings`, `start_date`, `contains_eu_political_advertising`
3. `google_ads_set_campaign_targeting`: `campaign_id`, `location_ids`, `language_ids`, `negative_location_ids`
4. `google_ads_create_ad_group` per theme: `campaign_id`, `name`, `type: "SEARCH_STANDARD"`, `status: "PAUSED"`, `cpc_bid_micros` for manual bidding
5. `google_ads_create_responsive_search_ad` per ad group: `ad_group_id`, `headlines`, `descriptions`, `final_urls`, `path1`, `path2`, `status: "PAUSED"`
6. `google_ads_add_keywords` per ad group: `ad_group_id`, `keywords`. Keywords have no status option and are live within their ad group.
7. Negatives, sitelinks, callouts

Check each result before the next call. Ad groups and ads created paused here must be enabled at activation as well as the campaign.

## Verify

```
SELECT campaign.id, campaign.name, campaign.status, campaign.primary_status,
       campaign.primary_status_reasons, campaign.bidding_strategy_type,
       campaign.start_date, campaign.end_date, campaign.contains_eu_political_advertising,
       campaign_budget.id, campaign_budget.amount_micros, campaign_budget.total_amount_micros
FROM campaign WHERE campaign.id = <id>
```

```
SELECT ad_group.id, ad_group.name, ad_group.status, ad_group.cpc_bid_micros
FROM ad_group WHERE campaign.id = <id>
```

```
SELECT ad_group.name, ad_group_ad.ad.id, ad_group_ad.status, ad_group_ad.ad_strength,
       ad_group_ad.policy_summary.approval_status, ad_group_ad.policy_summary.review_status,
       ad_group_ad.policy_summary.policy_topic_entries
FROM ad_group_ad WHERE campaign.id = <id>
```

```
SELECT ad_group.name, ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type,
       ad_group_criterion.status, ad_group_criterion.approval_status
FROM ad_group_criterion
WHERE campaign.id = <id> AND ad_group_criterion.type = 'KEYWORD'
```

```
SELECT campaign_criterion.type, campaign_criterion.negative, campaign_criterion.display_name
FROM campaign_criterion WHERE campaign.id = <id>
```

The last query also reads a past winner's locations and languages; add `campaign_criterion.location.geo_target_constant` and `campaign_criterion.language.language_constant` to get their ids.

If the campaign isn't `PAUSED`, pause it at once with `google_ads_update_campaign` and tell the user.

## Partial builds

`google_ads_create_full_campaign` runs in this order: budget, campaign, ad groups one by one, all ads together, all keywords together, then locations and languages. When a step fails, you get an error without the ids already created.

1. Find the campaign by name, then run the verify queries to see what exists.
2. Ads, keywords, and locations with languages are each sent as one batch. One bad item rejects its whole batch, so expect all or none of them. Everything after the failed step is missing too.
3. Fix the cause and complete the rest with the single-step tools on the existing campaign id. It is paused, so this is safe.
4. If no campaign was found, only the budget exists. It costs nothing on its own. Find it, fix the cause, and continue from step 2 of the step-by-step order with its id if it is a daily budget:

```
SELECT campaign_budget.id, campaign_budget.name, campaign_budget.period
FROM campaign_budget WHERE campaign_budget.name = '<budget name>'
```

If the wrong locations or no locations were set, the campaign targets everywhere. Never activate before the criteria are confirmed.

## What the tools can't change later

- Delete a campaign, ad group, ad, keyword, budget or criterion. `google_ads_update_campaign` accepts only `ENABLED` and `PAUSED`. Removal is done in Google Ads and is permanent.
- Edit an ad's text, or a keyword's text, match type, bid or status.
- Remove a location, language or negative.
- Change the total of a flighted budget: `google_ads_update_budget` updates the daily amount.

What can be changed: campaign name, status, bidding, dates and budget link; ad group name, status and bid; ad status; daily budget amount.

## Errors

Read the message; the tools often add the likely fix. Correct the cause and retry once.

| Error | Cause and fix |
| --- | --- |
| `OPERATION_NOT_PERMITTED_FOR_CONTEXT` | Usually a manager account. Recheck `google_ads_get_customer_profile`. If it isn't a manager, look for older campaigns missing the EU declaration |
| `USER_PERMISSION_DENIED` | The Google login connected to JustAd can't access this account directly. Reconnect in the JustAd app with a login that can |
| `CUSTOMER_NOT_ENABLED` | Billing not set up, or the account is suspended or cancelled. Fix in Google Ads |
| `EU_POLITICAL_ADVERTISING_DECLARATION_REQUIRED`, `MISSING_EU_POLITICAL_ADVERTISING_SELF_DECLARATION` | Declaration missing on this campaign or an older one. With the user's agreement, set it through `google_ads_update_campaign`, then retry |
| `CANNOT_SET_DATE_TO_PAST`, or the tool's own start date error | Use tomorrow in the account's time zone. The tool compares with the UTC date, so "today" can fail in the Americas in the evening |
| `DUPLICATE_CAMPAIGN_NAME` | Choose a new name. A budget was already created: reuse it or mention it |
| `TOO_LONG`, or a length validation error | A headline over 30 or description over 90. Shorten it with the user; don't cut it silently |
| `RESOURCE_NOT_FOUND` | The id belongs to another account. Check the advertiser |
| `PERMISSION_DENIED` on keyword tools, `DEVELOPER_TOKEN_NOT_APPROVED` | Volume data not available. See the last section of the keyword reference |
| `RESOURCE_EXHAUSTED` | Google's daily quota is used up. Stop and continue later |
| Policy violation on an ad or keyword | Show the reason, propose compliant wording, and resend the whole batch without the problem item |
| `UNRECOGNIZED_FIELD`, `BAD_FIELD_NAME` | Query mistake. No brackets around conditions, no functions, no `OR`, no joins. Cost is `metrics.cost_micros`, cost per conversion is `metrics.cost_per_conversion` |

If the same error comes back after one fix, stop, explain what exists and what is missing, and let the user decide.
