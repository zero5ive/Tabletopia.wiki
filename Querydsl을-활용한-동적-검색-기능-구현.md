<html>
<body>
<!--StartFragment--><html><head></head><body><p>네! GitHub Wiki용으로 전문적이고 자세하게 작성해드리겠습니다! 📝</p>
<hr>
<h1>Querydsl을 활용한 동적 검색 기능 구현</h1>
<h2>📌 목차</h2>
<ol>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EA%B8%B0%EC%88%A0-%EC%84%A0%ED%83%9D-%EB%B0%B0%EA%B2%BD">기술 선택 배경</a></li>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EA%B8%B0%EC%88%A0-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0">기술 비교 및 선택 이유</a></li>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EA%B5%AC%ED%98%84-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">구현 아키텍처</a></li>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EC%83%81%EC%84%B8-%EA%B5%AC%ED%98%84-%EB%82%B4%EC%9A%A9">상세 구현 내용</a></li>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94">성능 최적화</a></li>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85">트러블슈팅</a></li>
<li><a href="https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%ED%96%A5%ED%9B%84-%EA%B0%9C%EC%84%A0-%EB%B0%A9%ED%96%A5">향후 개선 방향</a></li>
</ol>
<hr>
<h2>기술 선택 배경</h2>
<h3>프로젝트 요구사항</h3>
<p>Tabletopia 프로젝트에서 레스토랑 검색 기능은 다음과 같은 요구사항을 가지고 있었습니다:</p>
<ul>
<li><strong>다양한 검색 조건 조합</strong>: 레스토랑 이름, 카테고리, 지역코드 등 여러 조건을 자유롭게 조합하여 검색</li>
<li><strong>동적 쿼리 생성</strong>: 사용자가 입력한 조건만으로 쿼리를 생성 (null인 조건은 무시)</li>
<li><strong>페이징 처리</strong>: 대량의 검색 결과를 효율적으로 처리</li>
<li><strong>성능</strong>: N+1 문제 방지 및 최적화된 쿼리 실행</li>
<li><strong>유지보수성</strong>: 가독성 높고 확장 가능한 코드 구조</li>
</ul>
<h3>문제 상황</h3>
<p>초기에는 Spring Data JPA의 메서드 쿼리를 사용했지만, 다음과 같은 한계에 부딪혔습니다:</p>
<pre><code class="language-java">// 메서드 쿼리의 한계 - 조합 폭발 문제
Page&lt;Restaurant&gt; findByName(String name, Pageable pageable);
Page&lt;Restaurant&gt; findByCategory(RestaurantCategory category, Pageable pageable);
Page&lt;Restaurant&gt; findByNameAndCategory(String name, RestaurantCategory category, Pageable pageable);
Page&lt;Restaurant&gt; findByNameAndCategoryAndRegionCode(String name, RestaurantCategory category, String regionCode, Pageable pageable);
// ... 무한히 증가하는 메서드들
</code></pre>
<p><strong>문제점:</strong></p>
<ul>
<li>검색 조건의 조합마다 새로운 메서드 필요 (2^n 개의 메서드 생성)</li>
<li>동적 쿼리 생성 불가능</li>
<li>코드 중복 및 유지보수 어려움</li>
</ul>
<hr>
<h2>기술 비교 및 선택 이유</h2>
<h3>동적 쿼리 구현 방법 비교</h3>

기술 | 장점 | 단점 | 적합성
-- | -- | -- | --
Method Query | - 간단한 쿼리에 적합<br>- 별도 설정 불필요 | - 복잡한 동적 쿼리 불가<br>- 조합 폭발 문제 | ❌ 부적합
@Query (JPQL) | - SQL과 유사한 문법<br>- 간단한 동적 쿼리 가능 | - 문자열 기반 (컴파일 타임 체크 불가)<br>- 복잡한 동적 쿼리 시 가독성 저하 | ⚠️ 제한적
Criteria API | - JPA 표준 API<br>- 타입 안정성 | - 복잡하고 장황한 코드<br>- 가독성 매우 낮음 | ⚠️ 제한적
Querydsl | - 타입 안정성 보장<br>- SQL과 유사한 직관적 문법<br>- 동적 쿼리에 최적화<br>- 높은 가독성 | - 초기 설정 필요<br>- 학습 곡선 존재 | ✅ 최적
MyBatis | - SQL 직접 작성<br>- 복잡한 쿼리 작성 용이 | - JPA 생태계와 별개<br>- ORM 장점 활용 불가 | ❌ 부적합


<h3>Querydsl 선택 이유</h3>
<h4>1. <strong>타입 안정성 (Type Safety)</strong></h4>
<pre><code class="language-java">// ❌ JPQL: 런타임에만 오류 발견
@Query("SELECT r FROM Restaurant r WHERE r.namee = :name")  // 오타!
List&lt;Restaurant&gt; findByName(@Param("name") String name);

// ✅ Querydsl: 컴파일 타임에 오류 발견
queryFactory
    .selectFrom(restaurant)
    .where(restaurant.namee.eq(name))  // 컴파일 에러! 즉시 발견
    .fetch();
</code></pre>
<h4>2. <strong>직관적인 동적 쿼리 작성</strong></h4>
<pre><code class="language-java">// Querydsl: null 조건 자동 무시
BooleanExpression nameCondition = name != null ? restaurant.name.contains(name) : null;
BooleanExpression categoryCondition = categoryId != null ? restaurant.category.id.eq(categoryId) : null;

queryFactory
    .selectFrom(restaurant)
    .where(nameCondition, categoryCondition)  // null은 자동으로 무시됨
    .fetch();
</code></pre>
<h4>3. <strong>가독성과 유지보수성</strong></h4>
<pre><code class="language-java">// SQL과 거의 동일한 구조로 직관적
List&lt;Restaurant&gt; result = queryFactory
    .selectFrom(restaurant)
    .leftJoin(restaurant.category, restaurantCategory).fetchJoin()
    .where(
        nameContains(searchCondition.getName()),
        categoryIdEq(searchCondition.getCategoryId()),
        regionCodeEq(searchCondition.getRegionCode()),
        isNotDeleted()
    )
    .offset(pageable.getOffset())
    .limit(pageable.getPageSize())
    .orderBy(restaurant.id.desc())
    .fetch();
</code></pre>
<h4>4. <strong>성능 최적화 용이</strong></h4>
<pre><code class="language-java">// 카운트 쿼리 최적화 (필요한 경우에만 실행)
JPAQuery&lt;Long&gt; countQuery = queryFactory
    .select(restaurant.count())
    .from(restaurant)
    .where(/* 동일 조건 */);

return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
// 마지막 페이지이거나 페이지 크기보다 작으면 카운트 쿼리 생략
</code></pre>
<hr>
<h2>구현 아키텍처</h2>
<h3>전체 구조</h3>
<pre><code>┌─────────────────────────────────────────────────────────┐
│                    Client (React)                        │
│  GET /api/restaurants/search?name=맛집&amp;categoryId=1     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              RestaurantController                        │
│  - 요청 파라미터 → SearchCondition DTO 변환             │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              RestaurantService                           │
│  - 비즈니스 로직 처리                                    │
│  - Entity → DTO 변환                                     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│         RestaurantRepository (Interface)                 │
│  - Spring Data JPA 기본 CRUD                            │
│  - RestaurantCustomRepository 상속                       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│      RestaurantRepositoryImpl (Implementation)           │
│  - Querydsl 동적 쿼리 실제 구현                          │
│  - JPAQueryFactory 사용                                  │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   Database (MySQL)                       │
└─────────────────────────────────────────────────────────┘
</code></pre>
<h3>패키지 구조</h3>
<pre><code>com.tabletopia.restaurantservice
├─ config
│  └─ QuerydslConfig.java                    // JPAQueryFactory 빈 등록
├─ domain.restaurant
│  ├─ controller
│  │  └─ RestaurantController.java           // REST API 엔드포인트
│  ├─ dto
│  │  ├─ SearchCondition.java                // 검색 조건 DTO
│  │  └─ RestaurantSearchResponse.java       // 검색 결과 DTO
│  ├─ entity
│  │  ├─ Restaurant.java                     // Entity
│  │  └─ QRestaurant.java                    // Querydsl Q타입 (자동 생성)
│  ├─ repository
│  │  ├─ RestaurantRepository.java           // 메인 Repository
│  │  ├─ RestaurantCustomRepository.java     // 커스텀 인터페이스
│  │  └─ RestaurantRepositoryImpl.java       // Querydsl 구현체
│  └─ service
│     └─ RestaurantService.java              // 비즈니스 로직
</code></pre>
<hr>
<h2>상세 구현 내용</h2>
<h3>1. Querydsl 설정</h3>
<h4>1.1 의존성 추가 (<code>build.gradle</code>)</h4>
<pre><code class="language-gradle">dependencies {
    // Spring Boot 기본
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Querydsl (Spring Boot 3.x 기준)
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    annotationProcessor "com.querydsl:querydsl-apt:5.0.0:jakarta"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api"
    
    // Database
    runtimeOnly 'com.mysql:mysql-connector-j'
}

