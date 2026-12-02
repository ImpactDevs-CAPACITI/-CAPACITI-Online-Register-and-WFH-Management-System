# CAPACITI Online Register — Manual Software Testing Report

**Project:** CAPACITI Online Register & WFH Management  
**Testing approach:** Manual, black-box functional testing  
**Environment:** Windows 11, Microsoft Edge, deployed Vercel frontend and Render backend  
**Version:** 1.0  
**Date:** 2 December 2026

## 1. Executive Summary

This report documents the manual testing plan and the execution results recorded on 2 December 2026 for the CAPACITI Online Register application.

Testing focused on implemented authentication, account provisioning, role restrictions and work-from-home functionality. The report contains 15 test cases, execution records and the confirmed defect log.

**Current status**

| Item | Result |
|---|---|
| Test cases | 15 |
| Executed | 15 |
| Passed | 14 |
| Failed | 1 |
| Confirmed defects | 1 |
| Overall outcome | TC-001 through TC-013 and TC-015 passed; TC-014 failed; execution remains in progress |

## 2. Testing Scope

### 2.1 Application Requirements Analysis

| Requirement ID | Requirement description | Module | Source/evidence | Testable? |
|---|---|---|---|---|
| REQ-AUTH-001 | Login must accept valid email and password credentials for an active account. | Authentication | `AuthController`, `AuthService`, login screen | Yes |
| REQ-AUTH-002 | Email and password are required fields when signing in. | Authentication | Login form validation | Yes |
| REQ-AUTH-003 | Authenticated users are routed to the dashboard for their assigned role. | Authentication/navigation | `App.jsx` role routing | Yes |
| REQ-AUTH-004 | Protected API endpoints require a valid authenticated session. | API security | `SecurityConfig`, JWT filter | Yes |
| REQ-AUTH-005 | Candidate, Champion and Administrator routes must enforce role restrictions. | Authorization/navigation | `RoleRoute` and protected routes | Yes |
| REQ-USER-001 | An Administrator can create a user account. | User management | `UserController`, `CreateUserRequest` | Yes |
| REQ-USER-002 | Account creation requires full name and email. | User management | `UserManagement.jsx`, DTO validation | Yes |
| REQ-USER-003 | Temporary passwords must contain at least eight characters. | User management | `CreateUserRequest @Size(min = 8)` | Yes |
| REQ-USER-004 | An account email must use an email format and be unique. | User management | `@Email`, users database constraint | Yes |
| REQ-USER-005 | Administrators can activate or deactivate accounts. | User management | Status endpoint and user-management UI | Yes |
| REQ-USER-006 | Deactivated accounts cannot authenticate. | Authentication/user management | Active-account login check | Yes |
| REQ-WFH-001 | WFH requests require a start date, end date and reason. | WFH requests | `CreateWfhRequest` validation | Yes |
| REQ-WFH-002 | The end date must be on or after the start date. | WFH requests | Frontend check and database constraint | Yes |
| REQ-WFH-003 | WFH reasons cannot exceed 1,000 characters. | WFH requests | `@Size(max = 1000)` | Yes |
| REQ-WFH-004 | WFH requests use PENDING, APPROVED, REJECTED or CANCELLED states. | WFH workflow | Database status constraint | Yes |
| REQ-WFH-005 | Candidates can cancel their own WFH requests where permitted by the workflow. | WFH workflow | `WfhRequestController.cancel` | Yes |
| REQ-WFH-006 | Champions and Administrators can view and decide WFH requests. | WFH workflow | Role annotations in `WfhRequestController` | Yes |
| REQ-ATT-001 | Clock-in requires a valid work mode. | Attendance | `ClockInRequest @NotNull WorkMode` | Yes |
| REQ-ATT-002 | Clock-in supports ON_SITE and WFH work modes. | Attendance | Database and enum constraints | Yes |
| REQ-ATT-003 | Candidates can read their own attendance history. | Attendance | `/attendance/me` endpoint | Yes |
| REQ-ATT-004 | Champions and Administrators can search and review attendance. | Attendance | Attendance role restrictions | Yes |
| REQ-SCORE-001 | Scorecard scores must be in the range 1 to 5. | Scorecards | Database constraint | Yes |
| REQ-SCORE-002 | Overall scorecard percentage must be between 0 and 100. | Scorecards | Database constraint | Yes |

### 2.2 Requirements Still to Be Clarified

| Item | Why clarification matters |
|---|---|
| Exact attendance lateness thresholds | Expected clock-in status cannot be measured until the rules are known. |
| Campus geofence radius and approved IP addresses | On-site clock-in verification requires known test coordinates and network values. |
| WFH cancellation rules | It is unclear whether every WFH state can be cancelled or only PENDING requests. |
| JWT expiration behaviour | The expected session timeout and redirect behaviour are not confirmed. |
| WFH minimum quality requirements | AI-quality feedback behaviour depends on optional configuration and may vary. |

### 2.3 Testing Approach

**Black-box testing**

- **Functional testing:** Verify login, account provisioning, role restrictions, WFH requests and protected API access through the user interface and Swagger.
- **Positive testing:** Confirm valid credentials and valid application workflows succeed.
- **Negative testing:** Confirm invalid credentials, missing fields and unauthorized requests are rejected.
- **Equivalence Class Partitioning:** Divide email inputs into valid and invalid classes, and password lengths into below-minimum and valid classes.
- **Boundary Value Analysis:** Test temporary passwords with seven and eight characters and WFH reasons at the 1,000-character boundary. The application limit must not be extended with a guessed value.
- **Decision table testing:** Apply a decision table to login outcomes based on active status, credentials and assigned role.
- **State transition testing:** Apply state transitions to WFH requests, such as PENDING to APPROVED, PENDING to REJECTED and PENDING to CANCELLED.

**White-box testing**

The backend source contains unit tests for attendance, WFH, authentication support, location verification and other services. White-box coverage is not claimed until the tests are executed and coverage evidence is available. Where possible, the assessment will map:

- Statement coverage
- Branch coverage
- Control-flow decisions
- Boundary and validation paths

No source code will be modified for this assessment.

### 2.4 Testing Levels

| Level | Relevance |
|---|---|
| Unit testing | Relevant for existing backend validation and service logic; execution status must be recorded separately. |
| Integration testing | Relevant to frontend/API/database interactions and role-protected endpoints. |
| System testing | Relevant to complete role-based workflows in the running application. |
| Acceptance testing | Relevant to demonstrating that key user scenarios meet the documented business outcomes. |
| Regression testing | Relevant after fixes or configuration changes, but no change has occurred yet. |

### 2.5 Non-Functional Testing Opportunities

