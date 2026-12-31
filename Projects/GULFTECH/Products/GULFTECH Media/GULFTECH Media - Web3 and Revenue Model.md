---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/media
---

# GULFTECH Media - Web3 and Revenue Model

How the token, membership and revenue-sharing mechanics worked in the TodaysCrypto era, and what is left in the current GULFTECH Media code. Sources: `TodaysCrypto/Contracts` (public, 2023-05-04), git history of the three `Gulf-Tech/oxin-tv-*` repos, current backend config and controllers, and the archived TodaysCrypto screenshots. Contract addresses are not recorded here; they exist in the deployment history but are not needed for documentation.

## Short answer

- The Web3 layer was real in the TodaysCrypto product (2023–2024): an ERC-20 governance token (TCG) on Polygon, wallet login, token claiming, an airdrop, HODL membership NFTs and a governance page.
- In June 2026 the `ox-tv` rebrand removed wallet/Web3 login, the TCG blockchain integration (Polygon/NFT), Coinbase payments and the NFT membership. Internal points were kept. The September 2026 GULFTECH rebrand kept that de-crypto code and only changed branding, appearance and language.
- **Today GULFTECH Media has no working Web3 feature.** Revenue sharing with creators is an off-chain, admin-managed monthly budget. Viewers earn off-chain points, not money.

## Token contracts (TodaysCrypto era)

| Contract | What it does |
|---|---|
| `TCGToken` | ERC-20 "TodaysCrypto" / "TCG" using OpenZeppelin `ERC20Snapshot`, `ERC20Permit` and `ERC20Votes`. Mints 5,000,000,000 tokens to a distributor address at deployment. Owner can take snapshots (used for airdrops and governance). |
| `RewardDistribution` | Holds a `claimable` mapping per address; users call `claim()` to receive tokens; owner can update claimable amounts and recover tokens. This is how off-chain earned points became on-chain TCG. |
| `TCGVestingWallet` | Vesting wallet for allocated tokens. |

Hardhat config targets Polygon and Mumbai. The token dashboard screenshot says "The TCG is an ERC20 token built on top of Polygon."

`ox-tv/Contracts-main` holds the same contracts as a single zip (2025-08-09); it was not unpacked.

## Wallet login and wallet data

- **Then:** login and sign-up with MetaMask or WalletConnect by signing a message; backend verified the Ethereum signature (`kornrunner/keccak`, `simplito/elliptic-php`).
- **Now:** email/password, magic link and password reset only. Wallet login code was removed in June 2026; leftover wallet CSS and icons remain in the front end. The signature libraries are still in `composer.json`.
- Payout payment details still store an ETH wallet address (validated as `0x` + 40 hex characters) plus street address and VAT. The profile wallet field is a read-only display.

## Airdrop, HODL NFT and governance

- **Airdrop (screenshot):** monthly snapshot on the 1st; TCG holders with 5,000 tokens or more receive 2% APY of their holdings in the same wallet; campaign runs for a limited number of months. The snapshot feature in `TCGToken` supports this. Airdrop distribution itself is not in the app code reviewed.
- **HODL membership NFT (screenshots, Jan 2024 commits):** White and Black editions priced in MATIC on Polygon; holding the NFT boosted token earnings "up to 900 tokens daily". Removed in June 2026 and replaced by Stripe "Premium" membership.
- **Governance (screenshot):** token holders vote on platform direction. `ERC20Votes` and snapshots in the contract support on-chain or snapshot-based voting. The governance UI and TCG token pages were removed in June 2026; leftover images (`governance.svg`, `tcg-tokens.png`, `tcg-distribution.png`) remain in the panels repo.
- **On-chain vs off-chain:** token balances, transfers, NFT ownership and voting were on-chain (Polygon). Earning points, Share & Earn, monetization points and loyalty points were always off-chain in MongoDB. Claiming bridged the two: the platform set claimable amounts and the user claimed TCG from `RewardDistribution`.

## Points systems (still in code)

| System | Storage | Purpose |
|---|---|---|
| Token points ("TCG" points) | MongoDB, off-chain | Viewer and publisher activity rewards. Overview hard-codes a total of 3,500,000,000 tokens (the contract minted 5,000,000,000). |
| Monetize points | MongoDB | Channel monetization score used to split the monthly creator budget. |
| Loyalty points | MongoDB | Viewer loyalty for watching, liked comments and referrals. |

Token point values from `config/points.php`:

| Action | Points | As member (hero) |
|---|---|---|
| Watch a video | 5 | 10 |
| View via share link (to the sharer) | 3 | 3 |
| Referral | 5 | 10 |
| Fill custom feed | 25 | 50 |
| Buy yearly membership | 5,000 | 5,000 |
| Publish a media (publisher) | 500 | – |
| Answer a comment (publisher) | 10 | – |
| Referrer as publisher | 1,000 | – |

Daily watch-token earning uses a member multiplier and a daily cap.

## Revenue sharing

### Creators
- **Eligibility:** 500 subscribers and 2,000 watch hours (shown on the publisher Monetize page).
- **Monetize points:** views, likes, subscribes and referrals earn channel points; member (hero) engagement counts more (for example a like from a member is 150 points vs 50 from a non-member).
- **Daily calculation:** the month's monetization budget is divided by total active monetize points, and each channel gets its share of points. Admin sets the budget for a future month.
- **Payout:** recorded against the channel's verified payment details (ETH address). Admin marks payouts as paid and exports CSV/PDF. There is no automatic on-chain payout in the current code.
- An older earnings calculation path still exists and looks suspicious (a query is reassigned instead of summed); worth checking before relying on historical earnings figures.

### Viewers
- Viewers earn token points for watching, sharing (Share & Earn), referrals, custom feed setup and membership.
- **Share & Earn:** the sharer gets points when someone views a shared video, with anti-abuse rules (same user counted once per 30 days; anonymous visitors limited per IP).
- Historically these points were claimable as TCG tokens (minimum 500 TCG, MetaMask connected). Today they are internal points with no cash or token redemption in code.
- The membership page in the TodaysCrypto UI said 50% of membership sales and 50% of creator earnings go to the monetization engine that pays creators. This is UI copy; the budget is set by admin in code.

### Other
- Monthly lottery draws a random member and records a manual prize payout.
- Membership is paid by Stripe through Laravel Cashier.

## What to say publicly

- Accurate: "Originally built as a Web3 video platform (TodaysCrypto) with its own Polygon governance token, wallet login, NFT membership and token rewards; the current GULFTECH Media codebase keeps the points, monetization and ads engine and can have Web3 modules re-added."
- Avoid presenting MetaMask login, TCG token, HODL NFTs or governance as current features of the shipped code.

## Related notes

- [[GULFTECH Media - Architecture]]
- [[GULFTECH Media - Features and Screens]]
- [[GULFTECH Media - Sweden Case Study]]

---
Back to [[GULFTECH Media]] · [[GULFTECH]]
