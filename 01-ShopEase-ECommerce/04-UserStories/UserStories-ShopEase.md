# User Stories - ShopEase E-Commerce

## Overview

This document contains user stories for the ShopEase E-Commerce platform, organized by Epic. Each story follows the standard format with acceptance criteria in Given-When-Then format.

---

## Epic 1: User Management

### US-001: User Registration

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-001 |
| **Epic** | User Management |
| **Priority** | High |
| **Story Points** | 5 |

**As a** new visitor,  
**I want** to create an account with my email and password,  
**So that** I can save my preferences and track my orders.

#### Acceptance Criteria

**AC-1: Successful Registration**
```gherkin
Given I am on the registration page
And I have not registered before
When I enter a valid email "john@example.com"
And I enter a password meeting requirements "Password123"
And I confirm the password
And I enter my first name and last name
And I click "Create Account"
Then my account should be created
And I should see a success message
And I should receive a verification email
```

**AC-2: Duplicate Email Rejection**
```gherkin
Given I am on the registration page
When I enter an email that is already registered
And I click "Create Account"
Then I should see error "An account with this email already exists"
And the account should not be created
```

**AC-3: Password Validation**
```gherkin
Given I am on the registration page
When I enter a password "weak"
Then I should see error "Password must be at least 8 characters with 1 uppercase and 1 number"
```

---

### US-002: User Login

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-002 |
| **Epic** | User Management |
| **Priority** | High |
| **Story Points** | 3 |

**As a** registered user,  
**I want** to log in with my email and password,  
**So that** I can access my account and previous orders.

#### Acceptance Criteria

**AC-1: Successful Login**
```gherkin
Given I am on the login page
And I have a verified account
When I enter valid credentials
And I click "Sign In"
Then I should be logged in
And I should be redirected to my previous page or home
And I should see my name in the header
```

**AC-2: Invalid Credentials**
```gherkin
Given I am on the login page
When I enter incorrect email or password
And I click "Sign In"
Then I should see error "Invalid email or password"
And I should remain on the login page
```

**AC-3: Account Lockout**
```gherkin
Given I am on the login page
When I enter incorrect password 5 times
Then my account should be locked for 30 minutes
And I should see "Account locked. Try again in 30 minutes."
```

---

### US-003: Social Login

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-003 |
| **Epic** | User Management |
| **Priority** | Medium |
| **Story Points** | 5 |

**As a** visitor,  
**I want** to sign up or log in using my Google or Facebook account,  
**So that** I can access the platform without creating a new password.

#### Acceptance Criteria

**AC-1: Google Login**
```gherkin
Given I am on the login page
When I click "Continue with Google"
And I authorize ShopEase on Google
Then I should be logged in automatically
And my account should be created if new
And no email verification is required
```

---

### US-004: Password Reset

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-004 |
| **Epic** | User Management |
| **Priority** | High |
| **Story Points** | 3 |

**As a** user who forgot my password,  
**I want** to reset my password via email,  
**So that** I can regain access to my account.

#### Acceptance Criteria

**AC-1: Request Reset**
```gherkin
Given I am on the login page
When I click "Forgot Password"
And I enter my registered email
And I click "Send Reset Link"
Then I should receive a password reset email
And I should see "Reset link sent to your email"
```

**AC-2: Reset Password**
```gherkin
Given I have received a password reset email
When I click the reset link within 1 hour
And I enter a new valid password
And I confirm the new password
And I click "Reset Password"
Then my password should be updated
And I should be redirected to login page
```

---

## Epic 2: Product Catalog

### US-010: Browse Products by Category

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-010 |
| **Epic** | Product Catalog |
| **Priority** | High |
| **Story Points** | 5 |

**As a** customer,  
**I want** to browse products by category,  
**So that** I can find products I'm interested in.

#### Acceptance Criteria

**AC-1: View Categories**
```gherkin
Given I am on the home page
When I hover over the main navigation
Then I should see all product categories
And I should see subcategories for each main category
```

**AC-2: Browse Category**
```gherkin
Given I am on the home page
When I click on category "Electronics"
Then I should see all products in that category
And I should see breadcrumb navigation
And I should see filter options relevant to electronics
```

---

### US-011: Search Products

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-011 |
| **Epic** | Product Catalog |
| **Priority** | High |
| **Story Points** | 8 |

**As a** customer,  
**I want** to search for products by keyword,  
**So that** I can quickly find what I'm looking for.

#### Acceptance Criteria

**AC-1: Basic Search**
```gherkin
Given I am on any page with the search bar
When I type "wireless headphones" in the search field
And I press Enter
Then I should see search results for "wireless headphones"
And I should see the number of results
And results should be relevant to my query
```

**AC-2: Auto-Complete**
```gherkin
Given I am typing in the search field
When I type "wire"
Then I should see auto-complete suggestions
And suggestions should update as I type
```

