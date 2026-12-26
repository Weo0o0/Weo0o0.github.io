---
layout: post
title: "보안 관제 × 택배 문자의 링크를 눌렀다면, 어디까지 했는지가 먼저다"
description: "연말에 자주 오는 택배 사칭 문자를 예로, 링크를 연 것과 정보를 입력한 것과 앱을 설치한 것의 대응이 왜 달라지는지 정리한 학습 노트다."
categories: [security]
tags: [security, smishing, phishing, detection, response]
toc: true
mermaid: true
date: 2026-12-24 08:00:00 +0900
---

> 택배 문자의 링크를 눌렀다고 바로 감염되는 것은 아니다. 대응은 그다음에 무엇을 했는지에 따라 달라진다.
{:.wn-lede}

## 도입

연말에는 택배 문자가 자주 온다. 주문한 물건도 많고, 선물로 보낸 물건도 있다. 그래서 "배송 주소가 틀려서 보류됐다"는 문자가 오면 일단 눌러보고 싶어진다.

이렇게 문자 메시지로 가짜 사이트에 접속하게 만드는 수법을 스미싱(smishing)이라고 한다. 문자(SMS)와 피싱(phishing)을 합친 말이다.

문제는 눌렀다는 사실 하나로 대응이 정해지지 않는다는 점이다. 링크만 연 경우, 개인정보를 입력한 경우, 앱까지 설치한 경우는 서로 다른 상황이다.

## 트러블슈팅

### 상황 1. 링크만 열었다

페이지를 연 것만으로는 보통 앱이 설치되지 않는다. 이때 할 일은 창을 닫고, 최근에 받은 파일이나 새로 설치된 앱이 있는지 확인하는 것이다.

다만 아무 일도 없었다고 단정하면 안 된다. 페이지가 열리면서 파일이 받아졌을 수도 있다. 다운로드 목록에 모르는 파일이 있으면 열지 말고 지운다.

### 상황 2. 이름, 카드 번호, 인증번호를 입력했다

이때부터는 계정과 돈의 문제다. 입력한 정보가 무엇인지에 따라 대응이 갈린다.

- 아이디와 비밀번호를 넣었다면, 공식 앱이나 공식 사이트에서 비밀번호를 바꾼다. 같은 비밀번호를 쓰는 다른 계정도 함께 바꾼다.
- 카드 번호를 넣었다면 카드사에 알리고, 결제 내역을 확인한다.
- 인증번호를 넣었다면 이미 결제가 진행됐을 수 있다. 통신사와 카드사의 결제 내역부터 확인한다.

문자 속 링크로 다시 들어가서 바꾸면 안 된다. 공식 앱을 직접 열거나, 주소를 직접 입력해서 들어간다.

### 상황 3. 앱을 설치했다

가장 조심해야 하는 단계다. 모르는 앱은 문자와 연락처를 읽거나, 인증번호를 가로채거나, 같은 문자를 지인에게 보낼 수 있다.

먼저 비행기 모드를 켜서 네트워크를 끊는다. 그다음 백신 앱으로 검사하고, 모르는 앱을 지운다. 지워지지 않거나 이상한 동작이 계속되면 서비스센터나 118 상담을 이용한다. 118은 한국인터넷진흥원(KISA)의 해킹·스팸 상담 번호다.

돈이 빠져나갔다면 112와 해당 금융회사에 바로 연락해 지급정지를 요청한다.

## 해결 과정

| 어디까지 했는가 | 먼저 할 일 |
|---|---|
| 문자만 받았다 | 링크를 누르지 않고, 공식 앱이나 주문 내역에서 배송을 확인한다 |
| 링크만 열었다 | 창을 닫고, 다운로드 파일과 새로 설치된 앱을 확인한다 |
| 정보를 입력했다 | 공식 경로로 비밀번호를 바꾸고, 카드사와 통신사 결제 내역을 확인한다 |
| 앱을 설치했다 | 네트워크를 끊고, 백신 검사와 앱 삭제를 한다 |
| 돈이 빠져나갔다 | 112와 금융회사에 연락해 지급정지를 요청한다 |

핵심 질문은 하나다. **"링크를 눌렀는가"가 아니라 "그다음에 무엇을 했는가"다.**

### 직접 눌러보기

<div class="qr-demo" id="delivery-phone-demo">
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

