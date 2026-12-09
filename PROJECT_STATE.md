# PROJECT_STATE.md — NovaHR v1.9.0 Dossier V2

**Current version:** 1.9.0 (in progress — controlled 4-part upgrade from v1.8.1)
**Current part:** PART 4 of 4 — **code complete, gates green, §20 runtime battery EXECUTED** (awaiting client review/dissolution of the PART 4 gate)
**Input baseline:** `NovaHR-v1.8.1-stage2-premium-full.tar` — SHA256
`3f42c13e713c242df2a61cebf7aaceb6a410d3be554e034027e61837369f066a`
**Latest checkpoint:** `NovaHR-v1.9.0-dossier-v2-part4-final-checkpoint.tar.gz` (see `.sha256` beside it)
**PART 3 checkpoint (superseded, kept):** `NovaHR-v1.9.0-dossier-v2-part3-checkpoint.tar.gz`
**PART 2 checkpoint (superseded, kept):** `NovaHR-v1.9.0-dossier-v2-part2-checkpoint.tar.gz`
**PART 1 checkpoint (superseded, kept):** `NovaHR-v1.9.0-dossier-v2-part1-checkpoint.tar.gz`

A new session MUST resume from this file + the latest checkpoint. Do not restart completed parts.

---

## Completed work (PART 1 — inventory, domain model, database, migration, seed foundation)

1. **Phase 0 inventory** (spec §2): full baseline recorded before any change —
   backend build 0 errors / 31 tests pass / frontend tsc 0 errors / 104 vitest tests pass /
   production build success (evidence files archived under `evidence/part1/`). Inventory of all legacy-field usages, endpoints/DTOs,
   import/export dependencies, photo/file storage, org/assignment services documented in
   `docs/DOSSIER-V2-PLAN.md` §1.
2. **Domain model** (spec §3–4): Person evolved per §4.1 (StatisticalNumber, four-part name + laqab,
   physical attributes, mother's name, spouses via child table, education/ethnicity/religion/sect,
   DossierStatus, CompletenessPercent, RowVersion xmin, LegacyData JSONB). Nine new entities:
   PersonSpouse, PersonIdentityDocument, PersonAddress, AdministrativeDivision, PersonEmployment,
   PersonBeneficiary, PersonMilitaryBackground, PersonCentralOrders, DocumentRequirement.
   LookupValue extended with TitleAr/TitleFa/IsOther/Metadata JSONB. UnitType extended with
   Formation/Battalion/Company/Platoon/Squad (append-only, no renumbering).
3. **Migration** (spec §5): NEW migration `20261125212957_DossierV2Foundation` (InitialCreate
   untouched). Backfills PersonnelCode→StatisticalNumber, FirstName→GivenName, LastName→Laqab,
   Kunya→FatherName, FullName recomputed, MembershipStatus/ChildrenCount→LegacyData JSONB,
   identifiers→person_identity_documents, address/phone→residence person_addresses. Legacy columns
   dropped after backfill. Down() re-creates legacy schema (data not restored — rollback documented
   as backup restore). EF's wrong auto-renames (first_name→great_grandfather_name etc.) were detected
   and rewritten explicitly.
4. **Seed foundation** (spec §4.5/4.12/8, idempotent): 18 Iraqi governorates (CONFIRM WITH CLIENT),
   8 DocumentRequirement rows (Section 12 checklist — discrepancy "six groups" flagged), all lookup
   categories with Code/TitleAr/TitleFa (Education 10, Ethnicity 8, Religion 3, Sect 2, EmploymentType
   7 with business-rule metadata flags, BeneficiaryRelationship 5, MembershipType 2,
   MilitaryServiceStatus 3, FinalServiceStatus 6, ServiceCategory intentionally EMPTY), bilingual
   labels added to existing TransferReason/AttendanceStatus/MaritalStatus/MembershipStatus lookups,
   small fictional military-unit tree (Formation→Squad). `--seed` on an existing/upgraded DB now runs
   the idempotent foundation seeds (so upgraded production DBs get the foundation without touching data).
5. **Application-layer compatibility** (spec §0.5/§5-plan): JSON contract preserved — `personnelCode`
   backed by StatisticalNumber, `firstName/lastName/kunya` mapped to GivenName/Laqab/FatherName,
   `childrenCount`/`membershipStatus*` served from LegacyData on detail (list column returns null —
   documented gap). Additive detail fields: statisticalNumber, givenName, fatherName, grandfatherName,
   greatGrandfatherName, laqab, birthPlace, bloodGroup, rhFactor, motherFullName, dossierStatus,
   completenessPercent. All other modules switch to StatisticalNumber with unchanged DTO names.
