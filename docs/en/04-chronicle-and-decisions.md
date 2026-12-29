# Part IV · Full-Node Development Chronicle & Architectural Thinking (`M0 – M6`)

[Overview](../../README.en.md) · [Part I Full Ecosystem](01-full-workflow-ecosystem.md) · [Part II PhotoCull Family](02-photocull-family.md) · [Part III Interop & Principles](03-interop-and-principles.md) · **Part IV Development Chronicle**

> Span: `2026-11-10` (`M0` origin) through `2026-12-29` (`M6` finalized topology)  
> This chapter records not only what shipped at each milestone, but **why every major architectural change, pivot, and reversal happened** — including real-device failures that exposed paper-design blind spots and forced cleaner boundaries.

---

## 1. Chronological Evolution Timeline

```mermaid
flowchart LR
    M0["M0 · 11-10~11-22<br/>Photo-cull-RE Origin<br/>Proprietary & Film Split"]
    M1["M1 · 11-23~11-29<br/>Apple Silicon Engine<br/>Pure Silver & 18% Gray"]
    M2["M2 · 12-02<br/>Windows + CUDA<br/>Porting Foundation"]
    M3["M3 · 12-06<br/>9 Fused NVRTC Kernels<br/>Classic 13 Formats & Audits"]
    M4["M4 · 12-07~12-09<br/>GeRE-Film 2.0 Detached<br/>49.3ms Boot & Light Table"]
    M45["M4.5 · 12-20~12-23<br/>Desktop-Only Film<br/>Contracts & Brief Merge Try"]
    M5["M5 · 12-23~12-27<br/>Safe Rust Core & Mobile<br/>Dual-Flagship Real Loop"]
    M6["M6 · 12-28~12-29<br/>Parallel Split × 140W Tiers<br/>One-Way Flow & 5-Repo Plan"]

    M0 --> M1 --> M2 --> M3 --> M4 --> M45 --> M5 --> M6
```

---

## 2. Node-by-Node Chronicle & Decision Thinking

### `[M0 · 2026-11-10 – 11-22]` `Photo-cull-RE` Origin: Two-Stage Culling, Proprietary Boundary & First Split

- **What Changed**:
  - Evolved from `v1.2` to `Pre-A`, building local culling + optional multi-model AI critique + keyboard review bench + XMP ratings/labels + RAW/JPEG paired organization + 3D LUT editing + `AI<YYMMDD-HHMM>-<seq>` unified numbering;
  - Transitioned to proprietary software at `Pre-A`, opened a public documentation/protocol repo, and split the built-in film tab into an independent GPLv3 plugin (`1.0-beta`).
- **Thinking & Trade-Offs**:
  1. **Why separate local technical scoring from AI aesthetic scoring**: Real shoots need objective defects (missed focus, blinks, redundant bursts) pruned first. Feeding full cards raw to cloud VLMs wastes money and invites models to praise soft shots. Capping local technical scores and reserving top tiers for AI/human judgment established the family's core philosophy from day one.
  2. **Why decouple the film module early**: Physical spectral simulation relies on GPLv3 `spektrafilm`; embedding it inside a proprietary host creates license contamination. Process-level isolation became a permanent invariant.
  3. **Why enforce read-only originals from the start**: Irreplaceable client and personal frames justify sidecar-only writes and trash-only deletion without exception.

---

### `[M1 · 2026-11-23 – 11-29]` Apple Silicon Heterogeneous Engine, Pure Silver Film & Neutral Darkroom

- **What Changed**:
  - Built `S0` (8GB M1) through `S3` (Max/Ultra) dynamic hardware tiers and a single-port gateway (`2.17×–2.68×` faster card culling; Sony α1 II `196×50MP` `.ARW` in `9.07 s`);
  - Shipped `<10 ms` 1440P embedded preview and a 4-stage pure silver-halide pipeline (`-68.2%` chroma noise on 50MP `.ARW`);
  - Launched WebGL2 `RGBA16F` editing, 100% zero-write `DCIM` card protection, zero-copy companion video archiving, 5-language UI (1,114 keys), and early `Pre-A-GeRE-G2`.
