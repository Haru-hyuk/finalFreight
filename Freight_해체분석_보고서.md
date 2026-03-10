# Freight 프로젝트 해체·분석 보고서

> **작성 조건**: `C:\ssh\finalFreight\Freight` 폴더는 **일체 수정하지 않고** 읽기만 수행한 분석 결과입니다.  
> **저장 위치**: Freight 폴더 **밖** (상위 디렉터리)에 저장.

---

## 1. 프로젝트 개요

- **목적**: 화물 운송 플랫폼 — 화주(견적·매칭·결제·정산), 기사(견적 수락·운송·사진·GPS·정산), 관리자(대시보드·배차·승인·정산·운영).
- **구성**: 백엔드(Spring Boot 4, Java 17, MySQL, Flyway, JWT) + 관리자 웹(React 19, Vite 7) + 모바일(Expo SDK 54, React Native, expo-router). 단일 API 서버로 웹·모바일 공용.
- **규모**: 백엔드 Java 약 315개 파일, gpsload(경로·적재·Route Assembly) 서브시스템 포함. 프론트 웹·모바일 라우트·피처 다수, Mock/실API 이중화 존재.

---

## 2. 아키텍처·디렉터리 구조

### 2.1 백엔드

- **com.freight.backend**: 인증·견적·매칭·결제·정산·알림·문의·공지·트럭·주소·관리자 통합/운영/제재.
- **com.freight.backend.gpsload**: 경로(place-search, find, cached-distance), 적재(LoadPlan, MaxRects3D, ExtremePoints), Route Assembly(조합·시뮬레이션·스코어·수락), GPS 트래킹.
- **config**: Security(JWT, CORS, 역할별 경로), ApiRateLimitFilter, RequestIdFilter, Firebase, Redis 등.
- **entity / repository / service / controller / dto**: 전형적인 레이어드 구조. Admin·Driver·Shipper 역할별 API 분리.

### 2.2 프론트엔드

- **apps/web**: createBrowserRouter 기반. `/dashboard`, `/delivery/live|history`, `/dispatch`, `/orders/*`, `/drivers|trucks/approvals`, `/settlement/*`, `/quotes`, `/matchings`, `/users`, `/ops/*`, `/settings`.
- **apps/mobile**: Expo Router. `(auth)`, `(driver)`(home, run, settlement, inquiries, settings, …), `(shipper)`(home, quotes, matchings, settings, …). `(stack)/order/[id]`, `(stack)/run/[id]` 등 동적 라우트.

### 2.3 DB

- MySQL `transport_db`, Flyway 마이그레이션: V2, V2026030401~0601. 테이블: quotes, quote_items, quote_stops, quote_checklist_items, matches, counter_offers, payments, settlements, drivers, shippers, admins, trucks, delivery_photos, notifications, inquiries, announcements, jwt_refresh_tokens, fcm_tokens(push_devices), gps_logs, load_plans 등.

---

## 3. 핵심 알고리즘 설명

### 3.1 경로 조합 생성 (CombinationGeneratorService)

- **역할**: 후보 견적 목록에서 단건 + 합짐(다건) 조합 생성.
- **로직**:
  - 단건: 모든 후보에 대해 `canLoad(driverState, List.of(quote))` 만족 시 단건 조합으로 추가.
  - 다건: `combinePreference` 가 ALLOW/HOME_ROUTE 일 때만, `isCombineAllowed` 인 견적만 필터.
  - 후보 수 ≥ BEAM_THRESHOLD(15): **Beam Search** (동적 beam width 20~50, pool limit, branch factor). 결과가 3개 미만이면 **Greedy fallback** 병합.
  - 후보 수 < 15: **완전탐색** — 2건 조합(pairs), 3건 조합(triples) 생성. `canLoad`, `canMeetSchedulesInAnyOrder` 로 필터.
- **특징**: Beam으로 대량 후보에서 조합 수를 줄이고, 소량일 때는 완전탐색으로 정확도 확보. Greedy로 빔 결과 부족 시 보완.

### 3.2 3D 빈 패킹 (LoadPlanService + MaxRects3D + ExtremePointsGenerator)

- **역할**: 트럭 적재함(3D)에 화물을 배치해 적재 가능 여부·배치 좌표·통계 반환.
- **MaxRects3D**:
  - 빈 공간을 **Free Box**(직육면체) 리스트로 관리. 박스 배치 시 **6방향 분할**(x±, y±, z±)로 겹치는 Free Box만 쪼갬.
  - `removeDominatedBoxes`: 다른 Free Box에 완전 포함된 작은 빈 공간 제거해 후보 수 감소.
  - MIN_VOLUME(1000 cm³) 미만 조각은 버림.
