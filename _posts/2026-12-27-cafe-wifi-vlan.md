---
layout: post
title: "보안 관제 × 카페 와이파이, 손님 폰과 계산대는 왜 따로 놀까"
description: "카페 손님용 와이파이와 계산대 네트워크를 예로, 같은 장비 안에서도 네트워크를 나누는 VLAN이 왜 필요한지 정리한 학습 노트다."
categories: [security]
tags: [security, vlan, wifi, network, detection, response]
toc: true
mermaid: true
date: 2026-12-27 08:00:00 +0900
---

> 같은 와이파이 장비에 붙어 있어도, 같은 네트워크에 있는 것은 아니다. 손님과 계산대를 나누는 선이 어디에 그어져 있는지가 중요하다.
{:.wn-lede}

## 도입

카페에서 손님용 와이파이에 붙으면 메뉴도 보고 결제도 한다. 같은 가게 안에 계산대, 주방 프린터, 직원 컴퓨터도 있다.

여기서 궁금한 점이 생긴다. 내 폰과 계산대가 같은 장비에 붙어 있으면, 내 폰에서 계산대까지 닿을 수 있는 걸까.

답은 나누는 방식에 따라 다르다. 제대로 나눠둔 가게라면 손님 폰은 인터넷으로만 나가고, 계산대 쪽으로는 갈 수 없다. 이 나눈 구역을 만드는 방법 중 하나가 VLAN이다.

VLAN은 하나의 네트워크 장비 안에서 네트워크를 여러 구역으로 나누는 기능이다. 장비는 하나인데, 구역이 다르면 서로 직접 통신하지 못하게 만들 수 있다.

## 트러블슈팅

### 상황 1. 손님용과 계산대용 이름이 따로 있다

와이파이 이름이 `CAFE_GUEST`와 `CAFE_STAFF`로 나뉘어 있는 경우다. 이름만 나눈 게 아니라, 뒤쪽 구역까지 나눠뒀다면 손님 폰은 계산대 구역으로 들어가지 못한다.

이때 같이 켜두는 설정이 클라이언트 격리다. 같은 손님용 와이파이에 붙은 기기끼리도 서로 닿지 못하게 막는 기능이다. 옆자리 폰을 내 폰에서 볼 수 없게 하는 것이다.

### 상황 2. 손님과 계산대가 같은 와이파이를 쓴다

이름이 하나뿐이고 구역도 나누지 않았다면, 손님 폰과 계산대가 같은 네트워크에 있을 수 있다. 그러면 손님 폰에서 계산대나 프린터의 주소가 보이고, 연결을 시도할 수도 있다.

바로 뚫린다는 뜻은 아니다. 계산대에도 비밀번호와 방화벽이 있다. 다만 닿을 수 있는 거리까지 와 있다는 것 자체가, 나눠둔 경우보다 위험하다.

### 상황 3. 비밀번호 없는 비슷한 이름이 보인다

가게 이름과 비슷한 와이파이가 비밀번호 없이 떠 있는 경우다. 누가 만든 것인지 알 수 없으니, 붙는 순간 내 통신이 그 장비를 거쳐 간다.

이런 이름은 가게가 만든 게 아닐 수 있다. 직원에게 정확한 이름을 묻거나, 벽에 붙은 안내와 글자 하나까지 같은지 보는 편이 좋다.

### 상황 4. 집에 손님이 왔을 때

집 공유기에도 게스트 네트워크 기능이 있는 경우가 많다. 손님 폰은 인터넷만 쓰게 하고, 집 컴퓨터와 저장 장치 쪽으로는 못 가게 나누는 기능이다.

원리는 카페와 같다. 편하게 쓰게 하되, 닿을 수 있는 범위는 줄이는 것이다.

## 해결 과정

