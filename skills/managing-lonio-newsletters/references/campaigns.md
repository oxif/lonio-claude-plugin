# Newsletter campaigns reference

## Contents

1. What a campaign is
2. Campaign types
3. Statuses and life cycle
4. Which campaigns can be changed here
5. Related records
6. Finding the IDs
7. Coupon discounts
8. Time zone
9. What the dashboard checks at launch
10. Consent, unsubscribes and suppressions
11. `Lonio:marketing_newsletter_campaign_read`
12. `Lonio:marketing_newsletter_campaign_create`
13. `Lonio:marketing_newsletter_campaign_update`
14. Examples
15. Errors
16. Undo

## 1. What a campaign is

- A campaign is one newsletter send on one channel. It decides who receives it (audience and segment), which sending account is used (provider connection), and whether each recipient gets a coupon code.
- The message itself lives in the campaign's templates.
- Campaigns made here are always draft broadcasts. Nothing is sent or scheduled from here.

## 2. Campaign types

| `type` | Meaning |
|---|---|
| `broadcast` | One send to a group, launched by a person in the dashboard. The only type made here |
| `automation` | Sent by an automation each time its store event happens. Set up in the dashboard |
| `transactional` | Exists as a value. Only `broadcast` campaigns can be launched by a person |

## 3. Statuses and life cycle

| `status` | Meaning |
|---|---|
| `draft` | Not launched. Every campaign made here starts as a draft |
| `scheduled` | Launched with a future send time |
| `active` | Messages are being sent, or an automation has sent for it |
| `paused` | Set in the dashboard |
| `completed` | A broadcast whose messages are all finished |
| `archived` | Set in the dashboard |

- Life cycle of a broadcast: `draft`, then a person launches it in the dashboard, then `scheduled` (future time) or `active`, then `completed` when no message is still waiting or in progress.
- A `scheduled` campaign becomes `active` once its time has passed.
- A campaign that already has messages cannot be launched again. `completed` and `archived` campaigns cannot be launched again either.
- `launched_at`, `scheduled_at` and `completed_at` show when each step happened.

## 4. Which campaigns can be changed here

`Lonio:marketing_newsletter_campaign_update` works only when all of these are true:

- `status` is `draft`;
- `launched_at` is empty;
- the campaign has no messages yet;
- no switched-on automation sends this campaign.

Otherwise it is refused with "Only a draft that was never sent and that no automation sends can be changed here." Changes to such campaigns stay in the dashboard.

## 5. Related records

### `audience_id`

- The list whose subscribers can receive the campaign.
- If empty, the segment's audience is used. If both are empty, every subscribed subscriber of the store is a candidate.
- If the campaign's audience differs from the segment's audience, the segment's audience is ignored.

### `segment_id`

- The rules that narrow the audience.
- Setting a segment locks it: the segment can no longer be changed here, even while the campaign is a draft.

### `provider_connection_id`

- The sending account, such as the store's email service.
- Pick a connection whose `channel` matches the campaign's channel.
- A switched-off connection makes every message fail.
- Connections with these `driver` values can send email: `postal`, `ses`, `mailgun`, `sendgrid`, `resend`. Other drivers (`smtp`, `twilio`, `meta`, `telegram-bot`, `custom`) have no sender, so their messages fail.
- When empty, Lonio's default email setup sends the campaign. Ask the user which sender they want before leaving it empty.

### `marketing_discount_id`

- A coupon discount whose codes the campaign hands out. See section 7.

## 6. Finding the IDs

| ID | Where to find it |
|---|---|
| Audience | `audience_id` of an existing segment or campaign. The audience's name and slug appear in `Lonio:marketing_newsletter_analytics_read` with that campaign's `campaign_id`. No tool lists audiences |
| Segment | `Lonio:marketing_newsletter_segment_read` |
| Provider connection | `provider_connection_id` of an existing campaign (read it with `id`). The overview of `Lonio:marketing_newsletter_analytics_read` lists up to five connections, most used first, with `id`, `name`, `channel` and `driver`. The one-campaign result shows its connection's `name`, `driver` and `channel`. No tool lists all connections. If the right one is not visible, ask the user |
| Discount | `Lonio:marketing_discount_read` with `filters` `family` `cart`, `trigger_type` `coupon` and `status` `true` (see the `running-lonio-promotions` skill) |

## 7. Coupon discounts

### What Lonio checks

- When saving: the discount must exist, and it must be a cart discount (`family` `cart`) with a coupon trigger (`trigger_type` `coupon`).
- At launch, against the planned send time, and again when each message is prepared: the discount must be switched on, already started and not ended. If not, the launch is refused or the message fails.

