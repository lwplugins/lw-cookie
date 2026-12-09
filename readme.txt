=== LW Cookie ===
Contributors: lwplugins
Tags: cookie, gdpr, consent, privacy, compliance
Requires at least: 6.6
Tested up to: 7.2
Stable tag: 1.9.19
Requires PHP: 8.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

GDPR-compliant cookie consent banner for WordPress - minimal footprint, full compliance.

== Description ==

LW Cookie provides a lightweight, GDPR-compliant cookie consent solution. No bloat, no upsells, no tracking - just clean and efficient cookie management.

= Features =

**GDPR Compliance**

* Opt-in by default - all optional categories are OFF until user consents
* Granular category selection (Necessary, Functional, Analytics, Marketing)
* Consent logging with timestamp for compliance proof
* Optional log retention: entries older than a set number of days are deleted once a day (off by default)
* Policy version tracking - automatic re-consent on policy changes
* Anonymized IP logging (GDPR-compliant)

**Cookie Banner**

* Customizable position (top, bottom, modal)
* Customizable layout (full-width bar, floating box)
* Adjustable button order on the banner (drag and drop)
* Customizable colors and border radius
* Accept All / Reject All / Customize buttons
* Floating button for easy access to change preferences

**Script Blocking**

* Automatic blocking of known tracking scripts until consent
* Supports Google Analytics, Facebook Pixel, Hotjar, and more
* Blocked embeds load in place once consent is given; blocked scripts run after the page reload that follows consent

**Google Consent Mode v2**

* Built-in support for Google Consent Mode v2
* Required for Google Ads and Analytics in the EU
* Automatic consent signal updates
* Loads before any tracking scripts (-PHP_INT_MAX priority)
* EEA region-specific defaults

**Meta Pixel (Facebook) Support**

* Automatic `fbq('consent', 'revoke/grant')` API calls
* Works with existing Facebook Pixel implementations

**Third-Party Plugin Integration**

* dataLayer.push events for GTM triggers (`lw_cookie_consent_update`)
* `lwCookieConsent` browser event after every consent choice. It fires once the Service Worker knows the new choice, so a script loaded from the listener is not blocked; `e.detail.ready` is a promise for the same moment (`e.detail.ready.then(load)`)
* WordPress filters for other plugins to query consent state
* `lw_cookie_known_cookies` filter: plugins register the cookies they set, and LW Cookie declares and guards them

**Admin Features**

* Unified "LW Plugins" admin menu
* Modern tabbed settings interface
* Quick search in the sidebar (Cmd/Ctrl+K) to jump to any section or setting
* Easy customization of all texts and labels
* Privacy policy page linking

**Custom Blocking Rules**

* Block any domain or URL pattern the built-in list does not know until its category is accepted
* Override the built-in list, e.g. let Google Tag Manager load before consent
* Managed in the Advanced tab or via WP-CLI

**Migrate from Complianz**

* Import the Complianz banner texts, categories, position, colours, consent duration, Google Consent Mode, privacy page and declared cookies
* Preview what will change first, then import with one click (Advanced tab) or via WP-CLI
* Works while Complianz is deactivated; cookies you already declared are kept

**WP-CLI Support**

* Full command-line management of settings
* View and export consent statistics
* Bulk operations and automation support
* Perfect for deployment scripts and cron jobs

= Cookie Categories =

* **Necessary** - Always enabled, essential for website function
* **Functional** - Enhanced functionality and personalization
* **Analytics** - Visitor analytics and statistics
* **Marketing** - Advertising and remarketing

= GDPR Notes =

This plugin helps you comply with GDPR and other privacy regulations by:

1. **Prior Consent** - Known tracking scripts, pixels, embeds and tracking cookies are held back until consent (see the Script Blocking and Content Blocking settings)
2. **Granular Control** - Users choose which categories to accept
3. **Easy Withdrawal** - Floating button allows changing consent anytime
4. **Consent Proof** - All consents logged with timestamp and policy version
5. **Re-consent** - Changing policy version triggers new consent request

**Note:** This plugin is a tool to help with compliance. You are responsible for ensuring your complete website and cookie usage complies with applicable laws.

