# RE:LOOP SRS — 기능·비기능 요구사항 (v0.3)

## 문서 정보

| 항목 | 내용 |
|---|---|
| 문서명 | RE:LOOP Software Requirements Specification — 요구사항 섹션 |
| 파일 | `SRS_Drafts/02_SRS_RELOOP_requirements_v0_3.md` (이전 판: `02_SRS_RELOOP_requirements_v0_2.md`. 같은 폴더의 `02_SRS_Reroop_requirements_v0_2.md`는 원본 PRD v1 기준의 이전 초안) |
| 버전 | v0.3 — v0.2의 OQ-20(우선순위)과 OQ-22(PRD 본문 없는 규칙)를 결정 D-65·D-64로 해결 |
| 작성일 | 2026-10-24 |
| 작성 | 팀 RE:LOOP |
| 상태 | 초안 (검토 대기) |
| 근거 PRD | `reroop_prd_v3_6.md` — Approved 2026-10-24, 법률 검토 조건부 (L392). v3.5와 줄 위치가 같다 |
| 함께 읽은 문서 | `SRS_Drafts/00_PRD_분석.md`, `SRS_Drafts/01_SRS_RELOOP_scope_v0_1.md` |
| 범위 | Story 1~6(§6-3)과 관리 기능(FR-07 계정·관리, FR-08 상태, FR-09 메뉴 관리, FR-10 제작 기록, FR-11 운영자 도구, FR-12 개인정보)을 기능 요구사항으로, §6-7 기준과 콘텐츠·측정 기준을 비기능 요구사항으로 정리 |

### 작성 규칙

| # | 규칙 | 이 문서에서 지킨 방법 |
|---|---|---|
| 1 | 하나의 요구사항에는 하나의 책임만 둔다 | 저장·검증·표시·상태 변경을 서로 다른 요구사항으로 나눴다 |
| 2 | PRD에 없는 기능과 수치를 넣지 않는다 | 모든 수치는 PRD 줄을 출처로 단다. v0.2에서 PRD 본문에 없던 세부 규칙 13개는 결정 D-64로 PRD v3.6에 넣었고, 해당 규칙에 `(PRD v3.6 L###, D-64)`를 달았다 (9장) |
| 3 | Must와 Won't 범위를 유지한다 | 우선순위는 그 요구사항의 근거가 되는 PRD FR의 MoSCoW를 따른다. MVP 이후(Won't) 기능은 요구사항으로 쓰지 않고 1-4에 ID만 남긴다 |
| 4 | 정상 흐름과 주요 실패 흐름을 포함한다 | 모든 기능 요구사항에 정상 AC와 실패 AC를 하나 이상 둔다 |
| 5 | 모든 요구사항에 PRD 출처를 연결한다 | Source 칸에 PRD 줄 번호·섹션·AC를 적는다 |
| 6 | 결정되지 않은 내용은 Open Questions에 남긴다 | `[결정 필요]` 표시 후 10장 OQ ID를 단다 |

### 출처 표기

| 표기 | 뜻 |
|---|---|
| `L###` | `reroop_prd_v3_6.md` 줄 번호 |
| `FR-xx`, `§6-x`, `OOS-n` | PRD 기능 요구사항, 섹션, 6-9 Out of Scope 번호 |
| `M1-N1`, `S5-F1` | §6-3 Story별 AC (M = Must Story 1~4, S = Should Story 5~6, N = 정상, F = 실패) |
| `RISK-0n` | §6-10 리스크 (나온 순서) |
| `D-xx` | PRD 본문에 인용된 결정 ID |
| `SC-xx`, `AS-xx`, `CON-xx` | `01_SRS_RELOOP_scope_v0_1.md`의 범위·가정·제약 ID |

### ID 규칙

| 형식 | 뜻 |
|---|---|
| `REQ-FUNC-{영역}-nnn` | 기능 요구사항. 영역: INTAKE(의뢰 등록), JUDGE(제작판정), PRICE(메뉴·가격), PRESERVE(보존 합의), CASE(사례), STATUS(상태 안내), STATE(의뢰 상태), AUTH(계정), ADMIN(운영·관리) |
| `REQ-NFR-{범주}-nnn` | 비기능 요구사항. 범주: PERF, AVAIL, SEC, PRIV, ACC, CONTENT, OBS(측정) |
| ID 안정성 | 승인된 SRS(`05_SRS_RELOOP_v1_6.md`)와 같은 의미의 요구사항은 같은 ID를 쓴다. 퇴역한 ID(REQ-NFR-SEC-003)는 다시 쓰지 않는다 |

### 검증 방법

| 방법 | 뜻 |
|---|---|
| Test | 정해진 입력으로 실행해 결과를 확인 |
| Inspection | 화면·문서·데이터를 사람이 점검 |
| Demonstration | 실제 동작을 보여주고 기록 |
| Analysis | 기록 데이터를 계산해 기준 충족을 판단 |

---

## 1. 요구사항 개요

### 1-1. Story·관리 기능 → 요구사항

| PRD 출처 | MoSCoW | 요구사항 |
|---|---|---|
| Story 1 단계형 의류정보 등록 (FR-01, M1) | Must | INTAKE-001~009, PRESERVE-001 |
| Story 2 표준 제작판정 (FR-02, M2) | Must | JUDGE-001~007, INTAKE-010, STATE-003 (JUDGE-008은 Should) |
| Story 3 가격·추가비용 공개 (FR-03, M3) + 메뉴 관리 (FR-09) | Must | PRICE-001~009 |
| Story 4 제작 전 보존 합의 (FR-04, M4) + 제작 기록 (FR-10) | Must | PRESERVE-002~009, STATE-004 |
| Story 5 사례 카드 (FR-05, S5) | Should | CASE-001·002, ADMIN-002·006 |
| Story 6 접수·상태 안내 (FR-06, S6) | Should | STATUS-001 |
| 의뢰 상태·종료 (FR-08) | Must | STATE-001·002, ADMIN-005 |
| 계정·관리 (FR-07) | Must | AUTH-001~004, ADMIN-009, ADMIN-012 |
| 운영자 도구 (FR-11), 운영자 권한 (§6-7 L294, §6-8 L311) | Should / Must | ADMIN-007 (Should), ADMIN-001·004 (Must) |
| 개인정보·보안 (FR-12), §6-7 | Must | INTAKE-007·008·009, NFR SEC·PRIV |

### 1-2. 개수

| 구분 | Must | Should | 합계 |
|---|---|---|---|
| 기능 요구사항 (MVP) | 48 | 7 | 55 |
| 비기능 요구사항 | 10 | 15 | 25 |

### 1-3. 기능 요구사항 목록

| ID | 이름 | Priority | Source 요약 |
|---|---|---|---|
| REQ-FUNC-INTAKE-001 | 의뢰 제출 | Must | FR-01, M1-N1 |
| REQ-FUNC-INTAKE-002 | 필수 항목 검증 | Must | FR-01 상세 L239, M1-F1 |
| REQ-FUNC-INTAKE-003 | 제작판정 대기 상태로 저장 | Must | M1-N1 |
| REQ-FUNC-INTAKE-004 | 업로드 실패 시 입력 유지 | Must | L240 |
| REQ-FUNC-INTAKE-005 | 해당 크리에이터의 의뢰 열람 | Must | M1-N2 |
| REQ-FUNC-INTAKE-006 | 고객 본인 의뢰 조회 | Must | FR-06, L298 |
| REQ-FUNC-INTAKE-007 | 제출 사진 소유 확인 | Must | M1-F2, FR-12 |
| REQ-FUNC-INTAKE-008 | 개인정보 수집·이용 동의 | Must | M1-N1, FR-12, L299 |
| REQ-FUNC-INTAKE-009 | 원본 분실·파손 책임 안내 표시 | Must | FR-12, OOS-6, L355 |
| REQ-FUNC-INTAKE-010 | 추가정보 제출 | Must | M2-N3, L244 |
| REQ-FUNC-PRESERVE-001 | 보존 요소 지정 | Must | FR-01 상세 L239, M4-N1 |
| REQ-FUNC-JUDGE-001 | 판정값 단일 선택 | Must | FR-02, L243 |
| REQ-FUNC-JUDGE-002 | '제작 가능' 판정 기록 | Must | M2-N1 |
| REQ-FUNC-JUDGE-003 | '조건부 가능' 판정 기록 | Must | M2-N2 |
| REQ-FUNC-JUDGE-004 | '불가' 판정 기록 | Must | M2-F2, L243 |
| REQ-FUNC-JUDGE-005 | 판정 완료 검증 | Must | M2-F1 |
| REQ-FUNC-JUDGE-006 | 추가정보 요청 기록 | Must | M2-N3, L244 |
| REQ-FUNC-JUDGE-007 | 판정 결과 고객 제공 | Must | FR-02, FR-06 L260 |
| REQ-FUNC-JUDGE-008 | '사진만으로 판단 불가' 표시 | Should | L244, RISK-02 L349, §6-11 L375 |
| REQ-FUNC-PRICE-001 | 메뉴 가격 정보 표시 | Must | M3-N1 |
| REQ-FUNC-PRICE-002 | 가격 미등록 메뉴 공개 차단 | Must | M3-F1, L247 |
| REQ-FUNC-PRICE-003 | 예상가격 변경 표시 | Must | M3-N2 |
| REQ-FUNC-PRICE-004 | 최초 표시가격 보존 | Must | L248, FR-09 |
| REQ-FUNC-PRICE-005 | 크리에이터 메뉴 등록·수정 | Must | FR-09 L233 |
| REQ-FUNC-PRICE-006 | 공개 메뉴 목록 | Must | FR-09 L233, L267 |
| REQ-FUNC-PRICE-007 | 메뉴 비공개 전환 | Must | FR-09 L233 |
| REQ-FUNC-PRICE-008 | 예상가격 변경 저장 (사유 필수) | Must | M3-N2, L248 |
| REQ-FUNC-PRICE-009 | 변경금액 계산 | Must | M3-N2, L248, §6-6 L284 |
| REQ-FUNC-PRESERVE-002 | 요소별 보존 판정 | Must | FR-04, L251 |
| REQ-FUNC-PRESERVE-003 | '보존 가능' 판정의 제작조건 기록 | Must | M4-N1 |
| REQ-FUNC-PRESERVE-004 | '조건부 가능' 판정의 변경 범위 기록 | Must | M4-N2 |
| REQ-FUNC-PRESERVE-005 | 고객 동의 기록 | Must | M4-N2, L251 |
| REQ-FUNC-PRESERVE-006 | 제작 시작 차단 | Must | M4-F1, M4-F2 |
| REQ-FUNC-PRESERVE-007 | 동의 내용 보존 | Must | L251 |
| REQ-FUNC-PRESERVE-008 | 판정 변경 시 동의 무효화 | Must | M3-N2, M4-F2, L252 |
| REQ-FUNC-PRESERVE-009 | 보존 판정의 고객 표시 | Must | L252, M4-N3 |
| REQ-FUNC-CASE-001 | 사례 카드 표시 | Should | S5-N1, FR-05 |
| REQ-FUNC-CASE-002 | 미확인 항목 표시 | Should | S5-F1, L256 |
| REQ-FUNC-STATUS-001 | 의뢰 진행 상태 표시 | Should | S6, FR-06 상세 L259 |
| REQ-FUNC-STATE-001 | 의뢰 상태 전이 규칙 | Must | FR-08 L232 |
| REQ-FUNC-STATE-002 | 고객의 취소·진행 안 함 | Must | FR-08, §6-5 L270 |
| REQ-FUNC-STATE-003 | '불가' 판정 시 종료 | Must | M2-F2 |
| REQ-FUNC-STATE-004 | 제작 완료 기록 | Must | FR-10 L234 |
| REQ-FUNC-AUTH-001 | 역할별 로그인과 비로그인 조회 | Must | FR-07, L298 (D-63) |
| REQ-FUNC-AUTH-002 | 고객 자가 가입 | Must | FR-07 L231 |
| REQ-FUNC-AUTH-003 | 크리에이터·운영자 초대 가입 | Must | FR-07 L231 |
| REQ-FUNC-AUTH-004 | 고객 탈퇴 | Must | FR-07 L231, L299 |
| REQ-FUNC-ADMIN-001 | 승인된 운영자의 의뢰 열람 | Must | §6-7 L294·L298 |
| REQ-FUNC-ADMIN-002 | 사례 시드 데이터 입력 | Should | FR-05 상세 L255, FR-11 L235 |
| REQ-FUNC-ADMIN-004 | 운영자 판정 입력 금지 | Must | §6-8 L311, L244 |
| REQ-FUNC-ADMIN-005 | 무응답 의뢰 종료 | Must | L244, FR-08 L232 |
| REQ-FUNC-ADMIN-006 | 사례 사진 사용 동의 확인 | Should | FR-05 L229, L255, FR-11 |
| REQ-FUNC-ADMIN-007 | 운영자 최소 의뢰 목록 | Should | FR-11 L235 |
| REQ-FUNC-ADMIN-009 | 운영자 해제 | Must | FR-07 L231 |
| REQ-FUNC-ADMIN-012 | 고객·크리에이터 계정 비활성화·재활성화 | Must | FR-07 L231 |

