# VeriBulk MCP server

[![VeriBulk MCP connector](https://glama.ai/mcp/connectors/com.veribulk/email-verification/badges/score.svg)](https://glama.ai/mcp/connectors/com.veribulk/email-verification)
[![mcptry](https://mcptry.com/badge/com.veribulk/email-verification)](https://mcptry.com/servers/com.veribulk/email-verification)

Verify email addresses and whole lists from Claude, Cursor, VS Code, OpenCode, Codex or any other MCP client. [VeriBulk](https://veribulk.com) checks syntax, DNS and MX, the SMTP mailbox, catch-all domains, disposable and role addresses, and returns a status, a reason, a 0 to 100 score and a `safe_to_send` flag.

- **Remote endpoint (Streamable HTTP):** `https://veribulk.com/mcp`
- **Official MCP Registry:** `com.veribulk/email-verification`
- **Docs:** https://veribulk.com/mcp/
- **Auth:** optional `Authorization: Bearer <VeriBulk API key>`. Without a key the agent can create an account for you (see below).

## Tools

| Tool | What it does | Key needed |
| --- | --- | --- |
| `create_account` | Emails a 6-digit code to the owner's address (new account or new key for an existing one) | No |
| `confirm_account` | Exchanges the code for an API key; new accounts get 200 free credits | No |
| `verify_email` | Verifies one address (1 credit, unknown results are free) | Yes |
| `verify_email_list` | Starts a bulk job, up to 100,000 addresses per call | Yes |
| `get_list_job` | Progress and counts of a bulk job | Yes |
| `get_list_results` | Paged rows, filter `all`, `safe`, `valid`, `catch_all`, `invalid`, `unknown` | Yes |
| `get_account` | Account email and credit balance | Yes |
| `list_credit_packs` | One-time credit packs and prices | No |
| `buy_credits` | Stripe payment link (card or USDC) for a person to pay | Yes |

## Connect

### Remote (recommended)

Claude Code:

```bash
claude mcp add --transport http veribulk https://veribulk.com/mcp \
  --header "Authorization: Bearer $VERIBULK_API_KEY"
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "veribulk": {
      "url": "https://veribulk.com/mcp",
      "headers": { "Authorization": "Bearer vb_live_your_key" }
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "veribulk": { "type": "http", "url": "https://veribulk.com/mcp",
                  "headers": { "Authorization": "Bearer ${input:veribulk-key}" } }
  },
  "inputs": [{ "id": "veribulk-key", "type": "promptString", "description": "VeriBulk API key", "password": true }]
}
```

Claude (claude.ai, Desktop): Settings, Connectors, Add custom connector, URL `https://veribulk.com/mcp`.

More clients (OpenCode, Codex, Windsurf): https://veribulk.com/mcp/

### Local stdio (for clients without remote MCP support)

This repository contains a small stdio bridge to the hosted server (built on [mcp-remote](https://github.com/geelen/mcp-remote)):

```json
{
  "mcpServers": {
    "veribulk": {
      "command": "npx",
      "args": ["-y", "github:blureshot/veribulk-mcp"],
      "env": { "VERIBULK_API_KEY": "vb_live_your_key" }
    }
  }
}
```

`VERIBULK_API_KEY` is optional. All verification runs on VeriBulk servers; the bridge only relays MCP messages.

## No account yet?

Connect without a key and ask the agent to verify a list. It calls `create_account` with your email, asks you for the 6-digit code from the email, calls `confirm_account` and receives an API key with 200 free credits. Save the key in your client config for next time. The same flow is available over HTTP: `POST /v1/signup` and `POST /v1/signup/confirm` ([API docs](https://veribulk.com/api-docs/#agent-signup)).

## Pricing

1 credit verifies 1 address. One-time packs from $5 per 20,000 checks, no subscription, credits never expire, unknown results are refunded. Current prices: https://veribulk.com/pricing/ or the `list_credit_packs` tool.

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/connectors/com.veribulk/email-verification) shows the tools and their quality score, and you can test the server online with the [MCP Inspector](https://glama.ai/mcp/inspector).

## Related

- REST API and OpenAPI spec: https://veribulk.com/api-docs/
- Node.js SDK: https://github.com/blureshot/veribulk-node
- Python SDK: https://github.com/blureshot/veribulk-python

## License

MIT
