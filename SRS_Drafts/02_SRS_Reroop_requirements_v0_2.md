# RE:LOOP 소프트웨어 요구사항 명세서 (SRS) — 요구사항편 v0.2

> 범위편 `01_SRS_Reroop_scope_v0_1.md`(v0.1)에 이어, PRD의 Story와 AC를 SRS 요구사항으로 옮긴 문서다.
> 범위(In/Out of Scope), 이해관계자, 시스템 경계는 v0.1을 따르며 이 문서에서 바꾸지 않는다.

---

## 0. 문서 정보

| 항목 | 내용 |
|---|---|
| 문서명 | RE:LOOP SRS — 요구사항편 |
| 파일 | `SRS_Drafts/02_SRS_Reroop_requirements_v0_2.md` |
| 버전 | v0.2 (초안) |
| 작성일 | 2026-10-17 |
| 입력 문서 | `reroop_prd.md`, `SRS_Drafts/00_PRD_분석.md`, `SRS_Drafts/01_SRS_Reroop_scope_v0_1.md` |
| 작성자·팀 | `[결정 필요]` (PRD L6 비어 있음) |

### 0-1. 작성 지시를 RE:LOOP에 맞춘 내용

받은 작성 지시에는 여행 서비스용 표현(파일명 `Travel`, ID 접두어 `DEST/FLIGHT/HOTEL/MATE/SAFETY/ABOUT`)이 들어 있었다. RE:LOOP PRD에는 여행 관련 기능이 없으므로 아래처럼 바꿔 적용했다.

| 원래 지시 | RE:LOOP 적용 | 이유 |
|---|---|---|
| 파일명 `..._Travel_...` | `02_SRS_Reroop_requirements_v0_2.md` | 실제 범위편 파일명(`01_SRS_Reroop_scope_v0_1.md`)과 맞춤 |
| Story 1~6 | PRD 기능 6개(FR-01~06) 기준. Must 4개는 §6-3 스토리 M1~M4, Should 2개는 PRD에 스토리가 없어 §5 기능목록 설명을 출처로 씀. 단계 5 Story S5-1~3도 함께 추적 | PRD에는 번호가 붙은 Story 6개가 없음 |
| `REQ-FUNC-DEST/FLIGHT/HOTEL/MATE/SAFETY/ABOUT` | `REQ-FUNC-INTAKE/JUDGE/PRICE/PRESERVE/CASE/STATUS` | PRD 기능 단위로 도메인을 나눔 |
| `REQ-FUNC-ADMIN` | 그대로 사용 (플랫폼 운영자 관련) | — |
| `REQ-NFR-PERF/AVAIL/SEC/PRIV/ACC/OBS/CONTENT` | 그대로 사용 | RE:LOOP에도 해당 범주가 있음 |
| PRD Risk ID | PRD에 Risk ID가 없어 §6-10 리스크에 `RISK-01~04` 라벨을 붙임 (아래 0-3) | — |
| 항공·호텔 입력값 원칙 (v0.1 1-2절) | 적용 대상 없음. OQ-23 유지 | — |

### 0-2. 요구사항 ID 체계

| 접두어 | 도메인 | 대응 PRD 기능 |
|---|---|---|
| `REQ-FUNC-INTAKE-xxx` | 의류정보 등록과 의뢰 생성 | FR-01 단계형 의류정보 등록 (Must) |
| `REQ-FUNC-JUDGE-xxx` | 제작판정 | FR-02 표준 제작판정 양식 (Must) |
| `REQ-FUNC-PRICE-xxx` | 메뉴 가격·추가비용 | FR-03 메뉴별 기본가격·추가비용 조건 공개 (Must) |
| `REQ-FUNC-PRESERVE-xxx` | 보존 요소 판정·합의와 제작 시작 통제 | FR-04 제작 전 보존 가능 여부 합의 (Must) |
| `REQ-FUNC-CASE-xxx` | Before–After 사례 카드 | FR-05 (Should) |
| `REQ-FUNC-STATUS-xxx` | 의뢰 상태 안내 | FR-06 (Should) |
| `REQ-FUNC-ADMIN-xxx` | 플랫폼 운영자 | FR-05·06 수동 운영, §6-7, §6-8 |
| `REQ-NFR-PERF/AVAIL/SEC/PRIV/ACC/OBS/CONTENT-xxx` | 비기능 | §6-7, §6-10, §6-11, FR-05 상세 |

### 0-3. 출처 라벨

v0.1의 규칙을 따른다. 이 문서에서 새로 쓰는 라벨은 다음과 같다. **모두 분석용 라벨이며 PRD 원문에는 없다.**

| 라벨 | 대상 | PRD 위치 |
|---|---|---|
| `RISK-01` | 고객이 조건을 확인해도 제작 비용을 지불하지 않을 수 있음 | §6-10 L297–298 |
| `RISK-02` | 크리에이터가 사진만으로 판정·가격 범위를 안정적으로 판단하지 못할 수 있음 | §6-10 L300–301 |
| `RISK-03` | 표준 메뉴·판정 방식이 크리에이터 제작방식과 맞지 않을 수 있음 | §6-10 L303–304 |
| `RISK-04` | 문서 전체가 같은 미검증 가설에 기대어 실제 검증처럼 보일 위험 | 단계7 L355 |
| `OUT-n` | PRD §6-2 Desired Outcome 표의 n번째 행 | §6-2 L160–167 |

### 0-4. 작성 규칙 적용

| 규칙 | 적용 방법 |
|---|---|
| 요구사항 1개 = 책임 1개 | 저장, 검증, 상태 전환, 표시, 차단을 별도 요구사항으로 나눔 |
| PRD에 없는 기능 추가 금지 | 모든 요구사항의 Source에 PRD 위치를 적음. 근거가 없는 라이프사이클 동작(수정, 취소, 마감 등)은 요구사항으로 만들지 않고 OQ로 보냄 (5장) |
| 모호한 표현 금지 | AC는 Given-When-Then으로 관찰 가능한 결과만 씀 |
| PRD에 없는 수치 금지 | 수치는 PRD 수치만 씀. 없는 값은 `[결정 필요]` |
| 정상·실패 흐름 포함 | 각 요구사항 AC에 정상과 실패 시나리오를 함께 둠 (실패가 PRD에 정의되지 않은 경우 `[결정 필요]`) |
| 라이프사이클 검토 | 4장 표에서 엔터티별 생성·조회·수정·취소·마감·보존을 검토 |
| 출처 연결 | Source에 FR, Story(M/S5), AC(M*-N*/F*), RISK, OUT 라벨을 적음 |
| 미결정 정책 | 5장 Open Questions에 남김 |

### 0-5. Verification Method 정의

| 방법 | 의미 |
|---|---|
| Test | 입력을 주고 결과를 확인하는 기능·자동화 테스트 |
| Demonstration | 실제 화면이나 운영 흐름을 시연해 확인 |
| Inspection | 화면, 데이터, 설정, 문서를 직접 검사 |
| Analysis | 로그나 측정 데이터를 모아 수치로 판단 |

---

## 1. Story 추적 요약

| Story | 내용 | 대응 요구사항 | 출처 |
|---|---|---|---|
| M1 (Story 1) | 내 옷 정보와 남기고 싶은 요소를 한 번 제출하고 싶다 | INTAKE-001~006 | §6-3 L175 |
| M2 (Story 2) | 제작 가능 여부와 조건을 동일한 기준으로 확인하고 싶다 | JUDGE-001~007 | §6-3 L181 |
| M3 (Story 3) | 의뢰 전에 기본가격과 추가비용 조건을 확인하고 싶다 | PRICE-001~004 | §6-3 L187 |
| M4 (Story 4) | 발송·재단 전에 보존 가능 여부를 확인하고 싶다 | PRESERVE-001~006 | §6-3 L193 |
| FR-05 (Story 5) | PRD에 스토리 없음. 기능 설명: 원본과 완성품, 적용조건을 같은 형식으로 확인 | CASE-001~002, ADMIN-002, CONTENT-001~002 | §5 기능목록 L142, FR-05 |
| FR-06 (Story 6) | PRD에 스토리 없음. 기능 설명: 접수·전달·검토 중 상태 확인 | STATUS-001, ADMIN-003 | §5 기능목록 L143, FR-06 |
| S5-1 | 한 번 제출하고 제작 가능 여부·예상가격·조건 확인 | INTAKE-001, JUDGE-007 | L129 |
| S5-2 | 발송·재단 전에 제작 가능 여부와 보존 가능 요소 확인 | PRESERVE-001~006 | L130 |
| S5-3 | 취향과 경험이 반영된 결과물 (사회적 Job) | **대응 요구사항 없음** — PRD에 기능이 없어 만들지 않음. OQ-33 | L131 |

