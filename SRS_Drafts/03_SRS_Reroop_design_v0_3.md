# RE:LOOP 소프트웨어 요구사항 명세서 (SRS) — 데이터·인터페이스편 v0.3

> 범위편 v0.1과 요구사항편 v0.2를 바탕으로 데이터 엔터티, 외부 인터페이스, API 요구사항, 오류 체계, 핵심 시퀀스를 정리한 문서다.
> 데이터베이스와 프레임워크가 정해지지 않았으므로 **논리 데이터 요구사항**만 쓴다. 특정 기술이 필요한 내용은 7장 `설계 제안`으로 분리했다.

---

## 0. 문서 정보

| 항목 | 내용 |
|---|---|
| 문서명 | RE:LOOP SRS — 데이터·인터페이스편 |
| 파일 | `SRS_Drafts/03_SRS_Reroop_design_v0_3.md` |
| 버전 | v0.3 (초안) |
| 작성일 | 2026-10-17 |
| 입력 문서 | `reroop_prd.md`, `SRS_Drafts/00_PRD_분석.md`, `SRS_Drafts/01_SRS_Reroop_scope_v0_1.md`, `SRS_Drafts/02_SRS_Reroop_requirements_v0_2.md` |
| 작성자·팀 | `[결정 필요]` (PRD L6 비어 있음) |

### 0-1. 작성 지시를 RE:LOOP에 맞춘 내용

받은 작성 지시에는 여행 서비스용 파일명과 시퀀스(항공·호텔·동행·안전정보)가 들어 있었다. 아래처럼 RE:LOOP에 맞춰 적용했다.

| 원래 지시 | RE:LOOP 적용 | 이유 |
|---|---|---|
| 입력 `00_PRD_Travel_v1.md` | `reroop_prd.md` (+ `00_PRD_분석.md`) | 실제 PRD 파일 |
| 입력 `01_SRS_Travel_scope_v0_1.md`, `02_SRS_Travel_requirements_v0_2.md` | `01_SRS_Reroop_scope_v0_1.md`, `02_SRS_Reroop_requirements_v0_2.md` | 실제 파일명 |
| 출력 `03_SRS_Travel_design_v0_3.md` | `03_SRS_Reroop_design_v0_3.md` | 파일명 체계 통일 |
| "항공·호텔 입력값을 영속 엔터티로 만들지 않는다" | **"PRD 범위 밖이거나 정의되지 않은 영역의 데이터(결제, 배송, 제작 일정, 채팅)를 영속 엔터티로 만들지 않는다"** (1-1절) | 원래 원칙의 취지(범위 밖 데이터를 시스템에 쌓지 않음)를 RE:LOOP의 Out of Scope에 적용 |
| 시퀀스 "항공 외부 이동" | **S1 의뢰 제출** (사용자가 시작하는 핵심 진입 흐름) | RE:LOOP의 첫 핵심 흐름 |
| 시퀀스 "동행 참가 요청·승인" | **S2 제작판정** (요청 → 크리에이터 판정 → 고객 확인) | 요청·응답·승인 구조가 같음 |
| 시퀀스 "사용자 신고·차단" | **S3 보존 합의와 제작 시작 차단** | 조건 미충족 시 진행을 막는 통제 흐름 |
| 시퀀스 "안전정보 게시·갱신" | **S4 메뉴 공개와 예상가격 변경**, **S5 사례 카드 등록** | 고객에게 공개되는 정보의 게시·갱신 흐름 |
| "PRD에 없는 외부 서비스 추가 금지" | 그대로 적용. PRD에 나오는 외부 주체(v0.1 EXT-01~07)만 다룸 | — |

### 0-2. 표기 규칙

- `REQ-...`: v0.2 요구사항 ID / `OQ-xx`: Open Question / `EXT-xx`: v0.1 외부 주체 ID
- `[결정 필요]`: PRD와 이전 문서에서 정해지지 않은 사항
- 필수 여부: `필수` / `선택` / `조건부`(조건 명시) / `[결정 필요]`
- 형식은 논리 형식이다: `식별자`, `문자열`, `긴 문자열`, `정수`, `금액`, `불리언`, `날짜시각`, `열거형`, `파일 참조`

---

## 1. 핵심 데이터 엔터티

### 1-1. 데이터 원칙

| ID | 원칙 | 출처 |
|---|---|---|
| DP-01 | 논리 데이터 요구사항만 정한다. 저장 기술, 테이블 구조, 키 생성 방식은 정하지 않는다. | 작성 원칙, v0.1 CON-10 |
| DP-02 | 결제 정보, 배송 주소·송장, 제작 일정·지연, 채팅 메시지는 **영속 엔터티로 만들지 않는다.** 이 영역은 Out of Scope이거나 범위가 정해지지 않았다. | OOS-1·6·10, v0.1 SC-OUT-01·06·10, OQ-02 |
| DP-03 | 고객 의류 사진과 연락정보는 승인된 운영자와 해당 크리에이터만 볼 수 있다. | §6-7 L265, REQ-NFR-PRIV-001 |
| DP-04 | 최초 표시가격은 덮어쓰지 않는다. | REQ-FUNC-PRICE-004 |
| DP-05 | 보존·삭제 기간은 PRD에 없으므로 모든 엔터티에서 `[결정 필요]`(OQ-15)로 둔다. 이 문서에서 기간 수치를 정하지 않는다. | 00 분석 7-14 |

### 1-2. 엔터티 목록

| ID | 엔터티 | 설명 | 출처 |
|---|---|---|---|
| E-01 | 고객 (Customer) | 의뢰를 제출하는 사용자 | v0.1 SH-01 |
| E-02 | 크리에이터 (Creator) | 판정과 제작을 맡는 공급자 | v0.1 SH-02 |
| E-03 | 운영자 (Operator) | 승인된 플랫폼 운영자 | v0.1 SH-03, §6-7 L265 |
| E-04 | 의뢰 (Request) | 의류정보 제출 1건 | REQ-FUNC-INTAKE-001 |
| E-05 | 의류정보 (GarmentInfo) | 의뢰에 담긴 텍스트 정보 | FR-01 |
| E-06 | 의류 사진 (GarmentPhoto) | 의뢰에 첨부된 사진 | FR-01 |
| E-07 | 제작판정 (Judgment) | 크리에이터의 가능/조건부/불가 판정 | FR-02 |
| E-08 | 추가정보 요청 (InfoRequest) | 판정을 위한 보충 요청 | REQ-FUNC-JUDGE-006 |
| E-09 | 보존 요소 (PreservationElement) | 고객이 지정한 보존 요소와 요소별 판정 | FR-04 |
| E-10 | 리디자인 메뉴 (Menu) | 크리에이터의 제작 메뉴와 가격 | FR-03 |
| E-11 | 가격 변경 기록 (PriceChange) | 예상가격 변경 이력 | REQ-FUNC-PRICE-003·004 |
| E-12 | 사례 카드 (CaseCard) | Before–After 사례 (Should) | FR-05 |

> **엔터티로 만들지 않은 것:** 운영자 수동 안내 기록(ADMIN-003)은 시스템 밖(문자·메신저, 스프레드시트)에서 이뤄진다. 시스템에 남길지는 OQ-43이다.

### 1-3. 엔터티 상세

#### E-01 고객 (Customer)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| customer_id | 식별자 | 필수 | 고객 식별자 | REQ-FUNC-INTAKE-006 |
| contact_info | 문자열 | 필수 | 연락정보. 종류(전화, 이메일, 메신저 ID)는 `[결정 필요]` | §6-7 L265, OQ-39 |
| credential | — | `[결정 필요]` | 계정·비밀번호를 둘지 자체가 미정. 둔다면 평문 저장 금지 | REQ-NFR-SEC-002, OQ-14 |
| created_at | 날짜시각 | 필수 | 생성 시각 | 설계 기본 |

- **관계:** 고객 1 — 의뢰 0..N
- **상태:** `[결정 필요]` (OQ-14)
- **보존·삭제:** `[결정 필요]` (OQ-15). 연락정보 접근은 DP-03을 따름

#### E-02 크리에이터 (Creator)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| creator_id | 식별자 | 필수 | 크리에이터 식별자 | REQ-FUNC-INTAKE-005 |
| 표시용 정보(이름 등) | 문자열 | `[결정 필요]` | 고객에게 보여줄 정보. PRD에 정의 없음 | OQ-40 |
| credential | — | `[결정 필요]` | 계정 여부 미정 | OQ-14 |

