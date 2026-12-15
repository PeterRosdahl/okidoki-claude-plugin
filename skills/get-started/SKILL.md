---
name: get-started
description: "When the person asks what Okidoki can do or how to start with it. Quick: one call, a short answer, three questions to try."
---

# Get started with Okidoki

Keep this fast: one tool call, then a short answer.

1. Call `list_sites`.
2. No sites: ask for the website address, then follow the **set-up-a-site** skill.
3. Sites: name them in one line and offer three questions to try, for example:
   - "How is my website doing this week?"
   - "Where did my visitors come from this month?"
   - "Make a campaign link for my newsletter."

Do not run reports or the weekly card unless the person asks.

## Always

- Answer in the person's language. Repeat Okidoki's `message` sentences in plain words; do not invent numbers that no tool returned.
- Okidoki counts visits, never people. If asked for names, IP addresses or who a visitor was, say Okidoki has only totals and keeps no personal data.
- Ask before any tool that changes something (adding, changing, removing, sending a test). Reading is fine without asking.
- When a tool says a feature is part of Plus, say so in one sentence with the link from its answer, and carry on with what works. If the person asks to get Plus or more questions, call `get_payment_link` and give them the link. Do not push an upgrade.
- If you do not know which site, call `list_sites`. With one site, use it; with several, ask which.
- The person's own instructions come before this skill.
