# Formbricks Codebase Analysis & Upgrade Plan

> **Honesty & Verification Note:** This analysis is based on direct static inspection of the repository files and configuration. Because `pnpm`, `docker`, `node_modules`, and `.env` are not available in this workspace environment, builds, linters, unit/integration tests, and the live UI were **not** executed. Wherever something cannot be verified statically (such as live UI behavior or whether legacy DB rows exist in a target database), it is marked explicitly as unverified/uncertain.

---

## 1. Bugs and Errors

### B1. Unhandled non-JSON responses & malformed fetch errors in `makeRequest`
- **Location:**
  - `packages/surveys/src/lib/utils.ts` (`makeRequest`, lines 178–216)
  - `packages/js-core/src/lib/common/api.ts` (`makeRequest`, lines 6–50)
- **What goes wrong:**
  1. In `packages/surveys/src/lib/utils.ts` (line 198), when `fetch()` itself rejects (e.g., offline, DNS failure, CORS block), `res.error` (a native `Error`/`TypeError`) is returned directly as `err(res.error as unknown as ApiErrorResponse)` instead of an object with `{ code, status, message, url }`. Callers checking `error.code` or `error.status` receive `undefined`. (Line 197 already notes: `// TODO: Only return api error response relevant keys`.)
  2. In both `packages/surveys/src/lib/utils.ts` (line 201) and `packages/js-core/src/lib/common/api.ts` (line 35), `await response.json()` runs outside any `try/catch`. If a reverse proxy or server returns an HTML or empty error body (e.g., 502 Bad Gateway, 504 Timeout, 413), `makeRequest` throws an uncaught `SyntaxError` instead of returning a `Result` error. (By comparison, `packages/surveys/src/lib/api-client.ts` lines 36–42 *does* wrap `response.json()` in `try/catch` for uploads.)
- **Root cause:** `wrapThrowsAsync` only wraps `fetch()`, not `response.json()`, and the `packages/surveys` helper skipped mapping `res.error` to `ApiErrorResponse`.
- **Severity:** **Medium** — breaks error handling and can cause unhandled promise rejections during survey loads/submissions on flaky networks or gateway errors.
- **How to fix:**
  - Map `!res.ok` in `packages/surveys/src/lib/utils.ts` to `{ code: "network_error", status: 500, message: ..., url }` (matching `js-core` or a shared helper).
  - Wrap `await response.json()` in `try/catch` in both files and return `err({ code: "network_error", status: response.status, message: "Invalid JSON response", url })` on parse failure.

---

### B2. Uncaught `JSON.parse` crash and missing validation in `@formbricks/js-core` `Config.loadFromLocalStorage`
- **Location:** `packages/js-core/src/lib/common/config.ts` (lines 49–63, specifically line 57)
- **What goes wrong:** `Config.loadFromLocalStorage()` reads `localStorage.getItem(JS_LOCAL_STORAGE_KEY)` and runs `JSON.parse(savedConfig)` without `try/catch` and without checking the parsed structure (`// TODO: validate config`). Because `Config`'s constructor calls `loadFromLocalStorage()`, any corrupted or non-JSON string in `localStorage` throws an uncaught `SyntaxError` when `Config.getInstance()` initializes.
- **Root cause:** `save()` and `resetConfig()` use `wrapThrows`, whereas `loadFromLocalStorage()` does not. (The newer `packages/sdk-core/src/lib/common/config.ts` lines 41–51 fixed this with `try/catch` + plain-object check, while `js-core` was left unguarded.)
- **Severity:** **Medium** — crashes SDK initialization for affected visitors on any site still loading `@formbricks/js-core`.
- **How to fix:** Wrap `JSON.parse(savedConfig)` in `try/catch` (or `wrapThrows`), verify the result is a non-null plain object (or validate via schema), and return `err(...)` / clear corrupt storage cleanly on failure.

---

