# Architecture Decision Records — TaxCalendar

These records cover the ₹26,500 bounded pilot for one accountant/operator, operator-managed client profiles and email reminders.

## ADR-001 — Next.js full-stack application with one email provider

- **Status:** Accepted
- **Context:** The original concept allowed email or WhatsApp and implied client separation. WhatsApp template approval plus multi-client separation exceeds the lower-band price. The core job is reviewed due dates and reliable reminders.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and one email-provider integration. Keep client profiles operator-managed. Do not add a WhatsApp adapter or a client self-service/multi-tenant portal.
- **Consequences:** The pilot has one provider contract and a clear operator boundary. The client must close email provider/template and permission decisions. WhatsApp, client self-service or additional firms require a new ADR and scope/price review.

## ADR-002 — PostgreSQL for obligations, deadlines, assignments and reminders

- **Status:** Accepted
- **Context:** Due dates must be accountant-reviewed, client data must be separated, and reminder jobs can repeat. Acknowledgment must reference the verified deadline version.
- **Decision:** Use PostgreSQL for `Obligation`, `Deadline`, `ClientProfile`, `ClientObligation`, `OfficialLink`, `Reminder`, `Acknowledgment`, `ProviderEvent`, `ExportBatch` and `AuditEntry`. Enforce firm/client scope, unique assignment keys and a unique reminder idempotency key (assignment + due date + template version). Store source/review metadata and deadline versions.
- **Consequences:** Client separation and reminder/acknowledgment evidence are reproducible. The client must approve retention, time zone and review rules. Exact indexes/retention are set after TC-01 to TC-05 close.

## ADR-003 — Accountant/operator and client-viewer authorization

- **Status:** Accepted
- **Context:** Accountants manage dates and assignments; clients may view/acknowledge only their own obligations. There is no public calendar or client self-service portal.
- **Decision:** Use maintained accountant/operator authentication with secure sessions and firm-scoped authorization. Client viewers, if enabled, receive a scoped authenticated view limited to their own assignments and approved acknowledgment action. Worker may send approved reminders but cannot verify dates or change assignments. Every query checks firm and client scope.
- **Consequences:** No public signup or multi-tenant portal is built. The client must own user provisioning/offboarding and the acknowledgment rule. A self-service portal or multi-firm tenancy needs a new ADR and price.

## ADR-004 — Scheduled, idempotent email reminders and reviewed links

- **Status:** Accepted
- **Context:** Email providers can time out after acceptance, and due dates can change. The app must not send duplicate reminders or imply tax/legal verification.
- **Decision:** Use a bounded scheduled worker/cron path with a PostgreSQL-backed reminder table, idempotency key of assignment + due date + template version, and bounded retry/status. Only accountant-verified dates can be scheduled. Store official links only after accountant review with an allowlisted scheme/host and redirect checks. Record acknowledgments against the verified deadline version; date changes require re-review and follow the approved reset rule.
- **Consequences:** Provider outages leave visible retryable reminders rather than false success. The operator reviews permanent failures and changed deadlines. WhatsApp, automated filing or tax advice requires new scope, provider approval and professional review.