// Q타입 생성 디렉토리 설정
def querydslDir = "src/main/generated"

sourceSets {
    main.java.srcDirs += [ querydslDir ]
}

tasks.withType(JavaCompile) {
    options.generatedSourceOutputDirectory = file(querydslDir)
}

clean {
    delete file(querydslDir)
}
</code></pre>
<h4>1.2 JPAQueryFactory 빈 등록 (<code>QuerydslConfig.java</code>)</h4>
<pre><code class="language-java">package com.tabletopia.restaurantservice.config;

import com.querydsl.jpa.impl.JPAQueryFactory;
import jakarta.persistence.EntityManager;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * Querydsl 설정
 * JPAQueryFactory를 Spring Bean으로 등록
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Configuration
@RequiredArgsConstructor
public class QuerydslConfig {
    
    private final EntityManager entityManager;
    
    /**
     * JPAQueryFactory 빈 등록
     * Querydsl 쿼리 작성 시 사용
     * 
     * @return JPAQueryFactory 인스턴스
     */
    @Bean
    public JPAQueryFactory jpaQueryFactory() {
        return new JPAQueryFactory(entityManager);
    }
}
</code></pre>
<p><strong>설계 의도:</strong></p>
<ul>
<li><code>EntityManager</code>는 JPA에서 제공하는 영속성 컨텍스트 관리자</li>
<li><code>JPAQueryFactory</code>는 Querydsl 쿼리를 생성하는 팩토리 클래스</li>
<li>Spring Bean으로 등록하여 Repository에서 주입받아 사용</li>
</ul>
<hr>
<h3>2. DTO 설계</h3>
<h4>2.1 검색 조건 DTO (<code>SearchCondition.java</code>)</h4>
<pre><code class="language-java">package com.tabletopia.restaurantservice.domain.restaurant.dto;

import lombok.Getter;
import lombok.Setter;

/**
 * 레스토랑 검색 조건 DTO
 * 동적 쿼리를 위한 검색 파라미터 클래스
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Getter
@Setter
public class SearchCondition {
    
    private String name;           // 레스토랑 이름 (LIKE 검색)
    private Long categoryId;       // 카테고리 ID (정확히 일치)
    private String regionCode;     // 지역 코드 (정확히 일치)
    
    // 페이징용
    private Integer page = 0;      // 기본 0페이지
    private Integer size = 10;     // 기본 10개씩
}
</code></pre>
<p><strong>설계 의도:</strong></p>
<ul>
<li><code>@Setter</code> 사용: Controller에서 <code>@ModelAttribute</code>로 자동 바인딩</li>
<li>모든 필드 Optional: null 값 허용으로 동적 쿼리 구성</li>
<li>기본값 설정: page와 size에 기본값 제공으로 사용 편의성 향상</li>
</ul>
<h4>2.2 검색 결과 DTO (<code>RestaurantSearchResponse.java</code>)</h4>
<pre><code class="language-java">package com.tabletopia.restaurantservice.domain.restaurant.dto;

import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import java.util.List;
import java.util.stream.Collectors;
import lombok.Builder;
import lombok.Getter;

/**
 * 레스토랑 검색 결과 응답 DTO
 * 검색 목록 화면에 필요한 최소한의 정보만 포함
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Getter
@Builder
public class RestaurantSearchResponse {
    
    private Long id;
    private String name;
    private String address;
    private String categoryName;           // 카테고리 이름만
    private String regionCode;
    private Double averageRating;          // 평균 평점
    private Integer reviewCount;           // 리뷰 개수
    private String mainImageUrl;           // 대표 이미지 1개만
    private List&lt;String&gt; facilityNames;    // 시설명만 (간단히)
    private String todayOpeningHours;      // 오늘 영업시간만
    
    /**
     * Entity → DTO 변환 (정적 팩토리 메서드)
     * 
     * @param restaurant 레스토랑 엔티티
     * @return 검색 결과 DTO
     */
    public static RestaurantSearchResponse from(Restaurant restaurant) {
        return RestaurantSearchResponse.builder()
                .id(restaurant.getId())
                .name(restaurant.getName())
                .address(restaurant.getAddress())
                .categoryName(restaurant.getRestaurantCategory().getName())
                .regionCode(restaurant.getRegionCode())
                .averageRating(calculateAverageRating(restaurant))
                .reviewCount(restaurant.getReviews().size())
                .mainImageUrl(getMainImageUrl(restaurant))
                .facilityNames(getFacilityNames(restaurant))
                .todayOpeningHours(getTodayOpeningHours(restaurant))
                .build();
    }
    
    /**
     * 평균 평점 계산
     */
    private static Double calculateAverageRating(Restaurant restaurant) {
        if (restaurant.getReviews() == null || restaurant.getReviews().isEmpty()) {
            return 0.0;
        }
        return restaurant.getReviews().stream()
                .mapToInt(review -&gt; review.getRating())
                .average()
                .orElse(0.0);
    }
    
    /**
     * 대표 이미지 URL 가져오기
     */
    private static String getMainImageUrl(Restaurant restaurant) {
        if (restaurant.getRestaurantImages() == null || restaurant.getRestaurantImages().isEmpty()) {
            return null;
        }
        return restaurant.getRestaurantImages().stream()
                .filter(image -&gt; image.getIsMain())
                .findFirst()
                .map(image -&gt; image.getImageUrl())
                .orElse(restaurant.getRestaurantImages().get(0).getImageUrl());
    }
    
    /**
     * 시설명 리스트 추출 (최대 3개)
     */
    private static List&lt;String&gt; getFacilityNames(Restaurant restaurant) {
        if (restaurant.getRestaurantFacilities() == null) {
            return List.of();
        }
        return restaurant.getRestaurantFacilities().stream()
                .limit(3)
                .map(rf -&gt; rf.getFacility().getName())
                .collect(Collectors.toList());
    }
    
    /**
     * 오늘 영업시간 문자열로 반환
     * 예: "11:00-22:00" 또는 "휴무"
     */
    private static String getTodayOpeningHours(Restaurant restaurant) {
        int today = java.time.LocalDate.now().getDayOfWeek().getValue() % 7;
        
        if (restaurant.getOpeningHours() == null) {
            return "정보 없음";
        }
        
        return restaurant.getOpeningHours().stream()
                .filter(oh -&gt; oh.getDayOfWeek() == today)
                .findFirst()
                .map(oh -&gt; {
                    if (oh.getIsHoliday()) {
                        return "휴무";
                    }
                    return oh.getOpenTime() + "-" + oh.getCloseTime();
                })
                .orElse("정보 없음");
    }
}
</code></pre>
<p><strong>설계 의도:</strong></p>
<ul>
<li><strong>Entity 직접 노출 방지</strong>: 순환 참조 문제 및 불필요한 데이터 노출 방지</li>
<li><strong>화면에 필요한 데이터만 포함</strong>: 네트워크 트래픽 최소화</li>
<li><strong>정적 팩토리 메서드 패턴</strong>: <code>from()</code> 메서드로 명확한 변환 의도 표현</li>
<li><strong>비즈니스 로직 포함</strong>: 평균 평점, 오늘 영업시간 등 계산 로직을 DTO에 캡슐화</li>
</ul>
<hr>
<h3>3. Repository 구현</h3>
<h4>3.1 커스텀 인터페이스 (<code>RestaurantCustomRepository.java</code>)</h4>
<pre><code class="language-java">package com.tabletopia.restaurantservice.domain.restaurant.repository;

import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

/**
 * 레스토랑 커스텀 Repository 인터페이스
 * Querydsl을 사용한 동적 쿼리 메서드 정의
 * 
 * @author 김예진
 * @since 2025-10-15
 */
public interface RestaurantCustomRepository {
    
