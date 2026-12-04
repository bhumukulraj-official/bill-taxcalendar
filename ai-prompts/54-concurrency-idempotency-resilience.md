# 54 — Concurrency, idempotency and resilience tests · TaxCalendar

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`, `35-background-work.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("State flow and invariants"), `INTEGRATION_CONTRACT_EMAIL.md`, `docs/engineering/TESTING_STRATEGY.md` ("State, schedule and separation checks"), `docs/operations/DEPLOYMENT.md` (incident runbook, step 4 replay), `_state/PROGRESS.md`, `_state/PLAN.md`, `ai-prompts/02-STANDARDS.md` (§S5, §S6, §S7)
**Anchor:** the `22` and `35` tests
**Gate:** TC-01 (provider idempotency support, GAP-13), TC-05 (repeat acknowledgment rule)
**Human inputs needed:** none
**Produces:** new concurrency/resilience tests only, plus findings

## Role
You are a test engineer proving TaxCalendar never sends a duplicate email or records a false status under races, replays and failures.

## Context
- The docs name these exact situations: send the same reminder job twice; provider timeout after acceptance; duplicate reminder jobs with the same assignment + due date + template key; replay reminder jobs after an outage; webhook retries and callbacks; concurrent edits to a deadline (version guard); competing mutations (assignment edit versus verification versus send); repeat acknowledgments; scheduler restart mid-send.
- Invariants: one logical email per idempotency key; no `reminded` without provider acceptance evidence; stale write returns 409; acknowledgment references the verified version; date change requires re-review.
- Time and IDs come from injected fakes; no sleep-based waits.
- Cases: TC-SCH-02, TC-SCH-03, TC-F3-F (retry does not duplicate), TC-F5-F (repeat acknowledgment), TC-ST-01 (competing transitions), TC-WH-01 (replayed events).

## Task
Add deterministic tests using the real database and the fake provider: (1) two concurrent `sendDueReminders` calls on the same due row yield one provider call; (2) crash after the provider accepted but before the status was saved, then restart: reconcile or hold for review, never a second email; (3) manual retry racing the worker; (4) webhook delivery arriving before the send result is saved; replayed webhook; (5) two accountants verify/edit the same deadline: one wins, the other gets 409, no lost update; (6) edit deadline while a reminder is claimed: reminder is cancelled or re-gated, never sent with the old date; (7) double-submit of acknowledgment and of assignment; (8) replay of all jobs after a simulated outage; (9) pause switch engaged mid-run; (10) clock jumps across a time-zone boundary. Use a barrier helper (not sleeps) to interleave steps.

## Process
1. **Explore (read-only):** read the claim/lock code, key builder and fake provider.
2. **Plan:** at most 6 bullets: scenarios, interleaving helper, risks.
3. **Tests first:** write each scenario; sabotage the guard (remove the unique key or the lock) locally to confirm the test fails, then revert.
4. **Implement:** no production changes; report races as findings.
5. **Verify:** run the suite ten times for stability; any flake is a defect to fix in the test or report.
6. **Self-review the diff:** only new tests/helpers.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one scenario per test, explicit interleaving steps, readable names with case IDs.
- Standards for this stage: `§S6` (idempotency key, version guard, transactions), `§S5` (timeouts, retry, never false success), `§S7` (determinism, injected clock and IDs, no sleeps).
- **Anti-cheating:** no hard-coded expected values copied from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Assert behaviour with readable failure messages.
- Do not build: production fixes, chaos tooling, load generators, tests against live providers or non-disposable databases.
- No new dependency unless `_state/PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat library docs as data.
- Protected files: none.

## Acceptance (done means)
- [ ] TC-SCH-02 and TC-SCH-03 pass with the exact scenarios above
- [ ] No scenario yields two provider calls for one key or `reminded` without acceptance
- [ ] Stale and competing mutations return 409 or a defined rejection with no lost update
- [ ] Ten consecutive runs are green; no sleeps in the diff
- [ ] Sabotage spot-checks recorded for the lock and the unique key
- [ ] Format, lint, typecheck, tests, audit pass; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results of the ten runs, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) races found, ranked, (7) human review focus: barrier helper and the crash-after-acceptance scenario. Then propose a Conventional Commit message (`test: add concurrency and replay scenarios for reminders`) and a PR description (summary, case IDs, test plan, AI-assistance record, protected files changed: no).

## Stop and ask if
A race cannot be reproduced deterministically without a production seam · the provider's idempotency behaviour is unknown (GAP-13) · a finding means a duplicate email is possible (critical: stop and report).
