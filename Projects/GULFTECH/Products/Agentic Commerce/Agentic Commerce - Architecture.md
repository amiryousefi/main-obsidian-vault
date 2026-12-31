---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/agentic-commerce
---

# Agentic Commerce - Architecture

Technical audit of the commerce codebase, based on reading the GitHub repositories on 2026-12-31 (read-only, no clone) and the admin screenshots Amir shared, including the Drive archive `Images.zip`, and the OxinTech Shop agent's account of the live store. No secret values are included.

## Repositories

| Repo | Role | Notes |
|---|---|---|
| `OxinGame-dev/e-commerce` | Main, actively developed codebase. README title: «اکسین تک - فروشگاه آنلاین» (private, PHP) | Created 2025-05-28. Default branch `main`. Latest commit on `main`: `731a77dd`, 2026-12-31 21:39 Tehran, "Fix admin variations index 500 (#284)". 55 commits in December 2026. About 275 branches. One open pull request: #239, "Require login before guests can pay, and keep the cart". |
| `Gulf-Tech/e-commerce` | GULFTECH rebrand, README title "GULFTECH Commerce", description "Gulf Tech e-commerce product" (private) | Branches: `main` at `3c03ca3`, and `docs/env-example`. No open pull requests. PRs #1–#17 were all merged on 2026-09-04 and 2026-09-05. |

### When the GulfTech copy split