| 보이는 것 | 먼저 확인할 것 | 멈춰야 하는 신호 |
|---|---|---|
| 손님용 이름이 따로 있음 | 안내에 적힌 이름과 같은지 | 이름은 같은데 비밀번호를 묻지 않음 |
| 이름이 하나뿐임 | 직원에게 손님용이 맞는지 확인 | 계산대와 같은 이름을 쓰는 것 같음 |
| 비슷한 이름이 여럿 보임 | 글자 하나까지 안내와 비교 | 비밀번호 없는 쪽이 더 강하게 잡힘 |
| 집에 손님이 옴 | 공유기의 게스트 네트워크 켜기 | 내 와이파이 비밀번호를 그대로 알려줌 |

핵심 질문은 하나다. **"와이파이에 붙었는가"가 아니라 "붙은 뒤 어디까지 닿을 수 있는가"다.**

구역을 나눴다고 끝도 아니다. 구역 사이를 오가는 길에 방화벽 규칙이 있어야, 손님 구역에서 계산대 구역으로 가는 연결을 실제로 막을 수 있다. VLAN은 구역을 나누고, 방화벽은 구역 사이의 문을 지킨다.

### 직접 눌러보기

카페에서 와이파이 목록을 봤다고 생각하고 상황을 하나씩 눌러보자. 휴대폰 화면이 바뀌고, 어디까지 닿을 수 있는지 확인할 수 있다.

<div class="qr-demo wifi-phone-demo">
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

