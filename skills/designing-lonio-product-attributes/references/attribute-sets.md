# Attribute sets: complete reference

## Contents

1. What an attribute set is
2. Structure: groups, keys and positions
3. `Lonio:catalog_attribute_set_read`
4. `Lonio:catalog_attribute_set_create`
5. `Lonio:catalog_attribute_set_update`
6. What structure changes do to products
7. Side effects
8. Errors and what to do
9. Undoing a change
10. Verified examples

## 1. What an attribute set is

- An attribute set is a template that decides which product attributes a product has. Every product belongs to exactly one set (`attribute_set_id` on the product).
- A set has groups (named sections) and attribute assignments. Each assignment puts one product attribute into one group at a position.
- A product sees, accepts and shows only the attributes assigned to its set.
- The default set has the code `default`. New sets start as a copy of it.
- Products are put into a set with `Lonio:catalog_product_create` or `Lonio:catalog_product_update` (skill `managing-lonio-catalog`), not with these tools.

## 2. Structure: groups, keys and positions

`Lonio:catalog_attribute_set_read` returns the structure in this shape:

| Field | Type | Value |
|---|---|---|
| `groups` | array of objects | 2 items, in the `groups[]` table |
| `attributes` | array of objects | 2 items, in the `attributes[]` table |

`groups[]`, one row per item:

| `id` (number) | `key` (string) | `name` (string) | `position` (number) |
|---|---|---|---|
| `7` | `7` | `General` | `0` |
| `8` | `8` | `Details` | `1` |

`attributes[]`, one row per item:

| `attribute_id` (number) | `code` (string) | `group_key` (string) | `position` (number) |
|---|---|---|---|
| `1` | `name` | `7` | `0` |
| `41` | `fabric` | `8` | `1` |

- `groups[].key` is any text that the attributes use to point at their group. The read uses the group ID as text.
- `attributes[].group_key` names the group of that attribute.
- A new group has no `id` yet. Give it a new key of your own, such as `"new-care"`, and use that key in `group_key`. This lets one call create a group and fill it.
- `position` sorts groups, and sorts attributes. When `position` is left out, Lonio uses the item's place in the list, starting at 0. For attributes this place counts across the whole `attributes` list, not per group.
- Group names must be unique within a set.

## 3. `Lonio:catalog_attribute_set_read`

Lists attribute sets, or returns one with its structure. Read only.

Inputs:

| Name | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | no | One set in full. Leave out to list. |
| `per_page` | integer 1 to 100 | no | Default 20. |
| `page` | integer, at least 1 | no | Default 1. |
| `search` | string | no | Text contained in `code` or `name`. |

List output: `{ "data": [ { "id", "code", "name", "updated_at" } ], "meta": { "total", "per_page", "current_page", "last_page" } }`, newest first.

Single output: `id`, `code`, `name`, `updated_at`, plus `groups` (`id`, `key`, `name`, `position`, sorted by position) and `attributes` (`attribute_id`, `code`, `group_key`, `position`, sorted by position).

To see which assigned attributes are system attributes, list product attributes with `filters: { "is_system": true }`.

Errors: `not_found`, `forbidden`.

## 4. `Lonio:catalog_attribute_set_create`

Creates a set as a copy of the default set.

Inputs:

| Name | Type | Required | Rules |
|---|---|---|---|
| `code` | string | yes | Turned into a slug first (lower case, spaces and underscores become `-`, other symbols removed), then must be unique among sets. |
| `name` | string | yes | |
| `dry_run` | boolean | no | Preview without saving. `would_write.code` shows the final code. |
| `idempotency_key` | string, up to 255 | no | Safe retry. |

What is copied:

- every group of the default set, with the same name and position;
- every attribute assignment of the default set, in the matching new group and at the same position.

The copy is made once. Later changes to the default set do not reach the new set.

