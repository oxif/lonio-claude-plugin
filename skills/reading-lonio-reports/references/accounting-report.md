# Lonio:reports_accounting_read

## Contents

- [What it does](#what-it-does)
- [Inputs](#inputs)
- [Choosing the period](#choosing-the-period)
- [Audit logging](#audit-logging)
- [Output](#output)
- [Presenting a statement](#presenting-a-statement)
- [Examples](#examples)
- [Errors](#errors)

## What it does

Returns a financial statement from the store's books, the same as the dashboard's financial reports.

- Read only for the books. Each call is written to the accounting audit log (see below).
- Offered only when the store has the accounting feature, and off until a store admin switches it on.
- Needs the user's permission to list journal entries.

## Inputs

| Field | Type | Required | Rules |
|---|---|---|---|
| `report` | string | yes | `trial_balance`, `income_statement`, `balance_sheet` or `cash_flow`. |
| `date_start` | string | no | `Y-m-d`. |
| `date_end` | string | no | `Y-m-d`. On or after `date_start`. |
| `period_id` | string | no | ID of an existing accounting period. Replaces the dates when sent. |
| `currency_id` | integer | no | ID of an existing currency, from `Lonio:settings_reference_read` with `type` = `currencies`. Passed to the report as a currency filter. |

Report values:

| `report` | Statement |
|---|---|
| `trial_balance` | Balances of all accounts for the period. |
| `income_statement` | Income and expenses for the period (profit and loss). |
| `balance_sheet` | Assets, liabilities and equity at the end date. |
| `cash_flow` | Money coming in and going out in the period. |

## Choosing the period

- Send either `date_start` and `date_end`, or a `period_id`.
- With a `period_id`, the period's own first and last day are used and any dates you send are ignored.
- The days run from the start of `date_start` to the end of `date_end`.
- For the balance sheet, `date_end` is the date the balances are shown for. Send it.
- There is no range limit, but long ranges take longer and can return `timeout`.
- Always send a range or a period. Without them, the books decide the range, and you cannot tell the user which period the figures cover unless the output's metadata says so.
- No tool lists accounting periods. Use `period_id` only when the user gives one; otherwise use dates.

## Audit logging

Every call is recorded in the store's accounting audit log as a generated financial report, as in the dashboard. The entry holds:

- the user as the one who generated it;
- the report type (an income statement is recorded as profit and loss);
- the date range or period;
- the IDs of the journal entries the report used;
- the codes of any warnings.

So:

- Fetch only the statements the user asked for. Do not call it again just to re-check a figure you already have.
- Tell the user, when it matters to them, that the report is logged under their name.

## Output

The statement comes back as the books produce it. Its exact sections depend on the report and the store's chart of accounts. Its `metadata` part can hold:

| Field | Meaning |
|---|---|
| `date_range` | The range the statement covers. |
| `period` | The accounting period, when one was used. |
| `source_journal_entry_ids` | IDs of the journal entries the statement draws on. |
| `warnings` | A list of warnings, each with a `code`. |

Read the structure that comes back. Do not assume section or field names that are not in the response.

## Presenting a statement

1. Lead with the bottom line: net result for an income statement, totals for a balance sheet, net change for a cash flow, and whether a trial balance balances.
2. Then the main sections with their totals, in the order returned.
3. State the period exactly as the metadata gives it, and the currency.
4. List every warning with its code and what it says. Warnings can mean the figures are not final.
5. Do not give tax, legal or investment advice and do not suggest bookings. Suggest the store's accountant for interpretation.
6. Do not show the list of journal entry IDs unless the user asks.

## Examples

Income statement for a year to date:

| Field | Type | Value |
|---|---|---|
| `report` | string | `income_statement` |
| `date_start` | string | `2026-01-01` |
| `date_end` | string | `2026-11-30` |

Balance sheet at the end of a month:

| Field | Type | Value |
|---|---|---|
| `report` | string | `balance_sheet` |
| `date_start` | string | `2026-01-01` |
| `date_end` | string | `2026-11-30` |

Trial balance for a period the user named:

| Field | Type | Value |
|---|---|---|
| `report` | string | `trial_balance` |
| `period_id` | string | `<period ID from the user>` |

Cash flow in one currency:

| Field | Type | Value |
|---|---|---|
| `report` | string | `cash_flow` |
| `date_start` | string | `2026-11-01` |
| `date_end` | string | `2026-11-30` |
| `currency_id` | number | `1` |

Take `currency_id` from `Lonio:settings_reference_read`; 1 is only an example.

## Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` on `report` | Unknown value. | Use one of the four values. |
| `validation_failed` on `date_start` or `date_end` | Wrong format, or end before start. | Use `Y-m-d`. |
| `validation_failed` on `period_id` | No such period. | Ask the user for the right period, or use dates. |
| `validation_failed` on `currency_id` | No such currency. | Look it up with `Lonio:settings_reference_read`. |
| `forbidden` | The user may not read the books. | Tell the user. |
| `timeout` | The range is too heavy. | Use a shorter range or a period. |
