---
name: performance-audit
description: Read-only performance audit of a Meta, TikTok, Google Ads or Snapchat account, campaign, ad set, ad group or ad, shaped by the question asked. Use for "audit my account", "deep dive on this campaign", "why is my CPA up", "what changed week over week", "where am I wasting money", "what should I pause", "what should I scale", "where do users drop off", "video vs image", "creative fatigue", "who is converting", "best day or hour", "feed vs stories", "search terms", "negative keywords", "quality score" or "impression share". Delivers findings with evidence, Healthy, Watch or Fix verdicts, and a ranked action list. For two or more accounts or advertisers side by side use compare-accounts, for a shareable HTML dashboard create-dashboard, for a deck create-presentation, for a recurring report schedule-report, and for building campaigns the create-campaign skill of that platform.
---

# Performance audit

An audit answers one question with the user's own numbers, then says what to do. Two things shape it: the **lens** (what the user is really asking) and the **objective** (what good looks like). A verdict is only as good as the goal it is measured against: a frequency of 4.2 is fine for retargeting and saturated for cold acquisition.

This skill is read-only. Use only `get`, `list`, `search` and query tools. Never create, update, pause or activate anything during an audit. Changes come afterwards, one by one, on explicit approval.

For a broad scorecard across every platform (structure, tracking, creative, landing pages), such as before an agency pitch, use the "Full account audit" playbook in the justad-strategy skill. If both fit, use this one.

Two references go with it:

- [references/data-recipes.md](references/data-recipes.md): exact tool calls, breakdown values, GAQL and known gotchas per platform. Read the shared rules and the parts for the platforms in scope before fetching anything.
- [references/sections.md](references/sections.md): what each section shows, when to skip it, and its thresholds. Read the entries for the sections you will render before writing them.

## 1. Start

1. Check that `justad_list_advertisers` is available. If not, follow the justad-connect skill. Call it and say which advertiser and agency are selected.
2. Read the user's message and everything said earlier for: platform, account, entity name or id, objective, time window, depth, and the question behind the request. Never ask again for something already given.
3. Pick the lens (section 2).
4. Confirm the account on each platform in scope, with its currency and timezone (recipes in the data reference). If the user named no platform, include every connected one. "No credentials" means not connected: say so and continue with the others. If none is connected, stop and point the user to Integrations in the JustAd app.
5. Match names against live records, never from memory. One match: use it and say so. Several: ask, listing only those. None: say so and list the top entities by recent spend.

## 2. Lens

Choose the most specific match. "Reduce wasted spend on my Google campaign" is waste reduction, not general.

| Lens | Typical wording | Sections, in order | Lead findings with |
| --- | --- | --- | --- |
| General | audit, health check, detailed report, how am I doing | By depth (section 4) | Biggest change in the main KPI, best entity, worst entity, biggest funnel gap, most extreme breakdown bucket |
| Waste reduction | wasted spend, leaks, burning money, what to pause, cut spend | Entities (losers), Keywords (waste, search terms, quality), Placement, Demographics, Days, Frequency, Hours, Geography, Device: worst buckets only | Largest wasted amount by entity, then by keyword or placement, then by theme (n-gram, audience, day, country) |
| Winners to scale | what's working, top performers, what to scale, where to invest | Entities (winners), Format, Demographics, Placement, Keywords (winners losing share to rank), Geography, Audience type: best buckets only | Best entity with headroom, best bucket, biggest capped opportunity (rank, budget, ad set budget) |
| Week over week | why is X up or down, what changed, dropped, tanked | Trend, Entities (ranked by change), Demographics, Placement and Format (buckets that moved 25% or more), Funnel (a stage that moved 10% or more), Frequency if rising | Size of the move, who drove it, the signal that explains it |
| Funnel | drop off, low conversion rate, checkout, landing page | Funnel, Trend (conversion rate only), Device, Placement, Format | Worst stage drop, the bucket where it is worst, when it started |
| Creative | video vs image, fatigue, which ads work, hooks | Format, Entities (ads), Frequency, Demographics, Placement | Winning format, worst ads by name, fatigue signal |
| Audience | who converts, targeting, lookalikes, exclude | Demographics, Audience type, Entities (ad sets or groups), Geography, Language | Best and worst demographic, best audience type, country outlier |
| Timing | weekend, day of week, hours, dayparting | Days, Hours, Trend (Detailed only) | Weekend against weekday, worst day, worst hours |
| Placement | feed vs stories, Audience Network, reels, where ads show | Placement, Device, Entities (ad sets or groups), Format | Best placement, worst placement with its spend share |
| Keyword (Google only) | keywords, search terms, negatives, quality score, impression share | Keywords (all parts), Entities (ad groups) | Biggest waste keyword, biggest n-gram, best keyword losing share to rank, budget-capped campaign |

