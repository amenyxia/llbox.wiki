# Gateway & API

> Default ports (8471 gateway & 8470 management/MCP), OpenAI / Anthropic / MCP endpoints, copyable curl and Claude Code configs, MCP setup, and troubleshooting.

## Contents
- **OpenAI & Anthropic APIs** — Gateway port 8471 vs. management/MCP port 8470, protocol routes, multipart uploads, curl examples, and Claude Code env vars.
- **MCP & troubleshooting** — Configure stdio or Streamable HTTP MCP for Claude Desktop, Cursor, and Windsurf, and diagnose 401/403/404/503 errors.

---

## OpenAI & Anthropic APIs

*Gateway port 8471 vs. management/MCP port 8470, protocol routes, multipart uploads, curl examples, and Claude Code env vars.*

### Ports & HTTP inference endpoints

*Connect any OpenAI-compatible, Anthropic-compatible, or MCP client with your API key.*

> [!NOTE]
> **Ports at a glance**
> The default **Gateway API port is `8471`** (use this for AI apps, OpenAI/Anthropic SDKs, Claude Code, and mounted service web apps). The default **Web UI, Management API & HTTP MCP port is `8470`**.

| Protocol | Base URL / Paths | Notes |
| --- | --- | --- |
| `OpenAI` | `:8471/v1/*` (e.g. `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/models`, `/v1/audio/transcriptions`, `/v1/images/edits`) | Gateway port `8471`. Send `Authorization: Bearer <key>`. Supports JSON streaming, tool calling, vision, and `multipart/form-data` routes (such as audio transcriptions and image edits). |
| `Anthropic` | `:8471/anthropic/v1/*` (`/anthropic/v1/messages`, `/anthropic/v1/models`) | Gateway port `8471`. Built for Claude Code and Anthropic SDKs using `ANTHROPIC_BASE_URL` and `x-api-key`. |
| `MCP` | `:8470/mcp` (HTTP) or `llbox mcp` (stdio) | Management port `8470`. Streamable HTTP and stdio Model Context Protocol endpoints; offered tools match the API key's management capabilities (enabled under **Let it manage llbox itself**). |

### Copyable client & curl examples

*Test inference endpoints on http://localhost:8471 or configure Claude Code in seconds.*

**OpenAI Chat Completions (curl)**
```bash
curl http://localhost:8471/v1/chat/completions \
  -H "Authorization: Bearer llb_..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3:8b",
    "messages": [{"role": "user", "content": "Summarize how VRAM eviction works."}]
  }'
```

**OpenAI multipart audio transcription (curl)**
```bash
curl http://localhost:8471/v1/audio/transcriptions \
  -H "Authorization: Bearer llb_..." \
  -F file=@audio.wav \
  -F model=whisper-large
```

**Anthropic Messages API (curl)**
```bash
curl http://localhost:8471/anthropic/v1/messages \
  -H "x-api-key: llb_..." \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3:8b",
    "max_tokens": 512,
    "messages": [{"role": "user", "content": "Write a Go table-driven test."}]
  }'
```

**Claude Code environment variables**
```
export ANTHROPIC_BASE_URL="http://localhost:8471/anthropic"
export ANTHROPIC_API_KEY="llb_..."
```

---

## MCP & troubleshooting

*Configure stdio or Streamable HTTP MCP for Claude Desktop, Cursor, and Windsurf, and diagnose 401/403/404/503 errors.*

### MCP for Claude Desktop, Cursor & Windsurf `MCP`

*Give AI editors tools to inspect telemetry, manage models and presets, edit scheduling, and run prompts.*

Create a key using the 1-click **MCP** template in Access → API keys (which pre-selects model access plus management capabilities and displays ready-to-copy Streamable HTTP and stdio JSON snippets immediately after creation). Use `llbox mcp` over stdio for local desktop apps — pass `--url http://<host>:8470` or set the `LLBOX_URL` environment variable when targeting a remote node — or connect Streamable HTTP clients directly to `http://localhost:8470/mcp`. Available MCP tools follow the key's capabilities and include live GPU/RAM telemetry, model load/unload and prompting, `.ini` preset inspection and activation, and scheduling policy dry-run/editing.

**Claude Desktop / Cursor / Windsurf — stdio config (llbox mcp)**
```json
{
  "mcpServers": {
    "llbox": {
      "command": "llbox",
      "args": ["mcp"],
      "env": {
        "LLBOX_API_KEY": "llb_..."
      }
    }
  }
}
```

**Streamable HTTP MCP client config (http://localhost:8470/mcp)**
```json
{
  "mcpServers": {
    "llbox": {
      "type": "http",
      "url": "http://localhost:8470/mcp",
      "headers": {
        "Authorization": "Bearer llb_..."
      }
    }
  }
}
```

### Common troubleshooting

*Quick fixes for the most common gateway HTTP error codes.*

| Status | Likely cause | How to fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing, malformed, expired, or revoked API key, or request outside the key's CIDR allowlist. | Check that you are sending `Authorization: Bearer <key>` (or `x-api-key` for Anthropic), confirm the key is active, and check its CIDR allowlist in Access. |
| `403 Forbidden` | Missing management capability (on `/api/v2/*` or `/mcp`) or mounted app access denied. | Open the key in Access and check its capabilities under **Let it manage llbox itself** or **Apps it can open**. |
| `404 Model not found` | Model ID typo, inactive preset, key lacks model/protocol/computer permission, or offline node. | Verify the model name in Models (or `GET /v1/models`), check protocol checkboxes and model grants (using the live preview tester) in Access, and check node status in Network. |
| `503` / VRAM full | Not enough free VRAM and existing loaded models could not be evicted. | Click the **Loaded** pill in the top bar to unload idle models, or adjust group coexistence and eviction rules in Settings → Scheduling. |
