# Keyword research for Search campaigns

Run this once per ad group theme and language. Keywords matter more than any other choice in a Search campaign, so the user always sees the data behind each one.

## 1. Mine the account

Run these with `google_ads_query`. Skip them if the account has no Search history. Amounts, including `average_cpc` and `cost_per_conversion`, are in micros. Nested field names in results come back in camel case (for example `metrics.costMicros`).

Keywords that converted (source: winner):

```
SELECT ad_group_criterion.keyword.text, ad_group_criterion.keyword.match_type,
       ad_group_criterion.quality_info.quality_score, campaign.name, ad_group.name,
       metrics.conversions, metrics.cost_per_conversion, metrics.ctr, metrics.average_cpc
FROM keyword_view
WHERE segments.date DURING LAST_90_DAYS
  AND ad_group_criterion.status = 'ENABLED'
  AND metrics.conversions > 0
  AND campaign.advertising_channel_type = 'SEARCH'
ORDER BY metrics.cost_per_conversion ASC LIMIT 100
```

Search terms that converted (source: past query):

```
SELECT search_term_view.search_term, campaign.name,
       metrics.impressions, metrics.clicks, metrics.conversions, metrics.cost_per_conversion
FROM search_term_view
WHERE segments.date DURING LAST_90_DAYS AND metrics.conversions > 0
ORDER BY metrics.conversions DESC LIMIT 200
```

Search terms that wasted money (negative candidates):

```
SELECT search_term_view.search_term, campaign.name,
       metrics.impressions, metrics.clicks, metrics.cost_micros, metrics.conversions
FROM search_term_view
WHERE segments.date DURING LAST_90_DAYS
  AND metrics.impressions > 100 AND metrics.conversions = 0 AND metrics.cost_micros > 0
ORDER BY metrics.cost_micros DESC LIMIT 50
```

Keep only rows that fit this campaign's product. An account may advertise several.

## 2. Get ideas from Google

`google_ads_generate_keyword_ideas`:

| Parameter | Use |
| --- | --- |
| `page_url` | The landing page. Best first seed |
| `keywords` | Up to 20 seed terms in the target language. Can be combined with `page_url` |
| `site_url` | A whole site. Can't be combined with the other two |
| `language_id` | One language per call. Always pass it |
| `geo_target_ids` | The campaign's locations, up to 10 |
| `keyword_plan_network` | `GOOGLE_SEARCH` |
| `page_size` | 50 to 100 |

- Start with the landing page alone: its themes also tell you what the business is.
- For each ad group, call again with 8 to 15 seeds for its theme plus its page. Include one or two broader terms. Reuse earlier results when page and language are the same.
- For a second language, call again with seeds written in that language.
- Fewer than 8 results: drop `page_url`, add 3 to 5 broader terms, and retry once. If still thin, ask the user for terms.

**Competitor pages (detailed path, optional).** Ask for up to five URLs. Call once per URL with `page_url` only, and label results with the competitor's name. If a page returns nothing, say which one; Google probably can't read it. A keyword found on both the user's page and a competitor's is a strong sign. Bidding on competitor brand names is the user's decision: clicks are often costly, and trademark rules limit using the name in ad text.

## 3. Validate the rest

Use `google_ads_generate_keyword_historical_metrics` (same `language_id` and `geo_target_ids`) for every keyword that has no volume data yet: your own ideas, the user's additions, and past winners and queries. One call takes up to 10,000 keywords, so batch them.

Each result's `metrics` has `avg_monthly_searches`, `competition` (`LOW`, `MEDIUM`, `HIGH`: how crowded the paid auction is), `competition_index` (0 to 100), `low_top_of_page_bid`, `high_top_of_page_bid` (account currency, with micros versions), and `monthly_search_volumes` for seasonality. If demand is seasonal, say where the coming months sit.

**Volume filter:**

- Zero or missing volume, from ideas or suggestions: drop. Tell the user how many you removed.
- Zero volume, but it converted in this account: keep, and note "no current estimate, converted here before".
- Under 10 a month from your own ideas: drop.
- User insists on a zero-volume term: keep it, marked "no volume, added at your request".

## 4. Score

Score each candidate from 0 to 100:

```
score = 35 × source + 25 × volume + 20 × competition + 10 × intent + 10 × cost
```

