# Demand Gen campaigns

Visual ads on YouTube, Discover, Gmail and partner sites. They reach people who aren't searching yet, so the creative does most of the work.

## Limits to tell the user first

- `google_ads_create_demand_gen_campaign` makes one budget, one campaign, one ad group and one ad per call. There is no tool to add another Demand Gen ad, so more ads are added in Google Ads.
- Two languages means two campaigns, each with its own budget and copy. Name them with the language ("Spring Offer - AR").
- The tools can't set audiences, age or gender. The campaign is created with locations and languages only. Before going live, the user should add an audience in Google Ads (customer lists, website visitors, lookalike segments, custom segments from search terms, or interests). Suggest a specific audience in the handoff.
- Bidding is conversion-based only: `MAXIMIZE_CONVERSIONS`, `MAXIMIZE_CONVERSION_VALUE`, `TARGET_CPA`, `TARGET_ROAS`. Without a working conversion action, don't build it.

## Choose the format

| `ad_format` | Needs | Good for |
| --- | --- | --- |
| `VIDEO_RESPONSIVE` | A video on YouTube (public or unlisted) and a logo | Demonstrations, stories, YouTube and Shorts |
| `MULTI_ASSET` | 1 or more landscape images and a logo. Square images recommended | Offers and products without video |
| `CAROUSEL` | 2 to 10 images, each with its own headline and link, and a logo | Several products or steps |

## Assets

Images are uploaded from a public link with `google_ads_create_image_asset` (`image_url`, `name`), one call each. If the user only has a local file, ask for a public link. Formats: JPEG, PNG or GIF.

| Image | Ratio | Minimum size |
| --- | --- | --- |
| Landscape marketing image | 1.91:1 | 600 × 314 |
| Square marketing image | 1:1 | 300 × 300 |
| Logo | 1:1 | 128 × 128 |

Larger is better: 1200 × 628 for landscape and 1200 × 1200 for square. Check the ratio before uploading, because a wrong ratio is only rejected when the ad is created, after the campaign already exists. Use the same ratio for all carousel cards.

Reuse images already in the account:

```
SELECT asset.id, asset.name, asset.image_asset.full_size.width_pixels,
       asset.image_asset.full_size.height_pixels
FROM asset WHERE asset.type = 'IMAGE'
```

The upload returns a resource name such as `customers/123/assets/456`. The asset id is the last number.

For video, take the 11-character YouTube id from the link the user gives. The campaign tool creates the video asset itself, so `google_ads_create_video_asset` isn't needed. A video must be on YouTube first; there is no upload tool.

## Copy

The tool doesn't check these limits, so count characters yourself. Google rejects longer text.

| Field | Video | Multi-asset | Carousel | Limit |
| --- | --- | --- | --- | --- |
| `headlines` | 1 to 5 | 1 to 5 | One `headline` | 40 characters |
| `long_headlines` | 1 to 5 | - | - | 90 |
| `descriptions` | 1 to 5 | 1 to 5 | One `description` | 90 |
| Card `headline` | - | - | One per card | 40 |
| `business_name` | Required | Required | Required | 25 |

Offer 3 to 5 numbered options per field with different angles. Aim for at least 3 headlines and 2 descriptions. All copy in one campaign is in one language. Use only claims the user can support.

**Call to action:**

- Video: `call_to_action` must be one of `LEARN_MORE`, `GET_QUOTE`, `APPLY_NOW`, `SIGN_UP`, `CONTACT_US`, `SUBSCRIBE`, `DOWNLOAD`, `BOOK_NOW`, `SHOP_NOW`, `BUY_NOW`, `DONATE_NOW`, `ORDER_NOW`, `PLAY_NOW`, `SEE_MORE`, `START_NOW`, `VISIT_SITE`, `WATCH_NOW`. Or reuse one with `call_to_action_asset_id`. Never pass both.
- Multi-asset and carousel cards: `call_to_action_text`, short plain text such as "Shop now".

## Channels

Set `ad_group.channel_controls` explicitly, using one of the two options:

| Choice | Value |
| --- | --- |
| All channels (default) | `channel_strategy: "ALL_CHANNELS"` |
| Google's own channels, no partner sites | `channel_strategy: "ALL_OWNED_AND_OPERATED_CHANNELS"` |
| YouTube only | `selected_channels` with `youtube_in_stream`, `youtube_in_feed`, `youtube_shorts` true |
| Discover and Gmail | `selected_channels` with `discover`, `gmail` true |

`selected_channels` also has `display` and `maps`. Any channel you leave out is turned off. Video needs YouTube channels; don't limit an image ad to in-stream. Change later with `google_ads_update_demand_gen_ad_group_channels` (`ad_group_id` plus one of the two options).

## Payload

Check first: the ad object matching `ad_format` is present, `name` is set inside it, all asset ids exist, only one call-to-action field is used. Some mistakes surface only after the budget and campaign have been created.

```json
{
  "budget": { "name": "Spring Offer - EN - budget", "amount_micros": 80000000 },
  "campaign": {
    "name": "Spring Offer - EN",
    "status": "PAUSED",
    "bidding_strategy": "MAXIMIZE_CONVERSIONS",
    "contains_eu_political_advertising": "DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING"
  },
  "ad_group": {
    "name": "Prospecting - EN",
    "channel_controls": { "channel_strategy": "ALL_CHANNELS" }
  },
  "ad_format": "MULTI_ASSET",
  "multi_asset_ad": {
    "name": "Spring Offer - EN - image 1",
    "business_name": "<business name>",
    "headlines": ["<up to 40>", "<up to 40>", "<up to 40>"],
    "descriptions": ["<up to 90>", "<up to 90>"],
    "marketing_image_asset_ids": ["<landscape asset id>"],
    "square_marketing_image_asset_ids": ["<square asset id>"],
    "logo_image_asset_ids": ["<logo asset id>"],
    "call_to_action_text": "Shop now"
  },
  "targeting": { "location_ids": ["<location id>"], "language_ids": ["<language id>"] },
  "final_urls": ["<landing page URL>"]
}
```

For the other formats, replace `multi_asset_ad` with one of these. `budget.amount_micros` is always a daily amount.

```json
"video_ad": {
  "name": "<unique ad name>",
  "youtube_video_id": "<11 characters>",
  "business_name": "<business name>",
  "headlines": ["..."], "long_headlines": ["..."], "descriptions": ["..."],
  "call_to_action": "LEARN_MORE",
  "logo_image_asset_id": "<required>"
}
```

```json
"carousel_ad": {
  "name": "<unique ad name>",
  "business_name": "<business name>",
  "headline": "...", "description": "...",
  "logo_image_asset_id": "<required>",
  "carousel_cards": [
    { "marketing_image_asset_id": "<id>", "headline": "...", "call_to_action_text": "Shop now", "final_url": "<card URL>" },
    { "marketing_image_asset_id": "<id>", "headline": "...", "call_to_action_text": "Shop now", "final_url": "<card URL>" }
  ]
}
```

The tool creates the ad group and ad as `ENABLED`; the paused campaign keeps them from serving.

## After creating

1. If the user wants dates, call `google_ads_update_campaign` with `start_date` and `end_date` while the campaign is paused.
2. Verify with the queries in the build reference.
3. If the ad failed but the campaign exists, don't call the tool again under the same plan. Report the ids. The user can add the ad to the paused campaign in Google Ads, or you can build a fresh campaign with a new name and they delete the incomplete one there.
4. Hand off with the audience to add, extra ads worth adding (at least three different creatives is a sensible aim), and the reminder that results usually need a couple of weeks and steady budget to settle.
