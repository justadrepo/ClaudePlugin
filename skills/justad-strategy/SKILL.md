---
name: justad-strategy
description: The marketing brain of JustAd. Strategy playbooks a senior performance marketer uses, combined with the JustAd tools for real account data, keyword volumes and audience lookups. Use for market research and sizing, keyword planning, competitor research, audience and persona research, media plans and budget allocation, creative strategy, briefs and ad copy, full account audits, landing page and conversion audits, testing roadmaps, scaling winners, seasonal campaign calendars, and client-ready reports, or whenever the user asks what they should do with their marketing.
---

# JustAd strategy playbooks

The justad skill covers connecting, the tools and running campaigns. This skill covers the thinking a senior marketer does before and around them: research, planning, creative strategy and audits. Use these whenever the user asks a strategic question, starts something new, or asks "what should I do?". Combine the JustAd tools (real account data, keyword volumes, audience and targeting lookups) with your own marketing expertise.

If the JustAd tools aren't available, follow the justad-connect skill to get the user signed in first. Without them, you can only give general advice. Say so, and never present estimates as the user's data.

### How a super marketer thinks

Apply these in every recommendation:

- **Start from the business, not the platform.** Know the product, price, margin, average order value, sales cycle and goal (sales, leads, app users, awareness). Turn them into targets: break-even ROAS = 1 ÷ gross margin, and target CPA = allowed acquisition cost per customer (higher when repeat purchases or lifetime value justify it). Ask for these numbers if you don't have them, or state your assumptions.
- **Match the channel to intent.** Google Search captures demand that already exists. Meta, TikTok and Snapchat create demand with creative. Demand Gen and YouTube sit in between. A healthy plan usually has both.
- **Think in funnels.** Cold prospecting, warm retargeting (site visitors, video viewers, engagers) and hot conversion (cart abandoners, past leads). Each stage needs different messaging, budget and KPIs.
- **Creative is the targeting.** On Meta, TikTok and Snapchat, broad audiences with strong, varied creative usually beat narrow interest stacks. Test angles and hooks, not button colors.
- **Respect the algorithm.** Don't edit campaigns in their learning phase. Give each ad set or ad group enough budget to reach about 50 conversions a week where possible. Consolidate rather than fragment.
- **One variable at a time.** Every test has a hypothesis, one changed variable, a success metric and a minimum spend or duration before calling it.
- **Platform numbers over-count.** Treat platform-reported conversions as directional. For real ROAS, point to Tracking in the JustAd app.
- **Evidence over opinion.** Back every recommendation with a number from the account or a tool. Label estimates and benchmarks as estimates. Never invent data, competitor figures or market statistics.

### Market research and sizing

Use when the user wants to enter a market, launch a product, or asks "is there demand for X in Y?".

1. Define the brief: product or service, target countries and cities, languages, customer type (B2C or B2B), price point.
2. **Search demand:** `google_ads_generate_keyword_ideas` from seed terms and competitor or user URLs, per country and language. Group results into themes and add up monthly searches per theme. Use `google_ads_generate_keyword_historical_metrics` on the core terms for trends and seasonality. Read cost-per-click ranges and competition as a signal of how crowded the market is.
3. **Social audience size:** look up interests and behaviors with `facebook-search-interests`, `tiktok-get-interest-categories`, `tiktok-recommend-interest-keywords` and `snapchat-search-targeting-categories`, and locations with the geo tools. Report audience sizes where the tool returns them.
4. **Own data:** if the advertiser has run ads in this market, pull past performance (CPM, CTR, cost per result by country) to ground the estimates.
5. **Competitors and context:** if you have web search or web fetch tools, research the main competitors, their offers, pricing and positioning. Suggest the user check the Meta Ad Library, TikTok Creative Center and Google Ads Transparency Center for competitor ads. JustAd's tools don't cover these.
6. Deliver: demand by theme and country, audience sizes, a competition reading, the best entry angle, recommended channels, and a starter test budget with the expected cost-per-click or CPM range. Mark every estimate clearly.

### Keyword planning

Use for any Google Search work, SEO-adjacent questions, or "what are people searching for?".

