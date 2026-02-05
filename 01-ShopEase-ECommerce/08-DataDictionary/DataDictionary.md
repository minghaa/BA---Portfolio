# Data Dictionary
# ShopEase E-Commerce

## Overview
This document defines all data entities, attributes, and validation rules for the ShopEase platform.

---

## 1. Users Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| email | VARCHAR | 255 | Yes | - | User email address | Valid email format, unique |
| password_hash | VARCHAR | 255 | Yes | - | Bcrypt hashed password | Min 60 chars (bcrypt output) |
| first_name | VARCHAR | 50 | Yes | - | User first name | 2-50 chars, letters/spaces only |
| last_name | VARCHAR | 50 | Yes | - | User last name | 2-50 chars, letters/spaces only |
| phone | VARCHAR | 20 | No | NULL | Phone number | E.164 format |
| role | ENUM | - | Yes | 'customer' | User role | customer, admin, super_admin |
| status | ENUM | - | Yes | 'pending' | Account status | pending, active, suspended, deleted |
| email_verified_at | TIMESTAMP | - | No | NULL | Email verification date | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Account creation date | - |
| updated_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Last update date | Auto-update on change |
| last_login_at | TIMESTAMP | - | No | NULL | Last login timestamp | - |
| failed_login_attempts | INT | - | Yes | 0 | Failed login count | 0-5, reset on success |

**Indexes:** email (unique), status, created_at

---

## 2. Addresses Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| user_id | UUID | 36 | Yes | - | Reference to users | FK to users.id |
| address_type | ENUM | - | Yes | 'shipping' | Type of address | shipping, billing |
| full_name | VARCHAR | 100 | Yes | - | Recipient name | 2-100 chars |
| street_address | VARCHAR | 255 | Yes | - | Street address | 5-255 chars |
| apartment | VARCHAR | 50 | No | NULL | Apt/Suite number | Max 50 chars |
| city | VARCHAR | 100 | Yes | - | City name | 2-100 chars |
| state | VARCHAR | 100 | Yes | - | State/Province | 2-100 chars |
| postal_code | VARCHAR | 20 | Yes | - | ZIP/Postal code | Format varies by country |
| country | VARCHAR | 2 | Yes | - | Country code | ISO 3166-1 alpha-2 |
| is_default | BOOLEAN | - | Yes | FALSE | Default address flag | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Created date | - |

**Indexes:** user_id, is_default

---

## 3. Categories Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| name | VARCHAR | 100 | Yes | - | Category name | 2-100 chars, unique |
| slug | VARCHAR | 100 | Yes | - | URL-friendly name | Lowercase, hyphens, unique |
| description | TEXT | - | No | NULL | Category description | Max 500 chars |
| parent_id | UUID | 36 | No | NULL | Parent category | FK to categories.id |
| image_url | VARCHAR | 255 | No | NULL | Category image | Valid URL |
| sort_order | INT | - | Yes | 0 | Display order | >= 0 |
| is_active | BOOLEAN | - | Yes | TRUE | Active status | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Created date | - |

**Indexes:** slug (unique), parent_id, is_active

---

## 4. Products Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| sku | VARCHAR | 50 | Yes | - | Stock Keeping Unit | Unique, alphanumeric |
| name | VARCHAR | 255 | Yes | - | Product name | 3-255 chars |
| slug | VARCHAR | 255 | Yes | - | URL-friendly name | Lowercase, hyphens, unique |
| short_description | VARCHAR | 500 | No | NULL | Brief description | Max 500 chars |
| description | TEXT | - | No | NULL | Full description | - |
| price | DECIMAL | 10,2 | Yes | - | Regular price | >= 0.01 |
| sale_price | DECIMAL | 10,2 | No | NULL | Sale price | < price when set |
| cost_price | DECIMAL | 10,2 | No | NULL | Cost for margin calc | >= 0 |
| category_id | UUID | 36 | Yes | - | Product category | FK to categories.id |
| brand | VARCHAR | 100 | No | NULL | Brand name | - |
| stock_quantity | INT | - | Yes | 0 | Available stock | >= 0 |
| low_stock_threshold | INT | - | Yes | 10 | Alert threshold | >= 0 |
| weight | DECIMAL | 8,2 | No | NULL | Weight in kg | > 0 |
| is_active | BOOLEAN | - | Yes | TRUE | Published status | - |
| is_featured | BOOLEAN | - | Yes | FALSE | Featured product | - |
| average_rating | DECIMAL | 2,1 | No | NULL | Avg review rating | 1.0 - 5.0 |
| review_count | INT | - | Yes | 0 | Number of reviews | >= 0 |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Created date | - |
| updated_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Updated date | - |

