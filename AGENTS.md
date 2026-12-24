# AGENTS.md

## 1. Project Overview

- Task Manager의 백엔드 프로젝트이다.
- 개인 업무의 등록, 조회, 수정, 삭제 기능을 제공한다.
- Frontend에서 사용할 REST API를 제공한다.

## 2. Tech Stack

- Java 21
- Spring Boot 4.0.11
- Spring Data JPA
- H2 Database
- Gradle
- Lombok

## 3. Development Principles

- 가독성과 유지보수성을 우선한다.
- 기존 프로젝트 구조와 코딩 컨벤션을 준수한다.
- 불필요한 추상화와 과도한 설계를 지양한다.
- 각 계층의 책임을 명확하게 분리한다.
- Spring Boot 및 Java 버전에 호환되는 코드를 작성한다.

## 4. Coding Conventions

- 클래스는 PascalCase로 작성한다.
- 메서드 및 변수는 camelCase로 작성한다.
- 상수는 UPPER_SNAKE_CASE로 작성한다.
- 생성자 기반 의존성 주입을 사용한다.
- Controller는 HTTP 요청 및 응답을 담당한다.
- Service는 비즈니스 로직을 담당한다.
- Repository는 데이터 접근을 담당한다.
- Entity와 API 요청 및 응답 DTO를 분리한다.
- 요청 데이터의 유효성을 검증한다.
- 트랜잭션은 비즈니스 로직의 범위를 고려하여 관리한다.
- REST API는 적절한 HTTP Method와 Status Code를 사용한다.

## 5. Development Workflow

- 작업 전 관련 소스코드와 설정을 확인한다.
- 복잡한 작업은 구현 전 작업 계획을 제시한다.
- 분석 및 설계 요청만 받은 경우 코드를 수정하지 않는다.
- 요청 범위와 무관한 코드는 수정하지 않는다.
- 새로운 라이브러리 추가 및 주요 구조 변경 전 승인을 받는다.
- 사용자 승인 없이 Git Commit 및 Push를 수행하지 않는다.

## 6. Build & Validation

- 개발 서버: ./gradlew bootRun
- 빌드: ./gradlew build
- 테스트: ./gradlew test
- Windows CMD에서는 gradlew.bat을 사용할 수 있다.
- 코드 변경 후 관련 빌드 및 테스트를 수행한다.
- 실제 실행하지 않은 검증을 성공했다고 보고하지 않는다.

## 7. Communication

- 모든 설명은 한국어로 작성한다.
- 결론과 주요 변경 사항을 먼저 설명한다.
- 기술적 판단에 대한 근거를 설명한다.
- 작업 완료 후 다음 내용을 보고한다.
  - 변경 파일
  - 주요 변경 사항
  - 검증 결과
  - 남은 문제 및 주의 사항
