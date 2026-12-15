# llbox Documentation

**llbox** is a self-hosted control plane for local AI engines (`llama.cpp`, `ik_llama.cpp`, `strix-llama.cpp`, `Basalt`, `PolyStrata`, `Gufo`, `vLLM`, `SGLang`, `MLX`, `oMLX`, `KTransformers`, `TabbyAPI`, `whisper.cpp`), standalone services (`Speaches`, `Kokoro-FastAPI`, `ComfyUI`, `Unsloth Studio`, `Open WebUI`, `SillyTavern`), models, VRAM scheduling, OpenAI/Anthropic gateway routing, and multi-machine meshes — shipped as a single Go binary with an embedded React web UI.

> [!TIP]
> These wiki pages are synced directly from llbox's built-in documentation (also available offline at `/docs` inside the web UI).

## Topics

| Topic | Description |
| --- | --- |
| [Overview](Overview) | Plain-English introduction, core AI glossary, 5-step setup, simple vs. advanced mode, and dashboard shortcuts. |
| [Models & Presets](Models-and-Presets) | Presets & .ini swapping, tags & layers, exact precedence order, `env.*` variables, and mesh routing. |
| [Engines & Services](Engines-and-Recipes) | Runners vs. services, catalog installs, Start/Restart/Stop/Free VRAM, in-process model switching, custom parameters, configs, embedded WebUIs, and actions. |
| [Files & Downloads](Files-and-Downloads) | Plain-English guide to GGUF, quantization, safetensors, and mmproj files, plus Hugging Face downloads, uploads, and peer pulls. |
| [Activity & Logs](Activity-and-Stats) | Background tasks, request history metrics (TTFT, tok/s), usage stats charts, live event stream, and daemon system logs. |
| [Access & API Keys](Access-and-Keys) | Accounts, built-in and custom roles, sessions, API key creation, grant pattern syntax, CIDR allowlists, limits, and shared links. |
| [Network & Mesh](Network-and-Mesh) | Linking multiple computers, own computer vs. worker isolation, encrypted config backups, machine replacement, and 0-downtime hotswap. |
| [Linking, Workers & Backups](Linking-Workers-and-Backups) | Deep guide to mesh setup, untrusted workers, backups, reverse links, relaying, encryption, routing prefixes, and sharing. |
| [Settings & Scheduling](Settings-and-Scheduling) | Beginner's guide to the Visual Scheduling Editor, scheduling YAML syntax, memory caching, Simple vs. Advanced features, pricing, and appearance. |
| [Gateway & API](API-and-MCP) | Default ports (8471 gateway & 8470 management/MCP), OpenAI / Anthropic / MCP endpoints, copyable curl and Claude Code configs, MCP setup, and troubleshooting. |
| [CLI & Terminal Reference](CLI-and-Terminal) | Full `llbox` CLI command list, terminal control socket, UI modes, data directories, and build commands. |

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/amenyxia/llbox/main/scripts/install.sh | bash
llbox install
```

See the [README](https://github.com/amenyxia/llbox#readme) for quickstart details (including Windows and Docker) and [DESIGN.md](https://github.com/amenyxia/llbox/blob/main/DESIGN.md) for the full architecture.
