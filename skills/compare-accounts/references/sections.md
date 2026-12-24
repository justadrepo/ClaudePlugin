# Report sections

Read this once the data is in. Use the sections for the chosen depth, in this order. "Threshold" means the gap for the chosen lens in SKILL.md. "Primary metric" is the lens's first metric that is comparable for this pair.

If a section fails its check, replace it with one line saying why, and leave it out of the verdict count. If the primary metric is missing on one side, skip the section. On a Mixed lens, show each account's own primary metric and give a winner only for shared metrics.

## Quick, Standard and Detailed

### 1. Headline KPIs

Always shown. A table of spend, impressions, results, and the lens's primary and supporting metrics: account A, account B, gap, better side.

- An account wins if it passes the threshold on the primary metric and is ahead on at least one supporting metric.
- Split axes with no clear primary winner is a tie. Say "across the board" only if one account leads every metric.
- State results against spend: "B spent 22% more for 21% fewer purchases" says more than either number alone.

### 2. Trend

Needs 3 days or more. The primary metric over the window for each account. For long windows show weekly values, plus the best and worst day.

- Describe each as rising, falling or flat, comparing the first and last thirds of the window. Ignore single-day spikes when judging direction.
- An account wins if its average passes the threshold and its trend is flat or improving. If averages are tied, a clearly better trend wins.
- Different currencies: compare direction, not values.
- The last few days can look worse because conversions are still being attributed. Mention it if the decline is only there.

### 3. Funnel

Needs at least two non-zero steps on both sides.

| Lens | Steps |
| --- | --- |
| Sales | Impressions, link clicks, landing page views, add to cart, checkout, purchase |
| Leads | Impressions, link clicks, landing page views, lead (no page view step for instant forms) |
| App installs | Impressions, clicks, install, in-app event |
| Awareness | Impressions, video views at 25%, 50%, 75% and 100% (video only) |
| Traffic | Impressions, link clicks, landing page views |
| Engagement | Impressions, engagements |

- One table per account, or one with step-to-step rates if the steps match. Leave out steps a platform doesn't report. Don't show them as 0.
- Compare step rates and name the step with the largest relative gap. Highlight relative gaps of 30% or more.
- An account wins if its end-to-end rate passes the threshold: final event ÷ impressions, or installs ÷ clicks for apps. If only one side has final events, it wins, with a warning to check tracking on the other.
- Reading the gap: weak click rate points to creative or audience, weak landing page views to page speed or accidental clicks, weak add to cart to offer or message match, weak checkout to price, shipping, payment or trust.
- A step larger than the one before it usually means a tracking fault, not a great funnel.
- Across platforms the steps are defined differently, so compare the shape and mark it as indicative.

### 4. Creative format

Needs two or more formats with spend on both sides. If one account uses a single format, show the other's split for reference and give no winner.

- Table: format, share of spend, primary metric, number of ads.
- An account wins if its best format beats the other's best by the threshold. Ignore formats with under 5% of spend.
- Look for a format that works in one account and is missing or underfunded in the other. This is often the best lesson.
- Across platforms, keep each platform's own format names in separate tables. Don't line up Google responsive ads with Meta video.

### 5. Top campaigns

Whole-account, objective and top-campaign scopes. Skip for one campaign each.

- Two lists: the top 5 by spend (3 for the top-campaigns scope), with share of spend, objective or type, and primary metric.
- An account wins if its best campaign among those with at least 10% of its spend beats the other's by the threshold.
- Note concentration: one campaign with over half the spend is a dependency risk.
- Compare structure too: number of active campaigns, average spend per campaign, and whether budget follows performance.

## Standard and Detailed

### 6. Demographics

Skip on the Awareness lens, or if either side has no rows. Use shares of spend within each account, so budget size doesn't distort the picture.

- Table: top age and gender groups, share of spend and primary metric for each side.
- Google reports age and gender separately, so compare age with age and gender with gender. TikTok's top band starts at 55.
- An account wins if its best group beats the other's best by the threshold. Ignore groups with under 5% of spend.
- If the same group wins on both sides, the finding is stable. If different groups win, the products or creative attract different people, so test before copying.

### 7. Placement

- Same platform: one table of placements with share of spend and primary metric per account, small ones grouped as "Other". The account with the better metric on the largest shared placement wins if it passes the threshold.
- Different platforms: two lists of share of spend, marked not comparable.
- TikTok and Snapchat have no placement breakdown here. Skip the section if either side is one of them.

### 8. Day of week

Needs 7 days or more. With under 14 days each weekday appears once, so call it an indication.

- Table of the seven days with the primary metric for each account.
- Show all seven days and don't assume which are the weekend. It depends on the market: Friday and Saturday in Saudi Arabia, Kuwait, Qatar and Egypt, Saturday and Sunday in the UAE and most other countries. If the accounts' weekends differ, say so before comparing.
- An account wins if its week-long average passes the threshold. The more useful finding is how much each account swings between its best and worst day.

## Detailed only

### 9. Geography

Skip if both accounts run in a single country. If only one runs in several, show that one for reference.

- Top 10 countries per account with share of spend and primary metric.
- Give a winner only on a country in the top 3 of both accounts. Otherwise mark it not comparable and describe the overlap.
- In a shared country, check whether the two accounts could be bidding against each other. If they belong to the same business, that can be the most valuable finding in the report.

### 10. Frequency

Skip on Traffic and Engagement lenses, and wherever reach isn't available at account level (Google search, TikTok, usually Snapchat).

Working saturation levels, as rules of thumb: Sales 3.5, Leads 4.0, App installs 4.5, Awareness 5.5. Above 6 is a concern on any lens.

- Show the frequency for the whole window on each side, plus the daily direction. Daily frequency is always much lower than the window total, so compare only the window total with these levels.
- Both under the level is a tie.
- If one is over it and its CTR is falling, the other wins. That combination suggests creative fatigue. High frequency with steady CTR is something to watch, not a loss.
- If both are over it, the lower one wins if the gap passes 15%.
- Longer windows raise frequency by themselves, so both sides must cover the same dates.

### 11. Device

- Same platform: one table of devices with share of spend and primary metric. The account with the better metric on its main device (half the spend or more) wins if it passes the threshold.
- Different platforms: two lists. Google splits mobile, desktop and tablet, Meta reports device types, TikTok only iOS and Android. Not comparable unless the groups truly match.

### 12. Time of day

Needs 7 days or more, and only where both sides are Meta or Google.

- Group hours into blocks of 3 or 4, in each account's own timezone. Show share of spend and primary metric.
- No winner. Report each account's strong and weak blocks, and only where a block has enough conversions to mean something.

## Turning sections into lessons

| What the section shows | Lesson to consider |
| --- | --- |
| One account's best format is missing or small in the other | Test that format with a similar angle, starting at 10% to 20% of spend |
| Same traffic quality, weaker step after the click | Mirror the stronger account's landing page flow, offer or form length |
| Same top campaign type, very different share of spend | Move budget gradually toward the proven type |
| Many small campaigns against a few well-funded ones | Consolidate so each has enough conversions to learn |
| One saturated, the other with room | Refresh creative or broaden the audience in the saturated one |
| A segment wins in one and is barely tried in the other | Run a separate small test, never a full copy of the targeting |
| Tracking looks broken on one side | Fix tracking first, and hold the verdict on results until then |
