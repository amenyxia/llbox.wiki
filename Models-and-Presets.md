# Models & Presets

> Presets & .ini swapping, tags & layers, exact precedence order, env.* variables, and mesh routing.

## Contents
- **Presets & .ini swapping** — Save .ini model collections per engine, swap setups in one click, and edit via Models, Layers, or Raw .ini views.
- **Tags & layers** — Define [*] global defaults and [tag.*] layers, attach ordered llbox-tags, group models by tag, and use profiles.
- **Precedence, files & env.*** — Exact 5-layer resolution order, worked INI example with resolved values, and special keys reference.
- **Mesh routing prefixes & suffixes** — Pin requests to a linked computer or optimize automatically for lowest cost (:cheap) or highest speed (:fast).

---

## Presets & .ini swapping

*Save .ini model collections per engine, swap setups in one click, and edit via Models, Layers, or Raw .ini views.*

### How Presets work `1-click swap`

*Swap whole collections of models and tuning settings together instead of editing models one by one.*

A **Preset** is a saved `.ini` collection of model definitions and shared parameter layers tied to a specific runner engine (such as `llama-server` or `vllm`). Think of a preset as a named profile for your server—for example, a *Coding* preset, a *Vision* preset, or a *Low-VRAM* preset.

- **Activate, Switch & Deactivate per engine:** Click Activate to load a preset onto an idle engine, Switch to swap an engine from its current preset to another one, or Deactivate to clear the active preset on that engine.
- **Sort by engine & shared library sync:** Saved presets can be sorted by engine, name, or last updated. Because presets live in your shared library, every linked personal computer keeps the same presets in sync automatically.

### Three preset editor views

*Inspect individual models, shared layers, or the full .ini file.*

Models view

Click any model in the list to open its focused parameter editor, plus the **Raw parameters** textbox at the bottom for editing just that model's `key = value` lines without touching the rest of the file.

Layers view

Click any `[*]` or `[tag.*]` section to manage shared rules inherited by matching models.

Raw .ini view

Whole-file editor when you want to paste, copy, import, or bulk-edit the entire preset `.ini` file in one place.

**Complete minimal preset (.ini)**
```ini
# Global defaults — apply to every model in this preset
[*]
ctx-size = 8192
flash-attn = true

# Tag layers — apply to models carrying those tags (in listed order)
[tag.qwen]
jinja = true
cache-type-k = q8_0

[tag.vision]
image-min-tokens = 1024

[tag.coding]
temp = 0.2

# Model section — defines Qwen-27B and overrides ctx-size
[Qwen-27B]
model = Qwen3-27B-Q4_K_M.gguf
mmproj = mmproj-Qwen3-27B-F16.gguf
llbox-tags = qwen, vision, coding
ctx-size = 32768
```

---

## Tags & layers

*Define [*] global defaults and [tag.*] layers, attach ordered llbox-tags, group models by tag, and use profiles.*

### Global defaults ([*])

*Apply baseline settings to every model belonging to an engine or preset.*

Any `key = value` line under `[*]` applies to *every* model on that runner unless a more specific layer overrides it.

**Global layer syntax**
```ini
[*]
ctx-size = 8192
flash-attn = true
```

### Tags ([tag.<name>]) & multiple tags

*Share architecture or capability settings with reusable tags—and control precedence by tag order.*

- **Set tags in .ini / Raw parameters box:** Use a comma-separated list: `llbox-tags = qwen, vision, coding`.
- **Set tags in the Model Detail UI:** Open **Models → click model → Details tab → Tags** and enter comma-separated tags (e.g. `qwen, vision, coding`).
- **Left-to-right precedence when tags overlap:** Tags are applied left-to-right in the exact order listed. If multiple tags set the same key, later tags win over earlier tags (below, `[tag.coding]` overrides `temp` from `[tag.vision]`).
- **Group models on the Models list (By tag):** Switch the Models list grouping to **By tag** to organize models by their unique tag combination (for example, grouping all `qwen, vision, coding` models together).

**Tag layers & multi-tag syntax**
```ini
# Tag definitions
[tag.qwen]
jinja = true
cache-type-k = q8_0

[tag.vision]
temp = 0.4
image-min-tokens = 1024

[tag.coding]
temp = 0.2

# Attach one or multiple tags in order (later tags win on conflicts):
[Qwen-27B]
model = Qwen3-27B-Q4_K_M.gguf
llbox-tags = qwen, vision, coding
```

### Profiles

*Temporarily shift an engine's behavior without duplicating model definitions.*

Named profiles (such as `long-context` or `low-vram`) let you apply temporary tuning overrides across an engine's models without duplicating any model entries. Create a profile under **Models → Layers → Profiles → Add profile**, then select it from the **Profile** dropdown in any model's **Settings** tab to activate it for that engine.

---

## Precedence, files & env.*

*Exact 5-layer resolution order, worked INI example with resolved values, and special keys reference.*

### Exact precedence order

