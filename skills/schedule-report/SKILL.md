---
name: schedule-report
description: Schedule a recurring marketing report or alert that JustAd runs on its servers and sends by WhatsApp or email, or list, pause, replace or delete scheduled tasks. Use when the user says "send me a weekly report", "WhatsApp me my spend every morning", "alert me when CPA goes up", "show my scheduled tasks" or "pause my report". For a one-off review use performance-audit, for a dashboard create-dashboard, and for slides create-presentation.
---

# Schedule a report or alert

JustAd runs the task at the set time with live ad data and sends the result, even when Claude isn't open. A separate AI model writes each report (Anthropic's Claude on Amazon Bedrock, run by JustAd). It knows nothing about this chat, so your prompt has to carry everything. Only schedule marketing content.

## 1. Start

If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill. Otherwise call it and confirm the advertiser. A task belongs to the selected advertiser and reads only its data, so several clients need one task each. For existing tasks, go to section 5.

## 2. Collect the details

Take what the user already said, then ask for the rest in one message.

| Detail | Rules |
| --- | --- |
| Content | A report, or an alert with its condition and threshold |
| Frequency | `daily`, `weekly` or `monthly` |
| Day | Weekly only, `sunday` to `saturday` |
| Time and timezone | `HH:MM`, 24 hour, and an IANA name such as `Asia/Dubai` |
| Period | Relative. Suggest yesterday, the last 7 days or the last full month |
| Platforms | Only connected ones |
| Channel | WhatsApp or email. For both, create two tasks |
| Recipients | 1 to 10 emails, or 1 to 10 WhatsApp numbers with a plus sign, country code and digits only. Never guess a country code |
| Name | Up to 200 characters |

- **Weekdays only:** offer a daily task, or five weekly ones. **More than once a day:** one daily task per time.
- **Monthly tasks run on the day of the month they were created.** The day can't be set. The first run is today if the time hasn't passed, otherwise next month. Tell the user the actual day before creating it. For the 1st, the task must be created on the 1st. Avoid the 29th to 31st, because the date shifts in shorter months.
- **Alerts** are checked at the set time, not the moment something happens, and every run sends a message. Have the prompt ask for a one-line "All normal" when nothing crossed the threshold.

## 3. Write the prompt

You write it, in 10 to 5,000 characters (400 to 1,200 is usually enough). Include:

1. Advertiser, platforms, and campaign names if the scope is narrower.
2. The period relative to the run time, with the timezone, and the comparison period.
3. Metrics, and which result counts (purchases, leads, app installs).
4. The structure: what comes first, how many campaigns and recommendations.
5. For an alert: the exact condition, the baseline, a minimum spend, and what to send when all is well.
6. Rules: only real data, each account's own currency, never add up different currencies, and name any platform that returned no data.
7. Language, tone and reader.
8. Format. WhatsApp: plain text under about 1,500 characters, main numbers first, no tables. Email: a clean HTML email with a summary at the top.

Offer to run the same request once in the chat first, so the user can adjust it.

## 4. Confirm and create

Tasks can't be edited later, so show the name, schedule with timezone (and the day if monthly), period, platforms, channel, every recipient and the prompt. Say that JustAd stores the prompt and recipients and keeps sending until the task is paused or deleted, even if the user disconnects Claude.

After a clear yes, call `justcron-create-task` with `prompt`, `label`, `frequency`, `time`, `timezone`, `delivery_channel`, `day_of_week` for weekly tasks, and either `email` or `whatsapp_numbers`, never both.

Report the first run: convert `next_run_at` from UTC to the task's timezone and check that it's the day the user expects. If it isn't, delete the task and settle it with them. If the call fails, fix the named field and try once more. If the result is unclear, check `justcron-list-tasks` before retrying, so recipients don't get the report twice.

## 5. Manage existing tasks

`justcron-list-tasks` returns the selected advertiser's tasks, with an optional `status` of `active` or `paused`. It doesn't return the prompt.

- **Pause:** `justcron-pause-task` with the `task_id`. Resuming is done under Scheduled Tasks in the JustAd app.
- **Delete:** permanent, so confirm the exact task by name, then `justcron-delete-task`.
- **Change:** offer a replacement. Agree the content again, create the new task, check it, then delete the old one.

If several tasks match, ask which one. A missing task may belong to another advertiser.
