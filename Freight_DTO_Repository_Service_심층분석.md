# Freight 백엔드 — DTO·Repository·Service 심층 분석

> **작성 조건**: Freight 폴더 **수정 없이** 파일 단위 전체 읽기 수행.  
> **저장 위치**: `C:\ssh\finalFreight\`.  
> **선행 문서**: `Freight_해체분석_보고서.md`, `Freight_심층분석_서비스_알고리즘.md`, `Freight_백엔드_프론트_전체_보강_분석.md`

---

## Part 1. DTO 패키지 (파일 단위 전체)

경로: `backend/src/main/java/com/freight/backend/dto/` 및 `gpsload/tracking/dto/`.

### 1.1 admin

| 파일 | 용도 | 필드·비고 |
|------|------|-----------|
| **ActivityLogResponse** | 활동 로그 응답 | id, timestamp, action, targetId, mode, message. AdminIntegrationService.listActivityLogs() 타입 안전 버전. |
| **AdminDispatchForceAssignRequest** | 관리자 강제 배정 | driverId. |
| **AdminPricingAdditionalUpdateRequest** | 추가 요금 수정 | additionalPricingId, additionalFare, rateDelta, active. |
| **AdminPricingVehicleUpdateRequest** | 차종 요금 수정 | vehiclePricingId, baseFare, additionalFare, surchargeRate, active. |
| **AdminQuoteUpdateRequest** | 견적 관리자 수정 | quoteId, status, cargoType, desiredPrice, finalPrice, distanceKm, weightKg, volumeCbm, 주소, allowCombine, loadMethod, unloadMethod, deadlineAt, checklistSummary. |
| **AdminReviewRequest** | 관리자 검토 | action, reason. |
| **AdminSanctionCreateRequest** | 제재 생성 | targetId, type, reason, amount. |
| **AdminTruckSpecUpdateRequest** | 차량 제원 수정 | vehicleTypeKr, categoryKr, vehicleModel, tonnage, maxWeight, maxWeightDisplay, maxVolume, cargoLengthCm, cargoWidthCm, cargoHeightCm, palletCount, palletStandardMm, doorPosition, sourceName. |
| **AdminUserStatusUpdateRequest** | 사용자 상태 수정 | status. |
| **DeliveryHistoryRowResponse** | 배송 이력 목록 | matchId, quoteId, shipperName, driverName, origin/destinationAddress, departAt, arriveAt, matchStatus, settlementStatus, totalFare, driverPayout. |
| **DispatchRowResponse** | 배차 관리 목록 | matchId, quoteId, shipperName, cargoType, 주소, requestedAt, departAt, arriveAt, driverName, truckName, matchStatus, accepted, currentVolumeCbm, remainingVolumeCbm, routeDistanceKm, totalFare, driverPayout, platformFee, paymentStatus, settlementStatus, unreadNotificationCount, deviationSeverity. |
| **DriverApprovalRowResponse** | 기사 승인 목록 | driverId, requestedAt, name, phone, vehicleSummary, licenseStatus, approvalStatus, documents(List), reviewMemo. |
| **LiveDeliveryDetailResponse** | 실시간 배송 상세 | matchId, cargoType, cargoWeightKg, truckType, truckWeightTon, truckVolumeCbm, totalRouteKm, routeProgressPercent, deviationReason, plannedRoute(List<RoutePoint>), currentRoute(List<RoutePoint>), timeline(List<TimelineEvent>). 내부 RoutePoint(lat, lng, recordedAt), TimelineEvent(id, label, occurredAt, note). |
| **LiveDeliveryRowResponse** | 실시간 배송 행 | matchId, quoteId, driverId, driverName, shipperName, 주소, currentLat/Lng, speedKmh, progressPercent, deviationDistanceKm, routeUpdatedAt, liveStatus. |
| **PaginatedResponse&lt;T&gt;** | 페이지네이션 | items(List&lt;T&gt;), total. static of(items, total). |
| **SettlementApprovalRowResponse** | 정산 승인 목록 | settlementId, matchId, driverId, driverName, shipperName, dueDate, totalFare, driverPayout, settlementStatus, approvalStatus, reviewMemo. |
| **TruckApprovalRowResponse** | 차량 승인 목록 | truckId, driverId, driverName, requestedAt, plateNumber, vehicleType, capacity, manufacturingYear, insuranceStatus, approvalStatus, documents(List), reviewMemo. |

### 1.2 algorithm

| 파일 | 용도 | 필드·검증 |
|------|------|-----------|
| **LoadPlanPreviewRequest** | 적재 미리보기 요청 | truckId, quoteIds(@NotEmpty List&lt;Long&gt;). |
| **RouteRecommendRequest** | 경로 추천 요청 | currentLat/Lng(@NotNull, -90~90, -180~180), endLat/Lng, combinePreference(ALLOW/DISALLOW/HOME_ROUTE), mode(SIMPLE/SMART), loadedWeightKg, loadedVolumeCbm, maxPickupDistanceKm, maxCombineCount, maxRecommendations, maxVisitCount(@Min(1)), selectedQuoteIds, truckId. |
| **RouteSelectionPreviewRequest** | 노선 선택 미리보기 | currentLat/Lng, endLat/Lng, combinePreference, mode, loadedWeightKg/VolumeCbm, maxPickupDistanceKm, maxCombineCount, maxRecommendations, maxVisitCount, quoteIds(@NotEmpty), selectedRouteRank(@Min(1)), truckId. |

### 1.3 announcement

| 파일 | 용도 | 필드 |
|------|------|------|
| **AnnouncementCreateRequest** | 공지 생성 | title, content, isPinned, publish. |
| **AnnouncementResponse** | 공지 응답 | announcementId, adminId, title, content, isPinned, publishedAt, createdAt, updatedAt. from(Announcement). |
| **AnnouncementUpdateRequest** | 공지 수정 | title, content, isPinned, publish. |

### 1.4 auth

| 파일 | 용도 | 필드·검증 |
|------|------|-----------|
| **LoginRequest** | 로그인 | email(@NotBlank, @Email), password(@Size 4~100). |
| **MeResponse** | 내 정보 | id, role, email, name, phone. |
| **MeUpdateRequest** | 내 정보 수정 | name, email, phone. |
| **RefreshTokenRequest** | 리프레시 | refreshToken(@NotBlank). |
| **TokenResponse** | 토큰 | accessToken, refreshToken, tokenType, expiresIn, role, userId. |

### 1.5 checklist

| 파일 | 용도 | 필드 |
|------|------|------|
| **ChecklistItemResponse** | 체크리스트 항목 | checklistItemId, category, name, icon, hasExtraFee, baseExtraFee, requiresExtraInput, extraInputLabel, sortOrder. |

### 1.6 common

| 파일 | 용도 | 필드 |
|------|------|------|
| **ErrorResponse** | API 오류 응답 | success, code, message, status, path, timestamp, requestId, fieldErrors(List&lt;FieldErrorItem&gt;). FieldErrorItem: field, message. |

### 1.7 counter

| 파일 | 용도 | 필드 |
|------|------|------|
| **CounterOfferCreateRequest** | 역제안 생성 | proposedPrice(@Positive), message(@Size 500). |
| **CounterOfferResponse** | 역제안 응답 | counterOfferId, quoteId, driverId, proposedPrice, message, status, createdAt, respondedAt. from(CounterOffer). |
| **CounterOfferAcceptResponse** | 역제안 수락 응답 | counterOfferId, quoteId, matchId, driverId, counterOfferStatus, quoteStatus, matchStatus, paymentRequired, nextAction. of(offer, match, quoteStatus). |

### 1.8 delivery

| 파일 | 용도 | 필드 |
|------|------|------|
| **DeliveryPhotoResponse** | 배송 사진 | photoId, matchId, driverId, type, fileUrl, takenAt, lat, lng, fileSize, mimeType, stopOrder, stopLabel, createdAt. from(DeliveryPhoto). |

### 1.9 driver

| 파일 | 용도 | 필드·검증 |
|------|------|-----------|
| **DriverOnDutyRequest** | 근무 상태 변경 | enabled(@NotNull). |
| **DriverOnDutyResponse** | 근무 상태 | driverId, onDuty. |
| **DriverSignupRequest** | 기사 가입 | email(@NotBlank, @Email), password(8~100, 영문+숫자), name(2~50), phone(정규식), address, addressDetail, bankName, bankAccount(10~14자리). |
| **DriverSignupResponse** | 기사 가입 결과 | driverId. |

### 1.10 inquiry

| 파일 | 용도 | 필드 |
|------|------|------|
| **InquiryCreateRequest** | 문의 생성 | title(@NotBlank), content(@NotBlank). |
| **InquiryAnswerRequest** | 문의 답변 | answer(@NotBlank). |
| **InquiryResponse** | 문의 응답 | inquiryId, shipperId, driverId, writerType, title, content, status, answer, answeredByAdminId, answeredAt, createdAt. from(Inquiry). |

### 1.11 match

| 파일 | 용도 | 필드 |
|------|------|------|
| **MatchCreateRequest** | 매칭 생성 | quoteId(@NotNull, @Positive). |
| **MatchResponse** | 매칭 응답 | matchId, quoteId, driverId, accepted, status, matchGroupKey/Type/Order, locationSharingEnabled, locationSharingUpdatedAt, acceptedAt, createdAt, updatedAt. from(Match). |
| **BatchStartTransitRequest** | 일괄 운송 시작 | matchIds(@NotEmpty List&lt;@NotNull Long&gt;). |
| **BatchStartTransitResponse** | 일괄 운송 시작 결과 | matchGroupKey, startedCount, matches(List&lt;MatchResponse&gt;). |

### 1.12 notification

| 파일 | 용도 | 필드 |
|------|------|------|
| **FcmTokenUpsertRequest** | FCM 토큰 등록 | deviceType(FcmToken.DeviceType, @NotNull), fcmToken(@NotBlank). |
| **NotificationResponse** | 알림 | notificationId, matchId, type, message, isRead, createdAt. from(Notification). |
| **UnreadCountResponse** | 미읽음 개수 | unreadCount. static of(count). |

### 1.13 payment

| 파일 | 용도 | 필드·검증 |
|------|------|-----------|
| **PaymentPrepareRequest** | 결제 준비 | matchId(@NotNull), amount(@NotNull, @Min(100)), orderName. |
| **PaymentPrepareResponse** | 결제 준비 결과 | paymentId, orderId, amount, orderName, clientKey. |
| **PaymentConfirmRequest** | 결제 확정 | paymentKey(@NotBlank), orderId(@NotBlank), amount(@NotNull, @Min(100)). |
| **PaymentResponse** | 결제 상세 | paymentId, matchId, orderNo, method, status, paidAt, attemptId, amountType, pgRef, totalAmount, createdAt. from(Payment). |

### 1.14 quote

| 파일 | 용도 | 필드·비고 |
|------|------|-----------|
| **QuoteCreateRequest** | 견적 생성 | truckId, origin/destination 주소·상세·위경도, sender/receiver 이름·연락처, distanceKm, weightKg(@NotNull,@Min(1)), volumeCbm(@PositiveOrZero), vehicleType/BodyType, cargoName/Type/Desc, basePrice/distancePrice/desiredPrice(@NotNull 등), allowCombine, loadMethod/unloadMethod, pickupScheduleStart, deliveryDeadline, deliverySchedule, checklistItems(@Valid), quoteItems(@Valid), stops(@Valid). |
| **QuoteCreateResponse** | 견적 생성 결과 | quoteId, quotePublicId(UUID), originLat/Lng, destinationLat/Lng, stops(List&lt;QuoteStopResponse&gt;). |
| **QuoteUpdateRequest** | 견적 수정 | QuoteCreateRequest와 유사(일부 필드만). checklistItems, quoteItems, stops 포함. |
| **QuoteDetailResponse** | 견적 상세 | quoteId, quotePublicId, shipperId, truckId, 주소·좌표·거리·화물·가격·일정·status, quoteItems, checklistItems, stops. |
| **QuoteListResponse** | 견적 목록 | quoteId, quotePublicId, truckId, 주소, distanceKm, vehicleType/BodyType, cargoName, desiredPrice, finalPrice, status, createdAt. |
| **QuoteItemRequest** | 견적 품목 요청 | itemName, itemType, itemDescription, quantity, lengthCm~heightCm, unitWeightKg, unitVolumeCbm, fragile, upright, noStack, bottomOnly, rotatable, stackable, maxStackWeightKg, handlingTags, sortOrder, dropStopSeq. (수동 getter/setter) |
| **QuoteItemResponse** | 견적 품목 응답 | 동일 필드 + quoteItemId, 생성자/getter만. |
| **QuoteStopRequest** | 경유지 요청 | seq, address, lat, lng, contactName, contactPhone, deptName, managerName. |
| **QuoteStopResponse** | 경유지 응답 | quoteStopId + QuoteStopRequest 필드. |
| **QuoteChecklistItemRequest** | 견적 체크리스트 요청 | checklistItemId, extraInput, extraFee, stopSeq. |
| **QuoteChecklistItemResponse** | 견적 체크리스트 응답 | checklistItemId, extraInput, extraFee, stopSeq. |
| **QuoteEtaSuggestionRequest** | ETA 제안 요청 | originAddress/destinationAddress(@NotBlank, @Size 255), originLat/Lng, destinationLat/Lng(@DecimalMin/Max), stops(@Valid), pickupScheduleStart(@NotNull). |
| **QuoteEtaSuggestionResponse** | ETA 제안 응답 | record: pickupScheduleStart, distanceKm, estimatedTravelSeconds, handlingBufferSeconds, proposedDeliveryDeadline. |
| **QuoteValidationResponse** | 견적 검증·AI 분석 | enum OverallStatus(GOOD,NORMAL,RISKY), DispatchSpeed(FAST,NORMAL,SLOW), LoadSafety(SAFE,WARN,RISK), PriceFit(LOW,NORMAL,HIGH). LoadAnalysis(currentKg, capacityKg, usagePercent, safety, label), PriceAnalysis(userDesiredPrice, minPrice, maxPrice, weightedPrice, suggestedPrice, fit, label). estimatedMinPrice/MaxPrice/WeightedPrice, comments, overallStatus, dispatchSpeed, badge, loadAnalysis, priceAnalysis, confidence, aiSummary, reasons, actions. |
| **DriverQuoteSummaryResponse** | 기사용 견적 요약 | quoteId, 주소·좌표, cargoName/Type/Desc, finalPrice, distanceKm, weightKg, volumeCbm, itemCount, allowCombine, vehicleType/BodyType, loadMethod/unloadMethod, pickupScheduleStart, deliveryDeadline, deliverySchedule, status, createdAt/UpdatedAt, quoteItems, checklistItems, stops. (생성자+getter) |

### 1.15 reference

| 파일 | 용도 | 필드 |
|------|------|------|
| **TruckSpecReferenceResponse** | 차량 제원 기준 | record: vehicleType, vehicleTypeKr, vehicleBodyType, categoryKr, tonnage, maxWeight, maxWeightDisplay, maxVolume, cargoLengthCm~cargoHeightCm, palletCount, palletStandardMm, doorPosition, sourceName. |
| **PricingRateReferenceResponse** | 운임 기준 | record: rangeKey, minDistanceKm, maxDistanceKm, vehicleType, baseRateWon, sourceName. |

### 1.16 settlement

| 파일 | 용도 | 필드 |
|------|------|------|
| **SettlementResponse** | 정산 상세 | settlementId, matchId, driverId, shipperId, totalFare, platformFee, fastFee, routeDistanceKm, fuelCost, tollFee, driverPayout, shipperPaymentStatus/Method, shipperPaidAt, settlementType/Status, dueDate, completedAt, createdAt, updatedAt. from(Settlement). |
| **DriverSettlementSummaryResponse** | 기사 정산 요약 | driverId, total/pending/completed/failed SettlementCount, total/pending/completed/failed PayoutAmount, monthPayoutAmount, weekCompletedCount, weekCompletedPayoutAmount, calculatedAt. |

### 1.17 shipper

| 파일 | 용도 | 필드·검증 |
|------|------|-----------|
| **ShipperSignupRequest** | 화주 가입 | email, password(8~100, 영문+숫자), name(2~50), companyName(100), phone(정규식), address, addressDetail, bizRegNo(사업자), bizPhone, openDate(yyyyMMdd), ownerName. |
| **ShipperSignupResponse** | 화주 가입 결과 | shipperId. |
| **ShipperAddressUpsertRequest** | 주소 등록/수정 | label(@NotBlank,@Size 100), isDefault, address(@NotBlank,@Size 255), addressDetail(@Size 255), memo(@Size 500). |
| **ShipperAddressItemResponse** | 주소 항목 | id, label, isDefault(@JsonProperty), address, addressDetail, memo. |
| **ShipperPaymentMethodSummaryResponse** | 결제 수단 요약 | id, type, provider, holderName, last4, registeredAt, lastUsedAt, usageCount, isDefault. |

### 1.18 truck

| 파일 | 용도 | 필드·검증 |
|------|------|-----------|
| **TruckCreateRequest** | 트럭 등록 | vehicleType/BodyType(@NotBlank), tonnage(@NotNull,@Positive), maxWeight(@NotNull,@Positive), maxVolume(@Positive), cargoLength/Width/Height(@Positive), name(@NotBlank,@Size 20), imageUrl, approved, insurance(@NotBlank), odometerKm(@PositiveOrZero), lastInspectionDate(@PastOrPresent). |
| **TruckCreateResponse** | 트럭 등록 결과 | truckId. |
| **TruckUpdateRequest** | 트럭 수정 | vehicleType, vehicleBodyType, tonnage, maxWeight, maxVolume, cargoLength/Width/Height, name, imageUrl, approved, insurance, odometerKm, lastInspectionDate. |
| **TruckResponse** | 트럭 상세 | truckId, driverId, vehicleType, vehicleBodyType, tonnage, maxWeight, maxVolume, cargoLength/Width/Height, name, imageUrl, approved, approvalStatus, reviewMemo, selected, insurance, odometerKm, lastInspectionDate, createdAt, updatedAt. |
| **TruckApprovalUpdateRequest** | 트럭 승인 변경 | approved. |

### 1.19 gpsload/tracking/dto

| 파일 | 용도 | 필드 |
|------|------|------|
| **GpsLogUpsertRequest** | GPS 로그 저장 | lat/lng(@NotNull, -90~90, -180~180), speedKmh(0~250), bearing(0~360). |
| **TrackingResponse** | 추적 조회 | matchId, matchStatus, locationSharingEnabled, locationSharingUpdatedAt, lastReceivedAt, missingSignalWarning, currentLocation(DriverLocation), recentPath(List&lt;HistoryPoint&gt;). DriverLocation: lat, lng, speedKmh, bearing, loggedAt. HistoryPoint: lat, lng, loggedAt. |
| **TrackingShareUpdateRequest** | 위치 공유 ON/OFF | enabled(@NotNull). |

---

## Part 2. Repository 패키지 (파일 단위 전체)

경로: `backend/.../repository/` 및 `gpsload/.../repository/`.

### 2.1 핵심 도메인

| Repository | 엔티티 | 주요 메서드·쿼리 |
|------------|--------|------------------|
| **QuoteRepository** | Quote | findByStatus, findByQuoteIdInAndStatus, findByShipperId, findByPublicId(UUID), countByCreatedAtAfter, countByStatus, sumFinalPrice, sumUnsettledFinalPrice, countByShipperIds, updateStatusIfCurrent(quoteId, expectedStatus, nextStatus, updatedAt), findOpenCandidatesByOriginBoundingBox(status, minLat, maxLat, minLng, maxLng, Pageable). |
| **QuoteItemRepository** | QuoteItem | findByQuoteId, findByQuoteIdIn, deleteByQuoteId, sumEffectiveQuantityByQuoteId, sumEffectiveQuantityByQuoteIdIn → QuoteItemQuantityProjection(quoteId, totalQuantity). |
| **QuoteStopRepository** | QuoteStop | findByQuoteIdOrderBySeqAsc, findByQuoteIdInOrderByQuoteIdAscSeqAsc, deleteByQuoteId. |
| **QuoteChecklistItemRepository** | QuoteChecklistItem | findByQuoteId, findByQuoteIdIn, deleteByQuoteId. |
| **MatchRepository** | Match | findByQuoteId, findOpenMatchesForMarket(status, now), findByDriverId, findByDriverIdAndStatus, findByDriverIdAndStatusNot, findAllByQuoteId, findByAcceptedTrueAndStatusAndAcceptedAtBefore, findByStatus, findByDriverIdIsNotNullAndStatusIn, countByStatus, findByMatchIdAndDriverId, findByIdForUpdate(@Lock PESSIMISTIC_WRITE), existsByQuoteIdAndStatusNot, findByShipperIdAndStatusNotCancelled, findByMatchIdAndShipperId, countByShipperIdsNotCancelled, countByDriverIds, countNonCancelled, countDriverCompleted, findRecentMatches(Pageable), findByQuoteIdIn, findByStatusFiltered(status, Pageable), countByStatusFiltered, findByAcceptedAndStatusFiltered(accepted, status, Pageable), countByAcceptedAndStatusFiltered, acceptIfAvailable(matchId, driverId, acceptedAt) @Modifying. |
| **DriverRepository** | Driver | findByEmail, findByStatusIgnoreCase, countByCreatedAtAfter, countPendingApprovals, findPendingApprovals. |
| **ShipperRepository** | Shipper | findByEmail, findFirstByOrderByShipperIdAsc, countByCreatedAtAfter. |
| **TruckRepository** | Truck | findByDriverId, findByDriverIdIn, findByApprovedFalseOrderByCreatedAtDesc, countPendingApprovals, findPendingApprovals. |

### 2.2 결제·정산

| Repository | 엔티티 | 주요 메서드 |
|------------|--------|-------------|
| **PaymentRepository** | Payment | findByMatchId, findByMatchIdIn, existsByMatchId, findByMatchIdInOrderByCreatedAtDesc, findByOrderNo, findByOrderNoForUpdate(@Lock), existsByMatchIdAndStatus, findFirstByMatchIdAndStatusOrderByCreatedAtDesc, findByPgRef, findByPgRefForUpdate(@Lock), existsByPgRefAndStatus. |
| **SettlementRepository** | Settlement | findByMatchId, findByMatchIdForUpdate(@Lock), findByMatchIdIn, findByDriverId, findByShipperId, countByDriverId, countByDriverIdAndSettlementStatus, findBySettlementStatus, findBySettlementStatusNot, findPendingOrNullBySettlementStatus(Pageable 가능), findNotStatusOrderByCreatedAtDesc(Pageable 가능), sumDriverPayoutByDriverId, sumDriverPayoutByDriverIdAndSettlementStatus, sumDriverPayoutByDriverIdAndCreatedAtAfter, sumDriverPayoutByDriverIdAndStatusAndCompletedAtAfter, countByDriverIdAndStatusAndCompletedAtAfter, findByDriverIdAndSettlementStatus, existsByMatchId. |

### 2.3 역제안·알림·기타

| Repository | 엔티티 | 주요 메서드 |
|------------|--------|-------------|
| **CounterOfferRepository** | CounterOffer | findByQuoteIdOrderByCreatedAtDesc, findByDriverIdOrderByCreatedAtDesc, existsByQuoteIdAndDriverIdAndStatus, deleteByQuoteId, updateStatusIfCurrent(offerId, expectedStatus, nextStatus, respondedAt) @Modifying. |
| **NotificationRepository** | Notification | findByReceiverTypeAndReceiverIdOrderByCreatedAtDesc, countByReceiverTypeAndReceiverIdAndIsReadFalse, countByMatchIdAndIsReadFalse, findByReceiverTypeIsNullAndIdGreaterThanOrderByIdAsc(Pageable), countUnreadByMatchIds(matchIds), deleteByMatchId, deleteByCreatedAtBefore(threshold) @Modifying. |
| **AnnouncementRepository** | Announcement | findAllByOrderByCreatedAtDesc, findAllByPublishedAtIsNotNullOrderByIsPinnedDescPublishedAtDescCreatedAtDesc. |
| **DeliveryPhotoRepository** | DeliveryPhoto | findByMatchIdOrderByCreatedAtAsc, existsByMatchIdAndType, findFirstByMatchIdAndTypeOrderByCreatedAtDesc. |
| **InquiryRepository** | Inquiry | findByShipperIdOrderByCreatedAtDesc, findByDriverIdOrderByCreatedAtDesc, findAllByOrderByCreatedAtDesc. |
| **FcmTokenRepository** | FcmToken | findByFcmToken, findByUserTypeAndUserIdAndIsActiveTrue. |
| **AdminRepository** | Admin | findByEmail. |
| **JwtRefreshTokenRepository** | JwtRefreshToken | findByJti, revokeActiveTokensByUser(userType, userId, revokedAt) @Modifying. |
| **ShipperAddressRepository** | ShipperAddress | findByShipperIdOrderByIsDefaultDescUpdatedAtDescCreatedAtDesc, findByShipperAddressIdAndShipperId, findFirstByShipperIdOrderByUpdatedAtDescCreatedAtDesc, clearDefaultByShipperId @Modifying. |
| **DriverRouteRepository** | DriverRoute | findByDriverIdOrderByCreatedAtDesc, findByStatusOrderByCreatedAtDesc. |
| **ChecklistItemRepository** | ChecklistItem | findByEnabledTrueOrderBySortOrderAsc, findTopByCategoryAndNameOrderByChecklistItemIdAsc, findByCategoryAndEnabledTrueOrderBySortOrderAsc, existsByCategoryAndNameIgnoreCaseAndEnabledTrue, findFirstByCategoryAndNameIgnoreCase. |
| **SanctionEventRepository** | SanctionEvent | findAllByOrderByCreatedAtDesc(Pageable 가능). |
| **SurchargeOptionRepository** | SurchargeOptionEntity | findByCodeInAndEnabledTrue, findAllByOrderByCodeAsc(Pageable 가능), findByCode. |
| **SurchargeOptionVehicleRateRepository** | SurchargeOptionVehicleRate | findByOption_IdIn. |
| **DriverDailyStatRepository** | DriverDailyStat | findByIdDriverIdOrderByIdStatDateDesc, findByIdDriverIdAndIdStatDateBetweenOrderByIdStatDateDesc. (복합키 DriverDailyStatId) |

### 2.4 gpsload

| Repository | 엔티티 | 주요 메서드 |
|------------|--------|-------------|
| **GpsLogRepository** | GpsLog | findTopByMatchIdOrderByLoggedAtDesc, findTop100ByMatchIdOrderByLoggedAtDesc, findByMatchIdOrderByLoggedAtDesc(Pageable/simple), findByMatchIdAndLoggedAtAfterOrderByLoggedAtDesc, deleteByLoggedAtBefore(threshold) @Modifying. |
| **LoadPlanRepository** | LoadPlan | JpaRepository 기본만. |
| **TruckDimensionRepository** | TruckDimension | JpaRepository 기본만. |
| **TruckSpecCatalogRepository** | TruckSpecCatalog | findByTonnageAndVehicleBodyType, findByVehicleTypeAndVehicleBodyType, findByVehicleTypeOrderByVehicleBodyTypeAsc, findAllByOrderByVehicleTypeAscVehicleBodyTypeAsc(Pageable 가능), findCanonicalVehicleTypes(vehicleType), findCanonicalVehicleTypesByCompactCode(compactVehicleType), findTonnagesByVehicleType, findTonnagesByCompactVehicleType. |
| **RouteAssemblyQuoteItemRepository** | QuoteItemEntity | findByQuoteIdOrderBySortOrderAsc. |
| **RouteRecommendationFeedbackRepository** | RouteRecommendationFeedback | findByCalibrationId, findLatestWithOutcome(Pageable), countWithOutcome. |

---

## Part 3. Service 패키지 (나머지 — 파일 단위 전체)

이미 `Freight_심층분석_서비스_알고리즘.md`에서 다룬 서비스: AlgorithmGatewayService, MatchService, RouteAssemblyService, QuoteCandidateService, QuoteAcceptanceService, ScoringService, CandidateFilterService, CombinationGeneratorService, RouteSimulationService, RouteScoringCalibrationService, RouteDecisionIntelligenceService, LoadPlanService, GeocodingService 등. 아래는 **그 외** 서비스의 의존성·주요 로직·트랜잭션·예외·외부 연동 요약.

### 3.1 인증·회원

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **AuthService** | DriverRepository, ShipperRepository, AdminRepository, JwtRefreshTokenRepository, JwtTokenProvider, PasswordEncoder | loginDriver/Shipper/Admin: 이메일 조회 → 비밀번호 검증 → issueTokenPair. refreshToken: JWT 검증 → jti로 DB 토큰 조회 → 해시/만료/재사용 검사 → 기존 refresh 폐기 후 새 토큰 발급. logout: revokeActiveTokensByUser. saveRefreshToken에서 SHA-256 해시 저장, 동일 사용자 기존 활성 토큰 폐기 후 저장. | @Transactional. CustomException(ErrorCode.AUTH_UNAUTHORIZED). |
| **DriverSignupService** | DriverRepository, PasswordEncoder | 이메일 중복 시 DUPLICATE_EMAIL. Driver 빌드(비밀번호 encode, licenseVerified=false, status=ACTIVE) 후 저장. | 없음. |
| **ShipperSignupService** | ShipperRepository, PasswordEncoder, OdcloudClient | odcloudVerifyEnabled 시 사업자 검증(OdcloudClient.validateBusiness). 이메일 중복 시 INVALID_INPUT_VALUE. Shipper 빌드(totalOrders=0, prepaidBalance=0, status=ACTIVE) 후 저장. | 없음. |

### 3.2 견적

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **QuoteService** | Quote/QuoteItem/QuoteStop/QuoteChecklistItem/Match/Notification/CounterOffer/Payment/Settlement/DeliveryPhoto Repository, PricingCalculator, SurchargeOptionService, DeepSeekClient, GeocodingService, RouteDistanceService, MatchService | createQuote: shipperId(SecurityContext), 주소/경유지 지오코딩, 거리 계산(RouteDistanceService), 운임 계산(PricingCalculator+SurchargeOption), Quote 저장 후 checklistItems/quoteItems/stops 저장, matchService.ensureOpenMatchForQuote. suggestEta: 경로 거리·소요시간 계산 후 QuoteEtaSuggestionResponse 반환. getDriverQuoteSummary/getDriverQuoteSummaries: 좌표 보정(healMissingCoordinatesIfPossible), 품목/체크리스트/경유지 조회 후 DriverQuoteSummaryResponse. listQuotes/getQuote/updateQuote/deleteQuote: 소유자 검증(getCurrentShipperId), updateQuote 시 경유지/품목/체크리스트 delete 후 재저장. validateQuote: 가격·적재 안전·배차 속도 판정, DeepSeekClient.generateAdvice로 AI 요약. | @Transactional. CustomException(INVALID_REQUEST, ORIGIN/DESTINATION/STOP_GEOCODE_FAILED, ROUTE_DISTANCE_FAILED, QUOTE_NOT_OPEN, AUTH_FORBIDDEN 등). |

### 3.3 결제·정산

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **PaymentService** | PaymentRepository, MatchRepository, QuoteRepository, TossPaymentsClient, SettlementService, PaymentFailureService, NotificationService | prepareForToss: 매칭 소유·상태 검증, PENDING 결제 재사용 또는 orderId(FRT-{UUID}) 생성 후 Payment 저장. confirmWithToss: paymentKey 멱등 확인, orderNoForUpdate 잠금, 금액 검증, test_ 접두사 시 로컬 테스트 승인, 아니면 tossPaymentsClient.confirm 호출 후 payment.complete, createSettlementAfterPayment, notifyPaymentCompleted(화주/기사). markPaymentFailedQuietly는 PaymentFailureService.markFailed 호출. | @Transactional(rollbackFor=Exception). CustomException(INVALID_REQUEST, MATCH_NOT_FOUND 등). DataIntegrityViolationException 시 기존 완료 결제 반환. |
| **PaymentCompletionService** | PaymentRepository | markCompleted(paymentId, paidAt, paymentKey): REQUIRES_NEW 트랜잭션에서 완료 처리. | @Transactional(REQUIRES_NEW). |
| **PaymentFailureService** | PaymentRepository | markFailed(paymentId): REQUIRES_NEW 트랜잭션에서 fail() 호출. | @Transactional(REQUIRES_NEW). |
| **SettlementService** | SettlementRepository, MatchRepository, QuoteRepository, QuoteStopRepository, DeliveryPhotoRepository, SurchargeOptionRepository, DriverRepository, RouteDistanceService, NotificationService | createAfterPaymentConfirm: findByMatchIdForUpdate로 중복 방지, 플랫폼 수수료(SurchargeOption 정책 또는 기본 5%), 빠른/즉시 정산 수수료, routeDistanceKm(Quote+경유지로 RouteDistanceService), 연료/통행료(정책 또는 기본값), driverPayout 계산, 음수/0원 시 reviewMemo 및 notifyPayoutAnomaly. confirmByShipper: 매칭 COMPLETED·하차 사진 존재 검증 후 정산 COMPLETED 처리 및 알림. autoConfirmEligibleSettlements: 배송 사진 업로드 후 24시간 경과한 PENDING 정산 자동 확정. getDriverSettlementSummary: 집계 쿼리로 건수·금액·주간/월간 완료 통계. | @Transactional. CustomException(INVALID_REQUEST, MATCH_NOT_FOUND, AUTH_FORBIDDEN). DataIntegrityViolationException 시 기존 정산 반환. |

### 3.4 트럭·화주 설정

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **TruckService** | TruckRepository, DriverRepository, TruckSpecCatalogRepository | createTruck: approved=false 고정. listTrucks/getTruck: getCurrentDriver, 소유 검증. updateTruck: 수정 시 선택 트럭이면 clearSelectedTruck. deleteTruck: 삭제 후 선택 해제. getActiveTruck: resolveSelectedOrFallbackApprovedTruck(선택 트럭 또는 승인된 첫 트럭). selectActiveTruck: 승인된 트럭만 선택 가능. listPendingTrucksForAdmin/updateApprovalForAdmin: assertAdmin 후 findPendingApprovals, setApprovedStatus. 차종 정규화: TruckSpecCatalogRepository.findCanonicalVehicleTypes(ByCompactCode). | @Transactional. CustomException(INVALID_REQUEST, AUTH_FORBIDDEN, DRIVER_TRUCK_REQUIRED). |
| **ShipperAddressService** | ShipperAddressRepository | listByShipper, create(clearDefault 후 저장, ensureOneDefault), update(소유 검증 후 updateFrom, ensureOneDefault), delete 후 ensureOneDefault. | @Transactional. CustomException(INVALID_REQUEST). |
| **ShipperSettingsService** | QuoteRepository, MatchRepository, PaymentRepository, ShipperRepository | listPaymentMethods: shipperId → quoteIds → matchIds → payments, 결제 수단별 집계(MethodAggregate: usageCount, firstSeen, lastUsed, last4), 가장 최근 사용을 기본 수단으로. | @Transactional(readOnly=true). |

### 3.5 알림·문의·공지·배송 사진

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **NotificationService** | NotificationRepository, AdminRepository, FcmService | createNotification: Notification 저장 후 sendToUserAsyncAfterCommit(CompletableFuture.runAsync), mirrorToAdmins(관리자 복사 알림). notifyAllAdmins: 전체 Admin 대상 알림 저장 및 FCM. getMyNotifications, getUnreadCount, markRead(소유 검증). normalizeType: MATCH_ACCEPTED→DRIVER_ASSIGNED, MATCH_UPDATED 메시지 내용으로 PAYMENT_COMPLETED 등 세분화. | @Transactional. 트랜잭션 커밋 후 FCM 비동기 전송. |
| **FcmService** | FcmTokenRepository, ObjectProvider&lt;FirebaseMessaging&gt; | upsertToken: 기존 토큰 조회 또는 생성 후 activate 저장. deactivateToken: 소유 검증 후 deactivate. sendToUser: userType+userId 활성 토큰 조회 후 sendToToken. sendToToken: FirebaseMessaging.send, UNREGISTERED/INVALID_ARGUMENT 시 토큰 비활성화, UNAVAILABLE 등은 재시도(최대 3회, 지연 증가). | @Transactional. CustomException(INVALID_INPUT_VALUE, AUTH_FORBIDDEN). |
| **InquiryService** | InquiryRepository, ShipperRepository, JdbcTemplate | createByShipper: shipperId, WRITER_TYPE=SHIPPER. createByDriver: inquiries.shipper_id NOT NULL 여부 스키마 조회 후 fallback shipperId 사용 가능. answerByAdmin: answerByAdmin(adminId, answer). getMyInquiries(getDriverInquiries), getAllForAdmin. | @Transactional. CustomException(INVALID_REQUEST). |
| **AnnouncementService** | AnnouncementRepository | create: publish 플래그 시 publish(). update: publish/unpublish 처리. delete, get, listAll, listPublished. | @Transactional. CustomException(INVALID_REQUEST). |
| **DeliveryPhotoService** | DeliveryPhotoRepository, MatchRepository, QuoteRepository, PaymentRepository, NotificationService | uploadByDriver: MIME 타입 검증(JPEG/PNG/WebP/HEIC 등), 매칭 소유·상태 검증, PICKUP 시 결제 완료 확인 후 startTransit, 파일 저장(storageKey: match/{matchId}/{type}/{uuid}.ext), Quote 상태 동기화(markInTransit/markDelivered), 알림. listForDriver/listForShipper, download: 소유 검증 후 파일 스트림. | @Transactional. CustomException(INVALID_REQUEST, MATCH_NOT_FOUND, AUTH_FORBIDDEN, MATCH_PAYMENT_REQUIRED). |

### 3.6 역제안·체크리스트

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **CounterOfferService** | CounterOfferRepository, QuoteRepository, MatchRepository, NotificationService | createOffer: 견적 OPEN, 동일 quoteId+driverId PENDING 없음, CounterOffer 저장 후 화주 알림. getOffersForQuote(getMyOffers): 소유 검증 후 목록. acceptOffer: Quote OPEN, resolveAcceptedReadyMatch(기존 매칭 수락 또는 acceptIfAvailable), quoteRepository.updateStatusIfCurrent(OPEN→MATCHED), counterOfferRepository.updateStatusIfCurrent(PENDING→ACCEPTED), 기사 알림. rejectOffer: updateStatusIfCurrent(PENDING→REJECTED), 기사 알림. | @Transactional. CustomException(INVALID_REQUEST, QUOTE_NOT_OPEN, MATCH_ALREADY_ACCEPTED, AUTH_FORBIDDEN). ObjectOptimisticLockingFailureException → MATCH_ALREADY_ACCEPTED. |
| **ChecklistItemService** | ChecklistItemRepository | listEnabledItems: category=REQUEST, enabled=true, sortOrder 순. toResponse로 ChecklistItemResponse 변환. | 없음. |

### 3.7 관리자

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **AdminOpsService** | QuoteRepository, MatchRepository, DriverRepository, ShipperRepository, TruckRepository | getDashboard: countByCreatedAtAfter, countByStatus, sumFinalPrice, sumUnsettledFinalPrice, countPendingApprovals 등 DB 집계, recentMatches 5건, KPI 맵 반환. getUsers: role/status/q 필터, DRIVER/SHIPPER 목록 스캔(USER_SCAN_LIMIT 2000), quoteCount/matchCount 집계 후 페이지 슬라이스. getUserDetail/updateUserStatus: UserRef(S-/D- prefix) 파싱 후 Shipper/Driver 상세·견적·매칭 목록. | @Transactional(readOnly=true) 또는 @Transactional. CustomException(INVALID_REQUEST). |
| **AdminTransportService** | QuoteRepository, MatchRepository, PaymentRepository, SettlementRepository, ShipperRepository, PricingRateCatalogRepository | listQuotes/listMatches/listPayments/listSettlements: PageRequest 500건, toQuoteRow/toMatchRow 등 맵 변환. getQuote/getMatch, listPricingRates, updatePricingRate(AdminPricingVehicleUpdateRequest). | @Transactional(readOnly=true) 또는 @Transactional. CustomException(INVALID_REQUEST). |
| **AdminSanctionService** | SanctionEventRepository, DriverRepository, ShipperRepository | listSanctions: findAllByOrderByCreatedAtDesc. createSanction: targetId(S-/D- 파싱), type(WARNING/FINE/SUSPEND/DRIVE_BLOCK), applyStatusBySanctionType(Shipper/Driver status 갱신), SanctionEvent 저장. releaseSanction: event.release(), applyStatus(target, ACTIVE). | @Transactional. CustomException(INVALID_REQUEST). |
| **AdminIntegrationService** | Quote/Match/Settlement/Payment/Driver/Shipper/Truck/QuoteStop/GpsLog/Notification/PricingRateCatalog/SurchargeOption/SanctionEvent Repository, TruckSpecCatalogRepository | 배송 이력·실시간 배송·배차 목록·정산 승인·기사/차량 승인 등 통합 API. listDeliveryHistoryTyped, listLiveDeliveriesTyped, getLiveDeliveryDetailTyped(LiveDeliveryDetailResponse), listDispatchRows(DB/메모리 필터 분기), listSettlementApprovals, listDriverApprovals, listTruckApprovals, listActivityLogs 등. DTO는 admin 패키지 Response 타입 사용. (파일 길이로 인해 상세 메서드 시그니처는 생략) | @Transactional(readOnly=true) 다수. CustomException(INVALID_REQUEST). |

### 3.8 부트스트랩·백필·유틸

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **SchemaBootstrapService** | JdbcTemplate | ApplicationRunner. ensureTruckIdAutoIncrement: information_schema로 trucks.truck_id AUTO_INCREMENT 여부 확인, 없으면 quotes FK 해제 후 trucks 수정 후 FK 재설정. | 없음. 예외 시 로그만. |
| **ChecklistCatalogBootstrapService** | ChecklistItemRepository | CommandLineRunner. catalog.bootstrap.checklist-enabled 시 REQUEST 카테고리 기본 행(파손주의, 세워서상차, 방수/습기주의, 충격주의) ensureEnabledRow. | @Transactional. |
| **ChecklistItemBootstrapService** | ChecklistItemRepository | CommandLineRunner. catalog.bootstrap.checklist-items.enabled 시 동일 시드(파손주의 등) upsert. | @Transactional. |
| **ReferenceCatalogBootstrapService** | TruckSpecCatalogRepository, PricingRateCatalogRepository | CommandLineRunner. catalog.bootstrap.enabled 시 upsertPricingRates(pricing_rate_table.json), upsertTruckSpecs(truck_specifications.json 또는 fallback 기본값). JSON 경로: catalog.bootstrap.pricing-json, truck-spec-json. | @Transactional. 예외 시 로그 후 계속 기동. |
| **ReferenceCatalogQueryService** | TruckSpecCatalogRepository, PricingRateCatalogRepository | getTruckSpecs(vehicleType optional), getPricingRates(vehicleType optional), getPricingRate(distanceKm, vehicleType) — DistanceRangeResolver.resolveKey 사용. | @Transactional(readOnly=true). CustomException(INVALID_REQUEST). |
| **NotificationReceiverTypeBackfillService** | NotificationRepository, Driver/Shipper/Admin/Match/QuoteRepository | ApplicationReadyEvent. receiverType이 null인 알림 배치 조회 후 receiverId로 Driver/Shipper/Admin 구분, matchId→quoteId로 화주/기사 추론하여 assignReceiverType. | 없음. |
| **ChecklistHandlingMapper** | (없음) | Component. mapToCargoHandling(ChecklistItem): 이름/아이콘 등 문자열에서 FRAGILE, UPRIGHT, KEEP_DRY 등 CargoHandling 매핑. mapToHandlingTags: CargoHandling → 태그 문자열 집합. | 없음. |

### 3.9 gpsload (추가)

| Service | 의존성 | 주요 로직 | 트랜잭션·예외 |
|---------|--------|-----------|----------------|
| **TrackingService** | MatchRepository, GpsLogRepository | upsertDriverLocation: 매칭 소유·IN_TRANSIT·locationSharingEnabled 검증, 최근 로그와 간격(minLogIntervalSeconds)·이동거리(minMoveMeters) 필터링 후 GpsLog 저장. getShipperTracking: 최근 로그로 DriverLocation·recentPath 구성, missingSignalWarning(missingSignalSeconds). updateTrackingSharing: locationSharing ON/OFF. getGpsHistoryForDriver/ForShipper: 소유 검증 후 getHistory. | @Transactional. CustomException(AUTH_FORBIDDEN, INVALID_REQUEST). |
| **CachedRouteService** | KakaoRouteService, RedisTemplate | getDistance(Place from, to): 메모리 LRU → Redis → 단일 키 동시 요청 시 single-flight → Kakao API 호출 후 캐시. 일일/분당 호출 제한, 연속 실패 시 backoff. getTotalDistance(waypoints): 구간별 getDistance 합산. calculateFallback: Haversine * 1.4. RouteDistance(distanceM, durationS, isEstimate). | 없음. |
| **QuoteMapper** | (없음) | Component. toAssemblyQuote(Quote, stops, items): JPA Quote → routeassembly.model.Quote(Place origin/destination, waypoints, volumeCbm, weightKg, 취급 플래그 등). toAssemblyQuoteSimple(Quote). aggregateItems: QuoteItem 집계(부피·무게·치수·fragile/upright 등). | 없음. |

---

## Part 4. 연관 요약

- **Controller → DTO**: 각 Controller가 위 DTO의 Request/Response 사용. admin 통합 API는 AdminIntegrationService가 내부적으로 admin 패키지 Response DTO로 타입 안전하게 반환.
- **Service → Repository**: 위 표에 명시된 대로 각 서비스가 해당 Repository 메서드 호출. 견적/매칭/결제/정산 흐름에서 updateStatusIfCurrent, acceptIfAvailable, findByMatchIdForUpdate 등으로 동시성 제어.
- **외부 연동**: TossPaymentsClient(결제 확정), Firebase FCM(알림), OdcloudClient(화주 사업자 검증), DeepSeekClient(견적 검증 AI), GeocodingService(주소→좌표), RouteDistanceService/KakaoRouteService(거리·소요시간).
- **선행 심층 문서**: 경로 추천·적재·노선 선택·캘리브레이션·DeepSeek 등은 `Freight_심층분석_서비스_알고리즘.md` 참고.

이 문서는 DTO·Repository·나머지 Service를 **파일 단위 전체 읽기** 기준으로 정리한 심층 분석이며, Freight 폴더는 수정하지 않았습니다.