- **관계:** 크리에이터 1 — 메뉴 0..N / 크리에이터 — 의뢰 (카디널리티 `[결정 필요]`, OQ-01)
- **상태:** `[결정 필요]` (참여 승인 여부 등 PRD에 없음)
- **보존·삭제:** `[결정 필요]` (OQ-15)

#### E-03 운영자 (Operator)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| operator_id | 식별자 | 필수 | 운영자 식별자 | REQ-FUNC-ADMIN-001 |
| is_approved | 불리언 | 필수 | 승인 여부. 승인되지 않은 운영자는 의뢰를 열람할 수 없음 | §6-7 L265, REQ-FUNC-ADMIN-001 |
| approved_at / approved_by | 날짜시각 / 식별자 | `[결정 필요]` | 승인 주체와 절차 미정 | OQ-13 |

- **관계:** 운영자 1 — 사례 카드 0..N (등록자)
- **상태:** 미승인 / 승인 (§6-7 "승인된 운영자"에서 도출). 승인 해제는 `[결정 필요]`
- **보존·삭제:** `[결정 필요]`

#### E-04 의뢰 (Request)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| request_id | 식별자 | 필수 | 의뢰 식별자 | M1-N1 |
| customer_id | 식별자 | 필수 | 제출 고객 | REQ-FUNC-INTAKE-006 |
| creator_id | 식별자 | `[결정 필요]` | 해당 크리에이터. 1명/여러 명, 배정 시점 미정 | OQ-01 |
| menu_id | 식별자 | `[결정 필요]` | 대상 메뉴. 의뢰와 메뉴의 연결 방식 미정 | OQ-01, 00 분석 9-25 |
| status | 열거형 | 필수 | 의뢰 상태 (아래 상태 표) | M1-N1, FR-06, OQ-26 |
| submitted_at | 날짜시각 | 필수 | 제출 시각 | REQ-NFR-OBS-001 |
| review_started_at | 날짜시각 | 조건부 (검토 시작 시) | 검토 시작 시각. '검토 시작' 이벤트 정의는 `[결정 필요]` | REQ-NFR-OBS-008, OQ-10 |
| additional_question_count | 정수 | 필수 (기본값 0) | 추가 질문 횟수. 시스템 밖 질문 집계 방법 미정 | REQ-NFR-OBS-003, OQ-12 |
| photo_insufficient | 불리언 | 필수 (기본값 거짓) | 사진만으로 판단할 수 없었는지 | REQ-NFR-OBS-004 |
| initial_display_price | 금액 또는 금액 범위 | 조건부 (판정 완료 시) | 최초 표시가격. 메뉴 가격인지 판정 가격인지 미정 | REQ-FUNC-PRICE-004, OQ-11 |
| customer_confirmed_at | 날짜시각 | 조건부 (고객 확인 시) | 보존 조건 고객 확인 시각 | REQ-FUNC-PRESERVE-005 |
| production_started_at | 날짜시각 | 조건부 (제작 시작 시) | 제작 시작 처리 시각. 처리 주체 미정 | REQ-FUNC-PRESERVE-006, OQ-04 |
| proceeded_to_production | 불리언 | 조건부 | 사전조건 확정 후 제작 진행 여부. 판단 시점 미정 | REQ-NFR-OBS-007, OQ-02, OQ-18 |

**의뢰 상태 (status)**

PRD에 나오는 상태만 적었다. 전체 목록과 전이 규칙은 OQ-26에서 정한다.

| 상태 값 | PRD 근거 | 확정된 전이 | 미정 |
|---|---|---|---|
| 제작판정 대기 | M1-N1 | 정상 제출 → 제작판정 대기 | FR-06의 세 상태와의 관계 |
| 접수 완료 | FR-06 상세 L233 | — | `[결정 필요]` |
| 크리에이터 전달 | FR-06 상세 L233 | — | `[결정 필요]` |
| 검토 중 | FR-06 상세 L233 | — | `[결정 필요]` |
| 추가정보 요청 | FR-02 상세 L218 | — | 상태인지 판정값인지 (OQ-05) |
| 판정 완료 | M2-F1 ("최종 판정을 완료") | 판정 필수 항목 충족 → 판정 완료 | — |
| 제작 시작 | M4-F1 | 필수 보존 요소 전부 판정 + 고객 확인 → 제작 시작 | 처리 주체 (OQ-04) |
| 취소 / 종료 | PRD 근거 없음 | — | OQ-25, OQ-26 |

- **관계:** 고객 1 — 의뢰 N / 의뢰 1 — 의류정보 1 / 의뢰 1 — 사진 N / 의뢰 1 — 제작판정 0..1 / 의뢰 1 — 추가정보 요청 0..N / 의뢰 1 — 보존 요소 0..N / 의뢰 1 — 가격 변경 0..N
- **보존·삭제:** `[결정 필요]` (OQ-15). 취소·종료된 의뢰의 처리도 미정 (OQ-25, OQ-26)

#### E-05 의류정보 (GarmentInfo)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| request_id | 식별자 | 필수 | 소속 의뢰 (1:1) | M1-N1 |
| material | 문자열 | `[결정 필요]` | 소재 | FR-01, OQ-07 |
| damage_condition | 긴 문자열 | `[결정 필요]` | 손상 상태 | FR-01, OQ-07 |
| preservation_request | 긴 문자열 | `[결정 필요]` | 보존 요청 부위. E-09와 같은 입력인지 미정 | FR-01, REQ-FUNC-PRESERVE-001, OQ-07 |
| desired_result | 긴 문자열 | `[결정 필요]` | 희망 결과물 | FR-01, OQ-07 |
| size | 문자열 | `[결정 필요]` | 크기. 단계3에만 있고 FR-01에는 없음 | L66, OQ-07 |

> M1-N1은 다섯 항목을 "필수항목"으로 묶어 말하지만 FR-01 상세(L213)는 필수/선택 기준을 확인 필요로 둔다. 그래서 필수 여부를 모두 `[결정 필요]`로 표시했다.

- **상태:** 없음 (의뢰 상태를 따름)
- **보존·삭제:** `[결정 필요]` (OQ-15). 제출 후 수정은 OQ-24

#### E-06 의류 사진 (GarmentPhoto)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| photo_id | 식별자 | 필수 | 사진 식별자 | FR-01 |
| request_id | 식별자 | 조건부 (제출 후 필수) | 소속 의뢰. 제출 전 임시 업로드를 허용할지는 설계 제안 DS-03 | REQ-FUNC-INTAKE-004 |
| file_ref | 파일 참조 | 필수 | 저장된 파일 위치 | FR-01 |
| photo_type | 열거형 | `[결정 필요]` | 옷 전체 / 소재 라벨 / 손상 부위 등. 단계3에만 언급 | L66, OQ-07 |
| uploaded_at | 날짜시각 | 필수 | 업로드 시각 | 설계 기본 |

- **관계:** 의뢰 1 — 사진 N (최소 장수 `[결정 필요]`, OQ-07)
- **상태:** `[결정 필요]` (임시 / 의뢰에 연결됨 — DS-03을 채택할 경우)
- **보존·삭제:** `[결정 필요]` (OQ-15). 파일 형식·용량 제한은 OQ-38

#### E-07 제작판정 (Judgment)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| judgment_id | 식별자 | 필수 | 판정 식별자 | FR-02 |
| request_id | 식별자 | 필수 | 대상 의뢰 | FR-02 |
| creator_id | 식별자 | 필수 | 판정한 크리에이터. 운영자는 판정할 수 없음 | REQ-FUNC-ADMIN-004 |
| verdict | 열거형 | 필수 | `제작 가능` / `조건부 가능` / `불가` | REQ-FUNC-JUDGE-001 |
| estimated_price_range | 금액 범위 | 조건부 (가능·조건부일 때 필수) | 예상가격 범위. 하한·상한 형식 여부 미정 | REQ-FUNC-JUDGE-002·003 |
| applicable_conditions | 긴 문자열 | 조건부 (가능일 때 필수) | 적용조건 | M2-N1 |
| conditional_reason | 긴 문자열 | 조건부 (조건부일 때 필수) | 조건부 사유 | M2-N2 |
| additional_conditions | 긴 문자열 | 조건부 (조건부일 때 필수) | 추가조건 | M2-N2 |
| rejection_reason | 긴 문자열 | `[결정 필요]` | 불가 사유 | OQ-05 |
| is_completed | 불리언 | 필수 | 판정 완료 여부 | REQ-FUNC-JUDGE-005 |
| completed_at | 날짜시각 | 조건부 (완료 시) | 판정 완료 시각 | REQ-NFR-OBS-002 |

- **관계:** 의뢰 1 — 제작판정 0..1 (완료 후 수정·재판정 시 이력을 둘지는 OQ-27)
- **상태:** 작성 중 / 완료
- **보존·삭제:** `[결정 필요]` (OQ-15)