    /**
     * 동적 조건으로 레스토랑 검색 (페이징)
     * 
     * @param condition 검색 조건 (이름, 지역코드, 카테고리)
     * @param pageable 페이징 정보
     * @return 검색된 레스토랑 페이지
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    Page&lt;Restaurant&gt; searchRestaurants(SearchCondition condition, Pageable pageable);
}
</code></pre>
<p><strong>설계 의도:</strong></p>
<ul>
<li>인터페이스 분리 원칙: Spring Data JPA 기본 기능과 커스텀 기능 분리</li>
<li>확장성: 추가 동적 쿼리 메서드를 이 인터페이스에 선언</li>
</ul>
<h4>3.2 Querydsl 구현체 (<code>RestaurantRepositoryImpl.java</code>)</h4>
<pre><code class="language-java">package com.tabletopia.restaurantservice.domain.restaurant.repository;

import static com.tabletopia.restaurantservice.domain.restaurant.entity.QRestaurant.restaurant;
import static com.tabletopia.restaurantservice.domain.restaurantCategory.entity.QRestaurantCategory.restaurantCategory;

import com.querydsl.core.types.dsl.BooleanExpression;
import com.querydsl.jpa.impl.JPAQuery;
import com.querydsl.jpa.impl.JPAQueryFactory;
import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.support.PageableExecutionUtils;
import org.springframework.util.StringUtils;

/**
 * 레스토랑 커스텀 Repository 구현체
 * Querydsl을 활용한 동적 쿼리 구현
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@RequiredArgsConstructor
public class RestaurantRepositoryImpl implements RestaurantCustomRepository {
    
    private final JPAQueryFactory queryFactory;
    
    /**
     * 동적 조건으로 레스토랑 검색
     * null인 조건은 자동으로 무시됨
     * 
     * @param condition 검색 조건
     * @param pageable 페이징 정보
     * @return 페이징된 검색 결과
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    @Override
    public Page&lt;Restaurant&gt; searchRestaurants(SearchCondition condition, Pageable pageable) {
        
        // 메인 쿼리: 데이터 조회
        List&lt;Restaurant&gt; content = queryFactory
                .selectFrom(restaurant)
                .leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()  // N+1 방지
                .where(
                    nameContains(condition.getName()),
                    categoryIdEq(condition.getCategoryId()),
                    regionCodeEq(condition.getRegionCode()),
                    isNotDeleted()
                )
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .fetch();
        
        // 카운트 쿼리: 전체 개수 (페이징 최적화)
        JPAQuery&lt;Long&gt; countQuery = queryFactory
                .select(restaurant.count())
                .from(restaurant)
                .where(
                    nameContains(condition.getName()),
                    categoryIdEq(condition.getCategoryId()),
                    regionCodeEq(condition.getRegionCode()),
                    isNotDeleted()
                );
        
        // PageableExecutionUtils: 최적화된 카운트 쿼리 실행
        return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
    }
    
    //============ 동적 조건 생성 메서드 (private) ============//
    
    /**
     * 레스토랑 이름 LIKE 검색 조건
     * 
     * @param name 검색할 이름 (null이면 조건 무시)
     * @return BooleanExpression 또는 null
     */
    private BooleanExpression nameContains(String name) {
        return StringUtils.hasText(name) ? restaurant.name.containsIgnoreCase(name) : null;
    }
    
    /**
     * 카테고리 ID 정확히 일치 조건
     * 
     * @param categoryId 카테고리 ID (null이면 조건 무시)
     * @return BooleanExpression 또는 null
     */
    private BooleanExpression categoryIdEq(Long categoryId) {
        return categoryId != null ? restaurant.restaurantCategory.id.eq(categoryId) : null;
    }
    
    /**
     * 지역 코드 정확히 일치 조건
     * 
     * @param regionCode 지역 코드 (null이면 조건 무시)
     * @return BooleanExpression 또는 null
     */
    private BooleanExpression regionCodeEq(String regionCode) {
        return StringUtils.hasText(regionCode) ? restaurant.regionCode.eq(regionCode) : null;
    }
    
    /**
     * 삭제되지 않은 레스토랑 조건
     * 
     * @return BooleanExpression
     */
    private BooleanExpression isNotDeleted() {
        return restaurant.isDeleted.eq(false);
    }
}
</code></pre>
<p><strong>설계 의도 및 핵심 기법:</strong></p>
<ol>
<li>
<p><strong>BooleanExpression을 이용한 동적 조건 생성</strong></p>
<pre><code class="language-java">private BooleanExpression nameContains(String name) {
    return StringUtils.hasText(name) ? restaurant.name.containsIgnoreCase(name) : null;
}
</code></pre>
<ul>
<li>null 반환 시 where 절에서 자동으로 무시됨</li>
<li>조건을 메서드로 분리하여 재사용성 및 가독성 향상</li>
</ul>
</li>
<li>
<p><strong>Fetch Join을 통한 N+1 문제 해결</strong></p>
<pre><code class="language-java">.leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()
</code></pre>
<ul>
<li>레스토랑 조회 시 카테고리를 함께 조회 (1번의 쿼리)</li>
<li>Lazy Loading으로 인한 추가 쿼리 방지</li>
</ul>
</li>
<li>
<p><strong>PageableExecutionUtils를 이용한 카운트 쿼리 최적화</strong></p>
<pre><code class="language-java">return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
</code></pre>
<ul>
<li>마지막 페이지이거나 페이지 크기보다 작으면 카운트 쿼리를 실행하지 않음</li>
<li>불필요한 DB 호출 감소</li>
</ul>
</li>
<li>
<p><strong>네이밍 컨벤션</strong></p>
<ul>
<li><code>xxxEq</code>: Equal (정확히 일치)</li>
<li><code>xxxContains</code>: LIKE 검색</li>
<li><code>xxxGoe</code>: Greater or Equal (이상)</li>
<li><code>xxxLoe</code>: Less or Equal (이하)</li>
</ul>
</li>
</ol>
<h4>3.3 메인 Repository (<code>RestaurantRepository.java</code>)</h4>
<pre><code class="language-java">package com.tabletopia.restaurantservice.domain.restaurant.repository;

import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import org.springframework.data.jpa.repository.JpaRepository;

/**
 * 레스토랑 Repository
 * JpaRepository + Querydsl 커스텀 기능 통합
 * 
 * @author 김지민
 * @since 2025-10-09
 */
public interface RestaurantRepository 
        extends JpaRepository&lt;Restaurant, Long&gt;, RestaurantCustomRepository {
    
    // Spring Data JPA 기본 CRUD: save(), findById(), delete() 등
    // Querydsl 동적 검색: searchRestaurants()
}
</code></pre>
<p><strong>설계 의도:</strong></p>
<ul>
<li>다중 인터페이스 상속으로 기능 통합</li>
<li>Service 계층에서는 하나의 Repository만 주입받아 사용</li>
<li>Spring Data JPA가 자동으로 <code>RestaurantRepositoryImpl</code> 연결</li>
</ul>
<hr>
<h3>4. Service 계층</h3>
<pre><code class="language-java">package com.tabletopia.restaurantservice.domain.restaurant.service;

import com.tabletopia.restaurantservice.domain.restaurant.dto.RestaurantSearchResponse;
import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.repository.RestaurantRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * 레스토랑 서비스
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
@Slf4j
public class RestaurantService {
    
    private final RestaurantRepository restaurantRepository;
    
