---
layout: post
title: "보안 관제 × 탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기"
description: "탐지 룰을 오탐·미탐·우회라는 반례 세 가지로 일부러 깨보고, Wazuh·CrowdSec 같은 도구와 리눅스 로그 기초를 한 흐름으로 정리한 학습 노트다."
categories: [security]
tags: [security, detection, response, wazuh, crowdsec, linux, ai-agent]
toc: true
mermaid: true
date: 2026-12-22 22:09:00 +0900
---

## 1. 도입 (Context & Goal)

> 탐지 룰은 만들었다고 끝이 아니라, 오탐·미탐·우회라는 반례 세 가지로 일부러 깨봐야 믿을 수 있다.
{: .wn-lede}

### 당시 목표

- 독자가 탐지 룰 하나를 반례 세 가지로 검증하는 순서를 말할 수 있다.
- Wazuh와 CrowdSec가 각각 무엇을 맡는지, 유료 EDR의 완전한 대체가 아닌 이유를 구분할 수 있다.
- 리눅스에서 로그가 어디에 쌓이고, 왜 `/var/log`와 `/proc`를 알아야 탐지가 되는지 설명할 수 있다.

비유: 탐지 룰은 건물 입구의 경비원이다. 경비원을 세웠다고 안전한 것이 아니라, 정상 손님을 막지는 않는지(오탐), 뒷문으로 들어오는 사람을 놓치지는 않는지(미탐), 모자를 바꿔 쓴 침입자를 알아보는지(우회)를 직접 시험해야 한다.

```mermaid
flowchart TB
  subgraph done [이번 정리]
    Rule[탐지 룰 검증 순서]
    Stack[Wazuh · CrowdSec 역할 구분]
  end
  subgraph learn [이번 학습]
    Q[룰이 틀릴 수 있는 지점]
    A[반례 세 가지로 깨보기]
    F[고친 룰과 남은 과제]
    Q --> A --> F
  end
  done --> learn
```

이 글은 인스타그램에 모아둔 개발 릴스 중 보안 관제 탐지·대응 관련성이 높은 것들을 골라 정리한 학습 노트다. 아직 직접 돌려보지 않은 도구는 계획으로 표시했고, 출처 링크는 글 끝에 모았다.

## 2. 트러블슈팅 (Micro-Debugging)

막힌 지점은 명령어를 몰라서가 아니라, 개념이 섞인 지점이었습니다.

| 증상처럼 보이는 것 | 실제 원인에 가까운 것 |
| --- | --- |
| 알림이 많이 오니 탐지가 잘 된다 | 정상 행위까지 잡는 오탐일 수 있다. 알림 수와 탐지 품질은 다른 지표다. |
| 알림이 없으니 공격이 없다 | 로그가 수집되지 않아 룰이 볼 재료 자체가 없는 미탐일 수 있다. |
| 무료 도구로 바꾸면 유료 EDR과 같다 | Wazuh(SIEM/XDR 탐지)와 CrowdSec(침입 탐지·차단)는 역할이 다르고, CrowdStrike 같은 EDR의 완전한 대체는 아니다. 셀프호스팅 운영 부담도 직접 진다. |
| AI가 취약점을 찾았다고 하니 확정이다 | 코드만 읽은 추측일 수 있다. 실제로 재현해봐야 확정이다. |

```mermaid
flowchart LR
  Suspect[룰을 의심한다] --> Check[반례로 확인한다] --> Act[룰을 고친다]
```

## 3. 해결 과정 & 코드 (Solution)

### 3-1. 실무로 한 일 (Before / After)

**Before**

```text
룰을 작성한다 → 배포한다 → 알림이 오면 대응한다.
룰이 틀렸는지는 실제 사건이 터져야 안다.
```

**After**

```text
룰을 작성한다 → 반례 세 가지로 깨본다 → 고친다 → 배포한다.
오탐(정상 행위를 잡는가), 미탐(로그가 없어 놓치는가), 우회(변형하면 빠져나가는가).
```

순서:

1. 룰이 잡아야 할 공격 한 가지를 문장으로 적는다. 예: "로그인 실패가 짧은 시간에 반복되면 알린다."
2. 오탐 반례를 만든다. 정상 사용자가 비밀번호를 몇 번 틀리는 경우에도 울리는지 본다.
3. 미탐 반례를 만든다. 로그 수집이 끊긴 상태에서도 룰이 조용한지, 그 침묵을 알아챌 방법이 있는지 본다.
4. 우회 반례를 만든다. 속도를 늦추거나 계정을 바꿔가며 시도하면 빠져나가는지 본다.
5. 세 반례 중 하나라도 통과하지 못하면 룰을 고치고 다시 깨본다.

