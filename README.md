# Showroom Velocidade 🚗

> 🇺🇸 English | [🇧🇷 Português](./README.pt-BR.md)

> [!IMPORTANT]
> **Note:** The source code for this project is closed-source as it is a proprietary commercial SaaS product developed in partnership. This repository serves as an **architectural case study**.

![Next.js](https://img.shields.io/badge/Framework-Next.js_14-black.svg)
![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6.svg)
![Status](https://img.shields.io/badge/Status-Commercial_SaaS-brightgreen.svg)
![Model](https://img.shields.io/badge/Model-WaaS_(Website_as_a_Service)-blue.svg)

---

## Overview

**Showroom Velocidade** is a commercial SaaS platform built as a **Website-as-a-Service (WaaS)** product targeted at vehicle dealerships. The product solves a concrete market gap: small and mid-sized dealerships in Brazil lack affordable, performant digital infrastructure to compete with large automotive retail networks. Each dealership receives a fully branded, high-performance digital storefront managed from a shared, multi-tenant admin backend.

---

## Business Challenges

### 1. Inventory Catalog Management

Dealerships manage heterogeneous vehicle inventories — multiple makes, models, years, trim levels, and financing configurations — that change frequently. The core challenge was building a **catalog system flexible enough to handle any vehicle type** while remaining simple enough for non-technical dealership staff to operate.

**Problem:** Staff had been manually updating static HTML pages or relying on third-party classified platforms (with high commission fees) to list vehicles.

**Solution:** A structured admin panel with dynamic fields and image management, allowing staff to publish, update, or remove listings in under 60 seconds.

---

### 2. Lead Generation & WhatsApp Automation

In the Brazilian automotive retail context, **WhatsApp is the primary conversion channel**. Dealerships receive most purchase intents via direct messaging, not form submissions. The system needed to reduce friction between a prospect viewing a vehicle online and initiating contact.

**Problem:** Generic "Contact us" forms have low conversion rates. Prospects abandon the flow before reaching the sales team.

**Solution:** Every vehicle listing generates a **pre-filled, context-aware WhatsApp deep link** — containing the vehicle name, year, and price — so the prospect opens a conversation with the exact query pre-written. Measured friction: zero form fields for the user.

---

### 3. Performance as a Commercial Requirement

SEO ranking and page speed directly impact lead volume for local search queries ("*concessionária [cidade]*"). A slow site is a business liability.

**Problem:** Template-based website builders (Wix, Shopify themes) deliver Lighthouse scores of 40–60 on mobile. This is unacceptable for SEO-competitive markets.

**Solution:** Achieve **100/100 Lighthouse score on mobile** through:
- Static Site Generation (SSG) for all public-facing pages
- Image optimization via `next/image` with WebP and AVIF delivery
- Zero client-side JavaScript on listing pages (server-rendered, hydration-free)
- CDN edge caching for all static assets

---

### 4. Multi-Tenant SaaS Architecture

The product serves multiple dealerships from a single deployment. Each tenant gets an isolated data namespace, custom domain support, and independent branding (logo, color palette, business hours).

**Problem:** Managing N separate deployments for N clients is operationally unsustainable.

**Solution:** A **shared infrastructure, isolated data** model using a multi-tenant database schema with row-level tenant isolation, combined with a configuration-driven theming system so each client's storefront is visually distinct without code duplication.

---

## Technical Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SHOWROOM VELOCIDADE                          │
│                     Multi-Tenant SaaS Platform                      │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                   PUBLIC STOREFRONT LAYER                    │  │
│  │                                                              │  │
│  │   Next.js 14 (App Router)  ──────────────────────────────►  │  │
│  │   Static Site Generation (SSG)                               │  │
│  │   ├── /[slug]/             ← Dealership home (tenant-aware)  │  │
│  │   ├── /[slug]/vehicles/    ← Vehicle catalog (SSG + ISR)     │  │
│  │   └── /[slug]/vehicles/[id]← Listing detail + WhatsApp CTA  │  │
│  │                                                              │  │
│  │   Lighthouse: 100 / 100 / 100 / 100 (mobile)                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                      │
│                      API Routes (Next.js)                           │
│                              │                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                     ADMIN PANEL LAYER                        │  │
│  │                                                              │  │
│  │   Role-based access (Dealership Manager / Staff)             │  │
│  │   ├── Vehicle CRUD  (publish, edit, archive)                 │  │
│  │   ├── Image upload  (multi-image, automatic WebP conversion) │  │
│  │   └── Tenant config (branding, contact, business hours)      │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                      DATA LAYER                              │  │
│  │                                                              │  │
│  │   PostgreSQL (multi-tenant, row-level isolation)             │  │
│  │   ├── tenants          ← One row per dealership client       │  │
│  │   ├── vehicles         ← tenant_id FK + full catalog schema  │  │
│  │   └── media_assets     ← CDN URLs per vehicle                │  │
│  │                                                              │  │
│  │   Object Storage       ← Vehicle photos (WebP/AVIF)          │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 14 (App Router) | SSG + ISR for maximum Lighthouse score |
| **Language** | TypeScript | End-to-end type safety across frontend and API |
| **Styling** | Tailwind CSS | Utility-first, configuration-driven multi-tenant theming |
| **Database** | PostgreSQL | Row-level tenant isolation, relational vehicle catalog |
| **Storage** | Object Storage (CDN) | Vehicle images served from edge, zero origin load |
| **Deployment** | Vercel / Custom VPS | Edge functions for API routes, global CDN for statics |

---

## Key Technical Decisions

### Static Generation Over Server-Side Rendering

All public vehicle listing pages are statically generated at build time and revalidated via **Incremental Static Regeneration (ISR)**. This means every page hit from a search engine crawler or prospective buyer serves a pre-built HTML file — no database query, no server compute, sub-100ms TTFB globally.

### WhatsApp Deep Link Generation

Each vehicle detail page generates a parameterised WhatsApp link at render time:

```
https://wa.me/[PHONE]?text=Olá, tenho interesse no [YEAR] [MAKE] [MODEL] por R$ [PRICE]
```

This pattern eliminates the traditional form → email → response latency cycle, connecting prospects directly to the sales team's WhatsApp inbox with a pre-qualified message.

### Multi-Tenant Theming System

Rather than deploying separate Next.js instances per tenant, the platform uses a **configuration object injected at request time** based on the incoming subdomain or custom domain. CSS variables, logos, and metadata are resolved from the tenant config, making the same codebase render entirely different visual identities.

---

## Business Metrics (Anonymized)

| Metric | Result |
|---|---|
| **Lighthouse Mobile Score** | 100 / 100 / 100 / 100 |
| **Avg. time-to-publish a new vehicle** | < 60 seconds |
| **Lead channel** | WhatsApp (primary), Direct call (secondary) |
| **Infrastructure model** | Multi-tenant (shared infra, isolated data) |

---

*Developed in commercial partnership by Pedro Leanza. All source code is proprietary.*
