# RE:LOOP SRS — 데이터·인터페이스·흐름 설계 (v0.3)

## 문서 정보

| 항목 | 내용 |
|---|---|
| 문서명 | RE:LOOP Software Requirements Specification — 데이터·인터페이스 섹션 |
| 파일 | `SRS_Drafts/03_SRS_RELOOP_design_v0_3.md` (요청 파일명 `03_SRS_Travel_design_v0_3.md`를 RE:LOOP에 맞게 바꿨다. 같은 폴더의 `03_SRS_Reroop_design_v0_3.md`는 원본 PRD v1 기준의 이전 초안이며 고치지 않았다) |
| 버전 | v0.3 |
| 작성일 | 2026-10-24 |
| 작성 | 팀 RE:LOOP |
| 상태 | 초안 (검토 대기) |
| 근거 문서 | `reroop_prd_v3_6.md` (Approved 2026-10-24, 법률 검토 조건부), `01_SRS_RELOOP_scope_v0_1.md`, `02_SRS_RELOOP_requirements_v0_3.md` |
| ID 안정성 | 엔터티(E-xx), API(API-xx), 외부 인터페이스(IF-xx), 오류 코드는 승인된 SRS(`05_SRS_RELOOP_v1_7.md`)와 같은 ID·이름을 쓴다 |

### 작성 규칙 (RE:LOOP에 맞게 바꾼 것)

| # | 규칙 | 원래 규칙과의 관계 |
|---|---|---|
| 1 | **시스템 밖에서 처리되는 정보는 엔터티로 만들지 않는다:** 결제, 배송·송장, 외부 메신저·폼 대화, 제작 일정, 사례 동의서 원본 (PRD OOS-1·6·10·11, FR-11 L235) | "항공·호텔 입력값을 엔터티로 만들지 않는다"를 바꿈 |
| 2 | PRD에 없는 외부 서비스를 넣지 않는다. MVP의 자동 외부 연동은 0개다 (L313) | 그대로 |
| 3 | 정상·실패 흐름을 모두 표현한다 | 그대로 |
| 4 | 설계 대안은 요구사항과 구분해 `설계 제안`으로 표시한다. 필드 이름, 엔드포인트 경로, HTTP 상태, JSON 모양은 모두 설계 제안이다 | 그대로 |
| 5 | 데이터 상태명은 기능 요구사항과 같은 이름을 쓴다: 제작판정 대기, 검토 중, 추가정보 요청, 판정 완료, 고객 확인 완료, 제작 시작, 제작 완료, 종료 (종료 사유: 불가 판정, 고객 취소, 진행 안 함, 무응답) | 그대로 |
| 6 | 시퀀스 다이어그램 4개를 RE:LOOP 흐름으로 바꿨다: ① 의뢰 제출과 시스템 밖 흐름 ② 제작판정·추가정보 요청 ③ 계정 비활성화·운영자 해제 ④ 판정·가격 갱신과 동의 무효화. 보존 정책 설명을 위해 ⑤ 월 1회 보존 기간 삭제를 덧붙였다 | 항공 외부 이동, 동행 참가 요청, 신고와 차단, 안전정보 갱신을 바꿈 |

### 표기

| 표기 | 뜻 |
|---|---|
| `L###` | `reroop_prd_v3_6.md` 줄 번호 |
| `REQ-…` | `02_SRS_RELOOP_requirements_v0_3.md`의 요구사항 ID |
| `설계 제안` | 요구사항이 아닌 설계 대안. 설계 단계에서 바꿀 수 있다 |
| `[결정 필요]` | 정해지지 않은 정책·기술. 8장 OQ로 연결 |

---

## 1. 핵심 엔터티와 논리 데이터 모델

### 1-1. 엔터티 목록

| ID | 엔터티 | 설명 | 근거 요구사항 | PRD 출처 |
|---|---|---|---|---|
| E-01 | 고객 (Customer) | 의뢰를 제출하는 사용자 | AUTH-002·004, ADMIN-012 | FR-07 L231 |
| E-02 | 크리에이터 (Creator) | 메뉴를 등록하고 판정·제작하는 공급자 | AUTH-003, PRICE-005, ADMIN-012 | FR-07, FR-09 |
| E-03 | 운영자 (Operator) | 승인된 플랫폼 운영 인원 | AUTH-003, ADMIN-001·009 | FR-07, FR-11, L298 |
| E-04 | 의뢰 (Request) | 의류정보 제출 1건과 상태 | INTAKE-001·003, STATE-001~004 | FR-01, FR-08 |
| E-05 | 의류정보 (GarmentInfo) | 의뢰의 텍스트 정보 | INTAKE-001·002 | FR-01 상세 L239 |
| E-06 | 의류 사진 (GarmentPhoto) | 의뢰·추가정보에 붙은 사진, 임시 사진 포함 | INTAKE-001·004·007, PRIV-003 | L239, L240 |
| E-07 | 제작판정 (Judgment) | 크리에이터의 판정과 필수 항목 | JUDGE-001~005·008 | FR-02 |
| E-08 | 추가정보 요청 (InfoRequest) | 판정을 위한 요청과 고객 응답 | JUDGE-006, INTAKE-010, OBS-003 | L244 |
| E-09 | 보존 요소 (PreservationElement) | 고객이 지정한 요소와 요소별 보존 판정 | PRESERVE-001~004 | FR-04 |
| E-10 | 리디자인 메뉴 (Menu) | 크리에이터의 메뉴와 가격 | PRICE-001·002·005~007 | FR-03, FR-09 |
| E-11 | 가격 변경 기록 (PriceChange) | 예상가격 변경 이력 | PRICE-003·004·008·009 | L248 |
| E-12 | 사례 카드 (CaseCard) | Before–After 사례 (시드 데이터) | CASE-001·002, ADMIN-002·006 | FR-05 |
| E-13 | 고객 확인 기록 (CustomerConfirmation) | 고객 동의와 동의 시점의 판정 내용 | PRESERVE-005·007·008 | L251~252 |
| E-14 | 감사 로그 (AuditLog) | 민감 행위 기록 | SEC-004 | L300 |
| E-15 | 초대 (Invitation) | 크리에이터·운영자 초대 링크 | AUTH-003 | FR-07 L231 |

> 제품 책임자는 별도 엔터티로 둘지 운영자의 속성으로 둘지 정해지지 않았다 `[결정 필요]` (OQ-03). 이 문서는 `설계 제안`으로 계정 공통 속성 `role`에 '제품 책임자'를 둔다.

### 1-2. 엔터티별 속성

필드 이름은 `설계 제안`이다. "필수" 칸과 규칙은 요구사항에서 온 것이다.

**E-01 고객**

| 속성 | 형식 | 필수 | 규칙 | 근거 |
|---|---|---|---|---|
| customer_id | 식별자 | 필수 | — | — |
| email | 이메일 | 필수 | 탈퇴 시 즉시 삭제 | AUTH-002·004, L299 |
| password_hash | 문자열 | 필수 | 평문 저장 금지 | SEC-002, L294 |
| phone | 문자열 | 필수 | 소유 인증 없음. 탈퇴 시 즉시 삭제. 크리에이터에게는 동의 이후에만 노출 | AUTH-002·004, PRIV-001, L231·L298 |
| account_status | 열거형 (활성 / 비활성) | 필수 | 비활성이면 로그인 거부 | ADMIN-012, L231 |
| status_changed_at, status_changed_by | 날짜시각, 식별자 | 조건부 | 비활성화·재활성화 기록 (감사 로그와 별도로 최신 값) | ADMIN-012 |
| withdrawn_at | 날짜시각 | 조건부 | 탈퇴 시각 | AUTH-004 |

