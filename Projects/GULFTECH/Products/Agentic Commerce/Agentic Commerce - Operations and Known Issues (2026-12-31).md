---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/agentic-commerce
---

# Agentic Commerce - Operations and Known Issues (2026-12-31)

Snapshot from the OxinTech Shop agent's brief of 2026-12-31 and its read-only verified feature list of 2026-12-17. See [[Agentic Commerce - Architecture]] for the live store and deploy flow. Contains no credentials or personal data.

## Known issues

| # | Issue | Details |
|---|---|---|
| 1 | End-of-life Laravel and abandoned packages | Production on oxintech.com runs Laravel 8.83, which is end-of-life. `laravelcollective/html` is abandoned (about 800 `Form::` calls on 2026-12-17), and `larabook/gateway` has not been updated since 2021. The Laravel 13 upgrade (PRs #258–#264) is on staging.oxintech.com and waiting on Amir's QA. The earlier estimate for the upgrade was about 56–150 hours. |
| 2 | Checkout does not lock stock | Checkout does not reserve or lock stock, so two customers can buy the last unit at the same time. This matters for the New Year sale, where each included variation has 1 unit. |
| 3 | GA4 undercounts purchases | On 2026-12-30 the store had 4 paid orders totaling 60,200,000 toman, while GA4 recorded 3. GA4 events send amounts as IRR with a toman price unit. On 2026-12-17 the daily GA4 report routine had repeatedly shown zeros. |
| 4 | TorobPay never tested live | TorobPay is built and deployed but switched off. On 2026-12-17 it was not configured, and `torobpay:install` had a bug (a typo in `$fillables`). Customers have only one live gateway, Asan Pardakht. |
| 5 | Low upload limits | nginx and PHP upload size limits are low, about 1–2 MB. This can also affect larger files such as videos and 3D models. |
| 6 | Image 404s | Some product images return 404. |
| 7 | Minor and catalog issues | Deleting media in the admin leaves thumbnail files behind. `/admin` returns 403 for guests (use `/admin/login`). Postal labels still had a placeholder sender phone on 2026-12-17. Most products have a single variation, and attribute filters are unused. Cart purging (`carts:purge-empty`) is manual. |
| 8 | Dependency and release hygiene | On 2026-12-17, `composer.lock` was not in git and the feature list described the repo as having no CI. The legacy `.gitlab-ci.yml` still points at an old path and `master`. |

## Fixed on 2026-12-31

- 500 error on the admin variations page (PR #284).
- Link previews showing the old logo.
- Product share images.

## Suggested fixes

1. **Upgrade:** finish Amir's QA on staging, then deploy Laravel 13 through the normal pull-request flow with a backup and a rollback pointer. Replace or wrap the abandoned packages that remain, and commit `composer.lock`.
2. **Stock:** reserve stock inside a database transaction with a row lock on the variation during checkout, and release it when payment fails or expires. Add a test for two simultaneous checkouts of the last unit.
3. **GA4:** compare each paid order with the purchase events sent, including purchases completed through the Asan Pardakht callback, and check the currency unit. Until then, use database orders as the source for daily reports.
4. **TorobPay:** confirm the `torobpay:install` bug is fixed, configure it, and run an admin-only payment and refund before enabling it for customers.
5. **Uploads:** raise the nginx and PHP upload limits to fit images, video and 3D models, and delete thumbnail files together with the original upload.
6. **Images:** scan published products for missing image files and restore or replace them; alert the admin when a product image is missing.
7. **Cleanup:** set the real sender details on postal labels, schedule empty-cart cleanup, and remove or update the legacy GitLab pipeline.

---
Back to [[Agentic Commerce]] · [[GULFTECH]]
