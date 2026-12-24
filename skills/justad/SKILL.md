---
name: justad
description: Use the JustAd tools (the justad MCP server) to manage Meta (Facebook/Instagram), TikTok, Google Ads and Snapchat ad accounts, JustAd Forms lead capture for landing pages hosted by JustAd, and scheduled AI reports and alerts delivered to WhatsApp or email (written by Anthropic's Claude on Amazon Bedrock, run by JustAd), and to explain how they fit with the rest of JustAd (Lead Center, Tracking, Guard, dashboards). Use when the user asks what JustAd can do, asks about ad campaigns, performance, spend, ROAS, creatives, audiences, keywords or pixels, wants to create, edit, pause or launch ads, build a landing page or lead form, check their leads, or get recurring reports or alerts on WhatsApp.
---

# JustAd

The `justad` MCP server gives you the user's JustAd workspace. Tools act on one selected **advertiser** (a brand or client inside an agency) at a time, and the connection can switch to any advertiser the user's JustAd account can access:

- **Ad platforms:** the Meta, TikTok, Google Ads and Snapchat accounts connected to that advertiser. Read performance, build campaigns end to end, upload creatives, manage targeting, keywords and pixels.
- **JustAd Forms:** lead capture endpoints for landing pages hosted by JustAd. Leads land in the advertiser's Lead Center in the JustAd app.
- **Scheduled AI tasks on WhatsApp and email:** recurring prompts (daily, weekly or monthly reports, alerts, summaries) that JustAd runs on its own servers and delivers to the user's WhatsApp or inbox. This is something you can't do by yourself: you only act while the user is chatting, and you can't send WhatsApp messages. Offer it whenever the user wants something regularly.

## 1. Connect

This plugin adds the `justad` server. If its tools (such as `justad_list_advertisers`) aren't available or return "Authentication required", the user needs to sign in. Follow the justad-connect skill, which has the steps for each Claude client.

You cannot complete the sign-in for the user. When the browser opens, tell them:

1. Sign in with the phone number or email of their JustAd account and their password.
2. Enter the 6-digit code sent by WhatsApp, SMS, email or their authenticator app.
3. If asked, choose the advertiser to work with. They can switch later from the chat.

Users without an account can sign up on the JustAd website.

## 2. Confirm the workspace

Before anything else, call `justad_list_advertisers` and tell the user which advertiser is selected (and its agency). Every other tool acts on that advertiser.

To work on another advertiser, call `justad_switch_advertiser` with its `advertiser_id`. It applies to all following calls, including forms and scheduled tasks. Never guess an id; take it from `justad_list_advertisers`.

If a platform's tools return "no credentials", that platform isn't connected for this advertiser. Don't treat it as an error in a cross-platform report; just say it isn't connected.

## 3. JustAd at a glance

JustAd is an AI-first ad operations platform for agencies and brands. Workspaces are **agencies** (with owners, directors and users) containing **advertisers** (one per brand or client). Users reach it two ways: the JustAd app (with its built-in JustAd AI chat) or their own AI assistant through this plugin, which is the free option. Know the whole product so you can do what's possible here and point the user to the right place for the rest.

| Feature | What it does | Here (plugin) | In the JustAd app |
| --- | --- | --- | --- |
| Integrations | Connect Meta, Google Ads, TikTok and Snapchat accounts to an advertiser | Detect what's connected | Connect or reconnect accounts |
| Ad management | Campaigns, ad sets / groups / squads, ads, creatives, targeting, keywords, pixels | Full read and write (section 4) | Campaigns list and per-campaign dashboards |
| Dashboard | Cross-platform command center: overview, week over week, month over month, period comparison, creatives, and KPI benchmarks per platform | Rebuild any of these views from the platform tools | Set KPI benchmarks (target CPA, ROAS…) and see event intelligence alerts |
| JustAd AI chat | Chat with ad data, generate landing pages and presentations, publish them on JustAd's hosting, share chats | You are the AI here; generate the same content | Publish pages and decks |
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
- **Performance:** `facebook-get-insights` with `objectID`, `time_range` and optional breakdowns (age, gender, placement, country, hour). For metrics across many campaigns, ad sets or ads at once ("top 10 ads by CPA"), pass the ad account as `objectID` and set `level` to `campaign`, `adset` or `ad`, then sort the rows yourself. For a daily trend of the whole account, use `facebook-get-ad-entities` with `level` `account` and `time_increment` `"1"`. Don't use it for campaign, ad set or ad metrics, because they can come back missing.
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

JustAd hosts landing pages and stores every submission in the advertiser's **Lead Center**.

- `jusform-create-form` with a `name` creates a form for the current advertiser and returns its `form_id` and lead endpoint.
- `jusform-get-form` with a `form_id` returns the form name, endpoint, total leads collected, whether it is active, and whether it syncs to Google Sheets.

To build a landing page that collects leads:

1. Create the form and keep the `form_id` and the lead endpoint it returns.
2. Write a single self-contained HTML page (inline CSS and JS, mobile first, fast, clear headline, one call to action). Its form sends a JSON POST request to the exact lead endpoint returned by `jusform-create-form` (`jusform-get-form` returns it again if you need it). The JSON body is one object: `form_data` is a nested object holding the form's fields, and `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` and `utm_content` sit next to it at the top level. Read the UTM values from the page URL so leads keep their ad source. Show a thank-you state on success and an error message on failure.
3. Hosting: the endpoint only accepts submissions from pages hosted by JustAd, so the page must be published there. Publishing happens in the JustAd app (its AI chat publishes landing pages). Give the user the finished HTML and tell them to publish it from the app. Don't host it elsewhere and expect leads to arrive.
4. Use the published page URL as the destination URL in the ads you create, with UTM parameters per platform (for example `utm_source` set to `meta` and `utm_campaign` set to the campaign name).

Lead Center (in the JustAd app) is where the user sees and works their leads: per-form stats and insights, the lead list with UTM source, editing or bulk-updating lead status, the landing pages tied to each form, and Google Sheets sync. Here you can report lead **counts** per form with `jusform-get-form`. You can't list individual leads, change lead status or connect Google Sheets here; send the user to Lead Center for those.

For a Meta campaign that should collect leads without a landing page, use a Meta lead form creative (`facebook-create-ad-creative`) instead.

### Scheduled AI tasks (WhatsApp and email)

On your own you can't run on a schedule, and you can't message the user outside this chat. JustAd fills that gap: a scheduled task runs your prompt on JustAd's servers at the set time, with live access to the advertiser's ad data, and sends the result straight to the user's **WhatsApp** (or email). The user doesn't need to open any app or chat.

Proactively offer it, preferring WhatsApp for anything short and time-sensitive:

- "Every morning at 8:00, WhatsApp me yesterday's spend, leads and CPL per platform."
- "Every Monday at 9:00, send a week-over-week summary to me and my manager on WhatsApp."
- "Daily at 18:00, WhatsApp me if any campaign's CPA is 30% above its 7-day average, or if anything stopped delivering."
- "Once a month, email the full monthly report to the client." (Monthly tasks repeat on the day of the month they were created.)

Suggest a schedule after any analysis the user may want again ("Want this on WhatsApp every Monday?"). Several numbers can receive the same task, which is useful for sharing with a team or a client.

- `justcron-create-task` takes `prompt`, `label`, `frequency` (`daily` / `weekly` / `monthly`), `day_of_week` (weekly only), `time` (`HH:MM`, 24h), `timezone` (IANA, e.g. `Asia/Dubai`), `delivery_channel` (`email` or `whatsapp`), and `email` or `whatsapp_numbers` (E.164, e.g. `+971501234567`).
- The prompt runs later with no memory of this chat. Write it fully self-contained: which advertiser and platforms, which metrics and date range, the output format and language.
- WhatsApp messages are read on a phone: in the prompt, ask for a short message (key numbers, one line per platform, 1–3 actions), no tables or long paragraphs. Email can carry the full report.
- Ask the user for the time, timezone and WhatsApp number(s) or email(s) if they didn't say. Numbers must include the country code (`+971…`). Confirm the schedule back before creating it.
- `justcron-list-tasks` (filter by `active` or `paused`), `justcron-pause-task`, `justcron-delete-task` (permanent; confirm first). Resuming a paused task is done in the JustAd app. Tasks can't be edited: to change one, create a replacement and delete the old one.
- The schedule-report skill has the full workflow, including how to write the prompt.

## 5. Playbooks: getting the most out of JustAd

### Guided workflows

These jobs have their own skill, the same workflows the JustAd AI chat runs. When a request matches one, use that skill instead of the short playbooks below:

| The user wants to | Skill |
| --- | --- |
| Create a Meta, Google, TikTok or Snapchat campaign | create-facebook-campaign, create-google-campaign, create-tiktok-campaign, create-snapchat-campaign |
| Audit an account or campaign, or find out why results changed | performance-audit |
| Compare two ad accounts | compare-accounts |
| Get a shareable HTML dashboard | create-dashboard |
| Build a landing page, with or without a lead form | create-landing-page |
| Make a slide deck | create-presentation |
| Get a recurring report or alert, or manage existing ones | schedule-report |

If a request needs several, work out the order first, tell the user, and finish one before starting the next. A landing page comes before the campaign that sends traffic to it: the user publishes the page and gives you its URL, and the campaign uses that URL. For the same campaign on several platforms, agree the shared parts once (goal, audience, offer, budget split), then run each platform's skill in turn. A scheduled report comes last.

### Short playbooks

Use these when the user's request matches and no guided workflow fits better, or suggest them when the user asks what JustAd can do.

### Cross-platform performance review ("how are my ads doing?")

1. `justad_list_advertisers` to confirm the advertiser. Agree a date range (default: last 7 days vs the previous 7).
2. Pull spend, impressions, clicks, results, cost per result and ROAS (where there's purchase value) from every connected platform: `facebook-get-insights`, `tiktok-get-insights`, `snapchat-get-insights`, `google_ads_query`.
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
2. `jusform-create-form`, then write the landing page HTML (section 4, "Landing pages and lead capture"). The user publishes it from the JustAd app and gives you the URL.
3. On each chosen platform, look up the page or identity, the pixel, locations and interests, upload the creatives, and build campaign → ad set / group / squad → ad, all paused, with the published page URL plus UTMs (`utm_source` per platform, `utm_campaign` = campaign name).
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

Platform-reported conversions over-count. If the user asks what really drove revenue, give the platform numbers, say they're platform-claimed, and point them to Tracking in the JustAd app for verified revenue, attribution models and new-vs-returning customers.

## 6. Working rules

### Reading data

- Start from the top of the hierarchy to get real ids. Never invent ids for pages, identities, pixels, interests, locations or media; look them up with the matching `get-` / `search-` tool.
- For "how are my ads doing" across platforms, query every connected platform with the same date range and show spend, results and cost per result side by side. Say which platforms aren't connected or returned nothing.
- Report money in the ad account's currency. Convert Google micros.

### Creating and changing

- New campaigns, ad sets, ad groups and ads are created **paused**. Build the full structure, then summarize it for the user (objective, budget, schedule, targeting, creative, destination URL) and ask before going live.
- Only activate after the user explicitly says so: `facebook-activate-entity`, the TikTok `update-*-status` tools with `ENABLE`, `snapchat-update-entity-status` with `ACTIVE`, `google_ads_update_campaign` / `google_ads_update_ad`. Activation starts spending money.
- Confirm before budget increases, pausing live campaigns, deletions or bulk changes. After any change, read the entity back and report what changed.
- Media tools upload from a public URL. If the user only has a local file, ask for a link.

## 7. Errors

- **No credentials / not connected for a platform:** that platform isn't connected for the selected advertiser. Tell the user to connect it in the JustAd app, or switch to an advertiser that has it.
- **"Authentication required", 401, or "You no longer have access to this agency":** the connection expired or their access changed. Ask the user to sign in to JustAd again (section 1).
- **"Invalid advertiser":** the selected advertiser isn't accessible any more. Call `justad_list_advertisers` and switch.
- **Platform validation errors:** read the message, fix the parameters (often a missing id, wrong enum value, or budget below the platform minimum) and retry once. Don't loop.
- **Meta delivery problems:** `facebook-get-errors` lists what blocks delivery.