### 1-4. MVP 이후 (Won't) — 요구사항으로 쓰지 않음

| ID (예약) | 기능 | 대체 | PRD 출처 |
|---|---|---|---|
| REQ-FUNC-INTAKE-011 | 고객당 하루 제출 수 제한 | 운영자 감시 | OOS-16 L335, L301 |
| REQ-FUNC-INTAKE-012 | 제출 후 의뢰 수정 (도입 시에도 메뉴 변경 불가) | 취소 후 재제출 | OOS-17 L336, L225 |
| REQ-FUNC-PRESERVE-010 | 고객 재검토 요청 | 운영자 전달, 크리에이터가 '판정 완료'에서 수정 | OOS-18 L337, L206 |
| REQ-FUNC-ADMIN-008 | 새 의뢰 이메일 알림 | 운영자 목록 하루 2회 확인 | OOS-19 L338 |
| REQ-FUNC-ADMIN-010 | 사례 수정·내림 화면 | 시드 데이터 직접 수정 | OOS-20 L339 |
| REQ-FUNC-ADMIN-011 | 감사 로그 열람 화면 | 개발자 조회 | OOS-20 L339, L300 |

> 그 밖의 Out of Scope(일정 관리, 검색·추천, AI 진단, 자동 견적, 결제, 채팅 등)는 `01_SRS_RELOOP_scope_v0_1.md` 2.2를 따른다. REQ-FUNC-ADMIN-003(운영자 수동 상태 안내)은 운영 절차로 넘어가 요구사항이 아니며 ID를 다시 쓰지 않는다.

---

## 2. 기능 요구사항 — Story 1 단계형 의류정보 등록 (Must)

> Story 1 (L179): 리디자인을 의뢰하려는 고객으로서, 내 옷의 정보와 남기고 싶은 요소를 한 번 제출하고 싶다.

#### REQ-FUNC-INTAKE-001 의뢰 제출

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 로그인한 고객이 공개된 메뉴 하나를 골라 의류 사진·소재·손상 상태·보존 요소·희망 결과물을 하나의 양식으로 제출하면 의뢰 1건으로 저장해야 한다 |
| Priority | Must |
| Source | FR-01 L225, M1-N1 L180, §6-5 L268 |
| Input | 선택한 메뉴, 의류 사진(1~10장), 소재, 손상 상태, 보존 요소(PRESERVE-001), 희망 결과물, 크기(선택), 개인정보 동의(INTAKE-008) |
| Preconditions | 고객이 로그인했다 (AUTH-001). 선택한 메뉴가 공개 상태다 |
| Processing Rules | 1) INTAKE-002(필수 항목), INTAKE-007(사진 소유), INTAKE-008(동의)을 모두 통과해야 저장한다. 2) 입력 전체를 의뢰 1건에 묶어 저장한다. 3) 의뢰의 해당 크리에이터를 선택한 메뉴의 크리에이터로 기록한다 (L181, L268). 4) 제출 시각을 기록한다 (OBS-001) |
| Output | 저장된 의뢰 1건, 제출 성공 응답 |
| Exceptions | 검증 실패 → INTAKE-002·007·008의 거부. 비공개 메뉴 선택 → 거부. 저장 실패 → 의뢰를 만들지 않고 실패 응답 (AVAIL-001) |
| Acceptance Criteria | AC1 (정상): Given 로그인한 고객이 공개 메뉴를 골랐고 When 필수 항목을 모두 입력하고 동의해 제출하면 Then 의뢰 1건이 다섯 항목과 함께 저장된다. <br>AC2 (실패): Given 저장 중 오류가 났고 When 제출하면 Then 실패 응답이 오고 의뢰는 만들어지지 않는다. <br>AC3 (실패): Given 선택한 메뉴가 비공개로 바뀌었고 When 제출하면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-INTAKE-002 필수 항목 검증

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 필수 항목이 하나라도 비었거나 사진 장수·형식·크기가 기준을 벗어나면 제출을 완료하지 않고 빠지거나 잘못된 항목을 모두 표시해야 한다 |
| Priority | Must |
| Source | FR-01 상세 L239, M1-F1 L182 |
| Input | INTAKE-001의 입력값 |
| Preconditions | 고객이 제출을 시도했다 |
| Processing Rules | 1) 필수 = 선택한 메뉴, 사진 1~10장, 소재, 손상 상태, 보존 요소 1개 이상, 희망 결과물. 크기는 선택 (L239). 2) 사진은 JPG·PNG·HEIC, 장당 10MB 이하 (L239). 3) 문제가 있는 항목을 한 번에 모두 표시한다 |
| Output | 통과 시 INTAKE-001 진행, 실패 시 항목 목록 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 소재와 희망 결과물을 비웠고 When 제출하면 Then 의뢰가 만들어지지 않고 두 항목이 모두 표시된다. <br>AC2 (실패): Given 사진이 0장 또는 11장이고 When 제출하면 Then 거부된다. <br>AC3 (정상): Given 크기만 비웠고 When 제출하면 Then 진행된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-INTAKE-003 제작판정 대기 상태로 저장

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 의뢰가 정상 저장되면 그 의뢰의 상태를 '제작판정 대기'로 설정해야 한다 |
| Priority | Must |
| Source | M1-N1 L180, FR-08 L232 |
| Input | INTAKE-001로 저장된 의뢰 |
| Preconditions | 저장이 성공했다 |
| Processing Rules | 저장과 같은 처리 단위에서 상태를 '제작판정 대기'로 기록한다. 이후 상태는 STATE-001을 따른다 |
| Output | '제작판정 대기' 상태의 의뢰 |
| Exceptions | 저장 실패 → 상태도 기록하지 않음 |
| Acceptance Criteria | AC1 (정상): Given 의뢰가 저장됐고 When 상태를 조회하면 Then '제작판정 대기'다. <br>AC2 (실패): Given 저장이 실패했고 When 조회하면 Then 의뢰가 없다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-INTAKE-004 업로드 실패 시 입력 유지

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 사진 업로드가 실패해도 고객이 같은 작성 화면을 떠나기 전까지 사진을 뺀 입력값과 이미 성공한 사진을 유지해야 한다 |
| Priority | Must |
| Source | FR-01 상세 L240 (D-16) |
| Input | 업로드 실패 시점까지의 입력값 |
| Preconditions | 고객이 의뢰 작성 화면에 있다 |
| Processing Rules | 1) 업로드 실패를 알린다. 2) 메뉴 선택, 소재, 손상 상태, 보존 요소, 희망 결과물, 크기와 성공한 사진을 유지한다 |
| Output | 실패 안내, 유지된 입력값 |
| Exceptions | 화면을 떠나거나 브라우저를 닫은 뒤의 복원은 하지 않는다 (L240) |
| Acceptance Criteria | AC1 (실패): Given 사진 업로드가 실패했고 When 화면을 확인하면 Then 실패 안내와 함께 다른 입력값이 남아 있다. <br>AC2 (정상): Given 그 상태에서 When 사진만 다시 올려 제출하면 Then 다른 항목을 다시 입력하지 않고 제출된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-INTAKE-005 해당 크리에이터의 의뢰 열람

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 의뢰를 열면 제출된 사진·소재·손상 상태·보존 요청·희망 결과물을 그 의뢰 안에서 모두 보여줘야 한다 |
| Priority | Must |
| Source | M1-N2 L181, §6-7 L298 |
| Input | 의뢰 식별자, 열람 요청자 |
| Preconditions | 요청자가 그 의뢰의 해당 크리에이터다 (PRIV-001) |
| Processing Rules | 1) 제출 항목 전체를 한 의뢰 화면에 보여준다. 2) 고객 휴대폰 번호는 의뢰가 '고객 확인 완료'에 처음 도달한 뒤에만 보여준다 (L298, D-60). 3) 첫 열람이면 STATE-001에 따라 '검토 중'으로 바꾼다 (FR-06 상세 L259, S6-N1) |
| Output | 의뢰 상세 |
| Exceptions | 다른 크리에이터 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 해당 크리에이터가 When 의뢰를 열면 Then 다섯 항목이 모두 보인다. <br>AC2 (실패): Given 다른 크리에이터가 When 의뢰를 열면 Then 거부된다. <br>AC3 (정상): Given 고객이 아직 동의하지 않았고 When 해당 크리에이터가 열면 Then 휴대폰 번호는 보이지 않는다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-INTAKE-006 고객 본인 의뢰 조회

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 로그인해 자신이 제출한 의뢰의 내용과 판정·가격·보존 조건을 시스템 화면에서 확인할 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-06 상세 L260, §6-5 L270, §6-7 L298 |
| Input | 로그인한 고객, 의뢰 식별자 |
| Preconditions | 고객이 로그인했다 |
| Processing Rules | 1) 고객 본인의 의뢰만 보여준다. 2) 무엇을 보여줄지는 JUDGE-007, PRICE-003, PRESERVE-009, STATUS-001이 정한다 |
| Output | 고객 본인의 의뢰 정보 |
| Exceptions | 다른 고객의 의뢰 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 고객이 When 본인 의뢰를 열면 Then 제출 내용이 보인다. <br>AC2 (실패): Given 고객 B가 When 고객 A의 의뢰를 열면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-INTAKE-007 제출 사진 소유 확인

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 의뢰에 쓰인 사진이 모두 제출하는 고객 본인이 올린 사진인지 확인하고, 아니면 제출을 거부해야 한다 |
| Priority | Must |
| Source | M1-F2 L183, FR-12 L236 |
| Input | 제출에 쓰인 사진 목록, 제출 고객 |
| Preconditions | 사진이 업로드돼 있다 |
| Processing Rules | 1) 사진마다 올린 고객과 제출 고객을 비교한다. 2) 하나라도 다르면 의뢰를 만들지 않는다. 3) 다른 고객의 사진이 있다는 사실을 드러내지 않는다 (없는 사진과 같은 응답) (PRD v3.6 L183, D-64) |
| Output | 통과 또는 거부 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 고객 A가 고객 B의 사진을 넣었고 When 제출하면 Then 의뢰가 만들어지지 않는다. <br>AC2 (정상): Given 본인 사진만 넣었고 When 제출하면 Then 통과한다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-INTAKE-008 개인정보 수집·이용 동의

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 개인정보 수집·이용에 동의해야만 의뢰를 제출할 수 있게 하고, 동의 시각을 의뢰에 기록해야 한다 |
| Priority | Must |
| Source | M1-N1 L180, FR-12 L236, §6-7 L299 |
| Input | 동의 여부 |
| Preconditions | 제출 화면에 동의 안내가 표시돼 있다 |
| Processing Rules | 1) 동의하지 않으면 의뢰를 만들지 않는다. 2) 동의 시각을 남긴다. 3) 동의문 내용(목적·항목·보관 기간·거부 권리)은 `[결정 필요]` (OQ-06, 법률 검토). 4) 동의한 안내문 버전을 남긴다 (PRD v3.6 L236, D-64) |
| Output | 동의가 기록된 의뢰 또는 거부 |
| Exceptions | 동의 없음 → 거부 |
| Acceptance Criteria | AC1 (실패): Given 동의하지 않았고 When 제출하면 Then 의뢰가 만들어지지 않고 동의 안내가 표시된다. <br>AC2 (정상): Given 동의했고 When 제출하면 Then 동의 시각이 기록된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-INTAKE-009 원본 분실·파손 책임 안내 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 의뢰 제출 전에 "원본 분실·파손은 크리에이터와 고객이 직접 해결하며 플랫폼은 책임지지 않는다"는 안내를 개인정보 동의 화면에 함께 표시해야 한다 |
| Priority | Must |
| Source | FR-12 L236, OOS-6 L325, §6-5 L268, RISK-04 L355 (D-25, D-52) |
| Input | 없음 |
| Preconditions | 고객이 제출 화면에 있다 |
| Processing Rules | 1) 안내를 동의 화면 안에 함께 표시한다. 2) 별도 확인란을 두지 않는다 (L268, L355). 3) 문구의 효력은 `[결정 필요]` (OQ-06, 법률 검토 Q17) |
| Output | 안내가 포함된 동의 화면 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 고객이 제출 화면을 열었고 When 동의 영역을 보면 Then 책임 안내 문구가 함께 보인다. <br>AC2 (실패 방지): Given 안내 문구가 빠진 화면 배포본이 있고 When 출시 전 점검하면 Then 점검에서 걸린다 |
| Verification Method | Inspection (AC1·AC2) |

