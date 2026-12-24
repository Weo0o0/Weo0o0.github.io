---
title: 오디오북
icon: fas fa-headphones
permalink: /audiobook/
order: 1
---

<style>
.ab-wrap{word-break:keep-all;overflow-wrap:break-word;line-height:1.65}
.ab-filters{display:flex;flex-wrap:wrap;gap:8px;margin:18px 0 12px}
.ab-chip{border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:6px 12px;cursor:pointer;font-size:.92em}
.ab-chip[aria-pressed="true"]{border-color:#6ea8fe;color:#6ea8fe}
.ab-list{display:flex;flex-direction:column;gap:12px;margin:12px 0 24px}
.ab-card{display:flex;gap:20px;align-items:center;background:var(--wn-card,#161a20);border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;padding:24px;color:inherit;text-decoration:none;transition:border-color .15s ease}
.ab-card:hover{border-color:#6ea8fe;color:inherit;text-decoration:none}
.ab-card:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-card h3{margin:0;font-size:1.3em;font-weight:400;line-height:1.45}
.ab-meta{display:flex;flex-wrap:wrap;gap:8px 28px;color:var(--text-muted-color,#8b93a1);font-size:.9em;margin-top:18px}
.ab-meta i{margin-right:7px}
.ab-detail-meta{margin:14px 0 4px}
.ab-card p{margin:10px 0 0;color:var(--text-muted-color,#8b93a1);line-height:1.65}
.ab-back{display:inline-block;margin:4px 0 18px;color:var(--text-muted-color,#8b93a1);text-decoration:none}
.ab-back:hover{color:#6ea8fe;text-decoration:none}
.ab-back:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-player{margin:0 0 24px}
.ab-player h2{margin:0;font-size:1.55em;font-weight:600;line-height:1.4}
.ab-player .ab-summary{margin:10px 0 0;font-size:.95em;color:var(--text-muted-color,#8b93a1);line-height:1.65}
.ab-stage{margin-top:22px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:22px}
.ab-current-wrap{background:var(--wn-card-hover,#1c2129);border-radius:6px;padding:24px 24px 20px}
.ab-current{font-size:clamp(1.15em,2.4vw,1.5em);font-weight:600;line-height:1.55;word-break:keep-all;overflow-wrap:break-word}
.ab-current .ab-key{color:#6ea8fe}
.ab-underline{height:3px;background:rgb(var(--wn-line-rgb,255 255 255)/14%);border-radius:2px;margin-top:26px;overflow:hidden}
.ab-underline span{display:block;height:100%;width:0;background:#6ea8fe;transition:width .2s linear}
.ab-playerbar{margin-top:16px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:20px 22px}
.ab-time-row{display:flex;align-items:center;gap:16px;color:var(--text-muted-color,#8b93a1);font-variant-numeric:tabular-nums}
.ab-progress{flex:1;accent-color:#6ea8fe;min-width:0}
.ab-controls-row{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;margin-top:18px}
.ab-controls{display:flex;gap:10px;align-items:center}
.ab-controls button,.ab-speeds button{border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:transparent;color:inherit;padding:10px 16px;cursor:pointer;font-size:.95em}
.ab-controls button:focus-visible,.ab-speeds button:focus-visible,.ab-progress:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-controls .ab-play{background:#6ea8fe;border-color:#6ea8fe;color:#0f1115;font-weight:600;min-width:150px;padding:14px 22px}
.ab-speeds{display:flex;gap:8px;flex-wrap:wrap}
.ab-speeds button[aria-pressed="true"]{border-color:#6ea8fe;color:#6ea8fe}
.ab-count{margin-top:14px;color:var(--text-muted-color,#8b93a1);font-size:.9em}
.ab-count strong{color:#6ea8fe;font-weight:600}
.ab-all{margin-top:16px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:14px 18px}
.ab-all summary{cursor:pointer;color:var(--text-muted-color,#8b93a1)}
.ab-sentences{max-height:260px;overflow-y:auto;padding:10px 4px 2px;scroll-behavior:smooth}
.ab-sentence{display:block;width:100%;text-align:left;background:transparent;border:0;color:inherit;cursor:pointer;padding:8px 6px;font-size:.95em;line-height:1.65;opacity:.62}
.ab-sentence span{position:relative}
.ab-sentence.active{opacity:1;font-weight:600;color:#6ea8fe}
.ab-sentence.active span{box-shadow:inset 0 -3px 0 #6ea8fe}
.ab-visual{margin-top:22px;padding:4px 6px 6px;min-height:190px;overflow:hidden}
.ab-visual h3{margin:0 0 12px;font-size:.95em;font-weight:600}
.ab-svg{width:100%;height:auto;display:block;--speed:1}
.ab-svg text{fill:#e6e8eb;font-size:15px;font-family:inherit;word-break:keep-all}
.ab-svg .mut{fill:#8b93a1}.ab-svg .acc{fill:#6ea8fe}.ab-svg .red{fill:#e06c60}.ab-svg .org{fill:#d9a441}.ab-svg .grn{fill:#57ab5a}
.ab-svg .mono{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:14px}
.ab-svg .small{font-size:12.5px}.ab-svg .big{font-size:19px;font-weight:600}
.ab-svg rect.dev{fill:#161a20;stroke:#2a303a}.ab-svg rect.dev2{fill:#1c2129;stroke:#2a303a}
.ab-svg rect.accb{fill:#161a20;stroke:#6ea8fe}.ab-svg rect.redb{fill:#161a20;stroke:#e06c60}
.ab-svg rect.orgb{fill:#161a20;stroke:#d9a441}.ab-svg rect.grnb{fill:#161a20;stroke:#57ab5a}
.ab-svg line.link{stroke:#2a303a;stroke-width:2}.ab-svg line.linkA{stroke:#6ea8fe;stroke-width:2}
.ab-svg path.wire{fill:none;stroke:#6ea8fe;stroke-width:3;stroke-linecap:round}
.ab-svg .pop{opacity:0;transform-box:fill-box;transform-origin:center;animation:abPop calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .fade{opacity:0;animation:abFade calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .slide{opacity:0;animation:abSlide calc(var(--dur,1.2s)/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .dimto{animation:abDim calc(.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .shake{transform-box:fill-box;transform-origin:top center;animation:abShake calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) 2}
.ab-svg .plug{animation:abPlug calc(1.1s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .bounce{animation:abBounce calc(1.2s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .gate{transform-box:fill-box;transform-origin:top center;transform:scaleY(0);animation:abGate calc(.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .scan{animation:abScan calc(1.4s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .draw{transform-box:fill-box;transform-origin:left center;transform:scaleX(0);animation:abGateX calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .led{fill:#2a303a;animation:abLed calc(.3s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .swapout{animation:abSwapOut calc(.4s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
@keyframes abPop{from{opacity:0;transform:scale(.82)}to{opacity:1;transform:scale(1)}}
@keyframes abFade{from{opacity:0}to{opacity:1}}
@keyframes abSlide{0%{opacity:0;transform:translate(var(--fx,0px),var(--fy,0px))}25%{opacity:1}100%{opacity:1;transform:translate(var(--tx,0px),var(--ty,0px))}}
@keyframes abDim{to{opacity:.32}}
@keyframes abShake{0%,100%{transform:rotate(0)}25%{transform:rotate(9deg)}55%{transform:rotate(-8deg)}80%{transform:rotate(4deg)}}
@keyframes abPlug{0%{opacity:0;transform:translateX(-150px)}55%{opacity:1;transform:translateX(8px)}75%{transform:translateX(-4px)}100%{opacity:1;transform:translateX(0)}}
@keyframes abBounce{0%{opacity:0;transform:translate(var(--fx,0px),var(--fy,0px))}55%{opacity:1;transform:translate(calc(var(--tx,0px)*.72),var(--ty,0px))}78%{transform:translate(var(--tx,0px),var(--ty,0px))}100%{opacity:1;transform:translate(calc(var(--tx,0px)*.9),var(--ty,0px))}}
@keyframes abGate{to{transform:scaleY(1)}}
@keyframes abGateX{to{transform:scaleX(1)}}
@keyframes abScan{0%{opacity:0;transform:translateX(0)}20%{opacity:1}100%{opacity:0;transform:translateX(var(--tx,180px))}}
@keyframes abLed{to{fill:#57ab5a}}
@keyframes abSwapOut{to{opacity:0}}
.ab-related{margin-top:28px;padding-top:16px;border-top:1px solid var(--main-border-color,#2a303a)}
.ab-paused .ab-visual *{animation-play-state:paused!important}
.ab-card-main{flex:1;min-width:0}.ab-listen{flex:0 0 140px;box-sizing:border-box;padding:14px 12px;border-radius:6px;background:#6ea8fe;color:#0f1115;font-weight:600;text-align:center;line-height:1.4}
@media(max-width:640px){.ab-card{padding:20px;flex-direction:column;align-items:stretch}.ab-listen{flex-basis:auto;width:100%}.ab-switch{min-width:0;width:100%}.ab-stage{padding:14px}.ab-current-wrap{padding:18px 16px}.ab-controls .ab-play{min-width:120px}.ab-speeds button{padding:10px 12px}}
@media(prefers-reduced-motion:reduce){.ab-visual *,.ab-sentence{animation:none!important;transition:none!important;opacity:1!important;transform:none!important}.ab-sentences{scroll-behavior:auto}}
</style>

<div class="ab-wrap" id="ab-wrap">
  <div id="ab-list-view">
    <p>짧은 보안 이야기를 음성으로 듣는 목록이다. 편을 누르면 재생 화면으로 이동한다.</p>
    <div class="ab-filters" id="ab-filters" aria-label="주제 필터"></div>
    <div class="ab-list" id="ab-list"></div>
  </div>
  <section class="ab-player ab-paused" id="ab-player" aria-label="오디오북 재생" hidden>
    <a class="ab-back" href="/audiobook/" id="ab-back">← 오디오북 목록</a>
    <h2 id="ab-now-title"></h2>
    <p class="ab-summary" id="ab-now-summary"></p>
    <div class="ab-stage">
      <div class="ab-current-wrap">
        <div class="ab-current" id="ab-current" aria-live="polite"></div>
        <div class="ab-underline" aria-hidden="true"><span id="ab-underline-fill"></span></div>
      </div>
      <div class="ab-visual" id="ab-visual"></div>
    </div>
    <div class="ab-playerbar">
      <div class="ab-time-row">
        <span id="ab-time-cur">0:00</span>
        <input class="ab-progress" id="ab-progress" type="range" min="0" max="1000" value="0" aria-label="재생 위치">
        <span id="ab-time-dur">0:00</span>
      </div>
      <div class="ab-controls-row">
        <div class="ab-controls">
          <button type="button" id="ab-prev" aria-label="이전 문장"><i class="fas fa-step-backward" aria-hidden="true"></i></button>
          <button type="button" class="ab-play" id="ab-play">▶ 재생</button>
          <button type="button" id="ab-next" aria-label="다음 문장"><i class="fas fa-step-forward" aria-hidden="true"></i></button>
        </div>
        <div class="ab-speeds" id="ab-speeds" aria-label="재생 속도">
          <button type="button" data-speed="0.75" aria-pressed="false">0.75배</button>
          <button type="button" data-speed="1" aria-pressed="true">1배</button>
          <button type="button" data-speed="1.25" aria-pressed="false">1.25배</button>
          <button type="button" data-speed="1.5" aria-pressed="false">1.5배</button>
        </div>
      </div>
      <div class="ab-count" id="ab-count"></div>
    </div>
    <details class="ab-all">
      <summary>문장 목록에서 눌러 재생</summary>
      <div class="ab-sentences" id="ab-sentences"></div>
    </details>
    <div class="ab-related"><a id="ab-related" href="#"></a></div>
  </section>
  <noscript>자바스크립트를 켜면 오디오북 목록과 재생 화면이 나온다.</noscript>
</div>

<script>
(function(){
var TRACKS=[{"id": "open-door-is-quiet", "title": "열린 문은 조용하다", "summary": "관리자 경로 로그에서 404 반복보다 200 성공 접근을 먼저 봐야 하는 이유와 NAC 격리, 셀프호스팅 탐지 도구", "date": "2026-12-24", "topic": "탐지와 대응", "audio": "/assets/audio/open-door-is-quiet.mp3.b64", "duration_seconds": 85.73, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 오늘은 웹 서버 로그를 볼 때, 시끄러운 기록보다 조용한 기록이 더 위험할 수 있다는 이야기를 할게요.", "start": 0.0, "end": 7.32, "duration": 7.32, "visual": {"type": "title_card", "title": "열린 문은 조용하다", "description": "제목 카드와 함께 오늘 주제를 한 줄로 보여준다.", "content": "404 반복보다 200 성공 접근을 먼저 보자"}}, {"index": 1, "text": "공격자는 관리자 페이지를 찾으려고 여러 주소를 두드려요. 없는 주소는 404, 즉 찾을 수 없다는 기록이 남아요.", "start": 7.67, "end": 15.95, "duration": 8.28, "visual": {"type": "log_screen", "title": "관리자 경로 탐색 로그", "description": "실제 웹 로그처럼 관리자 경로 요청과 404 응답이 반복되는 화면을 보여준다.", "content": "GET /admin/ 404\nGET /phpmyadmin/ 404\nGET /wp-admin/ 404\nGET /manager.html 404"}}, {"index": 2, "text": "그런데 그 사이에 200, 즉 성공했다는 기록이 섞여 있으면 이야기가 달라져요. 두드린 문은 울리고, 열린 문은 조용하거든요.", "start": 16.3, "end": 25.18, "duration": 8.88, "visual": {"type": "log_screen", "title": "404 사이에 섞인 200", "description": "404 목록 중간에 200 응답 한 줄을 강조해서 보여준다.", "content": "GET /admin/ 404\nGET /setup.php 200  ← 성공\nGET /wp-admin/ 404\nGET /setup.php 200  ← 또 성공"}}, {"index": 3, "text": "404가 반복되는 것만으로 경보를 만들면, 정작 성공한 접근을 놓칠 수 있어요. 경로와 상태 코드를 같이 봐야 해요.", "start": 25.53, "end": 34.01, "duration": 8.48, "visual": {"type": "table", "title": "경로와 상태 코드를 같이 보기", "description": "상태 코드만 볼 때와 경로까지 같이 볼 때의 차이를 표로 비교한다.", "content": "보는 방식 | 놓치는 것\n404 반복만 | 성공한 200 접근\n경로 + 상태 코드 | 없음"}}, {"index": 4, "text": "비슷한 생각은 회사 네트워크 입구에서도 써요. 랜 포트에 아무 기기나 꽂으면, 그 기기가 누구인지부터 확인하는 거예요.", "start": 34.36, "end": 42.36, "duration": 8.0, "visual": {"type": "diagram", "title": "랜 포트에 기기를 꽂는 순간", "description": "노트북이 랜 포트에 연결되고 확인 절차로 이어지는 그림을 보여준다.", "content": "기기 연결 → 신원 확인 → 허용 또는 격리"}}, {"index": 5, "text": "이 확인을 맡는 게 NAC예요. 직원, 협력사, 방문객을 나눠서, 기준에 못 미치면 격리된 네트워크로 보내요.", "start": 42.71, "end": 50.63, "duration": 7.92, "visual": {"type": "diagram", "title": "NAC가 기기를 나누는 방식", "description": "직원, 협력사, 방문객, 기준 미달 기기를 서로 다른 네트워크로 나누는 도식을 보여준다.", "content": "직원 → 업무 네트워크\n협력사 → 제한 네트워크\n방문객 → 인터넷만\n기준 미달 → 격리"}}, {"index": 6, "text": "미인가 기기가 붙은 것 자체가 탐지의 시작이고, 격리하는 게 곧 대응이에요. 탐지와 대응이 한 자리에서 이어지는 거죠.", "start": 50.98, "end": 59.06, "duration": 8.08, "visual": {"type": "diagram", "title": "탐지에서 대응까지 한 번에", "description": "미인가 기기 발견, 경보, 격리로 이어지는 흐름을 보여준다.", "content": "미인가 기기 발견 → 경보 → 자동 격리"}}, {"index": 7, "text": "이런 탐지 도구를 직접 운영하는 방법도 있어요. Wazuh는 로그를 모아 경보를 만들고, CrowdSec은 침입 시도를 찾아 차단해요.", "start": 59.41, "end": 68.89, "duration": 9.48, "visual": {"type": "table", "title": "Wazuh와 CrowdSec 역할 나누기", "description": "두 도구의 역할을 표로 나눠 보여준다.", "content": "도구 | 역할\nWazuh | 로그 수집, 탐지, 경보\nCrowdSec | 침입 탐지, 차단"}}, {"index": 8, "text": "다만 직접 운영하면 업데이트와 장애 대응까지 내 몫이에요. 테스트할 땐 빌리고, 돈이 되면 소유하라는 말이 그래서 나와요.", "start": 69.24, "end": 77.48, "duration": 8.24, "visual": {"type": "table", "title": "빌리기와 소유하기", "description": "유료 서비스를 빌릴 때와 직접 운영할 때의 부담 차이를 표로 보여준다.", "content": "방식 | 장점 | 부담\n빌리기 | 바로 시작 | 구독 비용\n소유하기 | 비용 절감 | 운영 책임"}}, {"index": 9, "text": "오늘 핵심은 하나예요. 시끄러운 404보다, 조용히 성공한 200을 먼저 보세요. 열린 문은 조용하니까요.", "start": 77.83, "end": 85.51, "duration": 7.68, "visual": {"type": "title_card", "title": "조용히 성공한 200을 먼저 보자", "description": "핵심 문장을 크게 보여주며 마무리한다.", "content": "열린 문은 조용하다"}}], "related": "/security/detection-rule-prove-it-wrong/", "related_title": "관련 글: 탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기"}, {"id": "detection-rule-prove-it-wrong", "title": "탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기", "summary": "탐지 룰을 오탐, 미탐, 우회라는 반례 세 가지로 일부러 깨보며 검증하는 방법", "date": "2026-12-24", "topic": "탐지 룰", "audio": "/assets/audio/detection-rule-prove-it-wrong.mp3.b64", "duration_seconds": 80.13, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 오늘은 보안 관제에서 쓰는 탐지 룰을, 만들었다고 끝내지 않고 틀렸다고 증명해보는 방법을 짧게 이야기할게요.", "start": 0.0, "end": 9.32, "duration": 9.32, "visual": {"type": "title_card", "title": "탐지 룰, 틀렸다고 증명해보기", "description": "제목 카드와 함께 탐지 룰이 무엇인지 한 줄로 보여준다.", "content": "탐지 룰 = 로그에서 이상한 패턴을 찾아 경보를 울리는 규칙"}}, {"index": 1, "text": "탐지 룰은 로그에서 이상한 패턴을 찾아 경보를 울리는 규칙이에요. 예를 들어 로그인 실패가 짧은 시간에 여러 번 반복되면 경보를 울리는 식이죠.", "start": 9.67, "end": 20.47, "duration": 10.8, "visual": {"type": "log_screen", "title": "로그인 실패 로그 예시", "description": "실제 로그 화면처럼 시간, 계정, 실패 기록이 줄줄이 쌓이는 모습을 보여준다.", "content": "09:01:12 login failed user=admin\n09:01:15 login failed user=admin\n09:01:18 login failed user=admin\n→ 경보: 로그인 실패 반복"}}, {"index": 2, "text": "그런데 룰을 만들었다고 바로 믿으면 안 돼요. 먼저 정상적인 행동에도 경보가 울리는지, 오탐부터 확인해야 해요.", "start": 20.82, "end": 29.14, "duration": 8.32, "visual": {"type": "diagram", "title": "오탐이 생기는 흐름", "description": "정상 행동이 룰에 걸려 경보가 울리는 흐름을 화살표 도식으로 보여준다.", "content": "정상 로그인 → 룰 조건 일치 → 경보 (오탐)"}}, {"index": 3, "text": "오탐이 많으면 진짜 경보가 와도 무시하게 돼요. 그래서 정상 로그를 넣어보고, 경보가 울리면 조건을 좁혀야 해요.", "start": 29.49, "end": 36.85, "duration": 7.36, "visual": {"type": "table", "title": "오탐 줄이기 전후", "description": "조건을 좁히기 전과 후의 경보 개수를 표로 비교한다.", "content": "조건 | 하루 경보 수\n실패 3회 이상 | 120건\n실패 10회 이상 + 외부 IP | 4건"}}, {"index": 4, "text": "다음은 반대쪽이에요. 공격이 있었는데 경보가 안 울리는 미탐을 찾아야 해요.", "start": 37.2, "end": 42.6, "duration": 5.4, "visual": {"type": "diagram", "title": "미탐이 생기는 흐름", "description": "공격 로그가 룰을 지나쳐 경보 없이 통과하는 흐름을 보여준다.", "content": "공격 시도 → 룰 조건 불일치 → 경보 없음 (미탐)"}}, {"index": 5, "text": "미탐은 로그가 아예 안 남을 때도 생겨요. 룰이 조용하다고 안전한 게 아니라, 볼 로그 자체가 없을 수도 있어요.", "start": 42.95, "end": 50.31, "duration": 7.36, "visual": {"type": "log_screen", "title": "로그가 비어 있는 구간", "description": "시간 순서 로그에서 중간 구간이 비어 있는 화면을 보여주며 수집 누락을 짚는다.", "content": "09:00 정상 로그\n09:05 (기록 없음)\n09:10 (기록 없음)\n09:15 정상 로그"}}, {"index": 6, "text": "세 번째는 우회예요. 공격자가 모양만 살짝 바꿔서 룰을 피하는 경우죠.", "start": 50.66, "end": 55.98, "duration": 5.32, "visual": {"type": "table", "title": "같은 공격, 다른 모양", "description": "원래 공격 문자열과 대소문자, 인코딩으로 바꾼 변형을 나란히 보여준다.", "content": "원래 | UNION SELECT\n변형 1 | union select\n변형 2 | %55NION %53ELECT"}}, {"index": 7, "text": "대문자만 찾는 룰은 소문자로 바꾸면 그냥 지나가요. 그래서 같은 뜻인데 모양이 다른 입력도 넣어봐야 해요.", "start": 56.33, "end": 63.65, "duration": 7.32, "visual": {"type": "log_screen", "title": "룰을 지나간 변형 입력", "description": "소문자 변형 입력이 경보 없이 통과한 로그 화면을 보여준다.", "content": "GET /search?q=union select ... 200\n경보: 없음"}}, {"index": 8, "text": "정리하면 순서는 세 가지예요. 정상 로그로 오탐을 보고, 공격 로그로 미탐을 보고, 변형 입력으로 우회를 보는 거예요.", "start": 64.0, "end": 72.6, "duration": 8.6, "visual": {"type": "diagram", "title": "검증 순서 세 가지", "description": "오탐, 미탐, 우회 세 단계를 순서 도식으로 한눈에 보여준다.", "content": "1. 정상 로그 → 오탐 확인\n2. 공격 로그 → 미탐 확인\n3. 변형 입력 → 우회 확인"}}, {"index": 9, "text": "이렇게 일부러 깨보면서 고친 룰이, 그냥 만든 룰보다 훨씬 믿을 만해요. 오늘 이야기는 여기까지예요.", "start": 72.95, "end": 79.91, "duration": 6.96, "visual": {"type": "title_card", "title": "깨보면서 고친 룰이 믿을 만하다", "description": "핵심 문장을 크게 보여주며 마무리한다.", "content": "탐지 룰은 만들었다고 끝이 아니다"}}], "related": "/security/detection-rule-prove-it-wrong/", "related_title": "관련 글: 탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기"}];
var list=document.getElementById('ab-list'),filters=document.getElementById('ab-filters');
var audio=new Audio();audio.preload='metadata';
var current=null,activeIndex=-1,blobCache={},loading=false,speed=1;
function fmt(s){s=Math.max(0,Math.floor(s||0));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0');}
function fmtDur(s){s=Math.max(0,Math.round(s||0));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0');}
function esc(s){return String(s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
function metaHTML(t){return '<div class="ab-meta"><span><i class="far fa-calendar" aria-hidden="true"></i>'+esc(t.date.replace(/-/g,'/'))+'</span><span><i class="far fa-folder-open" aria-hidden="true"></i>'+esc(t.topic)+'</span><span><i class="far fa-clock" aria-hidden="true"></i>'+fmtDur(t.duration_seconds)+'</span></div>';}
var topics=['전체'];TRACKS.forEach(function(t){if(topics.indexOf(t.topic)<0)topics.push(t.topic);});
topics.forEach(function(topic){
  var n=topic==='전체'?TRACKS.length:TRACKS.filter(function(t){return t.topic===topic;}).length;
  var b=document.createElement('button');b.type='button';b.className='ab-chip';b.textContent=topic+' '+n;
  b.setAttribute('aria-pressed',topic==='전체'?'true':'false');
  b.onclick=function(){filters.querySelectorAll('.ab-chip').forEach(function(x){x.setAttribute('aria-pressed','false');});b.setAttribute('aria-pressed','true');renderList(topic);};
  filters.appendChild(b);
});
function renderList(topic){
  list.innerHTML='';
  TRACKS.filter(function(t){return topic==='전체'||t.topic===topic;}).forEach(function(t){
    var card=document.createElement('a');card.className='ab-card';card.href='#'+t.id;
    card.setAttribute('aria-label','오디오북 '+t.title+' 듣기');
    card.innerHTML='<span class="ab-card-main"><h3>'+esc(t.title)+'</h3><p>'+esc(t.summary)+'</p>'+metaHTML(t)+'</span><span class="ab-listen" aria-hidden="true">듣기</span>';
    list.appendChild(card);
  });
  if(!list.children.length)list.textContent='이 주제의 오디오북이 아직 없다.';
}
function svgS(inner,label){return '<svg class="ab-svg" viewBox="0 0 640 260" role="img" aria-label="'+esc(label||'')+'">'+inner+'</svg>';}
function tx(x,y,s,cls,anchor){return '<text x="'+x+'" y="'+y+'" class="'+(cls||'')+'" text-anchor="'+(anchor||'middle')+'">'+esc(s)+'</text>';}
function bx(x,y,w,h,title,sub,cls,d){return '<g class="pop" style="--d:'+(d||0)+'s"><rect class="'+(cls||'dev')+'" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>'+tx(x+w/2,y+(sub?h/2-4:h/2+5),title,sub?'':'')+(sub?tx(x+w/2,y+h/2+20,sub,'mut small'):'')+'</g>';}
function chip(x,y,w,label,cls,style,anim){return '<g class="'+(anim||'pop')+'" style="'+(style||'')+'"><rect class="'+(cls||'dev2')+'" x="'+x+'" y="'+y+'" width="'+w+'" height="34" rx="6"/>'+tx(x+w/2,y+22,label,'mono')+'</g>';}
function laptop(x,y,label,d){return '<g class="pop" style="--d:'+(d||0)+'s"><rect class="dev" x="'+x+'" y="'+y+'" width="118" height="76" rx="6"/><rect class="dev2" x="'+(x+10)+'" y="'+(y+10)+'" width="98" height="48" rx="3"/><rect class="dev2" x="'+(x-8)+'" y="'+(y+80)+'" width="134" height="10" rx="3"/>'+tx(x+59,y+116,label,'mut small')+'</g>';}
function server(x,y,label,d){var leds='';for(var i=0;i<3;i++){leds+='<rect class="dev2" x="'+(x+14)+'" y="'+(y+14+i*26)+'" width="92" height="18" rx="3"/><rect x="'+(x+22)+'" y="'+(y+19+i*26)+'" width="8" height="8" fill="#57ab5a"/>';}return '<g class="pop" style="--d:'+(d||0)+'s"><rect class="dev" x="'+x+'" y="'+y+'" width="120" height="96" rx="6"/>'+leds+tx(x+60,y+122,label,'mut small')+'</g>';}
function bell(x,y,d){return '<g class="shake" style="--d:'+(d||0)+'s"><path d="M'+x+' '+(y+34)+' q0-30 16-30 q16 0 16 30 l5 10 h-42 z" fill="none" stroke="#d9a441" stroke-width="3"/><rect x="'+(x+11)+'" y="'+(y+50)+'" width="10" height="10" fill="#d9a441"/></g>';}
function shield(x,y,label,d){return '<g class="pop" style="--d:'+(d||0)+'s"><path d="M'+(x+45)+' '+y+' l40 14 v34 q0 34-40 48 q-40-14-40-48 v-34 z" fill="#161a20" stroke="#6ea8fe" stroke-width="2"/>'+tx(x+45,y+58,'✓','acc big')+tx(x+45,y+122,label,'mut small')+'</g>';}
function logWin(x,y,w,lines,label){var s='<g class="pop"><rect class="dev" x="'+x+'" y="'+y+'" width="'+w+'" height="'+(52+lines.length*30)+'" rx="6"/><rect x="'+(x+16)+'" y="'+(y+14)+'" width="22" height="10" rx="5" fill="#e06c60"/><rect x="'+(x+46)+'" y="'+(y+14)+'" width="22" height="10" rx="5" fill="#d9a441"/><rect x="'+(x+76)+'" y="'+(y+14)+'" width="22" height="10" rx="5" fill="#57ab5a"/>'+tx(x+w-16,y+24,label||'웹 서버 로그','mut small','end')+'<line class="link" x1="'+x+'" y1="'+(y+38)+'" x2="'+(x+w)+'" y2="'+(y+38)+'"/></g>';lines.forEach(function(l,i){s+='<g class="'+(l.dim?'dimto':'fade')+'" style="--d:'+(0.4+i*0.55)+'s">'+tx(x+18,y+68+i*30,l.t,'mono '+(l.cls||''),'start')+(l.hot?'<rect class="draw" style="--d:'+(0.9+i*0.55)+'s" x="'+(x+18)+'" y="'+(y+76+i*30)+'" width="'+(w-60)+'" height="3" fill="#6ea8fe"/>':'')+'</g>';});return s;}
function switchDev(x,y,d){var p='';for(var i=0;i<6;i++){p+='<rect class="'+(i===2?'accb':'dev2')+'" x="'+(x+18+i*34)+'" y="'+(y+42)+'" width="26" height="24" rx="3"/>';}return '<g class="pop" style="--d:'+(d||0)+'s"><rect class="dev" x="'+x+'" y="'+y+'" width="232" height="92" rx="6"/>'+tx(x+18,y+26,'스위치','mut small','start')+p+'<rect class="led" style="--d:1.5s" x="'+(x+95)+'" y="'+(y+30)+'" width="9" height="9"/></g>';}
function deviceScene(t,s){
  var k=t.id+':'+s.index,head='<h3>'+esc((s.visual||{}).title||'')+'</h3>';
  var scenes={
  'open-door-is-quiet:0':function(){return svgS(bx(180,18,280,54,'열린 문은 조용하다','404 반복보다 200 먼저','accb',0)+laptop(40,128,'사용자 기기',0.5)+switchDev(204,122,0.8)+server(486,118,'웹 서버',1.1)+'<line class="linkA fade" style="--d:1.3s" x1="166" y1="166" x2="204" y2="166"/><line class="linkA fade" style="--d:1.5s" x1="436" y1="166" x2="486" y2="166"/>',s.visual.title);},
  'open-door-is-quiet:1':function(){return svgS(laptop(26,78,'공격자 노트북',0)+chip(150,104,104,'/admin','redb','--d:.5s;--dur:1.3s;--tx:150px','slide')+logWin(330,34,292,[{t:'GET /admin/ 404',dim:1},{t:'GET /phpmyadmin/ 404',dim:1},{t:'GET /wp-admin/ 404',dim:1},{t:'GET /manager.html 404',dim:1}]),s.visual.title);},
  'open-door-is-quiet:2':function(){return svgS(logWin(120,30,400,[{t:'GET /admin/ 404',dim:1},{t:'GET /setup.php 200',cls:'acc',hot:1},{t:'GET /wp-admin/ 404',dim:1},{t:'GET /setup.php 200',cls:'acc',hot:1}])+chip(238,222,164,'성공한 접근','accb','--d:2.6s'),s.visual.title);},
  'open-door-is-quiet:3':function(){return svgS('<g class="slide" style="--d:.2s;--dur:.9s;--fx:-60px">'+'<rect class="redb" x="56" y="52" width="240" height="140" rx="6"/>'+tx(176,96,'404 반복만','red')+tx(176,132,'✕ 성공 접근 놓침','mut')+tx(176,164,'GET /setup.php 200','mono mut')+'</g><g class="slide" style="--d:1.1s;--dur:.9s;--fx:60px"><rect class="accb" x="344" y="52" width="240" height="140" rx="6"/>'+tx(464,96,'경로 + 상태 코드','acc')+tx(464,132,'✓ 200 발견','grn')+tx(464,164,'GET /setup.php 200','mono acc')+'</g>',s.visual.title);},
  'open-door-is-quiet:4':function(){return svgS(laptop(30,84,'아무 기기',0)+'<g class="plug" style="--d:.7s"><path class="wire" d="M150 130 q70-26 132 6"/><rect class="dev2" x="278" y="126" width="30" height="20" rx="3"/></g>'+switchDev(308,92,0.3)+'<rect class="scan" style="--d:2s;--tx:190px" x="326" y="100" width="4" height="76" fill="#6ea8fe"/><g class="swapout" style="--d:2.9s">'+tx(424,220,'기기 확인 중…','org')+'</g><g class="fade" style="--d:3.3s">'+tx(424,220,'✓ 직원 기기','grn')+'</g>',s.visual.title);},
  'open-door-is-quiet:5':function(){var zones=[['직원','업무 네트워크','grnb'],['협력사','제한 네트워크','accb'],['방문객','인터넷만','dev'],['기준 미달','격리','orgb']];var s2=bx(220,14,200,48,'NAC','기기 확인 후 나누기','accb',0);zones.forEach(function(z,i){var x=24+i*152;s2+='<g class="pop" style="--d:'+(0.5+i*0.25)+'s"><rect class="'+z[2]+'" x="'+x+'" y="150" width="140" height="78" rx="6"/>'+tx(x+70,182,z[0])+tx(x+70,208,z[1],'mut small')+'</g>'+chip(x+30,84,80,'기기','dev2','--d:'+(0.9+i*0.35)+'s;--dur:.8s;--ty:52px','slide');});return svgS(s2,s.visual.title);},
  'open-door-is-quiet:6':function(){return svgS(laptop(36,84,'미인가 기기',0)+bell(212,74,0.6)+chip(196,150,130,'경보','orgb','--d:.6s','shake')+chip(330,104,130,'미인가 기기','redb','--d:1.4s;--dur:1.1s;--tx:110px','slide')+bx(486,74,128,110,'격리 구역','','orgb',0.8)+'<rect class="gate" style="--d:2.7s" x="478" y="74" width="8" height="110" fill="#d9a441"/>'+tx(320,232,'탐지 → 격리, 한 자리에서','acc'),s.visual.title);},
  'open-door-is-quiet:7':function(){return svgS(server(52,64,'Wazuh',0.9)+chip(196,84,96,'로그','dev2','--d:.3s;--dur:1.1s;--tx:-96px','slide')+tx(112,204,'로그 수집·경보','mut small')+shield(430,58,'',0.9)+chip(300,150,120,'침입 시도','redb','--d:1.5s;--dur:1.2s;--tx:96px','bounce')+tx(475,204,'CrowdSec · 찾아서 차단','mut small'),s.visual.title);},
  'open-door-is-quiet:8':function(){return svgS('<g class="slide" style="--d:.2s;--dur:.9s;--fx:-70px"><rect class="dev" x="56" y="48" width="240" height="150" rx="6"/>'+tx(176,92,'빌리기','acc')+tx(176,128,'바로 시작','mut')+tx(176,160,'구독 비용','mut')+'</g><g class="slide" style="--d:1s;--dur:.9s;--fx:70px"><rect class="dev" x="344" y="48" width="240" height="150" rx="6"/>'+tx(464,92,'소유하기','acc')+tx(464,128,'비용 절감','mut')+tx(464,160,'운영 책임도 내 몫','mut')+'</g>'+tx(320,232,'테스트할 땐 빌리고, 돈이 되면 소유',''),s.visual.title);},
  'open-door-is-quiet:9':function(){return svgS(logWin(110,26,420,[{t:'GET /admin/ 404',dim:1},{t:'GET /setup.php 200',cls:'acc',hot:1},{t:'GET /wp-admin/ 404',dim:1}])+chip(206,222,228,'200 먼저 보기','accb','--d:2.2s'),s.visual.title);},
  'detection-rule-prove-it-wrong:0':function(){return svgS(bx(150,20,340,56,'탐지 룰, 틀렸다고 증명해보기','로그에서 이상한 패턴을 찾아 경보','accb',0)+bx(120,118,400,104,'관제 화면','','dev',0.6)+chip(196,152,150,'탐지 룰','accb','--d:1s')+bell(392,140,1.5),s.visual.title);},
  'detection-rule-prove-it-wrong:1':function(){return svgS(logWin(110,26,380,[{t:'09:01:12 login failed admin'},{t:'09:01:15 login failed admin'},{t:'09:01:18 login failed admin'},{t:'→ 경보: 로그인 실패 반복',cls:'org'}],'인증 로그')+bell(524,84,2.4),s.visual.title);},
  'detection-rule-prove-it-wrong:2':function(){return svgS(chip(36,104,150,'정상 로그인','grnb','--d:.3s;--dur:1.4s;--tx:190px','slide')+bx(386,84,150,76,'탐지 룰','','accb',0.5)+bell(560,88,2)+chip(430,196,110,'오탐','orgb','--d:2.4s'),s.visual.title);},
  'detection-rule-prove-it-wrong:3':function(){return svgS('<g class="dimto" style="--d:1.6s">'+bx(60,70,190,96,'실패 3회 이상','하루 경보 120건','redb',0.2)+'</g><path class="fade" style="--d:.9s" d="M286 70 h68 l-24 44 v34 h-20 v-34 z" fill="#161a20" stroke="#6ea8fe" stroke-width="2"/>'+tx(320,196,'조건 좁히기','mut small')+bx(390,70,200,96,'실패 10회 + 외부 IP','하루 경보 4건','grnb',1.6),s.visual.title);},
  'detection-rule-prove-it-wrong:4':function(){return svgS(chip(30,104,110,'공격 시도','redb','--d:.3s;--dur:1.8s;--tx:330px','slide')+bx(252,84,140,76,'탐지 룰','조건 불일치','dev',0.5)+server(486,74,'서버',0.8)+chip(252,196,140,'경보 없음 · 미탐','orgb','--d:2.3s'),s.visual.title);},
  'detection-rule-prove-it-wrong:5':function(){return svgS(laptop(30,80,'서버',0)+'<path class="wire fade" style="--d:.6s" d="M152 122 h90"/><g class="pop" style="--d:1s"><line x1="196" y1="104" x2="228" y2="140" stroke="#e06c60" stroke-width="5"/><line x1="228" y1="104" x2="196" y2="140" stroke="#e06c60" stroke-width="5"/></g>'+logWin(286,30,320,[{t:'09:00 정상 로그'},{t:'09:05 (기록 없음)',cls:'org'},{t:'09:10 (기록 없음)',cls:'org'},{t:'09:15 정상 로그'}],'수집 로그'),s.visual.title);},
  'detection-rule-prove-it-wrong:6':function(){var rows=[['원래','UNION SELECT'],['변형 1','union select'],['변형 2','%55NION %53ELECT']];var s2='';rows.forEach(function(r,i){s2+=chip(90,44+i*64,150,r[0],'dev','--d:'+(0.3+i*0.4)+'s;--fx:-60px','slide')+chip(280,44+i*64,270,r[1],i?'orgb':'dev2','--d:'+(0.5+i*0.4)+'s;--fx:60px','slide');});return svgS(s2,s.visual.title);},
  'detection-rule-prove-it-wrong:7':function(){return svgS(chip(26,104,170,'union select','orgb','--d:.3s;--dur:1.8s;--tx:330px','slide')+bx(248,84,160,76,'탐지 룰','대문자만 찾음','dev',0.5)+server(492,74,'서버',0.8)+chip(216,196,220,'200 · 경보 없음','orgb','--d:2.3s'),s.visual.title);},
  'detection-rule-prove-it-wrong:8':function(){var cards=[['1','정상 로그','오탐 확인'],['2','공격 로그','미탐 확인'],['3','변형 입력','우회 확인']];var s2='';cards.forEach(function(c,i){var x=36+i*202;s2+='<g class="pop" style="--d:'+(0.4+i*0.55)+'s"><rect class="accb" x="'+x+'" y="66" width="182" height="120" rx="6"/>'+tx(x+91,112,c[0],'acc big')+tx(x+91,146,c[1])+tx(x+91,172,c[2],'mut small')+'</g>'+(i<2?tx(x+192,132,'→','acc big'):'');});return svgS(s2,s.visual.title);},
  'detection-rule-prove-it-wrong:9':function(){return svgS(shield(120,52,'',0.3)+bx(290,74,280,76,'깨보면서 고친 룰','그냥 만든 룰보다 믿을 만하다','accb',1)+chip(330,186,200,'검증 완료','grnb','--d:1.7s'),s.visual.title);}
  };
  return head+(scenes[k]?scenes[k]():svgS(bx(150,80,340,90,(s.visual||{}).title||t.title,(s.visual||{}).content||'','accb',0),s.visual.title));
}
function visualHTML(t,s){return deviceScene(t,s);}
function restartScene(){if(!current||activeIndex<0)return;var v=document.getElementById('ab-visual');v.style.setProperty('--speed',speed);v.innerHTML=visualHTML(current,current.sentences[activeIndex]);}
function renderSentences(){
  var box=document.getElementById('ab-sentences');box.innerHTML='';
  current.sentences.forEach(function(s,i){
    var b=document.createElement('button');b.type='button';b.className='ab-sentence';b.dataset.index=i;
    b.innerHTML='<span>'+esc(s.text)+'</span>';
    b.onclick=function(){seekSentence(i,true);};
    box.appendChild(b);
  });
}
function highlightKeys(text){
  return esc(text).replace(/(404|200|NAC|Wazuh|CrowdSec|오탐|미탐|우회|관리자|격리|경보)/g,'<span class="ab-key">$1</span>');
}
function setActive(i,scroll){
  if(i===activeIndex&&scroll===false)return;
  activeIndex=i;
  document.getElementById('ab-current').innerHTML=highlightKeys(current.sentences[i].text);
  document.querySelectorAll('.ab-sentence').forEach(function(el,j){el.classList.toggle('active',j===i);});
  var el=document.querySelector('.ab-sentence[data-index="'+i+'"]');
  if(el&&scroll!==false)el.scrollIntoView({block:'center',behavior:'smooth'});
  var vis=document.getElementById('ab-visual');vis.style.setProperty('--speed',speed);vis.innerHTML=visualHTML(current,current.sentences[i]);
  document.getElementById('ab-count').innerHTML='지금 <strong>'+(i+1)+' / '+current.sentences.length+' 문장</strong>'+(current.sentences[i].visual&&current.sentences[i].visual.title?' · '+esc(current.sentences[i].visual.title):'');
}
function loadAudio(t){
  if(blobCache[t.id])return Promise.resolve(blobCache[t.id]);
  return fetch(t.audio).then(function(r){if(!r.ok)throw new Error('audio load failed');return r.text();}).then(function(b64){
    var bin=atob(b64.replace(/\s/g,'')),bytes=new Uint8Array(bin.length);
    for(var i=0;i<bin.length;i++)bytes[i]=bin.charCodeAt(i);
    var url=URL.createObjectURL(new Blob([bytes],{type:'audio/mpeg'}));
    blobCache[t.id]=url;return url;
  });
}
function selectTrack(t,autoplay){
  current=t;activeIndex=-1;audio.pause();
  document.getElementById('ab-now-title').textContent=t.title;
  document.getElementById('ab-now-summary').textContent=t.summary;
  var rel=document.getElementById('ab-related');rel.href=t.related;rel.textContent=t.related_title;
  renderSentences();setActive(0,false);updateUI();
  loading=true;document.getElementById('ab-play').textContent='불러오는 중';
  loadAudio(t).then(function(url){
    if(current!==t)return;
    audio.src=url;audio.playbackRate=speed;loading=false;updateUI();
    if(autoplay)audio.play();
  }).catch(function(){loading=false;document.getElementById('ab-play').textContent='다시 시도';});
}
function seekSentence(i,play){
  i=Math.max(0,Math.min(current.sentences.length-1,i));
  setActive(i);
  if(audio.src){audio.currentTime=current.sentences[i].start+0.01;if(play)audio.play();}
  else if(play){selectTrack(current,false);loadAudio(current).then(function(){audio.currentTime=current.sentences[i].start+0.01;audio.play();});}
}
function updateUI(){
  var play=document.getElementById('ab-play');
  if(!loading)play.textContent=audio.paused?'▶ 재생':'❚❚ 일시정지';
  document.getElementById('ab-player').classList.toggle('ab-paused',audio.paused);
  var dur=audio.duration||(current?current.duration_seconds:0);
  document.getElementById('ab-time-cur').textContent=fmt(audio.currentTime);
  document.getElementById('ab-time-dur').textContent=fmtDur(current?current.duration_seconds:0);
  var sent=current&&activeIndex>=0?current.sentences[activeIndex]:null;
  var pct=sent?Math.max(0,Math.min(100,(audio.currentTime-sent.start)/Math.max(.1,sent.end-sent.start)*100)):0;
  document.getElementById('ab-underline-fill').style.width=pct+'%';
  document.getElementById('ab-progress').value=dur?Math.round(audio.currentTime/dur*1000):0;
}
document.getElementById('ab-play').onclick=function(){
  if(!audio.src){selectTrack(current,true);return;}
  if(audio.paused)audio.play();else audio.pause();
};
document.getElementById('ab-prev').onclick=function(){seekSentence(activeIndex-1,!audio.paused);};
document.getElementById('ab-next').onclick=function(){seekSentence(activeIndex+1,!audio.paused);};
document.getElementById('ab-speeds').addEventListener('click',function(e){var b=e.target.closest('button[data-speed]');if(!b)return;speed=parseFloat(b.dataset.speed);audio.playbackRate=speed;document.querySelectorAll('#ab-speeds button').forEach(function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});restartScene();});
document.getElementById('ab-progress').onchange=function(){restartScene();};
document.getElementById('ab-progress').oninput=function(e){
  var dur=audio.duration||current.duration_seconds;
  if(audio.src)audio.currentTime=dur*e.target.value/1000;
};
audio.addEventListener('timeupdate',function(){
  var t=audio.currentTime,idx=0;
  current.sentences.forEach(function(s,i){if(t>=s.start)idx=i;});
  if(idx!==activeIndex)setActive(idx);
  updateUI();
});
audio.addEventListener('play',updateUI);
audio.addEventListener('pause',updateUI);
audio.addEventListener('ended',function(){audio.pause();updateUI();});
function trackFromHash(){
  var id=decodeURIComponent((location.hash||'').replace(/^#/,''));
  return TRACKS.filter(function(t){return t.id===id;})[0]||null;
}
function showList(){
  audio.pause();updateUI();
  var pt=document.querySelector('.dynamic-title');if(pt)pt.style.display='';
  document.getElementById('ab-player').hidden=true;
  document.getElementById('ab-list-view').hidden=false;
}
function showDetail(t){
  var pt=document.querySelector('.dynamic-title');if(pt)pt.style.display='none';
  document.getElementById('ab-list-view').hidden=true;
  document.getElementById('ab-player').hidden=false;
  if(!current||current.id!==t.id||!audio.src)selectTrack(t,false);
  else updateUI();
  window.scrollTo(0,0);
}
function route(){
  var t=trackFromHash();
  if(t)showDetail(t);else showList();
}
document.getElementById('ab-back').onclick=function(e){
  e.preventDefault();
  history.pushState(null,'',location.pathname);
  showList();
};
renderList('전체');
route();
window.addEventListener('hashchange',route);
})();
</script>
