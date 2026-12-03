# Testing and acceptance — TaxCalendar

Status: **cases defined; execution not yet recorded**. Use approved synthetic client profiles, accountant-reviewed dates and an email provider sandbox/test recipient. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| TC-F1-P / TC-F1-F | Maintain reviewed due dates | **Pass:** the accountant saves a valid obligation/deadline with source and verifies it; only verified dates become schedulable. | **Fail:** invalid date/time zone/source or non-accountant verification is rejected; edits return the deadline to draft; client/worker cannot create/verify; cross-firm access is denied. |
| TC-F2-P / TC-F2-F | Assign client obligations | **Pass:** the operator assigns a verified obligation to an approved client profile and the client sees only that assignment. | **Fail:** cross-firm/duplicate assignment is rejected without changing existing data; client cannot assign or view another client; worker cannot change assignments. |
| TC-F3-P / TC-F3-F | Schedule email reminders | **Pass:** a verified assignment and approved template schedule one email; provider acceptance stores message ID/status and moves to reminded. | **Fail:** unverified date, invalid recipient, provider denial/timeout/rate limit leaves visible retry state and no false reminded status; retry does not duplicate; worker cannot change template/assignment. |
| TC-F4-P / TC-F4-F | Reviewed official links | **Pass:** an allowlisted, accountant-reviewed official URL renders with the assigned obligation and review metadata. | **Fail:** unsafe/unreviewed URL or failed redirect check is blocked/warned and not presented as reviewed; client/worker cannot add/review links; no challan/payment action occurs. |
| TC-F5-P / TC-F5-F | Record acknowledgment | **Pass:** the assigned client or authorized accountant acknowledges the current verified deadline version; actor/time/status persist. | **Fail:** another client/worker/anonymous acknowledgment is denied; failed save does not mark acknowledged; repeat/date-change behavior follows the approved rule. |

## State, schedule and separation checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including re-review after date edit, provider failure, acknowledgment and reset-on-date-change.
- Test time zone, recurrence and holiday-change fixtures; an unverified or changed date cannot trigger a reminder.
- Send the same reminder job twice and simulate provider timeout after acceptance; confirm one logical email and consistent status.
- Verify client A cannot read/acknowledge client B obligations, links, reminders or exports; worker cannot verify dates or change assignments.

## Security and operational checks

- Email provider secrets and client personal fields are absent from logs/exports; official URL allowlist and redirect checks are exercised.
- Input limits cover long notes, invalid dates/URLs and HTML/script; spreadsheet/export fields are escaped where applicable.
- Staging smoke, backup restore and one representative client/deadline/reminder/acknowledgment verification are recorded before M3. Email sandbox versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, cross-client access, duplicate-reminder or data-loss defect is accepted. The accountant/client owner approves F1–F5, email/template/schedule, date/review/acknowledgment policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Review evidence | Obligation/deadline version, source/review actor and client assignment |
| Reminder evidence | Template/version, schedule, sanitized provider status and retry/idempotency result |
| Acknowledgment/handover | Actor/time/deadline version, accepted limitations, retention owner and client signatory |
