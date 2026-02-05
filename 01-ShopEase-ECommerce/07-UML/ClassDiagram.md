# UML Class Diagram
# ShopEase E-Commerce

## Domain Model Overview

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +String passwordHash
        +String firstName
        +String lastName
        +String phone
        +UserRole role
        +UserStatus status
        +DateTime createdAt
        +DateTime updatedAt
        +register()
        +login()
        +logout()
        +updateProfile()
        +resetPassword()
    }
    
    class Address {
        +UUID id
        +UUID userId
        +String street
        +String city
        +String state
        +String postalCode
        +String country
        +Boolean isDefault
        +validate()
    }
    
    class Product {
        +UUID id
        +String sku
        +String name
        +String description
        +Decimal price
        +Decimal salePrice
        +Integer stockQuantity
        +UUID categoryId
        +Boolean isActive
        +DateTime createdAt
        +getPrice()
        +isInStock()
        +reduceStock()
        +increaseStock()
    }
    
    class Category {
        +UUID id
        +String name
        +String slug
        +UUID parentId
        +Integer sortOrder
        +getProducts()
        +getSubcategories()
    }
    
    class ProductImage {
        +UUID id
        +UUID productId
        +String url
        +Integer sortOrder
        +Boolean isPrimary
    }
    
    class ProductVariant {
        +UUID id
        +UUID productId
        +String variantType
        +String value
        +Decimal priceAdjustment
        +Integer stockQuantity
    }
    
    class Cart {
        +UUID id
        +UUID userId
        +DateTime createdAt
        +DateTime updatedAt
        +addItem()
        +removeItem()
        +updateQuantity()
        +getTotal()
        +clear()
    }
    
    class CartItem {
        +UUID id
        +UUID cartId
        +UUID productId
        +UUID variantId
        +Integer quantity
        +getSubtotal()
    }
    
    class Order {
        +UUID id
        +String orderNumber
        +UUID userId
        +UUID shippingAddressId
        +OrderStatus status
        +Decimal subtotal
        +Decimal shippingCost
        +Decimal tax
        +Decimal discount
        +Decimal total
        +String trackingNumber
        +DateTime createdAt
        +calculateTotal()
        +updateStatus()
        +cancel()
    }
    
    class OrderItem {
        +UUID id
        +UUID orderId
        +UUID productId
        +String productName
        +Decimal unitPrice
        +Integer quantity
        +Decimal subtotal
    }
    
    class Payment {
        +UUID id
        +UUID orderId
        +PaymentMethod method
        +PaymentStatus status
        +Decimal amount
        +String transactionId
        +DateTime processedAt
        +process()
        +refund()
    }
    
    class Review {
        +UUID id
        +UUID productId
        +UUID userId
        +Integer rating
        +String content
        +DateTime createdAt
        +Boolean isApproved
        +approve()
        +reject()
    }
    
    class Coupon {
        +UUID id
        +String code
        +DiscountType type
        +Decimal value
        +Decimal minOrderValue
        +DateTime startDate
        +DateTime endDate
        +Integer usageLimit
        +Integer usedCount
        +isValid()
        +apply()
    }
    
    class Wishlist {
        +UUID id
        +UUID userId
        +addProduct()
        +removeProduct()
    }
    
    class WishlistItem {
        +UUID id
        +UUID wishlistId
        +UUID productId
        +DateTime addedAt
    }

    User "1" --> "*" Address : has
    User "1" --> "0..1" Cart : has
    User "1" --> "*" Order : places
    User "1" --> "*" Review : writes
    User "1" --> "0..1" Wishlist : has
    
    Category "0..1" --> "*" Category : parent
    Category "1" --> "*" Product : contains
    
    Product "1" --> "*" ProductImage : has
    Product "1" --> "*" ProductVariant : has
    Product "1" --> "*" Review : has
    Product "1" --> "*" OrderItem : in
    
    Cart "1" --> "*" CartItem : contains
    CartItem "*" --> "1" Product : references
    CartItem "*" --> "0..1" ProductVariant : references
    
    Order "1" --> "*" OrderItem : contains
    Order "1" --> "1" Address : ships to
    Order "1" --> "1" Payment : has
    Order "*" --> "0..1" Coupon : uses
    
    Wishlist "1" --> "*" WishlistItem : contains
    WishlistItem "*" --> "1" Product : references
