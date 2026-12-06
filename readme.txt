=== HDWebmobile Order Export ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: order export, csv export, export orders, order report, spreadsheet
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Export orders to a CSV file you can open in any spreadsheet, filtered by date range and order status, built on the export tools WooCommerce ships.

== Description ==

HDWebmobile Order Export adds a simple "Order Export" screen where you pick a date range and one or more order statuses, then download a CSV with order ID, customer details, addresses, items, totals, and coupon codes -- ready for accounting, shipping, or any spreadsheet workflow.

= Key Features =
* Filter by date range and/or one or more order statuses before exporting
* One-click CSV download -- no file is ever written to the server, the export streams directly to your browser
* Every order fetched through WooCommerce's own order-query API -- no raw SQL anywhere in this plugin
* Every exported cell escaped through WooCommerce core's own CSV exporter class -- closes the formula-injection class by construction
* Order status filter is validated against WooCommerce's own registered statuses -- no request parameter ever reaches a query unvalidated
* Zero configuration -- no settings to save, nothing persisted in the database

= Technical & Security Highlights =
* **Built on WooCommerce APIs.** Orders are read through the WooCommerce order API, so exports work with High-Performance Order Storage.
* **Spreadsheet-safe CSV.** Files are written with WooCommerce's own CSV exporter, which protects cells from being run as spreadsheet formulas.
* **Only shop managers can export.**

= Columns included =
Order ID, Order Number, Date, Status, Customer Name, Email, Phone, Billing Address, Shipping Address, Payment Method, Items, Item Count, Subtotal, Shipping, Tax, Discount, Order Total, Coupon(s).

= Scope & Limitations =
* Fixed column set in this version -- no column picker
* Single-request export, not a background/batch job -- suited to date-range-scoped exports rather than exporting an entire multi-year order history in one click
* CSV format only, no XLSX

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-order-export/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-order-export/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-order-export` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to WooCommerce > HDWebmobile > Order Export -- no configuration needed.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It exports orders placed through either Checkout and does not change the Checkout itself.

= Will it work with my theme? =
Yes. Everything happens in wp-admin, so your theme makes no difference.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Open the Order Export tab =
WooCommerce > HDWebmobile > Order Export (Screenshot 1).

= 2. Choose your filters =
Pick a from/to date (leave either blank for an open-ended range) and check any order statuses you want included (Screenshot 2). Leave every status unchecked to export all of them.

= 3. Download =
Click "Download CSV" -- the file downloads immediately, nothing is saved on the server (Screenshot 3).

== Screenshots ==

1. The Order Export tab under WooCommerce > HDWebmobile.
2. The date-range and status filters.
3. A downloaded export opened in a spreadsheet.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: date-range and status-filtered CSV export, built on WooCommerce's own order-query and CSV-exporter classes, zero configuration.
