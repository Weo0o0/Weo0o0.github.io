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
.ab-player h2{margin:0;font-size:1.9em;font-weight:600;line-height:1.4}
.ab-player .ab-summary{margin:12px 0 0;color:var(--text-muted-color,#8b93a1);line-height:1.65}
.ab-stage{margin-top:22px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:22px}
.ab-current-wrap{background:var(--wn-card-hover,#1c2129);border-radius:6px;padding:30px 28px 24px}
.ab-current{font-size:clamp(1.55em,3.4vw,2.15em);font-weight:600;line-height:1.55;word-break:keep-all;overflow-wrap:break-word}
.ab-current .ab-key{color:#6ea8fe}
.ab-underline{height:3px;background:rgb(var(--wn-line-rgb,255 255 255)/14%);border-radius:2px;margin-top:26px;overflow:hidden}
.ab-underline span{display:block;height:100%;width:0;background:#6ea8fe;transition:width .2s linear}
.ab-playerbar{margin-top:16px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:20px 22px}
.ab-time-row{display:flex;align-items:center;gap:16px;color:var(--text-muted-color,#8b93a1);font-variant-numeric:tabular-nums}
.ab-progress{flex:1;accent-color:#6ea8fe;min-width:0}
.ab-controls-row{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;margin-top:18px}
.ab-controls{display:flex;gap:10px;align-items:center}
.ab-controls button,.ab-speeds button{border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:transparent;color:inherit;padding:12px 18px;cursor:pointer;font-size:1em}
.ab-controls button:focus-visible,.ab-speeds button:focus-visible,.ab-progress:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-controls .ab-play{background:#6ea8fe;border-color:#6ea8fe;color:#0f1115;font-weight:600;min-width:150px;padding:14px 22px}
.ab-speeds{display:flex;gap:8px;flex-wrap:wrap}
.ab-speeds button[aria-pressed="true"]{border-color:#6ea8fe;color:#6ea8fe}
.ab-count{margin-top:16px;color:var(--text-muted-color,#8b93a1);font-size:.95em}
.ab-count strong{color:#6ea8fe;font-weight:600}
.ab-all{margin-top:16px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:14px 18px}
.ab-all summary{cursor:pointer;color:var(--text-muted-color,#8b93a1)}
.ab-sentences{max-height:260px;overflow-y:auto;padding:10px 4px 2px;scroll-behavior:smooth}
.ab-sentence{display:block;width:100%;text-align:left;background:transparent;border:0;color:inherit;cursor:pointer;padding:8px 6px;font-size:1em;line-height:1.7;opacity:.62}
.ab-sentence span{position:relative}
.ab-sentence.active{opacity:1;font-weight:600;color:#6ea8fe}
.ab-sentence.active span{box-shadow:inset 0 -3px 0 #6ea8fe}
.ab-visual{margin-top:22px;padding:4px 6px 6px;min-height:190px;overflow:hidden}
.ab-window{border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;overflow:hidden;background:var(--wn-bg,#0f1115)}
.ab-window-head{display:flex;align-items:center;gap:8px;padding:12px 16px;border-bottom:1px solid var(--wn-line,var(--main-border-color,#2a303a))}
.ab-dot{width:26px;height:12px;border-radius:6px;display:inline-block}
.ab-dot.r{background:#e06c60}.ab-dot.y{background:#d9a441}.ab-dot.g{background:#57ab5a}
.ab-window-label{margin-left:auto;color:var(--text-muted-color,#8b93a1)}
.ab-window-body{padding:16px}
.ab-chip-path{display:inline-block;border:1px solid #e06c60;color:#e06c60;border-radius:6px;padding:8px 18px;margin:0 0 14px;font-family:ui-monospace,Menlo,monospace}
.ab-visual h3{margin:0 0 12px;font-size:1em;font-weight:600}
.ab-log{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:.92em;line-height:1.8;white-space:pre-wrap}
.ab-line{opacity:0;animation:abIn .45s ease forwards}
.ab-line.dim{color:var(--text-muted-color,#8b93a1)}
.ab-line.hot{color:#6ea8fe;font-weight:600;text-decoration:underline;text-underline-offset:4px}
.ab-table{width:100%;border-collapse:collapse}
.ab-table td,.ab-table th{border:1px solid var(--main-border-color,#2a303a);padding:8px;text-align:left;opacity:0;animation:abIn .45s ease forwards}
.ab-flow{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.ab-box{border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:10px 12px;opacity:0;animation:abIn .45s ease forwards}
.ab-box.hot{border-color:#6ea8fe;color:#6ea8fe}
.ab-arrow{opacity:0;animation:abIn .45s ease forwards;color:#6ea8fe}
.ab-titlecard{font-size:1.35em;font-weight:600;line-height:1.5;opacity:0;animation:abIn .6s ease forwards}
.ab-titlecard small{display:block;font-size:.62em;font-weight:400;color:var(--text-muted-color,#8b93a1);margin-top:8px;text-decoration:underline;text-underline-offset:5px;text-decoration-color:#6ea8fe}
.ab-device{display:flex;align-items:center;gap:18px;flex-wrap:wrap}
.ab-laptop{border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:14px;min-width:110px;text-align:center;animation:abIn .5s ease}
.ab-cable{height:3px;background:#6ea8fe;flex:1 1 70px;transform-origin:left;animation:abCable 1.4s ease forwards}
.ab-switch{border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:14px;min-width:230px}
.ab-ports{display:flex;gap:8px;margin:10px 0}
.ab-port{width:26px;height:22px;border:1px solid var(--main-border-color,#2a303a);border-radius:3px;position:relative}
.ab-port.on{border-color:#6ea8fe}
.ab-port.on:after{content:"";position:absolute;left:50%;top:-7px;width:7px;height:7px;margin-left:-3px;border-radius:50%;background:#2ea043;opacity:0;animation:abIn .3s ease 1.25s forwards}
.ab-status{color:#6ea8fe;font-weight:600;opacity:0;animation:abIn .4s ease 1.55s forwards}
.ab-zones{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px}
.ab-zone{border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:12px;opacity:0;animation:abIn .45s ease forwards}
.ab-zone.hot{border-color:#d29922}
.ab-related{margin-top:28px;padding-top:16px;border-top:1px solid var(--main-border-color,#2a303a)}
.ab-paused .ab-visual *{animation-play-state:paused!important}
@keyframes abIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@keyframes abCable{from{transform:scaleX(0)}to{transform:scaleX(1)}}
.ab-card-main{flex:1;min-width:0}.ab-listen{flex:0 0 140px;box-sizing:border-box;padding:14px 12px;border-radius:6px;background:#6ea8fe;color:#0f1115;font-weight:600;text-align:center;line-height:1.4}
@media(max-width:640px){.ab-card{padding:20px;flex-direction:column;align-items:stretch}.ab-listen{flex-basis:auto;width:100%}.ab-switch{min-width:0;width:100%}.ab-stage{padding:14px}.ab-current-wrap{padding:22px 18px}.ab-controls .ab-play{min-width:120px}.ab-speeds button{padding:10px 12px}}
@media(prefers-reduced-motion:reduce){.ab-visual *,.ab-sentence{animation:none!important;transition:none!important;opacity:1!important}.ab-sentences{scroll-behavior:auto}}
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
function visualHTML(t,s){
  var v=s.visual||{},lines=String(v.content||'').split('\n');
  var head='<h3>'+esc(v.title||'')+'</h3>';
  if(t.id==='open-door-is-quiet'&&s.index===4){
    return head+'<div class="ab-device"><div class="ab-laptop">기기<br><small>랜 케이블</small></div><div class="ab-cable"></div><div class="ab-switch"><strong>스위치</strong><div class="ab-ports">'+[0,1,2,3,4,5].map(function(i){return '<span class="ab-port'+(i===2?' on':'')+'"></span>';}).join('')+'</div><div class="ab-status">기기 확인 중… 직원 기기</div></div></div>';
  }
  if(t.id==='open-door-is-quiet'&&s.index===5){
    return head+'<div class="ab-zones">'+lines.map(function(l,i){var p=l.split('→');return '<div class="ab-zone'+(i===3?' hot':'')+'" style="animation-delay:'+(i*.35)+'s"><strong>'+esc((p[0]||'').trim())+'</strong><br>'+esc((p[1]||'').trim())+'</div>';}).join('')+'</div>';
  }
  if(v.type==='log_screen'){
    var chip=(lines[0]||'').match(/\/[A-Za-z0-9_\-\.]+\/?/);
    return head+(chip?'<span class="ab-chip-path">'+esc(chip[0])+'</span>':'')+'<div class="ab-window"><div class="ab-window-head"><span class="ab-dot r"></span><span class="ab-dot y"></span><span class="ab-dot g"></span><span class="ab-window-label">웹 서버 로그</span></div><div class="ab-window-body"><div class="ab-log">'+lines.map(function(l,i){
      var cls=/200|경보: 로그인|성공/.test(l)?'hot':(/404|기록 없음|경보: 없음/.test(l)?'dim':'');
      return '<div class="ab-line '+cls+'" style="animation-delay:'+(i*.45)+'s">'+esc(l)+'</div>';
    }).join('')+'</div></div></div>';
  }
  if(v.type==='table'){
    return head+'<table class="ab-table">'+lines.map(function(l,i){
      var cells=l.split('|').map(function(c){return '<td style="animation-delay:'+(i*.35)+'s">'+esc(c.trim())+'</td>';}).join('');
      return '<tr>'+cells+'</tr>';
    }).join('')+'</table>';
  }
  if(v.type==='diagram'){
    var parts=lines.join(' → ').split('→').map(function(x){return x.trim();}).filter(Boolean);
    return head+'<div class="ab-flow">'+parts.map(function(p,i){
      var hot=/경보|격리|오탐|미탐|우회/.test(p)?' hot':'';
      return (i?'<span class="ab-arrow" style="animation-delay:'+(i*.4)+'s">→</span>':'')+'<span class="ab-box'+hot+'" style="animation-delay:'+(i*.4)+'s">'+esc(p)+'</span>';
    }).join('')+'</div>';
  }
  return head+'<div class="ab-titlecard">'+esc(v.title||t.title)+'<small>'+esc(v.content||'')+'</small></div>';
}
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
  document.getElementById('ab-visual').innerHTML=visualHTML(current,current.sentences[i]);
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
document.getElementById('ab-speeds').addEventListener('click',function(e){var b=e.target.closest('button[data-speed]');if(!b)return;speed=parseFloat(b.dataset.speed);audio.playbackRate=speed;document.querySelectorAll('#ab-speeds button').forEach(function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});});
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