- **Thinking & Trade-Offs**:
  1. **Why baseline on 8GB M1 instead of high-end dev hardware**: Hardcoding high worker counts triggers swap thrashing and OOM crashes on 8GB laptops; hardware profiles must be probed dynamically.
  2. **Why rebuild silver-halide grain**: Naive grain overlays amplify high-ISO color blotches. Pairing luma-guided edge-preserving chroma NR with chroma-free silver grain achieved true film texture.
  3. **Why enforce CIE `L*` neutral gray**: Any cool-blue or warm-brown UI chrome skews white-balance perception via chromatic adaptation, cementing pure black `#111111` and 18% gray `#777777`.

---

### `[M2 · 2026-12-02]` Windows 11 + NVIDIA CUDA Porting Foundation

- **What Changed**:
  - Built Windows host compatibility with hybrid P/E-core affinity, volume-level `DCIM` zero-write guards, Edge WebView2 native windows, and a standalone CUDA runtime without requiring full CUDA Toolkit installation;
  - Benchmarked 913 multi-camera originals (`23.49 GB`) and 60.4MP `.DNG` CUDA export on `i9-13900KF + RTX 4090`, plus unified GPU film abstraction (`4.22 s` for 60.4MP spectral export).
- **Thinking & Trade-Offs**:
  - **Why not blindly port macOS patterns**: macOS leans on unified memory and Apple frameworks; high-end Windows PCs lean on dedicated VRAM and hybrid cores. Respecting native primitives while keeping clean CPU fallback on non-NVIDIA machines proved essential.

---

### `[M3 · 2026-12-06]` 9 Fused NVRTC CUDA Kernels, Classic 13 Formats & Three Audit Rounds

- **What Changed**:
  - Rewrote separate GPU color passes into 9 single-pass fused NVRTC CUDA C kernels matching CPU/Metal at `94–148 dB` PSNR; upgraded to 960px dynamic concurrent CUDA YuNet;
  - Shipped **Classic 13 true film formats** (135 half/full/XPan, 120 `645`–`6×17`, 4×5 & 8×10 sheet holders) and a 4-strip Light Table, followed by three end-to-end audits fixing 15 safety, concurrency, and CJK font issues.
- **Thinking & Trade-Offs**:
  1. **Why fuse kernels**: Repeatedly round-tripping 60MP 16-bit buffers through VRAM bottlenecks memory bandwidth and risks banding; single-pass fusion unlocked sub-150 ms exports with cross-platform color fidelity.
  2. **Why pass real physical film dimensions**: Grain scale and visual character depend directly on negative area; passing real millimeters and cropping losslessly in linear ProPhoto makes Classic mode physical rather than cosmetic.

---

### `[M4 · 2026-12-07 – 12-09]` Initial Family Unification & `GeRE-Film 2.0` 10× Standalone Detachment

- **What Changed**:
  - Unified naming across family repos and detached `GeRE-Film` into a completely standalone desktop app: a zero-heavy-import stdlib launcher cut cold boot from `9,890.2 ms` to **`49.3 ms` (`200.8×` faster)** alongside resident GPU singletons, a 3-stage bounded tank (`< 250 MB` on 8GB M1), a 1:1 square Light Table, and 5-language repository standards.
- **Thinking & Trade-Offs**:
  - **Why fully detach `GeRE-Film` from culling plugins**: Hosting a GPLv3 film lab inside a culling app slowed startup and forced users who only wanted film processing to install a heavy host. Standalone launch with optional loose IPC cleanly solved both usability and licensing.

---

### `[M4.5 · 2026-12-20 – 12-23]` Desktop-Only Film, Cross-Device Contracts & Brief Merge Exploration

- **What Changed**:
  - **Retired mobile film plugin plans**: scoped `GeRE-Film` strictly to macOS + Windows with a native `pywebview` window and `68%` lossless macOS app slimming (`347.3 MB`);
  - Briefly explored merging desktop work under RE while transitioning GeRE to mobile — directly producing the ecosystem's foundational cross-device assets: **frozen `gere-contract-v1.json`**, **location-independent streaming `content_id`**, **on-demand `member_sha256`**, **`Schema 2` `cull-handoff.json`**, and **`101`-tier half-point `display_score`**.
