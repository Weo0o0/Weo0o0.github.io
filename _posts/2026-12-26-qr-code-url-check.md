---
layout: post
title: "보안 관제 × QR코드를 찍었을 뿐인데, 왜 다른 사이트가 열릴까"
description: "카페 메뉴판과 주차 정산에서 매일 찍는 QR코드를 예로, QR코드 자체보다 찍은 뒤 열리는 주소를 왜 확인해야 하는지 정리한 학습 노트다."
categories: [security]
tags: [security, qr-code, phishing, detection, response]
toc: true
mermaid: true
date: 2026-12-26 08:00:00 +0900
---

> QR코드는 주소를 담는 방식일 뿐이다. 안전은 코드 모양이 아니라, 찍은 뒤 열리는 주소가 정해준다.
{:.wn-lede}

## 도입

연말 모임에서 카페 메뉴판을 QR코드로 보는 일이 많다. 주차 정산, 와이파이 연결, 행사 입장도 QR코드로 한다. 카메라를 대면 바로 열리니 편하다.

그런데 QR코드는 눈으로 읽을 수 없다. 안에 어떤 주소가 들어 있는지는 찍어보기 전에는 모른다. 그래서 확인은 찍은 뒤, 열기 전에 해야 한다.

QR코드 안에 들어가는 것은 보통 주소나 짧은 글자다. 코드 자체가 해로운 게 아니라, 그 주소가 어디로 데려가는지가 문제다.

## 트러블슈팅

### 상황 1. 메뉴판 위에 다른 QR코드가 붙어 있었다

원래 메뉴판 QR코드 위에 다른 스티커를 붙이면, 찍는 사람은 가게 사이트가 아니라 다른 사이트로 간다. 겉모양만으로는 알기 어렵다.

이럴 때 볼 것은 주소다. 가게 이름과 상관없는 주소거나, 철자가 조금 다르거나, 로그인부터 요구하면 멈추는 편이 좋다. 메뉴를 보는 데 로그인이 필요한 경우는 많지 않다.

### 상황 2. 짧은 주소라 어디로 가는지 모른다

단축 주소는 긴 주소를 짧게 줄인 것이다. 찍으면 원래 주소로 한 번 더 이동한다. 그래서 열기 전 화면에 보이는 주소만으로는 최종 목적지를 알 수 없다.

단축 주소가 전부 나쁜 것은 아니다. 다만 결제를 하거나 비밀번호를 넣는 화면이라면, 주소가 가려진 상태에서는 진행하지 않는 편이 좋다.

### 상황 3. 앱을 설치하라고 한다

메뉴를 보거나 주차비를 내는 데 앱 설치가 꼭 필요하지 않은 경우가 많다. QR코드를 찍었는데 앱 설치 화면이 뜨면, 그 앱이 공식 앱인지 먼저 확인해야 한다.

공식 앱인지 확인하는 방법은 단순하다. 앱 마켓에서 직접 검색해서 개발자 이름을 본다. QR코드가 데려간 페이지에서 바로 내려받지 않는다.

## 해결 과정

| 찍은 뒤 보이는 것 | 먼저 확인할 것 | 멈춰야 하는 신호 |
|---|---|---|
| 가게와 같은 이름의 주소 | 주소 철자가 맞는지 | 로그인이나 결제를 바로 요구함 |
| 철자가 조금 다른 주소 | 원래 주소와 한 글자씩 비교 | 가게 이름과 다른 글자가 섞임 |
| 단축 주소 | 최종 목적지를 알 수 있는지 | 목적지를 모른 채 결제 화면으로 감 |
| 앱 설치 안내 | 앱 마켓에서 개발자 이름 확인 | 마켓이 아닌 곳에서 설치를 유도함 |

핵심 질문은 하나다. **"QR코드를 어디서 찍었는가"가 아니라 "찍은 뒤 어떤 주소가 열렸는가"다.**

### 직접 눌러보기

