# RE:LOOP 상세 Task 문서 v1

| 항목 | 내용 |
|---|---|
| 문서명 | RE:LOOP 상세 Task 문서 |
| 파일 | `SRS_Drafts/06_TASKS_RELOOP_v1_3.md` (요청 파일명 `06_TASKS_Travel_v1.md`를 RE:LOOP에 맞게 바꿨다. 이전 판: `06_TASKS_RELOOP_v1_2.md`) |
| 버전 | v1.3 (상위 문서 SRS v1.7·PRD v3.6, 출시 기준 개수 변경, 18장) |
| 작성일 | 2026-10-24 |
| 상태 | 초안 (검토 대기) |
| 작성 | 팀 RE:LOOP |
| 기준 SRS | `SRS_Drafts/05_SRS_RELOOP_v1_7.md` (v1.3 승인본 + 편집 수정 + D-63~D-65). 이 문서를 쓰면서 SRS는 고치지 않았다 |
| 기준 Task 지도 | 2026-10-24 채팅에서 승인한 Task 지도 (11개 범주, 71개 Task) |
| 상위 PRD | `reroop_prd_v3_6.md` (Approved 2026-10-24, 법률 검토 조건부) |

---

## 0. 이 문서를 읽는 법

### 0-1. 작성 원칙

| # | 원칙 |
|---|---|
| 1 | SRS v1.7의 **MVP 범위 요구사항만** Task로 만들었다. MVP 이후(INTAKE-011·012, PRESERVE-010, ADMIN-008·010·011, API-14·21·25·30·31·32), 운영 절차로 이관(ADMIN-003), 삭제(SEC-003)는 만들지 않았다. SRS에 없는 기능은 넣지 않았다 |
| 2 | 각 Task는 선행 Task가 만든 **계약·스키마·공통 함수만 가정**하고, 자기 Acceptance Criteria(AC)와 Verification으로 끝낼 수 있게 나눴다 |
| 3 | AC는 가능한 한 SRS의 Test Case(TC)에 연결했다. 검증 방법이 Test인 TC는 11장의 **TEST Task에서 자동 테스트로 실행**한다. Inspection·Analysis·Demonstration TC는 점검표나 시연으로 확인한다 |
| 4 | 기술 스택(OQ-21)이 정해지지 않아 "예상 수정 영역"은 **논리 모듈 이름**이다 (예: `api/requests`). 스택이 정해지면 실제 경로로 바꾼다 |
| 5 | 배치 순서: **Contract → Data → Mock·Fixture → Query → Command** → Security·Privacy → Background Job → Performance·Observability → UI → Content·Operations → Test |
| 6 | 병렬 표기: ⛔ = 같은 파일·모듈을 동시에 고칠 가능성이 높아 병렬 실행 불가 (충돌 대상을 적음). ✅ = 선행 Task만 끝나면 병렬 실행 가능 |
| 7 | Depends on과 Blocks에는 **직접 선행·후행 Task만** 적었다. 다른 Task를 거쳐 이미 따라오는 관계는 생략했다. Blocks는 Depends on에서 자동으로 계산했으므로 두 칸은 항상 서로 맞는다 |
| 8 | UI Task는 계약(API Contract)과 목 서버(MOCK-05)에만 의존한다. 실제 백엔드와 연결된 동작은 TEST Task가 해당 Command·Query와 UI를 함께 의존해 확인한다 |

### 0-2. 공통 Definition of Done

모든 구현 Task에 적용한다. SRS 10-1절을 그대로 옮기고, Task 단위 조건 두 개(DoD-8·9)를 붙였다. 각 Task의 DoD 칸에는 이 목록 외에 추가로 필요한 것만 적었다.

| ID | 조건 | 근거 |
|---|---|---|
| DoD-1 | 요구사항의 처리 규칙과 "MVP 범위 조정" 행대로 구현됐다 | SRS 10-1 #1 |
| DoD-2 | 연결된 MVP Test Case가 모두 작성되고 통과했다 (정상·실패 모두) | SRS 10-1 #2 |
| DoD-3 | 권한 검사(로그인, 본인 의뢰, 해당 크리에이터, 승인된 운영자, 제품 책임자)가 테스트로 확인됐다 | SRS 10-1 #3 |
| DoD-4 | 상태가 바뀌는 동작은 상태 모델(SRS 7-2)의 허용 동작표를 지키고, 허용되지 않은 동작은 `INVALID_STATE`로 거부된다 | SRS 10-1 #4 |
| DoD-5 | 감사 로그 대상 행위(REQ-NFR-SEC-004)는 로그가 남는 것을 확인했다 | SRS 10-1 #5 |
| DoD-6 | 오류 응답이 공통 형식과 오류 코드(SRS 8-2)를 따르고, 메시지에 개인정보가 없다 | SRS 10-1 #6 |
| DoD-7 | SRS와 다르게 구현한 것이 없거나, 다른 점이 변경 요청으로 승인됐다 | SRS 10-1 #7 |
| DoD-8 | 이 문서의 AC가 모두 충족됐고, Blocks에 적힌 Task가 쓸 산출물(계약·스키마·함수)이 확정됐다 | Task 단위 |
| DoD-9 | 다른 Task 소유 파일을 고쳤다면 그 Task 담당자와 합의한 기록이 있다 (12장 충돌 규칙) | Task 단위 |

### 0-3. 실행 순서 (Wave)

아래 표는 각 Task의 Depends on에서 자동으로 계산했다. 같은 Wave 안의 Task는 의존 관계가 없으므로 동시에 시작할 수 있다. 단, ⛔ 표시된 Task끼리는 13장 충돌 규칙에 따라 순서를 정해 한 명씩 진행한다.

| Wave | Task | 수 |
|---|---|---|
| W0 | (외부) OQ-21 기술 스택 결정, 법률 검토(R6) 진행 | — |
| W1 | API-C01 · DATA-01 · SEC-T05 · JOB-04 · OBS-T02 · OPS-T03 | 6 |
| W2 | API-C02 · API-C03 · API-C04 · API-C06 · DATA-02 · DATA-05 · DATA-06 · MOCK-01 · OBS-T03 | 9 |
| W3 | API-C05 · DATA-03 · MOCK-02 · MOCK-04 · Q-01 · Q-04 · SEC-T01 · SEC-T04 · OPS-T02 | 9 |
| W4 | DATA-04 · MOCK-05 · CMD-01 · CMD-02 · CMD-14 · SEC-T02 · JOB-03 | 7 |
| W5 | MOCK-03 · Q-02 · Q-03 · CMD-03 · CMD-08 · CMD-12 · JOB-01 · UI-01 | 8 |
| W6 | CMD-04 · CMD-06 · CMD-07 · CMD-09 · CMD-11 · CMD-15 · SEC-T03 · UI-02 · UI-03 · UI-04 · UI-06 · UI-07 · UI-09 · UI-10 | 14 |
| W7 | CMD-05 · CMD-10 · CMD-13 · UI-05 · UI-08 · OPS-T04 · TEST-04 · TEST-06 | 8 |
| W8 | JOB-02 · TEST-01 · TEST-02 · TEST-03 · TEST-05 | 5 |
| W9 | OPS-T01 · TEST-07 | 2 |
| W10 | OBS-T01 | 1 |
| W11 | TEST-08 | 1 |
| W12 | TEST-09 | 1 |

### 0-4. 외부 차단 요인

| 요인 | 막히는 Task | 처리 |
|---|---|---|
| OQ-21 기술 스택 미정 | DATA 전체, SEC-T05, JOB-04, OBS-T02, 모든 "예상 수정 영역"의 실제 경로 | 설계 단계에서 결정. 결정 전에는 API Contract, OPS-T02(사례 수집), OPS-T03(임시 문구)만 진행 |
| 법률 검토(R6) 미완료 | OPS-T03 (동의·책임 안내 문구), SEC-T03 (연락처 공개 시점 D-60은 Q2 결과로 바뀔 수 있음), JOB-02 (보관 기간) | 문구는 버전을 붙여 임시 문구로 개발하고, 회신 뒤 문구·기간만 교체 |

---

## 1. API Contract

계약 Task의 산출물은 API 명세 파일(형식은 설계 단계에서 정함, 예: OpenAPI)과 예시 요청·응답이다. 구현은 하지 않는다. 계약이 확정되면 MOCK-05가 목 서버를 띄우고, Query·Command·UI Task는 이 계약을 기준으로 병렬 진행한다.

### API-C01. 공통 API 계약: 오류 형식·오류 코드·공통 자료형

| 항목 | 내용 |
|---|---|
| 목적 | 모든 API가 같은 오류 형식과 오류 코드, 같은 금액·날짜 형식을 쓰도록 먼저 고정한다. 그래야 나머지 계약·구현 Task가 서로 기다리지 않고 진행할 수 있다 |
| SRS References | SRS 8-2 오류 코드, REQ-FUNC-AUTH-001, REQ-FUNC-STATE-001, SRS 10-1 #6, D-62(금액 형식, D-32 승인), DS-01(HTTP 상태 제안) |
| 예상 수정 영역 | `contracts/common`, `contracts/errors` |
| Depends on | — |
| Blocks | API-C02, API-C03, API-C04, API-C06, CMD-01 |
| 병렬 실행 | ⛔ 다른 API-C Task보다 먼저 단독으로 끝낸다. 오류 코드 목록은 모든 계약이 참조한다 |
| 충돌 주의 | 다른 계약 Task에서 새 오류 코드가 필요하면 `contracts/errors`를 직접 고치지 말고 이 Task 담당자에게 변경 요청한다. SRS 8-2에 없는 코드는 SRS 변경 요청 없이 추가하지 않는다 |

**Scope**
- 공통 오류 응답 형식: 오류 코드, 사람이 읽는 메시지, **빠진·미충족 항목 목록** 필드 (INTAKE-002 "빠진 항목 전부 표시", JUDGE-005 "빈 항목 표시", PRICE-002 "빠진 항목 표시", PRESERVE-006 "미충족 항목 표시"를 한 형식으로 받는다)
- SRS 8-2의 MVP 오류 코드 23개와 HTTP 상태 매핑 (`SUBMISSION_LIMIT_EXCEEDED`는 MVP 이후라 제외)
- 공개 API 표시: 공개 조회(API-10·11·13)는 로그인 없이 호출할 수 있고 `AUTH_REQUIRED` 대상이 아니다 (SRS 8-2, D-63)
- 공통 자료형: 식별자, 날짜시각(시간대 포함), **금액 = 원 단위 정수, 가격 범위 = 하한·상한** (D-62), 의뢰 상태 8개와 종료 사유 4개 열거값

**Out of Scope**
- 개별 API 요청·응답 본문 (API-C02~C06)
- 인증 방식 자체 (SEC-T01에서 설계 결정)
- MVP 이후 오류 코드

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 계약의 오류 코드 집합이 SRS 8-2의 MVP 코드 23개와 정확히 같고, HTTP 상태도 표와 같다 | 계약 대조 스크립트 (코드 이름·상태 집합 비교) |
| AC2 | 오류 응답 하나로 누락 항목 여러 개를 돌려줄 수 있다 | 계약 예시 검사: INTAKE-002 누락 3개 예시가 형식에 맞음 |
| AC3 | 오류 응답 형식에 고객 이메일·휴대폰·사진 경로 같은 개인정보 필드가 없다 | 계약 리뷰 점검표 (DoD-6) |
| AC4 | 금액과 가격 범위가 원 단위 정수, 하한·상한 구조로만 정의돼 있다 | 계약 린트 규칙 |

**Verification**
- 계약 파일 린트 통과
- AC1 대조 스크립트 통과 (SRS 8-2 표를 읽어 비교)
- 계약 리뷰 1회 (AC3)

**Definition of Done**
- 공통 DoD-6·7·8
- 계약 파일이 저장소에 있고 버전이 붙어 있다

---

### API-C02. 계정 API 계약 (가입·초대·탈퇴·운영자 해제·계정 비활성화)

| 항목 | 내용 |
|---|---|
| 목적 | 계정 생명주기 API의 요청·응답·오류를 확정해 계정 Command와 UI가 같은 계약으로 일하게 한다 |
| SRS References | API-22·26·27·28·29·33, REQ-FUNC-AUTH-001, REQ-FUNC-AUTH-002, REQ-FUNC-AUTH-003, REQ-FUNC-AUTH-004, REQ-FUNC-ADMIN-009, REQ-FUNC-ADMIN-012, E-01·02·03·15, SRS 7-1a·7-1b, D-49 |
| 예상 수정 영역 | `contracts/accounts` |
| Depends on | API-C01 |
| Blocks | MOCK-05, SEC-T01 |
| 병렬 실행 | ✅ API-C03·C06과 병렬 가능 |
| 충돌 주의 | 로그인·로그아웃 엔드포인트는 SRS 8-1에 없다. AUTH-001 처리 규칙 5에 따라 인증 기술은 설계에서 정하므로, SEC-T01과 함께 정하고 이 계약 파일에 넣는다 (두 Task가 같은 파일을 고치지 않도록 이 Task가 소유) |

**Scope**
- API-26 고객 가입: 이메일, 비밀번호, 휴대폰 번호 모두 필수 (휴대폰 소유 인증 없음)
- API-27 초대 생성: 이메일, 역할(크리에이터/운영자). **응답으로 초대 링크를 돌려주고 이메일은 보내지 않는다**
- API-28 초대 수락: 토큰, 비밀번호, 크리에이터면 활동명·짧은 소개 (D-49). 운영자는 수락 즉시 승인된 것으로 본다
- API-29 고객 탈퇴: `WITHDRAWAL_BLOCKED` 응답에 막는 의뢰의 식별 정보 포함
- API-22 운영자 해제, API-33 고객·크리에이터 비활성화·재활성화 (사유 선택)
- 로그인·로그아웃 계약 (인증 방식은 SEC-T01의 설계 결정을 따름)

**Out of Scope**
- API-21 운영자 별도 승인 (MVP 이후, 초대 수락 = 승인)
- 초대 이메일 발송 (IF-07은 MVP에서 쓰지 않음)
- 비밀번호 규칙, 이메일 소유 확인 방식 (AUTH-002 처리 규칙 4, 설계 단계)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 가입 요청의 세 필드가 필수이고, 누락이면 `VALIDATION_FAILED`, 중복 이메일이면 `ACCOUNT_EXISTS`로 정의돼 있다 | TEST-05: TC-AUTH-002-01~03 |
| AC2 | 초대 생성 응답에 초대 링크가 있고 이메일 발송 관련 필드가 없다 | TEST-05: TC-AUTH-003-01 |
| AC3 | 쓴 링크·만료 링크 수락이 `INVITATION_INVALID`로 정의돼 있다 | TEST-05: TC-AUTH-003-02 |
| AC4 | 탈퇴 거부 응답이 막는 의뢰를 알려준다 | TEST-05: TC-AUTH-004-02 |
| AC5 | 비활성화·재활성화가 제품 책임자 전용이며 그 외는 `FORBIDDEN_ROLE`, 없는 계정은 `NOT_FOUND`로 정의돼 있다 | TEST-05: TC-ADMIN-012-01~04 |
| AC6 | 운영자 해제가 제품 책임자 전용으로 정의돼 있다 | TEST-05: TC-ADMIN-009-02·03 |

**Verification**
- 계약 린트 통과, MOCK-05에서 위 시나리오의 예시 응답이 나옴
- 계약 리뷰: 응답에 비밀번호·해시가 절대 포함되지 않음

**Definition of Done**
- 공통 DoD-6·7·8

---

### API-C03. 메뉴 API 계약 (공개 조회·등록·수정·공개·비공개)

| 항목 | 내용 |
|---|---|
| 목적 | 메뉴와 가격 표시 규칙을 계약으로 고정해 메뉴 조회·변경 구현과 화면이 같은 필드를 쓰게 한다 |
| SRS References | API-10·11·12·16·17·18, REQ-FUNC-PRICE-001, REQ-FUNC-PRICE-002, REQ-FUNC-PRICE-005, REQ-FUNC-PRICE-006, REQ-FUNC-PRICE-007, REQ-NFR-CONTENT-003, D-44, D-49, R-91 |
| 예상 수정 영역 | `contracts/menus` |
| Depends on | API-C01 |
| Blocks | MOCK-05, Q-01, CMD-12 |
| 병렬 실행 | ✅ API-C02·C06과 병렬 가능 |
| 충돌 주의 | — |

**Scope**
- 메뉴 필드 (D-49): 메뉴명, 설명(선택), 결과물 종류, 기본가격 또는 가격 범위, 추가비용 발생조건 또는 **'추가비용 없음'** (D-44), 예상 제작기간 범위(선택, 참고용), 크리에이터 활동명·소개. 크리에이터 연락처·주소는 넣지 않는다
- API-10 목록: 공개 메뉴만, 검색·필터 없음. API-11 상세: 비공개면 `NOT_FOUND`
- API-16 등록(새 메뉴는 비공개), API-17 수정(공개 중 가격 비우기 → `MENU_PRICE_MISSING`)
- API-12 공개(`MENU_PRICE_MISSING`, `EXTRA_COST_CONDITIONS_MISSING`, 빠진 항목 표시), API-18 비공개. 같은 요청을 반복하면 변경 없이 성공 (R-91)
- 다른 크리에이터의 메뉴 변경 → `FORBIDDEN_ROLE`

**Out of Scope**
- 메뉴 검색·필터, 자동 견적 (SC-OUT-12, CON-01)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 상세·목록 응답에 가격과 추가비용 조건(또는 '추가비용 없음')이 있고, 비공개 메뉴는 `NOT_FOUND` | TEST-04: TC-PRICE-001-01·02, TC-PRICE-006-01·02 |
| AC2 | 공개 거부 두 코드와 빠진 항목 목록이 정의돼 있다 | TEST-04: TC-PRICE-002-01~04 |
| AC3 | 등록 응답의 공개 상태가 비공개이고, 남의 메뉴 수정과 공개 중 가격 비우기가 거부로 정의돼 있다 | TEST-04: TC-PRICE-005-01~03 |
| AC4 | 비공개 전환과 반복 요청의 성공 응답이 정의돼 있다 | TEST-04: TC-PRICE-007-01 |

**Verification**
- 계약 린트 통과, MOCK-05 예시 응답 확인
- 가격 필드가 모두 크리에이터 입력값이고 계산 필드가 없음을 리뷰 (CONTENT-003)

**Definition of Done**
- 공통 DoD-6·7·8

---

### API-C04. 의뢰 API 계약 (사진 업로드·제출·조회·종료·추가정보 제출)

| 항목 | 내용 |
|---|---|
| 목적 | 의뢰의 입력·조회 계약을 고정한다. 특히 API-03의 **역할별 응답 범위**와 **연락처 공개 시점(D-60)**을 계약 단계에서 확정한다 |
| SRS References | API-01·02·03·19·20·24, REQ-FUNC-INTAKE-001~010 (009는 D-52 축소), REQ-FUNC-PRESERVE-001, REQ-FUNC-STATUS-001, REQ-FUNC-STATE-002, REQ-FUNC-ADMIN-001, REQ-FUNC-ADMIN-005, REQ-NFR-PRIV-001, D-41, D-43, D-60, SRS 7-2 표시 이름 대응표 |
| 예상 수정 영역 | `contracts/requests` |
| Depends on | API-C01 |
| Blocks | API-C05, CMD-02 |
| 병렬 실행 | ⛔ API-C05와 병렬 불가 (API-03 응답에 API-C05가 정의하는 판정·보존·가격 하위 구조가 들어감) |
| 충돌 주의 | API-03 응답 본문은 이 Task가 뼈대를, API-C05가 판정 하위 구조를 정한다. API-C04를 먼저 끝내고 API-C05가 이어서 같은 파일의 하위 구조만 추가한다 |

**Scope**
- API-01 사진 업로드: JPG·PNG·HEIC, 장당 10MB (`FILE_TOO_LARGE`, `UNSUPPORTED_FILE_TYPE`, `UPLOAD_FAILED`), 응답 = 사진 식별자
- API-02 제출: 메뉴, 사진 식별자 1~10개, 소재, 손상 상태, 보존 요소 1개 이상(종류 = 로고·프린트·포켓·패턴·기타, 위치·설명, 필수 여부, '기타'는 설명 필수 — D-43), 희망 결과물, 크기(선택), 개인정보 동의와 안내문 버전. 오류: `VALIDATION_FAILED`(누락 목록), `PHOTO_NOT_FOUND`(남의 사진과 없는 사진을 구분하지 않음), `CONSENT_REQUIRED`, `SAVE_FAILED`, 비공개 메뉴 거부
- API-03 조회 역할별 응답:
  - 고객 본인: 제출 내용, **표시 이름**(7-2 대응표), 종료 사유, 완료된 판정만, 최초 표시가격·현재 예상가격·변경금액·변경사유, 요소별 보존 판정·변경 범위, 재확인 필요 여부
  - 해당 크리에이터: 제출 항목 전체. **고객 휴대폰 번호는 의뢰가 '고객 확인 완료'에 처음 도달한 뒤에만** 포함하고, 그 뒤에는 계속 포함 (D-60)
  - 승인된 운영자: 사진·연락정보 포함
  - 그 외: `FORBIDDEN`(남의 고객) 또는 `FORBIDDEN_ROLE`
- API-19 고객 종료: 상태에 따라 종료 사유 '고객 취소' 또는 '진행 안 함'
- API-20 운영자 무응답 종료: 메모 선택
- API-24 추가정보 제출: 사진 0~10장과 설명 중 하나 이상

**Out of Scope**
- 판정·보존 판정·가격 하위 구조 (API-C05)
- API-32 제출 후 수정, 하루 제출 제한 (MVP 이후)
- 사진 유형 표시·촬영 가이드 (SC-OUT-14)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 제출 필수 항목·사진 수·보존 요소 규칙과 오류 코드가 계약에 있다 | TEST-02: TC-INTAKE-001-01·02, TC-INTAKE-002-01~05, TC-PRESERVE-001-01~03 |
| AC2 | 남의 사진 식별자와 없는 식별자가 같은 응답으로 정의돼 있다 | TEST-02: TC-INTAKE-007-01·02 |
| AC3 | 동의 없는 제출이 `CONSENT_REQUIRED`이고, 동의 기록에 안내문 버전이 있다 | TEST-02: TC-INTAKE-008-01·02 |
| AC4 | API-03 역할별 응답 필드표가 계약에 있고, 크리에이터 응답의 휴대폰 번호 포함 조건이 D-60대로 적혀 있다 | TEST-05: TC-PRIV-001-01·02, TC-INTAKE-005-01·02, TC-INTAKE-006-01·02 |
| AC5 | 상태가 표시 이름으로 나간다 | TEST-02: TC-STATUS-001-01~03 |
| AC6 | 종료 두 API의 허용 상태와 오류가 정의돼 있다 | TEST-01: TC-STATE-002-01~03 / TEST-03: TC-ADMIN-005-01·02 |
| AC7 | 추가정보 제출의 입력 규칙과 오류가 정의돼 있다 | TEST-02: TC-INTAKE-010-01~03 |

**Verification**
- 계약 린트 통과, MOCK-05에서 역할별 예시 응답 3종(고객·크리에이터 동의 전후·운영자) 확인
- 계약 리뷰: 운영자 목록과 달리 API-03만 사진·연락정보를 담는지 확인

**Definition of Done**
- 공통 DoD-6·7·8
- API-03 역할별 응답 필드표가 계약 문서에 표로 있다

---

### API-C05. 판정·보존·가격·동의·제작 API 계약

| 항목 | 내용 |
|---|---|
| 목적 | 고객 동의 무결성(D-05)에 관련된 API 계약을 한 번에 고정한다. 동의 무효화 응답 필드를 모든 변경 API에 같은 이름으로 둔다 |
| SRS References | API-04·05·06·07·08·09·23, REQ-FUNC-JUDGE-001~008, REQ-FUNC-PRESERVE-002~009, REQ-FUNC-PRICE-003, REQ-FUNC-PRICE-008, REQ-FUNC-PRICE-009, REQ-FUNC-STATE-003, REQ-FUNC-STATE-004, REQ-FUNC-ADMIN-004, D-05, D-22, D-37, D-58 |
| 예상 수정 영역 | `contracts/judgments`, `contracts/requests`(API-03 하위 구조) |
| Depends on | API-C04 |
| Blocks | MOCK-05, Q-02, CMD-04, CMD-08 |
| 병렬 실행 | ⛔ API-C04 뒤에 실행 (같은 `contracts/requests` 파일) |
| 충돌 주의 | API-03 응답 뼈대는 바꾸지 않고 하위 구조만 추가한다 |

**Scope**
- API-04 판정 저장·완료: 판정값 3개 중 하나, 가격 범위(하한·상한), 적용조건, 조건부 사유, 추가조건, 불가 사유(D-22), 완료 여부. 오류 `JUDGMENT_INCOMPLETE`(빈 항목 목록), `VALIDATION_FAILED`, `FORBIDDEN_ROLE`, `INVALID_STATE`
- API-05 추가정보 요청: 요청 내용 필수
- API-06 요소별 보존 판정: 판정값 3개 중 하나, '조건부 가능'이면 변경 범위 필수(`CHANGE_SCOPE_REQUIRED`)
- API-07 고객 동의: `PRESERVATION_INCOMPLETE`, `INVALID_STATE`, `FORBIDDEN`
- API-08 제작 시작: `PRESERVATION_INCOMPLETE`, `CUSTOMER_CONFIRMATION_REQUIRED`, 미충족 항목 표시
- API-09 가격 변경: 새 예상가격, 변경사유(`PRICE_CHANGE_REASON_REQUIRED`). 응답에 변경금액. **차이율은 응답에 넣지 않는다** (PRICE-009 MVP 범위 조정)
- API-04·06·09 응답의 `customerConfirmationInvalidated`
- API-23 제작 완료 기록 (Must, v1.4)
- API-03 하위 구조: 판정, 요소별 보존 판정(필수 요소 '불가' 강조 정보 — D-37), 가격 변경 기록, 고객 확인 상태