    /**
     * 레스토랑 동적 검색
     * 
     * @param condition 검색 조건
     * @return 검색 결과 DTO 페이지
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    public Page&lt;RestaurantSearchResponse&gt; searchRestaurants(SearchCondition condition) {
        log.debug("레스토랑 검색: name={}, categoryId={}, regionCode={}", 
                  condition.getName(), condition.getCategory
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>네! GitHub Wiki용으로 전문적이고 자세하게 작성해드리겠습니다! 📝

---

# Querydsl을 활용한 동적 검색 기능 구현

## 📌 목차
1. [[기술 선택 배경](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EA%B8%B0%EC%88%A0-%EC%84%A0%ED%83%9D-%EB%B0%B0%EA%B2%BD)](#기술-선택-배경)
2. [[기술 비교 및 선택 이유](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EA%B8%B0%EC%88%A0-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EC%84%A0%ED%83%9D-%EC%9D%B4%EC%9C%A0)](#기술-비교-및-선택-이유)
3. [[구현 아키텍처](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EA%B5%AC%ED%98%84-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](#구현-아키텍처)
4. [[상세 구현 내용](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EC%83%81%EC%84%B8-%EA%B5%AC%ED%98%84-%EB%82%B4%EC%9A%A9)](#상세-구현-내용)
5. [[성능 최적화](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)](#성능-최적화)
6. [[트러블슈팅](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](#트러블슈팅)
7. [[향후 개선 방향](https://claude.ai/chat/79da13e9-2a95-413b-a52c-eb06174408c1#%ED%96%A5%ED%9B%84-%EA%B0%9C%EC%84%A0-%EB%B0%A9%ED%96%A5)](#향후-개선-방향)

---

## 기술 선택 배경

### 프로젝트 요구사항
Tabletopia 프로젝트에서 레스토랑 검색 기능은 다음과 같은 요구사항을 가지고 있었습니다:

- **다양한 검색 조건 조합**: 레스토랑 이름, 카테고리, 지역코드 등 여러 조건을 자유롭게 조합하여 검색
- **동적 쿼리 생성**: 사용자가 입력한 조건만으로 쿼리를 생성 (null인 조건은 무시)
- **페이징 처리**: 대량의 검색 결과를 효율적으로 처리
- **성능**: N+1 문제 방지 및 최적화된 쿼리 실행
- **유지보수성**: 가독성 높고 확장 가능한 코드 구조

### 문제 상황
초기에는 Spring Data JPA의 메서드 쿼리를 사용했지만, 다음과 같은 한계에 부딪혔습니다:

```java
// 메서드 쿼리의 한계 - 조합 폭발 문제
Page<Restaurant> findByName(String name, Pageable pageable);
Page<Restaurant> findByCategory(RestaurantCategory category, Pageable pageable);
Page<Restaurant> findByNameAndCategory(String name, RestaurantCategory category, Pageable pageable);
Page<Restaurant> findByNameAndCategoryAndRegionCode(String name, RestaurantCategory category, String regionCode, Pageable pageable);
// ... 무한히 증가하는 메서드들
```

**문제점:**
- 검색 조건의 조합마다 새로운 메서드 필요 (2^n 개의 메서드 생성)
- 동적 쿼리 생성 불가능
- 코드 중복 및 유지보수 어려움

---

## 기술 비교 및 선택 이유

### 동적 쿼리 구현 방법 비교

| 기술 | 장점 | 단점 | 적합성 |
|------|------|------|--------|
| **Method Query** | - 간단한 쿼리에 적합<br>- 별도 설정 불필요 | - 복잡한 동적 쿼리 불가<br>- 조합 폭발 문제 | ❌ 부적합 |
| **@Query (JPQL)** | - SQL과 유사한 문법<br>- 간단한 동적 쿼리 가능 | - 문자열 기반 (컴파일 타임 체크 불가)<br>- 복잡한 동적 쿼리 시 가독성 저하 | ⚠️ 제한적 |
| **Criteria API** | - JPA 표준 API<br>- 타입 안정성 | - 복잡하고 장황한 코드<br>- 가독성 매우 낮음 | ⚠️ 제한적 |
| **Querydsl** | - 타입 안정성 보장<br>- SQL과 유사한 직관적 문법<br>- 동적 쿼리에 최적화<br>- 높은 가독성 | - 초기 설정 필요<br>- 학습 곡선 존재 | ✅ **최적** |
| **MyBatis** | - SQL 직접 작성<br>- 복잡한 쿼리 작성 용이 | - JPA 생태계와 별개<br>- ORM 장점 활용 불가 | ❌ 부적합 |

### Querydsl 선택 이유

#### 1. **타입 안정성 (Type Safety)**
```java
// ❌ JPQL: 런타임에만 오류 발견
@Query("SELECT r FROM Restaurant r WHERE r.namee = :name")  // 오타!
List<Restaurant> findByName(@Param("name") String name);

// ✅ Querydsl: 컴파일 타임에 오류 발견
queryFactory
    .selectFrom(restaurant)
    .where(restaurant.namee.eq(name))  // 컴파일 에러! 즉시 발견
    .fetch();
```

#### 2. **직관적인 동적 쿼리 작성**
```java
// Querydsl: null 조건 자동 무시
BooleanExpression nameCondition = name != null ? restaurant.name.contains(name) : null;
BooleanExpression categoryCondition = categoryId != null ? restaurant.category.id.eq(categoryId) : null;

queryFactory
    .selectFrom(restaurant)
    .where(nameCondition, categoryCondition)  // null은 자동으로 무시됨
    .fetch();
```

#### 3. **가독성과 유지보수성**
```java
// SQL과 거의 동일한 구조로 직관적
List<Restaurant> result = queryFactory
    .selectFrom(restaurant)
    .leftJoin(restaurant.category, restaurantCategory).fetchJoin()
    .where(
        nameContains(searchCondition.getName()),
        categoryIdEq(searchCondition.getCategoryId()),
        regionCodeEq(searchCondition.getRegionCode()),
        isNotDeleted()
    )
    .offset(pageable.getOffset())
    .limit(pageable.getPageSize())
    .orderBy(restaurant.id.desc())
    .fetch();
```

#### 4. **성능 최적화 용이**
```java
// 카운트 쿼리 최적화 (필요한 경우에만 실행)
JPAQuery<Long> countQuery = queryFactory
    .select(restaurant.count())
    .from(restaurant)
    .where(/* 동일 조건 */);

return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
// 마지막 페이지이거나 페이지 크기보다 작으면 카운트 쿼리 생략
```

---

## 구현 아키텍처

### 전체 구조
```
┌─────────────────────────────────────────────────────────┐
│                    Client (React)                        │
│  GET /api/restaurants/search?name=맛집&categoryId=1     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              RestaurantController                        │
│  - 요청 파라미터 → SearchCondition DTO 변환             │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              RestaurantService                           │
│  - 비즈니스 로직 처리                                    │
│  - Entity → DTO 변환                                     │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│         RestaurantRepository (Interface)                 │
│  - Spring Data JPA 기본 CRUD                            │
│  - RestaurantCustomRepository 상속                       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│      RestaurantRepositoryImpl (Implementation)           │
│  - Querydsl 동적 쿼리 실제 구현                          │
│  - JPAQueryFactory 사용                                  │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   Database (MySQL)                       │
└─────────────────────────────────────────────────────────┘
```

### 패키지 구조
```
com.tabletopia.restaurantservice
├─ config
│  └─ QuerydslConfig.java                    // JPAQueryFactory 빈 등록
├─ domain.restaurant
│  ├─ controller
│  │  └─ RestaurantController.java           // REST API 엔드포인트
│  ├─ dto
│  │  ├─ SearchCondition.java                // 검색 조건 DTO
│  │  └─ RestaurantSearchResponse.java       // 검색 결과 DTO
│  ├─ entity
│  │  ├─ Restaurant.java                     // Entity
│  │  └─ QRestaurant.java                    // Querydsl Q타입 (자동 생성)
│  ├─ repository
│  │  ├─ RestaurantRepository.java           // 메인 Repository
│  │  ├─ RestaurantCustomRepository.java     // 커스텀 인터페이스
│  │  └─ RestaurantRepositoryImpl.java       // Querydsl 구현체
│  └─ service
│     └─ RestaurantService.java              // 비즈니스 로직
```

---

## 상세 구현 내용

### 1. Querydsl 설정

#### 1.1 의존성 추가 (`build.gradle`)
```gradle
dependencies {
    // Spring Boot 기본
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Querydsl (Spring Boot 3.x 기준)
    implementation 'com.querydsl:querydsl-jpa:5.0.0:jakarta'
    annotationProcessor "com.querydsl:querydsl-apt:5.0.0:jakarta"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api"
    
    // Database
    runtimeOnly 'com.mysql:mysql-connector-j'
}

// Q타입 생성 디렉토리 설정
def querydslDir = "src/main/generated"

sourceSets {
    main.java.srcDirs += [ querydslDir ]
}

tasks.withType(JavaCompile) {
    options.generatedSourceOutputDirectory = file(querydslDir)
}

clean {
    delete file(querydslDir)
}
```

#### 1.2 JPAQueryFactory 빈 등록 (`QuerydslConfig.java`)
```java
package com.tabletopia.restaurantservice.config;

import com.querydsl.jpa.impl.JPAQueryFactory;
import jakarta.persistence.EntityManager;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * Querydsl 설정
 * JPAQueryFactory를 Spring Bean으로 등록
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Configuration
@RequiredArgsConstructor
public class QuerydslConfig {
    
    private final EntityManager entityManager;
    
    /**
     * JPAQueryFactory 빈 등록
     * Querydsl 쿼리 작성 시 사용
     * 
     * @return JPAQueryFactory 인스턴스
     */
    @Bean
    public JPAQueryFactory jpaQueryFactory() {
        return new JPAQueryFactory(entityManager);
    }
}
```

**설계 의도:**
- `EntityManager`는 JPA에서 제공하는 영속성 컨텍스트 관리자
- `JPAQueryFactory`는 Querydsl 쿼리를 생성하는 팩토리 클래스
- Spring Bean으로 등록하여 Repository에서 주입받아 사용

---

### 2. DTO 설계

#### 2.1 검색 조건 DTO (`SearchCondition.java`)
```java
package com.tabletopia.restaurantservice.domain.restaurant.dto;

