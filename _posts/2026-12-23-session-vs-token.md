---
layout: post
title: "보안 관제 × 비밀번호를 바꿨는데 왜 아직 로그인돼 있을까, 세션과 토큰"
description: "비밀번호를 바꿔도 다른 기기의 로그인이 그대로인 일상 상황에서 출발해, 세션과 토큰의 차이와 탈취됐을 때 대응이 왜 달라지는지 정리한 학습 노트다."
categories: [security]
tags: [security, session, token, jwt, authentication, detection]
toc: true
mermaid: true
date: 2026-12-23 07:50:00 +0900
---

> 세션은 서버가 지우면 바로 끝난다. 토큰은 만료되기 전까지, 서버가 따로 막지 않으면 계속 쓸 수 있다. 이 차이가 탈취 대응의 속도를 가른다.
{:.wn-lede}

## 도입

비밀번호를 바꿨는데, 다른 기기에서는 여전히 로그인된 상태로 잘 쓰고 있다. 이상한 일은 아니다. 비밀번호를 바꾼 것과, 이미 로그인된 상태를 끊는 것은 다른 일이기 때문이다.

여기서 세션과 토큰의 차이가 나온다. 로그인한 사람을 서버가 어떻게 기억하느냐에 따라, 끊을 수 있는 방법이 달라진다.

## 트러블슈팅

### 상황 1. 로그아웃하면 바로 끝난다 — 세션

세션(session)은 로그인 정보를 서버가 저장하는 방식이다. 사용자는 세션 ID라는 값만 들고 다니고, 서버는 그 ID로 저장해둔 로그인 정보를 찾는다.

서버가 저장한 정보를 지우면 그 세션은 바로 끝난다. 로그아웃, 비밀번호 변경, 관리자 강제 종료가 즉시 먹히는 이유다.

### 상황 2. 비밀번호를 바꿔도 로그인이 남아 있다 — 토큰

토큰(token)은 로그인 정보가 담긴 값을 사용자가 들고 다니는 방식이다. 대표적으로 JWT가 있다. JWT는 서버가 서명한 값이라, 서버는 저장해둔 정보를 찾지 않고 서명만 확인하면 된다.

그래서 서버가 여러 대여도 편하다. 대신 한 번 발급한 토큰은 만료 시간이 될 때까지 유효하다. 비밀번호를 바꿔도, 이미 발급된 토큰은 그 자체로 여전히 서명이 맞는 값이다.

### 상황 3. 토큰을 훔치면 만료까지 쓸 수 있다

세션 ID를 훔쳐도 마찬가지지만, 대응이 다르다. 세션은 서버에서 지우면 끝난다. 토큰은 만료 전까지 무효로 만들 방법이 기본으로 없다.

그래서 토큰 방식에서는 만료 시간을 짧게 잡는 경우가 많다. 짧은 토큰이 만료되면, 갱신용 토큰(refresh token)으로 새 토큰을 발급받는다. 갱신용 토큰은 서버가 관리하므로, 이상하면 그쪽을 막아서 재발급을 끊을 수 있다.

## 해결 과정

| 구분 | 세션 | 토큰 |
|---|---|---|
| 로그인 정보를 두는 곳 | 서버 | 사용자가 들고 다님 |
| 서버가 확인하는 것 | 저장해둔 정보 | 서명 |
| 로그아웃·강제 종료 | 서버에서 지우면 즉시 | 만료 전까지 유효할 수 있음 |
| 서버가 여러 대일 때 | 저장소를 공유해야 함 | 서명만 확인하면 됨 |
| 탈취됐을 때 | 지우면 끝 | 만료·차단 목록·갱신 차단이 필요 |

구분하는 질문은 하나다. **"지금 당장 끊을 수 있는가."** 세션은 되고, 토큰은 설계에 따라 다르다.

### 직접 눌러보기

같은 상황에서 세션과 토큰이 각각 어떻게 되는지 눌러보면서 확인해보자. 로그인한 뒤 비밀번호 변경, 로그아웃, 탈취 시도를 순서대로 눌러보면 차이가 보인다.

