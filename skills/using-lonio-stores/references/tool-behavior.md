# How Lonio tools behave

## Contents

- [Kinds of tools](#kinds-of-tools)
- [Read tools](#read-tools)
- [Search and filters per read tool](#search-and-filters-per-read-tool)
- [Write tools](#write-tools)
- [Dry run](#dry-run)
- [Idempotency key](#idempotency-key)
- [Expected version](#expected-version)
- [Replace or merge](#replace-or-merge)
- [Delete tools](#delete-tools)
- [Action tools](#action-tools)
- [Report and lookup tools](#report-and-lookup-tools)
- [What every change leaves behind](#what-every-change-leaves-behind)
- [Example: a safe update](#example-a-safe-update)

## Kinds of tools

| Kind | Name pattern | Takes | Returns |
|---|---|---|---|
| Read | `*_read` | `id`, or `per_page`, `page`, `search`, `filters` | one record, or `data` + `meta` |
| Create | `*_create` | the fields, `dry_run`, `idempotency_key` | `ok`, `id`, `revision_no` |
| Update | `*_update` | `id`, the fields, `expected_version`, `dry_run`, `idempotency_key` | `ok`, `id`, `revision_no` |
| Delete | `*_delete` | `id`, `expected_version` | `ok`, `id`, `revision_no`, `recoverable` |
| Action | named for the action, for example `catalog_category_move` | `id`, the action's fields, `idempotency_key` | `ok`, `id`, usually `revision_no` |
| Report or lookup | `reports_*`, `settings_reference_read` and other summaries | the tool's own inputs | the tool's own shape |
| History | `revision_*` | see `undoing-lonio-changes` | see `undoing-lonio-changes` |

Some update tools that change one part of a record (for example a product's prices) are write tools and follow the write rules below.

## Read tools

Inputs:

| Field | Type | Rules |
|---|---|---|
| `id` | string | Optional. Returns that one record in full. |
| `per_page` | integer | 1 to 100. Default 20. A larger value is cut to 100. List mode only. |
| `page` | integer | 1 or more. Default 1. List mode only. Currently has no effect: you always get page 1. |
| `search` | string | Only on tools that name search columns. Contains-match on those columns. |
| `filters` | object | Only on tools that name filters. Exact match. Empty values are ignored. |

Behavior:

- With `id`: the record is looked up and the "view" permission is checked on it. Unknown ID: `not_found` ("Resource not found.").
- Without `id`: the "view any" permission is checked. The list is ordered newest first (by creation time, then by ID).
- A `status` filter means published or enabled: `true` or `false`. Other filters take the value as the tool describes it.
- Several filters combine with AND. Search columns combine with OR. Search ignores upper and lower case.
- A `search` or filter the tool does not declare is ignored without an error, and the list comes back unfiltered.
- List records are short. Read one record by `id` for the full details.
- Locale IDs come back as numbers, for example `"locales": [1]`. Write tools take them as strings: `["1"]`. Numbers give `validation_failed`.
- Output in list mode:

| Field | Type | Value |
|---|---|---|
| `data` | array of objects | one item, in the `data[]` table |
| `meta.total` | number | `57` |
| `meta.per_page` | number | `20` |
| `meta.current_page` | number | `1` |
| `meta.last_page` | number | `3` |

`data[]`, one row per item:

| `id` (string) | `updated_at` (string) |
|---|---|
| `…` | `2026-11-30T09:15:00+00:00` |

- `page` currently has no effect on these tools: `meta.current_page` stays 1 whatever you ask for. Do not loop over pages. Raise `per_page` to 100, narrow the list with `search` or `filters`, and tell the user when `meta.total` is larger than what you read. `Lonio:settings_reference_read` is an exception: its `page` works.
- Read tools never change anything and are not limited by the change limit.

## Search and filters per read tool

Names stored as translated attributes cannot be searched. Where a tool has no search, list and match names yourself.

| Tool | `search` looks in | `filters` |
|---|---|---|
| `content_page_read` | title | status |
| `content_block_read` | title | status |
| `content_widget_read` | title | status |
| `content_menu_read` | none | status |
| `content_blog_post_read` | none | status |
| `content_blog_category_read` | none | status |
| `catalog_product_read` | SKU | status, type, visibility |
| `catalog_category_read`, `catalog_brand_read`, `catalog_collection_read` | none | status |
| `catalog_barcode_read` | barcode | product_id, pattern_id |
| `catalog_barcode_pattern_read` | template | type |
| `catalog_product_attribute_read` | code, name | is_system, is_filterable |
| `catalog_attribute_set_read` | code, name | none |
| `insights_orders_read` | order number, external reference | state, status_id, source, point_id |
| `insights_inventory_read` | none | none |
| `inventory_history_read` | none | type, stock_id |
| `inventory_location_read` | name, code | source_id, default, status |
| `inventory_source_read` | name, code | default |
| `inventory_stocktake_read` | none | state, location_id |
| `sales_invoice_read`, `sales_refund_read` | number | order_id, state |
| `sales_shipment_read` | number | order_id, status |
| `sales_transaction_read` | none | order_id, invoice_id, driver |
| `settings_shipping_method_read` | code, name | active, type |
| `marketing_discount_read` | name, coupon code | family, trigger_type, status |
| `marketing_search_rule_read` | name, query | type, enabled |
| `marketing_newsletter_template_read` | name, subject | channel, status, campaign_id |
| `marketing_newsletter_segment_read` | name, slug | status, audience_id |
| `marketing_newsletter_campaign_read` | name, code | status, type, channel |
| `marketing_newsletter_event_read` | name, code | status, campaign_id |
| `purchase_supplier_read` | first name, last name, email | none |
| `purchase_product_sourcing_read` | none | product_id, supplier_id |
| `purchase_request_read`, `purchase_order_read` | number | state, supplier_id |
| `purchase_receipt_read`, `purchase_return_read`, `purchase_refund_read` | number | order_id, state |
| `purchase_bill_read` | number, reference | order_id, supplier_id, state |
| `reservation_resource_read` | name | type, status, group_id, active |
| `reservation_booking_read` | booking number | status, resource_id, booking_kind |
| `reservation_task_read` | description | resource_id, event_id, type_id, status |
| `reservation_task_type_read` | name | status |
| `reservation_maintenance_read`, `reservation_blackout_read` | none | resource_id, status |

Any other read tool names its own search columns and filters in its input schema.

## Write tools

A write tool runs these checks in this order. The first failing check decides the answer.

1. Change limit. Too many changes in the last minute: `rate_limited`.
2. Declared fields. Any field the tool does not declare: `validation_failed`, with "This tool does not take this field." under that field's path. Nested objects are checked too. `correlation_id` is always allowed.
3. The record (updates). Unknown `id`: `not_found`.
4. Permission. Missing permission: `forbidden`.
5. `expected_version` (updates). Changed since your read: `conflict`.
6. `dry_run`. Returns a preview and stops. See [Dry run](#dry-run).
7. `idempotency_key`. A known key returns the stored first result. See [Idempotency key](#idempotency-key).
8. Validation, with the same rules as the dashboard form, then the save, then the revision. All in one transaction: when anything fails, nothing is saved.

Validation runs the store's own form rules: required fields, types, lengths, uniqueness, allowed values and cross-field checks. Messages are the dashboard's messages.

The save goes through the same code as the dashboard. Search indexing, events and store automations follow as for a dashboard edit.

## Dry run

- Field: `dry_run` (boolean). Only on create and update tools.
- It runs steps 1 to 5 and validation, then returns without saving. No revision is recorded and the `idempotency_key` is not used up.
- A dry run counts toward the change limit.
- Output:

| Field | Type | Value |
|---|---|---|
| `ok` | boolean | `true` |
| `dry_run` | boolean | `true` |
| `valid` | boolean | `true` |
| `operation` | string | `update` |
| `would_write.title` | string | `About us` |
| `would_write.content_heading` | string | `About us` |
| `would_write.status` | boolean | `true` |
| `id` | string | `<record id>` |
| `changed.title.from` | string | `About` |
| `changed.title.to` | string | `About us` |

- `would_write` is the payload after validation, as the save would receive it. It can contain values the form added, such as defaults.
- `id` and `changed` appear only for updates.
- `changed` compares simple fields of the record with the new values. It skips lists and objects. It can list a field whose value only looks different, such as a date in another format or `0` against `false`.
- When the preview is invalid you get the same `validation_failed` error as the real call.
- Delete tools have no dry run, and action tools refuse it. See below.

## Idempotency key

- Field: `idempotency_key` (string, up to 255 characters). Optional. On create, update and action tools.
- Use a new unique value for each intended change, for example a UUID.
- First call: the change is made and its result is stored under the key.
- Same key, same payload: the stored result is returned with `idempotent_replay: true`. Nothing is changed again. The result is returned as first stored, even if the record changed or was deleted since; read the record to see its current state.
- Same key, different payload: `conflict` with "idempotency_key was already used with a different request."
- The payload comparison ignores `idempotency_key`, `correlation_id`, `dry_run` and `expected_version`.
- Write tools check keys across the whole store, for every user and tool. Action tools check keys per user and per tool.
- An action call with a key that is still running gives `conflict` with "A call with this idempotency_key is still running. Retry in a moment." and `retryable: true`. Wait a moment and retry with the same key.
- A failed call stores nothing under the key.
- Order matters on retries of updates: `expected_version` is checked before the key. A retry of an update that already succeeded returns `conflict` about the version, not a replay. Read the record: the change may already be there.

## Expected version

- Field: `expected_version` (string). Optional. On update, delete and `revision_restore`.
- Send the record's `updated_at` exactly as the read returned it, for example `2026-11-30T09:15:00+00:00`.
- If the record changed since then, from any source (dashboard, another user, another tool), the call returns `conflict`: "The resource was modified since you last read it (expected_version mismatch). Re-read it and retry."
- Without it, no check is made and the newer change may be overwritten. Always send it.
- On `conflict`: read the record again, tell the user what changed, and ask before trying again.

## Replace or merge

Each update tool's description says which style it uses.

| Description says | Meaning | How to call |
|---|---|---|
| "Required fields must always be sent" or "Replaces …" | The editable fields are replaced. A missing optional field can be cleared. | Read first. Send every editable field with its current value, changing only what the user asked. |
| "Fields that are not sent keep their values" | Only the sent fields change. | Send only the fields to change. |
| "… replaces the old one", "send every … to keep" | The list is replaced as a whole. | Send the complete list. An empty list removes every entry. |

## Delete tools

- Inputs: `id` (required) and `expected_version` (optional).
- **No dry run.** A delete tool ignores `dry_run`. A call with `dry_run: true` deletes the record. Never use it to preview a delete.
- **No idempotency key.** Do not retry a delete blindly. If the result is unknown, read the record: `not_found` means it is gone.
- Before the call: read the record, show the user what will be deleted and what depends on it, and get a clear yes.
- The record's full state is saved before the delete. Output:

| Field | Type | Value |
|---|---|---|
| `ok` | boolean | `true` |
| `id` | string | `<deleted id>` |
| `revision_no` | number | `7` |
| `recoverable` | boolean | `true` |

- Keep `id`. `Lonio:revision_restore_deleted` takes it to recreate the record with a new ID. History of the old ID can no longer be listed.
- A delete removes the record from the storefront and search at once. References from other records (menu items, product assignments) are not recreated by a later restore.
- A delete can be refused by the store's rules with `validation_failed` or a business code. Explain the message.
- Products have no delete tool.

## Action tools

- Inputs: `id` (required), the action's fields, `idempotency_key` (optional).
- `dry_run` is refused: `dry_run_unsupported` ("This tool cannot preview an action. Call it without dry_run."). Confirm with the user first.
- Unknown `id`: `not_found`. Missing permission: `forbidden`.
- Output: `ok`, `id`, and `revision_no` when the action records a revision; `idempotent_replay: true` on a replay.
- Actions that record no revision are still written to the store's activity log. They cannot be rolled back with `Lonio:revision_restore`.
- An action recorded as a revision may still not be reversible by a rollback, because a rollback only re-applies what the update tool accepts. See `undoing-lonio-changes`.

## Report and lookup tools

- They only read. They take their own inputs, validated strictly; a wrong input gives `validation_failed`.
- Their permission check uses the area they read: no permission gives `forbidden`.
- A very large request can give `timeout`. Ask for a shorter range or a smaller page.
- One exception changes something outside the record data: each `Lonio:reports_accounting_read` call is written to the store's accounting audit log.

## What every change leaves behind

- A revision with a number, the user as author and the time. See `undoing-lonio-changes`.
- An entry in the store's activity log with the user as author and the connected app's ID.
- The request is kept with the revision, with sensitive fields such as email, phone, address, notes and secrets removed.

## Example: a safe update

The user asks to publish the page "About us".

1. `Lonio:content_page_read` with `{"search": "About us"}`. One match. Then read it by `id` to get `title`, `meta_title`, `content`, `locales` and `updated_at`. The page read does not return `content_heading` or `meta_robots`.
2. Dry run with every editable field, `status` changed, everything else unchanged. For `content_heading` and `meta_robots`, send your best guess: when a guess differs from the stored value, `changed` lists that field with the stored value under `from`. Put those stored values into the real call. A field missing from `changed` already matches. Send `locales` as strings.

| Field | Type | Value |
|---|---|---|
| `id` | string | `<page id>` |
| `title` | string | `About us` |
| `content_heading` | string | `About us` |
| `meta_robots` | string | `INDEX, FOLLOW` |
| `status` | boolean | `true` |
| `locales` | array of string | `1` |
| `content` | string | `<the content string exactly as read>` |
| `meta_title` | string | `About us` |
| `expected_version` | string | `2026-11-30T09:15:00+00:00` |
| `dry_run` | boolean | `true` |

3. Show the preview and say the page will be public. Wait for a yes.
4. Send the same payload without `dry_run` and with `"idempotency_key": "<new UUID>"`.
5. Report: the page is published, revision 5, and it can be rolled back with `undoing-lonio-changes`.

The page fields and rules are covered in `editing-lonio-storefront-content`.
