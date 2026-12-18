# Domains and DNS

For live sends from your own domain, verify it first. An unverified sender fails with
`DOMAIN_NOT_VERIFIED` (403).

## Add a domain

```ts
const { data } = await client.domains.create('acme.com')
data.records // every record to publish, in order
data.dkim // { type: 'TXT', name: 'eusend._domainkey.acme.com', value: 'v=DKIM1; …' }
data.dmarc // { type: 'TXT', name: '_dmarc.acme.com', value: 'v=DMARC1; p=none; …' }
```

```bash
curl -X POST https://api.eusend.dev/domains \
  -H "Authorization: Bearer $EUSEND_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "name": "acme.com" }'
```

eusend generates a 2048-bit RSA DKIM keypair per domain. Publish the records, then trigger
verification:

```ts
await client.domains.verify(domainId)
```

`POST /domains/:id/verify` moves the domain to `verified` or `failed`. DNS typically
propagates in under an hour but can take up to 48.

Rest of the surface: `client.domains.list()`, `.get(id)`, `.delete(id)`.

## The records

### DKIM — required

| Type  | Host                         | Value                            |
| ----- | ---------------------------- | -------------------------------- |
| `TXT` | `eusend._domainkey.acme.com` | `v=DKIM1; k=rsa; p=<public key>` |

This lets receivers verify the DKIM signature for your domain.

### SPF — do NOT add one to the root domain

**This is the most common mistake, and it causes real damage.**

SPF authenticates the envelope sender (the bounce address), not the `From:` header.
eusend's mail carries its own bounce domain, so an SPF record on `acme.com` is never
consulted for it — adding `include:_spf.eusend.dev` there authorises nothing.

Worse, a domain may publish only **one** SPF record. A second one makes SPF fail for
_every_ service sending from that domain, including the company's own Google Workspace or
Microsoft 365 mail. If an SPF record already exists, leave it exactly as it is.

A passing, aligned DKIM signature is sufficient for DMARC.

### DMARC — recommended

| Type  | Host              | Value                                         |
| ----- | ----------------- | --------------------------------------------- |
| `TXT` | `_dmarc.acme.com` | `v=DMARC1; p=none; rua=mailto:dmarc@acme.com` |

Start with `p=none` for monitoring. Confirm each legitimate service passes DKIM or
SPF with alignment to the visible From domain before requesting quarantine or rejection.
Receivers decide how to handle messages. Use a real inbox for `rua` aggregate reports.

### Return-Path records — optional, both or neither

| Type  | Host            | Value                                 | Priority |
| ----- | --------------- | ------------------------------------- | -------- |
| `TXT` | `send.acme.com` | `v=spf1 include:_spf.eusend.dev ~all` | —        |
| `MX`  | `send.acme.com` | `feedback.eusend.dev`                 | `10`     |

Publishing **both** lets eusend switch to a bounce address on `send.acme.com`.
This aligns with `acme.com` under relaxed SPF alignment. Strict alignment (`aspf=s`)
requires an exact match. Aligned DKIM can still satisfy DMARC.

This SPF record is safe precisely because it sits on the `send.` subdomain, which has no
mail of its own and cannot collide with the root domain's SPF.

The bounce domain switches automatically after successful verification.

## The sandbox sender

No DNS access yet? `onboarding@sandbox.eusend.dev` sends without any domain setup — but it
delivers **only to the account emails of the workspace's team members** — anyone else is
refused with `DOMAIN_NOT_VERIFIED` (403). Daily and burst limits apply. It
exists to try the API. It is not a staging environment, and a `sending_access` key pinned
to a `domain_id` cannot use it.

## DMARCbis

[RFC 9989](https://datatracker.ietf.org/doc/rfc9989/) is an IETF Proposed Standard.
With `t=y`, `reject` steps down to `quarantine` and `quarantine` to `none`.
See [DMARC](https://eusend.dev/docs/domains/dmarc) before testing enforcement.
