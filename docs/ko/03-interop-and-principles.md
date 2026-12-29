# Part III · 크로스 플랫폼 연동 규약 · 4대 엔지니어링 철칙 · 전체 저장소 매트릭스

[개요로 돌아가기](../../README.ko.md) · [Part I 전체 생태계](01-full-workflow-ecosystem.md) · [Part II PhotoCull 패밀리](02-photocull-family.md) · **Part III 연동 규약 및 철칙** · [Part IV 개발 연대기 및 사고 기록](04-chronicle-and-decisions.md)

> 기준일: `2026-12-29` 개정 확정 · 독립된 저장소와 프로세스를 유지하면서도 **소스 결합 제로**로 데이터를 안전하게 연동하는 방식과 생태계 공통의 절대 원칙을 정리합니다.

---

## 1. 4대 공개 상호운용 규약

`PhotoCullRE`, `PhotoCullGeRE` / `Studio`, `GeRE-Film 2.0`, `portrait-guidance`는 각각 독립된 코드베이스와 프로세스로 운영되지만, 실제 촬영 현장과 스튜디오에서는 하나의 파이프라인처럼 매끄럽게 연결됩니다:

| 연동 경로 | 규약 / 데이터 포맷 | 방향 및 안전 경계 | 해결하는 현장 문제 |
| :--- | :--- | :--- | :--- |
| **1. 모바일 → 듀얼 데스크톱 단방향 핸드오프** | **`Schema 2` `cull-handoff.json`**（위치 독립 스트리밍 `content_id` + 수동 항목 멤버별 `member_sha256`） | `PhotoCullGeRE` → `PhotoCullRE` *(단방향 인계; **RE는 모바일 대상 역방향 출력 미유지**)*;<br/>`PhotoCullGeRE` → `PhotoCullGeRE Studio` *(`Wave W2.0` 동원 핸드오프)* | 현장에서 폰/iPad로 고른 픽·제외·수동 평점을 저전력 또는 고전력 데스크톱으로 원본 신원 검증 후 안전하게 인계하며, 원본 불변과 타 카드 동명 파일 충돌 방지를 보장 |
| **2. GeRE 패밀리 「평가 모드」** | **GeRE 자체 내보내기 폴더 읽기 전용 재평가** | `PhotoCullGeRE`（및 동원 `Studio`）내보내기 폴더 → 모바일 평가 모드 *(`PhotoCullRE` 비의존)* | GeRE 자체 내보내기 폴더를 일반 셀렉트에서 자동 숨기고 모바일 「평가 모드」에서 탈락 없이 모델·기대 문구를 바꿔 재비평 |
| **3. 셀렉트 본체 → 독립 필름 암실** | **OS 기본 파일 열기 / 선택 `Protocol v1.1+` 로컬 브리지** | `PhotoCullRE` / `PhotoCullGeRE Studio` → `GeRE-Film 2.0` | 로컬 읽기 전용 파일 경로나 고유 `batch_id` 배치 목록과 수신 확인만 교환; 별도 프로세스·설정 공간으로 소스 및 설치 패키지 결합 원천 차단 |
| **4. 촬영 기획 → 컷별 셀렉트 분류** | **`.plan.json` 컷 촬영 시간표 매니페스트** | `portrait-guidance`（`S8` 진행 보드）→ `PhotoCull` 결과（Schema 1/2 호환） | 각 컷의 실제 촬영 시간대와 시간대를 기준으로 셀렉트 결과를 컷별 자동 분류해 재촬영이 필요한 컷을 즉시 식별 |

> 크로스 디바이스 채점 일관성: 전 계열은 동결 규격 `gere-contract-v1.json`을 공통 수학 기준선으로 삼고, 사용자 UI는 0.5점 단위 표시（`display_score`）로 통일하되 내부 정밀 점수·XMP 별점 매핑·핸드오프 전송값의 하위 호환을 유지합니다.

---

## 2. 전체 생태계 공통 4대 엔지니어링 철칙

### 1. 카메라 메모리카드（`DCIM`）100% 무쓰기 철칙
- 폰·태블릿·macOS·Windows를 막론하고 원본이 카메라 카드（경로에 `DCIM` 계층 포함 또는 볼륨 루트에 `DCIM/` 존재）에 있을 경우, **어떤 진입점（셀렉트, 썸네일 캐시, 리포트, `.xmp`, 필름 테스트 현상, Capture One Link 검사）에서도 카드에 1바이트도 기록하지 않습니다**.
- 모든 캐시·로그·내보내기 결과·핸드오프 패키지는 로컬 격리 경로로 자동 리다이렉트되며, 원시 경로와 심볼릭 링크 해석 경로를 모두 검증합니다.
- 기기 내 갤러리 정리는 OS 기본 확인 창을 거친 **30일 「최근 삭제된 항목 / 휴지통」** 이동만 허용합니다.

