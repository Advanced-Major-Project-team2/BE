# 04. task-breakdown — 작업 분해 및 구현 프롬프트

> **사용 Skill**: `task-breakdown`, `implementation-prompt-writer`
> **목적**: 큰 개발 목표를 실제 구현 가능한 백로그와 코딩 프롬프트로 나눈다. 이 단계가 있어야 5단계(구현)에서 LLM이 한 번에 너무 큰 작업을 받아 임의 해석하는 것을 막을 수 있다.

---
## 1. 백로그 분해

FR을 구현 가능한 단위 작업으로 분해했다. 각 작업은 어느 FR에서 나왔는지 추적 가능하며(요구사항-설계-구현 추적성), 담당 영역(BE=Spring Boot, FE=Next.js, AI=FastAPI, 공통=인프라/횡단 관심사)을 함께 표기한다. 미구현 결정된 FR-D05(신고)·FR-F01(제재)은 백로그에서 제외했다.

### A. 계정·인증·프로필 (FR-A01 ~ A04)

| 작업 ID | 작업명 | 관련 FR | 담당 | 우선순위 |
|---------|--------|---------|------|---------|
| T-01 | 학교 이메일 도메인·중복 검사 후 인증 코드 발급 | FR-A01 | BE | 상 |
| T-02 | 이메일 인증 토큰 Redis 저장(TTL) + SMTP 발송 | FR-A01 | BE | 상 |
| T-03 | Lua 스크립트로 인증 토큰 원자적 1회 소비 처리 | FR-A01 | BE | 상 |
| T-04 | 이메일 인증 코드 검증 API | FR-A01 | BE | 상 |
| T-05 | 회원가입 처리 + 비밀번호 해시(BCrypt) 저장 | FR-A01 | BE | 상 |
| T-06 | 회원가입·이메일 인증 화면 (단계별 폼) | FR-A01 | FE | 상 |
| T-07 | 로그인 인증 + Access(30분)/Refresh(14일) 발급 | FR-A02 | BE | 상 |
| T-08 | Refresh Token HttpOnly·Secure·SameSite=Strict 쿠키 설정 | FR-A02 | BE | 상 |
| T-09 | Access Token 재발급 (Refresh Token Rotation) | FR-A02 | BE | 상 |
| T-10 | 로그아웃 — Refresh Token 즉시 폐기·무효화 | FR-A02 | BE | 상 |
| T-11 | AuthContext 기반 토큰·로그인 상태 관리 (메모리 저장) | FR-A02 | FE | 상 |
| T-12 | 새로고침 시 Refresh로 자동 재발급(silent refresh) 처리 | FR-A02 | FE | 상 |
| T-13 | 프로필 생성 (닉네임·나이·입학년도 등 기본 정보) | FR-A03 | BE | 상 |
| T-14 | 선호 카테고리 설정·저장 | FR-A03 | BE | 상 |
| T-15 | 프로필 이미지 업로드 (S3 presigned URL 발급 → 업로드) | FR-A03 | BE | 중 |
| T-16 | 프로필 설정 화면 (선호 카테고리 선택 UI) | FR-A03 | FE | 상 |
| T-17 | 프로필 조회 API | FR-A04 | BE | 상 |
| T-18 | 프로필 수정 API | FR-A04 | BE | 상 |
| T-19 | 후기 공개/비공개(reviewPublic) 설정 반영 | FR-A04 | BE | 중 |
| T-20 | 프로필 관리·수정 화면 | FR-A04 | FE | 상 |

### B. 모임 생성·관리 (FR-B01 ~ B06)

