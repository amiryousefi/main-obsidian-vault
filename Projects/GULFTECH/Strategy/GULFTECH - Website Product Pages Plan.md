---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - website
  - strategy
---

# GULFTECH — Website Product Pages Plan

How the three AI-first flagship products integrate cleanly into the `Gulf-Tech/website` (Next.js 15 static export) studio site without bloating the core one-page executive funnel.

---

## 1. Site Map & Navigation Architecture

Keep the homepage as a **tight, executive one-page studio launchpad** (black, white, electric blue `#1E6BFF`, architectural typography, single primary CTA: **`Book a Technical Diagnostic`**), while giving each flagship product its own dedicated, high-converting deep-dive page for outbound links, SEO, and investor/client due diligence.

```text
gulftech.ae/ (One-Page Studio Hub)
├── #products        → 3-Card Flagship Product Showcase (links to dedicated pages)
├── #services        → 3-Tier Studio Service Catalog ($5K Diagnostic → $25K+ Builds)
├── #proof           → Client-Zero Proof Metrics (1,810 SKUs · 385 Stations · European Video Ecosystem)
├── #process         → Diagnostic → Architecture → Ship
└── #diagnostic      → "Book a Technical Diagnostic" CTA / Cal.com embed

Dedicated Product Pages (linked from Nav dropdown & Homepage Product Cards):
├── /products/agentic-commerce   → Full v2 AI-first showcase + 5 demo screens
├── /products/venueops           → Full v2 AI-first showcase + 5 demo screens (incl. 9:16 mobile)
└── /products/media              → Full v2 AI-first showcase + 5 demo screens (incl. Web3 add-on)
```

### Top Navigation Bar (Minimal, 5 Items Max)
`GULFTECH` (Left wordmark) | `Products ▾` (Agentic Commerce, VenueOps, GULFTECH Media) · `Services` · `Case Studies` | **`Book a Technical Diagnostic`** (Right `#1E6BFF` button)

---

## 2. Homepage `#products` Section Blueprint
Directly below the studio hero and thesis, display a crisp 3-column architectural showcase (or interactive tabbed switcher) with one hero screenshot per product and an `Early Access 2027` badge:
1. **Agentic Commerce** — *"E-Commerce That Operates Itself."* · Thumbnail: `site-demo-agentic-commerce-admin-copilot.jpg` · Link: `Explore Agentic Commerce →`
2. **VenueOps** — *"The AI Operating System for Modern Venues."* · Thumbnail: `site-demo-venueops-floor-map.jpg` · Link: `Explore VenueOps →`
3. **GULFTECH Media** — *"Your Own AI-Powered Video Ecosystem."* · Thumbnail: `site-demo-gulftech-media-watch.jpg` · Link: `Explore GULFTECH Media →`

---

## 3. Shared Product Page Layout Template (All 3 Pages)
Every `/products/*` page follows the exact same executive structure so the three products feel like one cohesive software suite:
1. **Hero:** `EARLY ACCESS · LAUNCHING 2027` eyebrow, crisp H1, 2-line subhead, dual CTAs (`Book a Technical Diagnostic` + `Apply for Early Access`), and full-bleed 16:9 UI screenshot with subtle 1px border and soft elevation.
2. **3-Column Value Props:** Concrete operational outcomes (zero buzzwords).
3. **Alternating Feature Blocks (4 Blocks):** Each pairing concise English LTR copy + `Early Access 2027` tag where applicable + high-resolution demo screen (with a clean centered mobile frame treatment for VenueOps' 9:16 mobile app screen).
4. **3-Step Implementation Timeline:** Diagnostic → Deploy → Activate AI.
5. **Proven Foundation (Client-Zero Case Study):** Grounded real-world numbers without leaking customer PII or unverified partner logos.
6. **Transparent Pricing Teaser:** Starting tiers in USD (Founding Partner + Enterprise) — never hourly.
7. **Honest FAQ + Final Diagnostic CTA.**

---

## 4. Complete Demo Asset Manifest (15 Screens)

| Product | Page / Section | Asset Filename | Aspect |
|---|---|---|---|
| **Agentic Commerce** | Hero — Admin Dashboard & Copilot | `site-demo-agentic-commerce-admin-copilot.jpg` | 16:9 |
| **Agentic Commerce** | Feature A — Campaign Agent | `site-demo-agentic-commerce-campaign-builder.jpg` | 16:9 |
| **Agentic Commerce** | Feature B — Catalog & Pricing AI | `site-demo-agentic-commerce-products-pricing.jpg` | 16:9 |
| **Agentic Commerce** | Feature C — Global LTR Storefront | `site-demo-agentic-commerce-storefront-product.jpg` | 16:9 |
| **Agentic Commerce** | Feature D — BYO-AI (MCP) Settings | `site-demo-agentic-commerce-mcp-connections.jpg` | 16:9 |
| **VenueOps** | Hero — Multi-Location Floor Map | `site-demo-venueops-floor-map.jpg` | 16:9 |
| **VenueOps** | Feature A — AI Insights & Yield | `site-demo-venueops-ai-insights.jpg` | 16:9 |
| **VenueOps** | Feature B — Reception & Calendar | `site-demo-venueops-reception-booking.jpg` | 16:9 |
| **VenueOps** | Feature C — Member CRM & Churn | `site-demo-venueops-member-crm.jpg` | 16:9 |
| **VenueOps** | Feature D — Guest Mobile App | `site-demo-venueops-mobile-booking.jpg` | 9:16 |
| **GULFTECH Media** | Hero — Viewer Watch + AI Chapters | `site-demo-gulftech-media-watch.jpg` | 16:9 |
| **GULFTECH Media** | Feature A — AI Creator Studio | `site-demo-gulftech-media-creator-studio.jpg` | 16:9 |
| **GULFTECH Media** | Feature B — Dual Revenue Share | `site-demo-gulftech-media-monetization.jpg` | 16:9 |
| **GULFTECH Media** | Feature C — AI Ads Manager | `site-demo-gulftech-media-ads-manager.jpg` | 16:9 |
| **GULFTECH Media** | Feature D — Optional Web3 Add-On | `site-demo-gulftech-media-web3-module.jpg` | 16:9 |

---

## 5. Pre-Launch Compliance & Honesty Checklist
- [ ] Every unbuilt AI/agentic feature clearly labeled **Early Access** or **Launching 2027**.
- [ ] Zero real OxinTech / OxinGame customer PII screenshots on the website or Google Drive.
- [ ] Zero unverified third-party partner logos or endorsement claims (CoinDesk, Bybit, CoinGecko, WendyO held until Amir confirms written proof/permission).
- [ ] All sample data strictly English, LTR, Gregorian dates, and USD/EUR/AED.
- [ ] All 15 demo JPEGs converted to WebP/AVIF via Next.js `<Image>` or static build script for fast Core Web Vitals.

---
Back to [[GULFTECH]]
