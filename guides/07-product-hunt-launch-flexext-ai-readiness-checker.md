# We Launched FlexExt AI Readiness Checker on Product Hunt: Free /llms.txt, MCP & AI Search Audit in 10 Seconds

> Test any website or online store for ChatGPT Search, Perplexity, Claude, Google AI Overviews, /llms.txt, Markdown negotiation, Schema.org Product/Offer JSON-LD, and MCP/A2A agent readiness in 10 seconds - free, no login required.

We just launched **FlexExt AI Readiness Checker** (`aichecker.flexext.dev`) on **Product Hunt** today!

If you run an online store or CMS website (OpenCart 4/3, WordPress/WooCommerce, Joomla 4/5/6, Craft CMS 4/5, Shopify, or custom stack), you can paste any URL and get a full **0-100 (Grade A+ to F) AI search and autonomous agent readiness audit in ~10 seconds** - completely free, with zero sign-up required.

- **Product Hunt Launch Page (drop your score & feedback!):** https://www.producthunt.com/products/flexext-ai-readiness-checker
- **Run a Free Live Scan Now:** https://aichecker.flexext.dev/

## Why We Built It

After auditing dozens of real e-commerce stores, we kept seeing the exact same silent blockers that PageSpeed Insights and classic SEO crawlers never warn you about:

1. **Blocked AI Search Bots:** `robots.txt` or security rules silently blocking `OAI-SearchBot`, `PerplexityBot`, or `Claude-SearchBot` (or Apache `<FilesMatch>` returning HTTP 403 on `/ai.txt` and IndexNow verification keys).
2. **Broken or Missing `/llms.txt` & `/llms-full.txt`:** Missing H1 structure, invalid Markdown grammar, or stale product catalogs that AI answer engines skip.
3. **No-JS Readability & Markdown Negotiation:** Heavy JS themes hiding product copy from lightweight AI fetchers, or missing `Accept: text/markdown` clean responses.
4. **Incomplete Schema.org Product/Offer JSON-LD:** Missing `priceValidUntil`, `availability`, `brand`, or duplicate `Product` blocks causing Google Merchant and AI Shopping warnings.
5. **Missing Agent Discovery Manifests:** No `/.well-known/agent-card.json`, `/.well-known/mcp/server-card.json`, `/.well-known/search`, or `/auth.md`.

## What the 10-Second Audit Checks (6 Pillars)

1. **AI Discovery & Crawler Policies:** `/llms.txt`, `/llms-full.txt`, `/ai.txt`, `robots.txt`, and `Content-Signal` headers.
2. **No-JS HTML Readability:** How much real product/page text is visible without executing JavaScript.
3. **Markdown Content Negotiation:** Whether your server responds cleanly to `Accept: text/markdown` and exposes `/.well-known/search`.
4. **Structured Data (Schema.org JSON-LD):** `Product`, `Offer`, `AggregateRating`, `BreadcrumbList`, `FAQPage`, and `Organization` validation.
5. **Agentic Commerce & Protocol Manifests:** MCP Server Card, A2A Agent Card, OpenAPI, and WebMCP discovery endpoints.
6. **Security & Transport Hygiene:** HTTPS, HSTS, `X-Content-Type-Options`, and clean UTF-8 MIME headers.

The scanner also auto-detects your CMS and generates **downloadable starter `/llms.txt` and MCP manifest files** right from the report.

## Launch-Day Community Bonus

If your audit flags gaps on OpenCart 4/3, WordPress/WooCommerce, Joomla 4/5/6, or Craft CMS 4/5 and you want 1-click automated fixes, use code **`PH20`** at https://flexext.dev/ for **20% off** all FlexExt AI SEO & e-commerce plugins through December 31.

We would genuinely love your feedback today: **run your domain through https://aichecker.flexext.dev/ and drop your score in the Product Hunt comments** (https://www.producthunt.com/products/flexext-ai-readiness-checker) - tell us which check surprised you most!
