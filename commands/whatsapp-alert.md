---
description: Schedule a recurring JustAd report or alert delivered to WhatsApp (or email). JustAd writes each report with Anthropic's Claude on Amazon Bedrock (AWS).
argument-hint: "[what to send and when, e.g. daily 8am spend and leads]"
---

Set up a scheduled JustAd task that delivers an ad report or alert to WhatsApp, following the schedule-report skill.

Request: $ARGUMENTS

First make sure the user is signed in to JustAd. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill and wait for the user to sign in before continuing.

1. Call `justad_list_advertisers` and confirm the advertiser the task is for.
2. If the request is empty or missing details, ask for: what to report or watch for, frequency (daily, weekly with the day, or monthly), time, timezone (IANA, for example `Asia/Dubai`), and the WhatsApp number(s) with country code (or email addresses if they prefer email).
3. Write a fully self-contained prompt for the task: the advertiser, platforms, metrics, date range and comparison, alert thresholds if any, and a short WhatsApp-friendly format (key numbers, one line per platform, 1–3 actions, no tables).
4. Show the label, schedule, timezone, recipients and prompt to the user and ask them to confirm. Say that a task can't be edited later, only paused, deleted or replaced, and that a monthly task repeats on the day of the month it was created.
5. After they confirm, call `justcron-create-task`, then report back what was scheduled. Mention they can list, pause or delete it from here at any time.
