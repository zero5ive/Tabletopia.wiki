# RESTful API 설계 가이드

## 📋 목차
- [REST API 기본 원칙](#rest-api-기본-원칙)
- [URL 설계 규칙](#url-설계-규칙)
- [HTTP 메서드 사용법](#http-메서드-사용법)
- [응답 형식 및 상태 코드](#응답-형식-및-상태-코드)
- [에러 처리](#에러-처리)
- [인증 및 보안](#인증-및-보안)
- [API 문서화](#api-문서화)

---

## REST API 기본 원칙

### REST(Representational State Transfer)란?
웹의 기존 기술과 HTTP 프로토콜을 그대로 활용하여 웹의 장점을 최대한 활용할 수 있는 아키텍처

### REST의 6가지 원칙
1. **무상태성 (Stateless)**: 각 요청은 독립적이며 서버는 클라이언트 상태를 저장하지 않음
2. **캐시 가능 (Cacheable)**: 응답은 캐시 가능해야 함
3. **계층화 (Layered System)**: 클라이언트는 서버의 계층 구조를 알 필요 없음
4. **인터페이스 일관성**: 일관된 인터페이스로 시스템 간 상호작용
5. **클라이언트-서버 구조**: 역할이 명확히 분리됨
6. **온디맨드 코드 (선택사항)**: 서버가 클라이언트에게 실행 코드를 전송할 수 있음

---

## URL 설계 규칙

### 기본 원칙
```
https://api.example.com/{version}/{resource}/{resource-id}/{sub-resource}
```

### URL 설계 규칙

#### 올바른 예시
```bash
# 리소스는 복수형 명사 사용
GET /api/v1/users
GET /api/v1/users/123
GET /api/v1/users/123/orders

# 계층 관계 표현
GET /api/v1/users/123/orders/456
GET /api/v1/categories/electronics/products

# 필터링, 정렬, 페이징은 쿼리 파라미터 사용
GET /api/v1/users?role=admin&sort=created_at&limit=20&offset=0
GET /api/v1/products?category=electronics&min_price=100&max_price=500
```

#### 잘못된 예시
```bash
# 동사 사용 금지
GET /api/v1/getUsers        (X)
GET /api/v1/createUser      (X)
POST /api/v1/users          (X)

# 단수형 사용 금지  
GET /api/v1/user            (X)
GET /api/v1/users           (O)

# 언더스코어 대신 하이픈 사용
GET /api/v1/user_orders     (X)
GET /api/v1/user-orders     (O)

# 파일 확장자 포함 금지
GET /api/v1/users.json      (X)
GET /api/v1/users           (O - Accept 헤더로 처리)
```

### URL 명명 규칙
- **복수형 명사** 사용: `/users`, `/products`, `/orders`
- **소문자** 사용: `/users` (not `/Users`)
- **하이픈(-)** 사용: `/user-profiles` (not `/user_profiles`)
- **동사 금지**: `/getUsers` X, `/users` O

---

## HTTP 메서드 사용법

### 주요 HTTP 메서드

| 메서드 | 용도 | 예시 | 응답 |
|--------|------|------|------|
| **GET** | 리소스 조회 | `GET /users/123` | 200 (리소스), 404 (없음) |
| **POST** | 리소스 생성 | `POST /users` | 201 (생성됨), 400 (잘못된 요청) |
| **PUT** | 리소스 전체 수정 | `PUT /users/123` | 200 (수정됨), 204 (내용 없음) |
| **PATCH** | 리소스 부분 수정 | `PATCH /users/123` | 200 (수정됨), 204 (내용 없음) |
| **DELETE** | 리소스 삭제 | `DELETE /users/123` | 204 (삭제됨), 404 (없음) |

### 사용 예시

#### 사용자 관리 API
```bash
# 사용자 목록 조회
GET /api/v1/users
GET /api/v1/users?role=admin&limit=10

# 특정 사용자 조회
GET /api/v1/users/123

# 사용자 생성
POST /api/v1/users
Content-Type: application/json
{
  "name": "김예진",
  "email": "yejin@example.com",
  "role": "user"
}

# 사용자 전체 정보 수정
PUT /api/v1/users/123
Content-Type: application/json
{
  "name": "김예진",
  "email": "yejin.kim@example.com",
  "role": "admin"
}

# 사용자 부분 정보 수정 (이메일만 변경)
PATCH /api/v1/users/123
Content-Type: application/json
{
  "email": "newemail@example.com"
}

# 사용자 삭제
DELETE /api/v1/users/123
```

#### 중첩 리소스 예시
```bash
# 특정 사용자의 주문 목록
GET /api/v1/users/123/orders

# 특정 사용자의 특정 주문
GET /api/v1/users/123/orders/456

# 사용자의 새 주문 생성
POST /api/v1/users/123/orders
Content-Type: application/json
{
  "product_id": 789,
  "quantity": 2
}
```

---

## 응답 형식 및 상태 코드

### JSON 응답 형식

#### 성공 응답 형식 <- 이렇게 바꿀까 싶음
```json
{
    "success": true,
    "message": "로그인 성공",
    "data": {
        "memberId": 1,
        "name": "김철수",
        "email": "test@test.com"
    }
}
```

#### 목록 응답 형식 (페이징 포함)
```json
{
  "success": true,
  "data": [
    {
      "id": 123,
      "name": "김예진",
      "email": "yejin@example.com"
    },
    {
      "id": 124,
      "name": "성유진",
      "email": "yujin@example.com"
    }
  ],
  "pagination": {
    "current_page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8
  },
  "meta": {
    "timestamp": "2025-09-14T10:30:00Z",
    "version": "1.0"
  }
}
```

### HTTP 상태 코드

#### 성공 응답 (2xx)
| 코드 | 메시지 | 용도 | 사용 예시 |
|------|--------|------|-----------|
| **200** | OK | 요청 성공 | GET, PUT, PATCH 성공 |
| **201** | Created | 리소스 생성 성공 | POST로 새 리소스 생성 |
| **204** | No Content | 성공했지만 반환할 내용 없음 | DELETE 성공, PUT 성공 |

#### 클라이언트 오류 (4xx)
| 코드 | 메시지 | 용도 | 사용 예시 |
|------|--------|------|-----------|
| **400** | Bad Request | 잘못된 요청 | 필수 필드 누락, 잘못된 형식 |
| **401** | Unauthorized | 인증 필요 | 로그인하지 않은 상태 |
| **403** | Forbidden | 권한 없음 | 관리자만 접근 가능한 리소스 |
| **404** | Not Found | 리소스 없음 | 존재하지 않는 사용자 조회 |
| **409** | Conflict | 충돌 | 이메일 중복 등 |
| **422** | Unprocessable Entity | 유효성 검사 실패 | 데이터 형식은 맞지만 비즈니스 규칙 위반 |
| **429** | Too Many Requests | 요청 한도 초과 | Rate Limiting |

#### 서버 오류 (5xx)
| 코드 | 메시지 | 용도 | 사용 예시 |
|------|--------|------|-----------|
| **500** | Internal Server Error | 서버 내부 오류 | 예상치 못한 서버 에러 |
| **502** | Bad Gateway | 게이트웨이 오류 | 외부 API 연동 실패 |
| **503** | Service Unavailable | 서비스 일시 중단 | 유지보수 중 |

---

## 에러 처리

### 에러 응답 형식 (<- 검수 완료)
```json
{
    "success": false,
    "message": "비밀번호는 8자 이상이어야 합니다",
    "errorCode": "VALIDATION_FAILED",
    "timestamp": "2025-09-19T10:30:00"
}
```

### 에러 코드 체계
```bash
# 사용자 관련 에러
USER_NOT_FOUND          # 사용자를 찾을 수 없음
USER_ALREADY_EXISTS     # 이미 존재하는 사용자
INVALID_CREDENTIALS     # 잘못된 인증 정보

# 권한 관련 에러  
UNAUTHORIZED            # 인증 필요
FORBIDDEN               # 권한 없음
TOKEN_EXPIRED           # 토큰 만료

# 유효성 검사 에러
VALIDATION_ERROR        # 유효성 검사 실패
MISSING_REQUIRED_FIELD  # 필수 필드 누락
INVALID_FORMAT          # 잘못된 형식

# 비즈니스 로직 에러
INSUFFICIENT_BALANCE    # 잔액 부족
OUT_OF_STOCK            # 재고 부족
DUPLICATE_ORDER         # 중복 주문
```

### 에러 응답 예시
```bash
# 400 Bad Request
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "입력 데이터 검증에 실패했습니다.",
    "details": [
      {
        "field": "email",
        "message": "이메일은 필수 입력 항목입니다."
      }
    ]
  }
}

# 404 Not Found
{
  "success": false,
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "요청한 사용자를 찾을 수 없습니다.",
    "details": {
      "user_id": 123
    }
  }
}

# 409 Conflict
{
  "success": false,
  "error": {
    "code": "USER_ALREADY_EXISTS",
    "message": "이미 등록된 이메일입니다.",
    "details": {
      "email": "user@example.com"
    }
  }
}
```

---

## 인증 및 보안

### JWT 토큰 인증
```bash
# 로그인 (토큰 발급)
POST /api/v1/auth/login
Content-Type: application/json
{
  "email": "user@example.com",
  "password": "password123"
}

# 응답
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 3600
  }
}

# API 요청 시 토큰 사용
GET /api/v1/users/me
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### API 키 인증 (선택사항)
```bash
# Header 방식
GET /api/v1/users
X-API-Key: your-api-key-here

# Query Parameter 방식 (권장하지 않음)
GET /api/v1/users?api_key=your-api-key-here
```

### CORS 설정
```javascript
// Express.js 예시
app.use(cors({
  origin: ['http://localhost:3000', 'https://yourdomain.com'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

---

## API 문서화

### API 문서에 포함할 내용
1. **개요**: API의 목적과 기본 정보
2. **인증 방법**: 토큰 사용법, API 키 등
3. **Base URL**: `https://api.example.com/v1`
4. **에러 코드**: 전체 에러 코드 목록
5. **각 엔드포인트별 상세 정보**

### 엔드포인트 문서 템플릿
```markdown
### GET /users/{id}

사용자 정보를 조회합니다.

#### URL Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | 사용자 ID |

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include | string | No | 포함할 관련 데이터 (orders, profile) |

#### Request Headers
| Header | Required | Description |
|--------|----------|-------------|
| Authorization | Yes | Bearer {token} |

#### Response Example (200 OK)
```json
{
  "success": true,
  "data": {
    "id": 123,
    "name": "김예진",
    "email": "yejin@example.com",
    "created_at": "2025-09-14T10:30:00Z"
  }
}
```

#### Error Responses
| Status Code | Description |
|-------------|-------------|
| 401 | Unauthorized |
| 404 | User not found |
| 500 | Internal server error |
```

### Swagger/OpenAPI 사용 (권장)
```yaml
# swagger.yml 예시
openapi: 3.0.0
info:
  title: Tabletopia API
  version: 1.0.0
  description: Tabletopia 프로젝트 REST API

paths:
  /users/{id}:
    get:
      summary: 사용자 정보 조회
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 사용자 정보
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
```

---

## 우리 프로젝트 적용 예시

### Tabletopia API 구조 예시
```bash
# 사용자 관리
GET    /api/v1/users              # 사용자 목록
POST   /api/v1/users              # 사용자 생성 (회원가입)
GET    /api/v1/users/{id}         # 사용자 정보 조회
PUT    /api/v1/users/{id}         # 사용자 정보 수정
DELETE /api/v1/users/{id}         # 사용자 삭제

# 인증
POST   /api/v1/auth/login         # 로그인
POST   /api/v1/auth/logout        # 로그아웃
POST   /api/v1/auth/refresh       # 토큰 갱신

# 예약 관리
GET    /api/v1/reservations       # 예약 목록
POST   /api/v1/reservations       # 새 예약 생성
GET    /api/v1/reservations/{id}  # 예약 상세 정보
PUT    /api/v1/reservations/{id}  # 예약 수정
DELETE /api/v1/reservations/{id}  # 예약 취소

# 사용자별 예약 목록
GET    /api/v1/users/{id}/reservations

# 리뷰 관리
GET    /api/v1/reviews            # 리뷰 목록
POST   /api/v1/reviews            # 리뷰 작성
GET    /api/v1/reviews/{id}       # 리뷰 상세
PUT    /api/v1/reviews/{id}       # 리뷰 수정
DELETE /api/v1/reviews/{id}       # 리뷰 삭제
```

### 프로젝트별 커스텀 규칙
```bash
# 프로젝트 고유 규칙이 있다면 여기에 추가
# 예: 특정 비즈니스 로직에 따른 URL 패턴
# 예: 특정 응답 형식 등
```


기본 원칙
1. 명사 사용, 동사 금지
✅ GET /members        (회원 목록)
❌ GET /getMembers

✅ POST /members       (회원 생성)  
❌ POST /createMember
2. 복수형 사용
✅ /members, /orders, /products
❌ /member, /order, /product
3. 소문자와 하이픈 사용
✅ /order-items
❌ /orderItems, /Order_Items
HTTP 메서드별 패턴
GET    /members           // 전체 회원 목록
GET    /members/{id}      // 특정 회원 조회
POST   /members           // 회원 생성
PUT    /members/{id}      // 회원 전체 수정
PATCH  /members/{id}      // 회원 일부 수정
DELETE /members/{id}      // 회원 삭제
중첩 리소스
GET    /members/{id}/orders           // 특정 회원의 주문 목록
GET    /members/{id}/orders/{orderId} // 특정 회원의 특정 주문
POST   /members/{id}/orders           // 특정 회원에게 주문 생성
필터링과 검색
GET /members?status=active           // 상태별 필터
GET /members?page=1&size=10         // 페이징
GET /members?search=김철수           // 검색
GET /members?sort=createdAt&order=desc // 정렬
특별한 액션이 필요한 경우
1. 컨트롤러 패턴 (동사 허용)
POST /members/{id}/activate    // 회원 활성화
POST /members/{id}/deactivate  // 회원 비활성화
POST /orders/{id}/cancel       // 주문 취소
2. 상태 변경
PATCH /members/{id}
{
  "status": "active"
}
실제 예시
# 인증
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh

# 회원
GET    /members              // 회원 목록
POST   /members              // 회원가입  
GET    /members/me           // 내 정보
GET    /members/{id}         // 특정 회원
PUT    /members/{id}         // 회원 정보 수정
DELETE /members/{id}         // 회원 탈퇴

# 게시글
GET    /posts                // 게시글 목록
POST   /posts                // 게시글 작성
GET    /posts/{id}           // 게시글 상세
PUT    /posts/{id}           // 게시글 수정
DELETE /posts/{id}           // 게시글 삭제

# 댓글 (중첩 리소스)
GET    /posts/{id}/comments     // 특정 게시글의 댓글 목록
POST   /posts/{id}/comments     // 댓글 작성
DELETE /comments/{commentId}    // 댓글 삭제 (독립적)
피해야 할 것들
❌ /getAllMembers
❌ /member_list  
❌ /Members (대문자)
❌ /members/delete/{id} (DELETE 메서드 사용해야 함)
❌ /members/{id}/edit (GET /members/{id}로 조회 후 PUT으로 수정)

---

## REST API 체크리스트

### 설계 단계
- [ ] 리소스 식별 완료
- [ ] URL 패턴 일관성 확인
- [ ] HTTP 메서드 적절히 사용
- [ ] 상태 코드 정의 완료
- [ ] 에러 응답 형식 표준화

### 구현 단계
- [ ] 인증/권한 처리 구현
- [ ] 입력 유효성 검증
- [ ] 에러 처리 로직 구현
- [ ] 페이징 처리 (목록 API)
- [ ] CORS 설정

### 문서화 단계
- [ ] API 문서 작성 완료
- [ ] 예시 코드 포함
- [ ] 에러 코드 문서화
- [ ] 인증 방법 명시
- [ ] 버전 관리 정책 수립
