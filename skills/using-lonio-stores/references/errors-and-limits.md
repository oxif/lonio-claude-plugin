# Errors and limits

## Contents

- [Error format](#error-format)
- [validation_failed](#validation_failed)
- [forbidden](#forbidden)
- [not_found](#not_found)
- [conflict](#conflict)
- [rate_limited](#rate_limited)
- [dry_run_unsupported](#dry_run_unsupported)
- [restore_unsupported](#restore_unsupported)
- [timeout](#timeout)
- [internal_error](#internal_error)
- [Business refusal codes](#business-refusal-codes)
- [Failures before a tool runs](#failures-before-a-tool-runs)
- [Limits](#limits)

## Error format

A failed call returns a tool error whose text is JSON:

| Field | Type | Value |
|---|---|---|
| `code` | string | `not_found` |
| `message` | string | `Resource not found.` |

- `code` is a fixed machine code. Decide what to do from it.
- `message` is safe text for people. Pass its meaning on to the user in their language.
- Some codes add fields: `errors` for `validation_failed`, `correlation_id` for `internal_error`, `retryable` for one kind of `conflict`.
- Raw technical errors are never shown. Unexpected failures become `internal_error`.

## validation_failed

The payload broke a rule. Nothing was saved.

| Field | Type | Value |
|---|---|---|
| `code` | string | `validation_failed` |
| `message` | string | `The given data was invalid.` |
| `errors.title` | array of string | `The title field is required.` |
| `errors["attributes.0.values.1.value"]` | array of string | `The value field must be a string.` |
| `errors.color` | array of string | `This tool does not take this field.` |

- `errors` maps each field path to a list of messages. Paths use dots, and list positions count from 0.
- Messages come from the store's own rules.
- "This tool does not take this field." means you sent a field the tool does not declare. Remove it.
- Report and lookup tools use the same format for wrong inputs, for example a bad date format or a date range that is too long.
- A rollback or recreate can fail with `validation_failed` when the old version no longer passes today's rules. The fields show what to fix.
- What to do: correct only the listed fields, keep the rest, and send again. If the fix needs a decision (for example a different slug because the old one is taken), ask the user.

## forbidden

The call was not allowed. Nothing was changed.

| Message | Cause |
|---|---|
| "This action is unauthorized." | The user's dashboard role does not allow this action on this record. |
| a message from the store's rules | The store's own rule refused it, for example for a record in a state that cannot be changed. |
| "Authentication is required." | The connection has no signed-in user. Reconnect. |
| "This MCP token lacks the mcp:<area> ability." | Token connections only: the token does not cover that area. |
| "This MCP token cannot perform this operation." | Token connections only: the token cannot be used for this kind of record. |
| "The tool that makes this change is switched off for this store." | A rollback or recreate needs a tool that is not available for the store. |

What to do: do not retry. Tell the user what was refused and that a store admin can change roles or switch tools on.

## not_found

| Message | Cause |
|---|---|
| "Resource not found." | No record with this ID, or the record was deleted. |
| "Entity not found." | History tools: no current record of this type with this ID. |
| "Revision not found." | History tools: this record has no revision with this number. |
| "Unknown entity type." | `revision_restore_deleted` got no usable type or ID. |
| "No delete revision found for this entity." | `revision_restore_deleted`: nothing was deleted under this ID through these tools. |

What to do: list the records again and pick the right ID. Never guess an ID.

## conflict

| Message | Cause | What to do |
|---|---|---|
| "The resource was modified since you last read it (expected_version mismatch). Re-read it and retry." | The record changed after your read. | Read it again, tell the user what changed, and ask before trying again. On a retry of your own update, the first attempt may have succeeded. |
| "idempotency_key was already used with a different request." | The key belongs to another change. | Use a new key. |
| "A call with this idempotency_key is still running. Retry in a moment." (with `retryable: true`) | An action with the same key is in progress. | Wait a moment, then retry with the same key. |
| "Entity still exists — use revision_restore to roll it back." | `revision_restore_deleted` was called for a record that exists. | Use `Lonio:revision_restore` instead. |

## rate_limited

"Too many write operations; please slow down."

- More than about 30 changes in one minute by this user in this store (default setting).
- Every create, update, delete, action, rollback and recreate counts, including dry runs and calls that were refused.
- What to do: stop changing for about a minute. Then retry the same call, with the same `idempotency_key` where the tool takes one. For bulk work, tell the user it will take a while.

## dry_run_unsupported

"This tool cannot preview an action. Call it without dry_run."

- Action tools cannot preview. Describe the action to the user, get a yes, then call without `dry_run`.
- Delete tools do not return this error. They ignore `dry_run` and delete. Never send `dry_run` to a delete tool.

## restore_unsupported

| Message | Cause |
|---|---|
| "This entity type cannot be restored." | `revision_restore` for a type with no update tool, such as documentation pages. |
| "This entity type cannot be recreated via MCP." | `revision_restore_deleted` for a type with no create tool, such as products, suppliers, newsletters, reservation resources and tasks. |

What to do: tell the user it stays a dashboard task.

## timeout

"The request took too long. Ask for less, for example a smaller page, and try again."

- The database work went over the time limit (about 20 seconds by default).
- What to do: ask for less, for example a smaller `per_page`, a shorter date range or a narrower filter, and try again.

## internal_error

| Field | Type | Value |
|---|---|---|
| `code` | string | `internal_error` |
| `message` | string | `An unexpected error occurred while processing the request.` |
| `correlation_id` | string | `<id>` |

- Something failed unexpectedly. For a change, nothing was saved.
- What to do: retry once, with the same `idempotency_key` for a change. If it fails again, stop and give the user the `correlation_id` so they can report it to Lonio.
- You may send your own `correlation_id` (any string) with a call. It is then used to trace that call.

## Business refusal codes

The store's own rules can refuse a change with a specific code. The message explains the reason. Examples:

| Code | Meaning |
|---|---|
| `plan_limit_reached` | The store's plan allows no more of this kind of record. |
| `discount_has_coupons` | A discount with generated coupons cannot be deleted; deactivate it instead. |
| `category_visibility_hierarchy` | Where a category is shown must fit inside its parent and include each of its children. |
| `category_has_products` | A category with products cannot switch between a till order and the other kinds. |
| `site_references` | The category is still used on the site. Taking it off needs the user's explicit confirmation. |
| `category_not_on_site`, `category_holds_no_pos_order` | The category is not shown on the site, or keeps no product order. |
| `pos_order_changed`, `pos_members_changed` | A till order or its products changed since you read them. Read again. |
| `rejected` | A refusal without a specific code. |

What to do: explain the message to the user. Do not retry the same payload. Suggest the alternative the message names, if any.

## Failures before a tool runs

Some requests are refused before any tool runs. Claude then sees a connection or server failure instead of a Lonio error code.

| Situation | What to do |
|---|---|
| Not signed in, signed in to another store, access turned off, email no longer verified | Ask the user to reconnect the Lonio connector. |
| Too many requests: more than about 120 per minute for this connection (default setting) | Wait a minute, then continue more slowly. |
| AI access turned off for the store | Tell the user that AI access must be turned on for the store. |

## Limits

| Limit | Default | Applies to |
|---|---|---|
| Requests per minute | about 120 per connection and store | every call, reads included |
| Changes per minute | about 30 per user and store | creates, updates, deletes, actions, rollbacks, recreates, dry runs |
| Database time per request | about 20 seconds | every call |
| List page size | 1 to 100 records, default 20 | read tools |
| Reference data page size | 1 to 200 rows, default 100 | `settings_reference_read` |
| History page size | 1 to 100 revisions, default 20 | `revision_list` |
| Daily sales report | up to 366 days, 1 to 100 days per page | `reports_sales_read` |
| Reservation report | end at most one year after start | `reports_reservation_read` |
| Shop activity | 1 to 90 days | `marketing_commerce_analytics_read` |

How to stay within limits:

- Read once, then reuse what you read.
- Ask for the page size you need, not more.
- For bulk changes, confirm the plan, then change one record per call and report progress. Pause on `rate_limited`.
