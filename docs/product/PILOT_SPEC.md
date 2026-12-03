# Pilot specification — TaxCalendar

Status: **Proposed for client confirmation**. Price: **₹26,500**. Buyer: CA Firm / Startup. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Founders miss GST due dates and pay penalties. The buyer is a CA firm or startup finance owner. The buyer pays the studio **₹26,500**; tax treatment is unconfirmed. The client pays email, hosting and other provider fees directly.

### Current workflow and cost baseline

Today accountants maintain due dates in spreadsheets/diaries, send reminders manually and answer client status calls, while dates and official links change across sources. Cost sits in recurring review/reminder time, missed-deadline and penalty exposure, and repeated client follow-up. Before M1, confirm clients/obligations per month, accountant minutes, reminder effort and any penalty history as client-supplied context; no penalty avoidance or compliance guarantee is made.

### Jobs to be done

1. Maintain accountant-entered and accountant-reviewed compliance due dates.
2. Assign obligations to operator-managed client profiles with data separation.
3. Schedule email reminders through one approved provider and record delivery/failure.
4. Link to reviewed official payment/filing pages and record acknowledgment.

### Client-showable outcome

The client can show a reviewed compliance calendar: every due date has an accountant source/review, each client sees only assigned obligations, email reminders have provider status, and acknowledgment is recorded against the official reviewed link. The app does not invent dates, file returns, create/pay challans or guarantee penalty avoidance. WhatsApp and client self-service are not part of the pilot.

### Constraints and assumptions

- One firm/operator, operator-managed client profiles, one email provider/template set, one production environment. No WhatsApp adapter, client self-service/multi-tenant portal, automated filing, challan generation, tax advice or penalty guarantee.
- Due dates are entered and reviewed by the accountant; the app does not invent dates. Deadlines may change and must be re-reviewed.
- The client supplies email provider/templates/schedule, accountant versus client permissions/data separation, due-date source/review, time zone/holiday changes, acknowledgment semantics and official links.
- Success means F1–F5 pass, unreviewed dates cannot be scheduled, client data is separated, email failures are visible and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Accountant/operator:** creates/reviews due dates and official links, manages client profiles/assignments, configures email templates/schedule, reviews reminder status and exports/acknowledges on behalf.
- **Client viewer:** views only assigned obligations, due dates, reviewed official links and reminder/acknowledgment status; may acknowledge an obligation if the approved rule allows. Cannot edit dates, assignments or other clients' data.
- **Worker/service:** schedules and sends approved email reminders, records provider status and creates acknowledgment records from authorized actions; cannot verify dates or change assignments.
- **Anonymous/public:** no access to client profiles, obligations, reminders or links beyond any explicitly public official URL.

### F1 — Maintain accountant-approved due dates

- **Actor:** Accountant/operator.
- **Input:** obligation type/authority, due date, source URL/reference, review note and optional recurrence/holiday/time-zone rule.
- **Output:** `Obligation` and `Deadline` in `draft`, then `accountant_verified` after review.
- **Validation:** due date and time zone are valid; source/official link is reviewed; recurrence/holiday rule is explicit; only the accountant can verify.
- **Empty state:** no obligations shows a create action and no scheduled reminders.
- **Error state:** invalid date/source or failed save preserves the draft and shows field errors; unverified dates cannot be scheduled.
- **Permission failure:** client/worker cannot create/verify dates; cross-firm obligation access is denied.

### F2 — Assign obligations to operator-managed client profiles

- **Actor:** Accountant/operator.
- **Input:** client profile, assigned obligation/deadline and optional client-specific note.
- **Output:** `ClientObligation` assignment with client scope and status.
- **Validation:** client profile belongs to the firm; assignment is unique; client-specific due-date overrides require accountant review.
- **Empty state:** no assignments shows an empty client calendar and no reminders.
- **Error state:** invalid/cross-firm client or duplicate assignment is rejected without changing existing assignments.
- **Permission failure:** client cannot assign or view another client; worker cannot change assignments; cross-firm access is denied.

