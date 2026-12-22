---
title: 미니게임
icon: fas fa-gamepad
order: 6
---

보안 관제를 소재로 한 미니게임 모음이다. 카드를 눌러 들어가면 전체 화면으로 게임이 열린다. 게임마다 조작 방식이 다르다.

<style>
.game-grid{display:flex;flex-direction:column;gap:12px;margin:18px 0}
.game-card{border:1px solid var(--main-border-color,#d9d9d9);border-radius:16px;padding:18px 20px;cursor:pointer;transition:transform .15s ease,box-shadow .15s ease;display:flex;flex-direction:row;align-items:center;gap:16px;width:100%;box-sizing:border-box}
.game-card:hover{transform:translateX(4px);box-shadow:0 10px 24px rgba(0,0,0,.18)}
.game-card h3{margin:0;font-size:1.25em;flex:0 0 190px}
.game-card p{margin:0;opacity:.85;line-height:1.55;flex:1;min-width:0}
.game-card .tag{display:inline-block;padding:3px 10px;border-radius:999px;font-size:.8em;font-weight:700;background:#123524;color:#7dffb0;width:fit-content;flex:0 0 auto;text-align:center}
.game-card .tag.orange{background:#3a2412;color:#ffb37d}
.game-card .tag.gray{background:#2a2a2a;color:#bbb}
.game-card button{padding:12px 20px;border-radius:10px;border:0;background:#1e7a46;color:#fff;font-weight:700;cursor:pointer;font-size:1em;flex:0 0 140px}
.game-card.soon{cursor:default;opacity:.75}
.game-card.soon button{background:#555;cursor:default}
#game-overlay{--urgency:0;--pulse-dur:2.2s;position:fixed;inset:0;z-index:9999;background:rgba(3,6,4,.97);color:#eafff0;display:none;opacity:0;transition:opacity .35s ease,background .4s ease;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;overflow-y:auto}
#game-overlay::before{content:'';position:fixed;inset:0;pointer-events:none;z-index:0;opacity:var(--urgency);box-shadow:inset 0 0 120px 40px rgba(220,40,30,.75),inset 0 0 36px 8px rgba(255,60,40,.8);animation:urgencyPulse var(--pulse-dur) ease-in-out infinite}
@keyframes urgencyPulse{0%,100%{opacity:calc(var(--urgency)*.45)}50%{opacity:var(--urgency)}}
#game-overlay.open{display:block;opacity:1}
#game-overlay .wrap{position:relative;z-index:1;max-width:980px;margin:0 auto;padding:24px 18px 40px;min-height:100%;box-sizing:border-box;display:flex;flex-direction:column}
#game-overlay .top{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
#game-overlay .top b{font-size:1.1em;letter-spacing:.05em}
#game-close{background:transparent;border:1px solid #2a5a3c;color:#eafff0;border-radius:999px;width:42px;height:42px;font-size:1.2em;cursor:pointer}
.fade-in{animation:gameFadeIn .45s ease both}
@keyframes gameFadeIn{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
#game-intro{text-align:center;margin:auto 0;padding:40px 0}
#game-intro h2{font-size:2.2em;margin:0 0 12px}
#game-intro p{opacity:.85;line-height:1.7;max-width:560px;margin:0 auto 26px}
#game-start{padding:16px 54px;border-radius:12px;border:0;background:#1e7a46;color:#fff;font-size:1.2em;font-weight:800;cursor:pointer}
#game-count{display:none;text-align:center;margin:auto 0}
#game-count .num{font-size:9em;font-weight:900;line-height:1;animation:countPop .9s ease both}
@keyframes countPop{0%{opacity:0;transform:scale(1.6)}35%{opacity:1;transform:scale(1)}100%{opacity:0;transform:scale(.92)}}
.hud{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px}
.stat{border:1px solid #1f3d2a;border-radius:10px;padding:10px;background:#0e1d14;text-align:center}
.stat b{display:block;font-size:1.4em}
.stat span{opacity:.7;font-size:.8em}
.bar{height:9px;border-radius:999px;background:#12291a;margin:12px 0;overflow:hidden}
.bar i{display:block;height:100%;background:#2ecc71;width:100%}
.restart{margin-top:12px;padding:11px 18px;border-radius:10px;border:1px solid #2a5a3c;background:transparent;color:#eafff0;cursor:pointer;font-weight:700}
.msg{margin-top:12px;min-height:1.5em;line-height:1.6}
/* SOC */
#soc-main{display:grid;grid-template-columns:1.6fr 1fr;gap:12px}
#soc-alert{border:1px solid #2a5a3c;border-radius:14px;padding:20px;background:#0e1d14;min-height:190px;white-space:pre-line;line-height:1.7;font-size:1.05em;transition:transform .22s ease,opacity .22s ease}
#soc-alert.slide-left{transform:translateX(-70px) rotate(-2deg);opacity:0}
#soc-alert.slide-right{transform:translateX(70px) rotate(2deg);opacity:0}
#soc-alert .sev{display:inline-block;padding:2px 10px;border-radius:999px;font-size:.8em;font-weight:700;margin-bottom:10px;color:#fff}
#soc-feed{border:1px solid #1f3d2a;border-radius:14px;padding:14px;background:#091109;min-height:190px;font-size:.85em;line-height:1.8;overflow:hidden;opacity:.9;white-space:pre-line}
#soc-btns{display:grid;grid-template-columns:1fr 1fr;gap:10px}
#soc-btns button{padding:20px;border-radius:12px;border:0;font-weight:800;cursor:pointer;font-size:1.15em;color:#fff}
#soc-block{background:#c0392b}
#soc-pass{background:#1e7a46}
.key-hint{opacity:.65;font-size:.85em;text-align:center;margin-top:8px}
/* Rule breaker */
#rule-desc{border:1px solid #5a3c2a;border-radius:14px;padding:18px;background:#1d140e;min-height:96px;white-space:pre-line;line-height:1.7;margin-bottom:12px}
#rule-payload{border:1px dashed #5a3c2a;border-radius:12px;padding:16px;background:#140f0b;min-height:58px;font-size:1.15em;margin-bottom:12px;word-break:break-all}
#rule-payload .ph{opacity:.45}
#rule-pool{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:9px}
#rule-pool button{padding:16px 10px;border-radius:11px;border:1px solid #5a3c2a;background:#241a12;color:#ffe9d7;cursor:pointer;font-family:inherit;font-size:1em;line-height:1.45}
#rule-pool button:hover{background:#2e2117}
#rule-pool button.used{opacity:.35;pointer-events:none}
#rule-pool button.shake{animation:shake .35s ease}
@keyframes shake{0%,100%{transform:none}25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
#rule-hint{margin-top:12px;padding:11px 18px;border-radius:10px;border:1px solid #8a6d1f;background:#2a2110;color:#ffe9a8;cursor:pointer;font-weight:700}
#rule-hint:disabled{opacity:.45;cursor:default}
#rule-hint.pulse{animation:hintPulse 1s ease infinite;border-color:#f1c40f;color:#fff3c4}
@keyframes hintPulse{0%,100%{box-shadow:0 0 0 0 rgba(241,196,15,.0)}50%{box-shadow:0 0 0 6px rgba(241,196,15,.25)}}
.game-card .tag.blue{background:#122a3a;color:#7dcfff}
/* Log hunt */
#log-list{display:grid;grid-template-columns:1fr 1fr;gap:7px}
#log-list button{padding:11px 12px;border-radius:9px;border:1px solid #1f3d2a;background:#0e1d14;color:#d7ffe0;cursor:pointer;font-family:inherit;font-size:.86em;text-align:left;line-height:1.5;word-break:break-all}
#log-list button:hover{background:#14301f}
#log-list button.wrong{opacity:.4;border-color:#c0392b;pointer-events:none}
#log-list button.found{border-color:#2ecc71;background:#123524;pointer-events:none}
@media(max-width:640px){#log-list{grid-template-columns:1fr}}
@media(max-width:640px){#soc-main{grid-template-columns:1fr}.hud{grid-template-columns:repeat(2,1fr)}#game-count .num{font-size:6em}#game-intro h2{font-size:1.7em}}
#log-next{display:none;margin-top:14px;padding:14px 28px;border-radius:11px;border:0;background:#1e7a46;color:#fff;font-weight:800;cursor:pointer;font-size:1.05em}
#log-next.show{display:inline-block}
@media(max-width:760px){.game-card{flex-direction:column;align-items:stretch;gap:10px}.game-card h3{flex:none}.game-card button{flex:none;width:100%}.game-card .tag{align-self:flex-start}}
@media(prefers-reduced-motion:reduce){#game-overlay::before,.fade-in,#game-count .num,#rule-pool button.shake,#rule-hint.pulse{animation:none!important}.game-card,#soc-alert{transition:none}}
</style>

<div class="game-grid">
  <div class="game-card" data-open-game="soc" role="button" tabindex="0">
    <span class="tag">시간 압박 판정 · 방향키</span>
    <h3>SOC 야간 근무</h3>
    <p>쏟아지는 알림을 제한 시간 안에 차단할지 통과시킬지 판정한다. 왼쪽은 차단, 오른쪽은 통과. 콤보를 쌓아 등급을 올려라.</p>
    <button type="button">게임 시작</button>
  </div>
  <div class="game-card" data-open-game="rule" role="button" tabindex="0">
    <span class="tag orange">토큰 조립 · 순서 맞추기</span>
    <h3>탐지 룰 깨기</h3>
    <p>이번엔 공격자 쪽이다. 탐지 룰을 보고 토큰을 순서대로 탭해 우회 페이로드를 조립한다. 룰에 걸리는 토큰을 넣으면 스트라이크다.</p>
    <button type="button">게임 시작</button>
  </div>
  <div class="game-card" data-open-game="log" role="button" tabindex="0">
    <span class="tag blue">로그 탐색 · 줄 클릭</span>
    <h3>로그 속 침입자 찾기</h3>
    <p>로그 목록 속에 침입 흔적이 있는 줄이 하나 숨어 있다. 제한 시간 안에 그 줄을 직접 클릭해 잡아라. 라운드가 갈수록 줄은 늘고 시간은 준다.</p>
    <button type="button">게임 시작</button>
  </div>
  <div class="game-card soon">
    <span class="tag gray">준비 중</span>
    <h3>다음 게임 준비 중</h3>
    <p>네 번째 게임은 준비되는 대로 이 자리에 추가된다. 404 탐지 게임 같은 후보가 있다.</p>
    <button type="button" disabled>준비 중</button>
  </div>
</div>

<div id="game-overlay" aria-hidden="true">
  <div class="wrap">
    <div class="top"><b id="game-overlay-title">미니게임</b><button type="button" id="game-close" aria-label="닫기">×</button></div>

    <div id="game-intro">
      <h2 id="game-intro-title"></h2>
      <p id="game-intro-desc"></p>
      <button type="button" id="game-start">시작</button>
    </div>

    <div id="game-count"><div class="num" id="game-count-num">3</div></div>

    <div id="game-soc" style="display:none">
      <div class="hud">
        <div class="stat"><b id="soc-score">0</b><span>점수</span></div>
        <div class="stat"><b id="soc-combo">x0</b><span>콤보</span></div>
        <div class="stat"><b id="soc-left">12</b><span>남은 알림</span></div>
        <div class="stat"><b id="soc-grade">-</b><span>등급</span></div>
      </div>
      <div id="soc-main">
        <div id="soc-alert"></div>
        <div id="soc-feed"></div>
      </div>
      <div class="bar"><i id="soc-timer"></i></div>
      <div id="soc-btns">
        <button type="button" id="soc-block">← 차단 (공격)</button>
        <button type="button" id="soc-pass">통과 (정상) →</button>
      </div>
      <div class="key-hint">키보드 방향키 ← 차단 · → 통과</div>
      <div class="msg" id="soc-msg"></div>
      <button type="button" class="restart" id="soc-restart">다시 근무</button>
    </div>

    <div id="game-rule" style="display:none">
      <div class="hud">
        <div class="stat"><b id="rule-score">0</b><span>점수</span></div>
        <div class="stat"><b id="rule-round">1/6</b><span>라운드</span></div>
        <div class="stat"><b id="rule-strike">0</b><span>스트라이크</span></div>
        <div class="stat"><b id="rule-grade">-</b><span>등급</span></div>
      </div>
      <div id="rule-desc"></div>
      <div id="rule-payload"></div>
      <div id="rule-pool"></div>
      <div class="msg" id="rule-msg"></div>
      <button type="button" id="rule-hint">힌트 보기 (-5점)</button>
      <button type="button" class="restart" id="rule-restart">다시 공격</button>
    </div>

    <div id="game-log" style="display:none">
      <div class="hud">
        <div class="stat"><b id="log-score">0</b><span>점수</span></div>
        <div class="stat"><b id="log-round">1/6</b><span>라운드</span></div>
        <div class="stat"><b id="log-time">20</b><span>남은 시간(초)</span></div>
        <div class="stat"><b id="log-grade">-</b><span>등급</span></div>
      </div>
      <div class="bar"><i id="log-timer"></i></div>
      <div id="log-list"></div>
      <div class="msg" id="log-msg"></div>
      <button type="button" id="log-next">다음 문제</button>
      <button type="button" class="restart" id="log-restart">다시 찾기</button>
    </div>
  </div>
</div>

<script>
(function () {
  var el = function (id) { return document.getElementById(id); };
  var overlay = el('game-overlay');
  var current = null, playing = false, countTimers = [];

  var meta = {
    soc: { title: 'SOC 야간 근무', desc: '알림이 진짜 공격이면 왼쪽 차단, 정상이면 오른쪽 통과를 눌러라. 제한 시간 안에 판정하지 못하면 놓친 것으로 처리된다. 키보드 방향키도 쓸 수 있다.' },
    rule: { title: '탐지 룰 깨기', desc: '탐지 룰을 보고 토큰을 순서대로 탭해 우회 페이로드를 조립해라. 올바른 토큰 3개를 순서대로 완성하면 우회 성공, 룰에 걸리는 토큰을 넣으면 스트라이크다. 막히면 힌트 버튼을 눌러라. 힌트는 5점이 깎인다.' },
    log: { title: '로그 속 침입자 찾기', desc: '로그 목록 속에 침입 흔적이 있는 줄이 하나 숨어 있다. 제한 시간 안에 그 줄을 직접 클릭해 잡아라. 정상 줄을 클릭하면 감점, 시간 초과하면 놓친 것이다.' }
  };

  function setUrgency(v) {
    v = Math.max(0, Math.min(1, v));
    overlay.style.setProperty('--urgency', v.toFixed(2));
    overlay.style.setProperty('--pulse-dur', (2.2 - v * 1.5).toFixed(2) + 's');
    overlay.style.background = 'rgba(' + Math.round(3 + v * 38) + ',6,4,.97)';
  }
  function timerUrgency(ratio) { return ratio <= 0.5 ? 0.15 + (0.5 - ratio) * 1.7 : 0; }
  function openGame(id) {
    current = id; playing = false; setUrgency(0);
    el('game-overlay-title').textContent = meta[id].title;
    el('game-intro-title').textContent = meta[id].title;
    el('game-intro-desc').textContent = meta[id].desc;
    el('game-intro').style.display = 'block';
    el('game-intro').classList.remove('fade-in'); void el('game-intro').offsetWidth; el('game-intro').classList.add('fade-in');
    el('game-count').style.display = 'none';
    el('game-soc').style.display = 'none';
    el('game-rule').style.display = 'none';
    el('game-log').style.display = 'none';
    overlay.classList.add('open');
    overlay.setAttribute('aria-hidden', 'false');
    document.body.style.overflow = 'hidden';
  }
  function closeGame() {
    countTimers.forEach(clearTimeout); countTimers = [];
    socStopTimer(); logStopTimer();
    playing = false; current = null; setUrgency(0);
    overlay.classList.remove('open');
    overlay.setAttribute('aria-hidden', 'true');
    document.body.style.overflow = '';
  }
  document.querySelectorAll('[data-open-game]').forEach(function (card) {
    card.addEventListener('click', function () { openGame(card.getAttribute('data-open-game')); });
    card.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); openGame(card.getAttribute('data-open-game')); } });
  });
  el('game-close').addEventListener('click', closeGame);
  document.addEventListener('keydown', function (e) {
    if (!overlay.classList.contains('open')) return;
    if (e.key === 'Escape') closeGame();
    if (playing && current === 'soc') {
      if (e.key === 'ArrowLeft') socJudge(true);
      if (e.key === 'ArrowRight') socJudge(false);
    }
  });

  el('game-start').addEventListener('click', function () {
    el('game-intro').style.display = 'none';
    var count = el('game-count'), num = el('game-count-num');
    count.style.display = 'block';
    [3, 2, 1].forEach(function (n, idx) {
      countTimers.push(setTimeout(function () {
        num.textContent = n;
        num.classList.remove('num'); void num.offsetWidth; num.classList.add('num');
      }, idx * 900));
    });
    countTimers.push(setTimeout(function () {
      count.style.display = 'none';
      playing = true;
      var box = el(current === 'soc' ? 'game-soc' : current === 'rule' ? 'game-rule' : 'game-log');
      box.style.display = 'block';
      box.classList.remove('fade-in'); void box.offsetWidth; box.classList.add('fade-in');
      if (current === 'soc') socRestart(); else if (current === 'rule') ruleRestart(); else logRestart();
    }, 2700));
  });

  /* ===== 게임 1: SOC 야간 근무 (좌/우 판정) ===== */
  var socCases = [
    { sev: 'SEV2', t: '03:12 로그인 실패 47회\nIP 203.0.113.9 · 계정 admin · 1분 내 반복', atk: true, why: '짧은 시간에 같은 계정으로 실패 반복 = 무차별 대입 의심' },
    { sev: 'INFO', t: '09:03 로그인 성공\n사내 IP · 평소 쓰는 기기 · 업무 시간', atk: false, why: '평소 패턴과 일치' },
    { sev: 'SEV1', t: '02:47 /etc/passwd 다운로드 시도\n외부 IP · 경로 탐색 패턴 ../ 반복', atk: true, why: '경로 탐색으로 시스템 파일 접근 시도' },
    { sev: 'INFO', t: '14:20 대용량 파일 다운로드\n사내 IP · 백업 서버 · 정기 스케줄', atk: false, why: '정기 백업 시간과 일치' },
    { sev: 'SEV2', t: '04:05 같은 세션, 갑자기 다른 나라 IP\n로그인 10분 뒤 해외에서 동일 세션 사용', atk: true, why: '세션 쿠키 탈취 의심' },
    { sev: 'INFO', t: '11:11 새 기기 로그인\n본인 인증 완료 · 국내 IP', atk: false, why: '본인 인증을 거친 새 기기' },
    { sev: 'SEV3', t: '01:30 포트 스캔 탐지\n외부 IP가 1분 내 200개 포트 순회', atk: true, why: '정찰 단계의 포트 스캔' },
    { sev: 'INFO', t: '16:40 관리자 페이지 접속\n사내 IP · 관리자 계정 · 업무 시간', atk: false, why: '정상적인 관리자 업무 패턴' },
    { sev: 'SEV1', t: '03:33 DB 서버에서 외부로 대량 전송\n평소 트래픽의 40배 · 새벽 시간대', atk: true, why: '데이터 유출 의심 패턴' },
    { sev: 'INFO', t: '10:05 소프트웨어 업데이트 다운로드\n공식 배포 서버 · 서명 검증 완료', atk: false, why: '공식 채널의 정상 업데이트' },
    { sev: 'SEV2', t: '05:21 휴면 계정 갑자기 활성화\n2년 미사용 계정 · 해외 IP · 새벽', atk: true, why: '탈취된 휴면 계정 사용 의심' },
    { sev: 'INFO', t: '13:15 회의실 PC에서 문서 열람\n사내 IP · 본인 계정 · 점심 직후', atk: false, why: '일상적인 업무 패턴' }
  ];
  var feedLines = ['[fw] allow 10.0.0.5 -> 443', '[dns] query ok', '[auth] session refresh', '[waf] rule 942100 pass', '[ids] heartbeat ok', '[proxy] cache hit', '[auth] mfa verified', '[fw] deny 198.51.100.7 -> 22'];
  var sI = 0, sScore = 0, sCombo = 0, sOrder = [], sTimer = null, sRemain = 100, sBusy = false;
  function socGrade() { return sScore >= 180 ? 'S' : sScore >= 130 ? 'A' : sScore >= 80 ? 'B' : sScore >= 40 ? 'C' : '-'; }
  function socFeed() {
    var lines = [];
    for (var k = 0; k < 8; k++) lines.push(feedLines[Math.floor(Math.random() * feedLines.length)]);
    el('soc-feed').textContent = lines.join('\n');
  }
  function socShow(msg) {
    el('soc-score').textContent = sScore;
    el('soc-combo').textContent = 'x' + sCombo;
    el('soc-left').textContent = sOrder.length - sI;
    el('soc-grade').textContent = socGrade();
    var alertBox = el('soc-alert');
    alertBox.classList.remove('slide-left', 'slide-right');
    if (sI < sOrder.length) {
      var c = socCases[sOrder[sI]];
      var color = c.sev === 'SEV1' ? '#c0392b' : c.sev === 'SEV2' ? '#e67e22' : c.sev === 'SEV3' ? '#b7950b' : '#1e7a46';
      alertBox.innerHTML = '<span class="sev" style="background:' + color + '">' + c.sev + '</span>\n' + c.t;
    } else {
      setUrgency(0);
      alertBox.textContent = '근무 종료.\n최종 점수 ' + sScore + '점 · 등급 ' + socGrade() + '\n' + (sScore >= 130 ? '오늘 밤은 무사했다.' : sScore >= 80 ? '몇 개 놓쳤지만 버텼다.' : '공격이 몇 개 지나갔다. 다시 근무해보자.');
    }
    el('soc-msg').textContent = msg || '';
    socFeed();
  }
  function socStopTimer() { if (sTimer) clearInterval(sTimer); sTimer = null; }
  function socStartTimer() {
    socStopTimer(); logStopTimer(); sRemain = 100; setUrgency(0);
    el('soc-timer').style.width = '100%';
    el('soc-timer').style.background = '#2ecc71';
    if (sI >= sOrder.length) return;
    sTimer = setInterval(function () {
      sRemain -= 2;
      el('soc-timer').style.width = Math.max(sRemain, 0) + '%';
      el('soc-timer').style.background = sRemain <= 25 ? '#e74c3c' : sRemain <= 50 ? '#e67e22' : '#2ecc71';
      setUrgency(timerUrgency(sRemain / 100));
      if (sRemain <= 0) {
        socStopTimer(); logStopTimer(); sCombo = 0; sScore -= 10; sI++;
        socShow('시간 초과. 알림을 놓쳤다.');
        socStartTimer();
      }
    }, 100);
  }
  function socJudge(block) {
    if (!playing || sBusy || sI >= sOrder.length) return;
    sBusy = true;
    socStopTimer(); logStopTimer(); setUrgency(0);
    el('soc-alert').classList.add(block ? 'slide-left' : 'slide-right');
    var c = socCases[sOrder[sI]];
    var ok = block === c.atk;
    setTimeout(function () {
      if (ok) { sCombo++; sScore += 15 + Math.min(sCombo - 1, 5) * 2; } else { sCombo = 0; sScore -= 10; }
      sI++; sBusy = false;
      socShow((ok ? '정답. ' : '오답. ') + c.why);
      socStartTimer();
    }, 230);
  }
  function socRestart() {
    sOrder = socCases.map(function (_, k) { return k; }).sort(function () { return Math.random() - 0.5; });
    sI = 0; sScore = 0; sCombo = 0; sBusy = false;
    socShow('근무 시작. 알림을 판정해줘.');
    socStartTimer();
  }
  el('soc-block').addEventListener('click', function () { socJudge(true); });
  el('soc-pass').addEventListener('click', function () { socJudge(false); });
  el('soc-restart').addEventListener('click', socRestart);

  /* ===== 게임 2: 탐지 룰 깨기 (토큰 조립) ===== */
  var ruleRounds = [
    { rule: '탐지 룰: 요청 본문에 "UNION SELECT" 문자열이 있으면 차단한다. (대소문자 구분)\n토큰 3개를 순서대로 조립해 우회해라.',
      seq: ['union', 'select', 'password'],
      pool: ['UNION', 'union', 'SELECT', 'select', 'password', 'OR', '1=1'],
      traps: { 'UNION': '대문자 UNION은 룰 문자열에 그대로 걸린다', 'SELECT': '대문자 SELECT는 룰 문자열에 그대로 걸린다' },
      why: '대소문자를 구분하는 룰이라 소문자로 우회됐다. 룰은 대소문자 무시로 고쳐야 한다' },
    { rule: '탐지 룰: 1분 안에 로그인 실패 10회를 넘으면 그 IP를 차단한다.\n토큰 3개를 순서대로 조립해 우회해라.',
      seq: ['IP 분산', '간격 늘리기', '계정 순회'],
      pool: ['같은 IP', 'IP 분산', '1분 100회', '간격 늘리기', '계정 순회', '새벽 접속', '관리자 계정'],
      traps: { '같은 IP': '같은 IP로 몰아치면 임계값에 걸린다', '1분 100회': '속도가 너무 빠르면 바로 차단된다' },
      why: 'IP 기준 임계값만으로는 분산 시도를 못 잡는다. 계정 기준 탐지가 같이 필요하다' },
    { rule: '탐지 룰: URL에 "../"가 포함되면 차단한다.\n토큰 3개를 순서대로 조립해 우회해라.',
      seq: ['..%2f', '..%2f', 'etc%2fpasswd'],
      pool: ['../', '..%2f', '..%2f', '/etc/passwd', 'etc%2fpasswd', 'report.pdf', '/admin'],
      traps: { '../': '"../"는 룰 문자열에 그대로 걸린다', '/etc/passwd': '평문 경로는 검사에 걸리기 쉽다' },
      why: 'URL 인코딩을 디코딩한 뒤 검사하지 않으면 우회된다' },
    { rule: '탐지 룰: 관리자 페이지 접속은 사내 IP에서만 허용한다.\n토큰 3개를 순서대로 조립해 우회해라.',
      seq: ['세션 쿠키 탈취', '일반 페이지 접속', '맥락 위장'],
      pool: ['해외 IP', '/admin 직접 접속', '세션 쿠키 탈취', '일반 페이지 접속', '맥락 위장', '휴면 계정', '새벽 접속'],
      traps: { '해외 IP': '허용 IP가 아니라 차단된다', '/admin 직접 접속': '관리자 페이지는 IP 룰에 걸린다' },
      why: 'IP 룰은 세션 탈취를 못 잡는다. 세션 사용 맥락 탐지가 필요하다' },
    { rule: '탐지 룰: 업로드 확장자가 exe, sh, php면 차단한다.\n토큰 3개를 순서대로 조립해 우회해라.',
      seq: ['shell', '.php', '.jpg'],
      pool: ['shell.php', 'shell', '.php', '.jpg', 'virus.exe', 'photo', '.png'],
      traps: { 'shell.php': 'php 확장자로 끝나면 차단된다', 'virus.exe': 'exe 확장자는 차단된다' },
      why: '확장자만 보는 룰은 이중 확장자와 실제 내용 검사를 놓친다' },
    { rule: '탐지 룰: 새벽 2~5시 접속은 전부 알림을 보낸다.\n토큰 3개를 순서대로 조립해 우회해라.',
      seq: ['업무 시간', '천천히', '정상 패턴'],
      pool: ['새벽 3시', '대량 다운로드', '업무 시간', '천천히', '정상 패턴', '해외 IP', '휴면 계정'],
      traps: { '새벽 3시': '알림이 가서 관제사가 확인한다', '대량 다운로드': '트래픽 룰에 같이 걸린다' },
      why: '시간대 룰은 업무 시간 공격을 못 잡는다. 행위 기반 탐지가 필요하다' }
  ];
  var ruleHints = [
    '룰은 대문자 문자열을 찾고 있어. 같은 뜻인데 모양이 다른 토큰부터 봐.',
    '룰은 한 IP의 속도만 보고 있어. 시도하는 쪽의 모양을 바꾸는 토큰을 봐.',
    '룰은 평문 패턴만 찾고 있어. 같은 경로를 다르게 적는 토큰을 봐.',
    '룰은 접속 위치만 막고 있어. 이미 로그인된 상태를 이용하는 토큰을 봐.',
    '룰은 파일 이름의 끝만 보고 있어. 끝을 속이는 토큰 조합을 봐.',
    '룰은 시간대만 보고 있어. 알림이 안 가는 시간과 속도를 고르는 토큰을 봐.'
  ];
  var rI = 0, rScore = 0, rStrikes = 0, rBuilt = [], rRoundStrikes = 0, rLocked = false, rHintUsed = false;
  function ruleGrade() { return rScore >= 130 ? 'S' : rScore >= 100 ? 'A' : rScore >= 70 ? 'B' : rScore >= 40 ? 'C' : '-'; }
  function ruleShow(msg) {
    el('rule-score').textContent = rScore;
    el('rule-round').textContent = Math.min(rI + 1, ruleRounds.length) + '/' + ruleRounds.length;
    el('rule-strike').textContent = rStrikes;
    el('rule-grade').textContent = ruleGrade();
    setUrgency(rI >= ruleRounds.length ? 0 : Math.min(rStrikes, 3) / 3);
    el('rule-msg').textContent = msg || '';
    var hintBtn = el('rule-hint');
    hintBtn.disabled = rHintUsed || rI >= ruleRounds.length;
    hintBtn.textContent = rHintUsed ? '힌트 사용됨 (-5점)' : '힌트 보기 (-5점)';
    hintBtn.classList.toggle('pulse', !rHintUsed && rRoundStrikes >= 1 && rI < ruleRounds.length);
    el('rule-payload').innerHTML = rBuilt.length ? rBuilt.join(' ') : '<span class="ph">여기에 페이로드가 조립된다</span>';
    var pool = el('rule-pool');
    pool.innerHTML = '';
    if (rI >= ruleRounds.length) {
      el('rule-desc').textContent = '공격 종료.\n최종 점수 ' + rScore + '점 · 등급 ' + ruleGrade() + ' · 스트라이크 ' + rStrikes + '회\n룰은 만들었다고 끝이 아니다. 우회로 깨봐야 구멍이 보인다.';
      return;
    }
    el('rule-desc').textContent = ruleRounds[rI].rule;
    var tokens = ruleRounds[rI].pool.slice().sort(function () { return Math.random() - 0.5; });
    tokens.forEach(function (tok) {
      var b = document.createElement('button');
      b.type = 'button';
      b.textContent = tok;
      if (rBuilt.indexOf(tok) !== -1 && tok !== '..%2f') b.classList.add('used');
      if (tok === '..%2f' && rBuilt.filter(function (x) { return x === tok; }).length >= 2) b.classList.add('used');
      b.addEventListener('click', function () { rulePick(tok, b); });
      pool.appendChild(b);
    });
  }
  function rulePick(tok, btn) {
    if (!playing || rLocked || rI >= ruleRounds.length) return;
    var round = ruleRounds[rI];
    if (round.traps[tok]) {
      rStrikes++; rRoundStrikes++; rBuilt = [];
      btn.classList.add('shake');
      ruleShow('탐지됐다. ' + round.traps[tok] + '. 조립이 초기화됐다. (스트라이크 ' + rStrikes + ')');
      return;
    }
    if (tok === round.seq[rBuilt.length]) {
      rBuilt.push(tok);
      if (rBuilt.length === round.seq.length) {
        rScore += Math.max(25 - rRoundStrikes * 5, 5);
        rLocked = true;
        ruleShow('우회 성공. ' + round.why);
        setTimeout(function () { rI++; rBuilt = []; rRoundStrikes = 0; rLocked = false; rHintUsed = false; ruleShow('다음 룰이다.'); }, 1700);
      } else {
        ruleShow('좋아, 다음 토큰을 골라라. (' + rBuilt.length + '/3)');
      }
    } else {
      btn.classList.add('shake');
      ruleShow('순서가 아니다. 그 토큰은 지금 자리에 맞지 않는다.');
    }
  }
  function ruleRestart() {
    rI = 0; rScore = 0; rStrikes = 0; rBuilt = []; rRoundStrikes = 0; rLocked = false; rHintUsed = false;
    ruleShow('룰을 보고 토큰을 순서대로 조립해라.');
  }
  el('rule-restart').addEventListener('click', ruleRestart);
  el('rule-hint').addEventListener('click', function () {
    if (!playing || rLocked || rHintUsed || rI >= ruleRounds.length) return;
    rHintUsed = true;
    rScore -= 5;
    ruleShow('힌트: ' + ruleHints[rI] + ' (-5점)');
  });
  /* ===== 게임 3: 로그 속 침입자 찾기 (줄 클릭) ===== */
  var logRounds = [
    { lines: 10, time: 20, bad: '03:14:22 203.0.113.44 user=admin LOGIN_SUCCESS src=overseas mfa=none', why: '새벽 시간에 해외 IP에서 관리자 로그인이 성공했고 MFA도 없다.' },
    { lines: 11, time: 18, bad: '02:41:07 198.51.100.23 user=svc-backup TRANSFER bytes=4.8GB dst=external', why: '새벽에 백업 계정이 외부로 대량 전송했다. 정기 백업은 사내 저장소로 간다.' },
    { lines: 12, time: 16, bad: '04:02:51 192.0.2.77 user=dormant_lee LOGIN_SUCCESS last_login=731d_ago', why: '2년 가까이 안 쓰던 휴면 계정이 새벽에 갑자기 로그인했다.' },
    { lines: 13, time: 14, bad: '01:27:39 203.0.113.9 user=web GET /download?file=..%2f..%2fetc%2fpasswd 200', why: '인코딩된 경로 탐색으로 시스템 파일을 받아갔다. 응답도 200이다.' },
    { lines: 14, time: 12, bad: '03:58:12 198.51.100.8 user=kim SESSION_REUSE ip_change=KR->overseas 6min', why: '같은 세션이 6분 만에 다른 나라 IP에서 다시 쓰였다. 세션 탈취 의심이다.' },
    { lines: 14, time: 10, bad: '02:09:44 192.0.2.31 user=deploy CRON_ADD cmd=curl_external_sh interval=5m', why: '새벽에 외부 스크립트를 주기 실행하는 cron이 등록됐다. 지속성 확보 패턴이다.' }
  ];
  var normalUsers = ['kim', 'lee', 'park', 'choi', 'jung', 'svc-backup', 'deploy', 'web'];
  var normalEvents = [
    'LOGIN_SUCCESS src=office mfa=ok', 'LOGIN_FAIL src=office reason=typo', 'GET /posts 200', 'GET /games 200',
    'POST /comment 201', 'SESSION_REFRESH ok', 'TRANSFER bytes=12MB dst=internal', 'GET /assets/app.css 304',
    'LOGIN_SUCCESS src=vpn mfa=ok', 'BACKUP_DONE dst=internal-snapshot', 'GET /projects 200', 'LOGOUT ok'
  ];
  function pad(n) { return (n < 10 ? '0' : '') + n; }
  function normalLine() {
    var h = 8 + Math.floor(Math.random() * 11);
    var ip = '10.0.' + Math.floor(Math.random() * 4) + '.' + (10 + Math.floor(Math.random() * 200));
    return pad(h) + ':' + pad(Math.floor(Math.random() * 60)) + ':' + pad(Math.floor(Math.random() * 60)) +
      ' ' + ip + ' user=' + normalUsers[Math.floor(Math.random() * normalUsers.length)] +
      ' ' + normalEvents[Math.floor(Math.random() * normalEvents.length)];
  }
  var lI = 0, lScore = 0, lTimer = null, lRemain = 0, lTotal = 1, lLocked = false, lStrikes = 0;
  function logGrade() { return lScore >= 130 ? 'S' : lScore >= 100 ? 'A' : lScore >= 70 ? 'B' : lScore >= 40 ? 'C' : '-'; }
  function logStopTimer() { if (lTimer) clearInterval(lTimer); lTimer = null; }
  function logShow(msg) {
    el('log-score').textContent = lScore;
    el('log-round').textContent = Math.min(lI + 1, logRounds.length) + '/' + logRounds.length;
    el('log-time').textContent = Math.ceil(lRemain);
    el('log-grade').textContent = logGrade();
    el('log-timer').style.width = Math.max(lRemain / lTotal * 100, 0) + '%';
    if (msg !== undefined) el('log-msg').textContent = msg;
  }
  function logShowNext() {
    var btn = el('log-next');
    btn.textContent = lI >= logRounds.length - 1 ? '결과 보기' : '다음 문제';
    btn.classList.add('show');
    btn.focus();
  }
  function logRound() {
    lLocked = false; setUrgency(0);
    el('log-next').classList.remove('show');
    var round = logRounds[lI];
    lTotal = round.time; lRemain = round.time;
    var lines = [];
    for (var k = 0; k < round.lines - 1; k++) lines.push({ t: normalLine(), bad: false });
    lines.splice(Math.floor(Math.random() * round.lines), 0, { t: round.bad, bad: true });
    var box = el('log-list');
    box.innerHTML = '';
    lines.forEach(function (line) {
      var b = document.createElement('button');
      b.type = 'button';
      b.textContent = line.t;
      if (line.bad) b.setAttribute('data-bad', '1');
      b.addEventListener('click', function () { logPick(line, b); });
      box.appendChild(b);
    });
    logShow('침입 흔적이 있는 줄을 클릭해라. (' + round.lines + '줄 중 1줄)');
    logStopTimer();
    lTimer = setInterval(function () {
      lRemain -= 0.1;
      setUrgency(timerUrgency(lRemain / lTotal));
      el('log-timer').style.background = lRemain / lTotal <= 0.25 ? '#e74c3c' : lRemain / lTotal <= 0.5 ? '#e67e22' : '#2ecc71';
      if (lRemain <= 0) {
        lRemain = 0; logStopTimer(); lLocked = true; setUrgency(0);
        var badBtn = el('log-list').querySelector('[data-bad]');
        if (badBtn) badBtn.classList.add('found');
        logShow('시간 초과. 놓쳤다. 정답은 이 줄이었다: ' + round.bad + ' — ' + round.why);
        logShowNext();
      }
      logShow();
    }, 100);
  }
  function logNext() {
    el('log-next').classList.remove('show');
    lI++;
    if (lI >= logRounds.length) {
      logStopTimer(); setUrgency(0);
      el('log-list').innerHTML = '';
      lRemain = 0;
      logShow('수색 종료. 최종 점수 ' + lScore + '점 · 등급 ' + logGrade() + ' · 오클릭 ' + lStrikes + '회');
    } else {
      logRound();
    }
  }
  function logPick(line, btn) {
    if (!playing || lLocked || lI >= logRounds.length) return;
    if (line.bad) {
      lLocked = true;
      logStopTimer();
      btn.classList.add('found');
      var gain = 15 + Math.round(lRemain);
      lScore += gain;
      setUrgency(0);
      logShow('잡았다. +' + gain + '점. ' + logRounds[lI].why);
      logShowNext();
    } else {
      lStrikes++;
      lScore -= 10;
      btn.classList.add('wrong');
      logShow('정상 줄이다. -10점. 시간, IP, 계정, 이벤트를 같이 봐라.');
    }
  }
  function logRestart() {
    lI = 0; lScore = 0; lStrikes = 0; lLocked = false;
    logRound();
  }
  el('log-restart').addEventListener('click', logRestart);
  el('log-next').addEventListener('click', function () { if (lLocked) logNext(); });

})();
</script>
