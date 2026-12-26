# AI Portfolio Matching & Outreach: prototype

**Live demo:** https://tomerzaluzky1.github.io/glilot-matching/ (no login, no paid tools; works in any modern browser)

Built by Tomer Zaluzky for the Glilot Capital *AI & Business Solutions Specialist* assignment (Option 1). It runs on the fictional dataset, and **no real outreach is ever sent**.

---

## 1. The problem, in one paragraph
Glilot's network is one of its biggest assets for the portfolio, but the knowledge sits in scattered meeting notes, past intros and founder requests. Finding the right executive for a founder takes manual digging. The real risk isn't missing an intro: it's making the wrong one, such as pitching someone who asked not to be contacted, introducing the same pair twice, or calling in the wrong quarter. The platform turns that data into a short, safe, prioritised list of actions that each partner approves.

## 2. What it does
1. **Finds matches** between network executives and portfolio companies by reading meeting notes, engagement history and founder requests.
2. **Applies guardrails before scoring:** do-not-contact and no-pitch instructions (with expiry dates), duplicate and in-flight intros, past declines (re-opened only when a later note shows renewed interest), and timing windows.
3. **Ranks and explains** every match (0–100) with the note, engagement and request IDs behind each claim.
4. **Drafts personalised outreach** grounded in the relationship history, for the relationship owner to edit and approve.
5. **Prioritises each partner's day:** *My tasks today* ranks actions by a transparent priority score. Click any score to see its breakdown.
6. **Keeps humans in control:** approve, reject or mark done, all with Undo. Every approval is re-checked whenever the data changes and again right before export, so an approved intro that later hits a guardrail is withdrawn automatically.
7. **Exports approved intros to Obert** as an idempotent payload and tracks outcomes (sent → replied → meeting) in a pipeline.
8. **Works like a CRM:** dashboard, matches with saved views and an action item per row, pipeline board, a record page per person, founder-requests board, global search, and a *Viewing as* partner switch.
9. **Insights for the fund:** demand per portfolio company (click any number to see the executives behind it), portfolio gaps (demand no portfolio company serves yet), and external signals.
10. **Goes beyond the brief:** give-first (non-commercial) actions, an asks-per-executive monitor (it informs, never blocks), and a weekly *Monday brief* per partner.

## 3. Five-minute tour
1. **Dashboard → My tasks today:** click a priority score to see how it's built.
2. **Dashboard → ▶ Try a scenario:** a new "do not contact" note blocks an intro instantly, even an approved one. One click undoes it.
3. **Matches → open any row:** the evidence, guardrail checks and the ready email.
4. **Insights → click any number** (e.g. CloudSentinel "On hold") to see who is behind it and why.
5. **Data & settings:** add a meeting note, or upload `Glilot Assignment Data - extended.xlsx` (in this repo) or any edited copy. Everything recalculates. Each manual change is listed and can be removed, and *Reset demo* restores the original data. Moving the **As of** date (top right) shows timing windows opening.

---

## 4. Approach
**Rules decide; AI writes; humans approve.**