== Installation ==

1. Upload the `lw-cookie` folder to `/wp-content/plugins/`
2. Activate the plugin through the 'Plugins' menu
3. Go to **LW Plugins → Cookie** to configure

Or install via Composer:

`composer require lwplugins/lw-cookie`

== Frequently Asked Questions ==

= Is this plugin GDPR compliant? =

This plugin provides the technical framework for GDPR-compliant cookie consent. However, compliance also depends on how you configure it and your overall privacy practices. Ensure you have a proper privacy policy and only use cookies as described.

= How do I customize the banner appearance? =

Go to **LW Plugins → Cookie → Appearance** to customize colors, position, and layout.

= How do I change the text on the banner? =

Go to **LW Plugins → Cookie → Texts** to customize all labels and messages.

= What scripts are automatically blocked? =

The plugin automatically detects and blocks known tracking scripts including:
- Google Analytics / Google Tag Manager
- Facebook Pixel
- Hotjar
- LinkedIn Insight Tag
- Twitter Pixel
- TikTok Pixel
- Microsoft Clarity
- And more

= How does Google Consent Mode work? =

When enabled, the plugin sets Google Consent Mode v2 signals based on user consent. This is required for Google Ads and Analytics to function properly in the EU.

= Can users change their consent after accepting? =

Yes, if you enable the floating button in settings, users can click it anytime to open the preferences modal and change their choices.

= Is consent logged? =

Yes, all consent actions are logged to the database with:
- Unique consent ID
- Anonymized IP hash (GDPR-compliant)
- Categories selected
- Policy version
- Timestamp

By default the log is kept forever. To delete old entries automatically, set **Advanced → Consent log retention (days)**; a daily task then removes entries older than that. You can also run `wp lw-cookie clear-logs --older-than=365`.

= What happens when I update my privacy policy? =

Change the "Policy Version" setting in the General tab. Users will be asked for consent again on their next visit.

= Can I migrate from Complianz? =

Yes. Go to **LW Plugins → Cookie → Advanced → Import from Complianz** (shown when Complianz data is found), check what will be imported, then click **Import now**. Or run `wp lw-cookie migrate complianz`. Complianz can already be deactivated, but do not delete it before importing - with its "Clear data on uninstall" option on, deleting Complianz removes its data. Afterwards, deactivate Complianz so only one banner is shown.

= Can I manage settings via WP-CLI? =

Yes! LW Cookie has full WP-CLI support:

`wp lw-cookie settings list` - View all settings
`wp lw-cookie settings set enabled true` - Change a setting
`wp lw-cookie stats` - View consent statistics
`wp lw-cookie export --format=csv` - Export consent logs
`wp lw-cookie clear-logs --older-than=365` - Clean up old logs (on 1.9.15 and older the command is `clear_logs`; from 1.9.16 both names work)
`wp lw-cookie migrate complianz --dry-run` - Preview a Complianz import
`wp lw-cookie blocking-rules add code.tidio.co functional` - Add a custom blocking rule

== Screenshots ==

1. Cookie consent banner (bottom position)
2. Cookie preferences modal with category selection
3. Settings page - General tab
4. Settings page - Appearance tab
5. Settings page - Categories tab

== Changelog ==

= 1.9.19 =
* Update: Tested up to WordPress 7.2.
* Update: Development dependencies updated for open security advisories (build tooling only; the plugin code is unchanged).

= 1.9.18 =
* New: `lw_cookie_exempt_hosts` filter: another plugin can let a host's scripts load before consent (cookie writes stay blocked). LW Pixel uses it to load the Google tag before consent under Google Consent Mode v2.

= 1.9.17 =
* Fix: The cookie banner and the preferences window now always use the text color set under Appearance, even when the theme styles labels, table cells, code or headings itself, so they stay readable on a dark background. The cookie table's borders and code background follow the text color too.

