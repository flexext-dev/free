# How to Add llms.txt to Shopify (2026): Complete AI Search & ChatGPT Shopping Guide

> Step-by-step guide to adding /llms.txt and sharded AI catalog feeds to Shopify using App Proxy and Theme App Embeds for ChatGPT, Perplexity & Google A

Shopify does not let merchants upload arbitrary root files like `/llms.txt` directly to the server filesystem. If you want ChatGPT Shopping, Perplexity, Claude, and Google AI Overviews to read your live prices, variants, collections, and store policies accurately, you need a Shopify-native architecture that stays in sync automatically.

  **Want to deploy `/llms.txt` on your Shopify store in 60 seconds?**

  Install our official [FlexExt AI SEO & llms.txt app on the Shopify App Store](https://apps.shopify.com/flexext-ai-seo-llms-txt) (Free Forever up to 50 SKUs, Growth Pro $6.99/mo up to 5,000 SKUs) or review the full feature breakdown on our [Shopify AI SEO & llms.txt product page](/en-gb/product/shopify-ai-seo-llms-txt-app).

## Why Shopify Stores Cannot Simply Upload `/llms.txt` to the Root

Unlike OpenCart, WordPress, Joomla, or Craft CMS where you have direct access to the webroot or server routing, Shopify is a hosted platform. You cannot drop a static `llms.txt` file at `https://yourstore.com/llms.txt` via FTP. Merchants typically try three workarounds — and two of them break quickly:

  - **Manual Shopify Page or Redirect:** A static page at `/pages/llms-txt` returns full theme HTML (navigation, footer, cookie scripts) instead of clean `text/plain` or `text/markdown`, and prices go stale the moment you run a sale.

  - **Theme File Hack:** Injecting a Liquid template still wraps output in theme chrome unless you strip layout tags, cannot paginate large catalogs cleanly, and risks breaking during theme updates.

  - **Official Shopify App Proxy + Theme App Embed (Recommended):** A Shopify App Proxy serves pure Markdown and JSON directly on your store's own domain (`https://yourstore.com/apps/llms-txt`) while a Theme App Embed injects the machine-readable `` discovery tag in `` with zero theme code edits.

## What AI Shopping Agents Actually Look For on Shopify

Modern AI crawlers (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, and `Google-Extended`) evaluate five concrete signals when deciding whether to recommend your products:

  - **Clean Markdown Store Index (`/apps/llms-txt`):** Store summary, primary collections, shipping & return policies, and direct links to sharded product feeds.

  - **Sharded Full Product Catalog (`/apps/llms-txt/llms-full.txt?page=1`):** For stores with 500 to 50,000+ SKUs, dumping everything into one multi-megabyte file causes crawler timeouts. Sharding into 500-product pages with disk caching keeps responses under 20 ms.

  - **Structured Machine Catalog (`/apps/llms-txt/catalog.json` & `agents.md`):** Explicit prices, currencies, SKUs, variant availability (`InStock` / `OutOfStock`), and collection-specific feeds (`/apps/llms-txt/collections/{handle}.md`).

  - **Verified Brand Buying Q&As:** Concrete answers to shopper questions (delivery times, warranty, sizing, B2B discounts) exposed in both Markdown feeds and `Schema.org FAQPage` JSON-LD.

  - **Explicit Bot Access Policy in `robots.txt.liquid`:** Allowing search/shopping agents like `OAI-SearchBot` and `PerplexityBot` while optionally blocking non-commercial scrapers like `Bytespider` or `CCBot`.

## Step-by-Step: Adding `/llms.txt` to Shopify Without Editing Theme Code

### Step 1: Audit Your Current Storefront

Before making changes, run your store domain through the free [FlexExt AI Readiness Checker](https://aichecker.flexext.dev/). It inspects your live Shopify storefront across 6 technical pillars — robots.txt bot rules, `/llms.txt` discovery, Schema.org Product/Offer markup, and agent headers — in under 10 seconds.

### Step 2: Install FlexExt AI SEO & llms.txt from the Shopify App Store

Open the official listing at [apps.shopify.com/flexext-ai-seo-llms-txt](https://apps.shopify.com/flexext-ai-seo-llms-txt) and click **Install**. The app uses Shopify Managed Installation and immediately syncs your active products, collections, and store policies via Shopify's GraphQL Admin API (Free Forever for up to 50 SKUs).

### Step 3: Enable the Theme App Embed (1 Click)

In your Shopify Admin, go to **Online Store → Themes → Customize → App embeds** and toggle on **FlexExt AI SEO & llms.txt**. This adds the standard `- ` discovery tag and clean Organization, WebSite, and Product JSON-LD without touching a single line of Liquid in your theme.

### Step 4: Add Your Brand Buying Q&As & Run the Product Fix Audit

Inside the embedded app dashboard:

  Open **Feed & Brand FAQs** to enter 5–10 factual Q&As about shipping windows, returns, materials, and support.

  - Open **Product Fix Audit** to spot products missing descriptions, image alt text, or variant SKUs — each row links straight to the product editor in Shopify Admin.

  - Open **AI Shopping Simulator** to test real buyer prompts (e.g., *"best waterproof jacket under $120"*) against your live synced catalog.

### Step 5: Verify Your Live Endpoints

Open `https://yourstore.com/apps/llms-txt` in a new tab to confirm your live Markdown index loads cleanly, then re-run your store in the [AI Readiness Checker](https://aichecker.flexext.dev/) to verify your updated score.

## Multi-Platform Stores: Running Shopify Alongside OpenCart, WordPress, Joomla, or Craft CMS?

If your brand operates regional sites across multiple CMS platforms, FlexExt maintains native AI SEO & `/llms.txt` extensions for every major stack: [Shopify Apps](/en-gb/catalog/shopify-apps), [OpenCart 4 & 3](/en-gb/catalog/opencart-extensions), [WordPress & WooCommerce](/en-gb/catalog/wordpress-extensions), [Joomla 4–6](/en-gb/catalog/joomla-extensions), and [Craft CMS 4 & 5](/en-gb/catalog/craft-extensions).

---

## Recommended CMS & E-Commerce Extensions

- **FlexExt AI SEO & Agent Readiness Pro (Joomla):** [https://flexext.dev/en-gb/product/flexext-ai-seo-agent-readiness-joomla](https://flexext.dev/en-gb/product/flexext-ai-seo-agent-readiness-joomla)
- **WP AI SEO & Agent Readiness Pro (WordPress):** [https://flexext.dev/en-gb/product/wp-ai-seo-agent-readiness-pro](https://flexext.dev/en-gb/product/wp-ai-seo-agent-readiness-pro)
- **Complete SEO Intelligence Suite (OpenCart):** [https://flexext.dev/en-gb/product/complete-seo-intelligence-suite-for-opencart](https://flexext.dev/en-gb/product/complete-seo-intelligence-suite-for-opencart)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/how-to-add-llms-txt-to-shopify-guide](https://flexext.dev/en-gb/blog/how-to-add-llms-txt-to-shopify-guide)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

