---
name: create-google-campaign
description: Build a new Google Ads campaign with the JustAd tools, from goal and landing page to a paused campaign ready for review. Covers Search (keywords checked against real volumes and CPC, responsive search ads, negatives, sitelinks) and Demand Gen (YouTube, Discover, Gmail) end to end, and prepares a build sheet for Performance Max, Shopping, Display and App, which are finished in Google Ads. Offers a quick path (drafted for you) and a detailed path. Use for "create a Google campaign", "launch Google ads", "new Search campaign", "run ads on Google", "YouTube ads", "Demand Gen", "Performance Max". Not for auditing or fixing existing campaigns (use performance-audit), keyword or media planning without a build (use justad-strategy), or other platforms (use create-facebook-campaign, create-tiktok-campaign or create-snapchat-campaign).
---

# Create a Google Ads campaign

Get facts from the account before asking questions, back every recommendation with a number or say it is an estimate, and create nothing until the user approves the full plan.

Google calls them ad groups, not ad sets.

Reference files, read only when needed:

- [references/keyword-research.md](references/keyword-research.md): before choosing keywords for a Search campaign.
- [references/demand-gen.md](references/demand-gen.md): when the campaign type is Demand Gen.
- [references/other-channels.md](references/other-channels.md): when the user wants Performance Max, Shopping, Display, App or classic Video.
- [references/build-and-errors.md](references/build-and-errors.md): before creating anything, and whenever a call fails.

## What can be built here

| Type | Here | Must be finished in Google Ads |
| --- | --- | --- |
| Search | Everything: budget, campaign, ad groups, ads, keywords, negatives, locations, languages, sitelinks, callouts | Nothing required. Optional extras are listed in stage 3 |
| Demand Gen | One ad group and one ad per campaign (video, image or carousel), channels, locations, languages | Audiences, age and gender, extra ads |
| Display | Empty campaign and ad group | All ads, audiences |
| Performance Max | Empty campaign and budget at most | Asset groups (images, video, text, audience signals) |
| Shopping | Nothing useful: the tools can't set the Merchant Center account, which is fixed when the campaign is created | The whole campaign |
| App, classic Video | Nothing | The whole campaign. For YouTube, offer Demand Gen instead |

Say this plainly as soon as the user picks a type that can't be completed here, before collecting anything else. Then offer the choice: switch to Search or Demand Gen, or get a build sheet to finish it in Google Ads.

## Stage 0: Account check

1. If the tools aren't available, follow the justad-connect skill. Otherwise call `justad_list_advertisers` and confirm the advertiser. Switch with `justad_switch_advertiser` if needed.
2. Call `google_ads_get_customer_profile`. It returns the account every Google tool acts on: id, name, currency, time zone, status, and whether it is a manager or test account.
3. Act on the result:

| Result | Do |
| --- | --- |
| Not a manager, status `ENABLED` | Continue. Tell the user the account name, currency and time zone in one line |
| `customer.manager` is true | Stop. Campaigns can't be created on a manager account |
| Status is not `ENABLED` | Stop. Billing or account status must be fixed in Google Ads first |
| Test account | Warn that its ads never serve. Ask whether to continue |
| Wrong account | Stop. See below |

The Google account comes from the JustAd connection. No tool takes a customer id or a manager (login customer) id, so you can't pick another account from the chat. `google_list_accessible_customers` shows which accounts the connected login can see. Use it to find the client account the user meant, then ask them to select that account in the integrations area of the JustAd app, or switch to the advertiser it belongs to. If a client account is only reachable through a manager and calls return a permission error, the Google login used in JustAd needs direct access to that client account.

## Stage 1: Quick or detailed

Ask once, unless the user's message already answers it:

- **Quick** (recommend by default): you infer everything you can, then show one full draft with the source of each value. The user confirms or edits.
- **Detailed**: you go through each stage and the user decides, with your recommendation first.

In both paths:

- Read the user's opening message first and never ask again for anything already in it.
- Batch related questions into one message. If the client has an interactive question tool, use it; otherwise a short numbered list with a recommended option.
- The user always confirms the landing page, the keywords and the ad copy. Never choose those silently.

### What the quick path infers

| Field | Take it from | If there is no history |
| --- | --- | --- |
| Campaign type | The type used by at least half of the last 90 days' campaigns, if it fits the goal and landing page | Search for sales, leads and traffic. Ask if signals conflict |
| Industry | Themes Google extracts from the landing page, past campaign names | Ask in one line |
| Locations, languages | The best past campaign's criteria | The country suggested by the business, the account's time zone and currency, and the page's own language. Mark it as a guess to confirm |
| Structure | The best past Search campaign | One ad group, 8 to 15 keywords |
| Bidding | Goal, then the conversion check in stage 6 | `MANUAL_CPC` for Search |
| Budget | Median daily spend of past winners | Keyword bids, stage 7 |
| Schedule | Starts tomorrow in the account's time zone, no end date | Same |
| EU political ads | Not political | Same. Show it in the plan |

A past winner is a campaign with conversions at an acceptable cost, meaning at or below the user's target or the account median. If one field can't be inferred, ask about that field only and stay on the quick path.

## Stage 2: Goal, campaign type, landing page

Pull the account history first:

```
SELECT campaign.id, campaign.name, campaign.status, campaign.advertising_channel_type,
       campaign.bidding_strategy_type, metrics.cost_micros, metrics.conversions,
       metrics.cost_per_conversion, metrics.average_cpc, metrics.ctr
FROM campaign
WHERE segments.date DURING LAST_90_DAYS AND campaign.status IN ('ENABLED', 'PAUSED')
ORDER BY metrics.cost_micros DESC LIMIT 50
```

Then settle:

1. **Goal**: sales, leads, website traffic, or awareness.
2. **Campaign type**: Search when people already look for the product (booking, contact and checkout pages). Demand Gen to create demand and reach new audiences with video or images.
3. **Landing page URL**: ask for it before asking about industry. It must be a secure (HTTPS) address. If there is no page, offer the create-landing-page skill.
4. **Business**: infer the industry from the page and history, and confirm in one line ("This looks like residential AC repair. Right?"). Ask for the offer, prices and proof points you will use in copy.

Starting point for bidding:

| Goal | Search | Demand Gen |
| --- | --- | --- |
| Sales | `MAXIMIZE_CONVERSION_VALUE`, or `TARGET_ROAS` with a known target | `MAXIMIZE_CONVERSION_VALUE` |
| Leads | `MAXIMIZE_CONVERSIONS`, or `TARGET_CPA` with a known target | `MAXIMIZE_CONVERSIONS` |
| Traffic | `MANUAL_CPC` or `TARGET_SPEND` (maximize clicks) | Conversion bidding only |
| Awareness | `TARGET_SPEND` | Conversion bidding only |

The Demand Gen tool accepts only conversion strategies. For a pure traffic or awareness goal, say so and offer Search with `TARGET_SPEND`, or a Demand Gen build in Google Ads.

Changing the campaign type later means restarting from here.

## Stage 3: Locations and languages

At least one location and one language are required. Common ids:

- Locations: 2784 UAE, 2682 Saudi Arabia, 2414 Kuwait, 2048 Bahrain, 2634 Qatar, 2512 Oman, 2818 Egypt, 2840 United States, 2826 United Kingdom, 2276 Germany, 2250 France, 2124 Canada, 2036 Australia, 2356 India.
- Languages: 1000 English, 1001 German, 1002 French, 1003 Spanish, 1019 Arabic.

Look up anything else, and every city or region. Never guess an id:

```
SELECT geo_target_constant.id, geo_target_constant.name, geo_target_constant.canonical_name,
       geo_target_constant.country_code, geo_target_constant.target_type
FROM geo_target_constant
WHERE geo_target_constant.name LIKE '%Riyadh%' AND geo_target_constant.status = 'ENABLED'
```

