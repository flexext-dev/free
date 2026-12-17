# EU Withdrawal Button (June 2026) & EmpCo Legal Guarantee Guide for WooCommerce, OpenCart & Joomla (+ FlexExt Store Integration)

> Complete technical guide to Directive (EU) 2023/2673 Withdrawal Button & EmpCo 2024/825 Legal Guarantee / GARAN badges for WooCommerce, OpenCart 4/3 &

**Quick Summary (2026 EU Deadlines):** Online stores selling to EU consumers face two mandatory legal enforcement waves in 2026: **Directive (EU) 2023/2673** (mandatory prominent 2-step electronic *Withdrawal Button* with instant durable-medium receipt, effective **June 19, 2026**) and **EmpCo Directive (EU) 2024/825 + Reg. (EU) 2025/1960** (harmonised 2-Year Legal Guarantee Notice, GARAN Commercial Durability Label, and strict ban on unverified generic greenwashing phrases, effective **September 27, 2026**). **FlexExt EU Withdrawal Button & EmpCo Legal Shield** ships natively for **WooCommerce (HPOS)**, **OpenCart 4 & 3**, and **Joomla 4, 5 & 6** — and is **included 100% FREE inside FlexExt Store PRO ($79) and Ultimate ($199)** (optional $29 paid add-on for Basic & Standard).

## 1. Why EU E-Commerce Stores Need Both Modules in 2026

Most compliance plugins still focus solely on cookie banners or 2023 Omnibus price history. In 2026, European consumer authorities and competitor warning letters target two completely new storefront surfaces:

  - **Mandatory 2-Step Electronic Withdrawal Function (Directive (EU) 2023/2673):** Every store selling to EU consumers must display a continuously accessible, clearly labeled withdrawal trigger (e.g. *"Withdraw from Contract"*) inside the same interface used to place the order. Clicking it must collect the minimum declaration fields, present a clear confirmation step (*"Confirm Withdrawal"*), and dispatch an immediate durable-medium confirmation containing the exact UTC timestamp and declaration summary.

  - **Harmonised EmpCo Legal Guarantee Notice & GARAN Durability Label (Directive (EU) 2024/825 & Reg. (EU) 2025/1960):** Storefronts must display the harmonised EU statutory 2-year legal guarantee notice clearly before checkout. Where a manufacturer provides a free commercial durability guarantee exceeding 2 years covering the whole product, stores can render the official **GARAN** label alongside structured `WarrantyPromise` JSON-LD. At the same time, unsubstantiated buzzwords like *"eco-friendly"*, *"climate neutral"*, or *"100% green"* become illegal generic environmental claims across product pages and blog posts.

## 2. Engineered for Speed, Adaptive Light/Dark Contrast & Zero Database Bloat

Instead of dumping audit records into heavy `wp_postmeta` or bloated core tables, every edition of FlexExt EU Withdrawal Button & EmpCo Legal Shield uses a dedicated, indexed SQL audit table with:

  - **Tamper-Evident SHA-256 Receipt Hashes:** Every confirmed withdrawal generates a cryptographic SHA-256 receipt hash and UTC timestamp stored in the audit ledger and emailed immediately to both customer and store admin.

  - **AES-256-GCM Encrypted Refund IBAN:** Optional refund bank details are encrypted at rest with AES-256-GCM and displayed masked in admin logs.

  - **True Website-Adaptive Light/Dark UI (WCAG 2.2 AA):** Zero forced dark cards on light websites. Every notice card reads your storefront's real background luminance (`L < 0.35`) and theme selectors (`data-bs-theme="dark"`, `.dark`) so light sites always stay crisp light and dark sites switch cleanly with verified ≥ 4.5:1 contrast.

  - **Automated EmpCo Greenwashing Scanner:** Audits product descriptions and CMS articles in one click to flag prohibited generic environmental claims before regulators or competitors spot them.

## 3. Native FlexExt Store Integration: FREE in PRO & Ultimate, Paid Add-On for Lower Editions

