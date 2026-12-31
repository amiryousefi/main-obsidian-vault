---
created: 2026-12-27
updated: 2026-12-31
status: active
tags:
  - gulftech
  - gulftech/agentic-commerce
  - product
---

# Agentic Commerce

Full-featured e-commerce platform. A native **agentic AI layer** over store operations is planned; today the agentic work is done by an external AI operator (the OxinTech Shop assistant) over SSH, the database, and GitHub pull requests.

## Core Value Proposition
- **Complete standard e-commerce engine (built):** Catalog, inventory, checkout, payments, orders, and storefront management.
- **Agentic Admin Layer (planned):** Built-in admin AI agents for adding and enriching products, dynamic pricing, launching marketing campaigns, and generating landing pages. The 2026-12-31 code audit found no LLM, agent, or MCP implementation, and the live product has no AI inside it.
- **Bring-Your-Own-AI Connectivity (planned):** Clients connecting their own AI assistants/agents to the commerce admin layer. No client-AI connector or agent API was found.

## Current Traction & Deployment
- oxintech.com is the only known live store. Outside Iran is supported only as the GulfTech English/US/Stripe rebrand; a live deployment outside Iran was not verified. **Inferred:** `amiryousefi/vb-ecommerce` and VB Kala may be a second deployment (unverified).
- Dual-use model: deployed as our own live store (client zero) and sellable as a customized commerce product for GulfTech clients. Stores and vendors exist in code (the live store runs as a single vendor) and GulfTech adds appearance settings, but there is no multi-tenant white-label platform yet.
- Related codebases: `Gulf-Tech/e-commerce` (rebranded as GULFTECH Commerce with EN/US/Stripe demo defaults and toggleable Iran options). The source of ongoing development is `OxinGame-dev/e-commerce`. The GulfTech copy split from OxinGame `main` as of 2026-08-03 and was rebranded on 2026-09-04 and 2026-09-05; it is missing later OxinGame work, including Torob, TorobPay, Asan Pardakht, GA4, New Year and Yalda campaigns, Open Box, and 3D models.

## Concept UI Demo (2026-12-27)
![[agentic-commerce-demo.jpg]]

## Implementation Notes (2026-12-31)
- [[Agentic Commerce - Architecture]] — stack, repositories (`OxinGame-dev/e-commerce` and the GULFTECH-rebranded `Gulf-Tech/e-commerce`), modules, data model, APIs, deployment, the rebrand diff, and the live store on oxintech.com.
- [[Agentic Commerce - Features and Screens]] — module-by-module inventory with admin screenshots, and a Built vs. Planned table for the agentic features.
- [[Agentic Commerce - Drive Spec Summary]] — the Drive file `Images.zip` is 9 admin screenshots, not a written spec or code.
- [[Agentic Commerce - Operations and Known Issues (2026-12-31)]] — live-store issues, fixes made on 2026-12-31, and suggested fixes.

### Admin Screenshots (oxintech.com, 2026-12-31)
![[agentic-commerce-dashboard.png]]
![[agentic-commerce-products-list.png]]
![[agentic-commerce-product-new.png]]
![[agentic-commerce-product-edit.png]]
![[agentic-commerce-category-edit.png]]
![[agentic-commerce-orders-list-redacted.png]]
![[agentic-commerce-order-detail-redacted.png]]
![[agentic-commerce-users-redacted.png]]
![[agentic-commerce-home-settings.png]]

## 2027 Strategy (AI-first v2)
- [[Agentic Commerce - Roadmap]]
- [[Agentic Commerce - Market and Audience]]
- [[Agentic Commerce - Website Presentation]]

---
Back to [[GULFTECH]]
