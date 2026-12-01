# How to Accept Przelewy24 (BLIK, Apple Pay & Bank Transfers) Donations in WordPress Without WooCommerce

> Step-by-step guide for NGOs, foundations, creators, and clubs to accept instant Przelewy24 BLIK, Apple Pay, Google Pay, and bank transfer donations in

Foundations, NGOs, animal shelters, parishes, sports clubs, journalists, and open-source creators in Poland know that **BLIK and fast online bank transfers via Przelewy24 (P24)** account for over 75% of donor conversions. Yet installing a full e-commerce engine like WooCommerce—plus cart, shipping, and checkout pages—just to collect a 50 PLN donation adds megabytes of unnecessary database and script overhead and cuts mobile completion rates in half.

## Why Standalone Przelewy24 Shortcode Forms Convert Better

- **3-Second BLIK Flow:** Donors click a preset amount button (e.g., 25 PLN, 50 PLN, 100 PLN, or custom), enter an optional dedication, and confirm immediately via Przelewy24 BLIK, Apple Pay, Google Pay, card, or instant Polish bank transfer.
- **Official Przelewy24 REST API v1 + SHA-384 Webhook Security:** Every transaction is cryptographically signed with your P24 Merchant ID, POS ID, and CRC key, then verified asynchronously server-to-server via `/wp-json/` REST webhooks before marking a donation as paid.
- **Under 15 KB Frontend Footprint:** Zero WooCommerce tables, zero jQuery dependency, and full WCAG 2.2 AA Light/Dark contrast on Gutenberg, Elementor, GeneratePress, Astra, and Kadence.

## Compare P24 Donations Lite (Free) vs P24 Donations PRO

CapabilityP24 Donations Lite (Free)P24 Donations PRO ($35)**Official Przelewy24 Sandbox & Live REST API (BLIK, Cards, Banks)**YesYes**Preset & Custom Donation Amounts + Shortcode Embed**YesYes (Unlimited Independent Campaigns)**Live Fundraising Goal Progress Bars & Supporter Counters**—Yes**Public Donor Wall (Named or Anonymous Dedications)**—Yes**Automated HTML Thank-You Receipts & Accounting CSV Export**Basic WP-Admin LogFull Email Receipts + Filtered CSV Export

### Start Accepting BLIK Donations in 2 Minutes

