# Torob integration (2026-12-03)

PR [#226](https://github.com/OxinGame-dev/e-commerce/pull/226) was squash-merged and deployed to production the same day. The shop stayed up. Prod HEAD is `202c61d6`. Rollback SHA is `5988dc08`.

## What shipped

- Server-rendered Torob meta tags on each product page: `product_id`, `product_name`, `product_price` (toman, no ×10), `availability` (`instock` / `outofstock`), `og:image`, and `guarantee` only when the product has a real warranty attribute.
- Dedicated Torob sitemaps, listed from the existing index: `https://oxintech.com/sitemaps/torob-1.xml` (1,000 URLs) and `https://oxintech.com/sitemaps/torob-2.xml` (755 URLs). `robots.txt` now points at `https://oxintech.com/sitemaps/index.xml`.
- Product API v3 at `POST https://oxintech.com/torob_api/v3/products`. Torob signs each request; the shop verifies the EdDSA JWT with Torob’s public key. There is no shop-side token to copy from the panel. The JWT `aud` must be `oxintech.com`.
- The hardcoded seller-card text «گارانتی ۲۴ ماهه آونک» was removed. Real warranty attributes are shown when present.

## Smoke tests

In-stock sample: [Corsair K100 RGB SE](https://oxintech.com/product/%da%a9%db%8c%d8%a8%d9%88%d8%b1%d8%af-%da%af%db%8c%d9%85%db%8c%d9%86%da%af-%da%a9%d9%88%d8%b1%d8%b3%db%8c%d8%b1-corsair-k100-rgb-se-midnight-gold-edition/) (`product_id=1756`, price `40000000`, `instock`). Out-of-stock and warranty samples also returned the expected tags. The API returns `401` without a token. Homepage and admin login returned 200.

The first unauthenticated API call returned 500 because `storage/logs/laravel-2026-12-03.log` was owned by root (from an earlier root artisan command) and `www-data` could not append. Ownership was set back to `www-data:www-data`, after which the same request correctly returned 401. A later root artisan command on a new day can recreate this.

## Still to do in Torob’s panel

- Submit the sitemap: `https://oxintech.com/sitemaps/index.xml`
- Register the API: `POST https://oxintech.com/torob_api/v3/products`