### What happens when messages are sent

- Lonio makes one new code for each recipient. Nothing is made while the campaign is a draft.
- Code format: a prefix, a hyphen, then 10 random capital letters and digits. The prefix is the campaign `code` in capital letters with everything except letters and digits removed, cut to 10 characters, or `NEWS` when nothing is left. Example: code `spring-voucher-2027-en` gives codes such as `SPRINGVOUC-7K2M9QX4LA`.
- Each code works once, is tied to the recipient's customer account, and expires when the discount ends.
- Only subscribers with a customer account receive the campaign. Others are skipped. Campaigns made here cannot change this.
- Put `{{ coupon.code }}` in the template to show the code.

### Changing it

- Send `marketing_discount_id: null` on a draft to remove the coupon.
- If the chosen discount is later changed so that it is no longer a cart coupon discount, every update of the campaign is refused until you change or clear `marketing_discount_id`.

## 8. Time zone

- `timezone` is a time zone name such as `Europe/Berlin`, up to 64 characters. Invalid names are refused.
- Lonio reads the send time that someone enters when scheduling in the dashboard in this time zone. When empty, the server's default time zone is used.
- A send time that is already past sends at once.

## 9. What the dashboard checks at launch

Tell the user what must be ready before they launch:

- the channel can send: only `email`, and only when email is switched on for the store;
- the campaign is a `broadcast` with no messages yet, and not `completed` or `archived`;
- a coupon discount, if set, is active at the planned send time;
- a switched-on template whose `campaign_id` is this campaign and whose `channel` matches; for email it needs a subject and a body;
- at least one eligible recipient, and at least one left after skipping suppressed addresses, switched-off channels and, with a coupon, subscribers without an account.

Lonio then creates one message per recipient, sends now or at the planned time, and fills `statistics`. Lonio also passes the campaign `code` to the email provider as the message tag.

## 10. Consent, unsubscribes and suppressions

- Only subscribers with status `subscribed` receive messages. When the store asks new subscribers to confirm their sign-up, they stay `pending` until they confirm.
- When the email provider reports an unsubscribe, Lonio marks the subscriber `unsubscribed`.
- When it reports a bounce, a complaint, an unsubscribe or a rejection, Lonio suppresses that address for the channel. Suppressed addresses are skipped.
- A subscriber's own channel preferences are respected.
- Lonio adds no unsubscribe option to campaign emails. The template must say how to unsubscribe.

## 11. `Lonio:marketing_newsletter_campaign_read`

Lists campaigns, or returns one with its delivery statistics. Recipients are never included.

### Inputs

| Name | Type | Notes |
|---|---|---|
| `id` | string | One campaign in full. Leave out to list |
| `per_page` | integer | 1 to 100. Default 20 |
| `page` | integer | From 1. Default 1 |
| `search` | string | Part of the `name` or `code` |
| `filters.status` | string | `draft`, `scheduled`, `active`, `paused`, `completed` or `archived` |
| `filters.type` | string | `broadcast`, `automation` or `transactional` |
| `channel` in `filters` | string | `email`, `sms`, `whatsapp`, `telegram`, `push` or `webhook` |

### Output

- List: `data` (newest first) and `meta` (`total`, `per_page`, `current_page`, `last_page`).
- Each item: `id`, `name`, `code`, `type`, `channel`, `status`, `audience_id`, `segment_id`, `marketing_discount_id`, `scheduled_at`, `launched_at`, `completed_at`, `updated_at`.
- With `id`, also: `description`, `provider_connection_id`, `statistics`.
- `statistics` is empty for a draft. After sending it can hold:
  - `resolved_subscribers`: recipients found at launch;
  - `deliveries_created`, `deliveries_skipped`: messages made and recipients skipped at launch;
  - `recipients_total`: distinct recipients with a message;
  - `deliveries_total` and one count per message status: `deliveries_pending`, `deliveries_queued`, `deliveries_processing`, `deliveries_sent`, `deliveries_delivered`, `deliveries_failed`, `deliveries_cancelled`.

## 12. `Lonio:marketing_newsletter_campaign_create`

Saves a draft broadcast.

### Inputs

| Name | Type | Required | Rules |
|---|---|---|---|
| `name` | string | yes | Up to 255 characters. Internal name |
| `code` | string or null | no | Unique, up to 255 characters. When empty, Lonio makes it from `name` (lowercase, hyphens). Used as the coupon prefix and the email tag |
| `description` | string or null | no | Internal note |
| `channel` | string | yes | `email`, `sms`, `whatsapp`, `telegram`, `push` or `webhook`. Only `email` can be sent |
| `audience_id` | string or null | no | Existing audience ID |
| `segment_id` | string or null | no | Existing segment ID. Locks that segment |
| `provider_connection_id` | string or null | no | Existing connection ID |
| `marketing_discount_id` | string or null | no | Existing cart coupon discount (section 7) |
| `timezone` | string or null | no | Valid time zone name, up to 64 characters |
| `dry_run` | boolean | no | Preview without saving |
| `idempotency_key` | string | no | Up to 255 characters |

