# UML Sequence Diagram
# ShopEase E-Commerce

## 1. User Registration Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Web UI
    participant API as Backend API
    participant DB as Database
    participant Email as Email Service
    
    User->>UI: Click "Register"
    UI->>UI: Display registration form
    User->>UI: Fill form (email, password, name)
    User->>UI: Click "Create Account"
    UI->>API: POST /api/auth/register
    API->>API: Validate input
    
    alt Invalid input
        API-->>UI: 400 Validation Error
        UI-->>User: Show error messages
    else Valid input
        API->>DB: Check email exists
        
        alt Email exists
            DB-->>API: Email found
            API-->>UI: 409 Conflict
            UI-->>User: "Email already exists"
        else Email available
            DB-->>API: Email not found
            API->>API: Hash password
            API->>DB: Insert user (status: pending)
            DB-->>API: User created
            API->>API: Generate verification token
            API->>Email: Send verification email
            Email-->>API: Email sent
            API-->>UI: 201 Created
            UI-->>User: "Check email to verify"
        end
    end
```

---

## 2. User Login Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Web UI
    participant API as Backend API
    participant DB as Database
    participant Cache as Redis Cache
    
    User->>UI: Enter credentials
    User->>UI: Click "Login"
    UI->>API: POST /api/auth/login
    API->>DB: Find user by email
    
    alt User not found
        DB-->>API: Not found
        API-->>UI: 401 Unauthorized
        UI-->>User: "Invalid email or password"
    else User found
        DB-->>API: User data
        API->>API: Verify password hash
        
        alt Password incorrect
            API->>DB: Increment failed attempts
            API-->>UI: 401 Unauthorized
            UI-->>User: "Invalid email or password"
        else Password correct
            API->>DB: Reset failed attempts
            API->>API: Generate JWT token
            API->>Cache: Store session
            API-->>UI: 200 OK + JWT token
            UI->>UI: Store token in localStorage
            UI-->>User: Redirect to home/dashboard
        end
    end
```

---

## 3. Add to Cart Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant UI as Web UI
    participant API as Backend API
    participant DB as Database
    participant Cache as Redis Cache
    
    Customer->>UI: Click "Add to Cart"
    UI->>API: POST /api/cart/items
    Note right of API: {productId, quantity, variantId}
    
    API->>DB: Get product details
    DB-->>API: Product data
    
    API->>DB: Check stock availability
    
    alt Out of stock
        DB-->>API: Stock = 0
        API-->>UI: 400 Out of Stock
        UI-->>Customer: "Item out of stock"
    else In stock
        DB-->>API: Stock available
        API->>Cache: Get cart for user
        
        alt Cart exists
            Cache-->>API: Cart data
            API->>API: Update cart item
        else No cart
            API->>API: Create new cart
        end
        
        API->>Cache: Save updated cart
        API->>DB: Persist cart
        API-->>UI: 200 OK + updated cart
        UI->>UI: Update cart icon count
        UI-->>Customer: "Added to cart" notification
    end
```

---

## 4. Checkout & Payment Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant UI as Web UI
    participant API as Backend API
    participant DB as Database
    participant Payment as Payment Gateway
    participant Inventory as Inventory Service
    participant Email as Email Service
    
    Customer->>UI: Click "Proceed to Checkout"
    UI->>API: GET /api/cart
    API->>DB: Get cart items
    API->>API: Validate stock
    API-->>UI: Cart data + validation status
    
    Customer->>UI: Enter shipping address
    Customer->>UI: Select shipping method
    UI->>API: POST /api/checkout/shipping
    API->>API: Calculate shipping cost
    API-->>UI: Shipping cost + total
    
    Customer->>UI: Enter payment details
    Customer->>UI: Click "Place Order"
    UI->>API: POST /api/orders
    
    API->>DB: Create order (status: pending)
    DB-->>API: Order created
    
    API->>Payment: Process payment
    Note right of Payment: {amount, cardToken}
    
    alt Payment failed
        Payment-->>API: Payment declined
        API->>DB: Update order (status: failed)
        API-->>UI: 402 Payment Failed
        UI-->>Customer: "Payment declined"
    else Payment successful
        Payment-->>API: Payment confirmed
        API->>DB: Update order (status: confirmed)
        
        par Update inventory
            API->>Inventory: Reduce stock
            Inventory-->>API: Stock updated
        and Clear cart
            API->>DB: Clear customer cart
        and Send email
            API->>Email: Send confirmation email
            Email-->>API: Email sent
        end
        
        API-->>UI: 201 Order Created
        UI-->>Customer: Display confirmation page
    end
```

---

## 5. Order Tracking Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant UI as Web UI
    participant API as Backend API
    participant DB as Database
    participant Shipping as Shipping API
    
    Customer->>UI: Navigate to "My Orders"
    UI->>API: GET /api/orders
    API->>DB: Get orders for user
    DB-->>API: Order list
    API-->>UI: Order list
    UI-->>Customer: Display orders
    
    Customer->>UI: Click on order
    UI->>API: GET /api/orders/{orderId}
    API->>DB: Get order details
    DB-->>API: Order details
    
    alt Has tracking number
        API->>Shipping: GET tracking status
        Shipping-->>API: Tracking events
        API-->>UI: Order + tracking data
        UI-->>Customer: Display order with tracking timeline
    else No tracking yet
        API-->>UI: Order details only
        UI-->>Customer: Display order (awaiting shipment)
    end
```

---

## 6. Admin Order Fulfillment Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant UI as Admin Panel
    participant API as Backend API
    participant DB as Database
    participant Shipping as Shipping API
    participant Email as Email Service
    
    Admin->>UI: View pending orders
    UI->>API: GET /api/admin/orders?status=pending
    API->>DB: Query orders
    DB-->>API: Pending orders
    API-->>UI: Order list
    UI-->>Admin: Display orders
    
    Admin->>UI: Click "Process Order"
    Admin->>UI: Click "Mark as Shipped"
    Admin->>UI: Enter tracking number
    UI->>API: PUT /api/admin/orders/{id}/ship
    Note right of API: {trackingNumber, carrier}
    
    API->>DB: Update order status
    API->>Shipping: Validate tracking number
    Shipping-->>API: Tracking validated
    API->>Email: Send shipping notification
    Email-->>API: Email sent
    API-->>UI: 200 OK
    UI-->>Admin: "Order marked as shipped"
```

---

## Sequence Diagram Legend

| Element | Description |
|---------|-------------|
| actor | Human participant |
| participant | System component |
| ->> | Synchronous message |
| -->> | Response message |
| alt/else | Alternative paths |
| par | Parallel execution |
| Note | Additional information |
| autonumber | Auto-number messages |
