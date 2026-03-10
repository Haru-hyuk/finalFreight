# Freight 프로젝트 — 서비스·알고리즘 심층 분석 보고서

> **작성 조건**: `C:\ssh\finalFreight\Freight` 폴더는 **일체 수정하지 않고** 읽기만 수행.  
> **대상**: 백엔드 핵심 서비스·알고리즘 **전체 코드** 기준 분석.  
> **저장 위치**: Freight 폴더 **밖** (`C:\ssh\finalFreight\`).

---

## 1. 분석 범위

- **gpsload.routeassembly**: 조합 생성, 경로 시뮬레이션, 스코어링, 캘리브레이션, 수락, 후보 필터/조회
- **gpsload.loadplan**: 3D 빈 패킹 (MaxRects3D, Extreme Points, LoadPlanService)
- **pricing**: 운임 계산, 거리 구간, 할증
- **routing**: 실거리/캐시 (RouteDistanceService)
- **service**: AlgorithmGatewayService, MatchService
- **ai**: DeepSeekClient (경로 결정 보조)

---

## 2. 경로 조합 생성 — CombinationGeneratorService

### 2.1 역할
후보 견적(Quote) 목록에서 **단건** 및 **합짐(다건)** 조합을 생성한다.  
단건은 항상 유지하고, 다건은 Beam Search 또는 완전탐색(pairs/triples)으로 생성하며, Beam 결과가 부족하면 Greedy fallback을 사용한다.

### 2.2 상수·파라미터
- `BEAM_THRESHOLD = 15`: 후보 수 ≥ 15이면 Beam Search 사용.
- Beam: `BEAM_WIDTH_BASE=28`, `MIN=20`, `MAX=50`; `BEAM_POOL_LIMIT_BASE=70`, `MAX=100`; `BEAM_BRANCH_FACTOR_BASE=14`, `MIN=10`, `MAX=20`.
- Greedy fallback: `GREEDY_SEED_LIMIT=10`, `GREEDY_POOL_LIMIT=40`.

### 2.3 로직 요약
1. **단건**: 모든 후보에 대해 `canLoad(driverState, List.of(quote))` 만족 시 단건 조합 추가.
2. **다건 허용**: `combinePreference`가 `ALLOW` 또는 `HOME_ROUTE`일 때만 진행; `isCombineAllowed`인 견적만 필터.
3. **후보 ≥ 15**: `generateBeamCombinations` 호출.  
   - `rankCandidatesForBeam`으로 정렬 후 pool limit 적용.  
   - Beam 상태: `BeamState(selected, nextStartIndex, usedCbm, usedWeight, score)`.  
   - 각 깊이에서 `canLoad`, `canMeetSchedulesInAnyOrder` 검사 후 `estimateBeamScore`로 점수 계산.  
   - 상위 `beamWidth`개만 유지.  
   - 2건 이상 조합은 `addIfNew`로 중복 제거하며 결과에 추가.
4. **Beam 결과 < 3**: `generateGreedyCombinations`로 보완 후 `mergeWithoutDuplicate`.
5. **후보 < 15**: `maxCombineCount`에 따라 `generatePairs`, `generateTriples` 호출 (완전탐색).  
   - `canLoad` 및 `canMeetSchedulesInAnyOrder(current, pair/triple)` 검사.

### 2.4 Beam 점수 (estimateBeamScore)
- 수익 `totalRevenue * 0.005`
- 용적/중량 활용률 `(cbmUtil + weightUtil) * 0.35`
- 다건 보너스: 2건 10점, 3건 이상 `10 + (size-2)*8` (최대 40)
- 우회율 패널티 `avgDetour * 60`
- 픽업 분산 패널티 `averagePairwisePickupDistance * 4`

### 2.5 일정 검사 (canMeetSchedulesInAnyOrder)
- 일정 있는 견적이 하나라도 있으면 `canMeetSchedulesByPermutation`으로 순열 탐색.
- `CandidateFilterService.canMeetAllSchedules(current, quotes)`로 해당 순서가 모든 일정을 만족하는지 검사.

### 2.6 의존성
- `CandidateFilterService`: `calculateDetourFactor`, `haversineDistance`, `canMeetAllSchedules`.

---

## 3. 경로 조합 평가·캐시 — RouteAssemblyService

### 3.1 역할
필터링된 후보 → 조합 생성 → **빠른 평가(Haversine)** → 상위 N개에 대해 **실거리·3D 적재 검증** → 스코어·캘리브레이션 적용 후 추천 경로 반환.

### 3.2 캐시
- `LinkedHashMap`(access-order, size 2000) + TTL 5분.
- 키: `"lat,lng|quoteId1,quoteId2,..."` (위치·quote ID 정렬).
- `evaluateCombinationFast`에서 캐시 hit 시 즉시 반환; miss 시 `routeSimulationService.simulateFast` + `buildRecommendedRoute` 후 저장.

### 3.3 Fail-open (LoadPlan)
- `loadPlanFailOpenEnabled`(기본 true), `loadPlanFailOpenMaxConsecutive`(기본 3).
- `checkOverflowWithUnplacedIds`에서 예외 발생 시 `consecutiveLoadPlanFailureCount` 증가.
- `shouldFailOpenOnLoadPlanException`: 일정 횟수 이하이고 `isTransientLoadPlanException`이면 overflow=false, unplaced=0으로 반환해 경로 추천이 끊기지 않게 함.
- Transient로 간주: NPE, IllegalState, ConcurrentModification, 이름에 timeout/connection/redis/ioexception 포함된 예외.

### 3.4 양방향 최적화 (optimizeWithLoadPlan)
1. 현재 순서로 3D 적재 검증.
2. 오버플로우 시 다건일 때만 `generateDeliveryOrderVariants`로 순서 변형(원본, 거리순, 부피순) 최대 3가지 시도.
3. 적재 가능한 순서를 찾으면 해당 경로 반환.
4. 못 찾으면 **부분 적재**: `unplacedQuoteIds`만 제외한 견적 목록으로 재평가; 적재 가능하면 그 경로 반환.
5. 그래도 실패 시 overflow 유지.

### 3.5 트럭 치수 필터 (applyTruckDimensionFilter)
- `driverState.truckId`가 있고 후보가 있으면 `TruckDimensionRepository`로 치수 조회.
- 견적의 length/width/height/weight가 트럭 한도를 초과하면 제외.

### 3.6 SIMPLE 모드
- 후보 필터만 적용 후 Haversine 거리로 정렬.
- 단건씩 `simulateFast` → `buildRecommendedRoute` → `checkOverflow`; 오버플로우면 해당 견적 제외.
- 비교 함수 `compareRecommendedRoutes`: scheduleViolations 우선, 그 다음 finalScore, estimatedProfit, emptyRunDistanceM, estimatedTotalDistanceM.

### 3.7 의존성
- CandidateFilterService, CombinationGeneratorService, RouteSimulationService, ScoringService, LoadPlanService, TruckDimensionRepository, QuoteItemRepository, RouteScoringCalibrationService.

---

## 4. 경로 시뮬레이션 — RouteSimulationService

### 4.1 역할
견적 목록에 대해 **방문 순서 최적화**(또는 고정 순서) 후, 구간별 거리/시간을 계산하고 일정 위반 수를 반환한다.

### 4.2 시뮬레이션 종류
- **simulate**: `optimizeVisitOrderWithHaversine` → `expandDeliveryWaypoints` → `CachedRouteService.getDistance`로 실거리/실시간 누적 → `enrichVisitOrderReal`, `checkScheduleViolations`.
- **simulateFast**: 동일 방문 순서 최적화·waypoint 확장이지만, 구간 거리는 Haversine * `ROAD_COEFFICIENT`(1.3); 시간은 `calculateDurationWithTimeModel`(시간대별 속도 모델).
- **simulateWithFixedOrder**: 순서 최적화 없이 `createFixedLIFOVisitOrder`(픽업 1→2→…→n, 배송 n→…→1)로 고정 후 Fast와 동일하게 거리/시간/일정 위반 계산.

### 4.3 방문 순서 최적화 (optimizeVisitOrderWithHaversine)
1. `createRawVisitOrderWithNN`: 현재 위치 기준 (toPickup + pickupToDelivery) 거리로 정렬 후 픽업 순서 → 배송 역순.
2. `twoOptImprove`: 2-opt로 구간 반전 시도 (상위 100회). 픽업-배송 순서 제약 유지(`canReverseSegment`).
3. `trySlackSwap`: 배송 노드만 스왑, 거리 증가 허용 비율 `DELIVERY_SLACK_SWAP_RATIO`(0.02) 이내로 개선.
4. `reorderByClusterWithinSlack`: 500m 이내 방문을 클러스터로 묶고, 클러스터 내 배송 순서를 부피 큰 순으로 재배치; 기준 거리 + 200m 및 0.5% 이내만 채택.
5. 위 후보들에 대해 `evaluateVisitOrder`(거리, routeDeviation, scheduleViolations)로 비교해 최선 선택.
6. `alnsImprove`: 3건 이상일 때 ALNS (destroy-and-repair + 2-opt), 시뮬레이션 앤닐링 수락.
7. `shouldRunMatheuristic`: 일정 복잡·합짐 4건 이상·HOME_ROUTE 3건 이상일 때 `optimizeByMatheuristicExact` 실행 — bitmask로 픽업/배송 순서 완전 탐색, `MATHEURISTIC_MAX_STATES`(200_000) 제한.
8. `shouldEnforceBundledLifo`이면 `enforceBundledLifoOrder`: 픽업 전부 → 배송 역순으로 정규화.

### 4.4 시간대별 속도 (getExpectedSpeedKmh)
- 야간(23~5시): 50 km/h.
- 출퇴근(7~9, 17~20): 주말이면 40, 아니면 20 km/h.
- 12~13시: 35 km/h.
- 그 외: 40 km/h, 주말이면 +5.
- 최소 15 km/h 보장.

### 4.5 기타
- **clusterByDestination**: 목적지 기준 반경(km)으로 견적 클러스터링.
- **orderClustersByTSP**: 클러스터 중심에 대해 TSP 그리디(가장 가까운 다음 클러스터).
- **expandDeliveryWaypoints**: Quote의 waypoints를 DELIVERY 앞에 WAYPOINT로 삽입.

### 4.6 의존성
- KakaoRouteService, CandidateFilterService, CachedRouteService.

---

## 5. 스코어링 — ScoringService

### 5.1 역할
시뮬레이션 결과와 견적/기사 상태를 받아 **최종 점수**, **예상 이익**, **이익/km**, **ScoreBreakdown**을 계산한다.  
`RouteDecisionIntelligenceService`의 신호(acceptProbability, onTimeProbability 등)로 기대 효용을 조정한다.

### 5.2 consolidationScore
- 용적/중량 활용률 평균, cbm-weight 불균형 패널티 0.25.
- 다건 보너스: 2건 10점, 3건 이상 `10+(cargoCount-2)*8` (최대 50).
- `calculateClusterBonus`: 픽업/배송 쌍별 평균 거리로 보너스 (최대 15).

### 5.3 profitScore
- `expectedProfit = rawProfit * expectedUtilityFactor` (utility factor는 DecisionSignals에서 최소 0.35).
- profitScore: expectedProfit/100000*50 (최대 50) + expectedProfitPerKm/1000*50 (최대 50).

### 5.4 routeScore
- emptyRun 비율에 대한 점수 (50 - emptyRunRatio*100), route deviation km당 -10점 (각각 최소 0).

### 5.5 패널티
- `SCHEDULE_VIOLATION_HARD_PENALTY = 30` per violation.
- riskPenalty: `(1 - expectedUtilityFactor) * 20` (최소 0).
- `finalScore = max(0, breakdown.totalScore() - penalties.totalPenalty)`.

### 5.6 WeightProfile
- `RouteScoringCalibrationService.resolveWeights(params)`로 consolidation/profit/route 가중치 조회 (캘리브레이션 사용 시 피드백 기반 동적 가중치).

### 5.7 의존성
- CombinationGeneratorService, RouteDecisionIntelligenceService, RouteScoringCalibrationService.

---

## 6. 후보 필터 — CandidateFilterService

### 6.1 필터 체인 (passesAllFilters)
1. **상태**: `status` "OPEN".
2. **좌표**: `hasValidCoordinates()`.
3. **반경**: `haversineDistance(startLocation, quote.origin()) <= params.radiusKm()`.
4. **방향**: `endLocation`이 있으면 bearing 차이 ≤ `directionAngleDegrees`.
5. **일정**: `passesScheduleFilter` — 픽업 도착·상차 처리·배송 구간 소요 시간으로 예상 배송 완료 시각이 deliveryDeadline 이전인지.
6. **용량**: `driverState.canLoad(cbm, weight)`.
7. **합짐 선호**: DISALLOW는 단건만 허용(여기서는 통과). ALLOW/HOME_ROUTE일 때 `calculateDetourFactor` ≤ 제한(HOME_ROUTE 1.45, 일반 2.0, 일정 있으면 1.60).

### 6.2 일정 검사
- `resolveStartLocation`: 남은 배송지가 있으면 마지막 배송지, 없으면 현재 위치.
- `resolveAvailableTime`: 현재 또는 availableAt; 남은 배송지가 있으면 구간별 이동+waypoint 처리 시간을 더해 가용 시각 계산.
- `calculateTravelMinutes`: Haversine * distanceFactor / 속도(시간대별); `calculateDeliveryLegMinutes`는 waypoints 포함.

### 6.3 속도 (resolveExpectedSpeedKmh)
- 출퇴근(6:30~10:00, 16:30~20:00): rushHourSpeedKmh(기본 28).
- 심야(22:30~5:30): nightSpeedKmh(48).
- 그 외: defaultSpeedKmh(40).

### 6.4 Detour
- `calculateDetourFactor`: (직통 A→화물목적지→B) 대비 (A→픽업→배송→B) 비율.
- `getEfficiencyRating`: <1.2 GREEN, <1.5 YELLOW, 그 외 GRAY.

---

## 7. 후보 견적 조회 — QuoteCandidateService

### 7.1 역할
기사 상태(DriverState)와 limit에 맞는 **OPEN 견적** 목록을 DB에서 가져와 waypoint·quote_items·체크리스트 취급속성을 붙이고, 트럭 용량으로 마지막 필터링한다.

### 7.2 쿼리 전략 (queryWithVehicleRules)
- 트럭 스펙(vehicleType, bodyType, tonnage)이 있으면:
  - 강한 조건: vehicle_type + body_type + tonnage.
  - 중간: vehicle_type + tonnage.
  - 약한: vehicle_type만.
  - fallback: OPEN만.
- 컬럼 부재 등으로 예외 나면 다음 약한 계획 시도. 모두 실패 시 `queryMinimalOpenCandidates`.

### 7.3 보강
- **applyQuoteWaypoints**: QuoteStop으로 waypoints 채움.
- **applyQuoteItemsAggregation**: QuoteItem으로 부피/중량/치수/취급속성 집계; 체크리스트(QuoteChecklistItem → CargoHandling) 병합. item이 없어도 체크리스트 기반 FRAGILE 등 반영.
- **applyTruckCapacityFilter**: 트럭 치수/중량 초과 견적 제거.

### 7.4 toAggregatedQuote
- quantity 반영 부피/중량, max length/width/height, anyFragile/noStack/bottomOnly, allRotatable/allStackable, minMaxStackWeight, handlingSet(파싱·체크리스트 포함).

---

## 8. 3D 빈 패킹 — LoadPlanService + MaxRects3D + ExtremePointsGenerator

### 8.1 LoadPlanService.plan
1. **정렬 (LIFO)**  
   - stopOrder 역순(마지막 하차 먼저 = 안쪽)  
   - bottomOnly / noStack 우선  
   - easyBreak > fragile 우선  
   - 무게 내림차순  
   - 밑면적(l*w) 내림차순  
   - 높이 오름차순  
2. **회전**: `generateRotations` — 차량 loadingCharacteristic(STANDARD, SIDE_LOADING, TOP_LOADING, HEIGHT_LIMITED)에 따라 2~6방향.
3. **후보 위치**: `ExtremePointsGenerator.generateCandidatePositions`(EP + Legacy 하이브리드, 동적 maxCandidates).
4. **배치 가능 검사**: `canPlace` — 트럭 범위, bottomOnly 시 y=0, 기존 박스와 겹침 없음, `checkGravitySupport`, `checkStackability`.
5. **LIFO 탈출**: `isBlockedFromDoor` — 문(rear/left/right/top/side) 방향으로 이미 배치된 박스에 막히면 해당 위치 스킵(violations++).
6. **Best-Fit 점수**: `calculateBestFitScore` — 문 위치별 LIFO 축·높이 패널티·벽면 밀착 보너스(EASY_BREAK 0.3배, FRAGILE 2배)·다른 박스와 접촉·MaxRects 공간 낭비 감소. 낮을수록 좋음.
7. 배치 성공 시 PlacedBox 추가, `maxRects.placeBox` 호출.

### 8.2 중력·적재 제약 (LoadPlanService)
- **checkGravitySupport**: y>0일 때 바로 아래 박스들과의 겹침 면적 비율이 무게 구간별 요구 비율(30kg 미만 0.65, 100kg 미만 0.75, 그 이상 0.85) 이상인지; 높이에 따라 10%씩 더 엄격. 50kg 이상은 지지 중심이 화물 중심 30% 이내. 100kg 이상 150cm 이상이면 지지 박스 2개 이상·지지율 80% 이상.
- **checkStackability**: noStack 위 적재 금지, EASY_BREAK 위 적재 금지, FRAGILE은 maxStackWeight 있을 때만 그 무게까지, 일반은 maxStackWeight 또는 min(200, weight*2)까지.

### 8.3 MaxRects3D
- 빈 공간을 FreeBox 리스트로 관리.
- `placeBox`: 겹치는 FreeBox를 6방향(x±, y±, z±)으로 분할; `removeDominatedBoxes`로 완전 포함된 작은 박스 제거; 부피 < MIN_VOLUME(1000 cm³) 조각은 버림.

### 8.4 ExtremePointsGenerator
- **EP**: 배치된 박스 모서리·대각선·벽면 접합·박스 간 gap에서 극점 생성; 트럭 내부이면서 기존 박스 내부가 아닌 점만 유지.
- **Legacy**: Bottom-Left-Fill 스타일 후보(박스 오른쪽/위/앞, 코너, 벽면 정렬 등).
- **동적 maxCandidates**: 트럭 부피(m³)와 배치 수에 따라 200~800; LIFO 우선(z,y,x) 정렬 후 상위 maxCandidates만 사용.

---

## 9. 추천 수락 — QuoteAcceptanceService

### 9.1 accept
- 인증된 기사 ID와 요청 quoteIds 검증.
- `ensureReadyMatchesForQuotes`: quote당 READY이고 미수락인 Match가 있으면 그 matchId 사용, 없으면 Match 생성(READY). 이미 수락됐거나 driver 있으면 MATCH_ALREADY_ACCEPTED.
- `hasExpiredSchedule`: deliveryDeadline/deliverySchedule이 이미 지난 견적이 있으면 실패.
- `matchService.acceptMatches(authenticatedDriverId, BatchAcceptMatchRequest)` 호출 후 결과를 RouteAcceptResponse로 변환.

---

## 10. 스코어 캘리브레이션 — RouteScoringCalibrationService

### 10.1 역할
추천 결과에 calibrationId를 붙이고, 수락/완료/취소/실현 이익 피드백으로 **가중치(consolidation, profit, route)** 를 재계산한다.

### 10.2 attachCalibrationIds
- 각 RecommendedRoute에 calibrationId(UUID) 부여, RouteRecommendationFeedback 엔티티 저장 후 route.withCalibrationId 반환.

### 10.3 recompute (가중치)
- `findLatestWithOutcome`으로 최근 N건(lookbackSamples, 기본 1000) 수집.
- 샘플 수 < minSamples(50)면 기본 가중치 유지.
- consolidationScore, profitScore, routeScore를 0~1로 정규화, outcomeTarget(수락 0.45, onTime 0.35, profit sigmoid 0.2, 취소 -0.25)와 상관계수 계산.
- 상관계수+eps로 목표 비율 계산 후, 이전 가중치와 smoothingFactor(0.35)로 혼합, maxStep(0.2)으로 스텝 제한.
- 합이 0 이하가 되면 기본값으로 fallback.

---

## 11. 경로 결정 인텔리전스 — RouteDecisionIntelligenceService

### 11.1 역할
휴리스틱과 DeepSeek API를 조합해 **acceptProbability**, **onTimeProbability**, **confidence**, **reason**, **topFactors**를 제공한다.  
ScoringService에서 expectedUtilityFactor = acceptProbability * onTimeProbability로 사용한다.

### 11.2 heuristicSignals
- accept: 0.92에서 다건·emptyRun 비율·편차·HOME_ROUTE 보정.
- onTime: 0.95에서 scheduleViolations·emptyRun·urgencyPenalty 차감.
- confidence 0.55, source "HEURISTIC".

### 11.3 DeepSeek
- `deepSeekClient.generateText(systemPrompt, userPrompt, 0.1, 280)` 호출.
- JSON 파싱: acceptProbability, onTimeProbability, confidence, reason, topFactors.
- 실패 시 휴리스틱만 반환. 성공 시 blend = confidence * 0.5로 휴리스틱과 믹스.

### 11.4 DeepSeekClient
- `deepseek.enabled`, `deepseek.api.key` 설정 시에만 호출.  
- `generateAdvice`: 화주용 짧은 조언(한국어, 1~2문장).  
- `generateText`: system/user 메시지로 Chat Completions API 호출.

---

## 12. 운임 계산 — PricingCalculator + DistanceRangeResolver

### 12.1 PricingCalculator.estimate
- `normalizeDistanceKm`: 500 초과 시 m로 간주하고 /1000.
- `DistanceRangeResolver.resolveKey(distanceKm)` → KM_1_2, KM_51_55, KM_101_110 등 (50km 이하는 2km 구간, 51~100 5km, 101~500 10km).
- rateTable에서 기본 요금 조회.
- `calculateSurcharges`: 할증 옵션(고정 가산·배율)·상하차 기사비(DRIVER면 1만원씩) 적용 → totalMin, totalMax.
- PERT: `(totalMin + 4*mid + totalMax)/6` → weightedWon.
- 플랫폼 수수료 10% 가산.
- 합짐이면 30% 할인.

### 12.2 DistanceRangeResolver
- 1~50: 2km 구간 (1_2, 3_4, …).
- 51~100: 5km 구간 (51_55, 56_60, …).
- 101~500: 10km 구간 (101_110, …).
- 500 초과는 null.

---

## 13. 실거리·캐시 — RouteDistanceService

### 13.1 calculateRouteMetrics
- points 2개 미만이면 INVALID_REQUEST.
- 캐시 키: 좌표 시퀀스의 SHA-256.
- Redis에 거리(km)·소요시간(초) 캐시; 없으면 DB route_distance_cache 조회(만료 여부 확인).
- 캐시 없으면 Kakao Directions API (`/v1/directions`, origin/destination/waypoints) 호출, 2회 재시도.
- 결과를 DB·Redis에 저장(ttl-hours 설정).

### 13.2 CachedRouteService (gpsload)
- RouteSimulationService는 CachedRouteService를 통해 구간별 거리/시간을 조회한다. (Kakao 기반 캐시 레이어.)

---

## 14. 알고리즘 게이트웨이 — AlgorithmGatewayService

### 14.1 recommendRoutes
- 기사·트럭 해결, OPEN 견적 수집(선택 quoteIds 또는 bbox 스캔).
- 좌표 미비 시 GeocodingService로 보정(요청당 최대 5건).
- 차종/톤수/본체 호환, 치수/중량/반경 필터 후 candidate Map 리스트 구성.
- DriverState(현재/종료 위치, remainingCbm/Weight, combinePreference, truckId, inTransitCargos, remainingDeliveries, availableAt) 구성.
- RouteAssemblyRequest로 RouteAssemblyService.recommend 호출.
- 결과 없고 selectedQuoteIds 있으면 evaluateSelectedQuotes 시도.
- SMART 모드에서 결과 없으면 SIMPLE, SIMPLE에서 없으면 SMART 재시도.
- `applyMaxVisitCountLimit`: maxVisitCount 초과 방문 경로 제거 후 재랭킹.

### 14.2 previewRouteSelection
- quoteIds로 recommendRoutes 호출 후 선택 랭크의 RecommendedRoute 선택.
- 선택된 quoteIds로 previewLoadPlan 호출.
- success, accepted=false, acceptanceRequired=true, selectedRoute, routeSummary, loadPlan, nextAction 설명 반환.

### 14.3 previewLoadPlan
- 견적·QuoteItem·체크리스트로 CargoItem 리스트 생성(없으면 추정 부피/중량으로 조각).
- LoadPlanService.plan 호출 후 placements, unplaced, stats, truck 메타 반환.

### 14.4 buildTransitState
- IN_TRANSIT 매칭의 quoteIds로 남은 배송지(QuoteStop 또는 destination)와 예상 가용 시각(haversine*1.3/40kmh + 10분) 계산.

---

## 15. 매칭 — MatchService

### 15.1 createMatch
- 화주 소유 OPEN 견적만 허용.
- 동일 quoteId에 비취소 매칭이 있으면: READY이고 미수락이면 **멱등**으로 기존 Match 반환; 그 외는 MATCH_ALREADY_EXISTS.

### 15.2 acceptMatch / acceptMatches
- READY만 수락 가능. `matchRepository.acceptIfAvailable(matchId, driverId, acceptedAt)`로 원자적 갱신; 0이면 MATCH_ALREADY_ACCEPTED.
- 단건: assignGroup(null, "SINGLE", 1). 다건: groupKey(UUID), groupType(BUNDLED 등), groupOrder 부여.
- 견적 markMatched, 화주에게 MATCH_ACCEPTED 알림.

### 15.3 startTransit / batchStartTransit
- accepted=true, driverId 일치, READY 상태, **결제 완료** 여부 확인 후 IN_TRANSIT 전이. 견적 markInTransit.

### 15.4 completeTransit
- IN_TRANSIT만 COMPLETED로 전이. 견적 markDelivered.

### 15.5 cancelMatch
- 화주/수락 기사만 취소 가능. **결제 완료 후 취소 불가**. IN_TRANSIT/COMPLETED 취소 불가. match.cancel(), quote.reopen(), 상대에게 알림.

### 15.6 releaseTimedOutAwaitingPaymentMatches
- READY이고 accepted=true인데 acceptedAt이 timeout 분 이전인 매칭 중 결제 완료 없는 것: pending 결제 fail, match.releaseForRematch(), quote.reopen(), 알림.

---

## 16. 정리 및 이슈 요약

### 16.1 강점
- **조합 생성**: Beam + 완전탐색 + Greedy fallback, 일정 순열 검사로 합리적 다건 후보 생성.
- **경로 최적화**: 2-opt, ALNS, 제한적 완전 탐색, LIFO 정규화, 시간대별 속도로 현실적인 소요 시간.
- **3D 적재**: MaxRects + Extreme Points + BFD, 문 위치·차종별 회전·중력/적재 제약·LIFO 탈출 검사까지 반영.
- **스코어링**: 캘리브레이션으로 수락/완료/이익 피드백 반영, 휴리스틱+DeepSeek 하이브리드.
- **운임**: 구간별 요율, PERT 할증, 플랫폼 수수료·합짐 할인 명확.
- **매칭**: 멱등 생성, 원자적 수락, 그룹 오더·일괄 운송 시작, 결제/취소 규칙 명시.

### 16.2 주의·개선 포인트
- **캐시**: 조합 캐시는 인메모리·TTL 5분·2000건; 스케일 아웃 시 비공유. Redis/공유 캐시 검토 가능.
- **Fail-open**: LoadPlan 연속 실패 시 적재 검증 생략 가능; 로그·모니터링으로 추적 필요.
- **동시 수락**: acceptIfAvailable로 1차 방지하지만 고부하 시 낙관적 락만으로는 부족할 수 있음.
- **quoteIdentifier vs quoteId**: API별로 public_id/숫자 혼용 시 문서화·통일 필요.
- **DeepSeek**: enabled=false 또는 키 없으면 휴리스틱만 사용; 비용·지연 고려한 호출 정책 유지.

이 문서는 **Freight 폴더를 수정하지 않고** 읽기만으로 작성되었습니다.
