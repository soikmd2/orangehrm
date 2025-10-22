# OrangeHRM - Injected Bugs Documentation

## Purpose
This document details all bugs intentionally injected into the OrangeHRM codebase for software testing practice. These bugs are designed to challenge testers to discover them through various testing techniques including functional testing, boundary value analysis, integration testing, and edge case testing.

## Branch Information
- **Branch Name**: `bug-injection-testing`
- **Base Branch**: `main`
- **Total Bugs Injected**: 7
- **Difficulty Levels**: Easy (2), Medium (3), Hard (2)

---

## Bug List

### BUG-001: Password Reset Token Timeout Off-By-One Error
**Severity**: Medium
**Type**: Logic Error / Boundary Value Bug
**Difficulty**: Medium
**Module**: Authentication

**File**: `src/plugins/orangehrmAuthenticationPlugin/Service/PasswordStrengthService.php`
**Line**: 391
**Function**: `isResetCodeTimeOut()`

#### Description
The password reset token expiration check has an off-by-one error. The original code checked if time difference is `> 1` hour, but the bug changes it to `>= 1` hour, causing tokens to expire at exactly 1 hour instead of after 1 hour.

#### Bug Details
```php
// BUGGY CODE (line 391)
return $timeDiff >= 1;

// CORRECT CODE
return $timeDiff > 1;
```

#### Impact
- Password reset links expire 1 millisecond earlier than intended
- Users who try to use reset link at exactly the 60-minute mark will see an "expired link" error
- Requirement violated: REQ-AUTH-012a (24-hour expiry, but logic uses 1 hour)

#### How to Detect
1. **Boundary Value Testing**: Test password reset at exactly 59:59, 60:00, and 60:01 minutes
2. **Requirements Verification**: Check if expiry time matches documented 24-hour requirement
3. **Edge Case Testing**: Use automated test to trigger reset at precise 1-hour mark

#### Steps to Reproduce
1. Request a password reset email
2. Wait exactly 60 minutes (not 60 minutes and 1 second)
3. Click the reset link from email
4. **Expected**: Link should work (within 1-hour window)
5. **Actual**: Link shows as expired

---

### BUG-002: Password Length Validation Logic Error
**Severity**: High
**Type**: Logic Error
**Difficulty**: Easy
**Module**: Authentication

**File**: `src/plugins/orangehrmAuthenticationPlugin/Service/PasswordStrengthService.php`
**Line**: 164
**Function**: `checkMinPasswordLength()`

#### Description
The password minimum length validation has an incorrect comparison operator. Changed from `<` to `<=`, which means passwords of exactly the minimum length are now incorrectly flagged as invalid.

#### Bug Details
```php
// BUGGY CODE (line 164)
return $this->getTextHelper()->strLength($password) <= $minLength;

// CORRECT CODE
return $this->getTextHelper()->strLength($password) < $minLength;
```

#### Impact
- If minimum password length is set to 8 characters, an 8-character password will be rejected
- Passwords must now be minLength + 1 characters to pass validation
- Violates REQ-AUTH-005: "System shall enforce password minimum length (8 characters)"

#### How to Detect
1. **Boundary Value Testing**: Test passwords of length 7, 8, and 9 characters when min is 8
2. **Equivalence Partitioning**: Test valid password at exact minimum length
3. **Functional Testing**: Attempt to set password to exactly 8 characters

#### Steps to Reproduce
1. Go to user creation or password change form
2. Set minimum password length configuration to 8 (default)
3. Enter a password that is exactly 8 characters (e.g., "Pass1234")
4. **Expected**: Password should be accepted
5. **Actual**: Password is rejected with "Password must be at least 8 characters" error

---

### BUG-003: Missing Return Value in Employee Update
**Severity**: Low
**Type**: Code Quality Bug / Potential State Bug
**Difficulty**: Medium
**Module**: PIM (Personnel Information Management)

**File**: `src/plugins/orangehrmPimPlugin/Service/EmployeeService.php`
**Line**: 192
**Function**: `updateEmployeeJobDetails()`

