# Part II · PhotoCull Family Master Plan (`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`)

[Overview](../../README.en.md) · [Part I Full Ecosystem](01-full-workflow-ecosystem.md) · **Part II PhotoCull Family** · [Part III Interop & Principles](03-interop-and-principles.md) · [Part IV Development Chronicle](04-chronicle-and-decisions.md)

> Baseline: revised `2026-12-29` · Focuses exclusively on the **PhotoCull culling family**, isolating its parallel project boundaries, one-way mobile-to-desktop direction, three-tier power envelope, and per-line engineering roadmaps.

---

## 1. Core Architectural Decision: Parallel Independence × `140W` Power Stratification × One-Way Mobile Fan-Out

1. **Independent Parallel Tracks & One-Way Flow**:
   - **`PhotoCullRE`** and **`PhotoCullGeRE` / `PhotoCullGeRE Studio`** share a common early culling heritage and open interchange contracts, but are formally **independent parallel projects with no planned codebase or product merge**;
   - **One-Way Cross-Device Flow (`2026-12-29`)**: Cross-device handoff flows strictly **downstream from portable mobile (`PhotoCullGeRE`) into the two desktop power tiers (`≤ 140W` `PhotoCullRE` and `> 140W` `PhotoCullGeRE Studio`)**. Starting with the next development wave, **`PhotoCullRE` does not retain outbound output or export-format compatibility obligations toward mobile**, eliminating circular coupling between independent projects;
   - The legacy macOS `GeRE-Studio` baseline is **archived read-only**; **macOS support for `PhotoCullGeRE Studio` is discontinued**. macOS desktop culling is served exclusively by the independent low-power dual-OS project **`PhotoCullRE`**.
2. **Three-Tier Power & Hardware Boundary Matrix**:

| Tier | Product | OS Coverage | Power Envelope & Hardware Baseline | Compute Foundation | Core Philosophy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Portable Mobile** | **`PhotoCullGeRE`** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`) | **`3W – 15W`** mobile SoCs (iPhone/Android `≥ 8GB RAM`, iPad `≥ 6GB RAM`; iPhone Pro USB 3 `10Gbps` local-only protection) | Shared safe Rust optical core + mobile hardware decode / Apple Vision ANE + 4-source official cloud VLM | Instant on-set culling, 100% zero-write `DCIM` card safety, darkroom touch review & desktop handoff |
| **Low-Power Dual-OS Desktop** *(Independent)* | **`PhotoCullRE`** | **Windows + macOS** | **Total system power `≤ 140W`** laptops (MacBook Air/Pro, Windows iGPU ultrabooks, `65W–140W` USB-C PD creator notebooks — **no dGPU required**) | Low-power OS media engines (ImageIO / Vision ANE / WIC / lightweight CPU SIMD) + streaming tiled export + on-demand WebGL2 | Minimal RAM peak, silent battery endurance, portable editing & Capture One Link integration |
| **High-Power NVIDIA Desktop** | **`PhotoCullGeRE Studio`** | **Windows 11 (`x86_64`) ONLY** | **Total system power `> 140W`** (`350W – 1000W+` workstations); **anchored on `RTX 4080` / `RTX 5070 Ti` or higher (`≥ 16 GB VRAM`)** | `CUDA 12.8/12.9` + shared Rust core + `nvImageCodec` + `TensorRT-RTX` multi-stream models + `16GB+` local `FP8` VLM + 60MP fused NVRTC | Full-stack NVIDIA GPU-assisted high-throughput culling & 16-bit linear ProPhoto mastering |

---

## 2. Mobile Tier: `PhotoCullGeRE` Roadmap

### 1. Verified Baseline (Android `v0.9.1-rc1` Live · Apple `v0.9.0-rc1` Targeting `2026-12-31` TestFlight)

- **Shared Safe Rust Optical Core**: Single-handle, zero-`mmap` embedded full-preview extraction across `.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF` with authoritative vertical EXIF resolution; `16 KB` kernel page alignment for modern Android flagships and strip-based peak-memory capping.
- **CIE `L*` Zero-Color-Cast Darkroom UX**:
  - **Android**: Darkroom × Photomator dual-page redesign, 5 scene quantity modes (`9-Grid` / dynamic `10–21` Travel Log / `30` Feature Set / Custom / Full Review), 5-class adaptive window layout engine (narrow, portrait, phone landscape, foldable square, tablet), OPPO/vivo OTG guidance, and Google Pixel `DCIM/Camera/RAW/` cross-folder pairing;
  - **iPadOS & iPhone**: Single-screen dual-pane Darkroom Workbench, 3-mode LightTable Studio (Contact Grid / Borderless Loupe / Synced 2-Up Burst Compare), live `1:1` eye optical slice, bezel thumb-scrub rating bar, and iPhone Pro local-NVMe one-handed mode.
- **Quality-First AI Critique & Exif Provenance Guard**: Direct HTTPS to **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** (hardware-encrypted keys, zero middlemen), pre-cull subjective expectations, dual-currency cost estimates + anonymous weekly API ledger, two-stage zero-decode camera Exif guard, and a top-level **Review Mode (Exported Folders)** for zero-elimination re-evaluation of GeRE-family exports.
- **Lifecycle Management**: Configurable `24 / 48 / 72h` auto-cleanup, 4-level storage safety guard, zero-re-read multi-session merging, and per-card split `Schema 2` desktop handoff export.

### 2. Upcoming Mobile Waves

| Wave | Platforms | Planned Deliverables | Status |
| :---: | :---: | :--- | :---: |
| **`v0.9.2` (iOS/iPadOS Parity & Local Engine 2.0)** | iPhone Pro + iPadOS | 1. **9-Tier Fully Automatic Apple Silicon Routing**: remove manual memory switches; auto-tune workers, cache & 4-layer dynamic governors (Low Power Mode, Thermal, Jetsam, USB bandwidth) per hardware model;<br/>2. **10-Item Cross-Platform Parity**: sync Android `v0.9.1` 5-mode quantity selector, B+C darkroom flow & recipe express launch, phone landscape layout, portrait sub-genres & SDR/HDR display switch;<br/>3. **Local Strict Engine 2.0**: harness Apple Neural Engine `Vision + CoreImage` to eliminate blink/background-focus blind spots with physically anchored multi-axis scoring, semantic graph clustering diversity selection, and 5-language offline optical remarks *(offline native benchmark verified)* | **Spec Finalized, Implementation Pending** |
| **`Wave A3` (Next-Gen Android)** | Android Phones / Foldables / Tablets | 1. Upgrade to `compileSdk / targetSdk = 35` for native Android 15/16/17 Edge-to-Edge & freeform scaling;<br/>2. Integrate Jetpack `WindowManager` `FoldingFeature` hinge avoidance and seamless Samsung DeX resizing;<br/>3. Expand international sharing integrations (Google Photos / Lightroom Mobile / Quick Share) | **Planned** |

---

## 3. Low-Power Dual-OS Desktop Tier: `PhotoCullRE` (Independent Parallel Project)

### 1. Current Baseline (Prototype Verification)

- Public showcase: [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) (archived early Pre-A prototype: [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)).
- Offline verification completed for single-port local gateway, streaming tiled 16-bit TIFF export (major peak-RAM reduction), bounded preview cache with drag frame coalescing, mobile `Schema 2` `cull-handoff.json` importer, and macOS **Capture One Link** read-only checks/progress/resume (native Windows, live GPU windows, and real Capture One catalog writes remain pending hardware sign-off).

### 2. Seven `≤ 140W` Mobile Laptop Specialization Targets (`RE-LP-1 – RE-LP-7`)

| ID | Optimization Target | Engineering Value for `≤ 140W` Systems | Status |
| :---: | :--- | :--- | :---: |
| **`RE-LP-1`** | **Remove Heavy Windows CUDA & Legacy Film Dependencies** | Shed multi-GB NVIDIA CUDA & unused scientific packages for lean non-dGPU laptop distribution (CPU AVX2 / lightweight cross-vendor iGPU paths) | **Scoped & Handed Off** |
| **`RE-LP-2`** | **Isolated Config & Lock Directories** | Align Windows and macOS config isolation so `PhotoCullRE` and `PhotoCullGeRE Studio` coexist on the same PC with zero directory collision | **Scoped & Handed Off** |
| **`RE-LP-3`** | **Power-Aware (AC vs. Battery), Thermal & EcoQoS Scheduling** | Detect unplugged battery mode, power-saver, and thermal pressure using Windows `EcoQoS` & macOS `QoS` to keep thin-and-light laptops cool and silent | **Scoped & Handed Off** |
| **`RE-LP-4`** | **Closed-Loop Real Physical Memory Gate (`8GB / 16GB` Caps)** | Feedback-control concurrency against real OS physical memory footprint so `8GB / 16GB` notebooks avoid swap thrashing alongside Capture One | **Scoped & Handed Off** |
| **`RE-LP-5`** | **Zero Full-RAW Software Decode During Culling** | Restrict initial culling to zero-`mmap` embedded preview extraction and hardware DCT downsampling to cut per-photo CPU energy; reserve full RAW decode for editing/export | **Scoped & Handed Off** |
| **`RE-LP-6`** | **0 fps Idle iGPU WebGL2 Rendering** | Enforce strict dirty-flag single-frame rendering so static review wakes neither CPU nor iGPU | **Scoped & Handed Off** |
| **`RE-LP-7`** | **Low-Power Energy Benchmark & Non-dGPU Windows Sign-Off** | Establish quantitative CPU-ms-per-photo, idle wake, and iGPU-only end-to-end acceptance gates | **Planned** |

---

## 4. High-Power NVIDIA Desktop Tier: `PhotoCullGeRE Studio` Roadmap

### 1. Why `RTX 4080` / `RTX 5070 Ti` (`≥ 16 GB VRAM`) & `CUDA 12.8/12.9`

`16 GB` of high-bandwidth dedicated VRAM (Ada `sm_89` / Blackwell `sm_120`) and `300W+` sustained thermal headroom represent the exact threshold where multi-stream optical/semantic inference, a 7B local multimodal VLM, and 60MP 16-bit linear ProPhoto framebuffers can run without WDDM PCIe paging stalls — while `RTX 4090 (24GB)` and `RTX 5090 (32GB)` scale further to higher stream concurrency and `14B–32B` local models. The stack standardizes on the **`CUDA 12.8 / 12.9` compatibility track** for stable dual-generation Ada + Blackwell coverage.

### 2. Planned `16 GB` VRAM Time-Slicing State Machine

To prevent overlapping stages from breaching `16 GB`, a central `VRAMStateController` enforces explicit draining and free-VRAM fences between pipeline phases:

```mermaid
stateDiagram-v2
    [*] --> IDLE: Startup Baseline (OS Desktop + WebView2)
    IDLE --> STAGE1_TENSOR_CULL: Full-Batch GPU Tensor Culling (nvImageCodec + TensorRT-RTX)
    STAGE1_TENSOR_CULL --> STAGE1_DRAIN: Release Batch Buffers & Inference Streams
    STAGE1_DRAIN --> STAGE2_LOCAL_VLM: Free VRAM Verified -> Load Local Offline VLM Sidecar
    STAGE1_DRAIN --> IDLE: Cloud 4-Source API or Optics+Semantics Output
    STAGE2_LOCAL_VLM --> STAGE2_DRAIN: Critique Complete / Enter Edit -> Unload VLM
    STAGE2_DRAIN --> IDLE
    IDLE --> STAGE3_DARKROOM_60MP: 60MP 16-bit Linear ProPhoto Fused NVRTC Darkroom & Export
    STAGE3_DARKROOM_60MP --> IDLE