Look up languages the same way on `language_constant` (fields `id`, `name`, `code`). If several places match, let the user pick.

**More than one language.** Language is set on the campaign, not the ad group. Two options for Search:

- One campaign with all languages, and a separate ad group per language with its own keywords and ads. Simpler, and the default. Put the language in the ad group name ("AC Repair - AR").
- One campaign per language, when each needs its own budget or bidding.

Never put two languages in one ad group, and never translate a keyword list. Research each language separately, because people search differently in each. For Demand Gen, build one campaign per language.

**Settings the tools can't change.** Mention the relevant ones in the handoff: "people in" versus "interested in" a location (Google's default includes interest, so local businesses usually want presence only), radius targeting, ad schedule, device adjustments, age and gender, and audiences.

## Stage 4: Structure and keywords (Search)

Follow [references/keyword-research.md](references/keyword-research.md). In short:

1. **Structure:** one ad group per tight theme. One for a new account, at most three per language, and about six in the campaign unless the budget can feed more. Each ad group needs at least 5 keywords; 8 to 15 is a good size.
2. **Collect candidates** from past converting keywords and search terms (`google_ads_query`), the landing page (`google_ads_generate_keyword_ideas` with `page_url`), and your own ideas. In the detailed path, offer up to five competitor pages as extra seeds.
3. **Validate** every candidate with real data in the target country and language. Check your own and the user's ideas with `google_ads_generate_keyword_historical_metrics`. Drop terms with no search volume unless they have already converted in this account or the user insists.
4. **Score, sort and show a table.** Never show a keyword without its data:

| # | Pick | Score | Keyword | Match | Searches/mo | Competition | Top-of-page CPC | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Mark scores of 70 and above as recommended, at most 8 per ad group, and show 20 to 30 rows. The user confirms, removes or adds. Validate additions the same way.

5. **Match types:** `EXACT` and `PHRASE` for core terms. `BROAD` only with conversion bidding and enough conversion data.
6. **Negatives:** past search terms that spent without converting, plus obvious mismatches for the business (jobs, salary, free, DIY, course, meaning). Show what each wasted. If the user wants none, warn once about wasted spend.

If volume data isn't available (the keyword tools return a permission or quota error), carry on with account history and your own ideas, label the list "volumes not verified", and never fill in numbers yourself.

For Demand Gen, skip this stage and follow [references/demand-gen.md](references/demand-gen.md).

## Stage 5: Ads

### Responsive search ads

One ad per ad group, in that ad group's language.

| Field | Count | Limit |
| --- | --- | --- |
| Headlines | 3 to 15, aim for 8 to 15 | 30 characters |
| Descriptions | 2 to 4, aim for 3 to 4 | 90 characters |
| `path1`, `path2` | Optional | 15 characters each |
| `final_urls` | At least 1 | HTTPS |

- Give 3 to 5 numbered options per angle, or a full proposed set plus alternates in the quick path. Tag each with its angle: keyword, benefit, proof, offer, urgency, local.
- Put the ad group's top 2 or 3 keywords into some headlines, not all. Every headline should add something different and make sense in any order.
- Count characters yourself, spaces included, before showing copy and again after edits. Characters in Chinese, Japanese and Korean count double.
- Use only facts the user gave or the page states. No invented discounts, ratings, customer numbers or guarantees.
- No excessive punctuation or capitals; Google disapproves them. Write Arabic natively, not as a translation.
- Finalize copy before building. There is no tool to edit an ad's text afterwards; a change means a new ad and pausing the old one.

### Tracking

Add UTM parameters to the final URLs (`utm_source` set to `google`, `utm_medium` set to `cpc`, `utm_campaign` set to the campaign name) unless the account already uses a tracking template.

### Sitelinks and callouts

Recommend both for Search. Sitelinks: up to 6, `link_text` 25 characters, two optional description lines of 35 (give both or neither), and a real page for each. Callouts: 4 to 6, 25 characters each. They attach to the whole campaign, so in a mixed-language campaign they show to everyone; use one language or split the campaigns.

