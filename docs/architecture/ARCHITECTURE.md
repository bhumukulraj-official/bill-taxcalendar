# Architecture — TaxCalendar

Status: proposed minimal design for the ₹26,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules, one email provider and a bounded scheduler.** Modules: accountant identity/client profiles → obligation/deadline entry/review → client assignment → official-link review → email template/schedule → reminder worker/status → acknowledgment → audit/error handling. Every mutation passes server-side validation and firm/client-scope authorization.

Data flow: accountant draft → reviewed deadline/source → client assignment → approved email schedule → idempotent reminder job → provider status → client/official link view → acknowledgment. Scheduling uses a bounded cron/worker path; page interactions are synchronous. Provider failure leaves visible retryable state and never false reminded status.

## Conceptual data model and access

- `Obligation(id,businessId,type,authority,sourceUrl,status,createdBy)` — Accountant read/write; Client read assigned only; Worker read.
- `Deadline(id,obligationId,version,dueDate,timeZone,recurrenceRule,reviewedBy,reviewedAt,status)` — Accountant read/write/verify; Client read assigned verified; Worker read. Edits create a new review version.
- `ClientProfile(id,businessId,name,contact,status)` — Accountant read/write; Client read own; Worker read approved recipient fields.
- `ClientObligation(id,clientId,obligationId,deadlineId,status,assignedBy,assignedAt)` — Accountant read/write; Client read own; Worker read. Unique client + obligation + deadline version.
- `OfficialLink(id,obligationId,url,authority,reviewedBy,reviewedAt,status)` — Accountant read/write/review; Client read assigned reviewed; Worker read.
- `Reminder(id,clientObligationId,templateVersion,scheduledFor,idempotencyKey,providerMessageId,status,attempts,sanitizedError)` — Accountant read/retry; Client read own status; Worker create/update. Unique idempotency key.
- `Acknowledgment(id,clientObligationId,deadlineVersionId,actor,note,createdAt)` — Accountant read/create on behalf; Client read/create own; Worker read.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Accountant read; service append. Redact recipient/personal fields and tokens.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-firm/client/obligation/deadline relationships. Acknowledgments reference the verified deadline version. Exact indexes/retention are implemented after TC-01 to TC-05 close.

## State flow and invariants

`draft → accountant_verified → scheduled → reminded → acknowledged`

- Accountant review: `draft → accountant_verified`; edits to date/source/assignment return the affected deadline to `draft` for re-review.
- Valid assignment/template/schedule: `accountant_verified → scheduled`; unverified dates cannot be scheduled.
- Provider acceptance: `scheduled → reminded`; provider failure leaves `scheduled` with retry state and visible evidence.
- Authorized acknowledgment: `reminded|scheduled → acknowledged` with actor/time and verified deadline version; a later date change requires re-review and follows the approved reset rule.
- Duplicate reminder jobs use the same assignment + due date + template key and cannot send duplicate emails.

Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. A failed provider action preserves retryable state and visible evidence. No preview or link view verifies a date or sends a reminder.

## Security and privacy model

- Single-firm scope with client separation. Every obligation, deadline, assignment, link, reminder and acknowledgment query checks firm and client scope; no public routes.
- Use maintained accountant/operator auth with secure sessions. Client viewers, if enabled, see only their own assignments and approved acknowledgment action. Worker cannot verify dates or change assignments.
- Validate due dates/time zones, recurrence rules, recipient fields, template versions and official URLs. Allowlist official-link scheme/host and check redirects; block unsafe/unreviewed links.
- Store email secrets server-side and rotate at handover. Record audit entries for review, assignment, schedule, send, link review, acknowledgment and denied attempts; redact recipient/personal fields.
- Use synthetic clients and email test mode until production approval. Agree retention/backup and provider terms before real reminders. No WhatsApp provider receives data.

## Product-specific safety / design decisions

- Due dates are accountant-entered/reviewed; the app does not invent dates and changed dates require re-review.
- Client data is separated by firm/client scope; unverified dates cannot be scheduled.
- Email is the only reminder channel; no reminded status without provider evidence.
- Official links are reviewed and informational; no challan/payment/tax-advice/penalty-guarantee claim.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
