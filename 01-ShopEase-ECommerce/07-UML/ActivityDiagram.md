# UML Activity Diagram
# ShopEase E-Commerce

## 1. User Registration Activity

```mermaid
stateDiagram-v2
    [*] --> NavigateToRegister
    NavigateToRegister --> DisplayForm
    DisplayForm --> FillForm
    FillForm --> SubmitForm
    SubmitForm --> ValidateInput
    
    ValidateInput --> CheckEmail: Valid
    ValidateInput --> ShowErrors: Invalid
    ShowErrors --> FillForm
    
    CheckEmail --> CreateAccount: Email Available
    CheckEmail --> ShowEmailError: Email Exists
    ShowEmailError --> FillForm
    
    CreateAccount --> HashPassword
    HashPassword --> SaveToDatabase
    SaveToDatabase --> GenerateToken
    GenerateToken --> SendVerificationEmail
    SendVerificationEmail --> ShowSuccessMessage
    ShowSuccessMessage --> [*]
```

---

## 2. Product Search Activity

```mermaid
stateDiagram-v2
    [*] --> EnterSearchQuery
    EnterSearchQuery --> ProcessQuery
    ProcessQuery --> SearchDatabase
    
    state SearchDatabase {
        [*] --> TokenizeQuery
        TokenizeQuery --> MatchProducts
        MatchProducts --> RankResults
        RankResults --> [*]
    }
    
    SearchDatabase --> CheckResults
    
    state check_fork <<fork>>
    CheckResults --> check_fork
    check_fork --> DisplayResults: Found
    check_fork --> ShowNoResults: Not Found
    
    DisplayResults --> ApplyFilters
    ApplyFilters --> SortResults
    SortResults --> RenderPage
    RenderPage --> [*]
    
    ShowNoResults --> DisplaySuggestions
    DisplaySuggestions --> [*]
```

---

## 3. Checkout Activity (Detailed)

```mermaid
stateDiagram-v2
    [*] --> InitiateCheckout
    InitiateCheckout --> ValidateCart
    
    ValidateCart --> CheckStock
    CheckStock --> StockAvailable: All in stock
    CheckStock --> HandleOutOfStock: Some out of stock
    HandleOutOfStock --> RemoveItems
    RemoveItems --> CheckCartNotEmpty
    CheckCartNotEmpty --> AuthCheck: Has items
    CheckCartNotEmpty --> ReturnToCart: Empty
    ReturnToCart --> [*]
    
    StockAvailable --> AuthCheck
    
    state auth_decision <<choice>>
    AuthCheck --> auth_decision
    auth_decision --> LoadSavedAddresses: Logged In
    auth_decision --> GuestOrLogin: Guest
    
    GuestOrLogin --> EnterEmail: Continue as Guest
    GuestOrLogin --> RedirectLogin: Login
    RedirectLogin --> LoadSavedAddresses
    EnterEmail --> EnterShippingAddress
    
    LoadSavedAddresses --> SelectAddress: Has addresses
    LoadSavedAddresses --> EnterShippingAddress: No addresses
    SelectAddress --> EnterShippingAddress: Add new
    SelectAddress --> ValidateAddress: Use existing
    
    EnterShippingAddress --> ValidateAddress
    
    state addr_valid <<choice>>
    ValidateAddress --> addr_valid
    addr_valid --> CalculateShipping: Valid
    addr_valid --> ShowAddressErrors: Invalid
    ShowAddressErrors --> EnterShippingAddress
    
    CalculateShipping --> DisplayShippingOptions
    DisplayShippingOptions --> SelectShippingMethod
    SelectShippingMethod --> CalculateTotals
    CalculateTotals --> DisplayPaymentForm
    
    state coupon_fork <<fork>>
    DisplayPaymentForm --> coupon_fork
    coupon_fork --> ApplyCoupon: Has coupon
    coupon_fork --> EnterPaymentDetails: No coupon
    ApplyCoupon --> ValidateCoupon
    ValidateCoupon --> UpdateTotals: Valid
    ValidateCoupon --> ShowCouponError: Invalid
    ShowCouponError --> EnterPaymentDetails
    UpdateTotals --> EnterPaymentDetails
    
    EnterPaymentDetails --> SubmitPayment
    SubmitPayment --> CreatePendingOrder
    CreatePendingOrder --> ProcessPayment
    
    state payment_result <<choice>>
    ProcessPayment --> payment_result
    payment_result --> PaymentSuccess: Approved
    payment_result --> PaymentFailed: Declined
    
    PaymentFailed --> ShowPaymentError
    ShowPaymentError --> EnterPaymentDetails
    
    PaymentSuccess --> ConfirmOrder
    ConfirmOrder --> UpdateInventory
    UpdateInventory --> ClearCart
    ClearCart --> SendConfirmationEmail
    SendConfirmationEmail --> DisplayConfirmation
    DisplayConfirmation --> [*]
```

