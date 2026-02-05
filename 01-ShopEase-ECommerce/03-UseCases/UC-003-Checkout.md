# Use Case: UC-003 - Complete Checkout

## Basic Information

| Attribute | Value |
|-----------|-------|
| **Use Case ID** | UC-003 |
| **Use Case Name** | Complete Checkout |
| **Version** | 1.0 |
| **Created Date** | 2026-01-16 |
| **Author** | BA Portfolio |
| **Priority** | High |
| **Status** | Approved |

---

## Description
This use case describes the complete checkout process from cart to order confirmation, including shipping address, shipping method selection, and payment processing.

---

## Actors

| Actor | Type | Description |
|-------|------|-------------|
| Customer | Primary | Registered user or guest completing a purchase |
| Payment Gateway | System | External payment processor (Stripe/PayPal) |
| Shipping Service | System | Service calculating shipping costs |
| Email Service | System | Service sending order confirmation |

---

## Preconditions
1. Customer has at least one item in the shopping cart
2. All cart items are in stock
3. Payment gateway is operational
4. Customer has valid payment method

---

## Postconditions

### Success Postconditions
1. Order is created in the system with unique order number
2. Payment is successfully processed
3. Inventory is updated (stock reduced)
4. Order confirmation email is sent
5. Customer is redirected to order confirmation page

### Failure Postconditions
1. Order is not created
2. Payment is not charged
3. Inventory remains unchanged
4. Customer is informed of the failure reason

---

## Triggers
- Customer clicks "Proceed to Checkout" from cart page

---

## Main Flow (Basic Flow)

| Step | Actor | System |
|------|-------|--------|
| 1 | Customer clicks "Proceed to Checkout" | |
| 2 | | System validates cart (stock availability, prices) |
| 3 | | System displays Step 1: Shipping Address |
| 4 | Customer enters or selects shipping address | |
| 5 | Customer clicks "Continue to Shipping" | |
| 6 | | System validates address format |
| 7 | | System calculates available shipping methods |
| 8 | | System displays Step 2: Shipping Method |
| 9 | Customer selects shipping method | |
| 10 | Customer clicks "Continue to Payment" | |
| 11 | | System displays Step 3: Payment with order summary |
| 12 | Customer enters payment details (card number, expiry, CVV) | |
| 13 | Customer clicks "Place Order" | |
| 14 | | System creates pending order |
| 15 | | System sends payment request to payment gateway |
| 16 | | Payment gateway processes transaction |
| 17 | | System receives payment confirmation |
| 18 | | System updates order status to "Confirmed" |
| 19 | | System reduces inventory for ordered items |
| 20 | | System clears customer's cart |
| 21 | | System sends order confirmation email |
| 22 | | System displays Step 4: Order Confirmation |
| 23 | | System shows order number, summary, and expected delivery |

---

## Checkout Progress Visualization

```mermaid
stateDiagram-v2
    [*] --> Cart
    Cart --> Shipping_Address: Proceed to Checkout
    Shipping_Address --> Shipping_Method: Address Valid
    Shipping_Method --> Payment: Method Selected
    Payment --> Processing: Place Order
    Processing --> Confirmation: Payment Success
    Processing --> Payment: Payment Failed
    Confirmation --> [*]
```

---

## Alternative Flows

### AF-1: Guest Checkout
**Branches from:** Step 3 of Main Flow
**Condition:** Customer is not logged in

| Step | Actor | System |
|------|-------|--------|
| 1 | | System prompts: Login, Create Account, or Continue as Guest |
| 2 | Customer clicks "Continue as Guest" | |
| 3 | | System requires email for order communication |
| 4 | Customer enters email and continues | |

**Returns to:** Step 4 of Main Flow

### AF-2: Use Saved Address
**Branches from:** Step 4 of Main Flow
**Condition:** Registered customer has saved addresses

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays list of saved addresses |
| 2 | Customer selects address from list | |
| 3 | Customer clicks "Use this Address" | |

**Returns to:** Step 5 of Main Flow

### AF-3: Add New Address
**Branches from:** AF-2 Step 1
**Condition:** Customer wants to add a new address

| Step | Actor | System |
|------|-------|--------|
| 1 | Customer clicks "Add New Address" | |
| 2 | | System shows address form |
| 3 | Customer enters address details | |
| 4 | Customer checks "Save for future use" (optional) | |

**Returns to:** Step 5 of Main Flow

### AF-4: PayPal Payment
**Branches from:** Step 12 of Main Flow
**Condition:** Customer selects PayPal

| Step | Actor | System |
|------|-------|--------|
| 1 | Customer clicks "Pay with PayPal" | |
| 2 | | System redirects to PayPal |
| 3 | Customer logs in to PayPal and confirms | |
| 4 | | PayPal redirects back to ShopEase |
| 5 | | System receives PayPal confirmation |

