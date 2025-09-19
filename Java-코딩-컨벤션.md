## 📚 목차
1. [Google Java Style Guide](#Google-Java-Style-Guide)
   - [네이밍 규칙 요약](#네이밍-규칙-요약## )
2. [패키지 구조](#패키지-구조)
3. [Lombok 어노테이션 사용 가이드](#lombok-어노테이션-사용-가이드)
   - [판단 기준](#판단-기준)
   - [@Data 사용하는 경우](#data-사용하는-경우)
   - [@Getter @Setter 사용하는 경우](#getter-setter-사용하는-경우)
   - [@Getter + 생성자 (불변 객체)](#getter--생성자-불변-객체)
   - [Entity는 @Getter + 비즈니스 메서드](#entity는-getter--비즈니스-메서드)
4. [주석 작성 가이드](#주석-작성-가이드)
   - [주석 작성 순서](#주석-작성-순서)
   - [클래스 주석 템플릿](#클래스-주석-템플릿)
   - [메서드 주석](#메서드-주석)
5. [예외 처리 전략](#예외-처리-전략)
   - [예외 사용 구분](#예외-사용-구분)
   - [커스텀 예외 클래스](#커스텀-예외-클래스)
   - [GlobalExceptionHandler](#globalexceptionhandler)
6. [Validation 가이드](#validation-가이드)
7. [요약](#요약)

---

## Google Java Style Guide
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) / [번역 링크](https://newwisdom.tistory.com/96)
- 목적: 코드 일관성 유지, 가독성 향상
- 적용 범위: 모든 Java 코드 (백엔드, 서비스 로직, DTO, 엔티티 등)
- 적용 방법 참고 링크: https://blog.naver.com/seek316/223306071687

### 네이밍 규칙 요약
#### 패키지 이름
- 모두 소문자만 사용하며, 여러 단어는 밑줄 없이 연결 
- `com.example.deepspace` (O), `com.example.deepSpace` (X)

#### 클래스 & 인터페이스 이름
- **UpperCamelCase**로 작성하며, 명사 또는 명사구 사용
- 열거형, 어노테이션 타입 포함
- `Character`, `ImmutableList`

#### 메서드 이름
- **lowerCamelCase**로 작성하며, 일반적으로 동사 또는 동사구를 사용
- `sendMessage`, `stop`

#### 상수 이름
- 상수: 내용이 완전히 불변하고 감지 가능한 부작용이 없는 static final 필드
- **CONSTANT_CASE**를 사용하며, 모두 대문자로 작성하고 단어는 밑줄로 구분
- `static final int NUMBER = 5;`
- `static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");`

#### 상수가 아닌 필드 이름
- **lowerCamelCase**로 작성. static 필드 포함
- `computedValues`, `index`

#### 파라미터 이름
- **lowerCamelCase**로 작성

#### 지역 변수 이름
- **lowerCamelCase**로 작성

#### 타입 변수 이름 
- 단일 대문자 (E, T, X)나 단일 대문자 뒤에 숫자를 붙이거나 (T2), 클래스 이름 뒤에 T를 붙임 (RequestT)

---


## 도메인 주도 설계
이번 프로젝트에서는 DDD(Domain Driven Design, 도메인 주도 설계)를 적용합니다.
참고 링크: https://maybechrisk.tistory.com/92

## 패키지 구조

### 도메인별 분리 구조
```
com.tabletopia.userservice
├─auth // 인증
│  ├─oauth
│  └─token
├─config // 설정
├─domain
│  ├─member
│  │  ├─controller
│  │  ├─dto
│  │  ├─entity
│  │  ├─repository
│  │  └─service
├─dto // 공통 dto
└─exception
    └─member
```

---

## Lombok 어노테이션 사용 가이드

### 판단 기준
```
커스텀 메서드(toEntity, of, validate 등)가 있나?
├─ YES → @Getter @Setter
└─ NO → 불변 객체인가?
    ├─ YES → @Getter + 생성자  
    └─ NO → @Data
```

### @Data 사용하는 경우
```java
// 단순한 데이터 전송용 DTO (메서드 없음)
@Data
public class LoginRequest {
    private String email;
    private String password;
}

@Data
public class MemberResponse {
    private Long id;
    private String name;
    private String email;
}
```

### @Getter @Setter 사용하는 경우
```java
// 커스텀 메서드가 있는 DTO
@Getter
@Setter
@NoArgsConstructor
public class SignUpRequest {
    @NotBlank(message = "이름은 필수입니다")
    private String name;
    
    @Email(message = "유효한 이메일 주소를 입력해주세요")
    @NotBlank(message = "이메일은 필수입니다")
    private String email;
    
    @NotBlank(message = "비밀번호는 필수입니다")
    @Size(min = 8, message = "비밀번호는 8자 이상이어야 합니다")
    private String password;
    
    // 커스텀 메서드가 있으면 @Getter @Setter
    public Member toEntity() {
        return Member.createMember(this.name, this.email, this.password);
    }
}
```

### @Getter + 생성자 (불변 객체)
```java
// 불변 DTO
@Getter
public class ErrorResponse {
    private final boolean success;
    private final String message;
    private final String errorCode;
    private final LocalDateTime timestamp;
    
    private ErrorResponse(boolean success, String message, String errorCode) {
        this.success = success;
        this.message = message;
        this.errorCode = errorCode;
        this.timestamp = LocalDateTime.now();
    }
    
    public static ErrorResponse of(String message) {
        return new ErrorResponse(false, message, null);
    }
    
    public static ErrorResponse of(String message, String errorCode) {
        return new ErrorResponse(false, message, errorCode);
    }
}
```

### Entity는 @Getter + 비즈니스 메서드
```java
@Entity
@Table(name = "member")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)  // 기본 생성자 보호
public class Member {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long memberId;
    
    private String password;
    private String name;
    private String email;
    private LocalDateTime regdate;
    
    ...
    
    //============ 비즈니스 로직 ============//
    
    /**
     * 비밀번호 변경
     */
    public void changePassword(String newPassword) {
        if (newPassword == null || newPassword.length() < 8) {
            throw new IllegalArgumentException("패스워드는 8자 이상이어야 합니다");
        }
        this.password = newPassword;
    }

    ....
}
```

---

## 주석 작성 가이드

### 주석 작성 순서
```java
/**
 * [클래스/메서드 기능 설명 (*필수)]
 * 
 * @author [작성자 (*필수)]
 * @since [작성일 (*필수)]
 * @param [매개변수 설명]
 * @return [반환값 설명]
 * @throws [예외 설명 (*필수(메서드에서))]
 * 
 * TODO: [해야할 일]
 * FIXME: [수정해야할 버그]
 * NOTE: [팀원들이 알아야할 중요사항]
 */
```

### 클래스 주석
```java
/**
 * 회원 관리 컨트롤러
 * 
 * @author 김예진
 * @since 2025-09-19
 */
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
@Slf4j
public class MemberController {
}
```

### 메서드 주석
```java
  /**
   * 회원 로그인
   *
   * @throws MemberNotFoundException 회원이 존재하지 않는 경우, 비밀번호가 틀린 경우
   * @author 김예진
   * @since 2025-09-17
   */
  public Member login(String email, String password) {
    log.debug("login email: {}, password: {}", email, password);
    Member member = memberRepository.findByEmail(email)
        .orElseThrow(MemberNotFoundException::new); // 회원이 존재하지 않음
    // MemberNotFoundException::new -> 메서드 참조 문법 (지금은 생성자를 참조)
    // 람다 표현식 () -> new MemberNotFoundException()와 동일

    if (!passwordEncoder.matches(password, member.getPassword())) {
      throw new MemberNotFoundException(); // 비밀번호 에러 (보안상 MemberNotFoundException로 틀린게 아이디인지 비밀번호인지 파악 불가하게)
    }
    log.debug("{} 로그인 성공", email);

    return member;
  }
```
<img width="497" height="297" alt="image" src="https://github.com/user-attachments/assets/80a838b5-753d-4505-a549-9ea447b1811b" />

위와 같은 형태로 확인 가능


---

## 예외 처리 전략

### 예외 사용 구분
| 상황 | 예외 타입 | 예시 |
|------|----------|------|
| **도메인 규칙 위반** | `IllegalArgumentException` | 패스워드 길이, 이름 필수값 |
| **데이터 없음** | `커스텀 예외` | MemberNotFoundException |
| **비즈니스 규칙** | `커스텀 예외` | DuplicateEmailException |

### 커스텀 예외 클래스
```java
/**
 * 회원을 찾을 수 없을 때 발생하는 예외
 *
 * @author 김예진
 * @since 2025-08-25
 */
public class MemberNotFoundException extends RuntimeException {

  private static final String DEFAULT_MESSAGE = "이메일 또는 비밀번호가 올바르지 않습니다.";

  public MemberNotFoundException() {
    super(DEFAULT_MESSAGE);
  }

  public MemberNotFoundException(String message) {
    super(message);
  }

  public MemberNotFoundException(String message, Throwable cause) {
    super(message, cause);
  }

  public MemberNotFoundException(Throwable cause) {
    super(DEFAULT_MESSAGE, cause);
  }
}
```

### GlobalExceptionHandler
```java
/**
 * 전역 예외 처리
 * 
 * @author 김예진
 * @since 2025-09-19
 */
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    /**
     * 회원 찾을 수 없음 예외 처리
     */
    @ExceptionHandler(MemberNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleMemberNotFoundException(
            MemberNotFoundException e) {
        log.warn("회원 로그인 실패: {}", e.getMessage());
        
        return ResponseEntity.badRequest()
                .body(ErrorResponse.of(e.getMessage(), "MEMBER_NOT_FOUND"));
    }

    /**
     * 검증 실패 예외 처리
     */
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ErrorResponse> handleIllegalArgumentException(
            IllegalArgumentException e) {
        log.warn("입력값 검증 실패: {}", e.getMessage());
        
        return ResponseEntity.badRequest()
                .body(ErrorResponse.of(e.getMessage(), "INVALID_INPUT"));
    }

    ...
}
```

---

## Validation 가이드

### Bean Validation 어노테이션
```java
@NotBlank   // null, "", " " 모두 체크 (추천)
@NotEmpty   // null, "" 체크 (공백문자 " "는 통과)
@Email      // 이메일 형식 검증
@Size       // 길이 제한
```

---

## 요약

### Entity 설계
- `@Getter` + 비즈니스 메서드
- `@NoArgsConstructor(access = AccessLevel.PROTECTED)`
- 정적 팩토리 메서드 사용
- setter 대신 의미있는 비즈니스 메서드

### DTO 설계
- 커스텀 메서드 있음 → `@Getter @Setter`
- 단순 데이터 전송 → `@Data`
- 불변 객체 → `@Getter` + 생성자

### 예외 처리
- Entity 내부 → `IllegalArgumentException`
- 서비스 계층 → 커스텀 예외
- GlobalExceptionHandler로 통합 관리