Output: `{ "ok": true, "id": "<new set id>", "revision_no": <n> }`. To shape the new set, read it with `Lonio:catalog_attribute_set_read` and change it with `Lonio:catalog_attribute_set_update`.

## 5. `Lonio:catalog_attribute_set_update`

Renames a set or replaces its whole structure.

Inputs:

| Name | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | The set to update. |
| `code` | string | no | New code; slug and uniqueness rules as on create. The set with code `default` keeps its code. |
| `name` | string | no | New name. |
| `groups` | list | with `attributes` | Every group of the set, in order. Each item: `id` (integer or null; an existing group of this set), `key` (string, required), `name` (string, required), `position` (integer, optional). |
| `attributes` | list | with `groups` | Every attribute of the set. Each item: `attribute_id` (integer, required; an existing product attribute), `group_key` (string, required), `position` (integer, optional). |
| `expected_version` | string | no | `updated_at` from your last read. |
| `dry_run` | boolean | no | Preview without saving. |
| `idempotency_key` | string, up to 255 | no | Safe retry. |

Rules:

- `code` and `name` keep their values when not sent.
- `groups` and `attributes` must be sent together, or neither. Sending one alone fails with `validation_failed` ("Send groups and attributes together.").
- Without `groups` and `attributes` the structure stays as it is.
- The update does not take the `code` that the read returns for each attribute, nor `updated_at`. Remove them from the read output before sending; otherwise the call fails with `validation_failed` ("This tool does not take this field.").

What happens when `groups` and `attributes` are sent, in this order:

1. All attribute assignments of the set are removed.
2. Each group in the list is handled in order: a group with `id` gets the sent name and position; a group without `id` is created.
3. Every group of the set that is not in the list is deleted.
4. Each attribute in the list is assigned to the group whose `key` equals its `group_key`. An attribute whose `group_key` matches no group in the list is left out of the set without an error.

Consequences:

- A group left out is deleted. Its attributes leave the set unless they point to another group's key.
- An attribute left out leaves the set.
- Empty `groups` and `attributes` lists remove every group and every attribute from the set.
- Give each group a unique key. When two groups share a key, attributes go to the later one.
- Do not list the same attribute twice; it would be assigned twice.
- Group names must stay unique while the groups are handled in list order. Swapping the names of two existing groups in one call, or creating a new group with the name of a group that is being removed, fails with `internal_error` and saves nothing. Use a temporary name in a first call, or keep the existing group's `id` instead of creating a new one.

Output: `{ "ok": true, "id", "revision_no" }`. A `dry_run` returns `would_write` (the validated payload) and `changed` (differences in `code` and `name`).

Concurrency: the set's `updated_at` changes only when its code or name changes. Structure changes do not change it, so `expected_version` does not detect a concurrent structure change. Read the set right before a structure change.

## 6. What structure changes do to products

- Adding an attribute: products of the set can now hold a value. They have none until one is written. If the attribute is required, every later save of those products' attributes needs a value.
- Removing an attribute: products of the set no longer show or accept it. Their stored values are not deleted; they come back if the attribute is added to the set again.
- Removing a group: same as removing each of its attributes, unless they are moved to another group in the same call.
- Moving an attribute to another group, renaming groups and changing positions only change the arrangement.
- Removing a system attribute such as `name` from a set takes it away from every product of the set. Do not do this unless the user insists.

## 7. Side effects

- After a create, and after an update that changes the code or name or sends the structure, the set is re-indexed for the shop.
- Products are not re-indexed. Each product's shop document reflects the change when that product is next indexed, for example after its next save.
- No email, message or other automation is triggered.