import lombok.Getter;
import lombok.Setter;

/**
 * 레스토랑 검색 조건 DTO
 * 동적 쿼리를 위한 검색 파라미터 클래스
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Getter
@Setter
public class SearchCondition {
    
    private String name;           // 레스토랑 이름 (LIKE 검색)
    private Long categoryId;       // 카테고리 ID (정확히 일치)
    private String regionCode;     // 지역 코드 (정확히 일치)
    
    // 페이징용
    private Integer page = 0;      // 기본 0페이지
    private Integer size = 10;     // 기본 10개씩
}
```

**설계 의도:**
- `@Setter` 사용: Controller에서 `@ModelAttribute`로 자동 바인딩
- 모든 필드 Optional: null 값 허용으로 동적 쿼리 구성
- 기본값 설정: page와 size에 기본값 제공으로 사용 편의성 향상

#### 2.2 검색 결과 DTO (`RestaurantSearchResponse.java`)
```java
package com.tabletopia.restaurantservice.domain.restaurant.dto;

import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import java.util.List;
import java.util.stream.Collectors;
import lombok.Builder;
import lombok.Getter;

/**
 * 레스토랑 검색 결과 응답 DTO
 * 검색 목록 화면에 필요한 최소한의 정보만 포함
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Getter
@Builder
public class RestaurantSearchResponse {
    
    private Long id;
    private String name;
    private String address;
    private String categoryName;           // 카테고리 이름만
    private String regionCode;
    private Double averageRating;          // 평균 평점
    private Integer reviewCount;           // 리뷰 개수
    private String mainImageUrl;           // 대표 이미지 1개만
    private List<String> facilityNames;    // 시설명만 (간단히)
    private String todayOpeningHours;      // 오늘 영업시간만
    
    /**
     * Entity → DTO 변환 (정적 팩토리 메서드)
     * 
     * @param restaurant 레스토랑 엔티티
     * @return 검색 결과 DTO
     */
    public static RestaurantSearchResponse from(Restaurant restaurant) {
        return RestaurantSearchResponse.builder()
                .id(restaurant.getId())
                .name(restaurant.getName())
                .address(restaurant.getAddress())
                .categoryName(restaurant.getRestaurantCategory().getName())
                .regionCode(restaurant.getRegionCode())
                .averageRating(calculateAverageRating(restaurant))
                .reviewCount(restaurant.getReviews().size())
                .mainImageUrl(getMainImageUrl(restaurant))
                .facilityNames(getFacilityNames(restaurant))
                .todayOpeningHours(getTodayOpeningHours(restaurant))
                .build();
    }
    
    /**
     * 평균 평점 계산
     */
    private static Double calculateAverageRating(Restaurant restaurant) {
        if (restaurant.getReviews() == null || restaurant.getReviews().isEmpty()) {
            return 0.0;
        }
        return restaurant.getReviews().stream()
                .mapToInt(review -> review.getRating())
                .average()
                .orElse(0.0);
    }
    
    /**
     * 대표 이미지 URL 가져오기
     */
    private static String getMainImageUrl(Restaurant restaurant) {
        if (restaurant.getRestaurantImages() == null || restaurant.getRestaurantImages().isEmpty()) {
            return null;
        }
        return restaurant.getRestaurantImages().stream()
                .filter(image -> image.getIsMain())
                .findFirst()
                .map(image -> image.getImageUrl())
                .orElse(restaurant.getRestaurantImages().get(0).getImageUrl());
    }
    
    /**
     * 시설명 리스트 추출 (최대 3개)
     */
    private static List<String> getFacilityNames(Restaurant restaurant) {
        if (restaurant.getRestaurantFacilities() == null) {
            return List.of();
        }
        return restaurant.getRestaurantFacilities().stream()
                .limit(3)
                .map(rf -> rf.getFacility().getName())
                .collect(Collectors.toList());
    }
    
    /**
     * 오늘 영업시간 문자열로 반환
     * 예: "11:00-22:00" 또는 "휴무"
     */
    private static String getTodayOpeningHours(Restaurant restaurant) {
        int today = java.time.LocalDate.now().getDayOfWeek().getValue() % 7;
        
        if (restaurant.getOpeningHours() == null) {
            return "정보 없음";
        }
        
        return restaurant.getOpeningHours().stream()
                .filter(oh -> oh.getDayOfWeek() == today)
                .findFirst()
                .map(oh -> {
                    if (oh.getIsHoliday()) {
                        return "휴무";
                    }
                    return oh.getOpenTime() + "-" + oh.getCloseTime();
                })
                .orElse("정보 없음");
    }
}
```

**설계 의도:**
- **Entity 직접 노출 방지**: 순환 참조 문제 및 불필요한 데이터 노출 방지
- **화면에 필요한 데이터만 포함**: 네트워크 트래픽 최소화
- **정적 팩토리 메서드 패턴**: `from()` 메서드로 명확한 변환 의도 표현
- **비즈니스 로직 포함**: 평균 평점, 오늘 영업시간 등 계산 로직을 DTO에 캡슐화

---

### 3. Repository 구현

#### 3.1 커스텀 인터페이스 (`RestaurantCustomRepository.java`)
```java
package com.tabletopia.restaurantservice.domain.restaurant.repository;

import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

/**
 * 레스토랑 커스텀 Repository 인터페이스
 * Querydsl을 사용한 동적 쿼리 메서드 정의
 * 
 * @author 김예진
 * @since 2025-10-15
 */
public interface RestaurantCustomRepository {
    
    /**
     * 동적 조건으로 레스토랑 검색 (페이징)
     * 
     * @param condition 검색 조건 (이름, 지역코드, 카테고리)
     * @param pageable 페이징 정보
     * @return 검색된 레스토랑 페이지
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    Page<Restaurant> searchRestaurants(SearchCondition condition, Pageable pageable);
}
```

**설계 의도:**
- 인터페이스 분리 원칙: Spring Data JPA 기본 기능과 커스텀 기능 분리
- 확장성: 추가 동적 쿼리 메서드를 이 인터페이스에 선언

#### 3.2 Querydsl 구현체 (`RestaurantRepositoryImpl.java`)
```java
package com.tabletopia.restaurantservice.domain.restaurant.repository;

import static com.tabletopia.restaurantservice.domain.restaurant.entity.QRestaurant.restaurant;
import static com.tabletopia.restaurantservice.domain.restaurantCategory.entity.QRestaurantCategory.restaurantCategory;

import com.querydsl.core.types.dsl.BooleanExpression;
import com.querydsl.jpa.impl.JPAQuery;
import com.querydsl.jpa.impl.JPAQueryFactory;
import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.support.PageableExecutionUtils;
import org.springframework.util.StringUtils;

/**
 * 레스토랑 커스텀 Repository 구현체
 * Querydsl을 활용한 동적 쿼리 구현
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@RequiredArgsConstructor
public class RestaurantRepositoryImpl implements RestaurantCustomRepository {
    
    private final JPAQueryFactory queryFactory;
    
    /**
     * 동적 조건으로 레스토랑 검색
     * null인 조건은 자동으로 무시됨
     * 
     * @param condition 검색 조건
     * @param pageable 페이징 정보
     * @return 페이징된 검색 결과
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    @Override
    public Page<Restaurant> searchRestaurants(SearchCondition condition, Pageable pageable) {
        
        // 메인 쿼리: 데이터 조회
        List<Restaurant> content = queryFactory
                .selectFrom(restaurant)
                .leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()  // N+1 방지
                .where(
                    nameContains(condition.getName()),
                    categoryIdEq(condition.getCategoryId()),
                    regionCodeEq(condition.getRegionCode()),
                    isNotDeleted()
                )
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .fetch();
        
        // 카운트 쿼리: 전체 개수 (페이징 최적화)
        JPAQuery<Long> countQuery = queryFactory
                .select(restaurant.count())
                .from(restaurant)
                .where(
                    nameContains(condition.getName()),
                    categoryIdEq(condition.getCategoryId()),
                    regionCodeEq(condition.getRegionCode()),
                    isNotDeleted()
                );
        
        // PageableExecutionUtils: 최적화된 카운트 쿼리 실행
        return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
    }
    
    //============ 동적 조건 생성 메서드 (private) ============//
    
    /**
     * 레스토랑 이름 LIKE 검색 조건
     * 
     * @param name 검색할 이름 (null이면 조건 무시)
     * @return BooleanExpression 또는 null
     */
    private BooleanExpression nameContains(String name) {
        return StringUtils.hasText(name) ? restaurant.name.containsIgnoreCase(name) : null;
    }
    
