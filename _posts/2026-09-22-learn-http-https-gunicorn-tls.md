---
layout: post
title: "HTTP, HTTPS, TLS, gunicorn이 각각 무엇인지"
description: "HTTP, TLS, HTTPS, gunicorn이 각각 어떤 역할을 하는지 정리했다. 400이 난 경위는 중심 글에 있다."
categories: [http]
tags: [http, https, gunicorn, tls]
toc: true
mermaid: true
date: 2026-09-22 11:00:00 +0900
---

이 글은 [문제 발생에서 문제 해결까지](/http/grok-terminal-api-not-ssh/)의 문제 해결 다음에 이어집니다. 정리로 돌아가려면 [그 글](/http/grok-terminal-api-not-ssh/)을 보면 됩니다.

네 단어의 뜻을 정리한 글이다. 5056 포트에서 400이 난 경위는 중심 글에, 로그 바이트를 읽는 법은 [내가 챙길 것 3가지](/http/junior-tips-first-byte-and-loopback/)에 있다.

## 1. 도입

> HTTP는 요청과 응답을 주고받는 약속이고, 거기에 암호화인 TLS를 얹으면 HTTPS가 된다. gunicorn은 파이썬 앱을 실행해 요청을 처리하는 서버 프로그램이다.
{: .wn-lede }

```mermaid
flowchart LR
  guest["브라우저"] --> note["HTTP 요청"]
  note --> lock["TLS 암호화"]
  lock --> door["서버"]
  door --> manager["gunicorn 관리자"]
  manager --> cook["워커"]
  cook --> page["대시보드 페이지"]
```

## 2. 헷갈리는 지점

이름이 섞이는 지점만 정리한다.

| 헷갈리는 생각 | 실제 |
| --- | --- |
| HTTPS는 HTTP와 전혀 다른 언어다 | HTTPS는 HTTP를 TLS 위에 올린 것이다. 요청 형식은 같고, 암호화가 붙었을 뿐이다 |
| TLS와 SSL은 다른 것 두 개다 | SSL은 예전 이름이다. 지금 쓰는 것은 TLS다. 인증서를 SSL 인증서라고 부르기도 한다 |
| `https://`만 입력하면 어떤 포트든 안전해진다 | 그 포트가 TLS 연결을 받을 준비가 되어 있어야 한다 |
| 400은 비밀번호가 틀려서 난다 | 400번대는 요청 쪽 형식이 잘못됐다는 뜻이다. 비밀번호 확인 전에 날 수 있다 |
| gunicorn을 켜면 암호화가 생긴다 | gunicorn은 파이썬 앱을 실행하는 서버다. 암호화(TLS)는 따로다 |
| 워커를 많이 두면 무조건 빠르다 | 기본 워커 1개는 요청 1개만 처리한다. 워커를 늘리면 메모리 사용량도 늘어난다 |

## 3. 네 단어 정리

### 3-1. 순서대로 보기

**이전**

```text
http, https, tls, gunicorn  →  약자 네 개
```

**이후**

```text
HTTP 요청 → TLS 암호화 → 주소창의 https
gunicorn 관리자 + 워커 → 파이썬 대시보드
```

#### HTTP — 요청과 응답의 약속

HTTP는 클라이언트가 먼저 요청을 보내는 약속이다. 브라우저가 클라이언트이고 서버가 응답한다. 서버는 요청과 요청 사이에 "아까 그 클라이언트"를 자동으로 기억하지 않는다. 그래서 상태가 없는(stateless) 방식이라고 한다. 로그인 상태는 쿠키 같은 추가 정보로 이어 붙인다.

- **요청:** `GET`은 가져오기, `POST`는 입력값을 보내기.
- **응답:** 숫자 상태 코드가 붙는다.

| 코드 | 뜻 |
| --- | --- |
| 200 | 성공 |
| 400 | 요청 형식이 잘못됨 |
| 404 | 주소는 왔지만 해당 페이지가 없음 |

```text
GET / HTTP/1.1
Host: 00.00.00.000:5056
```

잘 알려진 기본 포트는 HTTP 80번, HTTPS 443번이다. 이 대시보드는 그 대신 5056번 포트를 열었다.

#### TLS — 암호화

TLS는 오가는 데이터를 지키는 약속이다. 웹만의 것이 아니고 메일에도 쓸 수 있다. 웹에서는 세 가지를 지킨다.

