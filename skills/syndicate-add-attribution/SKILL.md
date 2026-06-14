---
name: syndicate-add-attribution
description: Install Syndicate Links tracking and conversion attribution on your website or app. Covers Shopify, generic checkout, SaaS (React/Next), and MCP/agent surfaces. Triggers on affiliate tracking install, attribution wiring, or conversion pixel setup.
license: MIT
metadata:
  author: syndicatelinks
  version: '1.0.0'
  tags: [affiliate, attribution, tracking, syndicate-links, e-commerce, conversion]
  triggers:
    - "add Syndicate Links tracking to my site"
    - "install affiliate tracking"
    - "wire up SL attribution"
    - "add conversion tracking for my affiliate program"
    - "install syndicatelinks"
    - "set up affiliate attribution"
    - "add SL tracking snippet"
---

# Syndicate Links — Add Attribution Tracking

Install the Syndicate Links tracking snippet and conversion fire on your host surface. This skill covers four integration paths: Shopify themes, generic checkout pages, SaaS apps (React/Next), and MCP/agent surfaces.

## When to Use

- Adding affiliate/publisher attribution tracking to a new site or app
- Migrating from a legacy affiliate network to Syndicate Links
- Wiring up conversion tracking after creating a merchant program
- Setting up agent-native attribution for API-first products

## Prerequisites

- A Syndicate Links merchant account (sign up at https://app.syndicatelinks.co)
- A merchant API key from **Settings → API Keys** in the merchant dashboard
- Access to the host surface (theme files, app codebase, or API endpoint)

## Step-by-Step

### 1. Identify the host surface

Ask which platform you're integrating with:
- **Shopify** — theme Liquid files
- **Generic checkout** — any HTML checkout page
- **SaaS (React/Next)** — JavaScript/TypeScript app
- **MCP/Agent surface** — server-side API, no JS required

### 2. Fetch your tracking snippet

```bash
curl -s https://api.syndicatelinks.co/v1/merchant/tracking-snippet \
  -H "Authorization: Bearer $SL_MERCHANT_API_KEY"
```

This returns the `<script>` tag configured for your account.

### 3a. Shopify integration

Create `snippets/sl-tracking.liquid` in your theme:

```html
<script src="https://cdn.syndicatelinks.co/sl.js"></script>
<script>
  window.SL.init({ merchantKey: '{{ shop.metafields.syndicate_links.merchant_key }}' });
</script>
```

Include it in `layout/theme.liquid` before `</head>`:

```liquid
{% render 'sl-tracking' %}
```

Add conversion fire to `sections/main-order.liquid` or the order status page:

```html
<script>
  window.SL.conversion({
    orderId: '{{ order.id }}',
    amount: {{ order.total_price | money_without_currency }},
    currency: '{{ shop.currency }}'
  });
</script>
```

### 3b. Generic checkout integration

Add to `<head>` on every page:

```html
<script src="https://cdn.syndicatelinks.co/sl.js"></script>
```

Fire the conversion on the order confirmation / thank-you page:

```html
<script>
  window.SL.conversion({
    orderId: 'YOUR-ORDER-ID',
    amount: 99.00,
    currency: 'USD'
  });
</script>
```

### 3c. SaaS (React/Next) integration

Install the SDK:

```bash
npm install @syndicatelinks/sdk
```

Wrap your app root with the provider:

```jsx
import { SLProvider } from '@syndicatelinks/sdk';

export default function App({ children }) {
  return (
    <SLProvider merchantKey={process.env.NEXT_PUBLIC_SL_MERCHANT_KEY}>
      {children}
    </SLProvider>
  );
}
```

Fire conversion on success:

```jsx
import { useConversion } from '@syndicatelinks/sdk';

function CheckoutSuccess({ orderId, total }) {
  useConversion({
    orderId,
    amount: total,
    currency: 'USD'
  });
  return <div>Thank you for your order!</div>;
}
```

### 3d. MCP / Agent surface integration

No JavaScript required. POST directly to the conversion API:

```bash
curl -X POST https://api.syndicatelinks.co/v1/conversions \
  -H "Authorization: Bearer $SL_MERCHANT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "ord_12345",
    "amount": 99.00,
    "currency": "USD",
    "publisherCode": "pub_abc"
  }'
```

The `publisherCode` is extracted from the `syndicate_aff` cookie or `?ref=` query parameter that brought the visitor.

### 4. Verify the install

```bash
# Run the verification helper
curl -s "https://api.syndicatelinks.co/v1/merchant/verify-install?domain=yourdomain.com" \
  -H "Authorization: Bearer $SL_MERCHANT_API_KEY"

# Or check recent conversions
curl -s "https://api.syndicatelinks.co/v1/merchant/conversions?limit=5" \
  -H "Authorization: Bearer $SL_MERCHANT_API_KEY"
```

A successful install shows `{"status": "ok", "snippet": "found"}` and at least one test conversion after firing.

## Common Pitfalls

1. **Cookie read must be server-side.** The `syndicate_aff=` cookie must be read server-side for conversion attribution. Client-side-only reads miss server-rendered checkout flows.

2. **Use stable order IDs.** `orderId` must be your system's stable unique ID. Do NOT use session IDs or cart IDs — they change and cause dedup collisions.

3. **HTTPS required.** The tracking script will not fire over HTTP. Your checkout and confirmation pages must be served over HTTPS.

4. **Snippet placement matters.** The tracking script must load before the conversion fire. If your confirmation page renders before the script initializes, wrap the fire call in `window.SL.on('ready', ...)`.

5. **Don't hardcode merchant keys.** Use environment variables or metafield references. Never commit keys to source control.

## Links

- Docs: https://docs.syndicatelinks.co/tracking
- API reference: https://docs.syndicatelinks.co/api/conversions
- llms.txt: https://syndicatelinks.co/llms.txt
- agent.json: https://syndicatelinks.co/.well-known/agent.json
