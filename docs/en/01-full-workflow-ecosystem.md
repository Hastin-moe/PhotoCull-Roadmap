# Part I · Full-Workflow Photography Ecosystem Master Plan

[Overview](../../README.en.md) · **Part I Full Ecosystem** · [Part II PhotoCull Family](02-photocull-family.md) · [Part III Interop & Principles](03-interop-and-principles.md) · [Part IV Development Chronicle](04-chronicle-and-decisions.md)

> Baseline: revised `2026-12-29` · Scope: End-to-end companion toolset spanning pre-shoot planning, on-set rapid culling, desktop finishing, physical spectral film processing, and flexible output — built for individual photographers, micro-studios, and commercial shoots alike.

---

## 1. Design Vision: Purpose-Built Tools Over Monolithic Bloat

Real photography production crosses radically different hardware envelopes and team sizes — from solo hobbyists and micro-studios to commercial crews. Desktop preparation organizes studio floor plans, lighting ratios, and shot lists; on-set review demands safe, zero-write card culling on phones and tablets; desktop work splits between quiet `≤ 140W` travel laptops and `> 140W` RTX workstations handling heavy batches or 60MP 16-bit film simulations; and output flows effortlessly into social shares, offline review reports, 16-bit masters, or external finishing tools.

Rather than forcing every stage into one bloated monolith, the ecosystem separates into **four independent, loosely coupled stages** linked by open file schemas and isolated local protocols:

```mermaid
flowchart TD
    subgraph S1["Stage 1 · Pre-Shoot Planning & On-Set Management"]
        PG["portrait-guidance<br/>Models / Moodboards / Pose Library / Shot Lists / Floor Plan / 3D Cam / Lighting Ratio / Progress Board"]
    end

    subgraph S2["Stage 2 · Core Culling & Digital Darkroom (PhotoCull Family)"]
        MOB["PhotoCullGeRE (3W–15W Mobile)<br/>iPadOS / iPhone Pro + Android"]
        RE["PhotoCullRE (≤140W Low-Power Dual-OS)<br/>Windows + macOS Laptops"]
        STU["PhotoCullGeRE Studio (>140W NVIDIA)<br/>Windows 11 · RTX 4080 / 5070 Ti+"]
    end

    subgraph S3["Stage 3 · Standalone Spectral Film Lab (GPLv3 Isolated)"]
        FILM["GeRE-Film 2.0 (macOS + Windows Only)<br/>Modern Lab · Classic 13 Formats · 1:1 Light Table"]
    end

    subgraph S4["Stage 4 · Output & External Finishing"]
        EXT["Social Share & Albums / Offline Reports / 16-bit TIFF Finals /<br/>Capture One (Link) · Lightroom Classic (XMP)"]
    end

    PG -- "S8 exports .plan.json<br/>shot-window auto grouping" --> RE & STU
    MOB -- "Schema 2 cull-handoff.json<br/>one-way mobile-to-desktop fan-out" --> RE & STU
    RE & STU -. "OS Native Open / Optional Protocol v1.1+<br/>(Separate Process · Zero Source Coupling)" .-> FILM
    MOB --> EXT
    RE & STU --> EXT
    FILM --> EXT
```

---

## 2. Companion Projects: Roles & Roadmaps

### 1. Pre-Shoot Planning & On-Set Management: `portrait-guidance`

- **Role**: An offline portrait shoot planning workbench for studio and location photographers. Unifies model profiles and call times, annotated moodboards, a reusable pose library, scene-inheriting shot lists, a top-down studio floor plan with light beam cones and 15° relative angle snapping, a 20mm 3D camera preview, auto-buffered timelines, lighting-ratio estimation vs. metered readings (`EX`), an on-set progress board, and printable PDF shoot packets.
- **Technical Characteristics**:
  - 100% local offline execution with zero external CDNs or paid APIs; built strictly on Python's standard library and zero-build native ES modules;
  - Four UI languages (**Chinese / English / Japanese / Korean**), autosave with 80-step undo/redo and version snapshots;
  - Privacy by design: model contact info, rates, and agency terms are excluded from exported call sheets by default, and government ID fields are intentionally absent.
- **Bridge to Culling**: The on-set progress board (`S8`) exports `.plan.json` containing each shot's real capture timestamps and timezone. A bundled stdlib CLI utility groups `PhotoCull` reports (Schema 1 & Schema 2, including RAW+JPEG pairs) automatically by shot so missing keepers can be flagged immediately for reshoots.
- **Current Status & Roadmap**:
  - **Completed (`0.4.0` · [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance))**: Full S0–S9 and `EX` lighting-ratio loop complete; `.plan.json` grouping utility implemented.
  - **Planned Next**:
    1. **T15 · Profoto Catalog**: Expand the built-in lighting/modifier catalog (alongside Godox, Aputure, and Broncolor);
    2. **T16 · Sekonic L-858D Import**: Import real light-meter export files once verified sample formats are captured.
  - **Future Reserve**: Structured `cull_brief` handoff for AI culling prompts and client-facing simplified review sheets.

---

### 2. Core Culling & Digital Darkroom: The `PhotoCull` Family

Handles the highest-volume stage of photography production — filtering out missed focus, blinks, and redundant burst frames, applying photographer-defined shooting expectations, and preparing rated keepers for finishing.

