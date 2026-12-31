---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/venueops
---

# VenueOps - Features and Screens

Feature inventory of VenueOps as implemented in `OxinGame-dev/oxin-automation` (read 2026-12-31), illustrated with real screenshots from the OxinGame deployment. The UI in these screenshots is Persian and right-to-left with a dark theme. Screenshots that showed customer names, national IDs, or phone numbers are redacted (blacked out).

## Navigation (top bar)

Dashboard (داشبورد), Managers (مدیرها), Reception (پذیرش), Users (کاربران), Transactions (تراکنش‌ها), Website charges (شارژهای وبسایت), Tickets (تیکت‌ها), Game stations (ایستگاه‌های بازی), Turn management (نوبت‌دهی), and a reports menu (گزارش درآمد and others). The code header also links bookings, games, branches, kiosks, additional services, monthly reports, roles, and settings.

## Reception (پذیرش)

![[venueops-reception-form.png]]

- Registration form: branch (شعبه), national ID (کد ملی) with an external-national toggle (اتباع خارجی), first name, last name, phone, gender, birth date (day/month/year, Jalali), password, and initial charge amount (toman).
- Buttons: **Register and charge** (ثبت و شارژ), **Register and charge with card reader** (ثبت و شارژ با دستگاه کارتخوان), and Cancel.
- Code (`UsersCreate`): looks up an existing user by national ID across all branches, can pull the member from iCafe, keeps the branch selection after submit, and supports Saman PC-POS terminal selection.

## Users (کاربران)

![[venueops-users-redacted.png]]

- Search by name, national ID, or phone. Summary badges: new users today (کاربران جدید), users in debt (کاربران بدهکار), banned users (کاربران مسدود شده). **Create** button.
- Columns: national ID, first name, last name, phone, remaining charge, available bonus, play duration, debt, actions (edit, delete). Paginated (15 per page, 7,483 pages in this snapshot).
- User profile (`UsersUpdate`): edit details, charge balance (cash or POS), charge bonus, add transactions, block/unblock, verify national ID against phone (Jibit), notes, SMS, and game session history.

## Game stations (ایستگاه‌های بازی)

![[venueops-stations-grid-redacted.png]]

- Station type tabs: PC, PS5, Simulator, BoardGame, Other. Branch selector (پونک in this screenshot) and station search.
- Summary chips: total stations, in play (در حال بازی), free (آزاد), in repair (تعمیرات), inactive (غیرفعال). Action buttons: revenue report (گزارش درآمد), revenue report per station (گزارش درآمد هر ایستگاه), turn management (نوبت‌دهی), create (+ ایجاد).
- Each tile shows the current customer (or "free/available"), station label and number (for example PS5 1), elapsed session time, and action buttons: start, stop/checkout, payment, session history, and more.
- Code (`GameStationList`): start/stop sessions, prepaid and postpaid, refresh, delete time (permission-gated), discounts, prepayment, mixed cash/card payment, multi-payment, Saman and Shahr POS flows, and board-game sessions with host, members, guests, mid-session joins, backdated start, and per-participant checkout. Live updates over Reverb. Per-station recent users (added 2026-12-04).

## Turn management / queue (نوبت‌دهی)

![[venueops-queue-redacted.png]]

- Header shows last update time, the logged-in operator, and **Register new turn** (ثبت نوبت جدید). Filters: search by name or national ID, station type, from/to date.
- Columns: row, branch, full name, national ID, mobile, station type, description, registered by (operator), notification time, registration time, actions.
- Row actions: notify (bell), mark done (check), delete.
- Code (`GameStationQueue`): create, notify (sends the "queue turn ready" SMS, permission `queue-notify`), complete, delete, branch scoping, and a queue-changed broadcast.

## Revenue dashboard (نمودار درآمد)

![[venueops-revenue-chart.png]]

- Dashboard revenue chart (نمودار درآمد) with branch, year, and month selectors (Jalali months).
- **Daily revenue by station type** (درآمد روزانه بر اساس نوع ایستگاه): stacked bars per day, series PC, PS5, Simulator, BoardGame, Other, in toman.
- **Total revenue by station type** (درآمد کل براساس نوع ایستگاه): pie chart with a legend showing amount and percentage per type, total, and a "show all" (نمایش کل) toggle.
- Code: `Dashboard/RevenueChart`, with branch scoping through `BranchScope`. Other dashboard tabs: overview (monthly paid and play-time charts), sessions, users (daily new users).

## Sessions dashboard (نمودار نشست‌ها)

![[venueops-sessions-chart.png]]

