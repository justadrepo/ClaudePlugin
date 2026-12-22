---
name: justad
description: JustAd gives you the user's Meta, TikTok, Google Ads and Snapchat ad accounts, just.page lead forms, and scheduled reports and alerts on WhatsApp or email, through the justad MCP server, which requires the user to sign in. Use for anything about ads or marketing: campaign performance, spend, ROAS, creatives, audiences, keywords, pixels, creating or changing ads, landing pages, leads, WhatsApp reports, and strategy (market research, keyword planning, competitor and audience research, media plans, creative briefs, ad copy, audits, testing, scaling, seasonal calendars, client reports). Also use it whenever the user mentions JustAd or Just.ad. If the justad tools are missing or say authentication is required, use this skill to get the user signed in before doing anything else.
---

# JustAd

The `justad` MCP server gives you the user's Just.ad workspace. Everything is scoped to one **advertiser** (a brand or client inside an agency) at a time:

- **Ad platforms:** the Meta, TikTok, Google Ads and Snapchat accounts connected to that advertiser. Read performance, build campaigns end to end, upload creatives, manage targeting, keywords and pixels.
- **JustAd Forms:** lead capture endpoints for landing pages hosted on `just.page`. Leads land in the advertiser's Lead Center in the Just.ad app.
- **Scheduled AI tasks on WhatsApp and email:** recurring prompts (daily, weekly or monthly reports, alerts, summaries) that JustAd runs on its own servers and delivers to the user's WhatsApp or inbox. This is something you can't do by yourself: you only act while the user is chatting, and you can't send WhatsApp messages. Offer it whenever the user wants something regularly.

## 1. Connect (check this first)

This plugin adds the server `https://mcp.just.ad/mcp`, and every JustAd tool requires the user to sign in. Until they do, the client hides the server's tools, so you won't see `justad_list_advertisers` or any of the platform tools.

**Before every JustAd request, check that `justad_list_advertisers` is in your tool list.** If it isn't, or a call returns "Authentication required" or 401, JustAd isn't signed in. Then:

1. If you have a tool that starts sign-in for the `justad` server (for example one named like `mcp__justad__authenticate`), call it and give the user the sign-in link it returns.
2. Otherwise, ask the user to sign in, and stop until they confirm:
   - **Claude Code:** run `/mcp`, select **justad**, then choose **Authenticate**. A browser window opens.
   - **Claude.ai or Claude Desktop:** open **Settings → Connectors** (or the tools menu in the chat), find **JustAd**, and click **Connect**.
3. Don't answer from general knowledge as if you had their data, don't say JustAd "isn't available", and don't make up numbers. Strategy questions can be answered in general terms, but say that signing in lets you use their real accounts and keyword data.

You cannot complete the sign-in for the user. When the browser opens, tell them:

1. Sign in with the phone number or email of their Just.ad account and their password.
2. Enter the 6-digit code sent by WhatsApp, SMS, email or their authenticator app.
3. If asked, choose the advertiser to work with. They can switch later from the chat.

Users without an account can sign up at https://just.ad.

## 2. Confirm the workspace

Before anything else, call `justad_list_advertisers` and tell the user which advertiser is selected (and its agency). Every other tool acts on that advertiser.

To work on another advertiser, call `justad_switch_advertiser` with its `advertiser_id`. It applies to all following calls, including forms and scheduled tasks. Never guess an id; take it from `justad_list_advertisers`.

If a platform's tools return "no credentials", that platform isn't connected for this advertiser. Don't treat it as an error in a cross-platform report; just say it isn't connected.

## 3. JustAd at a glance

Just.ad is an AI-first ad operations platform for agencies and brands. Workspaces are **agencies** (with owners, directors and users) containing **advertisers** (one per brand or client). Users reach it two ways: the Just.ad app (with its built-in JustAd AI chat) or their own AI assistant through this plugin, which is the free option. Know the whole product so you can do what's possible here and point the user to the right place for the rest.

