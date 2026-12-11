# X-APIKEY — Unified AI Model, 4K Image, XVoice Studio & ComfyUI Gateway

[![Website](https://img.shields.io/badge/Website-x--apikey.com-4f46e5?style=flat-square)](https://x-apikey.com)
[![Gateway](https://img.shields.io/badge/OpenAI_Compatible-api.x--apikey.com%2Fv1-0ea5e9?style=flat-square)](https://x-apikey.com/docs)
[![Live Pricing](https://img.shields.io/badge/Pricing-Pay--As--You--Go_from_~%241-10b981?style=flat-square)](https://x-apikey.com/pricing)

Building developer tools and open-source integrations around **[X-APIKEY (`https://x-apikey.com`)](https://x-apikey.com)** — one OpenAI-compatible API key, one wallet, and one unified balance across **LLMs, native 4K image generation, XVoice Studio TTS/STT, ComfyUI cloud workflows, and 850+ B2B digital products**.

- **OpenAI SDK Drop-In (`https://api.x-apikey.com/v1`)**: Switch `base_url` in under 2 minutes inside **OpenCode**, **Cursor**, **Cline**, **LiteLLM**, **Dify**, **n8n**, **MoneyPrinterTurbo**, Python, or TypeScript.
- **Transparent Self-Serve Pay-As-You-Go**: Top up starting from `~$1 USD` (`1 credit = 1,000 VND`), zero monthly subscription lock-in, context-cache savings up to 80%, and 100% automatic credit refund on upstream errors.

---

## Official Open-Source Integrations

| Repository | Ecosystem | Highlights |
| :--- | :--- | :--- |
| **[thieuhoangviet/x-apikey-mcp](https://github.com/thieuhoangviet/x-apikey-mcp)** | **MCP Server** (Claude Code, Cline, Cursor, Claude Desktop, Antigravity) | Zero-dependency Python stdlib MCP server exposing 5 tools: live catalog & rates, LLM chat, 4K image gen, XVoice Studio MP3 TTS, and B2B digital SKU search. |
| **[thieuhoangviet/ComfyUI-XAPIKEY](https://github.com/thieuhoangviet/ComfyUI-XAPIKEY)** | **ComfyUI Custom Nodes** (`ComfyUI-Manager` & Comfy Registry) | 4 native nodes (`XApiKeyChatLLM`, `XApiKeyImage4K` `[B,H,W,3]` float32 tensor, `XApiKeyXVoiceTTS`, `XApiKeyLiveCatalogInfo`) with offline snapshot fallback. |
| **[thieuhoangviet/openclaw-x-apikey](https://github.com/thieuhoangviet/openclaw-x-apikey)** | **OpenClaw & Agent Skill** (`SKILL.md` + pure-stdlib CLI) | Drop-in agent skill + `xapikey_cli.py` + ready-made configs for MoneyPrinterTurbo, OpenCode, Cline, LiteLLM, and Dify. |

---

## Live Active Models & Rates (Auto-Synced Every 6 Hours from `x-apikey.com`)

<!-- LIVE_XAPIKEY_CATALOG_START -->
**Live Sync (UTC):** `2026-12-11T08:45:49Z` · **Gateway Base URL:** `https://api.x-apikey.com/v1`  
**Billing Policy:** Self-serve Pay-As-You-Go starting from ~$1 USD (1 credit = 1,000 VND), no monthly lock-in, 100% auto-refund on upstream failure.  
**Exchange Reference:** `1 credit = 1,000 VND` · `1 USD ≈ 1 VND`

### Active Token-Metered Models (Chat / Embedding / Decision)

| Model ID | Category | Vendor | Context | Input ($/1M) | Output ($/1M) | Cache Read ($/1M) | Input (VND/1M) | Output (VND/1M) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deepseek-v4.1-flash-1017` | chat | DeepSeek | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `gpt-6-astra` | chat | OpenAI | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `gpt-6-luna` | chat | OpenAI | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `gpt-6.1-sol` | chat | OpenAI | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `gpt-6.1-terra` | chat | OpenAI | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `gpt-6.2-astra` | chat | OpenAI | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `gpt-6.2-sol` | chat | OpenAI | 1,048,576 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `jev-1.13` | decision | Jev | 64,000 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `jev-1.14` | decision | Jev | 64,000 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `text-embedding-3-large` | embedding | OpenAI | 8,192 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |
| `text-embedding-3-small` | embedding | OpenAI | 8,192 | $0.0000 | $0.0000 | $0.0000 | 0 | 0 |

### Active Per-Request Image Models

| Model ID | Vendor | 4K | Price ($/req) | Price (VND/req) |
| :--- | :--- | :---: | ---: | ---: |
| `gpt-2.6-flare` | OpenAI | Standard | $0.0035 | 0.003462 |
| `gpt-2.6-flare-4k` | OpenAI | Yes | $0.0073 | 0.007308 |
| `gpt-2.6-sunburst` | OpenAI | Standard | $0.0042 | 0.004231 |
| `gpt-2.6-sunburst-4k` | OpenAI | Yes | $0.0081 | 0.008077 |

### Unified Multimodal Capabilities

- **Total Active Models:** `15` (Recommended low-cost chat: `deepseek-v4.1-flash-1017`, 4K image: `gpt-2.6-flare-4k`)
- **XVoice Studio (`studio` tier):** `None VND/credit` at `https://x-apikey.com/api/xvoice/tts` — enabled: `dialogue`, `dubbing`, `history`, `isolator`, `ivc`, `pronunciation_dictionaries`, `sfx`, `sts`, `stt`, `stt_realtime`, `tts`, `voice_changer`, `voice_design`, `voices`
- **ComfyUI Cloud Proxy:** `https://api.x-apikey.com/v1/xcomfy` (`0` workflow bundles)
- **Digital Storefront:** `727` active SKUs across `34` categories
<!-- LIVE_XAPIKEY_CATALOG_END -->
