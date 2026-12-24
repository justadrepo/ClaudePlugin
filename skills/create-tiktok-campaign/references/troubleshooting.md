# Troubleshooting

Read this when a call fails, or when the user asks for something the tools may not support.

TikTok errors come back with a code, a message, and the request that was sent. Read the message first: it often names the field and the valid values. Fix the cause and retry once. If it fails again, stop and show the user the message.

## Before creating

| Problem | What to do |
| --- | --- |
| No credentials, or an expired or invalid token | Stop. The user connects or reconnects TikTok in the JustAd app, or picks another advertiser |
| No identity, or only `CUSTOMIZED_USER` | Stop. The user links a TikTok account in TikTok Ads Manager or Business Center, then reload `tiktok-get-identities` |
| `BC_AUTH_TT` identity without a Business Center id | Ask for the id. Ads fail without `identity_authorized_bc_id` |
| No pixel for a conversion goal | Offer `tiktok-create-pixel`, switch to Traffic, or stop |
| Quiet pixel or no recent conversions | Warn, suggest checking Events Manager and a higher-funnel event. Don't block |
| No app for app promotion | Stop. The app is registered in TikTok Ads Manager |
| No form page id for lead ads | Wait for it, or switch to website leads. Never build the campaign without it |
| Inferred goal conflicts with the landing page | Ask about the goal. Keep inferring the rest |
| Budget too thin for the ad groups | Fewer structures, one language first, or a higher budget. Show the numbers |
| The user comes back later | Check `tiktok-get-campaigns` for anything already built before starting again |

## While creating

| Failure | Likely cause | Fix |
| --- | --- | --- |
| Upload fails | Link needs a login, or isn't the file itself. Unusual codec | Direct link, or re-export as MP4 with H.264. Two tries, then ask for another file |
| Campaign: invalid objective | Old or misspelled name | Use the names in the objective table |
| Campaign: budget below the minimum | Currency equivalent of the floor | Show the stated minimum, and agree a new amount |
| Ad group: input rejected before reaching TikTok | A required field is missing | Check the required list in the payload reference. `budget` and `budget_mode` are always required |
| Ad group: budget conflicts with campaign budget | CBO campaign | See the CBO note in the payload reference |
| Ad group: invalid optimization goal, billing event or event | Wrong pairing or renamed value | Copy the values from an earlier ad group with the same objective |
| Ad group: location not available | Location isn't open to this objective or account | Check `tiktok-get-regions` with the same `objective_type`. Ask before removing a location |
| Ad group: invalid interest or keyword | Id from the wrong list, or outdated | Look it up again. Category ids and keyword ids aren't interchangeable |
| Ad group: start time | In the past, or timezone mix-up | Set a later time, converted to UTC |
| Ad: post not authorized | Spark authorization missing or expired | Leave the rest disabled. The owner authorizes the post, then create only the ad |
| Ad: identity error | Deprecated type, wrong owner, or missing Business Center id | Use the post owner's identity for Spark, `TT_USER` or `BC_AUTH_TT` otherwise |
| Ad: image or cover error | Missing cover, or a different ratio from the video | Redo the cover from the video's own frame |
| Ad: text error | Empty or over 100 characters | Shorten it with the user's approval |
| Timeout or unclear result | The object may exist | Look for it by name first. Create again only if it isn't there |

After any failure, tell the user which step failed, what TikTok said, what exists with ids, and that all of it is disabled. If a read-back shows anything as `ENABLE` before approval, set it to `DISABLE` right away with the matching status tool, and say so.

## After creating

- Ads normally show `AD_STATUS_AUDIT` in `secondary_status` while under review.
- `AD_STATUS_DISABLE_BY_AUDIT_FAILED` or a similar value means the ad was rejected. Give the reason if the response has one. Otherwise it is in TikTok Ads Manager. Rejections need a creative, text or landing page change, not a retry.
- No tool sweeps a whole campaign for delivery errors. Read the statuses with `tiktok-get-ads`, and use `tiktok-get-ad-details` for a single ad.

## What these tools can't do

| Not available | Instead |
| --- | --- |
| Read the account's currency, timezone or balance | Ask the user |
| Create or list instant forms | TikTok Ads Manager, then ask for the page id |
| Create an identity or redeem a Spark code | TikTok Ads Manager or Business Center |
| List TikTok posts | Ask for the link |
| List or create custom audiences | TikTok Ads Manager, then ask for the audience id |
| Estimate audience size | TikTok Ads Manager shows it while editing an ad group |
| Read pixel event volume | TikTok Events Manager |
| Register an app | TikTok Ads Manager |
| Shop, catalog and Smart+ campaigns | TikTok Ads Manager |
| Switch between campaign and ad group budgets, or change the objective | New campaign, with approval |
| Delete anything | Disable here, delete in TikTok Ads Manager |
