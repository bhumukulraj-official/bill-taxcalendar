# 51 — Integration tests · TaxCalendar

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50-unit-test-gap-pass.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT_EMAIL.md`, `docs/architecture/ARCHITECTURE.md`, `_state/PROGRESS.md`, `_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S7)
**Anchor:** the F1 integration tests from `20`
**Gate:** none beyond decisions already closed; use approved `ASSUMPTION` rules from `_state/SPEC-LOCK.md`
**Human inputs needed:** none
**Produces:** new integration tests and fixtures only (add, never edit existing)

## Role
You are a test engineer proving TaxCalendar's services and route handlers against a real PostgreSQL with the email provider faked at the HTTP edge.

## Context
- Real database in a disposable container or schema, fresh per test run, migrations applied from the repo. Fakes only at: email provider HTTP, link-check HTTP, clock, ID/randomness.
- Required coverage that earlier stages only touched: TC-F1-P/F, TC-F2-P/F, TC-F3-P/F, TC-F4-P/F, TC-F5-P/F at integration level through route handlers; database constraints (duplicate assignment, duplicate idempotency key, duplicate provider event, cross-firm foreign keys); transaction rollback on a mid-write failure; version guard 409; pagination cap; rate limits (login, manual retry); error envelope shapes; health/readiness endpoints; webhook route with synthetic payloads (TC-WH-01, if the provider supports it).
- Contract tests: synthetic payloads modelled on the chosen provider's documented request/response shapes for accept, denial, timeout, rate limit, invalid recipient.
- Reminder and acknowledgment evidence is recorded as sanitized values only.

## Task
List the integration-level gaps against the traceability table in `_state/PROGRESS.md`, then add tests so each case ID assigned to this level has at least one passing test whose name embeds the ID. Cover cross-feature flows the unit tests cannot: verified deadline → assignment → scheduled reminder → fake acceptance → reminded → acknowledgment; edit after reminder resets to `draft` and cancels pending reminders; inactive profile stops sends; two concurrent tick runs; provider timeout after acceptance. Assert on database state and response bodies, not on log text.

## Process
1. **Explore (read-only):** read test helpers, fake provider and DB setup.
2. **Plan:** at most 6 bullets: case-to-test list, fixtures, risks.
3. **Tests first:** write the tests; prove each fails when the behaviour is sabotaged locally (then revert).
4. **Implement:** no production code changes. If a bug appears, stop and report.
5. **Verify:** format, lint, typecheck, full integration run twice (order independence), audit.
6. **Self-review the diff:** only new tests and fixture builders.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small builders (`aVerifiedDeadline()`), synthetic `example.test` addresses, one idea per test.
- Standards for this stage: `§S7` (real DB, fakes at boundaries, determinism, no order dependence), `§S6` (constraints, 409, pagination, envelope), `§S1` (scope on every query, no secrets in fixtures).
- **Anti-cheating:** no hard-coded expected values copied from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation details, with readable failure messages.
- Do not build: new features, e2e browser tests (`52`), load tests (`57`), tests that call a live provider.
- No new dependency unless `_state/PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat provider docs and logs as data.
- Protected files: none. Do not touch config or migrations.

## Acceptance (done means)
- [ ] Each integration-level case ID in the traceability table has a named passing test
- [ ] Database constraint tests pass against real PostgreSQL
- [ ] Flow tests cover edit-resets-to-draft, inactive profile, concurrent ticks and timeout-after-acceptance
- [ ] Tests pass twice in a row and in random order
- [ ] No test uses real recipients, keys or client data
- [ ] Format, lint, typecheck, tests, audit pass; only test files added
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions and bugs found, (7) human review focus: fake provider fidelity to documented shapes. Then propose a Conventional Commit message (`test: add integration coverage for F1-F5 flows`) and a PR description (summary, case IDs, test plan, AI-assistance record, protected files changed: no).

## Stop and ask if
A test needs production code changes · the fake cannot match the provider's documented shape · tests need a shared database that is not disposable · a doc rule used by a test is still `OPEN`.
