# Lonio:settings_reference_read

## Contents

- [What it does](#what-it-does)
- [Inputs](#inputs)
- [Output](#output)
- [Fields per type](#fields-per-type)
- [Where the IDs are used](#where-the-ids-are-used)
- [Examples](#examples)
- [Errors](#errors)

## What it does

Lists the store's reference data: currencies, countries, states, units, tax classes, tax rates, payment methods and order statuses. Other tools take their IDs.

- Read only. Changes nothing and cannot be undone or redone; there is nothing to undo.
- Off until a store admin switches it on.
- Use it to turn a name the user gives ("euro", "Austria", "piece", "Completed") into an ID, or an ID from another tool into a name.

## Inputs

| Field | Type | Required | Rules |
|---|---|---|---|
| `type` | string | yes | One of `currencies`, `countries`, `states`, `units`, `tax_classes`, `tax_rates`, `payment_methods`, `order_statuses`. |
| `search` | string | no | Part of the name, up to 100 characters. Contains-match on `name` only. |
| `country_id` | integer | no | Used only with `type` = `states`: only states of this country. Ignored for other types. |
| `per_page` | integer | no | 1 to 200. Default 100. |
| `page` | integer | no | 1 or more. Default 1. |

Rows are ordered by ID, lowest first.

## Output

| Field | Type | Value |
|---|---|---|
| `data` | array of objects | one item, in the `data[]` table |
| `meta.total` | number | `1` |
| `meta.current_page` | number | `1` |
| `meta.last_page` | number | `1` |

`data[]`, one row per item:

| `id` (number) | `code` (string) | `name` (string) | `symbol` (string) | `precision` (number) |
|---|---|---|---|---|
| `1` | `EUR` | `Euro` | `€` | `2` |

`meta` has `total`, `current_page` and `last_page`.

## Fields per type

| `type` | Fields | Meaning |
|---|---|---|
| `currencies` | `id`, `code`, `name`, `symbol`, `precision` | `code` is the currency code, for example `EUR`. `precision` is the number of decimal places the store uses. |
| `countries` | `id`, `name`, `iso2`, `iso3` | Two- and three-letter country codes. |
| `states` | `id`, `country_id`, `name` | Regions of a country. Filter with `country_id`. |
| `units` | `id`, `name`, `symbol` | Units of measure, for example piece or kilogram. |
| `tax_classes` | `id`, `name`, `type` | Tax classes as the store set them up. |
| `tax_rates` | `id`, `name`, `rate`, `country_id`, `state_id`, `postal_code` | A tax rate and the country, state and postal code it is set up for. |
| `payment_methods` | `id`, `name`, `type`, `driver`, `active` | `active` is true when the method is switched on. Settings and credentials are never returned. |
| `order_statuses` | `id`, `name`, `state`, `default`, `status` | `state` is the order state the status belongs to. `default` marks the status new orders get. `status` is true when the status is enabled. |

Order states: `new`, `pending`, `pending_payment`, `paid`, `prepare`, `processing`, `completed`, `hold`, `closed`, `cancelled`. Several statuses can share one state.

Permissions: each type needs the user's "view any" permission for that kind of data. Order statuses use the orders permission.

## Where the IDs are used

| ID | Examples of tools that take it |
|---|---|
| order status `id` | `Lonio:insights_orders_read` filter `status_id` |
| order `state` value | `Lonio:insights_orders_read` filter `state` |
| currency `id` | `Lonio:reports_accounting_read` `currency_id`; product sourcing |
| country and state `id` | inventory sources; supplier addresses show them |
| unit `id` | naming units; for a product's sales unit, take the choices from the product schema resource |

The skills for those areas give the exact fields.

## Examples

All currencies:

| Field | Type | Value |
|---|---|---|
| `type` | string | `currencies` |

Find a country, then its states:

| Field | Type | Value |
|---|---|---|
| `type` | string | `countries` |
| `search` | string | `Austria` |

| Field | Type | Value |
|---|---|---|
| `type` | string | `states` |
| `country_id` | number | `14` |

Use the `id` the first call returned as `country_id`; 14 is only an example.

Order statuses, to name the `status_id` values of orders:

| Field | Type | Value |
|---|---|---|
| `type` | string | `order_statuses` |

## Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` | Missing or unknown `type`, `search` over 100 characters, `per_page` outside 1 to 200, wrong types. | Fix the field. |
| `forbidden` | The user may not view this kind of data. | Tell the user. |
| `timeout` | Very rare for this tool. | Use a smaller `per_page`. |
