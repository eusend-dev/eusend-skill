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
| `DOMAIN_NOT_VERIFIED`      | 403/409 | Sending refused (403) or unverified inbound domain (409)          | Verify the domain or check recipient restrictions.         |
| `ALL_SUPPRESSED`           | 422    | Every recipient is suppressed                                     | Terminal for this send. Not an escalation                  |
| `RECIPIENT_DOMAIN_UNDELIVERABLE` | 422 | A recipient domain publishes no mail exchanger, every mail server it lists points at `localhost` or a private address (parked typo domains such as `gmaii.com`), or it is an RFC 2606 reserved name (`example.com`, `*.invalid`, `*.test`). The message suggests the likely domain for a typo | Fix the address. Never retry. Live sends only — test-mode keys are not checked |
| `SENDING_SUSPENDED`        | 403    | Suspended after a high bounce/complaint rate or a review          | Contact support@eusend.dev                                 |
| `ACCOUNT_RESTRICTED`       | 403    | Account held pending review before its first send; not about anything it sent | Email support@eusend.dev. Never retry           |
| `WORKSPACE_INACTIVE`       | 403    | This workspace has no active subscription                         | Choose a plan in Settings → Billing. Never retry           |
| `SENDER_NOT_PERMITTED`     | 403    | `from` impersonates a brand the domain does not own, or is a sender identity this account has not used before | Change the display name, or ask support to add the sender. Only this message was refused |
| `LIST_SEND_HELD`           | 403    | The API refused the message or batch item before queueing.        | Save it and resubmit after approval.                       |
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

Handle other codes individually. For `LIST_SEND_HELD`, resubmit refused
messages after review. A held broadcast resumes automatically.

Always pair a retry with an `Idempotency-Key`. A retry after a timeout — where the send may
well have succeeded before the connection dropped — is exactly the case that double-sends
without one.

The official SDKs apply this policy themselves, up to twice by default (`maxRetries` in Node,
`Client.MaxRetries` in Go, `eusend.max_retries` in Python; 0 turns it off): `RATE_LIMITED`
after `Retry-After`, network failures and `5xx` on reads and on sends, never the quota codes.
With retries enabled the SDK generates a key per send call if you omit one.
Provide a stable key when retrying across calls. Keys expire with the email log.

When present, use `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`
and `RateLimit-Policy` to pace requests. Earlier permission checks or an
unavailable limiter can leave these headers absent.

## The four codes people misread

**`ALL_SUPPRESSED` is not a failure of your code.** Every recipient is on the suppression
list because they hard-bounced, complained, or were added deliberately. Log it and move on.
Do not page anyone, and do not un-suppress to "fix" it.

**List review.** A `LIST_SEND_HELD` refusal queues nothing for that message or
batch item. Save it and submit it again after approval. When retrying only failed
items, use a new batch key. A broadcast held for review (`BROADCAST_HELD`)
resumes automatically after approval.

**`MONTHLY_LIMIT_EXCEEDED` can indicate the included quota or the metered
ceiling.** Check the message. The overage charge is capped at the price difference
to the next standard tier. The top tier allows up to one extra month's quota.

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

**Node** — check the returned `error`. Fetch failures and failures reading a successful
response can both return `application_error`. The send may already have succeeded.
Retry with the original key and unchanged payload.
