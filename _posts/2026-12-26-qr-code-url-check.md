---
layout: post
title: "보안 관제 × QR코드를 찍었을 뿐인데, 왜 다른 사이트가 열릴까"
description: "카페 메뉴판과 주차 정산에서 매일 찍는 QR코드를 예로, QR코드 자체보다 찍은 뒤 열리는 주소를 왜 확인해야 하는지 정리한 학습 노트다."
categories: [security]
tags: [security, qr-code, phishing, detection, response]
toc: true
mermaid: true
date: 2026-12-26 08:00:00 +0900
---

> QR코드는 주소를 담는 방식일 뿐이다. 안전은 코드 모양이 아니라, 찍은 뒤 열리는 주소가 정해준다.
{:.wn-lede}

## 도입

연말 모임에서 카페 메뉴판을 QR코드로 보는 일이 많다. 주차 정산, 와이파이 연결, 행사 입장도 QR코드로 한다. 카메라를 대면 바로 열리니 편하다.

그런데 QR코드는 눈으로 읽을 수 없다. 안에 어떤 주소가 들어 있는지는 찍어보기 전에는 모른다. 그래서 확인은 찍은 뒤, 열기 전에 해야 한다.

QR코드 안에 들어가는 것은 보통 주소나 짧은 글자다. 코드 자체가 해로운 게 아니라, 그 주소가 어디로 데려가는지가 문제다.

## 트러블슈팅

### 상황 1. 메뉴판 위에 다른 QR코드가 붙어 있었다

원래 메뉴판 QR코드 위에 다른 스티커를 붙이면, 찍는 사람은 가게 사이트가 아니라 다른 사이트로 간다. 겉모양만으로는 알기 어렵다.

이럴 때 볼 것은 주소다. 가게 이름과 상관없는 주소거나, 철자가 조금 다르거나, 로그인부터 요구하면 멈추는 편이 좋다. 메뉴를 보는 데 로그인이 필요한 경우는 많지 않다.

### 상황 2. 짧은 주소라 어디로 가는지 모른다

단축 주소는 긴 주소를 짧게 줄인 것이다. 찍으면 원래 주소로 한 번 더 이동한다. 그래서 열기 전 화면에 보이는 주소만으로는 최종 목적지를 알 수 없다.

단축 주소가 전부 나쁜 것은 아니다. 다만 결제를 하거나 비밀번호를 넣는 화면이라면, 주소가 가려진 상태에서는 진행하지 않는 편이 좋다.

### 상황 3. 앱을 설치하라고 한다

메뉴를 보거나 주차비를 내는 데 앱 설치가 꼭 필요하지 않은 경우가 많다. QR코드를 찍었는데 앱 설치 화면이 뜨면, 그 앱이 공식 앱인지 먼저 확인해야 한다.

공식 앱인지 확인하는 방법은 단순하다. 앱 마켓에서 직접 검색해서 개발자 이름을 본다. QR코드가 데려간 페이지에서 바로 내려받지 않는다.

## 해결 과정

| 찍은 뒤 보이는 것 | 먼저 확인할 것 | 멈춰야 하는 신호 |
|---|---|---|
| 가게와 같은 이름의 주소 | 주소 철자가 맞는지 | 로그인이나 결제를 바로 요구함 |
| 철자가 조금 다른 주소 | 원래 주소와 한 글자씩 비교 | 가게 이름과 다른 글자가 섞임 |
| 단축 주소 | 최종 목적지를 알 수 있는지 | 목적지를 모른 채 결제 화면으로 감 |
| 앱 설치 안내 | 앱 마켓에서 개발자 이름 확인 | 마켓이 아닌 곳에서 설치를 유도함 |

핵심 질문은 하나다. **"QR코드를 어디서 찍었는가"가 아니라 "찍은 뒤 어떤 주소가 열렸는가"다.**

### 직접 눌러보기

QR코드를 찍은 뒤 주소가 떴다고 생각하고 골라보자. 어디를 봐야 하는지 정리해뒀다.

<div class="qr-demo" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:16px;margin:16px 0;word-break:keep-all;overflow-wrap:break-word;">
  <div style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px;">
    <button type="button" class="qr-btn" data-mode="normal" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">가게 이름과 같은 주소</button>
    <button type="button" class="qr-btn" data-mode="lookalike" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">철자가 조금 다른 주소</button>
    <button type="button" class="qr-btn" data-mode="short" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">단축 주소</button>
    <button type="button" class="qr-btn" data-mode="app" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">앱 설치 안내</button>
    <button type="button" class="qr-reset" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">초기화</button>
  </div>
  <div aria-live="polite">
    <div class="qr-label" style="font-weight:600;margin-bottom:8px;">찍은 뒤 뜬 화면을 골라보자.</div>
    <ul class="qr-rows" style="margin:0;padding-left:20px;line-height:1.7;"></ul>
    <p class="qr-note" style="margin:12px 0 0;opacity:.75;"></p>
  </div>
