# PhotoCull Roadmap · Full-Workflow Photography Ecosystem & PhotoCull Family Master Plan

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

> **Read-Only Roadmap Portal**  
> This repository is an **official read-only architecture and roadmap hub** (Issues, Wiki, and Projects are disabled; the default branch is protected; external pull requests are not accepted; updates are published exclusively by the project owner). It contains **public planning and architectural documentation only** — no proprietary source code, internal scoring thresholds, or installable binaries.  
> Architecture baseline: revised `2026-12-29` · Last synchronized: `2026-12-29`

This master plan is deliberately structured in **two distinct sections**:
1. **Part I · Full-Workflow Photography Ecosystem**: Connects the complete loop — pre-shoot planning, on-set & desktop culling/darkroom editing, standalone physical spectral film processing, and final output — designed to fit individual photographers, micro-studios, and full crews alike.
2. **Part II · Dedicated Spotlight — The PhotoCull Family**: Focuses exclusively on the **independently maintained parallel culling product lines** (**`PhotoCullRE`** vs **`PhotoCullGeRE` & `PhotoCullGeRE Studio`**), their three-tier power/hardware boundaries, and wave-by-wave engineering roadmaps.

---

## Deep-Dive Documentation Index

| Section | Focus | English Document |
| :---: | :--- | :--- |
| **Part I** | **Full-Workflow Photography Ecosystem Plan** (Pre-shoot planning → Culling & editing → Spectral film darkroom → Public protocols & chronicle) | [`docs/en/01-full-workflow-ecosystem.md`](docs/en/01-full-workflow-ecosystem.md) |
| **Part II** | **PhotoCull Family Master Plan** (`PhotoCullRE` vs `PhotoCullGeRE` & `PhotoCullGeRE Studio` three-tier power architecture & roadmaps) | [`docs/en/02-photocull-family.md`](docs/en/02-photocull-family.md) |
| **Part III** | **Cross-Platform Contracts, Engineering Invariants & Streamlined Repo Matrix** (`Schema 2` handoff, `Protocol v1.1+` isolation & 5-repo public topology) | [`docs/en/03-interop-and-principles.md`](docs/en/03-interop-and-principles.md) |
| **Part IV** | **Full-Node Development Chronicle & Architectural Thinking (`M0 – M6`)** (Every major milestone, pivot, and decision rationale since `2026-11-10`) | [`docs/en/04-chronicle-and-decisions.md`](docs/en/04-chronicle-and-decisions.md) |

---

## Part I · Full-Workflow Photography Ecosystem

Built for individual photographers, micro-studios, and commercial shoots alike, the companion projects are separated into four loosely coupled stages. Every tool runs independently and connects on demand via open file contracts or isolated local protocols:

```mermaid
flowchart LR
    P1["1. Pre-Shoot Planning & On-Set<br/>portrait-guidance<br/>(Offline 4-Lang Web)"]
    P2["2. Core Culling & Digital Darkroom<br/>PhotoCull Family<br/>(Mobile / Low-Power Desktop / NVIDIA Workstation)"]
    P3["3. Physical Spectral Film Lab<br/>GeRE-Film 2.0<br/>(GPLv3 Isolated Process · Mac + Win Only)"]
    P4["4. Output<br/>Social Share / Offline Reports / 16-bit Files /<br/>Capture One · Lightroom Bridge"]

    P1 -- ".plan.json shot grouping" --> P2
    P2 -- "OS Native Open / Protocol v1.1+" --> P3
    P2 -- "XMP / Link / Finals & Reports" --> P4
    P3 -- "Prints / Roll Strips / Light Table" --> P4
```