| Part | Value |
| --- | --- |
| source | 1.00 winner. 0.85 past query that converted. 0.70 idea from the user's page. 0.60 competitor page. 0.50 idea from seed terms only. 0.40 added by the user. 0.30 your own idea |
| volume | 1.00 for 1,000 or more a month. 0.75 for 300 to 999. 0.50 for 100 to 299. 0.25 for 10 to 99. 0 below 10 |
| competition | (100 − competition index) ÷ 100. Use 0.5 if missing |
| intent | 1.00 clear buying words (buy, price, near me, book, repair, شراء, سعر, حجز, تصليح). 0.70 names the main product. 0.40 generic but relevant. 0.10 informational (how to, what is, كيف, ما هو) |
| cost | 1.00 if the high top-of-page bid is at or below the account's median CPC, or there is no history. 0.70 up to 1.5 times. 0.40 up to 2.5 times. 0.10 above |

Merge duplicates (same text and match type) and keep the strongest source. Mark 70 and above as recommended, at most 8 per ad group; break ties by volume. The score is a sorting aid, not a forecast. Say so, and overrule it when a term clearly doesn't fit the business.

If the user adds a term scoring under 30, show why and ask whether to keep it.

## 5. Match types

| Keyword | Match type |
| --- | --- |
| Past converting query, up to 5 words | `EXACT` |
| Past converting query, longer | `PHRASE` |
| 1 to 3 words, high competition | `PHRASE` |
| 1 to 3 words, low or medium competition | `EXACT` |
| 4 or more words | `EXACT` |
| Discovery, with conversion bidding and 30 or more conversions a month | `BROAD`, with a strong negative list |

If every pick is a very specific exact term with little volume, add phrase versions of the best ones so the ad group can get impressions.

In the tables write `[exact]`, `"phrase"` and plain broad if the user knows the notation. In the tool, pass the plain text without brackets or quotes and set `match_type`. Keywords can have at most 10 words and 80 characters.

## 6. Present

Before the table, say in one or two lines what the volume and CPC columns mean and that both are Google's estimates. Example rows (illustrative, not real data):

| # | Pick | Score | Keyword | Match | Searches/mo | Competition | Top-of-page CPC | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Yes | 94 | تصليح مكيف الرياض | Exact | 8,100 | Medium | 0.85 to 2.10 | Converted here: 42 in 90 days |
| 2 | Yes | 78 | ac repair near me | Exact | 22,100 | Medium | 0.75 to 2.20 | Your page |
| 3 | No | 44 | hvac maintenance | Phrase | 1,200 | High | 1.80 to 4.50 | Seed idea |

Let the user confirm the recommended set, change picks by number, or add terms. Under 5 keywords in an ad group: warn and offer more, or merge it with another theme.

Afterwards, total the monthly searches of the chosen keywords per ad group and pass their high top-of-page bids to the budget step.

## 7. Negatives

Two sources, shown in one table with the evidence:

- **Past waste**: search terms that spent without converting, with impressions and cost. Suggest `PHRASE`, or `EXACT` when a broader block might hit good searches.
- **Bad fit**: jobs, salary, course, free, DIY, manual, meaning, second hand, or cities not served, adapted to the business and written in each campaign language. Suggest `PHRASE` or `BROAD`.

Rules:

- The tools add negatives to a campaign or a shared list, not to a single ad group. A negative therefore blocks every ad group in the campaign, including other languages.
- Check each negative against the chosen keywords. A negative that matches a keyword stops it from showing.
- Negatives don't stretch to synonyms or plurals, so add the variants you want blocked.
- Fewer than 20 for one campaign: `google_ads_add_campaign_negative_keywords`. 20 or more, or for reuse: `google_ads_create_negative_keyword_list` with `campaign_ids`.

To reuse an existing list, find it and attach it with `google_ads_attach_negative_keyword_list` (`shared_set_id`, `campaign_ids`):

```
SELECT shared_set.id, shared_set.name, shared_set.member_count
FROM shared_set
WHERE shared_set.type = 'NEGATIVE_KEYWORDS' AND shared_set.status = 'ENABLED'
```

## 8. When volume data isn't available

The two keyword tools depend on Google granting JustAd's connection keyword planning access, and on a daily quota. On a permission or quota error, don't retry in a loop, and don't ask the user to fix a token.

- Use converting keywords and search terms, plus your own ideas. Score nothing; order by evidence.
- Put "not verified" in the volume and CPC columns. Never estimate them.
- Offer to wait, or have the user check the list in Keyword Planner inside Google Ads.
- New account with no history either: say clearly that the list is unverified, start with one ad group and a small budget, and review search terms after a few days.
- Use the rule-of-thumb budget, since there are no bids to calculate from.
