# Snapchat targeting reference

The ad squad's `targeting` object goes to Snapchat exactly as you write it. The tool doesn't check its shape, so build it from real ids and read the squad back afterwards.

## Shape

```json
{
  "geos": [{ "country_code": "ae" }, { "country_code": "sa" }],
  "demographics": [{ "min_age": "25", "max_age": "44", "gender": "FEMALE", "languages": ["ar"] }],
  "interests": [{ "category_id": ["SLC_67", "SLC_89"] }],
  "segments": [{ "segment_id": ["<segment id>"] }]
}
```

- `geos` is required. Country codes are lowercase.
- Ages are strings. Leave `gender` out for everyone; never send `"ALL"`.
- `languages` goes inside `demographics`, never at the top level. Use lowercase ISO codes (`ar`, `en`, `fr`). There's no lookup tool and none is needed.
- The `SLC_` ids above only show the format. Look up real ones.
- Include `interests` only in interest squads and `segments` only in segment squads. A broad squad has neither.

## Locations

`snapchat-search-geos` takes `level`, `country_code` (required except for `country`), `name_contains`, `limit` and `cursor`.

| Level | Use in `geos` | Notes |
| --- | --- | --- |
| Country | `{ "country_code": "us" }` | No lookup needed |
| Region or state | `{ "country_code": "us", "region_id": ["16"] }` | Use the returned `id` |
| Metro | `{ "country_code": "us", "metro": ["641"] }` | Mostly United States |
| Postal code | `{ "country_code": "us", "postal_code": ["10001"] }` | No separate id: use the postal code itself. Large list, so set `limit` and page |

Cities aren't a level. Look for the city's region or metro, show the match and confirm it, since it will be wider than the city.

## Paging and name search

In both search tools, `name_contains` filters only the page that was fetched, because Snapchat has no name search. If `matched_after_filter` is 0 and `pagination.has_next` is true, the item may be on a later page: raise `limit` (up to 1000) and follow `next_cursor` before deciding it doesn't exist. Names are in English, so search English terms even for Arabic campaigns.

## Interests

`snapchat-search-targeting-categories` with `category_type`, `country_code` and `name_contains`:

| `category_type` | What it is | Country code |
| --- | --- | --- |
| `SCLS` | Snapchat Lifestyle Categories, the default choice | Required |
| `VAC` | Places people have visited | Required |
| `SHP` | Shopper segments | Required |
| `NLN` | Nielsen interests | Not used |
| `DLXS`, `DLXC`, `DLXP` | Retired in September 2024 | Don't use |

- Use the returned `id` in `category_id`. The minimum `limit` here is 50.
- Check each country separately, because availability differs. Keep the ids that exist in every country of the squad, or split squads by country if the difference matters.
- Build a stack of 2 to 5 related interests. Use `path` to choose between similar names.
- `is_hec: true` keeps only categories allowed for housing, credit and employment ads. It works with `SCLS`, `VAC` and `SHP`. Use it for property, lending, and recruitment ads, and tell the user to check Snapchat's rules on age, gender and location limits for these.

## Custom segments

`snapchat-get-segments` returns name, type, status, `retention_in_days` and `approximate_number_users`. Show the names and sizes and let the user pick.

- Skip segments that aren't active or are very small. Say so if a segment is too small to deliver on its own.
- These tools can't create segments or lookalikes. The user does that in Snapchat Ads Manager, or with Audiences in the JustAd app if they have Tracking.
- **Excluding a segment:** Snapchat's format adds an `operation` to the entry, `"INCLUDE"` or `"EXCLUDE"`:

```json
"segments": [{ "segment_id": ["<purchasers segment id>"], "operation": "EXCLUDE" }]
```

If the account already has a squad that excludes a segment, copy its exact shape from `snapchat-get-ad-squad-details`. After creating the squad, read it back and confirm the exclusion is there. If it's missing or wrong, tell the user before activation: a purchaser segment included by mistake reverses the plan.

## Language split

With two or more languages, repeat every structure once per language. Broad + segment for Arabic and English gives four squads: `Broad - AR`, `Broad - EN`, `Segment - AR`, `Segment - EN`. Everything except `languages` stays the same within a pair.

Each squad gets only the creatives in its language. Check the cost: squads × daily budget. If that spreads the money too thin, suggest broad only per language, or one language first.

## Industries

Ask for the industry, then the sub-category from that row. "Other" is always an option.

| Industry | Sub-categories |
| --- | --- |
| E-commerce | Apparel, beauty and skincare, home and garden, electronics, food and beverage, toys and kids, pet products |
| Real estate | Residential sales, off-plan and new launches, commercial, rental and property management, luxury |
| Automotive | New cars, used cars, rental and leasing, parts, services, electric vehicles, motorcycles |
| Software | B2B software, consumer app, mobile app, developer tools, marketplace |
| Healthcare and clinics | Dental, cosmetic and aesthetic, general medical, hospital, telehealth, pharmacy |
| Education | K-12, higher education, online course, tutoring and test prep, bootcamp, kids' activities |
| Food and beverage | Single restaurant, restaurant chain, cloud kitchen, cafe, catering, packaged food |
| Travel and hospitality | Hotel or resort, tours and activities, travel agency, vacation rental, airline |
| Financial services | Banking, insurance, investment, lending and buy now pay later, crypto and fintech |
| Beauty and personal care | Skincare, haircare, makeup, salon and spa, barbershop, perfume |
| Fashion | Womenswear, menswear, kidswear, modest wear and abayas, streetwear, luxury, athleisure |
| Fitness and wellness | Gym or studio, personal trainer, online program, supplements, yoga and pilates |
| Home services | Cleaning, maintenance, moving, pest control, interior design, landscaping |
| Professional services | Marketing agency, law firm, accounting, consulting, IT services, recruitment |

Health, finance, crypto, alcohol, gambling and similar products face Snapchat ad policy limits that vary by country. Flag this early so the user can check before paying for creatives.