#### E-08 추가정보 요청 (InfoRequest)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| info_request_id | 식별자 | 필수 | 요청 식별자 | REQ-FUNC-JUDGE-006 |
| request_id | 식별자 | 필수 | 대상 의뢰 | REQ-FUNC-JUDGE-006 |
| creator_id | 식별자 | 필수 | 요청한 크리에이터 | REQ-FUNC-JUDGE-006 |
| content | 긴 문자열 | 필수 | 요청 내용 | REQ-FUNC-JUDGE-006 |
| requested_at | 날짜시각 | 필수 | 요청 시각 | REQ-NFR-OBS-003 |
| response | — | `[결정 필요]` | 고객 응답을 시스템에 받을지 미정 | OQ-35 |

- **관계:** 의뢰 1 — 추가정보 요청 0..N
- **상태:** `[결정 필요]` (응답 대기 / 응답 완료 / 기한 만료 — OQ-26, OQ-35)
- **보존·삭제:** `[결정 필요]` (OQ-15)

#### E-09 보존 요소 (PreservationElement)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| element_id | 식별자 | 필수 | 요소 식별자 | FR-04 |
| request_id | 식별자 | 필수 | 소속 의뢰 | FR-04 |
| element_type | 열거형 또는 문자열 | 필수 | 로고 / 프린트 / 포켓 / 패턴 / 기타. 고정 목록 여부 미정 | M4-N1, FR-04 상세, OQ-08 |
| description | 긴 문자열 | `[결정 필요]` | 위치·설명 | FR-01 "보존 요청 부위" |
| is_mandatory | 불리언 | 필수 | 필수 보존 요소 여부 | M4-N1 |
| preservation_verdict | 열거형 | 조건부 (판정 후 필수) | `보존 가능` / `조건부 가능` / `불가`. 판정 전에는 비어 있음 | REQ-FUNC-PRESERVE-002 |
| change_scope | 긴 문자열 | 조건부 (조건부일 때 필수) | 변경 가능 범위 또는 조건 | REQ-FUNC-PRESERVE-004 |
| judged_by | 식별자 | 조건부 (판정 후 필수) | 판정한 크리에이터 | REQ-FUNC-ADMIN-004 |
| judged_at | 날짜시각 | 조건부 (판정 후 필수) | 판정 시각 | REQ-FUNC-PRESERVE-002 |

- **관계:** 의뢰 1 — 보존 요소 0..N (0개 허용 여부 OQ-06)
- **상태:** 미판정 → `보존 가능` / `조건부 가능` / `불가`. 판정 후 변경은 OQ-27
- **보존·삭제:** `[결정 필요]` (OQ-15)

> 고객 확인은 요소 단위가 아니라 의뢰 단위(E-04 customer_confirmed_at)로 둔다. M4-F1이 "필수 보존 요소에 대한 … 고객 확인"이라고 써서 요소 단위로도 읽힐 수 있으므로 OQ-30에 함께 묶는다.

#### E-10 리디자인 메뉴 (Menu)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| menu_id | 식별자 | 필수 | 메뉴 식별자 | FR-03 |
| creator_id | 식별자 | 필수 | 메뉴를 정의한 크리에이터 | §6-10 L309 |
| 메뉴명·설명 | 문자열 | `[결정 필요]` | PRD에 정의 없음 | OQ-41 |
| base_price | 금액 | 조건부 (공개 시 base_price와 price_range 중 하나 필수) | 기본가격 | M3-F1 |
| price_range | 금액 범위 | 조건부 (위와 같음) | 가격 범위 | M3-F1 |
| extra_cost_conditions | 긴 문자열 | 조건부 (공개 시 필수) | 추가비용 발생조건 | FR-03 상세 L221 |
| visibility | 열거형 | 필수 | `비공개` / `공개` | M3-F1 |

- **관계:** 크리에이터 1 — 메뉴 N / 메뉴 — 의뢰 (연결 방식 `[결정 필요]`, OQ-01)
- **상태:** 비공개 → 공개 (가격 조건 충족 시만). 공개 → 비공개 전환은 OQ-28
- **보존·삭제:** `[결정 필요]`. 진행 중 의뢰가 있는 메뉴를 고치거나 내릴 때의 처리는 OQ-28
- **금액 단위:** `[결정 필요]` (OQ-44)

#### E-11 가격 변경 기록 (PriceChange)

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| price_change_id | 식별자 | 필수 | 기록 식별자 | REQ-FUNC-PRICE-003 |
| request_id | 식별자 | 필수 | 대상 의뢰 | M3-N2 |
| previous_price | 금액 또는 금액 범위 | 필수 | 변경 전 가격 | REQ-FUNC-PRICE-004 |
| new_price | 금액 또는 금액 범위 | 필수 | 변경 후 가격 | M3-N2 |
| change_amount | 금액 | 필수 | 변경금액. 범위일 때의 계산법은 미정 | M3-N2, OQ-11 |
| reason | 긴 문자열 | 필수 | 변경사유. 없으면 저장하지 않음 | REQ-FUNC-PRICE-003 |
| changed_by | 식별자 | 필수 | 변경한 크리에이터 | 설계 기본 |
| changed_at | 날짜시각 | 필수 | 변경 시각 | REQ-NFR-OBS-005 |

- **관계:** 의뢰 1 — 가격 변경 0..N
- **상태:** 없음 (추가만 함. 고치거나 지우지 않음 — DP-04)
- **보존·삭제:** 의뢰가 남아 있는 동안 삭제하지 않음 (REQ-FUNC-PRICE-004). 의뢰 자체의 보존 기간은 OQ-15
- **고객 재동의:** 필드를 두지 않음 (OQ-03 결정 전)

#### E-12 사례 카드 (CaseCard) — Should

| 필드 | 형식 | 필수 | 설명 | 출처 |
|---|---|---|---|---|
| case_id | 식별자 | 필수 | 사례 식별자 | FR-05 |
| before_photo_ref | 파일 참조 | `[결정 필요]` | 원본 의류 사진 | FR-05 상세 L229 |
| after_photo_ref | 파일 참조 | `[결정 필요]` | 완성품 사진 | FR-05 상세 L229 |
| garment_type | 문자열 | 선택 | 의류 종류 | FR-05 |
| material | 문자열 | 선택 | 소재 | FR-05 |
| condition | 문자열 | 선택 | 상태 | FR-05 |
| preserved_elements | 문자열 | 선택 | 보존 요소 | FR-05 상세 L229 |
| price_range | 금액 범위 | 선택 | 가격 범위 | FR-05 상세 L229 |
| production_period | 문자열 | 선택 | 제작기간 | FR-05 상세 L229 |
| unavailable_conditions | 긴 문자열 | 선택 | 불가 조건 | FR-05 |
| 항목별 미확인 표시 | 열거형 (값 있음 / 확인 필요 / 미제공) | 필수 (항목마다) | 빈 항목을 임의 값으로 채우지 않기 위한 표시 | REQ-FUNC-CASE-002, REQ-NFR-CONTENT-001 |
| registered_by | 식별자 | 필수 | 등록 운영자 | REQ-FUNC-ADMIN-002 |
| registered_at | 날짜시각 | 필수 | 등록 시각 | 설계 기본 |
| creator_id / menu_id | 식별자 | `[결정 필요]` | 사례와 크리에이터·메뉴의 연결 | OQ-42 |

> FR-05 상세는 최소 항목을 "가능한 범위에서" 등록한다고 쓴다. 그래서 내용 필드는 `선택`, 원본·완성품 사진의 필수 여부는 `[결정 필요]`로 두었다.

- **상태:** `[결정 필요]` (게시 / 내림 — OQ-29)
- **보존·삭제:** `[결정 필요]` (OQ-29, 사진 사용 동의 포함)

---

## 2. Mermaid ER Diagram

- 실선 관계(`--`): PRD·요구사항으로 정해진 관계
- 점선 관계(`..`): 카디널리티나 연결 방식이 `[결정 필요]`인 관계
- 필드는 주요 필드만 표시했다. 전체 필드는 1-3절을 따른다.

