# 강쿠(Gangku) — Agentic Coding 적용 기록

> 대학생 관심사 기반 일회성 소모임 매칭 플랫폼
> 본 문서 묶음은 우리 팀이 이 프로젝트를 진행하면서 **Agentic Coding** 방식을 어떻게 적용했는지 기록한 것이다.

---

## 0. 이 문서가 말하려는 것

우리는 LLM에게 "소모임 매칭 서비스 만들어줘"라고 한 번에 맡기지 않았다. 그렇게 하면 LLM이 요구사항을 임의로 해석하고, 범위가 계속 넓어지며, 이전 결정이 사라지는 **Vibe Coding의 함정**에 빠진다.

대신 우리는 **목표 정의 → 요구사항 분해 → 설계 → 작업 분해 → 구현 → 검증·운영**의 단계를 명시적 산출물로 만들고, **각 단계마다 사람이 검토·승인한 뒤** 다음 단계로 넘어가는 **수동 Agentic Coding** 방식을 택했다.

핵심 원칙은 하나다.

> **한 번에 전체를 만들지 않는다. 한 단계씩 산출물을 만들고, 사람이 검토한 뒤 다음 단계로 넘긴다.**
> **결정은 DECISIONS.md, 가정은 ASSUMPTIONS.md, 미결 질문은 OPEN_QUESTIONS.md, 다음 단계 맥락은 context_packet.md에 남긴다.**

이 방식에서 **Agent는 작업자이고, 우리 팀은 오케스트레이터**다. Agent는 초안 작성·분석·비교·문서화·코드 생성을 돕지만, 어떤 Skill을 실행할지, 산출물이 충분한지, 수정할지 승인할지, 다음 단계로 넘어갈지는 우리가 결정했다.

---

## 1. 6단계 구조와 우리 프로젝트 매핑

| 단계 | 사용한 Skill | 우리 산출물 | 대응 문서 |
|------|-------------|------------|-----------|
| 1. 목표 정의 | `service-goal-definition`, `stakeholder-analysis` | 서비스 목표·시스템 목표·범위·성공 기준 | `01_service-goal-definition.md` |
| 2. 요구사항화 | `requirements-decomposition`, `mvp-scope-planning` | FR/NFR, 유스케이스, 수용 기준, MVP 우선순위 | `02_requirements-decomposition.md` (= SRS) |
| 3. 개념·구조 설계 | `domain-modeling`, `architecture-planning`, `database-design` | 도메인 모델, 3-tier+AI 서버 아키텍처, ERD | `03_design.md` (= 시스템 총괄 설계) |
| 4. 작업 분해 | `task-breakdown`, `implementation-prompt-writer` | 백로그, 구현 프롬프트 | `04_task-breakdown.md` |
| 5. 구현 | (프롬프트 기반 구현) | Spring Boot / Next.js / FastAPI 코드 | (실제 코드베이스) |
| 6. 검증·운영 | (테스트 전략, 코드 리뷰, 보안 검토) | 단위 테스트, 코드 리뷰, 보안·개인정보 검토 | `05_verification.md` |

---

## 2. 단계 간 기본 루프

각 Skill을 실행할 때마다 아래 루프를 반복했다.

```
Skill 실행
  → 산출물 초안 작성 (Agent)
  → 팀 검토 (사람)
  → 수정 또는 승인 (사람)
  → DECISIONS.md 기록
  → ASSUMPTIONS.md 기록
  → OPEN_QUESTIONS.md 기록
  → context_packet.md 갱신
  → 다음 Skill 실행
```

**중요: Skill을 호출했다고 해서 단계가 끝난 것이 아니다.** 산출물을 팀이 검토하고 승인해야 비로소 해당 단계가 완료된 것으로 봤다.

---

## 3. 4개 핵심 관리 문서

| 문서 | 역할 | 예시 |
|------|------|------|
| `DECISIONS.md` | **확정된 결정**만 기록 | "MVP에서 관리자 제재 기능(FR-F01)은 제외한다" |
| `ASSUMPTIONS.md` | **검증되지 않은 가정** 관리 | "동시 참여 요청 부하는 DB 유니크 제약으로 충분히 막힐 것이다" |
| `OPEN_QUESTIONS.md` | **답이 안 정해진 질문** 모음 | "후기 작성에 24시간 제한을 둘 것인가?" |
| `context_packet.md` | 단계 간 **맥락 압축 전달** | 현재까지의 목표·범위·확정 기술 스택 요약 |

### 문서 간 교차 참조 규칙

`OPEN_QUESTIONS.md`에서 `Status: 닫힘`인 항목은 답이 확정된 질문이다. **답의 상세 내용은 해당 항목의 `Resolution`에 적힌 ID를 따라 다른 문서에서 확인한다.**

| 닫힘 유형 | 참조 문서 | 예시 |
|----------|----------|------|
| 결정으로 닫힘 | `DECISIONS.md`의 D-xx | Q-01 → D-07 (즉시 참여) |
| 가정으로 전환 | `ASSUMPTIONS.md`의 A-xx | Q-02 → A-04 (24시간 제한 없음) |

`context_packet.md`는 이 규칙을 반영해 **열린 질문만** 발췌하고(섹션 6), 닫힌 질문의 결론은 `DECISIONS.md`(섹션 4) 또는 `ASSUMPTIONS.md`(섹션 5) 발췌로 옮긴다.

이 문서들이 있었기 때문에, LLM이 이전 결정을 잊거나(예: 제외했던 기능을 다시 제안), 검증되지 않은 가정을 사실처럼 처리하거나, 범위를 임의로 넓히는 것을 막을 수 있었다.

---

## 4. 파일 목록

```
00_README.md                        ← 현재 문서
01_service-goal-definition.md       ← 1단계: 목표 정의
02_requirements-decomposition.md    ← 2단계: 요구사항화
03_design.md                        ← 3단계: 설계
04_task-breakdown.md                ← 4단계: 작업 분해
05_verification.md                  ← 6단계: 검증·운영
DECISIONS.md                        ← 확정 결정 로그
ASSUMPTIONS.md                      ← 가정 로그
OPEN_QUESTIONS.md                   ← 미결 질문 로그
context_packet.md                   ← 단계 간 맥락 전달
```