= 1.9.16 =
* New: Consent log retention setting (Advanced → Consent log retention (days), option `log_retention_days`). Entries older than the set number of days are deleted automatically once a day, in batches. The default 0 keeps the log forever, so updating deletes nothing until you set a value.
* Fix: `wp lw-cookie clear-logs`, the name in the documentation, now works; before it failed with "'clear-logs' is not a registered subcommand". The old `wp lw-cookie clear_logs` name keeps working as an alias.
* Fix: An invalid `--older-than` value (0, negative, empty or text) no longer deletes the whole consent log; the command now stops with an error and deletes nothing. The cutoff uses the site's time zone, the same clock the entries are stored with.

= 1.9.15 =
* Fix: Scripts that a theme or plugin loads when the visitor accepts cookies (from the `lwCookieConsent` event, for example Google Tag Manager) are no longer blocked on that first page: the event now fires once the Service Worker knows the new choice, so the first page view of a new visitor is recorded (#28).
* New: The `lwCookieConsent` event carries `detail.ready`, a promise that resolves once the Service Worker holds the new choice, for code that loads scripts outside the event.

= 1.9.14 =
* New: Banner button order is adjustable: Appearance → Button Order lists Accept All, Customize and Reject All; drag them into order with the mouse or move them with the arrow buttons (keyboard and touch). The banner markup follows the order, so the Tab and screen-reader order match what visitors see, and the live preview shows it before saving. The default stays Customize → Reject All → Accept All, so existing banners do not change. Also available to automation as `banner_button_order` (#27).

= 1.9.13 =
* Fix: Pages no longer go blank next to plugins that split the page at the first "<body" text (for example Email Encoder): the inline guard script carries no tag-like text, and its settings are encoded so saved texts cannot add any.
* Fix: Accepting cookies no longer reloads the page when nothing on it was blocked, so analytics keeps the visitor's real referrer (#20).

= 1.9.12 =
* Fix: Admin quick search: moving the mouse over a result no longer breaks the dialog (a console error, and Enter or the arrow keys stopped working); the result under the pointer becomes the selected one.

= 1.9.11 =
* Fix: WooCommerce Order Attribution records the traffic source on orders again (#18, #19). Since the consent bridge in 1.9.5, WooCommerce started every page with tracking off, so it deleted the sbjs_* cookies on each page view and the checkout's hidden attribution fields stayed empty even after the visitor accepted marketing cookies. WooCommerce now starts with tracking on when marketing consent is already stored, the checkout fields are filled again, and consent changes on the page no longer restart the tracker.

= 1.9.10 =
* New: Admin quick search: a search field at the top of the sidebar (also Cmd/Ctrl+K) finds sections, cards and settings by name or help text, accent-insensitive, and opens the match: it switches to the tab, scrolls to the setting and highlights it. Recently opened results are listed first.

= 1.9.9 =
* Fix: With LiteSpeed Cache's "Load JS Deferred: Delayed" setting, accepting cookies no longer reloads the page into the banner again. LiteSpeed delayed the consent settings and the inline guard while the consent script ran at once, so the saved consent had no policy version and was ignored. Both are now kept out of cache plugins' defer and delay (LiteSpeed's defer exclusions, WP Rocket's delay exclusions and the usual no-defer attributes).

= 1.9.8 =
* Fix: The Service Worker now starts on sites whose home is a subdirectory, such as Bedrock installs served under `/hu/`: it is registered for the home path instead of `/`, and the built-in fallback answers on the subdirectory address.
* Fix: The Service Worker file is copied back to the site root when it goes missing, for example after a deploy that creates a fresh release directory, instead of only after a plugin update.

= 1.9.7 =
* New: The `lw_cookie_known_cookies` filter: plugins register the cookies they set (name, provider, purpose, duration, category, type). Registered cookies appear in the cookie declaration and the scanner (marked "Registered by a plugin"), and are guarded by their category. A cookie registered as `necessary` is never blocked, even if a manual entry in Declared cookies puts it in another category; manual entries otherwise keep priority. Registered cookies are also listed under `registered_cookies` in the Site Manager get-options ability (#17).
* Fix: The cookie guard no longer blocks every cookie whose name starts with "fr". Only Facebook's `fr` cookie itself is blocked without marketing consent.
* Fix: `_gads` (Google AdSense) is now treated as a marketing cookie instead of analytics.

= 1.9.6 =
* Fix: Tracker scripts that a plugin or theme enqueues are no longer downloaded before consent. They are printed without their address and load once the visitor allows their category, so the visitor's IP no longer reaches the vendor on the first visit (#16).
* Fix: Preconnect and DNS prefetch hints for blocked tracker hosts are no longer printed.
* Fix: Scripts that depend on a blocked tracker load in their original order with it, and keep loading when the tracker is blocked.

= 1.9.5 =
* Fix: WooCommerce Order Attribution no longer sets its sbjs_* tracking cookies before consent: it now waits for the Marketing category, starts as soon as it is given, and its cookies are removed when it is withdrawn (#15).
* Fix: Cookies of a category the visitor has not allowed can now be deleted by the scripts that set them; previously the cookie guard blocked the deletion too, so they stayed after consent was withdrawn.
* Fix: The cookie scanner classifies sbjs_* cookies as WooCommerce marketing cookies; sbjs_session was guessed as necessary.

= 1.9.4 =
* Fix: Theme button styles no longer override the banner, preferences panel and floating button: the Accept button keeps the configured primary color, and all buttons keep the configured text color and border radius.

= 1.9.3 =
* Fix: Search engines no longer quote the cookie banner or the preferences panel in search result snippets (both now carry data-nosnippet).

= 1.9.2 =
* Fix: The consent banner and script blocking no longer break when another plugin rewrites the page and renames the Google data layer; Consent Mode signals also reach the renamed data layer.

= 1.9.1 =
* Fix: The admin Docs link now opens the plugin's page on docs.lwplugins.com, in Hungarian for Hungarian admin users.

= 1.9.0 =
* New: custom blocking rules - Advanced → "Custom Blocking Rules" and `wp lw-cookie blocking-rules list|add|remove`. A rule is a domain (matching its subdomains) or a URL pattern with a path, and the category it needs; rules come before the built-in list and override it, and the "necessary" category means never blocked (e.g. to let Google Tag Manager load before consent). Applies to scripts, images, iframes and the Service Worker, like the built-in list. Also writable through LW Site Manager's lw-cookie/set-options.
* New: import from Complianz - Advanced → "Import from Complianz" (shown when Complianz data is found) previews what will change and imports it; also `wp lw-cookie migrate complianz [--dry-run]` and the lw-cookie/v1/admin/migration/complianz REST route (GET preview, POST import). Imports the banner texts, button labels, category names and descriptions, position and layout, colours, corner radius, consent duration, Google Consent Mode, an existing privacy policy page and the declared cookies (with provider, description, duration and category). Complianz's always-on "Functional" category becomes Necessary and "Preferences" becomes Functional. Works while Complianz is inactive; cookies already declared are kept, cookies without a category in Complianz are skipped and counted, texts owned by a multilingual plugin are skipped and listed, and every value goes through the settings screen's sanitizer.
* Fix: The "modal" banner position showed a transparent dialog (text floating over the dimmed page): the dialog now has the banner background, text colour and shadow, and the bar/box layout no longer overrides its width, button row or the full-screen overlay.

= 1.8.3 =
* Change: the LW Plugins overview page is now a searchable table showing each LW plugin's status and version, with one-click activation for installed plugins; it always uses the newest version shipped by any active LW plugin.
* Fix: LW Site Manager's MCP server now lists this plugin's abilities (they were only reachable through REST).
* Fix: lw-cookie/set-options now saves through the settings screen's sanitized partial update and can change every setting, including the ones added in 1.8 (box alignment, necessary category texts, hide for logged-in users, modal/table/embed texts, declared cookies); invalid, unknown or locked values are no longer stored but returned in `rejected` with the reason. get-options returns the same typed settings plus the writable keys.
* New: Advanced → "Load youtube-nocookie.com embeds without consent" (off by default): when on, YouTube Privacy Enhanced Mode embeds are no longer blocked - neither by the browser guard nor by server-side placeholders such as LW LMS lesson videos - while youtube.com embeds stay blocked until consent. Privacy Enhanced Mode still sends the visitor's IP address to Google, as the setting's help text explains.

= 1.8.2 =
* Fix: "Requires at least" raised to WordPress 6.6 - the React settings screen needs the react-jsx-runtime script core registers from 6.6; on older versions the page stayed blank.

= 1.8.1 =
* Fix: Notices from themes and other plugins (for example a theme's purchase-code or recommended-plugins notice) could show on the LW Cookie screen. They are now kept off every LW Plugins screen, whatever their markup.
* Fix: Activating or reactivating the plugin no longer prints "Multiple primary key defined": the consents table is now declared in the form WordPress's dbDelta() expects.
* Fix: The "settings screen files are missing" notice is no longer hidden by the notice isolation.

= 1.8.0 =
* New: settings screen built with WordPress components: side navigation, a top bar with Save/Discard and a Cmd/Ctrl+S shortcut, loading skeletons and a mobile layout; only changed settings are saved, so saving one tab never resets another.
* New: live banner preview on the Appearance tab (bar, floating box or modal, with your colours, radius and texts, before saving); colours use the WordPress colour picker.
* New: declared cookies as a searchable table with a category filter, add/edit form (duplicate names are rejected) and a copy button for the [lw_cookie_declaration] shortcode.
* New: the cookie scanner shows its progress and can be cancelled; results mark already declared cookies, and "Add Selected" merges them into the list.
* New: admin REST API under lw-cookie/v1/admin/settings for users with manage_options.
* New: Hungarian translation of the new interface.
* Change: the admin uses a burnt orange accent, and the plugin logo follows it.
* Change: while a multilingual plugin is active, the category and text fields stay locked unless "Unlock to edit source text" is used, and a save leaves locked fields untouched.
* Change: an invalid or empty colour now keeps the stored colour instead of being saved empty.
* Change: the classic settings page (options.php form), its stylesheet and script, and the wp-color-picker dependency were removed.

= 1.7.7 =
* Fix: The Script Blocking setting (Advanced tab) had no effect since 1.6.0 — tracker scripts were always blocked. Turning it off now lets tracker scripts and pixels load before consent and stops using the consent Service Worker (pages disarm and unregister a worker registered earlier). The known tracking cookies (_ga, _fbp, …) still wait for consent, and embeds follow Content Blocking only.
* Fix: The Snap Pixel was listed as blocked but was not. Its script host (sc-static.net), its event hosts (tr.snapchat.com, tr6.snapchat.com, tr-shadow.snapchat.com) and its _scid / _sctr cookies now wait for marketing consent.
* Change: Documentation matches the code. The blocked-host table is generated from the real host list, and blocked scripts are described as running after the reload that follows consent: embeds load in place, and they never "unblock automatically". Content blocking is described as covering the known embed hosts, the readme no longer promises that no cookies at all are set before consent, and the Google Consent Mode troubleshooting step is corrected.
* Removed: Dead CSP "fallback" code from the in-page guard; it never applied a policy.
* Removed: The `lw_cookie_should_block_script` filter from the documentation. It has not been applied since 1.6.0.
* Removed: Documentation of `data-consent-category` script markup that was never implemented.

= 1.7.6 =
* Fix: Google Analytics (and other trackers) could stay blocked on the page that reloads after the visitor accepts cookies. The Service Worker answered the tracker script with "403 Blocked by LW Cookie" from stale consent state, even though the consent cookie and Google Consent Mode said granted. Where the browser lets a service worker read cookies (Chrome/Edge 87+, Firefox 140+, Safari 18.4+), the consent cookie now decides every tracker request. The new consent reaches the worker, and is acknowledged, before the reload, also from pages the worker does not control. The wait is at most 500 ms, or 2 s in older browsers, where this hand-off is the only safeguard.
* Fix: A revoked cookie category could be granted again for every tab by a stale consent state posted to the Service Worker. The cookie now decides in both directions, and every tab re-reads it before posting.
* Fix: Embeds and trackers inserted as a subtree (innerHTML, a wrapper appended in one go), or given their src after insertion, loaded without consent. Scripts inserted by other scripts ran before consent whenever the Service Worker was not yet active. Both are now blocked. Scripts created with document.createElement are made inert as soon as a blocked URL is assigned, and are not even requested. An iframe's own request still leaves before any script can react; its content is blocked.
* Fix: Players built with an SDK (e.g. the Vimeo Player API) stayed black after "Accept & load content". Accepting a category from a placeholder now reloads the page when a script of that category was blocked on it. Embeds alone still load in place.
* Fix: The embed placeholder was clipped (invisible) in padding-ratio video boxes; it now covers the box.
* Fix: The Content Blocking setting had no effect. Turning it off now leaves embedded iframes alone; tracker scripts stay blocked. The default is unchanged.
* Fix: The Service Worker is now synced on a visitor's first page view as well.
* Fix: Plugin updates now refresh the Service Worker file in the site root, so browsers pick up the updated worker.
* Fix: The consent log request now survives the reload right after accepting, so no consent record is dropped from the log.
* New: README documents the blocked-embed contract for integrating custom embeds.
* Update: Development dependency php-stubs/woocommerce-stubs 11.1.

= 1.7.5 =
* Fix: Translations entered in Polylang's Strings table could not be changed — saving reloaded the page with the previous value. Every string was registered twice (once via Polylang's own API, once via the WPML API that Polylang's compatibility layer also answers), producing two rows with the same source text; the untouched copy overwrote the edited one on save. Only one API is used now, and the leftover duplicate rows are removed automatically.

= 1.7.4 =
* Fix: Polylang/WPML translations of the banner title, message, button labels and cookie category names/descriptions had no effect on the frontend. Since 1.7.0 those strings short-circuited to the plugin's own text-domain translation whenever the Texts/Categories tab still held the built-in default — which is always the case on a multilingual site, because those tabs are locked. The multilingual plugin is now asked first and always wins; the localized default is used only when it holds no translation.
* Fix: With a multilingual plugin active, the Privacy Policy link, modal title, "(Required)" badge, table column headers, declaration buttons and the blocked-embed texts fell back to raw English instead of the bundled translation when no string translation had been entered yet.

= 1.7.3 =
* Fix: the release package and Composer dist no longer ship tests, docs or development configuration
* Fix: Service Worker path resolution on subdirectory-core installs (Bedrock/Radicle) — the webroot is no longer resolved with `get_home_path()`, which returned `/` on front-end and WP-CLI requests and flooded `error.log` with `open_basedir` warnings.
* Change: The Service Worker fallback route no longer stats the filesystem on every request.

= 1.7.2 =
* Update: Tested up to WordPress 7.1.

= 1.7.1 =
* New: Blocked-embed placeholder — a blocked video/map/social iframe now shows an explanatory message and an "Accept & load content" button instead of a blank/black box. Clicking it consents to that embed's category and loads it in place, with no page reload. Message and button are editable under Texts → Blocked Content (bundled Hungarian). Fixes the black-box lesson video reported in lw-lms#18.
* Update: Accepting consent (banner or placeholder) now restores blocked iframes in place via the guard, so loading an embed no longer depends on a full page reload.

= 1.7.0 =
* New: Banner preview mode — an admin-only "Preview banner on the site" button forces the banner visible on the front-end so it can be tuned before going live (issue #7).
* New: "Hide the banner for logged-in users" option, and the banner/floating button are now hidden inside the Bricks and Elementor editors (issue #7).
* New: Built-in default banner texts now follow the site language (bundled Hungarian translation) instead of always showing English (issue #7).
* Fix: Consent Service Worker now registers on Bedrock/subdirectory-core installs — no more 404 that silently disabled network-level blocking (issue #5).
* Fix: Google Consent Mode signals now reach GTM-only sites, so consent is honored for Google Ads/Analytics (remarketing) instead of hits carrying npa=1 (issue #6).
* Update: PHPStan level 5 + PHPUnit tests added to CI; minimum PHP raised to 8.2.

= 1.6.9 =
* Fix: Privacy Policy link, preferences modal title, "(Required)" badge, Cookie/Provider/Purpose/Duration/Type column headers, and the Manage / Delete All buttons now appear in Polylang/WPML translation tables even when their value in the Texts tab is left blank
* Fix: When a multilingual plugin is active and one of the above fields is blank, the literal English source ("Privacy Policy", "Cookie Preferences", etc.) is registered and looked up consistently — translations no longer disappear after the first save

= 1.6.8 =
* Change: Added missing `'default' => []` to top-level input_schema of `lw-cookie/get-consent-stats` so it can be invoked without arguments

= 1.6.7 =
* New: Privacy Policy link text is now editable in the Texts tab and translatable via Polylang/WPML
* New: Preferences modal title, "(Required)" badge, and Cookie/Provider/Purpose/Duration column headers are now editable and translatable
* New: Cookie declaration shortcode buttons (Manage / Delete All) and column headers (incl. Type) are now editable and translatable
* Change: Texts tab is grouped into Banner / Buttons / Preferences Modal / Cookie Declaration Page sections; each new field shows the built-in default as its placeholder
* Fix: Declared-cookie translations now register and resolve correctly for cookie names with special characters (e.g. wildcards or dashes)

= 1.6.6 =
* New: Polylang, WPML, and TranslatePress integration - all admin-editable strings registered for translation (banner texts, button labels, category names/descriptions, declared cookie provider/purpose/duration)
* New: Texts and Categories tabs lock source-text fields when a multilingual plugin is active, with direct link to the matching translation UI and an "Unlock to edit source" button
* New: Necessary category name and description are now editable
* New: Cookie list shown per category inside the preferences modal (collapsible)
* New: [lw_cookie_declaration] category names/descriptions now translatable via Polylang/WPML
* New: Floating Box Alignment setting — choose left or right for the floating box banner
* Change: Floating "box" layout now defaults to bottom-right (was bottom-left)
* Change: Floating Button settings moved from Advanced to Appearance; with the Floating Box layout the button now automatically mirrors the banner alignment
* Fix: Floating button now stays hidden while the consent banner is visible

= 1.6.5 =
* Fix: Rename frontend CSS classes from lw-cookie-banner to lw-cookie-notice to prevent adblocker false positives

= 1.6.4 =
* New: LW Site Manager integration - cookie consent abilities for AI agents
* New: lw-cookie/get-options - get cookie consent settings
* New: lw-cookie/set-options - update cookie consent settings
* New: lw-cookie/get-consent-stats - get consent statistics
* New: lw-cookie/scan-cookies - trigger cookie scan

= 1.6.3 =
* Fix: Smarter autoloader fallback - supports root Composer dependency installs

= 1.6.2 =
* Fix: Graceful error when autoloader is missing (shows admin notice instead of fatal error)

= 1.6.1 =
* Fix: Cookie banner buttons now work on LiteSpeed Cache servers (JS delay/defer bypassed inline config)
* New: Inline fallback click handlers for cache-proof banner interaction
* Improved: LiteSpeed exclusion patterns now cover lwCookieConfig inline script and lw-cookie prefix
* Improved: Added data-no-lazy attribute to prevent lazy loading of consent script

= 1.6.0 =
* Major: Complete rewrite to client-side blocking architecture (cache-proof)
* New: Service Worker for network-level request blocking
* New: MutationObserver for DOM element interception (script/iframe/img)
* New: document.cookie override to prevent tracking cookie writes
* New: Inline guard.js runs before any body element is parsed
* New: REST API endpoint for consent logging (replaces admin-ajax)
* New: Works with ANY full-page cache plugin (WP Rocket, LiteSpeed, Cloudflare, etc.)
* Removed: Server-side ScriptBlocker (replaced by client-side guard)
* Removed: Server-side ContentBlocker output buffering (replaced by MutationObserver + SW)
* Removed: AJAX nonce for consent saving (nonces get cached — now uses REST with rate limiting)
* Improved: Google Consent Mode v2 always defaults to 'denied' (cache-safe)
* Improved: Banner always rendered in HTML with hidden class (guard.js toggles visibility)

= 1.5.2 =
* Fix: Cookie banner buttons now work correctly with LiteSpeed Cache and WP Rocket (JS delay/defer compatibility)
* New: Cache plugin compatibility layer for LiteSpeed Cache, WP Rocket, Cloudflare Rocket Loader, and PageSpeed

= 1.5.1 =
* Minor fix

= 1.5.0 =
* Hash-based tab navigation on settings page
* New cookie-bite icon
* Updated ParentPage with SVG icon support from registry

= 1.4.9 =
* Fix: Replace dashicons with inline SVG on floating button (dashicons not available on frontend)

= 1.4.8 =
* Minor fix

= 1.4.7 =
* Minor fix

= 1.4.6 =
* Fix admin notice isolation for notices relocated by WordPress core JS

= 1.4.5 =
* Isolate third-party admin notices on LW plugin pages

= 1.4.4 =
* Add fresh POT file and Hungarian (hu_HU) translation

= 1.4.3 =
* New: Plugin registry fetched from central GitHub JSON (no more per-plugin registry updates)
* Fix: Release ZIP now includes Composer autoloader for non-Composer installs
* Fix: Settings page now stays on the active tab after saving

= 1.4.1 =
* Fix: "Accept & Load Content" button now properly saves consent and loads blocked iframes in-place
* Fix: Cookie banner now hides when accepting content via blocked content placeholder
* Fix: All blocked content of the same category loads when any placeholder is accepted

= 1.4.0 =
* New: Google Consent Mode v2 now loads at -PHP_INT_MAX priority (before any other script)
* New: Meta Pixel (Facebook) consent API support - automatic revoke/grant calls
* New: dataLayer.push event for GTM triggers (`lw_cookie_consent_update`)
* New: WordPress filters for third-party plugin integration
* New: Script blocking override filter (`lw_cookie_should_block_script`)

= 1.3.5 =
* Improved: Scanner auto-enables all cookie categories during scan for complete detection

= 1.3.4 =
* New: Deep scan using remote headless browser for better cookie detection
* Improved: Scanner now combines local and remote scan results automatically

= 1.3.3 =
* Fix: Preferences modal now always renders (floating button works after consent given)
* New: "Delete All Cookies" button in cookie declaration shortcode

= 1.3.2 =
* Fix: ContentBlocker output buffer compatibility with AJAX and REST requests
* Fix: ContentBlocker now only processes HTML documents

= 1.3.1 =
* New: Content Blocking - blocks YouTube, Vimeo, Google Maps, and other embeds until consent
* New: HTTP header cookie detection via wp_remote_head()
* Improved: Scanner now includes random blog posts (not just pages)
* Improved: External content scan limit removed (scans all posts)
* Improved: Native WordPress admin style for scanner UI

= 1.3.0 =
* New: Server-side Cookie Scanner - detects all cookies including HttpOnly
* New: LW Plugins Cookie Database API integration (2000+ cookies)
* New: Automatic cookie enrichment with provider, purpose, and duration
* New: REST API endpoints for scan results
* New: Multi-page scanning (home, WooCommerce cart/checkout, posts)
* Improved: Modern scanner UI with networkidle detection

= 1.2.0 =
* New: Hungarian (hu_HU) translation by @trueqap
* New: POT file for translations

= 1.1.0 =
* New: Cookie Declaration admin tab for managing cookie list
* New: [lw_cookie_declaration] shortcode to display cookies on any page
* New: "Add Common Cookies" quick-add feature
* New: GDPR consent search by consent ID or IP address (CLI)
* New: GDPR consent deletion/erasure support (CLI)
* Improved: Full GDPR compliance with cookie transparency

= 1.0.0 =
* Initial release
* GDPR-compliant cookie consent banner
* 4 cookie categories (Necessary, Functional, Analytics, Marketing)
* Customizable appearance (position, layout, colors)
* Script blocking for known tracking scripts
* Google Consent Mode v2 support
* Consent logging with anonymized IP
* Floating button for consent changes
* Modern tabbed admin interface
* Full WP-CLI support for settings, stats, and export

== Upgrade Notice ==

= 1.8.0 =
New settings screen with a live banner preview, a searchable cookie table and scanner progress. Your settings and declared cookies are kept.

= 1.1.0 =
Cookie Declaration feature for GDPR transparency - declare and display all cookies used on your site.

= 1.0.0 =
Initial release.
