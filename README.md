# JustAd for Claude: the AI Marketing OS

**Give Claude the brain of a super marketer. Research, plan, build, audit, present and report on your Meta, TikTok, Google Ads and Snapchat marketing, all from one chat.**

[Just.ad](https://just.ad) is the AI Marketing OS for businesses and agencies: every ad platform you run, with one brain on top. This plugin plugs that brain into Claude. Instead of a chatbot that can only talk about marketing, Claude gets live access to your ad accounts and the playbooks of a senior performance marketer. It can read the real numbers, find what's working and what's wasting money, build campaigns step by step, turn results into dashboards and decks your clients can read, and keep watch on your results even when you're not chatting.

AI is just the interface. JustAd is the advantage.

## Think like a super marketer

With JustAd, Claude works the way an experienced media buyer does:

- **Sees the whole picture.** Meta (Facebook and Instagram), TikTok, Google Ads and Snapchat side by side, with the same date range and the same metrics: spend, results, cost per result and ROAS.
- **Diagnoses before it acts.** When a campaign dips, it checks delivery errors, breaks results down by placement, age, gender, country and day, and checks pixel and conversion-signal health to find the real cause.
- **Recommends concrete moves.** Every review ends with specific actions, such as shifting budget from a weak campaign to a strong one, pausing a losing ad, or refreshing a fatigued creative, along with the numbers behind each one.
- **Builds like a pro.** Full campaigns from objective to ad, with targeting, keywords, negatives, extensions, creatives and UTM-tagged landing pages, following your agency's naming conventions.
- **Never sleeps.** Scheduled reports and alerts run on JustAd's servers and reach your WhatsApp or email, even when Claude isn't open. Those messages are written by a separate AI model, Anthropic's Claude running on Amazon Bedrock (AWS), not by the Claude you're chatting with.
- **Checks in before spending (by instruction, not enforced).** The plugin's instructions tell Claude to create new campaigns paused, summarize the plan, and ask you before anything goes live, raises a budget, or makes bulk changes. The JustAd tools themselves don't enforce this: they make changes in your ad accounts as soon as they're called, and a create call can set a campaign live. Review what Claude proposes before you approve it, and keep tool approval prompts turned on in your Claude client.

## What you can do

- **Cross-platform reporting:** one view of every connected platform, with period-over-period comparisons, top and bottom campaigns, and recommended actions.
- **Performance audits:** ask "why is my CPA up?" or "where am I wasting money?" and get findings with evidence, a Healthy, Watch or Fix verdict, and a ranked action list.
- **Account comparisons:** put two accounts, brands or platforms head to head, and see which performs better, why, and what each can borrow from the other.
- **Shareable dashboards:** turn live ad data into a designed HTML dashboard that works offline, prints to PDF, and supports your brand color and logo.
- **Client-ready presentations:** get a slide deck for a campaign report, quarterly review or client pitch, built from your real numbers.
- **Campaign management:** browse and edit campaigns, ad sets, ad groups and ads; upload creatives; search targeting options; manage Google Ads keywords, negatives and extensions; and check pixel and dataset health.
- **Launch by chat:** describe the offer, audience, markets and budget, and Claude builds the campaign on each platform you choose. Take the quick path, where Claude drafts the plan from your account history, or decide each step yourself. Claude is instructed to create it paused and ask before turning it on.
- **Landing pages and lead generation:** create JustAd Forms lead endpoints and landing pages for `just.page`, in any language including Arabic, with tracking pixels, consent handling and UTM capture. You publish the page from the Just.ad app. Leads are collected in Lead Center in the Just.ad app.
- **Reports and alerts on WhatsApp:** schedule daily, weekly or monthly AI reports and alerts, such as a morning spend brief or a warning when your cost per lead jumps, sent to WhatsApp or email. JustAd writes each report with Anthropic's Claude on Amazon Bedrock (AWS).
- **Every brand, one workspace:** agencies can switch between client advertisers from the chat.

## Marketing strategy, not just ad buttons

The plugin also gives Claude the playbooks a senior marketer uses before and around a campaign:

- **Market research and sizing:** search demand by theme and country, social audience sizes, competition and the best entry angle.
- **Keyword planning:** ideas, volumes and CPC ranges, intent classification, tight ad group themes, match types, negative lists and a budget check, then a campaign built from the plan (Claude is instructed to create it paused).
- **Competitor research:** the keyword themes competitors target, their offers and positioning, and the gaps you can own.
- **Audience and persona research:** who actually converts in your data, persona profiles, and how to target each one on every platform.
- **Media plans and budget allocation:** a split by platform and funnel stage, forecasts from your own history, and the rules for moving budget.
- **Creative strategy and copywriting:** angle matrices, hooks, scripts and briefs, platform-ready copy, and native Arabic and English versions for MENA markets.
- **Audits:** full account audits with a scorecard and fix list, plus landing page and conversion audits.
- **Testing and scaling:** a prioritized testing roadmap, and rules for scaling winners gradually, with WhatsApp alerts when results slip.
- **Seasonal calendars:** Ramadan, Eid, White Friday, 11.11, national days and other moments, timed with real search-demand peaks.
- **Client-ready reports:** executive summaries for agencies and managers, delivered monthly by email if you like.

Claude backs every recommendation with numbers from your accounts and JustAd's research tools, and clearly marks anything that's an estimate.

Some parts of the Just.ad platform are only in the Just.ad app. These include first-party tracking and attribution (real ROAS, deduplicated across platforms), the Command Center dashboard, publishing pages to `just.page`, Guard and Just Credit. When you need one of them, Claude does what it can in the chat and tells you where to go in the app.

## Guided workflows

The step-by-step workflows from the JustAd AI chat, adapted for Claude. Ask in plain language and Claude picks the right one. In Claude Code you can also run one directly, for example `/justad:performance-audit`.

| Skill | What it does |
| --- | --- |
| `create-facebook-campaign` | Builds a Meta campaign, with a pixel health check first |
| `create-google-campaign` | Builds Search and Demand Gen campaigns, with keywords checked against real volumes and CPC. Performance Max, Shopping, Display and App campaigns are finished in Google Ads |
| `create-tiktok-campaign` | Builds a TikTok campaign, including Spark Ads |
| `create-snapchat-campaign` | Builds a Snapchat campaign, with a pixel eligibility check first |
| `performance-audit` | Audits an account, campaign or ad, or answers a question such as "why is my CPA up?" or "where am I wasting money?" |
| `compare-accounts` | Compares two ad accounts, on the same platform or across platforms |
| `create-dashboard` | Makes a shareable HTML performance dashboard that prints to PDF |
| `create-landing-page` | Writes a landing page with a lead form, tracking and consent, ready to publish from the Just.ad app |
| `create-presentation` | Makes a slide deck from your ad data |
| `schedule-report` | Schedules reports and alerts by WhatsApp or email, and manages existing ones |

The campaign workflows offer a quick path, where Claude drafts the plan from your account history, and a detailed path, where you decide each step.

## Commands

| Command | What it does |
| --- | --- |
| `/justad:connect` | Sign in to JustAd and choose the advertiser to work with |
| `/justad:weekly-report` | Cross-platform performance review with recommended actions |
| `/justad:account-audit` | Full audit of every connected account: wasted spend, tracking gaps, a scorecard and a prioritized fix list |
| `/justad:market-research` | Demand, audience size and competition for a product in a market, with an entry plan |
| `/justad:keyword-plan` | Google Ads keyword plan with intent, themes, match types, negatives and a budget check |
| `/justad:media-plan` | Budget allocation and forecast across platforms, with phases and KPIs |
| `/justad:creative-brief` | Winning-ad analysis, new angles, scripts and ready-to-use ad copy per platform |
| `/justad:lead-campaign` | Plan and build a lead generation campaign with a form, landing page and ads, then ask before launch |
| `/justad:whatsapp-alert` | Schedule a recurring report or alert to WhatsApp or email |

You can also just ask in plain language, for example "How did my ads do last week?", "Is there demand for meal prep delivery in Riyadh?", "Plan how to spend $10,000 next month" or "WhatsApp me yesterday's spend every morning at 8".

## Requirements

- A Just.ad account. Sign up at [just.ad](https://just.ad).
- Ad accounts connected to your advertiser in the Just.ad app (Integrations).

## Setup

JustAd requires you to sign in once after installing. Until you do, Claude can't see your JustAd tools.

1. Install the plugin.
2. Sign in to JustAd:
   - **Claude Code:** run `/mcp`, select **justad**, then choose **Authenticate**.
   - **Claude.ai or Claude Desktop:** open **Settings → Connectors**, find **JustAd**, and click **Connect**.

   You can also run `/justad:connect` or ask Claude about your ads, and Claude will walk you through it.
3. In the browser window that opens, sign in with your Just.ad phone number or email and password, enter the 6-digit verification code, and choose the advertiser to work with.

No API keys are needed. The plugin itself stores no credentials; your Claude client keeps the sign-in token. You can disconnect Claude at any time from your client's connector or MCP settings. Disconnecting does not stop scheduled reports and alerts, because they run on JustAd's servers: pause or delete them first (ask Claude, or use Scheduled Tasks in the Just.ad app), and disconnect your ad accounts in the Just.ad app if you want JustAd to stop accessing them.

## How it works and what data it sends

This plugin contains no code that runs on your machine. It adds one remote MCP server, plus skills and commands that tell Claude how to use it: `justad` (the tools and campaign playbooks), `justad-strategy` (marketing strategy playbooks), `justad-connect` (sign-in help) and the ten guided workflows listed above.

- **MCP server:** `https://mcp.just.ad/mcp`, operated by JustAd. Claude sends your tool requests (for example "get campaign insights" or "create ad set") to this server.
- **Sign-in:** OAuth 2.1. You sign in on JustAd's own pages, backed by the Just Identity service at `id.justad.ai`. Claude receives an access token, never your password. The token works for every agency and advertiser your Just.ad account can access: the advertiser you choose at sign-in is only the starting one, and Claude can switch to any of the others.
- **Ad platforms:** the JustAd server calls the Meta, TikTok, Google Ads and Snapchat APIs using the ad accounts already connected to your advertiser in Just.ad, and returns the results to Claude. Write tools (such as creating, activating or changing the budget of campaigns) take effect in those ad accounts immediately when called; the server does not ask for a second confirmation.
- **Lead forms:** forms you create, and the leads submitted on your `just.page` landing pages (including the personal details visitors enter), are stored by JustAd Forms (`justform.ai`) and shown in your Lead Center.
- **Scheduled tasks:** when you schedule a report or alert, the prompt, schedule and the WhatsApp numbers or email addresses you provide are stored by JustAd. At the scheduled time, JustAd sends the prompt and your advertiser's ad data to another AI model, Anthropic's Claude running on Amazon Bedrock (operated by Amazon Web Services), which writes the report. JustAd then sends that report to your recipients by WhatsApp (through Meta's WhatsApp service) or by email. Tasks keep running on schedule until you pause or delete them. The report you receive is written by that model, not by the Claude you scheduled it from.

Everything the plugin can access is limited to the agencies and advertisers your Just.ad account has access to.

## Support

Visit [just.ad](https://just.ad) to contact the JustAd team.

## License

MIT. See [LICENSE](LICENSE).
