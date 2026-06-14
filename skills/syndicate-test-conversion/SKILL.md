---
name: syndicate-test-conversion
description: Generate a Syndicate Links merchant test link and fire a synthetic test conversion using the shipped merchant test-link API. Avoids draft-only sandbox endpoints and avoids touching real affiliate payouts.
license: MIT
metadata:
  author: syndicatelinks
  version: '1.0.1'
  tags: [affiliate, attribution, testing, conversion, syndicate-links, debugging, sandbox]
  triggers:
    - "fire a test Syndicate Links conversion"
    - "test SL attribution"
    - "verify my Syndicate Links setup is working"
    - "check my affiliate tracking"
    - "debug syndicate links conversion"
    - "run SL smoke test"
    - "test conversion tracking"
---

# Syndicate Links Test Conversion

Use this skill to verify merchant attribution without creating a real payable affiliate event.

The shipped test rail is:

```http
POST https://api.syndicatelinks.co/merchant/test-links
POST https://api.syndicatelinks.co/merchant/test-links/:code/fire-conversion
```

Do not use the production conversion endpoint for smoke tests, do not add `isTest` to production conversion payloads, and do not point at a separate sandbox URL.

## Prerequisites

- `TOKEN` set to a Syndicate Links merchant key
- A product ID owned by the merchant
- Optional: a program ID when the product belongs to a specific program

The test link flow creates or reuses an internal test affiliate and marks generated test events so they stay out of real publisher metrics and payouts.

## 1. Confirm the merchant key is present

```bash
test -n "${TOKEN:-}" || { echo "Set TOKEN to your Syndicate Links merchant key first"; exit 1; }
```

## 2. Generate a merchant test link

```bash
curl -sS -X POST https://api.syndicatelinks.co/merchant/test-links \
  -H "Authorization: Bearer ${MERCHANT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "product_uuid",
    "programId": "program_uuid"
  }' | python3 -m json.tool
```

If the product is products-first and has no program, omit `programId`. The API can mint the internal house program needed for the test-link flow.

Expected response shape:

```json
{
  "trackingLink": {
    "id": "...",
    "code": "abc123xy",
    "clickUrl": "https://api.syndicatelinks.co/click/abc123xy",
    "destinationUrl": "https://merchant.example/product",
    "productId": "...",
    "programId": "...",
    "affiliateId": "..."
  },
  "affiliate": {
    "id": "...",
    "name": "Merchant Name Internal Test",
    "isInternalTest": true
  }
}
```

Copy `trackingLink.code` for the next step.

## 3. Fire the synthetic test conversion

```bash
TRACKING_CODE="abc123xy"
ORDER_ID="test-$(date +%s)"

curl -sS -X POST "https://api.syndicatelinks.co/merchant/test-links/$TRACKING_CODE/fire-conversion" \
  -H "Authorization: Bearer ${MERCHANT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{\"saleAmount\": 99.99, \"orderId\": \"$ORDER_ID\"}" | python3 -m json.tool
```

Expected response contains `event` with:

- `type: "conversion"`
- `orderId` matching the test order
- `saleAmount`
- `commissionAmount`
- `commissionStatus: "approved"`

## 4. Verify the real conversion rail separately

For production conversion reporting, use the real merchant endpoint with a real tracking link:

```bash
curl -sS -X POST https://api.syndicatelinks.co/merchant/conversions \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "trackingCode": "real_tracking_code",
    "orderId": "real_order_id",
    "saleAmount": 99.99,
    "currency": "USD"
  }' | python3 -m json.tool
```

Use this only when you intentionally want to record a real conversion. The test-link endpoint is safer for smoke tests.

## Quick smoke test script

```bash
#!/usr/bin/env bash
set -euo pipefail

PRODUCT_ID="${1:?Usage: $0 <product_uuid> [program_uuid]}"
PROGRAM_ID="${2:-}"
export PRODUCT_ID PROGRAM_ID
BODY=$(python3 - <<'PY'
import json, os
body = {"productId": os.environ["PRODUCT_ID"]}
program_id = os.environ.get("PROGRAM_ID")
if program_id:
    body["programId"] = program_id
print(json.dumps(body))
PY
)

LINK_RESPONSE=$(curl -sS -X POST https://api.syndicatelinks.co/merchant/test-links \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "$BODY")

CODE=$(printf '%s' "$LINK_RESPONSE" | python3 -c 'import json,sys; print(json.load(sys.stdin)["trackingLink"]["code"])')
ORDER_ID="test-$(date +%s)"

curl -sS -X POST "https://api.syndicatelinks.co/merchant/test-links/$CODE/fire-conversion" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{\"saleAmount\":99.99,\"orderId\":\"$ORDER_ID\"}" | python3 -m json.tool
```

## Common pitfalls

1. **Using real conversion fire for smoke tests.** Use `/merchant/test-links/:code/fire-conversion` unless you intentionally want a real conversion.
2. **Missing product ID.** `POST /merchant/test-links` requires a merchant-owned product ID.
3. **Wrong tracking code.** The fire endpoint requires a test tracking link code, not a real affiliate link code.
4. **Expecting test rows in normal reports.** Internal test events are filtered from real metrics by design.
5. **Wrong endpoint prefix.** Use the exact merchant test-link paths shown above with no version prefix.

## Links

- API reference: https://syndicatelinks.co/docs/api-reference
- Getting started: https://syndicatelinks.co/docs/getting-started
