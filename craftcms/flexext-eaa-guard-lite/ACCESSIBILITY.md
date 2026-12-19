# Accessibility Statement — FlexExt EAA & WCAG Guard Lite

**Package:** `flexext/flexext-eaa-guard-lite`
**Version Covered:** `1.0.1`
**Craft CMS Compatibility:** Craft CMS 4.5+ and Craft CMS 5.0+
**Last Reviewed:** December 19, 2026

## Standards Targeted

This plugin is developed with the goal of conforming to:

- **WCAG 2.2 Level AA** for all Control Panel views and any frontend output rendered by the plugin.
- **ATAG 2.0 Part A** (Authoring Tool Accessibility Guidelines) for Control Panel authoring and configuration screens, building on Craft CMS's native Control Panel UI components and form macros (`_includes/forms.twig`).

## Scope & Screens Covered

### Control Panel Screens
- Plugin Settings (`src/templates/settings.twig`) — native Craft CP fields for organization details, accessibility contact email/URL, and `/accessibility-statement` route configuration.
- WCAG Entry Audit Dashboard (`src/templates/dashboard.twig`) — on-demand entry HTML scanner table listing missing `alt` attributes, empty links, and skipped heading levels (`H1`–`H6`) with direct entry edit links.

### Frontend / Storefront Output
Publishes a semantic HTML `/accessibility-statement` page (no third-party JavaScript overlay widgets) structured with proper landmarks, heading hierarchy, and WCAG 2.2 AA contrast in both light and dark color schemes.

## How Accessibility Was Checked

- Built with Craft CMS native Control Panel components, form labels, and field instructions wherever possible to inherit Craft's accessible UI patterns.
- Reviewed via static HTML/ARIA inspection and WCAG 2.2 AA color contrast checks in both light and dark themes.
- Verified keyboard-only navigation (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`) across settings and dashboard controls.
- Verified with browser zoom up to 200% and reduced-motion preferences where animations or transitions are used.

## Known Limitations & Honest Status

- The built-in HTML scanner catches deterministic markup defects (missing `alt`, empty links, skipped heading levels) and cannot replace manual keyboard and screen reader testing.
- Control Panel screens have been checked via static markup/contrast inspection and keyboard navigation, but have not yet been formally audited by a third-party screen reader specialist (NVDA, JAWS, VoiceOver).

## Reporting Accessibility Issues

If you encounter any screen, control, keyboard trap, contrast issue, or assistive-technology barrier while using this plugin in the Craft Control Panel or on the frontend, please let us know:

- **GitHub Issues:** https://github.com/flexext-dev/flexext-eaa-guard-lite/issues
- **Email:** contact@flexext.dev
- **Support Portal:** https://flexext.dev/support

Please include your Craft CMS version, plugin version, browser/assistive technology used, and the screen or action affected. We aim to acknowledge accessibility reports within 2 business days and prioritize fixes in upcoming patch releases.