.qr-demo .qr-result h4{color:var(--qd-text) !important}
.qr-demo .wifi-row{align-items:center;background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;display:flex;gap:10px;justify-content:space-between;margin-bottom:10px;padding:14px}
.qr-demo .wifi-row strong{color:#1c2129 !important;display:block}
.qr-demo .wifi-row span{color:#68707d !important;display:block;font-size:13px;margin-top:2px}
.qr-demo .wifi-badge{border:1px solid currentColor;border-radius:999px;flex:none;font-size:12px;font-weight:800;padding:4px 9px}
.qr-demo .wifi-ok{color:#2e7d52 !important}.qr-demo .wifi-warn{color:#9a6a00 !important}.qr-demo .wifi-bad{color:#c0392b !important}
.qr-demo .wifi-zone{background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;line-height:1.65;margin-top:14px;padding:14px}
.qr-demo .wifi-zone strong{color:#1c2129 !important}
</style>
<p class="qr-guide">상황을 하나씩 눌러보자. 휴대폰의 와이파이 화면이 바뀌고, 오른쪽 카드에 어디까지 닿을 수 있는지 나온다. 위쪽 네트워크 이름을 누르면 연결 정보도 펼쳐볼 수 있다.</p>
<div class="qr-tabs" role="tablist" aria-label="카페 와이파이 상황 고르기">
<button type="button" class="qr-tab" role="tab" data-scene="separated" aria-selected="true"><span class="qr-seen" aria-hidden="true">✓</span><strong>상황 1</strong>손님용/계산대용 분리</button>
<button type="button" class="qr-tab" role="tab" data-scene="shared" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 2</strong>같은 와이파이</button>
<button type="button" class="qr-tab" role="tab" data-scene="lookalike" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 3</strong>비밀번호 없는 비슷한 이름</button>
<button type="button" class="qr-tab" role="tab" data-scene="home" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 4</strong>집 게스트 네트워크</button>
</div>
<div class="qr-toolbar"><span class="qr-hint">힌트: 이름보다 붙은 뒤 어디까지 닿는지를 보자. 휴대폰 안 버튼도 눌러볼 수 있다.</span><button type="button" class="qr-reset">초기화</button></div>
<div class="qr-layout">
<div class="qr-phone" aria-label="휴대폰 와이파이 화면 예시">
<div class="qr-phone-inner">
<div class="qr-status"><span>9:41</span><span class="qr-status-icons" aria-hidden="true"><span class="qr-bars"><i style="height:4px"></i><i style="height:6px"></i><i style="height:8px"></i><i style="height:10px"></i></span><span class="qr-battery"></span></span></div>
<div class="qr-address-wrap">
<div class="qr-address">
<button type="button" class="qr-address-main" aria-expanded="false" aria-label="연결 정보 자세히 보기"><span class="qr-domain"></span></button>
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
<p class="qr-complete" hidden>4/4를 다 봤다. 와이파이에 붙은 뒤에는 어디까지 닿을 수 있는지를 확인하자.</p>
</section>
</div>
<script>
(function () {
  var root = document.querySelector('.wifi-phone-demo');
  if (!root) return;
  function row(name, sub, badge, cls) {
    return '<div class="wifi-row"><div><strong>' + name + '</strong><span>' + sub + '</span></div><span class="wifi-badge ' + cls + '">' + badge + '</span></div>';
  }
  var scenes = {
    separated: {
      domainHtml: 'CAFE_GUEST · 연결됨',
      detail: [['네트워크','CAFE_GUEST'],['구역','손님 구역'],['닿는 곳','인터넷'],['설명','계산대 구역과 나뉘어 있고, 손님 기기끼리도 격리된 설정이다.']],
      status: '나눠진 쪽', color: 'var(--qd-green)', title: '손님 폰은 인터넷으로만 나간다',
      points: ['안내에 적힌 이름과 글자까지 같은지 본다.','구역이 나뉘어 있으면 계산대 쪽으로 들어가지 못한다.','클라이언트 격리가 켜져 있으면 옆자리 기기끼리도 닿지 않는다.'],
      action: '이렇게 하세요: 이름이 안내와 같은지 확인하고 쓰세요. 이름만 나뉜 게 아니라 뒤쪽 구역까지 나뉘어 있어야 합니다.',
      screen: '<h4>와이파이</h4><p class="qr-sub">카페에서 보이는 네트워크</p>' +
        row('CAFE_GUEST','손님용 · 비밀번호 있음','연결됨','wifi-ok') +
        row('CAFE_STAFF','직원용 · 비밀번호 있음','잠김','wifi-warn') +
        '<div class="wifi-zone"><strong>닿는 범위</strong><br>손님 구역 → 인터넷<br>손님 구역 → 계산대 구역은 막힘</div>' +
        '<button type="button" class="qr-primary" data-sheet="separated">연결 범위 확인하기</button>'
    },
    shared: {
      domainHtml: 'CAFE · 연결됨',
      detail: [['네트워크','CAFE'],['구역','하나의 구역'],['닿는 곳','인터넷, 계산대, 프린터가 같은 구역'],['설명','손님과 계산대가 같은 네트워크에 있을 수 있다.']],
      status: '범위가 넓음', color: 'var(--qd-amber)', title: '계산대까지 닿을 거리다',
      points: ['손님 폰과 계산대가 같은 네트워크에 있을 수 있다.','계산대 주소가 보이면 연결을 시도할 거리까지 온 것이다.','바로 뚫린다는 뜻은 아니지만, 나눠둔 경우보다 위험하다.'],
      action: '이렇게 하세요: 민감한 일은 모바일 데이터로 하세요. 가게 쪽에서는 손님용 구역을 따로 나누는 편이 낫습니다.',
      screen: '<h4>와이파이</h4><p class="qr-sub">이름이 하나만 보인다</p>' +
        row('CAFE','손님과 직원이 함께 사용','연결됨','wifi-warn') +
        '<div class="wifi-zone"><strong>같은 구역에서 보이는 기기</strong><br>계산대<br>주방 프린터<br>직원 컴퓨터</div>' +
        '<button type="button" class="qr-primary" data-sheet="shared">닿는 범위 확인하기</button>'
    },
    lookalike: {
      domainHtml: 'CAFE_GUEST_FREE · 비밀번호 없음',
      detail: [['네트워크','CAFE_GUEST_FREE'],['구역','누가 만들었는지 모름'],['닿는 곳','이 장비를 거쳐 인터넷으로 감'],['설명','가게 안내의 CAFE_GUEST와 이름이 다르다.']],
      status: '붙지 않기', color: 'var(--qd-red)', title: '누가 만든 것인지 알 수 없다',
      points: ['가게 이름과 비슷하지만 글자가 다르다.','비밀번호가 없어 누구나 붙을 수 있게 열려 있다.','붙으면 내 통신이 그 장비를 거쳐 간다.'],
      action: '이렇게 하세요: 신호가 세다고 붙지 마세요. 직원에게 정확한 이름을 묻거나 안내와 글자 하나까지 비교하세요.',
      screen: '<h4>와이파이</h4><p class="qr-sub">비슷한 이름이 여럿 보인다</p>' +
        row('CAFE_GUEST','안내에 적힌 이름 · 비밀번호 있음','공식 안내','wifi-ok') +
        row('CAFE_GUEST_FREE','비밀번호 없음 · 신호 강함','확인 필요','wifi-bad') +
        '<div class="wifi-zone"><strong>먼저 볼 것</strong><br>안내와 이름이 글자까지 같은지<br>비밀번호를 묻는지</div>' +
        '<button type="button" class="qr-primary qr-danger" data-sheet="lookalike">이 이름에 붙어보기</button>'
    },
    home: {
      domainHtml: 'HOME_GUEST · 연결됨',
      detail: [['네트워크','HOME_GUEST'],['구역','게스트 구역'],['닿는 곳','인터넷'],['설명','집 컴퓨터와 저장 장치 쪽으로는 갈 수 없게 나눈 설정이다.']],
      status: '집에서도 분리', color: 'var(--qd-green)', title: '손님은 인터넷만 쓴다',
      points: ['공유기의 게스트 네트워크를 켠다.','손님 폰은 인터넷만 쓰고 집 컴퓨터 쪽으로는 못 간다.','내 와이파이 비밀번호를 그대로 알려주지 않아도 된다.'],
      action: '이렇게 하세요: 손님이 오면 게스트 네트워크를 열어주세요. 원리는 카페와 같습니다.',
      screen: '<h4>와이파이</h4><p class="qr-sub">집에 손님이 왔다</p>' +
        row('HOME','내 기기용 · 비밀번호 있음','잠김','wifi-warn') +
        row('HOME_GUEST','손님용 · 인터넷만 허용','연결됨','wifi-ok') +
        '<div class="wifi-zone"><strong>닿는 범위</strong><br>게스트 구역 → 인터넷<br>게스트 구역 → 집 컴퓨터는 막힘</div>' +
        '<button type="button" class="qr-primary" data-sheet="home">게스트 범위 확인하기</button>'
    }
  };
  var sheets = {
    separated: ['구역이 나뉘어 있다', '손님 구역에서는 인터넷으로만 나갈 수 있고 계산대 구역으로는 갈 수 없다. 이름만이 아니라 뒤쪽 구역과 방화벽 규칙까지 나뉘어 있어야 한다.'],
    shared: ['같은 구역이다', '계산대와 프린터가 같은 구역에 보인다. 바로 뚫린다는 뜻은 아니지만, 닿을 수 있는 범위가 넓다는 게 문제다.'],
    lookalike: ['붙지 않는 게 맞다', '누가 만든 와이파이인지 알 수 없다. 붙는 순간 내 통신이 그 장비를 거쳐 간다. 직원에게 정확한 이름을 묻자.'],
    home: ['게스트 구역이다', '손님 폰은 인터넷만 쓰고 집 컴퓨터와 저장 장치 쪽으로는 못 간다. 편하게 쓰게 하되 닿는 범위는 줄인 것이다.']
  };
  var current = 'separated';
  var visited = { separated: true };
  var tabs = root.querySelectorAll('.qr-tab');
  var domain = root.querySelector('.qr-domain');
  var detail = root.querySelector('.qr-address-detail');
  var addressMain = root.querySelector('.qr-address-main');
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
  function renderDetail(rows) {
    detail.innerHTML = '';
    var dl = document.createElement('dl');
    rows.forEach(function (r) {
      var dt = document.createElement('dt'); dt.textContent = r[0];
      var dd = document.createElement('dd'); dd.textContent = r[1];
      dl.appendChild(dt); dl.appendChild(dd);
    });
    detail.appendChild(dl);
  }
  function render() {
    var s = scenes[current];
    domain.innerHTML = s.domainHtml;
    renderDetail(s.detail);
    screen.innerHTML = s.screen;
    screen.scrollTop = 0;
    sheet.hidden = true;
    pill.textContent = s.status;
    pill.style.color = s.color;
    resultTitle.textContent = s.title;
    resultList.innerHTML = '';
    s.points.forEach(function (p) {
      var li = document.createElement('li'); li.textContent = p; resultList.appendChild(li);
    });
    resultAction.textContent = s.action;
    var count = Object.keys(visited).length;
    resultCount.textContent = count + ' / 4';
    progressText.textContent = '지금까지 ' + count + ' / 4가지 상황을 확인했다.';
    progressFill.style.width = (count * 25) + '%';
    complete.hidden = count < 4;
    tabs.forEach(function (tab) {
      var key = tab.getAttribute('data-scene');
      tab.setAttribute('aria-selected', key === current ? 'true' : 'false');
      tab.querySelector('.qr-seen').textContent = visited[key] ? '✓' : '';
    });
    screen.querySelectorAll('[data-sheet]').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var item = sheets[btn.getAttribute('data-sheet')];
        if (!item) return;
        sheet.querySelector('strong').textContent = item[0];
        sheet.querySelector('p').textContent = item[1];
        sheet.hidden = false;
      });
    });
  }
  tabs.forEach(function (tab) {
    tab.addEventListener('click', function () {
      current = tab.getAttribute('data-scene');
      visited[current] = true;
      detail.hidden = true;
      addressMain.setAttribute('aria-expanded', 'false');
      render();
    });
  });
  addressMain.addEventListener('click', function () {
    detail.hidden = !detail.hidden;
    addressMain.setAttribute('aria-expanded', detail.hidden ? 'false' : 'true');
  });
  root.querySelector('.qr-refresh').addEventListener('click', function () { render(); });
  root.querySelector('.qr-sheet-close').addEventListener('click', function () { sheet.hidden = true; });
  root.querySelector('.qr-reset').addEventListener('click', function () {
    current = 'separated';
    visited = { separated: true };
    detail.hidden = true;
    addressMain.setAttribute('aria-expanded', 'false');
    render();
  });
  render();
})();
</script>

