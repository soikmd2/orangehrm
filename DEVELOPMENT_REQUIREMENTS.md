# OrangeHRM Development Requirements Specification

## Document Information
- **Application**: OrangeHRM (Open Source Human Resource Management System)
- **Version**: 5.7
- **Purpose**: Development requirements for practicing Requirement Analysis and Software Testing
- **Document Type**: Retroactive Requirements Documentation

---

## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for the OrangeHRM system. It serves as a comprehensive reference for requirement analysis, test planning, and quality assurance activities.

### 1.2 Scope
OrangeHRM is a web-based Human Resource Management System designed to manage employee information, leave requests, time tracking, recruitment, performance management, and administrative tasks for organizations of all sizes.

### 1.3 System Overview
- **Architecture**: Plugin-based modular architecture
- **Technology Stack**: PHP 8.3, MySQL/MariaDB, Symfony Framework, Doctrine ORM
- **Deployment**: Web application with Docker support
- **Authentication**: Multi-provider support (LDAP, OAuth, OpenID)

---

## 2. System Modules

### 2.1 Core Modules
1. Admin Module
2. PIM (Personnel Information Management) Module
3. Leave Management Module
4. Time & Attendance Module
5. Recruitment Module
6. Performance Management Module
7. Dashboard Module
8. Authentication & Authorization Module
9. Buzz (Social Feed) Module
10. Corporate Directory Module
11. Claim Management Module
12. Maintenance & System Check Module

---

## 3. Functional Requirements

### 3.1 Admin Module (orangehrmAdminPlugin)

#### 3.1.1 User Management
- **REQ-ADMIN-001**: System shall allow administrators to create, update, and delete user accounts
- **REQ-ADMIN-002**: System shall support user role assignment with predefined roles (Admin, ESS, Supervisor)
- **REQ-ADMIN-003**: System shall validate username uniqueness during user creation
- **REQ-ADMIN-003a**: System shall enforce username length between 5 and 40 characters
- **REQ-ADMIN-003b**: System shall allow only alphanumeric characters, underscores, and hyphens in usernames
- **REQ-ADMIN-004**: System shall enforce password complexity requirements
- **REQ-ADMIN-004a**: System shall require password length between 8 and 64 characters
- **REQ-ADMIN-004b**: System shall require at least one uppercase letter, one lowercase letter, one number in passwords
- **REQ-ADMIN-004c**: System shall display password strength indicator (Weak, Medium, Strong, Very Strong)
- **REQ-ADMIN-005**: System shall allow user account activation/deactivation
- **REQ-ADMIN-005a**: System shall prevent deletion of currently logged-in user account
- **REQ-ADMIN-005b**: System shall prevent users from deactivating their own accounts

#### 3.1.2 Organization Structure
- **REQ-ADMIN-006**: System shall allow definition of organizational hierarchy using subunits
- **REQ-ADMIN-006a**: System shall support subunit name length between 1 and 100 characters
- **REQ-ADMIN-006b**: System shall prevent circular references in organizational hierarchy
- **REQ-ADMIN-006c**: System shall prevent deletion of subunits with assigned employees
- **REQ-ADMIN-007**: System shall support multiple levels of organizational structure
- **REQ-ADMIN-007a**: System shall support organizational hierarchy depth up to 5 levels
- **REQ-ADMIN-008**: System shall maintain organization general information (name, registration number, tax ID, phone, fax, email, address)
- **REQ-ADMIN-008a**: System shall require organization name with maximum length of 100 characters
- **REQ-ADMIN-008b**: System shall validate email format for organization email
- **REQ-ADMIN-008c**: System shall validate phone number format (numbers, +, -, (), spaces only)
- **REQ-ADMIN-009**: System shall allow configuration of operational locations
- **REQ-ADMIN-009a**: System shall enforce location name uniqueness within organization
- **REQ-ADMIN-009b**: System shall support maximum 250 characters for location address fields

#### 3.1.3 Job Management
- **REQ-ADMIN-010**: System shall allow creation and management of job titles
- **REQ-ADMIN-010a**: System shall enforce job title uniqueness within organization
- **REQ-ADMIN-010b**: System shall support job title name length between 1 and 100 characters
- **REQ-ADMIN-010c**: System shall prevent deletion of job titles assigned to employees
- **REQ-ADMIN-011**: System shall support job specifications with file attachments
- **REQ-ADMIN-011a**: System shall limit job specification file size to maximum 1MB
- **REQ-ADMIN-011b**: System shall accept only PDF, DOC, DOCX file formats for job specifications
- **REQ-ADMIN-012**: System shall allow definition of job categories
- **REQ-ADMIN-012a**: System shall enforce job category name uniqueness
- **REQ-ADMIN-013**: System shall support employment status types (Full-Time, Part-Time, Contract, etc.)
- **REQ-ADMIN-014**: System shall allow pay grade definition with currency-specific salary ranges
- **REQ-ADMIN-014a**: System shall validate minimum salary is less than or equal to maximum salary
- **REQ-ADMIN-014b**: System shall support salary values with up to 2 decimal places
- **REQ-ADMIN-014c**: System shall support salary range from 0 to 999,999,999.99

#### 3.1.4 Qualifications Management
- **REQ-ADMIN-015**: System shall maintain a library of skills
- **REQ-ADMIN-016**: System shall maintain education levels
- **REQ-ADMIN-017**: System shall maintain licenses/certifications
- **REQ-ADMIN-018**: System shall maintain languages
- **REQ-ADMIN-019**: System shall maintain memberships

#### 3.1.5 Nationality and Location
- **REQ-ADMIN-020**: System shall support configuration of nationalities
- **REQ-ADMIN-021**: System shall support operational countries with provinces
- **REQ-ADMIN-022**: System shall manage office locations with complete address information

#### 3.1.6 Work Shifts
- **REQ-ADMIN-023**: System shall allow creation of work shifts with name, working hours, and assigned employees
- **REQ-ADMIN-023a**: System shall enforce work shift name length between 1 and 50 characters
- **REQ-ADMIN-023b**: System shall support work hours from 1 to 24 hours per day
- **REQ-ADMIN-024**: System shall support multiple employees per work shift
- **REQ-ADMIN-024a**: System shall allow minimum 0 and maximum 500 employees per work shift
- **REQ-ADMIN-025**: System shall validate work shift time ranges (start time < end time)
- **REQ-ADMIN-025a**: System shall use 24-hour time format (HH:MM) for work shift times
- **REQ-ADMIN-025b**: System shall handle overnight shifts (e.g., 23:00 to 07:00)

#### 3.1.7 Email Configuration
- **REQ-ADMIN-026**: System shall support SMTP email configuration
- **REQ-ADMIN-027**: System shall allow email notification subscription management
- **REQ-ADMIN-028**: System shall send automated email notifications for configured events

---

### 3.2 PIM Module (Personnel Information Management)

#### 3.2.1 Employee Management
- **REQ-PIM-001**: System shall allow creation of employee records with mandatory fields (first name, last name)
- **REQ-PIM-001a**: System shall enforce first name length between 1 and 30 characters
- **REQ-PIM-001b**: System shall enforce last name length between 1 and 30 characters
- **REQ-PIM-001c**: System shall enforce middle name maximum length of 30 characters when provided
- **REQ-PIM-001d**: System shall accept only alphabetic characters and spaces in names
- **REQ-PIM-002**: System shall auto-generate unique employee numbers
- **REQ-PIM-002a**: System shall generate sequential employee numbers starting from 1
- **REQ-PIM-002b**: System shall not allow manual modification of auto-generated employee numbers
- **REQ-PIM-003**: System shall support optional employee ID (custom identifier)
- **REQ-PIM-003a**: System shall enforce employee ID uniqueness when provided
- **REQ-PIM-003b**: System shall support employee ID length up to 50 characters
- **REQ-PIM-004**: System shall store employee personal details (middle name, nickname, gender, marital status, date of birth, nationality)
- **REQ-PIM-004a**: System shall validate date of birth is not in the future
- **REQ-PIM-004b**: System shall validate employee age is at least 16 years
- **REQ-PIM-004c**: System shall validate employee age is not more than 100 years
- **REQ-PIM-005**: System shall support employee photograph upload and management
- **REQ-PIM-005a**: System shall limit photograph file size to maximum 1MB
- **REQ-PIM-005b**: System shall accept only JPG, PNG, GIF image formats
- **REQ-PIM-005c**: System shall reject images smaller than 10x10 pixels
- **REQ-PIM-006**: System shall track employee status (Active, Terminated)
- **REQ-PIM-006a**: System shall default new employees to "Active" status
- **REQ-PIM-006b**: System shall allow status transition from Active to Terminated only
- **REQ-PIM-006c**: System shall not allow reverting Terminated status to Active
- **REQ-PIM-007**: System shall support gender options: Male, Female, Other