```mermaid
erDiagram
    CUSTOMER ||--o{ REQUEST : "제출한다"
    CREATOR |o..o{ REQUEST : "판정한다 [OQ-01]"
    MENU |o..o{ REQUEST : "대상이 된다 [OQ-01]"
    CREATOR ||--o{ MENU : "정의한다"
    REQUEST ||--|| GARMENT_INFO : "포함한다"
    REQUEST ||--o{ GARMENT_PHOTO : "첨부한다 [최소 장수 OQ-07]"
    REQUEST ||--o| JUDGMENT : "판정받는다 [이력 OQ-27]"
    REQUEST ||--o{ INFO_REQUEST : "추가정보를 요청받는다"
    REQUEST ||--o{ PRESERVATION_ELEMENT : "보존 요소를 가진다 [0개 OQ-06]"
    REQUEST ||--o{ PRICE_CHANGE : "가격 변경을 기록한다"
    CREATOR ||--o{ JUDGMENT : "작성한다"
    OPERATOR ||--o{ CASE_CARD : "등록한다"
    CREATOR |o..o{ CASE_CARD : "연결 [OQ-42]"

    CUSTOMER {
        id customer_id PK
        string contact_info "종류 OQ-39"
    }
    CREATOR {
        id creator_id PK
    }
    OPERATOR {
        id operator_id PK
        boolean is_approved
    }
    REQUEST {
        id request_id PK
        id customer_id FK
        id creator_id FK "OQ-01"
        id menu_id FK "OQ-01"
        enum status "OQ-26"
        datetime submitted_at
        datetime review_started_at
        int additional_question_count
        boolean photo_insufficient
        money initial_display_price "OQ-11"
        datetime customer_confirmed_at
        datetime production_started_at "OQ-04"
        boolean proceeded_to_production
    }
    GARMENT_INFO {
        id request_id PK, FK
        string material
        text damage_condition
        text preservation_request
        text desired_result
        string size "OQ-07"
    }
    GARMENT_PHOTO {
        id photo_id PK
        id request_id FK
        fileref file_ref
        enum photo_type "OQ-07"
        datetime uploaded_at
    }
    JUDGMENT {
        id judgment_id PK
        id request_id FK
        id creator_id FK
        enum verdict "가능/조건부/불가"
        money estimated_price_range
        text applicable_conditions
        text conditional_reason
        text additional_conditions
        text rejection_reason "OQ-05"
        boolean is_completed
        datetime completed_at
    }
    INFO_REQUEST {
        id info_request_id PK
        id request_id FK
        id creator_id FK
        text content
        datetime requested_at
    }
    PRESERVATION_ELEMENT {
        id element_id PK
        id request_id FK
        string element_type "OQ-08"
        boolean is_mandatory
        enum preservation_verdict
        text change_scope
        id judged_by FK
        datetime judged_at
    }
    MENU {
        id menu_id PK
        id creator_id FK
        money base_price
        money price_range
        text extra_cost_conditions
        enum visibility "비공개/공개"
    }
    PRICE_CHANGE {
        id price_change_id PK
        id request_id FK
        money previous_price
        money new_price
        money change_amount
        text reason
        id changed_by FK
        datetime changed_at
    }
    CASE_CARD {
        id case_id PK
        fileref before_photo_ref
        fileref after_photo_ref
        string garment_type
        string material
        string preserved_elements
        money price_range
        string production_period
        text unavailable_conditions
        id registered_by FK
        datetime registered_at
    }
```

---

## 3. 외부 인터페이스

### 3-1. 전제

**MVP에서 RE:LOOP 시스템이 자동으로 연동하는 외부 시스템은 PRD에 없다.** PRD에 나오는 외부 주체(v0.1 EXT-01~07)는 모두 사람이 수동으로 쓰거나, 시스템 밖의 물리 흐름이거나, 범위가 정해지지 않았다. 이 장은 PRD에 나오는 외부 주체만 다루며 새 외부 서비스를 추가하지 않는다.

### 3-2. 인터페이스 목록

| ID | 외부 주체 | 목적 | 방향 | 전달 데이터 | 인증 | 실패 처리 | 재시도·폴백 | 출처 |
|---|---|---|---|---|---|---|---|---|
| IF-01 | 문자·메신저·카카오톡·이메일 (EXT-01) | 접수·검토·결과 전달 상태를 고객에게 안내 (FR-06 수동 대체) | RE:LOOP 운영자 → 고객 (시스템 밖, 수동) | 의뢰 상태, 판정 결과 전달 여부. 전달 범위는 OQ-32 | 해당 없음 (운영자 개인 도구) | 발송 실패를 시스템이 감지하지 않음. 운영자가 확인 | 운영자가 다른 수단으로 다시 안내. 기록 위치는 OQ-43 | FR-06 상세 L234, 단계4 L108·L111 |
| IF-02 | 기존 메신저·폼 (EXT-02) | 추가 질문과 보충 소통 (실시간 채팅 대체) | 고객 ↔ 크리에이터·운영자 (시스템 밖) | 추가 질문과 답변, 추가 사진 | 해당 없음 | 시스템이 감지하지 않음 | 수동 재시도. 질문 횟수를 시스템에 옮기는 방법은 OQ-12, 추가정보 재제출은 OQ-35 | OOS-10, FR-02 상세 L218 |
| IF-03 | 스프레드시트 (EXT-03) | 제작 일정·지연 관리 | 운영자 (시스템 밖) | 제작 시작·완료 일정 | 해당 없음 | 해당 없음 | 해당 없음. 시스템과 연동하지 않음 (DP-02) | OOS-1, 단계4 L111 |
| IF-04 | 외부 배송 (EXT-04) | 원본 의류 발송, 결과물 반송 | 고객 → 크리에이터 → 고객 (물리) | 원본 의류, 결과물. 시스템 데이터 없음 (DP-02) | 해당 없음 | `[결정 필요]` 분실·파손 처리 (OQ-22) | `[결정 필요]` (OQ-22) | OOS-6, §6-5 5단계 |
| IF-05 | 결제 (EXT-07) | 정의 없음 | `[결정 필요]` | `[결정 필요]` | `[결정 필요]` | `[결정 필요]` | `[결정 필요]` | L24, L359, OQ-02 |
| IF-06 | SaaS·서버 호스팅 (EXT-06) | 시스템 운영 기반 | — | 시스템 전체 데이터 (사진 포함) | `[결정 필요]` | 가용성 기준은 REQ-NFR-AVAIL-001 | `[결정 필요]` | §6-7 L266 (월 10만 원 이하), OQ-21 |

### 3-3. 개인정보 흐름 유의 사항

IF-01, IF-02는 운영자나 크리에이터가 고객 연락정보를 시스템 밖 도구로 옮겨 쓰는 흐름이다. PRD의 접근 제한(§6-7 L265)이 시스템 밖 도구에도 적용되는지는 PRD에 없다. 이 내용을 OQ-45로 남긴다.

---

## 4. API Requirements

### 4-1. 공통

- 아래 API는 **논리 API 요구사항**이다. 각 API가 어떤 동작을 해야 하는지(입력, 권한, 성공·실패 결과)를 정한다.
- Method와 Endpoint 표기는 HTTP·REST 형식을 가정한 `설계 제안 DS-01`이다. 다른 방식을 고르면 표기만 바꾸고 동작 요구는 유지한다.
- **인증 방식은 `[결정 필요]`(OQ-14)다.** 아래 "인증·권한" 칸은 누가 호출할 수 있는지(권한 규칙)만 정한다.
- 모든 호출은 HTTPS로만 받는다 (REQ-NFR-SEC-001).
- 오류 응답은 5장 공통 형식을 따른다.
- 인증·로그인, 메뉴 생성·수정, 의뢰 수정·취소 API는 관련 OQ(14, 24, 25, 28)가 정해지기 전까지 작성하지 않는다.

### 4-2. API 목록

| ID | Method | Endpoint | 요약 | 우선순위 | 관련 요구사항 |
|---|---|---|---|---|---|
| API-01 | POST | `/photos` | 의류 사진 업로드 | Must | INTAKE-001, INTAKE-004 |
| API-02 | POST | `/requests` | 의뢰 제출 | Must | INTAKE-001~003 |
| API-03 | GET | `/requests/{requestId}` | 의뢰 조회 (역할별 범위) | Must | INTAKE-005, INTAKE-006, JUDGE-007, ADMIN-001, STATUS-001 |
| API-04 | PUT | `/requests/{requestId}/judgment` | 제작판정 저장·완료 | Must | JUDGE-001~005, ADMIN-004 |
| API-05 | POST | `/requests/{requestId}/info-requests` | 추가정보 요청 | Must | JUDGE-006 |
| API-06 | PUT | `/requests/{requestId}/preservation-elements/{elementId}/verdict` | 요소별 보존 판정 | Must | PRESERVE-002~004, ADMIN-004 |
| API-07 | POST | `/requests/{requestId}/preservation-confirmation` | 고객 보존 조건 확인 | Must | PRESERVE-005 |
| API-08 | POST | `/requests/{requestId}/production-start` | 제작 시작 처리 | Must | PRESERVE-006 |
| API-09 | POST | `/requests/{requestId}/price-changes` | 예상가격 변경 | Must | PRICE-003, PRICE-004 |
| API-10 | GET | `/menus` | 공개 메뉴 목록 | Must | PRICE-001, §6-5 1단계 |
| API-11 | GET | `/menus/{menuId}` | 메뉴 상세 | Must | PRICE-001 |
| API-12 | POST | `/menus/{menuId}/publish` | 메뉴 공개 | Must | PRICE-002 |
| API-13 | GET | `/cases` , `/cases/{caseId}` | 사례 카드 조회 | Should | CASE-001, CASE-002 |
| API-14 | POST | `/cases` | 사례 카드 등록 | Should | ADMIN-002 |
| API-15 | GET | `/admin/requests` | 운영자 의뢰 목록 | Should | ADMIN-001, ADMIN-003 |

