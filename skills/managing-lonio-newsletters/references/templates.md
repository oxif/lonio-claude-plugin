# Newsletter templates reference

## Contents

1. What a template is
2. Channels and content format
3. Placeholders
4. Subject, preview text and the plain-text copy
5. Locales: which template a campaign sends
6. Template states: switched on and switched off
7. `Lonio:marketing_newsletter_template_read`
8. `Lonio:marketing_newsletter_template_create`
9. `Lonio:marketing_newsletter_template_update`
10. Examples
11. Errors
12. Undo

## 1. What a template is

- A template holds the text of one message: `subject`, `preview_text` and `content`.
- It is written for one `channel` and, optionally, one `locale`.
- It belongs to a campaign through `campaign_id`. A template without `campaign_id` is never picked by a campaign.
- Automations can also have their own templates. That link (`event_id`) is set in the dashboard and is only shown here.
- Only a switched-on template is ever sent. Templates made here are always switched off.

## 2. Channels and content format

| `channel` | What `content` holds | Can the store send it |
|---|---|---|
| `email` | An HTML body | Yes, when the email channel is switched on for the store |
| `sms`, `whatsapp`, `telegram`, `push`, `webhook` | Plain text | No. There is no sender for these channels. Launching such a campaign in the dashboard is refused, and automation messages on them are recorded as failed |

- Lonio checks only that `content` is text. It sets no length limit and does not check HTML for any channel.
- Draft a non-email template only when the user asks for it, and tell them it cannot be sent at the moment.
- For email, Lonio sends `content` exactly as saved, after filling in the placeholders. Nothing is cleaned or rewritten.
- Write simple HTML with inline styles. Use full `https://` addresses for links and images.
- Lonio adds no unsubscribe link and no unsubscribe header to campaign emails, and no placeholder produces one. Ask the user how recipients can unsubscribe and put that in the content.

## 3. Placeholders

### Syntax

- Write `{{ name }}`. Spaces inside the braces are optional: `{{name}}` works too.
- A name may contain letters, digits, `_`, `.` and `-`.
- Placeholders work in `subject`, `preview_text` and `content`.
- They are filled for each recipient when the message is prepared for sending. You never see the filled values.

### What is filled in

| Placeholder | Value |
|---|---|
| `{{ app.name }}` | A name from the server configuration. It may not be the store's name |
| `{{ app.url }}` | An address from the server configuration. It may not be the storefront address |
| `{{ campaign.id }}`, `{{ campaign.name }}`, `{{ campaign.code }}`, `{{ campaign.description }}` | Fields of the campaign that sends the message |
| `{{ template.id }}`, `{{ template.name }}`, `{{ template.locale }}` | Fields of the template being sent |
| `{{ subscriber.id }}` | The subscriber's ID |
| `{{ subscriber.email }}`, `{{ subscriber.phone }}`, `{{ subscriber.whatsapp_number }}`, `{{ subscriber.telegram_chat_id }}` | The recipient's own contact details |
| `{{ subscriber.locale }}`, `{{ subscriber.source }}` | The subscriber's saved locale and source |
| `{{ customer.id }}`, `{{ customer.first_name }}`, `{{ customer.last_name }}`, `{{ customer.full_name }}`, `{{ customer.email }}` | From the customer account linked to the subscriber. Empty when there is no account |
| `{{ recipient.email }}` | The subscriber's email address |
| `{{ recipient.channel_address }}` | The address this message goes to |
| `{{ delivery.id }}`, `{{ delivery.scheduled_at }}` | The single message and its planned time (ISO 8601) |
| `{{ coupon.code }}` | The single-use coupon code made for this recipient, when the campaign hands out coupons |
| `{{ coupon.expires_at }}` | When that code expires, as an ISO 8601 date and time. Empty when the discount has no end |
| `{{ coupon.id }}`, `{{ coupon.discount_id }}`, `{{ coupon.mode }}`, `{{ coupon.customer_bound }}`, `{{ coupon.redeemable }}`, `{{ coupon.preview_only }}`, `{{ coupon.label }}`, `{{ coupon.source }}` | Technical coupon details. Rarely useful in a message |
| `{{ now.date }}` | The date the message is prepared, as `YYYY-MM-DD` |
| `{{ now.datetime }}` | The date and time, as `YYYY-MM-DD HH:MM:SS` |
| `{{ now.iso8601 }}` | The date and time in ISO 8601 |

### How filling works