**Indexes:** sku (unique), slug (unique), category_id, is_active, price

---

## 5. Product_Images Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| product_id | UUID | 36 | Yes | - | Reference to product | FK to products.id |
| url | VARCHAR | 255 | Yes | - | Image URL | Valid URL, CDN path |
| alt_text | VARCHAR | 255 | No | NULL | Alt text for SEO | - |
| sort_order | INT | - | Yes | 0 | Display order | >= 0 |
| is_primary | BOOLEAN | - | Yes | FALSE | Primary image flag | Only one per product |

---

## 6. Product_Variants Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| product_id | UUID | 36 | Yes | - | Reference to product | FK to products.id |
| variant_type | VARCHAR | 50 | Yes | - | Variant type | size, color, etc. |
| value | VARCHAR | 100 | Yes | - | Variant value | S, M, L, Red, etc. |
| sku_suffix | VARCHAR | 20 | No | NULL | SKU modifier | Alphanumeric |
| price_adjustment | DECIMAL | 10,2 | Yes | 0.00 | Price +/- | Can be negative |
| stock_quantity | INT | - | Yes | 0 | Variant stock | >= 0 |

---

## 7. Orders Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| order_number | VARCHAR | 20 | Yes | Auto-generated | Order reference | Unique, format: ORD-YYYYMMDD-XXXXX |
| user_id | UUID | 36 | No | NULL | Reference to user | FK to users.id, NULL for guests |
| guest_email | VARCHAR | 255 | No | NULL | Guest email | Required if user_id is NULL |
| shipping_address_id | UUID | 36 | Yes | - | Shipping address | FK to addresses.id |
| billing_address_id | UUID | 36 | No | NULL | Billing address | FK to addresses.id |
| status | ENUM | - | Yes | 'pending' | Order status | pending, confirmed, processing, shipped, delivered, cancelled, refunded |
| subtotal | DECIMAL | 10,2 | Yes | - | Items total | >= 0 |
| shipping_cost | DECIMAL | 10,2 | Yes | 0.00 | Shipping fee | >= 0 |
| tax | DECIMAL | 10,2 | Yes | 0.00 | Tax amount | >= 0 |
| discount | DECIMAL | 10,2 | Yes | 0.00 | Discount applied | >= 0 |
| total | DECIMAL | 10,2 | Yes | - | Final amount | = subtotal + shipping + tax - discount |
| coupon_id | UUID | 36 | No | NULL | Applied coupon | FK to coupons.id |
| shipping_method | VARCHAR | 50 | Yes | - | Shipping type | standard, express, overnight |
| tracking_number | VARCHAR | 100 | No | NULL | Carrier tracking | - |
| carrier | VARCHAR | 50 | No | NULL | Shipping carrier | - |
| notes | TEXT | - | No | NULL | Order notes | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Order date | - |
| updated_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Last update | - |
| shipped_at | TIMESTAMP | - | No | NULL | Ship date | - |
| delivered_at | TIMESTAMP | - | No | NULL | Delivery date | - |

**Indexes:** order_number (unique), user_id, status, created_at

---