| Workflow Stage | Project | Platform & Form Factor | Current Status | Scope & Near-Term Plan |
| :--- | :--- | :--- | :---: | :--- |
| **1. Pre-Shoot Planning** | **[`portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance)** | Cross-platform zero-dependency offline Web app (Python stdlib, 4 languages) | Public `0.4.0` complete | Manages talent profiles, moodboards, pose library, shot lists, studio floor plans with beam angles & 15° relative geometry, 3D camera preview, schedules, lighting ratio estimates, and PDF call sheets; exports `.plan.json` for shot-by-shot grouping with PhotoCull results. Planned: **T15 Profoto catalog**, **T16 Sekonic L-858D import** |
| **2. Core Culling & Darkroom** | **PhotoCull Family** *(see Part II below)* | Mobile (iPad/iPhone/Android) + Low-Power Dual-OS Laptops + High-Power Win NVIDIA Workstations | Active across 3 tiers | Handles high-volume burst culling, focus/eye inspection, optional AI editorial critique, darkroom adjustments, and export across three hardware-specialized lines |
| **3. Spectral Film Lab** | **`GeRE-Film 2.0`** *(upcoming public)* | **macOS (Apple Silicon Metal) & Windows 11 (CUDA) only**, standalone native window *(mobile discontinued)* | `2.0.0-beta` export ready | Standalone **GPL-3.0-or-later** physical silver-halide film & print darkroom powered by `spektrafilm`; `<50 ms` cold boot, Modern mode, Classic 13 true film formats, and 1:1 Light Table; 100% source/process isolated from proprietary apps. Pending Windows hardware sign-off |
| **4. Open Specs & Chronicle** | **[PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(this hub)* | Public roadmap, [Protocol v1.1+](docs/protocols/protocol-v1.1.md) & [Master Changelog](changelog/CHANGELOG.md) | Actively maintained | Unifies master architecture, cross-device contracts, and `M0 – M6` engineering chronicle (retired doc hubs merged & archived) |

> Read the full ecosystem plan in [`docs/en/01-full-workflow-ecosystem.md`](docs/en/01-full-workflow-ecosystem.md).

---

## Part II · Dedicated Spotlight: The PhotoCull Family (`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`)

### Architectural Separation Statement

Although **`PhotoCullRE`** (RE Desktop) and **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** (the GeRE family) grew from a shared early culling prototype and continue to share open cross-device contracts, they are formally established as **fully independent parallel projects — codebases and product tracks will not be merged**. Cross-device flow is strictly **one-way from mobile (`PhotoCullGeRE`) downstream into two distinct desktop power tiers**; `PhotoCullRE` does not retain outbound output back to mobile:

```mermaid
flowchart TD
    M["Portable Mobile Tier · 3W–15W<br/>PhotoCullGeRE<br/>iPadOS / iPhone Pro + Android<br/>(Shared Safe Rust Core · Zero-Write OTG)"]
    L["Low-Power Dual-OS Desktop Tier · ≤ 140W<br/>PhotoCullRE (Independent Parallel Project)<br/>Windows + macOS Thin-and-Light Laptops<br/>(Low Memory Peak · Battery Life · Capture One Link)"]
    H["High-Power NVIDIA Workstation Tier · > 140W<br/>PhotoCullGeRE Studio<br/>Windows 11 Only · RTX 4080 / 5070 Ti+<br/>(≥ 16GB VRAM · TensorRT + Local VLM + 60MP CUDA)"]

    M -- "Schema 2 Handoff (cull-handoff.json)<br/>One-Way Downstream · No RE-to-Mobile Export" --> L
    M -- "Schema 2 Handoff + Shared Rust Core<br/>(Wave W2.0 Unified Handoff)" --> H
```

### Three-Tier Comparison & Roadmap Snapshot

| Dimension | **`PhotoCullGeRE`** (Mobile) | **`PhotoCullRE`** (Independent Low-Power Desktop) | **`PhotoCullGeRE Studio`** (High-Power Desktop) |
| :--- | :--- | :--- | :--- |
| **Target Platforms** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`, `16 KB` aligned) | **Windows + macOS** | **Windows 11 (`x86_64`) ONLY** *(macOS Studio discontinued)* |
| **Power & Hardware Envelope** | **`3W – 15W`** mobile SoCs (`≥ 8GB RAM` / iPad `≥ 6GB`) | **Total system power `≤ 140W`** laptops & USB-C PD creator notebooks (**no dGPU required**) | **Total system power `> 140W` (`350W–1000W+`)**; **`RTX 4080` / `RTX 5070 Ti` or higher** (`≥ 16 GB VRAM`) |
| **Signature Strength** | On-set USB-C `DCIM` zero-write rapid culling, 4-source official VLM editorial critique, 5 scene quantity modes & `1:1` eye loupe | Tight-memory, quiet, battery-friendly portable desktop culling, streaming tiled export, WebGL2 darkroom & **Capture One Link** | Full-stack NVIDIA GPU-assisted heavy culling: `nvJPEG` + `TensorRT-RTX` multi-stream optics/semantics + `16GB+` offline local VLM + 60MP 16-bit fused CUDA masters |
| **Current Verified Status** | **Live / Public Beta**: Android `v0.9.1-rc1` live; iPad/iPhone `v0.9.0-rc1` targeting `2026-12-31` TestFlight | **Prototype Verification**: B4 preview/streaming export & Capture One Link offline suites passing; native Win, GPU window & live catalog tests pending | **Milestone Wrap / In Review**: `W1.2` offline verification & GPLv3 AST isolation green (pending RTX 4090 hardware sign-off); `W2.0/W2.5` NVIDIA spec under cross-review |
| **Next Roadmap Waves** | 1. iOS/iPadOS `v0.9.2`: 9-tier auto Apple Silicon routing + 10-item cross-platform parity + Apple Vision Local Strict Engine 2.0;<br/>2. Android `Wave A3`: SDK 35 + foldable hinge awareness | **`RE-LP-1 – RE-LP-7` Low-Power Specialization**: strip heavy Windows CUDA bloat, isolated config paths, AC/Battery & EcoQoS throttling, real RSS memory gate, zero full-RAW decode during culling, 0 fps idle iGPU | 1. **`Wave W2.0`**: CUDA 12.8 cleanup + shared Windows Rust core + `nvImageCodec` + `TensorRT-RTX` 4-model cascade (`SigLIP-2`) + mobile handoff parity;<br/>2. **`Wave W2.5`**: 16GB VRAM time-slicing + offline local VLM sidecar;<br/>3. **`Wave W3.0`**: dual-monitor 10-bit client loupe, multi-card DIT & tethered live culling |