---

## 2. 기능 요구사항

### 2-1. INTAKE — 의류정보 등록 (FR-01, Must)

#### REQ-FUNC-INTAKE-001 의뢰 제출

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 의류 사진, 소재, 손상 상태, 보존 요청 부위, 희망 결과물을 하나의 양식으로 제출할 수 있게 해야 한다. |
| Priority | Must |
| Source | FR-01 (L205), M1, M1-N1 (L176), S5-1 (L129), OUT-3 |
| Input | 의류 사진, 소재, 손상 상태, 보존 요청 부위, 희망 결과물. 각 항목의 형식·사진 장수는 `[결정 필요]` (OQ-07) |
| Preconditions | 고객이 제작 의뢰를 시작한 상태 (M1-N1 Given). 의뢰 대상 크리에이터·메뉴를 정하는 방식은 `[결정 필요]` (OQ-01) |
| Processing Rules | 1) 입력값을 INTAKE-002 검증에 넘긴다. 2) 검증을 통과하면 의뢰 1건을 만든다. 3) 입력 항목 전체를 그 의뢰 건에 묶어 저장한다. |
| Output | 생성된 의뢰 1건과 제출 성공 응답 |
| Exceptions | 검증 실패 → INTAKE-002. 사진 업로드 실패 → INTAKE-004. 저장 실패 → 실패 응답 (REQ-NFR-PERF-002, REQ-NFR-AVAIL-001) |
| Acceptance Criteria | AC1 (정상): Given 고객이 의뢰를 시작했고 When 필수항목을 모두 입력해 제출하면 Then 의뢰 1건이 저장되고 다섯 항목이 그 의뢰 건에 모두 들어 있다. <br>AC2 (실패): Given 저장 중 오류가 났고 When 제출을 마치면 Then 고객에게 실패 응답이 표시되고 의뢰가 생성되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-INTAKE-002 필수항목 검증

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 필수항목이 하나라도 비어 있으면 의뢰 제출을 완료하지 않고 빠진 항목을 표시해야 한다. |
| Priority | Must |
| Source | FR-01 상세 (L213–214), M1-F1 (L178), §6-3 실패1 |
| Input | INTAKE-001의 입력값 |
| Preconditions | 고객이 제출을 시도함 |
| Processing Rules | 1) 필수로 지정된 항목마다 값이 있는지 확인한다. 2) 빠진 항목이 있으면 의뢰를 만들지 않는다. 3) 빠진 항목 전부를 고객에게 표시한다. 필수/선택 구분은 `[결정 필요]` (OQ-07) |
| Output | 통과 시 INTAKE-001로 진행, 실패 시 빠진 항목 목록 표시 |
| Exceptions | 필수 항목 목록이 정해지지 않으면 이 요구사항을 검증할 수 없음 → OQ-07 |
| Acceptance Criteria | AC1 (실패): Given 고객이 필수항목 일부를 비웠고 When 제출하면 Then 의뢰가 생성되지 않고 빈 항목이 모두 표시된다. <br>AC2 (정상): Given 필수항목이 모두 채워졌고 When 제출하면 Then 누락 표시 없이 INTAKE-001로 진행된다. |
| Verification Method | Test |

#### REQ-FUNC-INTAKE-003 제작판정 대기 상태 전환

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 의뢰가 정상 저장되면 그 의뢰의 상태를 '제작판정 대기'로 설정해야 한다. |
| Priority | Must |
| Source | M1-N1 (L176) |
| Input | INTAKE-001에서 생성된 의뢰 |
| Preconditions | 의뢰 저장 성공 |
| Processing Rules | 저장 직후 상태를 '제작판정 대기'로 기록한다. 전체 상태 목록과 전이 규칙은 `[결정 필요]` (OQ-04, OQ-05, OQ-26) |
| Output | 상태가 '제작판정 대기'인 의뢰 |
| Exceptions | 저장이 실패하면 상태를 기록하지 않음 |
| Acceptance Criteria | AC1 (정상): Given 의뢰가 정상 저장됐고 When 상태를 조회하면 Then '제작판정 대기'로 표시된다. <br>AC2 (실패): Given 저장이 실패했고 When 의뢰를 조회하면 Then 해당 의뢰가 존재하지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-INTAKE-004 업로드 실패 시 입력 유지

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 사진 업로드가 실패해도 고객이 이미 입력한 정보를 유지해 처음부터 다시 작성하지 않게 해야 한다. |
| Priority | Must |
| Source | FR-01 상세 (L214), §6-7 안정성 (L264) |
| Input | 업로드 실패 시점까지 입력된 값 |
| Preconditions | 고객이 양식을 작성 중이고 사진 업로드가 실패함 |
| Processing Rules | 1) 업로드 실패를 고객에게 알린다. 2) 유지 대상 항목의 입력값을 화면에 남긴다. PRD는 "가능한 범위에서"라고만 적었으므로 유지 대상 항목과 유지 기간은 `[결정 필요]` (OQ-07, OQ-24) |
| Output | 업로드 실패 안내와 유지된 입력값 |
| Exceptions | 브라우저 종료 등으로 세션이 끊긴 경우의 처리는 `[결정 필요]` |
| Acceptance Criteria | AC1 (실패 흐름): Given 고객이 텍스트 항목을 입력했고 When 사진 업로드가 실패하면 Then 실패 안내가 표시되고, 유지 대상으로 정한 항목의 값이 그대로 남아 있다. <br>AC2 (정상): Given 업로드가 실패했고 When 고객이 사진만 다시 올려 제출하면 Then 다른 항목을 다시 입력하지 않고 제출이 완료된다. |
| Verification Method | Test |

#### REQ-FUNC-INTAKE-005 크리에이터 의뢰 열람

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 의뢰를 열면 고객이 제출한 사진, 소재, 손상 상태, 보존 요청, 희망 결과물을 그 의뢰 건 안에서 모두 보여줘야 한다. |
| Priority | Must |
| Source | M1-N2 (L177), §6-7 보안 (L265) |
| Input | 의뢰 식별자, 열람 요청자 |
| Preconditions | 의뢰가 정상 제출됨. 요청자가 그 의뢰의 해당 크리에이터임. "해당 크리에이터"를 정하는 방식은 `[결정 필요]` (OQ-01) |
| Processing Rules | 1) 요청자가 열람 권한을 가졌는지 REQ-NFR-PRIV-001로 확인한다. 2) 권한이 있으면 의뢰 건의 제출 항목 전부를 한 화면 단위로 보여준다. |
| Output | 의뢰 상세 (제출 항목 전체) |
| Exceptions | 권한 없는 크리에이터 → 열람 거부 (REQ-NFR-PRIV-001) |
| Acceptance Criteria | AC1 (정상): Given 고객이 의류정보를 정상 제출했고 When 해당 크리에이터가 의뢰를 열면 Then 다섯 항목을 그 의뢰 건에서 모두 볼 수 있다. <br>AC2 (실패): Given 다른 크리에이터가 When 같은 의뢰를 열려고 하면 Then 열람이 거부된다. |
| Verification Method | Test |

#### REQ-FUNC-INTAKE-006 고객 본인 의뢰 조회

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 자신이 제출한 의뢰와 그 판정·보존 조건을 확인할 수 있게 해야 한다. |
| Priority | Must |
| Source | §6-5 4단계 (L244), S5-1 (L129), M4-N2 (고객 확인 전제) |
| Input | 고객 식별 정보, 의뢰 식별자 |
| Preconditions | 고객이 의뢰를 제출함. 고객을 식별하는 방식(계정 여부)은 `[결정 필요]` (OQ-14) |
| Processing Rules | 고객 본인의 의뢰만 조회되게 한다. 조회 화면에 무엇을 보여줄지는 JUDGE-007, PRICE-003, PRESERVE-004가 정한다. 시스템 화면 대신 수동 전달로 충족할지는 `[결정 필요]` (OQ-32) |
| Output | 고객 본인의 의뢰 정보 |
| Exceptions | 다른 고객의 의뢰 조회 시도 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 고객이 의뢰를 제출했고 When 본인 의뢰를 조회하면 Then 제출 내용이 표시된다. <br>AC2 (실패): Given 고객 A의 의뢰가 있고 When 고객 B가 그 의뢰를 조회하면 Then 거부된다. |
| Verification Method | Test |

---

### 2-2. JUDGE — 표준 제작판정 (FR-02, Must)

