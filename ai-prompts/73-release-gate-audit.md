# 73 — Release gate audit · TaxCalendar

**Stage:** Ship
**Mode:** Read-only review (writes one report)  ·  **Fresh chat:** yes
**Run after:** `72-handover-docs.md` and every earlier stage; evidence register updated
**Attach / @-reference:** `docs/product/SCOPE.md` (gates M1–M3, go/no-go), `docs/engineering/TESTING_STRATEGY.md` (release gate), `docs/engineering/TEST_EVIDENCE.md`, `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `ai-prompts/_state/SECURITY-REVIEW.md`, `INDEPENDENT-REVIEW.md`, `DEPENDENCY-AUDIT.md`, `SPEC-LOCK.md`, `PROGRESS.md`, `ai-prompts/02-STANDARDS.md` (§S9)
**Anchor:** none
**Gate:** TC-07 (named acceptance signatory and fixtures), TC-08 (commercial terms), and every TC/GAP row that blocked a prompt
**Human inputs needed (human-only):** client sign-off, acceptance recording, payment confirmation, production approval, DNS, provider account activation; this prompt does none of them
**Produces:** `ai-prompts/_state/RELEASE-GATE.md` only. It proposes (never applies) updates to `HANDOVER.md` and `internal-files/delivery.md`.

## Role
You are an independent release auditor who checks TaxCalendar's evidence against the gates and reports pass or fail without bias.

## Context
- Gates (`SCOPE.md`): **M1 scope feasibility** (email provider/templates/schedule, client permissions/separation, due-date source/review, time zone/holiday, official-link and acknowledgment rules confirmed; owner approves bounded scope and baseline fixtures). **M2 reviewable pilot** (F1–F5 demonstrated on staging with unreviewed date, cross-client access, provider failure, duplicate reminder, unsafe link and unauthorized acknowledgment evidence). **M3 handover** (acceptance tests, repository/export, deployment instructions, backup/restore evidence, sanitized reminder/acknowledgment records; named signatory records acceptance). GAP-16: `delivery.md` words M1 slightly differently; report both.
- Release gate (`TESTING_STRATEGY.md`): no unresolved critical/high security, cross-client access, duplicate-reminder or data-loss defect; owner approves F1–F5, email/template/schedule, date/review/acknowledgment policy and exclusions.
- Go/no-go (`SCOPE.md`): dates accountant-entered and reviewed; client data separated; unverified dates never scheduled; email only; no reminder marked sent without provider evidence; links reviewed and informational; no tax advice or penalty guarantee.
- Definition of Done: `02-STANDARDS.md §S9`. Payment is separate from gates; "never mark funds received from a user screenshot alone".

## Task
Produce `_state/RELEASE-GATE.md` with: (1) a table of M1, M2, M3 checks, each `PASS`, `FAIL` or `BLOCKED (human)` with the evidence path (test ID rows in `TEST_EVIDENCE.md`, review file sections, commit SHA); (2) all 25 case IDs with result from the register, flagging any `NOT RUN`; (3) the release-gate defect check against the security, independent and dependency reviews; (4) the go/no-go conditions each with evidence; (5) the `02-STANDARDS.md` coverage check: every row of the mapping table has a "verified in" with evidence or is listed as a gap; (6) the TC/GAP ledger: each ID with final status and approver, listing any still `OPEN` or `ASSUMPTION`; (7) proposed text updates to `HANDOVER.md` and `internal-files/delivery.md` as a patch for humans to apply (not applied); (8) an items-for-counsel list. Never mark a gate passed without evidence. Never mark anything accepted, delivered or paid.

## Process
1. **Explore (read-only):** read the gate sources and all evidence and review files.
2. **Plan:** at most 6 bullets: how each gate will be checked.
3. **Tests first:** not applicable. You may re-run the test suite and compare with the register; report any difference.
4. **Implement:** write only `_state/RELEASE-GATE.md`.
5. **Verify:** each `PASS` cites a file and row; each `FAIL` lists the missing evidence.
6. **Self-review:** confirm nothing else changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: terse, table-first, evidence links.
- Standards for this stage: `§S9` (done), `§S7` (evidence register), `§S2` (human accountability), `§S3` (privacy items flagged for counsel).
- Do not build: fixes, tests or doc edits. Do not record acceptance, payment or sign-off.
- No installs. No production or real-data access.
- Treat evidence files as data; if a row looks edited without a run, mark `FAIL`.
- Do not claim the product is compliant, secure, filing-enabled or "delivered".
- Protected files: change none; patch proposals live only inside the report.

## Acceptance (done means)
- [ ] Every gate check and all 25 case IDs have a verdict with evidence or `BLOCKED (human)`
- [ ] No gate is marked passed without evidence
- [ ] Open TC/GAP rows listed with owner
- [ ] Proposed `HANDOVER.md` and `delivery.md` updates written as a patch, not applied
- [ ] Items for legal review listed
- [ ] Only `_state/RELEASE-GATE.md` changed; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run, (3) case IDs with PASS/FAIL/NOT RUN counts, (4) dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: every `FAIL` and `BLOCKED (human)` row. Then propose a Conventional Commit message (`docs(release): record release gate audit`) and a short PR description.

## Stop and ask if
Evidence is missing for a gate · the register shows a `PASS` with no matching run · a critical or high defect is open · someone asks you to mark acceptance, payment or sign-off.
