# Payment & Wallet Logic

## Overview
The system uses an **Escrow-like** model. All customer payments go directly to the Platform's Paybill/Till Number via Mpesa. The system then internally credits the `Wallet` of the relevant parties (Store, Driver) upon successful order completion. Real money is moved out only via approved Withdrawals.

## Payment Flow (Mpesa STK Push)
1.  **Checkout**: Customer selects "Pay with Mpesa".
2.  **Initiation**:
    *   Server request to Safaricom Daraja API (`MpesaExpressRequest`).
    *   `Amount`: Total Order Value.
    *   `CallBackURL`: `https://api.gas-app.com/api/payments/mpesa/callback`.
    *   `Reference`: Order ShortRef.
3.  **Customer Action**: Customer enters PIN on phone.
4.  **Callback**:
    *   Safaricom hits `CallBackURL`.
    *   **Success**:
        *   Validate Signature.
        *   Find `Order` by Reference.
        *   Update `Order.paymentStatus` = `PAID`.
        *   Update `Order.status` = `ACCEPTED` (or `PAID`, waiting for acceptance).
        *   Create `Transaction` (PAYMENT_IN) for Platform master wallet (conceptual).
    *   **Failure**: Update Order to `PAYMENT_FAILED`. Notify user.

## Wallet & Ledger Logic (Escrow Release)
Funds are "locked" until delivery.

**Trigger**: `Order.status` changes to `DELIVERED`.

**Actions (Atomic Transaction)**:
1.  **Debit Platform**: The money is conceptually "assigned".
2.  **Credit Store**:
    *   `Amount` = `Order.subTotal` - `Order.serviceFee` (Commission).
    *   Create `Transaction`: `type: PAYMENT_IN`, `walletId: StoreWalletID`.
3.  **Credit Driver**:
    *   `Amount` = `Order.deliveryFee`.
    *   Create `Transaction`: `type: PAYMENT_IN`, `walletId: DriverWalletID`.
    *   *Note: If driver is store-employee, this might go to Store instead. Configurable per Store? For MVP, assume Indepedent Drivers get Delivery Fee.*

## Withdrawal Flow
1.  **Request**: Store/Driver requests withdrawal of `N` KES.
    *   Check `Wallet.balance >= N`.
2.  **Record**:
    *   Create `Transaction`: `type: WITHDRAWAL`, `status: PENDING`.
    *   Deduct `N` from `Wallet.balance` (hold funds).
3.  **Approval (Super Admin)**:
    *   Super Admin reviews request.
    *   Manually transfers funds (B2C Mpesa or Bank).
    *   Mark Transaction as `COMPLETED`.
    *   *If Rejected*: Mark `FAILED` and refund `N` back to Wallet balance.

## Safety Checks
*   **Idempotency**: Store Mpesa `CheckoutRequestID`. Ignore duplicate callbacks.
*   **Audit**: `ReferenceId` on every internal transaction points to `OrderId`.
