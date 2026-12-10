# Newsletter segments reference

## Contents

1. Audiences, subscribers and segments
2. Who can receive a campaign
3. The `filters` object
4. Rules you cannot see or set here
5. Slug rules
6. Segment `status`
7. When a segment is locked
8. `Lonio:marketing_newsletter_segment_read`
9. `Lonio:marketing_newsletter_segment_create`
10. `Lonio:marketing_newsletter_segment_update`
11. Examples
12. Errors
13. Undo

## 1. Audiences, subscribers and segments

- A subscriber is one contact in the store's newsletter list. Subscribers are never returned by any tool here.
- An audience is a list that subscribers join, such as the store's main newsletter list. Each subscriber has a subscription status per audience.
- Sign-ups through the storefront newsletter form join the store's default newsletter audience unless the form names another one. Their `source` is `newsletter`. The form does not save a locale, so a `locales` rule leaves them out unless a locale was added later, for example by an import.
- A segment is a saved set of rules that narrows the subscribers of an audience, or of the whole store.
- No tool lists audiences. Find an audience ID in `audience_id` of an existing segment or campaign. The name and slug of a campaign's audience appear in `Lonio:marketing_newsletter_analytics_read` with that `campaign_id`.
- No tool counts how many subscribers a segment reaches.

## 2. Who can receive a campaign

When someone launches a campaign in the dashboard, Lonio picks recipients in this order. Every step must pass.

1. The subscriber's status is `subscribed`. Subscribers who are `pending` (they have not yet confirmed a sign-up the store asked them to confirm), `unsubscribed` or `suppressed` never receive anything.
2. Audience: the campaign's `audience_id` is used. If the campaign has none, the segment's `audience_id` is used. The subscriber must be subscribed to that audience and not unsubscribed from it. If neither has an audience, every subscribed subscriber of the store is a candidate.
3. The segment's rules (section 3).
4. The subscriber has an address for the campaign's channel: email address for `email`, phone for `sms`, WhatsApp number for `whatsapp`, Telegram chat for `telegram`.
5. The subscriber has not switched that channel off in their own preferences.
6. The address is not suppressed for that channel. Bounces, complaints and unsubscribes reported by the email provider create suppressions. Staff can add suppressions in the dashboard.
7. If the campaign hands out a coupon, only subscribers with a customer account receive it.

- If the campaign's audience differs from the segment's audience, the segment's audience is ignored.
- Automations use the same steps, and also narrow to the person the store event is about. See the automations reference.

## 3. The `filters` object

All rules are optional. Rules combine with AND: a subscriber must pass every rule that is set.

| Key | Type | A subscriber passes when |
|---|---|---|
| `locales` | array of strings | Their saved locale is one of these values, compared exactly. Subscribers without a saved locale never pass |
| `sources` | array of strings | Their `source` is one of these values. Storefront sign-ups have `newsletter`. Other values come from imports or the dashboard |
| `tags` | array of strings | They carry every listed tag. This is "all of", not "any of" |
| `email_domain` | string | Their email address ends with `@` and this domain. A leading `@` is ignored. A domain does not match its subdomains |
| `has_user` | boolean | `true`: they have a customer account. `false`: they have none. Leave the key out to allow both |
| `channels` | array of strings | This rule does not look at subscribers. The campaign's channel must be in the list, otherwise the segment matches nobody |

- An empty list or an empty string counts as "no rule".
- Lonio does not check the values. A misspelled locale, source, tag or channel silently matches nobody. Copy the spelling from an existing segment, or ask the user.
- For `channels`, use only `email`, `sms`, `whatsapp`, `telegram`, `push` and `webhook`.
- `has_user: false` is a rule. It is not the same as leaving `has_user` out.
- To find the store's locale, source and tag spellings, read existing segments with `id`. No tool lists subscriber values.

## 4. Rules you cannot see or set here

- A segment made in the dashboard can also pick or exclude single subscribers, or match custom subscriber attributes. Reads do not show these rules, and they cannot be set here.
- They stay as they are when you update `filters`. A dry-run preview of an update may list them inside `would_write.filters`. Leave them alone.
- A dashboard segment may show `locale` or `source` with a single value. They work like a one-item `locales` or `sources` list. You cannot send them. Sending `filters` removes them, so move their value into `locales` or `sources`.

## 5. Slug rules

- `slug` is optional on create. If it is empty, Lonio makes it from `name`: lowercase Latin letters, digits and hyphens.
- A slug must be unique across all segments, up to 255 characters. Two segments with the same name therefore need different slugs.
- If the name is not written in Latin letters, send your own slug.
- On update, the slug stays when you leave it out, even if you change the name. Sending `null` also keeps the current slug.

## 6. Segment `status`

- `status` is a true or false flag on the segment. It is required on create.
- The code that picks recipients does not check it.

## 7. When a segment is locked

- As soon as any campaign has the segment in `segment_id`, the segment can no longer be changed here. This includes draft campaigns.
- The single read shows `campaigns_count`. A value above 0 means locked.
- To give a draft campaign different rules: create a new segment, then point the draft campaign at it with `Lonio:marketing_newsletter_campaign_update`. The old segment unlocks when no campaign uses it any more.

## 8. `Lonio:marketing_newsletter_segment_read`

