# Changelog

All notable changes to the **luxima-blog** (Hono Blog API & Sanctuary Portal) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-12-02

### Added & Published
- **AWEDZ Couple Experience, Per-Event Invitations & LUXIMA Pay Async UX Announcement**:
  - Published `docs/PUBLIC_ANNOUNCEMENT_AWEDZ_WEDDING_EVENTS_AND_PAY_UX_2026.md` covering couple-focused onboarding on `awedz.id`, flexible per-ceremony guest invitations (Akad Nikah only, Siraman & Reception, Nikah & Reception, or All Events), dedicated event detail workspace, venue vendor autosuggest + interactive map markers, reliable form-to-database validation, and responsive payment/subscription feedback on `pay.luxima.id`.

## [1.3.0] - 2026-11-29

### Added & Synchronized
- **Platform Reliability & Geospatial UX Public Announcement + Astro Dependency Sync**:
  - Published `docs/PUBLIC_ANNOUNCEMENT_LUXIMA_PLATFORM_RELIABILITY_2026.md` detailing non-technical user benefits from the November 2026 v2.5.0 reliability rollout (clearer feedback on form actions, smooth confirmation dialogs without disruptive browser popups, draggable vendor/venue map pins, unified invitation project links, and seamless real-time notifications).
  - Updated dependencies across `package.json` and `bun.lock`.

## [1.2.0] - 2026-11-16

### Added & Synchronized
- **Ecosystem Cross-Domain Integration**:
  - Synchronized publication routing for multi-tenant articles across `blog.luxima.id` and `blog.awedz.id`.
  - Added support for AWEDZ Client Readiness Portal publication announcements and system status links to `status.luxima.id`.

---

## [1.1.0] - 2026-10-20

### Added
- **Sanctuary Content Architecture**:
  - Implemented luxury sanctuary editorial architecture with high-fidelity visual cards and category assets.
  - Added dynamic editorial spotlight section with curated featured articles and trending topics.
  - Supported dynamic multi-domain XML sitemap generation.
- **Security & RSS Feeds**:
  - Hardened RSS feed rendering and sanitized user search queries against XSS injections.

### Changed
- **Module Resolution & Build Engine**:
  - Updated module resolution to `.js` extensions, enabled DOM library in `tsconfig.json`, and optimized Bun runtime build scripts.
  - Refactored editorial board section in the About page.

---

## [1.0.0] - 2026-09-05

### Added
- **Initial Production Release**:
  - Production-ready hybrid Blog platform built with Astro 7, Hono web framework, Bun runtime, and Supabase PostgreSQL.
  - Responsive luxury wedding blog layout with GSAP micro-animations, RSS feeds, and category taxonomy.
