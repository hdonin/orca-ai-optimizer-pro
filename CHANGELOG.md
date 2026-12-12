# Changelog — Orca AI Optimizer Pro

## v2.2.0 (2026-12-12)
- **High-Speed CoreXY & FlashForge Creator 5 Pro Fix (Thanks `@Viper61x23`!):**
  - Added automatic FlashForge Creator 5 Pro / high-speed CoreXY kinematics detection and safe CoreXY fallback.
  - Removed forced `1000–1500 mm/s²` acceleration clamping on modern CoreXY printers that caused print-time inflation.
  - Seeded active `process_snapshot` speed parameters when `inherits == ""` so custom profiles preserve their real baseline speeds.
- **Pressure Advance & Adaptive PA Advisor:**
  - Added full Pressure Advance (`enable_pressure_advance` / `pressure_advance`) recommendation guidance and `CalibrationInterpreter` support.
- **Rust `orjson` Acceleration:**
  - Added `orjson` (`_jloads` / `_jdumps` with automatic stdlib fallback) for ~10× faster session persistence, WebView messaging, and AI payload serialization while maintaining 100% SHA-256 compatibility with `v2.1.x` memory bundles.
- **Local AI & UI Polish:**
  - Fixed Local AI (Ollama / LM Studio) dark-mode CSS contrast and added `OLLAMA_ORIGINS=*` WebView CORS guidance.
  - Fixed English i18n active-parameters badge formatting.