#### 3.2.2 Contact Information
- **REQ-PIM-008**: System shall store employee contact details (address, phone, email, mobile)
- **REQ-PIM-008a**: System shall validate email format (user@domain.tld pattern)
- **REQ-PIM-008b**: System shall support phone number length between 7 and 25 characters
- **REQ-PIM-008c**: System shall support address field length up to 250 characters
- **REQ-PIM-009**: System shall support emergency contacts with relationship information
- **REQ-PIM-009a**: System shall require name and phone number for emergency contacts
- **REQ-PIM-010**: System shall allow multiple emergency contacts per employee
- **REQ-PIM-010a**: System shall support minimum 0 and maximum 10 emergency contacts per employee

#### 3.2.3 Job Details
- **REQ-PIM-011**: System shall assign job title to employees
- **REQ-PIM-012**: System shall assign employment status to employees
- **REQ-PIM-013**: System shall assign job category to employees
- **REQ-PIM-014**: System shall track joined date and probation completion date
- **REQ-PIM-015**: System shall assign employees to subunits (departments)
- **REQ-PIM-016**: System shall assign work location to employees
- **REQ-PIM-017**: System shall support reporting structure (supervisors and subordinates)

#### 3.2.4 Salary and Compensation
- **REQ-PIM-018**: System shall store employee salary information with pay grade
- **REQ-PIM-019**: System shall support multiple salary components per employee
- **REQ-PIM-020**: System shall track salary effective dates and comments

#### 3.2.5 Qualifications
- **REQ-PIM-021**: System shall allow assignment of work experience records
- **REQ-PIM-022**: System shall allow assignment of education qualifications
- **REQ-PIM-023**: System shall allow assignment of skills with proficiency levels
- **REQ-PIM-024**: System shall allow assignment of languages with fluency levels
- **REQ-PIM-025**: System shall allow assignment of licenses with issue and expiry dates
- **REQ-PIM-026**: System shall allow assignment of memberships with subscription details

#### 3.2.6 Dependents and Immigration
- **REQ-PIM-027**: System shall store dependent information (name, relationship, date of birth)
- **REQ-PIM-028**: System shall store immigration documents (passport, visa) with issue and expiry dates
- **REQ-PIM-029**: System shall support multiple dependents per employee

#### 3.2.7 Custom Fields
- **REQ-PIM-030**: System shall support custom fields for employee records
- **REQ-PIM-031**: System shall allow administrators to define custom field types and properties

#### 3.2.8 Data Import
- **REQ-PIM-032**: System shall support bulk employee data import via CSV
- **REQ-PIM-032a**: System shall limit CSV file size to maximum 10MB
- **REQ-PIM-032b**: System shall support maximum 1000 records per CSV import
- **REQ-PIM-032c**: System shall enforce UTF-8 encoding for CSV files
- **REQ-PIM-033**: System shall validate imported data before processing
- **REQ-PIM-033a**: System shall validate all mandatory fields are present in CSV
- **REQ-PIM-033b**: System shall validate data types and formats for each field
- **REQ-PIM-033c**: System shall reject entire import if any record fails validation
- **REQ-PIM-033d**: System shall provide row-by-row validation error details
- **REQ-PIM-034**: System shall provide import error reporting
- **REQ-PIM-034a**: System shall display total records processed, succeeded, and failed
- **REQ-PIM-034b**: System shall allow download of error report in CSV format

#### 3.2.9 Termination
- **REQ-PIM-035**: System shall support employee termination with reason and date
- **REQ-PIM-036**: System shall maintain termination reasons configuration
- **REQ-PIM-037**: System shall change employee status to "Terminated" upon termination

---

### 3.3 Leave Management Module

#### 3.3.1 Leave Types
- **REQ-LEAVE-001**: System shall allow configuration of leave types (Annual, Sick, Casual, etc.)
- **REQ-LEAVE-002**: System shall support leave type properties (name, entitlement, carry forward rules)
- **REQ-LEAVE-003**: System shall allow enabling/disabling leave types

#### 3.3.2 Leave Entitlements
- **REQ-LEAVE-004**: System shall assign leave entitlements to employees based on leave type
- **REQ-LEAVE-005**: System shall calculate available leave balance
- **REQ-LEAVE-006**: System shall track used and pending leave
- **REQ-LEAVE-007**: System shall support carry forward of unused leave to next period

#### 3.3.3 Leave Requests
- **REQ-LEAVE-008**: System shall allow employees to submit leave requests
- **REQ-LEAVE-008a**: System shall prevent leave requests for past dates
- **REQ-LEAVE-008b**: System shall prevent leave requests more than 365 days in future
- **REQ-LEAVE-009**: System shall support leave request for single or multiple days
- **REQ-LEAVE-009a**: System shall support maximum 60 consecutive days per leave request
- **REQ-LEAVE-010**: System shall support partial day leave (half-day AM/PM, specify time)
- **REQ-LEAVE-010a**: System shall calculate half-day as 0.5 days from leave balance
- **REQ-LEAVE-010b**: System shall calculate specified time in hours (1-8 hours per day)
- **REQ-LEAVE-011**: System shall calculate leave duration in days and hours
- **REQ-LEAVE-011a**: System shall exclude weekends from leave duration calculation
- **REQ-LEAVE-011b**: System shall exclude holidays from leave duration calculation
- **REQ-LEAVE-012**: System shall validate leave balance before submission
- **REQ-LEAVE-012a**: System shall prevent submission if insufficient leave balance
- **REQ-LEAVE-012b**: System shall display available balance during leave request creation
- **REQ-LEAVE-013**: System shall require comments for leave requests
- **REQ-LEAVE-013a**: System shall enforce comment length between 1 and 250 characters
- **REQ-LEAVE-014**: System shall support leave request attachments
- **REQ-LEAVE-014a**: System shall limit attachment file size to 1MB per file
- **REQ-LEAVE-014b**: System shall allow maximum 5 attachments per leave request

#### 3.3.4 Leave Status and Workflow
- **REQ-LEAVE-015**: System shall support leave statuses: Pending Approval, Approved, Rejected, Cancelled, Taken
- **REQ-LEAVE-015a**: System shall transition status from Pending Approval to Approved/Rejected only
- **REQ-LEAVE-015b**: System shall transition status from Approved to Cancelled/Taken only
- **REQ-LEAVE-015c**: System shall not allow status transitions from Rejected or Cancelled
- **REQ-LEAVE-015d**: System shall auto-update Approved to Taken status on leave end date
- **REQ-LEAVE-016**: System shall identify weekends and exclude from leave calculation
- **REQ-LEAVE-016a**: System shall use configurable weekend days (default Saturday-Sunday)
- **REQ-LEAVE-017**: System shall identify holidays and exclude from leave calculation
- **REQ-LEAVE-017a**: System shall check holiday calendar for leave period dates
- **REQ-LEAVE-018**: System shall send leave requests to supervisor for approval
- **REQ-LEAVE-018a**: System shall route to immediate supervisor based on reporting structure
- **REQ-LEAVE-018b**: System shall notify supervisor via email upon leave submission
- **REQ-LEAVE-019**: System shall allow supervisors to approve or reject leave requests
- **REQ-LEAVE-019a**: System shall require rejection comments with minimum 1 character
- **REQ-LEAVE-020**: System shall allow employees to cancel pending or approved leave
- **REQ-LEAVE-020a**: System shall prevent cancellation of leave in Taken, Rejected, or Cancelled status
- **REQ-LEAVE-020b**: System shall prevent cancellation of leave on or after start date
- **REQ-LEAVE-021**: System shall update leave balance upon approval
- **REQ-LEAVE-021a**: System shall restore leave balance upon cancellation or rejection
- **REQ-LEAVE-021b**: System shall handle partial day leave balance with decimal precision (0.5 days)

