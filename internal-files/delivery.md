# Delivery — TaxCalendar

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed TaxCalendar pilot for CA Firm / Startup

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F5 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, reminder/acknowledgment and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- Due dates are entered and reviewed by the accountant. The app does not invent dates; changed dates require re-review.
- Client data is separated by firm/client scope. Unverified dates cannot be scheduled.
- Email is the only reminder channel. No reminder is marked sent without provider evidence.
- Official links are reviewed and informational; they do not create or pay challans. No tax advice or penalty guarantee is made.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/bill-taxcalendar-req.json` — create, attach the brief, submit
- `quotes/bill-taxcalendar-quote.json` — create and send the quote from the line items above
- `projects/bill-taxcalendar-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
