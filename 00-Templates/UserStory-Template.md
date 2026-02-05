# User Story Template

## User Story Format

```
As a [type of user],
I want [goal/desire],
So that [benefit/value].
```

---

## User Story: US-XXX - [Story Title]

### Basic Information

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-XXX |
| **Epic** | [Epic Name] |
| **Sprint** | [Sprint Number] |
| **Priority** | Critical / High / Medium / Low |
| **Story Points** | [1, 2, 3, 5, 8, 13] |
| **Status** | Backlog / Ready / In Progress / Done |

---

### User Story

**As a** [role/persona],
**I want** [feature/capability],
**So that** [benefit/business value].

---

### Acceptance Criteria

Using **Given-When-Then** format:

#### AC-1: [Scenario Name]
```gherkin
Given [precondition/context]
And [additional context if needed]
When [action/trigger]
Then [expected outcome]
And [additional outcome if needed]
```

#### AC-2: [Scenario Name]
```gherkin
Given [precondition/context]
When [action/trigger]
Then [expected outcome]
```

#### AC-3: [Scenario Name]
```gherkin
Given [precondition/context]
When [action/trigger]
Then [expected outcome]
```

---

### Definition of Done

- [ ] Code completed and peer-reviewed
- [ ] Unit tests written and passing
- [ ] Integration tests passing
- [ ] Acceptance criteria verified
- [ ] Documentation updated
- [ ] Deployed to staging environment
- [ ] Product Owner approval received

---

### Dependencies
- [Dependency 1]
- [Dependency 2]

---

### Notes
[Any additional context, technical notes, or design considerations]

---

### Mockup/Wireframe Reference
[Link to mockup or include image]

---

### Related Items
- **Use Cases:** UC-XXX
- **Requirements:** FR-XXX
- **Related Stories:** US-XXX

---

## Example User Stories

### Example 1: E-Commerce
**US-001: User Registration**

**As a** new customer,
**I want** to create an account with my email and password,
**So that** I can save my preferences and track my orders.

**Acceptance Criteria:**

AC-1: Successful Registration
```gherkin
Given I am on the registration page
And I have not registered before
When I enter a valid email, password, and confirm password
And I click the "Register" button
Then my account should be created
And I should receive a confirmation email
And I should be logged in automatically
```

AC-2: Duplicate Email
```gherkin
Given I am on the registration page
When I enter an email that is already registered
And I click the "Register" button
Then I should see an error message "Email already exists"
And the account should not be created
```

AC-3: Password Validation
```gherkin
Given I am on the registration page
When I enter a password with less than 8 characters
Then I should see an error message about password requirements
```

---

### Example 2: Banking
**US-002: View Account Balance**

**As a** bank customer,
**I want** to view my current account balance,
**So that** I can manage my finances effectively.

**Acceptance Criteria:**

AC-1: Display Balance
```gherkin
Given I am logged into my banking app
When I navigate to the account overview page
Then I should see my current balance displayed prominently
And the balance should be updated in real-time
```

---

## INVEST Criteria Checklist

Good user stories follow INVEST:

- [ ] **I**ndependent - Can be developed separately
- [ ] **N**egotiable - Details can be discussed
- [ ] **V**aluable - Delivers value to user/business
- [ ] **E**stimable - Can be estimated by the team
- [ ] **S**mall - Can be completed in one sprint
- [ ] **T**estable - Has clear acceptance criteria
