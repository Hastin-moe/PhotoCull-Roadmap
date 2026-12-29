# PhotoCull Roadmap · 풀 워크플로우 사진 생태계 & PhotoCull 패밀리 마스터 플랜

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

> **읽기 전용 로드맵 포털（Read-Only Portal）**  
> 이 저장소는 공개용 **읽기 전용 종합 기획 및 로드맵 허브**입니다（Issues / Wiki / Projects 비활성화, 기본 브랜치 보호 적용, 외부 PR 미수락, 프로젝트 소유자만 정기 동기화）. **공개 아키텍처 및 로드맵 문서만** 포함하며, 독점 소스 코드·내부 점수 임계값·실행 바이너리는 포함하지 않습니다.  
> 아키텍처 기준일: `2026-12-29` 개정 확정 · 최근 동기화: `2026-12-29`

이 마스터 플랜은 목적에 따라 명확히 구분해 볼 수 있도록 **「2부 분리 구성」**을 채택했습니다:
1. **Part I · 풀 워크플로우 사진 생태계**: 촬영 전 기획 → 현장·데스크톱 셀렉트 및 보정 → 독립형 물리 스펙트럼 필름 암실 → 출력 및 후반 연계까지의 전체 파이프라인（개인 포토그래퍼·소규모 스튜디오·팀 촬영 모두 동일하게 활용 가능）;
2. **Part II · 단독 집중 조명 — PhotoCull 핵심 패밀리**: **완전히 독립된 병렬 프로젝트**인 **`PhotoCullRE`**와 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`**의 3계층 소비전력·하드웨어 경계와 단계별 로드맵을 집중 해부합니다.

---

## 심층 기획 문서 안내

| 섹션 | 핵심 주제 | 한국어 문서 |
| :---: | :--- | :--- |
| **Part I** | **풀 워크플로우 사진 생태계 마스터 플랜**（촬영 전 기획 → 셀렉트·보정 → 물리 필름 암실 → 공개 프로토콜·연대기） | [`docs/ko/01-full-workflow-ecosystem.md`](docs/ko/01-full-workflow-ecosystem.md) |
| **Part II** | **PhotoCull 핵심 패밀리 단독 기획**（`PhotoCullRE` vs `PhotoCullGeRE` & `PhotoCullGeRE Studio` 3계층 전력 아키텍처 및 웨이브 계획） | [`docs/ko/02-photocull-family.md`](docs/ko/02-photocull-family.md) |
| **Part III** | **크로스 플랫폼 연동 규약 · 4대 엔지니어링 철칙 · 정선 저장소 매트릭스**（`Schema 2` 핸드오프, `Protocol v1.1+` 격리 및 5개 공개 주 저장소 구성） | [`docs/ko/03-interop-and-principles.md`](docs/ko/03-interop-and-principles.md) |
| **Part IV** | **전 노드 개발 연대기 및 아키텍처 사고 기록（`M0 – M6`）**（`2026-11-10` 이후 모든 주요 변경과 의사결정 배경 정리） | [`docs/ko/04-chronicle-and-decisions.md`](docs/ko/04-chronicle-and-decisions.md) |

---

## Part I · 풀 워크플로우 사진 생태계（Full-Workflow Ecosystem）

개인 포토그래퍼, 소규모 스튜디오부터 상업 촬영팀까지 폭넓은 실제 작업 흐름에 맞춰 전체 동반 프로젝트를 4개의 느슨하게 결합된 단계로 분리했습니다. 각 도구는 독립 설치·실행되며, 공개 파일 규격과 로컬 격리 프로토콜을 통해 필요할 때만 연결됩니다:

```mermaid
flowchart LR
    P1["1. 촬영 전 기획 및 현장 진행<br/>portrait-guidance<br/>(오프라인 4개국어 Web)"]
    P2["2. 핵심 셀렉트 & 디지털 암실<br/>PhotoCull 패밀리<br/>(모바일 / 저전력 노트북 / NVIDIA 워크스테이션)"]
    P3["3. 물리 스펙트럼 필름 암실<br/>GeRE-Film 2.0<br/>(GPLv3 독립 프로세스 · Mac + Win 전용)"]
    P4["4. 출력<br/>SNS 공유 / 오프라인 리포트 / 16-bit 결과물 /<br/>Capture One · Lightroom 연계"]

    P1 -- ".plan.json 컷별 분류" --> P2
    P2 -- "OS 기본 열기 / Protocol v1.1+" --> P3
    P2 -- "XMP / Link / 결과물·리포트" --> P4
    P3 -- "개별 컷 / 롤 스트립 / 라이트테이블" --> P4
