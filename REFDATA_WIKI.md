# Reference Data Requirements — Implementation Gap Analysis

**Document:** Line-by-line review of `REFERECNEDATA_REQUIREMENTS _CHECK.md` vs current BEST_REACT codebase  
**Bundling:** Excluded (handled by other team)  
**Date:** March 2026

---

## Summary: Implementation Status

| Area | Status | Notes |
|------|--------|--------|
| **§2 Reference Type Hierarchy** | Partial | Tables/types exist; flags and rules not fully enforced |
| **§3 Flag System & Controls** | **GAPS** | Missing columns, no enforcement in delete/upsert |
| **§4 Domain Template System** | **NOT IMPLEMENTED** | No tables, no import |
| **§5 Dependency Management** | **NOT IMPLEMENTED** | No DependencyCount, no usage check |
| **§6 Deletion & Deactivation Rules** | **GAPS** | Soft delete vs deactivate confused; no full decision trees |
| **§7 Permission Model** | Partial | Role-based access present; not aligned to Platform/IT/End User matrix |
| **§8 Data Flow & Lifecycle** | Partial | No template import flow |
| **§9 Database Schema** | **GAPS** | Missing columns; naming differences |
| **§10 Snapshot-Based Approach** | **NOT IMPLEMENTED** | No RefData snapshot tables or SPs |
| **§11 Configuration Version & Bundles** | **NOT IMPLEMENTED** | Excluded per request |
| **§12 Entity Version Resolution** | **NOT IMPLEMENTED** | No strategy tables or ResolveBundleVersion |
| **§13 Reference Manifest** | **NOT IMPLEMENTED** | No manifest tables or procedures |
| **§14 Caching Strategy** | Partial | Some cache keys; no snapshot/bundle cache per spec |
| **§15 Effective Dating** | Partial | EffectiveDate/ExpiryDate used; no SubmittedOn on entities |
| **§16 API Design** | **GAPS** | Route naming; missing endpoints; no pagination/canDelete |
| **§17 UI Specifications** | Not verified | Out of scope for this code-only review |
| **§18 Stored Procedures** | **GAPS** | Many missing; delete logic incomplete |
| **§19 Implementation Checklist** | **Many items unchecked** | See Phase-by-phase below |

---

## 1. Overview (§1)

- **1.1–1.3** Conceptual only — **N/A** for implementation check.

---

## 2. Reference Type Hierarchy (§2)

| Requirement | Implemented? | Evidence / Gap |
|-------------|--------------|------------------|
| Three-tier model (Platform / Application / User Specific) | Partial | `ReferenceTypes` table exists. No explicit “Platform vs Application vs UserSpecific” enum or column on category. |
| System Protected categories (enum-backed, seed-only) | Partial | `ReferenceDataCategories.IsSystemProtected` exists. No `AllowITAdminToManageData`; no enforcement in SPs that seed-only can set it. |
| Template-Imported categories | No | No `DomainTemplateId` on category; no template import. |
| Application Specific (IT Admin created) | Partial | Supported via ReferenceTypeId; no `IsDeletable` / `DependencyCount` for delete rules. |
| User Specific (category by IT Admin, data by end users) | Partial | Role-based visibility exists; no distinct “user-specific” governance in delete/add. |
| Comparison matrix (created by, scope, deletable, etc.) | No | Not enforced in schema or logic. |

---

## 3. Flag System & Controls (§3)

### 3.1 Category-Level Flags

| Flag | Required | In DB Table? | In SPs/API? | Gap |
|------|----------|--------------|-------------|-----|
| **IsSystemProtected** | Yes | Yes (`ReferenceDataCategories`) | Read in places; **not** in `sproc_UpsertReferenceDataCategory` (not set on insert/update) | SP and API don’t enforce read-only or seed-only. |
| **AllowITAdminToManageData** | Yes | **No** | — | **Missing column and all logic.** |
| **IsDeletable** | Yes | **No** | — | **Missing column and all logic.** |
| **DependencyCount** | Yes | **No** | — | **Missing column; no increment/decrement.** |

