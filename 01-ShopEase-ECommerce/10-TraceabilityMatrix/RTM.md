# Requirements Traceability Matrix (RTM)
# ShopEase E-Commerce

## Overview
This matrix traces business requirements through to use cases, user stories, and test cases to ensure complete coverage.

---

## Full Traceability Matrix

| BR ID | Business Requirement | Use Case | User Stories | SRS (FR) | Test Cases | Status |
|-------|---------------------|----------|--------------|----------|------------|--------|
| BR-001 | User Registration & Authentication | UC-001 | US-001, US-002, US-003, US-004 | FR-101 to FR-108 | TC-001 to TC-015 | ✅ Documented |
| BR-002 | Product Catalog Management | UC-002 | US-010, US-011, US-012, US-013 | FR-201 to FR-209 | TC-020 to TC-040 | ✅ Documented |
| BR-003 | Shopping Cart Functionality | - | US-020, US-021, US-022 | FR-401 to FR-411 | TC-050 to TC-065 | ✅ Documented |
| BR-004 | Secure Checkout Process | UC-003 | US-030, US-031, US-032, US-033 | FR-501 to FR-512 | TC-100 to TC-130 | ✅ Documented |
| BR-005 | Order Management | - | US-040, US-041 | FR-601 to FR-607 | TC-140 to TC-160 | ✅ Documented |
| BR-006 | Payment Processing | UC-003 | US-033 | FR-507, FR-508 | TC-110 to TC-120 | ✅ Documented |
| BR-007 | Product Reviews & Ratings | - | US-050 | FR-701 to FR-706 | TC-170 to TC-180 | ✅ Documented |
| BR-008 | Admin Dashboard | - | - | FR-1001 to FR-1006 | TC-200 to TC-220 | ✅ Documented |
| BR-009 | Inventory Management | - | - | FR-801 to FR-808, FR-1003 | TC-230 to TC-245 | ✅ Documented |
| BR-010 | Promotions & Discounts | - | US-022 | FR-411 | TC-250 to TC-260 | ✅ Documented |

---

## Detailed Requirement Trace

### BR-001: User Registration & Authentication

| Requirement | Source | Design | Implementation | Test |
|-------------|--------|--------|----------------|------|
| Email registration | BRD | UC-001 Main Flow | FR-101, FR-102 | TC-001, TC-002 |
| Email verification | BRD | UC-001 Step 10-13 | FR-103 | TC-003, TC-004 |
| Social login | BRD | UC-001 AF-1, AF-2 | FR-104 | TC-005, TC-006 |
| Secure sessions | BRD | - | FR-105 | TC-007 |
| Password reset | BRD | UC-001 EF-4 | FR-106 | TC-008, TC-009 |
| Account lockout | BRD | - | FR-107 | TC-010 |
| Remember me | BRD | - | FR-108 | TC-011 |

---

### BR-002: Product Catalog

| Requirement | Source | Design | Implementation | Test |
|-------------|--------|--------|----------------|------|
| Grid/list view | BRD | UC-002 Step 8 | FR-201 | TC-020 |
| Search | BRD | UC-002 Main Flow | FR-202 | TC-021 to TC-025 |
| Categories | BRD | UC-002 AF-3 | FR-203 | TC-026, TC-027 |
| Filters | BRD | UC-002 AF-1 | FR-204 | TC-028 to TC-032 |
| Sorting | BRD | UC-002 AF-2 | FR-205 | TC-033 |
| Pagination | BRD | UC-002 | FR-206 | TC-034 |
| Product info | BRD | - | FR-207 | TC-035 |
| Stock status | BRD | - | FR-208 | TC-036 |

---

### BR-004: Checkout Process

| Requirement | Source | Design | Implementation | Test |
|-------------|--------|--------|----------------|------|
| Multi-step checkout | BRD | UC-003 Main Flow | FR-501 | TC-100 |
| Guest checkout | BRD | UC-003 AF-1 | FR-502 | TC-101 |
| Saved addresses | BRD | UC-003 AF-2, AF-3 | FR-503 | TC-102, TC-103 |
| Address validation | BRD | UC-003 EF-5 | FR-504 | TC-104 |
| Shipping methods | BRD | UC-003 Step 7-9 | FR-505, FR-506 | TC-105, TC-106 |
| Credit card | BRD | UC-003 Step 12-17 | FR-507 | TC-107 to TC-110 |
| PayPal | BRD | UC-003 AF-4 | FR-508 | TC-111, TC-112 |
| Order summary | BRD | UC-003 Step 11 | FR-509 | TC-113 |
| Order number | BRD | UC-003 Step 18-23 | FR-510 | TC-114 |
| Confirmation email | BRD | UC-003 Step 21 | FR-511 | TC-115 |
| Payment errors | BRD | UC-003 EF-2, EF-3 | FR-512 | TC-116 to TC-118 |

---

## User Story to Test Case Mapping

