# Orca AI Optimizer Pro (v2.3.3)

Automatically optimizes your print settings for every 3D model inside **OrcaSlicer 2.5+** using an offline 3D geometry physics engine and optional Multi-AI advisors (**Google Gemini**, **OpenAI ChatGPT**, **Alibaba Qwen**, **Anthropic Claude**, **xAI Grok**, and **Local AI via Ollama, Custom OpenAI-Compatible Proxies (GitHub Copilot CLI `:3001`, OpenRouter, LiteLLM) / LM Studio**), while strictly respecting your printer's real hardware limits.

## Highlights

- **100% Offline Physics Engine**: Reads your printer's real speed, acceleration, and max volumetric flow limits and tunes 80+ slicing parameters in milliseconds.
- **Post-Slice G-Code Auditor**: Inspects real sliced G-code for cooling, peak flow, and retraction spikes, auto-calibrates time estimates, and compares Before vs. After gains.
- **3 Instant Print Scenarios**: Switch between *Fast*, *Balanced*, and *Ultra Quality*, lock individual parameters, and save custom 1-click recipes.
- **Filament Doctor, Photo Defect Diagnosis & Marketplace Pricing**: Diagnose print defects, apply 1-click symptom fixes, calculate multi-currency print costs, and export PDF/CSV quotes.
- **23 Languages & Responsive Dock UI**: Adapts cleanly to narrow and wide OrcaSlicer docks with full keyboard accessibility.
- **Minimal Dependency Footprint**: Requires only `numpy` (uses Python's built-in `json` module with payload size and recursion guards).

## Installation

Install directly from **Orca Cloud** inside OrcaSlicer 2.5+, or place `orca_ai_optimizer_pro_any.py` into your OrcaSlicer plugins directory.

## License

MIT License — © SevenLabs 3D (`@sevenlabs3d`).

---

☕ **Enjoying SevenLabs 3D plugins?** Support ongoing free updates and new tools on [Ko-fi](https://ko-fi.com/sevenlabs3d).
