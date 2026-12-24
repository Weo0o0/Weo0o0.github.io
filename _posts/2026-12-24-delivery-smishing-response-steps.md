---
layout: post
title: "보안 관제 × 택배 문자의 링크를 눌렀다면, 어디까지 했는지가 먼저다"
description: "연말에 자주 오는 택배 사칭 문자를 예로, 링크를 연 것과 정보를 입력한 것과 앱을 설치한 것의 대응이 왜 달라지는지 정리한 학습 노트다."
categories: [security]
tags: [security, smishing, phishing, detection, response]
toc: true
mermaid: true
date: 2026-12-24 08:00:00 +0900
---

> 택배 문자의 링크를 눌렀다고 바로 감염되는 것은 아니다. 대응은 그다음에 무엇을 했는지에 따라 달라진다.
{:.wn-lede}

## 도입

연말에는 택배 문자가 자주 온다. 주문한 물건도 많고, 선물로 보낸 물건도 있다. 그래서 "배송 주소가 틀려서 보류됐다"는 문자가 오면 일단 눌러보고 싶어진다.

이렇게 문자 메시지로 가짜 사이트에 접속하게 만드는 수법을 스미싱(smishing)이라고 한다. 문자(SMS)와 피싱(phishing)을 합친 말이다.

문제는 눌렀다는 사실 하나로 대응이 정해지지 않는다는 점이다. 링크만 연 경우, 개인정보를 입력한 경우, 앱까지 설치한 경우는 서로 다른 상황이다.

## 트러블슈팅

### 상황 1. 링크만 열었다

페이지를 연 것만으로는 보통 앱이 설치되지 않는다. 이때 할 일은 창을 닫고, 최근에 받은 파일이나 새로 설치된 앱이 있는지 확인하는 것이다.

다만 아무 일도 없었다고 단정하면 안 된다. 페이지가 열리면서 파일이 받아졌을 수도 있다. 다운로드 목록에 모르는 파일이 있으면 열지 말고 지운다.

### 상황 2. 이름, 카드 번호, 인증번호를 입력했다

이때부터는 계정과 돈의 문제다. 입력한 정보가 무엇인지에 따라 대응이 갈린다.

- 아이디와 비밀번호를 넣었다면, 공식 앱이나 공식 사이트에서 비밀번호를 바꾼다. 같은 비밀번호를 쓰는 다른 계정도 함께 바꾼다.
- 카드 번호를 넣었다면 카드사에 알리고, 결제 내역을 확인한다.
- 인증번호를 넣었다면 이미 결제가 진행됐을 수 있다. 통신사와 카드사의 결제 내역부터 확인한다.

문자 속 링크로 다시 들어가서 바꾸면 안 된다. 공식 앱을 직접 열거나, 주소를 직접 입력해서 들어간다.

### 상황 3. 앱을 설치했다

가장 조심해야 하는 단계다. 모르는 앱은 문자와 연락처를 읽거나, 인증번호를 가로채거나, 같은 문자를 지인에게 보낼 수 있다.

먼저 비행기 모드를 켜서 네트워크를 끊는다. 그다음 백신 앱으로 검사하고, 모르는 앱을 지운다. 지워지지 않거나 이상한 동작이 계속되면 서비스센터나 118 상담을 이용한다. 118은 한국인터넷진흥원(KISA)의 해킹·스팸 상담 번호다.

돈이 빠져나갔다면 112와 해당 금융회사에 바로 연락해 지급정지를 요청한다.

## 해결 과정

| 어디까지 했는가 | 먼저 할 일 |
|---|---|
| 문자만 받았다 | 링크를 누르지 않고, 공식 앱이나 주문 내역에서 배송을 확인한다 |
| 링크만 열었다 | 창을 닫고, 다운로드 파일과 새로 설치된 앱을 확인한다 |
| 정보를 입력했다 | 공식 경로로 비밀번호를 바꾸고, 카드사와 통신사 결제 내역을 확인한다 |
| 앱을 설치했다 | 네트워크를 끊고, 백신 검사와 앱 삭제를 한다 |
| 돈이 빠져나갔다 | 112와 금융회사에 연락해 지급정지를 요청한다 |

핵심 질문은 하나다. **"링크를 눌렀는가"가 아니라 "그다음에 무엇을 했는가"다.**

### 직접 눌러보기

어디까지 했는지 골라보면, 위험도와 지금 해야 할 일이 어떻게 달라지는지 볼 수 있다.

<div class="smish-demo" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:16px;margin:16px 0;word-break:keep-all;overflow-wrap:break-word;">
  <div style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px;">
    <button type="button" class="smish-btn" data-stage="link" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">링크만 열었다</button>
    <button type="button" class="smish-btn" data-stage="info" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">정보를 입력했다</button>
    <button type="button" class="smish-btn" data-stage="app" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">앱까지 설치했다</button>
    <button type="button" class="smish-reset" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">초기화</button>
  </div>
  <div aria-live="polite">
    <div class="smish-risk-label" style="font-weight:600;margin-bottom:8px;">어디까지 했는지 골라보자.</div>
    <div style="height:8px;border:1px solid var(--main-border-color,#2a303a);border-radius:6px;overflow:hidden;margin-bottom:12px;">
      <div class="smish-risk-bar" style="height:100%;width:0;background:#6ea8fe;transition:width .3s ease;"></div>
    </div>
    <ol class="smish-steps" style="margin:0;padding-left:20px;line-height:1.7;"></ol>
    <p class="smish-note" style="margin:12px 0 0;opacity:.75;"></p>
  </div>