### 2. GPLv3 엄격 격리 철칙
- 모든 독점 소프트웨어（`PhotoCullRE`, `PhotoCullGeRE`, `PhotoCullGeRE Studio`, `portrait-guidance`）와 GPLv3 오픈소스 프로젝트（`GeRE-Film`, `GeRE-Film-Legacy`, `spektrafilm`）는 **100% 독립 저장소·독립 프로세스·독립 설치 패키지**를 유지하며, 단 한 줄의 직접 `import`나 합본 패키징도 금지합니다.
- GPLv3 데스크톱 배포본에는 항상 `LICENSE`와 업스트림 스펙트럼 라이선스 고지를 동봉하며, Windows 패키지에는 독점 NVIDIA CUDA DLL 번들을 엄격히 금지합니다.

### 3. 로컬 퍼스트 & 중개 없는 공식 API 직결
- 로컬 광학 셀렉트, 연사 그룹화, 암실 렌더링, 스펙트럼 필름 시뮬레이션은 100% 오프라인 실행되며 원격 텔레메트리가 없습니다.
- 선택적 클라우드 AI 비평을 켤 때만 축소된 프리뷰 이미지를 사용자 본인의 공식 API 키로 직접 전송（모바일은 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 4개 공식 직결, 데스크톱은 여기에 오프라인 로컬 VLM 병행 계획）하며, 중개 수수료나 강제 로그인을 두지 않습니다.

### 4. CIE `L*` 무편색 암실 & 실제 하드웨어 적응
- 리뷰 및 라이트테이블 UI는 화이트밸런스 판단을 왜곡하지 않도록 CIE `L*` 중성 그레이（순흑 `#111111` 및 표준 18% 반사율 교정 회색 `#777777`）를 고수합니다.
- 단일 최고사양 개발 머신 기준으로 동시성을 하드코딩하지 않고, `8GB` 폰·슬림북과 `16GB` iPad부터 `RTX 4080 / 5070 Ti / 4090 / 5090` 워크스테이션까지 실제 메모리·VRAM·코어·전원·발열 상태에 따라 동적으로 스케줄링합니다.

---

## 3. 정선된 생태계 저장소 매트릭스（중복 제로 · 죽은 링크 제로）

초기 저장소 분산과 설명 불일치를 해소하기 위해 공개 창구를 아래 핵심 저장소로 수렴하고, 통합·종료된 구 저장소는 비공개 및 아카이브로 전환했습니다:

### 핵심 공개 주 저장소

| 저장소 | 영역 | 공개 여부 | 라이선스 | 역할 |
| :--- | :---: | :---: | :--- | :--- |
| **[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap)** *(본 저장소)* | 로드맵 · 연대기 | Public (읽기 전용) | 문서 CC BY 4.0 | 단일 5개국어 읽기 전용 마스터 로드맵 · [프로토콜 v1.1+](../protocols/protocol-v1.1.md) · [통합 로그](../../changelog/CHANGELOG.md) |
| [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE) | 휴대 모바일 계층 | Public | 독점 / 문서 CC BY 4.0 | `PhotoCullGeRE` 모바일 베타 포털, GitHub Pages, 개인정보처리방침, 서명 APK |
| [`Hastin-moe/Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) | 저전력 데스크톱 | Public | 독점（문서만 공개） | `PhotoCullRE` 듀얼 OS（`≤140W`）저전력 콘셉트 · 아키텍처 · 검증 전시 |
| [`Hastin-moe/PhotoCullGeRE-Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) | 고전력 데스크톱 | Public | 독점 | `PhotoCullGeRE Studio` Windows 11 전용（`>140W` · `RTX 4080 / 5070 Ti+`）공개 문서 및 벤치마크 |
| **`GeRE-Film`** *(양단 검증 후 공개 예정)* | 물리 스펙트럼 필름 | 공개 예정 | **GPL-3.0-or-later** | `GeRE-Film 2.0` 독립형 데스크톱 물리 스펙트럼 필름 암실（Mac Metal + Win CUDA, GPLv3 엄격 격리） |
| [`Hastin-moe/portrait-guidance`](https://github.com/Hastin-moe/portrait-guidance) | 촬영 전 기획 | Public | 동반 도구 | 오프라인 4개국어 인물 촬영 기획 도구（`0.4.0`） |

### 비공개 봉인 및 공개 유지 아카이브 안내

- **통합 / 종료된 비공개 아카이브（공개 링크 미기재）**: `GeRE-Studio`（구 macOS 베이스라인, macOS Studio 종료）, `GeRE-Changelog`（본 저장소로 완전 통합）, `GeRE-Studio-Core`（구 Mac 소스）및 각 독점 핵심 소스 저장소.
- **공개 유지 읽기 전용 아카이브**: [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy)（구 1.0 플러그인, GPLv3 준수를 위해 공개 유지）및 [`Hastin-moe/Photo-cull-RE-Claude-guide`](https://github.com/Hastin-moe/Photo-cull-RE-Claude-guide)（초기 `Pre-A` 프로토타입 이력）.
