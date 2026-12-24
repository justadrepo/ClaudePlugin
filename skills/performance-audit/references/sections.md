# Section details

Read only the entries you will render. "KPI" means the main KPI for the objective. Thresholds here override the general verdict rule in SKILL.md, but the significance rules there always apply. Unless noted, "spread" is the worst bucket ÷ the best bucket on the KPI, counting only buckets above the minimum spend.

Contents: Snapshot, Trend, Funnel, Format, Days, Hours, Demographics, Placement, Geography, Entities, Frequency, Device, Audience type, Language, Keywords.

## Snapshot

Table: the main KPI and 3 to 5 supporting ones, with current value, bar, distance from the bar, previous value and change. For Mixed accounts, one table per goal.

- Healthy: all at or above the bar, none down 10% or more.
- Watch: 1 or 2 miss the bar, or one moved 10% or more the wrong way.
- Fix: 3 or more miss, or the main KPI moved 25% or more the wrong way.

## Trend

Daily KPI for both windows (weekly rows beyond 14 days). Name the one or two days that moved 25% or more from the day before and had real spend, with what else changed that day. Compute window averages from totals (total spend ÷ total results), never as an average of daily CPAs.

- Healthy: flat or better.
- Watch: up to 15% worse.
- Fix: 15% or more worse.

## Funnel

Use the expected funnel for the objective. Show count, rate from the previous step and drop. Skip it if fewer than two steps have data. A step that shows zero while the steps before it have volume stays in the table as "0, not firing": that gap is the finding, and usually a tracking fault.

| Objective | Flag the step when the drop is above |
| --- | --- |
| Sales | Page view to cart 95%, cart to checkout 50%, checkout to purchase 50% |
| Leads | Page view to lead 95%, or link click to lead 90% for native forms |
| Traffic | Link click to page view 35% |
| Installs | Click to install 90% |

Usual causes, to state as hypotheses: clicks to page views (slow page, accidental clicks, pixel not loading), page to cart (weak match with the ad, price, irrelevant traffic), cart to checkout (shipping cost, forced account creation), checkout to purchase (payment failure, missing local payment methods, trust), page to lead (form too long, unclear offer).

If a later step is larger than an earlier one, the events are duplicated or missing. Report it as a tracking issue and do not compute rates across it.

- Healthy: no flagged step.
- Watch: one.
- Fix: two or more, or fewer final events than the volume floor (5 purchases, 20 leads, 30 installs) when the spend should have bought more.

## Format

Skip if only one format spent. Per format: number of ads, spend, spend share, KPI, link CTR, and hook rate for video. Add ROAS for sales, and CPM plus hook rate for awareness.

Few ads per format means you are comparing ads, not formats. Below 3 ads a side, call it a hint and suggest a test.

- Healthy: all within 25% of the average.
- Watch: one format 50% or more worse.
- Fix: one format 100% or more worse with 20% or more of spend.

A format between 25% and 50% worse is Healthy with a note.

## Days

Needs 7 days or more, ideally 14, so each weekday appears at least twice. Table: weekday, spend share, results, KPI. Then weekend against weekday.

Weekend convention: work it out from the account's timezone and target countries, state it, and let the user correct it. Friday and Saturday in Saudi Arabia, Kuwait, Qatar, Bahrain, Oman, Egypt, Jordan and Israel. Saturday and Sunday in the UAE (since 2022) and most other countries. In India and parts of South Asia often Sunday only. If the account targets countries with different weekends, ask.

- Healthy: weekend within 15% of weekday.
- Watch: 15% to 40% worse, or worse than that on under 15% of spend.
- Fix: 40% or more worse with 15% or more of spend.

People often click on one day and buy on another, so recommend trimming a day before switching it off.

## Hours

Needs 7 days. From 14 days, show weekday by hour where the platform supports it. Otherwise one curve of 24 hours. Group hours into blocks of 3 or 4 when conversions are thin. Name the best and worst range with spend share.

- Healthy: best to worst gap under 30% of the average KPI.
- Watch: 30% to 60%, or more on little spend.
- Fix: 60% or more, with 20% or more of spend in the worst quarter of hours.

Hour schedules on Meta need a lifetime budget. Automated bidding already moves spend between hours, so test a schedule before making it permanent.

## Demographics

Age by gender where available (Google gives them separately). Per bucket: spend share, results, KPI. Keep "unknown" as its own row. Skip for awareness unless the lens is Audience.

- Healthy: spread under 1.5.
- Watch: 1.5 to 2.5, or more on a small bucket.
- Fix: 2.5 or more with 15% or more of spend in the worst bucket.

Before recommending an exclusion, check that the bucket is not simply getting a different placement or creative. On broad, automated targeting prefer new creative for the winning group over hard exclusions.

## Placement

Per placement: spend share, KPI, link CTR. Top 6, the rest as "Other". On Google use the network split, and for Display and Video list the worst sites, apps and channels. On Snapchat there is no placement data.

