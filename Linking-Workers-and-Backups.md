# Linking, Workers & Backups

> Deep guide to multi-computer meshes, untrusted worker nodes, automatic backups, reverse links, relaying, encryption, routing prefixes, and sharing.

## Linking your computers

Nodes owned by one person can be linked so they share accounts, API keys, limits, share links, and the catalog list, and so any node's gateway serves models running on another (preferring one where the model is already loaded). Every node-to-node request is signed with the node's Ed25519 key; use HTTPS or a private network (LAN, VPN) for privacy.

1. Tell each computer the addresses the others reach it on, with **Network → This computer → Edit addresses**, `llbox init`, or `llbox addresses set 192.168.1.20 my-vpn-name`. Put the address that works at home first, then any VPN or public address for when it's away (`mesh: {addresses: [http://192.168.1.20:8470, http://10.8.0.3:8470]}` in `config.yaml`). A bare IP or name gets llbox's port. Changes apply at once without a restart.
2. On the first node: **Network → Link a computer** (or `llbox link invite`) makes one line to paste on the new machine (valid 15 minutes, single-use):
   ```sh
   llbox join <code>
   ```
3. On the new machine, paste the line. `llbox join` writes the settings from the code (name, link port, web page, addresses), installs llbox as a background service, starts it, and links. Add `--foreground` to run in that window, `--yes` to skip prompts, or `--data-dir DIR` to keep data elsewhere. For a computer that is already running, **Network → Link a computer → Join** (or `llbox link join <code>`) does only the linking.

Each computer remembers which address works for each peer and switches to the next if it stops answering. Every 5 minutes it quietly tries earlier addresses again so a laptop returns to its LAN address at home. Only an address answering with the peer's own signature is accepted.

### What's shared between linked computers

- **Shared:** accounts, API keys & limits, pricing (`Settings → Pricing`), share links, catalog list, your custom recipes & shared `.ini` presets library (up to 256 KB each, 500 recipes / 500 `.ini` files), UI preferences & last-open page, and aggregated usage counts / hourly request summaries.
- **Local to each computer:** raw request history, installed engines, model weights, downloaded files, and logs.

---

## Workers

A **worker** is a machine you don't fully trust, such as a rented VPS or GPU box. It runs recipes and models for you without getting access to your accounts, keys, or settings.

Add one from **Network → Link a computer → A worker** (or `llbox link invite --worker [--name N] [--address A]`):

```sh
llbox join <code>
```

- A worker learns only the list of your computers (names, public keys, addresses). No accounts, keys, limits, shares, or settings are copied to it.
- It runs only the link port: no web interface, no management API, no MCP, no model gateway (`llbox ui on` is refused on it).
- Your computers ignore everything a worker sends except liveness, its name, and its addresses, and refuse its API/gateway calls. A model or app served by your own computers is never routed to a worker; workers only handle models none of your own computers has.
- You manage it from any of your computers (**Network**, or `/api/v2/nodes/<worker>/...`). Clients use its models through your computers, which check keys, enforce limits, and count usage.
- Removing a worker (`llbox link remove`) revokes it; it forgets the member list and becomes an ordinary unlinked node again.

---

## Backups & replacing a computer

Every computer keeps a small backup of its own configuration and every other linked computer keeps a copy. Backups include model settings, layers, profiles, installed engine recipes/choices, panel layouts, scheduling rules/groups, and non-secret config. They **never** include passwords, tokens, API keys, accounts, weights, files, logs, or history.

- Each card on **Network** shows the last backup time and size, with **Download backup** (gzipped JSON).
- When a computer dies, open its offline card and choose **Replace this computer** (or `llbox link replace <computer>`), then run `llbox join <code>` on the replacement machine.
- The replacement takes over the old computer's name, prefix, and role, restores its settings, and re-installs engines from saved recipes as tasks in **Activity**. Models download on first use. Use `--without-restore` to take over only the name and prefix.

---

## Reverse links, relaying & encryption

- **Pinned addresses:** If a peer's own addresses don't work from one specific machine, override them locally via **Network → card → Advanced → Reach it at…** or `llbox link pin <computer> <addr>` (`--clear` to revert).
- **Reverse links (one-way reachability):** If a laptop behind NAT can reach your server, it keeps one connection open so the server can sync, manage, and route models back through it. Workers without open ports work the same way.
- **Relaying:** Two computers that can't reach each other directly automatically relay signed requests through a shared linked computer (up to 2 hops; workers never relay).
- **Encryption:** Links across the public internet are automatically encrypted using self-signed certificates verified against each peer's Ed25519 key. On LAN/VPN, links stay plain by default. Override per-peer via **Advanced → Encryption** (`auto` / `always` / `off`) or `llbox link encryption <computer> auto|always|off`. Run `llbox doctor` to audit exposure.
- **Public address:** Set **Network → Public address** (replicated cluster-wide, or `network.public_url` per node) for share links (`/s/<token>`).

---

## Routing prefixes, model patterns & cost routing

Every linked computer has a short **prefix** (e.g. `d` for desktop, `m` for Mac), configurable via **Network** or `llbox link prefix <computer> <prefix>`:

- `d:qwen3:8b` pins the request to computer `d` (no fallback).
- `qwen3:8b` routes automatically (already loaded → least busy → your computers before workers).
- With costs enabled (`Settings → Features` + `llbox cost <computer> 0.50/h` or `--watts 450 --kwh 0.30`):
  - `qwen3:8b:cheap` routes to the lowest-cost computer for that model.
  - `qwen3:8b:fast` routes to the highest measured throughput weighed by current load.

API key **model patterns**:

| Pattern | Means |
| --- | --- |
| `*` | every model |
| `qwen*` | glob: every model starting with `qwen` |
| `re:^qwen3-(8\|14)b$` | anchored regular expression |
| `d:qwen*` | glob restricted to computer prefix `d` |
| *(none)* | no models |

---

## Sharing & catalogs

- **Share code:** **Engines** or **Models → Share** produces a pasteable code or YAML bundle with secrets and local paths stripped. **Catalog → Import** accepts a code, YAML, HTTPS URL, or share link, always showing a mandatory trust review before installing.
- **Share links:** `https://<node>/s/<token>` — temporary (default 24h), revocable, optionally download-limited.
- **Catalogs:** An `index.yaml` URL listing recipes with optional `sha256` pins. This repository's [`catalog/`](https://github.com/amenyxia/llbox/tree/main/catalog) is the default catalog (`LLBOX_CATALOG_URL=… scripts/build.sh` overrides it at build time).
