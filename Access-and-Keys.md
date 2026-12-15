# Access & API Keys

> Accounts, built-in and custom roles, sessions, API key creation, grant pattern syntax, CIDR allowlists, limits, and shared links.

## Contents
- **Accounts & roles** — Manage user accounts, built-in vs. custom capability roles, and active browser or CLI sessions.
- **API keys, grants & syntax** — Create scoped API keys with wildcard, glob, regex, and node-pinned model grants, custom prefixes, CIDR rules, and limits.

---

## Accounts & roles

*Manage user accounts, built-in vs. custom capability roles, and active browser or CLI sessions.*

### Accounts, roles & sessions

*Control who can sign into the web UI and which actions they are allowed to take.*

- **Accounts:** Create and manage user accounts, reset passwords, or disable access for teammates or household members without sharing an owner login.
- **Built-in vs. custom roles:** Start with built-in roles (Owner, Operator, or Viewer) or create custom roles tailored to specific teammates by combining granular capabilities.
- **Active sessions:** Inspect signed-in browser and CLI sessions and revoke individual sessions immediately if a device is lost or no longer trusted.

### Role capability reference

*Capabilities you can assign to custom roles or scoped management/MCP API keys.*

| Capability | What it allows |
| --- | --- |
| `system.read` | View node status, hardware telemetry, daemon logs, and linked computers. |
| `models.read` | View configured models, presets, and active status. |
| `models.load` | Load, unload, and test models in the Playground or via management/MCP tools. |
| `models.edit` | Create, modify, or delete model entries, presets, and parameter layers. |
| `installs.read` | View installed engines, services, catalogs, and background tasks. |
| `installs.manage` | Install, update, start, stop, or remove runner engines and services from Catalog. |
| `actions.run` | Run recipe actions and configure panel settings on engines. |
| `files.read` | Browse local model directories and inspect files on disk. |
| `files.manage` | Download Hugging Face weights, upload files, pull from peers, and delete local model files. |
| `mounts.use` | Open and use installed service web apps mounted on the gateway. |
| `shares.create` | Create and revoke temporary read-only share links for recipes and model presets. |
| `keys.manage` | Create, edit, rotate, and revoke your own API keys. |
| `keys.admin` | Manage every account's API keys, rate limits, and spend quotas. |
| `accounts.manage` | Create, update, disable, or delete user accounts and custom roles. |
| `history.read` | Inspect request history timings and token metrics. |
| `settings.manage` | Edit scheduling policy, pricing, node exposure, memory cache, and trigger binary hotswaps. |
| `mesh.manage` | Invite, replace, configure prefixes/encryption, and remove linked computers on the mesh. |

---

## API keys, grants & syntax

*Create scoped API keys with wildcard, glob, regex, and node-pinned model grants, custom prefixes, CIDR rules, and limits.*

### Creating an API key `4 steps`

*Issue a dedicated secret for any AI app, script, or coding assistant.*

1. **Open Access → API keys** — Go to Access and select **Create key**.
2. **Name the key & pick allowed clients / capabilities** — Give it a clear label (like *Cursor laptop* or *Claude Code*). Under **Which kinds of clients**, check **OpenAI-style apps** (`/v1/*`) and/or **Anthropic-style apps** (`/anthropic/v1/*`), or leave both unchecked to allow any inference protocol. If the key also needs **MCP** (`/mcp`) or management API access, turn on **Let it manage llbox itself** and check the capabilities it needs (such as `system.read`, `models.read`, and `models.load`).
3. **Optionally scope models, nodes, or limits** — Grant all models with * or restrict the key to specific model patterns, linked computers, IP/CIDR subnets, expiry dates, or rate/spend caps. Use the live key preview tester to verify access.
4. **Copy the secret once** — llbox hashes API keys immediately after creation and never displays the full secret again. Store it in your app config or password manager.

### Concrete grant syntax reference

*Pattern matching rules for model grants, node pinning, and custom key prefixes.*

| Pattern / Rule | Example | Behavior |
| --- | --- | --- |
| Wildcard all models | `*` | Allows every model on permitted computers. |
| Prefix / glob match | `qwen*`, `*-8b` | Matches model IDs using standard shell-style `*` and `?` globs. |
| Regex match | `re:^qwen3-(8\|14)b$` | Matches using a Go regular expression prefixed with `re:`. |
| Node-pinned glob | `d:qwen*`, `s:*` | Restricts the pattern to a specific computer prefix (such as `d:` or `s:`). |
| Custom key prefix | `acme_`, `lab-` | 2–16 ASCII characters starting with a letter/digit and ending in `_` or `-` (set via **Key prefix** in Access → API keys). Existing `llb_` keys continue to work alongside custom prefixes. |

**Example API key grant & CIDR allowlist structure**
```json
{
  "name": "laptop-coding",
  "grants": {
    "models": ["qwen*", "*-8b", "re:^qwen3-(8|14)b$", "d:qwen*", "s:*"],
    "protocols": ["openai", "anthropic"],
    "mounts": [],
    "nodes": ["desktop", "server"],
    "choose_computer": true,
    "capabilities": ["system.read", "models.read", "models.load"]
  },
  "allow_cidrs": ["192.168.1.0/24", "100.64.0.0/10", "127.0.0.1/32"]
}
```

- **IP/CIDR allowlists:** Pin a key to trusted networks such as `192.168.1.0/24` (LAN), `100.64.0.0/10` (Tailscale/CGNAT), or `127.0.0.1/32` (localhost only).
- **Expiry dates & rate/token/spend limits:** Set an automatic expiration timestamp and enforce requests-per-minute (RPM), concurrency, or daily/monthly token and spend caps per key.
- **Shared links:** Share selected model configs or presets via read-only links without exposing API keys, account logins, or Hugging Face tokens.
