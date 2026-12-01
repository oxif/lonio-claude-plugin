# Lonio

Lonio connects Claude to the one Lonio store you sign in to, so you can do day-to-day store work in plain language.

## What you can do

- Storefront content: pages, blocks, widgets, menus, blog posts and blog categories.
- Catalog: product content and merchandising, categories, brands, collections, attributes, attribute sets and barcodes. Prices, costs, stock and tax can be read but are changed only in the Lonio dashboard.
- Inventory: read stock levels, stock history, warehouses, locations and stocktakes.
- Sales: read orders, invoices, shipments, refunds and transactions.
- Marketing: read discounts and coupons, manage store search rules, prepare newsletter templates, segments and draft campaigns, and read newsletter and commerce analytics.
- Purchasing: read suppliers, purchase requests, purchase orders, receipts, supplier returns, bills and reorder suggestions.
- Reservations: resources, availability, bookings, blackouts, maintenance and housekeeping tasks.
- Reports: sales, accounting and reservation reports.

## What the plugin contains

- One remote MCP server, `https://mcp.lonio.io/mcp`. You sign in with your Lonio dashboard account, and every call runs with your own permissions.
- One skill, `get-started`, that explains how to find a record, preview a change and undo one.

The plugin has no hooks, commands, scripts or local programs. It sends data only to the Lonio MCP server above and stores nothing itself.

## Requirements

- An existing Lonio store on a plan that includes AI app access, and a dashboard account for that store.
- AI app access switched on for your account in the Lonio dashboard.

## Limits

- Customer personal data (names, emails, phone numbers, addresses) is never returned.
- No tool emails anyone itself, sends a newsletter or creates sales orders, and purchasing documents can only be read.
- Most changes are recorded and can be undone. Publishing a page or blog post makes it visible on the store's public storefront.

## Privacy and support

- Privacy policy: https://www.lonio.io/en-gb/privacy-policy
- Terms: https://www.lonio.io/en-gb/terms-conditions
- Support: https://www.lonio.io/en-gb/contact or support@oxif.com

## License

Apache License 2.0. See `LICENSE`.
