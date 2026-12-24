---
title: 미니게임
icon: fas fa-gamepad
order: 3
---

보안 관제를 소재로 한 미니게임 모음이다. 카드를 눌러 들어가면 전체 화면으로 게임이 열린다. 게임마다 조작 방식이 다르다.

<style>
.game-grid{display:flex;flex-direction:column;gap:12px;margin:18px 0}
.game-card{border:1px solid var(--main-border-color,#d9d9d9);border-radius:6px;padding:16px;cursor:pointer;transition:border-color .15s ease;display:grid;grid-template-columns:minmax(0,1fr) 140px;align-items:center;column-gap:20px;width:100%;box-sizing:border-box}
.game-card:hover{border-color:var(--wn-accent,#6ea8fe)}
.game-info{min-width:0;text-align:left}
.game-head{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:6px}
.game-card h3{margin:0;font-size:1.25em;line-height:1.3}
.game-card p{margin:0;opacity:.85;line-height:1.55;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.game-card .tag{display:inline-block;font-size:.82em;font-weight:400;color:var(--text-muted-color,#8b93a1);width:fit-content;flex:0 0 auto;white-space:nowrap;border:0;background:transparent;padding:0;border-radius:0;box-shadow:none}
.game-card .game-start-label{padding:8px 16px;text-align:center;box-sizing:border-box;border-radius:6px;border:0;background:var(--wn-accent,#6ea8fe);color:var(--wn-btn-accent-text,#0f1115);font-weight:600;cursor:pointer;font-size:1em;width:140px;justify-self:end;align-self:center}
.game-card.soon{cursor:default;opacity:.75}
.game-card.soon .game-start-label{background:#555;cursor:default}
#game-overlay{--urgency:0;--pulse-dur:2.2s;position:fixed;inset:0;z-index:9999;background:rgba(15,17,21,.97);color:#e6e8eb;display:none;opacity:0;transition:opacity .35s ease,background .4s ease;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;overflow-y:auto}
#game-overlay::before{content:'';position:fixed;inset:0;pointer-events:none;z-index:0;opacity:var(--urgency);box-shadow:inset 0 0 120px 40px rgba(220,40,30,.75),inset 0 0 36px 8px rgba(255,60,40,.8);animation:urgencyPulse var(--pulse-dur) ease-in-out infinite}
@keyframes urgencyPulse{0%,100%{opacity:calc(var(--urgency)*.45)}50%{opacity:var(--urgency)}}
#game-overlay.open{display:block;opacity:1}
#game-overlay .wrap{position:relative;z-index:1;max-width:980px;margin:0 auto;padding:24px 18px 40px;min-height:100%;box-sizing:border-box;display:flex;flex-direction:column}
#game-overlay .top{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
#game-overlay .top b{font-size:1.1em;letter-spacing:.05em}
#game-close{background:transparent;border:1px solid #2a303a;color:#eafff0;border-radius:999px;width:42px;height:42px;font-size:1.2em;cursor:pointer}
.fade-in{animation:gameFadeIn .45s ease both}
@keyframes gameFadeIn{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
#game-intro{text-align:center;margin:auto 0;padding:40px 0}
#game-intro h2{font-size:2.2em;margin:0 0 12px}
#game-intro p{opacity:.85;line-height:1.7;max-width:560px;margin:0 auto 26px}
#game-start{padding:16px 54px;border-radius:6px;border:0;background:#6ea8fe;color:#0f1115;font-size:1.2em;font-weight:600;cursor:pointer}
#game-count{display:none;text-align:center;margin:auto 0}
#game-count .num{font-size:9em;font-weight:900;line-height:1;animation:countPop .9s ease both}
@keyframes countPop{0%{opacity:0;transform:scale(1.6)}35%{opacity:1;transform:scale(1)}100%{opacity:0;transform:scale(.92)}}
.hud{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px}
.stat{border:1px solid #2a303a;border-radius:6px;padding:10px;background:#161a20;text-align:center}
.stat b{display:block;font-size:1.4em}
.stat span{opacity:.7;font-size:.8em}
.bar{height:9px;border-radius:999px;background:#1c2129;margin:12px 0;overflow:hidden}
.bar i{display:block;height:100%;background:#2ecc71;width:100%}
.restart{margin-top:12px;padding:11px 18px;border-radius:6px;border:1px solid #2a303a;background:transparent;color:#eafff0;cursor:pointer;font-weight:600}
.msg{margin-top:12px;min-height:1.5em;line-height:1.6}
/* SOC */
#soc-main{display:grid;grid-template-columns:1.6fr 1fr;gap:12px}
#soc-alert{border:1px solid #2a303a;border-radius:6px;padding:20px;background:#161a20;min-height:190px;white-space:pre-line;line-height:1.7;font-size:1.05em;transition:transform .22s ease,opacity .22s ease}
#soc-alert.slide-left{transform:translateX(-70px) rotate(-2deg);opacity:0}
#soc-alert.slide-right{transform:translateX(70px) rotate(2deg);opacity:0}
#soc-alert .sev{display:inline-block;padding:2px 10px;border-radius:999px;font-size:.8em;font-weight:600;margin-bottom:10px;color:#fff}
#soc-feed{border:1px solid #2a303a;border-radius:6px;padding:14px;background:#161a20;min-height:190px;font-size:.85em;line-height:1.8;overflow:hidden;opacity:.9;white-space:pre-line}
#soc-btns{display:grid;grid-template-columns:1fr 1fr;gap:10px}
#soc-btns button{padding:20px;border-radius:6px;border:0;font-weight:600;cursor:pointer;font-size:1.15em;color:#fff}
#soc-block{background:#c0392b}
#soc-pass{background:#1e7a46}
.key-hint{opacity:.65;font-size:.85em;text-align:center;margin-top:8px}
/* Rule breaker */
#rule-desc{border:1px solid #2a303a;border-radius:6px;padding:18px;background:#161a20;min-height:96px;white-space:pre-line;line-height:1.7;margin-bottom:12px}
#rule-payload{border:1px dashed #2a303a;border-radius:6px;padding:16px;background:#0f1115;min-height:58px;font-size:1.15em;margin-bottom:12px;word-break:break-all}
#rule-payload .ph{opacity:.45}
#rule-pool{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:9px}
#rule-pool button{padding:16px 10px;border-radius:6px;border:1px solid #2a303a;background:#1c2129;color:#e6e8eb;cursor:pointer;font-family:inherit;font-size:1em;line-height:1.45}
#rule-pool button:hover{background:#242b35}
#rule-pool button.used{opacity:.35;pointer-events:none}
#rule-pool button.shake{animation:shake .35s ease}
@keyframes shake{0%,100%{transform:none}25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
#rule-hint{margin-top:12px;padding:11px 18px;border-radius:6px;border:1px solid #8a6d1f;background:#2a2110;color:#ffe9a8;cursor:pointer;font-weight:600}
#rule-hint:disabled{opacity:.45;cursor:default}
#rule-hint.pulse{animation:hintPulse 1s ease infinite;border-color:#f1c40f;color:#fff3c4}
@keyframes hintPulse{0%,100%{box-shadow:0 0 0 0 rgba(241,196,15,.0)}50%{box-shadow:0 0 0 6px rgba(241,196,15,.25)}}
/* Log hunt */
#log-list{display:grid;grid-template-columns:1fr 1fr;gap:7px}
#log-list button{padding:11px 12px;border-radius:6px;border:1px solid #2a303a;background:#161a20;color:#e6e8eb;cursor:pointer;font-family:inherit;font-size:.86em;text-align:left;line-height:1.5;word-break:break-all}
#log-list button:hover{background:#1c2129}
#log-list button.wrong{opacity:.4;border-color:#c0392b;pointer-events:none}
#log-list button.found{border-color:#2ecc71;background:#123524;pointer-events:none}
@media(max-width:640px){#log-list{grid-template-columns:1fr}}
@media(max-width:640px){#soc-main{grid-template-columns:1fr}.hud{grid-template-columns:repeat(2,1fr)}#game-count .num{font-size:6em}#game-intro h2{font-size:1.7em}}
#log-next{display:none;margin-top:14px;padding:14px 28px;border-radius:6px;border:0;background:#6ea8fe;color:#0f1115;font-weight:600;cursor:pointer;font-size:1.05em}
#log-next.show{display:inline-block}
@media(max-width:760px){.game-card{grid-template-columns:1fr;row-gap:14px}.game-card .game-start-label{width:100%;justify-self:stretch}}
/* Packet timing */
#packet-attack{border:1px solid #2a303a;border-radius:6px;padding:18px;background:#161a20;min-height:84px;white-space:pre-line;line-height:1.7;margin-bottom:14px;font-size:1.05em}
#packet-track{position:relative;height:64px;border:1px solid #2a303a;border-radius:6px;background:#161a20;overflow:hidden;margin:10px 0 14px}
#packet-zone{position:absolute;top:0;bottom:0;background:rgba(46,204,113,.35);border-left:2px solid #2ecc71;border-right:2px solid #2ecc71;box-sizing:border-box}
#packet-perfect{position:absolute;top:0;bottom:0;background:rgba(46,204,113,.75);box-sizing:border-box}
#packet-marker{position:absolute;top:4px;bottom:4px;width:6px;margin-left:-3px;border-radius:3px;background:#fff}
#packet-marker.hit{background:#2ecc71}
#packet-marker.miss{background:#e74c3c}
#packet-block{width:100%;padding:20px;border-radius:6px;border:0;background:#6ea8fe;color:#0f1115;font-weight:600;cursor:pointer;font-size:1.2em}
#packet-block:disabled{opacity:.45;cursor:default}
#packet-next{display:none;margin-top:14px;padding:14px 28px;border-radius:6px;border:0;background:#6ea8fe;color:#0f1115;font-weight:600;cursor:pointer;font-size:1.05em}
#packet-next.show{display:inline-block}

/* Incident order */
#incident-situation{border:1px solid #2a303a;border-radius:6px;padding:18px;background:#161a20;min-height:84px;white-space:pre-line;line-height:1.7;margin-bottom:12px;font-size:1.05em}
#incident-list{display:flex;flex-direction:column;gap:8px}
.incident-item{display:grid;grid-template-columns:42px minmax(0,1fr) auto;align-items:center;gap:10px;border:1px solid #2a303a;border-radius:6px;padding:12px;background:#1c2129;color:#e6e8eb;cursor:grab;user-select:none;-webkit-user-select:none;touch-action:manipulation}
.incident-item:active{cursor:grabbing}
.incident-item.dragging{opacity:.45;border-style:dashed}
.incident-item.correct{border-color:#2ecc71;background:#123524}
.incident-item.wrong{border-color:#e74c3c;background:#351512}
.incident-num{width:34px;height:34px;border-radius:999px;background:#242b35;display:flex;align-items:center;justify-content:center;font-weight:600}
.incident-move{display:flex;gap:6px}
.incident-move button{width:38px;height:38px;border-radius:6px;border:1px solid #2a303a;background:#161a20;color:#e6e8eb;cursor:pointer;font-weight:600}
.incident-move button:disabled{opacity:.35;cursor:default}
#incident-submit,#pw-submit{width:100%;margin-top:14px;padding:16px;border-radius:6px;border:0;color:#0f1115;font-weight:600;cursor:pointer;font-size:1.1em}
#incident-submit{background:#6ea8fe}
#incident-submit:disabled,#pw-submit:disabled{opacity:.45;cursor:default}
#incident-next,#pw-next{display:none;margin-top:14px;padding:14px 28px;border-radius:6px;border:0;background:#6ea8fe;color:#0f1115;font-weight:600;cursor:pointer;font-size:1.05em}
#incident-next.show,#pw-next.show{display:inline-block}
/* Password endurance */
#pw-attack{border:1px solid #2a303a;border-radius:6px;padding:18px;background:#161a20;min-height:92px;white-space:pre-line;line-height:1.7;margin-bottom:14px;font-size:1.05em}
.pw-control{border:1px solid #2a303a;border-radius:6px;padding:16px;background:#161a20;margin-bottom:12px}
.pw-control label{display:flex;justify-content:space-between;gap:12px;font-weight:600;margin-bottom:10px}
.pw-control input[type=range]{width:100%;accent-color:#6ea8fe;height:34px;cursor:pointer}
.pw-scale{display:flex;justify-content:space-between;opacity:.65;font-size:.82em}
.pw-gauges{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.pw-gauge{border:1px solid #2a303a;border-radius:6px;padding:16px;background:#161a20;min-height:132px;box-sizing:border-box}
.pw-gauge b{display:block;font-size:1.35em;line-height:1.35;margin:6px 0;word-break:keep-all}
.pw-gauge span{opacity:.75;font-size:.88em;line-height:1.55}
.pw-meter{position:relative;height:14px;border-radius:999px;background:#1c2129;overflow:hidden;margin-top:12px}
.pw-meter i{display:block;height:100%;width:0;background:#6ea8fe;transition:width .2s ease}
.pw-meter .limit{position:absolute;top:0;bottom:0;width:3px;background:#fff}
#pw-submit{background:#6ea8fe}
@media(max-width:640px){.pw-gauges{grid-template-columns:1fr}.incident-item{grid-template-columns:36px minmax(0,1fr) auto;padding:10px}.incident-move button{width:34px;height:36px}}
@media(prefers-reduced-motion:reduce){#game-overlay::before,.fade-in,#game-count .num,#rule-pool button.shake,#rule-hint.pulse{animation:none!important}.game-card,#soc-alert{transition:none}}
</style>

<div class="game-grid">
  <div class="game-card" data-open-game="soc" role="button" tabindex="0">
    <div class="game-info">
      <div class="game-head"><h3>SOC 야간 근무</h3><span class="tag">시간 압박 판정 · 방향키</span></div>
      <p>알림을 제한 시간 안에 차단할지 통과시킬지 판정한다. 왼쪽은 차단, 오른쪽은 통과다.</p>
    </div>
    <span class="game-start-label" aria-hidden="true">게임 시작</span>
  </div>
  <div class="game-card" data-open-game="rule" role="button" tabindex="0">
    <div class="game-info">
      <div class="game-head"><h3>탐지 룰 깨기</h3><span class="tag orange">토큰 조립 · 순서 맞추기</span></div>
      <p>공격자 쪽에서 토큰을 순서대로 탭해 우회 페이로드를 조립한다. 룰에 걸리는 토큰은 스트라이크다.</p>
    </div>
    <span class="game-start-label" aria-hidden="true">게임 시작</span>
  </div>
  <div class="game-card" data-open-game="log" role="button" tabindex="0">
    <div class="game-info">
      <div class="game-head"><h3>로그 속 침입자 찾기</h3><span class="tag blue">로그 탐색 · 줄 클릭</span></div>
      <p>로그 목록에서 침입 흔적이 있는 줄 하나를 제한 시간 안에 직접 클릭해 잡는다.</p>
    </div>
    <span class="game-start-label" aria-hidden="true">게임 시작</span>
  </div>
  <div class="game-card" data-open-game="packet" role="button" tabindex="0">
    <div class="game-info">
      <div class="game-head"><h3>패킷 차단 타이밍</h3><span class="tag purple">타이밍 · 클릭/스페이스</span></div>
      <p>왕복하는 마커가 초록 차단 구간 안에 있을 때 멈춰 공격 패킷을 막는다. 중앙에 가까울수록 높은 점수다.</p>
    </div>
    <span class="game-start-label" aria-hidden="true">게임 시작</span>
  </div>
  <div class="game-card" data-open-game="incident" role="button" tabindex="0">
    <div class="game-info">
      <div class="game-head"><h3>인시던트 대응 순서</h3><span class="tag teal">드래그 · 순서 배열</span></div>
      <p>인시던트 상황을 보고 대응 단계 카드를 올바른 순서로 배열해 제출한다.</p>
    </div>
    <span class="game-start-label" aria-hidden="true">게임 시작</span>
  </div>
  <div class="game-card" data-open-game="password" role="button" tabindex="0">
    <div class="game-info">
      <div class="game-head"><h3>비밀번호 버티기</h3><span class="tag pink">슬라이더 · 균형 맞추기</span></div>
      <p>길이와 문자 종류를 조절해 공격을 버티면서도 외우기 어렵지 않은 조건을 찾는다.</p>
    </div>
    <span class="game-start-label" aria-hidden="true">게임 시작</span>
  </div>
</div>

<div id="game-overlay" role="dialog" aria-modal="true" aria-labelledby="game-overlay-title" aria-hidden="true">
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

    <div id="game-packet" style="display:none">
      <div class="hud">
        <div class="stat"><b id="packet-score">0</b><span>점수</span></div>
        <div class="stat"><b id="packet-round">1/8</b><span>라운드</span></div>
        <div class="stat"><b id="packet-combo">x0</b><span>콤보</span></div>
        <div class="stat"><b id="packet-grade">-</b><span>등급</span></div>
      </div>
      <div id="packet-attack"></div>
      <div id="packet-track"><div id="packet-zone"></div><div id="packet-perfect"></div><div id="packet-marker"></div></div>
      <button type="button" id="packet-block">차단!</button>
      <div class="key-hint">마커가 초록 구간 안에 있을 때 클릭 또는 스페이스바 · 진한 중앙이 퍼펙트 구간</div>
      <div class="msg" id="packet-msg"></div>
      <button type="button" id="packet-next">다음 패킷</button>
      <button type="button" class="restart" id="packet-restart">다시 차단</button>
    </div>

    <div id="game-incident" style="display:none">
      <div class="hud">
        <div class="stat"><b id="incident-score">0</b><span>점수</span></div>
        <div class="stat"><b id="incident-round">1/4</b><span>라운드</span></div>
        <div class="stat"><b id="incident-tries">2</b><span>남은 제출</span></div>
        <div class="stat"><b id="incident-grade">-</b><span>등급</span></div>
      </div>
      <div id="incident-situation"></div>
      <div id="incident-list"></div>
      <button type="button" id="incident-submit">이 순서로 제출</button>
      <div class="key-hint">카드를 드래그하거나 위·아래 버튼으로 순서를 바꿔라</div>
      <div class="msg" id="incident-msg"></div>
      <button type="button" id="incident-next">다음 상황</button>
      <button type="button" class="restart" id="incident-restart">다시 대응</button>
    </div>

    <div id="game-password" style="display:none">
      <div class="hud">
        <div class="stat"><b id="pw-score">0</b><span>점수</span></div>
        <div class="stat"><b id="pw-round">1/5</b><span>라운드</span></div>
        <div class="stat"><b id="pw-tries">0</b><span>실패 횟수</span></div>
        <div class="stat"><b id="pw-grade">-</b><span>등급</span></div>
      </div>
      <div id="pw-attack"></div>
      <div class="pw-control">
        <label for="pw-length"><span>비밀번호 길이</span><span id="pw-length-value">8자</span></label>
        <input type="range" id="pw-length" min="6" max="24" step="1" value="8">
        <div class="pw-scale"><span>6자</span><span>24자</span></div>
      </div>
      <div class="pw-control">
        <label for="pw-charset"><span>문자 종류</span><span id="pw-charset-value">소문자</span></label>
        <input type="range" id="pw-charset" min="1" max="5" step="1" value="2">
        <div class="pw-scale"><span>숫자</span><span>소문자</span><span>대소문자</span><span>+숫자</span><span>+기호</span></div>
      </div>
      <div class="pw-gauges">
        <div class="pw-gauge"><span>예상 깨는 시간</span><b id="pw-crack">-</b><span id="pw-target">목표 -</span><div class="pw-meter"><i id="pw-strength-bar"></i></div></div>
        <div class="pw-gauge"><span>외우기 어려움</span><b id="pw-burden">-</b><span id="pw-burden-note">제한 -</span><div class="pw-meter"><i id="pw-burden-bar"></i><em class="limit" id="pw-burden-limit"></em></div></div>
      </div>
      <button type="button" id="pw-submit">이 조건으로 버티기</button>
      <div class="key-hint">실제 비밀번호는 입력하지 않는다. 길이와 문자 종류만 조절한다.</div>
      <div class="msg" id="pw-msg"></div>
      <button type="button" id="pw-next">다음 공격</button>
      <button type="button" class="restart" id="pw-restart">다시 버티기</button>
    </div>
  </div>
</div>

<script>
(function () {
  var el = function (id) { return document.getElementById(id); };
  var overlay = el('game-overlay');
  var current = null, playing = false, countTimers = [], lastCard = null;

  var meta = {
    soc: { title: 'SOC 야간 근무', desc: '알림이 진짜 공격이면 왼쪽 차단, 정상이면 오른쪽 통과를 눌러라. 제한 시간 안에 판정하지 못하면 놓친 것으로 처리된다. 키보드 방향키도 쓸 수 있다.' },
    rule: { title: '탐지 룰 깨기', desc: '탐지 룰을 보고 토큰을 순서대로 탭해 우회 페이로드를 조립해라. 올바른 토큰 3개를 순서대로 완성하면 우회 성공, 룰에 걸리는 토큰을 넣으면 스트라이크다. 막히면 힌트 버튼을 눌러라. 힌트는 5점이 깎인다.' },
    log: { title: '로그 속 침입자 찾기', desc: '로그 목록 속에 침입 흔적이 있는 줄이 하나 숨어 있다. 제한 시간 안에 그 줄을 직접 클릭해 잡아라. 정상 줄을 클릭하면 감점, 시간 초과하면 놓친 것이다.' },
    packet: { title: '패킷 차단 타이밍', desc: '마커가 게이지를 좌우로 왕복한다. 초록 차단 구간 안에 있을 때 클릭하거나 스페이스바를 눌러 공격 패킷을 막아라. 진한 중앙 구간에서 멈추면 퍼펙트다. 라운드가 갈수록 마커는 빨라지고 구간은 좁아진다.' },
    incident: { title: '인시던트 대응 순서', desc: '인시던트 상황이 주어지면 대응 단계 카드를 올바른 순서로 배열해 제출해라. 카드를 드래그하거나 위·아래 버튼으로 옮길 수 있다. 제출은 라운드마다 두 번까지 가능하다.' },
    password: { title: '비밀번호 버티기', desc: '실제 비밀번호는 입력하지 않는다. 길이와 문자 종류 슬라이더를 조절해 목표 시간 이상 버티면서도 외우기 어려움 제한을 넘기지 않는 조건을 찾아라. 라운드가 갈수록 공격 속도가 빨라진다.' }
  };

  function setUrgency(v) {
    v = Math.max(0, Math.min(1, v));
    overlay.style.setProperty('--urgency', v.toFixed(2));
    overlay.style.setProperty('--pulse-dur', (2.2 - v * 1.5).toFixed(2) + 's');
    overlay.style.background = 'rgba(' + Math.round(3 + v * 38) + ',6,4,.97)';
  }
  function timerUrgency(ratio) { return ratio <= 0.5 ? 0.15 + (0.5 - ratio) * 1.7 : 0; }
  function openGame(id, card) {
    lastCard = card || document.activeElement;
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
    el('game-packet').style.display = 'none';
    el('game-incident').style.display = 'none';
    el('game-password').style.display = 'none';
    overlay.classList.add('open');
    overlay.setAttribute('aria-hidden', 'false');
    document.body.style.overflow = 'hidden';
    el('game-close').focus();
  }
  function closeGame() {
    countTimers.forEach(clearTimeout); countTimers = [];
    socStopTimer(); logStopTimer(); packetStop();
    playing = false; current = null; setUrgency(0);
    overlay.classList.remove('open');
    overlay.setAttribute('aria-hidden', 'true');
    document.body.style.overflow = '';
    if (lastCard && lastCard.focus) lastCard.focus();
    lastCard = null;
  }
  document.querySelectorAll('[data-open-game]').forEach(function (card) {
    card.addEventListener('click', function () { openGame(card.getAttribute('data-open-game'), card); });
    card.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); openGame(card.getAttribute('data-open-game'), card); } });
  });
  el('game-close').addEventListener('click', closeGame);
  document.addEventListener('keydown', function (e) {
    if (!overlay.classList.contains('open')) return;
    if (e.key === 'Escape') closeGame();
    if (playing && current === 'soc') {
      if (e.key === 'ArrowLeft') socJudge(true);
      if (e.key === 'ArrowRight') socJudge(false);
    }
    if (playing && current === 'packet' && (e.key === ' ' || e.key === 'Spacebar')) {
      e.preventDefault();
      if (!e.repeat) packetHit();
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
      var box = el(current === 'soc' ? 'game-soc' : current === 'rule' ? 'game-rule' : current === 'log' ? 'game-log' : current === 'packet' ? 'game-packet' : current === 'incident' ? 'game-incident' : 'game-password');
      box.style.display = 'block';
      box.classList.remove('fade-in'); void box.offsetWidth; box.classList.add('fade-in');
      if (current === 'soc') socRestart(); else if (current === 'rule') ruleRestart(); else if (current === 'log') logRestart(); else if (current === 'packet') packetRestart(); else if (current === 'incident') incidentRestart(); else passwordRestart();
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

  /* ===== 게임 4: 패킷 차단 타이밍 ===== */
  var packetRounds = [
    { name: '포트 스캔', desc: '외부 IP가 열린 포트를 순회하며 정찰 중이다.', why: '정찰 단계에서 막으면 뒤의 공격 경로를 끊을 수 있다.' },
    { name: '무차별 로그인 시도', desc: '같은 계정으로 로그인 실패가 반복되고 있다.', why: '속도 제한과 계정 잠금이 같이 있어야 한다.' },
    { name: 'SQL 인젝션 시도', desc: '입력값에 데이터베이스 명령이 섞여 들어왔다.', why: '입력 검증과 파라미터 바인딩이 근본 대책이다.' },
    { name: '경로 탐색', desc: '상위 폴더로 올라가 시스템 파일을 노리고 있다.', why: '경로를 정규화한 뒤 허용 범위를 검사해야 한다.' },
    { name: 'SYN 플러드', desc: '연결 요청만 쏟아붓고 응답을 받지 않는다.', why: '연결 자원을 고갈시키는 서비스 거부 공격이다.' },
    { name: '세션 탈취 재사용', desc: '탈취된 세션이 다른 IP에서 다시 쓰이고 있다.', why: '세션 사용 맥락이 바뀌면 재인증을 요구해야 한다.' },
    { name: '악성 파일 업로드', desc: '이미지로 위장한 실행 파일이 올라오고 있다.', why: '확장자가 아니라 파일 내용을 검사해야 한다.' },
    { name: '데이터 유출 전송', desc: '내부 서버에서 외부로 대량 전송이 시작됐다.', why: '유출이 끝나기 전에 끊는 것이 피해 규모를 가른다.' }
  ];
  var pI = 0, pScore = 0, pCombo = 0, pMisses = 0, pPos = 0, pDir = 1, pCenter = 50, pZone = 28, pRaf = null, pLast = 0, pLocked = false;
  function packetGrade() { return pScore >= 190 ? 'S' : pScore >= 150 ? 'A' : pScore >= 100 ? 'B' : pScore >= 50 ? 'C' : '-'; }
  function packetStop() { if (pRaf) cancelAnimationFrame(pRaf); pRaf = null; }
  function packetUrgency() { setUrgency(Math.min(0.12 + pI / packetRounds.length * 0.45 + pMisses * 0.15, 1)); }
  function packetShow(msg) {
    el('packet-score').textContent = pScore;
    el('packet-round').textContent = Math.min(pI + 1, packetRounds.length) + '/' + packetRounds.length;
    el('packet-combo').textContent = 'x' + pCombo;
    el('packet-grade').textContent = packetGrade();
    if (msg !== undefined) el('packet-msg').textContent = msg;
  }
  function packetRound() {
    pLocked = false;
    el('packet-next').classList.remove('show');
    el('packet-block').disabled = false;
    var round = packetRounds[pI];
    pZone = 28 - pI * 2;
    pCenter = 22 + Math.random() * 56;
    pPos = Math.random() < 0.5 ? 0 : 100;
    pDir = pPos === 0 ? 1 : -1;
    el('packet-attack').textContent = '라운드 ' + (pI + 1) + ' · ' + round.name + '\n' + round.desc;
    var zone = el('packet-zone'), perfect = el('packet-perfect'), marker = el('packet-marker');
    zone.style.left = (pCenter - pZone / 2) + '%';
    zone.style.width = pZone + '%';
    perfect.style.left = (pCenter - pZone / 8) + '%';
    perfect.style.width = (pZone / 4) + '%';
    marker.className = '';
    marker.style.left = pPos + '%';
    packetUrgency();
    packetShow('마커가 초록 구간에 들어왔을 때 차단해라.');
    packetStop();
    pLast = 0;
    var speed = 45 + pI * 10;
    function step(ts) {
      if (!playing || current !== 'packet' || pLocked) return;
      if (!pLast) pLast = ts;
      var dt = Math.min((ts - pLast) / 1000, 0.05);
      pLast = ts;
      pPos += pDir * speed * dt;
      if (pPos >= 100) { pPos = 100; pDir = -1; }
      if (pPos <= 0) { pPos = 0; pDir = 1; }
      marker.style.left = pPos + '%';
      pRaf = requestAnimationFrame(step);
    }
    pRaf = requestAnimationFrame(step);
  }
  function packetHit() {
    if (!playing || current !== 'packet' || pLocked || pI >= packetRounds.length) return;
    pLocked = true;
    packetStop();
    el('packet-block').disabled = true;
    var dist = Math.abs(pPos - pCenter);
    var round = packetRounds[pI];
    var marker = el('packet-marker');
    var msg;
    if (dist <= pZone / 8) {
      pCombo++; pScore += 30 + Math.min(pCombo - 1, 5) * 2;
      marker.className = 'hit';
      msg = '퍼펙트 차단! ' + round.name + '을(를) 정중앙에서 막았다. ' + round.why;
    } else if (dist <= pZone / 2) {
      pCombo++;
      var gain = 15 + Math.round((1 - dist / (pZone / 2)) * 10);
      pScore += gain;
      marker.className = 'hit';
      msg = '차단 성공 +' + gain + '점. ' + round.why;
    } else {
      pCombo = 0; pMisses++; pScore -= 10;
      marker.className = 'miss';
      msg = '놓쳤다. -10점. ' + round.name + ' 패킷이 통과했다. ' + round.why;
    }
    packetUrgency();
    packetShow(msg);
    var next = el('packet-next');
    next.textContent = pI >= packetRounds.length - 1 ? '결과 보기' : '다음 패킷';
    next.classList.add('show');
  }
  function packetNext() {
    el('packet-next').classList.remove('show');
    pI++;
    if (pI >= packetRounds.length) {
      packetStop(); setUrgency(0); pLocked = true;
      el('packet-attack').textContent = '차단 종료.\n최종 점수 ' + pScore + '점 · 등급 ' + packetGrade() + ' · 놓친 패킷 ' + pMisses + '개\n' + (pMisses === 0 ? '전부 막았다. 방화벽이 든든하다.' : '놓친 패킷이 어디로 갔는지 로그를 확인하자.');
      el('packet-block').disabled = true;
      packetShow('');
    } else {
      packetRound();
    }
  }
  function packetRestart() {
    pI = 0; pScore = 0; pCombo = 0; pMisses = 0; pLocked = false;
    packetRound();
  }
  el('packet-block').addEventListener('click', packetHit);
  el('packet-next').addEventListener('click', function () { if (pLocked) packetNext(); });
  el('packet-restart').addEventListener('click', packetRestart);

  /* ===== 게임 5: 인시던트 대응 순서 (드래그 순서 배열) ===== */
  var incidentRounds = [
    { name: '랜섬웨어 의심', desc: '직원 PC 여러 대에서 파일 확장자가 바뀌고 있고, 공유 폴더까지 암호화가 번지는 중이다.',
      steps: ['탐지 내용과 감염 PC 확인', '감염 PC 네트워크 격리', '영향 범위와 감염 경로 파악', '로그와 증거 보존', '악성 파일 제거와 백업 복구', '재발 방지 조치와 보고'],
      why: '먼저 번지는 길을 끊는 격리가 핵심이다. 복구 전에 증거를 남겨야 감염 경로를 다시 확인할 수 있다.' },
    { name: '계정 탈취', desc: '새벽 시간 해외 IP에서 관리자 계정 로그인이 성공했고, 평소와 다른 설정 변경이 이어지고 있다.',
      steps: ['이상 로그인 내용 확인', '계정 세션 강제 종료', '비밀번호 재설정과 MFA 재등록', '계정 접근 기록 확인', '변경된 설정과 피해 데이터 확인', '사용자 안내와 보고'],
      why: '비밀번호를 바꾸기 전에 살아 있는 세션부터 끊어야 공격자가 계속 들어오지 못한다.' },
    { name: '웹셸 업로드', desc: '웹서버 업로드 폴더에서 낯선 스크립트 파일이 실행됐고, 외부 주소로 연결을 시도하고 있다.',
      steps: ['실행된 파일과 연결 내용 확인', '웹서버 외부 연결 차단', '웹셸 파일 격리와 증거 보존', '업로드 침입 경로 확인', '취약점 패치와 설정 수정', '전체 파일 무결성 점검과 보고'],
      why: '파일을 바로 지우면 침입 경로를 알 수 없다. 연결을 끊고 격리한 뒤 경로를 확인해야 같은 구멍이 다시 열리지 않는다.' },
    { name: '데이터 유출 의심', desc: '내부 DB 서버에서 처음 보는 외부 주소로 대량 전송이 시작됐고, 아직 전송이 끝나지 않았다.',
      steps: ['대량 전송 탐지 내용 확인', '외부 전송 즉시 차단', '유출된 데이터 범위 파악', '관련 계정과 서버 격리', '로그와 증거 보존', '신고·보고와 재발 방지 조치'],
      why: '전송이 진행 중일 때는 범위 파악보다 차단이 먼저다. 피해 규모는 얼마나 빨리 끊느냐로 갈린다.' }
  ];
  var iI = 0, iScore = 0, iTries = 2, iFails = 0, iOrder = [], iLocked = false, iDragFrom = null;
  function incidentGrade() { return iScore >= 130 ? 'S' : iScore >= 100 ? 'A' : iScore >= 70 ? 'B' : iScore >= 40 ? 'C' : '-'; }
  function incidentUrgency() { setUrgency(Math.min(0.1 + iI / incidentRounds.length * 0.4 + (2 - iTries) * 0.18 + iFails * 0.1, 1)); }
  function incidentShow(msg) {
    el('incident-score').textContent = iScore;
    el('incident-round').textContent = Math.min(iI + 1, incidentRounds.length) + '/' + incidentRounds.length;
    el('incident-tries').textContent = iTries;
    el('incident-grade').textContent = incidentGrade();
    if (msg !== undefined) el('incident-msg').textContent = msg;
  }
  function incidentRender(marks) {
    var list = el('incident-list');
    list.innerHTML = '';
    iOrder.forEach(function (step, idx) {
      var item = document.createElement('div');
      item.className = 'incident-item' + (marks ? (marks[idx] ? ' correct' : ' wrong') : '');
      item.draggable = !iLocked;
      var num = document.createElement('div'); num.className = 'incident-num'; num.textContent = idx + 1;
      var text = document.createElement('div'); text.textContent = step;
      var move = document.createElement('div'); move.className = 'incident-move';
      var up = document.createElement('button'); up.type = 'button'; up.textContent = '↑'; up.setAttribute('aria-label', '위로 이동'); up.disabled = iLocked || idx === 0;
      var down = document.createElement('button'); down.type = 'button'; down.textContent = '↓'; down.setAttribute('aria-label', '아래로 이동'); down.disabled = iLocked || idx === iOrder.length - 1;
      up.addEventListener('click', function () { incidentMove(idx, idx - 1); });
      down.addEventListener('click', function () { incidentMove(idx, idx + 1); });
      move.appendChild(up); move.appendChild(down);
      item.appendChild(num); item.appendChild(text); item.appendChild(move);
      item.addEventListener('dragstart', function (e) {
        if (iLocked) return;
        iDragFrom = idx;
        item.classList.add('dragging');
        if (e.dataTransfer) { e.dataTransfer.effectAllowed = 'move'; e.dataTransfer.setData('text/plain', String(idx)); }
      });
      item.addEventListener('dragend', function () { item.classList.remove('dragging'); iDragFrom = null; });
      item.addEventListener('dragover', function (e) { if (!iLocked) e.preventDefault(); });
      item.addEventListener('drop', function (e) {
        e.preventDefault();
        if (iLocked || iDragFrom === null || iDragFrom === idx) return;
        var moved = iOrder.splice(iDragFrom, 1)[0];
        iOrder.splice(idx, 0, moved);
        iDragFrom = null;
        incidentRender(null);
      });
      list.appendChild(item);
    });
  }
  function incidentMove(from, to) {
    if (iLocked || to < 0 || to >= iOrder.length) return;
    var moved = iOrder.splice(from, 1)[0];
    iOrder.splice(to, 0, moved);
    incidentRender(null);
  }
  function incidentRound() {
    iLocked = false; iTries = 2;
    var round = incidentRounds[iI];
    do {
      iOrder = round.steps.slice().sort(function () { return Math.random() - 0.5; });
    } while (iOrder.join('|') === round.steps.join('|'));
    el('incident-situation').textContent = '상황 ' + (iI + 1) + ' · ' + round.name + '\n' + round.desc;
    el('incident-submit').disabled = false;
    el('incident-next').classList.remove('show');
    incidentRender(null);
    incidentUrgency();
    incidentShow('대응 단계를 올바른 순서로 배열한 뒤 제출해라. 제출은 두 번까지 가능하다.');
  }
  function incidentSubmit() {
    if (!playing || current !== 'incident' || iLocked || iI >= incidentRounds.length) return;
    var round = incidentRounds[iI];
    var marks = iOrder.map(function (step, idx) { return step === round.steps[idx]; });
    var correct = marks.filter(Boolean).length;
    iTries--;
    if (correct === round.steps.length) {
      iLocked = true;
      var gain = iTries === 1 ? 40 : 25;
      iScore += gain;
      el('incident-submit').disabled = true;
      incidentRender(marks);
      incidentShow('순서가 맞다. +' + gain + '점. ' + round.why);
      var next = el('incident-next');
      next.textContent = iI >= incidentRounds.length - 1 ? '결과 보기' : '다음 상황';
      next.classList.add('show');
    } else if (iTries > 0) {
      incidentRender(marks);
      incidentShow(correct + '개 위치가 맞다. 빨간 카드의 순서를 다시 생각해봐라. 제출 기회가 한 번 남았다.');
    } else {
      iLocked = true; iFails++;
      var partial = correct * 5;
      iScore += partial;
      el('incident-submit').disabled = true;
      iOrder = round.steps.slice();
      incidentRender(round.steps.map(function () { return true; }));
      incidentShow('제출 기회를 다 썼다. 맞은 위치 ' + correct + '개로 +' + partial + '점. 위가 올바른 순서다. ' + round.why);
      var nextBtn = el('incident-next');
      nextBtn.textContent = iI >= incidentRounds.length - 1 ? '결과 보기' : '다음 상황';
      nextBtn.classList.add('show');
    }
    incidentUrgency();
  }
  function incidentNext() {
    el('incident-next').classList.remove('show');
    iI++;
    if (iI >= incidentRounds.length) {
      iLocked = true; setUrgency(0);
      el('incident-situation').textContent = '대응 종료.\n최종 점수 ' + iScore + '점 · 등급 ' + incidentGrade() + ' · 순서를 놓친 상황 ' + iFails + '개\n' + (iFails === 0 ? '모든 상황에서 순서를 잡았다. 침착한 대응이다.' : '격리와 증거 보존 중 무엇이 먼저인지 상황별로 다시 보자.');
      el('incident-list').innerHTML = '';
      el('incident-submit').disabled = true;
      incidentShow('');
    } else {
      incidentRound();
    }
  }
  function incidentRestart() {
    iI = 0; iScore = 0; iFails = 0; iLocked = false;
    incidentRound();
  }
  el('incident-submit').addEventListener('click', incidentSubmit);
  el('incident-next').addEventListener('click', function () { if (iLocked) incidentNext(); });
  el('incident-restart').addEventListener('click', incidentRestart);

  /* ===== 게임 6: 비밀번호 버티기 (슬라이더 균형) ===== */
  var pwCharsets = [
    { name: '숫자만', size: 10 },
    { name: '소문자', size: 26 },
    { name: '대소문자', size: 52 },
    { name: '대소문자+숫자', size: 62 },
    { name: '대소문자+숫자+기호', size: 94 }
  ];
  var pwRounds = [
    { name: '온라인 로그인 시도', rate: 100, rateText: '초당 100회', targetYears: 1, burdenLimit: 65,
      desc: '로그인 화면에서 계속 비밀번호를 넣어보는 공격이다. 속도 제한이 걸려 있어 느리다.',
      why: '온라인 공격은 속도 제한과 MFA가 같이 있으면 짧은 비밀번호도 오래 버틴다.' },
    { name: '오프라인 해시 공격', rate: 10000, rateText: '초당 1만 회', targetYears: 10, burdenLimit: 60,
      desc: '유출된 비밀번호 해시를 가져가 자기 컴퓨터에서 대조하는 공격이다. 느린 해시를 쓴 경우다.',
      why: '해시를 느리게 만드는 저장 방식이 공격 속도를 크게 낮춘다.' },
    { name: '빠른 해시 + GPU', rate: 10000000000, rateText: '초당 100억 회', targetYears: 10, burdenLimit: 60,
      desc: '빠른 해시로 저장된 비밀번호를 GPU로 대조한다. 문자 종류보다 길이가 더 크게 작용한다.',
      why: '길이를 한 자 늘리는 효과가 기호를 섞는 것보다 큰 경우가 많다.' },
    { name: 'GPU 클러스터', rate: 1000000000000, rateText: '초당 1조 회', targetYears: 100, burdenLimit: 55,
      desc: '여러 GPU를 묶어 동시에 대조한다. 외우기 쉬운 범위 안에서 길이를 확보해야 한다.',
      why: '짧고 복잡한 비밀번호보다 길고 단순한 문장형 비밀번호가 버티기 쉽다.' },
    { name: '대규모 클러스터', rate: 100000000000000, rateText: '초당 100조 회', targetYears: 1000, burdenLimit: 55,
      desc: '공격 장비 규모가 더 커졌다. 복잡하게 만드는 대신 길게 가는 쪽이 유리한지 확인해봐라.',
      why: '외우기 어려움 제한 안에서는 길이를 늘리는 쪽이 가장 싸게 강해진다.' }
  ];
  var wI = 0, wScore = 0, wFails = 0, wRoundFails = 0, wLocked = false;
  function pwGrade() { return wScore >= 150 ? 'S' : wScore >= 120 ? 'A' : wScore >= 85 ? 'B' : wScore >= 50 ? 'C' : '-'; }
  function pwUrgency() { setUrgency(Math.min(0.1 + wI / pwRounds.length * 0.45 + wRoundFails * 0.15, 1)); }
  function pwValues() {
    var length = Number(el('pw-length').value);
    var level = Number(el('pw-charset').value);
    var charset = pwCharsets[level - 1];
    var round = pwRounds[wI];
    var log10Seconds = length * Math.log10(charset.size) - Math.log10(2) - Math.log10(round.rate);
    var years = Math.pow(10, log10Seconds) / 31557600;
    var burden = Math.round((length - 6) * 3 + (level - 1) * 12);
    return { length: length, level: level, charset: charset, years: years, log10Years: log10Seconds - Math.log10(31557600), burden: burden };
  }
  function pwFormatYears(years) {
    if (years < 1 / 365) return '하루도 못 버팀';
    if (years < 1) return '약 ' + Math.max(1, Math.round(years * 365)) + '일';
    if (years < 10000) return '약 ' + Math.round(years).toLocaleString('ko-KR') + '년';
    if (years < 100000000) return '약 ' + Math.round(years / 10000).toLocaleString('ko-KR') + '만 년';
    return '약 ' + Math.round(years / 100000000).toLocaleString('ko-KR') + '억 년 이상';
  }
  function pwShow(msg) {
    el('pw-score').textContent = wScore;
    el('pw-round').textContent = Math.min(wI + 1, pwRounds.length) + '/' + pwRounds.length;
    el('pw-tries').textContent = wFails;
    el('pw-grade').textContent = pwGrade();
    if (msg !== undefined) el('pw-msg').textContent = msg;
  }
  function pwUpdate() {
    if (wI >= pwRounds.length) return;
    var v = pwValues();
    var round = pwRounds[wI];
    el('pw-length-value').textContent = v.length + '자';
    el('pw-charset-value').textContent = v.charset.name;
    el('pw-crack').textContent = pwFormatYears(v.years);
    el('pw-target').textContent = '목표 ' + round.targetYears.toLocaleString('ko-KR') + '년 이상' + (v.years >= round.targetYears ? ' · 달성' : ' · 아직 부족');
    var strengthPct = Math.max(0, Math.min(100, (v.log10Years + 2) / (Math.log10(round.targetYears) + 4) * 100));
    el('pw-strength-bar').style.width = strengthPct + '%';
    el('pw-strength-bar').style.background = v.years >= round.targetYears ? '#2ecc71' : '#6ea8fe';
    el('pw-burden').textContent = v.burden + ' / 100';
    el('pw-burden-note').textContent = '제한 ' + round.burdenLimit + ' 이하' + (v.burden <= round.burdenLimit ? ' · 외울 만함' : ' · 너무 어려움');
    el('pw-burden-bar').style.width = Math.min(100, v.burden) + '%';
    el('pw-burden-bar').style.background = v.burden <= round.burdenLimit ? '#f39c12' : '#e74c3c';
    el('pw-burden-limit').style.left = round.burdenLimit + '%';
  }
  function pwRound() {
    wLocked = false; wRoundFails = 0;
    var round = pwRounds[wI];
    el('pw-attack').textContent = '라운드 ' + (wI + 1) + ' · ' + round.name + ' (' + round.rateText + ')\n' + round.desc + '\n목표: ' + round.targetYears.toLocaleString('ko-KR') + '년 이상 버티기 · 외우기 어려움 ' + round.burdenLimit + ' 이하';
    el('pw-length').value = 8;
    el('pw-charset').value = 2;
    el('pw-length').disabled = false;
    el('pw-charset').disabled = false;
    el('pw-submit').disabled = false;
    el('pw-next').classList.remove('show');
    pwUpdate();
    pwUrgency();
    pwShow('슬라이더를 조절해 목표 시간과 외우기 어려움 제한을 동시에 맞춰라.');
  }
  function pwSubmit() {
    if (!playing || current !== 'password' || wLocked || wI >= pwRounds.length) return;
    var v = pwValues();
    var round = pwRounds[wI];
    var strongEnough = v.years >= round.targetYears;
    var memorableEnough = v.burden <= round.burdenLimit;
    if (strongEnough && memorableEnough) {
      wLocked = true;
      var gain = Math.max(15, 30 + Math.round((round.burdenLimit - v.burden) / 3) - wRoundFails * 5);
      wScore += gain;
      el('pw-length').disabled = true;
      el('pw-charset').disabled = true;
      el('pw-submit').disabled = true;
      pwShow('버텼다. +' + gain + '점. 길이 ' + v.length + '자, ' + v.charset.name + ' 조건으로 ' + pwFormatYears(v.years) + ' 버티고 외우기 어려움은 ' + v.burden + '이다. ' + round.why);
      var next = el('pw-next');
      next.textContent = wI >= pwRounds.length - 1 ? '결과 보기' : '다음 공격';
      next.classList.add('show');
    } else {
      wFails++; wRoundFails++;
      var reasons = [];
      if (!strongEnough) reasons.push('깨는 시간이 목표보다 짧다. 길이를 늘려봐라');
      if (!memorableEnough) reasons.push('외우기 어려움이 제한을 넘었다. 문자 종류를 줄이고 길이를 늘리는 쪽이 나을 수 있다');
      pwShow('아직이다. ' + reasons.join('. ') + '.');
    }
    pwUpdate();
    pwUrgency();
  }
  function pwNext() {
    el('pw-next').classList.remove('show');
    wI++;
    if (wI >= pwRounds.length) {
      wLocked = true; setUrgency(0);
      el('pw-attack').textContent = '버티기 종료.\n최종 점수 ' + wScore + '점 · 등급 ' + pwGrade() + ' · 실패 ' + wFails + '회\n' + (wFails === 0 ? '한 번도 흔들리지 않았다. 길이와 외우기 쉬움의 균형이 좋다.' : '복잡하게 만드는 것보다 길게 만드는 쪽이 싸게 강해진다는 점을 기억하자.');
      el('pw-length').disabled = true;
      el('pw-charset').disabled = true;
      el('pw-submit').disabled = true;
      pwShow('');
    } else {
      pwRound();
    }
  }
  function passwordRestart() {
    wI = 0; wScore = 0; wFails = 0; wRoundFails = 0; wLocked = false;
    pwRound();
  }
  el('pw-length').addEventListener('input', pwUpdate);
  el('pw-charset').addEventListener('input', pwUpdate);
  el('pw-submit').addEventListener('click', pwSubmit);
  el('pw-next').addEventListener('click', function () { if (wLocked) pwNext(); });
  el('pw-restart').addEventListener('click', passwordRestart);


})();
</script>