### 3.2 Data-Level Flags

| Flag | Required | In DB Table? | In SPs/API? | Gap |
|------|----------|--------------|-------------|-----|
| **IsSystemProtected (Data)** | Yes | Yes (`ReferenceCategoryData`) | Not in `sproc_UpsertReferenceCategoryData` | Not set or enforced. |
| **IsDeletable (Data)** | Yes | **No** | — | **Missing column and logic.** |

### 3.3–3.4 Decision Trees (Category / Data Deletion)

- **Category:** Not implemented. No check for Platform type, `DependencyCount`, `IsDeletable`, or “has active children” before delete.
- **Data:** Not implemented. No check for `IsSystemProtected`, `IsDeletable`, or “referenced in entity tables”; no usage count.

---

## 4. Domain Template System (§4)

| Item | Status | Gap |
|------|--------|-----|
| DomainTemplate table | **Missing** | Not in DB. |
| TemplateCategoryDefinition | **Missing** | Not in DB. |
| TemplateDataDefinition | **Missing** | Not in DB. |
| TemplateCategoryMapping | **Missing** | Not in DB. |
| Import process / template import service | **Missing** | No code. |
| Version locking (tenant locked to template version) | **Missing** | N/A without templates. |

---

## 5. Dependency Management (§5)

| Item | Status | Gap |
|------|--------|-----|
| **DependencyCount** on category | **Missing** | Column and all logic absent. |
| Increment when Workflow/UI/Rule references category | **Missing** | No logic. |
| Decrement when referencing component deleted | **Missing** | No logic. |
| **Data dependencies** — real-time check at delete | **Missing** | No procedure or API. |
| **Batch usage check** for pagination (e.g. `UsageCount` per item) | **Missing** | No `CheckReferenceCategoryDataUsage` or `BatchCheckReferenceCategoryDataUsage`. |
| EntityData model | Different | `EntityData` has `Value` (NVARCHAR), not a dedicated `ReferenceDataId` FK; harder to implement required batch query. |

---

## 6. Deletion & Deactivation Rules (§6)

| Rule | Required behavior | Current behavior | Gap |
|------|-------------------|------------------|-----|
| **Category delete** | Soft delete (`IsDeleted = 1`); only when not Platform, DependencyCount=0, IsDeletable, no active children | `sproc_DeleteReferenceCategory`: sets **IsActive = 0** only; comment says “Need to implement complete delete logic” | No `IsDeleted`; no dependency/IsDeletable/children checks. |
| **Category deactivate** | Set IsActive = 0; no active children | Not clearly separated from “delete”; children handled in `sproc_DeleteChildReferenceCategories` (sets IsActive=0) | Logic mixed; no “parent protection” rule as specified. |
| **Data delete** | Soft delete (`IsDeleted = 1`); not system protected, IsDeletable, not referenced | `sproc_DeleteReferenceCategoryData`: sets **IsActive = 0** only, no `IsDeleted` | Deactivation implemented as delete; no usage check; no IsDeletable. |
| **Data deactivate** | Set IsActive = 0 (even if in use) | Same SP conflates with “delete” | Need separate deactivate vs delete. |
| **View vs Edit mode** (inactive in dropdowns) | View: show Active+Inactive+Expired; Edit: only Active; existing inactive shown disabled | `GetEffectiveReferenceCategoryData` supports effective date and current value | Partially aligned; UI spec not verified in code. |

---

## 7. Permission Model (§7)

| Item | Status | Gap |
|------|--------|-----|
| Role hierarchy (Platform Admin / IT Admin / End User) | Partial | Roles exist; not clearly mapped to “Platform Admin / IT Admin / End User” matrix in doc. |
| Category permissions matrix | Partial | Controller uses roles (e.g. PlatformAdmin, SuperAdmin, AgencyUser); not all cells of §7.2 implemented. |
| Data permissions (system protected read-only, etc.) | Partial | No enforcement of “system protected = read-only” in update/delete. |
| IsDeletable toggle (creator role only) | **Missing** | No PATCH is-deletable; no creator tracking for “data owner”. |

