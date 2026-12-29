# Part I · 풀 워크플로우 사진 생태계 마스터 플랜

[개요로 돌아가기](../../README.ko.md) · **Part I 전체 생태계** · [Part II PhotoCull 패밀리](02-photocull-family.md) · [Part III 연동 규약 및 철칙](03-interop-and-principles.md) · [Part IV 개발 연대기 및 사고 기록](04-chronicle-and-decisions.md)

> 기준일: `2026-12-29` 개정 확정 · 적용 범위: 촬영 전 기획, 현장 고속 셀렉트, 데스크톱 정밀 보정, 물리 스펙트럼 필름 현상, 다양한 출력까지 이어지는 전체 동반 도구 체인（개인 포토그래퍼·소규모 스튜디오·상업 촬영팀 모두 적용 가능）.

---

## 1. 설계 비전: 비대한 단일 앱 대신 역할 특화형 느슨한 결합 도구군

사진 제작 현장은 개인의 일상 창작과 소규모 스튜디오부터 상업 촬영팀까지 다양한 규모와 연산 환경을 가로지릅니다. 촬영 전에는 데스크톱에서 평면도·조명비·컷 리스트를 정리하고, 현장에서는 폰이나 태블릿으로 카메라 메모리카드를 전혀 건드리지 않고 빠르게 선별하며, 데스크톱에서는 `≤ 140W` 휴대 노트북으로 조용히 작업하거나 `> 140W` RTX 워크스테이션에서 대용량 원본과 60MP 16-bit 필름 시뮬레이션을 처리한 뒤 SNS 공유·오프라인 리포트·16-bit 결과물 또는 외부 후반 작업 도구로 유연하게 출력합니다.

따라서 본 생태계는 **모든 기능을 하나의 무거운 앱에 몰아넣지 않고**, 각자 단독 실행되는 4개의 독립 단계로 나눈 뒤 **공개 파일 규약과 로컬 격리 프로토콜**로 유연하게 연결합니다:

```mermaid
flowchart TD
    subgraph S1["단계 1 · 촬영 전 기획 및 현장 운영"]
        PG["portrait-guidance<br/>모델 / 무드보드 / 포즈 라이브러리 / 컷 리스트 / 평면도 / 3D 프리뷰 / 광비 / 진행 보드"]
    end

    subgraph S2["단계 2 · 핵심 셀렉트 및 디지털 암실 (PhotoCull 패밀리)"]
        MOB["PhotoCullGeRE (3W–15W 모바일)<br/>iPadOS / iPhone Pro + Android"]
        RE["PhotoCullRE (≤140W 저전력 듀얼OS)<br/>Windows + macOS 노트북"]
        STU["PhotoCullGeRE Studio (>140W NVIDIA)<br/>Windows 11 · RTX 4080 / 5070 Ti+"]
    end

    subgraph S3["단계 3 · 독립 물리 스펙트럼 필름 암실 (GPLv3 격리)"]
        FILM["GeRE-Film 2.0 (macOS + Windows 전용)<br/>Modern 암실 · Classic 13 포맷 · 1:1 라이트테이블"]
    end

    subgraph S4["단계 4 · 출력 및 외부 후반 연계"]
        EXT["SNS 공유 & 앨범 / 오프라인 리포트 / 16-bit TIFF 결과물 /<br/>Capture One (Link) · Lightroom Classic (XMP)"]
    end

    PG -- "S8 .plan.json 내보내기<br/>컷별 촬영 시간대 자동 분류" --> RE & STU
    MOB -- "Schema 2 cull-handoff.json<br/>모바일에서 2개 데스크톱 계층으로 단방향 분기" --> RE & STU
    RE & STU -. "OS 기본 열기 / 선택 Protocol v1.1+<br/>(독립 프로세스 · 소스 결합 0)" .-> FILM
    MOB --> EXT
    RE & STU --> EXT
    FILM --> EXT
```

---

## 2. 동반 프로젝트별 역할 및 로드맵

### 1. 촬영 전 기획 및 현장 진행: `portrait-guidance`

