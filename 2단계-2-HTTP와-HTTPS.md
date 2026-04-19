# 2-2. HTTP와 HTTPS

> **웹의 기본 프로토콜**. 요청/응답 구조, 상태 코드, 헤더, 버전별 차이, TLS까지. 면접에서 "상태 코드 410은 뭐예요?" 같은 질문도 즉답해야 한다.

* * *

## 1. HTTP 요청/응답 구조

### 1-1. 요청 메시지

```
GET /users/1 HTTP/1.1                      ← Request Line
Host: api.example.com                      ← Headers
Authorization: Bearer eyJhbGci...
Content-Type: application/json
Accept: application/json

{"filter": "active"}                       ← Body (선택)
```

- **Request Line**: 메서드 + 경로 + 버전
- **Headers**: 키-값. 빈 줄로 body와 구분
- **Body**: POST/PUT 등에서 데이터

### 1-2. 응답 메시지

```
HTTP/1.1 200 OK                            ← Status Line
Content-Type: application/json
Cache-Control: max-age=60
Content-Length: 42

{"id": 1, "name": "Alice"}                 ← Body
```

### 1-3. 무상태성 (Stateless)

각 요청은 **독립적**. 서버는 이전 요청을 기억할 의무가 없다. 세션이 필요하면 **쿠키**(클라이언트 저장) 또는 서버 측 세션 저장소로 상태를 관리한다.

무상태성은 **수평 확장**(서버를 여러 대로 늘리는 것)을 쉽게 만든다 — 어느 서버가 받아도 같은 결과.

* * *

## 2. HTTP 메서드

### 2-1. 주요 메서드

| 메서드 | 용도 | 안전성 | 멱등성 |
|---|---|---|---|
| `GET` | 조회 | O | O |
| `HEAD` | 헤더만 조회 | O | O |
| `OPTIONS` | 허용 메서드 조회 | O | O |
| `POST` | 생성, 액션 | X | X |
| `PUT` | 전체 교체 | X | O |
| `PATCH` | 부분 수정 | X | X (설계에 따라) |
| `DELETE` | 삭제 | X | O |

### 2-2. 안전성 (Safety)

**서버 상태를 변경하지 않음**. `GET`으로 카운터를 증가시키거나 하면 안 된다. 프리페치, 프리로드, 크롤러가 마음대로 호출할 수 있기 때문.

### 2-3. 멱등성 (Idempotency)

**같은 요청을 여러 번 보내도 결과가 같음**. 네트워크 문제로 재시도할 수 있는 메서드여야 한다.

- `PUT /users/1 {name:"A"}` → 몇 번 보내도 최종 상태는 동일
- `POST /users {name:"A"}` → 매번 새 사용자 생성, 멱등 아님

### 2-4. ⚠️ 함정: PATCH는 멱등일 수도 아닐 수도

`PATCH {age: 30}`처럼 특정 값을 치환하는 건 멱등. 하지만 `PATCH {$inc: age 1}`처럼 증감은 비멱등. **설계에 따라 다르다**.

* * *

## 3. 상태 코드

### 3-1. 카테고리

| 코드 | 의미 |
|---|---|
| 1xx | 정보 (거의 안 씀) |
| 2xx | 성공 |
| 3xx | 리다이렉트 |
| 4xx | 클라이언트 오류 |
| 5xx | 서버 오류 |

### 3-2. 주요 코드

**2xx**:
- `200 OK`: 정상
- `201 Created`: 생성됨 (Location 헤더로 새 리소스 가리키기)
- `204 No Content`: 성공했지만 본문 없음

**3xx**:
- `301 Moved Permanently`: 영구 이동. 브라우저가 북마크까지 갱신
- `302 Found`: 임시 이동
- `304 Not Modified`: 조건부 요청 성공, 캐시 유효