#### 3.3.5 Leave Calendar and Holidays
- **REQ-LEAVE-022**: System shall maintain holiday calendar
- **REQ-LEAVE-023**: System shall support holiday configuration with date, name, and applicability
- **REQ-LEAVE-024**: System shall support full-day and partial-day holidays
- **REQ-LEAVE-025**: System shall support recurring holidays (annual)

#### 3.3.6 Leave Reports
- **REQ-LEAVE-026**: System shall provide leave summary reports by employee
- **REQ-LEAVE-027**: System shall provide leave entitlement and usage reports
- **REQ-LEAVE-028**: System shall provide leave balance reports

---

### 3.4 Time & Attendance Module

#### 3.4.1 Timesheets
- **REQ-TIME-001**: System shall allow employees to create weekly timesheets
- **REQ-TIME-001a**: System shall define timesheet week from Monday to Sunday
- **REQ-TIME-001b**: System shall prevent creation of overlapping timesheets
- **REQ-TIME-002**: System shall define timesheet period (start date, end date)
- **REQ-TIME-002a**: System shall enforce 7-day timesheet period
- **REQ-TIME-003**: System shall support timesheet states: Initial, Submitted, Approved, Rejected
- **REQ-TIME-003a**: System shall allow state transition from Initial to Submitted only
- **REQ-TIME-003b**: System shall allow state transition from Submitted to Approved/Rejected only
- **REQ-TIME-003c**: System shall allow state transition from Rejected back to Initial for resubmission
- **REQ-TIME-003d**: System shall not allow any transitions from Approved state
- **REQ-TIME-004**: System shall allow time entry by project and activity
- **REQ-TIME-004a**: System shall validate project is active before allowing time entry
- **REQ-TIME-004b**: System shall validate employee is assigned to project
- **REQ-TIME-005**: System shall support daily time entry with duration in hours
- **REQ-TIME-005a**: System shall support time entry from 0.5 to 24 hours per day
- **REQ-TIME-005b**: System shall support time duration in 0.5 hour increments
- **REQ-TIME-006**: System shall calculate total hours per timesheet
- **REQ-TIME-006a**: System shall sum all time entries across all days in timesheet period
- **REQ-TIME-006b**: System shall display total hours per day and per week
- **REQ-TIME-007**: System shall allow employees to save draft timesheets
- **REQ-TIME-007a**: System shall maintain timesheet in Initial state when saving drafts
- **REQ-TIME-008**: System shall require timesheet submission for approval
- **REQ-TIME-008a**: System shall validate at least one time entry exists before submission
- **REQ-TIME-008b**: System shall change timesheet state to Submitted upon submission

#### 3.4.2 Projects and Activities
- **REQ-TIME-009**: System shall allow creation and management of projects
- **REQ-TIME-010**: System shall support project properties (name, customer, description)
- **REQ-TIME-011**: System shall allow assignment of activities to projects
- **REQ-TIME-012**: System shall allow assignment of employees to projects
- **REQ-TIME-013**: System shall support project activation/deactivation

#### 3.4.3 Attendance
- **REQ-TIME-014**: System shall allow employees to punch in/out for attendance
- **REQ-TIME-014a**: System shall prevent multiple punch-in without punch-out
- **REQ-TIME-014b**: System shall prevent punch-out without prior punch-in
- **REQ-TIME-014c**: System shall validate punch actions are for current date only
- **REQ-TIME-015**: System shall record attendance timestamp with employee ID
- **REQ-TIME-015a**: System shall capture timestamp accurate to the second
- **REQ-TIME-015b**: System shall record timezone information with timestamp
- **REQ-TIME-016**: System shall calculate total work hours from punch in/out records
- **REQ-TIME-016a**: System shall calculate duration as punch-out time minus punch-in time
- **REQ-TIME-016b**: System shall handle multiple punch in/out pairs per day (breaks)
- **REQ-TIME-017**: System shall support manual attendance record editing by supervisors
- **REQ-TIME-017a**: System shall allow supervisors to add/edit/delete attendance records for subordinates
- **REQ-TIME-017b**: System shall maintain audit trail of manual attendance modifications
- **REQ-TIME-018**: System shall allow attendance records with notes/comments
- **REQ-TIME-018a**: System shall support comment length up to 250 characters
- **REQ-TIME-019**: System shall validate attendance records (punch in before punch out)
- **REQ-TIME-019a**: System shall enforce punch-in time is earlier than punch-out time
- **REQ-TIME-019b**: System shall prevent attendance records spanning multiple days

#### 3.4.4 Timesheet Approval
- **REQ-TIME-020**: System shall route submitted timesheets to supervisors for approval
- **REQ-TIME-021**: System shall allow supervisors to approve or reject timesheets
- **REQ-TIME-022**: System shall require comments for timesheet rejection
- **REQ-TIME-023**: System shall notify employees of timesheet approval/rejection

#### 3.4.5 Reports
- **REQ-TIME-024**: System shall provide attendance summary reports
- **REQ-TIME-025**: System shall provide project time reports
- **REQ-TIME-026**: System shall provide employee timesheet reports

---

### 3.5 Recruitment Module

#### 3.5.1 Candidate Management
- **REQ-REC-001**: System shall allow creation of candidate records
- **REQ-REC-002**: System shall store candidate information (first name, middle name, last name, email, contact number)
- **REQ-REC-003**: System shall track mode of application (Manual, Online)
- **REQ-REC-004**: System shall support candidate resume/CV upload
- **REQ-REC-005**: System shall allow multiple attachments per candidate
- **REQ-REC-006**: System shall store candidate application date and time
- **REQ-REC-007**: System shall validate email format for candidates
- **REQ-REC-008**: System shall allow candidate keywords/tags

#### 3.5.2 Vacancies
- **REQ-REC-009**: System shall allow creation of job vacancies
- **REQ-REC-010**: System shall associate vacancies with job titles
- **REQ-REC-011**: System shall define vacancy properties (name, number of positions, hiring manager)
- **REQ-REC-012**: System shall support vacancy status (Active, Closed)
- **REQ-REC-013**: System shall allow vacancy description and publication
- **REQ-REC-014**: System shall support vacancy activation/deactivation

#### 3.5.3 Recruitment Workflow
- **REQ-REC-015**: System shall define recruitment workflow stages (Application Received, Shortlisted, Interview Scheduled, Interview Passed, Job Offered, Hired, Rejected)
- **REQ-REC-015a**: System shall enforce sequential workflow progression (Application Received → Shortlisted → Interview Scheduled → Interview Passed → Job Offered → Hired)
- **REQ-REC-015b**: System shall allow Rejected status transition from any stage
- **REQ-REC-015c**: System shall prevent backward transitions in workflow (except from Rejected)
- **REQ-REC-015d**: System shall mark Hired and Rejected as terminal states (no further transitions)
- **REQ-REC-016**: System shall track candidate progress through recruitment stages
- **REQ-REC-016a**: System shall record stage entry date and time
- **REQ-REC-016b**: System shall record user who performed stage transition
- **REQ-REC-017**: System shall allow hiring managers to move candidates between stages
- **REQ-REC-017a**: System shall validate user has hiring manager role before allowing stage changes
- **REQ-REC-018**: System shall support candidate rejection at any stage
- **REQ-REC-018a**: System shall require rejection reason with minimum 10 characters
- **REQ-REC-019**: System shall allow scheduling interviews with date, time, and interviewer
- **REQ-REC-019a**: System shall validate interview date is not in the past
- **REQ-REC-019b**: System shall validate interview time is in valid format (HH:MM)
- **REQ-REC-019c**: System shall support maximum 10 interviewers per interview
- **REQ-REC-020**: System shall store interview notes and feedback
- **REQ-REC-020a**: System shall support interview notes up to 2000 characters