Download the 100% free starter right now ([Download P24 Donations Lite v1.2.2 .ZIP](https://flexext.dev/free-download/84) | [Product Page](https://flexext.dev/en-gb/product/p24-donations-lite-wordpress) | [GitHub Source](https://github.com/flexext-dev/free/tree/main/wordpress/flexext-darowizny-dla-przelewy24-lite)), or unlock unlimited fundraising campaigns, goal bars, donor walls, and automated email receipts in [FlexExt P24 Donations PRO for WordPress](https://flexext.dev/en-gb/product/p24-donations-pro-wordpress).

## Frequently Asked Questions

Do I need WooCommerce installed to use FlexExt P24 Donations?No! Both P24 Donations Lite and P24 Donations PRO are 100% standalone WordPress plugins that work on any standard WordPress 6.x installation without WooCommerce.

Can I test donations using a Przelewy24 Sandbox account before going live?Yes. Toggle Sandbox Mode in WP-Admin settings to test full end-to-end transaction registration and webhook verification against `sandbox.przelewy24.pl` before switching to production credentials.

Which payment methods can donors choose on Przelewy24?Donors get access to all payment channels active on your Przelewy24 merchant account, including BLIK, Apple Pay, Google Pay, Visa/Mastercard, and 30+ instant Polish bank transfers.

Is the plugin bilingual (English and Polish)?Yes! The plugin ships with clean English defaults plus complete native Polish (`pl_PL`) translations ready out of the box.

Can I upgrade from P24 Donations Lite to P24 Donations PRO without losing configuration?Yes. You can upgrade seamlessly at any time and unlock multi-campaign goal progress bars, donor walls, automated HTML thank-you emails, and CSV accounting exports.

{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Do I need WooCommerce installed to use FlexExt P24 Donations?","acceptedAnswer":{"@type":"Answer","text":"No! Both P24 Donations Lite and P24 Donations PRO are 100% standalone WordPress plugins that work on any standard WordPress 6.x installation without WooCommerce."}},{"@type":"Question","name":"Can I test donations using a Przelewy24 Sandbox account before going live?","acceptedAnswer":{"@type":"Answer","text":"Yes. Toggle Sandbox Mode in WP-Admin settings to test full end-to-end transaction registration and webhook verification against `sandbox.przelewy24.pl` before switching to production credentials."}},{"@type":"Question","name":"Which payment methods can donors choose on Przelewy24?","acceptedAnswer":{"@type":"Answer","text":"Donors get access to all payment channels active on your Przelewy24 merchant account, including BLIK, Apple Pay, Google Pay, Visa/Mastercard, and 30+ instant Polish bank transfers."}},{"@type":"Question","name":"Is the plugin bilingual (English and Polish)?","acceptedAnswer":{"@type":"Answer","text":"Yes! The plugin ships with clean English defaults plus complete native Polish (`pl_PL`) translations ready out of the box."}},{"@type":"Question","name":"Can I upgrade from P24 Donations Lite to P24 Donations PRO without losing configuration?","acceptedAnswer":{"@type":"Answer","text":"Yes. You can upgrade seamlessly at any time and unlock multi-campaign goal progress bars, donor walls, automated HTML thank-you emails, and CSV accounting exports."}}]}
.flx-geo-guide {
  --flx-art-bg: #ffffff;
  --flx-art-surface: #f8fafc;
  --flx-art-text: #0f172a;
  --flx-art-muted: #334155;
  --flx-art-border: #cbd5e1;
  --flx-art-accent: #1d4ed8;
  --flx-art-cta-bg: #eff6ff;
  --flx-art-cta-border: #93c5fd;
  --flx-art-code-bg: #f1f5f9;
  --flx-art-code-fg: #0f172a;
  background-color: var(--flx-art-bg);
  color: var(--flx-art-text);
  line-height: 1.75;
}
[data-bs-theme="dark"] .flx-geo-guide,
html.dark .flx-geo-guide,
body.dark .flx-geo-guide {
  --flx-art-bg: #0f172a;
  --flx-art-surface: #1e293b;
  --flx-art-text: #f8fafc;
  --flx-art-muted: #cbd5e1;
  --flx-art-border: #334155;
  --flx-art-accent: #60a5fa;
  --flx-art-cta-bg: #172554;
  --flx-art-cta-border: #1d4ed8;
  --flx-art-code-bg: #1e293b;
  --flx-art-code-fg: #f8fafc;
}
.flx-geo-guide h2, .flx-geo-guide h3, .flx-geo-guide h4 { color: var(--flx-art-text); margin-top: 1.75rem; font-weight: 700; }
.flx-geo-guide p, .flx-geo-guide li { color: var(--flx-art-text); }
.flx-geo-guide a { color: var(--flx-art-accent); font-weight: 600; }
.flx-geo-guide code { background-color: var(--flx-art-code-bg); color: var(--flx-art-code-fg); padding: 0.15rem 0.4rem; border-radius: 5px; font-size: 0.9em; }
.flx-geo-guide .flx-geo-table { width: 100%; border-collapse: collapse; margin: 1.5rem 0; background-color: var(--flx-art-bg); color: var(--flx-art-text); border: 1px solid var(--flx-art-border); }
.flx-geo-guide .flx-geo-table th, .flx-geo-guide .flx-geo-table td { padding: 0.75rem 1rem; border: 1px solid var(--flx-art-border); color: var(--flx-art-text); background-color: var(--flx-art-bg); vertical-align: top; }
.flx-geo-guide .flx-geo-table thead th { background-color: var(--flx-art-surface); color: var(--flx-art-text); font-weight: 700; }
.flx-geo-guide .flx-geo-card { background-color: var(--flx-art-surface); color: var(--flx-art-text); border: 1px solid var(--flx-art-border); border-radius: 12px; padding: 1.25rem 1.5rem; margin: 1.5rem 0; }
.flx-geo-guide .flx-geo-cta { background-color: var(--flx-art-cta-bg); color: var(--flx-art-text); border: 1px solid var(--flx-art-cta-border); border-radius: 14px; padding: 1.5rem; margin: 2rem 0; }
.flx-geo-guide details.flx-geo-faq { background-color: var(--flx-art-surface); color: var(--flx-art-text); border: 1px solid var(--flx-art-border); border-radius: 10px; padding: 0.9rem 1.15rem; margin-bottom: 0.75rem; }
.flx-geo-guide details.flx-geo-faq summary { font-weight: 700; cursor: pointer; color: var(--flx-art-text); }
.flx-geo-guide details.flx-geo-faq p { margin: 0.65rem 0 0 0; color: var(--flx-art-muted); }

---

## Recommended CMS & E-Commerce Extensions

- **Real-Time WCAG 2.2 & EAA Editor Guard Pro (WordPress):** [https://flexext.dev/en-gb/product/real-time-wcag-eaa-editor-guard-wordpress](https://flexext.dev/en-gb/product/real-time-wcag-eaa-editor-guard-wordpress)
- **Real-Time WCAG 2.2 & EAA Editor Guard Pro (Joomla 4/5/6):** [https://flexext.dev/en-gb/product/real-time-wcag-eaa-editor-guard-joomla](https://flexext.dev/en-gb/product/real-time-wcag-eaa-editor-guard-joomla)
- **Web Accessibility & EAA Guard Free (Joomla):** [https://flexext.dev/en-gb/product/web-accessibility-eaa-guard-free-joomla](https://flexext.dev/en-gb/product/web-accessibility-eaa-guard-free-joomla)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/accept-przelewy24-blik-donations-in-wordpress-without-woocommerce](https://flexext.dev/en-gb/blog/accept-przelewy24-blik-donations-in-wordpress-without-woocommerce)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

