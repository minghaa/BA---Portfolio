# BPMN - Order Process
# ShopEase E-Commerce

## Overview
This document contains Business Process Model and Notation (BPMN) diagrams for core ShopEase processes.

---

## 1. Order Fulfillment Process (BPMN)

```mermaid
flowchart LR
    subgraph Customer["Customer Lane"]
        C1((Start)) --> C2[Place Order]
        C2 --> C3[Receive Confirmation]
        C3 --> C4[Track Order]
        C4 --> C5[Receive Package]
        C5 --> C6((End))
    end
    
    subgraph System["System Lane"]
        S1[Process Payment] --> S2[Create Order Record]
        S2 --> S3[Send Confirmation Email]
        S3 --> S4[Update Order Status]
        S4 --> S5[Send Tracking Email]
    end
    
    subgraph Warehouse["Warehouse Lane"]
        W1[Receive Order] --> W2[Pick Items]
        W2 --> W3[Pack Items]
        W3 --> W4[Generate Label]
        W4 --> W5[Ship Package]
    end
    
    C2 --> S1
    S3 --> C3
    S2 --> W1
    W5 --> S4
    S5 --> C4
```

---

## 2. Detailed Order Processing BPMN

```mermaid
flowchart TB
    subgraph Pool["ShopEase Order Processing"]
        subgraph CustomerLane["Customer"]
            direction TB
            start1((●)) --> browse[Browse Products]
            browse --> addCart[Add to Cart]
            addCart --> checkout[Initiate Checkout]
            checkout --> enterDetails[Enter Shipping & Payment]
            enterDetails --> confirm[Confirm Order]
            confirm --> wait[Wait for Delivery]
            wait --> receive[Receive Order]
            receive --> end1((○))
        end
        
        subgraph SystemLane["E-Commerce Platform"]
            direction TB
            validatePayment[Validate Payment]
            processPayment[Process Payment]
            createOrder[Create Order]
            sendConfirmation[Send Email]
            updateInventory[Update Inventory]
            notifyWarehouse[Notify Warehouse]
        end
        
        subgraph WarehouseLane["Warehouse"]
            direction TB
            receiveNotif[Receive Notification]
            pickPack[Pick & Pack]
            labelShip[Label & Ship]
            updateStatus[Update Shipping Status]
        end
        
        subgraph CarrierLane["Shipping Carrier"]
            direction TB
            pickup[Pickup Package]
            transit[In Transit]
            deliver[Deliver to Customer]
        end
    end
    
    confirm --> validatePayment
    validatePayment --> gateway{Payment OK?}
    gateway -->|Yes| processPayment
    gateway -->|No| enterDetails
    processPayment --> createOrder
    createOrder --> sendConfirmation
    sendConfirmation --> wait
    createOrder --> updateInventory
    updateInventory --> notifyWarehouse
    notifyWarehouse --> receiveNotif
    receiveNotif --> pickPack
    pickPack --> labelShip
    labelShip --> pickup
    pickup --> transit
    transit --> deliver
    deliver --> updateStatus
    updateStatus --> receive
```

---

## 3. User Registration Process (BPMN)

```mermaid
flowchart TB
    subgraph Registration["User Registration Process"]
        subgraph User["User"]
            u1((●)) --> u2[Navigate to Register]
            u2 --> u3[Fill Form]
            u3 --> u4[Submit]
            u4 --> u5[Check Email]
            u5 --> u6[Click Verification Link]
            u6 --> u7[Login]
            u7 --> u8((○))
        end
        
        subgraph System["Platform"]
            s1[Display Form]
            s2[Validate Input]
            s3{Valid?}
            s4[Create User Account]
            s5[Generate Token]
            s6[Send Verification Email]
            s7[Verify Token]
            s8{Token Valid?}
            s9[Activate Account]
            s10[Show Error]
        end
    end
    
    u2 --> s1
    u4 --> s2
    s2 --> s3
    s3 -->|Yes| s4
    s3 -->|No| s10
    s10 --> u3
    s4 --> s5
    s5 --> s6
    s6 --> u5
    u6 --> s7
    s7 --> s8
    s8 -->|Yes| s9
    s8 -->|No| s10
    s9 --> u7
```

