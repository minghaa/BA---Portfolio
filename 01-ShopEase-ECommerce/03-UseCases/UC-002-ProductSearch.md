# Use Case: UC-002 - Product Search

## Basic Information

| Attribute | Value |
|-----------|-------|
| **Use Case ID** | UC-002 |
| **Use Case Name** | Product Search |
| **Version** | 1.0 |
| **Created Date** | 2026-01-16 |
| **Author** | BA Portfolio |
| **Priority** | High |
| **Status** | Approved |

---

## Description
This use case describes the process by which a user searches for products on the ShopEase platform using text queries and filters.

---

## Actors

| Actor | Type | Description |
|-------|------|-------------|
| Customer | Primary | Registered or guest user searching for products |
| Search Engine | System | Internal search service processing queries |

---

## Preconditions
1. User has access to the ShopEase website
2. Product catalog contains searchable products
3. Search service is operational

---

## Postconditions

### Success Postconditions
1. Relevant products are displayed to the user
2. Search query is logged for analytics
3. Filters and sorting are available for results

### Failure Postconditions
1. No results message displayed
2. Suggested alternatives offered

---

## Triggers
- User enters search query in search bar
- User clicks search icon/button
- User presses Enter in search field

---

## Main Flow (Basic Flow)

| Step | Actor | System |
|------|-------|--------|
| 1 | User clicks on search bar | |
| 2 | | System shows search input with placeholder text |
| 3 | User types search query (e.g., "wireless headphones") | |
| 4 | | System shows auto-complete suggestions as user types |
| 5 | User presses Enter or clicks search icon | |
| 6 | | System processes search query |
| 7 | | System retrieves matching products from database |
| 8 | | System displays search results page with: product grid, filter sidebar, sort options |
| 9 | | System shows result count (e.g., "45 results for 'wireless headphones'") |
| 10 | User browses results | |

---

## Alternative Flows

### AF-1: Search with Filters
**Branches from:** Step 10 of Main Flow
**Condition:** User wants to narrow down results

| Step | Actor | System |
|------|-------|--------|
| 1 | User selects filter options (e.g., price: $50-$100, brand: Sony) | |
| 2 | | System updates results in real-time without page reload |
| 3 | | System updates result count and displays active filters |
| 4 | User can remove filters by clicking "X" on filter tags | |

**Returns to:** Step 10 of Main Flow

### AF-2: Sort Results
**Branches from:** Step 10 of Main Flow
**Condition:** User wants to change result order

| Step | Actor | System |
|------|-------|--------|
| 1 | User clicks sort dropdown | |
| 2 | | System shows options: Relevance, Price (Low-High), Price (High-Low), Rating, Newest |
| 3 | User selects sort option | |
| 4 | | System reorders results accordingly |

**Returns to:** Step 10 of Main Flow

### AF-3: Category Search
**Branches from:** Step 1 of Main Flow
**Condition:** User uses category navigation instead of text search

| Step | Actor | System |
|------|-------|--------|
| 1 | User clicks on category in navigation menu | |
| 2 | | System displays all products in selected category |
| 3 | | System shows subcategory filters |

**Returns to:** Step 10 of Main Flow

### AF-4: Auto-Complete Selection
**Branches from:** Step 4 of Main Flow
**Condition:** User selects from auto-complete suggestions

| Step | Actor | System |
|------|-------|--------|
| 1 | User clicks on suggestion (e.g., "wireless headphones bluetooth") | |
| 2 | | System automatically performs search with selected term |

**Returns to:** Step 6 of Main Flow

---

## Exception Flows

### EF-1: No Results Found
**Occurs at:** Step 7 of Main Flow
**Condition:** No products match the search query

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays "No results found for '[query]'" |
| 2 | | System suggests: "Did you mean...?" with alternatives |
| 3 | | System shows popular products or categories |

**Result:** User can try different search or browse suggestions

### EF-2: Search Service Unavailable
**Occurs at:** Step 6 of Main Flow
**Condition:** Search service timeout or error

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays friendly error message |
| 2 | | System offers category browsing as alternative |
| 3 | | System logs error for technical team |

**Result:** User can browse by category

---

## Business Rules

| Rule ID | Rule Description |
|---------|-----------------|
| BR-010 | Minimum search query length: 2 characters |
| BR-011 | Auto-complete shows max 8 suggestions |
| BR-012 | Search results limited to active (in-stock and published) products |
| BR-013 | Search history saved for logged-in users (last 10 searches) |

---

## Data Requirements

| Data Element | Type | Required | Validation |
|--------------|------|----------|------------|
| Search Query | String | Yes | 2-100 characters |
| Category Filter | UUID[] | No | Valid category IDs |
| Price Min | Decimal | No | >= 0 |
| Price Max | Decimal | No | > Price Min |
| Brand Filter | String[] | No | Valid brand names |
| Rating Filter | Integer | No | 1-5 |
| Sort By | String | No | Enum: relevance, price_asc, price_desc, rating, newest |

---

## Search Result Item Display

Each product in results shows:
- Product thumbnail image
- Product name
- Price (sale price if applicable)
- Average rating (stars)
- Number of reviews
- "Add to Cart" button
- "Quick View" option

---

## Non-Functional Requirements

| Type | Requirement |
|------|-------------|
| Performance | Search results returned in < 1 second |
| Performance | Auto-complete suggestions in < 200ms |
| Usability | Results update without full page reload |
| Accessibility | Search accessible via keyboard |

---

## Related Artifacts
- **User Stories:** US-010, US-011
- **SRS Requirements:** FR-201 to FR-209
- **Test Cases:** TC-020 to TC-035
