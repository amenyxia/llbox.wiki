# Files & Downloads

> Plain-English guide to GGUF, quantization, safetensors, and mmproj files, plus Hugging Face downloads, uploads, and peer pulls.

## Contents
- **GGUF, quants & safetensors** — Zero-jargon definitions of GGUF, Q4_K_M/Q6_K/Q8_0 quants, safetensors, mmproj, and multi-part shards.
- **Downloading, uploads & peer pulls** — 4-step Hugging Face tree download, portable hf:// references, local directory browser, uploads, peer pulls, and HF tokens.

---

## GGUF, quants & safetensors

*Zero-jargon definitions of GGUF, Q4_K_M/Q6_K/Q8_0 quants, safetensors, mmproj, and multi-part shards.*

### Understanding AI model files

*A zero-jargon guide to picking the right files when downloading a model.*

| Term | Meaning |
| --- | --- |
| **GGUF** | Single-file (or multi-part sharded) format used by llama.cpp. It is the easiest format to download, move, and run when getting started. |
| **Quantization (Q4_K_M, Q6_K, Q8_0)** | Compression level for model weights. Lower numbers (Q4) use less VRAM and run faster; higher numbers (Q8) keep more precision. Q4_K_M is the standard starting point. |
| **Safetensors** | Multi-file folder format (often Full, FP8, or AWQ) used by high-throughput engines like vLLM, SGLang, and MLX. |
| **mmproj file** | A companion vision projector file needed alongside a vision-capable model so it can understand images you attach. |
| **Multi-part shards (-00001-of-00003.gguf)** | Very large models are split into numbered parts. Keep every shard in the same folder and point llbox at the first shard (-00001-of-...). |

---

## Downloading, uploads & peer pulls

*4-step Hugging Face tree download, portable hf:// references, local directory browser, uploads, peer pulls, and HF tokens.*

### Downloading from Hugging Face step-by-step

*Fetch weights directly onto your node without leaving the browser.*

1. **Search in Files → Download** — Open Files, switch to the **Download** tab, and search by model name or paste a Hugging Face URL / repo ID.
2. **Inspect the repository file tree** — Click a repository to browse its folders, file sizes, and quick-pick quantization chips.
3. **Check the files you need** — Select the `.gguf` quantization you want (for split models, select all numbered shards) and include the `mmproj` file if it is a vision model.
4. **Start the background download** — Queue the download and monitor speed and completion in Activity → Tasks—it continues even if you close the tab.

**Portable hf:// reference syntax**
```ini
# Portable Hugging Face weight reference — downloads automatically if missing
[Qwen3-8B]
model = hf://bartowski/Qwen_Qwen3-8B-GGUF/Qwen_Qwen3-8B-Q4_K_M.gguf
```

### Managing local files, uploads & peer pulls

*Organize storage on disk and avoid downloading the same weights twice.*

- **Directory browser:** Browse folders inside your node's models directory, inspect file sizes, create folders, rename files, or remove weights you no longer use.
- **Model reference badges:** Files used by configured models display reference badges so you don't accidentally delete active weights. Models missing files on disk show a download prompt when an hf:// source is set.
- **Direct browser upload:** Drag and drop weights or click Upload in Files to transfer model files directly from your computer with live upload progress.
- **Pull from peer:** When computers are linked on your mesh, use Pull from peer to copy a model file over your local network from another node instead of downloading it from the internet twice.
- **Hugging Face token for gated models:** Models that require license approval (such as Llama or Gemma) need a read-only Hugging Face access token (`hf_…`) saved under Files → Download (**Access token**). Tokens are stored encrypted locally on each node and are excluded from mesh backups.
