---
name: performance-audit
description: Read-only performance audit of a Meta, TikTok, Google Ads or Snapchat account, campaign, ad set or ad, shaped by the question. Use for "audit my account", "why is my CPA up", "where am I wasting money", "what should I pause or scale", "creative fatigue", "who is converting", "best day or hour", "search terms" or "quality score". For accounts side by side use compare-accounts, for dashboards create-dashboard, for decks create-presentation, for recurring reports schedule-report.
---

# Performance audit

Answer the user's question with their own numbers, then say what to do. Use only get, list, search and query tools, plus `justad_switch_advertiser` when the user wants another client. Never create, update, pause or activate anything during an audit.

For a broad scorecard (structure, tracking, creative, landing pages), use the "Full account audit" playbook in the justad-strategy skill. If both fit, use this one.

- [references/data-recipes.md](references/data-recipes.md): tools, fields and quirks. Read the shared rules and the platforms in scope before fetching.
- [references/sections.md](references/sections.md): thresholds per section and keyword rules. Read before giving verdicts.

## 1. Start

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill. Otherwise call it and name the selected advertiser and agency.
2. No platform named means every connected one. "No credentials" means not connected: say so and continue. If none is connected, point to Integrations in the JustAd app.
3. Confirm currency and timezone. Match names against live records, and ask if several match.
4. Pick the lens, then ask only what is still open, in one message with defaults:
   - **Scope:** account, up to 10 campaigns, one ad set or group, or one ad.
   - **Objective:** infer it, then confirm. Judge each campaign by its own goal and never average a sales CPA with a lead CPA.
   - **Targets:** CPA, CPL, ROAS or gross margin.
   - **Depth:** Quick, Standard (default) or Detailed.
   - **Window:** last 28 days against the previous 28, or 7 against 7 for week over week.

Use complete days, state the exact dates and never change the window silently. Flag conversions from the last 24 to 48 hours as still being attributed. Under 3 days, skip Trend, Days, Hours and Frequency. Under 7, skip Days and Hours. With no spend, stop and offer another window or entity.

## 2. Lens

| Lens | Sections in order |
| --- | --- |
| General | By depth, plus Keywords if Google Search is in scope |
| Waste | Entities, Keywords, Placement, Demographics, Days, Frequency, Hours, Geography, Device (worst only) |
| Winners to scale | Entities, Format, Demographics, Placement, Keywords, Geography, Audience type (best only) |
| Week over week | Trend, Entities by change, Demographics, Placement and Format (moved 25%+), Funnel (moved 10%+), Frequency if rising |
| Funnel | Funnel, Trend, Device, Placement, Format |
| Creative | Format, Entities (ads), Frequency, Demographics, Placement |
| Audience | Demographics, Audience type, Entities, Geography, Language |
| Timing | Days, Hours, Trend (Detailed) |
| Placement | Placement, Device, Entities, Format |
| Keyword (Google) | Keywords, Entities (ad groups) |

State the focus in one line and leave out what was not asked, except a risk that makes scaling unsafe. If a lens cannot run, say why and offer the closest one.

| Depth | General | Other lenses | Findings | Actions |
| --- | --- | --- | --- | --- |
| Quick | Snapshot, Trend, Funnel, Entities, Format | First 3 | 3 | 3 |
| Standard | + Days, Demographics, Placement, Frequency | First 5 | 4 to 5 | 5 |
| Detailed | + Hours, Geography, Device, Audience type, Language | All | 5 to 7 | 10 |

## 3. Set the bar

Use the first available and say which: the user's target, break-even ROAS (1 / gross margin), the account's own median over earlier comparable periods, then these rules of thumb, labeled as such.

| Objective | Main KPI | Fallback |
| --- | --- | --- |
| Sales | ROAS, CPA | ROAS 1.0+ (ecommerce 2.0+), link CTR 1.0%+, frequency up to 3.5 |
| Leads | CPL, volume | Link CTR 1.2%+, form completion 50%+ (native 70%+), frequency up to 4.0 |
| App installs | CPI | Installs per click 15%+, frequency up to 4.5 |
| Awareness | CPM, reach | CPM within 10% of account average, frequency 1.5 to 5.0 (saturated from 5.5) |
| Traffic | CPC | At or below account median, link CTR 1.5%+, page views per link click 70%+ |
| Engagement | Cost per engagement | At or below account median, engagement rate 2.0%+, frequency up to 4.0 |

## 4. Verdicts

- **Healthy:** meets the bar, flat or improving.
- **Watch:** within 15% of the bar, misses it by less than 25%, or moved 10%+ the wrong way.
- **Fix:** misses the bar by 25%+, or moved 25%+ the wrong way.

Thresholds in the sections reference win over these. The rules below always apply:

- Expected conversions = spend / average CPA. Under 1, zero conversions means nothing. Around 3+ with none is strong evidence of waste.
- Zero-conversion waste needs 14+ days of data. Below that, call it Watch.
- A winner needs 2+ conversions, and 7 stable days before scaling.
- An expensive loser (over 2.5 times average CPA) needs 3+ conversions.
- Rank only entities with 0.5% of spend in scope or about 50 USD in account currency, whichever is higher.
- Volume floor per window: 5 purchases, 20 leads or 30 installs. Below it, give counts, not percentages.
- Edited in the last week, or under about 50 conversions a week, means still learning. Don't recommend stopping it on cost alone.

## 5. Fetch and check

In General, Week over week and Funnel, or when results look implausible, run the platform's tracking check first. If the main conversion event is broken, make that finding 1 and mark CPA and ROAS verdicts provisional.

- Breakdowns use the headline's dates and attribution, and their spend roughly adds up to its total. If not, say what is missing.
- Follow pagination, or say the ranking covers the top rows only.
- Never sum reach or frequency.
- A missing metric is "not reported", never 0. CPA with zero conversions is a dash.
- Retry a failed call once, then report the message, skip the section and continue. Never fill a gap with an estimate.
- Keep platforms separate, each in its own currency. Don't add conversions across them, because each claims the same sale.

## 6. Write it

1. **Opening:** entity, dates, comparison, objective, currency, overall verdict and numbered findings, each with the number that proves it. Overall is Healthy with no Fix, Mixed with 1 or 2, Underperforming with 3+ or a main KPI 25%+ off its bar.
2. **Sections:** a bold finding, a short table, the change with causes stated as hypotheses, then the verdict and reason. A section without data gets one line saying so.
3. **Ranked actions:** verb and named target, evidence, expected impact, source section. Only from Fix or Watch verdicts, or proven headroom. Rank by money at stake, confidence, then effort. Broken tracking and disapproved ads go first.
4. **Monitor and limits:** metrics to watch with thresholds, skipped sections, provisional numbers, and that platforms over-count conversions (verified revenue is in Tracking in the JustAd app).

Impact is an estimate from the user's data:

- Reclaimable per week = spend x waste share / days x 7. Waste share is 100% for proven zero-conversion waste, otherwise 1 - (average CPA / entity CPA). Count overlapping cuts once.
- Extra results from scaling = added spend / current CPA, as an upper bound. Scale in steps of 20% to 30%.
- With no supporting data, write "impact not quantifiable, verify first" and rank it lower.

## 7. Afterwards

Ask before any change. Apply approved actions one at a time, confirming each and reading it back, as in the justad skill. New builds go to that platform's create-campaign skill, always paused.