- An unknown name, or a name whose value is empty, stays in the message exactly as typed. For example, a recipient without a customer account sees `{{ customer.first_name }}` as written.
- Use `customer.*` placeholders only when every recipient has a customer account: a segment with `has_user: true`, or a campaign with a coupon discount. Even then, a customer without a first name sees the placeholder text. Prefer wording that works without a name.
- `{{ coupon.code }}` is filled only in campaigns that hand out coupons. Elsewhere it stays as typed.
- Values are inserted as they are, without HTML escaping.
- `true` and `false` become the words `true` and `false`. Lists become JSON text.
- Some templates in a store may use `{{ store.name }}`, `{{ subscriber.first_name }}` or `{{ campaign.title }}`. Lonio does not fill these in. When you edit such a template, replace them with plain text or a placeholder from the table.
- The template's `variables` list (shown by the read tool) does not change what is filled in.

### Privacy

- Personal placeholders are filled only in the message sent to that person.
- Do not put subscriber or customer placeholders inside link addresses.

## 4. Subject, preview text and the plain-text copy

### `subject`

- Up to 255 characters. Placeholders allowed.
- Optional when saving. But an email campaign cannot be launched, and an email automation does not send, without a subject and a body.

### `preview_text`

- Up to 255 characters. Placeholders allowed.
- Lonio saves it and fills in its placeholders, but the sending code does not add it to the email.
- If the user wants a specific line next to the subject in the inbox, put that sentence at the very start of `content` as well.

### Plain-text copy

- Lonio builds the plain-text part of an email by removing every HTML tag from the filled-in `content`.
- Link addresses inside `<a href="...">` disappear in that copy. Write important addresses in the visible text too.

## 5. Locales: which template a campaign sends

- `locale` is free text, up to 12 characters. Lonio compares it exactly. Use the spelling the store already uses, for example from an existing template.
- A campaign sends one template to all its recipients. The recipient's own language does not choose the template.
- The template is chosen when someone launches the campaign in the dashboard:
  1. only switched-on templates whose `campaign_id` is this campaign and whose `channel` is the campaign's channel count;
  2. the person launching can name one template or one locale;
  3. otherwise a template with the wanted locale comes first, then one without a locale, then any other;
  4. among equals, the most recently changed template wins.
- A template whose `channel` differs from its campaign's channel is never sent.
- For several languages, make one campaign per language. Give each a segment with a `locales` rule and a template with that `locale`.
- Automations choose in the same way. Templates linked to the automation itself come before the campaign's general templates.

## 6. Template states: switched on and switched off

| `status` | Meaning | Changeable here |
|---|---|---|
| `false` | Switched off. Never sent | Yes |
| `true` | Switched on ("in use"). Can be sent by its campaign or automation | No. Change it in the dashboard, or switch it off there first |

- `Lonio:marketing_newsletter_template_create` always saves `status: false`. You cannot send `status`.
- No tool here switches a template on or off. That stays with people in the dashboard.
- Once someone switches it on, a template attached to a campaign that an automation uses can be picked for that automation's messages.

## 7. `Lonio:marketing_newsletter_template_read`

Lists templates, or returns one template with its content.

### Inputs

| Name | Type | Notes |
|---|---|---|
| `id` | string | One template in full. Leave out to list |
| `per_page` | integer | 1 to 100. Default 20 |
| `page` | integer | From 1. Default 1 |
| `search` | string | Part of the `name` or `subject` |
| `filters.channel` | string | `email`, `sms`, `whatsapp`, `telegram`, `push` or `webhook` |
| `filters.status` | boolean | `true` for switched-on templates, `false` for switched-off ones |
| `filters.campaign_id` | string | Templates of one campaign |

### Output

- List: `data` (newest first) and `meta` (`total`, `per_page`, `current_page`, `last_page`).
- Each item: `id`, `name`, `channel`, `locale`, `subject`, `preview_text`, `status`, `campaign_id`, `event_id`, `updated_at`.
- With `id`, also: `content`, `translations`, `variables`. `translations` and `variables` are saved from the dashboard. Sending does not use them, and they cannot be set here.
- Use `updated_at` as `expected_version` for an update.

## 8. `Lonio:marketing_newsletter_template_create`

Saves a new template, switched off.

### Inputs

| Name | Type | Required | Rules |
|---|---|---|---|
| `name` | string | yes | Up to 255 characters. Internal name |
| `channel` | string | yes | `email`, `sms`, `whatsapp`, `telegram`, `push` or `webhook`. Match the campaign's channel |
| `locale` | string or null | no | Up to 12 characters |
| `subject` | string or null | no | Up to 255 characters. Needed for email before sending |
| `preview_text` | string or null | no | Up to 255 characters |
| `content` | string | yes | HTML for email, plain text for other channels |
| `campaign_id` | string or null | no | ID of an existing campaign |
| `dry_run` | boolean | no | `true` validates and previews without saving |
| `idempotency_key` | string | no | Up to 255 characters. New key per intended change |

