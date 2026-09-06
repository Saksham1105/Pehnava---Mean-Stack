# Pehnava RJ01 — Fashion Brand & Store Showcase

> Premium informational fashion website for **Pehnava RJ01**, Ajmer, Rajasthan, built as a brand showcase and digital lookbook with WhatsApp enquiries and store-visit discovery.

[![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

## 👨‍💻 Made By

**Saksham Raj Singh Chauhan**  
Computer Science & Engineering — AI & ML  
GitHub: [@Saksham1105](https://github.com/Saksham1105)

## Live Website

**Visit the deployed Pehnava RJ01 website:**

👉 **https://pehnava.mazrik.in/**

## Overview

Pehnava RJ01 is a premium, responsive **fashion brand and store showcase website** designed to present the brand, collections, lookbook, Instagram presence, physical store information, and WhatsApp enquiry experience.

The current website is intentionally **informational/showcase only**. Its primary customer journey is:

**Discover → Explore Collections → Browse Looks → Enquire on WhatsApp → Visit Store**

This release is **not an e-commerce application**.

### Current Scope

The website does **not** include:

- Shopping cart
- Checkout
- Online payments
- Customer authentication/accounts
- Wishlist
- Inventory management
- Order management
- Coupons
- Shipping/delivery workflows
- Admin dashboard

Any future commerce functionality should be treated as a separate development phase based on client requirements.

---

## Technology Stack

### Frontend

- **Angular 20**
- **TypeScript**
- **Tailwind CSS v4**
- Standalone Angular components
- Responsive mobile-first UI
- Custom Pehnava design tokens

### Backend

- **Node.js**
- **Express.js**
- **TypeScript**
- REST API
- Centralized error handling

### Database

- **MongoDB**
- **Mongoose**

### Supporting Technologies

- Google Fonts — **Bodoni Moda** and **Manrope**
- IntersectionObserver-based reveal behavior
- CSS-based visual transitions/marquees where implemented
- WhatsApp deep links and enquiry composer
- Google Maps directions

---

## Architecture

```text
┌──────────────────────────────┐
│         Angular 20           │
│                              │
│ Pages / Components / UI      │
│ Services / Modals / Filters  │
└──────────────┬───────────────┘
               │ HTTP
               ▼
┌──────────────────────────────┐
│       Express.js API         │
│                              │
│ Routes → Controllers → Models│
└──────────────┬───────────────┘
               │ Mongoose
               ▼
┌──────────────────────────────┐
│           MongoDB            │
│                              │
│ Collections / Looks / Store  │
└──────────────────────────────┘
```

The frontend can use fallback catalog/store data when the API is temporarily unavailable during development.

---

## Angular Component Architecture

The interface is split into reusable standalone components.

| Component | Purpose |
|---|---|
| `BrandLogoComponent` | Reusable Pehnava branding/logo variants |
| `NavbarComponent` | Sticky desktop navigation and mobile drawer |
| `HeroComponent` | Editorial hero section and primary CTAs |
| `IntroSectionComponent` | Brand philosophy and boutique highlights |
| `EditorialEditsComponent` | Her Edit / His Edit campaign panels |
| `FeaturedLooksComponent` | Lookbook grid and category filters |
| `WhatsAppSectionComponent` | WhatsApp enquiry experience and quick prompts |
| `WhyPehnavaComponent` | Boutique value propositions |
| `CustomerReviewsComponent` | Customer review showcase |
| `InstagramSectionComponent` | Instagram showcase grid |
| `AboutSectionComponent` | Brand story and store identity |
| `VisitUsComponent` | Store address, hours and directions |
| `FooterComponent` | Footer navigation and contact information |
| `FloatingWhatsAppComponent` | Persistent WhatsApp CTA |
| `WhatsAppModalComponent` | Enquiry composer modal |
| `LookModalComponent` | Lookbook quick-view modal |

---

## Key Features

### Fashion Lookbook

- Responsive lookbook gallery
- Category filtering
- Women / Men editorial sections
- Quick-view experience
- Look-specific WhatsApp enquiry

Supported filters include:

- All Looks
- Women
- Men
- Ethnic Wear
- Occasion Wear
- New Arrivals

### WhatsApp Enquiries

WhatsApp is the primary enquiry channel for the current informational experience.

- Preset enquiry prompts
- Custom message composer
- Direct WhatsApp launch when configured
- Look-specific enquiry messages
- Safe placeholder handling until the live business number is configured

> **Production note:** the real business WhatsApp number must be verified/configured before launch if it is not already present in the deployment configuration.

### Store Information

The website includes:

- Physical store address
- Store-visit CTA
- Google Maps directions
- Ajmer-focused location messaging

Store hours should be verified with the business owner before being treated as production data.

---

## Visual Design System

### Typography

- **Bodoni Moda** — editorial headings and brand presentation
- **Manrope** — body copy, navigation and interface text

### Palette

- Warm Cream — `#F8F4EE`
- Warm Sand — `#EDE3D6`
- Deep Burgundy — `#641F2B`
- Pehnava Accent Red — `#C92825`
- Deep Charcoal — `#24201F`
- Warm Taupe — `#756B63`
- Subtle Divider — `#E2D7CA`
- Muted Antique Gold — `#B08A55`

The visual direction is intentionally **light, editorial, premium and approachable**, rather than dark luxury or e-commerce-oriented.

### Branding

The header uses a primary **Pehnava** wordmark alongside the official PEHNAVA logo asset. The logo is kept as a supporting brand signature rather than a dominant navbar block.

---

## Responsive & UX Principles

The site is designed mobile-first across modern desktop, tablet and phone widths.

Key UX considerations include:

- Native browser scrolling
- Lightweight motion and transitions
- Responsive navigation drawer
- Touch-friendly controls
- Horizontal overflow prevention
- Modal body-scroll locking
- Accessible dialog interactions
- Reduced-motion support where implemented
- Stable image containers to reduce layout shift

---

## Backend API

Base API during local development:

```text
http://localhost:5000/api
```

### Health

```http
GET /api/health
```

### Products / Looks

```http
GET /api/products
GET /api/products/:id
```

### Collections

```http
GET /api/collections
```

### Store

```http
GET /api/store
```

These endpoints support the informational catalog/store experience and are not part of an e-commerce checkout or order-management system.

---

## Project Structure

```text
Pehnava---Mean-Stack/
│
├── src/
│   ├── app/
│   │   ├── components/
│   │   ├── models/
│   │   ├── services/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   └── app.component.css
│   ├── index.html
│   ├── main.ts
│   └── styles.css
│
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── seed.ts
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
│
├── angular.json
├── package.json
├── proxy.conf.json
├── tsconfig.json
├── tsconfig.app.json
├── wrangler.jsonc
├── .env.example
└── README.md
```

---

## Local Development

### Prerequisites

- Node.js 20+
- npm
- MongoDB (local instance or hosted deployment)

### Install frontend dependencies

```bash
npm install
```

### Install backend dependencies

```bash
npm --prefix server install
```

### Configure environment variables

Use the provided example environment files as templates.

```text
.env.example
server/.env.example
```

Never commit real credentials or secrets.

### Start the Express API

```bash
npm run server
```

The backend uses the configured API port (5000 in the current local setup).

### Start Angular

In another terminal:

```bash
npm start
```

Open:

```text
http://localhost:4200
```

The Angular development configuration proxies `/api/*` requests to the Express backend.

---

## Database Seeding

The backend includes a seed script for the informational catalog/store data.

```bash
npm --prefix server run seed
```

The seed populates the data needed for the current showcase experience, including store, collection and lookbook information.

---

## Deployment

The current live website is available at:

**https://pehnava.mazrik.in/**

Deployment-specific infrastructure/configuration should follow the hosting environment represented by the current production setup. Do not assume that the public domain implies a particular backend hosting architecture.

---

## Verification & QA

The current project has been through responsive, interaction, accessibility and stability refinement for its informational scope.

Before production changes are considered complete, verify locally with:

```bash
npm run build
```

and test the live site across desktop, tablet and mobile breakpoints.

Recommended mobile checks include:

- 360–430px viewport widths
- Mobile navigation drawer
- Lookbook filters
- Look quick-view modal
- WhatsApp composer
- Floating WhatsApp control
- Horizontal overflow
- Touch target sizing
- Image loading and layout stability

---

## Production Checklist

Before final production handoff, confirm with the business owner:

- Real WhatsApp number
- Store hours
- Exact business/address wording
- Final business description
- Actual Pehnava photography and approved visual assets
- Final lookbook/category content

Do not publish unverified business information or fabricated product specifications.

---

## Current Release Status

**Status: ✅ Informational showcase release**

The current release is intentionally focused on brand presentation, lookbook discovery, WhatsApp enquiries and physical-store visits.

> **Live website:** https://pehnava.mazrik.in/

E-commerce functionality is intentionally excluded from this release and should only be added as a separate development phase if requested by the client.

---

## License

This project is developed for **Pehnava RJ01 / Pahnave Wale Bhaiya, Ajmer**.

Project-specific branding, business content, images, and assets remain subject to the rights and permissions applicable to the client and their respective owners.
