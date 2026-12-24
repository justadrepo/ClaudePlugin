---
name: compare-accounts
description: Compare exactly two ad accounts with the JustAd tools (Meta, TikTok, Google Ads, Snapchat, one or two advertisers) and say which performs better, why, and what each can borrow. Read-only. Use for "compare these two accounts", "account A vs account B", "which account is better" or "benchmark X against Y". For one account use performance-audit, for HTML create-dashboard, for slides create-presentation, for recurring schedule-report.
---

# Compare two ad accounts

Compare exactly two accounts over the same dates through one lens and report in the chat. Read-only: switching changes the JustAd selection, not an ad account. Any edit needs its own request and approval.

## 1. Resolve A and B

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill first.
2. Call it and note `currentAdvertiserId` as the original advertiser.
3. The first account named is A. Match platform, then name or id (a name can be an advertiser). Ask only about an unclear side.

An advertiser has at most one attached account per platform. Only Meta reads can name another.

| Platform | Find accounts |
| --- | --- |
| Meta | `facebook-get-ad-accounts-list`. Pass the `act_` id. `facebook-get-ad-campaigns` covers the attached account only |
| TikTok | `tiktok-get-campaigns` returns the attached `advertiser_id` |
| Google Ads | `google_ads_get_customer_profile` (attached), `google_list_accessible_customers` (others) |
| Snapchat | `snapchat-get-organizations` with `with_ad_accounts: true`. `snapchat-get-campaigns` returns the attached `ad_account_id` |

- No switch is needed for two Meta accounts in the same list or two platforms under one advertiser. Other pairs need two advertisers.
- Outside Meta, a listed account that isn't attached can't be read until it is connected to an advertiser in the JustAd app. Never show the attached account's numbers under another name.
- Stop if both are the same account or only one is reachable. "No credentials" means the platform isn't connected for that advertiser. A Google manager account (`manager` is true) has no campaign metrics: a client account must be attached.
- Take currency and timezone from the tools, never from the account name.

## 2. Agree the setup

Ask open points in one message, with defaults.

- **Scope:** whole accounts (default), one objective, one campaign each (user picks both), or top 3 campaigns by spend.
- **Depth:** Quick, Standard (default) or Detailed.
- **Dates:** last 28 complete days, the same calendar dates on both sides, each in its own timezone. If one started late, use dates both were live. If one had no spend, stop and offer other dates.
- **Lens:** suggest one from the objectives, user confirms. If objectives differ, recommend Mixed.

| Lens | Primary | Supporting | Gap to win |
| --- | --- | --- | --- |
| Sales | ROAS, CPA | Link CTR, conversion rate, frequency | ROAS 0.3 or CPA 15% |
| Leads | CPL, volume | Link CTR, click-to-lead rate | CPL 15% or volume 25% |
| App installs | CPI, installs / clicks | CTR, frequency | CPI 15% or rate 20% |
| Awareness | CPM, reach, frequency | CTR | CPM 15% or reach 25% |
| Traffic | CPC, link CTR | Landing page view rate | CPC 15% or CTR 0.3 points |
| Engagement | Cost per engagement, rate | Frequency | Cost 15% or rate 20% |
| Mixed | Each account's own | Each account's own | Shared metrics only |

## 3. Fetch

Read [references/data-fetch.md](references/data-fetch.md) before the first performance call, for calls, units, objectives and traps. Fetch the same breakdowns for both sides.

A switch is saved and affects every later call on the connection, including other chats. A badly timed one silently puts one client's numbers under the other's name. Tell the user first, then:

1. Select A's advertiser and verify the attached account.
2. Fetch everything for A. Wait for every call to finish.
3. Call `justad_switch_advertiser` with B's `advertiser_id`, never in parallel with anything. Wait for confirmation.
4. Verify B's account. If its id equals A's, stop. Fetch everything for B and wait.
5. Switch back to the original and confirm with `justad_list_advertisers`, even after a failure or user stop. If that fails, say which advertiser is selected.

Repeat the sequence for later gaps. On a rate limit, wait a minute or two and retry once. If a breakdown fails or is empty on one side, skip it for both and say why. Never estimate.

## 4. Decide winners

- Relative gap = (higher - lower) / lower. Metrics without a threshold use 15%. Below it is a tie.
- If ROAS and CPA disagree, the primary metric is split.
- Under about 30 conversions on either side, a results gap is directional and can't decide the verdict alone. With zero conversions show CPA as "-", not 0.
- Spend is context, never a win.
- **Currencies:** show each in its own. Never add, rank or silently convert. Ratios compare directly. Name a cost winner only with a rate the user gives or accepts, showing rate and date. Otherwise cost is not comparable.
- **Platforms:** each claims credit for the same sale, so say so wherever conversions decide. Default windows are Meta 7-day click and 1-day view, Snapchat 28-day swipe-up and 1-day view, Google per conversion action, TikTok per ad group. Separate Google brand search if visible.
- Say when market, price, objective or account age differ.

| Section | Needs | Judged on, past the lens threshold |
| --- | --- | --- |
| **Quick:** KPIs | | Primary, plus a lead on one supporting metric |
| Trend | 3+ days | Average, with a flat or better trend. Two currencies: direction only |
| Funnel | 2 non-zero steps each | End-to-end rate. If one side has no final events, check tracking and hold the results verdict |
| Creative format | 2+ each | Best with 5%+ of spend |
| Top 5 campaigns | Not one-campaign scope | Best with 10%+ of spend |
| **Standard adds:** demographics | Not Awareness | Best group with 5%+ of spend |
| Placement | Same platform, Meta or Google | Largest shared placement |
| Day of week | 7+ days, indicative under 14 | Average |
| **Detailed adds:** geography | 2+ countries | Country in both top 3s |
| Frequency | Account reach on both | Below |
| Device | Same platform | Main device, 50%+ of spend |
| Time of day | 7+ days, Meta or Google | No winner |

Frequency saturates at about 3.5 for Sales, 4.0 Leads, 4.5 App installs, 5.5 Awareness (skip other lenses). Use whole-window frequency. Both under is a tie. One over with falling CTR loses. Both over, the lower wins past 15%.

## 5. Report

1. **Summary:** accounts, dates, lens, caveats, who leads and why, key findings.
2. **Sections:** a one-line finding, a side-by-side table with real account names, causes marked as hypotheses, then "Winner", "Tie" or "Not comparable" with a reason.
3. **Verdict:** an account leads only if it wins the primary metric and at least 70% of sections with a winner or tie. Otherwise roughly tied. If the primary metric isn't comparable (Mixed, or cost in two currencies), name no overall leader. Add a scorecard and what each does better.
4. **Lessons for each side:** up to 3, 5 or 8 in total by depth. Each names the account that acts, the move, both sides' numbers and an estimated effect with arithmetic. Use only gaps past the threshold and never invent one for balance. Bids, budgets, audiences and dayparts transfer only as tests. Across platforms borrow the idea, not the setting.
5. **Watch next:** 3 metrics with thresholds from the account's own numbers. Detailed adds a 90-day plan.

If the accounts belong to different clients, warn before sharing and offer an anonymized version with ratios.

Finish by confirming the selected advertiser. For repeats use schedule-report, with one task per advertiser.
