# User Story: Configure Leave Entitlements

**Story ID**: LEAVE-002
**Epic**: Leave Module Configuration
**Priority**: Must Have
**Story Points**: 8
**Sprint**: Sprint 1

## User Story

**As an** HR Administrator
**I want to** assign and manage leave entitlements for employees
**So that** employees have accurate leave balances available for requesting leave

## Description

The system must allow HR Administrators to assign leave entitlements to employees either individually or in bulk. Entitlements should support pro-rated calculations for new joiners, automatic renewals, and carry-forward rules based on organizational policies.

## Acceptance Criteria

### AC1: Access Entitlement Management
**Given** I am logged in as an HR Administrator
**When** I navigate to Admin > Leave > Leave Entitlements
**Then** I should see options to:
- Add individual entitlement
- Bulk assign entitlements
- View existing entitlements
- Import entitlements from file

### AC2: Assign Individual Entitlement
**Given** I want to assign leave entitlement to a single employee
**When** I select "Add Entitlement"
**Then** I should be able to:
- Search and select an employee
- Select leave type from dropdown
- Select leave period
- Enter entitled days (with decimal support for half-days)
- Set carry forward amount (optional)
- Add notes/comments
- Save the entitlement

### AC3: Bulk Assign Entitlements
**Given** I want to assign entitlements to multiple employees
**When** I select "Bulk Assign"
**Then** I should be able to:
- Filter employees by (department, location, job title, employment type)
- Preview selected employees (with count)
- Select leave type
- Select leave period
- Enter entitled days
- Set pro-rated calculation option
- Preview total impact before confirming
- Execute bulk assignment

### AC4: Pro-rated Calculation for New Joiners
**Given** an employee joined mid-year
**When** I assign annual leave entitlement
**Then** the system should:
- Calculate pro-rated entitlement based on joining date
- Show calculation formula: (Total Days / 12) × Remaining Months
- Allow override of calculated amount
- Display both calculated and final amounts
- Save calculation method for audit

### AC5: Carry Forward Rules
**Given** I am assigning entitlements for a new leave period
**When** I configure carry forward settings
**Then** I should be able to:
- Enable/disable carry forward per leave type
- Set maximum carry forward days
- Set expiry date for carried forward leave
- Choose to add or replace previous balance
- Apply rules automatically during period transition

### AC6: View and Search Entitlements
**Given** I am on the Leave Entitlements page
**When** I view the entitlements list
**Then** I should see:
- Employee name and ID
- Leave type
- Leave period
- Entitled days
- Used days
- Balance
- Status (Active/Expired)
- Actions (Edit, Delete, View Details)
**And** I can filter by:
- Employee name/ID
- Department
- Leave type
- Leave period
- Status

### AC7: Edit Existing Entitlement
**Given** I have an existing entitlement
**When** I click "Edit"
**Then** I should be able to:
- Modify entitled days (with reason required)
- Add adjustment notes
- See adjustment history
- Save changes with audit trail
**And** the system should recalculate balances automatically

### AC8: Delete Entitlement
**Given** I have an entitlement with no leave taken
**When** I attempt to delete it
**Then** the system should:
- Show confirmation dialog with warning
- Prevent deletion if leave has been taken (show error)
- Allow deletion only if balance = entitled days
- Log deletion in audit trail

### AC9: Import Entitlements from File
**Given** I have entitlement data in CSV/Excel format
**When** I select "Import Entitlements"
**Then** I should be able to:
- Download template file
- Upload my file (CSV or XLSX)
- See validation results (success/error rows)
- Review errors with specific error messages
- Confirm import of valid rows only
- See import summary report

### AC10: Automatic Entitlement Renewal
**Given** a leave period is ending
**When** the new period begins
**Then** the system should:
- Automatically create entitlements for the new period
- Apply carry forward rules from previous period
- Send notifications to employees about new balances
- Generate renewal report for HR review

## Design Considerations

### UI/UX Requirements
- Two-tab interface: "Individual Assignment" and "Bulk Assignment"
- Employee search with autocomplete (min 3 characters)
- Multi-select checkboxes for bulk operations
- Preview modal before bulk assignment execution
- Color-coded status indicators (Active=green, Expired=gray)
- Progress bar for bulk operations
- Export to Excel functionality
- Inline editing for quick adjustments

### User Flow
1. Navigate to Admin > Leave > Leave Entitlements
2. Choose assignment method (Individual/Bulk)
3. Select employees and leave type
4. Enter entitlement details
5. Review and confirm
6. System processes and shows confirmation