- Healthy: spread under 1.5.
- Watch: 1.5 to 2.5, or more on a small placement.
- Fix: 2.5 or more with 15% or more of spend in the worst placement.

Audience Network, search partners and mobile game apps often bring cheap clicks of poor quality. Judge them on conversions and page view rate, never on CPC.

## Geography

Skip if only one country is targeted. Top 10 countries plus "Other": spend share, results, KPI.

- Healthy: no country above 1.5 times the average CPA.
- Watch: one at 1.5 to 2.5 times.
- Fix: any at 2.5 times or more with 10% or more of spend.

Different countries can have different order values. Use ROAS where there is revenue. Typical fix: give the outlier its own campaign or ad set with its own budget, or exclude it.

## Entities

One level below the scope: campaigns for an account, ad sets or groups for a campaign, ads for an ad set. For several campaigns, the picked ones side by side. Skip for a single ad. The Creative lens goes to ads, the Audience and Placement lenses to ad sets, the Keyword lens to ad groups.

Table: name, status, spend, spend share, results, KPI, change, and a verdict. Top 12 by spend, the rest as "Other". Cover both ends: which few entities carry most results, and which spend without results. In Mixed accounts, rank within each goal.

- Healthy: nothing over 10 times the average CPA and no entity with 5% or more of spend and zero results.
- Watch: one entity over 10 times the average, or zero results on 5% to 15% of spend.
- Fix: two or more over 10 times the average, or one with over 15% of spend and zero results.

Always list entities at 2 times the average or more, even when the section is Watch, because they are partial waste.

By lens:

- Waste: rank by wasted amount, not by share or CPA.
- Winners: rank by results × efficiency, and show the headroom signal: budget fully spent each day, impression share lost to rank or budget, low frequency, small spend share.
- Week over week: rank by absolute contribution to the change. Include entities that were paused or launched between the windows, since they often explain the move.

Structure notes worth raising in General audits: several ad sets with the same audience competing, budgets too thin to reach about 50 conversions a week, and winners capped while losers spend.

## Frequency

Skip for traffic and engagement unless frequency is above 6. Use the threshold for the objective from SKILL.md. Show frequency, CTR and CPM over time.

- Rising frequency with falling CTR is creative fatigue: refresh the creative.
- Rising frequency with steady CTR means the audience still tolerates it: watch.
- Rising CPM with steady CTR points to auction pressure or a narrow audience, not fatigue.

Verdict:

- Healthy: below the threshold throughout.
- Watch: crossed it, CTR holding.
- Fix: above it, and CTR down 15% or more against the previous window.

Frequency grows with window length, so compare windows of equal length only. A daily figure is not comparable with the threshold, which applies to the whole window.

## Device

Per device: spend share, KPI, conversion rate. Snapchat gives only phone makes, TikTok only operating system.

- Healthy: spread under 1.5.
- Watch: 1.5 to 2.5, or more on a small device group.
- Fix: 2.5 or more with 15% or more of spend on the worst device.

If mobile has a normal CTR and a poor conversion rate, look at the mobile page and checkout first.

## Audience type

Mainly Meta, one campaign, Detailed depth, or the Audience and Winners lenses. Classify each ad set from its targeting:

- **Broad:** Advantage+ audience on, or no interests and no custom audiences.
- **Lookalike:** includes an audience named or described as a lookalike.
- **Retargeting:** includes site visitors, customers, engagers or video viewers.
- **Interests:** detailed targeting without the above.

If the audience names don't make it clear, ask or label it "custom audience, type unknown". Verdicts as in Entities, applied to the types. Retargeting almost always looks cheapest because it harvests demand that prospecting created. Do not recommend moving the budget there on CPA alone: check its size and frequency.

## Language

Only when ad sets target two or more languages. Per language: spend share and KPI.

- Healthy: spread under 1.5.
- Watch: 1.5 to 2.5, or more with a small loser.
- Fix: 2.5 or more with 30% or more of spend on the weaker language.

Ask whether the weaker language has its own native creative and landing page before calling it an audience problem.

## Keywords

Google Search campaigns only. Performance Max, Display, Video, Demand Gen and App campaigns have no keywords: name them, say they are not covered, and continue. Skip for a single ad.

State the campaign's bid strategy first, because it decides how to judge. With several strategies, judge each keyword by its own campaign.

| Strategy | Judge keywords on |
| --- | --- |
| Manual CPC, Maximize Clicks | CTR for the match type, CPC against the ad group average, quality score, first-page bid |
| Target CPA, Maximize Conversions | CPA against the target or campaign average. Low CTR alone is not a fault |
| Target ROAS, Maximize Conversion Value | Value ÷ cost against the target or campaign average |
| Target Impression Share | Impression share against the target. High CPA is accepted |

If the objective is awareness, judge on impression share and impressions instead of CPA.

