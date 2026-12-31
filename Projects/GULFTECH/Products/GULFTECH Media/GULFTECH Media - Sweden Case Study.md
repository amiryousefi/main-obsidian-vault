---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/media
---

# GULFTECH Media - Sweden Case Study

The TodaysCrypto deployment: what Amir says, and what the code and archived screenshots show. Each point is marked **Amir's account**, **Verified (code)**, **Verified (screenshots)** or **Not verified**.

## Summary

TodaysCrypto was a crypto-news video platform built on this codebase between 2020 and 2024. The code history and the screenshots confirm the brand, the Web3 features and the presence of channels named CoinDesk, Bybit, CoinGecko and CryptoWendyO. The Swedish client, the legal partnership agreements and ByBit's sponsorship are Amir's account only; nothing in the code or screenshots confirms them.

## Deployment and client

| Point | Status | Evidence |
|---|---|---|
| The platform was built and run as **TodaysCrypto** | Verified (code, screenshots) | Backend history starts 2020-11-16 with merges from `TodaysCrypto/...` branches; front package was named `todayscrypto`; deployment workflows use TodaysCrypto host paths; all 49 archived screenshots show the TodaysCrypto logo. |
| Client was in **Sweden** | Amir's account | No country or client name in code or screenshots. The about-page assets include founder avatar images with first names, which do not establish a country. |
| Built **entirely on Web3/crypto** | Verified for 2023–2024 (code, screenshots) | Wallet login (MetaMask, WalletConnect), TCG token dashboard, airdrop, HODL NFT membership, governance, crypto price sidebar, coin tagging. Removed in June 2026. |
| Own governance token, visible via MetaMask, traded outside the platform | Partly verified | `TodaysCrypto/Contracts` (2023-05) defines the ERC-20 TCG token with votes and snapshots on Polygon; the token dashboard says "connect your wallet" and describes TCG as a governance token. External trading is Amir's account. |
| Holders could vote on the project | Verified (screenshots), supported (code) | Governance page in the archived screenshots; `ERC20Votes` and snapshot support in the contract. |
| HODL Membership NFTs, White and Black editions in MATIC | Verified (screenshots) | Archived HODL membership screenshot; NFT membership code added January 2024, removed June 2026. |

## Content partners

| Partner | Status | Evidence |
|---|---|---|
| CoinDesk | Channel verified (screenshots) | Admin channel overview (filed as `oxintv-admin-coindesk-channel.jpg`); channel list on the viewer home. |
| ByBit | Channel verified (screenshots) | "Bybit" appears as a published channel in the admin channels list and on the viewer home channel list. |
| CoinGecko | Channel verified (screenshots) | "CoinGecko" is the top channel on the viewer home channel list. |
| WendyO | Channel verified (screenshots) | "CryptoWendyO" appears on the viewer home channel list and as a channel in the admin videos list. |
| Partnerships were legal / licensed collaborations | Amir's account | No partner, licence or agreement record in code. Channels could also have been imported from YouTube through the import feature. |

![[gulftech-media-admin-channels-list.png]]
*Admin channels list with Bybit and other crypto channels (public channel names only).*

## Sponsorship and ads

| Point | Status | Evidence |
|---|---|---|
| Platform had an ads system with banner campaigns, slots, buy buttons, CPM tiers and advertiser CRM | Verified (code, screenshots) | Ads manager in admin; CPM tier settings around $5.00–$5.50; sidebar ads visible on the viewer app. |
| ByBit sponsored the platform and bought ads | Not verified | No screenshot or code record links a campaign or sponsor to ByBit. |

![[gulftech-media-admin-ads-cpm-settings.png]]
*CPM pricing tiers in the ads manager.*

## After TodaysCrypto

- 2024-07: last TodaysCrypto-era commits.
- 2026-05-08: screenshots and the Persian features report posted on `t.me/oxintvdemo`, presenting the platform as the "Oxin media platform".
- 2026-06: rebranded to Oxin TV and de-crypto'd; Farsi/RTL and gaming categories added. `tvdemo.amiryousefi.com` shows this Persian gaming theme.
- 2026-09-04/05: copied to the `Gulf-Tech` org and rebranded as GULFTECH Media.

## Suggested case-study wording

"GULFTECH Media began as TodaysCrypto, a crypto video platform with its own Polygon governance token, wallet login, NFT memberships and revenue sharing for creators and viewers. Channels on the platform included CoinDesk, Bybit, CoinGecko and CryptoWendyO." Add Sweden, "legal partners" and the ByBit sponsorship only with Amir's confirmation or supporting documents.

## Related notes

- [[GULFTECH Media - Web3 and Revenue Model]]
- [[GULFTECH Media - Features and Screens]]

---
Back to [[GULFTECH Media]] · [[GULFTECH]]