> Read the complete family roadmap in [`docs/en/02-photocull-family.md`](docs/en/02-photocull-family.md).

---

## Part III · Full-Node Development Chronicle & Core Thinking (`M0 – M6`)

Every architectural boundary here came from real shoots and real-device lessons since `2026-11-10` — including candid reversals when earlier assumptions failed reality. Below is the complete 8-node progression and the **thinking behind every major change**:

| Node & Dates | Key Milestone | Engineering Thinking & Trade-Offs |
| :---: | :--- | :--- |
| **`M0`**<br/>`11-10 – 11-22` | `Photo-cull-RE` origin (`v1.2 – Pre-A`), proprietary transition & GPLv3 film plugin split (`1.0-beta`) | Local optics filter objective flaws before spending AI tokens on blurry frames; GPLv3 `spektrafilm` required process isolation early; camera originals are irreplaceable, anchoring sidecar-only writes and trash-only deletion |
| **`M1`**<br/>`11-23 – 11-29` | Apple Silicon `S0–S3` heterogeneous engine, pure silver-halide film, `DCIM` zero-write & CIE `L*` 18% gray darkroom | Hardcoding high-spec concurrency breaks 8GB M1 machines; luma-guided chroma NR + pure silver grain eliminates high-ISO color blotches; tinted UI chrome biases white-balance perception |
| **`M2`**<br/>`12-02` | Windows 11 + NVIDIA CUDA foundation, P/E-core scheduling & Edge WebView2 host | macOS unified-memory patterns cannot be pasted onto Windows dGPU machines; dedicated VRAM and hybrid cores needed native primitives alongside clean CPU fallback |
| **`M3`**<br/>`12-06` | 9 fused NVRTC CUDA kernels, 960px concurrent YuNet, Classic 13 true formats & 3 audit rounds | Single-pass fused kernels eliminate repeated 60MP VRAM round-trips and match cross-platform color; true millimeter film dimensions + linear ProPhoto framing yield physical film fidelity instead of flat filters |
| **`M4`**<br/>`12-07 – 12-09` | `GeRE-Film 2.0` full plugin detachment (`49.3 ms` cold boot, `200.8×` faster), 3-stage tank & 1:1 Light Table | Trapping a GPLv3 film lab inside a culling host slowed startup and forced unwanted coupling; standalone launch with optional loose IPC unlocked both UX speed and legal clarity |
| **`M4.5`**<br/>`12-20 – 12-23` | Mobile film plugin retired, `GeRE-Film.app` slimmed `68%`, `Schema 2` handoff & frozen contract forged *(during brief merge exploration)* | Heavy spectral simulation does not belong on thermally constrained phones; even though the 12-23 merge idea was reversed 5 days later, it produced the frozen `gere-contract-v1.json`, streaming `content_id`, and `101`-tier half-point display that now power zero-coupling interop |
| **`M5`**<br/>`12-23 – 12-27` | 3-layer safe Rust optical core (zero-`mmap` / strip capping / `16 KB`), mobile `v0.9.0-rc1` real-device loop | One safe Rust core solved JVM GC stalls, 8GB peak RAM, and bit-exact cross-device parity simultaneously; refused stretched phone layouts on iPad in favor of LightTable Studio; real-device iCloud DNG stalls & full 256GB iPhones forced 2-step lightweight fetch, 4-tier storage guards & `24/48/72h` auto-cleanup |
| **`M6`**<br/>`12-28 – 12-29` | Parallel RE/GeRE independence + `140W` 3-tier power split (macOS Studio retired), Android `v0.9.1-rc1` live, iPhone `v0.9.2` Local Strict 2.0 spec, one-way mobile-to-desktop flow & 5-repo consolidation | Splitting desktops by `140W` power envelope rather than OS keeps laptops lean while unleashing `RTX 4080/5070 Ti+` GPUs; dropping RE-to-mobile output eliminates circular coupling; auto hardware routing + native ANE replace manual RAM toggles and weak CPU heuristics; consolidating 14 repos into 5 eliminates drift and 404s |