```

| 워크플로우 단계 | 프로젝트명 | 플랫폼 및 형태 | 현재 상태 | 역할 범위 및 단기 계획 |
| :--- | :--- | :--- | :---: | :--- |
| **① 촬영 전 기획** | **[인물 촬영 기획 가이드](https://github.com/Hastin-moe/portrait-guidance)** (`portrait-guidance`) | 크로스 플랫폼 표준 라이브러리 오프라인 Web（중/영/일/한） | 공개 `0.4.0` 완료 | 모델 프로필, 무드보드, 포즈 라이브러리, 컷 리스트, 광속각·15° 상대각 평면도, 3D 카메라 프리뷰, 타임라인, 광비 추정, PDF 기획서 내보내기; `.plan.json`으로 셀렉트 결과를 컷별 자동 그룹화. 다음 계획: **T15 Profoto 조명 카탈로그**, **T16 Sekonic L-858D 측광 가져오기** |
| **② 핵심 셀렉트·보정** | **PhotoCull 패밀리** *(아래 Part II 참조)* | 모바일 + 저전력 듀얼 OS 노트북 + 고전력 Win NVIDIA 워크스테이션 | 3계층 병렬 진행 중 | 현장 카드 직결 고속 셀렉트부터 데스크톱 대용량 정밀 선별·보정·내보내기까지 담당하며 소비전력과 하드웨어에 따라 3계층으로 분화 |
| **③ 물리 스펙트럼 필름** | **`GeRE-Film 2.0`** *(공개 예정)* | **macOS (Apple Silicon Metal) + Windows 11 (CUDA) 전용**, 독립 네이티브 창 *(모바일 중단)* | `2.0.0-beta` 배포 준비 완료 | `spektrafilm` 기반 독립 오픈소스 물리 은염 필름 암실（**GPL-3.0-or-later**）. `<50 ms` 초고속 실행, Modern 모드, Classic 13종 실제 필름 포맷, 1:1 라이트테이블 지원. 독점 앱과 100% 격리. Windows 실기 검증 후 배포 진행 |
| **④ 공개 규격·연대기** | **[PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(본 허브 통합)* | 공개 로드맵 · [프로토콜 v1.1+](docs/protocols/protocol-v1.1.md) · [통합 로그](changelog/CHANGELOG.md) | 지속 운영 중 | 마스터 플랜, 크로스 디바이스 규약 및 `M0 – M6` 개발 사고 기록을 단일 창구로 통합（통합된 구 문서 저장소는 비공개 아카이브 전환） |

> 자세한 내용은 [`docs/ko/01-full-workflow-ecosystem.md`](docs/ko/01-full-workflow-ecosystem.md)를 참고하세요.

---

## Part II · 단독 집중 조명: PhotoCull 핵심 패밀리（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

### 아키텍처 독립 선언

**`PhotoCullRE`（RE 데스크톱 라인）**과 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`（GeRE 패밀리）**는 같은 초기 셀렉트 프로토타입 설계와 공개 크로스 플랫폼 규약에서 출발했지만, 현재는 **코드 저장소와 제품 라인을 통합하지 않는 완전히 독립된 병렬 프로젝트**로 확정되었습니다. 크로스 디바이스 흐름은 **모바일 계층（`PhotoCullGeRE`）에서 두 데스크톱 전력 계층으로 향하는 단방향 분기**로 일원화되며, `PhotoCullRE`는 모바일 대상 역방향 출력을 유지하지 않습니다:

```mermaid
flowchart TD
    M["휴대 모바일 계층 · 3W–15W<br/>PhotoCullGeRE<br/>iPadOS / iPhone Pro + Android<br/>(공유 안전 Rust 코어 · OTG 무쓰기 카드 보호)"]
    L["저전력 듀얼OS 데스크톱 계층 · ≤ 140W<br/>PhotoCullRE (독립 병렬 프로젝트)<br/>Windows + macOS 슬림 노트북<br/>(저메모리 피크 · 긴 배터리 · Capture One Link)"]
    H["고전력 NVIDIA 워크스테이션 계층 · > 140W<br/>PhotoCullGeRE Studio<br/>Windows 11 전용 · RTX 4080 / 5070 Ti+<br/>(≥ 16GB VRAM · TensorRT + 로컬 VLM + 60MP CUDA)"]

    M -- "Schema 2 핸드오프 (cull-handoff.json)<br/>단방향 인계 · RE는 모바일 출력 미유지" --> L
    M -- "Schema 2 핸드오프 + 동원 Rust 코어<br/>(Wave W2.0 동원 인계)" --> H
```

### 3계층 제품 핵심 포지션 및 로드맵 요약

| 항목 | **`PhotoCullGeRE`**（모바일） | **`PhotoCullRE`**（독립 저전력 데스크톱） | **`PhotoCullGeRE Studio`**（고전력 데스크톱） |
| :--- | :--- | :--- | :--- |
| **대상 OS** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`, `16 KB` 정렬) | **Windows + macOS 양 OS 지원** | **Windows 11 (`x86_64`) 전용** *(macOS 지원 종료)* |
| **전력·하드웨어 기준** | **`3W – 15W`** 모바일 SoC（`≥ 8GB RAM` / iPad `≥ 6GB`） | **시스템 총전력 `≤ 140W`** 노트북 / USB-C PD 크리에이터 노트북（**외장 GPU 불필요**） | **시스템 총전력 `> 140W`（`350W–1000W+`）**; **`RTX 4080` / `RTX 5070 Ti` 이상 GPU**（`≥ 16 GB VRAM`） |
| **핵심 강점** | 현장 USB-C `DCIM` 무쓰기 초고속 셀렉트, 4개 공식 VLM 비평, 5종 씬 수량 모드, `1:1` 눈동자 초점 검사 | 제한된 메모리·무소음·배터리 환경의 고효율 휴대 셀렉트, 스트리밍 분할 내보내기, WebGL2 보정 및 **Capture One Link** | NVIDIA 풀스택 GPU 보조 대용량 지능형 셀렉트: `nvJPEG` + `TensorRT-RTX` 멀티스트림 + `16GB+` 오프라인 로컬 VLM + 60MP 16-bit 융합 CUDA 마스터 |
| **현재 검증 상태** | **공개 베타 운영 중**: Android `v0.9.1-rc1` 출시 완료; iPad/iPhone `v0.9.0-rc1` `2026-12-31` TestFlight 예정 | **프로토타입 검증 중**: B4 프리뷰/분할 내보내기·Capture One Link 오프라인 회귀 통과; 네이티브 Win·실 GPU·실 카탈로그 실기 검증 대기 | **마일스톤 마감 / 교차 리뷰 중**: `W1.2` 오프라인 전체 통과 및 GPLv3 AST 격리 완료（RTX 4090 실기 확인 대기）; `W2.0/W2.5` NVIDIA 사양 교차 리뷰 중 |
| **다음 로드맵 단계** | ① iOS/iPadOS `v0.9.2`: 9단계 완전 자동 기기 라우팅 + 10항목 크로스 동기화 + Apple Vision 로컬 엄선 2.0;<br/>② Android `Wave A3`: SDK 35 + 폴더블 힌지 대응 | **`RE-LP-1 – RE-LP-7` 저전력 특화**: Windows 중량 CUDA 의존성 제거, 독립 설정 경로 격리, AC/배터리 및 EcoQoS 제어, 실제 RSS 메모리 게이트, 1차 셀렉트 풀 RAW 소프트웨어 디코딩 배제, 유휴 iGPU 0 fps | ① **`Wave W2.0`**: CUDA 12.8 정돈 + Windows 동원 Rust 코어 + `nvImageCodec` + `TensorRT-RTX` 4모델 연계（`SigLIP-2` 포함）+ 모바일 연동 동기화;<br/>② **`Wave W2.5`**: 16GB VRAM 시분할 제어 + 오프라인 로컬 VLM 사이드카;<br/>③ **`Wave W3.0`**: 듀얼 10-bit 클라이언트 모니터, 멀티 리더 DIT, 테더링 즉시 셀렉트 |

> 전체 비교와 상세 웨이브 계획은 [`docs/ko/02-photocull-family.md`](docs/ko/02-photocull-family.md)를 참고하세요.

---

## Part III · 전 노드 개발 연대기 및 핵심 사고 기록（`M0 – M6`）

모든 아키텍처 경계는 탁상공론이 아니라 `2026-11-10` 이후 실제 촬영과 실기 검증 속에서 가정을 뒤집고 경계를 다듬어 온 결과입니다. 아래 표는 8개 핵심 노드와 **각 변경 이면의 실제 엔지니어링 사고**를 요약합니다:

| 노드 및 기간 | 핵심 변화 | 당시의 사고와 의사결정 배경 |
| :---: | :--- | :--- |
| **`M0`**<br/>`11-10 – 11-22` | `Photo-cull-RE` 원점（`v1.2 – Pre-A`）, 독점 전환 및 GPLv3 필름 플러그인 분리（`1.0-beta`） | 로컬에서 명백한 실패 컷을 먼저 걸러 AI 토큰 낭비와 흐린 사진 과대평가를 방지; GPLv3 조기 프로세스 격리와 원본 불변 원칙 확립 |
| **`M1`**<br/>`11-23 – 11-29` | Apple Silicon `S0–S3` 이기종 재구축, 순은염 필름, `DCIM` 무쓰기 및 CIE `L*` 18% 회색 암실 | 최고사양 개발기 기준 고정 동시성은 8GB M1에서 붕괴하므로 동적 스케줄링 도입; 순은염 입자로 고감도 색노이즈 제거; 무편색 회색으로 화이트밸런스 왜곡 차단 |
| **`M2`**<br/>`12-02` | Windows 11 + NVIDIA CUDA 이식 기반, P/E 코어 스케줄링, Edge WebView2 호스트 | macOS 통합 메모리 방식을 그대로 옮기지 않고 전용 VRAM·하이브리드 코어를 네이티브 활용하되 비 NVIDIA PC용 CPU 폴백 유지 |
| **`M3`**<br/>`12-06` | 9종 단일 융합 NVRTC CUDA 커널, 960px 병렬 YuNet, Classic 13종 실제 포맷, 3차 감사 | 60MP 처리의 VRAM 왕복을 단일 융합 커널로 줄여 크로스 플랫폼 색 정밀도 일치; 실제 밀리미터 규격 + 리니어 크롭으로 물리적 필름 질감 구현 |
| **`M4`**<br/>`12-07 – 12-09` | `GeRE-Film 2.0` 완전 독립 자가실행（`49.3 ms`·`200.8×` 단축）, 3단계 현상 탱크, 1:1 라이트테이블 | 셀렉트 앱 플러그인 슬롯 기생은 부팅 지연과 결합도 증가를 유발하므로 완전 독립 앱으로 전환해 UX와 GPLv3 경계를 동시 개선 |
| **`M4.5`**<br/>`12-20 – 12-23` | 모바일 필름 계획 종료, `GeRE-Film.app` `68%` 경량화, `Schema 2` 규약 정립 *(단기 통합 탐색 포함)* | 모바일 발열 벽에 중량 스펙트럼 시뮬레이션을 얹는 것은 비합리적; 통합 구상은 5일 뒤 독립 병렬로 선회했으나 이 과정에서 동결 규약·`content_id`·101단계 반점 표시 자산이 확립됨 |
| **`M5`**<br/>`12-23 – 12-27` | 순수 안전 Rust 코어 3계층 분리（무 `mmap`/스트립 피크 억제/`16 KB`）, 모바일 `v0.9.0-rc1` 실기 검증 | 단일 Rust 코어로 JVM GC 지연·8GB 피크·3단 완전 일치를 일괄 해결; 아이패드에는 폰 UI 확대 대신 전용 LightTable Studio 설계; 실기 iCloud 정체와 256GB 압박에서 경량 가져오기·4단계 저장 보호·`24/48/72h` 자동 정리 도출 |
| **`M6`**<br/>`12-28 – 12-29` | RE/GeRE 독립 병렬 + `140W` 3계층 전력 분화（macOS Studio 종료）, Android `v0.9.1-rc1` 출시, iPhone `v0.9.2` 로컬 엄선 2.0 확정, 모바일 단방향 흐름 & 5저장소 정선 | OS가 아닌 `140W` 전력 기준 분화로 슬림북 저전력과 `RTX 4080/5070 Ti+` 풀가동을 동시 달성; RE의 모바일 출력 제거로 순환 결합 단절; 자동 기기 라우팅 + 네이티브 ANE로 전환하고 14개 분산 저장소를 5개 핵심 공개 저장소로 수렴 |

> 전체 노드 상세 기록 및 10대 아키텍처 의사결정표（`ADR-01 – ADR-10`）는 [`docs/ko/04-chronicle-and-decisions.md`](docs/ko/04-chronicle-and-decisions.md), 시간순 로그는 [`changelog/CHANGELOG.md`](changelog/CHANGELOG.md)를 참고하세요.

---

## 정선된 공개 GitHub 저장소 디렉터리（중복 제로 · 죽은 링크 제로）

다수 저장소 간 설명 불일치와 깨진 링크를 근절하기 위해 공개 창구를 아래 핵심 저장소로 수렴했습니다（통합·종료된 구 저장소는 비공개 및 아카이브 전환）：

| 저장소 | 역할 | 공개 여부 | 라이선스 / 상태 |
| :--- | :--- | :---: | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(본 저장소)* | 전체 생태계 및 PhotoCull 패밀리 5개국어 읽기 전용 로드맵 · [공개 규약](docs/protocols/protocol-v1.1.md) · [전 노드 연대기](changelog/CHANGELOG.md) | Public (읽기 전용) | 문서 CC BY 4.0 · **활성** |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | `PhotoCullGeRE` 모바일 베타 포털, [GitHub Pages 홍보 페이지](https://hastin-moe.github.io/PhotoCull-GeRE/), 개인정보처리방침 및 서명된 Android APK | Public | 독점 / 문서 CC BY 4.0 · **공개 베타** |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | `PhotoCullRE` 독립 병렬 저전력 듀얼 OS（`≤140W`）데스크톱 콘셉트 · 아키텍처 · 검증 전시 | Public | 독점（문서만 공개）· **활성** |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | `PhotoCullGeRE Studio` Windows 11 전용（`>140W` · `RTX 4080 / 5070 Ti+`）공개 문서 및 벤치마크 | Public | 독점 · **활성** |
| **`GeRE-Film`** *(양단 검증 후 공개 예정)* | `GeRE-Film 2.0` 독립형 물리 스펙트럼 필름 암실（Mac Metal + Win CUDA, GPLv3 엄격 격리） | 공개 예정 | **GPL-3.0-or-later** · `2.0.0-beta` 준비 완료 |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 독립 오프라인 4개국어 인물 촬영 기획 · 평면도 · 광비 도구 | Public | 동반 도구 · `0.4.0` |

> **아카이브 및 비공개 안내**: 통합·종료된 구 저장소（`GeRE-Studio`, `GeRE-Changelog` 등）와 독점 소스 저장소는 비공개/아카이브 처리되었습니다. 공개 유지되는 읽기 전용 아카이브는 [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（GPLv3 준수용）와 [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（초기 원형 이력）뿐이며 상세 내용은 [`docs/ko/03-interop-and-principles.md`](docs/ko/03-interop-and-principles.md), [`仓库说明.md`](仓库说明.md), [`LICENSE.md`](LICENSE.md)를 확인하세요.