</div>
<script>
(function () {
  var root = document.querySelector('.qr-demo');
  if (!root) return;
  var data = {
    normal: {
      label: '가게 이름과 같은 주소',
      rows: ['주소 철자가 가게 이름과 맞는지 본다.', '메뉴만 보는 화면이면 그대로 진행해도 된다.', '로그인이나 결제를 요구하면 그때 다시 확인한다.'],
      note: '주소와 목적이 맞으면 보통 문제가 없다.'
    },
    lookalike: {
      label: '철자가 조금 다른 주소',
      rows: ['원래 주소와 한 글자씩 비교한다.', '비슷하게 만든 주소는 로그인 화면을 똑같이 흉내 낼 수 있다.', '비밀번호를 넣기 전이면 닫는 편이 좋다.'],
      note: '이미 비밀번호를 넣었다면 그 비밀번호를 바꾸고, 같은 비밀번호를 쓰는 다른 곳도 함께 바꾼다.'
    },
    short: {
      label: '단축 주소',
      rows: ['최종 목적지가 가려져 있다.', '메뉴 보기처럼 가벼운 일은 괜찮을 수 있다.', '결제나 로그인이 나오면 목적지를 확인하기 전에는 진행하지 않는다.'],
      note: '단축 주소 자체가 나쁜 것은 아니다. 모르는 상태에서 민감한 일을 하지 않는 게 핵심이다.'
    },
    app: {
      label: '앱 설치 안내',
      rows: ['앱 마켓에서 직접 검색해 개발자 이름을 확인한다.', 'QR코드가 데려간 페이지에서 바로 내려받지 않는다.', '설치 없이 할 수 있는 일이면 설치를 건너뛴다.'],
      note: '공식 앱인지 확인이 안 되면 설치하지 않는다.'
    }
  };
  var label = root.querySelector('.qr-label');
  var rows = root.querySelector('.qr-rows');
  var note = root.querySelector('.qr-note');
  var buttons = root.querySelectorAll('.qr-btn');
  function reset() {
    label.textContent = '찍은 뒤 뜬 화면을 골라보자.';
    rows.innerHTML = '';
    note.textContent = '';
    buttons.forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
  }
  buttons.forEach(function (button) {
    button.addEventListener('click', function () {
      var item = data[button.getAttribute('data-mode')];
      if (!item) return;
      buttons.forEach(function (b) { b.setAttribute('aria-pressed', b === button ? 'true' : 'false'); });
      label.textContent = item.label;
      rows.innerHTML = '';
      item.rows.forEach(function (text) {
        var li = document.createElement('li');
        li.textContent = text;
        rows.appendChild(li);
      });
      note.textContent = item.note;
    });
  });
  root.querySelector('.qr-reset').addEventListener('click', reset);
})();
</script>

## 딥다이브

관제에서 QR코드가 까다로운 이유는, 검사가 닿기 어려운 곳에서 열리기 때문이다. 회사 메일에 QR코드가 들어 있으면, 메일을 검사하는 장비는 그림 안의 주소를 바로 읽지 못하는 경우가 있다. 직원이 개인 휴대전화로 찍으면 회사 네트워크 기록에도 남지 않는다.

그래서 볼 신호는 주소 하나가 아니다.

- 같은 QR코드가 여러 직원에게 한꺼번에 온 경우
- 로그인 화면인데 주소가 회사 주소와 조금 다른 경우
- 찍은 뒤 짧은 시간에 비밀번호 변경이나 새 기기 로그인이 이어지는 경우
- 평소와 다른 지역에서 로그인이 성공한 경우

반대로 QR코드를 썼다는 것만으로 알림을 울리면 오탐이 많아진다. 보낸 사람, 주소, 그 뒤의 로그인 기록을 함께 봐야 한다. 탐지 룰도 마찬가지다.

이미 찍고 비밀번호까지 넣었다면 순서는 단순하다. 비밀번호를 바꾸고, 로그인된 기기 목록을 확인하고, 같은 비밀번호를 쓰는 다른 곳도 바꾼다. 회사 계정이면 관제나 보안 담당에게 알리는 게 먼저다.

## 내가 챙길 것

- QR코드를 찍은 뒤, 열기 전에 주소를 한 번 본다.
- 주소 철자가 원래 이름과 다르면 닫는다.
- 단축 주소에서 결제나 로그인이 나오면 진행하지 않는다.
- 앱 설치는 QR코드가 아니라 앱 마켓에서 직접 확인한다.
