---
name: compare-accounts
description: Compare exactly two ad accounts head to head with the JustAd tools and say which performs better, why, and what each can borrow from the other. Works on Meta, TikTok, Google Ads and Snapchat, on the same platform or across platforms, and across two JustAd advertisers (brands or clients). Read-only. Use when the user says "compare these two accounts", "account A vs account B", "which account is performing better", "compare my Meta account to my Google account", "compare my UAE and US accounts", "benchmark client X against client Y" or "is my new account doing better than my old one". For one account on its own, or two campaigns inside the same account, use the performance-audit skill. For a shareable HTML dashboard use create-dashboard, for slides use create-presentation, and for a recurring report use schedule-report.
---

# Compare two ad accounts

Compare two ad accounts over the same dates, through one lens (sales, leads, installs and so on), and finish with a verdict and lessons each account can take from the other. The report is written in the chat.

This skill only reads. The one call that changes anything is `justad_switch_advertiser`, which changes the JustAd workspace selection, not an ad account. If the user asks to pause or edit something midway, note it, finish the comparison, then offer it as a follow-up.

Order of work: resolve both accounts, agree scope, lens, depth and dates, fetch, analyze, report. Don't pull performance data until both accounts are settled.

## 1. Start

1. Check that the JustAd tools are available. If not, follow the justad-connect skill.
2. Call `justad_list_advertisers`. Note the selected advertiser (`currentAdvertiserId`) as the **original advertiser**. You will return to it at the end.
3. Read the user's message for anything already decided: account names or ids, platforms, objective, dates, depth. Never ask again for what they already said.

## 2. Resolve account A and account B

### How each platform picks the account

A JustAd advertiser has at most one active account per platform attached to these tools. Only Meta reads let you name a different one.

| Platform | Find accounts | Which account performance reads use |
| --- | --- | --- |
| Meta | `facebook-get-ad-accounts-list` (every account the connected Meta login can reach, with name, currency, timezone, status) | The id you pass: `ad_account_id` in `facebook-get-ad-entities`, `objectID` in `facebook-get-insights` and `facebook-get-ads-list`. Always include the `act_` prefix. Exception: `facebook-get-ad-campaigns` takes no account id and only lists the attached account. |
| TikTok | No account-listing tool. `tiktok-get-campaigns` returns the attached `advertiser_id` | Attached account only. No tool takes an account id. |
| Google Ads | `google_ads_get_customer_profile` (attached account: name, currency, timezone, manager flag). `google_list_accessible_customers` lists others the login can reach | Attached customer only. `google_ads_query` can't target another customer, even one in the list. |
| Snapchat | `snapchat-get-organizations` with `with_ad_accounts: true` (names, currencies, timezones). `snapchat-get-campaigns` returns the attached `ad_account_id` | Attached account only. |

So:

| Pair | How to reach both |
| --- | --- |
| Two Meta accounts in the same accounts list | No switch needed. Pass each `act_` id. |
| Two different platforms, same advertiser | No switch needed. |
| Two TikTok, two Google or two Snapchat accounts | They must belong to two JustAd advertisers. Switch between them (section 4). |
| Accounts of two different advertisers | Switch between them. If both are Meta accounts and both appear in the current list, no switch is needed. |

Seeing an account in a Google or Snapchat list doesn't mean you can read it. If the account the user wants is listed but not attached to any advertiser they can access, say so: it has to be connected to an advertiser in the JustAd app first. Never present the attached account's numbers under another account's name.

### Match what the user said

- The first account named is A, the second is B, unless they label them. "Benchmark X against Y" means A is X.
- Match the platform word first (Facebook, Instagram and IG mean Meta), then the name (case-insensitive, partial is fine) or the exact id. A name can also be a JustAd advertiser: check the `justad_list_advertisers` result.
- One clear match on each side: confirm in one line and carry on.
- One side unclear, or two to five matches: ask only about that side, listing the matches.
- Nothing named: list the candidates as "Platform, account name (currency, timezone)" and ask for A and B together. With more than about ten, show the likeliest and invite a name or id.
- If a named advertiser isn't the selected one, you have to switch to see what is attached to it. Do that as part of the sequence in section 4.

