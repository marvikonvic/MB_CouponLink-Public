# MB CouponLink v1.1.3 For Magento 2

[![Version](https://img.shields.io/badge/version-1.1.3-0A66C2.svg)](https://github.com/marvikonvic/MB_CouponLink-Public)
[![Magento](https://img.shields.io/badge/Magento-2.4.7--p3%20to%202.4.9.x-EE672F.svg?logo=magento&logoColor=white)](#compatibility--kompatibilnost)
[![PHP](https://img.shields.io/badge/PHP-8.2--8.5-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MB%20Perpetual%20Module%20License-6F42C1.svg)](LICENSE.md)

> **Public documentation and screenshots for MB CouponLink v1.1.3 for Magento 2. No module source or installation packages.**

[Srpski (Latinica)](#srpski-latinica) | [English](#english) | [Screenshots](#screenshots--snimci-ekrana)

## Srpski (Latinica)

`MB_CouponLink` pretvara pojedinačne i automatski generisane Magento Cart Price Rule kupone u bezbedne, kopirljive marketing linkove. Kupac otvara link, kupon se primenjuje na njegovu korpu, a zatim se preusmerava na Shopping Cart ili podešenu internu landing stranicu.

Ovaj javni repozitorijum sadrži samo prezentacionu dokumentaciju, screenshotove i uslove licence. Source kod i instalacioni paketi modula nisu javno dostupni.

### Glavne funkcionalnosti

- Opaque šifrovani linkovi bez coupon code-a u URL-u.
- Automatska primena kupona na guest i customer korpe.
- Pamćenje kupona na praznoj korpi i primena nakon dodavanja proizvoda.
- Bezbedna zamena postojećeg kupona i idempotentno ponovno otvaranje linka.
- `Copy Link` za pojedinačni kupon.
- `Copy Selected Links` i `Copy All Links on This Page` za generated-coupon grid.
- Coupon status i link kolone u CSV/Excel XML exportu.
- UTM Builder za source, medium, campaign, term i content.
- Shopping Cart ili Custom Landing Page redirect.
- QR pregled i PNG/SVG preuzimanje.
- Serbian Latin (`sr_Latn_RS`) prevodi.
- Bez click trackinga, cron procesa i posebne ACL dozvole.

### Admin i storefront ponašanje

Modul koristi postojeću Magento Cart Price Rules dozvolu. Admin koji ima pristup **Marketing > Promotions > Cart Price Rules** ima pristup Coupon Link poljima, grid kolonama, copy akcijama i QR alatu.

Za pojedinačni kupon Admin bira `Specific Coupon`, unosi Coupon Code, podešava redirect i opcione UTM vrednosti, pa nakon čuvanja dobija status, opaque link, `Copy Link` i `QR Code`. Za automatski generisane kupone linkovi i statusi pojavljuju se u postojećem **Manage Coupon Codes** gridu.

Ako je korpa prazna, kupon se pamti u checkout sesiji i proverava pri prvom čuvanju korpe sa proizvodima. Ako je podešen `Custom Landing Page`, kupac se posle klika preusmerava na internu relativnu putanju; spoljni domeni, query stringovi, fragmenti i parent-path segmenti nisu dozvoljeni.

### Hyvä kompatibilnost

Modul je Hyvä compatible bez dodatnog compatibility paketa ili theme override-a. Storefront tok nema template, layout, JavaScript, CSS, RequireJS, Knockout, jQuery, Alpine niti Tailwind zavisnost. Primena kupona se izvršava kroz Magento kontroler i quote/cart tok, dok Admin alati koriste odvojeni `adminhtml` stack.

### Testirano na stage okruženju

Verzija 1.1.3 je funkcionalno potvrđena na:

- Magento Open Source **2.4.7-p3**;
- PHP CLI **8.3.33**;
- Hyvä storefront temi;
- single-store konfiguraciji sa jednim aktivnim coupon code-om po korpi.

Potvrđeni su pojedinačni i generated kuponi, javni linkovi, prazna korpa, automatska primena posle dodavanja proizvoda, Shopping Cart i Custom Landing Page redirect, UTM vrednosti, QR prikaz, copy alati i CSV export.

### Bezbednost i ograničenja

Token sadrži samo verziju, coupon ID i rule ID. Magento ponovo proverava pripadnost kupona pravilu, dostupnost i rezultat totals obračuna. Odgovor koristi `no-store`, `no-cache`, `noindex`, `nofollow` i `no-referrer` zaštite, a redirect ostaje na storefront domenu.

- Single-store implementacija koristi default storefront Base URL.
- Multicoupon nije podržan; aktivan može biti jedan coupon code.
- Copy All kopira samo trenutnu grid stranicu; za veći broj kodova koristi se export.
- Custom landing putanja se bezbednosno validira, ali modul ne proverava da li stranica vraća HTTP 200.
- Headless REST/GraphQL korpe nisu deo checkout-session toka.

### Istorija verzija

- **1.1.3** — odložena primena kupona na praznoj korpi i MB Perpetual Module License.
- **1.1.2** — javni storefront linkovi više ne nasleđuju Admin putanju ni secret key segment.
- **1.1.1** — kompatibilnost sa Endroid QR Code 4.8.5, 5.1 i 6.x API-jima.
- **1.1.0** — početno izdanje sa opaque linkovima, UTM Builderom, landing redirectom, QR alatima i generated-coupon grid proširenjima.

---

## English

`MB_CouponLink` turns specific and auto-generated Magento Cart Price Rule coupons into secure, copyable marketing links. A shopper opens a link, the coupon is applied to the cart, and the shopper is redirected to Shopping Cart or a configured internal landing page.

This public repository contains presentation documentation, screenshots, and license terms only. The module source code and installation packages are not publicly available.

### Main features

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

### Admin and storefront behavior

The module reuses Magento's existing Cart Price Rules permission. An Admin user who can access **Marketing > Promotions > Cart Price Rules** can access the Coupon Link fields, grid columns, clipboard actions, and QR tool.

For a specific coupon, the Admin selects `Specific Coupon`, enters the Coupon Code, configures the redirect and optional UTM values, and saves the rule to obtain its status, opaque link, `Copy Link`, and `QR Code`. Auto-generated coupons receive status and link tools in Magento's existing **Manage Coupon Codes** grid.

When the cart is empty, the coupon is retained in the checkout session and validated on the first cart save with products. With `Custom Landing Page`, the shopper is redirected to an internal relative path; external domains, query strings, fragments, and parent-path segments are rejected.

### Hyvä compatibility

The module is Hyvä compatible without an additional compatibility package or theme override. The storefront flow has no template, layout, JavaScript, CSS, RequireJS, Knockout, jQuery, Alpine, or Tailwind dependency. Coupon application uses Magento's controller and quote/cart flow, while Admin tools remain in the separate `adminhtml` stack.

### Tested on staging

Version 1.1.3 was functionally verified with:

- Magento Open Source **2.4.7-p3**;
- PHP CLI **8.3.33**;
- a Hyvä storefront theme;
- a single-store configuration with one active coupon code per cart.

Specific and generated coupons, public links, empty-cart handling, automatic application after adding a product, Shopping Cart and Custom Landing Page redirects, UTM values, QR preview, copy tools, and CSV export were verified.

### Security and limitations

The token contains only a version, coupon ID, and rule ID. Magento verifies coupon-to-rule ownership, availability, and the totals result. Responses use `no-store`, `no-cache`, `noindex`, `nofollow`, and `no-referrer` protections, while redirects remain on the storefront domain.

- The single-store implementation uses the default storefront Base URL.
- Multicoupon is not supported; one coupon code can be active.
- Copy All covers the current grid page; export is intended for larger batches.
- Custom landing paths are security-validated, but the module does not verify an HTTP 200 response.
- Headless REST/GraphQL carts are outside the checkout-session flow.

### Version history

- **1.1.3** — deferred empty-cart coupon application and the MB Perpetual Module License.
- **1.1.2** — public storefront links no longer inherit the Admin route or secret key segment.
- **1.1.1** — compatibility with the Endroid QR Code 4.8.5, 5.1, and 6.x APIs.
- **1.1.0** — initial release with opaque links, the UTM Builder, landing redirects, QR tools, and generated-coupon grid extensions.

## Compatibility / Kompatibilnost

- Declared range / Deklarisani opseg: Magento Open Source **2.4.7-p3–2.4.9.x**.
- PHP **8.2–8.5**, subject to the requirements of the installed Magento version.
- Runtime staging confirmation / Runtime stage potvrda: Magento Open Source **2.4.7-p3**, PHP **8.3.33**, Hyvä storefront.
- Magento 2.4.8–2.4.9.x is statically checked but not included in the runtime staging confirmation.

## Screenshots / Snimci ekrana

| Admin | Admin |
| --- | --- |
| [![Specific coupon link settings / Podešavanja linka pojedinačnog kupona](docs/screenshots/01-admin-specific-coupon-link.png)](docs/screenshots/01-admin-specific-coupon-link.png) | [![Auto-generated coupon links / Linkovi automatski generisanih kupona](docs/screenshots/02-admin-generated-coupon-links.png)](docs/screenshots/02-admin-generated-coupon-links.png) |
| Specific coupon, landing path, UTM fields and saved link / Pojedinačni kupon, landing putanja, UTM polja i sačuvani link | Auto-generated coupon grid, bulk copy and export / Grid automatski generisanih kupona, grupno kopiranje i export |
| [![Coupon link QR code / QR kod Coupon Linka](docs/screenshots/03-coupon-link-qr-code.png)](docs/screenshots/03-coupon-link-qr-code.png) | [![Landing and UTM settings / Landing i UTM podešavanja](docs/screenshots/04-landing-page-and-utm-settings.png)](docs/screenshots/04-landing-page-and-utm-settings.png) |
| QR code preview / Pregled QR koda | Shopping Cart or Custom Landing Page redirect with UTM Builder / Shopping Cart ili Custom Landing Page redirect sa UTM Builderom |
| [![Coupon link CSV export / CSV export Coupon Linkova](docs/screenshots/05-coupon-links-csv-export.png)](docs/screenshots/05-coupon-links-csv-export.png) | |
| Coupon status and opaque links in CSV export / Status kupona i opaque linkovi u CSV exportu | |

| Hyvä storefront | Hyvä storefront |
| --- | --- |
| [![Pending coupon on a Hyvä landing page / Sačuvan kupon na Hyvä landing stranici](docs/screenshots/06-hyva-landing-page-pending-coupon.png)](docs/screenshots/06-hyva-landing-page-pending-coupon.png) | [![Applied coupon in the Hyvä cart / Primenjen kupon u Hyvä korpi](docs/screenshots/07-hyva-cart-applied-coupon.png)](docs/screenshots/07-hyva-cart-applied-coupon.png) |
| Empty-cart coupon saved on the configured landing page / Kupon za praznu korpu sačuvan na podešenoj landing stranici | Automatically applied discount in the cart / Automatski primenjen popust u korpi |
| [![Coupon discount in Hyvä Checkout / Popust kupona u Hyvä Checkout-u](docs/screenshots/08-hyva-checkout-discount.png)](docs/screenshots/08-hyva-checkout-discount.png) | |
| Applied coupon displayed in the checkout summary / Primenjen kupon prikazan u checkout pregledu | |

## Licenca / License

Softver je dostupan pod vlasničkom [MB trajnom licencom za modul](LICENSE.md). Modul trenutno nije ponuđen za komercijalnu prodaju.

The Software is licensed under the proprietary [MB Perpetual Module License](LICENSE.md). The module is not currently offered for commercial sale.
