---
name: schedule-report
description: Schedule a recurring marketing report or alert that JustAd runs on its servers and sends by WhatsApp or email, or list, pause, replace or delete existing scheduled tasks. Use when the user says "schedule a report", "send me a weekly report", "WhatsApp me my spend every morning", "email my client every Monday", "alert me when CPA goes up", "show my scheduled tasks", "pause my report" or "change my scheduled report". For a one-off answer or review in the chat use performance-audit, for a one-off HTML dashboard use create-dashboard, and for slides use create-presentation.
---

# Schedule a report or alert

JustAd runs the task at the set time, with live access to the advertiser's ad data, and sends the result to WhatsApp or email. The user doesn't need Claude open. A separate AI model writes each report (Anthropic's Claude on Amazon Bedrock, run by JustAd), and it knows nothing about this chat, so the prompt you write has to carry everything.

Only schedule marketing content: performance reports, budget pacing, alerts, creative or audience summaries, recommendations. For anything else (greetings, personal reminders, news), say these tasks are for marketing reports and offer one.

## 1. Start

1. If `justad_list_advertisers` isn't in your tool list, follow the justad-connect skill. Otherwise call it and confirm the advertiser. The task belongs to the selected advertiser and reads only its data. For several clients, create one task per advertiser, switching between them.
2. To see or change existing tasks, go to section 5.

## 2. Collect the details

Take everything you can from what the user already said, then ask for the rest in one message. Never ask again for something they gave you.

| Detail | Rules |
| --- | --- |
| What to send | A report (metrics, platforms, level of detail) or an alert (the condition and its threshold) |
| Frequency | `daily`, `weekly` or `monthly` |
| Day | Weekly only, `sunday` to `saturday` |
| Time | `HH:MM`, 24 hour. "Morning" suggests 09:00 and "evening" 18:00; confirm it |
| Timezone | IANA name such as `Asia/Dubai`. Suggest the ad account's timezone |
| Period covered | Ask if it isn't clear. Suggest yesterday for daily, the last 7 days for weekly, the last full month for monthly |
| Platforms | Only the connected ones. If the user names one that isn't connected, say so |
| Detail | Summary (main numbers and 3 takeaways), standard (adds campaigns and recommendations) or deep (adds creatives, audiences and placements) |
| Channel | WhatsApp or email, one per task. For both, create two tasks |
| Recipients | 1 to 10 email addresses, or 1 to 10 WhatsApp numbers |
| Name | Use the user's wording, or suggest one such as "Weekly Meta and Google report". Up to 200 characters |

- **WhatsApp numbers** need a plus sign and the country code, with digits only (`+971501234567`). Remove spaces and dashes. If a number has no country code, ask for it. Never guess it.
- **Weekdays only:** there is no such frequency. Offer a daily task, or five weekly tasks, one per day.
- **More than once a day:** one daily task per time.
- **Periods should be relative** ("the last 7 days"), because fixed dates would repeat the same report forever.

**Monthly tasks run on the day of the month they were created.** There is no setting for the day. A monthly task created on the 24th runs on the 24th, starting today if the time hasn't passed yet, otherwise next month. Tell the user the actual day before creating it. If they want the 1st, they need to create the task on the 1st; until then, offer a weekly task or another day. Avoid creating monthly tasks on the 29th, 30th or 31st, because the date shifts in shorter months.

**Alerts** run at the set time, not the moment something happens. "Tell me when CPA jumps" becomes a daily check. Every run sends a message, so have the prompt ask for a one-line "All normal" with the key numbers when nothing crossed the threshold.

## 3. Write the prompt

You write it, not the user. It can be 10 to 5,000 characters; 400 to 1,200 is usually enough. Include:

1. The advertiser's name and the platforms, with campaign names if the scope is narrower than the account.
2. The period, relative to the time it runs ("the last 7 complete days before today, in the Asia/Dubai timezone"), and the comparison ("against the 7 days before that").
3. The metrics, and which result counts (purchases, leads, installs).
4. The structure: what comes first, how many campaigns to show, how many recommendations.
5. For an alert, the exact condition, the baseline, a minimum spend so tiny campaigns don't trigger it, and what to send when nothing is wrong.
6. The rules: use only real data, keep each account's currency, never add up different currencies, and name any platform that returned no data.
7. The language, the tone and the reader (owner, media buyer, client).
8. The format for the channel:
   - **WhatsApp:** plain text under about 1,500 characters, the main numbers first, one line per platform, 1 to 3 actions, no tables, no HTML.
   - **Email:** a clean HTML email with a short summary at the top, tables, and changes marked with a sign as well as color.

Example for WhatsApp:

> Write a short daily ad summary for the advertiser Glow Skincare, covering Meta and TikTok. Period: yesterday, in the Asia/Dubai timezone, compared with the average of the 7 days before it. For each platform, give one line with spend, purchases, cost per purchase and ROAS, each with its percentage change. Then name the best and the worst campaign by cost per purchase, counting only campaigns that spent at least 100 AED. End with one recommended action. Use only real data from the ad accounts. If a platform returned no data, say so. Format: plain text for WhatsApp, under 1,000 characters, no tables. Language: English.

Before scheduling a report, offer to run the same request once in the chat, so the user can see the content and adjust it.

## 4. Confirm and create

Tasks can't be edited after they're created, so show everything first:

- Name, schedule with timezone (and the day of the month if monthly), period and platforms
- Channel and every recipient
- The prompt
- That JustAd stores the prompt and recipients, and keeps sending until the task is paused or deleted, even if the user disconnects Claude
- That a change later means deleting it and creating a new one

After a clear yes, call `justcron-create-task` with `prompt`, `label`, `frequency`, `time`, `timezone`, `delivery_channel`, `day_of_week` for weekly tasks, and either `email` or `whatsapp_numbers`, never both.

Then report the name, the recipients and the first run. The tool returns `next_run_at` in UTC: convert it to the task's timezone and check that it's the day the user expects. If it isn't, delete the task and sort it out with them.

If the call fails, fix the field named in the error and try once more. If you can't tell whether it worked, check `justcron-list-tasks` first, so the recipients don't get the report twice.

## 5. Manage existing tasks

`justcron-list-tasks` returns the selected advertiser's tasks. Filter with `status` `active` or `paused`. Show the name, schedule, timezone, channel, recipients, status, and last and next run. It doesn't return the prompt.

- **Pause:** `justcron-pause-task` with the `task_id`. Resuming is done under Scheduled Tasks in the JustAd app.
- **Delete:** confirm the exact task by name first, because it's permanent. Then `justcron-delete-task`.
- **Change anything** (time, recipients, content, channel): explain that tasks can't be edited, and offer to replace it. The old prompt can't be read back, so agree the content again. Create the new task first, check it, then delete the old one.

If several tasks match what the user said, ask which one. If a task they expect isn't there, it may belong to another advertiser.