#### REQ-FUNC-JUDGE-001 판정값 단일 선택

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 크리에이터가 의뢰마다 판정값을 '제작 가능', '조건부 가능', '불가' 중 정확히 하나로 선택하게 해야 한다. |
| Priority | Must |
| Source | FR-02 (L206), FR-02 상세 (L217), M2 |
| Input | 의뢰 식별자, 판정값 |
| Preconditions | 의뢰가 '제작판정 대기' 상태이고, 요청자가 해당 크리에이터임 |
| Processing Rules | 1) 판정값은 세 값 중 하나만 허용한다. 2) 값이 없으면 판정을 완료하지 않는다 (JUDGE-005). '추가정보 요청'을 네 번째 값으로 둘지는 `[결정 필요]` (OQ-05) |
| Output | 판정값이 선택된 판정 초안 |
| Exceptions | 세 값 외의 값 → 거부. 판정값 미선택 → 완료 불가 |
| Acceptance Criteria | AC1 (정상): Given 크리에이터가 의뢰를 검토했고 When 세 값 중 하나를 고르면 Then 그 값이 판정에 기록된다. <br>AC2 (실패): Given 판정값을 고르지 않았고 When 완료를 누르면 Then 판정이 완료되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-JUDGE-002 '제작 가능' 판정 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '제작 가능' 판정을 예상가격 범위와 적용조건과 함께 저장해야 한다. |
| Priority | Must |
| Source | M2-N1 (L182), FR-02 상세 (L217), OUT-3 |
| Input | 판정값 '제작 가능', 예상가격 범위(하한·상한 형식 여부는 `[결정 필요]`), 적용조건 |
| Preconditions | JUDGE-001에서 '제작 가능'을 고름 |
| Processing Rules | 예상가격 범위와 적용조건이 모두 있을 때만 저장한다. 비어 있으면 JUDGE-005로 완료를 막는다. |
| Output | 저장된 '제작 가능' 판정 (판정값, 예상가격 범위, 적용조건) |
| Exceptions | 가격 범위 또는 조건 누락 → JUDGE-005 |
| Acceptance Criteria | AC1 (정상): Given 크리에이터가 '제작 가능'을 골랐고 When 예상가격 범위와 적용조건을 넣고 완료하면 Then 세 값이 함께 저장된다. <br>AC2 (실패): Given '제작 가능'을 골랐고 When 예상가격 범위 없이 완료하면 Then 판정이 완료되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-JUDGE-003 '조건부 가능' 판정 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '조건부 가능' 판정을 조건부 사유, 추가조건, 예상가격 범위와 함께 저장해야 한다. |
| Priority | Must |
| Source | M2-N2 (L183), FR-02 상세 (L217) |
| Input | 판정값 '조건부 가능', 조건부 사유, 추가조건, 예상가격 범위 |
| Preconditions | JUDGE-001에서 '조건부 가능'을 고름 |
| Processing Rules | 사유, 추가조건, 예상가격 범위가 모두 있을 때만 저장한다. |
| Output | 저장된 '조건부 가능' 판정 |
| Exceptions | 어느 하나라도 비면 JUDGE-005 |
| Acceptance Criteria | AC1 (정상): Given '조건부 가능'을 골랐고 When 사유·추가조건·가격 범위를 넣고 완료하면 Then 판정이 저장된다. <br>AC2 (실패): Given '조건부 가능'을 골랐고 When 사유나 추가조건 없이 완료하면 Then 판정이 완료되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-JUDGE-004 '불가' 판정 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '불가' 판정을 예상가격 범위 없이 저장할 수 있어야 한다. |
| Priority | Must |
| Source | FR-02 상세 (L217: 가격·조건 필수는 가능·조건부에만 해당), FR-02 (L206) |
| Input | 판정값 '불가', 불가 사유(필수 여부 `[결정 필요]`, OQ-05) |
| Preconditions | JUDGE-001에서 '불가'를 고름 |
| Processing Rules | 예상가격 범위를 요구하지 않는다. 불가 사유를 필수로 받을지는 OQ-05 결정에 따른다. |
| Output | 저장된 '불가' 판정 |
| Exceptions | OQ-05에서 사유를 필수로 정하면, 사유 누락 시 완료 불가 |
| Acceptance Criteria | AC1 (정상): Given '불가'를 골랐고 When 예상가격 범위 없이 완료하면 Then 판정이 저장된다. <br>AC2 (실패): `[결정 필요]` — 불가 사유 필수 여부가 정해지면 추가 (OQ-05) |
| Verification Method | Test |

#### REQ-FUNC-JUDGE-005 판정 완료 검증

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 판정값에 따라 필요한 항목이 하나라도 비어 있으면 최종 판정 완료를 막아야 한다. |
| Priority | Must |
| Source | M2-F1 (L184), M2-N2 (L183), FR-02 상세 (L217) |
| Input | 판정 초안 |
| Preconditions | 크리에이터가 완료를 시도함 |
| Processing Rules | 판정값별 필수 항목: '제작 가능' → 예상가격 범위, 적용조건 / '조건부 가능' → 사유, 추가조건, 예상가격 범위 / '불가' → OQ-05 결정에 따름. 하나라도 비면 완료하지 않고 빈 항목을 표시한다. |
| Output | 완료된 판정 또는 빈 항목 표시 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 크리에이터가 제작 가능 여부만 골랐고 When 예상가격 범위나 필수 판정조건 없이 완료를 시도하면 Then 최종 판정이 완료되지 않는다. <br>AC2 (정상): Given 판정값별 필수 항목이 모두 채워졌고 When 완료하면 Then 판정이 완료 상태로 저장된다. |
| Verification Method | Test |

#### REQ-FUNC-JUDGE-006 추가정보 요청 처리

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 크리에이터가 사진만으로 판단할 수 없을 때 의뢰를 '조건부 가능' 또는 추가정보 요청으로 처리할 수 있게 해야 한다. |
| Priority | Must |
| Source | FR-02 상세 (L218), RISK-02 (L300–301), OUT-3 |
| Input | 의뢰 식별자, 요청할 추가정보 내용 |
| Preconditions | 의뢰가 '제작판정 대기' 상태 |
| Processing Rules | 1) 크리에이터는 '조건부 가능'(JUDGE-003)을 고르거나 추가정보 요청을 남길 수 있다. 2) 추가정보 요청이 판정값인지 의뢰 상태인지는 `[결정 필요]` (OQ-05). 3) 고객이 추가정보를 어디로 보내는지(시스템 재제출 또는 기존 메신저·폼)는 `[결정 필요]` (OQ-35, OUT-10 참고) 4) 추가정보 요청 횟수를 REQ-NFR-OBS-003에 기록한다. |
| Output | 추가정보 요청이 기록된 의뢰 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 크리에이터가 사진만으로 판정할 수 없고 When 추가정보를 요청하면 Then 요청 내용이 의뢰에 기록되고 요청 횟수가 1 늘어난다. <br>AC2 (실패): `[결정 필요]` — 요청 후 고객이 응답하지 않을 때 처리 (OQ-26) |
| Verification Method | Test |

#### REQ-FUNC-JUDGE-007 판정 결과 고객 제공

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 완료된 판정의 판정값, 예상가격 범위, 조건을 고객이 확인할 수 있게 해야 한다. |
| Priority | Must |
| Source | M2 스토리 (L181), S5-1 (L129), §6-5 3·4단계 (L243–244), L139 ("동일한 형식으로 전달") |
| Input | 완료된 판정 |
| Preconditions | JUDGE-005를 통과해 판정이 완료됨 |
| Processing Rules | 1) 판정값, 예상가격 범위(해당 시), 적용조건 또는 조건부 사유·추가조건을 같은 형식으로 고객에게 보여준다. 2) 전달 수단(시스템 화면 / 운영자 수동 전달)은 `[결정 필요]` (OQ-32) |
| Output | 고객이 확인할 수 있는 판정 결과 |
| Exceptions | 판정이 완료되지 않았으면 고객에게 보이지 않음 |
| Acceptance Criteria | AC1 (정상): Given 판정이 완료됐고 When 고객이 의뢰를 확인하면 Then 판정값과 해당 가격 범위·조건이 표시된다. <br>AC2 (실패): Given 판정이 아직 완료되지 않았고 When 고객이 의뢰를 확인하면 Then 판정 결과가 표시되지 않는다. |
| Verification Method | Test, Demonstration |

---

### 2-3. PRICE — 메뉴 가격·추가비용 (FR-03, Must)

