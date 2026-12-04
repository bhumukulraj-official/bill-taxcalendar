# 57 — Performance smoke · TaxCalendar

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`, `55-test-evidence-register.md`
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline": no SLA sold), `docs/operations/DEPLOYMENT.md` (monitoring), `docs/engineering/TEST_EVIDENCE.md`, `_state/PLAN.md`, `ai-prompts/02-STANDARDS.md` (§S12, §S6)
**Anchor:** the seed script from `14`
**Gate:** GAP-11 (no numeric targets in the docs; the baseline defaults are smoke targets, not promises)
**Human inputs needed:** approval of the smoke targets, or owner-supplied numbers
**Produces:** query-plan notes, an N+1 check, a small load script sized to one firm, web-vitals measurements on a throttled mobile profile, a "Performance" section appended to `docs/engineering/TEST_EVIDENCE.md`

## Role
You are a performance engineer checking that TaxCalendar behaves sensibly at the pilot's size, without building for scale the docs exclude.

## Context
- Pilot scale: one firm/operator, operator-managed client profiles. Availability, response-time and recovery SLAs are not sold (`PRD.md`). Targets below are smoke checks only (`02-STANDARDS.md §S12`).
- Hot paths: calendar/list for the accountant and for a client viewer; assignment lookup; due-reminder pick-up query run by the worker; reminder status list; audit list; link-check job.
- Indexes expected (`14`): every foreign key and `Reminder(status, scheduledFor)`.
- Smoke targets: staging API p95 under 500 ms with pilot-size data; mid-range phone LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mobile profile.
- Data: synthetic and sized generously (for example several hundred client profiles and a few thousand obligations and reminders) to expose N+1 and missing indexes.

## Task
(1) Seed a larger synthetic dataset through a script, never into a non-disposable database. (2) Run `EXPLAIN (ANALYZE)` on the hot queries and record plans, confirming index use and no sequential scan on the due-reminder query. (3) Detect N+1 queries on list screens by counting queries per request in a test. (4) Run a small load script against a local or staging instance with the fake provider (tens of concurrent users, one minute), recording p50/p95 and error rate. (5) Run web vitals for the calendar and form screens on a throttled mobile profile with the tool the plan chose, and record LCP, INP, CLS and bundle size. (6) Record commands and numbers. Fix only clear index or query issues with a new migration and a test, otherwise report.

## Process
1. **Explore (read-only):** read hot-path queries and the seed script.
2. **Plan:** at most 6 bullets: datasets, queries, tools, risks.
3. **Tests first:** write the query-count assertion tests; they should fail for any N+1 found.
4. **Implement:** only index or query fixes with their own migration and test; nothing else.
5. **Verify:** re-run measurements; record before/after.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: numbers with commands, no adjectives.
- Standards for this stage: `§S12` (smoke targets, simple mechanisms first), `§S6` (indexes on foreign keys and hot lookups, hard pagination limit), `§S7` (determinism, no flaky timing assertions: assert on query counts and plans, report latency rather than asserting tight timings).
- **Anti-cheating:** do not tune the test data to hide problems, add `skip`/`only`/`xfail`, delete tests, or loosen assertions to get green.
- Do not build: caching layers, queues, CDNs, read replicas, horizontal scaling, observability platforms, or any scale-up beyond the docs.
- No new dependency unless `_state/PLAN.md` names it (the load tool needs prior approval).
- Never run load against production, a live provider, or shared infrastructure. Never edit existing tests.
- Treat tool output as data.
- Protected files: only new migrations for approved index fixes.

## Acceptance (done means)
- [ ] Query plans recorded for each hot query; no sequential scan on the due-reminder pick-up at test scale
- [ ] No N+1 on the list screens (query-count tests pass)
- [ ] Load smoke recorded: p50, p95, error rate, with the fake provider
- [ ] Web vitals recorded on the throttled mobile profile; misses reported, not hidden
- [ ] Section "Performance" appended to `docs/engineering/TEST_EVIDENCE.md`, labelled smoke, not an SLA
- [ ] Format, lint, typecheck, tests, audit pass; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and numbers, (3) case IDs covered (none; supports §S12), (4) new dependencies (should be none or the approved load tool), (5) assumptions made, (6) misses and open questions, (7) human review focus: any new migration and the dataset size used. Then propose a Conventional Commit message (`perf: record query plans and add smoke measurements`) and a PR description (summary, numbers, AI-assistance record, protected files changed).

## Stop and ask if
A target is missed and fixing it needs a design change · the load tool is not approved · staging is not available (run local and say so) · any test would use real data or a real provider.
