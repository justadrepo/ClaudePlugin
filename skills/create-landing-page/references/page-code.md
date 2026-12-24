# Page code

Working parts to adapt. Replace every `<...>` value and remove what the page doesn't use. Keep the tracking script and the form script in separate tags, tracking first.

## Form markup

```html
<section id="form" aria-labelledby="form-title">
  <h2 id="form-title" data-t="formTitle"></h2>
  <form id="lead-form" novalidate>
    <label for="name" data-t="name"></label>
    <input id="name" name="name" autocomplete="name" required aria-describedby="name-error">
    <p class="error" id="name-error"></p>

    <label for="email" data-t="email"></label>
    <input id="email" name="email" type="email" dir="ltr" autocomplete="email" aria-describedby="email-error">
    <p class="error" id="email-error"></p>

    <label for="phone" data-t="phone"></label>
    <div class="phone" dir="ltr">
      <select id="country" data-t-label="country"></select>
      <input id="phone" name="phone" type="tel" dir="ltr" inputmode="tel" autocomplete="tel" required aria-describedby="phone-error">
    </div>
    <p class="error" id="phone-error"></p>

    <button type="submit" data-t="cta"></button>
    <p class="error" id="form-error" role="alert"></p>
    <p class="privacy"><span data-t="privacyNote"></span> <a href="<privacy policy URL>" data-t="privacyLink"></a></p>
  </form>
  <p id="success" role="status" tabindex="-1" hidden></p>
</section>
```

## Tracking and consent script

```html
<script>
var CONSENT_MODE = '<opt-in, opt-out or notice>';
var trackersOn = false;

// action: [Meta event, TikTok event, Snapchat event, GA4 event]. A leading * marks a Meta custom event.
var EVENTS = {
  lead:     ['Lead', 'SubmitForm', 'SIGN_UP', 'generate_lead'],
  booking:  ['Schedule', 'SubmitForm', 'SIGN_UP', 'generate_lead'],
  signup:   ['CompleteRegistration', 'CompleteRegistration', 'SIGN_UP', 'sign_up'],
  phone:    ['Contact', 'Contact', 'CUSTOM_EVENT_1', 'phone_click'],
  chat:     ['Contact', 'Contact', 'CUSTOM_EVENT_2', 'chat_click'],
  checkout: ['InitiateCheckout', 'InitiateCheckout', 'START_CHECKOUT', 'begin_checkout'],
  store:    ['*AppStoreClick', 'ClickButton', 'CUSTOM_EVENT_3', 'app_store_click'],
  ctaView:  ['*CTAView', null, null, 'cta_view'],
  start:    [null, null, null, 'form_start']
};
var PRIMARY = '<lead, booking, signup, phone, chat, checkout or store>';
var ADS_SEND_TO = '';  // Google Ads send_to value, or leave empty

function attempt(fn) { try { fn(); } catch (e) {} }

function track(action, params) {
  if (!trackersOn) return;
  var e = EVENTS[action], p = params || {};
  if (e[0] && window.fbq) attempt(function () {
    var custom = e[0].charAt(0) === '*';
    fbq(custom ? 'trackCustom' : 'track', custom ? e[0].slice(1) : e[0], p);
  });
  if (e[1] && window.ttq) attempt(function () { ttq.track(e[1], p); });
  if (e[2] && window.snaptr) attempt(function () { snaptr('track', e[2], p); });
  if (e[3] && window.gtag) attempt(function () { gtag('event', e[3], p); });
  if (action === PRIMARY && ADS_SEND_TO && window.gtag) attempt(function () {
    gtag('event', 'conversion', { send_to: ADS_SEND_TO });
  });
}

function loadTrackers() {
  if (trackersOn) return;
  trackersOn = true;
  // Official base code of each platform that has a real id: Google tag, Meta, TikTok, Snapchat.
  // Wrap each one in attempt(function () { ... }) and assign gtag to window.gtag.
}

function setConsent(accepted) {
  document.getElementById('consent').hidden = true;
  if (accepted) loadTrackers();
  else if (trackersOn) location.reload();  // already loaded: a reload is the only way to unload them
}

function startConsent() {
  if (CONSENT_MODE === 'opt-in') { document.getElementById('consent').hidden = false; return; }
  if (CONSENT_MODE === 'opt-out' && navigator.globalPrivacyControl) return;
  loadTrackers();
  if (CONSENT_MODE === 'notice') document.getElementById('consent').hidden = false;
}

document.addEventListener('DOMContentLoaded', function () {
  startConsent();
  document.querySelectorAll('[data-track]').forEach(function (el) {
    el.addEventListener('click', function () { track(el.dataset.track); });
  });
  var cta = document.querySelector('[data-main-cta]');
  if (cta && window.IntersectionObserver) {
    var seen = new IntersectionObserver(function (list) {
      if (list[0].isIntersecting && trackersOn) { track('ctaView'); seen.disconnect(); }
    }, { threshold: 0.5 });
    seen.observe(cta);
  }
});
</script>
```