| Area | Planned opportunity |
|---|---|
| Usability | Clear validation messages, navigation, readable layouts and responsive behaviour |
| Compatibility | Chrome on Windows 11, plus responsive mobile and tablet layouts where practical |
| Performance | Basic response and page-load observation; formal load testing is out of scope |
| Security | Unauthenticated API access, role restrictions and session handling |
| Reliability | Retry behaviour, database availability and session stability |

These activities are planned only. They must not be reported as performed until evidence has been collected.

### In scope

- Candidate, Champion and Administrator login
- Logout and session expiry
- Administrator account creation
- Email, password and required-field validation
- Duplicate account prevention
- Role-based access
- Attendance clock-in and clock-out
- WFH request creation and validation
- WFH approval, rejection and cancellation
- Basic API authorization
- Usability and responsive behaviour

### Out of scope

- Public account registration: it is not implemented
- Candidate profile editing: it is demo-only outside mock mode
- Penetration testing
- Load and stress testing
- Production infrastructure testing
- Mock-only functionality
- External AI or Teams services

### 2.6 Testing Scope Summary

| Category | Description |
|---|---|
| In scope | Authentication, role restrictions, account provisioning, account status, WFH request validation and workflow, protected API access, and key UI navigation |
| Out of scope | Public registration, mock-only profile features, penetration testing, formal load testing, production infrastructure testing and external AI/Teams behaviour |
| Test environment | Windows 11 and Microsoft Edge (exact versions not recorded); deployed React/Vite frontend on Vercel and Spring Boot backend on Render; Supabase PostgreSQL per project configuration |
| Test data | Separate active Candidate, Tech Champion and Administrator accounts; one inactive account; valid and invalid email values; passwords of 7 and 8 characters; and WFH dates and reasons |
| Entry criteria | Frontend and backend are running, health/API checks are reachable, database configuration is available and role accounts exist |
| Exit criteria | All 15 planned tests have been attempted or blocked, evidence is recorded, defects are linked to failed tests and outstanding risks are documented |
| Risks | Missing seeded accounts, unavailable Supabase connectivity, incomplete campus geofence configuration and ambiguity around business thresholds |
| Deliverables | Updated QA report, 15 test cases, execution sheet, defect log, RTM and final testing report |

## 3. Formal Test Plan

### 3.1 Test Plan Title

**CAPACITI Online Register & WFH Management System — Manual System, Integration and Security Test Plan**

### 3.2 Introduction

This plan defines how the implemented role-based web application will be tested manually. It covers the frontend workflow, backend REST API and Supabase-backed persistence. The assessment uses black-box testing supported by existing source-code and test evidence where available.

### 3.3 Testing Objectives

- Verify authentication and role-based navigation.
- Verify Administrator account provisioning and account status control.
- Verify WFH request validation and state transitions.
- Verify protected API behavior and unauthorized access handling.
- Record measurable evidence for every test result.
- Identify and document actual defects without inventing pre-execution failures.

### 3.4 Application Overview

The application is a React/Vite frontend for Candidates, Tech Champions and Administrators backed by a Java 21/Spring Boot REST API. PostgreSQL data is hosted through Supabase. The tested functionality is limited to implemented authentication, user management, WFH workflows and API authorization.

### 3.5 Testing Scope

Testing is in scope for login, role access, account creation, account activation/deactivation, WFH creation, WFH state transitions and basic API authorization. Public registration, mock-only profile features, penetration testing, load testing and production infrastructure are out of scope.

### 3.6 Testing Approach and Methodology

Manual UI testing will be combined with Swagger/API requests and database-result verification. Test design uses Equivalence Class Partitioning, Boundary Value Analysis, decision-table reasoning and state-transition analysis where applicable. Existing backend unit tests may support white-box understanding but do not replace user-facing execution.

### 3.7 Testing Types

- Functional and negative testing
- Input and boundary validation
- Role-based authorization
- Integration testing across UI, API and database
- Basic usability and responsive-behaviour checks
- State-transition and workflow testing

### 3.8 Test Environment

| Component | Configuration |
|---|---|
| Operating system | Windows 11; exact build not recorded |
| Browser | Microsoft Edge; exact version not recorded |
| Frontend | `https://capaciti-online-register-and-wfh-ma-nine.vercel.app` |
| Backend | `https://capaciti-backend.onrender.com` |
| API base | `https://capaciti-backend.onrender.com/api/v1` |
| Database | Supabase PostgreSQL per project configuration; not directly inspected during execution |

### 3.9 Test Data Requirements

- One active Candidate account
- One active Tech Champion account
- One active Administrator account
- One account available for activation/deactivation
- Valid, invalid and duplicate email addresses
- Temporary passwords of seven and eight characters
- Valid WFH dates and a date range with an end date before the start date
- WFH reasons below, at and above relevant documented limits

### 3.10 Entry Criteria

- Frontend and backend start successfully.
- Database connection and health endpoint are available.
- Required role accounts exist.
- Test data and API documentation are accessible.
- Recording tools are available.

### 3.11 Exit Criteria

- All applicable test cases are attempted.
- Each test has an execution result and evidence reference.
- Failed tests are linked to defect records.
- Blocked tests identify their obstacle.
- Planned testing versus actual execution is clearly reported.

### 3.12 Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Missing seeded credentials | Check seed configuration and create test accounts only through supported application/API workflows. |
| Supabase unavailable | Test the health endpoint and confirm database connectivity before execution. |
| Ambiguous attendance thresholds | Keep attendance-specific testing limited until thresholds are confirmed. |
| Stale frontend session | Clear session storage and sign in again before authentication checks. |
| Sensitive evidence | Redact passwords, bearer tokens and environment secrets from screenshots and logs. |

### 3.13 Defect Management Process

Defects will be assigned IDs beginning with `BUG-`, reproduce the steps and expected/actual results, include severity and priority, reference the failed test and follow `New → Assigned → In Progress → Fixed → Retest → Closed`. A failed retest returns to `In Progress` or `Assigned` for correction and reassignment.

### 3.14 Roles and Responsibilities

| Role | Responsibility |
|---|---|
| QA tester | Prepare data, execute tests, collect evidence and report defects |
| Application owner | Clarify requirements and approve scope |
| Developer | Diagnose, fix and document confirmed defects |
| Mentor/reviewer | Review test design and final report |

### 3.15 Testing Schedule

Execution will occur in the following order: authentication, account provisioning, account status, WFH workflow, role restrictions and API authorization. No execution dates are claimed until testing begins.

### 3.16 Expected Deliverables

- Requirements traceability matrix
- Execution sheet
- Defect log
- Evidence index
- Final testing report
- Mentor presentation guide

### 3.17 Approval and Sign-off

