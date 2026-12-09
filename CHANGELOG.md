# Changelog

## [1.9.19] - 2026-12-09

### Changed
- Tested up to WordPress 7.2.
- Development dependencies updated for open security advisories (build tooling only; the plugin code is unchanged).

## [1.9.18] - 2026-11-26

### Added
- `lw_cookie_exempt_hosts` filter: another plugin can let a host's scripts load before consent (cookie writes stay blocked). LW Pixel uses it to load the Google tag before consent under Google Consent Mode v2.

## [1.9.17] - 2026-11-25

### Fixed
- The cookie banner and the preferences window now always use the text color set under Appearance, even when the theme styles labels, table cells, code or headings itself, so they stay readable on a dark background. The cookie table's borders and code background follow the text color too.

## [1.9.16] - 2026-11-25

### Added
- Consent log retention setting (Advanced → Consent log retention (days), option `log_retention_days`). Entries older than the set number of days are deleted automatically once a day, in batches. The default 0 keeps the log forever, so updating deletes nothing until you set a value.

### Fixed
- `wp lw-cookie clear-logs`, the name in the documentation, now works; before it failed with "'clear-logs' is not a registered subcommand". The old `wp lw-cookie clear_logs` name keeps working as an alias.
- An invalid `--older-than` value (0, negative, empty or text) no longer deletes the whole consent log; the command now stops with an error and deletes nothing. The cutoff uses the site's time zone, the same clock the entries are stored with.

## [1.9.15] - 2026-11-17