Call and chat links are ordinary links: `<a href="tel:<full number>" data-track="phone">`. The banner is `<div id="consent" role="region" hidden>` with its text, privacy link, and buttons calling `setConsent(true)` and `setConsent(false)`. In notice mode it has one dismiss button that only hides it. For a choice between analytics and advertising, split `loadTrackers()` in two and set `trackersOn` when either runs. The footer's privacy link shows the banner again.

## Form script

```html
<script>
(function () {
  var ENDPOINT = '<endpoint exactly as returned by jusform-create-form>';
  var SUCCESS_ACTION = 'lead';
  var DEFAULT_COUNTRY = '<two-letter code of the main country>';
  var FIRST_COUNTRIES = [DEFAULT_COUNTRY];
  var UTM_KEYS = ['utm_source', 'utm_medium', 'utm_campaign', 'utm_term', 'utm_content'];
  var RTL = ['ar', 'he', 'fa', 'ur'];

  // One complete block per language. Every key exists in every language.
  var TEXT = {
    en: {
      title: '<page title>', formTitle: '<form heading>', name: 'Full name', email: 'Email',
      phone: 'Mobile number', country: 'Country code', cta: '<call to action>', sending: 'Sending...',
      privacyNote: '<who uses the details and for what>', privacyLink: 'Privacy policy',
      required: 'Please fill in this field.', badEmail: 'Please check your email address.',
      badPhone: 'Please check your number, including the country.',
      failed: 'We could not send your details. Please try again.',
      busy: 'Too many attempts. Please try again in a few minutes.', success: '<what happens next>'
    }
  };

  var CODES = 'AF93 AL355 DZ213 AS1 AD376 AO244 AI1 AG1 AR54 AM374 AW297 AU61 AT43 AZ994 BS1 BH973 BD880 BB1 BY375 BE32 BZ501 BJ229 BM1 BT975 BO591 BA387 BW267 BR55 VG1 BN673 BG359 BF226 BI257 KH855 CM237 CA1 CV238 KY1 CF236 TD235 CL56 CN86 CO57 KM269 CG242 CD243 CR506 CI225 HR385 CU53 CW599 CY357 CZ420 DK45 DJ253 DM1 DO1 EC593 EG20 SV503 GQ240 ER291 EE372 SZ268 ET251 FJ679 FI358 FR33 GF594 PF689 GA241 GM220 GE995 DE49 GH233 GI350 GR30 GL299 GD1 GP590 GU1 GT502 GN224 GW245 GY592 HT509 HN504 HK852 HU36 IS354 IN91 ID62 IR98 IQ964 IE353 IL972 IT39 JM1 JP81 JO962 KZ7 KE254 KI686 XK383 KW965 KG996 LA856 LV371 LB961 LS266 LR231 LY218 LI423 LT370 LU352 MO853 MG261 MW265 MY60 MV960 ML223 MT356 MH692 MQ596 MR222 MU230 YT262 MX52 FM691 MD373 MC377 MN976 ME382 MS1 MA212 MZ258 MM95 NA264 NR674 NP977 NL31 NC687 NZ64 NI505 NE227 NG234 KP850 MK389 MP1 NO47 OM968 PK92 PW680 PS970 PA507 PG675 PY595 PE51 PH63 PL48 PT351 PR1 QA974 RE262 RO40 RU7 RW250 WS685 SM378 ST239 SA966 SN221 RS381 SC248 SL232 SG65 SX1 SK421 SI386 SB677 SO252 ZA27 KR82 SS211 ES34 LK94 KN1 LC1 VC1 SD249 SR597 SE46 CH41 SY963 TW886 TJ992 TZ255 TH66 TL670 TG228 TO676 TT1 TN216 TR90 TM993 TC1 TV688 VI1 UG256 UA380 AE971 GB44 US1 UY598 UZ998 VU678 VA39 VE58 VN84 YE967 ZM260 ZW263';
  var DIAL = {};
  CODES.split(' ').forEach(function (c) { DIAL[c.slice(0, 2)] = c.slice(2); });
  // Countries where a leading 0 is part of the number, not a trunk prefix.
  var KEEP_ZERO = ['IT', 'SM', 'VA', 'CI', 'CG', 'BJ'];
  // National number lengths [min, max]. Other countries get the general 7 to 15 digit check.
  var LENGTHS = { AE: [8, 9], SA: [9, 9], KW: [8, 8], QA: [8, 8], BH: [8, 8], OM: [8, 8], JO: [8, 9], LB: [7, 8],
    EG: [8, 10], GB: [9, 10], FR: [9, 9], ES: [9, 9], IN: [10, 10], PK: [9, 10], BR: [10, 11], MX: [10, 11],
    AU: [9, 9], SG: [8, 8], JP: [9, 10], KR: [8, 10], TR: [10, 10], RU: [10, 10], KZ: [10, 10] };

  function toInternational(raw, iso) {
    var dial = DIAL[iso], len = dial === '1' ? [10, 10] : LENGTHS[iso];
    var n = raw.normalize('NFKC')
      .replace(/[\u0660-\u0669\u06F0-\u06F9]/g, function (d) { return d.charCodeAt(0) & 15; })
      .replace(/[^\d+]/g, '').replace(/^00/, '+');
    if (n.charAt(0) === '+' && n.indexOf('+' + dial) !== 0) {
      return /^\+[1-9]\d{6,14}$/.test(n) ? n : null;  // typed with another country's code
    }
    if (n.charAt(0) === '+') n = n.slice(1 + dial.length);
    else if (len && n.length > len[1] && n.indexOf(dial) === 0) n = n.slice(dial.length);
    if (dial === '7' && n.length === 11 && n.charAt(0) === '8') n = n.slice(1);
    else if (iso === 'HU') n = n.replace(/^06/, '');
    else if (KEEP_ZERO.indexOf(iso) < 0) n = n.replace(/^0/, '');
    if (!/^\d+$/.test(n) || (len && (n.length < len[0] || n.length > len[1]))) return null;
    n = '+' + dial + n;
    return /^\+[1-9]\d{6,14}$/.test(n) ? n : null;
  }

  var $ = function (id) { return document.getElementById(id); };
  var form = $('lead-form'), country = $('country'), button = form.querySelector('[type=submit]');
  var query = new URLSearchParams(location.search), lang, sending = false;

  function fillCountries() {
    var chosen = country.value || DEFAULT_COUNTRY, names = null;
    try { names = new Intl.DisplayNames([lang], { type: 'region' }); } catch (e) {}
    var label = function (c) { return names ? names.of(c) : c; };
    var rest = Object.keys(DIAL).filter(function (c) { return FIRST_COUNTRIES.indexOf(c) < 0; })
      .sort(function (a, b) { return label(a).localeCompare(label(b), lang); });
    country.textContent = '';
    FIRST_COUNTRIES.concat(rest).forEach(function (c) {
      country.appendChild(new Option(label(c) + ' (+' + DIAL[c] + ')', c));
    });
    country.value = chosen;
  }

  function setLanguage(next) {
    lang = next;
    var t = TEXT[lang];
    document.documentElement.lang = lang;
    document.documentElement.dir = RTL.indexOf(lang.split('-')[0]) < 0 ? 'ltr' : 'rtl';
    document.title = t.title;
    document.querySelectorAll('[data-t]').forEach(function (el) { el.textContent = t[el.dataset.t]; });
    document.querySelectorAll('[data-t-label]').forEach(function (el) { el.setAttribute('aria-label', t[el.dataset.tLabel]); });
    form.querySelectorAll('.error').forEach(function (el) { el.textContent = ''; });
    $('success').textContent = t.success;
    fillCountries();
  }

  function showError(id, message) {
    $(id + '-error').textContent = message || '';
    $(id).setAttribute('aria-invalid', message ? 'true' : 'false');
    return !message;
  }

  function validate(phone) {
    var t = TEXT[lang], email = $('email').value.trim(), typed = $('phone').value.trim();
    var ok = [
      ['name', $('name').value.trim() ? '' : t.required],
      ['email', !email && $('email').required ? t.required : email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) ? t.badEmail : ''],
      ['phone', !typed && $('phone').required ? t.required : typed && !phone ? t.badPhone : '']
    ].map(function (r) { return showError(r[0], r[1]) ? null : r[0]; }).filter(Boolean);
    if (ok.length) $(ok[0]).focus();
    return !ok.length;
  }

  form.addEventListener('focusin', function () { if (window.track) track('start'); }, { once: true });

  form.addEventListener('submit', async function (event) {
    event.preventDefault();
    if (sending) return;
    var t = TEXT[lang], phone = toInternational($('phone').value, country.value);
    $('form-error').textContent = '';
    if (!validate(phone)) return;

    // Every key is always present, so spreadsheet columns stay aligned.
    var body = { form_data: {
      name: $('name').value.trim(), email: $('email').value.trim(), phone: phone || '',
      language: lang, ref: (query.get('ref') || '').slice(0, 200)
    } };
    UTM_KEYS.forEach(function (k) { body[k] = (query.get(k) || '').slice(0, 500); });

    sending = true; button.disabled = true; button.textContent = t.sending;
    var status = 0, accepted = false;
    try {
      var response = await fetch(ENDPOINT, {
        method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body)
      });
      status = response.status; accepted = response.ok;
    } catch (e) {}
    sending = false; button.disabled = false; button.textContent = TEXT[lang].cta;
    if (!accepted) { $('form-error').textContent = status === 429 ? TEXT[lang].busy : TEXT[lang].failed; return; }

    form.hidden = true; $('success').hidden = false; $('success').focus();
    if (window.track) track(SUCCESS_ACTION);
  });

  document.querySelectorAll('[data-lang]').forEach(function (el) {
    el.addEventListener('click', function () {
      setLanguage(el.dataset.lang);
      query.set('lang', lang);
      history.replaceState(null, '', '?' + query + location.hash);
    });
  });
  var wanted = [query.get('lang')].concat(navigator.languages || []);
  var match = wanted.map(function (l) { return l && (TEXT[l] ? l : l.split('-')[0]); }).filter(function (l) { return TEXT[l]; })[0];
  setLanguage(match || document.documentElement.lang || 'en');
})();
</script>
```