### B3. PostHog `/ingest` body-size & chunked-encoding guard bypassed under mixed-case `BASE_PATH`
- **Location:** `apps/web/proxy.ts` (`handleIngestBodyLimit`, lines 90–110, and `config.matcher`, lines 250–266) + `apps/web/next.config.mjs` (lines 184–196)
- **What goes wrong:** As documented in `apps/web/proxy.ts` (lines 91–94), Next.js matches rewrites case-insensitively (`caseSensitiveRoutes` is off), so a request such as `/FB/ingest/e` (when `BASE_PATH=/fb`) still matches the `/ingest/:path*` rewrite to PostHog, while `Proxy`'s matcher is case-sensitive and skips `Proxy`. That bypasses `handleIngestBodyLimit`'s 16 MiB `Content-Length` limit and `Transfer-Encoding` rejection, which exist to prevent anonymous callers from streaming unbounded request bodies through the Next.js server.
- **Root cause:** Mismatch between Next.js case-insensitive rewrite matching and case-sensitive proxy matching when `BASE_PATH` is set.
- **Severity:** **Medium** — DoS/memory/bandwidth risk for deployments enabling both `POSTHOG_KEY` and `BASE_PATH` (the comment notes current `POSTHOG_KEY` builds do not set `BASE_PATH`, so risk depends on deployment config).
- **How to fix:** Normalize/handle `/ingest` forwarding through an explicit route handler (or match `BASE_PATH` case-insensitively in the proxy matcher / Next config) so the 16 MiB + chunked-encoding guard cannot be skipped.

---

### B4. Render-time crash risk in `isLight()` on non-hex color inputs
- **Location:** `packages/types/colors.ts` (lines 62–76); callers in `packages/surveys/src/lib/styles.ts` (lines 137, 189, 272, 313) and `apps/web/modules/email/lib/preview-email-template-styles.ts` (lines 241, 258)
- **What goes wrong:** The comment inside `isLight(color)` explicitly states: *"persisted styling (e.g. via the management API) reaches this at render time, where throwing would take the whole survey down."* Despite that comment, lines 66–69 still execute `if (!hex) { throw new Error("Invalid color"); }`. If any non-hex value (e.g., `"red"`, `"rgb(0,0,0)"`, malformed string) reaches `isLight()` during survey styling or email preview generation, rendering throws. (Note: `apps/web/lib/utils/colors.test.ts` lines 86–87 currently assert this throw behavior.)
- **Root cause:** `isLight()` was extended to accept 4/8-digit hex via `normalizeHex()`, while keeping the legacy `throw` branch.
- **Severity:** **Low–Medium** — rare when `ZColor` validates input at write time, but high blast radius if legacy/unvalidated styling reaches render.
- **How to fix:** Introduce a safe non-throwing variant (e.g., `isLightColor(color, fallback = false)`) or make `isLight()` return a safe default at render call sites while auditing all styling write paths to reject non-hex inputs early; update `colors.test.ts` to match the chosen contract.

---

### B5. Type drift between Prisma `Survey.type` (legacy `"web"`) and Zod `TSurvey` (`@ts-expect-error`)
- **Location:** `apps/web/lib/survey/service.ts` (lines 2418–2420)
- **What goes wrong:** A `@ts-expect-error` suppresses a TypeScript mismatch because the Prisma `Survey` model/rows can still contain legacy `"web"` survey type, whereas `TSurvey` Zod types only permit `"link" | "app"`. If any `"web"` row exists, TypeScript hides the mismatch and downstream code expecting `"link" | "app"` can fail or behave unexpectedly.
- **Root cause:** Incomplete removal of the legacy `"web"` type across DB schema/migrations and application types (`TODO` on line 2418).
- **Severity:** **Low** — affects only instances with legacy `"web"` rows or future refactors touching `createSurvey`.
- **How to fix:** Verify all `"web"` rows are migrated to `"app"` via data migration, retire `"web"` from the Prisma enum (respecting rolling-upgrade rules in `docs/agents/self-hosting-config.md`), and remove `@ts-expect-error`.

---

### B6. Stale survey-editor POC test `TODO` & un-narrowed element props in `block-card.tsx`
- **Location:**
  - `apps/web/lib/response/utils.test.ts` (line 1395: `// TODO: Fix this test after the survey editor poc is merged`)
  - `apps/web/modules/survey/editor/components/block-card.tsx` (lines 621–623)
