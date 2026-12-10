# Newsletter automations and results reference

## Contents

1. What an automation is
2. Event types and when the store fires them
3. What an automation sends, and to whom
4. Automations and changes made with other tools
5. `Lonio:marketing_newsletter_event_read`
6. `Lonio:marketing_newsletter_analytics_read`
7. Overview output
8. One-campaign output
9. Reading the figures correctly
10. Errors

## 1. What an automation is

- An automation ties a store event (a new order, a new product, a published blog post and so on) to a campaign.
- Each time the event happens and the automation is switched on, Lonio sends that campaign's message.
- Automations can only be read here. Creating them, switching them on or off, and changing their conditions or delay happen in the dashboard.

## 2. Event types and when the store fires them

| `type` | The store fires it when | Who receives the message |
|---|---|---|
| `user_created` | A customer account is created | That person |
| `user_updated` | A customer account changes | That person |
| `order_created` | An order is placed | The buyer |
| `order_paid` | A payment is confirmed | The buyer |
| `cart_created` | A cart is created | The cart's owner |
| `cart_updated` | A cart changes | The cart's owner |
| `product_created` | A product is created | Everyone in the campaign's audience and segment |
| `product_updated` | A product changes | Everyone in the campaign's audience and segment |
| `blog_post_published` | A blog post is saved while it is published and its publish date is not in the future. This happens when it is created and again on every later save | Everyone in the campaign's audience and segment |
| `manual`, `custom`, `user_deleted`, `user_verified`, `order_cancelled`, `order_fulfilled`, `cart_abandoned`, `product_back_in_stock`, `inventory_low` | The store's own events never fire these. They run only when someone triggers the automation in the dashboard or through the store's API | Depends on what the trigger names |

- A stock change fires automations whose `code` is exactly `stock_updated`. Their message goes to everyone in the campaign's audience and segment.
- "That person", "the buyer" and "the cart's owner" mean the subscriber that matches the customer account, email address and phone number in the event, within the campaign's audience and segment. If no such subscriber is subscribed, nothing is sent.

## 3. What an automation sends, and to whom

- It sends the campaign named in its `campaign_id`.
- Template: a switched-on template attached to the automation itself comes first, then a switched-on template of the campaign. The template's channel must match. The same locale order as for campaigns applies.
- Recipients: the same steps as for a campaign (subscribed status, audience, segment rules, channel address, channel preference, suppressions), narrowed to the person in the event where the event names one.
- Timing: after `delay_seconds` seconds, or at once when it is 0.
- Coupons: if the campaign has a coupon discount, each recipient gets a new single-use code. A recipient without a customer account gets no message; that message is recorded as failed.
- Only the automation's own switch (`status`) decides whether it sends. The campaign's status does not stop it.
- An automation may also have conditions set in the dashboard that limit which events count. They are not shown here.
- Nothing is sent, and the event is only recorded, when the automation has no campaign, no usable template, an email template without subject or body, or no eligible recipient.
- `last_received_at` changes every time the event arrives, even when nothing is sent.
- Messages on channels other than `email` cannot be sent and are recorded as failed.

## 4. Automations and changes made with other tools

Changes made with other Lonio skills can make the store send newsletters:

| Change | Automations that react |
|---|---|
| Creating a product | `product_created` |
| Changing a product | `product_updated` |
| Creating or saving a published blog post | `blog_post_published` |
| Changing stock | Automations with code `stock_updated` |

- Each change fires again. There is no check for repeats, so ten product edits can mean ten newsletters to the same people.
- Before such changes, and always before bulk changes, run `Lonio:marketing_newsletter_event_read` with `filters.status` `true`. If a matching automation is switched on, tell the user which one, what it sends and to whom, and ask before going ahead.
- To stop an automation, someone switches it off in the dashboard. No tool here can do that.

## 5. `Lonio:marketing_newsletter_event_read`

Lists automations, or returns one by ID. Read only.

### Inputs

| Name | Type | Notes |
|---|---|---|
| `id` | string | One automation. Leave out to list |
| `per_page` | integer | 1 to 100. Default 20 |
| `page` | integer | From 1. Default 1 |
| `search` | string | Part of the `name` or `code` |
| `filters.status` | boolean | `true` for automations that send, `false` for switched-off ones |
| `filters.campaign_id` | string | Automations of one campaign |

### Output

- List: `data` (newest first) and `meta` (`total`, `per_page`, `current_page`, `last_page`).
- Each item, and the single result, has the same fields:

| Field | Meaning |
|---|---|
| `id` | Automation ID |
| `name`, `code`, `description` | Names and note. `code` is unique |
| `type` | Event type (section 2) |
| `channel` | The automation's channel. When empty, the campaign's channel |
| `status` | `true` when switched on |
| `campaign_id` | The campaign it sends |
| `delay_seconds` | Wait before sending, in seconds |
| `last_received_at` | Last time the event arrived |

