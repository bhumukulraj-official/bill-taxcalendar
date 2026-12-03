# Product requirements — TaxCalendar

Status: proposed for client confirmation. Budget envelope: ₹26,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Founders miss GST due dates and pay penalties. The pilot must prove accountant-reviewed due dates, client-separated assignments, scheduled email reminders and reviewed official links with acknowledgment. WhatsApp and client self-service are not part of this price.

## Users and intended result

- **Accountant/operator:** creates/reviews due dates and official links, manages client profiles/assignments, configures email templates/schedule and reviews reminders.
- **Client viewer:** views only assigned obligations, due dates, reviewed links and reminder/acknowledgment status; may acknowledge if allowed.
- **Worker/service:** schedules/sends approved email reminders and records provider status; cannot verify dates or change assignments.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Maintain accountant-entered and accountant-reviewed compliance due dates with source, time zone and recurrence/holiday rules.
2. **F2:** Assign obligations to operator-managed client profiles with firm/client data separation.
3. **F3:** Schedule email reminders through one approved provider/template, with provider status, bounded retry and idempotent sends.
4. **F4:** Link to accountant-reviewed official payment/filing pages with an allowlist and redirect checks; links do not create or pay challans.
5. **F5:** Record acknowledgment by the assigned client or authorized accountant against the verified deadline version.

## Main user journey

The accountant enters a due date and source, reviews it and assigns it to a client profile. The worker schedules the approved email reminder and records provider status. The client views only assigned obligations and the reviewed official link, then acknowledges the current verified deadline. The accountant sees reminder and acknowledgment evidence. Unreviewed dates cannot be scheduled, changed dates require re-review, and no WhatsApp message, filing, challan or tax advice is provided.

Domain lifecycle proposal: `draft → accountant_verified → scheduled → reminded → acknowledged`.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid/unreviewed date, cross-client access, provider denial/timeout, duplicate reminder, unsafe official link and unauthorized acknowledgment before go-live.
- Prove one assignment + due date + template version produces one logical email and that acknowledgment references the verified deadline version.
- No unsupported claims of tax/legal compliance, penalty avoidance, filing, challan payment or WhatsApp delivery. Agree numeric targets using client-approved representative deadlines before acceptance.

## Dependencies and launch constraints

- The client supplies email provider/templates/schedule, accountant versus client permissions/data separation, due-date source/review, time zone/holiday changes, acknowledgment semantics and official links (`PILOT_SPEC.md` §3).
- Due dates are entered by the accountant; the app does not invent dates. Deadlines may change and require re-review.
- WhatsApp reminders, client self-service/multi-tenant portal, automated filing, challan generation, tax advice and penalty guarantees are excluded/later.

## Non-functional baseline

Use HTTPS, server-side secrets, secure sessions, firm/client-scoped authorization, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable calendar screens. Baseline workload is one firm/operator and operator-managed client profiles, not a multi-tenant portal. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. TC-01 through TC-05 and TC-07 are unresolved build/acceptance blockers; TC-08 is a commercial gate. TC-06 records the resolved decision to keep email only at ₹26,500, deferring WhatsApp and client self-service.
