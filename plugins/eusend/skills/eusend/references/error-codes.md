# Error codes

Every error response has the same shape:

```json
{ "error": "Invalid API key", "code": "UNAUTHORIZED" }
```

Reading the code: `error.name` (Node SDK), `e.code` (Python), `apiErr.Code` (Go).

## Full table

| Code                       | Status | Meaning                                                           | Action                                                     |
| -------------------------- | ------ | ----------------------------------------------------------------- | ---------------------------------------------------------- |
| `UNAUTHORIZED`             | 401    | Key missing, invalid, or revoked                                  | Fix the key. Never retry                                   |
| `FORBIDDEN`                | 403    | Key lacks permission for this action                              | Usually a `sending_access` key calling a read endpoint     |
| `NOT_FOUND`                | 404    | Resource does not exist                                           | Never retry                                                |
| `VALIDATION_ERROR`         | 400    | Body failed validation                                            | Read the message; fix the payload                          |
| `BAD_REQUEST`              | 400    | Malformed request                                                 | Fix the payload                                            |
| `CONFLICT`                 | 409    | Resource exists, or a scheduled email already started sending     | Never retry                                                |
| `RATE_LIMITED`             | 429    | >100 requests / 10s per org                                       | Wait `Retry-After` seconds, retry (the SDKs do this)       |
| `DAILY_LIMIT_EXCEEDED`     | 429    | Daily recipient ceiling hit                                       | Retry after midnight UTC                                   |
| `MONTHLY_LIMIT_EXCEEDED`   | 429    | Monthly quota, or the metered-billing ceiling above it            | Retry next month, raise your volume, or enable metered billing |
| `PLAN_LIMIT_EXCEEDED`      | 403    | Not allowed on this plan (domain limit, 100k manual suppressions) | Upgrade. Never retry                                       |
| `DOMAIN_NOT_VERIFIED`      | 403    | Sender domain not verified                                        | Verify the domain. Never retry                             |
| `ALL_SUPPRESSED`           | 422    | Every recipient is suppressed                                     | Terminal for this send. Not an escalation                  |
| `RECIPIENT_DOMAIN_UNDELIVERABLE` | 422 | A recipient domain publishes no mail exchanger, every mail server it lists points at `localhost` or a private address (parked typo domains such as `gmaii.com`), or it is an RFC 2606 reserved name (`example.com`, `*.invalid`, `*.test`). The message suggests the likely domain for a typo | Fix the address. Never retry. Live sends only — test-mode keys are not checked |
| `SENDING_SUSPENDED`        | 403    | Suspended after a high bounce/complaint rate or a review          | Contact support@eusend.dev                                 |
| `ACCOUNT_RESTRICTED`       | 403    | Account held pending review before its first send; not about anything it sent | Email support@eusend.dev. Never retry           |
| `WORKSPACE_INACTIVE`       | 403    | This workspace has no active subscription                         | Choose a plan in Settings → Billing. Never retry           |
| `SENDER_NOT_PERMITTED`     | 403    | `from` impersonates a brand the domain does not own, or is a sender identity this account has not used before | Change the display name, or ask support to add the sender. Only this message was refused |
| `LIST_SEND_HELD`           | 403    | Past the 500-recipient unreviewed list allowance                  | Wait for review. Retrying will not clear it                |
| `BROADCAST_HELD`           | 403    | Broadcast used its unreviewed allowance                           | Resumes from where it stopped once cleared. Do not re-send |
| `SERVICE_PAUSED`           | 503    | Platform-wide pause                                               | Retry shortly                                              |
| `ATTACHMENT_STORAGE_ERROR` | 503    | Attachment could not be stored; the send did not happen           | Retry                                                      |
| `PAYLOAD_TOO_LARGE`        | 413    | Body over 16 MB                                                   | Shrink it. Base64 inflates files ~33%                      |
| `INTERNAL_ERROR`           | 500    | Server error                                                      | Retry after a short delay                                  |

## Retry policy

```ts
const RETRYABLE = new Set([
  'RATE_LIMITED',
  'SERVICE_PAUSED',
  'ATTACHMENT_STORAGE_ERROR',
  'INTERNAL_ERROR',
])

// Quota codes are retryable, but on a horizon of hours or days — never in a tight loop.
const DEFERRABLE = new Set(['DAILY_LIMIT_EXCEEDED', 'MONTHLY_LIMIT_EXCEEDED'])
```

Everything else is terminal: the request or the account needs changing, and retrying only
burns rate limit.

Always pair a retry with an `Idempotency-Key`. A retry after a timeout — where the send may
well have succeeded before the connection dropped — is exactly the case that double-sends
without one.

The official SDKs apply this policy themselves, up to twice by default (`maxRetries` in Node,
`Client.MaxRetries` in Go, `eusend.max_retries` in Python; 0 turns it off): `RATE_LIMITED`
after `Retry-After`, network failures and `5xx` on reads and on sends, never the quota codes.
Sends carry a key the SDK generates per call. A `429` still reaching your code means the
retries ran out or `Retry-After` was over 60 seconds.

Every authenticated response carries `RateLimit-Limit`, `RateLimit-Remaining`,
`RateLimit-Reset` and `RateLimit-Policy`, so a high-volume sender can pace itself before
hitting a `429`.

## The four codes people misread

**`ALL_SUPPRESSED` is not a failure of your code.** Every recipient is on the suppression
list because they hard-bounced, complained, or were added deliberately. Log it and move on.
Do not page anyone, and do not un-suppress to "fix" it.

**`LIST_SEND_HELD` and `BROADCAST_HELD` are not rate limits.** Recipients within the
500-address allowance were delivered; the rest waits on a one-time manual review. Retrying
does nothing. A held broadcast resumes from where it stopped when cleared — sending it
again does not restart it, and re-sending a broadcast that was merely paused is a different
operation. Email support@eusend.dev if it's urgent.

**`MONTHLY_LIMIT_EXCEEDED` has two meanings.** With metered billing off (the default), it's
the monthly quota and sending has stopped. With it on, it's the hard ceiling — the point at
which the overage would have cost the price of the next volume up (twice the quota at the
top volume, where there is no next one) — which only support can raise. The message says
which.

**`FORBIDDEN` on a read is usually the key, not the plan.** A `sending_access` key may only
call `POST /emails`, `POST /emails/batch`, `PATCH /emails/:id`, and `POST /emails/:id/cancel`.
Listing emails or domains with one returns 403.

## Language specifics

**Python** — exception subclasses of `eusend.EusendError`: `MissingApiKeyError`,
`InvalidApiKeyError`, `ValidationError`, `NotFoundError`, `RateLimitError`,
`ApplicationError`. All three 429 codes raise `RateLimitError`, so branch on `e.code` to
tell a rate limit from an exhausted quota. Network failures that never reach the server
raise `ApplicationError` with `status_code is None`.

**Go** — every failure, including network errors, is an `*eusend.Error`. Code constants are
exported (`eusend.CodeMonthlyLimitExceeded`, …). `StatusCode` is `0` for a network failure.
On a 429, `RetryAfter`, `RateLimitReset`, and `RateLimitRemaining` are parsed from the
response headers for you.

**Node** — nothing throws on an API error; the failure is in the returned `error`. Network
failures do throw, so wrap in `try/catch` _and_ check `error`.
