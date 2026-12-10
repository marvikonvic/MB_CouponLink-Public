# MB CouponLink for Magento 2

![MB CouponLink - Delite linkove i QR kodove za kupone u Magentu 2](docs/screenshots/readme-banner-sr.png)

[![Version](https://img.shields.io/badge/version-1.1.3-0A66C2.svg)](https://github.com/marvikonvic/MB_CouponLink-Public)
[![Magento](https://img.shields.io/badge/Magento-2.4.7--p3%20to%202.4.9.x-EE672F.svg?logo=magento&logoColor=white)](#kompatibilnost)
[![PHP](https://img.shields.io/badge/PHP-8.2--8.5-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MB%20Perpetual%20Module%20License-6F42C1.svg)](LICENSE.md)

**Srpski** · [English](README.md)

`MB_CouponLink` pretvara pojedinačne i automatski generisane Magento Cart Price Rule kupone u bezbedne, kopirljive marketing linkove. Kupac otvara link, kupon se primenjuje na njegovu korpu, a zatim se preusmerava na Shopping Cart ili podešenu internu landing stranicu.

Javna dokumentacija i snimci ekrana modula.

## Sadržaj

- [1. O modulu](#mb-couponlink-for-magento-2)
- [2. Šta je novo](#2-šta-je-novo)
- [3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost](#3-ključne-funkcije-tehnologije-preduslovi-i-kompatibilnost)
  - [3.1 Zašto je modul koristan za timove za promocije?](#31-zašto-je-modul-koristan-za-timove-za-promocije)
  - [Ključne funkcije](#ključne-funkcije)
  - [Tehnologije](#tehnologije)
  - [Preduslovi](#preduslovi)
  - [Kompatibilnost](#kompatibilnost)
- [7. Upotreba](#7-upotreba)
  - [Bezbednost i ograničenja](#bezbednost-i-ograničenja)
- [9. Snimci ekrana](#9-snimci-ekrana)
- [11. Dokumentacija](#11-dokumentacija)
- [12. Licenca](#12-licenca)

## 2. Šta je novo

Verzija modula 1.1.3 dodaje odloženu primenu kupona na praznu korpu. Ovaj javni repozitorijum opisuje funkciju i njeno ponašanje u prodavnici.

## 3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost

### 3.1 Zašto je modul koristan za timove za promocije?

Delite linkove do kupona u kampanjama kako bi kupci primenili popust bez unosa koda.

### Ključne funkcije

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

### Tehnologije

Modul je Hyvä compatible bez dodatnog compatibility paketa ili theme override-a. Storefront tok nema template, layout, JavaScript, CSS, RequireJS, Knockout, jQuery, Alpine niti Tailwind zavisnost. Primena kupona se izvršava kroz Magento kontroler i quote/cart tok, dok Admin alati koriste odvojeni `adminhtml` stack.

### Preduslovi

Modul koristi Magento Cart Price Rules i checkout sesiju prodavnice.

### Kompatibilnost

Deklarisani opseg: Magento Open Source **2.4.7-p3–2.4.9.x** i PHP **8.2–8.5**, prema PHP zahtevima konkretne Magento verzije. Magento 2.4.8–2.4.9.x obuhvaćen je statičkom proverom.

Verzija 1.1.3 je funkcionalno potvrđena na:

- Magento Open Source **2.4.7-p3**;
- PHP CLI **8.3.33**;
- Hyvä storefront temi;
- single-store konfiguraciji sa jednim aktivnim coupon code-om po korpi.

Potvrđeni su pojedinačni i generated kuponi, javni linkovi, prazna korpa, automatska primena posle dodavanja proizvoda, Shopping Cart i Custom Landing Page redirect, UTM vrednosti, QR prikaz, copy alati i CSV export.

## 7. Upotreba

Modul koristi postojeću Magento Cart Price Rules dozvolu. Admin koji ima pristup **Marketing > Promotions > Cart Price Rules** ima pristup Coupon Link poljima, grid kolonama, copy akcijama i QR alatu.

Za pojedinačni kupon Admin bira `Specific Coupon`, unosi Coupon Code, podešava redirect i opcione UTM vrednosti, pa nakon čuvanja dobija status, opaque link, `Copy Link` i `QR Code`. Za automatski generisane kupone linkovi i statusi pojavljuju se u postojećem **Manage Coupon Codes** gridu.

Ako je korpa prazna, kupon se pamti u checkout sesiji i proverava pri prvom čuvanju korpe sa proizvodima. Ako je podešen `Custom Landing Page`, kupac se posle klika preusmerava na internu relativnu putanju; spoljni domeni, query stringovi, fragmenti i parent-path segmenti nisu dozvoljeni.

### Bezbednost i ograničenja

Token sadrži samo verziju, coupon ID i rule ID. Magento ponovo proverava pripadnost kupona pravilu, dostupnost i rezultat totals obračuna. Odgovor koristi `no-store`, `no-cache`, `noindex`, `nofollow` i `no-referrer` zaštite, a redirect ostaje na storefront domenu.

- Single-store implementacija koristi default storefront Base URL.
- Multicoupon nije podržan; aktivan može biti jedan coupon code.
- Copy All kopira samo trenutnu grid stranicu; za veći broj kodova koristi se export.
- Custom landing putanja se bezbednosno validira, ali modul ne proverava da li stranica vraća HTTP 200.
- Headless REST/GraphQL korpe nisu deo checkout-session toka.

## 9. Snimci ekrana

![Podešavanja linka pojedinačnog kupona](docs/screenshots/01-admin-specific-coupon-link.png)

![Linkovi automatski generisanih kupona](docs/screenshots/02-admin-generated-coupon-links.png)

![QR kod Coupon Linka](docs/screenshots/03-coupon-link-qr-code.png)

![Landing i UTM podešavanja](docs/screenshots/04-landing-page-and-utm-settings.png)

![CSV export Coupon Linkova](docs/screenshots/05-coupon-links-csv-export.png)

![Sačuvan kupon na Hyvä landing stranici](docs/screenshots/06-hyva-landing-page-pending-coupon.png)

![Primenjen kupon u Hyvä korpi](docs/screenshots/07-hyva-cart-applied-coupon.png)

![Popust kupona u Hyvä Checkout-u](docs/screenshots/08-hyva-checkout-discount.png)

## 11. Dokumentacija

[Istorija verzija modula](docs/changelog.sr.md).

## 12. Licenca

Softver je dostupan pod vlasničkom [MB trajnom licencom za modul](LICENSE.md). Modul trenutno nije ponuđen za komercijalnu prodaju.