**4xx**:
- `400 Bad Request`: 요청 형식 오류
- `401 Unauthorized`: **인증** 안 됨 (이름과 달리 "인가" 아님)
- `403 Forbidden`: 인증은 됐는데 **권한** 없음
- `404 Not Found`: 리소스 없음
- `409 Conflict`: 현재 상태와 충돌 (버전 불일치 등)
- `410 Gone`: 영구 삭제됨 (404와 달리 "다시는 없을 것")
- `422 Unprocessable Entity`: 형식은 맞는데 내용이 잘못됨 (validation)
- `429 Too Many Requests`: 속도 제한 (Rate Limit)

**5xx**:
- `500 Internal Server Error`: 서버 일반 오류
- `502 Bad Gateway`: 게이트웨이가 업스트림으로부터 나쁜 응답
- `503 Service Unavailable`: 일시 불가 (점검, 과부하)
- `504 Gateway Timeout`: 업스트림 응답 없음

### 3-3. ⚠️ 함정: 401 vs 403

- `401`: "**누구인지 모르겠어**" → 로그인해라
- `403`: "**누구인지는 알겠는데 권한이 없어**" → 로그인해도 안 됨

FE에서 분기 처리가 달라진다. 401은 로그인 페이지로, 403은 "권한 없음" 페이지로.

* * *

## 4. 주요 헤더

### 4-1. 요청 헤더

- `Host`: 가상 호스팅용 목적지 (HTTP/1.1 필수)
- `Authorization`: 인증 정보 (`Bearer <token>`, `Basic <base64>`)
- `Content-Type`: body 타입 (`application/json`, `multipart/form-data`)
- `Accept`: 받고 싶은 타입 (`application/json`)
- `Cookie`: 쿠키 전송
- `Origin`: 요청 출처 (CORS 판단용)
- `Referer`: 이 요청을 발생시킨 페이지 URL (오타 historically)
- `User-Agent`: 클라이언트 식별
- `Accept-Encoding`: 수락하는 압축 (`gzip, br`)

### 4-2. 응답 헤더

- `Content-Type`: body 타입
- `Content-Encoding`: 압축 알고리즘 (`gzip`, `br`)
- `Set-Cookie`: 쿠키 설정
- `Cache-Control`: 캐시 정책 (2-9 챕터)
- `ETag`, `Last-Modified`: 조건부 요청용
- `Access-Control-*`: CORS (2-8 챕터)
- `Location`: 3xx 리다이렉트 대상
- `Strict-Transport-Security`: HSTS

### 4-3. Content-Type 실전 예시

- `application/json`: REST API의 대부분
- `application/x-www-form-urlencoded`: 전통 HTML form
- `multipart/form-data`: 파일 업로드
- `text/html`, `text/css`, `application/javascript`: 웹 리소스
- `application/octet-stream`: 바이너리 (브라우저에서 다운로드 유도)

* * *

## 5. HTTP 버전별 차이

### 5-1. HTTP/1.1

1997년. 현재도 가장 널리 쓰인다.

- **Keep-Alive**: 하나의 TCP 연결로 여러 요청 처리
- **Pipelining**: 여러 요청을 동시에 보낼 수 있음 — but, **HOL Blocking** 문제로 거의 비활성화
- **HOL Blocking (Head-of-Line)**: 파이프라이닝에서 앞선 요청이 느리면 뒤 요청도 전부 기다림

### 5-2. HTTP/2

2015년. 바이너리 프로토콜, 획기적 성능 개선.

- **멀티플렉싱**: 하나의 TCP 연결에서 여러 요청을 **병렬로 섞어** 전송. 애플리케이션 레이어의 HOL Blocking 해결
- **헤더 압축 (HPACK)**: 중복 헤더를 압축
- **서버 푸시**: 클라이언트 요청 없이 리소스 전송 (대부분 브라우저가 비활성화)
- **바이너리 포맷**: 파싱 빠름

⚠️ **TCP 레벨 HOL Blocking은 남아 있다** — TCP 패킷 하나가 손실되면 뒤의 모든 HTTP/2 스트림이 대기.