#### REQ-FUNC-PRICE-001 메뉴 가격 정보 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 공개된 리디자인 메뉴 상세를 열면 기본가격 또는 가격 범위와 추가비용 발생조건을 보여줘야 한다. |
| Priority | Must |
| Source | FR-03 (L207), M3-N1 (L188), L140 (자동견적 아님), OUT-4 |
| Input | 메뉴 식별자 |
| Preconditions | 메뉴가 공개 상태임 (PRICE-002 통과) |
| Processing Rules | 크리에이터가 정의한 값만 표시한다. 자동 견적을 계산하지 않는다 (CON-01). |
| Output | 기본가격 또는 가격 범위, 추가비용 발생조건 |
| Exceptions | 비공개 메뉴 → 고객에게 보이지 않음 |
| Acceptance Criteria | AC1 (정상): Given 고객이 공개 메뉴 상세를 보고 있고 When 메뉴를 열면 Then 기본가격(또는 가격 범위)과 추가비용 발생조건이 모두 표시된다. <br>AC2 (실패): Given 메뉴가 공개 상태가 아니고 When 고객이 접근하면 Then 메뉴가 표시되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-PRICE-002 가격 미등록 메뉴 공개 차단

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 기본가격 또는 가격 범위, 그리고 추가비용 발생조건이 등록되지 않은 메뉴를 공개 상태로 바꾸지 못하게 해야 한다. |
| Priority | Must |
| Source | M3-F1 (L190), FR-03 상세 (L221–222) |
| Input | 메뉴 식별자, 공개 요청 |
| Preconditions | 메뉴가 비공개 상태. 메뉴 등록·공개를 누가 하는지는 `[결정 필요]` (OQ-14) |
| Processing Rules | 1) 기본가격 또는 가격 범위 중 하나가 있는지 확인한다. 2) 추가비용 발생조건이 있는지 확인한다 (FR-03 상세 L221). 3) 둘 중 하나라도 없으면 공개를 거부하고 빠진 항목을 표시한다. |
| Output | 공개된 메뉴 또는 거부 사유 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 기본가격과 가격 범위가 모두 없고 When 메뉴 공개를 시도하면 Then 공개 상태로 바뀌지 않는다. <br>AC2 (실패): Given 추가비용 발생조건이 없고 When 공개를 시도하면 Then 공개되지 않는다. <br>AC3 (정상): Given 가격과 추가비용 발생조건이 모두 있고 When 공개하면 Then 공개 상태가 된다. |
| Verification Method | Test |

> AC2는 M3-F1이 아니라 FR-03 상세 L221("기본가격 또는 가격 범위와 추가비용 발생조건이 등록되어 있어야 한다")에서 왔다. 추가비용 조건이 "없음"인 메뉴를 어떻게 표시할지는 OQ-28에 포함.

#### REQ-FUNC-PRICE-003 예상가격 변경 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 크리에이터 검토 후 예상가격이 최초 표시가격에서 바뀌면 변경금액과 변경사유를 함께 고객에게 보여줘야 한다. |
| Priority | Must |
| Source | M3-N2 (L189), FR-03 상세 (L222), OUT-4 |
| Input | 최초 표시가격, 변경된 예상가격, 변경사유 |
| Preconditions | 판정이 완료되어 예상가격이 있음. "최초 표시가격"이 메뉴 가격인지 판정 가격인지는 `[결정 필요]` (OQ-11) |
| Processing Rules | 1) 변경된 예상가격을 저장할 때 변경사유가 없으면 저장하지 않는다 (M3-N2 "함께 표시"를 충족하기 위한 해석). 2) 변경금액 = 변경된 예상가격 − 최초 표시가격. 가격이 범위일 때의 계산은 `[결정 필요]` (OQ-11) 3) 고객 화면에 변경금액과 사유를 함께 표시한다. |
| Output | 변경금액과 변경사유가 함께 표시된 예상가격 |
| Exceptions | 사유 없이 변경 시도 → 저장 거부. 변경 후 고객이 다시 동의해야 하는지는 `[결정 필요]` (OQ-03) |
| Acceptance Criteria | AC1 (정상): Given 크리에이터 검토 후 추가비용이 생겼고 When 예상가격이 최초 표시가격에서 바뀌면 Then 변경금액과 변경사유가 함께 표시된다. <br>AC2 (실패): Given 가격을 바꾸려 하고 When 변경사유 없이 저장하면 Then 변경이 저장되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-PRICE-004 최초 가격 보존

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 예상가격이 바뀌어도 최초 표시가격을 덮어쓰지 않고 보존해야 한다. |
| Priority | Must |
| Source | M3-N2 (L189: 변경금액 표시에 최초 가격 필요), §6-6 보조 KPI 2 (L256), OUT-4 |
| Input | 가격 변경 요청 |
| Preconditions | PRICE-003 |
| Processing Rules | 최초 표시가격과 각 변경 값, 변경사유를 모두 남긴다. 보존 기간은 `[결정 필요]` (OQ-15) |
| Output | 최초 가격과 변경 기록 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 예상가격이 한 번 이상 바뀌었고 When 가격 기록을 조회하면 Then 최초 표시가격이 바뀌지 않은 채 남아 있다. <br>AC2 (실패 방지): Given 가격이 바뀌었고 When 최초 가격 값을 덮어쓰려 하면 Then 기존 최초 가격은 유지된다. |
| Verification Method | Test, Inspection |

---

### 2-4. PRESERVE — 제작 전 보존 합의 (FR-04, Must)

#### REQ-FUNC-PRESERVE-001 보존 요소 지정

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 남기고 싶은 로고·프린트·포켓·패턴 등을 보존 요소로 지정하고, 각 요소를 필수 보존 요소로 표시할 수 있게 해야 한다. |
| Priority | Must |
| Source | FR-04 상세 (L225), M4-N1 (L194), S5-2 (L130), M4 스토리 (L193) |
| Input | 보존 요소, 필수 여부 |
| Preconditions | 고객이 의뢰를 작성 중 (INTAKE-001의 '보존 요청 부위'와 같은 입력인지는 `[결정 필요]` OQ-07) |
| Processing Rules | 1) 보존 요소를 의뢰에 묶어 저장한다. 2) 요소 목록이 정해진 선택지인지 자유 입력인지는 `[결정 필요]` (OQ-08) 3) 보존 요소가 0개인 의뢰를 허용할지는 `[결정 필요]` (OQ-06) |
| Output | 의뢰에 기록된 보존 요소 목록과 필수 여부 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 고객이 의뢰를 작성 중이고 When 로고·프린트·포켓·패턴 중 하나 이상을 필수 보존 요소로 지정해 제출하면 Then 각 요소와 필수 여부가 의뢰에 기록된다. <br>AC2 (실패): `[결정 필요]` — 보존 요소 0개 허용 여부 (OQ-06) |
| Verification Method | Test |

#### REQ-FUNC-PRESERVE-002 요소별 보존 판정

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 크리에이터가 고객이 지정한 보존 요소마다 '보존 가능', '조건부 가능', '불가' 중 정확히 하나를 고르게 해야 한다. |
| Priority | Must |
| Source | FR-04 (L208), FR-04 상세 (L225) |
| Input | 보존 요소 식별자, 판정값 |
| Preconditions | 의뢰에 보존 요소가 있고, 요청자가 해당 크리에이터임 |
| Processing Rules | 1) 요소마다 세 값 중 하나만 허용한다. 2) 전체 제작판정(JUDGE)과 요소별 보존 판정이 어긋날 때의 처리는 `[결정 필요]` (OQ-06) |
| Output | 요소별 보존 판정 |
| Exceptions | 판정되지 않은 필수 보존 요소가 있으면 PRESERVE-006이 제작 시작을 막음 |
| Acceptance Criteria | AC1 (정상): Given 필수 보존 요소가 지정됐고 When 크리에이터가 요소마다 판정값을 고르면 Then 요소별 판정이 기록된다. <br>AC2 (실패): Given 필수 보존 요소 하나가 판정되지 않았고 When 제작 시작을 시도하면 Then 시작되지 않는다 (PRESERVE-006). |
| Verification Method | Test |

#### REQ-FUNC-PRESERVE-003 '보존 가능' 판정의 제작조건 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '보존 가능'으로 판정된 요소와 그 판정 결과를 제작조건에 기록해야 한다. |
| Priority | Must |
| Source | M4-N1 (L194), FR-04 상세 (L225) |
| Input | 보존 요소, 판정값 '보존 가능' |
| Preconditions | PRESERVE-002에서 '보존 가능'으로 판정 |
| Processing Rules | 해당 의뢰의 제작조건에 요소명과 판정값을 남긴다. |
| Output | 제작조건에 기록된 보존 요소 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 고객이 필수 보존 요소를 지정했고 When 크리에이터가 '보존 가능'으로 판정하면 Then 해당 요소와 판정 결과가 제작조건에 기록된다. <br>AC2 (실패): Given 판정 저장이 실패했고 When 제작조건을 조회하면 Then 해당 요소가 '보존 가능'으로 기록돼 있지 않다. |
| Verification Method | Test |