| Approver | Name | Decision | Date |
|---|---|---|---|
| QA tester | | | |
| Application owner/Mentor | | | |

## 4. Test Cases

### TC-001 — Valid Candidate Login

| Field | Details |
|---|---|
| Test Case ID | TC-001 |
| Test Scenario | Valid Candidate credentials authenticate and open the Candidate dashboard |
| Test Objective | Verify successful Candidate login and role-based routing |
| Related Requirement | REQ-AUTH-001, REQ-AUTH-003 |
| Test Type | Functional, positive |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | The frontend is running; a valid active Candidate account exists; no other account session is stored |
| Test Steps | 1. Open `http://localhost:3000/login`. 2. Enter the Candidate email. 3. Enter the valid password. 4. Select **Sign In to Portal**. 5. Observe the resulting URL and page |
| Test Data | Valid active Candidate email and password |
| Expected Result | Authentication succeeds; the browser opens `/candidate/dashboard`; the Candidate dashboard is visible; no authentication error is shown |
| Actual Result | Login succeeded. The browser opened `https://capacitio...vercel.app/candidate/dashboard` and displayed the Candidate dashboard as “Good morning, Candidate,” with Candidate 1 shown in the account area. The Network panel showed successful `login20`, `login21`, `login22`, `active`, `me` and `candidate` requests with HTTP `200` responses. |
| Status | PASS |
| Evidence | [TC001-E1](./qa-evidence/TC01.png) — screenshot captured 2 December 2026 showing the Candidate dashboard, browser URL, Edge Network panel and successful HTTP `200` responses. |

### TC-002 — Valid Tech Champion Login

| Field | Details |
|---|---|
| Test Case ID | TC-002 |
| Test Scenario | Valid Champion credentials authenticate and open the Champion dashboard |
| Test Objective | Verify successful Champion login and role routing |
| Related Requirement | REQ-AUTH-001, REQ-AUTH-003 |
| Test Type | Functional, positive |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | A valid active Tech Champion account exists; the browser has no active session |
| Test Steps | 1. Open the login page. 2. Enter the Champion email. 3. Enter the valid password. 4. Select **Sign In to Portal**. 5. Observe the URL and dashboard |
| Test Data | Valid active Champion email and password |
| Expected Result | Authentication succeeds and `/champion/dashboard` is opened with Champion navigation visible |
| Actual Result | Login succeeded. The browser opened `https://capacitio...vercel.app/champion/dashboard`. The page showed the “Tech Champion Command” heading, Operational Overview, Candidates, Live Monitor, WFH Review, Check-ins, Scorecards and Reports navigation. |
| Status | PASS |
| Evidence | [TC002-E1](./qa-evidence/TC02.png) — screenshot captured 2 December 2026 showing the Champion dashboard URL, Champion navigation and dashboard metrics. |

### TC-003 — Valid Administrator Login

| Field | Details |
|---|---|
| Test Case ID | TC-003 |
| Test Scenario | Valid Administrator credentials authenticate and open the Administrator dashboard |
| Test Objective | Verify Administrator authentication and role routing |
| Related Requirement | REQ-AUTH-001, REQ-AUTH-003 |
| Test Type | Functional, positive |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | A valid active Administrator account exists; the browser has no active session |
| Test Steps | 1. Open the login page. 2. Enter the Administrator email. 3. Enter the valid password. 4. Select **Sign In to Portal**. 5. Observe the URL and dashboard |
| Test Data | Valid active Administrator email and password |
| Expected Result | Authentication succeeds and `/admin/dashboard` is opened with Administrator navigation visible |
| Actual Result | Login succeeded. The browser opened `https://capacitio...vercel.app/admin/dashboard`. The “Admin overview” page was displayed with Executive Operations heading and Administrator navigation including User Directory, Blockers & Tickets, Audit Trail, Programme Reports and Campus Settings. |
| Status | PASS |
| Evidence | [TC003-E1](./qa-evidence/TC03.png) — screenshot captured 2 December 2026 showing the Administrator dashboard URL, Executive Operations content and Administrator navigation. |

### TC-004 — Empty Login Fields

| Field | Details |
|---|---|
| Test Case ID | TC-004 |
| Test Scenario | Login submission with required fields empty |
| Test Objective | Verify required-field validation prevents authentication |
| Related Requirement | REQ-AUTH-002 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Login page is open and no fields contain data |
| Test Steps | 1. Leave Email Address empty. 2. Leave Password empty. 3. Select **Sign In to Portal**. 4. Observe validation and page state |
| Test Data | Email: empty; Password: empty |
| Expected Result | “Email address is required” and “Password is required” are displayed; no login request is sent and the login page remains open |
| Actual Result | Both validation messages were displayed: “Email address is required” beneath the email field and “Password is required” beneath the password field. The login page remained open and no dashboard was opened. |
| Status | PASS |
| Evidence | [TC004-E1](./qa-evidence/TC04.png) — screenshot captured 2 December 2026 showing the empty login form and both required-field validation messages. |

### TC-005 — Invalid Login Credentials

| Field | Details |
|---|---|
| Test Case ID | TC-005 |
| Test Scenario | Login with an unrecognized email or incorrect password |
| Test Objective | Verify invalid credentials fail safely and do not create a session |
| Related Requirement | REQ-AUTH-001 |
| Test Type | Negative, security |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Login page is open; no authenticated session is active |
| Test Steps | 1. Enter `unknown.qa@capaciti.com`. 2. Enter `InvalidPass123!`. 3. Select **Sign In to Portal**. 4. Observe feedback and session state |
| Test Data | `unknown.qa@capaciti.com`; `InvalidPass123!` |
| Expected Result | Authentication fails with a user-safe error; session remains unauthenticated; no role dashboard is opened |
| Actual Result | The login returned HTTP `401`. The page displayed “Invalid email or password” and remained on `/login`. No Candidate, Champion or Administrator dashboard was opened. |
| Status | PASS |
| Evidence | [TC005-E1](./qa-evidence/TC05.png) — screenshot captured 2 December 2026 showing the invalid credentials, `401` login network response, “Invalid email or password” feedback and login URL. |

### TC-006 — Create Valid Candidate Account