6. **Pre-existing bug found and fixed** (honest-discovery note): PUT /persons/{id} with identifiers and
   the personnel-import path crashed with `DbUpdateConcurrencyException` in **v1.8.1 as well** —
   reproduced on the pristine archive (500). Root cause: navigation-collection `Add` of a child whose
   PK is pre-set (BaseEntity initializer) gets attached as Modified after PersonId fixup → UPDATE on a
   non-existent row. Fixed with explicit `DbSet.Add`/`RemoveRange` in PersonService.UpdateAsync and
   PersonnelImportService.ApplyAsync. Evidence: `evidence/api-battery-output.txt` (PUT 200) and
   pristine-500 transcript in the PART 1 report.

## Decisions taken (documented, none silent)

- D1: `CentralEntryDate`/`OriginalServiceStartDate` **kept** (spec §4.1 allows) — DashboardService and
  OrgService still compute service years from them. Derivation from CommencementOrderDate is PART 2.
- D2: `Address`/`Phone` legacy columns **kept** (not in §4.1 removal list; dashboard completeness widget
  reads them); migration backfills structured residence `PersonAddress` rows; consolidation in PART 2.
- D3: `PersonIdentifier` **kept functional in PART 1** while the new `PersonIdentityDocument` exists and
  is backfilled; the API/form/import switch and legacy-table removal are scheduled PART 2 (staged
  dependency per spec "prepared earlier, completed later, documented").
- D4: JSON contract names preserved for the legacy frontend (compat table in DOSSIER-V2-PLAN §5);
  full schema-driven API redesign is PART 2 §6/§12.
- D5: Search strategy = normalized-vector ILIKE (existing offline-safe pattern); pg_trgm NOT required
  (spec §4.13 fallback used, documented).
- D6: **8** DocumentRequirement rows seeded although §4.12 says "six groups" (Section 12 lists 8;
  superset seeded) — flagged CONFIRM WITH CLIENT.
- D7: EF rename heuristics overridden with explicit migration ops + raw-SQL backfill ordering
  (AddColumns → backfill → NOT NULL/unique/index → drop legacy).
- D8: RowVersion = PostgreSQL `xmin` via EF IsRowVersion() — no schema change, optimistic concurrency.

## Entities and endpoints created or changed

- Entities changed: Person (§4.1), LookupValue (§4.6); new: PersonSpouse, PersonIdentityDocument,
  PersonAddress, AdministrativeDivision, PersonEmployment, PersonBeneficiary, PersonMilitaryBackground,
  PersonCentralOrders, DocumentRequirement.
- Endpoints: **no new endpoints** in PART 1 (API surface unchanged by design; schema/section endpoints
  are PART 2). Internal DTO shapes: additive fields on PersonDetailDto; list membership column null.

## Database changes

- Migration `20261125212957_DossierV2Foundation` — see §3 above and
  `database/scripts/verify-migration.sql` for the real verification output (captured in evidence).
- Verified on local PostgreSQL 17.12: fresh-install path (empty→migrate→seed) AND upgrade path
  (pristine v1.8.1 seed → migrate → backfill proof: 5000/5000/5000 mappings, 0 duplicate
  StatisticalNumbers, 0 orphans). `Down()` reversion tested. **No production database was touched.**

## Files changed

See `MANIFEST.md` (12 added, 18 modified, 0 deleted; 272 original files verified intact).

## Test/build status (PART 1 gate — real outputs)

| Gate | Result | Evidence file |
|---|---|---|
| `dotnet build NovaHR.slnx` (SDK 10.0.404) | 0 errors, 9 warnings (pre-existing nullable warnings) | evidence/final-backend-build.txt |
| `dotnet test` | 49/49 pass (31 baseline + 18 new PART 1 tests) | evidence/final-backend-tests.txt |
| frontend `tsc -b` | exit 0 | evidence/final-frontend-tsc.txt |
| frontend `vitest run` | 104/104 pass | evidence/final-frontend-tests.txt |
| frontend `vite build` | success (served bundle refreshed in Api wwwroot) | evidence/final-frontend-build.txt |
| migration applied (local PG 17.12) | fresh path + upgrade path + Down() verified | evidence/verify-migration-output.txt, verify-migration-backfill-proof.txt |
| API runtime battery | login/list/detail/PUT/create/conflict-conflict/5 module endpoints/search — green, zero console errors | evidence/api-battery-output.txt |