#### 3.5.4 Job Offers
- **REQ-REC-021**: System shall allow creation of job offers for candidates
- **REQ-REC-022**: System shall store offer details (offered date, joined date)
- **REQ-REC-023**: System shall allow candidate-to-employee conversion upon hiring

#### 3.5.5 Candidate History
- **REQ-REC-024**: System shall maintain complete candidate history (status changes, interviews, notes)
- **REQ-REC-025**: System shall track action performed, date, and performer for all candidate activities
- **REQ-REC-026**: System shall allow adding notes to candidate records

---

### 3.6 Performance Management Module

#### 3.6.1 Performance Reviews
- **REQ-PERF-001**: System shall allow creation of performance reviews
- **REQ-PERF-001a**: System shall prevent duplicate active reviews for same employee in same period
- **REQ-PERF-002**: System shall assign reviews to employees (reviewee)
- **REQ-PERF-002a**: System shall validate reviewee is an active employee
- **REQ-PERF-003**: System shall define review period (work period start, work period end)
- **REQ-PERF-003a**: System shall validate work period start date is before end date
- **REQ-PERF-003b**: System shall validate review period duration is between 30 and 365 days
- **REQ-PERF-004**: System shall set review due date
- **REQ-PERF-004a**: System shall validate due date is after work period end date
- **REQ-PERF-004b**: System shall validate due date is not more than 90 days after period end
- **REQ-PERF-005**: System shall support review statuses: Inactive, Activated, In Progress, Completed
- **REQ-PERF-005a**: System shall transition status from Inactive to Activated only
- **REQ-PERF-005b**: System shall transition status from Activated to In Progress when first evaluation is started
- **REQ-PERF-005c**: System shall transition status from In Progress to Completed when all evaluations are submitted
- **REQ-PERF-005d**: System shall not allow transitions from Completed status
- **REQ-PERF-006**: System shall assign reviewers (supervisor, subordinate, peer)
- **REQ-PERF-006a**: System shall support minimum 1 and maximum 10 reviewers per review
- **REQ-PERF-006b**: System shall validate reviewer is not the same as reviewee (except for self-evaluation)

#### 3.6.2 Key Performance Indicators (KPIs)
- **REQ-PERF-007**: System shall allow definition of KPIs
- **REQ-PERF-008**: System shall support KPI properties (title, description, target, measurement criteria)
- **REQ-PERF-009**: System shall assign KPIs to job titles
- **REQ-PERF-010**: System shall allow minimum and maximum rating scales

#### 3.6.3 Review Forms and Ratings
- **REQ-PERF-011**: System shall include assigned KPIs in performance review forms
- **REQ-PERF-011a**: System shall display all KPIs assigned to reviewee's job title
- **REQ-PERF-012**: System shall allow reviewers to rate each KPI
- **REQ-PERF-012a**: System shall validate rating is within configured min-max range
- **REQ-PERF-013**: System shall support rating scales (1-5, customizable)
- **REQ-PERF-013a**: System shall support minimum rating value of 1
- **REQ-PERF-013b**: System shall support maximum rating value of 10
- **REQ-PERF-013c**: System shall support only integer ratings (no decimals)
- **REQ-PERF-014**: System shall allow comments for each KPI rating
- **REQ-PERF-014a**: System shall support comment length up to 500 characters per KPI
- **REQ-PERF-015**: System shall calculate overall review score
- **REQ-PERF-015a**: System shall calculate average rating across all KPIs
- **REQ-PERF-015b**: System shall display overall score with 2 decimal precision
- **REQ-PERF-016**: System shall support self-evaluation by reviewee
- **REQ-PERF-016a**: System shall allow reviewee to submit self-evaluation before reviewer evaluations

#### 3.6.4 Review Workflow
- **REQ-PERF-017**: System shall activate reviews for completion
- **REQ-PERF-018**: System shall notify reviewers when reviews are assigned
- **REQ-PERF-019**: System shall allow reviewers to save and submit evaluations
- **REQ-PERF-020**: System shall mark reviews as completed when all evaluations are submitted
- **REQ-PERF-021**: System shall allow supervisors to finalize reviews

#### 3.6.5 Review Tracking
- **REQ-PERF-022**: System shall list all performance reviews with status
- **REQ-PERF-023**: System shall allow filtering reviews by employee, status, and period
- **REQ-PERF-024**: System shall provide review summary reports

---

### 3.7 Dashboard Module

#### 3.7.1 Employee Dashboard
- **REQ-DASH-001**: System shall display employee-specific dashboard upon login
- **REQ-DASH-002**: System shall show quick links to common actions (Apply Leave, View Timesheet)
- **REQ-DASH-003**: System shall display leave balance summary
- **REQ-DASH-004**: System shall display pending approvals (for supervisors)
- **REQ-DASH-005**: System shall display time at work widget
- **REQ-DASH-006**: System shall display upcoming holidays

#### 3.7.2 Admin Dashboard
- **REQ-DASH-007**: System shall display organizational statistics (total employees, active employees)
- **REQ-DASH-008**: System shall display pending leave requests count
- **REQ-DASH-009**: System shall display pending timesheet approvals count

#### 3.7.3 Customization
- **REQ-DASH-010**: System shall allow users to customize dashboard widgets
- **REQ-DASH-011**: System shall remember dashboard preferences per user

---

### 3.8 Buzz (Social Feed) Module

#### 3.8.1 Posts
- **REQ-BUZZ-001**: System shall allow employees to create buzz posts
- **REQ-BUZZ-002**: System shall support text content in posts
- **REQ-BUZZ-003**: System shall support photo attachments in posts
- **REQ-BUZZ-004**: System shall support video shares in posts
- **REQ-BUZZ-005**: System shall display post creation timestamp
- **REQ-BUZZ-006**: System shall display post author information

#### 3.8.2 Sharing and Engagement
- **REQ-BUZZ-007**: System shall allow employees to share posts
- **REQ-BUZZ-008**: System shall allow employees to like posts
- **REQ-BUZZ-009**: System shall allow employees to comment on posts
- **REQ-BUZZ-010**: System shall allow employees to like comments
- **REQ-BUZZ-011**: System shall display like count for posts and comments
- **REQ-BUZZ-012**: System shall display comment count for posts

#### 3.8.3 Feed Management
- **REQ-BUZZ-013**: System shall display buzz feed in reverse chronological order
- **REQ-BUZZ-014**: System shall support pagination for feed
- **REQ-BUZZ-015**: System shall allow post deletion by author
- **REQ-BUZZ-016**: System shall allow comment deletion by author
- **REQ-BUZZ-017**: System shall support post editing within time limit

---

### 3.9 Claim Management Module

#### 3.9.1 Expense Types
- **REQ-CLAIM-001**: System shall allow configuration of expense types
- **REQ-CLAIM-002**: System shall define expense type properties (name, description, status)
- **REQ-CLAIM-003**: System shall support enabling/disabling expense types

#### 3.9.2 Claim Events
- **REQ-CLAIM-004**: System shall allow creation of claim events (e.g., Travel, Accommodation)
- **REQ-CLAIM-005**: System shall define event properties (name, description, status)
- **REQ-CLAIM-006**: System shall support event activation/deactivation

#### 3.9.3 Claim Requests
- **REQ-CLAIM-007**: System shall allow employees to create claim requests
- **REQ-CLAIM-008**: System shall associate claims with claim events
- **REQ-CLAIM-009**: System shall support claim currency and amount
- **REQ-CLAIM-010**: System shall allow claim request remarks/notes
- **REQ-CLAIM-011**: System shall track claim submission date