- **What goes wrong:** `utils.test.ts` retains an unresolved `TODO` around `extractSurveyDetails` from the blocks/elements editor migration, and `block-card.tsx` passes a generic `element` into `AdvancedSettings` without narrowing by element type.
- **Root cause:** Incomplete post-migration cleanup after moving from flat `questions` to `blocks` + `elements`.
- **Severity:** **Low**.
- **How to fix:** Verify `extractSurveyDetails` behavior and update/clean up the test in `utils.test.ts`; progressively narrow `AdvancedSettings` props by element type.

---

## 2. Shortcomings and Scope of Improvement

### Code Quality
- **Oversized source files:** Several core files far exceed `CODING_STANDARDS.md`'s 20 KB (~5,000 token) guideline:
  - `apps/web/app/lib/templates.ts` (177.8 KB)
  - `apps/web/lib/survey/service.ts` (106.2 KB)
  - `apps/web/modules/ee/billing/lib/organization-billing.ts` (104.8 KB)
  - `apps/web/app/api/v3/surveys/schemas.ts` (74.3 KB) and `operations.ts` (69.1 KB)
  - `apps/web/modules/ee/billing/components/pricing-table.tsx` (67.2 KB)
  - **Why it matters:** Large files slow down typechecking, make reviews harder, and increase merge conflicts.
  - **Approach:** Split by domain sub-responsibility (e.g., separate survey read/write/visibility/scheduling services; split templates by category).
- **Large disabled lint/type-safety backlogs (`apps/web/oxlint.config.ts`):**
  - `typescript/no-unsafe-assignment` (1,807), `typescript/no-unsafe-member-access` (1,446), `typescript/require-await` (1,143), `vitest/no-conditional-expect` (902), `typescript/no-unsafe-argument` (226), `typescript/prefer-nullish-coalescing` (55 remaining in `modules/survey`).
  - **Why it matters:** Suppressed type-aware checks let `any` leaks and skipped test assertions slip through.
  - **Approach:** Burn down module-by-module using `oxlint.config.ts` overrides (starting with `modules/survey` for `prefer-nullish-coalescing`, which only has 55 sites left).
- **Dual survey representation & duplicate web SDK:**
  - `packages/types/surveys/types.ts` (line 1037) still maintains both `questions` and `blocks`.
  - Both `@formbricks/js-core` (deprecated old web SDK) and `@formbricks/sdk-core` + `@formbricks/web-shell` are built and published into `apps/web/public/js/`.
  - **Why it matters:** Doubles maintenance and bug surface (as seen in `B1` and `B2` where `sdk-core` fixed issues that `js-core` kept).
  - **Approach:** Plan deprecation/removal of `@formbricks/js-core` (noted in `GLOSSARY.md` for v7.0) and complete single-source `blocks` migration.
- **Package boundary debt:** `packages/database/package.json` exports raw `.ts` files (`./types/*`, `./zod/*`), forcing `apps/web/vitest.integration.config.mts` (lines 27–40) to alias them back to source (`ENG-2103`). Also `packages/types/colors.ts` holds runtime color math.
  - **Approach:** Compile/emit `./types/*` and `./zod/*` in `packages/database` build outputs, and move runtime color helpers to a shared utils package if more runtime utilities accumulate.

### Performance
- **Unretired numeric segment fallback query (`apps/web/modules/ee/contacts/segments/lib/filter/prisma-query.ts`, lines 130–211):**
  - **Problem:** Every numeric attribute filter runs an extra `findFirst` check for `valueNumber: null`. If any unmigrated row exists, it executes `$queryRawUnsafe` returning all matching `contactId`s into Node memory and feeds `{ id: { in: contactIds } }` back into Prisma.
  - **Why it matters:** Adds an extra DB round-trip to every filter evaluation and scales poorly (memory + SQL parameter limits) on large contact directories.
  - **Approach:** Run/verify the `valueNumber` backfill migration across environments and remove the unmigrated fallback path (`TODO` at line 130).