## Current part status

**PART 1: DONE** (every completion-gate item satisfied with real outputs; see report for two
environment notes: sandbox lacks the client's production DB — migrations were verified on a local
PostgreSQL 17.12 verification cluster only; no client-side deployment was performed by design).

## Known issues / limitations

- K1: Persons-list "membership status" column now empty (entity field removed; value survives in
  LegacyData and is served on the detail endpoint). Frontend dossier redesign replaces this screen in
  PART 2/4 — documented UI gap, not data loss.
- K2: Legacy form still posts firstName/lastName/kunya/childrenCount/membershipStatusId — mapped
  behind the scenes; the real dossier form is PART 4.
- K3: `SearchVector` of migrated rows is not re-normalized by the migration (old normalized value
  preserved, still matches name+code+identifiers); recalculated on every save; full TextNormalizer
  switch is PART 2 §9.2.
- K4: 9 pre-existing CS nullable warnings remain (same as baseline's 11 — 2 eliminated by the rewrite).
- K5: `GET /persons/export` endpoint does not exist yet (404) — PART 2 §12 requirement, unchanged from
  baseline.

---

# PART 2 — Application layer, security, API and backend verification (spec §6–13) — DONE

## Completed work

1. **Schema-driven dossier** (§6): the single backend schema definition `src/NovaHR.Application/Dossier/DossierSchema.cs`
   (12 sections, 70+ fields with Arabic/Persian labels, hints, bounds, sensitivity tiers, grid span,
   declarative visibleWhen/requiredWhen rules, repeating spouse group, typed document attributes) powers
   `GET /persons/schema`, the permission-filtered nested projection in `GET /persons/{id}`, section writes,
   completeness %, Excel template, print payload and documentation — no duplicated field lists.
2. **Conditional rules** (§6.1): sect ⇔ Religion=Muslim (lookupCode rule), Other→free text pairs
   (lookupIsOther), spouses = WivesCount ≤ 4 with name+employment per row, employment-type rules driven by
   lookup Metadata flags (requiresRetirementNumber / requiresMinistry / requiresLetters), housing and
   other-body-affiliation optional.
3. **Draft vs final** (§6.2): drafts save any subset (minimum: StatisticalNumber + GivenName);
   submit runs the full rule set returning structured errors `{section, field, code, params}` (+ fuzzy
   warnings); Section 11 requireds apply only at Seal and only with the central role.
4. **Lifecycle** (§7): Draft→Submitted→Verified→Sealed via POST submit/verify/seal; reopen with mandatory
   reason (verify-permission for Verified, seal-permission for Sealed) → Draft + audit. Sections lock at
   Verified/Sealed; Section 11 writable only by dossier.write.central. Status shown in list, profile, print.
5. **Security** (§10): new role `CentralAdministration` (append-only enum value 5); 12 code-defined
   permissions with the spec role matrix; enforcement in service/projection layer (DTO never carries
   unreadable data — proven by runtime battery); T3 masked by default (`***`+last 3) with audited reveal;
   T3/T4 reads audited (`DossierRead`); forbidden writes → 403 `FORBIDDEN_FIELDS` with the field list;
   exports exclude T3/T4 without `dossier.export.restricted` and are audited; AuditInterceptor links child
   entities to the person (`ParentEntityId` + index, migration `DossierV2Part2AuditPhoto`) and masks T3
   values in diffs (`AuditMasking`, unit-tested); `/audit/logs?personId=` filter.
6. **Photo pipeline** (§11): backend — magic bytes (JPEG/PNG/WebP), 8 MB cap, ≥450×600, SkiaSharp
   re-encode to JPEG without EXIF, three variants (96×128/240×320/600×800), random stored names,
   PhotoUpdatedAt, audit, authorized variant streaming, replace/clear with archive for audit,
   admin-only purge; frontend — `PhotoEditor` (3:4 crop frame, drag pan, zoom slider+wheel, rotate 90°,
   live canvas preview, optional webcam with graceful fallback, client-side canvas downscale, no new
   packages) wired into the profile header.
7. **API** (§12): all required endpoints implemented and documented in docs/04-API.md §11 — schema,
   sections PUT, submit/verify/seal/reopen, photo (upload/delete/stream/purge), print, checklist,
   documents-with-RequirementCode, admin-divisions (+template, +import), dossier import template +
   staged import, persons export (fixes the K5 gap). Other module contracts untouched.
8. **Validation** (§9): NationalIdValidator deleted (spec §9.1) with configurable per-document-type rules
   from SystemSetting (`dossier.docnum.<type>`); `TextNormalizer` (§9.2) replaces PersianNormalizer for
   person SearchVector and search input (store mode never mutates display text); ISO dates for the new
   person contract (§9.3); spec bounds (§9.4); exact SN / (DocType,Number) duplicate hard errors and
   fuzzy name+mother+birth warnings (§9.5).
9. **Seeds** (§8): 5000 fictional Iraqi dossier records (Arabic four-part names, all 7 employment types,
   Draft/Submitted/Verified/Sealed distribution, with/without spouses, fictional document numbers,
   structured residence addresses on the 18 seeded governorates, neutral programmatically generated
   avatar photos — three files per person) replaced the Iranian demo set; `central` demo user
   (CentralAdministration) added; existing demo accounts kept; ServiceCategory deliberately empty.
10. **Tests** (§13): 72 new unit tests (121 total, all green) covering schema integrity, bilingual labels,
    tiers/permission matrix, conditional rules, draft vs final, spouse rules, doc-number configuration,
    duplicates (exact+fuzzy), forbidden-fields contract, Section-11-at-seal, TextNormalizer, photo
    pipeline (magic bytes/size/variants/EXIF strip), audit masking, templates, migration structure and
    the error-code contract. Runtime proof on top: 21-check API battery + staged-import/division-import/
    reveal-audit script (see VERIFICATION.md).

## Decisions taken (documented, none silent)

- D9: T4 (Section 11) READS are gated by `dossier.write.central` (the 12-permission list has no
  separate read.central; central+admin hold write.central). Documented in DossierPermissions.
- D10: CentralAdministration additionally gets photo/export/print/reveal as a consequence of
  "all read" — flagged CONFIRM WITH CLIENT in docs/04-API.md.
- D11: Civil-status identity document is the only final-required document section; the other document
  sections are optional — flagged CONFIRM WITH CLIENT.
- D12: Section 11 requireds = appointmentApprovalNumber + commencementOrderNumber (finalStatusOrder*
  optional) enforced only at Seal — flagged CONFIRM WITH CLIENT.
- D13: reopen from Verified needs dossier.verify, from Sealed needs dossier.seal; reopen target = Draft.
- D14: Fuzzy duplicates warn (do not block) submission — permissive default per §1.6 philosophy.
- D15: SkiaSharp (MIT) chosen for image re-encoding: ImageSharp ≥3.2 requires a paid license and
  3.1.x carries unpatched high-severity advisories. Justified in MANIFEST.md (offline, no CDN).
- D16: Demo avatars: neutral programmatically generated solid-tone images (no face simulation).

## Database changes

- NEW migration `20261125231757_DossierV2Part2AuditPhoto` (InitialCreate and DossierV2Foundation
  untouched): `audit_logs.parent_entity_id` + index, `person_photo_archives` table, `persons.photo_variants`
  JSONB. Applied to the local PG 17.12 verification cluster only; no production database touched.
- NOTE (environment honesty): the verification cluster was rebuilt this session from Debian
  `postgresql-17` 17.12 binaries (same major/version as the PART 1 evidence) — the first attempt with a
  bundled PG 16.2 failed on `btree_gist` and was replaced before any migration ran.

## Files changed

See MANIFEST.md (17 added source files, 27 modified, 1 deleted with reason).

## Test/build status (PART 2 gate — real outputs, evidence files under evidence/)

| Gate | Result | Evidence |
|---|---|---|
| `dotnet build NovaHR.slnx` (SDK 10.0.404) | 0 errors | p2-final-backend-build.txt |
| `dotnet test` | 121/121 pass (49 baseline + 72 new) | p2-final-backend-tests.txt |
| frontend `tsc -b` | exit 0 | p2-final-frontend-tsc.txt |
| frontend `vitest run` | 104/104 pass | p2-final-frontend-tests.txt |
| frontend `vite build` | success (bundle refreshed in Api wwwroot) | p2-final-frontend-build.txt |
| API battery (21 checks) | all PASS — schema filtering, masking, sections write, forbidden fields 403, lifecycle Draft→Submitted→Verified→(Seal blocked)→reopen→central-write→Sealed, checklist, print, export, templates, photo pipeline (upload/variants/JPEG/403-for-viewer), console errors 0 | p2-api-battery-output.txt |
| staged import + division import + reveal audit | all green (SHA-256 duplicate guard 409, upsert idempotency, cascading divisions endpoint, DossierReveal/DossierRead audit rows) | p2-staged-import-output.txt |
| file completeness | PASS (297 PART 1 files: 294 present, 3 documented: 1 deleted per §9.1 + 2 superseded build artifacts) | p2-file-completeness-proof.txt |
| migration applied (PG 17.12) | fresh path verified via `dotnet run --seed --force` | p2-seed-run.txt |

## Current part status

**PART 2: DONE** — every completion-gate item satisfied with real outputs.

## Known issues / limitations

- K6: the dossier FORM UI (schema-driven rendering) and the full profile redesign are PART 4; the
  current frontend consumes the photo pipeline and status display only.
- K7: fuzzy-duplicate warnings are returned by submit and stored nowhere; the pre-submission warning
  surface in the UI arrives with the dossier UI (PART 4).
- K8: photo archive purge is exposed API-only (admin) until the dossier UI lands.
- K9: 10 pre-existing CS nullable warnings unchanged (same set as baseline).
- K10: `GET /persons` list membership column remains null (PART 1 known gap K1) until the dossier UI.

## Exact next step

**PART 3** — complete bilingual system, translation, typography, layout foundation, responsive behavior
and layout testing infrastructure (spec §14–§15) — **only after explicit client approval**.
Resume from this file + `NovaHR-v1.9.0-dossier-v2-part2-checkpoint.tar.gz`.

---

# PART 3 — complete bilingual system (fa/ar), FormField v2, layout contract + lint + harness (DONE)

## Completed work (PART 3 — spec §14–§15, string extraction to the last literal)

1. **Language infrastructure (§14.1)**: `stores/lang.ts` (fa default — CONFIRM WITH CLIENT, documented),
   persisted preference, `<html lang dir>` sync in `main.tsx`, `LanguageSelector` in the header and an
   explicit two-button variant on the login page.
2. **Bilingual rendering core (§14.3)**: Tier A/B/C policy coded in `lib/i18n/index.tsx` —
   Tier A (nav/labels/columns/KPI/chart titles) renders fa + smaller muted Arabic in parentheses
   (`.bi-alt` class, bidi-safe `<bdi>`), ar renders Arabic only; Tier B (buttons/toasts/placeholders/
   validation/aria) single-string via `t()`; Tier C (names/addresses/units) renders untouched.
   System setting `ui.bilingual.enabled` (default true) gates the secondary render — read from server
   settings in AppLayout. Labels wrap, never truncate (§15.3).
3. **String extraction (§14.4)**: EVERY Persian/Arabic literal extracted to the dictionaries —
   **AST scanner test enforces zero un-dictionaried literals in src** (StringLiteral /
   NoSubstitutionTemplateLiteral / JsxText). Dictionaries: `fa.ts` / `ar.ts`, identical key sets
   (~1,480 keys) with identical placeholders — **parity-tested**. Session honesty: the interrupted
   bulk-edit batch of the previous session was fully repaired first; every gate below is a real
   post-repair run.
4. **Language-aware API (§14.5)**: frontend sends `X-UI-Language` on every request; backend
   `UiLanguageMiddleware` reads it into an ambient `UiLanguage` (AsyncLocal); the three import
   templates (personnel/attendance-daily/attendance-monthly) switch sheet names + headers + example
   rows to Arabic in ar mode, and template download filenames are localized. API **error message**
   localization (all exception strings) is NOT in this part — see K12.
5. **Dossier paper-form parity (§14.6)**: the 12 section labels in `ar` are pinned by test to the
   official Iraqi paper form wording.
6. **Digit services (§14.7)**: `lib/digits.ts` — per-language default digit style (fa→Persian, ar→Latin;
   documented CONFIRM WITH CLIENT), shared `toDisplayDigits`; ECharts tooltips/labels render via the
   same service (`faDigits` map moved to the EChart infra file, allowlisted).
7. **Triple calendar (§14.8)**: `lib/dual-calendar.ts` — gregorian/jalali/**hijri (islamic-umalqura,
   offline Intl)** cycle; internal representation stays ISO-gregorian; conversion via jalaali-js with
   round-trip validation; Iraqi/Shami Gregorian month names in ar mode; hijri is display-only —
   hijri date ENTRY is documented for PART 4 (CONFIRM WITH CLIENT).
8. **FormField v2**: `label: string | ReactNode` (accepts `<Bi/>`), localized required-suffix for
   screen readers, ARIA wiring unchanged, stacked/horizontal layouts preserved.
9. **Layout contract + lint + harness**: `lib/layout-contract.ts` documents L1 (labels wrap, never
   truncate) / L2 (logical direction classes only — ps/pe/ms/me/start/end; physical pl/pr/ml/mr/
   text-left/right banned) / L4 (no fixed h-* on bilingual labels); `scripts/layout-lint.mjs` enforces
   them over src (AST-based, documented allowlists); `layout-contract.test.ts` runs the CLI inside
   vitest so CI enforces the contract. `npm run lint:layout` = clean (6 initial violations fixed:
   2 truncate-on-role-label, 3 fixed-height→min-h, 1 pr-0→pe-0).
10. **Stress fixtures (§15.9)**: `stress-fixtures.ts` (mixed-direction strings, very long labels,
    mixed digits, invisible bidi marks, brace-y params) + `stress-i18n.test.ts` on the i18n core;
    browser-level bidi rendering QA checklist documented in the PART 3 report.

## Completed work (PART 3 completion addendum — the three items the first checkpoint still lacked)

11. **Glossary (§14.6)**: `docs/GLOSSARY.md` generated from the runtime dictionaries + the server
    title mechanism — 1,406 UI entries (36 namespaces) + 54 server-side enum titles + 12 Excel
    export vocabulary rows; every machine-produced translation marked `needs native review`;
    the 12 dossier-section labels marked paper-form-pinned (parity-test-enforced). Reproducible:
    `scripts/glossary-gen.mjs`.
12. **FieldGroup (§15.5)**: `frontend/src/components/form/FieldGroup.tsx` — tinted container,
    legend (string | `<Bi/>`) with `aria-labelledby`, internal auto-fit grid (collapses to one
    column on narrow containers), schema spans via `FieldGroupItem` (`span={1..6|'full'}`, wired
    to the §15.5 min-width classes text 220/name 160/date 200/number 140/select 220px) — ready
    for the PART 4 schema-driven form (`DossierSchema.gridSpan`). 4 DOM-contract tests.
13. **Deep §14.5 backend localization**: new `UiTitles` mechanism REPLACES the hardcoded
    PersianTitles/DossierStatusTitles/UserRoleExtensions mappings — enum titles (14 types incl.
    UserRole) resolve per `X-UI-Language`; Arabic strings byte-aligned with the frontend
    `server-contract.ts` arrays (unit-tested). `LookupDto` gained additive `TitleAr`/`TitleFa`
    and its `Title` resolves per language. The persons Excel export (headers/sheet/status cells)
    is bilingual — repairing the interrupted run's half-Arabic header state. Import preview
    rows carry localized status titles AND the frontend now matches tones by the stable
    `RowValidationStatus` code (SERVER_ROW_* string contract removed). Language change invalidates
    React Query so server-resolved titles refetch.

## Decisions taken (documented, none silent)

- D17: bilingual rendering is **frontend-composition** (fa primary + ar secondary in parentheses for
  Tier A in fa mode; ar mode is Arabic-only) — no per-row DB values changed.
- D18: ar default digit style = Latin (Western) digits, fa = Persian digits — in-code default,
  CONFIRM WITH CLIENT (§14.7 explicitly flagged this decision to the client).
- D19: hijri = umalqura via `Intl` (offline, no dependency); entry grid stays jalali/gregorian in
  this part (documented PART 4 item).
- D20: scanner allowlist is **explicit and documented** (i18n dictionaries, dev showcase, stress
  fixtures, calendar/digit infra files, layout-contract rule titles) — every entry justified in-file.
- D21: backend §14.5 scope = ambient language + import templates + template filenames. Server-side
  localization of ALL API error strings is scheduled with PART 4 (dossier UI consumes them) — K12.
- D22: interrupted-batch repair: 39 files had mechanically corrupted edits (swapped quotes/backticks,
  missing `);`/commas); repaired by hand against tsc until 0 errors; the dictionaries gained 40+ new
  keys during repair (all parity-tested).
- D23: server-side Excel artifacts (export/template headers) are single-script per language — fa
  headers Persian, ar headers Arabic (the plan's “Persian (Arabic)” parenthetical is implemented as
  the §14.6 Tier A UI composition, not duplicated into spreadsheets) — documented, CONFIRM WITH CLIENT.
- D24: import-preview row tones match the stable `RowValidationStatus` CODE, never the localized
  title string (§14.5 “stable error codes and parameters”); SERVER_ROW_* frontend contract arrays
  were removed. Audit detail records keep the explicit-fa `statusTitleFa` (stable log record),
  while audit action labels are already frontend-localized via dictionary keys.
- D25: `LookupDto` now ships `Title` (resolved), plus additive `TitleAr`/`TitleFa` — additive JSON
  fields only; fa-mode `Title` value = `TitleFa ?? Title` (byte-identical for seeded rows),
  ar-mode = `TitleAr ?? Title`.

## Test/build status (PART 3 gate — real outputs, evidence files under evidence/part3/)

| Gate | Result | Evidence |
|---|---|---|
| `dotnet build NovaHR.slnx` (SDK 10.0.404) | 0 errors, 0 warnings | p3-full-backend-build.txt |
| `dotnet test` | **131/131 pass** (121 + 4 §14.5 UiLanguage + 6 §14.5 UiTitles) | p3-full-backend-tests.txt |
| frontend `tsc -b` | exit 0 | p3-full-frontend-tsc.txt |
| frontend `vitest run` | **123/123 pass** (13 files — incl. scanner, parity, calendar, stress, layout-harness, FieldGroup×4) | p3-full-frontend-tests.txt |
| frontend `vite build` | success (bundle refreshed in Api wwwroot) | p3-full-frontend-build.txt |
| scanner §14.4 | 0 un-dictionaried Arabic/Persian literals in src | p3-full-frontend-tests.txt |
| parity §14.4/§14.6 | identical key sets + placeholders + 12 paper-form labels | p3-full-frontend-tests.txt |
| layout-lint L1/L2/L4 | OK — 0 violations | p3-layout-lint.txt |
| file manifest | see MANIFEST.md PART 3 sections + completion addendum | MANIFEST.md |

## Current part status

**PART 3: DONE — incl. completion addendum** — every gate green with real outputs
(first checkpoint + the §14.6 GLOSSARY / §15.5 FieldGroup / §14.5 deep backend localization addendum).

## Known issues / limitations (additions)

- K11: `settings.bilingual.enabled` default true; the toggle UI lives in Settings (value wire) —
  server-side validation of the setting key is minimal (string pass-through as in v1.8.1).
- K12: API error MESSAGE strings remain Persian server-side (deferred with PART 4 dossier UI);
  however §14.5 title localization IS complete — enum/lookup/role/status titles resolve per
  `X-UI-Language`, and the frontend refetches on language change. The frontend maps ApiError
  messages to localized fallbacks on known paths.
- K13: hijri is display-only in PART 3 (entry = jalali/gregorian) — documented PART 4 item, CONFIRM
  WITH CLIENT.
- K14: dev showcase page (`/dev/ui`) intentionally keeps Persian sample literals (internal tool,
  scanner-allowlisted, documented).
- K15: ECharts RTL tooltips are direction-RTL via `extraCssText`/formatter; chart-internal axis label
  bidi relies on the digit service + formatter — browser QA checklist in the PART 3 report covers the
  residual visual cases (jsdom cannot render layout).

## Exact next step

**PART 4** — person dossier UI (schema-driven 12-section form), full profile redesign, dashboards
integration, final delivery — **only after explicit client approval**.
Resume from this file + `NovaHR-v1.9.0-dossier-v2-part3-full-checkpoint.tar.gz`.


---

# PART 4 — dossier UI, profile, dashboard, imports, final packaging (code complete)

## Completed work (§16–§19)

1. **§16.1 Person list**: dossier filters (status, employment, education, blood, governorate,
   completeness range, missing attachments, final status — the last T4-gated) + columns
   (employment type, completeness mini-bar, dossier badge, final status). Server paging/sorting
   preserved.
2. **§16.2 Search**: identifier matching gated to `dossier.read.restricted` callers; no T3 leak.
3. **§16.3 Dashboard**: per-section completeness widget (schema-required aware) + status counts +
   fallback service-years chain + education/blood/employment/governorate-top8 distributions +
   T4-gated final status — Classic and Premium, fa/ar.
4. **§17 Dossier UI**: schema-driven 12-section form (sticky navigator w/ IntersectionObserver,
   summary card + photo editor, smart controls, spouse cards ≤4, doc cards, cascading address,
   checklist upload, sticky action bar, 30s autosave + section-change save, submit-summary +
   conflict + reopen dialogs, read-only mode); profile redesign (passport hero, identity card,
   12 tabs per plan, masked T3/T4 with audited reveal, locked cards); A4 print page
   (12-section order, dash for empty, restricted omitted, reference code; QR omitted —
   CONFIRM #19).
5. **§18 Excel**: multi-sheet template (Dossier/Spouses/Identity Documents/doc types/codes) with
   hidden machine key rows; reader matches hidden keys first, normalized titles second
   (legacy files still import); staged validation kept; localized row errors; configurable
   match key (`dossier.import.matchKey`); spouses + documents applied.
6. **§19 Docs**: 09-DOSSIER-SCHEMA.md, 10-CLIENT-CONFIRMATIONS.md (20 items), PART 4 sections
   appended to 01/02/03/04/06/07/README.

## Test/build status (PART 4 gates — real outputs, evidence/part3/p4-*)

| Gate | Result | Evidence |
|---|---|---|
| `dotnet build` | 0 errors | p4-backend-build.txt |
| `dotnet test` | **131/131** (incl. §18 template contract) | p4-backend-tests.txt |
| frontend `tsc -b` | exit 0 | p4-frontend-tsc.txt |
| frontend vitest | **123/123** | p4-frontend-tests.txt |
| frontend vite build | success | p4-frontend-build.txt |
| layout-lint | OK — 0 violations | p4-layout-lint.txt |

## §20 runtime battery — EXECUTED (was: Honest PENDING items)

The battery ran against real PostgreSQL **17.12** (portable, user-space) + seeded 5000 dossiers +
production bundle served by the API (single origin). Full evidence in evidence/runtime/
(README.md explains reproduction):

1. **Screenshots §20 matrix — DONE**: 130 shots (fa+ar x classic+premium x
   1440/1024/768/390 x login/dashboard/persons/dossier-new/profile/transfers/attendance/imports/audit).
2. **Rendered-DOM language scan — DONE**: Persian digits fully clean after D25/D26;
   remaining ar residue = Persian **seed data** (unit names, position titles, user display names —
   DB values, no TitleAr by design; flagged CONFIRM WITH CLIENT). FA bilingual proof captured.
3. **Console/network harness — DONE**: 0 console errors, 0 page errors, 0 HTTP>=400,
   0 off-origin requests across both full tours.
4. **Staged-import runtime battery — DONE**: server template downloaded, filled (1 valid +
   deliberately invalid rows), staged (localized errors), applied -> DB 5000->5002;
   X-UI-Language: fa proves server-side language resolution of row errors.
5. **Classic before/after fidelity — DONE**: inner pages 6.6-8.2% changed pixels vs v1.8
   baselines; dashboard 18.9%/24.9% — planned §16.3 additions, no layout drift.

Defects found by the battery and fixed (see MANIFEST): **D24** dashboard 500 (EF translation),
**D25** ar-mode date/digit chrome, **D26** server chart period titles. Gates re-run after the
fixes: 131/131 backend, 123/123 frontend, tsc/build/layout-lint green (gates/p4r-*).

## PART 4 gate — CLOSED (client approval recorded)

**2026-11-27** — the client reviewed the runtime-battery deliverables (`evidence/runtime/` +
final report `NovaHR-v1.9.0-dossier-v2-part4-final-report.md`, checkpoint r2) and granted
explicit approval (verbatim reply: «تاییده»). Recorded consequences:

1. **The PART 4 gate dissolves and the dossier-v2 four-part series is CLOSED.** No further
   code parts remain in the plan.
2. **docs/10-CLIENT-CONFIRMATIONS.md** — all 20 items confirmed by this blanket client
   approval (each item's documented default stands unchanged); the file now carries the
   approval record.
3. **Persian seed data in ar mode** (unit names / position titles / user display names are
   fa-only DB values, no `TitleAr` by design) — accepted as-is by the same approval; any
   future bilingualization of seed rows is a new, separately-approved work item.
4. **Deferred by plan, accepted**: API error-message strings stay Persian server-side (K12 —
   messages phase), QR on printed dossier (CONFIRM #19), hijri date ENTRY (K13) — all remain
   documented limitations, no open code obligation of this series.

Archive of the closed state: `NovaHR-v1.9.0-dossier-v2-part4-final-checkpoint-r3.tar.gz`
(= r2 + these closure records; code identical to r2 — doc-only delta, so the r2 gate
evidence remains valid for r3). SHA256 in the `.sha256` sidecar.