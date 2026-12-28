# Orca AI Optimizer Pro (v2.4.0)

Automatically optimizes your print settings for every 3D model inside **OrcaSlicer 2.5+** using a clean **Full Auto** workflow backed by an offline 3D geometry physics engine and optional Multi-AI advisors (**Google Gemini**, **OpenAI ChatGPT**, **Alibaba Qwen**, **Anthropic Claude**, **xAI Grok**, **Local AI via Ollama / `llama.cpp` / LM Studio**, and **Custom OpenAI-Compatible Proxies** like GitHub Copilot CLI `:3001`, OpenRouter, and LiteLLM) — while strictly respecting your printer's real nozzle, filament, and hardware limits.

## Highlights

- **Minimalist Full Auto UX (New in v2.4.0)**: Start with a clean **Full Auto Mode** card right at the top showing your live printer, nozzle diameter (`Ø mm`), filament, plate geometry, and IQS score — with all advanced sections neatly collapsed by default and a 1-click **Expand All / Minimal View** toggle.
- **100% Offline Physics Engine**: Reads your printer's real nozzle size, speed, acceleration, and max volumetric flow limits directly from OrcaSlicer and tunes 80+ slicing parameters in milliseconds.
- **Post-Slice G-Code Auditor**: Inspects real sliced G-code for cooling, peak flow, and retraction spikes, auto-calibrates time estimates, and compares Before vs. After gains.
- **3 Instant Print Scenarios & Recipes**: Switch between *Fast*, *Balanced*, and *Ultra Quality*, lock individual parameters, and save custom 1-click recipes.
- **Filament Doctor, Photo Defect Diagnosis & Marketplace Pricing**: Diagnose print defects, apply 1-click symptom fixes, calculate multi-currency print costs, and export PDF/CSV quotes.
- **Complete 23-Language UI & Responsive Dark/Light Dock**: Adapts cleanly to narrow and wide OrcaSlicer docks with full 23-language localization.
- **Minimal Dependency Footprint**: Requires only `numpy` (uses Python's built-in `json` module with payload size and recursion guards).

## Installation

Install directly from **Orca Cloud** inside OrcaSlicer 2.5+, or place `orca_ai_optimizer_pro_any.py` into your OrcaSlicer plugins directory.

## License

MIT License — © SevenLabs 3D (`@sevenlabs3d`).

---

☕ **Enjoying SevenLabs 3D plugins?** Support ongoing free updates and new tools on [Ko-fi](https://ko-fi.com/sevenlabs3d).