- **제품 역할**: 스튜디오 및 야외 인물 포토그래퍼를 위한 오프라인 촬영 기획 워크벤치. 모델 일정·사이즈, 참고 포인트가 기록된 무드보드, 프로젝트 간 공용 포즈 라이브러리, 씬 상속형 컷 리스트, 광속각과 15° 단위 상대각을 갖춘 평면도, 20mm 3D 카메라 프리뷰, 자동 버퍼 타임라인, 광비 추정 및 실측 대조(`EX`), 현장 진행 보드, 인쇄용 PDF 기획서를 하나의 구조화된 프로젝트로 통합합니다.
- **기술 특성**:
  - 100% 로컬 오프라인 실행, 외부 CDN·유료 API 제로; Python 표준 라이브러리와 무빌드 네이티브 ES 모듈만 사용;
  - **중 / 영 / 일 / 한** 4개국어 UI, 자동 저장, 80단계 실행취소/다시실행 및 버전 스냅샷 지원;
  - 프라이버시 설계: 모델 연락처·출연료·소속사 계약 조건은 기본적으로 내보내기 기획서에서 제외되며 신분증 번호 입력란을 두지 않습니다.
- **셀렉트 파이프라인 연계**: 현장 진행 보드(`S8`)가 각 컷의 실제 촬영 시간대와 시간대를 `.plan.json`으로 내보내면, 내장 표준 라이브러리 CLI 도구가 `PhotoCull` 셀렉트 결과(Schema 1/2 및 RAW+JPEG 페어 호환)를 컷별로 자동 분류해 합격 컷이 부족한 씬을 즉시 파악할 수 있습니다.
- **현재 상태 및 계획**:
  - **완료 (`0.4.0` · [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance))**: S0–S9 및 `EX` 광비 루프 완결, `.plan.json` 그룹화 도구 구현 완료.
  - **단기 계획**:
    1. **T15 · Profoto 장비 카탈로그**: Godox, Aputure, Broncolor에 이어 스트로보·모디파이어 데이터 추가;
    2. **T16 · Sekonic L-858D 측광 기록 가져오기**: 실제 측광기 출력 포맷 샘플 확보 후 가져오기 구현.
  - **중장기 예약**: AI 셀렉트용 `cull_brief` 템플릿 연계 및 클라이언트 공유용 간소화 뷰.

---

### 2. 핵심 셀렉트 및 디지털 암실: `PhotoCull` 패밀리

사진 제작 전체에서 데이터량과 기기 스펙트럼이 가장 넓은 핵심 구간 — 수많은 연사 원본에서 초점 이탈·눈 감김·중복 컷을 걸러내고 촬영 의도에 맞춰 베스트 컷을 선정·초기 보정합니다.

- **`PhotoCullRE`**(독립 저전력 듀얼 OS 데스크톱)와 **`PhotoCullGeRE` / `PhotoCullGeRE Studio`**(모바일 + Windows 고전력 NVIDIA 워크스테이션)의 3계층 상호보완 구조로 이루어집니다.
- 패밀리 내부의 분리 결정, 전력 경계 및 세부 웨이브 로드맵은 전용 장 **[Part II · PhotoCull 핵심 패밀리 단독 기획](02-photocull-family.md)**에서 상세히 다룹니다.

---

### 3. 독립 물리 스펙트럼 필름 암실: `GeRE-Film 2.0`

- **제품 역할**: 데스크톱 전용 완전 독립 실행형 **물리 은염 스펙트럼 필름·인화지 암실 워크스테이션**. **GPL-3.0-or-later** 라이선스로 별도 공개되며 Andrea Volpato의 데이터시트 기반 [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) 물리 시뮬레이션(네거티브 노광 → 현상 커플링 → 확대기 인화 → 스캔)을 구동합니다.
- **플랫폼 명확 경계 (`2026-12-23` 재정의)**:
  - **macOS(Apple Silicon `MLX Metal` + `CoreImage RAW`) 및 Windows 11 x64(`CuPy CUDA` + `NVRTC`) 전용**, 양 플랫폼 모두 분할 CPU 폴백 내장;
  - **Android / iPadOS 모바일 필름 플러그인 계획 공식 종료**: 모바일에서는 현장 셀렉트 후 데스크톱으로 핸드오프하여 필름 현상을 수행하는 구조로 정립.
