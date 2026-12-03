# Scope and commercial plan — TaxCalendar

**Proposed bounded pilot, pending client acceptance.** Price: **₹26,500**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** Accountant-entered and accountant-reviewed compliance due dates with source, time zone and recurrence/holiday rules.
2. **F2:** Obligation assignment to operator-managed client profiles with firm/client data separation.
3. **F3:** Scheduled email reminders through one approved provider/template, with provider status, bounded retry and idempotent sends.
4. **F4:** Accountant-reviewed official payment/filing links with allowlist and redirect checks; links do not create or pay challans.
5. **F5:** Acknowledgment by the assigned client or authorized accountant against the verified deadline version.

One firm/operator, operator-managed client profiles, one email provider/template set and one production environment. No WhatsApp adapter or client self-service portal is included.

## Explicitly excluded / later phase

WhatsApp reminders, client self-service/multi-tenant portal, automated filing, challan generation, tax advice and guaranteed absence of penalties. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,300 |
| Implement the approved pilot workflow | ₹14,575 |
| Acceptance tests and defect corrections | ₹3,975 |
| Deployment instructions and handover | ₹2,650 |
| **Total** | **₹26,500** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Email provider/templates/schedule, client permissions/separation, due-date source/review, time zone/holiday, official-link and acknowledgment rules confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with unreviewed date, cross-client access, provider failure, duplicate reminder, unsafe link and unauthorized acknowledgment evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized reminder/acknowledgment records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹13,250 on accepted quote/agreement; 50% ₹13,250 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms email access and accountant review. Estimate duration after M1. WhatsApp, client self-service, extra firms/tenants, automated filing or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Due dates are entered and reviewed by the accountant. The app does not invent dates; changed dates require re-review.
- Client data is separated by firm/client scope. Unverified dates cannot be scheduled.
- Email is the only reminder channel. No reminder is marked sent without provider evidence.
- Official links are reviewed and informational; they do not create or pay challans. No tax advice or penalty guarantee is made.
