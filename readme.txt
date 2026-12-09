=== Debugger & Troubleshooter ===
Contributors: jhimross
Tags: debug, troubleshoot, php info, developer, compatibility
Requires at least: 5.0
Requires PHP: 7.4
Tested up to: 7.2
Stable tag: 1.6.2
License: GPL-2.0+
License URI: http://www.gnu.org/licenses/gpl-2.0.txt
Donate link: https://paypal.me/jhimross28

Debug and troubleshoot WordPress safely: simulate plugin and theme changes, log and group errors, and find what slows your pages down.

== Description ==

The "Debugger & Troubleshooter" plugin provides essential tools for WordPress site administrators to diagnose and resolve issues efficiently. It offers a dedicated section in the WordPress dashboard that displays comprehensive site health information and powerful debugging toggles.

**Key Features:**

* **Troubleshooting Mode:** Activate a unique, **session-based** "Troubleshooting Mode" for your current browser session. This means any changes you make are temporary and only visible to you. This mode allows you to:
    * **Simulate Plugin Deactivation:** Selectively "deactivate" plugins. The plugin's assets and code will be disabled for your session only.
    * **Simulate Theme Switching:** Preview any installed theme, while the public-facing site continues to use the active theme.
* **User Role Simulator:** View your site as any other user or role (e.g., Subscriber, Editor) to test permissions and content visibility. This is session-based and includes a safe "Exit" button in the Admin Bar.
* **Live Debugging:** Start logging PHP errors, warnings, notices and WordPress deprecation notices with a single click, without editing `wp-config.php`. Errors are logged without being displayed on the site.
* **Smart Log Viewer:** Repeated errors are grouped with a count, filterable by level (Fatal, Warning, Notice, Deprecated, Database) and by source, and searchable. Every entry shows which plugin or theme caused it, even when the error is thrown inside WordPress core (identified from the stack trace). Includes auto-refresh, download and clear.
* **Performance Profiler:** See why a page is slow. For your own requests only, it records load time, memory, a hook timeline, database query time per plugin, slow and duplicate queries, external HTTP requests and per-plugin load time. A live summary appears in the admin bar.
* **Comprehensive Site Information:** Get a quick, organized overview of your WordPress environment in collapsible cards. This includes detailed PHP, Database, and Server information, a full list of all themes and plugins with their status, and important WordPress constants.
* **Copy to Clipboard:** A one-click button allows you to copy all the site information, making it incredibly easy to share with support forums or developers.
* **SMTP / Mail Debugger:** Send a test email and see the exact error if delivery fails.
* **PHP Compatibility Checker:** Scan WordPress core, your active theme and active plugins for deprecated functions and syntax that may break when upgrading PHP. Results displayed in a responsive card layout with clear warnings and incompatibility counts.
* **Conflict Checker:** Systematically identify plugin conflicts through a binary search process. Narrow down suspect plugins by answering whether each group resolves the issue, all within a safe session-based mode.
* **Safe Debugging & Cache Bypassing:** All troubleshooting actions are session-based. The plugin automatically attempts to bypass caching when Troubleshooting Mode is active, ensuring your changes are reflected instantly.
* **User-Friendly Interface:** An intuitive dashboard interface makes it easy to access all features.
* **Admin Notices:** Clear notices alert you when Troubleshooting Mode is active.

This plugin is an invaluable tool for developers, site administrators, and anyone who needs to debug WordPress issues without risking site downtime or affecting user experience.

== Installation ==

1.  **Download** the plugin ZIP file.
2.  **Upload** the plugin to your WordPress site:
    * Navigate to **Plugins > Add New** in your WordPress dashboard.
    * Click the "Upload Plugin" button.
    * Choose the downloaded ZIP file and click "Install Now".
3.  **Activate** the plugin through the 'Plugins' menu in WordPress.
4.  Once activated, go to **Tools > Debugger & Troubleshooter** to access the plugin's features.

**Manual Installation (if needed):**

1.  **Extract** the `debugger-troubleshooter.zip` file.
2.  **Upload** the `debugger-troubleshooter` folder to the `/wp-content/plugins/` directory via FTP or your hosting's file manager.
3.  **Activate** the plugin through the 'Plugins' menu in WordPress.