#### REQ-FUNC-PRESERVE-001 보존 요소 지정

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 남기고 싶은 요소를 로고·프린트·포켓·패턴·기타에서 1개 이상 고르고, 요소마다 위치·설명과 필수 여부를 적게 해야 한다 |
| Priority | Must |
| Source | FR-01 상세 L239, M4-N1 L201, FR-04 L228 |
| Input | 요소 종류, 위치·설명, 필수 여부 |
| Preconditions | 고객이 의뢰를 작성 중이다 |
| Processing Rules | 1) 요소는 1개 이상 (L239). 2) 요소마다 위치·설명을 적는다 (L239). 3) 필수 표시는 0개여도 된다 (PRD v3.6 L239, D-64) |
| Output | 의뢰에 기록된 보존 요소 목록 |
| Exceptions | 요소 0개 → INTAKE-002로 거부 |
| Acceptance Criteria | AC1 (정상): Given 로고를 필수로 지정했고 When 제출하면 Then 요소와 필수 여부가 기록된다. <br>AC2 (실패): Given 요소를 하나도 고르지 않았고 When 제출하면 Then 의뢰가 만들어지지 않는다 |
| Verification Method | Test (AC1·AC2) |

---

## 3. 기능 요구사항 — Story 2 표준 제작판정 (Must)

> Story 2 (L186): 고객으로서, 내 옷이 제작 가능한지와 어떤 조건이 필요한지를 동일한 기준으로 확인하고 싶다.

#### REQ-FUNC-JUDGE-001 판정값 단일 선택

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 의뢰마다 판정값을 '제작 가능', '조건부 가능', '불가' 중 정확히 하나로 고르게 해야 한다 |
| Priority | Must |
| Source | FR-02 L226, FR-02 상세 L243 |
| Input | 의뢰 식별자, 판정값 |
| Preconditions | 요청자가 해당 크리에이터다 (ADMIN-004). 의뢰가 판정 입력을 허용하는 상태다 (STATE-001) |
| Processing Rules | 1) 세 값 외의 값은 받지 않는다. 2) '추가정보 요청'은 판정값이 아니라 의뢰 상태다 (L244). 3) 제작 시작 뒤에는 판정을 입력·변경할 수 없다 (OOS-15 L334) |
| Output | 판정값이 선택된 판정 |
| Exceptions | 세 값 외 → 거부. 제작 시작 뒤 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 해당 크리에이터가 When 세 값 중 하나를 고르면 Then 판정에 기록된다. <br>AC2 (실패): Given 판정값을 고르지 않았고 When 완료를 시도하면 Then 완료되지 않는다. <br>AC3 (실패): Given 의뢰가 '제작 시작' 상태이고 When 판정을 입력하면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-JUDGE-002 '제작 가능' 판정 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '제작 가능' 판정을 예상가격 범위와 적용조건과 함께 저장해야 한다 |
| Priority | Must |
| Source | M2-N1 L187, L243, L247 |
| Input | 판정값 '제작 가능', 예상가격 범위(하한·상한), 적용조건 |
| Preconditions | JUDGE-001의 전제와 같음 |
| Processing Rules | 1) 가격 범위와 적용조건이 모두 있어야 완료된다 (JUDGE-005). 2) 금액은 원 단위 정수, 범위는 하한 ≤ 상한 (L247) |
| Output | 저장된 '제작 가능' 판정 |
| Exceptions | 가격 범위·적용조건 누락 → JUDGE-005로 완료 불가. 하한 > 상한 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '제작 가능'과 가격 범위·적용조건을 입력했고 When 완료하면 Then 셋이 함께 저장된다. <br>AC2 (실패): Given 가격 범위를 비웠고 When 완료하면 Then 완료되지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-JUDGE-003 '조건부 가능' 판정 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '조건부 가능' 판정을 조건부 사유, 추가조건, 예상가격 범위와 함께 저장해야 한다 |
| Priority | Must |
| Source | M2-N2 L188, L243 |
| Input | 판정값 '조건부 가능', 조건부 사유, 추가조건, 예상가격 범위 |
| Preconditions | JUDGE-001의 전제와 같음 |
| Processing Rules | 사유·추가조건·가격 범위가 모두 있어야 완료된다 (JUDGE-005) |
| Output | 저장된 '조건부 가능' 판정 |
| Exceptions | 하나라도 누락 → 완료 불가 |
| Acceptance Criteria | AC1 (정상): Given 세 항목을 모두 입력했고 When 완료하면 Then 저장된다. <br>AC2 (실패): Given 사유와 추가조건을 비웠고 When 완료하면 Then 완료되지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-JUDGE-004 '불가' 판정 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '불가' 판정을 불가 사유와 함께, 예상가격 범위 없이 저장할 수 있어야 한다 |
| Priority | Must |
| Source | M2-F2 L190, FR-02 L226, L243 (D-22) |
| Input | 판정값 '불가', 불가 사유 |
| Preconditions | JUDGE-001의 전제와 같음 |
| Processing Rules | 1) 가격 범위를 요구하지 않는다. 2) 불가 사유는 필수다. 3) 완료되면 STATE-003으로 의뢰를 종료한다 |
| Output | 저장된 '불가' 판정 |
| Exceptions | 불가 사유 누락 → 완료 불가 |
| Acceptance Criteria | AC1 (정상): Given '불가'와 사유를 입력했고 When 완료하면 Then 가격 범위 없이 저장된다. <br>AC2 (실패): Given 사유를 비웠고 When 완료하면 Then 완료되지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-JUDGE-005 판정 완료 검증

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 판정값별 필수 항목이 하나라도 비어 있으면 판정 완료를 막고 빈 항목을 표시해야 한다 |
| Priority | Must |
| Source | M2-F1 L189, M2-N2 L188, M2-F2 L190, L243 |
| Input | 판정 초안 |
| Preconditions | 크리에이터가 완료를 시도했다 |
| Processing Rules | 필수: '제작 가능' → 가격 범위·적용조건 / '조건부 가능' → 사유·추가조건·가격 범위 / '불가' → 불가 사유 |
| Output | 완료된 판정 또는 빈 항목 목록 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 판정값만 골랐고 When 완료하면 Then 완료되지 않고 빈 항목이 표시된다. <br>AC2 (정상): Given 필수 항목을 모두 채웠고 When 완료하면 Then 완료로 저장되고 의뢰가 '판정 완료'가 된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-JUDGE-006 추가정보 요청 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 사진만으로 판단할 수 없어 추가정보를 요청하면 요청 내용을 의뢰에 기록하고 상태를 '추가정보 요청'으로 바꿔야 한다 |
| Priority | Must |
| Source | M2-N3 L191, FR-02 L226, L244 |
| Input | 의뢰 식별자, 요청 내용 |
| Preconditions | 해당 크리에이터다. 의뢰가 판정 완료 전이다 (STATE-001) |
| Processing Rules | 1) 요청 내용과 시각을 남긴다. 2) 상태를 '추가정보 요청'으로 바꾼다. 3) 의뢰별 요청 횟수를 셀 수 있게 남긴다 (OBS-003). 4) 운영자는 요청을 대신하지 않는다 (L244) |
| Output | 추가정보 요청이 기록된 의뢰 |
| Exceptions | 요청 내용 없음 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '검토 중' 의뢰에서 When 크리에이터가 요청하면 Then 요청이 기록되고 상태가 '추가정보 요청'이 된다. <br>AC2 (실패): Given 요청 내용을 비웠고 When 요청하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-INTAKE-010 추가정보 제출

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '추가정보 요청' 상태인 본인 의뢰에 고객이 사진·설명을 추가로 제출하면 응답으로 기록하고 의뢰를 '검토 중'으로 되돌려야 한다 |
| Priority | Must |
| Source | M2-N3 L191, L244, FR-02 L226 |
| Input | 추가 사진(0~10장), 설명 |
| Preconditions | 본인 의뢰이고 '추가정보 요청' 상태다 |
| Processing Rules | 1) 사진·설명 중 하나 이상 있어야 한다. 2) 추가 사진은 INTAKE-002 사진 기준과 INTAKE-007 소유 확인을 따른다. 3) 응답을 해당 요청에 연결해 남긴다 |
| Output | '검토 중' 상태의 의뢰 |
| Exceptions | 사진·설명 모두 없음 → 거부. 상태가 '추가정보 요청'이 아님 → 거부. 남의 의뢰 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '추가정보 요청' 상태에서 When 사진 2장과 설명을 제출하면 Then 응답이 기록되고 '검토 중'이 된다. <br>AC2 (실패): Given '검토 중' 상태에서 When 추가 제출하면 Then 거부된다. <br>AC3 (실패): Given 사진·설명을 모두 비웠고 When 제출하면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-JUDGE-007 판정 결과 고객 제공

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 완료된 판정의 판정값, 예상가격 범위, 조건을 고객이 시스템 화면에서 같은 형식으로 확인할 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-02 L226, FR-06 상세 L260, §6-5 L270 |
| Input | 완료된 판정 |
| Preconditions | 고객이 본인 의뢰를 연다 (INTAKE-006) |
| Processing Rules | 1) 판정값, 가격 범위(해당 시), 적용조건 또는 조건부 사유·추가조건 또는 불가 사유를 같은 형식으로 보여준다. 2) 운영자의 문자·메신저는 확인 요청만 한다 (L260) |
| Output | 고객 화면의 판정 결과 |
| Exceptions | 판정이 완료되지 않았으면 판정 결과를 보여주지 않는다 |
| Acceptance Criteria | AC1 (정상): Given 판정이 완료됐고 When 고객이 의뢰를 열면 Then 판정값·가격 범위·조건이 보인다. <br>AC2 (실패): Given 판정이 완료되지 않았고 When 고객이 열면 Then 판정 결과가 보이지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-JUDGE-008 '사진만으로 판단 불가' 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 추가정보 요청이 1회 이상 있었던 의뢰를 '사진만으로 판단 불가' 의뢰로 표시해야 한다 |
| Priority | Should |
| Source | FR-02 상세 L244 (D-62), RISK-02 L349, RISK-05 L358, §6-11 L375 |
| Input | 의뢰의 추가정보 요청 기록 |
| Preconditions | 의뢰에 판정 기록이 있다 |
| Processing Rules | 추가정보 요청이 1회 이상이면 자동으로 표시한다. 크리에이터가 직접 표시하는 기능은 PRD에 없다 |
| Output | 의뢰의 표시 값 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 추가정보 요청이 1회 있었고 When 판정이 완료되면 Then 표시된다. <br>AC2 (실패 방지): Given 추가정보 요청이 없었고 When 판정이 완료되면 Then 표시되지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-STATE-003 '불가' 판정 시 종료

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 판정이 '불가'로 완료되면 의뢰를 종료하고 종료 사유를 '불가 판정'으로 기록해야 한다 |
| Priority | Must |
| Source | M2-F2 L190, FR-08 L232 |
| Input | '불가'로 완료된 판정 |
| Preconditions | JUDGE-004·005를 통과했다 |
| Processing Rules | 1) 상태를 '종료', 사유를 '불가 판정'으로 남긴다. 2) 종료 뒤에는 판정을 바꿀 수 없다 (STATE-001). 3) 고객은 종료된 의뢰와 불가 사유를 계속 볼 수 있다 (INTAKE-006) |
| Output | 종료된 의뢰 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given '불가'로 완료했고 When 상태를 보면 Then '종료(불가 판정)'다. <br>AC2 (실패): Given 종료된 의뢰에서 When 판정을 바꾸려 하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

---

## 4. 기능 요구사항 — Story 3 가격·추가비용 공개와 메뉴 관리 (Must)

> Story 3 (L194): 고객으로서, 제작을 의뢰하기 전에 기본가격과 추가비용 조건을 확인하고 싶다. 메뉴는 크리에이터가 직접 관리한다 (FR-09 L233).

