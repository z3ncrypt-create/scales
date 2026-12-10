<div align="center">

# Scales

**Lightweight, secure, and zero-cost product catalogue with WhatsApp ordering and offline exports.**

[![License: MIT with Attribution](https://img.shields.io/badge/License-MIT%20with%20Attribution-blue.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Auth-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Developed by Zencrypt](https://img.shields.io/badge/Developed%20by-Zencrypt-0f172a?style=flat&logo=shield)](https://zencrypt.in)

[Download Release (ZIP)](#download-scales) • [Requirements & Setup](REQUIREMENTS_AND_SETUP.md) • [Hosting Guide](HOSTING_GUIDE.md) • [License](#license)

</div>

---

## Overview

Scales is an **open-source e-commerce website and product catalogue platform** by Zencrypt, designed for startups, e-commerce brands, and business developers.

It functions as a lightweight, **self-hosted digital product storefront** equipped with an integrated **WhatsApp ordering system for small businesses**. It provides two ways to showcase inventory and receive customer orders without recurring monthly platform fees:

* **Live Web Storefront**: A mobile-optimized online catalogue connected to Supabase. Customers browse your products, search inventory, and submit orders directly to your WhatsApp with pre-filled product details.
* **Offline HTML Catalogue**: Export your full catalogue into a single self-contained HTML file with embedded images. Distribute it over WhatsApp or host it statically with zero bandwidth cost.

---

## Download Scales

Scales is distributed as a clean, ready-to-deploy release package:

**[Download Latest Release: `scales-v1.1.0.zip`](https://github.com/z3ncrypt-create/scales/releases/latest)**

Unzip the package, configure your Supabase database keys, and launch.

---

## Core Features

* **Customer Storefront (`/`)**:
  - Mobile-first catalogue interface with home-screen install icon support.
  - Category navigation, live search, and image carousels.
  - Optional product pricing (products without a fixed price hide the price tag and invite direct WhatsApp inquiries).
  - Direct WhatsApp ordering button routing orders straight to your phone.
* **Admin Dashboard (`/admin`)**:
  - Dedicated management portal secured with Supabase Authentication.
  - Add and edit products, manage optional pricing, toggle stock, and reorder categories.
  - Customize store name, logo, WhatsApp number, and brand colors.
* **WhatsApp Ordering System for Small Businesses**:
  - One-click order button that prepares an organized order summary.
  - Sends buyer inquiries and SKU information straight to your phone.
* **Database Security**:
  - PostgreSQL Row Level Security (RLS) and explicit role grants ensure full data protection.
* **Image Optimization**:
  - Uploaded images are automatically compressed and converted to WebP in the browser before storage.
* **Offline Export**:
  - Compile the entire catalogue into a single offline HTML file that opens on any device without internet.

---

## Architecture

```
                                  ┌───────────────────────────────┐
                                  │      SUPABASE POSTGRESQL      │
                                  │  (Stores, Products, Images)   │
                                  └───────────────┬───────────────┘
                                                  │
                      ┌───────────────────────────┴───────────────────────────┐
                      │                                                       │
                    Admin                                                 Customer
                      │                                                       │
                      ▼                                                       ▼
       ┌───────────────────────────────┐                       ┌───────────────────────────────┐
       │     ADMIN PORTAL (`/admin`)   │                       │    CUSTOMER STOREFRONT (`/`)  │
       │                               │                       │                               │
       │ • Supabase Authentication     │                       │ • Category Navigation         │
       │ • Add / Edit / Delete Items   │                       │ • Live Search                 │
       │ • Stock & Visibility Controls │                       │ • Product Details Modal       │
       │ • Store & Currency Settings   │                       │ • WhatsApp Order Action       │
       │ • Offline HTML Export         │                       │                               │
       └───────────────────────────────┘                       └───────────────────────────────┘
```

---

## Documentation

* **[Requirements & Setup Guide](REQUIREMENTS_AND_SETUP.md)**: Prerequisites, database setup, and local development.
* **[Hosting Guide](HOSTING_GUIDE.md)**: Deploying to Cloudflare Workers (recommended), Render Static Sites, or Netlify.
* **[Database Schema](supabase-schema.sql)**: Complete PostgreSQL setup script.

---

## License

Scales is released under the **MIT License with Attribution Requirement**.

You are allowed to use, modify, redistribute, and commercially sell services around Scales. The only condition is that you **must retain the visible "Scales from Zencrypt" attribution notice** (linking to `https://zencrypt.in`) in the footer of customer-facing interfaces and exported documents.

See [`LICENSE`](LICENSE) for complete legal terms.

---

## Developed by Zencrypt

Scales is designed, maintained, and open-sourced by **[Zencrypt](https://zencrypt.in)**.
