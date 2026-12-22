# JustAd for Claude

**Give Claude the brain of a super marketer.**

[Just.ad](https://just.ad) is the AI Marketing OS for businesses and agencies: every ad platform you run, with one brain on top. This plugin plugs that brain into Claude. Instead of a chatbot that can only talk about marketing, Claude gets live access to your ad accounts and the playbooks of a senior performance marketer. It can read the real numbers, find what's working and what's wasting money, build complete campaigns, and keep watch on your results even when you're not chatting.

AI is just the interface. JustAd is the advantage.

## Think like a super marketer

With JustAd, Claude works the way an experienced media buyer does:

- **Sees the whole picture.** Meta (Facebook and Instagram), TikTok, Google Ads and Snapchat side by side, with the same date range and the same metrics: spend, results, cost per result and ROAS.
- **Diagnoses before it acts.** When a campaign dips, it checks delivery errors, breaks results down by placement, age, gender, country and day, and checks pixel and conversion-signal health to find the real cause.
- **Recommends concrete moves.** Every review ends with specific actions, such as shifting budget from a weak campaign to a strong one, pausing a losing ad, or refreshing a fatigued creative, along with the numbers behind each one.
- **Builds like a pro.** Full campaigns from objective to ad, with targeting, keywords, negatives, extensions, creatives and UTM-tagged landing pages, following your agency's naming conventions.
- **Never sleeps.** Scheduled reports and alerts run on JustAd's servers and reach your WhatsApp or email, even when Claude isn't open.
- **Stays safe with your money.** New campaigns are always created paused. Claude summarizes the plan and asks before anything goes live, raises a budget, or makes bulk changes.

## What you can do

- **Cross-platform reporting:** one view of every connected platform, with period-over-period comparisons, top and bottom campaigns, and recommended actions.
- **Campaign management:** browse and edit campaigns, ad sets, ad groups and ads; upload creatives; search targeting options; manage Google Ads keywords, negatives and extensions; and check pixel and dataset health.
- **Launch by chat:** describe the offer, audience, markets and budget, and Claude builds the campaign on each platform you choose, ready for your approval.
- **Landing pages and lead generation:** create JustAd Forms lead endpoints and landing pages for `just.page`. Leads are collected in Lead Center in the Just.ad app.
- **Reports and alerts on WhatsApp:** schedule daily, weekly or monthly AI reports and alerts, such as a morning spend brief or a warning when your cost per lead jumps, sent to WhatsApp or email.
- **Every brand, one workspace:** agencies can switch between client advertisers from the chat.

Some parts of the Just.ad platform are only in the Just.ad app. These include first-party tracking and attribution (real ROAS, deduplicated across platforms), the Command Center dashboard, publishing pages to `just.page`, Guard and Just.credit. When you need one of them, Claude does what it can in the chat and tells you where to go in the app.

## Commands

| Command | What it does |
| --- | --- |
| `/justad:weekly-report` | Cross-platform performance review with recommended actions |
| `/justad:whatsapp-alert` | Schedule a recurring report or alert to WhatsApp or email |
| `/justad:lead-campaign` | Plan and build a lead generation campaign with a form, landing page and paused ads |

You can also just ask in plain language, for example "How did my ads do last week?" or "WhatsApp me yesterday's spend every morning at 8".

## Requirements

- A Just.ad account. Sign up at [just.ad](https://just.ad).
- Ad accounts connected to your advertiser in the Just.ad app (Integrations).

## Setup

1. Install the plugin.
2. When Claude asks you to connect JustAd (in Claude Code: `/mcp` → **justad** → **Authenticate**), a browser window opens.
3. Sign in with your Just.ad phone number or email and password, enter the 6-digit verification code, and choose the advertiser to work with.

No API keys are needed and the plugin stores no credentials on your machine. You can disconnect at any time from your client's connector or MCP settings.

## How it works and what data it sends

This plugin contains no code that runs on your machine. It adds one remote MCP server and a skill and commands that tell Claude how to use it.

- **MCP server:** `https://mcp.just.ad/mcp`, operated by JustAd. Claude sends your tool requests (for example "get campaign insights" or "create ad set") to this server.
- **Sign-in:** OAuth 2.1. You sign in on JustAd's own pages, backed by the Just Identity service at `id.justad.ai`. Claude receives an access token for the advertiser you chose, never your password.
- **Ad platforms:** the JustAd server calls the Meta, TikTok, Google Ads and Snapchat APIs using the ad accounts already connected to your advertiser in Just.ad, and returns the results to Claude. Changes you approve (such as creating or activating campaigns) are made in those ad accounts.
- **Lead forms:** forms you create are stored by JustAd Forms (`justform.ai`). Leads submitted on your `just.page` landing pages go to your Lead Center.
- **Scheduled tasks:** when you schedule a report or alert, the prompt, schedule and the WhatsApp numbers or email addresses you provide are stored by JustAd. JustAd runs the prompt at the scheduled time and sends the result to those recipients.

Everything the plugin can access is limited to the agencies and advertisers your Just.ad account has access to.

## Support

Visit [just.ad](https://just.ad) to contact the JustAd team.

## License

MIT. See [LICENSE](LICENSE).