#### REQ-FUNC-PRICE-001 메뉴 가격 정보 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 공개된 메뉴 상세에 기본가격 또는 가격 범위와 추가비용 발생조건(또는 '추가비용 없음')을 표시해야 한다 |
| Priority | Must |
| Source | M3-N1 L195, FR-03 L227, L247 |
| Input | 메뉴 식별자 |
| Preconditions | 메뉴가 공개 상태다. 로그인하지 않아도 된다 (AUTH-001, L298) |
| Processing Rules | 1) 크리에이터가 입력한 값만 보여준다 (CONTENT-003). 2) 메뉴명·결과물 종류는 함께 보여주고, 설명·예상 제작기간은 있으면 보여준다 (L247, 예상 제작기간은 참고용 L168) |
| Output | 메뉴 상세 |
| Exceptions | 비공개 메뉴 → 보여주지 않는다 |
| Acceptance Criteria | AC1 (정상): Given 공개 메뉴가 있고 When 상세를 열면 Then 가격과 추가비용 조건이 보인다. <br>AC2 (실패): Given 비공개 메뉴이고 When 상세를 열면 Then 보이지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-PRICE-002 가격 미등록 메뉴 공개 차단

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 메뉴명, 결과물 종류, 기본가격 또는 가격 범위, 추가비용 조건(또는 '추가비용 없음') 중 하나라도 없는 메뉴를 공개하지 못하게 해야 한다 |
| Priority | Must |
| Source | M3-F1 L197, FR-03 L227, FR-03 상세 L247·L248 |
| Input | 메뉴 식별자, 공개 요청 |
| Preconditions | 요청자가 그 메뉴의 크리에이터다 |
| Processing Rules | 1) 네 항목을 확인한다. 2) 빠진 항목이 있으면 공개하지 않고 빠진 항목을 표시한다 |
| Output | 공개된 메뉴 또는 거부 |
| Exceptions | 빠진 항목 있음 → 거부 |
| Acceptance Criteria | AC1 (실패): Given 가격이 없고 When 공개하면 Then 공개되지 않는다. <br>AC2 (실패): Given 추가비용 조건이 없고 '추가비용 없음'도 고르지 않았고 When 공개하면 Then 공개되지 않는다. <br>AC3 (정상): Given 가격과 '추가비용 없음'을 골랐고 When 공개하면 Then 공개되고 고객 화면에 '추가비용 없음'이 보인다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRICE-005 크리에이터 메뉴 등록·수정

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 크리에이터가 자기 메뉴를 등록하고 수정할 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-09 L233, FR-03 L227, L247 |
| Input | 메뉴명, 결과물 종류, 기본가격 또는 범위, 추가비용 조건 또는 '추가비용 없음', 설명(선택), 예상 제작기간(선택) |
| Preconditions | 크리에이터로 로그인했다 |
| Processing Rules | 1) 다른 크리에이터의 메뉴는 고칠 수 없다. 2) 금액은 원 단위 정수, 범위는 하한 ≤ 상한 (L247). 3) 메뉴를 고쳐도 이미 제출된 의뢰의 가격 기준은 바뀌지 않는다 (L233, PRICE-004). 4) 새 메뉴는 비공개로 만든다 (PRD v3.6 L233, D-64). 5) 공개 중인 메뉴의 가격을 비우는 수정은 거부한다 (PRICE-002와 같은 기준) |
| Output | 등록·수정된 메뉴 |
| Exceptions | 남의 메뉴 → 거부. 고객·운영자의 등록 시도 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 크리에이터가 When 메뉴를 등록하면 Then 메뉴가 만들어진다. <br>AC2 (실패): Given 크리에이터 B가 When A의 메뉴를 고치면 Then 거부된다. <br>AC3 (실패): Given 공개 메뉴에서 When 가격을 모두 비우면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRICE-006 공개 메뉴 목록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 공개된 메뉴만 기본가격 또는 가격 범위와 함께 목록으로 보여줘야 한다 |
| Priority | Must |
| Source | FR-09 L233, §6-5 L267, FR-03 L227 |
| Input | 없음 |
| Preconditions | 로그인하지 않아도 된다 (L267, L298) |
| Processing Rules | 1) 공개 메뉴만 보여준다. 2) 검색·필터는 두지 않는다 (OOS-2 L321) |
| Output | 공개 메뉴 목록 |
| Exceptions | 공개 메뉴가 없으면 빈 목록 |
| Acceptance Criteria | AC1 (정상): Given 공개 2개·비공개 1개가 있고 When 목록을 열면 Then 공개 2개만 가격과 함께 보인다. <br>AC2 (정상): Given 공개 메뉴가 없고 When 목록을 열면 Then 오류 없이 빈 목록이 보인다. <br>AC3 (실패): Given 공개 메뉴가 비공개로 바뀌었고 When 목록을 열면 Then 그 메뉴가 보이지 않는다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRICE-007 메뉴 비공개 전환

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 크리에이터가 자기 공개 메뉴를 비공개로 바꿀 수 있게 하고, 비공개 메뉴는 새 의뢰에 쓰이지 않게 해야 한다 |
| Priority | Must |
| Source | FR-09 L233 |
| Input | 메뉴 식별자 |
| Preconditions | 그 메뉴의 크리에이터다 |
| Processing Rules | 1) 비공개 메뉴는 목록·상세에서 고객에게 보이지 않는다. 2) 이미 제출된 의뢰는 계속 진행되고 가격 기준도 그대로다 (L233) |
| Output | 비공개 메뉴 |
| Exceptions | 남의 메뉴 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 진행 중 의뢰가 있는 메뉴를 When 비공개하면 Then 목록에서 사라지고 의뢰는 계속된다. <br>AC2 (실패): Given 비공개 메뉴로 When 의뢰를 제출하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-PRICE-004 최초 표시가격 보존

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 제출 시점의 메뉴 표시가격을 의뢰의 최초 표시가격으로 남기고, 이후 예상가격이나 메뉴 가격이 바뀌어도 덮어쓰지 않아야 한다 |
| Priority | Must |
| Source | M3-N2 L196, FR-03 상세 L248, FR-09 L233 (D-08) |
| Input | 제출 시 메뉴 가격 |
| Preconditions | 의뢰가 제출된다 |
| Processing Rules | 1) 메뉴의 기본가격 또는 범위를 의뢰에 복사해 둔다. 2) 범위면 비교 기준은 상한이다 (L248) |
| Output | 의뢰의 최초 표시가격 |
| Exceptions | 덮어쓰기 시도 → 기존 값 유지 |
| Acceptance Criteria | AC1 (정상): Given 예상가격이 한 번 바뀌었고 When 조회하면 Then 최초 표시가격은 그대로다. <br>AC2 (정상): Given 제출 뒤 메뉴 가격이 바뀌었고 When 의뢰를 보면 Then 제출 시점 값이 남아 있다. <br>AC3 (실패): Given 최초 표시가격을 고치려는 요청이 있고 When 처리하면 Then 값이 바뀌지 않는다 |
| Verification Method | Test, Inspection (AC1~AC3) |

#### REQ-FUNC-PRICE-008 예상가격 변경 저장

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 예상가격을 바꿀 때 변경사유가 있어야만 변경을 저장해야 한다 |
| Priority | Must |
| Source | M3-N2 L196, FR-03 상세 L248 |
| Input | 새 예상가격, 변경사유 |
| Preconditions | 해당 크리에이터다. 의뢰가 '판정 완료' 또는 '고객 확인 완료'다 (STATE-001) |
| Processing Rules | 1) 사유가 없으면 저장하지 않는다. 2) 변경 기록을 추가한다 (최초 표시가격은 그대로, PRICE-004). 3) '고객 확인 완료'면 PRESERVE-008로 동의를 무효로 한다 |
| Output | 저장된 가격 변경 기록 |
| Exceptions | 사유 없음 → 거부. 판정 완료 전 또는 제작 시작 뒤 → 거부 (OOS-15). 다른 크리에이터 → 거부 |
| Acceptance Criteria | AC1 (실패): Given 사유를 비웠고 When 가격을 바꾸면 Then 저장되지 않는다. <br>AC2 (실패): Given 의뢰가 '검토 중'이고 When 가격을 바꾸면 Then 거부된다. <br>AC3 (정상): Given '판정 완료'에서 When 사유와 함께 바꾸면 Then 기록이 추가된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRICE-009 변경금액 계산

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 예상가격이 바뀌면 최초 표시가격 대비 변경금액을 계산해야 한다 |
| Priority | Must |
| Source | M3-N2 L196, FR-03 상세 L248, §6-6 L284 |
| Input | 최초 표시가격, 새 예상가격 |
| Preconditions | PRICE-008로 변경이 저장됐다 |
| Processing Rules | 1) 기준가 = 최초 표시가격, 범위면 상한 (L196, L248). 2) 비교가 = 새 예상가격, 범위면 상한 (PRD v3.6 L248, D-64). 3) 변경금액 = 비교가 − 기준가. 4) 차이율(보조 KPI 2)은 OBS-005가 기록한 값으로 분석 때 계산한다 |
| Output | 변경금액 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 최초 5만~8만 원, 새 가격 9만 원이고 When 계산하면 Then 변경금액은 1만 원이다. <br>AC2 (정상): Given 최초 6만 원, 새 가격 6만~7만 원이고 When 계산하면 Then 변경금액은 1만 원이다. <br>AC3 (실패 방지): Given 최초 표시가격이 5만~8만 원이고 When 계산하면 Then 하한(5만 원)이 아니라 상한(8만 원)을 기준가로 쓴다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRICE-003 예상가격 변경 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 예상가격이 최초 표시가격에서 바뀌면 고객 화면에 변경금액과 변경사유를 함께 보여줘야 한다 |
| Priority | Must |
| Source | M3-N2 L196, FR-03 상세 L248 |
| Input | PRICE-008의 변경 기록, PRICE-009의 변경금액 |
| Preconditions | 고객이 본인 의뢰를 연다 |
| Processing Rules | 1) 현재 예상가격, 최초 표시가격, 변경금액, 변경사유를 함께 보여준다. 2) 동의가 무효가 됐으면 다시 동의해야 한다는 사실도 보여준다 (M3-N2) |
| Output | 고객 화면의 가격 변경 정보 |
| Exceptions | 변경이 저장되지 않았으면 기존 가격만 보여준다 |
| Acceptance Criteria | AC1 (정상): Given 가격이 바뀌었고 When 고객이 의뢰를 열면 Then 변경금액과 사유가 함께 보인다. <br>AC2 (실패): Given 변경 저장이 실패했고 When 고객이 열면 Then 변경금액·사유 없이 기존 가격이 보인다 |
| Verification Method | Test (AC1·AC2) |

---

## 5. 기능 요구사항 — Story 4 제작 전 보존 합의와 제작 기록 (Must)

> Story 4 (L200): 아끼는 원본 의류를 맡기는 고객으로서, 원본을 발송하고 재단하기 전에 내가 남기고 싶은 요소가 보존 가능한지 확인하고 싶다.

