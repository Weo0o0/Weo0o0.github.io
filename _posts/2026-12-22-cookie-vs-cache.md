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

상황을 하나씩 눌러보자. 휴대폰 브라우저 화면이 바뀌고, 오른쪽 카드에 화면과 로그인 중 무엇이 달라졌는지 나온다.

<div class="pd-demo" id="cookie-cache-demo">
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
<p class="pd-guide">서버에는 새 화면 v2가 배포됐지만 브라우저에는 옛 화면 v1과 로그인 쿠키가 남아 있다고 생각하고 눌러보자.</p>
<div class="pd-tabs" role="tablist" aria-label="상황 고르기">
<button type="button" class="pd-tab" role="tab" data-scene="cookie-delete" aria-selected="true"><span class="pd-seen" aria-hidden="true">✓</span><strong>상황 1</strong>쿠키 삭제</button>
<button type="button" class="pd-tab" role="tab" data-scene="cache-delete" aria-selected="false"><span class="pd-seen" aria-hidden="true"></span><strong>상황 2</strong>캐시 삭제</button>
<button type="button" class="pd-tab" role="tab" data-scene="refresh" aria-selected="false"><span class="pd-seen" aria-hidden="true"></span><strong>상황 3</strong>새로고침</button>
<button type="button" class="pd-tab" role="tab" data-scene="hard-refresh" aria-selected="false"><span class="pd-seen" aria-hidden="true"></span><strong>상황 4</strong>강력 새로고침</button>
</div>
<div class="pd-toolbar"><span class="pd-hint">힌트: 화면이 옛날 것인지, 로그인이 풀린 것인지 나눠 보자.</span><button type="button" class="pd-reset">초기화</button></div>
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
<p class="pd-complete" hidden>4/4를 다 봤다. 화면은 캐시, 로그인은 쿠키부터 나눠 보자.</p>
</section>
</div>
<script>
(function () {
  var root = document.getElementById('cookie-cache-demo');
  if (!root) return;
  var scenes = {
  "cookie-delete": {
    "domainHtml": "blog.example/",
    "detail": [
      [
        "전체 주소",
        "https://blog.example/"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "blog.example"
      ],
      [
        "경로",
        "/"
      ],
      [
        "설명",
        "쿠키를 지운 뒤 같은 블로그를 연 화면이다."
      ]
    ],
    "status": "로그인만 풀림",
    "color": "var(--pd-amber)",
    "title": "쿠키를 지우면 서버가 나를 알아보지 못한다",
    "points": [
      "세션 쿠키가 사라져 로그인이 풀린다.",
      "페이지 파일인 캐시는 그대로라 화면은 새 화면으로 보일 수 있다.",
      "화면 문제와 로그인 문제를 나눠 봐야 한다."
    ],
    "action": "이렇게 하세요: 로그인이 풀렸는데 화면은 그대로면 쿠키 삭제나 만료를 먼저 의심하세요.",
    "screen": "<h4>내 블로그</h4><p class=\"pd-sub\">새 화면 v2</p><div class=\"pd-card\"><div class=\"pd-version\">새 화면</div><p class=\"pd-sub\" style=\"margin:8px 0 0\">페이지는 최신 상태예요.</p></div><div class=\"pd-row\" style=\"margin-top:12px\"><div><strong>로그인 상태</strong><span>세션 쿠키 없음</span></div><span class=\"pd-badge pd-warn\">로그인 안 됨</span></div><button type=\"button\" class=\"pd-primary\" data-sheet=\"cookie-login\">다시 로그인</button>"
  },
  "cache-delete": {
    "domainHtml": "blog.example/",
    "detail": [
      [
        "전체 주소",
        "https://blog.example/"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "blog.example"
      ],
      [
        "경로",
        "/"
      ],
      [
        "설명",
        "캐시를 지운 뒤 서버에서 새 화면을 받은 상태다."
      ]
    ],
    "status": "새 화면 받음",
    "color": "var(--pd-green)",
    "title": "캐시를 지우면 다음 방문 때 새 화면을 받는다",
    "points": [
      "저장해둔 옛 페이지와 파일을 버린다.",
      "쿠키는 지우지 않았으므로 로그인은 유지된다.",
      "서버 로그에는 새 화면을 요청한 기록이 남는다."
    ],
    "action": "이렇게 하세요: 화면만 옛날 것이면 캐시를 지우거나 강력 새로고침을 해보세요.",
    "screen": "<h4>내 블로그</h4><p class=\"pd-sub\">캐시를 지운 뒤 다시 열었어요.</p><div class=\"pd-card\"><div class=\"pd-version\">새 화면 v2</div><p class=\"pd-sub\" style=\"margin:8px 0 0\">서버에서 새로 받았어요.</p></div><div class=\"pd-row\" style=\"margin-top:12px\"><div><strong>로그인 상태</strong><span>쿠키 그대로 있음</span></div><span class=\"pd-badge pd-ok\">로그인됨</span></div><button type=\"button\" class=\"pd-primary\" data-sheet=\"cache-server\">서버 로그 확인하기</button>"
  },
  "refresh": {
    "domainHtml": "blog.example/",
    "detail": [
      [
        "전체 주소",
        "https://blog.example/"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "blog.example"
      ],
      [
        "경로",
        "/"
      ],
      [
        "설명",
        "일반 새로고침 뒤에도 캐시의 옛 화면이 보이는 상태다."
      ]
    ],
    "status": "옛 화면 가능",
    "color": "var(--pd-amber)",
    "title": "새로고침해도 캐시를 다시 쓸 수 있다",
    "points": [
      "브라우저가 저장해둔 응답을 다시 쓰면 옛 화면이 보인다.",
      "서버까지 요청이 가지 않아 서버 로그에 기록이 없을 수 있다.",
      "로그인은 쿠키가 남아 있어 그대로 유지된다."
    ],
    "action": "이렇게 하세요: 배포했는데 그대로면 일반 새로고침만 반복하지 말고 강력 새로고침을 해보세요.",
    "screen": "<h4>내 블로그</h4><p class=\"pd-sub\">새로고침한 화면이에요.</p><div class=\"pd-card\"><div class=\"pd-version\">옛 화면 v1</div><p class=\"pd-sub\" style=\"margin:8px 0 0\">캐시에 있던 화면을 다시 보여주고 있어요.</p></div><div class=\"pd-row\" style=\"margin-top:12px\"><div><strong>서버 로그</strong><span>이번 열람 기록</span></div><span class=\"pd-badge pd-warn\">기록 없음</span></div><div class=\"pd-row\"><div><strong>로그인 상태</strong><span>쿠키 그대로 있음</span></div><span class=\"pd-badge pd-ok\">로그인됨</span></div><button type=\"button\" class=\"pd-primary\" data-sheet=\"refresh-log\">왜 기록이 없을까</button>"
  },
  "hard-refresh": {
    "domainHtml": "blog.example/",
    "detail": [
      [
        "전체 주소",
        "https://blog.example/"
      ],
      [
        "연결 방식",
        "HTTPS"
      ],
      [
        "도메인",
        "blog.example"
      ],
      [
        "경로",
        "/"
      ],
      [
        "설명",
        "강력 새로고침으로 캐시를 건너뛰고 서버에서 받은 화면이다."
      ]
    ],
    "status": "서버에서 받음",
    "color": "var(--pd-green)",
    "title": "강력 새로고침은 캐시를 건너뛰고 다시 받는다",
    "points": [
      "브라우저가 서버에 새 화면을 다시 요청한다.",
      "서버 로그에 요청 기록이 남는다.",
      "쿠키는 그대로라 로그인은 유지된다."
    ],
    "action": "이렇게 하세요: 화면이 옛날 것이면 강력 새로고침으로 캐시 문제인지 먼저 나눠 보세요.",
    "screen": "<h4>내 블로그</h4><p class=\"pd-sub\">강력 새로고침한 화면이에요.</p><div class=\"pd-card\"><div class=\"pd-version\">새 화면 v2</div><p class=\"pd-sub\" style=\"margin:8px 0 0\">캐시를 건너뛰고 서버에서 받았어요.</p></div><div class=\"pd-row\" style=\"margin-top:12px\"><div><strong>서버 로그</strong><span>이번 열람 기록</span></div><span class=\"pd-badge pd-ok\">기록 있음</span></div><div class=\"pd-row\"><div><strong>로그인 상태</strong><span>쿠키 그대로 있음</span></div><span class=\"pd-badge pd-ok\">로그인됨</span></div><button type=\"button\" class=\"pd-primary\" data-sheet=\"hard-done\">확인했어요</button>"
  }
};
  var sheets = {
  "cookie-login": [
    "다시 로그인하면 쿠키가 새로 생긴다",
    "쿠키를 지운 것은 로그인 정보만 지운 것이다. 캐시 화면은 그대로 남을 수 있다."
  ],
  "cache-server": [
    "서버 로그에 요청이 남는다",
    "캐시를 지운 뒤 열면 서버에서 새 화면을 받으므로 요청 기록이 생긴다."
  ],
  "refresh-log": [
    "서버를 거치지 않았을 수 있다",
    "캐시로 열면 서버 로그에 기록이 없을 수 있다. 안 들어온 것과 서버를 거치지 않은 것은 다르다."
  ],
  "hard-done": [
    "캐시 문제였다",
    "강력 새로고침 뒤 새 화면이 보이면 서버 배포보다 브라우저 캐시를 먼저 의심할 수 있다."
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
