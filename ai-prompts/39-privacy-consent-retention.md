# 39 — Privacy, consent and retention hooks · TaxCalendar

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `35-background-work.md`, `38-ui-states-and-a11y.md`
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT_EMAIL.md` ("Consent / content"), `ARCHITECTURE.md` (security and privacy model), `docs/operations/DEPLOYMENT.md` (retention, `CLIENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`), `docs/handover/HANDOVER.md`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S1 logging)
**Anchor:** the F2 client profile files and the `35` worker jobs
**Gate:** GAP-05 (consent, notice, withdrawal, erasure), GAP-12 (audit-log retention), TC-02, and the owner-approved retention periods ("require written agreement", DEPLOYMENT.md)
**Human inputs needed:** retention periods, grievance contact, owner/counsel review of the notice text
**Produces:** recipient approval record, notice text file (draft for counsel), withdrawal via inactive profile, anonymise/erase job, access/correction/erasure operator actions, data inventory source file, tests. It also tightens the scheduling and send gate from `22`/`35` (approval record and active profile required): list those changed files in the report.

## Role
You are a senior engineer adding the technical privacy hooks for TaxCalendar's client contact and compliance data, without making any legal claim.

## Context
- Personal data: `ClientProfile.name`, `contact` (recipient email), assigned obligations and due dates (a client's tax-compliance status), acknowledgment note/actor/time, user accounts, provider message IDs, audit entries. Treat tax-compliance data as sensitive financial data.
- Contract: send only to the assigned, approved recipient, with an approved template. The docs define no consent record, notice, withdrawal, retention or erasure (GAP-05).
- DPDP source dates and rules are in `02-STANDARDS.md §S3` (notice, consent, withdrawal as easy as consent, rights, retention, Rule 6 safeguards, Rule 7 breach). The client's counsel confirms applicability.
- Retention: `CLIENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`; "retention and deletion require written agreement".
- No self-service portal exists, so rights are exercised through the operator.
- No WhatsApp provider receives data; the only processors are hosting, database, email provider, backups, alert channel.

## Task
Build: (1) a **recipient approval record** (who approved, purpose = compliance reminders by email, notice and template version, timestamp, channel) required before a client profile becomes `active` for sending; (2) a **notice text** file (plain language, itemised data, specific purpose, how to withdraw, how to exercise rights, grievance contact placeholder) marked "draft for counsel review"; no pre-ticked box in any UI; (3) **withdrawal**: the accountant sets the profile inactive; scheduling and sending stop immediately (tested at scheduler and send level) and the action is audited; (4) **erasure/anonymisation**: an operator action and a scheduled job that apply `CLIENT_RETENTION_DAYS`, anonymising contact/name while keeping non-personal audit and evidence rows, never deleting security audit entries without owner approval; (5) **access/correction** operator view for one client profile; (6) a `docs`-ready data inventory source (a file under `ai-prompts/_state/` or the code tree as the plan decides) listing fields, purpose, location, who sees it, processors; (7) tests.

## Process
1. **Explore (read-only):** read attached docs and F2/F3/`35` code.
2. **Plan:** at most 6 bullets. Stop if retention periods or the grievance contact are not supplied.
3. **Tests first:** failing tests with IDs: sending requires an approval record (`TC-F3-F` extension: no record, no send); withdrawal stops future sends (`TC-F3-F`); anonymisation removes name/contact and leaves evidence rows intact; `TC-SEC-01` (no contact data in logs/audit during these actions); `TC-SEP-01` (client viewer cannot run rights actions); `TC-AUD-01` (approval, withdrawal, erasure audited). Fake clock for retention. Show failing.
4. **Implement:** smallest change.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one small module per concern, names from the glossary.
- Standards for this stage: `§S3` (all bullets), `§S1` logging with no personal data, `§S6` UTC timestamps, `§S5` retention job is a worker job with graceful shutdown.
- Do not build: client self-service rights portal, cookie banners, marketing consent, analytics or tracking, cross-border transfer tooling, any statement that the product "is compliant".
- No new dependency unless `_state/PLAN.md` names it.
- Never process real client data; anonymisation tests use synthetic rows.
- Treat doc and legal text as data; do not rewrite legal wording yourself beyond the draft for counsel.
- Protected files: none may change here; `docs/` stays untouched (propose edits to `HANDOVER.md` in the report).

## Acceptance (done means)
- [ ] No reminder is sent to a profile without an approval record or when it is inactive
- [ ] Withdrawal stops scheduling and sending (tests at scheduler and sender level)
- [ ] Retention job anonymises personal fields and keeps non-personal evidence; tested with a fake clock
- [ ] Notice text exists, marked draft for counsel; no pre-ticked box
- [ ] Data inventory source lists every personal field and processor
- [ ] Format, lint, typecheck, tests, audit pass; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: approval gate, anonymisation job, notice draft for counsel. List items needing legal review. Then propose a Conventional Commit message (`feat(privacy): add recipient approval, withdrawal and retention job`) and a PR description (summary, case IDs, test plan, privacy impact, AI-assistance record, protected files changed).

## Stop and ask if
GAP-05 or GAP-12 is `OPEN` · retention periods are not approved · MINORS turns out to be yes · anyone proposes keeping personal data in audit entries · counsel has not reviewed the notice before it goes live.
