---
layout: post
title: "보안 관제 × 사진 공유 링크를 보냈을 뿐인데, 왜 누구나 볼 수 있을까"
description: "가족 사진이나 문서를 링크로 공유할 때 자주 헷갈리는 권한 설정을 예로, 링크를 아는 것과 볼 수 있는 권한이 왜 다른지 정리한 학습 노트다."
categories: [security]
tags: [security, permission, sharing, detection, response]
toc: true
mermaid: true
date: 2026-12-25 08:00:00 +0900
---

> 링크를 보낸 사람만 볼 수 있는 게 아니다. 공유 설정이 "링크가 있는 누구나"면, 링크를 전달받은 사람도 볼 수 있다.
{:.wn-lede}

## 도입

크리스마스에 가족 사진을 찍으면 앨범 링크를 단톡방에 보내는 일이 많다. 문서를 같이 볼 때도 링크 하나로 공유한다. 편하다.

그런데 여기서 자주 헷갈리는 게 있다. 링크를 보냈다는 것과, 볼 수 있는 사람을 정했다는 것은 다른 일이다.

공유 권한은 보통 세 가지로 나뉜다. 나만 보기, 정한 사람만 보기, 링크가 있는 누구나 보기다. 세 번째로 두면 로그인하지 않은 사람도 링크만 있으면 열 수 있다. 링크를 받은 사람이 다른 곳에 다시 보내도 마찬가지다.

## 트러블슈팅

### 상황 1. "링크가 있는 누구나"로 열어뒀다

편하려고 고르는 설정이다. 문제는 링크가 어디까지 퍼졌는지 내가 알 수 없다는 점이다. 단톡방에서 다른 방으로, 다시 다른 사람에게 전달될 수 있다.

링크 주소가 길고 복잡해서 괜찮다고 생각하기 쉽다. 그건 주소를 맞히기 어렵다는 뜻이지, 권한을 확인한다는 뜻이 아니다. 링크를 아는 사람은 그대로 통과한다.

### 상황 2. 볼 수 있는 사람과 고칠 수 있는 사람을 섞었다

보기 권한과 편집 권한도 다르다. 보기만 하면 되는 사람에게 편집 권한을 주면, 파일을 지우거나 내용을 바꿀 수 있다. 사진 앨범이면 사진을 지울 수도 있다.

필요한 만큼만 여는 것을 최소 권한이라고 한다. 볼 사람에게는 보기만, 고칠 사람에게만 편집을 주는 것이다.

### 상황 3. 공유를 끄면 끝이라고 생각했다

공유를 끄면 그 뒤로는 링크로 열 수 없다. 하지만 이미 내려받은 파일은 회수할 수 없다. 그래서 민감한 파일은 처음부터 범위를 좁히는 게 중요하다.

서비스에 따라 만료 날짜를 정하거나, 내려받기를 막거나, 누가 언제 열었는지 기록을 볼 수 있다. 이런 기록을 접근 로그라고 한다.

## 해결 과정

| 설정 | 누가 볼 수 있는가 | 언제 쓰면 좋은가 |
|---|---|---|
| 나만 보기 | 나만 | 아직 공유할 필요가 없을 때 |
| 정한 사람만 | 초대받은 계정만 | 가족 사진, 같이 쓰는 문서 |
| 링크가 있는 누구나 | 링크를 아는 누구나 | 공개해도 되는 자료 |

핵심 질문은 하나다. **"링크를 누구에게 보냈는가"가 아니라 "링크를 아는 사람이 열 수 있는가"다.**

### 직접 눌러보기

