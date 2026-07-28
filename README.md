<!-- jr-brand:start -->
<div align="center">
  <a href="https://jannikreinhard.com/">
    <img src="https://raw.githubusercontent.com/JayRHa/.github/main/assets/readme/brand-header.png" alt="Jannik Reinhard — Driving AI with passion" width="100%">
  </a>
  <h1>Microsoft Foundry Local Test</h1>
  <p><strong>Web chat test app for a locally-running Foundry Local model (FastAPI streaming + vanilla JS UI)</strong></p>
  <p>
  <a href="https://jannikreinhard.com/"><img src="https://img.shields.io/badge/Website-146CDD?style=flat-square&amp;logo=wordpress&amp;logoColor=white" alt="Website"></a>
  <a href="https://github.com/JayRHa"><img src="https://img.shields.io/badge/GitHub-081427?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/jannik-r/"><img src="https://img.shields.io/badge/LinkedIn-0795FF?style=flat-square&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/jannik_reinhard"><img src="https://img.shields.io/badge/X-081427?style=flat-square&amp;logo=x&amp;logoColor=white" alt="X"></a>
  <a href="https://www.youtube.com/@jannikreinhard"><img src="https://img.shields.io/badge/YouTube-146CDD?style=flat-square&amp;logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  </p>
  <p><sub>Driving AI with passion · Microsoft Foundry · Intune · Azure</sub></p>
</div>
<!-- jr-brand:end -->

## Overview

Web chat test app for a locally-running Foundry Local model — FastAPI streaming backend with a vanilla JS chat UI.


Foundry Local Test is a small web app for poking at a model running locally through [Foundry Local](https://github.com/microsoft/Foundry-Local). It auto-discovers the OpenAI-compatible endpoint from `foundry service status`, picks a CPU build of the configured model (`qwen2.5-0.5b` by default), and serves a single-page chat UI on top of a streaming FastAPI backend.

It is intentionally minimal: no auth, no database, no build step. The point is to confirm a local model actually responds — token by token, with multi-turn history and a temperature control — before wiring it into anything bigger.

> On Apple Silicon the GPU variant tends to produce garbage output, so the app prefers the CPU build (`foundry model run qwen2.5-0.5b --device CPU`).

## How It Works

```mermaid
flowchart LR
    User[Browser chat UI] --> API[FastAPI app.py]
    API --> Discover[Discover endpoint from foundry CLI]
    API --> Pick[Pick CPU model from /models]
    API --> Foundry[Foundry Local OpenAI endpoint]
    Foundry --> Stream[Streamed tokens as SSE]
    Stream --> User
```

## Quickstart

```bash
git clone https://github.com/JayRHa/foundry-local-test.git
cd foundry-local-test

# Foundry Local service running + model cached
foundry service status
foundry model run qwen2.5-0.5b --device CPU

# Python deps
python -m venv .venv && source .venv/bin/activate
pip install foundry-local-sdk openai fastapi uvicorn

python app.py
```

Then open **http://127.0.0.1:8765** in the browser. The server auto-detects the endpoint and selected model and prints them on startup.

## Endpoints

| Route | Method | Purpose |
| --- | --- | --- |
| `/` | GET | Serve the chat UI (`static/index.html`). |
| `/api/info` | GET | Report the active model id, endpoint and device. |
| `/api/chat` | POST | Stream a chat completion back as Server-Sent Events. |

## Features

- 💬 Multi-turn chat with conversation history
- ⚡ Streaming responses, token by token (SSE)
- 🌡️ Temperature slider
- 🔄 Reset button
- ℹ️ Live model / endpoint / device display

## Configuration

Edit the constants at the top of `app.py`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DEVICE_PREFERENCE` | `"cpu"` | Prefer CPU model builds (GPU = garbage on Apple Silicon). |
| `MODEL_FILTER` | `"qwen2.5-0.5b"` | Only match models whose id contains this string. |

To test another model, run it via `foundry model run <alias>` and update `MODEL_FILTER` accordingly.

## License

This project is available under the terms in [LICENSE](LICENSE).

<!-- jr-brand-footer:start -->

---

<div align="center">
  <p><sub>Built and maintained by <a href="https://jannikreinhard.com/">Jannik Reinhard</a> · Microsoft MVP for Security and AI Platform.</sub></p>
  <p><a href="https://www.buymeacoffee.com/jannikreinf">Support the open-source work</a></p>
  <p><strong>Stay healthy, Cheers Jannik</strong></p>
</div>

<!-- jr-brand-footer:end -->