Adapting it:

- Write the primary language's text into the HTML itself as well as in `TEXT`, so the page reads properly before scripts run and for search engines. Set the `html` element's `lang` to a language that exists in `TEXT`.
- The browser's language picks the first version shown. For ads in one language, add `lang` to the destination URL so the page always matches the ad.
- Add extra fields to the markup, `validate` and `form_data` together. Set `SUCCESS_ACTION` to match the goal.
- Confirm the lengths in `LENGTHS` for the main country, or remove its entry if you aren't sure. A wrong rule blocks real customers.

## Countdown

Use the real deadline with its UTC offset. Give the offer text and timer the `data-offer` attribute, and write copy that still works once they're gone.

```html
<script>
(function () {
  var end = Date.parse('<deadline such as 2027-01-31T23:59:00+04:00>');
  var box = document.getElementById('countdown');
  function tick() {
    var left = end - Date.now();
    if (!(left > 0)) {
      document.querySelectorAll('[data-offer]').forEach(function (el) { el.hidden = true; });
      clearInterval(timer);
      return;
    }
    var s = Math.floor(left / 1000), two = function (n) { return String(n).padStart(2, '0'); };
    box.textContent = Math.floor(s / 86400) + ':' + two(Math.floor(s / 3600) % 24) + ':' + two(Math.floor(s / 60) % 60) + ':' + two(s % 60);
  }
  var timer = setInterval(tick, 1000);
  tick();
})();
</script>
```

Label the units in the page's language, show the end date and timezone as text, and hide the ticking digits from screen readers with `aria-hidden="true"`.

## CSS to keep

```css
*, *::before, *::after { box-sizing: border-box; }
[hidden] { display: none !important; }
body { margin: 0; font-size: 16px; line-height: 1.6; }
img { max-width: 100%; height: auto; display: block; }
input, select, textarea, button { font: inherit; font-size: 16px; min-height: 48px; }
.phone { display: grid; grid-template-columns: minmax(0, 2fr) minmax(0, 3fr); gap: 8px; }
.error:empty { display: none; }
.error { color: #b42318; margin-block: 4px 12px; }
:focus-visible { outline: 3px solid currentColor; outline-offset: 2px; }
.chat-button { position: fixed; inset-block-end: 16px; inset-inline-end: 16px; min-height: 56px; }
@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }
```

Hide `.chat-button` while the form is visible, with an `IntersectionObserver` on the `#form` section.
