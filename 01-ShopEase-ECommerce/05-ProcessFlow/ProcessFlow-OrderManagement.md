# Process Flow - Order Management
# ShopEase E-Commerce

## Overview
This document describes the order management process flow from cart to delivery.

---

## 1. Customer Order Flow

```mermaid
flowchart TD
    A[Start: Customer has items in cart] --> B[Click Proceed to Checkout]
    B --> C{Logged in?}
    C -->|Yes| D[Load saved addresses]
    C -->|No| E{Guest checkout?}
    E -->|Yes| F[Enter email]
    E -->|No| G[Redirect to login]
    G --> C
    F --> H[Enter shipping address]
    D --> I{Use saved address?}
    I -->|Yes| J[Select address]
    I -->|No| H
    H --> J
    J --> K[Display shipping methods]
    K --> L[Select shipping method]
    L --> M[Calculate totals]
    M --> N{Apply coupon?}
    N -->|Yes| O[Enter coupon code]
    O --> P{Coupon valid?}
    P -->|Yes| M
    P -->|No| Q[Show error]
    Q --> N
    N -->|No| R[Display payment options]
    R --> S{Payment method?}
    S -->|Credit Card| T[Enter card details]
    S -->|PayPal| U[Redirect to PayPal]
    T --> V[Submit payment]
    U --> W[Complete PayPal flow]
    W --> V
    V --> X{Payment successful?}
    X -->|Yes| Y[Create order]
    X -->|No| Z[Show payment error]
    Z --> R
    Y --> AA[Generate order number]
    AA --> AB[Send confirmation email]
    AB --> AC[Display confirmation]
    AC --> AD[End: Order placed]
```

---

## 2. Order Fulfillment Flow (Admin)

```mermaid
flowchart TD
    A[Start: New order received] --> B[Order appears in admin dashboard]
    B --> C[Admin reviews order]
    C --> D{Stock available?}
    D -->|Yes| E[Update status: Processing]
    D -->|No| F[Contact customer]
    F --> G{Customer response}
    G -->|Cancel| H[Cancel order & refund]
    G -->|Wait| I[Backorder item]
    I --> J[Notify when available]
    J --> E
    E --> K[Pick & pack items]
    K --> L[Generate shipping label]
    L --> M[Update status: Shipped]
    M --> N[Enter tracking number]
    N --> O[Send shipping notification email]
    O --> P[Carrier picks up]
    P --> Q[In transit]
    Q --> R[Delivered]
    R --> S[Update status: Delivered]
    S --> T[Send delivery confirmation]
    T --> U[End: Order complete]
    H --> V[End: Order cancelled]
```

---

## 3. Return/Refund Flow

```mermaid
flowchart TD
    A[Start: Customer requests return] --> B[Submit return request]
    B --> C[Admin reviews request]
    C --> D{Eligible for return?}
    D -->|No| E[Reject with reason]
    E --> F[End: Return rejected]
    D -->|Yes| G[Approve return]
    G --> H[Send return label]
    H --> I[Customer ships item]
    I --> J[Item received at warehouse]
    J --> K[Inspect item condition]
    K --> L{Condition acceptable?}
    L -->|Yes| M[Process full refund]
    L -->|No| N[Process partial refund]
    M --> O[Update inventory]
    N --> O
    O --> P[Send refund confirmation]
    P --> Q[End: Return complete]
```

---

## 4. Payment Processing Flow

```mermaid
flowchart TD
    A[Start: Customer submits payment] --> B[Validate payment data]
    B --> C{Data valid?}
    C -->|No| D[Return validation error]
    D --> E[End: Payment failed]
    C -->|Yes| F[Create pending order]
    F --> G[Send to payment gateway]
    G --> H{Gateway response}
    H -->|Approved| I[Confirm order]
    H -->|Declined| J[Delete pending order]
    H -->|Timeout| K[Retry payment]
    K --> L{Retry count < 3?}
    L -->|Yes| G
    L -->|No| M[Mark for manual review]
    J --> N[Show decline reason]
    N --> E
    I --> O[Reduce inventory]
    O --> P[Trigger fulfillment]
    P --> Q[End: Payment successful]
    M --> R[End: Pending review]
```

---

## 5. Inventory Alert Flow

```mermaid
flowchart TD
    A[Start: Order placed] --> B[Reduce stock quantity]
    B --> C{Stock level check}
    C -->|Stock > Reorder Point| D[No action]
    C -->|Stock <= Reorder Point| E[Trigger low stock alert]
    C -->|Stock = 0| F[Mark product out of stock]
    E --> G[Send alert to admin]
    G --> H[Admin reviews]
    H --> I{Reorder?}
    I -->|Yes| J[Create purchase order]
    I -->|No| K[Acknowledge alert]
    J --> L[Supplier delivers]
    L --> M[Update inventory]
    F --> N[Hide Add to Cart button]
    N --> O[Show Notify Me option]
    M --> P[Reactivate product]
    P --> Q[Notify waiting customers]
    D --> R[End]
    K --> R
    Q --> R
```

---

## Decision Tables

### Shipping Method Selection

| Order Total | Destination | Available Methods |
|-------------|-------------|-------------------|
| < $50 | Domestic | Standard ($5.99), Express ($12.99) |
| >= $50 | Domestic | Free Standard, Express ($7.99) |
| < $100 | International | International Standard ($19.99), Express ($39.99) |
| >= $100 | International | International Standard ($9.99), Express ($29.99) |

### Return Eligibility

| Days Since Delivery | Item Condition | Action |
|---------------------|----------------|--------|
| <= 30 | Unopened | Full refund |
| <= 30 | Opened, undamaged | Full refund |
| <= 30 | Opened, damaged | Partial refund (70%) |
| 31-60 | Any | Store credit only |
| > 60 | Any | No return |
