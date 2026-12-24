---
name: create-presentation
description: Create or edit a slide deck for a marketing review, client pitch, campaign report, performance recap or quarterly review, using real data from the user's JustAd ad accounts. Use when the user says "create a presentation", "make me a deck", "I need slides for a client meeting", "build a quarterly review deck", or asks to add, change or remove slides in a deck made in this chat. For a single-page visual report use the create-dashboard skill, for a web page that collects leads use create-landing-page, and for recurring reports by email or WhatsApp use schedule-report.
---

# Create a presentation

Build a marketing deck the user can present or send to a client, backed by real numbers from their ad accounts. You write the deck file yourself; the JustAd tools only supply the data.

## 1. Settle the brief

Use what the user already said, then ask only for what is missing, in one message:

- **Topic and audience:** who will see it, and what they should decide or understand by the end.
- **Data scope:** which platforms, accounts or campaigns, and the date range. Skip this if the deck needs no account data.
- **Style:** corporate, modern, minimal, bold or creative. Default to modern.
- **Colors:** the brand's own colors if the user has them, otherwise one of the palettes below.
- **Language:** default to the language the user is writing in. Lay Arabic and Hebrew decks out right to left.
- **Format:** PowerPoint (PPTX) or a self-contained HTML deck that prints to PDF. If you can create PPTX files in this client, recommend PPTX because the client can edit it. Otherwise make the HTML deck and say so.

| Palette | Primary | Accent |
| --- | --- | --- |
| Blue professional | `#1e40af` | `#3b82f6` |
| Dark elegant | `#1f2937` | `#f59e0b` |
| Green fresh | `#065f46` | `#10b981` |
| Red bold | `#991b1b` | `#ef4444` |
| Purple creative | `#5b21b6` | `#8b5cf6` |

## 2. Get the data

Skip this step if the deck uses no account data.

1. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill. Otherwise call it and confirm the advertiser.
2. Pull the period and the equal-length period before it from each platform in scope: `facebook-get-insights`, `tiktok-get-insights`, `snapchat-get-insights`, and `google_ads_query` for Google Ads. Google and Snapchat return money in micros, so divide by 1,000,000.
3. Collect the figures before you write any slide. Compute totals and changes from the raw numbers, not from rounded ones.

Rules for the numbers:

- Every figure comes from a tool result or from the user. If something isn't available, leave it out or say it's missing. Never fill a gap with a plausible number.
- Keep each account's own currency. If accounts use different currencies, show them separately instead of adding them up.
- Conversions and ROAS are what each platform claims, and platforms can claim the same sale. Say so on the slide that compares or adds them.
- Label forecasts and benchmarks as estimates and give their basis.

## 3. Agree the outline

Plan 6 to 12 slides unless the user asks for a different length. Show the outline as a numbered list with one line per slide, and let the user adjust it before you build. If they asked you to just build it, go ahead.

A performance review usually runs:

1. Title: client, period, date
2. Executive summary: three takeaways
3. KPIs against the previous period, and against targets if the user gave them
4. Results by platform
5. Trend over the period
6. What worked: top campaigns or ads, and why
7. What didn't, and the likely cause
8. Audience or placement insight
9. Actions taken or recommended
10. Next period: plan, budget and targets

A pitch usually runs: title, the client's situation, the opportunity, strategy, channel plan, creative direction, budget and forecast, timeline, how success is measured, next steps.

## 4. Build the deck

- One idea per slide. Write the title as the takeaway ("TikTok cut cost per lead by 18%"), not a label ("TikTok results").
- At most about 5 short bullets or one chart or table per slide. Put the detail in the speaker notes.
- Choose the chart by the question: line for change over time, bar for comparing items, a table for exact values. Use a pie or donut only for a few parts of one whole.
- Show the date range and the source platform on every slide with data.
- Keep the type large enough to read in a room: about 32pt or more for titles and 18pt or more for body text. Check that text has strong contrast with its background.
- Use the same margins, fonts and colors throughout.
- Add speaker notes with the talking points and where the numbers came from.

For an HTML deck, write one self-contained file with inline CSS and JavaScript and no external libraries, fonts or images. Give it 16:9 slides, arrow-key navigation, a visible slide number, and print styles that put one slide on each page so "Print to PDF" works. HTML-escape campaign and ad names.

Before you hand it over, look through every slide if you can render them. Check for text that overflows or is cut off, and check each number against the data you pulled.

Then tell the user where the file is, how many slides it has, and anything you left out or assumed. Offer changes. To share it from JustAd's hosting, they can use the JustAd app, where its AI chat creates and publishes decks.

## 5. Change an existing deck

- Edit the existing file. Don't rebuild the deck unless the user asks for a new one.
- Work out which slide they mean from its number or topic. If it isn't clear, ask.
- A new slide matches the deck's style and goes where the user says: a hero slide first, "after slide 3" in fourth place, otherwise before the closing slide. Update the slide numbers.
- If a figure changes, update it everywhere it appears, including the summary and the notes.
- If the deck isn't in this chat or in a file you can read, ask the user for it.