== Usage ==

Once the plugin is installed and activated, navigate to **Tools > Debugger & Troubleshooter** in your WordPress dashboard.

### 1. Site Information

The top section provides a comprehensive overview of your WordPress environment, organized into collapsible cards that are closed by default. Click on any card title to expand it and view the details.

### 2. Troubleshooting Mode

This session-based feature allows you to simulate theme switches and plugin deactivations without affecting your live website for other visitors.

### 3. User Role Simulator

Safely view your site as another user or role (e.g., "Subscriber" or "Editor") without knowing their password. This is perfect for testing capabilities and content restrictions.

### 4. Live Debugging

Log errors without editing `wp-config.php`.

* **Enable Live Debug:** Click this button to start logging PHP errors, warnings, notices and WordPress deprecation notices to `wp-content/debug.log` (or your custom `WP_DEBUG_LOG` path). Errors are never shown to visitors.
* **Smart Log Viewer:** Errors are grouped, colour-coded by level and attributed to the plugin or theme responsible. Click an entry to see the full message and stack trace. Use the level buttons, source dropdown and search box to narrow things down, or switch to the Raw view to see the log as-is. Turn on Auto-refresh to watch new errors arrive.
* **Download / Clear Log:** Save a copy of the full log, or clear it with a click.

### 5. SMTP / Mail Debugger

Send a test email to check your site's mail configuration. If sending fails, the exact error is shown.

### 6. Conflict Checker

If you are experiencing an issue on your site, use the Conflict Checker to identify the culprit plugin. The plugin systematically deactivates groups of plugins using your session-based Troubleshooting Mode, asking whether the issue persists after each step. Once the culprit is found, you can deactivate it with one click.

### 7. PHP Compatibility Checker

Check whether WordPress core, your active theme and your active plugins are ready for a newer PHP version. Select a target version and click "Run Compatibility Check" to get a report for each item, with clear warnings and incompatibility counts.

### 8. Performance Profiler

Open the **Performance** tab and click **Enable Profiler**. For the next 24 hours, every request you make (front end, admin, AJAX and REST) is profiled. Visitors and other users are not affected. A summary (time, queries, memory) appears in the admin bar; click it to open the full report with the timeline, query time per plugin, slowest and duplicate queries, external HTTP requests and plugin load times.


== Frequently Asked Questions ==

**Q: How does Troubleshooting Mode work without affecting my live site?**
A: Troubleshooting Mode uses a browser cookie specific to your session. When enabled, the plugin filters WordPress functions that determine active plugins and themes, redirecting them to your simulated settings. This happens only for your browser.

**Q: Will this work if I have a caching plugin active?**
A: Yes. When Troubleshooting Mode is active, the plugin defines the `DONOTCACHEPAGE` constant, which instructs most caching plugins and hosting environments to bypass the cache for your session.

**Q: How does Live Debugging work without editing wp-config.php?**
A: WordPress defines `WP_DEBUG` itself before any plugin loads, so no plugin can change that constant. Instead, Live Debug applies the equivalent PHP settings directly (full error reporting, logging to `wp-content/debug.log` or your custom `WP_DEBUG_LOG` path, errors never displayed) and also logs WordPress's own deprecation and "doing it wrong" notices. A small must-use plugin loads these settings before other plugins so their errors are captured too. It is removed automatically when Live Debug is turned off.

**Q: Does the Performance Profiler slow down my site?**
A: Only for you. Profiling runs solely on requests made by the administrator who enabled it, and switches itself off after 24 hours. Visitors and other users are never profiled.

**Q: How does the PHP Compatibility Checker work?**
A: The checker reads the "Requires PHP" header of WordPress core, your active theme and active plugins, then reads their PHP code with PHP's own tokenizer to find removed or deprecated functions and incompatible syntax. Code in comments and strings, and methods with the same name as a removed function, are ignored. It then reports which plugins are compatible, have warnings, or are incompatible.

**Q: How does the Conflict Checker work?**
A: The Conflict Checker automates plugin conflict identification using a binary search — it splits plugins into groups and asks you whether the issue persists after each test, quickly narrowing down the exact culprit.