### Security
- **Mixed-case `BASE_PATH` bypass on `/ingest` (`apps/web/proxy.ts` lines 90–96):** Covered in `B3`.
- **Unsanitized `dangerouslySetInnerHTML` on locale strings (`apps/web/modules/setup/(fresh-instance)/intro/page.tsx`, lines 19–23):**
  - **Problem:** Renders `t("setup.intro.paragraph_1..3")` via `dangerouslySetInnerHTML` without `DOMPurify.sanitize(...)` (unlike `translation-row.tsx` line 43).
  - **Why it matters:** Machine-translated or externalized locale JSON should be treated defensively against accidental/malicious HTML injection.
  - **Approach:** Replace with React/i18next `<Trans>` components or wrap with `DOMPurify.sanitize()`.
- **Dead `experimental.serverActions` config (`apps/web/next.config.mjs`, lines 214–219):**
  - **Problem:** `AGENTS.md` states all server actions were removed, yet `next.config.mjs` still configures `experimental.serverActions`.
  - **Why it matters:** Leaves unused surface/configuration that contradicts repo invariants.
  - **Approach:** Confirm zero server actions exist and remove the stale `experimental.serverActions` block.
- **Vendored tarball dependency (`apps/web/vendor/xlsx-0.20.3.tgz`):**
  - **Problem:** SheetJS (`xlsx`) is vendored as a local `.tgz` file rather than resolved through npm/lockfile vulnerability feeds.
  - **Why it matters:** Automated scanners (`osv-scanner` / npm audit) may miss advisories in vendored tarballs unless manually tracked.
  - **Approach:** Document an explicit upgrade/security-check cadence for `xlsx`, or evaluate migrating `.xlsx` generation/parsing to an actively maintained registry package (e.g., `exceljs`) if feasible.

### Missing Tests
- **Conditional assertions in unit tests (`vitest/no-conditional-expect`: off, 902 sites):** Assertions inside `if` or `catch` blocks can silently never run.
- **CI gap for Hub & Taxonomy E2E (`apps/web/playwright/topics.spec.ts`, lines 46–48):** Explicitly skips whenever Hub/Taxonomy worker isn't running, noting *"CI starts neither."*
- **Conditional 2FA E2E skip (`apps/web/playwright/two-factor.spec.ts`, lines 94–97):** Skips locally without `ENTERPRISE_LICENSE_KEY`.
- **Note:** Exact unit/integration test pass rates and code coverage percentages could not be measured here because dependencies and Docker services are not installed.

### Error Handling
- Unguarded `response.json()` and raw `Error` casting in `packages/surveys/src/lib/utils.ts` and `packages/js-core/src/lib/common/api.ts` (`B1`).
- Unguarded `JSON.parse()` in `packages/js-core/src/lib/common/config.ts` (`B2`).
- Silent fallback in `packages/surveys/src/lib/i18n.config.ts` (line 108) logs only a `console.warn` without distinguishing HTTP 404 from JSON parse or network failure.
- Runtime-registered BullMQ processor overrides (`packages/jobs/src/processors/missing-override.ts`, `TODO(#1548)` in `response-pipeline.ts`): if a standalone worker process boots without registering overrides, jobs only fail when consumed rather than failing fast on worker startup.

### Outdated, Constrained, or Patched Dependencies
- **Vite pinned to `7.3.7` (`pnpm-workspace.yaml`, lines 37–45):** Blocked from Vite 8 by `@vitejs/plugin-react` (5.1.4) and `vite-prerender-plugin` (via `@preact/preset-vite` in `packages/surveys`).
- **Three upstream package patches (`patches/`):**
  - `patches/next@16.4.5.patch` (prevents proxy body cloning)
  - `patches/better-auth@1.7.29.patch` (falls back to DB if Redis secondary storage errors)
  - `patches/pg-pool@3.13.0.patch` (connection timeout teardown fix)
  - **Why it matters:** Every version bump of `next`, `better-auth`, or `pg-pool` requires re-verifying or re-basing these patches.
- **Legacy `NEXTAUTH_URL` env forwarding (`apps/web/next.config.mjs`, line 206):** Carries an unresolved `TODO` around `NEXTAUTH_URL` and `BASE_PATH` even though auth moved to Better Auth.