How the lens reshapes the audit:

- It decides which sections appear, their order, the headline findings and the closing block. Do not add sections because the data is available.
- Leave out what was not asked. A waste audit does not celebrate winners. A scaling audit does not list problems, except a risk that would make scaling unsafe.
- Except in General, say the focus in one line before starting: "Focusing on wasted spend, so I'll skip what's healthy."
- If the user adds a question midway, add that lens's sections and say so.
- If a lens cannot run (keyword without Google, funnel with an awareness goal), say why and offer the closest one. Do not quietly fall back to General.

## 3. Agree the scope

Ask only what is still open, in one message, with a recommended default for each. If the request already covers everything, state the plan in one line and start.

1. **Scope:** whole account, one campaign, several campaigns (2 to 10), one ad set / ad group / ad squad, or one ad. Different platforms may take different scopes. For pickers, show at most 10 live entities by last 30 days' spend, with status and result count, and accept an id for the rest. More than 10 campaigns: audit the account instead.
2. **Objective:** infer it from the campaign objective and ask the user to confirm, because the field is often not the real goal. If they differ, use the user's goal and mention the mismatch. "Mixed" exists only at account level: judge each campaign by its own goal, and never average a sales CPA with a lead CPA.
3. **Targets:** target CPA, CPL or ROAS, or gross margin, if they have them.
4. **Depth:** Quick, Standard (default) or Detailed.
5. **Window and comparison:** default last 28 days against the previous 28. Use last 7 against the previous 7 when the user says week over week.

Window rules:

- Use the account's timezone and complete days. "Last 7 days" excludes today. State the exact dates.
- The comparison window has the same length and follows the primary one directly backwards. Year over year uses the same dates a year earlier. If the entity did not exist then, drop the comparison and say so.
- Conversions from the last 24 to 48 hours are still being attributed. Flag them if the window ends yesterday or if last month just closed.
- Never widen or narrow the window silently. If it delivered on 4 of 7 days, report those 4.
- Under 3 days: no Trend, Days, Hours or Frequency section. Under 7: no Days or Hours. Under 14: no day by hour grid, and no "zero conversions means waste" verdict.
- For lifetime windows over 6 months, suggest a shorter one.

If the entity had no spend in the window, stop and offer another window or entity. In account audits, leave out campaigns with zero spend and say how many.

## 4. Depth

| Depth | General lens | Other lenses | Headline findings | Actions | Watch metrics |
| --- | --- | --- | --- | --- | --- |
| Quick | Snapshot, Trend, Funnel, Entities, Format | First 3 sections | 3 | 3 | 3 |
| Standard | Quick plus Days, Demographics, Placement, Frequency | First 5 | 4 to 5 | 5 | 3 |
| Detailed | Standard plus Hours, Geography, Device, Audience type, Language | All | 5 to 7 | 10 | 5 |

- In General, add Keywords at every depth when Google Search campaigns are in scope. They are the main lever on Search.
- A section skipped for lack of data costs one line saying why. Take the next section in the lens's list instead.
- Finish at the agreed depth. Offer a deeper pass at the end.

**Tracking and delivery check.** Before judging any cost per result, run the short check in the data reference (delivery errors, pixel or conversion setup) in the General, Week over week and Funnel lenses, and in any lens where results look implausible. If the main conversion event is broken, make that the first finding and mark every CPA and ROAS verdict as provisional.

## 5. Calibrate to the objective

| Objective | Main KPI | Supporting | Fallback thresholds | Expected funnel |
| --- | --- | --- | --- | --- |
| Sales | ROAS and CPA | Link CTR, conversion rate, frequency, value | ROAS 1.0 or more (2.0 or more for ecommerce), link CTR 1.0% or more, frequency 3.5 or less | Impressions, link clicks, landing page views, add to cart, checkout, purchase |
| Leads | CPL and lead volume | Link CTR, form completion, frequency | Link CTR 1.2% or more, form completion 50% or more (70% for native forms), frequency 4.0 or less | Impressions, link clicks, landing page views, leads (no page step for native forms) |
| App installs | CPI and install rate | CTR, frequency, in-app events | Installs per click 15% or more, frequency 4.5 or less | Impressions, clicks, installs, in-app event |
| Awareness | CPM, reach, frequency | CTR, video completion | CPM within 10% of account average, reach 30% or more of the target audience if its size is known, frequency 1.5 to 5.0 (saturated from 5.5) | Impressions, 25%, 50%, 75%, 100% views (video only) |
| Traffic | CPC and link CTR | Landing page view rate | CPC at or below account median, link CTR 1.5% or more, page views per link click 70% or more | Impressions, link clicks, landing page views |
| Engagement | Cost per engagement | Comments, shares | Cost at or below account median, engagement rate 2.0% or more, frequency 4.0 or less | Impressions, engagements |