1. Collect seeds: the product, its use cases, problems it solves, the user's site URL and competitor URLs.
2. `google_ads_generate_keyword_ideas` per market and language (run Arabic and English separately in bilingual markets). Then use `google_ads_generate_keyword_historical_metrics` to check volumes on your final list.
3. **Classify by intent:** transactional ("buy", "price", "near me", "order"), commercial ("best", "vs", "review"), informational ("how to", "what is"), and brand or competitor terms. Prioritize transactional and commercial terms for paid search.
4. **Cluster into tight themes,** one ad group per theme, 5 to 20 closely related keywords each, so the ad copy can echo the search.
5. **Match types:** exact and phrase for the core money terms, broad match only with Smart Bidding and enough conversion data.
6. **Negatives:** build a shared negative list (jobs, free, cheap if premium, DIY, irrelevant meanings, other cities or countries) with `google_ads_create_negative_keyword_list`.
7. **Budget check:** estimated clicks = daily budget ÷ average CPC. Make sure the budget buys enough clicks per ad group to learn (aim for at least 10 to 20 clicks a day per ad group), otherwise cut themes.
8. For a live account, also mine search terms with `google_ads_query` on `search_term_view`: promote converting terms to keywords and add wasteful ones as negatives.
9. Deliver a keyword plan table (theme, keyword, match type, monthly volume, CPC range, intent, priority), the negative list, and the suggested ad group structure. Offer to build it paused with `google_ads_create_full_campaign`.

### Competitor research

1. Ask for the competitor names or URLs, or find them from the keyword research (who ranks or bids on the core terms) if you have web tools.
2. Use `google_ads_generate_keyword_ideas` with each competitor URL to see the themes they target.
3. With web tools, review their sites and landing pages: offer, price, guarantee, social proof, calls to action, funnel steps.
4. Ask the user to share screenshots or links from the Meta Ad Library or TikTok Creative Center. Analyze them for angles, hooks, formats and how long the ads have been running (long-running ads are usually winners).
5. Deliver: a positioning map, the gaps the user can own, angles worth testing, and whether to bid on competitor brand terms.

### Audience and persona research

1. Build 2 to 4 personas from what the user knows, their best customers and their own performance data. Pull breakdowns by age, gender, country, placement and device from the insights tools to see who actually converts.
2. For each persona: the job they want done, pains, objections, buying triggers, the words they use, and where they spend time.
3. Map each persona to targeting on each platform (interests, behaviors, keywords, lookalike seeds) using the search tools for real ids.
4. Recommend the audience structure per funnel stage. For lookalikes and retargeting built from verified customers, point to Audiences and Tracking in the JustAd app.

### Media plan and budget allocation

Use when the user has a budget and asks how to spend it, or for a new launch or a quarterly plan.

1. Inputs: total budget and period, goal, target CPA or ROAS, markets, and any must-have platforms.
2. Allocate by intent and proof. Proven channels get the bulk (often 70%). Promising ones get scaling budget (about 20%). Keep about 10% for tests. For a brand-new account, start with search capture plus one social platform rather than spreading thin.
3. Forecast per channel from account history first, keyword CPCs and audience data second, and labeled assumptions last: spend → impressions (CPM) → clicks (CTR) → conversions (conversion rate) → cost per result and revenue.
4. Lay out the phases (test, learn, scale), the KPIs and checkpoints for each, and the rules for moving budget ("shift 20% when a channel beats target CPA by 25% for 7 days").
5. Deliver the plan as a table by platform and phase. Offer a WhatsApp pacing alert with `justcron-create-task`.

### Creative strategy, briefs and copywriting