**Returns to:** Step 18 of Main Flow

### AF-5: Apply Coupon Code
**Branches from:** Step 11 of Main Flow
**Condition:** Customer has a coupon code

| Step | Actor | System |
|------|-------|--------|
| 1 | Customer enters coupon code in promo field | |
| 2 | Customer clicks "Apply" | |
| 3 | | System validates coupon code |
| 4 | | System applies discount and updates totals |
| 5 | | System displays "Coupon applied: [discount]" |

**Returns to:** Step 12 of Main Flow

---

## Exception Flows

### EF-1: Item Out of Stock During Checkout
**Occurs at:** Step 2 of Main Flow
**Condition:** Cart item is no longer in stock

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays warning: "Some items are no longer available" |
| 2 | | System highlights out-of-stock items |
| 3 | | System offers: Remove item, or Notify when available |
| 4 | Customer removes item | |
| 5 | | System updates cart and totals |

**Result:** Customer can proceed if cart still has items

### EF-2: Payment Declined
**Occurs at:** Step 16 of Main Flow
**Condition:** Payment gateway declines the transaction

| Step | Actor | System |
|------|-------|--------|
| 1 | | System receives decline response |
| 2 | | System deletes pending order |
| 3 | | System displays: "Payment was declined. Please try another method." |
| 4 | | System shows specific reason if available (insufficient funds, card expired) |
| 5 | Customer tries different payment method | |

**Result:** Returns to Step 12

### EF-3: Payment Gateway Timeout
**Occurs at:** Step 16 of Main Flow
**Condition:** No response from payment gateway within 30 seconds

| Step | Actor | System |
|------|-------|--------|
| 1 | | System shows waiting indicator |
| 2 | | System retries payment request (max 2 retries) |
| 3 | | If still no response, system marks order as "Payment Pending" |
| 4 | | System displays: "Your order is being processed. Please do not refresh." |
| 5 | | System sends email when payment status is confirmed |

**Result:** Order created but pending payment verification

### EF-4: Invalid Coupon Code
**Occurs at:** AF-5 Step 3
**Condition:** Coupon code is invalid or expired

| Step | Actor | System |
|------|-------|--------|
| 1 | | System displays: "Invalid or expired coupon code" |
| 2 | Customer can retry or proceed without coupon | |

**Result:** Continue without discount

### EF-5: Address Validation Failed
**Occurs at:** Step 6 of Main Flow
**Condition:** Address is incomplete or invalid format

| Step | Actor | System |
|------|-------|--------|
| 1 | | System highlights invalid fields |
| 2 | | System shows specific validation messages |
| 3 | Customer corrects address | |

**Result:** Returns to Step 4

---

## Business Rules

| Rule ID | Rule Description |
|---------|-----------------|
| BR-020 | Minimum order value: $10 |
| BR-021 | Free shipping for orders over $50 |
| BR-022 | Guest checkout requires valid email |
| BR-023 | Payment must be completed within 30 minutes of cart validation |
| BR-024 | Only one coupon code per order |
| BR-025 | Stock is reserved for 15 minutes during checkout |

---

## Order Summary Section

| Element | Description |
|---------|-------------|
| Items | List with name, quantity, unit price, subtotal |
| Subtotal | Sum of all item totals |
| Shipping | Selected method cost |
| Discount | Coupon discount (if applied) |
| Tax | Calculated based on shipping address |
| **Total** | Final amount to be charged |

---

## Data Requirements

| Data Element | Type | Required | Validation |
|--------------|------|----------|------------|
| Shipping Address | Object | Yes | Valid address format |
| Shipping Method | String | Yes | Valid shipping option ID |
| Payment Method | String | Yes | Enum: credit_card, paypal |
| Card Number | String | Conditional | 16 digits, Luhn valid |
| Card Expiry | String | Conditional | MM/YY format, future date |
| CVV | String | Conditional | 3-4 digits |
| Billing Address | Object | Conditional | Same as shipping or new |
| Coupon Code | String | No | Alphanumeric, 5-15 chars |

---

## Non-Functional Requirements

| Type | Requirement |
|------|-------------|
| Performance | Checkout page loads in < 2 seconds |
| Performance | Payment processing < 5 seconds |
| Security | Payment data transmitted via HTTPS only |
| Security | CVV never stored |
| Security | PCI-DSS compliance |
| Reliability | Cart preserved if session expires |
| Usability | Progress indicator shown |
| Usability | Back button navigation supported |

---

## Related Artifacts
- **User Stories:** US-030 to US-040
- **SRS Requirements:** FR-501 to FR-512
- **Test Cases:** TC-100 to TC-130
- **BPMN:** [Order Process](../06-BPMN/BPMN-OrderProcess.md)
