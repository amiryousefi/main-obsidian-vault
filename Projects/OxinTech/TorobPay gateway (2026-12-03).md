# TorobPay gateway (2026-12-03)

PR [#227](https://github.com/OxinGame-dev/e-commerce/pull/227) is live on oxintech.com. The gateway is enabled, and the public switch is off, so only admin accounts can use it.

- Squash-merge SHA: `114aa25d66ead4ae34446ede4441d69772aa3bd5`
- Rollback SHA: `202c61d6e002a1f4d02893eabed105d7c77b08ec` (previous HEAD, the Torob product API)
- DB backup: `/var/www/html/e-commerce/backups/deploys/oxin_ecommerce.20261203-172113.sql.gz`
- Rollback pointer: `/var/www/html/e-commerce/backups/deploys/pr227-torobpay-rollback.20261203-172113.txt`
- `.env` backup: `/var/www/html/e-commerce/.env.bak.pr227.20261203-172317`
- Deploy finished 2026-12-03 17:25:03 Asia/Tehran

## Settings

Admin path: [تنظیمات ← ترب‌پی](https://oxintech.com/admin/torobpay/settings)

- `TOROBPAY_ENABLED=true`
- `TOROBPAY_PUBLIC=false` (checkbox «نمایش برای همه مشتریان»)
- Base URL: `https://cpg.torobpay.com`
- Client id: `94363813`
- Return URL: `https://oxintech.com/torobpay/return`
- Eligible range: 20,000 to 100,000,000 toman
- Payment method id 8, slug `torobpay`, name «پرداخت اقساطی با ترب‌پی», `account_id=1`
- Cron (www-data, every 5 minutes): `php artisan torobpay:sync --since=48h`. Global `schedule:run` is not enabled.

Refunds of TorobPay orders must be done only by TorobPay. Cancel and edit go through the invoice's ترب‌پی buttons. The [TorobPay orders panel](https://panel.torobpay.com/s/orders) is the source of truth.

Credentials were written to the server `.env` and are not in this note. After writing, `.env` was set to `root:www-data` mode `640` so php-fpm can read it (it had been `600` owned by root).

## Smoke tests

Homepage, a product page and `/admin/login` returned 200. The Torob product API still returns 401 without a token. An OAuth token call succeeded. Eligibility for 200,000 toman returned `eligible=true`. The unauthenticated settings page redirects to login.

## Known issue

`php artisan torobpay:install` failed because `PaymentMethod` uses `$fillables` (typo). The payment-method row and admin permissions (498–503 on role_id 1) were created without mass assignment. Fix the typo in a later PR before relying on the install command.

## Next

Amir places the first admin test order (in-stock product, payable total at least 20,000 toman, complete address and mobile, pay with ترب‌پی), then confirms it in the TorobPay panel and the admin invoice. After that, turn on the public switch. Contract deadline for a successful order is about 2026-12-17.
