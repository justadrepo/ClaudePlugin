---
name: create-facebook-campaign
description: Build a new Meta (Facebook and Instagram) ad campaign from scratch with the JustAd tools, from goal and audience to pixel health check, creatives, budget and paused campaign, ad sets and ads. Offers a quick path (Claude drafts everything it can infer from account history, the user reviews) and a detailed path (every decision made together). Use when the user says "create a Facebook campaign", "launch Meta ads", "run Instagram ads", "set up a lead form campaign", "boost this post as an ad" or "build me a Meta sales campaign". Not for editing, scaling, pausing or duplicating existing campaigns (use the justad skill), analyzing results (performance-audit), or other platforms (create-google-campaign, create-tiktok-campaign, create-snapchat-campaign). If the user has no page to send traffic to, use create-landing-page first.
---

# Create a Facebook campaign

Read the account first, recommend with evidence, check the pixel before trusting it, and create everything paused after the user approves one complete plan. At every stage:

- Never ask for something the user already said or a tool can tell you. Match names the user mentions (account, page, pixel) against tool results. One match: use it and say so in a line. Several: offer only those. None: say you couldn't find it and show the list.
- Every recommendation carries its reason: a number from this account, or a plain "default, no history here". Never present a default or a benchmark as the user's data.

Ask in the chat. If the client has an interactive question tool, use it; otherwise use a short numbered list. Batch related questions and recommend a default.

Reference files, read when you reach the point named:

- [references/quick-path.md](references/quick-path.md): inference rules for the quick path, and the industry table. Read it when the user picks Quick.
- [references/objectives.md](references/objectives.md): valid objective, optimization goal, destination and promoted object combinations, plus campaign and ad set payloads. Read it before drafting the plan.
- [references/creatives.md](references/creatives.md): image, video, existing post, lead form, messaging and carousel payloads. Read it once the creative source is known.

## 1. Start: advertiser and ad account

1. If the JustAd tools aren't available, follow the justad-connect skill. Then call `justad_list_advertisers` and confirm the advertiser.
2. Call `facebook-get-ad-accounts-list` for each account's `id`, `name`, `currency`, `timezone_name` and `account_status`.
3. Find out which account campaigns will be created in. `facebook-create-campaign` and `facebook-get-ad-campaigns` take no account parameter: they always use the Meta account connected to the selected advertiser in JustAd. The accounts list can also show others the same login can reach. To identify the connected one, take any campaign from `facebook-get-ad-campaigns` and read `account_id` with `facebook-get-campaign-details`. If the account has no campaigns yet and the list shows several accounts, ask which one is connected, then verify right after the campaign is created (section 9).
4. If the user wants a different account, switch to the advertiser that has it with `justad_switch_advertiser`, or have them connect it in the JustAd app. Don't mix accounts: a campaign in one and ad sets in another will fail.
5. Stop if `account_status` isn't 1 (active) and tell the user the status. Campaigns can't run until it's fixed.

Use that account's id as `ad_account_id` everywhere, and its currency and timezone for budgets and schedules. Never assume either.

## 2. Choose the path

Ask once, unless the user already made it clear:

- **Quick:** you draft the whole campaign from account history, the page and the landing page. The user supplies creatives, picks the copy and gives the destination URL, then edits anything in the review. Recommend this by default.
- **Detailed:** you go through goal, industry, audience, structure, creatives, tracking and budget together. Best for people comfortable in Ads Manager.

Both paths use the stages below and meet at the same review. In Quick, follow `references/quick-path.md` to fill stages 3 to 8, and drop to the normal question for a single stage when its confidence rule fails. Tag every inferred value with its source.

## 3. Goal