### 5-3. HTTP/3

2022년 RFC. **UDP 위 QUIC** 기반.

- **TCP 레벨 HOL 해결**: UDP라 패킷 손실이 다른 스트림에 영향 없음
- **연결 수립이 빠름**: TLS와 TCP 핸드셰이크를 합쳐 0-RTT ~ 1-RTT
- **연결 마이그레이션**: Wi-Fi → LTE 전환 시 연결 유지 (QUIC Connection ID)

### 5-4. 버전 비교표

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| 전송 | TCP | TCP | **UDP (QUIC)** |
| 멀티플렉싱 | X | O | O |
| HOL (앱) | O | X | X |
| HOL (전송) | - | O | X |
| 헤더 압축 | X | HPACK | QPACK |
| 포맷 | 텍스트 | 바이너리 | 바이너리 |

* * *

## 6. HTTPS와 TLS

### 6-1. HTTPS = HTTP over TLS

HTTP는 평문. TLS는 HTTP를 **암호화·인증**해서 감싼다.

- **기밀성**: 도청 방지
- **무결성**: 변조 감지
- **인증**: 서버가 정말 그 도메인의 주인임을 인증

### 6-2. TLS 1.3 핸드셰이크

```
클라이언트                          서버
   │─── ClientHello ─────────→│   (지원 암호 스위트, keyshare)
   │                          │
   │←── ServerHello ──────────│   (선택한 암호, keyshare, 인증서, Finished)
   │                          │
   │─── Finished ────────────→│
   │═══ 암호화된 데이터 ══════│
```

**1-RTT로 완료**. TLS 1.2는 2-RTT였다.

### 6-3. 0-RTT (재연결)

이전 연결에서 공유한 키로 **첫 패킷부터 암호화된 데이터 전송**. 빠르지만 **재전송 공격(replay)**에 취약 → 멱등 요청에만 허용.

### 6-4. 인증서 체인

```
Root CA (브라우저에 내장)
  ↓ 서명
Intermediate CA
  ↓ 서명
서버 인증서 (example.com)
```

브라우저는 서버 인증서를 받으면 **체인을 역으로 거슬러 올라가 Root CA까지 검증**. Root CA가 브라우저/OS에 신뢰 목록으로 내장돼 있다.

### 6-5. SNI (Server Name Indication)

하나의 IP에 여러 도메인이 호스팅될 때, **어느 도메인의 인증서를 내려줘야 할지** 알려주는 확장. TLS 핸드셰이크 초반에 평문으로 도메인명이 노출된다.

**ESNI / ECH** (Encrypted Client Hello): SNI를 암호화하는 새 표준.

### 6-6. HSTS (HTTP Strict Transport Security)

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

서버가 "앞으로 1년간은 HTTPS로만 오세요"라고 선언. 브라우저가 HTTP 요청을 자동으로 HTTPS로 변환한다. 중간자 공격에서 강제 HTTP 다운그레이드를 막는다.

* * *

## 7. HTTP 메시지 전송 최적화

### 7-1. 압축

서버가 `Content-Encoding`으로 압축을 명시. 브라우저는 `Accept-Encoding`으로 수락 가능 알고리즘 전달.

- `gzip`: 널리 지원
- `br` (Brotli): 더 나은 압축률, HTTPS 환경에서 지원

### 7-2. Connection: keep-alive

HTTP/1.1 기본. 연결 재사용으로 handshake 비용 절감.

### 7-3. Range 요청

```
Range: bytes=1000-2000
```

파일의 일부만 받기. 영상 탐색, 이어받기.

* * *

## 연습 문제