---

## 4. Order Fulfillment Activity

```mermaid
stateDiagram-v2
    [*] --> ReceiveOrder
    ReceiveOrder --> AssignToWarehouse
    AssignToWarehouse --> PrintPickList
    PrintPickList --> PickItems
    
    state pick_check <<choice>>
    PickItems --> pick_check
    pick_check --> AllItemsPicked: Complete
    pick_check --> HandleMissingItem: Incomplete
    
    HandleMissingItem --> NotifyCustomer
    NotifyCustomer --> AwaitResponse
    AwaitResponse --> PartialShipment: Accept partial
    AwaitResponse --> CancelOrder: Cancel
    CancelOrder --> ProcessRefund
    ProcessRefund --> [*]
    
    AllItemsPicked --> PackItems
    PartialShipment --> PackItems
    
    PackItems --> WeighPackage
    WeighPackage --> GenerateLabel
    GenerateLabel --> ApplyLabel
    ApplyLabel --> ScanForShipment
    ScanForShipment --> UpdateOrderStatus
    UpdateOrderStatus --> NotifyShipping
    NotifyShipping --> CarrierPickup
    CarrierPickup --> InTransit
    InTransit --> Delivered
    Delivered --> SendDeliveryNotification
    SendDeliveryNotification --> [*]
```

---

## 5. Product Review Activity

```mermaid
stateDiagram-v2
    [*] --> NavigateToProduct
    NavigateToProduct --> ClickWriteReview
    ClickWriteReview --> CheckPurchaseHistory
    
    state purchase_check <<choice>>
    CheckPurchaseHistory --> purchase_check
    purchase_check --> DisplayReviewForm: Has purchased
    purchase_check --> ShowNotPurchasedError: Not purchased
    ShowNotPurchasedError --> [*]
    
    DisplayReviewForm --> SelectRating
    SelectRating --> WriteReviewText
    WriteReviewText --> SubmitReview
    SubmitReview --> ValidateContent
    
    state content_check <<choice>>
    ValidateContent --> content_check
    content_check --> QueueForModeration: Valid
    content_check --> ShowContentError: Invalid
    ShowContentError --> WriteReviewText
    
    QueueForModeration --> AutoModeration
    
    state auto_mod <<choice>>
    AutoModeration --> auto_mod
    auto_mod --> PublishReview: Approved
    auto_mod --> ManualReview: Flagged
    
    ManualReview --> AdminReview
    
    state admin_decision <<choice>>
    AdminReview --> admin_decision
    admin_decision --> PublishReview: Approve
    admin_decision --> RejectReview: Reject
    
    RejectReview --> NotifyUser
    NotifyUser --> [*]
    
    PublishReview --> UpdateProductRating
    UpdateProductRating --> NotifyReviewer
    NotifyReviewer --> [*]
```

---

## Activity Diagram Elements

| Symbol | Name | Description |
|--------|------|-------------|
| [*] | Initial/Final Node | Start or end of activity |
| State | Action State | Activity or action being performed |
| <<choice>> | Decision Node | Branch based on condition |
| <<fork>> | Fork Node | Parallel activities begin |
| state {} | Composite State | Sub-activities within an activity |
| --> | Transition | Flow from one activity to next |