Set the bar for cost and ROAS in this order, and say which one you used:

1. The user's target.
2. Break-even ROAS from their margin (1 ÷ gross margin).
3. This account's own median over earlier comparable periods.
4. The fallbacks above. They are rules of thumb, not the user's data. Label them.

## 6. Verdicts and significance

Every section ends with one tag and a plain-English reason.

- **Healthy:** meets the bar, and the change is flat or favorable.
- **Watch:** within 15% of the bar on either side, or meets it but moved 10% or more the wrong way.
- **Fix:** misses the bar by 25% or more, or moved 25% or more the wrong way.

A miss between 15% and 25% is Watch. Where a section has its own thresholds in the sections reference, those win. Mind the direction: lower is better for CPA, CPL, CPI, CPC, CPM and high frequency; higher is better for ROAS, CTR, reach, results and rates. A CPA down 12% is good news.

Do not call a winner or a loser on noise:

- **Expected conversions:** divide an entity's spend by the average CPA. Under 1, zero conversions means nothing. Around 3 or more with zero conversions is strong evidence of waste.
- **Zero-conversion waste** needs at least 14 days of data. In a shorter window call it Watch.
- **A winner** needs at least 2 conversions, and 7 stable days before you recommend scaling it.
- **An expensive loser** (over 2.5 times the average CPA) needs at least 3 conversions.
- **Minimum spend** to rank: 0.5% of the spend in scope, or roughly 50 USD worth of the account currency, whichever is higher.
- **Volume floor** for the whole window: 5 purchases, 20 leads or 30 installs. Below it, report counts and avoid percentage claims on conversions.
- **Learning phase:** an ad set or group edited in the last week, or getting fewer than about 50 conversions a week, is still learning. Do not recommend killing it on cost alone.
- **Small bases:** 1 to 3 conversions is not "up 200%". Give the counts.

## 7. Fetch

Run the reads in parallel, following the data reference. Fetch only what the chosen sections need. Then check before writing:

- Every breakdown uses the same dates and attribution as the headline numbers, and its spend adds up to roughly the headline total. If it does not, say what is missing.
- Money is in the account's currency, with micros converted on Google and Snapchat.
- Lists are complete. Follow the pagination, or say the ranking covers the top rows only.
- Reach and frequency are never summed across days, entities or buckets.
- A missing metric is "not reported", never 0. CPA with zero conversions is a dash.

If a call fails, retry once with the error fixed. If it still fails, report the platform's message, skip that section and continue. Never fill a gap with an estimate. Zero rows in a breakdown is one line: "Not enough data yet for this breakdown."

Several platforms: audit each in its own currency and by its own conversion definition, side by side. Do not convert currencies or add up conversions across platforms, because each claims the same sale.

## 8. Write the audit

### Opening

Start with the answer, so the reader can stop here and know the verdict:

```
<Lens title>: <entity name>
<dates> vs <comparison dates> · objective <goal> · <depth> · <currency>

Overall: <Healthy | Mixed | Underperforming>, <one sentence tied to the goal>

1. <finding as a statement>: <number that proves it>
2. ...
```

For a focused lens, replace the Overall line:

| Lens | Line |
| --- | --- |
| Waste reduction | Reclaimable: about <amount> a week |
| Winners to scale | Top lever: <name>, <headroom signal> |
| Week over week | <KPI> moved <percent>, driven mainly by <entity or bucket> |
| Funnel | Biggest bottleneck: <stage to stage> at <drop> |
| Creative | Winning format: <format>. Biggest creative leak: <ad> |
| Audience | Best: <bucket>. Biggest leak: <bucket> |
| Timing | Best: <day and hours>. Worst: <day and hours> |
| Placement | Best: <placement>. Biggest leak: <placement> |
| Keyword | Top negative candidate: <keyword>. Top scale candidate: <keyword> |

Findings are statements, not questions, and each one is proved in a section below.

### Sections

In the lens's order, each with four parts:

1. **Finding:** one bold line naming the most important number and what it means. No such number, no section.
2. A compact table of the evidence, sorted by what matters, 5 to 10 rows. Use a chart only if the client renders one and it reads better.
3. One to three sentences on the change against the comparison window and the likely cause. State causes as hypotheses.
4. `Verdict: Healthy | Watch | Fix`, then a short plain reason.

Name entities by name, never "ad set 3". Add the last digits of the id only when names repeat.

### Overall verdict (General lens)

- **Healthy:** no Fix. Name any Watch items in the sentence.
- **Mixed:** 1 or 2 Fix.
- **Underperforming:** 3 or more Fix, or the main KPI misses its bar by 25% or more.

## 9. Close with prioritized actions

Every action has this shape:

> **<Verb> <named target>**: <evidence>. Expected: <amount a week, or KPI change>. (From <section>)

- Start with Pause, Shift, Trim, Exclude, Refresh, Scale, Test, Add negative or Fix tracking.
- Every action comes from a Fix or Watch verdict, or from a Healthy one with proven headroom when scaling. If there are only two, list two. No generic advice.
- Rank by money at stake, then confidence, then effort. Broken tracking and disapproved ads go first.
- Expected impact is arithmetic from the user's data, labeled as an estimate. If the data does not support a number, write "impact not quantifiable, verify first" and rank it below quantified ones.

How to estimate:

- **Reclaimable per week** = spend × waste share ÷ days × 7. Waste share is 100% for zero conversions (once the evidence rules in section 6 are met), otherwise 1 − (average CPA ÷ entity CPA), so 50% at twice the average.
- Overlapping cuts count once. A weak ad inside a weak ad set, or a keyword and its search terms, is the same money. Total only non-overlapping rows.
- **Extra results from scaling** = added spend ÷ current CPA, as an upper bound, because CPA usually rises with spend. Scale in steps of 20% to 30%.

Closing block per lens:

| Lens | Block |
| --- | --- |
| General | What's working (2 to 5 bullets). What's not (same count, diagnosis only). Quick wins this week (3). Ranked moves (Standard 5, Detailed 10, Quick none because it would repeat the quick wins). What to monitor. Detailed adds a 90-day plan: weeks 1 to 2 fixes, weeks 3 to 4 tests, months 2 to 3 structure |
| Waste reduction | Table: target, type, spend per week, wasted per week, action, section (5, 8 or 15 rows by depth). Then 3 cuts to make this week. No "what's working" |
| Winners to scale | Table: target, spend, KPI, headroom signal, projected lift, action, section (3, 5 or 10 rows). Then 3 moves with a daily budget change. No "what's not working" |
| Week over week | What moved, who drove it (share of the change), why (2 to 3 sentences). Then 3 reactive moves and a recovery watchlist |
| Funnel | Table: transition, drop, flag level, where it is worst, hypothesis, testable fix. Then 3 fixes, each naming its stage |
| Creative | Per format: spend share, KPI, verdict, what works, what to test next. Worst ads by name with frequency and CTR trend. Then 3 moves |
| Audience | Map of slices: spend share, KPI, verdict, scale / trim / exclude. Then 3 moves |
| Timing | Day table, top 3 and bottom 3 hour ranges. Then 3 schedule moves |
| Placement | Map of placements: spend share, KPI, verdict, scale / exclude / verify. Then 3 moves |
| Keyword | (a) Negatives with scope, match type and reclaimable amount. (b) Bid or rank opportunities. (c) Quality score fixes with the limiting component. Then this week's moves |

End every audit with **what to monitor**: metric, threshold, and what to do if it is crossed, using the bar from section 5. Add one line on limits: skipped sections, provisional numbers, and that platforms over-count conversions (verified revenue is in Tracking in the JustAd app).

For week over week, attribute before explaining. An entity's share of the change is its change in results or spend ÷ the total change. Split a CPA move into cost per click and conversion rate: if CPC rose, look at auction, audience and creative; if conversion rate fell, look at the page, offer, tracking and traffic mix. Check also for paused entities, budget shifts, recent edits and seasonality.

Check before sending: the opening and closing agree, every number traces to a tool result, every action has a target and a source section, and nothing breaks the lens.

## 10. After the audit

Offer at most two follow-ups that fit:

- Apply the approved actions one at a time, confirming each and reading it back, as in the justad skill. New builds go to the create-campaign skill of that platform, always paused.
- One other lens on the same data, if it would add something (after waste, winners to scale).
- A shareable version with the create-dashboard or create-presentation skill.
- The same check on a schedule, by WhatsApp or email, with the schedule-report skill.

If the user asks for a change midway, note it, finish the audit, then handle it with confirmation. If it is urgent, such as money leaking right now, pause the audit and handle it first.
