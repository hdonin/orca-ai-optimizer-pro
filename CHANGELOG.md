# Changelog

## [2.4.0] - 2026-12-28

### Added
- **Minimalist Full Auto Hero Card at Top:** Placed the primary **Full Auto Mode** action right at the top of the Optimize tab with compact secondary controls for Physics-Only (offline) and AI-Only runs.
- **Live Plate & Nozzle Snapshot Strip:** Displays live OrcaSlicer printer name, detected nozzle diameter (`Ø mm`), active filament(s), plate geometry summary, and clickable IQS score badge right in the header card.
- **Collapsible Accordions (Collapsed by Default):** Wrapped Plate Diagnostics & Machine Limits, Engineering Mode / Quick Intents / XY Tolerance, and Optional Instructions / Recipes / Budgets in clean `<details>` accordions with live status badges and a persistent **Expand All / Minimal View** toggle.
- **Top-Positioned Results Card:** Optimization results now render immediately below the Full Auto card without scrolling past collapsed sections.

### Improved
- **Complete 23-Language UI Localization:** Translated all new Minimalist UX labels, Quick Intents, Quick Start steps, X-Ray, Apply button, and disk-profile checkbox across all 23 supported languages (eliminating leftover English strings in non-English locales).
- **Lighter Footprint:** Reduced single-file plugin size to `967.22 KiB` (well below Orca Cloud's 1 MiB limit) while preserving 100% of v2.3.3 features.

## [2.3.3] - 2026-12-27

### Added
- **Dedicated Custom OpenAI-Compatible / Proxy Provider (`custom`):** Native support for OpenAI-compatible proxies and gateways including GitHub Copilot CLI proxy (`http://localhost:3001/v1`), OpenRouter, LiteLLM, DeepSeek, Groq, vLLM, and LAN/HTTPS endpoints.
- **1-Click GitHub Copilot CLI Preset (`:3001`):** Pre-fills `http://localhost:3001/v1` and switches straight to the Custom OpenAI / Proxy provider with `auto` model routing.
- **Optional API Key Support:** Blank API keys are fully supported for local proxies (omitting the `Authorization` header when empty) while still sending `Bearer <key>` when configured.

### Fixed
- **Automatic `/v1` Endpoint Normalization:** Bare base URLs such as `http://localhost:3001/v1` or `http://localhost:3001` now automatically resolve to `/v1/chat/completions` for inference and `/v1/models` for model discovery (fixing a duplicate `/v1/v1/models` bug in the Test & Load Models probe).
- **Separate Saved Endpoint URLs:** Local Ollama/llama.cpp URLs and Custom Proxy URLs are now stored independently so switching providers never overwrites your custom endpoint.

## [2.3.2] - 2026-12-25
### Security Hardening & Dependency Simplification
- **Removed `orjson` Dependency**: Migrated all JSON serialization and deserialization to Python's built-in `json` library with NumPy-safe encoding, eliminating exposure to unpatched third-party JSON vulnerabilities while reducing external dependencies to `numpy` only.
- **Input Safety Guards**: Added a 20 MiB payload size cap and recursion-depth protection when parsing external AI responses, imported profiles, and session backups.

## [2.3.1] - 2026-12-21
### UI Accessibility & Responsive Dock Layout (Community Contribution by [@tazhis](https://github.com/tazhis) — PR #1)
- **Narrow Dock Responsive Layout**: Controls, grids, filament doctor inputs, and extra-supply rows now stack cleanly at narrow dock widths (`<= 660px`, `<= 520px`, `<= 460px`, `<= 405px`) and expand into multi-column grids on wider viewports (`>= 850px`).
- **Scrollable Wide Tables & Compact Object Cards**: Wrapped wide diff and marketplace pricing tables in horizontal `.table-scroll` containers so action buttons are never pushed out of view, and converted the plate objects table (`#objTable`) into stacked cards with `data-caption` labels on narrow docks.
- **Keyboard Accessibility & Focus Contrast**: Added keyboard navigation (`Tab`, `Enter`, `Space`), `role="button"`, and live `aria-pressed` synchronization for mode and tolerance pills, plus high-visibility `:focus-visible` outlines and automatic scroll-to-top on tab switch.
- **Config UI & Theme Polish**: Improved responsive wrapping and dark-mode contrast in the Configuration panel (`CONFIG_UI_HTML`), English status line handling in `updateKeyStatus()`, and dynamic language refresh for object table captions and calibration/outcome buttons.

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
