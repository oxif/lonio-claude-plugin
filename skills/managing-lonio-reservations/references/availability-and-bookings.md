# Availability and bookings

## Contents

- [Booking modes: slot and service day](#booking-modes-slot-and-service-day)
- [Time zones](#time-zones)
- [What holds a resource](#what-holds-a-resource)
- [Lonio:reservation_availability_read](#lonioreservation_availability_read)
  - [Window mode](#window-mode)
  - [Service mode](#service-mode)
  - [Example: a table for four](#example-a-table-for-four)
- [Bookings](#bookings)
  - [Booking kinds](#booking-kinds)
  - [Booking statuses](#booking-statuses)
  - [Stay state](#stay-state)
  - [Joined tables and other support resources](#joined-tables-and-other-support-resources)
  - [Drafts and the 15-minute hold](#drafts-and-the-15-minute-hold)
  - [What stays hidden](#what-stays-hidden)
- [Lonio:reservation_booking_read](#lonioreservation_booking_read)
- [Lonio:reservation_booking_create](#lonioreservation_booking_create)
- [Lonio:reservation_booking_update](#lonioreservation_booking_update)
- [Errors](#errors)

## Booking modes: slot and service day

A venue books in one of two modes. The mode, the opening and closing time and the venue time zone are dashboard settings; no tool here changes them.

- **Slot mode** (the default). Every booking has a start and an end. `end_at` is required when booking.
- **Service-day mode**. The venue has one service period per day, from its opening time to its closing time. The period may run past midnight; a start after midnight and before the closing time belongs to the previous day's service date. Without an opening time the period starts at midnight; without a closing time it ends at the next midnight. A booking without `end_at` runs to the closing time of its service date. If that closing time is not after the start, the booking lasts 60 minutes.

How to tell the mode: `Lonio:reservation_availability_read` with `mode: "service"` works only in service-day mode. In slot mode it fails with the code `rejected` and the message "Service-day availability is not enabled for this venue."

## Time zones

- Send times as ISO 8601. If the string has an offset (`2026-12-12T19:00:00+01:00`), the offset is used. Without an offset, the `timezone` input is used, then (for a booking update) the booking's stored time zone, then the server's default time zone.
- `timezone` must be an IANA name such as `Europe/Vienna`.
- Always send the offset and pass `timezone`, so nothing depends on server defaults.
- Window-mode availability returns times in the `timezone` you pass. Service mode always uses the venue's time zone and ignores `timezone`.
- `Lonio:reservation_booking_read` returns times with the server's offset. The booking's own zone is in its `timezone` field. Convert before you tell the user a time.
- To learn the venue's zone, read `range.timezone` from a service-mode availability call (service-day venues), copy `timezone` from an existing booking, or ask the user.

## What holds a resource

A time is taken on a resource when any of these overlaps it:

- a booking in status `pending`, `confirmed`, `accepted`, `deposit_open` or `deposit_paid`;
- a `draft` booking whose hold has not expired;
- a `scheduled` maintenance window;
- a `scheduled` blackout that blocks staff bookings. Blackouts made through Claude block only online bookings by guests, so they do not take time in this view. See the blackouts reference;
- any of the above on a related resource: a container that holds this resource, or a member that this resource holds.

Bookings in `inquiry_received`, `offer_sent`, `cancelled`, `completed` and `no_show` do not hold time.

A room in `out_of_service` cannot be booked at all, even when its slots look free.

## Lonio:reservation_availability_read

Shows free slots as staff see them: the result carries `"channel": "admin"`. Guests on the online booking page can get a different answer: blackouts made through Claude hide slots only from them, and some limits (bookable online, minimum party size) apply only online. Read only.

The user needs permission to view resources.

### Window mode

Leave `mode` out.

| Input | Type | Rules |
|---|---|---|
| `resource_id` | string | One resource. `resource_id` or `group_id` is required. |
| `group_id` | string | Every resource of a group. |
| `start_at` | ISO 8601 string, required | Start of the window. The first slot starts exactly here, so use a round time. |
| `end_at` | ISO 8601 string, required | End of the window. Must be after `start_at`. The last slot ends at or before it. |
| `duration_minutes` | integer of at least 1, required | Length of each slot. |
| `party_size` | integer of at least 1 | Leaves out resources that cannot seat the party. |
| `timezone` | IANA name | Zone of the output and of times without offset. |

Which resources are returned: active resources of the given resource or group whose `capacity` and `max_party_size` fit `party_size`, and whose minimum and maximum duration allow `duration_minutes`. Others are left out of the list entirely. An empty `resources` list therefore means "nothing fits", not "fully booked". This check uses the normal capacity, not the capacity on request, although bookings by staff and Claude may use the capacity on request.

Slots: starting at `start_at`, one candidate every `slot_interval_minutes` of the resource, each `duration_minutes` long. A slot is listed when nothing holds the resource or a related resource in that time. Window mode also lists slots in the past; check the time.

Output:

- `range`: `start_at`, `end_at`, `timezone`, `channel` (`"admin"`), `duration_minutes`, `party_size`
- `resources[]`: `id`, `group_id`, `type`, `name`, `status`, `room_state`, `active`, `capacity`, `capacity_on_request`, `min_party_size`, `max_party_size`, `min_duration_minutes`, `max_duration_minutes`, `online_bookable`, `exclusive_only`, `member_resource_ids`, `capabilities`, `configuration`, `workflow`, `party_size`, `channel`, `availability_status`, `blocks[]`, `slots[]`

- `capacity`, durations and flags are the effective values (stored value or type default).
- `capabilities`: `supports_party_size`, `supports_items`, `supports_documents`, `supports_orders`, `supports_multiple_open_orders`.
- `configuration`: the effective limits of the type (stored values merged with the type defaults).
- `workflow`: the booking workflow of the type. Useful keys: `key` (`dining`, `stay`, `appointment`, `rental`, `generic`), `requires_party_size_for_booking`, `requires_guest_before_confirmation`, `requires_document_before_confirmation`.
- `availability_status`: `available` when nothing in the window holds the resource itself, `restricted` when something does. `restricted` does not mean "no free slot"; read `slots`.
- `blocks[]`: what holds the resource itself in the window:
  - booking: `type: "event"`, `impact: "occupied"`, `start_at`, `end_at`, `status`, `reference` (the booking number only);
  - blackout (only those that block staff bookings): `type: "blackout"`, `impact: "commercial_block"`, `start_at`, `end_at`, `status`, `title`, `blocks_public`, `blocks_admin`;
  - maintenance: `type: "maintenance"`, `impact: "out_of_service"`, same fields as a blackout.
  Holds on related resources remove slots but are not listed in `blocks`.
- `slots[]`: `start_at`, `end_at`, `duration_minutes`.

### Service mode

Send `mode: "service"`. Only for service-day venues.

| Input | Type | Rules |
|---|---|---|
| `mode` | `"service"`, required | |
| `date` | string `YYYY-MM-DD`, required | The service date (the evening a late slot belongs to). |
| `resource_id` | string | Optional. |
| `group_id` | string | Optional. With neither, every active resource is returned; prefer a group. |
| `party_size` | integer of at least 1 | Optional. |

`start_at`, `end_at`, `duration_minutes` and `timezone` are ignored.

Which resources are returned: active resources whose capacity (including the capacity on request) and `max_party_size` fit `party_size`. When you do not name a `resource_id`, resources whose `min_party_size` is above the party are left out too.

Slots: one every `slot_interval_minutes` from the opening time. Each slot runs until the closing time, because a service-day booking holds the resource for the rest of the service period. Slots that start before now are left out. A slot is listed only if nothing holds the resource or a related resource from its start until closing, so one later booking removes every earlier slot that evening.

Output:

- `range`: `mode` (`"service"`), `service_date`, `opening_at`, `closing_at`, `timezone`, `channel` (`"admin"`), `party_size`
- `resources[]`: `id`, `name`, `type`, `group` (`id`, `name`) or null, `group_id`, `capacity`, `capacity_on_request`, `min_party_size`, `max_party_size`, `online_bookable`, `exclusive_only`, `member_resource_ids`, `slot_interval_minutes`, `party_size`, `channel`, `availability_status`, `slots[]`

`availability_status` is `available` when at least one slot is free, otherwise `restricted`. There is no `blocks` list in this mode.

### Example: a table for four

Window mode, a group of tables, Saturday evening, two hours, four guests:

| Field | Type | Value |
|---|---|---|
| `group_id` | string | `<group id>` |
| `start_at` | string | `2026-12-12T18:00:00+01:00` |
| `end_at` | string | `2026-12-12T22:00:00+01:00` |
| `duration_minutes` | number | `120` |
| `party_size` | number | `4` |
| `timezone` | string | `Europe/Vienna` |

Shortened result for one table with a 15-minute interval and a booking from 18:00 to 19:30 (`capabilities`, `configuration` and `workflow` left out):

| Field | Type | Value |
|---|---|---|
| `range.start_at` | string | `2026-12-12T18:00:00+01:00` |
| `range.end_at` | string | `2026-12-12T22:00:00+01:00` |
| `range.timezone` | string | `Europe/Vienna` |
| `range.channel` | string | `admin` |
| `range.duration_minutes` | number | `120` |
| `range.party_size` | number | `4` |
| `resources` | array of objects | one item, in the `resources[]` table |

`resources[]`, one row per item:

| # | `id` (string) | `type` (string) | `name` (string) | `capacity` (number) | `max_party_size` (number) | `availability_status` (string) | `blocks` (array of objects) | `slots` (array of objects) |
|---|---|---|---|---|---|---|---|---|
| 1 | `<table id>` | `table` | `Table 12` | `4` | `4` | `restricted` | one item, in the `resources[].blocks[]` table | 3 items, in the `resources[].slots[]` table |

`resources[].blocks[]`, one row per item:

| `resources[]` # | `type` (string) | `impact` (string) | `start_at` (string) | `end_at` (string) | `status` (string) | `reference` (string) |
|---|---|---|---|---|---|---|
| 1 | `event` | `occupied` | `2026-12-12T18:00:00+01:00` | `2026-12-12T19:30:00+01:00` | `confirmed` | `<booking number>` |

`resources[].slots[]`, one row per item:

| `resources[]` # | `start_at` (string) | `end_at` (string) | `duration_minutes` (number) |
|---|---|---|---|
| 1 | `2026-12-12T19:30:00+01:00` | `2026-12-12T21:30:00+01:00` | `120` |
| 1 | `2026-12-12T19:45:00+01:00` | `2026-12-12T21:45:00+01:00` | `120` |
| 1 | `2026-12-12T20:00:00+01:00` | `2026-12-12T22:00:00+01:00` | `120` |

Service mode, same group and party, in a service-day venue:

| Field | Type | Value |
|---|---|---|
| `mode` | string | `service` |
| `date` | string | `2026-12-12` |
| `group_id` | string | `<group id>` |
| `party_size` | number | `4` |

Errors: `validation_failed` (missing `resource_id`/`group_id`, `end_at` not after `start_at`, missing `duration_minutes`, wrong `date` format, unknown time zone or ID), `rejected` (service mode in a slot-mode venue), `forbidden`.

## Bookings

### Booking kinds

`booking_kind` (default `table` when left out):

| Kind | Meaning |
|---|---|
| `table` | A normal booking of one resource (and its members, if it is a container). Used for every resource type, not only tables. |
| `area` | A private booking of one resource, such as a room or terrace. It holds that resource and its members. |
| `venue` | A private booking of the whole venue. It also holds every other active resource. In service-day venues a venue draft does not expire. A minimum spend per weekday can apply to venue bookings. |

### Booking statuses

| `status` | Meaning | Holds time |
|---|---|---|
| `draft` | Being made; not yet confirmed. Bookings made through Claude start here. | Yes, until the hold expires (see below) |
| `inquiry_received` | A private-booking request was received. | No |
| `offer_sent` | An offer was sent for a private booking. | No |
| `accepted` | The offer was accepted. | Yes |
| `deposit_open` | A deposit was requested and is not paid yet. | Yes |
| `deposit_paid` | The deposit is paid. | Yes |
| `pending` | Waiting for confirmation. | Yes |
| `confirmed` | Confirmed. | Yes |
| `cancelled` | Cancelled, or a draft that expired. | No |
| `completed` | Finished. | No |
| `no_show` | The guest did not come. | No |

Confirming, cancelling, completing and marking no-shows happen in the dashboard.

### Stay state

`checked_in_at` and `checked_out_at` are used for room stays. Only confirmed stays can be checked in. Checked in and not checked out means the guest is in the house, and the room is `occupied`. Checking out sets the room to `dirty`. Check-in and check-out happen in the dashboard.

### Joined tables and other support resources

`support_resource_ids` holds further resources for the same time, for example a second table pushed together with the first.

- Each support resource gets its own child booking with its own booking number. In `Lonio:reservation_booking_read` it shows `parent_id` = the main booking. Child bookings follow the main booking's status and times.
- Every support resource must be active, not out of service, free, and allow the booking's duration.
- The party is seated together: instead of each table's own capacity, the sum of all capacities must be at least `party_size`. The sum check is skipped when one of the resources has no capacity set.
- A support resource cannot be the main `resource_id`.
- Members of a container and, for `venue`, all active resources are added automatically.

### Drafts and the 15-minute hold

- A draft holds its time for 15 minutes from creation.
- Each change with `Lonio:reservation_booking_update` holds it 15 minutes from that change.
- A `venue` draft in a service-day venue has no expiry. It holds the whole venue until someone confirms or cancels it in the dashboard.
- When the hold ends, the draft stops holding time at once. A scheduled job then marks it `cancelled` (it runs every 15 minutes).
- Only staff in the dashboard can make a draft permanent by confirming it. Rooms, staff and vehicles need a guest first (vehicles also a guest document). Tables need a party size, which Claude already requires.
- The store plans an internal staff reminder 10 minutes before a draft expires, and a follow-up task where the store has a task type named `follow_up`.

Tell the user every time: the booking number, that it is a draft without guest details, that it expires in 15 minutes unless confirmed in the dashboard (or that a venue draft in a service-day venue does not expire), and what is still needed before confirmation.

### What stays hidden

No tool returns who booked, guest names, contact details, guest documents, occasion, notes, internal notes, items, prices, deposits, folios or orders. Bookings show only a guest count. Never try to work out who a guest is.

## Lonio:reservation_booking_read

Lists bookings or returns one. Read only.

| Input | Type | Notes |
|---|---|---|
| `id` | string | One booking. |
| `search` | string | Part of the booking number. |
| `filters.status` | enum | One of the statuses above. |
| `filters.resource_id` | string | Bookings of one resource. |
| `filters.booking_kind` | `table`, `area`, `venue` | |
| `per_page` | integer 1 to 100 | Default 20. |
| `page` | integer | Default 1. |

There is no date filter. Lists are newest created first. To find bookings in a period, filter by resource or status and page through, comparing `start_at`.

Each booking has:

| Field | Meaning |
|---|---|
| `id` | Booking ID. |
| `increment_id` | Booking number shown to staff and guests. |
| `resource_id` | The booked resource. |
| `parent_id` | Set on child bookings of joined tables or venue bookings; the main booking's ID. |
| `status` | See statuses. |
| `booking_kind` | `table`, `area` or `venue`. |
| `start_at`, `end_at` | Times with the server's offset. |
| `service_date` | `YYYY-MM-DD`, the day (service date) the booking belongs to. |
| `party_size` | Number of guests, if set. |
| `duration_minutes` | Duration stored with the booking, if any. |
| `timezone` | The booking's time zone. |
| `source` | Where it was made; `mcp` for bookings made through Claude. |
| `guest_count` | How many guests are attached (never who). |
| `checked_in_at`, `checked_out_at` | Stay state. |
| `created_at` | When it was made. |

The output has no expiry time and no `updated_at`. A `draft` older than 15 minutes (by `created_at` or your last change) no longer holds its time, except a venue draft in a service-day venue.

Errors: `not_found`, `forbidden` (no permission to view bookings).

## Lonio:reservation_booking_create

Reserves a resource for a time as a draft booking, after checking availability and the resource's rules.

| Input | Type | Rules |
|---|---|---|
| `resource_id` | string, required | An active resource. |
| `start_at` | ISO 8601, required | Start. Past times are not refused; check the date. |
| `end_at` | ISO 8601 | Required in slot mode; must be after `start_at`. In service-day mode it may be left out (runs to closing time). |
| `booking_kind` | `table`, `area`, `venue` | Default `table`. |
| `party_size` | integer of at least 1 | Required for tables. |
| `duration_minutes` | integer of at least 1 | Stored with the booking for reference only. It does not set the end; send `end_at`. |
| `timezone` | IANA name | Zone for times without offset; stored as the booking's zone. |
| `support_resource_ids` | list of resource IDs | Joined tables or other resources reserved with it. |
| `dry_run` | boolean | Checks only the input format. It does not check availability, duration or capacity rules. |
| `idempotency_key` | string, max 255 | Strongly recommended: a retry with the same key returns the first draft instead of a second one. |

Checks, in this order:

1. The input format.
2. The resource is active, and a room is not out of service.
3. An end exists: `end_at`, or the closing time in service-day mode.
4. The duration (from start to end) is within the resource's minimum and maximum.
5. Without support resources: `party_size` is not above the capacity (staff may use the capacity on request) or `max_party_size`.
6. A table has a `party_size`.
7. With support resources: the sum of capacities covers `party_size`.
8. Nothing holds the resource or a related resource in that time.
9. Each support resource passes steps 2, 4 and 8.

`min_party_size` and `online_bookable` are not checked for bookings made here.

Output: `ok`, `id`, `revision_no`. Read the booking by `id` with `Lonio:reservation_booking_read` to get its booking number.

Side effects:

- The draft holds the time (see the hold rules). Joined resources get child bookings.
- Open staff screens get a live update.
- The store's own reservation automation rules for new bookings run. Depending on how the store set them up, they can create tasks or notifications, queue webhooks or sync channels.
- If the store has external sync channels that match the booking, the booking is sent to them.
- An internal staff reminder is planned before the draft expires (see drafts). The connector sends no guest message itself, and the built-in change notice to guests is not sent for drafts. A draft has no guest details.

Undo: there is no tool to cancel or delete a booking. A draft that nobody confirms expires by itself after 15 minutes. A venue draft in a service-day venue does not expire; it must be cancelled in the dashboard. `Lonio:revision_restore` does not apply to bookings.

Example, a draft for four at Table 12:

| Field | Type | Value |
|---|---|---|
| `resource_id` | string | `<table id>` |
| `start_at` | string | `2026-12-12T19:30:00+01:00` |
| `end_at` | string | `2026-12-12T21:30:00+01:00` |
| `booking_kind` | string | `table` |
| `party_size` | number | `4` |
| `duration_minutes` | number | `120` |
| `timezone` | string | `Europe/Vienna` |
| `idempotency_key` | string | `draft-table-12-2026-12-12-1930` |

Joining two tables for six guests:

| Field | Type | Value |
|---|---|---|
| `resource_id` | string | `<table 12 id>` |
| `support_resource_ids` | array of string | `<table 13 id>` |
| `start_at` | string | `2026-12-12T19:30:00+01:00` |
| `end_at` | string | `2026-12-12T21:30:00+01:00` |
| `party_size` | number | `6` |
| `timezone` | string | `Europe/Vienna` |
| `idempotency_key` | string | `draft-tables-12-13-2026-12-12-1930` |

## Lonio:reservation_booking_update

Changes the resource, times, kind, party size or support resources of a draft that was made with `Lonio:reservation_booking_create` and has no guests yet. Fields that are not sent keep their values. An action: no `dry_run` (refused with `dry_run_unsupported`), no `expected_version`.

Refused with `validation_failed` on `id` ("Only a draft booking made here, without guests, can be changed here.") when the booking is not a draft, was made elsewhere (the online booking page or the dashboard), or already has a guest. Those are changed in the dashboard.

| Input | Notes |
|---|---|
| `id` | Required. The booking. |
| `resource_id` | Move to another resource. |
| `start_at` | New start. Sent without `end_at`, the end moves with it and the length stays the same; in service-day mode the end becomes the closing time of the new service date. |
| `end_at` | New end. |
| `booking_kind` | `table`, `area`, `venue`. |
| `party_size` | New party size. |
| `duration_minutes` | Stored only. |
| `timezone` | Zone for times without offset. |
| `support_resource_ids` | When sent, replaces the joined resources. Child bookings of resources no longer listed are removed. |
| `idempotency_key` | Recommended. |

Always send times with an offset. When you send `start_at` alone, the end is computed from it; a string without offset can then be read in two different zones.

The same checks as for create run again, ignoring the booking's own hold.

Output: `ok`, `id` (and `idempotent_replay` on a repeated key). No `revision_no`: this change is not recorded as a revision and cannot be rolled back with revision tools. To undo, call the tool again with the old values.

Side effects: the hold is renewed for 15 minutes; open staff screens get a live update; the store's automation rules for changed bookings run; matching external sync channels get the change.

Example, moving a draft 30 minutes later:

| Field | Type | Value |
|---|---|---|
| `id` | string | `<booking id>` |
| `start_at` | string | `2026-12-12T20:00:00+01:00` |
| `idempotency_key` | string | `move-draft-2000` |

## Errors

| Code and message | Cause | What to do |
|---|---|---|
| `validation_failed`, `resource_id`: "Selected slot is no longer available." | Something holds the resource or a related resource | Check availability again and offer other slots. |
| `validation_failed`, `resource_id`: "Selected resource is not available for booking." | The resource is draft or inactive | Pick an active resource, or ask the user whether to activate it. |
| `validation_failed`, `resource_id`: "Selected resource is out of service." | The room is `out_of_service` | Offer another room; check maintenance windows. |
| `validation_failed`, `duration_minutes`: shorter or longer than allowed | `end_at` minus `start_at` is outside the resource's limits | Adjust the end. |
| `validation_failed`, `party_size`: exceeds capacity, exceeds maximum, or combined capacity | Party too large | Pick a bigger resource or join tables. |
| `validation_failed`, `party_size`: "This reservation type requires a party size before booking." | A table without `party_size` | Ask for the party size. |
| `validation_failed`, `end_at`: required | Slot mode without `end_at` | Send `end_at`. |
| `validation_failed`, `id`: "Only a draft booking made here..." | Update of a booking that is not an open draft made through Claude | Tell the user to change it in the dashboard. |
| `rejected` | Service mode in a slot-mode venue | Use window mode. |
| `dry_run_unsupported` | `dry_run` on the update | Call without it. |
| `conflict` | `idempotency_key` reused with a different request, or still running | New key, or wait and retry. |
| `forbidden` | No permission to view, create or update bookings | Tell the user. |
| `not_found` | Unknown `id` | List again. |
