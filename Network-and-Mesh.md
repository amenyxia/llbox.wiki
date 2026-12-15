# Network & Mesh

> Linking multiple computers, own computer vs. worker isolation, encrypted config backups, machine replacement, and 0-downtime hotswap.

## Contents
- **Linking computers & workers** — Connect desktops, laptops, and dedicated GPU workers into a unified mesh with short node prefixes.
- **Backups & 0-downtime hotswap** — Automatic encrypted peer backups, replacing failed hardware via CLI, and zero-downtime binary upgrades.

---

## Linking computers & workers

*Connect desktops, laptops, and dedicated GPU workers into a unified mesh with short node prefixes.*

### Linking multiple computers step-by-step `4 steps`

*Combine desktops, laptops, and GPU servers into one unified gateway.*

1. **Generate an invite** — Open Network → Link a computer or run `llbox link invite` in a terminal on an existing node.
2. **Run the join command on the second computer** — Paste and run `llbox join <code>` on the new machine. Peers connect automatically over LAN, VPN, or encrypted NAT relay.
3. **Pick its short prefix** — Assign a memorable short prefix such as `d:` (desktop), `s:` (server), or `m:` (Mac) so you can target that machine explicitly in model strings like `d:qwen3:8b`.
4. **Verify it appears online** — Run `llbox status` over SSH or confirm the peer shows Online in Network and the top-bar computer switcher.

### Own computer vs. Worker

*Choose the right trust level when linking another machine.*

| Term | Meaning |
| --- | --- |
| **Own computer (full peer)** | Your personal machines. Syncs accounts, API keys, presets, UI preferences, and encrypted config backups so every machine shares your setup. |
| **Worker (isolated compute)** | Borrowed or dedicated GPU boxes. Only runs the engines and models you send to it — never receives your accounts, API keys, Hugging Face tokens, or config backups. |
| **What syncs across own computers** | Accounts, roles, API key hashes/grants, shared .ini presets, scheduling policies, and encrypted configuration snapshots. |
| **What always stays local & private** | Downloaded model weight files, local directory paths, Hugging Face tokens, and runtime GPU state stay on each individual machine. |

---

## Backups & 0-downtime hotswap

*Automatic encrypted peer backups, replacing failed hardware via CLI, and zero-downtime binary upgrades.*

### Automatic config backups & replacing a machine

*Recover your setup if hardware fails without rebuilding configs from scratch.*

- **Encrypted peer snapshots:** Own computers automatically exchange encrypted configuration backups (model definitions, presets, recipes, and scheduling rules — never weights or raw secrets).
- **Replacing a dead computer:** Install llbox on the replacement hardware and run `llbox link replace <computer>` to restore that node's identity, short prefix, and configuration snapshot onto the new machine (add `--without-restore` to take over only the name and prefix).

### 0-downtime hotswap `Zero downtime`

*Upgrade the llbox binary while keeping loaded models alive.*

When llbox runs under a service manager (such as `systemd` or `launchd`), place the upgraded `llbox` binary on disk and either click **Hotswap / Restart** under Settings → System or call `POST /api/v2/system/hotswap`. llbox saves running engine state and restarts cleanly while keeping loaded model runners alive in GPU memory so they are re-adopted instead of reloaded from scratch.

**Trigger a 0-downtime binary hotswap (management port 8470)**
```
# First replace the llbox binary on disk (when supervised by systemd/launchd), then run:
curl -X POST http://localhost:8470/api/v2/system/hotswap \
  -H "Authorization: Bearer llb_..."
```
