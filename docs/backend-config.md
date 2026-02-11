# Backend Configuration Plan: Store Admin Module

This document outlines the backend configuration required to support the new Store Admin Dashboard features (Analytics, Driver Management, Customer Insights, Wallet).

## 1. Analytics & Reporting
**Objective:** Provide real-time business insights.

### Database Query Logic
- **Total Revenue:** `SUM(Order.totalAmount)` where `storeId = [id]` AND `status = DELIVERED`.
- **Active Orders:** `COUNT(Order)` where `status IN [PENDING, ACCEPTED, PICKED_UP, IN_TRANSIT]`.
- **Inventory Alerts:** `COUNT(Product)` where `inStock = false` OR (if quantity tracking added) `quantity < threshold`.

### API Routes
- `GET /api/store/stats`: Returns JSON for the dashboard widget numbers.
- `GET /api/store/charts/revenue`: Returns daily aggregated revenue for the graph.
- `GET /api/store/charts/products`: Returns sales split by `Product.type` (CylinderSize).

## 2. Driver Management
**Objective:** Allow stores to manage their own fleet.

### Database Schema Check
- `Driver` model has `storeId`.
- `Store` model has `drivers Driver[]`.
- **Action:** Ensure `Driver` creation API supports linking to `storeId`.

### API Routes
- `GET /api/store/drivers`: List all drivers where `driver.storeId = currentStore.id`.
- `POST /api/store/drivers`: Create a new driver account (requires User + Driver record creation).
- `PATCH /api/store/drivers/[id]/status`: Toggle `isAvailable` or `suspended`.

## 3. Customer Insights
**Objective:** View customer history and reviews.

### Database Query Logic
- **Recent Reviews:** Query `Review` model joined with `User`, filter by `storeId` (need to ensure Review schema explicitly supports `storeId` as per current MVP notes).
- **Top Customers:** Aggregate `Order` by `customerId`, sort by count or total spend.

### API Routes
- `GET /api/store/reviews`: Fetch paginated reviews.
- `POST /api/store/reviews/[id]/reply`: (Future) Store owner reply to review.

## 4. Wallet & Withdrawals
**Objective:** Manage earnings and payouts.

### Transaction Logic
- **Settlement:** When `Order` status -> `DELIVERED`, trigger `Transaction.create` (Type: `PAYMENT_IN`) to Store Wallet.
- **Withdrawal:**
    1.  Store requests withdrawal.
    2.  System checks `Wallet.balance >= amount`.
    3.  Create `Payout` record (need Payout model or use Transaction Type `WITHDRAWAL`).
    4.  Trigger mobile money B2C or B2B payment.

### API Routes
- `GET /api/store/wallet`: Get balance and transaction history.
- `POST /api/store/wallet/withdraw`: Initiate withdrawal request.

## Next Steps for Implementation
1.  Initialize Next.js project.
2.  Run `npx prisma migrate dev` to sync schema.
3.  Implement `auth` middleware (NextAuth.js or custom JWT) to secure `/api/store/*` routes.
4.  Build React components corresponding to the HTML prototypes created.
