# Backend Configuration: Super Admin Module

This document outlines the comprehensive backend API configuration for the Super Admin dashboard, covering all platform management, financial oversight, and system administration functions.

## 1. Store Management

### Store Approval Workflow
```prisma
model Store {
  status StoreStatus @default(PENDING) // PENDING, ACTIVE, SUSPENDED
}
```

### API Routes

#### Get Pending Store Approvals
- **Endpoint**: `GET /api/admin/stores?status=PENDING`
- **Response**: List of stores with `status = PENDING`, include owner details.

#### Approve Store
- **Endpoint**: `POST /api/admin/stores/[id]/approve`
- **Action**:
  1. Update `store.status = ACTIVE`.
  2. Trigger email/SMS notification to store owner.
  3. Create wallet for store: `Wallet.create({ storeId, balance: 0 })`.

#### Reject Store
- **Endpoint**: `POST /api/admin/stores/[id]/reject`
- **Body**: `{ reason: string }`
- **Action**: Update status to `REJECTED`, notify owner.

#### Suspend/Unsuspend Store
- **Endpoint**: `PATCH /api/admin/stores/[id]/suspend`
- **Action**: Toggle `status` between `ACTIVE` and `SUSPENDED`.

## 2. User & Driver Management

### API Routes

#### Get All Users
- **Endpoint**: `GET /api/admin/users?role=[CUSTOMER|DRIVER|STORE_ADMIN]&page=1`
- **Response**: Paginated user list with role filtering.

#### View User Details
- **Endpoint**: `GET /api/admin/users/[id]`
- **Response**: Full user profile, order history, wallet balance.

#### Suspend User
- **Endpoint**: `PATCH /api/admin/users/[id]/suspend`
- **Action**: Add `suspended: boolean` field to User model, block login.

## 3. Order Monitoring

### API Routes

#### Get All Orders
- **Endpoint**: `GET /api/admin/orders?status=[filter]&page=1`
- **Query Logic**:
  ```sql
  SELECT * FROM Order
  WHERE status = [filter] OR [filter] IS NULL
  ORDER BY createdAt DESC
  LIMIT 50 OFFSET [page * 50]
  ```

#### View Order Details
- **Endpoint**: `GET /api/admin/orders/[id]`
- **Response**: Full order details including customer, store, driver, payments, items.

## 4. Financial Management

### Transactions

#### Get All Transactions
- **Endpoint**: `GET /api/admin/transactions?type=[filter]&dateRange=[start,end]`
- **Response**: All platform transactions with filters for type and date.

#### Platform Revenue Calculation
```sql
SELECT SUM(serviceFee) as platformRevenue
FROM Order
WHERE status = 'DELIVERED' AND createdAt > [startDate]
```

### Payout Approvals

#### Get Pending Payouts
- **Endpoint**: `GET /api/admin/payouts/pending`
- **Query Logic**:
  ```sql
  SELECT * FROM Transaction
  WHERE type = 'WITHDRAWAL' AND status = 'PENDING'
  ORDER BY createdAt ASC
  ```

#### Approve Payout
- **Endpoint**: `POST /api/admin/payouts/[id]/approve`
- **Action**:
  1. Verify wallet balance sufficient.
  2. Trigger B2C mobile money payment.
  3. Update `transaction.status = COMPLETED`.
  4. Deduct from wallet: `wallet.balance -= amount`.

#### Reject Payout
- **Endpoint**: `POST /api/admin/payouts/[id]/reject`
- **Body**: `{ reason: string }`
- **Action**: Update status, refund to wallet if deducted, notify user.

### Platform Float Monitoring
- **Endpoint**: `GET /api/admin/financials/float`
- **Calculation**:
  ```sql
  SELECT 
    SUM(balance) as totalEscrow
  FROM Wallet
  WHERE userId IS NOT NULL OR storeId IS NOT NULL
  ```

## 5. Analytics & Insights

### Platform-Wide Analytics
- **Endpoint**: `GET /api/admin/analytics/overview`
- **Metrics**:
  - Total platform revenue (commissions).
  - Total orders (all time, this month, today).
  - Active stores, drivers, customers.
  - Average order value.
  - Top performing stores (by revenue/orders).
  - Geographic distribution of orders.

### Revenue Charts
- **Endpoint**: `GET /api/admin/analytics/revenue?period=[daily|weekly|monthly]`
- **Response**: Time-series data for Chart.js visualization.

## 6. Dispute Resolution

### API Routes

#### Get All Disputes
- **Endpoint**: `GET /api/admin/disputes?status=[OPEN|RESOLVED]`
- **Response**: List of flagged orders or reported issues.

#### Resolve Dispute
- **Endpoint**: `POST /api/admin/disputes/[id]/resolve`
- **Body**: `{ resolution: string, action: 'REFUND' | 'REJECT' }`
- **Action**:
  1. If refund: Create refund transaction, update order status.
  2. Log resolution in audit trail.
  3. Notify all parties.

## 7. System Settings

### Platform Configuration
- **Endpoint**: `GET /PUT /api/admin/settings`
- **Settings**:
  - Platform commission rate (%).
  - Minimum order amount.
  - Delivery fee base rate.
  - Payout schedule (daily, weekly).
  - Enabled payment methods.

### Audit Logs
- **Endpoint**: `GET /api/admin/audit-logs?entity=[USER|ORDER|STORE]&action=[CREATE|UPDATE|DELETE]`
- **Response**: Comprehensive system activity logs.

## 8. Role-Based Access Control (RBAC)

### Middleware
All `/api/admin/*` routes must:
1. Verify JWT token.
2. Check `user.role === SUPER_ADMIN`.
3. Log all admin actions for audit trail.

```javascript
async function requireSuperAdmin(req, res, next) {
  const { role } = req.user;
  
  if (role !== 'SUPER_ADMIN') {
    return res.status(403).json({ error: "Access denied: Super Admin only" });
  }
  
  // Log admin action
  await prisma.auditLog.create({
    data: {
      userId: req.user.id,
      action: req.method,
      endpoint: req.url,
      timestamp: new Date()
    }
  });
  
  next();
}
```

## 9. Real-Time Monitoring

### Dashboard Polling
- **Endpoint**: `GET /api/admin/dashboard/poll`
- **Response**: Latest stats for real-time dashboard updates (every 30s).

### Alerts & Notifications
- System should alert admin when:
  - New store registration.
  - Payout request exceeds threshold (e.g., > KES 50,000).
  - Platform float drops below minimum.
  - Unusual activity detected (e.g., spike in cancellations).

## 10. Security & Compliance

### Data Privacy
- Admin can view user data but must comply with data protection regulations.
- Implement data masking for sensitive fields (phone numbers partially hidden in lists).

### Rate Limiting
- Admin endpoints should have higher rate limits but still be protected.
- Implement IP whitelisting for admin access if needed.

## Next Steps for Implementation
1. Implement all `/api/admin/*` routes with RBAC middleware.
2. Create audit logging system for all admin actions.
3. Build real-time dashboard polling mechanism.
4. Integrate with mobile money APIs for payout automation.
5. Implement comprehensive analytics queries with caching.
6. Set up admin notification system (email/SMS for critical alerts).
