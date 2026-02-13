# Test Cases: LEAVE-001 - Define Leave Types

**Document Version:** 1.0
**Date Created:** 2026-02-09
**User Story:** LEAVE-001 - Define Leave Types
**Application:** OrangeHRM 2.5
**Module:** Leave Management

---

## Table of Contents

1. [Test Environment Setup](#test-environment-setup)
2. [Test Data](#test-data)
3. [Functional Test Cases](#functional-test-cases)
4. [UI/UX Test Cases](#ui-ux-test-cases)
5. [Form Validation Test Cases](#form-validation-test-cases)
6. [Accessibility Test Cases](#accessibility-test-cases)
7. [Responsive Design Test Cases](#responsive-design-test-cases)
8. [Cross-Browser Compatibility Test Cases](#cross-browser-compatibility-test-cases)
9. [Edge Cases and Error Scenarios](#edge-cases-and-error-scenarios)
10. [User Interaction Test Cases](#user-interaction-test-cases)

---

## Test Environment Setup

**Prerequisites:**
- OrangeHRM 2.5 application deployed and accessible
- Test user with HR Administrator role credentials
- Modern web browser (Chrome, Firefox, Edge, Safari)
- Screen reader software (NVDA/JAWS for accessibility testing)
- Multiple devices for responsive testing (Desktop, Tablet, Mobile)

**Test Data Location:**
- Frontend Files: `D:\claude code\orangeHRM demo\frontend\leave\`
- User Story: `D:\claude code\orangeHRM demo\user stories\LEAVE-001-define-leave-types.md`

---

## Test Data

### Valid Test Data

| Field | Valid Value 1 | Valid Value 2 | Valid Value 3 |
|-------|--------------|--------------|--------------|
| Leave Type Name | Annual Leave | Sick Leave | Maternity Leave |
| Description | Standard paid annual leave entitlement | Medical leave with documentation required | Paid maternity leave for female employees |
| Color Code | #3B82F6 | #EF4444 | #EC4899 |
| Min Notice Days | 0 | 5 | 14 |
| Max Consecutive Days | 30 | 90 | 120 |
| Accrual Frequency | monthly | quarterly | annually |
| Accrual Amount | 1.75 | 2.50 | 21.00 |
| Max Accrual Cap | 30.00 | 60.00 | 90.00 |

### Invalid Test Data

| Field | Invalid Value | Expected Error |
|-------|--------------|----------------|
| Leave Type Name | AB | Leave type name must be at least 3 characters |
| Leave Type Name | (empty) | Leave type name is required |
| Leave Type Name | Special@Leave | Only alphanumeric characters and spaces are allowed |
| Leave Type Name | [51+ characters] | Leave type name must not exceed 50 characters |
| Min Notice Days | 91 | Value must be between 0 and 90 |
| Min Notice Days | -5 | Value must be between 0 and 90 |
| Max Consecutive Days | 0 | Value must be between 1 and 365 |
| Max Consecutive Days | 400 | Value must be between 1 and 365 |
| Accrual Amount | 0 | Accrual amount must be greater than 0 |
| Accrual Amount | -1.5 | Accrual amount must be greater than 0 |
| Max Accrual Cap | -10 | Maximum accrual cap must be greater than 0 |

---

## Functional Test Cases

### TC-FUNC-001: Navigate to Leave Types List Page

**Test Scenario:** Verify HR Administrator can navigate to Leave Types page
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is logged in as HR Administrator
- User has access to Admin module

**Test Steps:**
1. Navigate to Admin module
2. Click on Leave Management section
3. Click on Leave Types option

**Expected Results:**
- Leave Types list page is displayed
- Page URL contains "leave-types-list.html"
- Page title is "Leave Types - OrangeHRM 2.5"
- Breadcrumb shows: Admin › Leave › Leave Types
- "Add Leave Type" button is visible in the header

**Test Data:** N/A

---

### TC-FUNC-002: View All Leave Types List

**Test Scenario:** Verify all configured leave types are displayed in the list
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- At least 5 leave types exist in the system

**Test Steps:**
1. Observe the leave types table
2. Verify all columns are displayed
3. Verify data is populated for each leave type

**Expected Results:**
- Table displays following columns:
  - Leave Type (with name and description)
  - Color (with color indicator and hex code)
  - Type (Paid/Unpaid)
  - Employees Entitled (count)
  - Status (Active/Inactive badge)
  - Actions (Edit, Deactivate/Activate, Delete)
- Sample data shows Annual Leave, Sick Leave, Travel Leave, Maternity Leave, Unpaid Leave
- Each row displays complete information
- Status badges are color-coded (green for Active, gray for Inactive)

**Test Data:** Sample leave types from leave-types-list.html

---

### TC-FUNC-003: Add New Leave Type - Basic Information

**Test Scenario:** Create a new leave type with basic information
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC1, AC2

**Pre-conditions:**
- User is on Leave Types list page
- User has permission to add leave types

**Test Steps:**
1. Click "Add Leave Type" button
2. Enter "Bereavement Leave" in Leave Type Name field
3. Enter "Leave for family bereavement" in Description field
4. Select color #6B7280 using color picker
5. Toggle "Paid Leave" to ON
6. Toggle "Requires Documentation" to ON
7. Toggle "Allow Half-Day Leave" to OFF
8. Toggle "Allow Carry Forward" to OFF
9. Enter "3" in Minimum Notice Period
10. Enter "5" in Maximum Consecutive Days
11. Complete required accrual rules and approval workflow sections
12. Click "Save Leave Type" button

**Expected Results:**
- Form accepts all valid inputs
- Color picker displays selected color code (#6B7280)
- Toggle switches reflect correct states
- No validation errors are displayed
- Success message: "Leave type created successfully!"
- User is redirected to Leave Types list page
- New leave type appears in the list with Active status

**Test Data:** See Valid Test Data table

---

### TC-FUNC-004: Configure Accrual Rules - Monthly Frequency

**Test Scenario:** Configure monthly accrual rules for a leave type
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC3

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Navigate to Accrual Rules section
2. Select "Monthly" from Accrual Frequency dropdown
3. Enter "1.75" in Accrual Amount field
4. Enter "30" in Maximum Accrual Cap field
5. Select "Calendar Year Start (Jan 1)" from Accrual Start Date dropdown
6. Toggle "Pro-rate for New Joiners" to ON
7. Complete other required fields
8. Submit the form

**Expected Results:**
- Monthly frequency is selected
- Accrual amount accepts decimal values (1.75)
- Maximum accrual cap is optional and accepts decimal values
- Accrual start date options include: Joining Date, Calendar Year Start, Fiscal Year Start
- Pro-rated checkbox is checked
- Form submits successfully
- Accrual rules are saved with the leave type

**Test Data:**
- Accrual Frequency: monthly
- Accrual Amount: 1.75
- Max Accrual Cap: 30.00
- Accrual Start Date: calendar

---

### TC-FUNC-005: Configure Approval Workflow - Single Level

**Test Scenario:** Configure single-level approval workflow
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC4

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Navigate to Approval Workflow section
2. Select "Single-level (Supervisor only)" from Approval Levels dropdown
3. Toggle "Enable Auto-Approval" to OFF
4. Toggle "Require Covering Officer" to OFF
5. Leave Escalation Period empty
6. Complete other required fields
7. Submit the form

**Expected Results:**
- Single-level approval is selected
- Auto-approval toggle is OFF
- Covering officer toggle is OFF
- Escalation period is optional
- Form submits successfully
- Approval workflow configuration is saved

**Test Data:**
- Approval Levels: 1 (Single-level)
- Auto-approve: false
- Requires Covering Officer: false
- Escalation Days: (empty)

---

### TC-FUNC-006: Configure Approval Workflow - Multi Level

**Test Scenario:** Configure three-level approval workflow with auto-approval
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC4

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Navigate to Approval Workflow section
2. Select "Three-level (Supervisor + Manager + HR)" from Approval Levels dropdown
3. Toggle "Enable Auto-Approval" to ON
4. Toggle "Require Covering Officer" to ON
5. Enter "3" in Escalation Period field
6. Complete other required fields
7. Submit the form

**Expected Results:**
- Three-level approval is selected
- Auto-approval toggle is ON
- Covering officer toggle is ON
- Escalation period accepts value 3
- Form submits successfully
- Multi-level approval workflow is saved

**Test Data:**
- Approval Levels: 3 (Three-level)
- Auto-approve: true
- Requires Covering Officer: true
- Escalation Days: 3

---

### TC-FUNC-007: Edit Existing Leave Type

**Test Scenario:** Modify an existing leave type's properties
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC6

**Pre-conditions:**
- User is on Leave Types list page
- "Annual Leave" leave type exists

**Test Steps:**
1. Click Edit button for "Annual Leave"
2. Verify form is pre-populated with existing data
3. Change Minimum Notice Period from "5" to "7"
4. Change Maximum Consecutive Days from "30" to "45"
5. Change color from #3B82F6 to #10B981
6. Click "Save Changes" button

**Expected Results:**
- Edit page loads with pre-populated data
- All fields show current values
- Info alert displays: "Changes to accrual rules will only apply to future accruals"
- Warning alert in Accrual Rules section
- Audit Information section shows:
  - Created By: John Smith (Admin)
  - Created Date: 2025-12-15 10:30 AM
  - Last Modified By: Sarah Johnson (HR Manager)
  - Last Modified Date: 2026-01-20 03:15 PM
- Fields are editable (except ID)
- Changes are saved successfully
- Success message: "Leave type updated successfully! Changes have been logged in the audit trail."
- User is redirected to Leave Types list
- Updated values are reflected in the list

**Test Data:** Annual Leave (existing data)

---

### TC-FUNC-008: Change Leave Type Status to Inactive

**Test Scenario:** Deactivate an active leave type
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC7

**Pre-conditions:**
- User is on Leave Types list page
- "Travel Leave" leave type exists with Active status

**Test Steps:**
1. Click Deactivate button for "Travel Leave"
2. Observe confirmation dialog
3. Confirm deactivation
4. Observe the result

**Expected Results:**
- Confirmation dialog appears: "Are you sure you want to deactivate Travel Leave?"
- After confirmation, leave type status changes to "Inactive"
- Status badge changes from green "Active" to gray "Inactive"
- Action button changes from "Deactivate" icon to "Activate" icon
- Leave type remains in the list
- Employees cannot request this leave type (backend validation)
- Existing leave requests and balances remain unchanged

**Test Data:** Travel Leave

---

### TC-FUNC-009: Reactivate Inactive Leave Type

**Test Scenario:** Activate an inactive leave type
**Priority:** Medium
**Test Type:** Functional
**Acceptance Criteria:** AC7

**Pre-conditions:**
- User is on Leave Types list page
- "Unpaid Leave" leave type exists with Inactive status

**Test Steps:**
1. Click Activate button for "Unpaid Leave"
2. Observe confirmation dialog
3. Confirm activation
4. Observe the result

**Expected Results:**
- Confirmation dialog appears: "Are you sure you want to activate Unpaid Leave?"
- After confirmation, leave type status changes to "Active"
- Status badge changes from gray "Inactive" to green "Active"
- Action button changes from "Activate" icon to "Deactivate" icon
- Employees can now request this leave type

**Test Data:** Unpaid Leave

---

### TC-FUNC-010: Delete Leave Type

**Test Scenario:** Delete a leave type from the system
**Priority:** High
**Test Type:** Functional
**Acceptance Criteria:** AC5, Business Rules

**Pre-conditions:**
- User is on Leave Types list page
- Test leave type exists with no associated leave requests

**Test Steps:**
1. Click Delete button for the test leave type
2. Observe confirmation dialog
3. Confirm deletion
4. Observe the result

**Expected Results:**
- Confirmation dialog appears: "Are you sure you want to delete [Leave Type Name]? This action cannot be undone."
- After confirmation, leave type is removed from the list
- Success message indicates deletion
- Leave type no longer appears in dropdown selections

**Test Data:** Test leave type with no dependencies

---

### TC-FUNC-011: Prevent Deletion of Leave Type with Existing Requests

**Test Scenario:** Attempt to delete a leave type with associated leave requests
**Priority:** High
**Test Type:** Functional (Negative)
**Acceptance Criteria:** Business Rules, Edge Cases

**Pre-conditions:**
- User is on Leave Types list page
- "Annual Leave" has existing leave requests

**Test Steps:**
1. Click Delete button for "Annual Leave"
2. Confirm deletion in the dialog

**Expected Results:**
- Error message displays: "Cannot delete this leave type. It has existing leave requests associated with it. Please deactivate instead."
- Leave type remains in the list
- Deletion operation is prevented
- User is advised to deactivate instead of delete

**Test Data:** Annual Leave (with existing requests)

---

## UI/UX Test Cases

### TC-UI-001: Verify Page Layout and Structure

**Test Scenario:** Verify the Leave Types list page layout matches design
**Priority:** High
**Test Type:** UI/UX
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Leave Types list page

**Test Steps:**
1. Verify page header section
2. Verify breadcrumb navigation
3. Verify main content card
4. Verify table layout
5. Verify pagination section

**Expected Results:**
- Page header contains:
  - Breadcrumb: Admin › Leave › Leave Types
  - Page title "Leave Types" (font-size: 1.5rem, bold)
  - "Add Leave Type" button (orange background, white text)
- Main card has:
  - White background
  - Rounded corners (0.5rem)
  - Box shadow
  - 1px gray border
- Filter bar contains:
  - Search input with magnifying glass icon
  - Status filter dropdown
- Table is properly formatted with header row and data rows
- Pagination shows:
  - "Showing 1-5 of 5 leave types"
  - Previous/Next buttons
  - Page number buttons

**Test Data:** N/A

---

### TC-UI-002: Verify Color Scheme and Branding

**Test Scenario:** Verify OrangeHRM color scheme is applied consistently
**Priority:** Medium
**Test Type:** UI/UX
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on any Leave Types page

**Test Steps:**
1. Verify primary color usage (Orange #FF7B00)
2. Verify neutral gray colors
3. Verify semantic colors (success, error, warning, info)
4. Verify button colors
5. Verify badge colors

**Expected Results:**
- Primary buttons use #FF7B00 (orange)
- Primary button hover uses #E66D00 (darker orange)
- Active status badge is green (#10B981)
- Inactive status badge is gray (#6B7280)
- Text colors follow hierarchy:
  - Headings: #111827 (gray-900)
  - Body text: #374151 (gray-700)
  - Help text: #6B7280 (gray-500)
- Form inputs have proper border colors
- Focus states show orange outline

**Test Data:** N/A

---

### TC-UI-003: Verify Form Layout - Add Leave Type

**Test Scenario:** Verify Add Leave Type form has proper section organization
**Priority:** High
**Test Type:** UI/UX
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Verify form sections are clearly separated
2. Verify section titles
3. Verify field layout (2-column grid)
4. Verify form actions placement

**Expected Results:**
- Form has 4 distinct sections:
  1. Basic Information (Leave Type Name, Color Code, Description)
  2. Leave Properties (toggles and numeric fields)
  3. Accrual Rules (dropdown and numeric fields)
  4. Approval Workflow (dropdown and toggles)
- Each section has:
  - Title with larger font (1.125rem, semibold)
  - Bottom border separator
  - 2-column grid layout for fields
- Form actions at bottom:
  - "Cancel" button (left, secondary style)
  - "Save Leave Type" button (right, primary style)
  - Separated by top border

**Test Data:** N/A

---

### TC-UI-004: Verify Form Layout - Edit Leave Type

**Test Scenario:** Verify Edit Leave Type form includes audit information
**Priority:** Medium
**Test Type:** UI/UX
**Acceptance Criteria:** AC6, Design Considerations

**Pre-conditions:**
- User is on Edit Leave Type page for "Annual Leave"

**Test Steps:**
1. Verify info alert at top of page
2. Verify warning alert in Accrual Rules section
3. Verify all form sections from Add page
4. Verify additional Audit Information section
5. Verify form actions

**Expected Results:**
- Blue info alert at top:
  - Icon displayed
  - Title: "Important Notice"
  - Message about accrual rules and audit trail
- Yellow warning alert in Accrual Rules section
- All sections from Add page are present
- Additional "Audit Information" section with 4 read-only fields:
  - Created By
  - Created Date
  - Last Modified By
  - Last Modified Date
- Form actions show "Save Changes" button
- Status dropdown is included in Basic Information section

**Test Data:** Annual Leave

---

### TC-UI-005: Verify Table Row Hover Effect

**Test Scenario:** Verify table rows have proper hover interaction
**Priority:** Low
**Test Type:** UI/UX
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Leave Types list page

**Test Steps:**
1. Hover mouse over each table row
2. Observe background color change
3. Move mouse away
4. Observe background color reset

**Expected Results:**
- On hover, row background changes to light gray (#F9FAFB)
- Color transition is smooth (150ms ease-in-out)
- Background returns to white when mouse leaves
- Hover effect works on all rows

**Test Data:** N/A

---

### TC-UI-006: Verify Action Button Icons and Tooltips

**Test Scenario:** Verify action buttons display correct icons and tooltips
**Priority:** Medium
**Test Type:** UI/UX
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Both active and inactive leave types exist

**Test Steps:**
1. Observe Edit button icon
2. Hover over Edit button to see tooltip
3. Observe Deactivate button icon for active leave type
4. Observe Activate button icon for inactive leave type
5. Observe Delete button icon
6. Hover over each button

**Expected Results:**
- Edit button:
  - Pencil/edit icon (pen with paper)
  - Tooltip: "Edit"
  - Gray color, darker on hover
- Deactivate button (for active leave types):
  - Slash circle icon
  - Tooltip: "Deactivate"
  - Gray color, darker on hover
- Activate button (for inactive leave types):
  - Check circle icon
  - Tooltip: "Activate"
  - Gray color, darker on hover
- Delete button:
  - Trash can icon
  - Tooltip: "Delete"
  - Gray color, red background on hover
- All icons are properly sized (1.125rem)

**Test Data:** Active and Inactive leave types

---

### TC-UI-007: Verify Color Picker UI

**Test Scenario:** Verify color picker displays and updates correctly
**Priority:** Medium
**Test Type:** UI/UX
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe color picker input field
2. Click on color picker to open color selector
3. Select a new color
4. Observe color code value display

**Expected Results:**
- Color picker field:
  - 60px width, 40px height
  - Shows current color in the input
  - Has border and rounded corners
- Clicking opens native color picker dialog
- After selecting color:
  - Color code value updates (e.g., "#3B82F6")
  - Display shows uppercase hex code
  - Monospace font for hex code
  - Gray background for hex value display

**Test Data:** #3B82F6, #EF4444, #10B981

---

### TC-UI-008: Verify Toggle Switch UI

**Test Scenario:** Verify toggle switches display and function correctly
**Priority:** Medium
**Test Type:** UI/UX
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe toggle switch for "Paid Leave"
2. Click toggle to switch state
3. Observe animation
4. Repeat for other toggles

**Expected Results:**
- Toggle switch appearance:
  - 44px width, 24px height
  - Rounded pill shape
  - Gray background when OFF
  - Orange background (#FF7B00) when ON
  - White circular slider (18px)
- Toggle interaction:
  - Clicking changes state
  - Slider animates smoothly from left to right (200ms)
  - Background color transitions smoothly
  - Label text is clickable
- All toggles follow same design pattern

**Test Data:** All toggle switches in the form

---

### TC-UI-009: Verify Character Counter for Description

**Test Scenario:** Verify description field shows character count
**Priority:** Low
**Test Type:** UI/UX
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe initial character count below Description field
2. Type text in Description field
3. Observe character count update in real-time
4. Type to approach 250 character limit

**Expected Results:**
- Initial state shows "0/250"
- As user types, counter updates immediately
- Format: "[current]/250" (e.g., "42/250")
- Counter is displayed in help text below textarea
- Counter uses small font (0.75rem)
- Counter is gray color (#6B7280)

**Test Data:** Various text inputs of different lengths

---

### TC-UI-010: Verify Breadcrumb Navigation Links

**Test Scenario:** Verify breadcrumb navigation is functional
**Priority:** Medium
**Test Type:** UI/UX
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe breadcrumb trail: Admin › Leave › Leave Types › Add Leave Type
2. Hover over "Admin" link
3. Hover over "Leave" link
4. Hover over "Leave Types" link
5. Observe "Add Leave Type" (active, not a link)

**Expected Results:**
- Breadcrumb structure is correct
- Separators (›) are displayed between items
- Links are styled in gray (#6B7280)
- Links are underlined on hover
- Links change to orange on hover
- Active item (Add Leave Type) is darker and bold, not clickable
- Links are keyboard accessible (Tab navigation)
- Focus indicator appears on Tab

**Test Data:** N/A

---

## Form Validation Test Cases

### TC-VAL-001: Validate Required Field - Leave Type Name

**Test Scenario:** Verify Leave Type Name field is required
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** AC2, Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Leave "Leave Type Name" field empty
2. Complete all other required fields
3. Click "Save Leave Type" button
4. Observe validation error

**Expected Results:**
- Form does not submit
- Error message displays below Leave Type Name field:
  - Red error icon
  - Text: "Leave type name is required"
  - Error text is red color
- Input field border turns red
- Focus is set to the Leave Type Name field
- Form scrolls to the error field

**Test Data:** Empty string

---

### TC-VAL-002: Validate Minimum Length - Leave Type Name

**Test Scenario:** Verify Leave Type Name must be at least 3 characters
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "AB" in Leave Type Name field (2 characters)
2. Tab out of the field or click Submit
3. Observe validation error

**Expected Results:**
- Error message displays: "Leave type name must be at least 3 characters"
- Input field border turns red
- Form does not submit

**Test Data:** "AB", "A", "12"

---

### TC-VAL-003: Validate Maximum Length - Leave Type Name

**Test Scenario:** Verify Leave Type Name cannot exceed 50 characters
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter 51 characters in Leave Type Name field
2. Tab out of the field or click Submit
3. Observe validation error

**Expected Results:**
- Error message displays: "Leave type name must not exceed 50 characters"
- Input field border turns red
- Form does not submit

**Test Data:** "This is a very long leave type name that exceeds fifty characters limit test"

---

### TC-VAL-004: Validate Character Pattern - Leave Type Name

**Test Scenario:** Verify Leave Type Name accepts only alphanumeric and spaces
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "Special@Leave!" in Leave Type Name field
2. Tab out of the field or click Submit
3. Observe validation error

**Expected Results:**
- Error message displays: "Only alphanumeric characters and spaces are allowed"
- Input field border turns red
- Form does not submit

**Test Data:** "Special@Leave!", "Leave-Type", "Leave_Type", "Leave#1"

---

### TC-VAL-005: Validate Minimum Notice Period Range

**Test Scenario:** Verify Minimum Notice Period accepts values 0-90 only
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** Validation Rules, Business Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "91" in Minimum Notice Period field
2. Tab out of the field
3. Observe validation error
4. Clear field and enter "-5"
5. Tab out of the field
6. Observe validation error

**Expected Results:**
- For value 91:
  - Error message: "Value must be between 0 and 90"
  - Input field border turns red
- For value -5:
  - Error message: "Value must be between 0 and 90"
  - Input field border turns red
- Form does not submit with invalid values

**Test Data:** 91, -5, 100, -1

---

### TC-VAL-006: Validate Maximum Consecutive Days Range

**Test Scenario:** Verify Maximum Consecutive Days accepts values 1-365 only
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** Validation Rules, Business Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "0" in Maximum Consecutive Days field
2. Tab out of the field
3. Observe validation error
4. Clear field and enter "400"
5. Tab out of the field
6. Observe validation error

**Expected Results:**
- For value 0:
  - Error message: "Value must be between 1 and 365"
  - Input field border turns red
- For value 400:
  - Error message: "Value must be between 1 and 365"
  - Input field border turns red
- Form does not submit with invalid values

**Test Data:** 0, -10, 400, 500

---

### TC-VAL-007: Validate Required Field - Accrual Frequency

**Test Scenario:** Verify Accrual Frequency dropdown is required
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** AC3

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Leave Accrual Frequency dropdown at default (Select frequency)
2. Complete all other required fields
3. Click "Save Leave Type" button
4. Observe validation

**Expected Results:**
- Form does not submit
- Accrual Frequency dropdown border turns red
- Dropdown is highlighted as having an error
- User is notified that this field is required

**Test Data:** Empty selection

---

### TC-VAL-008: Validate Required Field - Accrual Amount

**Test Scenario:** Verify Accrual Amount is required and must be positive
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** AC3, Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Leave Accrual Amount field empty
2. Click Submit
3. Observe error
4. Enter "0" in Accrual Amount
5. Tab out or Submit
6. Observe error
7. Enter "-1.5"
8. Observe error

**Expected Results:**
- For empty value:
  - Error message: "Accrual amount must be greater than 0"
  - Red border on input
- For value 0:
  - Error message: "Accrual amount must be greater than 0"
  - Red border on input
- For negative value:
  - Error message: "Accrual amount must be greater than 0"
  - Red border on input
- Form does not submit

**Test Data:** (empty), 0, -1.5, -10

---

### TC-VAL-009: Validate Decimal Places - Accrual Amount

**Test Scenario:** Verify Accrual Amount accepts up to 2 decimal places
**Priority:** Medium
**Test Type:** Form Validation
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "1.75" in Accrual Amount field
2. Verify acceptance
3. Enter "2.5" in Accrual Amount field
4. Verify acceptance
5. Enter "10.123" in Accrual Amount field
6. Verify handling

**Expected Results:**
- "1.75" is accepted
- "2.5" is accepted
- "10.123" should be either:
  - Rounded to 2 decimal places (10.12)
  - Or validation error displayed
- Input field step attribute is set to "0.01"

**Test Data:** 1.75, 2.5, 10.00, 10.123

---

### TC-VAL-010: Validate Optional Field - Maximum Accrual Cap

**Test Scenario:** Verify Maximum Accrual Cap is optional but must be positive if provided
**Priority:** Medium
**Test Type:** Form Validation
**Acceptance Criteria:** AC3

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Leave Maximum Accrual Cap field empty
2. Complete all required fields
3. Verify form submits successfully
4. Return to form and enter "0" in Maximum Accrual Cap
5. Submit and observe error
6. Enter "-10" in Maximum Accrual Cap
7. Submit and observe error

**Expected Results:**
- Empty value is accepted (field is optional)
- For value 0:
  - Error message: "Maximum accrual cap must be greater than 0"
  - Red border on input
- For negative value:
  - Error message: "Maximum accrual cap must be greater than 0"
  - Red border on input
- Positive values are accepted

**Test Data:** (empty), 0, -10, 60.00

---

### TC-VAL-011: Validate Required Field - Accrual Start Date

**Test Scenario:** Verify Accrual Start Date dropdown is required
**Priority:** High
**Test Type:** Form Validation
**Acceptance Criteria:** AC3

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Leave Accrual Start Date dropdown at default (Select start date)
2. Complete all other required fields
3. Click "Save Leave Type" button
4. Observe validation

**Expected Results:**
- Form does not submit
- Accrual Start Date dropdown border turns red
- Dropdown is highlighted as having an error

**Test Data:** Empty selection

---

### TC-VAL-012: Validate Required Field - Approval Levels

**Test Scenario:** Verify Approval Levels dropdown has default value
**Priority:** Medium
**Test Type:** Form Validation
**Acceptance Criteria:** AC4

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe default value in Approval Levels dropdown
2. Verify it has a pre-selected value

**Expected Results:**
- Approval Levels dropdown has default value: "Single-level (Supervisor only)"
- This is a required field with a default, so no validation error occurs
- User can change to other options

**Test Data:** N/A

---

### TC-VAL-013: Real-time Validation on Blur

**Test Scenario:** Verify validation occurs when user leaves a field (blur event)
**Priority:** Medium
**Test Type:** Form Validation
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "AB" in Leave Type Name field
2. Tab to next field (trigger blur event)
3. Observe immediate validation error
4. Return to Leave Type Name field
5. Correct the value to "ABC"
6. Tab to next field
7. Observe error clears

**Expected Results:**
- Validation error appears immediately on blur (losing focus)
- Error message is displayed in real-time
- When value is corrected, error clears on next blur
- User receives immediate feedback without submitting form

**Test Data:** "AB" → "ABC"

---

### TC-VAL-014: Clear Error on Input

**Test Scenario:** Verify error styling is cleared when user starts typing
**Priority:** Low
**Test Type:** Form Validation
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Add Leave Type page
- Leave Type Name field has validation error displayed

**Test Steps:**
1. Trigger validation error on Leave Type Name (enter "AB")
2. Observe red border and error message
3. Start typing in the field
4. Observe error styling

**Expected Results:**
- When user starts typing (input event), red border is removed
- Error message remains until blur/validation
- This provides better UX by not blocking the user while correcting

**Test Data:** Any invalid then valid input

---

### TC-VAL-015: Validate Maximum Description Length

**Test Scenario:** Verify Description field enforces 250 character maximum
**Priority:** Medium
**Test Type:** Form Validation
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Paste 300 characters into Description field
2. Observe character counter
3. Try to type more characters after reaching limit
4. Submit form

**Expected Results:**
- maxlength attribute prevents entering more than 250 characters
- Character counter shows "250/250"
- User cannot type beyond limit
- Form accepts 250 characters or less

**Test Data:** 300-character text string

---

## Accessibility Test Cases

### TC-A11Y-001: Keyboard Navigation - Tab Order

**Test Scenario:** Verify all interactive elements are keyboard accessible in logical order
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page
- Keyboard is primary input device

**Test Steps:**
1. Place cursor in browser address bar
2. Press Tab key repeatedly
3. Observe focus order through all form elements
4. Verify focus reaches all interactive elements

**Expected Results:**
- Tab order follows logical visual flow:
  1. Breadcrumb links
  2. Leave Type Name input
  3. Color picker
  4. Description textarea
  5. All toggle switches
  6. All number inputs
  7. All dropdowns
  8. Cancel button
  9. Save button
- No interactive elements are skipped
- Focus indicator is visible on each element (orange outline, 2px)
- Tab order makes logical sense

**Test Data:** N/A

---

### TC-A11Y-002: Keyboard Navigation - Form Submission

**Test Scenario:** Verify form can be submitted using keyboard only
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page
- All required fields are completed

**Test Steps:**
1. Fill form using keyboard only
2. Tab to "Save Leave Type" button
3. Press Enter or Space key
4. Verify form submission

**Expected Results:**
- Form submits successfully with keyboard
- Both Enter and Space keys work on buttons
- Form validation occurs
- Success message is keyboard accessible
- User can navigate without mouse

**Test Data:** Valid leave type data

---

### TC-A11Y-003: Keyboard Navigation - Sortable Table Headers

**Test Scenario:** Verify table headers can be sorted using keyboard
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Leave Types list page

**Test Steps:**
1. Tab to first sortable column header
2. Press Enter or Space key
3. Observe sort order change
4. Press Enter or Space again
5. Observe reverse sort
6. Tab to next sortable header
7. Repeat

**Expected Results:**
- Sortable headers are reachable via Tab
- Headers have tabindex="0"
- Enter and Space keys trigger sort
- Sort icon changes (↑ or ↓)
- aria-sort attribute updates (ascending/descending)
- Visual focus indicator is present

**Test Data:** N/A

---

### TC-A11Y-004: Screen Reader - Form Labels

**Test Scenario:** Verify all form inputs have associated labels for screen readers
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User has screen reader enabled (NVDA/JAWS)
- User is on Add Leave Type page

**Test Steps:**
1. Navigate through form with screen reader
2. Verify each input announces its label
3. Verify required fields are announced
4. Verify help text is announced

**Expected Results:**
- Each input has associated <label> element with for attribute
- Screen reader announces:
  - Field label
  - Field type (text input, dropdown, checkbox, etc.)
  - Required status (asterisk is announced via aria-label="required")
  - Help text (via aria-describedby)
  - Error messages (via aria-describedby and role="alert")
- All form controls are properly labeled

**Test Data:** N/A

---

### TC-A11Y-005: Screen Reader - Table Structure

**Test Scenario:** Verify table is announced correctly by screen readers
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User has screen reader enabled
- User is on Leave Types list page

**Test Steps:**
1. Navigate to table with screen reader
2. Verify table announcement
3. Navigate through table headers
4. Navigate through table cells

**Expected Results:**
- Table has role="table" and aria-label="Leave types list"
- Table announces: "Table with 6 columns and 5 rows"
- Column headers use <th scope="col">
- Screen reader announces header context for each cell
- Navigation commands work (Ctrl+Alt+Arrow keys)

**Test Data:** N/A

---

### TC-A11Y-006: Screen Reader - Action Buttons

**Test Scenario:** Verify action buttons have descriptive labels for screen readers
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User has screen reader enabled
- User is on Leave Types list page

**Test Steps:**
1. Navigate to action buttons with screen reader
2. Verify each button announces its purpose and target

**Expected Results:**
- Edit button announces: "Edit Annual Leave, button"
- Deactivate button announces: "Deactivate Annual Leave, button"
- Delete button announces: "Delete Annual Leave, button"
- aria-label includes both action and leave type name
- SVG icons have aria-hidden="true"
- title attribute provides tooltip

**Test Data:** Annual Leave row

---

### TC-A11Y-007: ARIA Attributes - Required Fields

**Test Scenario:** Verify required fields have proper ARIA attributes
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Inspect Leave Type Name field in browser DevTools
2. Verify ARIA attributes
3. Repeat for other required fields

**Expected Results:**
- Required inputs have:
  - required attribute
  - aria-required="true"
  - Visual asterisk with aria-label="required"
- Screen reader announces field as required
- Both HTML5 and ARIA semantics are present

**Test Data:** N/A

---

### TC-A11Y-008: ARIA Attributes - Error Messages

**Test Scenario:** Verify error messages use proper ARIA attributes
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Trigger validation error on Leave Type Name
2. Inspect error message element
3. Verify ARIA attributes
4. Test with screen reader

**Expected Results:**
- Error message container has role="alert"
- Input has aria-describedby pointing to error element ID
- Error message is announced automatically when displayed
- Error icon has aria-hidden="true"
- Error text is read by screen reader

**Test Data:** Invalid leave type name

---

### TC-A11Y-009: Focus Indicators

**Test Scenario:** Verify all interactive elements have visible focus indicators
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on any Leave Types page

**Test Steps:**
1. Tab through all interactive elements
2. Verify visible focus indicator on each
3. Check contrast ratio of focus indicator

**Expected Results:**
- All interactive elements show focus indicator:
  - Orange outline (2px solid #FF7B00)
  - 2px offset from element
  - Clearly visible against background
- Focus indicator has minimum 3:1 contrast ratio
- :focus-visible pseudo-class is used
- Focus indicator is never removed with outline: none

**Test Data:** N/A

---

### TC-A11Y-010: Color Contrast - Text

**Test Scenario:** Verify text color contrast meets WCAG 2.1 AA standards
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on any Leave Types page
- Color contrast analyzer tool available

**Test Steps:**
1. Measure contrast ratio for page title (gray-900 on gray-50)
2. Measure contrast for body text (gray-700 on white)
3. Measure contrast for help text (gray-500 on white)
4. Measure contrast for button text (white on orange)

**Expected Results:**
- Page title (#111827 on #F9FAFB): Contrast ratio ≥ 4.5:1 (Pass)
- Body text (#374151 on #FFFFFF): Contrast ratio ≥ 4.5:1 (Pass)
- Help text (#6B7280 on #FFFFFF): Contrast ratio ≥ 4.5:1 (Pass)
- Primary button (white on #FF7B00): Contrast ratio ≥ 4.5:1 (Pass)
- All text meets WCAG AA standards (4.5:1 for normal text, 3:1 for large text)

**Test Data:** N/A

---

### TC-A11Y-011: Color Contrast - Interactive Elements

**Test Scenario:** Verify interactive element contrast meets standards
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Measure input border contrast (gray-300 on white)
2. Measure toggle switch contrast (gray-300 on white)
3. Measure focus state contrast (orange on white)
4. Measure error state contrast (red on white)

**Expected Results:**
- Input border: Contrast ratio ≥ 3:1 for UI components (Pass)
- Toggle switch: Contrast ratio ≥ 3:1 (Pass)
- Focus indicator: Contrast ratio ≥ 3:1 (Pass)
- Error border (#EF4444): Contrast ratio ≥ 3:1 (Pass)
- All non-text elements meet WCAG AA 3:1 ratio

**Test Data:** N/A

---

### TC-A11Y-012: Color Independence - Information Conveyed

**Test Scenario:** Verify information is not conveyed by color alone
**Priority:** High
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Leave Types list page

**Test Steps:**
1. Observe Active/Inactive status badges
2. Verify text label is present
3. Observe error messages
4. Verify icon or text accompanies red color

**Expected Results:**
- Status is not shown by color alone:
  - Active: Green badge + "Active" text
  - Inactive: Gray badge + "Inactive" text
- Error states include:
  - Red border + Error icon + Error text
  - Not relying on red color only
- Required fields marked with asterisk, not just red color
- All information has non-color indicators

**Test Data:** N/A

---

### TC-A11Y-013: Breadcrumb Navigation Semantics

**Test Scenario:** Verify breadcrumb has proper semantic structure
**Priority:** Medium
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Inspect breadcrumb navigation
2. Verify HTML structure
3. Verify ARIA attributes
4. Test with screen reader

**Expected Results:**
- Breadcrumb uses <nav aria-label="Breadcrumb">
- Uses ordered list <ol>
- Each item is <li>
- Current page has aria-current="page"
- Separators have aria-hidden="true"
- Screen reader announces: "Breadcrumb navigation"

**Test Data:** N/A

---

### TC-A11Y-014: Form Section Headings

**Test Scenario:** Verify form sections use proper heading hierarchy
**Priority:** Medium
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Inspect page heading structure
2. Verify heading levels
3. Test heading navigation with screen reader

**Expected Results:**
- Page title is <h1>: "Add Leave Type"
- Form section titles are <h2>:
  - Basic Information
  - Leave Properties
  - Accrual Rules
  - Approval Workflow
- No heading levels are skipped (h1 → h2, not h1 → h3)
- Screen reader can navigate by headings
- Heading structure is logical

**Test Data:** N/A

---

### TC-A11Y-015: Reduced Motion Support

**Test Scenario:** Verify animations respect prefers-reduced-motion
**Priority:** Medium
**Test Type:** Accessibility (WCAG 2.1 AA)
**Acceptance Criteria:** Accessibility Requirements

**Pre-conditions:**
- User has enabled "Reduce motion" in OS settings
- User is on any Leave Types page

**Test Steps:**
1. Enable "Reduce motion" in operating system
2. Navigate through pages
3. Trigger interactions (hover, toggle, etc.)
4. Observe animations

**Expected Results:**
- When prefers-reduced-motion is set:
  - All animations duration reduced to 0.01ms
  - Transition duration reduced to 0.01ms
  - Animation iteration count set to 1
- Functionality still works
- No jarring motion effects
- User experience is smooth

**Test Data:** N/A

---

## Responsive Design Test Cases

### TC-RESP-001: Desktop Layout (1440px)

**Test Scenario:** Verify layout displays correctly on large desktop screens
**Priority:** High
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 1440px width

**Test Steps:**
1. Load Leave Types list page
2. Observe layout
3. Load Add Leave Type page
4. Observe form layout

**Expected Results:**
- List page:
  - Page container max-width: 1440px, centered
  - Table displays all 6 columns comfortably
  - Search and filter in single row
  - No horizontal scrolling required
- Add page:
  - Form sections use 2-column grid
  - All fields visible without scrolling horizontally
  - Form actions in single row

**Test Data:** N/A

---

### TC-RESP-002: Tablet Layout (1024px)

**Test Scenario:** Verify layout adapts correctly for tablet screens
**Priority:** High
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 1024px width

**Test Steps:**
1. Load Leave Types list page
2. Observe layout changes
3. Load Add Leave Type page
4. Observe form layout changes

**Expected Results:**
- List page:
  - Page container padding reduces to 1rem
  - Table may require horizontal scroll
  - Filter bar items stack vertically or wrap
  - Search input takes full width
- Add page:
  - Form grid changes to single column
  - Fields stack vertically
  - Better use of vertical space
  - Form actions remain horizontal

**Test Data:** N/A

---

### TC-RESP-003: Tablet Layout (768px)

**Test Scenario:** Verify layout adapts for smaller tablet/large mobile
**Priority:** High
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 768px width

**Test Steps:**
1. Load Leave Types list page
2. Observe layout
3. Load Add Leave Type page
4. Observe form layout

**Expected Results:**
- List page:
  - Page container padding: 0.75rem
  - Table requires horizontal scroll
  - Table border-radius removed
  - Pagination stacks vertically
  - Pagination info centered
- Add page:
  - Page title font size reduces
  - Card body padding reduces to 1rem
  - All form fields single column
  - Form actions stack vertically (Cancel on top, Submit on bottom)
  - Buttons full width

**Test Data:** N/A

---

### TC-RESP-004: Mobile Layout (375px)

**Test Scenario:** Verify layout is usable on mobile phones
**Priority:** High
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 375px width (iPhone SE)

**Test Steps:**
1. Load Leave Types list page
2. Test horizontal scrolling on table
3. Test button sizes
4. Load Add Leave Type page
5. Test form interaction

**Expected Results:**
- List page:
  - Table scrolls horizontally
  - Action buttons remain tappable (min 44x44px)
  - Search input is full width
  - Status filter is full width
  - Pagination controls centered
- Add page:
  - All form fields stack vertically
  - Inputs are large enough for touch (min height 44px)
  - Toggle switches are tappable
  - Color picker accessible
  - Form actions full width, stacked
  - No content is cut off

**Test Data:** N/A

---

### TC-RESP-005: Touch Target Size

**Test Scenario:** Verify all interactive elements meet minimum touch target size
**Priority:** High
**Test Type:** Responsive Design (Mobile)
**Acceptance Criteria:** Accessibility, Design Considerations

**Pre-conditions:**
- Browser viewport set to mobile size (375px)

**Test Steps:**
1. Measure size of buttons
2. Measure size of action icons
3. Measure size of toggle switches
4. Measure size of form inputs

**Expected Results:**
- All touch targets minimum 44x44px:
  - Primary buttons: 44px+ height
  - Action buttons: 44x44px clickable area
  - Toggle switches: 44x24px (width allows tapping)
  - Form inputs: 44px+ height
  - Checkbox/radio touch area: 44x44px
- Adequate spacing between touch targets (8px minimum)
- No accidental taps on adjacent elements

**Test Data:** N/A

---

### TC-RESP-006: Horizontal Scroll Table Behavior

**Test Scenario:** Verify table horizontal scroll works smoothly on mobile
**Priority:** Medium
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 375px width
- User is on Leave Types list page

**Test Steps:**
1. Observe table container
2. Swipe/scroll horizontally on table
3. Verify all columns are accessible
4. Verify action buttons remain visible

**Expected Results:**
- Table container has overflow-x: auto
- Table scrolls smoothly horizontally
- All 6 columns are accessible via scroll
- Horizontal scrollbar appears
- First column (Leave Type Name) may be sticky (optional)
- Touch scrolling works smoothly on mobile

**Test Data:** N/A

---

### TC-RESP-007: Breadcrumb on Mobile

**Test Scenario:** Verify breadcrumb remains functional on small screens
**Priority:** Low
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 375px width

**Test Steps:**
1. Observe breadcrumb on mobile
2. Verify all items are visible
3. Test link tapping

**Expected Results:**
- Breadcrumb wraps to multiple lines if needed
- Font size remains readable (0.875rem)
- Links are tappable (adequate spacing)
- Breadcrumb doesn't overflow viewport
- Separators remain visible

**Test Data:** N/A

---

### TC-RESP-008: Form Grid Collapse

**Test Scenario:** Verify 2-column form grid collapses to 1 column on tablet
**Priority:** High
**Test Type:** Responsive Design
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Browser viewport set to 1024px (tablet breakpoint)

**Test Steps:**
1. Load Add Leave Type page
2. Observe Basic Information section grid
3. Observe Leave Properties section grid
4. Resize to larger screen
5. Observe grid expands to 2 columns

**Expected Results:**
- At ≤1024px:
  - .form-grid-2col changes to single column
  - Fields stack vertically
  - Each field takes full width
- At >1024px:
  - .form-grid-2col displays 2 columns
  - Fields arranged side-by-side
- Transition is smooth

**Test Data:** N/A

---

## Cross-Browser Compatibility Test Cases

### TC-BROWSER-001: Chrome/Edge (Chromium) Compatibility

**Test Scenario:** Verify full functionality in Chrome and Edge browsers
**Priority:** High
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Google Chrome (latest version) or Microsoft Edge (latest version)

**Test Steps:**
1. Open application in Chrome/Edge
2. Test all pages (List, Add, Edit)
3. Test all form interactions
4. Test color picker
5. Test toggle switches
6. Test table sorting
7. Test form validation

**Expected Results:**
- All pages render correctly
- CSS styles applied correctly
- Color picker works (native browser picker)
- Toggle switches function
- JavaScript executes without errors
- Form validation works
- No console errors
- Responsive design works

**Test Data:** All test data sets

---

### TC-BROWSER-002: Firefox Compatibility

**Test Scenario:** Verify full functionality in Firefox browser
**Priority:** High
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Mozilla Firefox (latest version)

**Test Steps:**
1. Open application in Firefox
2. Test all pages
3. Test color picker (may have different UI)
4. Test toggle switches
5. Test form validation
6. Test CSS custom properties (CSS variables)

**Expected Results:**
- All pages render correctly
- CSS custom properties (--color-primary, etc.) work
- Color picker works (Firefox native picker)
- Toggle switches function correctly
- Form validation works
- Focus indicators display properly
- No rendering issues
- No console errors

**Test Data:** All test data sets

---

### TC-BROWSER-003: Safari Compatibility

**Test Scenario:** Verify full functionality in Safari browser
**Priority:** High
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Safari (latest version) on macOS or iOS

**Test Steps:**
1. Open application in Safari
2. Test all pages
3. Test color picker
4. Test toggle switches
5. Test form validation
6. Check for webkit-specific rendering issues

**Expected Results:**
- All pages render correctly
- CSS flexbox and grid layouts work
- Color picker works (Safari native picker)
- Toggle switches function
- Form validation works
- Smooth scrolling works
- No webkit prefix issues
- No console errors

**Test Data:** All test data sets

---

### TC-BROWSER-004: Color Picker Cross-Browser

**Test Scenario:** Verify color picker input works across all browsers
**Priority:** Medium
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** AC2

**Pre-conditions:**
- Test in Chrome, Firefox, Safari, Edge

**Test Steps:**
1. Open Add Leave Type page in each browser
2. Click color picker input
3. Select a color
4. Verify color code updates

**Expected Results:**
- Each browser shows its native color picker UI:
  - Chrome/Edge: Chromium color picker
  - Firefox: Firefox color picker
  - Safari: macOS/iOS color picker
- Selected color updates in all browsers
- Hex code displays correctly
- <input type="color"> is supported
- Fallback to text input if unsupported (unlikely)

**Test Data:** #3B82F6, #EF4444, #10B981

---

### TC-BROWSER-005: CSS Grid Layout Support

**Test Scenario:** Verify CSS Grid layout works across browsers
**Priority:** High
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Test in Chrome, Firefox, Safari, Edge

**Test Steps:**
1. Open Add Leave Type page in each browser
2. Observe form grid layout
3. Verify 2-column layout on desktop
4. Verify 1-column layout on mobile

**Expected Results:**
- CSS Grid is supported in all modern browsers
- .form-grid-2col displays correctly:
  - 2 columns on desktop
  - 1 column on mobile
- grid-template-columns works
- gap property works
- No layout breaking issues

**Test Data:** N/A

---

### TC-BROWSER-006: Flexbox Layout Support

**Test Scenario:** Verify Flexbox layouts work across browsers
**Priority:** High
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Test in Chrome, Firefox, Safari, Edge

**Test Steps:**
1. Test filter bar layout
2. Test form actions layout
3. Test breadcrumb layout
4. Test button icon alignment

**Expected Results:**
- All flexbox layouts work correctly:
  - .filter-bar: flex with gap
  - .form-actions: flex with gap
  - .breadcrumb: flex with gap
  - .btn: inline-flex with aligned icons
- No vendor prefixes needed for modern browsers
- gap property works (CSS gap, not margin hacks)

**Test Data:** N/A

---

### TC-BROWSER-007: SVG Icons Rendering

**Test Scenario:** Verify SVG icons render correctly across browsers
**Priority:** Medium
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- Test in Chrome, Firefox, Safari, Edge

**Test Steps:**
1. Observe icons in buttons
2. Observe icons in action buttons
3. Observe icons in alerts
4. Verify icon sizing and color

**Expected Results:**
- All SVG icons render correctly
- Icons maintain aspect ratio
- currentColor works for icon color inheritance
- Icons scale properly
- No pixelation or distortion
- aria-hidden="true" on decorative icons

**Test Data:** N/A

---

### TC-BROWSER-008: JavaScript Event Listeners

**Test Scenario:** Verify JavaScript interactions work across browsers
**Priority:** High
**Test Type:** Cross-Browser Compatibility
**Acceptance Criteria:** AC1-AC7

**Pre-conditions:**
- Test in Chrome, Firefox, Safari, Edge

**Test Steps:**
1. Test form validation in each browser
2. Test table sorting
3. Test search functionality
4. Test toggle switches
5. Test color picker updates
6. Test character counter

**Expected Results:**
- All JavaScript functions work in all browsers
- addEventListener works
- Event.preventDefault() works
- querySelector/querySelectorAll work
- classList methods work (add, remove, toggle)
- No console errors in any browser

**Test Data:** Various interactions

---

## Edge Cases and Error Scenarios

### TC-EDGE-001: Duplicate Leave Type Name

**Test Scenario:** Attempt to create leave type with existing name
**Priority:** High
**Test Type:** Edge Case
**Acceptance Criteria:** Business Rules, Edge Cases

**Pre-conditions:**
- "Annual Leave" already exists in the system
- User is on Add Leave Type page

**Test Steps:**
1. Enter "Annual Leave" in Leave Type Name field
2. Complete all other required fields
3. Click "Save Leave Type" button
4. Observe error message

**Expected Results:**
- Server-side validation prevents duplicate
- Error message displays: "Leave type name already exists"
- Form does not submit successfully
- User remains on Add page
- Field is highlighted with error
- User can correct the name

**Test Data:** "Annual Leave" (duplicate)

---

### TC-EDGE-002: Deactivate Last Active Leave Type

**Test Scenario:** Attempt to deactivate the only active leave type
**Priority:** High
**Test Type:** Edge Case
**Acceptance Criteria:** Edge Cases

**Pre-conditions:**
- Only one active leave type exists in the system
- User is on Leave Types list page

**Test Steps:**
1. Click Deactivate button on the last active leave type
2. Observe warning message

**Expected Results:**
- Warning dialog appears: "Warning: This is the last active leave type. Deactivating it will prevent all employees from requesting leave. Are you sure you want to proceed?"
- User can confirm or cancel
- If confirmed, leave type is deactivated
- System allows operation but warns user of consequences

**Test Data:** Last active leave type

---

### TC-EDGE-003: Delete Leave Type with Existing Requests

**Test Scenario:** Attempt to delete leave type with associated leave requests
**Priority:** High
**Test Type:** Edge Case
**Acceptance Criteria:** Business Rules, Edge Cases

**Pre-conditions:**
- "Annual Leave" has existing leave requests
- User is on Leave Types list page

**Test Steps:**
1. Click Delete button for "Annual Leave"
2. Confirm deletion
3. Observe error message

**Expected Results:**
- Error dialog/message appears: "Cannot delete this leave type. It has existing leave requests associated with it. Please deactivate instead."
- Deletion is prevented by system
- Leave type remains in list
- User is advised to deactivate instead of delete

**Test Data:** Annual Leave (with requests)

---

### TC-EDGE-004: Invalid Color Code Format

**Test Scenario:** Enter invalid hex color code manually
**Priority:** Medium
**Test Type:** Edge Case
**Acceptance Criteria:** Validation Rules, Edge Cases

**Pre-conditions:**
- User is on Add Leave Type page
- User can manually edit color value (if supported)

**Test Steps:**
1. If possible, manually enter "invalid" in color field
2. Or enter "#GGG" (invalid hex)
3. Submit form

**Expected Results:**
- HTML5 <input type="color"> prevents invalid input
- Native color picker enforces valid hex format
- If manual entry possible, validation error: "Invalid color code. Please use format #RRGGBB"
- Form does not submit with invalid color

**Test Data:** "invalid", "#GGG", "#12"

---

### TC-EDGE-005: Concurrent Edit Conflict

**Test Scenario:** Two administrators edit the same leave type simultaneously
**Priority:** Medium
**Test Type:** Edge Case
**Acceptance Criteria:** Edge Cases

**Pre-conditions:**
- Two users logged in as HR Administrator
- Both users open Edit page for same leave type

**Test Steps:**
1. User A edits "Annual Leave" and changes description
2. User B edits "Annual Leave" and changes min notice days
3. User A saves first
4. User B saves second
5. Observe conflict handling

**Expected Results:**
- System should detect concurrent edit (optimistic locking)
- Warning message for User B: "This leave type has been modified by another user. Please review the current data and resubmit your changes."
- User B's form is refreshed with latest data
- User B can review and resubmit changes
- Data integrity is maintained

**Test Data:** Annual Leave

---

### TC-EDGE-006: Maximum Decimal Precision

**Test Scenario:** Enter accrual amount with more than 2 decimal places
**Priority:** Medium
**Test Type:** Edge Case
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "1.759" in Accrual Amount field (3 decimal places)
2. Tab out of field
3. Observe handling

**Expected Results:**
- Input step="0.01" prevents 3rd decimal in HTML5
- If user manages to enter it:
  - Value is rounded to 1.76 (or 1.75)
  - Or validation error displays
- Maximum 2 decimal places enforced
- Value is stored correctly in database

**Test Data:** 1.759, 10.999, 5.123

---

### TC-EDGE-007: Empty Search Returns All Results

**Test Scenario:** Clear search input and verify all results return
**Priority:** Low
**Test Type:** Edge Case
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Search has been performed with results filtered

**Test Steps:**
1. Enter "Annual" in search field
2. Observe filtered results
3. Clear search field (delete text or click X)
4. Observe results

**Expected Results:**
- After clearing search, all leave types are displayed
- No filter is applied
- Full list is restored
- Pagination resets to page 1

**Test Data:** "Annual" → (empty)

---

### TC-EDGE-008: Filter by Status - All Active

**Test Scenario:** Filter when all leave types are active
**Priority:** Low
**Test Type:** Edge Case
**Acceptance Criteria:** AC5

**Pre-conditions:**
- All leave types in system are Active
- User is on Leave Types list page

**Test Steps:**
1. Select "Inactive" from Status filter dropdown
2. Observe results

**Expected Results:**
- No results are displayed
- Empty state message: "No inactive leave types found"
- Filter can be cleared to show all results
- System handles empty result set gracefully

**Test Data:** N/A

---

### TC-EDGE-009: Extremely Long Leave Type Name

**Test Scenario:** Enter leave type name at maximum length boundary
**Priority:** Low
**Test Type:** Edge Case
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter exactly 50 characters in Leave Type Name field
2. Submit form
3. Enter 49 characters
4. Submit form

**Expected Results:**
- 50 characters: Accepted
- 49 characters: Accepted
- maxlength="50" prevents entering 51st character
- Validation passes for 3-50 character range
- Long names display correctly in list (may truncate with ellipsis)

**Test Data:** "Annual Leave For Executive Management Employees A" (50 chars)

---

### TC-EDGE-010: Negative Values in Numeric Fields

**Test Scenario:** Attempt to enter negative values in numeric fields
**Priority:** Medium
**Test Type:** Edge Case
**Acceptance Criteria:** Validation Rules

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Enter "-5" in Minimum Notice Period
2. Enter "-10" in Maximum Consecutive Days
3. Enter "-2.5" in Accrual Amount
4. Submit form

**Expected Results:**
- HTML5 min="0" or min="1" prevents negative entry
- If user bypasses HTML5, validation errors display:
  - "Value must be between 0 and 90" (Min Notice)
  - "Value must be between 1 and 365" (Max Consecutive)
  - "Accrual amount must be greater than 0"
- Form does not submit
- All numeric fields have appropriate min values

**Test Data:** -5, -10, -2.5, -100

---

## User Interaction Test Cases

### TC-INT-001: Search Leave Types by Name

**Test Scenario:** Filter leave types using search functionality
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Multiple leave types exist

**Test Steps:**
1. Click in search input field
2. Type "Annual"
3. Observe real-time filtering (if implemented)
4. Type "Sick"
5. Observe results update

**Expected Results:**
- Search input is functional
- Typing filters results in real-time (or after Enter/button click)
- Searching "Annual" shows only "Annual Leave"
- Searching "Sick" shows only "Sick Leave"
- Search is case-insensitive
- Partial matches work
- Clear search shows all results

**Test Data:** "Annual", "Sick", "Leave", "Mat" (partial match)

---

### TC-INT-002: Filter by Status - Active Only

**Test Scenario:** Filter leave types to show only active ones
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Both active and inactive leave types exist

**Test Steps:**
1. Observe initial list (should show all)
2. Select "Active" from Status filter dropdown
3. Observe filtered results
4. Verify only active leave types are displayed

**Expected Results:**
- Dropdown value changes to "Active"
- Table updates to show only leave types with Active status
- Inactive leave types are hidden
- Count/pagination updates accordingly
- Active badge is green

**Test Data:** Status filter: "Active"

---

### TC-INT-003: Filter by Status - Inactive Only

**Test Scenario:** Filter leave types to show only inactive ones
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Both active and inactive leave types exist

**Test Steps:**
1. Select "Inactive" from Status filter dropdown
2. Observe filtered results
3. Verify only inactive leave types are displayed

**Expected Results:**
- Table updates to show only leave types with Inactive status
- Active leave types are hidden
- Count/pagination updates
- Inactive badge is gray
- "Activate" action is available instead of "Deactivate"

**Test Data:** Status filter: "Inactive"

---

### TC-INT-004: Sort by Leave Type Name - Ascending

**Test Scenario:** Sort leave types by name in ascending order
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Multiple leave types exist

**Test Steps:**
1. Click on "Leave Type" column header
2. Observe sort indicator
3. Observe row order

**Expected Results:**
- Sort indicator changes to up arrow (↑)
- aria-sort attribute changes to "ascending"
- Rows are sorted alphabetically:
  - Annual Leave
  - Maternity Leave
  - Sick Leave
  - Travel Leave
  - Unpaid Leave
- Header has "sorted-asc" class

**Test Data:** N/A

---

### TC-INT-005: Sort by Leave Type Name - Descending

**Test Scenario:** Sort leave types by name in descending order
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Leave Type column is currently sorted ascending

**Test Steps:**
1. Click on "Leave Type" column header again
2. Observe sort indicator
3. Observe row order

**Expected Results:**
- Sort indicator changes to down arrow (↓)
- aria-sort attribute changes to "descending"
- Rows are sorted in reverse alphabetical order:
  - Unpaid Leave
  - Travel Leave
  - Sick Leave
  - Maternity Leave
  - Annual Leave
- Header has "sorted-desc" class

**Test Data:** N/A

---

### TC-INT-006: Sort by Status

**Test Scenario:** Sort leave types by status
**Priority:** Medium
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page
- Both active and inactive leave types exist

**Test Steps:**
1. Click on "Status" column header
2. Observe sort order

**Expected Results:**
- Rows are sorted by status
- Active items grouped together
- Inactive items grouped together
- Sort indicator appears
- aria-sort attribute updates

**Test Data:** N/A

---

### TC-INT-007: Sort by Employees Entitled Count

**Test Scenario:** Sort leave types by number of employees entitled
**Priority:** Medium
**Test Type:** User Interaction
**Acceptance Criteria:** AC5

**Pre-conditions:**
- User is on Leave Types list page

**Test Steps:**
1. Click on "Employees Entitled" column header
2. Observe sort order (ascending)
3. Click again for descending

**Expected Results:**
- Ascending: Items sorted from lowest to highest count (67, 98, 142, 142, 142)
- Descending: Items sorted from highest to lowest count (142, 142, 142, 98, 67)
- Numeric sort works correctly (not alphabetic)
- Sort indicator updates

**Test Data:** Employee counts from sample data

---

### TC-INT-008: Toggle Switch Interaction

**Test Scenario:** Interact with toggle switches on Add form
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Click "Paid Leave" toggle (currently ON)
2. Observe state change
3. Click label text "Paid Leave"
4. Observe state change
5. Click toggle track area
6. Observe state change

**Expected Results:**
- Clicking toggle switches state from ON to OFF
- Clicking label also toggles state
- Visual animation shows slider moving
- Background color changes (gray ↔ orange)
- Checkbox value updates (checked/unchecked)
- Multiple interaction areas work (track, slider, label)

**Test Data:** All toggle switches in form

---

### TC-INT-009: Color Picker Interaction

**Test Scenario:** Select and update color using color picker
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe default color (#3B82F6 - blue)
2. Click on color picker input
3. Select red color from picker
4. Confirm selection
5. Observe hex code update

**Expected Results:**
- Default color displays in picker preview
- Clicking opens native color picker dialog
- Color palette is displayed
- Selecting color updates preview
- Hex code value updates automatically (e.g., "#EF4444")
- Display shows uppercase hex code
- User can see color visually and as code

**Test Data:** #EF4444 (red), #10B981 (green), #EC4899 (pink)

---

### TC-INT-010: Pagination Navigation

**Test Scenario:** Navigate through paginated leave types list
**Priority:** Medium
**Test Type:** User Interaction
**Acceptance Criteria:** AC5, Performance Requirements

**Pre-conditions:**
- More than 20 leave types exist (to trigger pagination)
- User is on Leave Types list page

**Test Steps:**
1. Observe pagination controls
2. Click "Next" button
3. Observe page 2
4. Click page number "3"
5. Click "Previous" button

**Expected Results:**
- Pagination shows: "Showing 1-20 of 45 leave types"
- "Previous" button is disabled on page 1
- Clicking "Next" loads items 21-40
- URL or state updates to reflect current page
- Clicking page number jumps to that page
- "Next" button is disabled on last page
- Active page button is highlighted (orange)
- Pagination info updates: "Showing 21-40 of 45 leave types"

**Test Data:** 45+ leave types in system

---

### TC-INT-011: Cancel Button Navigation

**Test Scenario:** Click Cancel button on Add/Edit form
**Priority:** Medium
**Test Type:** User Interaction
**Acceptance Criteria:** AC1, AC6

**Pre-conditions:**
- User is on Add Leave Type page
- Some form fields have been filled

**Test Steps:**
1. Enter data in several form fields
2. Click "Cancel" button
3. Observe navigation

**Expected Results:**
- Clicking Cancel navigates back to Leave Types list page
- No data is saved
- No confirmation dialog (data loss warning could be added)
- User returns to list page
- URL changes to leave-types-list.html

**Test Data:** Any partial form data

---

### TC-INT-012: Form Auto-save (if implemented)

**Test Scenario:** Verify form data persists during session
**Priority:** Low
**Test Type:** User Interaction
**Acceptance Criteria:** Design Considerations

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Fill in some form fields
2. Navigate away without saving
3. Return to Add Leave Type page
4. Observe form state

**Expected Results:**
- If auto-save/session storage implemented:
  - Form data is restored
  - User can continue where they left off
- If not implemented:
  - Form is blank
  - No data persistence (acceptable)

**Test Data:** Partial form data

---

### TC-INT-013: Dropdown Selection - Accrual Frequency

**Test Scenario:** Select different accrual frequency options
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC3

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Click Accrual Frequency dropdown
2. Observe options
3. Select "Monthly"
4. Select "Quarterly"
5. Select "Annually"
6. Select "Fixed (one-time grant)"

**Expected Results:**
- Dropdown opens and shows 4 options:
  - Monthly
  - Quarterly
  - Annually
  - Fixed (one-time grant)
- Clicking option selects it
- Dropdown closes after selection
- Selected value is displayed in dropdown
- Form field updates correctly

**Test Data:** All accrual frequency options

---

### TC-INT-014: Dropdown Selection - Approval Levels

**Test Scenario:** Select different approval level options
**Priority:** High
**Test Type:** User Interaction
**Acceptance Criteria:** AC4

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Click Approval Levels dropdown
2. Observe options
3. Select each option

**Expected Results:**
- Dropdown shows 3 options:
  - Single-level (Supervisor only) - default selected
  - Two-level (Supervisor + Manager)
  - Three-level (Supervisor + Manager + HR)
- Each option is selectable
- Selected value updates
- Default is Single-level

**Test Data:** All approval level options

---

### TC-INT-015: Description Character Counter Real-time Update

**Test Scenario:** Verify character counter updates as user types
**Priority:** Low
**Test Type:** User Interaction
**Acceptance Criteria:** AC2

**Pre-conditions:**
- User is on Add Leave Type page

**Test Steps:**
1. Observe initial counter: "0/250"
2. Type "Standard paid annual leave"
3. Observe counter update
4. Continue typing to approach 250 limit
5. Observe counter

**Expected Results:**
- Counter starts at "0/250"
- As user types, counter updates in real-time
- After typing "Standard paid annual leave" (27 chars): "27/250"
- Counter continues updating with each keystroke
- No page refresh required
- Counter shows current/max format

**Test Data:** Various text inputs

---

## Test Execution Summary Template

**Total Test Cases:** 150
**Priority Breakdown:**
- High Priority: 98
- Medium Priority: 37
- Low Priority: 15

**Test Type Breakdown:**
- Functional: 11
- UI/UX: 10
- Form Validation: 15
- Accessibility: 15
- Responsive Design: 8
- Cross-Browser: 8
- Edge Cases: 10
- User Interaction: 15

**Acceptance Criteria Coverage:**
- AC1 (Create New Leave Type): 10 test cases
- AC2 (Configure Properties): 25 test cases
- AC3 (Set Accrual Rules): 12 test cases
- AC4 (Define Approval Workflow): 8 test cases
- AC5 (View All Leave Types): 18 test cases
- AC6 (Edit Existing): 8 test cases
- AC7 (Deactivate): 5 test cases

**WCAG 2.1 AA Coverage:** 15 accessibility test cases

---

## Test Execution Notes

**Recommended Execution Order:**
1. Functional test cases (TC-FUNC-001 to TC-FUNC-011)
2. Form validation test cases (TC-VAL-001 to TC-VAL-015)
3. UI/UX test cases (TC-UI-001 to TC-UI-010)
4. User interaction test cases (TC-INT-001 to TC-INT-015)
5. Accessibility test cases (TC-A11Y-001 to TC-A11Y-015)
6. Responsive design test cases (TC-RESP-001 to TC-RESP-008)
7. Cross-browser compatibility (TC-BROWSER-001 to TC-BROWSER-008)
8. Edge cases and error scenarios (TC-EDGE-001 to TC-EDGE-010)

**Test Environment:**
- Frontend files located at: `D:\claude code\orangeHRM demo\frontend\leave\`
- No backend API integration required for frontend testing
- JavaScript console logging used for simulated backend responses

**Known Limitations:**
- Backend API endpoints not implemented (placeholder console.log statements)
- Actual data persistence not functional
- Server-side validation not testable
- Audit trail logging shows mock data

**Bug Reporting:**
- Document all failures with screenshots
- Include browser version and viewport size
- Note deviation from expected results
- Reference test case ID in bug reports

---

**Document End**