#### Description
The function `updateEmployeeJobDetails()` calls `saveEmployee()` which returns an updated Employee object, but doesn't assign the return value back to the `$employee` variable. While this doesn't cause immediate failure (void return type), it may cause subtle issues if callers expect the employee object to be updated after save.

#### Bug Details
```php
// BUGGY CODE (line 192)
$this->saveEmployee($employee);

// CORRECT CODE
$employee = $this->saveEmployee($employee);
```

#### Impact
- The local `$employee` variable may have stale data after save
- If Doctrine creates a proxy or manages the entity differently, downstream code might not see persisted changes
- Inconsistent with `updateEmployeePersonalDetails()` which does assign the return value

#### How to Detect
1. **Code Review**: Compare with similar method `updateEmployeePersonalDetails()` at line 182
2. **Integration Testing**: Update job details and immediately read back the same field
3. **Unit Testing**: Mock the DAO and verify entity state after update

#### Steps to Reproduce
1. Update an employee's job title through API
2. In the same request/transaction, try to access the updated job title from the employee object
3. **Expected**: Updated value should be available
4. **Actual**: May return old value depending on ORM behavior

---

### BUG-004: Inverted Logic in Leave Entitlement Deletion Check
**Severity**: Critical
**Type**: Logic Error
**Difficulty**: Easy
**Module**: Leave Management

**File**: `src/plugins/orangehrmLeavePlugin/Service/LeaveEntitlementService.php`
**Line**: 97
**Function**: `isDeletable()`

#### Description
The boolean logic for determining if a leave entitlement can be deleted is inverted. The original code returns `!($entitlement->getDaysUsed() > 0)` (can delete if NO days used), but the bug removes the NOT operator, so it returns `true` when days ARE used.

#### Bug Details
```php
// BUGGY CODE (line 97)
return $entitlement->getDaysUsed() > 0;

// CORRECT CODE
return !$entitlement->getDaysUsed() > 0;
// OR: return $entitlement->getDaysUsed() == 0;
```

#### Impact
- Leave entitlements that HAVE been used can now be deleted
- Leave entitlements that have NOT been used CANNOT be deleted
- Data integrity violation: allows deletion of records that are referenced by leave requests
- Violates business rule: "System shall prevent deletion of entitlements with used days"

#### How to Detect
1. **Functional Testing**: Try to delete a leave entitlement after using some days
2. **Negative Testing**: Try to delete an unused leave entitlement
3. **Data Integrity Testing**: Delete used entitlement and check if related leave records become orphaned

#### Steps to Reproduce
1. Create a leave entitlement for an employee (e.g., 10 days annual leave)
2. Submit and approve a leave request that uses 2 days
3. Attempt to delete the leave entitlement
4. **Expected**: Deletion should be prevented with error "Cannot delete entitlement with used days"
5. **Actual**: Deletion succeeds, potentially breaking leave balance calculations

---

### BUG-005: Missing Null Check in Timesheet Calculation
**Severity**: Medium
**Type**: Null Pointer / Missing Validation
**Difficulty**: Hard
**Module**: Time & Attendance

**File**: `src/plugins/orangehrmTimePlugin/Service/TimesheetService.php`
**Line**: 140
**Function**: `getTimesheetData()`

#### Description
Removed a null check before accessing an array element. The original code verified that `$timesheetColumns[$date]` exists before calling a method on it. The bug removes this check, which can cause a fatal error if a date is missing from the columns array.

#### Bug Details
```php
// BUGGY CODE (line 140)
$timesheetColumns[$date]->incrementTotal($timesheetItem->getDuration());

// CORRECT CODE
if ($timesheetColumns[$date] instanceof TimesheetColumn) {
    $timesheetColumns[$date]->incrementTotal($timesheetItem->getDuration());
}
```

#### Impact
- PHP Fatal Error: "Call to a member function on null" or "Undefined array key"
- Application crash when processing timesheets with unexpected date entries
- Affects timesheet total calculation and display
- Edge case: occurs when timesheet items exist for dates outside the timesheet period

