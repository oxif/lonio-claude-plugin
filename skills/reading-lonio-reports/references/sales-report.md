# Lonio:reports_sales_read

## Contents

- [What it does](#what-it-does)
- [Inputs](#inputs)
- [Output](#output)
- [Rows per report](#rows-per-report)
- [What each figure means](#what-each-figure-means)
- [Which documents and which day](#which-documents-and-which-day)
- [Marketplace invoices](#marketplace-invoices)
- [Currency and tax](#currency-and-tax)
- [Examples](#examples)
- [Errors](#errors)

## What it does

Returns daily sales figures, the same figures as the dashboard's daily sales reports, for orders, invoices or carts.

- Read only. Changes nothing.
- Off until a store admin switches it on.
- Needs the user's permission to list the chosen documents (orders, invoices or carts).

## Inputs

| Field | Type | Required | Rules |
|---|---|---|---|
| `report` | string | yes | `orders`, `invoices` or `carts`. |
| `start` | string | yes | First day, format `Y-m-d`, for example `2026-11-01`. |
| `end` | string | yes | Last day, format `Y-m-d`. On or after `start`. |
| `per_page` | integer | no | Days per page, 1 to 100. Default 31. |
| `page` | integer | no | 1 or more. Default 1. |

- The range runs from the start of `start` to the end of `end`.
- It may cover at most 366 days, counting both ends. A longer range is refused with "The report covers at most 366 days." on `end`.
- Rows always come in date order, oldest first. There is no sort input; sort the rows yourself.

## Output

| Field | Type | Value |
|---|---|---|
| `data` | array of objects | one item, in the `data[]` table |
| `meta.current_page` | number | `1` |
| `meta.from` | number | `1` |
| `meta.last_page` | number | `1` |
| `meta.per_page` | number | `31` |
| `meta.to` | number | `30` |
| `meta.total` | number | `30` |

`data[]`, one row per item:

| `date` (string) | `invoice_count` (number) | `discount` (string) | `deposit_amount` (string) | `shipping_amount` (string) | `items_count` (string) | `subtotal` (string) | `tax` (string) | `total` (string) |
|---|---|---|---|---|---|---|---|---|
| `2026-11-01` | `14` | `12.0000` | `1.5000` | `9.9000` | `37.0000` | `402.5000` | `82.1000` | `484.6000` |

- One row per day of the range, including days without documents (all zeros).
- `meta.total` is the number of days. `meta.last_page` tells you whether more pages exist.
- Amounts can come as text with four decimals or as numbers. Convert them before adding.

## Rows per report

| Field | `orders` | `invoices` | `carts` |
|---|---|---|---|
| `date` | yes | yes | yes |
| count | `order_count` | `invoice_count` | `cart_count` |
| `persistent_count` | | | yes |
| `synchronizable_count` | | | yes |
| `discount` | yes | yes | yes |
| `deposit_amount` | yes | yes | yes |
| `shipping_amount` | yes | yes | yes |
| `tip_amount` | | | yes |
| `total_paid` | | | yes |
| `total_due` | | | yes |
| `grand_total` | | | yes |
| `items_count` | yes | yes | yes |
| `subtotal` | yes | yes | yes |
| `tax` | yes | yes | yes |
| `total` | yes | yes | yes |

## What each figure means

| Field | Meaning |
|---|---|
| count | Number of documents of that day. |
| `items_count` | Sum of the item quantities on those documents. |
| `subtotal` | Sum of the item line totals as charged, without tax. |
| `tax` | Sum of the tax: on items, on shipping and, for carts, on tips. |
| `total` | Sum of the item line totals as charged, including tax. Shipping, deposit and tips are **not** in it. |
| `discount` | Sum of the discounts, including tax. Very old records without that value count their discount without tax. |
| `shipping_amount` | Sum of the shipping charges, including tax. |
| `deposit_amount` | Sum of the deposits on items, such as bottle deposits. |
| `tip_amount` | Carts: sum of tips, including tax. |
| `grand_total` | Carts: total plus shipping, deposit and tips. |
| `total_paid` | Carts: payments collected. |
| `total_due` | Carts: grand total minus payments, never below zero. |
| `persistent_count` | Carts: carts kept as saved carts, for example table orders. |
| `synchronizable_count` | Carts: carts that came from or sync with an outside channel, for example delivery platforms, the marketplace or table ordering. |

What a customer paid in full for an order is roughly `total` + `shipping_amount` + `deposit_amount` (+ tips). Say which figure you use.

## Which documents and which day

| Report | Documents counted | Day used |
|---|---|---|
| `orders` | Every order created that day, in any state, including cancelled and unpaid ones. | The day the order was created, on the platform's server clock. |
| `invoices` | Every invoice of that day, in any state. Refunds and credit notes are not subtracted. | The store's local day (the time zone set in the store's settings). Marketplace advance invoices count on their payment day. |
| `carts` | Every cart with at least one item created that day, whether or not it became an order. | The day the cart was created, on the platform's server clock. |

- The server clock can differ from the store's local time. A late-evening order can fall on the next day in the order report but not in the invoice report.
- `start` and `end` are read in the same clock as the report uses.
- To report "sales" without cancelled orders, use the invoice report, or say that cancelled orders are included.

## Marketplace invoices

Orders from the Lonio marketplace can have an advance invoice and a final invoice. The invoice report avoids counting the same money twice:

- an advance invoice counts on the day it was paid;
- the final invoice counts without the part already covered by advance invoices;
- deposit included in advance invoices is shown under `deposit_amount`, not in `subtotal` and `total`.

Other reports do not make these adjustments.

## Currency and tax

- Amounts are added as stored. There is no currency conversion. If the store sells in more than one currency, the sums mix them; say so.
- To name the currency, read an order with `Lonio:insights_orders_read` for its `currency_id`, then look it up with `Lonio:settings_reference_read` (`type` = `currencies`). Or ask the user.
- Round to the currency's `precision` when presenting.
- `total` includes tax; `subtotal` does not; `tax` is separate. Say which you show.

## Examples

November invoices:

| Field | Type | Value |
|---|---|---|
| `report` | string | `invoices` |
| `start` | string | `2026-11-01` |
| `end` | string | `2026-11-30` |

One day of orders:

| Field | Type | Value |
|---|---|---|
| `report` | string | `orders` |
| `start` | string | `2026-11-28` |
| `end` | string | `2026-11-28` |

A full year in four pages:

| Field | Type | Value |
|---|---|---|
| `report` | string | `invoices` |
| `start` | string | `2025-12-01` |
| `end` | string | `2026-11-30` |
| `per_page` | number | `100` |
| `page` | number | `1` |

Then `page` 2, 3 and 4.

Carts of the last week:

| Field | Type | Value |
|---|---|---|
| `report` | string | `carts` |
| `start` | string | `2026-11-24` |
| `end` | string | `2026-11-30` |

## Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` on `report` | Not one of the three values. | Use `orders`, `invoices` or `carts`. |
| `validation_failed` on `start` or `end` | Wrong format, `end` before `start`, or more than 366 days. | Use `Y-m-d`; split long ranges. |
| `validation_failed` on `per_page` | Outside 1 to 100. | Use 1 to 100. |
| `forbidden` | The user may not list these documents. | Tell the user. |
| `timeout` | The range is too heavy. | Ask for a shorter range. |