<div class="qr-demo">
<style>
.qr-demo{--qd-bg:#0f1115;--qd-panel:#171a21;--qd-line:#2a2f3a;--qd-text:#e6e8eb;--qd-muted:#9aa3b2;--qd-blue:#5b9dff;--qd-green:#4caf7d;--qd-red:#e5736b;--qd-amber:#d9a441;background:var(--qd-bg);border:1px solid var(--qd-line);border-radius:6px;color:var(--qd-text);margin:16px 0;padding:18px;word-break:keep-all;overflow-wrap:break-word}
.qr-demo *{box-sizing:border-box}
.qr-demo button{font:inherit}
.qr-demo .qr-guide{color:var(--qd-muted);line-height:1.65;margin:0 0 14px}
.qr-demo .qr-tabs{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.qr-demo .qr-tab{background:var(--qd-panel);border:1px solid var(--qd-line);border-radius:6px;color:var(--qd-muted);cursor:pointer;line-height:1.45;padding:10px;text-align:left}
.qr-demo .qr-tab strong{color:var(--qd-text);display:block;font-size:.82em;margin-bottom:2px}
.qr-demo .qr-tab[aria-selected="true"]{border-color:var(--qd-blue);box-shadow:inset 0 0 0 1px var(--qd-blue);color:var(--qd-text)}
.qr-demo .qr-tab .qr-seen{color:var(--qd-green);float:right;font-size:.85em}
.qr-demo .qr-toolbar{align-items:center;display:flex;gap:12px;justify-content:space-between;margin:12px 0}
.qr-demo .qr-hint{color:var(--qd-muted);font-size:.9em;line-height:1.5}
.qr-demo .qr-reset{background:transparent;border:1px solid var(--qd-line);border-radius:6px;color:var(--qd-text);cursor:pointer;flex:none;padding:7px 12px}
.qr-demo .qr-layout{align-items:start;display:grid;gap:18px;grid-template-columns:minmax(280px,360px) 1fr}
.qr-demo .qr-phone{background:#111318;border:1px solid #3a4150;border-radius:34px;margin:0 auto;max-width:360px;overflow:hidden;padding:10px;width:100%}
.qr-demo .qr-phone-inner{background:#f7f7f5;border-radius:26px;color:#1c2129 !important;overflow:hidden;position:relative}
.qr-demo .qr-status{align-items:center;color:#1c2129 !important;display:flex;font-size:13px;font-weight:700;justify-content:space-between;padding:10px 18px 4px}
.qr-demo .qr-status-icons{align-items:flex-end;display:flex;gap:5px}
.qr-demo .qr-bars{display:flex;align-items:flex-end;gap:2px}
.qr-demo .qr-bars i{background:#1c2129;display:block;width:3px}
.qr-demo .qr-battery{border:1.5px solid #1c2129;border-radius:4px;height:11px;position:relative;width:23px}
.qr-demo .qr-battery::after{background:#1c2129;content:"";height:5px;left:2px;position:absolute;top:2px;width:15px}
.qr-demo .qr-address-wrap{padding:8px 12px 10px}
.qr-demo .qr-address{align-items:center;background:#ececea;border:1px solid #d8d8d2;border-radius:999px;display:flex;gap:4px;padding:4px 6px}
.qr-demo .qr-address-main{align-items:center;background:transparent;border:0;color:#1c2129;cursor:pointer;display:flex;flex:1;gap:7px;min-width:0;padding:5px 0;text-align:left}
.qr-demo .qr-lock{color:#4c7a5b;flex:none}
.qr-demo .qr-domain{font-size:14px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.qr-demo .qr-domain .qr-bad{color:#c0392b;font-weight:800;text-decoration:underline;text-underline-offset:3px}
.qr-demo .qr-refresh{background:transparent;border:0;border-radius:999px;color:#3c4656;cursor:pointer;flex:none;font-size:19px;height:32px;line-height:1;width:32px}
.qr-demo .qr-refresh.qr-spinning{animation:qr-spin .55s linear}
@keyframes qr-spin{to{transform:rotate(360deg)}}
.qr-demo .qr-address-detail{background:#fff;border:1px solid #dddeda;border-radius:6px;color:#1c2129 !important;font-size:13px;line-height:1.55;margin-top:8px;padding:10px 12px}
.qr-demo .qr-address-detail[hidden]{display:none}
.qr-demo .qr-address-detail dl{display:grid;gap:5px 10px;grid-template-columns:64px 1fr;margin:0}
.qr-demo .qr-address-detail dt{color:#68707d !important;font-weight:700}
.qr-demo .qr-address-detail dd{color:#1c2129 !important;margin:0;overflow-wrap:anywhere}
.qr-demo .qr-screen{color:#1c2129 !important;height:500px;overflow-y:auto;padding:18px 18px 30px;scrollbar-width:thin}
.qr-demo .qr-screen h4{color:#1c1e22 !important;font-size:24px;line-height:1.3;margin:4px 0 6px}
.qr-demo .qr-phone-inner h4,.qr-demo .qr-phone-inner strong,.qr-demo .qr-phone-inner b{color:#1c2129 !important}
.qr-demo .qr-phone-inner p,.qr-demo .qr-phone-inner li,.qr-demo .qr-phone-inner dd{color:#1c2129 !important}
.qr-demo .qr-screen .qr-sub{color:#68707d !important}
.qr-demo .qr-sheet p{color:#4c5563 !important}
.qr-demo .qr-coupon b{color:#c0392b !important}
.qr-demo .qr-screen .qr-sub{color:#68707d !important;line-height:1.55;margin:0 0 18px}
.qr-demo .qr-menu-row{align-items:center;background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;display:flex;justify-content:space-between;margin-bottom:10px;padding:14px}
.qr-demo .qr-menu-row span{color:#68707d !important;display:block;font-size:13px;margin-top:2px}
.qr-demo .qr-primary{background:#2563eb;border:0;border-radius:6px;color:#fff;cursor:pointer;font-weight:700;margin-top:12px;padding:13px;width:100%}
.qr-demo .qr-danger{background:#c0392b}
.qr-demo .qr-secondary{background:#fff;border:1px solid #cfd3da;border-radius:6px;color:#1c2129;cursor:pointer;font-weight:700;margin-top:10px;padding:12px;width:100%}
.qr-demo .qr-coupon{background:#fff3f2;border:1px solid #efc4c0;border-radius:6px;color:#1c2129 !important;padding:18px;text-align:center}
.qr-demo .qr-coupon b{color:#c0392b !important;font-size:42px}
.qr-demo .qr-field{background:#fff;border:1px solid #cfd3da;border-radius:6px;color:#8a929f;margin-top:14px;padding:13px;text-align:left}
.qr-demo .qr-field-label{color:#1c2129 !important;font-size:13px;font-weight:700;margin-top:18px}
.qr-demo .qr-short-card,.qr-demo .qr-app-card{background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;padding:18px;text-align:center}
.qr-demo .qr-short-url{color:#1c2129 !important;font-size:21px;font-weight:800;margin:14px 0;overflow-wrap:anywhere}
.qr-demo .qr-back-btn{background:transparent;border:0;border-radius:999px;color:#3c4656;cursor:pointer;flex:none;font-size:22px;height:32px;line-height:1;padding:0;width:28px}
.qr-demo .qr-back-btn:disabled{cursor:default;opacity:.3}
.qr-demo .qr-app-icon{align-items:center;background:#dbeafe;border-radius:18px;color:#1d4ed8;display:flex;font-size:30px;font-weight:800;height:76px;justify-content:center;margin:4px auto 14px;width:76px}
.qr-demo .qr-rating{color:#1c2129 !important;font-weight:800}
.qr-demo .qr-apk{background:#fef3c7;border:1px solid #f2d492;border-radius:999px;color:#8a5a00;display:inline-block;font-size:12px;font-weight:800;margin-top:10px;padding:4px 9px}
.qr-demo .qr-permissions{color:#1c2129 !important;line-height:1.65;margin:16px 0 0;padding-left:20px;text-align:left}
.qr-demo .qr-sheet{background:#fff;border-top:1px solid #d8d8d2;bottom:0;box-shadow:0 -8px 24px rgba(15,17,21,.16);color:#1c2129 !important;left:0;line-height:1.6;padding:18px;position:absolute;right:0;z-index:3}
.qr-demo .qr-sheet[hidden]{display:none}
.qr-demo .qr-sheet strong{color:#1c2129 !important;display:block;font-size:17px;margin-bottom:5px}
.qr-demo .qr-sheet p{color:#4c5563 !important;margin:0}
.qr-demo .qr-sheet button{background:#1c2129;border:0;border-radius:6px;color:#fff;cursor:pointer;font-weight:700;margin-top:14px;padding:11px;width:100%}
.qr-demo .qr-homebar{background:#1c2129;border-radius:999px;height:4px;margin:8px auto 7px;width:120px}
.qr-demo .qr-result{background:var(--qd-panel);border:1px solid var(--qd-line);border-radius:6px;padding:18px}
.qr-demo .qr-result-top{align-items:center;display:flex;gap:10px;justify-content:space-between}
.qr-demo .qr-status-pill{border:1px solid currentColor;border-radius:999px;font-size:12px;font-weight:800;padding:4px 9px}
.qr-demo .qr-result h4{font-size:20px;line-height:1.4;margin:12px 0 10px}
.qr-demo .qr-result ul{line-height:1.7;margin:0;padding-left:20px}
.qr-demo .qr-action{border-top:1px solid var(--qd-line);line-height:1.65;margin:16px 0 0;padding-top:14px}
.qr-demo .qr-progress{color:var(--qd-muted);font-size:.9em;margin-top:18px}
.qr-demo .qr-progress-track{background:#242a35;border-radius:999px;height:6px;margin-top:7px;overflow:hidden}
.qr-demo .qr-progress-fill{background:var(--qd-blue);height:100%;transition:width .25s ease;width:25%}
.qr-demo .qr-complete{color:var(--qd-green);font-weight:700;line-height:1.6;margin:12px 0 0}
.qr-demo .qr-complete[hidden]{display:none}
@media (max-width:760px){.qr-demo{padding:14px}.qr-demo .qr-tabs{grid-template-columns:1fr 1fr}.qr-demo .qr-layout{grid-template-columns:1fr}.qr-demo .qr-screen{height:470px}}
</style>
<p class="qr-guide">상황을 하나씩 눌러보자. 휴대폰 화면과 주소창이 바뀌고, 오른쪽 카드에 어디를 확인해야 하는지 나온다. 주소창을 누르면 전체 주소도 펼쳐볼 수 있다.</p>
<div class="qr-tabs" role="tablist" aria-label="QR코드 상황 고르기">
<button type="button" class="qr-tab" role="tab" data-scene="normal" aria-selected="true"><span class="qr-seen" aria-hidden="true">✓</span><strong>상황 1</strong>가게 이름과 같은 주소</button>
<button type="button" class="qr-tab" role="tab" data-scene="lookalike" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 2</strong>철자가 조금 다른 주소</button>
<button type="button" class="qr-tab" role="tab" data-scene="short" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 3</strong>단축 주소</button>
<button type="button" class="qr-tab" role="tab" data-scene="app" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 4</strong>앱 설치 안내</button>
</div>
<div class="qr-toolbar"><span class="qr-hint">힌트: 화면보다 주소창을 먼저 보자. 휴대폰 안 버튼도 눌러볼 수 있다.</span><button type="button" class="qr-reset">초기화</button></div>
<div class="qr-layout">
<div class="qr-phone" aria-label="휴대폰 화면 예시">
<div class="qr-phone-inner">
<div class="qr-status"><span>9:41</span><span class="qr-status-icons" aria-hidden="true"><span class="qr-bars"><i style="height:4px"></i><i style="height:6px"></i><i style="height:8px"></i><i style="height:10px"></i></span><span class="qr-battery"></span></span></div>
<div class="qr-address-wrap">
<div class="qr-address">
<button type="button" class="qr-back-btn" aria-label="뒤로 가기" disabled>‹</button>
<button type="button" class="qr-address-main" aria-expanded="false" aria-label="주소 자세히 보기"><svg class="qr-lock" width="14" height="16" viewBox="0 0 14 16" aria-hidden="true"><path d="M3 7V5a4 4 0 0 1 8 0v2" fill="none" stroke="currentColor" stroke-width="1.8"/><rect x="1.5" y="7" width="11" height="7.5" rx="1.5" fill="currentColor"/></svg><span class="qr-domain"></span></button>
<button type="button" class="qr-refresh" aria-label="새로고침">↻</button>
</div>
<div class="qr-address-detail" hidden></div>
</div>
<div class="qr-screen"></div>
<div class="qr-sheet" hidden role="status"><strong></strong><p></p><button type="button" class="qr-sheet-close">닫기</button></div>
<div class="qr-homebar" aria-hidden="true"></div>
</div>
</div>
<section class="qr-result" aria-live="polite">
<div class="qr-result-top"><span class="qr-status-pill"></span><span class="qr-result-count"></span></div>
<h4></h4>
<ul></ul>
<p class="qr-action"></p>
<div class="qr-progress"><span class="qr-progress-text"></span><div class="qr-progress-track"><div class="qr-progress-fill"></div></div></div>
<p class="qr-complete" hidden>4/4를 다 봤다. QR코드를 찍은 뒤에는 화면보다 주소를 먼저 확인하자.</p>
</section>
</div>
<script>
(function () {
  var root = document.querySelector('.qr-demo');
  if (!root) return;
  var scenes = {
    normal: {
      domainHtml: 'menu.hanulcafe.kr/today',
      detail: [['전체 주소','https://menu.hanulcafe.kr/today'],['연결 방식','HTTPS'],['도메인','menu.hanulcafe.kr'],['경로','/today'],['설명','가게 이름 hanulcafe와 주소 철자가 같다.']],
      status: '진행 가능', color: 'var(--qd-green)', title: '주소와 목적이 맞는다',
      points: ['가게 이름과 도메인 철자가 같다.','메뉴를 보는 화면이라 로그인이나 결제를 바로 요구하지 않는다.','주문 단계로 넘어가면 그때 다시 주소를 확인한다.'],
      action: '이렇게 하세요: 메뉴를 보고, 로그인이나 결제가 나오면 주소가 그대로인지 한 번 더 확인하세요.',
      screen: '<h4>하늘카페</h4><p class="qr-sub">오늘의 메뉴</p>' +
        '<div class="qr-menu-row"><div><strong>아메리카노</strong><span>따뜻하게 / 차갑게</span></div><strong>4,500원</strong></div>' +
        '<div class="qr-menu-row"><div><strong>카페라떼</strong><span>우유 변경 가능</span></div><strong>5,000원</strong></div>' +
        '<div class="qr-menu-row"><div><strong>크루아상</strong><span>오늘 구운 빵</span></div><strong>3,800원</strong></div>' +
        '<button type="button" class="qr-primary" data-sheet="order">주문하기</button>'
    },
    lookalike: {
      domainHtml: 'menu.hanu<span class="qr-bad">1</span>cafe.kr/coupon',
      detail: [['전체 주소','https://menu.hanu1cafe.kr/coupon'],['연결 방식','HTTPS'],['도메인','menu.hanu1cafe.kr'],['경로','/coupon'],['설명','hanul의 l이 숫자 1로 바뀌었다. 자물쇠가 있어도 원래 가게 주소라는 뜻은 아니다.']],
      status: '멈추기', color: 'var(--qd-red)', title: '철자가 다른 주소다',
      points: ['hanulcafe가 아니라 hanu1cafe다. l 자리에 숫자 1이 들어갔다.','쿠폰을 준다며 카드 번호부터 요구한다.','비슷하게 만든 주소는 로그인 화면도 똑같이 흉내 낼 수 있다.'],
      action: '이렇게 하세요: 카드 번호나 비밀번호를 넣지 말고 화면을 닫으세요. 이미 넣었다면 비밀번호를 바꾸고 카드사에 알리세요.',
      screen: '<h4>하늘카페 쿠폰</h4><p class="qr-sub">오늘만 받을 수 있는 혜택</p>' +
        '<div class="qr-coupon"><span>음료</span><br><b>50%</b><br><span>할인 쿠폰</span></div>' +
        '<div class="qr-field-label">카드 번호</div><div class="qr-field">카드 번호를 입력하세요</div>' +
        '<button type="button" class="qr-primary qr-danger" data-sheet="coupon">쿠폰 받기</button>'
    },
    short: {
      domainHtml: 'url.kr/a8Kd2',
      detail: [['전체 주소','https://url.kr/a8Kd2'],['연결 방식','HTTPS'],['도메인','url.kr'],['경로','/a8Kd2'],['설명','단축 주소라 최종 목적지가 열기 전에는 보이지 않는다.']],
      status: '목적지 확인', color: 'var(--qd-amber)', title: '어디로 갈지 아직 모른다',
      points: ['보이는 주소는 단축 주소뿐이다.','열고 나서야 진짜 목적지가 드러난다.','결제나 로그인이 나오면 목적지를 확인하기 전에는 진행하지 않는다.'],
      action: '이렇게 하세요: 열었다면 주소창이 무엇으로 바뀌었는지 먼저 보세요. 낯선 주소에서 경품이나 결제를 요구하면 닫으세요.',
      screen: '<h4>다른 주소로 이동</h4><p class="qr-sub">아래 단축 주소를 열려고 한다.</p>' +
        '<div class="qr-short-card"><span>단축 주소</span><div class="qr-short-url">url.kr/a8Kd2</div><span>최종 목적지는 열기 전에는 보이지 않는다.</span></div>' +
        '<button type="button" class="qr-primary" data-action="open-short">열기</button>' +
        '<button type="button" class="qr-secondary" data-sheet="cancel-short">취소</button>'
    },
    app: {
      domainHtml: 'hanulcafe-app.kr/download',
      detail: [['전체 주소','https://hanulcafe-app.kr/download'],['연결 방식','HTTPS'],['도메인','hanulcafe-app.kr'],['경로','/download'],['설명','앱 마켓이 아니라 웹페이지에서 설치 파일을 내려받게 한다.']],
      status: '설치하지 않기', color: 'var(--qd-red)', title: '공식 앱인지 확인할 수 없다',
      points: ['앱 마켓이 아닌 페이지에서 APK 설치를 유도한다.','별점과 리뷰 수는 페이지에 적힌 숫자일 뿐이다.','연락처, 파일, 다른 앱 위에 표시 권한은 메뉴 앱에 과하다.'],
      action: '이렇게 하세요: 이 페이지에서 설치하지 마세요. 필요하면 앱 마켓에서 직접 검색해 개발자 이름을 확인하세요.',
      screen: '<div class="qr-app-card"><div class="qr-app-icon">하</div><h4>하늘카페 앱</h4>' +
        '<p class="qr-rating">★ 4.9 · 리뷰 12,408개</p><span class="qr-apk">APK 직접 설치</span>' +
        '<ul class="qr-permissions"><li>연락처 접근</li><li>파일 접근</li><li>다른 앱 위에 표시</li></ul>' +
        '<button type="button" class="qr-primary qr-danger" data-sheet="install">앱 설치하기</button></div>'
    }
  };
  var openedShort = {
    domainHtml: 'hanulcafe-event.kr/winner',
    detail: [['전체 주소','https://hanulcafe-event.kr/winner'],['연결 방식','HTTPS'],['도메인','hanulcafe-event.kr'],['경로','/winner'],['설명','단축 주소를 연 뒤 드러난 주소다. 가게 메뉴 주소와 다르다.']],
    screen: '<h4>축하합니다</h4><p class="qr-sub">이벤트에 당첨됐다는 화면이 떴다.</p>' +
      '<div class="qr-coupon"><b>당첨</b><br><span>경품을 받으려면 아래 버튼을 누르세요.</span></div>' +
      '<button type="button" class="qr-primary qr-danger" data-sheet="prize">경품 받기</button>'
  };
  var sheets = {
    order: ['주문 화면으로 넘어가기 전', '주소가 menu.hanulcafe.kr 그대로인지 확인했다면 진행해도 된다. 결제 단계에서도 주소가 바뀌지 않았는지 보자.'],
    coupon: ['멈추는 게 맞다', '주소가 hanu1cafe로 다르다. 카드 번호를 넣으면 가짜 사이트에 그대로 넘어갈 수 있다.'],
    'cancel-short': ['열지 않았다', '목적지를 모르는 단축 주소는 열지 않는 선택도 있다. 가게에 원래 주소를 물어보는 편이 안전하다.'],
    prize: ['경품보다 주소가 먼저다', '단축 주소를 연 뒤 hanulcafe-event.kr로 바뀌었다. 가게 메뉴 주소와 다르니 개인정보나 결제를 넣지 말자.'],
    install: ['설치하지 않는 게 맞다', '앱 마켓 밖에서 받은 설치 파일은 공식 앱인지 확인하기 어렵다. 권한도 메뉴 앱에 비해 과하다.']
  };
  var current = 'normal';
  var shortOpened = false;
  var visited = { normal: true };
  var tabs = root.querySelectorAll('.qr-tab');
  var domain = root.querySelector('.qr-domain');
  var detail = root.querySelector('.qr-address-detail');
  var addressMain = root.querySelector('.qr-address-main');
  var backBtn = root.querySelector('.qr-back-btn');
  var screen = root.querySelector('.qr-screen');
  var sheet = root.querySelector('.qr-sheet');
  var pill = root.querySelector('.qr-status-pill');
  var resultTitle = root.querySelector('.qr-result h4');
  var resultList = root.querySelector('.qr-result ul');
  var resultAction = root.querySelector('.qr-action');
  var resultCount = root.querySelector('.qr-result-count');
  var progressText = root.querySelector('.qr-progress-text');
  var progressFill = root.querySelector('.qr-progress-fill');
  var complete = root.querySelector('.qr-complete');
  function currentView() {
    if (current === 'short' && shortOpened) return openedShort;
    return scenes[current];
  }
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
    var item = sheets[key];
    if (!item) return;
    sheet.querySelector('strong').textContent = item[0];
    sheet.querySelector('p').textContent = item[1];
    sheet.hidden = false;
  }
  function render() {
    var scene = scenes[current];
    var view = currentView();
    tabs.forEach(function (tab) {
      var key = tab.getAttribute('data-scene');
      tab.setAttribute('aria-selected', key === current ? 'true' : 'false');
      tab.querySelector('.qr-seen').textContent = visited[key] ? '✓' : '';
    });
    backBtn.disabled = !(current === 'short' && shortOpened);
    domain.innerHTML = view.domainHtml;
    renderDetail(view.detail);
    detail.hidden = true;
    addressMain.setAttribute('aria-expanded', 'false');
    screen.innerHTML = view.screen;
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
      if (current !== 'short') shortOpened = false;
      render();
    });
  });
  addressMain.addEventListener('click', function () {
    detail.hidden = !detail.hidden;
    addressMain.setAttribute('aria-expanded', detail.hidden ? 'false' : 'true');
  });
  backBtn.addEventListener('click', function () {
    if (current === 'short' && shortOpened) { shortOpened = false; render(); }
  });
  root.querySelector('.qr-refresh').addEventListener('click', function () {
    var button = this;
    button.classList.remove('qr-spinning');
    void button.offsetWidth;
    button.classList.add('qr-spinning');
    render();
  });
  root.querySelector('.qr-reset').addEventListener('click', function () {
    current = 'normal';
    shortOpened = false;
    visited = { normal: true };
    render();
  });
  screen.addEventListener('click', function (event) {
    var sheetButton = event.target.closest('[data-sheet]');
    if (sheetButton) { showSheet(sheetButton.getAttribute('data-sheet')); return; }
    var actionButton = event.target.closest('[data-action]');
    if (!actionButton) return;
    var action = actionButton.getAttribute('data-action');
    if (action === 'open-short') { shortOpened = true; render(); }
  });
  root.querySelector('.qr-sheet-close').addEventListener('click', closeSheet);
  render();
})();
</script>
</div>

## 딥다이브

관제에서 QR코드가 까다로운 이유는, 검사가 닿기 어려운 곳에서 열리기 때문이다. 회사 메일에 QR코드가 들어 있으면, 메일을 검사하는 장비는 그림 안의 주소를 바로 읽지 못하는 경우가 있다. 직원이 개인 휴대전화로 찍으면 회사 네트워크 기록에도 남지 않는다.

그래서 볼 신호는 주소 하나가 아니다.

- 같은 QR코드가 여러 직원에게 한꺼번에 온 경우
- 로그인 화면인데 주소가 회사 주소와 조금 다른 경우
- 찍은 뒤 짧은 시간에 비밀번호 변경이나 새 기기 로그인이 이어지는 경우
- 평소와 다른 지역에서 로그인이 성공한 경우

반대로 QR코드를 썼다는 것만으로 알림을 울리면 오탐이 많아진다. 보낸 사람, 주소, 그 뒤의 로그인 기록을 함께 봐야 한다. 탐지 룰도 마찬가지다.

이미 찍고 비밀번호까지 넣었다면 순서는 단순하다. 비밀번호를 바꾸고, 로그인된 기기 목록을 확인하고, 같은 비밀번호를 쓰는 다른 곳도 바꾼다. 회사 계정이면 관제나 보안 담당에게 알리는 게 먼저다.

## 내가 챙길 것

- QR코드를 찍은 뒤, 열기 전에 주소를 한 번 본다.
- 주소 철자가 원래 이름과 다르면 닫는다.
- 단축 주소에서 결제나 로그인이 나오면 진행하지 않는다.
- 앱 설치는 QR코드가 아니라 앱 마켓에서 직접 확인한다.