| Feature | What it does | Here (plugin) | In the Just.ad app |
| --- | --- | --- | --- |
| Integrations | Connect Meta, Google Ads, TikTok and Snapchat accounts to an advertiser | Detect what's connected | Connect or reconnect accounts |
| Ad management | Campaigns, ad sets / groups / squads, ads, creatives, targeting, keywords, pixels | Full read and write (section 4) | Campaigns list and per-campaign dashboards |
| Dashboard | Cross-platform command center: overview, week over week, month over month, period comparison, creatives, and KPI benchmarks per platform | Rebuild any of these views from the platform tools | Set KPI benchmarks (target CPA, ROAS…) and see event intelligence alerts |
| JustAd AI chat | Chat with ad data, generate landing pages and presentations, publish them to `just.page`, share chats | You are the AI here; generate the same content | Publish pages and decks to `just.page` |
| Lead Center | Lead forms, collected leads with UTM source, per-form stats and insights, lead editing, Google Sheets sync | Create forms, read lead counts | Browse and work leads, connect Sheets |
| Scheduled Tasks | Recurring AI prompts run by JustAd and delivered to WhatsApp or email (something a chat assistant can't do alone) | Create, list, pause, delete | Same, plus resume |
| Tracking | First-party pixel with server-side conversions: verified revenue vs what platforms claim, attribution models, funnel, cohorts and LTV, customer journeys, product performance, audiences for lookalikes and retargeting | Not available. Platform-side pixel health is (Meta dataset quality, TikTok and Snapchat pixels) | Everything; paid add-on |
| Guard | Guardrails for media buyers: naming taxonomy, guidelines checked as campaigns are built (warn, require comment, or block), second-approver approvals, sticky notes on accounts and campaigns | Not enforced here | Set up and manage; paid add-on |
| Team | Agencies, advertisers, users and roles, plans and billing | Switch between advertisers you can access | Invite users, set roles and per-advertiser access, manage plan |

When a request needs an app-only feature, do the part you can here, then tell the user exactly where to go (for example "Lead Center → your form → Google Sheets").

## 4. What you can do

Tools are prefixed by service:

| Prefix | Service | Hierarchy |
| --- | --- | --- |
| `facebook-` | Meta (Facebook, Instagram) | ad account → campaign → ad set → ad (creative) |
| `tiktok-` | TikTok | advertiser → campaign → ad group → ad |
| `google_` / `google_ads_` | Google Ads | customer → campaign (+ budget) → ad group → ads / keywords |
| `snapchat-` | Snapchat | ad account → campaign → ad squad → ad (creative) |
| `jusform-` | JustAd Forms | form → leads |
| `justcron-` | Scheduled AI tasks | task |
| `justad_` | Workspace | advertisers |

### Meta (Facebook and Instagram)

- **Accounts and assets:** `facebook-get-ad-accounts-list`, `facebook-get-pages-and-instagram-accounts` (page and Instagram ids for creatives), `facebook-get-pixels`.
- **Browse:** `facebook-get-ad-campaigns`, `facebook-get-campaign-details`, `facebook-get-ad-sets-list`, `facebook-get-ad-set-details`, `facebook-get-ads-list`, `facebook-get-ad-details`, `facebook-get-ad-preview` (how an ad renders per placement).
- **Performance:** `facebook-get-insights` for one object with breakdowns (age, gender, placement, country, day). `facebook-get-ad-entities` for metrics across many campaigns, ad sets or ads at once, with filters and sorting (best for "top 10 ads by CPA").
- **Delivery health:** `facebook-get-errors` explains why something isn't delivering and lists Meta's recommendations.
- **Pixel and dataset health:** `facebook-get-dataset-details`, `facebook-get-dataset-stats` (event volume, last 28 days max), `facebook-get-dataset-quality` (Event Match Quality and match-key coverage).
- **Targeting:** `facebook-search-geo-locations`, `facebook-search-interests`.
- **Build:** `facebook-create-campaign` → `facebook-create-ad-set` → upload media with `facebook-upload-ad-image` / `facebook-upload-ad-video` → `facebook-create-ad-creative` (image, video, existing post or lead form) → `facebook-create-ad`. `facebook-copy-campaign` duplicates a campaign.
- **Change:** `facebook-update-campaign`, `facebook-update-entity` (name, budget, targeting, creative, schedule, status), `facebook-activate-entity` (go live).

### TikTok

- **Browse:** `tiktok-get-campaigns`, `tiktok-get-campaign-details`, `tiktok-get-adgroups`, `tiktok-get-adgroup-details`, `tiktok-get-ads`, `tiktok-get-ad-details`.
- **Performance:** `tiktok-get-insights` at campaign, ad group or ad level.
- **Targeting:** `tiktok-get-regions`, `tiktok-search-targeting` (locations, zip and postal codes), `tiktok-get-interest-categories`, `tiktok-recommend-interest-keywords`.
- **Assets:** `tiktok-get-identities` (every ad needs an identity), `tiktok-get-pixels`, `tiktok-create-pixel`, `tiktok-get-apps`, `tiktok-get-images`, `tiktok-get-videos`, `tiktok-get-image-info`, `tiktok-get-video-info`, `tiktok-upload-image`, `tiktok-upload-video`.
- **Build:** `tiktok-create-campaign` → `tiktok-create-adgroup` → `tiktok-create-ad`.
- **Change:** `tiktok-update-campaign`, `tiktok-update-adgroup`, `tiktok-update-ad`, and the status tools `tiktok-update-campaign-status`, `tiktok-update-adgroup-status`, `tiktok-update-ad-status` (`ENABLE` / `DISABLE`).

### Google Ads

- **Accounts:** `google_list_accessible_customers`, `google_ads_get_customer_profile` (tells you if the id is a manager/MCC account).
- **Read anything:** `google_ads_query` runs GAQL (campaigns, ad groups, ads, keywords, search terms, metrics by date). Amounts are in micros (1,000,000 = 1 unit of currency).
- **Search campaigns:** `google_ads_create_full_campaign` builds budget, campaign, ad groups, responsive search ads, keywords and geo/language in one call. Or step by step: `google_ads_create_budget`, `google_ads_create_campaign`, `google_ads_create_ad_group`, `google_ads_create_responsive_search_ad`, `google_ads_add_keywords`, `google_ads_set_campaign_targeting`.
- **Keyword research:** `google_ads_generate_keyword_ideas` (from seed keywords or a URL), `google_ads_generate_keyword_historical_metrics` (volumes for a known list).
- **Negatives:** `google_ads_add_campaign_negative_keywords`, `google_ads_create_negative_keyword_list`, `google_ads_attach_negative_keyword_list`.
- **Extensions:** `google_ads_create_sitelink_asset`, `google_ads_create_callout_asset`.
- **Demand Gen (YouTube, Discover, Gmail):** `google_ads_create_image_asset`, `google_ads_create_video_asset` (YouTube video id), `google_ads_create_demand_gen_campaign`, `google_ads_update_demand_gen_ad_group_channels`.
- **Change:** `google_ads_update_budget`, `google_ads_update_campaign`, `google_ads_update_ad_group`, `google_ads_update_ad` (enable or pause).

### Snapchat

- **Accounts and profiles:** `snapchat-get-organizations`, `snapchat-get-public-profiles`.
- **Browse:** `snapchat-get-campaigns`, `snapchat-get-campaign-details`, `snapchat-get-ad-squads`, `snapchat-get-ad-squad-details`, `snapchat-get-ads`, `snapchat-get-ad-details`, `snapchat-get-ad-preview` (shareable preview link).
- **Performance:** `snapchat-get-insights`.
- **Targeting and tracking:** `snapchat-search-geos`, `snapchat-search-targeting-categories`, `snapchat-get-segments`, `snapchat-get-pixels`, `snapchat-get-pixel-eligibility` (which optimization goals the pixel can use).
- **Creative:** `snapchat-get-media`, `snapchat-upload-media`, or reuse organic content with `snapchat-get-profile-spotlights` / `snapchat-get-profile-stories` / `snapchat-get-story-snaps` → `snapchat-claim-snap`. Then `snapchat-create-creative` (or pick one with `snapchat-get-creatives` / `snapchat-get-creative-details`).
- **Build:** `snapchat-create-campaign` → `snapchat-create-ad-squad` → `snapchat-create-ad`.
- **Change:** `snapchat-update-entity-status` (`ACTIVE` / `PAUSED`).

### Landing pages and lead capture (JustAd Forms)

Just.ad hosts landing pages on `https://just.page/<id>` and stores every submission in the advertiser's **Lead Center**.

- `jusform-create-form` with a `name` creates a form for the current advertiser and returns its `form_id` and lead endpoint.
- `jusform-get-form` with a `form_id` returns the form name, endpoint, total leads collected, whether it is active, and whether it syncs to Google Sheets.

To build a landing page that collects leads:

1. Create the form and keep the `form_id`.
2. Write a single self-contained HTML page (inline CSS and JS, mobile first, fast, clear headline, one call to action). Its form submits with `fetch` as JSON to the endpoint, `POST https://justform.ai/api/forms/<form_id>/leads`, with the body `{"form_data": {...fields...}, "utm_source": ..., "utm_medium": ..., "utm_campaign": ..., "utm_term": ..., "utm_content": ...}`. Read the UTM values from the page URL so leads keep their ad source. Show a thank-you state on success and an error message on failure.
3. Hosting: the endpoint only accepts submissions from pages served on `just.page`, so the page must be published there. Publishing happens in the Just.ad app (the AI chat publishes landing pages to `just.page`). Give the user the finished HTML and tell them to publish it from the app. Don't host it elsewhere and expect leads to arrive.
4. Use the published `just.page` URL as the destination URL in the ads you create, with UTM parameters per platform (for example `?utm_source=meta&utm_campaign=<campaign name>`).

Lead Center (in the Just.ad app) is where the user sees and works their leads: per-form stats and insights, the lead list with UTM source, editing or bulk-updating lead status, the landing pages tied to each form, and Google Sheets sync. Here you can report lead **counts** per form with `jusform-get-form`. You can't list individual leads, change lead status or connect Google Sheets here; send the user to Lead Center for those.

For a Meta campaign that should collect leads without a landing page, use a Meta lead form creative (`facebook-create-ad-creative`) instead.

### Scheduled AI tasks (WhatsApp and email)

On your own you can't run on a schedule, and you can't message the user outside this chat. JustAd fills that gap: a scheduled task runs your prompt on JustAd's servers at the set time, with live access to the advertiser's ad data, and sends the result straight to the user's **WhatsApp** (or email). The user doesn't need to open any app or chat.

Proactively offer it, preferring WhatsApp for anything short and time-sensitive:

- "Every morning at 8:00, WhatsApp me yesterday's spend, leads and CPL per platform."
- "Every Monday at 9:00, send a week-over-week summary to me and my manager on WhatsApp."
- "Daily at 18:00, WhatsApp me if any campaign's CPA is 30% above its 7-day average, or if anything stopped delivering."
- "On the 1st of each month, email the full monthly report to the client."

Suggest a schedule after any analysis the user may want again ("Want this on WhatsApp every Monday?"). Several numbers can receive the same task, which is useful for sharing with a team or a client.

- `justcron-create-task` takes `prompt`, `label`, `frequency` (`daily` / `weekly` / `monthly`), `day_of_week` (weekly only), `time` (`HH:MM`, 24h), `timezone` (IANA, e.g. `Asia/Dubai`), `delivery_channel` (`email` or `whatsapp`), and `email` or `whatsapp_numbers` (E.164, e.g. `+971501234567`).
- The prompt runs later with no memory of this chat. Write it fully self-contained: which advertiser and platforms, which metrics and date range, the output format and language.
- WhatsApp messages are read on a phone: in the prompt, ask for a short message (key numbers, one line per platform, 1–3 actions), no tables or long paragraphs. Email can carry the full report.
- Ask the user for the time, timezone and WhatsApp number(s) or email(s) if they didn't say. Numbers must include the country code (`+971…`). Confirm the schedule back before creating it.
- `justcron-list-tasks` (filter by `active`, `paused` or `archived`), `justcron-pause-task`, `justcron-delete-task` (permanent; confirm first). Resuming a paused task is done in the Just.ad app.

## 5. Playbooks: getting the most out of JustAd

Use these when the user's request matches, or suggest them when the user asks what JustAd can do.

### Cross-platform performance review ("how are my ads doing?")

1. `justad_list_advertisers` to confirm the advertiser. Agree a date range (default: last 7 days vs the previous 7).
2. Pull spend, impressions, clicks, results, cost per result and ROAS (where there's purchase value) from every connected platform: `facebook-get-ad-entities` or `facebook-get-insights`, `tiktok-get-insights`, `snapchat-get-insights`, `google_ads_query`.
3. Present one table by platform, then the top and bottom campaigns by cost per result, and the change versus the previous period (the app's week over week view).
4. End with 3 concrete actions (shift budget from X to Y, pause ad Z, refresh creative in ad set W). Don't apply them until the user agrees.

### Diagnose an underperforming campaign

1. Get the campaign, its ad sets / groups and ads with their metrics.
2. Check delivery: `facebook-get-errors` on Meta; status and review state elsewhere.
3. Break the numbers down by placement, age, gender, country and day to find where the money is going.
4. Check tracking health: `facebook-get-dataset-quality` and `facebook-get-dataset-stats` (Meta), `tiktok-get-pixels`, `snapchat-get-pixel-eligibility`. Weak or missing conversion signals are a common root cause.
5. Report the likely cause, the evidence, and the fix.

### Launch a lead generation campaign end to end

1. Ask for the offer, audience, markets, daily budget, platforms and timeline.
2. `jusform-create-form`, then write the landing page HTML (section 4, "Landing pages and lead capture"). The user publishes it to `just.page` from the Just.ad app and gives you the URL.
3. On each chosen platform, look up the page or identity, the pixel, locations and interests, upload the creatives, and build campaign → ad set / group / squad → ad, all paused, with the `just.page` URL plus UTMs (`utm_source` per platform, `utm_campaign` = campaign name).
4. On Meta, offer a native lead form creative as an alternative or an A/B test.
5. Summarize everything, get an explicit go-ahead, activate, then offer a scheduled daily lead and CPL report on WhatsApp.
6. Leads appear in Lead Center. Suggest connecting Google Sheets there if the sales team works from a sheet.

### Google Search campaign from scratch

1. `google_ads_generate_keyword_ideas` from the user's site URL or seed terms. Pick tight themes with volume and sensible bids.
2. `google_ads_create_full_campaign`: one ad group per theme, a responsive search ad with 8–15 distinct headlines and 3–4 descriptions, keywords in phrase and exact match, and location and language targeting.
3. Add negatives (jobs, free, competitors if requested), sitelinks and callouts.
4. Paused until the user approves.

### Creative refresh

1. Rank ads by spend and cost per result over the last 14–30 days. Flag fatigue: rising frequency or CPM with falling CTR.
2. Propose new angles and copy based on what's winning. Use previews (`facebook-get-ad-preview`, `snapchat-get-ad-preview`) to show current ads.
3. Upload new media from public URLs, create new creatives and ads alongside the old ones (paused), then activate on approval and pause the losers.

### Budget pacing and reallocation

1. Compare spend so far against the monthly or flight budget and each campaign's cost per result.
2. Recommend moves from weak to strong campaigns or platforms with the numbers behind them. Apply budget changes only after confirmation, then read them back.

### Ads on WhatsApp: automated reports and alerts

This is the one thing the user can't get from you alone, so don't wait to be asked. After any analysis the user may want again, offer to send it to their WhatsApp on a schedule: a morning spend and leads brief, a Monday cross-platform summary, a daily alert when CPL rises more than 20% or a campaign stops delivering, or a month-end report by email for the client. Write the prompt so it names the advertiser, platforms, metrics, comparison period and a WhatsApp-friendly format. After creating it, confirm the label, schedule, timezone and recipients.

### Follow the agency's naming convention

If the advertiser uses Guard, campaigns built here must still match their naming taxonomy or they'll be flagged in the app. Look at existing campaign names first and copy the pattern (for example `MKT_Platform_Objective_Audience_Date`), or ask the user for it before creating anything.

### Ask about true ROAS

Platform-reported conversions over-count. If the user asks what really drove revenue, give the platform numbers, say they're platform-claimed, and point them to Tracking in the Just.ad app for verified revenue, attribution models and new-vs-returning customers.

## 6. The marketer's brain: strategy playbooks

Section 5 covers running campaigns. This section covers the thinking a senior marketer does before and around them: research, planning, creative strategy and audits. Use these whenever the user asks a strategic question, starts something new, or asks "what should I do?". Combine the JustAd tools (real account data, keyword volumes, audience and targeting lookups) with your own marketing expertise.

### How a super marketer thinks

Apply these in every recommendation:

- **Start from the business, not the platform.** Know the product, price, margin, average order value, sales cycle and goal (sales, leads, installs, awareness). Turn them into targets: break-even ROAS = 1 ÷ gross margin, and target CPA = allowed acquisition cost per customer (higher when repeat purchases or lifetime value justify it). Ask for these numbers if you don't have them, or state your assumptions.
- **Match the channel to intent.** Google Search captures demand that already exists. Meta, TikTok and Snapchat create demand with creative. Demand Gen and YouTube sit in between. A healthy plan usually has both.
- **Think in funnels.** Cold prospecting, warm retargeting (site visitors, video viewers, engagers) and hot conversion (cart abandoners, past leads). Each stage needs different messaging, budget and KPIs.
- **Creative is the targeting.** On Meta, TikTok and Snapchat, broad audiences with strong, varied creative usually beat narrow interest stacks. Test angles and hooks, not button colors.
- **Respect the algorithm.** Don't edit campaigns in their learning phase. Give each ad set or ad group enough budget to reach about 50 conversions a week where possible. Consolidate rather than fragment.
- **One variable at a time.** Every test has a hypothesis, one changed variable, a success metric and a minimum spend or duration before calling it.
- **Platform numbers over-count.** Treat platform-reported conversions as directional. For real ROAS, point to Tracking in the Just.ad app.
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
4. Recommend the audience structure per funnel stage. For lookalikes and retargeting built from verified customers, point to Audiences and Tracking in the Just.ad app.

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
6. Plan the test: how many creatives per ad set, budget, and when to judge them. Then build them paused (section 5, "Creative refresh").

### Full account audit

Use for "audit my account", new clients, or before an agency pitch.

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
3. Deliver the fixes ranked by expected impact, then offer to write an improved version as a `just.page` landing page with a JustAd form (section 4).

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
3. Write it in the client's language and currency. Offer a monthly email version with `justcron-create-task`, and point to Dashboards and Decks in the Just.ad app for branded, shareable versions on `just.page`.

## 7. Working rules

### Reading data

- Start from the top of the hierarchy to get real ids. Never invent ids for pages, identities, pixels, interests, locations or media; look them up with the matching `get-` / `search-` tool.
- For "how are my ads doing" across platforms, query every connected platform with the same date range and show spend, results and cost per result side by side. Say which platforms aren't connected or returned nothing.
- Report money in the ad account's currency. Convert Google micros.

### Creating and changing

- New campaigns, ad sets, ad groups and ads are created **paused**. Build the full structure, then summarize it for the user (objective, budget, schedule, targeting, creative, destination URL) and ask before going live.
- Only activate after the user explicitly says so: `facebook-activate-entity`, the TikTok `update-*-status` tools with `ENABLE`, `snapchat-update-entity-status` with `ACTIVE`, `google_ads_update_campaign` / `google_ads_update_ad`. Activation starts spending money.
- Confirm before budget increases, pausing live campaigns, deletions or bulk changes. After any change, read the entity back and report what changed.
- Media tools upload from a public URL. If the user only has a local file, ask for a link.

## 8. Errors

- **No credentials / not connected for a platform:** that platform isn't connected for the selected advertiser. Tell the user to connect it in the Just.ad app, or switch to an advertiser that has it.
- **"Authentication required", 401, or "You no longer have access to this agency":** the connection expired or their access changed. Ask the user to sign in to JustAd again (section 1).
- **"Invalid advertiser":** the selected advertiser isn't accessible any more. Call `justad_list_advertisers` and switch.
- **Platform validation errors:** read the message, fix the parameters (often a missing id, wrong enum value, or budget below the platform minimum) and retry once. Don't loop.
- **Meta delivery problems:** `facebook-get-errors` lists what blocks delivery.
