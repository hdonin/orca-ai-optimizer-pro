# ✨ Orca AI Optimizer Pro — v2.1.3

> **Zero Account Required · 100% Offline Physics Engine + Local AI (`Ollama`, `llama.cpp`, `LM Studio`) · 23 Languages · Dark & Light Mode**

Automatically optimizes your print settings for every 3D model using an **offline 3D geometry physics engine** (NumPy zero-copy) and optional **Multi-AI refinement** (**Google Gemini, OpenAI ChatGPT, Alibaba Qwen, xAI Grok, Anthropic Claude, and Local AI via Ollama / `llama.cpp` / LM Studio**), while strictly respecting your printer's real hardware limits read directly from its machine JSON.

![Optimize Tab — Plate Diagnostics, Risk Radar & 3 Scenarios](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/01-optimize.png)

## ⚡ Quick Activation (3 Steps)

Most "plugin not showing up" issues happen when the plugin is subscribed but not yet enabled in OrcaSlicer:

1. Click **Subscribe** here on Orca Cloud and **restart OrcaSlicer** (`v2.5.0+`).
2. Open the top-left **Menu (☰) → Plugins** and **tick the checkbox** next to **Orca AI Optimizer Pro**.
3. Open the plugin from the **Side Panel** (or top tab, configurable in **Plugins → Configure**).

## 🚀 What's New in v2.0.0

- **🔌 Local AI Custom Endpoints (`llama.cpp`, LM Studio & LAN Ollama):** Configure any OpenAI-compatible local or LAN endpoint URL/port in Settings with 1-click presets (`Ollama :11434`, `llama.cpp :8080`, `LM Studio :1234`) and live **Test & Load Models** (`/v1/models`) discovery — ideal for AMD, Intel, and offline CPU/GPU setups.
- **📊 Real Slicing Diff (Before → After):** Captures your sliced G-code metrics before optimization and automatically displays real OrcaSlicer gains (print time, %, grams, and peak volumetric flow) as soon as you re-slice.
- **🌈 AMS / ACE Pro Multicolor Purge Saver:** Detects multi-filament projects, estimates purge waste and 4-copy plate dilution, and applies 1-click **Flush into Infill + Flush into Support + Purge Multiplier** optimization.
- **🩺 Filament Doctor (Symptom → 1-Click Fix):** Guided defect prescriptions in *Lab & System* for bulging corners, high-speed under-extrusion (MVS), PETG/Silk stringing, rough top surfaces (Flow), weak layer adhesion, and first-layer elephant foot.
- **🧩 Mixed-Plate Per-Object Advisor:** When a plate mixes conflicting geometries (e.g., detailed miniature + structural bracket), generates a clear per-object parameter plan (layer height, walls, infill, support) for OrcaSlicer's Per-Object settings.
- **🌙 High-Contrast Dark Mode & Complete 23-Language UI:** Refined dark-mode readability across all cards and full localization across all **23 OrcaSlicer languages**, including hover tooltips, backend diagnostic alerts, and settings.

## 🛠️ Core Capabilities

### 1. Offline 3D Physics Engine + 6 AI Providers
- **100% Offline Physics Engine:** Reads your real printer JSON limits (XY speeds, accelerations, Max Volumetric Speed) and optimizes 80+ slicing parameters in milliseconds — no account or internet required.
- **Multi-AI Vault:** Supports **Google Gemini**, **OpenAI ChatGPT**, **Alibaba Qwen**, **Anthropic Claude**, **xAI Grok**, and **Local AI (`Ollama` / `llama.cpp` / LM Studio`)** with per-provider key storage, optional **Session-Only Keys** (never saved to disk), and automatic fallback on rate limits.

![Multi-AI & Local Endpoint Configuration](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/04-settings-ai.png)

### 2. Plate Diagnostics, Risk Radar & Closed-Loop G-code Audit
- **3D Archetype & Risk Radar:** Detects overhangs, bridges, slenderness, volumetric flow ceilings, VFA speed bands, Silk/TPU/CF fiber hazards, and optimal seam placement (*Seam Advisor*) with 1-click Quick Actions.
- **Post-Slice G-code Auditor:** Inspects real sliced G-code for layer cooling, peak flow, and retraction spikes, auto-calibrates your printer's real time estimator, and tracks Before → After slicing gains.
- **3 Instant Scenarios + Live Simulator:** Compare *Fast*, *Balanced*, and *Ultra Quality* presets, slide between *Max Economy ↔ Max Strength*, lock individual parameters (`🔒`), and save custom **1-Click Recipes**.

![G-code Auditor Settings](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/05-settings-auditor.png)

### 3. Professional Pricing & Marketplaces
- **Multi-Currency Pricing & Marketplaces:** Auto-detects printer power draw, calculates filament, energy, depreciation, labor, risk, and extra supplies, and exports branded **PDF / CSV** quotes.

![Pricing Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/02-pricing.png)

### 4. Closed-Loop Lab, Filament Doctor & SHA-256 Backup
- **Lab & System:** Multimodal photo defect diagnosis (with automatic EXIF/GPS stripping), **Filament Doctor** 1-click symptom fixes, calibration writer, outcome memory, and integrity-verified JSON backup/restore.

![Lab & System Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/03-lab-system.png)

## 🧩 More Plugins by `@sevenlabs3d`
- **Orca Gridfinity Studio:** Photo-to-Shadowboard tool bins (up to 4 tools), Smart Bins (42 mm / 21 mm Half-Grid / Custom, Efficient Bottom, 45° & Cullenect rails, HSW connectors), Multicolor `.3MF` Batch Labels, and Auto-Split Baseplates ([GitHub](https://github.com/hdonin/orca-gridfinity-studio)).
- **Orca Honeycomb Storage Wall (HSW) Studio:** Modular wall planner for HSW, openGrid (28 mm), Multiboard (25 mm), and IKEA SKÅDIS (40 mm) with Auto-Split, `STL → Wall` converter, and Multicolor `.3MF` Wall Labels ([GitHub](https://github.com/hdonin/orca-hsw-studio)).
- **Orca Customizer Studio:** 7 offline parametric studios with multicolor PNG/JPG/SVG image importer — Keychains, Signs, Cake Topper 2.0, Cookie Cutters, Paper Embosser, Lightboxes, and 3D QR Plaques ([GitHub](https://github.com/hdonin/orca-customizer-studio)).

## 🔒 Security & Privacy
- Explicit TLS verification, strict endpoint allowlist (cloud AI HTTPS + localhost/LAN for Local AI), cross-host redirect blocking, 8 MB response cap, SHA-256 backup verification, automatic EXIF/GPS stripping on uploaded photos, and optional session-only API keys.
- **Open source (MIT):** Source code, `LICENSE`, and `SECURITY.md` available at [hdonin/orca-ai-optimizer-pro](https://github.com/hdonin/orca-ai-optimizer-pro).
