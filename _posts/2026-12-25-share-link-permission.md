---
layout: post
title: "보안 관제 × 사진 공유 링크를 보냈을 뿐인데, 왜 누구나 볼 수 있을까"
description: "가족 사진이나 문서를 링크로 공유할 때 자주 헷갈리는 권한 설정을 예로, 링크를 아는 것과 볼 수 있는 권한이 왜 다른지 정리한 학습 노트다."
categories: [security]
tags: [security, permission, sharing, detection, response]
toc: true
mermaid: true
date: 2026-12-25 08:00:00 +0900
---

> 링크를 보낸 사람만 볼 수 있는 게 아니다. 공유 설정이 "링크가 있는 누구나"면, 링크를 전달받은 사람도 볼 수 있다.
{:.wn-lede}

## 도입

크리스마스에 가족 사진을 찍으면 앨범 링크를 단톡방에 보내는 일이 많다. 문서를 같이 볼 때도 링크 하나로 공유한다. 편하다.

그런데 여기서 자주 헷갈리는 게 있다. 링크를 보냈다는 것과, 볼 수 있는 사람을 정했다는 것은 다른 일이다.

공유 권한은 보통 세 가지로 나뉜다. 나만 보기, 정한 사람만 보기, 링크가 있는 누구나 보기다. 세 번째로 두면 로그인하지 않은 사람도 링크만 있으면 열 수 있다. 링크를 받은 사람이 다른 곳에 다시 보내도 마찬가지다.

## 트러블슈팅

### 상황 1. "링크가 있는 누구나"로 열어뒀다

편하려고 고르는 설정이다. 문제는 링크가 어디까지 퍼졌는지 내가 알 수 없다는 점이다. 단톡방에서 다른 방으로, 다시 다른 사람에게 전달될 수 있다.

링크 주소가 길고 복잡해서 괜찮다고 생각하기 쉽다. 그건 주소를 맞히기 어렵다는 뜻이지, 권한을 확인한다는 뜻이 아니다. 링크를 아는 사람은 그대로 통과한다.

### 상황 2. 볼 수 있는 사람과 고칠 수 있는 사람을 섞었다

보기 권한과 편집 권한도 다르다. 보기만 하면 되는 사람에게 편집 권한을 주면, 파일을 지우거나 내용을 바꿀 수 있다. 사진 앨범이면 사진을 지울 수도 있다.

필요한 만큼만 여는 것을 최소 권한이라고 한다. 볼 사람에게는 보기만, 고칠 사람에게만 편집을 주는 것이다.

### 상황 3. 공유를 끄면 끝이라고 생각했다

공유를 끄면 그 뒤로는 링크로 열 수 없다. 하지만 이미 내려받은 파일은 회수할 수 없다. 그래서 민감한 파일은 처음부터 범위를 좁히는 게 중요하다.

서비스에 따라 만료 날짜를 정하거나, 내려받기를 막거나, 누가 언제 열었는지 기록을 볼 수 있다. 이런 기록을 접근 로그라고 한다.

## 해결 과정

| 설정 | 누가 볼 수 있는가 | 언제 쓰면 좋은가 |
|---|---|---|
| 나만 보기 | 나만 | 아직 공유할 필요가 없을 때 |
| 정한 사람만 | 초대받은 계정만 | 가족 사진, 같이 쓰는 문서 |
| 링크가 있는 누구나 | 링크를 아는 누구나 | 공개해도 되는 자료 |

핵심 질문은 하나다. **"링크를 누구에게 보냈는가"가 아니라 "링크를 아는 사람이 열 수 있는가"다.**

### 직접 눌러보기

공유 설정을 골라보면, 누가 볼 수 있고 어디서 막히는지가 어떻게 달라지는지 볼 수 있다.

<div class="share-demo" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:16px;margin:16px 0;word-break:keep-all;overflow-wrap:break-word;">
  <div style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px;">
    <button type="button" class="share-btn" data-mode="private" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">나만 보기</button>
    <button type="button" class="share-btn" data-mode="people" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">정한 사람만</button>
    <button type="button" class="share-btn" data-mode="link" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">링크가 있는 누구나</button>
    <button type="button" class="share-reset" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">초기화</button>
  </div>
  <div aria-live="polite">
    <div class="share-label" style="font-weight:600;margin-bottom:8px;">공유 설정을 골라보자.</div>
    <ul class="share-rows" style="margin:0;padding-left:20px;line-height:1.7;"></ul>
    <p class="share-note" style="margin:12px 0 0;opacity:.75;"></p>
  </div>
</div>
<script>
(function () {
  var root = document.querySelector('.share-demo');
  if (!root) return;
  var data = {
    private: {
      label: '나만 보기',
      rows: ['내 계정으로 로그인해야 열린다.', '링크를 다른 사람에게 보내도 열리지 않는다.', '공유를 시작하려면 설정을 바꿔야 한다.'],
      note: '아직 공유할 필요가 없을 때 기본으로 두기 좋다.'
    },
    people: {
      label: '정한 사람만',
      rows: ['초대받은 계정만 열 수 있다.', '링크가 전달돼도 초대받지 않은 사람은 막힌다.', '누가 열었는지 기록으로 확인할 수 있는 경우가 많다.'],
      note: '가족 사진이나 같이 쓰는 문서에 맞는 설정이다.'
    },
    link: {
      label: '링크가 있는 누구나',
      rows: ['로그인하지 않아도 링크만 있으면 열린다.', '링크를 전달받은 사람도 그대로 열 수 있다.', '어디까지 퍼졌는지 알기 어렵다.'],
      note: '공개해도 되는 자료에만 쓰는 편이 좋다. 이미 내려받은 파일은 공유를 꺼도 회수할 수 없다.'
    }
  };
  var label = root.querySelector('.share-label');
  var rows = root.querySelector('.share-rows');
  var note = root.querySelector('.share-note');
  var buttons = root.querySelectorAll('.share-btn');
  function reset() {
    label.textContent = '공유 설정을 골라보자.';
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
  root.querySelector('.share-reset').addEventListener('click', reset);
})();
</script>

## 딥다이브

관제에서 이 설정이 중요한 이유는, 사고가 나도 흔적이 적게 남기 때문이다. "링크가 있는 누구나"로 열린 파일은 로그인 기록 없이 열릴 수 있어서, 누가 봤는지 특정하기 어렵다.

그래서 회사에서는 외부 공유가 켜진 파일을 따로 모아 보는 경우가 많다. 볼 신호는 이런 것들이다.

- 평소와 다르게 한 번에 많은 파일이 외부 공유로 바뀐 경우
- 민감한 이름의 파일이 링크 공유로 열린 경우
- 짧은 시간에 여러 주소에서 같은 파일이 열린 경우
- 퇴사했거나 역할이 바뀐 계정에 편집 권한이 남아 있는 경우

반대로, 공개 자료를 링크로 여는 것 자체는 문제가 아니다. 문제는 내용과 설정이 맞지 않을 때 생긴다. 탐지 룰을 만들 때도 "링크 공유가 켜졌다" 하나로 알림을 울리면 오탐이 많아진다. 파일 종류, 공유 범위, 연 횟수를 함께 봐야 한다.

## 내가 챙길 것

- 사진이나 문서를 공유하기 전에 설정이 세 가지 중 무엇인지 먼저 확인한다.
- 볼 사람에게는 보기 권한만 준다. 편집은 고칠 사람에게만 준다.
- 다 쓴 공유 링크는 끈다. 만료 날짜를 정할 수 있으면 정한다.
- 민감한 파일은 링크 공유 대신 정한 사람만 보기로 연다.