### Checks before going on

- A and B must be different accounts. If they are the same, ask for another. Two campaigns in one account belong in the performance-audit skill.
- If only one account can be reached, stop and explain that a comparison needs two.
- "No credentials" means the platform isn't connected for that advertiser. Say which, and ask for another account.
- Google `customer.manager` true means a manager account, which has no campaign metrics of its own. A client account must be attached instead.
- Paused accounts are fine, they still have history. Skip a Meta account with a disabled status unless the user named it.
- Record each side's platform, id, name, currency, timezone and JustAd advertiser. Take currency and timezone from the tools, never from the account name. TikTok has no tool for them: see [references/data-fetch.md](references/data-fetch.md), and ask the user if they can't be read.

Confirm: "Comparing A: Meta, Glow ME (AED, Asia/Dubai) with B: Google Ads, Glow US (USD, America/New_York)." Add the caveats from section 5 that apply.

## 3. Agree scope, lens, depth and dates

Ask for whatever is still open in one message, with a recommended default for each. If the user says "just go", use the defaults and state them.

**Scope**

- **Whole accounts** (default): everything that delivered in the window.
- **One objective on both sides:** for example only sales campaigns. The mapping of platform objectives is in [references/data-fetch.md](references/data-fetch.md). If one side has none that delivered, say so and offer another objective or whole accounts.
- **One campaign from each:** list each account's campaigns by recent spend and let the user pick one per side. Never assume a similarly named campaign is the equivalent.
- **Top campaigns from each:** the top 3 by spend on each side.

**Lens** (what decides the winner). Suggest one from the campaigns' objectives, but let the user confirm unless they already named it.

| Lens | Primary metrics | Supporting metrics | Gap needed to call a winner |
| --- | --- | --- | --- |
| Sales | ROAS, CPA | Link CTR, conversion rate, frequency | ROAS differs by 0.3 or more, or CPA by 15% |
| Leads | CPL, lead volume | Link CTR, click-to-lead rate | CPL 15%, or volume 25% |
| App installs | CPI, install rate (installs ÷ clicks) | CTR, frequency | CPI 15%, or install rate 20% relative |
| Awareness | CPM, reach, frequency | CTR | CPM 15%, or reach 25% |
| Traffic | CPC, link CTR | Landing page view rate | CPC 15%, or CTR 0.3 percentage points |
| Engagement | Cost per engagement, engagement rate | Frequency | Cost 15%, or rate 20% relative |
| Mixed | Each account's own primary metric | Each account's own | No shared winner on results |

If A is built for sales and B for awareness, one lens makes the other account look worse than it is. Recommend Mixed: judge each account against its own goal, and compare directly only what they share. The user can still insist on one lens.

**Depth**

| Depth | Sections, in this order | Lessons |
| --- | --- | --- |
| Quick | Headline KPIs, trend, funnel, creative format, top campaigns | 3 |
| Standard (default) | Quick, then demographics, placement, day of week | up to 5 |
| Detailed | Standard, then geography, frequency, device, time of day | up to 8, plus a 90-day plan |

**Dates.** Default to the last 28 complete days. The same calendar dates apply to both accounts, each in its own timezone. Say so once if the timezones differ. Don't add a previous-period comparison: a second dimension muddies A versus B. Offer the performance-audit skill for that.

- Use explicit dates (`YYYY-MM-DD`) in every call, start not after end, and no future dates in either timezone.
- If one account started partway through the window, use the dates both were live, or report daily averages and say so. Don't compare 28 days of spend with 9.
- Under 3 days: no trend, day of week or frequency trend. Under 7 days: no day of week. Suggest a longer window.
- In the first two days of a month, last month's conversions may still be settling.
- If one side had no spend in the window, stop and offer a longer window or another account.

## 4. Fetch the data

Read [references/data-fetch.md](references/data-fetch.md) before the first performance call. It has the exact calls, fields, units and known traps per platform. Fetch the same breakdowns over the same dates for both sides, only for the sections in the chosen depth.

### Both accounts under one advertiser