## 딥다이브

관제에서 네트워크 구역은 탐지의 기준선이 된다. 어느 구역에서 어느 구역으로 가는 연결인지 알아야, 정상인지 아닌지를 가를 수 있기 때문이다.

예를 들어 손님 구역에서 계산대 구역으로 연결을 시도하는 기록이 남았다면, 그건 막혔더라도 볼 신호다. 손님 폰이 계산대 주소를 하나씩 찔러보는 모습이면 더 그렇다.

반대로 계산대 구역에 처음 보는 기기가 붙었다면, 그 자체가 확인할 일이다. 계산대는 늘 같은 기기만 붙는 구역이라, 새 기기가 눈에 띈다.

그래서 볼 신호는 이렇게 정리된다.

- 손님 구역에서 내부 구역으로 가는 연결 시도
- 한 기기가 짧은 시간에 많은 주소를 찔러보는 모습
- 계산대나 서버 구역에 처음 보는 기기가 붙은 경우
- 평소와 다른 시간에 구역 사이 연결이 늘어난 경우

구역을 나누는 일은 막는 일이면서, 동시에 보는 일을 쉽게 만드는 일이다. 어디서 어디로 가는지가 보이면, 이상한 길도 보인다.

## 내가 챙길 것

- 카페에서는 손님용 이름이 따로 있는지 본다.
- 비슷한 이름이 여럿이면 직원에게 정확한 이름을 묻는다.
- 비밀번호 없는 와이파이에서는 민감한 일을 하지 않는다.
- 집에서는 손님에게 게스트 네트워크를 열어준다.