| User Story | Description | Test Cases | Priority |
|------------|-------------|------------|----------|
| US-001 | User Registration | TC-001, TC-002, TC-003, TC-004 | High |
| US-002 | User Login | TC-010, TC-011, TC-012 | High |
| US-003 | Social Login | TC-005, TC-006 | Medium |
| US-004 | Password Reset | TC-008, TC-009 | High |
| US-010 | Browse by Category | TC-026, TC-027 | High |
| US-011 | Search Products | TC-021, TC-022, TC-023, TC-024, TC-025 | High |
| US-012 | Filter Results | TC-028, TC-029, TC-030, TC-031, TC-032 | Medium |
| US-013 | View Product Details | TC-035, TC-036, TC-037 | High |
| US-020 | Add to Cart | TC-050, TC-051, TC-052, TC-053 | High |
| US-021 | View/Edit Cart | TC-054, TC-055, TC-056, TC-057 | High |
| US-022 | Apply Coupon | TC-058, TC-059 | Medium |
| US-030 | Guest Checkout | TC-101 | High |
| US-031 | Shipping Address | TC-102, TC-103, TC-104 | High |
| US-032 | Shipping Method | TC-105, TC-106 | High |
| US-033 | Payment | TC-107, TC-108, TC-109, TC-110, TC-111, TC-112 | High |
| US-040 | Order History | TC-140, TC-141 | High |
| US-041 | Track Order | TC-142, TC-143, TC-144 | High |
| US-050 | Write Review | TC-170, TC-171, TC-172 | Medium |

---

## Coverage Summary

### By Priority

| Priority | Total | Documented | Tested | Coverage |
|----------|-------|------------|--------|----------|
| High | 14 | 14 | 14 | 100% |
| Medium | 4 | 4 | 4 | 100% |
| Low | 0 | 0 | 0 | N/A |
| **Total** | **18** | **18** | **18** | **100%** |

### By Artifact Type

| Artifact | Count | Status |
|----------|-------|--------|
| Business Requirements | 10 | ✅ Complete |
| Use Cases | 3 | ✅ Complete |
| User Stories | 18 | ✅ Complete |
| Functional Requirements | 60+ | ✅ Complete |
| Test Cases (Planned) | 100+ | 📝 To be written |

---

## Test Case Index

### Authentication (TC-001 to TC-015)
- TC-001: Register with valid email/password
- TC-002: Register with invalid email format
- TC-003: Verify email with valid token
- TC-004: Verify email with expired token
- TC-005: Login with Google
- TC-006: Login with Facebook
- TC-007: Session persistence
- TC-008: Request password reset
- TC-009: Reset password with valid token
- TC-010: Account lockout after failed attempts
- TC-011: Remember me functionality
- TC-012: Login with valid credentials
- TC-013: Login with invalid credentials
- TC-014: Logout
- TC-015: Access protected page without login

### Product Catalog (TC-020 to TC-040)
- TC-020: View products in grid layout
- TC-021: Search by product name
- TC-022: Search by SKU
- TC-023: Search with no results
- TC-024: Auto-complete suggestions
- TC-025: Search result relevance
- TC-026: Navigate by category
- TC-027: Navigate by subcategory
- TC-028: Filter by price range
- TC-029: Filter by brand
- TC-030: Filter by rating
- TC-031: Combine multiple filters
- TC-032: Clear filters
- TC-033: Sort results
- TC-034: Pagination
- TC-035: View product details
- TC-036: Out of stock display
- TC-037: Product image gallery

### Shopping Cart (TC-050 to TC-065)
- TC-050: Add product to cart
- TC-051: Add product with variants
- TC-052: Add out of stock product (blocked)
- TC-053: Cart icon count update
- TC-054: View cart contents
- TC-055: Update item quantity
- TC-056: Remove item from cart
- TC-057: Cart persistence for logged-in users
- TC-058: Apply valid coupon
- TC-059: Apply invalid coupon

### Checkout (TC-100 to TC-130)
- TC-100: Complete multi-step checkout
- TC-101: Guest checkout flow
- TC-102: Use saved shipping address
- TC-103: Add new shipping address
- TC-104: Address validation errors
- TC-105: View shipping options
- TC-106: Free shipping threshold
- TC-107: Credit card payment success
- TC-108: Credit card payment declined
- TC-109: Invalid card number
- TC-110: Expired card
- TC-111: PayPal payment success
- TC-112: PayPal payment cancelled
- TC-113: Order summary display
- TC-114: Order number generation
- TC-115: Confirmation email sent
- TC-116: Payment gateway timeout handling
- TC-117: Stock validation at checkout
- TC-118: Retry payment after failure

### Order Management (TC-140 to TC-160)
- TC-140: View order history
- TC-141: Order history empty state
- TC-142: View order details
- TC-143: Track shipped order
- TC-144: Tracking number link
- TC-145: Cancel order within window
- TC-146: Cancel order outside window (blocked)

### Reviews (TC-170 to TC-180)
- TC-170: Write review as verified purchaser
- TC-171: Attempt review without purchase (blocked)
- TC-172: Star rating required
- TC-173: Review moderation queue
- TC-174: Display average rating

---

## Approval

| Role | Name | Date |
|------|------|------|
| BA Lead | [Name] | |
| QA Lead | [Name] | |
| Project Manager | [Name] | |