- Any other field is refused with "This tool does not take this field."
- `campaign_id` may point to a campaign in any status. The template stays switched off either way.

### Output

- Saved: `ok`, `id`, `revision_no`.
- Dry run: `ok`, `dry_run: true`, `valid: true`, `operation: "create"` and `would_write` (the validated fields, including `status: false`).

### Side effects

- None besides saving the template and a revision. Nothing is sent. No automation reacts to a template change.

## 9. `Lonio:marketing_newsletter_template_update`

Changes a switched-off template. Fields that are not sent keep their values.

### Inputs

| Name | Type | Required | Rules |
|---|---|---|---|
| `id` | string | yes | The template |
| `name` | string | no | Up to 255 characters. Cannot be emptied |
| `channel` | string | no | One of the six channels. Cannot be emptied |
| `locale` | string or null | no | Up to 12 characters. `null` removes the locale |
| `subject` | string or null | no | Up to 255 characters. `null` removes it |
| `preview_text` | string or null | no | Up to 255 characters. `null` removes it |
| `content` | string | no | Replaces the whole body. Never send `null` |
| `campaign_id` | string or null | no | Existing campaign ID. `null` detaches the template |
| `expected_version` | string | no | `updated_at` from your last read |
| `dry_run` | boolean | no | Preview without saving |
| `idempotency_key` | string | no | Up to 255 characters |

- `content` is replaced as a whole. To change one sentence, read the template with `id`, edit the full text, and send all of it.
- Anything else the dashboard stored on the template stays as it is.

### Output

- Saved: `ok`, `id`, `revision_no`.
- Dry run: also `changed`, listing each changed simple field with `from` and `to`.

### Refusal

- Switched-on template: `validation_failed` on `id` with "This template is in use. Switch it off in the dashboard before changing it here." Tell the user to change it in the dashboard, or to switch it off there first.

## 10. Examples

### Draft an email template with placeholders (preview first)

This template belongs to a draft campaign that hands out a coupon, so every recipient has a customer account. Replace the shop address and the unsubscribe sentence with what the user gives you.

```json
{
  "name": "Spring voucher 2027 - English",
  "channel": "email",
  "locale": "en",
  "subject": "Your spring voucher is here",
  "preview_text": "10% off your next order until 30 April",
  "content": "<table role=\"presentation\" width=\"100%\" cellpadding=\"0\" cellspacing=\"0\"><tr><td style=\"font-family:Arial,sans-serif;font-size:16px;line-height:1.5;color:#222222;padding:24px;\"><p>10% off your next order until 30 April.</p><p>Hello {{ customer.first_name }},</p><p>Thank you for shopping with us. Here is your personal code:</p><p style=\"font-size:22px;font-weight:bold;letter-spacing:1px;\">{{ coupon.code }}</p><p>The code works once, with your customer account.</p><p><a href=\"https://shop.example.com/\">Visit the shop</a>: https://shop.example.com/</p><p style=\"font-size:12px;color:#666666;\">You receive this email because you subscribed to our newsletter. To unsubscribe, visit https://shop.example.com/newsletter/unsubscribe</p></td></tr></table>",
  "campaign_id": "0f8b1f2e-5c1a-4d7e-9a3b-2c4d5e6f7a81",
  "dry_run": true,
  "idempotency_key": "tpl-spring-voucher-2027-en-1"
}
```

After the user approves the preview, send the same payload with `"dry_run": false` and the same `idempotency_key`.

### Change the subject of a switched-off template

```json
{
  "id": "6a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
  "subject": "Last days for your spring voucher",
  "expected_version": "2027-03-02T10:15:00+00:00",
  "idempotency_key": "tpl-spring-voucher-2027-en-subject-2"
}
```

## 11. Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` on `id` | The template is switched on | Change it in the dashboard |
| `validation_failed` on another field | A rule in the tables above | Fix only the listed fields |
| `validation_failed`, "This tool does not take this field." | A field outside the schema, such as `status` or `event_id` | Remove it |
| `not_found` | Unknown template ID | List templates again |
| `conflict` | The template changed since your read, or an `idempotency_key` was reused for a different change | Read again and ask the user; use a new key for a new change |
| `forbidden` | The user lacks the template permission in Lonio | Tell the user |
| `rate_limited` | Too many writes in a short time | Wait, then retry with the same key |

## 12. Undo

- An update can be rolled back with `Lonio:revision_restore`: `type` `newsletter_template`, the template `id` and the `revision_no` to return to. The same rule applies: it works only while the template is switched off.
- A created template cannot be deleted through Claude. It stays switched off and is never sent. Someone can delete it in the dashboard.