    /**
     * 카테고리 ID 정확히 일치 조건
     * 
     * @param categoryId 카테고리 ID (null이면 조건 무시)
     * @return BooleanExpression 또는 null
     */
    private BooleanExpression categoryIdEq(Long categoryId) {
        return categoryId != null ? restaurant.restaurantCategory.id.eq(categoryId) : null;
    }
    
    /**
     * 지역 코드 정확히 일치 조건
     * 
     * @param regionCode 지역 코드 (null이면 조건 무시)
     * @return BooleanExpression 또는 null
     */
    private BooleanExpression regionCodeEq(String regionCode) {
        return StringUtils.hasText(regionCode) ? restaurant.regionCode.eq(regionCode) : null;
    }
    
    /**
     * 삭제되지 않은 레스토랑 조건
     * 
     * @return BooleanExpression
     */
    private BooleanExpression isNotDeleted() {
        return restaurant.isDeleted.eq(false);
    }
}
```

**설계 의도 및 핵심 기법:**

1. **BooleanExpression을 이용한 동적 조건 생성**
   ```java
   private BooleanExpression nameContains(String name) {
       return StringUtils.hasText(name) ? restaurant.name.containsIgnoreCase(name) : null;
   }
   ```
   - null 반환 시 where 절에서 자동으로 무시됨
   - 조건을 메서드로 분리하여 재사용성 및 가독성 향상

2. **Fetch Join을 통한 N+1 문제 해결**
   ```java
   .leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()
   ```
   - 레스토랑 조회 시 카테고리를 함께 조회 (1번의 쿼리)
   - Lazy Loading으로 인한 추가 쿼리 방지

3. **PageableExecutionUtils를 이용한 카운트 쿼리 최적화**
   ```java
   return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
   ```
   - 마지막 페이지이거나 페이지 크기보다 작으면 카운트 쿼리를 실행하지 않음
   - 불필요한 DB 호출 감소

4. **네이밍 컨벤션**
   - `xxxEq`: Equal (정확히 일치)
   - `xxxContains`: LIKE 검색
   - `xxxGoe`: Greater or Equal (이상)
   - `xxxLoe`: Less or Equal (이하)

#### 3.3 메인 Repository (`RestaurantRepository.java`)
```java
package com.tabletopia.restaurantservice.domain.restaurant.repository;

import com.tabletopia.restaurantservice.domain.restaurant.entity.Restaurant;
import org.springframework.data.jpa.repository.JpaRepository;

/**
 * 레스토랑 Repository
 * JpaRepository + Querydsl 커스텀 기능 통합
 * 
 * @author 김지민
 * @since 2025-10-09
 */
public interface RestaurantRepository 
        extends JpaRepository<Restaurant, Long>, RestaurantCustomRepository {
    
    // Spring Data JPA 기본 CRUD: save(), findById(), delete() 등
    // Querydsl 동적 검색: searchRestaurants()
}
```

**설계 의도:**
- 다중 인터페이스 상속으로 기능 통합
- Service 계층에서는 하나의 Repository만 주입받아 사용
- Spring Data JPA가 자동으로 `RestaurantRepositoryImpl` 연결

---

### 4. Service 계층

```java
package com.tabletopia.restaurantservice.domain.restaurant.service;

import com.tabletopia.restaurantservice.domain.restaurant.dto.RestaurantSearchResponse;
import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.repository.RestaurantRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * 레스토랑 서비스
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
@Slf4j
public class RestaurantService {
    
    private final RestaurantRepository restaurantRepository;
    
    /**
     * 레스토랑 동적 검색
     * 
     * @param condition 검색 조건
     * @return 검색 결과 DTO 페이지
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    public Page<RestaurantSearchResponse> searchRestaurants(SearchCondition condition) {
        log.debug("레스토랑 검색: name={}, categoryId={}, regionCode={}", 
                  condition.getName(), condition.getCategory

```java
                  condition.getName(), condition.getCategoryId(), condition.getRegionCode());
        
        PageRequest pageRequest = PageRequest.of(
            condition.getPage() != null ? condition.getPage() : 0, 
            condition.getSize() != null ? condition.getSize() : 10
        );
        
        // Entity 조회 후 DTO로 변환
        return restaurantRepository.searchRestaurants(condition, pageRequest)
                .map(RestaurantSearchResponse::from);
    }
}
```

**설계 의도:**
- `@Transactional(readOnly = true)`: 읽기 전용 트랜잭션으로 성능 최적화
- **Entity → DTO 변환**: Service 계층에서 변환하여 Controller에는 DTO만 전달
- `Page.map()`: Page 객체의 내용물만 변환 (페이징 정보는 유지)
- 로깅: 검색 조건을 로그로 남겨 디버깅 용이

---

### 5. Controller 계층

```java
package com.tabletopia.restaurantservice.domain.restaurant.controller;

import com.tabletopia.restaurantservice.domain.restaurant.dto.RestaurantSearchResponse;
import com.tabletopia.restaurantservice.domain.restaurant.dto.SearchCondition;
import com.tabletopia.restaurantservice.domain.restaurant.service.RestaurantService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * 레스토랑 검색 컨트롤러
 * 
 * @author 김예진
 * @since 2025-10-15
 */
@RestController
@RequestMapping("/api/restaurants")
@RequiredArgsConstructor
@Slf4j
public class RestaurantController {
    
    private final RestaurantService restaurantService;
    