| Goal | `objective` | Default optimization |
| --- | --- | --- |
| Sales on a website | `OUTCOME_SALES` | `OFFSITE_CONVERSIONS`, event `PURCHASE` |
| Leads, Meta instant form | `OUTCOME_LEADS` | `LEAD_GENERATION` |
| Leads, website form | `OUTCOME_LEADS` | `OFFSITE_CONVERSIONS`, event `LEAD` |
| App installs | `OUTCOME_APP_PROMOTION` | `APP_INSTALLS` |
| Awareness | `OUTCOME_AWARENESS` | `REACH` |
| Traffic | `OUTCOME_TRAFFIC` | `LANDING_PAGE_VIEWS` with a healthy pixel, otherwise `LINK_CLICKS` |
| Engagement on a post | `OUTCOME_ENGAGEMENT` | `POST_ENGAGEMENT` |

- For leads, always ask instant form or website form.
- Website sales and website leads need a working pixel. If the user has none, stop: suggest installing one, an instant form for leads, or a traffic campaign.
- Instant forms: no tool lists or creates lead forms. Ask for the form id from the page's forms library in Meta. If there's no form yet, the user creates it there first.
- Apps: no tool lists apps. Ask for the Meta app id and the store URL.

Ask about special ad categories now, because they limit targeting. If the offer touches housing (including property sales and rentals), jobs, credit or other financial products, politics or social issues, or online gambling and gaming, confirm the category with the user. Never guess it silently and never skip it to keep targeting options. The rules are in `references/objectives.md`.

## 4. Industry and history

1. Read `facebook-get-ad-campaigns` for names, objectives, budgets and naming convention.
2. Pull 90 days with `facebook-get-insights`: `objectID` the ad account, `level` `campaign`, `time_range` with `since` and `until`. Compute CPM, CPC, CTR, conversion rate and cost per result for this kind of campaign.
3. If names point to a vertical, confirm it in one question. Otherwise ask the industry first, then the sub-category from the table in `references/quick-path.md`. The second question depends on the first answer, so don't batch them.

A "winner" in this skill is a past campaign with the same objective, meaningful spend and results, and a cost per result at or below the account's own median (or the user's target). With no history, say so: "This is the first campaign of this kind here, so I have no benchmarks from your account yet."

Don't carry US norms into other regions. For Gulf, Levant and Egypt audiences, consider separate Arabic and English creative, right-to-left layouts, local payment methods (Mada, STC Pay, Tamara, cash on delivery) and WhatsApp as a destination.

## 5. Audience and structure

Ask together: locations, age range, gender, languages. For acquisition goals, also offer to exclude existing customers (purchasers in the last 30 to 180 days) and recommend yes.

- **Locations:** two-letter country codes, or `facebook-search-geo-locations` with `q` and `location_types` (`country`, `region`, `city`, `zip`) for the `key` values. Confirm ambiguous city names.
- **Gender:** `[1]` men, `[2]` women, omit for all.
- **Languages:** `locales` uses numeric ids. English (US) is 6 and Arabic is 28. The tools have no locale lookup and their notes conflict on other ids, so for other languages copy the id from an existing ad set that targets it (`facebook-get-ad-set-details`), or have the user set it in Ads Manager.
- **Custom audiences:** no tool lists or creates them. Reuse ids found in the `targeting` of past ad sets (`facebook-get-ad-sets-list`), or ask for the audience id from Ads Manager. Never invent one; if there isn't one, drop the lookalike or the exclusion and say so.
- **Interests:** propose them from the vertical, then validate each with `facebook-search-interests` (`q`, `locale` such as `en_US` or `ar_AR`). Use only returned ids. Replace misses with the closest result.

Then recommend a structure:

| Structure | Use when |
| --- | --- |
| Broad only, 1 ad set | New account, thin data, or a small budget |
| Lookalike + interests, 2 ad sets | The user wants tighter control |
| Broad + lookalike 1 to 3% + interests, 3 ad sets | A lookalike exists and at least 3 past winners |
| Custom | The user defines each ad set: broad, interest, lookalike or retargeting |

Rules:

- Every targeting spec needs `targeting_automation` with `advantage_audience`: 1 for broad, 0 for lookalike, retargeting and precise interests. With 1, Meta treats age and gender as suggestions and can reject a narrow age range (minimum above 25, or maximum below 65). If the range must be strict, use 0.
- At most 3 structural ad sets per language, and each needs a budget it can learn on: roughly 20 to 30 USD a day or the local equivalent (a rule of thumb). If the split falls below that, recommend fewer ad sets.
- Warn when an audience looks under 500,000 people, or over 50 million on under about 50 USD a day (rough guides). Interest sizes from the search tool describe the interest, not the ad set; after creation, `delivery_estimate` in `facebook-get-ad-set-details` is a better reading.

**Several languages:** split into one ad set per structure and language, each with a single `locales` id, its own copy, and the language in its name (`Broad - AR`, `Broad - EN`). Two languages with three structures means six ad sets. Never run one language's copy in another language's ad set.

## 6. Creatives and copy

Ask where the creatives come from: new images or videos, or an existing post.

**New media.** `facebook-upload-ad-image` and `facebook-upload-ad-video` need a public direct link to the file. (The image tool also takes `bytes_base64`, practical only for very small files.) Share links that open a viewer page don't work.

- Aim for at least 3 creatives per ad set so Meta has something to optimize. With fewer, warn and continue only if the user agrees.
- Formats: 1:1 or 4:5 for feeds, 9:16 for Stories and Reels. Without a 9:16 asset, say those placements will use a cropped version.
- If you can view the assets, give a quick read: hook, cluttered text, missing call to action, wrong ratio. Flag problems before launch.
- Every video needs a poster image. Ask for one per video, in the same ratio as the video, and don't continue without it.

**Copy for new media.** Write 3 to 5 numbered options each for primary text and headline. The user picks, edits or writes their own.

- Different angles, not paraphrases: benefit, problem, urgency, social proof, founder story.
- Keep primary text within about 125 characters and headlines within about 40 to avoid truncation.
- Use only facts the user or their site gives you. No invented reviews, ratings, customer counts, discounts or deadlines.
- For several languages, do one language at a time, written natively rather than translated.

**Call to action:** `SHOP_NOW`, `LEARN_MORE`, `SIGN_UP`, `BOOK_NOW`, `GET_QUOTE`, `CONTACT_US`, `APPLY_NOW`, `SUBSCRIBE`, `DOWNLOAD`, `WATCH_MORE`, `NO_BUTTON`, plus `GET_DIRECTIONS` for images only. Recommend one that fits the goal.

**Existing post.** No tool lists page posts, so ask for the post link or id. The ad keeps the post's text, so skip the copy step. One post is one language; a multi-language campaign needs a post per language or new media. If the goal sends people to a website and the post has no link in it, which is common with Reels and plain videos, it must be rebuilt as a new ad with the link. See `references/creatives.md`.

**Destination URL.** Required for every website destination, including boosted posts. Always ask; don't infer it from the page or the caption. It must be a complete, secure web address; if the user gives a bare domain, complete it and confirm. A missing URL is the most common reason Meta rejects these ads (subcode 2061015). Append UTMs (`utm_source=meta`, `utm_campaign` set to the campaign name), and note the root domain for `conversion_domain`.

## 7. Page, Instagram and pixel health

Call `facebook-get-pages-and-instagram-accounts` and `facebook-get-pixels` (with `ad_account_id`) together, then ask only what's still open.

- The page's `tasks` should include `ADVERTISE`. The response also contains page access tokens: never show or repeat them.
- Instagram accounts come back in a separate list, often with only an id and no link to a page. If there's more than one page, ask which Instagram account goes with it, or run on Facebook only.

For website conversions, and for traffic optimized for landing page views, check the chosen pixel before going further:

1. `facebook-get-dataset-details` with `dataset_id` set to the pixel id: `is_unavailable` and `last_fired_time`.
2. `facebook-get-dataset-stats` with `aggregation` `event` and `start_time` 7 days ago as a Unix timestamp string. Rows can come in time buckets, so sum the counts per event.
3. `facebook-get-dataset-quality`: the Event Match Quality `composite_score` per event.

Show a short funnel table (PageView, ViewContent, AddToCart, InitiateCheckout, Purchase or Lead) with 7-day counts, then apply these gates in both paths:

| Finding | What to do |
| --- | --- |
| Pixel unavailable, never fired, or not in this account's pixel list | Stop. The campaign can't use it. |
| Chosen event under 50 in the last 7 days | Don't continue silently. Offer the options below. |
| Event Match Quality under 5 for the chosen event | Warn that matching is weak, recommend the Conversions API or fixing event parameters, and ask whether to continue or wait. |
| The quality tool returns only warnings | Say quality couldn't be checked. Don't assume it's fine. |

An ad set needs about 50 optimization events a week to leave the learning phase. Below that, offer:

1. Optimize for the deepest event that clears 50 a week. For sales: `INITIATE_CHECKOUT`, then `ADD_TO_CART`, then `VIEW_CONTENT`. If none does, use `LANDING_PAGE_VIEWS`. For leads: an instant form, or landing page views.
2. Run traffic for one or two weeks while events build up.
3. Keep the original event and accept a longer, less stable learning phase.

PageView can't be chosen as a conversion event; landing page views is the equivalent. Update the goal from stage 3 with the choice.

## 8. Budget and schedule

Anchor the budget on history: the median daily spend of past winners (spend divided by days active). Without history, propose a figure from the objective and audience and call it a default. Ask together: daily or lifetime budget and amount, campaign or ad set budget, bid strategy, start and end.

- **Floor:** a daily budget of at least 5 times the expected cost per result. At a 14 USD cost per result, that's 70 USD a day.
- **Ad set budgets (ABO):** for a new pixel or first campaign, so every audience gets a fair test.
- **Campaign budget (CBO):** when the account has proven winners, so Meta moves spend to the best ad set.
- **Bid strategy:** `LOWEST_COST_WITHOUT_CAP` to start. `LOWEST_COST_WITH_BID_CAP` and `COST_CAP` need a `bid_amount`. `LOWEST_COST_WITH_MIN_ROAS` is for sales optimized for `VALUE` with a ROAS floor.
- **Lifetime budgets** need an `end_time`.
- **Start:** right after activation by default, or a set time in the account's timezone. If it's within 4 hours, remind the user to check the creatives and link.

**Budget units.** The API takes integers in minor units: 80.00 USD is `8000`, 300 SAR is `30000`. Currencies without decimals (JPY, KRW) use the whole number. For three-decimal currencies (KWD, BHD, OMR, JOD), the tools don't confirm whether Meta's multiplier is 100 or 1000. Compare the `daily_budget` of an existing campaign or ad set with what Ads Manager shows. If there's nothing to compare with, use 100, the cautious choice, and have the user check the paused budget in Ads Manager before activating. Always show both the amount and the integer in the plan.

## 9. Review, approve, create

### Check before showing the plan

- Objective, optimization goal, destination and promoted object are a valid row in `references/objectives.md`.
- At least one location, and at least one ad set.
- Every website creative has a full destination URL. Every video has a poster image.
- Page chosen. Pixel chosen and past the gates when needed. Lead form id or app details when needed.
- Budget and bid strategy at one level only: campaign for CBO, ad sets for ABO.
- With several languages: every ad set has one language id, and every language has at least one ad set and its own copy.
- Special ad category confirmed, even when the answer is none.
- Campaign name follows the account's existing convention.

Fix any gap at its stage before continuing.

### Show the plan

One compact summary. In Quick, add the source to every inferred value.

```
Campaign: <name>                          Account: <name, id, currency, timezone>
Objective: <objective>, optimizing for <goal / event>     source: <why>
Special ad category: <none or category>
Budget: <amount>/day (<integer> minor units), <CBO or ABO>     source: <why>
Bid strategy: <strategy>       Schedule: <start> to <end or ongoing>
Audience: <locations>, <ages>, <gender>, <languages>, <exclusions>     source: <why>
Ad sets: <numbered list: name, targeting type, language, budget if ABO>
Creatives: <assets or post>, call to action <type>
Copy: <primary text and headline, per language>
Destination: <landing page URL with UTMs>, or <lead form / app>
Page: <page>   Instagram: <account or none>   Pixel: <name, event, 7-day count>
Total: 1 campaign, <n> ad sets, <n> creatives, <n> ads, all PAUSED
Warnings: <event downgrade, few creatives, weak match quality, small budget>
```