The two repos share history through `6b982ddb` (2026-08-04 03:16 Tehran, "Fix slow admin brands list…"). The GulfTech rebrand commits run from 2026-09-05 03:06 Tehran to 2026-09-05 14:58 Tehran (`3c03ca39`, merge of PR #17). OxinGame development resumes on 2026-11-24. So `Gulf-Tech/e-commerce` is a snapshot of OxinGame `main` as of 2026-08-03, rebranded in early September 2026, and it does not contain the OxinGame work from November and December 2026.

## Stack

- **Backend (repository):** PHP `^7.2|^8.0`, Laravel `^7.0|^8.0|^9.0`. **Live observation:** production runs Laravel 8.83 on PHP 8.3; the Laravel 13 upgrade is on staging only.
- **Database:** MySQL / MariaDB.
- **Frontend:** Blade templates and vanilla JavaScript. Laravel Mix (Webpack). `package.json` only lists `@majidh1/jalalidatepicker`.
- **Notable packages:** Laravel Passport, Sanctum, Socialite (Google login), Telescope, `laravelcollective/html`, `maatwebsite/excel`, `morilog/jalali`, PhpSpreadsheet, phpseclib, Goutte (crawler), Yajra DataTables, Intervention Image, Hashids, `larabook/gateway`, doctrine/dbal.
- **Auth:** phone OTP, password, and Google OAuth. Roles and permissions, departments, and audit logs.

## Application structure

From the README and the route files:

- `app/Http/Controllers/Admin/` — admin panel: products, categories, brands, tags, attributes, variations and pricing, users, invoices, parcels, supply, transactions, coupons, discounts, rebates, events, banners, sliders, comments, notifications, roles, stores, shipment types, payment methods, reports, crawler, newsletter, audits, invoice groups.
- `app/Http/Controllers/Vendor/` — supplier panel: products, store, invoices, transactions, variations, dictionary.
- `app/Http/Controllers/Api/` — storefront and app API.
- `app/Http/Controllers/Home/` and `Ui/` — storefront, search, profile, landings.
- `app/Gateway/` — payment gateways. `app/Sms/` and `app/Notification/` — SMS and notifications. `app/AccountingSync/` — accounting sync. `app/Imports/` and `app/Exports/` — Excel. `app/Services/` — catalog, campaign, payment, analytics, and Torob services.
- `routes/web.php`, `routes/api.php`, `routes/api_v1` style v1 routes, `routes/torob.php`, `routes/torobpay.php`, `routes/asanpardakht.php`, `routes/console.php`.

## Modules

| Area | What is in the code |
|---|---|
| Catalog | Products, bundles, categories (with SEO fields and filterable attributes), brands, tags, special attributes, synonyms, duplicate product, bulk actions. 3D model upload (GLB/USDZ) and open-box variations were added in December 2026. |
| Variants and pricing | Variations with SKU, price list, add price, bulk price edit (`variations/price-bulk-edit`), price history (`price_histories`), price-change guard. |
| Stock and supply | Supply dashboard, serials, supply records, stock rules on invoice lines. |
| Imports | Artisan commands, not an admin agent: JSON product import, markdown catalog import, Takht Jamshid imports, HA-9 Redragon import, product pack import, brand logos, WordPress import, enrich-from-source. Excel transaction import. Crawler endpoints `POST crawl/gsmarena` and `POST crawl/zoomit` pull spec pages. |
| Orders | Invoice list, manual new order, supply, serials, parcels, invoice groups, print and label print, invoice tools. |
| Cart and checkout | Cart add/remove/quantity, checkout, addresses, shipment type selection, guest-checkout login requirement is the subject of open PR #239. |
| Customers | Admins, suppliers/vendors, customers, KYC / national ID, notes, departments. |
| Campaigns and discounts | Coupons, discounts with conditions, rebates, events. Campaign landings are coded pages (see below). New Year campaign commands apply, expire, and roll back a campaign. |
| Landing pages | `/landing/bags`, `/landing/driving`, `/landing/yalda`, `/landing/new-year-2027`, `/open-box`. These are Blade controllers, not a drag-and-drop page builder. Homepage composition is `/admin/home-settings` (hero slides and featured category cards stored in the `home_settings` option). |
| CMS / blog | `GET blog/posts` proxies an external WordPress REST API (`blog_api` option). Static pages are Blade views under `api/pages/`. The admin menu config does not include a blog or pages editor. |
| SEO | Yoast-style analyzer in the admin (`public/admin/js/yoastseo.js`), meta fields, redirects, slugs, sitemaps including a Torob sitemap. |
| Shipping | Shipment types and shipment classes, parcels, Tipax/Post shipment types added in December 2026. |
| Payments | Mellat, Saman, Sadad, generic web gateways (`app/Gateway/`). Later additions: Asan Pardakht IPG and TorobPay (pay later). |
| Reports | Dashboard cards and charts, sales reports, invoice reports (`reports/co`). |
| Support and marketing | Tickets, comments with tags and templates, newsletter, notifications (SMS, email, web push, app push). |
| Stores / vendors | `stores` and `store_user`, admin store list, vendor panel. This is a multi-vendor/supplier model inside one shop, not proven multi-tenant SaaS. |

## Data model

Main tables named in the README: users, products, variations, categories, brands, tags, attributes, price_histories, synonyms, invoices, invoice_lines, parcels, transactions, gateway_transactions, discounts, coupons, conditions, shipment_types, shipment_classes, addresses, locations, payment_methods, stores, store_user, comments, banners, sliders, events, favorites, notifications, roles, permissions, options, uploads, audits, notes, redirects, menus, newsletters, departments, kyc.

## APIs

- Storefront/app API (`routes/api.php`): init, products (show, similar, related, comments, compare, list), categories, brands, events, pages, `blog/posts`, user login/OTP/register/reset, checkout, cart, profile, addresses, settings, settings/home, newsletter subscribe.
- `/api/v1`: categories, brands, price range, open-box price range.
- Search: `/api/search`, autocomplete, suggested categories.
- Accounting sync: `/accsyc`.
- Torob catalog API: `POST /torob_api/v3/products`. Torob signs requests; the shop verifies the signature with Torob's public key. Torob product meta tags and `/sitemaps/torob-*.xml`.
- TorobPay return: `/torobpay/return`. Asan Pardakht result route.
- `POST translator/product-name` shortens a product name using the synonym dictionary (`shorten()`). It is not a translation model.

## Integrations

- **Torob:** product feed API, sitemaps, product meta. Documented against `oxintech.com`.
- **TorobPay:** installment / pay-later gateway, admin settings page, `torobpay:sync` cron every 5 minutes.
- **Asan Pardakht:** IPG, admin settings, reconcile command.
- **Bank gateways:** Mellat, Saman, Sadad.
- **SMS:** FaraPayamak (SOAP) and SmsIr (REST), queued via `SendSmsJob`.
- **Google:** OAuth login and GA4 analytics settings.
- **WordPress:** external blog feed.
- **Accounting:** `AccountingSync`.

## AI, agents, and MCP

No LLM, agent runtime, MCP server, or client-AI connection was found. The OxinTech Shop agent confirms that the live product has no AI inside it; the agentic work is done by that external assistant. See [[Agentic Commerce - Features and Screens]].

- GitHub code search for openai, agent, llm, mcp, anthropic, gemini, chatgpt, gpt, prompt, and assistant returned no matches in either repo. Private-repo search can be incomplete, so this was cross-checked.
- A path scan of both trees found only image files named `assistant.png` under `public/`.
- A local grep of the downloaded application source found no openai, anthropic, gemini, chatgpt, llm, mcp, claude, langchain, copilot, agentic, or «هوش مصنوعی». Hits for "agent" were HTTP User-Agent headers and a comment in `app/Http/Resources/Comment.php`.
- About 80 source files were not downloaded because of a GitHub rate limit. Those were services, models, and config; the route files were already saved separately. The conclusion is strong but not a byte-for-byte read of every file.
- The closest automation inside the repository is developer tooling, not an in-product admin agent: `.cursor/skills/populate-hero-slides` and `.cursor/skills/populate-featured-categories` tell a Cursor coding agent how to fill homepage hero slides and featured category cards in `home_settings`. There are also seed commands `SeedHeroSlides` and `SeedFeaturedCategories`.

## Multi-tenant and white-label

Stores and vendor accounts exist, and the GulfTech copy adds appearance settings (`config/appearance.php`, `AppearanceController`) for product name and branding. There is no tenant isolation, per-client database, or self-serve white-label provisioning in the code that was read. Treat white-label as a positioning claim, not a built platform feature.

## Internationalization

OxinGame is Persian and RTL, with Jalali dates (`morilog/jalali`). GulfTech adds English language files and defaults the demo to English LTR, US addresses, Stripe, and the Gregorian calendar, while keeping Iran options switchable.

## Deployment

- `.cursor/rules/deploy-via-pr.mdc`: merge a pull request into `main` before deploying; the server checks out merged `main`.
- `.gitlab-ci.yml` is an older pipeline: it works in `/var/www/html/oxin`, pulls `master`, installs Composer, and runs migrations. It does not match the current `main` + pull-request flow.
- TorobPay docs mention a cron under `/var/www/html/e-commerce` and say not to enable the Laravel scheduler for that job.
- No secret values are recorded here.

## GulfTech rebrand diff

GulfTech additions (about 53 non-public paths), from PRs #1–#17 on 2026-09-04 and 2026-09-05:

- English LTR and appearance settings.
- Admin, storefront, and vendor restyle.
- Campaign landings retired (PR #6).
- Stripe as the default demo payment adapter: `app/Gateway/StripeGateway.php`, `PaymentGatewayFactory.php`, `Contracts/PaymentGateway.php`.
- Email or log OTP by default: `app/Sms/EmailOtpSender.php`, `LogSmsSender.php`, `SmsSenderFactory.php`, `app/Mail/OtpCodeMail.php`.
- Optional national ID / KYC: `app/Identity.php`, `config/identity.php`.
- Country-aware addresses, Gregorian default calendar.
- OxinTech copy removed. `OxinNotification` renamed to `StoreNotification`.
- `.env.example` documents demo defaults: `APP_LOCALE=en`, `DEFAULT_COUNTRY=US`, `CALENDAR=gregorian`, Stripe, `SMS_DRIVER` email/log/smsir, `IDENTITY_NATIONAL_ID` off.

Present in OxinGame and missing from the GulfTech copy (about 208 non-public paths), mostly November–December 2026 work:

- Torob API (`TorobApiController`, `app/Services/Torob/`, `routes/torob.php`, `config/torob.php`).
- TorobPay and Asan Pardakht.
- GA4 analytics settings, mail settings, SmsIr settings pages.
- New Year campaign commands and services, Yalda landing, Open Box.
- 3D model viewer and uploads, product share images, catalog cache, price-change guard.
- Import commands (HA-9 Redragon, product pack).
- December 2026 migrations, including 3D model columns (2026-12-25) and the open-box flag (2026-12-30).

GulfTech still has the Cursor homepage skills and the bags and driving landing controllers. It does not have the Yalda, New Year 2027, or Open Box controllers.

## Live store and operations (from OxinTech Shop)

Sources: the OxinTech Shop agent's brief of 2026-12-31 (the assistant that runs the live store) and its read-only verified feature list of 2026-12-17. Where these differ from the repository, both are shown below; the live observation describes what is running. Known issues are in [[Agentic Commerce - Operations and Known Issues (2026-12-31)]].

### Environments and hosting

- **Production:** https://oxintech.com, the only known live store. Persian, RTL, toman prices, Jalali dates.
- **Staging:** staging.oxintech.com runs the Laravel 13 upgrade (done stepwise in PRs #258–#264). It is not live and is waiting on Amir's QA.
- **Hosting:** one self-managed Linux VPS with nginx and PHP-FPM, reached through a jump host. Query and catalog caching; frontend assets are self-hosted. SMS goes through a database queue with a Supervisor worker.
- **Size:** about 614 routes and 87 tables.
- **Inferred:** there is a separate private repo, `amiryousefi/vb-ecommerce`, and the December 17 feature list was written for a VB Kala business plan. A second deployment may be planned. This is unverified.
- Nothing in the code shows a second deployment outside Iran. The GulfTech repo is an English/US/Stripe demo rebrand, but whether it is deployed was not verified.

### Catalog and usage

- Catalog (2026-12-31): about 1,810 published products, 48 categories, about 50 brands and about 1,574 spec attributes. Most products are out of stock or unpriced; only a few hundred are in stock.
- Catalog on 2026-12-17, for comparison: 1,800 published products; of the variations, 213 were in stock, 1,557 out of stock and 32 unlimited, and 895 had a price of 0. Only 2 products had more than one variation.
- Usage on 2026-12-30: 130 active users, 162 sessions, 1,078 page views, and 4 paid orders totaling 60,200,000 toman. GA4 recorded only 3 of those purchases.
- New Year sale (2026-12-31 to 2027-01-03): 181 variations across 180 products, 1 unit each. It expires automatically.
- Dashboard screenshot, as displayed on 2026-12-31: 104 users, 1,811 products, 1 pending order, 24 paid orders, 54 open orders, 282 open tickets, 0 pending reviews, and this month's income ۳۳۰٬۸۱۰٬۰۰۰ تومان. These are screen values and use different definitions from the daily figures above.

### Live behavior compared with the repository

| Topic | Repository | Live observation (OxinTech Shop) |
|---|---|---|
| Laravel and PHP | `composer.json` and the README allow Laravel 7, 8 or 9 and PHP 7.2+ or 8.0+ | **Live:** production runs Laravel 8.83 (end-of-life) on PHP 8.3 and MySQL 8.0. Laravel 13 is on staging only. |
| Frontend | README describes Blade and vanilla JavaScript | **Live:** Blade with Alpine and Bootstrap; admin uses Yajra DataTables. |
| Payments | Code and README list Mellat, Saman, Sadad and generic gateways, plus Asan Pardakht and TorobPay. TorobPay defaults to disabled. Stripe exists only in the GulfTech copy. | **Live:** Asan Pardakht IPG is the only gateway customers can use. TorobPay is built and deployed but switched off and never tested live. Mellat, Saman, cash on delivery and card-to-card are inactive. |
| Vendors and stores | Stores and a vendor panel exist | **Live:** a single-store B2C shop: 1 store and 0 vendor users on 2026-12-17. No commissions, payouts or vendor approval workflow, and no wholesale pricing. |
| Bundles, tags, filters | Built | **Live:** bundles and tags were unused, and no attribute was set as filterable, on 2026-12-17. |
| Supplier price and stock sync | Artisan import and price-update commands | **Live:** supplier price sync is done by operators with external scripts; it is not a built-in platform feature. Product pack import uses `products:import-pack`. |
| SMS and login | FaraPayamak is the README default; SmsIr is the alternative. Google OAuth is implemented. | **Live:** phone OTP through SmsIr, with password fallback. Google login is built but was not configured on 2026-12-17. |
| Guest checkout | PR #239, "Require login before guests can pay, and keep the cart", is listed as open | **Live, 2026-12-17:** login is required before payment, with an inline login dialog in the cart; guest carts merge on login. |
| Tickets | Admin menu has تیکت‌ها | **Live:** tickets are internal notes on orders, not a customer support system. |
| Shipping | Shipment types support weight ranges and costs | **Live:** Tipax and Post Pishtaz are active, both postpaid; shipping cost is 0 or paid on delivery. |
| CI and deployment | Legacy `.gitlab-ci.yml` pulls `master`; the current rule requires a merged PR into `main` | **Live:** squash-merged PR, then `git pull` and cache clear on the server. On 2026-12-17 the feature list described the repo as having no CI, and `composer.lock` is not in git. |

Other live integrations: Torob price comparison is live (product API v3 with signed JWT, Torob sitemaps, price and availability meta). GA4 is connected. There is no Emalls or Digikala integration. The blog still comes from external WordPress. Accounting includes a ledger, bank-statement reconciliation and the accounting-sync API.

### Day-to-day operations and deployment

- Amir asks in chat. The OxinTech Shop assistant runs a dry run, backs up the database, applies the change, and reports the affected product IDs.
- Code changes: open a pull request, squash-merge into `main`, pull on the server, and clear caches. Each deploy keeps a rollback pointer.
- Merges, deploys, database writes and bulk price changes need Amir's explicit approval.
- A daily GA4 and orders report is sent at about 23:45 Tehran time.

---
Back to [[Agentic Commerce]] · [[GULFTECH]]
