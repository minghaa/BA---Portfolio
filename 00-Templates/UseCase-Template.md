# Use Case Template

## Use Case: UC-XXX - [Use Case Name]

### Basic Information

| Attribute | Value |
|-----------|-------|
| **Use Case ID** | UC-XXX |
| **Use Case Name** | [Name] |
| **Version** | 1.0 |
| **Created Date** | YYYY-MM-DD |
| **Last Updated** | YYYY-MM-DD |
| **Author** | [Author Name] |
| **Priority** | High / Medium / Low |
| **Status** | Draft / Review / Approved |

---

### Description
[Provide a brief description of what this use case accomplishes. 2-3 sentences.]

---

### Actors

| Actor | Type | Description |
|-------|------|-------------|
| [Actor Name] | Primary | [Description] |
| [Actor Name] | Secondary | [Description] |
| [System Name] | System | [Description] |

---

### Preconditions
1. [Condition that must be true before the use case begins]
2. [Another precondition]

---

### Postconditions

#### Success Postconditions
1. [Condition that is true after successful completion]
2. [Another success condition]

#### Failure Postconditions
1. [Condition that is true if the use case fails]

---

### Triggers
- [What event initiates this use case]

---

### Main Flow (Basic Flow)

| Step | Actor | System |
|------|-------|--------|
| 1 | [Actor action] | |
| 2 | | [System response] |
| 3 | [Actor action] | |
| 4 | | [System response] |
| 5 | | Use case ends successfully |

---

### Alternative Flows

#### AF-1: [Alternative Flow Name]
**Branches from:** Step [X] of Main Flow
**Condition:** [When this alternative applies]

| Step | Actor | System |
|------|-------|--------|
| 1 | [Action] | |
| 2 | | [Response] |

**Returns to:** Step [X] of Main Flow / End

---

### Exception Flows

#### EF-1: [Exception Name]
**Occurs at:** Step [X] of Main Flow
**Condition:** [When this exception occurs]

| Step | Actor | System |
|------|-------|--------|
| 1 | | [System displays error message] |
| 2 | [Actor action] | |

**Result:** [How the use case ends]

---

### Business Rules

| Rule ID | Rule Description |
|---------|-----------------|
| BR-001 | [Business rule that applies to this use case] |
| BR-002 | [Another business rule] |

---

### Data Requirements

| Data Element | Type | Required | Validation |
|--------------|------|----------|------------|
| [Field name] | [Type] | Yes/No | [Validation rules] |

---

### UI Requirements
[Reference to wireframe or mockup, or brief description of UI needs]

---

### Non-Functional Requirements
| Type | Requirement |
|------|-------------|
| Performance | [e.g., Response time < 2 seconds] |
| Security | [e.g., Authentication required] |
| Usability | [e.g., Maximum 3 clicks to complete] |

---

### Assumptions
1. [Assumption 1]
2. [Assumption 2]

---

### Open Issues
| Issue ID | Description | Status |
|----------|-------------|--------|
| [ID] | [Description] | Open/Resolved |

---

### Related Artifacts
- **User Stories:** US-XXX, US-XXX
- **SRS Requirements:** FR-XXX, FR-XXX
- **Test Cases:** TC-XXX, TC-XXX
- **Wireframes:** [Link/Reference]

---

### Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial version |