- **LoadPlanService**:
  - 정렬: **LIFO** — 하차 순서 역순(마지막 하차 먼저 배치 → 안쪽), 바닥전용/적재불가 우선, 깨지기쉬움/무거운 것 우선, 밑면적·높이 순.
  - **Extreme Points** 로 후보 배치점 생성 후, **Best-Fit Decreasing** 스타일로 화물 순서대로 배치. 무게/안정성(중심 오프셋, gravity support ratio) 검사.
  - fail-open: 연속 N회 적재 실패 시 일정 횟수까지 예외를 삼키고 빈 결과로 넘어가 경로 추천이 끊기지 않게 함(RouteAssemblyService 연동).
- **장점**: 3D 빈 공간을 명시적으로 관리해 겹침 없이 배치. LIFO·물성 기반 정렬로 현실적인 적재 순서 반영.
- **주의**: Extreme Points 후보 수가 많아지면 연산량 증가. MIN_VOLUME, PADDING 등 매직 넘버는 튜닝 대상.

### 3.3 경로 조합 평가·캐시 (RouteAssemblyService)

- **역할**: 조합 생성 → 시뮬레이션(거리/시간) → 스코어링 → 상위 N개에 대해 실거리·적재 검증 → 추천 경로 반환.
- **캐시**: 조합별 평가 결과를 `LinkedHashMap`(size 2000, access-order) + TTL 5분으로 인메모리 캐시. 오래된 항목 eviction.
- **fail-open**: LoadPlan 연속 실패 시 `loadPlanFailOpenMaxConsecutive` 까지는 적재 실패를 무시하고 경로만 반환.
- **의존**: CandidateFilterService, CombinationGeneratorService, RouteSimulationService, ScoringService, LoadPlanService, RouteScoringCalibrationService.

### 3.4 운임 계산 (PricingCalculator)

- **역할**: 거리·차종·할증 옵션·상하차 방식·합짐 여부로 운임 추정.
- **로직**: 거리 구간 키 해석 → 기본요금(rateTable) → 할증(PERT 가중평균: (min+4*mid+max)/6) → 플랫폼 수수료 10% → 합짐 시 30% 할인. 상하차 기사비 1만원 반영.
- **특징**: 수식이 명확하고, BigDecimal 사용으로 반올림 일관. 구간·차종별 요율은 외부 테이블(rateTable)에 의존.

### 3.5 매칭 플로우 (MatchService)

- **createMatch**: 화주가 OPEN 견적에 대해 매칭 생성. 동일 견적에 비취소 매칭 있으면 MATCH_ALREADY_EXISTS. READY이고 미수락이면 멱등 반환(재시도 허용).
- **acceptMatch / acceptBatch**: 기사 수락 시 driver_id, accepted, status 갱신. 견적 상태 MATCHED 등 연동.
- **startTransit / completeMatch**: 운송 시작(IN_TRANSIT), 완료(COMPLETED). 결제 완료 여부 등 사전 조건 검사.
- **취소**: CANCELLED 전이, 결제 후 취소 불가 등 비즈니스 규칙 존재.

---

## 4. 장점

- **역할 분리**: Controller → Service → Repository, 도메인별 패키지(quote, match, payment, settlement, driver, shipper, admin)로 읽기 쉬움.
- **경로·적재 알고리즘**: Beam Search + Greedy, 3D MaxRects + Extreme Points + BFD, 시뮬레이션·스코어·캘리브레이션까지 한 플로우로 묶여 있음. 캐시·fail-open으로 안정성 확보.
- **인증·보안**: JWT, 역할별 경로 제한(DRIVER, SHIPPER, ADMIN/SUPER/OPERATOR/CS), CORS·레이트 리밋·RequestId 등 운영 요소 반영.
- **에러 처리**: GlobalExceptionHandler로 CustomException, JWT, validation, 404, 403, 500 등 공통 ErrorResponse 형식. fieldErrors로 필드별 메시지 전달 가능.
- **API 명세**: SpringDoc OpenAPI, `/api-docs`, `/swagger-ui`. api-spec.md로 문서화.
- **DB 버전 관리**: Flyway로 마이그레이션 순서·제약·인덱스 관리.
- **프론트**: 웹·모바일 라우트가 비즈니스 플로우(견적·매칭·결제·정산·배차·승인)와 대체로 대응. 모바일에서 401 시 refresh 자동 재시도(apiClient).

---

## 5. 문제점·로직 이슈

### 5.1 백엔드

