<p align="center">
  <img src="assets/logo.webp" alt="FitWallpaper 로고" width="64">
</p>

<h1 align="center">FitWallpaper</h1>

<p align="center">
  사진이 iPhone 잠금화면에서 잘리거나 시계에 가려질 때,<br>
  AI로 배경을 늘려 잠금화면과 홈 화면을 만들어 주는 웹서비스
</p>

<p align="center">
  <a href="https://fitwallpaper.com"><b>fitwallpaper.com</b></a> ·
  <a href="docs/architecture.md">아키텍처</a> ·
  <a href="docs/engineering-decisions.md">기술 결정</a> ·
  <a href="docs/ai-collaboration.md">AI 협업</a>
</p>

![원본 사진, 화면에 그대로 채워 시계가 얼굴을 가린 모습, FitWallpaper가 배경을 늘린 결과를 나란히 비교](assets/hero.webp)

<sub>예시 원본은 AI로 만든 이미지입니다. 결과는 서비스의 잠금화면 프롬프트로 생성했고, 시계는 위치를 보여 주려고 겹쳐 그렸습니다.</sub>

서비스를 소개하는 **공개 포트폴리오**입니다. 운영 중인 소스코드는 비공개 저장소에 있습니다.

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 만든 사람 | 공지혁 (Ji-Hyeok Kong) · [@kjhmoon](https://github.com/kjhmoon)<br>연세대학교 미래캠퍼스 소프트웨어학부 |
| 기간 | 2026년 2월 ~ 현재 |
| 출시 | 첫 버전 2026년 3월, 재개발 버전 2026년 12월 |
| 상태 | 운영 중이며 초기 시장 수요 검증 단계 |
| 대상 기기 | iPhone(세로), iPad(가로) |
| 언어 | 7개 (영어, 한국어, 일본어, 독일어, 프랑스어, 스페인어, 포르투갈어(브라질)) |
| 형태 | 초기 버전은 2명이 함께 개발, 현재는 1인 기획·운영 |
| 역할 | 제품 기획, 요구사항 정의, 기술 선택, 정책 결정, 결과 검증, 서비스 운영<br>구현은 AI 코딩 에이전트에 위임 (2026년 12월 재개발) |

## 문제와 해결

가지고 있는 사진을 잠금화면에 쓰려고 하면 두 가지가 걸립니다.

- 사진과 화면의 비율이 달라 확대되고 잘립니다.
- 화면 위쪽의 시계가 얼굴 같은 중요한 부분을 가립니다.

FitWallpaper는 사진을 잘라 맞추는 대신 이미지 편집 모델로 장면을 다시 그립니다. 이때 **위쪽 배경을 넓혀** 시계가 들어갈 자리를 만듭니다. 좋아하는 캐릭터와 가족 사진을 잠금화면에 쓰지 못했던 개인적인 불편에서 시작했습니다.

![골든 리트리버와 시바견 사진을 각각 화면에 채운 모습과 생성 결과 비교](assets/before-after.webp)

## 주요 기능

- 파일, 끌어다 놓기, 붙여넣기, 이미지 링크로 사진 올리기
- 가입 없이 게스트로 시작, 구매할 때 Google 또는 이메일 링크 로그인
- 무료 미리보기 1회 (iPhone, 워터마크 포함)
- 잠금 해제하면 어울리는 **홈 화면**(같은 장면에서 피사체를 지운 배경)을 함께 생성
- 구독 없는 이용권 결제, 구매한 파일은 72시간 안에 다시 받기
- 원본과 결과를 손잡이로 비교, 결과를 기기 화면처럼 크게 보기
- 무료 도구: iPhone·iPad 크기 안내, AI를 쓰지 않는 배경화면 편집기
- 예시 갤러리, 사용법 블로그
- 운영자용 관리 화면: 사용량 확인, 홍보 콘텐츠 승인, RSS를 통한 Pinterest 게시

![사진 선택, 생성 중, 잠금화면과 홈 화면 세트 완성의 모바일 화면 3장](assets/generation-flow.webp)

<sub>①은 운영 사이트, ②③은 같은 화면 코드를 로컬에서 예시 데이터로 실행한 화면입니다.</sub>

## 시스템 구조

```mermaid
flowchart LR
  B["브라우저<br/>React · Vite"]
  P["Cloudflare Pages"]
  A["Workers API"]
  Q["Queues<br/>생성 작업"]
  CR["Cron<br/>만료 정리"]
  R[("R2<br/>이미지")]
  IM["Images<br/>워터마크"]
  DB[("Supabase<br/>Auth · PostgreSQL")]
  AI["OpenAI<br/>Image API"]
  PAY["Dodo Payments"]

  B --> P
  B -->|API| A
  B -->|로그인| DB
  A --> DB
  A --> R
  A --> Q
  Q --> AI
  Q --> IM
  Q --> R
  Q --> DB
  CR --> R
  CR --> DB
  A <-->|결제·웹훅| PAY
```

상시 실행하는 서버 없이 구성했습니다. 생성은 요청을 바로 접수한 뒤 큐에서 단계별로 처리하고, 브라우저는 상태를 주기적으로 확인합니다. → [아키텍처 문서](docs/architecture.md)

## 핵심 엔지니어링

### 1. 상시 서버를 없애고 큐 기반으로 재구성

초기 버전은 Flask 서버를 Railway에서 계속 실행했습니다. 사용량이 거의 없는데도 비용이 나가 Cloudflare Workers·Queues·R2로 다시 만들었습니다. 생성 작업은 무료 요금제의 CPU 제한에 맞춰 3단계로 나눴고, 큐 단계의 CPU 시간은 3~11ms로 측정됐습니다. 고정비를 줄인 대신 단계 사이의 중복 실행과 실패는 직접 처리합니다.

### 2. 후보 3장 대신 1장

처음에는 후보 3장을 만들어 고른 뒤 확대했습니다. 오픈소스 모델을 GPU에서 돌리는 실험도 했지만 서비스에는 적용하지 않았습니다. 2026년 12월에 입력 3종을 품질 3단계로 비교하고, API를 한 번 호출해 1장을 주는 방식으로 바꿨습니다. → [실험과 판단](docs/ai-image-pipeline.md#모델-선택-과정)

### 3. 돈과 데이터가 어긋나지 않게

- 이용권은 잔액 칸 없이 **증감 기록의 합**으로 계산합니다.
- 같은 요청, 같은 결제 알림이 두 번 와도 한 번만 처리되도록 DB 제약을 둡니다.
- 브라우저의 "결제 성공"은 믿지 않고, 서버가 결제사에 다시 조회한 뒤 지급합니다.

→ [결제와 데이터 정합성](docs/payment-and-data-integrity.md)

### 4. 빌드에서 막는 검사와 실제 화면 확인

번역 누락, 기기 데이터 오류, 보안 헤더 불일치가 있으면 빌드가 실패합니다. 검색 엔진용 HTML은 빌드할 때 만듭니다. 점검에서 찾은 갤러리 로딩 지연과 접근성 문제는 고치고 다시 측정했습니다. → [테스트와 품질](docs/testing-and-quality.md)

## AI를 활용한 개발

| 단계 | 도구 | 개발자가 한 일 |
|---|---|---|
| 조사·요구 문서 초안 | ChatGPT | 질문, 선택, 수정 |
| 설계·구현·테스트 | Claude Code | 요구사항과 정책 결정, 승인 |
| 점검(QA 측정·검토) | Codex, Claude Code | 지적 사항의 처리 방향 결정 |
| 화면·결제 확인 | 브라우저, 실기기 | 직접 사용해 보고 문제 제기 |

2026년 12월 재개발 기준입니다. 한 예로 테스트 결제에서 **$1.99로 안내한 상품이 $2.19로 청구되는 것**을 발견했습니다. 표시 가격보다 더 내게 하지 않기로 정하고, 결제사의 상품 설정을 바꾼 뒤 다시 결제해 확인했습니다. → [AI 협업 방식과 사례](docs/ai-collaboration.md)

## 검증과 결과

| 항목 | 결과 | 조건 |
|---|---|---|
| 이미지 API 호출 시간 | 10~14초 | high 설정, 입력 3종 각 1회 (2026-12-02) |
| 이미지 1장 API 비용 | iPhone $0.055\~0.060<br>iPad $0.107\~0.112 | 해상도 실험 8회 (2026-12-02). 세트는 2장 |
| 큐 단계 CPU 시간 | 3~11ms | 배포 환경 측정 (2026-12-02) |
| 갤러리 LCP | 9.7초 → 2.7~3.2초<br>전송 3.87 → 1.39MB | 모바일 Lighthouse. 수정 전은 운영, 수정 후는 로컬 빌드 (2026-12-06) |
| 서버 테스트 | 10개 스크립트 통과 | 2026-12-08 실행 |
| 검색용 사전 생성 페이지 | 372개 | 2026-12-08 빌드 |
| 결제 시나리오 | 성공, 거절, 재전송, 알림 유실 확인 | **테스트 모드** (2026-12-04\~05) |

→ [확인 범위와 남은 과제](docs/testing-and-quality.md#검증-범위의-한계와-계획)

### 검색과 홍보 (2026-12-08 확인)

| 항목 | 결과 | 집계 기간 |
|---|---|---|
| Google 검색 노출·클릭 | 노출 539회, 클릭 5회 | 최근 24시간 |
| Google 검색 누적 노출 | 5,742회 | 2026-03-06 \~ 12-06 (일별 데이터) |
| Google 검색 노출 추이 | 직전 7일보다 75% 증가 | 최근 7일 |
| Pinterest | RSS 기반 콘텐츠 자동 게시 성공 | 2026-12-08 확인 |

## 기술 스택

| 분류 | 사용 기술 |
|---|---|
| Frontend | React 19, React Router, Vite, Tailwind CSS (JavaScript) |
| Backend | Cloudflare Workers (TypeScript), Queues, Cron |
| Database · Auth | PostgreSQL, Supabase Auth |
| Infrastructure | Cloudflare Pages, R2, Images |
| AI | OpenAI Image API |
| Payment | Dodo Payments |
| 테스트 · 개발 도구 | Node 테스트 스크립트, ESLint, TypeScript 검사, Wrangler, Claude Code, Codex, ChatGPT |

과거에 쓰거나 실험한 기술: Flask, Railway, Gemini API, Lemon Squeezy, RunPod + ComfyUI.

## 문서

| 문서 | 내용 |
|---|---|
| [아키텍처](docs/architecture.md) | 구성 요소, 요청 흐름, 저장과 삭제 |
| [기술 결정 기록](docs/engineering-decisions.md) | 선택지, 결정, 대가 |
| [AI 이미지 파이프라인](docs/ai-image-pipeline.md) | 생성 과정, 모델 실험, 한계 |
| [결제와 데이터 정합성](docs/payment-and-data-integrity.md) | 이용권 원장, 중복 방지 |
| [AI 협업](docs/ai-collaboration.md) | 역할 분담과 실제 사례 |
| [테스트와 품질](docs/testing-and-quality.md) | 테스트 범위, 성능, 남은 과제 |
| [제품과 운영](docs/product-and-operations.md) | 가격, 검색 지표, 분석, 다음 단계 |

## 소스 공개 범위

서비스의 보안과 운영을 위해 문서, 다이어그램, 화면 캡처만 공개합니다. 별도의 라이선스는 부여하지 않습니다.
