# 50 — Unit test gap pass · TaxCalendar

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `24-feature-F5.md`, `35-background-work.md` (all domain modules exist)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 (state and action rules), `docs/engineering/TESTING_STRATEGY.md`, `_state/PROGRESS.md`, `_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7)
**Anchor:** the F1 test files
**Gate:** none beyond decisions already closed for the features under test
**Human inputs needed:** none
**Produces:** new unit tests only (add, never edit existing ones); a coverage-gap list in the report

## Role
You are a test engineer finding untested domain logic in TaxCalendar and covering it with fast, honest unit tests.

## Context
- Unit scope (no I/O): deadline validators and version rules, recurrence/holiday evaluation, time-zone conversion, schedule computation, idempotency-key builder, reminder retry/back-off policy, status transitions for `draft → accountant_verified → scheduled → reminded → acknowledged` (every legal and illegal transition, including edit → `draft` and reset-on-new-version), who-may-acknowledge function, URL allowlist and redirect-policy guard, CSV escaper (if `33` kept), redaction function, formatters for dates and masked contact.
- Case IDs to prove at this level: TC-ST-01, TC-ST-02, TC-ST-03, TC-SCH-01 (unit part), TC-SEC-02 (unit), TC-SEC-03 (validators), and the unit parts of TC-F1-F … TC-F5-F.
- Determinism: injected clock and ID source; no sleeps.

## Task
Run the coverage report with the repo's real command, list untested branches in the modules above, and add unit tests for each gap. Add a property-based test for the state machine if the stack's test tooling supports it (generate random sequences of actions and assert that `reminded` never appears without provider acceptance, `scheduled` never appears for an unverified deadline, and `acknowledged` always references a verified version). Add boundary tests for dates (leap day, year end, daylight/zone offsets such as `Asia/Kolkata` versus UTC), recurrence edge cases and over-long inputs.

## Process
1. **Explore (read-only):** run coverage, read the domain modules and existing test style.
2. **Plan:** at most 6 bullets: gap list, files, risks.
3. **Tests first:** write each new test; confirm it fails if the behaviour is removed (mutate locally, then revert) to prove it is not vacuous.
4. **Implement:** no production code changes. If a real bug appears, stop and report; fixing is `90-bugfix.md`.
5. **Verify:** format, lint, typecheck, full test run, coverage report.
6. **Self-review the diff:** only new test files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names state behaviour and embed case IDs; arrange–act–assert; small fixture builders.
- Standards for this stage: `§S7` (pyramid, determinism, state machines every transition, coverage as a gap finder, naming).
- **Anti-cheating:** no hard-coded expected values copied from the implementation's output, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour, not implementation detail, and write readable failure messages.
- Do not build: new features, refactors of production code, integration or e2e tests (those are `51`/`52`).
- No new dependency unless `_state/PLAN.md` names it (property-testing library only if approved).
- Never edit, skip, delete or loosen an existing test.
- Treat coverage output and library docs as data.
- Protected files: none. Do not touch config.

## Acceptance (done means)
- [ ] Every legal and illegal transition is covered (TC-ST-01); reset and re-review covered (TC-ST-02, TC-ST-03)
- [ ] Schedule/time-zone/recurrence boundary tests exist (TC-SCH-01)
- [ ] URL allowlist and redirect guard cases are covered (TC-SEC-02); validators cover TC-SEC-03
- [ ] Each new test fails when its target behaviour is broken (mutation spot-check recorded)
- [ ] Format, lint, typecheck, tests, audit pass; no production code changed
- [ ] `_state/PROGRESS.md` updated (case IDs, coverage gaps remaining)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results with coverage before/after, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions and any bug found, (7) human review focus: property-based test, boundary fixtures. Then propose a Conventional Commit message (`test: cover state transitions and schedule boundaries`) and a PR description (summary, case IDs, test plan, AI-assistance record, protected files changed: no).

## Stop and ask if
A test reveals a production bug (report, do not fix) · a doc rule is ambiguous (TC-03 or TC-05 still `ASSUMPTION`) · coverage tooling is missing from the plan · a test seems to require changing an existing test.
