---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/venueops
---

# VenueOps - Architecture

Technical audit of the VenueOps codebase, based on reading the GitHub repositories on 2026-12-31, merged with Haj A's read-only check of both live servers on the same day. No secret values are included.

## Repositories

| Repo | Role | Notes |
|---|---|---|
| `OxinGame-dev/oxin-automation` | Main, actively developed codebase (private, PHP) | Created 2025-03-28. Latest commit on `main`: 2026-12-04 (PR #355, per-station recent-user history). About 1,054 commits on `main`, 209 branches, 355 PRs (345 merged, 5 closed, 5 open), no standalone issues. |
| `Gulf-Tech/oxin-automation` | GULFTECH-rebranded copy, "Gulf Tech Oxin Automation product" (private) | Shares history with the OxinGame repo up to `6898689` (2026-08-20, PR #328). After that it has 28 commits of its own (2026-09-04 to 2026-09-05, PRs #1–#5, all merged). It does **not** include the 58 OxinGame commits made after 2026-08-20. Branches: `main`, `docs/env-example`. |

## Stack

- **Backend:** PHP 8.2+, Laravel 12 (started from the Laravel Livewire starter kit).
- **UI:** Livewire 3 + Volt, Flux UI 2, Tailwind CSS 4, Vite 6, Chart.js 4 (dashboard charts), Jalali date picker.
- **Realtime:** Laravel Reverb (WebSockets) with Laravel Echo / pusher-js. Events include `GameStationStatusChanged` and `GameStationQueueChanged`.
- **Data:** MySQL (operational data) plus MongoDB (`mongodb/laravel-mongodb`; archived invoice items in the `game_station_invoice_items` collection).
- **Auth and access:** session guard `admin` for staff; Laravel Passport for the API; `spatie/laravel-permission` for roles and permissions; `spatie/laravel-settings` for settings groups.
- **Localization:** `morilog/jalali` for the Persian calendar. Default locale is `fa`, timezone `Asia/Tehran` (OxinGame repo).
- **Other packages:** `maatwebsite/excel` (report exports), `dedoc/scramble` (API docs), `ipe/smsir-php` (SMS), `ext-soap` (Mellat gateway).
- **Tests:** Pest. Feature tests are mostly starter-kit auth tests plus `InternalWalletCreditTest`; unit tests cover board-game sessions, session history, iCafe sync, and website wallet support.

## Directory structure (OxinGame repo, about 700 files)

- `app/Livewire/`: 55 operator-panel components (stations, queue, users, reception, transactions, branches, tickets, bookings, kiosks, settings, dashboard charts, reports).
- `app/Models/`: 30 models (see Data model).
- `app/Services/`: business logic, including `GameStationService`, `BoardGameSessionService`, `PricingService`, `WalletService`, `BookingInvoiceService`, `DashboardGameMetricsService`, `DailyReportMetricsService`, `GameStationInvoiceArchiveService`, `ReferralService`, `JibitService`, `SMSIR`, `PaymentGateway/Mellat`, `PaymentGateway/SamanPcPos`, `ShahrPosPaymentService`, and the `ICafeCloud/` sync services.
- `app/Console/Commands/`: about 32 commands (iCafe pulls and imports, revenue recalculation, daily report SMS, birthday SMS, ticket auto-close, play-time calculation, and others).
- `app/Http/Controllers/API/`: REST API for admin, user, shop, and internal (website) clients.
- `routes/`: `web.php` (operator panel), `api.php` plus `routes/api/v1/{admin,user,shop,internal,auth}/`, `console.php` (scheduler), `channels.php`.
- `database/migrations/`: 105 migrations (2025-03 to 2026-09). `database/settings/`: Spatie settings migrations.
- `deploy/supervisor/`: worker configs (queue worker, iCafe enrich worker, Reverb).
- `scripts/`: deploy, backup, and cutover scripts for the production and branches servers.
- `docs/`: deployment docs for both servers, the multi-branch plan, the iCafe PC session sync plan, the iCafe 4-week pilot results, the website top-up internal API, and an API endpoints PDF.
- `.github/workflows/`: beta, production, and branches deploys, lint, tests. `.gitlab-ci.yml`: legacy beta deploy.
- No Docker / Sail compose file is committed (Sail is only a dev dependency).

## Modules and routes (operator panel, `routes/web.php`)

All panel routes sit behind `auth:admin` and the `admin.branch` middleware, and most also check a permission.

| Module | Route(s) | Component |
|---|---|---|
| Dashboard | `/dashboard`, `/dashboard/overview`, `/dashboard/revenue`, `/dashboard/sessions`, `/dashboard/users` | Blade views plus `Dashboard/*` chart components |
| Reception (check-in / registration / charge) | `/reception` | `UsersCreate` |
| Users | `/users`, `/users/{id}` | `UsersList`, `UsersUpdate` (profile, charge, bonus, block/unblock, NID verification) |
| Transactions | `/transactions`, `/transactions/create` | `TransactionsList`, `TransactionsCreate` |
| Website charges | `/transactions/website-payments` | `WebsitePaymentRequests` (transactions with source `website`, filter by iCafe sync status) |
| Stations grid | `/game-stations`, `/game-stations/create`, `/game-stations/{id}`, `/game-stations/{id}/games` | `GameStationList`, `GameStationCreate`, `GameStationGame` |
| Station revenue | `/game-stations/revenue`, `/game-stations/daily-revenue` | `GameStationRevenue`, `GameStationDailyRevenue` |
| Queue / turn management | `/game-station-queues` | `GameStationQueue` |
| Tickets | `/tickets`, `/tickets/{id}`, `/tickets/departments...` | `Ticket/*` |
| Managers and roles | `/admins...`, `/roles...` | `AdminsList/Create`, `RolesList/Create` |
| Branches | `/branches...` | `BranchList`, `BranchCreate` |
| Monthly reports | `/reports/monthly`, `/reports/download` | `MonthlyReports` plus Excel exports |
| Bookings | `/booking`, `/booking/current`, `/booking/create` | `BookingList`, `BookingItemCurrentList`, `BookingCreate` |
| Catalog and extras | `/games...`, `/kiosks...`, `/additional-services...` | games, kiosks, additional services |
| Settings | `/settings/{profile,password,general,pricing-table,kiosk,icafe,icafe-api-keys,admin-sms-alerts,pc-pos,proxy}` | settings components |

Root `/` redirects to `/reception`.

**API (`routes/api/v1`):**
- Admin API: login, game stations, iCafe health check, user search/create/update/top-up, media, Shahr POS pending/result.
- User API (customer-facing, used by the website): auth, OTP/verify, email verification, profile and balance, wallet charge/top-up (Mellat), booking invoices, station availability and price table, station status and statistics, tickets, media.
- Shop: `send-sms`.
- Internal server-to-server API for the OxinGame website (`routes/api/v1/internal/wallet.php`): status, member lookup, top-up eligibility, wallet credit. Protected by IP allow-list, client credentials, a configured client id, and idempotency keys.

## Data model (main entities)

- **Branch**: name, subdomain, slug, address, phone, active flag, and per-branch iCafe Cloud credentials and sync timestamps.
- **User** (customer/member): first/last name, national ID, phone, email, balance, bonus, play time, birth date, gender, nickname, banned flags, referral code, NID verification time, home `branch_id`, iCafe ids and stub fields.
- **Admin** (staff): `branch_id` (null means super admin), active flag, roles and permissions.
- **GameStation**: station with a type and status, `branch_id`, revenue columns, current session.
  - Types (`GameStationType`): PC, PS5, Simulator, BoardGame, Other, plus Xbox, PS3, PS4, Will.
  - Statuses: Playing, Free, Maintenance, Disabled.
- **GameStationGroup**, **Game**, **Pricing** (pricing table with options and time limits), **AdditionalService**.
- **GameStationSession**: start/stop, duration, prepaid/postpaid, board-game fields, admin columns. **GameStationSessionParticipant**: board-game players and guests, including unregistered hosts.
- **GameStationInvoice** / **GameStationInvoiceItem**: billing per session, payment status and method, payment breakdown, discounts, additional services. Paid items are archived to MongoDB.
- **GameStationQueue**: branch, user, station type, description, operator, notified/completed timestamps.
- **Transaction**: charge, bonus, discount, debt settlement, balance adjustment. Source: website, admin, reception, kiosk, system. Includes payment methods, bank, tracking number, iCafe sync status, website attribution.
- **Payment**, **ShahrPosPaymentRequest**, **BookingInvoice** / **BookingInvoiceItem**, **Kiosk**.
- **Ticket**, **TicketDepartment**, **TicketMessage**, **Note**, **Media**, **Otp**, **IdempotencyKey**, settings models.

## Multi-branch design

- Built in May 2026 (PRs #309–#318, branch names prefixed `ai-`, which here is just a branch-naming prefix, not AI functionality). Documented in `docs/multi-branch-plan.md`.
- `branch_id` is on users (home branch), admins, game stations, transactions, sessions, invoices, invoice items, kiosks, additional services, and queues.
- `BindAdminBranchContext` middleware plus `BranchScope` / `ScopesToCurrentAdminBranch` scope queries. Branch-scoped admins see their own branch. Super admins can pick one branch or "all branches" through the branch filter on lists and dashboards.
- Users are shared across branches: reception looks users up globally by national ID. Branch admins can read users from other branches and start sessions for them, but debt settlement and deletion are limited to the home branch.
- Optional subdomain tenancy: `BranchHostParser` maps `{subdomain}.{root}` to a branch when `BRANCH_ROOT_DOMAINS` is set. **Live:** subdomain routing is not enabled.
- iCafe credentials and the iCafe enable switch are per branch. Sync commands accept `--branch=`.
- Known gaps listed in the plan: bookings, payments, and Shahr POS requests are not branch-scoped. Some reporting commands were listed as aggregating across branches at the time the plan was written.

## Roles and permissions

- Permissions are on the `admin` guard (about 70 permissions in `PermissionsSeeder`), grouped by area: dashboard charts, admins, roles, branches, users (create/update/delete, balance charge, bonus charge), transactions, game stations (including session start/stop/delete and revenue), queue (list/create/notify/complete/delete), tickets and departments, bookings, kiosks, additional services, games, notes, SMS sending, reports, and system settings.
- **Repository:** `DefaultRolesSeeder` creates a single `admin` role. Other roles are managed in the Roles UI.
- **Live observation (Haj A, 2026-12-31):** the roles in use are **Super Admin**, **admin**, and **operator**.
- Station session deletion is gated by `game-station-session-delete` (added 2026-08-20).

## Payments and card readers

- **Wallet:** prepaid balance plus bonus. Charges come from reception, admin, kiosk, or the website.
- **Card readers (POS):** Saman PC-POS (`SamanPcPos`, terminal selection in settings) and Bank Shahr POS (`ShahrPosPaymentService`, pending requests polled through the admin API). Multi-payment (mixed cash/card) and debt settlement through POS are supported.
- **Online gateway:** Mellat (`PaymentGateway/Mellat`) for customer wallet top-ups through the user API.
- **Identity check:** Jibit (`JibitService::matchingNidWithPhone`) matches national ID to phone number.
- **SMS:** SMS.ir templates for welcome, OTP, wallet changes, low balance, queue turn ready, payment success, ticket replies, daily report, birthday, and operator login.

## Integrations

- **iCafe Cloud** (PC cafe management): members, balances, PC stations and status, session/billing logs. Pulled on a schedule and imported into invoices (MySQL plus Mongo archive). Top-ups are pushed back to iCafe. Per-branch credentials.
- **OxinGame website:** internal wallet top-up API and the website payment requests screen.
- **Game station webhook:** optional outbound webhook of active sessions (`GAME_STATION_WEBHOOK_*`).
- **Kiosks:** self-service terminals per branch.

## Scheduled jobs (`routes/console.php`)

iCafe PC status sync (every minute), billing export pull (hourly, 06:00–23:00), fast session-log import (hourly), member enrichment dispatch (hourly), yesterday-final sync (00:05), daily report SMS (00:15), birthday SMS (11:00), inactive ticket closing (12:00), active sessions webhook (every minute), revenue recalculation (every 4 hours), iCafe user sync (hourly), pending top-ups and unregistered-user sync (every 5 minutes). The iCafe pilot doc (2026-09-29) says production cron was still off pending sign-off.

## Deployment configuration

- GitHub Actions: `deploy-to-production-server.yml` (push to `production`, self-hosted runner `production`), `deploy-to-branches-server.yml` (push to `branches-version`, runner `branches`), `deploy-to-beta-server.yml` (push to `main`, runner `beta`), plus `lint.yml` and `tests.yml`.
- Release layout: `releases/<stamp>-<sha>` plus `shared/` (.env, storage) and a `current` symlink. The server clones from GitHub. Production deploys back up MySQL and Mongo first, and production migrations are run manually after deploy. Branches deploys migrate automatically, and their MySQL backup is optional.
- Supervisor runs the queue worker (`default,notifications,icafe_sync`), the enrich worker (`icafe_enrich`), and Reverb.

### Live deployments (oxin-services.ir / branches.oxin-services.ir)

*Sources: repository docs and code, merged with Haj A's read-only check of both live servers on 2026-12-31. Unless marked as coming from the repo, the details below are live observations. Items that Haj A inferred are labeled **(inferred)**. Operational problems are in [[VenueOps - Operations and Known Issues (2026-12-31)]].*

#### Topology

- **https://oxin-services.ir** is the main/production server and runs the **Punak** branch. Nginx serves `/var/www/production/current/public`; `/` redirects to `/reception`. Punak is the **پونک (Pounak)** branch shown in the screenshots and named as branch 1 in `docs/icafe-4-week-pilot-and-next-steps.md`.
- **https://branches.oxin-services.ir** is a separate deployment of the same repo, served from `/var/www/branches/current/public`. It runs **Golestan, Star Mall, Mirfendereski, and Khaneh Esfahan** together in one app, not as per-branch instances. It also holds an idle copy of Punak (165 stations), unused since 2026-11-14.
- **Mapping note:** Haj A inferred that Punak runs on the main domain and the other branches on the branches domain **(inferred)**. This is supported by today's branch-server sessions coming from Golestan and Star Mall, and by the Punak station counts.
- **Databases:** each deployment has its own MySQL 8.0 database `oxin_automation`. Production also has a local MongoDB (`session_logs` about 199K documents, archived invoice items about 384K). The branches server uses the staging server's MongoDB.
- **No sync or replication between the two deployments.** Each syncs separately with iCafe Cloud (`app/Services/ICafeCloud/`). Production reaches iCafe through an SSH SOCKS tunnel via the branches server. Both send session webhooks to a local Python monitor in `/opt/game_session_monitor/` **(inferred)**.
- **Live usage:** subdomain routing exists in code but is **not enabled** live. Kiosk and booking modules exist but are unused. Pricing is per station (default, 1–4 controllers, VIP).
- **Website top-ups:** the repo docs name the OxinGame website as the caller of the internal wallet API. Haj A marks the caller as likely the OxinGame website **(inferred)** and says live usage is unconfirmed. Related repo: `OxinGame-dev/new-oxin-website`.
- **History from repo docs:** the branches server moved to the release layout on 2026-07-25, and production on 2026-08-04. A temporary validation host for production was decommissioned on 2026-09-22. Haj A notes that `docs/multi-branch-plan.md` is partly outdated.

#### Running stack and hosting

| Item | Repository | Live (Haj A, 2026-12-31) |
|---|---|---|
| PHP | `composer.json` requires `^8.2` | PHP 8.3 FPM (compatible with the constraint; the deploy script reloads `php8.3-fpm`) |
| Framework | Laravel `^12.0` | Laravel 12.25 |
| UI | Livewire (via Volt and Flux), Volt `^1.7`, Flux `^2`, Tailwind `^4`, Vite `^6`, Chart.js `^4` | Livewire 3.6 + Volt, Flux, Blade, Vite, Tailwind 4, Chart.js |
| API auth | Laravel Passport | Laravel Passport |
| Databases | MySQL and MongoDB defaults in `.env.example` | Separate local MySQL 8.0 on each server; local MongoDB on production; branches use staging MongoDB |
| Queues, cache, sessions | `.env.example` uses database drivers and also lists Redis settings | MySQL for queues, cache, and sessions; no Redis |
| Realtime | Laravel Reverb; `.env.example` default port is 8080 | Laravel Reverb on port 6001, proxied at `/app`, with Laravel Echo; matches the production deployment doc |

- **Hosting:** Ubuntu 24.04, nginx 1.24, Let's Encrypt certificates via certbot, and Supervisor for queue workers and Reverb.
- **Releases:** the current release sits behind a `current` symlink, old releases are kept in `releases/` (3 retained), and `.env` and storage are in `shared/`, under `/var/www/production/` and `/var/www/branches/`.

#### Deployment flow and current versions

| Item | Repository docs and config | Live observation (Haj A, 2026-12-31) |
|---|---|---|
| Production | `.github/workflows/deploy-to-production-server.yml` deploys on push to `production` through a self-hosted `production` runner. `docs/production-server-deployment.md` describes running `scripts/deploy-production-server.sh`, with deploy branch `production` (or `main` when ahead). | Deploys are **manual**, using `scripts/deploy-production-server.sh` (backup, clone, build, cache, switch symlink; migrations manual). The production runner is **inactive**. Running `main` at `d1c6b34`, deployed 2026-12-04. |
| Branches server | `.github/workflows/deploy-to-branches-server.yml` auto-deploys on push to `branches-version`. The script runs migrations automatically; the MySQL backup is optional. | Same flow **(live)**: the `branches-version` workflow runs `scripts/deploy-branches-server.sh` with automatic migrations. Running `9b07da8` from 2026-10-10, which is also the current head of `branches-version`. |

The production GitHub workflow and `.gitlab-ci.yml` still point at the legacy path `/var/www/html/oxin-automation` (see the Operations note).

#### Roles

- **Repository:** `DefaultRolesSeeder` creates a single `admin` role; other roles can be created in the Roles UI. An admin with no `branch_id` acts as a super admin.
- **Live observation (Haj A):** the roles are **Super Admin**, **admin**, and **operator**.

#### Scheduler jobs

The jobs defined in `routes/console.php` are listed above. **Live:** the branches server runs the scheduler through cron. **Production's cron entry is commented out**, so scheduled jobs may not run there. This matches the comment in `routes/console.php` and the 2026-09-29 iCafe pilot doc, which say production cron stays disabled until Phase 9 go-live.

#### Backups

- **Live:** the production deploy script dumps MySQL and MongoDB to zip files under `/root` on every deploy. ParsPack takes nightly snapshots of the production server.
- **Branches server (repo):** `scripts/deploy-branches-server.sh` takes a MySQL backup only when `RUN_DB_BACKUP=1`. Haj A did not report any other backups for the branches server.

#### Active stations per branch (live, 2026-12-31)

| Branch | Deployment | PC | PS5 | Simulator | BoardGame | Other | Total |
|---|---|---:|---:|---:|---:|---:|---:|
| Punak | `oxin-services.ir` | 100 | 40 | 10 | 0 | 20 | **170** |
| Golestan | `branches.oxin-services.ir` | 0 | 42 | 5 | 0 | 5 | **52** |
| Star Mall | `branches.oxin-services.ir` | 0 | 35 | 7 | 40 | 5 | **87** |
| Mirfendereski | `branches.oxin-services.ir` | 30 | 19 | 0 | 0 | 0 | **49** |
| Khaneh Esfahan | `branches.oxin-services.ir` | 0 | 19 | 2 | 0 | 6 | **27** |
| **Total** | | **130** | **155** | **24** | **40** | **36** | **385** |

The branches server accounts for 215 of these stations. The idle Punak copy on that server (165 stations) is excluded. Punak's 40 PS5 stations match the stations-grid screenshot. Only Star Mall has live BoardGame stations.

#### Record counts (live, 2026-12-31)

Haj A reported approximate counts without breaking them down by server.

| Records | Approximate count |
|---|---:|
| Members | 112K |
| Sessions | 141K |
| Queue entries | 26K |
| Transactions | 222K |
| Production MongoDB `session_logs` | 199K |
| Production MongoDB archived invoice items | 384K |

The member count is consistent with the 112,242 users shown in the users-list screenshot.

## Gulf-Tech copy: how it differs

The `Gulf-Tech/oxin-automation` copy is the OxinGame code as of 2026-08-20 plus five rebrand PRs (2026-09-04 to 2026-09-05):

1. **English by default:** default locale `en`, `html dir` bound to the locale, English translations added for all Venue language files, locale-aware fonts.
2. **GULFTECH look:** Graphite console styling for the operator shell, station board, queues, login, and reception. GULFTECH color tokens with Flux primary set to electric blue. Oxin logo replaced by a GULFTECH mark or a tenant image.
3. **Appearance settings:** site name, tagline, accent (default `#3A7BFF`), default and enabled locales (`en`, `fa`), logo path, "powered by GULFTECH" flag.
4. **Regional feature flags** (`app/Settings/FeatureSettings.php`): `icafe_enabled`, `identity_national_id`, `pos_saman`, `pos_shahr`. All default to true. With national ID off, email, phone, or membership number can be used instead. Saman and Shahr POS and the iCafe settings are hidden when their flag is off.
5. **Currency and calendar settings:** `general.currency` (default `USD`) and `general.calendar` (default `gregorian`), with helpers replacing hardcoded Toman labels. Leftover Oxin/Toman copy was removed from SMS and settings. Booking screens restyled.
6. **`.env.example`:** `APP_NAME="GULFTECH Venue"`, `APP_LOCALE=en`, `APP_TIMEZONE=UTC`.

Missing from the Gulf-Tech copy (added to OxinGame after the split, 2026-09-16 to 2026-12-04): the internal website wallet API and website payment requests screen, idempotency keys, the iCafe billing export/upsert pipeline and pilot tooling, per-branch iCafe enable switch, board-game mid-session joins and backdated starts, per-station session history, the branches deploy workflow, and supervisor templates.

## Open items

- 5 open PRs on OxinGame-dev, all from February 2026: #308 game station statistics API, #307 shop notification SMS, #306 Jibit service, #304 game station APIs without admin auth, #303 SMS over 50 characters.
- No tags or releases on either repo.

---
Back to [[VenueOps]] · [[GULFTECH]]