**Out of Scope**
- API-31 재검토 요청 (MVP 이후)
- 판정 '사진만으로 판단 불가' 수동 표시 입력 (JUDGE-008 MVP 범위 조정으로 제외, 자동 표시만)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 판정값별 필수 항목과 `JUDGMENT_INCOMPLETE`가 정의돼 있다 | TEST-03: TC-JUDGE-001-01·02, TC-JUDGE-002-01·02, TC-JUDGE-003-01·02, TC-JUDGE-004-01·02, TC-JUDGE-005-01·02 |
| AC2 | 보존 판정 3값과 변경 범위 필수 규칙이 정의돼 있다 | TEST-03: TC-PRESERVE-002-03, TC-PRESERVE-004-01·02 |
| AC3 | 동의·제작 시작의 오류 코드가 정의돼 있다 | TEST-03: TC-PRESERVE-005-02, TC-PRESERVE-006-01·02 |
| AC4 | 변경 API 세 개가 같은 이름의 무효화 필드를 돌려준다 | TEST-03: TC-PRESERVE-008-01·02 |
| AC5 | 가격 변경 응답에 변경금액이 있고 차이율은 없다 | TEST-04: TC-PRICE-009-01·02 |
| AC6 | 제작 완료 API가 정의돼 있다 | TEST-01: TC-STATE-004-01·02 |

**Verification**
- 계약 린트 통과, MOCK-05 예시 응답 확인
- 계약 리뷰: 운영자 역할이 API-04·06을 호출하면 `FORBIDDEN_ROLE`인지 (ADMIN-004)

**Definition of Done**
- 공통 DoD-6·7·8

---

### API-C06. 사례·운영자 목록 API 계약

| 항목 | 내용 |
|---|---|
| 목적 | 사례 카드 조회와 운영자 최소 목록의 응답 형식을 고정한다 |
| SRS References | API-13, API-15, REQ-FUNC-CASE-001, REQ-FUNC-CASE-002, REQ-FUNC-ADMIN-007, REQ-NFR-CONTENT-001, REQ-NFR-CONTENT-002, D-20, D-50, DP-03 |
| 예상 수정 영역 | `contracts/cases`, `contracts/admin` |
| Depends on | API-C01 |
| Blocks | MOCK-05, Q-03, Q-04 |
| 병렬 실행 | ✅ API-C02·C03과 병렬 가능 |
| 충돌 주의 | — |

**Scope**
- API-13: 원본·완성품 사진, 의류 종류·소재·상태·보존 요소·가격 범위·제작기간·불가 조건 일곱 항목을 **고정 순서**로, 항목마다 값 또는 '확인 필요'·'미제공' 표시, 사례 출처 1개, 연결 메뉴가 공개 중이면 링크 (D-50). 로그인 없이 조회 (D-63)
- API-15: 의뢰 번호, 상태(종료 사유 포함), 제출 시각, 제출 후 경과 시간. 최신 제출순, 검색·필터 없음. **사진·연락정보 없음** (DP-03)

**Out of Scope**
- API-14 사례 등록, API-25 사례 수정·내림 (MVP 이후. 사례는 시드 데이터)
- 사례 검색·필터 (D-23)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 사례 응답이 일곱 항목을 고정 순서로 담고, 빈 항목은 두 표시 중 하나로만 나간다 | TEST-06: TC-CASE-001-01·02, TC-CASE-002-01~03 |
| AC2 | 사례마다 출처 필드가 하나 있다 | TEST-06: TC-CONTENT-001-01 |
| AC3 | 운영자 목록 응답에 사진·연락정보 필드가 없다 | TEST-05: TC-ADMIN-007-03 |
| AC4 | 운영자 목록이 최신순이고 경과 시간을 담는다 | TEST-05: TC-ADMIN-007-01 |

**Verification**
- 계약 린트 통과, MOCK-05 예시 응답 확인

**Definition of Done**
- 공통 DoD-6·7·8

---

## 2. Data·Schema

DATA Task는 모두 **같은 마이그레이션 순서**를 공유하므로 서로 병렬 실행하지 않는다 (⛔). 순서: DATA-01 → DATA-02 → DATA-03 → DATA-04 → DATA-05 → DATA-06. 필드 이름은 SRS 7장의 예시 이름을 따르고, 실제 이름은 기술 스택에 맞춰 정한다.

### DATA-01. 계정·역할·초대 스키마

| 항목 | 내용 |
|---|---|
| 목적 | 고객·크리에이터·운영자·제품 책임자 계정과 초대를 저장할 구조를 만든다 |
| SRS References | E-01·02·03·15, SRS 7-1a·7-1b, REQ-FUNC-AUTH-001, REQ-FUNC-AUTH-002, REQ-FUNC-AUTH-003, REQ-FUNC-AUTH-004, REQ-FUNC-ADMIN-009, REQ-FUNC-ADMIN-012, REQ-NFR-SEC-002, D-49, D-59 |
| 예상 수정 영역 | `schema/accounts`, 마이그레이션 |
| Depends on | OQ-21 (기술 스택) |
| Blocks | DATA-02, DATA-05, DATA-06, MOCK-01, SEC-T01 |
| 병렬 실행 | ⛔ DATA 전체와 병렬 불가 (마이그레이션 순서) |
| 충돌 주의 | 제품 책임자를 별도 역할로 둘지 운영자의 속성으로 둘지는 설계 결정이다. 결정을 이 Task에서 기록하고 SEC-T01이 따른다 |

**Scope**
- E-01 고객: 로그인 이메일(고유), 비밀번호 해시, 휴대폰 번호, `account_status`(기본 활성), `status_changed_at`·`status_changed_by`
- E-02 크리에이터: 로그인 이메일, 비밀번호 해시, 활동명, 짧은 소개 (D-49), `account_status` 등 같은 필드
- E-03 운영자: 승인 여부, 해제 시각·처리자 (ADMIN-009)
- 제품 책임자 역할 표현
- E-15 초대: `invitation_id`, `email`, `role`, `invited_by`, `expires_at`, `used_at`
- 탈퇴 시 이메일·휴대폰 번호를 지울 수 있고, 의뢰·동의·감사 기록의 고객 식별자는 개인을 알아볼 수 없는 값으로 남길 수 있는 구조 (AUTH-004 처리 규칙 3·4)

**Out of Scope**
- 비밀번호 해시 알고리즘 선택과 로그인 처리 (SEC-T01)
- 초대 기록 보존 기간 (설계 단계)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 비밀번호를 평문으로 담는 열이 없다 | TEST-08: TC-SEC-002-01 |
| AC2 | 같은 이메일로 고객 두 명을 만들 수 없다 (고유 제약) | 마이그레이션 테스트 → TEST-05: TC-AUTH-002-03 |
| AC3 | 새 고객·크리에이터의 `account_status`가 활성이다 | 마이그레이션 테스트 |
| AC4 | 초대의 `used_at`이 한 번 채워지면 다시 쓸 수 없게 할 수 있는 구조다 | 마이그레이션 테스트 → TEST-05: TC-AUTH-003-02 |
| AC5 | 고객 이메일·휴대폰을 지운 뒤에도 그 고객의 의뢰 행이 남는다 | 마이그레이션 테스트 → TEST-05: TC-AUTH-004-01 |

**Verification**
- 빈 데이터베이스에서 마이그레이션 적용·되돌리기 성공
- 스키마 점검표: SRS 7-1·7-1a·7-1b 필드와 1:1 대조

**Definition of Done**
- 공통 DoD-7·8
- 스키마 점검표가 Task에 첨부돼 있다

---

### DATA-02. 메뉴·가격 변경 기록 스키마

| 항목 | 내용 |
|---|---|
| 목적 | 크리에이터가 정한 메뉴 가격과 의뢰별 예상가격 변경 이력을 저장할 구조를 만든다 |
| SRS References | E-10, E-11, REQ-FUNC-PRICE-001~009, REQ-NFR-CONTENT-003, REQ-NFR-OBS-005, D-08, D-44, D-49, D-62 |
| 예상 수정 영역 | `schema/menus`, 마이그레이션 |
| Depends on | DATA-01 |
| Blocks | DATA-03, MOCK-02, Q-01, CMD-12 |
| 병렬 실행 | ⛔ DATA 전체와 병렬 불가 |
| 충돌 주의 | E-11은 의뢰(E-04)를 참조한다. 외래 키는 DATA-03에서 의뢰 테이블을 만든 뒤 붙이거나, 마이그레이션 순서를 맞춘다 |

**Scope**
- E-10: 크리에이터, 메뉴명, 설명(선택), 결과물 종류, 기본가격 **또는** 가격 범위(하한·상한, 원 단위 정수), 추가비용 발생조건 또는 '추가비용 없음' 표시, 예상 제작기간 범위(선택), 공개 상태(기본 비공개)
- E-11: 의뢰, 변경 전·후 예상가격, 변경금액, 변경사유(필수), 변경 시각, 변경자. 차이율 저장 여부는 설계 선택 (MVP 화면에는 쓰지 않음)
- 자동 계산된 메뉴 가격 열을 두지 않는다 (CONTENT-003)

**Out of Scope**
- 메뉴 검색용 색인 (검색 기능 없음)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 새 메뉴 행의 기본 공개 상태가 비공개다 | TEST-04: TC-PRICE-005-01 |
| AC2 | 금액 열이 모두 정수형이고 범위는 하한·상한 두 열이다 | 스키마 점검표 |
| AC3 | 가격 변경 기록에 변경사유 없이 행을 넣을 수 없다 | 마이그레이션 테스트 → TEST-04: TC-PRICE-008-01 |
| AC4 | 메뉴 가격 열이 크리에이터 입력값 하나뿐이다 | TEST-04: TC-CONTENT-003-01 |

**Verification**
- 마이그레이션 적용·되돌리기 성공, 스키마 점검표 대조

**Definition of Done**
- 공통 DoD-7·8

---

### DATA-03. 의뢰·의류정보·사진·보존 요소 스키마

| 항목 | 내용 |
|---|---|
| 목적 | 의뢰의 상태·시각·동의·보존 기간 필드를 한 번에 정의해 의뢰 Command들이 같은 구조를 쓰게 한다 |
| SRS References | E-04·05·06·09, SRS 7-1a·7-2, REQ-FUNC-INTAKE-001~010, REQ-FUNC-PRESERVE-001, REQ-FUNC-PRICE-004, REQ-FUNC-STATE-001~004, REQ-NFR-PRIV-002, REQ-NFR-PRIV-003, REQ-NFR-OBS-001, REQ-NFR-OBS-004, REQ-NFR-OBS-008, D-01, D-41, D-43, D-58 |
| 예상 수정 영역 | `schema/requests`, 마이그레이션 |
| Depends on | DATA-02 |
| Blocks | DATA-04, Q-03, CMD-01, CMD-02 |
| 병렬 실행 | ⛔ DATA 전체와 병렬 불가 |
| 충돌 주의 | 상태 열거값은 API-C01의 열거값과 같아야 한다. 둘 중 하나를 고치면 다른 쪽도 같이 고친다 |

**Scope**
- E-04 의뢰: 고객, 메뉴, **해당 크리에이터**(메뉴의 크리에이터, D-01), 상태(8개), 종료 사유(불가 판정/고객 취소/진행 안 함/무응답), `initial_display_price`(제출 시 메뉴 가격 복사), 개인정보 동의 시각·안내문 버전, `customer_confirmed_at`, `production_started_at`, `production_completed_at`, `closed_at`, `retention_start_at`, `photo_insufficient`, 제출 시각, **검토 시작 시각**(크리에이터 첫 열람, OBS-008), 상태 변경 시각
- E-05 의류정보: 소재, 손상 상태, 희망 결과물, 크기(선택)
- E-06 사진: `uploaded_by`, 업로드 시각, 연결된 의뢰(미연결 허용 — 임시 사진), 연결된 추가정보 응답(선택), 저장 위치
- E-09 보존 요소: 종류(로고·프린트·포켓·패턴·기타), 위치·설명('기타'는 필수), 필수 여부
- 연락처 공개 판단(D-60)에 쓸 "고객 확인 완료 최초 도달" 여부: E-13 기록 존재로 판단하거나 별도 시각 열을 둔다 (설계 선택, 이 Task에서 결정)

