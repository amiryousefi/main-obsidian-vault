---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/media
---

# GULFTECH Media - Features and Screens

What GULFTECH Media does today, what it did as TodaysCrypto, and how each claim holds up against the code. Sources: `Gulf-Tech/oxin-tv-backend`, `Gulf-Tech/oxin-tv-front`, `Gulf-Tech/oxin-tv-panels` (as of 2026-09-05), the archived TodaysCrypto screenshots (posted 2026-05-08) and the Persian features report "قابلیت‌های پلت‌فرم رسانه‌ای اکسین".

## Three surfaces

### Viewer web app (Next.js)
- Home with hero carousel, trending, latest, recommended, podcasts, livestreams, channels and playlists sections; categories; channels list and channel pages with subscribe; podcasts; live-streams listing; search with suggestions.
- Custom feed: viewers pick favorite tags and coins (coin tagging was removed in June 2026).
- Custom player: chapters, multi-language subtitles, end-screen layers (channel, subscribe, video), next-media preview, watch-time tracking, Chromecast helper, mini player, likes, comments and replies, bookmarks, watch later, history, reports.
- Membership: "Premium" (formerly "HODL") plans paid by Stripe; profile, notifications, settings, publisher application.
- Advertisers page, FAQ, contact, feedback, newsletter, legal pages.
- Login today: email/password, magic link, password reset. Wallet login (MetaMask / WalletConnect) was removed in June 2026; leftover wallet CSS classes and icons remain.

### Publisher studio (React panels)
- Channel setup and profile, dashboard, my media (videos, podcasts), drafts, playlists.
- Studio: timeline with chapters, subtitles and overlays (channel, subscribe, video), end screens. This is metadata and overlay editing on top of the uploaded video, not cutting or re-encoding the video itself.
- YouTube channel import request and status.
- Comments moderation (all, remembered, mentioned; pin, remember, report).
- Monetize (eligibility: 500 subscribers and 2,000 watch hours), payouts, payment details, invite & earn, score board, 2FA, support.

### Admin panel (React panels)
- Dashboard and traffic logs; videos (hide, delete, bulk actions, status); users; channels and deleted channels; publisher requests; PoA (proof of address) requests; payment details.
- Monetization: monthly budget, qualified channels, payouts, mark as paid, CSV/PDF export; earnings; payment history.
- Membership plans; lottery (monthly draw among members, manual prize payout).
- Ads manager: banner ads campaigns, banner slots by date, buy buttons, CPM tiers 1–5, discount, advertiser CRM (companies), invoices.
- Moderation: reports, forbidden words, hide content, freeze channel, mute user.
- Tags, notifications, email list, feedbacks, messages, settings (including appearance: product name, logo, support email, site URL).

## Screens

New screenshots staged for the vault (TodaysCrypto-era UI, archived from t.me/oxintvdemo):

![[gulftech-media-webapp-wallet-login.png]]
*Viewer login: MetaMask, WalletConnect and email/password with captcha. Wallet login no longer exists in the current code.*

![[gulftech-media-webapp-login-nav-ad.png]]
*Navigation drawer (Categories, Channels, Podcasts, TCG tokens, Governance, FAQ) and a sidebar ad.*

![[gulftech-media-webapp-active-airdrop.png]]
*Active Airdrop modal for TCG token points.*

![[gulftech-media-webapp-tcg-token-dashboard.png]]
*TCG token dashboard with point types and history.*

![[gulftech-media-webapp-share-and-earn.png]]
*Share & Earn: points for views that come through a shared link.*

![[gulftech-media-webapp-custom-feed.png]]
*Custom feed built from favorite tags and coins.*

![[gulftech-media-publisher-monetize.png]]
*Publisher Monetize page with the 500 subscribers / 2,000 watch hours gate.*

![[gulftech-media-publisher-invite-and-earn.png]]
*Publisher Invite & Earn referral analytics.*

![[gulftech-media-publisher-comments.png]]
*Publisher comment moderation (demo engagement comments).*

![[gulftech-media-admin-dashboard.png]]
*Admin dashboard.*

![[gulftech-media-admin-channels-list.png]]
*Admin channels list, including the Bybit channel.*

![[gulftech-media-admin-ads-cpm-settings.png]]
*Ads manager CPM tier settings (tiers 1–5, around $5.00–$5.50).*