### Lead finding

The first that applies: a keyword with real spend and no conversions, a converting keyword losing 30% or more of impressions to rank, 20% or more lost to budget across Search, a high-spend keyword with a low quality score, the top converter.

### Two tables

**Best performers** (by the KPI the strategy cares about) and **Worst performers** (by spend, with zero conversions, over 2 times the average CPA, or under 0.5 times the target ROAS). Rows per table: Quick 5, Standard 8, Detailed 12.

Columns: keyword, match type, spend, clicks, CTR, CPC, conversions, CPA or ROAS, impression share, lost to rank, quality score, verdict. Drop columns that come back empty. A keyword that wins in one ad group and wastes in another goes in the worst table with a note. If there are no real winners or losers, say so instead of filling the table.

Then one line on concentration: how few keywords bring most conversions, and how few cause most waste.

### Keyword verdict

Rarely served keywords are dormant, neither waste nor winners: leave them out. Leave out paused ones too.

- **Healthy:** at or better than the average on 2 or more conversions, quality score 6 or more, under 25% lost to rank.
- **Watch:** CPA 1.5 to 2.5 times the average, or ROAS 0.5 to 1.0 times, or quality score 4 or 5, or 25% to 50% lost to rank while converting, or below first-page bid on manual bidding, or only 1 or 2 conversions.
- **Fix:** zero conversions over 14 days or more with enough spend to expect some, or CPA over 2.5 times on 3 or more conversions, or ROAS under 0.3 times, or quality score 3 or less, or broad match CTR under 0.5% on more than 1,000 impressions with manual bidding, or disapproved.

Between bands, use the nearer milder verdict. CTR guide for manual bidding only (rule of thumb): exact 2% or more (3% to 5% for brand), phrase 1.5% to 3%, broad 1% to 2%.

### Impression share (Standard and Detailed)

From campaign rows: won, lost to rank, lost to budget, weighted by spend, not a simple average. The two losses need different fixes: rank means bids or quality score, budget means more budget or moving it from weak campaigns. Say what share of spend has no data.

### Search terms and n-grams (Standard and Detailed)

Usually the highest-yield part: keywords are what the user bid on, search terms are what people typed.

1. Take terms with zero conversions that matched through broad, phrase or near-phrase, and are not already excluded. Remove any already blocked by campaign, ad group or shared-list negatives.
2. List the top 8 by spend.
3. Split all wasted terms into 1, 2 and 3-word groups, ignoring filler words, in every language present. Add up spend per group and show the top 5: group, wasted spend, number of terms, scope, match type.
4. Before recommending a group, check that no converting search term contains it. If one does, narrow it or use exact match.

Use campaign level for terms that are never relevant (free, jobs, salary, meaning), ad group level when it depends on the theme. Recommend phrase or exact negatives, not broad.

### Quality score (Standard and Detailed)

For the 3 worst keywords with a score of 5 or less and real spend, name the below-average component:

- Expected CTR: rewrite the ad copy.
- Ad relevance: split the ad group by theme, or put the keyword's intent in the headlines.
- Landing page experience: faster page, or one that matches the query.

### Brand and non-brand (Standard and Detailed)

Take the brand word from the account and campaign names, and ask if it is unclear. Compare conversions, CPA and spend share. Brand usually looks far cheaper and flatters the average, so non-brand shows the real cost of acquisition. Skip if brand is under 5% of spend. If it is over 60%, say the account mostly harvests existing demand.

### Match types (Detailed)

CPA and spend share per match type. With manual bidding, a clear gap supports moving to exact and phrase. With automated bidding, raise it only if the gap is large.

### Overlap (Detailed, several campaigns)

The same keyword with 5% or more of spend in two ad groups or campaigns. Recommend keeping one home and adding a negative in the other.

### Section verdict

- **Healthy:** no Fix keywords, at most 2 Watch, under 25% lost to rank, nothing disapproved.
- **Watch:** 1 or 2 Fix keywords under 10% of Search spend, or 25% to 50% lost to rank, or over 20% lost to budget, or 3 or more keywords with a score of 4 or less.
- **Fix:** 3 or more Fix keywords, or one with 10% or more of spend, or 15% or more of Search spend wasted, or over 50% lost to rank, or a disapproved keyword that used to spend.

### Order of keyword actions

When this section is Watch or Fix, order the Google quick wins like this:

1. N-gram negatives.
2. Single keyword or search term negatives. If the keyword itself is irrelevant, pause it.
3. Fix disapproved keywords.
4. Raise bids or quality on converting keywords losing 30% or more to rank.
5. Move budget to converting campaigns losing 20% or more to budget.
6. Raise or pause keywords below first-page bid, when there are 3 or more (manual bidding).
7. Resolve overlaps.

With automated bidding there is no keyword bid to raise: loosen the CPA or ROAS target slightly, or improve quality.
