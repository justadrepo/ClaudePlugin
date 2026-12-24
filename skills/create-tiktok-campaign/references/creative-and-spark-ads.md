# Creative and Spark Ads

## Spark Ads

No tool lists posts. Ask for the post's full address. The post id is the long number after "video". Short share addresses don't contain it.

Confirm the owner and that the post is authorized. Nothing can check this before the ad is created.

- **Brand account, `TT_USER`:** the post is public and allowed for ads in the TikTok app.
- **Business Center, `BC_AUTH_TT`:** shared with permission to use its posts.
- **Creator, `AUTH_CODE`:** the creator turns on ad authorization and sends the video code. The user enters it in TikTok Ads Manager under Spark Ads posts. Then call `tiktok-get-identities` again.

Rules:

- `tiktok_item_id` takes only the post id, never the code.
- The identity must be the post's owner. Tell the user which handle will show.
- Authorization must outlast the campaign. Ask for its end date.
- The post keeps its caption. Still send an `ad_text` that agrees with it.
- Website goals still need a landing page and a button.
- If authorization fails, the owner authorizes the post, then create only the ad.

## Media

- **Library:** `tiktok-get-videos`, `tiktok-get-images` (`page_size` up to 100, filters take only ids). Skip items where `displayable` is false.
- **New:** `tiktok-upload-video` (`video_url`), `tiktok-upload-image` (`image_url`), optional `file_name` up to 100 characters. The address must open the file itself without a login. Cloud drive sharing pages usually fail. After two failures, ask for an MP4 (H.264) or another address.
- **Specs:** 9:16, 1080 x 1920. Video MP4 or MOV, 5 to 60 seconds, no other app's watermark, music cleared for commercial use. Images JPG or PNG.
- **Cover:** `SINGLE_VIDEO` ads need one in `image_ids`, in the video's ratio. Call `tiktok-get-video-info` with `video_ids`, upload its `video_cover_url` with `tiktok-upload-image`, and use the returned `image_id`. If empty, the video may still be processing. Check again, then ask for an image. Spark Ads need none.

## Copy

- `ad_text` is 1 to 100 characters, counting spaces and emoji. `display_name` is optional, up to 30.
- Offer 3 to 5 numbered options with character counts, one language at a time, written natively.
- Never invent discounts, ratings or testimonials. Avoid promised results, before-and-after claims, and health or financial guarantees.
- Shorten the user's own text only with their approval.

## Buttons (`call_to_action`)

- Website: `SHOP_NOW`, `ORDER_NOW`, `LEARN_MORE`, `SIGN_UP`, `BOOK_NOW`, `GET_QUOTE`, `APPLY_NOW`, `SUBSCRIBE`, `CONTACT_US`, `READ_MORE`
- App: `INSTALL_NOW`, `DOWNLOAD_NOW`, `PLAY_NOW`, `WATCH_NOW`
- TikTok form: `SIGN_UP`, `GET_QUOTE`, `APPLY_NOW`, `BOOK_NOW`, `CONTACT_US`, `LEARN_MORE`

If rejected, use `LEARN_MORE` or a value from an earlier ad with the same goal, and tell the user.