```

---

## Enumerations

```mermaid
classDiagram
    class UserRole {
        <<enumeration>>
        CUSTOMER
        ADMIN
        SUPER_ADMIN
    }
    
    class UserStatus {
        <<enumeration>>
        PENDING
        ACTIVE
        SUSPENDED
        DELETED
    }
    
    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        PROCESSING
        SHIPPED
        DELIVERED
        CANCELLED
        REFUNDED
    }
    
    class PaymentMethod {
        <<enumeration>>
        CREDIT_CARD
        DEBIT_CARD
        PAYPAL
        APPLE_PAY
        GOOGLE_PAY
    }
    
    class PaymentStatus {
        <<enumeration>>
        PENDING
        PROCESSING
        COMPLETED
        FAILED
        REFUNDED
    }
    
    class DiscountType {
        <<enumeration>>
        PERCENTAGE
        FIXED_AMOUNT
        FREE_SHIPPING
    }
```

---

## Service Classes

```mermaid
classDiagram
    class UserService {
        +register(userData)
        +authenticate(credentials)
        +verifyEmail(token)
        +resetPassword(email)
        +updateProfile(userId, data)
    }
    
    class ProductService {
        +getProducts(filters, pagination)
        +getProductById(id)
        +searchProducts(query)
        +createProduct(data)
        +updateProduct(id, data)
        +deleteProduct(id)
    }
    
    class CartService {
        +getCart(userId)
        +addToCart(userId, item)
        +updateCartItem(userId, itemId, quantity)
        +removeFromCart(userId, itemId)
        +clearCart(userId)
        +mergeGuestCart(guestId, userId)
    }
    
    class OrderService {
        +createOrder(userId, cartId, shippingData)
        +getOrders(userId)
        +getOrderById(id)
        +updateOrderStatus(id, status)
        +cancelOrder(id)
        +processRefund(id)
    }
    
    class PaymentService {
        +processPayment(orderId, paymentData)
        +verifyPayment(transactionId)
        +refundPayment(paymentId, amount)
    }
    
    class InventoryService {
        +checkStock(productId, quantity)
        +reserveStock(productId, quantity)
        +releaseStock(productId, quantity)
        +updateStock(productId, quantity)
    }
    
    class NotificationService {
        +sendEmail(to, template, data)
        +sendOrderConfirmation(order)
        +sendShippingNotification(order)
        +sendPasswordReset(user, token)
    }

    OrderService --> PaymentService : uses
    OrderService --> InventoryService : uses
    OrderService --> NotificationService : uses
    OrderService --> CartService : uses
```

---

## Repository Pattern

```mermaid
classDiagram
    class Repository~T~ {
        <<interface>>
        +findById(id) T
        +findAll() List~T~
        +save(entity) T
        +update(entity) T
        +delete(id) void
    }
    
    class UserRepository {
        +findByEmail(email) User
        +findByVerificationToken(token) User
    }
    
    class ProductRepository {
        +findBySku(sku) Product
        +findByCategory(categoryId) List~Product~
        +search(query) List~Product~
    }
    
    class OrderRepository {
        +findByUser(userId) List~Order~
        +findByStatus(status) List~Order~
        +findByOrderNumber(number) Order
    }
    
    Repository~T~ <|-- UserRepository
    Repository~T~ <|-- ProductRepository
    Repository~T~ <|-- OrderRepository
```

---

## Class Relationships Summary

| Relationship | From | To | Cardinality | Description |
|--------------|------|-----|-------------|-------------|
| Association | User | Address | 1 to many | User has multiple addresses |
| Association | User | Order | 1 to many | User places multiple orders |
| Composition | Order | OrderItem | 1 to many | Order contains items |
| Composition | Cart | CartItem | 1 to many | Cart contains items |
| Aggregation | Category | Product | 1 to many | Category groups products |
| Dependency | OrderService | PaymentService | - | OrderService uses PaymentService |
