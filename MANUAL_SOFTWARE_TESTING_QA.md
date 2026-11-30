# CAPACITI Online Register — Manual Software Testing Report

**Project:** CAPACITI Online Register & WFH Management  
**Testing approach:** Manual, black-box functional testing  
**Environment:** Windows 11, Google Chrome, local development environment  
**Version:** 1.0  
**Date:** 30 November 2026

## 1. Executive Summary

This report defines and records the manual testing scope for the CAPACITI Online Register application.

Testing focuses on implemented authentication, account provisioning, role restrictions, attendance and work-from-home functionality. The report contains 15 test cases, execution records and an initial defect log.

**Current status**

| Item | Result |
|---|---|
| Test cases | 15 |
| Executed | 0 |
| Passed | Not established |
| Failed | Not established |
| Confirmed defects | None |
| Overall outcome | Pending execution |

## 2. Testing Scope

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

## 3. Test Environment

| Component | Confirmed value |
|---|---|
| Application | CAPACITI Online Register |
| Frontend | `http://localhost:3000` |
| Backend | `http://localhost:8080` |
| API base | `http://localhost:8080/api/v1` |
| Swagger | `http://localhost:8080/swagger-ui.html` |
| Health check | `http://localhost:8080/actuator/health` |
| Database | Supabase PostgreSQL |

Record the exact operating system and Chrome versions during execution.

## 4. Entry and Exit Criteria

### Entry criteria

- Backend and frontend start successfully.
- Database is available.
- Admin, Champion and Candidate accounts are available.
- Test data is prepared.
- Application and Swagger pages are accessible.

### Exit criteria

- All applicable test cases are executed.
- Every result is PASS, FAIL or BLOCKED.
- Failed tests include evidence and a defect ID.
- Critical defects are reported.
- Outstanding risks are documented.

## 5. Test Cases

| ID | Test | Precondition | Steps | Expected result | Priority |
|---|---|---|---|---|---|
| TC-001 | Valid Candidate login | Candidate account exists | Enter valid email and password; submit | Login succeeds; Candidate dashboard opens | Critical |
| TC-002 | Valid Champion login | Champion account exists | Enter valid email and password; submit | Login succeeds; Champion dashboard opens | Critical |
| TC-003 | Valid Administrator login | Administrator account exists | Enter valid email and password; submit | Login succeeds; Administrator dashboard opens | Critical |
| TC-004 | Empty login fields | Login page is open | Submit with email and password empty | Required-field messages are displayed; login is rejected | High |
| TC-005 | Invalid login credentials | Login page is open | Enter incorrect email or password | Authentication fails; login remains available | High |
| TC-006 | Create valid Candidate account | Signed in as Administrator | Open New User; enter valid name, email, temporary password, Candidate role and work mode | Account is created with HTTP `201`; account appears in the user list | Critical |
| TC-007 | Duplicate account email | An account with the test email exists | Create another account using the same email with different letter case or whitespace | HTTP `409` `EMAIL_ALREADY_EXISTS`; existing account is unchanged | High |
| TC-008 | Invalid email address | Signed in as Administrator | Enter `thaboexample.com` and complete the other fields | HTTP `400` validation error; account is not created | High |
| TC-009 | Short temporary password | Signed in as Administrator | Enter a temporary password fewer than eight characters | HTTP `400` validation error; account is not created | High |
| TC-010 | Whitespace full name | Signed in as Administrator | Enter only spaces in Full Name and complete valid remaining fields | Full-name validation error; account is not created | Medium |
| TC-011 | Invalid Champion assignment | Signed in as Administrator | Enter the ID of a Candidate or Administrator as the Champion | HTTP `400`; account is not created | High |
| TC-012 | Deactivate account | Signed in as Administrator | Open User Management; deactivate an active account | Account status changes to inactive | High |
| TC-013 | Deactivated account login | Account has been deactivated | Attempt login using the deactivated account credentials | Authentication is rejected | Critical |
| TC-014 | Candidate role restriction | Signed in as Candidate | Directly open a Champion or Administrator URL | Access denied or redirect to an allowed page | Critical |
| TC-015 | Protected API without token | No valid session or bearer token is available | Call a protected endpoint such as `/api/v1/auth/me` | HTTP `401` authentication failure | Critical |

## 6. Initial Defect Log


| Defect ID | Test ID | Description | Severity | Priority | Status |
|---|---|---|---|---|---|
| BUG-001 |  |  | Pending | Pending | Not Reported |
| BUG-002 |  |  | Pending | Pending | Not Reported |

### Severity

| Severity | Meaning |
|---|---|
| Critical | Blocks essential functionality or creates a security risk |
| High | Prevents an important function from working |
| Medium | Causes a functional issue with a reasonable workaround |
| Low | Minor usability or cosmetic issue |

## 7. Execution Evidence

Capture the following for every failed test:

- Screenshot
- Test case ID
- Date and time
- Browser and operating system
- Steps to reproduce
- Actual result
- Defect ID

Do not include passwords, bearer tokens or environment secrets.

## 8. Known Limitations

- Accounts are provisioned by administrators; there is no public registration workflow.
- There is no backend logout endpoint.
- Logout is implemented by clearing the frontend session.
- Candidate profile editing is demo-only outside mock mode.
- Existing account updates do not include email or password fields.
- Mock-mode behaviour must not be reported as backend functionality.

## 9. Requirements Traceability

| Requirement | Test cases |
|---|---|
| Candidate login | TC-001 |
| Champion login | TC-002 |
| Administrator login | TC-003 |
| Mandatory login validation | TC-004 |
| Invalid authentication | TC-005 |
| Account provisioning | TC-006 |
| Duplicate email handling | TC-007 |
| Email validation | TC-008 |
| Temporary password validation | TC-009 |
| Required name validation | TC-010 |
| Champion assignment validation | TC-011 |
| Account activation status | TC-012 |
| Deactivated account handling | TC-013 |
| Role-based access | TC-014 |
| Protected API authorization | TC-015 |
