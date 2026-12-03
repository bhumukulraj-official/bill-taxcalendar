# Deployment, integrations and operations — TaxCalendar

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, email provider, database or production URL exists yet. Runtime: one Next.js full-stack application with one email provider, a bounded reminder scheduler/worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private reminder/export storage if used.
- One approved email provider/sender identity with templates/versions and delivery/status access (TC-01). Client accountant/owner supplies accountant versus client permissions/client profiles/data separation (TC-02), due-date source/review/recurrence/time zone/holiday-change rule (TC-03), official-link allowlist/review owner/redirect/link-check policy (TC-04), acknowledgment semantics/who may acknowledge/reset-on-date-change (TC-05), representative client/deadline/email fixtures and acceptance signatory.
- The client pays email, hosting and related fees directly. No WhatsApp adapter, client self-service/multi-tenant portal, automated filing, challan or payment account is required.

## Provider-specific readiness

Close TC-01 to TC-05 before activation. Verify `../architecture/INTEGRATION_CONTRACT_EMAIL.md` in provider test mode: sender/template, schedule/time zone, delivery status and failure retry. Verify accountant review of every due date/official link and client data separation. An email or link-check failure must remain visible, and no filing/payment/acknowledgment success may be fabricated.

## Environment separation

Use separate synthetic development, staging and production firms, databases, email senders and client profiles. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and accountant/client sessions.
- `EMAIL_PROVIDER`, `EMAIL_API_BASE_URL`, `EMAIL_API_KEY`, `EMAIL_SENDER`, `EMAIL_TEMPLATE_VERSION`, `EMAIL_WEBHOOK_SECRET`, `EMAIL_MAX_ATTEMPTS` — approved email path.
- `REMINDER_SCHEDULE_CRON`, `REMINDER_TIME_ZONE`, `REMINDER_IDEMPOTENCY_RULE` — scheduler/duplicate control.
- `CLIENT_PROFILE_RULE`, `CLIENT_DATA_SEPARATION_RULE`, `ACCOUNTANT_REVIEW_REQUIRED=true` — roles/tenancy.
- `DUE_DATE_SOURCE_RULE`, `RECURRENCE_RULE`, `HOLIDAY_CHANGE_RULE`, `DUE_DATE_REVIEW_REQUIRED=true` — verified deadlines.
- `OFFICIAL_LINK_ALLOWLIST`, `OFFICIAL_LINK_REVIEW_OWNER`, `OFFICIAL_LINK_REDIRECT_POLICY`, `LINK_CHECK_SCHEDULE` — safe links.
- `ACKNOWLEDGMENT_RULE`, `ACKNOWLEDGMENT_RESET_ON_DATE_CHANGE`, `CLIENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — acknowledgment, retention and sanitized logging.

Never commit real client tax data, due dates, email recipient lists, provider keys or session secrets. Use synthetic clients/deadlines until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private reminder/export storage if used. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed reminder scheduler/worker with `npm run worker`. Configure the email test webhook with signature verification where supported. Run F1–F5 smoke and failure cases: unreviewed date, cross-client access, unsafe official link, failed email and unauthorized acknowledgment.
4. Verify accountant-entered/reviewed due dates and official links, client assignment/separation, scheduled email/status, and acknowledgment against the verified version. Replay reminder jobs and confirm no duplicate email; confirm a date change requires re-review and resets acknowledgment per rule.
5. Deploy production only after client approval. Record version, migration, due-date/template/link/acknowledgment versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client accountant/technical contact owns database backups, email account recovery and client/deadline retention. Proposed baseline until TC-07 closes: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Client/obligation/deadline/link/reminder/acknowledgment retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe scheduler lag, unreviewed-date scheduling attempts, email failures/old jobs, link-check failures, acknowledgment anomalies, database health and backup age. Alert through one client-approved channel without client tax/deadline payloads or secrets. Track email/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **Email outage/expired credential:** pause sends, preserve queued reminders, rotate/re-authorize and replay idempotently; verify no duplicate email and no false reminded status.
- **Incorrect due date/official link:** stop scheduling/publishing, preserve source/review/version evidence, obtain accountant correction and identify affected clients; require re-review and acknowledgment reset per rule.
- **Client/tax data exposure:** revoke affected sessions/exports/provider keys, stop public sharing, preserve sanitized evidence and notify the accountant/owner under the approved response process.
- **Bad deploy/migration:** stop scheduler/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