### Fixed
- Scripts that a theme or plugin loads when the visitor accepts cookies (from the `lwCookieConsent` event, for example Google Tag Manager) are no longer blocked on that first page: the event now fires once the Service Worker knows the new choice, so the first page view of a new visitor is recorded (#28).

### Added
- The `lwCookieConsent` event carries `detail.ready`, a promise that resolves once the Service Worker holds the new choice, for code that loads scripts outside the event.

## [1.9.14] - 2026-11-10

### Added
- Banner button order is adjustable: Appearance → Button Order lists Accept All, Customize and Reject All; drag them into order with the mouse or move them with the arrow buttons (keyboard and touch). The banner markup follows the order, so the Tab and screen-reader order match what visitors see, and the live preview shows it before saving. The default stays Customize → Reject All → Accept All, so existing banners do not change. Also available to automation as `banner_button_order` (#27).

## [1.9.13] - 2026-11-08

### Fixed
- Pages no longer go blank next to plugins that split the page at the first "<body" text (for example Email Encoder): the inline guard script carries no tag-like text, and its settings are encoded so saved texts cannot add any.
- Accepting cookies no longer reloads the page when nothing on it was blocked, so analytics keeps the visitor's real referrer (#20).

## [1.9.12] - 2026-11-05

### Fixed
- Admin quick search: moving the mouse over a result no longer breaks the dialog (a console error, and Enter or the arrow keys stopped working); the result under the pointer becomes the selected one.

## [1.9.11] - 2026-11-02

### Fixed
- WooCommerce Order Attribution records the traffic source on orders again (#18, #19). Since the consent bridge in 1.9.5, WooCommerce started every page with tracking off, so it deleted the sbjs_* cookies on each page view and the checkout's hidden attribution fields stayed empty even after the visitor accepted marketing cookies. WooCommerce now starts with tracking on when marketing consent is already stored, the checkout fields are filled again, and consent changes on the page no longer restart the tracker.

## [1.9.10] - 2026-11-01

### Added
- Admin quick search: a search field at the top of the sidebar (also Cmd/Ctrl+K) finds sections, cards and settings by name or help text, accent-insensitive, and opens the match: it switches to the tab, scrolls to the setting and highlights it. Recently opened results are listed first.

## [1.9.9] - 2026-10-27

### Fixed
- With LiteSpeed Cache's "Load JS Deferred: Delayed" setting, accepting cookies no longer reloads the page into the banner again. LiteSpeed delayed the consent settings and the inline guard while the consent script ran at once, so the saved consent had no policy version and was ignored. Both are now kept out of cache plugins' defer and delay (LiteSpeed's defer exclusions, WP Rocket's delay exclusions and the usual no-defer attributes).

## [1.9.8] - 2026-10-25

### Fixed
- The Service Worker now starts on sites whose home is a subdirectory, such as Bedrock installs served under `/hu/`: it is registered for the home path instead of `/`, and the built-in fallback answers on the subdirectory address.
- The Service Worker file is copied back to the site root when it goes missing, for example after a deploy that creates a fresh release directory, instead of only after a plugin update.

## [1.9.7] - 2026-10-21

### Added
- The `lw_cookie_known_cookies` filter: plugins register the cookies they set (name, provider, purpose, duration, category, type). Registered cookies appear in the cookie declaration and the scanner (marked "Registered by a plugin"), and are guarded by their category. A cookie registered as `necessary` is never blocked, even if a manual entry in Declared cookies puts it in another category; manual entries otherwise keep priority. Registered cookies are also listed under `registered_cookies` in the Site Manager get-options ability (#17).

### Fixed
- The cookie guard no longer blocks every cookie whose name starts with "fr". Only Facebook's `fr` cookie itself is blocked without marketing consent.
- `_gads` (Google AdSense) is now treated as a marketing cookie instead of analytics.

## [1.9.6] - 2026-10-20

### Fixed
- Tracker scripts that a plugin or theme enqueues are no longer downloaded before consent. They are printed without their address and load once the visitor allows their category, so the visitor's IP no longer reaches the vendor on the first visit (#16).
- Preconnect and DNS prefetch hints for blocked tracker hosts are no longer printed.
- Scripts that depend on a blocked tracker load in their original order with it, and keep loading when the tracker is blocked.

## [1.9.5] - 2026-10-16

### Fixed
- WooCommerce Order Attribution no longer sets its sbjs_* tracking cookies before consent: it now waits for the Marketing category, starts as soon as it is given, and its cookies are removed when it is withdrawn (#15).
- Cookies of a category the visitor has not allowed can now be deleted by the scripts that set them; previously the cookie guard blocked the deletion too, so they stayed after consent was withdrawn.
- The cookie scanner classifies sbjs_* cookies as WooCommerce marketing cookies; sbjs_session was guessed as necessary.

## [1.9.4] - 2026-10-15

### Fixed
- Theme button styles no longer override the banner, preferences panel and floating button: the Accept button keeps the configured primary color, and all buttons keep the configured text color and border radius.

## [1.9.3] - 2026-10-14

### Fixed
- Search engines no longer quote the cookie banner or the preferences panel in search result snippets (both now carry data-nosnippet).

## [1.9.2] - 2026-10-11

### Fixed
- The consent banner and script blocking no longer break when another plugin rewrites the page and renames the Google data layer; Consent Mode signals also reach the renamed data layer.

## [1.9.1] - 2026-10-03

### Fixed
- The admin Docs link now opens the plugin's page on docs.lwplugins.com, in Hungarian for Hungarian admin users.

## [1.9.0] - 2026-10-02

### Added
- Custom blocking rules: Advanced → "Custom Blocking Rules" and `wp lw-cookie blocking-rules list|add|remove`. A rule is a domain (matching its subdomains) or a URL pattern with a path, and the category it needs; rules come before the built-in list and override it, and the "necessary" category means never blocked (e.g. to let Google Tag Manager load before consent). Applies to scripts, images, iframes and the Service Worker, like the built-in list. Also writable through LW Site Manager's lw-cookie/set-options.
- Import from Complianz: Advanced → "Import from Complianz" (shown when Complianz data is found) previews what will change and imports it; also `wp lw-cookie migrate complianz [--dry-run]` and the `lw-cookie/v1/admin/migration/complianz` REST route (GET preview, POST import). Imports the banner texts, button labels, category names and descriptions, position and layout, colours, corner radius, consent duration, Google Consent Mode, an existing privacy policy page and the declared cookies (with provider, description, duration and category). Complianz's always-on "Functional" category becomes Necessary and "Preferences" becomes Functional. Works while Complianz is inactive; cookies already declared are kept, cookies without a category in Complianz are skipped and counted, texts owned by a multilingual plugin are skipped and listed, and every value goes through the settings screen's sanitizer.

### Fixed
- The "modal" banner position showed a transparent dialog (text floating over the dimmed page): the dialog now has the banner background, text colour and shadow, and the bar/box layout no longer overrides its width, button row or the full-screen overlay.

## [1.8.3] - 2026-09-26

### Changed
- The LW Plugins overview page is now a searchable table showing each LW plugin's status and version, with one-click activation for installed plugins; it always uses the newest version shipped by any active LW plugin.

### Fixed
- LW Site Manager's MCP server now lists this plugin's abilities (they were only reachable through REST).
- lw-cookie/set-options now saves through the settings screen's sanitized partial update and can change every setting, including the ones added in 1.8 (box alignment, necessary category texts, hide for logged-in users, modal/table/embed texts, declared cookies); invalid, unknown or locked values are no longer stored but returned in `rejected` with the reason. get-options returns the same typed settings plus the writable keys.

### Added
- Advanced → "Load youtube-nocookie.com embeds without consent" (off by default): when on, YouTube Privacy Enhanced Mode embeds are no longer blocked - neither by the browser guard nor by server-side placeholders such as LW LMS lesson videos - while youtube.com embeds stay blocked until consent. Privacy Enhanced Mode still sends the visitor's IP address to Google, as the setting's help text explains.

## [1.8.2] - 2026-09-25

### Fixed
- `Requires at least` raised to WordPress 6.6: the React settings screen needs the `react-jsx-runtime` script that core registers from 6.6, so on older versions the page stayed blank without an error (verified on 6.5 and 6.6)

## [1.8.1] - 2026-09-25

### Fixed
- Notices from themes and other plugins (for example a theme's purchase-code or recommended-plugins notice) could show on the LW Cookie screen. They are now kept off every LW Plugins screen, whatever their markup.
- Activating or reactivating the plugin no longer prints "Multiple primary key defined": the consents table is now declared in the form WordPress's dbDelta() expects.
- The "settings screen files are missing" notice is no longer hidden by the notice isolation.

## [1.8.0] - 2026-09-24

### Added
- New settings screen built with WordPress components: side navigation, a top bar with Save/Discard and a Cmd/Ctrl+S shortcut, loading skeletons and a mobile layout. Only the settings you changed are saved, so saving one tab never resets another.
- Live banner preview on the Appearance tab (bar, floating box or modal, with your colours, radius and texts, before saving). Colours use the WordPress colour picker.
- Declared cookies as a searchable table with a category filter, add/edit form (duplicate names are rejected) and a copy button for the `[lw_cookie_declaration]` shortcode.
- The cookie scanner shows its progress (page N of M, deep scan) and can be cancelled; results mark cookies that are already declared, and "Add Selected" merges them into the list.
- Admin REST API under `lw-cookie/v1/admin/settings` for users with `manage_options`.
- Hungarian translation of the new interface (JavaScript translation file shipped in `languages/`).

### Changed
- The admin uses a burnt orange accent, and the plugin logo follows it.
- While a multilingual plugin (Polylang, WPML, TranslatePress) is active, the category and text fields stay locked unless "Unlock to edit source text" is used, and a save leaves locked fields untouched.
- An invalid or empty colour now keeps the stored colour instead of being saved empty.
- Settings are no longer registered through the Settings API (options.php form).

### Removed
- The classic settings page, its stylesheet and script, and the wp-color-picker dependency.

## [1.7.7] - 2026-09-22

### Fixed
- **The Script Blocking setting (Advanced tab) had no effect.** It has been read nowhere since the 1.6.0 client-side rewrite, so tracker scripts were blocked whenever the banner was on. Turning it off now lets tracker scripts and tracking pixels load before consent, for example when you rely on Google Consent Mode's cookieless measurement. The consent Service Worker is not used then: since 1.7.6 the worker reads the consent cookie itself, so pages disarm a worker that visitors' browsers still hold from before (an empty domain list, honoured at once for every open tab) and unregister it. The known tracking cookies (`_ga`, `_fbp`, …) are still not written before consent either way, and embedded content follows Content Blocking only. With the setting on (the default) nothing changes.
- **The Snap Pixel was listed as blocked, but it was not.** There was no Snapchat entry among the known scripts; `snap.licdn.com`, the host the docs listed, is LinkedIn's. The Snap Pixel's script host (`sc-static.net`) and the event hosts its script sends to (`tr.snapchat.com`, `tr6.snapchat.com`, `tr-shadow.snapchat.com`) are now blocked until marketing consent, and so are its `_scid` and `_sctr` cookies.

### Changed
- Documentation now matches the code:
  - The blocked-host table in `docs/settings.md` is generated from the actual host list. It had listed hosts that were never blocked and missed others.
  - The docs no longer say blocked scripts "unblock automatically" on consent. Embeds load in place; blocked scripts run after the page reload that follows consent (`LWCookie.acceptCategory()` reloads only when its category has blocked scripts on the page).
  - Content blocking is described as covering the known embed hosts, not every third-party iframe.
  - The readme no longer promises that no cookies at all are set before consent.
  - The Google Consent Mode troubleshooting step is corrected: LW Cookie's consent defaults must come before any Google tag, not after.

### Removed
- The guard's CSP "fallback" (`injectCSP()`): dead code that assembled a permissive policy and discarded it without applying anything.
- The `lw_cookie_should_block_script` filter from the documentation (README, the `Hooks.php` docblock and the readme feature list). It was added in 1.4.0 but has not been applied since the 1.6.0 client-side rewrite, although it stayed documented.
- The "Custom Script Blocking" markup (`data-consent-category` / `data-src`) from `docs/settings.md`: it was documented from 1.0.0 on but never implemented.

## [1.7.6] - 2026-09-22

### Fixed
- **Google Analytics (and other trackers) could stay blocked after the visitor accepted cookies** (lwplugins/.github#2). On the page that reloads after "Accept all", the Service Worker could still answer `gtag.js` with its "403 Blocked by LW Cookie" response. The consent cookie, `guard.js` and Google Consent Mode all said the category was granted, yet there was no `g/collect` hit and no `_ga` cookie until the next navigation. The worker decided only from the consent state pages post to it, and nothing guaranteed the new state arrived before the reload:
  - a page the worker does not control (e.g. after a hard reload) skipped the post entirely, while the worker still held an earlier page's "denied" state;
  - a late post from another tab could overwrite fresh state;
  - the reloaded page's scripts are requested before `guard.js` can update the worker.

  Where the browser lets a service worker read cookies (Cookie Store API: Chrome/Edge 87+, Firefox 140+, Safari 18.4+), the worker now lets the consent cookie decide every request to a tracker host. `guard.js` sends the new state to the active worker even from pages it does not control, and the reload waits for the worker's acknowledgement. That wait is at most 500 ms, or 2 s where the worker cannot read the cookie: in those older browsers the acknowledged hand-off is the only safeguard.
- **A revoked category could be granted again for every tab.** After "Reject", a tab that still held its old consent could post it to the Service Worker, which trusted it and let the trackers through. The cookie now decides in both directions, every tab re-reads it before posting, and the guard's page-only fallback grant is no longer broadcast.
- **Embeds and trackers inserted as a subtree loaded without consent.** The guard inspected only the node a page inserted, not its descendants. An iframe, script or pixel inside `container.innerHTML = …` or inside a wrapper appended in one go slipped through, and so did a `src` set after insertion. Scripts inserted by other scripts were never stopped at all: they are prepared before the guard's observer runs, so a dynamically injected tracker ran before consent unless the Service Worker was active and in sync. Subtrees and later `src` changes are now checked, and scripts created with `document.createElement` are made inert the moment a blocked URL is assigned, so they are not even requested. An iframe's own request still leaves before any script can react, as it always has; its content is blocked and replaced by the placeholder.
- **Players built with an SDK stayed black after "Accept & load content".** Accepting a category from a placeholder (`LWCookie.acceptCategory()`) restored blocked iframes only; a blocked SDK script (e.g. the Vimeo Player API) never ran. When a script of the accepted category is blocked on the page, the page now reloads so everything runs in order. Embeds alone still load in place.
- **The embed placeholder was invisible in padding-ratio boxes** (`height:0; padding-top:56.25%; overflow:hidden` with an absolutely positioned iframe): it sat below the box and was clipped. It now covers the box.
- **The Content Blocking setting (Advanced tab) had no effect**: embeds were blocked whenever the banner was on. Turning it off now leaves embedded iframes and their placeholders alone; tracker scripts stay blocked. The default (on) is unchanged.
- The Service Worker is now synced on a visitor's first page view as well. The previous `activate` listener sat on the registration object, which never fires that event.
- **Plugin updates now refresh the Service Worker file in the site root.** It was only written on activation, and the web server serves it directly, so an updated worker never reached browsers after an update.
- The consent log request is sent with `keepalive`, so the reload right after accepting can no longer cut it off and drop the record from the consent log.

### Added
- README: "Integrating Custom Embeds" documents the blocked-embed contract other plugins build on: the iframe attributes, the placeholder, `LWCookie.acceptCategory()` / `openPreferences()` and the `lw_cookie_is_category_allowed` filter.

### Changed
- Development dependency `php-stubs/woocommerce-stubs` updated to 11.1 (PR #9).

## [1.7.5] - 2026-09-17

### Fixed
- **Translations entered in Polylang's Strings table could not be modified** — after saving, the page reloaded with the previous value and the edit was lost. `StringRegistry` registered every string through *both* APIs: `pll_register_string()` and the `wpml_register_single_string` action. Polylang ships a WPML compatibility layer that answers that action even when WPML is not installed, and it stores those strings under `md5( "$context | $name" )` while its native registrations are keyed by `md5( $string )` — so each of our strings appeared as two rows in the Strings table with identical source text. Saving the page submits both rows, both write the same translation entry, and the copy the admin had not edited (still carrying the old value) overwrote the one they had just changed. Registration now uses exactly one API, and the duplicates a previous version left in Polylang's WPML store are unregistered automatically on the next admin request.

## [1.7.4] - 2026-09-17

### Fixed
- **Polylang/WPML translations of the built-in banner strings had no effect on the frontend.** 1.7.0 made the built-in defaults follow the site language, but `Strings::resolve()` returned the text-domain-localized default *before* consulting the multilingual plugin whenever the stored option still equalled the built-in English default. On a multilingual site that is the permanent state — the Texts and Categories tabs are locked precisely so the source strings stay untouched — so every translation entered in Polylang's Strings table or WPML's String Translation for the banner title, banner message, Accept/Reject/Customize/Save labels and the four category names and descriptions was silently ignored. The multilingual plugin is now asked first and always wins; the localized default is only used when the plugin holds no translation for the string.
- **Strings with an empty stored default fell back to raw English on multilingual sites.** `Strings::get_or_default()` returned `pll__()`/WPML's answer unconditionally, and both echo the source string back when untranslated — so the Privacy Policy link, modal title, "(Required)" badge, Cookie/Provider/Purpose/Duration/Type column headers, the Manage Preferences and Delete All buttons and the blocked-embed message/button showed English instead of the bundled translation until a string translation was entered. They now fall back to the text-domain default.

## [1.7.3] - 2026-09-06

### Fixed
- The release package and the Composer/Packagist dist no longer ship tests, docs or development configuration (`.gitattributes` export-ignore plus unified release excludes)
- **Service Worker path resolution on subdirectory-core installs** (Bedrock/Radicle). `ServiceWorkerManager` resolved the public webroot with core's `get_home_path()`, which derives the path from `$_SERVER['SCRIPT_FILENAME']` and returns `/` whenever the entry point sits outside the core directory — every front-end request and every WP-CLI run on those installs. The per-request `file_exists()` check in the fallback registration therefore stat'd `/lw-cookie-sw.js`, emitting an `open_basedir` warning on every page view (reported: ~150k warnings/day, a 101 MB `error.log`). The webroot is now derived from the home/site URL path delta applied to `ABSPATH`, and falls back to `ABSPATH` on layouts it cannot resolve. Introduced in 1.7.0; consent blocking itself was unaffected.

### Changed
- The Service Worker fallback route no longer touches the filesystem when it registers on `init`. The URI check in `serve_sw()` gates the work instead — when the static file really is in the webroot, the web server answers before WordPress boots, so the callback never runs. Removes one `stat()` from every request.

## [1.7.2] - 2026-08-20

### Changed
- Tested up to WordPress 7.1.

## [1.7.1] - 2026-07-24

### Added
- **Blocked-embed placeholder** (lwplugins/lw-lms#18). When content blocking removed a blocked iframe's `src` (YouTube, Vimeo, Maps, etc.), the visitor was left with a bare, blank frame and no signal that consent was required — most visibly on LW LMS lesson pages, whose Vimeo videos rendered as a black box (the plugin is headless, so it never rendered the iframe itself; the gap was here in LW Cookie all along). `guard.js` now replaces a blocked iframe with a placeholder that explains the block and offers an "Accept & load content" button; clicking it grants exactly the category that embed needs and loads it in place. The message and button label are admin-editable (Texts → Blocked Content) and translatable, with a bundled Hungarian translation.

### Changed
- Granting consent — from the banner **or** the new placeholder — now restores already-blocked iframes in place via `__lwGuard.refresh()`, so loading an embed no longer depends on a full page reload.

## [1.7.0] - 2026-07-18

### Added
- **Banner preview mode** (issue #7): a "Preview banner on the site" button (General tab) opens the front-end with `?lw-cookie-preview=1`, which forces the banner visible for administrators — even before it is enabled or after they have already consented — so it can be reviewed and tuned.
- **"Hide the banner for logged-in users"** option (Advanced tab, default off) so the consent banner never pops up for administrators while they work (issue #7).
- The consent banner and floating button are now **hidden inside page-builder editor canvases** (Bricks `?bricks=run`, Elementor preview), so they no longer clutter the builder (issue #7).
- **The built-in default banner texts now follow the site language** (issue #7). The title, message, buttons and category names/descriptions were stored as literal English and rendered as-is; they are now text-domain-localized (with the bundled Hungarian translation) until the admin overrides them in the Texts tab.

### Fixed
- **Consent Service Worker now registers on subdirectory-core installs** (issue #5). `lw-cookie-sw.js` 404'd on Bedrock/Radicle: `serve_sw()` never overrode the query's 404 status, and `install()` wrote the file to (and `register_fallback()` checked) `ABSPATH` — the `wp/` core directory — instead of the public webroot the SW URL points to. It now sends `status_header( 200 )` and resolves the webroot via `get_home_path()`.
- **Google Consent Mode signals now reach GTM-only setups** (issue #6). `guard.js` only sent the consent update when a global `gtag()` existed, so on GTM-only sites (no gtag.js) it was never delivered and hits kept `npa=1` despite consent. Consent commands now go onto the `dataLayer` directly (with a `gtag` fallback), a GCM v2 default is set before GTM processes its queue, and a returning visitor's granted signal fires immediately instead of waiting for `DOMContentLoaded`.

### Changed
- Quality gates: **PHPStan level 5 and PHPUnit tests are now enforced in CI** alongside PHPCS; minimum PHP raised to **8.2**. Bumped `actions/checkout` to v7 (PR #4).

## [1.6.9] - 2026-05-03

### Fixed
- Privacy Policy link, preferences modal title, "(Required)" badge, Cookie/Provider/Purpose/Duration/Type column headers, and the Manage Cookie Preferences / Delete All Cookies buttons now register with Polylang/WPML even when the Texts tab field is blank — previously they only appeared after a value was saved
- Translations of the above fields are now stable: registration uses the literal English source (e.g. "Privacy Policy") so subsequent edits in Polylang/WPML persist instead of being orphaned by source-string drift between requests

## [1.6.8] - 2026-04-30

### Changed
- Added missing `'default' => []` to top-level `input_schema` of `lw-cookie/get-consent-stats` so it can be invoked without arguments via the Abilities API

## [1.6.7] - 2026-04-25

### Added
- Privacy Policy link text is now editable from the Texts tab and translatable via Polylang/WPML
- Cookie preferences modal: title, "(Required)" badge, and the Cookie/Provider/Purpose/Duration column headers are now editable and translatable
- Cookie declaration page (`[lw_cookie_declaration]`): "Manage Cookie Preferences" button, "Delete All Cookies" button, and the Cookie/Provider/Purpose/Duration/Type column headers are now editable and translatable
- Texts tab is now grouped into Banner / Buttons / Preferences Modal / Cookie Declaration Page sections, with placeholders showing the built-in default for each field

### Fixed
- Declared-cookie translations: cookie names containing characters that are not valid Polylang/WPML string identifiers (e.g. `wordpress_sec_*`, `wp-settings-1`) are now sanitized when building the registration key, so translations register and resolve consistently

## [1.6.6] - 2026-04-23

### Added
- Polylang, WPML, and TranslatePress integration — all admin-editable strings are registered for translation (banner texts, button labels, category names/descriptions, declared cookie provider/purpose/duration)
- Texts and Categories tabs lock source-text fields when a multilingual plugin is active, with a direct link to the matching translation UI and an "Unlock to edit source" button
- Inline lock-reason banner shown inside the disabled fieldset, naming the active multilingual plugin
- Necessary category name and description are now editable from the Categories tab
- Cookie list shown per category inside the Customize preferences modal (collapsible)
- `[lw_cookie_declaration]` category names and descriptions now go through the Polylang/WPML translation bridge
- Hungarian translation fully refreshed for the new strings
- New `banner_box_alignment` setting (Appearance → Floating Box Alignment): choose left or right for the floating box banner

### Changed
- Floating "box" banner layout now defaults to the bottom-right corner (was bottom-left)
- Floating Button settings moved from Advanced to Appearance (visual grouping)
- With the Floating Box layout, the floating button now automatically mirrors the banner alignment — `floating_button_pos` still applies to the Full-width Bar layout

### Fixed
- Floating button stays hidden while the consent banner is visible (CSS `.lw-cookie-hidden` now covers `.lw-cookie-floating-btn` too)
- Settings sanitizer now preserves the stored value for keys missing from the submitted form, so locked source strings are not reset to defaults when saving any other tab

## [1.6.5] - 2026-03-22

### Fixed
- Rename frontend CSS classes from `lw-cookie-banner` to `lw-cookie-notice` to prevent adblocker false positives

## [1.6.4] - 2026-03-22

### Added
- LW Site Manager integration - cookie consent abilities for AI agents
- `lw-cookie/get-options` ability - get cookie consent settings
- `lw-cookie/set-options` ability - update cookie consent settings
- `lw-cookie/get-consent-stats` ability - get consent statistics
- `lw-cookie/scan-cookies` ability - trigger cookie scan

## [1.6.3]

### Fixed
- Smarter autoloader fallback - supports root Composer dependency installs

## [1.6.2]

### Fixed
- Graceful error when autoloader is missing (shows admin notice instead of fatal error)

## [1.6.1]

### Added
- Inline fallback click handlers for cache-proof banner interaction

### Fixed
- Cookie banner buttons now work on LiteSpeed Cache servers (JS delay/defer bypassed inline config)

### Changed
- LiteSpeed exclusion patterns now cover lwCookieConfig inline script and lw-cookie prefix
- Added `data-no-lazy` attribute to prevent lazy loading of consent script

## [1.6.0]

### Added
- Service Worker for network-level request blocking
- MutationObserver for DOM element interception (script/iframe/img)
- `document.cookie` override to prevent tracking cookie writes
- Inline guard.js runs before any body element is parsed
- REST API endpoint for consent logging (replaces admin-ajax)
- Works with ANY full-page cache plugin (WP Rocket, LiteSpeed, Cloudflare, etc.)

### Changed
- Major: Complete rewrite to client-side blocking architecture (cache-proof)
- Google Consent Mode v2 always defaults to `denied` (cache-safe)
- Banner always rendered in HTML with hidden class (guard.js toggles visibility)

### Removed
- Server-side ScriptBlocker (replaced by client-side guard)
- Server-side ContentBlocker output buffering (replaced by MutationObserver and Service Worker)
- AJAX nonce for consent saving (nonces get cached - now uses REST with rate limiting)

## [1.5.2]

### Added
- Cache plugin compatibility layer for LiteSpeed Cache, WP Rocket, Cloudflare Rocket Loader, and PageSpeed

### Fixed
- Cookie banner buttons now work correctly with LiteSpeed Cache and WP Rocket (JS delay/defer compatibility)

## [1.5.1]

### Fixed
- Minor fix

## [1.5.0]

### Added
- Hash-based tab navigation on settings page
- New cookie-bite icon
- Updated ParentPage with SVG icon support from registry

## [1.4.9]

### Fixed
- Replace dashicons with inline SVG on floating button (dashicons not available on frontend)

## [1.4.8]

### Fixed
- Minor fix

## [1.4.7]

### Fixed
- Minor fix

## [1.4.6]

### Fixed
- Admin notice isolation for notices relocated by WordPress core JS

## [1.4.5]

### Changed
- Isolate third-party admin notices on LW plugin pages

## [1.4.4]

### Added
- Fresh POT file and Hungarian (hu_HU) translation

## [1.4.3]

### Added
- Plugin registry fetched from central GitHub JSON (no more per-plugin registry updates)

### Fixed
- Release ZIP now includes Composer autoloader for non-Composer installs
- Settings page now stays on the active tab after saving

## [1.4.1]

### Fixed
- "Accept & Load Content" button now properly saves consent and loads blocked iframes in-place
- Cookie banner now hides when accepting content via blocked content placeholder
- All blocked content of the same category loads when any placeholder is accepted

## [1.4.0]

### Added
- Google Consent Mode v2 now loads at `-PHP_INT_MAX` priority (before any other script)
- Meta Pixel (Facebook) consent API support - automatic revoke/grant calls
- `dataLayer.push` event for GTM triggers (`lw_cookie_consent_update`)
- WordPress filters for third-party plugin integration
- Script blocking override filter (`lw_cookie_should_block_script`)

## [1.3.5]

### Changed
- Scanner auto-enables all cookie categories during scan for complete detection

## [1.3.4]

### Added
- Deep scan using remote headless browser for better cookie detection

### Changed
- Scanner now combines local and remote scan results automatically

## [1.3.3]

### Added
- "Delete All Cookies" button in cookie declaration shortcode

### Fixed
- Preferences modal now always renders (floating button works after consent given)

## [1.3.2]

### Fixed
- ContentBlocker output buffer compatibility with AJAX and REST requests
- ContentBlocker now only processes HTML documents

## [1.3.1]

### Added
- Content Blocking - blocks YouTube, Vimeo, Google Maps, and other embeds until consent
- HTTP header cookie detection via `wp_remote_head()`

### Changed
- Scanner now includes random blog posts (not just pages)
- External content scan limit removed (scans all posts)
- Native WordPress admin style for scanner UI

## [1.3.0]

### Added
- Server-side Cookie Scanner - detects all cookies including HttpOnly
- LW Plugins Cookie Database API integration (2000+ cookies)
- Automatic cookie enrichment with provider, purpose, and duration
- REST API endpoints for scan results
- Multi-page scanning (home, WooCommerce cart/checkout, posts)

### Changed
- Modern scanner UI with networkidle detection

## [1.2.0]

### Added
- Hungarian (hu_HU) translation
- POT file for translations

## [1.1.0]

### Added
- Cookie Declaration admin tab for managing cookie list
- `[lw_cookie_declaration]` shortcode to display cookies on any page
- "Add Common Cookies" quick-add feature
- GDPR consent search by consent ID or IP address (CLI)
- GDPR consent deletion/erasure support (CLI)

### Changed
- Full GDPR compliance with cookie transparency

## [1.0.0]

### Added
- Initial release
- GDPR-compliant cookie consent banner
- 4 cookie categories (Necessary, Functional, Analytics, Marketing)
- Customizable appearance (position, layout, colors)
- Script blocking for known tracking scripts
- Google Consent Mode v2 support
- Consent logging with anonymized IP
- Floating button for consent changes
- Modern tabbed admin interface
- Full WP-CLI support for settings, stats, and export
