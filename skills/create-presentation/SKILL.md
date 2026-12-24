---
name: create-presentation
description: Create or edit a slide deck for a marketing review, client pitch, campaign report or quarterly review, using real data from the user's JustAd ad accounts. Use when the user says "create a presentation", "make me a deck" or "I need slides for a client meeting", or asks to change slides in a deck made in this chat. For a one-page visual report use create-dashboard, and for recurring reports use schedule-report.
---

# Create a presentation

You write the deck file yourself; the JustAd tools only supply the data.

## 1. Settle the brief

Use what the user already said and ask only for what's missing, in one message: topic and audience, platforms and dates, style (default modern), brand colors, language (default theirs; Arabic and Hebrew decks run right to left) and format. If you can create PPTX files in this client, recommend PPTX because the client can edit it. Otherwise make a self-contained HTML deck that prints to PDF, and say so.

## 2. Get the data

Skip this if the deck uses no account data.

1. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill. Otherwise call it and confirm the advertiser.
2. Pull the period and the equal period before it from each platform in scope with `facebook-get-insights`, `tiktok-get-insights`, `snapchat-get-insights` and `google_ads_query`. Google and Snapchat return money in micros, so divide by 1,000,000.
3. Compute totals and changes from raw numbers, not rounded ones.

- Every figure comes from a tool result or the user. If something isn't available, leave it out or say it's missing.
- Keep each account's own currency. Never add up different currencies.
- Conversions and ROAS are what each platform claims, and two platforms can claim the same sale. Say so on slides that compare or add them.
- Label forecasts and benchmarks as estimates and give their basis.

## 3. Agree the outline

Plan 6 to 12 slides. Show a numbered outline and let the user adjust it, unless they asked you to just build it.

- **Review:** title, summary with three takeaways, KPIs against the previous period, platforms, trend, what worked, what didn't and why, audience or placement insight, actions, next period.
- **Pitch:** title, the client's situation, opportunity, strategy, channels, creative direction, budget and forecast, timeline, how success is measured, next steps.

## 4. Build and check

- One idea per slide, with the takeaway as the title ("TikTok cut cost per lead by 18%").
- At most 5 short bullets, or one chart or table. Put detail and number sources in the speaker notes.
- Show the date range and platform on every data slide.
- Titles about 32pt or more, body 18pt or more, with strong contrast.
- An HTML deck is one file with nothing loaded from outside, 16:9 slides, arrow-key navigation, slide numbers, and one slide per printed page. HTML-escape campaign and ad names.

Render the slides if you can. Look for cut-off text and check every number against the data. Then tell the user where the file is and what you left out or assumed. To share it from JustAd's hosting, they can create it with the AI chat in the JustAd app.

## 5. Change an existing deck

Edit the existing file rather than rebuilding it. If it isn't clear which slide they mean, ask. Match the deck's style, update the slide numbers, and change a corrected figure everywhere it appears, including the notes. If you can't read the deck, ask for the file.