| Step | How |
|---|---|
| 1. Understand the notes | Each note is split into sentences and mapped to a shared taxonomy of ~14 business needs (e.g. SaaS offboarding, third-party access, ransomware readiness). Negated sentences ("Entra ID is working well") are ignored. Portfolio descriptions are mapped to the same taxonomy, which is what connects a buyer's pain to a startup. |
| 2. Guardrails first | Deterministic checks run *before* scoring. The newest instruction wins, and expired restrictions lapse automatically. A blocked pair is never scored into the approval queue. |
| 3. Match score (0–100) | 32% need fit (recency-weighted) + 15% role fit (vs. the company's target buyer) + 25% readiness (budget, timing, tone of the latest note), plus small boosts for VIP tier, an open founder request (and industry fit with it), a timing window opening within 45 days, a fresh external signal, and complementary products when the buyer keeps an incumbent. |
| 4. Task priority (0–100) | Time urgency (35) + deal value (20) + VIP tier (15) + founder demand (10) + relationship risk, i.e. days since last contact (10) + ease (10) + **overdue promise** (+15 when the executive asked us to follow up and we haven't) − ask fatigue (up to −8). Fully explainable in the UI. |
| 5. Drafting | Drafts were generated in batch with Claude and grounded only in the notes. Each draft is tied to a hash of the notes it used, so if the notes change it is discarded and replaced by a template until regenerated. Live regeneration with your own Anthropic key is an optional, experimental extra. |
| 6. Approval → Obert → outcomes | Nothing leaves without an explicit approval. Export uses a stable `external_id` per executive × company, so re-exporting never creates duplicates. Outcomes feed the pipeline. |

## 5. Tech choices
- **One static HTML file on GitHub Pages:** zero cost, zero setup, opens from a link, no server and no database. Reviewers need nothing installed.
- **Plain JavaScript and SheetJS** (to read and write Excel in the browser). No framework, so it's easy to read, audit and change.
- **Claude** for drafting, used where language models are strong. **Not** used for eligibility decisions, where predictability matters more than nuance.
- **Browser storage only:** approvals and edits stay in the reviewer's browser and are never sent anywhere.

## 6. Assumptions
- The newest instruction from an executive overrides older ones. A no-pitch instruction without a date stays in force "until further notice".
- "Q1 / January / after October" style phrases define timing windows, measured against the *As of* date (defaults to today).
- A latest note with no business content (e.g. a scheduling note) continues the earlier thread rather than resetting it.
- An executive's industry isn't in the data. Where shown, it's inferred from the company name and marked with *.
- **External Signals** (8 rows) are simulated to show how job changes, news and hiring would feed prioritisation. They are an added sheet. The five original sheets are unchanged, and the app works without the added sheet.
- Partners A/B/C are the relationship owners and approvers.

## 7. Trade-offs
| Chose | Over | Why |
|---|---|---|
| Deterministic rules for guardrails | An LLM deciding who to contact | A missed "do not contact" is far more costly than a missed match; rules are predictable and auditable. |
| Precision | Recall | Better to surface 10 strong, safe intros than 30 noisy ones; borderline cases go to Nurture, not to the queue. |
| Batch-generated drafts | Live LLM calls | Zero cost and no secrets in a public demo; live regeneration is optional. |
| Browser-only app | A backend | No hosting, no data leaves the browser; the trade-off is no shared state between users (solved in production). |
| A fixed needs taxonomy | Free-form semantic matching | Explainable and testable; the cost is that a brand-new domain needs a new taxonomy entry (see next steps). |

## 8. Integrations (production path)
- **Affinity:** a nightly API sync of people, notes and interactions replaces the Excel upload. Approved intros and outcomes are written back as notes and list entries.
- **Obert:** approved intros are POSTed to Obert's API with the idempotent `external_id`. Webhooks for sent, replied and meeting events update the pipeline automatically.
- **Email / Slack:** the Monday brief is delivered to each partner every week.
- **Signals:** Affinity enrichment, news and hiring feeds replace the simulated sheet.
- **Access:** SSO, each partner sees their own relationships, and every approval is logged for audit.
- **LLM:** a server-side call extracts needs from new notes and drafts emails. At a few cents per note, the cost is negligible at Glilot's scale.

## 9. Success metrics
- **Impact:** % of intros that become meetings; meetings and pipeline created for portfolio companies per quarter.
- **Efficiency:** partner hours saved per week; time from a founder request to the first qualified intro.
- **Relationship safety:** zero intros sent against a contact instruction; duplicate intros prevented.
- **Adoption:** % of recommended actions approved or completed each week; share of founder requests with a qualified candidate.

## 10. Limitations
- The needs taxonomy is fixed (~14 needs). A startup in an unrelated domain gets no matches until its need is added.
- External signals are simulated.
- Drafts are pre-generated. The optional live regeneration (own API key) is experimental and wasn't tested against the live API in this prototype.
- Data and approvals live in one browser, with no multi-user sync or audit log in the prototype.
- The keyword-based reading of notes can miss unusual phrasing. Guardrail phrases are deliberately broad, to fail safe.

## 11. Next steps
1. Connect Affinity (read) and Obert (write + webhooks) behind SSO.
2. Use an LLM to propose new taxonomy needs from notes and portfolio descriptions, with a human approving each one.
3. Learn from outcomes: tune scoring weights from which intros turned into meetings.
4. Add multi-user state, an audit log, and Slack delivery of the Monday brief.
5. Pilot with one partner for two weeks, measure the metrics above, then roll out.

---

## Files
- `index.html`: the whole app (self-contained, no server).
- `Glilot Assignment Data - extended.xlsx`: the original dataset plus the simulated *External Signals* sheet. Download it, edit it and upload it in *Data & settings* to see the platform react.