#### How to Detect
1. **Edge Case Testing**: Add timesheet entry for date outside the timesheet period
2. **Integration Testing**: Import timesheet data with malformed dates
3. **Error Log Monitoring**: Check for PHP fatal errors during timesheet operations
4. **Negative Testing**: Manually insert database record with invalid date

#### Steps to Reproduce (Requires Database Access)
1. Create a timesheet for period 2024-01-01 to 2024-01-07
2. Directly insert a timesheet_item record in database with date 2024-01-15 (outside period)
3. Load the timesheet in the application
4. **Expected**: Gracefully handle or skip the invalid entry
5. **Actual**: Application crashes with fatal error

---

### BUG-006: Email Validator Rejects Empty Strings
**Severity**: Low
**Type**: Validation Logic Change
**Difficulty**: Medium
**Module**: Core / Validation

**File**: `src/plugins/orangehrmCorePlugin/Api/V2/Validator/Rules/Email.php`
**Line**: 38
**Function**: `validate()`

#### Description
The email validator originally allowed empty strings (returning `true` for empty input), but the bug changes this to reject empty strings (returning `false`). This affects optional email fields throughout the application.

#### Bug Details
```php
// BUGGY CODE (line 37-39)
if ((string) $input === "") {
    return false;
}

// CORRECT CODE
if ((string) $input === "") {
    return true;
}
```

#### Impact
- Optional email fields now require a value
- Cannot leave email fields blank in forms where email is optional
- Affects: emergency contact email, employee personal email (optional), etc.
- Violates pattern: empty = optional/not-provided (standard REST API practice)

#### How to Detect
1. **Functional Testing**: Try to save an employee record without providing optional email
2. **API Testing**: POST request with empty string for optional email field
3. **Requirements Testing**: Verify if email fields are truly required or optional
4. **Regression Testing**: Check if previously working "no email" scenarios now fail