#### 3.9.4 Claim Expenses
- **REQ-CLAIM-012**: System shall allow multiple expense items per claim request
- **REQ-CLAIM-013**: System shall require expense type for each expense
- **REQ-CLAIM-014**: System shall require expense date and amount
- **REQ-CLAIM-015**: System shall allow expense notes/description
- **REQ-CLAIM-016**: System shall support expense receipt attachments
- **REQ-CLAIM-017**: System shall calculate total claim amount from expenses

#### 3.9.5 Claim Approval Workflow
- **REQ-CLAIM-018**: System shall support claim statuses (Submitted, Approved, Rejected, Paid)
- **REQ-CLAIM-019**: System shall route claims to supervisors for approval
- **REQ-CLAIM-020**: System shall allow supervisors to approve or reject claims
- **REQ-CLAIM-021**: System shall require comments for claim rejection
- **REQ-CLAIM-022**: System shall notify employees of claim status changes

---

### 3.10 Authentication & Authorization Module

#### 3.10.1 Authentication
- **REQ-AUTH-001**: System shall support username/password authentication
- **REQ-AUTH-001a**: System shall validate username exists before validating password
- **REQ-AUTH-001b**: System shall use constant-time comparison for password validation
- **REQ-AUTH-002**: System shall support LDAP authentication
- **REQ-AUTH-002a**: System shall fallback to local authentication if LDAP server is unavailable
- **REQ-AUTH-003**: System shall support OAuth 2.0 authentication
- **REQ-AUTH-003a**: System shall validate OAuth tokens have not expired
- **REQ-AUTH-004**: System shall support OpenID Connect authentication
- **REQ-AUTH-005**: System shall enforce password minimum length (8 characters)
- **REQ-AUTH-005a**: System shall enforce password maximum length (64 characters)
- **REQ-AUTH-006**: System shall support password complexity rules (uppercase, lowercase, numbers, special characters)
- **REQ-AUTH-006a**: System shall require at least 1 uppercase letter in password
- **REQ-AUTH-006b**: System shall require at least 1 lowercase letter in password
- **REQ-AUTH-006c**: System shall require at least 1 number in password
- **REQ-AUTH-007**: System shall lock account after configurable failed login attempts
- **REQ-AUTH-007a**: System shall default to 5 failed attempts before account lock
- **REQ-AUTH-007b**: System shall maintain failed attempt counter per user account
- **REQ-AUTH-007c**: System shall reset failed attempt counter after successful login
- **REQ-AUTH-007d**: System shall auto-unlock account after configurable time period (default 30 minutes)
- **REQ-AUTH-008**: System shall log all login attempts with timestamp and IP address
- **REQ-AUTH-008a**: System shall log both successful and failed login attempts
- **REQ-AUTH-008b**: System shall include user agent information in login logs
- **REQ-AUTH-009**: System shall support "Remember Me" functionality with secure tokens
- **REQ-AUTH-009a**: System shall expire remember-me tokens after 30 days
- **REQ-AUTH-009b**: System shall invalidate remember-me token after logout

#### 3.10.2 Password Management
- **REQ-AUTH-010**: System shall allow users to reset forgotten passwords
- **REQ-AUTH-010a**: System shall validate user email exists before sending reset link
- **REQ-AUTH-011**: System shall send password reset link via email
- **REQ-AUTH-011a**: System shall generate cryptographically secure random token for reset link
- **REQ-AUTH-011b**: System shall include token expiration time in reset email
- **REQ-AUTH-012**: System shall expire password reset links after configurable time
- **REQ-AUTH-012a**: System shall default password reset link expiry to 24 hours
- **REQ-AUTH-012b**: System shall invalidate reset token after one use
- **REQ-AUTH-013**: System shall allow users to change password when logged in
- **REQ-AUTH-013a**: System shall require current password verification before allowing change
- **REQ-AUTH-013b**: System shall prevent new password from being same as current password
- **REQ-AUTH-014**: System shall enforce password history (prevent reuse of recent passwords)
- **REQ-AUTH-014a**: System shall store hash of last 5 passwords
- **REQ-AUTH-014b**: System shall prevent reuse of any password in history
- **REQ-AUTH-015**: System shall support forced password change for new users
- **REQ-AUTH-015a**: System shall redirect new users to password change page on first login
- **REQ-AUTH-015b**: System shall not allow access to other pages until password is changed

#### 3.10.3 Authorization and Permissions
- **REQ-AUTH-016**: System shall implement role-based access control (RBAC)
- **REQ-AUTH-017**: System shall support predefined user roles (Admin, ESS User, Supervisor)
- **REQ-AUTH-018**: System shall allow custom role creation with granular permissions
- **REQ-AUTH-019**: System shall define permissions per module and action (Create, Read, Update, Delete)
- **REQ-AUTH-020**: System shall enforce data group permissions (own records, subordinate records, all records)
- **REQ-AUTH-021**: System shall validate permissions before executing any action
- **REQ-AUTH-022**: System shall support API permissions for REST endpoints

#### 3.10.4 Session Management
- **REQ-AUTH-023**: System shall create secure session upon successful login
- **REQ-AUTH-023a**: System shall generate cryptographically secure session identifiers
- **REQ-AUTH-023b**: System shall set HttpOnly and Secure flags on session cookies
- **REQ-AUTH-024**: System shall expire sessions after configurable idle timeout
- **REQ-AUTH-024a**: System shall default idle timeout to 30 minutes
- **REQ-AUTH-024b**: System shall track last activity timestamp for timeout calculation
- **REQ-AUTH-024c**: System shall prompt user before session expires (2 minutes warning)
- **REQ-AUTH-025**: System shall support session logout
- **REQ-AUTH-025a**: System shall destroy session data on server-side during logout
- **REQ-AUTH-025b**: System shall clear session cookies on client-side during logout
- **REQ-AUTH-026**: System shall invalidate sessions upon password change
- **REQ-AUTH-026a**: System shall invalidate all active sessions for user account
- **REQ-AUTH-026b**: System shall require re-login after password change
- **REQ-AUTH-027**: System shall support single sign-on (SSO) across modules
- **REQ-AUTH-027a**: System shall share session state across all application modules

---

### 3.11 Corporate Directory Module

#### 3.11.1 Employee Directory
- **REQ-DIR-001**: System shall provide searchable employee directory
- **REQ-DIR-002**: System shall display employee name, job title, and department
- **REQ-DIR-003**: System shall display employee contact information (phone, email)
- **REQ-DIR-004**: System shall display employee photo in directory
- **REQ-DIR-005**: System shall support directory search by name, job title, or location
- **REQ-DIR-006**: System shall support directory filtering by department or location

#### 3.11.2 Organization Chart
- **REQ-DIR-007**: System shall display organizational hierarchy chart
- **REQ-DIR-008**: System shall show reporting relationships visually
- **REQ-DIR-009**: System shall allow navigation through organization chart

---

### 3.12 Maintenance & System Check Module

#### 3.12.1 System Maintenance
- **REQ-MAINT-001**: System shall provide maintenance mode toggle
- **REQ-MAINT-002**: System shall display maintenance message to users when enabled
- **REQ-MAINT-003**: System shall allow administrators access during maintenance mode

#### 3.12.2 Data Purge (GDPR Compliance)
- **REQ-MAINT-004**: System shall support employee data purge for GDPR compliance
- **REQ-MAINT-005**: System shall support candidate data purge for GDPR compliance
- **REQ-MAINT-006**: System shall define purge strategies per data entity
- **REQ-MAINT-007**: System shall log all data purge operations
- **REQ-MAINT-008**: System shall require confirmation before data purge
- **REQ-MAINT-009**: System shall preserve related records based on purge strategy

#### 3.12.3 System Check
- **REQ-MAINT-010**: System shall verify PHP version compatibility
- **REQ-MAINT-011**: System shall verify required PHP extensions are loaded
- **REQ-MAINT-012**: System shall verify database connectivity
- **REQ-MAINT-013**: System shall verify file system permissions
- **REQ-MAINT-014**: System shall provide system check report with pass/fail status

---

## 4. Non-Functional Requirements

