# Product attributes: complete reference

## Contents

1. What a product attribute is
2. Input type and storage type
3. Options and swatches
4. Labels and locales
5. Flags and what they do
6. System attributes
7. `Lonio:catalog_product_attribute_read`
8. `Lonio:catalog_product_attribute_create`
9. `Lonio:catalog_product_attribute_update`
10. Side effects
11. Errors and what to do
12. Undoing a change
13. Verified examples

## 1. What a product attribute is

- An attribute is one field a product can have, such as name, colour, size, fabric or weight.
- The attribute holds the definition: code, name, storage type, flags, labels per language and, for a choice, its options.
- Products hold the values. A product sees an attribute only when the attribute is in the product's attribute set. A new attribute does nothing until it is added to a set with `Lonio:catalog_attribute_set_update`.
- Values are written on products with `Lonio:catalog_product_create` and `Lonio:catalog_product_update` (skill `managing-lonio-catalog`), not with these tools.

## 2. Input type and storage type

Two fields describe the kind of value:

- `backend_type` (storage type) decides how and where values are stored. It is fixed after create.
- `type` (input type) is required on create but is not stored. Lonio derives the type that reads return from the options: the first option's type, or the storage type when there are no options.

Allowed storage types for product attributes: `string`, `integer`, `text`, `boolean`, `decimal`, `double`, `date`, `datetime`. Use these exact names.

| What the user wants | `type` | `backend_type` | Options | Product values are checked as |
|---|---|---|---|---|
| A choice shown as text (size S, M, L; fabric) | `text_swatch` | `string` | yes | text |
| A choice shown as a visual swatch | `visual_swatch` | `string` | yes | text |
| Short free text (up to 255 characters) | `string` | `string` | no | text |
| Long free text | `text` | `text` | no | text |
| Whole number | `integer` | `integer` | no | whole number |
| Number with decimals (stored with 6 decimal places) | `decimal` | `decimal` | no | number |
| Floating point number | `double` | `double` | no | not checked by a rule |
| Yes or no | `boolean` | `boolean` | no | true or false |
| Date | `date` | `date` | no | date |
| Date and time | `datetime` | `datetime` | no | date |

Rules for valid combinations:

- A choice attribute uses `backend_type: string`, `type` `text_swatch` or `visual_swatch`, and options whose `type` is the same swatch type.
- A free-value attribute sends `type` equal to its `backend_type` and no options.
- The server does not refuse options on a non-string attribute, or a swatch `type` without options. Do not create either. A swatch attribute without options reads back as type `string`.
- Give all options of one attribute the same swatch type. Reads report the first option's type.

## 3. Options and swatches

Each option of a choice attribute has these fields:

| Field | Type | Meaning |
|---|---|---|
| `id` | integer or null | ID of an existing option. Leave it out for a new option. |
| `type` | `visual_swatch` or `text_swatch` | How the choice is shown. |
| `sku` | string, required | Short code of the option, such as `RED` or `XL`. Not checked for uniqueness. |
| `value` | string, required | The stored value of the choice. The shop receives it with the option. |
| `default` | boolean, required | Marks the default choice. Nothing stops several options from being default; mark at most one. |
| `position` | integer, required | Sort order. Options are returned sorted by position. |
| `labels` | list of `{locale, value}` | The name shown per language. Each locale at most once per option. |

- `text_swatch`: the choice is shown as text.
- `visual_swatch`: the choice is shown as a visual swatch. The server does not check the format of `value`. Before creating one, read an existing visual swatch attribute of the store, if there is one, and write `value` in the same format.
- The option `type` must be exactly `visual_swatch` or `text_swatch`. Another value passes validation and the `dry_run` preview, but the real write fails with `internal_error`.

How products refer to options:

- A product stores the value of a choice as plain text. The shop matches the stored text to an option by option `id` or by option `value`. The schema resource lists options by `value`.
- Deleting an option does not change products. Their stored value stays, but it no longer matches an option, so the shop shows it without the option's labels. A new option gets a new `id`, so a value stored as the old `id` never matches again.

## 4. Labels and locales

