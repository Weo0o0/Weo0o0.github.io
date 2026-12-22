---
layout: post
title: "보안 관제 × 블로그를 고쳤는데 왜 그대로일까, 쿠키와 캐시를 구분해보기"
description: "브라우저 캐시 때문에 옛 화면을 본 일상 사례에서 출발해, 쿠키와 캐시의 차이와 보안 관제에서 각각 어떻게 보이는지 정리한 학습 노트다."
categories: [security]
tags: [security, browser, cookie, cache, session, detection]
toc: true
mermaid: true
date: 2026-12-22 23:58:00 +0900
---

> 캐시는 "옛 화면을 다시 보여주는 것"이고, 쿠키는 "내가 누구인지 서버에 알려주는 것"이다. 둘을 섞으면 장애 대응도, 보안 판단도 어긋난다.
{:.wn-lede}

## 도입

블로그를 고치고 배포까지 끝냈는데, 내 브라우저에서는 바뀐 게 하나도 보이지 않았다. 서버는 새 페이지를 주고 있는데 화면은 옛날 그대로였다.

원인은 브라우저 캐시였다. 강력 새로고침을 하자 바로 새 화면이 나왔다.

여기서 궁금해졌다. 캐시와 쿠키는 둘 다 "브라우저에 저장되는 것"인데, 보안 관제에서는 왜 다르게 봐야 할까. 일상에서 겪는 상황으로 나눠 정리해본다.

## 트러블슈팅

### 상황 1. 고쳤는데 그대로 보인다 — 캐시

캐시(cache)는 이미지, 스크립트, 페이지 같은 응답을 브라우저가 저장해두고 다시 쓰는 것이다. 서버까지 가지 않으니 빠르지만, 저장해둔 옛 응답을 보여주면 "고쳤는데 안 바뀌었다"가 된다.

일상 비유로는 냉장고에 넣어둔 반찬과 비슷하다. 새로 만든 반찬이 있어도, 냉장고에 있던 옛 반찬을 먼저 꺼내 먹으면 맛이 그대로다.

관제 관점에서는 이게 **로그의 공백**으로 보인다. 사용자가 캐시로 페이지를 열면 서버에는 요청이 남지 않는다. "접속 기록이 없으니 안 들어온 것"이 아니라, "서버를 거치지 않고 본 것"일 수 있다.

### 상황 2. 로그인했는데 자꾸 풀린다 — 쿠키

쿠키(cookie)는 서버가 브라우저에 맡겨두는 작은 값이다. 다음 요청 때 브라우저가 자동으로 같이 보내서, 서버가 "아까 로그인한 그 사람"을 알아본다. 로그인 상태를 유지하는 세션 쿠키가 대표적이다.

쿠키가 지워지거나 만료되면 로그인이 풀린다. 반대로 쿠키를 훔치면 비밀번호 없이 그 사람인 척할 수 있다. 세션 하이재킹이 이 구조를 노린다.

관제 관점에서는 쿠키 자체보다 **쿠키가 쓰이는 맥락**이 중요하다. 같은 세션 쿠키가 갑자기 다른 나라 IP, 다른 기기에서 쓰이면 탈취를 의심할 수 있다.

### 상황 3. 공용 PC에서 로그아웃했는데 불안하다 — 둘 다

도서관이나 PC방 컴퓨터에서 로그인했다가 로그아웃해도, 캐시에 페이지 사본이 남을 수 있고 쿠키가 완전히 지워지지 않을 수도 있다.

그래서 공용 PC에서는 시크릿 모드를 쓰거나, 사용 후 쿠키와 캐시를 함께 지우는 게 안전하다. 로그아웃 버튼 하나만으로는 브라우저에 남은 흔적까지 정리되지 않는다.

## 해결 과정

세 상황을 한 표로 나눠보면 구분이 쉬워진다.

| 구분 | 캐시 | 쿠키 |
|---|---|---|
| 저장하는 것 | 페이지·이미지·스크립트 같은 응답 | 세션 ID 같은 작은 값 |
| 목적 | 빠르게 다시 보여주기 | 서버가 나를 알아보기 |
| 일상 증상 | 고쳤는데 옛 화면이 보임 | 로그인이 유지되거나 풀림 |
| 보안 위험 | 민감한 페이지 사본이 남음 | 탈취되면 계정 도용으로 이어짐 |
| 관제에서 보이는 모습 | 서버 로그에 요청이 없음 | 같은 세션이 낯선 IP·기기에서 쓰임 |

구분하는 질문은 하나다. **"화면이 옛날 것인가, 내가 누구인지가 문제인가."** 전자면 캐시, 후자면 쿠키다.

### 직접 눌러보기

