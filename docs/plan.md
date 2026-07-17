# Prompt Improver — Plan

Single source of truth for the chosen product architecture and build order.

## Goal

Build a Google Translate–style desktop tool that turns Spanish, Spanglish, or weak English into **clear, concise English prompts** for LLMs. The product improves prompts (clarity, structure, intent), not only translates. Translation is one pipeline stage when the input is not English; already-English but vague prompts still go through enhancement.

Example:

> `make un contador in this file` → `Create a counter function in this file.`

## Non-goals

- Translate-only MVP (machine translation without rewrite/enhance)
- Paid cloud API as the default or product foundation
- Web-only as the primary delivery (browser path is later / secondary)
- Shipping MT-only Transformers.js as “done”

## Locked stack

| Area | Chosen | Rejected |
| --- | --- | --- |
| Product goal | Prompt **improver** (clarity, structure, intent) | Translate-only MVP |
| Pipeline | Detect language → translate if needed → **enhance/rewrite** | MT-only or grammar-only as the product |
| Primary delivery | **Tauri 2** + **React/Vite** desktop app | Electron (heavier), native Flutter/Qt (rebuild UI), web-only as primary |
| Local AI engine | **Ollama** HTTP (`localhost:11434`) with an instruct model | Cloud-paid-first; WebLLM as primary (heavier/weaker in-browser) |
| Translate stage | Optional dedicated Ollama translate model (or skip when input is English) | Public MT APIs as core |
| Browser path | Later / secondary: Chrome built-ins when `availability()` allows, else Transformers.js fallback | Shipping MT-only Transformers.js as “done” |
| Cloud | **BYOK only** (user keys), never the default architecture | Paid API as product foundation |

Why this set: enhancement quality is mandatory; Ollama instruct models beat browser MT for rewrite/structure; Tauri keeps installers small while reusing a Google Translate–style React two-pane UI.

## Pipeline

```mermaid
flowchart LR
  input[UserPrompt]
  detect[LangDetect]
  translate[TranslateIfNeeded]
  enhance[OllamaInstructEnhance]
  output[ImprovedEnglishPrompt]
  input --> detect --> translate --> enhance --> output
```

1. **Detect language** — route whether translation is needed.
2. **Translate if needed** — optional dedicated Ollama translate model when language ≠ English; skip when input is already English.
3. **Enhance / rewrite** — instruct model improves clarity, structure, and specificity while preserving intent.
4. **Output** — improved English prompt ready to copy or open in an external chat tool.

## UX

- Two-pane layout: original prompt on the left, improved English prompt on the right.
- Character or estimated-token counter.
- Read-only output field.
- Copy-to-clipboard.
- Optional links to open the result in ChatGPT or Claude.

## Default models

Documented defaults (not hardcoded forever):

- **Instruct model** — rewrite / prompt structure (primary enhance stage).
- **Optional translate model** — used when language detection says the input is not English.

Exact model names may change; the app should treat them as configurable defaults.

## Ollama modes

The app offers **two mutually exclusive ways** to use Ollama (user chooses in settings / first-run):

| Mode | Behavior |
| --- | --- |
| **1. Managed by the app** | If needed, guide **download/install** of Ollama and the default model(s). **Start Ollama when the app opens**; **stop Ollama when the app exits**. This **reduces consumption** by avoiding background Ollama use when the app is closed. |
| **2. Use already running** | Connect to an Ollama instance the user already started (default `localhost:11434`). The app does not start or stop Ollama. |

Notes:

- Mode 1 suits users who only want Ollama while this app is open (no leftover background process after exit).
- Mode 2 suits users who keep Ollama running for other tools.
- Sleep-on-unfocus (model unload / no requests) still applies in both modes; mode 1’s stop-on-exit is separate and only runs when the process quits.

## Phased build

Implementation order (not alternative architectures):

| Phase | Scope |
| --- | --- |
| **Phase 1** | React/Vite UI + Ollama client (detect → enhance; assume Ollama already running — “use already running” mode) |
| **Phase 2** | Tauri 2 packaging + first-run wizard (choose Ollama mode; detect/pull; managed mode start-on-open / stop-on-exit) + installers |
| **Phase 3** | Browser acceleration (Chrome Detector/Translator/Prompt-Rewriter) and/or Transformers.js fallback |
| **Phase 4** | Optional BYOK cloud path |

## Success criteria (v1)

- Intent preserved; output is clearer English suitable for LLMs.
- Copy-to-clipboard works.
- Progress and clear errors when Ollama is missing or unreachable.
- Two-pane UI usable for the core improve flow.

## Power / focus policy (sleep mode)

When the app window **loses focus**, enter **sleep mode**:

- Pause UI work (no background improve jobs, no polling loops, UI timers paused).
- Do not keep prompting Ollama while unfocused.
- Prefer unloading the model or allowing it to idle so RAM/GPU can drop.

This policy is also summarized in the [README](../README.md) with estimated sleep consumption.