- **3대 암실 모드 및 10× 독립 아키텍처**:
  1. **Modern 모드**: 단일 프레임 고속 현상, 8종 명작 필름 컨택트 시트 비교, 길게 눌러 A/B 대조, 노출 잠금, 1:1 등배 확대 뷰어;
  2. **Classic 필름 롤 모드**: **13종 실제 필름 포맷**(135 하프/풀/XPan, 120 `645`–`6×17`, 대형 `4×5`·`8×10` 양면 홀더)을 리니어 ProPhoto 공간에서 무손실 크롭하고 실제 밀리미터 규격에 따라 입자 스케일을 계산하여 개별 컷, 연결 롤 스트립(`64,000 px` 안전 가드 포함), 4열 라이트테이블 시트를 일괄 출력;
  3. **1:1 정사각형 라이트테이블**: 부드러운 줌/팬 필름 스트립, 빨간 색연필 픽/제외 마킹, 선택 프레임만 즉시 현상 및 아카이브 시트 출력;
  4. **10× 독립 엔진**: `< 50 ms` 표준 라이브러리 콜드 부팅, `pywebview` 독립 네이티브 창, 상주 GPU 커널 및 3단계 유계 파이프라인(8GB Apple M1 정상 메모리 `< 250 MB`).
- **현재 상태 및 계획**:
  - **완료 (`2.0.0-beta` 배포 준비 완료)**: 독립 네이티브 창 탑재, macOS `GeRE-Film.app` 무손실 경량화(`347.3 MB` / zip `127.7 MB`), 5개국어 UI 및 GPLv3 격리(Windows 빌드에 독점 NVIDIA CUDA DLL 미포함) 검증 완료.
  - **다음 검증 및 배포**: Windows 11 + NVIDIA RTX 실기 검증 및 macOS 실기 카드 무쓰기 최종 점검 후 GitHub Releases 배포(구 플러그인은 [`GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)에 보관).

---

### 4. 출력 · 공개 규격 · 외부 소프트웨어 연계

- **개인 · 소규모 스튜디오 · 팀 공용 유연한 출력**:
  - **개인 및 SNS 빠른 출력**: 모바일 원탭 전용 앨범 생성·8채널 공유·오프라인 HTML/CSV 리포트로 개인 포토그래퍼도 폰/태블릿에서 곧바로 완결 가능;
  - **스튜디오 및 외부 보정 도구 연계**: `PhotoCullRE`는 독립 **Capture One Link**로 읽기 전용 검증·미리보기 승인·실행취소 별점 기록을 제공하며, 데스크톱 전 라인은 비파괴 `.xmp` 사이드카(RAW) 및 픽셀 무변조 JPEG XMP로 **Adobe Lightroom Classic / Bridge**에 직결되고 16-bit 리니어 ProPhoto 결과물과 오프라인 HTML 리포트를 출력합니다.
- **통합 공개 문서 인프라（본 저장소로 일원화）**:
  - **[`PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)**（CC BY 4.0 · 본 저장소）: 마스터 로드맵, [공개 플러그인 프로토콜 `Protocol v1.1+`](../protocols/protocol-v1.1.md), [개발 연대기 및 사고 기록](04-chronicle-and-decisions.md), [마스터 변경 로그](../../changelog/CHANGELOG.md)를 아우르는 유일한 읽기 전용 허브（구 분산 문서 저장소는 통합 후 비공개 아카이브 전환）.

---

## 3. 전체 생태계 페이즈 일정표

| 페이즈 | 시점 / 마일스톤 | 생태계 핵심 목표 | 상태 |
| :---: | :--- | :--- | :---: |
| **Phase 1** | 완료된 기준선 (`2026-12-28`까지) | RE/GeRE 독립 병렬 및 3계층 전력·하드웨어 경계 확정; `PhotoCullGeRE` Android `v0.9.1-rc1` 및 Pages 공개; `GeRE-Film 2.0-beta` macOS 경량화 및 `PhotoCullGeRE Studio W1.2` 오프라인 마감 | **완료** |
| **Phase 2** | 단기 배포 (`2026-12-31` – `2027 Q1`) | `PhotoCullGeRE` Apple Universal TestFlight 개시 및 `v0.9.2` 로컬 엄선 2.0 구현; `PhotoCullGeRE Studio` RTX 4090 실기 기준 수집 및 `Wave W2.0` 착수; `PhotoCullRE` `≤ 140W` 저전력 특화 및 Capture One 실기 검증; `GeRE-Film 2.0` Windows 실기 인수 | **진행 중 / 리뷰 중** |
| **Phase 3** | 중장기 진화 (`2027 Q1 – Q2`) | `PhotoCullGeRE Studio` `Wave W2.5`(16GB VRAM 시분할 로컬 VLM) 및 `Wave W3.0`(듀얼 10-bit 모니터 / 멀티 카드 DIT / 테더링 즉시 셀렉트); Android `Wave A3`(SDK 35 + 폴더블); `portrait-guidance` Profoto 카탈로그 및 L-858D 가져오기 | **계획 중** |