#### REQ-FUNC-PRESERVE-002 요소별 보존 판정

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 고객이 지정한 보존 요소마다 '보존 가능', '조건부 가능', '불가' 중 정확히 하나를 고르게 해야 한다 |
| Priority | Must |
| Source | FR-04 L228, FR-04 상세 L251 |
| Input | 보존 요소, 판정값 |
| Preconditions | 해당 크리에이터다 (ADMIN-004). 의뢰가 제작 시작 전이다 |
| Processing Rules | 1) 세 값 외는 받지 않는다. 2) 필수 요소가 '불가'여도 판정은 저장한다 (M4-N3) |
| Output | 요소별 보존 판정 |
| Exceptions | 세 값 외 → 거부. 다른 크리에이터·운영자 → 거부. 제작 시작 뒤 → 거부 (OOS-15) |
| Acceptance Criteria | AC1 (정상): Given 요소가 두 개이고 When 각각 판정하면 Then 요소별로 기록된다. <br>AC2 (실패): Given 운영자가 When 보존 판정을 입력하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-PRESERVE-003 '보존 가능' 판정의 제작조건 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '보존 가능'으로 판정된 요소와 그 판정을 의뢰의 제작조건에 기록해야 한다 |
| Priority | Must |
| Source | M4-N1 L201 |
| Input | 보존 요소, '보존 가능' |
| Preconditions | PRESERVE-002로 저장됐다 |
| Processing Rules | 요소명과 판정을 제작조건에 남긴다 |
| Output | 제작조건에 기록된 요소 |
| Exceptions | 판정 저장 실패 → 제작조건에도 남기지 않음 |
| Acceptance Criteria | AC1 (정상): Given 로고를 '보존 가능'으로 판정했고 When 제작조건을 보면 Then 로고와 판정이 있다. <br>AC2 (실패): Given 판정 저장이 실패했고 When 제작조건을 보면 Then 그 요소가 없다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-PRESERVE-004 '조건부 가능' 판정의 변경 범위 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 보존 요소가 '조건부 가능'으로 판정되면 변경 가능 범위 또는 조건이 있어야만 저장해야 한다 |
| Priority | Must |
| Source | M4-N2 L202, FR-04 상세 L252 |
| Input | 보존 요소, '조건부 가능', 변경 범위·조건 |
| Preconditions | PRESERVE-002의 전제와 같음 |
| Processing Rules | 범위·조건이 비면 저장하지 않는다 |
| Output | 범위가 기록된 조건부 판정 |
| Exceptions | 범위·조건 누락 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '조건부 가능'과 범위를 입력했고 When 저장하면 Then 함께 기록된다. <br>AC2 (실패): Given 범위를 비웠고 When 저장하면 Then 저장되지 않는다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-PRESERVE-009 보존 판정의 고객 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 동의하기 전에 요소별 보존 판정과 '조건부 가능' 요소의 변경 범위를 고객 화면에 보여주고, '불가'로 판정된 필수 요소는 강조해야 한다 |
| Priority | Must |
| Source | FR-04 상세 L252, M4-N2 L202, M4-N3 L205 |
| Input | 요소별 보존 판정 |
| Preconditions | 고객이 본인 의뢰를 연다 |
| Processing Rules | 1) 요소마다 판정과 범위를 보여준다. 2) '불가' 필수 요소는 강조하고, 동의하면 그 요소가 보존되지 않는다는 사실을 알린다 (M4-N3). 3) 판정되지 않은 필수 요소가 있으면 그 사실을 보여준다 |
| Output | 고객 화면의 보존 판정 |
| Exceptions | 다른 고객 → 거부 (INTAKE-006) |
| Acceptance Criteria | AC1 (정상): Given 조건부 요소가 있고 When 고객이 동의 화면을 열면 Then 판정과 범위가 보인다. <br>AC2 (정상): Given 필수 요소가 '불가'이고 When 동의 화면을 열면 Then 강조와 미보존 안내가 보인다. <br>AC3 (실패): Given 다른 고객이 When 의뢰를 열면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRESERVE-005 고객 동의 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 현재 판정 내용(제작판정, 예상가격, 요소별 보존 판정)에 동의하면 그 사실을 의뢰에 기록하고 상태를 '고객 확인 완료'로 바꿔야 한다 |
| Priority | Must |
| Source | M4-N2 L202, FR-04 L228, FR-04 상세 L251 (D-05) |
| Input | 본인 의뢰, 동의 행위 |
| Preconditions | 의뢰가 '판정 완료'다. 판정이 '제작 가능' 또는 '조건부 가능'이다. 필수 보존 요소가 모두 판정됐다 |
| Processing Rules | 1) 동의 시각을 남긴다. 2) 동의 내용은 PRESERVE-007로 남긴다. 3) 필수 요소 '불가'가 있어도 동의할 수 있다 (M4-N3) |
| Output | 유효한 동의가 기록된 '고객 확인 완료' 의뢰 |
| Exceptions | 미판정 필수 요소 있음 → 거부. 다른 고객 → 거부. 판정이 '불가' → 거부 (의뢰가 이미 종료) |
| Acceptance Criteria | AC1 (정상): Given 모든 필수 요소가 판정됐고 When 고객이 동의하면 Then 유효한 동의가 기록되고 '고객 확인 완료'가 된다. <br>AC2 (실패): Given 미판정 필수 요소가 있고 When 동의하면 Then 기록되지 않는다. <br>AC3 (실패): Given 고객 B가 When 고객 A의 의뢰에 동의하면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRESERVE-007 동의 내용 보존

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 동의한 시점의 제작판정, 예상가격, 요소별 보존 판정과 변경 범위를 동의 기록과 함께 남기고, 이후 판정이 바뀌어도 그 기록을 고치지 않아야 한다 |
| Priority | Must |
| Source | FR-04 상세 L251 (D-05b), M4-N3 L205 |
| Input | PRESERVE-005의 동의 |
| Preconditions | 동의가 기록됐다 |
| Processing Rules | 1) 동의 시점의 값을 복사해 남긴다. 2) '불가' 필수 요소도 함께 남긴다 (M4-N3) |
| Output | 동의 내용이 담긴 동의 기록 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 동의했고 When 동의 기록을 보면 Then 그때의 판정·가격·요소별 판정이 있다. <br>AC2 (실패 방지): Given 동의 뒤 가격이 바뀌었고 When 동의 기록을 보면 Then 동의 시점 가격이 그대로다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-PRESERVE-008 판정 변경 시 동의 무효화

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 유효한 동의가 있는 의뢰에서 제작판정, 예상가격, 보존 판정 중 하나라도 바뀌면 그 동의를 무효로 하고 의뢰를 '판정 완료'로 되돌려야 한다 |
| Priority | Must |
| Source | M3-N2 L196, M4-F2 L204, FR-04 L228, FR-04 상세 L252 (D-05) |
| Input | 동의 뒤의 판정·가격·보존 판정 변경 |
| Preconditions | 의뢰가 '고객 확인 완료'다 |
| Processing Rules | 1) 동의를 무효로 표시하고 무효 시각과 바뀐 항목을 남긴다. 2) 상태를 '판정 완료'로 되돌린다. 3) 고객 화면에 다시 동의해야 한다는 사실을 보여준다 (PRICE-003). 4) 고객이 다시 동의하면 새 동의 기록을 만든다 |
| Output | 무효가 된 동의, '판정 완료' 의뢰 |
| Exceptions | '제작 시작' 뒤 변경 시도 → 거부 (OOS-15) |
| Acceptance Criteria | AC1 (정상): Given '고객 확인 완료'에서 When 예상가격이 바뀌면 Then 동의가 무효가 되고 '판정 완료'가 된다. <br>AC2 (정상): Given 무효가 된 뒤 When 고객이 다시 동의하면 Then 새 동의가 기록되고 제작을 시작할 수 있다. <br>AC3 (실패): Given '제작 시작' 상태에서 When 판정·가격을 바꾸면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-PRESERVE-006 제작 시작 차단

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 필수 보존 요소의 판정 또는 유효한 고객 동의 중 하나라도 없는 의뢰는 제작 시작을 처리하지 못하게 해야 한다 |
| Priority | Must |
| Source | M4-F1 L203, M4-F2 L204, M4-N2 L202, FR-04 상세 L252 (D-02) |
| Input | 제작 시작 요청 |
| Preconditions | 요청자가 해당 크리에이터다 |
| Processing Rules | 1) 필수 요소가 모두 판정됐는지, 무효가 아닌 동의가 있는지 확인한다. 2) 모두 충족하면 '제작 시작'으로 바꾼다 (STATE-004). 3) 미충족 항목을 알려준다 |
| Output | '제작 시작' 의뢰 또는 거부 |
| Exceptions | 미충족 → 거부. 운영자·고객의 요청 → 거부 (L252, D-02) |
| Acceptance Criteria | AC1 (실패): Given 필수 요소가 미판정이고 When 시작하면 Then 거부된다. <br>AC2 (실패): Given 동의 뒤 가격이 바뀌어 동의가 무효이고 When 시작하면 Then 거부된다. <br>AC3 (정상): Given 판정과 유효한 동의가 있고 When 해당 크리에이터가 시작하면 Then '제작 시작'이 된다. <br>AC4 (실패): Given 조건이 충족됐고 When 운영자가 시작하면 Then 거부된다 |
| Verification Method | Test (AC1~AC4) |

#### REQ-FUNC-STATE-004 제작 완료 기록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 해당 크리에이터가 '제작 시작' 의뢰를 '제작 완료'로 기록하고 완료 시각을 남길 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-10 L234, OOS-1 L320 (D-24a, D-58) |
| Input | 의뢰 식별자 |
| Preconditions | 해당 크리에이터다. 의뢰가 '제작 시작'이다 |
| Processing Rules | 1) 상태를 '제작 완료'로 바꾸고 완료 시각을 남긴다. 2) 일정·지연은 다루지 않는다 (OOS-1). 3) 완료 시각은 개인정보 보존 기간의 시작점이다. 완료 기록이 없으면 제작 시작 후 90일째를 시작점으로 본다 (L234, L299) |
| Output | '제작 완료' 의뢰 |
| Exceptions | '제작 시작'이 아님 → 거부. 해당 크리에이터가 아님 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '제작 시작' 의뢰에서 When 해당 크리에이터가 완료를 기록하면 Then '제작 완료'와 완료 시각이 남는다. <br>AC2 (실패): Given '고객 확인 완료' 의뢰에서 When 완료를 기록하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

---

## 6. 기능 요구사항 — Story 5·6과 의뢰 상태 (Should / Must)

### 6-1. Story 5 Before–After 사례 카드 (Should)

> Story 5 (L209): 리디자인을 고민하는 고객으로서, 실제 사례의 원본과 완성품, 적용조건을 같은 형식으로 보고 싶다.

#### REQ-FUNC-CASE-001 사례 카드 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 사례마다 원본과 완성품을 함께 보여주고 의류 종류·소재·상태·보존 요소·가격 범위·제작기간·불가 조건을 같은 순서와 형식으로 표시해야 한다 |
| Priority | Should |
| Source | S5-N1 L210, FR-05 L229 |
| Input | 사례 식별자 |
| Preconditions | 사례가 등록돼 있다 (ADMIN-002). 로그인하지 않아도 된다 (L267, L298) |
| Processing Rules | 1) 모든 사례를 같은 항목 순서로 보여준다. 2) 연결된 크리에이터·메뉴가 있으면 함께 보여준다 (FR-05 L229, 선택 연결). 3) 사례 검색·필터는 두지 않는다 (OOS-2) |
| Output | 사례 카드 |
| Exceptions | 사례가 없으면 안내 표시 (문구 `[결정 필요]` OQ-19) |
| Acceptance Criteria | AC1 (정상): Given 사례가 있고 When 고객이 열면 Then 원본·완성품과 일곱 항목이 같은 형식으로 보인다. <br>AC2 (실패 방지): Given 항목 구성이 다른 두 사례가 있고 When 각각 열면 Then 같은 항목 순서로 보인다 |
| Verification Method | Test, Inspection (AC1·AC2) |

#### REQ-FUNC-CASE-002 미확인 항목 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 사례의 확인되지 않은 항목을 '확인 필요' 또는 '미제공'으로 표시하고 추정값으로 채우지 않아야 한다 |
| Priority | Should |
| Source | S5-F1 L211, FR-05 상세 L256 |
| Input | 값이 없는 사례 항목 |
| Preconditions | CASE-001과 같음 |
| Processing Rules | '확인 필요' = 있어야 할 정보지만 아직 확인 안 됨, '미제공' = 공개하지 않거나 원래 없는 정보 (L256) |
| Output | 표시가 붙은 항목 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 제작기간이 확인되지 않았고 When 사례를 열면 Then '확인 필요'가 보인다. <br>AC2 (실패 방지): Given 값이 없는 항목이 있고 When 사례를 열면 Then 빈칸이나 추정값이 보이지 않는다 |
| Verification Method | Inspection (AC1·AC2) |

### 6-2. Story 6 사전검토 접수·상태 안내 (Should)

> Story 6 (L214): 의류정보를 제출한 고객으로서, 내 의뢰가 접수됐는지와 검토가 시작됐는지 알고 싶다.

#### REQ-FUNC-STATUS-001 의뢰 진행 상태 표시

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 로그인한 고객이 자기 의뢰의 현재 상태를 정해진 표시 이름으로 시스템 화면에서 확인할 수 있게 해야 한다 |
| Priority | Should |
| Source | S6-N1 L215, S6-F1 L216, FR-06 L230, FR-06 상세 L259·L260 |
| Input | 의뢰 식별자 |
| Preconditions | 고객이 로그인했다 |
| Processing Rules | 1) 표시 이름: 제작판정 대기 → '접수 완료·크리에이터 전달', 판정 완료 → '결과 전달', 나머지는 상태 이름 그대로 (L259). 2) 종료는 사유와 함께 보여준다 (PRD v3.6 L259, D-64). 3) 운영자의 문자·메신저는 화면 확인을 요청하는 보조 수단이다 (L260) |
| Output | 현재 상태의 표시 이름 |
| Exceptions | — |
| Acceptance Criteria | AC1 (정상): Given 의뢰를 막 제출했고 When 고객이 보면 Then '접수 완료·크리에이터 전달'이 보인다. <br>AC2 (실패): Given 크리에이터가 아직 열지 않았고 When 고객이 보면 Then '검토 중'이 보이지 않는다. <br>AC3 (정상): Given 크리에이터가 처음 열었고 When 고객이 보면 Then '검토 중'이 보인다 |
| Verification Method | Test (AC1~AC3) |

### 6-3. 의뢰 상태·종료 (Must)

