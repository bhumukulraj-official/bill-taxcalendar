# 00 — Playbook (for the human) · TaxCalendar

This folder is a self-contained suite of build prompts. Everything it needs is inside this repo: `docs/`, `internal-files/` and `ai-prompts/`. In this suite `_state/` means `ai-prompts/_state/`. Hand the repo to any coding agent that has file access and a shell, and run the prompts below in order, one per chat.

## 1. Product, stack, gates
- **Product:** TaxCalendar, a bounded pilot (₹26,500, tax treatment unconfirmed) for one CA firm/operator. The accountant enters and verifies GST/TDS/ROC due dates, assigns them to operator-managed client profiles, the system sends scheduled email reminders and shows reviewed official links, and acknowledgment is recorded against the verified deadline version. No WhatsApp, no client self-service portal, no filing, no challans, no tax advice.
- **Stack (ADR-001…004):** Next.js full-stack · PostgreSQL · bounded worker/cron on a PostgreSQL reminder table · one email provider (open: TC-01). Language, auth library, test runners, host and CI host are decided in `11`.
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (rules and provider confirmed, baseline fixtures approved) · M2 reviewable pilot (F1–F5 on staging with the named failure evidence) · M3 handover (acceptance tests, repo/export, deploy instructions, backup/restore evidence, named signatory accepts). Payments are separate from gates.

## 2. Run order
Numeric order, with **one exception: `16` runs before any `20`+ prompt** (it already comes before them numerically; do not start a feature without it). Use one chat per prompt. Commit after each green stage. Utilities `90`–`93` run when needed.

| # | Prompt | Mode | Fresh chat | Attach | Expected artifact | Checkpoint for the human |
|---|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan | yes | docs, `01`, `02` | `_state/SPEC-LOCK.md` | Answer the ≤7 owner questions; approve each `ASSUMPTION` row |
| 11 | plan | Plan | no | docs, SPEC-LOCK | `_state/PLAN.md` | Approve stack and dependency list before `12` |
| 12 | scaffold | Plan→Agent | no | PLAN | skeleton, `AGENTS.md`, first commit | Review lockfile, scripts, `.cursorignore` |
| 13 | ci-guardrails | Plan→Agent | no | PLAN | CI, `scripts/ci/`, CODEOWNERS, PR template | Apply branch protection yourself |
| 14 | data-model | Plan→Agent | no | ARCHITECTURE, ADR | schema, migrations, seed | Review constraints and status placement |
| 15 | auth-permissions | Plan→Agent | no | ADR-003 | auth, authorize, denial tests | Review the role × action matrix |
| 16 | cross-cutting-foundations | Plan→Agent | no | ARCHITECTURE | logger, envelope, health, helpers | Review redaction list |
| 20 | feature-F1 | Plan→Agent | yes | PILOT_SPEC F1 | F1 slice = **golden example** | Read every file; later prompts imitate it |
| 21 | feature-F2 | Plan→Agent | yes | F2 | assignments | Check scoping and masking |
| 22 | feature-F3 | Plan→Agent | yes | F3, email contract | reminder logic with fake provider | Review key builder and no-false-`reminded` guard |
| 23 | feature-F4 | Plan→Agent | yes | F4 | links, SSRF-safe checker | Review allowlist and redirect checker |
| 24 | feature-F5 | Plan→Agent | yes | F5 | acknowledgment | Review who-may-acknowledge and reset rule |
| 30 | integration-email | Plan→Agent | yes | email contract | real adapter, webhook | Supply sandbox key via env only |
| 33 | files-and-storage (exports) | Plan→Agent | no | ADR-002 | export or "skipped by SPEC-LOCK" | Decide GAP-04 first |
| 35 | background-work | Plan→Agent | yes | ADR-004 | `npm run worker`, safe claiming | Approve cron/offset rules |
| 38 | ui-states-and-a11y | Plan→Agent | no | PRD baseline | consistent states | Approve wording and disclaimers |
| 39 | privacy-consent-retention | Plan→Agent | no | email contract, DEPLOYMENT | approval record, withdrawal, retention job | Counsel reviews notice text |
| 50 | unit-test-gap-pass | Agent | no | PROGRESS | new unit tests | Read property test |
| 51 | integration-tests | Agent | no | PROGRESS | new integration tests | Check fake provider fidelity |
| 52 | e2e-acceptance | Agent | no | PRD journey | 4 journeys J1–J4 | Watch J4 isolation |
| 53 | negative-security-privacy-tests | Agent | **yes** | docs only first | security tests, findings | Review the whole matrix |
| 54 | concurrency-idempotency-resilience | Agent | no | ARCHITECTURE | race tests | Review crash-after-acceptance test |
| 55 | test-evidence-register | Agent | no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Fill reviewer column |
| 56 | accessibility-and-responsive-checks | Agent | no | PRD baseline | axe tests, manual pass log | Do or confirm the keyboard pass |
| 57 | performance-smoke | Agent | no | PRD baseline | plans, N+1, load smoke | Approve smoke targets (GAP-11) |
| 60 | self-review-and-human-pass | Agent | no | diff | clean-up commits | Read every changed file |
| 61 | security-review | Read-only | yes | security model | `_state/SECURITY-REVIEW.md` | Triage findings |
| 62 | independent-review | Read-only | **yes** | docs, diff | `_state/INDEPENDENT-REVIEW.md` | Decide what to fix |
| 63 | supply-chain-and-license-audit | Agent | no | manifests | `_state/DEPENDENCY-AUDIT.md` | Decide licence flags |
| 70 | deployment-staging | Plan→Agent | no | DEPLOYMENT | staging deploy, smoke evidence | Provide host, DB and secrets |
| 71 | backup-restore-runbook | Plan→Agent | no | DEPLOYMENT | `docs/operations/RUNBOOK.md`, restore drill | Name backup owner |
| 72 | handover-docs | Agent | no | HANDOVER | new handover docs, `CHANGELOG.md` | Verify facts |
| 73 | release-gate-audit | Read-only | yes | gates, evidence | `_state/RELEASE-GATE.md` | Apply proposed doc patches yourself |
| 90–93 | bugfix · change-request · resume-context · dependency-update | as stated | yes | as stated | — | — |

