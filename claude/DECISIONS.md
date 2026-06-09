# DECISIONS.md — 확정된 결정 로그

> 이미 **확정된 결정**만 기록한다. 가정이나 미결 질문은 여기 적지 않는다.
> 각 결정은 "왜 이걸 선택했는가"를 함께 남겨, 구현 단계에서 "왜 이렇게 했지?"라는 질문이 생겼을 때 돌아볼 수 있게 한다.

---

## [D-01] 시간·서비스 지역 Validation을 초기에 강하게 두지 않음
* **Status:** 확정
* **Context:** * MVP 초기에는 사용자 입력 패턴이 불명확하므로, 시간·지역에 대한 엄격한 검증을 미리 정의하기 어렵다.
* **Decision:** * 시간 및 서비스 지역에 대해 초기에는 크게 Validation을 하지 않는다. 사용자들의 실제 입력을 관찰한 뒤, 점차적으로 Validation을 강하게 가져간다.
* **Consequences:** * 모임 생성·탐색 로직의 시간·지역 제약은 느슨하게 시작하며, 운영 데이터 축적에 따라 단계적으로 강화된다.

## [D-02] 모든 모임을 1회성으로 제한, 정기 모임 개념 배제
* **Status:** 확정
* **Context:** * 플랫폼 기획 의도는 가벼운 참여를 전제로 하며, 인터뷰 OUT-04에서도 정기 모임 필요성이 낮게 확인되었다.
* **Decision:** * 모든 모임을 1회성으로 제한하고, 정기 모임 개념은 배제한다.
* **Consequences:** * 모임 생성·상태 관리 도메인에서 반복 일정·시리즈 모임 관련 설계가 불필요하다.

## [D-03] "첫 참여자 수 표시" 미채택, 참여자 프로필 미리보기로 대체
* **Status:** 확정
* **Context:** * 요구사항 검토 중 OUT-01 기능의 MVP 복잡도 대비 가치가 낮다고 판단되었다.
* **Decision:** * "첫 참여자 수 표시"는 미채택하고, 참여자 프로필 미리보기로 대체한다.
* **Consequences:** * 모임 상세 화면은 참여자 수 대신 프로필 기반 미리보기 UX로 구현된다.

## [D-04] "모임 분위기 필터" 미채택, 호스트 소개글로 대체
* **Status:** 확정
* **Context:** * OUT-02에서 모임 분위기는 정량화하기 어려운 주관 영역으로 분류되었다.
* **Decision:** * "모임 분위기 필터"는 미채택하고, 호스트 소개글로 대체한다.
* **Consequences:** * 탐색·필터 기능에 분위기 기반 정렬·필터는 포함되지 않는다.

## [D-05] 참여 동시성 제어를 DB 유니크 제약 + 서비스 레이어 중복 체크 이중 방어로 구현
* **Status:** 확정
* **Context:** * LLM이 SELECT FOR UPDATE·분산 락을 제안했으나, MVP 인프라 복잡도가 과다하다고 판단되어 거부되었다.
* **Decision:** * 참여 동시성 제어를 DB 유니크 제약과 서비스 레이어 중복 체크의 이중 방어로 구현한다.
* **Consequences:** * 분산 락 없이 DB 제약과 애플리케이션 레이어 검증으로 정원·중복 참여를 방어한다.

## [D-06] 인기순 정렬은 participant_count 컬럼 직접 집계
* **Status:** 확정
* **Context:** * LLM의 Redis 캐싱 제안은 MVP 범위를 초과하여 보류되었다.
* **Decision:** * 인기순 정렬은 participant_count 컬럼을 직접 집계하는 방식으로 구현한다.
* **Consequences:** * 별도 캐시 레이어 없이 DB 집계 쿼리로 인기순을 제공한다. 성능 가정은 A-03에 등록.

## [D-07] 참여는 즉시 APPROVED 생성, PENDING은 예약 상태로만 보존
* **Status:** 확정
* **Context:** * 즉시 참여(FR-D01) 구조를 채택하며, 호스트 승인제 모임은 향후 확장으로 남긴다.
* **Decision:** * 참여 신청 시 즉시 APPROVED 상태로 생성하고, PENDING은 예약 상태로만 보존한다.
* **Consequences:** * 현재 참여 플로우는 승인 대기 없이 완료되며, PENDING 상태는 확장용으로만 유지된다.