### 4-3. API 상세

#### API-01 의류 사진 업로드

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/photos` |
| 관련 요구사항 | REQ-FUNC-INTAKE-001, REQ-FUNC-INTAKE-004 |
| 인증·권한 | 고객 (식별 방식 OQ-14) |
| Request | 파일 1개. 선택 필드: `photoType` (OQ-07). 허용 형식·용량은 `[결정 필요]` (OQ-38) |
| Success Response | `201` `{ "photoId": "...", "uploadedAt": "..." }` |
| Error Response | `400 VALIDATION_FAILED` (파일 없음) / `413 FILE_TOO_LARGE` (기준 OQ-38) / `415 UNSUPPORTED_FILE_TYPE` (기준 OQ-38) / `401 AUTH_REQUIRED` / `500 UPLOAD_FAILED` |
| 비고 | 사진을 의뢰 제출과 분리해 올리면, 업로드가 실패해도 다른 입력값을 다시 쓰지 않아도 된다 (INTAKE-004). 분리 여부 자체는 설계 제안 DS-03 |

#### API-02 의뢰 제출

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/requests` |
| 관련 요구사항 | REQ-FUNC-INTAKE-001~003, REQ-FUNC-PRESERVE-001, REQ-NFR-PERF-002, REQ-NFR-OBS-001 |
| 인증·권한 | 고객 |
| Request | `{ "photoIds": [..], "material": "", "damageCondition": "", "preservationRequest": "", "desiredResult": "", "preservationElements": [{ "elementType": "", "description": "", "isMandatory": true }], "creatorId": "[OQ-01]", "menuId": "[OQ-01]" }` — 각 필드의 필수 여부는 OQ-07 |
| Success Response | `201` `{ "requestId": "...", "status": "제작판정 대기", "submittedAt": "..." }` — 5초 이내 응답 (PERF-002) |
| Error Response | `400 VALIDATION_FAILED` + `details`에 빠진 필수 항목 목록 전부 (INTAKE-002) / `404 PHOTO_NOT_FOUND` / `401 AUTH_REQUIRED` / `500 SAVE_FAILED` (의뢰를 만들지 않음) |
| 처리 규칙 | 검증 실패나 저장 실패 시 의뢰를 만들지 않는다. 성공 시 상태를 '제작판정 대기'로 둔다. |

#### API-03 의뢰 조회

| 항목 | 내용 |
|---|---|
| Method / Endpoint | GET `/requests/{requestId}` |
| 관련 요구사항 | REQ-FUNC-INTAKE-005, INTAKE-006, JUDGE-007, PRESERVE-004, PRICE-003, ADMIN-001, STATUS-001, REQ-NFR-PRIV-001 |
| 인증·권한 | 고객: 본인 의뢰만 / 크리에이터: 해당 의뢰만 (OQ-01) / 운영자: 승인된 운영자만 (조회 범위 OQ-13) |
| Request | 경로 변수 `requestId` |
| Success Response | `200` `{ "requestId", "status", "garmentInfo", "photos", "preservationElements": [{ ..., "preservationVerdict", "changeScope" }], "judgment": { "verdict", "estimatedPriceRange", "applicableConditions", "conditionalReason", "additionalConditions" } | null, "priceChanges": [{ "previousPrice", "newPrice", "changeAmount", "reason" }], "customerConfirmedAt" }` |
| 응답 규칙 | 판정이 완료되기 전에는 고객 응답에 `judgment`를 넣지 않는다 (JUDGE-007 AC2). 고객에게 시스템으로 보여줄지 수동 전달할지는 OQ-32 |
| Error Response | `401 AUTH_REQUIRED` / `403 FORBIDDEN` 또는 `404 NOT_FOUND` (권한 없는 의뢰. 어느 쪽을 쓸지는 설계 제안 DS-05) |

#### API-04 제작판정 저장·완료

| 항목 | 내용 |
|---|---|
| Method / Endpoint | PUT `/requests/{requestId}/judgment` |
| 관련 요구사항 | REQ-FUNC-JUDGE-001~005, REQ-FUNC-ADMIN-004, REQ-NFR-SEC-003, REQ-NFR-OBS-002 |
| 인증·권한 | 해당 크리에이터만. **운영자 호출은 거부** |
| Request | `{ "verdict": "제작 가능 | 조건부 가능 | 불가", "estimatedPriceRange": {..}, "applicableConditions": "", "conditionalReason": "", "additionalConditions": "", "rejectionReason": "[OQ-05]", "complete": true }` |
| Success Response | `200` `{ "judgmentId", "verdict", "isCompleted": true, "completedAt" }` |
| Error Response | `400 VALIDATION_FAILED` (판정값이 세 값 외) / `422 JUDGMENT_INCOMPLETE` + `details`에 빠진 항목 (JUDGE-005) / `403 FORBIDDEN_ROLE` (운영자·다른 크리에이터) / `409 INVALID_STATE` (판정할 수 없는 상태. 상태 규칙 OQ-26) / `404 NOT_FOUND` |
| 처리 규칙 | 판정값별 필수 항목: 가능 → 가격 범위·적용조건 / 조건부 → 사유·추가조건·가격 범위 / 불가 → OQ-05. 완료 후 다시 호출하는 경우의 처리는 OQ-27 |

#### API-05 추가정보 요청

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/requests/{requestId}/info-requests` |
| 관련 요구사항 | REQ-FUNC-JUDGE-006, REQ-NFR-OBS-003, REQ-NFR-OBS-004 |
| 인증·권한 | 해당 크리에이터만 |
| Request | `{ "content": "" }` |
| Success Response | `201` `{ "infoRequestId", "requestedAt", "additionalQuestionCount" }` — 추가 질문 횟수가 1 늘어나고, 사진만으로 판단 불가 표시가 켜짐 |
| Error Response | `400 VALIDATION_FAILED` (내용 없음) / `403 FORBIDDEN_ROLE` / `409 INVALID_STATE` / `404 NOT_FOUND` |
| 비고 | 고객이 답을 시스템으로 보내는 API는 OQ-35가 정해지기 전까지 작성하지 않음 |

#### API-06 요소별 보존 판정

| 항목 | 내용 |
|---|---|
| Method / Endpoint | PUT `/requests/{requestId}/preservation-elements/{elementId}/verdict` |
| 관련 요구사항 | REQ-FUNC-PRESERVE-002~004, REQ-FUNC-ADMIN-004 |
| 인증·권한 | 해당 크리에이터만. 운영자 호출은 거부 |
| Request | `{ "preservationVerdict": "보존 가능 | 조건부 가능 | 불가", "changeScope": "" }` |
| Success Response | `200` `{ "elementId", "preservationVerdict", "changeScope", "judgedAt" }` |
| Error Response | `400 VALIDATION_FAILED` (판정값이 세 값 외) / `422 CHANGE_SCOPE_REQUIRED` ('조건부 가능'인데 변경 범위·조건 없음) / `403 FORBIDDEN_ROLE` / `404 NOT_FOUND` / `409 INVALID_STATE` (고객 확인 후 변경 — OQ-27) |

#### API-07 고객 보존 조건 확인

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/requests/{requestId}/preservation-confirmation` |
| 관련 요구사항 | REQ-FUNC-PRESERVE-005, REQ-NFR-OBS-006 |
| 인증·권한 | 해당 의뢰의 고객만 |
| Request | 본문 없음. 거절 응답을 받을지는 OQ-30 |
| Success Response | `200` `{ "requestId", "customerConfirmedAt" }` |
| Error Response | `409 PRESERVATION_INCOMPLETE` + `details`에 판정되지 않은 필수 보존 요소 목록 / `403 FORBIDDEN` / `404 NOT_FOUND` |

