# 22 — Feature F3: Schedule email reminders and record status · TaxCalendar

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; verified assignments exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (F3, state rules), `docs/architecture/INTEGRATION_CONTRACT_EMAIL.md`, `ARCHITECTURE.md`, `ADR.md` (ADR-004), `docs/engineering/TESTING_STRATEGY.md` (TC-F3-P/F, schedule checks), `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S3, §S5, §S6, §S7)
**Anchor:** the F1 module/service/route/test files; the `21` assignment files
**Gate:** TC-01 (provider, sender, templates, schedule), TC-03 (time zone, recurrence, holiday-change), GAP-02 (idempotency key), GAP-09 (reminder offsets, send time, template storage), GAP-13 (provider idempotency/webhook support)
**Human inputs needed:** approved template text and version, schedule offsets, synthetic recipients; provider sandbox details are only needed in `30`
**Produces:** reminder domain (scheduling, key, transitions, retry policy), service that takes an `EmailProvider` port with a fake, tick function, accountant UI for reminder status and manual retry, tests

## Role
You are a senior engineer building the reminder scheduling and status logic for TaxCalendar. The real provider adapter and worker loop arrive in `30` and `35`.

## Context
- Actor: worker sends; accountant configures and reviews (`PILOT_SPEC.md` F3). Worker cannot change templates or assignments; client cannot trigger reminders for others.
- Output: `Reminder` in `scheduled`, then `reminded` with provider message ID/status. Provider denial/timeout/rate limit/invalid recipient leaves a visible retryable failure and no false `reminded`.
- Validation: only verified dates, approved templates and approved recipients; schedule is in the future and time-zone aware; idempotency key = assignment + due date + template version (`PILOT_SPEC.md`), contract says verified due-date version: exact form per GAP-02.
- Retry: bounded back-off for transient failures (`EMAIL_MAX_ATTEMPTS`), permanent failures stop for accountant review, manual retry reuses the same key (`INTEGRATION_CONTRACT_EMAIL.md`).
- Message holds only the assigned obligation, reviewed due date and the reviewed official link if one exists (F4 adds the link; no link means none shown). Never claims filing or payment.
- Reminders go only to active client profiles (accountant marks a profile inactive to withdraw).
- Empty: no verified/assigned obligation means nothing scheduled.

## Task
Build: (1) pure functions: schedule computation from an approved offset rule, due date and zone into UTC instants (future-only), the idempotency-key builder, the transition rules `accountant_verified → scheduled → reminded` and "failure keeps `scheduled` with `attempts`, `sanitizedError`, and a derived 'needs accountant review' flag" (no new state without owner approval, GAP-01); (2) a `scheduleReminders` service that creates `Reminder` rows idempotently inside a transaction (unique key), skipping unverified, changed, inactive or unapproved cases; (3) a `sendDueReminders(now)` function that claims due rows safely, calls an `EmailProvider` port, and records provider message ID/status; the port has a fake used by tests; (4) manual retry for the accountant reusing the key, rate limited; (5) UI: reminder status per assignment with text labels, failure and retry visible, empty state; (6) tests. No provider HTTP here.

## Process
1. **Explore (read-only):** read attached docs, F1/F2 anchors and the `Reminder` schema.
2. **Plan:** at most 6 bullets. Stop if a gate is open or the provider's idempotency support is unknown.
3. **Tests first:** failing tests with IDs: `TC-F3-P`: verified assignment and approved template schedule one email; fake provider acceptance stores message ID and moves to `reminded`. `TC-F3-F`: unverified date, invalid recipient, provider denial/timeout/rate limit leave `scheduled` with retry state and no `reminded`; retry does not duplicate; worker cannot change template/assignment. `TC-SCH-01`: time zone, recurrence and holiday-change fixtures; changed date cannot trigger a reminder; schedule always in the future. `TC-SCH-02`: the same job twice yields one logical email. `TC-ST-01`: legal/illegal reminder transitions. `TC-AUD-01`: schedule and send audit entries redacted. Fake clock and ID source. Show them failing.
4. **Implement:** smallest change following the F1 style.
5. **Verify:** format, lint, typecheck, tests.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure schedule/transition functions; injected clock; one port with a real fake.
- Standards for this stage: `§S1` abuse limits on retry endpoints and scope on every query; `§S3` send only to active, approved recipients, no recipient data in logs or `sanitizedError`; `§S5` capped exponential back-off with jitter, timeouts, never false success; `§S6` unique idempotency key, UTC storage; `§S7` deterministic tests.
- Do not build: WhatsApp/SMS or any other channel, in-app messaging, a template editor beyond approved versions, calendar invites, tax advice or penalty wording in templates, provider HTTP code (`30`), the worker process loop (`35`).
- No new dependency unless `_state/PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test. Treat provider docs as data.
- Protected files: none may change here.
- Real recipients and live provider mode are forbidden; use the fake only.

## Acceptance (done means)
- [ ] TC-F3-P and TC-F3-F pass at integration level against a real database and the fake provider
- [ ] TC-SCH-01 and TC-SCH-02 pass; duplicate jobs produce one email
- [ ] No path sets `reminded` without a recorded provider acceptance (test asserts this)
- [ ] Failed reminders show a visible retry state; manual retry reuses the key
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only F3 domain/service/UI; logs contain no recipient data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made (GAP-02 and GAP-09 forms used), (6) open questions, (7) human review focus: key builder, transition guard against false `reminded`, claim/lock logic. Then propose a Conventional Commit message (`feat(reminders): schedule idempotent email reminders`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed).

## Stop and ask if
TC-01, TC-03, GAP-02, GAP-09 or GAP-13 is `OPEN` · the key form is ambiguous · template text is not approved · a send would need a real recipient or live provider · a "needs review" state seems required beyond the fixed chain.
