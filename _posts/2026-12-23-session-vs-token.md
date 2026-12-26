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

상황을 하나씩 눌러보자. 휴대폰 로그인 화면이 바뀌고, 오른쪽 카드에 세션과 토큰이 각각 어떻게 되는지 나온다.

<div class="pd-demo" id="session-token-demo">
<style>
.pd-demo{--pd-bg:#0f1115;--pd-panel:#171a21;--pd-line:#2a2f3a;--pd-text:#e6e8eb;--pd-muted:#9aa3b2;--pd-blue:#5b9dff;--pd-green:#4caf7d;--pd-red:#e5736b;--pd-amber:#d9a441;background:var(--pd-bg);border:1px solid var(--pd-line);border-radius:6px;color:var(--pd-text);margin:16px 0;padding:18px;word-break:keep-all;overflow-wrap:break-word}
.pd-demo *{box-sizing:border-box}
.pd-demo button{font:inherit}
.pd-demo .pd-guide{color:var(--pd-muted);line-height:1.65;margin:0 0 14px}
.pd-demo .pd-tabs{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.pd-demo .pd-tab{background:var(--pd-panel);border:1px solid var(--pd-line);border-radius:6px;color:var(--pd-muted);cursor:pointer;line-height:1.45;padding:10px;text-align:left}
.pd-demo .pd-tab strong{color:var(--pd-text);display:block;font-size:.82em;margin-bottom:2px}
.pd-demo .pd-tab[aria-selected="true"]{border-color:var(--pd-blue);box-shadow:inset 0 0 0 1px var(--pd-blue);color:var(--pd-text)}
.pd-demo .pd-tab .pd-seen{color:var(--pd-green);float:right;font-size:.85em}
.pd-demo .pd-toolbar{align-items:center;display:flex;gap:12px;justify-content:space-between;margin:12px 0}
.pd-demo .pd-hint{color:var(--pd-muted);font-size:.9em;line-height:1.5}
.pd-demo .pd-reset{background:transparent;border:1px solid var(--pd-line);border-radius:6px;color:var(--pd-text);cursor:pointer;flex:none;padding:7px 12px}
.pd-demo .pd-layout{align-items:start;display:grid;gap:18px;grid-template-columns:minmax(280px,360px) 1fr}
.pd-demo .pd-phone{background:#111318;border:1px solid #3a4150;border-radius:34px;margin:0 auto;max-width:360px;overflow:hidden;padding:10px;width:100%}
.pd-demo .pd-phone-inner{background:#f7f7f5;border-radius:26px;color:#1c2129 !important;overflow:hidden;position:relative}
.pd-demo .pd-status{align-items:center;color:#1c2129 !important;display:flex;font-size:13px;font-weight:700;justify-content:space-between;padding:10px 18px 4px}
.pd-demo .pd-status-icons{align-items:flex-end;display:flex;gap:5px}
.pd-demo .pd-bars{display:flex;align-items:flex-end;gap:2px}
.pd-demo .pd-bars i{background:#1c2129;display:block;width:3px}
.pd-demo .pd-battery{border:1.5px solid #1c2129;border-radius:4px;height:11px;position:relative;width:23px}
.pd-demo .pd-battery::after{background:#1c2129;content:"";height:5px;left:2px;position:absolute;top:2px;width:15px}
.pd-demo .pd-address-wrap{padding:8px 12px 10px}
.pd-demo .pd-address{align-items:center;background:#ececea;border:1px solid #d8d8d2;border-radius:999px;display:flex;gap:4px;padding:4px 6px}
.pd-demo .pd-address-main{align-items:center;background:transparent;border:0;color:#1c2129;cursor:pointer;display:flex;flex:1;gap:7px;min-width:0;padding:5px 0;text-align:left}
.pd-demo .pd-lock{color:#4c7a5b;flex:none}
.pd-demo .pd-domain{font-size:14px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.pd-demo .pd-domain .pd-bad{color:#c0392b;font-weight:800;text-decoration:underline;text-underline-offset:3px}
.pd-demo .pd-refresh{background:transparent;border:0;border-radius:999px;color:#3c4656;cursor:pointer;flex:none;font-size:19px;height:32px;line-height:1;width:32px}
.pd-demo .pd-refresh.pd-spinning{animation:pd-spin .55s linear}
@keyframes pd-spin{to{transform:rotate(360deg)}}
.pd-demo .pd-address-detail{background:#fff;border:1px solid #dddeda;border-radius:6px;color:#1c2129 !important;font-size:13px;line-height:1.55;margin-top:8px;padding:10px 12px}
.pd-demo .pd-address-detail[hidden]{display:none}
.pd-demo .pd-address-detail dl{display:grid;gap:5px 10px;grid-template-columns:64px 1fr;margin:0}
.pd-demo .pd-address-detail dt{color:#68707d !important;font-weight:700}
.pd-demo .pd-address-detail dd{color:#1c2129 !important;margin:0;overflow-wrap:anywhere}
.pd-demo .pd-screen{color:#1c2129 !important;height:500px;overflow-y:auto;padding:18px 18px 30px;scrollbar-width:thin}
.pd-demo .pd-screen h4{color:#1c1e22 !important;font-size:24px;line-height:1.3;margin:4px 0 6px}
.pd-demo .pd-phone-inner h4,.pd-demo .pd-phone-inner strong,.pd-demo .pd-phone-inner b{color:#1c2129 !important}
.pd-demo .pd-phone-inner p,.pd-demo .pd-phone-inner li,.pd-demo .pd-phone-inner dd{color:#1c2129 !important}
.pd-demo .pd-screen .pd-sub{color:#68707d !important}
.pd-demo .pd-sheet p{color:#4c5563 !important}
.pd-demo .pd-coupon b{color:#c0392b !important}
.pd-demo .pd-screen .pd-sub{color:#68707d !important;line-height:1.55;margin:0 0 18px}
.pd-demo .pd-menu-row{align-items:center;background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;display:flex;justify-content:space-between;margin-bottom:10px;padding:14px}
.pd-demo .pd-menu-row span{color:#68707d !important;display:block;font-size:13px;margin-top:2px}
.pd-demo .pd-primary{background:#2563eb;border:0;border-radius:6px;color:#fff;cursor:pointer;font-weight:700;margin-top:12px;padding:13px;width:100%}
.pd-demo .pd-danger{background:#c0392b}
.pd-demo .pd-secondary{background:#fff;border:1px solid #cfd3da;border-radius:6px;color:#1c2129;cursor:pointer;font-weight:700;margin-top:10px;padding:12px;width:100%}
.pd-demo .pd-coupon{background:#fff3f2;border:1px solid #efc4c0;border-radius:6px;color:#1c2129 !important;padding:18px;text-align:center}
.pd-demo .pd-coupon b{color:#c0392b !important;font-size:42px}
.pd-demo .pd-field{background:#fff;border:1px solid #cfd3da;border-radius:6px;color:#8a929f;margin-top:14px;padding:13px;text-align:left}
.pd-demo .pd-field-label{color:#1c2129 !important;font-size:13px;font-weight:700;margin-top:18px}
.pd-demo .pd-short-card,.pd-demo .pd-app-card{background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;padding:18px;text-align:center}
.pd-demo .pd-short-url{color:#1c2129 !important;font-size:21px;font-weight:800;margin:14px 0;overflow-wrap:anywhere}
.pd-demo .pd-back-btn{background:transparent;border:0;border-radius:999px;color:#3c4656;cursor:pointer;flex:none;font-size:22px;height:32px;line-height:1;padding:0;width:28px}
.pd-demo .pd-back-btn:disabled{cursor:default;opacity:.3}
.pd-demo .pd-app-icon{align-items:center;background:#dbeafe;border-radius:18px;color:#1d4ed8;display:flex;font-size:30px;font-weight:800;height:76px;justify-content:center;margin:4px auto 14px;width:76px}
.pd-demo .pd-rating{color:#1c2129 !important;font-weight:800}
.pd-demo .pd-apk{background:#fef3c7;border:1px solid #f2d492;border-radius:999px;color:#8a5a00;display:inline-block;font-size:12px;font-weight:800;margin-top:10px;padding:4px 9px}
.pd-demo .pd-permissions{color:#1c2129 !important;line-height:1.65;margin:16px 0 0;padding-left:20px;text-align:left}
.pd-demo .pd-sheet{background:#fff;border-top:1px solid #d8d8d2;bottom:0;box-shadow:0 -8px 24px rgba(15,17,21,.16);color:#1c2129 !important;left:0;line-height:1.6;padding:18px;position:absolute;right:0;z-index:3}
.pd-demo .pd-sheet[hidden]{display:none}
.pd-demo .pd-sheet strong{color:#1c2129 !important;display:block;font-size:17px;margin-bottom:5px}
.pd-demo .pd-sheet p{color:#4c5563 !important;margin:0}
.pd-demo .pd-sheet button{background:#1c2129;border:0;border-radius:6px;color:#fff;cursor:pointer;font-weight:700;margin-top:14px;padding:11px;width:100%}
.pd-demo .pd-homebar{background:#1c2129;border-radius:999px;height:4px;margin:8px auto 7px;width:120px}
.pd-demo .pd-result{background:var(--pd-panel);border:1px solid var(--pd-line);border-radius:6px;padding:18px}
.pd-demo .pd-result-top{align-items:center;display:flex;gap:10px;justify-content:space-between}
.pd-demo .pd-status-pill{border:1px solid currentColor;border-radius:999px;font-size:12px;font-weight:800;padding:4px 9px}
.pd-demo .pd-result h4{font-size:20px;line-height:1.4;margin:12px 0 10px}
.pd-demo .pd-result ul{line-height:1.7;margin:0;padding-left:20px}
.pd-demo .pd-action{border-top:1px solid var(--pd-line);line-height:1.65;margin:16px 0 0;padding-top:14px}
.pd-demo .pd-progress{color:var(--pd-muted);font-size:.9em;margin-top:18px}
.pd-demo .pd-progress-track{background:#242a35;border-radius:999px;height:6px;margin-top:7px;overflow:hidden}
.pd-demo .pd-progress-fill{background:var(--pd-blue);height:100%;transition:width .25s ease;width:25%}
.pd-demo .pd-complete{color:var(--pd-green);font-weight:700;line-height:1.6;margin:12px 0 0}
.pd-demo .pd-complete[hidden]{display:none}
@media (max-width:760px){.pd-demo{padding:14px}.pd-demo .pd-tabs{grid-template-columns:1fr 1fr}.pd-demo .pd-layout{grid-template-columns:1fr}.pd-demo .pd-screen{height:470px}}
.pd-demo .pd-row{align-items:center;background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;display:flex;gap:10px;justify-content:space-between;margin-bottom:10px;padding:14px}
.pd-demo .pd-row span{color:#68707d !important;display:block;font-size:13px;margin-top:2px}
.pd-demo .pd-badge{border:1px solid currentColor;border-radius:999px;flex:none;font-size:12px;font-weight:800;padding:4px 9px}
.pd-demo .pd-ok{color:#2f7d4f !important}.pd-demo .pd-warn{color:#9a6a00 !important}.pd-demo .pd-bad2{color:#c0392b !important}
.pd-demo .pd-banner{background:#eef6ff;border:1px solid #c7ddf7;border-radius:6px;color:#1c2129 !important;line-height:1.6;margin-bottom:14px;padding:14px}
.pd-demo .pd-banner strong{display:block;margin-bottom:3px}
.pd-demo .pd-card{background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;padding:18px}
.pd-demo .pd-version{font-size:34px;font-weight:800;line-height:1.2}
.pd-demo .pd-result h4{color:var(--pd-text) !important}

</style>
<p class="pd-guide">비밀번호를 바꾼 뒤, 세션이 만료된 뒤, 토큰이 만료된 뒤, 다른 기기를 로그아웃한 뒤를 눌러보자. 휴대폰 화면과 오른쪽 카드가 함께 바뀐다.</p>
<div class="pd-tabs" role="tablist" aria-label="상황 고르기">
<button type="button" class="pd-tab" role="tab" data-scene="password" aria-selected="true"><span class="pd-seen" aria-hidden="true">✓</span><strong>상황 1</strong>비밀번호 변경</button>
<button type="button" class="pd-tab" role="tab" data-scene="session-expire" aria-selected="false"><span class="pd-seen" aria-hidden="true"></span><strong>상황 2</strong>세션 만료</button>
<button type="button" class="pd-tab" role="tab" data-scene="token-expire" aria-selected="false"><span class="pd-seen" aria-hidden="true"></span><strong>상황 3</strong>토큰 만료</button>
<button type="button" class="pd-tab" role="tab" data-scene="other-logout" aria-selected="false"><span class="pd-seen" aria-hidden="true"></span><strong>상황 4</strong>다른 기기 로그아웃</button>
</div>
<div class="pd-toolbar"><span class="pd-hint">힌트: 비밀번호를 바꿨다는 것과 로그인이 끝났다는 것은 같은 말이 아닐 수 있다.</span><button type="button" class="pd-reset">초기화</button></div>
<div class="pd-layout">
<div class="pd-phone" aria-label="휴대폰 화면 예시">
<div class="pd-phone-inner">
<div class="pd-status"><span>9:41</span><span class="pd-status-icons" aria-hidden="true"><span class="pd-bars"><i style="height:4px"></i><i style="height:6px"></i><i style="height:8px"></i><i style="height:10px"></i></span><span class="pd-battery"></span></span></div>
<div class="pd-address-wrap">
<div class="pd-address">
<button type="button" class="pd-back-btn" aria-label="뒤로 가기" disabled>‹</button>
<button type="button" class="pd-address-main" aria-expanded="false" aria-label="주소 자세히 보기"><svg class="pd-lock" width="14" height="16" viewBox="0 0 14 16" aria-hidden="true"><path d="M3 7V5a4 4 0 0 1 8 0v2" fill="none" stroke="currentColor" stroke-width="1.8"/><rect x="1.5" y="7" width="11" height="7.5" rx="1.5" fill="currentColor"/></svg><span class="pd-domain"></span></button>
<button type="button" class="pd-refresh" aria-label="새로고침">↻</button>
</div>
<div class="pd-address-detail" hidden></div>
</div>
<div class="pd-screen"></div>
<div class="pd-sheet" hidden role="status"><strong></strong><p></p><button type="button" class="pd-sheet-close">닫기</button></div>
<div class="pd-homebar" aria-hidden="true"></div>
</div>
</div>
<section class="pd-result" aria-live="polite">
<div class="pd-result-top"><span class="pd-status-pill"></span><span class="pd-result-count"></span></div>
<h4></h4>
<ul></ul>
<p class="pd-action"></p>
<div class="pd-progress"><span class="pd-progress-text"></span><div class="pd-progress-track"><div class="pd-progress-fill"></div></div></div>
<p class="pd-complete" hidden>4/4를 다 봤다. 로그인 방식마다 지금 당장 끊을 수 있는지가 다르다.</p>
</section>
</div>
<script>
(function () {
  var root = document.getElementById('session-token-demo');
  if (!root) return;
  var scenes = {
  "password": {
    "domainHtml": "account.example/settings/password",
    "detail": [
      [
        "전체 주소",
        "https://account.example/settings/password"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "account.example"
      ],
      [
        "경로",
        "/settings/password"
      ],
      [
        "설명",
        "비밀번호를 바꾼 직후의 계정 설정 화면이다."
      ]
    ],
    "status": "아직 남을 수 있음",
    "color": "var(--pd-amber)",
    "title": "비밀번호를 바꿔도 로그인이 남을 수 있다",
    "points": [
      "세션 방식은 서버에서 기존 세션을 지우면 다른 기기도 바로 로그아웃된다.",
      "토큰 방식은 이미 발급된 토큰이 만료 전까지 유효할 수 있다.",
      "비밀번호 변경 때 세션과 갱신용 토큰을 함께 끊는지는 서비스 설계에 달렸다."
    ],
    "action": "이렇게 하세요: 비밀번호를 바꾼 뒤 로그인된 기기 목록을 확인하고, 모르는 기기는 로그아웃하세요.",
    "screen": "<h4>내 계정</h4><p class=\"pd-sub\">보안 설정</p><div class=\"pd-banner\"><strong>비밀번호가 변경됐어요</strong>다른 기기의 로그인은 서비스 정책에 따라 남아 있을 수 있어요.</div><div class=\"pd-row\"><div><strong>이 휴대폰</strong><span>지금 사용 중</span></div><span class=\"pd-badge pd-ok\">로그인됨</span></div><div class=\"pd-row\"><div><strong>노트북</strong><span>어제 로그인</span></div><span class=\"pd-badge pd-warn\">확인 필요</span></div><button type=\"button\" class=\"pd-primary\" data-sheet=\"devices\">로그인된 기기 확인하기</button>"
  },
  "session-expire": {
    "domainHtml": "account.example/login",
    "detail": [
      [
        "전체 주소",
        "https://account.example/login"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "account.example"
      ],
      [
        "경로",
        "/login"
      ],
      [
        "설명",
        "서버에 있던 세션이 만료돼 다시 로그인하는 화면이다."
      ]
    ],
    "status": "로그인 풀림",
    "color": "var(--pd-green)",
    "title": "세션이 만료되면 서버가 더 이상 알아보지 못한다",
    "points": [
      "세션 정보는 서버에 있고, 만료되면 서버에서 지워진다.",
      "브라우저에 세션 ID가 남아 있어도 서버 기록이 없으면 쓸 수 없다.",
      "그래서 다시 로그인해야 한다."
    ],
    "action": "이렇게 하세요: 갑자기 로그인이 풀렸다면 만료인지, 다른 곳에서 로그아웃한 것인지 나눠 보세요.",
    "screen": "<h4>다시 로그인</h4><p class=\"pd-sub\">로그인 시간이 만료됐어요.</p><div class=\"pd-banner\"><strong>세션이 만료됐어요</strong>보안을 위해 다시 로그인해 주세요.</div><div class=\"pd-field-label\">아이디</div><div class=\"pd-field\">아이디를 입력하세요</div><div class=\"pd-field-label\">비밀번호</div><div class=\"pd-field\">••••••••</div><button type=\"button\" class=\"pd-primary\" data-sheet=\"relogin\">로그인</button>"
  },
  "token-expire": {
    "domainHtml": "app.example/home",
    "detail": [
      [
        "전체 주소",
        "https://app.example/home"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "app.example"
      ],
      [
        "경로",
        "/home"
      ],
      [
        "설명",
        "앱이 들고 있던 토큰이 만료된 상태다."
      ]
    ],
    "status": "만료 확인",
    "color": "var(--pd-amber)",
    "title": "토큰은 만료 시간이 지나야 쓸 수 없게 된다",
    "points": [
      "짧게 쓰는 토큰이 만료되면 서버는 서명과 만료 시간을 보고 거절한다.",
      "갱신용 토큰이 남아 있으면 새 토큰을 받아 로그인이 이어질 수 있다.",
      "갱신용 토큰까지 만료되거나 막히면 다시 로그인해야 한다."
    ],
    "action": "이렇게 하세요: 토큰 만료만으로 끝나는지, 갱신이 이어지는지 함께 확인하세요.",
    "screen": "<h4>앱 홈</h4><p class=\"pd-sub\">로그인 상태 확인 중</p><div class=\"pd-card\"><strong>토큰이 만료됐어요</strong><p class=\"pd-sub\" style=\"margin:8px 0 0\">갱신할 수 있으면 새 토큰을 받고, 아니면 다시 로그인해야 해요.</p></div><div class=\"pd-row\" style=\"margin-top:12px\"><div><strong>짧게 쓰는 토큰</strong><span>만료 시간 지남</span></div><span class=\"pd-badge pd-bad2\">만료</span></div><div class=\"pd-row\"><div><strong>갱신용 토큰</strong><span>서버에서 막았는지 확인</span></div><span class=\"pd-badge pd-warn\">확인 필요</span></div><button type=\"button\" class=\"pd-primary\" data-sheet=\"refresh-token\">갱신해보기</button>"
  },
  "other-logout": {
    "domainHtml": "account.example/devices",
    "detail": [
      [
        "전체 주소",
        "https://account.example/devices"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "account.example"
      ],
      [
        "경로",
        "/devices"
      ],
      [
        "설명",
        "로그인된 다른 기기를 한 번에 로그아웃하는 화면이다."
      ]
    ],
    "status": "강제 종료",
    "color": "var(--pd-green)",
    "title": "다른 기기 로그아웃은 끊을 수 있는지가 중요하다",
    "points": [
      "세션은 서버 기록을 지우면 다른 기기도 즉시 끊긴다.",
      "토큰은 차단 목록에 넣거나 갱신을 막아야 복사본까지 끊을 수 있다.",
      "버튼을 눌렀다는 사실보다 실제로 다음 요청이 거절되는지가 중요하다."
    ],
    "action": "이렇게 하세요: 모르는 기기가 보이면 모두 로그아웃하고 비밀번호도 바꾸세요.",
    "screen": "<h4>로그인된 기기</h4><p class=\"pd-sub\">최근 로그인한 기기예요.</p><div class=\"pd-row\"><div><strong>이 휴대폰</strong><span>지금 사용 중</span></div><span class=\"pd-badge pd-ok\">현재 기기</span></div><div class=\"pd-row\"><div><strong>노트북</strong><span>어제 로그인</span></div><span class=\"pd-badge pd-warn\">로그인됨</span></div><div class=\"pd-row\"><div><strong>태블릿</strong><span>지난주 로그인</span></div><span class=\"pd-badge pd-warn\">로그인됨</span></div><button type=\"button\" class=\"pd-primary pd-danger\" data-sheet=\"logout-all\">다른 기기 모두 로그아웃</button>"
  }
};
  var sheets = {
  "devices": [
    "기기 목록부터 보자",
    "비밀번호를 바꿨다고 모든 로그인이 자동으로 끝나는 것은 아니다. 모르는 기기가 있으면 로그아웃까지 해야 한다."
  ],
  "relogin": [
    "다시 로그인하면 새 세션이 생긴다",
    "만료된 세션은 서버에 남아 있지 않아 예전 세션 ID를 다시 쓸 수 없다."
  ],
  "refresh-token": [
    "갱신이 되면 로그인이 이어진다",
    "짧게 쓰는 토큰만 만료된 경우다. 갱신용 토큰이 탈취됐다면 서버에서 갱신을 막아야 한다."
  ],
  "logout-all": [
    "다른 기기 로그인을 끊었다",
    "세션은 서버에서 지워져 바로 끊긴다. 토큰은 차단 목록이나 갱신 차단이 있어야 복사본까지 막을 수 있다."
  ]
};
  var keys = Object.keys(scenes);
  var current = keys[0];
  var visited = {}; visited[current] = true;
  var tabs = root.querySelectorAll('.pd-tab');
  var domain = root.querySelector('.pd-domain');
  var detail = root.querySelector('.pd-address-detail');
  var addressMain = root.querySelector('.pd-address-main');
  var screen = root.querySelector('.pd-screen');
  var sheet = root.querySelector('.pd-sheet');
  var pill = root.querySelector('.pd-status-pill');
  var resultTitle = root.querySelector('.pd-result h4');
  var resultList = root.querySelector('.pd-result ul');
  var resultAction = root.querySelector('.pd-action');
  var resultCount = root.querySelector('.pd-result-count');
  var progressText = root.querySelector('.pd-progress-text');
  var progressFill = root.querySelector('.pd-progress-fill');
  var complete = root.querySelector('.pd-complete');
  function renderDetail(rows) {
    detail.innerHTML = '';
    var dl = document.createElement('dl');
    rows.forEach(function (row) {
      var dt = document.createElement('dt'); dt.textContent = row[0];
      var dd = document.createElement('dd'); dd.textContent = row[1];
      dl.appendChild(dt); dl.appendChild(dd);
    });
    detail.appendChild(dl);
  }
  function closeSheet() { sheet.hidden = true; }
  function showSheet(key) {
    var item = sheets[key]; if (!item) return;
    sheet.querySelector('strong').textContent = item[0];
    sheet.querySelector('p').textContent = item[1];
    sheet.hidden = false;
  }
  function render() {
    var scene = scenes[current];
    tabs.forEach(function (tab) {
      var key = tab.getAttribute('data-scene');
      tab.setAttribute('aria-selected', key === current ? 'true' : 'false');
      tab.querySelector('.pd-seen').textContent = visited[key] ? '✓' : '';
    });
    domain.innerHTML = scene.domainHtml;
    renderDetail(scene.detail);
    detail.hidden = true;
    addressMain.setAttribute('aria-expanded', 'false');
    screen.innerHTML = scene.screen;
    screen.scrollTop = 0;
    closeSheet();
    pill.textContent = scene.status;
    pill.style.color = scene.color;
    resultTitle.textContent = scene.title;
    resultList.innerHTML = '';
    scene.points.forEach(function (text) {
      var li = document.createElement('li'); li.textContent = text; resultList.appendChild(li);
    });
    resultAction.textContent = scene.action;
    var count = Object.keys(visited).length;
    resultCount.textContent = count + ' / 4 확인';
    progressText.textContent = '진행 ' + count + '/4';
    progressFill.style.width = (count * 25) + '%';
    complete.hidden = count !== 4;
  }
  tabs.forEach(function (tab) {
    tab.addEventListener('click', function () {
      current = tab.getAttribute('data-scene');
      visited[current] = true;
      render();
    });
  });
  addressMain.addEventListener('click', function () {
    detail.hidden = !detail.hidden;
    addressMain.setAttribute('aria-expanded', detail.hidden ? 'false' : 'true');
  });
  root.querySelector('.pd-refresh').addEventListener('click', function () {
    var button = this;
    button.classList.remove('pd-spinning');
    void button.offsetWidth;
    button.classList.add('pd-spinning');
    render();
  });
  root.querySelector('.pd-reset').addEventListener('click', function () {
    current = keys[0];
    visited = {}; visited[current] = true;
    render();
  });
  screen.addEventListener('click', function (event) {
    var sheetButton = event.target.closest('[data-sheet]');
    if (sheetButton) showSheet(sheetButton.getAttribute('data-sheet'));
  });
  root.querySelector('.pd-sheet-close').addEventListener('click', closeSheet);
  render();
})();
</script>
</div>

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
