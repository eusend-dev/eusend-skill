# Webhooks

Real-time HTTPS POSTs when an email's state changes. Failed deliveries are retried with
exponential backoff for about four hours (10 attempts). Your endpoint must return `2xx` **directly** — a `3xx` redirect is
not followed and counts as a failure.

## Subscribe

Use an HTTPS URL without embedded credentials. Test credentials see only the endpoint origin.

```ts
const { data } = await client.webhooks.create({
  url: 'https://yourapp.com/webhooks/eusend',
  events: ['email.delivered', 'email.bounced', 'email.complained'],
  // or: events: ['*'] for everything, including future event types
})
data.secret // store this now — needed to verify signatures
```

Lost the secret? `GET /webhooks/:id/secret`, or the dashboard. Rotating with
`POST /webhooks/:id/rotate-secret` takes effect **immediately** — the old secret stops
verifying on the next delivery, so update your endpoint first unless you're rotating
because it leaked.

The URL must be publicly reachable. Private, loopback, and internal addresses are rejected
at creation _and_ re-checked after DNS resolution before every delivery, so pointing a
webhook at an internal host won't work even if DNS changes later.

## Redelivering after an outage

Once a broken endpoint is fixed, send it what it missed. Needs a live full-access key or the
dashboard (test keys, sending-only keys and connected apps are refused), and an enabled endpoint.

```ts
await client.webhooks.redeliver(webhookId, deliveryId) // one failed or delivered delivery
await client.webhooks.redeliverFailed(webhookId, { since: new Date(Date.now() - 86_400_000) })
// → { queued, remaining }: 1,000 per call, oldest first; call again while remaining > 0
```

A redelivery is the same delivery again: same `webhook-id`, same payload (its `timestamp` is
when the event happened), a fresh `webhook-timestamp`, the current secret and URL, one attempt.
Event types the endpoint no longer subscribes to are refused or skipped. Events that happened
while the endpoint was **disabled** were never queued, so there is nothing to redeliver.

## Events

| Event              | Fires when                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `email.sent`       | Accepted and in transit. Adds `provider_message_id`                                                                       |
| `email.delivered`  | Receiving server confirmed delivery. Adds `recipients`                                                                    |
| `email.delivery_delayed` | Delayed (receiving server deferred it, or delivery is paced); still retrying. Fires once per email. Adds `smtp_code`, `diagnostic`, `recipients` |
| `email.bounced`    | Hard bounce; suppressed only when about the address. Adds `bounce_type`, `diagnostic`, `smtp_code` or `dsn_status`, `recipients`, `counts_toward_reputation` |
| `email.complained` | Marked as spam; auto-suppressed. Adds `recipients`                                                                        |
| `email.opened`     | Opened — requires `track_opens`. Fires once per email                                                                     |
| `email.clicked`    | Tracked link clicked — requires `track_clicks`. Adds `link_id`, `url`                                                     |
| `email.failed`     | Will not be delivered, and no recipient server rejected it — abandoned after retries or never queued. Adds `reason`       |
| `email.suppressed` | Recipients on the suppression list were dropped and not sent to. Adds `recipients`                                        |
| `email.received`   | Mail arrived at a receiving address. Metadata only; see [receiving.md](receiving.md)                                      |
| `contact.unsubscribed` | Contact left the list (`topic_id: null`) or one topic via the unsubscribe page. Adds `contact_id`, `audience_id`, `email`, `topic_id`. No `email_id` |
| `account.reputation_changed` | Account moved between `healthy`, `limited` and `paused`. Adds `state`, `previous_state`, `reason`. No `email_id` |

Soft/transient failures are retried internally and never fire `email.bounced`; the first one
fires `email.delivery_delayed`.

## Payload

```json
{
  "type": "email.delivered",
  "email_id": "9a8b7c6d-5e4f-4a3b-8c1d-0e9f8a7b6c5d",
  "recipients": ["alice@example.com"],
  "tags": { "category": "shipping_update" },
  "timestamp": "2026-05-20T10:00:03.000Z"
}
```

Outbound-email payloads always include `type`, `email_id`, `tags`, and `timestamp`. `tags` is `{}` when the send
had none — never absent — so `payload.tags.category` is safe to read without guarding. Test
mode deliveries also carry `test_mode: true`.

`email.received` instead identifies the message with `inbound_email_id` and has no send
tags. Fetch its body and attachment bytes through the receiving API.

## Verification

Headers on every delivery:

| Header              | Contents                   |
| ------------------- | -------------------------- |
| `webhook-id`        | Unique delivery ID         |
| `webhook-timestamp` | Unix seconds               |
| `webhook-signature` | `v1,` + base64 HMAC-SHA256 |

The signature is `HMAC-SHA256(secret, "{webhook-id}.{webhook-timestamp}.{raw body}")`,
base64-encoded, prefixed with `v1,`. The secret is used as-is (UTF-8) as the HMAC key —
not the `whsec_` format, so Svix/Standard Webhooks libraries will not verify it.

**Two things break this, both silently:**

1. **Parsing JSON before verifying.** The signature covers the exact bytes received.
   `JSON.stringify(JSON.parse(body))` is a different byte string. Capture the raw body.
2. **Non-constant-time comparison.** `===` leaks how much of the signature matched.

### Node (Express)

`express.json()` discards the raw body — use `express.raw()` on this route.