- `labels` is a list of `{ "locale": "<code>", "value": "<text>" }`: the attribute's name in each store language.
- `locale` must be a locale of the store. The list of store locale codes is in the `locales` field of the resource "Product attribute schema".
- Lonio accepts small spelling differences and stores the store's own code: case is ignored, `-` counts as `_` (`de-at` becomes `de_AT`), and a bare language (`de`) is accepted when the store has exactly one locale for that language.
- Each locale may appear only once in a list. An unknown locale fails with `validation_failed`.
- Option labels follow the same rules.

## 5. Flags and what they do

All flags are optional booleans and default to `false` on create.

| Flag | Effect |
|---|---|
| `is_filterable` | Marks the attribute as a shop filter. The flag is copied into each product's shop search document when that product is next indexed. |
| `is_searchable` | Marks the attribute as searchable. The flag is also copied into each product's shop document when the product is next indexed. |
| `is_required` | Products of a set that contains the attribute must have a value. Saving a product's attributes fails when the value is sent empty, or when it is not sent and the product has no stored value. |
| `is_unique` | Refuses a product value that another product already has (per language when `is_multi_locale` is true). |
| `is_multi_locale` | True stores one value per store language. False stores one value shared by all languages. |

Also:

- `default_value` (string or null) is stored with the attribute and shown in the schema resource as `default`. Lonio does not fill it into products by itself.
- Values of filterable or searchable attributes are also part of the recommendation signals in each product's shop document.
- Changing a flag does not re-index products. Each product's shop document picks up the new flag when that product is indexed again, for example after its next save.
- Changing `is_multi_locale` later does not move or copy stored values. Decide it before products get values.
- For a choice attribute keep `is_multi_locale: false`: one choice then applies in every language, and the option labels carry the translations.
- Making an attribute required while products of its sets have no value makes every later attribute save of those products fail until a value is sent. Check with the user first.

## 6. System attributes

- `is_system: true` marks the attributes Lonio brings, such as `name` and `description`. List them with `filters: { "is_system": true }`.
- No tool can change any attribute's `code`, `backend_type` or `is_system`.
- The update tool does not block changes to the name, flags, labels or options of a system attribute. The dashboard, the shop and product tools rely on these attributes. Change a system attribute only when the user asks for exactly that change, and say what it affects.
- System attribute codes can contain underscores (for example `meta_title`). Codes of new attributes cannot (see create).
- The code `background` is special: its values must be a `#rgb` or `#rrggbb` colour. Do not create an attribute with this code for anything else.

## 7. `Lonio:catalog_product_attribute_read`

Lists product attributes, or returns one in full. Read only.

Inputs:

| Name | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | no | One attribute to return in full. Leave out to list. |
| `per_page` | integer 1 to 100 | no | Records per page. Default 20. |
| `page` | integer, at least 1 | no | Page number. Default 1. |
| `search` | string | no | Text contained in `code` or `name`. |
| `filters` | object | no | Exact match: `is_system` (boolean), `is_filterable` (boolean). |

List output: `{ "data": [ ... ], "meta": { "total", "per_page", "current_page", "last_page" } }`, newest first. Each item has `id`, `code`, `backend_type`, `name`, `default_value`, `is_multi_locale`, `is_unique`, `is_required`, `is_searchable`, `is_filterable`, `is_system`, `updated_at`.

Single output: the same fields plus:

- `type`: the first option's type, or the storage type;
- `labels`: `[{ "locale", "value" }]`;
- `options`: `[{ "id", "type", "sku", "value", "default", "position", "labels" }]`, sorted by position.

Errors: `not_found` for an unknown `id`; `forbidden` when the user may not view product attributes.

## 8. `Lonio:catalog_product_attribute_create`

Creates a product attribute with its labels and options.

Inputs:

| Name | Type | Required | Rules and meaning |
|---|---|---|---|
| `code` | string | yes | Turned into a slug first: lower case, spaces and underscores become `-`, other symbols are removed. Must be unique among product attributes after that. Cannot be changed later. |
| `name` | string | yes | Internal name. |
| `type` | string | yes | Input type, see section 2. Not stored. |
| `backend_type` | string | yes | One of the eight storage types. Cannot be changed later. |
| `default_value` | string or null | no | See section 5. |
| `is_multi_locale`, `is_unique`, `is_required`, `is_searchable`, `is_filterable` | boolean | no | Default `false`. |
| `labels` | list | no | See section 4. |
| `options` | list | no | See section 3. On create every option is new; leave `id` out. |
| `dry_run` | boolean | no | Validate and preview without saving. |
| `idempotency_key` | string, up to 255 | no | A retry with the same key returns the first result. |

