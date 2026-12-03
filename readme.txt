=== HDWebmobile Order Export ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: woocommerce, order export, csv export, orders, export
Requires at least: 6.9
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Export WooCommerce orders to CSV, filtered by date range and status -- built entirely on WooCommerce's own query and export classes.

== Description ==

HDWebmobile Order Export adds a simple "Order Export" screen where you pick a date range and one or more order statuses, then download a CSV with order ID, customer details, addresses, items, totals, and coupon codes -- ready for accounting, shipping, or any spreadsheet workflow.

Two vulnerability classes are common in order-export tools: SQL injection, caused by a request parameter (such as a sort direction) concatenated straight into a raw query, and CSV/formula injection, where an exported cell value starting with `=`, `+`, `-`, or `@` executes as a formula when the file is opened in Excel or Sheets. This plugin closes both by construction rather than by bolted-on sanitization: every order is fetched through WooCommerce's own `wc_get_orders()` (never a raw SQL string), and every CSV cell is written through WooCommerce core's own `WC_CSV_Exporter` base class, which already implements the OWASP-recommended formula-injection escaping -- this plugin reuses WooCommerce's own trusted, already-audited code instead of writing a new CSV writer from scratch.

= Key Features =
* Filter by date range and/or one or more order statuses before exporting
* One-click CSV download -- no file is ever written to the server, the export streams directly to your browser
* Every order fetched through WooCommerce's own order-query API -- no raw SQL anywhere in this plugin
* Every exported cell escaped through WooCommerce core's own CSV exporter class -- closes the formula-injection class by construction
* Order status filter is validated against WooCommerce's own registered statuses -- no request parameter ever reaches a query unvalidated
* Zero configuration -- no settings to save, nothing persisted in the database

= Columns included =
Order ID, Order Number, Date, Status, Customer Name, Email, Phone, Billing Address, Shipping Address, Payment Method, Items, Item Count, Subtotal, Shipping, Tax, Discount, Order Total, Coupon(s).

= Limitations (please read before installing) =
* Fixed column set in this version -- no column picker
* Single-request export, not a background/batch job -- suited to date-range-scoped exports rather than exporting an entire multi-year order history in one click
* CSV format only, no XLSX

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-order-export/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-order-export/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum. To find out quickly when an update breaks your checkout, there is also [Store Guardian](https://hdwebmobile.com/plugins/hdwebmobile-store-guardian/), a paid plugin that places a test order every hour.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-order-export` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to WooCommerce > HDWebmobile > Order Export -- no configuration needed.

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

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: date-range and status-filtered CSV export, built on WooCommerce's own order-query and CSV-exporter classes, zero configuration.
