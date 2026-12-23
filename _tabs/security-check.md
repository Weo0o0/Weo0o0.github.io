---
title: 보안 점검
icon: fas fa-clipboard-check
permalink: /security-check/
order: 7
---

스스로 체크해보는 보안 점검 목록이다. 체크한 내용은 서버로 보내지 않고, 이 브라우저 안에만 저장된다.

<style>
.sc-wrap{margin:18px 0}
.sc-summary{border:1px solid var(--main-border-color,#d9d9d9);border-radius:16px;padding:18px 20px;margin-bottom:14px}
.sc-summary-top{display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap}
.sc-score{font-size:1.6em;font-weight:800;line-height:1.2}
.sc-grade{display:inline-block;padding:4px 12px;border-radius:999px;background:#123524;color:#7dffb0;font-weight:800}
.sc-bar{height:12px;border-radius:999px;background:rgba(127,127,127,.25);overflow:hidden;margin:14px 0 8px}
.sc-bar-fill{height:100%;width:0;background:#1e7a46;border-radius:999px;transition:width .25s ease}
.sc-done{margin:8px 0 0;font-weight:700}
.sc-actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}
.sc-actions button{padding:10px 16px;border-radius:10px;border:0;background:#1e7a46;color:#fff;font-weight:700;cursor:pointer}
.sc-actions button.secondary{background:rgba(127,127,127,.25);color:inherit}
.sc-cat{border:1px solid var(--main-border-color,#d9d9d9);border-radius:16px;padding:16px 20px;margin-bottom:14px}
.sc-cat-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:8px}
.sc-cat-head h3{margin:0;font-size:1.15em}
.sc-cat-score{font-size:.9em;opacity:.8;white-space:nowrap}
.sc-item{display:grid;grid-template-columns:24px minmax(0,1fr);column-gap:12px;align-items:start;padding:10px 0;border-top:1px solid rgba(127,127,127,.2);cursor:pointer}
.sc-item:first-of-type{border-top:0}
.sc-item input{width:18px;height:18px;margin-top:3px;cursor:pointer}
.sc-item-title{font-weight:700;line-height:1.45}
.sc-item-desc{opacity:.82;line-height:1.55;margin-top:2px}
.sc-item.checked .sc-item-title{text-decoration:line-through;opacity:.65}
@media (max-width:640px){.sc-summary,.sc-cat{padding:14px 16px}.sc-actions button{flex:1}}
</style>

<div class="sc-wrap" id="security-check">
  <div class="sc-summary">
    <div class="sc-summary-top">
      <div class="sc-score"><span id="sc-count">0</span>/20 · <span id="sc-percent">0</span>점</div>
      <span class="sc-grade" id="sc-grade">등급 C</span>
    </div>
    <div class="sc-bar"><div class="sc-bar-fill" id="sc-bar-fill"></div></div>
    <p class="sc-done" id="sc-done" hidden>20개 항목을 모두 체크했다. 가끔 다시 열어보면 된다.</p>
    <div class="sc-actions">
      <button type="button" id="sc-copy">결과 복사</button>
      <button type="button" class="secondary" id="sc-reset">초기화</button>
    </div>
    <p id="sc-copy-msg" aria-live="polite"></p>
  </div>
  <div id="sc-list"></div>
</div>

<script>
(function () {
  var categories = [
    { name: '계정', items: [
      ['비밀번호 재사용 안 함', '한 곳이 털려도 다른 계정으로 번지는 것을 막는다.'],
      ['2단계 인증 켬', '비밀번호가 새어도 로그인 한 번 더 막는다.'],
      ['복구 이메일/전화 최신', '계정을 잃었을 때 되찾을 길이 열려 있어야 한다.'],
      ['로그인 알림 켬', '모르는 로그인을 빨리 알아챌 수 있다.'],
      ['안 쓰는 계정 정리', '잊고 있던 계정이 공격 통로가 되는 것을 줄인다.']
    ]},
    { name: '기기', items: [
      ['화면 잠금', '자리를 비운 사이 기기를 열어보는 것을 막는다.'],
      ['OS/브라우저 자동 업데이트', '알려진 취약점이 패치된 상태로 유지된다.'],
      ['공용 PC 로그인 후 로그아웃', '다음 사람이 내 계정에 들어가는 것을 막는다.'],
      ['백업', '기기가 고장 나거나 파일이 잠겨도 되돌릴 수 있다.'],
      ['출처 모르는 파일 실행 안 함', '악성 파일이 들어오는 흔한 길을 끊는다.']
    ]},
    { name: '웹사이트 공개 전', items: [
      ['개인정보처리방침', '어떤 도구가 방문 정보를 수집하는지 방문자에게 알린다.'],
      ['API 키/비밀 노출 없음', '공개된 키는 누구나 가져다 쓸 수 있다.'],
      ['.env가 gitignore에 있음', '비밀 값을 실수로 커밋하는 것을 막는다.'],
      ['HTTPS 적용', '오가는 내용이 중간에서 읽히거나 바뀌는 것을 막는다.'],
      ['관리자 페이지 접근 제한', '관리 화면이 아무에게나 열려 있지 않게 한다.']
    ]},
    { name: '개발/운영', items: [
      ['의존성 업데이트', '라이브러리의 알려진 취약점을 방치하지 않는다.'],
      ['로그에 민감정보 안 남김', '로그가 새어도 비밀번호나 토큰이 같이 새지 않게 한다.'],
      ['권한 최소 부여', '계정이 털려도 닿을 수 있는 범위를 줄인다.'],
      ['백업 복원 테스트', '백업이 실제로 복원되는지 확인해야 백업이다.'],
      ['탐지 알림 받을 곳 정함', '이상 신호를 알아챌 사람이 있어야 대응이 시작된다.']
    ]}
  ];
  var KEY = 'weo0o0-security-check-v1';
  var state = {};
  try { state = JSON.parse(localStorage.getItem(KEY) || '{}'); } catch (e) { state = {}; }

  var list = document.getElementById('sc-list');
  var boxes = [];

  categories.forEach(function (cat, ci) {
    var section = document.createElement('section');
    section.className = 'sc-cat';
    var head = document.createElement('div');
    head.className = 'sc-cat-head';
    var h = document.createElement('h3');
    h.textContent = cat.name;
    var score = document.createElement('span');
    score.className = 'sc-cat-score';
    score.id = 'sc-cat-score-' + ci;
    head.appendChild(h);
    head.appendChild(score);
    section.appendChild(head);

    cat.items.forEach(function (item, ii) {
      var id = ci + '-' + ii;
      var label = document.createElement('label');
      label.className = 'sc-item';
      var input = document.createElement('input');
      input.type = 'checkbox';
      input.checked = !!state[id];
      input.dataset.id = id;
      input.dataset.title = item[0];
      input.dataset.category = cat.name;
      var text = document.createElement('span');
      var title = document.createElement('span');
      title.className = 'sc-item-title';
      title.textContent = item[0];
      var desc = document.createElement('span');
      desc.className = 'sc-item-desc';
      desc.textContent = item[1];
      text.appendChild(title);
      text.appendChild(document.createElement('br'));
      text.appendChild(desc);
      label.appendChild(input);
      label.appendChild(text);
      section.appendChild(label);
      boxes.push(input);
      input.addEventListener('change', function () {
        state[id] = input.checked;
        try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {}
        render();
      });
    });
    list.appendChild(section);
  });

  function gradeFor(percent) {
    if (percent >= 90) return 'S';
    if (percent >= 70) return 'A';
    if (percent >= 45) return 'B';
    return 'C';
  }

  function render() {
    var done = 0;
    var perCat = categories.map(function () { return 0; });
    boxes.forEach(function (box) {
      box.closest('.sc-item').classList.toggle('checked', box.checked);
      if (box.checked) {
        done += 1;
        perCat[Number(box.dataset.id.split('-')[0])] += 1;
      }
    });
    var percent = Math.round(done / boxes.length * 100);
    document.getElementById('sc-count').textContent = done;
    document.getElementById('sc-percent').textContent = percent;
    document.getElementById('sc-grade').textContent = '등급 ' + gradeFor(percent);
    document.getElementById('sc-bar-fill').style.width = percent + '%';
    document.getElementById('sc-done').hidden = done !== boxes.length;
    perCat.forEach(function (n, i) {
      document.getElementById('sc-cat-score-' + i).textContent = n + '/5';
    });
    return { done: done, percent: percent };
  }

  document.getElementById('sc-reset').addEventListener('click', function () {
    state = {};
    boxes.forEach(function (box) { box.checked = false; });
    try { localStorage.removeItem(KEY); } catch (e) {}
    document.getElementById('sc-copy-msg').textContent = '';
    render();
  });

  document.getElementById('sc-copy').addEventListener('click', function () {
    var r = render();
    var lines = ['보안 점검 결과: ' + r.done + '/20 (' + r.percent + '점, 등급 ' + gradeFor(r.percent) + ')'];
    var left = boxes.filter(function (box) { return !box.checked; });
    if (left.length) {
      lines.push('', '아직 안 된 항목:');
      left.forEach(function (box) {
        lines.push('- [' + box.dataset.category + '] ' + box.dataset.title);
      });
    } else {
      lines.push('', '모든 항목 완료.');
    }
    var text = lines.join('\n');
    var msg = document.getElementById('sc-copy-msg');
    function fallback() {
      var ta = document.createElement('textarea');
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); msg.textContent = '결과를 복사했다.'; }
      catch (e) { msg.textContent = '복사가 안 됐다. 브라우저 권한을 확인해달라.'; }
      document.body.removeChild(ta);
    }
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(function () {
        msg.textContent = '결과를 복사했다.';
      }, fallback);
    } else {
      fallback();
    }
  });

  render();
})();
</script>
