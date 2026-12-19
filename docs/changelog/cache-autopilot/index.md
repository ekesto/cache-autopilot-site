---
layout: default
title: Cache Autopilot Changelog
---

## Cache Autopilot Changelog

> Note: Free and PRO packages share the same version number. Some releases may only affect PRO features, but version alignment keeps package compatibility, support, and upgrade paths consistent.

### 1.7.1

*Release Date 19th December 2026*

* Fix: Resolved an issue introduced in 1.7.0 where a cache purge during the plugin update process could trigger a PHP fatal error.

### 1.7.0

*Release Date 19th December 2026*

* New: Additional Warmup URLs — Include pages outside your XML sitemaps in full cache warmups.
* New: Developer filter [`ekesto_cw_full_warmup_additional_urls`](https://wpcacheautopilot.com/docs/developer-reference/#filter-ekesto_cw_full_warmup_additional_urls) for dynamically adding URLs to full warmups.
* Enhancement: Fluent Forms — Eligible standalone form pages are now automatically included in full cache warmups, even when absent from your XML sitemaps.
* Enhancement: Additional URLs and URL Exclusions are now grouped together under Warmup URLs.
* Enhancement: WordPress.org Plugin Check compatibility, resolving all reported errors and warnings.

### 1.6.4

*Release Date 18th December 2026*

* Enhancement: Cache Warmup admin bar actions now run without reloading the current page, preserving unsaved edits and providing inline status feedback.
* Fix: Cache Warmup – Prevented redundant full warmup runs when multiple cache purges occur during preparation and can be covered by the same run.

### 1.6.3

*Release Date 9th December 2026*

* Fix: Prevented unintended homepage warmups when updating post types with query-based singular permalinks.
* Enhancement: Updated screenshots.
* [PRO] Fix: WPML – Updating translated content now correctly refreshes the corresponding language version of configured target pages.

### 1.6.2

*Release Date 3rd December 2026*

* Enhancement: Button added to stop the current cache warmup from Recent runs.
* Enhancement: Made settings UI wording clearer.
* Fix: FlyingPress – After you use Purge Everything, Cache Autopilot now correctly preloads your pages in the background.
* Fix: Cache Enabler – Background preload now starts only after the site cache has been cleared, preventing premature and duplicate invalidation signals.
* Fix: Breeze – REST and manual cache purges now correctly trigger background preload after the affected cache entries have been cleared.
* Fix: WordPress Multisite – Full cache warmup is now correctly scheduled for each affected site when multiple sites are purged in the same request.
* Compatibility: Tested with WordPress 7.2 RC4.
* [PRO] Security: Updated the PRO licensing SDK to Freemius 2.13.5, which tightens opt-in permissions and improves how account messages are displayed.

### 1.6.1

*Release Date 30th November 2026*

* Performance: Eliminate unnecessary database writes during routine plugin initialisation, preserving upgrade and recovery safeguards.
* Enhancement: Optimized release workflow and repository.
* Enhancement: Support Debug Log export UX improved, and verbose logging noise reduced.
* Fix: Correcting a sitemap URL now clears the Warmup warning after one save.

### 1.6.0

*Release Date 29th November 2026*

* New: [Fluent Forms integration (Free and PRO)](https://wpcacheautopilot.com/docs/supported-integrations/#fluent-forms), including embedded forms and standalone pretty URLs, with automatic handling of URL changes and access restrictions.
* New: Form changes now refresh pages using the affected form through synced patterns, including nested synced patterns.
* New: Developer filter [`ekesto_ci_custom_triggers`](https://wpcacheautopilot.com/docs/developer-reference/#filter-ekesto_ci_custom_triggers) to trigger cache refreshes from custom WordPress actions, with support for post IDs, post types, standalone URLs, global refreshes and custom Warmup Log labels.
* Improvement: More reliable detection of form references in supported Page Builder content across all supported form plugins.
* Fix: Deleting a Contact Form 7 form now correctly refreshes pages referencing its hash-based identifiers.
* Fix: Full cache warmups can resume after an interruption during preparation and retain queued pages.
* Fix: Changing the URL slug of a published custom post now clears the old URL on cache plugins that support individual URL purges and preloads the new URL without waiting for a sitemap update.

### 1.5.13

*Release Date 23rd November 2026*

* Compatibility: Cache Autopilot now requires WordPress 6.6 or newer.
* Compatibility: Tested with WordPress 7.2 (RC2), including full Free and PRO regression testing.
* Compatibility: Updated the WordPress libraries used by Cache Invalidator and Cache Warmup and fixed the display of error icons on both settings screens.
* Compatibility: WP Rocket – Improved compatibility with version 3.24.2 for manual URL purges, content updates, and language-specific cache clears.
* Fix: Editorial Notes and reactions no longer trigger unnecessary frontend cache purges.
* Fix: Synced-pattern references containing JSON whitespace are now detected correctly.
* Fix: Synced-pattern changes now refresh affected archive URLs, even when no individual pages are resolved.
* Enhancement: Synced-pattern resolution now detects database query failures and applies the configured fallback instead of proceeding with incomplete results.
* Enhancement: WordPress.org Plugin Check compatibility, resolving all reported errors and warnings.
* [PRO] Fix: ACF relationship changes now correctly refresh affected WordPress Pages, including during background processing.

### 1.5.12

*Release Date: 20th November 2026*

- Enhancement: LiteSpeed Cache – Full purges triggered via WP-CLI (`wp litespeed-purge all`) now automatically start background warmup.

### 1.5.11

*Release Date: 17th November 2026*

* Fix: LiteSpeed Cache – Fixed a race that could skip background preloading after LiteSpeed Cache full purges triggered by WordPress automatic updates running via WP-CLI cron.

### 1.5.10

*Release Date: 16th November 2026*

* Fix: Rapid, consecutive and nested content updates now reliably refresh affected pages and date archives.
* Fix: Background invalidation jobs no longer lose pending refreshes when multiple changes overlap.
* Fix: Full cache purges no longer suppress subsequent content changes.
* Fix: Prevent unnecessary sitewide cache refreshes when editing WooCommerce Cart or Checkout templates.
* Enhancement: Reduced unnecessary sitemap rebuilds caused by routine WordPress and plugin activity, while preserving updates when relevant content changes.
* Enhancement: Shortened delays between full warmup batches.
* Enhancement: Settings UI cleanup and enhanced cron notifications with a link to the docs.
* Enhancement: Refined async invalidation handling for externally managed WordPress cron.
* [PRO] Fix: WPML secondary-language edits no longer unnecessarily refresh the original language.
* [PRO] Enhancement: More precise multilingual synced-pattern refreshes.

### 1.5.9

*Release Date: 13th November 2026*

* Fix: Improved LiteSpeed Cache reliability during plugin updates, ensuring full cache purges complete before background preloading begins.

### 1.5.8

*Release Date: 12th November 2026*

* Enhancement: The page selection modal now stays open when the modal overlay is clicked, preventing accidental loss of changes.
- Enhancement: Added a one-time admin notice linking to recommended settings for the active cache plugin, plus a permanent "Cache plugin setup" link in both Cache Invalidator and Cache Warmup.
* Security: Validate destination URLs and redirects for sitemap downloads and cache warmup requests.
* Fix: Prevent unnecessary cache refreshes when pending comments or WooCommerce reviews are added or edited. Approved comments and changes to public visibility continue to refresh affected pages.
* Fix: Refresh affected pages after permanent comment deletion, once WordPress has updated comment counts and threaded replies.

### 1.5.7

*Release Date: 9th November 2026*

* Enhancement: Find target pages with Shift+F, filter your selection, and clear it in one click.
* Enhancement: The page selection modal now stays open when pressing Esc, preventing accidental loss of changes.
* Fix: Skip WooCommerce Cart, Checkout, and My Account pages during warmup.
* [PRO] Enhancement: Elementor 4.4 compatibility — tested with the stable release, including Atomic Components, Carousels, Loop Templates, and MCP workflows.
* [PRO] Fix: More reliable targeted cache refresh for Elementor publications, restored revisions, popup settings, and Theme Builder assignments.
* [PRO] Fix: Explicit Elementor cache clearing now purges the page cache before background preload begins.

### 1.5.6

*Release Date: 8th November 2026*

* Fix: Improved warmup request compatibility for more reliable cache preloading across browsers and caching environments.

### 1.5.5

*Release Date: 2nd October 2026*

* Fix: Improved LiteSpeed cache warmup so preloaded pages are more reliably available as cache hits for visitors.

### 1.5.4

*Release Date: 1st October 2026*

* Enhancement: Optimized warmup log trigger labels.
* Enhancement: Shortened the WP-Cron notice, improved spacing and added a link to the documentation.
* Fix: Manual URL Exclusions are now reliably enforced across targeted and queued warmup requests.
* Fix: Improved LiteSpeed Cache purge reliability for scheduled and asynchronous cache refreshes, ensuring purges complete before background preload begins.
* Fix: Full warmups now start immediately when replacing a targeted warmup in the same request, avoiding unnecessary WP-Cron fallback.
* Fix: Pending targeted URLs are now preserved when a full warmup replaces a targeted warmup, while continuing to respect Manual URL Exclusions.
* [PRO] Fix: Multilingual fanout settings are now consistently respected across content, post-type and timed invalidation.

### 1.5.3

*Release Date: 21th September 2026*

* Enhancement: Follow URL progress in the Warmup log as a run unfolds. Expanded details stay open and update as URLs are warmed.
* Enhancement: Added selectable Year, Month, and Day levels for native Post date archives to reduce unnecessary warmup requests.
* Enhancement: Reduced the WordPress.org readme size by keeping only the latest release notes and linking to the full changelog.
* [PRO] Fix: Generally increased the time input field width of *Timed Invalidation* due to Firefox's native clock icon that was introduced in a recent version.

### 1.5.2

*Release Date: 17th September 2026*

* Enhancement: Removed the 5,000-URL limit from sitemap-based full warmups, allowing large sitemaps to be processed completely.
* Performance: Reduced sitemap membership storage and significantly improved sitemap and warmup priority processing on large sites.

### 1.5.1

*Release Date: 14th September 2026*

* [PRO] Fix: Corrected changelog and banner presentation in native “View details” for Freemius and Git Updater distributions.

### 1.5.0

*Release Date: 14th September 2026*

* New: Added targeted refresh and full warmup support for native Post date archives.
* New: Added configurable pagination support for post type, taxonomy, and date archives, including multilingual archive URLs in PRO.
* [PRO] Enhancement: Improved the native “View details” information for Freemius and Git Updater, including descriptions, changelogs, and banners.
* [PRO] Maintenance: Updated the Freemius SDK to 2.13.4.

### 1.4.0
*Release Date 10th September 2026*

* New: Added cache adapters for SpeedyCache, WP Optimize, and SiteGround Speed Optimizer.
* New: Added WP Fastest Cache adapter support, ready to activate with their upcoming URL-purge release.
* [PRO] Fix: Ensured pages refresh when an assigned Elementor Theme Builder template is moved to Trash or permanently deleted.

### 1.3.0
*Release Date 8th September 2026*

* Enhancement: Admin notices optimized.
* [PRO] Enhancement: Non-Administrator users with plugin access now see the *Cache Invalidator* and *Cache Warmup* menu items under `Settings` instead of as top-level admin menu items.
* [PRO] New: Added Elementor 4.3 support for Atomic Default Styles and Global Classes.
* [PRO] Enhancement: Added targeted refresh support for alternate Loop Grid templates and improved Theme Builder Display Condition changes.
* [PRO] Fix: Prevented first-time Theme Builder assignments and unrelated Elementor saves from triggering unnecessary full-site refreshes.

### 1.2.1
*Release Date 3rd September 2026*

* Enhancement: Settings UI improvements.

### 1.2.0
*Release Date 2nd September 2026*

* **New: WooCommerce support is now included in Free.** Product changes refresh affected product, Shop, category, and tag pages — targeted by default, with optional all-product refresh for dynamic product-page content. [Learn more about WooCommerce support](https://wpcacheautopilot.com/docs/supported-integrations/#woocommerce).

* **New: Additional Singular Post Types is now included in Free.** Refresh all singular pages of selected post types when broader coverage is needed. [Learn more](https://wpcacheautopilot.com/docs/cache-invalidator/#additional-singular-post-types).

### 1.1.14
*Release Date 1st September 2026*

* Fix: Parent category pages now refresh after category edits and updates to content in child categories.
* Fix: Category and tag pages now warm up after URL changes without waiting for sitemap updates.

### 1.1.13
*Release Date 31st August 2026*

* [PRO] Enhancement: Made warmup logs easier to scan with clear labels for Elementor components, templates, and global widgets.
* Enhancement: Optimized sitemap notifications.

### 1.1.12
*Release Date 28th August 2026*

* [PRO] Fix: Prevented unnecessary full cache refreshes when unpublished Elementor pages is published with newly created components.
* Fix: Prevented invalid duration values from appearing in warmup run logs.

### 1.1.11
*Release Date 26th August 2026*

* [PRO] Fix: Prevented delegated-access admin menu conflicts and kept both Cache Autopilot menus neatly together.
* Enhancement: Improved the plugin readme for clarity and feature discovery.

### 1.1.10
*Release Date 22nd August 2026*

* Enhancement: Polished the settings experience with clearer user search feedback and priority controls that follow the selected WordPress admin color scheme.
* Fix: Made warmup transport diagnostics clearer and more accurate about browser-profile requests and standard fallbacks.
* [PRO] Fix: Prevented Elementor autosaves from triggering premature cache refreshes.

### 1.1.9
*Release Date 14th August 2026*

* [PRO] Enhancement: Preserved the active WPML language after multilingual form changes.
* Enhancement: Updated WordPress compatibility to 7.1.
* Fix: Ensured shared block theme changes refresh all affected pages when template usage cannot be resolved completely.

### 1.1.8
*Release Date 13th August 2026*

* Enhancement: Warmup diagnostics are now cleaner, easier to understand, and more precise about browser-profile performance and fallbacks.
* [PRO] Enhancement: Priority pages and Home now start multilingual full refreshes in the right order across configured languages.
* Enhancement: Improved settings navigation and made priority-page choices easier to refresh reliably.

### 1.1.7
*Release Date 12th August 2026*

* Enhancement: Improved targeted Brotli cache warming compatibility by routing browser-profile requests through the WordPress HTTP API.
* Enhancement: Full cache refreshes now begin rebuilding pages promptly after manual actions and automated updates.

### 1.1.6
*Release Date 29th July 2026*

* Improvement: Added a dedicated, lightweight kick for new warmup runs on sites using server cron, without triggering unrelated WordPress cron tasks.

### 1.1.5
*Release Date 28th July 2026*

* Fix: Prevented overlapping warmup runs from becoming stuck while preparing after concurrent plugin or theme updates.

### 1.1.4
*Release Date 27th July 2026*

* Fix: Improved targeted warmup coordination for late-arriving URLs and concurrent multilingual invalidations.
* [PRO] Fix: Resolved WPML post type archive URLs in their target-language context.
* [PRO] Fix: Made targeted run labels distinguish distinct content changes from related multilingual emissions.
* Enhancement: Improved warmup log clarity and status presentation.

### 1.1.3
*Release Date 7th July 2026*

* Enhancement: Release workflow optimizations.

### 1.1.2
*Release Date 6th July 2026*

* Security: Hardened trusted cache-clear handling and plugin access checks.
* Fix: Improved support-log protection, cron loopbacks, and internal storage prefixes.
* Fix: Resolved remaining Plugin Check naming warnings for legacy plugin constants.

### 1.1.1
*Release Date 25th June 2026*

* Fix: Preserved settings when deleting Free or PRO while the other edition remains installed.

### 1.1.0
*Release Date 23nd June 2026*

* Fix: Improved WordPress.org compatibility for plugin prefixes, admin notices, diagnostics data, and cache purge permissions.

### 1.0.2
*Release Date 19th June 2026*

* [PRO] Fix: Improved Plugin Check compatibility for PRO integrations.

### 1.0.1
*Release Date 19th June 2026*

* Enhancement: Admin notification optimized for first installs.

### 1.0.0
*Release Date 18th June 2026*

* Initial public release of Cache Autopilot after extended production use on real WordPress sites, including large installations with more than 1,200 pages.
* Added Free/PRO-ready internal structure while keeping the free plugin fully functional on its own.
* Preserved historical changelogs for the former two separate plugins [Cache Invalidator](https://ekesto.github.io/cache-autopilot-site/docs/changelog/cache-invalidator/) and [Cache Warmup](https://ekesto.github.io/cache-autopilot-site/docs/changelog/cache-warmup/).
