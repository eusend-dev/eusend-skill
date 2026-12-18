# Testing

## Test-mode keys

A key starting `eu_test_` accepts sends, records them in the log, and fires the full webhook
lifecycle — but never delivers to a real inbox. Use one in development and CI.

By default a test send simulates `email.sent` → `email.delivered` → `email.opened` →
`email.clicked`, with opens and clicks following the message's tracking settings.

Webhook deliveries from a test send carry `test_mode: true` in the payload, so a shared
endpoint can tell them apart from production traffic.

## Simulating failures

The first address in `to` selects the simulated outcome by its local part.

| Send to        | Simulates                                    |
| -------------- | -------------------------------------------- |
| `bounced@…`    | A hard bounce — fires `email.bounced`        |
| `complained@…` | A spam complaint — fires `email.complained`  |
| anything else  | The normal delivered → opened → clicked path |

These simulated events exercise webhook handlers without adding live suppressions
or affecting the workspace's sending reputation.

## What test mode does not do

- It does not simulate inbound mail or provide a separate receiving inbox, and test keys
  cannot read received messages (`403 FORBIDDEN`) or enable or disable domain receiving.
  Send a real message to a paid workspace's receiving address to test `email.received` end
  to end.

- **Test keys cannot read real personal data.** Listing or fetching contacts, the
  suppression list and received mail returns `403 FORBIDDEN`, and a webhook's recent
  deliveries show only test-mode sends. Test sends ignore live suppressions. Live sends check them at acceptance and delivery.
- Test sends skip sender verification, recipient domain checks and live quotas.
  The default test cap is 10,000 emails per workspace per UTC day.
- Access restrictions, including `sending_access` and a `domain_id` pin, still apply.

## Testing a webhook handler

Point a test-mode webhook at a tunnel (`ngrok`, `cloudflared`) and send to `bounced@…` to
exercise the bounce path end to end.

To unit-test verification without any network, generate a signature the same way the server
does:

```ts
import { createHmac } from 'node:crypto'

function signWebhook(secret: string, id: string, timestamp: string, body: string) {
  return 'v1,' + createHmac('sha256', secret).update(`${id}.${timestamp}.${body}`).digest('base64')
}

const body = JSON.stringify({ type: 'email.bounced', email_id: 'test', tags: {}, timestamp: '…' })
const headers = {
  'webhook-id': 'msg_test_1',
  'webhook-timestamp': String(Math.floor(Date.now() / 1000)),
  'webhook-signature': signWebhook(
    secret,
    'msg_test_1',
    String(Math.floor(Date.now() / 1000)),
    body,
  ),
}
```

Assert on both branches: a valid signature is accepted, and a tampered body is rejected with 401. The second is the one that catches a handler that parses before verifying — mutate the
body after signing and the test must fail.

## CI

Give CI its own `eu_test_` key rather than sharing a developer's. Test-mode sends do not
consume the monthly quota's live budget, but they do exercise rate limits — 100 requests per
10 seconds per organization — so a test suite that fans out hundreds of parallel sends will
hit `RATE_LIMITED`. Serialize, or back off.

## Local development without any key

The SMTP bridge and the API both need a real key. For fully offline work, keep email behind a
small interface and swap the implementation, rather than trying to fake the API — then use a
test key in CI to exercise the real thing.