### Poor / Scattered Documentation
- **Dev resource requirements & partial startup:** `README.md` instructs `pnpm go` (which starts Postgres+pgvector, SpiceDB, MailHog, Valkey, RustFS, Hub, Hub worker, and Cube), without explaining RAM/disk requirements or how contributors working only on UI/packages can run without the full stack.
- **Coexisting API versions (`v1`, `v2`, `v3`, `internal`):** While `INTERNAL_ROUTES.md` and `docs/api-v3-reference/` are well structured, `v1` and `v2` routes still sit alongside `v3` without a single deprecation/sunset guide in the root docs.

### UI / UX
- **193 raw HTML controls in 142 files (`apps/web/oxlint.config.ts`, line 77):** Feature pages still use raw `<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`, and `<dialog>` elements instead of `modules/ui/components/*`, causing inconsistent focus rings, keyboard behavior, and styling.
- **Note:** Visual layout and interactive UX bugs were not observed directly because the app could not be run in a browser here.

### Scalability
- **In-process BullMQ workers (`apps/web/instrumentation-jobs.ts`):** Next.js web servers register and run BullMQ workers inside the same Node process (`registerJobsWorker`). At higher throughput, CPU/memory spikes in background jobs (exports, webhooks, pipeline processing) compete directly with HTTP request latency.
  - **Approach:** Provide a dedicated standalone worker entrypoint (which also solves `TODO(#1548)` by ensuring all handler overrides are registered and verified at startup) with an env toggle to disable in-process workers in multi-replica deployments.
- **API version sprawl (`v1` + `v2` + `v3`):** Maintaining three external API versions multiplies validation, auth, and test maintenance.

### Missing Features (Strictly Repo-Grounded)
1. **Dedicated standalone BullMQ worker entrypoint + startup override validation** (`TODO(#1548)` in `packages/jobs`).
2. **Client-side SDK config validation** in `packages/js-core/src/lib/common/config.ts` (`TODO: validate config`) — or full retirement of `js-core` in favor of `sdk-core`.
3. **Automated CI coverage for Hub + Taxonomy E2E tests** (`topics.spec.ts` currently skipped in CI).

---

## 3. Prioritized Change List

