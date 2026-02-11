# API Design & Permission Matrix

## Role-Permission Matrix

| Resource | Action | Super Admin | Store Admin | Driver | Customer | Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Users** | Create | ✅ | ❌ | ❌ | ✅ | Sign up |
| | Read | ✅ | ❌ | ❌ | ❌ | Own profile only |
| | Update | ✅ | ❌ | ❌ | ✅ | Own profile only |
| **Stores** | Create | ✅ | ✅ | ❌ | ❌ | Register store |
| | Approve | ✅ | ❌ | ❌ | ❌ | |
| | Read | ✅ | ✅ | ✅ | ✅ | Public info |
| | Update | ✅ | ✅ | ❌ | ❌ | Own store only |
| **Products** | Manage | ✅ | ✅ | ❌ | ❌ | Own store only |
| | Read | ✅ | ✅ | ✅ | ✅ | |
| **Orders** | Create | ❌ | ❌ | ❌ | ✅ | |
| | View | ✅ | ✅ | ✅ | ✅ | Own orders/assigned |
| | Status | ✅ | ✅ | ✅ | ❌ | Store accepts, Driver updates |
| | Cancel | ✅ | ✅ | ❌ | ✅ | Before acceptance |
| **Wallets** | Read | ✅ | ✅ | ✅ | ✅ | Own wallet only |
| | Withdraw | ❌ | ✅ | ✅ | ❌ | Request payout |

## API Endpoints (Next.js App Router / Server Actions)

### Authentication
*   `POST /api/auth/otp/send`: Send OTP to phone.
*   `POST /api/auth/otp/verify`: Verify OTP and issue session.
*   `POST /api/auth/logout`: Destroy session.

### Users
*   `GET /api/user/me`: Get current user profile.
*   `PUT /api/user/me`: Update profile (name).

### Stores
*   `GET /api/stores`: List stores (with filters: near location).
*   `POST /api/stores`: Register new store (Pending approval).
*   `GET /api/stores/:id`: Get store details.
*   `GET /api/stores/:id/products`: Get store products.

### Store Admin (Protected)
*   `POST /api/store/products`: Add product.
*   `PUT /api/store/products/:id`: Update stock/price.
*   `GET /api/store/orders`: Dashboard order view.

### Orders
*   `POST /api/orders`: Create order (calculates total, delivery fee).
*   `GET /api/orders/:id`: Get order status (Polling target).
*   `POST /api/orders/:id/accept`: Store accepts order.
*   `POST /api/orders/:id/assign`: Assign driver.
*   `POST /api/orders/:id/update-status`: Driver updates (Picked Up, Delivered).

### Payments & Wallet
*   `POST /api/payments/mpesa/initiate`: Start STK Push.
*   `POST /api/payments/mpesa/callback`: Webhook for Mpesa.
*   `GET /api/wallet/balance`: Get current balance.
*   `POST /api/wallet/withdraw`: Request withdrawal.

### Admin
*   `GET /api/admin/stats`: Platform overview.
*   `POST /api/admin/approve-store`: Approve pending store.
