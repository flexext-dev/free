# EU Withdrawal Button (June 2026) & EmpCo Legal Shield for WooCommerce, OpenCart & Joomla (+ Free in FlexExt Store PRO/Ultimate)

> Hands-on guide to EU Directive 2023/2673 Withdrawal Button and EmpCo 2024/825 Legal Guarantee / GARAN rules for WooCommerce, OpenCart 4/3, and Joomla 4/5/6. Included free in FlexExt Store PRO and Ultimate, paid add-on for Basic and Standard.

Online stores selling into the EU face two new legal requirements in 2026 that cookie banners and Omnibus price trackers do not solve:

1. **Directive (EU) 2023/2673 (June 19, 2026):** Stores must display a prominent, continuously accessible 2-step electronic **Withdrawal Button** in the same interface where the order was placed, followed by an immediate durable-medium confirmation receipt.
2. **EmpCo Directive (EU) 2024/825 & Reg. (EU) 2025/1960 (September 27, 2026):** Storefronts must present the harmonised EU 2-year statutory legal guarantee notice, render official **GARAN** durability badges where manufacturers offer >2-year free guarantees, and remove unverified generic environmental claims ("eco-friendly", "climate neutral", "100% green").

## What We Built (Zero Bloat, Adaptive Light/Dark UI)

We released **FlexExt EU Withdrawal Button & EmpCo Legal Shield** across **WooCommerce (HPOS)**, **OpenCart 4 & 3**, and **Joomla 4, 5 & 6** (`compat6 = 0`):

- **Dedicated Lightweight SQL Audit Table:** Zero `wp_postmeta` bloat. Stores every withdrawal declaration with a tamper-evident **SHA-256 receipt hash**, UTC timestamp, and **AES-256-GCM encrypted refund IBAN**.
- **True Website-Adaptive Light/Dark Contrast:** Reads the real background luminance of your theme instead of blind OS dark mode overrides, keeping light websites crisp light and dark templates WCAG 2.2 AA readable (>= 4.5:1).
- **Automated EmpCo Greenwashing Scanner:** Flags prohibited generic eco-claims across product catalogs and CMS articles in one click.

## Native FlexExt Store (`flexext.store`) Integration: Free in PRO & Ultimate

For Joomla 4, 5, and 6 merchants running **[FlexExt Store](https://flexext.store/pricing.html)**, `plg_system_flexext_eu_withdrawal_pro` v1.0.3 integrates straight into `com_flexext_store`:

| FlexExt Store Edition | EU Withdrawal & EmpCo PRO | Activation |
|---|---|---|
| **Basic (Free GPL)** | Optional Paid Add-on ($29 launch / $39 reg.) | Standalone license key (or Free Starter edition) |
| **Standard ($39)** | Optional Paid Add-on ($29 launch / $39 reg.) | Standalone license key (or Free Starter edition) |
| **PRO ($79)** | **Included 100% FREE ($29 gift)** | Automatic unlock via active Store PRO license |
| **Ultimate ($199)** | **Included 100% FREE ($29 bundled)** | Automatic unlock via active Store Ultimate license (3 domains) |

When active on FlexExt Store, the plugin automatically renders full-width GARAN (`WarrantyPromise` JSON-LD) and EU Legal Guarantee cards right beneath the Quantity + Add to Cart row on every product page, places the Withdrawal Bar cleanly above the Wishlist toolbar, and extends the Greenwashing Scanner to `#__flexext_store_products`.

## Live Demos & Links

- Full technical breakdown (WooCommerce, OpenCart 4/3, Joomla): https://flexext.dev/en-gb/blog/eu-withdrawal-button-empco-2026-compliance-woocommerce-opencart-joomla-guide
- Joomla 6 & FlexExt Store integration guide: https://flexext.store/blog/eu-withdrawal-button-empco-2026-joomla-ecommerce-guide.html
- Joomla 6 live showcase: https://j6-demo.flexext.dev/index.php/en/eu-withdrawal-empco
- WooCommerce live demo: https://wp-demo.flexext.dev/product/flexext-pro-demo-product-nip-test/
- OpenCart 4 live demo: https://oc4-demo.flexext.dev/