== Screenshots ==

1.  The General Tools tab with the Site Information and Troubleshooting Mode cards.
2.  Site Information expanded, with WordPress details and the full list of themes and plugins.
3.  Troubleshooting Mode active: a simulated theme switch and plugin deactivation that only affect your session.
4.  Live Debugging with the Smart Log Viewer: grouped entries, level and source filters, plugin attribution and an expanded stack trace.
5.  The User Role Simulator: browsing the admin as an Editor, with "Exit User Simulation" in the admin bar.
6.  The SMTP / Mail Debugger for sending a test email, below the log viewer.
7.  The Conflict Checker narrowing down the culprit plugin step by step.
8.  The PHP Compatibility Checker results for WordPress core, the active theme and active plugins.
9.  The Performance Profiler: request timeline, query time by plugin, plugin load time and slowest queries.

== Changelog ==

= 1.6.2 - 2026-12-09 =
* **Compatibility:** Tested up to WordPress 7.2.
* **Fix:** In Troubleshooting Mode, unchecking a plugin and clicking "Apply Troubleshooting Changes" now simulates deactivating it. Previously the checkboxes in the Conflict Checker tab were sent too, so some plugins stayed active and appeared twice in the session.
* **Fix:** The Simulate Plugin Deactivation instructions now match how the list works: uncheck a plugin to deactivate it for your session; checked plugins stay active.
* **Fix:** The main plugin file now declares "Requires at least: 5.0" and "Requires PHP: 7.4", so WordPress blocks activation on unsupported versions and the PHP Compatibility Checker shows the requirement for this plugin.
* **Screenshots:** Updated for the current interface, including the Smart Log Viewer, SMTP / Mail Debugger, Conflict Checker, PHP Compatibility Checker and Performance Profiler.

= 1.6.1 - 2026-11-20 =
* **Fix (Important):** "Deactivate Plugin Globally" in the Conflict Checker no longer deactivates every plugin that was switched off in the last step of the check. It now deactivates only the identified plugin, and it also works when your last answer was "fixed" (previously it did nothing in that case). Activating or deactivating plugins from the Plugins screen while Troubleshooting Mode is on now changes only that plugin on the live site, instead of saving your simulated plugin list for everyone.
* **Fix:** PHP Compatibility Checker no longer reports false matches in comments, strings and heredocs, or method calls such as `$collection->each()`. It now reads PHP code with PHP's own tokenizer instead of text patterns.
* **Enhancement:** PHP Compatibility Checker scans every PHP file in a plugin or theme (previously only the first 40), skips `node_modules`, and shows how many files were scanned. It also detects `money_format()`, `fgetss()`, `strftime()` and other removed or deprecated functions.
* **Fix:** The WordPress core compatibility check now compares versions correctly (WordPress 6.10 was treated as older than 6.4) and reports the most serious problem first.
* **Fix:** Site Information on SQLite sites (WordPress Studio, Playground) shows the real SQLite version and database file instead of an emulated MySQL version, and no longer relies on `DB_NAME` and `DB_HOST`, which may not be defined.
* **Fix:** The "Go to Debugger & Troubleshooter page" link in the Troubleshooting Mode notice pointed to the wrong page.
* **Developer:** The main plugin file is split into one class per feature under `includes/`, and automated tests were added for the compatibility scanner, Conflict Checker and log parser. No settings, data or behaviour change for users.