서버에는 새 화면이 배포됐지만 캐시에는 옛 화면이 남아 있는 상황을 재현한 데모다. 버튼을 눌러보면서 화면, 로그인 상태, 서버 로그가 각각 어떻게 달라지는지 확인해보자.

<div id="cookie-cache-demo" style="border:1px solid var(--main-border-color,#d9d9d9);border-radius:12px;padding:16px;margin:16px 0">
  <div id="ccd-screen" style="border:1px dashed var(--main-border-color,#d9d9d9);border-radius:8px;padding:12px;margin-bottom:12px"></div>
  <div style="display:flex;gap:6px;flex-wrap:wrap">
    <button type="button" data-ccd="visit">페이지 열기</button>
    <button type="button" data-ccd="hard">강력 새로고침</button>
    <button type="button" data-ccd="login">로그인</button>
    <button type="button" data-ccd="delcookie">쿠키 삭제</button>
    <button type="button" data-ccd="delcache">캐시 삭제</button>
  </div>
  <div id="ccd-log" style="margin-top:12px;font-size:0.9em;opacity:0.85;white-space:pre-line"></div>
</div>
<script>
(function () {
  var state = { cache: '옛 화면 (v1)', cookie: false, log: [] };
  var screen = document.getElementById('ccd-screen');
  var logBox = document.getElementById('ccd-log');
  function render(msg) {
    if (msg) state.log.unshift(msg);
    screen.innerHTML = '<strong>' + state.cache + '</strong><br>' +
      (state.cookie ? '로그인 상태: 로그인됨' : '로그인 상태: 안 됨');
    logBox.textContent = state.log.slice(0, 4).join('\n');
  }
  document.querySelectorAll('[data-ccd]').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var a = btn.getAttribute('data-ccd');
      if (a === 'visit') render('페이지 열기 → 캐시에 있는 옛 화면 표시. 서버 로그에는 요청이 남지 않는다');
      if (a === 'hard') { state.cache = '새 화면 (v2)'; render('강력 새로고침 → 캐시를 건너뛰고 서버에서 새 화면을 받는다'); }
      if (a === 'login') { state.cookie = true; render('로그인 → 서버가 세션 쿠키를 맡긴다'); }
      if (a === 'delcookie') { state.cookie = false; render('쿠키 삭제 → 로그인이 풀린다. 화면(캐시)은 그대로다'); }
      if (a === 'delcache') { state.cache = '새 화면 (v2)'; render('캐시 삭제 → 다음 방문 때 서버에서 새 화면을 받는다. 로그인은 유지된다'); }
    });
  });
  render('서버에는 새 화면(v2)이 배포돼 있지만, 캐시에는 옛 화면(v1)이 남아 있다');
})();
</script>

## 딥다이브

### 쿠키를 지키는 속성 세 가지

- `HttpOnly`: 자바스크립트가 쿠키를 읽지 못하게 막는다. XSS로 세션 쿠키를 훔치는 경로를 줄인다.
- `Secure`: HTTPS 연결에서만 쿠키를 보낸다. 평문으로 새는 것을 막는다.
- `SameSite`: 다른 사이트에서 온 요청에 쿠키를 붙일지 정한다. CSRF 공격을 줄이는 데 쓴다.

관제에서는 이 속성이 빠진 세션 쿠키가 보이면, 그 자체로 점검 대상이 된다.

### 캐시가 보안 문제가 되는 경우

개인정보가 담긴 페이지가 캐시에 남으면, 다음 사용자가 뒤로 가기만으로 그 화면을 볼 수 있다. 그래서 민감한 응답에는 `Cache-Control: no-store` 같은 헤더로 저장을 막는다.

반대로 정적 파일은 캐시를 길게 잡는 게 좋다. 문제는 캐시 자체가 아니라, **무엇을 캐시해도 되는지**를 정하지 않는 것이다.

### 탐지 관점에서 챙길 신호

```mermaid
flowchart TD
    A[이상 징후] --> B{화면이 옛날 것인가}
    B -->|예| C[캐시 문제: 서버 로그 공백 확인]
    B -->|아니오| D{같은 세션이 낯선 곳에서 쓰이는가}
    D -->|예| E[쿠키 탈취 의심: IP·기기 변화 확인]
    D -->|아니오| F[쿠키 만료·삭제 여부 확인]
```

### 내가 챙길 것 3가지

1. "안 바뀌었다"는 신고를 받으면 서버부터 의심하기 전에 캐시를 먼저 확인한다.
2. 세션 쿠키에는 `HttpOnly`, `Secure`, `SameSite`가 붙어 있는지 본다.
3. 로그에 요청이 없다고 해서 사용자가 안 들어왔다고 단정하지 않는다. 캐시가 만든 공백일 수 있다.

작은 일상 해프닝이었지만, 캐시와 쿠키를 구분하는 것만으로 장애 대응과 보안 판단이 둘 다 또렷해진다.
