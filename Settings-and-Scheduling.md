# Settings & Scheduling

> Beginner's guide to the Visual Scheduling Editor, scheduling YAML syntax, memory caching, Simple vs. Advanced features, pricing, and appearance.

## Contents
- **Visual Scheduling Editor** — Configure VRAM eviction, Named Groups, the Coexistence Matrix, idle timeouts, model priority, and underlying scheduling YAML.
- **Features, memory cache & appearance** — Measured model memory caching, Simple vs. Advanced feature toggles, electricity pricing for :cheap routing, themes, and Web UI binding.

---

## Visual Scheduling Editor

*Configure VRAM eviction, Named Groups, the Coexistence Matrix, idle timeouts, model priority, and underlying scheduling YAML.*

### Visual Scheduling Editor (Beginner's Guide) `Visual editor`

*Control which models share GPU memory and which ones step aside automatically.*

- **Why VRAM eviction matters:** GPUs have limited VRAM. When a request asks for a model that isn't loaded yet, the scheduler checks available VRAM (respecting your OS/desktop reserve headroom), decides what can stay loaded alongside it, and evicts lower-priority or least-recently-used models first.
- **Named Groups (Board view):** Under **Settings → Scheduling → Visual → Board**, group related models together — for example, `chat`, `embeddings`, and `image-gen` — and assign a mode (`swap`, `exclusive`, `persistent`, or `shared`) instead of configuring every model individually.
- **Coexistence Matrix (Matrix view):** Switch to **Matrix** to see pairwise compatibility between every loaded model or service (cells show `OK`, `Swap`, `Evict`, or `Pin`). Click any cell to inspect why two targets conflict, swap them, pin a running target, or add an explicit eviction rule.
- **Rules, Reserve & Priority:** Set idle timeouts (unload after N minutes of inactivity via free or stop), set per-model/pattern priority numbers so important or frequently reused models resist eviction, add conditional eviction rules, or cap max_loaded. Every change syncs live with the underlying YAML policy.

### Scheduling YAML syntax

*The visual editor reads and writes this exact YAML format — copy or edit it directly under Settings → Scheduling → YAML.*

**Realistic scheduling policy YAML (groups, coexistence modes, priority, reserve & rules)**
```yaml
# Named groups & coexistence behavior (swap | exclusive | persistent | shared)
groups:
  chat:
    mode: swap          # only one chat model loaded at a time
    members: ["qwen*", "llama*"]
  embeddings:
    mode: shared        # coexists in VRAM alongside chat models
    members: ["nomic-embed*"]
  image-gen:
    mode: exclusive     # evicts other groups when loaded
    members: ["comfyui", "flux*"]

# Higher priority models resist eviction when VRAM is tight
priority:
  "nomic-embed*": 10

# Always reserve VRAM/RAM headroom for the OS and desktop
reserve:
  gpu0: 1GiB
  ram: 4GiB

# Idle timeouts, conditional evictions & max loaded limits
rules:
  - idle:
      group: chat
      after: 30m
      via: free
  - when: '${{ "image-gen" in loading.groups }}'
    evict:
      group: chat
      via: stop
  - max_loaded: 3
```

> [!TIP]
> **Dry-run before applying**
> Use **Try it first** in Settings → Scheduling to simulate loading any model and inspect which models would stay loaded or be evicted without touching GPU memory.

---

## Features, memory cache & appearance

*Measured model memory caching, Simple vs. Advanced feature toggles, electricity pricing for :cheap routing, themes, and Web UI binding.*

### Model memory caching

*Real measured VRAM + RAM footprints instead of guesswork.*

Rather than guessing memory usage from file size alone, llbox measures the actual VRAM and system RAM a model consumes once loaded (including KV cache and context settings) and caches that footprint for future scheduling plans. You can toggle **Cache measured model memory** on or off — or click **Clear** to reset stored measurements — under Settings → System.

### Your features, Pricing & Appearance

*Tailor UI complexity, cost-aware routing, theme, and Web UI exposure per account or node.*

- **Your features (Simple vs. Advanced):** Start in *Just the basics* or toggle individual capabilities per account under **Settings → Your features**: `ops`, `raw_flags`, `costs`, `limits`, `macros`, `linking`, `workers`, and `customize`. Turning on `ops` reveals operations tools such as scheduling dry-run plans, shared links, key prefixes, and advanced key permissions; `raw_flags` unlocks raw engine flags, `.ini` presets/layers, and recipe forking. Hiding UI panels never disables the underlying APIs.
- **Hourly & electricity pricing (:cheap routing):** Configure an hourly machine rate or power draw (watts × kWh) per computer to estimate cost per million tokens and unlock automatic :cheap model routing across linked nodes.
- **Appearance (Light / Dark / Match my device & accent color):** Switch between Light, Dark, and Match my device themes and pick an accent color under Settings → Appearance.
- **Web UI exposure (llbox ui):** Control where the management dashboard listens from the CLI with `llbox ui on` (LAN/network), `llbox ui local` (localhost only), or `llbox ui off` (headless gateway-only server).
