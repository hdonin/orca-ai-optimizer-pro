# ✨ Orca AI Optimizer Pro

**Optimize every 3D print for your exact printer limits and price every plate — without leaving OrcaSlicer.**

[](https://github.com/OrcaSlicer/OrcaSlicer/releases)
[Orca Cloud](https://www.google.com/search?q=https://cloud.orcaslicer.com/p/5ad6ec2107fe)
[](#features)
[Author](https://www.google.com/search?q=https://cloud.orcaslicer.com/p/5ad6ec2107fe)

**Orca AI Optimizer Pro** is a native Python plugin for **OrcaSlicer 2.5+** by **sevenlabs3d**. It automatically matches OrcaSlicer's Light/Dark theme, inspects your 3D mesh geometry and real printer hardware limits to optimize slicing parameters (100% offline or refined with **Google Gemini**, **OpenAI ChatGPT**, or **Alibaba Qwen**), audits sliced G-code for defects and support/purge waste, and includes a full multi-currency print pricing & quote calculator.



## Features

- **100% Offline Physics Engine + Optional Multi-AI:** Run instant offline optimization with zero API keys, or connect your own **Gemini**, **ChatGPT**, or **Qwen** key for deep AI refinement.
- **Hardware-Safe Limits & Per-Parameter Revert:** Reads your active printer's actual XY speed, acceleration, and filament max volumetric speed (MVS), with individual **↩️ Revert** buttons on every changed parameter.
- **Zero-Bias 3D Mesh Analysis:** Uses NumPy zero-copy mesh inspection to detect overhangs, domes, thin walls, bridges, and tall/slender parts — adapting layer height, walls, seams, supports, and cooling automatically.
- **3 Instant Scenarios & 1-Click Recipes:** Compare **Fast**, **Balanced**, and **Max Quality** in one click, control **XY Fit / Hole Tolerance** (`+0.08 / +0.15 / +0.25 mm`), or save reusable recipes.
- **Pro Print Pricing & Quote Calculator:** Auto-detects print time, filament weight, printer wattage, filament cost, and part/clone count — or **import any sliced `.gcode` file** directly without re-slicing. Includes **27+ ISO 4217 currencies**, labor & machine wear, **shipping per order**, per-plate or per-part extra supplies, **custom sales channels**, visual cost breakdown bar, quick margins (**25% / 40% / 60% / 80%**), marketplace fees (**Etsy, Amazon, eBay, TikTok Shop, Mercado Livre, Shopee**), **PDF/HTML quotes**, and **CSV export**.



- **Support & Purge Waste Breakdown:** Separates model extrusion from supports and AMS/MMU purge towers after slicing or `.gcode` import, showing exact waste percentage and cost.
- **Closed-Loop Photo Diagnosis & Calibration:** Upload a photo of a printed part for AI defect diagnosis, apply temp-tower/flow/retraction calibrations to your filament preset, and track print ratings over time.
- **Automatic Post-Slice G-code Auditor:** Audits sliced G-code for ultra-short layers, retraction spikes, outer wall speed variance, and flow peaks, and auto-calibrates time estimates for your printer.
- **23 Languages & Native Theme Sync:** Complete UI translation across all 23 OrcaSlicer languages, automatically matching OrcaSlicer's active language and Light/Dark theme.
- **Private & Low Risk:** API keys, bench memory, and pricing settings stay local on your machine with one-click SHA-256 JSON backup and restore.



## Configuration

Open **File → Plugins → Orca AI Optimizer Pro → Configuration** to set your AI provider, language, and sidebar mode, or adjust G-code audit thresholds under **Orca AI Telemetry & G-code Auditor**.





## Installation

### Option 1 — Orca Cloud (Recommended)
1. Open **[Orca AI Optimizer Pro on Orca Cloud](https://www.google.com/search?q=https://cloud.orcaslicer.com/p/5ad6ec2107fe)** and click **Subscribe**.
2. In OrcaSlicer 2.5+, open **File → Plugins**, click **Refresh**, and check **Activate**.

### Option 2 — Local Install
1. Download `orca_ai_optimizer_pro_any.py` from the [latest Release](https://www.google.com/search?q=https://github.com/hdonin/orca-ai-optimizer-pro/releases).
2. In OrcaSlicer 2.5+, open **File → Plugins → Install local plugin** and select `orca_ai_optimizer_pro_any.py`.

## Requirements
- **OrcaSlicer 2.5.0 or later** with Plugins enabled (FDM printing).
- `numpy` (automatically installed by OrcaSlicer from PEP 723 metadata).

## Feedback & Contributions
Have ideas, bug reports, or translation suggestions? Open an [Issue](https://www.google.com/search?q=https://github.com/hdonin/orca-ai-optimizer-pro/issues) or leave a comment on [Orca Cloud](https://www.google.com/search?q=https://cloud.orcaslicer.com/p/5ad6ec2107fe).