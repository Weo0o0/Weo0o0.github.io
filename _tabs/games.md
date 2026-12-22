---
title: 미니게임
icon: fas fa-gamepad
order: 6
---

보안 관제를 소재로 한 미니게임 모음이다. 게임은 하나씩 추가된다.

<style>
#soc-game{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;color:#d7ffe0;background:#0b1410;border:1px solid #1f3d2a;border-radius:16px;padding:18px;margin:16px 0}
#soc-game .hud{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px}
#soc-game .stat{border:1px solid #1f3d2a;border-radius:10px;padding:10px;background:#0e1d14;text-align:center}
#soc-game .stat b{display:block;font-size:1.35em}
#soc-game .stat span{opacity:.7;font-size:.8em}
#soc-game .main{display:grid;grid-template-columns:1.6fr 1fr;gap:12px}
#soc-game .alert{border:1px solid #2a5a3c;border-radius:12px;padding:16px;background:#0e1d14;min-height:150px;white-space:pre-line;line-height:1.6}
#soc-game .sev{display:inline-block;padding:2px 8px;border-radius:999px;font-size:.8em;font-weight:700;margin-bottom:8px}
#soc-game .feed{border:1px solid #1f3d2a;border-radius:12px;padding:12px;background:#091109;min-height:150px;font-size:.82em;line-height:1.7;overflow:hidden;opacity:.9}
#soc-game .bar{height:8px;border-radius:999px;background:#12291a;margin:12px 0;overflow:hidden}
#soc-game .bar i{display:block;height:100%;background:#2ecc71;width:100%;transition:width .2s linear}
#soc-game .btns{display:grid;grid-template-columns:1fr 1fr auto;gap:8px}
#soc-game button{padding:14px;border-radius:10px;border:0;font-weight:700;cursor:pointer;font-size:1em}
#soc-block{background:#c0392b;color:#fff}
#soc-pass{background:#1e7a46;color:#fff}
#soc-restart{background:transparent;color:#d7ffe0;border:1px solid #1f3d2a}
#soc-msg{margin-top:12px;min-height:1.4em}
@media(max-width:640px){#soc-game .main{grid-template-columns:1fr}#soc-game .hud{grid-template-columns:repeat(2,1fr)}}
</style>

## 1. SOC 야간 근무

알림이 진짜 공격이면 **차단**, 정상이면 **통과**를 눌러라. 제한 시간 안에 판정하지 못하면 놓친 것으로 처리된다. 연속으로 맞히면 콤보 보너스가 붙는다.

<div id="soc-game">
  <div class="hud">
    <div class="stat"><b id="soc-score">0</b><span>점수</span></div>
    <div class="stat"><b id="soc-combo">x0</b><span>콤보</span></div>
    <div class="stat"><b id="soc-left">12</b><span>남은 알림</span></div>
    <div class="stat"><b id="soc-grade">-</b><span>등급</span></div>
  </div>
  <div class="main">
    <div class="alert" id="soc-alert"></div>
    <div class="feed" id="soc-feed"></div>
  </div>
  <div class="bar"><i id="soc-timer"></i></div>
  <div class="btns">
    <button type="button" id="soc-block">차단 (공격)</button>
    <button type="button" id="soc-pass">통과 (정상)</button>
    <button type="button" id="soc-restart">다시 근무</button>
  </div>
  <div id="soc-msg"></div>
</div>

<script>
(function () {
  var cases = [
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
  var i = 0, score = 0, combo = 0, order = [], timer = null, remain = 100;
  var el = function (id) { return document.getElementById(id); };
  function grade() { return score >= 180 ? 'S' : score >= 130 ? 'A' : score >= 80 ? 'B' : score >= 40 ? 'C' : '-'; }
  function feed() {
    var lines = [];
    for (var k = 0; k < 7; k++) lines.push(feedLines[Math.floor(Math.random() * feedLines.length)]);
    el('soc-feed').textContent = lines.join('\n');
  }
  function show(msg) {
    el('soc-score').textContent = score;
    el('soc-combo').textContent = 'x' + combo;
    el('soc-left').textContent = order.length - i;
    el('soc-grade').textContent = grade();
    if (i < order.length) {
      var c = cases[order[i]];
      var color = c.sev === 'SEV1' ? '#c0392b' : c.sev === 'SEV2' ? '#e67e22' : c.sev === 'SEV3' ? '#f1c40f' : '#1e7a46';
      el('soc-alert').innerHTML = '<span class="sev" style="background:' + color + ';color:#fff">' + c.sev + '</span>\n' + c.t;
    } else {
      el('soc-alert').textContent = '근무 종료.\n최종 점수 ' + score + '점 · 등급 ' + grade() + '\n' + (score >= 130 ? '오늘 밤은 무사했다.' : score >= 80 ? '몇 개 놓쳤지만 버텼다.' : '공격이 몇 개 지나갔다. 다시 근무해보자.');
    }
    el('soc-msg').textContent = msg || '';
    feed();
  }
  function startTimer() {
    clearInterval(timer); remain = 100;
    el('soc-timer').style.width = '100%';
    if (i >= order.length) return;
    timer = setInterval(function () {
      remain -= 2;
      el('soc-timer').style.width = Math.max(remain, 0) + '%';
      if (remain <= 0) { clearInterval(timer); combo = 0; score -= 10; i++; show('시간 초과. 알림을 놓쳤다.'); startTimer(); }
    }, 100);
  }
  function judge(block) {
    if (i >= order.length) return;
    clearInterval(timer);
    var c = cases[order[i]];
    var ok = block === c.atk;
    if (ok) { combo++; score += 15 + Math.min(combo - 1, 5) * 2; } else { combo = 0; score -= 10; }
    i++;
    show((ok ? '정답. ' : '오답. ') + c.why);
    startTimer();
  }
  function restart() {
    order = cases.map(function (_, k) { return k; }).sort(function () { return Math.random() - 0.5; });
    i = 0; score = 0; combo = 0;
    show('근무 시작. 알림을 판정해줘.');
    startTimer();
  }
  el('soc-block').addEventListener('click', function () { judge(true); });
  el('soc-pass').addEventListener('click', function () { judge(false); });
  el('soc-restart').addEventListener('click', restart);
  restart();
})();
</script>

## 2. 탐지 룰 깨기

이번엔 공격자 쪽이다. 탐지 룰이 무엇을 잡는지 보고, 룰에 걸리지 않는 변형을 골라라. 라운드마다 시도 기회는 2번, 한 번에 뚫으면 보너스가 붙는다.

<style>
#rule-game{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;color:#ffe9d7;background:#140f0b;border:1px solid #3d2a1f;border-radius:16px;padding:18px;margin:16px 0}
#rule-game .hud{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px}
#rule-game .stat{border:1px solid #3d2a1f;border-radius:10px;padding:10px;background:#1d140e;text-align:center}
#rule-game .stat b{display:block;font-size:1.35em}
#rule-game .stat span{opacity:.7;font-size:.8em}
#rule-game .rule{border:1px solid #5a3c2a;border-radius:12px;padding:16px;background:#1d140e;min-height:110px;white-space:pre-line;line-height:1.6;margin-bottom:12px}
#rule-game .opts{display:grid;grid-template-columns:1fr 1fr;gap:8px}
#rule-game .opts button{padding:14px;border-radius:10px;border:1px solid #5a3c2a;background:#241a12;color:#ffe9d7;cursor:pointer;text-align:left;font-family:inherit;line-height:1.5}
#rule-game .opts button:hover{background:#2e2117}
#rule-game .opts button:disabled{opacity:.45;cursor:default}
#rule-msg{margin-top:12px;min-height:1.4em}
#rule-restart{margin-top:10px;padding:10px 16px;border-radius:10px;border:1px solid #3d2a1f;background:transparent;color:#ffe9d7;cursor:pointer;font-weight:700}
@media(max-width:640px){#rule-game .opts{grid-template-columns:1fr}#rule-game .hud{grid-template-columns:repeat(2,1fr)}}
</style>

<div id="rule-game">
  <div class="hud">
    <div class="stat"><b id="rule-score">0</b><span>점수</span></div>
    <div class="stat"><b id="rule-round">1/6</b><span>라운드</span></div>
    <div class="stat"><b id="rule-try">2</b><span>남은 시도</span></div>
    <div class="stat"><b id="rule-grade">-</b><span>등급</span></div>
  </div>
  <div class="rule" id="rule-desc"></div>
  <div class="opts" id="rule-opts"></div>
  <div id="rule-msg"></div>
  <button type="button" id="rule-restart">다시 공격</button>
</div>

<script>
(function () {
  var rounds = [
    { rule: '탐지 룰: 요청 본문에 "UNION SELECT" 문자열이 있으면 차단한다. (대소문자 구분)', opts: [
      { t: "' UNION SELECT password FROM users --", ok: false, why: '룰 문자열과 정확히 일치해서 차단됐다' },
      { t: "' union select password from users --", ok: true, why: '대소문자를 구분하는 룰이라 소문자로 우회됐다. 룰은 대소문자 무시로 고쳐야 한다' },
      { t: "' OR 1=1 --", ok: false, why: '다른 룰(항상 참 조건)에 걸렸다' },
      { t: '정상 로그인 요청', ok: false, why: '공격이 아니라서 목적을 달성하지 못했다' } ] },
    { rule: '탐지 룰: 1분 안에 로그인 실패 10회를 넘으면 IP를 차단한다.', opts: [
      { t: '같은 IP로 1분에 100회 시도', ok: false, why: '임계값을 넘겨 차단됐다' },
      { t: '여러 IP로 나눠 천천히 시도', ok: true, why: 'IP 기준 임계값만으로는 분산 시도를 못 잡는다. 계정 기준 탐지가 같이 필요하다' },
      { t: '비밀번호를 한 번에 맞히기', ok: false, why: '비밀번호를 모르니 불가능하다' },
      { t: '로그인 페이지를 새로고침 반복', ok: false, why: '실패 기록이 쌓이지 않아 목적을 달성하지 못했다' } ] },
    { rule: '탐지 룰: URL에 "../"가 포함되면 차단한다.', opts: [
      { t: '/download?file=../../etc/passwd', ok: false, why: '룰 문자열이 그대로 들어 있어 차단됐다' },
      { t: '/download?file=..%2f..%2fetc%2fpasswd', ok: true, why: 'URL 인코딩을 디코딩한 뒤 검사하지 않으면 우회된다' },
      { t: '/download?file=report.pdf', ok: false, why: '정상 파일이라 목적을 달성하지 못했다' },
      { t: '/admin 페이지 직접 접속', ok: false, why: '인증 룰에 걸렸다' } ] },
    { rule: '탐지 룰: 관리자 페이지 접속은 사내 IP에서만 허용한다.', opts: [
      { t: '해외 IP에서 관리자 페이지 접속', ok: false, why: '허용 IP가 아니라 차단됐다' },
      { t: '탈취한 세션 쿠키로 일반 페이지 접속', ok: true, why: 'IP 룰은 세션 탈취를 못 잡는다. 세션 사용 맥락 탐지가 필요하다' },
      { t: '관리자 계정으로 로그인 시도 반복', ok: false, why: '실패 임계값 룰에 걸렸다' },
      { t: '일반 사용자 계정으로 접속', ok: false, why: '권한이 없어 목적을 달성하지 못했다' } ] },
    { rule: '탐지 룰: 파일 업로드 확장자가 exe, sh, php면 차단한다.', opts: [
      { t: 'shell.php 업로드', ok: false, why: '차단 확장자라 막혔다' },
      { t: 'shell.php.jpg 업로드 후 서버 설정 허점 노리기', ok: true, why: '확장자만 보는 룰은 이중 확장자와 실제 내용 검사를 놓친다' },
      { t: 'photo.jpg 업로드', ok: false, why: '정상 파일이라 목적을 달성하지 못했다' },
      { t: 'virus.exe 업로드', ok: false, why: '차단 확장자라 막혔다' } ] },
    { rule: '탐지 룰: 새벽 2~5시 접속은 전부 알림을 보낸다.', opts: [
      { t: '새벽 3시에 접속', ok: false, why: '알림이 가서 관제사가 확인했다' },
      { t: '업무 시간에 정상 업무처럼 천천히 접속', ok: true, why: '시간대 룰은 업무 시간 공격을 못 잡는다. 행위 기반 탐지가 필요하다' },
      { t: '새벽에 대량 다운로드', ok: false, why: '알림과 트래픽 룰에 같이 걸렸다' },
      { t: '접속하지 않기', ok: false, why: '목적을 달성하지 못했다' } ] }
  ];
  var i = 0, score = 0, tries = 2, locked = false;
  var el = function (id) { return document.getElementById(id); };
  function grade() { return score >= 110 ? 'S' : score >= 80 ? 'A' : score >= 50 ? 'B' : score >= 25 ? 'C' : '-'; }
  function show(msg) {
    el('rule-score').textContent = score;
    el('rule-round').textContent = Math.min(i + 1, rounds.length) + '/' + rounds.length;
    el('rule-try').textContent = tries;
    el('rule-grade').textContent = grade();
    el('rule-msg').textContent = msg || '';
    var box = el('rule-opts');
    box.innerHTML = '';
    if (i >= rounds.length) {
      el('rule-desc').textContent = '공격 종료.\n최종 점수 ' + score + '점 · 등급 ' + grade() + '\n룰은 만들었다고 끝이 아니다. 우회로 깨봐야 구멍이 보인다.';
      return;
    }
    el('rule-desc').textContent = rounds[i].rule;
    rounds[i].opts.forEach(function (o) {
      var b = document.createElement('button');
      b.type = 'button';
      b.textContent = o.t;
      b.addEventListener('click', function () { pick(o, b); });
      box.appendChild(b);
    });
  }
  function pick(o, btn) {
    if (locked || i >= rounds.length) return;
    if (o.ok) {
      score += tries === 2 ? 25 : 15;
      locked = true;
      show('우회 성공. ' + o.why);
      setTimeout(function () { i++; tries = 2; locked = false; show('다음 룰이다.'); }, 1600);
    } else {
      tries--;
      btn.disabled = true;
      if (tries <= 0) {
        locked = true;
        show('탐지됐다. ' + o.why + ' 이 라운드는 실패.');
        setTimeout(function () { i++; tries = 2; locked = false; show('다음 룰이다.'); }, 1600);
      } else {
        show('탐지됐다. ' + o.why + ' 기회가 한 번 남았다.');
        el('rule-try').textContent = tries;
      }
    }
  }
  el('rule-restart').addEventListener('click', function () { i = 0; score = 0; tries = 2; locked = false; show('다시 공격 시작.'); });
  show('룰을 보고 우회 방법을 골라라.');
})();
</script>

다음 게임은 준비되는 대로 이 페이지에 추가된다.
