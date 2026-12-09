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
**Live Sync (UTC):** `2026-12-09T03:23:33Z` · **Gateway Base URL:** `https://api.x-apikey.com/v1`  
**Billing Policy:** Self-serve Pay-As-You-Go starting from ~$1 USD (1 credit = 1,000 VND), no monthly lock-in, 100% auto-refund on upstream failure.  
**Exchange Reference:** `1 credit = 1,000 VND` · `1 USD ≈ 26,000 VND`

### Active Token-Metered Models (Chat / Embedding / Decision)

| Model ID | Category | Vendor | Context | Input ($/1M) | Output ($/1M) | Cache Read ($/1M) | Input (VND/1M) | Output (VND/1M) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deepseek-v4.1-flash-1017` | chat | DeepSeek | 1,048,576 | $0.0144 | $0.0576 | $0.0048 | 374 | 1,498 |
| `glm-5.3-flash` | chat | Zhipu | 1,048,576 | $0.0194 | $0.0972 | $0.0097 | 505 | 2,527 |
| `gpt-6-astra` | chat | OpenAI | 1,048,576 | $0.2700 | $1.3500 | $0.0675 | 7,020 | 35,100 |
| `gpt-6-luna` | chat | OpenAI | 1,048,576 | $0.0150 | $0.0750 | $0.0038 | 390 | 1,950 |
| `gpt-6.1-sol` | chat | OpenAI | 1,048,576 | $0.0900 | $0.4500 | $0.0225 | 2,340 | 11,700 |
| `gpt-6.1-terra` | chat | OpenAI | 1,048,576 | $0.0450 | $0.2250 | $0.0113 | 1,170 | 5,850 |
| `gpt-6.2-astra` | chat | OpenAI | 1,048,576 | $0.2250 | $1.1250 | $0.0563 | 5,850 | 29,250 |
| `gpt-6.2-sol` | chat | OpenAI | 1,048,576 | $0.0900 | $0.4500 | $0.0225 | 2,340 | 11,700 |
| `hy4-flash` | chat | Tencent | 1,048,576 | $0.0150 | $0.0900 | $0.0060 | 390 | 2,340 |
| `jev-1.13` | decision | Jev | 64,000 | $0.0420 | $0.0000 | $0.0000 | 1,092 | 0 |
| `jev-1.14` | decision | Jev | 64,000 | $0.0420 | $0.0000 | $0.0000 | 1,092 | 0 |
| `minimax-m3.1-flash` | chat | MiniMax | 1,048,576 | $0.0180 | $0.0900 | $0.0090 | 468 | 2,340 |
| `qwen3.8-flash` | chat | Alibaba | 1,048,576 | $0.0174 | $0.0870 | $0.0087 | 452 | 2,262 |
| `text-embedding-3-large` | embedding | OpenAI | 8,192 | $0.1000 | $0.0000 | $0.0000 | 2,600 | 0 |
| `text-embedding-3-small` | embedding | OpenAI | 8,192 | $0.0130 | $0.0000 | $0.0000 | 338 | 0 |

### Active Per-Request Image Models

| Model ID | Vendor | 4K | Price ($/req) | Price (VND/req) |
| :--- | :--- | :---: | ---: | ---: |
| `gpt-2.6-flare` | OpenAI | Standard | $0.0035 | 90 |
| `gpt-2.6-flare-4k` | OpenAI | Yes | $0.0073 | 190 |
| `gpt-2.6-sunburst` | OpenAI | Standard | $0.0042 | 110 |
| `gpt-2.6-sunburst-4k` | OpenAI | Yes | $0.0081 | 210 |

### Unified Multimodal Capabilities

- **Total Active Models:** `19` (Recommended low-cost chat: `deepseek-v4.1-flash-1017`, 4K image: `gpt-2.6-flare-4k`)
- **XVoice Studio (`studio` tier):** `6.32 VND/credit` at `https://x-apikey.com/api/xvoice/tts` — enabled: `dialogue`, `dubbing`, `history`, `isolator`, `ivc`, `pronunciation_dictionaries`, `sfx`, `sts`, `stt`, `stt_realtime`, `tts`, `voice_changer`, `voice_design`, `voices`
- **ComfyUI Cloud Proxy:** `https://api.x-apikey.com/v1/xcomfy` (`0` workflow bundles)
- **Digital Storefront:** `876` active SKUs across `37` categories
<!-- LIVE_XAPIKEY_CATALOG_END -->
