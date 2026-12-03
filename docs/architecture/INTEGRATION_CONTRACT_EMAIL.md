# Integration contract — Email reminders (TaxCalendar)

Status: **proposed; email provider, sender identity, templates and delivery webhook not yet confirmed**. Owner: Client accountant + Studio lead. Close TC-01 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved email provider; outbound compliance-deadline reminder to the assigned client recipient and inbound delivery/failure status where supported. No WhatsApp, filing, challan or payment call. |
| Sandbox vs live | Provider sandbox/test sender and synthetic client recipients first; live only after sender/domain, templates and client approval. |
| Credentials / scopes | Server-side API key/SMTP secret reference with minimum send scope; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider message ID and persist before acknowledging. |
| Idempotency | Unique assignment + verified due-date version + template version key; retry/callback cannot send a duplicate reminder. |
| Failure / timeout | Provider denial, invalid recipient, timeout or rate limit leaves `scheduled` with visible retry state and no false `reminded` status. |
| Retry | Bounded backoff for transient failures; permanent failures stop for accountant review. Manual retry reuses the same key. |
| Consent / content | Send only to the assigned, approved recipient using an approved template and accountant-verified date/link. The app never invents dates or claims filing/payment completion. |
| Data limits | Message contains only the assigned obligation, reviewed due date and official reviewed link; logs exclude recipient lists, provider secrets and other clients' data. |
