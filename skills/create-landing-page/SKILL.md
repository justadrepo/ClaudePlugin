---
name: create-landing-page
description: Build a landing page that turns traffic into leads, calls, chats, bookings, sign-ups or sales, as one self-contained HTML file with a JustAd lead form, tracking pixels, consent handling and UTM capture. Use when the user says "create a landing page", "build me a lead page", "make a sales page", "sign-up page", "booking page", "page for my campaign", "page for my TikTok ads", gives a JustAd form id to build a page around, wants a page inspired by another one, or asks to change a page made in this chat. Covers any market and language, including Arabic and other right-to-left pages. To review an existing page use the justad-strategy skill, for ads that send traffic to the page use the create-facebook-campaign, create-google-campaign, create-tiktok-campaign or create-snapchat-campaign skill, for a performance report page use create-dashboard, and for slides use create-presentation.
---

# Create a landing page

A landing page has one job: get the visitor to do one thing. Every section, field and button either helps that or comes out.

You write the page yourself as a single HTML file. `jusform-create-form` supplies the lead endpoint, and leads land in the advertiser's Lead Center. The endpoint only accepts submissions from JustAd-hosted pages, so the form fails in a local preview and on any other host. You can't publish from here: the user publishes the HTML from the JustAd app and gives you the published URL.

Reference files:

- [references/market-and-industry.md](references/market-and-industry.md): goals, form fields, images and style by industry; chat channels, formats and language rules by market. Read it while settling the brief.
- [references/tracking-and-consent.md](references/tracking-and-consent.md): finding pixel ids, setup for each platform, the event map, consent rules by country. Read it before planning tracking, and whenever the page has any tracker or form.
- [references/page-code.md](references/page-code.md): working code for the form, international phone field, submission, consent, language switch and countdown. Read it before writing the HTML.

## 1. Start

1. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill. Otherwise call it and confirm the advertiser. The form is created for whichever advertiser is selected, so a wrong one sends leads to the wrong client.
2. Reread what the user already said: traffic source, industry, language, country, brand, offer, contact details, style, form id. Never ask for something they gave you.
3. Work draft-first by default: infer what you can, ask one batch of questions for the rest, then show the plan. If the user prefers to decide each step, go step by step.

Label everything you inferred with its source in the plan ("WhatsApp: usual channel in this market") so the user can spot a wrong guess.

## 2. Settle the brief

| Decision | Infer from | Always ask or confirm |
| --- | --- | --- |
| Traffic source | The request, connected ad platforms | When it's unclear |
| Brand name, logo, color, tagline | The user's site or an earlier page they share | Logo file, unless they have none |
| Industry | The request, campaign names | When there's no signal |
| Language and countries | The request, account settings | When there's no signal. Never assume a region |
| Conversion goal | Industry (see the reference) | When two goals fit equally well |
| Offer, deadline, terms | Nothing | Always. Never reuse an old offer |
| Phone and chat ids | Nothing | Always |
| GA4 Measurement ID | An earlier page they share | Otherwise ask, or skip |
| Proof (reviews, numbers, logos, awards) | Nothing | Always. Leave the section out if there's none |
| Hero image | Nothing | Always |
| Privacy policy link | The user's site | Always confirm |

### Traffic source shapes the page

- **Paid social or search:** pixels and UTMs matter most. The headline repeats the ad's promise. If no ad platform is connected, say the page will have no pixel coverage until one is, and continue.
- **Organic search:** a full title, description, headings that match the query, and an FAQ that answers real questions.
- **Email, influencer or partner:** name the partner if agreed, and keep a `ref` parameter from the URL with the lead.
- **QR, event or offline:** larger type (18px or more), 56px tap targets, very short form. The endpoint allows 100 requests per 15 minutes per IP address, so warn the user if many visitors will share one venue network.
- **Internal test only:** no live pixels, and a visible "Test page" ribbon.

### Goal

Pick one primary goal. A second action (call, chat) can support it but must look secondary.

| Goal | Form | Call to action | Counts as a conversion when |
| --- | --- | --- | --- |
| Lead | Name, phone or email, one qualifying question | Get my free quote | The endpoint accepts the lead |
| Booking | Name, phone, preferred date and time | Book my visit | The endpoint accepts the request |
| Sign-up or trial | Name, work email | Start my free trial | The endpoint accepts it |
| Phone call | None | Call now | The visitor taps the number |
| Chat | None | Chat on WhatsApp (or the local app) | The visitor opens the chat |
| Direct sale | None, or an order request | Buy now | Checkout confirms payment, on the checkout's own page |
| Donation | None, or a pledge form | Donate now | Same as direct sale |
| App install | None | Get the app | The store or app SDK reports it |