---

## 4. Return & Refund Process (BPMN)

```mermaid
flowchart TB
    subgraph ReturnProcess["Return & Refund Process"]
        subgraph Customer["Customer"]
            c1((●)) --> c2[Request Return]
            c2 --> c3[Wait for Approval]
            c3 --> c4{Approved?}
            c4 -->|Yes| c5[Ship Item Back]
            c4 -->|No| c6[End - Rejected]
            c5 --> c7[Wait for Refund]
            c7 --> c8[Receive Refund]
            c8 --> c9((○))
            c6 --> c9
        end
        
        subgraph Support["Customer Support"]
            s1[Review Request]
            s2{Meet Policy?}
            s3[Approve Return]
            s4[Reject Return]
            s5[Send Return Label]
        end
        
        subgraph Warehouse["Warehouse"]
            w1[Receive Item]
            w2[Inspect Condition]
            w3{Condition OK?}
            w4[Full Refund]
            w5[Partial Refund]
            w6[Restock Item]
        end
        
        subgraph Finance["Finance"]
            f1[Process Refund]
            f2[Send Confirmation]
        end
    end
    
    c2 --> s1
    s1 --> s2
    s2 -->|Yes| s3
    s2 -->|No| s4
    s3 --> s5
    s5 --> c3
    s4 --> c3
    c5 --> w1
    w1 --> w2
    w2 --> w3
    w3 -->|Yes| w4
    w3 -->|No| w5
    w4 --> f1
    w5 --> f1
    w4 --> w6
    f1 --> f2
    f2 --> c7
```

---

## 5. Product Review Process (BPMN)

```mermaid
flowchart LR
    subgraph ReviewProcess["Product Review Process"]
        subgraph Customer["Customer"]
            c1((●)) --> c2[Complete Purchase]
            c2 --> c3[Use Product]
            c3 --> c4[Write Review]
            c4 --> c5[Submit]
            c5 --> c6((○))
        end
        
        subgraph System["Platform"]
            s1[Verify Purchase]
            s2{Purchased?}
            s3[Accept Review]
            s4[Reject - Not Purchased]
            s5[Queue for Moderation]
        end
        
        subgraph Moderation["Content Moderation"]
            m1[Review Content]
            m2{Appropriate?}
            m3[Publish Review]
            m4[Flag for Manual Review]
            m5[Update Product Rating]
        end
    end
    
    c4 --> s1
    s1 --> s2
    s2 -->|Yes| s3
    s2 -->|No| s4
    s3 --> s5
    s5 --> m1
    m1 --> m2
    m2 -->|Yes| m3
    m2 -->|No| m4
    m3 --> m5
```

---

## BPMN Elements Reference

| Symbol | Name | Description |
|--------|------|-------------|
| ((●)) | Start Event | Beginning of process |
| ((○)) | End Event | End of process |
| [Task] | Task/Activity | Work to be performed |
| {Decision} | Gateway | Decision point with conditions |
| subgraph | Pool/Lane | Organizational unit or role |
| --> | Sequence Flow | Order of activities |

---

## Key Process Metrics

| Process | Avg Duration | SLA Target | Owner |
|---------|--------------|------------|-------|
| Order Placement | 5 minutes | < 10 min | Customer |
| Payment Processing | 5 seconds | < 30 sec | System |
| Order Confirmation | 30 seconds | < 1 min | System |
| Order Fulfillment | 24 hours | < 48 hrs | Warehouse |
| Delivery | 3-5 days | Per carrier | Carrier |
| Return Processing | 5-7 days | < 10 days | Support |
| Refund | 3-5 days | < 7 days | Finance |