**E-02 크리에이터 / E-03 운영자 / E-15 초대**

| 엔터티 | 속성 | 규칙 | 근거 |
|---|---|---|---|
| E-02 | creator_id, email, password_hash, 활동명, 짧은 소개, account_status, status_changed_at/by | 비활성화하면 메뉴 전부 비공개, 재활성화해도 자동 재공개 없음 | ADMIN-012, L231 |
| E-03 | operator_id, email, password_hash, is_active(해제 여부), revoked_at, revoked_by | 초대 수락 = 승인. 해제되면 다음 요청부터 거부 | AUTH-003, ADMIN-009 |
| E-15 | invitation_id, email, role(크리에이터/운영자), invited_by, expires_at, used_at | 제품 책임자만 생성. 링크는 직접 전달. 유효기간 `[결정 필요]` (OQ-04) | AUTH-003 |

> 활동명·짧은 소개는 PRD FR-03이 인용한 D-49에서 온 항목으로, PRD 본문에는 항목 이름이 없다 (분석 5-13). OQ-25.

**E-04 의뢰**

| 속성 | 형식 | 필수 | 규칙 | 근거 |
|---|---|---|---|---|
| request_id | 식별자 | 필수 | — | — |
| customer_id | 식별자 | 필수 | 탈퇴 뒤에는 비식별 값으로 남김 | AUTH-004 |
| menu_id | 식별자 | 필수 | 제출 뒤 바뀌지 않음 | INTAKE-001, L225 |
| creator_id | 식별자 | 필수 | = 메뉴의 크리에이터 (해당 크리에이터) | INTAKE-001, L181 |
| status | 열거형 | 필수 | 제작판정 대기 / 검토 중 / 추가정보 요청 / 판정 완료 / 고객 확인 완료 / 제작 시작 / 제작 완료 / 종료 | STATE-001, L232 |
| close_reason | 열거형 | 조건부 (종료 시) | 불가 판정 / 고객 취소 / 진행 안 함 / 무응답 | STATE-002·003, ADMIN-005 |
| initial_display_price | 금액 또는 범위 | 필수 | 제출 시 메뉴 가격 복사. 덮어쓰기 금지 | PRICE-004, L248 |
| privacy_consent_at, consent_notice_version | 날짜시각, 문자열 | 필수 | 동의 없으면 의뢰 없음 | INTAKE-008, L236 |
| submitted_at | 날짜시각 | 필수 | KPI 제출 시각 | OBS-001 |
| review_started_at | 날짜시각 | 조건부 | 해당 크리에이터의 첫 열람 | INTAKE-005, OBS-008 |
| photo_insufficient | 참/거짓 | 필수 (기본 거짓) | 추가정보 요청 1회 이상이면 참 | JUDGE-008, L244 |
| first_confirmed_at | 날짜시각 | 조건부 | '고객 확인 완료'에 처음 도달한 시각. 크리에이터의 휴대폰 열람 조건 (`설계 제안`: E-13 첫 기록으로 대신할 수 있음) | PRIV-001, L298 |
| production_started_at, production_completed_at | 날짜시각 | 조건부 | 해당 크리에이터가 기록 | PRESERVE-006, STATE-004 |
| final_confirmed_price | 금액 또는 범위 | 조건부 | 제작 시작 시점의 예상가격 | OBS-005, L248 |
| closed_at | 날짜시각 | 조건부 | 종료 시각 | STATE-002·003 |
| retention_start_at | 날짜시각 | 조건부 | closed_at, production_completed_at, 또는 production_started_at + 90일 | PRIV-002, L234·L299 |

**E-05 의류정보 / E-06 의류 사진**

| 엔터티 | 속성 | 규칙 | 근거 |
|---|---|---|---|
| E-05 | material(소재), damage(손상 상태), desired_result(희망 결과물), size(크기, 선택) | 크기 외 필수 | INTAKE-002, L239 |
| E-06 | photo_id, uploaded_by, uploaded_at, request_id(미연결 허용), info_request_id(선택), file_type, file_size | JPG·PNG·HEIC, 10MB 이하, 제출 1회당 1~10장. 미연결 24시간 뒤 정리 | INTAKE-002·007, PRIV-003, L239·L240 |

**E-07 제작판정 / E-08 추가정보 요청**

| 엔터티 | 속성 | 규칙 | 근거 |
|---|---|---|---|
| E-07 | verdict(제작 가능 / 조건부 가능 / 불가), price_range(하한·상한), conditions(적용조건), conditional_reason, additional_conditions, rejection_reason, is_completed, completed_at | 판정값별 필수 항목은 JUDGE-005. 금액은 원 단위 정수, 하한 ≤ 상한 | JUDGE-001~005, L243·L247 |
| E-08 | info_request_id, request_id, content(요청 내용), requested_at, response_text, response_photos, responded_at | 요청 내용 필수. 응답은 사진·설명 중 하나 이상 | JUDGE-006, INTAKE-010 |

**E-09 보존 요소 / E-13 고객 확인 기록**

| 엔터티 | 속성 | 규칙 | 근거 |
|---|---|---|---|
| E-09 | element_id, request_id, type(로고·프린트·포켓·패턴·기타), location_desc, is_required, verdict(보존 가능 / 조건부 가능 / 불가), change_scope, judged_at | 의뢰당 1개 이상. 조건부면 change_scope 필수 | PRESERVE-001~004, L239 |
| E-13 | confirmation_id, request_id, confirmed_at, snapshot(판정값·예상가격·요소별 판정·변경 범위), is_valid, invalidated_at, invalidated_reason | 스냅샷은 값으로 복사해 고치지 않음. 의뢰당 유효한 기록은 많아야 1개 | PRESERVE-005·007·008, L251 |

**E-10 메뉴 / E-11 가격 변경 기록**

| 엔터티 | 속성 | 규칙 | 근거 |
|---|---|---|---|
| E-10 | menu_id, creator_id, name, result_type, description(선택), base_price 또는 price_range, extra_cost_conditions 또는 no_extra_cost, est_duration(선택, 참고용), visibility(공개 / 비공개) | 새 메뉴는 비공개. 공개 조건은 PRICE-002 | PRICE-002·005, L233·L247 |
| E-11 | change_id, request_id, previous_price, new_price, change_amount, reason, changed_at, changed_by | 사유 필수. 변경금액 = 비교가 − 기준가 (범위면 상한) | PRICE-008·009, L248 |

**E-12 사례 카드 / E-14 감사 로그**

| 엔터티 | 속성 | 규칙 | 근거 |
|---|---|---|---|
| E-12 | case_id, before_photo, after_photo, 일곱 항목(의류 종류·소재·상태·보존 요소·가격 범위·제작기간·불가 조건) 각각 값 또는 '확인 필요'/'미제공', photo_consent(여부·일자), creator_id·menu_id(선택) | 동의 여부·일자 없으면 넣지 않음. 템플릿 밖 항목 없음 | CASE-001·002, ADMIN-002·006, CONTENT-001·002 |
| E-14 | log_id, actor, action, target, occurred_at | 고칠 수 없음. 1년 보관 뒤 삭제만 허용. 사진·연락처 원문은 넣지 않음 (`설계 제안`) | SEC-004, L300 |

