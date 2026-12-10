# We Queried Google's New Search Console Generative AI API (scope: generativeAi) on Two Live Stores - Here Is What We Found

> Hands-on benchmark of Google's Dec 2026 Search Console Generative AI API (scope=generativeAi) & Platform Properties: real AI Overviews vs organic CTR, duplicate URL traps, and native OpenCart tracking.

On **December 9, 2026**, Google officially opened programmatic API access to **Generative AI performance data** (AI Overviews and AI Mode in Search & Discover) and **Platform Properties** (`sc-creator-profile:` for YouTube, X, Instagram, and TikTok) inside the Google Search Console API.

For the first time, developers and e-commerce store owners do not have to guess how much traffic Google AI Overviews and AI Mode actually drive - or which landing pages appear in AI citations with zero clicks.

## What Changed in the Search Analytics API (`scope: "generativeAi"`)

The Search Analytics endpoint (`POST https://searchconsole.googleapis.com/webmasters/v3/sites/{siteUrl}/searchAnalytics/query`) now accepts an optional `scope` parameter:

- `"scope": "overall"` - default behavior combining traditional blue links and AI features.
- `"scope": "generativeAi"` - isolates clicks, impressions, and CTR strictly from **AI Overviews**, **AI Mode**, and Discover generative AI experiences (historical data available from May 18, 2026).

```json
{
  "startDate": "2026-09-10",
  "endDate": "2026-12-09",
  "type": "web",
  "scope": "generativeAi",
  "dimensions": ["page"],
  "rowLimit": 50
}
```

**Important API quirk to handle in code:** Google intentionally omits `query`-level breakdowns and `position` metrics when `scope` is set to `generativeAi`. Stick to `page`, `country`, `device`, and `date` across `web` and `discover` search types.

## Real Storefront Benchmark: 90 Days of Live Data

Within 24 hours of Google's release, we queried the new endpoint across `flexext.dev` and `flexext.store`. Three concrete findings stood out immediately:

1. **AI Overviews & AI Mode CTR beat overall search by 2.4x to 13x:** On `flexext.dev`, generative AI made up only 2% of impressions, yet generated **26.3% of all organic clicks** at an **8.62% CTR** (vs 0.65% overall). On `flexext.store`, the pricing page hit a **20% CTR** inside AI results.
2. **Duplicate URLs quietly split AI citations:** Pulling `dimensions: ["page"]` under `scope: "generativeAi"` immediately caught legacy duplicate blog paths (`/all-blogs/slug?route=cms/blog.info&page=2`) getting separate AI clicks from the canonical `/blog/slug` URL. Single-hop `HTTP 301` redirects consolidated those citations right away.
3. **Pages with concrete pricing, comparisons, and live demos win AI clicks:** Generic category and homepage meta snippets received AI impressions with 0% CTR, while pages displaying transparent pricing and comparisons converted impressions into clicks.

## Tracking Platform Properties (`sc-creator-profile:`)

`GET https://searchconsole.googleapis.com/webmasters/v3/sites` now also returns verified creator **Platform Properties** with a `platformProperty` object (platform name + handle for YouTube, X, Instagram, TikTok). Passing that `sc-creator-profile:` URI into `searchAnalytics/query` lets you track product walkthrough videos alongside your storefront in one dashboard.

## Native Support in OpenCart 4 & 3

We shipped live `scope: "generativeAi"` and Platform Properties support directly into **[Complete SEO, AI Search & Agent Readiness Suite for OpenCart 4 & 3](https://flexext.dev/en-gb/product/complete-seo-intelligence-suite-for-opencart)** (`v3.17.0` OC4 / `v3.17.2` OC3) - plus you can benchmark any website's 6-pillar AI Readiness free at **[aichecker.flexext.dev](https://aichecker.flexext.dev/)**.