#### REQ-FUNC-PRESERVE-004 '조건부 가능' 판정의 변경 범위 기록과 고객 명시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 보존 요소가 '조건부 가능'으로 판정되면 변경 가능 범위 또는 조건을 반드시 기록하고 고객에게 보여줘야 한다. |
| Priority | Must |
| Source | M4-N2 (L195), FR-04 상세 (L226) |
| Input | 보존 요소, 판정값 '조건부 가능', 변경 가능 범위 또는 조건 |
| Preconditions | PRESERVE-002에서 '조건부 가능'으로 판정 |
| Processing Rules | 1) 변경 가능 범위 또는 조건이 비어 있으면 판정을 저장하지 않는다. 2) 저장된 범위·조건을 고객에게 보여준다 (전달 수단은 OQ-32). |
| Output | 기록된 조건부 판정과 고객 화면의 변경 범위·조건 |
| Exceptions | 범위·조건 누락 → 저장 거부 |
| Acceptance Criteria | AC1 (정상): Given 보존 요소를 원형 그대로 유지하기 어렵고 When 크리에이터가 '조건부 가능'으로 판정하며 변경 범위를 넣으면 Then 범위가 기록되고 고객에게 표시된다. <br>AC2 (실패): Given '조건부 가능'을 골랐고 When 변경 범위나 조건 없이 저장하면 Then 저장되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-PRESERVE-005 고객 보존 조건 확인 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 보존 판정 결과를 확인했다는 사실을 의뢰에 기록해야 한다. |
| Priority | Must |
| Source | M4-N2 (L195), M4-F1 (L196), FR-04 (L208 "고객 확인 후 제작을 시작") |
| Input | 의뢰 식별자, 고객 확인 행위 |
| Preconditions | 필수 보존 요소가 모두 판정됨 |
| Processing Rules | 1) 고객 확인 여부와 확인 시각을 의뢰에 기록한다. 2) 고객이 조건부 판정을 받아들이지 않을 때의 처리는 `[결정 필요]` (OQ-30) |
| Output | 고객 확인 완료가 기록된 의뢰 |
| Exceptions | 판정이 끝나지 않은 요소가 있으면 고객 확인을 받지 않음 |
| Acceptance Criteria | AC1 (정상): Given 필수 보존 요소가 모두 판정됐고 When 고객이 확인하면 Then 확인 완료가 의뢰에 기록된다. <br>AC2 (실패): Given 판정되지 않은 필수 보존 요소가 있고 When 고객이 확인하려 하면 Then 확인이 기록되지 않는다. |
| Verification Method | Test |

#### REQ-FUNC-PRESERVE-006 제작 시작 차단

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 필수 보존 요소의 크리에이터 판정 또는 고객 확인 중 하나라도 끝나지 않은 의뢰는 제작 시작 처리를 하지 못하게 해야 한다. |
| Priority | Must |
| Source | M4-F1 (L196), M4-N2 (L195), FR-04 상세 (L226), §6-1 L152 (비가역 위험) |
| Input | 의뢰 식별자, 제작 시작 요청 |
| Preconditions | 제작 시작 요청이 들어옴. 누가 시스템에서 제작 시작을 처리하는지는 `[결정 필요]` (OQ-04) |
| Processing Rules | 1) 필수 보존 요소 전부에 판정이 있는지 확인한다. 2) 고객 확인(PRESERVE-005)이 있는지 확인한다. 3) 둘 다 충족해야 제작 시작으로 처리한다. 4) '불가' 판정 요소가 있을 때 진행할 수 있는지는 `[결정 필요]` (OQ-06) |
| Output | 제작 시작으로 처리된 의뢰 또는 거부 |
| Exceptions | 조건 미충족 → 거부와 미충족 항목 표시 |
| Acceptance Criteria | AC1 (실패): Given 필수 보존 요소의 크리에이터 판정이 완료되지 않았고 When 제작 시작을 시도하면 Then 제작 시작 처리가 되지 않는다. <br>AC2 (실패): Given 판정은 끝났지만 고객 확인이 없고 When 제작 시작을 시도하면 Then 처리되지 않는다. <br>AC3 (정상): Given 판정과 고객 확인이 모두 끝났고 When 제작 시작을 하면 Then 제작 시작으로 처리된다. |
| Verification Method | Test |

> 제작 시작 이후의 일정·지연 관리는 Out of Scope다 (SC-OUT-01, OOS-1). 이 요구사항은 "시작 전 차단"만 다룬다.

---

### 2-5. CASE — Before–After 사례 카드 (FR-05, Should)

#### REQ-FUNC-CASE-001 사례 카드 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객에게 각 사례의 원본 의류와 완성품을 함께 보여주고, 의류 종류·소재·상태·보존 요소·가격 범위·제작기간·불가 조건을 같은 형식으로 표시해야 한다. |
| Priority | Should |
| Source | FR-05 (L209), FR-05 상세 (L229), §5 기능목록 (L142), §6-5 1단계 (L241), OUT-1 |
| Input | 사례 식별자 |
| Preconditions | 사례가 등록돼 있음 (ADMIN-002) |
| Processing Rules | 모든 사례를 같은 항목 순서와 형식으로 표시한다. 정보가 없는 항목은 CASE-002를 따른다. 사례 목록을 조건으로 거르는 기능은 이 요구사항에 포함하지 않는다 (SC-TBD-01, OQ-09). |
| Output | 원본·완성품 사진과 적용조건 항목 |
| Exceptions | 사례가 없으면 표시할 사례 없음 안내 (문구는 `[결정 필요]`) |
| Acceptance Criteria | AC1 (정상): Given 사례가 등록돼 있고 When 고객이 사례를 열면 Then 원본과 완성품이 함께 보이고 일곱 항목이 같은 형식으로 표시된다. <br>AC2 (실패): Given 두 사례의 항목 구성이 다르게 입력됐고 When 화면을 검사하면 Then 두 사례 모두 같은 항목 순서로 표시된다. |
| Verification Method | Test, Inspection |

#### REQ-FUNC-CASE-002 미확인 정보 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 사례의 어떤 항목이 확인되지 않았으면 그 항목을 '확인 필요' 또는 미제공으로 표시해야 한다. |
| Priority | Should |
| Source | FR-05 상세 (L230) |
| Input | 값이 없는 사례 항목 |
| Preconditions | CASE-001 |
| Processing Rules | 빈 항목을 다른 값으로 채우지 않고 '확인 필요' 또는 미제공 표시를 한다. 두 표시 중 어느 것을 언제 쓸지는 `[결정 필요]` |
| Output | '확인 필요' 또는 미제공 표시 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 사례의 제작기간이 확인되지 않았고 When 고객이 사례를 열면 Then 제작기간 칸에 '확인 필요' 또는 미제공이 표시된다. <br>AC2 (실패 방지): Given 항목 값이 없고 When 화면을 검사하면 Then 그 칸이 빈칸이나 추정값으로 표시되지 않는다. |
| Verification Method | Inspection |

---

### 2-6. STATUS — 사전검토 접수·상태 안내 (FR-06, Should)

#### REQ-FUNC-STATUS-001 의뢰 진행 상태 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 자신의 의뢰가 '접수 완료', '크리에이터 전달', '검토 중' 중 어느 상태인지 확인할 수 있게 해야 한다. |
| Priority | Should |
| Source | FR-06 (L210), FR-06 상세 (L233–234), §5 기능목록 (L143), OUT-2 |
| Input | 의뢰 식별자 |
| Preconditions | 의뢰가 제출됨 |
| Processing Rules | 1) 최소 세 상태를 구분한다. 2) INTAKE-003의 '제작판정 대기'와 세 상태의 관계는 `[결정 필요]` (OQ-26) 3) MVP에서는 시스템 화면 대신 운영자의 문자·메신저 수동 안내(ADMIN-003)로 충족할 수 있다 (L234). |
| Output | 현재 상태 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 의뢰가 크리에이터에게 전달됐고 When 고객이 상태를 확인하면 Then '크리에이터 전달'이 표시된다(또는 같은 내용의 수동 안내를 받는다). <br>AC2 (실패): Given 상태가 '검토 중'으로 바뀌지 않았고 When 고객이 확인하면 Then '검토 중'으로 표시되지 않는다. |
| Verification Method | Test 또는 Demonstration (수동 대체 시) |

---

### 2-7. ADMIN — 플랫폼 운영자