### 4.1 Performance
- **REQ-NFR-001**: System shall load any page within 3 seconds under normal load
- **REQ-NFR-001a**: System shall load critical pages (Dashboard, Employee List) within 2 seconds
- **REQ-NFR-001b**: System shall measure page load time from request initiation to DOM ready
- **REQ-NFR-002**: System shall support at least 500 concurrent users
- **REQ-NFR-002a**: System shall maintain response time under 5 seconds at peak load (500 users)
- **REQ-NFR-002b**: System shall handle up to 1000 requests per minute
- **REQ-NFR-003**: System shall handle database queries efficiently with proper indexing
- **REQ-NFR-003a**: System shall execute 95% of database queries within 100ms
- **REQ-NFR-003b**: System shall limit individual query execution time to maximum 2 seconds
- **REQ-NFR-004**: System shall implement caching for frequently accessed data
- **REQ-NFR-004a**: System shall cache static content for minimum 24 hours
- **REQ-NFR-004b**: System shall cache configuration data in memory
- **REQ-NFR-005**: System shall optimize large data exports (CSV, PDF)
- **REQ-NFR-005a**: System shall support export of up to 10,000 records
- **REQ-NFR-005b**: System shall use streaming for exports exceeding 1,000 records

### 4.2 Security
- **REQ-NFR-006**: System shall encrypt passwords using secure hashing algorithms (bcrypt/argon2)
- **REQ-NFR-006a**: System shall use bcrypt cost factor of at least 10
- **REQ-NFR-006b**: System shall salt each password with unique random salt
- **REQ-NFR-007**: System shall protect against SQL injection attacks
- **REQ-NFR-007a**: System shall use parameterized queries for all database operations
- **REQ-NFR-007b**: System shall sanitize all user inputs before database queries
- **REQ-NFR-008**: System shall protect against Cross-Site Scripting (XSS) attacks
- **REQ-NFR-008a**: System shall escape all user-generated content in HTML output
- **REQ-NFR-008b**: System shall implement Content Security Policy (CSP) headers
- **REQ-NFR-009**: System shall protect against Cross-Site Request Forgery (CSRF) attacks
- **REQ-NFR-009a**: System shall generate unique CSRF token per session
- **REQ-NFR-009b**: System shall validate CSRF token on all state-changing operations
- **REQ-NFR-010**: System shall enforce HTTPS for all communications
- **REQ-NFR-010a**: System shall redirect all HTTP requests to HTTPS
- **REQ-NFR-010b**: System shall use TLS 1.2 or higher
- **REQ-NFR-011**: System shall implement secure session management
- **REQ-NFR-011a**: System shall regenerate session ID after authentication
- **REQ-NFR-012**: System shall log security-relevant events (login failures, permission denials)
- **REQ-NFR-012a**: System shall retain security logs for minimum 90 days
- **REQ-NFR-013**: System shall sanitize all user inputs
- **REQ-NFR-013a**: System shall validate input length, type, and format
- **REQ-NFR-013b**: System shall reject inputs containing malicious patterns
- **REQ-NFR-014**: System shall implement file upload security checks (type, size, content validation)
- **REQ-NFR-014a**: System shall validate file extension matches MIME type
- **REQ-NFR-014b**: System shall scan uploaded files for malware signatures
- **REQ-NFR-014c**: System shall store uploaded files outside web root directory

### 4.3 Usability
- **REQ-NFR-015**: System shall provide responsive web interface compatible with modern browsers
- **REQ-NFR-016**: System shall display user-friendly error messages
- **REQ-NFR-017**: System shall provide field-level validation with immediate feedback
- **REQ-NFR-018**: System shall support internationalization (i18n) for multiple languages
- **REQ-NFR-019**: System shall provide consistent navigation across all modules
- **REQ-NFR-020**: System shall support accessibility standards (WCAG 2.1)

### 4.4 Reliability
- **REQ-NFR-021**: System shall maintain 99.5% uptime during business hours
- **REQ-NFR-022**: System shall handle errors gracefully without data loss
- **REQ-NFR-023**: System shall provide transaction rollback on failures
- **REQ-NFR-024**: System shall log all application errors with stack traces
- **REQ-NFR-025**: System shall validate data integrity before database commits

### 4.5 Scalability
- **REQ-NFR-026**: System shall support horizontal scaling via load balancing
- **REQ-NFR-027**: System shall support database replication for read scaling
- **REQ-NFR-028**: System shall be deployable on containerized platforms (Docker)
- **REQ-NFR-029**: System architecture shall support plugin-based extensibility

### 4.6 Maintainability
- **REQ-NFR-030**: System shall follow MVC architecture pattern
- **REQ-NFR-031**: System shall use ORM (Doctrine) for database abstraction
- **REQ-NFR-032**: System code shall follow PSR coding standards
- **REQ-NFR-033**: System shall provide comprehensive logging
- **REQ-NFR-034**: System shall include PHPUnit tests for critical functionality
- **REQ-NFR-035**: System shall provide API documentation for REST endpoints

### 4.7 Compatibility
- **REQ-NFR-036**: System shall support PHP 8.3+
- **REQ-NFR-037**: System shall support MySQL 5.7+ or MariaDB 10.4+
- **REQ-NFR-038**: System shall support modern browsers (Chrome, Firefox, Safari, Edge - latest 2 versions)
- **REQ-NFR-039**: System shall provide REST API for mobile applications
- **REQ-NFR-040**: System shall support mobile responsive design

### 4.8 Data Management
- **REQ-NFR-041**: System shall backup data regularly
- **REQ-NFR-042**: System shall support data export in standard formats (CSV, PDF)
- **REQ-NFR-043**: System shall support data import with validation
- **REQ-NFR-044**: System shall maintain audit trail for sensitive operations
- **REQ-NFR-045**: System shall enforce referential integrity in database

---

## 5. API Requirements

### 5.1 REST API
- **REQ-API-001**: System shall provide RESTful API endpoints for all major operations
- **REQ-API-001a**: System shall implement standard HTTP methods (GET, POST, PUT, PATCH, DELETE)
- **REQ-API-002**: System shall use JSON as primary data exchange format
- **REQ-API-002a**: System shall validate JSON structure and syntax
- **REQ-API-002b**: System shall return well-formed JSON responses
- **REQ-API-003**: System shall implement OAuth 2.0 for API authentication
- **REQ-API-003a**: System shall support client credentials and authorization code grant types
- **REQ-API-003b**: System shall expire access tokens after 1 hour
- **REQ-API-003c**: System shall support refresh tokens with 30-day expiry
- **REQ-API-004**: System shall return appropriate HTTP status codes
- **REQ-API-004a**: System shall return 200 for successful GET requests
- **REQ-API-004b**: System shall return 201 for successful POST requests
- **REQ-API-004c**: System shall return 400 for invalid request data
- **REQ-API-004d**: System shall return 401 for unauthorized requests
- **REQ-API-004e**: System shall return 403 for forbidden access
- **REQ-API-004f**: System shall return 404 for resource not found
- **REQ-API-004g**: System shall return 500 for internal server errors
- **REQ-API-005**: System shall implement API rate limiting
- **REQ-API-005a**: System shall limit requests to 100 per minute per client
- **REQ-API-005b**: System shall return 429 status code when rate limit exceeded
- **REQ-API-005c**: System shall include rate limit headers in responses (X-RateLimit-Limit, X-RateLimit-Remaining)
- **REQ-API-006**: System shall version API endpoints
- **REQ-API-006a**: System shall include version in URL path (e.g., /api/v1/employees)
- **REQ-API-006b**: System shall maintain backward compatibility for at least 2 major versions
- **REQ-API-007**: System shall validate API request payloads
- **REQ-API-007a**: System shall validate required fields are present
- **REQ-API-007b**: System shall validate data types match schema
- **REQ-API-007c**: System shall return detailed validation errors with field names
- **REQ-API-008**: System shall provide consistent error response format
- **REQ-API-008a**: System shall include error code, message, and details in error responses
- **REQ-API-008b**: System shall use standard error codes across all endpoints

