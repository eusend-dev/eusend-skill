# Audiences, broadcasts, and suppressions

## Audiences and contacts

```ts
const { data: audience } = await client.audiences.create('Newsletter')

await client.audiences.createContact(audience.id, {
  email: 'user@example.com',
  firstName: 'Jane',
  lastName: 'Smith',
  // Custom properties, usable as {{plan}} / {{company}} in a broadcast body. Values are
  // strings; keys are lowercase [a-z0-9_] starting with a letter, 20 per contact. The
  // built-ins (email, name, first_name, last_name, full_name, unsubscribe_url) are
  // rejected as keys.
  properties: { plan: 'pro', company: 'Acme' },
})

// Bulk import — up to 1,000 per call. `unsubscribed` and `createdAt` exist so a list
// migrated from another provider keeps its history.
await client.audiences.batchCreateContacts(audience.id, {
  contacts: [
    { email: 'alice@example.com', firstName: 'Alice' },
    { email: 'bob@example.com', unsubscribed: true, createdAt: '2024-02-01T10:00:00.000Z' },
  ],
})

await client.audiences.listContacts(audience.id, { subscribed: true, search: 'gmail.com' })
await client.audiences.updateContact(audience.id, contactId, { unsubscribed: true })
// Optional cleanup after the examples: await client.audiences.deleteContact(audience.id, contactId)
await client.audiences.list()
await client.audiences.get(audience.id) // { id, name, createdAt, updatedAt, contactCount }
await client.audiences.update(audience.id, { name: 'Product updates' })
// Optional cleanup after the examples: await client.audiences.delete(audience.id)
```

`createContact` upserts, so re-importing a list doesn't duplicate anyone. It also
REPLACES `properties`; a batch import merges them instead, so a CSV carrying only `plan`
won't drop a `company` an earlier import set.

A batch upsert **adds or corrects, never destroys**. A field the payload omits is left
alone rather than overwritten with null, so importing `email` alone will not blank
everyone's name.

It can also only ever ADD an opt-out. `unsubscribed: false` will not clear an existing
one, and neither will omitting the field — a stale CSV cannot put somebody back on a list
they left. Re-subscribing is a consent decision: `updateContact`, one contact at a time.

## Contact properties

The org-wide registry behind the `properties` bag. Declaring is optional — a property sent
on a contact that was never declared registers itself as a `string` — so this is about
giving one a type and a fallback.

```ts
await client.contactProperties.create({
  key: 'plan',
  type: 'string', // or 'number': checked on write, still rendered as the string you sent
  fallbackValue: 'free', // substituted into {{plan}} for contacts with no value
})

await client.contactProperties.list() // what {{variables}} exist — read before writing copy
await client.contactProperties.update(id, { fallbackValue: 'trial' })
await client.contactProperties.delete(id) // { deleted: true, contactsUpdated: 1240 }
```

`key` and `type` are fixed at creation; only the fallback can change. Deleting strips the
key from every contact in the org and is not undoable, so confirm before calling it.

## Topics

Kinds of email a contact can subscribe to and leave independently. Org-wide, like contact
properties. Scope a broadcast to one and it reaches only the people who want that kind of
mail, so an unsubscribe becomes a preference change instead of losing the contact.

```ts
const { data: topic } = await client.topics.create({
  name: 'Product updates',
  defaultSubscription: 'opt_in', // or 'opt_out'
  description: 'New features and changes.', // shown on the unsubscribe page
  visibility: 'public', // 'private' (default) hides it from contacts not opted in
})

await client.topics.list() // what topics exist — read before scoping a broadcast
await client.topics.subscribe(topic.id, contactId, true)
await client.topics.clearSubscription(topic.id, contactId) // back to the default
await client.topics.update(topic.id, { visibility: 'private' })
// Keep the topic for the broadcast below. Deleting it widens drafts to the full audience.
```

`default_subscription` decides what a contact who never chose receives:

| Default   | A contact who never chose                          |
| --------- | -------------------------------------------------- |
| `opt_in`  | **receives** it until they explicitly unsubscribe   |
| `opt_out` | **does not** until they explicitly subscribe        |

It is **fixed at creation** and `PATCH` rejects it. Flipping an opt-out topic to opt-in
would start mailing everyone who never asked, and nothing stored says which of them would
have agreed. Changing it means creating a new topic.

`clearSubscription` is not the same as `subscribe(..., false)`: it forgets the choice
entirely, so on an opt-in topic the contact starts receiving it again.

**The contact's global subscription still wins.** An unsubscribed contact receives nothing,
whatever their topic preferences say — topics narrow a send, never widen it.

Topics scope **broadcasts only**. `POST /emails` is unaffected, which is deliberate: a
receipt or a password reset must never be filtered by a marketing preference.

## Broadcasts

A broadcast is one message to a whole audience. Creating and sending are deliberately
separate calls.

```tsx
const { data } = await client.broadcasts.create({
  name: 'May newsletter',
  audienceId: audience.id,
  topicId: topic.id, // optional — narrows the audience to that topic's subscribers
  from: 'hello@acme.com',
  subject: 'May update',
  html: '<p>Hi {{first_name}}…</p>',
  // or: react: <MayNewsletter />   or: templateId: '…'
})

// Send a real preview to a team member or an address on a verified domain.
await client.broadcasts.test(data.id, { to: ['you@acme.com'] })
```

