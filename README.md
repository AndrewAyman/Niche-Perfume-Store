<div align="center">

<br />

<img src="https://img.shields.io/badge/NICHE-Premium%20Fragrance%20Marketplace-C5A059?style=for-the-badge&labelColor=1A1A1A" alt="NICHE" />

<br /><br />

**A full-stack luxury fragrance marketplace built with Next.js 16, MongoDB, Stripe & NextAuth.**  
Multi-role platform for customers, sellers, and admins — with real-time cart, checkout, order tracking, and email verification.

<br />

[![Next.js](https://img.shields.io/badge/Next.js-16.2-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=flat-square&logo=stripe&logoColor=white)](https://stripe.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black?style=flat-square&logo=vercel)](https://vercel.com)

<br />

</div>

---

## ✨ Overview

**NICHE** is a premium niche fragrance marketplace where curated sellers list exclusive scents and customers discover their signature perfume. The platform supports the full e-commerce lifecycle — from browsing and carting to Stripe checkout and live order tracking — wrapped in a luxury editorial design aesthetic.

---

## 🖼️ Features at a Glance

| Area | Features |
|------|----------|
| 🛍️ **Shopping** | Fragrance gallery, search & sort, category filtering, product detail pages |
| 🛒 **Cart** | Persistent cart (localStorage), quantity controls, promo code discounts |
| 💳 **Checkout** | Multi-step flow — Shipping → Payment → Review, Stripe card payments, COD & wallet support |
| 📦 **Orders** | Order history, detailed order view, visual status tracker |
| 🔐 **Auth** | Email/password registration with email verification, Google OAuth, JWT sessions |
| 👤 **Customer** | Profile management, order history, saved payment methods |
| 🏪 **Seller** | Product management (CRUD), earnings dashboard, registration & approval flow |
| 🛠️ **Admin** | User management, banner management, promo code generator, seller approval |
| 📧 **Email** | Transactional emails via Resend (verification, order confirmation) |

---

## 🗂️ Project Structure

```
src/
├── app/
│   ├── (pages)
│   │   ├── page.tsx                  # Home — hero + featured products
│   │   ├── discover/                 # Full fragrance gallery with search & sort
│   │   ├── products/[id]/            # Product detail page
│   │   ├── categories/[slug]/        # Browse by category
│   │   ├── cart/                     # Shopping cart
│   │   ├── checkout/                 # Multi-step checkout
│   │   ├── orders/                   # Order history + detail
│   │   ├── auth/                     # Login, register, verify
│   │   ├── seller/                   # Seller dashboard, products, earnings
│   │   └── admin/                    # Admin panel (users, banners, promos)
│   └── api/
│       ├── products/                 # GET (search/filter/sort), POST, PATCH, DELETE
│       ├── orders/                   # GET (by user), POST (COD/wallet)
│       ├── checkout/session/         # Stripe Checkout session creation
│       ├── webhooks/stripe/          # Stripe webhook handler
│       ├── auth/                     # NextAuth + register + email verify
│       ├── seller/                   # Seller products & earnings
│       ├── admin/                    # Admin user, banner & promo management
│       ├── categories/               # Category listing
│       └── promo/                    # Promo code validation
├── components/
│   ├── layout/Navbar.tsx
│   ├── cart/                         # CartItem, CartSummary, PromoCode
│   ├── checkout/                     # ShippingForm, PaymentSelector, OrderSummary
│   ├── orders/                       # OrderCard, OrderTracker
│   ├── FeaturedProductCard.tsx       # Client card with image fallback
│   ├── ProductImage.tsx              # Client image with error handling
│   └── AddToCartButton.tsx
├── context/
│   └── CartContext.tsx               # Global cart state with useReducer
├── models/                           # Mongoose schemas (User, Product, Order, ...)
├── lib/                              # mongodb, auth, stripe, resend
├── types/                            # TypeScript interfaces
└── middleware.ts                     # Route protection by role
```

---

## 🔐 User Roles

```
customer  →  Browse, cart, checkout, orders, profile
seller    →  All customer features + product management + earnings (requires admin approval)
admin     →  All features + user management + banners + promo codes
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router, Server Components, Turbopack) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS v4 + DaisyUI |
| Database | MongoDB Atlas + Mongoose 9 |
| Auth | NextAuth v5 (Credentials + Google OAuth) |
| Payments | Stripe (Checkout Sessions + Webhooks) |
| Email | Resend |
| Forms | React Hook Form + Zod |
| Icons | Lucide React |
| Deployment | Vercel |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- A MongoDB Atlas cluster
- Stripe account (test mode)
- Google Cloud OAuth credentials
- Resend account

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/niche-marketplace.git
cd niche-marketplace
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

```bash
cp .env.local.example .env.local
```

Fill in your `.env.local`:

```env
# Database
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/niche

# Auth
AUTH_SECRET=your-random-32-char-secret
AUTH_URL=http://localhost:3000
AUTH_GOOGLE_ID=your-google-client-id
AUTH_GOOGLE_SECRET=your-google-client-secret

# Email
RESEND_API_KEY=re_your_resend_key

# Stripe
STRIPE_SECRET_KEY=sk_test_your_key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 🌐 Deployment (Vercel)

1. Push your code to a GitHub repository
2. Import the project at [vercel.com/new](https://vercel.com/new)
3. Add all environment variables from `.env.local` into Vercel's dashboard
4. Update `AUTH_URL` and `NEXT_PUBLIC_BASE_URL` to your Vercel domain
5. In MongoDB Atlas → Network Access → allow `0.0.0.0/0`
6. In Google Console → add your Vercel domain to authorized redirect URIs
7. In Stripe → create a webhook endpoint pointing to `/api/webhooks/stripe`
8. Deploy ✓

---

## 📡 API Reference

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/api/products` | List products (search, filter, sort) | Public |
| POST | `/api/products` | Create product | Seller / Admin |
| PATCH | `/api/products/:id` | Update product | Owner Seller |
| DELETE | `/api/products/:id` | Delete product | Owner Seller |
| GET | `/api/orders` | Get user orders | Customer |
| POST | `/api/orders` | Place COD / wallet order | Customer |
| POST | `/api/checkout/session` | Create Stripe session | Customer |
| POST | `/api/webhooks/stripe` | Stripe event handler | Stripe |
| GET | `/api/categories` | List all categories | Public |
| POST | `/api/promo` | Validate promo code | Customer |
| GET | `/api/seller/products` | Seller's own products | Seller |
| GET | `/api/seller/earnings` | Seller earnings stats | Seller |
| GET | `/api/admin/users` | All users | Admin |
| PATCH | `/api/admin/users/:id` | Update user role/status | Admin |

---

## 🗺️ Roadmap

- [ ] Fragrance quiz / scent matcher
- [ ] Wishlist / saved items
- [ ] Product reviews & ratings
- [ ] Real-time order tracking via Pusher
- [ ] Seller analytics dashboard
- [ ] Mobile app (React Native)

---

## 📄 License

This project is for educational and portfolio purposes.

---

<div align="center">

Built with ♥ using **Next.js**, **MongoDB**, and **Stripe**

</div>
