# Handover — TaxCalendar

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹26,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for reviewed dates, client assignment, email reminders, official links and acknowledgment |
| Live/staging application and scheduler | Not deployed | HTTPS URL, accountant/client access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Email provider and credentials | Not configured | Client-owned sender/templates, test/live evidence and rotated secrets |
| Operational transfer | Not performed | Commands, scheduler/worker, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named accountant/owner signatory and approval date |

## Product-specific artifacts to verify

- Accountant-entered and accountant-reviewed due dates with source/review, recurrence, time zone and holiday-change behavior.
- Operator-managed client profiles/assignments with data separation and role permissions.
- Scheduled email reminders with approved provider/template/version, delivery/failure status and idempotent retry.
- Reviewed official payment/filing links with allowlist/redirect/link-check policy; no filing/challan/payment action.
- Acknowledgment with actor/time/verified deadline version and reset-on-date-change behavior; cross-client access is denied.

## Open integration/compliance gates

- TC-01: email provider, sender identity, templates/versions and schedule — Client accountant + provider — **Open — blocker**.
- TC-02: accountant versus client permissions, client profiles and data separation — Client accountant/owner — **Open — blocker**.
- TC-03: due-date source/review, recurrence, time zone and holiday-change rule — Client accountant — **Open — blocker**.
- TC-04: official-link allowlist, review owner and redirect/link-check policy — Client accountant — **Open — blocker**.
- TC-05: acknowledgment semantics, who may acknowledge and reset-on-date-change rule — Client accountant — **Open — blocker**.
- TC-06: email only; WhatsApp and client self-service later — Studio lead + Client owner — **Resolved for this pilot**.
- TC-07: named acceptance signatory and representative client/deadline/email fixtures — Client owner — **Open — blocker**.
- TC-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, scheduler/worker configuration, redacted `.env.example`, migrations, due-date/template/link/acknowledgment rule versions, synthetic fixtures, email/link samples and known limitations. Invite the client to its own hosting and email provider rather than emailing passwords. Rotate temporary email/session secrets and remove developer access only after the client verifies dates, assignment, email, links, acknowledgment and restore. Confirm client/obligation/deadline/link/reminder/acknowledgment export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, provider test/live mode, client/deadline/reminder/acknowledgment IDs, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed TaxCalendar reviewed-deadline/email pilot for one firm/operator**. Do not call it built, filing-enabled or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed client/tax data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm email/permissions/due-date/official-link/acknowledgment rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
