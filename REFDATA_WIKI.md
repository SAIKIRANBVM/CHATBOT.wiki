## Reference Data Management — Business Rules & QA Guide

## Table of Contents

1. [Executive Overview](#executive-overview)
2. [Business Rules Reference Tables](#business-rules-reference-tables)
3. [Role & Tab Visibility Rules](#role--tab-visibility-rules)
4. [Category Rules (Manage Categories)](#category-rules-manage-categories)
5. [Reference Data Rules (Manage Category Data)](#reference-data-rules-manage-category-data)
6. [Mapping Rules (Add Mapping)](#mapping-rules-add-mapping)
7. [Combination Rules (Manage Combinations + Data)](#combination-rules-manage-combinations--data)
8. [RDV (Reference Data Visibility) – How to Configure](#rdv-reference-data-visibility--how-to-configure-dynamic-ui-builder--user-management)
9. [User-Specific Rules & Scenarios (Requirements)](#user-specific-rules--scenarios-requirements)
10. [QA Test Matrix + Step-by-Step Test Cases](#qa-test-matrix--step-by-step-test-cases)
11. [QA Behavior Notes (So QA is not confused)](#known-behavior-notes-so-qa-is-not-confused)

---

## Executive Overview

Reference Data Management is a **role-based, organization-aware** system designed to control how reference data is created, viewed, mapped, and maintained across the application.

The system is built to enforce:
- **Data ownership** (Platform vs Application vs Organization-owned data)
- **Organization-level isolation** (User-Specific data is scoped by organization)
- **Role-based access control (RBAC)** (Super Admin vs Platform Admin vs Agency/External users)
- **Protection of platform-critical data** (Platform Specific categories are protected from deletion in the UI)

This document is written for **QA testers and future developers** and focuses on:
- Business rules (why the rules exist)
- What each user sees (role-wise)
- How to configure RDV correctly (so testers can reproduce workflows)

---

## Business Rules Reference Tables

Primary code location:
- `BEST_REACT/BESTClient/ClientApp/src/features/referencedatamanagement`

### Data Ownership & Delete Rules

| Reference Type | ReferenceTypeId | Owner | Why it exists | Delete rule (UI behavior) |
| --- | --- | --- | --- | --- |
| **Platform Specific** | 4 | Platform / IT Team | System configuration data | **Category delete not allowed**. **Reference data delete not shown**. “Allow deletion of data” checkbox hidden and forced false. |
| **Application** | 3 | Business / Super Admin | Shared business reference data | Controlled via category config (`allowDelete`). |
| **User Specific** | 5 | Organization users | Local organization-owned data | Items can be deleted when category allows delete; category edit/delete is role-restricted. |

### UI Components (what controls what)

| Area | Primary UI | Notes |
| --- | --- | --- |
| Tabs + access | `components/organisms/ManageCategoriesPage.tsx` | Tab visibility depends on role + RDV detection |
| Category CRUD | `components/molecules/ManageCategories.tsx` + `forms/AddCategoryForm.tsx` | Server-side paging/sort/filter for admin users |
| Category Data CRUD | `components/molecules/ManageCategoryData.tsx` + `forms/AddReferenceDataForm.tsx` | Uses server pagination for the main table |
| Add Mapping | `forms/AddMappingForm.tsx` | Parent mapping creates mapping rows; self mapping updates child’s `ParentReferenceId` |
| Combinations | `components/molecules/ManageCombinations.tsx` + `ManageCombinationData.tsx` | Client-side paging/sort + dynamic columns |

### Pagination behavior (by screen)

| Screen | Pagination mode | Where implemented |
| --- | --- | --- |
| Manage Categories table | Server (admins) / Client (agency) | `components/molecules/ManageCategories.tsx` |
| Manage Category Data table | Server | `components/molecules/ManageCategoryData.tsx` |
| Mapping tables (Parent & Self) | Client | `components/molecules/forms/AddMappingForm.tsx` |
| Manage Combinations | Client | `components/molecules/ManageCombinations.tsx` |
| Manage Combination Data | Client | `components/molecules/ManageCombinationData.tsx` |

## Business Problem Addressed

The application has reference data with different sensitivity levels:
- Some values are **system-critical** (breaking them breaks the platform)
- Some values are **business-managed** (shared across the application)
- Some values must be **organization-scoped** (district/school/local) and must not leak across organizations

Strict business rules are required to prevent:
- Unauthorized access
- Accidental deletion
- Cross-organization data exposure

---

## Reference Data Ownership Model

### Data Ownership Hierarchy (Business model)

| Data Type | Owner | Why it exists | Delete rule (UI behavior) | Visibility scope (UI behavior) |
| --- | --- | --- | --- | --- |
| **Platform Specific** | Platform / IT Team | System configuration data | **Platform Specific categories cannot be deleted** (delete disabled in UI) | Platform Admin flow |
| **Application** | Business / Super Admin | Shared business reference data | Controlled via category config (`allowDelete`) | Super Admin flow |
| **User Specific** | Organization users | Local organization-owned data | Items can be deleted when category allows delete; category edit/delete restricted | Organization-scoped flow |

Important:
- “Delete rule” above reflects what the **current UI** enforces in this feature.

---

## Role & Tab Visibility Rules

Role IDs used by this feature:

| Role | Role ID | Primary responsibility |
| --- | --- | --- |
| Platform Admin | 15 | Platform Specific categories + data |
| Super Admin | 16 | Application + User Specific administration |
| Agency User (External) | 21 | User Specific data maintenance (RDV-scoped) |

### Tab visibility rules (ManageCategoriesPage)

| Condition | Tabs shown |
| --- | --- |
| Super Admin OR Platform Admin OR **no RDV detected** | All 4 tabs |
| Non-admin AND RDV detected | Only **Manage Category Data** |

Notes:
- “RDV detected” means `userContext.userReferenceDataVisibilities.length > 0` (leaf list derived from role config).
- “No RDV detected” is a fallback mode (UI shows all tabs).

### Role-based capability summary

| Area | Platform Admin | Super Admin | Agency User (RDV detected) |
| --- | --- | --- | --- |
| Manage Categories | Platform only | Application + User Specific | Not visible |
| Manage Category Data dropdown | Platform only | Application only | User Specific only (RDV filtered) |
| Delete Platform Specific category/data | Not allowed | Not allowed | Not allowed |

---

## Application Tabs and Access Rules

The Reference Data Management page defines 4 tabs:
- **Manage Categories**
- **Manage Category Data**
- **Manage Combination Categories**
- **Manage Combination Data**

### Tab Visibility Rule (why Agency users sometimes see multiple tabs)

**Current UI behavior:**
- If the user is Super Admin **or** Platform Admin **or** has **no RDV detected**:
  - the UI shows **all 4 tabs**
- Otherwise (non-admin + RDV detected):
  - the UI shows **only** **Manage Category Data**

Business meaning:
- When RDV is configured and detected for External users, the UI intentionally reduces complexity and only shows the “data maintenance” experience.

---

## Reference Data Types and Business Meaning

The feature uses these reference types:
- **Application (3)**
- **Platform Specific (4)**
- **User Specific (5)**

### Platform Specific (ReferenceTypeId = 4)
- Core platform configuration data
- Protected from deletion at category level in UI

### Application (ReferenceTypeId = 3)
- Business-level shared reference data
- Managed through Super Admin workflow

### User Specific (ReferenceTypeId = 5)
- Organization-owned reference data
- Used for district/school-specific categories and values
- Requires parent association patterns to support RDV and mapping behavior

---

## Category Creation – Allowed Parent Types (Very Important)

When creating a category, the “Parent Category” dropdown is filtered by selected Reference Type:

| Child Category Type | Allowed Parent Types |
| --- | --- |
| **Platform Specific** | Platform Specific only |
| **Application** | Platform Specific OR Application |
| **User Specific** | Platform Specific OR Application OR User Specific |

Additional UI defaults:
- If Reference Type is **User Specific**, the UI automatically sets **Is Parent Associated = Yes**
- If Reference Type is **Application**, the UI defaults `allowDelete = false`

Business reason:
- This prevents invalid parent-child category structures from being created.

---

## Reference Data Visibility (RDV) – How to Configure (Dynamic UI Builder + User Management)

This section explains the “how” for admins/testers:
**RDV is not configured inside Reference Data Management.**
RDV is configured through:
- **Dynamic UI Builder** (defines which reference categories are available to roles)
- **User Management – Role Management** (selects which of those categories are visible for a role)

### Step 1: Dynamic UI Builder (create the source controls)

Business goal:
- Define “organization selection” controls (District/School/etc.) that drive what categories a role can see.

What must be configured in UI Builder:
- Create/identify a component under the **User** entity configuration
- Ensure relevant controls have a **Reference Category** assigned (`referenceCategoryId`)

Optional: “Derive From User Login”
- Some UI Builder controls can be configured to derive values from user login context (only available under specific conditions).

### Step 2: User Management → Roles (configure RDV in the Role form)

Business goal:
- For External/Agency roles, define which reference categories are visible.

Role configuration workflow:
- Set the role to **External User** group
- Select **Organization Info Components**
- Select **Reference Data Visible Categories**
  - This list is populated from the UI Builder configuration (controls under the selected component)
- Save role configuration

### Step 3: Verify RDV is working in Reference Data Management

Test expectation:
- For a non-admin user with RDV detected:
  - Tabs collapse to only **Manage Category Data**
  - Only User Specific categories allowed by RDV appear in the dropdown

---

## User-Specific Data – Business Rules and Scenarios

### What the UI enforces today (easy tester rules)

1. **User-Specific categories show for non-admin users only when RDV matches**
   - The category’s `parentCategoryId` must be in the user’s RDV “leaf list”.

2. **User-Specific reference data save requires organization context**
   - UI includes `UserId` and `ParentCategoryId` in payload.

3. **User-Specific mapping enforces organization parent selection**
   - Parent is disabled and auto-selected when possible.

### Confirmed scenarios (requirements reference)

The following scenarios are documented here to help QA understand the intended behavior:
- Single visibility leaf matching
- Hierarchical leaf matching
- Non-hierarchical visibilities
- Parent mapping requirement
- Role visibility changes evaluated at runtime

If you want QA to test these scenarios end-to-end, ensure backend and role configuration supports them.

---

## Category Rules (Manage Categories)

Primary UI:
- `components/molecules/ManageCategories.tsx`
- `components/molecules/forms/AddCategoryForm.tsx`

### Category visibility (what appears in the grid)

| Role | Categories visible |
| --- | --- |
| Platform Admin | Platform Specific only |
| Super Admin | Application + User Specific |
| Other roles | User Specific only (if tab visible) |

### Actions column rules (Edit/Delete)

| Category reference type | Edit | Delete |
| --- | --- | --- |
| Platform Specific | Allowed for authorized roles | **Never shown** |
| Application | Allowed for authorized roles | Shown only if `allowDelete=true` |
| User Specific | Only Super Admin can modify | Shown only if `allowDelete=true` |

### Category creation rules (Parent category dropdown)

| New category type | Allowed parent types |
| --- | --- |
| Platform Specific | Platform Specific only |
| Application | Platform Specific OR Application |
| User Specific | Platform Specific OR Application OR User Specific |

### Category form rule: Allow Delete

| Reference type | Allow Delete checkbox | Value behavior |
| --- | --- | --- |
| Platform Specific | Hidden | Forced false |
| Application | Visible | Defaults false |
| User Specific | Visible | Defaults true (can be changed) |

---

## Reference Data Rules (Manage Category Data)

Primary UI:
- `components/molecules/ManageCategoryData.tsx`
- `components/molecules/forms/AddReferenceDataForm.tsx`

### Workflow

| Step | Action | Expected behavior |
| --- | --- | --- |
| 1 | Select Category | Dropdown options filtered by role (see below) |
| 2 | Click **GO** | Loads server-paginated data table |
| 3 | Add / Edit | Opens modal, saves, refreshes table |
| 4 | Delete | Shown only when allowed (see below) |
| 5 | Add Mapping | Enabled when parent mapping or self mapping is configured |

### Category dropdown filtering (important for QA)

| Role | Dropdown categories |
| --- | --- |
| Super Admin | Application only |
| Platform Admin | Platform Specific only |
| Others | User Specific only (RDV leaf match) |

### Reference Data delete visibility

| Condition | Delete button shown? |
| --- | --- |
| `allowDelete=true` AND category is not Platform Specific | ✅ |
| Otherwise | ❌ |

---

## Add Mapping: Parent Mapping and Self Mapping

Business purpose:
- Define relationships between reference data values

### Parent Mapping
- Used when a category has a parent category
- Parent dropdown = parent category’s reference data list
- Child dropdown = selected category’s reference data list

<img width="764" height="832" alt="Screenshot 2025-12-26 190800" src="https://github.com/user-attachments/assets/ac017c0a-6945-4783-9e1e-55635eaafa28" />


User Specific enforcement:
- Parent dropdown disabled and auto-selected when organization match exists

<img width="752" height="823" alt="image" src="https://github.com/user-attachments/assets/9f4e8297-2a1f-4cb7-84f2-fc0a53fdf5d7" />


### Self Mapping
- Used when category is configured as self-referenced
- Both dropdowns come from selected category’s reference data list

## Mapping Rules (Add Mapping)

Primary UI:
- `components/molecules/forms/AddMappingForm.tsx`

### Mapping types

| Mapping type | When it is available | How it is stored |
| --- | --- | --- |
| Parent Mapping | Category has a parent category | Stored as **separate mapping rows** (many-to-many) |
| Self Mapping | Category is self-referenced | Stored by updating the **child’s** `ParentReferenceId` (one parent per child) |

### Critical self-mapping rule (WHY QA saw “one row removed”)

Self mapping is **single-parent-per-child** by design because the backend stores the relationship on the child record itself (`ParentReferenceId`).

So:
- Adding mapping for a brand-new child → **count increases**
- Adding mapping for an already-mapped child → **replaces** the old parent mapping → count may stay the same

### Current UI behavior for Self Mapping

| Scenario | UI behavior |
| --- | --- |
| Same parent + same child | Validation error “mapping already exists” |
| Different parent + same child | Confirmation dialog → **Update** (replace) the mapping row |

### Mapping pagination (client-side)

| Table | Pagination | Notes |
| --- | --- | --- |
| Parent Mapping table | Client | Works independently from Self Mapping table |
| Self Mapping table | Client | Works independently from Parent Mapping table |

---

## Manage Combination Categories (Manage Combinations Tab)

Business purpose:
- Define and maintain **reference data combinations** - templates that group multiple categories together for business validation

Key business rules enforced in UI:
- Only Super Admin and Platform Admin can see this tab (follows tab visibility rule)
- Edit/Delete actions are only shown for Super Admin or Platform Admin
- Each combination defines which categories must be used together (interlinked validation)

### What Super Admin sees in Manage Combinations
- Full CRUD operations (Create, Read, Update, Delete) on combinations
- Can add new combinations by defining name, description, and selecting associated categories
- Can edit existing combinations to modify name, description, or category associations
- Can delete combinations (with confirmation dialog)

### What Platform Admin sees in Manage Combinations
- Same access as Super Admin for combination management
- Can create, edit, and delete combinations
- Full control over combination templates

### What Agency/External users see
- This tab is hidden (follows tab visibility rule)
- When RDV is detected, only Manage Category Data tab is visible
<img width="1580" height="611" alt="image" src="https://github.com/user-attachments/assets/f4346e00-f6a9-4dba-a0f2-3798e0b96a21" />


---

## Manage Combination Data (Manage Combination Data Tab)

Business purpose:
- Manage **valid interlinked mappings** between reference data values from different categories
- Display approved combinations of values that can be used together
- Enforce business rules that certain combinations are valid while others are invalid

Key business rules enforced in UI:
- Only Super Admin and Platform Admin can add/edit/delete combination data
- Tab shows dynamic columns based on selected combination's categories
- Each row represents one validated, interlinked combination of values
- Prevents invalid cross-category combinations from being created

### Workflow for Managing Combination Data

1. **Select Combination**: Choose from dropdown of available combinations
2. **Click GO**: Load the data table for that combination
3. **View Valid Mappings**: See all approved combinations as rows in the table
4. **Add New Mapping**: Create new valid combinations (admin only)
5. **Edit/Delete**: Modify or remove existing mappings (admin only)

<img width="1543" height="739" alt="image" src="https://github.com/user-attachments/assets/86421cf8-c41f-4165-8515-64dce0e9c7b1" />


### Data Table Structure

The table dynamically creates columns based on the combination's categories:
```
| Category A | Category B | Category C | Actions |
|------------|------------|------------|---------|
| Value 1    | Value X    | Value M    | ✏️ 🗑️  |
| Value 2    | Value Y    | Value N    | ✏️ 🗑️  |
```

**Each row represents one business-approved interlinked combination.**

### What Super Admin sees in Manage Combination Data
- Can select any combination from dropdown
- Can add new combination mappings (creates new valid interlinked rows)
- Can edit existing mappings (modify the category value selections)
- Can delete mappings (removes invalid combinations)
- Full control over the interlinked data validation

### What Platform Admin sees in Manage Combination Data
- Same access as Super Admin for combination data management
- Can create, edit, and delete combination mappings
- Full control over valid interlinked combinations

### What Agency/External users see in Manage Combination Data
- Can view combination data (read-only)
- Cannot add, edit, or delete mappings
- Can see the valid interlinked combinations but cannot modify them

### Business Validation Rules

1. **Interlinked Validation**: Only combinations explicitly created in this tab are considered valid
2. **Cross-Category Rules**: Prevents invalid combinations (e.g., incompatible department + location pairings)
3. **Organization Scoping**: Combinations respect reference data visibility rules
4. **Audit Trail**: All changes to valid combinations are tracked

### Add Combination Data Form

When adding new combination data:
- Dynamic form fields based on combination's categories
- Each category becomes a required dropdown field
- User selects one value from each category
- Form validates that the combination doesn't already exist
- Saves as one new row in the interlinked mappings table

---

## Tester Validation Checklist

### Super Admin
- Sees Application + User Specific categories in Manage Categories
- Can edit/delete User Specific categories (subject to allowDelete)
- Manage Category Data dropdown shows Application categories (current UI behavior)

### Platform Admin
- Sees Platform Specific categories only in Manage Categories
- Cannot delete Platform Specific categories
- Manage Category Data dropdown shows Platform Specific categories only

### Agency / External user

With RDV detected:
- Sees only Manage Category Data tab
- Category dropdown shows User Specific categories allowed by RDV
- Can create/update User Specific reference data values (payload includes UserId + ParentCategoryId)
- Mapping enforces organization parent selection (parent disabled and auto-selected when match exists)

### Combination Features Validation

**Manage Combinations Tab (Super Admin & Platform Admin only):**
- Tab is visible only for Super Admin and Platform Admin
- Can create new combinations with name, description, and category selection
- Can edit existing combinations
- Can delete combinations with confirmation
- Combination list shows name and associated categories

**Manage Combination Data Tab:**
- Combination dropdown shows all available combinations
- Click GO button loads data table for selected combination
- Data table columns are dynamic based on combination's categories
- Each row represents one valid interlinked combination
- Super Admin & Platform Admin see Edit/Delete actions
- Agency users see read-only view without actions
- Add Combination Data creates new valid interlinked mappings
- Form shows dynamic dropdowns for each category in the combination

## QA Test Matrix + Step-by-Step Test Cases

This section is designed for QA to execute tests without needing to read code.

### Test matrix (high level)

| Area | Platform Admin | Super Admin | Agency User (RDV detected) |
| --- | --- | --- | --- |
| Tabs visible | All 4 | All 4 | Only Manage Category Data |
| Manage Categories | Platform only | Application + User Specific | Not visible |
| Category delete | ❌ | Only if `allowDelete=true` and not Platform | N/A |
| Manage Category Data dropdown | Platform only | Application only | User Specific only (RDV filtered) |
| Reference Data delete | ❌ | Only if `allowDelete=true` and not Platform | Only if `allowDelete=true` and not Platform |
| Add Mapping | As configured | As configured | As configured (subject to role + RDV) |
| Manage Combinations | ✅ | ✅ | Read-only if visible |
| Manage Combination Data | ✅ | ✅ | Read-only if visible |

---

### Step-by-step test cases



#### 1) Platform Specific delete restrictions
- Login as Platform Admin
- Verify:
  - Category delete action is **not shown** for Platform Specific categories
  - Reference data delete action is **not shown** for Platform Specific category data
  - In Add/Edit Category form: “Allow deletion of data” checkbox is **not shown** when Reference Type = Platform

#### 2) Parent category filtering (Add Category)
- Create category and verify Parent Category dropdown follows:
  - Platform → Platform only
  - Application → Platform/Application
  - User Specific → Platform/Application/User Specific

#### 3) Manage Category Data server pagination
- Select a category with many rows
- Click GO
- Verify:
  - Paging changes call server (data changes per page)
  - Sorting and filtering works without crashing

#### 4) Add Mapping pagination
- Open Add Mapping modal
- Add enough parent mappings to exceed page size (10)
- Verify:
  - Next/prev page works
  - Rows-per-page works
- Repeat for Self Mapping

#### 5) Self Mapping — Add vs Update behavior (critical)
- Case A (Add):
  - Pick a child that currently has **no** parent mapping
  - Add mapping → Save → reopen
  - Expected: mapping row exists, count increased
- Case B (Update):
  - Pick a child that already has a parent mapping
  - Select a different parent
  - Click Add
  - Expected: confirm dialog “Update Self Mapping” → Update replaces row (count may remain the same)

#### 6) Manage Combination Data — Lazy load (Go button)
- Go to Manage Combination Data tab
- Select a combination but do not click Go
- Expected: no mapping rows fetched/displayed yet
- Click Go
- Expected: data loads and columns are created dynamically

---




**IMPORTANT BEHAVIOUR FOR QA:**

| CASES | What it means for QA | Status |
| --- | --- | --- |
| Parent organization auto-mapping (User-Specific) | In Add Mapping (Parent Mapping tab), the parent is auto-selected based on the user’s organization context (when available) and the dropdown is disabled | ✅ Implemented |
| Organization scoping validation | User-Specific reference data payload always uses the logged-in user (`UserId`) and the selected category’s `ParentCategoryId` | ✅ Implemented (UI-enforced payload) |

Category Form Business Rules
Reference Type controls ownership and access
Parent association enables hierarchy
Parent category options are filtered by reference type
Self reference enables intra-category dependency
Platform categories are always protected from deletion

Reference Data Form Business Rules
Name and description support multiple languages
Effective date controls visibility start
Expiry date enables soft deletion

Organization and Visibility Scenarios
Single Reference Visibility
When a role has visibility to only one reference category:
That category is treated as the leaf
User-specific data can be added or edited only if the parent category matches this visible category

Multiple Reference Visibilities with Hierarchy
When a role has visibility to multiple categories that are hierarchically related:
The lowest-level visible category is treated as the leaf
User-specific data can be added or edited only when the parent matches this lowest-level category
Higher-level visible categories are ignored for user-specific access

Multiple Reference Visibilities without Hierarchy
When a role has visibility to multiple categories with no parent–child relationship:
Each visible category is treated independently
User-specific data can be added or edited if the parent matches any visible category

Parent Mapping Requirement
User-specific reference categories must always have a parent reference category ID
If no parent mapping exists, add and edit operations are not allowed

Role Visibility Changes
Access is evaluated at runtime
If role visibility changes and the parent mapping no longer matches the user’s leaf visibility:
Add access is denied
Edit access is denied


## Known Behavior Notes (So QA is not confused)

1) **Agency/External users may sometimes see multiple tabs**
- If RDV is not detected, the UI falls back to showing all tabs.

2) **User Specific categories with missing parentCategoryId**
- Will not be accessible in dropdown for non-admin users (UI requires parent mapping match).

3) **Combination tabs visibility**
- Combination tabs are only visible when user is Super Admin, Platform Admin, or has no RDV detected
- When RDV is configured for external users, only Manage Category Data tab is shown

4) **Dynamic combination data table**
- Column headers change based on selected combination's categories
- Empty table shows when no combination is selected or GO button not clicked
- Table shows "No Data Available" when combination has no mappings yet

5) **Combination data validation**
- Cannot create duplicate combinations within the same combination template
- Each category in a combination mapping must have a value selected
- Deleting a combination does not automatically delete its mapping data


