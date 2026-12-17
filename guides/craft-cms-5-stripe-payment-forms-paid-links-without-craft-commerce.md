# Craft CMS 5 Stripe Payment Forms & Shareable Paid Links Without Craft Commerce

> Accept fixed payments, custom donations, recurring Stripe subscriptions, and shareable Paid Links in Craft CMS 4.5+ & 5.x with 1-line Twig embeds, HMA

**Craft Commerce** is an extraordinary e-commerce engine when you need multi-warehouse inventory, tax zones, shipping calculators, and SKU matrices — but paying for and maintaining Craft Commerce just to sell retainers, event passes, donations, or recurring memberships on a content-first Craft CMS 5 site is massive overkill.

That is why we built **Stripe Payment Forms & Paid Links** (`flexext/craft-stripe-payments`) — a lightweight, zero-SDK commercial plugin for **Craft CMS 4.5+ and Craft CMS 5.x** that turns any Twig template or standalone URL into a high-converting Stripe Checkout flow in minutes.

## 1-Line Twig Integration & Auto-Generated Paid Links

Create a payment form once in the Craft Control Panel (Fixed-Price, Custom-Amount Donation with preset pills, or Monthly/Yearly Subscription) and embed it anywhere with zero jQuery:

```
{# Embed a complete Stripe checkout or donation card in any Twig template #}
{{ craft.stripePay.form('community-donation') }}

{# Or render a lightweight trigger button #}
{{ craft.stripePay.button('strategy-call') }}
```

Every form also automatically publishes a clean, shareable **Paid Link** at `/stripe-pay/` that you can drop straight into invoices, newsletters, or QR codes.

## Built for Serious Craft Agencies & Production Environments

  - **Native `.env` Secret Parsing:** Store Test and Live Stripe Restricted API Keys (`rk_test_...` / `rk_live_...`) and webhook secrets via `$STRIPE_SECRET_KEY` environment variables parsed safely through `App::parseEnv()` — never committed to Git.

  - **Zero External Composer SDK Conflicts:** Pure-PHP cURL client talking straight to Stripe REST API v1 across 135+ currencies (including zero-decimal JPY, KRW, VND) with a built-in 1-click **Test Stripe API** button in the Control Panel.

  - **HMAC-SHA256 Zero-Trust Webhooks + Refunds Ledger:** Verifies `Stripe-Signature` with 5-minute replay protection and rotated keys, logs every payment inside Craft CP, and lets editors run **1-click Live Sync**, **Full/Partial Refunds**, and formula-safe **CSV Export**.

  - **Developer Extensibility:** Listen to `PayService::EVENT_AFTER_PAYMENT_PAID` to provision Craft user accounts, send custom Slack/CRM alerts, or unlock gated digital deliverables immediately upon payment verification.

CRAFT CMS 4.5+ & 5.X — ZERO CRAFT COMMERCE REQUIRED

### Stripe Payment Forms & Paid Links for Craft CMS (flexext/craft-stripe-payments)

Fixed payments, custom donations, recurring subscriptions, shareable /stripe-pay/ links, 1-line Twig embeds, Control Panel Transactions & Refunds ledger, HMAC-SHA256 webhooks, and WCAG 2.2 AA Light/Dark UI.

[View Plugin & Documentation on GitHub](https://github.com/flexext-dev/craft-stripe-payments)[Explore All FlexExt Extensions](https://flexext.dev/)

## Multi-CMS Agency? Consistent Stripe Architecture Across Platforms

If your studio also builds on Joomla or OpenCart, we maintain matching pure-PHP, zero-Composer Stripe suites for [Joomla 4, 5 & 6](/en-gb/product/joomla-stripe-payment-forms-donations-paid-links-pro) and [OpenCart 4 & 3](/en-gb/product/stripe-payment-gateway-elements-apple-pay-opencart) using the exact same Zero-Trust HMAC-SHA256 webhook model.

---

## Recommended CMS & E-Commerce Extensions

- **FlexExt Stripe Payments & Paid Links (Craft CMS 5):** [https://flexext.dev/en-gb/catalog/craft-extensions](https://flexext.dev/en-gb/catalog/craft-extensions)
- **Craft CMS AI SEO & Agent Readiness Pro:** [https://flexext.dev/en-gb/product/craft-cms-ai-seo-agent-readiness-pro](https://flexext.dev/en-gb/product/craft-cms-ai-seo-agent-readiness-pro)
- **Craft CMS EAA & WCAG Accessibility Guard Pro:** [https://flexext.dev/en-gb/product/craft-cms-eaa-wcag-accessibility-guard-pro](https://flexext.dev/en-gb/product/craft-cms-eaa-wcag-accessibility-guard-pro)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/craft-cms-5-stripe-payment-forms-paid-links-without-craft-commerce](https://flexext.dev/en-gb/blog/craft-cms-5-stripe-payment-forms-paid-links-without-craft-commerce)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