Independent reads can run in parallel. Keep each result labeled A or B.

### Accounts under two advertisers

`justad_switch_advertiser` changes the selection for the whole connection, takes effect immediately and is saved. Every later call uses the new advertiser's accounts, including calls from another chat on the same connection. A switch that lands between two reads puts one client's numbers under the other's name, with no error. So work strictly one side at a time:

1. Make sure A's advertiser is selected. Switch if it isn't.
2. Verify the account: check the attached name or id with the tool in section 2.
3. Fetch everything for A, including follow-up pages and retries. Wait for every call to finish.
4. Call `justad_switch_advertiser` with B's `advertiser_id`, on its own. Wait for the confirmation. Never send it in parallel with any other call.
5. Verify B's account. If the id is the same as A's, stop: both advertisers point at the same account.
6. Fetch everything for B with the same dates and breakdowns, and wait for every call to finish.
7. Switch back to the original advertiser and confirm it with `justad_list_advertisers`. Do this even if a fetch failed or the user stopped the comparison.

Tell the user before the first switch that you will change the selected advertiser and put it back, and that they shouldn't use the same connection in another chat until you finish.

If you need B's details before the questions in section 3 (its name, objectives or campaign list), do a short first pass in the same way: read A, switch, read B, ask the questions. Then fetch all of B while it is still selected, switch to A, fetch all of A, and return to the original advertiser.

If a gap shows up during analysis, repeat the sequence for that side. Don't slip in a single read without checking which advertiser is selected. If switching back fails, tell the user which advertiser is selected now.

### When a call fails

- Rate limit: wait a minute or two, retry once, then report the exact error and offer to go on without that section.
- Permission error on one breakdown: skip that section for both sides and say why.
- A breakdown is empty on one side: skip the section with one line. Don't fill the gap with an estimate.
- The user swaps an account midway: that side has to be fetched again. Confirm first.

## 5. Compare fairly

### Gap and winner

- Higher is better: ROAS, CTR, conversion rate, reach, results, engagement rate, install rate.
- Lower is better: CPA, CPL, CPI, CPC, CPM, cost per engagement, and frequency once it passes the saturation level.
- Relative gap = (higher − lower) ÷ lower. Apply the lens thresholds above. For a metric without its own threshold, use 15%.
- Below the threshold is a tie. Don't stretch a small gap into a win, and don't hand out wins for balance. If A wins everything, say so.
- If ROAS and CPA point in opposite directions, the primary metric is a split. Explain it, usually by order value.
- With fewer than about 30 conversions on either side, call a results gap directional and don't let it decide the verdict alone. This is a rule of thumb, not a significance test.
- Zero conversions means CPA doesn't exist. Show "—", never 0.
- Spend is context, not a win. More spend isn't better, and a bigger budget usually buys costlier results, so mention a large difference in scale.

### Different currencies

- Show each account's money in its own currency. Never add, average or rank amounts across currencies, and never convert silently.
- ROAS, CTR, conversion rate, frequency and shares of spend compare directly. CPA, CPL, CPI, CPC, CPM and spend don't.
- On a lens decided by cost (leads, installs, traffic, awareness, engagement), name a cost winner only if the user gives you an exchange rate or accepts one you state. Show the rate and date and label the figures as converted. Otherwise decide on the ratio metrics and say cost is not comparable.
- Even converted, costs differ by market. A cheaper CPM in one country isn't better management.

### Different platforms

- Platforms count conversions differently, and each claims credit for the same sale. Repeat this caveat wherever conversions, CPA or ROAS decide a section.

| Platform | Conversion window in these reads |
| --- | --- |
| Meta | 7-day click and 1-day view by default. Can be changed per call |
| Snapchat | 28-day swipe-up and 1-day view by default. Can be changed per call |
| Google Ads | Set per conversion action in the account |
| TikTok | Set per ad group in the account |