### F3 — Schedule email reminders and record status

- **Actor:** worker sends; accountant configures/reviews.
- **Input:** verified assignment, approved email template/version, recipient, schedule/time zone and provider credentials.
- **Output:** `Reminder` in `scheduled`, then `reminded` with provider message ID/status or a visible failure/retry.
- **Validation:** only verified dates and approved templates/recipients are used; schedule is future and time-zone aware; idempotency key is assignment + due date + template version.
- **Empty state:** no verified/assigned obligations means no reminder is scheduled.
- **Error state:** provider denial/timeout/rate limit or invalid recipient leaves a visible retryable failure; no false reminded status.
- **Permission failure:** worker cannot change template/assignment; client cannot trigger reminders for others; cross-firm send is denied.

### F4 — Link reviewed official payment/filing pages

- **Actor:** Accountant reviews/publishes; client opens.
- **Input:** official URL, authority/label, review note and optional jurisdiction/obligation mapping.
- **Output:** reviewed `OfficialLink` shown with the assigned obligation.
- **Validation:** URL scheme/host is allowlisted and reviewed; redirects are checked; the link is informational and does not create/pay a challan.
- **Empty state:** no reviewed link shows no link and an operator configuration warning.
- **Error state:** unsafe/unreviewed URL is blocked and not shown; link-check failure leaves the last reviewed state with a warning.
- **Permission failure:** only accountant can add/review links; client/worker cannot alter them; cross-firm link access is denied.

### F5 — Record acknowledgment

- **Actor:** Client viewer (if allowed) or accountant on behalf.
- **Input:** assigned obligation, acknowledgment action and optional note/timestamp.
- **Output:** `Acknowledgment` and obligation status `acknowledged` with actor/time.
- **Validation:** only the assigned client or authorized accountant can acknowledge; the current verified due date/version is referenced; repeat acknowledgments follow the approved idempotency rule.
- **Empty state:** no acknowledgment shows pending status and no false completion.
- **Error state:** failed save is visible and retryable; it does not mark acknowledged until persisted.
- **Permission failure:** another client, worker or anonymous user cannot acknowledge; cross-firm acknowledgment is denied.

### State and action rules

`draft → accountant_verified → scheduled → reminded → acknowledged`

- Accountant review: `draft → accountant_verified`; edits to date/source/assignment return the affected deadline to `draft` for re-review.
- Valid assignment/template/schedule: `accountant_verified → scheduled`; unverified dates cannot be scheduled.
- Provider acceptance: `scheduled → reminded`; provider failure leaves `scheduled` with retry state and visible evidence.
- Authorized acknowledgment: `reminded|scheduled → acknowledged` with actor/time and the verified deadline version; a later date change requires re-review and may reset acknowledgment under the approved rule.
- Duplicate reminder jobs use the same assignment + due date + template key and cannot send duplicate emails.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| TC-01 | Email provider, sender identity, templates/versions and schedule | Client accountant + provider | **Open — blocker** | Blocks F3 and M1 |
| TC-02 | Accountant versus client permissions, client profiles and data separation | Client accountant/owner | **Open — blocker** | Blocks F2/F5 |
| TC-03 | Due-date source/review, recurrence, time zone and holiday-change rule | Client accountant | **Open — blocker** | Blocks F1/F3 |
| TC-04 | Official-link allowlist, review owner and redirect/link-check policy | Client accountant | **Open — blocker** | Blocks F4 |
| TC-05 | Acknowledgment semantics, who may acknowledge and reset-on-date-change rule | Client accountant | **Open — blocker** | Blocks F5 |
| TC-06 | Email only at ₹26,500; WhatsApp adapter and client self-service/multi-tenant portal are later | Studio lead + Client owner | **Resolved for this pilot** | Written in PRD/SCOPE/architecture |
| TC-07 | Named acceptance signatory and representative client/deadline/email fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| TC-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved email, permission, due-date, official-link, acknowledgment and acceptance-owner items must be closed before a development prompt is treated as build-ready.
