# oxintech.com: Laravel 8 -> 13 upgrade on staging.oxintech.com (plan)

Drafted 2026-12-17 ~22:45 Asia/Tehran by OxinTech Shop after a read-only preflight. Nothing has been created or changed yet.
This file contains no passwords, keys, tokens or .env values.

## 1. Architecture

| Piece | Production (unchanged) | Staging (new) |
|---|---|---|
| Subdomain | oxintech.com / www | staging.oxintech.com |
| Folder on oxin-tech | /var/www/html/e-commerce | /var/www/html/e-commerce-staging |
| Database | oxin_ecommerce | oxin_ecommerce_staging (copy of prod) |
| DB user | app's current MySQL user | new user limited to oxin_ecommerce_staging only (recommended) |
| Git branch | main | laravel-upgrade-branch (created from main @ f8e781ba9) |
| nginx | sites-available/oxintech.com | new sites-available/staging.oxintech.com, HTTP Basic Auth + noindex |
| TLS | Let's Encrypt oxintech.com + www | new Let's Encrypt cert for staging.oxintech.com |
| Cron / workers | www-data cron + supervisor ecommerce-queue | none by default |

Workflow: small feature branches -> PR into **laravel-upgrade-branch** (not main) -> merge -> on the server, in the staging folder, \`git pull --ff-only\` -> \`composer install\` -> \`php artisan migrate --force\` (staging DB only) -> clear caches -> smoke test. Production \`main\` and the prod folder are not touched until the final cutover.

## 2. Preflight findings (read-only, 2026-12-17)

**Server (oxin-tech, Ubuntu 24.04)**
- Disk: 48 GB total, 21 GB used, **27 GB free** (44%). RAM 3.8 GiB (2.5 GiB available), no swap, 2 CPU, load ~0.
- /var/www/html/e-commerce is 2.8 GB: storage 1.2 GB (of which **storage/app/public uploads = 1.1 GB**), backups 1.3 GB, vendor 65 MB, public 155 MB.
- \`public/storage\` is a symlink with an **absolute** target \`/var/www/html/e-commerce/storage/app/public\`. The staging copy must get its own symlink, or staging would serve and write prod uploads.
- /var/www/html/e-commerce-staging does not exist yet. An old backup folder e-commerce.bak.20260626-192642 (1.4 GB) and OxinTech (477 MB) also sit in /var/www/html.
- PHP 8.3.6 (only version installed), php8.3-fpm, single pool \`www\` on /run/php/php8.3-fpm.sock, pm.max_children 8. **No pdo_sqlite**, so the test suite cannot run on this server.
- Composer 2.7.1, Node 22.16, MySQL 8.0.46. Redis is not installed/active (cache and sessions are \`file\`).
- MySQL: **oxin_ecommerce = 373.9 MB**, 87 InnoDB tables, no triggers/views/routines/events. Largest tables: telescope_entries 141 MB, audits 139 MB. Other DBs: oxin_tech 61 MB, new_oxin_tech 67 MB. oxin_ecommerce_staging does not exist.
- The app's DB user is a MySQL admin-level account (ALL privileges on \*.\*, incl. CREATE and CREATE USER). So the staging DB and a restricted staging user can be created from the server. Use this only for that, and give staging its own restricted user so a staging bug or migration cannot touch oxin_ecommerce.
- Queue: \`QUEUE_CONNECTION=database\`; jobs 0, failed_jobs 0. Supervisor runs \`ecommerce-queue\` (prod e-commerce) and \`laravel-queue\` (the separate /var/www/html/OxinTech app).
- Cron: www-data runs \`schedule:run\` every minute and \`torobpay:sync --since=48h\` every 5 minutes for prod. The scheduler sends queued notification SMS/push (NotificationController@scheduler every minute), runs events, rebates:expire, otp:cleanup and **asanpardakht:reconcile every minute**. Staging must not get cron or a worker until its outbound integrations are disabled.
- nginx: sites-enabled/oxintech.com serves oxintech.com, www and oxinpro.com from the prod public folder. Port 80 redirects to HTTPS. HTTP Basic Auth is already used for the DB admin path (htpasswd file exists), so adding Basic Auth to staging is easy. A stray \`sites-enabled/oxintech.com.bak-20261125\` file is present (known issue).
- TLS: Let's Encrypt via certbot (nginx authenticator, auto-renew). The oxintech.com certificate covers **only oxintech.com and www.oxintech.com** (no wildcard), expires 2027-01-18. staging.oxintech.com needs its own certificate.

**DNS**
- oxintech.com NS: \`x.ns.arvancdn.ir\`, \`e.ns.arvancdn.ir\` -> **DNS is managed at ArvanCloud**. A records for apex and www point directly to 45.139.10.219 (origin IP).
- **staging.oxintech.com does not exist (NXDOMAIN).**
- The ArvanCloud API key on the box cannot manage this zone: the domains list returns 0 domains and dns-records / ssl return 403 "restricted". **Amir (or whoever has the ArvanCloud panel for oxintech.com) must add the record.**
- oxinpro.com is on Cloudflare and is served by the same prod nginx block. Leave it alone.

**Outbound integrations that a DB copy carries over (important)**
- Asan Pardakht credentials live in the DB \`options\` table (\`asanpardakht.*\`, enabled=1, public=1) and override .env. A staging copy would hold live merchant credentials, and \`asanpardakht:reconcile\` would call the live gateway.
- SMTP settings live in DB options (\`mail.host/username/password\`), not only in .env.
- SMS: SMSIR_API_KEY is set in .env (OTP login). The FaraPayamak options (sms_*) are empty.
- Prod .env has \`SESSION_DOMAIN=.oxintech.com\`, so the session cookie is shared across all oxintech.com subdomains. \`CDN_URL=https://oxintech.com/storage\` and \`APP_URL=https://oxintech.com\`: copied as-is, staging would link to prod URLs.
- notifications table: 247 rows status 5 (canceled), 12 status 3. None pending, but keep the scheduler off on staging.

**GitHub OxinGame-dev/e-commerce**
- main HEAD = **f8e781ba9** (#257, 2026-12-13 00:20 Tehran). The server checkout is on the same commit.
- **laravel-upgrade-branch does not exist yet.** 244 branches, none protected.
- Open PRs: only **#239** (guest checkout login), which stays untouched.
- The server pulls over SSH with a dedicated key for this repo (\`git ls-remote\` works), so it can clone and pull a new branch into the staging folder.
- **composer.lock is in .gitignore** and exists only on the server (dated 2026-05-03). Staging \`composer install\` would resolve fresh versions. The lock file should be committed on the upgrade branch.
- Tests: 95 files, ~522 test methods, they use sqlite \`:memory:\`. Run them in the cloud agent / CI environment, not on the server.

**Earlier assessment (2026-12-13)**: target Laravel 13 (needs PHP ^8.3, satisfied). Estimate 56 / 88 / 150 h. Blockers: laravelcollective/html 6.4.1 (abandoned, max L10; 798 Form:: calls in 134 blades + 4 Form::component macros), fruitcake/laravel-cors, fideloper/proxy, weidner/goutte, hautelook/phpass, larabook/gateway 3.5 (Iranian gateways, unmaintained), Passport 10. Note: the \`api\` guard uses the Passport driver and some routes/api.php routes use \`auth:api\` (logout, comments, likes, checkout user-info), so **Passport is not simply unused**. Keep or replace it deliberately.

Space estimate for staging: clone + vendor ~0.1-0.2 GB + uploads copy 1.1 GB + DB ~0.4 GB + dump files. About 2 GB, leaving ~25 GB free. Fine.

## 3. Who does what

**Amir needs to do (or decide)**
1. Approve this plan and the staging setup steps below.
2. In the ArvanCloud panel for oxintech.com, add DNS record: **A, name \`staging\`, value \`45.139.10.219\`, TTL 120-300**. If ArvanCloud offers a CDN/proxy toggle, keep it **off (DNS only)** so Let's Encrypt HTTP-01 and Basic Auth work directly. Our API key cannot do this.
3. Decide staging access: HTTP Basic Auth user (recommended) and optionally an IP allowlist.
4. Decide uploads: full copy (recommended, ~1.1 GB, fully isolated) or read-only use of prod uploads (not recommended).
5. Approve creating \`laravel-upgrade-branch\` from main.
6. Later: approve each merge into laravel-upgrade-branch, and finally the cutover to main/production.

**OxinTech Shop can do once Amir gives the go-ahead**
1. Create \`laravel-upgrade-branch\` from main @ f8e781ba9 on GitHub.
2. On the server: back up prod DB, create \`oxin_ecommerce_staging\`, create a restricted staging MySQL user, import a fresh prod dump into the staging DB, scrub outbound credentials in the staging DB.
3. Clone the repo into /var/www/html/e-commerce-staging on laravel-upgrade-branch, copy vendor + composer.lock from prod for the baseline, copy uploads, create the staging \`public/storage\` symlink, write the staging .env (never printed).
4. After DNS resolves: write the nginx staging server block (\`nginx -t\` first), obtain the Let's Encrypt cert with certbot, add Basic Auth + \`X-Robots-Tag: noindex, nofollow\`. These are nginx changes, so they need Amir's explicit go-ahead.
5. Run cloud agents for the upgrade PRs targeting laravel-upgrade-branch, pull to staging, run smoke checks, report.

## 4. Staging setup checklist (in order)

1. Backup prod DB: \`backups/deploys/oxin_ecommerce.<stamp>.sql.gz\` (read of prod, write only a backup file).
2. GitHub: create \`laravel-upgrade-branch\` from main (f8e781ba9).
3. Server folder: \`git clone -b laravel-upgrade-branch git@github.com:OxinGame-dev/e-commerce.git /var/www/html/e-commerce-staging\` (same SSH key as prod).
4. Dependencies: copy prod \`vendor/\` and \`composer.lock\` for the Laravel 8 baseline (lock is not in git), or \`composer install\`. Commit composer.lock on the upgrade branch in PR 1.
5. Database:
   - \`CREATE DATABASE oxin_ecommerce_staging CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;\`
   - \`CREATE USER\` staging user with grants **only** on \`oxin_ecommerce_staging.*\`. Store its password in a chmod 600 file, never in chat.
   - Dump prod with \`--single-transaction\` and import into oxin_ecommerce_staging.
   - Scrub in the **staging DB only**: set \`asanpardakht.enabled=0\`, \`asanpardakht.public=0\`; blank or disable \`mail.*\` options; make sure \`torobpay.enabled=0\`; set pending notifications to canceled if any.
6. Uploads: \`cp -a /var/www/html/e-commerce/storage/app/public /var/www/html/e-commerce-staging/storage/app/\`, then \`ln -sfn /var/www/html/e-commerce-staging/storage/app/public /var/www/html/e-commerce-staging/public/storage\`. Check with \`readlink\`.
7. Staging .env (key names only; values written on the server, never printed), root:www-data 640:
   - \`APP_ENV=staging\`, \`APP_DEBUG=true\` only while testing behind Basic Auth (otherwise false), \`APP_URL=https://staging.oxintech.com\`, \`CDN_URL=https://staging.oxintech.com/storage\`
   - new \`APP_KEY\` (staging gets its own; copied encrypted values will not decrypt, which is acceptable for staging)
   - \`DB_DATABASE=oxin_ecommerce_staging\`, \`DB_USERNAME\` = staging user
   - \`SESSION_DOMAIN=staging.oxintech.com\` (or empty), \`SESSION_COOKIE=oxintech_staging_session\`, \`SANCTUM_STATEFUL_DOMAINS=staging.oxintech.com\`
   - \`CACHE_DRIVER=file\` with its own storage path, \`QUEUE_CONNECTION=sync\` (or database with no worker)
   - \`MAIL_MAILER=log\`; SMSIR_API_KEY / SMSIR_LINE_NUMBER emptied; TOROBPAY_* emptied/disabled; ASANPARDAKHT_* emptied/disabled; payment callback URLs on staging host
   - \`TELESCOPE_ENABLED=false\`, \`LOG_LEVEL=debug\`
   - Google login: \`GOOGLE_REDIRECT_URI\` on staging host (needs Google console entry) or leave Google login untested on staging
8. Permissions: storage/ and bootstrap/cache owned by www-data, same as prod.
9. DNS (Amir): A record \`staging\` -> 45.139.10.219. Verify it resolves.
10. nginx (go-ahead needed): new \`/etc/nginx/sites-available/staging.oxintech.com\`: port 80 with ACME challenge, port 443 root \`/var/www/html/e-commerce-staging/public\`, same hardening locations as prod, \`auth_basic\` with a new htpasswd file, \`add_header X-Robots-Tag "noindex, nofollow, noarchive" always;\`. \`nginx -t\` then reload.
11. TLS: \`certbot --nginx -d staging.oxintech.com\` (only after DNS resolves).
12. robots: staging serves \`Disallow: /\` (via nginx or app), plus the noindex header.
13. Cron/supervisor: **do not add** staging to cron or supervisor. Run scheduler commands manually when testing.
14. Verify baseline on Laravel 8: homepage, product page, images load from staging host, cart, admin login page, \`php artisan --version\` = 8.83.x, and staging DB is the one in use (\`select database()\`). Confirm prod is unaffected.

## 5. Small-PR upgrade roadmap (all PRs target laravel-upgrade-branch)

- **PR 1: Baseline and safety.** Commit composer.lock; get the test suite green on Laravel 8 / PHP 8.3 (record pass/fail counts); add staging guards: noindex header/meta when APP_ENV=staging, robots disallow, a staging kill-switch that forces mail to log, disables SMS/OTP sending, disables payment gateways' live calls and the reconcile/notification schedulers.
- **PR 2: Dependency prep on Laravel 8.** Compatibility layer for laravelcollective/html (keep the \`Form::\`/\`Html::\` API and the 4 Form::component macros so the 134 admin views stay unchanged), or swap to a maintained fork that supports L11-13. Remove unused packages (weidner/goutte if confirmed unused, hautelook/phpass if unused). Decide Passport: keep and upgrade, or move the \`auth:api\` routes to Sanctum. Replace fruitcake/laravel-cors and fideloper/proxy with the framework equivalents when the version requires it.
- **PR 3: Laravel 8 -> 9.** Flysystem v3, Symfony Mailer, Symfony 6, trusted proxies, language folder move (optional), PHP 8.0+ minimum. Update maatwebsite/excel, yajra datatables, intervention/image, telescope.
- **PR 4: Laravel 9 -> 10.** PHP 8.1+, type declarations, Sanctum 3, monolog 3, collision/phpunit updates.
- **PR 5: Laravel 10 -> 11.** Keep the Laravel 10 app structure (supported), Carbon 3, doctrine/dbal changes, check larabook/gateway and morilog/jalali compatibility, per-second rate limiting changes.
- **PR 6: Laravel 11 -> 12.** Dependency bumps, review upgrade guide items.
- **PR 7: Laravel 12 -> 13 + full staging QA.** Cache/session prefix and naming changes, image validation, then manual QA on staging: storefront pages, search, cart, checkout, Asan Pardakht (sandbox or mocked only), Torob feed/API auth, TorobPay (off), OTP login (no real SMS; log only), Google login, admin CRUD forms (Form:: layer), product imports, Excel export, postal label print, pricing list, sitemap/robots.

Each step: tests green in the cloud agent environment, merge into laravel-upgrade-branch (Amir's approval), pull on staging, smoke test, report.

## 6. Sync and final cutover

- During the upgrade, main will keep moving. Periodically merge main into laravel-upgrade-branch (small PR) and refresh the staging DB from a fresh prod dump when schema or data matters.
- Cutover (each step needs Amir's go-ahead):
  1. Full staging QA sign-off on Laravel 13.
  2. Announce a short maintenance window. Back up prod DB and note prod HEAD for rollback.
  3. Check queues are empty: jobs 0, failed_jobs reviewed, no pending notification SMS.
  4. PR laravel-upgrade-branch -> main, merge.
  5. Deploy prod: \`git pull --ff-only\`, \`composer install --no-dev -o\` with the committed lock, \`php artisan migrate --force\`, clear caches, \`queue:restart\`, fix ownership of storage/logs.
  6. Smoke test prod: homepage, product, cart, checkout to gateway redirect, admin, Torob endpoint. Watch logs.
  7. Rollback if needed: restore previous HEAD + composer install of old lock, restore DB backup if migrations ran.
- Afterwards: keep staging for future testing or remove it (folder, DB, user, nginx block, DNS record) when Amir decides.

## 7. Open decisions for Amir
1. Approve the plan and staging setup.
2. Add the ArvanCloud A record for \`staging\`.
3. Basic Auth credentials holder and whether to add an IP allowlist.
4. Passport: keep/upgrade or move to Sanctum.
5. Whether composer.lock becomes tracked in git (recommended).
