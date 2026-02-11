# Deployment Guide (Vercel)

## Prerequisites
1.  **GitHub Account**: For source control.
2.  **Vercel Account**: For hosting (Hobby Tier).
3.  **Neon / Supabase Account**: For PostgreSQL (Free Tier).
4.  **Africa's Talking Account**: For SMS/OTP (Sandbox available).
5.  **Safaricom Daraja Account**: For Mpesa Sandbox.

## Step 1: Database Setup
1.  Create a new project in Neon/Supabase.
2.  Get the `DATABASE_URL` connection string.
3.  In your local terminal:
    ```bash
    npx prisma generate
    npx prisma db push
    # Or use migrations
    npx prisma migrate dev --name init
    ```

## Step 2: Vercel Setup
1.  Push code to a GitHub repository.
2.  Import project in Vercel.
3.  **Framework Preset**: Next.js.
4.  **Environment Variables**:
    *   `DATABASE_URL`: `postgres://...`
    *   `NEXTAUTH_SECRET`: Generate a random string.
    *   `MPESA_CONSUMER_KEY`: From Daraja.
    *   `MPESA_CONSUMER_SECRET`: From Daraja.
    *   `MPESA_PASSKEY`: From Daraja.
    *   `SMS_API_KEY`: Africa's Talking.
    *   `NEXT_PUBLIC_MAPS_API_KEY`: (If using Google, otherwise omit for Leaflet).

## Step 3: Cron Jobs (Optional)
If you need scheduled tasks (e.g., checking for stale orders):
1.  Create an API route `/api/cron/check-orders`.
2.  Add `vercel.json`:
    ```json
    {
      "crons": [
        {
          "path": "/api/cron/check-orders",
          "schedule": "*/10 * * * *"
        }
      ]
    }
    ```

## Step 4: Domain
*   Vercel provides a free `*.vercel.app` domain.
*   For production in Kenya, buy a `.co.ke` domain (~1000 KES/year) and map it in Vercel Settings.

## Post-Deployment
*   Create the first **Super Admin** manually by accessing the Database (Prisma Studio) and changing a registered user's role to `SUPER_ADMIN`.
*   Login as Super Admin and configure the initial Commission Rates.
