# JustAd for Claude

Manage your ads on Meta (Facebook and Instagram), TikTok, Google Ads and Snapchat from Claude, through your [Just.ad](https://just.ad) account. Ask how your campaigns are doing across every platform, diagnose what's underperforming, build complete campaigns, create lead capture forms for landing pages hosted on `just.page`, and get recurring reports and alerts delivered to your WhatsApp or email.

## What you can do

- **Cross-platform reporting:** spend, results, cost per result and ROAS side by side for every connected platform, with period comparisons and recommended actions.
- **Campaign management:** browse and edit campaigns, ad sets, ad groups and ads; upload creatives; search targeting options; manage Google Ads keywords, negatives and extensions; check pixel and dataset health. New campaigns are always created paused, and Claude asks before anything goes live.
- **Lead generation:** create JustAd Forms lead endpoints and landing pages for `just.page`. Leads are collected in Lead Center in the Just.ad app.
- **Reports and alerts on WhatsApp:** schedule daily, weekly or monthly AI reports and alerts that JustAd runs for you and sends to WhatsApp or email, even when Claude isn't open.
- **Multiple brands:** switch between the advertisers in your agencies from the chat.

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