---

## 8. Data Flow & Lifecycle (§8)

- Platform setup (seeds): Some seed data exists; no dedicated “system protected ref data” seed set per §2.2.
- Tenant onboarding with template import: **Not implemented** (no templates).
- Category/Data lifecycle (dependency, deletable, soft delete): **Not implemented** as specified.

---

## 9. Database Schema (§9)

### 9.1 ReferenceDataCategory (current: `ReferenceDataCategories`)

| Required column | Present? | Notes |
|-----------------|----------|--------|
| Id | Yes | |
| Name | Yes | |
| Description | Yes | |
| ReferenceTypeId | Yes | |
| IsSystemProtected | Yes | |
| **AllowITAdminToManageData** | **No** | |
| **IsDeletable** | **No** | |
| **DependencyCount** | **No** | |
| ParentCategoryId | Yes | |
| IsSelfReferenced | Yes (isSelfReferenced) | |
| **DomainTemplateId** | **No** | |
| **TenantId** | **No** | |
| IsActive | Yes | |
| IsDeleted | **No** | Table uses IsActive only; no IsDeleted. |
| **EffectiveFrom** / **EffectiveTo** | **No** | |
| CreatedOn, CreatedBy, UpdatedOn, UpdatedBy | Partially | Created/Updated exist; lengths may differ (e.g. NVARCHAR(50) vs 100). |

**Unique index:** Spec says `(Name) WHERE IsDeleted = 0`. Current: `(Name) WHERE IsActive = 1`. So **IsDeleted** is missing and uniqueness is based on IsActive.

### 9.2 ReferenceCategoryData

| Required column | Present? | Notes |
|-----------------|----------|--------|
| Id, ReferenceDataCategoryId, Name, Code, Description | Yes | Code is NVARCHAR(3) in DB; spec NVARCHAR(50). |
| IsSystemProtected | Yes | |
| **IsDeletable** | **No** | |
| IsActive, IsDeleted | IsActive yes; **IsDeleted** **No** | |
| **EffectiveFrom** / **EffectiveTo** | **No** | Table has EffectiveDate, ExpiryDate. |
| Created/Updated | Yes | |

**Unique index:** Spec wants `(ReferenceDataCategoryId, Name) WHERE IsDeleted = 0`. **Not present** in table script.

### 9.3 ReferenceCategoryDataMappings (current: `ReferenceCategoryDataMapping`)

- Structure largely aligned; has ReferenceDataCategoryId, ParentReferenceId, ChildReferenceId, IsSystemProtected, IsActive. No FK to ParentReferenceId in script seen — **verify FK list**.

### 9.4 Translation Tables

- **ReferenceDataCategoryTranslations** / **ReferenceCategoryDataTranslations**: Exist. Spec has no CreatedBy/UpdatedBy/IsActive; extra columns are acceptable.

### 9.5 Domain Template Tables

- **All missing** (DomainTemplate, TemplateCategoryDefinition, TemplateDataDefinition, TemplateCategoryMapping).

### 9.6 Snapshot Tables (§10.3)

- **RefDataSnapshot**, **ReferenceDataCategorySnapshot**, **ReferenceCategoryDataSnapshot**, **ReferenceCategoryDataMappingSnapshot**, **Translation snapshot tables**: **None exist.**

---

## 10. Snapshot-Based Approach (§10)

- **10.1–10.2** Why no versioning / how snapshots work: **Not implemented** (no snapshot tables or bundle integration).
- **10.3** Snapshot tables: **All missing.**
- **10.4** Snapshot creation at bundle publish: **Not implemented** (bundling is other team; ref-data snapshot capture still needed).
- **10.5–10.6** Handling bugs / new categories in snapshots: **N/A** until snapshot system exists.

---

## 11. Configuration Version Management & Bundles (§11)

- **Excluded** — owned by other team. No verification.

---