Output: `{ "ok": true, "id": "<new attribute id>", "revision_no": <n> }`. A `dry_run` returns `ok`, `dry_run: true`, `valid: true`, `operation: "create"` and `would_write`, the validated payload. `would_write.code` shows the final code after slugging.

Notes:

- The output does not include the code. Read the new attribute before you use its code in product writes.
- The attribute is not in any set yet.

## 9. `Lonio:catalog_product_attribute_update`

Changes an attribute's name, flags, labels and options.

Inputs:

| Name | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | The attribute to update. |
| `name` | string | no | New internal name. |
| `default_value` | string or null | no | Send `null` to clear it. |
| `is_multi_locale`, `is_unique`, `is_required`, `is_searchable`, `is_filterable` | boolean | no | New flag values. |
| `labels` | list | no | Replaces all labels. |
| `options` | list | no | Replaces all options (see below). |
| `expected_version` | string | no | `updated_at` from your last read. A mismatch returns `conflict`. |
| `dry_run` | boolean | no | Preview without saving. |
| `idempotency_key` | string, up to 255 | no | Safe retry. |

The tool takes no `code`, `backend_type`, `type`, `is_system` or `updated_at`. Sending any of them fails with `validation_failed` ("This tool does not take this field."). Remove those fields when you build the payload from a read.

How fields are applied:

- A field that is not sent keeps its current value. This holds for `name`, `default_value`, every flag, `labels` and `options`.
- A sent `labels` list replaces all labels. An empty list removes all labels.
- A sent `options` list replaces all options:
  - an option with the `id` of one of this attribute's options is updated: its `type`, `sku`, `value`, `default` and `position` are overwritten, and its labels are replaced by the labels you send;
  - an option sent without `labels` loses all its labels;
  - an option without `id` is created with a new `id`;
  - an option whose `id` belongs to no option of this attribute is skipped without an error and is not created;
  - every option of the attribute that is not in the list is deleted;
  - an empty `options` list deletes all options.
- `code`, `backend_type` and `is_system` never change.

Output: `{ "ok": true, "id": "<id>", "revision_no": <n> }`. A `dry_run` returns `would_write` (the full payload, with current values filled in for fields you did not send) and `changed`, the top-level simple fields that differ. In `changed`, ignore `type` (it is not a stored column) and `code` (an update never changes the code).

Concurrency: `expected_version` is the attribute's `updated_at`. It changes only when the attribute's own fields (name, default value, flags) change. It does not detect a concurrent change of labels or options only.

## 10. Side effects

- After a create, and after an update that changes the name, default value or a flag or that sends options, the attribute definition is re-indexed for the shop, and connected Lonio apps receive a live catalog update.
- Products are not re-indexed by attribute changes. See section 5 for flags and section 3 for deleted options.
- No email or message is sent, and no other store automation reacts to attribute changes.