Ask: create it paused, change something, or cancel. Create only after a clear yes to this plan. If the user changes something, redo only that stage, mark the value as edited by them, and show the plan again. Adding a language means writing copy for it. Changing the structure means rebuilding the ad set list.

### Create, in this order

Pass `status: "PAUSED"` explicitly on every campaign, ad set and ad, even though it's the default.

1. **Campaign:** `facebook-create-campaign` with `name`, `objective`, `special_ad_categories` (`[]` when none), `status`, and:
   - CBO: `daily_budget` or `lifetime_budget`, `bid_strategy`, `budget_rebalance_flag: true`, `is_adset_budget_sharing_enabled: true`.
   - ABO: `is_adset_budget_sharing_enabled: false`, and no budget or bid strategy. A bid strategy without a budget here fails with subcode 1885737.

   Read it back with `facebook-get-campaign-details` and check that `account_id` is the account in the plan. If it isn't, stop and tell the user.
2. **Media:** `facebook-upload-ad-image` for each image and video poster (returns `image_hash`), `facebook-upload-ad-video` with `file_url` for each video (returns `video_id`).
3. **Creatives:** `facebook-create-ad-creative`, one per asset and language. Its account parameter is `account_id`, not `ad_account_id`. Lead form, messaging and carousel creatives are the exception: pass them inline in step 5, because this tool drops the fields they need.
4. **Ad sets:** `facebook-create-ad-set` with `ad_account_id`, `ad_set_name`, `campaign_id`, `billing_event: "IMPRESSIONS"`, `optimization_goal`, `targeting`, `status`, plus `destination_type` and `promoted_object` from the objectives table. Add budget and `bid_strategy` only for ABO.
5. **Ads:** `facebook-create-ad` with `ad_account_id`, `ad_name`, `ad_set_id`, `creative` (`{ "creative_id": "<id>" }` or inline), `status`, and `conversion_domain` for website ads: the root domain of the destination, without the scheme or path. Pair creatives only with ad sets in the same language.
6. **Verify:** `facebook-get-errors` with all the new ids. It doesn't cover ad review rejections, so also read each ad with `facebook-get-ad-details` (`issues_info`, `ad_review_feedback`) and share its `preview_shareable_link`.

### If a step fails

Stop. Don't call the next level with an id from a failed call. Report what was created with its ids, the exact Meta error and the likely fix. Before retrying a create that timed out or returned an unclear error, list the parent's children to see whether it went through. Then continue from the failed step with the ids you have; don't rebuild from the top. If the user would rather start over, offer to archive the partial campaign with `facebook-update-entity` (`ad_account_id`, `entity_id`, `entity_type: "campaign"`, `fields: { "status": "ARCHIVED" }`).

Common errors and their fixes are at the end of `references/objectives.md`.

## 10. Hand over and activate

Close with a short handover:

1. What was built, with ids, and that it's all paused and spending nothing.
2. Why this structure, tied to their history or stated as a starting default.
3. What the pixel check found and which event you optimize for.
4. What to watch in the first 72 hours, in numbers from their account or target: CPM and CTR against their past median, and cost per result against target. Label anything else a rule of thumb.
5. When to step in, for example: pause an ad set that has spent 3 times the target cost per result with no results. Otherwise avoid edits while it's learning.

Then ask separately whether to go live. Approving the plan isn't approval to spend. After a clear yes, use `facebook-activate-entity` (`ad_account_id`, `entity_id`, `entity_type`) on the campaign, then each ad set, then each ad: activating a parent doesn't activate its children. Read the statuses back and report them.

Offer a daily WhatsApp or email update on spend and cost per result for the first week (the schedule-report skill), and a review after 72 hours (the performance-audit skill).