## [D-08] AI 기능을 독립 FastAPI 서버로 분리
* **Status:** 확정
* **Context:** * 외부 AI API의 지연·오류가 핵심 도메인 서비스로 전파되는 것을 막아야 했다.
* **Decision:** * AI 기능을 독립 FastAPI 서버로 분리한다.
* **Consequences:** * Spring Boot 도메인 서버와 AI 서버 간 API 호출로 결합도가 최소화된다.

## [D-09] 저장소를 MySQL(도메인) + Redis(인증 단기데이터)로 이원화
* **Status:** 확정
* **Context:** * TTL 자동 만료가 필요한 휘발성 인증 데이터의 특성을 고려했다.
* **Decision:** * 저장소를 MySQL(도메인 데이터)과 Redis(인증 단기 데이터)로 이원화한다.
* **Consequences:** * 도메인 영속 데이터와 인증 세션·토큰 등 휘발성 데이터가 각각 적합한 저장소에 분리된다.

## [D-10] 후기 중복을 uk_reviews_gathering_reviewer_reviewee 유니크 제약으로 차단
* **Status:** 확정
* **Context:** * FR-D01(참여)과 동일한 이중 방어 원칙을 후기 도메인에도 적용하기로 했다.
* **Decision:** * 후기 중복을 `uk_reviews_gathering_reviewer_reviewee` 유니크 제약으로 DB 레벨에서 차단한다.
* **Consequences:** * 서비스 레이어 중복 검증과 함께 DB 제약으로 동일 조합의 후기 생성이 방어된다.

## [D-11] 후기 공개/비공개 설정(reviewPublic) 추가
* **Status:** 확정
* **Context:** * 후기는 '사람에 대한 평가'로 프라이버시에 민감하며, NFR-11·페르소나 3 근거로 공개 범위 제어가 필요했다.
* **Decision:** * 후기 작성 시 공개/비공개를 선택할 수 있는 `reviewPublic` 설정을 추가한다.
* **Consequences:** * 후기 엔티티·API에 공개 여부 필드가 포함되며, 프로필 노출 로직에서 이를 반영해야 한다.

## [D-12] 상호 리뷰 작성 권한(Authorization) 조건 확정
* **Date:** 2026-05-14
* **Status:** 확정 (LLM 초기 초안 반려 후 재결정) — 사례 B
* **Context:** * 초기 구현 시, LLM이 `participationRepository.existsByUserId`를 사용해 '어떤 모임이든 참여 이력이 있으면 리뷰 작성 가능'으로 권한을 과대 해석했다. 이는 공동 참여·모임 종료·중복·자기 리뷰 조건을 모두 우회하는 인가 취약점이었다. 권한을 여는 조건은 도메인 요구사항과 정확히 일치해야 하며, 편의를 위한 단순화는 권한을 의도보다 넓게 연다.
* **Decision:**
  * 리뷰 작성은 단순히 참여 이력을 확인하는 것으로 끝나면 안 되며, Service Layer에서 다음 **4가지 조건을 모두 검증**하도록 강제한다.
    1. **자기 리뷰 금지:** `reviewerId != revieweeId`
    2. **모임 상태 검증:** 대상 모임(Gathering)의 Status == `FINISHED`
    3. **공동 참여 여부:** 리뷰어와 리뷰이 모두 해당 `gatheringId`의 승인된 참여자(Participant)여야 함
    4. **중복 리뷰 방지:** 동일 `gatheringId`, `reviewerId`, `revieweeId` 조합의 리뷰가 존재하지 않아야 함
* **Consequences:** * 단순 boolean 조회가 아닌 `Gathering`, `Participation`, `Review` 레포지토리를 복합적으로 조회하는 로직으로 변경됨.