*When multiple layers set the same parameter, later layers always win.*

1. Engine default [*]

2. Tags [tag.*] (in listed order)

3. Model [name]

4. Profile

5. Request overrides

Later layers win

Open any model's **Settings** tab to inspect each parameter's final effective value and see which layer supplied or overrode it.

### Worked example & resolved values

*Trace how each parameter resolves for [Qwen-27B] across global, ordered tags, and model settings.*

**Preset .ini snippet**
```ini
[*]
ctx-size = 8192
flash-attn = true
temp = 0.7

[tag.qwen]
jinja = true
cache-type-k = q8_0

[tag.vision]
temp = 0.4
image-min-tokens = 1024

[tag.coding]
temp = 0.2

[Qwen-27B]
model = Qwen/Qwen3-27B-Q4_K_M.gguf
mmproj = Qwen/mmproj-Qwen3-27B-F16.gguf
model-draft = Qwen/Qwen3-0.6B-Q8_0.gguf
llbox-tags = qwen, vision, coding
ctx-size = 32768
env.CUDA_VISIBLE_DEVICES = 0,1
```

| Parameter | Final value | Winning layer | Why |
| --- | --- | --- | --- |
| `flash-attn` | `true` | `1. Engine default [*]` | Set in `[*]` and not overridden by later layers. |
| `jinja` | `true` | `2. Tag [tag.qwen]` | Applied from the first tag in `llbox-tags`. |
| `cache-type-k` | `q8_0` | `2. Tag [tag.qwen]` | Inherited from `[tag.qwen]`. |
| `image-min-tokens` | `1024` | `2. Tag [tag.vision]` | Applied from `vision` in `llbox-tags`. |
| `temp` | `0.2` | `2. Tag [tag.coding]` | Overrides `0.7` (`[*]`) and `0.4` (`[tag.vision]`) because `coding` is listed after `vision`. |
| `ctx-size` | `32768` | `3. Model [Qwen-27B]` | Overrides `8192` from `[*]` (would be overridden further if an active Profile or Request override sets `ctx-size`). |
| `env.CUDA_VISIBLE_DEVICES` | `0,1` | `3. Model [Qwen-27B]` | Passed only to this model's spawned process environment. |

### Special INI keys reference

*Built-in file, metadata, environment, and flag keys understood by llbox.*

| Key / Syntax | Purpose | Example |
| --- | --- | --- |
| `model` | Primary model weight file (relative to the models folder, or an `hf://` source). | `model = Qwen3-27B-Q4_K_M.gguf` |
| `mmproj` | Companion vision projector file for image/multimodal inputs. | `mmproj = mmproj-Qwen3-27B-F16.gguf` |
| `model-draft` (or `md`) | Smaller draft model file used for speculative decoding. | `model-draft = Qwen3-0.6B-Q8_0.gguf` |
| `hf://org/repo/file.gguf` | Portable auto-download path; fetches missing weights from Hugging Face on demand. | `model = hf://bartowski/Qwen_Qwen3-8B-GGUF/Qwen_Qwen3-8B-Q4_K_M.gguf` |
| `llbox-tags` | Comma-separated list of `[tag.*]` layers applied left-to-right. | `llbox-tags = qwen, vision, coding` |
| `env.<VAR>` | Sets an environment variable for that model's runner process only. | `env.CUDA_VISIBLE_DEVICES = 0,1` |
| `flag` / `flag = true` | Boolean or key-only engine flag (write bare key with no `=`, or `= true`). | `kv-unified` or `flash-attn = true` |

---

## Mesh routing prefixes & suffixes

*Pin requests to a linked computer or optimize automatically for lowest cost (:cheap) or highest speed (:fast).*

### Mesh routing prefixes & suffixes

*Target a specific linked computer or tell llbox to optimize for lowest cost or fastest speed.*

| Model string | Behavior |
| --- | --- |
| `qwen3:8b` | Auto-routes to an online node that already has the model loaded, or otherwise the least busy node (your own computers before external workers). |
| `d:qwen3:8b` | Pins the request to the linked computer whose short prefix is `d` (no fallback if that machine is offline). |
| `s:qwen3:8b` | Pins the request to the linked computer with prefix `s` (standard colons like `qwen3:8b` work normally when the prefix doesn't match a node). |
| `m:qwen3:8b` | Pins the request to the linked computer with prefix `m`. |
| `qwen3:8b:cheap` | Routes to the allowed computer with the lowest configured hourly/electricity cost per million tokens. |
| `qwen3:8b:fast` | Routes to the allowed computer with the highest measured or benchmarked generation speed adjusted for current load. |

> [!NOTE]
> **Prefixes, costs & speed routing**
> Assign short prefixes (1–8 characters using lowercase letters and digits, e.g. `d`, `s`, or `m`) on the Network page. The `:cheap` and `:fast` suffixes become active when **Costs & pricing** is enabled in Settings → Your features (using rates configured under **Settings → Pricing**).
