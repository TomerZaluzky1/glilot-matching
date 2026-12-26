# AI Portfolio Matching & Outreach — prototype

**Live demo:** https://tomerzaluzky1.github.io/glilot-matching/ (no login needed; works in any modern browser)

Built for the Glilot Capital *AI & Business Solutions Specialist* assignment (Option 1). It uses fictional data, and no real outreach is ever sent.

## What it does
1. **Finds matches** between network executives and portfolio companies. It reads meeting notes, engagement history and portfolio requests.
2. **Applies guardrails before scoring.** It honours do-not-contact and no-pitch instructions (including expiry dates), prevents duplicate intros, re-opens conditional declines only when a later note shows renewed interest, and respects timing windows.
3. **Ranks and explains** every recommendation with the note and engagement IDs behind it.
4. **Drafts personalised outreach** grounded in relationship history. Every draft is edited and approved by the relationship owner.
5. **Re-checks every approval** whenever the data changes and again right before export. An approved intro that later hits a guardrail (e.g. a new "do not contact" note) is withdrawn automatically.
6. **Today's top 5 actions & "Why now"**: ranks what's time-sensitive (follow-ups they asked for, timing windows, founder deadlines), with the dated trigger behind each.
7. **Exports approved items to Obert** as an idempotent JSON payload (a stable `external_id` per executive × company), and **tracks outcomes** in a funnel.
8. **Works like a CRM:** a Dashboard with "My tasks today", a Matches list with saved views (Ready, Due this week, In flight, Nurture, Blocked) and a clear action item per row, a **Pipeline** board from recommendation to meeting, a record page per person, a founder-requests board, global search, and a **"Viewing as" partner switch** that scopes everything to one partner's relationships.
9. **Insights for the fund:** demand per portfolio company (click any company or number to drill into the executives behind it), portfolio gaps and external signals.
10. **Goes beyond the brief:** "give-first" non-commercial actions, an asks-per-executive monitor (it informs, never blocks), portfolio-gap detection for the investment team, and a simulated external-signals feed.

## Try it
- **Dashboard → ▶ Try a scenario:** adds a "do not contact" note to the top match and shows the recommendations react; one click undoes it.
- **Matches:** click any row to see the evidence, guardrail checks and draft.
- **Viewing as** (top bar): switch to Partner A/B/C to see only that partner's tasks, matches and approvals.
- **Insights:** click a number (e.g. CloudSentinel "On hold") to see who is behind it and why.
- **Data & settings → Add a meeting note:** for example, add *"asked not to contact until they reach out"* to E11 Amelia Grant and watch the match drop out of the approval queue.
- **Data & settings → Load data:** upload `Glilot Assignment Data - extended.xlsx` (in this repo) or any edited copy; everything recomputes.
- **As of** date (top right): move it to February and watch the timing windows open.

## Files
- `index.html` — the whole app (self-contained, no server).
- `Glilot Assignment Data - extended.xlsx` — the original dataset plus one added sheet, *External Signals*. That sheet simulates job-change, news and hiring signals to show how external triggers would feed prioritisation. The original sheets are unchanged, and the app works without the added sheet.
