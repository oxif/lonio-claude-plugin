# Tasks and housekeeping

## Contents

- [Task types](#task-types)
- [Tasks](#tasks)
- [Task statuses and allowed changes](#task-statuses-and-allowed-changes)
- [Effects on rooms](#effects-on-rooms)
- [Tasks the store plans by itself](#tasks-the-store-plans-by-itself)
- [Task automations do not run](#task-automations-do-not-run)
- [Lonio:reservation_task_type_read](#lonioreservation_task_type_read)
- [Lonio:reservation_task_read](#lonioreservation_task_read)
- [Lonio:reservation_task_create](#lonioreservation_task_create)
- [Lonio:reservation_task_update](#lonioreservation_task_update)
- [Lonio:reservation_task_action](#lonioreservation_task_action)
- [Example: a cleaning task, started and completed](#example-a-cleaning-task-started-and-completed)
- [Errors](#errors)

## Task types

A task type is a kind of work, such as cleaning, setup or inspection. The store creates and names its task types in the dashboard; Claude can only read them. Each type has a unique `name`, a `description` and an active flag (`status`). Only active types can be used for new tasks.

Some exact, lower-case names have built-in meaning:

| Type name | Meaning in Lonio |
|---|---|
| `cleaning` | Completing it on a room sets the room to `inspected`. The store plans it after a booking ends. |
| `housekeeping` | Same effect as `cleaning` on completion. The store plans it for maintenance windows and during stays. |
| `setup` | Completing it on a room sets the room to `available`. The store plans it before a booking starts. |
| `follow_up`, `service`, `checkout` | Used by the store's automatic task planning (see below). |

A type with another name (or another spelling, such as "Cleaning") has no such effect.

## Tasks

A task is work on one resource, optionally for one booking, between `start_at` and `end_at`.

| Field | Meaning |
|---|---|
| `id` | Task ID. |
| `type_id` | The task type. |
| `resource_id` | The resource the work is on. |
| `event_id` | The booking the task belongs to, or null. |
| `status` | `new`, `in_progress`, `completed`, `cancelled`. |
| `start_at`, `end_at` | When the work is planned (server offset in output). |
| `description` | Free text. |
| `assigned` | Whether a staff member is assigned. Who it is is never shown. |
| `updated_at` | Use as `expected_version`. |

A task's history and comments are kept but not returned by any tool here.

## Task statuses and allowed changes

| From | `start` (to `in_progress`) | `complete` (to `completed`) | `cancel` (to `cancelled`) | `reopen` (to `new`) |
|---|---|---|---|---|
| `new` | yes | yes | yes | yes |
| `in_progress` | yes | yes | yes | yes |
| `completed` | no | yes | no | yes |
| `cancelled` | no | no | yes | yes |

Repeating the current status is allowed and is recorded again (for a `complete`, the room effects run again). A refused change fails with `validation_failed` on `status`: "Reservation task cannot transition from X to Y." To restart a completed or cancelled task, `reopen` it first.

## Effects on rooms

After every status change of a task on a room:

- `complete` on a task of type `cleaning` or `housekeeping`: the room becomes `inspected`, unless it is `occupied`, `out_of_service` or `blocked`.
- `complete` on a task of type `setup`: the room becomes `available`, under the same condition.
- Then, and after every other status change, the room state is recomputed: `out_of_service` during a running maintenance window, `blocked` during a running blackout, `occupied` while a guest is checked in, otherwise `available`; a `dirty`, `cleaning` or `inspected` room keeps its state.

Tasks on tables, staff, vehicles and generic resources do not change any state.

## Tasks the store plans by itself

Where the store has task types with the names above, it plans tasks automatically:

- from bookings: a follow-up before a draft or pending booking expires; setup 30 minutes before a pending or confirmed booking; service during confirmed dining and appointment bookings; housekeeping and guest service during a checked-in stay; checkout at the end of stays, dining sessions and rentals; a vehicle inspection at the end of rentals; cleaning for one hour after a booking is completed, a no-show or a check-out; a follow-up after a booking closes;
- from maintenance windows: one `housekeeping` task for the window.

These tasks appear in `Lonio:reservation_task_read`. The store's automation keeps them in line with their booking or window, about every ten minutes and after each change: it can reset their times and description, and it cancels open ones that are no longer needed, for example when a booking is cancelled. Edits you make to such tasks can be replaced. Their status is kept.

## Task automations do not run

The store can set up its own automation rules for task events (task created, task changed, task status changed), for example rules that send guest messages, queue webhooks or sync channels. These rules do not run for tasks created, changed or moved through Claude. If the user relies on them, say so, and suggest making that change in the dashboard instead.

The built-in effects on rooms (above) do run.

## Lonio:reservation_task_type_read

Lists task types or returns one. Read only.

| Input | Type | Notes |
|---|---|---|
| `id` | string | One type. |
| `search` | string | Part of the name. |
| `filters.status` | boolean | `true` for active types only. |
| `per_page` | integer 1 to 100 | Default 20. |
| `page` | integer | Default 1. |

Each type: `id`, `name`, `description`, `status` (true when active). Translated names are not returned.

Errors: `not_found`, `forbidden` (no permission to view task types).

## Lonio:reservation_task_read

Lists tasks or returns one. Read only.

| Input | Type | Notes |
|---|---|---|
| `id` | string | One task. |
| `search` | string | Part of the description. |
| `filters.resource_id` | string | Tasks on one resource. |
| `filters.event_id` | string | Tasks of one booking (booking ID). |
| `filters.type_id` | string | Tasks of one type. |
| `filters.status` | `new`, `in_progress`, `completed`, `cancelled` | |
| `per_page` | integer 1 to 100 | Default 20. |
| `page` | integer | Default 1. |

Lists are newest created first, with `data` and `meta`. There is no date filter. Output fields as in [Tasks](#tasks). To show type names, look up `type_id` with `Lonio:reservation_task_type_read`.

Errors: `not_found`, `forbidden` (no permission to view tasks).

## Lonio:reservation_task_create

Creates a task with status `new`. It cannot be assigned to a person here; assignment happens in the dashboard.

| Input | Type | Rules |
|---|---|---|
| `type_id` | string, required | An active task type. |
| `resource_id` | string or null | Required unless `event_id` is given; then it defaults to the booking's resource. If both are given, the booking must be on this resource. |
| `event_id` | string or null | The booking the task belongs to. |
| `start_at` | ISO 8601 | Required unless `event_id` is given. Leave it out (do not send null) to take the booking's start. |
| `end_at` | ISO 8601 | Same, with the booking's end. Must be after `start_at`. |
| `description` | string or null | Free text. |
| `dry_run` | boolean | Checks the input format and that the IDs exist. Whether the type is active, the booking matches the resource and the times are complete is checked only on the real write. |
| `idempotency_key` | string, max 255 | Recommended. |

Times without an offset are read in the booking's time zone, otherwise in the server's default zone (on update: the booking's zone, then the task's stored zone, then the server default). Always send the offset.

Output: `ok`, `id`, `revision_no`.

Side effects: the task and a "created" history entry are saved. No task automation rules run. No room state changes on create.

Undo: there is no delete tool. Cancel the task with `Lonio:reservation_task_action` (`cancel`).

## Lonio:reservation_task_update

Changes a task. Fields that are not sent keep their values. Status and assignment cannot be changed here; use `Lonio:reservation_task_action` for status.

| Input | Notes |
|---|---|
| `id` | Required. |
| `type_id` | Another task type. A new type must be active. |
| `resource_id` | Another resource. Must match the task's booking, if it has one. |
| `event_id` | Another booking, or null to detach the task from its booking. |
| `start_at`, `end_at` | New times. Do not send null: that fails with "A reservation task start time is required" (or end time). |
| `description` | New text, or null to clear it. |
| `expected_version` | Recommended: `updated_at` from your read. |
| `dry_run`, `idempotency_key` | Optional. |

Output: `ok`, `id`, `revision_no`.

Side effects: an "updated" history entry. No task automation rules run.

Undo: `Lonio:revision_restore` with `type: "reservation_task"` and the earlier `revision_no`. It restores type, resource, booking, times and description, not the status.

## Lonio:reservation_task_action

Starts, completes, cancels or reopens a task, or adds a comment. An action: no `dry_run` (refused with `dry_run_unsupported`), no `expected_version`.

| Input | Type | Rules |
|---|---|---|
| `id` | string, required | The task. |
| `action` | `start`, `complete`, `cancel`, `reopen`, `comment`, required | |
| `comment` | string | Required and not empty for `comment`. Ignored otherwise. |
| `idempotency_key` | string, max 255 | Recommended. |

Permissions: the user needs to be allowed to view tasks, and for `start`, `complete`, `cancel` and `reopen` to manage task statuses; for `comment`, to comment on or update tasks.

Effects:

- `start`, `complete`, `cancel`, `reopen`: status change as in the table above, a history entry, then the room effects.
- `comment`: adds the comment to the task's history. Comments cannot be read back through Claude. Do not put guest personal data in comments.

Output: `ok`, `id`, `revision_no`.

Undo: run the opposite action (`reopen` after `complete` or `cancel`). A room state changed by a completion is not changed back by a `reopen`; set it with `Lonio:reservation_room_state_update` if needed. Revision tools do not restore task status.

## Example: a cleaning task, started and completed

1. Find the cleaning type:

| Field | Type | Value |
|---|---|---|
| `search` | string | `cleaning` |
| `filters.status` | boolean | `true` |

Use the `id` of the type whose `name` is exactly `cleaning`.

2. Create the task on the room:

| Field | Type | Value |
|---|---|---|
| `type_id` | string | `<cleaning type id>` |
| `resource_id` | string | `<room id>` |
| `start_at` | string | `2026-12-15T13:00:00+01:00` |
| `end_at` | string | `2026-12-15T14:00:00+01:00` |
| `description` | string | `Clean room 204 after the repair` |
| `idempotency_key` | string | `cleaning-room-204-2026-12-15` |

Result: `{ "ok": true, "id": "<task id>", "revision_no": 1 }`.

3. Start it when the cleaner begins:

| Field | Type | Value |
|---|---|---|
| `id` | string | `<task id>` |
| `action` | string | `start` |
| `idempotency_key` | string | `start-cleaning-room-204-2026-12-15` |

4. Complete it:

| Field | Type | Value |
|---|---|---|
| `id` | string | `<task id>` |
| `action` | string | `complete` |
| `idempotency_key` | string | `complete-cleaning-room-204-2026-12-15` |

The room becomes `inspected` unless it is `occupied`, `out_of_service` or `blocked`. Check `room_state` with `Lonio:reservation_resource_read`.

A task for a booking, taking its times from the booking:

| Field | Type | Value |
|---|---|---|
| `type_id` | string | `<setup type id>` |
| `event_id` | string | `<booking id>` |
| `description` | string | `Set up a high chair` |
| `idempotency_key` | string | `setup-highchair-<booking id>` |

## Errors

| Code and message | Cause | What to do |
|---|---|---|
| `validation_failed`, `resource_id`: "A reservation task requires a reservation resource or linked event." | Neither `resource_id` nor `event_id` | Ask which resource or booking. |
| `validation_failed`, `resource_id`: "The selected reservation event belongs to a different resource." | Booking and resource do not match | Leave `resource_id` out or fix it. |
| `validation_failed`, `type_id`: "Inactive reservation task types cannot be assigned to tasks." | The type is inactive | Pick an active type; types are activated in the dashboard. |
| `validation_failed`, `start_at` / `end_at`: required, or end not after start | Missing times without a booking, null sent, or wrong order | Send both times, or leave them out for a booking task. |
| `validation_failed`, `status`: "Reservation task cannot transition from X to Y." | Not allowed (see table) | `reopen` first, or pick another action. |
| `validation_failed`, `comment` | Empty comment | Ask for the text. |
| `dry_run_unsupported` | `dry_run` on the action tool | Call without it. |
| `conflict` | `expected_version` mismatch, or `idempotency_key` reused for a different request | Read again; use a new key. |
| `forbidden` | Missing permission | Tell the user. |
| `not_found` | Unknown `id` | List again. |