## Stage 6: Conversions and compliance

### Conversion check

Do this whenever bidding depends on conversions. Which actions exist:

```
SELECT conversion_action.id, conversion_action.name, conversion_action.category,
       conversion_action.type, conversion_action.primary_for_goal
FROM conversion_action WHERE conversion_action.status = 'ENABLED'
```

How many each recorded in the last 30 days:

```
SELECT segments.conversion_action_name, metrics.conversions, metrics.conversions_value
FROM customer WHERE segments.date DURING LAST_30_DAYS
```

| Finding | Do |
| --- | --- |
| A relevant action with 30 or more conversions in 30 days | Keep conversion bidding. Quote the name and count |
| Under 30 | Search: recommend `MANUAL_CPC` until volume builds, or `MAXIMIZE_CONVERSIONS` with no target and a slower learning phase. Demand Gen: `MAXIMIZE_CONVERSIONS` with no target, and warn |
| No conversion values | Don't use `MAXIMIZE_CONVERSION_VALUE` or `TARGET_ROAS` |
| No conversion actions | Search: `MANUAL_CPC` or `TARGET_SPEND`. Demand Gen: stop until one is set up in Google Ads |

In the quick path apply the safer option yourself and flag it in the plan. The tools can't choose a conversion action per campaign: Google optimizes to the account's primary goals. If the wrong action is primary, the user changes it in Google Ads.

### EU political advertising

Google requires this declaration on every new campaign. Pass `contains_eu_political_advertising` explicitly:

- `DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING` for normal commercial campaigns. Show it in the plan, since it is the user's declaration.
- `CONTAINS_EU_POLITICAL_ADVERTISING` if it is political. Stop and tell the user to check Google's rules first, because such ads are heavily restricted in the EU.

Older campaigns without a declaration can block changes across the account. Check with the query in the build reference.

## Stage 7: Budget and schedule

**Recommend a daily budget** from the first source that applies, and say which:

1. Median daily spend of past winning campaigns of the same type.
2. For Search with keyword data: median high top-of-page bid of the chosen keywords × 20 clicks. Example: 1.80 × 20 = 36, so about 40 a day.
3. Otherwise a labeled rule of thumb, converted to the account currency: roughly 30 to 50 US dollars a day per Search ad group, 50 to 100 for Demand Gen.

Then check it: at least 5 times the expected cost per conversion, and enough for 10 to 20 clicks a day per ad group. If it falls short, cut ad groups before spreading thin. Google can spend up to twice the daily budget on a given day.

**Micros.** Every amount sent is in micros: amount × 1,000,000 in any currency (80 → `80000000`). Round budgets to whole units and bids to 0.01. Show both the readable amount and the micros in the plan. `metrics.cost_micros`, `metrics.average_cpc` and `metrics.cost_per_conversion` also come back in micros; the keyword tools return bids both ways.

**Bids and targets:**

- `MANUAL_CPC`: set `cpc_bid_micros` on every ad group, or it will hardly serve. Start between the low and high top-of-page bids of its keywords.
- `TARGET_CPA`: `target_cpa_micros` is required. Optional with `MAXIMIZE_CONVERSIONS`.
- `TARGET_ROAS`: `target_roas` is required, as a decimal (2.0 means 200%). Optional with `MAXIMIZE_CONVERSION_VALUE`.
- Base targets on the account's real results. Too ambitious a target stops delivery.

**Dates** are `YYYY-MM-DD`, in the account's time zone, today or later. Prefer tomorrow, since "today" can already be past for Google or the tool.

- No end date: daily budget.
- Search with both a start and an end date: Google needs a total budget for the whole flight. `google_ads_create_full_campaign` handles it, and `budget.amount_micros` then means the total, not the daily amount. Multiply the daily figure by the number of days, and label it as a total in the plan. Don't build this case step by step: `google_ads_create_budget` makes daily budgets only.
- Demand Gen: the create tool takes no dates. Set them afterwards with `google_ads_update_campaign`, while it is paused.

