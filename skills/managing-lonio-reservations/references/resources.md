# Bookable resources and room states

## Contents

- [What a resource is](#what-a-resource-is)
- [Resource types and the rules they bring](#resource-types-and-the-rules-they-bring)
- [Resource fields](#resource-fields)
- [Groups](#groups)
- [Names per language (labels)](#names-per-language-labels)
- [Plan limit](#plan-limit)
- [Lonio:reservation_resource_read](#lonioreservation_resource_read)
- [Lonio:reservation_resource_create](#lonioreservation_resource_create)
- [Lonio:reservation_resource_update](#lonioreservation_resource_update)
- [Lonio:reservation_room_state_update](#lonioreservation_room_state_update)
- [Room states](#room-states)
- [Example: a table for four](#example-a-table-for-four)
- [Errors](#errors)

## What a resource is

A resource is anything a guest can book: a table, a hotel room, a staff member, a vehicle, or anything else (generic). Every booking, blackout, maintenance window and task belongs to one resource.

A resource can be booked only when its `status` is `active`. Draft and inactive resources do not appear in availability and cannot be booked.

## Resource types and the rules they bring

The `type` sets the defaults and the booking workflow. It is set on create (default `generic`). It can be changed on update, but that changes the rules for every future booking of that resource, so confirm with the user first.

| `type` | Workflow | Party size needed to book | Guest needed before confirmation | Guest document needed before confirmation | Default slot interval | Default minimum duration | Other defaults |
|---|---|---|---|---|---|---|---|
| `table` | dining session | yes | no | no | 30 min | 30 min | none |
| `room` | stay | no | yes | no | 60 min | 60 min | has a room state |
| `staff` | appointment | no | yes | no | 30 min | 30 min | capacity 1, maximum party size 1 |
| `vehicle` | rental | no | yes | yes | 60 min | 60 min | none |
| `generic` | generic reservation | no | no | no | 60 min | 30 min | none |

What this means in practice:

- A booking of a table is refused without `party_size`.
- Bookings made through Claude are drafts without guests. Rooms, staff and vehicles need a guest (vehicles also a guest document) before staff can confirm them in the dashboard. Tables and generic resources can be confirmed without a guest.
- Only rooms have a room state that affects booking. A room in `out_of_service` cannot be booked at all, for any date.
- For `staff` and `vehicle` resources, `online_bookable`, `exclusive_only` and `min_party_size` are stored but not applied. These resources always count as bookable online, not exclusive, and without a minimum party size.
- Without a value, a resource has no capacity limit, no maximum duration and no party size limits, except the staff defaults above.

`Lonio:reservation_availability_read` (window mode) returns the effective values per resource in `configuration`, the type's features in `capabilities` and the workflow rules in `workflow`. Read them there when you need the values that actually apply.

## Resource fields

All booking limits live inside the `additional` object. Write tools accept only the keys listed here. Any other key is refused with "This tool does not take this field."

| Field | Type | Meaning and rules |
|---|---|---|
| `name` | string | Name staff see. Required on create. |
| `type` | `generic`, `room`, `table`, `staff`, `vehicle` | See the table above. Default `generic` on create. |
| `status` | `draft`, `active`, `inactive` | Only `active` can be booked. On create, leaving it out makes a draft. `active` is set with it: `active` gives true, `draft` and `inactive` give false. |
| `group_id` | string or null | ID of an existing resource group. Null takes the resource out of its group. |
| `additional.capacity` | integer of at least 1, or null | Largest party the resource seats. |
| `additional.min_party_size` | integer of at least 1, or null | Smallest party guests may book online. Bookings by staff and by Claude ignore it. Must not be greater than `capacity`. |
| `additional.max_party_size` | integer of at least 1, or null | Largest party for every booking, online or by staff. Must not be greater than `capacity`. |
| `additional.slot_interval_minutes` | integer of at least 1, or null | Step between the start times that availability offers. |
| `additional.min_duration_minutes` | integer of at least 1, or null | Shortest allowed booking. |
| `additional.max_duration_minutes` | integer of at least 1, or null | Longest allowed booking. Must not be smaller than `min_duration_minutes`. |
| `additional.online_bookable` | boolean or null | `false`: guests cannot book it on the online booking page and do not see it there. Staff and Claude can still book it. Default `true`. |
| `additional.exclusive_only` | boolean or null | Marks a resource that is offered only as a whole, exclusive booking. It is stored and reported; the booking checks in this connector do not enforce it. Default `false`. |
| `labels` | list of `{ "locale_id": integer, "value": string }` | Name per store language. When sent, the list replaces all current labels. |

The cross checks (party sizes against capacity, maximum against minimum duration) are made with the stored values merged with the values you send.

To go back to a type default, set the default value from the table above. Do not rely on sending null.

Not settable through Claude (dashboard only):

- the capacity on request: a larger party that staff may seat. Bookings by staff and Claude may use it. Availability output shows it as `capacity_on_request`;
- member resources: the resources a container holds (for example the tables in a room). Booking a container also holds its members, and booking a member blocks its container. Availability output shows them as `member_resource_ids`;
- the tie to a floor-plan table, a product or a staff user account;
- deleting a resource.

## Groups

A group gathers resources, such as a dining room, a terrace or a floor. Groups are created and named in the dashboard. No tool lists groups.

To find a group ID:

1. List resources with `Lonio:reservation_resource_read` and read their `group_id`. Ask the user which resources belong to the group they mean.
2. In a venue that books by service day, `Lonio:reservation_availability_read` with `mode: "service"` returns `group: { "id", "name" }` for each resource, so you can match a group by name.

Then filter with `filters.group_id`, or check a whole group at once with `group_id` in `Lonio:reservation_availability_read`.

## Names per language (labels)

`locale_id` is a store language ID (an integer). No tool lists these IDs. Read one resource by `id`: its `labels` show the `locale_id` values in use. Copy them. If no resource has labels yet, leave `labels` out and tell the user to add translated names in the dashboard.

## Plan limit

The store's plan decides how many resources it may have. Every resource counts, whatever its status. When the limit is reached, `Lonio:reservation_resource_create` fails with the error code `plan_limit_reached` and a message that names the limit. Changing the plan happens outside Claude. A `dry_run` does not check the limit.

## Lonio:reservation_resource_read

Lists resources or returns one in full. Read only.

Inputs:

| Input | Type | Notes |
|---|---|---|
| `id` | string, optional | One resource in full, including `labels`. Leave out to list. |
| `search` | string, optional | Part of the name. |
| `type` in `filters` | enum, optional | `generic`, `room`, `table`, `staff`, `vehicle`. |
| `status` in `filters` | enum, optional | `draft`, `active`, `inactive`. |
| `group_id` in `filters` | string, optional | Resources of one group. |
| `active` in `filters` | boolean, optional | The bookable flag. |
| `per_page` | integer 1 to 100, optional | Default 20. |
| `page` | integer, optional | Default 1. |

Lists are newest first and return `data` and `meta` (`total`, `per_page`, `current_page`, `last_page`).

Each resource has: `id`, `name`, `type`, `status`, `active`, `room_state` (rooms; usually null for other types), `group_id`, `capacity`, `min_party_size`, `max_party_size`, `slot_interval_minutes`, `min_duration_minutes`, `max_duration_minutes`, `online_bookable`. A single read adds `labels` (`locale_id`, `value`).

The limit fields show the stored values. Null means "not set", so the type default applies. `exclusive_only`, the capacity on request and member resources are not in this output; window-mode availability shows them.

This output has no `updated_at`, so there is no value for `expected_version` on resource updates. Leave `expected_version` out, and read the resource again right before you change it.

Errors: `not_found` for an unknown `id`, `forbidden` without permission to view resources.

## Lonio:reservation_resource_create

Adds a resource within the plan limit.

Inputs: `name` (required), `type`, `group_id`, `status`, `additional` (the eight keys above), `labels`, `dry_run`, `idempotency_key`. See [Resource fields](#resource-fields) for each.

Output: `ok`, `id`, `revision_no`. With `dry_run: true`: `ok`, `dry_run`, `valid`, `operation: "create"` and `would_write` (the validated payload). Nothing is saved.

Side effects:

- Open staff screens get a live update.
- Nothing is sent to guests.

Before you create:

- Send `status: "active"` if the resource should be bookable right away. Without it the resource is a draft.
- Confirm name, type and limits with the user.

Undo: there is no delete tool. If it was created by mistake, set `status: "inactive"` with `Lonio:reservation_resource_update` and tell the user it can be deleted in the dashboard.

## Lonio:reservation_resource_update

Changes a resource. Fields that are not sent keep their values.

Inputs:

| Input | Notes |
|---|---|
| `id` | Required. |
| `name`, `type`, `group_id`, `status` | Optional. See [Resource fields](#resource-fields). |
| `additional` | Optional. Only the keys you send change; the other stored keys stay. |
| `labels` | Optional. When sent, replaces all labels. Send the full list. An empty list removes all labels. |
| `expected_version` | Optional. The read tool does not return `updated_at`, so leave it out. |
| `dry_run`, `idempotency_key` | Optional. The preview adds `changed` (old and new value of changed top-level fields; nested `additional` changes are in `would_write`). |

Output: `ok`, `id`, `revision_no`.

Side effects and behaviour:

- Open staff screens get a live update.
- Setting `status` to `inactive` or `draft` stops new bookings. Existing bookings stay as they are; nothing is cancelled. Check `Lonio:reservation_booking_read` with `filters.resource_id` first and tell the user about future bookings.
- New limits apply to new bookings and to later changes of existing bookings. Existing bookings are not checked again.
- Changing `type` changes the defaults and the workflow (for example whether a guest is needed before confirmation).

Undo: `Lonio:revision_restore` with `type: "reservation_resource"` and the `revision_no` before your change (see the `undoing-lonio-changes` skill). A restore brings back name, type, group, status, limits and labels. It does not bring back a room state.

## Lonio:reservation_room_state_update

Sets the housekeeping state of a room. An action: no `dry_run` (refused with `dry_run_unsupported`), no `expected_version`.

Inputs:

| Input | Type | Notes |
|---|---|---|
| `id` | string, required | The room. |
| `room_state` | enum, required | `available`, `occupied`, `dirty`, `cleaning`, `inspected`, `out_of_service`, `blocked`. |
| `idempotency_key` | string, optional | Recommended. |

Output: `ok`, `id`, `revision_no`.

The tool does not check the resource type. Use it only for resources of type `room`; other types ignore the state when booking.

The user needs the dashboard permission to manage room states; otherwise the result is `forbidden`.

Side effects:

- Open staff screens get a live update.
- `out_of_service` stops every new booking of the room, for any date, until the state changes. A booking or draft change on that room fails with "Selected resource is out of service."
- No other state stops bookings.
- The store's automation can change the state again. See [Room states](#room-states).

Undo: set the previous state again with this tool. `Lonio:revision_restore` does not restore room states.

## Room states

| `room_state` | Meaning |
|---|---|
| `available` | Ready for the next guest. |
| `occupied` | A guest is in the room. Set when a stay is checked in. |
| `dirty` | Needs cleaning. Set when a stay is checked out. |
| `cleaning` | Being cleaned. |
| `inspected` | Cleaned and checked. Set when a task of the type named `cleaning` or `housekeeping` on the room is completed. |
| `out_of_service` | Cannot be booked. Set while a scheduled maintenance window is running. |
| `blocked` | Blocked for a time. Set while a scheduled blackout is running. Bookings are still possible. |

Changes the store makes by itself:

- Checking a stay in sets `occupied`; checking it out sets `dirty`.
- Completing a `cleaning` or `housekeeping` task sets `inspected`, and completing a `setup` task sets `available`, unless the room is `occupied`, `out_of_service` or `blocked`.
- The store's automation recomputes room states about every ten minutes for rooms with current or upcoming bookings, maintenance windows or blackouts, after changes to those, and when a task on the room changes status. It sets `out_of_service` during a running scheduled maintenance window, `blocked` during a running scheduled blackout, `occupied` while a guest is checked in, and otherwise `available`. It keeps `dirty`, `cleaning` and `inspected` when the result would be `available`.

So a manual `occupied`, `blocked` or `out_of_service` without a matching stay, blackout or maintenance window can be reset to `available`. To take a room out of service for a time, create a maintenance window instead.

Typical cycle: `available` → check-in → `occupied` → check-out → `dirty` → `cleaning` (set by hand) → complete the cleaning task → `inspected` → complete a setup task or set by hand → `available`.

## Example: a table for four

A table in an existing group that seats two to four guests, offered every 15 minutes, for 90 to 150 minutes. First as a preview:

| Field | Type | Value |
|---|---|---|
| `name` | string | `Table 12` |
| `type` | string | `table` |
| `status` | string | `active` |
| `group_id` | string | `<group id from Lonio:reservation_resource_read>` |
| `additional.capacity` | number | `4` |
| `additional.min_party_size` | number | `2` |
| `additional.max_party_size` | number | `4` |
| `additional.slot_interval_minutes` | number | `15` |
| `additional.min_duration_minutes` | number | `90` |
| `additional.max_duration_minutes` | number | `150` |
| `additional.online_bookable` | boolean | `true` |
| `additional.exclusive_only` | boolean | `false` |
| `dry_run` | boolean | `true` |

Checks: `max_party_size` and `min_party_size` are not greater than `capacity`; `max_duration_minutes` is not smaller than `min_duration_minutes`; `group_id` must exist. Then send the same payload without `dry_run` and with a new `idempotency_key`.

To add translated names, add `"labels": [{ "locale_id": <id from an existing resource>, "value": "Tisch 12" }]`.

Raising the capacity later (only the sent key changes):

| Field | Type | Value |
|---|---|---|
| `id` | string | `<resource id>` |
| `additional.capacity` | number | `6` |
| `additional.max_party_size` | number | `6` |
| `idempotency_key` | string | `table-12-capacity-6` |

## Errors

| Code | Typical cause | What to do |
|---|---|---|
| `validation_failed` | Missing `name`; a party size above `capacity`; maximum below minimum duration; unknown `group_id` or `locale_id`; a key that is not accepted | Fix the listed fields. |
| `plan_limit_reached` | The plan's resource limit is reached | Tell the user; the plan is changed outside Claude. |
| `not_found` | Unknown `id` | List resources again. |
| `forbidden` | The user lacks the permission (view, create, update resources, or manage room states) | Tell the user; do not retry. |
| `dry_run_unsupported` | `dry_run` sent to `Lonio:reservation_room_state_update` | Call it without `dry_run` after the user confirms. |
| `conflict` | The same `idempotency_key` was used for a different request, or the record changed | Use a new key, or read again. |
| `rate_limited` | Too many writes in a minute | Wait and retry with the same `idempotency_key`. |
