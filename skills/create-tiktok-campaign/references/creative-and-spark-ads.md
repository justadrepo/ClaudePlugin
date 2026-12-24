# Creative and Spark Ads

Read this at step 5, before collecting media or writing copy.

## Spark Ads: boosting a TikTok post

A Spark Ad runs an existing post from its owner's handle. Likes, comments and follows go to the real post. It usually feels more native than an uploaded ad, and it is the right choice for engagement and follower goals.

No tool lists an account's posts, so ask for the link:

1. The user opens the post in TikTok, taps Share, then Copy link, and pastes it. The post id is the long number after `/video/`. Short share links don't contain it, so ask for the full link or the number.
2. Confirm who owns the post, then make sure it is authorized. An unauthorized post is the most common reason a Spark Ad fails, and nothing can check it before the ad is created.

| Owner | What has to happen |
| --- | --- |
| The brand's own linked account (`TT_USER`) | The post is public and ads are allowed for it in the TikTok app |
| An account shared through Business Center (`BC_AUTH_TT`) | The account is shared with permission to use its posts. Needs the Business Center id |
| A creator (`AUTH_CODE`) | The creator turns on ad authorization in the post's settings, picks a duration, and sends the video code. The user enters the code in TikTok Ads Manager under Spark Ads posts |

No tool accepts the code itself. After the user has added it, call `tiktok-get-identities` again and find the creator's identity, type `AUTH_CODE`. Don't put the code in `tiktok_item_id`. That field takes only the post id.

Rules:

- The identity on the ad must be the post's owner. It overrides the identity chosen for other ads, so tell the user which handle will show.
- The authorization must outlast the campaign. Ask for the end date, and add it to the plan as a warning if it is close.
- The post keeps its own caption. Send an `ad_text` too, since the tool describes it as required for video ads. Use text that agrees with the caption, and tell the user viewers will see the caption.
- Media comes from the post. Don't send `video_id`, `image_ids` or a display name.
- Posts using music that isn't cleared for commercial use can be rejected. Check with the owner.
- In a multi-language campaign, use a post in the ad group's language. If there is only one post, use uploaded video for the other language.
- Website goals still need a destination URL and a call to action.

## Library assets

- List with `tiktok-get-videos` or `tiktok-get-images` (`page_size` up to 100). Filters accept only ids, so narrow the results yourself.
- Offer only items where `displayable` isn't false. Prefer vertical ones, where height is greater than width.
- Show a short numbered list: file name, duration, dimensions, upload date, and the preview or cover if the client can show images. Preview links expire.
- To reuse the copy of an earlier ad, find it with `tiktok-get-ads` and read its `ad_text`. Asset details don't contain copy.

## New media

`tiktok-upload-video` takes `video_url` and `tiktok-upload-image` takes `image_url`, both with an optional `file_name` of up to 100 characters. The link must open the file itself, without a login. Sharing pages from cloud drives usually don't work. Use a direct download link.

| | Recommended | Notes |
| --- | --- | --- |
| Video | 9:16, 1080 x 1920, MP4 or MOV (H.264), 5 to 60 seconds, with sound | 9 to 15 seconds is a good first test. 1:1 and 16:9 run, but lose screen space |
| Image | 9:16, 1080 x 1920, JPG or PNG | Video nearly always suits TikTok better |

If an upload fails twice, ask for a re-export as MP4 with H.264 at 1080 x 1920, or a different link.

## Covers

The ad tool requires a cover in `image_ids` for `SINGLE_VIDEO` ads, with the same aspect ratio as the video. The user doesn't have to supply one:

1. Call `tiktok-get-video-info` with the `video_ids`.
2. Take `video_cover_url`, the frame TikTok generated.
3. Upload it with `tiktok-upload-image`, and use the returned `image_id` as the cover.

If `video_cover_url` is empty, the video may still be processing. Check again shortly. If it stays empty, or the user wants a better thumbnail, ask for a cover image link in the same ratio. Spark Ads don't need a cover.

## What makes a TikTok ad work

- **Hook in the first 2 seconds:** a claim, a question, a result, a surprising visual. No logo intro.
- **Native look:** a person, a phone, real use. Polished TV ads usually underperform.
- **One idea per video**, with the product visible early.
- **Captions on screen**, kept away from the bottom and right edges where the interface covers them.
- **Sound on**, with music cleared for commercial use.
- **A spoken or written call to action** near the end.
- **No watermarks** from other apps. TikTok can limit their reach.

Recommend 3 or more ads per ad group with different hooks or angles, not the same video with new text. If the user has one video, launch with it, and suggest cutting two more openings from the same footage. Don't delay the launch for this.

## Copy

**Ad text** is 1 to 100 characters, spaces and emoji included. TikTok rejects longer text, so count before showing it. **Display name** is optional, up to 30 characters.

Write 3 to 5 numbered options, each with a different angle and its character count:

- Problem: the pain, in the customer's words
- Benefit: the result they get
- Proof: only real numbers, reviews or awards the user gave you
- Offer or urgency: only a real offer with a real end date
- Trend or point of view: "POV: you finally found..."
- Founder story

Rules:

- Match the video, the landing page and the audience.
- Never invent discounts, ratings, customer counts or testimonials.
- Avoid promised results, before-and-after claims, and health or financial guarantees. They are common reasons for rejection.
- If the user writes their own, keep their words. If it is over the limit, show a shortened version and ask.

### Two or more languages

- Handle one language at a time. Show all options for the first, get the choice, then move to the next.
- Write each language natively. Don't translate word for word. For Arabic, match the dialect to the market, set on-screen text right to left, and mention local payment methods such as Mada, Tamara or cash on delivery only if the user offers them.
- The same video can serve both languages if its speech and on-screen text work for both. Otherwise suggest subtitles or a separate cut.
- Each language's ads go only into ad groups with that language. Check the destination page is in that language too.

## Call to action

Pick by goal, recommend one, and offer two alternatives:

| Goal | Values |
| --- | --- |
| Website | `SHOP_NOW`, `ORDER_NOW`, `LEARN_MORE`, `SIGN_UP`, `BOOK_NOW`, `GET_QUOTE`, `APPLY_NOW`, `SUBSCRIBE`, `CONTACT_US`, `READ_MORE` |
| App | `INSTALL_NOW`, `DOWNLOAD_NOW`, `PLAY_NOW`, `WATCH_NOW` |
| TikTok lead form | `SIGN_UP`, `GET_QUOTE`, `APPLY_NOW`, `BOOK_NOW`, `CONTACT_US`, `LEARN_MORE` |

Good defaults: `SHOP_NOW` for sales, `SIGN_UP` or `GET_QUOTE` for leads, `INSTALL_NOW` for apps, `LEARN_MORE` for the rest. The tool accepts any text, and TikTok checks it against the goal and market. If one is rejected, use `LEARN_MORE`, or a value from an earlier ad with the same goal, and tell the user.