> Full node chronicle and 10 Architectural Decision Records (`ADR-01 – ADR-10`): [`docs/en/04-chronicle-and-decisions.md`](docs/en/04-chronicle-and-decisions.md); full chronological log: [`changelog/CHANGELOG.md`](changelog/CHANGELOG.md).

---

## Streamlined Public Repository Directory (Zero Drift · Zero Dead Links)

To eliminate multi-repo drift and dead links, the public footprint consolidates into the clean active hubs below (merged and retired legacy repos have been privatized and archived):

| Repository | Role | Visibility | License / Status |
| :--- | :--- | :---: | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(this repo)* | Read-only 5-language master roadmap, [open protocol](docs/protocols/protocol-v1.1.md) & [full-node chronicle](changelog/CHANGELOG.md) | Public (Read-Only) | Docs CC BY 4.0 · **Active** |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | `PhotoCullGeRE` mobile beta portal, [GitHub Pages showcase](https://hastin-moe.github.io/PhotoCull-GeRE/), privacy policy & signed Android APK | Public | Proprietary / Docs CC BY 4.0 · **Public Beta** |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | `PhotoCullRE` independent low-power dual-OS (`≤140W`) desktop concept, architecture & verification showcase | Public | Proprietary (docs only) · **Active** |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | `PhotoCullGeRE Studio` Windows 11-only (`>140W` · `RTX 4080 / 5070 Ti+`) public docs & benchmarks | Public | Proprietary · **Active** |
| **`GeRE-Film`** *(upcoming public release)* | `GeRE-Film 2.0` standalone physical spectral film darkroom (Mac Metal + Win CUDA, strictly GPLv3-isolated) | Upcoming Public | **GPL-3.0-or-later** · `2.0.0-beta` ready |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | Standalone offline 4-language pre-shoot portrait planning, floor-plan & lighting-ratio workbench | Public | Companion Tool · `0.4.0` |

> **Archives & Private Repos**: Merged/retired repositories (`GeRE-Studio`, `GeRE-Changelog`, etc.) and proprietary core source repositories are private/archived. The only public read-only historical archives kept online are [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) (retained publicly for GPLv3 compliance) and [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide) (early Pre-A provenance) — see [`docs/en/03-interop-and-principles.md`](docs/en/03-interop-and-principles.md), [`仓库说明.md`](仓库说明.md), and [`LICENSE.md`](LICENSE.md).
