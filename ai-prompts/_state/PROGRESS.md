# Progress ledger · TaxCalendar

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `SKIPPED (reason)`, `BLOCKED (gate ID)`. Case statuses: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run (see `docs/engineering/TEST_EVIDENCE.md`). `_state/` means `ai-prompts/_state/`.

## Prompts

| Prompt | Status | Commit / PR | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | NOT STARTED |  |  |
| 11-plan | NOT STARTED |  |  |
| 12-scaffold | NOT STARTED |  |  |
| 13-ci-guardrails | NOT STARTED |  |  |
| 14-data-model | NOT STARTED |  |  |
| 15-auth-permissions | NOT STARTED |  |  |
| 16-cross-cutting-foundations | NOT STARTED |  |  |
| 20-feature-F1 | NOT STARTED |  |  |
| 21-feature-F2 | NOT STARTED |  |  |
| 22-feature-F3 | NOT STARTED |  |  |
| 23-feature-F4 | NOT STARTED |  |  |
| 24-feature-F5 | NOT STARTED |  |  |
| 30-integration-email | NOT STARTED |  |  |
| 33-files-and-storage (exports; skip if GAP-04 says none) | NOT STARTED |  |  |
| 35-background-work | NOT STARTED |  |  |
| 38-ui-states-and-a11y | NOT STARTED |  |  |
| 39-privacy-consent-retention | NOT STARTED |  |  |
| 50-unit-test-gap-pass | NOT STARTED |  |  |
| 51-integration-tests | NOT STARTED |  |  |
| 52-e2e-acceptance | NOT STARTED |  |  |
| 53-negative-security-privacy-tests | NOT STARTED |  |  |
| 54-concurrency-idempotency-resilience | NOT STARTED |  |  |
| 55-test-evidence-register | NOT STARTED |  |  |
| 56-accessibility-and-responsive-checks | NOT STARTED |  |  |
| 57-performance-smoke | NOT STARTED |  |  |
| 60-self-review-and-human-pass | NOT STARTED |  |  |
| 61-security-review | NOT STARTED |  |  |
| 62-independent-review | NOT STARTED |  |  |
| 63-supply-chain-and-license-audit | NOT STARTED |  |  |
| 70-deployment-staging | NOT STARTED |  |  |
| 71-backup-restore-runbook | NOT STARTED |  |  |
| 72-handover-docs | NOT STARTED |  |  |
| 73-release-gate-audit | NOT STARTED |  |  |
| 90-bugfix | NOT STARTED |  |  |
| 91-change-request | NOT STARTED |  |  |
| 92-resume-context | NOT STARTED |  |  |
| 93-dependency-update | NOT STARTED |  |  |

## Acceptance cases

TC-F1…F5 come from `docs/engineering/TESTING_STRATEGY.md`. All other IDs are derived by this suite from that document and the email contract (see `00-PLAYBOOK.md` §3).

| Case ID | Owning prompt | Lowest level | Also proved in | Status |
|---|---|---|---|---|
| TC-F1-P | 20 | unit + integration | 51, 52 | NOT RUN |
| TC-F1-F | 20 | unit + integration | 51, 52, 53 | NOT RUN |
| TC-F2-P | 21 | integration | 51, 52 | NOT RUN |
| TC-F2-F | 21 | integration | 51, 53 | NOT RUN |
| TC-F3-P | 22 | integration | 30, 51, 52 | NOT RUN |
| TC-F3-F | 22 | integration | 30, 35, 51, 52, 54 | NOT RUN |
| TC-F4-P | 23 | integration | 51, 52 | NOT RUN |
| TC-F4-F | 23 | unit + integration | 51, 53 | NOT RUN |
| TC-F5-P | 24 | integration | 51, 52 | NOT RUN |
| TC-F5-F | 24 | integration | 51, 53, 54 | NOT RUN |
| TC-ST-01 | 20, 22, 24 | unit (property-based) | 50, 54 | NOT RUN |
| TC-ST-02 | 20, 21 | integration | 50, 52 | NOT RUN |
| TC-ST-03 | 24 | integration | 50 | NOT RUN |
| TC-SCH-01 | 22 | unit | 35, 50, 52 | NOT RUN |
| TC-SCH-02 | 22 | integration | 35, 54 | NOT RUN |
| TC-SCH-03 | 54 | integration | 30, 35 | NOT RUN |
| TC-SEP-01 | 15 | integration | 21, 24, 52, 53 | NOT RUN |
| TC-SEC-01 | 16 | unit + integration | 33, 39, 53 | NOT RUN |
| TC-SEC-02 | 23 | unit | 50, 53 | NOT RUN |
| TC-SEC-03 | 16 | unit | 20-24, 33, 53 | NOT RUN |
| TC-WH-01 | 30 | integration/contract | 53, 54 | NOT RUN |
| TC-AUD-01 | 16 | integration | 20-24, 53 | NOT RUN |
| TC-OPS-01 | 70 | staging | 55 | NOT RUN |
| TC-OPS-02 | 71 | staging | 55 | NOT RUN |
| TC-OPS-03 | 70 | staging | 55, 73 | NOT RUN |

## Open decisions (mirror of `_state/SPEC-LOCK.md`)

| ID | Status | Approved by | Date |
|---|---|---|---|
| TC-01 | OPEN |  |  |
| TC-02 | OPEN |  |  |
| TC-03 | OPEN |  |  |
| TC-04 | OPEN |  |  |
| TC-05 | OPEN |  |  |
| TC-06 (resolved: email only) | OPEN |  |  |
| TC-07 | OPEN |  |  |
| TC-08 | OPEN |  |  |
| GAP-01 | OPEN |  |  |
| GAP-02 | OPEN |  |  |
| GAP-03 | OPEN |  |  |
| GAP-04 | OPEN |  |  |
| GAP-05 | OPEN |  |  |
| GAP-06 | OPEN |  |  |
| GAP-07 | OPEN |  |  |
| GAP-08 | OPEN |  |  |
| GAP-09 | OPEN |  |  |
| GAP-10 | OPEN |  |  |
| GAP-11 | OPEN |  |  |
| GAP-12 | OPEN |  |  |
| GAP-13 | OPEN |  |  |
| GAP-14 | OPEN |  |  |
| GAP-15 | OPEN |  |  |
| GAP-16 | OPEN |  |  |

## Decisions and deviations

(empty: add one line per approved deviation, with date, reason and ADR file if any)