| ID | Change | Type | Priority | Effort | Risk of breaking existing things | Approach | Suggested branch name |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **C1** | Fix `makeRequest` error mapping & non-JSON `response.json()` handling (`packages/surveys`, `packages/js-core`) | Bug | High | S | Low — callers expecting `Result` gain proper `ApiErrorResponse` instead of uncaught throws | Map `!res.ok` to `ApiErrorResponse` and wrap `response.json()` in `try/catch`; add unit tests for 502 HTML/empty responses and `fetch` rejection | `fix/sdk-make-request-errors` |
| **C2** | Guard `JSON.parse` & validate config in `js-core` `Config.loadFromLocalStorage` | Bug | High | S | Low — corrupt `localStorage` resets cleanly instead of crashing | Wrap `JSON.parse` in `try/catch` (matching `sdk-core`), validate plain-object shape, and add corrupt-storage unit tests | `fix/js-core-config-parse` |
| **C3** | Fix mixed-case `BASE_PATH` bypass on PostHog `/ingest` body-limit guard (`apps/web/proxy.ts`) | Bug | High | S | Low–Medium — touches `proxy.ts` / `next.config.mjs` routing | Match/normalize `BASE_PATH` + `/ingest` case-insensitively or handle `/ingest` forwarding in a guarded route handler; add proxy tests | `fix/ingest-basepath-case-bypass` |
| **C4** | Prevent `isLight()` from crashing survey/email rendering on non-hex colors | Bug | Medium | S | Medium — `colors.test.ts` explicitly asserts throwing today | Add a safe non-throwing wrapper for renderers (`styles.ts`, `preview-email-template-styles.ts`) or standardize non-throwing fallback + update tests | `fix/color-islight-render-safety` |
| **C5** | Replace `dangerouslySetInnerHTML` in `setup/(fresh-instance)/intro/page.tsx` | Improvement | Medium | S | Low — static intro copy | Use `<Trans>` or `DOMPurify.sanitize()` consistent with `translation-row.tsx` | `fix/sanitize-setup-intro-html` |
| **C6** | Remove stale `experimental.serverActions` and audit `NEXTAUTH_URL` in `next.config.mjs` | Improvement | Low | S | Low — server actions are already banned/removed | Verify no server actions exist (`api-boundary.test.ts`), remove block, check `NEXTAUTH_URL` callers | `chore/cleanup-next-config` |
| **C7** | Fix `packages/database` subpath exports (`./types/*`, `./zod/*`) so they emit built JS/types instead of raw `.ts` (`ENG-2103`) | Improvement | Medium | M | Medium — affects `vitest.integration.config.mts` and monorepo build graph | Emit compiled JS + `.d.ts` in `packages/database`, update `exports`, remove Vite alias workaround | `refactor/database-subpath-exports` |
| **C8** | Retiring legacy `"web"` survey type (`@ts-expect-error` in `lib/survey/service.ts`) & dual `questions`/`blocks` cleanup | Bug | Low | M | High — touches Prisma schema/migrations and survey serialization | Audit DB migration status, remove legacy `"web"` enum safely for rolling upgrades, drop `@ts-expect-error`; then plan `questions` removal | `refactor/retire-legacy-survey-web-type` |
| **C9** | Clean up stale test `TODO` in `lib/response/utils.test.ts` & burn down `prefer-nullish-coalescing` in `modules/survey` (55 sites) | Improvement | Medium | M | Medium — changing `||` to `??` can alter behavior on `""`, `0`, `false` | Inspect each of the 55 sites individually; fix/update `extractSurveyDetails` test | `chore/survey-lint-and-test-cleanup` |
| **C10** | Verify `valueNumber` backfill & remove `$queryRawUnsafe` fallback in `prisma-query.ts` | Improvement | Medium | M | High — breaks numeric segment filters if any DB still has unmigrated rows | Check/run backfill migration + add pre-check/monitoring before deleting fallback path | `refactor/remove-segment-number-fallback` |
| **C11** | Add standalone BullMQ worker entrypoint + startup override validation (`TODO(#1548)`) | Feature | Medium | L | Medium — touches deployment/Dockerfiles and `instrumentation-jobs.ts` | Create dedicated worker bootstrap that registers and asserts all `jobHandlerOverrides` at startup, keeping in-process mode as default/opt-out | `feat/standalone-jobs-worker` |
| **C12** | Split oversized core files (`templates.ts`, `survey/service.ts`, `organization-billing.ts`, `v3/surveys/*`) | Improvement | Low | L | Medium — wide import churn across `apps/web` | Extract cohesive sub-modules preserving barrel/public exports step by step | `refactor/split-oversized-modules` |
| **C13** | Migrate 193 raw HTML controls to shared `modules/ui/components/*` | Improvement | Low | L | Medium — potential UI/layout regressions | Migrate module by module using `formbricks/shared-ui-control` lint checks and Storybook/Playwright | `refactor/adopt-shared-ui-controls` |
| **C14** | Add CI job for Hub + Taxonomy E2E tests (`topics.spec.ts`) & evaluate `js-core` / `xlsx` / Vite 8 upgrades | Improvement | Low | L | High — CI infrastructure, preact-vite compatibility, or SDK breaking changes | Prototype Hub+Taxonomy service container in CI workflow; track `js-core` removal & Vite 8 plugin releases separately | `chore/ci-hub-e2e-and-upgrades` |

---

## 4. Risks and Challenges

- **C1 (`makeRequest` error & JSON parsing):**
  - *Solvability:* Clearly solvable.
  - *Where you could get stuck:* Existing unit tests in `packages/surveys` or `packages/js-core` might mock `fetch` returning `{ ok: false, json: async () => ... }` or assert the exact raw error object shape.
  - *Fallback:* Keep a backwards-compatible `message` field on `ApiErrorResponse` and test both `surveys` and `js-core` callers.
