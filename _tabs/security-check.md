---
title: 보안 점검
icon: fas fa-clipboard-check
permalink: /security-check/
order: 7
---

내 계정과 기기, 운영하는 사이트를 스스로 점검하는 목록이다. 계정·인증부터 운영·관제까지 여섯 분야로 나눠, 지금 상태를 하나씩 확인한다.

체크한 내용은 서버로 보내지 않고 이 브라우저에만 저장한다. 같은 브라우저로 다시 열면 체크한 상태가 그대로 남아 있다.

필수 항목은 2점, 권장 항목은 1점으로 계산한다. 필수 항목이 하나라도 비어 있으면 최고 등급을 받을 수 없으므로, 필수 항목부터 확인한다.

<style>
.sc-wrap{margin:22px 0;line-height:1.65}
.sc-summary{border:1px solid var(--main-border-color,#d9d9d9);border-radius:6px;padding:22px 24px;margin-bottom:18px}
.sc-summary-top{display:flex;justify-content:space-between;align-items:flex-start;gap:16px;flex-wrap:wrap}
.sc-score{font-size:1.55em;font-weight:600;line-height:1.35}
.sc-grade{display:inline-block;color:var(--text-muted-color,inherit);font-weight:600}
.sc-sub{opacity:.82;margin-top:6px;line-height:1.65}
.sc-bar{height:12px;border-radius:999px;background:rgba(127,127,127,.25);overflow:hidden;margin:18px 0 10px}
.sc-bar-fill{height:100%;width:0;background:var(--wn-accent,#6ea8fe);border-radius:999px;transition:width .25s ease}
.sc-done{margin:10px 0 0;font-weight:600;line-height:1.65}
.sc-filters{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}
.sc-filters button{padding:8px 12px;border-radius:6px;border:1px solid rgba(127,127,127,.45);background:transparent;color:inherit;font-weight:600;cursor:pointer}
.sc-filters button.active{background:var(--wn-accent,#6ea8fe);border-color:var(--wn-accent,#6ea8fe);color:var(--wn-btn-accent-text,#0f1115)}
.sc-actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px}
.sc-actions button{padding:8px 16px;border-radius:6px;border:0;background:var(--wn-accent,#6ea8fe);color:var(--wn-btn-accent-text,#0f1115);font-weight:600;cursor:pointer}
.sc-actions button.secondary{background:rgba(127,127,127,.25);color:inherit}
.sc-cat{border:1px solid var(--main-border-color,#d9d9d9);border-radius:6px;padding:20px 24px 8px;margin-bottom:18px}
.sc-cat-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:4px}
.sc-cat-head h3{margin:0;font-size:1.25em;line-height:1.4}
.sc-cat-intro{opacity:.82;line-height:1.65;margin:4px 0 10px}
.sc-cat-score{font-size:.9em;opacity:.8;white-space:nowrap;text-align:right;line-height:1.65;padding-top:3px}
.sc-item{display:grid;grid-template-columns:24px minmax(0,1fr);column-gap:12px;align-items:start;padding:14px 0;border-top:1px solid rgba(127,127,127,.2);cursor:pointer}
.sc-item-text{min-width:0}
.sc-item input{width:18px;height:18px;margin:4px 0 0 3px;cursor:pointer}
.sc-item-head{display:flex;align-items:center;gap:4px 8px;flex-wrap:wrap;line-height:1.5}
.sc-item-title{font-size:1.02em;font-weight:600}
.sc-tag{display:inline-block;font-size:.82em;font-weight:600;line-height:1.6;color:var(--wn-accent,#6ea8fe)}
.sc-item-desc{display:block;opacity:.82;line-height:1.7;margin-top:5px;max-width:46em}
.sc-item.checked .sc-item-title{text-decoration:line-through;opacity:.65}
.sc-empty{opacity:.82;line-height:1.65;margin:10px 0 14px}
@media (max-width:640px){.sc-summary{padding:18px 16px}.sc-cat{padding:18px 16px 6px}.sc-item{grid-template-columns:22px minmax(0,1fr);column-gap:10px;padding:13px 0}.sc-item input{margin-left:2px}.sc-actions button{flex:1}.sc-filters button{flex:1}}
</style>

<div class="sc-wrap" id="security-check">
  <div class="sc-summary">
    <div class="sc-summary-top">
      <div>
        <div class="sc-score">48개 중 <span id="sc-count">0</span>개 완료 · <span id="sc-percent">0</span>점</div>
        <div class="sc-sub" id="sc-essential">필수 0/28 완료</div>
      </div>
      <span class="sc-grade" id="sc-grade">등급 C</span>
    </div>
    <div class="sc-bar"><div class="sc-bar-fill" id="sc-bar-fill"></div></div>
    <p class="sc-done" id="sc-done" hidden>48개 항목을 모두 체크했다. 가끔 다시 열어 확인하면 된다.</p>
    <div class="sc-filters" role="group" aria-label="항목 필터">
      <button type="button" data-filter="all" class="active">전체</button>
      <button type="button" data-filter="essential">필수만</button>
      <button type="button" data-filter="left">아직 안 한 것만</button>
    </div>
    <div class="sc-actions">
      <button type="button" id="sc-copy">결과 복사하기</button>
      <button type="button" class="secondary" id="sc-reset">체크 모두 지우기</button>
    </div>
    <p id="sc-copy-msg" aria-live="polite"></p>
  </div>
  <noscript><p class="sc-empty">자바스크립트를 켜면 체크 목록이 나온다.</p></noscript>
  <div id="sc-list"></div>
</div>

<script>
(function () {
  var E = '필수';
  var R = '권장';
  var categories = [
    { name: '계정·인증', intro: '로그인이 뚫리는 길을 줄이는 항목이다.', items: [
      ['비밀번호 계정마다 다르게 쓰기', E, '한 곳에서 비밀번호가 새어도 다른 계정까지 열리지 않도록, 주요 계정 비밀번호가 서로 다른지 확인한다.'],
      ['비밀번호 관리자 쓰기', R, '길고 서로 다른 비밀번호를 외우지 않고 쓸 수 있도록, 브라우저 저장 기능이나 전용 앱 중 하나를 정해 쓴다.'],
      ['2단계 인증 켜기', E, '비밀번호가 새어도 로그인을 한 번 더 막을 수 있도록, 인증 앱이나 보안 키로 2단계 인증을 켜고 SMS는 차선으로 둔다.'],
      ['복구 코드 따로 보관하기', E, '휴대폰을 잃어도 계정을 되찾을 수 있도록, 복구 코드를 내려받아 오프라인이나 안전한 곳에 따로 둔다.'],
      ['복구 이메일과 전화번호 최신으로 유지하기', E, '옛 번호 때문에 계정을 되찾지 못하는 일이 없도록, 계정 설정에서 복구 이메일과 전화번호가 지금 쓰는 것인지 확인한다.'],
      ['새 기기 로그인 알림 켜기', R, '모르는 로그인을 빨리 알아챌 수 있도록, 새 기기 로그인 알림이 켜져 있는지 설정에서 확인한다.'],
      ['로그인된 기기 목록 확인하기', R, '잊은 기기에 로그인이 남아 있지 않도록, 로그인 기기 목록을 열어 모르는 기기를 로그아웃한다.'],
      ['안 쓰는 계정과 연결 앱 정리하기', R, '잊고 있던 계정과 연결 앱이 공격 통로가 되지 않도록, 최근 1년 동안 안 쓴 계정과 권한을 준 앱을 지운다.']
    ]},
    { name: '기기·브라우저', intro: '기기를 잃거나 악성 파일을 열었을 때 피해가 커지지 않게 하는 항목이다.', items: [
      ['화면 잠금 켜고 자동 잠금 시간 정하기', E, '자리를 비운 사이 다른 사람이 기기를 열지 못하도록, 자동 잠금이 몇 분 안에 걸리는지 설정에서 확인한다.'],
      ['운영체제 자동 업데이트 켜기', E, '알려진 취약점을 고친 상태로 유지할 수 있도록, 운영체제와 주요 앱의 자동 업데이트가 켜져 있는지 확인한다.'],
      ['브라우저 확장 프로그램 정리하기', R, '확장 프로그램은 페이지 내용을 볼 수 있으므로, 설치 목록을 열어 안 쓰는 것과 출처가 불분명한 것을 지운다.'],
      ['디스크 암호화 켜기', R, '기기를 잃어도 저장된 파일을 바로 읽지 못하도록, FileVault나 BitLocker 같은 디스크 암호화 기능이 켜져 있는지 확인한다.'],
      ['중요한 파일 두 곳에 백업하기', E, '기기가 고장 나거나 파일이 잠겨도 되돌릴 수 있도록, 중요한 파일이 기기 밖 한 곳 이상에 복사돼 있는지 확인한다.'],
      ['공용 PC 쓴 뒤 로그아웃하고 기록 지우기', R, '다음 사람이 내 계정과 파일에 닿지 않도록, 로그아웃하고 다운로드 폴더와 브라우저 기록을 지운다.'],
      ['출처 모르는 파일과 링크 먼저 확인하기', E, '악성 파일과 피싱이 들어오는 흔한 길이므로, 보낸 사람과 링크 주소를 먼저 보고 급하다는 문구에 바로 누르지 않는다.'],
      ['USB 자동 실행 끄기', R, 'USB를 꽂자마자 프로그램이 돌지 않도록 자동 실행 설정을 끄고, 모르는 USB는 열지 않는다.']
    ]},
    { name: '네트워크·이메일', intro: '연결된 네트워크와 메일로 들어오는 공격을 줄이는 항목이다.', items: [
      ['공유기 관리자 비밀번호 바꾸기', E, '기본 비밀번호는 누구나 찾아볼 수 있으므로, 공유기 관리 페이지에서 기본 계정 비밀번호를 바꿨는지 확인한다.'],
      ['Wi-Fi 암호화를 WPA2 이상으로 설정하기', E, '약한 암호화는 근처에서 쉽게 뚫릴 수 있으므로, 공유기 설정에서 WPA2나 WPA3로 돼 있는지 확인한다.'],
      ['공용 Wi-Fi에서 민감한 작업 피하기', R, '같은 네트워크에서 오가는 내용을 엿볼 수 있으므로, 은행이나 관리자 작업은 피하거나 VPN을 켠 뒤에 한다.'],
      ['이메일 발신자와 링크 주소 확인하기', E, '피싱 메일은 이름만 비슷하게 꾸미는 경우가 많으므로, 발신 주소의 도메인과 링크가 가리키는 실제 주소를 확인한다.'],
      ['첨부파일 확장자 확인하기', E, '문서로 위장한 실행 파일이 많으므로, 열기 전에 확장자가 exe, scr, js 같은 실행 형태인지 확인한다.'],
      ['스팸과 피싱 메일 신고하고 차단하기', R, '같은 메일이 반복해서 오지 않도록 메일 앱의 신고와 차단 기능을 쓰고, 메일 속 링크는 누르지 않는다.'],
      ['메일 자동 전달 규칙 확인하기', R, '계정이 털리면 메일을 몰래 전달하는 규칙이 심어질 수 있으므로, 메일 설정의 필터와 자동 전달 목록을 확인한다.'],
      ['도메인 메일에 SPF·DKIM·DMARC 설정하기', R, '내 도메인으로 위장한 메일을 받는 쪽이 걸러낼 수 있도록, 도메인 메일을 쓴다면 발신자를 확인하는 세 가지 레코드가 등록돼 있는지 확인한다.']
    ]},
    { name: '웹사이트 공개 전', intro: '사이트를 열기 전에 비밀과 관리자 화면이 드러나지 않는지 확인하는 항목이다.', items: [
      ['개인정보처리방침과 실제 수집 항목 맞추기', E, '문서와 실제 수집이 다르면 방문자를 속이는 셈이 되므로, 분석 도구와 댓글 등 수집 항목이 문서에 적혀 있는지 대조한다.'],
      ['쿠키와 분석 도구 사용 알리기', R, '방문 정보를 모으는 도구는 알리고 쓰는 편이 안전하므로, 어떤 도구를 쓰는지 개인정보 페이지에 적는다.'],
      ['HTTPS 적용하고 인증서 만료 알림 받기', E, '오가는 내용이 읽히거나 바뀌지 않도록 주소가 https인지 확인하고, 인증서가 만료되기 전에 알 방법을 정한다.'],
      ['API 키와 비밀이 공개됐는지 검색하기', E, '공개된 키는 누구나 가져다 쓸 수 있으므로, 레포와 빌드 결과물에서 키, 토큰, 비밀번호 문자열을 검색한다.'],
      ['.env 같은 비밀 파일을 gitignore에 넣기', E, '비밀 값을 실수로 커밋하지 않도록, .env와 키 파일 패턴이 .gitignore에 있는지 확인한다.'],
      ['관리자 페이지 접근 제한하고 기본 계정 바꾸기', E, '관리 화면이 아무에게나 열려 있으면 안 되므로, 기본 계정을 바꾸고 가능하면 IP나 추가 인증으로 접근을 제한한다.'],
      ['에러 페이지에 내부 정보 보이지 않게 하기', R, '에러 상세 내용과 파일 경로는 공격자에게 단서가 되므로, 운영 환경에서 상세 에러가 방문자에게 보이지 않는지 확인한다.'],
      ['웹사이트 백업과 복원 방법 적어두기', E, '장애가 나도 되돌릴 수 있도록, 백업이 어디에 있고 어떤 순서로 복원하는지 적어둔다.']
    ]},
    { name: '개발·코드', intro: '코드를 만들 때 실수가 취약점으로 남지 않게 확인하는 항목이다.', items: [
      ['의존성 취약점 점검하고 업데이트하기', E, '라이브러리의 알려진 취약점을 방치하지 않도록, 패키지 점검 명령이나 알림을 돌리고 오래된 의존성을 업데이트한다.'],
      ['사용자 입력 검증하기', E, '사용자 입력이 그대로 쿼리나 명령에 들어가지 않도록, 길이와 형식, 허용 범위를 서버 쪽에서도 확인한다.'],
      ['인증과 인가를 나눠서 확인하기', E, '인증은 누구인지, 인가는 무엇을 할 수 있는지 확인하는 일이라, 다른 사용자 자원 주소로 바꿔 넣어 막히는지 테스트한다.'],
      ['토큰 권한 줄이고 만료일 정하기', R, '키가 새어도 닿을 범위와 기간을 줄일 수 있도록, 토큰 권한을 필요한 만큼만 주고 만료일을 정한다.'],
      ['로그에 비밀번호와 토큰 남기지 않기', E, '로그가 새어도 비밀까지 같이 새지 않도록, 로그인 요청과 헤더가 로그에 그대로 찍히지 않는지 확인한다.'],
      ['비밀 값을 코드 밖에 두기', E, '코드에 박힌 비밀은 레포를 보는 누구나 볼 수 있으므로, 비밀 값을 환경변수나 시크릿 저장소로 빼고 이미 올렸다면 값을 교체한다.'],
      ['운영 환경에서 테스트 계정과 디버그 모드 끄기', E, '디버그 화면과 테스트 계정은 뒷문이 될 수 있으므로, 배포 설정에서 디버그가 꺼져 있고 테스트 계정이 없는지 확인한다.'],
      ['코드 리뷰 받거나 정적 분석 돌리기', R, '혼자 보면 놓치는 실수를 잡을 수 있도록, 배포 전에 코드 리뷰를 받거나 정적 분석 도구를 한 번 돌린다.']
    ]},
    { name: '운영·관제', intro: '이상을 빨리 알아채고, 사고가 나도 순서대로 대응할 수 있게 준비하는 항목이다.', items: [
      ['탐지 알림 받을 채널과 담당 정하기', E, '이상 신호를 알아챌 사람이 있어야 대응을 시작할 수 있으므로, 알림이 실제로 닿는 채널과 담당을 정해둔다.'],
      ['알림 기준 주기적으로 손보기', R, '오탐이 많으면 알림을 무시하게 되고 기준이 느슨하면 놓치므로, 최근 알림을 보고 기준을 주기적으로 손본다.'],
      ['로그 보관 기간과 볼 수 있는 사람 정하기', R, '사고 뒤에 되짚을 기록이 있어야 하고 아무나 보면 안 되므로, 로그 보관 기간과 볼 수 있는 사람을 정해둔다.'],
      ['인시던트 대응 순서 적어두기', E, '급할 때 순서를 외워서 움직이기 어려우므로, 탐지, 격리, 증거 보존, 복구, 보고 순서를 한 장으로 적어둔다.'],
      ['백업 복원 테스트하기', E, '백업이 실제로 복원되는지 확인해야 백업이라고 할 수 있으므로, 가끔 빈 환경에 복원해보고 걸린 시간을 적어둔다.'],
      ['관리자 권한 목록 주기적으로 정리하기', R, '필요 없어진 권한이 남아 있으면 사고 범위가 커지므로, 관리자 권한 목록을 주기적으로 열어 정리한다.'],
      ['역할이 바뀔 때 계정과 토큰 회수하기', E, '떠난 사람이나 역할이 바뀐 사람의 계정이 남아 있지 않도록, 계정과 토큰, 공유 비밀을 함께 회수하고 교체한다.'],
      ['사고 때 연락망과 공지 문구 준비하기', R, '사고 중에 문구를 처음부터 쓰면 늦어지므로, 연락할 사람 순서와 공지 초안을 미리 적어둔다.']
    ]}
  ];

  var KEY = 'weo0o0-security-check-v2';
  var state = {};
  try { state = JSON.parse(localStorage.getItem(KEY) || '{}'); } catch (e) { state = {}; }
  var filter = 'all';

  var list = document.getElementById('sc-list');
  var boxes = [];
  var sections = [];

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
    var intro = document.createElement('p');
    intro.className = 'sc-cat-intro';
    intro.textContent = cat.intro;
    section.appendChild(intro);
    var empty = document.createElement('p');
    empty.className = 'sc-empty';
    empty.textContent = '조건에 맞는 항목이 없다.';
    empty.hidden = true;
    section.appendChild(empty);
    sections.push({ el: section, empty: empty });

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
      input.dataset.level = item[1];
      var text = document.createElement('span');
      text.className = 'sc-item-text';
      var headLine = document.createElement('span');
      headLine.className = 'sc-item-head';
      var title = document.createElement('span');
      title.className = 'sc-item-title';
      title.textContent = item[0];
      var tag = document.createElement('span');
      tag.className = 'sc-tag ' + (item[1] === E ? 'essential' : 'recommended');
      tag.textContent = item[1];
      headLine.appendChild(title);
      if (item[1] === E) headLine.appendChild(tag);
      var desc = document.createElement('span');
      desc.className = 'sc-item-desc';
      desc.textContent = item[2];
      text.appendChild(headLine);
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

  function gradeFor(percent, essentialLeft) {
    if (percent >= 90 && essentialLeft === 0) return 'S';
    if (percent >= 70) return 'A';
    if (percent >= 45) return 'B';
    return 'C';
  }

  function render() {
    var done = 0;
    var points = 0;
    var totalPoints = 0;
    var essentialTotal = 0;
    var essentialDone = 0;
    var perCat = categories.map(function () { return { done: 0, total: 0, visible: 0 }; });
    boxes.forEach(function (box) {
      var ci = Number(box.dataset.id.split('-')[0]);
      var weight = box.dataset.level === E ? 2 : 1;
      totalPoints += weight;
      perCat[ci].total += 1;
      if (box.dataset.level === E) {
        essentialTotal += 1;
        if (box.checked) essentialDone += 1;
      }
      if (box.checked) {
        done += 1;
        points += weight;
        perCat[ci].done += 1;
      }
      var show = filter === 'all' ||
        (filter === 'essential' && box.dataset.level === E) ||
        (filter === 'left' && !box.checked);
      box.closest('.sc-item').style.display = show ? '' : 'none';
      box.closest('.sc-item').classList.toggle('checked', box.checked);
      if (show) perCat[ci].visible += 1;
    });
    var percent = Math.round(points / totalPoints * 100);
    var essentialLeft = essentialTotal - essentialDone;
    document.getElementById('sc-count').textContent = done;
    document.getElementById('sc-percent').textContent = percent;
    document.getElementById('sc-grade').textContent = '등급 ' + gradeFor(percent, essentialLeft);
    document.getElementById('sc-essential').textContent =
      '필수 ' + essentialDone + '/' + essentialTotal + ' 완료' +
      (essentialLeft > 0 && percent >= 90 ? ' · 필수 항목이 남아 있어 S 등급은 받을 수 없다' : '');
    document.getElementById('sc-bar-fill').style.width = percent + '%';
    document.getElementById('sc-done').hidden = done !== boxes.length;
    perCat.forEach(function (c, i) {
      document.getElementById('sc-cat-score-' + i).textContent = c.done + '/' + c.total;
      sections[i].empty.hidden = c.visible !== 0;
    });
    return { done: done, percent: percent, essentialLeft: essentialLeft };
  }

  document.querySelectorAll('.sc-filters button').forEach(function (btn) {
    btn.addEventListener('click', function () {
      filter = btn.dataset.filter;
      document.querySelectorAll('.sc-filters button').forEach(function (b) {
        b.classList.toggle('active', b === btn);
      });
      render();
    });
  });

  document.getElementById('sc-reset').addEventListener('click', function () {
    state = {};
    boxes.forEach(function (box) { box.checked = false; });
    try { localStorage.removeItem(KEY); } catch (e) {}
    document.getElementById('sc-copy-msg').textContent = '';
    render();
  });

  document.getElementById('sc-copy').addEventListener('click', function () {
    var r = render();
    var lines = ['보안 점검 결과: ' + r.done + '/48 (' + r.percent + '점, 등급 ' + gradeFor(r.percent, r.essentialLeft) + ')'];
    var leftEssential = boxes.filter(function (box) { return !box.checked && box.dataset.level === E; });
    var leftRecommended = boxes.filter(function (box) { return !box.checked && box.dataset.level !== E; });
    if (leftEssential.length) {
      lines.push('', '남은 필수 항목:');
      leftEssential.forEach(function (box) {
        lines.push('- [' + box.dataset.category + '] ' + box.dataset.title);
      });
    }
    if (leftRecommended.length) {
      lines.push('', '남은 권장 항목:');
      leftRecommended.forEach(function (box) {
        lines.push('- [' + box.dataset.category + '] ' + box.dataset.title);
      });
    }
    if (!leftEssential.length && !leftRecommended.length) {
      lines.push('', '남은 항목이 없다.');
    }
    var text = lines.join('\n');
    var msg = document.getElementById('sc-copy-msg');
    function fallback() {
      var ta = document.createElement('textarea');
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); msg.textContent = '결과를 복사했다.'; }
      catch (e) { msg.textContent = '복사하지 못했다. 브라우저 권한 설정을 확인하면 된다.'; }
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
