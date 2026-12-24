# Tracking and consent

## Find the ids

| Platform | Tool | What goes in the page |
| --- | --- | --- |
| Meta | `facebook-get-pixels` with `ad_account_id` (from `facebook-get-ad-accounts-list`) | The numeric pixel `id` |
| TikTok | `tiktok-get-pixels` | `pixel_code`, the letters-and-digits code. The numeric `pixel_id` is for ad groups and doesn't work in the page |
| Snapchat | `snapchat-get-pixels` | The pixel `id`. `pixel_javascript` holds the ready base code when returned |
| Google Ads | `google_ads_query` (below) | The `AW-` id and the conversion label |
| GA4 | None. Ask the user | The `G-` Measurement ID |

Google Ads conversion actions:

```sql
SELECT conversion_action.id, conversion_action.name, conversion_action.category,
       conversion_action.primary_for_goal, conversion_action.tag_snippets
FROM conversion_action
WHERE conversion_action.status = 'ENABLED' AND conversion_action.type = 'WEBPAGE'
```

The `tag_snippets` value contains the `send_to` string (`AW-<id>/<label>`). If there's no website conversion action, the user creates one in Google Ads and sends you the id and label. No tool here creates it.

When a platform has several pixels, compare the last fired time, and for Meta the event volume from `facebook-get-dataset-stats`. Recommend the busiest one that belongs to this brand. If an ad account serves several brands, the busiest may be the wrong one, so show names and ask.

GA4: accept `G-` followed by 8 to 12 capital letters and digits. An id starting with `UA-` is the old Universal Analytics, which no longer collects data, so don't install it. To create one: Google Analytics, Admin, create a property with the business's timezone and currency, add a web data stream, copy the Measurement ID. The published page URL can be filled in later.

## Install

- Use each platform's current official base code. Write it inline, inside the `loadTrackers()` function in the code reference, and only for platforms with a real id.
- Order: Google tag, Meta, TikTok, Snapchat.
- Load the Google tag once. Call its `config` for the GA4 id and again for the `AW-` id.
- The base codes for Meta, TikTok, Snapchat and GA4 already send a page view. Don't send a second one.
- Leave out the no-script image pixels. They load without consent.
- If the user's site or a tag manager already installs these on the same page, don't add them twice.

## Event map

One visitor action sends one matching event to every installed tracker. The code reference has this as a lookup table.

| Action | Meta | TikTok | Snapchat | GA4 |
| --- | --- | --- | --- | --- |
| Page view | `PageView` | page call | `PAGE_VIEW` | automatic |
| Lead accepted | `Lead` | `SubmitForm` | `SIGN_UP` | `generate_lead` |
| Booking request accepted | `Schedule` | `SubmitForm` | `SIGN_UP` | `generate_lead` |
| Sign-up accepted | `CompleteRegistration` | `CompleteRegistration` | `SIGN_UP` | `sign_up` |
| Phone tap | `Contact` | `Contact` | `CUSTOM_EVENT_1` | `phone_click` |
| Chat opened | `Contact` | `Contact` | `CUSTOM_EVENT_2` | `chat_click` |
| Checkout button | `InitiateCheckout` | `InitiateCheckout` | `START_CHECKOUT` | `begin_checkout` |
| Donate button | `InitiateCheckout` | `InitiateCheckout` | `START_CHECKOUT` | `begin_checkout` |
| Store button | custom `AppStoreClick` | `ClickButton` | `CUSTOM_EVENT_3` | `app_store_click` |
| Main button seen | custom `CTAView` | none | none | `cta_view` |
| First form field used | none | none | none | `form_start` |

Google Ads gets a `conversion` event with the `send_to` value on the page's primary action only.

Rules:

- **Success events wait for success.** Lead, booking and sign-up events fire once, after the endpoint returns 2xx. Never on page load, on button click or before the response.
- **Purchase and Donate fire where payment is confirmed,** which is the checkout's own confirmation page. This page only sends the checkout start. Tell the user the store or payment provider needs the same pixel for purchase tracking.
- **Phone, chat and store events fire on the click.** Use an ordinary link and don't block or delay it.
- Send `value` and `currency` only when the user gives a real value per lead.
- Never put names, emails, phone numbers, message text or health details in event parameters.
- A tracker error must not stop the form. Wrap each call.

