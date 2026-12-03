# Cost — TaxCalendar

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹26,500
- Total in paise for payment APIs: 2650000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,300 | 530000 |
| Implement the approved pilot workflow | ₹14,575 | 1457500 |
| Acceptance tests and defect corrections | ₹3,975 | 397500 |
| Deployment instructions and handover | ₹2,650 | 265000 |
| **Total** | **₹26,500** | **2650000** |

## Payment schedule
- Advance, on accepted quote: ₹13,250 (1325000 paise)
- Final, on the agreed review gate: ₹13,250 (1325000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
WhatsApp reminders, client self-service/multi-tenant portal, automated filing, challan generation, tax advice and guaranteed absence of penalties. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| TC-01 email provider/sender identity/templates/schedule | Client accountant + provider | Open — blocker | M1; blocks reminders |
| TC-02 accountant/client permissions/profiles/data separation | Client accountant/owner | Open — blocker | M1; blocks assignments/acknowledgment |
| TC-03 due-date source/review/recurrence/time zone/holiday changes | Client accountant | Open — blocker | M1; blocks dates/reminders |
| TC-04 official-link allowlist/review owner/redirect/link-check | Client accountant | Open — blocker | M1; blocks official links |
| TC-05 acknowledgment semantics/who may acknowledge/reset rule | Client accountant | Open — blocker | M1; blocks acknowledgment |
| TC-07 acceptance signatory and client/deadline/email fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| TC-06 email only at ₹26,500; WhatsApp adapter and client self-service/multi-tenant portal are later | Studio lead + Client owner | Resolved for this pilot | Written in PRD/SCOPE/architecture |
| TC-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
