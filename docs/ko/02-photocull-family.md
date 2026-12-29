# Part II · PhotoCull 핵심 패밀리 단독 기획（`PhotoCullRE` / `PhotoCullGeRE` / `PhotoCullGeRE Studio`）

[개요로 돌아가기](../../README.ko.md) · [Part I 전체 생태계](01-full-workflow-ecosystem.md) · **Part II PhotoCull 패밀리** · [Part III 연동 규약 및 철칙](03-interop-and-principles.md) · [Part IV 개발 연대기 및 사고 기록](04-chronicle-and-decisions.md)

> 기준일: `2026-12-29` 개정 확정 · 촬영 전 기획과 독립 필름 암실을 분리하고 **PhotoCull 핵심 셀렉트 패밀리**의 병렬 독립 구조, 모바일에서 두 데스크톱 계층으로 향하는 단방향 흐름, 3계층 소비전력 경계 및 라인별 로드맵을 집중 서술합니다.

---

## 1. 핵심 아키텍처 확정: 병렬 독립 × `140W` 소비전력 계층화 × 모바일 단방향 분기

1. **완전 독립 병렬 프로젝트 및 단방향 흐름 원칙**:
   - **`PhotoCullRE`**와 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`**는 동일한 초기 프로토타입 철학과 공개 데이터 규약을 공유하지만, **코드 저장소와 제품 라인을 합치지 않는 완전 독립 병렬 프로젝트**로 공식 확정되었습니다;
   - **크로스 디바이스 단방향 흐름 확정（`2026-12-29`）**: 크로스 디바이스 핸드오프는 **휴대 모바일（`PhotoCullGeRE`）에서 두 데스크톱 전력 계층（`≤ 140W` `PhotoCullRE` 및 `> 140W` `PhotoCullGeRE Studio`）으로 향하는 단방향 분기**로 일원화됩니다. 차기 개발부터 **`PhotoCullRE`는 모바일 대상 역방향 출력 및 내보내기 호환 의무를 유지하지 않으며**, 독립 프로젝트 간 순환 결합을 원천 해소합니다;
   - 구 macOS용 `GeRE-Studio` 전환 베이스라인은 **읽기 전용 역사 아카이브**로 봉인되었으며, **`PhotoCullGeRE Studio`의 macOS 지원은 종료**되었습니다. macOS 데스크톱 셀렉트는 독립 저전력 듀얼 OS 프로젝트 **`PhotoCullRE`**가 전담합니다.
2. **3계층 소비전력 및 하드웨어 경계 매트릭스**:

| 계층 | 제품명 | 운영체제 | 시스템 소비전력 및 하드웨어 기준 | 핵심 연산 기반 | 설계 철학 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **휴대 모바일 계층** | **`PhotoCullGeRE`** | iPadOS 17+ / iPhone 15–17 Pro + Android 10+ (`arm64-v8a`) | **`3W – 15W`** 모바일 SoC（iPhone/Android `≥ 8GB RAM`, iPad `≥ 6GB RAM`, iPhone은 USB 3 `10Gbps` Pro 기종 로컬 전용 보호 모드） | 공유 안전 Rust 광학 코어 + 모바일 HW 디코드 / Apple Vision ANE + 4개 공식 클라우드 VLM | 촬영 현장 직결 초고속 셀렉트, `DCIM` 100% 무쓰기, 모바일 암실 리뷰 및 데스크톱 핸드오프 |
| **저전력 듀얼OS 데스크톱 계층** *(독립 병렬)* | **`PhotoCullRE`** | **Windows + macOS 양 OS** | **시스템 총전력 `≤ 140W`** 노트북（MacBook Air/Pro, Windows 내장 그래픽 슬림북, `65W–140W` USB-C PD 크리에이터 노트북 — **외장 GPU 불필요**） | 저전력 OS 미디어 엔진（ImageIO / Vision ANE / WIC / 경량 CPU SIMD）+ 스트리밍 분할 내보내기 + 온디맨드 WebGL2 | 최소 메모리 피크, 무소음 배터리 지속력, 휴대 노트북 완결 셀렉트·보정 및 Capture One Link |
| **고전력 NVIDIA 데스크톱 계층** | **`PhotoCullGeRE Studio`** | **Windows 11 (`x86_64`) 전용** | **시스템 총전력 `> 140W`**（대표 `350W – 1000W+` 워크스테이션）; **`RTX 4080` / `RTX 5070 Ti` 이상 GPU（`≥ 16 GB VRAM`）** | `CUDA 12.8/12.9` + 동원 Rust 코어 + `nvImageCodec` + `TensorRT-RTX` 멀티스트림 + `16GB+` 로컬 `FP8` VLM + 60MP 융합 NVRTC | 대용량 고화소 상업/스포츠/행사 작업을 위한 NVIDIA 풀스택 GPU 지능형 셀렉트 및 16-bit 마스터 암실 |

---

## 2. 모바일 계층: `PhotoCullGeRE` 로드맵

### 1. 검증된 베이스라인（Android `v0.9.1-rc1` 출시 완료 · Apple `v0.9.0-rc1` `2026-12-31` TestFlight 예정）

- **공유 안전 Rust 광학 코어**: 단일 핸들·무 `mmap` 방식으로 주요 카메라 RAW（`.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF`）내장 프리뷰 고속 추출 및 세로 EXIF 보정; 차세대 Android 플래그십용 `16 KB` 페이지 정렬 및 스트립 기반 메모리 피크 억제 완료.
- **CIE `L*` 무편색 암실 UI**:
  - **Android**: Darkroom × Photomator 융합 2페이지 UI, 5종 씬 수량 드롭다운（9컷 그리드 / 여행 기록 `10–21` 동적 산출 / 본편 `30` / 사용자 지정 / 전체 심사）, 5단계 적응형 창 엔진（협폭/세로/가로/폴더블 정사각/태블릿）, OPPO/vivo OTG 안내 및 Pixel `DCIM/Camera/RAW/` 교차 폴더 페어링;
  - **iPadOS & iPhone**: 단일 화면 2분할 「암실 처방대」, 3모드 LightTable Studio（그리드 / 무테 루페 / 연사 2화면 동기 초점 비교）, 실시간 `1:1` 눈동자 광학 슬라이스, 베젤 엄지 반점 스크럽 바 및 iPhone Pro 로컬 NVMe 한손 암실 모드.
- **품질 우선 AI 비평 & 완전 Exif 가드**: **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 4개 공식 HTTPS 직결（키 하드웨어 암호화, 중개인 없음）, 촬영 기대 사전 입력, 이중 통화 비용 추정 + 익명 주간 API 장부, 2단계 무디코드 카메라 Exif 가드 및 GeRE 자체 내보내기 폴더를 탈락 없이 재평가하는 **「평가 모드」** 탑재.
- **생명주기 관리**: 설정 가능 `24 / 48 / 72h` 자동 정리, 4단계 저장공간 보호, RAW 재읽기 없는 멀티 세션 병합, 카드별 분할 `Schema 2` 데스크톱 핸드오프 내보내기.

### 2. 차기 모바일 웨이브

| 웨이브 | 대상 | 핵심 계획 내용 | 상태 |
| :---: | :---: | :--- | :---: |
| **`v0.9.2`（iOS/iPadOS 전면 동기화 & 로컬 엄선 2.0）** | iPhone Pro + iPadOS | ① **9단계 완전 자동 Apple Silicon 기기 라우팅**: 수동 메모리 전환 제거, 실제 기기 스펙에 맞춰 워커·캐시 및 4중 동적 제어（저전력/발열/Jetsam/USB 대역폭）자동 적용;<br/>② **10항목 크로스 플랫폼 동기화**: Android `v0.9.1` 5종 수량 드롭다운, B+C 암실 흐름 및 이전 레시피 즉시 실행, 가로 화면 적응, 인물 세부 장르, SDR/HDR 표시 스위치 동기화;<br/>③ **로컬 엄선 엔진 2.0**: Apple Neural Engine 네이티브 `Vision + CoreImage`를 활용해 눈 감김·배경 초점 뺏김 해소, 물리 기준 다축 채점·의미 그래프 군집화 다양성 선별·5개국어 오프라인 광학 코멘트 구현 *(오프라인 네이티브 벤치 검증 완료)* | **사양 확정 · 구현 대기** |
| **`Wave A3`（차세대 Android 대응）** | Android 폰 / 폴더블 / 태블릿 | ① `compileSdk / targetSdk = 35` 업그레이드（Android 15/16/17 Edge-to-Edge 및 대화면 리사이징 네이티브 준수）;<br/>② Jetpack `WindowManager` 물리 힌지 회피 및 삼성 DeX 자유 창 연속 재배치;<br/>③ 해외 사진 생태계 빠른 공유 확장（Google Photos / Lightroom Mobile / Quick Share） | **계획 중** |

---

## 3. 저전력 듀얼 OS 데스크톱 계층: `PhotoCullRE`（독립 병렬 프로젝트）

### 1. 현재 베이스라인（프로토타입 검증 중）

- 공개 전시 저장소: [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)（초기 Pre-A 아카이브: [`Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)）.
- 오프라인 회귀 검증 완료 항목: 단일 포트 로컬 게이트웨이, 스트리밍 분할 16-bit TIFF 내보내기（피크 메모리 대폭 절감）, 유계 캐시 및 드래그 프레임 병합, 모바일 `Schema 2` `cull-handoff.json` 가져오기, macOS **Capture One Link** 읽기 전용 검사·진행률·중단 복구（네이티브 Windows, 실제 GPU 창, 실제 Capture One 카탈로그 기록은 실기 검증 대기）.

