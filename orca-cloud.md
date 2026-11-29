# Orca AI Optimizer Pro

**Optimize every 3D print for your exact printer limits and price every plate — without leaving OrcaSlicer.**

Orca AI Optimizer Pro adds a clean sidebar to OrcaSlicer 2.5+ that automatically follows OrcaSlicer's Light/Dark theme. It inspects your 3D mesh geometry and real printer hardware limits to tune slicing parameters (**100% offline Physics Engine**, **local Ollama**, or cloud AI with **Google Gemini, OpenAI ChatGPT, Alibaba Qwen, xAI Grok, and Anthropic Claude**), runs an instant read-only **Profile X-Ray**, audits sliced G-code for defects and support/purge waste, and includes a complete multi-currency print pricing & branded quote suite.

![Optimize Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/01-optimize.png)

## What it does

- **100% Offline Physics Engine + 6 AI Providers:** Run instant offline optimization with zero API keys, connect a **local Ollama** model (100% free & private on your own PC), or use your own **Google Gemini**, **OpenAI ChatGPT**, **Alibaba Qwen**, **xAI Grok**, or **Anthropic Claude** key for deep AI refinement and visual inspection.
- **Profile X-Ray (Read-Only Health Check):** Click **🩺 X-Ray** to get a plain-language breakdown of what is already good and what is risky in your current OrcaSlicer profile for the loaded model — before changing any setting.
- **Respects your real printer limits:** Reads your active printer's actual XY speed, acceleration, and filament max volumetric flow (MVS) so suggested settings never exceed what your hardware can handle.
- **Zero-bias 3D mesh analysis & 1-click per-parameter revert:** Inspects overhangs, thin walls, domes, bridges, and tall/slender parts to adapt layer height, walls, seams, supports, and cooling automatically — with individual **↩️ Revert** buttons for every changed setting.
- **3 Instant Scenarios & 1-Click Recipes:** Switch between **Fast**, **Balanced**, and **Max Quality** in one click, adjust **XY Fit / Hole Tolerance** (`+0.08 / +0.15 / +0.25 mm`), or save reusable recipes.
- **Complete Print Pricing, Branded Quotes & Saved History:** Auto-fills print time, filament weight, printer wattage, filament cost, and part/clone count — or **import any sliced `.gcode` file** directly without re-slicing. Supports **27+ ISO 4217 currencies**, labor & machine wear, shipping per order, per-plate or per-part extra supplies, **custom sales channels**, visual cost breakdown bar, quick margins (**25% / 40% / 60% / 80%**), marketplace fees (**Etsy, Amazon, eBay, TikTok Shop, Mercado Livre, Shopee**), **branded PDF/HTML quotes with your Shop Logo, 1-click 3D Plate View or Product Photo & Contacts (WhatsApp, Instagram, TikTok, Website)**, plus **Saved Quotes History** and **batch CSV export**.

![Pricing Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/02-pricing.png)

- **Support & Purge Waste Breakdown:** Automatically separates model extrusion from support structures and AMS/MMU purge towers after slicing or `.gcode` import, showing waste percentage and cost.
- **Closed-Loop Photo Diagnosis & Calibration:** Upload a photo of a printed part for AI defect diagnosis, apply temp-tower/flow/retraction calibrations directly to your filament preset, and track print ratings over time.
- **Automatic Post-Slice G-code Auditor:** Scans sliced G-code for ultra-short layers, retraction spikes, outer wall speed variance, and flow peaks — and auto-calibrates time estimates for your printer.
- **100% 23 Languages & Native Theme Sync:** Complete UI translation across the sidebar **and both Configuration screens** in all 23 OrcaSlicer languages, automatically matching OrcaSlicer's active language and Light/Dark theme.
- **Private & Low Risk:** Silent startup, zero home-directory writes, strict allow-listed JSON-only HTTPS client, and one-click SHA-256 JSON backup and restore.

![Lab & System Tab](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/03-lab-system.png)

## Settings

Open **File → Plugins → Orca AI Optimizer Pro → Configuration** to choose your AI provider (**Gemini, ChatGPT, Qwen, Grok, Claude, or local Ollama**), preferred UI language, and sidebar mode, or fine-tune post-slice G-code audit thresholds under **Orca AI Telemetry & G-code Auditor**.

![Multi-AI Settings](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/04-settings-ai.png)

![G-code Auditor Settings](https://raw.githubusercontent.com/hdonin/orca-ai-optimizer-pro/main/img/05-settings-auditor.png)

## Getting started

1. Subscribe to **Orca AI Optimizer Pro** and activate it under **File → Plugins** in OrcaSlicer 2.5+.
2. Load any 3D model on the plate and open the **Orca AI Optimizer Pro** sidebar.
3. Click **🩺 X-Ray** to inspect your current profile, **Physics Engine Only** for instant offline optimization (or configure **Ollama / Gemini / ChatGPT / Qwen / Grok / Claude**), and switch to **Pricing** anytime to price your plate, attach the **3D Plate View**, and save or export your quote.

*Requirements: OrcaSlicer 2.5.0 or later with Plugins enabled. FDM printing.*

## Feedback & Ideas

Have a suggestion, feature request, or language improvement? **Leave a comment below** — community feedback directly shapes the next update!