<div id="session-token-demo" style="border:1px solid var(--main-border-color,#d9d9d9);border-radius:12px;padding:16px;margin:16px 0">
  <style>
    #session-token-demo .std-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:12px}
    #session-token-demo .std-panel{border:1px dashed var(--main-border-color,#d9d9d9);border-radius:8px;padding:12px}
    #session-token-demo .std-bar{height:10px;border:1px solid var(--main-border-color,#d9d9d9);border-radius:5px;overflow:hidden;margin:8px 0 4px}
    #session-token-demo .std-fill{height:100%;width:0;transition:width .4s ease}
    #session-token-demo .std-btns{display:flex;gap:6px;flex-wrap:wrap}
    @media (max-width:640px){#session-token-demo .std-grid{grid-template-columns:1fr}}
  </style>
  <div class="std-grid">
    <div class="std-panel">
      <strong>세션 방식</strong>
      <div id="std-session-status" style="margin-top:8px">로그인 상태: 안 됨</div>
      <div id="std-session-attacker">공격자 사용: 해당 없음</div>
      <div class="std-bar"><div id="std-session-bar" class="std-fill" style="background:#2f9e44"></div></div>
      <div id="std-session-time" style="font-size:0.85em;opacity:0.85">유효 시간: 없음</div>
    </div>
    <div class="std-panel">
      <strong>토큰 방식</strong>
      <div id="std-token-status" style="margin-top:8px">로그인 상태: 안 됨</div>
      <div id="std-token-attacker">공격자 사용: 해당 없음</div>
      <div class="std-bar"><div id="std-token-bar" class="std-fill" style="background:#1971c2"></div></div>
      <div id="std-token-time" style="font-size:0.85em;opacity:0.85">유효 시간: 없음</div>
    </div>
  </div>
  <div class="std-btns">
    <button type="button" data-std="login">로그인</button>
    <button type="button" data-std="password">비밀번호 변경</button>
    <button type="button" data-std="logout">로그아웃</button>
    <button type="button" data-std="steal">토큰 탈취 (공격자 사용 시도)</button>
    <button type="button" data-std="expire">시간 경과 (만료까지)</button>
    <button type="button" data-std="reset">초기화</button>
  </div>
  <div id="std-log" style="margin-top:12px;font-size:0.9em;opacity:0.85;white-space:pre-line"></div>
</div>
<script>
(function () {
  var state;
  function fresh() {
    return { session: false, token: false, tokenCopy: false,
             sessionAttacker: '해당 없음', tokenAttacker: '해당 없음',
             sessionLeft: 0, tokenLeft: 0, log: [] };
  }
  state = fresh();
  var els = {};
  ['session-status','session-attacker','session-bar','session-time',
   'token-status','token-attacker','token-bar','token-time','log'].forEach(function (k) {
    els[k] = document.getElementById('std-' + k);
  });
  function render(msg) {
    if (msg) state.log.unshift(msg);
    els['session-status'].textContent = '로그인 상태: ' + (state.session ? '로그인됨' : '안 됨');
    els['session-attacker'].textContent = '공격자 사용: ' + state.sessionAttacker;
    els['session-bar'].style.width = state.sessionLeft + '%';
    els['session-time'].textContent = '유효 시간: ' + (state.session ? '서버에 남아 있는 동안' : '없음');
    els['token-status'].textContent = '로그인 상태: ' +
      (state.token ? '로그인됨' : (state.tokenCopy ? '내 기기는 로그아웃, 복사본은 유효' : '안 됨'));
    els['token-attacker'].textContent = '공격자 사용: ' + state.tokenAttacker;
    els['token-bar'].style.width = state.tokenLeft + '%';
    els['token-time'].textContent = '유효 시간: ' +
      (state.tokenLeft > 0 ? '만료까지 ' + state.tokenLeft + '% 남음' : '없음');
    els['log'].textContent = state.log.slice(0, 5).join('\n');
  }
  document.querySelectorAll('[data-std]').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var a = btn.getAttribute('data-std');
      if (a === 'login') {
        state.session = true; state.token = true; state.tokenCopy = false;
        state.sessionLeft = 100; state.tokenLeft = 100;
        state.sessionAttacker = '해당 없음'; state.tokenAttacker = '해당 없음';
        render('로그인 → 양쪽 다 로그인됐다. 세션은 서버에, 토큰은 사용자가 들고 있다');
      }
      if (a === 'password') {
        if (!state.session && !state.token) { render('비밀번호 변경 → 먼저 로그인부터 눌러보자'); return; }
        state.session = false; state.sessionLeft = 0;
        render('비밀번호 변경 → 세션은 서버에서 지워져 즉시 로그아웃. 토큰은 만료 전까지 그대로 유효하다');
      }
      if (a === 'logout') {
        if (!state.session && !state.token) { render('로그아웃 → 먼저 로그인부터 눌러보자'); return; }
        state.session = false; state.sessionLeft = 0;
        if (state.token) { state.token = false; state.tokenCopy = true; }
        render('로그아웃 → 세션은 즉시 종료. 토큰은 내 기기에서 지워도 복사본이 있으면 만료까지 유효하다');
      }
      if (a === 'steal') {
        if (!state.session && !state.token && !state.tokenCopy) { render('탈취 시도 → 먼저 로그인부터 눌러보자'); return; }
        if (state.session) {
          state.session = false; state.sessionLeft = 0;
          state.sessionAttacker = '서버에서 세션을 끊어 바로 막힘';
        }
        if (state.token || state.tokenCopy) {
          state.tokenAttacker = '만료나 차단 목록 전까지 사용 가능';
        }
        render('탈취 시도 → 세션은 서버에서 끊으면 공격자도 바로 막힌다. 토큰은 만료 전까지 공격자가 쓸 수 있다');
      }
      if (a === 'expire') {
        state.session = false; state.token = false; state.tokenCopy = false;
        state.sessionLeft = 0; state.tokenLeft = 0;
        state.sessionAttacker = '막힘'; state.tokenAttacker = '만료돼서 막힘';
        render('시간 경과 → 토큰이 만료됐다. 이제 양쪽 다 종료된 상태다');
      }
      if (a === 'reset') {
        state = fresh();
        render('초기화 → 처음 상태로 돌아갔다');
      }
    });
  });
  render('로그인 버튼부터 눌러보자');
})();
</script>

