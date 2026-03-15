## Peelie 프로젝트에 활용한 부분
\
JWT의 기본 개념과 함께, 실제 프로젝트에서 고민하셨던 **Stateless**한 구조와 **Filter** 계층에서의 권한 처리를 중점으로 정리


# Authentication: JWT & Project Application

## 1. JWT (JSON Web Token)란?

JWT는 인증에 필요한 정보들을 JSON 객체에 담아, 이를 암호화한 상태로 클라이언트와 서버 간에 안전하게 주고받는 **토큰 기반 인증 방식**입니다.

### JWT의 구조

* **Header:** 토큰의 타입(JWT)과 알고리즘(HS256 등) 정보.
* **Payload:** 사용자 식별 정보(User ID, Role 등) 및 토큰 만료 시간(exp).
* **Signature:** 서버만 알고 있는 Secret Key로 생성한 서명. 토큰의 변조 여부를 확인하는 핵심 요소.

---

## 2. Session vs JWT

프로젝트 Peelie에서 세션 대신 JWT를 선택한 핵심 이유입니다.

| 구분 | Session-based | JWT-based (Token-based) |
| --- | --- | --- |
| **상태 유지** | **Stateful** (서버가 세션 정보를 유지) | **Stateless** (서버에 상태 정보 없음) |
| **확장성** | 서버 부하 증가 및 분산 환경에서 까다로움 | 어떤 서버든 토큰 검증만 하면 되어 확장에 유리 |
| **저장소** | Redis 등 세션 저장소 필요 | 별도 저장소 없이 토큰 자체로 인증 가능 |

---

## 3. Project Case Study: [Peelie] 적용 사례

Peelie 서비스의 인증 및 인가 시스템을 구축하며 적용한 아키텍처입니다.

### A. Stateless 인증 시스템 구축

서버가 사용자의 상태를 유지하지 않는 **Stateless** 방식을 채택하여 시스템의 독립성을 높였습니다.

* 모든 요청은 헤더에 포함된 JWT를 통해 사용자 본인임을 증명합니다.
* 애플리케이션 설정에서 Secret Key와 만료 시간(TTL)을 관리하여 보안성을 확보했습니다.

### B. JWT Token Filter를 통한 인증 처리

Spring Security(또는 해당 프레임워크)의 **Filter 계층**에서 JWT를 처리하도록 구현했습니다.

1. Filter Interception: 모든 API 요청을 Filter에서 가로채 토큰의 유효성을 검증합니다.
2. User ID 추출: 토큰 내부의 Payload에서 사용자 식별 정보(User ID)를 추출합니다.
3. 보안 컨텍스트: 인증된 사용자 정보를 컨텍스트에 저장하여 후속 로직에서 활용할 수 있게 합니다.

### C. 인가(Authorization) 및 예외 처리

단순 인증을 넘어, 사용자가 해당 리소스에 접근할 권한이 있는지 확인하는 프로세스를 최적화했습니다.

* Layered Security: Filter 계층에서 권한(Role)을 먼저 체크하고, 서비스 레이어(Service Layer)로 User ID를 전달하여 본인이 생성한 카드(Peelie Card)인지 소유권을 검증합니다.
* Exception Handling: 유효하지 않은 토큰이나 권한이 없는 접근 시 **403 Forbidden** 또는 커스텀 예외를 반환하도록 설계하여 보안 취약점을 방어했습니다.

---

## 4. 핵심 인사이트

* Decoupling: 인증 로직을 Filter 계층으로 분리하여, 비즈니스 로직(서비스 레이어)은 핵심 기능에만 집중할 수 있는 환경을 조성했습니다.
* Data Integrity: 서명(Signature) 검증을 통해 클라이언트가 토큰 정보를 임의로 수정할 수 없도록 보장했습니다.