### Accessibility
- WCAG 2.1 AA compliance
- Keyboard navigation for all functions
- Screen reader announcements for bulk operations
- Clear error messages with focus management
- High contrast mode support

## Technical Considerations

### Data Model
```sql
leave_entitlements (
  id INT PRIMARY KEY,
  employee_id INT NOT NULL,
  leave_type_id INT NOT NULL,
  leave_period_id INT NOT NULL,
  entitled_days DECIMAL(5,2) NOT NULL,
  carried_forward_days DECIMAL(5,2) DEFAULT 0,
  used_days DECIMAL(5,2) DEFAULT 0,
  balance DECIMAL(5,2) GENERATED ALWAYS AS (entitled_days + carried_forward_days - used_days),
  is_pro_rated BOOLEAN DEFAULT FALSE,
  pro_rated_calculation TEXT,
  notes TEXT,
  status ENUM('active', 'expired') DEFAULT 'active',
  created_by INT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE KEY uk_employee_leave_period (employee_id, leave_type_id, leave_period_id)
)

leave_entitlement_adjustments (
  id INT PRIMARY KEY,
  entitlement_id INT NOT NULL,
  previous_days DECIMAL(5,2),
  new_days DECIMAL(5,2),
  adjustment_reason TEXT,
  adjusted_by INT,
  adjusted_at TIMESTAMP
)
```

### Business Rules
1. One entitlement per employee per leave type per period
2. Entitled days must be >= 0 and <= 365
3. Pro-rated calculation: (Annual Entitlement / 12) × Months Remaining (rounded to 2 decimals)
4. Carry forward cannot exceed maximum defined in leave type
5. Adjustments require mandatory reason if changing entitled days
6. Used days cannot be manually modified (calculated from approved leave)
7. Balance is auto-calculated: Entitled + Carried Forward - Used

### Validation Rules
- Employee ID: Must be active employee
- Leave Type: Must be active leave type
- Leave Period: Must be current or future period
- Entitled Days: 0-365, max 2 decimal places
- Carried Forward: Cannot exceed leave type maximum
- Import file: Max 1000 rows per import

### Performance Requirements
- Individual assignment: < 2 seconds
- Bulk assignment (100 employees): < 10 seconds with progress indicator
- Import processing (1000 rows): < 30 seconds
- Search and filter: < 1 second
- Page load: < 2 seconds

## Dependencies

- LEAVE-001: Define Leave Types (must be completed first)
- LEAVE-003: Configure Leave Period (must be completed first)
- Employee module (PIM) for employee data
- Organizational hierarchy for filtering

## Related Stories

- LEAVE-010: Employee Leave Request (uses entitlement balance)
- LEAVE-015: View Leave Balance (displays entitlement)
- LEAVE-012: HR Admin Leave Management (adjustment functionality)

## Edge Cases and Error Scenarios

1. **Duplicate Entitlement**: Prevent duplicate (employee + leave type + period), show error
2. **Employee Left Organization**: Warn when assigning to terminated employees
3. **Negative Balance**: Allow but flag for HR review
4. **Period Overlap**: Prevent entitlement in overlapping periods
5. **Import Validation Errors**: Show line-by-line errors with specific messages
6. **Concurrent Editing**: Implement optimistic locking
7. **Bulk Operation Timeout**: Process in batches, show progress
8. **Carry Forward Expiry**: Auto-expire carried forward days on specified date

## Testing Notes

- Test individual assignment with all leave types
- Test bulk assignment with 500+ employees
- Verify pro-rated calculations for various joining dates
- Test carry forward rules across period transitions
- Test import with valid and invalid data
- Verify unique constraint enforcement
- Test adjustment history and audit trail
- Performance test bulk operations
- Test concurrent entitlement creation
- Verify balance calculations after adjustments

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Unit tests written and passing (>80% coverage)
- [ ] Integration tests for all assignment methods
- [ ] Pro-rated calculation accuracy verified
- [ ] Bulk operation performance tested (1000+ employees)
- [ ] Import/export functionality working
- [ ] UI matches design specifications
- [ ] Accessibility requirements met (WCAG 2.1 AA)
- [ ] Security review completed (authorization checks)
- [ ] Performance benchmarks met
- [ ] Documentation updated (admin guide, user guide)
- [ ] Demo to stakeholders completed
- [ ] Code review approved
- [ ] Deployed to staging environment
- [ ] UAT sign-off received

---

**Created**: 2026-02-09
**Last Updated**: 2026-02-09
**Status**: Ready for Development
