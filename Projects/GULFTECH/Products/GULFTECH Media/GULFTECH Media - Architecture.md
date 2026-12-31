---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/media
---

# GULFTECH Media - Architecture

Technical audit of the GULFTECH Media codebase, based on reading the GitHub repositories on 2026-12-31 (read-only, through the GitHub API, nothing cloned), plus the 49 archived TodaysCrypto screenshots and the 23-page Persian features report from `t.me/oxintvdemo`. No secret values or contract addresses are included.

## Repositories

| Repo | Role | History and state |
|---|---|---|
| `Gulf-Tech/oxin-tv-backend` | Laravel API for viewers, publishers and admin (private, PHP) | Created 2026-09-04. 4,121 commits, first commit 2020-11-16. History comes from the TodaysCrypto repos (merges from `TodaysCrypto/...` branches), then `ox-tv` (June 2026), then the GULFTECH rebrand (Sep 4–5, 2026, PRs #1–#4). Last push 2026-09-05. Branches: `main`, `docs/env-example`. |
| `Gulf-Tech/oxin-tv-front` | Viewer web app (private, JavaScript). npm package renamed `todayscrypto` → `gulftech-media-front` | Created 2026-09-04. About 3,400 commits from 2021-03 to 2026-09-05 (6 GULFTECH PRs). Branches: `main`, `docs/env-example`. |
| `Gulf-Tech/oxin-tv-panels` | Publisher studio, admin panel and publisher landings in one React app (private, JavaScript). npm package `gulftech-media-panels` | Created 2026-09-04. 2,083 commits from 2021-02 to 2026-09-05 (6 GULFTECH PRs). Branches: `main`, `docs/env-example`. |
| `ox-tv/oxin-tv-backend` (public), `ox-tv/oxin-tv-front`, `ox-tv/oxin-tv-panels` | The Oxin TV originals | Created 2025-08-09. Last pushes 2026-06-08. The Gulf-Tech copies contain the same June 2026 `ox-tv` commits (for example backend `f9b856a`, front `71d24da`, panels `ece5e13`), so Gulf-Tech is the newest source. `ox-tv/oxin-tv-backend` has about 80 branches. |
| `ox-tv/oxin-tv-yt-importer` | Separate Laravel service that imports YouTube channels (private, PHP) | History 2022-09 to 2023-10, housekeeping commit 2026-06-05. Uses `athlon1600/youtube-downloader`. |
| `ox-tv/oxin-tv-yt-downloader` | Small Flask + pytube download service with a "still video" (black screen) detector (private, Python) | One commit, 2026-06-05. |
| `TodaysCrypto/Contracts` | TCG token smart contracts (public, Hardhat, Solidity 0.8.9) | One commit, 2023-05-04. See [[GULFTECH Media - Web3 and Revenue Model]]. |
| `ox-tv/Contracts-main` | Copy of the contracts as a single zip (private) | One commit, 2025-08-09. Not unpacked. |

Searches `org:OxinGame-dev tv` and `user:amiryousefi tv` returned nothing. There is no OxinGame-dev copy of the media platform.

## Stack

- **Backend:** PHP 7.3/8.0, Laravel 8.12 (end-of-life), Laravel Passport 10 (API tokens), `amir/laravel-permission` (roles user / publisher / admin), Laravel Cashier 13 (Stripe), `beyondcode/laravel-websockets` + Pusher protocol (notifications), MongoDB via `jenssegers/mongodb` (points and watch time), MySQL (everything else), Redis client `predis`, `php-ffmpeg` (dependency; no transcoding job found), `intervention/image` (thumbnails), `mantas-done/subtitles` (SRT → VTT), dompdf and maatwebsite/excel (payout PDFs and CSVs), Google2FA, captcha, iDenfy identity client (legacy). `kornrunner/keccak` and `simplito/elliptic-php` (Ethereum signature checks) are still listed in composer.json although wallet login was removed.
- **Viewer front:** Next.js 12.3, React 17, Tailwind 2, react-query 3, Stripe.js, pusher-js, Swiper/Slick, postcss-rtlcss. No web3 library in package.json.
- **Panels:** Create React App 4 + CRACO, React 17, react-router 5, Tailwind 2, Chart.js 3, video.js 7 with `videojs-overlay` (studio overlays), Flow.
- **Storage:** disks for local, public, S3 and Cloudflare R2. Uploads go straight to S3 or R2 through pre-signed URLs (`S3Controller`). In June 2026 the ox-tv backend switched media reads to local storage.

## Structure

- **Backend** (about 850 files): `app/Http/Controllers/` (about 50 controllers), `routes/partial-routes/` (37 route files grouped as public, logged-in user, `publisher/`, `admin/`), `app/Models/` (about 60 models), `app/Listeners/` (points and statistics reactions to events), `app/Console/Commands/` (monetization, recalculation, security, S3 migration), `app/Services/` (ads, 2FA, auth), `app/TCNotification/`, `resources/lang/en/` (backend messages, English only).
- **Front:** `src/pages/` (home, show, channels, category, search, podcasts, live-streams, membership, me/*, publisher application, advertisers, legal), `src/parts/`, `src/components/` (custom `media-player` with chapters, captions, end-screen layers, Chromecast helper, mini player), `src/i18n/`.
- **Panels:** `src/publisher/` (dashboard, my media, studio, playlists, channel, comments, monetize, payout, invite & earn, score board, import request, payment details, profile/security, support), `src/admin/` (dashboard, traffic logs, videos, users, channels, deleted channels, CRM companies, earnings, monetization, payment history, payment details, feedbacks, PoA requests, publisher requests, messages, membership plans, notifications, lottery, tags, reports, email list, ads manager, settings), `src/landings/` (how it works, monetize), `src/i18n/`.

## Media pipeline, streaming and live

- **Upload:** publisher or admin uploads directly to S3/R2 with a pre-signed URL, or the file is posted to the API. Duration is sent by the client. Thumbnails are resized to six widths.
- **Transcoding:** `php-ffmpeg/php-ffmpeg` and `config/video.php` (ffmpeg/ffprobe paths) are present, but there is no `app/Jobs` folder, no HLS/`.m3u8` handling and no transcoding step in `VideoController::store`. Treat transcoding and adaptive streaming as **not built** in this code.
- **Playback:** custom HTML5 player in the front end with chapters, multi-language subtitles (VTT), end-screen overlays (channel, subscribe, video), next-media preview, watch-time tracking and a Chromecast helper.
- **Live:** a `livestream` media type (added 2026-06-08 in ox-tv) with a public `/live-streams` listing and home section. This is a listing of items marked as livestreams. No live ingest, RTMP or live chat server was found.
- **Media types:** video, podcast, livestream.

## YouTube import

- Publisher requests a channel import (`POST channels/request-import`); admin accepts it and marks it completed. `PUT yi/channels/sync-request` and `auto-import` control syncing.
- The scheduler runs `auto_import` every minute. It marks one eligible channel as "sync" at a time (default every 4 hours per channel).
- The external importer service posts videos to `POST yi/videos` with file URL, thumbnail, subtitles (converted to VTT) and hashtags from the description. Imported videos are published, except for one hard-coded user id that gets drafts.
- `YIClient` reads import stats from the importer service.

## Deployment

- GitHub workflows are legacy TodaysCrypto ones on self-hosted runners: backend `cl-beta` and `dev` branches (`git pull`, `composer install`, `migrate`), front and panels `closed-beta` (`npm run build`, `pm2 restart`). Their working directories are old TodaysCrypto host paths. No GULFTECH deployment workflow exists.
- Configuration comes from `.env` (tracked `.env.example` files were added on 2026-09-05). Product name, logo, support email and public site URL come from the `appearance` option, editable by admin and exposed at public `GET /api/appearance`.

## Activity timeline

| When | What |
|---|---|
| 2020-11 → 2024-07 | TodaysCrypto development (backend from 2020-11, panels from 2021-02, front from 2021-03). Last TodaysCrypto-era commits: backend 2024-07-05, front 2024-07-18. |
| 2023-05 | TCG contracts committed; wallet login, token claim and claimable-points jobs added. |
| 2024-01 | HODL NFT membership pages and Polygon NFT service added. |
| 2026-06-05 → 06-08 | `ox-tv` rebrand to Oxin TV in five "remove crypto" phases: crypto market sidebar and ad networks removed; wallet/Web3 login removed; TCG blockchain (Polygon/NFT) stripped, internal points kept; Coinbase payments removed (Stripe only); NFT membership stripped; legal copy de-crypto'd, "Hodl" → "Premium". Then Farsi/RTL, gaming categories, Farsi demo titles, livestream media type. |
| 2026-09-04 → 09-05 | GULFTECH rebrand: appearance settings and public appearance API, English default language, GULFTECH visual tokens, panels i18n (English default, RTL from locale), package renames to `gulftech-media-front` / `gulftech-media-panels`, leftover TodaysCrypto/Oxin TV/TCG/Hodl copy removed, legal CMS placeholders, tracked `.env.example`. |

## Related notes

- [[GULFTECH Media - Features and Screens]]
- [[GULFTECH Media - Web3 and Revenue Model]]
- [[GULFTECH Media - Sweden Case Study]]

---
Back to [[GULFTECH Media]] · [[GULFTECH]]
