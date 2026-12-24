# Section thresholds

Spread is the worst bucket / the best on the main KPI, above the minimum spend. Anything between Healthy and Fix is Watch.

| Section | Healthy | Fix |
| --- | --- | --- |
| Snapshot | All at the bar, none down 10%+ | 3+ miss, or main KPI moved 25%+ the wrong way |
| Trend | Flat or better | 15%+ worse |
| Funnel | No flagged step | 2+ flagged, or final events under the volume floor when spend should have bought more |
| Format | None 50%+ worse than average (note 25%+) | One 100%+ worse with 20%+ of spend |
| Days, weekend against weekday | Within 15% | 40%+ worse with 15%+ of spend |
| Hours, best to worst gap / average KPI | Under 30% | 60%+ with 20%+ of spend in the worst quarter |
| Demographics, Placement, Device | Spread under 1.5 | 2.5+ with 15%+ of spend in the worst |
| Language | Spread under 1.5 | 2.5+ with 30%+ of spend on the weaker |
| Geography, against average CPA | None above 1.5 times | 2.5+ times with 10%+ of spend |
| Entities, Audience type | None over 10 times average CPA, none with zero results on 5%+ of spend | 2+ over 10 times, or zero results on over 15% of spend |
| Frequency, objective's limit | Below | Above, and CTR down 15%+ |

- **Funnel** flags a drop above: page view to cart 95%, cart to checkout 50%, checkout to purchase 50%, page view to lead 95%, native form click to lead 90%, link click to page view 35%, click to install 90%. A zero step after volume, or a step larger than the one before, is a tracking issue.
- **Entities:** always list those at 2 times average CPA or more.
- **Format:** under 3 ads a side is only a hint.
- **Days:** state the weekend used for the target countries.
- **Placement:** judge Audience Network, search partners and apps on conversions, never CPC.
- **Audience type:** don't move budget to retargeting on CPA alone.
- **Frequency:** skip for traffic and engagement unless above 6. Compare equal windows only.

## Keywords (Google Search only)

Judge by bid strategy: manual CPC and Maximize Clicks on CTR, CPC and quality score; Target CPA and Maximize Conversions on CPA; Target ROAS and Maximize Conversion Value on value / cost; Target Impression Share on share. Leave out paused and RARELY_SERVED keywords.

- **Healthy:** at or better than average on 3+ conversions, quality score 6+, under 25% lost to rank.
- **Watch, any of:** CPA 1.5 to 2.5 times average, ROAS 0.5 to 1.0 times, score 4 or 5, 25% to 50% lost to rank while converting, only 1 or 2 conversions.
- **Fix, any of:** zero conversions over 14+ days with enough spend to expect some, CPA over 2.5 times on 3+ conversions, ROAS under 0.3 times, score 3 or less, disapproved.

Between bands, use the milder verdict. The section is Fix with 3+ Fix keywords, one with 10%+ of spend, 15%+ of Search spend wasted, or over 50% lost to rank. It is Watch with 1 or 2 Fix keywords, 25%+ lost to rank or over 20% lost to budget.

**Negatives:** take zero-conversion search terms not already excluded at campaign, ad group or shared-list level. Group them by 1 to 3 words and add up spend. Check that no converting term contains the group. Use phrase or exact, not broad.

**Order:** negatives, disapproved keywords, converting keywords losing 30%+ to rank, then budget to converting campaigns losing 20%+ to budget. Automated bidding has no keyword bid: loosen the target slightly or improve quality.
