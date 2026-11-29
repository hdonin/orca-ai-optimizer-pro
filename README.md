&lt;div align=&quot;center&quot;&gt;
&lt;img src=&quot;orca_ia_optimizer.jpg&quot; alt=&quot;Orca AI Optimizer Pro Icon&quot; width=&quot;140&quot; style=&quot;border-radius: 24px;&quot; /&gt;
&lt;h1&gt;✨ Orca AI Optimizer Pro&lt;/h1&gt;
&lt;p&gt;&lt;strong&gt;Multi-AI (Google Gemini, OpenAI ChatGPT, Qwen) &amp; Offline 3D Physics Optimizer for OrcaSlicer 2.5+&lt;/strong&gt;&lt;/p&gt;
&lt;p&gt;Created by &lt;strong&gt;sevenlabs3d&lt;/strong&gt;&lt;/p&gt;

&lt;p&gt;
&lt;a href=&quot;https://www.google.com/search?q=https://cloud.orcaslicer.com/p/5ad6ec2107fe&quot;&gt;
&lt;img src=&quot;https://img.shields.io/badge/Orca%20Cloud-Install%20Plugin-10b981?style=for-the-badge&amp;logo=icloud&amp;logoColor=white&quot; alt=&quot;Install on Orca Cloud&quot; /&gt;
&lt;/a&gt;
&lt;img src=&quot;https://www.google.com/search?q=https://img.shields.io/badge/OrcaSlicer-2.5.0%2520%25E2%2580%2593%25202.5.3%252B-0f172a%3Fstyle%3Dfor-the-badge&quot; alt=&quot;OrcaSlicer 2.5+&quot; /&gt;
&lt;img src=&quot;https://www.google.com/search?q=https://img.shields.io/badge/Languages-EN%2520%257C%2520PT--BR%2520%257C%2520ES-059669%3Fstyle%3Dfor-the-badge&quot; alt=&quot;Multi-Language&quot; /&gt;
&lt;img src=&quot;https://www.google.com/search?q=https://img.shields.io/badge/Version-1.1.0-3b82f6%3Fstyle%3Dfor-the-badge&quot; alt=&quot;Version 1.1.0&quot; /&gt;
&lt;/p&gt;
&lt;/div&gt;

**Orca AI Optimizer Pro** is a native Python plugin for **OrcaSlicer 2.5+** that combines a zero-bias, vectorized **3D Mesh Physics Engine** (`NumPy` zero-copy) with **Multimodal AI** (**Google Gemini, OpenAI ChatGPT, and Qwen**).

Instead of applying generic one-size-fits-all profiles, it inspects 100% of your 3D triangles, renders a 3-view orthographic heatmap for the AI, respects your printer's real JSON hardware limits, and audits your sliced G-code in a closed loop.

## 🚀 Key Features

