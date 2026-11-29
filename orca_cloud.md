# Orca AI Optimizer Pro

**Optimize every 3D print for your exact printer limits and price every plate — without leaving OrcaSlicer.**

Orca AI Optimizer Pro adds a clean Light/Dark sidebar to OrcaSlicer 2.5+. It inspects your 3D mesh geometry and real printer hardware limits to tune slicing parameters automatically (100% offline or refined with Gemini, ChatGPT, or Qwen), audits your sliced G-code for hidden defects, and includes a complete multi-currency print pricing & marketplace calculator.



## What it does

- **Works 100% offline (or with Multi-AI):** Run the built-in 3D Physics Engine instantly with zero API keys, or connect your own **Google Gemini**, **OpenAI ChatGPT**, or **Alibaba Qwen** key for deep AI refinement.
- **Respects your real printer limits:** Reads your active printer's actual XY speed, acceleration, and filament max volumetric flow (MVS) so suggested settings never exceed what your hardware can handle.
- **Zero-bias 3D mesh analysis:** Inspects overhangs, thin walls, domes, bridges, and tall/slender parts to adapt layer height, wall loops, seams, supports, and cooling automatically.
- **3 Instant Scenarios & 1-Click Recipes:** Switch between **Fast**, **Balanced**, and **Max Quality** in one click, adjust **XY Fit / Hole Tolerance** (`+0.08 / +0.15 / +0.25 mm`), or save your own reusable recipes.
- **Complete Print Pricing & Quote Calculator:** Auto-fills print time, filament weight, printer wattage, and part/clone count. Supports **27+ ISO 4217 currencies**, labor & machine wear, per-plate or per-part extra supplies, visual cost breakdown bar, quick margins (**25% / 40% / 60% / 80%**), marketplace fees (**Etsy, Amazon, eBay, TikTok Shop, Mercado Livre, Shopee**), plus **PDF/HTML quotes** and **CSV export**.



- **Closed-Loop Photo Diagnosis & Calibration:** Upload a photo of a printed part for AI defect diagnosis, apply temp-tower/flow/retraction calibrations directly to your filament preset, and track print ratings over time.
- **Automatic Post-Slice G-code Auditor:** Scans sliced G-code for ultra-short layers, retraction spikes, outer wall speed variance, and flow peaks — and auto-calibrates time estimates for your printer.
- **23 Languages & Native Light/Dark Mode:** Instant language switcher matching all 23 OrcaSlicer languages, plus Light and Dark themes.
- **Private & Low Risk:** Your API keys, bench memory, and pricing settings stay local on your machine, with one-click SHA-256 JSON backup and restore.



## Settings

Open **File → Plugins → Orca AI Optimizer Pro → Configuration** to choose your AI provider (**Gemini, ChatGPT, or Qwen**), preferred UI language, and sidebar mode, or fine-tune post-slice G-code audit thresholds under **Orca AI Telemetry & G-code Auditor**.





## Getting started

1. Subscribe to **Orca AI Optimizer Pro** and activate it under **File → Plugins** in OrcaSlicer 2.5+.
2. Load any 3D model on the plate and open the **Orca AI Optimizer Pro** sidebar.
3. Click **Physics Engine Only** for instant offline optimization (or add an AI key in **Configuration** for full AI refinement), and switch to **Pricing** anytime to price your plate.

*Requirements: OrcaSlicer 2.5.0 or later with Plugins enabled. FDM printing.*

## Feedback & Ideas

Have a suggestion, feature request, or language improvement? **Leave a comment below** — community feedback directly shapes the next update!