- **Thinking & Trade-Offs**:
  1. **Why drop mobile spectral film**: Heavy spectral physics on thermally limited phones is slow and hot; keeping mobile focused on fast culling and desktops focused on finishing/film respects real hardware physics.
  2. **Candid retrospective on the 12-23 merge idea**: Although reversed 5 days later (`12-28`) once the diverging desktop power envelopes became unmistakable, that exploration forged the exact mathematical contracts and collision-proof handoff format that now let independent apps interoperate seamlessly.

---

### `[M5 · 2026-12-23 – 12-27]` 3-Layer Safe Rust Core & Dual-Flagship Mobile Loop

- **What Changed**:
  - Split the shared safe Rust core into 3 layers (pure algorithm + Apple `XCFramework` + Android `16 KB` page-aligned `.so`), delivering zero-`mmap` RAW preview extraction, `Wave R1` 16-row strip rotation/resizing (`-57%` 61MP peak RAM), and `prev_sim` streaming finalization (`-98.04%` FFI payload, `32.9×` faster);
  - Closed `PhotoCullGeRE v0.9.0-rc1` across Apple Universal and signed zero-risk-permission Android, validated on Xiaomi 14 Ultra, iPad Pro M4, and full 256GB iPhone storage scenarios, with 4-source direct official AI, dual-currency weekly API ledgers, zero-re-read multi-session merging, `24/48/72h` auto-cleanup, and dual-mode export.
- **Thinking & Trade-Offs**:
  1. **Why unify mobile optics in safe Rust**: Pure JVM runs suffered GC pauses on 50MP streams and risked cross-platform score drift; a single `panic="unwind"` Rust core delivered speed, memory safety, and `0.0000` parity simultaneously.
  2. **Why refuse stretched phone UIs on iPad**: Real testing on 11"/13" iPads proved stretched phone wizards waste canvas; iPadOS earned its own LightTable Studio with a live `1:1` eye slice and bezel thumb scrub bar.
  3. **How real hardware forced hardening**: Unloaded iCloud `.DNG` files stalling a 3,323-photo library triggered a 2-step lightweight iCloud lane + 15s timeout; tight 256GB iPhone headroom drove 4-tier storage circuit breakers and `24/48/72h` cleanup; OEM sideload audits enforced zero high-risk permissions.

---

### `[M6 · 2026-12-28 – 12-29]` Final Topology: Parallel Independence, `140W` Power Split, One-Way Flow & 5-Repo Consolidation

- **What Changed**:
  1. **Parallel RE/GeRE independence + `140W` 3-tier power split**:
     - Discontinued macOS support for `PhotoCullGeRE Studio` (legacy Mac baseline archived);
     - **`PhotoCullGeRE`** (`3W–15W` mobile) shipped Android `v0.9.1-rc1` (5 scene quantity modes, camera Exif guard, 5-class adaptive windows, multi-OEM ROM/foldable support), scheduled Apple Universal TestFlight for `2026-12-31`, and finalized `v0.9.2` after iPhone 17 Pro testing (9-tier auto Apple Silicon routing + 10-item parity + Apple Vision ANE Local Strict Engine 2.0);
     - **`PhotoCullRE`** (`≤ 140W` independent dual-OS desktop) advanced Capture One Link and scoped `RE-LP-1 – RE-LP-7` low-power laptop specialization;
     - **`PhotoCullGeRE Studio`** (`> 140W` Windows 11-only · `RTX 4080 / 5070 Ti+`) wrapped `W1.2` (repo-wide AST zero-GPLv3 gate & dual-metric benchmarks) and submitted `W2.0 / W2.5` NVIDIA + 16GB VRAM time-sliced local VLM specs for cross-review.
  2. **One-way flow & universal output (`2026-12-29`)**:
     - Reframed Stage 4 from commercial-only delivery to universal **Output** serving individual photographers, micro-studios, and crews alike;
     - Established that **`PhotoCullRE` drops outbound mobile output starting next wave**, unifying cross-device handoff as **one-way mobile fan-out to both desktop power tiers**.
  3. **5-repo public consolidation & read-only master chronicle (`2026-12-29`)**:
     - Consolidated 14 scattered repositories down to **5 zero-overlap public mainline repos** and unified roadmap, contracts, and full-node chronicle thinking inside read-only `PhotoCull-Roadmap`.
