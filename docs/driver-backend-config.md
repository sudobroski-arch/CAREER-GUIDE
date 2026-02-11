# Backend Configuration: Driver Module

This document outlines the backend API and database configuration for the Driver app, ensuring drivers are properly associated with their stores and can manage deliveries efficiently.

## 1. Driver-Store Association

### Database Schema (Already in Place)
From `prisma/schema.prisma`:
```prisma
model Driver {
  id          String   @id @default(cuid())
  userId      String   @unique
  user        User     @relation(fields: [userId], references: [id])
  
  storeId     String?  // <- KEY: Driver is linked to a Store
  store       Store?   @relation("StoreDrivers", fields: [storeId], references: [id])
  
  isAvailable Boolean  @default(false)
  currentLat  Float?
  currentLng  Float?
  
  deliveries  Order[]  @relation("DriverOrders")
}

model Store {
  ...
  drivers     Driver[]  @relation("StoreDrivers")
}
```

### Key Points
- Each `Driver` has a `storeId` field that links them to a specific `Store`.
- When a Store Admin creates a driver account, the system must set `driver.storeId = currentStore.id`.
- Drivers can only see and accept orders from their assigned store.

## 2. Driver API Routes

### Authentication & Session
- **Endpoint**: `POST /api/auth/driver/login`
- **Action**: Authenticate driver via phone OTP, return JWT with `userId`, `role: DRIVER`, and `storeId`.
- **Middleware**: All `/api/driver/*` routes must verify JWT and check `role === DRIVER`.

### Job Management

#### Get Available Jobs
- **Endpoint**: `GET /api/driver/jobs/available`
- **Query Logic**:
  ```sql
  SELECT * FROM Order 
  WHERE storeId = [driver.storeId] 
  AND status = 'ACCEPTED' 
  AND driverId IS NULL
  ORDER BY createdAt ASC
  ```
- **Response**: List of orders ready for pickup.

#### Accept Job
- **Endpoint**: `POST /api/driver/jobs/[orderId]/accept`
- **Action**: 
  1. Verify `order.storeId === driver.storeId`.
  2. Set `order.driverId = driver.id` and `order.status = ASSIGNED`.
- **Response**: Updated order details.

#### Update Order Status
- **Endpoint**: `PATCH /api/driver/jobs/[orderId]/status`
- **Body**: `{ status: "PICKED_UP" | "IN_TRANSIT" | "DELIVERED" }`
- **Action**:
  1. Validate driver owns this order (`order.driverId === driver.id`).
  2. Update `order.status`.
  3. If status is `DELIVERED`, trigger wallet settlement (see below).

### Location Tracking
- **Endpoint**: `PATCH /api/driver/location`
- **Body**: `{ lat: Float, lng: Float }`
- **Action**: Update `driver.currentLat` and `driver.currentLng` for real-time tracking.

### Earnings & Payouts

#### Get Earnings Summary
- **Endpoint**: `GET /api/driver/earnings`
- **Query Logic**:
  ```sql
  SELECT 
    SUM(deliveryFee) as totalEarnings,
    COUNT(*) as totalTrips
  FROM Order
  WHERE driverId = [driver.id] AND status = 'DELIVERED'
  ```
- **Response**: 
  ```json
  {
    "totalEarnings": "45600.00",
    "thisWeek": "8400.00",
    "pendingPayout": "2350.00",
    "successRate": 98
  }
  ```

#### Request Payout
- **Endpoint**: `POST /api/driver/payout/request`
- **Body**: `{ amount: Decimal }`
- **Action**:
  1. Check driver wallet balance >= amount.
  2. Create `Transaction` record (Type: `WITHDRAWAL`, status: `PENDING`).
  3. Trigger mobile money B2C payment or manual admin approval.

## 3. Wallet Settlement Logic

When a delivery is marked as `DELIVERED`:
1. **Calculate driver earnings**: `driverEarning = order.deliveryFee` (or a percentage).
2. **Create transactions**:
   - Deduct from platform escrow.
   - Add to driver wallet: `Transaction.create({ walletId: driver.wallet.id, amount: driverEarning, type: PAYMENT_IN })`.
3. **Update wallet balance**: `driver.wallet.balance += driverEarning`.

## 4. Store Association Validation

All driver endpoints must validate store association:
```javascript
// Middleware example
async function validateDriverStoreAccess(req, res, next) {
  const { orderId } = req.params;
  const driverId = req.user.driverId;
  
  const order = await prisma.order.findUnique({ where: { id: orderId } });
  const driver = await prisma.driver.findUnique({ where: { id: driverId } });
  
  if (order.storeId !== driver.storeId) {
    return res.status(403).json({ error: "Access denied: Store mismatch" });
  }
  
  next();
}
```

## 5. Real-Time Features (Optional)

### Order Assignment Notifications
- Use polling or WebSockets to notify drivers when new orders are available.
- **Endpoint**: `GET /api/driver/jobs/poll` (lightweight status check).

### Customer Tracking
- Expose driver location to customers for active orders.
- **Endpoint**: `GET /api/orders/[orderId]/driver-location` (Customer role).

## 6. Frontend-Backend Integration

### Driver App Pages → API Mapping

| Page | Primary API Calls |
|------|------------------|
| **driver-app.html** (Active Job) | `GET /api/driver/jobs/current`, `PATCH /api/driver/jobs/[id]/status` |
| **driver-earnings.html** | `GET /api/driver/earnings`, `POST /api/driver/payout/request` |
| **driver-history.html** | `GET /api/driver/jobs/history` |
| **driver-profile.html** | `GET /api/driver/profile`, `GET /api/driver/store` |

### Key Data Points to Fetch
- **On Login**: Fetch driver profile including `storeId`, store name, and current active job.
- **On Job Accept**: Update UI immediately and start location tracking.
- **On Delivery Complete**: Refresh earnings and move to history.

## Next Steps for Implementation
1. Implement `/api/driver/*` routes with proper RBAC middleware.
2. Add driver wallet to the `Wallet` model (similar to store wallets).
3. Build real-time job notification system (polling as MVP, WebSockets for scale).
4. Integrate Google Maps API or OpenStreetMap for navigation links.
5. Implement QR code scanning for pickup/delivery confirmation.
