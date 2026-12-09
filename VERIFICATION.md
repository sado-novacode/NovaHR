# VERIFICATION.md — NovaHR v1.9.0 — PART 2 (application layer, security, API, photo pipeline)

**Date:** 2026-11-25
**Workspace:** `work/part2/novahr` (restored from the verified PART 1 checkpoint before any change)
**SDK:** .NET 10.0.404 · PostgreSQL **17.12** local verification cluster (127.0.0.1:5433, user `novahr`)
**Honesty note:** the verification cluster was rebuilt this session from Debian `postgresql-17`
17.12 binaries (identical major.version to the PART 1 evidence) after a bundled PG 16.2 image proved
unable to load `btree_gist`. Only sandbox-local databases were touched; no production DB exists here.

## 1. Gate results (real outputs — files under `evidence/`)

| # | Gate | Result | Evidence file |
|---|---|---|---|
| 1 | `dotnet build NovaHR.slnx` | 0 errors (10 pre-existing nullable warnings) | `p2-final-backend-build.txt` |
| 2 | `dotnet test` | **121/121 pass** (49 baseline + 72 new) | `p2-final-backend-tests.txt` |
| 3 | frontend `tsc -b` | exit 0 | `p2-final-frontend-tsc.txt` |
| 4 | frontend `vitest run` | **104/104 pass** (8 files) | `p2-final-frontend-tests.txt` |
| 5 | frontend `vite build` | success; bundle refreshed in `src/NovaHR.Api/wwwroot` | `p2-final-frontend-build.txt` |
| 6 | `dotnet run --seed --force` on clean PG 17.12 | migration `DossierV2Part2AuditPhoto` applied; 5000 Iraqi dossier records + children + avatars seeded | `p2-seed-run.txt` |
| 7 | API runtime battery — 21 checks | **all PASS**, 0 console errors in the API log | `p2-api-battery-output.txt`, `p2-api-battery.log` |
| 8 | staged import / division import / reveal audit | all green | `p2-staged-import-output.txt` |
| 9 | file-completeness proof vs PART 1 archive | PASS — 294/297 present; 1 deleted per §9.1; 2 superseded build artifacts | `p2-file-completeness-proof.txt` |

## 2. Runtime battery — what each check proves (spec mapping)

| Check | Spec | Proof |
|---|---|---|
| GET /persons/schema (admin) | §6 | schema JSON: 12 sections, sectId rule present |
| schema for Viewer | §10.3 | every returned field tier = T1 (T2–T4 omitted — not frontend hiding) |
| GET /persons/{id} (admin) | §12 | `dossierSections` nested projection with values |
| Viewer detail T3 masking | §10.4 | mother names returned only masked (`***` + last 3) |
| PUT sections/personal (admin) | §12 | section write persisted (height/eyeColor) |
| Specialist PUT central_orders field | §10.7 | 403 — no `dossier.write.central` |
| Unknown field in payload | §10.7 | 403 `FORBIDDEN_FIELDS` with the field listed |
| Central writes section 11 | §10.3 | allowed (write.central) |
| submit → verify → seal-blocked (missing §11) → reopen(reason) → resubmit → central §11 write → seal | §7/§6.2 | full lifecycle incl. structured `{section,field,code,params}` errors and Section-11-only-at-seal |
| Specialist verify | §10.2 | 403 (no `dossier.verify`) |
| checklist / print / export / templates | §12 | 200s with correct shapes; print audited |
| admin-divisions list | §4.5 | exactly 18 governorates |
| photo upload → variants → thumb fetch (JPEG) | §11 | three variants stored; streamed thumb is JPEG |
| viewer photo upload | §10.2 | 403 (no `dossier.photo.write`) |
| console errors in API log | — | 0 |

## 3. Staged import & divisions (§12)

- Template download → fill (ClosedXML-written fixture) → `POST /persons/dossier-import`:
  SHA-256 batch created, rows validated (valid/invalid/duplicate), **same-file re-upload → 409** (BR-8).
- `POST /persons/dossier-import/{id}/apply`: transactional upsert; imported person
  (`99050 — بروان كريم صالح العُبيدي`) visible via `GET /persons` with the four-part name.
