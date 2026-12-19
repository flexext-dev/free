# Accessibility Statement — FlexExt AI SEO & llms.txt Lite

**Package:** `flexext/flexext-ai-seo-lite`
**Version Covered:** `1.0.1`
**Craft CMS Compatibility:** Craft CMS 4.5+ and Craft CMS 5.0+
**Last Reviewed:** December 19, 2026

## Standards Targeted

This plugin is developed with the goal of conforming to:

- **WCAG 2.2 Level AA** for all Control Panel views and any frontend output rendered by the plugin.
- **ATAG 2.0 Part A** (Authoring Tool Accessibility Guidelines) for Control Panel authoring and configuration screens, building on Craft CMS's native Control Panel UI components and form macros (`_includes/forms.twig`).

## Scope & Screens Covered

### Control Panel Screens
- Plugin Settings (`src/templates/settings.twig`) — native Craft CP form fields (`lightswitch`, `textField`, `textareaField`, `selectField`) for configuring `/llms.txt`, HTTP `Link` headers, and Organization/WebSite JSON-LD.
- AI SEO Dashboard & Live Preview (`src/templates/dashboard.twig`) — read-only preview of generated `/llms.txt` and Schema.org JSON-LD output with copy/preview actions.

### Frontend / Storefront Output
No visible frontend UI elements are injected. The plugin outputs only machine-readable responses (`/llms.txt`, HTTP `Link` discovery headers, and `<script type="application/ld+json">` blocks).

## How Accessibility Was Checked

- Built with Craft CMS native Control Panel components, form labels, and field instructions wherever possible to inherit Craft's accessible UI patterns.
- Reviewed via static HTML/ARIA inspection and WCAG 2.2 AA color contrast checks in both light and dark themes.
- Verified keyboard-only navigation (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`) across settings and dashboard controls.
- Verified with browser zoom up to 200% and reduced-motion preferences where animations or transitions are used.

## Known Limitations & Honest Status

- Automated static HTML/contrast checks and keyboard navigation tests have been performed in Chrome/Firefox, but the Control Panel screens have not yet undergone formal third-party screen reader testing (NVDA, JAWS, VoiceOver).
- Long generated `/llms.txt` previews in the dashboard `<pre>` block rely on horizontal scrolling on narrow viewports.

## Reporting Accessibility Issues

If you encounter any screen, control, keyboard trap, contrast issue, or assistive-technology barrier while using this plugin in the Craft Control Panel or on the frontend, please let us know:

- **GitHub Issues:** https://github.com/flexext-dev/flexext-ai-seo-lite/issues
- **Email:** contact@flexext.dev
- **Support Portal:** https://flexext.dev/support

Please include your Craft CMS version, plugin version, browser/assistive technology used, and the screen or action affected. We aim to acknowledge accessibility reports within 2 business days and prioritize fixes in upcoming patch releases.