#### REQ-FUNC-STATE-001 의뢰 상태 전이 규칙

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 의뢰 상태를 정해진 순서(제작판정 대기 → 검토 중 → (추가정보 요청) → 판정 완료 → 고객 확인 완료 → 제작 시작 → 제작 완료, 또는 종료)로만 바꾸고, 현재 상태에서 허용되지 않은 동작은 거부해야 한다 |
| Priority | Must |
| Source | FR-08 L232, FR-06 상세 L259, M2-N3 L191, M4-F2 L204 |
| Input | 의뢰에 대한 동작 요청 |
| Preconditions | 의뢰가 있다 |
| Processing Rules | 1) 허용 전이: 제출 → 제작판정 대기, 첫 열람 → 검토 중, 추가정보 요청 ↔ 검토 중, 판정 완료, 동의 → 고객 확인 완료, 동의 무효 → 판정 완료, 제작 시작, 제작 완료, 종료(불가 판정·고객 취소·진행 안 함·무응답). 2) 상태별로 어떤 동작을 허용할지의 세부 표는 PRD에 없다 → `[결정 필요]` (OQ-17). 3) '종료'와 '제작 완료'는 마지막 상태다 |
| Output | 바뀐 상태 또는 거부 |
| Exceptions | 허용되지 않은 동작 → 상태를 바꾸지 않고 거부 |
| Acceptance Criteria | AC1 (정상): Given '판정 완료'이고 필수 요소가 모두 판정됐고 When 고객이 동의하면 Then '고객 확인 완료'가 된다. <br>AC2 (실패): Given '제작판정 대기'이고 When 고객이 동의하면 Then 거부되고 상태가 그대로다. <br>AC3 (정상): Given '제작판정 대기'이고 When 해당 크리에이터가 처음 열면 Then '검토 중'이 된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-STATE-002 고객의 취소·진행 안 함

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 제작 시작 전의 본인 의뢰를 종료할 수 있게 하고, 판정 완료 전이면 '고객 취소', 판정 완료 뒤면 '진행 안 함'으로 종료 사유를 기록해야 한다 |
| Priority | Must |
| Source | FR-08 L232, §6-5 L270, L206 |
| Input | 본인 의뢰 |
| Preconditions | 의뢰가 제작 시작 전이다 |
| Processing Rules | 1) 제작판정 대기·검토 중·추가정보 요청 → 고객 취소. 2) 판정 완료·고객 확인 완료 → 진행 안 함. 3) '고객 확인 완료'에서 종료하면 동의도 무효로 한다 (PRD v3.6 L232, D-64) |
| Output | 종료된 의뢰와 사유 |
| Exceptions | '제작 시작' 뒤 → 거부. 남의 의뢰 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '검토 중'이고 When 고객이 취소하면 Then '종료(고객 취소)'가 된다. <br>AC2 (정상): Given '판정 완료'이고 When 진행 안 함을 고르면 Then '종료(진행 안 함)'가 된다. <br>AC3 (실패): Given '제작 시작'이고 When 취소하면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

---

## 7. 기능 요구사항 — 계정과 관리 기능 (Admin)

### 7-1. 계정·인증 (FR-07, Must)

#### REQ-FUNC-AUTH-001 역할별 로그인과 비로그인 조회

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 공개 메뉴 목록·상세와 사례 카드를 로그인 없이 보여주고, 그 밖의 모든 기능은 고객·크리에이터·운영자·제품 책임자가 각자의 계정으로 로그인한 경우에만 쓰게 해야 한다 |
| Priority | Must |
| Source | FR-07 L231, §6-7 L298 (D-03, D-63), §6-5 L267 |
| Input | 계정 인증 정보 또는 없음 |
| Preconditions | — |
| Processing Rules | 1) 비로그인 허용: 공개 메뉴 목록·상세, 사례 카드 조회 (L267, L298). 2) 그 밖의 기능은 로그인과 역할 확인을 거친다. 3) 역할별 허용 범위는 `01_SRS_RELOOP_scope_v0_1.md` 3.2를 따른다. 4) 인증 방식은 `[결정 필요]` (OQ-02) |
| Output | 인증된 사용자와 역할, 또는 비로그인 조회 결과 |
| Exceptions | 로그인 없이 보호된 기능 요청 → 거부. 비활성·해제된 계정 → 거부 (ADMIN-009·012) |
| Acceptance Criteria | AC1 (실패): Given 로그인하지 않았고 When 의뢰를 제출하거나 판정을 입력하면 Then 거부된다. <br>AC2 (정상): Given 로그인하지 않았고 When 공개 메뉴와 사례를 열면 Then 보인다. <br>AC3 (실패): Given 고객 계정으로 로그인했고 When 판정을 입력하면 Then 거부된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-AUTH-002 고객 자가 가입

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 고객이 이메일, 비밀번호, 휴대폰 번호로 스스로 가입할 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-07 L231, §6-7 L294 (D-33, D-42) |
| Input | 이메일, 비밀번호, 휴대폰 번호 |
| Preconditions | 로그인하지 않았다 |
| Processing Rules | 1) 셋 다 필수다. 2) 휴대폰 번호는 소유 인증을 하지 않는다 (L231). 3) 비밀번호는 SEC-002를 따른다. 4) 이메일 중복 처리, 이메일 확인 방식, 비밀번호 규칙은 `[결정 필요]` (OQ-02) |
| Output | 고객 계정 |
| Exceptions | 필수 값 누락 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 새 이메일·휴대폰으로 When 가입하면 Then 계정이 생기고 로그인할 수 있다. <br>AC2 (실패): Given 휴대폰 번호를 비웠고 When 가입하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-AUTH-003 크리에이터·운영자 초대 가입

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 제품 책임자가 만든 초대 링크로만 크리에이터·운영자 계정을 만들 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-07 L231 (D-21, D-33) |
| Input | 초대할 이메일, 역할(크리에이터/운영자) |
| Preconditions | 초대를 만드는 사람이 제품 책임자다 |
| Processing Rules | 1) 시스템이 초대 링크를 만들고 제품 책임자가 직접 전달한다 (이메일 발송 없음, L231, OOS-19). 2) 운영자는 초대를 수락하면 승인된 것으로 본다 (L231). 3) 링크 유효기간과 재사용 처리는 `[결정 필요]` (OQ-04) |
| Output | 초대 링크, 수락 후 계정 |
| Exceptions | 제품 책임자가 아닌 사람의 초대 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 제품 책임자가 링크를 만들어 전달했고 When 초대받은 사람이 수락하면 Then 크리에이터 계정이 생긴다. <br>AC2 (실패): Given 운영자가 When 초대를 만들려 하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-AUTH-004 고객 탈퇴

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 '제작 시작' 상태 의뢰가 없는 고객이 탈퇴할 수 있게 하고, 탈퇴하면 계정의 이메일·휴대폰 번호를 즉시 지워야 한다 |
| Priority | Must |
| Source | FR-07 L231, §6-7 L299 (D-34) |
| Input | 탈퇴 요청 |
| Preconditions | 고객이 로그인했다 |
| Processing Rules | 1) '제작 시작' 의뢰가 있으면 거부하고 그 의뢰를 알려준다. 2) 계정 연락정보를 즉시 지운다 (L299). 3) 진행 전 의뢰는 STATE-002 규칙으로 '고객 취소' 또는 '진행 안 함'으로 종료한다 (PRD v3.6 L231, D-64). 4) 의뢰의 사진·개인정보는 PRIV-002의 6개월 규칙을 따른다 (L299) |
| Output | 연락정보가 지워진 계정 |
| Exceptions | '제작 시작' 의뢰 있음 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '검토 중' 의뢰만 있고 When 탈퇴하면 Then 이메일·휴대폰이 지워진다. <br>AC2 (실패): Given '제작 시작' 의뢰가 있고 When 탈퇴하면 Then 거부되고 그 의뢰가 안내된다 |
| Verification Method | Test, Inspection (AC1·AC2) |

### 7-2. 관리 기능 (FR-07 제품 책임자, FR-11 운영자 도구, §6-7·§6-8 운영자 권한)

#### REQ-FUNC-ADMIN-001 승인된 운영자의 의뢰 열람

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 승인된 운영자에게만 의뢰의 의류 사진과 연락정보 열람을 허용해야 한다 |
| Priority | Must |
| Source | §6-7 L294·L298 (D-04, D-21) |
| Input | 운영자, 의뢰 식별자 |
| Preconditions | 운영자로 로그인했다 |
| Processing Rules | 1) 승인된 운영자(해제되지 않은 운영자)인지 확인한다. 2) 승인된 운영자는 모든 의뢰를 볼 수 있다 (PRD v3.6 L298, D-64) |
| Output | 의뢰 상세 |
| Exceptions | 해제된 운영자 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 승인된 운영자가 When 의뢰를 열면 Then 사진·연락정보가 보인다. <br>AC2 (실패): Given 해제된 운영자가 When 의뢰를 열면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-ADMIN-004 운영자 판정 입력 금지

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 운영자가 제작판정과 보존 판정을 입력하지 못하게 해야 한다 |
| Priority | Must |
| Source | §6-8 L311, FR-02 상세 L244 |
| Input | 운영자의 판정 입력 시도 |
| Preconditions | — |
| Processing Rules | 판정·보존 판정 입력 권한은 해당 크리에이터에게만 있다 |
| Output | 거부 |
| Exceptions | — |
| Acceptance Criteria | AC1 (실패): Given 운영자가 When 제작판정을 입력하면 Then 거부된다. <br>AC2 (실패): Given 운영자가 When 보존 판정을 입력하면 Then 거부된다. <br>AC3 (정상): Given 해당 크리에이터가 When 같은 판정을 입력하면 Then 저장된다 |
| Verification Method | Test (AC1~AC3) |

#### REQ-FUNC-ADMIN-005 무응답 의뢰 종료

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 승인된 운영자가 '추가정보 요청' 상태에서 고객 응답이 없는 의뢰를 종료하고 종료 사유를 '무응답'으로 기록할 수 있게 해야 한다 |
| Priority | Must |
| Source | FR-02 상세 L244 (D-12), FR-08 L232, §6-8 L314 |
| Input | 의뢰 식별자 |
| Preconditions | 승인된 운영자다. 의뢰가 '추가정보 요청'이다 |
| Processing Rules | 1) 기한은 두지 않고 운영자가 판단한다 (L244, L314). 2) 운영자의 종료는 제작판정이 아니다 (L311과 충돌하지 않음) |
| Output | '종료(무응답)' 의뢰 |
| Exceptions | '추가정보 요청'이 아님 → 거부. 운영자가 아님 → 거부 |
| Acceptance Criteria | AC1 (정상): Given '추가정보 요청' 의뢰에서 When 운영자가 종료하면 Then '종료(무응답)'가 되고 이후 판정 입력이 거부된다. <br>AC2 (실패): Given '검토 중' 의뢰에서 When 운영자가 종료하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-ADMIN-007 운영자 최소 의뢰 목록

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 승인된 운영자에게 모든 의뢰를 상태와 제출 후 경과 시간과 함께 목록으로 보여줘야 한다 |
| Priority | Should |
| Source | FR-11 L235, §6-2 L165 (24시간 검토 시작), OOS-14 L333 |
| Input | 없음 |
| Preconditions | 승인된 운영자다 |
| Processing Rules | 1) 의뢰마다 상태와 경과 시간을 보여준다 (L235). 2) 운영자는 하루 2회 확인해 새 의뢰와 24시간 지연을 파악한다 (L235, 운영 절차). 3) 정렬 순서, 의뢰 번호·제출 시각 표시, 검색·필터 여부는 PRD에 없다 → 정렬은 `[결정 필요]` (OQ-18), 검색·필터는 두지 않는다 (CON-03) |
| Output | 의뢰 목록 |
| Exceptions | 해제된 운영자·다른 역할 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 의뢰가 3건이고 When 운영자가 목록을 열면 Then 3건이 상태·경과 시간과 함께 보인다. <br>AC2 (실패): Given 해제된 운영자가 When 목록을 열면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-ADMIN-009 운영자 해제

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 제품 책임자만 운영자를 해제(계정 비활성화)할 수 있게 하고, 해제된 운영자의 접근을 다음 요청부터 막아야 한다 |
| Priority | Must |
| Source | FR-07 L231, §6-7 L298 (D-21) |
| Input | 운영자 계정 |
| Preconditions | 요청자가 제품 책임자다 |
| Processing Rules | 1) 해제 시각과 처리자를 남긴다 (감사 로그, SEC-004). 2) 해제되면 운영자 기능을 모두 거부한다. 3) 별도 승인 단계는 없다 (초대 수락 = 승인, AUTH-003) |
| Output | 해제된 운영자 계정 |
| Exceptions | 제품 책임자가 아님 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 제품 책임자가 When 운영자를 해제하면 Then 그 운영자의 다음 열람이 거부된다. <br>AC2 (실패): Given 운영자가 When 다른 운영자를 해제하면 Then 거부된다 |
| Verification Method | Test (AC1·AC2) |