- `POST /admin-divisions/import`: districts created under seeded governorates;
  `GET /admin-divisions?parentId=` returns the cascading children.

## 4. Audit (§10.4/§10.6)

- `reveal=true` on `GET /persons/{id}` writes a `DossierReveal` row (user/person/section/time/IP).
- T3/T4 profile reads write `DossierRead` rows; both filterable via `/audit/logs?action=…`
  and by person via the new `parent_entity_id` link (`/audit/logs?personId=…`).
- Interceptor-level T3 masking is unit-tested (`AuditMaskingTests`) — spouse names, identity
  document numbers and mother names never appear unmasked in audit diffs.

## 5. Test inventory (§13 mapping)

| Spec area | Tests |
|---|---|
| Schema integrity + Arabic/Persian labels | `DossierSchemaTests` (9 tests) |
| Sensitivity tiers + permission matrix | `DossierPermissionMatrixTests` (6) |
| Conditional rules / draft vs final / spouse rules / duplicates / doc-number config / Section-11-at-seal | `DossierValidatorTests` (18) |
| Error-code contract | `DossierErrorCodeContractTests` (3) |
| TextNormalizer (§9.2) | `TextNormalizerTests` (7) |
| Photo pipeline: magic bytes, size, variants, EXIF strip | `PhotoPipelineTests` (8) |
| Audit T3 masking | `AuditMaskingTests` (10) |
| Import templates (dossier/divisions/export) | `ImportTemplateTests` (3) |
| Migration structure (parent link, archives, variants) | `MigrationBackfillStructureTests` (2) |
| Document-number rules (replaces deleted Iranian-NID tests, §0.8) | `DocumentNumberRuleTests` (3) |
| Migration backfill (PART 1, still green) | pre-existing suites (49 baseline tests) |
| Staged import / error-code contract / search — runtime | API battery + staged-import script |

Total: **121 backend tests green; 104 frontend tests green** — no test weakened or skipped (§0.8).

## 6. Environment notes

- .NET SDK 10.0.404 re-provisioned this session (sandbox recycle had stripped the runtime host);
  NUGET_PACKAGES local cache at `work/part2/nuget-packages`.
- `SkiaSharp` native assets verified by a runtime probe (encode/decode round-trip) inside the test run.
- Seed runtime ≈ 2 min for 5000 persons incl. 15 000 avatar files (one-time demo action, `--seed --force`).

---

# VERIFICATION.md — PART 3 (complete bilingual system, FormField v2, layout contract) + completion addendum

**Date:** 2026-11-26 (first checkpoint) + 2026-11-26 (completion addendum)
**Workspace:** `work/part3/novahr` (restored from the verified PART 2 checkpoint before any change;
the completion addendum resumed from the verified PART 3 checkpoint — SHA256 verified before any change)
**SDK:** .NET 10.0.404 (re-provisioned after a sandbox recycle stripped the runtime host — same
package versions restored from the NuGet cache + registry; nothing version-changed)

## 1. Gate results — first PART 3 checkpoint (evidence `p3-final-*`)

| # | Gate | Result |
|---|---|---|
| 1 | backend build | 0 errors |
| 2 | backend tests | 125/125 (121 + 4 §14.5 UiLanguage/template tests) |
| 3 | frontend `tsc -b` | exit 0 |
| 4 | frontend vitest | 119/119 (104 + scanner + parity + calendar 46 + stress×8 + layout harness×2) |
| 5 | frontend vite build | success, bundle refreshed in Api wwwroot |
| 6 | layout-lint L1/L2/L4 | OK — 0 violations (CLI runs inside vitest as well) |
| 7 | AST scanner §14.4 | 0 un-dictionaried Persian/Arabic literals in src (documented allowlist) |
| 8 | parity §14.4/§14.6 | identical key sets (1,406/1,406) + identical placeholders + 12 paper-form labels pinned |

## 2. Gate results — completion addendum (evidence `p3-full-*`)

| # | Gate | Result |
|---|---|---|
| 1 | backend build | 0 errors, 0 warnings |
| 2 | backend tests | **131/131** (+6 UiTitlesTests: fa defaults, ar switch, server-contract alignment, LookupTitle fallback, stable-fa audit titles, export vocabulary) |
| 3 | frontend `tsc -b` | exit 0 |
| 4 | frontend vitest | **123/123** (+4 FieldGroup DOM-contract tests) |
| 5 | frontend vite build | success |
| 6 | layout-lint | OK — 0 violations |

