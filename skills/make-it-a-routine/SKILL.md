---
name: make-it-a-routine
description: "Ready-made routines that run on a schedule: a Monday check-in, a morning watch, a monthly report, a campaign follow-up and all sites on Monday, and how to set one up."
---

# Make it a routine

Use for "do this every Monday", "check my site every morning", "send me a report on the 1st", "follow up on the campaign", or when the person liked a check-in and might want it again.

## The routines

1. **Monday check-in**, Mondays at 8. Call `get_weekly_brief`. Say in at most three sentences how the week went and list at most three next steps.
2. **Morning watch**, every morning at 8. Call `list_findings` with `days` 1 and `get_recent_events` with `since` set to 24 hours ago. If either is part of Plus, use `get_summary` with `period` yesterday instead. If nothing stands out, answer in one line, like "Nothing new on mysite.com." Otherwise say what happened and why, in two sentences.
3. **Monthly report**, on the 1st at 8. Call `get_summary` with `period` last_month, and `get_report` with `sources` and `goals` for last_month (and `revenue` if the site has sales). Write one headline sentence, three to five short points with the change from the month before, and one thing to do next, so it can be forwarded to a boss or client.
4. **Campaign follow-up**, one, three and seven days after a campaign or newsletter went out. Ask which campaign first. Call `list_results` to find it and `compare_results` to put it next to the one before of the same kind; if the site has ad costs, add `list_ad_costs`. Say what it brought, and "too few to tell" where a number is null. After day seven the routine is done: say so and stop.
5. **All sites on Monday**, for agencies and people with many sites. Call `get_portfolio` for 7d (or `list_clients` when sites are grouped per client) and say which site to look at first and why.

## Set one up

1. Run the routine once now, so the person sees what they would get.
2. Then offer it once, in one sentence: "Do you want me to do this every Monday at 8?" Use the time and day the person prefers. If they say no, do not offer again.
3. If they say yes, create a scheduled task with this app's own way of scheduling. Write the task so it stands on its own: the site, the routine's steps from above, the person's language, and "Only read from Okidoki. Do not add, change or send anything in a scheduled run; list suggestions for me to approve instead."
4. If this app cannot run tasks on a schedule, say so in one sentence and offer what Okidoki does by itself instead (below).

A scheduled run only reads. Changes (a goal, an alert rule, a webhook) wait until the person is there and says yes.

## Okidoki can do it by itself

These work without any AI app, so mention them when they fit better, for example when the person wants it in their inbox or team chat:

- The Monday email with last week's numbers: `set_weekly_email`.
- A saved view sent every Monday or on the 1st, to the person and others: `save_view` with a schedule (Plus).
- Alerts in Slack, Microsoft Teams or Discord as they happen: `list_chat_channels` and `add_chat_channel`.
- A rule that watches one number: `add_alert_rule`. See the **watch-what-matters** skill.

## Always

- Answer in the person's language. Repeat Okidoki's `message` sentences in plain words; do not invent numbers that no tool returned.
- Okidoki counts visits, never people. If asked for names, IP addresses or who a visitor was, say Okidoki has only totals and keeps no personal data.
- Ask before any tool that changes something (adding, changing, removing, sending a test). Reading is fine without asking.
- When a tool says a feature is part of Plus, say so in one sentence with the link from its answer, and carry on with what works. If the person asks to get Plus or more questions, call `get_payment_link` and give them the link. Do not push an upgrade.
- If you do not know which site, call `list_sites`. With one site, use it; with several, ask which.
- The person's own instructions come before this skill.