- Spans **`PhotoCullRE`** (independent low-power dual-OS desktop) and **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** (mobile + Windows high-power NVIDIA workstation).
- Dedicated architectural deep dive: **[Part II · PhotoCull Family Master Plan](02-photocull-family.md)**.

---

### 3. Standalone Physical Spectral Film Darkroom: `GeRE-Film 2.0`

- **Role**: An independently launched desktop-only **physical silver-halide film and paper print darkroom**, licensed separately under **GPL-3.0-or-later** and powered by Andrea Volpato's datasheet-driven [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) simulation pipeline (negative exposure → chemical development → enlarger print → scan).
- **Platform Hard Boundary (Redefined `2026-12-23`)**:
  - **macOS (Apple Silicon `MLX Metal` + `CoreImage RAW`) and Windows 11 x64 (`CuPy CUDA` + `NVRTC`) only**, with tiled CPU fallback on both;
  - **Mobile film plugin/app plans are formally retired**: heavy spectral simulation remains strictly on desktops; mobile picks transfer to desktop first before film development.
- **Three Darkroom Modes & 10× Standalone Architecture**:
  1. **Modern Mode**: Single-frame rapid development, 8-stock contact sheet comparison, hold-to-compare A/B, exposure lock, and 1:1 inspection;
  2. **Classic Film Roll Mode**: **13 true film formats** (135 half-frame/full-frame/XPan, 120 `645` through `6×17`, large-format `4×5` & `8×10` double-sided holders) with lossless linear ProPhoto framing and real millimeter grain scaling, outputting individual prints, stitched full-roll strips (with a `64,000 px` JPEG guardrail), and 4-strip contact pages;
  3. **1:1 Square Light Table**: Smooth pan/zoom negative strips, grease-pencil `pick`/`reject` marks, in-place selective development, and archival contact-sheet export;
  4. **10× Standalone Engine**: `< 50 ms` stdlib cold boot, native `pywebview` desktop window, process-resident GPU kernels, and a 3-stage bounded pipeline keeping 8GB Apple M1 steady memory `< 250 MB`.
- **Current Status & Roadmap**:
  - **Completed (`2.0.0-beta` export ready)**: Standalone native window shipped; macOS `GeRE-Film.app` slimmed losslessly to `347.3 MB` (`127.7 MB` zip); full 5-language UI and GPLv3 isolation verified (Windows builds strictly exclude proprietary NVIDIA CUDA DLLs).
  - **Next Verification & Release Steps**:
    1. Native Windows 11 + NVIDIA RTX verification of CUDA rendering, Edge WebView2 window, and portable packaging;
    2. Manual macOS Finder open-with and physical camera-card zero-write verification;
    3. Public GitHub Releases rollout after dual-platform sign-off (legacy 1.0 plugin temporarily held in private archive `GeRE-Film-Legacy`, to be reopened when appropriate).

---

### 4. Output, Public Protocols & External Software Bridges

- **Flexible Output (Individuals · Micro-Studios · Crews)**:
  - **Personal & Fast Social Output**: Mobile one-tap dedicated albums, 8-channel sharing, and offline HTML/CSV visual reports let solo photographers finish right from a phone or tablet;
  - **Studio & External Finishing Bridges**: `PhotoCullRE` pairs with standalone **Capture One Link** for read-only catalog checks, previewed batch ratings, and undo; desktop lines emit non-destructive `.xmp` sidecars (RAW) and pixel-verified JPEG XMP for **Adobe Lightroom Classic / Bridge**, alongside 16-bit linear ProPhoto finals and offline HTML review packets.
- **Unified Public Documentation Infrastructure (Consolidated Here)**:
  - **[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** (CC BY 4.0 · this repo): Single read-only portal for the master roadmap, [public plugin specification (`Protocol v1.1+`)](../protocols/protocol-v1.1.md), [development chronicle & architectural thinking](04-chronicle-and-decisions.md), and [Master Changelog](../../changelog/CHANGELOG.md) (legacy doc hubs merged & archived).

---

## 3. Ecosystem Phase Schedule

| Phase | Horizon / Milestone | Key Ecosystem Objectives | Status |
| :---: | :--- | :--- | :---: |
| **Phase 1** | Completed Baseline (through `2026-12-28`) | Established RE/GeRE independent parallel tracks and 3-tier power architecture; launched `PhotoCullGeRE` Android `v0.9.1-rc1` & Pages showcase; completed `GeRE-Film 2.0-beta` macOS slimming & `PhotoCullGeRE Studio W1.2` offline wrap | **Completed** |
| **Phase 2** | Near-Term Delivery (`2026-12-31` – `2027 Q1`) | Launch `PhotoCullGeRE` Apple Universal TestFlight & ship `v0.9.2` Local Strict Engine 2.0; run `PhotoCullGeRE Studio` RTX 4090 hardware baseline & start `Wave W2.0`; execute `PhotoCullRE` `≤ 140W` specialization & live Capture One validation; finish `GeRE-Film 2.0` Windows hardware acceptance | **In Progress / Review** |
| **Phase 3** | Mid-to-Long-Term (`2027 Q1 – Q2`) | Deliver `PhotoCullGeRE Studio` `Wave W2.5` (16GB VRAM time-sliced local VLM) & `Wave W3.0` (dual-monitor 10-bit loupe / multi-card DIT / tethered live culling); Android `Wave A3` (SDK 35 + foldables); `portrait-guidance` Profoto catalog & L-858D import | **Planned** |
