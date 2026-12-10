# Category, brand and collection attributes: complete reference

## Contents

1. What these attributes are
2. Differences from product attributes
3. Fields and flags
4. Read tools
5. Create tools
6. Update tools
7. Side effects
8. Errors and what to do
9. Undoing a change
10. Verified examples

## 1. What these attributes are

- Categories, brands and collections have their own attribute definitions: the fields every category, every brand or every collection can have, such as a banner text or a short note.
- There are no attribute sets for them. A category attribute applies to every category, a brand attribute to every brand, a collection attribute to every collection.
- The values are written on the records with `Lonio:catalog_category_update`, `Lonio:catalog_brand_update` and `Lonio:catalog_collection_update` and their create tools (skill `managing-lonio-catalog`).

The twelve tools work the same way for the three kinds:

| Kind | Read | Create | Update |
|---|---|---|---|
| Category | `Lonio:catalog_category_attribute_read` | `Lonio:catalog_category_attribute_create` | `Lonio:catalog_category_attribute_update` |
| Brand | `Lonio:catalog_brand_attribute_read` | `Lonio:catalog_brand_attribute_create` | `Lonio:catalog_brand_attribute_update` |
| Collection | `Lonio:catalog_collection_attribute_read` | `Lonio:catalog_collection_attribute_create` | `Lonio:catalog_collection_attribute_update` |

## 2. Differences from product attributes

- No options and no swatches. A choice field is not possible; use a text field.
- No `type` field and no `is_filterable` flag.
- Storage types are limited to `string`, `integer`, `text` and `boolean`.
- The `code` is stored exactly as sent. It is not turned into a slug.
- No search indexing and no live update happen when these definitions change.

## 3. Fields and flags

| Field | Type | Meaning |
|---|---|---|
| `code` | string | Unique within its kind (category, brand or collection). Set on create only; cannot be changed. |
| `name` | string | Internal name. |
| `backend_type` | `string`, `integer`, `text` or `boolean` | How values are stored: short text, whole number, long text, or yes/no. Set on create only; cannot be changed. |
| `default_value` | string or null | Stored with the definition. Lonio does not fill it into records by itself. |
| `is_multi_locale` | boolean | True stores one value per store language; false one shared value. |
| `is_unique` | boolean | Refuses a value that another record of the same kind already has (per language when multi-locale). Checked for categories and brands when values are saved. |
| `is_required` | boolean | A value must be present. See below. |
| `is_searchable` | boolean | Stored with the definition. |
| `labels` | list of `{locale, value}` | Name shown per store language. |
| `is_system` | boolean, read only | True for definitions Lonio brings. No tool changes it. |

What `is_required` does to later saves:

- Categories: saving a category's attribute values fails when a required value is sent empty, or is not sent and the category has no stored value.
- Brands: every save of a brand's attribute values must include a value for each required attribute.
- Collections: a required attribute sent with an empty value is refused.
- So making an attribute required can block later edits of existing records. Ask the user first, and plan to fill the values.

Labels and locales:

- `locale` must be a store locale code (the `locales` field of the schema resource). Case is ignored, `-` counts as `_`, and a bare language such as `de` works when the store has exactly one locale for it.
- Each locale may appear once per list. An unknown locale fails with `validation_failed`.

## 4. Read tools

`Lonio:catalog_category_attribute_read`, `Lonio:catalog_brand_attribute_read`, `Lonio:catalog_collection_attribute_read`. Read only.

Inputs:

| Name | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | no | One definition in full. Leave out to list. |
| `per_page` | integer 1 to 100 | no | Default 20. |
| `page` | integer, at least 1 | no | Default 1. |
| `search` | string | no | Text contained in `code` or `name`. |
| `filters` | object | no | `is_system` (boolean), exact match. |

List output: `{ "data": [ ... ], "meta": { "total", "per_page", "current_page", "last_page" } }`, newest first. Each item: `id`, `code`, `backend_type`, `name`, `default_value`, `is_multi_locale`, `is_unique`, `is_required`, `is_searchable`, `is_system`, `updated_at`.

Single output: the same fields plus `labels` (`[{ "locale", "value" }]`).

Errors: `not_found`, `forbidden`.

## 5. Create tools

`Lonio:catalog_category_attribute_create`, `Lonio:catalog_brand_attribute_create`, `Lonio:catalog_collection_attribute_create`.

Inputs:

| Name | Type | Required | Rules |
|---|---|---|---|
| `code` | string | yes | Unique within the kind. |
| `name` | string | yes | |
| `backend_type` | string | yes | `string`, `integer`, `text` or `boolean`. |
| `default_value` | string or null | no | |
| `is_multi_locale`, `is_unique`, `is_required`, `is_searchable` | boolean | no | Default `false`. |
| `labels` | list | no | See section 3. |
| `dry_run` | boolean | no | Preview without saving. |
| `idempotency_key` | string, up to 255 | no | Safe retry. |

Output: `{ "ok": true, "id": "<new id>", "revision_no": <n> }`. A `dry_run` returns `ok`, `dry_run`, `valid`, `operation: "create"` and `would_write`.

The new field applies to every record of the kind at once. Records have no value until one is written.

## 6. Update tools

`Lonio:catalog_category_attribute_update`, `Lonio:catalog_brand_attribute_update`, `Lonio:catalog_collection_attribute_update`.

Inputs:

| Name | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | The definition to update. |
| `name` | string | no | |
| `default_value` | string or null | no | `null` clears it. |
| `is_multi_locale`, `is_unique`, `is_required`, `is_searchable` | boolean | no | |
| `labels` | list | no | Replaces all labels; an empty list removes them all. |
| `expected_version` | string | no | `updated_at` from your last read. |
| `dry_run` | boolean | no | |
| `idempotency_key` | string, up to 255 | no | |

- Fields that are not sent keep their values.
- `code` and `backend_type` cannot be changed and are not accepted. The tools also refuse `is_system`, `updated_at` and any other field not listed above with `validation_failed` ("This tool does not take this field.").
- The update tools do not block changes to system definitions. Change one only when the user asks for exactly that.
- `expected_version` is the definition's `updated_at`. It changes when the name, default value or a flag changes, not when only labels change.

Output: `{ "ok": true, "id", "revision_no" }`. A `dry_run` returns `would_write` and `changed`.

## 7. Side effects

- Only the definition changes. No search indexing, no live update, no email, no automation.
- Changing `is_multi_locale` later does not move or copy stored values.
- Making a field required or unique affects later saves of records (section 3).

## 8. Errors and what to do

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` | `code` taken, a storage type other than the four allowed, unknown or repeated label locale, missing `name`, or an undeclared field | Correct the listed fields and send again |
| `not_found` | Unknown `id` | List again |
| `conflict` | `expected_version` mismatch, or a reused `idempotency_key` with a different request | Read again and ask the user |
| `forbidden` | Missing permission for categories, brands or collections, or no catalog write access | Tell the user; do not retry |
| `rate_limited` | Too many writes | Wait, retry with the same key |

## 9. Undoing a change

- Writes return a `revision_no`, but these definitions are not covered by `Lonio:revision_list` or `Lonio:revision_restore`.
- To undo an update, send the values from your earlier read back with another update.
- A definition cannot be deleted through Claude. Deleting one is done in the Lonio dashboard; system definitions cannot be deleted.

## 10. Verified examples

Locale codes are placeholders; use the store's codes.

### Create a category attribute with a text per language

| Field | Type | Value |
|---|---|---|
| `code` | string | `banner_text` |
| `name` | string | `Banner text` |
| `backend_type` | string | `text` |
| `is_multi_locale` | boolean | `true` |
| `labels` | array of objects | 2 items, in the `labels[]` table |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `create-category-attribute-banner-text` |

`labels[]`, one row per item:

| `locale` (string) | `value` (string) |
|---|---|
| `en_US` | `Banner text` |
| `de_AT` | `Bannertext` |

### Create a brand yes/no field

| Field | Type | Value |
|---|---|---|
| `code` | string | `is_local_maker` |
| `name` | string | `Local maker` |
| `backend_type` | string | `boolean` |
| `labels` | array of objects | one item, in the `labels[]` table |
| `idempotency_key` | string | `create-brand-attribute-local-maker` |

`labels[]`, one row per item:

| `locale` (string) | `value` (string) |
|---|---|
| `en_US` | `Local maker` |

### Rename the labels of a collection attribute

The labels list replaces the current one, so send every language that should keep a label:

| Field | Type | Value |
|---|---|---|
| `id` | string | `12` |
| `labels` | array of objects | 2 items, in the `labels[]` table |
| `idempotency_key` | string | `update-collection-attribute-12-labels` |

`labels[]`, one row per item:

| `locale` (string) | `value` (string) |
|---|---|
| `en_US` | `Season` |
| `de_AT` | `Saison` |