1. 멱등성과 안전성의 차이를, 각 메서드별로 예시를 들어 설명하라.
2. 로그인 후 특정 페이지에 접근할 때 권한이 없는 상황에서 401과 403 중 어느 것이 적절한가?
3. HTTP/1.1의 HOL Blocking과 HTTP/2의 HOL Blocking이 어느 계층에서 발생하는지 구분하라.
4. HTTP/3이 UDP 위에서 신뢰성을 제공할 수 있는 구조를 설명하라.
5. TLS 1.3 핸드셰이크가 1-RTT에 완료되는 이유를 TLS 1.2와 비교해 설명하라.
6. HSTS가 중간자 공격을 막는 원리를 설명하라.
7. `PATCH` 메서드가 멱등일 수도 비멱등일 수도 있는 예시를 들어라.

* * *

## 연습 문제 정답

### 1. 멱등성 vs 안전성

- **안전**: 서버 상태 불변. `GET`, `HEAD`, `OPTIONS`.
- **멱등**: 여러 번 호출해도 최종 상태 동일. 안전한 메서드 + `PUT`, `DELETE`.
- `POST`: 안전 X, 멱등 X (매번 새 리소스 생성).
- `PATCH`: 안전 X, 멱등은 설계에 따라.

### 2. 401 vs 403

**인증은 되어 있는 상태**이므로 `403 Forbidden`. 401은 "토큰이 없거나 유효하지 않음"이다.

### 3. HOL Blocking 계층

- **HTTP/1.1**: 애플리케이션 레이어 (HTTP 요청 순서)
- **HTTP/2**: 전송 레이어 (TCP 패킷 손실)
- **HTTP/3 (QUIC)**: 둘 다 해결 (스트림별 독립)

### 4. HTTP/3의 신뢰성

QUIC이 UDP 위에서 **순서 번호, 재전송, 혼잡 제어**를 앱 레이어에서 구현. TCP의 기능을 스트림 단위로 복원하면서 HOL Blocking은 없앴다.

### 5. TLS 1.3이 1-RTT인 이유

TLS 1.3은 ClientHello에 **이미 keyshare를 포함**해서 보낸다. 서버는 ServerHello에서 자신의 keyshare를 붙여 바로 대칭키를 도출 → 한 번 왕복으로 암호화 준비 완료. TLS 1.2는 키 교환을 별도로 해서 2-RTT 필요.

### 6. HSTS

`max-age` 동안 브라우저가 **모든 HTTP 요청을 자동으로 HTTPS로 변환**. 중간자가 HTTP로 다운그레이드하려 해도 브라우저가 HTTP 연결을 시도조차 하지 않으므로 가로챌 수 없다.

### 7. PATCH 멱등 예시

- **멱등**: `PATCH /user/1 {age: 30}` — 몇 번 보내도 최종 age는 30
- **비멱등**: `PATCH /user/1 {$inc: {age: 1}}` — 호출할 때마다 age가 1씩 증가

* * *

## 체크리스트

- [ ] HTTP 요청/응답 메시지 구조를 그릴 수 있다
- [ ] HTTP의 무상태성과 그 이점을 안다
- [ ] 주요 메서드와 안전성/멱등성을 표로 그릴 수 있다
- [ ] 주요 상태 코드 (2xx, 3xx, 4xx, 5xx)를 즉답할 수 있다
- [ ] 401과 403의 차이를 안다
- [ ] 주요 헤더 10개 이상의 용도를 안다
- [ ] HTTP/1.1, HTTP/2, HTTP/3의 차이를 안다
- [ ] 멀티플렉싱과 HOL Blocking을 설명할 수 있다
- [ ] HTTP/3이 UDP 위에서 동작하는 이유를 안다
- [ ] TLS 1.3 핸드셰이크가 1-RTT인 이유를 안다
- [ ] 인증서 체인 검증 과정을 안다
- [ ] HSTS의 역할을 안다

* * *

**이전**: [2-1. 네트워크 기초](2단계-1-네트워크-기초) | **다음**: [2-3. 통신 프로토콜과 API 스타일](2단계-3-통신-프로토콜과-API-스타일)