#### API-08 제작 시작 처리

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/requests/{requestId}/production-start` |
| 관련 요구사항 | REQ-FUNC-PRESERVE-006 |
| 인증·권한 | `[결정 필요]` (OQ-04: 크리에이터, 운영자, 고객 중 누가 처리하는지) |
| Request | 본문 없음 |
| Success Response | `200` `{ "requestId", "status": "제작 시작", "productionStartedAt" }` |
| Error Response | `409 PRESERVATION_INCOMPLETE` (판정되지 않은 필수 보존 요소 있음) / `409 CUSTOMER_CONFIRMATION_REQUIRED` (고객 확인 없음) / `403 FORBIDDEN_ROLE` / `404 NOT_FOUND` |
| 비고 | '불가' 판정 요소가 있을 때의 처리는 OQ-06. 제작 시작 이후 일정 관리는 Out of Scope |

#### API-09 예상가격 변경

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/requests/{requestId}/price-changes` |
| 관련 요구사항 | REQ-FUNC-PRICE-003, REQ-FUNC-PRICE-004, REQ-NFR-OBS-005 |
| 인증·권한 | 해당 크리에이터만 |
| Request | `{ "newPrice": {..}, "reason": "" }` |
| Success Response | `201` `{ "priceChangeId", "previousPrice", "newPrice", "changeAmount", "reason", "changedAt" }` — 최초 표시가격은 바뀌지 않음 |
| Error Response | `422 PRICE_CHANGE_REASON_REQUIRED` (사유 없음) / `409 INVALID_STATE` (판정 완료 전) / `403 FORBIDDEN_ROLE` / `404 NOT_FOUND` |
| 비고 | 고객 재동의는 OQ-03. 범위 가격의 변경금액 계산은 OQ-11 |

#### API-10 공개 메뉴 목록

| 항목 | 내용 |
|---|---|
| Method / Endpoint | GET `/menus` |
| 관련 요구사항 | REQ-FUNC-PRICE-001, PRD §6-5 1단계 ("메뉴별 가격·적용조건 확인") |
| 인증·권한 | 공개 (비로그인 허용 여부는 OQ-14) |
| Request | 없음. **검색·필터 파라미터는 두지 않는다** (사례 탐색 SC-TBD-01, OQ-09) |
| Success Response | `200` `{ "items": [{ "menuId", "basePrice", "priceRange", "extraCostConditions" }] }` — 공개 메뉴만 포함. 표시 필드(메뉴명 등)는 OQ-41 |
| Error Response | `500 INTERNAL_ERROR` |

#### API-11 메뉴 상세

| 항목 | 내용 |
|---|---|
| Method / Endpoint | GET `/menus/{menuId}` |
| 관련 요구사항 | REQ-FUNC-PRICE-001, REQ-NFR-CONTENT-003 |
| 인증·권한 | 공개 메뉴는 누구나. 비공개 메뉴는 고객에게 보이지 않음 |
| Request | 경로 변수 `menuId` |
| Success Response | `200` `{ "menuId", "basePrice", "priceRange", "extraCostConditions" }` — 크리에이터가 정의한 값 그대로 |
| Error Response | `404 NOT_FOUND` (없는 메뉴 또는 비공개 메뉴) |

#### API-12 메뉴 공개

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/menus/{menuId}/publish` |
| 관련 요구사항 | REQ-FUNC-PRICE-002 |
| 인증·권한 | `[결정 필요]` (OQ-14: 크리에이터인지 운영자인지) |
| Request | 본문 없음 |
| Success Response | `200` `{ "menuId", "visibility": "공개" }` |
| Error Response | `422 MENU_PRICE_MISSING` (기본가격·가격 범위 둘 다 없음) / `422 EXTRA_COST_CONDITIONS_MISSING` (추가비용 발생조건 없음) / `403 FORBIDDEN_ROLE` / `404 NOT_FOUND` |
| 비고 | 메뉴 생성·수정·비공개 전환 API는 OQ-14, OQ-28 결정 후 작성 |

#### API-13 사례 카드 조회 (Should)

| 항목 | 내용 |
|---|---|
| Method / Endpoint | GET `/cases`, GET `/cases/{caseId}` |
| 관련 요구사항 | REQ-FUNC-CASE-001, CASE-002, REQ-NFR-CONTENT-001·002 |
| 인증·권한 | 공개 (OQ-14) |
| Request | 목록은 파라미터 없음 (검색·필터 없음, OQ-09) |
| Success Response | `200` 사례 항목 전체. 값이 없는 항목은 `{ "value": null, "availability": "확인 필요 | 미제공" }` 형식으로 표시 상태를 함께 돌려줌 |
| Error Response | `404 NOT_FOUND` |

#### API-14 사례 카드 등록 (Should)

| 항목 | 내용 |
|---|---|
| Method / Endpoint | POST `/cases` |
| 관련 요구사항 | REQ-FUNC-ADMIN-002, REQ-NFR-CONTENT-001·002 |
| 인증·권한 | 승인된 운영자만 |
| Request | 템플릿 항목 전체 (1-3절 E-12). 값이 없는 항목은 비워 보냄 |
| Success Response | `201` `{ "caseId", "registeredAt" }` — 빈 항목은 '확인 필요' 또는 미제공으로 저장 |
| Error Response | `400 VALIDATION_FAILED` (템플릿 외 항목, 최소 필수 항목 누락 — 기준 `[결정 필요]`) / `403 FORBIDDEN_ROLE` (승인되지 않은 운영자) |
| 비고 | 수정·내림 API는 OQ-29 결정 후 작성 |

#### API-15 운영자 의뢰 목록 (Should)

| 항목 | 내용 |
|---|---|
| Method / Endpoint | GET `/admin/requests` |
| 관련 요구사항 | REQ-FUNC-ADMIN-001, REQ-FUNC-ADMIN-003 (수동 안내를 하려면 의뢰 상태를 알아야 함) |
| 인증·권한 | 승인된 운영자만. 조회 범위는 `[결정 필요]` (OQ-13) |
| Request | 상태 기준 조회 여부는 `[결정 필요]` |
| Success Response | `200` `{ "items": [{ "requestId", "status", "submittedAt" }] }` |
| Error Response | `401 AUTH_REQUIRED` / `403 FORBIDDEN_ROLE` |

---

## 5. 공통 오류 응답과 오류 코드

### 5-1. 공통 오류 응답 형식

모든 오류는 같은 형식으로 돌려준다 (형식 자체는 설계 제안 DS-01과 함께 확정).

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "필수 항목이 비어 있습니다.",
    "details": [
      { "field": "material", "reason": "REQUIRED" }
    ],
    "traceId": "..."
  }
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| code | 필수 | 아래 오류 코드 중 하나. 클라이언트는 이 값으로 분기한다 |
| message | 필수 | 사용자에게 보여줄 수 있는 설명. 문구와 언어는 `[결정 필요]` (OQ-47) |
| details | 선택 | 빠진 항목 목록 등. INTAKE-002, JUDGE-005처럼 "빠진 항목을 모두 표시"하는 요구사항은 이 필드에 **모든** 항목을 넣는다 |
| traceId | 필수 | 오류 추적용 식별자. 응답에 개인정보를 넣지 않는다 (DP-03) |

### 5-2. 오류 코드

HTTP 상태 코드 대응은 설계 제안 DS-01이다.

| 코드 | HTTP | 의미 | 사용하는 API | 관련 요구사항 |
|---|---|---|---|---|
| AUTH_REQUIRED | 401 | 호출자를 식별할 수 없음 | 인증이 필요한 전체 API | OQ-14 |
| FORBIDDEN | 403 | 본인 의뢰가 아님 | API-03, 07 | INTAKE-006, PRIV-001 |
| FORBIDDEN_ROLE | 403 | 역할에 권한이 없음 (예: 운영자의 판정 입력, 다른 크리에이터의 판정) | API-04, 05, 06, 08, 09, 12, 14, 15 | ADMIN-004, SEC-003, ADMIN-001 |
| NOT_FOUND | 404 | 대상이 없거나 볼 수 없음 (비공개 메뉴 포함) | 대부분 | PRICE-001 |
| PHOTO_NOT_FOUND | 404 | 제출에 쓴 사진 식별자가 없음 | API-02 | INTAKE-001 |
| VALIDATION_FAILED | 400 | 필수 항목 누락, 허용되지 않은 값 | API-01, 02, 04, 05, 06, 14 | INTAKE-002, JUDGE-001 |
| JUDGMENT_INCOMPLETE | 422 | 판정값에 필요한 항목이 비어 판정을 완료할 수 없음 | API-04 | JUDGE-005, M2-F1 |
| CHANGE_SCOPE_REQUIRED | 422 | '조건부 가능' 보존 판정에 변경 범위·조건이 없음 | API-06 | PRESERVE-004 |
| PRICE_CHANGE_REASON_REQUIRED | 422 | 가격 변경 사유가 없음 | API-09 | PRICE-003 |
| MENU_PRICE_MISSING | 422 | 기본가격과 가격 범위가 모두 없어 공개할 수 없음 | API-12 | PRICE-002, M3-F1 |
| EXTRA_COST_CONDITIONS_MISSING | 422 | 추가비용 발생조건이 없어 공개할 수 없음 | API-12 | PRICE-002 |
| PRESERVATION_INCOMPLETE | 409 | 판정되지 않은 필수 보존 요소가 있음 | API-07, 08 | PRESERVE-005, PRESERVE-006, M4-F1 |
| CUSTOMER_CONFIRMATION_REQUIRED | 409 | 고객 확인이 없어 제작을 시작할 수 없음 | API-08 | PRESERVE-006, M4-N2 |
| INVALID_STATE | 409 | 현재 의뢰 상태에서 할 수 없는 동작 | API-04, 05, 06, 09 | OQ-26 (상태 규칙 확정 필요) |
| FILE_TOO_LARGE | 413 | 사진 용량 초과 | API-01 | 기준 OQ-38 |
| UNSUPPORTED_FILE_TYPE | 415 | 허용되지 않은 파일 형식 | API-01 | 기준 OQ-38 |
| UPLOAD_FAILED | 500 | 사진 저장 실패 | API-01 | INTAKE-004 |
| SAVE_FAILED | 500 | 의뢰 저장 실패. 의뢰는 만들어지지 않음 | API-02 | INTAKE-001 AC2, AVAIL-001 |
| INTERNAL_ERROR | 500 | 그 밖의 서버 오류 | 전체 | — |

---

## 6. 핵심 Sequence Diagram

모든 시퀀스는 정상 흐름과 주요 실패 흐름을 `alt/else`로 나타낸다. 점선 화살표(`-->>`)는 응답이나 시스템 밖 수동 흐름이다.

### S1. 의뢰 제출

관련: REQ-FUNC-INTAKE-001~004, PRESERVE-001, REQ-NFR-PERF-002, API-01·02

```mermaid
sequenceDiagram
    actor C as 고객
    participant S as RE:LOOP 시스템
    actor O as 운영자

    C->>S: 사진 업로드 (API-01)
    alt 업로드 성공
        S-->>C: 201 photoId
    else 업로드 실패
        S-->>C: 500 UPLOAD_FAILED
        Note over C,S: 이미 입력한 값은 화면에 유지 (INTAKE-004)<br/>고객은 사진만 다시 올림
    end

    C->>S: 의뢰 제출 (API-02)<br/>의류정보 + 보존 요소 + photoIds
    alt 필수항목 누락
        S-->>C: 400 VALIDATION_FAILED<br/>details: 빠진 항목 전부
        Note over S: 의뢰를 만들지 않음 (M1-F1)
    else 저장 실패
        S-->>C: 500 SAVE_FAILED
        Note over S: 의뢰를 만들지 않음 (INTAKE-001 AC2)
    else 정상
        S->>S: 의뢰 1건 생성, 제출 시각 기록 (OBS-001)
        S->>S: 상태 = 제작판정 대기 (M1-N1)
        S-->>C: 201 requestId, status (5초 이내, PERF-002)
        opt FR-06 수동 대체 (Should)
            O-->>C: 문자·메신저로 접수 안내 (IF-01)
        end
    end
