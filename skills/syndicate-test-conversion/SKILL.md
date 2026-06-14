---
name: syndicate-test-conversion
description: Fire a test conversion against the Syndicate Links sandbox, verify attribution lands correctly, and confirm publisher earnings. Zero side effects — test conversions do not count toward real payouts. Triggers on tracking verification, attribution smoke testing, or affiliate debug.
license: MIT
metadata:
  author: syndicatelinks
  version: '1.0.0'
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

# Syndicate Links — Test Conversion & Verify Attribution

Fire a test conversion against the Syndicate Links API, verify attribution lands on the correct publisher, and confirm the earnings pipeline works end-to-end. Test conversions are sandboxed: they do not affect real payouts and auto-expire after 24 hours.

## When to Use

- After first installing the tracking snippet (verify the full pipeline)
- After onboarding a new publisher (confirm they get credited)
- When debugging missing or misattributed conversions
- Before going live with a new merchant program
- Periodic health checks on existing integrations

## Prerequisites

- `SL_MERCHANT_API_KEY` environment variable set (from merchant dashboard **Settings -> API Keys**)
- A valid `publisher_code` for the publisher being tested (from affiliate dashboard **Settings -> Profile**)
- The merchant program must be live (not in draft)

## Step-by-Step

### 1. Confirm credentials

```bash
# Verify merchant key is set
echo "Merchant key: ${SL_MERCHANT_API_KEY:0:12}..."

# If not set, export it
export SL_MERCHANT_API_KEY="slk_merch_..."
```

### 2. Fire the test conversion

```bash
curl -X POST https://api.syndicatelinks.co/v1/conversions \
  -H "Authorization: Bearer $SL_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "test-001",
    "amount": 99.00,
    "currency": "USD",
    "isTest": true,
    "publisherCode": "<publisher_code>"
  }'
```

Replace `<publisher_code>` with the actual publisher code (e.g. `pub_abc123`).

### 3. Verify the conversion recorded

```bash
curl -s "https://api.syndicatelinks.co/v1/merchant/conversions?isTest=true&limit=1" \
  -H "Authorization: Bearer $SL_MERCHANT_API_KEY" | python3 -m json.tool
```

Expected response:

```json
{
  "conversions": [
    {
      "id": "conv_...",
      "orderId": "test-001",
      "amount": 99.00,
      "currency": "USD",
      "status": "pending",
      "isTest": true,
      "publisherCode": "pub_abc123",
      "attributedAt": "2026-06-13T23:15:00Z"
    }
  ]
}
```

### 4. Verify attribution matches

Confirm the `publisherCode` in the response matches the publisher you intended to credit. If it is null or a different code:

- Check that the `syndicate_aff` cookie was set during the visit
- Check that the `?ref=` parameter was present in the original URL
- For direct-post agent conversions, confirm the merchant has enabled Agent Attribution

### 5. Check the publisher side

Using the publisher's API key:

```bash
export SL_PUBLISHER_KEY="slk_pub_..."

curl -s "https://api.syndicatelinks.co/v1/publisher/conversions?isTest=true" \
  -H "Authorization: Bearer $SL_PUBLISHER_KEY" | python3 -m json.tool
```

The test conversion should appear in the publisher's feed with `isTest: true`.

### 6. Clean up

Test conversions auto-expire after 24 hours. No manual deletion required. There is no separate sandbox URL: the same endpoint handles both test and live traffic, distinguished by the `isTest` flag.

## Expected Output Summary

A successful test produces:

| Check | Expected |
|-------|----------|
| POST response | `201 Created` with conversion object |
| `isTest` | `true` |
| `status` | `pending` |
| `publisherCode` | Matches the target publisher |
| `attributedAt` | Recent ISO-8601 timestamp |
| Publisher-side query | Conversion visible with `isTest: true` |

## Common Pitfalls

1. **Forgetting `isTest: true`.** Without it, the conversion counts as real. It will appear in publisher earnings and may trigger payout logic. Always include `"isTest": true` during development.

2. **Reusing `orderId` across test and live.** `orderId` must be globally unique per conversion. If you use `"test-001"` in a test and then a real order generates the same ID, you get a dedup collision. Use a prefix like `test-` for all test orders.

3. **No separate sandbox URL.** Sandbox and production share `https://api.syndicatelinks.co/v1/conversions`. The `isTest: true` flag is the only separator. There is no `api.sandbox.syndicatelinks.co`.

4. **Merchant program must be live.** Test conversions fire against live programs. If the program is in draft, the API returns `404 Program not found`.

5. **Test conversions don't generate commission calculations.** They verify the pipeline works but do not accumulate toward payout thresholds or trigger commission computation. This is by design.

6. **Currency must match program configuration.** If the merchant program is configured for EUR and you send USD, the conversion is rejected with `422 Currency mismatch`.

## Quick Smoke Test Script

Copy-paste ready test script:

```bash
#!/bin/bash
set -euo pipefail

MERCHANT_KEY="${SL_MERCHANT_API_KEY:?Set SL_MERCHANT_API_KEY}"
PUB_CODE="${1:?Usage: $0 <publisher_code>}"
ORDER_ID="test-$(date +%s)"

echo "Firing test conversion: orderId=$ORDER_ID pub=$PUB_CODE"

RESPONSE=$(curl -s -w "\n%{http_code}" \
  -X POST https://api.syndicatelinks.co/v1/conversions \
  -H "Authorization: Bearer $MERCHANT_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"orderId\":\"$ORDER_ID\",\"amount\":99.00,\"currency\":\"USD\",\"isTest\":true,\"publisherCode\":\"$PUB_CODE\"}")

HTTP_CODE=$(echo "$RESPONSE" | tail -1)
BODY=$(echo "$RESPONSE" | head -n -1)

echo "HTTP $HTTP_CODE"
echo "$BODY" | python3 -m json.tool

if [ "$HTTP_CODE" = "201" ]; then
  echo "PASS: Test conversion fired successfully"
else
  echo "FAIL: Expected 201, got $HTTP_CODE"
  exit 1
fi

# Verify
sleep 2
VERIFY=$(curl -s "https://api.syndicatelinks.co/v1/merchant/conversions?isTest=true&limit=1" \
  -H "Authorization: Bearer $MERCHANT_KEY")

ATTRIBUTED=$(echo "$VERIFY" | python3 -c "
import sys, json
data = json.load(sys.stdin)
conv = data.get('conversions', [{}])[0]
print('OK' if conv.get('publisherCode') == '$PUB_CODE' else 'MISMATCH')
")

if [ "$ATTRIBUTED" = "OK" ]; then
  echo "PASS: Attribution verified for publisher $PUB_CODE"
else
  echo "FAIL: Attribution mismatch — got $ATTRIBUTED"
  exit 1
fi

echo "All checks passed."
```

## Links

- Conversion API reference: https://docs.syndicatelinks.co/api/conversions
- Sandbox guide: https://docs.syndicatelinks.co/testing
- Publisher docs: https://docs.syndicatelinks.co/publishers
