# Product attribute schema resource and the content_authoring prompt

## Contents

1. The resource at a glance
2. Output, field by field
3. Using the resource before product writes
4. Limits of the resource
5. The content_authoring prompt

## 1. The resource at a glance

- Listed in the Lonio connector's resources under the title below.
- Title: "Product attribute schema". Format: JSON. Read only.
- It describes, for every attribute set of the store, the attributes a product of that set has, plus the store locales and the fields a new product needs (units, product type, visibility values).
- It needs the signed-in user's permission to view products and read access to the catalog.
- It is offered unless the store switched it off on its MCP page.
- It holds schema information only: no prices, no stock, no customer data.

## 2. Output, field by field

| Field | Type | Value |
|---|---|---|
| `attribute_sets` | array of objects | one item, in the `attribute_sets[]` table |
| `product_shell.units` | array of objects | one item, in the `product_shell.units[]` table |
| `product_shell.type` | string | `simple` |
| `product_shell.visibilities` | array of objects | 4 items, in the `product_shell.visibilities[]` table |
| `product_shell.note` | string | `<explanation text>` |

`attribute_sets[]`, one row per item:

| # | `entity` (string) | `id` in `attribute_set` (number) | `code` in `attribute_set` (string) | `name` in `attribute_set` (string) | `locales` (array of string) | `attributes` (array of objects) |
|---|---|---|---|---|---|---|
| 1 | `catalog_product` | `3` | `clothing` | `Clothing` | `de_AT`, `en_US` | one item, in the `attribute_sets[].attributes[]` table |

`product_shell.units[]`, one row per item:

| `id` (string) | `name` (string) | `symbol` (string) |
|---|---|---|
| `<unit id>` | `Piece` | `pc` |

`product_shell.visibilities[]`, one row per item:

| `value` (number) | `name` (string) |
|---|---|
| `1` | `VISIBILITY_NOT_VISIBLE` |
| `2` | `VISIBILITY_IN_CATALOG` |
| `3` | `VISIBILITY_IN_SEARCH` |
| `4` | `VISIBILITY_BOTH` |

`attribute_sets[].attributes[]`, one row per item:

| `attribute_sets[]` # | # | `code` (string) | `name` (string) | `group` (null) | `backend_type` (string) | `frontend_type` (string) | `required` (boolean) | `unique` (boolean) | `localized` (boolean) | `default` (null) | `options` (array of objects) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | `fabric` | `Fabric` | `null` | `string` | `string` | `false` | `false` | `false` | `null` | 2 items, in the `attribute_sets[].attributes[].options[]` table |

`attribute_sets[].attributes[].options[]`, one row per item:

| `attribute_sets[].attributes[]` # | `value` (string) | `default` (boolean) |
|---|---|---|
| 1 | `cotton` | `true` |
| 1 | `linen` | `false` |

The values above are illustrations. Field meanings:

`attribute_sets[]`, one entry per set:

| Field | Meaning |
|---|---|
| `entity` | Always `catalog_product`. |
| `id` in `attribute_set` | The set ID. Product create and update take it as `attribute_set_id`. |
| `code` and `name` in `attribute_set` | The set's code and name. |
| `locales` | All store locale codes, sorted alphabetically. The same list for every set. Use these codes in labels and in localized values. |
| `attributes` | The attributes assigned to this set, sorted by their position in the set. |

`attributes[]`, one entry per assigned attribute:

| Field | Meaning |
|---|---|
| `code` | The code that product writes use in `attributes[].code`. |
| `name` | Internal name of the attribute. |
| `group` | Meant to carry the name of the attribute's group. It can come back empty; read the set with `Lonio:catalog_attribute_set_read` for the group structure. |
| `backend_type` | Storage type: `string`, `integer`, `text`, `boolean`, `decimal`, `double`, `date` or `datetime`. Product values must fit it. |
| `frontend_type` | The input kind as stored. For attributes made with `Lonio:catalog_product_attribute_create` it equals `backend_type`. It does not tell whether an attribute is a swatch. |
| `required` | The attribute's `is_required`. A product of this set needs a value. |
| `unique` | The attribute's `is_unique`. No two products may share a value. |
| `localized` | The attribute's `is_multi_locale`. True: one value per locale. False: one value for all languages. |
| `default` | The attribute's `default_value`, or null. Lonio does not fill it in by itself. |
| `options` | For a choice attribute, its options as `{ "value", "default" }`, sorted by position. Empty for free-value attributes. |

`product_shell`, the fields a new product needs besides attributes:

| Field | Meaning |
|---|---|
| `units` | The store's units, sorted by name: `id` (send as `unit_id`), `name`, `symbol`. |
| `type` | `simple`, the only product type Claude creates. |
| `visibilities` | The allowed `visibility` values: 1 not visible, 2 catalog only, 3 search only, 4 catalog and search. |
| `note` | A short text: products created through Claude are unpublished drafts of type simple; price, stock and tax are not set through Claude and a person completes them in the dashboard. |

## 3. Using the resource before product writes

1. Read the resource before creating or updating products, and again after you changed attributes or sets.
2. Pick the set the user means by the `code` or `name` in its `attribute_set`. Use the `id` there as `attribute_set_id`.
3. Send a value for every attribute with `required: true`. A required attribute sent empty is refused.
4. For `localized: true`, write a value per locale the user wants. For `localized: false`, one value covers all languages.
5. For an attribute with `options`, send one of the listed option `value`s.
6. For `unique: true`, make sure no other product has the same value.
7. Match values to `backend_type`: whole numbers for `integer`, numbers for `decimal`, `true` or `false` for `boolean`, dates for `date` and `datetime`, text otherwise.
8. Take `unit_id` from `product_shell.units` and `visibility` from `product_shell.visibilities`.
9. If the field the user wants is not in the set, it has to be created or added first (workflows in this skill). Then read the resource again.

Product writes themselves are covered by the skill `managing-lonio-catalog`.

## 4. Limits of the resource

- It lists only attributes that are assigned to a set. An attribute in no set does not appear.
- It does not show `is_filterable`, `is_searchable` or `is_system`, option IDs, option `sku`, option types or any labels. Use `Lonio:catalog_product_attribute_read` with the attribute's `id` for those.
- It does not show category, brand or collection attributes. Use their read tools.
- Group IDs and positions are not included. Use `Lonio:catalog_attribute_set_read`.

## 5. The content_authoring prompt

- Name: `content_authoring`. Title: "Content authoring workflow". It is offered unless the store switched it off.
- Argument: `entity` (required), the kind of record to write, for example `product`, `page` or `blog post`.
- It returns a short text with five steps for creating or updating that record:
  1. For catalog content, read the schema resource above first.
  2. When updating, read the current record first, because many update tools replace the editable fields.
  3. Build the payload from the tool's input schema. Localized attribute values use locale codes such as `de_AT`; the `locales` field of pages and menus takes locale IDs.
  4. Optionally preview with `dry_run: true`, then send the write. Prices, costs, stock, tax and the product type cannot be changed this way and are refused.
  5. On `validation_failed`, correct only the listed fields and send again. The text says every change can be rolled back with `revision_restore`.
- How it applies to this skill:
  - Steps 1, 3, 4 and 5 (except the rollback sentence) apply as written.
  - Attribute and set update tools keep fields that are not sent, so you only send what changes. The lists `labels`, `options`, `groups` and `attributes` still replace the whole list.
  - The rollback sentence does not hold for attributes and attribute sets: they are not covered by the revision tools.
