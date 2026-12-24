# Tracking and consent

## Find the ids

| Platform | Source | Use in the page |
| --- | --- | --- |
| Meta | `facebook-get-pixels` with `ad_account_id` from `facebook-get-ad-accounts-list` | Numeric pixel `id` |
| TikTok | `tiktok-get-pixels` | `pixel_code`, not the numeric `pixel_id` |
| Snapchat | `snapchat-get-pixels` | Pixel `id`. `pixel_javascript` has the base code when returned |
| Google Ads | `google_ads_query` on `conversion_action`, status ENABLED and type WEBPAGE, including `tag_snippets` | The `send_to` value in `tag_snippets`: `AW-` id, slash, label |
| GA4 | Ask the user | `G-` and 8 to 12 capital letters and digits. Refuse old `UA-` ids |

- With several pixels, recommend the most active one that belongs to this brand and let the user choose.
- With no pixel, the user can paste an id or skip it. `tiktok-create-pixel` can make one if they approve. A missing Google Ads conversion action is created by the user in Google Ads.
- Paid traffic without that platform's pixel can't optimize for conversions. Say so before going on. Never invent an id.

## Load the trackers

- Use each platform's current official base code, only for real ids, inside one function that consent starts. Order: Google tag, Meta, TikTok, Snapchat.
- Load the Google tag once and configure it for both the GA4 and `AW-` ids.
- Base codes already send the page view. Don't send another, and don't add trackers the page already has.
- Leave out the no-script image pixels. They load without consent.
- Wrap each tracker call so an error can't stop the form.

## Event map

| Action | Meta | TikTok | Snapchat | GA4 |
| --- | --- | --- | --- | --- |
| Lead accepted | `Lead` | `SubmitForm` | `SIGN_UP` | `generate_lead` |
| Booking accepted | `Schedule` | `SubmitForm` | `SIGN_UP` | `generate_lead` |
| Sign-up accepted | `CompleteRegistration` | `CompleteRegistration` | `SIGN_UP` | `sign_up` |
| Phone tap | `Contact` | `Contact` | `CUSTOM_EVENT_1` | `phone_click` |
| Chat opened | `Contact` | `Contact` | `CUSTOM_EVENT_2` | `chat_click` |
| Checkout or donate button | `InitiateCheckout` | `InitiateCheckout` | `START_CHECKOUT` | `begin_checkout` |
| Store button | custom `AppStoreClick` | `ClickButton` | `CUSTOM_EVENT_3` | `app_store_click` |
| Main button seen | custom `CTAView` | none | none | `cta_view` |
| First field used | none | none | none | `form_start` |

- Google Ads gets a `conversion` event with `send_to`, on the primary action only.
- Lead, booking and sign-up events fire once, after a 2xx response. Phone, chat, checkout and store events fire on the tap without delaying it.
- Purchases and donations are confirmed on the checkout's own page, which needs the same pixel. Never report one from this page.
- Send `value` and `currency` only when the user gives a real value.
- Never put names, emails, phone numbers, messages, health details or treatment names in event parameters.
- The page can't send server-side events, because that would expose an access token. JustAd Tracking, a paid add-on, does this. Don't promise it's active.

In campaigns, TikTok calls `SubmitForm` `FORM` and Snapchat calls `SIGN_UP` `PIXEL_SIGNUP`. For phone or chat on Snapchat, use a traffic goal. Check `snapchat-get-pixel-eligibility` before a Snapchat conversion campaign.

## Consent by country

This is guidance, not legal advice. Tell the user their adviser should confirm it. For several countries, use the strictest mode.

| Audience | Mode | Explicit agreement in the form |
| --- | --- | --- |
| EU, Iceland, Liechtenstein, Norway, UK, Switzerland, Brazil, Canada, Turkey | Opt-in | No |
| Mainland China | Opt-in | Yes |
| United States | Opt-out | No |
| Japan | Notice | No |
| Korea | Notice | Yes |
| Gulf states, India, Thailand, South Africa, others with a data protection law | Notice. Offer opt-in as the safer choice | Yes |
| Anywhere else | Notice if there are trackers | No |

**Opt-in.** Nothing loads before acceptance, not even a page view. Accept and Reject are equally easy, nothing is pre-ticked, and scrolling or closing isn't consent. Name the purposes and platforms and point to the privacy policy. Let visitors choose analytics and advertising separately when both are used. The page works fully after a refusal. "Privacy choices" in the footer reopens the banner, and refusing after accepting reloads the page to stop the trackers. For Google, set `ad_storage`, `ad_user_data`, `ad_personalization` and `analytics_storage` to denied, then update them on acceptance, before configuring the tag.

**Opt-out.** Trackers may load at once only if "Do Not Sell or Share My Personal Information" in the footer opens the company's own privacy choices page, because this page forgets choices between visits. Without one, use the opt-in banner. If the browser sends Global Privacy Control, load nothing.

**Notice.** A short, dismissible line says which trackers are used and why, with the privacy policy.

**In the form**

- Under the button, say who receives the details and why, with the privacy policy.
- Explicit agreement is a required, unticked checkbox, sent as a field. Marketing consent is a separate, optional one.
- Write "We never share your details" only if it's true.
- For US calls or texts, ask for the consent wording the user has approved.
- A missing privacy policy blocks launch. Don't point to a page that doesn't exist or write a policy unless asked.
