---
name: resend
description: "Resend.com: transactional email via CLI, MCP server, REST API, and SDKs. Send emails, manage contacts, broadcasts, domains, webhooks, and templates."
version: 1.0.0
author: frodo
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Email, MCP, CLI, API, Transactional, Marketing, Automation]
    homepage: https://resend.com
prerequisites:
  commands: [npx]
  env: [RESEND_API_KEY]
---

# Resend — Email API, CLI & MCP

Resend provides three paths to automate email: an **MCP server** (AI agent-friendly), a **CLI** (terminal/CI-friendly), and a **REST API** (code-friendly). All three use the same API key and cover the full platform surface.

## Prerequisites

1. **Resend account** → [sign up](https://resend.com/signup)
2. **API key** → create at [resend.com/api-keys](https://resend.com/api-keys) (prefix: `re_`)
3. **Verified domain** → add at [resend.com/domains](https://resend.com/domains)

Set the API key via env var:

```bash
export RESEND_API_KEY=re_xxxxxxxxxxxxx
```

Or pass it per-command via `--key` flag (CLI) or the env var directly (MCP).

---

## MCP Server (AI Agent Integration)

The official MCP server exposes 10 tool groups covering the full Resend API: emails, contacts, broadcasts, domains, segments, topics, contact properties, API keys, webhooks, contact imports.

### Stdio Transport (default — use with local MCP clients)

```bash
npx -y resend-mcp
```

Requires `RESEND_API_KEY` env var. Optionally set defaults via `SENDER_EMAIL_ADDRESS` and `REPLY_TO_EMAIL_ADDRESSES`.

### Client-specific setup

**Claude Code:**
```bash
claude mcp add resend -e RESEND_API_KEY=re_xxxxxxxxx -- npx -y resend-mcp
```

**Cursor / Claude Desktop / Copilot (VS Code) / Gemini CLI / Windsurf:**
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

**Codex:**
```bash
codex mcp add resend --env RESEND_API_KEY=re_xxxxxxxxx -- npx -y resend-mcp
```

**OpenCode** (add to `opencode.json`):
```json
{
  "mcp": {
    "resend": {
      "type": "local",
      "command": ["npx", "-y", "resend-mcp"],
      "enabled": true,
      "environment": {
        "RESEND_API_KEY": "re_xxxxxxxxx"
      }
    }
  }
}
```

### HTTP Transport (remote/web integrations)

Start the server:
```bash
npx -y resend-mcp --http --port 3000
```

Listens on `http://127.0.0.1:3000/mcp` (Streamable HTTP). Clients authenticate via Bearer token in `Authorization` header.

**Claude Code HTTP setup:**
```bash
claude mcp add resend --transport http http://127.0.0.1:3000/mcp --header "Authorization: Bearer re_xxxxxxxxx"
```

### MCP Options

| Flag / Env Var | Description |
|---|---|
| `--key <key>` | API key (stdio only) |
| `--sender <email>` | Default sender (verified domain) |
| `--reply-to <email>` | Default reply-to (multiple allowed) |
| `--http` | Use HTTP transport |
| `--port <port>` | HTTP port (default: 3000) |
| `RESEND_API_KEY` | Required for stdio |
| `SENDER_EMAIL_ADDRESS` | Optional default sender |
| `REPLY_TO_EMAIL_ADDRESSES` | Comma-separated reply-to addresses |
| `MCP_PORT` | HTTP port when using `--http` |

If no sender is provided, the server will ask for one on each tool call.

---

## CLI (resend-cli)

Installation:

```bash
npm install -g resend-cli            # Node.js
curl -fsSL https://resend.com/install.sh | bash   # Linux/macOS
brew install resend/cli/resend       # Homebrew
```

53+ commands across 13 resources. Authentication priority: `--api-key` flag > `RESEND_API_KEY` env var > `resend login` saved credentials.

### Profile Management

```bash
resend login                         # Interactive prompt
resend login --key re_xxx            # Non-interactive (CI)
resend logout
resend auth list                     # List profiles
resend auth switch [name]            # Switch active profile
resend auth rename old new
resend auth remove [name]
resend whoami                        # Current auth status
resend doctor                        # Diagnostics (CLI version, API key, domains, AI agent detection)
```

### Send Email

```bash
resend emails send \
  --from "Acme <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "Hello World" \
  --text "It works!"
```

Key flags: `--from`, `--to`, `--subject`, `--text`/`--html`/`--html-file`, `--cc`, `--bcc`, `--reply-to`, `--scheduled-at`, `--attachment` (multiple), `--headers`, `--tags`, `--template`, `--var`, `--react-email <path>` (React Email `.tsx`), `--idempotency-key`.

### Batch Send (up to 100 emails)

```bash
resend emails batch --file ./emails.json
```

Uses `-` for stdin. Flags: `--batch-validation` (`strict`/`permissive`), `--react-email`, `--idempotency-key`.

### List / Get / Cancel / Update

```bash
resend emails list
resend emails get <id>
resend emails cancel <id>
resend emails update <id>            # Update send time
```

### Inbound Email

```bash
resend emails receiving list
resend emails receiving get <id>
resend emails receiving listen       # Poll for new inbound
resend emails receiving forward <id>
resend emails receiving attachments <id>
resend emails receiving attachment <id> <attachment-id>  # Download
```

### Domains

```bash
resend domains create --name example.com --region us-east-1
resend domains list
resend domains get <id>
resend domains verify <id>
resend domains update <id>           # TLS, tracking, receiving
resend domains delete <id>
```

### API Keys

```bash
resend api-keys create --name "Production" --permission full_access
resend api-keys list
resend api-keys delete <id>
```

### Broadcasts

```bash
resend broadcasts create --from "..." --subject "Update" --segment-id seg_xxxxx --html-file ./broadcast.html --send
resend broadcasts list | get | send <id> | update <id> | delete <id>
resend broadcasts open <id>           # Open in dashboard
```

### Contacts

```bash
resend contacts create --email user@example.com --first-name "Name" --last-name "Name"
resend contacts list
resend contacts get <id>
resend contacts update <id>
resend contacts delete <id>
resend contacts segments <id>         # List segment memberships
resend contacts add-segment <id>
resend contacts remove-segment <id> <segment-id>
```

### Webhooks

```bash
resend webhooks list | create | get | update | delete
resend webhooks listen <id>           # Listen for webhook events
```

Subscribable events: `email.sent`, `email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`, `email.opened`, `email.clicked`, `email.failed`, `email.scheduled`, `email.suppressed`, `email.received`, `contact.created`, `contact.updated`, `contact.deleted`, `domain.created`, `domain.updated`, `domain.deleted`. Use `all` for everything.

### Templates

```bash
resend templates list | create | get | update | delete
resend templates render <id>          # Preview rendered template
```

### Audiences / Segments

```bash
resend audiences list | create | get | update | delete
resend segments list | create | get | update | delete
resend broadcasts send --segment-id seg_xxxxx  # Send to segment
```

---

## REST API

Base URL: `https://api.resend.com`

All endpoints documented at [resend.com/docs/api-reference](https://resend.com/docs/api-reference).

Basic send via curl:

```bash
curl -s -X POST https://api.resend.com/emails \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "Acme <onboarding@resend.dev>",
    "to": ["delivered@resend.dev"],
    "subject": "Hello World",
    "text": "It works!"
  }'
```

Response: `{ "id": "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794" }`

### Key API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/emails` | POST | Send email |
| `/emails` | GET | List sent emails |
| `/emails/{id}` | GET | Get email by ID |
| `/emails/{id}` | PATCH | Update scheduled email |
| `/emails/{id}` | POST | Cancel scheduled |
| `/emails/batch` | POST | Batch send (up to 100) |
| `/domains` | GET/POST | List / create domains |
| `/domains/{id}` | GET/PATCH/DELETE | Get / update / delete domain |
| `/domains/{id}/verify` | POST | Trigger DNS verification |
| `/contacts` | GET/POST | List / create contacts |
| `/contacts/{id}` | GET/PATCH/DELETE | Manage contact |
| `/broadcasts` | GET/POST | List / create broadcasts |
| `/broadcasts/{id}` | GET/PATCH/DELETE/POST | Manage / send broadcast |
| `/api-keys` | GET/POST | List / create API keys |
| `/api-keys/{id}` | DELETE | Delete API key |
| `/webhooks` | GET/POST | List / create webhooks |
| `/webhooks/{id}` | GET/PATCH/DELETE | Manage webhook |
| `/templates` | GET/POST | List / create templates |
| `/templates/{id}` | GET/PATCH/DELETE | Manage template |
| `/templates/{id}/render` | POST | Render template preview |
| `/audiences` | GET/POST | List / create audiences |
| `/audiences/{id}` | GET/PATCH/DELETE | Manage audience |
| `/segments` | GET/POST | List / create segments |
| `/segments/{id}` | GET/PATCH/DELETE | Manage segment |

---

## SDKs

| Language | Package | Install |
|---|---|---|
| Node.js / TypeScript | `resend` | `npm install resend` |
| Python | `resend` | `pip install resend` |
| Ruby | `resend` | `gem install resend` |
| Go | `resend-go` | `go get github.com/resend/resend-go` |
| PHP | `resend/resend-php` | `composer require resend/resend-php` |
| .NET | `Resend` | `dotnet add package Resend` |
| Elixir | `resend` | `mix add resend` |

---

## Webhook Events

Resend sends real-time event notifications to configured webhook endpoints. Payloads are signed with Svix webhook headers for verification.

Events: `email.sent`, `email.delivered`, `email.delivery_delayed`, `email.bounced`, `email.complained`, `email.opened`, `email.clicked`, `email.failed`, `email.scheduled`, `email.suppressed`, `email.received`, `contact.created`, `contact.updated`, `contact.deleted`, `domain.created`, `domain.updated`, `domain.deleted`.

---

## Common Workflows

### 1. Send a transactional email (CLI)

```bash
export RESEND_API_KEY=re_xxx
resend emails send \
  --from "App <noreply@yourdomain.com>" \
  --to user@example.com \
  --subject "Welcome!" \
  --html-file ./welcome.html
```

### 2. Send a batch of personalized emails (CLI with stdin)

```bash
cat << 'EOF' | resend emails batch --file -
[
  {"from": "App <noreply@yourdomain.com>", "to": ["alice@example.com"], "subject": "Hi Alice", "text": "Welcome Alice!"},
  {"from": "App <noreply@yourdomain.com>", "to": ["bob@example.com"], "subject": "Hi Bob", "text": "Welcome Bob!"}
]
EOF
```

### 3. Send via REST API (curl)

```bash
curl -s -X POST https://api.resend.com/emails \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "App <noreply@yourdomain.com>",
    "to": ["user@example.com"],
    "subject": "Hello",
    "text": "Sent via API"
  }'
```

### 4. MCP with Hermes (HTTP transport for agentic access)

```bash
# Terminal 1: start MCP server
npx -y resend-mcp --http --port 3000

# Terminal 2: send email via MCP tools
# (MCP client connects to http://127.0.0.1:3000/mcp with Bearer token)
```

---

## Pitfalls

- **MCP server needs an explicit sender** if `SENDER_EMAIL_ADDRESS` env var is not set — it will prompt on every tool call.
- **Test mode** (`resend.dev` domain) only sends to `delivered@resend.dev` and `bounced@resend.dev` — use your verified domain for real sends.
- **Batch send** requires a JSON array — the CLI stdin flag `-` is explicitly supported.
- **API key prefix** must be `re_` — the CLI validates this.
- **Rate limits** apply per plan — check [resend.com/pricing](https://resend.com/pricing) for limits.
- **Webhook payloads** are signed with Svix — verify signatures in your webhook handler.

## Verification

```bash
# Verify CLI is installed
resend --version

# Verify API key works
resend whoami

# Verify environment
resend doctor

# Send a test email
resend emails send \
  --from "Test <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "Test from Resend CLI" \
  --text "If you see this, everything works."
```

## References

- [Resend CLI docs](https://resend.com/docs/cli)
- [MCP Server docs](https://resend.com/docs/mcp-server)
- [MCP Server GitHub](https://github.com/resend/resend-mcp)
- [CLI GitHub](https://github.com/resend/resend-cli)
- [API Reference](https://resend.com/docs/api-reference)
- [Changelog](https://resend.com/changelog)
