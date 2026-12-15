# Overview

> Plain-English introduction, core AI glossary, 5-step setup, simple vs. advanced mode, and dashboard shortcuts.

## Contents
- **Quick start** — Plain-English overview of llbox and a 5-step guide from fresh install to first prompt.
- **Core concepts glossary** — Plain-English definitions for runners, models, presets, layers, VRAM, API keys, and linked computers.
- **Interface & shortcuts** — Simple vs. advanced features, live GPU telemetry, loaded pill, computer switcher, CLI status, and shortcuts.

---

## Quick start

*Plain-English overview of llbox and a 5-step guide from fresh install to first prompt.*

### What is llbox? `Start here`

*Run private AI models on your own hardware without juggling terminals, flags, or out-of-memory crashes.*

If you are new to local AI, think of **llbox** as the control center for your AI hardware. Instead of manually compiling inference software, hunting down files, and restarting servers every time you want to try a different model, llbox handles the entire lifecycle for you:

- **Installs AI engines:** One-click installation and updates for popular AI backends (runners) and self-hosted AI web apps (services).
- **Downloads model files:** Search Hugging Face, pick the right file size for your GPU, and download models directly onto your machine.
- **Manages GPU memory automatically:** Loads models when an app asks for them and unloads idle models automatically so you don't run out of VRAM.
- **Standard API for all your apps:** Exposes OpenAI-compatible, Anthropic-compatible, and MCP endpoints protected by API keys so chat UIs, coding editors, and scripts work out of the box.

### First-time setup step-by-step

*Go from a fresh machine to chatting with local AI in five steps.*

1. **Install a runner engine from Catalog** — Open Catalog and install a runner suited to your hardware (for most NVIDIA, AMD, or CPU setups, start with **llama.cpp**).
2. **Download model weights in Files** — Go to Files, open the Download tab, search Hugging Face for a model that fits your GPU memory, and download its `.gguf` file.
3. **Add or activate a Preset on Models** — Visit Models to add your downloaded file as a model—or activate a saved preset from your library so your engine knows which models to serve.
4. **Try a prompt in Playground or Quick Tester** — Open Playground (or click Test on any model card) and send a message. llbox loads the model automatically and streams the reply.
5. **Create an API key in Access and connect your favorite app** — Open Access to create an API key, then point your coding editor, chat UI, or script at llbox's gateway URL.

---

## Core concepts glossary

*Plain-English definitions for runners, models, presets, layers, VRAM, API keys, and linked computers.*

### Core concepts glossary

*Plain-English definitions for the terms you will see throughout llbox.*

| Term | Meaning |
| --- | --- |
| **Engine / Runner** | The software engine (such as llama.cpp, vLLM, SGLang, or MLX) that actually reads model files and runs AI math on your GPU or CPU. |
| **Model** | A configured AI entry in llbox—combining a model ID, its weight files on disk, and the settings (like context size) used to run it. |
| **Model File (Weights)** | The large downloaded file(s) (like .gguf or .safetensors) containing the trained neural network knowledge. |
| **Preset** | A saved .ini collection of models and shared rules tied to a runner engine, letting you switch entire setups (e.g. coding vs. vision) in one click. |
| **Layer ([*], [tag.*])** | A reusable block of settings inherited by multiple models at once—[*] global defaults and [tag.*] tag layers. |
| **VRAM vs. RAM** | VRAM is ultra-fast memory on your graphics card (GPU); RAM is slower system memory. Keeping models inside VRAM gives the fastest replies. |
| **Gateway & API Key** | llbox's single web address that apps talk to, guarded by llb_... API keys created in Access to control permissions and track usage. |
| **Linked Computers (Mesh)** | Connect multiple PCs or servers running llbox so you can manage them from one dashboard, share presets, and route requests to whichever machine has space. |

---

## Interface & shortcuts

*Simple vs. advanced features, live GPU telemetry, loaded pill, computer switcher, CLI status, and shortcuts.*

### Simple mode vs. Advanced features

*Start clean and reveal power-user tools only when you need them.*

> [!TIP]
> **Just the basics**
> New accounts can stay in **Just the basics** mode to keep the sidebar focused on models, engines, files, and API keys. Everything works cleanly without clutter.

- **Turn on advanced features anytime:** Open Settings → Your features to toggle costs & pricing, rate/spend limits, parameter macros, linked computers, workers, UI customization, or raw engine flags per account.
- **Per-user visibility:** Feature toggles only simplify your interface—the underlying API and saved configurations keep working regardless of which view a user picks.

### Dashboard & keyboard shortcuts

*Monitor hardware health at a glance and navigate faster.*

- **Loaded pill:** Always visible in the top bar. Shows currently loaded models and lets you unload or free VRAM in one click.
- **Computer switcher:** When computers are linked, switch which machine you are managing from the header without leaving your current page.
- **Live CPU, RAM & multi-GPU telemetry:** Tracks CPU utilization, 1m load average, system RAM, per-GPU VRAM usage, temperature, power draw, and active GPU processes.
- **CLI status check:** Run `llbox status` (or `llbox status --json`) over SSH for the same node summary, peers, and active background tasks.

- Command palette (jump, open, load): <kbd>⌘</kbd>/<kbd>Ctrl</kbd><kbd>K</kbd>

- Focus filter on Models: <kbd>/</kbd>

- Send prompt in tester: <kbd>⌘</kbd>/<kbd>Ctrl</kbd><kbd>Enter</kbd>