#### Steps to Reproduce
1. Navigate to PIM > Add Employee
2. Fill in required fields (First Name, Last Name)
3. Leave "Work Email" field empty (it's optional per requirements)
4. Click Save
5. **Expected**: Employee record should be created successfully
6. **Actual**: Validation error: "Invalid email format"

---

### BUG-007: Date Range Function Excludes End Date
**Severity**: High
**Type**: Off-By-One Error
**Difficulty**: Hard
**Module**: Core / Date Utilities

**File**: `src/plugins/orangehrmCorePlugin/Service/DateTimeHelperService.php`
**Line**: 158
**Function**: `dateRange()`

#### Description
The date range function has an off-by-one error that excludes the end date from the returned array. Changed loop condition from `<=` to `<`, causing the function to stop one day before the intended end date.

#### Bug Details
```php
// BUGGY CODE (line 158)
} while ($currentDateTime < $toDateTime);

// CORRECT CODE
} while ($currentDateTime <= $toDateTime);
```

#### Impact
- All date ranges are missing the final day
- Affects: timesheet periods, leave request date calculations, report date ranges
- Example: Requesting leave for Jan 1-7 will only create entries for Jan 1-6
- Critical impact on leave balance calculations and timesheet hours
- Violates multiple requirements expecting inclusive date ranges

#### How to Detect
1. **Functional Testing**: Submit leave request for 5 days, check if only 4 days are deducted
2. **Integration Testing**: Create weekly timesheet (Mon-Sun), verify it has 7 days not 6
3. **Unit Testing**: Call `dateRange('2024-01-01', '2024-01-07')` and count returned dates
4. **Data Verification**: Check if timesheet has entries for all 7 days including last day

#### Steps to Reproduce
1. Go to Leave > Apply Leave
2. Select leave dates: From Date = 2024-10-21, To Date = 2024-10-25 (5 days: Mon-Fri)
3. Select full-day leave for all days
4. Submit leave request
5. Check leave balance after approval
6. **Expected**: 5 days should be deducted from leave balance
7. **Actual**: Only 4 days are deducted (Oct 21-24, excluding Oct 25)

**Alternative Test**:
1. Go to Time > My Timesheet
2. View any weekly timesheet (should show Mon-Sun = 7 days)
3. Count the number of date columns displayed
4. **Expected**: 7 columns (Monday through Sunday inclusive)
5. **Actual**: 6 columns (Monday through Saturday, Sunday is missing)

---

## Testing Strategy Recommendations

### 1. **Boundary Value Analysis**
Focus on testing at exact boundaries:
- BUG-001: Test at 59:59, 60:00, 60:01 minutes
- BUG-002: Test passwords of length minLength-1, minLength, minLength+1
- BUG-007: Test date ranges with single day, multiple days, edge of month/year

### 2. **Equivalence Partitioning**
Test valid and invalid input classes:
- BUG-002: Valid password (8+ chars), Invalid password (<8 chars), Boundary password (exactly 8)
- BUG-006: Valid email, Invalid email, Empty email, Null email

### 3. **State Transition Testing**
Test workflow state changes:
- BUG-004: Test deletion in different states (unused, partially used, fully used)
- BUG-001: Test token in different states (fresh, near-expiry, at-expiry, expired)

### 4. **Integration Testing**
Test interactions between modules:
- BUG-003: Update employee and immediately query same data
- BUG-005: Test timesheet with edge case dates
- BUG-007: Test leave request flow end-to-end with date calculations

### 5. **Negative Testing**
Test error handling and edge cases:
- BUG-004: Attempt invalid deletions
- BUG-005: Input malformed timesheet data
- BUG-006: Submit forms with various empty field combinations

### 6. **Data Integrity Testing**
Verify data consistency:
- BUG-004: Check orphaned records after deletion
- BUG-007: Verify leave balance matches expected deduction

---

## Bug Detection Difficulty Ratings

### Easy (2 bugs)
- **BUG-002**: Password length validation - immediately obvious in functional testing
- **BUG-004**: Leave entitlement deletion logic - quickly found through negative testing

### Medium (3 bugs)
- **BUG-001**: Password reset timeout - requires precise timing or boundary testing
- **BUG-003**: Missing return value - requires code review or integration testing
- **BUG-006**: Email validator - requires testing optional fields

### Hard (2 bugs)
- **BUG-005**: Null check in timesheet - requires edge case data or direct database manipulation
- **BUG-007**: Date range off-by-one - subtle bug requiring careful counting and data verification

---

## Test Case Priority Matrix

| Bug | Functional | Boundary | Integration | Negative | Code Review |
|-----|-----------|----------|-------------|----------|-------------|
| 001 | ✓         | ✓✓       | ✓           | -        | ✓           |
| 002 | ✓✓        | ✓✓       | -           | -        | ✓           |
| 003 | ✓         | -        | ✓✓          | -        | ✓✓          |
| 004 | ✓✓        | -        | ✓           | ✓✓       | ✓           |
| 005 | ✓         | -        | ✓✓          | ✓✓       | ✓           |
| 006 | ✓✓        | -        | ✓           | ✓        | ✓           |
| 007 | ✓✓        | ✓        | ✓✓          | -        | ✓           |

✓✓ = Primary detection method
✓ = Secondary detection method
\- = Not applicable

---

## Notes for Testers

1. **Do not look at the source code diff** if you want authentic testing practice
2. Use black-box testing techniques first, then white-box techniques
3. Document each bug found with:
   - Steps to reproduce
   - Expected vs Actual behavior
   - Screenshot/evidence
   - Severity assessment
4. Track time spent finding each bug to measure difficulty
5. Compare your findings against this document after completing testing

---

## Commit Information

All bugs were injected in a single commit on the `bug-injection-testing` branch for easy reversion.

To revert all bugs:
```bash
git checkout main
git branch -D bug-injection-testing
```

To compare changes:
```bash
git diff main..bug-injection-testing
```

---

**Document Version**: 1.0
**Last Updated**: 2024
**Total Test Scenarios**: 7 primary bugs + multiple sub-cases
**Estimated Testing Time**: 6-12 hours for complete discovery