**AC-3: No Results**
```gherkin
Given I am searching for products
When my search returns no results
Then I should see "No results found for '[query]'"
And I should see suggested alternatives
```

---

### US-012: Filter Search Results

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-012 |
| **Epic** | Product Catalog |
| **Priority** | Medium |
| **Story Points** | 5 |

**As a** customer,  
**I want** to filter products by price, brand, and rating,  
**So that** I can narrow down my choices.

#### Acceptance Criteria

**AC-1: Price Filter**
```gherkin
Given I am viewing search results
When I set price range from $50 to $100
Then results should update to show only products in that range
And the filter should be shown as an active tag
```

**AC-2: Multiple Filters**
```gherkin
Given I am viewing search results
When I apply multiple filters (price, brand, rating)
Then results should match ALL filter criteria
And I should be able to remove individual filters
```

---

### US-013: View Product Details

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-013 |
| **Epic** | Product Catalog |
| **Priority** | High |
| **Story Points** | 5 |

**As a** customer,  
**I want** to view detailed product information,  
**So that** I can make an informed purchase decision.

#### Acceptance Criteria

**AC-1: View Details**
```gherkin
Given I am viewing product listings
When I click on a product
Then I should see the product detail page
And I should see: images, name, price, description, specifications
And I should see average rating and number of reviews
And I should see stock availability
```

**AC-2: Image Gallery**
```gherkin
Given I am on a product detail page
When I click on a product image
Then I should see a larger version
And I should be able to navigate between images
```

---

## Epic 3: Shopping Cart

### US-020: Add to Cart

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-020 |
| **Epic** | Shopping Cart |
| **Priority** | High |
| **Story Points** | 5 |

**As a** customer,  
**I want** to add products to my shopping cart,  
**So that** I can purchase them later.

#### Acceptance Criteria

**AC-1: Add Product**
```gherkin
Given I am on a product detail page
And the product is in stock
When I select quantity and click "Add to Cart"
Then the product should be added to my cart
And I should see a confirmation message
And the cart icon should update with the new count
```

**AC-2: Select Variants**
```gherkin
Given I am viewing a product with variants (size, color)
When I try to add to cart without selecting variants
Then I should see a prompt to select required options
```

**AC-3: Out of Stock**
```gherkin
Given I am viewing an out-of-stock product
Then the "Add to Cart" button should be disabled
And I should see "Out of Stock" message
And I should see option "Notify When Available"
```

---

### US-021: View and Edit Cart

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-021 |
| **Epic** | Shopping Cart |
| **Priority** | High |
| **Story Points** | 5 |

**As a** customer,  
**I want** to view and edit my shopping cart,  
**So that** I can review items before checkout.

#### Acceptance Criteria

**AC-1: View Cart**
```gherkin
Given I have items in my cart
When I click on the cart icon
Then I should see all cart items with: image, name, price, quantity
And I should see subtotal for each item
And I should see cart total
```

**AC-2: Update Quantity**
```gherkin
Given I am viewing my cart
When I change the quantity of an item
Then the item subtotal should update immediately
And the cart total should update
```

**AC-3: Remove Item**
```gherkin
Given I am viewing my cart
When I click "Remove" on an item
Then the item should be removed from cart
And the cart total should update
```

---

### US-022: Apply Coupon Code

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-022 |
| **Epic** | Shopping Cart |
| **Priority** | Medium |
| **Story Points** | 3 |

**As a** customer,  
**I want** to apply a coupon code to my order,  
**So that** I can receive a discount.

#### Acceptance Criteria

**AC-1: Valid Coupon**
```gherkin
Given I am viewing my cart
And I have a valid coupon code "SAVE10"
When I enter the code and click "Apply"
Then the discount should be applied
And I should see the discount amount
And the total should be updated
```

**AC-2: Invalid Coupon**
```gherkin
Given I am viewing my cart
When I enter an invalid or expired coupon
Then I should see error "Invalid or expired coupon code"
And no discount should be applied
```

---

## Epic 4: Checkout

### US-030: Guest Checkout

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-030 |
| **Epic** | Checkout |
| **Priority** | High |
| **Story Points** | 5 |

**As a** guest customer,  
**I want** to complete checkout without creating an account,  
**So that** I can make a quick purchase.

#### Acceptance Criteria

**AC-1: Guest Checkout Option**
```gherkin
Given I am not logged in
And I have items in my cart
When I click "Proceed to Checkout"
Then I should see options: Login, Create Account, Continue as Guest
When I click "Continue as Guest"
Then I should be asked for my email
And I should proceed to shipping address
```

---

### US-031: Enter Shipping Address

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-031 |
| **Epic** | Checkout |
| **Priority** | High |
| **Story Points** | 3 |

**As a** customer,  
**I want** to enter my shipping address,  
**So that** my order can be delivered to me.

#### Acceptance Criteria

**AC-1: Enter Address**
```gherkin
Given I am on the checkout shipping step
When I enter all required address fields
And I click "Continue"
Then my address should be validated
And I should proceed to shipping method selection
```

