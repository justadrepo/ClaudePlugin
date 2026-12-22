---
description: Analyze winning ads and write new creative angles, briefs, scripts and ad copy for each platform
argument-hint: "[product or campaign] [platforms] [languages]"
---

Write creative briefs and ad copy following the "Creative strategy, briefs and copywriting" playbook in the justad-strategy skill.

Brief: $ARGUMENTS

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and confirm the advertiser.
2. Ask for anything missing: product or offer, audience, platforms, languages (offer Arabic and English in MENA markets), and brand tone.
3. If the advertiser has live ads, rank them by cost per result and spend over the last 14 to 30 days and analyze the winners' angles, hooks and formats. Use the preview tools to look at them.
4. Build an angle matrix of 3 to 5 angles × personas.
5. For each test creative, write the angle, persona, 2-second hook, script or frame outline, on-screen text, call to action and the format per platform.
6. Write ready-to-use copy within each platform's limits, including Google responsive search ad headlines and descriptions if search is in scope.
7. Propose a test plan (creatives per ad set, budget, when to judge). Offer to upload media and build the ads paused once the user has the assets.