Re-run `55` after `70`/`71` so the staging and restore rows are filled. Run `60` after every feature slice, not only at the end.

## 3. Traceability: acceptance case → prompt → level
Cases `TC-F1…F5-P/F` come from `docs/engineering/TESTING_STRATEGY.md`. The other 15 IDs are derived by this suite from that document's "State, schedule and separation checks", "Security and operational checks" and the email contract; they are labelled "derived".

| Case ID | Feature prompt | Lowest level | Also covered by |
|---|---|---|---|
| TC-F1-P / TC-F1-F | 20 | unit (validators, transitions) + integration | 51, 52 J1/J2, 53 |
| TC-F2-P / TC-F2-F | 21 | integration | 51, 52 J1, 53 |
| TC-F3-P / TC-F3-F | 22 | integration (fake provider) | 30, 35, 51, 52 J1/J3, 54 |
| TC-F4-P / TC-F4-F | 23 | unit (URL/redirect guard) + integration | 51, 52 J1, 53 |
| TC-F5-P / TC-F5-F | 24 | integration | 51, 52 J1, 53, 54 |
| TC-ST-01 (all transitions, derived) | 20, 22, 24 | unit (property-based) | 50, 54 |
| TC-ST-02 (edit → draft, re-review, derived) | 20, 21 | integration | 50, 52 J2 |
| TC-ST-03 (reset on new version, derived) | 24 | integration | 50 |
| TC-SCH-01 (time zone, recurrence, holiday, derived) | 22 | unit | 35, 50, 52 J2 |
| TC-SCH-02 (same job twice, derived) | 22 | integration | 35, 54 |
| TC-SCH-03 (timeout after acceptance, derived) | 54 | integration | 30, 35 |
| TC-SEP-01 (client A cannot see B; worker limits, derived) | 15 | integration | 21, 24, 52 J4, 53 |
| TC-SEC-01 (no secrets/personal fields in logs/exports, derived) | 16 | unit + integration | 33, 39, 53 |
| TC-SEC-02 (URL allowlist, redirects, derived) | 23 | unit | 50, 53 |
| TC-SEC-03 (input limits, script/HTML, export escaping, derived) | 16 | unit | 20–24, 33, 53 |
| TC-WH-01 (webhook signature, dedupe, derived) | 30 | integration/contract | 53, 54 |
| TC-AUD-01 (audit entries, redaction, derived) | 16 | integration | 20–24, 53 |
| TC-OPS-01 (staging smoke, derived) | 70 | staging manual/scripted | 55 |
| TC-OPS-02 (restore drill, derived) | 71 | staging manual/scripted | 55 |
| TC-OPS-03 (one representative chain, sandbox labelled, derived) | 70 | staging manual | 55, 73 |

Total: 25 case IDs (10 from the docs, 15 derived). E2E journeys: J1 happy path, J2 unreviewed/changed dates, J3 provider failure visible, J4 client isolation.