## 8. Errors and what to do

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` | Code taken; `groups` without `attributes` or the reverse; a group `id` that is not a group of this set; an unknown `attribute_id`; missing `key`, `name` or `group_key`; an undeclared field; changing the code of the default set | Correct the listed fields and send again |
| `not_found` | Unknown set `id` | List sets again |
| `conflict` | `expected_version` mismatch, or a reused `idempotency_key` with a different request | Read again and ask the user |
| `forbidden` | Missing product permissions, or no catalog write access | Tell the user; do not retry |
| `internal_error` | Duplicate group names within the set, including a temporary clash while groups are renamed | Make group names unique, then retry with a new key |
| `rate_limited` | Too many writes | Wait, retry with the same key |

## 9. Undoing a change

- Writes return a `revision_no`, but attribute sets are not covered by `Lonio:revision_list` or `Lonio:revision_restore`.
- Before a structure change, keep the full read output. To undo, send the saved `groups` and `attributes` back (without the attribute `code` fields).
- A group that was deleted cannot come back with its old `id`. Send it again without `id`, under a new key, and point its attributes at that key.
- Stored product values of removed attributes return when the attributes are assigned again.
- A set cannot be deleted through Claude. Deleting one is done in the Lonio dashboard.

## 10. Verified examples

The sets below are shortened. A real set usually holds many more attributes, and every one of them must be in the `attributes` list, or it leaves the set.

### Add an attribute to a set

The read of set 3 returned the groups and attributes shown in section 2. Attribute 52 (`weight-grams`) goes into "Details":

| Field | Type | Value |
|---|---|---|
| `id` | string | `3` |
| `groups` | array of objects | 2 items, in the `groups[]` table |
| `attributes` | array of objects | 3 items, in the `attributes[]` table |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `set-3-add-weight-grams` |

`groups[]`, one row per item:

| `id` (number) | `key` (string) | `name` (string) | `position` (number) |
|---|---|---|---|
| `7` | `7` | `General` | `0` |
| `8` | `8` | `Details` | `1` |

`attributes[]`, one row per item:

| `attribute_id` (number) | `group_key` (string) | `position` (number) |
|---|---|---|
| `1` | `7` | `0` |
| `41` | `8` | `1` |
| `52` | `8` | `2` |

### Reorder groups

"Details" moves above "General". The attributes are sent unchanged:

| Field | Type | Value |
|---|---|---|
| `id` | string | `3` |
| `groups` | array of objects | 2 items, in the `groups[]` table |
| `attributes` | array of objects | 3 items, in the `attributes[]` table |
| `idempotency_key` | string | `set-3-reorder-groups` |

`groups[]`, one row per item:

| `id` (number) | `key` (string) | `name` (string) | `position` (number) |
|---|---|---|---|
| `8` | `8` | `Details` | `0` |
| `7` | `7` | `General` | `1` |

`attributes[]`, one row per item:

| `attribute_id` (number) | `group_key` (string) | `position` (number) |
|---|---|---|
| `1` | `7` | `0` |
| `41` | `8` | `1` |
| `52` | `8` | `2` |

### Add a new group and move an attribute into it

| Field | Type | Value |
|---|---|---|
| `id` | string | `3` |
| `groups` | array of objects | 3 items, in the `groups[]` table |
| `attributes` | array of objects | 3 items, in the `attributes[]` table |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `set-3-add-care-group` |

`groups[]`, one row per item:

| `id` (number) | `key` (string) | `name` (string) | `position` (number) |
|---|---|---|---|
| `7` | `7` | `General` | `0` |
| `8` | `8` | `Details` | `1` |
| (absent) | `new-care` | `Care` | `2` |

`attributes[]`, one row per item:

| `attribute_id` (number) | `group_key` (string) | `position` (number) |
|---|---|---|
| `1` | `7` | `0` |
| `41` | `new-care` | `1` |
| `52` | `8` | `2` |

### Rename a set only

| Field | Type | Value |
|---|---|---|
| `id` | string | `3` |
| `name` | string | `Clothing and textiles` |
| `idempotency_key` | string | `set-3-rename` |

### Create a set

| Field | Type | Value |
|---|---|---|
| `code` | string | `clothing` |
| `name` | string | `Clothing` |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `create-set-clothing` |
