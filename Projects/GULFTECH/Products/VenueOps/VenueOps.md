---
created: 2026-12-27
updated: 2026-12-31
status: active
tags:
  - gulftech
  - gulftech/venueops
  - product
---

# VenueOps

Multi-branch **venue and station management platform** built for any physical business that rents tables, rooms, or service stations. AI-driven executive analytics and CRM automation are on the roadmap (planned, not built yet).

## Target Verticals
- Gaming clubs & esports arenas
- Cafes & board-game lounges
- Coworking spaces
- Any venue offering bookable tables, pods, rooms, or time-based service stations

## Proven Client-Zero Deployment (OxinGame)
- Actively manages **all OxinGame branches**: consoles (PS5), gaming PCs, simulators, board-game tables, and cafe seating. Board games are live at Star Mall. VR and stream rooms are not separate station types in the code (planned).
- Live deployments: `oxin-services.ir` (production, Punak; mapping inferred) and `branches.oxin-services.ir` (Golestan, Star Mall, Mirfendereski, and Khaneh Esfahan in one app). The two deployments do not sync with each other.
- Related codebases: `OxinGame-dev/oxin-automation` and the GULFTECH-rebranded `Gulf-Tech/oxin-automation` (GULFTECH Venue demo defaults).

## AI Business Dashboards & CRM Layer
- **Built today:** SMS.ir alerts, user notes, referral codes, and customer exports.
- **Executive Analytics (planned):** Real-time occupancy, churn rate risk tracking, and average session duration per guest/station type.
- **Automated Retention & CRM (planned):** Identifies at-risk or lapsed visitors and triggers targeted return-visit outreach campaigns.
- **Revenue Optimization (planned):** AI recommendations for dynamic pricing, off-peak bundles, and targeted promotions.
- The 2026-12-31 code audit and live-server check found no AI, churn, or recommendation code.

## Concept UI Demo (2026-12-27)
![[venueops-demo.jpg]]

## Implementation Notes (2026-12-31)
- [[VenueOps - Architecture]] — stack, repositories (`OxinGame-dev/oxin-automation` and the GULFTECH-rebranded `Gulf-Tech/oxin-automation`), modules, data model, multi-branch design, and live deployments with per-branch station counts.
- [[VenueOps - Features and Screens]] — module-by-module feature inventory with redacted production screenshots, and a Built vs. Planned table.
- [[VenueOps - Metrics Snapshot (2026-12-31)]] — aggregate Dey 1405 revenue, PS5 station utilization at Pounak, and user counts.
- [[VenueOps - Operations and Known Issues (2026-12-31)]] — deploy state of both servers, known operational issues, and suggested fixes.

## 2027 Strategy (AI-first v2)
- [[VenueOps - Roadmap]]
- [[VenueOps - Market and Audience]]
- [[VenueOps - Website Presentation]]

---
Back to [[GULFTECH]]
