# Keyword research for Search

Run once per ad group theme and language.

## Collect

1. **Account history**, 90 days, with `google_ads_query`: converting keywords (`keyword_view`), converting search terms, and terms with cost but no conversions (`search_term_view`). Keep only rows that fit this product.
2. **Google ideas** with `google_ads_generate_keyword_ideas`:
   - `page_url` (landing page first), `keywords` (up to 20 seeds, combinable with `page_url`), or `site_url` alone
   - `language_id` (always, one per call), `geo_target_ids` (up to 10), `keyword_plan_network: "GOOGLE_SEARCH"`, `page_size` 50 to 100
   - Under 8 results: drop `page_url`, add broader seeds, retry once, then ask the user.
   - Detailed path: offer up to five competitor pages, one `page_url` per call.
3. **Your own and the user's ideas.**

## Validate

Check every keyword without volume data using `google_ads_generate_keyword_historical_metrics` (same `language_id` and `geo_target_ids`, up to 10,000 per call). `metrics` has `avg_monthly_searches`, `competition`, `competition_index` (0 to 100), `low_top_of_page_bid` and `high_top_of_page_bid` (account currency, plus micros versions).

Drop zero or missing volume, and your own ideas under 10 a month. Keep, with a label, terms that converted here or that the user insists on.

## Score and show

Score = 35 × source + 25 × volume + 20 × competition + 10 × intent + 10 × cost.

- Source: 1.00 converting keyword, 0.85 converting search term, 0.70 user's page, 0.60 competitor page, 0.50 seeds, 0.40 user, 0.30 your idea
- Volume: 1.00 from 1,000; 0.75 from 300; 0.50 from 100; 0.25 from 10; else 0
- Competition: (100 − index) ÷ 100, or 0.5 if missing
- Intent: 1.00 buying, 0.70 main product, 0.40 generic, 0.10 informational
- Cost (high bid ÷ account median CPC): 1.00 up to 1 or no history, 0.70 up to 1.5, 0.40 up to 2.5, else 0.10

Recommend 70 and above, at most 8 per ad group. It is a sorting aid, not a forecast.

Show 20 to 30 rows with pick, score, keyword, match, monthly searches, competition, top-of-page CPC and source. Say volume and CPC are Google's estimates. The user confirms; validate additions the same way.

## Match types

`EXACT` and `PHRASE` for core terms. `BROAD` only with conversion bidding, 30 or more conversions a month and strong negatives. Pass plain text without brackets or quotes, at most 10 words and 80 characters.

## Negatives

Propose past waste (with cost) and poor fits (jobs, free, DIY) in each campaign language.

- They apply to the whole campaign, all languages, never one ad group. Check that none blocks a chosen keyword.
- They don't cover synonyms or plurals.
- Under 20: `google_ads_add_campaign_negative_keywords`. 20 or more, or for reuse: `google_ads_create_negative_keyword_list` with `campaign_ids`.
- Existing list: find it in `shared_set`, then `google_ads_attach_negative_keyword_list` (`shared_set_id`, `campaign_ids`).

## No volume data

On a permission or quota error, don't loop. Use account history and your ideas unscored, mark volume and CPC "not verified", never estimate them, and use the rule-of-thumb budget.