#### REQ-FUNC-ADMIN-012 고객·크리에이터 계정 비활성화·재활성화

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 제품 책임자만 고객·크리에이터 계정을 비활성화하거나 다시 활성화할 수 있게 하고, 비활성화된 계정의 로그인을 막고 크리에이터라면 그 메뉴를 모두 비공개로 바꿔야 한다 |
| Priority | Must |
| Source | FR-07 L231 (D-59), §6-8 L314 |
| Input | 대상 계정, 비활성화 또는 재활성화 |
| Preconditions | 요청자가 제품 책임자다 |
| Processing Rules | 1) 비활성화하면 로그인을 막는다 (L231). 2) 크리에이터 비활성화 시 메뉴를 모두 비공개로 바꾼다 (L231). 3) 진행 중 의뢰는 시스템이 바꾸지 않고 운영자가 고객에게 연락해 처리한다 (L231, L314). 4) 재활성화해도 메뉴를 자동으로 다시 공개하지 않는다 (PRD v3.6 L231, D-64). 5) 비활성화·재활성화는 감사 로그 대상이다 (계정 권한 변경, L300) |
| Output | 비활성화 또는 재활성화된 계정 |
| Exceptions | 제품 책임자가 아님 → 거부 |
| Acceptance Criteria | AC1 (정상): Given 고객 계정을 When 비활성화하면 Then 다음 로그인이 거부된다. <br>AC2 (정상): Given 공개 메뉴 2개인 크리에이터를 When 비활성화하면 Then 로그인이 거부되고 메뉴 2개가 비공개가 된다. <br>AC3 (실패): Given 운영자가 When 고객 계정을 비활성화하면 Then 거부된다. <br>AC4 (정상): Given 비활성 고객을 When 재활성화하면 Then 다시 로그인할 수 있다 |
| Verification Method | Test (AC1~AC4) |

#### REQ-FUNC-ADMIN-002 사례 시드 데이터 입력

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 운영자가 표준 템플릿 형식의 시드 데이터로 사례를 넣을 수 있게 해야 한다 (등록 화면은 두지 않는다) |
| Priority | Should |
| Source | FR-05 상세 L255, FR-11 L235, OOS-20 L339, §6-8 L310 |
| Input | 원본·완성품 사진, 일곱 항목, 사진 사용 동의 여부·일자 |
| Preconditions | 사진 사용 동의가 있다 (ADMIN-006) |
| Processing Rules | 1) 템플릿 항목을 고정한다 (CONTENT-002). 2) 최소 항목(원본, 완성품, 보존 요소, 가격 범위, 제작기간)은 가능한 범위에서 넣는다 (L255). 3) 빈 항목은 CASE-002로 표시된다. 4) 수정·내림은 시드 데이터를 직접 고쳐 처리한다 (OOS-20) |
| Output | 등록된 사례 |
| Exceptions | 템플릿 밖 항목 → 넣지 않음 |
| Acceptance Criteria | AC1 (정상): Given 템플릿대로 만든 시드 사례가 있고 When 고객이 열면 Then CASE-001 형식으로 보인다. <br>AC2 (실패 방지): Given 제작기간을 비운 시드 사례가 있고 When 고객이 열면 Then '확인 필요' 또는 '미제공'으로 보인다 |
| Verification Method | Inspection, Demonstration (AC1·AC2) |

#### REQ-FUNC-ADMIN-006 사례 사진 사용 동의 확인

| 항목 | 내용 |
|---|---|
| Requirement | 시스템은 사진 사용 동의 여부와 동의 일자가 없는 사례를 등록하지 않아야 한다 |
| Priority | Should |
| Source | FR-05 L229, FR-05 상세 L255, FR-11 L235 (D-14, D-56) |
| Input | 동의 여부, 동의 일자 |
| Preconditions | 동의서 원본은 오프라인으로 받아 보관한다 (L235) |
| Processing Rules | 1) 둘 중 하나라도 없으면 사례를 넣지 않는다. 2) 동의가 철회되면 철회를 받은 날 안에 내린다 (L235, L255. 처리는 시드 데이터 직접 수정) |
| Output | 동의 기록이 붙은 사례 또는 미등록 |
| Exceptions | 동의 기록 없음 → 등록하지 않음 |
| Acceptance Criteria | AC1 (실패): Given 동의 일자가 없는 사례가 있고 When 시드 데이터를 넣으면 Then 들어가지 않는다. <br>AC2 (정상): Given 동의 여부·일자가 있고 동의서가 보관돼 있고 When 넣으면 Then 들어간다 |
| Verification Method | Inspection (AC1·AC2) |

---

## 8. Non-Functional Requirements

PRD §6-7의 성능·가용성·보안·개인정보·접근성 기준, 콘텐츠 기준(FR-05 상세, §6-8), KPI 측정 기준(§6-6, §6-11)을 비기능 요구사항으로 정리했다.

**우선순위 기준:** PRD는 비기능 기준에 MoSCoW를 따로 붙이지 않았다. 이 문서는 다음 기준으로 정했다 (확인은 OQ-21).
- FR-12(Must)와 §6-7 보안·개인정보 기준, 백업 → Must
- L304가 "잠정 목표"로 둔 성능·안정성 수치 → Should
- 콘텐츠·측정 기준 → 근거가 되는 FR 또는 KPI의 우선순위 (북극성·피봇 KPI와 보조 KPI 2는 Must)

### 8-1. 성능 (PERF)

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-PERF-001 | 주요 고객 화면은 요청 후 3초 이내에 응답해야 한다 | 파일럿 기간 해당 요청의 95%가 3초 이내 (잠정 목표) | Should | §6-7 L292, L296, L304 | Analysis (파일럿 서버 응답 시간 기록) | "주요 고객 화면"의 목록 `[결정 필요]` OQ-13 |
| REQ-NFR-PERF-002 | 의류정보 제출 후 성공 또는 실패 응답은 5초 이내에 표시돼야 한다 | 파일럿 기간 제출 요청의 95%가 5초 이내 (잠정 목표) | Should | §6-7 L292, L296, L304 | Test, Analysis | 사진 업로드 시간을 포함하는지 `[결정 필요]` OQ-13 |

### 8-2. 가용성·안정성 (AVAIL)

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-AVAIL-001 | 의뢰 데이터 저장 성공률은 99% 이상이어야 한다 | 성공 저장 수 ÷ 저장 시도 수 ≥ 99% (잠정 목표). 고객 입력 오류는 분모에서 뺀다 (PRD v3.6 L293, D-64) | Should | §6-7 L293, L304 | Analysis (파일럿 오류 기록) | — |
| REQ-NFR-AVAIL-002 | 오류 때문에 고객이 전체를 다시 입력해야 하는 비율은 5% 이하여야 한다 | 전체 재입력 건 ÷ 제출 시도 ≤ 5% (잠정 목표) | Should | §6-7 L293, L304, FR-01 상세 L240 | Analysis (오류 기록, INTAKE-004 결과) | — |
| REQ-NFR-AVAIL-003 | 의뢰·판정·가격 변경·동의 기록·의류 사진은 매일 백업되고, 장애 후 24시간 안에 복구할 수 있어야 한다 | 매일 백업, 24시간 안에 복구, 백업 보관 30일 | Must | §6-7 L297 | Demonstration (파일럿 전 복구 시연 1회 이상) | — |

### 8-3. 보안 (SEC)

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-SEC-001 | 모든 전송 구간은 HTTPS를 사용해야 한다 | HTTPS 100% | Must | §6-7 L294 | Inspection, Test | — |
| REQ-NFR-SEC-002 | 비밀번호를 평문으로 저장해서는 안 된다 | 평문 저장 0건 | Must | §6-7 L294 | Inspection | 비밀번호 규칙 OQ-02 |
| REQ-NFR-SEC-004 | 시스템은 사진·연락정보 열람, 제작판정·보존 판정·예상가격의 입력과 변경, 고객 동의와 무효화, 제작 시작, 계정 권한 변경(운영자 해제, 계정 비활성화·재활성화)을 행위자·대상·시각과 함께 감사 로그로 남기고, 제품 책임자만 볼 수 있게 해야 한다 | 대상 행위마다 로그 1건. 기록 후 1년 보관 뒤 삭제. 로그는 고치거나 지울 수 없다 (PRD v3.6 L300, D-64) | Must | §6-7 L300, FR-12 L236 | Test, Inspection | 1년은 법률 검토에 따라 바뀔 수 있음 (L300) OQ-06. 열람 화면은 MVP 이후, 필요 시 개발자 조회 (L300) |

> REQ-NFR-SEC-003(판정 입력 권한)은 REQ-FUNC-ADMIN-004와 같은 내용이라 퇴역한 ID이며 다시 쓰지 않는다.

### 8-4. 개인정보 (PRIV)

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-PRIV-001 | 고객의 의류 사진과 연락정보는 그 의뢰를 제출한 고객 본인, 승인된 운영자, 해당 크리에이터만 볼 수 있어야 한다. 해당 크리에이터는 의뢰가 '고객 확인 완료'에 처음 도달한 뒤에만 고객 휴대폰 번호를 볼 수 있다 | 그 밖의 주체의 열람 성공 0건. 동의 전 크리에이터 화면에 휴대폰 번호 0건. 한 번 공개된 뒤에는 동의가 무효가 돼도 계속 보인다 (PRD v3.6 L298, D-64) | Must | §6-7 L294, L298 (D-04, D-60) | Test | 공개 시점은 법률 검토 Q2에 따라 바뀔 수 있음 (L298) OQ-06 |
| REQ-NFR-PRIV-002 | 의뢰가 종료되거나 제작 완료된 뒤 6개월이 지나면 사진과 의뢰의 개인정보를 지우고, 나머지 기록은 개인을 알아볼 수 없게 바꿔 남겨야 한다 | 월 1회 실행 (실제 삭제는 최대 약 1개월 늦어질 수 있음). 시작점 = 종료 시각 또는 제작 완료 시각, 완료 기록이 없으면 제작 시작 후 90일째 | Must | §6-7 L299, FR-12 L236, FR-10 L234 | Test (기한이 지난 데이터로 삭제 확인), Inspection | 비식별 기록의 보관 기간 OQ-07. 법률 검토 OQ-06 |
| REQ-NFR-PRIV-003 | 의뢰에 연결되지 않은 임시 사진은 업로드 24시간이 지나면 지워야 한다 | 하루 1회 정리, 실제 보관 최대 약 48시간 | Must | §6-7 L299, FR-01 상세 L240, FR-12 L236 | Test | — |

> 운영자·크리에이터가 업무용 계정만 쓰고 보존 기간이 끝나면 외부 도구 대화도 지우는 규칙(L299)은 시스템 요구사항이 아니라 운영 절차다. 탈퇴 시 연락정보 즉시 삭제(L299)는 REQ-FUNC-AUTH-004에 있다.

### 8-5. 접근성 (ACC)

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-ACC-001 | 고객 화면은 이미지 대체 텍스트, 키보드만으로 조작, WCAG 2.1 AA 글자 대비, 모바일 화면 대응을 갖춰야 한다 | 네 항목 점검표 통과 (인증 검사는 하지 않음) | Should | §6-7 L302 | Inspection | 크리에이터·운영자 화면은 대상이 아님 (L302 "고객 화면에 한해") |

### 8-6. 콘텐츠 (CONTENT)

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-CONTENT-001 | 사례 카드의 확인되지 않은 정보는 임의로 작성하지 않아야 한다 | 추정값으로 채운 항목 0건 | Should | FR-05 상세 L256, S5-F1 L211 | Inspection | 정보 출처(크리에이터 제공/운영자 확인)를 기록할지 OQ-23 |
| REQ-NFR-CONTENT-002 | 모든 사례 카드는 같은 템플릿 항목을 써야 한다 | 템플릿 밖 항목 구성 0건 | Should | FR-05 상세 L255, FR-05 L229 | Inspection | — |
| REQ-NFR-CONTENT-003 | 메뉴의 가격과 추가비용 조건은 크리에이터가 정의한 값이어야 하며 시스템이 계산한 값이어서는 안 된다 | 크리에이터 입력값과 다른 표시 가격 0건 | Must | FR-03 L227, 단계4 L108, §6-8 L310, OOS-4 L323 | Inspection | — |

### 8-7. 측정 (OBS) — KPI 데이터

