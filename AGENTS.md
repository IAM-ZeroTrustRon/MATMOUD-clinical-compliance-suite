# AGENTS.md — working rules for this repository

This file applies to **every** file in this workspace and to **every** AI tool
used on it (Copilot Chat, Claude Code, Gemini, ChatGPT, Codex, Freebuff).
`apps/mobile-android/CLAUDE.md` adds Android-specific rules; where the two
disagree, the stricter rule wins.

Repository: `IAM-ZeroTrustRon/MATMOUD-clinical-compliance-suite` (public, default
branch `main`). Product: MAT/MOUD clinical compliance suite, HIPAA + 42 CFR
Part 2, synthetic data only during beta.

---

## 1. Read this before you trust any other document

`STATE.md` at the repository root is the **only** authoritative source of
current status. It records measurements with the command that produced them.

`README.md`, `docs/SECURITY_DEBT.md`, `docs/evidence/*`, and older handoff notes
describe *past* states and are known to be stale (test counts, RLS status, APK
details). Do not "fix" code to match a documentation claim. Measure first:

| Claim source | Reality (2026-12-02) |
| --- | --- |
| README "78 default API tests" | 94 collected: 46 passed, 7 skipped, 41 failed |
| SECURITY_DEBT "87 of 94 passed" | same run, different toolchain state |
| README "RLS limits data access" | runtime role is `postgres` (superuser, BYPASSRLS); `audit_events` has no RLS and no policies |

If you change something that `STATE.md` measures, update that line in the same
branch, with the command you ran.

---

## 2. Non-negotiable security baseline

Full text: `.github/instructions/clinical-compliance-security.instructions.md`.
Summary that must never be violated:

- AES-256 at rest, TLS 1.3 only. Documents: SSE-KMS with customer-managed keys.
- MFA mandatory; TOTP (RFC 6238) or hardware key. **SMS MFA and SMS alerts are
  prohibited** — do not scaffold, stub, or reference them.
- RBAC enforced at the API layer on every endpoint. Roles: `org_admin`,
  `compliance_lead`, `operations_lead`, `viewer`.
- Every create/read/update/delete of PHI or credentials emits an audit event
  (`user_id`, ISO-8601 UTC `timestamp`, `action_type`, `resource_id`). The audit
  log is append-only: no UPDATE, no DELETE, 6-year retention.
- Never put PHI in email bodies, log messages, error responses, or URLs.
- Annotate PHI-carrying parameters/returns/structures with `// PHI`.
- HIPAA vs 42 CFR Part 2 tension: write `// COMPLIANCE CONFLICT: <description>`
  and stop. Never resolve it silently.

**Out of scope for beta** — do not add code, imports, stubs, TODOs, or flags:
SMS anything, wound-care checklists/images, EHR integrations (Epic, Cerner, HL7,
FHIR), advanced analytics/reporting, billing automation, research portals or
de-identification. Mark such a request `// OUT OF SCOPE: post-beta backlog` and
stop.

---

## 3. Guardrails

- **No fail-open defaults.** Deny on error. No optional auth, no "skip RLS if
  unset", no catch-and-continue around an audit write.
- **Never weaken a guard or a test assertion** to make a build pass. If a check
  must change, say why and prove the required behavior separately.
- **Synthetic data only.** No real PHI, no real patient identifiers.
- **Mask secrets** in any output you paste or commit. Never print `.env` values.
- **Never run migrations against `moud_db`.** It holds the only local synthetic
  dataset (4 credentials, 26 audit rows, 5 applied migrations). Prove schema
  changes in a scratch database.
- **Never deploy, publish, push to production, or merge a pull request.** Open a
  PR; the repository owner merges.
- **Never touch `C:\Projects\MOUD-Compliance-SecAudit`** — a recovery copy, 5
  commits behind, with no Git metadata.
- No `git push --force`, no history rewriting, no destructive Git operations.

---

## 4. Environment facts (measured, Windows + Git Bash)

- Node `v24.18.0`, npm `11.16.0`. Root `engines` pins `>=24 <25`.
- **`PORT=0` is inherited into every shell.** `process.env.PORT || 3000` treats
  `"0"` as truthy, so the API silently binds a random port. Always start it with
  an explicit port: `PORT=3000 npm run dev:api`.
