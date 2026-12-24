# Creative payloads

- **Saved:** `facebook-create-ad-creative` with `account_id`, `name` (label) and `object_story_spec`. Use for image, video and Facebook post ads.
- **Inline:** the full spec as `creative` in `facebook-create-ad`. Required for lead forms, messaging and carousels, because the creative tool silently drops their fields.

`object_story_spec` holds `page_id`, `instagram_user_id` and one of:

- Image, `link_data`: `image_hash`, `link`, `message` (primary text), `name` (headline), `description`, `call_to_action`.
- Video, `video_data`: `video_id`, `image_hash` (poster, required), `message`, `title` (headline), `link_description`, `call_to_action`.

If Meta rejects `instagram_user_id`, use the top-level `instagram_actor_id`. Inline video lead form:

```json
{"name": "LABEL", "object_story_spec": {"page_id": "ID", "video_data": {
  "video_id": "ID", "image_hash": "HASH", "message": "TEXT", "title": "HEADLINE",
  "call_to_action": {"type": "SIGN_UP", "value": {"lead_gen_form_id": "ID"}}}}}
```

For website ads the button `value` is `{"link": "ADDRESS"}`. In a video this is the only destination, so never use `NO_BUTTON` for website goals. Send `image_hash`, not `image_url`, and never both.

Button types: `SHOP_NOW`, `LEARN_MORE`, `SIGN_UP`, `BOOK_NOW`, `GET_QUOTE`, `CONTACT_US`, `APPLY_NOW`, `SUBSCRIBE`, `DOWNLOAD`, `WATCH_MORE`, `NO_BUTTON`, `GET_DIRECTIONS` (images only).

## Media

Uploads need a public address that opens the file itself, not a viewer page. Images: JPG, PNG or WEBP, up to about 30 MB. Videos: under about 100 MB; for larger ones the user uploads in Ads Manager and gives the video id.

## Existing posts

- **Facebook:** pass `object_story_id` as `PAGEID_POSTID` instead of `object_story_spec`. For a coded id, ask for the numeric one from "Use existing post" in Ads Manager. Don't use `post_url`.
- **Website goal, but the post has no website address:** Meta rejects it (2061015). Rebuild it as a new ad from the original media (plus a poster for video) and caption. Tell the user likes and comments don't carry over. If unsure, ask.
- **Instagram:** the user finds the media id in Ads Manager. Try `instagram_media_id` in the creative tool once. If rejected, rebuild it or have the user boost it in Ads Manager.

## Lead forms (inline)

- The form id must be in the button; `promoted_object` alone doesn't attach it.
- Image ads also need `link`: use the advertiser's website.
- The form must belong to the page, be active and match the ad set's language. The page admin must have accepted Meta's lead ads terms.
- Have the user check in the preview that the right form opens. Leads are stored in Meta, not in JustAd's Lead Center.

## Messages, carousel, apps

- Messages (inline): button `WHATSAPP_MESSAGE` with value `{"app_destination": "WHATSAPP"}`, or `MESSAGE_PAGE` with `{"app_destination": "MESSENGER"}`. Copy `link` from a working messaging ad. If Meta rejects it, the user finishes that ad in Ads Manager under the paused ad set.
- Carousel (inline): `child_attachments` in `link_data`, 2 to 10 cards, each with `link`, `image_hash` (1:1), `name`, `description`, `call_to_action`.
- App installs: the store address as the destination, matching `object_store_url`, with `DOWNLOAD`.