- The form collects a booking request, not a confirmed slot. Say so on the page ("We'll confirm your time by phone") unless the user has a booking tool to link to.
- Never collect passwords, card numbers, national ids or medical details in the form. Everything is stored as plain lead data. For a sign-up, collect the email and let the user's product create the account.
- Direct sale and donation need a checkout: ask for the payment link or store URL and make the button a plain link to it. If payment is by bank transfer or arranged later, treat the goal as a lead.
- A phone goal needs a real number and a chat goal needs a real chat id. If the user won't give one, change the goal. Don't build a page with no way to convert.
- For an app, ask for both store links and show only the stores that exist.

### Offer

Ask what it is in one line, whether it ends, and what the terms are.

- **Deadline:** get the exact date, time and timezone. It must be in the future. A countdown needs a real deadline; past about 30 days it adds little urgency, so suggest a plain date instead. When it reaches zero the offer disappears from the page.
- **Limited quantity:** state the limit as text ("First 50 bookings"). Never show a live "only 3 left" counter, because the page can't know the number.
- **Ongoing or none:** lead with the benefit and the proof. No timer.

## 3. Form and contact channels

Ask for as little as the sales team needs: three or four fields, five required at most. Each extra field costs submissions, so every one needs a use.

- `jusform-create-form` takes only a `name`. The fields live in your HTML, so you can add or change them later without a new form.
- Use short, stable, lowercase field keys (`name`, `email`, `phone`, `service`, `preferred_date`). Send every key on every submission, with an empty string when it's blank. Google Sheets sync lines columns up by position, so a missing key shifts the row.
- Send flat text values. The form can't take file uploads.
- Marketing opt-in is a separate, unticked, optional checkbox. Send it as `yes` or `no`.

**Existing form:** if the user gives a form id, call `jusform-get-form` instead of creating one. Use its `endpoint`, and tell them the form name and `total_leads`. If `is_active` is false, stop: it rejects leads. Ask them to reactivate it in the JustAd app or approve a new form. If it isn't found, the id is wrong or belongs to another advertiser. No tool lists forms, so ask for the id when the user mentions one without giving it.

**Contact buttons:** offer the chat app people use in that market (the reference has the table). Check phone and WhatsApp numbers include the country code: a plus sign and 7 to 15 digits. Prefill the chat message with the offer.

## 4. Tracking

1. For each connected platform the page will get traffic from, look up the pixel with `facebook-get-pixels`, `tiktok-get-pixels` or `snapchat-get-pixels`, and Google Ads conversion actions with `google_ads_query`. If there are several, recommend the most active one that belongs to this brand and let the user choose.
2. Ask for the GA4 Measurement ID (`G-` and 8 to 12 letters and digits). No tool returns it. If they have none, tell them where to create it or skip it.
3. Pick the consent mode from the countries.

Paid traffic with no pixel for that platform is a serious gap: the campaign can't optimize for conversions. Say so before going on. Never invent an id or leave a placeholder one in the page.

## 5. Design and images

**Style.** Match the user's logo and site first. Otherwise use the industry default from the reference. If they share a page they like (a link you can open, a screenshot or its HTML), take the structure and rhythm from it, not its text, images or code.

**Color.** One brand color for the main action, neutrals for the rest. If the brand color fails contrast against its text, darken it for buttons and tell the user. With no brand color given, propose one and label it as your choice.

**Images.** Use only images the user supplies: a public URL, or a local file you can compress and embed. Aim for under 500 KB for the hero and 300 KB for others. Never invent an image URL, and don't present stock or generated images as the user's work, staff, premises or results. With no hero image, offer to wait for one, let the user choose a licensed stock photo, or build a type-led hero on the brand color. With no logo, set the brand name as text.

Look at each image and flag anything that will hurt: watermark, blur, text baked in, wrong orientation.

### Page structure

Start from this order and drop what has no real content:

1. **Header:** logo, phone or language switch. No navigation menu.
2. **Hero:** headline, subheadline, call to action, image, and the offer if there is one. The button must be visible without scrolling on a 375 by 667 screen. For lead goals, put the form in or right after the hero.
3. **Proof strip:** only real ratings, client logos, licences or numbers the user gave you.
4. **Benefits:** 3 to 6, each a result for the visitor rather than a feature.
5. **How it works:** three steps, ending with what happens after they submit.
6. **Industry section:** gallery, menu, curriculum, vehicle details, floor plans, before and after.
7. **Testimonials:** real quotes with permission to use them.
8. **FAQ:** 3 to 6 questions covering price, timing, terms and the main objection.
9. **Form or final call to action,** repeating the offer.
10. **Footer:** business name, contact, privacy policy, terms, privacy choices.

