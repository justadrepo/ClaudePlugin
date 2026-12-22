---
description: Plan and build a lead generation campaign with a JustAd form, a just.page landing page and paused ads
argument-hint: "[offer or product]"
---

Build a lead generation campaign end to end, following the "Launch a lead generation campaign end to end" playbook in the justad skill.

Offer: $ARGUMENTS

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow "Connect" in the justad skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and confirm the advertiser.
2. Ask for anything missing: the offer, target audience, markets, platforms, daily budget, timeline, and the fields the form should collect.
3. Create the form with `jusform-create-form` and write a single self-contained, mobile-first landing page that posts leads to the form's endpoint with UTM values from the page URL. Give the user the HTML and tell them to publish it to `just.page` from the Just.ad app, then ask for the published URL.
4. On each chosen platform, look up the real ids you need and build the campaign structure with the `just.page` URL plus UTM parameters. Everything stays paused.
5. Summarize the full plan (objective, budget, schedule, targeting, creative, destination URL per platform) and wait for an explicit go-ahead before activating anything.
6. After launch, offer a daily leads and cost-per-lead report on WhatsApp, and remind the user that leads appear in Lead Center.
