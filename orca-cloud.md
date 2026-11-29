# Orca AI Optimizer Pro — v1.6.0

> **Zero Account Required · 100% Offline Physics Engine & Local Ollama · Low Risk Verified**

Automatically optimizes your print settings for every 3D model using an **offline 3D geometry physics engine** (NumPy zero-copy) and optional **Multi-AI refinement** (**Google Gemini, OpenAI ChatGPT, Alibaba Qwen, xAI Grok, Anthropic Claude, and Local Ollama**), while strictly respecting your printer's real hardware limits.

---

## ⚡ Quick Activation (3 Steps)

Most "plugin not showing up" issues happen when the plugin is subscribed but not yet enabled in OrcaSlicer:

1. Click **Subscribe** here on Orca Cloud and **restart OrcaSlicer** (`v2.5.0+`).
2. Open the top-left **Menu (☰) → Plugins** and **tick the checkbox** next to **Orca AI Optimizer Pro**.
3. Open the plugin from the **Side Panel** (or top tab, configurable in **Plugins → Configure**).

---

## ✨ What's New in v1.6.0

- **🔒 Persistent Parameter Lock:** Lock any parameter in the diff table (`🔒`) so future optimizations never overwrite your manual preferences (e.g., `support_type`, `brim_type`).
- **📋 1-Click Support Diagnostic (Key-Free):** Copy a sanitized diagnostic summary from *Lab & System* for fast troubleshooting on GitHub/Orca Cloud without exposing API keys.
- **🛡️ Hardened Security & Privacy:** Explicit TLS verification, cross-host redirect blocking, 8 MB response cap, mandatory SHA-256 backup integrity checks, automatic **EXIF/GPS removal** on diagnostic photos, and optional **Session-Only API Keys** (never written to disk).
- **⚡ Faster Stage 2 AI:** Removed redundant base64 preview text from AI prompts and added instant fallback to faster models on timeout.

---

## 🚀 Core Features

### 1. Offline 3D Physics Engine + 6 AI Providers
- **100% Offline Physics Engine** reads your real printer JSON limits (XY speeds, accelerations, MVS) and optimizes 80+ slicing parameters in milliseconds — no account or internet required.
- **6 AI Providers:** Google Gemini, OpenAI ChatGPT, Alibaba Qwen, xAI Grok, Anthropic Claude, and **Ollama Local** (`http://127.0.0.1:11434`, 100% offline & free, no API key required).
- **Read-Only Profile X-Ray (`🩺`),** 3 instant scenarios (Fast / Balanced / Max Quality), XY hole/fit tolerance (`+0.08 / +0.15 / +0.25 mm`), per-parameter revert (`↩️`), and persistent lock (`🔒`).

![Optimize Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/01-optimize.png)

### 2. Pro Print Costing, Branded PDF Quotes & 3D Plate View
- 27+ ISO 4217 currencies, parts/clones multiplier, custom sales channels, shipping per order, `.gcode` import, and support/AMS purge waste breakdown.
- **1-Click 3D Plate View (`📐 3D`)**, Shop Logo, Product Photo, WhatsApp/Instagram/TikTok/Website contacts in PDF quotes, plus **Saved Quotes History** with batch CSV export.

![Pricing Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/02-pricing.png)

### 3. Closed-Loop Photo Diagnosis, G-code Auditor & 23 Languages
- Multimodal print defect photo diagnosis (with automatic EXIF/GPS removal), post-slice **G-code Physics Auditor**, and **23 languages** synced with OrcaSlicer's Light/Dark theme.

![Lab & System Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/03-lab-system.png)

![Multi-AI Configuration](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/04-settings-ai.png)

![G-code Auditor Settings](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/05-settings-auditor.png)

---

## 🔒 Privacy & Security

- **Offline-first:** The Physics Engine and Local Ollama never send data to the cloud.
- **No external accounts:** Bring your own API key (stored locally with `0600` permissions on POSIX, or enable *Session-Only Keys* for zero disk storage).
- **Open source (MIT):** Source code, `LICENSE`, and `SECURITY.md` available at [hdonin/orca-ai-optimizer-pro](https://github.com/hdonin/orca-ai-optimizer-pro).
