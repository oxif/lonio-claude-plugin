# Connection, availability and permissions

## Contents

- [How a user connects](#how-a-user-connects)
- [Sign-in conditions and messages](#sign-in-conditions-and-messages)
- [While connected](#while-connected)
- [Which tools a store offers](#which-tools-a-store-offers)
- [Tools that are on until switched off](#tools-that-are-on-until-switched-off)
- [Tools that need a store feature](#tools-that-need-a-store-feature)
- [Permissions](#permissions)
- [Access tokens](#access-tokens)
- [Troubleshooting for the user](#troubleshooting-for-the-user)

## How a user connects

- The user adds the Lonio connector and signs in with their Lonio dashboard account (email address and password) for one store.
- If the store uses two-factor sign-in and the user has set it up, a code from the authenticator app is asked for. A recovery code also works and is used up.
- One connection works on one store: the store the user signed in to. To work on another store, the user connects again and signs in to that store.
- Every call then runs as that user. Claude never acts as an administrator. It can do only what the user may do in the dashboard.

## Sign-in conditions and messages

These are the messages the user sees during sign-in, and what they mean.

| Message | Meaning | What the user does |
|---|---|---|
| "AI assistant access is not turned on for this store." | AI access is not turned on for this store. | AI access must be turned on for the store before anyone can connect. |
| "This account cannot manage the store." | The account may not use the store dashboard. | Use an account that has dashboard access. |
| "Verify your email address before you connect an AI app." | The account's email address is not verified. | Verify the email address, then connect again. |
| "Turn on AI app access for your account in the dashboard first." | The user has not switched on AI app access for their own account. | Turn it on in the dashboard, then connect again. |
| "Your AI app access is being updated. Please try again in a moment." | Access for this user is being switched on or off right now. | Wait the few seconds shown, then try again. |
| "These credentials do not match our records." | Wrong email address or password. | Try again. |
| "Too many sign-in attempts. Please try again in N seconds." | Five failed attempts from one place, or twenty for one account within 15 minutes. | Wait, then try again. |
| "The code is not valid." | Wrong two-factor or recovery code. | Enter a fresh code. |
| "Too many attempts. Please try again in N seconds." | Too many wrong codes. | Wait, then try again. |
| "This sign-in has expired. Start connecting again from your AI app." | The two-factor step timed out or was used up. | Start connecting again. |

## While connected

Each request checks again that:

- the sign-in is valid and belongs to this store;
- the user still exists and the email address is still verified;
- AI app access is still on for the user;
- the connection was not cut.

If any check fails, the request is refused before a tool runs. Claude sees a connection or authorization failure, not a Lonio error code. Tell the user to reconnect.

AI app access can be turned off by the user, or by a store admin for any user. Turning it off cuts that user's existing connections. After it is turned on again, the user must connect again.

## Which tools a store offers

- A store admin chooses on the store's MCP page in the dashboard which tools, resources and prompts are on. Only admins can change this.
- A tool that is off does not appear in Claude's tool list.
- The switches apply to the whole store and every connected user.
- A tool can also be missing because the store lacks the feature it needs (see below).
- The tool list is read when the connection starts. If an admin changes the switches during a conversation, a tool can disappear or appear. If a call fails because the tool no longer exists, tell the user.
- `Lonio:revision_restore` and `Lonio:revision_restore_deleted` work only for record types whose update tool (for a rollback) or create tool (for a recreate) is on. Otherwise they return `forbidden` with "The tool that makes this change is switched off for this store."

## Tools that are on until switched off

Every tool not in this list is off until an admin switches it on.

| Area | Tools |
|---|---|
| Content reads | `content_page_read`, `content_block_read`, `content_widget_read`, `content_menu_read`, `content_blog_post_read`, `content_blog_category_read` |
| Content writes | `content_page_create`, `content_page_update`, `content_block_create`, `content_block_update`, `content_widget_create`, `content_widget_update`, `content_menu_create`, `content_menu_update`, `content_blog_post_create`, `content_blog_post_update`, `content_blog_category_create`, `content_blog_category_update` |
| Content deletes | `content_page_delete`, `content_block_delete`, `content_widget_delete`, `content_menu_delete`, `content_blog_post_delete`, `content_blog_category_delete` |
| Catalog reads | `catalog_product_read`, `catalog_category_read`, `catalog_brand_read`, `catalog_collection_read` |
| Catalog writes | `catalog_product_create`, `catalog_product_update`, `catalog_category_create`, `catalog_category_update`, `catalog_brand_create`, `catalog_brand_update`, `catalog_collection_create`, `catalog_collection_update` |
| Catalog deletes | `catalog_category_delete`, `catalog_brand_delete`, `catalog_collection_delete` |
| Overviews | `insights_orders_read`, `insights_inventory_read` |
| History | `revision_list`, `revision_diff`, `revision_restore`, `revision_restore_deleted` |
| Resource and prompt | the product schema resource, the `content_authoring` prompt |

Examples of tools that are off until switched on: `settings_reference_read`, all report tools, barcodes, attributes and attribute sets, product merchandising, category move and till order, inventory, sales documents, promotions, newsletters, purchasing and reservations.

## Tools that need a store feature

| Feature | Tools |
|---|---|
| Reservations | every `reservation_*` tool and `reports_reservation_read` |
| Accounting | `reports_accounting_read` |
| Reviews | every `marketing_review_*` tool |

Without the feature, the tool is not offered even when its switch is on.

## Permissions

- Every call is checked against the user's dashboard permissions for that kind of record and that action: view one, list, create, update, delete, or a named action.
- Listing needs the "view any" permission. Reading one record needs "view" on that record.
- History tools use the record's own permissions: listing and comparing need "view", a rollback needs "update", recreating needs "create".
- A missing permission gives `forbidden`. The message is usually "This action is unauthorized." or a message from the store's own rules.
- Do not retry a `forbidden` call. Tell the user which action was refused. A store admin can change the user's role in the dashboard.
- Managing AI access itself (tool switches, other users' access, access tokens) is for store admins only and happens in the dashboard.

## Access tokens

Some setups connect to the store's own address with an access token instead of signing in. A store admin creates the token in the dashboard for a user.

- A token carries the areas it may use. By default a new token can only read.
- Ordinary dashboard login tokens are refused. A token must be made for AI access.
- The permission check above still applies. The token's areas are checked in addition.
- A missing area gives `forbidden` with "This MCP token lacks the mcp:<area> ability." The user needs a token with that area.

| Area value | Covers |
|---|---|
| `mcp:content.read`, `mcp:content.write` | pages, blocks, widgets, menus, blog |
| `mcp:catalog.read`, `mcp:catalog.write` | products, categories, brands, collections, barcodes, attributes, search merchandising rules |
| `mcp:insights.read` | order and stock overviews, order statuses |
| `mcp:inventory.read`, `mcp:inventory.write` | warehouses, sources, stock, stocktakes |
| `mcp:sales.read`, `mcp:sales.write` | invoices, shipments, refunds, transactions, return requests, carts |
| `mcp:marketing.read`, `mcp:marketing.write` | discounts, newsletters, reviews, shop activity |
| `mcp:purchase.read`, `mcp:purchase.write` | suppliers and purchasing documents |
| `mcp:reservation.read`, `mcp:reservation.write` | resources, bookings, tasks, maintenance, blackouts |
| `mcp:settings.read`, `mcp:settings.write` | currencies, countries, states, units, taxes, payment methods, shipping methods |
| `mcp:accounting.read` | financial statements |

## Troubleshooting for the user

| Symptom | Likely cause | Next step |
|---|---|---|
| No Lonio tools at all | Not connected, or the connection was cut | Reconnect the Lonio connector. |
| One tool missing | Switched off, or the store lacks the feature | Ask a store admin to switch it on on the MCP page. |
| `forbidden` on a call | The user's role lacks that permission | Ask a store admin, or do it in the dashboard. |
| Restore says the tool is switched off | The type's update or create tool is off | Ask a store admin to switch that tool on. |
| Requests refused after working before | AI app access was turned off, or the email is no longer verified | Turn access on again in the dashboard and reconnect. |