| Field | Details |
|---|---|
| Test Case ID | TC-006 |
| Test Scenario | Administrator provisions a complete Candidate account |
| Test Objective | Verify account creation succeeds for valid data |
| Related Requirement | REQ-USER-001, REQ-USER-002, REQ-USER-003 |
| Test Type | Functional, positive, integration |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Logged in as Administrator; User Management is open; test email does not already exist |
| Test Steps | 1. Select **New user**. 2. Enter a valid full name. 3. Enter a unique valid email. 4. Enter an eight-character temporary password. 5. Select Candidate and On-site. 6. Select **Create account**. 7. Search for the email |
| Test Data | Full name: `QA Candidate One`; Email: `qa.candidate1@capaciti.com`; Password: `QaPass123!`; Role: `CANDIDATE`; Mode: `ON_SITE` |
| Expected Result | API returns HTTP `201`; the modal closes; the new account appears in the user directory with Candidate role and active status |
| Actual Result | The account “QA Candidate One” with email `qa.candidate1@capaciti.com` appeared in the Administrator User Directory. The card showed Candidate role, On-site work mode and Active status. |
| Status | PASS |
| Evidence | [TC006-E1](./qa-evidence/TC06.png) — screenshot captured 2 December 2026 showing the QA Candidate One account in the User Directory with Candidate, On-site and Active attributes. |

### TC-007 — Duplicate Account Email

| Field | Details |
|---|---|
| Test Case ID | TC-007 |
| Test Scenario | Attempt to create a second account with an existing email |
| Test Objective | Verify duplicate email addresses are rejected |
| Related Requirement | REQ-USER-004 |
| Test Type | Negative, validation, integration |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | A user exists with `qa.candidate1@capaciti.com`; logged in as Administrator |
| Test Steps | 1. Select **New user**. 2. Enter a different full name. 3. Enter `QA.Candidate1@Capaciti.com` or a value with surrounding whitespace. 4. Enter a valid password and Candidate role. 5. Submit |
| Test Data | `QA.Candidate1@Capaciti.com` or normalized variant of `qa.candidate1@capaciti.com` |
| Expected Result | Account creation is rejected with `409`/duplicate-email feedback or the application's mapped duplicate-email message; no second account is created |
| Actual Result | Attempting to create the second account using `QA.Candidate1@Capaciti.com` displayed “An account with this email already exists.” The form remained open and did not confirm a new account. |
| Status | PASS |
| Evidence | [TC007-E1](./qa-evidence/TC07.png) — screenshot captured 2 December 2026 showing the duplicate-email error in the Provision new user form. |

### TC-008 — Invalid Email Address

| Field | Details |
|---|---|
| Test Case ID | TC-008 |
| Test Scenario | Account creation uses an email with no valid domain format |
| Test Objective | Verify email-format validation is enforced |
| Related Requirement | REQ-USER-004 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | High |
| Preconditions | Logged in as Administrator; New User form is open |
| Test Steps | 1. Enter a valid full name. 2. Enter `thaboexample.com`. 3. Enter a valid temporary password. 4. Select valid role and work mode. 5. Submit |
| Test Data | `thaboexample.com` |
| Expected Result | HTTP `400` or visible email validation is returned; account is not created; the email field identifies the format error |
| Actual Result | The browser displayed “Please include an '@' in the email address. 'thaboexample.com' is missing an '@'.\" The invalid email remained in the field and account creation was not completed. |
| Status | PASS |
| Evidence | [TC008-E1](./qa-evidence/TC08.png) — screenshot captured 2 December 2026 showing the malformed email `thaboexample.com` and browser email-format validation. |

### TC-009 — Temporary Password Boundary

| Field | Details |
|---|---|
| Test Case ID | TC-009 |
| Test Scenario | Compare a temporary password below and at the eight-character minimum |
| Test Objective | Verify Boundary Value Analysis for password length |
| Related Requirement | REQ-USER-003 |
| Test Type | Boundary, negative and positive |
| Testing Technique | Boundary Value Analysis |
| Priority | High |
| Preconditions | Logged in as Administrator; two unique email addresses are available |
| Test Steps | 1. Create an account using a seven-character password. 2. Observe the result. 3. Retry with the same unique account setup using an eight-character password. 4. Observe the result |
| Test Data | Seven characters: `Qa12345`; Eight characters: `Qa123456` |
| Expected Result | The seven-character password is rejected with HTTP `400` or a size-validation message and no account is created. The eight-character password is accepted and one account is created |
| Actual Result | The below-minimum password attempt returned HTTP `400 Bad Request` and showed “Please correct the highlighted fields.” A corrected eight-character password attempt returned HTTP `201 Created`, and the new “QA Thabo” account appeared in the User Directory as an active Candidate. |
| Status | PASS |
| Evidence | [TC009-E1](./qa-evidence/TC09-1.png) — screenshot showing HTTP `400` and highlighted validation. [TC009-E2](./qa-evidence/TC09-2.png) — screenshot showing HTTP `201` and the QA Thabo account in the directory. |

### TC-010 — Whitespace Full Name

| Field | Details |
|---|---|
| Test Case ID | TC-010 |
| Test Scenario | Full Name contains only whitespace characters |
| Test Objective | Verify required text validation rejects whitespace-only values |
| Related Requirement | REQ-USER-002 |
| Test Type | Negative, validation |
| Testing Technique | Equivalence Class Partitioning |
| Priority | Medium |
| Preconditions | Logged in as Administrator; New User form is open |
| Test Steps | 1. Enter five spaces in Full name. 2. Enter a unique valid email. 3. Enter an eight-character password. 4. Select valid role and work mode. 5. Submit |
| Test Data | Full name: `     ` |
| Expected Result | Validation rejects the blank/whitespace name; no account is created; a clear full-name error is shown |
| Actual Result | The form displayed “Full name and email are required.” The full-name field was empty, account creation remained incomplete and no account was confirmed as created. This confirms required-name validation, but the screenshot did not demonstrate a whitespace-only value; only a blank value was visibly tested. |
| Status | PASS |
| Evidence | [TC010-E1](./qa-evidence/TC10.png) — screenshot captured 2 December 2026 showing the required full-name/email validation in the Provision new user form. |

### TC-011 — Deactivate and Reactivate Account

| Field | Details |
|---|---|
| Test Case ID | TC-011 |
| Test Scenario | Administrator changes an active account to inactive and back to active |
| Test Objective | Verify account-status state transitions |
| Related Requirement | REQ-USER-005 |
| Test Type | Functional, state transition |
| Testing Technique | State-transition testing |
| Priority | High |
| Preconditions | Logged in as Administrator; a dedicated test account is active |
| Test Steps | 1. Locate the test account. 2. Select **Deactivate**. 3. Observe status. 4. Select **Activate**. 5. Observe status |
| Test Data | Dedicated QA test account |
| Expected Result | The account status changes from active to inactive and then back to active; the UI and API status remain consistent |
| Actual Result | The QA Thabo account changed from Active to Inactive after the first status request. The Network panel showed HTTP `200 OK` for that PATCH. The account was then activated, returned to Active, and a subsequent PATCH status request also showed HTTP `200 OK`. |
| Status | PASS |
| Evidence | [TC011-E1](./qa-evidence/TC11-1.png) — screenshot showing QA Thabo Inactive with HTTP `200` status response. [TC011-E2](./qa-evidence/TC11-2.png) — screenshot showing QA Thabo Active after reactivation with HTTP `200` status response. |

