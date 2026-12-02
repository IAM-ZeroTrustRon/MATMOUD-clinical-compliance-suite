# STATE.md — measured status

Authoritative current state. Every line below was produced by a command run on
the machine described. Anything not in this file is a claim, not a fact.

- **Measured:** 2026-12-02T04:14Z
- **Host:** Windows, Git Bash; repository `C:\Projects\clinical-compliance-suite`
- **Branch at measurement:** `docs/align-public-copy-with-matrix` @ `7731b83`

Legend: **MEASURED** = command run in this session, output reproduced below.
**CLAIMED** = from documentation or an earlier session, not re-verified here.

---

## 1. Toolchain — MEASURED

```text
$ node -v && npm -v
v24.18.0
11.16.0
```

- Root `package.json` pins `engines.node`: `>=24 <25`, npm workspaces
  `apps/api`, `apps/web`, override `qs@6.16.2`.
- `psql` is **not on PATH**; the binary is at
  `/c/Program Files/PostgreSQL/18/bin/psql.exe`.
- `PORT` is inherited as `0` in a fresh shell (measured: `PORT=[0]`).
- No `java`, no Android SDK, no `adb` available locally — MEASURED earlier this
  session; Android work happens in CI only.

## 2. API test suite — MEASURED

```text
$ npm test --workspace=apps/api -- --runInBand
Test Suites: 4 failed, 1 skipped, 4 passed, 8 of 9 total
Tests:       41 failed, 7 skipped, 46 passed, 94 total
Snapshots:   0 total
exit code:   1
```

Failure signature, identical across all 41 failures:

```text
TypeError: Cannot read properties of null (reading 'port')
    at Test.serverAddress (node_modules/supertest/lib/test.js:49:31)
    at new Test (node_modules/supertest/lib/test.js:34:14)
```

- Installed `supertest`: `6.3.4`, resolved at `apps/api/node_modules/supertest`
  (not hoisted). `express` 4.22.3.
- Cause (MEASURED earlier this session by minimal repro): supertest 6.3.4 is
  incompatible with Node 24.18.0 — a bare Express app plus supertest reproduces
  the same `null.port` without any project code. These are **not** application
  regressions.
- Consequence: **no test count in any document is trustworthy until this is
  fixed.** Do not attribute these 41 failures to other work in flight.
- The 7 skipped tests and the seven real-PostgreSQL tests
  (`npm run test:postgres --workspace=apps/api`) are separate; the PostgreSQL
  script is not part of the 94 collected above.

### Resolution — MEASURED on branch `fix/supertest-node24` @ `f8f392b`

```text
$ npm run build --workspace=apps/api     -> BUILD_EXIT=0
$ npm test --workspace=apps/api -- --runInBand
Test Suites: 1 skipped, 8 passed, 8 of 9 total
Tests:       7 skipped, 87 passed, 94 total
Snapshots:   0 total
exit code:   0
```

- `supertest` declared as `^7.3.2`, resolved to 7.3.2 hoisted at the repo root;
  `superagent` is 10.4.x; the legacy nested `apps/api/package-lock.json` was not
  touched.
- The 7 skips are unchanged from the baseline run — the fix removed the 41
  failures and did not skip anything new.
- **Test counts from `docs/SECURITY_DEBT.md` ("87 of 94") now happen to match,
  but for a different reason.** Treat this table as the only number that counts.
- `@types/supertest` stayed at `^6.0.2`: supertest 7 ships no bundled types and
  `tsc` compiles clean against the v6 typings.
- Local install caveat: this working tree currently has 7.3.2 installed from the
  fix branch. On any other branch run `npm ci` before trusting a test run.

## 3. Database (PostgreSQL 18.4, `moud_db`) — MEASURED

```text
ROLE        {"role":"postgres","is_super":true,"bypassrls":true,"tables_owned":2}
RLS_FLAGS   audit_events      relrowsecurity=false relforcerowsecurity=false
            credentials       relrowsecurity=true  relforcerowsecurity=false
            credential_ceus   relrowsecurity=true  relforcerowsecurity=false
            credential_issuers relrowsecurity=true relforcerowsecurity=false
POLICIES    credentials 1, credential_ceus 1, credential_issuers 1, audit_events 0
ROW_COUNTS  credentials 4, audit_events 26, credential_ceus 0, credential_issuers 0
MIGRATIONS  5 applied
```

Interpretation, and why it matters:

- The runtime role is `postgres`: superuser, `BYPASSRLS`, and owner of the
  tables. **Every tenant-isolation claim is unproven under this role**, because
  PostgreSQL exempts superusers, `BYPASSRLS` roles and (without `FORCE`) table
  owners from policies.
- `audit_events` has RLS **disabled** and **zero** policies — an append-only
  requirement cannot be enforced yet.
- `relforcerowsecurity` is `false` on all four tables.
- `--` probe method: read-only queries through the API's own `pg` client and
  `apps/api/.env`; no writes, no DDL, no migrations run.

## 4. API runtime — MEASURED earlier this session

- `apps/api/src/server.ts:194` — `const PORT = process.env.PORT || 3000;`
  combined with the inherited `PORT=0` makes `listen(0)` bind an ephemeral port
  (observed `127.0.0.1:65073`). Running with `PORT=3000` explicitly gives
  `/health` → `{"status":"ok","postgres":"connected",...}`.
- Boot log: `[SCHEDULER] TENANT_ID is not set — alerts scheduler cannot establish
  RLS context. Aborting.` `TENANT_ID` is absent from both env files, so the alert
  job never starts.
- Port 3000 is served by a local API process started with an explicit `PORT`
  override; this is a workaround, not a fix.

## 5. Web app — MEASURED earlier this session

- Vite dev server on `http://localhost:5173` returns HTTP 200; the login screen
  renders; browser console is clean; the page calls the API `/health` and gets
  200 through the `/api` proxy.
- `apps/web/.env.local` has placeholder `VITE_AUTH0_*` values, and
  `apps/web/src/main.tsx` throws if any are missing. **Local sign-in is not
  possible** without a real tenant, domain and client ID.
- Served content is a authentication gate only — no clinical UI is reachable in
  the current local configuration.

## 6. Android — MEASURED earlier this session

- Built artifact: `apps/mobile-android/app/build/outputs/apk/debug/app-debug.apk`,
  12,005,444 bytes, package `com.matmoud.app`, version `0.1.0-alpha`.
- JVM tests: 14 per build variant, 0 failures (reports on disk under
  `apps/mobile-android/app/build/`).
- Auth0 defaults in `app/build.gradle.kts` are placeholders
  (`your-tenant.us.auth0.com`, `TODO_SET_FROM_AUTH0_DASHBOARD`);
  `apiBaseUrl` is `http://10.0.2.2:3000` for the emulator.
- Cannot be rebuilt or installed on this machine (no JDK/SDK/`adb`). Any APK
  claim beyond the file above must come from CI.

## 7. CI — MEASURED (config inspected)

`.github/workflows/validation.yml` runs three jobs on every push:

1. `api-web` — `npm ci`, `npm run build`, `npm test --workspace=apps/api -- --runInBand`
2. `postgres` — `npm run test:postgres --workspace=apps/api` against a disposable
   `postgres:16` service, with `TEST_ADMIN_DATABASE_URL`
3. `android` — `sh ./gradlew --no-daemon test assembleDebug` on JDK 17

Given §2, job 1 is currently red for the supertest/Node 24 reason, which means CI
cannot distinguish a real regression from this environment bug.

## 8. Known blockers, in fix order

| # | Blocker | Evidence | Status |
| --- | --- | --- | --- |
| 1 | supertest 6.3.4 × Node 24 → 41 false failures | §2 | **fixed** on `fix/supertest-node24` (`f8f392b`), not merged |
| 2 | `PORT=0` inherited → unpredictable bind | §4 | open |
| 3 | `TENANT_ID` unset → alerts scheduler aborts | §4 | open |
| 4 | `audit_events` RLS disabled, 0 policies | §3 | open |
| 5 | Runtime role is superuser + BYPASSRLS → isolation unprovable | §3 | open |
| 6 | CEU foreign key accepts cross-tenant credential | `docs/SECURITY_DEBT.md` | open (CLAIMED, not re-probed) |
| 7 | Auth0 Post-Login Action not captured verbatim | `docs/auth0/` absent | open |
| 8 | No unprivileged test role for RLS assertions | §3 | open |

## 9. Change log for this file

- **2026-12-02** — created from measurements above. Added `AGENTS.md` alongside it.
- **2026-12-02** — supertest bumped to 7.3.2 on `fix/supertest-node24`; API suite
  now 87 passed / 7 skipped / 94 total, exit 0. Blocker 1 closed on that branch.
