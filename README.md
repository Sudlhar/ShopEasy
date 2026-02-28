# 🛍️ ShopEasy — AI-Powered Fashion E-Commerce Platform

> A feature-rich, full-stack e-commerce platform built with the MERN stack, featuring an AI styling chatbot, real-time flash sales, a product leaderboard, advanced filtering, and a complete admin dashboard.

![ShopEasy Banner](https://images.unsplash.com/photo-1542272604-787c3835535d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Pages & Components](#pages--components)
- [Admin Guide](#admin-guide)
- [AI Features](#ai-features)

---

## Overview

**ShopEasy** is a modern, production-ready fashion e-commerce store. It includes everything you'd expect from a real online storefront — product browsing, cart management, checkout, order tracking, and payment processing — plus advanced AI-driven features like a personal styling chatbot powered by **Google Gemini** and intelligent product recommendations.

The platform is split into two independent servers:
- **Backend** — Node.js/Express REST API with MongoDB
- **Frontend** — React (Vite) SPA with Tailwind CSS and Framer Motion animations

---

## ✨ Features

### 🛒 Shopping Experience
- **Hero Carousel** — Auto-rotating slide show with seasonal campaign visuals
- **Category Navigation** — Quick filter icons for T-Shirts, Jackets, Shirts, Jeans, Bags, Shoes, Watches, Caps
- **Trending Now** — Grid of top-rated products based on community reviews
- **Flash Sale Section** — Interactive carousel with left/right arrow navigation, smooth animations, and a live countdown timer. Items automatically display a **20% OFF** badge with the original price crossed out and the discounted price highlighted in red
- **Masonry Product Grid** — Pinterest-style staggered grid for the full product catalog
- **Infinite Scroll** — Products load automatically as the user scrolls, with skeleton loading states
- **Product Detail Page** — Full product info, image, rating, stock status, and Add to Cart
- **Cart & Checkout** — Live quantity controls, INR price calculation with tax, and Razorpay payment integration
- **Dark / Light Mode** — Full theme toggle preserved across sessions

### 🔍 Search & Filtering
- **Keyword Search** — Real-time search that queries the backend and updates the URL
- **Advanced Filter Sidebar** — Filter by minimum price, maximum price, and brand name with an Apply/Clear workflow
- **Category Filter** — Click any category icon to instantly filter the entire product grid

### 🏆 Leaderboard
- Dedicated `/leaderboard` page accessible via the "View Leaderboard" link
- **Podium layout** for the top 3 products (Gold 🥇, Silver 🥈, Bronze 🥉)
- "Top Contenders" ranked list for positions #4–#20, sorted by rating and review count

### 🤖 AI Styling Chatbot (Gemini)
- Floating **Style AI** button on every page (sparkle icon, bottom-right corner)
- Powered by **Google Gemini 2.0 Flash** via a secure backend proxy
- System-prompted to act as a dedicated ShopEasy fashion advisor
- Supports **multi-turn conversations** (full history sent to Gemini each turn)
- **Quick prompt pills** to get started instantly ("Outfit for a beach trip?", "What's trending this season?", etc.)
- Animated **typing indicator** while the AI is generating
- Graceful error handling for rate limits and connectivity issues

### 👤 Authentication
- JWT-based auth with **Access Token + Refresh Token** rotation
- **Google OAuth** login via Google Identity Services
- Persistent login sessions across page refreshes
- Protected routes for Dashboard, Admin, Checkout

### 📦 Order Management
- Users can view all their past orders in **My Dashboard**
- Orders display status: **Pending → Dispatched → Delivered**
- Admin can mark orders as **Dispatched** or **Delivered** from the admin panel
- Delivered orders are automatically removed from the admin queue

### 🔧 Admin Dashboard
- Full **product management** — view, create, edit (name, price, image, category, brand, stock), and delete products
- Set **Out of Stock** flag directly from the dashboard
- View all **active orders** with customer info, order totals, and status controls
- Upload product images via URL

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Vite, Tailwind CSS, Framer Motion |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose ODM) |
| **Authentication** | JWT (Access + Refresh), Google OAuth 2.0 |
| **AI** | Google Gemini 2.0 Flash (`@google/generative-ai`) |
| **Payments** | Razorpay |
| **Icons** | Lucide React |
| **State Management** | Redux Toolkit |
| **HTTP Client** | Axios (with interceptors for auto token refresh) |
| **Animations** | Framer Motion, CSS transitions |

---

## 📁 Project Structure

```
ShopEasy Project/
├── README.md
└── ShopEasy/
    ├── backend/
    │   ├── .env                        # Environment variables
    │   ├── package.json
    │   └── src/
    │       ├── index.js                # Express server entry point
    │       ├── seed.js                 # Database seeder script
    │       ├── controllers/
    │       │   ├── aiController.js     # Gemini AI + recommendations
    │       │   ├── authController.js   # Login, register, Google OAuth
    │       │   ├── orderController.js  # Order CRUD + dispatch/deliver
    │       │   ├── paymentController.js# Razorpay integration
    │       │   └── productController.js# Product CRUD + filtering
    │       ├── middleware/
    │       │   └── authMiddleware.js   # JWT verify middleware
    │       ├── models/
    │       │   ├── Order.js
    │       │   ├── Product.js
    │       │   └── User.js
    │       └── routes/
    │           ├── aiRoutes.js         # /api/ai/*
    │           ├── authRoutes.js       # /api/auth/*
    │           ├── orderRoutes.js      # /api/orders/*
    │           ├── paymentRoutes.js    # /api/payment/*
    │           └── productRoutes.js    # /api/products/*
    └── frontend/
        ├── index.html
        ├── package.json
        ├── vite.config.js
        └── src/
            ├── App.jsx                 # Routes + global ChatBot mount
            ├── main.jsx
            ├── index.css               # Design system / global styles
            ├── components/
            │   ├── ChatBot.jsx         # AI Styling chatbot widget
            │   ├── Navbar.jsx
            │   ├── ProductCard.jsx     # Reusable card (supports isFlashSale prop)
            │   └── SkeletonCard.jsx
            ├── context/
            │   └── ThemeContext.jsx    # Dark/light mode state
            ├── features/
            │   ├── auth/               # Redux slice for user auth
            │   ├── cart/               # Redux slice for cart
            │   └── store.js
            ├── pages/
            │   ├── AdminDashboard.jsx  # Admin panel (products + orders)
            │   ├── Cart.jsx
            │   ├── Checkout.jsx
            │   ├── Dashboard.jsx       # User order history
            │   ├── Home.jsx            # Main storefront page
            │   ├── Leaderboard.jsx     # Top products page
            │   ├── Login.jsx
            │   ├── PaymentSuccess.jsx
            │   ├── ProductDetail.jsx
            │   └── Register.jsx
            └── services/
                └── api.js              # Axios instance + all API functions
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (or local MongoDB)
- Google Gemini API key ([Get one free](https://aistudio.google.com/app/apikey))
- Razorpay account (for payments)

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd "ShopEasy Project/ShopEasy"
```

### 2. Setup Backend
```bash
cd backend
npm install
# Copy and fill in the .env file (see Environment Variables below)
npm run dev
# Backend → http://localhost:5000
```

### 3. Seed the Database (optional)
```bash
cd backend
node src/seed.js
```

### 4. Setup Frontend
```bash
cd frontend
npm install
npm run dev
# Frontend → http://localhost:5173
```

---

## 🔐 Environment Variables

Create a `.env` file in the `backend/` directory:

```env
NODE_ENV=development
PORT=5000

# MongoDB
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/shopeasy

# JWT Secrets (use long random strings)
JWT_ACCESS_SECRET=<your-access-secret>
JWT_REFRESH_SECRET=<your-refresh-secret>

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# Google OAuth
GOOGLE_CLIENT_ID=<your-google-client-id>
GOOGLE_CLIENT_SECRET=<your-google-client-secret>

# Gemini AI
GEMINI_API_KEY=<your-gemini-api-key>

# Razorpay Payments
RAZORPAY_KEY_ID=<your-razorpay-key-id>
RAZORPAY_KEY_SECRET=<your-razorpay-key-secret>
```

---

## 📡 API Reference

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `POST` | `/api/auth/register` | Public | Register a new user |
| `POST` | `/api/auth/login` | Public | Login with email/password |
| `POST` | `/api/auth/google` | Public | Login with Google OAuth |
| `GET` | `/api/auth/me` | Private | Get current user profile |
| `GET` | `/api/auth/logout` | Private | Logout and clear cookies |
| `GET` | `/api/products` | Public | Get products (supports `keyword`, `category`, `minPrice`, `maxPrice`, `brand`, `pageNumber`) |
| `GET` | `/api/products/:id` | Public | Get single product by ID |
| `POST` | `/api/products` | Admin | Create a new product |
| `PUT` | `/api/products/:id` | Admin | Update a product |
| `DELETE` | `/api/products/:id` | Admin | Delete a product |
| `POST` | `/api/orders` | Private | Place a new order |
| `GET` | `/api/orders/myorders` | Private | Get logged-in user's orders |
| `GET` | `/api/orders` | Admin | Get all orders |
| `PUT` | `/api/orders/:id/dispatch` | Admin | Mark order as dispatched |
| `PUT` | `/api/orders/:id/deliver` | Admin | Mark order as delivered |
| `POST` | `/api/ai/chat` | Public | Chat with Gemini AI stylist |
| `POST` | `/api/payment/create-order` | Private | Create Razorpay payment order |
| `POST` | `/api/payment/verify` | Private | Verify Razorpay payment signature |

---

## 🖥️ Pages & Components

| Page | Route | Description |
|------|-------|-------------|
| Home | `/` | Hero slider, categories, trending, flash sale, all products |
| Product Detail | `/product/:id` | Full product view with Add to Cart |
| Cart | `/cart` | Cart items, quantity controls, order summary |
| Checkout | `/checkout` | Address + Razorpay payment |
| Payment Success | `/payment-success` | Order confirmation |
| Login | `/login` | Email/password + Google OAuth |
| Register | `/register` | New account creation |
| Dashboard | `/dashboard` | User's order history and status |
| Leaderboard | `/leaderboard` | Top-rated products with podium ranking |
| Admin | `/admin` | Admin-only product and order management |

---

## 🔑 Admin Guide

To log in as an admin, use an account with `isAdmin: true` in the database (set via MongoDB directly or via the seed script).

**Admin capabilities:**
- ➕ Add new products with name, price, image URL, category, brand, and stock quantity
- ✏️ Edit any existing product inline
- 🗑️ Delete products
- ✅ Mark products as Out of Stock
- 📦 View all customer orders
- 🚚 Mark orders as **Dispatched**
- ✔️ Mark orders as **Delivered** (removes from dashboard)

---

## 🤖 AI Features

### Style AI Chatbot
The floating **Style AI** widget (sparkle ✨ icon, bottom-right) is powered by **Google Gemini 2.0 Flash**. It's system-prompted to act as ShopEasy's personal fashion advisor — it knows the store's catalog categories and gives outfit, color, and occasion-based styling advice.

The API key is stored exclusively on the backend and never exposed to the client.

**Rate limits (free tier):** 1,500 requests/day on `gemini-2.0-flash`.

---

## 📸 Screenshots

| Home Page | Flash Sale | Leaderboard | Style AI |
|-----------|-----------|-------------|----------|
| Hero + Category grid | Interactive arrow carousel with discounts | Community-ranked top products | AI fashion advisor chatbot |

---

## 📄 License

MIT License — feel free to use this project for learning or as a template for your own e-commerce platform.
