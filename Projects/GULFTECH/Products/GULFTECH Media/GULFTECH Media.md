---
created: 2026-12-27
updated: 2026-12-31
status: active
tags:
  - gulftech
  - gulftech/media
  - product
---

# GULFTECH Media

A **YouTube-class, white-label video sharing and niche media ecosystem** combining a full creator studio and advertiser CRM. It was originally built with Web3 tokenomics and governance (TodaysCrypto); Web3 modules can be re-added.

## Product Architecture (3 Core Surfaces)
1. **Viewer Web App:** Custom video player (chapters, subtitles, end-screen overlays, related recommendations), trending carousels, podcasts, personalized feeds by favorite tags/topics, email login (MetaMask/WalletConnect login in the original TodaysCrypto build), Share & Earn, and governance voting (TodaysCrypto build).
2. **Publisher / Creator Studio:** Channel management, YouTube channel import with admin approval and scheduled sync, timeline studio for chapters, subtitles and end-screen/Subscribe overlays, Monetize eligibility gates (e.g., 500 subscribers / 2,000 watch hours), Invite & Earn referral analytics, comment moderation, 2FA, and revenue payouts.
3. **Admin & Advertiser Control Panel:** Multi-thousand-video catalog & channel oversight (with publisher ETH payout addresses), advertiser CRM (company, VAT, billing), Ads Manager with banner slots, CPM tiers & invoicing, membership plans, and moderation reports.

## Original Production Case Study (TodaysCrypto Web3 Build)
- Built on **Web3 / crypto rails** under the TodaysCrypto brand (verified). The Sweden deployment is Amir's account; it isn't verifiable from code or screenshots.
- **Revenue Sharing:** Revenue sharing for creators from a monthly budget; token/point rewards for viewers.
- **Tokenomics & Governance (TodaysCrypto build):** A tradable **Governance Token (TCG)**, viewable via **MetaMask** and traded off-platform, let token holders vote on platform direction, alongside **HODL Membership NFTs** (White & Black editions priced in MATIC). These were removed from the code in the June 2026 Oxin TV rebrand; the TCG contracts remain in `TodaysCrypto/Contracts`.
- **Partner Channels:** Channels on the platform included CoinDesk, Bybit, CoinGecko and CryptoWendyO. Bybit sponsorship and ad campaigns are Amir's account until confirmed.
- **White-Label Niche Positioning:** Per the 23-page features specification (`t.me/oxintvdemo`), the engine adapts cleanly to any niche vertical (education, health, finance, tech, gaming, lifestyle, crypto).
- Related codebases: `Gulf-Tech/oxin-tv-backend`, `Gulf-Tech/oxin-tv-front`, `Gulf-Tech/oxin-tv-panels`.

## Modern Concept UI Demo (2026-12-27)
![[gulftech-media-demo.jpg]]

## Real Production Screenshots (from `t.me/oxintvdemo`)
### Viewer Web App (Home, Player, HODL NFTs, Governance)
![[oxintv-webapp-home.jpg]]
![[oxintv-webapp-player.jpg]]
![[oxintv-webapp-hodl-nft.jpg]]
![[oxintv-webapp-governance.jpg]]

### Publisher Studio (Timeline Editor & YouTube Import)
![[oxintv-publisher-studio-editor.jpg]]
![[oxintv-publisher-youtube-import.jpg]]

### Admin Panel (CoinDesk Channel Analytics & Ads Manager)
![[oxintv-admin-coindesk-channel.jpg]]
![[oxintv-admin-ads-manager.jpg]]

### More TodaysCrypto Screens (2026-12-31)
![[gulftech-media-webapp-wallet-login.png]]
![[gulftech-media-webapp-login-nav-ad.png]]
![[gulftech-media-webapp-active-airdrop.png]]
![[gulftech-media-webapp-tcg-token-dashboard.png]]
![[gulftech-media-webapp-share-and-earn.png]]
![[gulftech-media-webapp-custom-feed.png]]
![[gulftech-media-publisher-monetize.png]]
![[gulftech-media-publisher-invite-and-earn.png]]
![[gulftech-media-publisher-comments.png]]
![[gulftech-media-admin-dashboard.png]]
![[gulftech-media-admin-channels-list.png]]
![[gulftech-media-admin-ads-cpm-settings.png]]

## Implementation Notes (2026-12-31)

Code audit of `Gulf-Tech/oxin-tv-backend`, `Gulf-Tech/oxin-tv-front` (package `gulftech-media-front`) and `Gulf-Tech/oxin-tv-panels` (package `gulftech-media-panels`), plus `ox-tv/oxin-tv-yt-importer`, `ox-tv/oxin-tv-yt-downloader` and the public `TodaysCrypto/Contracts`.

- **Lineage:** TodaysCrypto (2020-11 → 2024-07) → Oxin TV rebrand in `ox-tv` (2026-06-05 → 06-08, crypto features removed, Farsi/RTL added) → GULFTECH Media rebrand in `Gulf-Tech` (2026-09-04 → 09-05). The Gulf-Tech repos are the newest source.
- **Stack:** Laravel 8 API (Passport, Cashier/Stripe, MySQL + MongoDB, websockets), Next.js 12 viewer app, React 17 CRA panels for publisher studio and admin. Uploads go directly to S3/R2 via pre-signed URLs.
- **Built today:** viewer app with custom player (chapters, subtitles, end screens), channels, custom feed, search, podcasts, livestream listing; publisher studio (timeline with chapters, subtitles and overlays), YouTube import, monetize, payouts, invite & earn, comment moderation, 2FA; admin with users, channels, monetization budgets and payouts, membership plans, lottery, ads manager with CPM tiers and advertiser CRM, moderation, reports and appearance settings.
- **Web3 status:** wallet login, TCG token UI, token claiming, HODL NFT membership and governance were removed in June 2026. Current login is email-based and membership is Stripe "Premium". The TCG contracts (ERC-20 with votes and snapshots, reward distribution, vesting; Polygon) remain in `TodaysCrypto/Contracts`. Web3 features should be described as part of the original TodaysCrypto build, or as modules that can be re-added.
- **Revenue sharing:** creators share a monthly monetization budget by monetize points after reaching 500 subscribers and 2,000 watch hours; payouts are recorded and marked paid by admin. Viewers earn off-chain points (watch, Share & Earn, referrals); there is no viewer cash payout in the current code.
- **Not found:** video transcoding or HLS streaming, live ingest, and a video-cutting editor (the studio edits chapters, subtitles and overlays).
- **White-label:** appearance settings (product name, logo, support email, site URL) added in September 2026; viewer app and panels support English and Farsi; backend messages are English only.
- **Deployment:** workflows are legacy TodaysCrypto ones; no GULFTECH deployment pipeline in the repos.

Detailed notes:
- [[GULFTECH Media - Architecture]]
- [[GULFTECH Media - Features and Screens]]
- [[GULFTECH Media - Web3 and Revenue Model]]
- [[GULFTECH Media - Sweden Case Study]]

## 2027 Strategy (AI-first v2)
- [[GULFTECH Media - Roadmap]]
- [[GULFTECH Media - Market and Audience]]
- [[GULFTECH Media - Website Presentation]]

---
Back to [[GULFTECH]]