    /**
     * 레스토랑 검색 (동적 조건)
     * 
     * GET /api/restaurants/search?name=맛집&categoryId=1&page=0&size=10
     * 
     * @param condition 검색 조건 (쿼리 파라미터)
     * @return 검색된 레스토랑 페이지
     * 
     * @author 김예진
     * @since 2025-10-15
     */
    @GetMapping("/search")
    public ResponseEntity<Page<RestaurantSearchResponse>> searchRestaurants(
            @ModelAttribute SearchCondition condition) {
        
        log.info("레스토랑 검색 요청: name={}, categoryId={}, regionCode={}, page={}, size={}", 
                 condition.getName(), condition.getCategoryId(), condition.getRegionCode(),
                 condition.getPage(), condition.getSize());
        
        Page<RestaurantSearchResponse> result = restaurantService.searchRestaurants(condition);
        
        log.info("검색 결과: totalElements={}, totalPages={}", 
                 result.getTotalElements(), result.getTotalPages());
        
        return ResponseEntity.ok(result);
    }
}
```

**설계 의도:**
- `@ModelAttribute`: 쿼리 파라미터를 자동으로 DTO에 바인딩
- `ResponseEntity<Page<...>>`: Spring Data JPA의 Page 객체를 그대로 반환
  - 클라이언트는 `content`, `totalPages`, `totalElements` 등의 페이징 정보를 받음
- 로깅: 요청/응답 정보를 로그로 남겨 모니터링 및 디버깅

---

## 성능 최적화

### 1. N+1 문제 해결

#### 문제 상황
```java
// ❌ Fetch Join 없이 조회
List<Restaurant> restaurants = queryFactory
    .selectFrom(restaurant)
    .where(categoryIdEq(1L))
    .fetch();

// 각 레스토랑의 카테고리 조회 시 추가 쿼리 발생
for (Restaurant r : restaurants) {
    String categoryName = r.getRestaurantCategory().getName();  // 💥 N번의 추가 쿼리!
}
```

**실행된 SQL:**
```sql
-- 1번: 레스토랑 조회
SELECT * FROM restaurant WHERE restaurant_category_id = 1;

-- N번: 각 레스토랑마다 카테고리 조회
SELECT * FROM restaurant_category WHERE id = 1;
SELECT * FROM restaurant_category WHERE id = 1;
SELECT * FROM restaurant_category WHERE id = 1;
...
```

#### 해결 방법: Fetch Join
```java
// ✅ Fetch Join으로 한 번에 조회
List<Restaurant> restaurants = queryFactory
    .selectFrom(restaurant)
    .leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()  // 👈 핵심!
    .where(categoryIdEq(1L))
    .fetch();
```

**실행된 SQL:**
```sql
-- 1번: 조인으로 한 번에 조회
SELECT r.*, rc.* 
FROM restaurant r 
LEFT JOIN restaurant_category rc ON r.restaurant_category_id = rc.id
WHERE r.restaurant_category_id = 1;
```

**성능 개선 결과:**
- 쿼리 수: 1 + N번 → 1번
- 레스토랑 100개 조회 시: 101번 쿼리 → 1번 쿼리 (99% 감소)

---

### 2. 카운트 쿼리 최적화

#### 문제 상황
```java
// ❌ 매번 카운트 쿼리 실행
Page<Restaurant> result = new PageImpl<>(content, pageable, getTotalCount());

// 마지막 페이지여도 카운트 쿼리 실행됨
```

#### 해결 방법: PageableExecutionUtils
```java
// ✅ 필요한 경우에만 카운트 쿼리 실행
return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
```

**최적화 로직:**
```java
public static <T> Page<T> getPage(List<T> content, Pageable pageable, 
                                   LongSupplier totalSupplier) {
    
    // 1. 첫 페이지이고 컨텐츠 크기가 페이지 크기보다 작으면
    if (pageable.getOffset() == 0 && content.size() < pageable.getPageSize()) {
        return new PageImpl<>(content, pageable, content.size());  // 카운트 쿼리 생략!
    }
    
    // 2. 마지막 페이지인 경우
    if (pageable.getOffset() + content.size() < pageable.getPageSize()) {
        return new PageImpl<>(content, pageable, pageable.getOffset() + content.size());  // 카운트 쿼리 생략!
    }
    
    // 3. 그 외의 경우만 카운트 쿼리 실행
    return new PageImpl<>(content, pageable, totalSupplier.getAsLong());
}
```

**성능 개선 결과:**
- 전체 10개 레스토랑, 페이지 크기 10: 카운트 쿼리 0번 (100% 절감)
- 전체 100개 레스토랑, 10개씩 조회:
  - 최적화 전: 10번의 카운트 쿼리
  - 최적화 후: 9번의 카운트 쿼리 (첫 페이지에서 생략)

---

### 3. 인덱스 활용

#### 데이터베이스 인덱스 설정
```sql
-- 자주 검색되는 컬럼에 인덱스 생성
CREATE INDEX idx_restaurant_category ON restaurant(restaurant_category_id);
CREATE INDEX idx_restaurant_region ON restaurant(region_code);
CREATE INDEX idx_restaurant_name ON restaurant(name);
CREATE INDEX idx_restaurant_deleted ON restaurant(is_deleted);

-- 복합 인덱스 (자주 함께 사용되는 조건)
CREATE INDEX idx_restaurant_category_region ON restaurant(restaurant_category_id, region_code, is_deleted);
```

**Querydsl에서 인덱스 활용:**
```java
// WHERE 절의 조건 순서를 인덱스에 맞게 작성
.where(
    categoryIdEq(categoryId),      // 1순위: 카테고리
    regionCodeEq(regionCode),      // 2순위: 지역
    isNotDeleted(),                // 3순위: 삭제 여부
    nameContains(name)             // LIKE는 마지막
)
```

**주의사항:**
- LIKE 검색 시 `%검색어%`는 인덱스를 타지 못함
- `검색어%`는 인덱스 활용 가능
- 현재는 `containsIgnoreCase`를 사용하므로 Full Table Scan 발생
- 향후 Full-Text Search 도입 고려 필요

---

### 4. 쿼리 성능 모니터링

#### 쿼리 로깅 설정 (`application.yml`)
```yaml
spring:
  jpa:
    properties:
      hibernate:
        format_sql: true
        use_sql_comments: true
        show_sql: true
    
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE
```

#### 실제 실행된 쿼리 확인
```
Hibernate: 
    /* SELECT restaurant FROM Restaurant restaurant 
       LEFT JOIN FETCH restaurant.restaurantCategory 
       WHERE restaurant.name LIKE :name 
       AND restaurant.restaurantCategory.id = :categoryId 
       AND restaurant.isDeleted = false */ 
    SELECT
        r1_0.id,
        r1_0.address,
        rc1_0.id,
        rc1_0.name,
        r1_0.name,
        r1_0.region_code,
        ... 
    FROM
        restaurant r1_0 
    LEFT JOIN
        restaurant_category rc1_0 
            ON rc1_0.id=r1_0.restaurant_category_id 
    WHERE
        r1_0.name LIKE ? ESCAPE '!' 
        AND rc1_0.id=? 
        AND r1_0.is_deleted=FALSE 
    LIMIT
        ? OFFSET ?

TRACE: binding parameter [1] as [VARCHAR] - [%맛집%]
TRACE: binding parameter [2] as [BIGINT] - [1]
TRACE: binding parameter [3] as [INTEGER] - [10]
TRACE: binding parameter [4] as [INTEGER] - [0]
```

---

## 트러블슈팅

### 1. Q타입 클래스 생성 안 됨

#### 문제
```
Cannot resolve symbol 'QRestaurant'
```

#### 원인
- Gradle 빌드가 실행되지 않아 Q타입이 생성되지 않음
- `build.gradle`의 Querydsl 설정 누락

#### 해결
```bash
# 1. Clean 후 빌드
./gradlew clean compileJava

# 2. 생성 확인
ls src/main/generated/com/tabletopia/restaurantservice/domain/restaurant/entity/

# 3. IntelliJ에서 Generated Sources Root 지정
# src/main/generated 우클릭 → Mark Directory as → Generated Sources Root
```

---

### 2. RestaurantRepositoryImpl을 찾을 수 없음

#### 문제
```
No bean named 'restaurantRepositoryImpl' available
```

#### 원인
- Spring Data JPA가 구현체를 찾지 못함
- **네이밍 규칙 위반**: 구현체 이름이 `[Repository명]Impl`이어야 함

#### 잘못된 예
```java
// ❌ 잘못된 네이밍
public class RestaurantCustomRepositoryImpl implements RestaurantCustomRepository {
    // Spring이 찾지 못함!
}
```

#### 올바른 예
```java
// ✅ 올바른 네이밍
public class RestaurantRepositoryImpl implements RestaurantCustomRepository {
    // Spring이 자동으로 연결
}
```

**네이밍 규칙:**
- 메인 Repository: `RestaurantRepository`
- 커스텀 인터페이스: `RestaurantCustomRepository` (자유)
- **구현체: 반드시 `RestaurantRepositoryImpl`** ⭐

---

### 3. 순환 참조 (Circular Reference) 문제

#### 문제
```json
{
  "restaurantCategory": {
    "restaurants": [
      {
        "restaurantCategory": {
          "restaurants": [ ... ]  // 무한 반복
        }
      }
    ]
  }
}
```

#### 원인
- Entity를 직접 JSON으로 변환 시 양방향 연관관계로 인한 순환 참조

#### 해결 방법 1: DTO 사용 (권장 ⭐)
```java
// Service에서 Entity → DTO 변환
return restaurantRepository.searchRestaurants(condition, pageRequest)
        .map(RestaurantSearchResponse::from);  // DTO로 변환
```

#### 해결 방법 2: Jackson 어노테이션 (차선책)
```java
@Entity
public class Restaurant {
    
    @ManyToOne
    @JsonIgnoreProperties("restaurants")  // 순환 참조 방지
    private RestaurantCategory restaurantCategory;
    
