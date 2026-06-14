# Syndicate Links Attribution Skills

AgentSkills pack for installing and verifying Syndicate Links attribution against the shipped API surface.

Install all three skills:

```bash
npx skills add cmcgrabby-hue/attribution-skills
```

## Skills

### `/syndicate-add-attribution`

Wire a merchant checkout, SaaS app, Shopify backend, webhook worker, or agent surface to the real server-side conversion API: `POST https://api.syndicatelinks.co/merchant/conversions`.

### `/syndicate-issue-agent-key`

Register an AI agent or autonomous publisher through the affiliate rail and generate tracking links through `POST /affiliate/links`.

### `/syndicate-test-conversion`

Generate a merchant internal test link and fire a synthetic test conversion through `POST /merchant/test-links/:code/fire-conversion`.

## Requirements

- `curl` and `python3`
- For merchant conversion work: a Syndicate Links merchant key with `conversions:fire` and `conversions:read` scope
- For affiliate or agent publisher work: a Syndicate Links affiliate key

## Quick Start

1. Read the live API docs at https://syndicatelinks.co/docs/api-reference
2. Set `TOKEN` in your shell or agent secret store to the merchant or affiliate key for the skill you are running.
3. Run `/syndicate-add-attribution` for merchant conversion reporting.
4. Run `/syndicate-test-conversion` before using a real tracking link.
5. Run `/syndicate-issue-agent-key` when the actor is an AI agent or autonomous publisher.

## Verified surfaces

These are the surfaces this pack intentionally uses:

- API base: `https://api.syndicatelinks.co`
- Merchant conversion fire: `POST /merchant/conversions`
- Merchant conversion lookup: `GET /merchant/conversions`
- Merchant test link creation: `POST /merchant/test-links`
- Merchant test conversion fire: `POST /merchant/test-links/:code/fire-conversion`
- Affiliate registration: `POST /affiliate/register`
- Affiliate link creation: `POST /affiliate/links`
- Affiliate conversion report: `GET /affiliate/reports/conversions`
- Docs: https://syndicatelinks.co/docs and https://syndicatelinks.co/docs/api-reference

## Removed draft-only surfaces

This pack intentionally omits the earlier brief's draft-only browser SDK, CDN snippet, versioned conversion endpoint, docs-subdomain links, and CLI verification helper. The documented rail is the authenticated API base plus the shipped merchant and affiliate paths listed above.

## License

MIT