For immediate delivery use `await client.broadcasts.send(data.id)`. To schedule
instead, compute a future UTC time up to 30 days ahead. Past times can send
immediately.

```ts
const scheduledAt = new Date(Date.now() + 3_600_000).toISOString()
await client.broadcasts.send(data.id, { scheduledAt })
```

Call `await client.broadcasts.cancel(data.id)` to cancel a scheduled broadcast.
A sent broadcast cannot be cancelled.

### Sending to an audience requires a paid plan

`broadcasts.send` returns `403 PLAN_LIMIT_EXCEEDED` on the free plan. Everything else works
there — creating audiences and contacts, composing, and `broadcasts.test`.

`broadcasts.test` is the free-plan path for checking a campaign end to end. It delivers the
real message through the real sending path, but only to a team member's account email or an
address on a domain the account has verified (anything else is `403 DOMAIN_NOT_VERIFIED`).
The broadcast's own `from` domain must be verified too, so a test needs DNS done. It prefixes the subject with `[Test]`, and
does not touch the broadcast's status or stats. It costs daily and monthly quota like any other
send, and needs a LIVE key — "test" here means a dress rehearsal, not `eu_test_` sandbox mode.

**Broadcasts never continue past the plan quota**, whatever the metered-billing setting says.
That only covers transactional `POST /emails` and `/emails/batch`.

### Held broadcasts

A broadcast moves to `held` when eusend needs to look at it first, for example because its
sender name looks like a brand the account does not represent. Trying to send it again returns
`403 BROADCAST_HELD`. Write to `support@eusend.dev`; once cleared it continues from where it
stopped, so do not recreate it.

## Unsubscribes

Broadcasts carry an unsubscribe link to a hosted page at
`https://api.eusend.dev/unsubscribe/:token`. Confirming removes the contact from that
audience. The contact record is kept; only the subscription status changes.

eusend adds that link in an English footer. To word it yourself or write it in another
language, link to `{{unsubscribe_url}}` in the broadcast HTML, for example
`<a href="{{unsubscribe_url}}">Se désabonner</a>`. It replaces the footer. The footer stays
if the placeholder is only plain text, or the link is empty or hidden. Broadcasts only: in
`POST /emails` it is an ordinary variable.

The page itself follows the recipient's browser: English, French, German, Spanish, Italian,
Dutch, Norwegian, Swedish, Danish or Finnish, else English. To choose it, add `?lang=` (`en`,
`fr`, `de`, `es`, `it`, `nl`, `no`, `sv`, `da`, `fi`) after the placeholder:
`{{unsubscribe_url}}?lang=fr`. If the org wrote its own page text in the dashboard, that text is
shown as written in every language.

If the org has topics, that page also lists a checkbox per topic the contact can see —
public ones, plus private ones they explicitly joined — so leaving one kind of mail no
longer means leaving the list. A broadcast sent under a topic carries a **topic-scoped**
link and `List-Unsubscribe` header, so Gmail's one-click retires that topic rather than
the whole list.

**Unsubscribed is not suppressed.** An unsubscribed contact is excluded from future
broadcasts to that audience, and nothing else. Transactional mail via `POST /emails` still
reaches them — which is usually correct for receipts and password resets, and wrong if the
user asked to hear nothing at all. For a total opt-out, add them to the suppression list
explicitly.

## Suppressions

Addresses the organization will not send to, across every API key and sending domain. Never
shared between organizations. A send to a suppressed address is skipped silently and recorded
with status `suppressed`; if _every_ recipient is suppressed, the request fails with
`ALL_SUPPRESSED` (422).

| Reason      | Added by                        |
| ----------- | ------------------------------- |
| `bounce`    | Automatically, on a hard bounce |
| `complaint` | Automatically, on a spam report |
| `manual`    | By you, via API or dashboard    |

```ts
await client.suppressions.list({ reason: 'bounce', limit: 50 })
await client.suppressions.list({ email: '@acme.com' }) // substring match
await client.suppressions.create({ email: 'opted-out@example.com' })
await client.suppressions.import([
  'one@example.com',
  { email: 'two@example.com', reason: 'complaint' },
])
await client.suppressions.remove('invalid@example.com') // by entry id or by address
const { data: csv } = await client.suppressions.export() // whole list, streamed CSV
```

Adding an already-suppressed address returns `200` with the **existing** entry — a manual add
never overwrites the reason, so it can't mask a real bounce. Import takes up to 1,000 per
call; items may be bare strings, so a CSV column works as-is. The response reports `count`,
`already_suppressed`, and `duplicates`.

Manual entries are capped at 100,000 per organization (`PLAN_LIMIT_EXCEEDED` past it).
Bounces and complaints are never refused.

Test-mode keys can neither read nor modify the list.

### Two rules

**Import before the first send when migrating.** Export the previous provider's suppression
list and import it _before_ sending anything. Otherwise every address that already
hard-bounced there gets a fresh attempt from a new IP, which is the fastest way to wreck a
new sender's reputation. The dashboard's CSV importer handles SendGrid, Mailgun, Postmark,
and SES export formats.

**Removing an entry is a real decision.** Un-suppressing lets you mail an address that
bounced or complained. Do it when you know the mailbox was fixed or the complaint was a
mistake — never to retry a list that is failing. Doing it in bulk is what gets an account
suspended with `SENDING_SUSPENDED`.