Already filed in `Projects/GULFTECH/Demos/assets/`: `oxintv-webapp-home.jpg`, `oxintv-webapp-player.jpg`, `oxintv-webapp-hodl-nft.jpg`, `oxintv-webapp-governance.jpg`, `oxintv-publisher-studio-editor.jpg`, `oxintv-publisher-youtube-import.jpg`, `oxintv-admin-coindesk-channel.jpg`, `oxintv-admin-ads-manager.jpg`.

Note: the live demo `tvdemo.amiryousefi.com` shows the Persian gaming-themed Oxin TV, not this crypto UI. The Telegram post for the demo says its data is not real.

## Built vs. Claimed

| Claim | Source | Status | Evidence |
|---|---|---|---|
| Full YouTube-style video sharing platform | Amir | **Built** | Viewer app, channels, subscriptions, comments, playlists, search, custom feed, custom player. |
| Complete admin and publisher panels | Amir | **Built** | Panels repo has publisher studio and about 22 admin sections. |
| YouTube-like studio including video editing | Amir | **Partly built** | Studio timeline edits chapters, subtitles and overlays/end screens. No cutting, trimming or re-encoding of the video. |
| Shares platform revenue with creators | Amir | **Built (manual payouts)** | Monthly monetization budget divided by monetize points; admin marks payouts paid and exports CSV/PDF. Payout address is a stored ETH address. |
| Shares platform revenue with viewers | Amir | **Points only** | Viewers earn off-chain token points (watch, share, referral). No cash payout to viewers in code. Historically points were claimable as TCG tokens. |
| Deployed for a Swedish client, brand TodaysCrypto | Amir | **Brand verified, Sweden unverified** | Code history and screenshots are TodaysCrypto. Nothing in code or screenshots names Sweden. |
| Entirely Web3/crypto | Amir | **Historical only** | Wallet login, TCG UI, NFT membership, governance and Coinbase were removed in June 2026. Current code is Stripe and email login. |
| Own governance token | Amir | **Historical, contracts exist** | Public `TodaysCrypto/Contracts` has an ERC-20 TCG token with votes and snapshots. Governance UI is gone from current code. |
| Coin value visible via MetaMask, traded outside the platform | Amir | **Not verifiable in code** | Wallet login existed; external trading is Amir's account. |
| Holders could vote on the project | Amir | **Historical** | Governance page in screenshots; ERC20Votes and snapshot in the contract. Removed in June 2026. |
| CoinDesk, ByBit, CoinGecko, WendyO as content partners | Amir | **Channels verified, partnership unverified** | Screenshots show channels CoinDesk, Bybit, CoinGecko and CryptoWendyO. No partner or licence record in code. |
| ByBit sponsored it and bought ads | Amir | **Not verified** | Ads manager exists; no screenshot or code ties an ad campaign to ByBit. |
| White-label niche media ecosystem, three surfaces | PDF | **Mostly built** | Three surfaces exist; appearance settings (name, logo) added Sep 2026. Backend messages are English only; front and panels support English and Farsi. |
| Custom player with chapters, multilingual subtitles, end layers, related | PDF | **Built** | Front `media-player` components and chapter/subtitle APIs. |
| YouTube import | PDF | **Built** | Import request workflow, scheduler, separate importer and downloader services. |
| Membership with card payment | PDF | **Built** | Stripe checkout through Cashier. Alternative crypto payment was removed. |
| Loyalty points | PDF | **Built** | LoyaltyPoint, TokenPoint and MonetizePoint models. |
| Ads: campaigns, banners, buy button, slots, tiered pricing, discounts, click tracking | PDF | **Mostly built** | Campaigns, banners, buy buttons, slots, CPM tiers and discounts exist. Click tracking was not confirmed. |
| Publisher revenue: monthly budget, qualification, payouts, PDF/CSV | PDF | **Built** | Monetization commands, payout exports. |
| Security: 2FA, captcha, reports, hide, freeze, mute, forbidden words | PDF | **Built** | Corresponding controllers and services. |
| Analytics | PDF | **Built (basic)** | Dashboards, traffic logs, channel and video statistics. |
| Transcoding / adaptive streaming | Implied by "full platform" | **Not found** | ffmpeg is a dependency, but no transcoding job or HLS output was found. |
| Live streaming | Implied | **Listing only** | Livestream media type and listing; no ingest or broadcast stack. |

## Related notes

- [[GULFTECH Media - Architecture]]
- [[GULFTECH Media - Web3 and Revenue Model]]
- [[GULFTECH Media - Sweden Case Study]]

---
Back to [[GULFTECH Media]] · [[GULFTECH]]