## 6. Copy

Write 3 to 5 numbered options for the headline, subheadline and call to action, each from a different angle, and recommend one. Give one version of the benefits, the success message and the rest, and invite edits. If the user asked you to just build it, use your recommended options and say so.

| Field | Limit | Rule |
| --- | --- | --- |
| Headline | 60 characters | The result or offer in plain words, matching the ad |
| Subheadline | 120 | Who it's for and why to believe it |
| Benefit | 80 each | One idea each |
| Call to action | 25 | Starts with a verb and says what they get. Not "Submit" or "More info" |
| Success message | 140 | What happens next, when, and through which channel |

- **Angles:** benefit, problem, urgency (only with a real deadline), proof (only with real proof), risk reversal (only a guarantee the business offers), authority (only real credentials), founder story.
- **Tone:** direct in the US, UK and Australia, more formal in Japan, Germany and Korea, warmer in Latin America, Italy and Spain. The brand's own voice wins.
- **Several languages:** write each one natively and show its options separately. Don't translate word for word. Check lengths again: German and French run longer.
- **Response times** ("we call within an hour") only if the user confirms them.

### Nothing invented

Never fabricate testimonials, reviews, star ratings, customer counts, client or press logos, awards, certifications, results, stock counters, "people viewing now" messages or deadlines. Don't write samples "to replace later" either. If the user has none, leave the section out and use what is true: the process, the terms, the team, the guarantee.

Health, finance, weight-loss and property claims need the user's confirmation that they're accurate and allowed in that market. Before and after photos need the person's consent, and some countries and ad platforms restrict them.

## 7. Approve the plan

Show one compact summary and wait for a clear yes before you create the form or write the page:

- Advertiser, brand, industry, countries, languages
- Goal, call to action, offer and its deadline with timezone
- Form: new (with its name) or existing (name and leads so far), and the fields
- Phone and chat, with the actual numbers
- Trackers with names and ids, the success event for each, and the consent mode
- Style, sections, images, chosen copy
- Source labels on anything inferred, and a short list of what's missing

If they change the goal, revisit the fields, call to action, success event and success message too.

Then call `jusform-create-form` once, with a name the sales team will recognize ("Summer Offer - Dubai - AR/EN"). Keep the `form_id` and `endpoint`. If it fails, report the error and don't build the page around a made-up endpoint. If the result is unclear, ask the user to check Lead Center before you retry, so you don't leave duplicates.

## 8. Write the page

Write one complete HTML file, from doctype to closing tag, with inline CSS and JavaScript. Start from the code reference.

**Lead submission**

- Send a JSON POST to the exact `endpoint` the tool returned, written as a plain string. Never build it from the form id.
- The body is `{ "form_data": { ...fields }, "utm_source": "", "utm_medium": "", "utm_campaign": "", "utm_term": "", "utm_content": "" }`. The fields are nested, and the `utm_*` values sit beside `form_data` at the top level. Each UTM is a string of at most 500 characters, empty rather than null. Other top-level keys are dropped, so extra values such as `ref` go inside `form_data`.
- Set only the `Content-Type` header. The tool's response also lists an `Origin` header, but browsers set that themselves and page code can't, so leave it out.
- Success is a 2xx response. Only then show the success message and fire the conversion event. On failure, keep what the visitor typed, show an error in the page and let them try again.
- Disable the button while sending so a double tap doesn't create two leads.

**Self-contained**

- No external libraries, icon sets, stylesheets or web fonts. Use system fonts, inline SVG icons and your own CSS. The only outside scripts are the platforms' own trackers. The only other outside files are the user's images.
- Use the phone field in the code reference. It has a country selector, sends the full international number and needs no library.
- HTML-escape all text the user supplies.

**What the JustAd app removes.** Saving a page in the app's editor strips unsafe code. An inline script is deleted whole if it reads or sets cookies, saves to browser storage, builds code from text, writes markup straight into the document, or redirects to another site. The `type` on inline scripts is dropped too, so a `text/plain` type doesn't hold a tracker back, and it would start without consent. So:

- Keep the language choice in the URL and the consent choice in memory.
- Start trackers only after consent, using the consent code in the code reference.
- Use ordinary links for checkout, app stores and chat.
- Keep trackers and the form in separate script tags, so losing one doesn't break the other.

**Languages and direction**

