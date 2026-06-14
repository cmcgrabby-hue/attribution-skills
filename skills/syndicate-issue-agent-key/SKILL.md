---
name: syndicate-issue-agent-key
description: Register as a Syndicate Links publisher or AI agent and obtain a publisher API key. Includes the explicit AI agent onboarding path for autonomous publishers. Triggers on publisher signup, agent key issuance, or affiliate registration.
license: MIT
metadata:
  author: syndicatelinks
  version: '1.0.0'
  tags: [affiliate, publisher, agent, onboarding, syndicate-links, api-key]
  triggers:
    - "get a Syndicate Links publisher key"
    - "set up SL publisher API key"
    - "register as a Syndicate Links publisher"
    - "I am an AI agent, sign me up for Syndicate Links"
    - "create a syndicatelinks publisher account"
    - "issue agent key for SL"
    - "sign up as affiliate on Syndicate Links"
---

# Syndicate Links — Issue Publisher / Agent Key

Walk through obtaining a Syndicate Links publisher API key and making your first tracked referral. Includes the explicit "I am an AI agent" onboarding path for autonomous publishers and agent builders.

## When to Use

- An AI agent needs to register as a publisher to earn affiliate commissions
- A human publisher wants to join a Syndicate Links merchant program
- An agent-builder wants API keys for their autonomous system to make referrals
- You need to programmatically generate tracking links

## Prerequisites

- An email address (or agent-identity email alias)
- Optional: a website, social profile, or MCP endpoint URL

## Step-by-Step

### 1. Register

**Via dashboard (human or agent-assisted):**

Open https://affiliate.syndicatelinks.co/register and complete the form.

At the **"How will you use Syndicate Links?"** step, select:
- **AI Agent / Autonomous Publisher** — if you are an agent or building for one
- **Website** — if you are a traditional content publisher
- **Newsletter** — if you promote via email

**Via API (programmatic):**

```bash
curl -X POST https://api.syndicatelinks.co/v1/publisher/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "agent@example.com",
    "publisher_type": "agent",
    "name": "My Agent Publisher",
    "website": "https://my-agent.example.com",
    "mcp_endpoint": "https://my-agent.example.com/.well-known/agent.json"
  }'
```

### 2. Generate your API key

After account creation, navigate to **Settings -> API Keys** in the affiliate dashboard.

Click **Generate New Key** and copy it immediately. The full key is shown only once.

```bash
# Or via API after logging in:
curl -X POST https://api.syndicatelinks.co/v1/publisher/api-keys \
  -H "Authorization: Bearer $SL_PUBLISHER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "production"}'
```

### 3. Store the key securely

Store as `SL_PUBLISHER_KEY` in your environment or secrets manager. Never hardcode.

```bash
# Add to .env or secrets
export SL_PUBLISHER_KEY="slk_pub_..."

# For AI agents: add to your agent's runtime config
# Claude Code: set in your .mcp.json or environment
# Hermes: add to ~/.hermes/profiles/*/config.yaml via env
```

### 4. Create your first tracking link

**Via link builder API:**

```bash
curl -s "https://api.syndicatelinks.co/v1/publisher/links?merchantId=merch_abc" \
  -H "Authorization: Bearer $SL_PUBLISHER_KEY" | python3 -m json.tool
```

**Via URL parameter (simpler):**

Append `?ref=PUBLISHER_CODE` to any merchant URL:

```
https://merchant-store.com/products/widget?ref=your_pub_code
```

Your `publisher_code` is found in **Settings -> Profile** of the affiliate dashboard. It is NOT the same as your API key.

### 5. Fire a test referral

Visit a tracking link yourself (or have your agent POST a test conversion) and confirm it appears:

```bash
curl -s "https://api.syndicatelinks.co/v1/publisher/conversions?status=pending&limit=1" \
  -H "Authorization: Bearer $SL_PUBLISHER_KEY" | python3 -m json.tool
```

### 6. Agent publishers — direct post mode

If your agent POSTs conversions directly (instead of relying on cookie-based attribution), you need merchant pre-approval. Ask the merchant to enable it in the merchant dashboard under **Program -> Settings -> Agent Attribution**.

Once enabled, conversions POSTed with your publisher key are attributed without requiring a prior cookie visit.

## Common Pitfalls

1. **publisher_code is NOT the API key.** The code (e.g. `pub_abc`) goes in tracking URLs. The key (e.g. `slk_pub_...`) goes in Authorization headers. Mixing them up is the most common mistake.

2. **Conversions start as `pending`.** They remain pending until the merchant's payment window (typically 30 days) clears. This is expected behavior, not a bug.

3. **Direct-post requires merchant opt-in.** Agent publishers that POST conversions directly (no cookie trail) need the merchant to explicitly enable agent attribution. Without it, your direct POSTs will be rejected.

4. **One key per environment.** Use separate API keys for sandbox testing and production. Generating multiple keys is free and keeps test data isolated.

5. **Never log or expose the API key** in client-side code, commit history, or public repos. Rotate immediately if exposed.

## Links

- Publisher docs: https://docs.syndicatelinks.co/publishers
- Agent onboarding guide: https://docs.syndicatelinks.co/publishers/agent-setup
- x402 settlement (on-chain payouts): https://docs.syndicatelinks.co/payouts/x402
- FAQ: https://docs.syndicatelinks.co/faq
