# UML Use Case Diagram
# ShopEase E-Commerce

## System Overview Use Case Diagram

```mermaid
graph TB
    subgraph ShopEase["ShopEase E-Commerce System"]
        UC1[Register Account]
        UC2[Login]
        UC3[Browse Products]
        UC4[Search Products]
        UC5[View Product Details]
        UC6[Add to Cart]
        UC7[Manage Cart]
        UC8[Checkout]
        UC9[Make Payment]
        UC10[Track Order]
        UC11[Write Review]
        UC12[Manage Profile]
        
        UC20[Manage Products]
        UC21[Manage Orders]
        UC22[Manage Inventory]
        UC23[View Reports]
        UC24[Manage Promotions]
        UC25[Manage Users]
    end
    
    Guest((Guest))
    Customer((Customer))
    Admin((Admin))
    PaymentGW((Payment Gateway))
    ShippingAPI((Shipping API))
    
    Guest --> UC1
    Guest --> UC3
    Guest --> UC4
    Guest --> UC5
    Guest --> UC6
    
    Customer --> UC2
    Customer --> UC3
    Customer --> UC4
    Customer --> UC5
    Customer --> UC6
    Customer --> UC7
    Customer --> UC8
    Customer --> UC10
    Customer --> UC11
    Customer --> UC12
    
    UC8 --> UC9
    UC9 --> PaymentGW
    UC10 --> ShippingAPI
    
    Admin --> UC20
    Admin --> UC21
    Admin --> UC22
    Admin --> UC23
    Admin --> UC24
    Admin --> UC25
```

---

## Detailed Use Case Descriptions

### Customer Use Cases

| Use Case ID | Name | Actor | Description |
|-------------|------|-------|-------------|
| UC-001 | Register Account | Guest | Create new user account |
| UC-002 | Login | Guest/Customer | Authenticate and access account |
| UC-003 | Browse Products | Guest/Customer | View products by category |
| UC-004 | Search Products | Guest/Customer | Find products using keywords |
| UC-005 | View Product Details | Guest/Customer | See full product information |
| UC-006 | Add to Cart | Guest/Customer | Add product to shopping cart |
| UC-007 | Manage Cart | Guest/Customer | Edit cart items and quantities |
| UC-008 | Checkout | Customer | Complete purchase process |
| UC-009 | Make Payment | Customer | Process payment transaction |
| UC-010 | Track Order | Customer | View order status and shipping |
| UC-011 | Write Review | Customer | Submit product review and rating |
| UC-012 | Manage Profile | Customer | Update account information |

### Admin Use Cases

| Use Case ID | Name | Actor | Description |
|-------------|------|-------|-------------|
| UC-020 | Manage Products | Admin | CRUD operations on products |
| UC-021 | Manage Orders | Admin | View, update, fulfill orders |
| UC-022 | Manage Inventory | Admin | Track and update stock levels |
| UC-023 | View Reports | Admin | Access sales and analytics |
| UC-024 | Manage Promotions | Admin | Create and manage discounts |
| UC-025 | Manage Users | Admin | View and manage customers |

---

## Use Case Relationships

### Include Relationships

```mermaid
graph LR
    UC8[Checkout] -->|includes| UC9[Make Payment]
    UC8 -->|includes| UC7a[Validate Cart]
    UC8 -->|includes| UC7b[Calculate Shipping]
    UC9 -->|includes| UC9a[Validate Payment]
    UC20[Manage Products] -->|includes| UC20a[Upload Images]
    UC21[Manage Orders] -->|includes| UC21a[Update Status]
```

### Extend Relationships

```mermaid
graph LR
    UC2[Login] -.->|extends| UC2a[Social Login]
    UC2 -.->|extends| UC2b[Reset Password]
    UC8[Checkout] -.->|extends| UC8a[Apply Coupon]
    UC8 -.->|extends| UC8b[Guest Checkout]
    UC10[Track Order] -.->|extends| UC10a[Cancel Order]
```

---

## Actor Descriptions

| Actor | Type | Description | Goals |
|-------|------|-------------|-------|
| Guest | Primary | Unregistered website visitor | Browse products, register |
| Customer | Primary | Registered user with account | Purchase products, track orders |
| Admin | Primary | Store administrator | Manage platform, fulfill orders |
| Payment Gateway | Secondary | External payment processor | Process transactions |
| Shipping API | Secondary | Carrier integration | Calculate shipping, track delivery |
| Email Service | Secondary | Email delivery system | Send notifications |