### 1-3. 상태 모델 (E-04 status)

상태명은 REQ-FUNC-STATE-001과 같다. 상태별 허용 동작의 세부 표는 PRD에 없어 `[결정 필요]` (OQ-17)이며, 아래 표는 요구사항의 처리 규칙에서 끌어낸 전이만 적었다.

| ID | 전이 | 일으키는 주체·동작 | 근거 |
|---|---|---|---|
| T1 | (없음) → 제작판정 대기 | 고객 제출 | INTAKE-003 |
| T2 | 제작판정 대기 → 검토 중 | 해당 크리에이터 첫 열람 | INTAKE-005, STATUS-001 |
| T3 | 제작판정 대기·검토 중 → 추가정보 요청 | 크리에이터 추가정보 요청 | JUDGE-006 |
| T14 | 추가정보 요청 → 검토 중 | 고객 추가 제출 | INTAKE-010 |
| T4 | 제작판정 대기·검토 중·추가정보 요청 → 판정 완료 | 판정 완료 ('제작 가능'·'조건부 가능') | JUDGE-005 |
| T9 | 제작판정 대기·검토 중·추가정보 요청 → 종료(불가 판정) | 판정 완료 ('불가') | STATE-003 |
| T6 | 판정 완료 → 고객 확인 완료 | 고객 동의 | PRESERVE-005 |
| T7 | 고객 확인 완료 → 판정 완료 | 판정·가격·보존 판정 변경 (동의 무효) | PRESERVE-008 |
| T8 | 고객 확인 완료 → 제작 시작 | 해당 크리에이터 제작 시작 | PRESERVE-006 |
| T13 | 제작 시작 → 제작 완료 | 해당 크리에이터 완료 기록 | STATE-004 |
| T11 | 제작판정 대기·검토 중·추가정보 요청 → 종료(고객 취소) | 고객 취소 | STATE-002 |
| T10 | 판정 완료·고객 확인 완료 → 종료(진행 안 함) | 고객 진행 안 함 | STATE-002 |
| T12 | 추가정보 요청 → 종료(무응답) | 승인된 운영자 | ADMIN-005 |

> T5(판정 완료 상태에서 판정·가격 수정, 상태 유지)는 상태가 바뀌지 않으므로 표에서 뺐다. T15(재검토 요청)는 MVP 이후다. 전이 번호는 SRS v1.7 7-2와 같다.

```mermaid
stateDiagram-v2
    state "제작판정 대기" as WAIT
    state "검토 중" as REVIEW
    state "추가정보 요청" as INFO
    state "판정 완료" as JUDGED
    state "고객 확인 완료" as CONFIRMED
    state "제작 시작" as PROD
    state "제작 완료" as DONE
    state "종료" as CLOSED

    [*] --> WAIT : T1 제출
    WAIT --> REVIEW : T2 첫 열람
    WAIT --> INFO : T3
    REVIEW --> INFO : T3
    INFO --> REVIEW : T14 추가 제출
    WAIT --> JUDGED : T4
    REVIEW --> JUDGED : T4
    INFO --> JUDGED : T4
    JUDGED --> CONFIRMED : T6 동의
    CONFIRMED --> JUDGED : T7 변경으로 동의 무효
    CONFIRMED --> PROD : T8 제작 시작
    PROD --> DONE : T13 완료 기록
    WAIT --> CLOSED : T9 불가 또는 T11 취소
    REVIEW --> CLOSED : T9 또는 T11
    INFO --> CLOSED : T9 T11 또는 T12 무응답
    JUDGED --> CLOSED : T10 진행 안 함
    CONFIRMED --> CLOSED : T10 진행 안 함
    DONE --> [*]
    CLOSED --> [*]
```

### 1-4. 엔터티로 만들지 않는 정보 (작성 규칙 1)

| 정보 | 이유 | 처리 위치 | PRD 출처 |
|---|---|---|---|
| 결제 금액·결제 수단·결제 상태 | 결제는 범위 밖 | 고객·크리에이터 사이 | OOS-11 L330 |
| 배송 주소·송장·배송 상태 | 배송은 시스템 밖 | 고객·크리에이터 사이 | L271, OOS-6 L325 |
| 외부 메신저·폼 대화와 질문 횟수 | 채팅은 범위 밖, 외부 질문은 KPI에 세지 않음 | 업무용 계정 (보존 기간 뒤 삭제) | OOS-10 L329, L283, L299 |
| 제작 일정·지연 | 일정 관리는 범위 밖 | 운영자 스프레드시트 | OOS-1 L320 |
| 제작 시작 후 변경 합의 | 시스템 밖 합의 | 운영자 스프레드시트 | OOS-15 L334 |
| 완성품 평가 (보존 요소 반영 여부) | 수집 방법 미정 `[결정 필요]` (OQ-24) | 설계 제안: 운영자 스프레드시트 | L169, L285, L314 |
| 사례 사진 동의서 원본 | 오프라인 보관, 시스템에는 여부·일자만 | 오프라인 | FR-11 L235 |
| 분실·파손 사례 기록 | 기록 위치 미정 `[결정 필요]` (scope OQ-15) | 설계 제안: 운영자 스프레드시트 | RISK-04 L355 |

---

