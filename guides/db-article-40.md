# Joomla 6, 5 & 4 Event Tickets, Numbered Auditorium Seating, PDF Pass & Mobile QR Gate Scanner Guide

> Discover the complete PSR-4 MVC architecture diagram and walkthrough of Joomla 6, 5 & 4 Event Tickets with interactive numbered seating, general admis

Joomla 6 and Joomla 5 bring a fast, modern PSR-4 service-container architecture—yet many event ticketing extensions still rely on legacy Joomla 3 compatibility layers, jQuery UI datepickers, and external PDF libraries. Here is the complete architecture diagram and feature walkthrough of **FlexExt Event Tickets** for Joomla 6, 5 & 4 (available in both [**Free Open-Source RSVP Edition**](/en-gb/product/joomla-event-tickets-qr-scanner-free) and [**PRO Multi-Event Studio**](/en-gb/product/joomla-event-tickets-qr-scanner-pro), verified **0/0/0** in the official JED Checker).

## End-to-End Architecture & 4-Stage Ticketing Workflow Diagram

System Architecture Flow (Native PSR-4 MVC & SEF RouterView)STAGE 1Admin Event Studio• Calendar & 12 Currencies• Logo + Hall Floorplan (5 MB)• VIP / Standard Seat Zones• Coupons & Gate PINs- STAGE 2Storefront Seat Picker• Expand Hall Floorplan• Pick Seat Row A, Seat 4• Apply Coupon (EARLY20)• Atomic DB Seat LockSTAGE 3Pure-PHP 1/3 A4 PDF• 210x99mm DL + 3-per-A4• /ImLogo0 + SEAT: A-4• FLXTKT1:CODE:HMAC• Auto Email PDF + .icsSTAGE 4Mobile Gate Scanner• Clean /qr-ticket-scanner• Main (2026) vs VIP (7788)• ADMITTED • SEAT A-4• Instant Replay Block

### Free Open-Source vs. PRO Studio Edition Feature Matrix

Capability[Free Edition ($0.00)](/en-gb/product/joomla-event-tickets-qr-scanner-free)[PRO Studio ($39.00 Promo)](/en-gb/product/joomla-event-tickets-qr-scanner-pro)**Events & Ticket Pools**Up to 2 general-admission RSVP eventsUnlimited paid & free events with multi-tier VIP / Early-Bird pools**Numbered Auditorium Seat Map**Not included (general admission only)Interactive multi-zone Row & Seat map (`SEAT: A-4`) + Hall Floorplan upload (5 MB)**1/3 A4 Portrait PDF & Email**Single 1/3 A4 PDF slip + `.ics` invite via email1/3 A4 PDF + embedded Organizer Brand Logo (`/ImLogo0`) + 3-per-A4 bulk order PDF + Mobile Wallet**Discounts & Gate Control**Single Entrance PIN + standalone `/qr-ticket-scanner`Promo Coupons, VAT Invoices, Box Office manual issuance & VIP FastTrack Gate PINs

## 1. Inside the 6-Tab Joomla 6 Administrator Box-Office Studio

**Tab 1 — Events Catalog & Capacity KPIs:** Track published events, sold passes, check-ins, and box-office revenue with 1-click event duplication and edit links.
- **Tab 2 — Event, Calendar, Graphics & Numbered Hall Builder:** Configure start/end dates via HTML5 pickers, pick from 12 currencies (`EUR` default), upload Organizer Logo (`/ImLogo0`), Hero Cover Banner, and expandable Hall Floorplan (PNG/JPG/WEBP up to 5 MB), and build multi-zone VIP & Standard rows with center aisles and technical holds.
- **Tab 3 — Issued Passes, Box Office & CSV Export:** Manually issue multi-seat or offline passes, download single 1/3 A4 PDFs, 3-per-A4 order PDFs, Mobile Wallet passes, toggle check-ins, and export UTF-8 BOM CSV rosters.
- **Tabs 4 & 5 — Promo Codes & Multi-Gate VIP PINs:** Manage discount coupons (`EARLY20`) and separate Gate A Main Entrance (`2026`) from Gate B VIP FastTrack (`7788`).
- **Tab 6 — Global PDF Settings & License Activation:** Control cut/fold guide lines, default PDF pass branding, and commercial domain license verification.

## 2. Native PSR-4 `RouterView` SEF Routing & Isolated Mobile Scanner (`/qr-ticket-scanner`)

The component registers a native Joomla `RouterView` and automatically provisions a clean hidden menu route at `/qr-ticket-scanner`. Opening that URL renders via `tmpl=component` as an isolated mobile gate terminal—stripping menus and modules—complete with 18–25 px fonts, 60 px touch buttons, live WebRTC camera scanning, Photo Scan fallback, and a single `← Back to Website` navigation button.

## 3. Branded 1/3 A4 Portrait PDF Passes & Automated Joomla Mailer Delivery

Using Joomla's native `MailerFactoryInterface`, every checkout immediately emails the attendee an HTML + plain-text confirmation with their 1/3 A4 portrait PDF pass (with embedded Organizer Logo and `SEAT: A-4` badge) and `.ics` calendar invite attached directly from memory.

## Watch the Full Live Playwright Walkthrough Video

## Test the Live Joomla 6 Demo or Download Now

- [**Live Joomla 6 Box Office & Auditorium Seat Picker Demo →**](https://j6-demo.flexext.dev/index.php/en/event-tickets-qr-scanner)
- [**Live Standalone Mobile QR Gate Scanner (PIN: 2026 / VIP: 7788) →**](https://j6-demo.flexext.dev/index.php/en/qr-ticket-scanner)
- [**Get FlexExt Event Tickets PRO ($39.00 Promo) →**](/en-gb/product/joomla-event-tickets-qr-scanner-pro)
- [**Download Free Open-Source RSVP Edition ($0.00) →**](/en-gb/product/joomla-event-tickets-qr-scanner-free)

---

## Recommended CMS & E-Commerce Extensions

- **Joomla Event Tickets & QR Gate Scanner Pro:** [https://flexext.dev/en-gb/product/joomla-event-tickets-qr-scanner-pro](https://flexext.dev/en-gb/product/joomla-event-tickets-qr-scanner-pro)
- **WordPress Event Tickets & QR Scanner Pro:** [https://flexext.dev/en-gb/product/wordpress-event-tickets-qr-scanner-pro](https://flexext.dev/en-gb/product/wordpress-event-tickets-qr-scanner-pro)
- **FlexExt Excel-Like Bulk Catalog Manager Pro (OpenCart):** [https://flexext.dev/en-gb/product/flexext-excel-like-bulk-manager-pro](https://flexext.dev/en-gb/product/flexext-excel-like-bulk-manager-pro)
- **Full Article on FlexExt.dev:** [https://flexext.dev/en-gb/blog/joomla-6-event-tickets-numbered-seating-1-3-a4-pdf-mobile-qr-gate-scanner](https://flexext.dev/en-gb/blog/joomla-6-event-tickets-numbered-seating-1-3-a4-pdf-mobile-qr-gate-scanner)
- **Free 25-Check AI SEO Scanner:** [https://aichecker.flexext.dev/](https://aichecker.flexext.dev/)