.qr-demo .qr-photo-grid{display:grid;gap:8px;grid-template-columns:repeat(3,1fr);margin:12px 0}
.qr-demo .qr-photo{aspect-ratio:1;background:linear-gradient(160deg,#dbeafe,#fef3c7);border:1px solid #d8d8d2;border-radius:6px}
.qr-demo .qr-photo:nth-child(2){background:linear-gradient(160deg,#dcfce7,#dbeafe)}
.qr-demo .qr-photo:nth-child(3){background:linear-gradient(160deg,#fce7f3,#fef3c7)}
.qr-demo .qr-photo:nth-child(4){background:linear-gradient(160deg,#e0e7ff,#dcfce7)}
.qr-demo .qr-photo:nth-child(5){background:linear-gradient(160deg,#fef3c7,#fce7f3)}
.qr-demo .qr-photo:nth-child(6){background:linear-gradient(160deg,#dbeafe,#e0e7ff)}
.qr-demo .qr-setting{background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;margin-top:12px;padding:14px}
.qr-demo .qr-setting-row{align-items:center;border-top:1px solid #ececea;display:flex;gap:10px;justify-content:space-between;padding:11px 0}
.qr-demo .qr-setting-row:first-child{border-top:0;padding-top:0}
.qr-demo .qr-setting-row small{color:#68707d !important;display:block;margin-top:2px}
.qr-demo .qr-avatar{align-items:center;background:#dbeafe;border-radius:999px;color:#1d4ed8 !important;display:flex;flex:none;font-weight:800;height:38px;justify-content:center;width:38px}
.qr-demo .qr-person{align-items:center;display:flex;gap:10px;min-width:0}
.qr-demo .qr-badge{border:1px solid #cfd3da;border-radius:999px;color:#3c4656 !important;flex:none;font-size:12px;font-weight:700;padding:4px 8px}
.qr-demo .qr-badge-open{border-color:#f2d492;color:#8a5a00 !important}
.qr-demo .qr-badge-danger{border-color:#efc4c0;color:#c0392b !important}
.qr-demo .qr-msg-date{color:#68707d !important;font-size:12px;margin:4px 0 14px;text-align:center}
.qr-demo .qr-bubble{background:#fff;border:1px solid #e2e2dc;border-radius:6px 18px 18px 18px;color:#1c2129 !important;line-height:1.6;margin:0 36px 12px 0;padding:14px}
.qr-demo .qr-bubble-me{background:#2563eb;border-color:#2563eb;border-radius:18px 6px 18px 18px;color:#fff !important;margin:0 0 12px 48px}
.qr-demo .qr-bubble-me p{color:#fff !important}
.qr-demo .qr-link-text{color:#2563eb !important;font-weight:700;overflow-wrap:anywhere}
.qr-demo .qr-alert{background:#fff3f2;border:1px solid #efc4c0;border-radius:6px;color:#1c2129 !important;line-height:1.6;margin-top:12px;padding:14px}
.qr-demo .qr-ok{background:#f0fdf4;border:1px solid #bbf7d0;border-radius:6px;color:#1c2129 !important;line-height:1.6;margin-top:12px;padding:14px}
</style>
<p class="qr-guide">어디까지 했는지 하나씩 눌러보자. 휴대폰 화면이 그 단계로 바뀌고, 오른쪽 카드에 지금 해야 할 일이 나온다. 주소창을 누르면 단계가 어떻게 다른지도 펼쳐볼 수 있다.</p>
<div class="qr-tabs" role="tablist" aria-label="상황 고르기">
<button type="button" class="qr-tab" role="tab" data-scene="link" aria-selected="true"><span class="qr-seen" aria-hidden="true">✓</span><strong>상황 1</strong>링크만 눌렀다</button>
<button type="button" class="qr-tab" role="tab" data-scene="info" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 2</strong>개인정보 입력</button>
<button type="button" class="qr-tab" role="tab" data-scene="app" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 3</strong>앱 설치</button>
<button type="button" class="qr-tab" role="tab" data-scene="pay" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 4</strong>결제·인증번호</button>
</div>
<div class="qr-toolbar"><span class="qr-hint">힌트: 링크를 눌렀는지가 아니라, 그다음에 무엇을 했는지를 보자.</span><button type="button" class="qr-reset">초기화</button></div>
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
<p class="qr-complete" hidden>4/4를 다 봤다. 택배 문자를 눌렀다면 어디까지 했는지부터 나누어 보자.</p>
</section>
</div>
<script>
(function () {
  var root = document.getElementById('delivery-phone-demo');
  if (!root) return;
  var scenes = {"link": {"domainHtml": "parcel-check.example.kr/track", "detail": [["전체 주소", "https://parcel-check.example.kr/track"], ["보낸 곳", "모르는 번호의 문자"], ["지금 단계", "링크만 열었다"], ["설명", "아직 정보를 넣거나 앱을 설치하지는 않았다."]], "status": "위험도 낮음", "color": "var(--qd-green)", "title": "창을 닫고 받은 파일을 확인한다", "points": ["열린 창을 닫는다.", "다운로드 목록에 모르는 파일이 있으면 열지 말고 지운다.", "새로 설치된 앱이 있는지 확인한다."], "action": "이렇게 하세요: 페이지를 연 것만으로는 보통 앱이 설치되지 않지만, 파일이 받아졌을 수 있어 단정하지 마세요.", "screen": "<h4>문자</h4><p class=\"qr-sub\">모르는 번호</p><p class=\"qr-msg-date\">오늘 오전 9:41</p><div class=\"qr-bubble\"><p>[택배] 배송 주소가 확인되지 않아 보류됐습니다. 아래에서 주소를 확인해 주세요.</p><p class=\"qr-link-text\">parcel-check.example.kr/track</p></div><div class=\"qr-ok\"><strong>아직 입력한 정보는 없어요.</strong><br>링크를 연 단계에서 멈추면 대응이 가장 간단해요.</div><button type=\"button\" class=\"qr-primary\" data-sheet=\"close-window\">창 닫기</button>"}, "info": {"domainHtml": "parcel-check.example.kr/track", "detail": [["전체 주소", "https://parcel-check.example.kr/track"], ["보낸 곳", "모르는 번호의 문자"], ["지금 단계", "개인정보를 입력했다"], ["설명", "입력한 정보에 따라 비밀번호, 카드, 통신사 확인이 갈린다."]], "status": "위험도 중간", "color": "var(--qd-amber)", "title": "공식 경로로 비밀번호부터 바꾼다", "points": ["공식 앱을 직접 열거나 주소를 직접 입력해 비밀번호를 바꾼다. 같은 비밀번호를 쓰는 다른 계정도 함께 바꾼다.", "카드 번호를 넣었다면 카드사에 알리고 결제 내역을 확인한다.", "인증번호를 넣었다면 통신사와 카드사의 결제 내역부터 확인한다."], "action": "이렇게 하세요: 문자 속 링크로 다시 들어가서 바꾸지 마세요.", "screen": "<h4>배송 주소 확인</h4><p class=\"qr-sub\">주소를 다시 입력해 주세요</p><div class=\"qr-field-label\">이름</div><div class=\"qr-field\">입력한 이름이 표시되는 칸</div><div class=\"qr-field-label\">휴대폰 번호</div><div class=\"qr-field\">010-0000-0000</div><div class=\"qr-field-label\">카드 번호</div><div class=\"qr-field\">카드 번호를 입력하세요</div><button type=\"button\" class=\"qr-primary qr-danger\" data-sheet=\"info-sent\">제출하기</button>"}, "app": {"domainHtml": "parcel-check.example.kr/app", "detail": [["전체 주소", "https://parcel-check.example.kr/app"], ["보낸 곳", "모르는 번호의 문자"], ["지금 단계", "앱을 설치했다"], ["설명", "모르는 앱은 문자와 연락처를 읽거나 인증번호를 가로챌 수 있다."]], "status": "위험도 높음", "color": "var(--qd-red)", "title": "네트워크부터 끊는다", "points": ["비행기 모드를 켜서 네트워크를 끊는다.", "백신 앱으로 검사하고, 모르는 앱을 지운다.", "지워지지 않거나 이상한 동작이 계속되면 서비스센터나 118 상담을 이용한다."], "action": "이렇게 하세요: 앱을 지우기 전에 비행기 모드부터 켜세요. 돈이 빠져나갔다면 112와 금융회사에 연락하세요.", "screen": "<div class=\"qr-app-card\"><div class=\"qr-app-icon\">택</div><h4>택배 조회 앱</h4><p class=\"qr-rating\">설치가 완료됐어요</p><span class=\"qr-apk\">문자 링크에서 설치</span><ul class=\"qr-permissions\"><li>문자 읽기</li><li>연락처 접근</li><li>다른 앱 위에 표시</li></ul><button type=\"button\" class=\"qr-primary qr-danger\" data-sheet=\"app-installed\">앱 열기</button></div>"}, "pay": {"domainHtml": "parcel-check.example.kr/pay", "detail": [["전체 주소", "https://parcel-check.example.kr/pay"], ["보낸 곳", "모르는 번호의 문자"], ["지금 단계", "결제·인증번호를 입력했다"], ["설명", "이미 결제가 진행됐을 수 있어 지급정지가 먼저다."]], "status": "즉시 대응", "color": "var(--qd-red)", "title": "112와 금융회사에 먼저 연락한다", "points": ["돈이 빠져나갔다면 112와 해당 금융회사에 바로 연락해 지급정지를 요청한다.", "통신사와 카드사의 결제 내역을 확인한다.", "인증번호를 넣은 계정의 비밀번호를 공식 경로로 바꾼다."], "action": "이렇게 하세요: 화면을 더 누르지 말고, 다른 전화나 공식 앱으로 금융회사에 연락하세요.", "screen": "<h4>인증번호 입력</h4><p class=\"qr-sub\">문자로 받은 번호를 입력해 주세요</p><div class=\"qr-field-label\">인증번호</div><div class=\"qr-field\">6자리 숫자</div><div class=\"qr-alert\"><strong>결제 알림</strong><br>방금 결제가 승인됐다는 문자가 왔어요.</div><button type=\"button\" class=\"qr-primary qr-danger\" data-sheet=\"pay-done\">확인</button>"}};
  var sheets = {"close-window": ["여기서 멈추면 된다", "창을 닫고 다운로드 목록과 새로 설치된 앱만 확인하자. 배송은 공식 앱이나 주문 내역에서 확인한다."], "info-sent": ["정보가 넘어갔다", "공식 앱을 직접 열어 비밀번호를 바꾸고, 카드사와 통신사 결제 내역을 확인하자. 문자 속 링크로는 다시 들어가지 않는다."], "app-installed": ["열지 않는 게 맞다", "비행기 모드를 켜서 네트워크를 끊고, 백신 검사 뒤 모르는 앱을 지우자."], "pay-done": ["지급정지가 먼저다", "112와 금융회사에 바로 연락해 지급정지를 요청하고, 결제 내역을 확인하자."]};
  var first = 'link';
  var current = first;
  var visited = {}; visited[first] = true;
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
    tabs.forEach(function (tab) {
      var key = tab.getAttribute('data-scene');
      tab.setAttribute('aria-selected', key === current ? 'true' : 'false');
      tab.querySelector('.qr-seen').textContent = visited[key] ? '✓' : '';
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
  root.querySelector('.qr-refresh').addEventListener('click', function () {
    var button = this;
    button.classList.remove('qr-spinning');
    void button.offsetWidth;
    button.classList.add('qr-spinning');
    render();
  });
  root.querySelector('.qr-reset').addEventListener('click', function () {
    current = first;
    visited = {}; visited[first] = true;
    render();
  });
  screen.addEventListener('click', function (event) {
    var sheetButton = event.target.closest('[data-sheet]');
    if (sheetButton) showSheet(sheetButton.getAttribute('data-sheet'));
  });
  root.querySelector('.qr-sheet-close').addEventListener('click', closeSheet);
  render();
})();
</script>
</div>

## 딥다이브

### 관제에서 봐야 할 신호

스미싱은 한 사람에게만 오지 않는다. 같은 문구가 짧은 시간에 많은 사람에게 가고, 링크의 도메인도 자주 바뀐다. 도메인은 사이트 주소에서 `example.com`처럼 서비스를 구분하는 부분이다.

탐지할 때는 이런 신호를 같이 본다.

- 공식 도메인과 철자가 조금만 다른 주소가 쓰인다.
- 링크를 누르면 주소가 여러 번 바뀌며 다른 사이트로 넘어간다. 이렇게 자동으로 다른 주소로 보내는 것을 리다이렉트(redirect)라고 한다.
- 평소 배송 조회 페이지와 달리 앱 설치 파일(APK)을 받게 한다. APK는 안드로이드 앱 설치 파일이다.
- 같은 문구, 같은 링크가 짧은 시간에 반복해서 신고된다.
- 새로 만든 도메인이 택배사나 쇼핑몰 이름을 흉내 낸다.

하나만으로는 정상일 수 있다. 공식 문자도 짧은 링크를 쓸 수 있고, 리다이렉트도 흔하다. 그래서 문구, 도메인, 설치 파일, 신고 패턴을 함께 봐야 오탐을 줄일 수 있다.

```mermaid
flowchart TD
    A[택배 문자 수신] --> B{공식 앱·주문 내역과 맞는가}
    B -->|맞다| C[공식 경로로 배송 확인]
    B -->|다르다| D[링크를 누르지 않고 신고·삭제]
    D --> E[문구·도메인·링크 패턴 수집]
    E --> F[같은 패턴이 반복되는지 확인]
```

### 내가 챙길 것

- 배송 확인은 문자 속 링크가 아니라 공식 앱이나 주문 내역에서 한다.
- 링크를 눌렀다면, 입력한 정보와 설치한 앱이 있는지부터 적어둔다. 기억이 흐려지기 전에 적는 것이 대응 순서를 정하는 데 도움이 된다.
- 비밀번호, 카드, 인증번호 중 무엇을 넣었는지에 따라 연락할 곳이 달라진다.
- 탐지 룰을 만들 때는 링크 하나만 보지 않고 문구, 도메인, 리다이렉트, 설치 파일, 반복 신고를 함께 조건으로 잡는다.
- 평소 점검 항목은 [보안 점검](/security-check/) 탭에 정리해둔 목록으로 확인한다.

## 정리

택배 문자는 일상에서 자주 보는 만큼, 관제에서도 자주 보는 공격 경로다. 눌렀는지만 묻는 것으로는 부족하다. 어디까지 했는지를 나눠야 대응 순서가 정해지고, 탐지 조건도 구체적으로 만들 수 있다.