Match the ad campaign to the page's event:

| Page event | Meta `custom_event_type` | TikTok `optimization_event` | Snapchat goal |
| --- | --- | --- | --- |
| Lead | `LEAD` | `FORM` | `PIXEL_SIGNUP` |
| Booking | `SCHEDULE` | `FORM` | `PIXEL_SIGNUP` |
| Sign-up | `COMPLETE_REGISTRATION` | `COMPLETE_REGISTRATION` | `PIXEL_SIGNUP` |
| Phone or chat | `CONTACT` | `CONTACT` | Use a traffic goal |

Before planning a Snapchat conversion campaign, check `snapchat-get-pixel-eligibility`. A new pixel often lacks the volume.

**Server-side events.** Browser pixels miss conversions because of ad blockers, browser limits and refused consent. The page can't send server-side events, because that would expose an access token. Mention JustAd Tracking, the paid add-on in the app that sends server-side conversions, and don't promise it's active.

## Consent by country

This is practical guidance, not legal advice. Tell the user their adviser should confirm it, especially for health, finance or children. For a mix of countries, use the strictest mode.

| Audience | Law | Mode |
| --- | --- | --- |
| EU, Iceland, Liechtenstein, Norway | GDPR and ePrivacy | Opt-in |
| United Kingdom | UK GDPR and PECR | Opt-in |
| Switzerland | revFADP | Opt-in |
| Brazil | LGPD | Opt-in |
| Mainland China | PIPL | Opt-in, plus explicit agreement in the form |
| Canada | PIPEDA, and Law 25 in Quebec | Opt-in |
| Turkey | KVKK | Opt-in |
| United States | California and other state laws | Opt-out |
| Japan | APPI | Notice |
| Korea | PIPA | Notice, plus explicit agreement in the form |
| Gulf states, India, Thailand, South Africa and other countries with a data protection law | Local law | Notice, plus explicit agreement in the form. Offer opt-in as the safer choice |
| Anywhere else | None known | Notice if there are trackers |

No trackers means no banner is needed for them, but the form still needs its privacy line.

**Opt-in**

- No tracker loads until the visitor accepts. Not even a page view.
- Accept and Reject look equally easy to choose. Nothing is pre-ticked, and scrolling or closing isn't consent.
- Name the purposes and platforms ("Meta and TikTok, to measure our ads") and link the privacy policy. Offer a choice between analytics and advertising when both are used.
- The page and form work fully after a refusal.
- A "Privacy choices" link in the footer reopens the banner.
- For Google, set all four consent types (`ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage`) to denied by default and update them on acceptance, before `config`.

**Opt-out**

- Trackers may load at once, with a footer link reading "Do Not Sell or Share My Personal Information".
- If the browser sends Global Privacy Control (`navigator.globalPrivacyControl` is true), treat it as an opt-out and load nothing.
- The page can't remember a choice between visits (see "What the JustAd app removes" in the skill). An opt-out would be forgotten, so point the link at the company's own privacy choices page if it has one. If it doesn't, use the opt-in banner, which is safe to show each visit.

**Notice**

- A short, dismissible line saying which trackers are used and why, with the privacy policy link.

### In the form

- Under the button: who receives the details, what for, and the privacy policy link. For example: "Acme will use your details to call you about this quote. Privacy policy."
- Where explicit agreement is needed, add a required, unticked checkbox for processing the request. Send it as a field so there's a record.
- Marketing messages by email, SMS or WhatsApp need their own optional checkbox. Never join it to the first one.
- Write "We never share your details" only if it's true. Leads are stored by JustAd Forms, and some advertisers pass them to partners or dealers.
- For US calls or texts, the user may need specific consent wording. Ask for the text they've approved.

The user must supply a real privacy policy URL. If there isn't one, list it as a gap that blocks launch. Don't link to a page that doesn't exist, and don't write a policy unless they ask.