### 2. `≤ 140W` 모바일 노트북용 7대 특화 목표（`RE-LP-1 – RE-LP-7`）

| 번호 | 최적화 목표 | `≤ 140W` 기기에서의 가치 | 상태 |
| :---: | :--- | :--- | :---: |
| **`RE-LP-1`** | **Windows 중량 CUDA 및 구 필름 의존성 제거** | 수 GB의 NVIDIA CUDA 및 미사용 과학 패키지를 제거해 외장 GPU 없는 슬림북용 경량 배포 달성（CPU AVX2 / 경량 범용 iGPU 경로） | **요건 인계 완료** |
| **`RE-LP-2`** | **독립 설정 및 프로세스 락 물리 격리** | Windows·macOS 설정 경로를 통합 격리하여 동일 PC의 `PhotoCullGeRE Studio`와 경로 충돌 원천 차단 | **요건 인계 완료** |
| **`RE-LP-3`** | **전원（AC vs 배터리）·발열·EcoQoS 스케줄링** | 배터리 구동·절전 모드·기기 발열을 실시간 감지해 Windows `EcoQoS` / macOS `QoS`로 자동 제어, 팬리스 노트북 발열·소음 억제 | **요건 인계 완료** |
| **`RE-LP-4`** | **실제 물리 메모리 폐루프 제어（`8GB / 16GB` 상한）** | OS 실제 물리 메모리 점유량으로 분석 토큰을 동적 조절해 Capture One 동시 실행 시 스왑 스래싱 방지 | **요건 인계 완료** |
| **`RE-LP-5`** | **1차 셀렉트 단계 풀 RAW 소프트웨어 디코딩 배제** | 무 `mmap` 내장 프리뷰 추출과 HW DCT 다운샘플링으로 장당 CPU 에너지 소비 대폭 절감, 풀 RAW 디코딩은 개별 보정/내보내기 시에만 호출 | **요건 인계 완료** |
| **`RE-LP-6`** | **iGPU 유휴 0 fps 온디맨드 WebGL2 렌더링** | Dirty-Flag 단일 프레임 그리기를 엄수해 정적 리뷰 시 CPU·iGPU 유휴 전력 최소화 | **요건 인계 완료** |
| **`RE-LP-7`** | **저전력 에너지 벤치마크 & 비 dGPU Windows 실기 검증** | 「장당 CPU 밀리초 · 유휴 대기전력 · 내장 GPU 전체 흐름」 정량 인수 기준 확립 | **계획 중** |

