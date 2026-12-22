# Changelog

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