#### REQ-FUNC-ADMIN-001 승인된 운영자의 의뢰 열람

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 승인된 운영자에게만 의뢰의 의류 사진과 연락정보 열람을 허용해야 한다. |
| Priority | Must (§6-7 보안 제약). 운영자가 어떤 의뢰까지 볼 수 있는지는 `[결정 필요]` |
| Source | §6-7 보안 (L265), FR-06 상세 (L234, 수동 안내 수행) |
| Input | 운영자 식별, 의뢰 식별자 |
| Preconditions | 운영자가 승인된 상태. 승인 주체와 절차는 `[결정 필요]` (OQ-13) |
| Processing Rules | 승인 여부를 확인한 뒤 열람을 허용한다. |
| Output | 의뢰 상세 |
| Exceptions | 승인되지 않은 운영자 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 승인된 운영자가 When 의뢰를 열면 Then 사진과 연락정보를 볼 수 있다. <br>AC2 (실패): Given 승인되지 않은 운영자가 When 의뢰를 열면 Then 거부된다. |
| Verification Method | Test |

#### REQ-FUNC-ADMIN-002 사례 수동 등록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 운영자가 표준 템플릿으로 Before–After 사례를 등록할 수 있게 해야 한다. |
| Priority | Should |
| Source | FR-05 상세 (L229), §5 기능목록 (L142), §6-8 기술 (L274) |
| Input | 원본 사진, 완성품 사진, 의류 종류, 소재, 상태, 보존 요소, 가격 범위, 제작기간, 불가 조건 |
| Preconditions | 운영자가 승인된 상태 |
| Processing Rules | 1) 템플릿 항목을 고정한다. 2) 최소 항목(L229: 원본, 완성품, 보존 요소, 가격 범위, 제작기간)은 "가능한 범위에서" 등록한다. 등록을 막는 최소 필수 항목은 `[결정 필요]` 3) 빈 항목은 CASE-002 규칙으로 표시된다. 4) 사례 수정·삭제는 `[결정 필요]` (OQ-29) |
| Output | 등록된 사례 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 운영자가 템플릿 항목을 입력했고 When 등록하면 Then 사례가 CASE-001 형식으로 고객에게 보인다. <br>AC2 (실패): Given 제작기간을 비우고 When 등록하면 Then 그 항목이 '확인 필요' 또는 미제공으로 표시된다 (임의 값이 채워지지 않는다). |
| Verification Method | Test, Demonstration |

#### REQ-FUNC-ADMIN-003 운영자 수동 상태 안내

| 항목 | 내용 |
|---|---|
| Requirement | MVP에서 STATUS-001 화면을 두지 않을 경우, 운영자는 접수 완료 → 크리에이터 검토 중 → 결과 전달을 문자·메신저로 고객에게 안내해야 한다. |
| Priority | Should (운영 절차) |
| Source | FR-06 상세 (L234), 단계4 (L108), §5 기능목록 (L143) |
| Input | 의뢰 상태 |
| Preconditions | ADMIN-001로 의뢰를 열람할 수 있음 |
| Processing Rules | 시스템 밖에서 운영자가 안내한다. 안내 시점의 기준(예: 상태 변경 후 몇 시간 이내)은 PRD에 없음 → `[결정 필요]` |
| Output | 고객이 받은 수동 안내 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 의뢰 상태가 바뀌었고 When 파일럿 운영 기록을 검사하면 Then 해당 의뢰에 대한 안내 발송 기록이 있다. <br>AC2 (실패): `[결정 필요]` — 안내 기한이 정해지면 추가 |
| Verification Method | Demonstration, Inspection |

#### REQ-FUNC-ADMIN-004 운영자 판정 입력 제한

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 운영자가 제작판정과 보존 판정을 입력하지 못하게 해야 한다. |
| Priority | Must (제약 CON-03) |
| Source | FR-02 상세 (L218), §6-8 운영 (L275) |
| Input | 운영자의 판정 입력 시도 |
| Preconditions | — |
| Processing Rules | 판정 입력 권한은 해당 크리에이터에게만 준다. |
| Output | 거부 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 운영자가 When 의뢰에 제작판정을 입력하려 하면 Then 거부된다. <br>AC2 (실패): Given 운영자가 When 보존 판정을 입력하려 하면 Then 거부된다. <br>AC3 (정상): Given 해당 크리에이터가 When 같은 판정을 입력하면 Then 저장된다. |
| Verification Method | Test |

---

## 3. 비기능 요구사항

> PRD §6-7은 비기능 요구사항에 MoSCoW를 붙이지 않았다. Priority 열의 값은 `[결정 필요]`(OQ-37)이며, PRD 근거 수준만 표시한다.

### 3-1. PERF — 성능

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| REQ-NFR-PERF-001 | 주요 고객 화면은 요청 후 3초 이내에 응답해야 한다. | 3초 이내 | `[결정 필요]` | §6-7 L263 | Analysis (측정) | "주요 고객 화면" 목록, 측정 기준(평균·백분위), 측정 환경 (OQ-17) |
| REQ-NFR-PERF-002 | 의류정보 제출 후 성공 또는 실패 응답은 5초 이내에 표시돼야 한다. | 5초 이내 | `[결정 필요]` | §6-7 L263, INTAKE-001 | Test, Analysis | 사진 업로드 시간을 포함하는지 (OQ-17) |

> PRD는 성능 수치의 실증 근거를 확인 필요로 둔다 (L268).

### 3-2. AVAIL — 안정성

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| REQ-NFR-AVAIL-001 | 의뢰 데이터 저장 성공률은 99% 이상이어야 한다. | 성공 저장 수 ÷ 저장 시도 수 ≥ 99% | `[결정 필요]` | §6-7 L264 | Analysis | 측정 기간과 분모(사용자 오류 포함 여부) |
| REQ-NFR-AVAIL-002 | 오류 때문에 고객이 전체를 다시 입력해야 하는 비율은 5% 이하여야 한다. | 전체 재입력 건 ÷ 제출 시도 ≤ 5% | `[결정 필요]` | §6-7 L264, FR-01 상세 L214 | Analysis | "전체 재입력"을 측정하는 방법 |

### 3-3. SEC — 보안

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| REQ-NFR-SEC-001 | 모든 전송구간은 HTTPS를 사용해야 한다. | HTTPS 100% | `[결정 필요]` | §6-7 L265 | Inspection, Test | — |
| REQ-NFR-SEC-002 | 비밀번호를 저장하는 경우 평문으로 저장해서는 안 된다. | 평문 저장 0건 | `[결정 필요]` | §6-7 L265 | Inspection | 계정·비밀번호 사용 여부 자체 (OQ-14) |
| REQ-NFR-SEC-003 | 판정 입력 권한은 해당 크리에이터에게만 있어야 한다. | 권한 없는 입력 성공 0건 | `[결정 필요]` | §6-8 L275, FR-02 상세 L218 | Test | 기능 요구사항 ADMIN-004와 짝 |

### 3-4. PRIV — 개인정보

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| REQ-NFR-PRIV-001 | 고객의 의류 사진과 연락정보는 승인된 운영자와 해당 크리에이터만 볼 수 있어야 한다. | 그 외 주체의 열람 성공 0건 | `[결정 필요]` | §6-7 L265 | Test | "해당 크리에이터" 결정 방식 (OQ-01), 고객 본인 열람 (OQ-14) |
| — | 개인정보 보관 기간, 삭제, 수집 동의 | **요구사항 미작성** | — | PRD 근거 없음 | — | OQ-15 |

### 3-5. ACC — 접근성

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| — | 접근성 요구사항 | **요구사항 미작성** | — | PRD 근거 없음 (00 분석 7-13) | — | OQ-16 |

### 3-6. OBS — 관측·측정

