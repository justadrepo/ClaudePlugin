# Creative payloads

Two ways to attach a creative to an ad:

- **Saved:** `facebook-create-ad-creative` returns an id, and `facebook-create-ad` gets `"creative": { "creative_id": "<id>" }`. Use it for normal image, video and Facebook post ads. One creative can serve several ad sets.
- **Inline:** pass the full spec as `creative` in `facebook-create-ad`, which forwards it unchanged. Use it for lead forms, messaging and carousels. `facebook-create-ad-creative` silently drops fields outside its schema, including a form id or app destination inside the button, and carousel cards.

`name` on the creative is an internal label, such as `<asset>_<language>`. The headline goes in `link_data` as `name`, or in `video_data` as `title`.

**Instagram.** To run as the Instagram account, put `"instagram_user_id": "<id>"` inside `object_story_spec`. The creative tool also has an older top-level field, `instagram_actor_id`; use that only if Meta rejects the first. Without either, ads on Instagram may run under the page's name.

## Image, website destination

```json
{
  "account_id": "act_<id>",
  "name": "<asset>_<language>",
  "object_story_spec": {
    "page_id": "<page id>",
    "instagram_user_id": "<Instagram account id>",
    "link_data": {
      "image_hash": "<hash>",
      "link": "<landing page URL>",
      "message": "<primary text>",
      "name": "<headline>",
      "description": "<optional description>",
      "call_to_action": { "type": "SHOP_NOW", "value": { "link": "<landing page URL>" } }
    }
  }
}
```

## Video, website destination

```json
{
  "account_id": "act_<id>",
  "name": "<asset>_<language>",
  "object_story_spec": {
    "page_id": "<page id>",
    "instagram_user_id": "<Instagram account id>",
    "video_data": {
      "video_id": "<video id>",
      "image_hash": "<poster image hash>",
      "message": "<primary text>",
      "title": "<headline>",
      "link_description": "<optional description>",
      "call_to_action": { "type": "LEARN_MORE", "value": { "link": "<landing page URL>" } }
    }
  }
}
```

- A thumbnail is required. Upload the poster with `facebook-upload-ad-image` and pass `image_hash`. The tool also accepts `image_url`, but Meta can't fetch images from many hosts, so the hash is safer. Never send both.
- The website link lives only in the button. `NO_BUTTON` leaves a video with no destination, so don't use it for website goals.
- `GET_DIRECTIONS` isn't available for video.
- Always use `video_data` for video, not the `video_id` field in `link_data`.

## Media limits

- Images: JPG, PNG or WEBP, up to about 30 MB. 1080 x 1080 (1:1), 1080 x 1350 (4:5), 1080 x 1920 (9:16).
- Videos: public direct link only, no chunked upload, so keep files under about 100 MB. Larger ones can be uploaded in Ads Manager; ask the user for the video id.
- Uploaded videos take a few minutes to process.

## Existing Facebook post

The id has the form `<page_id>_<post_id>`. If the user's link has the numeric post id, combine it with the page id from `facebook-get-pages-and-instagram-accounts`. Links with a long coded id don't contain it: ask for the numeric post ID, shown when choosing "Use existing post" in Ads Manager. Don't use the tool's `post_url` field; the server doesn't turn it into an id.

**Post has a link, or the goal doesn't need a website** (engagement, awareness):

```json
{ "account_id": "act_<id>", "name": "<label>", "object_story_id": "<page_id>_<post_id>" }
```

**Post has no link and the goal sends people to a website:** Meta rejects it with subcode 2061015. Rebuild it as a new ad:

1. Ask for a public link to the original image or video. For a video already in the ad account's library, the video id is enough. Videos also need a poster image.
2. Upload the media.
3. Use the image or video payload above, with the post's caption as `message` and the destination URL in the link and button.
4. Tell the user: same media and caption, but it's a new ad, so the original post's likes and comments don't carry over.

If you can't tell whether the post has a link, ask.

## Existing Instagram post

`facebook-create-ad-creative` has `instagram_media_id` and `instagram_permalink` fields, but they're passed to Meta as they are and may be rejected. If so, try this inline in `facebook-create-ad`, which uses Meta's own field names but hasn't been confirmed with this tool:

```json
{
  "name": "<label>",
  "object_id": "<page id>",
  "instagram_user_id": "<Instagram account id>",
  "source_instagram_media_id": "<media id>",
  "call_to_action": { "type": "LEARN_MORE", "value": { "link": "<landing page URL>" } }
}
```

The media id isn't in the post's link; the user finds it in Ads Manager. Try each form once. If both fail, rebuild the post from its media as above, or have the user boost it in Ads Manager.

## Lead form (instant form)

Pass it inline as `creative` in `facebook-create-ad`. The form id goes in the button. Setting it on the ad set's `promoted_object` alone doesn't attach the form to the ad.

```json
{
  "name": "<asset>_<language>",
  "object_story_spec": {
    "page_id": "<page id>",
    "instagram_user_id": "<Instagram account id>",
    "link_data": {
      "image_hash": "<hash>",
      "link": "<advertiser's website URL>",
      "message": "<primary text>",
      "name": "<headline>",
      "call_to_action": { "type": "SIGN_UP", "value": { "lead_gen_form_id": "<form id>" } }
    }
  }
}
```

- `link` is required by the format even though the button opens the form. Use the advertiser's website.
- For video, use `video_data` with the poster hash and the same button.
- Buttons that suit forms: `SIGN_UP`, `LEARN_MORE`, `GET_QUOTE`, `APPLY_NOW`, `SUBSCRIBE`, `DOWNLOAD`.
- The form must belong to the page in the creative, be active, and be in the ad set's language.
- The page must have accepted Meta's lead ads terms. If Meta says it hasn't, the page admin accepts them in Meta.
- After creating the ad, have the user open the preview and check that the right form opens.
- Leads from instant forms are stored in Meta, not in JustAd's Lead Center. Tell the user how they'll collect them.

## Messages (WhatsApp, Messenger, Instagram)

Inline in `facebook-create-ad`, with the image or video payload and one of these buttons:

- WhatsApp: `{ "type": "WHATSAPP_MESSAGE", "value": { "app_destination": "WHATSAPP" } }`
- Messenger: `{ "type": "MESSAGE_PAGE", "value": { "app_destination": "MESSENGER" } }`

The required `link` differs by destination. If the account already has a working messaging ad, follow its setup. If Meta rejects the ad, give the user the error and let them finish that ad in Ads Manager under the paused ad set.

## Carousel

Inline in `facebook-create-ad`. Add 2 to 10 cards to `link_data` as `child_attachments`, next to `link` and `message`:

```json
"child_attachments": [
  {
    "link": "<card URL>",
    "image_hash": "<hash>",
    "name": "<card headline>",
    "description": "<card description>",
    "call_to_action": { "type": "SHOP_NOW", "value": { "link": "<card URL>" } }
  }
]
```

Use 1:1 images for every card.

## App install

Use the image or video payload with the store URL as the link and `DOWNLOAD` as the button. The store URL must match `object_store_url` on the ad set.
