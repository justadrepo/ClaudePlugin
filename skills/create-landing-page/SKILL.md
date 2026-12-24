---
name: create-landing-page
description: Build a landing page that turns traffic into leads, calls, chats, bookings or sales, with a JustAd lead form, pixels and consent. Use for "create a landing page", "lead page", "sales page", "booking page", "page for my TikTok ads", a JustAd form id, or edits to a page made in this chat. Any language, including Arabic. To review a page use justad-strategy, for ads a create-*-campaign skill, for reports create-dashboard.
---

# Create a landing page

Write one self-contained HTML file that gets the visitor to do one thing. `jusform-create-form` supplies the lead endpoint, and leads land in Lead Center. The endpoint accepts only JustAd-hosted pages, so the form fails in previews and on other hosts. You can't publish: the user does that from the JustAd app.

Read [references/tracking-and-consent.md](references/tracking-and-consent.md) before planning any page with a tracker or form. It has pixel ids, events and consent rules by country.

## 1. Settle the brief

1. If `justad_list_advertisers` isn't available, follow the justad-connect skill. Otherwise call it and confirm the advertiser, because the form belongs to whichever one is selected.
2. Reuse what the user already said, infer what you can, and ask for the rest in one batch. Label inferred items with their source.
3. Always ask for or confirm the offer with its deadline and terms, phone and chat ids, proof, logo, hero image and privacy policy address. Never assume a country or language without a signal.

**Traffic source.** Paid traffic needs pixels and a headline that repeats the ad's promise. Search needs a full title, description and FAQ. Events and QR codes need 18px type, 56px tap targets, a very short form and a warning about the request limit on shared networks. An internal test has a visible "Test page" ribbon and no live pixels.

**Goal.** Pick one. Any second action looks secondary.

| Goal | What the page needs |
| --- | --- |
| Lead, sign-up | Form. For a sign-up, the user's product creates the account |
| Booking | Form with preferred date and time. Say it's a request, not a confirmed slot |
| Call, chat | A real number or chat id. Without one, change the goal |
| Sale, donation | A button to the user's own checkout. If payment is arranged later, treat it as a lead |
| App | Buttons only for the stores that exist |

**Form fields.** Three or four, at most five required. Never collect passwords, card numbers, national ids, income or medical details. No file uploads. Marketing opt-in is a separate, optional, unticked checkbox sent as `yes` or `no`.

**Existing form.** Call `jusform-get-form` with the id and use its `endpoint`. Tell the user its name and `total_leads`. If `is_active` is false, stop: they reactivate it in the JustAd app or approve a new form. Not found means a wrong id or another advertiser. No tool lists forms.

**Offer.** A countdown needs a real future deadline with date, time and timezone. Give limited quantity as fixed text, never a live counter.

**Industry.** Health: ask for the service, never symptoms. Finance: show the licence and the risk wording the regulator requires. Real estate: ask for the permit or licence number.

**Chat app by market**

| Market | Offer |
| --- | --- |
| Gulf, Levant, Egypt, Africa, Latin America, India, Pakistan, Bangladesh, Indonesia, Malaysia, Singapore, Hong Kong | WhatsApp, expected |
| Spain, Italy, Germany, Netherlands | WhatsApp, suggested |
| UK, France, Nordics, Oceania, US, Canada | Phone first |
| Japan, Thailand, Taiwan | LINE |
| Korea | KakaoTalk |
| Mainland China | WeChat |
| Philippines, Vietnam | Ask: Messenger, Zalo or WhatsApp |

- WhatsApp: official click-to-chat address, number as digits only with country code, and an encoded prefilled message naming the offer.
- LINE, KakaoTalk, Messenger, Zalo, Telegram: the user pastes the official address. Never guess it.
- WeChat: show the user's QR image and the id with a copy button.
- Mainland China blocks Meta, Google, Snapchat and WhatsApp. Say so before building.

## 2. Plan and approve

Offer 3 to 5 options for the headline (60 characters), subheadline (120) and call to action (25), and recommend one of each.

**Nothing invented.** No made-up reviews, ratings, customer numbers, logos, awards, results, stock counters, response times or deadlines, not even as samples. Leave the section out. Health, finance, weight-loss and property claims need the user's confirmation that they're accurate and allowed. Testimonials need permission, and before and after photos need consent.

**Images.** Use only what the user supplies, as a public address or embedded: hero under 500 KB, others under 300 KB. Never invent an image address or present stock or generated images as the user's work, staff or premises. With no hero, offer a type-led one.

Show one summary and wait for a clear yes before creating the form or page: advertiser, countries, languages, goal, offer and deadline, form and fields, contact numbers, trackers with ids and events, consent mode, sections, images, copy, inferred items and gaps.

Then call `jusform-create-form` once, with only a `name` the sales team will recognize. Keep the `form_id` and `endpoint`. If it fails, report it and never make up an endpoint. If the result is unclear, have the user check Lead Center before you retry.

## 3. Build the page

**Lead submission**