- **매칭 멱등성**: READY+미수락일 때만 createMatch 재호출 시 기존 Match를 반환. 다른 상태에서의 재시도 정책(예: 네트워크 오류 후 재요청)은 문서화·테스트 부족할 수 있음.
- **동시 수락**: 같은 매칭을 두 기사가 동시에 수락할 수 있는지 낙관적 락(version)으로만 방지. 고부하 시 충돌 가능성은 부하 테스트로 검증 필요.
- **정산·결제 순서**: 결제 완료 → 정산 생성/갱신 순서가 여러 서비스에 흩어져 있음. 트랜잭션 경계·보상 처리(실패 시 롤백/재시도) 정리하면 유지보수에 유리.
- **경로 조합 캐시**: 인메모리, 서버 재시작·스케일 아웃 시 공유 안 됨. TTL 5분·크기 2000은 트래픽에 따라 튜닝 필요.
- **LoadPlan fail-open**: 연속 실패 시 적재 검증을 건너뛰므로, “적재 불가인데 경로만 추천”되는 경우가 생길 수 있음. 로그·모니터링으로 추적 필요.
- **quoteIdentifier vs quoteId**: 화주 API는 문자열(public_id 또는 숫자), 기사/관리자 API는 Long quoteId. 혼동 시 404·400 원인 되기 쉬움.

### 5.2 프론트엔드

- **Mock/실API 이중화**: 웹에서 useMockMode, isMockModeEnabled, mockData(orders, delivery, drivers, trucks, settlements, activity 등) 다수. 모바일에서 isMockMode, mock-flow, createMockQuoteApi 등. 실제 연동 완료 후 제거·통합이 필요하며, 미제거 시 프로덕션에서 mock 데이터 노출 위험.
- **관리자 웹 401 처리**: 401 시 로그아웃·리다이렉트만 있고, refresh 토큰으로 재시도하는 인터셉터 없음. 모바일만 자동 refresh.
- **공지·문의 전용 페이지 부재**: 웹에는 공지 CRUD·문의 목록/답변 페이지가 라우터에 없음. API는 존재. 모바일은 기사 문의 내역만 있고 “문의하기”는 준비중.
- **거래명세서 형식**: 화주 정산 영수증 화면은 요약형만 제공. 공급자/공급받는자 박스, 품목 테이블, 부가세, 거래 번호 등 법적 거래명세서 레이아웃은 미구현.

### 5.3 DB·일관성

- **마이그레이션**: V2~V2026030601만 확인. 이후 스키마 변경이 있다면 Flyway 버전·순서와 실제 엔티티가 맞는지 점검 필요.
- **fcm_tokens vs push_devices**: 엔티티는 `@Table(name = "push_devices")` 인데 문서·다른 코드에서는 fcm_tokens 로 부를 수 있어 혼동 가능.

### 5.4 운영·설정

- **환경변수 다수**: JWT_SECRET, DB_*, CORS_*, TOSS_*, FCM_*, KAKAO_*, REDIS_*, route.*, algorithm.* 등. 누락 시 기본값 또는 오류로 실패할 수 있음. 배포 체크리스트 정리 필요.
- **레이트 리밋**: Redis 미사용 시 인메모리로만 동작. 서버 다중 인스턴스 시 한 계정/IP가 인스턴스별로 따로 제한됨.

---

## 6. 로직·플로우 요약

- **화주**: 견적 생성(OPEN) → (선택) 역제안 수락 → 매칭 생성(READY) → 기사 수락 대기 → 결제 준비/확정 → 운송 중 트래킹·사진 확인 → 정산 확인/확정.
- **기사**: 견적/경로 추천 조회 → 수락(READY→MATCHED) → 배차 시작(IN_TRANSIT) → 상차/하차 사진·GPS → 완료(COMPLETED) → 정산 조회.
- **관리자**: 대시보드·배차·실시간 배송·정산 승인·기사/트럭 승인·견적/매칭/결제 조회·공지/문의(API만)·운영(이탈·제재·활동 로그).

---

## 7. 정리

- **강점**: 도메인 분리, 경로·적재 알고리즘(Beam, MaxRects3D, BFD, 캐시, fail-open), 운임 계산·매칭 상태 전이·인증·에러 처리까지 한 시스템에 잘 녹아 있음.
- **개선 포인트**: Mock 제거·실API 일원화, 관리자 웹 401 시 refresh, 공지/문의 전용 화면 추가, 거래명세서 형식 구현, 동시성·캐시·환경변수·마이그레이션 정리.
- **알고리즘**: 조합 생성(Beam + Greedy), 3D 빈 패킹(MaxRects + Extreme Points + LIFO 정렬), 경로 시뮬레이션·스코어·캘리브레이션, PERT 운임 할증이 핵심. 각각 파라미터(빔 폭, MIN_VOLUME, TTL, fail-open 횟수 등)는 부하·품질에 따라 튜닝 대상.

이 보고서는 **Freight 폴더를 수정하지 않고** 읽기만으로 작성되었습니다.