## [D-13] Spring Security Role/Authority 기반 인가 미채택, 인증·인가 2층 분리
* **Status:** 확정 (LLM 초기 제안 거절 후 재결정) — 사례 A
* **Context:** * JWT 구현 시 LLM이 `ROLE_USER`/`ROLE_ADMIN` enum, `UsernamePasswordAuthenticationToken` 권한 부여, `hasRole()`/`@PreAuthorize` 기반 RBAC를 제안했다. 명분은 향후 확장성이었으나, (1) 서비스에 전역 다중 역할 요구가 없고 (2) 실제 인가는 리소스 소유자·참여자 판단(`userId` 대조)이며 (3) Role 체계를 도입해도 핵심인 소유권 검증은 서비스에서 또 해야 하는 이중 구조가 되어 과설계로 판단했다.
* **Decision:**
  * Spring Security Role/Authority 기반 인가는 채택하지 않는다. 인가를 다음 2층으로 분리한다.
  * **Spring Security 레벨:** 로그인 여부만 검증. `/api/v1/auth/**`, 회원가입, 일부 공개 GET만 `permitAll`, 나머지는 `.authenticated()`. `JwtAuthFilter`가 Bearer access token 검증 후 SecurityContext에 Authentication을 넣되, 권한 목록은 `Collections.emptyList()`로 비워 역할 판단을 하지 않는다.
  * **서비스 로직 레벨:** 소유자·참여자 등 세부 인가는 각 서비스 메서드에서 `userId`로 직접 판단한다. 컨트롤러는 `@AuthenticationPrincipal Long userId`로 인증 주체를 받는다.
  * **인증 토큰 구조:** 세션 정책 STATELESS. access token(30분)은 응답 body + `Authorization: Bearer`로 API 인증. refresh token(14일)은 HttpOnly·Secure·SameSite=Strict·Path=/ 쿠키로 전달. refresh/로그아웃 시 쿠키 JWT 검증 후 DB 저장값과 문자열 일치 확인, 재발급 시 refresh token rotation(DB 값 교체).
* **Consequences:** * `SecurityConfig`, `JwtAuthFilter`, `AuthController`에 위 구조가 반영된다. LLM이 기본 제안하는 RBAC 패턴을 그대로 채택하지 않는다. `application.yml`의 `jwt.expMin`은 현재 발급 로직에서 미사용.

## [D-14] 공개 API와 인증 API 경계 확정
* **Status:** 확정
* **Context:** * 비로그인 탐색(카테고리·홈·모임 목록)과 로그인 전용 기능(생성·수정·참여·리뷰 등)이 공존한다. 모든 API에 인증을 강제하면 탐색 흐름이 막히고, 과도한 공개는 데이터 변경·개인정보 노출 위험이 생긴다. LLM은 `SecurityConfig` 코드는 작성할 수 있으나, 경계 자체는 제품 정책·보안 요구사항 문제이다.
* **Decision:**
  * **공개(`permitAll`):** `/api/v1/auth/**`, 회원가입, 이메일 인증, 카테고리·홈·모임 목록 GET
  * **인증 필요(`.authenticated()`):** 모임 생성·수정, 참여·취소, 리뷰, 프로필 수정 등 사용자 상태 변경 또는 식별이 필요한 API
* **Consequences:** * `SecurityConfig`의 공개·인증 경계가 위 기준으로 고정된다. D-13의 Spring Security 레벨 인가와 함께 적용된다.

## [D-15] 호스트·참여자 도메인 권한 정책 확정
* **Status:** 확정
* **Context:** * 로그인 여부만으로 권한이 끝나지 않는다. LLM은 인증된 사용자면 요청을 처리하거나 참여 여부 하나로 권한을 판단하는 코드를 제안하기 쉽다. 호스트와 참여자의 책임 범위·리뷰 악용 방지는 도메인 정책으로 사람이 정해야 한다.
* **Decision:**
  * **호스트:** 모임 수정·삭제·마감 등 관리 기능은 호스트(`hostId`)에게만 허용
  * **참여자:** 참여·취소 등 제한된 기능만 수행 가능
  * **리뷰:** D-12의 4조건(공동 참여·FINISHED·중복 방지·자기 리뷰 금지) 적용
  * Spring Security 인증 여부와 별개로, 서비스에서 `userId`·`gatheringId`·참여 정보·호스트 여부를 확인하는 도메인 인가 로직을 둔다
* **Consequences:** * 리소스별 인가가 서비스 메서드에 분산 구현된다. D-13의 2층 인가 구조와 D-12의 리뷰 조건이 함께 동작한다.