- For Meta against Snapchat, ask Snapchat for a `7_DAY` swipe-up window so the two line up, and say you did. Otherwise state the difference.
- Search captures demand that exists. Social creates it. A higher ROAS on Google brand search doesn't prove the Google account is better run. If you can see brand campaigns, separate them.
- Compare link clicks with link clicks: Meta link CTR (not CTR all), Google clicks, TikTok clicks, Snapchat swipe-ups.
- Placement, creative format and device names don't map one to one. Show each side in its own terms with shares of spend, and give no winner for placement.
- For what really drove revenue, point to Tracking in the JustAd app.

### Different objectives, markets or maturity

Say when the accounts differ in objective, country, price point or age. These often explain a gap better than anything in the account. A new account in its learning period isn't a fair match for a mature one.

## 6. Write the report

Work out all section results before writing, so the opening verdict and the final one agree. Read [references/sections.md](references/sections.md) for what each section shows, its skip rule and how its winner is decided.

**1. Summary**

- Title with both account names, then the dates, lens and depth, and any caveat that applies.
- Overall: A leads, B leads, or roughly tied, with one sentence of reason.
- Headline findings: 3 for Quick, 4 or 5 for Standard, 5 to 7 for Detailed. Each is a statement with its numbers, and each is backed by a section below. Take them from the biggest gaps: primary metric, supporting metric, funnel step, spend against results, and the strongest segment on each side.

**2. Sections,** in the order for the chosen depth. Each has:

- A one-line finding that names the most important number and whose it is.
- A compact table with both accounts side by side. Use the real account names, not only A and B. Use two tables when currencies or category names differ. A chart is optional, if the client can draw one.
- One to three sentences on the size of the gap and the likely cause. Label causes as hypotheses.
- A last line: "Winner: <account>, <reason>", "Tie, <reason>", or "Not comparable, <reason>".

**3. Verdict**

- **Overall.** An account leads if it wins the primary metric and at least 70% of the sections that had a winner or a tie. Anything else is roughly tied, with a note of who is stronger at what. Sections marked not comparable don't count. If the primary metric isn't comparable (Mixed lens, or cost in two currencies), don't name an overall leader. Say what each account does better.
- **Scorecard.** A table with metric, A, B, gap and winner for the primary and supporting metrics.
- **What each account does better.** 2 to 4 points per account with the numbers and the section they come from. If an account won nothing, say so plainly.
- **What each can borrow.** The part the user keeps. See below.
- **Watch next.** 3 metrics (5 for Detailed), each with the account, a threshold taken from its own numbers, and what to do if it is crossed.
- **90-day plan,** Detailed only: weeks 1 and 2 the strongest lesson, weeks 3 and 4 tests and scaling, months 2 and 3 structural changes.

### Lessons to borrow

Each lesson names:

1. The account that should act.
2. A concrete move: shift, test, mirror, refresh, consolidate or cap, on a specific format, audience, placement, day or campaign type.
3. The evidence: what the other account got, and what this one gets now.
4. The expected effect, labeled as an estimate with the arithmetic shown. For example, moving 1,000 of spend from a 50 CPA format to one at 35 is about 9 more purchases if the CPA holds.
5. The section it comes from.

Rules:

- Only recommend what the other account demonstrably does better, in a section where the gap passed the threshold.
- Look for lessons in both directions, but don't invent one to even things up.
- Check that it can transfer. Creative angles, account structure, funnel steps and landing page flow travel well. Bids, budgets, CPA targets, audiences and dayparts depend on the market. Phrase those as tests.
- Across platforms, borrow the idea (offer, hook, audience insight, landing page), not the setting.
- Rank by expected effect. Each one is a recommendation, and nothing is applied.

If the two accounts belong to different clients, warn the user before they share the report: it shows one client's numbers to the other. Offer a version with the other account anonymized and shown as ratios.

## 7. After the report

- Confirm which JustAd advertiser is selected.
- Offer one or two next steps that fit: a deeper look at the weaker account (performance-audit), an HTML version (create-dashboard), or slides (create-presentation).
- For a repeat of this comparison, use the schedule-report skill. A scheduled task runs under one advertiser, so it suits pairs reachable without switching. For two advertisers, suggest one task per advertiser with the same metrics and dates.
- Any change to a campaign is a separate request that needs its own approval, and the right advertiser selected first.