= 1.6.0 - 2026-11-10 =
* **Fix (Important):** Live Debug now actually logs errors. Previously it tried to define `WP_DEBUG` after WordPress had already defined it, so it had no effect on most sites and wrongly reported that `WP_DEBUG` was "already defined as false in wp-config.php".
* **Feature:** Live Debug also logs WordPress deprecation and `_doing_it_wrong()` notices, with the file and line of the plugin or theme responsible.
* **Feature:** Smart Log Viewer: grouped entries with counts, level and source filters, search, plugin/theme attribution (including from stack traces), expandable stack traces, auto-refresh, download and raw view.
* **Feature:** Performance Profiler: per-request load time, memory, hook timeline, query time by plugin, slow and duplicate queries, external HTTP requests (query strings redacted) and per-plugin load time, plus a live admin bar summary.
* **Fix:** The log viewer and Clear Log now use the log file actually in use (a custom `WP_DEBUG_LOG` path or PHP's `error_log` setting) instead of always assuming `wp-content/debug.log`.
* **Fix:** Reading the log no longer scans the whole file; only the last 2 MB is read, keeping large logs fast.
* **Enhancement:** Tabs can be opened directly via URL hash (e.g. `#performance`).

= 1.5.1 - 2026-10-20 =
* **Security Fix (Critical):** Fixed a privilege escalation in the User Role Simulator. A simulated low-privilege user could start another simulation for any account, including an administrator. Starting a simulation now requires `manage_options`, the target user is validated, and tokens are bound to the administrator who created them.
* **Security Fix (High):** Simulation and troubleshooting tokens now expire after 24 hours, are bound to the creating user, and are cleaned up on uninstall. The "Exit Simulation" action now uses a dedicated nonce.
* **Security Fix (Medium):** The simulated theme is now validated against installed themes before Troubleshooting Mode applies it.
* **Compatibility:** Tested up to WordPress 7.1.
* **Fix:** Updated the asset cache-busting version and removed the unused `Domain Path` header.
* **Fix:** Live Debug now warns when `WP_DEBUG` is already defined in `wp-config.php` and cannot be overridden.
* **Fix:** Hardened filesystem handling when installing the troubleshooting MU plugin and clearing the debug log.
* **Fix:** Added translator comments and ordered placeholders; replaced direct filesystem calls with WordPress APIs.

= 1.5.0 - 2026-06-04 =
* **Feature:** Added Plugin Compatibility Checker to scan and report PHP version compatibility across all installed plugins.
* **Feature:** Added Conflict Checker to systematically identify plugin conflicts through binary search.
* **Fix:** Added HTML escaping to all dynamically injected compatibility result content.
* **Fix:** Removed unused `$roles` variable from User Simulation section.

= 1.4.1 - 2026-05-20 =
* **Enhancement:** Tested up to WordPress 7.0.
* **Feature:** Added "SMTP / Mail Debugger" to test and verify site mail configuration.
* **Feature:** Captures detailed WP_Error data and PHP environment diagnostics upon mail delivery failure.
* **Enhancement:** Improved AJAX feedback loops and visual status indicators in the dashboard.
* **Fix:** Resolved minor UI layout issues in the Site Information cards.

= 1.4.0 - 2026-03-19 =
* **Security Fix (Critical):** Resolved a privilege escalation vulnerability where unauthenticated users could bypass authentication via the User Simulation feature.
* **Security Fix (High):** Patched an authorization bypass in the Troubleshooting Mode configuration. State is now securely validated against database records using cryptographic tokens.
* **Security Fix (Medium):** Added strict nonces to the "Exit Simulation" admin bar action to prevent Cross-Site Request Forgery (CSRF). 
* **Fix:** Completely overhauled the "Troubleshooting Mode" plugin logic. The plugin now correctly intercepts early plugin loading via an automatically dropping MU (Must-Use) plugin template, resolving the issue where plugins were not adequately disabled during simulations.
* **Fix:** Disconnected WP_Filesystem API usage from AJAX context actions down to native PHP handlers to prevent silent AJAX failures on servers requiring FTP credentials.
* **Fix:** Adjusted the "Exit Simulation" JavaScript rendering hook to ensure the "Exit Simulation" admin bar button functions properly on the front-end.

= 1.3.2 - 2026-02-11 =
* **Fix:** Resolved a UI conflict where the confirmation modal appeared automatically upon page load due to CSS class interference from other plugins.
* **Fix:** Improved modal layering (z-index) to ensure the Success/Error alert modal correctly appears above the confirmation modal.
* **Fix:** Updated the "Confirm" action in the Debug Log viewer to automatically close the confirmation dialog before showing the result, preventing the UI from becoming unclickable.
* **Enhancement:** Hardened the .hidden CSS utility with !important to prevent external themes or plugins from forcing hidden elements to display.

= 1.3.1 - 2025-11-21 =
* **Fix:** Resolved a critical issue where admin scripts were not loading due to a hook name mismatch.
* **Fix:** Addressed WordPress coding standard issues (deprecated functions, security hardening).

= 1.3.0 - 2025-11-21 =
* **Feature:** Added "User Role Simulator" to view the site as any user or role for the current session.
* **Enhancement:** Added an Admin Bar "Exit Simulation" button for safe return to the administrator account.
* **Fix:** Improved layout stability for the troubleshooting dashboard.

= 1.2.1 - 2025-07-11 =
* **Fix:** Addressed all security and code standard issues reported by the Plugin Check plugin, including escaping all output and using the `WP_Filesystem` API for file operations.
* **Fix:** Replaced the native browser `confirm()` dialog with a custom modal for a better user experience and to prevent potential browser compatibility issues.

= 1.2.0 - 2025-07-11 =
* **Feature:** Added "Live Debugging" section to safely enable/disable `WP_DEBUG` and `WP_DEBUG_LOG` from the UI without editing `wp-config.php`.
* **Feature:** Added a `debug.log` file viewer and a "Clear Log" button to the Live Debugging section.

= 1.1.1 - 2025-07-10 =
* **Fix:** Implemented cache-bypassing measures for Troubleshooting Mode. The plugin now defines the `DONOTCACHEPAGE` constant and sends no-cache headers to ensure compatibility with most caching plugins and server-side caches.

= 1.1.0 - 2025-07-09 =
* **Feature:** Site Information cards (WordPress, PHP, Database, Server, Constants) are now collapsible and closed by default for a cleaner interface.
* **Feature:** Added a "Copy to Clipboard" button to easily copy all site information for support requests or documentation.
* **Enhancement:** The "WordPress Information" card now displays a detailed list of all installed themes and plugins, along with their respective active, inactive, or network-active status.
* **Enhancement:** The theme and plugin lists within the "WordPress Information" card are now compact, showing counts by default with a "Show All" toggle to view the complete list.
* **Enhancement:** Expanded the displayed information for PHP, Server, and WordPress constants.
* **Fix:** Resolved a bug that prevented the collapsible sections from functioning correctly.

= 1.0.0 – 2025-06-25 =
* Initial release.

== Upgrade Notice ==

= 1.6.2 =
Confirms compatibility with WordPress 7.2 and fixes Troubleshooting Mode so unchecked plugins are really deactivated for your session. Updated screenshots.

= 1.6.1 =
Important fix: "Deactivate Plugin Globally" in the Conflict Checker could deactivate other plugins too. Also a more accurate PHP Compatibility Checker with far fewer false warnings, correct database details on SQLite sites, and internal code cleanup.

= 1.6.0 =
Fixes Live Debug so it actually logs errors, and adds a Smart Log Viewer and a Performance Profiler. If you previously enabled Live Debug, it will now start logging; disable it if you no longer need it.

= 1.5.1 =
Security update. Fixes a privilege escalation in the User Role Simulator and hardens simulation and troubleshooting tokens. Update immediately.

= 1.5.0 =
This update introduces the Plugin Compatibility Checker and Conflict Checker features, plus UI improvements and bug fixes.

= 1.4.1 =
This update adds the SMTP / Mail Debugger feature to help diagnose email delivery issues.

= 1.4.0 =
CRITICAL SECURITY UPDATE. All users must update immediately to patch a severe privilege escalation vulnerability where unauthenticated users could impersonate administrators. 

= 1.3.2 =
This release fixes a UI conflict where the confirmation modal appeared automatically upon page load due to CSS class interference from other plugins.

= 1.3.1 =
This release fixes a critical bug affecting the plugin's layout and functionality, and improves code standards.

= 1.3.0 =
Introduces the User Role Simulator feature, allowing you to safely view the site as other users or roles for testing permissions.

= 1.2.1 =
This is a recommended security and maintenance update. It addresses all issues reported by the Plugin Check plugin, including proper data escaping and use of the `WP_Filesystem` API.

= 1.2.0 =
This version adds a major new feature: "Live Debugging." You can now enable WP_DEBUG and view the debug.log file directly from the plugin's admin page without editing any files.

