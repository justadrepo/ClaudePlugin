# Quick path: what to infer, and when to ask

Fill each stage from the inputs below without asking, unless its "ask when" rule fires. When it does, ask that stage's normal question and carry on in Quick. Anything the user said in the chat beats any inference and is tagged "from your message".

Always ask for: creative source and assets, the copy choice, and the destination URL. Never pick those silently. Suggest the call to action and let the user change it.

## Gather first

Run these reads together, then infer:

- `facebook-get-ad-campaigns`: names, objectives, budgets, naming pattern.
- `facebook-get-insights` for the ad account at `campaign` level over the last 90 days: spend, results, cost per result. Use this to see what ran in the period; the date filter on the campaign list isn't a reliable activity filter.
- `facebook-get-ad-sets-list` for the best past campaigns: targeting, optimization goal, promoted object, budgets, audience ids.
- `facebook-get-pages-and-instagram-accounts` and `facebook-get-pixels`.

## Rules by stage

### Goal

- Signals: share of each objective in the last 90 days, page category, and the landing page path. Cart, checkout and product pages suggest sales. Booking, appointment, contact and application pages suggest leads. An app store link suggests app promotion.
- Infer when at least half of recent campaigns share an objective and the landing page agrees with it.
- Ask when there's no history, objectives are mixed, or history contradicts the landing page (for example past traffic campaigns but a checkout page).

### Special ad category

- Set to none only when the offer clearly falls outside housing, employment, financial products, politics or social issues, and gambling or gaming. Show it in the plan.
- Ask whenever the offer touches one of them. Property, lending, insurance and recruitment always need the question.

### Industry

- Signals: words in campaign names, page name and category, landing page path.
- Infer on one strong signal. Ask when there's none.

### Audience

- With a past winner: copy its locations, ages, genders and languages from its best ad set. Keep only fields still valid, and make sure `targeting_automation` is present.
- Without one: locations from the user's message or landing page, otherwise the country the account's timezone points to; ages 25 to 54; all genders; the language of the page and landing page. Tag these "default, no history".
- Ask when the market or the language is still unclear. Don't assume a region or a language from the currency alone.
- If past campaigns mix languages with no clear winner, use the landing page's language and say that others can be added.

### Structure

- Broad, lookalike and interests when a lookalike audience id appears in past ad sets and there are at least 3 past winners. Otherwise broad only.
- Build the interest stack from the vertical and validate it with `facebook-search-interests`. Replace interests that don't exist without asking.
- Don't ask. Show the structure in the plan, where the user can change it.

### Page, Instagram, pixel

- Page: the one the user named or the boosted post belongs to, otherwise the page used in recent ad sets' promoted objects.
- Instagram: include it only when it's clear which account goes with the page.
- Pixel: the one recent winners used, otherwise the one with the most events in 7 days.
- Ask when two candidates are equally likely.
- Always run the pixel health checks. If the chosen event is under 50 in 7 days, move to the deepest event that clears it, and put the change under Warnings with both numbers, for example "Optimizing for AddToCart, not Purchase: 38 purchases in 7 days, below 50". An unusable pixel or weak match quality still stops the flow and needs the user's answer.

### Budget and schedule

- With winners: their median daily spend, rounded sensibly in the account currency.
- Without: about 30 USD a day or the local equivalent, tagged as a default. Check it against the floor of 5 times the expected cost per result and the per ad set floor. If it's too low for the structure, use broad only.
- CBO when at least 3 past winners used a campaign budget. Otherwise ABO, and always ABO for a pixel's first campaign.
- Bid strategy `LOWEST_COST_WITHOUT_CAP`. Start on activation, no end date.

### Campaign name

- Follow the pattern in existing names. With no pattern, use vertical, market, objective and month.

## Source labels

Every inferred value in the plan needs one, so the user knows what to check:

- "copied from your last winner, <campaign name>"
- "median of your last <n> winning campaigns"
- "inferred from your page name and recent campaign names"
- "pixel used by your recent winners, <n> events in 7 days"
- "default, no campaign history in this account"
- "changed from <event>, only <n> in 7 days"
- "from your message", or "edited by you" after a change

Remind the user to check the objective in particular, since everything else follows from it.

## Industry and sub-category

Ask the industry first, then offer the matching row. Adjust the options if the user's own description fits better.

| Industry | Sub-categories |
| --- | --- |
| E-commerce | Apparel, beauty and skincare, home and garden, electronics, food and beverage, toys and kids, pet products |
| Real estate | Residential sales, off-plan and new launches, commercial, rental and property management, luxury |
| Automotive | New cars, used cars, rental and leasing, parts and accessories, workshop and detailing, electric vehicles, motorcycles |
| Software | B2B, consumer app, mobile app, developer tools, marketplace |
| Healthcare | Dental, cosmetic clinic, general clinic, hospital, telehealth, pharmacy |
| Education | School, university, online course, tutoring and test prep, bootcamp, kids activities |
| Food and beverage | Single restaurant, chain, cloud kitchen, cafe, catering, packaged food |
| Travel and hospitality | Hotel, tours and activities, travel agency, vacation rental, airline and transport |
| Financial services | Banking, insurance, investment, lending and buy now pay later, fintech and crypto |
| Beauty and personal care | Skincare, haircare, makeup, salon and spa, barbershop, fragrance |
| Fashion | Womenswear, menswear, kidswear, modest wear and abayas, streetwear, luxury, athleisure |
| Fitness and wellness | Gym or studio, personal trainer, online program, supplements, yoga and pilates |
| Home services | Cleaning, maintenance, moving, pest control, interior design, landscaping |
| B2B and professional services | Agency, law, accounting and tax, consulting, IT, recruitment |
| Other | Ask in the user's own words |

Real estate, financial services and recruitment usually need a special ad category. Health, crypto and supplements face extra Meta ad policies: tell the user that approval may need more than a correct setup.