## [D-16] 대규모 기능은 단위로 분할해 단계별 검증 후 진행 (점진적 구현)
* **Date:** 2026-05-14
* **Status:** 확정 (LLM 일괄 생성 방식 반려 후 재결정) — 사례 C
* **Context:**
  * JWT 인증 모듈 구현 시, LLM이 `JwtTokenProvider`(토큰 발급·검증), `JwtAuthFilter`(요청 토큰 검증·SecurityContext 주입), `SecurityConfig`(인가 설정)를 한 번의 응답으로 통째로 생성했다.
  * 빌드 시 컴파일 오류가 동시에 다수 발생했고(존재하지 않는 메서드 호출, `application.yml`에 없는 설정 키 추가 등), 출력량이 커서 원인 지점을 특정하기 어려웠다. 하나를 고치면 다른 곳에서 다시 오류가 나는 식으로 디버깅 비용이 과도했다.
  * 큰 기능을 한 번에 생성하면 검증 단위가 사라져, LLM 출력의 오류를 사람이 통제하기 어려워진다.
* **Decision:**
  * 한 번에 전체를 생성하지 않고, 기능을 **단위로 분할해 단계별로 구현·검증**한다. 인증 모듈은 다음 순서로 진행한다.
    1. **토큰 발급(`JwtTokenProvider`)** 먼저 구현 → 컴파일·실행로 payload(issuer, subject, type)가 의도대로 들어가는지 검증
    2. 1단계 통과 후 **토큰 검증 필터(`JwtAuthFilter`)** 진행
    3. 2단계 통과 후 **인가 설정(`SecurityConfig`)** 진행
  * 각 단계는 사람이 검증하고 승인(OK)한 뒤에만 다음 단계로 넘어간다.
* **Consequences:**
  * 구현 단계의 기본 작업 방식이 "일괄 생성"이 아닌 "단위 분할 → 단계별 검증" 루프로 고정된다.
  * 검증 단위가 작아져 오류 원인 특정이 쉬워지고, LLM 출력에 대한 사람의 통제 지점이 단계마다 확보된다.

## [D-17] 모임 상태 관리는 자동 전환만 사용, 수동 전환 미구현
* **Status:** 확정
* **Context:** * FR-B06 구현 과정에서 모임 상태를 호스트가 수동으로 변경할 수 있도록 할지 검토했다.
* **Decision:** * 모임 상태는 정원 및 종료 시점에 따라 자동 전환되도록 구현하며, 별도의 수동 전환 기능은 제공하지 않는다.
* **Consequences:** * 상태 변경 로직이 단순해지며, 호스트의 수동 조작으로 인한 상태 불일치 가능성을 제거한다.

## [D-18] 참여 취소는 모임 시작 30분 전까지만 허용
* **Status:** 확정
* **Context:** * FR-D03 구현 과정에서 모임 직전 취소로 인한 운영상 문제를 방지할 필요가 있었다.
* **Decision:** * 참여 취소는 모임 시작 30분 전까지만 허용한다.
* **Consequences:** * 모임 시작 직전 무분별한 취소를 방지할 수 있으며, 참여자 및 호스트의 일정 예측 가능성이 향상된다.

## [D-19] 후기 평균 별점·참여 횟수를 추천 가중치에 반영하지 않음
* **Status:** 확정
* **Context:** * FR-E01 추천 기능 고도화 과정에서 후기 평균 별점과 참여 횟수를 추천 점수에 반영하는 방안을 검토하였다.
* **Decision:** * 후기 평균 별점 및 참여 횟수는 추천 가중치에 반영하지 않는다.
* **Consequences:** * 악의적인 별점 조작이나 상호 평가를 통한 추천 왜곡 가능성을 줄일 수 있다. 추천은 카테고리 선호도와 행동 데이터 중심으로 유지된다.
---

## 결정 기록의 두 가지 목적

1. **구현 단계 분쟁 방지**: "왜 우리가 이걸 선택했지?"라는 질문이 생겼을 때 돌아볼 기록이다.
2. **LLM 의존 여부 자가 점검**: 결정 근거를 쓰다가 "왜 이걸 선택했는지 모르겠다"는 느낌이 들면, 그 결정은 이해 없이 LLM을 따른 것이다. 다시 검토한다.