## Stage 8: Plan and approval

Check before showing the plan:

- Right account, enabled, not a manager. At least one location and one language, with real ids.
- Every Search ad group has 5 or more validated keywords and one complete ad in one language, within limits, with a final URL.
- Bidding fits the conversion check, and required targets or bids are set.
- Budget and dates are valid. The campaign name is unique and follows the account's naming pattern.

Then show everything that will be created:

1. Account, campaign name, type, status paused
2. Bidding, budget (readable and micros, daily or total), schedule
3. Locations and languages with ids, networks
4. Each ad group: final URL, keyword table, bid if manual
5. Each ad's headlines, descriptions and paths
6. Negatives, sitelinks, callouts
7. Conversion action relied on and its 30-day count, EU declaration
8. Warnings, estimates, and anything the user must finish in Google Ads

In the quick path, add the source to every value you inferred ("median of your last 4 Search winners", "guess, no history in this account") so the user can spot mistakes.

Ask: create it paused, change something, or cancel. On a change, redo only that part and whatever depends on it (a new language needs its own keywords and copy; new bidding needs the conversion check), then show the updated plan. Create only on a clear yes to the full plan.

## Stage 9: Create, paused

Payloads are in [references/build-and-errors.md](references/build-and-errors.md). Order for Search:

1. `google_ads_create_full_campaign` with `campaign.status` set to `PAUSED` explicitly. It creates the budget, campaign, ad groups, ads, keywords, locations and languages.
2. Negatives: `google_ads_add_campaign_negative_keywords`, or `google_ads_create_negative_keyword_list` for 20 or more or for reuse. To reuse an existing list, `google_ads_attach_negative_keyword_list`.
3. `google_ads_create_sitelink_asset` and `google_ads_create_callout_asset`, once per item, with `campaign_id`.
4. Excluded locations, if any: `google_ads_set_campaign_targeting` with `negative_location_ids`.

For Demand Gen, upload the images first, then `google_ads_create_demand_gen_campaign` with `campaign.status` set to `PAUSED`.

**About paused status.** Both all-in-one tools always create ad groups and ads as `ENABLED` and offer no way to change that. The campaign's `PAUSED` status is what prevents spending. When building step by step, also pass `status: "PAUSED"` to `google_ads_create_ad_group` and `google_ads_create_responsive_search_ad`, which default to `ENABLED`.

**If a step fails**, stop. The all-in-one tools don't undo earlier steps, and the error doesn't list what was created. Query for the campaign by name, report what exists with ids, fix the cause, and complete the rest with the single-step tools. Running the all-in-one tool again creates duplicates. No tool deletes campaigns or budgets; leftovers are removed in Google Ads.

**Verify** with the queries in the reference: the campaign is `PAUSED`, and counts of ad groups, ads, keywords and criteria match the plan. Report any disapproved ad with its reason. New ads usually show as under review.

## Stage 10: Hand off and activate

Report:

- What was built, with campaign, budget and ad group ids, and that it is paused.
- Why, tied to the numbers you found, and what is left to do in Google Ads.
- What to watch in the first 72 hours: cost per click against the estimate, click-through rate, search terms, impression share, conversions, and Quality Score (aim for 6 or more).
- When to act, with numbers from this account: for example, add negatives after the first search terms report, or review an ad group that has spent three times the target cost per conversion with no conversion. Avoid other edits during the first week or so of learning.

Then ask separately whether to go live. Approval of the plan is not approval to spend. On a clear yes:

1. If ad groups or ads were created paused, enable them with `google_ads_update_ad_group` and `google_ads_update_ad`.
2. Enable the campaign last with `google_ads_update_campaign` and `status: "ENABLED"`.
3. Read it back, and remind the user of the daily or total budget now live.

Offer a check-in after 72 hours, or a daily spend and leads message on WhatsApp through the schedule-report skill.