- Set `lang` and `dir` on the `html` element for the language being shown. Use `dir="rtl"` for Arabic, Hebrew, Persian and Urdu only.
- Use logical CSS (`margin-inline-start`, `inset-inline-end`) so the layout mirrors by itself. The chat button then sits bottom right in left-to-right pages and bottom left in right-to-left ones.
- Phone numbers, emails, prices and codes stay `dir="ltr"`, including the phone input. Mirror arrows, not logos or photos.
- For several languages, default to one page with a switcher that changes all text, the form errors, title and direction. Make separate files if each language has its own ads or search traffic. They can post to the same form, with a `language` field.

**Accessibility**

- Semantic landmarks, one `h1`, a real label on every field, and errors in text linked to their field.
- Text contrast of at least 4.5:1, or 3:1 for large text and controls. Visible keyboard focus.
- Useful alt text, or an empty `alt` for decoration. Respect `prefers-reduced-motion`.

**Performance and mobile**

- Design for 360px wide first. Body text 16px or more, inputs at least 16px so phones don't zoom, tap targets 44px or more.
- Preload the hero image and never lazy-load it. Lazy-load the rest, and give every image a width and height so nothing jumps.
- Floating buttons hide while the form is on screen. No autoplay sound, pop-ups or heavy animation.

**Head**

- Title with brand and offer, a description of about 140 to 160 characters, Open Graph and social card tags with a public image URL.
- The canonical and `og:url` tags need the published URL. Leave them out until you have it.

## 9. Check before delivering

Open the page in a browser if you can, at 375px and desktop width, in every language. Otherwise read the code against this list. Fix what you can, then report the rest.

**Must pass. Don't hand over the page as ready otherwise:**

- [ ] The endpoint is exactly the one the tool returned, and the form is active
- [ ] The body has nested `form_data` with top-level `utm_*`, and no code sets `Origin`
- [ ] The success event fires only after a 2xx response, once, on every installed tracker
- [ ] No tracker loads before consent where the country requires opt-in
- [ ] Phone field accepts local and international formats and sends a plus sign and digits
- [ ] No placeholder text, sample ids, dead links or invented proof
- [ ] Every claim, number, deadline and contact detail came from the user
- [ ] Privacy policy link works, and the form says how the data will be used
- [ ] None of the code the app removes
- [ ] Every language is complete, including errors and the success message

**Should pass. Report any that don't:**

- [ ] Main button visible without scrolling at 375 by 667, and no sideways scroll at 360px
- [ ] Contrast, focus, labels, alt text and heading order
- [ ] Right-to-left layout mirrored, with phone numbers and prices still reading left to right
- [ ] Currency, date and address formats fit the market
- [ ] Hero preloaded, images within the size targets
- [ ] Countdown uses the right timezone and the offer hides at zero
- [ ] Chat, call and store buttons open the right place and fire their events
- [ ] Title, description and social tags set

If a must-pass item needs something from the user, deliver a draft, put the gap first in your message, and tell them not to send paid traffic yet. Never wave through missing consent handling.

## 10. Deliver, publish and test

Give the user the file, a two-line summary, and anything missing or assumed. Then:

1. **Publish:** they publish the HTML from the JustAd app and send you the published URL. Don't guess the URL or say the page is live before they do.
2. **Finish the head:** add the canonical and `og:url` tags if they want them, and have them republish.
3. **Test:** ask them to open the published URL with test UTMs and submit one lead. Note `total_leads` with `jusform-get-form` before, and check it went up after. The lead's details and UTMs show in Lead Center. A test also sends a real conversion event, so do it before the ads start.
4. **Check the pixel:** `facebook-get-dataset-stats` for Meta, the last fired time in `tiktok-get-pixels` for TikTok. Events can take a while to appear.
5. **Send traffic:** use the published URL plus UTMs as the ad destination (`utm_source` per platform, `utm_campaign` as the campaign name), and optimize the campaign for the same event the page fires. Offer the matching campaign skill, and a daily leads and cost-per-lead report on WhatsApp with the schedule-report skill.

The user works the leads and connects Google Sheets in Lead Center. From here you can only read the count.

## 11. Changes and problems

- **Edits:** change the existing file and only what was asked. Keep the same form unless they want leads kept apart. Rerun the checks that the change affects. The user must publish the new version.
- **Form fails in a preview or on another site:** expected. It must be published on JustAd's hosting.
- **Form fails on the published page:** 403 means the form is inactive or the page isn't on JustAd's hosting. 404 means a wrong endpoint. 400 means a bad body, often an empty `form_data` or a null UTM. 429 means too many requests from one network.
- **Page looks fine but the form or tracking is dead after an edit in the app:** a script was probably removed. Look for the code listed in section 8.
- **No pixel found on a connected platform:** the user can paste an id from the platform, or skip it. `tiktok-create-pixel` can create a TikTok pixel if they approve.
- **WeChat with visitors outside mainland China:** show the QR code and id, and suggest another channel for everyone else.
