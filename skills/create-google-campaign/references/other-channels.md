# Performance Max, Shopping, Display, App and Video

The tools can't complete these campaigns. `google_ads_create_campaign` accepts `PERFORMANCE_MAX`, `SHOPPING` and `DISPLAY` as types, which can look like full support, but the result can't serve until someone finishes it in Google Ads.

Tell the user in the first reply after they choose one:

> "I can't build a complete <type> campaign from here. <What's missing> has to be done in Google Ads. I can either build a Search or Demand Gen campaign fully, or prepare everything for <type> so you can enter it in Google Ads quickly. Which do you prefer?"

If they want the original type, still do the useful work: account check, conversion check, budget, locations, copy and assets. Deliver it as a build sheet (below).

## Performance Max

**Missing:** asset groups, meaning the images, videos, headlines, descriptions, logos and audience signals, plus any product feed.

**Alternatives:** Demand Gen with images for visual reach, Search for existing demand.

**Recommended:** build the whole campaign in Google Ads from the build sheet. Create an empty shell here only if the user asks:

1. `google_ads_create_budget` (daily).
2. `google_ads_create_campaign` with `PERFORMANCE_MAX`, `status: "PAUSED"`, `MAXIMIZE_CONVERSIONS` or `MAXIMIZE_CONVERSION_VALUE`, no `network_settings`, no end date, and the EU declaration.
3. `google_ads_set_campaign_targeting`.

Don't use `google_ads_create_full_campaign`: it requires ad groups, which Performance Max doesn't have, so it fails after creating the budget and campaign. If Google rejects the shell, for example because it wants brand assets, don't work around it. Go to the build sheet.

**Conversion data:** Performance Max depends on it. With under 30 conversions in 30 days, recommend Search first. As a rule of thumb it needs a higher budget than Search, around 100 US dollars a day or more in the account currency.

**Prepare per asset group:**

| Asset | Count | Limit |
| --- | --- | --- |
| Headlines | 3 to 15 | 30 characters |
| Long headlines | 1 to 5 | 90 |
| Descriptions | 2 to 5 | 90, one of them 60 or less |
| Business name | 1 | 25 |
| Landscape images | 1 or more, ideally 4 or more | 1.91:1 |
| Square images | 1 or more, ideally 4 or more | 1:1 |
| Portrait images | Optional | 4:5 |
| Logo | 1 or more | 1:1 |
| Video | Optional. Google may make one from the images if none is given | YouTube, 10 seconds or longer |

Also suggest search themes from the keyword research, an audience signal (customer list, website visitors, custom segment), and brand exclusions if a brand Search campaign is running.

## Shopping

**Missing:** the link to the Merchant Center account, which must be set when the campaign is created and which the tools can't pass, plus product groups and product ads. A Shopping campaign created here would be unusable, so don't create one.

**Do instead:** a build sheet. Ask whether Merchant Center is linked to this Google Ads account and products are approved; you can't check the feed from here.

**Prepare:** priority, country of sale, bidding (`TARGET_ROAS` with enough conversion value history, otherwise maximize clicks or manual bids), daily budget, how to split products (margin, category, best sellers), and negative keywords. Once the user has created it paused and gives its name or id, you can add negatives with `google_ads_add_campaign_negative_keywords` and locations with `google_ads_set_campaign_targeting`.

**Alternative:** Search on product and category terms.

## Display

**Missing:** responsive display ads and other image ads, audiences, placements and topics, and demographics.

**Alternative:** Demand Gen `MULTI_ASSET`, which uses similar images and can also show on partner sites with all channels on. It can be built fully here.

**Shell, if the user wants it:** `google_ads_create_full_campaign` with:

- `campaign.advertising_channel_type: "DISPLAY"`, `campaign.status: "PAUSED"`
- `campaign.network_settings` with `target_google_search: false`, `target_search_network: false`, `target_content_network: true`
- One ad group with `type: "DISPLAY_STANDARD"`, no `ads` (the tool can only write search ads) and no `keywords`
- Bidding from the conversion check: `TARGET_SPEND` or `MANUAL_CPC` with `cpc_bid_micros` when volume is low
- `targeting` and the EU declaration

**Prepare:** landscape 1.91:1 and square 1:1 images, logo, up to 5 headlines of 30 characters, one long headline of 90, up to 5 descriptions of 90, business name, and the audiences. Remind the user to exclude mobile app placements if app traffic isn't wanted.

## App

**Missing:** the campaign type itself. The tools have no App option.

**Do instead:** a build sheet: store and app, install or in-app action goal, target cost per install or action, budget, countries, up to 5 headlines of 30 characters and 5 descriptions of 90, images, and YouTube videos. The app's conversion tracking must be connected in Google Ads first. For installs outside Google, the create-facebook-campaign, create-tiktok-campaign or create-snapchat-campaign skill may fit.

## Classic Video campaigns

Video campaigns can't be created through Google's API at all. Offer Demand Gen with `VIDEO_RESPONSIVE`, limited to YouTube channels if wanted. For reach or view goals, non-skippable or bumper ads, the user builds it in Google Ads.

## Build sheet

Write it in the order Google Ads asks for things, so the user can copy across:

1. Goal and conversion action, with its last 30 days' count
2. Campaign type and name
3. Bidding and target
4. Daily budget in account currency, and dates
5. Locations (with "people in" recommended for local businesses) and languages
6. EU political advertising answer
7. Assets and copy, with character counts
8. Audiences or signals
9. Negatives or exclusions
10. What to check before switching it on

If you created a shell, put its campaign and budget ids at the top, say it is paused and incomplete, and list exactly what is missing. Offer to verify it with `google_ads_query` when the user has finished, and only then discuss activation.