PRD §6-11의 측정 항목과 §6-10의 리스크 대응 기록을 시스템 기록 요구사항으로 옮겼다. 시스템 밖(메신저, 스프레드시트)에서 생기는 데이터를 어떻게 모을지는 OQ-12다.

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| REQ-NFR-OBS-001 | 시스템은 의류정보 제출 건마다 제출 시각을 기록해야 한다. | 제출 건 100% 기록 | `[결정 필요]` | §6-11 L320 (의류정보 제출 수), OUT-2 | Inspection | — |
| REQ-NFR-OBS-002 | 시스템은 판정 완료 건마다 판정값과 완료 시각을 기록해야 한다. | 완료 건 100% 기록 | `[결정 필요]` | §6-11 L320 (제작판정 완료율), OUT-3 | Inspection | 판정 완료율의 분모 |
| REQ-NFR-OBS-003 | 시스템은 의뢰마다 최초 제출 후 판정까지의 추가 질문 횟수를 기록해야 한다. | 의뢰 100% 기록 | `[결정 필요]` | §6-6 보조 KPI 1 (L255), §6-11 L320, RISK-02 (L301), OUT-3 | Analysis | 시스템 밖 질문을 세는 방법 (OQ-12) |
| REQ-NFR-OBS-004 | 시스템은 사진만으로 판단할 수 없었던 의뢰를 구분해 기록해야 한다. | 해당 의뢰 100% 표시 | `[결정 필요]` | RISK-02 (L301) | Analysis | JUDGE-006과 연결 |
| REQ-NFR-OBS-005 | 시스템은 최초 예상가격과 최종 확정가격의 차이율을 계산할 수 있는 값을 기록해야 한다. | 대상 의뢰 100% 기록 | `[결정 필요]` | §6-6 보조 KPI 2 (L256), OUT-4, PRICE-004 | Analysis | 기준 가격과 범위 계산법 (OQ-11), 최종 확정가격 결정 시점 (OQ-02) |
| REQ-NFR-OBS-006 | 시스템은 보존조건 합의 완료 여부를 의뢰마다 기록해야 한다. | 의뢰 100% 기록 | `[결정 필요]` | §6-11 L320, PRESERVE-005 | Inspection | — |
| REQ-NFR-OBS-007 | 시스템은 사전조건 확정 후 고객이 제작을 진행했는지 여부를 의뢰마다 기록해야 한다. | 의뢰 100% 기록 | `[결정 필요]` | §6-6 북극성·실패 KPI (L254, L257), §6-11 L320·L324, RISK-01 | Analysis | 진행 판단 시점(결제·발송 중 무엇), "유효 의뢰" 정의 (OQ-02, OQ-18) |
| REQ-NFR-OBS-008 | 시스템은 제출 시각과 검토 시작 시각의 차이를 계산할 수 있는 값을 기록해야 한다. | 대상 의뢰 100% 기록 | `[결정 필요]` | OUT-2 (L161, 24시간) | Analysis | '검토 시작' 이벤트 정의 (STATUS-001이 Should), 검토기한 관리 분류 (OQ-10) |

> OUT-6(보존 요소 반영률 90%), OUT-5(완료일 차이 7일), OUT-7(분쟁률 5%)은 제작 완료 뒤에 측정한다. 이 시점은 시스템 범위 밖(일정 관리 Out of Scope)이라 기록 요구사항을 만들지 않았다. OQ-36에서 측정 방법을 정한다.

### 3-7. CONTENT — 콘텐츠 품질

| ID | Requirement | 기준 | Priority | Source | Verification | 미정 사항 |
|---|---|---|---|---|---|---|
| REQ-NFR-CONTENT-001 | 사례 카드의 확인되지 않은 정보는 임의로 작성해서는 안 된다. | 출처 없는 값 0건 | Should (FR-05) | FR-05 상세 (L230) | Inspection | 정보 출처를 어떻게 확인할지 |
| REQ-NFR-CONTENT-002 | 모든 사례 카드는 같은 템플릿 항목을 써야 한다. | 템플릿 외 항목 구성 0건 | Should (FR-05) | FR-05 (L209), FR-05 상세 (L229) | Inspection | — |
| REQ-NFR-CONTENT-003 | 메뉴에 표시하는 가격과 추가비용 조건은 크리에이터가 정의한 값이어야 하며, 시스템이 자동으로 계산한 값이어서는 안 된다. | 자동 산출 가격 0건 | Must (FR-03) | L140, §6-8 L274, OOS-4 | Inspection | — |

---

## 4. 라이프사이클 검토

엔터티마다 생성·조회·수정·취소·마감·보존을 검토했다. PRD에 근거가 있으면 요구사항 ID를, 없으면 OQ를 적었다. **OQ로 남긴 칸은 요구사항으로 만들지 않았다.**

| 엔터티 | 생성 | 조회 | 수정 | 취소·철회 | 마감·종료 | 보존·삭제 |
|---|---|---|---|---|---|---|
| 의뢰 | INTAKE-001, 003 | INTAKE-005 (크리에이터), INTAKE-006 (고객), ADMIN-001 (운영자) | OQ-24 (제출 후 고객 수정) | OQ-25 (고객 취소) | OQ-26 (불가 판정 후, 고객 미응답, 진행 거절 시 종료) | OQ-15 |
| 의류정보·사진 | INTAKE-001 | INTAKE-005, PRIV-001 | OQ-24, OQ-35 (추가정보 재제출) | OQ-25 | — | OQ-15 |
| 제작판정 | JUDGE-001~005 | JUDGE-007 | OQ-27 (완료 후 판정 수정). 가격 변경만 PRICE-003 | OQ-27 | JUDGE-005 (완료) | OQ-15 |
| 추가정보 요청 | JUDGE-006 | OQ-32 | — | — | OQ-26 (응답 기한) | — |
| 메뉴 | OQ-14 (등록 주체) | PRICE-001 | OQ-28 (수정, 진행 중 의뢰 영향) | OQ-28 (비공개 전환) | — | — |
| 메뉴 공개 상태 | PRICE-002 | PRICE-001 | OQ-28 | OQ-28 | — | — |
| 예상가격 변경 | PRICE-003 | PRICE-003 | PRICE-003 | — | OQ-02 (최종 확정 시점) | PRICE-004 (최초 가격 보존), OQ-15 (기간) |
| 보존 요소 | PRESERVE-001 | PRESERVE-004 | OQ-24 | OQ-25 | — | OQ-15 |
| 보존 판정 | PRESERVE-002~004 | PRESERVE-004 | OQ-27 | — | PRESERVE-005 (고객 확인) | OQ-15 |
| 고객 확인 | PRESERVE-005 | — | OQ-30 (거절·번복) | OQ-30 | PRESERVE-006 (제작 시작) | — |
| 제작 시작 | PRESERVE-006 | — | — | OQ-25 | 이후 단계는 Out of Scope (OOS-1) | — |
| 사례 카드 | ADMIN-002 | CASE-001, 002 | OQ-29 | OQ-29 | — | OQ-29 |
| 운영자 승인 | OQ-13 | — | OQ-13 | OQ-13 | — | — |

---

## 5. 추적 매트릭스

### 5-1. PRD AC → 요구사항

PRD §6-3의 AC 12개가 모두 요구사항에 연결됐다.

| PRD AC | 내용 요약 | 요구사항 |
|---|---|---|
| M1-N1 | 필수항목 입력·제출 → 의뢰 저장, 판정 대기 | INTAKE-001, INTAKE-003 |
| M1-N2 | 크리에이터가 제출 정보를 한 의뢰 건에서 확인 | INTAKE-005 |
| M1-F1 | 필수항목 누락 → 제출 불가, 누락 표시 | INTAKE-002 |
| M2-N1 | 제작 가능 → 가격 범위·조건 함께 저장 | JUDGE-002 |
| M2-N2 | 조건부 가능 → 사유·추가조건 필수 | JUDGE-003, JUDGE-005 |
| M2-F1 | 가격·조건 누락 → 판정 완료 불가 | JUDGE-005 |
| M3-N1 | 메뉴 상세에서 가격·추가비용 조건 확인 | PRICE-001 |
| M3-N2 | 가격 변경 시 변경금액·사유 표시 | PRICE-003, PRICE-004 |
| M3-F1 | 가격 미등록 메뉴 공개 불가 | PRICE-002 |
| M4-N1 | 보존 가능 판정 → 제작조건에 기록 | PRESERVE-001, PRESERVE-003 |
| M4-N2 | 조건부 가능 → 범위 기록, 고객 확인 전 제작 제한 | PRESERVE-004, PRESERVE-005, PRESERVE-006 |
| M4-F1 | 판정·고객 확인 미완료 → 제작 시작 불가 | PRESERVE-006 |

### 5-2. FR 상세(AC 외 조건) → 요구사항

| PRD 위치 | 내용 | 요구사항 |
|---|---|---|
| FR-01 상세 L214 | 업로드 실패 시 입력 유지 | INTAKE-004, NFR-AVAIL-002 |
| FR-02 상세 L217 | 판정값 필수 선택, 가능·조건부 시 가격·조건 필수 | JUDGE-001, JUDGE-004 |
| FR-02 상세 L218 | 사진으로 판단 불가 시 조건부·추가정보 요청, 운영자 대리 판정 금지 | JUDGE-006, ADMIN-004 |
| FR-03 상세 L221–222 | 공개 메뉴 가격 필수, 변경 시 금액·사유 | PRICE-002, PRICE-003 |
| FR-04 상세 L225–226 | 요소 지정·요소별 판정, 미완료 시 제작 차단, 조건부 시 고객에게 명시 | PRESERVE-001, 002, 004, 006 |
| FR-05 상세 L229–230 | 동일 템플릿, 미확인 정보 표시 | CASE-001, CASE-002, ADMIN-002, CONTENT-001, 002 |
| FR-06 상세 L233–234 | 세 상태 구분, 수동 대체 | STATUS-001, ADMIN-003 |

