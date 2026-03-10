# Freight 화물 운송 플랫폼 — 완전 분석 보고서

> **분석 대상**: `C:\ssh\finalFreight\Freight`  
> **분석일**: 2026-03-05  
> **범위**: 백엔드·프론트엔드(관리자웹+모바일앱)·데이터베이스·비즈니스 흐름·알고리즘·외부 연동 전체

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [기술 스택 총괄](#2-기술-스택-총괄)
3. [아키텍처 구조도](#3-아키텍처-구조도)
4. [데이터베이스 계층](#4-데이터베이스-계층)
5. [백엔드 심층분석](#5-백엔드-심층분석)
6. [프론트엔드 — 관리자 웹](#6-프론트엔드--관리자-웹)
7. [프론트엔드 — 모바일 앱](#7-프론트엔드--모바일-앱)
8. [비즈니스 흐름 완전 정리](#8-비즈니스-흐름-완전-정리)
9. [알고리즘 계층](#9-알고리즘-계층)
10. [외부 API 연동](#10-외부-api-연동)
11. [프론트-백엔드-DB 연동 파이프라인](#11-프론트-백엔드-db-연동-파이프라인)
12. [보안·운영·인프라](#12-보안운영인프라)

---

## 1. 프로젝트 개요

### 1.1 한 줄 정의

화주가 운송 조건을 제시하고, 기사가 차량 상태·적재 용량·경로 효율을 기반으로 단건 또는 합짐 운송을 계획하여 매칭·결제·배송·정산까지 수행하는 **화물 운송 플랫폼**.

### 1.2 코드 규모

| 영역 | 수치 |
|------|------|
| 백엔드 메인 Java 파일 | ~323개 |
| 백엔드 엔티티 | 24개 |
| 백엔드 컨트롤러 | 31개 |
| 백엔드 서비스 | 32개 |
| 알고리즘/gpsload 하위 파일 | 76개 |
| 관리자 웹 페이지/features | 37 + 123개 |
| 모바일 페이지/features | 41 + 87개 |
| Flyway 마이그레이션 | 9개 |
| API 엔드포인트 수 | 162개 |

### 1.3 사용자 역할

| 역할 | 주요 책임 |
|------|-----------|
| **화주** | 견적 등록(합짐 허용 선택), 역제안 수락/거절, 결제, 배송 추적, 정산 확인 |
| **기사** | 차량 등록, 견적 조회/수락, 경로 추천/직접 선택, 역제안, 운행(GPS·사진), 정산 수령 |
| **관리자** | 사용자/차량/정산 승인, 요금 조정, 배차 관리, 실시간 모니터링, 공지/문의/제재 |

---

## 2. 기술 스택 총괄

### 2.1 백엔드

| 항목 | 기술 |
|------|------|
| 프레임워크 | Spring Boot 4.0.2, Java 17 |
| ORM | JPA/Hibernate |
| DB | MySQL (transport_db), HikariCP |
| 캐시 | Redis (Lettuce) |
| 마이그레이션 | Flyway |
| 인증 | JWT (jjwt 0.11.5) |
| 문서 | SpringDoc OpenAPI 3.0.0 |
| 외부 | Kakao API, TossPayments, FCM, DeepSeek AI, ODCloud |
| 스토리지 | AWS S3 |
| 테스트 | Spring Boot Test, H2 |

### 2.2 관리자 웹

| 항목 | 기술 |
|------|------|
| 프레임워크 | React 19.1.0 |
| 빌드 | Vite 7.2.4 |
| 라우팅 | react-router-dom 7.13.0 |
| 스타일 | Tailwind CSS 3, shadcn/ui (Radix + CVA) |
| HTTP | Axios |
| 아이콘 | Lucide React |
| 디자인 토큰 | @rodia/tokens (모노레포) |
| 패키지 매니저 | pnpm |

### 2.3 모바일 앱

| 항목 | 기술 |
|------|------|
| 프레임워크 | React Native 0.81.5, Expo SDK 54 |
| 라우팅 | expo-router 6.0.23 |
| HTTP | Axios + Orval (OpenAPI 코드 생성) |
| 지도 | WebView + Kakao Maps JS SDK |
| 3D | @react-three/fiber + three.js |
| 저장소 | expo-secure-store |
| 위치 | expo-location |
| 이미지 | expo-image-picker |

---

## 3. 아키텍처 구조도

```
┌─────────────────────────────────────────────────────────────┐
│                     사용자 계층                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ 관리자 웹     │  │ 화주 앱      │  │ 기사 앱          │  │
│  │ React 19     │  │ Expo/RN      │  │ Expo/RN          │  │
│  │ Vite 7       │  │ expo-router  │  │ expo-router      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────────┘  │
│         │ Axios            │ Axios+Orval     │ Axios+Orval  │
└─────────┼──────────────────┼─────────────────┼──────────────┘
          │                  │                 │
          ▼                  ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│              Spring Boot 4 API 서버 (:8080)                 │
│  ┌───────────┐ ┌────────────┐ ┌───────────┐ ┌───────────┐ │
│  │ Security  │ │ Controller │ │  Service   │ │ Algorithm │ │
│  │ JWT Auth  │ │  31개       │ │  32개      │ │ gpsload/  │ │
│  │ CORS      │ │  REST API  │ │  비즈니스   │ │ pricing/  │ │
│  │ Rate Limit│ │  162 endpoints│           │ │ routing/  │ │
│  └───────────┘ └────────────┘ └───────────┘ └───────────┘ │
└──────────┬──────────┬──────────┬──────────┬────────────────┘
           │          │          │          │
    ┌──────▼──┐ ┌─────▼───┐ ┌──▼────┐ ┌──▼──────────────┐
    │ MySQL   │ │  Redis  │ │ AWS   │ │ 외부 API         │
    │transport│ │ 캐시     │ │ S3    │ │ Kakao/Toss/FCM  │
    │_db      │ │ Lettuce │ │       │ │ DeepSeek/ODCloud│
    └─────────┘ └─────────┘ └───────┘ └─────────────────┘
```

---

## 4. 데이터베이스 계층

### 4.1 설정

| 환경 | ddl-auto | Flyway | H2 콘솔 |
|------|----------|--------|---------|
| 개발 | update | 활성 (baseline-on-migrate) | 활성 |
| 운영 | validate | 활성 | 비활성 |

### 4.2 전체 테이블 목록 및 관계

#### 사용자/인증

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **admins** | admin_id, email, password_hash, role | - |
| **drivers** | driver_id, email, password_hash, name, phone, on_duty, status, selected_truck_id | → trucks |
| **shippers** | shipper_id, email, company_name, biz_reg_no, prepaid_balance, status | - |
| **jwt_refresh_tokens** | token_id, user_type, user_id, refresh_token_hash, jti, expires_at | - |
| **push_devices** | device_id, user_type, user_id, fcm_token, is_active | - |

#### 차량

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **trucks** | truck_id, driver_id, vehicle_type, vehicle_body_type, tonnage, max_weight, max_volume, cargo_length/width/height, approval_status | → drivers |
| **truck_spec_catalog** | spec_id, vehicle_type, vehicle_body_type, tonnage, pallet_count 등 | - |

#### 견적/화물

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **quotes** | quote_id, public_id(UUID), shipper_id, truck_id, origin/destination 주소·좌표, distance_km, weight_kg, volume_cbm, vehicle_type, base_price, desired_price, final_price, status, allow_combine, load_method, unload_method | → shippers, trucks |
| **quote_items** | quote_item_id, quote_id, item_name, dimensions, weight_kg, fragile, upright, no_stack, stackable, rotatable, drop_stop_seq | → quotes |
| **quote_stops** | quote_stop_id, quote_id, seq, address, lat/lng, contact_name, window_start_at, window_end_at | → quotes |
| **quote_checklist_items** | quote_checklist_id, quote_id, checklist_item_id, stop_seq, extra_fee | → quotes, checklist_items |
| **checklist_items** | checklist_item_id, category, name, has_extra_fee, base_extra_fee | - |

#### 매칭/역제안

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **matches** | match_id, quote_id, driver_id, accepted, accepted_at, status, match_group_key/type/order, location_sharing_enabled, version(낙관적 락) | → quotes, drivers |
| **counter_offers** | counter_offer_id, quote_id, driver_id, proposed_price, message, status(PENDING/ACCEPTED/REJECTED) | → quotes, drivers |

#### 결제/정산

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **payments** | payment_id, match_id, order_no(UNIQUE), pg_ref(UNIQUE), method, status, amount, paid_at | → matches |
| **settlements** | settlement_id, match_id(UNIQUE), driver_id, shipper_id, total_fare, platform_fee, fast_fee, fuel_cost, toll_fee, driver_payout, settlement_status | → matches, drivers, shippers |

#### 배송 실행

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **delivery_photos** | photo_id, match_id, driver_id, type(PICKUP/DELIVERY), stop_order, stop_label, storage_key | → matches |
| **gps_logs** | gps_log_id, match_id, driver_id, lat, lng, speed_kmh, bearing, logged_at | → matches |

#### 운영/알림

| 테이블 | 주요 컬럼 | FK |
|--------|-----------|-----|
| **notifications** | notification_id, receiver_type, receiver_id, match_id, type, message, is_read | → matches |
| **announcements** | announcement_id, admin_id, title, content, is_pinned | → admins |
| **inquiries** | inquiry_id, shipper_id, driver_id, writer_type, title, content, status, answer | → shippers, drivers |
| **sanction_events** | sanction_id, target_id, target_role, type, status, reason | - |

#### 알고리즘/캐시

| 테이블 | 주요 컬럼 |
|--------|-----------|
| **pricing_rate_catalog** | range_key, vehicle_type, base_rate_won, additional_fare_won |
| **surcharge_options** | code, option_type, min_add_won, max_add_won, multiplier |
| **surcharge_option_vehicle_rates** | surcharge_option_id, vehicle_type, add_won |
| **load_plans** | plan_id, truck_id, utilization, total_weight |
| **load_plan_items** | item_id, plan_id, pos_x/y/z, ori_l/w/h |
| **geocoding_cache** | cache_key, lat, lng, expire_at |
| **route_distance_cache** | cache_key, distance_meters, expire_at |
| **route_recommendation_feedback** | calibration_id, scores, accepted, realized_profit |
| **driver_daily_stats** | (stat_date, driver_id) PK, total_trips, total_revenue |
| **driver_routes** | route_id, driver_id, origin/dest, status |
| **shipper_addresses** | shipper_address_id, shipper_id, label, address |

### 4.3 FK 연관관계 맵

```
drivers ──┬── trucks
          ├── matches ──┬── payments
          ├── counter_offers │── settlements
          ├── delivery_photos │── delivery_photos
          ├── gps_logs       │── gps_logs
          ├── driver_daily_stats │── notifications
          └── driver_routes  └── (quote_id → quotes)
                                    │
shippers ──┬── quotes ──┬── quote_items
           ├── settlements │── quote_stops
           ├── shipper_addresses │── quote_checklist_items → checklist_items
           └── inquiries   └── counter_offers

admins ──┬── announcements
         └── inquiries (answered_by)

load_plans ── load_plan_items
surcharge_options ── surcharge_option_vehicle_rates
```

### 4.4 Flyway 마이그레이션 이력

| 버전 | 내용 |
|------|------|
| V2 | trucks.truck_id AUTO_INCREMENT 보정 |
| V2026030401 | 운영 안정화 인덱스 추가 (trucks, notifications, sanctions, settlements) |
| V2026030402 | matches.version 컬럼, payments.pg_ref 인덱스 |
| V2026030501 | jwt_refresh_tokens 테이블 생성 |
| V2026030502 | payments/settlements UNIQUE 제약 (멱등성) |
| V2026030601 | quote_checklist_items.stop_seq 추가 |
| V2026030801 | quote_stops.window_start_at/end_at 추가 |
| V2026030901 | matches.version NULL → 0 백필 |
| V2026030902 | 인코딩 손상 OPEN 견적 데이터 정리 |

---

## 5. 백엔드 심층분석

### 5.1 패키지 구조

```
com.freight.backend/
├── ai/                     DeepSeek AI 클라이언트
├── config/                 Security, RestClient, AwsS3, JWT, CORS, RateLimit
├── controller/             REST 컨트롤러 31개
├── dto/                    요청/응답 DTO (admin, algorithm, auth, quote, payment 등)
├── entity/                 JPA 엔티티 24개
├── exception/              CustomException, ErrorCode, GlobalExceptionHandler
├── geocoding/              Kakao 지오코딩 + 캐시
├── gpsload/
│   ├── config/             PublicConfig, Redis
│   ├── gps/                GPS 전송 API
│   ├── loadplan/           3D 적재 계획 (MaxRects3D, ExtremePoints)
│   ├── route/              장소 검색, 경로 탐색, 카카오 프록시
│   ├── routeassembly/      경로 추천·평가·수락·스코어링·캘리브레이션
│   └── tracking/           GPS 추적 저장·조회
├── odcloud/                사업자번호 검증
├── pricing/                운임 계산 (PricingCalculator, SurchargeOption)
├── repository/             JPA Repository
├── routing/                RouteDistanceService
├── scheduler/              운영 스케줄러
├── service/                비즈니스 서비스 32개
├── tosspayments/           토스 결제 클라이언트
└── util/                   StopOrderUtils 등
```

### 5.2 API 엔드포인트 요약 (162개)

#### 인증·공개

| 경로 | 메서드 | 역할 |
|------|--------|------|
| `/api/auth/driver/login`, `/shipper/login`, `/admin/login` | POST | 로그인 |
| `/api/auth/driver/signup`, `/shipper/signup` | POST | 회원가입 |
| `/api/auth/refresh` | POST | 토큰 갱신 |
| `/api/auth/logout` | POST | 로그아웃 |
| `/api/auth/me` | GET, PATCH | 내 정보 조회/수정 |
| `/api/config/public` | GET | 공개 설정 (Kakao 키 등) |
| `/api/announcements` | GET | 공지 목록 |
| `/api/health` | GET | 헬스체크 |

#### 화주 (Shipper)

| 경로 | 메서드 | 역할 |
|------|--------|------|
| `/api/shipper/quotes` | POST, GET | 견적 생성/목록 |
| `/api/shipper/quotes/validate` | POST | 견적 검증 + AI 진단 |
| `/api/shipper/quotes/eta-suggestion` | POST | ETA 제안 |
| `/api/shipper/quotes/{id}` | GET, PUT, DELETE | 견적 CRUD |
| `/api/shipper/quotes/{id}/counter-offers` | GET | 역제안 목록 |
| `/api/shipper/counter-offers/{id}/accept, /reject` | PATCH | 역제안 수락/거절 |
| `/api/shipper/matches` | POST | 매칭 생성 |
| `/api/shipper/matches/me` | GET | 내 매칭 목록 |
| `/api/shipper/matches/{id}/tracking` | GET | 실시간 추적 |
| `/api/shipper/payments/prepare, /confirm` | POST | 결제 준비/확인 |
| `/api/shipper/settlements/me` | GET | 정산 목록 |
| `/api/shipper/settlements/{matchId}/confirm` | POST | 정산 확정 |
| `/api/shipper/settlements/{matchId}/statement` | GET | 거래명세서 |

#### 기사 (Driver)

| 경로 | 메서드 | 역할 |
|------|--------|------|
| `/api/driver/trucks` | POST, GET | 트럭 등록/목록 |
| `/api/driver/quotes/{id}/counter-offers` | POST | 역제안 생성 |
| `/api/driver/matches` | GET | 오픈 매칭 목록 |
| `/api/driver/matches/{id}/accept` | POST | 매칭 수락 |
| `/api/driver/matches/accept-batch` | POST | 일괄 수락 |
| `/api/driver/matches/{id}/start` | POST | 운송 시작 |
| `/api/driver/matches/start-batch` | POST | 일괄 운송 시작 |
| `/api/driver/matches/{id}/complete` | POST | 운송 완료 |
| `/api/driver/matches/{id}/photos` | POST, GET | 배송 사진 |
| `/api/driver/matches/{id}/gps` | POST | GPS 전송 |
| `/api/driver/optimization/route-recommendations` | POST | 경로 추천 |
| `/api/driver/optimization/load-plan-preview` | POST | 3D 적재 미리보기 |
| `/api/driver/settlements/{matchId}/statement` | GET | 정산 명세서 |

#### 관리자 (Admin)

| 경로 | 메서드 | 역할 |
|------|--------|------|
| `/api/admin/dashboard` | GET | 대시보드 |
| `/api/admin/users` | GET | 사용자 목록/상태 변경 |
| `/api/admin/quotes` | GET | 견적 관리 |
| `/api/admin/matches` | GET | 매칭 관리 |
| `/api/admin/payments` | GET | 결제 관리 |
| `/api/admin/settlements`, `/settlements/approvals` | GET | 정산 승인 |
| `/api/admin/delivery/live, /history` | GET | 배송 실시간/이력 |
| `/api/admin/dispatch` | GET | 배차 관리 |
| `/api/admin/dispatch/{id}/force-assign` | POST | 강제 배정 |
| `/api/admin/drivers/approvals` | GET, POST | 기사 승인 |
| `/api/admin/trucks/approvals` | GET, POST | 차량 승인 |
| `/api/admin/pricing/vehicles, /additional-options` | GET, PATCH | 요금 관리 |
| `/api/admin/sanctions` | GET, POST | 제재 |
| `/api/admin/announcements` | CRUD | 공지 |
| `/api/admin/inquiries` | GET, PATCH | 문의 |
| `/api/admin/activity-logs` | GET | 활동 로그 |

#### 경로/적재/추적

| 경로 | 메서드 | 역할 |
|------|--------|------|
| `/api/route/place-search` | GET | 장소 검색 |
| `/api/route/find` | POST | 경로 탐색 |
| `/api/route/directions, /multi-directions` | GET, POST | 카카오 길찾기 |
| `/api/load/plan` | POST | 적재 계획 |
| `/api/route-assembly/recommend, /evaluate, /accept` | POST | 경로 추천 |

### 5.3 핵심 서비스 상세

#### QuoteService — 견적 생성 핵심 흐름

```
입력(화주) → 주소 지오코딩(Kakao) → 거리 계산(RouteDistance)
→ 서비스 프로필 추론 → 시간창 유도 → 운임 계산(PricingCalculator)
→ quotes/items/stops/checklist INSERT → open match 보장
→ AI 진단(DeepSeek, optional)
```

- 견적은 단순 INSERT가 아닌, 위치 해석→일정 해석→운임 계산→서비스 프로필 구성→하위 데이터 저장→매칭 가능 보장까지 포함하는 **도메인 집계**
- RouteDistance 실패 시 Haversine 직선거리 × 1.18 fallback

#### MatchService — 매칭 상태 전이

```
Quote OPEN → Match 생성(READY) → 기사 수락(accepted=true)
→ 결제 대기 → 결제 완료 → 운송 시작(IN_TRANSIT) → 운송 완료(COMPLETED)
```

- **낙관적 락**: `version` 필드로 동시 수락 방지
- **결제 타임아웃**: 수락 후 60분 내 결제 미완료 시 `releaseTimedOutAwaitingPaymentMatches`로 자동 해제, Quote `reopen()`
- **일괄 수락/운송 시작**: 합짐 시 `matchGroupKey`로 그룹화

#### CounterOfferService — 역제안

```
기사: 역제안 생성(PENDING) → 화주: 수락(ACCEPTED) → finalPrice 반영 + 매칭 확정
                             → 거절(REJECTED)
```

- `updateStatusIfCurrent`로 낙관적 상태 전이
- 수락 시 `match.acceptIfAvailable`로 동시 수락 방지

#### PaymentService — 결제

```
prepareForToss → orderId 생성, PENDING 결제 레코드
→ 토스 결제창(프론트) → confirmWithToss
→ TossPaymentsClient.confirm → 금액 검증 → COMPLETED
→ SettlementService.createAfterPaymentConfirm → 정산 생성
```

- paymentKey 기준 **멱등 처리**
- 금액 불일치 시 `markPaymentFailedQuietly` 후 예외
- `PaymentCompletionService`: `REQUIRES_NEW` 트랜잭션으로 결제 완료 확정

#### SettlementService — 정산

```
결제 완료 → 정산 생성(PENDING)
→ 화주 확인(confirmByShipper) → COMPLETED
→ 또는 24시간 후 자동 확정(autoConfirmEligibleSettlements)
```

**정산 금액 계산**:
```
driverPayout = totalFare - platformFee(5%) - fastFee(2~3%) - fuelCost(180원/km) - tollFee(40원/km)
```

- 음수/0원 시 `reviewMemo` 기록 + 관리자 알림

#### NotificationService — 알림

- DB 알림 생성 + **커밋 후 비동기 FCM 발송** (`afterCommit`)
- `mirrorToAdmins`: 사용자 알림을 관리자에게도 복사
- 알림 유형: MATCH_CREATED, MATCH_ACCEPTED, PAYMENT_COMPLETED, TRANSIT_STARTED, DELIVERY_COMPLETED 등

### 5.4 스케줄러

| 작업 | 주기 | 역할 |
|------|------|------|
| releaseTimedOutMatches | 1분 | 결제 미완료 매칭 자동 해제 (60분 타임아웃) |
| autoConfirmSettlements | 5분 | 배송완료 후 24시간 경과 시 정산 자동 확정 |
| cleanupOldGpsLogs | 매일 03:00 | 90일 이상 GPS 로그 삭제 |
| cleanupOldNotifications | 매일 04:00 | 30일 이상 알림 삭제 |

---

## 6. 프론트엔드 — 관리자 웹

### 6.1 기술 구성

- **React 19** + **Vite 7** + **react-router-dom 7**
- **Tailwind CSS 3** + **shadcn/ui** (Radix + CVA)
- **Axios** API 클라이언트 (timeout, retry, X-Request-Id, 401 리다이렉트)

### 6.2 디렉토리 구조

```
src/
├── app/            진입점, 레이아웃(AdminLayout, AuthLayout), 라우터, PrivateRoute
├── features/       기능별 모듈 (api + model + ui)
│   ├── admin/      대시보드 API
│   ├── dashboard/  KPI 그리드, 이상징후 피드
│   ├── delivery/   실시간 모니터링, 배송 이력
│   ├── dispatch/   배차 관리
│   ├── drivers/    차주 승인
│   ├── matchings/  매칭 관리
│   ├── orders/     주문 모니터링, 취소 요청
│   ├── ops/        공지, 문의, 활동 로그, 이상징후
│   ├── pricing/    요율표 관리
│   ├── quotes/     견적 관리
│   ├── sanctions/  제재 로그
│   ├── settlements/ 정산 승인/이력
│   ├── shippers/   화주 승인
│   ├── trucks/     차량 승인
│   └── users/      회원 관리
├── pages/          라우트별 페이지 (feature View 래핑)
└── shared/         공통 API 클라이언트, 세션, UI 키트
```

### 6.3 라우트 매핑 (32개)

| 경로 | 기능 |
|------|------|
| `/login` | 관리자 로그인 |
| `/dashboard` | 대시보드 (KPI, 이상징후, 매칭 현황) |
| `/delivery/live` | 실시간 배송 모니터링 |
| `/delivery/history` | 배송 이력 |
| `/dispatch` | 배차 관리 |
| `/orders/monitoring` | 주문 모니터링 |
| `/orders/cancellations` | 취소 요청 |
| `/drivers/approvals` | 차주 승인 |
| `/trucks/approvals` | 차량 승인 |
| `/settlement`, `/settlement/approvals`, `/settlement/history` | 정산 관리 |
| `/quotes`, `/quotes/:quoteId` | 견적 목록/상세 |
| `/matchings`, `/matchings/:matchingId` | 매칭 목록/상세 |
| `/users`, `/users/shippers`, `/users/drivers`, `/users/:userId` | 회원 관리 |
| `/ops/pricing` | 요율표 |
| `/ops/deviations` | 이상징후 |
| `/ops/announcements` | 공지 관리 |
| `/ops/inquiries` | 문의 관리 |
| `/ops/sanctions/logs` | 제재 로그 |
| `/ops/activity-logs` | 활동 로그 |

### 6.4 API 클라이언트 특징

- Base URL: 운영 도메인에서는 same-origin, 로컬에서는 `:8080`
- 인증: `Authorization: Bearer ${token}` (session 또는 `localStorage.rodia_admin_token`)
- GET 재시도: 408, 429, 502, 503, 504 시 최대 N회
- 401 시 세션 정리 + `/login` 리다이렉트

---

## 7. 프론트엔드 — 모바일 앱

### 7.1 기술 구성

- **Expo SDK 54** + **expo-router 6** + **React Native 0.81.5**
- **Axios** + **Orval** (OpenAPI 코드 생성)
- **expo-secure-store** (토큰 저장)
- **WebView + Kakao Maps JS SDK** (지도)
- **@react-three/fiber + three.js** (3D 적재)

### 7.2 라우팅 구조

```
app/
├── (auth)/login           로그인/회원가입
├── (driver)/
│   ├── home               기사 홈
│   ├── quotes/            오더 보드
│   ├── run/               운행 탭
│   ├── settlement         정산 목록
│   ├── settlement/[matchId] 정산 상세
│   ├── profile            프로필
│   ├── verification       본인인증
│   ├── announcements      공지
│   ├── notifications      알림
│   ├── inquiries          문의
│   ├── settings/          설정 (계정, 차량)
│   └── (stack)/
│       ├── order/[id]     오더 상세/추천
│       └── run/[id]       운행 상세
├── (shipper)/
│   ├── home               화주 홈
│   ├── quotes/            견적 목록/생성/상세/수정
│   ├── matchings/         매칭 목록
│   ├── profile            프로필
│   ├── verification       본인인증
│   ├── announcements      공지
│   ├── notifications      알림
│   ├── inquiries          문의
│   └── settings/          설정 (계정, 사업자, 주소록, 결제수단, 세금계산서, 거래명세서)
└── debug/                 디버그
```

### 7.3 주요 기능 모듈

| 모듈 | 역할 | 핵심 API |
|------|------|----------|
| **auth** | 로그인/회원가입, useAuth | POST /api/auth/*/login, /signup |
| **quote** | 견적 생성(Step1~3), 주소 검색 | POST /api/shipper/quotes |
| **matching** | 매칭 생성/수락/취소/추적 | /api/shipper|driver/matches/* |
| **counter-offer** | 역제안 CRUD | /api/driver|shipper/counter-offers/* |
| **payment** | 토스 결제 모달 | /api/shipper/payments/* |
| **driver-orders** | 오더 보드, 경로 추천 FAB | /api/driver/optimization/* |
| **driver-reco** | 경로 맵(WebView), 3D 적재(R3F) | /api/route-assembly/* |
| **driver-run** | 운행 화면, GPS 60초 전송, 사진 업로드, 완료 | /api/driver/matches/*/gps, /photos |
| **settlement** | 정산 목록/상세, 거래명세서 | /api/driver|shipper/settlements/* |

### 7.4 지도 컴포넌트 (RecoRouteWebView)

- WebView에서 Kakao Maps JS SDK 로드
- `/api/config/public`에서 `kakaoJsAppKey` 동적 조회
- 마커, CustomOverlay(번호), Polyline(경로선) 표시
- 경로 캐시 (LRU 40개)
- 카카오맵 외부 링크/내비게이션 연동

### 7.5 3D 적재 (RecoLoadScene3D)

- `@react-three/fiber` + `three.js`
- Placement 배열로 화물 박스 렌더링
- 트럭 바닥/레일/문/캡 표시
- X-ray 모드 (투명도 조절)
- 화물 선택, 번호 라벨

### 7.6 API 클라이언트 특징

- Base URL: `EXPO_PUBLIC_API_BASE_URL` (기본 localhost:8080)
- 토큰: expo-secure-store (웹은 localStorage fallback)
- 401 시 refresh 토큰으로 자동 갱신, 실패 시 세션 만료
- `sync-expo-api-base-url.mjs`로 LAN IP 자동 갱신

---

## 8. 비즈니스 흐름 완전 정리

### 8.1 전체 흐름도

```
[화주 앱]                    [백엔드]                     [기사 앱]
    │                           │                           │
    │ ① 회원가입/로그인          │                           │ ① 회원가입/로그인
    │──────────────────────────>│<──────────────────────────│
    │                           │                           │ ② 차량 등록
    │                           │<──────────────────────────│
    │                    [관리자 웹] ③ 기사/차량 승인         │
    │                           │                           │
    │ ④ 견적 생성               │                           │
    │  (출발지/도착지/화물/차량)  │                           │
    │──────────────────────────>│ 지오코딩→거리→운임→AI→저장  │
    │                           │ open match 보장            │
    │                           │                           │
    │                           │──────── 오픈 견적 목록 ───>│ ⑤ 견적 조회
    │                           │                           │
    │                           │<── 경로 추천 요청 ────────│ ⑥ 추천/직접선택
    │                           │ RouteAssembly→Simulation  │
    │                           │ →LoadPlan→Scoring          │
    │                           │──── 추천 결과 ───────────>│
    │                           │                           │ ⑦ 3D 적재 미리보기
    │                           │                           │
    │                           │<── 역제안 (optional) ─────│ ⑧ 역제안
    │ ⑨ 역제안 수락/거절        │                           │
    │──────────────────────────>│ finalPrice 반영            │
    │                           │                           │
    │                           │<── 매칭 수락 ─────────────│ ⑩ 수락
    │                           │ accepted=true, READY      │
    │                           │                           │
    │ ⑪ 결제                    │                           │
    │ prepareForToss           │                           │
    │──────────────────────────>│ orderId 생성, PENDING     │
    │ 토스 결제창               │                           │
    │ confirmWithToss          │                           │
    │──────────────────────────>│ TossPayments confirm      │
    │                           │ 정산 생성                  │
    │                           │ 알림(결제완료)             │
    │                           │                           │
    │                           │<── 운송 시작 ─────────────│ ⑫ 운송 시작
    │                           │ IN_TRANSIT                │
    │                           │                           │ ⑬ 상차 사진 업로드
    │                           │<── GPS 60초 주기 ─────────│ ⑭ GPS 전송
    │ ⑮ 실시간 추적             │                           │
    │<──────────────────────────│ currentLocation+path      │
    │                    [관리자 웹] 실시간 모니터링          │
    │                           │                           │
    │                           │<── 경유지 하차 사진 ──────│ ⑯ 경유지 사진
    │                           │<── 최종 하차 사진 ────────│ ⑰ 하차 사진
    │                           │<── 배송 완료 ─────────────│ ⑱ 완료
    │                           │ COMPLETED, DELIVERED      │
    │ ⑲ 배송완료 알림           │                           │
    │<──────────────────────────│                           │
    │                           │                           │
    │ ⑳ 정산 확인 (또는 24h 자동) │                          │ ㉑ 정산 수령
    │──────────────────────────>│ COMPLETED                 │
    │                           │                           │
    │ ㉒ 거래명세서              │                           │ ㉒ 거래명세서
    │<──────────────────────────│──────────────────────────>│
```

### 8.2 상태 전이 요약

#### Quote 상태
```
OPEN → MATCHED → IN_TRANSIT → DELIVERED
  │                              │
  └──── (취소) ─── CANCELLED ────┘
  └──── (타임아웃) → OPEN (reopen)
```

#### Match 상태
```
READY(accepted=false) → READY(accepted=true) → IN_TRANSIT → COMPLETED
                          │                                     │
                          └──── CANCELLED ──────────────────────┘
```

#### Payment 상태
```
PENDING → COMPLETED / FAILED / REFUNDED
```

#### Settlement 상태
```
PENDING → COMPLETED (화주 확인 or 24h 자동) / PROCESSING / FAILED
```

#### CounterOffer 상태
```
PENDING → ACCEPTED / REJECTED
```

### 8.3 운임 계산 파이프라인

```
거리(km) + 차량종류 → DistanceRangeResolver → PricingRateTable → 기본요금
+ 할증옵션(SurchargeOptionRules) → 차종별 고정/가산/배율 할증
+ 상하차 방식(ServiceProfile) → 서비스 요금
+ PERT 가중평균: (min + 4*mid + max) / 6
+ 플랫폼 수수료 10%
+ 합짐 할인 30% (allow_combine=true일 때)
= 최종 운임 (final_price)
```

### 8.4 정산 금액 계산

```
총 운임 (total_fare) = 결제 금액
- 플랫폼 수수료 (5%)
- 빠른 배송 수수료 (FAST 2%, INSTANT 3%)
- 연료비 (180원/km)
- 통행료 (40원/km)
= 기사 실수령액 (driver_payout)
```

---

## 9. 알고리즘 계층

### 9.1 Route Assembly — 경로 추천

```
기사 위치/차량 상태 + 오픈 견적
→ CandidateFilterService (거리·속도·시간 필터)
→ CombinationGeneratorService (beam search 조합)
→ RouteSimulationService (시간·거리 시뮬레이션)
→ LoadPlanService (3D 적재 가능성 검증)
→ ScoringService (수익·적재율·경로 품질 스코어링)
→ 상위 N개 추천 반환
```

**추천 모드**:
- SIMPLE: 단건/블록 순서
- SMART: 합짐 최적화
- 결과 없으면 교차 시도

### 9.2 Route Simulation

- **방문 순서**: PICKUP → WAYPOINT* → DELIVERY
- **경로 최적화**: 2-opt, swap, reorder 휴리스틱
- **시간대별 속도**: 출퇴근(7-9,17-20) 20km/h, 야간(23-5) 50km/h, 주말 +5km/h, 기본 40km/h
- **시간창 위반** 계산
- Haversine 빠른 시뮬레이션 vs 실제 경로 API 정밀 시뮬레이션

### 9.3 Scoring — 경로 스코어링

| 축 | 요소 |
|----|------|
| **consolidationScore** | 적재율(CBM·무게), 다건 보너스, 클러스터 보너스 |
| **profitScore** | 마진 비율, 가치 per km |
| **routeScore** | 공차 비율, 경로 이탈, 총 거리 |
| **urgencyBonus** | 배송 마감 임박 보너스 |
| **scheduleViolationPenalty** | 일정 위반 패널티 |

- `RouteDecisionIntelligenceService`: 수락/정시 확률 예측
- `RouteScoringCalibrationService`: 가중치 보정 (피드백 루프)

### 9.4 3D Load Plan — 적재 계획

- **알고리즘**: Extreme Points + MaxRects3D + Best-Fit Decreasing
- **LIFO 정렬**: stopOrder 역순 (마지막 하차 화물을 안쪽에)
- **제약**: bottomOnly, noStack, fragile, maxStackWeight, 중력 지지율
- **차량 바디별 정책**: STANDARD, SIDE_LOADING, TOP_LOADING, HEIGHT_LIMITED
- **결과**: placed 여부, 배치 좌표(x,y,z), 회전 방향, 적재 불가 화물 검출

### 9.5 캐시 구조

| 캐시 | 저장소 | TTL |
|------|--------|-----|
| 지오코딩 | DB (geocoding_cache) | 24시간 |
| 경로 거리 | DB (route_distance_cache) | 720시간 |
| 조합 평가 | 메모리 LRU | 5분, 2000개 |
| 경로 좌표 | 프론트 메모리 | 40개 LRU |

---

## 10. 외부 API 연동

| API | 용도 | 사용 서비스 | 인증 |
|-----|------|-------------|------|
| **Kakao Geocoding** | 주소→좌표, 좌표→주소 | GeocodingService | REST API Key |
| **Kakao Mobility** | 경로 거리·시간 | RouteDistanceService, KakaoRouteService | REST API Key |
| **Kakao Place** | 장소 검색 | KakaoPlaceClient | REST API Key |
| **Kakao Maps JS** | 지도 렌더링 (프론트) | RecoRouteWebView | JavaScript Key |
| **TossPayments** | 결제 승인 | PaymentService → TossPaymentsClient | Basic Auth (secretKey) |
| **Firebase FCM** | 푸시 알림 | NotificationService → FcmService | Service Account |
| **DeepSeek AI** | 견적 AI 진단/조언 | QuoteService → DeepSeekClient | API Key |
| **ODCloud** | 사업자번호 검증 | OdcloudService | API Key |
| **AWS S3** | 배송 사진 저장 | DeliveryPhotoService | AWS SDK |

---

## 11. 프론트-백엔드-DB 연동 파이프라인

### 11.1 견적 생성 파이프라인

```
[모바일] 출발지/도착지/화물/차량 입력
→ POST /api/shipper/quotes
→ [백엔드] GeocodingService(Kakao) → RouteDistanceService → PricingCalculator
→ [DB] quotes, quote_items, quote_stops, quote_checklist_items INSERT
→ [DB] matches INSERT (open match 보장)
→ [모바일] 견적 상세 조회 (실 API)
```

### 11.2 경로 추천 파이프라인

```
[모바일] 기사 위치 + 선택/오픈 견적
→ POST /api/driver/optimization/route-recommendations
→ [백엔드] AlgorithmGatewayService
  → QuoteCandidateService (오픈 견적 후보)
  → CandidateFilterService (필터)
  → CombinationGeneratorService (beam search)
  → RouteSimulationService (시간/거리)
  → LoadPlanService (3D 적재)
  → ScoringService (스코어)
→ [모바일] RecoRouteWebView(지도) + RecoLoadScene3D(3D 적재) 렌더링
```

### 11.3 결제 파이프라인

```
[모바일] "결제하기" 터치
→ POST /api/shipper/payments/prepare
→ [DB] payments INSERT (PENDING)
→ [모바일] TossPaymentModal WebView 오픈
→ 토스 결제 SDK → 카드결제
→ POST /api/shipper/payments/confirm
→ [백엔드] TossPaymentsClient.confirm(paymentKey, orderId, amount)
→ [DB] payments UPDATE (COMPLETED)
→ [DB] settlements INSERT (PENDING)
→ [DB] notifications INSERT → FCM 발송
→ [모바일] 결제완료 표시
```

### 11.4 배송 실행 파이프라인

```
[모바일-기사] 운송 시작
→ POST /api/driver/matches/{id}/start
→ [DB] matches UPDATE (IN_TRANSIT), quotes UPDATE (IN_TRANSIT)
→ 알림(운송시작)

[모바일-기사] GPS 60초 주기 전송
→ POST /api/driver/matches/{id}/gps
→ [DB] gps_logs INSERT (중복/미세이동 필터)

[모바일-화주] 실시간 추적
→ GET /api/shipper/matches/{id}/tracking
→ [DB] gps_logs 최신점 + recentPath 조회

[모바일-기사] 상차/하차/경유지 사진
→ POST /api/driver/matches/{id}/photos (multipart)
→ [S3] 파일 업로드
→ [DB] delivery_photos INSERT (type, stop_order, stop_label)

[모바일-기사] 배송 완료
→ POST /api/driver/matches/{id}/complete
→ [DB] matches UPDATE (COMPLETED), quotes UPDATE (DELIVERED)
→ 알림(배송완료)
```

### 11.5 정산 파이프라인

```
[결제 완료 시] SettlementService.createAfterPaymentConfirm
→ [DB] settlements INSERT (PENDING)
→ 금액 계산: totalFare - platformFee - fastFee - fuelCost - tollFee = driverPayout

[화주] POST /api/shipper/settlements/{matchId}/confirm → COMPLETED
[또는] 스케줄러 24시간 후 자동 확정 → COMPLETED

[기사/화주] GET /api/*/settlements/{matchId}/statement
→ 거래명세서 응답 (발행자, 금액, 항목 상세)
```

---

## 12. 보안·운영·인프라

### 12.1 인증/인가

- **JWT 기반 stateless 인증** (access + refresh token)
- JwtAuthenticationFilter → UsernamePasswordAuthenticationFilter 앞에 배치
- refresh token: DB 저장 (`jwt_refresh_tokens`), hash + jti로 관리
- 역할별 접근 제어:
  - `/api/admin/**` → ADMIN, SUPER, OPERATOR, CS
  - `/api/driver/**` → DRIVER, ADMIN
  - `/api/shipper/**` → SHIPPER, ADMIN
  - 공개 경로: login, signup, refresh, swagger, health, announcements

### 12.2 Rate Limiting

| 경로 | 제한 |
|------|------|
| auth | 20/분 |
| payment | 10/분 |
| eta | 30/분 |
| api (기본) | 240/분 |

### 12.3 CORS

- 개발: localhost 3000/5173/5174/8081~8083/19006 등 허용
- 운영: 운영 도메인만 허용, allow-wildcard: false

### 12.4 운영 설정 (production)

- `ddl-auto: validate`, `show-sql: false`
- Swagger 비활성화
- Logging: root WARN, com.freight INFO
- Actuator: health, info, metrics, prometheus 노출
- Graceful shutdown
- Tomcat/HikariCP/Redis timeout 및 pool 설정

### 12.5 배송 사진 저장

- 기본: 로컬 파일 시스템 (`delivery.photo.storage-dir`)
- S3: region, bucket, prefix 설정 완비
- `DeliveryPhotoService`가 S3/로컬 분기 처리

### 12.6 환경변수 요약

**백엔드** (`application.yml`):
- `JWT_SECRET`, Kakao API keys, Toss secret/client key, DeepSeek API key, FCM service account path, AWS S3 credentials

**관리자 웹** (`.env`):
- `VITE_API_BASE_URL`, `VITE_API_TIMEOUT_MS`, 기능 플래그 (`VITE_USE_*`)

**모바일** (`.env`):
- `EXPO_PUBLIC_API_BASE_URL`, `EXPO_PUBLIC_API_TIMEOUT_MS`, `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY`

---

## 부록: 서비스 간 의존 관계 맵

```
QuoteService
  ├── GeocodingService (Kakao)
  ├── RouteDistanceService (Kakao)
  ├── PricingCalculator
  │     ├── PricingRateTable
  │     └── DistanceRangeResolver
  ├── SurchargeOptionService
  ├── DeepSeekClient (AI)
  └── MatchService.ensureOpenMatch

MatchService
  ├── AlgorithmGatewayService.previewLoadPlan
  └── NotificationService

CounterOfferService
  └── NotificationService

PaymentService
  ├── TossPaymentsClient
  ├── PaymentCompletionService
  ├── SettlementService
  ├── PaymentFailureService
  └── NotificationService

SettlementService
  ├── RouteDistanceService
  └── NotificationService

AlgorithmGatewayService
  ├── RouteAssemblyService
  │     ├── CandidateFilterService
  │     ├── CombinationGeneratorService
  │     ├── RouteSimulationService
  │     │     ├── KakaoRouteService
  │     │     └── CachedRouteService (Redis)
  │     ├── ScoringService
  │     │     ├── RouteDecisionIntelligenceService
  │     │     └── RouteScoringCalibrationService
  │     └── LoadPlanService
  │           └── MaxRects3D + ExtremePointsGenerator
  └── GeocodingService

NotificationService
  ├── FcmService (Firebase)
  └── AdminRepository

DeliveryPhotoService
  └── AWS S3 Client
```

---

> **이 문서는 Freight 프로젝트의 프론트엔드(관리자 웹 + 모바일 앱), 백엔드(Spring Boot), 데이터베이스(MySQL), 알고리즘(경로 추천·3D 적재·스코어링), 외부 API 연동(Kakao·Toss·FCM·DeepSeek), 비즈니스 흐름(견적→매칭→결제→운송→정산)을 코드베이스 기준으로 완전 분석한 결과물입니다.**