## 12. Entity Version Resolution (§12)

| Item | Status | Gap |
|------|--------|-----|
| EntityTypeVersionSelectionStrategy table | **Missing** | |
| VersionSelectionStrategies lookup | **Missing** | |
| ResolveBundleVersion logic (OnCreate, OnEntityField, etc.) | **Missing** | |
| SubmittedOn on entity table | **Missing** | EntityData/identifiers don’t have SubmittedOn. |

---

## 13. Reference Manifest (§13)

- **ReferenceManifestType**, **ReferenceManifest**, **ReferenceManifestCategory**, **ReferenceManifestData**, **ReferenceManifestCategoryMapping**: **All missing.**
- No manifest generation from Workflow/UI or manifest-based delete validation.

---

## 14. Caching Strategy (§14)

- Snapshot cache by SnapshotId: **N/A** (no snapshots).
- User-specific data cache by TenantId: Possible existing keys; not verified against “UserRefData:{TenantId}”.
- Published bundles cache: **N/A** (bundles with other team). No “PublishedBundles:{EntityTypeId}” in ref-data code.

---

## 15. Effective Dating (§15)

- **IsActive**, **EffectiveFrom**/**EffectiveTo** (or EffectiveDate/ExpiryDate), **IsDeleted**: IsActive and EffectiveDate/ExpiryDate exist; **IsDeleted** and **EffectiveFrom/EffectiveTo** naming not aligned; **SubmittedOn** on entity **missing**.
- **GetEffectiveReferenceCategoryData**: Uses EffectiveDate/ExpiryDate and current value for “already selected” — **partially aligned.**

---

## 16. API Design Guidelines (§16)

### 16.1 Reference Category Endpoints

| Required | Current | Gap |
|----------|---------|-----|
| GET /api/reference-categories | GET .../AllReferenceCategories, .../RoleReferenceDataCategories/... | Route naming differs. |
| GET /api/reference-categories/{id} | **Missing** | No get-by-id for category. |
| POST /api/reference-categories | POST .../ReferenceDataCategory | Exists; route naming. |
| PUT /api/reference-categories/{id} | **Missing** (only POST create) | No explicit PUT update. |
| PATCH /api/reference-categories/{id}/is-deletable | **Missing** | |
| DELETE /api/reference-categories/{id} | DELETE .../ReferenceCategory/{Id} | Exists; route naming. |
| GET /api/reference-categories/{id}/dependencies | **Missing** | |

### 16.2 Reference Data Endpoints

| Required | Current | Gap |
|----------|---------|-----|
| GET .../data?page=1&pageSize=50 | GET .../ReferenceCategoryData/{categoryId}/... (no paging) | **No pagination; no page/pageSize.** |
| GET /api/reference-data/{id} | **Missing** | No get data by id. |
| POST .../data | POST .../ReferenceCategoryData | Exists. |
| PUT /api/reference-data/{id} | **Missing** | Update may be via POST; no PUT by id. |
| DELETE /api/reference-data/{id} | DELETE .../ReferenceCategoryData/{Id} | Exists. |
| GET /api/reference-data/{id}/usage | **Missing** | |

### 16.3 Snapshot Endpoints

- GET /api/snapshots/{snapshotId}/categories, .../data/{categoryId}, .../mappings: **All missing** (no snapshot system).

### 16.4 Bundle Endpoints

- **Excluded** (other team).

### 16.5 Template Endpoints

- GET /api/domain-templates, POST .../tenants/{tenantId}/import-template: **Missing.**

### 16.6 Paginated Response with canEdit, canDelete, reason

- **Not implemented.** Response model has no `canEdit`, `canDelete`, or `reason`; no batch usage to populate them.

---

## 17. User Interface Specifications (§17)

- Not verified (UI/front-end out of scope for this code review).

---

## 18. Stored Procedures (§18)

### 18.1 Reference Data CRUD

| Required | Exists? | Gap |
|----------|---------|-----|
| GetReferenceDataCategories(@TenantId, @ReferenceTypeId, @Page, @PageSize) | Different | GetAllReferenceCategories, GetReferenceCategory; **no TenantId filter, no pagination**. |
| UpsertReferenceDataCategory(...) | Yes (sproc_UpsertReferenceDataCategory) | **Missing params:** IsSystemProtected, AllowITAdminToManageData, IsDeletable, DependencyCount, DomainTemplateId, TenantId, EffectiveFrom, EffectiveTo, IsDeleted. |
| DeleteReferenceDataCategory(@Id) | Yes | Implements deactivate (IsActive=0), **not** soft delete (IsDeleted=1); no pre-checks. |
| GetReferenceCategoryData(@CategoryId, @Page, @PageSize) | GetReferenceCategoryData exists | **No pagination params.** |
| UpsertReferenceCategoryData(...) | Yes | **Missing:** IsSystemProtected, IsDeletable, EffectiveFrom/EffectiveTo, IsDeleted. |
| DeleteReferenceCategoryData(@Id) | Yes | Sets IsActive=0 only; **no IsDeleted**; no usage check. |
| GetReferenceCategoryDataMappings, Upsert, Delete | Get exists; Merge for upsert; delete not seen as separate | Partially there. |
| Translation get/upsert | Exist | Aligned. |

### 18.2 Snapshot Operations

- CreateRefDataSnapshot, CopyCategoriesToSnapshot, CopyDataToSnapshot, CopyMappingsToSnapshot, CopyCategoryTranslationsToSnapshot, CopyDataTranslationsToSnapshot: **All missing.**
- GetSnapshotCategories, GetSnapshotData, GetSnapshotMappings, GetSnapshotCategoryTranslations, GetSnapshotDataTranslations: **All missing.**

### 18.3 Usage Check Procedures

- CheckReferenceCategoryDataUsage(@DataId): **Missing.**
- BatchCheckReferenceCategoryDataUsage(@DataIdList): **Missing.**
- CheckCategoryHasActiveChildren(@CategoryId): **Missing** (logic could be derived from existing hierarchy SPs but not exposed as specified).

### 18.4 Reference Manifest Procedures

- **All missing.**

### 18.5 Bundle Procedures

- **Excluded** (other team).

---

## 19. Implementation Checklist (§19) — Phase Summary

### Phase 1: Core Reference Data Management

- [ ] **ReferenceDataCategory table** — exists with **gaps** (missing columns: AllowITAdminToManageData, IsDeletable, DependencyCount, DomainTemplateId, TenantId, EffectiveFrom/To, IsDeleted).
- [ ] **ReferenceCategoryData** — exists with **gaps** (IsDeletable, IsDeleted, EffectiveFrom/To; unique index).
- [ ] **ReferenceCategoryDataMappings** — exists (naming singular).
- [ ] **Translation tables** — done.
- [ ] **Category-level flag logic** — **not implemented** (flags missing or not enforced).
- [ ] **Data-level flag logic** — **not implemented.**
- [ ] **DependencyCount tracking** — **not implemented.**
- [ ] **Real-time data usage check (and batch)** — **not implemented.**
- [ ] **Parent-child protection rules** — partial (DeleteChildReferenceCategories); not full “block delete if active children” rule.
- [ ] **Soft delete (IsDeleted)** — **not implemented** (only IsActive used).
- [ ] **Seed scripts for system protected** — partial (no dedicated ref-data seed set per §2.2).
- [ ] **Hard-coded enums** — EntityType, StageTypes, StatusType, etc. exist; not verified against §2.2 list (entityTypes, Actions, Phases, etc.).

### Phase 2: Domain Templates

- [ ] **DomainTemplate tables** — **not implemented.**
- [ ] **Template import service** — **not implemented.**
- [ ] **Education Licensure template** — **not implemented.**
- [ ] **Template import during tenant onboarding** — **not implemented.**
- [ ] **E2E test** — **N/A.**

### Phase 3: Permissions & Multi-Tenancy

- [ ] **Platform Admin permissions** — partial (roles exist; matrix not fully implemented).
- [ ] **IT Admin permissions** — partial.
- [ ] **End User permissions (role-based, own data)** — partial.
- [ ] **Tenant isolation** — **not verified** (no TenantId on category).
- [ ] **IsDeletable toggle (creator only)** — **not implemented.**

### Phase 4: Snapshot System

- [ ] **RefDataSnapshot table** — **not implemented.**
- [ ] **All snapshot tables** — **not implemented.**
- [ ] **Snapshot creation SPs** — **not implemented.**
- [ ] **Content hash for reuse** — **not implemented.**
- [ ] **Snapshot read SPs** — **not implemented.**

### Phase 5: Configuration Version Management

- **Excluded** (other team).

### Phase 6: Entity Resolution

- [ ] **EntityTypeVersionSelectionStrategy** — **not implemented.**
- [ ] **VersionSelectionStrategies** — **not implemented.**
- [ ] **ResolveBundleVersion** and strategies — **not implemented.**
- [ ] **SubmittedOn on entity** — **not implemented.**

### Phase 7: Reference Manifest

- [ ] **ReferenceManifest tables** — **not implemented.**
- [ ] **Manifest generation** — **not implemented.**
- [ ] **Manifest-based delete validation** — **not implemented.**
- [ ] **Manifest-based bundle compatibility** — **not implemented.**

### Phase 8: Caching

- [ ] **Snapshot caching** — **N/A** (no snapshots).
- [ ] **Published bundles caching** — **N/A.**
- [ ] **User-specific data caching** — not verified.
- [ ] **Cache invalidation strategy** — not verified.

### Phase 9: UI

- **Not verified** (out of scope).

---

## Recommended Order to Close Gaps (Excluding Bundling)

1. **Schema**
   - Add missing columns to **ReferenceDataCategories**: AllowITAdminToManageData, IsDeletable, DependencyCount, DomainTemplateId, TenantId, EffectiveFrom, EffectiveTo, IsDeleted.
   - Add **ReferenceCategoryData**: IsDeletable, IsDeleted; align EffectiveFrom/EffectiveTo (or keep EffectiveDate/ExpiryDate and document).
   - Add unique index on (ReferenceDataCategoryId, Name) WHERE IsDeleted = 0 for data; align category unique index with IsDeleted.

2. **Flags & delete rules**
   - Implement category and data **deletion decision trees** in SPs (Platform, DependencyCount, IsDeletable, active children; system protected, usage).
   - Implement **soft delete** (Set IsDeleted = 1) and stop using “delete” for deactivation only.
   - Add **deactivate** operations (IsActive = 0) separate from delete.

3. **Dependency & usage**
   - Add **DependencyCount** maintenance (increment/decrement) when workflows/UI/rules reference categories.
   - Introduce **CheckReferenceCategoryDataUsage** and **BatchCheckReferenceCategoryDataUsage** (may require **ReferenceDataId** or equivalent on EntityData for efficient check).
   - Expose **GET .../dependencies** and **GET .../reference-data/{id}/usage**.

4. **APIs**
   - Add GET by id for category and data; PUT for category and data; **PATCH .../is-deletable** for category.
   - Add **pagination** (page, pageSize) to category and data list endpoints.
   - Return **canEdit**, **canDelete**, **reason** in data list (using batch usage and flags).

5. **Domain templates**
   - Add DomainTemplate and related tables; implement template import and link to **DomainTemplateId** / tenant onboarding.

6. **Snapshot system**
   - Add RefDataSnapshot and all snapshot tables and SPs; implement create/read and hook into bundle publish (when bundle API is available).

7. **Entity resolution & manifest**
   - Add EntityTypeVersionSelectionStrategy and VersionSelectionStrategies; implement ResolveBundleVersion and **SubmittedOn** when entity/bundle model is ready.
   - Add Reference Manifest tables and procedures; implement manifest generation and validation.

---

**End of gap analysis.** Use this document to prioritize and close gaps; re-run the checklist after each change.
