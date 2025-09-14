# DB 네이밍 컨벤션

## 📋 개요

이 문서는 **Tabletopia 프로젝트**에서 Spring Boot + JPA + MySQL 환경에서 사용하는 데이터베이스 네이밍 규칙을 정의합니다.

**목적:**
- 팀 내 일관된 데이터베이스 설계
- 코드 가독성 및 유지보수성 향상

**적용 범위:**
- 테이블명, 컬럼명, 인덱스명
- JPA 엔티티 매핑 규칙
- 외래키 및 제약조건 명명

## 📚 목차

- [1. 기본 원칙](#1-기본-원칙)
- [2. 테이블 네이밍](#2-테이블-네이밍)
- [3. 컬럼 네이밍](#3-컬럼-네이밍)
- [4. 인덱스 네이밍](#4-인덱스-네이밍)
- [5. JPA 매핑 설정](#5-jpa-매핑-설정)
- [6. 금지사항 및 주의사항](#6-금지사항-및-주의사항)

## 1. 기본 원칙

| 구분 | 규칙 | 설명 |
|------|------|------|
| **언어** | 영어 사용 | 모든 테이블명, 컬럼명은 영어로 작성 |
| **대소문자** | 소문자 + 언더스코어 | MySQL 대소문자 구분 이슈 방지 |
| **단수/복수** | 테이블명은 단수형 | user, order, product |
| **약어** | 가급적 피하기 | user_info (X) → user_profile (O) |

## 2. 테이블 네이밍

| 케이스 | 규칙 | 예시 | 비고 |
|--------|------|------|------|
| **일반 테이블** | 단수형 소문자 | `user`, `product`, `order` | JPA @Table(name = "user") |
| **중간 테이블 (M:N)** | 단수_단수 | `user_role`, `product_category` | 알파벳 순서로 배열 |
| **계층/상속** | 부모테이블명_구분자 | `payment_card`, `payment_bank` | |
<!-- | **로그/히스토리** | 원테이블명_log/history | `user_login_log`, `order_history` | | -->

## 3. 컬럼 네이밍

### 기본 컬럼
| 컬럼 타입 | 규칙 | 예시 | JPA 매핑 |
|-----------|------|------|---------|
| **Primary Key** | id | `id` | @Id @GeneratedValue |
| **Foreign Key** | 참조테이블_id | `user_id`, `product_id` | @JoinColumn(name = "user_id") |
| **일반 컬럼** | snake_case | `first_name`, `email_address` | @Column(name = "first_name") |

**일반 컬럼 네이밍 규칙:**
- 테이블명 prefix 사용하지 않음: `name` (O), `user_name` (X)
- 단, 의미가 모호한 경우는 명확한 이름 사용: `phone` → `phone_number`

### 시스템 컬럼
| 컬럼명 | 타입 | 설명 | JPA 어노테이션 |
|--------|------|------|----------------|
| `created_at` | TIMESTAMP | 자동으로 현재시간 입력 | @CreatedDate |
| `updated_at` | TIMESTAMP | 자동으로 수정일시 입력 | @LastModifiedDate |
| `created_by` | BIGINT | 생성자 ID 자동 입력 | @CreatedBy |
| `updated_by` | BIGINT | 수정자 ID 자동 입력| @LastModifiedBy |
| `is_deleted` | BOOLEAN | 논리삭제 여부 | @SQLDelete, @Where |

### 특수 목적 컬럼
| 목적 | 네이밍 패턴 | 예시 | 설명 |
|------|-------------|------|------|
| **상태값** | state | `restaurant_state` | OPEN, CLOSED 등 |
| **플래그** | is_xxx | `is_active`, `is_verified`, `is_public` | Boolean(true/false) 값 |
| **카운터** | xxx_count | `view_count`, `like_count` ||
| **날짜** | xxx_date, xxx_at | `birth_date`, `expired_at` | 날짜만: date, 날짜+시간: at |
| **TEXT** | xxx_info | `config_info` | 설명성 텍스트 |

## 4. 인덱스 네이밍

| 인덱스 타입 | 패턴 | 예시 |
|-------------|------|------|
| **Primary Key** | pk_테이블명 | `pk_users` |
| **Foreign Key** | fk_테이블명_참조테이블명 | `fk_orders_users` |
| **Unique** | uk_테이블명_컬럼명 | `uk_users_email` |
| **일반 Index** | idx_테이블명_컬럼명 | `idx_users_created_at` |
| **복합 Index** | idx_테이블명_컬럼1_컬럼2 | `idx_orders_user_id_status` |

## 5. JPA 매핑 설정

### application.properties
```properties
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.CamelCaseToUnderscoresNamingStrategy
# CamelCase 필드명을 snake_case 컬럼명으로 자동 변환
# implicit-strategy는 생략: 명시적 테이블/컬럼명을 대부분 사용하므로 필요하지 않음
```
CamelCase로 작성된 필드명을 자동으로 snake_case로 변경

## 6. 금지사항 및 주의사항

| 분류 | 금지사항 | 이유 |
|------|----------|------|
| **MySQL 예약어** | order, group, key, index, table 등 | 쿼리 오류 발생 |
| **특수문자** | 공백, 하이픈(-), 한글 | 호환성 문제 |
| **중복 의미** | user_name_name | 의미 중복 |
| **너무 긴 이름** | 30자 초과 | 가독성 저하 |
| **약어 남용** | usr, prod, ord | 의미 파악 어려움 |

---
**작성자:** 김예진
<!-- 마지막 수정자: (수정 시 주석 해제) -->
**마지막 업데이트:** 2025-09-12