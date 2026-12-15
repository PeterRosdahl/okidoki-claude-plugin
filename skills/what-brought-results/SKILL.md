---
name: what-brought-results
description: "Find out what brought the sales, sign-ups and other goals: which channel, campaign or post, the usual way to a goal, how the marketing went and what to do next month, and whether the ad budgets hold."
---

# What brought results

Use for "what gave us the sales?", "which channel works best?", "how did the marketing go?", "are we over the ad budget?".

1. Call `get_attribution` for the period. Name the channel with the most results and the one with the best result per 100 visits; they are often not the same. With `channel` set it goes down to the sources, posts and campaigns inside one channel, with `level` campaign to every campaign with its cost.
2. For one goal, `get_goal_journey` shows the usual way there, walked back from where it is reached, and the step most people leave from.
3. For "how did the marketing go?": `get_marketing_plan` has what the ads cost, what they brought and what to do next month. Repeat its suggestions as suggestions; change nothing.
4. Ad budgets: `list_ad_budgets` says per channel whether the month is heading over or under. Set or change a budget with `set_ad_budget`, and remove one with `remove_ad_budget`, only after the person says yes.
5. One email, campaign or occasion against another: `list_results`, then `compare_results` (or the **compare-things** skill).
6. AI agents as customers: `get_agent_visits` shows which AI agents visited for someone, the goals and orders they reached, and the pages where they stopped.

Say "too few to tell" where a number is null or the counts are small. Okidoki ties results to where visits came from, never to a person, and a result after a campaign is not proof that the campaign caused it.

## Always

- Answer in the person's language. Repeat Okidoki's `message` sentences in plain words; do not invent numbers that no tool returned.
- Okidoki counts visits, never people. If asked for names, IP addresses or who a visitor was, say Okidoki has only totals and keeps no personal data.
- Ask before any tool that changes something (adding, changing, removing, sending a test). Reading is fine without asking.
- When a tool says a feature is part of Plus, say so in one sentence with the link from its answer, and carry on with what works. If the person asks to get Plus or more questions, call `get_payment_link` and give them the link. Do not push an upgrade.
- If you do not know which site, call `list_sites`. With one site, use it; with several, ask which.
- The person's own instructions come before this skill.