- Not returned: the automation's conditions and technical settings.

## 6. `Lonio:marketing_newsletter_analytics_read`

Counts and rates only. Recipients, addresses and provider messages are never included.

### Input

| Name | Type | Notes |
|---|---|---|
| `campaign_id` | string | One campaign. Leave out for the store overview |

### Permissions

- The overview needs the user's view permission for campaigns, messages, automations and subscribers in Lonio.
- One campaign needs only the view permission for campaigns.

## 7. Overview output

"Last 30 days" means today and the 29 days before. Every other figure covers all time.

| Part | Fields | Meaning |
|---|---|---|
| `snapshot` | `audiences`, `campaigns_total`, `campaigns_active`, `campaigns_scheduled`, `subscribers_total`, `subscribers_subscribed`, `events_total`, `provider_connections`, `suppressions_active` | Current totals. `events_total` counts automations. `suppressions_active` counts blocked addresses that have not expired |
| `deliveries` | `total`, `pending`, `queued`, `processing`, `sent`, `delivered`, `failed`, `cancelled` | All messages ever, by their current status |
| `recent_activity` | `deliveries_last_30_days`, `event_logs_last_30_days`, `subscribers_last_30_days` | Messages created, activity records (automation events, launches, provider reports) and new subscribers in the last 30 days |
| `daily_deliveries` | 30 entries of `date`, `total`, `sent`, `failed` | Messages created, sent and failed on each day |
| `top_campaigns` | Up to 5 entries of `id`, `name`, `code`, `status`, `deliveries` | Campaigns with the most messages ever |
| `top_events` | Up to 5 entries of `id`, `name`, `code`, `type`, `logs` | Automations with the most recorded events |
| `channels` | Channel name to message count | All messages ever, per channel |
| `providers` | Up to 5 entries of `id`, `name`, `channel`, `driver`, `deliveries` | Provider connections, most messages first. Use it to find connection IDs |

## 8. One-campaign output

| Part | Fields | Meaning |
|---|---|---|
| `campaign` | `id`, `name`, `code`, `type`, `channel`, `status`, `audience`, `segment`, `provider_connection`, `events_count`, `templates_count`, `launched_at`, `completed_at` | `audience` and `segment` give `id`, `name`, `slug`. `provider_connection` gives `id`, `name`, `driver`, `channel`. Each can be `null`. `events_count` counts its automations. Dates are `YYYY-MM-DD HH:MM:SS`. `backend` and other unlisted fields are technical; do not show them |
| `deliveries` | `total`, `recipients_total`, `pending`, `queued`, `processing`, `sent`, `delivered`, `failed`, `cancelled` | Messages of this campaign by current status |
| `feedback` | `queued`, `sent`, `delivered`, `opened`, `clicked`, `bounced`, `complained`, `unsubscribed`, `failed` | Number of reports the provider sent back, per kind |
| `rates` | `sent_rate`, `delivery_rate`, `failure_rate`, `open_rate`, `click_rate`, `unsubscribe_rate`, `complaint_rate` | Percent, 0 to 100 or more, rounded to 2 decimals |
| `timeline` | 30 entries of `date`, `created`, `sent`, `delivered`, `failed`, `opened`, `clicked`, `unsubscribed`, `bounced` | Per day over the last 30 days |

- Failure reasons and single provider reports are not included.

## 9. Reading the figures correctly

### Message statuses

| Status | Meaning |
|---|---|
| `pending` | Waiting, for example for its send time |
| `queued` | Waiting in the sending queue, or the provider delayed it |
| `processing` | Being sent now |
| `sent` | Accepted by the provider, delivery not yet confirmed |
| `delivered` | The provider confirmed delivery, or reported an open or a click |
| `failed` | Could not be sent, or the provider reported a bounce or rejection |
| `cancelled` | Cancelled |

### Rates

- `sent_rate` is `sent` divided by `total`. `delivery_rate` is `delivered` divided by `total`. `failure_rate` is `failed` divided by `total`.
- A message counts as `sent` only until it is `delivered`. Add `sent_rate` and `delivery_rate` to get the share that reached the provider.
- `open_rate`, `click_rate`, `unsubscribe_rate` and `complaint_rate` divide the provider's reports by the larger of `delivered` and `sent`.
- Opens and clicks are counted per report. One person who opens twice counts twice. So `open_rate` is not the share of people who opened, and it can pass 100.
- Opens, clicks, unsubscribes and complaints appear only when the email provider reports them back to the store.
- A rate is 0 when there is nothing to divide by.

### Reporting to the user

- Give counts and rates in plain words, with the period they cover.
- Never try to work out who received, opened or clicked.

## 10. Errors

| Error | Cause | What to do |
|---|---|---|
| `not_found` | Unknown automation or campaign ID | List again |
| `forbidden` | The user lacks a needed view permission | Tell the user. For the overview, all four view permissions are needed |