### 5.2 API Documentation
- **REQ-API-009**: System shall document all API endpoints
- **REQ-API-010**: System shall provide API request/response examples
- **REQ-API-011**: System shall document API authentication mechanisms

---

## 6. Database Requirements

### 6.1 Data Integrity
- **REQ-DB-001**: System shall define primary keys for all database tables
- **REQ-DB-002**: System shall enforce foreign key constraints
- **REQ-DB-003**: System shall use appropriate data types for fields
- **REQ-DB-004**: System shall implement database indexes for performance
- **REQ-DB-005**: System shall use database transactions for multi-step operations

### 6.2 Data Retention
- **REQ-DB-006**: System shall retain employee data as per organizational policy
- **REQ-DB-007**: System shall support soft delete for critical records
- **REQ-DB-008**: System shall archive old records for performance

---

## 7. Deployment Requirements

### 7.1 Installation
- **REQ-DEPLOY-001**: System shall provide web-based installation wizard
- **REQ-DEPLOY-002**: System shall validate system requirements during installation
- **REQ-DEPLOY-003**: System shall create database schema during installation
- **REQ-DEPLOY-004**: System shall populate default data during installation

### 7.2 Configuration
- **REQ-DEPLOY-005**: System shall store configuration in secure files
- **REQ-DEPLOY-006**: System shall support environment-based configuration
- **REQ-DEPLOY-007**: System shall provide configuration validation

### 7.3 Docker Deployment
- **REQ-DEPLOY-008**: System shall provide Dockerfile for containerization
- **REQ-DEPLOY-009**: System shall support Docker Compose for multi-container deployment
- **REQ-DEPLOY-010**: System shall use environment variables for Docker configuration
- **REQ-DEPLOY-011**: System shall support persistent data volumes

---

## 8. Reporting Requirements

### 8.1 Standard Reports
- **REQ-REPORT-001**: System shall generate employee list reports
- **REQ-REPORT-002**: System shall generate leave summary reports
- **REQ-REPORT-003**: System shall generate attendance reports
- **REQ-REPORT-004**: System shall generate recruitment reports
- **REQ-REPORT-005**: System shall generate performance review reports

### 8.2 Report Features
- **REQ-REPORT-006**: System shall support report filtering by date range
- **REQ-REPORT-007**: System shall support report filtering by employee/department
- **REQ-REPORT-008**: System shall export reports to PDF format
- **REQ-REPORT-009**: System shall export reports to CSV format
- **REQ-REPORT-010**: System shall support report printing

---

## 9. Email Notification Requirements

### 9.1 Event Notifications
- **REQ-EMAIL-001**: System shall send email on leave request submission
- **REQ-EMAIL-002**: System shall send email on leave approval/rejection
- **REQ-EMAIL-003**: System shall send email on timesheet approval/rejection
- **REQ-EMAIL-004**: System shall send email on performance review assignment
- **REQ-EMAIL-005**: System shall send email on candidate status change
- **REQ-EMAIL-006**: System shall send email on password reset request

### 9.2 Email Templates
- **REQ-EMAIL-007**: System shall use configurable email templates
- **REQ-EMAIL-008**: System shall support template variables (employee name, dates, etc.)
- **REQ-EMAIL-009**: System shall support HTML email templates

---

## 10. Mobile Application Requirements

### 10.1 Mobile Features
- **REQ-MOBILE-001**: System shall provide mobile API endpoints
- **REQ-MOBILE-002**: Mobile app shall support employee login
- **REQ-MOBILE-003**: Mobile app shall display leave balance
- **REQ-MOBILE-004**: Mobile app shall allow leave request submission
- **REQ-MOBILE-005**: Mobile app shall allow attendance punch in/out
- **REQ-MOBILE-006**: Mobile app shall display buzz feed
- **REQ-MOBILE-007**: Mobile app shall support push notifications

---

## 11. Testing Considerations

### 11.1 Test Scenarios by Module

#### Admin Module
- User creation, modification, deletion
- Username uniqueness and length validation (5-40 characters)
- Password validation and enforcement (8-64 characters, complexity rules)
- Password strength indicator display (Weak, Medium, Strong, Very Strong)
- Role assignment and permission verification
- Account activation/deactivation (cannot deactivate own account)
- Self-deletion prevention
- Organization structure creation and hierarchy (maximum 5 levels)
- Circular reference prevention in organizational hierarchy
- Subunit deletion prevention when employees are assigned
- Job title and pay grade management
- Pay grade salary range validation (min <= max, 0-999,999,999.99)
- File attachment validation for job specifications (PDF, DOC, DOCX, max 1MB)
- Work shift assignment and validation
- Work shift time range validation (start < end, overnight shifts)
- Email format validation
- Phone number format validation

#### PIM Module
- Employee creation with mandatory and optional fields
- Name length validation (1-30 characters)
- Name character validation (alphabetic + spaces only)
- Employee number auto-generation (sequential, no manual modification)
- Employee ID uniqueness validation (max 50 characters)
- Age validation (minimum 16, maximum 100 years)
- Date of birth future date prevention
- Employee status state transitions (Active → Terminated only, no reversal)
- Employee photograph upload validation (JPG, PNG, GIF, max 1MB, min 10x10px)
- Email format validation (user@domain.tld pattern)
- Phone number length validation (7-25 characters)
- Emergency contact limits (0-10 per employee)
- Employee search and filtering
- Personal information updates
- Contact information management
- Job assignment and reporting structure
- Salary information management
- Qualification assignment (skills, education, licenses)
- Employee termination process
- CSV import validation and processing (max 10MB, max 1000 records, UTF-8 encoding)
- CSV validation error reporting (row-by-row details)
- CSV import atomic transaction (all or nothing)

#### Leave Module
- Leave type configuration
- Leave entitlement assignment
- Leave balance calculation (including partial days with 0.5 precision)
- Leave balance restoration on cancellation/rejection
- Leave request creation (full day, half day, specify time)
- Leave request date validation (no past dates, max 365 days future)
- Leave request duration limits (max 60 consecutive days)
- Half-day calculation (0.5 days)
- Specified time calculation (1-8 hours per day)
- Weekend exclusion from duration calculation
- Holiday exclusion from duration calculation
- Insufficient balance prevention
- Leave comment length validation (1-250 characters)
- Leave attachment limits (max 5 files, 1MB each)
- Leave approval/rejection workflow
- Leave status state transitions (Pending → Approved/Rejected, Approved → Cancelled/Taken, Rejected/Cancelled are final)
- Auto-update Approved to Taken on end date
- Supervisor routing based on reporting structure
- Leave cancellation restrictions (only Pending/Approved, not on/after start date)
- Holiday configuration and calendar
- Weekend calculation (configurable days)
- Leave reports generation

#### Time Module
- Timesheet creation and submission (Monday-Sunday weekly period)
- Overlapping timesheet prevention
- Timesheet state transitions (Initial → Submitted → Approved/Rejected, Rejected → Initial, Approved is final)
- Project and activity management
- Project activation status validation before time entry
- Employee-project assignment validation
- Time entry validation (0.5 to 24 hours, 0.5 hour increments)
- Total hours calculation (per day and per week)
- Draft timesheet saving (remains in Initial state)
- Minimum one entry requirement for submission
- Timesheet approval workflow
- Attendance punch in/out
- Duplicate punch-in prevention
- Punch-out without punch-in prevention
- Current date only punch validation
- Multiple punch pairs per day handling (breaks)
- Attendance record editing by supervisors
- Audit trail for manual modifications
- Work hours calculation
- Punch-in before punch-out validation
- Same-day attendance record enforcement
- Time reports