## 3. What the addendum verified beyond the gates

- **§14.6 GLOSSARY.md** exists with Term/Persian/Arabic/Notes per entry; machine translations
  flagged `needs native review`; the 12 dossier-section labels pinned (parity test) — regenerated
  from the dictionaries so code and glossary cannot drift.
- **§15.5 FieldGroup** — legend/aria wiring + span/min-width classes unit-tested; grid collapse
  behavior documented for browser QA (jsdom cannot render layout).
- **§14.5 deep backend** — `UiTitles` bilingual resolution (14 enum types), additive
  `LookupDto.TitleAr/TitleFa` + resolved `Title`, persons Excel export bilingual (fa restored to
  Persian — repair of the interrupted run's half-Arabic state), import preview tones by stable
  code, audit detail records stable-fa. Arabic wording is asserted against the frontend
  `server-contract.ts` arrays by `UiTitlesTests` — the two sides cannot drift silently.
- **Environment honesty**: the sandbox recycled between sessions — dotnet SDK 10.0.404 was
  re-provisioned and frontend `node_modules` re-installed from the unchanged dependency set
  (`npm install`; no dependency added/removed — package manifest untouched except the recorded
  `lint:layout` script from the first PART 3 run). A stale NuGet cache (two packages missing their
  nuspec) was replaced with a fresh full restore; no version changed.

## 4. Remaining documented limits (carried into PART 4)

- API error MESSAGE strings stay Persian server-side (K12) — titles/status/lookups are localized.
- hijri is display-only (K13); dossier UI itself is PART 4.
- Browser-level bidi/layout QA checklist (K15) accompanies the PART 3 report.

## 5. PART 4 §20 runtime battery — verified (this pass)

Environment rebuilt honestly in this session: portable PostgreSQL **17.12** (Debian binaries,
no root needed), .NET SDK **10.0.404** re-provisioned, seed `--seed --force` (5000 dossiers,
223,330 attendance rows, 126 units). API served the production frontend bundle from `wwwroot`
(single origin 127.0.0.1:5000 — the deployment topology).

| Check | Result | Evidence |
|---|---|---|
| Backend build / tests | 0 errors / **131/131** | gates/p4r-backend-*.txt |
| Frontend tsc / vitest / build / layout-lint | exit 0 / **123/123** / success / OK | gates/p4r-frontend-*.txt |
| Screenshots fa×ar × classic×premium × 1440/1024/768/390 | **130 shots** (8 screens/tour + login) | battery-fa/ar.json, shots/ |
| Console errors / page errors / HTTP≥400 / off-origin | **0 / 0 / 0 / 0** (fa; ar identical; 1 benign ERR_ABORTED during login nav) | battery-*.json |
| html lang/dir per mode | fa→fa/rtl, ar→ar/rtl on every screen | battery-*.json domScan |
| Bilingual proof | fa sidebar Persian-only; ar sidebar Arabic-only (`نووا HR` vs `نوفا HR`) | sidebar-fa.txt / sidebar-ar.txt |
| ar-mode Persian residue | **digits: eliminated** (was 16/16 screens → 0); remaining letters traced to Persian **seed data** (unit names/positions/user names — DB values, no TitleAr by design; flagged CONFIRM) | battery-ar.json + ar-residue-diag output in README |
| §18 staged import e2e | template download → fill → stage (9 rows; bad marital code + bad date + unknown docType rejected with localized errors) → apply **applied=2 skippedInvalid=4** → DB 5000→5002; same errors in **Persian** with `X-UI-Language: fa` | import-*.json, dossier-battery-filled.xlsx |
| Dashboards fa+ar | executive/analytical **200** after D24 (were 500 on real data) | api-samples/ |
| Classic fidelity vs v1.8 | inner pages **6.6–8.2%** changed px; dashboard 18.9/24.9% (planned §16.3 widgets) | fidelity-diff.json |

Reproduce: `evidence/runtime/tools/` (env-up.sh → battery-20.mjs fa|ar → import battery → fidelity-diff.mjs),
see `evidence/runtime/README.md`.