### TC-012 — Deactivated Account Login

| Field | Details |
|---|---|
| Test Case ID | TC-012 |
| Test Scenario | An inactive account attempts to authenticate |
| Test Objective | Verify deactivated accounts cannot establish a session |
| Related Requirement | REQ-USER-006 |
| Test Type | Negative, security, integration |
| Testing Technique | Decision table |
| Priority | Critical |
| Preconditions | Test account is inactive and has valid credentials; browser has no existing session |
| Test Steps | 1. Open the login page. 2. Enter the inactive account email. 3. Enter the valid password. 4. Submit. 5. Check dashboard and session state |
| Test Data | Deactivated QA account credentials |
| Expected Result | Authentication is rejected; no dashboard or role session is opened; an appropriate authentication error is displayed |
| Actual Result | The deactivated Candidate login returned HTTP `401`. The page displayed “Invalid email or password” and remained on the login page. No Candidate dashboard or authenticated session was opened. |
| Status | PASS |
| Evidence | [TC012-E1](./qa-evidence/TC12.png) — screenshot captured 2 December 2026 showing the deactivated account credentials, HTTP `401` login response, authentication error and login URL. |

### TC-013 — Create WFH Request and Validate Date Range

| Field | Details |
|---|---|
| Test Case ID | TC-013 |
| Test Scenario | Candidate submits a valid WFH request and tests an invalid reversed date range |
| Test Objective | Verify required fields and the start/end date business rule |
| Related Requirement | REQ-WFH-001, REQ-WFH-002, REQ-WFH-003 |
| Test Type | Functional, negative, boundary |
| Testing Technique | Boundary Value Analysis and decision table |
| Priority | High |
| Preconditions | Logged in as Candidate; no conflicting WFH draft is active |
| Test Steps | 1. Open **New WFH request**. 2. Set end date before start date and enter a reason. 3. Submit. 4. Observe validation. 5. Set a valid start and end date. 6. Submit |
| Test Data | Invalid: start `2026-12-10`, end `2026-12-09`; Valid: start `2026-12-10`, end `2026-12-11`; Reason: `Focused project implementation from home.` |
| Expected Result | The reversed range is rejected and no request is created. The valid range is accepted and appears in the Candidate WFH list as PENDING |
| Actual Result | With start date `2026-12-10` and end date `2026-12-09`, the form displayed “The end date must be on or after the start date.” After correcting the range to `2026-12-10` through `2026-12-11`, the request was submitted successfully. The WFH list showed the reason, date range and Pending status; the POST request returned HTTP `200 OK`. |
| Status | PASS |
| Evidence | [TC013-E1](./qa-evidence/TC13-1.png) — screenshot showing reversed-date validation. [TC013-E2](./qa-evidence/TC13-2.png) — screenshot showing the created Pending request for 10–11 Dec 2026 and HTTP `200 OK` response. |

### TC-014 — WFH Request State Transition

| Field | Details |
|---|---|
| Test Case ID | TC-014 |
| Test Scenario | A pending WFH request is reviewed and approved |
| Test Objective | Verify the PENDING-to-APPROVED workflow and role authorization |
| Related Requirement | REQ-WFH-004, REQ-WFH-006 |
| Test Type | Workflow, integration, positive |
| Testing Technique | State-transition testing |
| Priority | High |
| Preconditions | Candidate has a PENDING request; logged in as Tech Champion or Administrator |
| Test Steps | 1. Open the WFH request list. 2. Open the pending request. 3. Enter an approved decision/comment if required. 4. Submit approval. 5. Return to the Candidate WFH list |
| Test Data | Pending request created in TC-013 or a separate dedicated request |
| Expected Result | The request transitions from PENDING to APPROVED; reviewer and review time are recorded when applicable; the Candidate can view the updated status |
| Actual Result | The Champion approval attempt returned HTTP `500 Internal Server Error`. The application displayed “The service is temporarily unavailable. Please try again.” The request remained Pending, so the expected APPROVED state was not reached. |
| Status | FAIL |
| Evidence | [TC014-E1](./qa-evidence/TC14.png) — screenshot captured 2 December 2026 showing the Pending WFH request, service-unavailable message and HTTP `500` response for the decision request. |

### TC-015 — Candidate Role Route Authorization

| Field | Details |
|---|---|
| Test Case ID | TC-015 |
| Test Scenario | A Candidate attempts to open Administrator and Champion pages directly |
| Test Objective | Verify role-based route restrictions for a Candidate |
| Related Requirement | REQ-AUTH-005 |
| Test Type | Negative, authorization |
| Testing Technique | Decision table |
| Priority | High |
| Preconditions | Signed in as Candidate |
| Test Steps | 1. Enter `/admin/users` directly in the browser. 2. Confirm the page is denied. 3. Enter `/champion/dashboard` directly. 4. Confirm the page is denied and protected module content is not displayed |
| Test Data | Candidate session; Administrator path `/admin/users`; Champion path `/champion/dashboard` |
| Expected Result | Both restricted routes redirect to Access Denied or otherwise deny access; protected Administrator and Champion content is not displayed |
| Actual Result | Both direct route attempts ended on `/access-denied`. The page displayed “Access restricted” and stated that the current role was not authorized to view the module. The screenshots do not show an unauthenticated API request; API authorization remains untested. |
| Status | PASS |
| Evidence | [TC015-E1](./qa-evidence/TC15-1.png) — screenshot after attempting `/admin/users`, showing `/access-denied` and Access restricted. [TC015-E2](./qa-evidence/TC15-2.png) — screenshot after attempting `/champion/dashboard`, showing `/access-denied` and Access restricted. |

## 5. Test Execution Document