| Module | What It Does | 
| ----- | ----- | 
| **🔬 Zero-Bias 3D Morphology Engine (`NumPy` Zero-Copy)** | Reads `mesh.vertices()` and `mesh.triangles()` with world-space instance transforms (`instance.matrix() @ vol.matrix()`), classifies parts into 6 archetypes (prismatic mechanical, organic domes, thin shells, tapered spires, flat plaques, hybrid), and distinguishes **anchored bridges** from **true floating cantilevers**. | 
| **👁️ 3-View Orthographic Vision for AI** | Generates a 3-view PNG (`Front XZ · Side YZ · Top XY`) highlighting overhangs, bridges, and flat tops in `< 50 ms` so multimodal AI models literally see your part before tuning parameters. | 
| **⚙️ Real Machine JSON Limits & OrcaSlicer 2.5.3 Ready** | Reads exact XY/Z/E speed and acceleration ceilings via `full_config_value` and your printer's JSON inheritance chain — eliminating acceleration warnings and supporting OrcaSlicer 2.5+ parameters (`enable_arc_fitting` choice, `sparse_infill_smooth_factor`, `sparse_infill_strategy`, `staggered_inner_seams`, `hole_to_polyhole_twisted`). | 
| **🛡️ Closed-Loop Post-Slice G-code Audit (`psGCodePostProcess`)** | Automatically captures real print time, first-layer time, and filament weight after slicing, and scans the G-code for short layer times (`< 5s`), retraction density spikes, outer-wall speed variance (gloss banding), and volumetric flow peaks — with 1-click fixes. | 
| **⚡ 3-Scenario Comparator & XY Fit Assistant** | Compare **Fast · Balanced · Max Quality** side by side in 1 click, and dial in mechanical hole clearances (`+0.08 / +0.15 / +0.25 mm`) without trial and error. | 
| **🧪 Lab, Filament × Nozzle Safety & Photo Diagnosis** | Warns on abrasive/filled filaments (`CF/GF/Wood/Glow`) in small nozzles, tunes Silk sheen and TPU safety caps, diagnoses print defects from photos, and tracks filament print history with a CSS sparkline. | 
| **💰 Dedicated Pricing & Marketplace Calculator** | Auto-detects printer power consumption (Watts) by model & material, supports utility tariffs, depreciation, **labor time & hourly rate**, failure reserve, custom extra supplies (magnets, keyrings, packaging), and net-margin selling prices for Direct/PIX, Mercado Livre, Shopee, and TikTok Shop. | 
| **🌐 Multi-Language & Native Dark/Light UI** | Instant language switcher covering all **23 OrcaSlicer languages** (English, Português BR, Español, Français, Deutsch, Italiano, 中文, 日本語, 한국어, Русский, Polski, Čeština, Nederlands, Türkçe, Magyar, Українська, Svenska, Română, Tiếng Việt, ไทย, Bahasa Indonesia, Català), native OrcaSlicer Dark/Light theme, 3 uncluttered tabs (**Optimize · Pricing · Lab & System**), sticky Apply/Undo footer, and SHA-256 signed backup. | 

## 📦 Installation

### Option 1 — Orca Cloud Plugin Hub (Recommended · Auto-Updates)

1. Open [**Orca AI Optimizer Pro on Orca Cloud**](https://www.google.com/search?q=https://cloud.orcaslicer.com/p/5ad6ec2107fe) and click **Subscribe**.

2. In **OrcaSlicer 2.5+**, go to **File → Plugins**, click **Refresh**, and check **Activate**.

3. Accept the unified permission prompt (network access to AI APIs, local preset storage, and background threading).

### Option 2 — Local Installation

1. Download `orca_ai_optimizer_pro_any.py` from the latest [GitHub Release](https://www.google.com/search?q=https://github.com/hdonin/orca-ai-optimizer-pro/releases).

2. In **OrcaSlicer**, open **File → Plugins → Browse plugins ▾ → Install local plugin** and select `orca_ai_optimizer_pro_any.py`.

3. Check **Activate** and restart OrcaSlicer.

## ⚡ Quick Start

1. **Optional AI Setup:** Open **File → Plugins → Orca AI Optimizer Pro → Config** and paste an API key for **Google Gemini** (Free Tier supported), **OpenAI ChatGPT**, or **Qwen** — or use the plugin **100% offline** with the 3D Physics Engine.

2. **Sync & Optimize:** Load any 3D model onto the build plate, open the **✨ Orca AI Optimizer Pro** panel, and click **🚀 Full Flow** (or pick one of the **3 Instant Scenarios**).

3. **Slice & Closed-Loop Audit:** Click **Slice plate** in OrcaSlicer — the plugin automatically captures real G-code time/grams, calibrates your printer's time multiplier, and flags any thermal or retraction anomalies.

## 🛠️ Automated Releases (Orca Cloud OIDC)

Every GitHub Release tag (`v*.*.*`) automatically runs `.github/workflows/publish-orcacloud.yml`, validates Python syntax and the integrated self-test suite, and publishes the updated `orca_ai_optimizer_pro_any.py` directly to the Orca Cloud Plugin Hub.

## 📄 License & Author

Created and maintained by **sevenlabs3d** (`@sevenlabs3d` on Orca Cloud).
