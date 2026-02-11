# GasChap - Gas Cylinder Delivery SaaS Platform

> **Production-Ready, Low-Cost, Vercel-Deployable Multi-Vendor Marketplace for Gas Cylinder Delivery in Kenya**

![Status](https://img.shields.io/badge/status-prototype-orange)
![Tech Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20Prisma%20%7C%20PostgreSQL-blue)

## 📋 Project Overview

GasChap is a comprehensive multi-vendor SaaS platform designed for gas cylinder delivery in Kenya. The system connects customers with local gas cylinder vendors, manages drivers and deliveries, and provides complete financial oversight through an escrow-based payment system.

### Key Features
- 🏪 **Multi-Vendor Marketplace**: Multiple gas stations can register and manage their operations
- 📱 **Mobile-First Design**: Optimized for low-end Android devices
- 💰 **Escrow-Based Payments**: Secure payment handling with M-PESA integration
- 🚚 **Real-Time Tracking**: Live order and driver location tracking
- 💳 **Wallet System**: Internal wallets for customers, stores, drivers, and platform
- 📊 **Comprehensive Analytics**: Business insights for stores and platform admins

## 🎯 User Roles

1. **Customer**: Browse stores, place orders, track deliveries, manage wallet
2. **Store Admin**: Manage inventory, orders, drivers, and store settings
3. **Driver**: Accept deliveries, navigate to customers, track earnings
4. **Super Admin**: Platform oversight, approvals, financial management

## 📁 Project Structure

```
Gas_chap/
├── prototypes/              # HTML prototypes for all interfaces
│   ├── customer-app.html
│   ├── store-dashboard.html
│   ├── driver-app.html
│   ├── admin-dashboard.html
│   └── ... (24 total pages)
├── prisma/
│   └── schema.prisma        # Complete database schema
├── docs/
│   ├── api-permissions.md   # API design & RBAC matrix
│   ├── payment-wallet-logic.md
│   ├── backend-config.md    # Store backend APIs
│   ├── driver-backend-config.md
│   ├── admin-backend-config.md
│   ├── security.md
│   └── deployment.md        # Vercel deployment guide
├── design-log/
│   └── 001-architecture.md  # System architecture
└── index.html               # Central navigation

```

## 🚀 Tech Stack

### Frontend
- **Framework**: Next.js 14+ (App Router, Server Components)
- **Styling**: Tailwind CSS
- **Charts**: Chart.js (for analytics)
- **Maps**: OpenStreetMap + Leaflet

### Backend
- **API**: Next.js API Routes / Server Actions
- **ORM**: Prisma
- **Database**: PostgreSQL (Neon/Supabase/Railway free tier)
- **Authentication**: Phone OTP via Africa's Talking + JWT

### Payments
- **Kenya**: M-PESA Daraja API, Airtel Money
- **Wallet**: Internal ledger-based system

### Deployment
- **Platform**: Vercel (zero-config)
- **CDN**: Automatic via Vercel Edge Network
- **Cost**: Free tier optimized (<$0/month for MVP)

## 📱 Prototypes

All user interfaces have been designed as high-fidelity HTML prototypes:

### Customer App (7 pages)
- Home & Store Listings
- Store Details (3 variants: Refill, New Cylinders, Accessories)
- Checkout Flow
- Order Tracking
- Order History
- Wallet & Transactions
- User Profile

### Store Admin Dashboard (8 pages)
- Main Dashboard with Sidebar
- Business Analytics (with charts)
- Driver Management
- Customer Insights & Reviews
- Inventory Management
- Orders Management
- Wallet & Payouts
- Store Settings (Theme Customization)

### Driver App (4 pages)
- Active Jobs Screen
- Earnings Dashboard
- Delivery History
- Driver Profile

### Super Admin (5+ pages)
- Platform Overview Dashboard
- Store Management & Approvals
- User & Driver Management
- Financial Transactions
- Payout Approvals
- Analytics & Reports
- Dispute Resolution
- System Settings

## 🗄️ Database Schema

The Prisma schema includes:
- **Users** with role-based access (Customer, Store Admin, Driver, Super Admin)
- **Stores** with geolocation and multi-vendor support
- **Products** (Gas cylinders and accessories)
- **Orders** with full lifecycle tracking
- **Wallets** for escrow-based payments
- **Transactions** with complete audit trail
- **Drivers** with store association
- **Reviews** and ratings system

See `prisma/schema.prisma` for complete schema.

## 🔐 Security Features

- Phone number OTP authentication
- JWT tokens in HttpOnly cookies
- Role-Based Access Control (RBAC)
- API rate limiting
- Input validation on all endpoints
- M-PESA callback verification
- Transactional database operations
- Audit logging for admin actions

## 💳 Payment Flow

1. Customer places order → M-PESA STK Push
2. Payment received → Platform escrow wallet
3. Order delivered → Funds distributed:
   - Store wallet (product cost)
   - Driver wallet (delivery fee)
   - Platform wallet (commission)
4. Stores/Drivers request payout → Admin approval → M-PESA B2C

## 🚂 Getting Started (Future Implementation)

```bash
# Clone the repository
git clone <repo-url>
cd Gas_chap

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Add your DATABASE_URL, MPESA credentials, etc.

# Run Prisma migrations
npx prisma migrate dev

# Start development server
npm run dev
```

Visit http://localhost:3000 to see the app.

## 📚 Documentation

- **[Architecture](design-log/001-architecture.md)**: System design and tech stack justification
- **[API Design](docs/api-permissions.md)**: Complete API endpoints and permissions matrix
- **[Payment Logic](docs/payment-wallet-logic.md)**: Escrow system and wallet mechanics
- **[Security](docs/security.md)**: Security best practices implementation
- **[Deployment](docs/deployment.md)**: Step-by-step Vercel deployment guide
- **[Backend Config - Store](docs/backend-config.md)**: Store admin API configuration
- **[Backend Config - Driver](docs/driver-backend-config.md)**: Driver API configuration
- **[Backend Config - Admin](docs/admin-backend-config.md)**: Super admin API configuration

## 🎨 Design Philosophy

- **Mobile-First**: Optimized for Kenyan users on low-end Android phones
- **Zero Burn**: Maximum use of free tiers and open-source tools
- **Maintainable**: Clean architecture for solo developer maintenance
- **Scalable**: Designed to grow from MVP to enterprise
- **Localized**: Built specifically for Kenya (M-PESA, Airtel Money, local UX patterns)

## 🌍 Deployment

The application is designed for one-click deployment on Vercel:

1. Push to GitHub repository
2. Connect to Vercel
3. Configure environment variables
4. Deploy

Total cost: **$0/month** on free tier for MVP (up to 100k requests/day)

## 📈 Roadmap

- [x] Phase 1: Architecture & Design
- [x] Phase 2: HTML Prototypes (All Interfaces)
- [x] Phase 3: Backend API Documentation
- [ ] Phase 4: Next.js Implementation
- [ ] Phase 5: M-PESA Integration
- [ ] Phase 6: Production Deployment
- [ ] Phase 7: PWA Features for Drivers
- [ ] Phase 8: Real-time with WebSockets

## 🤝 Contributing

This is a proprietary project. For inquiries, contact the development team.

## 📄 License

All rights reserved - Nano Banana Pro © 2024

---

**Built for Kenya 🇰🇪 | Powered by Next.js 🚀 | Zero Monthly Costs 💰**
