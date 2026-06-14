# Syndicate Links — Attribution Skills

Official skill pack for [Syndicate Links](https://syndicatelinks.co) attribution tracking.

Install all three skills at once:

```bash
npx skills add cmcgrabby-hue/attribution-skills
```

## Skills

### `/syndicate-add-attribution`

Install the Syndicate Links tracking snippet and conversion fire on your website or app. Supports Shopify, generic checkout, SaaS (React/Next), and MCP/agent surfaces.

### `/syndicate-issue-agent-key`

Register as a Syndicate Links publisher or AI agent and obtain a publisher API key. Includes the explicit AI agent onboarding path for autonomous publishers.

### `/syndicate-test-conversion`

Fire a test conversion against the sandbox, verify attribution lands correctly, and confirm the earnings pipeline works. Zero side effects — test conversions don't count toward real payouts.

## Requirements

- A Syndicate Links merchant account ([sign up](https://app.syndicatelinks.co))
- `curl` and `python3` available on your system (no npm dependencies)

## Quick Start

1. Create a merchant account at https://app.syndicatelinks.co
2. Get your API key from **Settings → API Keys**
3. Run `/syndicate-add-attribution` to install tracking
4. Run `/syndicate-test-conversion` to verify everything works
5. (Optional) Run `/syndicate-issue-agent-key` to register AI agents as publishers

## Links

- Syndicate Links: https://syndicatelinks.co
- Documentation: https://docs.syndicatelinks.co
- Agent readiness: https://syndicatelinks.co/llms.txt
- Agent manifest: https://syndicatelinks.co/.well-known/agent.json
- x402 settlement: https://docs.syndicatelinks.co/payouts/x402

## License

MIT
