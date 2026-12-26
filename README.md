<div align="center">

# Next.js 15 Stripe E-Commerce Storefront

A full-stack e-commerce storefront built with **Next.js 15**, **Tailwind CSS**, **shadcn/ui**, **Zustand**, and **Stripe** (using Stripe as both the checkout engine and product catalog source).

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4/v3-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Stripe](https://img.shields.io/badge/Stripe-Checkout_&_Catalog-635BFF?style=for-the-badge&logo=stripe)](https://stripe.com/)
[![Zustand](https://img.shields.io/badge/State-Zustand-orange?style=for-the-badge)](https://zustand-demo.pmnd.rs/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)

</div>

---

## Overview

This project implements a modern online storefront where products and pricing are managed directly in the **Stripe Dashboard** and queried dynamically in Next.js. Buyers can browse a featured storefront, inspect all catalog items, open dynamic product detail pages, manage a persistent shopping cart, and complete payments via Stripe Checkout.

> **Source Tutorial:** [PedroTech — Build and Deploy an Ecommerce Website with NextJS 15, Stripe, TailwindCSS](http://www.youtube.com/watch?v=DLeAPn5-TIA)  
> **Repo Resources Link (from video description):** https://www.webdevultra.com/video-info/DLeAPn5-TIA

---

## Key Features

- **Stripe-Backed Catalog:** Create or update products and prices in Stripe and reflect them in the app without maintaining a separate database.
- **Home Showcase & Carousel:** Server-rendered landing experience featuring hero product imagery, copy, and a limited product carousel.
- **Products Catalog Page:** Full product listing view for browsing available inventory.
- **Dynamic Product Detail Pages:** App Router dynamic routes (`params` as a Promise in Next.js 15) displaying product specs and add-to-cart controls.
- **Client Cart State (Zustand):** Add, remove, and adjust item quantities with responsive mobile menu navigation.
- **Checkout Flow:** Stripe-powered checkout session redirect and post-payment return URL handling.
- **UI Components:** Styled with Tailwind CSS and accessible primitives from `shadcn/ui`.

---

## Architecture & Project Structure

```text
├── app/
│   ├── layout.tsx              # Root layout, fonts, global styles, Navbar
│   ├── page.tsx                # Home page (hero + limited Stripe product carousel)
│   ├── products/
│   │   ├── page.tsx            # All products catalog
│   │   └── [id]/
│   │       └── page.tsx        # Dynamic product detail page (await params)
│   └── checkout/
│       └── page.tsx            # Checkout flow & Stripe session handling
├── components/
│   └── ui/                     # shadcn/ui components (e.g., Button)
├── store/                      # Zustand cart store
├── public/                     # Static assets
├── .env.local                  # Local environment variables (gitignored)
└── package.json