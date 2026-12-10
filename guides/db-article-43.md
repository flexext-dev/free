# Viva.com Smart Checkout v2 in OpenCart 4: 40+ EU Payment Methods & Zero-Commission Setup

> Complete setup guide for Viva.com (Viva Wallet) Smart Checkout v2 OAuth2 in OpenCart 4 & 3: accept 40+ European methods, automate GET webhook verifica

Expanding an OpenCart store across Europe creates a classic checkout dilemma: shoppers in Poland expect **BLIK**, Dutch buyers expect **iDEAL**, Belgian buyers expect **Bancontact**, German and Nordic shoppers love **Klarna**, Portuguese customers use **MB WAY**, and Greek customers rely on **IRIS** — while mobile shoppers everywhere demand 1-tap **Apple Pay** and **Google Pay**.

**Viva.com (formerly Viva Wallet) Smart Checkout v2** solves this with a single acquiring account spanning **24 European markets**, dynamically adapting payment methods to each shopper's location and device — plus Viva.com's unique commercial debit card cashback program that can reduce acquiring fees all the way down to **0%**.

## Why Legacy Viva Wallet Plugins Break on OpenCart 4 & PHP 8.2+

  - **Deprecated Basic-Only Checkout:** Older OpenCart plugins rely on legacy v1 order creation instead of modern **OAuth2 Client Credentials** (`POST /connect/token` → `POST /checkout/v2/orders`).

  - **Failed Webhook Verification Handshakes:** Viva.com rejects webhook URLs that do not respond to an HTTP `GET` probe with exact JSON `{"Key":""}`.

  - **No Admin Refund Workflow:** Store owners were forced to copy transaction IDs into the Viva dashboard to process partial or full refunds.

## How FlexExt Viva.com Smart Checkout Pro Automates Everything

| Component | Technical Implementation |
| --- | --- |
| Authentication | Pure-PHP cURL OAuth2 Client Credentials with automatic Bearer token retrieval (Demo & Production) |
| Supported Methods (40+) | Visa, Mastercard, Amex, Apple Pay, Google Pay, BLIK, Klarna, iDEAL, Bancontact, MB WAY, EPS, IRIS & Installments |
| Webhook Handshake | Built-in automatic `GET` handler returning `{"Key":"..."}` + Zero-Trust server transaction verification on `POST` |
| Order Controls | Pre-Authorization (Hold), custom Source Code, hex brand accent color, max installments, 5 status mappings |
| Admin Refunds & Sync | 1-Click Full & Partial Refunds via Viva Transactions API + Live Sync inside OpenCart Admin |

## 5-Minute OpenCart 4 & 3 Integration Checklist

  - Install `flexext_viva_oc4.ocmod.zip` (or `flexext_viva_oc3.ocmod.zip`) and activate your commercial license key.

  - In your Viva.com dashboard (*Settings → API Access*), copy your **Smart Checkout Client ID**, **Client Secret**, **Merchant ID**, **API Key**, and 4-digit **Source Code**.

  - Click **Test Viva.com OAuth2 API** directly inside OpenCart Admin to confirm live Bearer token authentication before accepting live orders.

  - Paste your **Webhook Verification Key** into Admin, click **Save**, and click **Verify** inside Viva.com Webhooks — our endpoint completes the `GET {"Key":"..."}` handshake automatically.

EUROPEAN ACQUIRING FOR OPENCART 4 & 3 — $39 ONE-TIME

### FlexExt Viva.com (Viva Wallet) Smart Checkout Pro

Official OAuth2 Smart Checkout v2, 40+ European payment methods across 24 markets, automatic GET Webhook Handshake, Pre-Authorization, 1-click Full & Partial Refunds, Live OAuth2 Tester, and WCAG 2.2 AA Light/Dark UI.

[View Viva.com Pro ($39)](/en-gb/product/viva-com-wallet-smart-checkout-payment-gateway-pro-opencart)[Try Live OpenCart 4 Demo](https://oc4-demo.flexext.dev/en-gb/product/iphone)

## Comparing Viva.com With Other Zero-Composer OpenCart Gateways

Not sure whether to launch with Viva.com, Revolut Pay, SumUp, Przelewy24, or Stripe? Read our head-to-head engineering breakdown: [Revolut Pay vs SumUp vs Stripe vs Viva.com in OpenCart 4](/en-gb/blog/revolut-pay-vs-sumup-vs-stripe-viva-opencart-4-payment-gateway-guide).

---

## Recommended CMS & E-Commerce Extensions

- **FlexExt Viva.com Smart Checkout v2 Pro (OpenCart 4 & 3):** [https://flexext.dev/en-gb/product/flexext-viva-com-smart-checkout-pro-opencart](https://flexext.dev/en-gb/product/flexext-viva-com-smart-checkout-pro-opencart)
- **FlexExt Stripe Payment Gateway + Apple Pay & Google Pay (OpenCart):** [https://flexext.dev/en-gb/product/stripe-payment-gateway-elements-apple-pay-opencart](https://flexext.dev/en-gb/product/stripe-payment-gateway-elements-apple-pay-opencart)
- **Product Licenses & Activation Keys (OpenCart):** [https://flexext.dev/en-gb/product/product-licenses-extension-for-opencart](https://flexext.dev/en-gb/product/product-licenses-extension-for-opencart)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/viva-com-smart-checkout-v2-opencart-4-eu-payment-methods-guide](https://flexext.dev/en-gb/blog/viva-com-smart-checkout-v2-opencart-4-eu-payment-methods-guide)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

