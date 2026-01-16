# Reference Data Management — User Guide

## Table of Contents

1. [What is Reference Data Management?](#what-is-reference-data-management)
2. [Understanding the Four Tabs](#understanding-the-four-tabs)
3. [Who Can See Which Tabs?](#who-can-see-which-tabs)
4. [Tab 1: Manage Categories](#tab-1-manage-categories)
5. [Tab 2: Manage Category Data](#tab-2-manage-category-data)
6. [Add Mapping: Creating Relationships Between Data](#add-mapping-creating-relationships-between-data)
7. [Tab 3: Manage Combinations](#tab-3-manage-combinations)
8. [Tab 4: Manage Combination Data](#tab-4-manage-combination-data)
9. [Understanding Reference Types](#understanding-reference-types)
10. [Understanding Parent Categories](#understanding-parent-categories)
11. [Understanding Self Reference](#understanding-self-reference)
12. [Understanding Allow Deletion](#understanding-allow-deletion)
13. [User Specific Data (For Regular Users)](#user-specific-data-for-regular-users)
14. [QA Testing Guide](#qa-testing-guide)

---

## What is Reference Data Management?

Reference Data Management is where you create and manage the tables and data used throughout the application.

**Think of it this way:**
- **Categories** are like tables (the structure)
- **Data** is the information inside those tables (the rows)

**Example:**
- **Category (Table):** "License Types"
- **Data (Rows):** "Professional License", "Teaching License", "Administrative License"

This feature lets you:
- Create categories (tables)
- Add data items (rows) to those categories
- Control who can see and edit them
- Create relationships between different data items

All of this is managed from the frontend interface - you don't need to work with the database directly.

---

## Understanding the Four Tabs

When you open Reference Data Management, you'll see four tabs at the top:

### Tab 1: Manage Categories
This is where you create and manage the category groups. A category is like a folder that holds related items.

**Example:** You might create a category called "License Types" that will hold different types of licenses.

### Tab 2: Manage Category Data
This is where you add the actual items inside each category.

**Example:** Inside the "License Types" category, you might add items like "Professional License", "Teaching License", "Administrative License".

### Tab 3: Manage Combinations
This is where you create combination templates. A combination defines which categories work together.

**Example:** You might create a combination called "Department-Location" that links the Department category with the Location category.

### Tab 4: Manage Combination Data
This is where you define which specific values from different categories can be used together.

**Example:** In the "Department-Location" combination, you might specify that "Engineering Department" can only be paired with "New York Office" and "Boston Office".

<img width="1608" height="818" alt="Screenshot 2026-01-12 211142" src="https://github.com/user-attachments/assets/e0b5a5c6-0d0a-432c-9242-c37eafe70939" />

---

## Who Can See Which Tabs?

**Super Admin and Platform Admin:**
- See all four tabs
- Can create and manage categories and data

**Regular Users (Agency/External Users):**
- See only the "Manage Category Data" tab
- Can only add and edit data items, not create categories

---

## Tab 1: Manage Categories

### What You See

A table showing all the categories you have access to. The table shows:
- **Name:** The category name
- **Description:** What the category is for
- **Reference Type:** The type of category (see below)
- **Actions:** Buttons to edit or delete

### Creating a New Category

Click the **"+ Add Category"** button to open the form. Here's what each field means:

#### Language Tabs (English / Español)
You can enter the category name and description in multiple languages. Click the language tab to switch between languages.

#### Name *
The name of your category. This is what users will see in dropdown menus.

**Example:** "License Types", "Departments", "Action Steps"

#### Description
A brief explanation of what this category is used for. This helps other users understand the category's purpose.

**Example:** "Types of professional licenses available in the system"

#### Reference Type *
This determines who can manage this category and what it's used for. You have three options. See the [Understanding Reference Types](#understanding-reference-types) section below for detailed explanations.

**Platform Specific:**
- Only Platform Admins can create and manage these
- Cannot be deleted

**Application Specific:**
- Only Super Admins can create and manage these
- Can be deleted if "Allow Deletion of Data" is checked

**User Specific:**
- Only Super Admins can create these categories
- Regular users can add data to these categories (if they have permission)
- Automatically requires a parent category

#### Is Self Reference? *
This determines if items within this category can reference each other.

**Yes:** Items in this category can be linked to other items in the same category.
- **Example:** In a "Job Titles" category, you might have "Software Engineer" report to "Engineering Manager" (both are in the same category)

**No:** Items in this category cannot reference each other.
- **Example:** In a "License Types" category, license types don't need to reference each other

#### Is Parent Associated? *
This determines if this category belongs to another category (parent-child relationship).

**Yes:** This category has a parent category. You'll need to select which category is the parent.
- **Example:** "License Types" might be a child of "License Categories"
- When you select "Yes", a dropdown appears to choose the parent category

**No:** This category is independent and has no parent.

**Note:** If you select "User Specific" as the Reference Type, this field automatically becomes "Yes" and you cannot change it.

#### Parent Category
This dropdown only appears when "Is Parent Associated?" is set to "Yes". It shows which categories can be the parent.

**Rules:**
- If Reference Type is "Platform Specific", you can only select other Platform Specific categories
- If Reference Type is "Application Specific", you can select Platform Specific or Application Specific categories
- If Reference Type is "User Specific", you can select Platform Specific, Application Specific, or User Specific categories

#### Allow Deletion of Data
This checkbox determines if items within this category can be deleted later.

**Checked:** Users can delete individual data items in this category
**Unchecked:** Data items in this category cannot be deleted

**Note:** This checkbox is not shown for Platform Specific categories because they cannot be deleted.

### Editing a Category

Click the **Edit** icon (pencil) next to any category to modify it. The same form opens with the current values filled in.

### Deleting a Category

Click the **Delete** icon (trash can) next to a category to remove it.

**Important:**
- Platform Specific categories cannot be deleted (no delete button shown)
- Application and User Specific categories can only be deleted if "Allow Deletion of Data" was checked when the category was created

<img width="828" height="849" alt="Screenshot 2026-01-16 182949" src="https://github.com/user-attachments/assets/4f1e3019-1a1d-494a-9758-3a1250d3ae9f" />
---

## Tab 2: Manage Category Data

### What You See

A dropdown to select a category, a "GO" button, and a table showing the data items in that category.

### How to Use This Tab

1. **Select a Category:** Choose a category from the dropdown
2. **Click GO:** The table loads showing all data items in that category
3. **View Data:** See all items with their names, descriptions, codes, and dates
4. **Add Data:** Click "+ Add" to add new items
5. **Edit Data:** Click the edit icon to modify an item
6. **Delete Data:** Click the delete icon to remove an item (only if allowed)
7. **Add Mapping:** Click "Add Mapping" to create relationships between items

### Which Categories Appear in the Dropdown?

**Super Admin:**
- Sees only "Application Specific" categories

**Platform Admin:**
- Sees only "Platform Specific" categories

**Regular Users:**
- See only "User Specific" categories
- Only see categories they have permission to access

### Adding Reference Data

Click the **"+ Add"** button to open the form. Here's what each field means:

#### Language Tabs (English / Español)
Enter the name and description in multiple languages.

#### Name *
The name of the data item. This is what appears in dropdown menus.

**Example:** "Professional License", "Engineering Department", "New York Office"

#### Description
A brief explanation of what this item represents.

**Example:** "Professional level teaching license for certified educators"

#### Code
An optional short code or abbreviation for this item.

**Example:** "PROF-LIC", "ENG-DEPT", "NY-OFF"

#### Effective Date *
The date when this item becomes active and available for use.

**Example:** 01/16/2026

#### Expiry Date
The date when this item should no longer be used. Leave blank if the item doesn't expire.

**Example:** 12/31/2026

### Editing Reference Data

Click the **Edit** icon next to any data item to modify it. The same form opens with current values.

### Deleting Reference Data

Click the **Delete** icon to remove a data item.

**Important:**
- Platform Specific data cannot be deleted (no delete button shown)
- Other data can only be deleted if the category has "Allow Deletion of Data" checked

<img width="901" height="848" alt="Screenshot 2026-01-16 183144" src="https://github.com/user-attachments/assets/fd924310-69f4-4ac6-88ab-3ddc7df54e89" />
---

## Add Mapping: Creating Relationships Between Data

The "Add Mapping" button appears when a category has parent relationships or self-reference enabled.

### What is Mapping?

Mapping creates relationships between data items. There are two types:

### Parent Mapping

Used when a category has a parent category. This links items from the parent category to items in the child category.

**Example:**
- Parent Category: "License Categories" (has items: "Professional", "Basic")
- Child Category: "License Types" (has items: "Type A", "Type B", "Type C")
- Mapping: "Professional" → "Type A" and "Type B"

**How to Use:**
1. Click "Add Mapping" button
2. Select "Parent Mapping" tab
3. Choose a parent value from the dropdown
4. Choose one or more child values
5. Click "Add" to add the mapping to the table
6. Click "Save" to save all mappings

**For User Specific Categories:**
- The parent dropdown is automatically filled based on your organization
- You cannot change the parent selection (it's disabled)
- This ensures data is linked to your organization

<img width="801" height="834" alt="Screenshot 2026-01-16 183129" src="https://github.com/user-attachments/assets/595931ae-ef16-4a70-a64b-164b83c80ddf" />
### Self Mapping

Used when a category is set to "Self Reference". This links items within the same category to each other.

**Example:**
- Category: "Job Titles"
- Mapping: "Software Engineer" → "Engineering Manager" (both in the same category)
<img width="758" height="806" alt="Screenshot 2026-01-16 193855" src="https://github.com/user-attachments/assets/401b2ba4-4204-4e2b-9500-7508581d2806" />


**How to Use:**
1. Click "Add Mapping" button
2. Select "Self Mapping" tab
3. Choose a parent value from the dropdown
4. Choose a child value from the dropdown
5. Click "Add" to add the mapping
6. Click "Save" to save

**Important Note:**
- Each child item can only have one parent in self mapping
- If you try to map a child that already has a parent, you'll see a confirmation asking if you want to update (replace) the existing mapping

---

## Tab 3: Manage Combinations
<img width="1528" height="640" alt="image" src="https://github.com/user-attachments/assets/3dda24b2-5e27-4f55-a851-2b8d2624d8d6" />

### What is a Combination?

A combination is a template that groups multiple categories together. It defines which categories must be used together for validation.

**Example:** You might create a combination called "Department-Location" that requires both a Department and a Location to be selected together.

### Creating a Combination

Click **"+ Add Combination"** to open the form:

#### Name *
The name of your combination template.

**Example:** "Department-Location", "License-Type-Category"

#### Description
A brief explanation of what this combination is for.

**Example:** "Valid combinations of departments and their locations"

#### Reference Category *
Select which categories should be part of this combination. Click the "Add" button to add each category.

**Example:** Select "Department" and "Location" categories

### Editing a Combination

Click the **Edit** icon to modify a combination's name, description, or categories.

### Deleting a Combination

Click the **Delete** icon to remove a combination template.

**Note:** Deleting a combination does not delete the data inside it. The data remains but the combination template is removed.

<img width="804" height="561" alt="Screenshot 2026-01-16 194003" src="https://github.com/user-attachments/assets/f28299a9-dae6-46d5-bafa-bc37c84ace1b" />

---

## Tab 4: Manage Combination Data

<img width="1575" height="524" alt="Screenshot 2026-01-16 194028" src="https://github.com/user-attachments/assets/7a785e4f-b058-4f46-9e95-4a5e6a4d9ec7" />

### What You See

A dropdown to select a combination, a "GO" button, and a table showing valid combinations of values.

### How to Use This Tab

1. **Select a Combination:** Choose from the dropdown
2. **Click GO:** The table loads showing all valid combinations
3. **View Combinations:** See which values from different categories can be used together
4. **Add Combination:** Click "Add" to create a new valid combination
5. **Edit/Delete:** Modify or remove existing combinations

### Adding Combination Data

Click **"+ Add"** to create a new valid combination. The form shows one dropdown for each category in the combination.

**Example:**
- If your combination has "Department" and "Location" categories
- The form shows two dropdowns: one for Department, one for Location
- Select "Engineering" from Department and "New York" from Location
- Click "Save" to create this valid combination

**Important:**
- You cannot create duplicate combinations
- Each dropdown must have a value selected

### What the Table Shows

The table columns change based on which categories are in the combination.

**Example:**
- If combination has "Department" and "Location", the table shows: Department | Location | Actions
- Each row shows one valid combination: "Engineering | New York | [Edit] [Delete]"

### Who Can Edit Combination Data?

**Super Admin and Platform Admin:**
- Can add, edit, and delete combination data

**Regular Users:**
- Can only view combination data (read-only)
- Cannot add, edit, or delete
<img width="778" height="419" alt="Screenshot 2026-01-16 194049" src="https://github.com/user-attachments/assets/f2945da2-05f9-4320-9a4f-112ddf425011" />

---

## Understanding Reference Types

Reference Type determines who can manage the category and what it's used for.

### Platform Specific

**What it is:** System configuration data that controls how the platform works.

**Who manages it:** Only Platform Admins can create and manage these categories.

**Can it be deleted?** No. These are protected and cannot be deleted. The delete button is not shown for Platform Specific categories or data.

**Examples:**
- System action steps
- Core configuration options
- Platform-level settings

### Application Specific

**What it is:** Business data that is shared across the entire application. All users in the system can see and use this data.

**Who manages it:** Only Super Admins can create and manage these categories.

**Can it be deleted?** Yes, if "Allow Deletion of Data" is checked when creating the category.

**Examples:**
- Standard license types
- Common departments
- Shared business classifications

### User Specific

**What it is:** Data that belongs to a specific organization (like a district or school). This data is separate from other organizations.

**Who creates categories:** Only Super Admins can create User Specific categories.

**Who adds data:** Regular users can add data to these categories if they have permission.

**Can it be deleted?** Yes, if "Allow Deletion of Data" is checked when creating the category.

**Examples:**
- District-specific goals
- School-specific programs
- Organization-level custom data

**Important for User Specific:**
- Must always have a parent category (automatically set when you select User Specific)
- When adding data, the parent is automatically selected based on your organization
- You cannot change the parent selection (it's disabled)
- Data is shared with other users in the same organization
- Users from different organizations cannot see your data

---

## Understanding Parent Categories

### What is a Parent Category?

A parent category is a category that another category belongs to. This creates a hierarchy.

**Example:**
- Parent: "License Categories" (contains: Professional, Basic)
- Child: "License Types" (contains: Type A, Type B, Type C)
- The child category "License Types" belongs to the parent "License Categories"

### Rules for Parent Categories

When creating a category, the parent category dropdown shows different options based on the Reference Type you select:

**If Reference Type is "Platform Specific":**
- You can only select other Platform Specific categories as parents

**If Reference Type is "Application Specific":**
- You can select Platform Specific or Application Specific categories as parents

**If Reference Type is "User Specific":**
- You can select Platform Specific, Application Specific, or User Specific categories as parents

---

## Understanding Self Reference

### What is Self Reference?

Self Reference means items within the same category can be linked to each other.

**Example:**
- Category: "Job Titles"
- Items: "Software Engineer", "Engineering Manager", "Senior Manager"
- With Self Reference enabled, you can create mappings like:
  - "Software Engineer" reports to "Engineering Manager"
  - "Engineering Manager" reports to "Senior Manager"

### When to Use Self Reference

Use Self Reference when items in your category need to reference other items in the same category.

**Good examples:**
- Job titles (who reports to whom)
- Geographic locations (city belongs to state)
- Organizational hierarchy (team belongs to department)

**Not needed for:**
- Simple lists that don't need relationships
- Categories where items are independent

---

## Understanding Allow Deletion

### What Does "Allow Deletion of Data" Mean?

This setting controls whether individual data items within a category can be deleted later.

**Checked (Yes):**
- Users can delete data items in this category
- Delete buttons appear in the data table

**Unchecked (No):**
- Data items in this category cannot be deleted
- Delete buttons are hidden

**Important:**
- This setting is made when you create the category
- You cannot change it later
- Platform Specific categories never show this option (they cannot be deleted)

---

## User Specific Data (For Regular Users)

### What is User Specific Data?

User Specific data is information that belongs to your organization (like your district or school). This data is separate from other organizations' data.

### How to Access User Specific Data

1. Go to the "Manage Category Data" tab
2. Select a User Specific category from the dropdown
3. Click "GO" to see the data
4. Add, edit, or view data items

### Important Rules for User Specific Data

**You can only see categories you have permission for:**
- The dropdown only shows User Specific categories that match your organization's access level
- If you don't see a category, you don't have permission to access it

**When adding data:**
- The parent is automatically selected based on your organization
- You cannot change the parent selection (it's disabled)
- This ensures your data is linked to your organization

**Data sharing:**
- Other users in your same organization can see and edit the same data
- Users from different organizations cannot see your data

---

## QA Testing Guide

### Quick Reference

| Role | What You See | What You Can Do |
|------|--------------|-----------------|
| Super Admin | Application Specific data only | Create/Edit/Delete Application categories and data |
| Platform Admin | Platform Specific data only | Create/Edit/Delete Platform categories and data |
| Agency Users | Feature not available | N/A (Coming in Phase 2) |

---

### Phase 1 Overview

**Scope:** Basic administration features for Super Admins and Platform Admins.

**Available Tabs (All visible for Admins):**
1. Ref Data Management (Manage Categories)
2. Manage Category Data
3. Manage Combinations
4. Manage Combination Data

---

### Test Scenario 1: Super Admin — Application Specific

**User Role:** Super Admin  
**Data Type:** Application Specific Only

#### Test Case 1.1: Login and Verify Initial View

**Steps:**
1. Open the application
2. Login with Super Admin credentials
3. Navigate to "Ref Data Management"

**Expected Results:**
- You see 4 tabs: Ref Data Management, Manage Category Data, Manage Combinations, Manage Combination Data
- The "Ref Data Management" tab is active by default
- You see a table with categories (if any exist)
- You see a "+ Add Category" button

**Should Not See:**
- "User Specific" option anywhere
- "Platform Specific" categories in the table

#### Test Case 1.2: Create Application Category

**Steps:**
1. Click the "+ Add Category" button
2. Fill in the form:
   - Name: LicenseCategory (example)
   - Description: Categories for different license types
   - Reference Type: Select "Application" (only option visible)
   - Parent Category: Leave blank or select existing Application category
   - Is Parent Associated?: Select "No"
   - Is Self Referenced?: Select "No"
   - Allow Deletion of Data: Check this box (optional)
3. Click "Save"

**Expected Results:**
- Form validates successfully
- Success message appears
- Modal closes
- New category appears in table with Reference Type = "Application-Specific"
- Actions column shows Edit and Delete buttons

#### Test Case 1.3: Edit Application Category

**Steps:**
1. Find a category with Reference Type = "Application-Specific"
2. Click Edit icon in Actions column
3. Modify a field (e.g., change Description)
4. Click "Save"

**Expected Results:**
- Form saves successfully
- Updated information appears in table

#### Test Case 1.4: Delete Application Category

**Prerequisites:**
- Category must have "Allow Deletion of Data" checked

**Steps:**
1. Find a category with Delete button visible
2. Click Delete icon
3. Confirm deletion in dialog

**Expected Results:**
- Confirmation dialog appears
- Category is removed from table after confirmation
- Success message appears

**Note:** If Delete button is not visible, the category was created without delete permission. This is expected behavior.

#### Test Case 1.5: Add Reference Data

**Steps:**
1. Click "Manage Category Data" tab
2. Select a category from dropdown (e.g., LicenseCategory)
   - **Note:** Dropdown should only show Application categories
3. Click "GO" button
4. Click "+ Add" button
5. Fill in the form:
   - Name: Professional License
   - Code: PROF-LIC
   - Description: Professional level license
   - Sort Order: 1
6. Click "Save"

**Expected Results:**
- Form saves successfully
- New reference data item appears in table
- Table shows columns: Name, Code, Description, Sort Order, Actions
- Edit and Delete buttons visible in Actions column

**Note:** Category dropdown should only show Application categories. If Platform categories appear, that's a bug.

#### Test Case 1.6: Edit Reference Data

**Steps:**
1. In Manage Category Data tab, select category and click GO
2. Find a reference data row
3. Click Edit icon
4. Modify a field
5. Click "Save"

**Expected Results:**
- Changes are saved
- Updated data appears in table

#### Test Case 1.7: Delete Reference Data

**Prerequisites:**
- Category must have "Allow Deletion of Data" enabled

**Steps:**
1. In Manage Category Data tab, select category and click GO
2. Find a reference data row
3. Click Delete icon
4. Confirm deletion

**Expected Results:**
- Confirmation dialog appears
- Row is removed after confirmation
- Success message appears

#### Test Case 1.8: Add Parent Mapping

**Prerequisites:**
- You need a Child Category with a Parent Category assigned
- Example: Create "LicenseType" with Parent = "LicenseCategory"

**Steps:**
1. Go to "Manage Category Data" tab
2. Select a Child Category
3. Click GO to load data
4. Click "Add Mapping" button
5. Click the "Parent Mapping" tab
6. Select a Parent Value from dropdown
7. Select one or more Child Values
8. Click "Add"
9. Mapping appears in table below
10. Click "Save"

**Expected Results:**
- Parent Mapping tab is functional
- Parent dropdown shows values from parent category
- Child dropdown shows values from current category
- Mapping row appears in table
- Success message after saving

**Example:**
- Parent Category: LicenseCategory
- Child Category: LicenseType
- Mapping: Professional License → Type A, Type B

#### Test Case 1.9: Add Self Mapping

**Prerequisites:**
- Category with "Is Self Referenced" = Yes
- Example: "JobTitles"

**Steps:**
1. Go to Manage Category Data tab
2. Select Self-Referenced Category
3. Click GO
4. Click Add Mapping
5. Click Self Mapping tab
6. Select Parent Value
7. Select Child Value
8. Click Add
9. Try adding same child with different parent
10. Confirmation dialog appears
11. Click Yes or Update
12. Click Save

**Expected Results:**
- Self Mapping works correctly
- Confirmation dialog shown
- One parent per child rule enforced

#### Test Case 1.10: Create Combination Template

**Steps:**
1. Click Manage Combinations tab
2. Click + Add Combination
3. Fill form
4. Click Save

**Expected Results:**
- Combination saved
- Visible in list

#### Test Case 1.11: Add Combination Data

**Steps:**
1. Go to Manage Combination Data
2. Select combination
3. Click GO
4. Click + Add
5. Select values
6. Click Save

**Expected Results:**
- Data saved
- Duplicate prevention enforced

#### Test Case 1.12: Edit Combination Data

**Steps:**
1. Select combination and click GO
2. Click Edit
3. Modify values
4. Click Save

**Expected Results:**
- Data updated

#### Test Case 1.13: Delete Combination Data

**Steps:**
1. Select combination
2. Click Delete
3. Confirm

**Expected Results:**
- Row removed

---

### Test Scenario 2: Platform Admin — Platform Specific

**User Role:** Platform Admin  
**Data Type:** Platform Specific Only

**Note:** Repeat all test cases from Test Scenario 1 (1.1 through 1.13) with the following changes:
- Use Platform Admin credentials
- Replace "Application" with "Platform Specific" in all references
- Verify Platform Specific categories appear in dropdowns
- Verify delete buttons are NOT visible for Platform Specific categories and data
- Verify "Allow Deletion of Data" checkbox is not shown or disabled for Platform categories

---

## Reference Data Management — Phase 2 (User Specific) Testing Scenarios

### Core Testing Concepts

#### Data Scoping
- User-Specific data is owned by organization (State/District/School), not individual users
- Users in same organization + same category share the same data
- Organization ownership overrides individual role restrictions

#### Access Control Rule
- User can add/edit user-specific data only when category's parent category matches user's leaf visibility level
- Leaf is the lowest visible level in user's role hierarchy

#### Parent Mapping
- User-Specific categories must have a parent category
- When adding data, parent is auto-selected based on user's organization
- User cannot manually change the parent selection

---

### Role-Based Access Scenarios

#### Super Admin (Role ID: 16)

**Test Scenario: Category Management**
- Can create all reference types including User Specific
- Sees Application + User Specific categories in Manage Categories tab
- Can edit/delete Application and User Specific categories (if allowed)
- Cannot delete Platform Specific categories

**Test Scenario: Data Management**
- Manage Category Data dropdown shows Application categories only
- Cannot see User Specific categories in dropdown
- Cannot access User Specific data

**Test Scenario: Tab Visibility**
- All 4 tabs visible: Manage Categories, Manage Category Data, Manage Combinations, Manage Combination Data

---

#### Platform Admin (Role ID: 15)

**Test Scenario: Category Management**
- Can create Platform Specific categories only
- Sees Platform Specific categories only in Manage Categories tab
- Cannot see Application or User Specific categories

**Test Scenario: Data Management**
- Manage Category Data dropdown shows Platform Specific categories only
- Cannot access User Specific or Application data

**Test Scenario: Platform Delete Protection**
- Delete button not visible for Platform Specific categories
- Delete button not visible for Platform Specific reference data
- "Allow Deletion of Data" checkbox not visible or disabled for Platform categories

**Test Scenario: Tab Visibility**
- All 4 tabs visible

---

#### Agency/External Users (Non-Admin)

**Test Scenario: Category Management**
- Cannot create any categories
- Read-only view of User Specific categories (if leaf node matches)
- Cannot see Manage Categories tab when RDV detected

**Test Scenario: Data Management**
- Manage Category Data dropdown shows User Specific categories only
- Only categories where parent matches leaf visibility are shown
- Can add/edit data only when parent category matches leaf visibility

**Test Scenario: Tab Visibility with RDV**
- Only "Manage Category Data" tab visible
- "Manage Categories" and "Manage Combinations" tabs hidden

**Test Scenario: Tab Visibility without RDV**
- All 4 tabs visible (fallback behavior)

---

### Leaf Node Matching Test Scenarios

#### Scenario 1: Single Reference Visibility

**Setup:**
- Role has only one visible reference category: District (Category ID: 10)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 10)
- Expected: Access allowed (parent matches leaf)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 5)
- Expected: Access denied (parent does not match leaf)

---

#### Scenario 2: Hierarchical Visibility (State → District)

**Setup:**
- Role has State (ID: 5) and District (ID: 10) visibility in same hierarchy
- Leaf: District (lowest level)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 10)
- Expected: Access allowed (matches District leaf)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 5)
- Expected: Access denied (State is not the leaf)

---

#### Scenario 3: Hierarchical Visibility (State → District → School)

**Setup:**
- Role has State (ID: 5), District (ID: 10), School (ID: 15) visibility
- Leaf: School (lowest level)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 15)
- Expected: Access allowed (matches School leaf)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 10)
- Expected: Access denied (District is not the leaf)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 5)
- Expected: Access denied (State is not the leaf)

---

#### Scenario 4: Multiple Non-Hierarchical Visibilities

**Setup:**
- Role has Department (ID: 20) and Location (ID: 25) - independent categories
- Both are treated as leaves

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 20)
- Expected: Access allowed (matches Department leaf)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 25)
- Expected: Access allowed (matches Location leaf)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: 30)
- Expected: Access denied (does not match any leaf)

---

#### Scenario 5: Missing Parent Mapping

**Setup:**
- User-Specific category has no parentCategoryId (null or 0)

**Test Case:**
- User-Specific category: Goals (parentCategoryId: null)
- Role: Agency Admin (restricted)
- Expected: Access denied

---

#### Scenario 6: Role Visibility Changes at Runtime

**Setup:**
- Initial: Role has District visibility, category has parentCategoryId: 10 (District)
- User has access

**Test Case:**
- Change: Role visibility updated to State only
- Expected: Access denied immediately (District no longer in visibility, State is not the leaf)

**Test Case:**
- Change: Role visibility updated to District + School
- Expected: Access denied (District is not the leaf, School is the leaf)

---

#### Scenario 7: User-Specific Parent with Child Hierarchy

**Setup:**
- User has access to District (User-Specific, parentCategoryId: 10)
- District has child categories: Goals, Deliverables, Tasks, Subtasks
- Role visibility includes District with child associations

**Test Case:**
- User accesses District category
- Expected: Can view/add/edit District data

**Test Case:**
- User accesses Goals category (child of District)
- Expected: Can view/add/edit Goals data (child accessible when parent accessible)

**Test Case:**
- User accesses Deliverables category (child of Goals)
- Expected: Can view/add/edit Deliverables data

**Test Case:**
- User accesses Tasks category (child of Deliverables)
- Expected: Can view/add/edit Tasks data

**Test Case:**
- User accesses Subtasks category (child of Tasks)
- Expected: Can view/add/edit Subtasks data

---

#### Scenario 8: Same Organization, Different Roles

**Setup:**
- User A: Role visibility = State + School, belongs to School X
- User B: Role visibility = State + District + School, belongs to School X
- Category: Goals (parentCategoryId: School X)

**Test Case:**
- User A accesses Goals category
- Expected: Can view/add/edit data

**Test Case:**
- User B accesses Goals category
- Expected: Can view/add/edit data

**Test Case:**
- User A adds data to Goals
- Expected: Data saved

**Test Case:**
- User B views Goals data
- Expected: Sees data added by User A (same organization, same category)

**Test Case:**
- User A and User B edit same data row
- Expected: Both can edit (shared data)

**Test Case:**
- User C: Belongs to School Y (different school)
- User C accesses Goals category
- Expected: Cannot see data from School X (different organization)

---

### Parent Mapping Auto-Selection Test Scenarios

#### Scenario 9: Auto-Select Parent for User-Specific Data

**Setup:**
- User belongs to District X (Category ID: 10)
- User-Specific category: Goals (parentCategoryId: 10)
- User opens Add Reference Data form

**Test Case:**
- Parent dropdown in Add Mapping form
- Expected: Parent dropdown is disabled
- Expected: Parent value auto-selected to District X
- Expected: User cannot change the parent selection

**Test Case:**
- User tries to manually select different parent
- Expected: Dropdown is disabled, selection cannot be changed

**Test Case:**
- User saves data with auto-selected parent
- Expected: Data saved with parent = District X
- Expected: Data is scoped to user's organization

---

#### Scenario 10: Parent Auto-Selection Validation

**Setup:**
- User belongs to District X
- User-Specific category: Goals (parentCategoryId: 10)
- User opens Add Reference Data form

**Test Case:**
- Parent auto-selected to District X
- User saves data
- Expected: Backend validates parent matches user's organization
- Expected: Data saved successfully

**Test Case:**
- User tries to save with different parent (if somehow changed)
- Expected: Backend rejects request
- Expected: Error message about organization mismatch

---

#### Scenario 12: Parent Category Type Rules

**Test Case: Creating Platform Specific Category**
- Select Reference Type: Platform Specific
- Select "Is Parent Associated? = Yes"
- Open Parent Category dropdown
- Expected: Only Platform Specific categories shown

**Test Case: Creating Application Specific Category**
- Select Reference Type: Application Specific
- Select "Is Parent Associated? = Yes"
- Open Parent Category dropdown
- Expected: Platform Specific and Application Specific categories shown

**Test Case: Creating User Specific Category**
- Select Reference Type: User Specific
- Select "Is Parent Associated? = Yes"
- Open Parent Category dropdown
- Expected: Platform Specific, Application Specific, and User Specific categories shown

**Test Case: User Specific Parent Association**
- Select Reference Type: User Specific
- Expected: "Is Parent Associated?" automatically set to Yes (cannot be changed)

---

#### Scenario 13: Organization Data Sharing

**Test Case: Same School, Same Category**
- User A and User B belong to School X
- Both access Goals category (parentCategoryId: School X)
- User A adds data
- Expected: User B can see data added by User A

**Test Case: Same School, Different Roles**
- User A: Role visibility = State + School
- User B: Role visibility = State + District + School
- Both belong to School X
- Both access Goals category
- Expected: Both can see and edit same data

**Test Case: Different Schools**
- User A belongs to School X
- User B belongs to School Y
- Both access Goals category
- Expected: User A cannot see User B's data
- Expected: User B cannot see User A's data

**Test Case: Different Districts**
- User A belongs to District X
- User B belongs to District Y
- Both access Goals category
- Expected: User A cannot see User B's data
- Expected: User B cannot see User A's data

---

### Success Criteria Validation

1. Super Admin can create all reference types including User Specific
2. Platform Admin restricted to Platform Specific only, cannot access User Specific
3. Agency users can access User Specific data only when parent matches leaf visibility
4. Platform delete protection: Delete buttons hidden for Platform Specific data
5. Tab visibility: Non-admin users with RDV see only "Manage Category Data" tab
6. Organization scoping: Users in same organization share same User Specific data
7. Parent auto-selection: Parent dropdown disabled/auto-populated for User Specific mappings
8. Leaf node matching: All scenarios (single, hierarchical, non-hierarchical) work correctly