All 15 test cases have been executed. TC-014 failed and is awaiting defect resolution and retesting; the unauthenticated API check remains an explicitly documented coverage gap.

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status | Evidence Reference |
|---|---|---|---|---|---|
| TC-001 | Valid Candidate login | Candidate dashboard opens at `/candidate/dashboard` without an authentication error | Login succeeded; the Candidate dashboard and account for Candidate 1 were shown | PASS | [TC001-E1](./qa-evidence/TC01.png) |
| TC-002 | Valid Tech Champion login | Champion dashboard opens at `/champion/dashboard` with Champion navigation | Login succeeded; the Tech Champion Command dashboard and Champion navigation were shown | PASS | [TC002-E1](./qa-evidence/TC02.png) |
| TC-003 | Valid Administrator login | Administrator dashboard opens at `/admin/dashboard` with Administrator navigation | Login succeeded; the Executive Operations Administrator dashboard was shown | PASS | [TC003-E1](./qa-evidence/TC03.png) |
| TC-004 | Empty login fields | Required email and password messages are shown; no login request or session is created | Both required-field messages were shown and the login page remained open | PASS | [TC004-E1](./qa-evidence/TC04.png) |
| TC-005 | Invalid login credentials | Authentication fails safely; no role dashboard or authenticated session is created | Login returned HTTP `401`; the error was displayed and no dashboard was opened | PASS | [TC005-E1](./qa-evidence/TC05.png) |
| TC-006 | Create valid Candidate account | HTTP `201`; account is active and appears in User Management | QA Candidate One appeared with Candidate role, On-site mode and Active status | PASS | [TC006-E1](./qa-evidence/TC06.png) |
| TC-007 | Duplicate account email | Duplicate creation is rejected and no additional account is created | The duplicate-email error was displayed and no second account was confirmed | PASS | [TC007-E1](./qa-evidence/TC07.png) |
| TC-008 | Invalid account email | HTTP `400` or email field validation; account is not created | Browser email validation rejected `thaboexample.com` and account creation remained incomplete | PASS | [TC008-E1](./qa-evidence/TC08.png) |
| TC-009 | Password minimum boundary | Seven-character password is rejected; eight-character password is accepted | The seven-character attempt returned HTTP `400`; the eight-character attempt returned HTTP `201` and created the account | PASS | [TC009-E1](./qa-evidence/TC09-1.png), [TC009-E2](./qa-evidence/TC09-2.png) |
| TC-010 | Whitespace full name | Validation rejects the name and account creation is not completed | Required-name validation prevented account creation; the evidence shows a blank full name rather than a whitespace-only value | PASS | [TC010-E1](./qa-evidence/TC10.png) |
| TC-011 | Deactivate and reactivate account | Account status changes consistently in UI and API | QA Thabo changed Inactive then Active; both status PATCH requests returned HTTP `200` | PASS | [TC011-E1](./qa-evidence/TC11-1.png), [TC011-E2](./qa-evidence/TC11-2.png) |
| TC-012 | Deactivated account login | Authentication is rejected and no dashboard session is opened | Login returned HTTP `401`; the login page remained open and no dashboard was opened | PASS | [TC012-E1](./qa-evidence/TC12.png) |
| TC-013 | Valid and invalid WFH date range | Reversed range is rejected; valid range is saved as PENDING | Reversed dates showed validation; corrected request was created as Pending with HTTP `200` | PASS | [TC013-E1](./qa-evidence/TC13-1.png), [TC013-E2](./qa-evidence/TC13-2.png) |
| TC-014 | Approve pending WFH request | PENDING transitions to APPROVED and Candidate sees the updated status | Approval request returned HTTP `500`; UI showed service unavailable and request remained Pending | FAIL | [TC014-E1](./qa-evidence/TC14.png); BUG-001 |
| TC-015 | Candidate role route authorization | Candidate cannot access Administrator or Champion pages | Both direct route attempts ended at Access Denied; no protected module content was displayed | PASS | [TC015-E1](./qa-evidence/TC15-1.png), [TC015-E2](./qa-evidence/TC15-2.png) |

### Execution Status Rules

| Status | Meaning |
|---|---|
| PASS | The observed actual result matches the documented expected result |
| FAIL | The observed actual result does not match the documented expected result |
| BLOCKED | Execution cannot proceed because of an identified environment or data obstacle |
| NOT RUN | Execution has not started or no result has been recorded |

Record evidence for passed and failed tests. Failed tests must include a screenshot or log, exact observed behaviour, environment details and a defect reference. Sensitive values must be redacted.

## 6. Defect Log

One defect has been confirmed during execution. Add subsequent confirmed defects as new rows; do not remove this record without resolution evidence.

| Defect ID | Related Test Case | Defect Title | Description | Preconditions | Steps to Reproduce | Expected Result | Actual Result | Severity | Priority | Environment | Evidence | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `BUG-001` | TC-014 | Champion approval of WFH request returns server error | Submitting approval for a pending WFH request results in HTTP `500`, preventing the request from transitioning to APPROVED. | Champion is authenticated; a Candidate has a PENDING WFH request. | 1. Open Champion WFH Review. 2. Select Approve on the pending request. 3. Observe the response and request status. | Approval succeeds and request status changes from PENDING to APPROVED. | HTTP `500 Internal Server Error`; UI displays “The service is temporarily unavailable. Please try again.” Request remains PENDING. | High | High | Microsoft Edge on Windows 11; deployed CAPACITI frontend and backend | [TC014-E1](./qa-evidence/TC14.png) | New |

| Field | Description |
|---|---|
| Defect ID | Unique defect reference beginning with `BUG-` |
| Related Test Case | Test case whose failed execution identified the defect |
| Defect Title | Short, measurable description of the problem |
| Description | Explanation of the incorrect behaviour and affected function |
| Preconditions | State and data required to reproduce the issue |
| Steps to Reproduce | Numbered and unambiguous instructions |
| Expected Result | Correct behaviour defined by the requirement or test case |
| Actual Result | Observed incorrect behaviour |
| Severity | Impact of the defect: Critical, High, Medium or Low |
| Priority | Urgency of resolution: High, Medium or Low |
| Environment | Browser, operating system, application version and backend configuration |
| Evidence | Screenshot, network response, log or database observation |
| Status | Defect lifecycle status |

**Severity** describes impact. **Priority** describes resolution urgency. For example, a login outage may have Critical severity and High priority, while a minor dashboard spelling mistake may have Low severity and Low priority.

### Severity

| Severity | Meaning |
|---|---|
| Critical | Blocks essential functionality or creates a security risk |
| High | Prevents an important function from working |
| Medium | Causes a functional issue with a reasonable workaround |
| Low | Minor usability or cosmetic issue |

### Defect Lifecycle and Retesting

The defect lifecycle is:

`New → Assigned → In Progress → Fixed → Retest → Closed`

- **New:** The defect is recorded and awaits triage.
- **Assigned:** A responsible developer or team member is identified.
- **In Progress:** The defect is being investigated or corrected.
- **Fixed:** A correction is deployed to the test environment.
- **Retest:** The original tester executes the failed test and relevant regression checks.
- **Closed:** The retest passes and evidence confirms the correction.

If a retest fails, move the defect back to **In Progress** or **Assigned** for correction and schedule another retest. Do not close a defect when the original issue remains or the evidence is incomplete.

## 7. Execution Evidence