이 방식은 AI 보안 에이전트가 SQL 인젝션을 코드 읽기로 끝내지 않고 퍼징과 실제 공격 재현까지 거쳐 수정 보고서를 내는 흐름과 닮았다. 탐지도 추측이 아니라 재현으로 검증하는 것이다.

도구 쪽에서는 셀프호스팅 조합이 참고가 된다. Wazuh는 로그를 모아 탐지하는 SIEM/XDR 역할, CrowdSec는 침입 시도를 탐지해 차단하는 역할이다. 다만 "테스트할 땐 빌리고, 돈이 되면 소유하라"는 주장처럼, 셀프호스팅은 비용을 아끼는 대신 운영 부담을 직접 지는 선택이다.

기초 쪽에서는 리눅스 파일구조가 바탕이 된다. 실행 파일은 `/bin`, 설정은 `/etc`, 로그와 가변 데이터는 `/var`, 사용자 공간은 `/home`, 장치는 `/dev`, 커널이 메모리에 만드는 가상 파일시스템은 `/proc`이다. 탐지 룰이 보는 로그가 `/var/log`에 쌓이고, 프로세스 상태는 `/proc`에서 읽히므로, 이 구조를 모르면 룰이 왜 조용한지 진단할 수 없다.

낯선 탐지 룰 레포를 분석할 때는 GitHub 주소만 바꿔 쓰는 도구도 쓸 수 있다. `githubdiagram.com`은 레포 구조를 그림으로, `gitingest.com`은 코드를 AI에 넣을 텍스트 하나로 뽑아준다. 큰 레포는 전체가 수백만 토큰이 될 수 있어 필요한 폴더만 골라 줄이는 것이 핵심이다.

### 직접 눌러보기

