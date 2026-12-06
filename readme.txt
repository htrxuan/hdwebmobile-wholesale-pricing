=== HDWebmobile Wholesale Pricing ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: wholesale, b2b, wholesale pricing, trade pricing, wholesale role
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Role-based wholesale prices with an application form for trade customers. The wholesale role is only ever granted after an admin approves it.

== Description ==

HDWebmobile Wholesale Pricing gives your trade customers their own pricing. Set a wholesale price on each product's "Product data" panel, or a single store-wide percentage discount. Logged-in customers who hold the **Wholesale Customer** role automatically see wholesale prices everywhere -- shop, product page, cart and checkout. Everyone else sees your normal retail prices.

Customers ask for wholesale access through an application form (on the My Account dashboard, or the `[hdws_apply]` shortcode). You review applications on one screen and approve or reject each one.

= Key Features =
* Per-product wholesale price, or a store-wide percentage discount as a fallback
* Wholesale prices apply consistently across shop, product, cart and checkout
* Customer application form on My Account and via `[hdws_apply]`
* One-screen review queue: Approve grants the role, Reject removes it
* The Wholesale Customer role is a plain customer-level role with no admin power

= Technical & Security Highlights =
* **Approval required.** The application form only creates a pending request. The Wholesale Customer role is given only when a shop manager approves it.
* **A harmless role.** Wholesale Customers have the same permissions as normal customers.
* **Prices by role only.** Wholesale prices are shown only to approved users, checked on your server.
* **Block and classic Checkout.** Wholesale prices are WooCommerce product prices for approved users, so the block-based and the classic Cart and Checkout show them the same way.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* One wholesale price per product (or the global percentage) -- no per-customer or per-quantity price tiers in this version
* Wholesale pricing follows the account, not a "wholesale mode" toggle -- a wholesale customer always sees wholesale prices while logged in
* Approval is manual; there is no automatic approval rule

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-wholesale-pricing/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-wholesale-pricing/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-wholesale-pricing` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Wholesale Pricing** to set a store-wide discount and review applications. Set per-product wholesale prices on each product's "Product data" panel.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Wholesale prices are WooCommerce product prices for approved users, so the block-based and the classic Cart and Checkout show them the same way.

= Will it work with my theme? =
Prices appear wherever your theme shows WooCommerce prices. The application form is placed with a shortcode.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Set wholesale prices =
On a product's "Product data" panel (Pricing section) enter a "Wholesale price", or set a store-wide percentage on the Wholesale Pricing tab to cover every product that has no specific wholesale price.

= 2. Customers apply =
A logged-in customer submits the application form on their My Account dashboard (or wherever you place `[hdws_apply]`).

= 3. You approve =
On **WooCommerce > HDWebmobile > Wholesale Pricing**, click Approve next to an application. That customer now holds the Wholesale Customer role and sees wholesale prices while logged in.

== Screenshots ==

1. The Wholesale Pricing tab: store-wide discount and the pending-applications queue.
2. The wholesale price field on the Product data panel.
3. The customer application form on My Account.

== Changelog ==

= 1.0.0 =
* Initial release: role-based wholesale pricing, per-product price or global percentage, a gated application/approval workflow where the wholesale role is granted only by an admin.