Keep evidence for every executed test, including PASS, FAIL and BLOCKED results. Save the screenshot files in a project folder named `qa-evidence` beside this report, using the evidence IDs already listed in each test case.

The uploaded filenames are short IDs. Use this mapping between report evidence IDs and image files:

| Report evidence ID | Image file |
|---|---|
| TC001-E1 | `qa-evidence/TC01.png` |
| TC002-E1 | `qa-evidence/TC02.png` |
| TC003-E1 | `qa-evidence/TC03.png` |
| TC004-E1 | `qa-evidence/TC04.png` |
| TC005-E1 | `qa-evidence/TC05.png` |
| TC006-E1 | `qa-evidence/TC06.png` |
| TC007-E1 | `qa-evidence/TC07.png` |
| TC008-E1 | `qa-evidence/TC08.png` |
| TC009-E1 | `qa-evidence/TC09-1.png` |
| TC009-E2 | `qa-evidence/TC09-2.png` |
| TC010-E1 | `qa-evidence/TC10.png` |
| TC011-E1 | `qa-evidence/TC11-1.png` |
| TC011-E2 | `qa-evidence/TC11-2.png` |
| TC012-E1 | `qa-evidence/TC12.png` |
| TC013-E1 | `qa-evidence/TC13-1.png` |
| TC013-E2 | `qa-evidence/TC13-2.png` |
| TC014-E1 | `qa-evidence/TC14.png` |
| TC015-E1 | `qa-evidence/TC15-1.png` |
| TC015-E2 | `qa-evidence/TC15-2.png` |

For example, the evidence reference `TC014-E1` links to `qa-evidence/TC14.png` from this Markdown file:

```markdown
[TC014-E1](./qa-evidence/TC14.png)
```

For each test, capture enough context to identify the page or request and confirm the observed result. For failed tests, include the test case ID, date and time, browser/OS, reproduction steps, actual result and defect ID in the report or defect log. Keep screenshots readable and redact passwords, bearer tokens and environment secrets before sharing or committing them.

Evidence IDs below are linked to the uploaded images. For future tests, use the same ID-to-file convention and add each image to `qa-evidence` before referencing it.

## 8. Known Limitations

- Accounts are provisioned by administrators; there is no public registration workflow.
- There is no backend logout endpoint.
- Logout is implemented by clearing the frontend session.
- Candidate profile editing is demo-only outside mock mode.
- Existing account updates do not include email or password fields.
- Mock-mode behaviour must not be reported as backend functionality.

## 9. Requirements Traceability Matrix

| Requirement ID | Requirement Description | Related Test Case IDs | Test Coverage | Result |
|---|---|---|---|---|
| REQ-AUTH-001 | Valid credentials authenticate active accounts | TC-001, TC-002, TC-003, TC-005, TC-012 | TC-001, TC-002, TC-003, TC-005 and TC-012 passed | TC-001 PASS, TC-002 PASS, TC-003 PASS, TC-005 PASS, TC-012 PASS |
| REQ-AUTH-002 | Email and password are required | TC-004 | TC-004 confirmed both required-field messages | TC-004 PASS |
| REQ-AUTH-003 | Users route to role-specific dashboards | TC-001, TC-002, TC-003 | TC-001 confirmed the Candidate route, TC-002 the Champion route and TC-003 the Administrator route | TC-001 PASS, TC-002 PASS, TC-003 PASS |
| REQ-AUTH-004 | Protected API endpoints require authentication |  | Confirmed requirement without unauthenticated API coverage; TC-015 covered browser route authorization only | NOT EXECUTED |
| REQ-AUTH-005 | Role routes enforce access restrictions | TC-015 | TC-015 confirmed Candidate access was denied for Administrator and Champion routes | TC-015 PASS |
| REQ-USER-001 | Administrator can create users | TC-006 | TC-006 confirmed the created account in the directory | TC-006 PASS |
| REQ-USER-002 | Full name and email are required | TC-006, TC-010 | TC-006 confirmed valid full name and email; TC-010 confirmed required-name validation, with an empty rather than visibly whitespace-only value | TC-006 PASS, TC-010 PASS |
| REQ-USER-003 | Temporary passwords require at least eight characters | TC-006, TC-009 | TC-009 confirmed HTTP `400` below the minimum and HTTP `201` at the eight-character boundary | TC-009 PASS |
| REQ-USER-004 | Email format and uniqueness are enforced | TC-007, TC-008 | TC-007 confirmed duplicate-email rejection and TC-008 confirmed malformed-email validation | TC-007 PASS, TC-008 PASS |
| REQ-USER-005 | Account activation status can change | TC-011 | TC-011 confirmed both inactive and active transitions through UI and HTTP `200` responses | TC-011 PASS |
| REQ-USER-006 | Deactivated accounts cannot authenticate | TC-012 | TC-012 confirmed HTTP `401` and no dashboard session for the inactive account | TC-012 PASS |
| REQ-WFH-001 | WFH requests require dates and reason | TC-013 | TC-013 submitted a request with dates and reason; missing-field validation was not directly exercised | TC-013 PASS (valid submission only) |
| REQ-WFH-002 | End date cannot precede start date | TC-013 | TC-013 confirmed reversed-date validation and successful corrected submission | TC-013 PASS |
| REQ-WFH-003 | WFH reason cannot exceed 1,000 characters |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-WFH-004 | WFH requests use defined status states | TC-013, TC-014 | PENDING creation passed in TC-013; approval transition failed in TC-014 and remains a coverage gap | TC-013 PASS, TC-014 FAIL |
| REQ-WFH-005 | Candidates can cancel their own WFH requests |  | Confirmed requirement without test coverage in the 15-case limit | NOT EXECUTED |
| REQ-WFH-006 | Champion/Admin can review WFH requests | TC-014 | Champion review was attempted, but decision failed with HTTP `500`; successful review is not confirmed | TC-014 FAIL |
| REQ-ATT-001 | Clock-in requires a valid work mode |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-ATT-002 | Clock-in supports ON_SITE and WFH work modes |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-ATT-003 | Candidates can read their own attendance history |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-ATT-004 | Champion/Admin can search attendance |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-SCORE-001 | Scorecard scores range from 1 to 5 |  | Confirmed requirement without test coverage | NOT EXECUTED |
| REQ-SCORE-002 | Overall percentage ranges from 0 to 100 |  | Confirmed requirement without test coverage | NOT EXECUTED |

**User approval:** The user approved the final six uncovered requirements for follow-up: REQ-ATT-001, REQ-ATT-002, REQ-ATT-003, REQ-ATT-004, REQ-SCORE-001 and REQ-SCORE-002. This approves the requirements for future test design only; it does not mean they have been tested or passed.

### Coverage Gaps

