---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/agentic-commerce
---

# Agentic Commerce - Features and Screens

Module inventory from `OxinGame-dev/e-commerce` and the admin screenshots shared on 2026-12-31. Screens that showed customer names, phones, addresses, or national IDs are stored as redacted copies. No customer details are written in this note.

## Screenshots

Five screens were attached. The Drive file `Images.zip` contains those plus four more admin screens. All nine are filed here.

### Dashboard

![[agentic-commerce-dashboard.png]]

Admin dashboard (داشبورد). Summary cards for users, products, pending orders, this month's income, paid orders, open orders, open tickets, and pending reviews. Quick access to new product, new order, categories, and page settings. Recent orders list order numbers and dates, without customer names. Order-count and revenue charts are present but empty in this capture. Sidebar shows the full admin menu.

### Customers

![[agentic-commerce-users-redacted.png]]

Customer list (مدیریت مشتریان), 101 users, 50 per page. Filters for display name, mobile, and email. Columns: شناسه, نام نمایشی, موبایل, ایمیل, دپارتمان‌ها, عملیات. Display names read «بدون نام نمایشی» and departments «بدون دپارتمان». The mobile column is blacked out.

### Category edit

![[agentic-commerce-category-edit.png]]

Category edit: name, parent, slug, rich-text description, SEO title and description, index yes/no, and filterable attributes (text or select, with filter flags). This is the catalog taxonomy and category SEO screen.

### New product

![[agentic-commerce-product-new.png]]

Empty new-product form: Persian name, English name, slug, short description, categories, brands, synonyms, status, image, video, GLB and USDZ 3D model uploads, gallery, rich-text description, SEO fields with a Yoast-style score, transport class, specifications, and tags.

### Products list

![[agentic-commerce-products-list.png]]

Product list with filters for name, created date, category, tags, and status. Columns include id, name, status, category, image, original category, created, updated, and actions. Products submenu: add product, product list, categories, brands, shipping methods, special attributes, and pricing.

### Homepage settings (Drive)

![[agentic-commerce-home-settings.png]]

Homepage settings (تنظیمات صفحه اصلی). Hero slides with title, subtitle, call to action, style key, and up to four products. One slide links to `/landing/new-year-2027`. Featured category cards and counts for suggested, special, and bestseller blocks. This is a homepage composer, not a general page builder.

### Product edit (Drive)

![[agentic-commerce-product-edit.png]]

Edit of an existing product (a GaN charger): bilingual names, slug, description, gallery, SEO, transport class, specifications, and an import-source tag.

### Orders list (Drive)

![[agentic-commerce-orders-list-redacted.png]]

Orders list with filters for order number, customer, status, payment, and shipping, plus bulk actions. Columns include order number, date, customer, address, status, items, notes, and totals. Customer, name, address, and notes columns are blacked out. The notes column contained phone-like or national-ID-like numbers.

### Order detail (Drive)

![[agentic-commerce-order-detail-redacted.png]]

Single order: customer and recipient fields, address, postal code, city and province, status, line items, parcel, and totals. Personal fields are blacked out. Visible non-personal parts show order workflow tabs, item lines, and amount totals.

## Module inventory

| Module | Built? | Evidence |
|---|---|---|
| Dashboard and reports | Built | Dashboard screenshot; `AdminController`, sales and invoice reports |
| Catalog, categories, brands, tags | Built | Product and category screens; admin controllers |
| Variants, pricing, bulk price edit | Built | Pricing menu; variation routes; latest fix is the variations index |
| Stock, supply, serials | Built | Orders submenu: تامین, سریال‌ها |
| Imports | Built, as commands | Artisan import commands and crawler routes, not an admin AI importer |
| Orders, parcels, invoice groups | Built | Orders screens and routes |
| Cart and checkout | Built | Cart and checkout routes and API |
| Customers, vendors, stores | Built | Users menu and vendor panel |
| Coupons, discounts, rebates, events | Built | Admin resources |
| Campaign landing pages | Built, hand-coded | `/landing/bags`, `driving`, `yalda`, `new-year-2027`, `/open-box`. Retired in the GulfTech copy |
| Page builder | Not built | No general page builder. Homepage settings compose the home page only |
| Blog / CMS | Partial | Blog posts are proxied from WordPress. No blog editor in `config/admin_menu.php` |
| SEO | Built | Yoast-style score, meta, redirects, sitemaps |
| Shipping | Built | Shipment types, parcels |
| Payments | Built | Mellat, Saman, Sadad, Asan Pardakht, TorobPay. Stripe only in the GulfTech copy |
| Torob feed | Built | Torob API and sitemaps |
| SMS | Built | FaraPayamak and SmsIr |
| 3D models and open box | Built in OxinGame, missing in GulfTech | December 2026 migrations and product form uploads |

## Agentic features: Built vs. Planned

**Key finding:** the repository audit and the OxinTech Shop agent agree that the product has **no AI inside it today**: no in-admin agents, no LLM calls, no MCP server, and no way for a client to connect their own AI.

The "agentic" part is an **outside AI operator**, the OxinTech Shop assistant, which works on the shop over SSH, the database and GitHub pull requests. It imports products from supplier Excel files and links, makes bulk price and stock edits, builds campaigns and landing pages, writes Persian descriptions (a Zoomit-style rewrite of all descriptions is in progress), fixes bugs through pull requests, deploys through pull requests, and sends daily GA4 and order reports.

**Inferred:** "Agentic Commerce" currently means this operating model plus a REST API (Passport/Sanctum) that an MCP layer could wrap. An in-admin agent or an MCP server over the existing REST API would be new work.


| Claim | Status | What the code shows |
|---|---|---|
| Full standard e-commerce engine | Built | Catalog, stock, checkout, payments, orders, customers, shipping, reports |
| External AI operator runs the shop | Built, outside the product | OxinTech Shop assistant over SSH, the database and GitHub pull requests; not a feature customers or admin users get |
| MCP server over the existing REST API | Planned | The REST API exists, but there is no MCP server |
| Built-in admin agents that add and enrich products | Planned | No agent or LLM code. Product enrichment exists only as artisan import/enrich commands |
| Agents that do dynamic pricing | Planned | Pricing is manual and bulk-edit screens, plus price history. No pricing agent |
| Agents that launch campaigns | Planned | Campaigns are coupons, discounts, and coded landing pages, plus New Year campaign commands |
| Agents that generate landing pages | Planned | Landings are Blade controllers written by developers |
| Connect the client's own AI to run admin operations | Planned | No MCP server, agent API, or external-AI connector |
| Cursor skills that populate homepage slides | Built, but developer-side | `.cursor/skills/populate-hero-slides` and `populate-featured-categories` guide a coding agent editing `home_settings`. They are not an admin-panel feature |
| Runs inside and outside Iran | Partial | Inside Iran: OxinTech Persian store. Live observation: oxintech.com is the only known live store. Outside Iran: the GulfTech repo is an English/US/Stripe demo rebrand from September 2026, and a live outside-Iran deployment was not verified |
| Sellable white-label product | Partial | Stores and vendor accounts, plus GulfTech appearance settings. No multi-tenant provisioning |

---
Back to [[Agentic Commerce]] · [[GULFTECH]]