## 2. Mermaid ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ REQUEST : "제출한다"
    CREATOR ||--o{ MENU : "등록한다"
    MENU ||--o{ REQUEST : "선택된다"
    CREATOR ||--o{ REQUEST : "판정한다"
    REQUEST ||--|| GARMENT_INFO : "포함한다"
    REQUEST ||--o{ GARMENT_PHOTO : "첨부한다"
    REQUEST ||--o| JUDGMENT : "판정받는다"
    REQUEST ||--o{ INFO_REQUEST : "요청받는다"
    INFO_REQUEST ||--o{ GARMENT_PHOTO : "응답 사진"
    REQUEST ||--|{ PRESERVATION_ELEMENT : "지정한다"
    REQUEST ||--o{ PRICE_CHANGE : "변경된다"
    REQUEST ||--o{ CUSTOMER_CONFIRMATION : "동의받는다"
    CREATOR |o--o{ CASE_CARD : "연결된다"
    MENU |o--o{ CASE_CARD : "연결된다"
    OPERATOR ||--o{ INVITATION : "제품 책임자가 만든다"

    CUSTOMER {
        string customer_id PK
        string email "탈퇴 시 삭제"
        string password_hash
        string phone "동의 전 크리에이터에게 숨김"
        string account_status "활성 또는 비활성"
    }
    CREATOR {
        string creator_id PK
        string display_name
        string account_status
    }
    OPERATOR {
        string operator_id PK
        string role "운영자 또는 제품 책임자"
        boolean is_active
    }
    MENU {
        string menu_id PK
        string creator_id FK
        int base_price "원 단위"
        int price_min
        int price_max
        string extra_cost_conditions
        string visibility "공개 또는 비공개"
    }
    REQUEST {
        string request_id PK
        string customer_id FK
        string menu_id FK
        string creator_id FK
        string status "8개 상태"
        string close_reason
        int initial_price_max
        datetime submitted_at
        datetime review_started_at
        datetime first_confirmed_at
        datetime production_started_at
        datetime production_completed_at
        datetime retention_start_at
        boolean photo_insufficient
    }
    GARMENT_INFO {
        string request_id FK
        string material
        string damage
        string desired_result
        string size "선택"
    }
    GARMENT_PHOTO {
        string photo_id PK
        string uploaded_by FK
        string request_id FK "미연결 허용"
        datetime uploaded_at
    }
    JUDGMENT {
        string request_id FK
        string verdict
        int price_min
        int price_max
        string rejection_reason
        datetime completed_at
    }
    INFO_REQUEST {
        string info_request_id PK
        string request_id FK
        string content
        datetime requested_at
        datetime responded_at
    }
    PRESERVATION_ELEMENT {
        string element_id PK
        string request_id FK
        string type
        boolean is_required
        string verdict
        string change_scope
    }
    PRICE_CHANGE {
        string change_id PK
        string request_id FK
        int change_amount
        string reason
        datetime changed_at
    }
    CUSTOMER_CONFIRMATION {
        string confirmation_id PK
        string request_id FK
        string snapshot "동의 시점 값 복사"
        boolean is_valid
        datetime confirmed_at
        datetime invalidated_at
    }
    CASE_CARD {
        string case_id PK
        string creator_id FK "선택"
        string menu_id FK "선택"
        boolean photo_consent
        date consent_date
    }
    INVITATION {
        string invitation_id PK
        string role
        datetime expires_at
        datetime used_at
    }
    AUDIT_LOG {
        string log_id PK
        string actor
        string action
        string target
        datetime occurred_at
    }
```

> AUDIT_LOG는 여러 엔터티를 대상으로 하므로 관계선을 그리지 않았다. 타입 이름과 PK·FK 표시는 `설계 제안`이다.

---

## 3. 외부 시스템 인터페이스

MVP의 자동 외부 연동은 0개다 (L313). 아래는 모두 사람이 시스템 밖에서 다루는 경계이며, 시스템은 이 경계를 넘어 데이터를 자동으로 보내거나 받지 않는다.

| IF ID | 외부 주체 | 방향 | 트리거 | 오가는 정보 | 시스템이 하는 일 | 시스템이 하지 않는 일 | 실패 처리 | PRD 출처 |
|---|---|---|---|---|---|---|---|---|
| IF-01 | 문자·메신저 (운영자 업무용) | 운영자 → 고객 | 의뢰 상태 변화 | "시스템에서 확인해 달라"는 요청만 | 고객 화면에 상태·판정 표시 | 메시지 발송, 발송 결과 수집. 판정 내용·사진을 메시지로 보내지 않음 | 운영자가 다른 수단으로 다시 알림 | FR-06 L230, L260 |
| IF-02 | 기존 메신저·폼 | 고객 ↔ 크리에이터·운영자 | 필요 시 | 보충 질문과 답 | 추가정보는 시스템 안(API-05·24)에서 받음 | 대화 저장, 질문 횟수 집계 | 해당 없음 | OOS-10 L329, L283 |
| IF-03 | 스프레드시트 | 운영자 | 일정·변경·평가 기록 | 의뢰 번호, 내용 | 의뢰 번호 제공 (운영자 목록) | 연동 | 해당 없음 | L314, L320, L334 |
| IF-04 | 배송 | 고객 → 크리에이터 → 고객 (실물) | 고객 동의 뒤 | 실물만 | 제출 전 책임 안내 표시 | 배송 정보 저장, 분실·파손 처리 | 고객·크리에이터 직접 해결 | L271, OOS-6 L325 |
| IF-05 | 결제 | — | — | — | 제작 진행 = 고객 동의로 기록 | 결제 처리 | — | OOS-11 L330 |
| IF-06 | 호스팅·사진 저장소 | 시스템 운영 기반 | 상시 | 시스템 전체 데이터 | 데이터 보호, 백업 대상 정의 | — | 호스팅 기본 오류 알림 (OBS-010) | L295, L297, L313 |
| IF-07 | 이메일 발송 서비스 | — | — | — | **MVP에서 쓰지 않음** | 새 의뢰 알림·초대·장애 알림 | — | L313, OOS-19 L338 |
| IF-08 | 오프라인 사례 동의서 | 사진 제공자 → 운영자 | 사례 수집·동의 철회 | 동의서 원본 (시스템에는 여부·일자만) | 동의 기록 없는 사례 거부 | 동의서 저장 | 철회 받은 날 안에 시드에서 제거 | FR-11 L235, L255 |
| — | 초대 링크 전달 | 제품 책임자 → 초대 대상 | 초대 생성 뒤 | 초대 링크 | 링크 생성 (API-27) | 링크 발송 | 제품 책임자가 다시 전달 | FR-07 L231 |

> 호스팅 업체와 사진 저장소 위치는 `[결정 필요]` (OQ-01). 국외 저장 여부는 법률 검토 Q14와 연결된다.

---

## 4. 핵심 API Request·Response·오류 계약

### 4-1. API 목록 (MVP)

경로와 메서드는 `설계 제안`이다. ID는 SRS v1.7 8-1과 같다. MVP 이후 API(API-14·21·25·30·31·32)는 넣지 않았다.

| ID | Method | 경로 | 요약 | 인증 | 요구사항 |
|---|---|---|---|---|---|
| API-01 | POST | `/photos` | 사진 업로드 (임시) | 고객 | INTAKE-002·004·007 |
| API-02 | POST | `/requests` | 의뢰 제출 | 고객 | INTAKE-001~003·007·008, PRESERVE-001, PRICE-004 |
| API-03 | GET | `/requests/{requestId}` | 의뢰 조회 (역할별 범위) | 고객·크리에이터·운영자 | INTAKE-005·006, JUDGE-007, PRICE-003, PRESERVE-009, STATUS-001, ADMIN-001, PRIV-001 |
| API-04 | PUT | `/requests/{requestId}/judgment` | 제작판정 저장·완료 | 해당 크리에이터 | JUDGE-001~005·008, STATE-003, ADMIN-004, PRESERVE-008 |
| API-05 | POST | `/requests/{requestId}/info-requests` | 추가정보 요청 | 해당 크리에이터 | JUDGE-006 |
| API-24 | POST | `/requests/{requestId}/additional-info` | 고객 추가정보 제출 | 고객 | INTAKE-010 |
| API-06 | PUT | `/requests/{requestId}/preservation-elements/{elementId}/verdict` | 요소별 보존 판정 | 해당 크리에이터 | PRESERVE-002~004·008, ADMIN-004 |
| API-07 | POST | `/requests/{requestId}/preservation-confirmation` | 고객 동의 | 고객 | PRESERVE-005·007 |
| API-08 | POST | `/requests/{requestId}/production-start` | 제작 시작 | 해당 크리에이터 | PRESERVE-006 |
| API-23 | POST | `/requests/{requestId}/production-complete` | 제작 완료 기록 | 해당 크리에이터 | STATE-004 |
| API-09 | POST | `/requests/{requestId}/price-changes` | 예상가격 변경 | 해당 크리에이터 | PRICE-003·004·008·009, PRESERVE-008 |
| API-19 | POST | `/requests/{requestId}/close-by-customer` | 고객 취소·진행 안 함 | 고객 | STATE-002 |
| API-20 | POST | `/requests/{requestId}/close-no-response` | 무응답 종료 | 승인된 운영자 | ADMIN-005 |
| API-10 | GET | `/menus` | 공개 메뉴 목록 | **없음** (비로그인) | PRICE-006, AUTH-001 |
| API-11 | GET | `/menus/{menuId}` | 메뉴 상세 | **없음** | PRICE-001 |
| API-16 | POST | `/menus` | 메뉴 등록 | 크리에이터 | PRICE-005 |
| API-17 | PATCH | `/menus/{menuId}` | 메뉴 수정 | 크리에이터 (본인) | PRICE-005 |
| API-12 | POST | `/menus/{menuId}/publish` | 메뉴 공개 | 크리에이터 (본인) | PRICE-002 |
| API-18 | POST | `/menus/{menuId}/unpublish` | 메뉴 비공개 | 크리에이터 (본인) | PRICE-007 |
| API-13 | GET | `/cases`, `/cases/{caseId}` | 사례 조회 | **없음** | CASE-001·002 |
| API-15 | GET | `/admin/requests` | 운영자 최소 의뢰 목록 | 승인된 운영자 | ADMIN-007 |
| API-26 | POST | `/signup` | 고객 가입 | 없음 | AUTH-002 |
| API-27 | POST | `/admin/invitations` | 초대 생성 (링크 반환) | 제품 책임자 | AUTH-003 |
| API-28 | POST | `/invitations/{token}/accept` | 초대 수락 | 없음 (토큰) | AUTH-003 |
| API-29 | DELETE | `/me` | 고객 탈퇴 | 고객 | AUTH-004 |
| API-22 | POST | `/admin/operators/{operatorId}/revoke` | 운영자 해제 | 제품 책임자 | ADMIN-009 |
| API-33 | POST | `/admin/accounts/{accountId}/deactivate`, `.../reactivate` | 고객·크리에이터 비활성화·재활성화 | 제품 책임자 | ADMIN-012 |

> 로그인·로그아웃 API는 SRS 8-1에 없다. 인증 방식이 정해지면(OQ-02) 함께 정한다.

### 4-2. 핵심 API 상세 계약

JSON 모양과 필드 이름은 `설계 제안`이다. 오류 코드는 5장과 같다.

#### API-01 사진 업로드

| 구분 | 내용 |
|---|---|
| Request | `multipart/form-data`: `file` (1장) |
| Response 201 | `{ "photoId": "p_123", "uploadedAt": "2026-10-24T10:00:00+09:00" }` |
| 오류 | `FILE_TOO_LARGE` (10MB 초과), `UNSUPPORTED_FILE_TYPE` (JPG·PNG·HEIC 아님), `UPLOAD_FAILED`, `AUTH_REQUIRED` |
| 규칙 | 업로드한 고객을 기록하고 의뢰에 연결하지 않은 상태로 둔다. 실패해도 작성 화면의 다른 입력값은 화면이 유지한다 (INTAKE-004) |

#### API-02 의뢰 제출

| 구분 | 내용 |
|---|---|
| Request | `{ "menuId", "photoIds": [1~10개], "material", "damage", "desiredResult", "size"(선택), "preservationElements": [{ "type", "locationDesc", "isRequired" }] (1개 이상), "privacyConsent": true, "consentNoticeVersion" }` |
| Response 201 | `{ "requestId", "status": "제작판정 대기", "displayStatus": "접수 완료·크리에이터 전달", "submittedAt" }` |
| 오류 | `VALIDATION_FAILED` + `missingFields` (필수 누락, 사진 0장·11장 이상, 보존 요소 0개), `PHOTO_NOT_FOUND` (없는 사진과 다른 고객의 사진을 구분하지 않음), `CONSENT_REQUIRED`, `NOT_FOUND` (비공개 메뉴), `SAVE_FAILED` (의뢰 미생성), `AUTH_REQUIRED` |
| 규칙 | 검증·저장·상태 설정은 한 처리 단위. 최초 표시가격을 메뉴에서 복사 |

#### API-03 의뢰 조회 (역할별 응답)

| 역할 | 응답에 포함 | 응답에서 제외 |
|---|---|---|
| 고객 본인 | 제출 내용, `displayStatus`, `closeReason`, 완료된 판정, 최초·현재 예상가격, 변경금액·사유, 요소별 보존 판정·변경 범위, 필수 요소 '불가' 강조 정보, 재동의 필요 여부 | 완료되지 않은 판정 |
| 해당 크리에이터 | 제출 항목 전체, 사진 | 고객 휴대폰 번호 (`first_confirmed_at`이 없으면). 한 번 공개된 뒤에는 계속 포함 |
| 승인된 운영자 | 사진·연락정보 포함 전체 | — |
| 그 밖 | — | `FORBIDDEN` (다른 고객) 또는 `FORBIDDEN_ROLE` |

> 해당 크리에이터의 첫 조회는 T2(검토 중) 전이와 `review_started_at` 기록을 일으킨다. 사진·연락정보 열람마다 감사 로그 1건.

#### API-04 제작판정 저장·완료

| 구분 | 내용 |
|---|---|
| Request | `{ "verdict": "제작 가능" \| "조건부 가능" \| "불가", "priceRange": { "min", "max" }, "conditions", "conditionalReason", "additionalConditions", "rejectionReason", "complete": true }` |
| Response 200 | `{ "status": "판정 완료" \| "종료", "closeReason": null \| "불가 판정", "photoInsufficient": true, "customerConfirmationInvalidated": false }` |
| 오류 | `JUDGMENT_INCOMPLETE` + `missingFields`, `VALIDATION_FAILED` (세 값 외, 하한 > 상한), `FORBIDDEN_ROLE` (운영자·다른 크리에이터), `INVALID_STATE` (제작 시작·종료 뒤) |

#### API-05 추가정보 요청 / API-24 고객 추가정보 제출

| API | Request | Response | 오류 |
|---|---|---|---|
| API-05 | `{ "content" }` | `{ "infoRequestId", "status": "추가정보 요청", "requestCount": 2 }` | `VALIDATION_FAILED` (내용 없음), `FORBIDDEN_ROLE`, `INVALID_STATE` |
| API-24 | `{ "photoIds": [0~10개], "text" }` | `{ "status": "검토 중" }` | `VALIDATION_FAILED` (둘 다 없음, 11장 이상), `PHOTO_NOT_FOUND`, `FORBIDDEN`, `INVALID_STATE` ('추가정보 요청' 아님) |

#### API-06 보존 판정 / API-09 예상가격 변경

| API | Request | Response | 오류 |
|---|---|---|---|
| API-06 | `{ "verdict": "보존 가능" \| "조건부 가능" \| "불가", "changeScope" }` | `{ "elementId", "verdict", "customerConfirmationInvalidated" }` | `CHANGE_SCOPE_REQUIRED`, `VALIDATION_FAILED`, `FORBIDDEN_ROLE`, `INVALID_STATE` |
| API-09 | `{ "newPrice": { "min", "max" } 또는 금액, "reason" }` | `{ "changeAmount": 10000, "initialDisplayPrice", "customerConfirmationInvalidated": true, "status": "판정 완료" }` | `PRICE_CHANGE_REASON_REQUIRED`, `FORBIDDEN_ROLE`, `INVALID_STATE` (판정 완료 전, 제작 시작 뒤) |

> 차이율은 API 응답에 넣지 않는다. KPI 분석 때 계산한다 (PRICE-009, OBS-005).

#### API-07 고객 동의 / API-08 제작 시작 / API-23 제작 완료

| API | Request | Response | 오류 |
|---|---|---|---|
| API-07 | `{ }` (현재 판정 내용에 동의) | `{ "confirmationId", "status": "고객 확인 완료", "confirmedAt" }` | `PRESERVATION_INCOMPLETE`, `FORBIDDEN`, `INVALID_STATE` ('판정 완료' 아님) |
| API-08 | `{ }` | `{ "status": "제작 시작", "productionStartedAt" }` | `PRESERVATION_INCOMPLETE`, `CUSTOMER_CONFIRMATION_REQUIRED` + 미충족 항목, `FORBIDDEN_ROLE` (운영자·고객·다른 크리에이터), `INVALID_STATE` |
| API-23 | `{ }` | `{ "status": "제작 완료", "productionCompletedAt" }` | `FORBIDDEN_ROLE`, `INVALID_STATE` ('제작 시작' 아님) |

#### API-12 메뉴 공개 / API-33 계정 비활성화 / API-22 운영자 해제

| API | Request | Response | 오류 |
|---|---|---|---|
| API-12 | `{ }` | `{ "menuId", "visibility": "공개" }` (이미 공개면 변경 없이 성공) | `MENU_PRICE_MISSING`, `EXTRA_COST_CONDITIONS_MISSING`, `VALIDATION_FAILED` (메뉴명·결과물 종류 누락) + `missingFields`, `FORBIDDEN_ROLE` |
| API-33 | `{ "reason"(선택) }` | `{ "accountId", "accountStatus": "비활성", "unpublishedMenus": 2 }` | `FORBIDDEN_ROLE` (제품 책임자 아님), `NOT_FOUND` |
| API-22 | `{ }` | `{ "operatorId", "isActive": false, "revokedAt" }` | `FORBIDDEN_ROLE`, `NOT_FOUND` |

---

## 5. 공통 오류 형식과 오류 코드

### 5-1. 공통 오류 형식 (`설계 제안`)

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "필수 항목을 확인해 주세요.",
    "missingFields": ["material", "desiredResult"]
  }
}
```

| 필드 | 규칙 | 근거 |
|---|---|---|
| code | 5-2 표의 코드 중 하나 | — |
| message | 사람이 읽는 문장. **고객 이메일·휴대폰·사진 경로 같은 개인정보를 넣지 않는다** | PRIV-001 |
| missingFields | 빠지거나 미충족인 항목을 한 번에 모두 담는다 (선택 필드) | INTAKE-002, JUDGE-005, PRICE-002, PRESERVE-006 |

### 5-2. 오류 코드 (MVP)

HTTP 상태는 `설계 제안`이다. 코드 이름은 SRS v1.7 8-2와 같다.

| 코드 | HTTP | 의미 | 주요 API | 요구사항 |
|---|---|---|---|---|
| AUTH_REQUIRED | 401 | 로그인하지 않음 (공개 조회 API-10·11·13 제외) | 보호된 API 전체 | AUTH-001 |
| FORBIDDEN | 403 | 본인 의뢰가 아님 | API-03·07·19·24 | INTAKE-006, PRIV-001 |
| FORBIDDEN_ROLE | 403 | 역할 권한 없음 (운영자의 판정, 다른 크리에이터, 제품 책임자 전용 기능) | API-04·05·06·08·09·12·16~18·20·22·23·27·33 | ADMIN-004·009·012, PRICE-005 |
| NOT_FOUND | 404 | 대상 없음 또는 볼 수 없음 (비공개 메뉴 포함) | 대부분 | PRICE-001 |
| PHOTO_NOT_FOUND | 404 | 사진이 없거나 다른 고객의 사진 (구분하지 않음) | API-02·24 | INTAKE-007 |
| VALIDATION_FAILED | 400 | 필수 누락, 허용되지 않은 값 | API-01·02·04·05·06·12·24·26 | INTAKE-002, JUDGE-001 |
| ACCOUNT_EXISTS | 409 | 이미 가입된 이메일 (중복 처리 정책은 OQ-02) | API-26 | AUTH-002 |
| INVITATION_INVALID | 410 | 이미 쓴 링크 또는 만료된 링크 | API-28 | AUTH-003 |
| WITHDRAWAL_BLOCKED | 409 | '제작 시작' 의뢰가 있어 탈퇴 불가 | API-29 | AUTH-004 |
| JUDGMENT_INCOMPLETE | 422 | 판정값별 필수 항목 누락 | API-04 | JUDGE-005 |
| CHANGE_SCOPE_REQUIRED | 422 | '조건부 가능' 보존 판정에 범위 없음 | API-06 | PRESERVE-004 |
| PRICE_CHANGE_REASON_REQUIRED | 422 | 가격 변경 사유 없음 | API-09 | PRICE-008 |
| MENU_PRICE_MISSING | 422 | 가격 없음 (공개 시, 또는 공개 중 가격 비우기) | API-12·17 | PRICE-002·005 |
| EXTRA_COST_CONDITIONS_MISSING | 422 | 추가비용 조건도 '추가비용 없음'도 없음 | API-12 | PRICE-002 |
| PRESERVATION_INCOMPLETE | 409 | 미판정 필수 보존 요소 있음 | API-07·08 | PRESERVE-005·006 |
| CUSTOMER_CONFIRMATION_REQUIRED | 409 | 유효한 고객 동의 없음 (동의 전 또는 무효) | API-08 | PRESERVE-006·008 |
| INVALID_STATE | 409 | 현재 상태에서 허용되지 않는 동작 | API-04~09·19·20·23·24 | STATE-001 |
| CONSENT_REQUIRED | 422 | 개인정보 동의 없음 | API-02 | INTAKE-008 |
| FILE_TOO_LARGE | 413 | 사진 10MB 초과 | API-01 | INTAKE-002 |
| UNSUPPORTED_FILE_TYPE | 415 | JPG·PNG·HEIC 아님 | API-01 | INTAKE-002 |
| UPLOAD_FAILED | 500 | 사진 저장 실패 | API-01 | INTAKE-004 |
| SAVE_FAILED | 500 | 의뢰 저장 실패 (의뢰 미생성) | API-02 | INTAKE-001, AVAIL-001 |
| INTERNAL_ERROR | 500 | 그 밖의 서버 오류 | 전체 | — |

> `SUBMISSION_LIMIT_EXCEEDED`(하루 제출 제한)는 MVP 이후라 넣지 않았다. 표의 코드는 MVP 23개다.

---

## 6. Mermaid Sequence Diagram

### 6-1. 의뢰 제출과 시스템 밖 흐름 (원래: 항공 외부 이동)

시스템 경계를 넘는 부분(운영자 알림, 원본 발송)은 시스템이 관여하지 않음을 보여준다.

```mermaid
sequenceDiagram
    actor C as 고객
    participant UI as 고객 화면
    participant API as RE:LOOP API
    participant DB as 저장소
    actor OP as 운영자
    participant MSG as 문자·메신저 (시스템 밖)

    C->>UI: 공개 메뉴 선택 (비로그인 조회 가능)
    C->>UI: 로그인 후 사진 선택
    UI->>API: API-01 사진 업로드
    alt 업로드 실패
        API-->>UI: UPLOAD_FAILED
        UI-->>C: 실패 안내, 다른 입력값 유지
        C->>UI: 사진만 다시 선택
        UI->>API: API-01 재업로드
    end
    API->>DB: 미연결 사진 저장 (업로드한 고객 기록)
    API-->>UI: photoId
    C->>UI: 의류정보·보존 요소 입력, 동의
    UI->>API: API-02 의뢰 제출
    API->>API: 필수 항목·사진 소유·동의 검증
    alt 검증 실패
        API-->>UI: VALIDATION_FAILED 또는 PHOTO_NOT_FOUND 또는 CONSENT_REQUIRED
        UI-->>C: 문제 항목 모두 표시
    else 저장 실패
        API->>DB: 저장 시도
        DB-->>API: 실패
        API-->>UI: SAVE_FAILED (의뢰 없음)
    else 정상
        API->>DB: 의뢰 저장, 상태 제작판정 대기, 최초 표시가격 복사
        API-->>UI: requestId, 접수 완료·크리에이터 전달
    end
    Note over OP,MSG: 시스템 밖 흐름. 시스템은 발송과 결과를 알지 못한다
    OP->>API: API-15 최소 목록 확인 (하루 2회)
    OP->>MSG: 시스템에서 확인해 달라는 요청만 보냄
    MSG-->>C: 확인 요청
```

### 6-2. 제작판정과 추가정보 요청 (원래: 동행 참가 요청)

```mermaid
sequenceDiagram
    actor CR as 해당 크리에이터
    actor C as 고객
    actor OP as 운영자
    participant API as RE:LOOP API
    participant DB as 저장소

    CR->>API: API-03 의뢰 첫 열람
    API->>DB: 상태 검토 중, 검토 시작 시각, 감사 로그
    API-->>CR: 제출 항목 (휴대폰 번호 제외)
    opt 사진만으로 판단할 수 없음
        CR->>API: API-05 추가정보 요청
        API->>DB: 요청 기록, 상태 추가정보 요청, 사진만으로 판단 불가 표시
        alt 고객 응답
            C->>API: API-24 사진·설명 제출
            API->>DB: 응답 기록, 상태 검토 중
        else 응답 없음
            OP->>API: API-20 무응답 종료
            API->>DB: 상태 종료, 사유 무응답
            API-->>OP: 종료 완료
        end
    end
    CR->>API: API-04 판정 완료 요청
    alt 필수 항목 누락
        API-->>CR: JUDGMENT_INCOMPLETE와 빈 항목
    else 운영자가 판정 시도
        OP->>API: API-04 판정 입력
        API-->>OP: FORBIDDEN_ROLE
    else 불가 판정
        API->>DB: 판정 저장, 상태 종료, 사유 불가 판정
        API-->>CR: 종료
    else 가능 또는 조건부 가능
        API->>DB: 판정 저장, 상태 판정 완료
        API-->>CR: 판정 완료
    end
    C->>API: API-03 본인 의뢰 조회
    API-->>C: 결과 전달 표시, 판정·가격 범위·조건
```

### 6-3. 계정 비활성화와 운영자 해제 (원래: 신고와 차단)

RE:LOOP PRD에는 신고 기능이 없다. 차단에 해당하는 것은 제품 책임자의 계정 비활성화와 운영자 해제다 (FR-07 L231).

```mermaid
sequenceDiagram
    actor PO as 제품 책임자
    participant API as RE:LOOP API
    participant DB as 저장소
    actor CR as 크리에이터
    actor OP as 운영자
    actor C as 고객

    PO->>API: API-33 크리에이터 비활성화
    alt 요청자가 제품 책임자가 아님
        API-->>PO: FORBIDDEN_ROLE
    else 대상 없음
        API-->>PO: NOT_FOUND
    else 정상
        API->>DB: 계정 비활성, 공개 메뉴 모두 비공개, 감사 로그
        API-->>PO: 비활성 처리, 비공개된 메뉴 수
    end
    CR->>API: 다음 요청
    API-->>CR: 거부 (비활성 계정)
    Note over PO,C: 진행 중 의뢰 상태는 바꾸지 않는다. 운영자가 고객에게 연락해 처리한다 (시스템 밖)
    OP->>C: 진행 중 의뢰 안내 (문자·메신저)
    PO->>API: API-33 재활성화
    API->>DB: 계정 활성, 메뉴는 비공개 그대로
    PO->>API: API-22 운영자 해제
    API->>DB: 운영자 해제, 감사 로그
    OP->>API: API-15 목록 열람
    API-->>OP: 거부 (해제된 운영자)
```

### 6-4. 판정·가격 갱신과 동의 무효화 (원래: 안전정보 갱신)

동의 뒤 판정 정보가 갱신되면 동의가 무효가 되고, 다시 동의해야 제작을 시작할 수 있다.

```mermaid
sequenceDiagram
    actor C as 고객
    actor CR as 해당 크리에이터
    participant API as RE:LOOP API
    participant DB as 저장소

    C->>API: API-07 동의
    alt 미판정 필수 요소 있음
        API-->>C: PRESERVATION_INCOMPLETE
    else 정상
        API->>DB: 동의 기록 (판정·가격·요소별 판정 복사), 상태 고객 확인 완료, 감사 로그
        API-->>C: 고객 확인 완료
    end
    Note over CR,API: 휴대폰 번호는 고객 확인 완료에 처음 도달한 뒤부터 크리에이터에게 보인다
    CR->>API: API-09 예상가격 변경 (사유 포함)
    alt 사유 없음
        API-->>CR: PRICE_CHANGE_REASON_REQUIRED
    else 정상
        API->>DB: 변경 기록, 변경금액 계산, 동의 무효, 상태 판정 완료, 감사 로그
        API-->>CR: customerConfirmationInvalidated true
    end
    CR->>API: API-08 제작 시작
    API-->>CR: CUSTOMER_CONFIRMATION_REQUIRED
    C->>API: API-03 조회
    API-->>C: 변경금액·사유, 다시 동의 필요
    alt 고객이 다시 동의
        C->>API: API-07 동의
        API->>DB: 새 동의 기록, 상태 고객 확인 완료
        CR->>API: API-08 제작 시작
        API->>DB: 상태 제작 시작, 최종 확정가격 기록
        API-->>CR: 제작 시작
    else 고객이 진행 안 함
        C->>API: API-19 종료
        API->>DB: 상태 종료, 사유 진행 안 함
    end
```

### 6-5. 월 1회 보존 기간 삭제 (추가)

```mermaid
sequenceDiagram
    actor OP as 운영자
    participant JOB as 삭제 스크립트
    participant DB as 저장소
    participant ST as 사진 저장소

    OP->>JOB: 월 1회 실행
    JOB->>DB: 보존 시작점이 6개월 지난 의뢰 조회
    Note over JOB,DB: 시작점 = 종료 시각, 제작 완료 시각, 또는 제작 시작 후 90일
    loop 대상 의뢰마다
        JOB->>ST: 의뢰·추가정보 사진 삭제
        JOB->>DB: 의뢰 개인정보 삭제, 판정·동의·KPI 기록 비식별 처리
    end
    JOB->>DB: 기록 후 1년 지난 감사 로그 삭제
    alt 실행 실패
        JOB-->>OP: 실패 (호스팅 기본 오류 알림 또는 로그)
        OP->>JOB: 다시 실행
    else 정상
        JOB-->>OP: 삭제 건수
    end
```

> 미연결 임시 사진 정리(하루 1회)는 같은 구조라 따로 그리지 않았다. 감사 로그 삭제를 같은 실행에 묶는 것은 `설계 제안`이다.

---

## 7. 데이터 보존·삭제·비저장 정책

### 7-1. 보존·삭제

| 데이터 | 보존 기간 | 삭제·처리 방법 | 실행 | 근거 | 미정 |
|---|---|---|---|---|---|
| 의뢰의 사진(추가정보 사진 포함)·의류정보·고객 연락정보 | 보존 시작점부터 6개월 | 삭제 | 월 1회 (최대 약 1개월 늦어짐) | PRIV-002, L299 | 법률 검토 OQ-06 |
| 판정·동의·가격 변경·KPI 기록 | 6개월 뒤에도 남김 | 개인을 알아볼 수 없게 변환 | 월 1회 | PRIV-002, L299 | 비식별 기록의 보관 기간 OQ-07 |
| 보존 시작점 | — | 종료 시각, 제작 완료 시각, 완료 기록이 없으면 제작 시작 후 90일 | — | L234, L299 | — |
| 미연결 임시 사진 | 업로드 후 24시간 | 삭제 | 하루 1회 (최대 약 48시간) | PRIV-003, L240·L299 | — |
| 고객 계정 이메일·휴대폰 | 탈퇴 시까지 | 즉시 삭제. 남는 기록의 고객 식별자는 비식별 값 | 탈퇴 시 | AUTH-004, L231·L299 | — |
| 감사 로그 | 기록 후 1년 | 삭제 (고치기·임의 삭제 불가) | 월 1회 (`설계 제안`) | SEC-004, L300 | 법률 검토 OQ-06 |
| 백업 | 30일 | 보관 기간이 지나면 폐기. 삭제된 개인정보가 최대 30일 남음 | 매일 백업 | AVAIL-003, L297 | 고지 필요 여부 (법률 검토 Q9) OQ-06 |
| 사례 카드 | 동의 철회 전까지 | 철회를 받은 날 안에 시드 데이터에서 내리고 사진 삭제 | 철회 시 | ADMIN-006, L235·L255 | — |
| 운영자·크리에이터 계정, 초대 기록 | `[결정 필요]` | — | — | — | OQ-04 |
| 비활성 계정 | 비활성 중에도 유지 | 개인정보 삭제는 위 규칙 그대로 | — | ADMIN-012, L231 | — |

### 7-2. 저장하지 않는 데이터

| 데이터 | 이유 | 근거 |
|---|---|---|
| 비밀번호 평문 | 해시만 저장 | SEC-002, L294 |
| 결제·배송 정보 | 범위 밖, 시스템 밖 | OOS-6·11 |
| 외부 메신저·폼 대화, 외부 질문 횟수 | 범위 밖, KPI 미집계 | OOS-10, L283 |
| 제작 일정 | 범위 밖 | OOS-1 |
| 사례 동의서 원본 | 오프라인 보관 | FR-11 L235 |
| AI 진단·자동 견적 결과 | 기능 없음 | §6-8 L310 |
| 감사 로그의 사진·연락처 원문 | 열람 사실만 기록 (`설계 제안`) | SEC-004 |
| 오류 메시지 속 개인정보 | 오류 응답에 넣지 않음 | 5-1 |

### 7-3. 외부로 보내지 않는 데이터

| 데이터 | 규칙 | 근거 |
|---|---|---|
| 판정 내용·사진·가격 | 운영자 문자·메신저에 넣지 않는다. 고객은 시스템 화면에서 본다 | L230, L260 |
| 고객 휴대폰 번호 | 동의 전에는 크리에이터에게도 보내지 않는다 | PRIV-001, L298 |
| 크리에이터 연락처·주소 | 고객에게 보여주지 않는다 (PRD 본문에는 없음, SRS D-49) | OQ-25 |

---

## 8. Open Questions

요구사항 문서 v0.3의 OQ 번호를 이어 쓴다. 이 섹션에 영향을 주는 것만 적었다.

| ID | 질문 | 영향 | 출처 | 출시 차단 |
|---|---|---|---|---|
| OQ-01 | 호스팅 업체·사진 저장소 위치(국외 여부) | IF-06, 7-1 백업 | scope OQ-01, 법률 검토 Q14 | 아니오 (설계) |
| OQ-02 | 인증 방식과 로그인 API, 비밀번호 규칙, 이메일 중복 처리 | 4-1, ACCOUNT_EXISTS | scope OQ-02 | 아니오 (설계) |
| OQ-03 | 제품 책임자 계정 표현 (별도 역할인지, 운영자와 같은 계정일 수 있는지) | E-03, ER | scope OQ-03 | 아니오 |
| OQ-04 | 초대 링크 유효기간, 운영자·크리에이터 계정과 초대 기록의 보관 기간 | E-15, 7-1 | scope OQ-04 | 아니오 |
| OQ-06 | 법률 검토: 6개월·1년·백업 30일, 연락처 공개 시점, 동의문 | 7장, API-03 | L392 | **예** |
| OQ-07 | 비식별 기록의 보관 기간과 비식별 방법 | 7-1 | scope OQ-07, 법률 검토 Q11 | 법률 검토와 함께 |
| OQ-17 | 상태별 허용 동작 세부 표 | 1-3, INVALID_STATE | 요구사항 OQ-17 | 아니오 |
| OQ-24 | 완성품 평가 수집 방법 (시스템인지 스프레드시트인지) | 1-4, OBS-009 | 요구사항 OQ-24 | 아니오 |
| OQ-25 | 크리에이터 프로필 항목(활동명·소개)과 크리에이터 연락처 비노출 규칙을 PRD에 넣을지 (PRD는 D-49만 인용) | E-02, 7-3 | 분석 5-13·7-2-12 | 아니오 |
| OQ-26 | `first_confirmed_at`을 의뢰에 따로 둘지, 첫 동의 기록(E-13)으로 판단할지 | E-04, API-03 | 설계 제안 | 아니오 (설계) |
| OQ-27 | 사진 저장소 직접 링크 접근을 어떻게 막을지 (서명된 임시 링크 등) | IF-06, PRIV-001 | 설계 제안 | 아니오 (설계) |
| OQ-28 | 감사 로그 기록이 실패했을 때 업무 처리를 막을지 | E-14, SEC-004 | 분석 8-13 | 아니오 (설계) |
| OQ-29 | 하루 1회 임시 사진 정리와 월 1회 삭제의 실행 방식 (자동 스케줄인지 수동 실행인지) | 6-5, 7-1 | L299 ("하루 1회", "월 1회 실행"만 있음) | 아니오 (설계) |
