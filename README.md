# Hermes Resend Skill

A [Hermes Agent](https://hermes-agent.nousresearch.com) skill for [Resend](https://resend.com) — transactional email API, CLI, and MCP server.

Use this skill to send emails, manage contacts, broadcasts, domains, webhooks, and templates from any Hermes agent conversation.

## What's Included

| Path | Description |
|---|---|
| **MCP Server** (`resend-mcp`) | 10 tool groups — emails, contacts, broadcasts, domains, segments, webhooks, templates, API keys, and more. Run via `npx -y resend-mcp` and connect from any MCP client. |
| **CLI** (`resend-cli`) | 53+ commands across 13 resources. Install via npm, curl, or Homebrew. |
| **REST API** | Full set of HTTP endpoints at `https://api.resend.com`. SDKs for Node.js, Python, Go, Ruby, PHP, .NET, and Elixir. |

## Installation

### Hermes Agent

The skill lives in the `email/resend` category. To use it in a conversation:

```bash
# Load the skill manually
# (in Hermes, this happens automatically when the skill name matches your task)

# Or install globally for the current profile
hermes skill install email/resend
```

### Manual (standalone)

The `skills/email/resend/SKILL.md` file in this repo is a self-contained reference. Copy it to your Hermes agent's profile skills directory:

```bash
cp skills/email/resend/SKILL.md ~/.hermes/profiles/<profile>/skills/email/resend/
```

## Quick Start

### 1. Set your API key

```bash
export RESEND_API_KEY=re_xxxxxxxxxxxxx
```

### 2. Send a test email via CLI

```bash
resend emails send \
  --from "Test <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "Hello from Hermes" \
  --text "It works!"
```

### 3. Start the MCP server (for AI agent access)

```bash
npx -y resend-mcp
```

Then connect from Claude Code, Cursor, Codex, Copilot, Gemini CLI, Windsurf, or any MCP client:

```json
{
  "mcpServers": {
    "resend": {
      "command": "npx",
      "args": ["-y", "resend-mcp"],
      "env": {
        "RESEND_API_KEY": "re_xxxxxxxxx"
      }
    }
  }
}
```

### 4. Send via REST API

```bash
curl -s -X POST https://api.resend.com/emails \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "App <noreply@yourdomain.com>",
    "to": ["user@example.com"],
    "subject": "Hello",
    "text": "Sent via Resend API"
  }'
```

## Features

### Emails
- Send with text, HTML, React Email templates, or Resend templates
- Batch send (up to 100 emails)
- CC, BCC, reply-to, attachments, scheduled delivery, tags
- List, get, cancel, and update sent/scheduled emails
- Inbound email handling — read, forward, download attachments

### Contacts
- CRUD operations
- Segment membership management
- Topic subscriptions
- Custom properties
- CSV imports

### Broadcasts
- Create and send marketing campaigns
- Personalization placeholders
- Scheduling and preview text
- Segment targeting

### Domains
- Add, verify, update, delete custom domains
- Configure TLS, tracking, sending/receiving regions

### Webhooks
- Subscribe to email events (sent, delivered, bounced, opened, clicked, failed, etc.)
- Payloads signed with Svix headers

### Templates
- Design-time templates with variables
- Render preview before sending

## Prerequisites

1. A [Resend account](https://resend.com/signup)
2. An [API key](https://resend.com/api-keys) (starts with `re_`)
3. A [verified domain](https://resend.com/domains) (or use the `resend.dev` test domain)

## Pitfalls

- **Test mode**: The `resend.dev` domain only sends to `delivered@resend.dev` and `bounced@resend.dev`. Use your verified domain for real sends.
- **MCP sender**: If `SENDER_EMAIL_ADDRESS` is not set, the MCP server will prompt for a sender on every tool call.
- **API key format**: Must start with `re_` — the CLI validates this.
- **Batch sends**: Require a JSON array; stdin is supported via `-`.
- **Rate limits**: Vary by plan — check [resend.com/pricing](https://resend.com/pricing).

## References

- [Resend CLI Docs](https://resend.com/docs/cli)
- [Resend MCP Server Docs](https://resend.com/docs/mcp-server)
- [Resend MCP Server (GitHub)](https://github.com/resend/resend-mcp)
- [Resend CLI (GitHub)](https://github.com/resend/resend-cli)
- [Resend API Reference](https://resend.com/docs/api-reference)
- [Resend Changelog](https://resend.com/changelog)
- [Hermes Agent Docs](https://hermes-agent.nousresearch.com/docs)

## License

MIT
