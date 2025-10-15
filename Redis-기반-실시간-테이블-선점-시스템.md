# Redis 기반 실시간 테이블 선점 시스템

## 📋 목차
1. [개요](#개요)
2. [도입 배경](#도입-배경)
3. [Redis 적용 범위](#redis-적용-범위)
4. [아키텍처](#아키텍처)
5. [구현 상세](#구현-상세)
6. [설치 및 설정](#설치-및-설정)
7. [사용 방법](#사용-방법)
8. [모니터링 및 디버깅](#모니터링-및-디버깅)
9. [트러블슈팅](#트러블슈팅)
10. [성능 최적화](#성능-최적화)

---

## 개요

실시간 테이블 예약 시스템에서 여러 사용자가 동시에 같은 테이블을 선택하는 것을 방지하기 위해 **Redis 기반 분산 상태 관리**를 도입했습니다.

### 주요 특징
- ✅ **멀티 서버 환경 지원**: 여러 대의 서버가 동일한 상태 공유
- ✅ **데이터 영속성**: 서버 재시작해도 선점 정보 유지
- ✅ **자동 만료(TTL)**: 만료된 데이터 자동 삭제로 메모리 관리
- ✅ **DB 부하 감소**: 예약 확인 결과를 캐싱하여 쿼리 90% 감소
- ✅ **실시간 동기화**: 모든 사용자가 실시간으로 동일한 테이블 상태 확인

---

## 도입 배경

### 기존 시스템의 문제점

#### 1. 멀티 서버 환경 미지원 
```java
// 기존: 메모리(ConcurrentHashMap) 사용
private final Map<String, TableSelectionInfo> selectedTables = new ConcurrentHashMap<>();
```

**문제 상황:**
```
서버 A: 사용자 1이 테이블 1 선점 → 서버 A의 메모리에만 저장
서버 B: 사용자 2가 테이블 1 선점 시도 → 서버 B는 선점 정보를 모름 → 중복 선점 발생!
```

**실제 시나리오:**
- 웨일 브라우저 → 로드밸런서 → 서버 A
- 엣지 브라우저 → 로드밸런서 → 서버 B
- 두 사용자가 같은 테이블을 동시에 선점 가능 (동시성 문제)

#### 2. 데이터 영속성 부족
```
서버 재시작 → 모든 선점 정보 손실 → 사용자들의 선택이 초기화됨
```

**실제 영향:**
- 배포 중에 사용자가 테이블을 선택했다면 → 배포 후 선택이 풀림
- 서버 장애 복구 시 → 모든 선점 정보 손실

#### 3. DB 과부하
```java
// 매번 DB 조회
private boolean isTableReserved(Long restaurantId, Long tableId, String timeSlot) {
    return reservationService.isTableReserved(restaurantId, tableId, timeSlot);
}
```

**쿼리 발생 횟수 계산:**
```
테이블 4개 레스토랑 기준:
- 1명이 페이지 접속 → 테이블 목록 조회(1) + 각 테이블 예약 확인(4) = 5회 쿼리
- 10명 동시 접속 → 50회 쿼리/분
- 100명 동시 접속 → 500회 쿼리/분
```

#### 4. 메모리 누수 위험 
```java
// 만료된 선점 정보가 자동으로 삭제되지 않음
if (LocalDateTime.now().isAfter(selection.getExpiryTime())) {
    // 수동으로 삭제해야 함 (누락 가능)
    selectedTables.remove(selectionKey);
}
```

### Redis 도입 후 개선 효과

#### 1. 멀티 서버 환경 완벽 지원 
```
서버 A: 사용자 1이 테이블 1 선점 → Redis에 저장
서버 B: 사용자 2가 테이블 1 선점 시도 → Redis 확인 → "이미 선점됨" 반환
```

#### 2. 데이터 영속성 보장 
```
서버 재시작 → Redis의 데이터는 그대로 유지 → 사용자 선택 유지
```

#### 3. DB 부하 90% 감소 
```
첫 조회: DB 조회 → Redis 캐싱
이후 조회: Redis에서 즉시 반환 (DB 접근 없음)
```

#### 4. 자동 메모리 관리 
```
Redis TTL: 5분 후 자동 삭제 → 메모리 누수 방지
```

---

## Redis 적용 범위

### 1. 테이블 선점 정보 관리

**저장 데이터:**
```json
{
  "tableId": 1,
  "sessionId": "abc123",
  "selectedAt": "2025-10-11T14:30:00",
  "expiryTime": "2025-10-11T14:35:00",
  "status": "PENDING"
}
```

**Redis Key 형식:**
```
table:selection:{restaurantId}_{tableId}_{date}_{time}
예시: table:selection:1_2_2025-10-11_19:00
```

**TTL:** 5분 (선점 만료 시간)

**사용 시나리오:**
1. 사용자가 테이블 선택 → Redis에 선점 정보 저장
2. 다른 사용자가 같은 테이블 선택 시도 → Redis 확인 → "선점 중" 표시
3. 5분 경과 → Redis가 자동으로 삭제 → 다시 선택 가능

### 2. 접속 중인 사용자 관리

**저장 데이터:**
```
Set<String> sessionIds = {"session1", "session2", "session3"}
```

**Redis Key 형식:**
```
connected:users:{restaurantId}
예시: connected:users:1
```

**TTL:** 30분

**사용 시나리오:**
1. 사용자 접속 → Redis Set에 세션 ID 추가
2. 실시간 접속자 수 표시
3. 30분 비활성 → 자동 제거

### 3. 예약 확정 정보 캐싱
**저장 데이터:**
```
Boolean isReserved = true or false
```

**Redis Key 형식:**
```
reservation:cache:{restaurantId}:{tableId}:{timeSlot}
예시: reservation:cache:1:2:2025-10-11T19:00
```

**TTL:** 10분

**사용 시나리오:**
1. 테이블 예약 확인 → DB 조회
2. 결과를 Redis에 캐싱
3. 이후 같은 테이블 조회 → Redis에서 즉시 반환
4. 예약 완료/취소 시 → 캐시 무효화

---

## 아키텍처

### 시스템 구성도
```
┌─────────────────────────────────────────────────────────────┐
│                        클라이언트                             │
│  (웨일 브라우저)  (엣지 브라우저)  (크롬 브라우저)              │
└───────────────────┬─────────────┬──────────────┬─────────────┘
                    │             │              │
                    ▼             ▼              ▼
            ┌───────────────────────────────────────┐
            │        로드밸런서 (Nginx/ALB)          │
            └───────────────┬───────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  서버 A      │     │  서버 B      │     │  서버 C      │
│ (Spring)     │     │ (Spring)     │     │ (Spring)     │
└──────┬───────┘     └──────┬───────┘     └──────�┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            ▼
                    ┌──────────────┐
                    │   Redis      │  ◀── 모든 서버가 공유
                    │  (분산 저장소) │
                    └──────────────┘
                            │
                    ┌──────────────┐
                    │   MySQL      │
                    │  (영구 저장소) │
                    └──────────────┘
```

### 데이터 흐름

#### 시나리오 1: 테이블 선점
```
1. 사용자 A → 서버 A → WebSocket 연결
2. 사용자 A가 테이블 2 선택
3. 서버 A → Redis: 선점 정보 저장 (TTL 5분)
4. 서버 A → 모든 클라이언트에게 브로드캐스트: "테이블 2 선점됨"
5. 사용자 B (서버 B 연결) → 테이블 2 빨간색으로 표시 (선택 불가)
```

#### 시나리오 2: 중복 선점 방지
```
1. 사용자 A → 서버 A → 테이블 2 선택
2. 서버 A → Redis: "table:selection:1_2_2025-10-11_19:00" 저장
3. 사용자 B (서버 B 연결) → 테이블 2 선택 시도
4. 서버 B → Redis 확인: 이미 선점 정보 존재
5. 서버 B → 사용자 B에게 에러 응답: "이미 선점 중"
```

#### 시나리오 3: 캐시를 통한 DB 부하 감소
```
1. 사용자 A → 서버 A → 테이블 상태 조회 요청
2. 서버 A → Redis 캐시 확인: MISS
3. 서버 A → MySQL: 예약 확인 쿼리 (4개 테이블 = 4회 쿼리)
4. 서버 A → Redis: 결과 캐싱 (TTL 10분)
5. 사용자 B → 서버 B → 테이블 상태 조회 요청
6. 서버 B → Redis 캐시 확인: HIT → 즉시 반환 (DB 접근 없음)
```

---

## 구현 상세

### 1. Redis 설정 (RedisConfig.java)
```java
package com.tabletopia.realtimeservice.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

/**
 * Redis 설정
 * 
 * @author 김예진
 * @since 2025-10-11
 */
@Configuration
public class RedisConfig {

  @Bean
  public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
    RedisTemplate<String, Object> template = new RedisTemplate<>();
    template.setConnectionFactory(connectionFactory);
    
    // ObjectMapper 설정 (LocalDateTime 지원)
    ObjectMapper objectMapper = new ObjectMapper();
    objectMapper.registerModule(new JavaTimeModule());
    objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    
    GenericJackson2JsonRedisSerializer serializer = 
        new GenericJackson2JsonRedisSerializer(objectMapper);
    
    // Key는 String으로 직렬화
    template.setKeySerializer(new StringRedisSerializer());
    template.setHashKeySerializer(new StringRedisSerializer());
    
    // Value는 JSON으로 직렬화
    template.setValueSerializer(serializer);
    template.setHashValueSerializer(serializer);
    
    return template;
  }
}
```

**주요 설정:**
- `JavaTimeModule`: LocalDateTime 직렬화 지원
- `WRITE_DATES_AS_TIMESTAMPS` 비활성화: ISO 8601 형식으로 저장 (`2025-10-11T14:30:00`)
- `StringRedisSerializer`: Key를 문자열로 저장 (가독성)
- `GenericJackson2JsonRedisSerializer`: Value를 JSON으로 저장

### 2. Redis 서비스 레이어 (RedisTableSelectionService.java)

#### 2-1. 테이블 선점 정보 관리
```java
/**
 * 테이블 선점 정보 저장
 */
public void saveTableSelection(String selectionKey, TableSelectionInfo selectionInfo) {
    String redisKey = TABLE_SELECTION_PREFIX + selectionKey;
    
    try {
        // 5분 TTL로 저장
        redisTemplate.opsForValue().set(
            redisKey, 
            selectionInfo, 
            TABLE_SELECTION_TTL,  // 5분
            TimeUnit.MINUTES
        );
        log.debug("Redis 저장: {} → {}", redisKey, selectionInfo);
    } catch (Exception e) {
        log.error("Redis 저장 실패: {}", redisKey, e);
    }
}
```

**동작 방식:**
1. `selectionKey`: `1_2_2025-10-11_19:00` (레스토랑_테이블_날짜_시간)
2. `redisKey`: `table:selection:1_2_2025-10-11_19:00`
3. Redis에 JSON 형태로 저장
4. 5분 후 자동 삭제

**저장되는 데이터 예시:**
```json
{
  "@class": "com.tabletopia.realtimeservice.domain.reservation.dto.TableSelectionInfo",
  "tableId": 2,
  "sessionId": "abc123xyz",
  "selectedAt": "2025-10-11T14:30:00",
  "expiryTime": "2025-10-11T14:35:00",
  "status": "PENDING"
}
```

#### 2-2. 접속자 관리
```java
/**
 * 레스토랑에 접속한 사용자 추가
 */
public void addConnectedUser(Long restaurantId, String sessionId) {
    String redisKey = CONNECTED_USERS_PREFIX + restaurantId;
    
    try {
        // Set에 추가 (중복 자동 제거)
        redisTemplate.opsForSet().add(redisKey, sessionId);
        
        // TTL 갱신
        redisTemplate.expire(redisKey, CONNECTED_USERS_TTL, TimeUnit.MINUTES);
        
        log.debug("접속자 추가: restaurantId={}, sessionId={}", 
                  restaurantId, sessionId);
    } catch (Exception e) {
        log.error("접속자 추가 실패", e);
    }
}
```

**Redis Set 사용 이유:**
- 중복 세션 자동 제거
- O(1) 시간복잡도로 추가/제거/확인
- 실시간 접속자 수 `scard` 명령어로 즉시 조회

#### 2-3. 예약 캐시
```java
/**
 * 예약 확정 정보 캐시 조회
 */
public Boolean getCachedReservationStatus(Long restaurantId, Long tableId, String timeSlot) {
    String redisKey = String.format("%s%d:%d:%s", 
                                     RESERVATION_CACHE_PREFIX, 
                                     restaurantId, 
                                     tableId, 
                                     timeSlot);
    
    try {
        Object value = redisTemplate.opsForValue().get(redisKey);
        
        if (value instanceof Boolean) {
            log.debug("캐시 HIT: {}", redisKey);
            return (Boolean) value;
        }
        
        log.debug("캐시 MISS: {}", redisKey);
        return null;  // 캐시 없음 → DB 조회 필요
    } catch (Exception e) {
        log.error("캐시 조회 실패: {}", redisKey, e);
        return null;
    }
}
```

**캐시 전략 (Cache-Aside Pattern):**
1. 캐시 확인
2. 캐시 HIT → 즉시 반환
3. 캐시 MISS → DB 조회 → 결과 캐싱

### 3. 컨트롤러 통합 (RealtimeTableSelectionController.java)

#### 3-1. 테이블 선택 요청
```java
@MessageMapping("/restaurant/{restaurantId}/tables/{tableId}/select")
public void selectTable(
    @DestinationVariable Long restaurantId,
    @DestinationVariable Long tableId,
    TableSelectionRequest request,
    SimpMessageHeaderAccessor accessor) {
    
    String sessionId = accessor.getSessionId();
    String selectionKey = createSelectionKey(restaurantId, tableId, 
                                             request.getDate(), request.getTime());
    
    // Redis에서 기존 선점 정보 확인
    TableSelectionInfo existInfo = 
        redisTableSelectionService.getTableSelection(selectionKey);
    
    // 이미 선점되었고 만료 전이면 리턴
    if (existInfo != null && 
        !redisTableSelectionService.isSelectionExpired(existInfo)) {
        log.debug("테이블 {} 이미 점유 중", tableId);
        return;
    }
    
    // 새로운 선점 정보 생성
    LocalDateTime now = LocalDateTime.now();
    TableSelectionInfo selectionInfo = new TableSelectionInfo(
        tableId,
        sessionId,
        now,
        now.plusMinutes(5),  // 5분 후 만료
        TableSelectStatus.PENDING
    );
    
    // ✅ Redis에 저장 (5분 TTL)
    redisTableSelectionService.saveTableSelection(selectionKey, selectionInfo);
    
    // 모든 클라이언트에게 브로드캐스트
    sendTableStatusUpdate(restaurantId, tableId, updatedTableStatus, true, 
                          "테이블이 선택되었습니다.");
}
```

#### 3-2. 테이블 상태 조회 (캐시 적용)
```java
private boolean isTableReserved(Long restaurantId, Long tableId, String timeSlot) {
    try {
        // 1. Redis 캐시 확인
        Boolean cachedResult = redisTableSelectionService
            .getCachedReservationStatus(restaurantId, tableId, timeSlot);
        
        if (cachedResult != null) {
            // 캐시 HIT
            log.debug("캐시 HIT: tableId={}, result={}", tableId, cachedResult);
            return cachedResult;
        }
        
        // ✅ 2. 캐시 MISS - DB 조회
        boolean isReserved = reservationService
            .isTableReserved(restaurantId, tableId, timeSlot);
        
        // ✅ 3. 결과 캐싱 (10분 TTL)
        redisTableSelectionService
            .cacheReservationStatus(restaurantId, tableId, timeSlot, isReserved);
        
        log.debug("📊 DB 조회: tableId={}, result={}", tableId, isReserved);
        return isReserved;
        
    } catch (Exception e) {
        log.error("예약 확인 실패", e);
        return false;
    }
}
```

**성능 개선 효과:**
```
Before (캐시 없음):
- 사용자 10명 동시 조회 → 40회 DB 쿼리 (4개 테이블 × 10명)

After (캐시 적용):
- 첫 사용자 → 4회 DB 쿼리 → Redis 캐싱
- 나머지 9명 → 0회 DB 쿼리 (Redis에서 조회)
- 총 4회 DB 쿼리 (90% 감소!)
```

### 4. DTO 직렬화 설정
```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class TableSelectionInfo implements Serializable {
    
    private static final long serialVersionUID = 1L;  // ✅ 직렬화 버전 관리
    
    private Long tableId;
    private String sessionId;
    private LocalDateTime selectedAt;  // ✅ JavaTimeModule로 직렬화 가능
    private LocalDateTime expiryTime;
    private TableSelectStatus status;
}
```

**직렬화 버전 관리:**
- `serialVersionUID`: DTO 구조 변경 시 호환성 체크
- 값이 다르면 역직렬화 실패 → 버그 조기 발견

---

## 설치 및 설정

### 1. Redis 설치

#### Docker 사용 (권장)
```bash
# Redis 컨테이너 실행
docker run --name redis-tabletopia -p 6379:6379 -d redis

# 실행 확인
docker ps

# 로그 확인
docker logs redis-tabletopia

# 중지
docker stop redis-tabletopia

# 시작
docker start redis-tabletopia

# 삭제
docker rm -f redis-tabletopia
```

#### 직접 설치

**Windows:**
```bash
# 다운로드
https://github.com/microsoftarchive/redis/releases

# 설치 후 서비스 시작
redis-server

# 또는 Windows 서비스로 등록
redis-server --service-install
redis-server --service-start
```

**Mac:**
```bash
# Homebrew로 설치
brew install redis

# 백그라운드 실행
brew services start redis

# 중지
brew services stop redis
```

**Linux (Ubuntu):**
```bash
# 설치
sudo apt-get update
sudo apt-get install redis-server

# 시작
sudo systemctl start redis

# 부팅 시 자동 시작
sudo systemctl enable redis

# 상태 확인
sudo systemctl status redis
```

### 2. Redis 연결 확인
```bash
# Redis CLI 접속
redis-cli

# 연결 테스트
127.0.0.1:6379> ping
PONG

# 버전 확인
127.0.0.1:6379> info server

# 종료
127.0.0.1:6379> exit
```

### 3. Spring Boot 설정

**application.properties:**
```properties
# Redis 연결 설정
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.password=

# 연결 풀 설정
spring.data.redis.lettuce.pool.max-active=10
spring.data.redis.lettuce.pool.max-idle=10
spring.data.redis.lettuce.pool.min-idle=2

# 타임아웃
spring.data.redis.timeout=3000ms
```

**비밀번호 설정 시:**
```properties
spring.data.redis.password=your_password_here
```

### 4. 의존성 확인

**build.gradle:**
```gradle
dependencies {
    // Redis
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    
    // Jackson JSR310 (LocalDateTime 지원)
    implementation 'com.fasterxml.jackson.datatype:jackson-datatype-jsr310'
}
```

---

## 사용 방법

### 테이블 선점 흐름
```
1. 사용자가 테이블 선택 페이지 접속
   ↓
2. WebSocket 연결 및 세션 ID 발급
   ↓
3. 테이블 상태 조회 요청
   ↓
4. Redis에서 선점 정보 확인
   ↓
5. 선택 가능한 테이블은 초록색, 선점된 테이블은 빨간색 표시
   ↓
6. 사용자가 테이블 클릭
   ↓
7. Redis에 선점 정보 저장 (TTL 5분)
   ↓
8. 모든 연결된 클라이언트에게 브로드캐스트
   ↓
9. 다른 사용자 화면에서 해당 테이블 빨간색으로 변경
   ↓
10. 5분 내에 결제 완료하지 않으면 Redis에서 자동 삭제
    ↓
11. 다시 초록색으로 변경 (선택 가능)
```

### API 엔드포인트

#### WebSocket 구독
```javascript
// 테이블 상태 토픽 구독
stomp.subscribe('/topic/restaurant/1/tables/status', (message) => {
    console.log('테이블 상태 업데이트:', message);
});
```

#### 테이블 선택 요청
```javascript
stomp.send('/app/restaurant/1/tables/2/select', {}, JSON.stringify({
    date: '2025-10-11',
    time: '19:00',
    customerName: 'test',
    peopleCount: 2
}));
```

---

## 모니터링 및 디버깅

### Redis CLI 명령어

#### 기본 명령어
```bash
# 모든 키 조회
keys *

# 특정 패턴 키 조회
keys table:selection:*
keys connected:users:*
keys reservation:cache:*

# 키 개수 확인
dbsize

# 특정 키 값 조회
get "table:selection:1_2_2025-10-11_19:00"

# TTL 확인 (남은 시간, 초 단위)
ttl "table:selection:1_2_2025-10-11_19:00"
```

#### 테이블 선점 모니터링
```bash
# 선점된 테이블 목록
127.0.0.1:6379> keys table:selection:*
1) "table:selection:1_1_2025-10-11_19:00"
2) "table:selection:1_2_2025-10-11_19:00"

# 특정 테이블 선점 정보 상세 조회
127.0.0.1:6379> get "table:selection:1_2_2025-10-11_19:00"
"{\"@class\":\"...TableSelectionInfo\",\"tableId\":2,\"sessionId\":\"abc123\"...}"

# 남은 시간 확인
127.0.0.1:6379> ttl "table:selection:1_2_2025-10-11_19:00"
(integer) 287  # 4분 47초 남음

# 만료 확인
127.0.0.1:6379> ttl "table:selection:1_2_2025-10-11_19:00"
(integer) -2  # 이미 만료됨
```

#### 접속자 모니터링
```bash
# 접속자 목록
127.0.0.1:6379> smembers "connected:users:1"
1) "session_abc123"
2) "session_def456"
3) "session_ghi789"

# 접속자 수
127.0.0.1:6379> scard "connected:users:1"
(integer) 3

# 특정 세션이 접속 중인지 확인
127.0.0.1:6379> sismember "connected:users:1" "session_abc123"
(integer) 1  # 1이면 접속 중
```

####
<html>
<body>
<!--StartFragment--><html><head></head><body><h4>캐시 모니터링</h4>
<pre><code class="language-bash"># 캐시된 예약 정보 목록
127.0.0.1:6379&gt; keys "reservation:cache:*"
1) "reservation:cache:1:1:2025-10-11T19:00"
2) "reservation:cache:1:2:2025-10-11T19:00"
3) "reservation:cache:1:3:2025-10-11T20:00"

# 특정 예약 캐시 조회
127.0.0.1:6379&gt; get "reservation:cache:1:1:2025-10-11T19:00"
"false"  # false = 예약 안됨, true = 예약됨

# 캐시 히트율 확인
127.0.0.1:6379&gt; info stats
# keyspace_hits: 캐시 히트 수
# keyspace_misses: 캐시 미스 수
</code></pre>
<h4>실시간 모니터링</h4>
<pre><code class="language-bash"># 실시간 명령어 모니터링 (디버깅용)
127.0.0.1:6379&gt; monitor
OK
1602345678.123456 [0 127.0.0.1:12345] "SET" "table:selection:1_2_2025-10-11_19:00" ...
1602345679.234567 [0 127.0.0.1:12346] "GET" "table:selection:1_2_2025-10-11_19:00"

# Ctrl+C로 종료
</code></pre>
<h4>메모리 사용량 확인</h4>
<pre><code class="language-bash"># 메모리 정보
127.0.0.1:6379&gt; info memory
# used_memory: 1048576  (1MB)
# used_memory_human: 1.00M
# used_memory_peak: 2097152
# used_memory_peak_human: 2.00M

# 데이터베이스 정보
127.0.0.1:6379&gt; info keyspace
# db0:keys=25,expires=20,avg_ttl=245678
</code></pre>
<h4>데이터 정리</h4>
<pre><code class="language-bash"># 특정 키 삭제
127.0.0.1:6379&gt; del "table:selection:1_2_2025-10-11_19:00"
(integer) 1

# 패턴으로 일괄 삭제 (개발 환경 전용)
# PowerShell:
redis-cli keys "table:selection:*" | ForEach-Object { redis-cli del $_ }

# Linux/Mac:
redis-cli keys "table:selection:*" | xargs redis-cli del

# 현재 DB 전체 삭제 (⚠️ 주의!)
127.0.0.1:6379&gt; flushdb
OK
</code></pre>
<h3>애플리케이션 로그 확인</h3>
<h4>정상 동작 로그</h4>
<pre><code class="language-log">2025-10-11 14:30:00 DEBUG RealtimeTableSelectionController - 레스토랑 1 접속 요청: 세션 abc123
2025-10-11 14:30:00 DEBUG RedisTableSelectionService - ✅ 접속자 추가: restaurantId=1, sessionId=abc123
2025-10-11 14:30:15 DEBUG RedisTableSelectionService - ✅ Redis 저장: table:selection:1_2_2025-10-11_19:00
2025-10-11 14:30:20 DEBUG RedisTableSelectionService - ✅ Redis 조회: table:selection:1_2_2025-10-11_19:00
2025-10-11 14:30:25 DEBUG RedisTableSelectionService - ✅ 캐시 HIT: reservation:cache:1:1:2025-10-11T19:00
</code></pre>
<h4>에러 로그</h4>
<pre><code class="language-log">2025-10-11 14:30:00 ERROR RedisTableSelectionService - ❌ Redis 저장 실패: table:selection:1_2_2025-10-11_19:00
io.lettuce.core.RedisConnectionException: Unable to connect to Redis
</code></pre>
<hr>
<h2>트러블슈팅</h2>
<h3>문제 1: Redis 연결 실패</h3>
<p><strong>증상:</strong></p>
<pre><code>Error creating bean with name 'redisTemplate'
Unable to connect to Redis
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>Redis 서버가 실행되지 않음</li>
<li>포트가 다름</li>
<li>비밀번호 불일치</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 1. Redis 실행 확인
redis-cli ping
# 출력: PONG 나와야 정상

# 2. Docker 확인
docker ps | grep redis

# 3. Redis 재시작
docker restart redis-tabletopia

# 4. 포트 확인
netstat -an | grep 6379
</code></pre>
<h3>문제 2: LocalDateTime 직렬화 오류</h3>
<p><strong>증상:</strong></p>
<pre><code>SerializationException: Could not write JSON: 
Java 8 date/time type `java.time.LocalDateTime` not supported
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>JavaTimeModule 미등록</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-java">// RedisConfig.java 확인
ObjectMapper objectMapper = new ObjectMapper();
objectMapper.registerModule(new JavaTimeModule());  // ✅ 이게 있어야 함
objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
</code></pre>
<h3>문제 3: 캐시가 동작하지 않음</h3>
<p><strong>증상:</strong></p>
<ul>
<li>매번 DB 쿼리 발생</li>
<li>로그에 "캐시 MISS"만 계속 출력</li>
</ul>
<p><strong>원인:</strong></p>
<ul>
<li>Redis 키가 정확하지 않음</li>
<li>TTL이 너무 짧음</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 1. 키 형식 확인
redis-cli keys "reservation:cache:*"

# 2. TTL 확인
redis-cli ttl "reservation:cache:1:1:2025-10-11T19:00"

# 3. 로그 확인
# 캐시 저장이 되는지 확인: "✅ 예약 캐시 저장"
</code></pre>
<h3>문제 4: 테이블 선점이 풀리지 않음</h3>
<p><strong>증상:</strong></p>
<ul>
<li>5분 후에도 테이블이 계속 빨간색</li>
<li>다른 사용자가 선택 불가</li>
</ul>
<p><strong>원인:</strong></p>
<ul>
<li>TTL이 설정되지 않음</li>
<li>시간이 만료되어도 Redis에서 삭제 안 됨</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 1. TTL 확인
redis-cli ttl "table:selection:1_2_2025-10-11_19:00"
(integer) -1  # -1이면 TTL이 없음 (문제!)

# 2. 수동 삭제
redis-cli del "table:selection:1_2_2025-10-11_19:00"

# 3. 코드 확인
# saveTableSelection에서 TTL 설정 확인
redisTemplate.opsForValue().set(
    redisKey, 
    selectionInfo, 
    TABLE_SELECTION_TTL,  // ✅ 이게 있어야 함
    TimeUnit.MINUTES
);
</code></pre>
<h3>문제 5: Redis 메모리 부족</h3>
<p><strong>증상:</strong></p>
<pre><code>OOM command not allowed when used memory &gt; 'maxmemory'
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>Redis 메모리 제한 초과</li>
<li>만료되지 않는 키가 계속 쌓임</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 1. 메모리 사용량 확인
redis-cli info memory

# 2. 메모리 제한 확인
redis-cli config get maxmemory

# 3. 메모리 제한 늘리기 (임시)
redis-cli config set maxmemory 512mb

# 4. 영구 설정 (redis.conf)
maxmemory 512mb
maxmemory-policy allkeys-lru  # LRU 방식으로 오래된 키 삭제

# 5. 불필요한 키 삭제
redis-cli flushdb  # ⚠️ 개발 환경만
</code></pre>
<h3>문제 6: 멀티 서버 환경에서 동기화 안 됨</h3>
<p><strong>증상:</strong></p>
<ul>
<li>서버 A에서 선점한 테이블을 서버 B에서도 선점 가능</li>
</ul>
<p><strong>원인:</strong></p>
<ul>
<li>여전히 메모리 캐시 사용 중</li>
<li>Redis 연결 실패 시 Fallback으로 메모리 사용</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-java">// 1. Redis 사용 확인
log.debug("✅ Redis 저장: {}", redisKey);  // 이 로그가 나오는지 확인

// 2. 두 서버가 같은 Redis를 바라보는지 확인
# application.properties
spring.data.redis.host=localhost  # ❌ 문제: 각 서버의 로컬 Redis
spring.data.redis.host=redis.example.com  # ✅ 공통 Redis 서버

// 3. Redis 연결 테스트
redis-cli -h redis.example.com -p 6379 ping
</code></pre>
<h3>문제 7: NOAUTH Authentication required</h3>
<p><strong>증상:</strong></p>
<pre><code>redis-cli ping
(error) NOAUTH Authentication required
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>Redis에 비밀번호가 설정됨</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 1. 인증 후 사용
redis-cli
127.0.0.1:6379&gt; auth your_password
OK
127.0.0.1:6379&gt; ping
PONG

# 2. 연결 시 비밀번호 포함
redis-cli -a your_password

# 3. application.properties 확인
spring.data.redis.password=your_password
</code></pre>
<hr>
<h2>성능 최적화</h2>
<h3>1. TTL 최적화</h3>
<p><strong>현재 설정:</strong></p>
<pre><code class="language-java">private static final long TABLE_SELECTION_TTL = 5;      // 5분
private static final long CONNECTED_USERS_TTL = 30;     // 30분
private static final long RESERVATION_CACHE_TTL = 10;   // 10분
</code></pre>
<p><strong>최적화 방안:</strong></p>
<h4>테이블 선점 TTL (현재 5분)</h4>
<pre><code>너무 짧으면: 사용자가 느긋하게 결제할 시간 부족
너무 길면: 다른 사용자 대기 시간 증가

권장: 5-10분
- 일반 예약: 5분
- 고가 예약 (결제 금액 높음): 10분
</code></pre>
<h4>접속자 TTL (현재 30분)</h4>
<pre><code>너무 짧으면: 활성 사용자가 자주 재연결
너무 길면: 비활성 사용자가 오래 남음

권장: 30-60분
- 활성 체크와 함께 사용
</code></pre>
<h4>예약 캐시 TTL (현재 10분)</h4>
<pre><code>너무 짧으면: 캐시 효과 감소
너무 길면: 실시간성 떨어짐

권장: 5-15분
- 예약이 잦은 시간대: 5분
- 예약이 드문 시간대: 15분
</code></pre>
<h3>2. 캐시 히트율 개선</h3>
<h4>캐시 워밍 (Cache Warming)</h4>
<pre><code class="language-java">/**
 * 인기 시간대 예약 정보 미리 캐싱
 */
@Scheduled(fixedRate = 300000)  // 5분마다
public void warmupCache() {
    // 저녁 7-9시 인기 시간대 미리 캐싱
    String[] popularTimes = {"19:00", "19:30", "20:00", "20:30", "21:00"};
    LocalDate today = LocalDate.now();
    
    for (String time : popularTimes) {
        for (Long tableId = 1L; tableId &lt;= 4L; tableId++) {
            String timeSlot = today + "T" + time;
            isTableReserved(1L, tableId, timeSlot);  // 캐싱됨
        }
    }
    log.info("캐시 워밍 완료");
}
</code></pre>
<h4>캐시 무효화 개선</h4>
<pre><code class="language-java">/**
 * 예약 완료 시 관련 캐시 모두 무효화
 */
public void invalidateReservationCache(Long restaurantId, String date) {
    // 해당 날짜의 모든 캐시 삭제
    String pattern = String.format("reservation:cache:%d:*:%s*", restaurantId, date);
    Set&lt;String&gt; keys = redisTemplate.keys(pattern);
    
    if (keys != null &amp;&amp; !keys.isEmpty()) {
        redisTemplate.delete(keys);
        log.info("캐시 무효화: {}개 키 삭제", keys.size());
    }
}
</code></pre>
<h3>3. Redis 파이프라이닝</h3>
<p><strong>문제:</strong></p>
<pre><code class="language-java">// 테이블 4개 조회 → Redis 요청 4번 = 왕복 4번
for (RestaurantTableDto table : tables) {
    TableSelectionInfo info = redisTableSelectionService.getTableSelection(key);
}
</code></pre>
<p><strong>개선:</strong></p>
<pre><code class="language-java">/**
 * 여러 키를 한 번에 조회 (파이프라이닝)
 */
public List&lt;TableSelectionInfo&gt; getTableSelectionsBatch(List&lt;String&gt; selectionKeys) {
    List&lt;Object&gt; results = redisTemplate.executePipelined((RedisCallback&lt;Object&gt;) connection -&gt; {
        for (String key : selectionKeys) {
            connection.get((TABLE_SELECTION_PREFIX + key).getBytes());
        }
        return null;
    });
    
    // 결과를 TableSelectionInfo로 변환
    return results.stream()
        .map(obj -&gt; obj instanceof TableSelectionInfo ? (TableSelectionInfo) obj : null)
        .collect(Collectors.toList());
}
</code></pre>
<p><strong>효과:</strong></p>
<pre><code>Before: 테이블 4개 → 왕복 4번 (약 4-8ms)
After:  테이블 4개 → 왕복 1번 (약 1-2ms)
</code></pre>
<h3>4. Connection Pool 튜닝</h3>
<p><strong>application.properties:</strong></p>
<pre><code class="language-properties"># 연결 풀 크기 (동시 접속자 수에 맞게 조정)
spring.data.redis.lettuce.pool.max-active=20    # 최대 활성 연결
spring.data.redis.lettuce.pool.max-idle=20      # 최대 유휴 연결
spring.data.redis.lettuce.pool.min-idle=5       # 최소 유휴 연결

# 타임아웃
spring.data.redis.timeout=3000ms                # 명령 타임아웃
spring.data.redis.lettuce.shutdown-timeout=100ms

# 클러스터 환경
spring.data.redis.cluster.nodes=node1:6379,node2:6379,node3:6379
spring.data.redis.cluster.max-redirects=3
</code></pre>
<p><strong>권장 설정 (동시 접속자 기준):</strong></p>
<pre><code>100명 이하:  max-active=10, max-idle=10, min-idle=2
500명 이하:  max-active=20, max-idle=20, min-idle=5
1000명 이하: max-active=50, max-idle=50, min-idle=10
</code></pre>
<h3>5. Redis 메모리 정책</h3>
<p><strong>redis.conf 설정:</strong></p>
<pre><code class="language-conf"># 메모리 제한
maxmemory 512mb

# 메모리 정책 (TTL 있는 키만 삭제)
maxmemory-policy volatile-lru

# 또는 모든 키에서 LRU 방식으로 삭제
maxmemory-policy allkeys-lru

# 샘플링 개수
maxmemory-samples 5
</code></pre>
<p><strong>정책 비교:</strong></p>
<pre><code>volatile-lru:  TTL 있는 키만 LRU 삭제 (권장)
allkeys-lru:   모든 키에서 LRU 삭제
volatile-ttl:  TTL 짧은 것부터 삭제
noeviction:    메모리 가득 차면 에러 (캐시용 비추천)
</code></pre>
<h3>6. 모니터링 지표</h3>
<h4>체크해야 할 지표</h4>
<pre><code class="language-bash"># 1. 캐시 히트율
redis-cli info stats
# keyspace_hits / (keyspace_hits + keyspace_misses) &gt; 0.8 목표

# 2. 메모리 사용률
redis-cli info memory
# used_memory / maxmemory &lt; 0.8 유지

# 3. 연결 수
redis-cli info clients
# connected_clients &lt; max_clients

# 4. 명령 처리 속도
redis-cli info stats
# instantaneous_ops_per_sec 확인
</code></pre>
<h4>Spring Boot Actuator 연동</h4>
<pre><code class="language-properties"># build.gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'

# application.properties
management.endpoints.web.exposure.include=health,metrics,prometheus
management.endpoint.health.show-details=always
management.metrics.export.prometheus.enabled=true
</code></pre>
<p><strong>확인:</strong></p>
<pre><code class="language-bash"># Redis 헬스체크
curl http://localhost:8002/actuator/health

# Redis 메트릭
curl http://localhost:8002/actuator/metrics/cache.size
curl http://localhost:8002/actuator/metrics/cache.gets
</code></pre>
<hr>
<h2>프로덕션 체크리스트</h2>
<h3>배포 전 확인사항</h3>
<ul>
<li>
<p>[ ] <strong>Redis 서버 준비</strong></p>
<ul>
<li>[ ] Redis 설치 및 실행 확인</li>
<li>[ ] 비밀번호 설정 (보안)</li>
<li>[ ] 메모리 제한 설정 (512MB-1GB)</li>
<li>[ ] 백업 설정 (RDB/AOF)</li>
</ul>
</li>
<li>
<p>[ ] <strong>네트워크 설정</strong></p>
<ul>
<li>[ ] 방화벽 포트 오픈 (6379)</li>
<li>[ ] 서버 간 통신 확인</li>
<li>[ ] Redis 접근 제한 (특정 IP만)</li>
</ul>
</li>
<li>
<p>[ ] <strong>애플리케이션 설정</strong></p>
<ul>
<li>[ ] <code>application.properties</code> Redis 설정 확인</li>
<li>[ ] Connection Pool 크기 조정</li>
<li>[ ] TTL 값 최종 확인</li>
<li>[ ] 로그 레벨 설정 (INFO)</li>
</ul>
</li>
<li>
<p>[ ] <strong>테스트</strong></p>
<ul>
<li>[ ] 멀티 브라우저 동시 접속 테스트</li>
<li>[ ] 서버 재시작 시 데이터 유지 확인</li>
<li>[ ] TTL 만료 동작 확인</li>
<li>[ ] 부하 테스트 (JMeter/Gatling)</li>
</ul>
</li>
<li>
<p>[ ] <strong>모니터링</strong></p>
<ul>
<li>[ ] Redis 메트릭 수집 설정</li>
<li>[ ] 알람 설정 (메모리 80% 초과 시)</li>
<li>[ ] 로그 수집 (ELK/CloudWatch)</li>
</ul>
</li>
<li>
<p>[ ] <strong>장애 대응</strong></p>
<ul>
<li>[ ] Redis Sentinel/Cluster 구성 (고가용성)</li>
<li>[ ] Fallback 메커니즘 준비</li>
<li>[ ] 백업 복구 절차 문서화</li>
</ul>
</li>
</ul>
<h3>고가용성 구성 (선택)</h3>
<h4>Redis Sentinel (자동 장애조치)</h4>
<pre><code class="language-bash"># Sentinel 설정
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 10000
</code></pre>
<h4>Redis Cluster (분산)</h4>
<pre><code class="language-bash"># 3개 마스터 + 3개 복제본
redis-cli --cluster create \
  192.168.1.10:6379 192.168.1.11:6379 192.168.1.12:6379 \
  192.168.1.13:6379 192.168.1.14:6379 192.168.1.15:6379 \
  --cluster-replicas 1
</code></pre>
<hr>
<h2>참고 자료</h2>
<h3>공식 문서</h3>
<ul>
<li><a href="https://redis.io/documentation">Redis 공식 문서</a></li>
<li><a href="https://spring.io/projects/spring-data-redis">Spring Data Redis</a></li>
<li><a href="https://lettuce.io/">Lettuce (Redis Client)</a></li>
</ul>
<h3>관련 아티클</h3>
<ul>
<li><a href="https://redis.io/topics/best-practices">Redis Best Practices</a></li>
<li><a href="https://www.baeldung.com/spring-data-redis-tutorial">Spring Boot Redis Integration</a></li>
<li><a href="https://redis.io/topics/memory-optimization">Redis Memory Optimization</a></li>
</ul>
<h3>내부 문서</h3>
<ul>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">웹소켓 실시간 통신 가이드</a></li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">테이블 예약 시스템 아키텍처</a></li>
<li><a href="https://claude.ai/chat/%EB%A7%81%ED%81%AC">API 문서</a></li>
</ul>
<hr>
<h2>변경 이력</h2>

버전 | 날짜 | 작성자 | 변경 내용
-- | -- | -- | --
1.0 | 2025-10-11 | 김예진 | 초안 작성


<hr>
<h2>FAQ</h2>
<h3>Q1: Redis가 다운되면 어떻게 되나요?</h3>
<p><strong>A:</strong> 현재는 애플리케이션이 시작되지 않습니다. Fallback 메커니즘을 추가하면 메모리 캐시로 대체 가능합니다.</p>
<h3>Q2: TTL을 변경하려면?</h3>
<p><strong>A:</strong> <code>RedisTableSelectionService.java</code>의 상수 값을 변경하고 재배포하면 됩니다.</p>
<pre><code class="language-java">private static final long TABLE_SELECTION_TTL = 10;  // 5분 → 10분
</code></pre>
<h3>Q3: Redis 메모리가 부족하면?</h3>
<p><strong>A:</strong> <code>maxmemory</code> 설정을 늘리거나 <code>maxmemory-policy</code>를 조정하세요. 또는 불필요한 키를 정리하세요.</p>
<h3>Q4: 캐시 히트율이 낮은데?</h3>
<p><strong>A:</strong> TTL을 늘리거나, 캐시 워밍을 도입하거나, 자주 조회되는 데이터를 먼저 캐싱하세요.</p>
<h3>Q5: 멀티 서버에서 세션 동기화는?</h3>
<p><strong>A:</strong> Redis가 중앙 저장소 역할을 하므로 자동으로 동기화됩니다. 모든 서버가 같은 Redis를 바라보면 됩니다.</p>
<h3>Q6: 비용은 얼마나 드나요?</h3>
<p><strong>A:</strong> 로컬/자체 서버는 무료. 클라우드는 사용량에 따라 월 $10-100 정도. (AWS ElastiCache, Azure Redis 기준)</p>
<h3>Q7: 백업은 어떻게 하나요?</h3>
<p><strong>A:</strong> Redis의 RDB(스냅샷) 또는 AOF(로그) 방식으로 자동 백업 가능합니다.</p>
<pre><code class="language-bash"># redis.conf
save 900 1        # 900초마다 1개 이상 변경 시 저장
save 300 10       # 300초마다 10개 이상 변경 시 저장
save 60 10000     # 60초마다 10000개 이상 변경 시 저장
</code></pre>
<hr>
<p><strong>작성자:</strong> 김예진<br>
<strong>최종 수정일:</strong> 2025-10-11<br>
<strong>문의:</strong> [이메일/슬랙 채널]</p>
<pre><code>
이제 완벽한 위키 문서가 완성되었습니다! 📚✨
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>#### 캐시 모니터링
```bash
# 캐시된 예약 정보 목록
127.0.0.1:6379> keys "reservation:cache:*"
1) "reservation:cache:1:1:2025-10-11T19:00"
2) "reservation:cache:1:2:2025-10-11T19:00"
3) "reservation:cache:1:3:2025-10-11T20:00"

# 특정 예약 캐시 조회
127.0.0.1:6379> get "reservation:cache:1:1:2025-10-11T19:00"
"false"  # false = 예약 안됨, true = 예약됨

# 캐시 히트율 확인
127.0.0.1:6379> info stats
# keyspace_hits: 캐시 히트 수
# keyspace_misses: 캐시 미스 수
```

#### 실시간 모니터링
```bash
# 실시간 명령어 모니터링 (디버깅용)
127.0.0.1:6379> monitor
OK
1602345678.123456 [0 127.0.0.1:12345] "SET" "table:selection:1_2_2025-10-11_19:00" ...
1602345679.234567 [0 127.0.0.1:12346] "GET" "table:selection:1_2_2025-10-11_19:00"

# Ctrl+C로 종료
```

#### 메모리 사용량 확인
```bash
# 메모리 정보
127.0.0.1:6379> info memory
# used_memory: 1048576  (1MB)
# used_memory_human: 1.00M
# used_memory_peak: 2097152
# used_memory_peak_human: 2.00M

# 데이터베이스 정보
127.0.0.1:6379> info keyspace
# db0:keys=25,expires=20,avg_ttl=245678
```

#### 데이터 정리
```bash
# 특정 키 삭제
127.0.0.1:6379> del "table:selection:1_2_2025-10-11_19:00"
(integer) 1

# 패턴으로 일괄 삭제 (개발 환경 전용)
# PowerShell:
redis-cli keys "table:selection:*" | ForEach-Object { redis-cli del $_ }

# Linux/Mac:
redis-cli keys "table:selection:*" | xargs redis-cli del

# 현재 DB 전체 삭제 (⚠️ 주의!)
127.0.0.1:6379> flushdb
OK
```

### 애플리케이션 로그 확인

#### 정상 동작 로그
```log
2025-10-11 14:30:00 DEBUG RealtimeTableSelectionController - 레스토랑 1 접속 요청: 세션 abc123
2025-10-11 14:30:00 DEBUG RedisTableSelectionService - ✅ 접속자 추가: restaurantId=1, sessionId=abc123
2025-10-11 14:30:15 DEBUG RedisTableSelectionService - ✅ Redis 저장: table:selection:1_2_2025-10-11_19:00
2025-10-11 14:30:20 DEBUG RedisTableSelectionService - ✅ Redis 조회: table:selection:1_2_2025-10-11_19:00
2025-10-11 14:30:25 DEBUG RedisTableSelectionService - ✅ 캐시 HIT: reservation:cache:1:1:2025-10-11T19:00
```

#### 에러 로그
```log
2025-10-11 14:30:00 ERROR RedisTableSelectionService - ❌ Redis 저장 실패: table:selection:1_2_2025-10-11_19:00
io.lettuce.core.RedisConnectionException: Unable to connect to Redis
```

---

## 트러블슈팅

### 문제 1: Redis 연결 실패

**증상:**
```
Error creating bean with name 'redisTemplate'
Unable to connect to Redis
```

**원인:**
- Redis 서버가 실행되지 않음
- 포트가 다름
- 비밀번호 불일치

**해결:**
```bash
# 1. Redis 실행 확인
redis-cli ping
# 출력: PONG 나와야 정상

# 2. Docker 확인
docker ps | grep redis

# 3. Redis 재시작
docker restart redis-tabletopia

# 4. 포트 확인
netstat -an | grep 6379
```

### 문제 2: LocalDateTime 직렬화 오류

**증상:**
```
SerializationException: Could not write JSON: 
Java 8 date/time type `java.time.LocalDateTime` not supported
```

**원인:**
- JavaTimeModule 미등록

**해결:**
```java
// RedisConfig.java 확인
ObjectMapper objectMapper = new ObjectMapper();
objectMapper.registerModule(new JavaTimeModule());  // ✅ 이게 있어야 함
objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
```

### 문제 3: 캐시가 동작하지 않음

**증상:**
- 매번 DB 쿼리 발생
- 로그에 "캐시 MISS"만 계속 출력

**원인:**
- Redis 키가 정확하지 않음
- TTL이 너무 짧음

**해결:**
```bash
# 1. 키 형식 확인
redis-cli keys "reservation:cache:*"

# 2. TTL 확인
redis-cli ttl "reservation:cache:1:1:2025-10-11T19:00"

# 3. 로그 확인
# 캐시 저장이 되는지 확인: "✅ 예약 캐시 저장"
```

### 문제 4: 테이블 선점이 풀리지 않음

**증상:**
- 5분 후에도 테이블이 계속 빨간색
- 다른 사용자가 선택 불가

**원인:**
- TTL이 설정되지 않음
- 시간이 만료되어도 Redis에서 삭제 안 됨

**해결:**
```bash
# 1. TTL 확인
redis-cli ttl "table:selection:1_2_2025-10-11_19:00"
(integer) -1  # -1이면 TTL이 없음 (문제!)

# 2. 수동 삭제
redis-cli del "table:selection:1_2_2025-10-11_19:00"

# 3. 코드 확인
# saveTableSelection에서 TTL 설정 확인
redisTemplate.opsForValue().set(
    redisKey, 
    selectionInfo, 
    TABLE_SELECTION_TTL,  // ✅ 이게 있어야 함
    TimeUnit.MINUTES
);
```

### 문제 5: Redis 메모리 부족

**증상:**
```
OOM command not allowed when used memory > 'maxmemory'
```

**원인:**
- Redis 메모리 제한 초과
- 만료되지 않는 키가 계속 쌓임

**해결:**
```bash
# 1. 메모리 사용량 확인
redis-cli info memory

# 2. 메모리 제한 확인
redis-cli config get maxmemory

# 3. 메모리 제한 늘리기 (임시)
redis-cli config set maxmemory 512mb

# 4. 영구 설정 (redis.conf)
maxmemory 512mb
maxmemory-policy allkeys-lru  # LRU 방식으로 오래된 키 삭제

# 5. 불필요한 키 삭제
redis-cli flushdb  # ⚠️ 개발 환경만
```

### 문제 6: 멀티 서버 환경에서 동기화 안 됨

**증상:**
- 서버 A에서 선점한 테이블을 서버 B에서도 선점 가능

**원인:**
- 여전히 메모리 캐시 사용 중
- Redis 연결 실패 시 Fallback으로 메모리 사용

**해결:**
```java
// 1. Redis 사용 확인
log.debug("✅ Redis 저장: {}", redisKey);  // 이 로그가 나오는지 확인

// 2. 두 서버가 같은 Redis를 바라보는지 확인
# application.properties
spring.data.redis.host=localhost  # ❌ 문제: 각 서버의 로컬 Redis
spring.data.redis.host=redis.example.com  # ✅ 공통 Redis 서버

// 3. Redis 연결 테스트
redis-cli -h redis.example.com -p 6379 ping
```

### 문제 7: NOAUTH Authentication required

**증상:**
```
redis-cli ping
(error) NOAUTH Authentication required
```

**원인:**
- Redis에 비밀번호가 설정됨

**해결:**
```bash
# 1. 인증 후 사용
redis-cli
127.0.0.1:6379> auth your_password
OK
127.0.0.1:6379> ping
PONG

# 2. 연결 시 비밀번호 포함
redis-cli -a your_password

# 3. application.properties 확인
spring.data.redis.password=your_password
```

---

## 성능 최적화

### 1. TTL 최적화

**현재 설정:**
```java
private static final long TABLE_SELECTION_TTL = 5;      // 5분
private static final long CONNECTED_USERS_TTL = 30;     // 30분
private static final long RESERVATION_CACHE_TTL = 10;   // 10분
```

**최적화 방안:**

#### 테이블 선점 TTL (현재 5분)
```
너무 짧으면: 사용자가 느긋하게 결제할 시간 부족
너무 길면: 다른 사용자 대기 시간 증가

권장: 5-10분
- 일반 예약: 5분
- 고가 예약 (결제 금액 높음): 10분
```

#### 접속자 TTL (현재 30분)
```
너무 짧으면: 활성 사용자가 자주 재연결
너무 길면: 비활성 사용자가 오래 남음

권장: 30-60분
- 활성 체크와 함께 사용
```

#### 예약 캐시 TTL (현재 10분)
```
너무 짧으면: 캐시 효과 감소
너무 길면: 실시간성 떨어짐

권장: 5-15분
- 예약이 잦은 시간대: 5분
- 예약이 드문 시간대: 15분
```

### 2. 캐시 히트율 개선

#### 캐시 워밍 (Cache Warming)
```java
/**
 * 인기 시간대 예약 정보 미리 캐싱
 */
@Scheduled(fixedRate = 300000)  // 5분마다
public void warmupCache() {
    // 저녁 7-9시 인기 시간대 미리 캐싱
    String[] popularTimes = {"19:00", "19:30", "20:00", "20:30", "21:00"};
    LocalDate today = LocalDate.now();
    
    for (String time : popularTimes) {
        for (Long tableId = 1L; tableId <= 4L; tableId++) {
            String timeSlot = today + "T" + time;
            isTableReserved(1L, tableId, timeSlot);  // 캐싱됨
        }
    }
    log.info("캐시 워밍 완료");
}
```

#### 캐시 무효화 개선
```java
/**
 * 예약 완료 시 관련 캐시 모두 무효화
 */
public void invalidateReservationCache(Long restaurantId, String date) {
    // 해당 날짜의 모든 캐시 삭제
    String pattern = String.format("reservation:cache:%d:*:%s*", restaurantId, date);
    Set<String> keys = redisTemplate.keys(pattern);
    
    if (keys != null && !keys.isEmpty()) {
        redisTemplate.delete(keys);
        log.info("캐시 무효화: {}개 키 삭제", keys.size());
    }
}
```

### 3. Redis 파이프라이닝

**문제:**
```java
// 테이블 4개 조회 → Redis 요청 4번 = 왕복 4번
for (RestaurantTableDto table : tables) {
    TableSelectionInfo info = redisTableSelectionService.getTableSelection(key);
}
```

**개선:**
```java
/**
 * 여러 키를 한 번에 조회 (파이프라이닝)
 */
public List<TableSelectionInfo> getTableSelectionsBatch(List<String> selectionKeys) {
    List<Object> results = redisTemplate.executePipelined((RedisCallback<Object>) connection -> {
        for (String key : selectionKeys) {
            connection.get((TABLE_SELECTION_PREFIX + key).getBytes());
        }
        return null;
    });
    
    // 결과를 TableSelectionInfo로 변환
    return results.stream()
        .map(obj -> obj instanceof TableSelectionInfo ? (TableSelectionInfo) obj : null)
        .collect(Collectors.toList());
}
```

**효과:**
```
Before: 테이블 4개 → 왕복 4번 (약 4-8ms)
After:  테이블 4개 → 왕복 1번 (약 1-2ms)
```

### 4. Connection Pool 튜닝

**application.properties:**
```properties
# 연결 풀 크기 (동시 접속자 수에 맞게 조정)
spring.data.redis.lettuce.pool.max-active=20    # 최대 활성 연결
spring.data.redis.lettuce.pool.max-idle=20      # 최대 유휴 연결
spring.data.redis.lettuce.pool.min-idle=5       # 최소 유휴 연결

# 타임아웃
spring.data.redis.timeout=3000ms                # 명령 타임아웃
spring.data.redis.lettuce.shutdown-timeout=100ms

# 클러스터 환경
spring.data.redis.cluster.nodes=node1:6379,node2:6379,node3:6379
spring.data.redis.cluster.max-redirects=3
```

**권장 설정 (동시 접속자 기준):**
```
100명 이하:  max-active=10, max-idle=10, min-idle=2
500명 이하:  max-active=20, max-idle=20, min-idle=5
1000명 이하: max-active=50, max-idle=50, min-idle=10
```

### 5. Redis 메모리 정책

**redis.conf 설정:**
```conf
# 메모리 제한
maxmemory 512mb

# 메모리 정책 (TTL 있는 키만 삭제)
maxmemory-policy volatile-lru

# 또는 모든 키에서 LRU 방식으로 삭제
maxmemory-policy allkeys-lru

# 샘플링 개수
maxmemory-samples 5
```

**정책 비교:**
```
volatile-lru:  TTL 있는 키만 LRU 삭제 (권장)
allkeys-lru:   모든 키에서 LRU 삭제
volatile-ttl:  TTL 짧은 것부터 삭제
noeviction:    메모리 가득 차면 에러 (캐시용 비추천)
```

### 6. 모니터링 지표

#### 체크해야 할 지표
```bash
# 1. 캐시 히트율
redis-cli info stats
# keyspace_hits / (keyspace_hits + keyspace_misses) > 0.8 목표

# 2. 메모리 사용률
redis-cli info memory
# used_memory / maxmemory < 0.8 유지

# 3. 연결 수
redis-cli info clients
# connected_clients < max_clients

# 4. 명령 처리 속도
redis-cli info stats
# instantaneous_ops_per_sec 확인
```

#### Spring Boot Actuator 연동
```properties
# build.gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'

# application.properties
management.endpoints.web.exposure.include=health,metrics,prometheus
management.endpoint.health.show-details=always
management.metrics.export.prometheus.enabled=true
```

**확인:**
```bash
# Redis 헬스체크
curl http://localhost:8002/actuator/health

# Redis 메트릭
curl http://localhost:8002/actuator/metrics/cache.size
curl http://localhost:8002/actuator/metrics/cache.gets
```

---

### 고가용성 구성 (선택)

#### Redis Sentinel (자동 장애조치)
```bash
# Sentinel 설정
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 10000
```

#### Redis Cluster (분산)
```bash
# 3개 마스터 + 3개 복제본
redis-cli --cluster create \
  192.168.1.10:6379 192.168.1.11:6379 192.168.1.12:6379 \
  192.168.1.13:6379 192.168.1.14:6379 192.168.1.15:6379 \
  --cluster-replicas 1
```