## 11. Errors and what to do

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` | A rule failed, for example `code` already taken, unknown `backend_type`, unknown label locale, a locale twice, a missing option field, or an undeclared field | Correct only the listed fields and send again |
| `not_found` | Unknown attribute `id` | List attributes again |
| `conflict` | `expected_version` differs, or an `idempotency_key` was reused with a different request | Read again, show the user what changed, ask before retrying; use a new key for a new change |
| `forbidden` | The user lacks the permission, or the connection lacks catalog write access | Tell the user; do not retry |
| `rate_limited` | Too many writes in a short time | Wait, then retry with the same `idempotency_key` |
| `internal_error` | For example an option `type` other than the two swatch types | Check the payload; do not repeat the same call blindly |

## 12. Undoing a change

- Writes return a `revision_no`, but product attributes are not covered by `Lonio:revision_list` or `Lonio:revision_restore`. Nothing here can be rolled back with the revision tools.
- To undo an update, send the values from the read you made before the change back with another update. Deleted options cannot come back with their old `id`: re-creating them gives new IDs, and products that stored the old `id` stay unmatched.
- An attribute cannot be deleted through Claude. Deleting one is done in the Lonio dashboard, and system attributes cannot be deleted at all.

## 13. Verified examples

The locale codes below are placeholders. Use the store's codes from the schema resource.

### Create a text swatch attribute with options (preview first)

| Field | Type | Value |
|---|---|---|
| `code` | string | `fabric` |
| `name` | string | `Fabric` |
| `type` | string | `text_swatch` |
| `backend_type` | string | `string` |
| `is_filterable` | boolean | `true` |
| `is_searchable` | boolean | `true` |
| `is_multi_locale` | boolean | `false` |
| `labels` | array of objects | 2 items, in the `labels[]` table |
| `options` | array of objects | 2 items, in the `options[]` table |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `create-attribute-fabric-1` |

`labels[]`, one row per item:

| `locale` (string) | `value` (string) |
|---|---|
| `en_US` | `Fabric` |
| `de_AT` | `Stoff` |

`options[]`, one row per item:

| # | `type` (string) | `sku` (string) | `value` (string) | `default` (boolean) | `position` (number) | `labels` (array of objects) |
|---|---|---|---|---|---|---|
| 1 | `text_swatch` | `COT` | `cotton` | `true` | `0` | 2 items, in the `options[].labels[]` table |
| 2 | `text_swatch` | `LIN` | `linen` | `false` | `1` | 2 items, in the `options[].labels[]` table |

`options[].labels[]`, one row per item:

| `options[]` # | `locale` (string) | `value` (string) |
|---|---|---|
| 1 | `en_US` | `Cotton` |
| 1 | `de_AT` | `Baumwolle` |
| 2 | `en_US` | `Linen` |
| 2 | `de_AT` | `Leinen` |

After the user agrees, send the same payload without `dry_run`.

### Create a numeric attribute

| Field | Type | Value |
|---|---|---|
| `code` | string | `weight-grams` |
| `name` | string | `Weight in grams` |
| `type` | string | `integer` |
| `backend_type` | string | `integer` |
| `is_filterable` | boolean | `true` |
| `labels` | array of objects | 2 items, in the `labels[]` table |
| `idempotency_key` | string | `create-attribute-weight-grams-1` |

`labels[]`, one row per item:

| `locale` (string) | `value` (string) |
|---|---|
| `en_US` | `Weight (g)` |
| `de_AT` | `Gewicht (g)` |

For a number with decimals use `"type": "decimal", "backend_type": "decimal"`. A code sent as `weight_grams` is stored as `weight-grams`.

### Add an option and keep the existing ones

The read returned options 101 (cotton) and 102 (linen). Every kept option is sent with its `id` and its labels:

| Field | Type | Value |
|---|---|---|
| `id` | string | `41` |
| `expected_version` | string | `2026-11-30T10:15:00+00:00` |
| `options` | array of objects | 3 items, in the `options[]` table |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `update-attribute-41-add-wool` |

`options[]`, one row per item:

| # | `id` (number) | `type` (string) | `sku` (string) | `value` (string) | `default` (boolean) | `position` (number) | `labels` (array of objects) |
|---|---|---|---|---|---|---|---|
| 1 | `101` | `text_swatch` | `COT` | `cotton` | `true` | `0` | 2 items, in the `options[].labels[]` table |
| 2 | `102` | `text_swatch` | `LIN` | `linen` | `false` | `1` | 2 items, in the `options[].labels[]` table |
| 3 | (absent) | `text_swatch` | `WOO` | `wool` | `false` | `2` | 2 items, in the `options[].labels[]` table |

`options[].labels[]`, one row per item:

| `options[]` # | `locale` (string) | `value` (string) |
|---|---|---|
| 1 | `en_US` | `Cotton` |
| 1 | `de_AT` | `Baumwolle` |
| 2 | `en_US` | `Linen` |
| 2 | `de_AT` | `Leinen` |
| 3 | `en_US` | `Wool` |
| 3 | `de_AT` | `Wolle` |

### Make an existing attribute a shop filter

Only the flag is sent; everything else keeps its value:

| Field | Type | Value |
|---|---|---|
| `id` | string | `41` |
| `is_filterable` | boolean | `true` |
| `idempotency_key` | string | `update-attribute-41-filterable` |
