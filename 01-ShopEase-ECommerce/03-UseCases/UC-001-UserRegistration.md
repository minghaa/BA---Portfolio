# Use Case: UC-001 - User Registration

## Basic Information

| Attribute | Value |
|-----------|-------|
| **Use Case ID** | UC-001 |
| **Use Case Name** | User Registration |
| **Version** | 1.0 |
| **Created Date** | 2026-01-16 |
| **Author** | BA Portfolio |
| **Priority** | High |
| **Status** | Approved |

---

## Description
This use case describes the process by which a new user creates an account on the ShopEase platform using email and password.

---

## Actors

| Actor | Type | Description |
|-------|------|-------------|
| Guest User | Primary | An unregistered visitor who wants to create an account |
| Email Service | System | External service that sends verification emails |

---

## Preconditions
1. User has access to the ShopEase website
2. User has a valid email address
3. User is not currently logged in
4. Email service is operational

---

## Postconditions

### Success Postconditions
1. A new user account is created in the database
2. Verification email is sent to the user
3. User can log in after email verification

### Failure Postconditions
1. No account is created
2. User is informed of the reason for failure

---

## Triggers
- User clicks "Register" or "Sign Up" button

---

## Main Flow (Basic Flow)

| Step | Actor | System |
|------|-------|--------|
| 1 | User navigates to registration page | |
| 2 | | System displays registration form with fields: Email, Password, Confirm Password, First Name, Last Name |
| 3 | User enters all required information | |
| 4 | User clicks "Create Account" button | |
| 5 | | System validates all input fields |
| 6 | | System checks if email already exists |
| 7 | | System creates user account with "Pending Verification" status |
| 8 | | System sends verification email with unique link |
| 9 | | System displays success message: "Account created! Please check your email to verify." |
| 10 | User opens email and clicks verification link | |
| 11 | | System validates verification token |
| 12 | | System updates account status to "Active" |
| 13 | | System redirects user to login page with success message |

---

## Alternative Flows

### AF-1: Registration via Social Login (Google)
**Branches from:** Step 2 of Main Flow
**Condition:** User clicks "Continue with Google" button

| Step | Actor | System |
|------|-------|--------|
| 1 | User clicks "Continue with Google" | |
| 2 | | System redirects to Google OAuth consent screen |
| 3 | User grants permission | |
| 4 | | System receives user data from Google |
| 5 | | System creates account with verified status (no email verification needed) |
| 6 | | System logs user in and redirects to home page |

**Returns to:** End (success)

### AF-2: Registration via Social Login (Facebook)
**Branches from:** Step 2 of Main Flow
**Condition:** User clicks "Continue with Facebook" button

Similar to AF-1 but with Facebook OAuth.

---

## Exception Flows

### EF-1: Email Already Exists
**Occurs at:** Step 6 of Main Flow
**Condition:** Email is already registered

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays error: "An account with this email already exists" |
| 2 | | System provides link to login page and password reset |

**Result:** Registration not completed

### EF-2: Password Validation Failed
**Occurs at:** Step 5 of Main Flow
**Condition:** Password does not meet requirements

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays error: "Password must be at least 8 characters with 1 uppercase and 1 number" |
| 2 | User corrects password | |

**Result:** Returns to Step 4

### EF-3: Passwords Don't Match
**Occurs at:** Step 5 of Main Flow
**Condition:** Password and Confirm Password fields don't match

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays error: "Passwords do not match" |

**Result:** Returns to Step 3

### EF-4: Verification Link Expired
**Occurs at:** Step 11 of Main Flow
**Condition:** Verification token is expired (>24 hours)

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays: "Verification link expired" |
| 2 | | System provides option to resend verification email |
| 3 | User clicks "Resend Email" | |
| 4 | | System generates new token and sends new email |

**Result:** User must click new verification link

---

## Business Rules

| Rule ID | Rule Description |
|---------|-----------------|
| BR-001 | Email must be unique across all accounts |
| BR-002 | Password minimum: 8 characters, 1 uppercase, 1 number |
| BR-003 | Verification link expires after 24 hours |
| BR-004 | Maximum 5 verification email resends per hour |

---

## Data Requirements

| Data Element | Type | Required | Validation |
|--------------|------|----------|------------|
| Email | String | Yes | Valid email format, max 255 chars |
| Password | String | Yes | Min 8 chars, 1 uppercase, 1 number |
| Confirm Password | String | Yes | Must match Password |
| First Name | String | Yes | 2-50 characters, letters only |
| Last Name | String | Yes | 2-50 characters, letters only |

---

## UI Mockup Reference
See: [Wireframes - Registration Page](../09-Wireframes/Wireframes.md#registration)

---

## Non-Functional Requirements

| Type | Requirement |
|------|-------------|
| Performance | Registration completes in < 3 seconds |
| Security | Password is hashed before storage |
| Security | HTTPS required for registration |
| Usability | Form is mobile-responsive |

---

## Related Artifacts
- **User Stories:** US-001, US-002
- **SRS Requirements:** FR-101 to FR-108
- **Test Cases:** TC-001 to TC-010
