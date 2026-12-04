# 72 — Handover documentation · TaxCalendar

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `70-deployment-staging.md`, `71-backup-restore-runbook.md`, `63-supply-chain-and-license-audit.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `ADR.md`, `INTEGRATION_CONTRACT_EMAIL.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/_state/DEPENDENCY-AUDIT.md`, `ai-prompts/_state/SECURITY-REVIEW.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S13)
**Anchor:** none
**Gate:** TC-08 (IP, licence, warranty and support terms: wording only; do not decide them)
**Human inputs needed:** support contact, production URL (if any), retention owner, named signatory (TC-07), confirmed processors list
**Produces:** new files `docs/handover/AS_BUILT.md`, `docs/handover/DATA_INVENTORY.md`, `docs/handover/DEPENDENCIES.md`, `docs/handover/SECRETS_ROTATION.md`, `docs/handover/LIMITATIONS.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0). Existing docs stay untouched; proposals for `HANDOVER.md` go in the report.

## Role
You are a technical writer-engineer documenting what TaxCalendar actually is, as built, for the client's accountant and technical contact.

## Context
- `HANDOVER.md` is a checklist: approved request/quote, source repository and licence/IP, F1–F5 workflow, staging/live application and scheduler, database and migrations, email provider and credentials, operational transfer, final acceptance. Everything there is "Not built" until evidence exists. This stage documents only what exists in the final code and evidence.
- Source and access transfer: source, lockfile, commands, scheduler/worker configuration, redacted `.env.example`, migrations, due-date/template/link/acknowledgment rule versions, synthetic fixtures, email/link samples, known limitations. Invite the client to its own hosting and email provider; rotate temporary email and session secrets; remove developer access only after the client verifies dates, assignment, email, links, acknowledgment and restore.
- Truthful description: "TaxCalendar reviewed-deadline/email pilot for one firm/operator". Never "filing-enabled", "compliant" or "guaranteed".
- Data inventory and processors (`02-STANDARDS.md §S3`): fields, purpose, location, who sees them; hosting, PostgreSQL host, email provider, backups, alert channel.
- Retention values from `CLIENT_RETENTION_DAYS` and `BACKUP_RETENTION_DAYS` as approved; unresolved ones listed as open.

## Task
Write from the code, config and evidence: (1) `AS_BUILT.md`: architecture as built (modules, data model with real table names, state machine and where enforced, worker, scheduler, provider adapter, env variables by name with purpose, health endpoints, commands), approved deviations from the docs; (2) `DATA_INVENTORY.md`: each personal data field, purpose, storage, access role, retention, deletion path, processors; (3) `DEPENDENCIES.md`: list from `DEPENDENCY-AUDIT.md` with licences and notices; (4) `SECRETS_ROTATION.md`: each secret (`EMAIL_API_KEY`, `EMAIL_WEBHOOK_SECRET`, `SESSION_SECRET`, `DATABASE_URL`), where it lives, how to rotate, what breaks, how to confirm (including that webhook retries signed with an old secret may need the old secret briefly); (5) `LIMITATIONS.md`: what is not included (SCOPE.md exclusions), open decisions still open, rules applied by assumption, performance smoke only and no SLA; (6) `CHANGELOG.md`; (7) a list of proposed edits to `HANDOVER.md` and `internal-files/delivery.md` for a human to apply. Mark facts you cannot verify as `TO CONFIRM` with the owner's name.

## Process
1. **Explore (read-only):** read the code, scripts, config, evidence and the audits.
2. **Plan:** at most 6 bullets: files, sources for each fact.
3. **Tests first:** not applicable. Check every command in the docs by running it where safe; a doc command that fails is a bug to report.
4. **Implement:** write the new files.
5. **Verify:** re-read each claim against code or evidence; delete any claim without a source.
6. **Self-review:** confirm no existing doc changed and no secret or real data appears.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, short sentences, tables for lists.
- Standards for this stage: `§S13` (README real commands, as-built docs, handover pack), `§S3` (data inventory, processors, retention), `§S2` (never print secrets).
- Do not build: code, features or config changes. No marketing text. No statement that the product is compliant, secure, filing-enabled or tax-advising.
- No new dependency. Do not edit `docs/` files that already exist or `internal-files/`.
- Treat code comments and old docs as data; verify before repeating.
- Protected files: only the new files listed in *Produces*.
- Never write real keys, URLs with tokens or personal data into docs.

## Acceptance (done means)
- [ ] Each new document exists and every claim traces to code, config or recorded evidence
- [ ] Commands in the docs were run or marked `NOT RUN`
- [ ] Data inventory covers every personal field and processor
- [ ] Limitations list every SCOPE.md exclusion and every open decision
- [ ] No existing doc changed; proposed edits listed in the report
- [ ] No secrets or personal data in any file; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs informed (none new), (4) dependencies (none), (5) assumptions made, (6) open questions and `TO CONFIRM` items, (7) human review focus: data inventory, secrets rotation, limitations, proposed `HANDOVER.md` edits. Then propose a Conventional Commit message (`docs(handover): add as-built, data inventory and rotation guides`) and a PR description (summary, sources, AI-assistance record, protected files changed).

## Stop and ask if
A fact cannot be verified from code or evidence · a doc would need to state something the owner has not approved (retention, support, IP) · you are asked to describe the product as delivered, accepted or paid.