| 작업 ID | 작업명 | 관련 FR | 담당 | 우선순위 |
|---------|--------|---------|------|---------|
| T-21 | 모임 생성 API (제목·정원·시간·장소·소개) | FR-B01 | BE | 상 |
| T-22 | 오픈채팅 URL 저장 + 조건부 반환 로직 (참여 확정자만) | FR-B01 | BE | 상 |
| T-23 | 모임 대표 이미지 업로드 (S3 presigned URL) | FR-B01 | BE | 중 |
| T-24 | 모임 생성 폼 화면 (이미지 업로드 포함) | FR-B01 | FE | 상 |
| T-25 | 카테고리 enum·테이블 정의 및 모임-카테고리 매핑 | FR-B02 | BE | 상 |
| T-26 | 모임 수정 API (호스트 권한 검증) | FR-B03 | BE | 상 |
| T-27 | 모임 삭제 API (호스트 권한 검증) | FR-B03 | BE | 상 |
| T-28 | 모임 수정·삭제 UI (호스트 전용 노출) | FR-B03 | FE | 상 |
| T-29 | 후기 작성 4조건 검증 (자기리뷰·FINISHED·공동참여·중복) | FR-B04 | BE | 상 |
| T-30 | 후기 중복 차단 유니크 제약(uk_reviews_…) 적용 | FR-B04 | BE | 상 |
| T-31 | 별점 저장 + 공개여부(reviewPublic) 반영 | FR-B04 | BE | 상 |
| T-32 | 후기·별점 작성 화면 | FR-B04 | FE | 상 |
| T-33 | 모임 정원 필드 + 최소/최대 정원 검증 | FR-B05 | BE | 중 |
| T-34 | 모임 상태값(RECRUITING/FULL/FINISHED) 도입 | FR-B06 | BE | 중 |
| T-35 | 상태 자동 전환 (정원 충족→FULL, 종료시간 경과→FINISHED) | FR-B06 | BE | 중 |
| T-36 | 호스트 수동 마감(상태 수동 전환) 기능 | FR-B06 | BE | 중 |

### C. 탐색·조회 (FR-C01 ~ C05)

| 작업 ID | 작업명 | 관련 FR | 담당 | 우선순위 |
|---------|--------|---------|------|---------|
| T-37 | 관심사 카테고리 필터 조회 API | FR-C01 | BE | 상 |
| T-38 | 카테고리 필터 UI | FR-C01 | FE | 상 |
| T-39 | 최신순 정렬 조회 | FR-C02 | BE | 상 |
| T-40 | 인기순 정렬 — participant_count 직접 집계 (D-06) | FR-C02 | BE | 상 |
| T-41 | 추천순 정렬 — AI 추천 결과 연동 | FR-C02 | BE | 중 |
| T-42 | 정렬 필터 UI (최신·인기·추천 전환) | FR-C02 | FE | 상 |
| T-43 | 모임 상세 정보 조회 API (RECRUITING만 일반 노출) | FR-C03 | BE | 상 |
| T-44 | 모임 상세 정보 페이지 화면 | FR-C03 | FE | 상 |
| T-45 | 참여자 목록 조회 API | FR-C04 | BE | 상 |
| T-46 | 사용자 평균 별점 집계 조회 | FR-C04 | BE | 상 |
| T-47 | 후기 목록 조회 — 커서 페이지네이션 | FR-C04 | BE | 상 |
| T-48 | 참여자 프로필·후기 조회 화면 | FR-C04 | FE | 상 |
| T-49 | 일정 필터 (오늘·이번 주·직접 선택) 조회 쿼리 | FR-C05 | BE | 상 |
| T-50 | 일정 필터 UI (날짜 직접 선택 포함) | FR-C05 | FE | 상 |

### D. 참여·취소·내 모임 (FR-D01 ~ D04, D06)

| 작업 ID | 작업명 | 관련 FR | 담당 | 우선순위 |
|---------|--------|---------|------|---------|
| T-51 | 참여 신청 검증 (모임 존재→시작시간→중복→정원 순) | FR-D01 | BE | 상 |
| T-52 | 동시성 이중 방어 — 유니크 제약 + 서비스 중복 체크 (D-05) | FR-D01 | BE | 상 |
| T-53 | 즉시 APPROVED 생성 + participant_count 증가 (D-07) | FR-D01 | BE | 상 |
| T-54 | 참여/취소 버튼·상태 표시 UI | FR-D01 | FE | 상 |
| T-55 | 정원 초과 차단 + FULL 상태 전환 | FR-D02 | BE | 상 |
| T-56 | 마감 상태 프론트 UI (참여 버튼 비활성화) | FR-D02 | FE | 상 |
| T-57 | 참여 취소 API + 시작 30분 전 제한 검증 | FR-D03 | BE | 상 |
| T-58 | 취소 시 정원(participant_count) 자동 복구 | FR-D03 | BE | 상 |
| T-59 | 내 모임 목록 조회 (host/guest 분리) | FR-D04 | BE | 중 |
| T-60 | 내 모임 관리(host/guest) 화면 | FR-D04 | FE | 중 |
| T-61 | 오픈채팅 URL 접근 제어 (참여 확정자 외 서버 마스킹) | FR-D06 | BE | 중 |