```

### 3. Wave-by-Wave Roadmap (`W1.2 → W2.0 → W2.5 → W3.0`)

| Wave | Milestone Goal | Core Technical Scope | Status |
| :---: | :--- | :--- | :---: |
| **`Milestone W1.2`** | **Day 3 Benchmark Wrap & Compliance Base** | Dual-metric benchmark (micro-kernel vs. full local culling pipeline), 9 fused NVRTC CUDA export kernels, repo-wide static AST zero-GPLv3 gate, graceful CPU fallback on non-NVIDIA PCs, RTX 4080/5070 Ti+ GPU tiering & unified `PhotoCullGeRE Studio` branding | **Offline Green; Pending RTX 4090 Hardware Receipt** |
| **`Wave W2.0`** | **Mobile Parity + Full NVIDIA GPU Culling Pipeline** | 1. Clean Windows stack on `CUDA 12.8/12.9`;<br/>2. Build shared Windows safe Rust core (`gere_core.dll`) for bit-exact strict-mode parity with mobile and ultra-fast RAW preview extraction;<br/>3. `nvImageCodec` (`GPU_HYBRID`) zero-copy handoff into a single fused CUDA orient/resize/metrics kernel (eliminating RAW double-rotation);<br/>4. On-demand `TensorRT for RTX` 4-model cascade (face detection + eye openness/iris sharpness + foreground saliency anti-background-grab + `SigLIP-2` multilingual semantic match & deduplication);<br/>5. Port mobile `Schema 2` one-way inbound handoff hub, 5 scene quantity modes, half-point display, Exif guard & Review Mode | **Technical Spec v1.0 Under Cross-Review** |
| **`Wave W2.5`** | **Offline Local VLM Sidecar (Zero Cloud · Zero Token Cost · NDA Air-Gap)** | 1. Zero GB-scale weights in installer; Settings recommends VRAM-matched downloads (7B quantized for 16GB, 14B/32B for 24–32GB);<br/>2. MIT-licensed native CUDA sidecar bound via Win32 Job Objects so VRAM is reclaimed 100% within 1s if the host exits unexpectedly;<br/>3. `VRAMStateController` enforcement with graceful fallback prompts for zero-marginal-cost critiques across 10,000+ frame events | **Technical Spec v1.0 Under Cross-Review** |
| **`Wave W3.0`** | **Workstation-Exclusive Studio Capabilities** | 1. **Dual-Monitor 10-bit Calibrated Client Loupe** & full ICC soft proofing;<br/>2. **Multi-Reader Concurrent DIT Ingest Station** (simultaneous copy, checksum, fingerprint, rapid cull, dual backup & hard-linked video routing);<br/>3. **Tethered Hot-Folder Live Culling** (sub-second `1:1` eye slice & blink alerts on shutter release);<br/>4. **Multi-Cam Clock Sync**, cross-session person search & unattended overnight batch render queues | **Planned** |