    @OneToMany
    @JsonIgnore  // 완전히 제외
    private List<RestaurantReview> reviews;
}
```

**결론: 항상 DTO를 사용하는 것이 가장 안전하고 권장되는 방법입니다.**

---

### 4. N+1 문제 발생

#### 문제
```
Hibernate: SELECT * FROM restaurant WHERE ...
Hibernate: SELECT * FROM restaurant_category WHERE id = ?
Hibernate: SELECT * FROM restaurant_category WHERE id = ?
Hibernate: SELECT * FROM restaurant_category WHERE id = ?
...
```

#### 원인
- Fetch Join 누락
- Lazy Loading으로 인한 추가 쿼리

#### 해결
```java
// fetchJoin() 추가
.leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()
```

#### 확인 방법
```yaml
# application.yml
spring:
  jpa:
    properties:
      hibernate:
        show_sql: true
```

로그에서 실행된 쿼리 수 확인

---

### 5. 페이징 성능 문제

#### 문제
- 대용량 데이터에서 페이지 번호가 클수록 느려짐
- `OFFSET 10000`과 같은 큰 값의 성능 저하

#### 원인
- `OFFSET`은 건너뛸 데이터도 모두 읽어야 함
- 10,000번째 페이지 조회 시 10,000개의 레코드를 모두 스캔

#### 해결: Cursor 기반 페이징 (No Offset)
```java
/**
 * 커서 기반 페이징 (No Offset 방식)
 * 마지막 ID를 기준으로 다음 페이지 조회
 */
public List<Restaurant> searchRestaurantsWithCursor(
        SearchCondition condition, Long lastId, int size) {
    
    return queryFactory
            .selectFrom(restaurant)
            .leftJoin(restaurant.restaurantCategory, restaurantCategory).fetchJoin()
            .where(
                lastIdLt(lastId),  // id < lastId
                nameContains(condition.getName()),
                categoryIdEq(condition.getCategoryId()),
                isNotDeleted()
            )
            .orderBy(restaurant.id.desc())
            .limit(size)
            .fetch();
}

private BooleanExpression lastIdLt(Long lastId) {
    return lastId != null ? restaurant.id.lt(lastId) : null;
}
```

**장점:**
- OFFSET 없이 WHERE 조건으로 처리 → 인덱스 활용
- 페이지 번호와 무관하게 일정한 성능

**단점:**
- 특정 페이지로 바로 이동 불가 (무한 스크롤에 적합)

---

## 향후 개선 방향

### 1. 전문 검색 (Full-Text Search) 도입

#### 현재 문제점
```java
// LIKE %검색어%는 인덱스를 타지 못함
.where(restaurant.name.containsIgnoreCase(name))
```

**실행 쿼리:**
```sql
WHERE name LIKE '%맛집%'  -- Full Table Scan 발생
```

#### 개선 방안

**방법 1: MySQL Full-Text Index**
```sql
-- Full-Text 인덱스 생성
CREATE FULLTEXT INDEX ft_restaurant_name ON restaurant(name);

-- 검색
SELECT * FROM restaurant 
WHERE MATCH(name) AGAINST('맛집' IN BOOLEAN MODE);
```

**방법 2: Elasticsearch 도입**
```java
@Document(indexName = "restaurants")
public class RestaurantDocument {
    
    @Id
    private Long id;
    
    @Field(type = FieldType.Text, analyzer = "nori")  // 한글 형태소 분석
    private String name;
    
    @Field(type = FieldType.Keyword)
    private String categoryName;
    
    // ...
}
```

**장점:**
- 빠른 검색 속도
- 형태소 분석 (예: "맛집" 검색 → "맛있는 집"도 매칭)
- 오타 허용 (Fuzzy Search)
- 동의어 처리 (예: "한식" = "한국 음식")

---

### 2. 검색 결과 캐싱

#### Redis를 활용한 캐싱
```java
@Service
@RequiredArgsConstructor
public class RestaurantService {
    
    private final RestaurantRepository restaurantRepository;
    private final RedisTemplate<String, Page<RestaurantSearchResponse>> redisTemplate;
    
    /**
     * 캐시 적용 검색
     * 동일한 검색 조건은 캐시에서 반환
     */
    @Cacheable(
        value = "restaurantSearch",
        key = "#condition.categoryId + ':' + #condition.regionCode + ':' + #condition.page",
        unless = "#result.isEmpty()"
    )
    public Page<RestaurantSearchResponse> searchRestaurants(SearchCondition condition) {
        // ...
    }
}
```

**캐시 무효화 전략:**
```java
@CacheEvict(value = "restaurantSearch", allEntries = true)
public void updateRestaurant(Restaurant restaurant) {
    // 레스토랑 수정 시 캐시 전체 삭제
}
```

**예상 효과:**
- 동일 검색 조건 반복 시 DB 부하 감소
- 응답 속도 향상 (수십 ms → 수 ms)

---

### 3. 검색 조건 확장

#### 현재 지원하는 조건
- 레스토랑 이름
- 카테고리
- 지역 코드

#### 추가 예정 조건
```java
@Getter
@Setter
public class SearchCondition {
    
    // 기존 조건
    private String name;
    private Long categoryId;
    private String regionCode;
    
    // 추가 조건
    private Double minRating;          // 최소 평점 (예: 4.0 이상)
    private Double maxDistance;        // 최대 거리 (km)
    private Double userLatitude;       // 사용자 위도
    private Double userLongitude;      // 사용자 경도
    private List<Long> facilityIds;    // 시설 ID 목록 (주차, Wi-Fi 등)
    private LocalTime openAtTime;      // 영업 중인 시간 (예: 20:00)
    private Boolean acceptsReservation;// 예약 가능 여부
    private String sortBy;             // 정렬 기준 (평점순, 거리순, 리뷰순)
}
```

#### Querydsl 구현
```java
/**
 * 평점 필터
 */
private BooleanExpression ratingGoe(Double minRating) {
    return minRating != null ? 
        restaurant.reviews.size().gt(0)
            .and(
                Expressions.numberTemplate(Double.class,
                    "AVG({0})", restaurant.reviews.any().rating
                ).goe(minRating)
            ) : null;
}

/**
 * 거리 필터 (Haversine 공식)
 */
private BooleanExpression withinDistance(Double lat, Double lon, Double maxDistance) {
    if (lat == null || lon == null || maxDistance == null) {
        return null;
    }
    
    // Haversine 공식을 사용한 거리 계산
    NumberExpression<Double> distance = Expressions.numberTemplate(Double.class,
        "6371 * acos(cos(radians({0})) * cos(radians({1})) * " +
        "cos(radians({2}) - radians({3})) + " +
        "sin(radians({0})) * sin(radians({1})))",
        lat, restaurant.latitude, restaurant.longitude, lon
    );
    
    return distance.loe(maxDistance);
}

/**
 * 시설 필터 (복수 선택)
 */
private BooleanExpression hasFacilities(List<Long> facilityIds) {
    if (facilityIds == null || facilityIds.isEmpty()) {
        return null;
    }
    
    return restaurant.restaurantFacilities.any().facility.id.in(facilityIds);
}
```

---

### 4. 검색 로그 분석

#### 검색 이벤트 저장
```java
@Entity
@Table(name = "search_log")
public class SearchLog {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private Long userId;               // 검색한 사용자 ID
    private String searchKeyword;      // 검색 키워드
    private Long categoryId;           // 선택한 카테고리
    private String regionCode;         // 선택한 지역
    private Integer resultCount;       // 검색 결과 수
    private LocalDateTime searchedAt;  // 검색 시간
}
```

#### 인기 검색어 분석
```java
/**
 * 인기 검색어 조회 (최근 7일)
 */
public List<PopularKeywordDto> getPopularKeywords(int limit) {
    LocalDateTime weekAgo = LocalDateTime.now().minusDays(7);
    
    return queryFactory
            .select(Projections.constructor(PopularKeywordDto.class,
                searchLog.searchKeyword,
                searchLog.count()
            ))
            .from(searchLog)
            .where(searchLog.searchedAt.goe(weekAgo))
            .groupBy(searchLog.searchKeyword)
            .orderBy(searchLog.count().desc())
            .limit(limit)
            .fetch();
}
```

**활용 방안:**
- 인기 검색어 자동완성
- 추천 검색어 제공
- 검색 트렌드 분석
- 마케팅 인사이트 도출

---

### 5. 동적 정렬 기능

#### 현재 구현
```java
// 고정된 정렬 (ID 내림차순)
.orderBy(restaurant.id.desc())
```

#### 개선: 동적 정렬
```java
/**
 * 정렬 조건 생성
 */
private OrderSpecifier<?>[] createOrderSpecifier(String sortBy) {
    List<OrderSpecifier<?>> orders = new ArrayList<>();
    
    if (sortBy == null || sortBy.equals("latest")) {
        orders.add(restaurant.id.desc());
    } else if (sortBy.equals("rating")) {
        // 평점 높은 순
        orders.add(restaurant.reviews.size().desc());  // 리뷰 많은 순도 고려
    } else if (sortBy.equals("review")) {
        // 리뷰 많은 순
        orders.add(restaurant.reviews.size().desc());
    } else if (sortBy.equals("distance") && userLat != null && userLon != null) {
        // 거리 가까운 순
        NumberExpression<Double> distance = calculateDistance(userLat, userLon);
        orders.add(new OrderSpecifier<>(Order.ASC, distance));
    }
    
    return orders.toArray(new OrderSpecifier[0]);
}

// 쿼리에 적용
.orderBy(createOrderSpecifier(condition.getSortBy()))
```

---

## 결론

### 기술 선택의 핵심 이유
1. **타입 안정성**: 컴파일 타임 오류 검출로 런타임 버그 방지
2. **동적 쿼리 최적화**: BooleanExpression을 통한 유연한 조건 조합
3. **가독성**: SQL과 유사한 직관적 문법
4. **성능**: Fetch Join, 카운트 쿼리 최적화 등 다양한 최적화 기법 적용
5. **유지보수성**: 조건별 메서드 분리로 높은 재사용성과 확장성