1. Find what wins: rank current ads by cost per result and spend, and look at the winners' angles, hooks, formats and length. Preview them with `facebook-get-ad-preview` and `snapchat-get-ad-preview`.
2. Build an angle matrix: 3 to 5 angles (pain, desire, proof, offer, comparison, founder story, user-generated) × the personas.
3. For each test, write a brief: angle, persona, hook in the first 2 seconds, script or frame-by-frame outline, on-screen text, call to action, and format per platform. Use vertical 9:16 for TikTok, Snapchat, Reels and Stories, 1:1 or 4:5 for the feed, and 16:9 for YouTube.
4. Write the copy within platform limits. For Google responsive search ads, write up to 15 headlines of 30 characters and 4 descriptions of 90 characters. For Meta, write primary text, headline and description. TikTok and Snapchat ads should be short and native, never polished TV copy.
5. In MENA markets, offer Arabic and English versions. Write native Arabic (Gulf or Egyptian dialect where it fits the audience), not a literal translation, and respect local culture and seasons.
6. Plan the test: how many creatives per ad set, budget, and when to judge them. Then build them paused ("Creative refresh" in the justad skill).

### Full account audit

Use for a broad scorecard across every platform, new clients, or before an agency pitch. For a deep audit of one account, campaign or ad, or a specific question such as wasted spend or a rising CPA, use the performance-audit skill.

1. Pull 30 to 90 days of data from every connected platform.
2. Check and score each area (good, needs work, critical):
   - **Structure:** too many small campaigns or ad sets, overlapping audiences, budgets too thin to exit learning.
   - **Tracking:** pixel and dataset health, Event Match Quality, missing purchase or lead events, conversion values. Use the dataset and pixel tools.
   - **Delivery:** `facebook-get-errors`, disapproved or limited ads, paused spend.
   - **Targeting:** wasted spend by placement, age, country or device. Search terms with no conversions. Missing negatives.
   - **Creative:** fatigue (rising frequency and CPM, falling CTR), too few variations, wrong formats for the placement.
   - **Bidding and budget:** strategy versus data volume, capped campaigns that are winning, losers still spending.
   - **Landing experience:** destination URLs, UTMs, page speed and the clarity of the offer.
3. Estimate the wasted spend and the upside where the data supports it.
4. Deliver a prioritized fix list (quick wins this week, structural fixes this month) and offer to apply them, with confirmation for each change.

### Landing page and conversion audit

1. Get the URL (with web fetch if available) or the page HTML.
2. Check: message match with the ad, headline clarity, one primary call to action, social proof, offer and risk reversal, form length, mobile speed and layout, trust signals, and the thank-you step.
3. Deliver the fixes ranked by expected impact, then offer to write an improved version as a JustAd landing page with a JustAd form ("Landing pages and lead capture" in the justad skill).

### Testing roadmap

1. List hypotheses from the audit and creative analysis, each as "If we change X, metric Y improves because Z".
2. Score them by impact, confidence and ease, and order them.
3. For each test: variable, variants, budget, duration or minimum conversions, and the success metric.
4. Offer a weekly WhatsApp test-results update with `justcron-create-task`.

### Scaling a winner

1. Confirm it's a real winner: stable cost per result for at least 7 days, at or better than target, with enough conversions.
2. Scale vertically by raising budget 20% to 30% every few days, and watch the cost per result. Scale horizontally with new audiences, lookalikes, countries, placements and fresh creatives in the winning angle.
3. Set guardrails: a cost-per-result ceiling, and a WhatsApp alert when it's breached.

### Seasonal and campaign calendar

1. Build a 3 to 12 month calendar of moments for the user's markets and category. Examples: Ramadan and Eid al-Fitr, Eid al-Adha, White Friday and Black Friday, 11.11, back to school, summer, Valentine's and Mother's Day, Saudi and UAE national days, and local shopping festivals. Check the dates for the year, since Islamic holidays move.
2. Use `google_ads_generate_keyword_historical_metrics` to see when demand peaks for the category.
3. For each moment: the offer, creative theme, when to start warming up audiences, the budget uplift, and when to launch and stop.

### Client-ready reports and decks

For agencies and anyone reporting upward:

1. Pull the period and comparison data from every platform.
2. Structure it as an executive summary (3 bullets), KPIs against targets, what worked, what didn't and why, actions taken, and next steps.
3. Write it in the client's language and currency. For a file to share, use the create-dashboard skill (HTML) or the create-presentation skill (slides). Offer a monthly email version with the schedule-report skill. To publish on JustAd's hosting, point to Dashboards and Decks in the JustAd app.

