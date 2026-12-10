# Lonio:reports_reservation_read

## Contents

- [What it does](#what-it-does)
- [Inputs](#inputs)
- [Terms](#terms)
- [overview](#overview)
- [demand](#demand)
- [occupancy](#occupancy)
- [tasks](#tasks)
- [events](#events)
- [Presenting reservation figures](#presenting-reservation-figures)
- [Errors](#errors)

## What it does

Returns reservation figures for a date range: an overview, demand, occupancy, tasks, or bookings per day.

- Read only. Changes nothing.
- Offered only when the store has reservations, and off until a store admin switches it on.
- Counts and rates only. Guests are never named.
- Permission: `occupancy` needs the user's permission to list resources, `tasks` to list tasks, the others to list bookings.

## Inputs

| Field | Type | Required | Rules |
|---|---|---|---|
| `report` | string | yes | `overview`, `demand`, `occupancy`, `tasks` or `events`. |
| `start` | string | yes | First day, `Y-m-d`. |
| `end` | string | yes | Last day, `Y-m-d`. On or after `start`, and at most one year after it. |
| `timezone` | string | no | A time zone name, for example `Europe/Vienna`. Default: the platform's server time zone. |

- The window runs from the start of `start` to the end of `end`, in `timezone`.
- `days` in the output is the number of calendar days in the window.

## Terms

- **Booking**: a reservation of a resource for a time. The reports call bookings "events".
- **Booking status**: `draft`, `inquiry_received`, `offer_sent`, `accepted`, `deposit_open`, `deposit_paid`, `pending`, `confirmed`, `cancelled`, `completed`, `no_show`.
- **Resource type**: `room`, `table`, `staff`, `vehicle` or `generic`. `unknown` appears when a booking has no resource.
- **Workflow**: the kind of booking, from the resource type: `stay` (rooms), `dining` (tables), `appointment` (staff), `rental` (vehicles), `generic` (anything else).
- **Party size**: the party size saved on the booking, or else the number of guests on it, and at least 1.
- **Lead time**: hours between when the booking was made and when it starts.
- **Source**: where the booking came from, as saved on it. `unknown` when not saved.

Bookings are in a window when they start inside it (except in `occupancy`, which uses overlap).

## overview

| Field | Type | Value |
|---|---|---|
| `report` | string | `overview` |
| `start` | string | `2026-11-01` |
| `end` | string | `2026-11-30` |

`summary`:

| Field | Meaning |
|---|---|
| `start_at`, `end_at`, `timezone`, `days` | The window. |
| `events_total` | Bookings starting in the window, any status. |
| `confirmed_count`, `completed_count`, `cancelled_count`, `no_show_count` | Bookings with that status. |
| `active_event_count` | Pending, confirmed or completed bookings. |
| `conversion_rate` | Confirmed plus completed, as a percentage of all bookings. |
| `cancellation_rate`, `no_show_rate` | Cancelled or no-show, as a percentage of all bookings. |
| `resources_total`, `resources_active` | All resources, and those marked active. Not limited to the window. |
| `tasks_total`, `tasks_open`, `tasks_overdue` | Tasks starting or ending in the window; open = not completed or cancelled; overdue = open and past their end time. |
| `pending_notifications`, `failed_notifications` | Booking notifications created in the window that are still waiting or failed. |
| `pending_webhooks`, `failed_webhooks` | Outgoing webhooks created in the window that are waiting or failed. |
| `folio_balance_due` | Sum of the open balances of these bookings' folios (positive balances only). |

`breakdowns`:

- `by_resource_type`: `type`, `events`, `covers` (sum of party sizes), `balance_due`.
- `by_source`: `source`, `events`.

## demand

| Field | Type | Value |
|---|---|---|
| `report` | string | `demand` |
| `start` | string | `2026-11-01` |
| `end` | string | `2026-11-30` |

`summary`: the window, `events_total`, `avg_party_size`, `avg_lead_time_hours`, `confirmed_count`, `completed_count`, `pending_count`, `cancelled_count`, `no_show_count`.

`breakdowns`:

- `by_source`: `source`, `events`, `avg_lead_time_hours`, `cancellation_rate`, `no_show_rate`.
- `by_workflow`: `workflow`, `events`, `avg_party_size`, `avg_lead_time_hours`.
- `booking_window_buckets`: `bucket`, `events`. Buckets by lead time: `under_24h`, `1_to_3_days` (24 to under 72 hours), `4_to_7_days` (72 to under 168 hours), `8_to_30_days` (168 to under 720 hours), `over_30_days`, `unknown`.

## occupancy

| Field | Type | Value |
|---|---|---|
| `report` | string | `occupancy` |
| `start` | string | `2026-11-01` |
| `end` | string | `2026-11-30` |
| `timezone` | string | `Europe/Vienna` |

Output: `count` (number of resources) and `data`, one row per resource, sorted by name:

| Field | Meaning |
|---|---|
| `id`, `name`, `type` | The resource. Only rooms, tables, vehicles and staff are listed; generic resources are not. |
| `room_state` | The resource's current room state, as set with the room state tool. Empty for resources without one. |
| `events_count` | Bookings that overlap the window. |
| `occupied_minutes` | Minutes of those bookings inside the window. |
| `capacity_minutes` | Rooms and vehicles: 24 hours per day of the window. Tables and staff: 12 hours per day. |
| `occupancy_rate` | Occupied minutes as a percentage of capacity minutes. |

Caveats to state:

- Bookings of **every status** count, including cancelled, no-show and draft bookings.
- Overlapping bookings on the same resource add up, so a rate can go above 100 %.
- Capacity is a fixed 24 or 12 hours a day, not the store's opening hours.

## tasks

| Field | Type | Value |
|---|---|---|
| `report` | string | `tasks` |
| `start` | string | `2026-11-01` |
| `end` | string | `2026-11-30` |

Tasks count when they start or end in the window, or run across the whole window.

`summary`: the window, `total`, `new`, `in_progress`, `completed`, `cancelled`, `overdue` (not completed or cancelled, and past their end time).

`breakdowns`:

- `by_type`: `type` (task type name), `count`.
- `by_resource`: `resource` (resource name), `count`.

## events

| Field | Type | Value |
|---|---|---|
| `report` | string | `events` |
| `start` | string | `2026-11-01` |
| `end` | string | `2026-11-07` |

Output: `count` (number of days) and `data`, one row per day:

| Field | Meaning |
|---|---|
| `date` | The day. |
| `total_events` | Bookings starting that day, any status. |
| `confirmed_count`, `completed_count`, `cancelled_count`, `no_show_count` | Bookings with that status. |

Other statuses (draft, inquiries, offers, deposits, pending) are only in `total_events`.

## Presenting reservation figures

- Lead with the answer: "Rooms were 72 % occupied in November 2026 (Europe/Vienna)."
- Give rates with one decimal and the counts behind them.
- For occupancy, name the caveats above. If cancellations are high, say that the occupancy rate includes them.
- Use resource names as returned. Never name guests.
- For tasks, list overdue tasks by type and resource, and suggest `managing-lonio-reservations` for action.
- Money figures in the overview are open balances, not revenue. Use the sales report for revenue.

## Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` on `report` | Unknown value. | Use one of the five values. |
| `validation_failed` on `start` or `end` | Wrong format, end before start, or more than a year apart. | Use `Y-m-d`; split long ranges. |
| `validation_failed` on `timezone` | Not a known time zone name. | Use a name such as `Europe/Berlin`. |
| `forbidden` | The user may not list bookings, resources or tasks. | Tell the user. |
| `timeout` | The window is too heavy. | Use a shorter window. |