- Dashboard sessions chart (نمودار نشست‌ها) with the same branch/year/month selectors.
- **Daily sessions by station type** (نشست‌های روزانه بر اساس نوع ایستگاه): stacked bars per day of the month, measured in hours of session duration.
- A second panel, **share of each station type in sessions** (نشست‌های کل براساس نوع ایستگاه), sits below (not visible in this capture).
- Code: `Dashboard/SessionChart` and `DashboardGameMetricsService`, which combines invoice items with iCafe session logs.

## Other modules (code only, no screenshot)

- **Transactions:** list, create, Excel export, branch filter. **Website charges:** website-originated top-ups with iCafe sync status.
- **Station revenue reports:** `/game-stations/revenue` and `/game-stations/daily-revenue`.
- **Monthly reports:** Excel exports of high spenders, frequent players, and players using multiple station types (by month).
- **Tickets:** customer support tickets with departments, assignment, replies, SMS on reply/close, auto-close of inactive tickets.
- **Bookings:** booking invoices and items, current bookings, customer booking API. Live: unused.
- **Branches, managers, roles:** branch CRUD, staff accounts, role and permission management.
- **Kiosks and additional services:** self-service kiosks and add-on services per branch. Live: kiosks are unused.
- **Settings:** general, pricing table, kiosk, iCafe and iCafe API keys, admin SMS alerts, PC-POS terminal, proxy.
- **Notifications:** daily report SMS per branch and for all branches, birthday SMS, low-balance alerts, wallet charge/deduct SMS.

## Built vs. Planned

Both the repository audit and Haj A's live-server check on 2026-12-31 found **no LLM/AI features** in the code or on the live servers. The CRM features that are built are SMS.ir alerts, user notes, referral codes, and customer exports.

| Capability | Status | Evidence |
|---|---|---|
| Multi-branch station management (PC, PS5, Simulator, BoardGame, Other) | **Built and live** | Five branches across two deployments; 385 active stations. **BoardGame is live at Star Mall** (40 stations). |
| Reception, users, wallet, debt, bans | **Built and live** | `UsersCreate`, `UsersList`, `UsersUpdate`; about 112K members |
| Queue / turn management with SMS notify | **Built and live** | `GameStationQueue`, `QueueTurnReady`; about 26K queue entries |
| Card readers (Saman, Shahr POS), Mellat online gateway | **Built and live** | `PaymentGateway/*`, `ShahrPosPaymentService`; confirmed by both sources |
| Revenue and session dashboards by station type, branch, Jalali month | **Built and live** | `Dashboard/RevenueChart`, `Dashboard/SessionChart` |
| CRM: SMS.ir messages (OTP, wallet charge/deduct, low balance, queue turn, payment, tickets, birthday, daily report) | **Built** | `app/Notifications/`, `app/Services/SMSIR.php`; confirmed live by Haj A. Scheduled SMS (birthday, daily report) may not run on production while its cron is disabled. |
| CRM: user notes | **Built** | `Note` model, `UserNotes`; confirmed live |
| CRM: referral codes | **Built** | `ReferralService`, `AssignReferralCodes`; confirmed live |
| CRM: customer exports (high spenders, frequent players, multi-station players) | **Built** | `app/Exports/*`, `MonthlyReports`; high-spender and frequent-player exports confirmed live |
| Kiosks and bookings | **Built, unused live** | Both modules exist in the repo; Haj A reports neither is used |
| Subdomain routing per branch | **Built, disabled live** | `BranchHostParser`; not enabled on live servers |
| English/LTR, GULFTECH branding, currency/calendar, regional feature flags | **Built in Gulf-Tech copy only** | `Gulf-Tech/oxin-automation` PRs #1–#5 (Sep 2026) |
| Real-time occupancy view | **Partly built** | Stations grid shows live in-play/free counts per type. No separate occupancy analytics found. |
| Average session duration per guest/station type | **Partly built** | Session charts show duration in hours by station type. No per-guest average dashboard found. |
| VR pods and stream rooms as station types | **Not in code; pitch/demo only** | The pitch and concept demo claim them, but `GameStationType` has only PC, PS5, Simulator, BoardGame, Other, Xbox, PS3, PS4, Will. Live branch inventories also show no VR or stream-room category. |
| Churn-rate tracking | **Planned / pitch only** | No churn code found in either repo |
| At-risk / lapsed visitor detection and return-visit outreach | **Planned / pitch only** | Only birthday SMS and manual user SMS exist. No lapsed-visitor logic found. |
| AI pricing / promotion recommendations | **Planned / pitch only** | Pricing table is manual (per station: default, 1–4 controllers, VIP). No recommendation or AI/LLM integration found. |
| AI / agentic assistant in the admin panel | **Planned / pitch only** | No AI service, SDK, or prompt code in the repo; Haj A found no LLM/AI features on the live servers |

---
Back to [[VenueOps]] · [[GULFTECH]]