**Out of Scope**
- 판정·추가정보 요청·보존 판정 값·고객 확인 기록 (DATA-04)
- 제출 후 수정 이력 (INTAKE-012, MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 상태 열이 SRS 7-2의 8개 값만 받는다 | 마이그레이션 테스트 → TEST-01: TC-STATE-001-02 |
| AC2 | 최초 표시가격이 메뉴 가격과 별도 열로 저장돼 메뉴가 바뀌어도 그대로다 | TEST-04: TC-PRICE-004-03 |
| AC3 | 의뢰에 연결되지 않은 사진 행을 만들 수 있다 (임시 사진) | TEST-07: TC-PRIV-003-01 |
| AC4 | 보존 기간 계산에 필요한 시각 열(종료·제작 완료·제작 시작·보존 시작)이 모두 있다 | TEST-07: TC-PRIV-002-01·02 |
| AC5 | KPI 기록 열(제출 시각, 검토 시작 시각, 사진만으로 판단 불가)이 있다 | TEST-08: TC-OBS-001-01, TC-OBS-004-01, TC-OBS-008-01 |

**Verification**
- 마이그레이션 적용·되돌리기 성공, 스키마 점검표 대조

**Definition of Done**
- 공통 DoD-7·8
- D-60 판단 방식 결정이 Task에 기록돼 있다

---

### DATA-04. 판정·추가정보 요청·보존 판정·고객 확인 스키마

| 항목 | 내용 |
|---|---|
| 목적 | 판정과 동의 스냅샷(E-13)을 저장할 구조를 만든다. 동의 기록은 나중에 판정이 바뀌어도 변하지 않아야 한다 |
| SRS References | E-07·08·09(판정 필드)·13, REQ-FUNC-JUDGE-001~008, REQ-FUNC-PRESERVE-002~008, REQ-NFR-OBS-002, REQ-NFR-OBS-003, REQ-NFR-OBS-006, REQ-NFR-OBS-007, D-05, D-05b, D-22 |
| 예상 수정 영역 | `schema/judgments`, `schema/confirmations`, 마이그레이션 |
| Depends on | DATA-03 |
| Blocks | MOCK-03, CMD-04, CMD-08 |
| 병렬 실행 | ⛔ DATA 전체와 병렬 불가 |
| 충돌 주의 | — |

**Scope**
- E-07 판정: 판정값, 예상가격 범위(하한·상한), 적용조건, 조건부 사유, 추가조건, 불가 사유, 완료 여부·완료 시각, `photo_insufficient_flag`
- E-08 추가정보 요청: 요청 내용, 요청 시각, 고객 응답(설명, 연결 사진), 응답 시각. 의뢰별 요청 횟수를 셀 수 있어야 한다 (OBS-003)
- E-09 판정 필드: 보존 판정값, 변경 범위·조건, 판정 시각
- E-13 고객 확인: 동의 시각, 동의 시점의 판정값·예상가격·요소별 보존 판정·변경 범위 **복사본**, `is_valid`, 무효 시각, 무효 사유(무엇이 바뀌었는지)

**Out of Scope**
- 재검토 요청 기록 (PRESERVE-010, MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | E-13 복사본이 E-07·E-09·E-11을 참조가 아니라 값으로 담는다 | TEST-03: TC-PRESERVE-007-01·02 |
| AC2 | 의뢰 하나에 고객 확인 기록이 여러 개 생길 수 있고, 유효한 것은 많아야 하나다 | TEST-03: TC-PRESERVE-008-04 |
| AC3 | 의뢰별 추가정보 요청 횟수를 집계할 수 있다 | TEST-08: TC-OBS-003-01 |
| AC4 | 판정값·보존 판정값이 3개 값만 받는다 | TEST-03: TC-JUDGE-001-01, TC-PRESERVE-002-03 |

**Verification**
- 마이그레이션 적용·되돌리기 성공, 스키마 점검표 대조

**Definition of Done**
- 공통 DoD-7·8

---

### DATA-05. 사례 카드 스키마

| 항목 | 내용 |
|---|---|
| 목적 | 시드 데이터로 넣을 사례 카드의 고정 템플릿을 스키마로 강제한다 |
| SRS References | E-12, REQ-FUNC-CASE-001, REQ-FUNC-CASE-002, REQ-FUNC-ADMIN-002, REQ-FUNC-ADMIN-006, REQ-NFR-CONTENT-001, REQ-NFR-CONTENT-002, D-50 |
| 예상 수정 영역 | `schema/cases`, 마이그레이션 |
| Depends on | DATA-01 |
| Blocks | MOCK-04, Q-04, OPS-T02 |
| 병렬 실행 | ⛔ DATA 전체와 병렬 불가 |
| 충돌 주의 | — |

**Scope**
- 원본·완성품 사진, 일곱 항목(의류 종류, 소재, 상태, 보존 요소, 가격 범위, 제작기간, 불가 조건)
- 항목마다 값 또는 '확인 필요'/'미제공' 중 하나 (빈칸 금지)
- 사례 출처 하나 (크리에이터 제공 / 운영자 확인)
- 사진 사용 동의 여부·동의 일자 (둘 다 필수)
- 연결 크리에이터·메뉴 (선택, D-50)
- 템플릿 밖 항목을 담을 열을 두지 않는다 (CONTENT-002)

**Out of Scope**
- 사례 공개·내림 상태 관리 (ADMIN-010, MVP 이후. 내림은 OPS-08로 시드 데이터에서 제거)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 동의 여부·일자 없이 사례 행을 넣을 수 없다 | TEST-06: TC-ADMIN-006-01·02 |
| AC2 | 항목 값이 비어 있고 표시도 없는 행을 넣을 수 없다 | TEST-06: TC-CASE-002-02 |
| AC3 | 출처가 없는 행을 넣을 수 없다 | TEST-06: TC-CONTENT-001-01 |
| AC4 | 템플릿 밖 항목 열이 없다 | TEST-06: TC-CONTENT-002-01 |

**Verification**
- 마이그레이션 적용·되돌리기 성공, 스키마 점검표 대조

**Definition of Done**
- 공통 DoD-7·8

---

### DATA-06. 감사 로그 스키마

| 항목 | 내용 |
|---|---|
| 목적 | 민감 행위를 덧붙이기만 가능한 형태로 기록할 구조를 만든다 |
| SRS References | E-14, REQ-NFR-SEC-004, D-14, D-36, D-57 |
| 예상 수정 영역 | `schema/audit`, 마이그레이션 |
| Depends on | DATA-01 |
| Blocks | SEC-T04 |
| 병렬 실행 | ⛔ DATA 전체와 병렬 불가 |
| 충돌 주의 | — |

**Scope**
- 행위자, 행위 종류, 대상(의뢰·계정), 시각, 필요한 경우 변경 요약
- 사진·연락처 원문은 담지 않는다 (법률 검토 요청서 Q10의 전제)
- 응용 계정에서 수정·삭제를 막는다. 삭제는 1년 보관 작업(JOB-03)만 할 수 있다

**Out of Scope**
- 감사 로그 열람 화면·API (ADMIN-011, API-30, MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 일반 응용 경로로 로그 행을 고치거나 지울 수 없다 | TEST-05: TC-SEC-004-01 |
| AC2 | 로그 행에 사진 경로·연락처 원문 열이 없다 | 스키마 점검표 |
| AC3 | 기록 시각으로 1년 경과 행을 찾을 수 있다 | TEST-07: TC-SEC-004-02 |

**Verification**
- 마이그레이션 적용·되돌리기 성공, 권한 설정 점검

**Definition of Done**
- 공통 DoD-7·8

---

## 3. Mock·Fixture

픽스처는 테스트와 화면 개발이 같은 데이터로 시작하게 하는 것이 목적이다. 실제 사례 시드 데이터(운영용)는 OPS-T02가 맡고, 이 장의 MOCK-04는 테스트용 샘플만 만든다.

### MOCK-01. 계정 픽스처

| 항목 | 내용 |
|---|---|
| 목적 | 권한 테스트에 필요한 역할 조합을 한 곳에서 제공한다 |
| SRS References | REQ-FUNC-AUTH-001, REQ-FUNC-ADMIN-001, REQ-FUNC-ADMIN-009, REQ-FUNC-ADMIN-012, SRS 3장 권한표 |
| 예상 수정 영역 | `fixtures/accounts` |
| Depends on | DATA-01 |
| Blocks | MOCK-02, TEST-06, TEST-08 |
| 병렬 실행 | ✅ MOCK-02·04·05와 병렬 가능 |
| 충돌 주의 | 픽스처 계정 이름을 바꾸면 이를 쓰는 테스트가 깨진다. 이름은 추가만 하고 바꾸지 않는다 |

**Scope**
- 고객 A·B, 크리에이터 X·Y(Y는 공개 메뉴 2개 보유), 승인된 운영자, 해제된 운영자, 제품 책임자, 비활성 고객, 비활성 크리에이터
- 미사용·사용됨·만료된 초대 각 1개

**Out of Scope**
- 운영 환경 계정 생성

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 위 계정이 테스트 시작 시 한 명령으로 만들어지고 지워진다 | 픽스처 자체 테스트 |
| AC2 | 픽스처 비밀번호도 해시로 저장된다 | TEST-08: TC-SEC-002-01 |

**Verification**
- 픽스처 적재·정리를 두 번 반복해도 같은 결과

**Definition of Done**
- 공통 DoD-8, 픽스처 목록이 테스트 문서에 있다

---

### MOCK-02. 메뉴 픽스처

| 항목 | 내용 |
|---|---|
| 목적 | 메뉴 공개 규칙과 가격 표시 테스트용 메뉴를 제공한다 |
| SRS References | REQ-FUNC-PRICE-001, REQ-FUNC-PRICE-002, REQ-FUNC-PRICE-005, REQ-FUNC-PRICE-006, REQ-FUNC-PRICE-007, D-44 |
| 예상 수정 영역 | `fixtures/menus` |
| Depends on | DATA-02, MOCK-01 |
| Blocks | MOCK-03, TEST-04 |
| 병렬 실행 | ✅ MOCK-04·05와 병렬 가능 |
| 충돌 주의 | — |

**Scope**
- 공개 메뉴(기본가격), 공개 메뉴(범위 5만~8만 원), 공개 메뉴('추가비용 없음'), 비공개 메뉴, 가격 미등록 비공개 메뉴, 추가비용 조건 미등록 비공개 메뉴

**Out of Scope**
- 실제 크리에이터 메뉴 (OPS-T04)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 위 여섯 메뉴가 적재되고 TC-PRICE-001~007의 전제조건을 모두 만족한다 | TEST-04 실행 시 확인 |

**Verification**
- 픽스처 적재 후 공개 목록 조회 결과가 공개 메뉴 3개

**Definition of Done**
- 공통 DoD-8

---

### MOCK-03. 의뢰 상태별 픽스처

| 항목 | 내용 |
|---|---|
| 목적 | 상태 모델과 보존 기간 테스트가 각 상태에서 바로 시작할 수 있게 한다 |
| SRS References | REQ-FUNC-STATE-001~004, REQ-FUNC-PRESERVE-008, REQ-NFR-PRIV-001, REQ-NFR-PRIV-002, D-58, D-60 |
| 예상 수정 영역 | `fixtures/requests` |
| Depends on | DATA-04, MOCK-02 |
| Blocks | TEST-01, TEST-02, TEST-03, TEST-05, TEST-07 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 상태를 직접 써 넣는 픽스처는 테스트 전용이다. 운영 코드에서 쓰지 않는다 |

**Scope**
- 8개 상태 각 1건 이상, 종료 사유 4종
- 필수 보존 요소 미판정 의뢰, 필수 요소 '불가' 판정 의뢰
- 동의 후 가격 변경으로 확인이 무효인 의뢰 (한 번 '고객 확인 완료'에 도달한 의뢰 — D-60 확인용)
- 종료 6개월 경과·미경과 의뢰, 제작 완료 6개월 경과 의뢰, 제작 시작 후 90일 경과·완료 기록 없는 의뢰
- 추가정보 요청 2회 의뢰

**Out of Scope**
- 성능 측정용 대량 데이터

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 위 의뢰가 적재되고 각 TEST Task가 이름으로 찾을 수 있다 | TEST-01·02·03·05·07 실행 시 확인 |
| AC2 | 시각 필드가 고정 기준 시각을 기준으로 계산돼 테스트가 날짜에 따라 달라지지 않는다 | 픽스처 자체 테스트 |

**Verification**
- 픽스처 적재 후 상태별 건수 점검

**Definition of Done**
- 공통 DoD-8

---

### MOCK-04. 테스트용 사례 카드 샘플

| 항목 | 내용 |
|---|---|
| 목적 | 사례 표시 규칙 테스트용 샘플을 제공한다 |
| SRS References | REQ-FUNC-CASE-001, REQ-FUNC-CASE-002, REQ-NFR-CONTENT-001, REQ-NFR-CONTENT-002 |
| 예상 수정 영역 | `fixtures/cases` |
| Depends on | DATA-05 |
| Blocks | UI-04 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 실제 고객 사진을 쓰지 않는다. 운영 시드(OPS-T02)와 파일을 공유하지 않는다 |

**Scope**
- 모든 항목이 있는 사례, 제작기간 '확인 필요' 사례, 불가 조건 '미제공' 사례, 공개 메뉴에 연결된 사례, 비공개 메뉴에 연결된 사례

**Out of Scope**
- 운영용 실제 사례 (OPS-T02)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 샘플이 DATA-05 제약을 모두 통과해 적재된다 | 픽스처 자체 테스트 |

**Verification**
- 픽스처 적재 성공

**Definition of Done**
- 공통 DoD-8

---

### MOCK-05. 계약 기반 API 목 서버

| 항목 | 내용 |
|---|---|
| 목적 | UI Task가 백엔드 구현을 기다리지 않도록 계약으로 응답하는 목 서버를 띄운다. 제품 기능이 아니라 개발 도구다 |
| SRS References | API-C01~C06의 계약 (SRS 8-1·8-2) |
| 예상 수정 영역 | `dev/mock-server` |
| Depends on | API-C02, API-C03, API-C05, API-C06 |
| Blocks | UI-01 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 계약 파일은 읽기만 한다. 목 응답을 맞추려고 계약을 고치지 않는다 |

**Scope**
- 모든 MVP API의 정상·대표 오류 예시 응답
- API-03 역할별 응답 3종 (고객, 크리에이터 동의 전·후, 운영자)

**Out of Scope**
- 실제 데이터 저장, 상태 전이 계산

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 목 서버 응답이 계약 스키마 검사를 통과한다 | 계약 검사 스크립트 |
| AC2 | MVP 이후 API(API-14·21·25·30·31·32)는 목 서버에 없다 | 목 서버 경로 목록 점검 |

**Verification**
- 목 서버 기동 후 계약 검사 통과

**Definition of Done**
- 공통 DoD-8, 기동 방법이 개발 문서에 있다

---

## 4. Query

Query Task는 **읽기만** 한다. 상태를 바꾸는 부수 효과는 예외로 하나만 있다: Q-02의 크리에이터 첫 열람 → '검토 중'(T2). 이것은 CMD-01의 전이 함수를 호출해 처리하고 Query 안에서 상태를 직접 바꾸지 않는다.

### Q-01. 공개 메뉴 목록·상세 조회

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 의뢰할 메뉴를 고르도록 공개 메뉴와 가격을 보여준다 |
| SRS References | API-10, API-11, REQ-FUNC-PRICE-001, REQ-FUNC-PRICE-006, REQ-FUNC-PRICE-007, REQ-FUNC-AUTH-001, REQ-NFR-CONTENT-003, REQ-NFR-PERF-001, D-49, D-63 |
| 예상 수정 영역 | `api/menus` (조회 핸들러) |
| Depends on | API-C03, DATA-02 |
| Blocks | TEST-04 |
| 병렬 실행 | ⛔ CMD-12와 병렬 불가 (같은 `api/menus` 모듈) |
| 충돌 주의 | CMD-12와 작업 시기를 나누거나 조회·변경 핸들러 파일을 분리한 뒤 진행한다 |

**Scope**
- 공개 메뉴만 반환, 비공개는 상세에서 `NOT_FOUND`
- 크리에이터가 입력한 가격·추가비용 조건만 반환 (계산하지 않음)
- 크리에이터 활동명·소개는 포함, 연락처·주소는 제외
- 로그인 없이 조회 가능 (D-63, AUTH-001 처리 규칙 4)

**Out of Scope**
- 검색·필터·정렬 옵션

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 공개 메뉴 상세에 가격·추가비용 조건이 보이고 비공개는 보이지 않는다 | TEST-04: TC-PRICE-001-01·02 |
| AC2 | 공개 2개·비공개 1개면 목록에 2개만, 공개 0개면 빈 목록 | TEST-04: TC-PRICE-006-01·02 |
| AC3 | 비공개로 바뀐 메뉴가 목록에서 사라진다 | TEST-04: TC-PRICE-007-01 |
| AC4 | 표시 가격이 크리에이터 입력값과 같다 | TEST-04: TC-CONTENT-003-01 |
| AC5 | 로그인하지 않은 방문자도 목록·상세를 본다 | TEST-05: TC-AUTH-001-04 |

**Verification**
- TEST-04의 해당 TC 통과
- 응답 시간을 OBS-T02 로그로 확인할 수 있음 (PERF-001 측정 대상 화면)

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### Q-02. 의뢰 조회 (역할별 범위)

| 항목 | 내용 |
|---|---|
| 목적 | 고객·크리에이터·운영자가 각자 볼 수 있는 범위만 의뢰를 보여준다. 크리에이터 첫 열람을 '검토 중'으로 기록한다 |
| SRS References | API-03, REQ-FUNC-INTAKE-005, REQ-FUNC-INTAKE-006, REQ-FUNC-JUDGE-007, REQ-FUNC-PRICE-003, REQ-FUNC-PRESERVE-009, REQ-FUNC-STATUS-001, REQ-FUNC-ADMIN-001, REQ-FUNC-STATE-003, REQ-NFR-PRIV-001, REQ-NFR-OBS-008, REQ-NFR-SEC-004, D-10, D-37 |
| 예상 수정 영역 | `api/requests` (조회 핸들러, 응답 직렬화) |
| Depends on | API-C05, CMD-01, SEC-T02, SEC-T04 |
| Blocks | SEC-T03, TEST-02, TEST-03 |
| 병렬 실행 | ⛔ SEC-T03과 병렬 불가 (같은 응답 직렬화 코드). CMD-03·04·11과 같은 `api/requests` 모듈이므로 파일을 핸들러별로 나눈 뒤 진행 |
| 충돌 주의 | 휴대폰 번호 마스킹(D-60)은 SEC-T03이 이 직렬화 코드 위에 붙인다. Q-02는 크리에이터 응답에서 휴대폰 번호를 **일단 빼 두고**, SEC-T03이 공개 조건을 추가한다 |

**Scope**
- 고객 본인: 제출 내용, 표시 이름, 종료 사유(불가 판정 포함), **완료된 판정만**, 최초 표시가격·현재 예상가격·변경금액·변경사유, 재확인 필요 표시, 요소별 보존 판정·변경 범위, 필수 요소 '불가'면 강조와 미보존 안내 정보, 미판정 필수 요소 표시
- 해당 크리에이터: 제출 항목 전체 (휴대폰 번호 제외 — SEC-T03이 처리)
- 승인된 운영자: 사진·연락정보 포함 전체
- 해당 크리에이터의 **첫 열람**이면 CMD-01로 T2 전이, 검토 시작 시각 기록
- 사진·연락정보 열람 감사 로그 (SEC-T04 함수 호출)

**Out of Scope**
- 연락처 공개 시점 처리 (SEC-T03)
- 화면 렌더링 (UI-06·08·09)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 해당 크리에이터는 다섯 항목을 모두 보고, 다른 크리에이터는 거부된다 | TEST-02: TC-INTAKE-005-01·02 |
| AC2 | 고객은 본인 의뢰만 본다 | TEST-02: TC-INTAKE-006-01·02 / TEST-03: TC-PRESERVE-009-02 |
| AC3 | 판정이 완료돼야 판정 결과가 고객에게 보인다 | TEST-03: TC-JUDGE-007-01·02 |
| AC4 | 가격 변경이 있으면 변경금액·사유가 함께 보인다 | TEST-04: TC-PRICE-003-01·02 |
| AC5 | 조건부 보존 판정의 범위와 필수 요소 '불가' 강조 정보가 응답에 있다 | TEST-03: TC-PRESERVE-009-01·03 |
| AC6 | 첫 열람 전후로 표시 이름이 바뀐다 | TEST-02: TC-STATUS-001-01~03 / TEST-01: TC-STATE-001-04 |
| AC7 | 승인된 운영자만 사진·연락정보를 보고, 해제된 운영자는 거부된다 | TEST-05: TC-ADMIN-001-01·02, TC-PRIV-001-01 |
| AC8 | 열람마다 감사 로그가 1건 남는다 | TEST-05: TC-SEC-004-01 |
| AC9 | 검토 시작 시각이 첫 열람 시각으로 남는다 | TEST-08: TC-OBS-008-01 |

**Verification**
- 해당 TC 통과, 역할 4종 × 상태 8종 응답 필드 점검표

**Definition of Done**
- 공통 DoD-1~8

---

### Q-03. 운영자 최소 의뢰 목록

| 항목 | 내용 |
|---|---|
| 목적 | 운영자가 하루 2회 점검(OPS-02·07)에 쓸 읽기 전용 목록을 제공한다 |
| SRS References | API-15, REQ-FUNC-ADMIN-007, D-20, D-21, DP-03 |
| 예상 수정 영역 | `api/admin` (목록) |
| Depends on | API-C06, DATA-03, SEC-T02 |
| Blocks | OPS-T01, TEST-05 |
| 병렬 실행 | ✅ |
| 충돌 주의 | `api/admin`은 CMD-14(운영자 해제)도 쓴다. 핸들러 파일을 나눠 진행한다 |

**Scope**
- 모든 의뢰를 최신 제출순으로: 의뢰 번호, 상태(종료 사유 포함), 제출 시각, 경과 시간
- 승인된 운영자만 접근

**Out of Scope**
- 검색·필터, 사진·연락정보 표시, 새 의뢰 알림 (ADMIN-008, MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 의뢰 3건이 최신순으로 상태·제출 시각·경과 시간과 함께 나온다 | TEST-05: TC-ADMIN-007-01 |
| AC2 | 해제된 운영자는 거부된다 | TEST-05: TC-ADMIN-007-02 |
| AC3 | 목록에 사진·연락정보가 없다 | TEST-05: TC-ADMIN-007-03 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~3·6~8

---

### Q-04. 사례 카드 조회

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 비슷한 사례를 같은 형식으로 비교하게 한다 |
| SRS References | API-13, REQ-FUNC-CASE-001, REQ-FUNC-CASE-002, REQ-FUNC-AUTH-001, REQ-NFR-CONTENT-001, REQ-NFR-CONTENT-002, REQ-NFR-PERF-001, D-50, D-63 |
| 예상 수정 영역 | `api/cases` |
| Depends on | API-C06, DATA-05 |
| Blocks | TEST-06 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 목록·상세: 일곱 항목 고정 순서, '확인 필요'/'미제공' 그대로 표시, 출처
- 연결 메뉴가 공개 중일 때만 메뉴 링크
- 로그인 없이 조회 (D-63)

**Out of Scope**
- 사례 등록·수정·내림 API (MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 항목 구성이 다른 두 사례도 같은 순서로 나온다 | TEST-06: TC-CASE-001-01·02 |
| AC2 | 빈 항목이 추정값·빈칸 없이 두 표시 중 하나로 나온다 | TEST-06: TC-CASE-002-01~03 |
| AC3 | 비공개 메뉴에 연결된 사례에는 메뉴 링크가 없다 | TEST-06 (D-50 보조 검사) |
| AC4 | 로그인하지 않은 방문자도 사례를 본다 | TEST-05: TC-AUTH-001-04 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1·2·6~8

---

## 5. Command

Command Task는 상태나 데이터를 바꾼다. 의뢰 상태는 **반드시 CMD-01의 전이 함수로만** 바꾼다. 고객 확인 무효화는 **반드시 CMD-08의 공통 함수로만** 처리한다. 감사 로그는 SEC-T04 함수를 호출한다.

### CMD-01. 의뢰 상태 전이 엔진

| 항목 | 내용 |
|---|---|
| 목적 | 전이 T1~T14와 상태별 허용 동작표를 한 곳에 구현해 모든 의뢰 Command가 같은 규칙으로 상태를 바꾸게 한다 |
| SRS References | REQ-FUNC-STATE-001, SRS 7-2 (전이표, 허용 동작표), REQ-FUNC-INTAKE-003, D-05a, D-06, D-12, R-91 |
| 예상 수정 영역 | `domain/request-state` |
| Depends on | API-C01, DATA-03 |
| Blocks | Q-02, CMD-03, CMD-08 |
| 병렬 실행 | ⛔ 의뢰 Command 전체가 이 모듈에 의존하므로 먼저 단독으로 끝낸다 |
| 충돌 주의 | 이 Task가 끝난 뒤 전이표를 고치려면 TEST-01을 함께 고친다. 다른 Task가 이 모듈에 전이를 추가하지 않는다 |

**Scope**
- 전이 T1~T14 (T15 재검토는 MVP 이후라 제외)
- 상태별 허용 동작 검사, 허용되지 않으면 상태를 바꾸지 않고 `INVALID_STATE`
- 전이 시각 기록, 같은 동작 반복 시 두 번째부터 거부하고 첫 기록 유지 (R-91)
- '종료'·'제작 완료'는 조회만 허용
- 허용 동작표의 "고객 의뢰 수정"(INTAKE-012)과 "재검토 요청"은 MVP에서 구현하지 않는다

**Out of Scope**
- 각 동작의 입력 검증과 권한 검사 (각 CMD, SEC-T02)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 허용된 전이는 상태를 바꾸고, 허용되지 않은 동작은 `INVALID_STATE`로 거부하며 상태를 유지한다 | TEST-01: TC-STATE-001-01~04 |
| AC2 | 전이표 전체(T1~T14 × 8개 상태)에 대한 표 기반 단위 테스트가 통과한다 | TEST-01 (전이표 단위 테스트, SRS TC 보조) |
| AC3 | '종료'·'제작 완료'에서 변경 동작이 모두 거부된다 | TEST-01: TC-STATE-003-02 |

**Verification**
- TEST-01 통과, 전이표와 코드의 전이 목록을 대조하는 테스트 포함

**Definition of Done**
- 공통 DoD-1·2·4·7·8

---

### CMD-02. 사진 업로드

| 항목 | 내용 |
|---|---|
| 목적 | 의뢰 제출 전에 사진을 따로 올려 업로드 실패가 다른 입력값에 영향을 주지 않게 한다 |
| SRS References | API-01, REQ-FUNC-INTAKE-001, REQ-FUNC-INTAKE-004, REQ-NFR-PRIV-003, D-16, D-30, D-41, DS-03 |
| 예상 수정 영역 | `api/photos`, 사진 저장소 연동 |
| Depends on | API-C04, DATA-03, SEC-T01 |
| Blocks | CMD-03, SEC-T03, JOB-01 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 사진 저장소 접근 정책(직접 링크 차단)은 SEC-T03이 정한다. 저장 경로 규칙은 이 Task가 정하고 SEC-T03에 넘긴다 |

**Scope**
- JPG·PNG·HEIC, 장당 10MB 검사, 실패 코드 3종
- 올린 고객(`uploaded_by`)과 업로드 시각 기록, 의뢰 미연결 상태로 저장
- 업로드 실패 응답 (입력 유지는 UI-05가 화면에서 처리)

**Out of Scope**
- 미연결 사진 정리 (JOB-01), 사진 유형 표시·촬영 가이드

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 업로드 실패 시 실패 응답이 오고, 다시 올리면 성공한다 | TEST-02: TC-INTAKE-004-01·02 |
| AC2 | 올린 고객이 기록돼 소유 확인에 쓸 수 있다 | TEST-02: TC-INTAKE-007-01 |
| AC3 | 10MB 초과·허용되지 않은 형식이 각 오류 코드로 거부된다 | TEST-02 (D-41 보조 검사) |

**Verification**
- 해당 TC 통과, 저장 실패를 일부러 일으켜 `UPLOAD_FAILED` 확인

**Definition of Done**
- 공통 DoD-1·2·3·6·7·8

---

### CMD-03. 의뢰 제출

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 사진과 의류정보, 보존 요소를 한 번에 제출해 의뢰 1건을 만든다 |
| SRS References | API-02, REQ-FUNC-INTAKE-001, REQ-FUNC-INTAKE-002, REQ-FUNC-INTAKE-003, REQ-FUNC-INTAKE-007, REQ-FUNC-INTAKE-008, REQ-FUNC-INTAKE-009, REQ-FUNC-PRESERVE-001, REQ-FUNC-PRICE-004, REQ-FUNC-PRICE-007, REQ-NFR-OBS-001, REQ-NFR-PERF-002, REQ-NFR-AVAIL-001, D-01, D-07, D-17, D-41, D-43, D-52 |
| 예상 수정 영역 | `api/requests` (제출 핸들러) |
| Depends on | CMD-01, CMD-02, SEC-T02 |
| Blocks | CMD-04, TEST-04 |
| 병렬 실행 | ⛔ CMD-04·CMD-11·Q-02와 같은 `api/requests` 모듈. 핸들러 파일을 나누기 전에는 병렬 불가 |
| 충돌 주의 | 제출 검증 오류 목록 형식은 API-C01을 따른다. 오류 코드를 새로 만들지 않는다 |

**Scope**
- 필수 항목 검사(메뉴, 사진 1~10장, 소재, 손상 상태, 보존 요소 1개 이상, 희망 결과물), 크기는 선택, 빠진 항목 전부 반환
- 사진 소유 확인 (남의 사진과 없는 사진을 같은 응답으로)
- 개인정보 동의 필수, 동의 시각과 안내문 버전 기록. 책임 안내는 같은 동의 화면 문구에 포함되며 별도 확인란·시각은 두지 않는다 (D-52)
- 비공개 메뉴 선택 거부
- 의뢰 생성, 해당 크리에이터 = 메뉴의 크리에이터, 최초 표시가격 복사, 사진 연결, 상태 '제작판정 대기'(T1), 제출 시각 기록
- 저장 실패 시 의뢰를 만들지 않고 `SAVE_FAILED` (트랜잭션)

**Out of Scope**
- 하루 제출 제한 (INTAKE-011, MVP 이후), 제출 후 수정 (INTAKE-012, MVP 이후)
- 새 의뢰 알림 (ADMIN-008, MVP 이후. 운영자는 목록으로 확인)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 필수 항목을 모두 넣으면 의뢰 1건이 다섯 항목과 함께 저장되고, 저장 오류면 만들어지지 않는다 | TEST-02: TC-INTAKE-001-01·02 |
| AC2 | 빠진 항목·사진 0장·11장이면 거부하고 빠진 항목을 모두 알려준다. 크기만 비면 진행한다 | TEST-02: TC-INTAKE-002-01~05 |
| AC3 | 저장 뒤 상태가 '제작판정 대기'이고, 실패 뒤에는 의뢰가 없다 | TEST-02: TC-INTAKE-003-01·02 |
| AC4 | 남의 사진으로 제출하면 없는 사진과 같은 응답으로 거부된다 | TEST-02: TC-INTAKE-007-01·02 |
| AC5 | 동의 없이 제출하면 거부, 동의하면 시각·안내문 버전이 남는다 | TEST-02: TC-INTAKE-008-01·02 |
| AC6 | 동의 화면 문구에 분실·파손 책임 안내가 있다 (화면은 UI-05) | TEST-02: TC-INTAKE-009-01 |
| AC7 | 보존 요소 0개는 거부, 필수 표시 없는 1개는 진행 | TEST-02: TC-PRESERVE-001-01~03 |
| AC8 | 제출 뒤 메뉴 가격이 바뀌어도 의뢰의 최초 표시가격은 그대로다 | TEST-04: TC-PRICE-004-01~03 |
| AC9 | 비공개 메뉴로 제출하면 거부된다 | TEST-04: TC-PRICE-007-02 |
| AC10 | 로그인 없이 제출하면 거부된다 | TEST-05: TC-AUTH-001-01·02 |
| AC11 | 제출 건마다 제출 시각이 남는다 | TEST-08: TC-OBS-001-01 |

**Verification**
- 해당 TC 통과
- 제출 요청 응답 시간이 OBS-T02 로그에 남음 (PERF-002 측정 대상)

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-04. 추가정보 요청과 고객 추가 제출

| 항목 | 내용 |
|---|---|
| 목적 | 사진만으로 판단할 수 없을 때 시스템 안에서 추가정보를 주고받고, 그 횟수를 KPI로 남긴다 |
| SRS References | API-05, API-24, REQ-FUNC-JUDGE-006, REQ-FUNC-JUDGE-008, REQ-FUNC-INTAKE-010, REQ-NFR-OBS-003, REQ-NFR-OBS-004, D-18, D-28, D-61 |
| 예상 수정 영역 | `api/requests` (추가정보 핸들러), `domain/info-request` |
| Depends on | API-C05, DATA-04, CMD-03 |
| Blocks | CMD-05, TEST-02 |
| 병렬 실행 | ⛔ CMD-03·CMD-11과 같은 `api/requests` 모듈 |
| 충돌 주의 | '사진만으로 판단 불가' 자동 표시는 판정 완료 시점(CMD-05)에도 참조한다. 판단 로직은 이 Task가 `domain/info-request`에 두고 CMD-05가 호출만 한다 |

**Scope**
- 해당 크리에이터의 추가정보 요청: 내용 필수, 시각 기록, '추가정보 요청'으로 전이(T3)
- 고객의 추가 제출: 사진 0~10장과 설명 중 하나 이상, 사진 소유 확인, 응답 기록, '검토 중'으로 전이(T14)
- 추가정보 요청이 1회 이상이면 의뢰에 '사진만으로 판단 불가' 자동 표시 (D-18, JUDGE-008)
- 의뢰별 추가정보 요청 횟수 집계 가능 (외부 메신저 질문은 세지 않음, D-61)

**Out of Scope**
- 크리에이터의 '판단 불가' 수동 표시 (JUDGE-008 MVP 범위 조정으로 제외)
- 고객에게 추가정보 요청을 알리는 연락 (OPS-01, 운영자 수동)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 추가정보 요청이 기록되고 요청 횟수가 1 늘어난다 | TEST-03: TC-JUDGE-006-01 |
| AC2 | 추가정보 요청 1회 뒤 표시 없이 판정을 완료해도 '사진만으로 판단 불가'가 자동 표시된다 | TEST-03: TC-JUDGE-008-02 |
| AC3 | '추가정보 요청' 상태에서 추가 제출하면 응답이 남고 '검토 중'이 된다 | TEST-02: TC-INTAKE-010-01 |
| AC4 | 다른 상태에서의 추가 제출, 빈 추가 제출은 거부된다 | TEST-02: TC-INTAKE-010-02·03 |
| AC5 | 추가정보 요청 2회 의뢰의 추가 질문 횟수가 2로 집계된다 | TEST-08: TC-OBS-003-01, TC-OBS-004-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-08. 고객 동의 기록과 동의 무효화 공통 함수

| 항목 | 내용 |
|---|---|
| 목적 | 고객 동의(제작 진행 합의)를 스냅샷으로 남기고, 동의 뒤 판정·가격·보존 판정이 바뀌면 같은 규칙으로 무효화한다. 동의 무결성(출시 기준 R5)의 핵심이다 |
| SRS References | API-07, REQ-FUNC-PRESERVE-005, REQ-FUNC-PRESERVE-007, REQ-FUNC-PRESERVE-008, REQ-NFR-OBS-006, REQ-NFR-OBS-007, D-05, D-05b, D-09, D-37 |
| 예상 수정 영역 | `domain/confirmation`, `api/confirmations` |
| Depends on | API-C05, DATA-04, CMD-01, SEC-T02, SEC-T04 |
| Blocks | CMD-05, CMD-06, CMD-07, CMD-09, CMD-11, SEC-T03 |
| 병렬 실행 | ✅ CMD-05·06·07보다 먼저 끝낸다 |
| 충돌 주의 | 무효화 함수의 시그니처(무엇이 바뀌었는지 사유를 받음)를 먼저 확정해 CMD-05·06·07·11에 넘긴다 |

**Scope**
- 동의: 본인 의뢰, '판정 완료' 상태, 판정이 '제작 가능'·'조건부 가능', 필수 보존 요소 모두 판정됨 → E-13에 동의 시점 판정값·예상가격·요소별 보존 판정·변경 범위 복사, '고객 확인 완료'로 전이(T6), `customer_confirmed_at` 기록
- 필수 요소 '불가'가 있어도 동의 가능 (D-37)
- 무효화 공통 함수: 유효한 확인을 무효로, 무효 시각·사유 기록, '판정 완료'로 전이(T7), 응답 플래그 `customerConfirmationInvalidated`
- KPI: 보존조건 합의 완료 여부, 제작 진행(고객 확인 완료 1회 이상 도달) 기록

**Out of Scope**
- 재검토 요청 (PRESERVE-010, MVP 이후)
- 고객에게 재확인 필요를 알리는 연락 (OPS-01)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 모두 판정된 뒤 동의하면 유효한 확인이 남고 '고객 확인 완료'가 된다 | TEST-03: TC-PRESERVE-005-01 / TEST-01: TC-STATE-001-01 |
| AC2 | 미판정 요소가 있거나, 남의 의뢰이거나, 판정이 '불가'면 기록되지 않는다 | TEST-03: TC-PRESERVE-005-02~04 |
| AC3 | 확인 기록이 동의 시점 값을 담고, 이후 가격이 바뀌어도 그 값이 유지된다 | TEST-03: TC-PRESERVE-007-01·02 |
| AC4 | 무효화 뒤 재동의하면 새 확인 기록이 생긴다 | TEST-03: TC-PRESERVE-008-04 |
| AC5 | 보존조건 합의 여부와 제작 진행 여부가 의뢰마다 남는다 | TEST-08: TC-OBS-006-01, TC-OBS-007-01 |
| AC6 | 동의·무효화마다 감사 로그가 남는다 | TEST-05: TC-SEC-004-01 |

**Verification**
- 해당 TC 통과, 무효화 함수 단위 테스트 (사유 3종: 판정, 보존 판정, 가격)

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-05. 제작판정 저장·완료

| 항목 | 내용 |
|---|---|
| 목적 | 해당 크리에이터가 판정값과 필수 항목을 입력해 판정을 완료하게 한다 |
| SRS References | API-04, REQ-FUNC-JUDGE-001~005, REQ-FUNC-JUDGE-008, REQ-FUNC-STATE-003, REQ-FUNC-ADMIN-004, REQ-FUNC-PRESERVE-008, REQ-NFR-OBS-002, D-05a, D-12, D-22 |
| 예상 수정 영역 | `api/judgments` (제작판정) |
| Depends on | CMD-04, CMD-08 |
| Blocks | OBS-T01, TEST-01, TEST-03 |
| 병렬 실행 | ⛔ CMD-06과 병렬 불가 (같은 판정 모듈과 ADMIN-004 권한 규칙) |
| 충돌 주의 | 운영자 차단은 SEC-T02의 역할 검사 함수를 쓴다. 판정 모듈 안에 별도 역할 분기를 만들지 않는다 |

**Scope**
- 판정값 3개 중 하나, 초안 저장과 완료 구분
- 완료 시 판정값별 필수 항목 검사, 빈 항목 목록과 `JUDGMENT_INCOMPLETE`
- 완료 → '판정 완료'(T4). '불가'면 '종료(불가 판정)'(T9)
- 판정 완료 시 '사진만으로 판단 불가' 자동 표시 반영 (CMD-04 함수 호출)
- '판정 완료'에서 수정(T5), '고객 확인 완료'에서 변경하면 CMD-08 무효화(T7), '제작 시작' 이후 거부
- 운영자·다른 크리에이터 거부
- 판정값·완료 시각 기록 (KPI)

**Out of Scope**
- 보존 판정 (CMD-06), 가격 변경 (CMD-07)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 판정값은 세 값 중 하나이며, 미선택이면 완료되지 않고, '제작 시작' 뒤에는 거부된다 | TEST-03: TC-JUDGE-001-01~03 |
| AC2 | '제작 가능'은 가격 범위·적용조건과 함께 저장되고 없으면 완료되지 않는다 | TEST-03: TC-JUDGE-002-01·02 |
| AC3 | '조건부 가능'은 사유·추가조건·가격 범위가 있어야 완료된다 | TEST-03: TC-JUDGE-003-01·02 |
| AC4 | '불가'는 가격 범위 없이 저장되지만 불가 사유는 필수다 | TEST-03: TC-JUDGE-004-01·02 |
| AC5 | 판정값별 필수 항목이 모두 있어야 완료된다 | TEST-03: TC-JUDGE-005-01·02 |
| AC6 | '불가' 완료 → '종료(불가 판정)', 이후 판정 변경 거부 | TEST-01: TC-STATE-003-01·02 |
| AC7 | 운영자는 판정을 입력할 수 없고 해당 크리에이터는 할 수 있다 | TEST-03: TC-ADMIN-004-01·03 |
| AC8 | 판정 완료 건마다 판정값·완료 시각이 남는다 | TEST-08: TC-OBS-002-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-06. 요소별 보존 판정

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 지정한 보존 요소마다 크리에이터가 보존 가능 여부와 변경 범위를 기록하게 한다 |
| SRS References | API-06, REQ-FUNC-PRESERVE-002, REQ-FUNC-PRESERVE-003, REQ-FUNC-PRESERVE-004, REQ-FUNC-PRESERVE-008, REQ-FUNC-ADMIN-004, D-37 |
| 예상 수정 영역 | `api/judgments` (보존 판정) |
| Depends on | CMD-08 |
| Blocks | TEST-03 |
| 병렬 실행 | ⛔ CMD-05와 병렬 불가 |
| 충돌 주의 | CMD-05 뒤에 실행하거나, 판정 모듈을 제작판정·보존 판정 파일로 먼저 나눈다 |

**Scope**
- 요소마다 '보존 가능'·'조건부 가능'·'불가' 중 하나
- '보존 가능' → 제작조건에 요소명과 판정 기록
- '조건부 가능' → 변경 범위·조건 필수 (`CHANGE_SCOPE_REQUIRED`)
- 허용 상태: 제작판정 대기·검토 중·추가정보 요청·판정 완료·고객 확인 완료. '고객 확인 완료'에서 변경하면 CMD-08 무효화
- 운영자·다른 크리에이터 거부

**Out of Scope**
- 고객 화면 표시 (Q-02, UI-06)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 요소마다 판정이 기록되고, 세 값 외는 거부되며, 다른 크리에이터·운영자는 거부된다 | TEST-03: TC-PRESERVE-002-01·03·04, TC-ADMIN-004-02 |
| AC2 | '보존 가능'은 제작조건에 기록되고, 저장 실패면 기록되지 않는다 | TEST-03: TC-PRESERVE-003-01·02 |
| AC3 | '조건부 가능'은 변경 범위와 함께 저장되고, 범위가 없으면 저장되지 않는다 | TEST-03: TC-PRESERVE-004-01·02 |
| AC4 | 동의 뒤 보존 판정 하나를 바꾸면 확인이 무효가 된다 | TEST-03: TC-PRESERVE-008-02 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-07. 예상가격 변경

| 항목 | 내용 |
|---|---|
| 목적 | 크리에이터 검토 뒤 예상가격이 바뀌면 사유와 변경금액을 남겨 고객이 볼 수 있게 한다 |
| SRS References | API-09, REQ-FUNC-PRICE-003, REQ-FUNC-PRICE-004, REQ-FUNC-PRICE-008, REQ-FUNC-PRICE-009, REQ-FUNC-PRESERVE-008, REQ-NFR-OBS-005, D-08, D-08a |
| 예상 수정 영역 | `api/price-changes`, `domain/pricing` |
| Depends on | CMD-08 |
| Blocks | OBS-T01, TEST-03, TEST-04 |
| 병렬 실행 | ✅ CMD-05·06과 다른 모듈 |
| 충돌 주의 | 변경금액 계산 함수(`domain/pricing`)는 CMD-09의 최종 확정가격 기록과 OBS-T01이 같이 쓴다. 이 Task가 소유한다 |

**Scope**
- 해당 크리에이터만, '판정 완료'·'고객 확인 완료'에서만 허용
- 사유 필수 (`PRICE_CHANGE_REASON_REQUIRED`), 변경 기록 추가, 최초 표시가격은 덮어쓰지 않음
- 변경금액 = 비교가 − 기준가, 범위면 각각 상한 (D-08). 차이율은 화면·API에 내지 않고 KPI 분석에서 계산 (PRICE-009 MVP 범위 조정)
- '고객 확인 완료'에서 변경하면 CMD-08 무효화

**Out of Scope**
- 차이율 표시, 제작 시작 뒤 가격 변경 (OPS-06으로 시스템 밖 처리)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 사유가 없거나, '검토 중'이거나, 다른 크리에이터면 저장되지 않는다. '판정 완료'에서 사유와 함께면 기록이 추가된다 | TEST-04: TC-PRICE-008-01~04 |
| AC2 | 최초 5만~8만 → 새 9만이면 변경금액 1만 원, 최초 6만 → 새 6만~7만이면 1만 원 | TEST-04: TC-PRICE-009-01·02 |
| AC3 | 최초 표시가격을 덮어쓸 수 없다 | TEST-04: TC-PRICE-004-01·02 |
| AC4 | '고객 확인 완료'에서 변경하면 확인이 무효가 되고 '판정 완료'로 돌아간다 | TEST-03: TC-PRESERVE-008-01 |
| AC5 | '제작 시작'에서는 변경이 거부된다 | TEST-01: TC-STATE-001-03 / TEST-03: TC-PRESERVE-008-03 |
| AC6 | 차이율 계산에 필요한 값(기준가, 최종 확정가격)이 남는다 | TEST-08: TC-OBS-005-01 |

**Verification**
- 해당 TC 통과, 계산 함수 단위 테스트 (단일가·범위 조합 4종, 기준가 0)

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-09. 제작 시작

| 항목 | 내용 |
|---|---|
| 목적 | 필수 보존 판정과 유효한 고객 동의가 있을 때만 해당 크리에이터가 제작을 시작하게 한다 |
| SRS References | API-08, REQ-FUNC-PRESERVE-006, REQ-NFR-OBS-005, D-02, D-05, D-08a, D-37 |
| 예상 수정 영역 | `api/production` (시작) |
| Depends on | CMD-08 |
| Blocks | CMD-10, TEST-03 |
| 병렬 실행 | ⛔ CMD-10과 병렬 불가 (같은 `api/production` 모듈) |
| 충돌 주의 | — |

**Scope**
- 해당 크리에이터만 (운영자·고객 거부, D-02)
- 필수 보존 요소 모두 판정, 무효화되지 않은 고객 확인 → '제작 시작'(T8), `production_started_at`
- 미충족이면 `PRESERVATION_INCOMPLETE` 또는 `CUSTOMER_CONFIRMATION_REQUIRED`와 미충족 항목
- 최종 확정가격 = 이 시점의 예상가격 기록 (D-08a)

**Out of Scope**
- 제작 일정·지연 관리 (SC-OUT-01)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 필수 요소 미판정, 고객 확인 없음, 확인 무효면 제작 시작이 거부된다 | TEST-03: TC-PRESERVE-006-01·02·04, TC-PRESERVE-002-02 |
| AC2 | 판정과 고객 확인이 모두 있으면 제작 시작으로 처리된다 | TEST-03: TC-PRESERVE-006-03 |
| AC3 | 조건이 충족돼도 운영자·고객은 시작할 수 없다 | TEST-03: TC-PRESERVE-006-05 |
| AC4 | 제작 시작마다 감사 로그가 남는다 | TEST-05: TC-SEC-004-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-10. 제작 완료 기록

| 항목 | 내용 |
|---|---|
| 목적 | 제작 완료 시각을 남겨 보존 기간의 시작점으로 쓴다 |
| SRS References | API-23, REQ-FUNC-STATE-004, REQ-NFR-PRIV-002, D-24a, D-58 |
| 예상 수정 영역 | `api/production` (완료) |
| Depends on | CMD-09 |
| Blocks | JOB-02, TEST-01 |
| 병렬 실행 | ⛔ CMD-09와 병렬 불가 |
| 충돌 주의 | — |

**Scope**
- 해당 크리에이터만, '제작 시작'에서만 → '제작 완료'(T13), 완료 시각 기록
- `retention_start_at` = 완료 시각

**Out of Scope**
- 90일 안전장치 계산 (JOB-02), 오래된 '제작 시작' 의뢰 점검 (OPS-09)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | '제작 시작'에서 해당 크리에이터가 기록하면 '제작 완료'와 완료 시각이 남는다 | TEST-01: TC-STATE-004-01 |
| AC2 | '고객 확인 완료'에서는 거부된다 | TEST-01: TC-STATE-004-02 |
| AC3 | 완료 시각이 보존 기간 시작점으로 쓰인다 | TEST-07: TC-PRIV-002-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-11. 의뢰 종료 (고객 취소·진행 안 함, 운영자 무응답 종료)

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 제작 시작 전에 의뢰를 끝내거나, 운영자가 응답 없는 의뢰를 정리하게 한다 |
| SRS References | API-19, API-20, REQ-FUNC-STATE-002, REQ-FUNC-ADMIN-005, REQ-FUNC-JUDGE-006, D-12 |
| 예상 수정 영역 | `api/requests` (종료 핸들러) |
| Depends on | CMD-08 |
| Blocks | CMD-13, JOB-02, TEST-01, TEST-03 |
| 병렬 실행 | ⛔ CMD-03·CMD-04와 같은 `api/requests` 모듈 |
| 충돌 주의 | '고객 확인 완료'에서 진행 안 함이면 확인도 무효로 표시해야 하므로 CMD-08 함수를 쓴다 |

**Scope**
- 고객: '제작판정 대기'·'검토 중'·'추가정보 요청' → 종료(고객 취소)(T11), '판정 완료'·'고객 확인 완료' → 종료(진행 안 함)(T10). 본인 의뢰만
- 운영자: '추가정보 요청' → 종료(무응답)(T12), 메모 선택, 승인된 운영자만
- `closed_at`, `retention_start_at` = 종료 시각

**Out of Scope**
- 무응답 기한 자동 종료 (기한 없음, OPS-04)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | '검토 중'에서 취소 → 고객 취소, '판정 완료'에서 → 진행 안 함, '제작 시작'에서 → 거부 | TEST-01: TC-STATE-002-01~03 |
| AC2 | '추가정보 요청'에서 운영자 종료 → 무응답 종료, 이후 판정 입력 거부 | TEST-03: TC-ADMIN-005-01, TC-JUDGE-006-02 |
| AC3 | '검토 중'에서 운영자 종료는 거부 | TEST-03: TC-ADMIN-005-02 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-12. 메뉴 등록·수정·공개·비공개

| 항목 | 내용 |
|---|---|
| 목적 | 크리에이터가 직접 메뉴와 가격을 관리하고, 가격이 없는 메뉴는 공개되지 않게 한다 |
| SRS References | API-12, API-16, API-17, API-18, REQ-FUNC-PRICE-002, REQ-FUNC-PRICE-005, REQ-FUNC-PRICE-007, REQ-NFR-CONTENT-003, D-11, D-44, D-49, R-91 |
| 예상 수정 영역 | `api/menus` (변경 핸들러) |
| Depends on | API-C03, DATA-02, SEC-T02 |
| Blocks | CMD-15, TEST-04 |
| 병렬 실행 | ⛔ Q-01과 병렬 불가 (같은 `api/menus` 모듈) |
| 충돌 주의 | CMD-15가 "크리에이터 메뉴 일괄 비공개"를 호출한다. 비공개 함수를 공개 인터페이스로 만들어 넘긴다 |

**Scope**
- 등록: 새 메뉴는 비공개, 크리에이터만
- 수정: 자기 메뉴만, 공개 중 가격 비우기 거부, 수정해도 제출된 의뢰의 최초 표시가격 불변
- 공개: 가격(기본 또는 범위)과 추가비용 조건(또는 '추가비용 없음'), 메뉴명·결과물 종류 필수, 빠진 항목 표시. 반복 요청은 변경 없이 성공
- 비공개: 자기 메뉴만, 진행 중 의뢰는 영향 없음
- 공개·비공개는 감사 로그 대상이 아니다 (SRS v1.5 SEC-004)

**Out of Scope**
- 메뉴 삭제 (SRS에 없음)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 가격이나 추가비용 조건이 없으면 공개되지 않고, 둘 다 있으면 공개된다. '추가비용 없음'도 공개된다 | TEST-04: TC-PRICE-002-01~04 |
| AC2 | 등록하면 비공개, 남의 메뉴 수정과 공개 중 가격 비우기는 거부된다 | TEST-04: TC-PRICE-005-01~03 |
| AC3 | 진행 중 의뢰가 있는 메뉴를 비공개해도 의뢰는 계속된다 | TEST-04: TC-PRICE-007-01 |
| AC4 | 메뉴 가격이 크리에이터 입력값과 같다 | TEST-04: TC-CONTENT-003-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-13. 고객 가입·탈퇴

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 스스로 계정을 만들고, 제작 시작 전이면 탈퇴하며 연락정보를 즉시 지우게 한다 |
| SRS References | API-26, API-29, REQ-FUNC-AUTH-002, REQ-FUNC-AUTH-004, REQ-NFR-SEC-002, D-33, D-34, D-42 |
| 예상 수정 영역 | `api/accounts` (가입·탈퇴) |
| Depends on | CMD-11 |
| Blocks | TEST-05 |
| 병렬 실행 | ⛔ CMD-14·CMD-15와 같은 `api/accounts` 모듈 |
| 충돌 주의 | 탈퇴 시 의뢰 종료는 CMD-11의 고객 종료 함수를 호출한다 |

**Scope**
- 가입: 이메일·비밀번호·휴대폰 번호 필수, 중복 이메일 거부, 휴대폰 소유 인증 없음
- 탈퇴: '제작 시작' 의뢰가 있으면 거부하고 알려줌. 없으면 진행 전 의뢰를 STATE-002 규칙으로 종료, 이메일·휴대폰 즉시 삭제, 남는 기록의 고객 식별자는 비식별 값으로

**Out of Scope**
- 이메일 소유 확인 방식, 비밀번호 규칙 (설계)
- 의뢰 사진·개인정보 삭제 (6개월 뒤 JOB-02)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 새 이메일·휴대폰으로 가입하면 로그인할 수 있고, 휴대폰 누락·중복 이메일은 거부된다 | TEST-05: TC-AUTH-002-01~03 |
| AC2 | '검토 중' 의뢰만 있으면 탈퇴되고 의뢰는 '종료(고객 취소)', 이메일·휴대폰은 삭제된다 | TEST-05: TC-AUTH-004-01 |
| AC3 | '제작 시작' 의뢰가 있으면 탈퇴가 거부되고 그 의뢰가 안내된다 | TEST-05: TC-AUTH-004-02 |

**Verification**
- 해당 TC 통과, 탈퇴 뒤 데이터베이스에서 이메일·휴대폰이 없는지 점검 (Inspection)

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-14. 초대 생성·수락, 운영자 해제

| 항목 | 내용 |
|---|---|
| 목적 | 크리에이터·운영자 계정은 제품 책임자의 초대로만 만들고, 운영자는 즉시 해제할 수 있게 한다 |
| SRS References | API-22, API-27, API-28, REQ-FUNC-AUTH-003, REQ-FUNC-ADMIN-009, E-15, D-21, D-33, D-49 |
| 예상 수정 영역 | `api/accounts` (초대), `api/admin` (해제) |
| Depends on | SEC-T01, SEC-T04 |
| Blocks | OPS-T04, TEST-05 |
| 병렬 실행 | ⛔ CMD-13·CMD-15와 같은 `api/accounts` 모듈. `api/admin`은 Q-03과 파일을 나눠 진행 |
| 충돌 주의 | — |

**Scope**
- 초대 생성: 제품 책임자만, 이메일·역할, 유효기간, **응답으로 링크 반환** (이메일 발송 없음)
- 수락: 한 번만, 만료 확인, 계정 생성. 크리에이터는 활동명·소개 입력. 운영자는 수락 즉시 승인
- 운영자 해제: 제품 책임자만, 해제 시각·처리자 기록, 다음 요청부터 운영자 기능 전부 거부 (SEC-T01 차단과 연결)
- 운영자 해제는 감사 로그 대상 (계정 권한 변경). 초대 생성·수락은 대상이 아니다

**Out of Scope**
- 초대 이메일 발송, 운영자 별도 승인 단계 (MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 제품 책임자가 링크를 만들고, 초대받은 사람이 수락해 크리에이터 계정이 생긴다 | TEST-05: TC-AUTH-003-01 |
| AC2 | 이미 쓴 링크로는 가입할 수 없다 | TEST-05: TC-AUTH-003-02 |
| AC3 | 해제된 운영자는 다음 열람이 거부되고, 운영자는 다른 운영자를 해제할 수 없다 | TEST-05: TC-ADMIN-009-02·03 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~8

---

### CMD-15. 고객·크리에이터 계정 비활성화·재활성화

| 항목 | 내용 |
|---|---|
| 목적 | 문제 계정을 제품 책임자가 즉시 막고, 크리에이터라면 공개 메뉴를 내리게 한다 |
| SRS References | API-33, REQ-FUNC-ADMIN-012, REQ-NFR-SEC-004, D-59, OPS-11 |
| 예상 수정 영역 | `api/accounts` (비활성화), `api/menus` 일괄 비공개 함수 호출 |
| Depends on | CMD-12, SEC-T04 |
| Blocks | TEST-05 |
| 병렬 실행 | ⛔ CMD-13·CMD-14와 같은 `api/accounts` 모듈 |
| 충돌 주의 | 메뉴 비공개는 CMD-12의 함수를 호출만 한다. `api/menus`를 직접 고치지 않는다 |

**Scope**
- 제품 책임자만, 비활성화·재활성화, 사유 선택, 처리 시각·처리자 기록
- 비활성화 → 다음 요청부터 로그인·모든 기능 거부 (SEC-T01의 차단 검사 사용)
- 크리에이터 비활성화 → 공개 메뉴 모두 비공개. 재활성화해도 자동 재공개 안 함
- 진행 중 의뢰 상태는 바꾸지 않음 (후속 조치는 OPS-11)
- 감사 로그 기록

**Out of Scope**
- 운영자 해제 (CMD-14), 진행 중 의뢰 자동 처리

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 고객을 비활성화하면 다음 로그인·요청이 거부되고, 재활성화하면 다시 로그인된다 | TEST-05: TC-ADMIN-012-01·04 |
| AC2 | 공개 메뉴 2개인 크리에이터를 비활성화하면 로그인 거부와 메뉴 비공개가 함께 일어난다 | TEST-05: TC-ADMIN-012-02 |
| AC3 | 운영자는 고객 계정을 비활성화할 수 없다 | TEST-05: TC-ADMIN-012-03 |

**Verification**
- 해당 TC 통과, 감사 로그 점검

**Definition of Done**
- 공통 DoD-1~8

---

## 6. Security·Privacy

### SEC-T01. 인증·세션·비밀번호 해시·비활성 계정 차단

| 항목 | 내용 |
|---|---|
| 목적 | 모든 보호된 API가 같은 방식으로 로그인 여부와 계정 상태를 확인하게 한다 |
| SRS References | REQ-FUNC-AUTH-001, REQ-NFR-SEC-002, REQ-FUNC-ADMIN-009, REQ-FUNC-ADMIN-012, D-03, SRS 8-2 `AUTH_REQUIRED` |
| 예상 수정 영역 | `auth/authentication` (미들웨어), `contracts/accounts`의 로그인 계약은 API-C02 소유 |
| Depends on | API-C02, DATA-01 |
| Blocks | CMD-02, CMD-14, SEC-T02 |
| 병렬 실행 | ⛔ SEC-T02와 병렬 불가 (같은 미들웨어 체인) |
| 충돌 주의 | 인증 기술(세션·토큰 등)은 이 Task에서 설계 결정으로 기록한다. SRS에 없는 다중 인증·소셜 로그인은 넣지 않는다 |

**Scope**
- 로그인·로그아웃, 비밀번호 해시 저장·검증 (평문 저장 0건)
- 공개 조회(API-10·11·13)는 로그인 없이 통과, 그 밖의 모든 API에 로그인 요구 (`AUTH_REQUIRED`, D-63)
- 매 요청마다 계정 상태 확인: 비활성 고객·크리에이터, 해제된 운영자는 **다음 요청부터** 거부

**Out of Scope**
- 역할·소유 권한 판단 (SEC-T02), 비밀번호 규칙 (설계)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 로그인 없이 의뢰 제출·판정 입력은 거부되고, 고객 로그인 뒤 제출은 진행된다 | TEST-05: TC-AUTH-001-01·02 |
| AC2 | 저장된 비밀번호가 평문이 아니다 | TEST-08: TC-SEC-002-01 |
| AC3 | 비활성화·해제된 계정의 다음 요청이 거부된다 | TEST-05: TC-ADMIN-012-01, TC-ADMIN-009-02 |
| AC4 | 로그인 없이 공개 메뉴·사례 조회는 통과하고 의뢰 제출은 거부된다 | TEST-05: TC-AUTH-001-04 |

**Verification**
- 해당 TC 통과, 저장소 점검

**Definition of Done**
- 공통 DoD-1~3·6~8

---

### SEC-T02. 역할·소유 권한 검사 공통 함수

| 항목 | 내용 |
|---|---|
| 목적 | "본인 의뢰", "해당 크리에이터", "승인된 운영자", "제품 책임자" 판단을 한 함수 묶음으로 만들어 모든 Query·Command가 같이 쓴다 |
| SRS References | SRS 3장 권한표, REQ-FUNC-AUTH-001, REQ-FUNC-ADMIN-001, REQ-FUNC-ADMIN-004, REQ-FUNC-INTAKE-006, REQ-NFR-PRIV-001, D-02, D-04 |
| 예상 수정 영역 | `auth/authorization` |
| Depends on | SEC-T01 |
| Blocks | Q-02, Q-03, CMD-03, CMD-08, CMD-12 |
| 병렬 실행 | ⛔ SEC-T01과 병렬 불가 |
| 충돌 주의 | 각 CMD·Q Task는 이 함수를 호출만 한다. 새 권한 규칙이 필요하면 이 Task에 변경 요청한다 |

**Scope**
- 고객 본인 의뢰 여부, 해당 크리에이터(의뢰의 메뉴 크리에이터) 여부, 승인된 운영자 여부, 제품 책임자 여부
- 운영자의 판정·보존 판정 입력 차단 (ADMIN-004)
- 제작 시작·완료는 해당 크리에이터만 (D-02)
- 남의 고객 → `FORBIDDEN`, 역할 없음 → `FORBIDDEN_ROLE`

**Out of Scope**
- 연락처 공개 시점 (SEC-T03)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 고객 계정으로 판정 입력은 거부된다 | TEST-05: TC-AUTH-001-03 |
| AC2 | 본인·승인된 운영자·해당 크리에이터 외의 사진·연락정보 열람 성공이 0건이다 | TEST-05: TC-PRIV-001-01 |
| AC3 | 권한표의 역할 × 동작 조합 단위 테스트가 통과한다 | TEST-05 (권한표 단위 테스트, SRS TC 보조) |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1~3·6~8

---

### SEC-T03. 연락처 공개 시점과 사진 접근 제한

| 항목 | 내용 |
|---|---|
| 목적 | 크리에이터가 고객 휴대폰 번호를 고객 동의 뒤에만 보게 하고, 사진은 권한 있는 사람만 받게 한다 |
| SRS References | REQ-NFR-PRIV-001, REQ-FUNC-INTAKE-005, D-60, 법률 검토 요청서 Q2 |
| 예상 수정 영역 | `api/requests` 응답 직렬화 (크리에이터 응답), 사진 저장소 접근 정책 |
| Depends on | Q-02, CMD-02, CMD-08 |
| Blocks | TEST-05 |
| 병렬 실행 | ⛔ Q-02와 병렬 불가 (같은 응답 직렬화 코드) |
| 충돌 주의 | **법률 검토(R6) Q2 결과로 공개 시점이 바뀔 수 있다.** 공개 조건을 한 함수에 모아 바꾸기 쉽게 둔다 |

**Scope**
- 크리에이터 응답의 휴대폰 번호: 의뢰가 '고객 확인 완료'에 **처음 도달한 뒤**부터 포함, 그 뒤 동의 무효·종료가 돼도 계속 포함 (D-60)
- 사진: 직접 링크로 받을 수 없게 하고, API-03 권한 검사를 통과한 요청에만 내려준다

**Out of Scope**
- 운영자·고객 본인 응답 (Q-02)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | '고객 확인 완료' 전 크리에이터 응답에 휴대폰 번호가 없고, 동의 뒤에는 있으며, 동의가 무효가 돼도 계속 있다 | TEST-05: TC-PRIV-001-02 |
| AC2 | 권한 없는 사람이 사진을 받을 수 없다 | TEST-05: TC-PRIV-001-01, TC-INTAKE-005-02 |

**Verification**
- 해당 TC 통과, 사진 저장소 정책 점검 (Inspection)

**Definition of Done**
- 공통 DoD-1~3·6~8

---

### SEC-T04. 감사 로그 기록 공통 함수

| 항목 | 내용 |
|---|---|
| 목적 | 민감 행위를 한 함수로 기록해 각 Command가 호출만 하면 되게 한다 |
| SRS References | REQ-NFR-SEC-004, E-14, D-14, D-57 |
| 예상 수정 영역 | `audit/` |
| Depends on | DATA-06 |
| Blocks | Q-02, CMD-08, CMD-14, CMD-15, JOB-03 |
| 병렬 실행 | ✅ 각 Command는 이 함수를 호출만 하므로 충돌하지 않는다 |
| 충돌 주의 | 함수 시그니처(행위자, 행위 종류, 대상)를 먼저 확정한다. 행위 종류 목록은 SRS SEC-004 문구에서만 가져온다 |

**Scope**
- 기록 대상 (SRS v1.5 SEC-004, PRD §6-7 L300): 의류 사진·연락정보 열람, 제작판정·보존 판정·예상가격 입력과 변경, 고객 동의와 무효화, 제작 시작, 계정 권한 변경(운영자 해제, 계정 비활성화·재활성화)
- 기록하지 않음: 의뢰 종료, 메뉴 공개·비공개, 사례 등록, 로그 열람
- 기록 실패가 업무 처리를 막는지 여부는 설계 결정으로 기록

**Out of Scope**
- 로그 열람 (ADMIN-011, MVP 이후), 1년 삭제 (JOB-03)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 열람·판정 변경·동의·무효화·제작 시작·계정 권한 변경마다 로그 1건이 남고, 의뢰 종료·메뉴 공개에는 남지 않으며, 로그를 고치거나 지울 수 없다 | TEST-05: TC-SEC-004-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1·2·5·7·8

---

### SEC-T05. HTTPS 강제

| 항목 | 내용 |
|---|---|
| 목적 | 모든 전송 구간을 HTTPS로만 받는다 |
| SRS References | REQ-NFR-SEC-001 |
| 예상 수정 영역 | 인프라·호스팅 설정 |
| Depends on | OQ-21 |
| Blocks | TEST-08 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 인프라 설정 파일을 JOB-04·OBS-T02와 같이 쓰면 담당자 한 명이 순서대로 반영한다 |

**Scope**
- HTTP 요청을 HTTPS로 넘기거나 거부, 사진 저장소 포함

**Out of Scope**
- 인증서 종류 선택 (설계)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 모든 엔드포인트가 HTTPS로만 응답한다 | TEST-08: TC-SEC-001-01 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1·2·7·8

---

## 7. Background Job

### JOB-01. 미연결 임시 사진 일일 정리

| 항목 | 내용 |
|---|---|
| 목적 | 제출되지 않은 사진을 오래 남기지 않는다 |
| SRS References | REQ-NFR-PRIV-003, D-30 |
| 예상 수정 영역 | `jobs/temp-photo-cleanup`, 스케줄러 설정 |
| Depends on | CMD-02 |
| Blocks | TEST-07 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 스케줄러 설정 파일을 JOB-02·03과 같이 쓰면 순서대로 반영한다 |

**Scope**
- 하루 1회, 업로드 24시간이 지난 미연결 사진 삭제 (실제 보관 최대 약 48시간)
- 삭제 건수 기록

**Out of Scope**
- 의뢰에 연결된 사진 (JOB-02)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 정리 실행 뒤 업로드 24시간이 지난 미연결 사진이 남아 있지 않고, 24시간 안의 사진과 연결된 사진은 남는다 | TEST-07: TC-PRIV-003-01 |

**Verification**
- 해당 TC 통과 (시각 고정 픽스처)

**Definition of Done**
- 공통 DoD-1·2·7·8

---

### JOB-02. 월 1회 개인정보 삭제·비식별화 스크립트

| 항목 | 내용 |
|---|---|
| 목적 | 종료·제작 완료 6개월이 지난 의뢰의 사진과 개인정보를 지우고, 판정·동의·KPI 기록은 비식별로 남긴다 |
| SRS References | REQ-NFR-PRIV-002, REQ-FUNC-STATE-004, D-24, D-58, OPS-09 |
| 예상 수정 영역 | `jobs/retention` |
| Depends on | CMD-10, CMD-11 |
| Blocks | OPS-T01, TEST-07 |
| 병렬 실행 | ⛔ JOB-03과 병렬 불가 (같은 보존 정책 스크립트) |
| 충돌 주의 | **법률 검토(R6) Q6~Q9 결과로 기간이 바뀔 수 있다.** 기간은 설정값으로 둔다 |

**Scope**
- 운영자가 월 1회 실행하는 스크립트 (자동 스케줄 아님)
- 보존 시작점 = 종료 시각, 제작 완료 시각, 또는 제작 시작 후 90일 (완료 기록이 없을 때, D-58)
- 6개월 경과 의뢰: 사진(추가정보 사진 포함)·의뢰 개인정보 삭제, 판정·동의·가격·KPI 기록은 개인 식별 불가로 변환
- 삭제 건수 출력 (OPS-09 기록용)

**Out of Scope**
- 백업 속 사본 삭제 (백업 30일 보관 만료로 처리, AVAIL-003)
- 외부 메신저 대화 삭제 (OPS-05, 운영 절차)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 6개월 지난 의뢰의 사진·개인정보가 지워지고 판정·동의·KPI 기록은 비식별로 남는다. 6개월 안의 의뢰는 그대로다 | TEST-07: TC-PRIV-002-01 |
| AC2 | 제작 시작 후 90일이 지나도록 완료 기록이 없는 의뢰는 90일째를 시작점으로 6개월 뒤 삭제 대상이 된다 | TEST-07: TC-PRIV-002-02 |

**Verification**
- 해당 TC 통과, 실행 결과 출력 형식 점검

**Definition of Done**
- 공통 DoD-1·2·7·8, 실행 방법이 OPS-T01 점검표에 있다

---

### JOB-03. 1년 지난 감사 로그 삭제

| 항목 | 내용 |
|---|---|
| 목적 | 감사 로그를 1년만 보관한다 |
| SRS References | REQ-NFR-SEC-004, D-57 |
| 예상 수정 영역 | `jobs/retention` |
| Depends on | SEC-T04 |
| Blocks | TEST-07 |
| 병렬 실행 | ⛔ JOB-02와 병렬 불가 |
| 충돌 주의 | 로그 삭제 권한은 이 작업에만 준다 (DATA-06 AC1). 법률 검토 Q10 결과로 기간이 바뀔 수 있으니 설정값으로 둔다 |

**Scope**
- 기록 후 1년 지난 감사 로그 삭제, 실행 주기는 JOB-02와 같은 월 1회로 묶을 수 있음 (설계)

**Out of Scope**
- 로그 열람

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 1년 지난 로그는 지워지고 1년 안의 로그는 남는다 | TEST-07: TC-SEC-004-02 |

**Verification**
- 해당 TC 통과

**Definition of Done**
- 공통 DoD-1·2·7·8

---

### JOB-04. 일일 백업과 복구 시연

| 항목 | 내용 |
|---|---|
| 목적 | 장애가 나도 의뢰·판정·동의 기록과 사진을 되살릴 수 있게 한다 |
| SRS References | REQ-NFR-AVAIL-003, D-15, D-45 |
| 예상 수정 영역 | 인프라 설정, `ops/backup` (복구 절차 문서) |
| Depends on | OQ-21 |
| Blocks | OBS-T03 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 인프라 설정 파일 공유 시 SEC-T05·OBS-T02와 순서대로 반영 |

**Scope**
- 매일 백업 (의뢰, 제작판정, 보존 판정, 가격 변경 기록, 고객 확인 기록, 의류 사진), 30일 보관
- 장애 후 24시간 안에 복구하는 절차 문서
- 파일럿 시작 전 복구 시연 1회 이상

**Out of Scope**
- 상시 가용성 모니터링 (AVAIL-001은 파일럿 종료 때 분석)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 백업에서 의뢰·판정·동의 기록·사진을 복구하는 시연이 성공한다 | TEST-08: TC-AVAIL-003-01 |
| AC2 | 30일 지난 백업이 남아 있지 않다 | TEST-08 (점검 항목) |

**Verification**
- 복구 시연 기록 (시각, 복구 대상, 소요 시간)

**Definition of Done**
- 공통 DoD-7·8, 복구 절차 문서가 운영자에게 공유됐다

---

## 8. Performance·Observability

### OBS-T01. KPI 추출 쿼리와 보고

| 항목 | 내용 |
|---|---|
| 목적 | 파일럿 KPI(북극성, 보조 KPI 1~3, 판정 완료율, 보존조건 이행률)를 시스템 기록과 운영 점검표에서 뽑는다 |
| SRS References | REQ-NFR-OBS-001~009, REQ-FUNC-PRICE-009, D-08, D-09, D-12, D-51, D-61 |
| 예상 수정 영역 | `analytics/kpi` |
| Depends on | CMD-05, CMD-07, OPS-T01 |
| Blocks | TEST-08, 출시 기준 R10 |
| 병렬 실행 | ✅ 읽기 전용 쿼리 |
| 충돌 주의 | 운영 데이터베이스가 아니라 읽기 복제본이나 내보낸 파일에서 실행한다 (설계) |

**Scope**
- 제출 수, 판정 완료율 (분모 = 제출 의뢰 − 고객 취소, D-12)
- 추가 질문 횟수 = 시스템 추가정보 요청 횟수 (D-61)
- 사진만으로 판단 불가 비율
- 최초·최종 가격 차이율 (기준가 상한, 최종 = 제작 시작 시점, D-08·D-08a)
- 보존조건 합의 여부, 제작 진행 비율(북극성, D-09)
- 제출→검토 시작 시간
- 보존조건 이행률 = OPS-03 스프레드시트 결과 ÷ 동의 기록의 필수 요소 수

**Out of Scope**
- 대시보드 화면 (SRS에 없음)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 각 KPI가 픽스처 데이터에서 기대값과 같게 계산된다 (예: 5만~8만 → 9만 차이율 12.5%) | TEST-08: TC-OBS-003-01, TC-OBS-005-01, TC-OBS-007-01, TC-OBS-008-01, TC-OBS-009-01 |

**Verification**
- 해당 TC 통과, 파일럿 전 시연 1회 (R10)

**Definition of Done**
- 공통 DoD-1·2·7·8

---

### OBS-T02. 응답 시간·오류 로그 수집

| 항목 | 내용 |
|---|---|
| 목적 | 성능 잠정 목표와 저장 성공률을 파일럿 중·종료 때 측정할 수단을 마련한다 |
| SRS References | REQ-NFR-PERF-001, REQ-NFR-PERF-002, REQ-NFR-AVAIL-001, REQ-NFR-AVAIL-002, D-27 |
| 예상 수정 영역 | 인프라 로그 설정 |
| Depends on | OQ-21 |
| Blocks | OBS-T03, 출시 기준 R9 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 인프라 설정 파일 공유 시 순서대로 반영 |

**Scope**
- 주요 고객 화면 요청(메뉴 목록·상세, 사례 목록·상세, 의뢰 작성, 본인 의뢰 조회·동의)과 제출 요청(API-02)의 응답 시간 기록
- 저장 시도·성공·실패, 업로드 실패, 입력 검증 실패를 구분하는 오류 로그

**Out of Scope**
- 성능 개선 작업 (R9: 출시 조건 아님)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 화면별 95번째 백분위 응답 시간을 로그에서 계산할 수 있다 | TEST-08: TC-PERF-001-01, TC-PERF-002-01 |
| AC2 | 저장 성공률과 전체 재입력 비율을 오류 로그에서 계산할 수 있다 | TEST-08: TC-AVAIL-001-01, TC-AVAIL-002-01 |

**Verification**
- 시험 환경에서 요청을 보내 로그 항목 확인

**Definition of Done**
- 공통 DoD-7·8

---

### OBS-T03. 저장·업로드·백업 실패 알림

| 항목 | 내용 |
|---|---|
| 목적 | 실패가 생기면 운영자가 알아채게 한다 |
| SRS References | REQ-NFR-OBS-010, D-15 |
| 예상 수정 영역 | 인프라 알림 설정, `ops/` 일일 점검 절차 |
| Depends on | JOB-04, OBS-T02 |
| Blocks | OPS-T01 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 이메일 발송 서비스(IF-07)는 MVP에서 쓰지 않는다 (SRS v1.5 4-1) |

**Scope**
- 호스팅 기본 오류 알림 설정, 또는 운영자 일일 오류 로그 점검 절차
- 대응 담당 = 승인된 운영자

**Out of Scope**
- 자체 알림 발송 기능

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 저장·업로드 실패를 일부러 일으키면 알림이나 일일 로그에서 확인된다 | TEST-08: TC-OBS-010-01 |

**Verification**
- 시연 기록

**Definition of Done**
- 공통 DoD-7·8

---

## 9. UI

UI Task는 MOCK-05 목 서버로 시작해 백엔드 구현이 끝나면 실제 API로 바꾼다. 고객 화면은 모두 REQ-NFR-ACC-001(대체 텍스트, 키보드 조작, WCAG 2.1 AA 대비, 모바일 폭) 점검 대상이다. 크리에이터·운영자·제품 책임자 화면은 접근성 점검 대상이 아니다.

### UI-01. 공통 레이아웃·로그인·역할별 이동·접근성 기본

| 항목 | 내용 |
|---|---|
| 목적 | 모든 화면이 같은 레이아웃과 로그인 흐름, 접근성 기본 규칙 위에서 만들어지게 한다 |
| SRS References | REQ-FUNC-AUTH-001, REQ-NFR-ACC-001, REQ-NFR-PERF-001 |
| 예상 수정 영역 | `ui/shared`, `ui/auth` (로그인) |
| Depends on | MOCK-05 |
| Blocks | UI-02, UI-03, UI-04, UI-06, UI-07, UI-09, UI-10 |
| 병렬 실행 | ⛔ 공통 컴포넌트라 먼저 단독으로 끝낸다 |
| 충돌 주의 | 이후 Task가 공통 컴포넌트를 고쳐야 하면 이 Task 담당자에게 변경 요청한다 |

**Scope**
- 공통 레이아웃, 오류 메시지 표시(누락 항목 목록 포함), 로그인·로그아웃 화면
- 로그인 뒤 역할별 첫 화면 이동 (고객·크리에이터·운영자·제품 책임자)
- 접근성 기본 컴포넌트: 이미지 대체 텍스트 필수, 키보드 초점, 대비 토큰, 모바일 폭 레이아웃

**Out of Scope**
- 각 업무 화면

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 로그인하지 않으면 보호된 화면에 들어갈 수 없고, 공개 메뉴·사례 화면은 로그인 없이 열린다 | TEST-05: TC-AUTH-001-01, TC-AUTH-001-04 (화면 경로) |
| AC2 | 공통 컴포넌트가 접근성 점검표 네 항목을 통과한다 | TEST-08: TC-ACC-001-01 |

**Verification**
- 접근성 점검표, 화면 단위 테스트

**Definition of Done**
- 공통 DoD-1·6·7·8

---

### UI-02. 고객 가입·탈퇴, 초대 수락 화면

| 항목 | 내용 |
|---|---|
| 목적 | 고객 가입·탈퇴와 크리에이터·운영자의 초대 수락을 화면으로 제공한다 |
| SRS References | REQ-FUNC-AUTH-002, REQ-FUNC-AUTH-003, REQ-FUNC-AUTH-004, REQ-NFR-ACC-001, D-49 |
| 예상 수정 영역 | `ui/auth`, `ui/account` |
| Depends on | UI-01 |
| Blocks | TEST-05, TEST-08 |
| 병렬 실행 | ✅ |
| 충돌 주의 | `ui/auth`는 UI-01도 쓴다. UI-01 완료 뒤 진행 |

**Scope**
- 가입 화면 (이메일·비밀번호·휴대폰 필수, 오류 표시)
- 초대 수락 화면 (크리에이터는 활동명·소개 입력)
- 탈퇴 화면 (거부 시 막는 의뢰 안내)

**Out of Scope**
- 이메일·휴대폰 인증 화면

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 가입·초대 수락·탈퇴가 화면에서 끝까지 된다 | TEST-05: TC-AUTH-002-01, TC-AUTH-003-01, TC-AUTH-004-01 (화면 E2E) |
| AC2 | 탈퇴가 거부되면 해당 의뢰가 화면에 안내된다 | TEST-05: TC-AUTH-004-02 |
| AC3 | 가입 화면이 접근성 점검을 통과한다 | TEST-08: TC-ACC-001-01 |

**Verification**
- 화면 E2E 테스트

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### UI-03. 공개 메뉴 목록·상세 화면

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 가격과 추가비용 조건을 보고 메뉴를 고르게 한다 |
| SRS References | REQ-FUNC-PRICE-001, REQ-FUNC-PRICE-006, REQ-NFR-ACC-001, REQ-NFR-PERF-001, D-49 |
| 예상 수정 영역 | `ui/customer/menus` |
| Depends on | UI-01 |
| Blocks | UI-05, TEST-04 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 목록: 공개 메뉴와 기본가격 또는 범위
- 상세: 메뉴명, 설명, 결과물 종류, 가격, 추가비용 조건 또는 '추가비용 없음', 예상 제작기간(참고용 표시), 크리에이터 활동명·소개, 의뢰하기 버튼

**Out of Scope**
- 검색·필터

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 상세에 가격과 추가비용 조건이 보인다 | TEST-04: TC-PRICE-001-01 (화면) |
| AC2 | 공개 메뉴가 없으면 오류 없이 빈 목록 안내가 나온다 | TEST-04: TC-PRICE-006-02 (화면) |
| AC3 | 접근성 점검 통과 | TEST-08: TC-ACC-001-01 |

**Verification**
- 화면 테스트, 접근성 점검

**Definition of Done**
- 공통 DoD-1·2·7·8

---

### UI-04. 사례 목록·상세 화면

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 비슷한 사례의 원본·완성품과 조건을 같은 형식으로 비교하게 한다 |
| SRS References | REQ-FUNC-CASE-001, REQ-FUNC-CASE-002, REQ-NFR-ACC-001, D-50 |
| 예상 수정 영역 | `ui/customer/cases` |
| Depends on | MOCK-04, UI-01 |
| Blocks | TEST-06, TEST-08 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 원본·완성품 사진(대체 텍스트 포함), 일곱 항목 고정 순서, '확인 필요'·'미제공' 표시, 공개 메뉴 링크
- 사례가 없을 때 안내 (문구는 OPS-T03)

**Out of Scope**
- 사례 탐색·필터 (D-23)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 두 사례가 같은 항목 순서로 보인다 | TEST-06: TC-CASE-001-01·02 (화면) |
| AC2 | 빈 항목이 두 표시 중 하나로 보이고 빈칸이 없다 | TEST-06: TC-CASE-002-01·02 |
| AC3 | 접근성 점검 통과 | TEST-08: TC-ACC-001-01 |

**Verification**
- 화면 테스트, 접근성 점검

**Definition of Done**
- 공통 DoD-1·2·7·8

---

### UI-05. 의뢰 작성 화면

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 사진·의류정보·보존 요소를 한 번에 제출하고, 업로드가 실패해도 입력을 다시 쓰지 않게 한다 |
| SRS References | REQ-FUNC-INTAKE-001, REQ-FUNC-INTAKE-002, REQ-FUNC-INTAKE-004, REQ-FUNC-INTAKE-007, REQ-FUNC-INTAKE-008, REQ-FUNC-INTAKE-009, REQ-FUNC-PRESERVE-001, REQ-NFR-ACC-001, REQ-NFR-PERF-002, REQ-NFR-AVAIL-002, D-16, D-41, D-43, D-52 |
| 예상 수정 영역 | `ui/customer/request-form` |
| Depends on | UI-03, OPS-T03 (문구. 확정 전에는 임시 문구와 버전) |
| Blocks | TEST-02, TEST-08 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 동의·책임 안내 문구는 OPS-T03의 `content/copy`에서 읽기만 한다. 화면 안에 문구를 하드코딩하지 않는다 (법률 검토 뒤 교체) |

**Scope**
- 메뉴(선택된 상태로 진입), 사진 1~10장 업로드(형식·크기 안내), 소재, 손상 상태, 보존 요소(종류·위치·설명·필수 여부, 1개 이상, '기타'는 설명 필수), 희망 결과물, 크기(선택)
- 개인정보 수집·이용 동의 (책임 안내 문구 포함, 안내문 버전 전송)
- 업로드 실패 시 실패 안내, **같은 화면을 떠나기 전까지** 사진 외 입력값과 성공한 사진 유지
- 제출 실패 시 빠진 항목 전부 표시

**Out of Scope**
- 화면을 떠난 뒤 입력 복원 (D-16), 촬영 가이드

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 업로드 실패 뒤 사진만 다시 올려 다른 항목 재입력 없이 제출된다 | TEST-02: TC-INTAKE-004-01·02 (화면 E2E) |
| AC2 | 빠진 항목이 화면에 모두 표시된다 | TEST-02: TC-INTAKE-002-01 (화면) |
| AC3 | 동의 화면에 분실·파손 책임 안내 문구가 있다 | TEST-02: TC-INTAKE-009-01 |
| AC4 | 접근성 점검 통과 | TEST-08: TC-ACC-001-01 |

**Verification**
- 화면 E2E, 접근성 점검

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### UI-06. 고객 의뢰 상세 화면

| 항목 | 내용 |
|---|---|
| 목적 | 고객이 상태·판정·가격 변경·보존 조건을 확인하고, 동의·취소·진행 안 함·추가정보 제출을 시스템 화면에서 하게 한다 |
| SRS References | REQ-FUNC-INTAKE-006, REQ-FUNC-INTAKE-010, REQ-FUNC-JUDGE-007, REQ-FUNC-PRICE-003, REQ-FUNC-PRESERVE-005, REQ-FUNC-PRESERVE-009, REQ-FUNC-STATUS-001, REQ-FUNC-STATE-002, REQ-NFR-ACC-001, D-10, D-37 |
| 예상 수정 영역 | `ui/customer/request-detail`, `ui/shared/request-summary` |
| Depends on | UI-01, OPS-T03 |
| Blocks | UI-08, TEST-08 |
| 병렬 실행 | ⛔ UI-08과 병렬 불가 (의뢰 요약 공통 컴포넌트 `ui/shared/request-summary`) |
| 충돌 주의 | 공통 요약 컴포넌트를 먼저 이 Task가 만들고 UI-08은 그 뒤 재사용한다 |

**Scope**
- 본인 의뢰 목록·상세, 상태 표시 이름(7-2 대응표)과 종료 사유
- 판정 결과(완료된 것만), 최초 표시가격·현재 예상가격·변경금액·변경사유, 재확인 필요 안내
- 요소별 보존 판정과 변경 범위, 필수 요소 '불가' 강조와 미보존 안내, 미판정 필수 요소 안내
- 동의 버튼 (조건 충족 시), 취소·진행 안 함 버튼 (상태에 맞게)
- '추가정보 요청' 상태에서 요청 내용 표시와 추가 제출 (사진·설명)

**Out of Scope**
- 재검토 요청 (MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 조건부 판정 요소의 판정값·변경 범위와 필수 요소 '불가' 강조가 동의 화면에 보인다 | TEST-03: TC-PRESERVE-009-01·03 (화면) |
| AC2 | 상태가 표시 이름으로 보인다 | TEST-02: TC-STATUS-001-01·03 (화면) |
| AC3 | 가격 변경 시 변경금액·사유가 함께 보인다 | TEST-04: TC-PRICE-003-01 (화면) |
| AC4 | 동의·취소·추가 제출이 화면에서 끝까지 된다 | TEST-03: TC-PRESERVE-005-01 / TEST-01: TC-STATE-002-01 / TEST-02: TC-INTAKE-010-01 (화면 E2E) |
| AC5 | 접근성 점검 통과 | TEST-08: TC-ACC-001-01 |

**Verification**
- 화면 E2E, 접근성 점검

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### UI-07. 크리에이터 메뉴 관리 화면

| 항목 | 내용 |
|---|---|
| 목적 | 크리에이터가 메뉴를 등록·수정·공개·비공개하게 한다 |
| SRS References | REQ-FUNC-PRICE-002, REQ-FUNC-PRICE-005, REQ-FUNC-PRICE-007, D-44, D-49 |
| 예상 수정 영역 | `ui/creator/menus` |
| Depends on | UI-01 |
| Blocks | OPS-T04, TEST-04 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 자기 메뉴 목록, 등록·수정 폼 (기본가격 또는 범위, 추가비용 조건 또는 '추가비용 없음', 예상 제작기간 선택)
- 공개·비공개, 공개 거부 시 빠진 항목 표시

**Out of Scope**
- 메뉴 삭제

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 가격·추가비용 조건이 없으면 공개 버튼이 거부와 빠진 항목을 보여준다 | TEST-04: TC-PRICE-002-01·02 (화면) |
| AC2 | 등록·공개·비공개가 화면에서 끝까지 된다 | TEST-04: TC-PRICE-005-01, TC-PRICE-002-03, TC-PRICE-007-01 (화면 E2E) |

**Verification**
- 화면 E2E

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### UI-08. 크리에이터 의뢰 상세 화면

| 항목 | 내용 |
|---|---|
| 목적 | 해당 크리에이터가 의뢰를 열람하고 판정·보존 판정·추가정보 요청·가격 변경·제작 시작·완료를 한 화면에서 처리하게 한다 |
| SRS References | REQ-FUNC-INTAKE-005, REQ-FUNC-JUDGE-001~006, REQ-FUNC-PRESERVE-002~004, REQ-FUNC-PRESERVE-006, REQ-FUNC-PRICE-008, REQ-FUNC-STATE-004, REQ-NFR-PRIV-001, D-60 |
| 예상 수정 영역 | `ui/creator/request-detail`, `ui/shared/request-summary` (재사용) |
| Depends on | UI-06 |
| Blocks | TEST-03 |
| 병렬 실행 | ⛔ UI-06과 병렬 불가 (공통 요약 컴포넌트) |
| 충돌 주의 | 공통 요약 컴포넌트를 고쳐야 하면 UI-06 담당자와 합의한다 |

**Scope**
- 자기 의뢰 목록과 상세 (제출 항목 전체, 사진)
- 고객 휴대폰 번호: 응답에 있을 때만 표시 (D-60, 서버가 결정)
- 판정 입력(판정값별 필수 항목, 빈 항목 표시), 요소별 보존 판정(조건부면 변경 범위), 추가정보 요청
- 가격 변경(사유 필수), 동의 무효화 경고 표시
- 제작 시작(미충족 항목 표시), 제작 완료 기록

**Out of Scope**
- 운영자 화면, '사진만으로 판단 불가' 수동 표시 (MVP 제외)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 동의 전에는 휴대폰 번호가 보이지 않고 동의 뒤에는 보인다 | TEST-05: TC-PRIV-001-02 (화면) |
| AC2 | 판정 필수 항목이 비면 빈 항목이 표시되고 완료되지 않는다 | TEST-03: TC-JUDGE-005-01 (화면) |
| AC3 | 제작 시작 조건이 안 되면 미충족 항목이 보인다 | TEST-03: TC-PRESERVE-006-01·02 (화면) |
| AC4 | 판정·가격 변경·제작 시작·완료가 화면에서 끝까지 된다 | TEST-03: TC-JUDGE-002-01, TC-PRICE-008-04, TC-PRESERVE-006-03 / TEST-01: TC-STATE-004-01 (화면 E2E) |

**Verification**
- 화면 E2E

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### UI-09. 운영자 의뢰 목록·열람·무응답 종료 화면

| 항목 | 내용 |
|---|---|
| 목적 | 운영자가 하루 2회 목록을 점검하고, 의뢰를 열람하고, 응답 없는 의뢰를 종료하게 한다 |
| SRS References | REQ-FUNC-ADMIN-001, REQ-FUNC-ADMIN-004, REQ-FUNC-ADMIN-005, REQ-FUNC-ADMIN-007, D-20 |
| 예상 수정 영역 | `ui/operator` |
| Depends on | UI-01 |
| Blocks | OPS-T01 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 최소 의뢰 목록 (최신순, 경과 시간)
- 의뢰 열람 (사진·연락정보 포함), **판정 입력 요소 없음** (ADMIN-004)
- '추가정보 요청' 의뢰의 무응답 종료 (메모 선택)

**Out of Scope**
- 검색·필터, 사례 등록 화면 (MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 목록이 최신순으로 경과 시간과 함께 보인다 | TEST-05: TC-ADMIN-007-01 (화면) |
| AC2 | 운영자 화면에 판정·보존 판정 입력 요소가 없다 | TEST-03: TC-ADMIN-004-01·02 (화면 점검) |
| AC3 | 무응답 종료가 화면에서 된다 | TEST-03: TC-ADMIN-005-01 (화면 E2E) |

**Verification**
- 화면 E2E

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

### UI-10. 제품 책임자 화면

| 항목 | 내용 |
|---|---|
| 목적 | 제품 책임자가 초대 링크를 만들고, 운영자를 해제하고, 고객·크리에이터 계정을 비활성화·재활성화하게 한다 |
| SRS References | REQ-FUNC-AUTH-003, REQ-FUNC-ADMIN-009, REQ-FUNC-ADMIN-012 |
| 예상 수정 영역 | `ui/owner` |
| Depends on | UI-01 |
| Blocks | OPS-T04, TEST-05 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 초대 생성 (이메일·역할) → 링크 표시·복사 (직접 전달)
- 운영자 목록과 해제
- 계정 찾기와 비활성화·재활성화 (사유 선택), 크리에이터 비활성화 시 메뉴가 비공개된다는 안내

**Out of Scope**
- 감사 로그 열람 화면 (MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 초대 링크가 화면에 표시되고 복사된다 | TEST-05: TC-AUTH-003-01 (화면) |
| AC2 | 해제·비활성화·재활성화가 화면에서 된다 | TEST-05: TC-ADMIN-009-02, TC-ADMIN-012-01·04 (화면 E2E) |

**Verification**
- 화면 E2E

**Definition of Done**
- 공통 DoD-1·2·6·7·8

---

## 10. Content·Operations

### OPS-T01. 운영 점검표 OPS-01~11

| 항목 | 내용 |
|---|---|
| 목적 | 시스템 밖에서 하는 운영 절차를 운영자 1~2명이 따라 할 수 있는 점검표로 만든다 |
| SRS References | SRS 4-2 OPS-01~11, REQ-NFR-OBS-009, 출시 기준 R8 |
| 예상 수정 영역 | `ops/checklists` |
| Depends on | Q-03, JOB-02, OBS-T03, UI-09 |
| Blocks | OBS-T01, 출시 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 점검표 문구는 SRS 4-2를 그대로 따른다. 절차를 바꾸려면 SRS 변경 요청 |

**Scope**
- OPS-01 상태 변화 알림, OPS-02·07 하루 2회 목록 점검, OPS-03 완성품 반영 결과 스프레드시트, OPS-04 무응답 종료 판단, OPS-05 업무용 연락 규칙, OPS-06 제작 시작 뒤 변경 기록, OPS-08 사례 동의 철회 당일 처리, OPS-09 월 1회 삭제 스크립트와 오래된 '제작 시작' 점검, OPS-10 재검토 요청 전달, OPS-11 비활성화 후속 조치
- 일일 오류 로그 점검 (OBS-T03 방식이 일일 점검일 때)

**Out of Scope**
- 시스템 기능 추가

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | OPS-01~11이 모두 점검표에 있고 주기·기록 위치가 적혀 있다 | 점검표 검수 (출시 기준 R8) |
| AC2 | 보존조건 이행률을 계산할 스프레드시트 형식이 있다 | TEST-08: TC-OBS-009-01 |

**Verification**
- 운영자 리허설 1회

**Definition of Done**
- 공통 DoD-7·8, 운영자가 점검표를 받았다

---

### OPS-T02. 실제 사례 시드 데이터와 사진 사용 동의서

| 항목 | 내용 |
|---|---|
| 목적 | 파일럿 시작 때 보여줄 실제 사례를 템플릿대로 모으고, 오프라인 동의서를 보관한다 |
| SRS References | REQ-FUNC-ADMIN-002, REQ-FUNC-ADMIN-006, REQ-FUNC-CASE-001, REQ-NFR-CONTENT-001, REQ-NFR-CONTENT-002, D-56 |
| 예상 수정 영역 | `seed/cases`, 오프라인 동의서 보관 |
| Depends on | DATA-05 (적재 단계만. 수집은 W1부터 가능) |
| Blocks | TEST-06, 출시 기준 R8 |
| 병렬 실행 | ✅ |
| 충돌 주의 | 테스트 샘플(MOCK-04)과 파일을 섞지 않는다 |

**Scope**
- 사례마다 원본·완성품 사진, 일곱 항목(모르면 '확인 필요'·'미제공'), 출처 하나, 동의 여부·일자
- 동의서 원본 보관 위치 기록
- 시드 데이터 적재와 검수

**Out of Scope**
- 사례 등록 화면 (MVP 이후)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 템플릿대로 넣은 사례가 CASE-001 형식으로 보이고, 제작기간이 빈 사례는 '확인 필요'나 미제공으로 보인다 | TEST-06: TC-ADMIN-002-01·02 |
| AC2 | 동의 여부·일자가 없는 사례는 넣지 않고, 있는 사례는 동의서가 보관돼 있다 | TEST-06: TC-ADMIN-006-01·02 |
| AC3 | 모든 사례에 출처가 하나씩 있고 템플릿 밖 항목이 없다 | TEST-06: TC-CONTENT-001-01, TC-CONTENT-002-01 |

**Verification**
- 시드 데이터 검수표

**Definition of Done**
- 공통 DoD-7·8

---

### OPS-T03. 화면 문구 (동의·책임 안내·상태 표시 이름)

| 항목 | 내용 |
|---|---|
| 목적 | 법률 검토 결과에 따라 바뀔 문구를 코드와 분리해 버전으로 관리한다 |
| SRS References | REQ-FUNC-INTAKE-008, REQ-FUNC-INTAKE-009, REQ-FUNC-STATUS-001, SRS 7-2 표시 이름 대응표, D-52, 법률 검토 요청서 Q1·Q17 |
| 예상 수정 영역 | `content/copy` |
| Depends on | 법률 검토(R6) — 문구 확정만. 임시 문구는 바로 작성 |
| Blocks | UI-05, UI-06 (문구 확정) |
| 병렬 실행 | ✅ |
| 충돌 주의 | 문구를 바꿀 때마다 안내문 버전을 올린다. 이미 동의한 의뢰의 버전 기록은 바꾸지 않는다 |

**Scope**
- 개인정보 수집·이용 동의문 (목적, 항목, 보관 기간, 거부 권리)과 분실·파손 책임 안내 (한 화면, 한 버전)
- 상태 표시 이름 8개 (7-2 대응표 그대로), 사례 없음 안내
- 임시 문구 v0 → 법률 검토 회신 뒤 확정 v1

**Out of Scope**
- 약관 작성 (법률 검토 Q17 결과에 따라 별도 판단)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 동의문에 분실·파손 책임 안내가 들어 있다 | TEST-02: TC-INTAKE-009-01 |
| AC2 | 상태 표시 이름이 7-2 대응표와 같다 | TEST-02: TC-STATUS-001-01·03 |
| AC3 | 확정 문구가 법률 검토 회신을 반영했다 | 출시 기준 R6 (변경 기록) |

**Verification**
- 문구 검수, 법률 검토 회신 대조

**Definition of Done**
- 공통 DoD-7·8, 문구 버전 기록이 있다

---

### OPS-T04. 크리에이터 온보딩

| 항목 | 내용 |
|---|---|
| 목적 | 파일럿 크리에이터가 초대를 받아 메뉴를 공개하고 개인정보 규칙에 동의하게 한다 |
| SRS References | REQ-FUNC-AUTH-003, REQ-FUNC-PRICE-005, OPS-05, 출시 기준 R8 |
| 예상 수정 영역 | 운영 문서 (`ops/onboarding`) |
| Depends on | CMD-14, UI-07, UI-10 |
| Blocks | 출시 |
| 병렬 실행 | ✅ |
| 충돌 주의 | — |

**Scope**
- 초대 링크 전달, 메뉴 등록·공개 안내, OPS-05 규칙(업무용 연락처만, 삭제 시 외부 대화도 삭제) 동의 받기

**Out of Scope**
- 크리에이터 개인정보 약정서 형식 (법률 검토 Q13 결과)

**Acceptance Criteria**

| # | 기준 | 실행 Test |
|---|---|---|
| AC1 | 파일럿 크리에이터 전원이 메뉴를 하나 이상 공개했다 | 운영 점검표 (출시 기준 R8) |
| AC2 | 전원의 OPS-05 동의 기록이 있다 | 운영 점검표 |

**Verification**
- 운영 점검표

**Definition of Done**
- 공통 DoD-7·8

---

## 11. Test

Test Task는 각 구현 Task의 Acceptance Criteria를 **실행 가능한 형태로 모은 것**이다. 아래 표의 TC는 SRS v1.7 9-3·9-4의 MVP Test Case 170개(기능 142, 비기능 28)를 그대로 옮겼고, 한 TC는 한 Test Task에만 속한다. "실행 형태"가 자동 테스트인 TC는 CI에서 매번 실행하고, 점검표·분석 스크립트·시연은 출시 전 한 번 이상 실행해 기록을 남긴다.

| 실행 형태 | 뜻 |
|---|---|
| 자동 테스트 | API 또는 화면 E2E 테스트 코드로 만들어 CI에서 실행 |
| 점검표 | 사람이 정해진 항목을 확인하고 결과를 기록 |
| 분석 스크립트 | 기록 데이터를 읽어 값을 계산하는 스크립트를 실행 |
| 시연 | 실제 동작을 보여주고 시각·결과를 기록 |

---

### TEST-01. 의뢰 상태 전이와 허용 동작 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 상태 모델(T1~T14)과 허용 동작표가 모든 의뢰 Command에서 지켜지는지 자동 테스트로 확인한다 |
| SRS References | REQ-FUNC-STATE-001, REQ-FUNC-STATE-002, REQ-FUNC-STATE-003, REQ-FUNC-STATE-004, SRS 7-2 |
| 예상 수정 영역 | `tests/state` |
| Depends on | MOCK-03, CMD-05, CMD-10, CMD-11 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 11개 (자동 테스트 대상 11개)
- 사용 픽스처: MOCK-03 (상태별 의뢰)
- SRS TC 외 보조 검사: 전이표 전체(T1~T14 × 8개 상태) 표 기반 단위 테스트 (CMD-01 AC2)

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 11개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-STATE-001-01 | REQ-FUNC-STATE-001 | 정상 | '판정 완료'·가능 판정·필수 요소 판정 완료에서 고객 동의 → '고객 확인 완료' | Test | 자동 테스트 |
| TC-STATE-001-02 | REQ-FUNC-STATE-001 | 실패 | '제작판정 대기'에서 고객 확인 시도 → 거부, 상태 유지 | Test | 자동 테스트 |
| TC-STATE-001-03 | REQ-FUNC-STATE-001 | 실패 | '제작 시작'에서 예상가격 변경 → 거부 | Test | 자동 테스트 |
| TC-STATE-001-04 | REQ-FUNC-STATE-001 | 정상 | '제작판정 대기'에서 해당 크리에이터 첫 열람 → '검토 중' | Test | 자동 테스트 |
| TC-STATE-002-01 | REQ-FUNC-STATE-002 | 정상 | '검토 중'에서 고객 취소 → '종료(고객 취소)' | Test | 자동 테스트 |
| TC-STATE-002-02 | REQ-FUNC-STATE-002 | 정상 | '판정 완료'에서 진행 안 함 → '종료(진행 안 함)' | Test | 자동 테스트 |
| TC-STATE-002-03 | REQ-FUNC-STATE-002 | 실패 | '제작 시작'에서 고객 취소 → 거부 | Test | 자동 테스트 |
| TC-STATE-003-01 | REQ-FUNC-STATE-003 | 정상 | '불가'로 판정 완료 → '종료(불가 판정)' | Test | 자동 테스트 |
| TC-STATE-003-02 | REQ-FUNC-STATE-003 | 실패 | '종료(불가 판정)'에서 판정 변경 → 거부 | Test | 자동 테스트 |
| TC-STATE-004-01 | REQ-FUNC-STATE-004 | 정상 | '제작 시작'에서 해당 크리에이터 완료 기록 → '제작 완료', 완료 시각 기록 | Test | 자동 테스트 |
| TC-STATE-004-02 | REQ-FUNC-STATE-004 | 실패 | '고객 확인 완료'에서 완료 기록 → 거부 | Test | 자동 테스트 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-02. 의뢰 제출·추가정보·상태 표시 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 의뢰 등록 흐름 전체(사진 업로드, 제출 검증, 소유 확인, 동의, 추가정보, 상태 표시)를 확인한다 |
| SRS References | REQ-FUNC-INTAKE-001~010, REQ-FUNC-PRESERVE-001, REQ-FUNC-STATUS-001 |
| 예상 수정 영역 | `tests/intake` |
| Depends on | MOCK-03, Q-02, CMD-04, UI-05 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 29개 (자동 테스트 대상 28개)
- 사용 픽스처: MOCK-01, MOCK-02, MOCK-03
- SRS TC 외 보조 검사: 사진 10MB 초과·형식 오류 거부 (D-41, CMD-02 AC3)

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 29개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-INTAKE-001-01 | REQ-FUNC-INTAKE-001 | 정상 | 필수항목 모두 입력해 제출 → 의뢰 1건 저장, 다섯 항목 포함 | Test | 자동 테스트 |
| TC-INTAKE-001-02 | REQ-FUNC-INTAKE-001 | 실패 | 저장 오류 → 실패 응답, 의뢰 미생성 | Test | 자동 테스트 |
| TC-INTAKE-002-01 | REQ-FUNC-INTAKE-002 | 실패 | 필수항목 일부 비움 → 의뢰 미생성, 빈 항목 전부 표시 | Test | 자동 테스트 |
| TC-INTAKE-002-02 | REQ-FUNC-INTAKE-002 | 정상 | 필수항목 모두 채움 → 누락 표시 없이 진행 | Test | 자동 테스트 |
| TC-INTAKE-002-03 | REQ-FUNC-INTAKE-002 | 실패 | 사진 0장으로 제출 → 의뢰 미생성, '사진' 누락 표시 | Test | 자동 테스트 |
| TC-INTAKE-002-04 | REQ-FUNC-INTAKE-002 | 정상 | 크기만 비우고 제출 → 제출 진행 | Test | 자동 테스트 |
| TC-INTAKE-003-01 | REQ-FUNC-INTAKE-003 | 정상 | 정상 저장 후 상태 조회 → '제작판정 대기' | Test | 자동 테스트 |
| TC-INTAKE-003-02 | REQ-FUNC-INTAKE-003 | 실패 | 저장 실패 후 조회 → 의뢰 없음 | Test | 자동 테스트 |
| TC-INTAKE-004-01 | REQ-FUNC-INTAKE-004 | 실패 | 사진 업로드 실패 → 실패 안내, 유지 대상 값 남아 있음 | Test | 자동 테스트 |
| TC-INTAKE-004-02 | REQ-FUNC-INTAKE-004 | 정상 | 사진만 다시 올려 제출 → 다른 항목 재입력 없이 완료 | Test | 자동 테스트 |
| TC-INTAKE-005-01 | REQ-FUNC-INTAKE-005 | 정상 | 해당 크리에이터가 열람 → 다섯 항목 모두 보임 | Test | 자동 테스트 |
| TC-INTAKE-005-02 | REQ-FUNC-INTAKE-005 | 실패 | 다른 크리에이터가 열람 → 거부 | Test | 자동 테스트 |
| TC-INTAKE-006-01 | REQ-FUNC-INTAKE-006 | 정상 | 고객이 본인 의뢰 조회 → 제출 내용 표시 | Test | 자동 테스트 |
| TC-INTAKE-006-02 | REQ-FUNC-INTAKE-006 | 실패 | 고객 B가 고객 A 의뢰 조회 → 거부 | Test | 자동 테스트 |
| TC-INTAKE-007-01 | REQ-FUNC-INTAKE-007 | 실패 | 고객 A가 고객 B의 사진 식별자로 제출 → 의뢰 미생성, 없는 사진과 같은 응답 | Test | 자동 테스트 |
| TC-INTAKE-007-02 | REQ-FUNC-INTAKE-007 | 정상 | 본인이 올린 사진만으로 제출 → 소유 확인 통과 | Test | 자동 테스트 |
| TC-INTAKE-008-01 | REQ-FUNC-INTAKE-008 | 실패 | 개인정보 동의 없이 제출 → 의뢰 미생성, 동의 안내 | Test | 자동 테스트 |
| TC-INTAKE-008-02 | REQ-FUNC-INTAKE-008 | 정상 | 동의 후 제출 → 동의 시각·안내문 버전 기록 | Test | 자동 테스트 |
| TC-INTAKE-009-01 | REQ-FUNC-INTAKE-009 | 실패 | 개인정보 동의 화면에 분실·파손 책임 안내 문구가 있음 | Inspection | 점검표 |
| TC-INTAKE-010-01 | REQ-FUNC-INTAKE-010 | 정상 | '추가정보 요청'에서 사진 2장·설명 제출 → 응답 기록, '검토 중' | Test | 자동 테스트 |
| TC-INTAKE-010-02 | REQ-FUNC-INTAKE-010 | 실패 | '검토 중'에서 추가 제출 → 거부 | Test | 자동 테스트 |
| TC-INTAKE-010-03 | REQ-FUNC-INTAKE-010 | 실패 | 사진·설명 모두 비우고 제출 → 거부 | Test | 자동 테스트 |
| TC-INTAKE-002-05 | REQ-FUNC-INTAKE-002 | 실패 | 사진 11장으로 제출 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-001-01 | REQ-FUNC-PRESERVE-001 | 정상 | 필수 보존 요소 지정 → 요소·필수 여부 기록 | Test | 자동 테스트 |
| TC-PRESERVE-001-02 | REQ-FUNC-PRESERVE-001 | 실패 | 보존 요소 0개로 제출 → 의뢰 미생성, 보존 요소 누락 표시 (D-17) | Test | 자동 테스트 |
| TC-PRESERVE-001-03 | REQ-FUNC-PRESERVE-001 | 정상 | 보존 요소 1개, 필수 표시 없이 제출 → 진행 | Test | 자동 테스트 |
| TC-STATUS-001-01 | REQ-FUNC-STATUS-001 | 정상 | 제출 직후 고객 로그인 조회 → '접수 완료·크리에이터 전달' 표시 | Test 또는 Demonstration | 자동 테스트 + 시연 |
| TC-STATUS-001-02 | REQ-FUNC-STATUS-001 | 실패 | '검토 중' 전 확인 → '검토 중' 미표시 | Test | 자동 테스트 |
| TC-STATUS-001-03 | REQ-FUNC-STATUS-001 | 정상 | 크리에이터 첫 열람 후 고객 조회 → '검토 중' 표시 | Test | 자동 테스트 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-03. 판정·보존 판정·동의·무효화·제작 시작 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 고객 동의 무결성(출시 기준 R5)을 포함해 판정부터 제작 시작까지를 확인한다 |
| SRS References | REQ-FUNC-JUDGE-001~008, REQ-FUNC-PRESERVE-002~009, REQ-FUNC-ADMIN-004, REQ-FUNC-ADMIN-005 |
| 예상 수정 영역 | `tests/judgment` |
| Depends on | MOCK-03, Q-02, CMD-05, CMD-06, CMD-07, CMD-09, CMD-11, UI-08 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 47개 (자동 테스트 대상 47개)
- 사용 픽스처: MOCK-01, MOCK-03 (필수 요소 미판정·'불가'·동의 무효 의뢰)
- SRS TC 외 보조 검사: —

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 47개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-JUDGE-001-01 | REQ-FUNC-JUDGE-001 | 정상 | 세 값 중 하나 선택 → 판정에 기록 | Test | 자동 테스트 |
| TC-JUDGE-001-02 | REQ-FUNC-JUDGE-001 | 실패 | 판정값 미선택 후 완료 → 완료 안 됨 | Test | 자동 테스트 |
| TC-JUDGE-001-03 | REQ-FUNC-JUDGE-001 | 실패 | '제작 시작' 상태에서 판정 입력 → 거부 | Test | 자동 테스트 |
| TC-JUDGE-002-01 | REQ-FUNC-JUDGE-002 | 정상 | '제작 가능' + 가격 범위 + 적용조건 → 함께 저장 | Test | 자동 테스트 |
| TC-JUDGE-002-02 | REQ-FUNC-JUDGE-002 | 실패 | '제작 가능' + 가격 범위 없음 → 완료 안 됨 | Test | 자동 테스트 |
| TC-JUDGE-003-01 | REQ-FUNC-JUDGE-003 | 정상 | '조건부 가능' + 사유·추가조건·가격 범위 → 저장 | Test | 자동 테스트 |
| TC-JUDGE-003-02 | REQ-FUNC-JUDGE-003 | 실패 | '조건부 가능' + 사유·추가조건 없음 → 완료 안 됨 | Test | 자동 테스트 |
| TC-JUDGE-004-01 | REQ-FUNC-JUDGE-004 | 정상 | '불가' + 가격 범위 없음 → 저장 | Test | 자동 테스트 |
| TC-JUDGE-004-02 | REQ-FUNC-JUDGE-004 | 실패 | '불가' + 불가 사유 없음으로 완료 → 완료 안 됨 (D-22) | Test | 자동 테스트 |
| TC-JUDGE-005-01 | REQ-FUNC-JUDGE-005 | 실패 | 가격 범위·필수 조건 없이 완료 → 완료 안 됨 | Test | 자동 테스트 |
| TC-JUDGE-005-02 | REQ-FUNC-JUDGE-005 | 정상 | 판정값별 필수 항목 모두 채움 → 완료 저장 | Test | 자동 테스트 |
| TC-JUDGE-006-01 | REQ-FUNC-JUDGE-006 | 정상 | 추가정보 요청 → 내용 기록, 요청 횟수 +1 | Test | 자동 테스트 |
| TC-JUDGE-006-02 | REQ-FUNC-JUDGE-006 | 실패 | '추가정보 요청'에서 운영자 무응답 종료 → '종료(무응답)', 이후 판정 입력 거부 | Test | 자동 테스트 |
| TC-JUDGE-007-01 | REQ-FUNC-JUDGE-007 | 정상 | 판정 완료 후 고객 확인 → 판정값·가격 범위·조건 표시 | Test, Demonstration | 자동 테스트 + 시연 |
| TC-JUDGE-007-02 | REQ-FUNC-JUDGE-007 | 실패 | 판정 미완료 시 고객 확인 → 판정 결과 미표시 | Test | 자동 테스트 |
| TC-JUDGE-008-02 | REQ-FUNC-JUDGE-008 | 정상 | 추가정보 요청 1회 후 표시 없이 완료 → 자동 표시 | Test | 자동 테스트 |
| TC-PRESERVE-002-01 | REQ-FUNC-PRESERVE-002 | 정상 | 요소마다 판정값 선택 → 요소별 판정 기록 | Test | 자동 테스트 |
| TC-PRESERVE-002-02 | REQ-FUNC-PRESERVE-002 | 실패 | 필수 요소 하나 미판정 → 제작 시작 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-002-03 | REQ-FUNC-PRESERVE-002 | 실패 | 세 값 외의 보존 판정값 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-002-04 | REQ-FUNC-PRESERVE-002 | 실패 | 다른 크리에이터·운영자의 보존 판정 입력 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-003-01 | REQ-FUNC-PRESERVE-003 | 정상 | '보존 가능' 판정 → 제작조건에 기록 | Test | 자동 테스트 |
| TC-PRESERVE-003-02 | REQ-FUNC-PRESERVE-003 | 실패 | 판정 저장 실패 → 제작조건에 미기록 | Test | 자동 테스트 |
| TC-PRESERVE-004-01 | REQ-FUNC-PRESERVE-004 | 정상 | '조건부 가능' + 변경 범위 → 판정과 범위 함께 기록 (고객 표시는 TC-PRESERVE-009-01) | Test | 자동 테스트 |
| TC-PRESERVE-004-02 | REQ-FUNC-PRESERVE-004 | 실패 | '조건부 가능' + 변경 범위 없음 → 저장 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-005-01 | REQ-FUNC-PRESERVE-005 | 정상 | 모두 판정 후 고객 동의 → 유효한 확인 기록, 상태 '고객 확인 완료' | Test | 자동 테스트 |
| TC-PRESERVE-005-02 | REQ-FUNC-PRESERVE-005 | 실패 | 미판정 요소 있음 → 확인 기록 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-005-03 | REQ-FUNC-PRESERVE-005 | 실패 | 고객 B가 고객 A 의뢰에 동의 시도 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-005-04 | REQ-FUNC-PRESERVE-005 | 실패 | 제작판정이 '불가'인 의뢰에 동의 시도 → 기록 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-006-01 | REQ-FUNC-PRESERVE-006 | 실패 | 필수 요소 판정 미완료 → 제작 시작 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-006-02 | REQ-FUNC-PRESERVE-006 | 실패 | 고객 확인 없음 → 제작 시작 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-006-03 | REQ-FUNC-PRESERVE-006 | 정상 | 판정·고객 확인 완료 → 제작 시작 처리 | Test | 자동 테스트 |
| TC-PRESERVE-006-04 | REQ-FUNC-PRESERVE-006 | 실패 | 동의 후 예상가격 변경으로 확인 무효 → 제작 시작 안 됨 | Test | 자동 테스트 |
| TC-PRESERVE-006-05 | REQ-FUNC-PRESERVE-006 | 실패 | 조건 충족 상태에서 운영자·고객이 제작 시작 시도 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-007-01 | REQ-FUNC-PRESERVE-007 | 정상 | 동의 후 확인 기록 조회 → 동의 시점 판정값·예상가격·요소별 보존 판정 포함 | Test | 자동 테스트 |
| TC-PRESERVE-007-02 | REQ-FUNC-PRESERVE-007 | 실패 방지 | 동의 후 가격 변경 → 확인 기록 속 가격은 동의 시점 값 유지 | Test | 자동 테스트 |
| TC-PRESERVE-008-01 | REQ-FUNC-PRESERVE-008 | 정상 | '고객 확인 완료'에서 예상가격 변경 → 확인 무효, 상태 '판정 완료' | Test | 자동 테스트 |
| TC-PRESERVE-008-02 | REQ-FUNC-PRESERVE-008 | 정상 | '고객 확인 완료'에서 보존 판정 하나 변경 → 확인 무효 | Test | 자동 테스트 |
| TC-PRESERVE-008-03 | REQ-FUNC-PRESERVE-008 | 실패 | '제작 시작' 상태에서 판정·가격 변경 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-008-04 | REQ-FUNC-PRESERVE-008 | 정상 | 무효 후 고객 재동의 → 새 확인 기록, 제작 시작 가능 | Test | 자동 테스트 |
| TC-PRESERVE-009-01 | REQ-FUNC-PRESERVE-009 | 정상 | 조건부 판정 요소 → 판정값·변경 범위가 동의 화면에 표시 | Test | 자동 테스트 |
| TC-PRESERVE-009-02 | REQ-FUNC-PRESERVE-009 | 실패 | 다른 고객이 의뢰 열람 → 거부 | Test | 자동 테스트 |
| TC-PRESERVE-009-03 | REQ-FUNC-PRESERVE-009 | 정상 | 필수 요소 '불가' 판정 → 동의 화면에 강조와 미보존 안내 표시 | Test | 자동 테스트 |
| TC-ADMIN-004-01 | REQ-FUNC-ADMIN-004 | 실패 | 운영자가 제작판정 입력 → 거부 | Test | 자동 테스트 |
| TC-ADMIN-004-02 | REQ-FUNC-ADMIN-004 | 실패 | 운영자가 보존 판정 입력 → 거부 | Test | 자동 테스트 |
| TC-ADMIN-004-03 | REQ-FUNC-ADMIN-004 | 정상 | 해당 크리에이터가 같은 판정 입력 → 저장 | Test | 자동 테스트 |
| TC-ADMIN-005-01 | REQ-FUNC-ADMIN-005 | 정상 | '추가정보 요청'에서 운영자 무응답 종료 → '종료(무응답)' | Test | 자동 테스트 |
| TC-ADMIN-005-02 | REQ-FUNC-ADMIN-005 | 실패 | '검토 중'에서 무응답 종료 → 거부 | Test | 자동 테스트 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-04. 메뉴·가격 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 메뉴 공개 규칙, 가격 표시, 예상가격 변경과 최초 가격 보존을 확인한다 |
| SRS References | REQ-FUNC-PRICE-001~009, REQ-NFR-CONTENT-003 |
| 예상 수정 영역 | `tests/menus` |
| Depends on | MOCK-02, Q-01, CMD-03, CMD-07, CMD-12, UI-03, UI-07 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 25개 (자동 테스트 대상 24개)
- 사용 픽스처: MOCK-01, MOCK-02
- SRS TC 외 보조 검사: —

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 25개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-PRICE-001-01 | REQ-FUNC-PRICE-001 | 정상 | 공개 메뉴 상세 → 기본가격(또는 범위)·추가비용 조건 표시 | Test | 자동 테스트 |
| TC-PRICE-001-02 | REQ-FUNC-PRICE-001 | 실패 | 비공개 메뉴 접근 → 미표시 | Test | 자동 테스트 |
| TC-PRICE-002-01 | REQ-FUNC-PRICE-002 | 실패 | 기본가격·가격 범위 모두 없음 → 공개 안 됨 | Test | 자동 테스트 |
| TC-PRICE-002-02 | REQ-FUNC-PRICE-002 | 실패 | 추가비용 발생조건 없음 → 공개 안 됨 | Test | 자동 테스트 |
| TC-PRICE-002-03 | REQ-FUNC-PRICE-002 | 정상 | 가격·추가비용 조건 모두 있음 → 공개 | Test | 자동 테스트 |
| TC-PRICE-003-01 | REQ-FUNC-PRICE-003 | 정상 | 예상가격 변경 → 변경금액·사유 함께 표시 | Test | 자동 테스트 |
| TC-PRICE-003-02 | REQ-FUNC-PRICE-003 | 실패 | 변경이 저장되지 않은 상태에서 고객 조회 → 변경금액·사유 없이 기존 가격 표시 (사유 검증은 TC-PRICE-008-01로 이동) | Test | 자동 테스트 |
| TC-PRICE-004-01 | REQ-FUNC-PRICE-004 | 정상 | 한 번 이상 변경 후 조회 → 최초 표시가격 유지 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-PRICE-004-02 | REQ-FUNC-PRICE-004 | 실패 | 최초 가격 덮어쓰기 시도 → 기존 값 유지 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-PRICE-004-03 | REQ-FUNC-PRICE-004 | 정상 | 제출 후 메뉴 가격 변경 → 의뢰의 최초 표시가격은 제출 시점 값 유지 | Test | 자동 테스트 |
| TC-PRICE-005-01 | REQ-FUNC-PRICE-005 | 정상 | 크리에이터가 메뉴 등록 → 비공개 메뉴 생성 | Test | 자동 테스트 |
| TC-PRICE-005-02 | REQ-FUNC-PRICE-005 | 실패 | 크리에이터 B가 A의 메뉴 수정 → 거부 | Test | 자동 테스트 |
| TC-PRICE-005-03 | REQ-FUNC-PRICE-005 | 실패 | 공개 메뉴의 가격을 모두 비우는 수정 → 거부 | Test | 자동 테스트 |
| TC-PRICE-002-04 | REQ-FUNC-PRICE-002 | 정상 | 추가비용 조건 대신 '추가비용 없음' 선택 후 공개 → 공개, 고객 화면에 '추가비용 없음' 표시 | Test | 자동 테스트 |
| TC-PRICE-006-01 | REQ-FUNC-PRICE-006 | 정상 | 공개 2개·비공개 1개 → 목록에 공개 2개만 가격과 함께 표시 | Test | 자동 테스트 |
| TC-PRICE-006-02 | REQ-FUNC-PRICE-006 | 정상 | 공개 메뉴 없음 → 빈 목록, 오류 없음 | Test | 자동 테스트 |
| TC-PRICE-007-01 | REQ-FUNC-PRICE-007 | 정상 | 진행 중 의뢰가 있는 메뉴 비공개 → 목록에서 사라지고 의뢰는 계속 진행 | Test | 자동 테스트 |
| TC-PRICE-007-02 | REQ-FUNC-PRICE-007 | 실패 | 비공개 메뉴로 의뢰 제출 → 거부 | Test | 자동 테스트 |
| TC-PRICE-008-01 | REQ-FUNC-PRICE-008 | 실패 | 사유 없이 가격 변경 → 저장 안 됨 | Test | 자동 테스트 |
| TC-PRICE-008-02 | REQ-FUNC-PRICE-008 | 실패 | '검토 중'에서 가격 변경 → 거부 | Test | 자동 테스트 |
| TC-PRICE-008-03 | REQ-FUNC-PRICE-008 | 실패 | 다른 크리에이터가 가격 변경 → 거부 | Test | 자동 테스트 |
| TC-PRICE-008-04 | REQ-FUNC-PRICE-008 | 정상 | '판정 완료'에서 사유와 함께 변경 → 기록 추가 | Test | 자동 테스트 |
| TC-PRICE-009-01 | REQ-FUNC-PRICE-009 | 정상 | 최초 5만~8만, 새 가격 9만 → 화면에 변경금액 1만 원 표시. 차이율 12.5%는 KPI 분석에서 검증 | Test | 자동 테스트 |
| TC-PRICE-009-02 | REQ-FUNC-PRICE-009 | 정상 | 최초 6만, 새 가격 6만~7만 → 변경금액 1만 | Test | 자동 테스트 |
| TC-CONTENT-003-01 | REQ-NFR-CONTENT-003 | — | 메뉴 가격이 크리에이터 정의값과 같고 자동 산출값 0건 | Inspection | 점검표 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-05. 인증·권한·열람 제한·계정 관리 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 누가 무엇을 볼 수 있고 할 수 있는지(연락처 공개 시점 D-60 포함)와 계정 생명주기를 확인한다 |
| SRS References | REQ-FUNC-AUTH-001~004, REQ-FUNC-ADMIN-001, REQ-FUNC-ADMIN-007, REQ-FUNC-ADMIN-009, REQ-FUNC-ADMIN-012, REQ-NFR-PRIV-001, REQ-NFR-SEC-004 |
| 예상 수정 영역 | `tests/access` |
| Depends on | MOCK-03, Q-03, CMD-13, CMD-14, CMD-15, SEC-T03, UI-02, UI-10 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 25개 (자동 테스트 대상 24개)
- 사용 픽스처: MOCK-01, MOCK-03 (동의 후 무효가 된 의뢰)
- SRS TC 외 보조 검사: 권한표 역할 × 동작 단위 테스트 (SEC-T02 AC3)

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 25개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-ADMIN-001-01 | REQ-FUNC-ADMIN-001 | 정상 | 승인된 운영자 열람 → 사진·연락정보 보임 | Test | 자동 테스트 |
| TC-ADMIN-001-02 | REQ-FUNC-ADMIN-001 | 실패 | 미승인·해제된 운영자 열람 → 거부 | Test | 자동 테스트 |
| TC-ADMIN-007-01 | REQ-FUNC-ADMIN-007 | 정상 | 의뢰 3건 → 최신순, 상태·제출 시각·경과 시간 표시 | Test | 자동 테스트 |
| TC-ADMIN-007-02 | REQ-FUNC-ADMIN-007 | 실패 | 해제된 운영자가 목록 열람 → 거부 | Test | 자동 테스트 |
| TC-ADMIN-007-03 | REQ-FUNC-ADMIN-007 | 정상 | 목록에 사진·연락정보 없음 | Inspection | 점검표 |
| TC-ADMIN-009-02 | REQ-FUNC-ADMIN-009 | 정상 | 승인된 운영자 해제 → 다음 열람 거부 | Test | 자동 테스트 |
| TC-ADMIN-009-03 | REQ-FUNC-ADMIN-009 | 실패 | 운영자가 다른 운영자를 해제하려 함 → 거부 | Test | 자동 테스트 |
| TC-ADMIN-012-01 | REQ-FUNC-ADMIN-012 | 정상 | 고객 계정 비활성화 → 다음 로그인·요청 거부 | Test | 자동 테스트 |
| TC-ADMIN-012-02 | REQ-FUNC-ADMIN-012 | 정상 | 공개 메뉴 2개인 크리에이터 비활성화 → 로그인 거부, 메뉴 비공개 | Test | 자동 테스트 |
| TC-ADMIN-012-03 | REQ-FUNC-ADMIN-012 | 실패 | 운영자가 고객 계정 비활성화 시도 → 거부 | Test | 자동 테스트 |
| TC-ADMIN-012-04 | REQ-FUNC-ADMIN-012 | 정상 | 비활성 고객 재활성화 → 다시 로그인 가능 | Test | 자동 테스트 |
| TC-AUTH-001-01 | REQ-FUNC-AUTH-001 | 실패 | 로그인 없이 의뢰 제출·판정 입력 → 거부 | Test | 자동 테스트 |
| TC-AUTH-001-02 | REQ-FUNC-AUTH-001 | 정상 | 고객 계정 로그인 후 의뢰 제출 → 진행 | Test | 자동 테스트 |
| TC-AUTH-001-03 | REQ-FUNC-AUTH-001 | 실패 | 고객 계정으로 판정 입력 → 거부 | Test | 자동 테스트 |
| TC-AUTH-001-04 | REQ-FUNC-AUTH-001 | 정상 | 로그인하지 않은 방문자가 공개 메뉴 목록·상세와 사례 카드 조회 → 표시, 의뢰 제출 시도 → `AUTH_REQUIRED` 거부 | Test | 자동 테스트 |
| TC-AUTH-002-01 | REQ-FUNC-AUTH-002 | 정상 | 새 이메일·휴대폰 번호로 가입 → 계정 생성, 로그인 가능 | Test | 자동 테스트 |
| TC-AUTH-002-02 | REQ-FUNC-AUTH-002 | 실패 | 휴대폰 번호 없이 가입 → 거부 | Test | 자동 테스트 |
| TC-AUTH-002-03 | REQ-FUNC-AUTH-002 | 실패 | 가입된 이메일로 다시 가입 → 거부 | Test | 자동 테스트 |
| TC-AUTH-003-01 | REQ-FUNC-AUTH-003 | 정상 | 제품 책임자가 초대 링크 생성 → 직접 전달 → 초대받은 사람이 수락해 크리에이터 계정 생성 | Test | 자동 테스트 |
| TC-AUTH-003-02 | REQ-FUNC-AUTH-003 | 실패 | 이미 쓴 초대 링크로 재가입 → 거부 | Test | 자동 테스트 |
| TC-AUTH-004-01 | REQ-FUNC-AUTH-004 | 정상 | '검토 중' 의뢰만 있을 때 탈퇴 → 의뢰 '종료(고객 취소)', 이메일·휴대폰 삭제 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-AUTH-004-02 | REQ-FUNC-AUTH-004 | 실패 | '제작 시작' 의뢰가 있을 때 탈퇴 → 거부, 해당 의뢰 안내 | Test | 자동 테스트 |
| TC-SEC-004-01 | REQ-NFR-SEC-004 | — | 열람·판정 변경·동의·무효화·제작 시작·계정 권한 변경 행위마다 감사 로그 1건, 의뢰 종료·메뉴 공개에는 로그 없음, 로그 수정·삭제 불가 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-PRIV-001-01 | REQ-NFR-PRIV-001 | — | 고객 본인·승인된 운영자·해당 크리에이터 외 주체의 사진·연락정보 열람 성공 0건, 본인 고객은 열람 성공 | Test | 자동 테스트 |
| TC-PRIV-001-02 | REQ-NFR-PRIV-001 | — | 해당 크리에이터가 '고객 확인 완료' 전에 의뢰를 열면 휴대폰 번호가 보이지 않고, 고객 동의 뒤에는 보이며, 이후 동의가 무효가 돼도 계속 보인다 | Test | 자동 테스트 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-06. 사례 카드 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 사례가 같은 형식으로 보이고, 미확인 정보가 꾸며지지 않으며, 동의 없는 사례가 없는지 확인한다 |
| SRS References | REQ-FUNC-CASE-001, REQ-FUNC-CASE-002, REQ-FUNC-ADMIN-002, REQ-FUNC-ADMIN-006, REQ-NFR-CONTENT-001, REQ-NFR-CONTENT-002 |
| 예상 수정 영역 | `tests/cases`, 시드 데이터 검수표 |
| Depends on | MOCK-01, Q-04, UI-04, OPS-T02 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 11개 (자동 테스트 대상 2개)
- 사용 픽스처: MOCK-04 (자동 테스트), OPS-T02 시드 데이터 (점검)
- SRS TC 외 보조 검사: 비공개 메뉴에 연결된 사례의 메뉴 링크 미표시 (D-50, Q-04 AC3)

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 11개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-CASE-001-01 | REQ-FUNC-CASE-001 | 정상 | 사례 열람 → 원본·완성품과 일곱 항목 같은 형식 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-CASE-001-02 | REQ-FUNC-CASE-001 | 실패 | 항목 구성이 다른 두 사례 → 같은 항목 순서로 표시 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-CASE-002-01 | REQ-FUNC-CASE-002 | 정상 | 제작기간 미확인 → '확인 필요' 또는 미제공 표시 | Inspection | 점검표 |
| TC-CASE-002-02 | REQ-FUNC-CASE-002 | 실패 방지 | 값 없는 항목 → 빈칸·추정값으로 표시되지 않음 | Inspection | 점검표 |
| TC-CASE-002-03 | REQ-FUNC-CASE-002 | 정상 | 운영자가 '확인 필요'와 '미제공'을 각각 고른 항목 → 각 표시가 그대로 보임 | Inspection | 점검표 |
| TC-ADMIN-002-01 | REQ-FUNC-ADMIN-002 | 정상 | 시드 데이터 검수: 템플릿 항목대로 넣은 사례가 CASE-001 형식으로 보임 | Inspection, Demonstration | 점검표 + 시연 |
| TC-ADMIN-002-02 | REQ-FUNC-ADMIN-002 | 실패 | 시드 데이터에서 제작기간을 비운 사례 → '확인 필요' 또는 미제공 표시 | Inspection | 점검표 |
| TC-ADMIN-006-01 | REQ-FUNC-ADMIN-006 | 실패 | 동의 여부·일자가 없는 사례는 시드 데이터에 넣지 않음 (검수) | Inspection | 점검표 |
| TC-ADMIN-006-02 | REQ-FUNC-ADMIN-006 | 정상 | 동의 여부·일자가 있는 사례가 시드 데이터로 들어가고 오프라인 동의서가 보관됨 | Inspection | 점검표 |
| TC-CONTENT-001-01 | REQ-NFR-CONTENT-001 | — | 모든 사례에 출처(크리에이터 제공 / 운영자 확인)가 하나씩 기록돼 있음 | Inspection | 점검표 |
| TC-CONTENT-002-01 | REQ-NFR-CONTENT-002 | — | 템플릿 외 항목 구성 0건 | Inspection | 점검표 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-07. 보존 기간·삭제 작업 테스트

| 항목 | 내용 |
|---|---|
| 목적 | 임시 사진 정리, 6개월 삭제·비식별화, 90일 안전장치, 감사 로그 1년 삭제를 시각 고정 데이터로 확인한다 |
| SRS References | REQ-NFR-PRIV-002, REQ-NFR-PRIV-003, REQ-NFR-SEC-004 |
| 예상 수정 영역 | `tests/jobs` |
| Depends on | MOCK-03, JOB-01, JOB-02, JOB-03 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 4개 (자동 테스트 대상 4개)
- 사용 픽스처: MOCK-03 (기간 경과 의뢰), 시각 고정
- SRS TC 외 보조 검사: —

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 4개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-SEC-004-02 | REQ-NFR-SEC-004 | — | 기록 후 1년이 지난 감사 로그 → 삭제됨, 1년 안의 로그 → 남아 있음 | Test | 자동 테스트 |
| TC-PRIV-002-01 | REQ-NFR-PRIV-002 | — | 종료·제작 완료 6개월이 지난 의뢰 → 사진·개인정보 삭제, 판정·동의·KPI 기록은 개인 식별 불가 상태로 남음 | Test, Inspection | 자동 테스트 + 점검표 |
| TC-PRIV-002-02 | REQ-NFR-PRIV-002 | — | 제작 시작 후 90일이 지나도록 완료 기록이 없는 의뢰 → 90일째를 시작점으로 6개월 뒤 삭제 대상이 됨 | Test | 자동 테스트 |
| TC-PRIV-003-01 | REQ-NFR-PRIV-003 | — | 하루 1회 정리 실행 후, 업로드 24시간이 지난 미연결 사진이 남아 있지 않음 | Test | 자동 테스트 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-08. 비기능 점검·시연·KPI 기록 확인

| 항목 | 내용 |
|---|---|
| 목적 | 보안·백업·접근성·성능 측정 수단과 KPI 기록이 출시 기준 R4·R9·R10을 만족하는지 확인한다 |
| SRS References | REQ-NFR-PERF-001, REQ-NFR-PERF-002, REQ-NFR-AVAIL-001~003, REQ-NFR-SEC-001, REQ-NFR-SEC-002, REQ-NFR-ACC-001, REQ-NFR-OBS-001~010 |
| 예상 수정 영역 | `tests/nfr`, 점검표, 시연 기록 |
| Depends on | MOCK-01, SEC-T05, OBS-T01, UI-02, UI-04, UI-05, UI-06 |
| Blocks | TEST-09 |
| 병렬 실행 | ✅ 다른 TEST Task와 병렬 가능 (테스트 파일이 나뉨) |
| 충돌 주의 | 픽스처 파일(MOCK-01~04)은 읽기만 한다. 테스트에 필요한 데이터는 테스트 안에서 추가하고 픽스처 원본을 고치지 않는다 |

**Scope**
- 아래 MVP Test Case 18개 (자동 테스트 대상 2개)
- 사용 픽스처: MOCK-03, 시험 환경 로그
- SRS TC 외 보조 검사: 30일 지난 백업 미보관 점검 (JOB-04 AC2)

**Out of Scope**
- MVP 이후 Test Case (SRS 9-3·9-4에서 범위가 'MVP 이후'인 행)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | 아래 Test Case 18개가 모두 작성되고 통과했다 (정상·실패 모두) |
| AC2 | 실패한 TC가 있으면 원인 Task와 함께 기록됐다 |

**Test Case**

| TC | 요구사항 | 유형 | 시나리오 | SRS 검증 방법 | 실행 형태 |
|---|---|---|---|---|---|
| TC-PERF-001-01 | REQ-NFR-PERF-001 | — | 주요 고객 화면 응답 시간 측정 → 3초 이내 | Analysis | 분석 스크립트 |
| TC-PERF-002-01 | REQ-NFR-PERF-002 | — | 의류정보 제출 후 성공·실패 응답 시간 측정 → 5초 이내 | Test, Analysis | 자동 테스트 + 분석 스크립트 |
| TC-AVAIL-001-01 | REQ-NFR-AVAIL-001 | — | 파일럿 종료 시 오류 로그로 저장 성공률 계산 | Analysis | 분석 스크립트 |
| TC-AVAIL-002-01 | REQ-NFR-AVAIL-002 | — | 파일럿 종료 시 오류 로그로 전체 재입력 비율 계산 | Analysis | 분석 스크립트 |
| TC-AVAIL-003-01 | REQ-NFR-AVAIL-003 | — | 백업에서 의뢰·판정·동의 기록·사진 복구 시연 | Demonstration | 시연 |
| TC-SEC-001-01 | REQ-NFR-SEC-001 | — | 모든 엔드포인트가 HTTPS로만 응답하는지 검사 | Inspection, Test | 자동 테스트 + 점검표 |
| TC-SEC-002-01 | REQ-NFR-SEC-002 | — | 저장된 비밀번호가 평문이 아닌지 검사 | Inspection | 점검표 |
| TC-ACC-001-01 | REQ-NFR-ACC-001 | — | 고객 화면 대체 텍스트·키보드 조작·글자 대비·모바일 폭 점검 | Inspection | 점검표 |
| TC-OBS-001-01 | REQ-NFR-OBS-001 | — | 제출 건마다 제출 시각 기록 확인 | Inspection | 점검표 |
| TC-OBS-002-01 | REQ-NFR-OBS-002 | — | 판정 완료 건마다 판정값·완료 시각 기록 확인 | Inspection | 점검표 |
| TC-OBS-003-01 | REQ-NFR-OBS-003 | — | 추가정보 요청 2회 의뢰 → 추가 질문 횟수 2로 집계 (외부 질문 미포함, D-61) | Analysis | 분석 스크립트 |
| TC-OBS-004-01 | REQ-NFR-OBS-004 | — | 사진만으로 판단 불가 의뢰 표시 확인 | Analysis | 분석 스크립트 |
| TC-OBS-005-01 | REQ-NFR-OBS-005 | — | 차이율 계산용 값 기록 확인 | Analysis | 분석 스크립트 |
| TC-OBS-006-01 | REQ-NFR-OBS-006 | — | 의뢰마다 보존조건 합의 완료 여부 기록 확인 | Inspection | 점검표 |
| TC-OBS-007-01 | REQ-NFR-OBS-007 | — | 의뢰마다 제작 진행 여부 기록 확인 | Analysis | 분석 스크립트 |
| TC-OBS-008-01 | REQ-NFR-OBS-008 | — | 제출·검토 시작 시각 차이 계산용 값 기록 확인 | Analysis | 분석 스크립트 |
| TC-OBS-009-01 | REQ-NFR-OBS-009 | — | 완성품 수령 후 반영 결과 기록으로 보존조건 이행률 계산 가능 | Analysis | 분석 스크립트 |
| TC-OBS-010-01 | REQ-NFR-OBS-010 | — | 저장·업로드 실패를 일으켜 호스팅 기본 오류 알림 또는 일일 오류 로그에서 확인됨 | Demonstration | 시연 |

**Verification**
- 자동 테스트: CI 실행 결과
- 점검표·분석·시연: 결과 기록을 Task에 첨부

**Definition of Done**
- 공통 DoD-2·8
- 실패 0건, 또는 실패한 Should TC를 제품 책임자가 위험 수용으로 기록 (출시 기준 R3)

---

### TEST-09. 추적성·출시 기준 보고서

| 항목 | 내용 |
|---|---|
| 목적 | 모든 TEST 결과를 모아 PRD Must AC → 요구사항 → TC 통과 여부와 출시 기준 R1~R5 충족 여부를 보고한다 |
| SRS References | SRS 9-2 (PRD AC → 요구사항 → TC), SRS 11장 MVP Release Criteria R1~R5·R9·R10 |
| 예상 수정 영역 | `reports/release` |
| Depends on | TEST-01, TEST-02, TEST-03, TEST-04, TEST-05, TEST-06, TEST-07, TEST-08 |
| Blocks | 출시 판단 |
| 병렬 실행 | ⛔ 마지막 단계. 다른 TEST가 끝나야 한다 |
| 충돌 주의 | — |

**Scope**
- SRS 9-2의 PRD Must AC(M1~M4, M4-N4 제외)마다 연결 TC 통과 여부
- R1 Must 48개, R2 Must AC, R3 Should 7개, R4 비기능 Must, R5 동의 무결성 TC 결과
- R9 성능 측정 수단 동작, R10 KPI 시연 결과

**Out of Scope**
- R6 법률 검토, R8 운영 준비 판단 (제품 책임자가 별도 확인)

**Acceptance Criteria**

| # | 기준 |
|---|---|
| AC1 | SRS 9-2의 모든 Must AC 행에 통과·실패가 표시돼 있다 |
| AC2 | R1~R5의 충족 여부가 근거 TC와 함께 적혀 있다 |
| AC3 | 통과하지 못한 Should TC마다 제품 책임자의 위험 수용 기록이 있다 |

**Verification**
- 보고서를 제품 책임자가 검토

**Definition of Done**
- 공통 DoD-8, 보고서가 출시 판단 회의 자료로 공유됐다

---

## 12. 추적성 (SRS 요구사항 → Task → Test)

SRS v1.7의 MVP 요구사항마다 구현 Task와 Test Task를 연결했다. 구현 Task는 각 Task의 SRS References에서, Test Task는 11장 Test Case 표에서 자동으로 뽑았다.

| 요구사항 | 구현·운영 Task | Test Task (MVP TC 수) |
|---|---|---|
| REQ-FUNC-INTAKE-001 | API-C04, DATA-03, CMD-02, CMD-03, UI-05 | TEST-02 (2) |
| REQ-FUNC-INTAKE-002 | API-C04, DATA-03, CMD-03, UI-05 | TEST-02 (5) |
| REQ-FUNC-INTAKE-003 | API-C04, DATA-03, CMD-01, CMD-03 | TEST-02 (2) |
| REQ-FUNC-INTAKE-004 | API-C04, DATA-03, CMD-02, UI-05 | TEST-02 (2) |
| REQ-FUNC-INTAKE-005 | API-C04, DATA-03, Q-02, SEC-T03, UI-08 | TEST-02 (2) |
| REQ-FUNC-INTAKE-006 | API-C04, DATA-03, Q-02, SEC-T02, UI-06 | TEST-02 (2) |
| REQ-FUNC-INTAKE-007 | API-C04, DATA-03, CMD-03, UI-05 | TEST-02 (2) |
| REQ-FUNC-INTAKE-008 | API-C04, DATA-03, CMD-03, UI-05, OPS-T03 | TEST-02 (2) |
| REQ-FUNC-INTAKE-009 | API-C04, DATA-03, CMD-03, UI-05, OPS-T03 | TEST-02 (1) |
| REQ-FUNC-INTAKE-010 | API-C04, DATA-03, CMD-04, UI-06 | TEST-02 (3) |
| REQ-FUNC-JUDGE-001 | API-C05, DATA-04, CMD-05, UI-08 | TEST-03 (3) |
| REQ-FUNC-JUDGE-002 | API-C05, DATA-04, CMD-05, UI-08 | TEST-03 (2) |
| REQ-FUNC-JUDGE-003 | API-C05, DATA-04, CMD-05, UI-08 | TEST-03 (2) |
| REQ-FUNC-JUDGE-004 | API-C05, DATA-04, CMD-05, UI-08 | TEST-03 (2) |
| REQ-FUNC-JUDGE-005 | API-C05, DATA-04, CMD-05, UI-08 | TEST-03 (2) |
| REQ-FUNC-JUDGE-006 | API-C05, DATA-04, CMD-04, CMD-11, UI-08 | TEST-03 (2) |
| REQ-FUNC-JUDGE-007 | API-C05, DATA-04, Q-02, UI-06 | TEST-03 (2) |
| REQ-FUNC-JUDGE-008 | API-C05, DATA-04, CMD-04, CMD-05 | TEST-03 (1) |
| REQ-FUNC-PRICE-001 | API-C03, DATA-02, MOCK-02, Q-01, UI-03 | TEST-04 (2) |
| REQ-FUNC-PRICE-002 | API-C03, DATA-02, MOCK-02, CMD-12, UI-07 | TEST-04 (4) |
| REQ-FUNC-PRICE-003 | API-C05, DATA-02, Q-02, CMD-07, UI-06 | TEST-04 (2) |
| REQ-FUNC-PRICE-004 | DATA-02, DATA-03, CMD-03, CMD-07 | TEST-04 (3) |
| REQ-FUNC-PRICE-005 | API-C03, DATA-02, MOCK-02, CMD-12, UI-07, OPS-T04 | TEST-04 (3) |
| REQ-FUNC-PRICE-006 | API-C03, DATA-02, MOCK-02, Q-01, UI-03 | TEST-04 (2) |
| REQ-FUNC-PRICE-007 | API-C03, DATA-02, MOCK-02, Q-01, CMD-03, CMD-12, UI-07 | TEST-04 (2) |
| REQ-FUNC-PRICE-008 | API-C05, DATA-02, CMD-07, UI-08 | TEST-04 (4) |
| REQ-FUNC-PRICE-009 | API-C05, DATA-02, CMD-07, OBS-T01 | TEST-04 (2) |
| REQ-FUNC-PRESERVE-001 | API-C04, DATA-03, CMD-03, UI-05 | TEST-02 (3) |
| REQ-FUNC-PRESERVE-002 | API-C05, DATA-04, CMD-06, UI-08 | TEST-03 (4) |
| REQ-FUNC-PRESERVE-003 | API-C05, DATA-04, CMD-06, UI-08 | TEST-03 (2) |
| REQ-FUNC-PRESERVE-004 | API-C05, DATA-04, CMD-06, UI-08 | TEST-03 (2) |
| REQ-FUNC-PRESERVE-009 | API-C05, Q-02, UI-06 | TEST-03 (3) |
| REQ-FUNC-PRESERVE-005 | API-C05, DATA-04, CMD-08, UI-06 | TEST-03 (4) |
| REQ-FUNC-PRESERVE-006 | API-C05, DATA-04, CMD-09, UI-08 | TEST-03 (5) |
| REQ-FUNC-PRESERVE-007 | API-C05, DATA-04, CMD-08 | TEST-03 (2) |
| REQ-FUNC-PRESERVE-008 | API-C05, DATA-04, MOCK-03, CMD-08, CMD-05, CMD-06, CMD-07 | TEST-03 (4) |
| REQ-FUNC-CASE-001 | API-C06, DATA-05, MOCK-04, Q-04, UI-04, OPS-T02 | TEST-06 (2) |
| REQ-FUNC-CASE-002 | API-C06, DATA-05, MOCK-04, Q-04, UI-04 | TEST-06 (3) |
| REQ-FUNC-STATUS-001 | API-C04, Q-02, UI-06, OPS-T03 | TEST-02 (3) |
| REQ-FUNC-ADMIN-001 | API-C04, MOCK-01, Q-02, SEC-T02, UI-09 | TEST-05 (2) |
| REQ-FUNC-ADMIN-002 | DATA-05, OPS-T02 | TEST-06 (2) |
| REQ-FUNC-ADMIN-004 | API-C05, CMD-05, CMD-06, SEC-T02, UI-09 | TEST-03 (3) |
| REQ-FUNC-ADMIN-005 | API-C04, CMD-11, UI-09 | TEST-03 (2) |
| REQ-FUNC-ADMIN-006 | DATA-05, OPS-T02 | TEST-06 (2) |
| REQ-FUNC-ADMIN-007 | API-C06, Q-03, UI-09 | TEST-05 (3) |
| REQ-FUNC-ADMIN-009 | API-C02, DATA-01, MOCK-01, CMD-14, SEC-T01, UI-10 | TEST-05 (2) |
| REQ-FUNC-ADMIN-012 | API-C02, DATA-01, MOCK-01, CMD-15, SEC-T01, UI-10 | TEST-05 (4) |
| REQ-FUNC-AUTH-001 | API-C01, API-C02, DATA-01, MOCK-01, Q-01, Q-04, SEC-T01, SEC-T02, UI-01 | TEST-05 (4) |
| REQ-FUNC-AUTH-002 | API-C02, DATA-01, CMD-13, UI-02 | TEST-05 (3) |
| REQ-FUNC-AUTH-003 | API-C02, DATA-01, CMD-14, UI-02, UI-10, OPS-T04 | TEST-05 (2) |
| REQ-FUNC-AUTH-004 | API-C02, DATA-01, CMD-13, UI-02 | TEST-05 (2) |
| REQ-FUNC-STATE-001 | API-C01, DATA-03, MOCK-03, CMD-01 | TEST-01 (4) |
| REQ-FUNC-STATE-002 | API-C04, DATA-03, MOCK-03, CMD-11, UI-06 | TEST-01 (3) |
| REQ-FUNC-STATE-003 | API-C05, DATA-03, MOCK-03, Q-02, CMD-05 | TEST-01 (2) |
| REQ-FUNC-STATE-004 | API-C05, DATA-03, MOCK-03, CMD-10, JOB-02, UI-08 | TEST-01 (2) |
| REQ-NFR-PERF-001 | Q-01, Q-04, OBS-T02, UI-01, UI-03 | TEST-08 (1) |
| REQ-NFR-PERF-002 | CMD-03, OBS-T02, UI-05 | TEST-08 (1) |
| REQ-NFR-AVAIL-001 | CMD-03, OBS-T02 | TEST-08 (1) |
| REQ-NFR-AVAIL-002 | OBS-T02, UI-05 | TEST-08 (1) |
| REQ-NFR-AVAIL-003 | JOB-04 | TEST-08 (1) |
| REQ-NFR-SEC-001 | SEC-T05 | TEST-08 (1) |
| REQ-NFR-SEC-002 | DATA-01, CMD-13, SEC-T01 | TEST-08 (1) |
| REQ-NFR-SEC-004 | DATA-06, Q-02, CMD-15, SEC-T04, JOB-03 | TEST-05 (1), TEST-07 (1) |
| REQ-NFR-PRIV-001 | API-C04, MOCK-03, Q-02, SEC-T02, SEC-T03, UI-08 | TEST-05 (2) |
| REQ-NFR-PRIV-002 | DATA-03, MOCK-03, CMD-10, JOB-02 | TEST-07 (2) |
| REQ-NFR-PRIV-003 | DATA-03, CMD-02, JOB-01 | TEST-07 (1) |
| REQ-NFR-ACC-001 | UI-01, UI-02, UI-03, UI-04, UI-05, UI-06 | TEST-08 (1) |
| REQ-NFR-OBS-001 | DATA-03, CMD-03, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-002 | DATA-04, CMD-05, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-003 | DATA-04, CMD-04, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-004 | DATA-03, CMD-04, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-005 | DATA-02, CMD-07, CMD-09, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-006 | DATA-04, CMD-08, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-007 | DATA-04, CMD-08, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-008 | DATA-03, Q-02, OBS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-009 | OBS-T01, OPS-T01 | TEST-08 (1) |
| REQ-NFR-OBS-010 | OBS-T03 | TEST-08 (1) |
| REQ-NFR-CONTENT-001 | API-C06, DATA-05, MOCK-04, Q-04, OPS-T02 | TEST-06 (1) |
| REQ-NFR-CONTENT-002 | API-C06, DATA-05, MOCK-04, Q-04, OPS-T02 | TEST-06 (1) |
| REQ-NFR-CONTENT-003 | API-C03, DATA-02, Q-01, CMD-12 | TEST-04 (1) |

> 점검 결과: MVP 요구사항 80개(기능 55, 비기능 25), MVP Test Case 170개. 구현 Task가 없거나 Test가 없는 요구사항: 0건.

---

## 13. 병렬 실행 충돌 규칙 요약

| 공유 영역 | 병렬 불가 Task | 규칙 |
|---|---|---|
| 마이그레이션 순서 | DATA-01~06 | 번호 순서대로 한 명씩 |
| `contracts/errors` | API-C01 ↔ 나머지 API-C | API-C01 먼저. 새 오류 코드는 API-C01 담당에게 요청 |
| `contracts/requests` | API-C04 → API-C05 | API-C04가 뼈대, API-C05는 하위 구조만 추가 |
| `domain/request-state` | CMD-01 ↔ 의뢰 Command 전체 | CMD-01 먼저. 이후 전이 추가 금지 |
| `api/requests` | Q-02, CMD-03, CMD-04, CMD-11, SEC-T03 | 핸들러별 파일 분리를 먼저 하고 진행. 응답 직렬화는 Q-02 → SEC-T03 순서 |
| `api/judgments` | CMD-05 → CMD-06 | 제작판정·보존 판정 파일을 나누거나 순서대로 |
| `api/production` | CMD-09 → CMD-10 | 순서대로 |
| `api/menus` | Q-01 ↔ CMD-12 (CMD-15는 호출만) | 조회·변경 파일 분리 뒤 진행 |
| `api/accounts` | CMD-13, CMD-14, CMD-15 | 한 명씩, 또는 기능별 파일 분리 |
| `auth/` | SEC-T01 → SEC-T02 | 순서대로. 다른 Task는 호출만 |
| `jobs/retention` | JOB-02 ↔ JOB-03 | 한 명씩 |
| `ui/shared` | UI-01 → 나머지 UI, UI-06 → UI-08 | 공통 컴포넌트는 소유 Task에 변경 요청 |
| 인프라 설정 | SEC-T05, JOB-04, OBS-T02, OBS-T03 | 병렬 가능하나 설정 파일 반영은 한 사람이 순서대로 |
| 픽스처 | MOCK-01~04 ↔ TEST 전체 | TEST는 읽기만 |

## 14. 승인된 Task 지도와 달라진 점

Task의 수(71개)·ID·범주는 지도와 같다. 상세화하면서 아래 의존 관계를 더 정확히 적었다. 새 기능은 없다.

| Task | 변경 | 이유 |
|---|---|---|
| CMD-02 | Depends on에 SEC-T01 추가 | 올린 고객을 기록하려면 로그인한 사용자 정보가 필요 |
| CMD-05 | Depends on에 CMD-04 추가 | 판정 완료 때 '사진만으로 판단 불가' 자동 표시 함수를 호출 |
| CMD-11 | Depends on에 CMD-08, SEC-T02 추가 | '고객 확인 완료'에서 진행 안 함이면 확인 무효 처리, 본인·운영자 권한 확인 |
| Q-02 | Depends on에 API-C05 추가 | 고객 응답에 판정·보존·가격 하위 구조가 들어감 |
| SEC-T03 | Depends on에 CMD-02 추가 | 사진 저장 경로 규칙을 받아 접근 정책을 정함 |
| JOB-02 | Depends on에 CMD-11 추가 | 종료 시각도 보존 기간 시작점 |
| UI-08 | UI-06과 "병렬 불가" → "UI-06 뒤 실행" | 공통 요약 컴포넌트를 UI-06이 먼저 만듦 |
| OBS-T01 | Depends on에 OPS-T01 추가 | 보존조건 이행률은 OPS-03 스프레드시트를 씀 |
| TEST-08 | KPI 기록 TC(TC-OBS-001~009) 포함 | 지도에서 어느 TEST에도 배정되지 않았던 TC를 비기능 점검에 넣음 |
| TEST-06 | Depends on에 OPS-T02 추가 | 시드 데이터 검수 TC(TC-ADMIN-002·006)가 실제 시드를 점검 |
| 전체 | Depends on·Blocks를 직접 관계로 정리하고 Wave를 다시 계산 | 상세화 초안에서 손으로 쓴 Depends on·Blocks가 100곳에서 서로 맞지 않았다. 의존 그래프 하나로 합쳐 다른 Task를 거쳐 따라오는 관계를 빼고, Blocks와 Wave(W1~W12)를 자동 계산했다. 백엔드 → UI 관계는 원칙 8에 따라 TEST Task로 옮겼다 |

## 15. 열린 사항

| 항목 | 영향 Task | 처리 |
|---|---|---|
| OQ-21 기술 스택 | DATA 전체, 인프라 Task, 모든 예상 수정 영역 | 설계 단계에서 결정 뒤 이 문서의 모듈 이름을 실제 경로로 바꾼 v2 작성 |
| 법률 검토 (R6, LQ-01~19) | OPS-T03, SEC-T03, JOB-02, JOB-03 | 문구·공개 시점·보관 기간을 설정값과 문구 파일로 분리해 두고 회신 뒤 교체 |
| 설계 결정 필요 (SRS가 설계로 넘긴 것) | SEC-T01(인증 방식), DATA-01(제품 책임자 역할 표현), DATA-03(D-60 판단 방식), SEC-T04(로그 기록 실패 시 처리), E-15(초대 유효기간) | 각 Task에서 결정하고 Task에 기록 |

## 16. v1.1 변경 기록

| 위치 | 변경 | 근거 |
|---|---|---|
| 문서 정보 | 기준 SRS v1.4 → v1.5, 상위 PRD v3.2 → v3.3 | 불일치 정리 (2026-10-24) |
| SEC-T04 | 감사 로그 기록 대상에서 의뢰 종료·메뉴 공개·비공개·사례 관련 행위·초대를 빼고 '기록하지 않음' 목록을 둠 | SRS v1.5 REQ-NFR-SEC-004 (v0.12 축소), PRD §6-7 L300 |
| DATA-06 | 로그 대상 종류를 의뢰·계정으로 | 같음 |
| CMD-03, CMD-12 | Depends on에서 SEC-T04 제거 (기록 대상 행위가 없음) | 같음 |
| CMD-14, CMD-15 | Depends on에 SEC-T04 추가 (계정 권한 변경 기록) | 같음 |
| TEST-05 | TC-SEC-004-01 시나리오를 SRS v1.5 문구로 | SRS v1.5 9-4 |
| Wave | Depends on 변경에 따라 다시 계산 (Wave 배치 결과는 v1과 같음) | 0-3 |

## 17. v1.2 변경 기록

| 위치 | 변경 | 근거 |
|---|---|---|
| 문서 정보 | 기준 SRS v1.5 → v1.6, 상위 PRD v3.3 → v3.4 | D-63 (2026-10-24) |
| API-C01, API-C06 | 공개 조회의 근거에 D-63 추가 | SRS v1.6 0-6 |
| Q-01, Q-04 | SRS References에 AUTH-001·D-63, AC에 TC-AUTH-001-04 추가 | 같음 |
| SEC-T01 | 공개 조회는 로그인 없이 통과, AC4 추가 | 같음 |
| UI-01 | 공개 메뉴·사례 화면은 로그인 없이 열림 | 같음 |
| TEST-05 | TC-AUTH-001-04 추가 (MVP TC 169 → 170) | SRS v1.6 9-3 |

## 18. v1.3 변경 기록

| 위치 | 변경 | 근거 |
|---|---|---|
| 문서 정보 | 기준 SRS v1.6 → v1.7, 상위 PRD v3.4 → v3.6 | D-64·D-65 (2026-10-24) |
| TEST-09 | 출시 기준 R1 Must 45개 → 48개, R3 Should 10개 → 7개 | D-65 (INTAKE-009·PRICE-007·ADMIN-005 Must) |
| TEST Task 표 | SRS 9-3의 세 요구사항 TC 우선순위가 Must로 바뀐 것을 자동 반영 (TC 수 변화 없음) | SRS v1.7 9-3 |