### E. AI 모임 추천 (FR-E01)

| 작업 ID | 작업명 | 관련 FR | 담당 | 우선순위 |
|---------|--------|---------|------|---------|
| T-62 | 사용자 행동 로그 수집 | FR-E01 | BE | 중 |
| T-63 | BE→AI 추천 위임 (WebClient + 추천 요청 DTO) | FR-E01 | BE | 중 |
| T-64 | FastAPI 추천 API — Pydantic 스키마 + OpenAI 호출(콘텐츠 기반) | FR-E01 | AI | 중 |
| T-65 | 추천 전처리·후처리 모듈 분리 + conda 환경 고정 | FR-E01 | AI | 중 |
| T-66 | 추천 실패·무결과 시 최신순(LATEST) 자동 폴백 | FR-E01 | AI/BE | 중 |

## 2. 구현 프롬프트 작성 (implementation-prompt-writer)

작업마다 LLM에게 넘길 **구현 프롬프트**를 미리 작성했다. 이때 가이드라인의 "나쁜 활용 방식"(`설계해줘`, `만들어줘`)을 피하고, **이미 확정된 설계 결정을 컨텍스트로 주입**한 뒤 구체적 구현만 요청했다.

### 예시 — T-04 (참여 신청)

```
[컨텍스트 — 이미 확정된 결정]
- 동시성 제어는 DB 유니크 제약(uk_participations_gathering_user) +
  서비스 레이어 existsByUserAndGathering() 이중 방어로 한다. (DECISIONS.md D-05)
- 참여는 즉시 APPROVED 상태로 생성한다. (DECISIONS.md D-07)
- 정원 초과 시 Gathering.increaseParticipantCount()에서 FULL 상태로 전환한다.

[요청]
위 결정을 전제로 ParticipationService.participate(userId, gatheringId) 메서드를
구현해줘. 검증 순서는 ① 모임 존재 ② 시작시간 경과 여부 ③ 중복 참여 ④ 정원 여부.
각 실패 케이스마다 적절한 CustomException과 HTTP 상태코드를 매핑해줘.
```

이 프롬프트의 핵심은 **"어떻게 만들지(설계)"는 우리가 이미 정했고, LLM에게는 "정해진 대로 구현"만 맡긴다**는 점이다. 설계 결정권이 LLM으로 넘어가지 않는다.

### 예시 — T-08 (후기 작성)

```
[컨텍스트]
- 후기 작성 권한은 reviewer와 reviewee가 같은 FINISHED 모임에 APPROVED로
  함께 참여한 이력이 있을 때만 부여한다.
- 중복 후기는 uk_reviews_gathering_reviewer_reviewee로 막는다. (DECISIONS.md D-10)
- 24시간 작성 제한은 두지 않는다. FINISHED 상태 검증으로 갈음한다. (OPEN_QUESTIONS Q-02 → 결정됨)

[요청]
ReviewService.createReview(reviewerId, revieweeId, dto) 구현.
findFinishedCommonGatheringIds()로 공통 모임을 찾고, 가장 최근 모임 기준으로 후기를 저장해줘.
```

---

### 이 단계에서 사람이 통제한 지점

- LLM이 작업을 받기 전, **확정된 설계 결정을 프롬프트 컨텍스트에 명시적으로 주입**하여 임의 해석을 차단
- 작업을 FR 추적이 가능한 단위로만 쪼개어, **요구사항에 없는 기능이 백로그에 섞이는 것을 방지**
