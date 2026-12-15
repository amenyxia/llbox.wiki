# Engines & Services

> Runners vs. services, catalog installs, Start/Restart/Stop/Free VRAM, custom parameters, configs, embedded WebUIs, and actions.

## Contents
- **Runners vs. services** — Understand model backends vs. standalone AI web apps and how to install or update recipes from Catalog.
- **Lifecycle, configs & custom params** — Start/Stop/Free VRAM, lifecycle cleanup hooks, Configs tab, custom engine flags, embedded WebUIs, actions, and Logs.

---

## Runners vs. services

*Understand model backends vs. standalone AI web apps and how to install or update recipes from Catalog.*

### Runners vs. Services

*Understand the two kinds of software you can install from the Catalog.*

| Term | Meaning |
| --- | --- |
| **Runner (Model Backend)** | An inference engine such as llama.cpp, vLLM, SGLang, or MLX. Runners stay idle until a model is requested, then load and unload models on demand via the scheduler. |
| **Service (AI Web App)** | A standalone AI application such as Open WebUI or ComfyUI that runs alongside your models with its own gateway route and Start/Stop controls. |

### Installing & updating from Catalog

*Add new engines with hardware-aware recipes and live task progress.*

1. **Pick a recipe in Catalog** — Open Catalog and choose a runner or service recipe.
2. **Inspect hardware compatibility** — Check GPU vendor, CUDA/ROCm/Metal support, and any recipe install options before clicking Install.
3. **Watch live build and download progress** — Track every step in Activity → Tasks or on the engine's Install tab. When a newer recipe version appears later, update directly from the engine's page.

---

## Lifecycle, configs & custom params

*Start/Stop/Free VRAM, lifecycle cleanup hooks, Configs tab, custom engine flags, embedded WebUIs, actions, and Logs.*

### Lifecycle controls

*Start, stop, and reclaim GPU memory cleanly without leaving stray processes behind.*

- **Start / Restart / Stop:** Launch services on demand, restart cleanly after changing config files or parameters, or stop an active process.
- **Free VRAM:** Unloads model weights from GPU memory while keeping the runner ready to reload quickly—or let llbox's scheduler free VRAM automatically during eviction.
- **lifecycle.cleanup hooks:** Recipes can define cleanup commands that run automatically after stop or removal to remove temporary sockets, lock files, or scratch caches.

### In-process model switching (no restart) `lifecycle.mode: shared`

*Keep a runner process alive and switch models in-process—either natively via the request's model field or via explicit load/unload actions.*

- **Native shared servers (mode: shared):** For engines that load or route models natively from the incoming `model` field (such as **oMLX** or **Speaches**), set `lifecycle.mode: shared` (and optionally `multi_model: true`). llbox launches the process once and routes every model on that install through the same running server with zero restarts.
- **Explicit load / unload actions (lifecycle.load & unload):** For servers that swap models via an API or CLI command (such as **TabbyAPI**), define `lifecycle.load` and `lifecycle.unload` using `http` or `exec` actions. Templates can interpolate `${{ port }}`, `${{ model.id }}`, `${{ model.path }}`, and `${{ params.<key> }}`.

**Shared server with explicit load/unload (recipe.yaml)**
```yaml
lifecycle:
  mode: shared
  prefer: free
  load:
    http:
      method: POST
      url: http://127.0.0.1:${{ port }}/v1/model/load
      json:
        model_name: "${{ model.id }}"
  unload:
    http:
      method: POST
      url: http://127.0.0.1:${{ port }}/v1/model/unload
```

### Configs, Custom parameters, Embedded WebUIs & Actions

*Tune engine flags, edit config files in place, use integrated web UIs, and run recipe tools safely.*

- **Configs tab (config_files):** When a recipe declares configuration files, a Configs tab appears with a built-in editor, unsaved-changes warning, and one-click save.
- **Custom parameters (Parameters tab):** Customize which flags appear in Basic vs. Advanced view, adjust labels/groups, or click **Add custom parameter** to register engine flags not in the default schema (with Flag key, Label, Type, Group, Default, and Basic visibility). For example, add `cache-type-k` with `Type = choice` and `Options = f16, q8_0, q4_0`, or add a numeric flag like `gpu-memory-utilization` with `Type = float` and edit its row to set `Min`, `Max`, and `Step` bounds.
- **Embedded WebUIs:** Services with an embed panel render directly inside their Overview card—expand to full height (80vh), minimize, or pop out into a dedicated browser tab.
- **Actions & administrator guard:** Recipe actions support buttons, toggles, input forms, confirmation prompts, and semantic color tones. Actions requiring sudo stay blocked until explicitly allowed on the Actions tab.
- **Live Logs tab:** Stream stdout and stderr output in real time with search filtering and auto-follow for troubleshooting builds or model startup.
