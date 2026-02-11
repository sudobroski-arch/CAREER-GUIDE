# UX Flow Diagrams

## 1. Customer Order Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as System
    participant SA as StoreAdmin
    participant D as Driver
    
    C->>S: Open App / Location Detected
    S-->>C: Show Nearby Stores
    C->>S: Select Store & Products -> Add to Cart
    C->>S: Checkout (Mpesa)
    S->>C: Trigger STK Push
    C->>S: Enter PIN
    S-->>S: Verify Payment (Callback)
    S-->>C: Payment Confirmed
    S-->>SA: New Order Notification (Polling)
    SA->>S: Accept Order
    SA->>S: Assign Driver (or Auto-assign)
    S-->>D: New Delivery Job
    D->>S: Accept Job -> Pick Up
    D->>S: Navigate to Customer
    D->>S: Confirm Delivery (OTP/Photo)
    S-->>C: Order Completed
    S-->>S: Release Funds to Wallet
```

## 2. Driver Onboarding & Job Flow

```mermaid
graph TD
    A[Login with Phone] --> B{Account Active?}
    B -- No --> C[Contact Store Admin]
    B -- Yes --> D[Dashboard]
    D --> E[Toggle Online Status]
    E --> F{New Order Assigned?}
    F -- Yes --> G[View Order Details]
    G --> H[Accept Delivery]
    H --> I[Navigate to Store]
    I --> J[Confirm Pickup]
    J --> K[Navigate to Customer]
    K --> L[Verify Delivery]
    L --> M[Job Complete]
    M --> N[Wallet Credited]
    N --> F
```

## 3. Store Admin Management Flow

```mermaid
graph TD
    A[Store Dashboard] --> B[Overview Stats]
    A --> C[Manage Inventory]
    C --> C1[Toggle Stock Status]
    C --> C2[Update Prices]
    A --> D[Order Management]
    D --> D1[Incoming Orders]
    D1 --> D2{Accept/Reject}
    D2 -- Accept --> D3[Assign Driver]
    D2 -- Reject --> D4[Refund Customer]
    A --> E[Wallet & Withdrawals]
    E --> E1[Request Withdrawal]
    E1 --> E2[Wait for Super Admin]
```
