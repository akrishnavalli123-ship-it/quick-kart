# QuickCart - Quick Commerce Grocery Website

A full-featured quick commerce grocery delivery platform built with Next.js 14, TypeScript, and Tailwind CSS.

## Features

- **User Authentication** - Login, register with JWT-based auth
- **Product Listing** - Browse products with search and category filters
- **Cart System** - Add/remove items, persist in localStorage
- **Checkout** - Place orders with delivery address
- **Admin Dashboard** - Manage products and orders
- **Order Tracking** - Visual status tracking (Pending → Confirmed → Shipped → Delivered)
- **Analytics** - Revenue charts, top products, order stats

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Demo Credentials

- **Admin**: Use `/admin/login` with admin@grocer.com / admin123 (separate login)
- **Customer**: Register or use social login (Google, Facebook, Twitter)

### Social Login Setup

Add OAuth credentials to `.env.local`:

```
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
FACEBOOK_CLIENT_ID=...
FACEBOOK_CLIENT_SECRET=...
TWITTER_CLIENT_ID=...
TWITTER_CLIENT_SECRET=...
NEXTAUTH_SECRET=your-secret
NEXTAUTH_URL=http://localhost:3000
```

## Project Structure

```
src/
├── app/           # Next.js App Router pages
├── components/    # React components
├── lib/           # Utilities, auth, database
└── ...
```

## Tech Stack

- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Jose** - JWT handling
- **bcryptjs** - Password hashing

## Notes

- Data is stored in-memory (resets on server restart)
- For production, replace with a proper database (PostgreSQL, MongoDB, etc.)