- Lonio sets the rest: `type` `broadcast`, `status` `draft`, per-recipient coupons when a discount is set, and no coupons for subscribers without an account.
- You cannot send `type`, `status`, `scheduled_at` or any other field. They are refused with "This tool does not take this field."
- Two campaigns with the same name need different codes, because a code made from the name would be taken.

### Output

- Saved: `ok`, `id`, `revision_no`.
- Dry run: `ok`, `dry_run: true`, `valid: true`, `operation: "create"` and `would_write`. `would_write` shows the `code` Lonio would use, `type: "broadcast"`, `status: "draft"`, and the coupon settings.

### Side effects

- None besides saving the campaign and a revision. Nothing is sent, scheduled or launched. No coupon codes are made.

## 13. `Lonio:marketing_newsletter_campaign_update`

Changes a draft (section 4). Fields that are not sent keep their values.

### Inputs

Same fields as create, all optional, plus `id` (required) and `expected_version`.

- Send `null` for `description`, `audience_id`, `segment_id`, `provider_connection_id`, `marketing_discount_id` or `timezone` to clear it.
- Leave `code` out to keep it. Never send `code` as `null` or empty: that fails. Changing `name` does not change `code`.
- `name` and `channel` cannot be emptied.
- After changing `channel`, check that the templates and the segment's `channels` rule still match.
- Pointing the campaign at another segment unlocks the old one once no other campaign uses it.

### Output

- Saved: `ok`, `id`, `revision_no`.
- Dry run: also `changed`, with `from` and `to` for each changed simple field.

## 14. Examples

### Draft a broadcast campaign (preview first)

| Field | Type | Value |
|---|---|---|
| `name` | string | `Spring voucher 2027 - English` |
| `code` | string | `spring-voucher-2027-en` |
| `description` | string | `10% voucher for English-speaking VIP customers` |
| `channel` | string | `email` |
| `audience_id` | string | `5d2e8c41-7b3a-4f10-8e6d-9a1b2c3d4e5f` |
| `segment_id` | string | `8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d` |
| `provider_connection_id` | string | `3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f` |
| `marketing_discount_id` | string | `1e2d3c4b-5a69-4788-9a0b-c1d2e3f4a5b6` |
| `timezone` | string | `Europe/Berlin` |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `cmp-spring-voucher-2027-en-1` |

- Leave out `marketing_discount_id` when the user wants no coupon. Without it, subscribers without a customer account can also receive the campaign.
- After the user approves the preview, send the same payload with `"dry_run": false`.

### Point a draft at another segment

| Field | Type | Value |
|---|---|---|
| `id` | string | `0f8b1f2e-5c1a-4d7e-9a3b-2c4d5e6f7a81` |
| `segment_id` | string | `2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e` |
| `expected_version` | string | `2027-03-02T10:15:00+00:00` |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `cmp-spring-voucher-2027-en-segment-2` |

## 15. Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` on `id` | The campaign is not an unsent draft, or a switched-on automation sends it | Changes go through the dashboard |
| `validation_failed` on `code` | The code is taken | Send a different `code` |
| `validation_failed` on `marketing_discount_id` | Not a cart coupon discount, or not found | Pick a cart discount with a coupon trigger |
| `validation_failed` on `timezone` | Not a valid time zone name | Use a name such as `Europe/Berlin` |
| `validation_failed` on `audience_id`, `segment_id` or `provider_connection_id` | Unknown ID | Find the ID as in section 6 |
| `validation_failed`, "This tool does not take this field." | A field outside the schema | Remove it |
| `not_found` | Unknown campaign ID | List campaigns again |
| `conflict` | Changed since your read, or a reused `idempotency_key` | Read again and ask the user |
| `forbidden` | The user lacks the campaign permission in Lonio | Tell the user |
| `rate_limited` | Too many writes in a short time | Wait, then retry with the same key |

## 16. Undo

- An update can be rolled back with `Lonio:revision_restore`: `type` `newsletter_campaign`, the campaign `id` and the `revision_no`. The draft rule in section 4 still applies.
- A created campaign cannot be deleted through Claude. It stays a draft and sends nothing. Someone can delete it in the dashboard.
