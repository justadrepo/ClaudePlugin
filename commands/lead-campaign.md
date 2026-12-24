---
description: Plan and build a lead generation campaign with a JustAd form, a landing page and ads, and ask before launching
argument-hint: "[offer or product]"
---

Build a lead generation campaign end to end, using the create-landing-page skill for the page and form, then the create-campaign skill of each chosen platform (create-facebook-campaign, create-google-campaign, create-tiktok-campaign or create-snapchat-campaign) for the ads. The steps below set the order.

Offer: $ARGUMENTS

1. Call `justad_list_advertisers` and confirm the advertiser.
2. Ask for anything missing: the offer, target audience, markets, platforms, daily budget, timeline, and the fields the form should collect.
3. Create the form with `jusform-create-form` and write a single self-contained, mobile-first landing page that posts leads to the endpoint that tool returns, with UTM values from the page URL. Give the user the HTML and tell them to publish it from the JustAd app (the form only accepts leads from pages hosted by JustAd), then ask for the published URL.
4. On each chosen platform, look up the real ids you need and build the campaign structure with the published page URL plus UTM parameters. Everything stays paused.
5. Summarize the full plan (objective, budget, schedule, targeting, creative, destination URL per platform) and wait for an explicit go-ahead before activating anything.
6. After launch, offer a daily leads and cost-per-lead report on WhatsApp, and remind the user that leads appear in Lead Center.