Lists segments, or returns one with its rules.

### Inputs

| Name | Type | Notes |
|---|---|---|
| `id` | string | One segment in full. Leave out to list |
| `per_page` | integer | 1 to 100. Default 20 |
| `page` | integer | From 1. Default 1 |
| `search` | string | Part of the `name` or `slug` |
| `filters.status` | boolean | Segments with this flag |
| `filters.audience_id` | string | Segments of one audience |

### Output

- List: `data` (newest first) and `meta` (`total`, `per_page`, `current_page`, `last_page`).
- Each item: `id`, `name`, `slug`, `description`, `status`, `audience_id`, `updated_at`.
- With `id`, also:
  - `filters`: only the visible rule keys (`locales`, `sources`, `channels`, `tags`, `email_domain`, `has_user`, and `locale` or `source` from the dashboard);
  - `campaigns_count`: how many campaigns use the segment.
- Lists of single subscribers are never included.

## 9. `Lonio:marketing_newsletter_segment_create`

### Inputs

| Name | Type | Required | Rules |
|---|---|---|---|
| `name` | string | yes | Up to 255 characters |
| `slug` | string or null | no | Unique, up to 255 characters. Made from `name` when empty |
| `description` | string or null | no | Internal note |
| `audience_id` | string or null | no | ID of an existing audience |
| `status` | boolean | yes | Flag on the segment (section 6) |
| `filters` | object | no | Keys from section 3 only |
| `dry_run` | boolean | no | Preview without saving |
| `idempotency_key` | string | no | Up to 255 characters |

- Any other key, at the top level or inside `filters`, is refused with "This tool does not take this field."

### Output

- Saved: `ok`, `id`, `revision_no`.
- Dry run: `ok`, `dry_run: true`, `valid: true`, `operation: "create"`, `would_write` (including the slug Lonio would use).

### Side effects

- None besides saving the segment and a revision. Nothing is sent.

## 10. `Lonio:marketing_newsletter_segment_update`

Changes a segment that no campaign uses. Top-level fields that are not sent keep their values.

### Inputs

Same fields as create, all optional, plus `id` (required) and `expected_version`.

### How `filters` is applied

- Sending `filters` replaces every visible rule. A rule you leave out of `filters` is removed.
- Always send the complete set of rules: start from the `filters` of a fresh read and change only what the user asked.
- `"filters": {}` removes every visible rule.
- Hidden dashboard rules (section 4) stay.
- Not sending `filters` keeps all rules.

### Output

- Saved: `ok`, `id`, `revision_no`.
- Dry run: also `changed` for changed simple fields. Compare `filters` yourself from `would_write`.

### Refusal

- A campaign uses the segment: `validation_failed` on `id` with "A campaign uses this segment. Change it in the dashboard."
- An unknown key in `filters`: refused before anything is saved.

## 11. Examples

### Segment by locale and tag (preview first)

English-speaking subscribers tagged `vip` who have a customer account.

| Field | Type | Value |
|---|---|---|
| `name` | string | `English VIP customers` |
| `slug` | string | `english-vip-customers` |
| `description` | string | `English-speaking subscribers with the vip tag and a customer account` |
| `audience_id` | string | `5d2e8c41-7b3a-4f10-8e6d-9a1b2c3d4e5f` |
| `status` | boolean | `true` |
| `filters.locales` | array of string | `en`, `en_GB`, `en_US` |
| `filters.tags` | array of string | `vip` |
| `filters.has_user` | boolean | `true` |
| `dry_run` | boolean | `true` |
| `idempotency_key` | string | `seg-english-vip-1` |

### Replace the rules of an unused segment

The current rules were `locales` `["en"]` and `tags` `["vip"]`. The user wants to add `en_GB` and keep the tag. Send both rules.

| Field | Type | Value |
|---|---|---|
| `id` | string | `8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d` |
| `filters.locales` | array of string | `en`, `en_GB` |
| `filters.tags` | array of string | `vip` |
| `expected_version` | string | `2027-03-01T08:00:00+00:00` |
| `idempotency_key` | string | `seg-english-vip-locales-2` |

## 12. Errors

| Error | Cause | What to do |
|---|---|---|
| `validation_failed` on `id` | A campaign uses the segment | Create a new segment, or change it in the dashboard |
| `validation_failed` on `slug` | The slug is taken | Choose another slug |
| `validation_failed` on `audience_id` | Unknown audience ID | Copy it from an existing segment or campaign |
| `validation_failed`, "This tool does not take this field." | A key outside the schema, for example `filters.subscriber_ids` | Remove it. Single subscribers cannot be picked here |
| `not_found` | Unknown segment ID | List segments again |
| `conflict` | Changed since your read, or a reused `idempotency_key` | Read again and ask the user |
| `forbidden` | The user lacks the segment permission in Lonio | Tell the user |
| `rate_limited` | Too many writes in a short time | Wait, then retry with the same key |

## 13. Undo

- An update can be rolled back with `Lonio:revision_restore`: `type` `newsletter_segment`, the segment `id` and the `revision_no`. It is refused while a campaign uses the segment, and when the segment holds hidden dashboard rules (section 4).
- A created segment cannot be deleted through Claude. Someone can delete it in the dashboard.
