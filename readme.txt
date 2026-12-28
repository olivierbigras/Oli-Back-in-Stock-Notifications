=== Oli Back in Stock Notifications for WooCommerce ===
Contributors: bigrat95
Donate link: https://olivierbigras.com/
Tags: back in stock, woocommerce waitlist, restock alert, stock notifications, email alert
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 0.1.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Back in stock notifications for WooCommerce: a "Notify me" waitlist on out-of-stock products, with automatic restock alert emails.

== Description ==

**Oli Back in Stock Notifications for WooCommerce** lets shoppers join a waitlist when a product is out of stock, then emails them automatically when it is back in stock. Turn lost sales on sold-out products into restock alerts, without a paid extension.

When a simple product or a variation sells out, the plugin shows a "Notify me" form on the product page. Guests and logged-in customers can sign up with their email address. As soon as the product is back in stock, every waiting customer receives a back in stock email with a link to the product.

= Why add a back in stock waitlist? =

* Recover sales from out-of-stock products instead of losing visitors
* See which sold-out products customers are waiting for
* Send restock alert emails automatically, in batches, through WooCommerce emails
* Keep signups clean with double opt-in, a honeypot and rate limiting

= Features =

* **Notify me form** on out-of-stock simple products and on each out-of-stock variation
* **Out of stock notifier** that can also appear on products available on backorder (optional)
* Guest and logged-in customer signups
* Optional consent checkbox (GDPR / privacy)
* Optional double opt-in with a verification email
* Honeypot field and rate limiting to reduce spam signups
* **Automatic restock alert emails** when stock returns, sent in batches with Action Scheduler
* WooCommerce email templates (HTML and plain text) that you can customize under WooCommerce > Settings > Emails
* Optional custom email bodies with placeholders such as `{product_name}`, `{product_url}` and `{site_title}`
* Signup confirmation email and optional admin email on new signups
* One-click unsubscribe links with signed tokens
* **My Account** tab "Stock notifications" where customers manage their waitlist
* Admin waitlist: filter by status or product, search by email, CSV export, delete, manual notify and manual add
* Waitlist count column on the Products list
* Dashboard with signups, notifications sent, conversions from order attribution, most wanted products and longest waits
* Optional display of how many customers are waiting for a product
* Optional prompt on catalog pages that links to the product
* Shortcode `[oli_bis_notify_form]` and a block for the notify-me form
* Works with classic and block product templates
* Emails sent in the subscriber's language
* Optional import of a previous waitlist through the `oli_bis_legacy_map` filter (dry run available, source data is never deleted)
* Optional automatic cleanup of old sent notifications
* High-Performance Order Storage (HPOS) and cart/checkout blocks compatibility declared
* Privacy tools: personal data export and erasure for subscribers

This plugin does not phone home, track stores, or display upsells.

= Shortcode =

`[oli_bis_notify_form]` shows the form for the current product.

`[oli_bis_notify_form product_id="123"]` shows the form for a specific product.

To keep a previous shortcode tag working, map it with the `oli_bis_legacy_map` filter. Aliases are registered on `init`, so a filter in your theme's `functions.php` works. A tag already registered by another plugin is not overwritten:

`add_filter( 'oli_bis_legacy_map', function( $map ) { $map['shortcodes']['old_notify_form'] = 'oli_bis_notify_form'; return $map; } );`

== Installation ==

1. Install and activate WooCommerce.
2. Upload the plugin folder to `/wp-content/plugins/oli-back-in-stock-notifications`, or install it from Plugins > Add New.
3. Activate the plugin through the Plugins screen.
4. Keep out-of-stock products visible under WooCommerce > Settings > Products > Inventory, so shoppers can reach the product page and sign up.
5. Review the settings under WooCommerce > Settings > Stock Notifications.
6. Customize the emails under WooCommerce > Settings > Emails.

== Frequently Asked Questions ==

= How do back in stock notifications work? =

When a product or variation is out of stock, the product page shows a "Notify me" form. The customer enters an email address and joins the waitlist. When the stock status changes back to "in stock", the plugin queues the waiting subscribers and sends them a restock alert email in batches.

= Does it work with variable products? =

Yes. Each variation has its own waitlist, so a customer who wants a specific size or color is notified when that variation is back in stock.

= Can guests sign up? =

Yes. Guests can sign up with their email address. You can also require an account in the settings.

= Can I require email confirmation (double opt-in)? =

Yes. Enable double opt-in and subscribers receive a verification email before they are added to the active waitlist.

= Can customers unsubscribe? =

Yes. Confirmation and restock emails include a signed one-click unsubscribe link. Logged-in customers can also manage their requests from My Account > Stock notifications.

= Can I see who is waiting for a product? =

Yes. The admin waitlist lists every subscription with its product, status and date. You can filter, search, export to CSV, delete entries or send a notification manually. The Products list also shows a waitlist count for each product.

= Does it support High-Performance Order Storage (HPOS)? =

Yes. Compatibility with HPOS and with the cart and checkout blocks is declared.

= Will it keep data from an existing waitlist plugin? =

Yes. Use the `oli_bis_legacy_map` filter to list old option keys, post metas, shortcodes and optional table suffixes. The map is empty by default. The Stock dashboard then offers a dry-run import and an import of subscribers. The import is idempotent (email + product + variation). Source rows, options and metas are never deleted.

= Does the plugin delete its data on uninstall? =

Only if you enable "Delete data on uninstall" in the settings. Otherwise subscriptions and stats are kept.

== Changelog ==

= 0.1.4 =
* Tested up to WordPress 7.2 and WooCommerce 11.4.
* Database queries now pass table and column names through `$wpdb->prepare()` identifier placeholders.
* Readme rewritten for WordPress.org.

= 0.1.3 =
* Shortcode aliases from `oli_bis_legacy_map` are registered on `init` so a theme filter is honored; existing tags are not overwritten.
* `{site_name}` is an alias of `{site_title}` in email templates.
* Distributable ZIP excludes development files (tests, CI, Composer, package manifests, internal Markdown).

= 0.1.2 =
* Generic, empty-by-default legacy map (`oli_bis_legacy_map`) for options, metas, and shortcodes.
* Removed built-in third-party shortcode aliases and hardcoded importer keys.
* Existing imported subscriptions keep working.

= 0.1.1 =
* Subscriber import from a previous waitlist table (dry-run, idempotent, source data kept).
* Optional shortcode alias support.
* Custom email bodies and auto-cleanup of sent notifications.

= 0.1.0 =
* Initial release.

== Upgrade Notice ==

= 0.1.4 =
Declares compatibility with WordPress 7.2 and prepares database queries with identifier placeholders.

= 0.1.3 =
Shortcode aliases from a theme filter now register on init. Email templates accept {site_name} as an alias of {site_title}.

= 0.1.2 =
Replaces bundled third-party importer keys with a documented, empty `oli_bis_legacy_map` filter. Already imported subscribers are unchanged.

= 0.1.1 =
Adds a safe importer for a previous waitlist table so you can switch plugins without losing subscribers.

= 0.1.0 =
Initial public version.
