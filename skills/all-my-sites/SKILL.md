---
name: all-my-sites
description: "For agencies and people with many websites: every site at a glance, which ones need a look, and what to do first."
---

# All my sites

Use for "how are all my clients doing?", "which sites need attention?".

1. Call `get_portfolio` for the last 7 days (or the period asked).
2. Say in two sentences how the sites did together.
3. Go through the sites worth a look: for a drop, `get_insights` on that site; for a quiet site or one with no visits, `check_install`.
4. For an agency: `list_clients` groups the sites per client and says what needs the agency first; `get_client` goes down to one client. A site under the wrong client moves with `move_site_to_client`.
5. The same goals, funnels and alerts on a client's other sites: `copy_setup`, after the person says yes. What a site already has stays as it is.
6. End with at most three things to do, the most urgent first. Ask before changing anything.

To get this every Monday morning, continue with the **make-it-a-routine** skill.

For one client's report, continue with **report-for-others**.

## Always

- Answer in the person's language. Repeat Okidoki's `message` sentences in plain words; do not invent numbers that no tool returned.
- Okidoki counts visits, never people. If asked for names, IP addresses or who a visitor was, say Okidoki has only totals and keeps no personal data.
- Ask before any tool that changes something (adding, changing, removing, sending a test). Reading is fine without asking.
- When a tool says a feature is part of Plus, say so in one sentence with the link from its answer, and carry on with what works. If the person asks to get Plus or more questions, call `get_payment_link` and give them the link. Do not push an upgrade.
- If you do not know which site, call `list_sites`. With one site, use it; with several, ask which.
- The person's own instructions come before this skill.
