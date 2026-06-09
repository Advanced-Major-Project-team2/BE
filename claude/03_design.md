# 03. design — 개념·구조 설계

> 사용 Skill: domain-modeling, architecture-planning, database-design
>
> 설계 원칙
>
> - 모든 설계 요소는 요구사항(FR)으로부터 추적 가능해야 한다.
> - MVP 범위를 초과하는 복잡한 인프라는 지양하고 구현 가능성을 우선한다.
> - 핵심 도메인 기능(회원가입, 모임 생성, 참여, 후기)은 단순성과 데이터 무결성을 최우선으로 설계한다.
> - AI 기능은 부가 기능으로 간주하여 핵심 도메인과 느슨하게 결합한다.

---

# A. Domain Modeling

본 시스템은 대학생 간 오프라인 모임 형성을 지원하는 플랫폼으로, 사용자(User), 모임(Gathering), 참여(Participation), 후기(Review)를 중심으로 구성된다.

도메인 모델은 다음과 같은 관계를 가진다.

text User ──(host)──< Gathering  User ──< Participation >── Gathering  User ──(reviewer)──< Review >──(reviewee)── User                        └──── Gathering  User ──< PreferredCategory >── Category  User ──< UserActionCollection  User ──< UserRecommendation 

---

## A-1. User

사용자의 계정 및 프로필 정보를 관리하는 핵심 엔티티이다.

### 책임

- 회원가입 및 로그인
- 학교 이메일 인증 상태 관리
- 프로필 정보 관리
- 관심 카테고리 관리
- 후기 공개 설정 관리

### 관련 요구사항

- FR-A01
- FR-A02
- FR-A03
- FR-A04

### 주요 속성

| 속성 | 설명 |
|--------|--------|
| email | 학교 이메일 |
| password | 암호화된 비밀번호 |
| nickname | 사용자 닉네임 |
| gender | 성별 |
| age | 나이 |
| enrollYear | 입학년도 |
| verified | 이메일 인증 여부 |

---

## A-2. Gathering

사용자가 생성하는 모임 정보를 관리한다.

### 책임

- 모임 생성
- 모임 수정
- 모임 삭제
- 정원 관리
- 참여자 수 관리
- 모집 상태 관리

### 관련 요구사항

- FR-B01
- FR-B02
- FR-B03
- FR-B04
- FR-B05
- FR-B06

### 상태 모델

text RECRUITING     ↓ FULL     ↓ FINISHED 

### 상태 설명

| 상태 | 설명 |
|--------|--------|
| RECRUITING | 모집 중 |
| FULL | 정원 마감 |
| FINISHED | 모임 종료 |

정원이 가득 찬 경우 FULL 상태로 자동 전환되며, 모임 종료 시간이 지나면 FINISHED 상태로 변경된다.

---

## A-3. Participation

사용자와 모임 사이의 참여 관계를 표현하는 연결 엔티티이다.

### 책임

- 모임 참여
- 참여 취소
- 역할 구분
- 참여 상태 관리

### 관련 요구사항

- FR-D01
- FR-D02
- FR-D03
- FR-D04
- FR-D06

### 역할

| 역할 | 설명 |
|--------|--------|
| HOST | 모임 생성자 |
| GUEST | 일반 참여자 |

### 참여 상태

| 상태 | 설명 |
|--------|--------|
| APPROVED | 참여 확정 |
| PENDING | 추후 승인제 확장용 |
| CANCELED | 참여 취소 |
PENDING과 관련된 내부협의는 D-07 참고
---

### 설계 결정: 즉시 참여 방식

본 서비스는 승인 대기 없이 즉시 참여하는 구조를 채택하였다.

사용자가 참여 요청 시 Participation 엔티티는 APPROVED 상태로 즉시 생성된다.

PENDING 상태는 현재 사용되지 않지만 향후 승인제 모임 기능 확장을 고려하여 유지하였다.

(→ DECISIONS.md D-07)

---

## A-4. Review

모임 종료 후 참여자 간 후기 작성을 담당한다.

### 책임

- 별점 기록
- 텍스트 후기 기록
- 후기 조회

### 관련 요구사항

- FR-B04
- FR-C04

### 작성 조건

- 동일 모임 참여자만 작성 가능
- 모임 종료 후 작성 가능
- 동일 사용자에 대한 중복 후기 불가

---

## A-5. Category

모임 분류를 위한 기준 엔티티이다.

### 책임

- 카테고리 목록 관리
- 관심사 분류 제공

### 관련 요구사항

- FR-C01
- FR-E01

---

## A-6. PreferredCategory

사용자의 관심 카테고리를 저장한다.

### 책임

- 사용자 선호도 저장
- 추천 시스템 입력 데이터 제공

### 관련 요구사항

- FR-A03
- FR-E01

---

## A-7. UserActionCollection

추천 시스템을 위한 사용자 행동 로그를 수집한다.

### 책임

- 모임 조회 기록
- 참여 기록
- 관심 행동 수집

### 관련 요구사항

- FR-E01

### 설계 의도

추천 서버가 운영 DB를 직접 분석하지 않고 행동 로그를 기반으로 사용자 선호를 분석할 수 있도록 설계하였다.

