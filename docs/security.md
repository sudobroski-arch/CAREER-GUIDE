# Security Considerations

## 1. Authentication & Session Management
*   **HttpOnly Cookies**: Store JWTs in HttpOnly, Secure, SameSite=Strict cookies to prevent XSS attacks.
*   **OTP Protection**: 
    *   Rate limit OTP generation (e.g., 3 attempts per minute per IP/Phone).
    *   Expire OTPs after 5 minutes.
    *   Use cryptographic hash for storing OTPs in DB (optional, but good practice).
*   **RBAC Middleware**: Strictly enforce `Next.js Middleware` to check `user.role` before rendering Admin/Driver routes.

## 2. API Security
*   **Input Validation**: Use `Zod` schema validation for ALL API routes and Server Actions.
*   **Rate Limiting**: Use Vercel KV or Upstash (Free tier) to rate limit sensitive endpoints (`/api/auth/*`, `/api/payments/*`).
*   **Method Locking**: Ensure API routes only accept correct HTTP methods (POST, GET).

## 3. Financial Integrity
*   **Mpesa Callback Verification**: 
    *   Always verify the cryptographic signature provided by Safaricom in the callback header.
    *   Do not trust the payload blindly.
*   **Transactional Integrity**:
    *   Use `prisma.$transaction()` for all wallet operations (Credit one, Debit another) to ensure atomicity.
    *   Double-entry bookkeeping pattern in `Transaction` table.
*   **Idempotency**: Check for duplicate Mpesa transaction IDs before processing.

## 4. Data Privacy
*   **PII**: Minimize storage of sensitive customer data.
*   **Location**: Only store delivery location snapshots, do not track users continuously unless active.

## 5. Infrastructure
*   **Environment Variables**: API Keys (Africa's Talking, Mpesa) must be in `.env.local` and Vercel Environment Variables. NEVER commit to Git.
*   **Database**: Enable Row Level Security (RLS) policies if using Supabase, or enforce via Service Layer logic if using standard Prisma/Neon.
