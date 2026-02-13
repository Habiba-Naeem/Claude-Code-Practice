# User Story: Define Leave Types

**Story ID**: LEAVE-001
**Epic**: Leave Module Configuration
**Priority**: Must Have
**Story Points**: 5
**Sprint**: Sprint 1

## User Story

**As an** HR Administrator
**I want to** define and configure various types of leave (Annual Leave, Sick Leave, Travel Leave, etc.)
**So that** employees can request appropriate leave types according to company policies

## Description

The system must allow HR Administrators to create, configure, and manage different types of leave that align with organizational policies. Each leave type should have customizable properties including accrual rules, entitlement calculations, and approval workflows.

## Acceptance Criteria

### AC1: Create New Leave Type
**Given** I am logged in as an HR Administrator
**When** I navigate to Admin > Leave > Leave Types
**Then** I should see an option to "Add Leave Type"
**And** I can enter leave type details (name, description, color code)

### AC2: Configure Leave Type Properties
**Given** I am creating or editing a leave type
**When** I configure the leave type properties
**Then** I should be able to set:
- Leave type name (required, max 50 characters)
- Description (optional, max 250 characters)
- Color code for calendar display (color picker)
- Whether leave is paid or unpaid
- Whether leave requires documentation
- Minimum notice period (in days)
- Maximum consecutive days allowed
- Whether half-day leave is allowed
- Whether leave can be carried forward

### AC3: Set Accrual Rules
**Given** I am configuring a leave type
**When** I set accrual rules
**Then** I should be able to define:
- Accrual frequency (monthly, quarterly, annually, or fixed)
- Accrual amount per period
- Accrual start date (e.g., joining date, calendar year start)
- Maximum accrual cap
- Pro-rated calculation for new joiners

### AC4: Define Approval Workflow
**Given** I am configuring a leave type
**When** I define the approval workflow
**Then** I should be able to set:
- Single-level or multi-level approval
- Auto-approval conditions (e.g., if balance is sufficient)
- Escalation rules for pending approvals
- Covering officer requirement (mandatory/optional)

### AC5: View All Leave Types
**Given** I am logged in as an HR Administrator
**When** I navigate to Admin > Leave > Leave Types
**Then** I should see a list of all configured leave types with:
- Leave type name
- Total employees entitled
- Status (Active/Inactive)
- Actions (Edit, Deactivate, Delete)

### AC6: Edit Existing Leave Type
**Given** I have an existing leave type
**When** I click "Edit" on the leave type
**Then** I should be able to modify all properties except the leave type ID
**And** changes should be saved with an audit trail

### AC7: Deactivate Leave Type
**Given** I have an active leave type
**When** I deactivate the leave type
**Then** employees should not be able to request this leave type
**But** existing leave requests and balances should remain unchanged
**And** the leave type should be marked as "Inactive"

## Design Considerations

### UI/UX Requirements
- Form-based interface with clear sections (Basic Info, Accrual Rules, Approval Workflow)
- Color picker for calendar visualization
- Toggle switches for boolean properties
- Inline validation with real-time feedback
- Breadcrumb navigation: Admin > Leave > Leave Types
- Responsive design for tablet and desktop

### User Flow
1. Navigate to Admin Module
2. Select Leave Management
3. Click Leave Types
4. Click "Add Leave Type"
5. Fill in required fields
6. Configure accrual rules
7. Set approval workflow
8. Save and confirm

### Accessibility
- WCAG 2.1 AA compliance
- Keyboard navigation support
- Screen reader compatible labels
- Color contrast ratios meet accessibility standards
- Focus indicators on all interactive elements

## Technical Considerations

### Data Model
```sql
leave_types (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE,
  description VARCHAR(250),
  color_code VARCHAR(7),
  is_paid BOOLEAN DEFAULT TRUE,
  requires_documentation BOOLEAN DEFAULT FALSE,
  min_notice_days INT DEFAULT 0,
  max_consecutive_days INT,
  allow_half_day BOOLEAN DEFAULT TRUE,
  allow_carry_forward BOOLEAN DEFAULT FALSE,
  accrual_frequency ENUM('monthly', 'quarterly', 'annually', 'fixed'),
  accrual_amount DECIMAL(5,2),
  max_accrual_cap DECIMAL(5,2),
  approval_levels INT DEFAULT 1,
  auto_approve BOOLEAN DEFAULT FALSE,
  requires_covering_officer BOOLEAN DEFAULT FALSE,
  status ENUM('active', 'inactive') DEFAULT 'active',
  created_by INT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)
```

### Business Rules
1. Leave type name must be unique across the organization
2. Color codes must be distinct for calendar readability
3. Maximum consecutive days must be > 0 if specified
4. Minimum notice period cannot exceed 90 days
5. Deactivated leave types cannot be deleted if associated with leave requests
6. Changes to accrual rules apply to future accruals only

### Validation Rules
- Name: Required, 3-50 characters, alphanumeric with spaces
- Color code: Valid hex color format (#RRGGBB)
- Min notice days: 0-90
- Max consecutive days: 1-365
- Accrual amount: Positive number, max 2 decimal places

### Performance Requirements
- Page load time: < 2 seconds
- Form submission: < 1 second
- List view: Paginated (20 items per page)

## Dependencies

- Admin module authentication and authorization
- Organizational hierarchy setup
- User roles and permissions configuration

## Related Stories

- LEAVE-002: Configure Leave Entitlements (depends on this)
- LEAVE-003: Configure Leave Period (depends on this)
- LEAVE-010: Employee Leave Request (uses leave types)

## Edge Cases and Error Scenarios

1. **Duplicate Leave Type Name**: Display error "Leave type name already exists"
2. **Deactivating Last Active Leave Type**: Warn user before proceeding
3. **Deleting Leave Type with Existing Requests**: Prevent deletion, show error message
4. **Invalid Color Code**: Validate and show error message
5. **Concurrent Edit**: Implement optimistic locking, warn about conflicts

## Testing Notes

- Test creation of all standard leave types (Annual, Sick, Travel, Maternity, Paternity)
- Verify accrual calculations with different frequencies
- Test form validation for all fields
- Verify audit trail captures all changes
- Test deactivation and reactivation workflow
- Performance test with 50+ leave types
- Test concurrent editing by multiple admins

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Unit tests written and passing (>80% coverage)
- [ ] Integration tests for CRUD operations
- [ ] UI matches design specifications
- [ ] Form validation working correctly
- [ ] Accessibility requirements met (WCAG 2.1 AA)
- [ ] Security review completed (authorization checks)
- [ ] Performance benchmarks met
- [ ] Documentation updated (admin guide)
- [ ] Demo to stakeholders completed
- [ ] Code review approved
- [ ] Deployed to staging environment
- [ ] UAT sign-off received

---

**Created**: 2026-02-09
**Last Updated**: 2026-02-09
**Status**: Ready for Development