이를 통해 추천 로직과 핵심 도메인 로직을 분리하였다.

---

## A-8. UserRecommendation

AI 추천 결과를 저장한다.

### 책임

- 추천 결과 저장
- 추천 이력 관리

### 관련 요구사항

- FR-E01

---

# B. Architecture Planning

시스템은 3-Tier Architecture를 기반으로 구성하였다.

text [Browser]  ↓  [Next.js Frontend]  ↓  [Spring Boot Backend]  ├── MySQL ├── Redis ├── AWS S3 ├── SMTP └── FastAPI AI Server            ↓        OpenAI API 

---

## B-1. Frontend

### 기술 스택

- Next.js
- TypeScript
- TanStack Query
- Context API

### 책임

- 사용자 인터페이스 제공
- Access Token 관리
- API 통신

---

## B-2. Backend

### 기술 스택

- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA

### 책임

- 비즈니스 로직 수행
- 인증 및 인가
- 데이터 무결성 보장

---

## B-3. AI Server

### 기술 스택

- FastAPI
- Python

### 책임

- 모임 추천
- AI 기반 소개글 생성

---

### 설계 결정: AI 서버 분리

AI 기능은 OpenAI API 호출 및 추천 알고리즘 수행을 담당한다.

이를 Spring Boot와 분리함으로써 외부 API 장애가 핵심 도메인 기능에 영향을 주지 않도록 하였다.

또한 향후 ML 모델 도입 시 Python 생태계를 활용할 수 있도록 확장성을 확보하였다.

(→ DECISIONS.md D-08)

---

# C. Security Design

## C-1. 인증 구조

text Access Token + Refresh Token 

구조를 채택하였다.

### Access Token

- AuthContext 메모리 저장
- Authorization Header 첨부

### Refresh Token

- HttpOnly Cookie 저장
- Redis 기반 TTL 관리

---

## C-2. 이메일 인증

회원가입 시 학교 이메일 인증을 필수로 요구한다.

### 인증 흐름

text 회원가입  ↓  인증 메일 발송  ↓  인증 링크 클릭  ↓  Redis 토큰 검증  ↓  인증 완료 

---

## C-3. 오픈채팅 URL 보호

오픈채팅 URL은 참여 확정 사용자에게만 제공한다.

API 응답 생성 시 joined 여부를 검사하여 조건부 반환한다.

클라이언트 단 숨김 방식은 보안상 취약하므로 채택하지 않았다.

---

# D. Database Design

## D-1. 무결성 제약

### 참여 중복 방지

sql UNIQUE(gathering_id, user_id) 

목적

- 동일 사용자 중복 참여 방지
- FR-D01 만족

---

### 후기 중복 방지

sql UNIQUE(  gathering_id,  reviewer_id,  reviewee_id ) 

목적

- 동일 대상 중복 후기 방지
- FR-B04 만족

---

## D-2. participant_count 전략

Gathering 엔티티에 participant_count 컬럼을 직접 유지한다.

### 이유

- 인기순 정렬
- 정원 마감 판단
- COUNT 쿼리 제거

### 관련 요구사항

- FR-C02
- FR-D02

---

### 설계 결정

Redis 캐싱 또는 배치 집계 방식 대신 participant_count 직접 갱신 방식을 채택하였다.

현재 예상 트래픽 규모에서 가장 단순하면서도 안정적인 방식이라고 판단하였다.

(→ DECISIONS.md D-06)

---

## D-3. 동시성 제어

모임 참여 시 중복 참여 및 정원 초과를 방지해야 한다.

### 채택 방식

text 서비스 레이어 중복 체크  +  DB Unique Constraint 

### 검토 후 제외

- SELECT FOR UPDATE
- Optimistic Lock
- Redis 분산 락

현재 프로젝트 규모 대비 인프라 복잡도가 높다고 판단하였다.

(→ DECISIONS.md D-05)

---

# E. Recommendation Design

## E-1. 추천 방식

콘텐츠 기반 추천(Content-Based Filtering)을 채택하였다.

### 입력 데이터

- 선호 카테고리
- 나이
- 입학년도
- 참여 이력

### 추천 과정

text User  ↓  Spring Boot  ↓  FastAPI  ↓  OpenAI API  ↓  추천 결과 반환 

---

## E-2. Fallback 전략

AI 서버 장애 또는 추천 결과 부족 시

text LATEST 정렬 

결과를 반환한다.

이를 통해 추천 기능 장애가 서비스 사용 불가 상태로 이어지는 것을 방지한다.

---

# F. 주요 설계 결정 요약

| ID | 결정 |
|------|------|
| D-05 | DB Unique Constraint 기반 동시성 제어 |
| D-06 | participant_count 직접 관리 |
| D-07 | 즉시 참여 구조 채택 |
| D-08 | FastAPI AI 서버 분리 |
| D-09 | MySQL + Redis 이원화 저장소 구성 |

모든 설계 결정은 MVP 범위 내 구현 가능성, 유지보수성, 데이터 무결성 확보를 기준으로 이루어졌다.