#### Recruitment Module
- Candidate creation and management
- Email format validation for candidates
- Resume file upload (file attachments)
- Vacancy creation and publishing
- Vacancy status management (Active, Closed)
- Candidate workflow progression (Application Received → Shortlisted → Interview Scheduled → Interview Passed → Job Offered → Hired)
- Sequential workflow enforcement
- Rejection from any stage allowed
- Backward transition prevention (except from Rejected)
- Terminal states enforcement (Hired and Rejected)
- Stage transition audit trail (date, time, user)
- Hiring manager role validation for stage changes
- Interview scheduling (no past dates, valid time format HH:MM)
- Multiple interviewers support (max 10)
- Interview notes length (max 2000 characters)
- Rejection reason requirement (min 10 characters)
- Job offer creation
- Candidate to employee conversion
- Duplicate review prevention for same employee in same period

#### Performance Module
- KPI definition and assignment
- Performance review creation
- Active employee validation for reviewee
- Review period validation (start < end, 30-365 days duration)
- Due date validation (after period end, within 90 days)
- Review status state transitions (Inactive → Activated → In Progress → Completed, Completed is final)
- Automatic transition to In Progress on first evaluation
- Automatic transition to Completed when all evaluations submitted
- Reviewer limits (min 1, max 10)
- Reviewer-reviewee duplication prevention (except self-evaluation)
- Review period configuration
- Reviewer assignment (supervisor, peer, self)
- Rating validation (within min-max range)
- Rating scale limits (min 1, max 10, integers only)
- Rating comment length (max 500 characters per KPI)
- Overall score calculation (average with 2 decimal precision)
- Self-evaluation submission before reviewer evaluations
- Rating submission and validation
- Review completion workflow
- Performance reports

### 11.2 Cross-Functional Testing
- Authentication across all modules
- Multi-provider authentication (local, LDAP, OAuth, OpenID)
- LDAP fallback to local authentication
- OAuth token expiration validation
- Failed login attempt tracking (max 5, reset on success)
- Account auto-unlock after 30 minutes
- Login attempt logging (timestamp, IP, user agent)
- Remember-me token expiry (30 days)
- Remember-me token invalidation on logout
- Authorization and permission enforcement
- Role-based access control (RBAC)
- Data group permissions (own, subordinate, all records)
- API permission validation
- Session management and timeout (30 minutes idle, 2-minute warning)
- Session ID regeneration after authentication
- Session invalidation on password change
- Session cookie security (HttpOnly, Secure flags)
- Password reset token generation (cryptographically secure)
- Password reset token expiry (24 hours, one-time use)
- Password history enforcement (last 5 passwords)
- Current password verification for password change
- Forced password change for new users
- API endpoint functionality
- API rate limiting (100 requests per minute)
- API versioning (backward compatibility for 2 versions)
- HTTP method support (GET, POST, PUT, PATCH, DELETE)
- HTTP status code accuracy (200, 201, 400, 401, 403, 404, 429, 500)
- OAuth token lifecycle (1-hour access, 30-day refresh)
- Rate limit header presence (X-RateLimit-Limit, X-RateLimit-Remaining)
- Data validation and error handling
- Email notification triggering
- Report generation and export (max 10,000 records, streaming for 1000+)
- File upload security (extension-MIME validation, malware scan, storage outside web root)
- Database transaction integrity
- Transaction rollback on failures
- Referential integrity enforcement

### 11.3 Non-Functional Testing
- Performance testing with concurrent users (500 users, <5 seconds response)
- Load testing for database queries (95% under 100ms, max 2 seconds)
- Page load time testing (3 seconds general, 2 seconds critical pages)
- Request throughput testing (1000 requests per minute)
- Cache effectiveness testing (24-hour static content, memory config cache)
- Security testing (XSS, SQL injection, CSRF)
- Password encryption testing (bcrypt cost factor 10+, unique salts)
- SQL injection prevention (parameterized queries, input sanitization)
- XSS prevention (output escaping, CSP headers)
- CSRF protection (unique tokens per session, validation on state changes)
- HTTPS enforcement (redirect HTTP, TLS 1.2+)
- Browser compatibility testing (Chrome, Firefox, Safari, Edge - latest 2 versions)
- Responsive design testing (mobile, tablet, desktop)
- API rate limiting verification (429 status on limit exceeded)
- Session security testing (secure identifiers, timeout enforcement)
- Password encryption verification
- Security log retention (minimum 90 days)
- Input validation testing (length, type, format, malicious patterns)
- File upload security testing (size, type, content validation)
- Accessibility testing (WCAG 2.1 compliance)
- Internationalization testing (i18n for multiple languages)
- Error message clarity and user-friendliness

### 11.4 Integration Testing
- Leave request with leave balance calculation
- Leave approval with email notification
- Leave cancellation with balance restoration
- Timesheet submission with supervisor routing
- Attendance calculation with work shift configuration
- Employee termination with status update and leave balance impact
- Candidate hiring with employee record creation
- Performance review with KPI assignment from job title
- User creation with role assignment and permission propagation
- CSV import with employee record creation and validation
- Reporting structure with supervisor-subordinate relationships
- Work shift assignment with employee validation
- Pay grade with currency-specific salary ranges
- Password change with session invalidation
- Account lock with failed attempt counter
- OAuth authentication with token lifecycle
- API authentication with rate limiting

### 11.5 Boundary Value Testing
- Username length (4, 5, 40, 41 characters)
- Password length (7, 8, 64, 65 characters)
- Employee age (15, 16, 100, 101 years)
- Leave request days (59, 60, 61 consecutive days)
- Leave request future date (364, 365, 366 days)
- Timesheet hours (0.4, 0.5, 24, 24.5 hours)
- Salary range (0, 999999999.99, 1000000000)
- Organization hierarchy depth (4, 5, 6 levels)
- Emergency contacts (0, 10, 11 contacts)
- File size upload (1MB, 1.01MB)
- CSV import records (999, 1000, 1001 records)
- API rate limit (99, 100, 101 requests per minute)
- Session idle timeout (29, 30, 31 minutes)
- Performance review duration (29, 30, 365, 366 days)
- Reviewer count (0, 1, 10, 11 reviewers)
- Rating scale (0, 1, 10, 11)
- Export records (999, 1000, 10000, 10001 records)

### 11.6 Equivalence Partitioning Testing
- Valid username (alphanumeric + underscore + hyphen)
- Invalid username (special characters, spaces)
- Valid password (meets complexity requirements)
- Invalid password (missing uppercase, lowercase, number)
- Valid email format (user@domain.tld)
- Invalid email format (missing @, missing domain)
- Valid phone number (7-25 characters, allowed characters)
- Invalid phone number (too short, too long, invalid characters)
- Valid date format (YYYY-MM-DD)
- Invalid date format (DD/MM/YYYY, text)
- Valid time format (HH:MM, 24-hour)
- Invalid time format (HH:MM AM/PM, 12-hour)
- Valid file types (JPG, PNG, GIF, PDF, DOC, DOCX)
- Invalid file types (EXE, BAT, SH)
- Valid CSV encoding (UTF-8)
- Invalid CSV encoding (ASCII, ISO-8859-1)

---

## 12. Glossary

| Term | Definition |
|------|------------|
| ESS | Employee Self-Service |
| PIM | Personnel Information Management |
| KPI | Key Performance Indicator |
| RBAC | Role-Based Access Control |
| GDPR | General Data Protection Regulation |
| API | Application Programming Interface |
| REST | Representational State Transfer |
| OAuth | Open Authorization |
| LDAP | Lightweight Directory Access Protocol |
| SMTP | Simple Mail Transfer Protocol |
| ORM | Object-Relational Mapping |
| MVC | Model-View-Controller |
| CSV | Comma-Separated Values |
| PDF | Portable Document Format |

---

## 13. Traceability Matrix Template

For testing purposes, requirements can be traced to:
- Test cases
- Test scenarios
- Module components
- Database entities
- API endpoints
- User interface screens

Example mapping:
- `REQ-ADMIN-001` → User Management API → Test Case: TC_ADMIN_001_CreateUser
- `REQ-PIM-001` → Employee Entity → Test Case: TC_PIM_001_CreateEmployee
- `REQ-LEAVE-008` → Leave Request Submission → Test Case: TC_LEAVE_008_SubmitRequest

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Development Team | Initial requirements documentation based on OrangeHRM 5.7 codebase |

---

**End of Document**