**AC-2: Save Address**
```gherkin
Given I am a logged-in customer
And I am entering a new shipping address
When I check "Save this address"
Then the address should be saved to my account
```

---

### US-032: Select Shipping Method

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-032 |
| **Epic** | Checkout |
| **Priority** | High |
| **Story Points** | 3 |

**As a** customer,  
**I want** to choose my shipping method,  
**So that** I can balance cost and delivery speed.

#### Acceptance Criteria

**AC-1: View Options**
```gherkin
Given I have entered my shipping address
When I reach the shipping method step
Then I should see available shipping options
And each option should show: name, estimated delivery, cost
```

**AC-2: Free Shipping**
```gherkin
Given my order total is over $50
When I view shipping options
Then I should see "Free Standard Shipping" as an option
```

---

### US-033: Complete Payment

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-033 |
| **Epic** | Checkout |
| **Priority** | High |
| **Story Points** | 8 |

**As a** customer,  
**I want** to pay for my order securely,  
**So that** I can complete my purchase.

#### Acceptance Criteria

**AC-1: Credit Card Payment**
```gherkin
Given I am on the payment step
When I enter valid credit card details
And I click "Place Order"
Then my payment should be processed
And I should see order confirmation
And I should receive confirmation email
```

**AC-2: PayPal Payment**
```gherkin
Given I am on the payment step
When I click "Pay with PayPal"
Then I should be redirected to PayPal
When I complete PayPal payment
Then I should return to ShopEase confirmation page
```

**AC-3: Payment Declined**
```gherkin
Given I am on the payment step
When my payment is declined
Then I should see a clear error message
And I should be able to try another payment method
And my cart should remain intact
```

---

## Epic 5: Order Management

### US-040: View Order History

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-040 |
| **Epic** | Order Management |
| **Priority** | High |
| **Story Points** | 3 |

**As a** registered customer,  
**I want** to view my order history,  
**So that** I can track my past purchases.

#### Acceptance Criteria

**AC-1: View Orders**
```gherkin
Given I am logged in
When I go to "My Orders"
Then I should see a list of all my orders
And each order should show: order number, date, status, total
And orders should be sorted by date (newest first)
```

---

### US-041: Track Order

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-041 |
| **Epic** | Order Management |
| **Priority** | High |
| **Story Points** | 3 |

**As a** customer,  
**I want** to track my order status,  
**So that** I know when to expect delivery.

#### Acceptance Criteria

**AC-1: View Status**
```gherkin
Given I have a placed order
When I view the order details
Then I should see the current status
And I should see order timeline (Placed → Processing → Shipped → Delivered)
```

**AC-2: Tracking Number**
```gherkin
Given my order has shipped
When I view the order details
Then I should see the tracking number
And I should be able to click to track on carrier website
```

---

## Epic 6: Product Reviews

### US-050: Write Product Review

| Attribute | Value |
|-----------|-------|
| **Story ID** | US-050 |
| **Epic** | Product Reviews |
| **Priority** | Medium |
| **Story Points** | 3 |

**As a** customer who purchased a product,  
**I want** to write a review,  
**So that** I can share my experience with others.

#### Acceptance Criteria

**AC-1: Write Review**
```gherkin
Given I have purchased a product
When I go to the product page
And I click "Write a Review"
Then I should see a review form
And I should be able to select star rating (1-5)
And I should be able to write text review
```

**AC-2: Verified Purchase**
```gherkin
Given I have NOT purchased a product
When I try to write a review
Then I should see "Only verified purchasers can review"
```

---

## Summary Table

| Epic | Story ID | Title | Priority | Points |
|------|----------|-------|----------|--------|
| User Management | US-001 | User Registration | High | 5 |
| User Management | US-002 | User Login | High | 3 |
| User Management | US-003 | Social Login | Medium | 5 |
| User Management | US-004 | Password Reset | High | 3 |
| Product Catalog | US-010 | Browse by Category | High | 5 |
| Product Catalog | US-011 | Search Products | High | 8 |
| Product Catalog | US-012 | Filter Results | Medium | 5 |
| Product Catalog | US-013 | View Product Details | High | 5 |
| Shopping Cart | US-020 | Add to Cart | High | 5 |
| Shopping Cart | US-021 | View/Edit Cart | High | 5 |
| Shopping Cart | US-022 | Apply Coupon | Medium | 3 |
| Checkout | US-030 | Guest Checkout | High | 5 |
| Checkout | US-031 | Shipping Address | High | 3 |
| Checkout | US-032 | Shipping Method | High | 3 |
| Checkout | US-033 | Payment | High | 8 |
| Order Management | US-040 | Order History | High | 3 |
| Order Management | US-041 | Track Order | High | 3 |
| Product Reviews | US-050 | Write Review | Medium | 3 |

**Total Story Points:** 80