---

## 4. 고전력 NVIDIA 데스크톱 계층: `PhotoCullGeRE Studio` 로드맵

### 1. 왜 `RTX 4080` / `RTX 5070 Ti`（`≥ 16 GB VRAM`）와 `CUDA 12.8/12.9`인가

`16 GB` 고대역폭 전용 VRAM（Ada `sm_89` / Blackwell `sm_120`）과 `300W+` 지속 냉각 여유는 **「멀티스트림 광학·의미 추론 + 7B급 오프라인 로컬 VLM + 60MP 16-bit 리니어 ProPhoto 프레임버퍼」**를 시스템 메모리 페이징 저하 없이 고속 전환하는 물리적 분기점입니다. `RTX 4090 (24GB)` / `RTX 5090 (32GB)`에서는 더 높은 병렬 스트림과 `14B–32B` 플래그십 로컬 모델로 확장됩니다. 툴체인은 두 세대 네이티브 지원과 드라이버 안정성을 겸비한 **`CUDA 12.8 / 12.9` 호환 트랙**으로 고정합니다.

### 2. `16 GB` VRAM 시분할 상호배제 상태 머신（설계안）

단계 중첩으로 `16 GB` 상한을 초과하는 것을 막기 위해 전역 `VRAMStateController`가 단계 간 명시적 메모리 해제와 여유 VRAM 게이트를 강제합니다:

```mermaid
stateDiagram-v2
    [*] --> IDLE: 기본 상주 (OS 데스크톱 + WebView2)
    IDLE --> STAGE1_TENSOR_CULL: 전체 고속 텐서 1차 셀렉트 (nvImageCodec + TensorRT-RTX)
    STAGE1_TENSOR_CULL --> STAGE1_DRAIN: 배치 버퍼 및 임시 추론 스트림 해제
    STAGE1_DRAIN --> STAGE2_LOCAL_VLM: 여유 VRAM 확인 -> 오프라인 로컬 VLM 사이드카 탑재
    STAGE1_DRAIN --> IDLE: 4개 클라우드 API 또는 광학+의미 점수 확정
    STAGE2_LOCAL_VLM --> STAGE2_DRAIN: 비평 완료 / 보정 진입 -> VLM 언로드
    STAGE2_DRAIN --> IDLE
    IDLE --> STAGE3_DARKROOM_60MP: 60MP 16-bit 리니어 ProPhoto 융합 NVRTC 암실 및 내보내기
    STAGE3_DARKROOM_60MP --> IDLE
```

### 3. 웨이브별 로드맵（`W1.2 → W2.0 → W2.5 → W3.0`）

| 웨이브 | 마일스톤 목표 | 핵심 기술 범위 | 상태 |
| :---: | :--- | :--- | :---: |
| **`Milestone W1.2`** | **Day 3 벤치 마감 & 컴플라이언스 기반** | 이중 지표 벤치마크（마이크로커널 vs 전체 로컬 셀렉트 파이프라인）, 9종 융합 NVRTC CUDA 내보내기 커널, 전 저장소 AST 정적 GPLv3 제로 게이트, 비 NVIDIA PC CPU 폴백, RTX 4080/5070 Ti+ 등급 분류 및 `PhotoCullGeRE Studio` 브랜드 통합 | **오프라인 전체 통과 · RTX 4090 실기 검증 대기** |
| **`Wave W2.0`** | **모바일 동기화 + NVIDIA 풀 GPU 셀렉트 파이프라인** | ① Windows 의존성을 `CUDA 12.8/12.9` 트랙으로 정화;<br/>② 모바일 동원 안전 Rust 코어（`gere_core.dll`）도입으로 엄격 모드 완전 일치 및 초고속 RAW 프리뷰 추출;<br/>③ `nvImageCodec`（GPU 하이브리드）제로카피 → 단일 융합 CUDA 전처리 커널 직결（RAW 이중 회전 원천 방지）;<br/>④ `TensorRT for RTX` 4모델 연쇄（얼굴 검출 + 눈꺼풀 개방도/홍채 선명도 + 전경 현저성 + `SigLIP-2` 다국어 의미 매칭 및 중복 제거）;<br/>⑤ 모바일 `Schema 2` 단방향 수신 핸드오프 허브, 5종 수량 모드, 반점 표시, Exif 가드 및 평가 모드 동기화 | **기술 사양 v1.0 교차 리뷰 중** |
| **`Wave W2.5`** | **오프라인 로컬 VLM 사이드카（무클라우드 · 무토큰 비용 · NDA 완전 오프라인）** | ① 설치 파일에 대용량 가중치 미포함, 설정에서 VRAM별 모델 검증 다운로드 안내（16GB: 7B 양자화, 24–32GB: 14B/32B）;<br/>② MIT 라이선스 네이티브 CUDA 사이드카를 Win32 Job Object에 결합해 본체 비정상 종료 시 1초 내 100% VRAM 회수;<br/>③ `VRAMStateController` 자동 강등 안내와 함께 수만 컷 행사 전량 무과금 비평 지원 | **기술 사양 v1.0 교차 리뷰 중** |
| **`Wave W3.0`** | **고전력 워크스테이션 전용 스튜디오 기능** | ① **듀얼 10-bit 하드웨어 캘리브레이션 클라이언트 모니터** 및 ICC 소프트 프루핑;<br/>② **멀티 리더 동시 DIT 인제스트 스테이션**（복사·체크섬·지문·1차 셀렉트·이중 백업·동영상 하드링크 분류 동시 수행）;<br/>③ **스튜디오 테더링 핫폴더 즉시 셀렉트**（셔터 직후 1초 미만 `1:1` 눈동자 슬라이스 및 눈 감김 경보）;<br/>④ **멀티캠 시계 오프셋 자동 정렬**, 세션 횡단 인물 검색 및 무쓰로틀링 야간 무인 배치 렌더 큐 | **계획 중** |