- Send a JSON POST to the `endpoint` exactly as returned, as a plain string. Never build it from the form id.
- `form_data` is a nested object holding the fields as flat text, with short, stable, lowercase keys.
- `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` and `utm_content` are top-level strings beside `form_data`, read from the page address, at most 500 characters, empty when missing and never null.
- Other top-level keys are dropped, so `ref`, `language` and other extras go inside `form_data`.
- Send every key every time, empty when blank. Google Sheets sync matches columns by position.
- Set only the `Content-Type` header. The tool also lists `Origin`, which the browser sets itself.
- Disable the button while sending.
- Only a 2xx response is success. Then show the success message and fire the event once. On failure keep the typed values, show an error in the page and allow a retry.

400 means a bad body, often empty `form_data` or a null UTM. 403 means the form is inactive or the page isn't hosted by JustAd. 404 means a wrong endpoint. 429 means over 100 requests in 15 minutes from one IP address, so ask the visitor to wait a few minutes.

**What the JustAd app strips.** Saving in its editor deletes a whole inline script that does any of the first five things below.

| Stripped | Do this instead |
| --- | --- |
| Reading or setting cookies | Keep consent in memory |
| Saving to browser storage | Keep the language in the page address |
| Building code from text | Write normal functions |
| Writing markup straight into the document | Create elements or set their text |
| Redirecting to another site | Use ordinary links for checkout, stores and chat |
| The `type` on inline scripts | Start trackers from a function after consent. A script held back by its type would run without consent |

Put trackers and the form in separate scripts, trackers first, so losing one doesn't break the other.

**Self-contained.** Inline CSS, scripts and SVG icons, with system fonts that support the script. No libraries or web fonts. The only outside files are the platforms' trackers and the user's images. Escape all user-supplied text.

**Phone field**

- A selector lists all countries with their codes, with the main target country as default and other target countries first.
- Accept local and international input, spaces, a 00 prefix, the country code without a plus, and Arabic-Indic and Persian digits. A number typed with another country's plus code keeps that code.
- Send a plus sign and 7 to 15 digits.
- Drop one leading zero (06 in Hungary, a leading 8 on 11 digits in Russia and Kazakhstan). Keep the zero in Italy, San Marino, Vatican City, Ivory Coast, Republic of the Congo and Benin.
- Check a country's exact length only if you're sure of it.

**Languages**

- Use one page with a switcher that changes all text, errors, title and direction. A `lang` address parameter picks the language and the switcher updates it. Without it, use the browser's language, then the main one. Ads in one language should include it.
- Put the main language's text in the HTML itself.
- Set `lang` and `dir` on the root element. Only Arabic, Hebrew, Persian and Urdu are right to left. Use logical CSS properties so the layout mirrors.
- Phone numbers, emails, prices and codes stay left to right, including their inputs. Mirror arrows, not logos or photos.
- No letter-spacing, uppercase or italics in Arabic, Persian or Urdu.

**Countdown.** Use the deadline with its UTC offset, and show the date and timezone as text. At zero, hide the timer and the offer. The remaining copy must still make sense.

**Layout**

- Main button in view at 375 by 667, with the form in or right after the hero for lead goals. No navigation menu.
- Design for 360px first, inputs at least 16px, tap targets 44px. Hide floating buttons while the form shows.
- Labels on every field, contrast 4.5 to 1, visible focus, alt text, reduced motion respected.
- Leave out the canonical and `og:url` tags until you have the published address.
- Never convert prices.

## 4. Check before delivering

View it at 375px and desktop width in every language if you can. Otherwise read the code. **Must pass:**

- [ ] Endpoint exactly as returned, and the form is active
- [ ] Nested `form_data`, top-level UTMs, no `Origin` header set
- [ ] Success event fires once, only after 2xx
- [ ] No tracker loads before consent where opt-in is required
- [ ] Phone accepts local and international input and sends a plus sign and digits
- [ ] No placeholders, sample ids, dead links or invented proof
- [ ] Every claim, number, deadline and contact came from the user
- [ ] Privacy policy opens, and the form says how data is used
- [ ] Nothing the app strips
- [ ] Every language complete, including errors and success message

Report layout, contrast, right-to-left and countdown problems too. If a must-pass item needs the user, deliver a draft, put the gap first and say not to send paid traffic yet.

## 5. Publish and test

1. The user publishes from the JustAd app and sends you the published address. Never guess it or say the page is live before that.
2. Note `total_leads` with `jusform-get-form`. The user opens the page with test UTMs and submits one lead. Check that the count rose. Details show in Lead Center. This sends a real conversion, so test before ads start.
3. Check the pixel with `facebook-get-dataset-stats` or the last fired time in `tiktok-get-pixels`. Events can lag.
4. Use the published address with UTMs in the ads, and optimize for the event the page fires. Offer create-facebook-campaign, create-google-campaign, create-tiktok-campaign or create-snapchat-campaign, and a daily report with schedule-report.

**Changes.** Edit the existing file, change only what was asked, keep the same form, recheck, and have the user publish again. If the form or tracking dies after an edit in the app, a script was probably stripped.