1. **남이 읽지 못하게** (암호화)
2. **몰래 고치지 못하게** (무결성)
3. **접속한 서버가 맞는지 확인** (인증)

인증서는 서버의 신분을 증명하는 문서다. 신뢰하는 기관이 도메인 주인이라고 적어 준다. 도메인 없이 IP만으로는 그 인증서를 받기 어렵다.

암호화 연결을 시작할 때 주고받는 첫 메시지를 TLS 핸드셰이크라고 한다. 첫 바이트가 `\x16`이면 "TLS 연결을 시작한다"는 뜻이다. 바이트를 나눠 읽는 법은 이전 글에 있다.

#### HTTPS — HTTP에 TLS를 얹은 것

HTTPS는 새 언어가 아니다. 같은 HTTP 요청을 TLS로 암호화해서 보낸다. 주소는 `https`로 시작하고 기본 포트는 443이다.

```text
https  =  HTTP  +  TLS
```

[RFC 2818](https://datatracker.ietf.org/doc/html/rfc2818)에 따르면 HTTP 서버가 기대하는 첫 데이터는 요청 줄이고, TLS 서버가 기대하는 첫 데이터는 ClientHello다. 그래서 같은 포트가 두 방식을 한꺼번에 받지 못한다.

#### gunicorn — 관리자 프로세스와 워커

파이썬 앱 코드만으로는 포트를 열어 요청을 받을 수 없다. 그 일을 하는 게 gunicorn이다.

- **관리자(arbiter):** 워커 수를 관리한다. 요청을 직접 처리하지 않는다.
- **워커(worker):** 요청을 받아 파이썬 함수를 호출하고 응답을 돌려준다.
- **WSGI:** 서버와 파이썬 앱이 요청을 주고받는 약속이다. gunicorn은 `app(environ, start_response)`처럼 앱을 호출한다.

기본 워커(sync worker)는 한 번에 요청 1개만 처리한다. gunicorn 문서는 워커 수를 보통 CPU 코어당 2~4개부터 보라고 한다. 워커를 하나 늘릴 때마다 앱을 통째로 올리는 프로세스가 생겨 메모리가 늘어난다. `Starting gunicorn 23.0.0`은 서버 프로그램을 바꿨다는 뜻이지, 암호화를 켰다는 뜻이 아니다.

### 3-2. 질문과 답 정리

#### 라운드 A — 400은 어느 단계에서 났나?

**질문 A1.** 로그인 검사가 있는데, 그 함수를 고쳐도 어떤 400은 그대로일 수 있는가?

**모범 답.** 서버가 먼저 요청이 HTTP 형식인지 확인한다. `\x16`으로 시작하는 TLS 핸드셰이크는 HTTP 요청이 아니라서 비밀번호 검사까지 가지 못한다. 고칠 곳은 로그인 함수가 아니라 포트 설정이다.

#### 라운드 B — 워커를 늘리면 암호화가 해결되나?

**질문 B1.** 워커를 10개로 늘리고 gunicorn을 재시작하면, `https://아이피:5056` 400이 사라지는가?

**모범 답.** 사라지지 않는다. 워커는 이미 통과한 요청을 나눠 처리하는 역할이다. 400은 그 전에 난다. 필요한 것은 그 포트가 TLS 연결을 받게 하는 것(도메인과 인증서)이거나, 브라우저 대신 평문 HTTP로 API를 호출하는 것이다.

## 4. 배운 점

### 개념 정리

MDN에서 HTTP 세션은 연결을 열고, 요청을 보내고, 상태 코드와 본문이 담긴 응답을 받는 세 단계다. Cloudflare 기준으로 HTTPS는 그 HTTP를 TLS 위에서 쓰는 것이다.

### 실무 관례

개발용 서버로 혼자 받던 것을 gunicorn으로 바꾸는 것은 흔한 다음 단계다. 그다음은 도메인과 공개 인증서다. IP만 연 HTTP는 임시로 쓰는 방식이다.

### 확인에 쓴 자료

- [MDN — Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN — A typical HTTP session](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Session)
- [Cloudflare — What is TLS?](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/)
- [Cloudflare — What is HTTPS?](https://www.cloudflare.com/learning/ssl/what-is-https/)
- [RFC 2818 — HTTP Over TLS](https://datatracker.ietf.org/doc/html/rfc2818)
- [Gunicorn — Design](https://gunicorn.org/design/)
- [Gunicorn — Run](https://gunicorn.org/run/)
