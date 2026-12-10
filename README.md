# MB CouponLink for Magento 2

![MB CouponLink - Share coupon links and QR codes in Magento 2](docs/screenshots/readme-banner-en.png)

[![Version](https://img.shields.io/badge/version-1.1.3-0A66C2.svg)](https://github.com/marvikonvic/MB_CouponLink-Public)
[![Magento](https://img.shields.io/badge/Magento-2.4.7--p3%20to%202.4.9.x-EE672F.svg?logo=magento&logoColor=white)](#compatibility)
[![PHP](https://img.shields.io/badge/PHP-8.2--8.5-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MB%20Perpetual%20Module%20License-6F42C1.svg)](LICENSE.md)

[Srpski](README.sr.md) · **English**

`MB_CouponLink` turns specific and auto-generated Magento Cart Price Rule coupons into secure, copyable marketing links. A shopper opens a link, the coupon is applied to the cart, and the shopper is redirected to Shopping Cart or a configured internal landing page.

Public product documentation and screenshots.

## Table of contents

- [1. Overview](#mb-couponlink-for-magento-2)
- [2. What's new](#2-whats-new)
- [3. Key features, tech stack, prerequisites and compatibility](#3-key-features-tech-stack-prerequisites-and-compatibility)
  - [3.1 Why is the module useful for promotion teams?](#31-why-is-the-module-useful-for-promotion-teams)
  - [Key features](#key-features)
  - [Tech stack](#tech-stack)
  - [Prerequisites](#prerequisites)
  - [Compatibility](#compatibility)
- [7. Usage](#7-usage)
  - [Security and limitations](#security-and-limitations)
- [9. Screenshots](#9-screenshots)
- [11. Documentation](#11-documentation)
- [12. License](#12-license)

## 2. What's new

Module version 1.1.3 adds deferred application for empty carts. This public repository documents the feature and its storefront behavior.

## 3. Key features, tech stack, prerequisites and compatibility

### 3.1 Why is the module useful for promotion teams?

Share coupon links in campaigns and let shoppers apply the discount without typing a code.

### Key features

- Opaque encrypted links without exposing the coupon code in the URL.
- Automatic application to guest and customer carts.
- Empty-cart coupon persistence and application after a product is added.
- Safe coupon replacement and idempotent repeated link handling.
- `Copy Link` for a specific coupon.
- `Copy Selected Links` and `Copy All Links on This Page` for generated coupons.
- Coupon status and link columns in CSV/Excel XML exports.
- UTM Builder for source, medium, campaign, term, and content.
- Shopping Cart or Custom Landing Page redirects.
- QR preview with PNG/SVG downloads.
- Serbian Latin (`sr_Latn_RS`) translations.
- No click tracking, cron process, or separate ACL permission.

### Tech stack

The module is Hyvä compatible without an additional compatibility package or theme override. The storefront flow has no template, layout, JavaScript, CSS, RequireJS, Knockout, jQuery, Alpine, or Tailwind dependency. Coupon application uses Magento's controller and quote/cart flow, while Admin tools remain in the separate `adminhtml` stack.

### Prerequisites

The module uses Magento Cart Price Rules and the storefront checkout session.

### Compatibility

Declared platform range: Magento Open Source **2.4.7-p3–2.4.9.x** and PHP **8.2–8.5**, subject to Magento's own PHP requirements. Magento 2.4.8–2.4.9.x was checked statically.

Version 1.1.3 was functionally verified with:

- Magento Open Source **2.4.7-p3**;
- PHP CLI **8.3.33**;
- a Hyvä storefront theme;
- a single-store configuration with one active coupon code per cart.

Specific and generated coupons, public links, empty-cart handling, automatic application after adding a product, Shopping Cart and Custom Landing Page redirects, UTM values, QR preview, copy tools, and CSV export were verified.

## 7. Usage

The module reuses Magento's existing Cart Price Rules permission. An Admin user who can access **Marketing > Promotions > Cart Price Rules** can access the Coupon Link fields, grid columns, clipboard actions, and QR tool.

For a specific coupon, the Admin selects `Specific Coupon`, enters the Coupon Code, configures the redirect and optional UTM values, and saves the rule to obtain its status, opaque link, `Copy Link`, and `QR Code`. Auto-generated coupons receive status and link tools in Magento's existing **Manage Coupon Codes** grid.

When the cart is empty, the coupon is retained in the checkout session and validated on the first cart save with products. With `Custom Landing Page`, the shopper is redirected to an internal relative path; external domains, query strings, fragments, and parent-path segments are rejected.

### Security and limitations

The token contains only a version, coupon ID, and rule ID. Magento verifies coupon-to-rule ownership, availability, and the totals result. Responses use `no-store`, `no-cache`, `noindex`, `nofollow`, and `no-referrer` protections, while redirects remain on the storefront domain.

- The single-store implementation uses the default storefront Base URL.
- Multicoupon is not supported; one coupon code can be active.
- Copy All covers the current grid page; export is intended for larger batches.
- Custom landing paths are security-validated, but the module does not verify an HTTP 200 response.
- Headless REST/GraphQL carts are outside the checkout-session flow.

## 9. Screenshots

![Specific coupon link settings](docs/screenshots/01-admin-specific-coupon-link.png)

![Auto-generated coupon links](docs/screenshots/02-admin-generated-coupon-links.png)

![Coupon link QR code](docs/screenshots/03-coupon-link-qr-code.png)

![Landing and UTM settings](docs/screenshots/04-landing-page-and-utm-settings.png)

![Coupon link CSV export](docs/screenshots/05-coupon-links-csv-export.png)

![Pending coupon on a Hyvä landing page](docs/screenshots/06-hyva-landing-page-pending-coupon.png)

![Applied coupon in the Hyvä cart](docs/screenshots/07-hyva-cart-applied-coupon.png)

![Coupon discount in Hyvä Checkout](docs/screenshots/08-hyva-checkout-discount.png)

## 11. Documentation

[Module version history](docs/changelog.md).

## 12. License

The Software is licensed under the proprietary [MB Perpetual Module License](LICENSE.md). The module is not currently offered for commercial sale.
