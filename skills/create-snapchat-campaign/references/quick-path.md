# Quick path: inferring the plan

Fill in each decision from the account, note where it came from, and ask only where a row says to ask. What the user already said always wins over an inference. Every inferred value appears in the plan with its source.

## Gather first

Ask for the creatives (existing Snap, reused creative or new files) and the destination URL. Then run these reads together:

- `snapchat-get-campaigns`: page through, keep `created_at` within the last 90 days.
- `snapchat-get-insights` for the last 90 days, once with `level: "campaign"` and once with `level: "adsquad"`, both `granularity: "TOTAL"`. Request `spend`, `impressions`, `swipes` and the conversion metric for the goal (`conversion_purchases`, `conversion_sign_ups`, `conversion_add_carts`, `conversion_app_installs`).
- `snapchat-get-ad-squads` for the campaigns that matter: targeting, budget, optimization goal.
- `snapchat-get-segments`, `snapchat-get-pixels`, and `snapchat-get-public-profiles` for the connected account's organization.

**What counts as a winner:** a campaign or squad with real conversions for this goal, at or below the account's own median cost per result for that goal. For traffic use cost per swipe, for awareness use CPM. Never use an outside benchmark to decide this. With one or two conversions in total, treat the account as having no winners.

## Rules per stage

### 1. Goal

Signals: the objectives of the last 90 days, the profile category, and the destination URL path.

| URL path | Suggests |
| --- | --- |
| cart, checkout, product | Sales |
| book, appointment, apply, signup, contact | Website leads |
| download, app store link | App promotion |
| none of these | Traffic or awareness |

- Use it when at least half of recent campaigns share one objective and the URL doesn't contradict it. Take the default optimization goal from the stage 1 table in SKILL.md.
- Ask when there's no history, no objective reaches half, or history and URL disagree.

### 2. Industry

- Use it when at least one strong signal exists: words in campaign names, the profile's `category` and `subcategory`, or the landing page.
- Ask when there's none. Industry first, then sub-category.

### 3. Audience

- With a winner: copy locations, ages, gender and languages from its ad squad's targeting. Carry over only those parts. Segments and interests belong to stage 4.
- Without one: location is the market the user or landing page names, otherwise the organization's `country`. Ages 18 to 44, all genders. Language is that of the landing page and Public Profile.
- A Gulf currency (AED, SAR, KWD, BHD, QAR, OMR) is a hint, not a market. Suggest widening to other Gulf countries, or running Arabic and English, as an option in the plan. Don't assume it.
- Ask only when the country or language is still unclear. A wrong country wastes the whole budget.
- Two or more languages triggers the language split, with copy for each.

### 4. Targeting structure

- At least one usable segment and at least 3 past winners: broad + custom segment + interest stack.
- Otherwise: broad only.
- Build the interest stack from the industry and check each interest per country with `snapchat-search-targeting-categories`. Replace misses with the closest match without asking.
- If the budget from stage 7 can't feed every squad, reduce to broad only and say why.
- Never ask. The user can change it in the review.

### 5. Creatives

Always ask for the source, assets, destination URL and copy picks. Suggest the call to action with the copy.

### 6. Public Profile and pixel

- Profile: use the one whose name matches the advertiser, inside the connected account's organization. If several match, prefer the one with the most subscribers (`subscriber_count` can be text, so convert it before comparing). Ask if none clearly matches. Never pick a profile only because it's the largest: it may belong to another client.
- Pixel: one active pixel, use it. Several, run `snapchat-get-pixel-eligibility` on each and take the one with the highest `purchase_volume_l7_snapshot`. Ask if volumes are close or missing, or if the names point to different websites.
- Always run the eligibility check for the chosen goal. If it's `INELIGIBLE`, step down the ladder in SKILL.md without asking and put the downgrade, its reason and the numbers in the plan's warnings.
- Stop when the goal needs a pixel and the account has none.

### 7. Budget and schedule

- With winners: median daily spend per winning ad squad, meaning its total spend divided by the days it was running. `granularity: "DAY"` with an `entity_id` shows which days had spend. Round to the nearest 10 units.
- Use squad figures, not campaign totals. A campaign total applied to each of three squads triples the spend.
- Without winners: about 30 US dollars' worth in the account currency per squad per day, rounded, and at least 5 units. Convert it: 30 units is far more in Kuwaiti dinars and far less in Egyptian pounds. Label the exchange rate as approximate.
- Bid `AUTO_BID`, standard pacing, start 5 minutes after creation, no end date, no cap. Suggest a campaign daily cap equal to the total when there are several squads.

## Source labels

Put one after each inferred value in the plan:

- "copied from your last winner <campaign name>"
- "median of your last <n> winning ad squads"
- "from your Public Profile category and campaign names"
- "only active pixel" or "most purchase events in the last 7 days (<n>)"
- "stepped down from `PIXEL_PURCHASE`: <reason from Snapchat>"
- "default, no history in this account"

After the user edits a value, change its label to "your edit". When they ask to change a section, ask that stage's questions as in the detailed path.