### 5-3. Risk → 요구사항

| Risk | 요구사항 |
|---|---|
| RISK-01 지불하지 않음 | NFR-OBS-007 (전환 기록) |
| RISK-02 사진만으로 판단 불가 | JUDGE-003, JUDGE-006, NFR-OBS-003, NFR-OBS-004 |
| RISK-03 표준 방식 부적합 | 요구사항 없음 — PRD 대응이 파일럿 운영 방식(제한된 크리에이터·메뉴)이라 시스템 요구로 옮기지 않음 |
| RISK-04 가설 착시 | 요구사항 없음 — 문서·검증 절차 문제. NFR-OBS-007로 실제 전환 데이터를 모음 |

### 5-4. Desired Outcome → 요구사항

| Outcome | 목표 | 요구사항 |
|---|---|---|
| OUT-1 사례 압축 (10분, 3개 이하) | PRD §6-2 L160 | CASE-001 (표시만). 탐색 기능은 SC-TBD-01 (OQ-09) |
| OUT-2 24시간 내 검토 시작 | L161 | STATUS-001, ADMIN-003, NFR-OBS-001, NFR-OBS-008 |
| OUT-3 추가 질문 2회 이하 | L162 | INTAKE-001~002, JUDGE-001~007, NFR-OBS-003 |
| OUT-4 가격 차이 20% 이내 | L163 | PRICE-001~004, NFR-OBS-005, NFR-CONTENT-003 |
| OUT-5 완료일 차이 7일 이내 | L164 | 요구사항 없음 (일정 관리 Out of Scope). OQ-36 |
| OUT-6 보존 요소 반영률 90% 이상 | L165 | PRESERVE-001~006 (사전 합의). 결과 측정은 OQ-36 |
| OUT-7 분쟁률 5% 이하 | L166 | 요구사항 없음. OQ-36 |
| OUT-8 예상·실제 일치 평가 | L167 | 요구사항 없음. 목표 수치 없음 (OQ-18) |

---

## 6. Open Questions

v0.1의 OQ-01~23을 그대로 유지한다 (`01_SRS_Reroop_scope_v0_1.md` 6장). 아래는 이 문서에서 참조하는 기존 OQ와 새로 생긴 OQ다.

### 6-1. 이 문서에서 참조하는 기존 OQ

| ID | 요약 | 이 문서에서 막힌 요구사항 |
|---|---|---|
| OQ-01 | 의뢰 대상 크리에이터(1명/여러 명)와 선택 방식 | INTAKE-001, INTAKE-005, NFR-PRIV-001 |
| OQ-02 | 결제 범위, 최종 확정가격 시점 | NFR-OBS-005, NFR-OBS-007 |
| OQ-03 | 가격 변경 시 고객 재동의 | PRICE-003 |
| OQ-04 | 제작 시작 처리 주체 | PRESERVE-006, INTAKE-003 |
| OQ-05 | 판정값 3개/4개, 불가 사유 필수 여부 | JUDGE-001, JUDGE-004, JUDGE-006 |
| OQ-06 | 전체 판정과 보존 판정 불일치, 보존 요소 0개 허용 | PRESERVE-001, 002, 006 |
| OQ-07 | 의류정보 필수/선택 필드, 사진 장수, 크기, 촬영 가이드 | INTAKE-001, 002, 004 |
| OQ-08 | 보존 요소 목록 고정 여부 | PRESERVE-001 |
| OQ-09 | 사례 탐색 Could/Won't | CASE-001 (범위 경계) |
| OQ-10 | 검토기한 관리 분류, 24시간 측정 | NFR-OBS-008 |
| OQ-11 | 가격 차이 기준과 범위 계산법 | PRICE-003, NFR-OBS-005 |
| OQ-12 | 시스템 밖 KPI 수집 방법 | NFR-OBS-003 |
| OQ-13 | 운영자 권한과 승인 | ADMIN-001, ADMIN-002 |
| OQ-14 | 계정·인증, 메뉴 등록 기능 | INTAKE-006, PRICE-002, NFR-SEC-002 |
| OQ-15 | 개인정보 보관·삭제·동의 | 라이프사이클 보존 열 전체, NFR-PRIV |
| OQ-16 | 접근성 | NFR-ACC |
| OQ-17 | 주요 화면 범위, 성능 측정 기준 | NFR-PERF-001, 002 |
| OQ-18 | 유효 의뢰 정의, 북극성 목표 | NFR-OBS-007 |

### 6-2. 새로 생긴 OQ

| ID | 질문 | 영향 범위 | 우선순위 | 출처 |
|---|---|---|---|---|
| OQ-24 | 고객이 제출한 의뢰(의류정보, 보존 요소)를 판정 전에 고칠 수 있나? 고칠 수 있다면 언제까지인가? | 라이프사이클 수정 | 중간 | 라이프사이클 검토 (4장). PRD 근거 없음 |
| OQ-25 | 고객이 의뢰를 취소할 수 있나? 제작 시작 전·후에 각각 어떻게 처리하나? | 라이프사이클 취소 | **높음** | §6-5 4단계 (진행 여부 결정). 취소 처리는 PRD 근거 없음 |
| OQ-26 | 의뢰는 언제 종료되나? (불가 판정 후, 고객이 진행하지 않기로 했을 때, 추가정보 요청에 응답이 없을 때) 전체 상태 목록과 전이 규칙은? FR-06의 세 상태와 '제작판정 대기'의 관계는? | INTAKE-003, STATUS-001, JUDGE-006 | **높음** | M1-N1, FR-06 상세 |
| OQ-27 | 완료된 제작판정이나 보존 판정을 크리에이터가 고칠 수 있나? 고치면 고객 확인을 다시 받아야 하나? | JUDGE, PRESERVE 수정 | 중간 | PRD 근거 없음 (가격 변경만 M3-N2에 있음) |
| OQ-28 | 메뉴 가격·조건을 고치거나 비공개로 바꾸면 이미 진행 중인 의뢰에 어떤 가격이 적용되나? 추가비용 조건이 "없음"인 메뉴는 어떻게 등록하나? | PRICE-002, 라이프사이클 | 중간 | PRD 근거 없음 |
| OQ-29 | 사례 카드를 누가 고치고 내릴 수 있나? 사례 속 원본·완성품 사진 사용 동의는 어떻게 받나? | ADMIN-002, CASE | 낮음 | PRD 근거 없음 |
| OQ-30 | 고객이 조건부 보존 판정을 받아들이지 않으면 어떻게 되나? 확인 후 번복할 수 있나? | PRESERVE-005 | 중간 | M4-N2. 거절 처리는 PRD 근거 없음 |
| OQ-32 | 판정 결과, 가격 변경, 보존 조건을 고객에게 시스템 화면으로 보여주나, 운영자가 수동으로 전달하나? | JUDGE-007, PRESERVE-004, INTAKE-006 | **높음** | L139 ("전달"), §6-5. 수단은 PRD 근거 없음 |
| OQ-33 | 단계 5 Story 3(사회적 Job)에 대응하는 요구사항이 필요한가? | Story 추적 | 낮음 | S5-3 (L131) |
| OQ-35 | 추가정보 요청을 받은 고객은 추가 사진·정보를 시스템에 다시 제출하나, 기존 메신저·폼으로 보내나? | JUDGE-006 | 중간 | FR-02 상세 L218, OOS-10 |
| OQ-36 | 보존 요소 반영률(OUT-6), 완료일 차이(OUT-5), 분쟁률(OUT-7)은 제작 완료 뒤 어떤 방법으로 측정하나? | 측정 계획 | 중간 | §6-2, 단계7 L353·L359 (보존 반영률 KPI 추가 권고) |
| OQ-37 | 비기능 요구사항과 측정(OBS) 요구사항의 우선순위(MoSCoW)는? | 3장 전체 | 중간 | §6-7은 MoSCoW 미지정 |

> OQ-31, OQ-34는 검토 중 OQ-06, OQ-15와 겹쳐 합쳤으므로 번호를 비워 둔다.

### 6-3. 결정 우선순위

다음 버전 전에 먼저 정해야 할 질문은 아래 여섯 가지다. 이 질문들이 의뢰 상태 모델과 권한 설계를 좌우하고, 여러 요구사항의 AC를 완성하지 못하게 막고 있다.

1. **OQ-01** 의뢰 대상 크리에이터
2. **OQ-04** 제작 시작 처리 주체
3. **OQ-26** 의뢰 상태 목록과 종료 조건
4. **OQ-25** 고객 취소
5. **OQ-32** 판정 결과 전달 수단
6. **OQ-14** 계정·인증과 메뉴 등록 주체