<div class="qr-demo" id="share-phone-demo">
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
<p class="qr-guide">공유 설정을 하나씩 눌러보자. 휴대폰 화면의 공유 설정이 바뀌고, 오른쪽 카드에 누가 볼 수 있는지 나온다. 주소창을 누르면 설정이 어떻게 다른지도 펼쳐볼 수 있다.</p>
<div class="qr-tabs" role="tablist" aria-label="상황 고르기">
<button type="button" class="qr-tab" role="tab" data-scene="private" aria-selected="true"><span class="qr-seen" aria-hidden="true">✓</span><strong>상황 1</strong>나만 보기</button>
<button type="button" class="qr-tab" role="tab" data-scene="people" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 2</strong>정한 사람만</button>
<button type="button" class="qr-tab" role="tab" data-scene="link" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 3</strong>링크가 있는 누구나</button>
<button type="button" class="qr-tab" role="tab" data-scene="forward" aria-selected="false"><span class="qr-seen" aria-hidden="true"></span><strong>상황 4</strong>링크를 다른 사람에게 전달</button>
</div>
<div class="qr-toolbar"><span class="qr-hint">힌트: 링크를 누구에게 보냈는지가 아니라, 링크를 아는 사람이 열 수 있는지를 보자.</span><button type="button" class="qr-reset">초기화</button></div>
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
<p class="qr-complete" hidden>4/4를 다 봤다. 공유할 때는 보낼 사람보다 먼저 일반 액세스 설정을 확인하자.</p>
</section>
</div>
<script>
(function () {
  var root = document.getElementById('share-phone-demo');
  if (!root) return;
  var scenes = {"private": {"domainHtml": "photos.example.kr/album/family", "detail": [["전체 주소", "https://photos.example.kr/album/family"], ["공유 설정", "나만 보기"], ["열 수 있는 사람", "내 계정만"], ["설명", "링크를 알아도 로그인한 내 계정이 아니면 열리지 않는다."]], "status": "안전한 기본값", "color": "var(--qd-green)", "title": "링크를 보내도 열리지 않는다", "points": ["내 계정으로 로그인해야 열린다.", "링크를 다른 사람에게 전달해도 권한이 생기지 않는다.", "공유하려면 설정을 바꿔야 한다."], "action": "이렇게 하세요: 아직 공유할 필요가 없다면 나만 보기로 두세요.", "screen": "<h4>가족 사진</h4><p class=\"qr-sub\">사진 128장 · 공유 설정</p><div class=\"qr-photo-grid\" aria-hidden=\"true\"><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div></div><div class=\"qr-setting\"><div class=\"qr-setting-row\"><div><strong>일반 액세스</strong><small>제한됨 · 나만 볼 수 있음</small></div><span class=\"qr-badge \">나만 보기</span></div><div class=\"qr-setting-row\"><div class=\"qr-person\"><span class=\"qr-avatar\">나</span><div><strong>내 계정</strong><small>소유자</small></div></div><span class=\"qr-badge\">소유자</span></div></div><button type=\"button\" class=\"qr-primary\" data-sheet=\"private-link\">링크 복사해보기</button>"}, "people": {"domainHtml": "photos.example.kr/album/family", "detail": [["전체 주소", "https://photos.example.kr/album/family"], ["공유 설정", "정한 사람만"], ["열 수 있는 사람", "초대받은 계정"], ["설명", "링크가 전달돼도 초대받지 않은 계정은 막힌다."]], "status": "가족 공유에 맞음", "color": "var(--qd-green)", "title": "초대받은 계정만 열린다", "points": ["초대받은 계정만 열 수 있다.", "링크가 전달돼도 초대받지 않은 사람은 막힌다.", "누가 열었는지 기록으로 확인할 수 있는 경우가 많다."], "action": "이렇게 하세요: 가족 사진이나 같이 쓰는 문서는 사람을 정해 초대하세요.", "screen": "<h4>가족 사진</h4><p class=\"qr-sub\">사진 128장 · 공유 설정</p><div class=\"qr-photo-grid\" aria-hidden=\"true\"><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div></div><div class=\"qr-setting\"><div class=\"qr-setting-row\"><div><strong>일반 액세스</strong><small>제한됨 · 초대받은 사람만</small></div><span class=\"qr-badge \">정한 사람만</span></div><div class=\"qr-setting-row\"><div class=\"qr-person\"><span class=\"qr-avatar\">엄</span><div><strong>엄마</strong><small>초대받은 계정</small></div></div><span class=\"qr-badge\">보기 가능</span></div><div class=\"qr-setting-row\"><div class=\"qr-person\"><span class=\"qr-avatar\">아</span><div><strong>아빠</strong><small>초대받은 계정</small></div></div><span class=\"qr-badge\">보기 가능</span></div></div><button type=\"button\" class=\"qr-primary\" data-sheet=\"people-blocked\">초대받지 않은 사람이 열면?</button>"}, "link": {"domainHtml": "photos.example.kr/album/family", "detail": [["전체 주소", "https://photos.example.kr/album/family"], ["공유 설정", "링크가 있는 누구나"], ["열 수 있는 사람", "링크를 아는 누구나"], ["설명", "로그인하지 않아도 링크만 있으면 열린다."]], "status": "공개와 같음", "color": "var(--qd-amber)", "title": "링크를 아는 누구나 열린다", "points": ["로그인하지 않아도 링크만 있으면 열린다.", "링크를 전달받은 사람도 그대로 열 수 있다.", "어디까지 퍼졌는지 알기 어렵다."], "action": "이렇게 하세요: 공개해도 되는 자료에만 쓰세요. 이미 내려받은 파일은 공유를 꺼도 회수할 수 없습니다.", "screen": "<h4>가족 사진</h4><p class=\"qr-sub\">사진 128장 · 공유 설정</p><div class=\"qr-photo-grid\" aria-hidden=\"true\"><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div><div class=\"qr-photo\"></div></div><div class=\"qr-setting\"><div class=\"qr-setting-row\"><div><strong>일반 액세스</strong><small>링크가 있는 모든 사용자</small></div><span class=\"qr-badge qr-badge-open\">누구나</span></div><div class=\"qr-setting-row\"><div><strong>링크를 아는 사람</strong><small>로그인 없이 보기 가능</small></div><span class=\"qr-badge qr-badge-open\">뷰어</span></div></div><button type=\"button\" class=\"qr-primary\" data-sheet=\"link-copy\">링크 복사해보기</button>"}, "forward": {"domainHtml": "photos.example.kr/album/family", "detail": [["전체 주소", "https://photos.example.kr/album/family"], ["공유 설정", "링크가 있는 누구나"], ["전달한 사람", "가족 단톡방 밖의 지인"], ["설명", "설정이 누구나이면 전달받은 사람도 그대로 열 수 있다."]], "status": "범위를 모름", "color": "var(--qd-red)", "title": "전달되면 막을 방법이 없다", "points": ["링크를 받은 사람이 또 다른 사람에게 보낼 수 있다.", "누가 어디서 열었는지 특정하기 어렵다.", "공유를 끄면 새 접근은 막히지만, 이미 내려받은 사진은 남는다."], "action": "이렇게 하세요: 퍼지면 안 되는 사진은 링크 공유를 끄고, 정한 사람만으로 바꾸세요.", "screen": "<h4>메시지</h4><p class=\"qr-sub\">가족 단톡방</p><p class=\"qr-msg-date\">오늘 오후 7:12</p><div class=\"qr-bubble qr-bubble-me\"><p>가족 사진 여기 있어요</p><p class=\"qr-link-text\">photos.example.kr/album/family</p></div><div class=\"qr-bubble\"><p>링크 다른 모임에도 공유했어요. 다들 볼 수 있대요.</p></div><div class=\"qr-alert\"><strong>접근 기록</strong><br>모르는 기기에서 여러 번 열렸어요.</div><button type=\"button\" class=\"qr-primary qr-danger\" data-sheet=\"forward-stop\">공유 끄기</button>"}};
  var sheets = {"private-link": ["열리지 않는다", "나만 보기에서는 링크를 복사해 보내도 다른 계정에서는 열리지 않는다. 공유하려면 설정을 바꿔야 한다."], "people-blocked": ["권한이 없다고 뜬다", "초대받지 않은 계정은 링크가 있어도 막힌다. 링크와 권한이 따로 움직이는 설정이다."], "link-copy": ["누구에게든 열린다", "링크를 받은 사람은 로그인 없이 볼 수 있다. 보낼 상대만 정했다고 범위가 정해지는 것은 아니다."], "forward-stop": ["새 접근은 막힌다", "공유를 끄면 링크로 새로 여는 것은 막힌다. 다만 이미 내려받은 사진까지 회수되지는 않는다."]};
  var first = 'private';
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

관제에서 이 설정이 중요한 이유는, 사고가 나도 흔적이 적게 남기 때문이다. "링크가 있는 누구나"로 열린 파일은 로그인 기록 없이 열릴 수 있어서, 누가 봤는지 특정하기 어렵다.

그래서 회사에서는 외부 공유가 켜진 파일을 따로 모아 보는 경우가 많다. 볼 신호는 이런 것들이다.

- 평소와 다르게 한 번에 많은 파일이 외부 공유로 바뀐 경우
- 민감한 이름의 파일이 링크 공유로 열린 경우
- 짧은 시간에 여러 주소에서 같은 파일이 열린 경우
- 퇴사했거나 역할이 바뀐 계정에 편집 권한이 남아 있는 경우

반대로, 공개 자료를 링크로 여는 것 자체는 문제가 아니다. 문제는 내용과 설정이 맞지 않을 때 생긴다. 탐지 룰을 만들 때도 "링크 공유가 켜졌다" 하나로 알림을 울리면 오탐이 많아진다. 파일 종류, 공유 범위, 연 횟수를 함께 봐야 한다.

## 내가 챙길 것

- 사진이나 문서를 공유하기 전에 설정이 세 가지 중 무엇인지 먼저 확인한다.
- 볼 사람에게는 보기 권한만 준다. 편집은 고칠 사람에게만 준다.
- 다 쓴 공유 링크는 끈다. 만료 날짜를 정할 수 있으면 정한다.
- 민감한 파일은 링크 공유 대신 정한 사람만 보기로 연다.