| ID | Requirement | 측정 기준 | Priority | Source | Verification Method | 미정 |
|---|---|---|---|---|---|---|
| REQ-NFR-OBS-001 | 의류정보 제출 건마다 제출 시각을 기록해야 한다 | 모든 제출 건 | Should | §6-11 L375 (의류정보 제출 수) | Inspection | — |
| REQ-NFR-OBS-002 | 판정 완료 건마다 판정값과 완료 시각을 기록해야 한다 | 모든 판정 완료 건 | Should | §6-11 L375 (제작판정 완료율) | Inspection | 판정 완료율의 분모 OQ-10 |
| REQ-NFR-OBS-003 | 의뢰마다 추가 질문 횟수를 얻을 수 있어야 한다. 추가 질문 횟수 = 시스템에 남은 추가정보 요청 횟수이며 외부 메신저·폼 질문은 세지 않는다 | 모든 의뢰 | Should | §6-6 L283 (D-61), §6-11 L375, §6-8 L314 | Analysis | — |
| REQ-NFR-OBS-004 | 사진만으로 판단할 수 없었던 의뢰를 구분해 기록해야 한다 (JUDGE-008) | 해당하는 모든 의뢰 | Should | RISK-02 L349, RISK-05 L358, L244 (D-62), §6-11 L375 | Analysis | — |
| REQ-NFR-OBS-005 | 최초 예상가격과 최종 확정가격의 차이율을 계산할 수 있는 값을 기록해야 한다 | 기준가 = 제출 시 메뉴 표시가격(범위면 상한), 최종 = 제작 시작 시점 예상가격. 제작 시작된 모든 의뢰 | Must | §6-6 L284, FR-03 상세 L248, §6-2 L167 | Analysis | — |
| REQ-NFR-OBS-006 | 의뢰마다 보존조건 합의(고객 동의) 완료 여부를 기록해야 한다 | 모든 의뢰 | Should | §6-11 L375 (보존조건 합의 완료율) | Inspection | — |
| REQ-NFR-OBS-007 | 유효 의뢰('제작 가능'·'조건부 가능'으로 판정 완료된 의뢰)마다 고객 동의에 도달했는지 기록해야 한다 | 모든 유효 의뢰 | Must | §6-6 L282 (북극성, D-09), L286 (실패 KPI), §6-11 L379 | Analysis | 북극성 목표는 파일럿 뒤 확정 (L282) OQ-10 |
| REQ-NFR-OBS-008 | 제출 시각과 검토 시작 시각(해당 크리에이터의 첫 열람)의 차이를 계산할 수 있는 값을 기록해야 한다 | 모든 의뢰 | Should | §6-2 L165 | Analysis | — |
| REQ-NFR-OBS-009 | 완성품 수령 후 고객이 필수 보존 요소마다 약속대로 반영됐는지 평가한 결과를 의뢰마다 얻을 수 있어야 한다 | 보존조건 이행률 = 반영된 필수 요소 수 ÷ 동의한 필수 요소 수. 분쟁 = '반영 안 됨'이 하나 이상인 제작 완료 건 | Should | §6-6 L285 (D-51), §6-2 L169·L170, §6-11 L375 | Analysis | 평가를 시스템 밖(운영자 수동 기록, L314)에서 모으는지 OQ-24. 분쟁률 KPI 표 반영 OQ-12 |
| REQ-NFR-OBS-010 | 의뢰 저장 실패, 사진 업로드 실패, 백업 실패가 생기면 운영자가 알 수 있어야 한다 | 호스팅 기본 오류 알림으로 확인 (이메일 알림은 MVP 이후) | Should | §6-8 L313, §6-8 L314 | Demonstration (실패를 일으켜 확인) | 호스팅 업체 OQ-01 |

> PRD §6-7의 비용 기준(운영비 월 10만 원 이하, L295)은 시스템 요구사항이 아니라 제약으로 `01_SRS_RELOOP_scope_v0_1.md` CON-06에 있다. 고객당 하루 제출 제한(L301)은 MVP 이후다.

---

## 9. PRD v3.6에 반영한 세부 규칙 (D-64)

v0.2에서 `[PRD 본문 없음]`으로 표시했던 규칙이다. 모두 승인된 SRS에 이미 정해진 내용이며 PRD 범위를 넓히지 않는다. 제품 책임자 결정 D-64(2026-10-24)로 PRD v3.6에 넣었다.

| # | 요구사항 | 규칙 | SRS 근거 | PRD v3.6 위치 |
|---|---|---|---|---|
| 1 | REQ-FUNC-INTAKE-007 | 다른 고객의 사진이 있다는 사실을 응답으로 드러내지 않는다 | R-63 | L183 |
| 2 | REQ-FUNC-INTAKE-008 | 동의한 안내문 버전을 남긴다 | INTAKE-008 처리 규칙 | L236 |
| 3 | REQ-FUNC-PRESERVE-001 | 필수 보존 요소 표시는 0개여도 된다 | D-17 | L239 |
| 4 | REQ-FUNC-PRICE-005 | 새 메뉴는 비공개로 만든다 | D-11 | L233 |
| 5 | REQ-FUNC-PRICE-009 | 새 예상가격이 범위면 상한으로 비교한다 | D-08 | L248 |
| 6 | REQ-FUNC-STATUS-001 | 종료는 사유와 함께 보여준다 | 7-2 표시 이름 대응표 | L259 |
| 7 | REQ-FUNC-STATE-002 | '고객 확인 완료'에서 진행 안 함이면 동의도 무효로 한다 | STATE-002 처리 규칙 | L232 |
| 8 | REQ-FUNC-AUTH-004 | 탈퇴 시 진행 전 의뢰를 고객 취소·진행 안 함으로 종료한다 | D-34 | L231 |
| 9 | REQ-FUNC-ADMIN-001 | 승인된 운영자는 모든 의뢰를 볼 수 있다 | D-21 | L298 |
| 10 | REQ-FUNC-ADMIN-012 | 재활성화해도 메뉴를 자동으로 다시 공개하지 않는다 | ADMIN-012 처리 규칙 | L231 |
| 11 | REQ-NFR-AVAIL-001 | 고객 입력 오류는 저장 성공률 분모에서 뺀다 | AVAIL-001 측정 기준 | L293 |
| 12 | REQ-NFR-SEC-004 | 감사 로그는 고치거나 지울 수 없다 | D-14 | L300 |
| 13 | REQ-NFR-PRIV-001 | 한 번 공개된 휴대폰 번호는 동의가 무효가 돼도 계속 보인다 | D-60 보충 | L298 |

---

## 10. Open Questions

`01_SRS_RELOOP_scope_v0_1.md` 5장의 OQ 번호를 이어 쓴다. 이 섹션의 요구사항에 영향을 주는 것만 적었다.

| ID | 질문 | 영향 요구사항 | 출처 | 출시 차단 |
|---|---|---|---|---|
| OQ-01 | 기술 스택·호스팅 업체·사진 저장소 위치 | REQ-NFR-OBS-010, REQ-NFR-AVAIL-003 | scope OQ-01 | 아니오 (설계) |
| OQ-02 | 인증 방식, 비밀번호 규칙, 이메일 확인·중복 가입 처리 | REQ-FUNC-AUTH-001·002, REQ-NFR-SEC-002 | scope OQ-02 | 아니오 (설계) |
| OQ-04 | 초대 링크 유효기간과 재사용 처리 | REQ-FUNC-AUTH-003 | scope OQ-04 | 아니오 |
| OQ-06 | 법률 검토: 동의문 내용, 책임 안내 효력, 크리에이터 연락처 공개 시점, 6개월·1년 보관 기간 | REQ-FUNC-INTAKE-008·009, REQ-NFR-PRIV-001·002, REQ-NFR-SEC-004 | L392, L298, L300 | **예** |
| OQ-07 | 비식별로 남기는 기록의 보관 기간 | REQ-NFR-PRIV-002 | scope OQ-07, L299 | 법률 검토와 함께 |
| OQ-10 | 북극성 목표, 판정 완료율 분모, 실패 KPI 20건·20% 검증 | REQ-NFR-OBS-002·007 | L282, L286 | 아니오 (파일럿 뒤) |
| OQ-12 | 분쟁률 5%를 KPI 표에 넣을지 | REQ-NFR-OBS-009 | L170, L375 | 아니오 |
| OQ-13 | 성능 수치 확정, "주요 고객 화면" 목록, 제출 응답 시간에 사진 업로드를 포함하는지 | REQ-NFR-PERF-001·002 | L292, L304 | 아니오 (파일럿 뒤) |
| OQ-17 | 상태별로 허용되는 동작의 세부 표 (PRD는 상태 순서만 정함) | REQ-FUNC-STATE-001 | FR-08 L232, 분석 4-2-4 | 아니오 (SRS v1.6 7-2에 있음, PRD 반영 여부) |
| OQ-18 | 운영자 목록의 정렬 순서와 표시 항목(의뢰 번호·제출 시각) | REQ-FUNC-ADMIN-007 | FR-11 L235 | 아니오 |
| OQ-19 | 사례가 없을 때 안내 문구 | REQ-FUNC-CASE-001 | — | 아니오 |
| OQ-20 | ~~우선순위가 승인된 SRS v1.6과 다른 요구사항 3개~~ → **해결 (D-65): 세 요구사항 모두 Must, SRS v1.7 반영.** 이 문서는 PRD FR의 MoSCoW를 따랐다: INTAKE-009 책임 안내(FR-12 Must, v1.6은 Should), PRICE-007 메뉴 비공개(FR-09 Must, v1.6은 Should), ADMIN-005 무응답 종료(FR-08 Must, v1.6은 Should) | 해당 3개 | FR-08·09·12 | 아니오 |
| OQ-21 | 비기능 요구사항의 우선순위 기준 (PRD에 MoSCoW 없음) | 8장 전체 | §6-7 | 아니오 |
| OQ-22 | ~~9장의 PRD 본문 없는 세부 규칙 13개를 PRD에 넣을지~~ → **해결 (D-64): PRD v3.6에 반영** | 9장 | — | 해결 |
| OQ-23 | 사례 카드에 정보 출처(크리에이터 제공/운영자 확인)를 기록할지 (SRS v1.6에는 있으나 PRD에는 없음) | REQ-NFR-CONTENT-001 | L256 | 아니오 |
| OQ-24 | 완성품 평가를 어떻게 모을지 (시스템 기능인지 운영자 수동 기록인지) | REQ-NFR-OBS-009 | L169, L285, L314 | 아니오 |

---

## 11. 추적성 — PRD AC → 요구사항

| PRD AC | 내용 요약 | 요구사항 |
|---|---|---|
| M1-N1 | 정보 제출 → 의뢰 저장, 제작판정 대기 | INTAKE-001, INTAKE-002, INTAKE-003, INTAKE-008, PRESERVE-001 |
| M1-N2 | 해당 크리에이터가 한 의뢰에서 열람 | INTAKE-005 |
| M1-F1 | 필수 누락 → 제출 안 됨, 누락 표시 | INTAKE-002 |
| M1-F2 | 다른 고객 사진 → 제출 안 됨 | INTAKE-007 |
| M2-N1 | '제작 가능' + 가격 범위·적용조건 저장 | JUDGE-001, JUDGE-002 |
| M2-N2 | '조건부 가능' + 사유·추가조건 | JUDGE-003, JUDGE-005 |
| M2-N3 | 추가정보 요청 → 추가 제출 → 검토 중 | JUDGE-006, INTAKE-010, STATE-001 |
| M2-F1 | 필수 조건 없이 완료 불가 | JUDGE-005 |
| M2-F2 | '불가' 사유 필수, 완료 시 종료 | JUDGE-004, STATE-003 |
| M3-N1 | 메뉴 가격·추가비용 조건 확인 | PRICE-001, PRICE-006 |
| M3-N2 | 가격 변경 시 변경금액·사유, 동의 무효 | PRICE-003, PRICE-004, PRICE-008, PRICE-009, PRESERVE-008 |
| M3-F1 | 가격 없으면 공개 불가 | PRICE-002 |
| M4-N1 | '보존 가능' → 제작조건 기록 | PRESERVE-001, PRESERVE-002, PRESERVE-003 |
| M4-N2 | '조건부 가능' → 범위 기록, 동의 전 제작 제한 | PRESERVE-004, PRESERVE-005, PRESERVE-009, PRESERVE-006 |
| M4-N3 | 필수 요소 '불가'도 강조 후 동의하면 진행 | PRESERVE-009, PRESERVE-005, PRESERVE-007 |
| M4-F1 | 판정·유효 동의 없으면 제작 시작 불가 | PRESERVE-006 |
| M4-F2 | 동의 뒤 변경 → 무효, 시작 불가 | PRESERVE-008, PRESERVE-006 |
| ~~M4-N4~~ | 재검토 요청 (MVP 이후) | — (PRESERVE-010 예약) |
| S5-N1 | 사례 같은 형식 표시 | CASE-001, ADMIN-002 |
| S5-F1 | 미확인 항목 '확인 필요'·'미제공' | CASE-002, CONTENT-001 |
| S6-N1 | '접수 완료·크리에이터 전달' → '검토 중' | STATUS-001, INTAKE-005, STATE-001 |
| S6-F1 | 열기 전에는 '검토 중' 아님 | STATUS-001 |
| FR-07 | 계정·인증·관리 | AUTH-001~004, ADMIN-009, ADMIN-012 |
| FR-08 | 상태·종료 | STATE-001·002·003, ADMIN-005 |
| FR-09 | 메뉴 관리 | PRICE-002, PRICE-005, PRICE-006, PRICE-007 |
| FR-10 | 제작 시작·완료 기록 | PRESERVE-006, STATE-004 |
| FR-11 | 운영자 도구 | ADMIN-007, ADMIN-002, ADMIN-006 |
| FR-12 | 개인정보·보안 | INTAKE-007·008·009, SEC-004, PRIV-002·003 |