- **C2 (`js-core` `Config.loadFromLocalStorage`):**
  - *Solvability:* Clearly solvable.
  - *Where you could get stuck:* Determining which fields are strictly required vs. optional in legacy `TConfig` objects already stored in users' browsers (overly strict Zod validation could reset valid sessions).
  - *Fallback:* Start with `try/catch` + plain-object check (`typeof parsed === "object" && parsed !== null && !Array.isArray(parsed)`), matching `packages/sdk-core/src/lib/common/config.ts`.
- **C3 (`BASE_PATH` + `/ingest` guard bypass):**
  - *Solvability:* Clearly solvable, though Next.js matcher rules are subtle.
  - *Where you could get stuck:* `apps/web/proxy.ts` lines 255–265 warn that Next.js statically parses `config.matcher` and silently drops `config` if unsupported JS expressions (like `String.raw`) are used.
  - *Fallback:* Keep `config.matcher` a plain string literal and enforce the 16 MiB + `Transfer-Encoding` check inside an explicit Next.js route handler for `/ingest/[[...path]]` instead of relying on `next.config.mjs` rewrites + `proxy.ts`.
- **C4 (`isLight()` non-throwing behavior):**
  - *Solvability:* Clearly solvable, with a contract decision needed.
  - *Where you could get stuck:* `apps/web/lib/utils/colors.test.ts` (lines 86–87) explicitly expects `isLight("invalid-color")` to throw `"Invalid color"`. Changing `isLight` directly will break that test and any caller relying on it throwing for validation.
  - *Fallback:* Leave `isLight()` throwing for strict callers and add a safe `isLightOrDefault(color, fallback)` helper used by renderers (`styles.ts`, `preview-email-template-styles.ts`).
- **C5 & C6 (`intro/page.tsx` sanitization & `next.config.mjs` cleanup):**
  - *Solvability:* Clearly solvable.
  - *Where you could get stuck:* `intro/page.tsx` locale strings may contain `<a>` or `<strong>` tags that `<Trans>` needs to map cleanly, or `NEXTAUTH_URL` may still be referenced by legacy deployment scripts/docs.
  - *Fallback:* Use `DOMPurify.sanitize()` on `t(...)` in `intro/page.tsx`, and keep `NEXTAUTH_URL` if any external script still reads it while documenting deprecation.
- **C7 (`packages/database` subpath exports):**
  - *Solvability:* Clearly solvable, but touches build tooling.
  - *Where you could get stuck:* Circular turbo build ordering or Next.js/Vitest/Vite CJS-vs-ESM resolution differences across `apps/web`, `packages/database`, and `integration` tests.
  - *Fallback:* Revert alias changes and keep the `vitest.integration.config.mts` alias until a dedicated build refactor is tested in CI.
- **C8 (Retiring `"web"` survey type & `questions`):**
  - *Solvability:* Uncertain without inspecting live production/target DB data and rolling-upgrade guarantees.
  - *Where you could get stuck:* Removing a PostgreSQL enum value or column breaks rolling upgrades if older app containers are still running (`docs/agents/self-hosting-config.md`), and legacy templates/tests may still depend on `questions`.
  - *Fallback:* Keep the DB enum intact and normalize `"web"` → `"app"` explicitly in the Prisma-to-`TSurvey` mapper instead of using `@ts-expect-error`.
- **C9 (`prefer-nullish-coalescing` & `utils.test.ts`):**
  - *Solvability:* Clearly solvable, just careful manual work.
  - *Where you could get stuck:* Blindly replacing `||` with `??` breaks logic whenever `""` (empty string) or `0` is meant to trigger the fallback (very common in form inputs and survey styles).
  - *Fallback:* For intentional falsy fallbacks, keep `||` with an explicit inline lint disable explaining why (per `oxlint.config.ts` lines 287–289).
- **C10 (Removing segment `valueNumber` raw SQL fallback):**
  - *Solvability:* Uncertain for existing self-hosted databases unless backfill completion is guaranteed.
  - *Where you could get stuck:* If any database instance never ran the backfill script, removing the fallback silently causes numeric segment filters to return zero matches for unmigrated contacts.
  - *Fallback:* Keep the fallback behind a startup/migration check or feature flag, and add a bounded `LIMIT`/cursor or SQL join instead of unbounded `id: { in: contactIds }`.
