---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/agentic-commerce
  - roadmap
---

# Agentic Commerce — Roadmap (v2 AI-First)

> **Strategic direction:** We are selling **Agentic Commerce v2** — an AI-first, agent-operated commerce platform for global English (LTR) brands. Today's production codebase (`OxinGame-dev/e-commerce` / `Gulf-Tech/e-commerce`, powering `oxintech.com`) is our battle-tested foundation and proof point, **not** the final product we pitch.

## Now — Proven Foundation (Built Today)
- **Core Commerce Engine:** 614 routes, 87 MySQL tables, full catalog/variations/attributes (1,574 specs), orders, invoices, coupons, multi-vendor supplier panel, media library, 3D model uploads (GLB/USDZ), and REST API (Passport/Sanctum).
- **Client-Zero Proof:** Running live on `oxintech.com` (~1,810 published SKUs) with an **external AI operator** managing catalog imports, price/stock bulk edits, campaign pages, and daily GA4 reporting via SSH, DB, and GitHub PRs.
- **Rebrand Base:** `Gulf-Tech/e-commerce` has EN/LTR/USD/Stripe demo defaults started.
- **Honest Gap Today:** Zero native in-admin AI agents, zero MCP server, production still on EOL Laravel 8.83 (Laravel 13 upgrade PRs #258–#264 sit on staging awaiting QA), checkout does not lock stock, GA4 purchase events undercount, and upload limits are 1–2 MB.

---

## Q1 2027 — Stabilize Core & Ship MCP + Agent Guardrails (AI-First Foundation)
*Goal: Make the platform safe for autonomous agents to write to production without corrupting inventory or pricing.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **1.1 Core Stabilization & Ops Fixes** | Merge & deploy Laravel 13 upgrade; remove abandoned `laravelcollective/html` and `larabook/gateway`; commit `composer.lock` + CI; implement transactional **checkout row-level stock locking**; fix GA4 purchase tracking; raise upload limits for media/3D; clean 404 images. | L (4–5 wks) | Amir QA on staging | 0 oversold units in concurrency test; 100% GA4 vs DB order parity; Laravel 13 live. |
| **1.2 Native Store MCP Server (BYO-AI)** | Wrap REST/Admin APIs in a production **Model Context Protocol (MCP) v1 server** (`/mcp/v1`) with OAuth2/scoped API keys (Catalog Read/Write, Pricing Drafts, Order Read, Campaign Drafts). | M (3 wks) | 1.1 | Any MCP client (Claude, custom agents) can query & stage edits in <5 min setup. |
| **1.3 Approval Gates & Pricing Guardrails** | Build diff-preview staging queue, immutable **Agent Audit Log**, daily price-change guardrails (e.g., max ±10%/day, margin floor protection), and one-click rollback. | M (2–3 wks) | 1.2 | 100% of agent writes logged; zero unapproved live price drops. |
| **1.4 Global Payment & LTR Readiness** | Production Stripe + Apple Pay/Google Pay checkout, multi-currency (USD/EUR/AED/GBP), international tax/VAT rules, and clean English LTR storefront theme. | M (3 wks) | 1.1 | End-to-end USD/AED Stripe test checkout passing. |

## Q2 2027 — Built-In Autonomous Admin Agents (Early Access Launch)
*Goal: Replace the external SSH-based AI operator with native, in-admin agents that run store operations inside the browser.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **2.1 Admin Agent Copilot Panel** | Docked right-hand Copilot inside the admin UI: natural-language task execution ("Reprice 24 audio SKUs to 32% margin floor"), step-by-step progress, diff review, and Approve & Publish. | L (4 wks) | 1.2, 1.3 | 10+ core store workflows executable via Copilot. |
| **2.2 Catalog & Supplier Ingestion Agent** | Upload supplier Excel/CSV or paste supplier URLs → agent extracts specs, normalizes attributes, writes SEO descriptions, assigns categories, and stages SKUs. | M (3 wks) | 2.1 | 80% reduction in time to list 100 new SKUs. |
| **2.3 Campaign & Landing Page Agent** | Prompt-to-campaign builder: selects in-stock SKUs, generates hero copy/sections, applies time-boxed discounts with auto-expiry and stock lock, and publishes SEO meta. | M (3 wks) | 2.1 | Launch a full seasonal campaign in <10 minutes. |
| **2.4 Pricing & Margin Intelligence Agent** | Daily scan of stock velocity, margin floors, and low-stock items; surfaces inline table suggestions ("Raise to $265", "Pause promo — 5 left", "Bundle slow movers"). | M (3 wks) | 2.1 | +3–6% gross margin lift on early-access pilots. |

## Q3 2027 — Agentic Storefront & Protocol Distribution (ACP / UCP)
*Goal: Make every GulfTech store natively discoverable and purchasable by external shopping agents.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **3.1 Storefront MCP & Agentic Checkout (ACP / UCP)** | Expose public read-only Storefront MCP + **OpenAI/Stripe Agentic Commerce Protocol (ACP)** and **Google/Shopify Universal Commerce Protocol (UCP)** feeds and checkout endpoints. | L (4–5 wks) | 1.4, 2.1 | Stores indexed and purchasable via AI shopping agents. |
| **3.2 AI Storefront Concierge & Guided Selling** | Embedded buyer-side agent for complex catalogs (electronics, B2B parts): spec comparison, compatibility checks, instant cart building. | M (3 wks) | 3.1 | +15–25% conversion on assisted sessions. |
| **3.3 Automated Lifecycle & Retention Agent** | Abandoned-cart, restock, and VIP win-back flows drafted and triggered automatically across email, SMS, and WhatsApp (GCC priority). | M (3 wks) | 2.1 | 10%+ cart recovery rate. |

## Q4 2027 — Multi-Store Scale, B2B & Enterprise Hardening
*Goal: Package v2 for $2M–$50M/yr scaling brands and GCC/global enterprise deployments.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **4.1 Multi-Tenant / Multi-Storefront Control** | Run regional storefronts (UAE/AED, EU/EUR, US/USD) and wholesale B2B portals from one agentic admin. | L (5 wks) | Q2–Q3 | 1 admin managing 3+ regional storefronts. |
| **4.2 ERP / Accounting & Warehouse Sync Agents** | Two-way connectors for Xero, QuickBooks, Zoho Books, and Odoo with anomaly detection on ledger mismatches. | M (3 wks) | 4.1 | Zero manual reconciliation for pilot clients. |
| **4.3 SOC 2-Ready Governance & Custom Agent SDK** | Role-based agent approval chains, spend/discount caps, and webhook/SDK hooks for enterprise IT teams. | M (3 wks) | 1.3 | Pass enterprise security questionnaire. |

## 2028+ — Autonomous Commerce OS
- **Multi-Agent Supply Chain:** Autonomous PO drafting, supplier negotiation emails, and demand forecasting across warehouses.
- **Voice & WhatsApp Native Checkout:** End-to-end conversational purchasing in English & Arabic for GCC/global shoppers.
- **Agent Marketplace:** Installable vertical agents (electronics, fashion, luxury, B2B wholesale) built on GulfTech's MCP standard.

---
Back to [[GULFTECH]]
