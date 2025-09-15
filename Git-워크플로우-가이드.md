📋 개요
이 문서는 Tabletopia 프로젝트에서 사용하는 Git 브랜치 전략, 커밋 메시지 규칙, Pull Request(PR) 규칙을 정의합니다.

**목적**
- 팀 내 일관된 Git 사용 규칙 확립
- 코드 품질과 협업 생산성 향상
- Jira 이슈와 GitHub 브랜치/PR의 추적성 확보
- 불필요한 충돌 방지 및 안정적인 배포 프로세스 지원

**적용 범위**
- 브랜치 전략 및 명명 규칙
- 커밋 메시지 작성 규칙
- Pull Request 생성 및 코드 리뷰 가이드
- Jira 연동을 통한 전체 워크플로우

## 📚 목차
- [브랜치 전략](#브랜치-전략)
- [커밋 메시지 규칙](#커밋-메시지-규칙)
- [Pull Request 규칙](#pull-request-규칙)
- [전체 워크플로우 (Jira 연동)](#전체-워크플로우-jira-연동)
- [주의사항](#주의사항)

---

## 브랜치 전략

### 메인 브랜치
* `main` : 배포 가능한 안정적인 코드만 유지
* `develop` : 개발 중인 기능들이 통합되는 브랜치

### 보조 브랜치
* `feature/*` : 새로운 기능 개발
* `hotfix/*` : 운영 환경의 긴급 버그 수정
* `release/*` : 배포 준비

### 브랜치 수명 주기
1. `main`에서 `develop` 분기
2. `develop`에서 `feature/기능명` 분기하여 개발
3. 개발 완료 후 `develop`으로 PR 및 머지
4. `develop`에서 테스트 후 `main`으로 머지

### 브랜치 명명 규칙

**형식**
```
타입/기능명
타입/Jira키-기능명  (Jira 연동 시)
```

**에픽(Epic)** | **스토리(Story)** | **GitHub 브랜치 예시**
---|---|---
**사용자 관리** | 로그인 | `feature/PROJ-3-user-login`
 | | 비밀번호 찾기/변경 | `feature/PROJ-5-user-password-reset`
**마이페이지** | 회원 정보 수정 | `feature/PROJ-15-mypage-profile-update`
| | 예약 내역 조회/필터링 | `feature/PROJ-21-mypage-reservations`
| | 리뷰 작성 | `feature/PROJ-42-mypage-review`
**긴급 수정** | 로그인 버그 수정 | `hotfix/login-session-error`

**명명 원칙**
* 영어 소문자 사용
* 단어는 하이픈(-)으로 구분
* 명확하고 간결한 설명
* Jira 이슈 번호가 있다면 포함 (예: `feature/PROJ-3-user-auth`)

---

## 커밋 메시지 규칙

### 형식
```
Jira-키 커밋타입: 제목
```

### 커밋 타입별 분류

**타입** | **설명** | **예시**
---|---|---
**⚙️ Setting** | 개발 환경 세팅 | `PROJ-7 Setting: Docker 환경 구성 추가`
**✅ Test** | 테스트 관련 | `PROJ-12 Test: 사용자 인증 단위 테스트 추가`
**✨ Feature** | 기능 개발 | `PROJ-3 Feature: 소셜 로그인 기능 구현`
**🎨 FrontEnd** | 프론트엔드 관련 | `PROJ-21 FrontEnd: 메인 페이지 UI 개선`
**🐞 BugFix** | 버그 수정 | `PROJ-42 BugFix: 로그인 실패 시 에러 메시지 수정`
**📝 Docs** | 문서 작성 및 수정 | `PROJ-56 Docs: README 설치 가이드 업데이트`
**🔨 Refactor** | 코드 리팩토링 | `PROJ-34 Refactor: 결제 코드 구조 개선`
**🚀 Deploy** | 배포 관련 | `PROJ-45 Deploy: 운영 환경 배포 스크립트 수정`

### 작성 원칙
* 50자 이내로 간결하게 작성
* 첫 글자는 대문자
* 마침표 사용하지 않음
* 명령형으로 작성 ("추가했다" X, "추가" O)
* Jira 키 포함: `PROJ-3 Feature: …` 형태

**좋은 예시**
```
PROJ-3 Feature: JWT 기반 사용자 인증 시스템 구현
PROJ-42 BugFix: 회원가입 시 이메일 중복 검사 오류 수정
```

---

## Pull Request 규칙

### PR 제목
* 커밋 메시지와 동일한 형식 사용
* 작업 내용을 한 줄로 요약

### PR 설명 템플릿
```
## 🔗 관련 이슈
- 연결된 이슈 번호 작성 (예: Closes #101)

## 📝 작업 내용
- 이번 PR에서 구현/수정한 기능을 간단히 작성

## 🔍 변경 이유
- 왜 이 변경이 필요한지 간단히 작성

## 💬 리뷰 포인트
- 리뷰어가 집중해서 확인해야 할 사항
```

### 코드 리뷰 가이드라인

**리뷰 규칙**
* **필수**: 최소 1명 이상의 승인 필요
* **조건**: 모든 CI/CD 체크 통과 후 머지
* **관점**: 코드 스타일, 로직, 성능, 보안 관점에서 리뷰

**주요 체크 포인트**
* 요구사항을 정확히 구현했는가?
* 코드가 읽기 쉽고 이해하기 쉬운가?
* 코딩 컨벤션을 준수했는가?
* 에러 핸들링이 적절한가?

**리뷰 코멘트 작성**
* **건설적으로**: 구체적인 개선 방안 제시
* **질문 형태로**: "이 부분을 이렇게 바꾸면 어떨까요?"

---

## 전체 워크플로우 (Jira 연동)
```bash
# 1. Jira에서 이슈 생성 (PROJ-3: 사용자 대시보드 구현)
# 2. Jira에서 "브랜치 생성" 클릭 또는 로컬에서 브랜치 생성

# 3. 로컬에서 작업 시작
git fetch origin
git checkout -b feature/PROJ-3-user-dashboard develop

# 4. 개발 및 커밋
git add .
git commit -m "PROJ-3 Feature: 대시보드 기본 구조 구현"
git commit -m "PROJ-3 Feature: 사용자 정보 표시 컴포넌트 추가"
git push origin feature/PROJ-3-user-dashboard

# 5. GitHub PR 생성
# 제목: "PROJ-3 Feature: 사용자 대시보드 구현"
# 설명: PR 템플릿 사용

# 6. 코드 리뷰 및 승인 대기
# 7. CI/CD 통과 확인
# 8. develop 브랜치로 머지

# 9. 브랜치 정리
git checkout develop
git pull origin develop
git branch -d feature/PROJ-3-user-dashboard
git push origin --delete feature/PROJ-3-user-dashboard

# 10. Jira 이슈 자동으로 "Done"으로 이동 (연동 설정 시)
```

### 시나리오별 예시

#### **🚀 기능 개발 시나리오**
```bash
# Jira: PROJ-15 "메인 페이지 반응형 UI"
git checkout -b feature/PROJ-15-responsive-main develop
git commit -m "PROJ-15 FrontEnd: 모바일 반응형 레이아웃 구현"
git commit -m "PROJ-15 FrontEnd: 태블릿 화면 대응 추가"
# PR 생성: "PROJ-15 FrontEnd: 메인 페이지 반응형 UI 구현"
```

#### **🐞 버그 수정 시나리오**
```bash
# 긴급 버그 발생
git checkout -b hotfix/login-session-error main
git commit -m "PROJ-42 BugFix: 세션 만료 시 자동 로그아웃 처리"
# PR 생성: "PROJ-42 BugFix: 로그인 세션 오류 수정"
# main과 develop 모두에 머지
```

#### **📝 문서 업데이트 시나리오**
```bash
git checkout -b docs/api-documentation develop
git commit -m "PROJ-56 Docs: 사용자 API 엔드포인트 문서 추가"
# PR 생성: "PROJ-56 Docs: API 문서 업데이트"
```

---

## 주의사항

### 금지사항
* `main` 브랜치에 직접 푸시 금지
* 의미 없는 커밋 메시지 (`fix`, `update` 등)
* 너무 큰 단위의 커밋 (여러 기능을 한 번에)

### 권장사항
* PR 전 셀프 리뷰 실시
* 브랜치 머지 후 즉시 삭제
* 작은 단위로 PR 생성 (300라인 이내 권장)
* 리뷰 시 긍정적 피드백도 함께 제공
* 작은 단위의 의미 있는 커밋
* 커밋 전 코드 스타일 검사

### 팁
* Jira 이슈와 GitHub 이슈/PR을 연결하여 추적성 확보
* 브랜치명과 커밋 메시지에 일관된 Jira 키 사용
* 정기적으로 develop 브랜치와 통합하여 충돌 최소화