- **C11 (Standalone BullMQ worker entrypoint):**
  - *Solvability:* Solvable, moderate architectural complexity.
  - *Where you could get stuck:* Workers import heavy `@/modules/*` code from `apps/web` (Prisma, email templates, Better Auth, env validation, `server-only` guards). Running `apps/web` code outside Next.js can hit `server-only` or tsconfig path issues (note the `NODE_OPTIONS=--conditions=react-server` pattern in root `package.json`).
  - *Fallback:* Keep the Next.js in-process worker as the default and add a startup assertion in `registerJobsWorker()` that fails fast if any expected handler override is missing.
- **C12 & C13 (Splitting large files & migrating 193 raw UI controls):**
  - *Solvability:* Solvable, high churn.
  - *Where you could get stuck:* Large PRs create constant merge conflicts with upstream Formbricks, and swapping raw HTML inputs/buttons for `modules/ui/components/*` can alter CSS/DOM selectors that Playwright tests target.
  - *Fallback:* Only refactor/split files you are already modifying for a feature or bugfix (matching `CODING_STANDARDS.md`'s rule).
- **C14 (Hub/Taxonomy CI, `js-core` removal, `xlsx`, Vite 8):**
  - *Solvability:* Uncertain / blocked on external dependencies:
    - Vite 8 is explicitly blocked upstream by `@vitejs/plugin-react` and `vite-prerender-plugin` (`pnpm-workspace.yaml` lines 37–41).
    - Hub + Taxonomy E2E requires running external container images + LLM provider mocks in CI.
    - Removing `js-core` breaks any downstream users not yet on `@formbricks/js` + `web-shell`.
  - *Fallback:* Wait on upstream Vite 8 support; keep `js-core` only for critical bugfixes (`C1`, `C2`); monitor `xlsx` advisories if migration to `exceljs` isn't justified yet.

---

## 5. Recommended Order

First, set up a working local toolchain (`pnpm`, `docker`, `pnpm install`, `pnpm lint`, `pnpm test`) on a clean branch so every change below can be verified before merging. Then execute in this order:

1. **Phase 1 — Quick, low-risk bug & security fixes (`C1` → `C2` → `C3` → `C5` → `C6`):**
   - *Reason:* All five are small, isolated changes with minimal blast radius that immediately fix real crash paths (`makeRequest`, `js-core` config), a security/DoS guard bypass (`proxy.ts`), HTML sanitization (`intro/page.tsx`), and dead config (`next.config.mjs`).
2. **Phase 2 — Render safety & survey module cleanup (`C4` → `C9`):**
   - *Reason:* Eliminates `isLight()` render crashes safely and cleans up the last 55 `prefer-nullish-coalescing` sites and stale `utils.test.ts` TODO while context on `packages/surveys` is fresh.
3. **Phase 3 — Build/type boundaries & DB/migration hardening (`C7` → `C8` → `C10`):**
   - *Reason:* Fixing `packages/database` subpath exports (`C7`) removes a known integration-test hack (`ENG-2103`). `C8` and `C10` require inspecting migration history and rolling-upgrade safety, so they belong after local tests and DB tools are running.
4. **Phase 4 — Operational scalability (`C11`):**
   - *Reason:* Separating BullMQ workers from the Next.js server requires careful bundling/runtime testing (`server-only`, `react-server` conditions, Docker entrypoint updates) and benefits from clean DB/build boundaries first.
5. **Phase 5 — Incremental long-term refactors (`C12` → `C13` → `C14`):**
   - *Reason:* Splitting 100 KB+ files, migrating 193 UI controls, and upgrading Vite 8 / retiring `js-core` / adding Hub CI are high-churn or upstream-blocked tasks best done incrementally alongside feature work rather than in one risky sweep.

---

## 6. Plan Location & Git Workflow

- This analysis is saved in `ANALYSIS.md` on branch **`docs/analysis`** (branched from `upgrade/base`, leaving `main` completely untouched).
- Each item in Section 3 should be implemented on its own dedicated branch created from `upgrade/base` (using the suggested branch names), tested locally, and merged via PR review.
