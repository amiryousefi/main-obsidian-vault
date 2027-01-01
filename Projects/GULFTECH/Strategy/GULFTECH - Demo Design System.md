---
created: 2027-01-01
updated: 2027-01-01
status: draft
tags:
  - gulftech
  - design-system
  - website
---

# GULFTECH — Demo Design System (v2)

Design tokens, component architecture, and rendering pipeline for the **v2 high-resolution HTML/CSS product demos** across all three GulfTech flagship products. Every product has its own domain-authentic color tone while sharing one unmistakable architectural grid, typography, and **`by GULFTECH`** brand lockup.

---

## 1. Color Systems (One Palette per Product)

### Agentic Commerce — *Trust, Money & Growth*
| Token | Hex | Usage |
|---|---|---|
| Primary Brand | `#0F766E` (Deep Emerald / Teal) | Primary CTAs, active nav pill, checkout & approval buttons |
| Positive / Growth | `#10B981` (Emerald 500) | Revenue lift, margin gains, in-stock & lock badges |
| AI Agent Accent | `#7C3AED` (Electric Violet) | Copilot panel, AI pricing suggestions, MCP scope badges |
| Canvas / Surfaces | `#FAFAF9` (Warm Stone 50) / `#FFFFFF` | Warm-neutral executive canvas and hairline-bordered cards (`#E7E5E4`) |
| Sidebar Chrome | `#0C1917` (Deep Forest Slate) | Left navigation rail with emerald sub-active highlights |

### VenueOps — *Gaming, Nightlife & Energy*
| Token | Hex | Usage |
|---|---|---|
| Dark Canvas | `#0B0B14` (Obsidian Night) | Primary operations background for dimly lit gaming venues |
| Surface / Elevated | `#121221` / `#19192D` | Station zone cards, drawers, tables (hairline `#262640`) |
| Primary Brand | `#7C3AED` (Electric Violet) | Primary CTAs, active station borders, active nav state |
| Live Telemetry Accent | `#22D3EE` (Neon Cyan) | Active countdown timers, occupancy badges, peak heatmap cells |
| Daylight Front-Desk | `#F8FAFC` / `#FFFFFF` | Optional light mode for bright lobby Reception & Calendar screens |

### GULFTECH Media — *Cinema & Creators*
| Token | Hex | Usage |
|---|---|---|
| Cinema Canvas | `#09090D` (Near-Black Theater) | Viewer watch page, studio editor, and creator surfaces |
| Surface / Elevated | `#121218` / `#1A1A23` | Video cards, timeline tracks, monetization tables (`#262634`) |
| Primary Brand | `#F43F5E` (Warm Coral-Red) | Publish CTAs, active nav, player progress bar, Subscribe buttons |
| Creator / AI Accent | `#F59E0B` (Warm Amber) | Viewer rewards, AI dubbing pills, CPM & revenue highlights |

---

## 2. Shared Typography & Layout Primitives
- **UI Sans:** `Inter` (400 / 500 / 600 / 700 / 800) via Google Fonts.
- **Data / Telemetry Mono:** `JetBrains Mono` with `tabular-nums` for prices, SKUs, session timers, timecodes, and metrics.
- **Iconography:** `Lucide` crisp 1.5px/2px stroke icons.
- **Consistent Product Lockup:** 32×32 rounded-lg gradient product icon + Product Name + uppercase `by GULFTECH` sub-label.
- **Mature SaaS Depth Components:** 248px left sidebar with expanded submenus and status footer; 60px topbar with breadcrumbs, `⌘K` search/agent bar, notification bell, and owner menu; filter tabs + pills; sticky bulk-action bars; open row action dropdowns (`⋯`); full forms with inline validation errors, helper text, and toggle switches; 3-step sequential flow progress banners; drawers and live status toasts.

---

## 3. Rendering Pipeline & Source Location
- **Editable HTML/CSS Source:** `/workspace/gulftech-bot/strategy/demo-src/`
  - Shared shell & mobile frame helpers: `demo-src/shared/layout.mjs`
  - Product builders: `demo-src/{agentic-commerce,venueops,gulftech-media}/build.mjs`
  - Embedded realistic editorial photos (zero text): `demo-src/photos/`
  - Playwright renderer: `demo-src/render.mjs` (headless Chromium)
- **Output PNGs:** `/workspace/gulftech-bot/strategy/assets-v2/<product>/`
  - **Desktop:** `1440px` viewport, `deviceScaleFactor: 2` → **`2880px` wide** full-page PNGs (tall scroll captures).
  - **Mobile Raw:** `390×844` viewport, `deviceScaleFactor: 3` → **`1170×2532`** PNGs.
  - **Mobile Framed:** `470×930` viewport, `deviceScaleFactor: 3` → **`1410×2790`** PNGs inside a minimal dark phone bezel.
  - **Contact Sheets:** 4×4 overview grids (`2700×2060` PNG) per product via `demo-src/make_contacts.py`.

## 4. Google Drive (v2 - Detailed)
- **v2 Root Folder:** [v2 - Detailed](https://drive.google.com/drive/folders/1xFWFLpHmHtZAjAABt2oENkLBbO7APmpm)
- **Agentic Commerce (17 files):** [Agentic Commerce](https://drive.google.com/drive/folders/194s5JgNqullpgUx0r_pjjba2O9PC574_)
- **VenueOps (17 files):** [VenueOps](https://drive.google.com/drive/folders/1oFYK7x0XcVyir6k9DevHv98JbE4qkTYw)
- **GULFTECH Media (17 files):** [GULFTECH Media](https://drive.google.com/drive/folders/1Lr6IrhkRHh9tSYEGqVE21oIzRPziUzjx)

---
Back to [[GULFTECH]]
