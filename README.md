# Prompt Improver

Local desktop tool that turns Spanish, Spanglish, or weak English into clear English prompts for LLMs. **Why:** better instructions for chat models and coding agents—often shorter and more specific, which can mean fewer tokens depending on the model and the text. Translation alone is not enough; weak or already-English prompts still get rewritten for clarity and structure.

## Example

| Input | Improved |
| --- | --- |
| `make un contador in this file` | `Create a counter function in this file.` |

## Status

**Docs only — not built yet.** Architecture and build phases live in [docs/plan.md](docs/plan.md).

## Stack (summary)

- **UI:** React / Vite, packaged with **Tauri 2**
- **Local AI:** **Ollama** (`localhost:11434`) with an instruct model for enhance/rewrite; optional translate model when the input is not English
- **Cloud:** BYOK only (optional, later)—never the default path

Full locked decisions, pipeline, UX, and phased build: [docs/plan.md](docs/plan.md).

## Ollama modes (planned)

| Mode | Behavior |
| --- | --- |
| **Managed by the app** | Download/install if needed; **start Ollama on app open**; **stop Ollama on app exit**. This **reduces consumption** by avoiding background Ollama use when the app is closed. |
| **Use already running** | Talk to Ollama you already started; the app does not start or stop it |

## Local prerequisites (planned)

You can use a local install of [Ollama](https://ollama.com/) that you already have on your machine. If you do not, the app can install it for you (managed mode), then pull a default instruct model for rewrite. Exact model names are configurable defaults documented in the plan.

## System requirements

Planning bands for the Tauri + Ollama path (Steam-style):

| | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10, macOS, or Linux (desktop) | Windows 11, recent macOS, or modern Linux |
| **CPU** | Dual-core / 2+ cores (CPU-only inference) | Quad-core / 4+ cores |
| **RAM** | 8 GB (tiny models only; expect swapping/slowdowns) | 16 GB |
| **GPU** | None required (CPU-only; slower) | Dedicated GPU with **8 GB+ VRAM** |
| **Storage** | 5 GB free (Ollama + one small model) | 10 GB free (Ollama + default mid instruct) |

## Estimated consumption

**Running** = active improve request. **Sleep** = window unfocused (no background jobs, timers paused; prefer Ollama model unload so GPU/RAM can drop).

| | Running | Sleep |
| --- | --- | --- |
| **App UI (Tauri)** | 30–100 MB RAM; small CPU when typing | 20–50 MB RAM; near-idle CPU (0–1%) |
| **Ollama + small instruct (1–3B quantized)** | 1–3 GB RAM/VRAM; short CPU/GPU spikes | 50–200 MB after unload (or process stopped if allowed) |
| **Ollama + mid instruct (7B quantized)** | 4–8 GB RAM/VRAM during inference | Same as above after unload |
| **Wall power** | Brief elevated draw while generating; otherwise light UI | Near OS idle for the app shell |

## Disclaimer: planning estimates only

> **These numbers are approximate planning values, not measured benchmarks.**
>
> System requirements and consumption figures in this README are order-of-magnitude estimates for early product planning. They were **not** taken from formal benchmarks on a specific CPU, GPU, OS build, Ollama version, or model quantization.
>
> Real RAM, VRAM, disk, CPU, and power use will vary with the model you pull, quantization, whether inference runs on CPU or GPU, background apps, and hardware. Treat the tables as guidance for “what ballpark to expect,” not as guarantees of performance or resource use.