## 딥다이브

### 관제에서 봐야 할 신호

토큰 자체는 정상 값이라, 탐지는 맥락으로 한다.

- 같은 토큰이 짧은 시간에 서로 다른 나라 IP에서 쓰인다.
- 비밀번호 변경이나 로그아웃 뒤에도 같은 토큰으로 요청이 계속 온다.
- 갱신용 토큰이 이미 쓴 뒤에 다시 쓰인다. 복사본이 있다는 신호일 수 있다.
- 평소와 다른 기기 정보(User-Agent)로 같은 계정이 갑자기 활동한다.

```mermaid
flowchart TD
    A[같은 토큰으로 요청] --> B{IP·기기 맥락이 평소와 같은가}
    B -->|같다| C[정상 사용으로 본다]
    B -->|다르다| D[탈취 의심]
    D --> E[갱신 차단·강제 재로그인]
```

### 내가 챙길 것

- 토큰 만료 시간은 짧게, 갱신용 토큰은 서버에서 막을 수 있게 설계한다.
- 비밀번호 변경 시 기존 세션과 갱신용 토큰을 함께 끊는지 확인한다.
- 탐지 룰을 만들 때는 토큰 값이 아니라 IP·기기·시간 맥락을 조건으로 잡는다.
- "로그아웃했다"와 "더 이상 쓸 수 없다"가 같은 말인지, 방식마다 따로 확인한다.

## 정리

세션과 토큰의 차이는 저장 위치의 차이에서 시작하지만, 관제에서는 대응 속도의 차이로 나타난다. 끊을 수 있는 구조인지 먼저 알아야, 탈취가 의심될 때 무엇을 막아야 하는지도 정할 수 있다.