```

### S2. 제작판정

관련: REQ-FUNC-INTAKE-005, JUDGE-001~007, ADMIN-004, REQ-NFR-OBS-002~004, API-03·04·05

```mermaid
sequenceDiagram
    actor CR as 크리에이터
    participant S as RE:LOOP 시스템
    actor C as 고객
    actor O as 운영자

    CR->>S: 의뢰 열람 (API-03)
    alt 해당 크리에이터가 아님
        S-->>CR: 403 FORBIDDEN 또는 404
    else 해당 크리에이터
        S-->>CR: 의류정보·사진·보존 요청 전체 (M1-N2)
    end

    alt 사진만으로 판단 불가
        CR->>S: 추가정보 요청 (API-05)
        S->>S: 요청 기록, 추가 질문 횟수 +1,<br/>사진 판단 불가 표시 (OBS-003·004)
        S-->>CR: 201
        Note over S,C: 고객에게 전달하는 수단 [OQ-32]<br/>고객 답변 경로 [OQ-35]
    else 판정 입력
        CR->>S: 판정 저장·완료 (API-04)
        alt 판정값별 필수 항목 누락
            S-->>CR: 422 JUDGMENT_INCOMPLETE<br/>details: 빠진 항목
            Note over S: 판정 미완료 (M2-F1)
        else 필수 항목 충족
            S->>S: 판정 완료, 완료 시각 기록 (OBS-002)
            S-->>CR: 200 isCompleted=true
            C->>S: 의뢰 조회 (API-03)
            S-->>C: 판정값·예상가격 범위·조건 (JUDGE-007)
        end
    end

    O->>S: 판정 입력 시도 (API-04)
    S-->>O: 403 FORBIDDEN_ROLE (ADMIN-004)
```

### S3. 보존 합의와 제작 시작 차단

관련: REQ-FUNC-PRESERVE-002~006, API-06·07·08

```mermaid
sequenceDiagram
    actor CR as 크리에이터
    participant S as RE:LOOP 시스템
    actor C as 고객
    actor P as 제작 시작 처리자 [OQ-04]

    loop 필수 보존 요소마다
        CR->>S: 보존 판정 (API-06)
        alt 조건부 가능인데 변경 범위 없음
            S-->>CR: 422 CHANGE_SCOPE_REQUIRED
        else 보존 가능
            S->>S: 제작조건에 요소·판정 기록 (M4-N1)
            S-->>CR: 200
        else 조건부 가능 + 변경 범위
            S->>S: 변경 범위 기록 (M4-N2)
            S-->>CR: 200
        else 불가
            S->>S: 판정 기록
            S-->>CR: 200
            Note over S: 불가 요소가 있을 때 진행 여부 [OQ-06]
        end
    end

    C->>S: 의뢰 조회 (API-03)
    S-->>C: 요소별 판정과 변경 범위 (PRESERVE-004)

    C->>S: 보존 조건 확인 (API-07)
    alt 판정되지 않은 필수 요소 있음
        S-->>C: 409 PRESERVATION_INCOMPLETE
    else 모두 판정됨
        S->>S: 고객 확인 시각 기록 (PRESERVE-005)
        S-->>C: 200
    end

    P->>S: 제작 시작 (API-08)
    alt 필수 요소 판정 미완료
        S-->>P: 409 PRESERVATION_INCOMPLETE (M4-F1)
    else 고객 확인 없음
        S-->>P: 409 CUSTOMER_CONFIRMATION_REQUIRED (M4-N2)
    else 판정과 고객 확인 모두 완료
        S->>S: 상태 = 제작 시작
        S-->>P: 200
        Note over C,P: 이후 원본 발송(IF-04)과 일정 관리(IF-03)는 시스템 밖
    end
```

### S4. 메뉴 공개와 예상가격 변경

관련: REQ-FUNC-PRICE-001~004, REQ-NFR-CONTENT-003, API-09·11·12

```mermaid
sequenceDiagram
    actor M as 메뉴 공개 처리자 [OQ-14]
    actor CR as 크리에이터
    participant S as RE:LOOP 시스템
    actor C as 고객

    M->>S: 메뉴 공개 (API-12)
    alt 기본가격·가격 범위 모두 없음
        S-->>M: 422 MENU_PRICE_MISSING (M3-F1)
    else 추가비용 발생조건 없음
        S-->>M: 422 EXTRA_COST_CONDITIONS_MISSING
    else 가격과 조건 모두 있음
        S->>S: visibility = 공개
        S-->>M: 200
    end

    C->>S: 메뉴 상세 (API-11)
    alt 공개 메뉴
        S-->>C: 기본가격 또는 범위 + 추가비용 조건 (M3-N1)
    else 비공개 또는 없음
        S-->>C: 404 NOT_FOUND
    end

    Note over CR,S: 판정 완료 후 추가비용이 생긴 경우
    CR->>S: 예상가격 변경 (API-09)
    alt 변경사유 없음
        S-->>CR: 422 PRICE_CHANGE_REASON_REQUIRED
    else 판정 완료 전
        S-->>CR: 409 INVALID_STATE
    else 정상
        S->>S: 변경 기록 추가, 최초 표시가격 유지 (PRICE-004)
        S-->>CR: 201 changeAmount, reason
        C->>S: 의뢰 조회 (API-03)
        S-->>C: 변경금액과 변경사유 함께 표시 (M3-N2)
        Note over C,S: 고객 재동의 필요 여부 [OQ-03]
    end
