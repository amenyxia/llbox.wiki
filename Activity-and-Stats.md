# Activity & Logs

> Background tasks, request history metrics (TTFT, tok/s), usage stats charts, live event stream, and daemon system logs.

## Contents
- **Monitoring & metrics** — Inspect background jobs, request timings (TTFT, tok/s), stats charts, live node events, and daemon system logs.

---

## Monitoring & metrics

*Inspect background jobs, request timings (TTFT, tok/s), stats charts, live node events, and daemon system logs.*

### Five observability tabs

*Everything happening right now on your node — plus what ran earlier.*

- **Tasks:** Tracks background jobs such as Hugging Face downloads, engine installs/builds, and recipe updates with step-by-step progress and a cancel button for active jobs.
- **Requests:** A searchable, sortable log of recent API and UI requests showing which model, API key, and computer handled each call, along with status codes and timing breakdowns.
- **Stats:** Aggregated usage analytics over 24h, 7d, or 30d windows with hourly tokens and requests charts plus per-model and per-computer breakdowns.
- **Live:** A real-time event stream (SSE) showing model loads and unloads, task progress updates, engine instance state changes, and mesh peer events as they happen.
- **System log:** Live tail of the llbox daemon log with log-level filtering (All / Info / Warn / Error), search, auto-refresh, and one-click copy.

### Understanding Request History metrics

*Plain-English definitions for the numbers shown on every inference call.*

| Term | Meaning |
| --- | --- |
| **TTFT (Time to First Token)** | How long you waited from sending the request until the very first response token arrived. This includes any model load wait plus prompt processing time. |
| **tok/s (Generation speed)** | How many output tokens per second the model produced after the first token appeared. Higher means faster streaming replies. |
| **Prompt tokens (tokens in)** | How many tokens were in your input — system instructions, conversation history, tool definitions, and your latest message. |
| **Completion tokens (tokens out)** | How many tokens the model generated in its reply (including reasoning/thinking tokens and tool calls). |

> [!NOTE]
> **Privacy-first request metadata (no prompt bodies stored)**
> llbox records request metadata, timings, status codes, paths, target model/computer, and token counts — never your prompts or model reply bodies. To debug engine behavior or failed model loads, check the live engine logs on the engine's page or the daemon log under Activity → System log.