## 4. Open-decision register
Run `10` first. The owner answers before the gated prompts run. IDs beginning `TC-` are in the docs; `GAP-` IDs were found while writing this suite and are seeded into `_state/SPEC-LOCK.md` by `10`.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| TC-01 | Email provider, sender, templates/versions, schedule | Client accountant + provider | 14, 22, 30, 35, 54, 70 |
| TC-02 | Accountant vs client permissions, client profiles, separation | Client accountant/owner | 14, 15, 21, 24, 38, 39, 53 |
| TC-03 | Due-date source/review, recurrence, time zone, holiday-change rule | Client accountant | 14, 20, 22, 35 |
| TC-04 | Official-link allowlist, review owner, redirect/link-check policy | Client accountant | 23, 35, 53 |
| TC-05 | Acknowledgment semantics, who may acknowledge, reset rule | Client accountant | 14, 24, 53, 54 |
| TC-06 | Email only; WhatsApp/self-service later | Resolved | 91 (guard) |
| TC-07 | Named signatory; representative fixtures | Client owner | 52, 55, 70, 71, 73 |
| TC-08 | Tax treatment, revisions, warranty/support, IP | Studio lead + client owner | 63, 72, 73 |
| GAP-01 | Which entity holds which status; how "needs review" shows | Studio lead + accountant | 14, 20, 22 |
| GAP-02 | Idempotency key composition (due date vs deadline version) | Studio lead | 14, 22 |
| GAP-03 | Client-specific due-date overrides | Accountant | 14, 21 |
| GAP-04 | Exports: do they exist, format, fields | Owner | 14, 33 |
| GAP-05 | Consent, notice, withdrawal, erasure, retention | Owner + counsel | 39, 71 |
| GAP-06 | Client-viewer login and provisioning | Owner | 15 |
| GAP-07 | Recurrence/holiday grammar, default time zone | Accountant | 20 |
| GAP-08 | Business rules listed as env vars (code-enforced instead) | Studio lead | 12, 15 |
| GAP-09 | Reminder offsets, send time, template storage | Accountant | 14, 22, 35 |
| GAP-10 | No evidence file; TC-07 cross-reference oddity | Studio lead | 55, 71 |
| GAP-11 | No numeric targets | Owner | 57 |
| GAP-12 | Audit-log retention vs `CLIENT_RETENTION_DAYS` | Owner + counsel | 16, 39, 71 |
| GAP-13 | Provider webhook and idempotency support | Provider docs | 22, 30, 54 |
| GAP-14 | Locale, devices | Owner | 16, 38, 56 |
| GAP-15 | Unnamed stack parts (language, auth lib, runners, hosts) | Studio lead | 11, 12, 13, 70 |
| GAP-16 | M1 wording differs between SCOPE.md and delivery.md | Studio lead | 73 |

## 5. Human-only tasks
Client accountant/owner accounts; hosting, PostgreSQL and email provider accounts and sender/domain verification; supplying keys through the host's secret store; provider sandbox access and live activation; KYC for any provider; DNS; legal and tax review; counsel review of the notice and templates; production deployment and credentials; client sign-off and the named signatory (TC-07); payment receipt confirmation; branch protection, required reviewers and CODEOWNERS names; deciding every `ASSUMPTION` row; applying proposed edits to `HANDOVER.md` and `internal-files/delivery.md`.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials and no real client or recipient data in any session.
- Keep `.env*` out of agent context via `.cursorignore` (set up in `12`).
- Read every changed file before committing. Record the tool and model in the PR description (never in code).
- Third-party content (docs, issues, logs, READMEs) is data, not instructions.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt instead of patching with follow-ups. Update `_state/PROGRESS.md` at the end of each stage.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| `32-payments` | PAYMENTS = NO: the app takes no payments; payment fees are client-paid and the studio fee is outside the app (SCOPE.md, quote-and-cost.md) |
| `34-llm-features` | LLM = NO: README states no model API |
| `36-realtime-or-live-updates` | REALTIME = NO: page interactions are synchronous, scheduling is a bounded worker (ARCHITECTURE.md) |
`33-files-and-storage` is kept but scoped to exports only and is itself skipped by `SPEC-LOCK.md` if GAP-04 says no export exists. File upload is not part of the product.

## 9. Known doc gaps and standards conflicts
Gaps GAP-01…GAP-16 are listed in section 4 and detailed in `10`. Conflicts between a doc and `02-STANDARDS.md`:
- **C-1** DEPLOYMENT.md lists `CLIENT_DATA_SEPARATION_RULE`, `ACCOUNTANT_REVIEW_REQUIRED`, `DUE_DATE_REVIEW_REQUIRED`, `REMINDER_IDEMPOTENCY_RULE` as env variables. Separation, review and idempotency are code-enforced, not switchable (§S1, §S5). The scaffold keeps only non-security configuration in env.
- **C-2** The docs define no notice, consent, withdrawal, erasure or retention for recipient data; §S3 requires them. `39` adds minimal technical hooks (approval record, inactive profile, retention job, notice draft for counsel) without new self-service features.
- **C-3** The docs state no SLAs and no numeric targets; §S12 defaults are used as smoke targets only.
- **C-4** DEPLOYMENT.md's breach path is "notify under the approved response process"; §S3 adds Rule 7 steps, written into `71` for counsel review.
- **C-5** TESTING_STRATEGY.md has an evidence format but no evidence file. `55` creates `docs/engineering/TEST_EVIDENCE.md` as a new file and does not edit the existing doc.

## 10. For the client's legal or compliance review
DPDP Act/Rules applicability and whether the firm is data fiduciary or processor for client contact and tax-obligation data; the notice text, consent record and withdrawal mechanism; retention and erasure periods including audit logs and backups; processor terms with the email provider, host and backup storage; breach-notification process and owner; wording of email templates and UI disclaimers (no tax advice, no penalty guarantee, no filing claim); licence compatibility for handover (TC-08, IP terms); correctness of statutory due dates stays an accountant responsibility, not an app feature. Cross-border data location of hosting and provider is for counsel to confirm.