```

### S5. 사례 카드 등록·조회 (Should)

관련: REQ-FUNC-ADMIN-002, CASE-001·002, REQ-NFR-CONTENT-001·002, API-13·14

```mermaid
sequenceDiagram
    actor O as 운영자
    participant S as RE:LOOP 시스템
    actor C as 고객

    O->>S: 사례 등록 (API-14)
    alt 승인되지 않은 운영자
        S-->>O: 403 FORBIDDEN_ROLE
    else 템플릿 외 항목 또는 최소 항목 누락 [기준 결정 필요]
        S-->>O: 400 VALIDATION_FAILED
    else 정상
        S->>S: 같은 템플릿으로 저장<br/>빈 항목은 확인 필요 또는 미제공으로 표시
        S-->>O: 201 caseId
    end

    C->>S: 사례 조회 (API-13)
    alt 사례 있음
        S-->>C: 원본·완성품 + 7개 항목 (빈 항목은 확인 필요 표시)
    else 사례 없음
        S-->>C: 404 NOT_FOUND
    end
```

---

## 7. 설계 제안 (요구사항 아님)

아래는 구현 기술이나 방식을 고를 때 참고할 제안이다. **요구사항이 아니며**, 채택 여부는 설계 단계에서 정한다.

| ID | 제안 | 이유 | 관련 |
|---|---|---|---|
| DS-01 | API를 HTTPS 위의 REST·JSON 형식으로 정의하고, 4장의 Method·Endpoint와 5장의 HTTP 상태 코드를 쓴다. | 4장 API 표기의 기준 | REQ-NFR-SEC-001 |
| DS-02 | 상태·판정 열거형 값을 저장할 때는 한글 표시값과 별도로 고정 코드값(예: `POSSIBLE`, `CONDITIONAL`, `NOT_POSSIBLE`)을 둔다. | 표시 문구가 바뀌어도 데이터가 흔들리지 않음 | E-04, E-07, E-09 |
| DS-03 | 사진을 의뢰 제출과 분리해 먼저 올리고, 제출 시 photoId로 연결한다. 연결되지 않은 임시 사진의 정리 기준은 OQ-15와 함께 정한다. | 업로드 실패 시 나머지 입력을 지키기 쉬움 | INTAKE-004 |
| DS-04 | 의뢰 제출에 중복 방지 키를 받아, 같은 키로 다시 보내면 새 의뢰를 만들지 않고 처음 결과를 돌려준다. | 5초 응답 지연 후 고객이 다시 누를 때 중복 의뢰를 막음 | PERF-002, AVAIL-001 |
| DS-05 | 권한 없는 의뢰를 조회하면 403 대신 404를 돌려준다. | 다른 사람 의뢰가 있는지조차 드러나지 않게 함 | PRIV-001 |
| DS-06 | 시각은 시간대를 포함한 형식으로 저장한다. | 24시간 기준(OBS-008) 같은 계산이 시간대에 흔들리지 않음 | OBS-001·008 |
| DS-07 | 사진 저장소와 호스팅은 월 10만 원 이하 비용 목표(§6-7)를 기준으로 고른다. 구체 서비스는 정하지 않는다. | 비용 제약 | CON-06, OQ-21 |
| DS-08 | 판정·보존 판정·가격 변경은 고치지 않고 새 기록을 추가하는 방식으로 남긴다. | 판정 수정 정책(OQ-27)이 정해져도 이력을 잃지 않음 | PRICE-004, OQ-27 |

---

## 8. Open Questions

v0.1의 OQ-01~23, v0.2의 OQ-24~37은 그대로 유지한다. 아래는 이 문서에서 막힌 기존 OQ와 새로 생긴 OQ다.

### 8-1. 이 문서에서 막힌 기존 OQ

| ID | 요약 | 이 문서에서 막힌 부분 |
|---|---|---|
| OQ-01 | 의뢰 대상 크리에이터와 메뉴 연결 | E-04 creator_id·menu_id, ER 점선 관계, API-02·03 권한 |
| OQ-02 | 결제 범위, 최종 확정가격 시점 | IF-05, DP-02, proceeded_to_production |
| OQ-04 | 제작 시작 처리 주체 | API-08 권한, S3 처리자 |
| OQ-05 | 판정값 4개 여부, 불가 사유 | E-07 rejection_reason, 의뢰 상태 '추가정보 요청' |
| OQ-07 | 의류정보 필수 필드, 사진 장수·유형, 크기 | E-05 필수 여부 전체, E-06 photo_type |
| OQ-11 | 가격 차이 기준과 범위 계산 | E-04 initial_display_price, E-11 change_amount |
| OQ-13 | 운영자 권한·승인 | E-03 승인 필드, API-15 조회 범위 |
| OQ-14 | 계정·인증, 메뉴 등록 주체 | 모든 API 인증 방식, API-12 권한, 메뉴 생성 API |
| OQ-15 | 개인정보 보관·삭제 | 모든 엔터티의 보존·삭제 정책 |
| OQ-26 | 의뢰 상태 목록과 전이 | E-04 status, INVALID_STATE 판정 기준 |
| OQ-27 | 판정 수정 | E-07 카디널리티, API-04·06 재호출 처리 |
| OQ-28 | 메뉴 수정·비공개 | E-10 상태, 메뉴 수정 API |
| OQ-29 | 사례 카드 수정·내림 | E-12 상태, 수정 API |
| OQ-30 | 보존 조건 거절·번복, 요소 단위 확인 여부 | E-04 customer_confirmed_at 위치, API-07 |
| OQ-32 | 판정 결과 전달 수단 | API-03 응답 범위, IF-01 |
| OQ-35 | 추가정보 고객 응답 경로 | E-08 response, 고객 응답 API |

### 8-2. 새로 생긴 OQ

| ID | 질문 | 영향 범위 | 우선순위 |
|---|---|---|---|
| OQ-38 | 의류 사진의 허용 형식, 장당 용량, 최대 장수는? | API-01, FILE_TOO_LARGE·UNSUPPORTED_FILE_TYPE | 중간 |
| OQ-39 | 고객 연락정보는 어떤 종류(전화, 이메일, 메신저 ID)를 받고 무엇이 필수인가? | E-01, 수동 안내(IF-01) | 중간 |
| OQ-40 | 크리에이터에 대해 고객에게 보여줄 정보(이름 등)는 무엇인가? | E-02 | 중간 |
| OQ-41 | 메뉴의 이름·설명 등 가격 외 필드는 무엇인가? | E-10, API-10·11 | 중간 |
| OQ-42 | 사례 카드는 특정 크리에이터·메뉴와 연결되는가? | E-12, ER 관계 | 낮음 |
| OQ-43 | 운영자의 수동 안내 기록을 시스템에 남기나? (ADMIN-003 AC1 "안내 발송 기록"의 저장 위치) | 엔터티 추가 여부, ADMIN-003 검증 | 중간 |
| OQ-44 | 가격의 통화와 최소 단위는? | E-07·10·11 금액 필드 | 낮음 |
| OQ-45 | 고객 연락정보를 시스템 밖 도구(문자·메신저)로 옮겨 쓸 때도 §6-7 접근 제한이 적용되나? 어떻게 지키나? | IF-01·02, PRIV-001 | **높음** |
| OQ-46 | 고객 보존 조건 확인은 의뢰 단위 한 번인가, 필수 보존 요소마다인가? (OQ-30과 함께 결정) | E-04, E-09, API-07 | 중간 |
| OQ-47 | 오류 메시지의 문구와 언어는 누가 정하나? | 5-1 message | 낮음 |

### 8-3. 결정 우선순위

설계를 시작하기 전에 아래 다섯 가지를 먼저 정해야 한다. 데이터 모델의 관계, 권한 규칙, API 인증이 모두 이 답에 달려 있다.

1. **OQ-01** 의뢰와 크리에이터·메뉴의 관계 → ER 점선 관계와 접근 권한
2. **OQ-14** 계정·인증과 메뉴 등록 주체 → 모든 API의 인증 방식
3. **OQ-26** 의뢰 상태 목록과 전이 → status 열거형과 INVALID_STATE 기준
4. **OQ-04** 제작 시작 처리 주체 → API-08 권한
5. **OQ-45** 시스템 밖 도구에서의 개인정보 접근 제한 → 수동 운영 절차
