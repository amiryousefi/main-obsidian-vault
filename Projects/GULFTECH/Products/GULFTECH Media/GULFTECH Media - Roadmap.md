---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/media
  - roadmap
---

# GULFTECH Media — Roadmap (v2 AI-First)

> **Strategic direction:** We are selling **GULFTECH Media v2** — an AI-first, white-label niche video & creator network platform for global English (LTR) media brands, educators, B2B networks, and communities, with an optional Web3 governance/tokenomics enterprise add-on. Today's 3-repo codebase (`Gulf-Tech/oxin-tv-{backend,front,panels}`, evolved from the Sweden TodaysCrypto build) is our battle-tested foundation and proof point.

## Now — Proven Foundation (Built Today)
- **3 Core Surfaces Built:** Viewer Web App (React), Publisher/Creator Studio + Admin/Advertiser Control Panel (React), and Laravel API backend (4,121+ backend commits, 3,400+ frontend commits, 2,083+ panel commits).
- **Existing Capabilities:** Custom video player with chapters, subtitles, and end-screen/Subscribe overlays; YouTube channel importer (`oxin-tv-yt-importer`); creator monetization eligibility gates (500 subs / 2,000 watch hrs); monthly admin-split creator payouts + viewer points; Advertiser CRM & Ads Manager (banners, CPM tiers, VAT invoicing); Stripe membership billing (Laravel Cashier); email auth & 2FA.
- **Honest Gap Today:** Backend is on **EOL Laravel 8.12 / PHP 7.3–8.0**; zero AI features (no auto-chapters, no AI subtitles/dubbing, no clip generation, no AI ad pacing); studio edits overlays/chapters/subtitles rather than cutting raw video; no cloud transcoding/ABR pipeline or live streaming yet; **Web3 layer** (Polygon TCG token, MetaMask login, HODL NFTs, governance voting) was stripped out in the June 2026 Oxin TV rebrand (original Solidity contracts remain archived in `TodaysCrypto/Contracts`).

---

## Q1 2027 — Modernize Core & Cloud Video Pipeline
*Goal: Bring the backend off EOL Laravel 8 and add real adaptive video transcoding so the platform is enterprise-grade.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **1.1 Backend & Frontend Modernization** | Upgrade `oxin-tv-backend` from Laravel 8.12 / PHP 7.3–8.0 to **Laravel 12 / PHP 8.3**; replace `beyondcode/laravel-websockets` with Laravel Reverb; update React/Vite frontend & panels to unified GulfTech design system. | XL (5–6 wks) | None | Clean CI passing on PHP 8.3 / Laravel 12; zero critical CVEs. |
| **1.2 Managed Video Transcoding & ABR CDN** | Integrate cloud HLS/DASH transcoding (Mux / Cloudflare Stream / AWS MediaConvert adapter) for automatic 4K/1080p/720p adaptive streaming, thumbnail sprites, and global CDN delivery. | M (3 wks) | 1.1 | Video upload-to-playable <2 min; <1.5s startup time globally. |
| **1.3 YouTube Importer Hardening** | Modernize `oxin-tv-yt-importer` & downloader service into a reliable background queue worker for one-click creator channel onboarding. | S (2 wks) | 1.2 | 98%+ import success rate on creator back-catalogs. |

## Q2 2027 — AI Creator Studio & Viewer Intelligence (Early Access Launch)
*Goal: Ship the AI-first differentiators that cut creator production effort by 80% and unlock global multilingual audiences.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **2.1 Studio AI Copilot (Auto-Chapters & Multilingual Subtitles)** | Automatic speech-to-text transcription on upload → AI generates timestamped **Chapters**, synced **EN/AR/ES/FR subtitles**, SEO titles/descriptions, and viewer **AI Summary & Key Takeaways** rail. | L (4 wks) | 1.2 | 98%+ subtitle accuracy; 100% of uploads auto-chaptered. |
| **2.2 AI Highlight Clip Generator** | Automatically detect high-retention moments in long-form episodes and draft 3–5 vertical 9:16 highlight clips (for YouTube Shorts, Reels, TikTok, X) to drive viewer acquisition back to the owned network. | M (3 wks) | 2.1 | Creators publish 3x more distribution clips per episode. |
| **2.3 AI Voice Dubbing (Beta)** | On-demand neural audio dubbing tracks (English ↔ Arabic, Spanish, German) selectable directly inside the viewer player. | M (3 wks) | 2.1 | 2+ dubbed audio tracks playable seamlessly in player. |

## Q3 2027 — Autonomous Monetization, AI Ads Manager & Dual Revenue Share
*Goal: Turn niche media networks into self-optimizing revenue machines for platform owners, creators, and viewers.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **3.1 AI Revenue & Payout Optimizer** | Automated monthly revenue pool accounting (e.g., 70% Creator / 15% Viewer Rewards / 15% Platform) with Stripe Connect automated USD/EUR/AED payouts and AI RPM recommendations (mid-roll placement, paywall gating). | L (4 wks) | 1.1 | Zero manual spreadsheet payout runs; +10–15% RPM lift. |
| **3.2 AI Ads Manager & Sponsor Copilot** | Upgrade Ads Manager with contextual AI ad matching (aligning B2B sponsors with video transcript topics), automated budget pacing reallocation from low-CTR to high-retention slots, and self-serve advertiser portal. | M (3–4 wks) | 2.1 | +15–25% average sponsor CTR; self-serve ad booking live. |
| **3.3 Live Streaming & Interactive Q&A** | Add low-latency RTMP/WebRTC live streaming with live chat, ticketed live events, and automatic VOD recording into the AI Studio pipeline. | L (4 wks) | 1.2 | Live broadcasts with instant post-stream AI chapters. |

## Q4 2027 — Optional Web3 Enterprise Module & Native Apps
*Goal: Re-introduce the proven TodaysCrypto Web3 architecture cleanly as a toggleable enterprise add-on, plus mobile/TV apps.*

| Milestone | Scope & Technical Detail | Effort | Dependencies | Success Metric |
|---|---|---|---|---|
| **4.1 Optional Web3 & Governance Add-On** | Re-enable audited Polygon smart contracts behind a clean feature flag: custodial + non-custodial wallet login, Governance Token voting with **AI Proposal Briefs**, Membership Pass NFTs, and optional stablecoin creator payouts. | L (4–5 wks) | 3.1 | Toggleable per-deployment in <1 hr; zero Web3 friction for fiat clients. |
| **4.2 White-Label Mobile & Connected TV Apps** | React Native iOS/Android viewer apps + Apple TV / Roku / Android TV templates powered by the Laravel 12 API. | XL (6 wks) | 1.1, 1.2 | App Store / Play Store white-label submission ready. |
| **4.3 Media MCP & Analytics API** | Expose MCP endpoints for media executives ("Which creator cohort drove the highest paid retention this quarter?") and external BI connectors. | M (2–3 wks) | 3.1 | Natural-language executive reporting via MCP. |

## 2028+ — Autonomous Media Network OS
- **AI Programmatic Sponsorship Marketplace:** Cross-network B2B sponsor matching across all GulfTech Media white-label deployments.
- **Interactive AI Video Search:** Semantic search inside every frame and spoken sentence across a 10,000+ video library.

---
Back to [[GULFTECH]]