</div>
<script>
(function () {
  var root = document.querySelector('.smish-demo');
  if (!root) return;
  var data = {
    link: {
      label: '위험도: 낮음',
      width: '25%',
      color: '#2e9e5b',
      steps: [
        '열린 창을 닫는다.',
        '다운로드 목록에 모르는 파일이 있으면 열지 말고 지운다.',
        '새로 설치된 앱이 있는지 확인한다.'
      ],
      note: '페이지를 연 것만으로는 보통 앱이 설치되지 않는다. 그래도 파일이 받아졌을 수 있어 단정하면 안 된다.'
    },
    info: {
      label: '위험도: 중간',
      width: '60%',
      color: '#d97706',
      steps: [
        '공식 앱을 직접 열거나 주소를 직접 입력해 비밀번호를 바꾼다. 같은 비밀번호를 쓰는 다른 계정도 함께 바꾼다.',
        '카드 번호를 넣었다면 카드사에 알리고 결제 내역을 확인한다.',
        '인증번호를 넣었다면 통신사와 카드사의 결제 내역부터 확인한다.'
      ],
      note: '문자 속 링크로 다시 들어가서 바꾸면 안 된다.'
    },
    app: {
      label: '위험도: 높음',
      width: '100%',
      color: '#dc2626',
      steps: [
        '비행기 모드를 켜서 네트워크를 끊는다.',
        '백신 앱으로 검사하고, 모르는 앱을 지운다.',
        '지워지지 않거나 이상한 동작이 계속되면 서비스센터나 118 상담을 이용한다.',
        '돈이 빠져나갔다면 112와 해당 금융회사에 바로 연락해 지급정지를 요청한다.'
      ],
      note: '모르는 앱은 문자와 연락처를 읽거나 인증번호를 가로챌 수 있다.'
    }
  };
  var buttons = root.querySelectorAll('.smish-btn');
  var label = root.querySelector('.smish-risk-label');
  var bar = root.querySelector('.smish-risk-bar');
  var steps = root.querySelector('.smish-steps');
  var note = root.querySelector('.smish-note');
  function reset() {
    buttons.forEach(function (b) {
      b.setAttribute('aria-pressed', 'false');
      b.style.borderColor = '';
      b.style.color = '';
    });
    label.textContent = '어디까지 했는지 골라보자.';
    bar.style.width = '0';
    steps.innerHTML = '';
    note.textContent = '';
  }
  buttons.forEach(function (b) {
    b.addEventListener('click', function () {
      var d = data[b.getAttribute('data-stage')];
      if (!d) return;
      buttons.forEach(function (x) {
        var on = x === b;
        x.setAttribute('aria-pressed', on ? 'true' : 'false');
        x.style.borderColor = on ? '#6ea8fe' : '';
        x.style.color = on ? '#6ea8fe' : '';
      });
      label.textContent = d.label;
      bar.style.width = d.width;
      bar.style.background = d.color;
      steps.innerHTML = '';
      d.steps.forEach(function (s) {
        var li = document.createElement('li');
        li.textContent = s;
        steps.appendChild(li);
      });
      note.textContent = d.note;
    });
  });
  root.querySelector('.smish-reset').addEventListener('click', reset);
})();
</script>

## 딥다이브

### 관제에서 봐야 할 신호

스미싱은 한 사람에게만 오지 않는다. 같은 문구가 짧은 시간에 많은 사람에게 가고, 링크의 도메인도 자주 바뀐다. 도메인은 사이트 주소에서 `example.com`처럼 서비스를 구분하는 부분이다.

탐지할 때는 이런 신호를 같이 본다.

- 공식 도메인과 철자가 조금만 다른 주소가 쓰인다.
- 링크를 누르면 주소가 여러 번 바뀌며 다른 사이트로 넘어간다. 이렇게 자동으로 다른 주소로 보내는 것을 리다이렉트(redirect)라고 한다.
- 평소 배송 조회 페이지와 달리 앱 설치 파일(APK)을 받게 한다. APK는 안드로이드 앱 설치 파일이다.
- 같은 문구, 같은 링크가 짧은 시간에 반복해서 신고된다.
- 새로 만든 도메인이 택배사나 쇼핑몰 이름을 흉내 낸다.

하나만으로는 정상일 수 있다. 공식 문자도 짧은 링크를 쓸 수 있고, 리다이렉트도 흔하다. 그래서 문구, 도메인, 설치 파일, 신고 패턴을 함께 봐야 오탐을 줄일 수 있다.

```mermaid
flowchart TD
    A[택배 문자 수신] --> B{공식 앱·주문 내역과 맞는가}
    B -->|맞다| C[공식 경로로 배송 확인]
    B -->|다르다| D[링크를 누르지 않고 신고·삭제]
    D --> E[문구·도메인·링크 패턴 수집]
    E --> F[같은 패턴이 반복되는지 확인]
```

### 내가 챙길 것

- 배송 확인은 문자 속 링크가 아니라 공식 앱이나 주문 내역에서 한다.
- 링크를 눌렀다면, 입력한 정보와 설치한 앱이 있는지부터 적어둔다. 기억이 흐려지기 전에 적는 것이 대응 순서를 정하는 데 도움이 된다.
- 비밀번호, 카드, 인증번호 중 무엇을 넣었는지에 따라 연락할 곳이 달라진다.
- 탐지 룰을 만들 때는 링크 하나만 보지 않고 문구, 도메인, 리다이렉트, 설치 파일, 반복 신고를 함께 조건으로 잡는다.
- 평소 점검 항목은 [보안 점검](/security-check/) 탭에 정리해둔 목록으로 확인한다.

## 정리

택배 문자는 일상에서 자주 보는 만큼, 관제에서도 자주 보는 공격 경로다. 눌렀는지만 묻는 것으로는 부족하다. 어디까지 했는지를 나눠야 대응 순서가 정해지고, 탐지 조건도 구체적으로 만들 수 있다.