If you run [**FlexExt Store for Joomla 4, 5 & 6**](https://flexext.store/) (native PSR-4 e-commerce with `compat6 = 0`), you do not have to configure separate legal plugins or juggle extra keys:

| FlexExt Store Edition | EU Withdrawal & EmpCo PRO Status | License Activation |
| --- | --- | --- |
| **FlexExt Store Basic** (Free GPL) | Optional Paid Add-on ($29 launch / $39 regular) | Standalone plugin license key (or Free Starter edition) |
| **FlexExt Store Standard** ($39) | Optional Paid Add-on ($29 launch / $39 regular) | Standalone plugin license key (or Free Starter edition) |
| **FlexExt Store PRO** ($79) | **INCLUDED 100% FREE ($29 Gift Included)** | Automatic unlock via active Store PRO license |
| **FlexExt Store Ultimate** ($199) | **INCLUDED 100% FREE ($29 Value Bundled)** | Automatic unlock via active Store Ultimate license (up to 3 domains) |

Inside **FlexExt Store PRO & Ultimate**, `plg_system_flexext_eu_withdrawal_pro` v1.0.3 automatically:

  - **Detects your active PRO / Ultimate store license** via `EditionHelper` and activates all PRO features with zero second key.

  - **Injects full-width GARAN & EmpCo Legal Guarantee boxes** directly underneath the Quantity + Add to Cart row on every FlexExt Store product page (leaving Quantity & Add to Cart cleanly aligned at the top).

  - **Scans both Joomla Articles (`#__content`) and FlexExt Store Products (`#__flexext_store_products`)** inside the EmpCo Greenwashing Scanner.

  - **Displays the prominent Directive 2023/2673 Withdrawal Bar** cleanly above the fixed Wishlist toolbar with automatic spacing.

Test it live right now on Joomla 6: [EU Withdrawal & EmpCo Showcase Page](https://j6-demo.flexext.dev/index.php/en/eu-withdrawal-empco) and [Live FlexExt Store Product Page](https://j6-demo.flexext.dev/index.php/en/component/flexext_store?view=product&id=1).

## 4. Available Across WooCommerce, OpenCart 4 & 3, and Joomla 4, 5 & 6

Running multiple storefronts across different CMS platforms? Every platform shares the exact same legal standard, adaptive light/dark UI, and one-time lifetime licensing (no recurring SaaS fees):

| Platform & Edition | Price | Live Demo & Product Page |
| --- | --- | --- |
| **WooCommerce Free Starter** (HPOS Native) | Free ($0) | Download Free · WP Live Demo |
| **WooCommerce PRO** (Partial Items, IBAN AES-256, GARAN, Greenwashing Scanner, CSV) | $29 launch ($39 reg.) | View WooCommerce PRO · 4-in-1 EU Bundle ($49) |
| **OpenCart 4 & OpenCart 3 PRO** (Dual Package Included) | $19 launch ($29 reg.) | View OpenCart PRO · 4-in-1 Bundle ($39) · OC4 Demo |
| **Joomla 4, 5 & 6 Free Starter** (compat6 = 0) | Free ($0) | Download Free · J6 Live Demo |
| **Joomla 4, 5 & 6 PRO** (Standalone or FREE in FlexExt Store PRO/Ultimate) | $29 launch (FREE w/ Store PRO/Ult) | View Joomla PRO · FlexExt Store Pricing |

## 5. Pair with EU Omnibus 30-Day Price History & GPSR Compliance

Already tackling 2026 compliance? Combine the Withdrawal Button & EmpCo Legal Shield with [**FlexExt EU Omnibus 30-Day Price & GPSR Compliance**](/en-gb/product/eu-omnibus-30-day-price-gpsr-compliance-pro-woocommerce) (built on its own lightweight SQL table with zero `wp_postmeta` bloat) via our discounted [WooCommerce 4-in-1 EU Legal Suite ($49)](/en-gb/product/complete-eu-ecommerce-legal-suite-bundle-woocommerce) or [OpenCart 4 & 3 4-in-1 Bundle ($39)](/en-gb/product/complete-eu-ecommerce-legal-suite-bundle-opencart) — and if you are building on Joomla 6, [**FlexExt Store PRO ($79) & Ultimate ($199)**](https://flexext.store/pricing.html) bundle EU Omnibus price tracking, EU OSS/VIES VAT, AND EU Withdrawal & EmpCo Legal Shield PRO out of the box.

---

## Recommended CMS & E-Commerce Extensions

- **FlexExt Store Basic Free (Joomla 4/5/6 E-Commerce):** [https://flexext.dev/en-gb/product/flexext-store-basic-free-joomla-ecommerce](https://flexext.dev/en-gb/product/flexext-store-basic-free-joomla-ecommerce)
- **FlexExt Store Pro (Joomla E-Commerce):** [https://flexext.dev/en-gb/product/flexext-store-pro-joomla-ecommerce](https://flexext.dev/en-gb/product/flexext-store-pro-joomla-ecommerce)
- **FlexExt Store Ultimate Multi-Site:** [https://flexext.dev/en-gb/product/flexext-store-ultimate-joomla-ecommerce](https://flexext.dev/en-gb/product/flexext-store-ultimate-joomla-ecommerce)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/eu-withdrawal-button-empco-2026-compliance-woocommerce-opencart-joomla-guide](https://flexext.dev/en-gb/blog/eu-withdrawal-button-empco-2026-compliance-woocommerce-opencart-joomla-guide)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