- **Thinking & Trade-Offs**:
  1. **Why split desktops by `140W` power instead of OS**: A 65W Windows iGPU ultrabook and a 600W RTX 4090 workstation are fundamentally different machines. Forcing them into one line saddled laptops with 3.5GB CUDA bloat while handicapping workstations with narrow RAM ceilings. The `140W` boundary lets both excel without overlap.
  2. **Why eliminate RE-to-mobile outbound output**: Mutual format obligations between two independent parallel projects create circular coupling. One-way mobile-to-desktop fan-out is cleaner and matches how photographers actually move from field capture to desktop finishing.
  3. **Why replace manual RAM switches and weak CPU heuristics**: Users should never toggle "8GB / 16GB" manually or see invalid tiers on 12GB phones; real-photo tests also proved pure CPU sharpness cannot catch closed eyes or background-focus grabs, making native neural engines (Apple Vision ANE / TensorRT-RTX) mandatory for trustworthy offline culling.

---

## 3. Core Architectural Decision Records (ADR Summary)

| ID | Key Decision | Rejected Path | Final Choice | Core Thinking in One Line |
| :-: | :--- | :--- | :--- | :--- |
| **ADR-01** | Scoring Split | Raw all-card VLM or full 10-point local scores | Capped local technical score + AI/human aesthetic tier + half-point UI | Filter objective flaws free first so AI focuses only on real keepers |
| **ADR-02** | Film Form Factor | Embedded tab in host / mobile film plugin | Standalone GPLv3 desktop app (Mac + Win only) | Strict GPLv3 legal isolation plus `<50 ms` cold boot and full desktop GPU |
| **ADR-03** | Card Safety | Writing `.xmp` or caches onto camera cards | 100% zero-write `DCIM` + raw & symlink-resolved checks | Originals are irreplaceable; zero write risk is non-negotiable |
| **ADR-04** | Mobile Core | Separate JVM/Swift optical rewrites | Shared safe Rust core (zero-`mmap` + strip cap + `16 KB`) | One safe foundation solves GC stalls, 8GB peak RAM, and bit-exact parity |
| **ADR-05** | Tablet vs. Phone UX | Stretching phone wizard onto iPads | Phone dual-page darkroom × iPadOS LightTable Studio | Respect physical ergonomics instead of stretching layouts |
| **ADR-06** | AI Access Model | Paid proxy relay / mandatory login | Direct 4 official HTTPS APIs (BYOK) + desktop local VLM | Zero middleman markup or telemetry; desktop VRAM enables air-gapped zero-cost AI |
| **ADR-07** | Desktop Split Axis | Split by OS, or force-merge RE & GeRE | Parallel RE/GeRE + `140W` power boundary (macOS Studio retired) | Eliminates overlap so laptops stay lean and `RTX 4080/5070 Ti+` run unleashed |
| **ADR-08** | 16GB Local VLM | Keeping all stage models resident together | `VRAMStateController` 3-stage time-slicing + Win32 Job Objects | Prevents PCIe paging cliffs and orphaned VRAM leaks on 16GB cards |
| **ADR-09** | Cross-Device Flow | Bidirectional RE ↔ Mobile export anchors | One-way Mobile → Dual Desktop tiers; no RE-to-mobile output | Cuts circular coupling between independent projects and mirrors real field flow |
| **ADR-10** | Repo Governance | 14 fragmented docs, legacy & private repos | 5 zero-overlap public repos + unified read-only roadmap & chronicle | Eliminates doc drift, removes private 404 links, and preserves decision history |