```ts
import express from 'express'
import { createHmac, timingSafeEqual } from 'node:crypto'

app.post('/webhooks/eusend', express.raw({ type: 'application/json' }), (req, res) => {
  const body = req.body.toString('utf8')
  const signed = `${req.headers['webhook-id']}.${req.headers['webhook-timestamp']}.${body}`
  const expected =
    'v1,' + createHmac('sha256', process.env.EUSEND_WEBHOOK_SECRET!).update(signed).digest('base64')

  const received = Buffer.from(String(req.headers['webhook-signature'] ?? ''), 'utf8')
  const digest = Buffer.from(expected, 'utf8')

  // timingSafeEqual throws on a length mismatch — check length first, or a
  // missing/truncated header crashes the handler instead of returning 401.
  if (received.length !== digest.length || !timingSafeEqual(received, digest)) {
    return res.sendStatus(401)
  }

  const event = JSON.parse(body)
  // Acknowledge fast; do the work out of band.
  res.sendStatus(200)
  void handleEvent(event)
})
```

### Node (Next.js route handler / Web standard)

```ts
export async function POST(req: Request) {
  const body = await req.text() // raw, before any parsing
  const signed = `${req.headers.get('webhook-id')}.${req.headers.get('webhook-timestamp')}.${body}`
  const expected =
    'v1,' + createHmac('sha256', process.env.EUSEND_WEBHOOK_SECRET!).update(signed).digest('base64')

  const received = Buffer.from(req.headers.get('webhook-signature') ?? '', 'utf8')
  const digest = Buffer.from(expected, 'utf8')
  if (received.length !== digest.length || !timingSafeEqual(received, digest)) {
    return new Response('invalid signature', { status: 401 })
  }

  await handleEvent(JSON.parse(body))
  return new Response(null, { status: 200 })
}
```

### Python (Flask)

```python
import base64, hashlib, hmac, os
from flask import request, abort

@app.post('/webhooks/eusend')
def eusend_webhook():
    body = request.get_data()  # bytes, unparsed
    signed = b'%s.%s.%s' % (
        request.headers.get('webhook-id', '').encode(),
        request.headers.get('webhook-timestamp', '').encode(),
        body,
    )
    mac = hmac.new(os.environ['EUSEND_WEBHOOK_SECRET'].encode(), signed, hashlib.sha256)
    expected = 'v1,' + base64.b64encode(mac.digest()).decode()

    if not hmac.compare_digest(expected, request.headers.get('webhook-signature', '')):
        abort(401)

    handle_event(request.get_json())
    return '', 200
```

### Go

```go
func handler(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(r.Body)
	if err != nil {
		w.WriteHeader(http.StatusBadRequest)
		return
	}

	signed := fmt.Sprintf("%s.%s.%s",
		r.Header.Get("webhook-id"), r.Header.Get("webhook-timestamp"), body)

	mac := hmac.New(sha256.New, []byte(os.Getenv("EUSEND_WEBHOOK_SECRET")))
	mac.Write([]byte(signed))
	expected := "v1," + base64.StdEncoding.EncodeToString(mac.Sum(nil))

	if !hmac.Equal([]byte(expected), []byte(r.Header.Get("webhook-signature"))) {
		w.WriteHeader(http.StatusUnauthorized)
		return
	}

	handleEvent(body)
	w.WriteHeader(http.StatusOK)
}
```

## Handler design

**Acknowledge first, work after.** Return `2xx` as soon as the signature checks out and
process asynchronously. A handler that does slow work inline times out and gets retried,
which is how one event becomes four.

**Be idempotent.** Retries and redeliveries mean the same `webhook-id` can arrive more than
once. Key your processing on it.

**Route on tags, not lookups.** Every event carries the send's tags, so one endpoint serves
several kinds of mail without fetching the email first:

```ts
if (event.type === 'email.bounced' && event.tags.category === 'password_reset') {
  // a reset mail that bounced is a locked-out user
  alertOnCriticalBounce(event)
}
```

## Reading a bounce

```json
{
  "type": "email.bounced",
  "email_id": "9a8b7c6d-…",
  "bounce_type": "Uncategorized",
  "smtp_code": 554,
  "diagnostic": "Your access to this mail system has been rejected due to poor reputation…",
  "recipients": ["alice@example.com"],
  "counts_toward_reputation": false,
  "tags": {},
  "timestamp": "2026-05-20T10:00:03.000Z"
}
```

`bounce_type` is eusend's classifier bucket and is frequently `Uncategorized` — a real
rejection with no specific rule. It alone won't distinguish an invalid mailbox from a
reputation block.

- `smtp_code` — numeric reply code. Absent when the bounce arrived asynchronously as a DSN.
- `dsn_status` — dotted status (`5.1.1`), present only on async DSN bounces, in place of `smtp_code`.
- `diagnostic` — the remote server's reason, trimmed to 500 chars, with eusend's sending IPs shown as `[sending IP]`. Absent if none was sent.
- `counts_toward_reputation` — `true` when the rejection was about the address: it counts toward the bounce rate and the address was suppressed. `false` when it was about the sending side or temporary (blocked IP, failed authentication, blocklisted link, full mailbox): not suppressed, nothing to clean from the list.

**Branch on `bounce_type` or `smtp_code`. Never match on `diagnostic`** — wording varies by
provider and changes without notice. Treat it as text for humans and logs.

When `counts_toward_reputation` is `true` the address is suppressed automatically; there is
nothing to do to stop sending to it. When it is `false` the address stays sendable — fix the
cause in `diagnostic` (or wait it out) rather than removing the address from the list.
