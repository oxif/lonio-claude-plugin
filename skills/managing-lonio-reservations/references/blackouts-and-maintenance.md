# Blackouts and maintenance windows

## Contents

- [Blackout or maintenance window](#blackout-or-maintenance-window)
- [Status](#status)
- [Existing bookings](#existing-bookings)
- [Room states](#room-states)
- [The housekeeping task of a maintenance window](#the-housekeeping-task-of-a-maintenance-window)
- [Automations that run](#automations-that-run)
- [Writing times](#writing-times)
- [Read tools](#read-tools)
- [Create tools](#create-tools)
- [Update tools](#update-tools)
- [Delete tools](#delete-tools)
- [Examples](#examples)
- [Errors](#errors)

## Blackout or maintenance window

Both block one resource between `start_at` and `end_at`. They differ in who they stop and what else they do.

| | Blackout | Maintenance window |
|---|---|---|
| Typical use | Commercial closure: a private event, a closed terrace, a day off | Technical closure: repairs, renovation, deep cleaning |
| Stops online bookings by guests | Yes | Yes |
| Stops bookings by staff and by Claude | No, for blackouts made through Claude | Yes |
| Shows in `Lonio:reservation_availability_read` | No, for blackouts made through Claude | Yes, as a block of type `maintenance` |
| Room state while running (rooms only) | `blocked`; the room can still be booked | `out_of_service`; the room cannot be booked at all |
| Task | None | A task of the store's task type named `housekeeping`, for the same time |
| Existing bookings | Unchanged | Unchanged |

A blackout record can also be set to stop staff bookings, and a maintenance window to let them through. Those settings and the titles or notes of these records cannot be set through Claude. When a blackout stops staff bookings, availability lists it with `blocks_admin: true`.

Choose:

- The resource must not be sold online for a while, but staff may still seat guests: blackout.
- Nobody may book it, or a room needs repairs: maintenance window.
- Only the cleaning state of a room changes: no blackout or maintenance; see room states in the resources reference.

## Status

`status`: `scheduled`, `cancelled`, `completed`. Only `scheduled` blocks. Status never changes by itself: a past window stays `scheduled` and simply no longer overlaps future times. Leaving `status` out on create stores `scheduled`.

## Existing bookings

Creating or changing a blackout or maintenance window never moves, cancels or notifies existing bookings. Before you create one:

1. List the resource's bookings with `Lonio:reservation_booking_read` (`filters.resource_id`) and compare `start_at`/`end_at` with the window. Bookings that hold time are those in `draft` (unexpired), `pending`, `confirmed`, `accepted`, `deposit_open` and `deposit_paid`.
2. Tell the user about every overlapping booking by booking number and time. Moving or cancelling them happens in the dashboard.

## Room states

For rooms, the store recomputes the room state after each create and update, and regularly (about every ten minutes):

- during a running scheduled maintenance window: `out_of_service`;
- during a running scheduled blackout: `blocked`;
- afterwards: `occupied` if a guest is checked in, otherwise `available` (a `dirty`, `cleaning` or `inspected` room keeps its state).

A window that starts later changes the state only once it starts. While a room is `out_of_service`, no booking of it can be made or changed, for any date.

## The housekeeping task of a maintenance window

- When a maintenance window is `scheduled` and the store has a task type named `housekeeping`, the store plans one task of that type on the resource, for the same start and end. Its description is "Maintenance task for" and the resource name.
- Changing the window's times moves the task.
- Setting the window to `cancelled` or `completed` cancels the task if it is still open. If the work was done, complete the task first with `Lonio:reservation_task_action`.
- If the store has no `housekeeping` task type, no task is planned.
- If the store's `housekeeping` task type is inactive, the task cannot be planned, and the create (or an update of a window that has no task yet) fails with `validation_failed` on `type_id` ("Inactive reservation task types cannot be assigned to tasks."). The type is activated in the dashboard.
- Send `status: "scheduled"` explicitly on create. Without it, the task is planned only on the store's next automation run, about ten minutes later.
- The store's automation keeps this task in line with the window. Changes you make to its times or description can be replaced on the next run.

Find the task with `Lonio:reservation_task_read`, `filters.resource_id` and the `housekeeping` type ID from `Lonio:reservation_task_type_read`.

## Automations that run

- Create and update run the store's own reservation automation rules for "blackout created", "blackout updated", "maintenance created" or "maintenance updated". Depending on how the store set them up, those rules can create tasks or notifications, set room states, queue webhooks, sync channels, create further blackouts or change bookings. Tell the user that their automation rules may react.
- Delete runs none of these.
- No tool sends a message itself.

## Writing times

Send ISO 8601 times with an offset. For blackouts and maintenance windows, use the same offset that the read tools return for this store (for example `+00:00`), converting the user's local time to it. After writing, read the record back and check that `start_at` and `end_at` are what the user meant. `end_at` must be after `start_at`.

## Read tools

`Lonio:reservation_blackout_read` and `Lonio:reservation_maintenance_read` work the same way. Read only.

| Input | Type | Notes |
|---|---|---|
| `id` | string | One record. |
| `filters.resource_id` | string | Records of one resource. |
| `filters.status` | `scheduled`, `cancelled`, `completed` | |
| `per_page` | integer 1 to 100 | Default 20. |
| `page` | integer | Default 1. |

No text search and no date filter. Lists are newest created first, with `data` and `meta`.

Each record: `id`, `resource_id`, `status`, `start_at`, `end_at` (server offset), `note` (a stored note, or null; it cannot be set here), `updated_at` (use it as `expected_version`).

Errors: `not_found`, `forbidden`.

## Create tools

`Lonio:reservation_blackout_create` and `Lonio:reservation_maintenance_create`.

| Input | Type | Rules |
|---|---|---|
| `resource_id` | string, required | An existing resource. One resource per record; create one record per resource. |
| `status` | `scheduled`, `cancelled`, `completed` | Send `scheduled`. |
| `start_at` | ISO 8601, required | See [Writing times](#writing-times). |
| `end_at` | ISO 8601, required | After `start_at`. |
| `dry_run` | boolean | Checks the input only; it does not plan tasks or run rules. |
| `idempotency_key` | string, max 255 | Recommended. |

Output: `ok`, `id`, `revision_no` (preview: `dry_run`, `valid`, `operation`, `would_write`).

Side effects: the block applies at once; room state recomputed (rooms); for maintenance, the housekeeping task; the store's automation rules (see above).

Before creating: check overlapping bookings, show the user the resource, times and effect (who can no longer book), and wait for a clear yes. A blackout changes what guests can book online.

Undo: set it to `cancelled` with the update tool, or, after the user confirms, delete it (see delete tools).

## Update tools

`Lonio:reservation_blackout_update` and `Lonio:reservation_maintenance_update`. Fields that are not sent keep their values.

| Input | Notes |
|---|---|
| `id` | Required. |
| `resource_id`, `status`, `start_at`, `end_at` | Optional. Same rules as create. |
| `expected_version` | Recommended: `updated_at` from your read. |
| `dry_run`, `idempotency_key` | Optional. The preview shows `changed` for the fields that change. |

Output: `ok`, `id`, `revision_no`.

Common changes:

- End a window early: send `end_at` (the new end).
- Call it off: `status: "cancelled"`. The time is free again, the maintenance task is cancelled and the room state is recomputed.
- Mark it done: `status: "completed"`. Same effect on blocking and on an open maintenance task.

Side effects: room state recomputed; maintenance task created, moved or cancelled; the store's automation rules for updates run.

Undo: `Lonio:revision_restore` with `type: "blackout"` or `type: "maintenance"` and the `revision_no` before your change. The restore runs the same update path, so the side effects run again.

## Delete tools

`Lonio:reservation_blackout_delete` and `Lonio:reservation_maintenance_delete`.

| Input | Notes |
|---|---|
| `id` | Required. |
| `expected_version` | Recommended: `updated_at` from your read. |

Output: `ok`, `id`, `revision_no`, `recoverable: true`.

There is no preview. These tools ignore `dry_run`: a call with `dry_run: true` deletes the record like any other call. Never call a delete to test or preview it. Before calling, show the user the record (resource, times, status) and wait for a clear yes.

Delete only removes the record. The time is bookable again at once, but:

- no automation rules run;
- the open housekeeping task of a maintenance window stays open;
- a room state set by the window is not recomputed at once.

So set `status: "cancelled"` with the update tool first, and delete only if the user wants the record gone and has confirmed.

Undo: `Lonio:revision_restore_deleted` with `type: "blackout"` or `type: "maintenance"` recreates the record from its delete revision, with a new ID, through the normal create path, so the create side effects run again. See the `undoing-lonio-changes` skill.

## Examples

Server offset in these examples: `+00:00`, as the read tools showed. The user's local time is UTC+1.

A maintenance window for a room, 09:00 to 13:00 local time:

| Field | Type | Value |
|---|---|---|
| `resource_id` | string | `<room id>` |
| `status` | string | `scheduled` |
| `start_at` | string | `2026-12-15T08:00:00+00:00` |
| `end_at` | string | `2026-12-15T12:00:00+00:00` |
| `idempotency_key` | string | `maintenance-room-204-2026-12-15` |

Result: `{ "ok": true, "id": "<maintenance id>", "revision_no": 1 }`. Then check the housekeeping task with `Lonio:reservation_task_read` (`filters.resource_id`).

A blackout that closes a terrace table to online guests for a whole day (local midnight to midnight):

| Field | Type | Value |
|---|---|---|
| `resource_id` | string | `<table id>` |
| `status` | string | `scheduled` |
| `start_at` | string | `2026-12-23T23:00:00+00:00` |
| `end_at` | string | `2026-12-24T23:00:00+00:00` |
| `idempotency_key` | string | `blackout-terrace-7-2026-12-24` |

Cancelling the maintenance window:

| Field | Type | Value |
|---|---|---|
| `id` | string | `<maintenance id>` |
| `status` | string | `cancelled` |
| `expected_version` | string | `<updated_at from the read>` |
| `idempotency_key` | string | `cancel-maintenance-room-204-2026-12-15` |

## Errors

| Code | Cause | What to do |
|---|---|---|
| `validation_failed` | Unknown `resource_id`; `end_at` not after `start_at`; wrong `status`; inactive `housekeeping` task type (maintenance); an argument the tool does not take | Fix the listed fields, or tell the user what must change in the dashboard. |
| `conflict` | `expected_version` does not match; the record changed | Read again, tell the user, ask before retrying. |
| `not_found` | Unknown `id` | List again. |
| `forbidden` | No permission to view, create, update or delete blackouts or maintenance windows | Tell the user. |
| `rate_limited` | Too many writes in a minute | Wait, retry with the same `idempotency_key`. |