<div class="dr-demo">
<style>
.dr-demo{--dd-bg:#0f1115;--dd-panel:#171a21;--dd-line:#2a2f3a;--dd-text:#e6e8eb;--dd-muted:#9aa3b2;--dd-blue:#5b9dff;--dd-green:#4caf7d;--dd-red:#e5736b;--dd-amber:#d9a441;background:var(--dd-bg);border:1px solid var(--dd-line);border-radius:6px;color:var(--dd-text);margin:16px 0;padding:18px;word-break:keep-all;overflow-wrap:break-word}
.dr-demo *{box-sizing:border-box}
.dr-demo button{font:inherit}
.dr-demo .dr-guide{color:var(--dd-muted);line-height:1.65;margin:0 0 14px}
.dr-demo .dr-tabs{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.dr-demo .dr-tab{background:var(--dd-panel);border:1px solid var(--dd-line);border-radius:6px;color:var(--dd-muted);cursor:pointer;line-height:1.45;padding:10px;text-align:left}
.dr-demo .dr-tab strong{color:var(--dd-text);display:block;font-size:.82em;margin-bottom:2px}
.dr-demo .dr-tab[aria-selected="true"]{border-color:var(--dd-blue);box-shadow:inset 0 0 0 1px var(--dd-blue);color:var(--dd-text)}
.dr-demo .dr-tab .dr-seen{color:var(--dd-green);float:right;font-size:.85em}
.dr-demo .dr-toolbar{align-items:center;display:flex;gap:12px;justify-content:space-between;margin:12px 0}
.dr-demo .dr-hint{color:var(--dd-muted);font-size:.9em;line-height:1.5}
.dr-demo .dr-reset{background:transparent;border:1px solid var(--dd-line);border-radius:6px;color:var(--dd-text);cursor:pointer;flex:none;padding:7px 12px}
.dr-demo .dr-layout{align-items:start;display:grid;gap:18px;grid-template-columns:minmax(280px,360px) 1fr}
.dr-demo .dr-phone{background:#111318;border:1px solid #3a4150;border-radius:34px;margin:0 auto;max-width:360px;overflow:hidden;padding:10px;width:100%}
.dr-demo .dr-phone-inner{background:#f7f7f5;border-radius:26px;color:#1c2129 !important;overflow:hidden;position:relative}
.dr-demo .dr-phone-inner h4,.dr-demo .dr-phone-inner strong,.dr-demo .dr-phone-inner b{color:#1c2129 !important}
.dr-demo .dr-phone-inner p,.dr-demo .dr-phone-inner li,.dr-demo .dr-phone-inner dd{color:#1c2129 !important}
.dr-demo .dr-status{align-items:center;color:#1c2129 !important;display:flex;font-size:13px;font-weight:700;justify-content:space-between;padding:10px 18px 4px}
.dr-demo .dr-status-icons{align-items:flex-end;display:flex;gap:5px}
.dr-demo .dr-bars{display:flex;align-items:flex-end;gap:2px}
.dr-demo .dr-bars i{background:#1c2129;display:block;width:3px}
.dr-demo .dr-battery{border:1.5px solid #1c2129;border-radius:4px;height:11px;position:relative;width:23px}
.dr-demo .dr-battery::after{background:#1c2129;content:"";height:5px;left:2px;position:absolute;top:2px;width:15px}
.dr-demo .dr-rule-wrap{padding:8px 12px 10px}
.dr-demo .dr-rule-bar{align-items:center;background:#ececea;border:1px solid #d8d8d2;border-radius:999px;display:flex;gap:7px;padding:4px 12px 4px 6px}
.dr-demo .dr-rule-main{align-items:center;background:transparent;border:0;color:#1c2129 !important;cursor:pointer;display:flex;flex:1;gap:7px;min-width:0;padding:5px 0;text-align:left}
.dr-demo .dr-rule-name{font-size:13px;font-weight:700;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.dr-demo .dr-refresh{background:transparent;border:0;border-radius:999px;color:#3c4656;cursor:pointer;flex:none;font-size:19px;height:32px;line-height:1;width:32px}
.dr-demo .dr-refresh.dr-spinning{animation:dr-spin .55s linear}
@keyframes dr-spin{to{transform:rotate(360deg)}}
.dr-demo .dr-rule-detail{background:#fff;border:1px solid #dddeda;border-radius:6px;color:#1c2129 !important;font-size:13px;line-height:1.55;margin-top:8px;padding:10px 12px}
.dr-demo .dr-rule-detail[hidden]{display:none}
.dr-demo .dr-rule-detail dl{display:grid;gap:5px 10px;grid-template-columns:64px 1fr;margin:0}
.dr-demo .dr-rule-detail dt{color:#68707d !important;font-weight:700}
.dr-demo .dr-rule-detail dd{color:#1c2129 !important;margin:0;overflow-wrap:anywhere}
.dr-demo .dr-screen{color:#1c2129 !important;height:500px;overflow-y:auto;padding:18px 18px 30px;scrollbar-width:thin}
.dr-demo .dr-screen h4{color:#1c1e22 !important;font-size:24px;line-height:1.3;margin:4px 0 6px}
.dr-demo .dr-screen .dr-sub{color:#68707d !important;line-height:1.55;margin:0 0 18px}
.dr-demo .dr-alert{border:1px solid;border-radius:6px;color:#1c2129 !important;margin-bottom:14px;padding:14px}
.dr-demo .dr-alert b{display:block;font-size:17px;margin-bottom:4px}
.dr-demo .dr-alert span{color:#4c5563 !important;display:block;font-size:13px;line-height:1.55}
.dr-demo .dr-alert-ok{background:#eef7f1;border-color:#bcdcc8}
.dr-demo .dr-alert-bad{background:#fff3f2;border-color:#efc4c0}
.dr-demo .dr-alert-warn{background:#fdf6e7;border-color:#ecd9ae}
.dr-demo .dr-alert-none{background:#f0f1f3;border-color:#d5d9e0}
.dr-demo .dr-metrics{display:grid;gap:10px;grid-template-columns:1fr 1fr;margin-bottom:14px}
.dr-demo .dr-metric{background:#fff;border:1px solid #e2e2dc;border-radius:6px;color:#1c2129 !important;padding:12px}
.dr-demo .dr-metric span{color:#68707d !important;display:block;font-size:12px;margin-bottom:4px}
.dr-demo .dr-metric strong{font-size:20px}
.dr-demo .dr-log{background:#171a21;border:1px solid #2a2f3a;border-radius:6px;color:#e6e8eb !important;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:12px;line-height:1.8;overflow-wrap:anywhere;padding:12px 14px}
.dr-demo .dr-log .dr-log-ok{color:#7fd6a8 !important}
.dr-demo .dr-log .dr-log-bad{color:#ff9d94 !important}
.dr-demo .dr-log .dr-log-warn{color:#e8c37a !important}
.dr-demo .dr-log .dr-log-dim{color:#9aa3b2 !important}
.dr-demo .dr-primary{background:#2563eb;border:0;border-radius:6px;color:#fff;cursor:pointer;font-weight:700;margin-top:14px;padding:13px;width:100%}
.dr-demo .dr-danger{background:#c0392b}
.dr-demo .dr-sheet{background:#fff;border-top:1px solid #d8d8d2;bottom:0;box-shadow:0 -8px 24px rgba(15,17,21,.16);color:#1c2129 !important;left:0;line-height:1.6;padding:18px;position:absolute;right:0;z-index:3}
.dr-demo .dr-sheet[hidden]{display:none}
.dr-demo .dr-sheet strong{color:#1c2129 !important;display:block;font-size:17px;margin-bottom:5px}
.dr-demo .dr-sheet p{color:#4c5563 !important;margin:0}
.dr-demo .dr-sheet button{background:#1c2129;border:0;border-radius:6px;color:#fff;cursor:pointer;font-weight:700;margin-top:14px;padding:11px;width:100%}
.dr-demo .dr-homebar{background:#1c2129;border-radius:999px;height:4px;margin:8px auto 7px;width:120px}
.dr-demo .dr-result{background:var(--dd-panel);border:1px solid var(--dd-line);border-radius:6px;padding:18px}
.dr-demo .dr-result-top{align-items:center;display:flex;gap:10px;justify-content:space-between}
.dr-demo .dr-status-pill{border:1px solid currentColor;border-radius:999px;font-size:12px;font-weight:800;padding:4px 9px}
.dr-demo .dr-result h4{color:var(--dd-text) !important;font-size:20px;line-height:1.4;margin:12px 0 10px}
.dr-demo .dr-result ul{line-height:1.7;margin:0;padding-left:20px}
.dr-demo .dr-action{border-top:1px solid var(--dd-line);line-height:1.65;margin:16px 0 0;padding-top:14px}
.dr-demo .dr-progress{color:var(--dd-muted);font-size:.9em;margin-top:18px}
.dr-demo .dr-progress-track{background:#242a35;border-radius:999px;height:6px;margin-top:7px;overflow:hidden}
.dr-demo .dr-progress-fill{background:var(--dd-blue);height:100%;transition:width .25s ease;width:25%}
.dr-demo .dr-complete{color:var(--dd-green);font-weight:700;line-height:1.6;margin:12px 0 0}
.dr-demo .dr-complete[hidden]{display:none}
@media (max-width:760px){.dr-demo{padding:14px}.dr-demo .dr-tabs{grid-template-columns:1fr 1fr}.dr-demo .dr-layout{grid-template-columns:1fr}.dr-demo .dr-screen{height:470px}}
</style>
<p class="dr-guide">상황을 하나씩 눌러보자. 같은 탐지 룰 하나에 서로 다른 로그를 넣어보면, 경보가 울리는 경우와 조용한 경우의 뜻이 달라진다. 룰 이름 바를 누르면 룰 조건도 펼쳐볼 수 있다.</p>
<div class="dr-tabs" role="tablist" aria-label="탐지 룰 상황 고르기">
<button type="button" class="dr-tab" role="tab" data-scene="normal" aria-selected="true"><span class="dr-seen" aria-hidden="true">✓</span><strong>상황 1</strong>정상 트래픽</button>
<button type="button" class="dr-tab" role="tab" data-scene="attack" aria-selected="false"><span class="dr-seen" aria-hidden="true"></span><strong>상황 2</strong>공격 패턴</button>
<button type="button" class="dr-tab" role="tab" data-scene="falsepos" aria-selected="false"><span class="dr-seen" aria-hidden="true"></span><strong>상황 3</strong>오탐</button>
<button type="button" class="dr-tab" role="tab" data-scene="falseneg" aria-selected="false"><span class="dr-seen" aria-hidden="true"></span><strong>상황 4</strong>미탐</button>
</div>
<div class="dr-toolbar"><span class="dr-hint">힌트: 경보가 울렸는지보다, 왜 울렸고 왜 조용한지를 보자. 휴대폰 안 버튼도 눌러볼 수 있다.</span><button type="button" class="dr-reset">초기화</button></div>
<div class="dr-layout">
<div class="dr-phone" aria-label="관제 경보 화면 예시">
<div class="dr-phone-inner">
<div class="dr-status"><span>9:41</span><span class="dr-status-icons" aria-hidden="true"><span class="dr-bars"><i style="height:4px"></i><i style="height:6px"></i><i style="height:8px"></i><i style="height:10px"></i></span><span class="dr-battery"></span></span></div>
<div class="dr-rule-wrap">
<div class="dr-rule-bar">
<button type="button" class="dr-rule-main" aria-expanded="false" aria-label="룰 조건 자세히 보기"><span aria-hidden="true">◎</span><span class="dr-rule-name">룰: 로그인 실패 5회 / 5분</span></button>
<button type="button" class="dr-refresh" aria-label="새로고침">↻</button>
</div>
<div class="dr-rule-detail" hidden></div>
</div>
<div class="dr-screen"></div>
<div class="dr-sheet" hidden role="status"><strong></strong><p></p><button type="button" class="dr-sheet-close">닫기</button></div>
<div class="dr-homebar" aria-hidden="true"></div>
</div>
</div>
<section class="dr-result" aria-live="polite">
<div class="dr-result-top"><span class="dr-status-pill"></span><span class="dr-result-count"></span></div>
<h4></h4>
<ul></ul>
<p class="dr-action"></p>
<div class="dr-progress"><span class="dr-progress-text"></span><div class="dr-progress-track"><div class="dr-progress-fill"></div></div></div>
<p class="dr-complete" hidden>4/4를 다 봤다. 룰은 공격에서 울리는지만이 아니라, 정상에서 조용한지, 로그가 끊겨도 알아채는지도 같이 검증하자.</p>
</section>
</div>
<script>
(function () {
  var root = document.querySelector('.dr-demo');
  if (!root) return;
  var detail = [['룰 이름','로그인 실패 반복 탐지'],['조건','같은 계정 로그인 실패 5회 이상 / 5분'],['보는 로그','인증 서버 로그인 로그'],['설명','짧은 시간에 실패가 몰리면 비밀번호를 맞혀보는 시도로 보고 경보를 울린다.']];
  var scenes = {
    normal: {
      status: '경보 없음', color: 'var(--dd-green)', title: '정상에서는 조용하다',
      points: ['평소 로그인 성공과 가끔 있는 실패 1~2회는 기준 아래라 경보가 없다.','정상 트래픽에서 조용한 것도 검증 결과다. 이게 없으면 오탐을 알 수 없다.','기준을 너무 낮추면 이 화면부터 경보로 가득 찬다.'],
      action: '검증 포인트: 공격 샘플만 넣지 말고, 평소 로그를 넣었을 때 조용한지도 같이 확인하세요.',
      screen: '<h4>관제 경보</h4><p class="dr-sub">최근 5분 · 인증 서버</p>' +
        '<div class="dr-alert dr-alert-ok"><b>경보 없음</b><span>기준을 넘은 계정이 없습니다.</span></div>' +
        '<div class="dr-metrics"><div class="dr-metric"><span>로그인 성공</span><strong>128건</strong></div><div class="dr-metric"><span>로그인 실패</span><strong>3건</strong></div></div>' +
        '<div class="dr-log"><span class="dr-log-dim">09:37</span> <span class="dr-log-ok">SUCCESS</span> user=kim<br><span class="dr-log-dim">09:38</span> <span class="dr-log-warn">FAIL</span> user=lee (1회)<br><span class="dr-log-dim">09:40</span> <span class="dr-log-ok">SUCCESS</span> user=lee</div>' +
        '<button type="button" class="dr-primary" data-sheet="normal">이 상태 확인하기</button>'
    },
    attack: {
      status: '경보 발생', color: 'var(--dd-red)', title: '공격 패턴에서 울린다',
      points: ['같은 계정에 실패가 12회 몰려 기준 5회를 넘겼다.','공격 샘플을 실제로 넣어 울리는지 확인해야 룰이 동작한다고 말할 수 있다.','속도를 늦추거나 계정을 바꿔가며 시도하는 우회도 따로 시험한다.'],
      action: '검증 포인트: 공격을 재현해 경보가 뜨는지 보고, 변형한 공격에서도 뜨는지 이어서 확인하세요.',
      screen: '<h4>관제 경보</h4><p class="dr-sub">최근 5분 · 인증 서버</p>' +
        '<div class="dr-alert dr-alert-bad"><b>경보: 로그인 실패 반복</b><span>admin 계정 · 5분 동안 12회 실패</span></div>' +
        '<div class="dr-metrics"><div class="dr-metric"><span>실패 횟수</span><strong>12회</strong></div><div class="dr-metric"><span>기준</span><strong>5회</strong></div></div>' +
        '<div class="dr-log"><span class="dr-log-dim">09:36</span> <span class="dr-log-bad">FAIL</span> user=admin<br><span class="dr-log-dim">09:37</span> <span class="dr-log-bad">FAIL</span> user=admin<br><span class="dr-log-dim">09:38</span> <span class="dr-log-bad">FAIL</span> user=admin … 총 12회</div>' +
        '<button type="button" class="dr-primary dr-danger" data-sheet="attack">경보 열기</button>'
    },
    falsepos: {
      status: '오탐 의심', color: 'var(--dd-amber)', title: '정상 사용자를 잡았다',
      points: ['비밀번호를 바꾼 직후 옛 비밀번호로 5회 실패해 경보가 울렸다.','그 뒤 본인이 새 비밀번호로 성공했다면 공격과 맥락이 다르다.','오탐이 쌓이면 진짜 경보까지 무시하게 된다.'],
      action: '검증 포인트: 정상 사용자가 틀리는 경우를 반례로 넣어보고, 성공 여부와 시간대 같은 맥락을 룰에 더할지 정하세요.',
      screen: '<h4>관제 경보</h4><p class="dr-sub">최근 5분 · 인증 서버</p>' +
        '<div class="dr-alert dr-alert-warn"><b>경보: 로그인 실패 반복</b><span>park 계정 · 5분 동안 5회 실패 후 성공</span></div>' +
        '<div class="dr-metrics"><div class="dr-metric"><span>실패 횟수</span><strong>5회</strong></div><div class="dr-metric"><span>그 뒤 결과</span><strong>성공</strong></div></div>' +
        '<div class="dr-log"><span class="dr-log-dim">09:35</span> <span class="dr-log-warn">FAIL</span> user=park ×5<br><span class="dr-log-dim">09:39</span> <span class="dr-log-ok">SUCCESS</span> user=park<br><span class="dr-log-dim">메모</span> 비밀번호 변경 직후</div>' +
        '<button type="button" class="dr-primary" data-sheet="falsepos">정상인지 확인하기</button>'
    },
    falseneg: {
      status: '조용하지만 위험', color: 'var(--dd-red)', title: '로그가 없어서 못 본다',
      points: ['경보가 없는 게 아니라, 룰이 볼 로그 자체가 들어오지 않고 있다.','수집이 끊긴 침묵과 공격이 없는 평온은 화면에서 같아 보인다.','로그가 일정 시간 안 들어오면 그 자체를 경보로 만들어야 한다.'],
      action: '검증 포인트: 로그 수집을 끊어보고, 룰이 조용한 것을 알아챌 방법이 있는지 확인하세요.',
      screen: '<h4>관제 경보</h4><p class="dr-sub">최근 5분 · 인증 서버</p>' +
        '<div class="dr-alert dr-alert-none"><b>경보 없음</b><span>그런데 마지막 로그가 42분 전입니다.</span></div>' +
        '<div class="dr-metrics"><div class="dr-metric"><span>들어온 로그</span><strong>0건</strong></div><div class="dr-metric"><span>마지막 수신</span><strong>42분 전</strong></div></div>' +
        '<div class="dr-log"><span class="dr-log-dim">08:59</span> <span class="dr-log-ok">SUCCESS</span> user=choi<br><span class="dr-log-dim">09:00~</span> <span class="dr-log-bad">수신 없음</span> 수집 에이전트 응답 없음</div>' +
        '<button type="button" class="dr-primary dr-danger" data-sheet="falseneg">수집 상태 확인하기</button>'
    }
  };
  var sheets = {
    normal: ['정상 상태다', '기준 아래의 실패는 경보로 만들지 않았다. 정상에서 조용한 것도 룰 검증의 한 축이다.'],
    attack: ['경보를 열었다', '같은 계정에 실패가 몰렸다. 출발지와 성공 여부를 확인하고, 필요하면 계정 잠금이나 차단으로 대응한다.'],
    falsepos: ['맥락을 확인했다', '비밀번호 변경 직후 본인이 성공한 경우다. 이런 오탐이 반복되면 기준이나 예외 조건을 손봐야 한다.'],
    falseneg: ['수집이 끊겼다', '로그가 안 들어오면 룰은 아무것도 볼 수 없다. 수집 중단 자체를 알리는 경보가 따로 필요하다.']
  };
  var current = 'normal';
  var visited = { normal: true };
  var tabs = root.querySelectorAll('.dr-tab');
  var detailEl = root.querySelector('.dr-rule-detail');
  var ruleMain = root.querySelector('.dr-rule-main');
  var screen = root.querySelector('.dr-screen');
  var sheet = root.querySelector('.dr-sheet');
  var pill = root.querySelector('.dr-status-pill');
  var resultTitle = root.querySelector('.dr-result h4');
  var resultList = root.querySelector('.dr-result ul');
  var resultAction = root.querySelector('.dr-action');
  var resultCount = root.querySelector('.dr-result-count');
  var progressText = root.querySelector('.dr-progress-text');
  var progressFill = root.querySelector('.dr-progress-fill');
  var complete = root.querySelector('.dr-complete');
  function renderDetail() {
    detailEl.innerHTML = '';
    var dl = document.createElement('dl');
    detail.forEach(function (row) {
      var dt = document.createElement('dt'); dt.textContent = row[0];
      var dd = document.createElement('dd'); dd.textContent = row[1];
      dl.appendChild(dt); dl.appendChild(dd);
    });
    detailEl.appendChild(dl);
  }
  function render() {
    var scene = scenes[current];
    tabs.forEach(function (tab) {
      var active = tab.getAttribute('data-scene') === current;
      tab.setAttribute('aria-selected', active ? 'true' : 'false');
      tab.querySelector('.dr-seen').textContent = visited[tab.getAttribute('data-scene')] ? '✓' : '';
    });
    screen.innerHTML = scene.screen;
    screen.scrollTop = 0;
    sheet.hidden = true;
    detailEl.hidden = true;
    ruleMain.setAttribute('aria-expanded', 'false');
    pill.textContent = scene.status;
    pill.style.color = scene.color;
    resultTitle.textContent = scene.title;
    resultList.innerHTML = '';
    scene.points.forEach(function (point) {
      var li = document.createElement('li'); li.textContent = point;
      resultList.appendChild(li);
    });
    resultAction.textContent = scene.action;
    var count = Object.keys(visited).length;
    resultCount.textContent = count + ' / 4';
    progressText.textContent = '지금까지 ' + count + ' / 4가지 상황을 확인했어요.';
    progressFill.style.width = (count * 25) + '%';
    complete.hidden = count !== 4;
    screen.querySelectorAll('[data-sheet]').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var data = sheets[btn.getAttribute('data-sheet')];
        sheet.querySelector('strong').textContent = data[0];
        sheet.querySelector('p').textContent = data[1];
        sheet.hidden = false;
      });
    });
  }
  tabs.forEach(function (tab) {
    tab.addEventListener('click', function () {
      current = tab.getAttribute('data-scene');
      visited[current] = true;
      render();
    });
  });
  ruleMain.addEventListener('click', function () {
    var open = detailEl.hidden;
    if (open) renderDetail();
    detailEl.hidden = !open;
    ruleMain.setAttribute('aria-expanded', open ? 'true' : 'false');
  });
  root.querySelector('.dr-sheet-close').addEventListener('click', function () { sheet.hidden = true; });
  root.querySelector('.dr-refresh').addEventListener('click', function () {
    var btn = this;
    btn.classList.remove('dr-spinning'); void btn.offsetWidth; btn.classList.add('dr-spinning');
    render();
  });
  root.querySelector('.dr-reset').addEventListener('click', function () {
    current = 'normal'; visited = { normal: true }; render();
  });
  render();
})();
</script>
</div>

### 3-2. 셀프 점검 Q&A

아래가 이번 학습의 핵심입니다.

<div class="wn-round" markdown="1">

#### 라운드 A — 탐지 룰 검증

**질문.** 탐지 룰을 배포하기 전에 무엇을 확인해야 하는가?

**내 답.** 오탐, 로그 누락으로 인한 미탐, 변형 우회라는 반례 세 가지로 일부러 깨봐야 한다.

**모범 답.** 룰이 잡아야 할 공격을 문장으로 적고, 정상 행위를 잡는지(오탐), 로그가 끊기면 조용히 놓치는지(미탐), 속도와 계정을 바꾸면 빠져나가는지(우회)를 각각 재현해 확인한 뒤 배포한다.

</div>

<div class="wn-round" markdown="1">

#### 라운드 B — 도구 역할 구분

**질문.** Wazuh와 CrowdSec를 쓰면 유료 EDR을 완전히 대체할 수 있는가?

**내 답.** 아니다. Wazuh는 SIEM/XDR 탐지, CrowdSec는 침입 탐지·차단이라 역할이 다르고, 셀프호스팅 운영 부담도 직접 진다.

**모범 답.** 두 도구는 탐지와 차단의 한 축을 맡을 수 있지만, 엔드포인트 행위 탐지까지 포함한 EDR의 완전한 대체로 보기는 어렵다. 비용 절감과 운영 부담을 함께 계산해 선택한다.

</div>

### 3-3. 점수 한눈에

| 라운드 | 주제 | 한 줄 피드백 |
| --- | --- | --- |
| A | 탐지 룰 검증 | 반례 세 가지를 재현까지 하는 것이 핵심 |
| B | 도구 역할 구분 | 도구 이름보다 맡는 역할로 구분하기 |

성장 곡선: 처음에는 알림이 오면 탐지가 되는 줄 알았고, 끝에는 룰을 반례로 깨보는 검증 순서를 말하게 됐다. 남은 과제는 실제 룰 하나를 골라 반례 세 가지를 직접 재현해보는 것이다.

## 4. 딥다이브 (What I Learned)

### Framework Deep-Dive

Wazuh는 여러 장비의 로그를 한곳에 모아 규칙으로 탐지하는 관제실이고, CrowdSec는 문 앞에서 수상한 방문자를 막는 경비에 가깝다. 둘 다 탐지·대응의 일부를 맡지만, 맡는 자리가 다르므로 하나로 다른 하나를 대신할 수 없다.

### Performance & Memory (리스크)

셀프호스팅 탐지 스택은 로그 저장 용량과 운영 인력이 곧 비용이다. 로그를 많이 모을수록 저장과 검색 비용이 커지고, 룰을 손보지 않으면 오탐 알림이 쌓여 정작 중요한 알림을 놓친다. 이번 범위에서는 도구 도입보다 검증 순서 정립이 먼저라 비용이 크지 않다.

### Industry Convention

같은 변경을 PR로 올리면 리뷰에서 먼저 보는 것은 룰 자체보다 검증 기록이다. 어떤 반례를 만들었고, 오탐이 얼마나 늘거나 줄었는지가 함께 있어야 룰 변경을 승인할 수 있다. 반복되는 룰 패턴은 중복을 찾아 표준화해두면 리뷰와 유지보수가 쉬워진다.

### 내가 챙길 것 3가지

1. 룰을 쓰기 전에 잡아야 할 공격을 한 문장으로 적는다. 문장이 안 되면 룰도 흐려진다.
2. 알림이 없을 때를 의심한다. 로그 수집이 끊긴 침묵과 공격이 없는 평온은 겉으로 같아 보인다.
3. AI가 찾은 취약점과 룰의 탐지 결과는 재현으로 확정한다. 추측 단계의 결과를 확정처럼 보고하지 않는다.

## 출처

- 셀프호스팅으로 갈아타기 (CrowdStrike→Wazuh+CrowdSec 포함) — https://www.instagram.com/reel/DhIagAxNMCc/
- 리눅스 파일구조 & 데이터맵 — https://www.instagram.com/reel/DhCzhHFuies/
- Cloudflare 보안 점검 도구 — https://www.instagram.com/reel/Df9qjeFPPfD/
- AI 보안 에이전트가 SQL 인젝션을 직접 재현해 검증 — https://www.instagram.com/reel/Df6qNuasKfo/
- AI에게 중복을 찾아 표준화하게 하기 — https://www.instagram.com/reel/DgpYixZB1-a/
- GitHub URL만 바꿔 쓰는 4가지 — https://www.instagram.com/reel/DgUrxxBht1s/
