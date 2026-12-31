---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/venueops
  - roadmap
---

# VenueOps — Roadmap (v2 AI-First)

> **Strategic direction:** We are selling **VenueOps v2** — an AI-first, multi-location venue operating system with autonomous yield optimization, predictive churn CRM, and guest mobile booking for global English (LTR) gaming lounges, esports arenas, sim-racing centers, and social entertainment venues. Today's live OxinGame deployment (5 branches, 385 stations, 112K+ members, 141K+ sessions) is our battle-tested foundation and proof point.

## Now — Proven Foundation (Built Today)
- **Live Scale:** Running across 5 physical branches (385 stations: PS5, PC, Sim Racing, Board Games, Other), 112,242+ members, 141,000+ sessions, 222,000+ wallet transactions, and 26,000+ queue turns.
- **Core Stack:** Laravel 12, Livewire 3 + Volt + Flux UI 2, Tailwind 4, Laravel Reverb (WebSockets), MySQL + MongoDB archival, Passport API, Spatie RBAC.
- **Existing Capabilities:** Multi-branch scoping, live station/session timer control, iCafe Cloud PC sync, SMS queue turn alerts, member wallets, per-station pricing tables (1–4 controllers, VIP), birthday SMS & daily reports.
- **Honest Gap Today:** Zero AI/ML features (no churn scoring, no dynamic pricing, no automated win-back intelligence); VR pods and stream rooms not yet modeled as dedicated station types; production has critical operational debt (3.09M stuck `icafe_enrich` jobs on branches server, production cron disabled, no DB constraint preventing duplicate open sessions on one station, 2-month version drift between servers, and `Gulf-Tech/oxin-automation` is 58 commits behind).

---

## Q1 2027 — Hardening, Unified Codebase & Global English Core
*Goal: Eliminate operational failure modes and create a clean, single-codebase global LTR SaaS/enterprise platform ready for AI.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **1.1 Critical Reliability Fixes** | Enforce unique partial index / DB lock preventing **duplicate open sessions per station**; fix `icafe_enrich` queue backlog & add queue-depth alerts; re-enable & monitor scheduler; rotate logs; unify CI/CD deploy pipelines. | M (2–3 wks) | None | 0 duplicate sessions; <100 queued jobs; 99.9% scheduler uptime. |
| **1.2 Rebase & Globalize `Gulf-Tech` Repo** | Sync the 58 missing commits (website wallet top-ups, board-game updates) into `Gulf-Tech/oxin-automation`; complete 100% English LTR UI, Gregorian calendar, multi-currency (USD/AED/EUR/GBP), and Stripe + global POS (Square/Adyen/Stripe Terminal) adapters. | L (4 wks) | 1.1 | Clean single repo deployable for a Dubai/UK/US venue in <1 day. |
| **1.3 Expanded Station Types & Floor Map v2** | Add native station types for **VR Pods, Stream Rooms, Sim Racing Bays, and Cafe/Coworking Tables**; ship interactive 2D **Multi-Location Live Floor & Station Map** with real-time Reverb updates. | M (3 wks) | 1.2 | All 6 venue station categories manageable on one visual floor map. |

## Q2 2027 — AI Insights, Churn CRM & Dynamic Pricing (Early Access Launch)
*Goal: Ship the flagship AI-first revenue and retention engine that differentiates VenueOps from legacy PC-cafe tools.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **2.1 Utilization Heatmap & Yield Engine** | Build hourly/daily utilization aggregation across branches; render interactive weekly **Utilization Heatmap** (Mon–Sun × opening hours) by station type and branch. | M (2–3 wks) | 1.2 | Live heatmaps for 100% of active branches. |
| **2.2 Predictive Churn Scoring & AI Retention Agent** | Train/configure visit-cadence churn model on member session history; flag at-risk & lapsed VIPs (>70% churn risk); **AI Retention Agent** drafts and triggers personalized SMS/WhatsApp/Email win-back passes with redemption tracking. | L (4 wks) | 2.1 | 15–25% win-back redemption rate on lapsed members. |
| **2.3 AI Dynamic Pricing & Off-Peak Bundle Copilot** | Surface concrete revenue recommendations ("Raise Fri–Sat 19:00–23:00 Sim Bay rate +15%", "Launch Tue–Wed 3-Hr Pass at $19") with projected monthly USD upside and one-click rule application. | M (3 wks) | 2.1 | +8–15% revenue per available station-hour (RevPASH) in pilots. |

## Q3 2027 — Guest Mobile App, Online Booking & Autonomous Concierge
*Goal: Move from front-desk-only operations to self-serve guest booking, wallet top-ups, and AI concierge.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **3.1 Guest Mobile Booking App (PWA / iOS / Android)** | White-label guest app: browse live station availability by branch, pick time slots & duration, pay via member wallet or Apple/Google Pay, QR self check-in. | L (5 wks) | 1.2, 1.3 | 40%+ of bookings shifted to self-serve mobile. |
| **3.2 Front-Desk Reception & Resource Calendar v2** | Unified split-screen resource timeline calendar + instant walk-in check-in, F&B tab add-ons, controller upsells, and split-bill group checkout. | M (3 wks) | 3.1 | Check-in time cut to <20 seconds. |
| **3.3 AI WhatsApp / Web Booking Concierge** | Conversational AI concierge for guests ("Book 2 PS5 lounges at Dubai Marina tonight at 8pm for 6 friends") wired directly into live availability and wallet checkout. | M (3 wks) | 3.1 | 24/7 automated booking & FAQ resolution. |

## Q4 2027 — Multi-Brand SaaS, Hardware Ecosystem & MCP
*Goal: Scale to global multi-location franchises and enterprise FECs.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **4.1 Franchise & Multi-Tenant Executive Suite** | Cross-branch consolidated P&L, franchise royalty reporting, staff shift performance, and unified cross-branch member wallets. | L (4 wks) | Q2–Q3 | Franchise groups managing 5–20+ venues on one dashboard. |
| **4.2 Smart Hardware & IoT Integrations** | Beyond iCafe Cloud: smart-plug/relay power control for console/TV auto-shutoff, smart door locks for private VIP rooms, and kitchen display (KDS) for cafe F&B. | M (3–4 wks) | 1.3 | Automated session start/stop hardware control. |
| **4.3 VenueOps MCP & Open API** | Expose MCP endpoints so venue owners can ask their own AI ("Which branch underperformed last weekend and why?") or connect external accounting/BI tools. | M (2–3 wks) | 2.1 | Full read/analytics MCP access for enterprise clients. |

## 2028+ — Autonomous Venue OS
- **AI Tournament & League Director:** Auto-schedule brackets, fill off-peak hours with community tournaments, and collect entry fees via wallet.
- **Predictive Staffing & Inventory:** Forecast hourly floor demand to auto-generate staff rosters and F&B restock orders.

---
Back to [[GULFTECH]]
