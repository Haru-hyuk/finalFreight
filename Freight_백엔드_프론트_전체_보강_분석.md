# Freight 프로젝트 — 백엔드 나머지 패키지 & 프론트엔드 전체 보강 분석

> **작성 조건**: Freight 폴더 **수정 없이** 읽기만 수행.  
> **저장 위치**: Freight 폴더 **밖** (`C:\ssh\finalFreight\`).  
> **선행 문서**: `Freight_해체분석_보고서.md`, `Freight_심층분석_서비스_알고리즘.md`

---

## Part A. 백엔드 나머지 패키지 (전체 읽기·분석)

### A.1 Entity (도메인 엔티티)

#### Quote
- **테이블**: `quotes`, 인덱스: shipper_id, status, delivery_schedule.
- **상태 흐름**: OPEN → MATCHED → IN_TRANSIT → DELIVERED; reopen() 시 OPEN, cancel() 시 CANCELLED.
- **주요 필드**: publicId(UUID), shipperId, truckId, 출발/도착 주소·좌표, distanceKm, weightKg, volumeCbm, vehicleType/vehicleBodyType, basePrice/distancePrice/extraPrice/desiredPrice/finalPrice, allowCombine, loadMethod/unloadMethod, pickupScheduleStart/deliveryDeadline/deliverySchedule, status.
- **메서드**: updateFrom(전체 필드), updateByAdmin(관리자 수정), updateResolvedCoordinates(좌표 보정), markInTransit/markDelivered/markMatched/reopen/cancel, isOpen().

#### Match
- **테이블**: `matches`, 인덱스: quote_id, driver_id, status, (driver_id, status), (quote_id, status).
- **상태**: READY → IN_TRANSIT → COMPLETED / CANCELLED.
- **필드**: quoteId, driverId, accepted, acceptedAt, status, matchGroupKey/Type/Order(합짐용), locationSharingEnabled, version(낙관적 락).
- **메서드**: accept(driverId), assignGroup(groupKey, groupType, groupOrder), cancel(), startTransit(), complete(), updateLocationSharing(), releaseForRematch().

#### Payment
- **테이블**: `payments`, unique: order_no, pg_ref.
- **상태**: PENDING → COMPLETED / FAILED / REFUNDED.
- **필드**: matchId, orderNo(토스 orderId), method(CARD/TRANSFER/PREPAID), status, paidAt, attemptId, amountType, pgRef(토스 paymentKey), totalAmount.
- **메서드**: complete(paidAt, paymentKey), fail().

#### 기타 Entity 요약
- **Driver/Shipper/Admin**: 로그인·프로필용 (email, name, phone 등). Driver: selectedTruckId, clearSelectedTruck/selectTruck.
- **Truck**: driverId, 차종/본체/톤수, cargoLength/Width/Height, maxWeight/maxVolume, approved, approvalStatus.
- **QuoteItem, QuoteStop, QuoteChecklistItem**: 견적 상세(품목, 경유지, 체크리스트).
- **CounterOffer**: 역제안.
- **Settlement, DeliveryPhoto, Notification, Inquiry, Announcement, FcmToken(push_devices), JwtRefreshToken, SanctionEvent, DriverDailyStat, DriverRoute, ShipperAddress, ChecklistItem**: 각 도메인별 CRUD·연관 테이블.

---

### A.2 Config (보안·필터)

#### SecurityConfig
- **CSRF 비활성화**, **CORS** (allowed-origins 설정, prod에서 wildcard 금지).
- **SessionCreationPolicy.STATELESS**, JWT 인증.
- **경로별 역할**:
  - permitAll: `/api/auth/driver|shipper|admin/login`, signup, refresh, swagger, actuator, `/api/config/public`, route-assembly/health 등.
  - route/place-search, route-assembly, reference, load, admin: DRIVER/SHIPPER/ADMIN/SUPER/OPERATOR/CS 조합.
  - `/api/driver/**`: DRIVER, ADMIN.
  - `/api/shipper/**`: SHIPPER, ADMIN.
  - `/api/**`: authenticated.
- **JwtAuthenticationFilter**를 UsernamePasswordAuthenticationFilter 앞에 추가.
- **requireHttps** 옵션 시 redirectToHttps.

#### JWT
- **JwtTokenProvider**: 토큰 발급/검증, 만료 시간.
- **JwtAuthenticationFilter**: Authorization Bearer 추출, UserDetails 로드.
- **JwtAuthenticationEntryPoint / JwtAccessDeniedHandler**: 401/403 응답.

#### 기타
- **ApiRateLimitFilter**: 레이트 리밋 (Redis 없으면 인메모리).
- **RequestIdFilter**: X-Request-Id.
- **SecurityHeadersFilter**: 보안 헤더.
- **PasswordEncoderConfig**, **RestClientConfig**, **FirebaseConfig**.

---

### A.3 Controller (30개) — 역할 요약

| 패키지/컨트롤러 | 역할 |
|----------------|------|
| AuthController | driver/shipper/admin 로그인·회원가입, refresh, /me 조회·수정, logout |
| DriverOptimizationController | **기사 앱 전용** 경로 추천(/route-recommendations), 적재 미리보기(/load-plan-preview), 노선 선택 미리보기(/route-selection-preview) — AlgorithmGatewayService 래퍼 |
| QuoteController | 견적 CRUD (화주/관리자) |
| DriverQuoteController | 기사용 견적 목록·상세 |
| ShipperMatchController | 화주 매칭 생성·목록·상세 |
| DriverMatchController | 기사 매칭 수락·목록·운송 시작/완료 |
| PaymentController | 결제 준비·확정 (토스 연동) |
| DriverSettlementController / ShipperSettlementController | 정산 조회 |
| AdminTransportController | 배차·강제 배정 등 |
| AdminTruckController / AdminOpsController / AdminSanctionController / AdminAnnouncementController / AdminIntegrationController | 관리자 트럭·운영·제재·공지·통합 |
| TruckController | 트럭 CRUD (기사) |
| DriverProfileController | 기사 프로필·근무 상태 |
| ShipperAddressController / ShipperSettingsController | 화주 주소록·설정 |
| DeliveryPhotoController | 상/하차 사진 |
| NotificationController / FcmTokenController | 알림·FCM 토큰 |
| InquiryController | 문의 목록·생성·상세 |
| AnnouncementController | 공지 목록(공개) |
| ChecklistItemController / ReferenceCatalogController | 체크리스트·카탈로그 |
| DriverCounterOfferController / ShipperCounterOfferController | 역제안 |
| HealthController | 헬스체크 |
| AdminWebCompatController | 관리자 웹 호환 API |

---

### A.4 Geocoding

#### GeocodingService
- **역할**: 주소 → 위경도 (Kakao 주소/키워드 검색 API).
- **캐시**: 인메모리(ConcurrentHashMap) + Redis + DB(GeocodingCache). TTL 설정 가능(기본 86400초).
- **키**: 주소 정규화 후 SHA-256.
- **정규화**: 괄호/쉼표 이후 제거, "101동/1201호/3층" 제거, 끝 숫자 정리.
- **지역 검사**: extractRegionToken(시도), extractDistrictToken(구/군/시). 불일치 시 후보 거부.
- **키워드 fallback**: 주소 검색 실패 시 keyword 검색, isPlausibleFallbackMatch로 쿼리-후보 유사도 확인.
- **isValidCoordinate**: lat/lng null·0·범위(-90~90, -180~180) 검사.

#### GeocodingCache, GeocodingCacheRepository, GeocodingResult
- DB 캐시 엔티티·조회·저장, 결과 DTO(lat, lng, normalizedAddress).

---

### A.5 TossPayments

#### TossPaymentsClient
- **confirm(paymentKey, orderId, amount)**: POST https://api.tosspayments.com/v1/payments/confirm, Basic auth(secretKey:).
- **isConfigured()**: secretKey 설정 여부. 준비는 프론트 결제창에서 orderId/amount/clientKey로 진행.
- **TossPaymentConfirmRequest/Response**: 요청/응답 DTO.

---

### A.6 Exception

#### ErrorCode
- **AUTH_***: AUTH_INVALID_TOKEN, AUTH_EXPIRED_TOKEN, AUTH_UNAUTHORIZED, AUTH_FORBIDDEN.
- **REQUEST**: INVALID_REQUEST, INVALID_INPUT_VALUE, DUPLICATE_EMAIL, INVALID_BUSINESS_INFO, DRIVER_TRUCK_REQUIRED.
- **MATCHING**: MATCH_NOT_FOUND, MATCH_ALREADY_ACCEPTED, MATCH_ALREADY_EXISTS, MATCH_PAYMENT_REQUIRED, MATCH_CANCEL_NOT_ALLOWED_AFTER_PAYMENT, QUOTE_NOT_OPEN.
- **EXTERNAL**: EXTERNAL_API_ERROR, ORIGIN/DESTINATION/STOP_GEOCODE_FAILED, ROUTE_DISTANCE_FAILED.
- **USER**: USER_NOT_FOUND.
- **COMMON**: INTERNAL_ERROR.

#### GlobalExceptionHandler
- **CustomException** → ErrorCode status/message.
- **ExpiredJwtException, JwtException** → AUTH_INVALID_TOKEN.
- **MethodArgumentNotValidException, ConstraintViolationException** → fieldErrors 리스트 + 400.
- **MethodArgumentTypeMismatchException, MissingServletRequestParameterException** → 400.
- **HttpMessageNotReadableException** → JSON 형식 오류 400.
- **DataIntegrityViolationException** → 400.
- **IllegalArgumentException** → 400.
- **HttpRequestMethodNotSupportedException** → 405.
- **HttpMediaTypeNotSupportedException** → 415.
- **AccessDeniedException** → AUTH_FORBIDDEN.
- **NoResourceFoundException** → 404.
- **RuntimeException / Exception** → 500, 로그에 requestId/path 출력.
- **공통**: ErrorResponse(success, code, status, message, path, timestamp, requestId, fieldErrors). RequestIdFilter에서 requestId 해결.

---

### A.7 Repository (25개)

- **QuoteRepository**: findByQuoteIdInAndStatus, findOpenCandidatesByOriginBoundingBox 등.
- **MatchRepository**: findByQuoteId, findOpenMatchesForMarket, acceptIfAvailable(원자적 수락), findByDriverIdAndStatusNot, findByShipperIdAndStatusNotCancelled, findByAcceptedTrueAndStatusAndAcceptedAtBefore 등.
- **PaymentRepository**: existsByMatchIdAndStatus, findByMatchIdAndStatus 등.
- **DriverRepository, ShipperRepository, AdminRepository, TruckRepository** 및 나머지 엔티티별 JpaRepository/커스텀 쿼리.

---

## Part B. 프론트엔드 전체 코드 파일 목록·화면/플로우별 분석

### B.1 웹 (관리자) — React + Vite + createBrowserRouter

#### 라우트 구조 (routes.tsx 전체)
- **AuthLayout**: `/login`, `/` → redirect `/dashboard`.
- **PrivateRoute + AdminLayout** (인증 필수):
  - **대시보드**: `/dashboard` → DashboardPage.
  - **배송**: `/delivery/live`, `/delivery/history` → DeliveryLiveMonitoringPage, DeliveryHistoryPage.
  - **배차**: `/dispatch` → DispatchManagementPage.
  - **오더**: `/orders/monitoring`, `/orders/cancellations`, `/orders/cancellations/:requestId` → OrdersMonitoringPage, OrderCancellationRequestsPage, OrderCancellationRequestDetailPage.
  - **승인**: `/drivers/approvals`, `/trucks/approvals` → DriverApprovalPage, TruckApprovalPage.
  - **정산**: `/settlement`, `/settlement/approvals`, `/settlement/history`, `/withdrawals`, `/settlement/:settlementId` → SettlementPage, SettlementApprovalPage, SettlementHistoryPage, WithdrawalManagementPage, SettlementDetailsPage.
  - **견적/매칭**: `/quotes`, `/quotes/:quoteId`, `/matchings`, `/matchings/:matchingId` → QuoteListPage, QuoteDetailPage, MatchingListPage, MatchingDetailPage.
  - **사용자**: `/users`, `/users/shippers`, `/users/drivers`, `/users/:userId` → UserListPage, ShipperListPage, DriverListPage, UserDetailPage.
  - **운영**: `/ops/pricing`, `/ops/deviations`, `/ops/matching-anomalies`, `/ops/sanctions/logs`, `/ops/activity-logs`, `/settings` → PricingManagementPage, DeviationManagementPage, MatchingAnomalyManagementPage, SanctionsLogPage, ActivityLogPage, SettingsPage.
- **NotFound**: `*` → NotFoundPage.

#### 웹 앱 진입점
- **App.tsx**: RouterProvider(router). **mock-mode**: `isMockModeEnabled()` 항상 false, setMockModeEnabled 무연산 (실연동 빌드용).

#### 웹 파일 규모
- **약 198개** ts/tsx/js 파일 (apps/web). features별 admin, dashboard, delivery, dispatch, drivers, matchings, orders, ops, pricing, quotes, sanctions, settlements, trucks, users 등 + shared/ui, app/router, pages.

---

### B.2 모바일 (Expo Router) — 기사/화주 탭·스택

#### 루트 구조
- **app/_layout.tsx**: ThemeProvider, ActiveOrderProvider, Stack(headerShown: false). useAuth().bootstrap()로 초기화.
- **app/index.tsx**: Redirect to `/(auth)/login`.

#### 인증
- **(auth)/_layout.tsx**: 로그인 등. `/(auth)/login` → 로그인 후 role에 따라 `/(driver)/home` 또는 `/(shipper)/home` 리다이렉트.

#### 기사 (driver)
- **(driver)/_layout.tsx**:
  - **인증/role**: status !== "authenticated" → Redirect 로그인; role !== "driver" → Redirect 화주 홈. pendingVerificationRole === "driver" 이면 verification 또는 home만 허용.
  - **탭**: BottomTabBar — home, quotes(오더), run(운행), settlement(정산), profile(내 정보). 활성 키는 segments 기반 pickActiveKey.
  - **하단 바 숨김**: verification, (stack), settlement 상세, **운행 중(run 상세)** 시 TRANSIT/IN_TRANSIT 일 때.
  - Stack 내부: settlement/[matchId] 등. 탭 전환 시 router.replace("/(driver)/home" | quotes | run | settlement | profile).
- **라우트**: (driver)/home, (driver)/quotes, (driver)/run, (driver)/settlement, (driver)/settlement/[matchId], (driver)/settings, (driver)/verification, (driver)/(stack)/order/[id], (driver)/(stack)/run/[id] 등.

#### 화주 (shipper)
- **(shipper)/_layout.tsx**:
  - **인증/role**: role !== "shipper" → Redirect 기사 홈. pendingVerificationRole === "shipper" 이면 verification/home만 허용.
  - **탭**: home, quotes(견적 내역), profile. matchings는 탭에 없고 quotes로 표시.
  - **하단 바 숨김**: quotes/create, quotes 상세([id]|detail), settings/tax-invoices 상세, verification.
  - Stack: settings/tax-invoices/[matchId] (modal).
- **라우트**: (shipper)/home, (shipper)/quotes, (shipper)/quotes/create, (shipper)/quotes/[id], (shipper)/matchings, (shipper)/settings (주소록, 결제수단, 세금계산서 등), (shipper)/verification.

#### 모바일 Mock
- **mock-flow/store.ts**: MockFlowState(quotesById, matchesById, counterOffersById, counterOfferIdsByQuote, nextQuoteId/MatchId/CounterOfferId). createMockFlowSeed()로 시드 생성, getMockFlowState/resetMockFlowState. cloneQuoteDetail, cloneMatch, cloneCounterOffer 등으로 상태 복제. **실제 API 미사용 시** 견적/매칭/역제안 플로우 테스트용.

#### 모바일 파일 규모
- **약 488개** ts/tsx/js 파일 (apps/mobile). app/(auth)|(driver)|(shipper), features(auth, quote, driver-home, driver-orders, driver-run, settlement, shipper-settings 등), entities, shared/api/generated(orval 스키마), shared/lib(mock-flow, policy, storage 등), widgets/layout.

---

### B.3 화면/플로우별 정리 (문서 Freight_프론트_페이지_유무_정리.md 반영)

| 항목 | 기사 앱 | 화주 앱 | 관리자 웹 |
|------|---------|---------|-----------|
| 상차 | ❌ 오더 상세 내 단계 (order/[id]) | - | - |
| 운행중 | ❌ run 상세 내 단계 (run/[id]) | - | - |
| 하차완료 | ❌ 오더/run 상세 내 단계 | - | - |
| 운송상태확인 | - | ❌ 견적 상세에서 확인 | - |
| 운송 완료 | ❌ 상세/정산에서 표시 | ❌ 견적 상세에서 표시 | - |
| 공지사항 | ❌ (홈 카드만) | ❌ | ❌ 전용 페이지 없음 |
| 거래명세서/정산 | ✅ settlement, settlement/[matchId] | ✅ settings/tax-invoices(·/[matchId]) | 정산 상세 등 |
| 1:1 문의 | △ 문의 내역만, 작성은 준비중 | ❌ | ❌ 목록/답변 페이지 없음 |

- **관리자 웹**: 공지 CRUD·문의 목록/답변 전용 라우트 없음. API는 존재.
- **거래명세서 형식**: 화주 정산 영수증은 요약형; 공급자/공급받는자 박스·품목 테이블·부가세·거래번호 등 법적 거래명세서 레이아웃은 미구현으로 문서화됨.

---

### B.4 API 연동·Mock

- **웹**: useMockMode, isMockModeEnabled 등 있으나 현재 mock-mode.ts에서 **항상 false** (실연동 빌드).
- **모바일**: isMockMode, mock-flow(store/seed/types), createMockQuoteApi 등. **실제 연동 시** mock 분기 제거 필요.
- **모바일 API 클라이언트**: shared/api/generated (orval 기반 스키마·api), 401 시 refresh 재시도 등 (apiClient) — 관리자 웹에는 401 시 refresh 인터셉터 없음(문서 언급).

---

## Part C. 정리

### 백엔드 나머지 요약
- **Entity**: Quote/Match/Payment 상태 전이·필드·인덱스 명확. 나머지 24개 엔티티는 도메인별 CRUD·연관.
- **Config**: Security 경로별 역할·CORS·JWT 필터·레이트리밋·RequestId·헤더.
- **Controller**: 30개, Auth/DriverOptimization/Quote/Match/Payment/정산/관리자/트럭/알림/문의 등 역할 분리.
- **Geocoding**: Kakao 주소/키워드, 인메모리+Redis+DB 캐시, 지역/정규화 검사.
- **TossPayments**: 결제 승인(confirm)만 백엔드, 준비는 프론트.
- **Exception**: ErrorCode 일원화, GlobalExceptionHandler로 CustomException/JWT/validation/404/403/500 공통 ErrorResponse, fieldErrors 지원.

### 프론트엔드 요약
- **웹**: createBrowserRouter, AdminLayout 하위에 대시보드·배송·배차·오더·승인·정산·견적·매칭·사용자·운영 라우트 전부 존재. Mock 모드 비활성.
- **모바일**: Expo Router, (auth)|(driver)|(shipper) 그룹, 기사 5탭(홈/오더/운행/정산/프로필), 화주 3탭(홈/견적/프로필). 상차/운행중/하차는 전용 라우트 없이 오더·run 상세 단계로 처리. Mock-flow는 견적/매칭/역제안 데모용.
- **누락/미완성**: 공지 전용 페이지(세 앱), 문의 작성(기사 준비중)·문의 목록/답변(화주·관리자), 관리자 401 시 refresh, 거래명세서 법적 형식 미구현.

이 문서는 **Freight 폴더를 수정하지 않고** 읽기만으로 작성되었습니다.
