# Design Log 001: Initial Architecture & System Design

## Background
The goal is to build a multi-vendor marketplace for gas cylinder delivery in Kenya. The system involves Super Admins, Gas Stores, Drivers, and Customers. Key constraints are low cost (free tiers), Vercel deployability, maintainability by a solo dev, and high utility on low-end devices.

## Problem
Existing solutions may be expensive, complex to maintain, or not optimized for the Kenyan context (low-end phones, mobile money integration). We need a lean, "zero burn" SaaS that scales.

## Questions and Answers
*   **Q: How do we handle real-time updates (driver location, order status) without expensive websockets?**
    *   A: We will use polling logic (SWR/React Query) with a reasonable interval (e.g., 10-30s) for the MVP. This fits within the "free tier" constraint better than managing a socket server or paying for Pusher/Ably at scale initially.
*   **Q: How do we handle MPESA payments without a dedicated backend server for callbacks?**
    *   A: Next.js API Routes can handle MPESA callbacks (`/api/payments/mpesa/callback`). We need to ensure the Vercel function timeout is respected, but callbacks are usually instant. We will store raw callback data immediately to DB and process asynchronously if needed, though direct processing is fine for MVP.
*   **Q: How to ensure unique constraints on phone numbers across roles?**
    *   A: All users (Customers, Drivers, Store Admins) will share a `User` table with a `role` discriminator. This simplifies auth and phone number uniqueness.

## Design

### Tech Stack
*   **Frontend**: Next.js (App Router), Tailwind CSS, shadcn/ui. Mobile-first design.
*   **Backend**: Next.js Server Actions & API Routes.
*   **Database**: PostgreSQL (Neon/Supabase - Free Tier). Prisma ORM.
*   **Auth**: Phone Number OTP (Africa's Talking / Firebase Auth fallback if AT cost is prohibitive, but AT is preferred for implementation simplicity in Kenya). Session management via secure HTTP-only cookies (JWT).
*   **Maps**: OpenStreetMap + Leaflet (Free) to avoid Google Maps billing risk.
*   **Deployment**: Vercel (Hobby Tier).

### Architecture
*   **Monorepo-style structure**: Single Next.js app with role-based route protection (`/app/(customer)`, `/app/(admin)`, etc.).
*   **Stateless**: No persistent server processes. All state in DB.
*   **Caching**: Heavy use of Next.js Cache and Vercel Data Cache to minimize DB hits.

### Database Schema (Prisma Constraint)
We need a robust schema. Key tables: `User`, `Store`, `Product`, `Order`, `OrderItem`, `Wallet`, `Transaction`, `Review`.

**Highlights**:
*   `User`: Base entity for Auth.
*   `Wallet`: Critical for the escrow system. Every User and Store has a Wallet.
*   `Order`: State machine pattern (PENDING -> ACCEPTED -> ASSIGNED -> OUT_FOR_DELIVERY -> COMPLETED).

### Security
*   **RBAC**: Middleware to enforce role access to routes.
*   **Data Access**: RLS-like logic in service layer (e.g., `getOrders` checks `session.userId`).
*   **Payments**: Signature verification for Mpesa callbacks.

## Implementation Plan
1.  **Setup**: Initialize Next.js project with Prisma.
2.  **Database**: Define `schema.prisma` and run migrations.
3.  **Auth**: Implement OTP login flow and Session handling.
4.  **Core Domain**: Create Stores and Products (Seed data).
5.  **Customer Flow**: UI for browsing and cart.
6.  **Ordering**: Checkout, Payment simulation, Order creation.
7.  **Fulfillment**: Store and Driver dashboards.

## Examples
*   **User Model**:
    ```prisma
    model User {
      id        String   @id @default(cuid())
      phone     String   @unique
      role      Role     @default(CUSTOMER) // CUSTOMER, DRIVER, STORE_ADMIN, SUPER_ADMIN
      name      String?
      wallet    Wallet?
      // ... relations
    }
    ```

## Trade-offs
*   **Polling vs Websockets**: Polling uses more bandwidth on the client but saves server complexity and cost. Acceptable for MVP.
*   **Map Quality**: OSM is free but Google Maps is better for address resolution. mitigating this by allowing "pin dropping" manual location fixes.
*   **Manual Payouts**: Automating generic B2C/B2B payouts requires expensive APIs or corporate accounts. Manual verification is safer and cheaper for startup phase.
