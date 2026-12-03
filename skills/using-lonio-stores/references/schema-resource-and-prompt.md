# Product schema resource and authoring prompt

The catalog skills (`managing-lonio-catalog` and `designing-lonio-product-attributes`) cover these in depth. This page says what they are and when to use them.

## Resource: lonio://catalog/product/attribute-sets/schema

- Read-only JSON. Changes nothing.
- On until a store admin switches it off. Needs the user's permission to view attribute sets.
- Read it before creating or updating products, so values match the store's own attributes.

What it contains:

| Part | Fields |
|---|---|
| `attribute_sets` | one entry per attribute set: `entity`, `attribute_set` (`id`, `code`, `name`), `locales` (the store's locale codes), `attributes` |
| each attribute | `code`, `name`, `group`, `backend_type`, `frontend_type`, `required`, `unique`, `localized`, `default`, `options` |
| `product_shell` | `units` (`id`, `name`, `symbol`), `type` (`simple`), `visibilities` (`value`, `name`), and a `note` about what product tools can do |

Use it like this:

1. Pick the attribute set the product belongs to.
2. Send every `required` attribute.
3. For select attributes, use an option `value` from `options`.
4. For `localized` attributes, send a value per locale code from `locales`.
5. Take the product's sales unit from `product_shell.units` and visibility from `product_shell.visibilities`.

The resource holds schema only: no products, prices, stock or customer data.

## Prompt: content_authoring

- On until a store admin switches it off.
- Argument: `entity` (required), for example `product`, `page` or `blog post`.
- It returns five steps:
  1. For catalog content, read the product schema resource.
  2. For an update, read the current record first, because update tools replace the editable fields.
  3. Build the payload from the tool's input schema. Localized attribute values use locale codes such as `de_AT`. The `locales` field of pages and menus takes locale IDs.
  4. Optionally send the write with `dry_run: true` first, then for real. Prices, costs, stock, tax and the product type are rejected by the product content tools.
  5. On `validation_failed`, correct only the listed fields. Changes are recorded and can be rolled back with `Lonio:revision_restore`.

The steps match the rules in this skill. When the prompt and a tool description differ, follow the tool description.
