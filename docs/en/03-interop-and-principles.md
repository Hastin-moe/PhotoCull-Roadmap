# Part III · Cross-Platform Contracts, Engineering Invariants & Repository Matrix

[Overview](../../README.en.md) · [Part I Full Ecosystem](01-full-workflow-ecosystem.md) · [Part II PhotoCull Family](02-photocull-family.md) · **Part III Interop & Principles** · [Part IV Development Chronicle](04-chronicle-and-decisions.md)

> Baseline: revised `2026-12-29` · Explains how independent repositories interoperate cleanly with **zero source coupling**, alongside the non-negotiable engineering invariants shared across the entire ecosystem.

---

## 1. Four Public Interoperability Contracts

Even though `PhotoCullRE`, `PhotoCullGeRE` / `Studio`, `GeRE-Film 2.0`, and `portrait-guidance` maintain independent codebases and processes, real photography workflows flow cleanly across them:

| Integration Path | Contract / Data Format | Direction & Boundary | Practical Problem Solved |
| :--- | :--- | :--- | :--- |
| **1. Mobile → Dual Desktop Tier One-Way Handoff** | **`Schema 2` `cull-handoff.json`** (location-independent streaming `content_id` + on-demand per-member `member_sha256` for manual picks) | `PhotoCullGeRE` → `PhotoCullRE` *(one-way inbound; **no RE-to-mobile outbound output**)*;<br/>`PhotoCullGeRE` → `PhotoCullGeRE Studio` *(`Wave W2.0` shared-core handoff)* | On-set picks, rejects, and manual ratings transfer cleanly from mobile into either the low-power or high-power desktop tier when the same card is inserted, without touching originals or risking cross-card filename collisions |
| **2. GeRE-Family Export Review Mode** | **Read-Only GeRE Export Re-Evaluation** | `PhotoCullGeRE` (and same-family `Studio`) exports → Mobile Review Mode *(independent of `PhotoCullRE`)* | GeRE's own exported folders are hidden from routine culling and surfaced in top-level Mobile Review Mode for zero-elimination re-critique under new models or briefs |
| **3. Culling Host → Spectral Film Lab** | **OS Native File Open / Optional `Protocol v1.1+` Local Bridge** | `PhotoCullRE` / `PhotoCullGeRE Studio` → `GeRE-Film 2.0` | Passes local read-only file paths or unique `batch_id` handoff manifests with acknowledgements; separate processes, separate config directories, zero shared binaries or imports |
| **4. Pre-Shoot Plan → Shot-Grouped Culling** | **`.plan.json` Shot Timestamp Manifest** | `portrait-guidance` (`S8` Progress Board) → `PhotoCull` reports (Schema 1 & 2) | Automatically clusters rated photos into each planned shot by capture window and timezone so missing keepers are caught immediately |

> Cross-device scoring consistency: All lines anchor their shared baseline to the frozen `gere-contract-v1.json` specification. Human-facing UIs standardize on half-point display rounding (`display_score`) while preserving underlying decimal precision, XMP star mappings, and handoff payloads unchanged.

---

## 2. Four Non-Negotiable Engineering Invariants

### 1. 100% Zero-Write Camera Card (`DCIM`) Invariant
- Across phones, tablets, macOS, and Windows, whenever source media resides on a camera storage card (path contains `DCIM` or volume root contains `DCIM/`), **zero bytes may ever be written to the card** by any entry point (culling, thumbnail cache, reports, `.xmp` sidecars, film test prints, or Capture One Link checks).
- All caches, logs, exports, and handoff packages redirect automatically to local host storage, validating both raw and symlink-resolved paths.
- Local phone/tablet gallery cleanup strictly uses OS-confirmed **30-day Recently Deleted / Trash**, never silent permanent erasure.

### 2. Strict GPLv3 Isolation
- All proprietary applications (`PhotoCullRE`, `PhotoCullGeRE`, `PhotoCullGeRE Studio`, `portrait-guidance`) and GPLv3 open-source projects (`GeRE-Film`, `GeRE-Film-Legacy`, `spektrafilm`) remain **100% isolated in separate repositories, processes, and installers** — zero cross-imports and zero combined packages.
- GPLv3 desktop distributions always bundle `LICENSE` and upstream spectral data notices, and Windows packages strictly exclude proprietary NVIDIA CUDA DLLs.

### 3. Local-First Privacy & Zero-Middleman Official APIs
- Local optical culling, burst grouping, darkroom rendering, and spectral film simulation run 100% offline with zero telemetry.
- When optional cloud AI critique is enabled, only downscaled preview images are sent directly to official HTTPS endpoints using the photographer's own keys (**Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** on mobile; mirrored on desktop alongside offline local VLMs) — no proxy markups and no mandatory accounts.

### 4. CIE `L*` Neutral Darkroom & True Hardware Adaptation
- Review stages strictly adhere to CIE `L*` neutral grays (pure black `#111111` and 18% reflectance calibration gray `#777777`) to protect white-balance judgment.
- No product hardcodes single-machine developer specs: every client dynamically scales concurrency, memory, VRAM, and thermals from `8GB` phones/ultrabooks and `16GB` iPads up to `RTX 4080 / 5070 Ti / 4090 / 5090` workstations.

---

## 3. Streamlined Ecosystem Repository Matrix (Zero Drift · Zero Dead Links)

To eliminate fragmentation, doc drift, and dead links, the public footprint consolidates into the active non-overlapping hubs below, while merged and retired repositories have been privatized and archived:

### Core Public Repositories

| Repository | Domain | Visibility | License | Role |
| :--- | :---: | :---: | :--- | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(this repo)* | Roadmap & Chronicle | Public (Read-Only) | Docs CC BY 4.0 | Single 5-language read-only master roadmap, [Protocol v1.1+](../protocols/protocol-v1.1.md) & [Master Changelog](../../changelog/CHANGELOG.md) |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | Portable Mobile | Public | Proprietary / Docs CC BY 4.0 | `PhotoCullGeRE` mobile beta portal, GitHub Pages showcase, privacy policy & signed Android APK |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | Low-Power Desktop | Public | Proprietary (docs only) | `PhotoCullRE` dual-OS (`≤140W`) low-power desktop concept, architecture & verification showcase |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | High-Power Desktop | Public | Proprietary | `PhotoCullGeRE Studio` Windows 11-only (`>140W` · `RTX 4080 / 5070 Ti+`) public docs & benchmarks |
| **`GeRE-Film`** *(upcoming public release)* | Spectral Film Lab | Upcoming Public | **GPL-3.0-or-later** | `GeRE-Film 2.0` standalone desktop physical spectral film darkroom (Mac Metal + Win CUDA, strictly GPLv3-isolated) |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | Pre-Shoot Plan | Public | Companion Tool | Offline 4-language portrait shoot planner (`0.4.0`) |

### Privatized & Public Read-Only Archive Notes

- **Merged / Retired Private Archives (unlinked publicly)**: `GeRE-Studio` (legacy macOS Studio baseline; macOS Studio discontinued), `GeRE-Changelog` (consolidated into this repo), `GeRE-Studio-Core` (retired macOS source), and active proprietary core source repositories.
- **Public Read-Only Historical Archives**: Only [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) (legacy 1.0 plugin preserved publicly for GPLv3 compliance) and [`Hastin-moe/Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide) (early `Pre-A` prototype provenance).