## 8. Order_Items Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| order_id | UUID | 36 | Yes | - | Reference to order | FK to orders.id |
| product_id | UUID | 36 | Yes | - | Reference to product | FK to products.id |
| variant_id | UUID | 36 | No | NULL | Reference to variant | FK to product_variants.id |
| product_name | VARCHAR | 255 | Yes | - | Product name snapshot | Preserved at order time |
| sku | VARCHAR | 50 | Yes | - | SKU snapshot | Preserved at order time |
| unit_price | DECIMAL | 10,2 | Yes | - | Price at purchase | >= 0.01 |
| quantity | INT | - | Yes | - | Quantity ordered | >= 1 |
| subtotal | DECIMAL | 10,2 | Yes | - | Line total | = unit_price × quantity |

---

## 9. Payments Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| order_id | UUID | 36 | Yes | - | Reference to order | FK to orders.id |
| method | ENUM | - | Yes | - | Payment method | credit_card, paypal, apple_pay, google_pay |
| status | ENUM | - | Yes | 'pending' | Payment status | pending, processing, completed, failed, refunded |
| amount | DECIMAL | 10,2 | Yes | - | Payment amount | Must match order total |
| currency | VARCHAR | 3 | Yes | 'USD' | Currency code | ISO 4217 |
| transaction_id | VARCHAR | 100 | No | NULL | Gateway transaction ID | - |
| gateway_response | JSON | - | No | NULL | Raw gateway response | - |
| processed_at | TIMESTAMP | - | No | NULL | Processing timestamp | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Created date | - |

---

## 10. Reviews Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| product_id | UUID | 36 | Yes | - | Reference to product | FK to products.id |
| user_id | UUID | 36 | Yes | - | Reference to user | FK to users.id |
| order_id | UUID | 36 | Yes | - | Verified purchase | FK to orders.id |
| rating | INT | - | Yes | - | Star rating | 1-5 |
| title | VARCHAR | 100 | No | NULL | Review title | Max 100 chars |
| content | TEXT | - | No | NULL | Review text | Max 2000 chars |
| is_approved | BOOLEAN | - | Yes | FALSE | Moderation status | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Created date | - |

**Unique Constraint:** user_id + product_id (one review per user per product)

---

## 11. Coupons Table

| Field | Data Type | Length | Required | Default | Description | Validation Rules |
|-------|-----------|--------|----------|---------|-------------|------------------|
| id | UUID | 36 | Yes | Auto-generated | Unique identifier | RFC 4122 UUID v4 |
| code | VARCHAR | 20 | Yes | - | Coupon code | Unique, uppercase |
| type | ENUM | - | Yes | - | Discount type | percentage, fixed, free_shipping |
| value | DECIMAL | 10,2 | Yes | - | Discount value | > 0 |
| min_order_value | DECIMAL | 10,2 | No | NULL | Minimum order | >= 0 |
| max_discount | DECIMAL | 10,2 | No | NULL | Maximum discount | For percentage type |
| usage_limit | INT | - | No | NULL | Max total uses | >= 1 |
| per_user_limit | INT | - | Yes | 1 | Uses per user | >= 1 |
| used_count | INT | - | Yes | 0 | Times used | >= 0 |
| start_date | TIMESTAMP | - | Yes | - | Valid from | - |
| end_date | TIMESTAMP | - | Yes | - | Valid until | > start_date |
| is_active | BOOLEAN | - | Yes | TRUE | Active status | - |
| created_at | TIMESTAMP | - | Yes | CURRENT_TIMESTAMP | Created date | - |

**Indexes:** code (unique), is_active, start_date, end_date

---

## Data Type Standards

| Standard | Description | Example |
|----------|-------------|---------|
| UUID | Version 4 UUID | 550e8400-e29b-41d4-a716-446655440000 |
| TIMESTAMP | UTC timezone | 2026-01-16 10:30:00 |
| DECIMAL(10,2) | Currency values | 99.99 |
| Email | RFC 5322 format | user@example.com |
| Phone | E.164 format | +14155551234 |
| Country | ISO 3166-1 alpha-2 | US, VN, JP |
| Currency | ISO 4217 | USD, VND, EUR |