- Two env files exist: root `.env` and `apps/api/.env`. `apps/api/.env` is what
  the API loads; `dotenv` does **not** override an inherited variable.
- `psql` is **not on PATH**. Use
  `"/c/Program Files/PostgreSQL/18/bin/psql.exe"` (or the API's own `pg` client).
- Local PostgreSQL 18.4, database `moud_db`, role `postgres`.
- No `java`, no Android SDK on PATH, no `adb` on this machine — Android cannot
  be built or installed locally; CI does it.
- Web dev server: `http://localhost:5173`, proxies `/api` → `http://localhost:3000`.
- Web sign-in is non-functional locally: `apps/web/.env.local` holds placeholder
  `VITE_AUTH0_*` values.

---

## 5. Parallel work protocol

Several agents work on this repository at once. To avoid destroying each other's
work:

1. **One agent, one branch, one worktree.** Never edit another agent's files.
   Use `git worktree add ../<name> -b <branch>` so indexes and HEADs are separate.
2. **Declare file ownership before you start.** Two agents must not modify the
   same file in the same session.
3. **The root `package-lock.json` is a single-writer file.** Only the agent whose
   task is explicitly a dependency change may regenerate it. The legacy nested
   `apps/api/package-lock.json` is frozen and intentionally not installed by CI —
   do not regenerate it.
4. **Run checks in your own worktree** so another agent's half-finished edit
   cannot make your result meaningless.
5. **Never rebase or force-push a shared branch.** If `main` moved, merge it in
   or restart your branch; do not rewrite published commits.
6. Leave the working tree clean of stray scripts. Put probes in your OS temp
   directory, not in the repository.

### Work queue ownership (2026-12-02)

| Lane | Owner | Files |
| --- | --- | --- |
| supertest 7.x bump | unblocking lane | `apps/api/package.json`, root `package-lock.json` |
| Runtime port / `TENANT_ID` | runtime lane | `apps/api/src/server.ts`, scheduler, `.env.example` |
| `audit_events` RLS + least-privilege role | database lane | `apps/api/migrations/*.sql`, role scripts |
| CEU tenant-consistent FK | database lane, **run alone** | CEU migration + service + validators |
| Documentation reconciliation | docs lane, **read-only code** | `README.md`, `docs/**`, `STATE.md` |
| Web / Android polish | client lane | `apps/web/src/**`, `apps/mobile-android/**` |

---

## 6. Commits and pull requests

- Conventional commit subjects (`fix:`, `feat:`, `docs:`, `chore(deps):`),
  one logical change per commit, imperative mood.
- **No AI attribution tags, percentages, or co-author trailers.**
  `docs/COMMIT-MESSAGE-POLICY.md` governs this: a prior history rewrite removed
  96 such tags across the account. Do not reintroduce them, and do not reinstall
  the `ddesk-ai-commit-tracker` extension or its hook.
- Do not commit `.env`, credentials, build output, `node_modules`, APKs, or logs.
- PR description must state: what changed, the command that proves it, and what
  was **not** verified.

---

## 7. Reporting standard

Every status statement is either:

- **MEASURED** — you ran the command in this session and pasted its output, or
- **CLAIMED** — from a document, a previous session, or inference.

Never present a CLAIMED item as MEASURED. Never report a passing check you did
not run, and never report a failing check as passing. When a suite is red for an
unrelated reason, say so and name the unrelated reason instead of attributing
the failures to your change.

---

## 8. Current blockers (see `STATE.md` for evidence)

1. 41 of 94 API tests fail inside supertest 6.3.4 on Node 24
   (`Cannot read properties of null (reading 'port')`) — masks real regressions.
2. API needs a `PORT` override to bind a predictable port; the alerts scheduler
   aborts because `TENANT_ID` is unset, so no RLS tenant context is established.
3. `audit_events` has RLS disabled and zero policies; the runtime role is a
   superuser with BYPASSRLS, so no isolation claim is currently provable.
4. CEU foreign keys accept a cross-tenant credential reference.
5. Auth0 Post-Login Action source has not been captured verbatim into the repo.
6. Web and Android builds cannot authenticate locally (placeholder tenant config).