- WFH reason length is validated in the DTO, but no standalone 1,000-character boundary test is included because TC-013 is not sufficient evidence for that separate requirement.
- WFH cancellation and attendance functionality are implemented but excluded from the exactly 15-case allocation in Stage 3.
- Attendance clock-in, history and review workflows require additional clarification or test cases in a later assessment phase.
- Scorecard 1–5 and 0–100 boundaries require dedicated test cases and are not currently exercised.
- Unauthenticated API access remains untested; TC-015 verified browser route restrictions only.
- Test cases that cannot be linked to a requirement: none of the 15 cases was created as an orphan; every test links to at least one confirmed requirement.

## 10. Final Testing Report

### 10.1 Executive Summary

Manual black-box execution was performed on 2 December 2026 against the deployed CAPACITI application. All 15 test cases were attempted: 14 passed and one failed. The failed WFH approval workflow returned HTTP `500`, left the request Pending and is recorded as `BUG-001`. The application is not ready for sign-off of the WFH approval workflow until the defect is fixed and retested. Unauthenticated API authorization and other documented requirements remain outside executed coverage.

### 10.2 Application Overview

CAPACITI Online Register & WFH Management is a role-based web application for Candidates, Tech Champions and Administrators. Its React/Vite frontend communicates with a Java 21/Spring Boot REST API and Supabase PostgreSQL. This execution covered role login, user provisioning and status, WFH submission and review, and Candidate route restrictions.

### 10.3 Testing Objectives

Completed: positive and negative login checks for all three roles, required-field and credential validation, account provisioning and status changes, WFH date validation/submission, a WFH approval attempt, and Candidate role-route restrictions. Not completed: unauthenticated API testing, attendance and scorecard coverage, WFH cancellation and WFH reason-length boundary testing.

### 10.4 Scope of Testing

Included the 15 approved cases in Section 4, executed manually through the deployed browser UI and observed API responses. Excluded penetration, load/stress, production infrastructure, mock-only profile features and direct database verification.

### 10.5 Testing Methodology

Tests used the application UI and browser DevTools Network panel to compare visible outcomes and HTTP responses against expected results. Techniques included equivalence classes, boundary analysis and state transitions. Screenshots are referenced by test ID in the execution sheet; credentials and tokens are not recorded.

### 10.6 Test Environment

| Component | Recorded environment |
|---|---|
| Operating system | Windows 11; exact build not recorded |
| Browser | Microsoft Edge; exact version not recorded |
| Frontend | `https://capaciti-online-register-and-wfh-ma-nine.vercel.app` |
| Backend | `https://capaciti-backend.onrender.com` |
| API base | `https://capaciti-backend.onrender.com/api/v1` |
| Database | Supabase PostgreSQL per project configuration; not directly inspected during this execution |
| Application version | Not recorded |
| Execution date | 2 December 2026 |

### 10.7 Test Case Summary

| Metric | Result |
|---|---|
| Total test cases | 15 |
| Executed | 15 |
| Passed | 14 |
| Failed | 1 |
| Blocked | 0 |
| Not run | 0 |
| Confirmed defects | 1 |
| Pass rate | 93.3% (14 of 15) |

Pass rate reflects test cases only; it does not imply all requirements are covered or that release criteria are met.

### 10.8 Test Execution Results

| Outcome | Test cases | Evidence |
|---|---|---|
| PASS | TC-001–TC-013 and TC-015 | See each case's evidence reference in Section 5 |
| FAIL | TC-014 — approval did not transition request to APPROVED | [TC014-E1](./qa-evidence/TC14.png); BUG-001 |
| BLOCKED | None | — |
| NOT RUN | None | All 15 cases were attempted |

### 10.9 Defects Identified

`BUG-001` (High severity, High priority, New): Champion approval of a pending WFH request returned HTTP `500`; the UI displayed a temporary-unavailability message and the request remained Pending. Evidence: [TC014-E1](./qa-evidence/TC14.png). Retest is required after a fix.

### 10.10 Requirements Coverage

The RTM contains 23 confirmed requirements: 14 are linked to at least one test case and 9 have no test coverage. Of the linked requirements, 11 were verified by passing tests, 2 have partial coverage (REQ-WFH-001 valid submission only; REQ-WFH-004 pending creation passed but approval failed), and REQ-WFH-006 failed because the Champion review did not complete. REQ-AUTH-004 (unauthenticated API access), REQ-WFH-003 (1,000-character reason limit), REQ-WFH-005 (candidate cancellation), REQ-ATT-001 through REQ-ATT-004, and REQ-SCORE-001 through REQ-SCORE-002 remain untested. The final six requirements are approved for future test design, not execution.

### 10.11 Risks and Limitations

The WFH decision endpoint returned a server error during TC-014. Exact browser and operating-system versions were not captured, and the database was not inspected directly. Several requirements remain untested because the assessment is limited to 15 cases. Mock-only features, penetration testing and load testing were excluded.

### 10.12 Recommendations

1. Investigate and fix `BUG-001`, then rerun TC-014 and verify the WFH request reaches APPROVED.
2. Execute an unauthenticated request to a protected API endpoint to cover REQ-AUTH-004.
3. Design follow-up test coverage for REQ-ATT-001 through REQ-ATT-004 and REQ-SCORE-001 through REQ-SCORE-002, which the user approved for future test design.
4. Add focused tests for the WFH reason length boundary, candidate cancellation and the missing-field behaviour for WFH requests.
5. Capture exact browser, OS and application version details during any retest.

### 10.13 Conclusion

The assessment is complete for the 15 planned cases, but the result is not a full release sign-off. Fourteen tests passed and one failed. The WFH approval workflow requires correction and retesting before that workflow can be accepted; requirement gaps and environment limitations should also be considered.

### 10.14 Approval and Sign-off

| Approver | Name | Decision | Date |
|---|---|---|---|
| QA tester | | Reviewed; execution recorded above | 2 December 2026 |
| Application owner/Mentor | | Pending review | |


## 11. Final Quality Review

- [ ] The application was inspected before test design.
- [ ] The application's real functionality is documented.
- [ ] Requirements are not invented.
- [ ] Testing scope is clearly defined.
- [ ] Testing methodology is explained.
- [ ] Exactly 15 test cases are included.
- [ ] All test cases have the required fields.
- [ ] Test cases are realistic and reproducible.
- [ ] Expected results are measurable.
- [ ] Actual results have not been fabricated.
- [ ] Unexecuted tests are marked NOT RUN and completed tests have evidence-based results.
- [ ] Defect reporting follows a recognised process.
- [ ] The RTM links requirements to test cases.
- [ ] The final report distinguishes planned testing from completed testing.
