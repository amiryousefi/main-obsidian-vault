---
created: 2026-12-27
updated: 2026-12-31
status: active
tags:
  - gulftech
  - decisions
---

# GULFTECH — Decision Log

Reverse-chronological log of settled company, product, and operational decisions.

## 2027-01-01
- Each product gets its own palette (Commerce emerald/teal, VenueOps violet/cyan dark, Media coral/amber dark) under the GULFTECH lockup; demo screens v2 built as HTML captures.

## 2026-12-31
- **VenueOps implementation documented from source, production screens, and live servers:** Audited `OxinGame-dev/oxin-automation` and the GULFTECH-rebranded `Gulf-Tech/oxin-automation`, merged Haj A's read-only check of both live servers, and filed [[VenueOps - Architecture]], [[VenueOps - Features and Screens]], [[VenueOps - Metrics Snapshot (2026-12-31)]], and [[VenueOps - Operations and Known Issues (2026-12-31)]] under `Products/VenueOps/`. Screenshots with customer data were redacted before filing. AI/CRM features (churn, return-visit outreach, pricing recommendations) are recorded as planned, not built. *(Status: Done)*
- **GULFTECH Media documented from code:** Audited the `Gulf-Tech/oxin-tv-*` repos and recorded that the current codebase is the de-crypto Oxin TV lineage (Web3 features removed June 2026), while the TodaysCrypto Web3 build, TCG token and partner channels are documented as the original case study. Present Web3 as historical or re-addable, not as a current feature. *(Status: Proposed)*
- **Agentic Commerce implementation documented from source, admin screens, and the live store:** Audited `OxinGame-dev/e-commerce` and the GULFTECH-rebranded `Gulf-Tech/e-commerce`, reviewed the Drive archive `Images.zip` (9 admin screenshots), merged the OxinTech Shop agent's live-store brief, and filed [[Agentic Commerce - Architecture]], [[Agentic Commerce - Features and Screens]], [[Agentic Commerce - Drive Spec Summary]], and [[Agentic Commerce - Operations and Known Issues (2026-12-31)]]. Screenshots with customer data were redacted. The product has no AI inside it; current agentic work is done by an external AI operator, and built-in admin agents, bring-your-own-AI, and an MCP server are recorded as planned. *(Status: Proposed)*
- **2027 product strategy (AI-first v2):** Next version of all three products is AI-first/agentic for the worldwide English market. Founding-partner pricing proposed (Commerce $25K + $1.2K/mo, VenueOps $25K + $299/mo/branch, Media $35K + $1.5K/mo), pending Amir's sign-off. See [[GULFTECH - Product Portfolio Overview]]. *(Status: Proposed)*

## 2026-12-27
- **Core product lineup locked to 3 flagship products:** Center GulfTech's software portfolio around **Agentic Commerce**, **VenueOps**, and **GULFTECH Media**, each positioned as modern, progressive, and AI/agentic-native. *(Status: Active)*
- **Obsidian workspace structure established:** Keep all ongoing GulfTech work under `Projects/GULFTECH/` with `GULFTECH.md` as the main MOC, `Decision Log.md`, `Products/<Product>/`, `Services/`, and `Demos/assets/` for lightweight screenshots (leaving the July 2026 planning notes untouched for now). *(Status: Active)*
- **Media reference archive captured:** Archived all 49 real product screenshots and the 23-page features specification from `t.me/oxintvdemo` to ground GULFTECH Media's positioning and UI design. *(Status: Done)*

---
Back to [[GULFTECH]]
