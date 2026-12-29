---
layout: post
title: "보안 관제 × 컨테이너 하나가 뚫리면 왜 서버 전체가 문제일까, Docker와 VM의 차이"
description: "VM은 운영체제를 통째로 올리고 컨테이너는 호스트 커널을 공유한다. 이 차이가 컨테이너 탈출과 탐지 지점을 어떻게 바꾸는지 정리했다."
categories: [security]
tags: [docker, vm, 컨테이너, 보안-관제, 탐지]
toc: true
mermaid: true
date: 2026-12-29 07:40:00 +0900
---

> 컨테이너는 가볍게 뜨는 대신 호스트와 커널을 나눠 쓴다. 그래서 컨테이너 하나의 문제가 서버 전체 문제로 번질 수 있다.
{:.wn-lede}

AWS에 서버를 띄우면서 Docker로 앱을 실행했다. 그때는 컨테이너가 작은 서버 같은 것이라고만 생각했다. 그런데 VM과 무엇이 다른지 정리해보니, 관제에서 봐야 할 자리가 달라지는 이유가 보였다.

핵심은 하나다. VM은 운영체제를 통째로 올리고, 컨테이너는 호스트의 커널을 공유한다.

용어를 먼저 풀어둔다.

- **호스트**: 컨테이너나 VM이 실제로 돌아가는 서버다.
- **커널**: 운영체제의 중심 부분이다. 프로세스와 메모리, 파일 접근을 실제로 처리한다.
- **VM(가상 머신)**: 서버 안에 만든 가상의 컴퓨터다. 안에 운영체제가 따로 들어간다.
- **컨테이너**: 앱과 실행에 필요한 파일을 묶어 격리해서 실행하는 단위다. 운영체제 전체는 들어가지 않는다.
- **컨테이너 탈출**: 컨테이너 안에서 호스트 쪽으로 빠져나오는 것이다.

## 애니메이션으로 먼저 보기

VM과 Docker 구조를 나란히 놓고 구조 차이, 커널 공유, privileged·docker.sock·docker 그룹, 하나가 뚫렸을 때 번지는 범위, 앱·컨테이너·호스트 로그 세 층까지 5개 상황을 단계별로 본다.

<iframe id="docker-vm-animation" src="{{ '/assets/posts/docker-vs-vm-animation.html' | relative_url }}" title="Docker와 VM 차이 애니메이션" style="display:block;width:100%;height:980px;border:1px solid #2a303a;border-radius:6px;background:#0f1216;" loading="lazy"></iframe>
<script>
(function () {
  var frame = document.getElementById('docker-vm-animation');
  if (!frame) return;
  function fit() {
    try {
      var doc = frame.contentDocument;
      if (doc && doc.documentElement) frame.style.height = (doc.documentElement.scrollHeight + 2) + 'px';
    } catch (e) {}
  }
  frame.addEventListener('load', function () {
    fit();
    try {
      var doc = frame.contentDocument;
      if (doc && doc.body && window.ResizeObserver) new ResizeObserver(fit).observe(doc.body);
    } catch (e) {}
  });
  window.addEventListener('resize', fit);
})();
</script>

## 구조가 다르다

VM은 하드웨어 위에 하이퍼바이저가 있고, 그 위에 운영체제가 각각 올라간다. 하이퍼바이저는 VM들을 나눠 관리하는 소프트웨어다.

컨테이너는 다르다. 호스트 운영체제 하나 위에 컨테이너 엔진이 있고, 컨테이너들은 그 커널을 같이 쓴다. 격리는 네임스페이스와 cgroup으로 한다. 네임스페이스는 프로세스·네트워크·파일 시스템을 컨테이너마다 따로 보이게 나누는 기능이고, cgroup은 CPU와 메모리 사용량을 제한하는 기능이다.

```mermaid
flowchart TB
    subgraph VM["VM 방식"]
        direction TB
        VMHW["하드웨어"] --> VMHV["하이퍼바이저"]
        VMHV --> VM1["VM 1<br/>운영체제 따로"]
        VMHV --> VM2["VM 2<br/>운영체제 따로"]
    end
    subgraph CT["컨테이너 방식"]
        direction TB
        CTHW["하드웨어"] --> CTHOST["호스트 운영체제 · 커널 하나"]
        CTHOST --> CT1["컨테이너 1<br/>앱만"]
        CTHOST --> CT2["컨테이너 2<br/>앱만"]
    end
```

그래서 컨테이너가 가볍고 빨리 뜬다. 운영체제를 매번 켜지 않기 때문이다. 대신 경계가 VM보다 얇다. 커널에 빈틈이 있으면 그 커널을 쓰는 컨테이너 전체가 같은 빈틈을 공유한다.

### 한눈에 비교하면

어느 쪽이 무조건 낫다는 얘기가 아니다. 나누는 단위가 달라서 경계의 두께와 봐야 할 로그가 달라진다.

|  | VM | Docker 컨테이너 |
| --- | --- | --- |
| 나누는 단위 | 컴퓨터 한 대를 통째로 | 앱 실행 환경만 |
| 커널 | VM마다 따로 가짐 | 호스트 커널 하나를 같이 씀 |
| 무게와 시작 | 게스트 OS까지 떠서 무겁고 느림 | 앱만 떠서 가볍고 빠름 |
| 경계 | 하이퍼바이저 | 커널의 격리(네임스페이스·cgroup) |
| 하나가 뚫리면 | 그 VM 안에서 멈추는 게 기본 | 설정에 따라 호스트까지 갈 수 있음 |

## 뚫렸을 때 번지는 범위가 다르다

앱 하나가 뚫렸다고 해보자.

VM 안의 앱이 뚫리면 공격자는 그 VM 안에 들어온 것이다. 다른 VM으로 가려면 하이퍼바이저의 빈틈을 또 찾아야 한다. 경계가 두 겹이다.

컨테이너 안의 앱이 뚫리면 공격자는 호스트 커널과 같은 층에 서 있다. 커널 빈틈이나 잘못된 설정을 이용하면 호스트로 빠져나올 수 있다. 호스트에 닿으면 같은 서버의 다른 컨테이너도 같이 위험해진다.

설정 실수도 같은 방향으로 작용한다.

- **privileged 모드**: 컨테이너에 호스트에 가까운 권한을 주는 설정이다. 편하지만 격리가 거의 사라진다.
- **docker.sock 마운트**: Docker를 제어하는 소켓 파일을 컨테이너 안에 넣어주는 것이다. 이게 있으면 컨테이너 안에서 새 컨테이너를 만들 수 있어서 사실상 호스트 관리자 권한과 같다.
- **호스트 폴더 마운트**: 호스트의 폴더를 컨테이너에 그대로 붙이는 것이다. 쓰기 권한까지 있으면 호스트 파일을 고칠 수 있다.
- **docker 그룹**: 이 그룹에 든 사용자는 sudo 없이 Docker를 쓸 수 있다. 컨테이너를 통해 호스트 파일에 닿을 수 있어 관리자 권한에 가깝다.

전부 "편해서 켜는" 설정이다. 켜는 순간 격리 경계가 어디까지 얇아지는지 알고 켜야 한다.

### 직접 눌러보기

상황을 골라보면 어디까지 번지는지, 어디를 봐야 하는지 정리해뒀다.

<style>.docker-btn[aria-pressed="true"]{background:#6ea8fe !important;border-color:#6ea8fe !important;color:#0f1115 !important;}</style>
<div class="docker-demo" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;padding:16px;margin:16px 0;word-break:keep-all;overflow-wrap:break-word;">
  <div style="display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px;">
    <button type="button" class="docker-btn" data-mode="process" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">컨테이너에 낯선 프로세스</button>
    <button type="button" class="docker-btn" data-mode="sock" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">docker.sock을 넣어뒀다</button>
    <button type="button" class="docker-btn" data-mode="priv" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">privileged로 실행 중</button>
    <button type="button" class="docker-btn" data-mode="vm" aria-pressed="false" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">VM 하나가 뚫렸다</button>
    <button type="button" class="docker-reset" style="border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:8px 12px;font-weight:600;cursor:pointer;">초기화</button>
  </div>
  <div aria-live="polite">
    <div class="docker-label" style="font-weight:600;margin-bottom:8px;">상황을 골라보자.</div>
    <ul class="docker-rows" style="margin:0;padding-left:20px;line-height:1.7;"></ul>
    <p class="docker-note" style="margin:12px 0 0;opacity:.75;"></p>
  </div>
</div>
<script>
(function () {
  var root = document.querySelector('.docker-demo');
  if (!root) return;
  var data = {
    process: {
      label: '컨테이너에 낯선 프로세스',
      rows: ['앱 로그와 컨테이너 안에서 도는 프로세스 목록을 먼저 본다.', '평소 없던 셸이나 다운로드 도구가 떠 있으면 침해 신호다.', '호스트 쪽 프로세스 목록에서도 같은 움직임이 보이는지 확인한다.'],
      note: '컨테이너 안만 보면 탈출 여부를 알 수 없다. 호스트 기록과 같이 봐야 한다.'
    },
    sock: {
      label: 'docker.sock을 넣어뒀다',
      rows: ['이 소켓이 있으면 컨테이너 안에서 새 컨테이너를 만들 수 있다.', '호스트 폴더를 붙인 새 컨테이너를 만들면 호스트 파일을 읽고 쓸 수 있다.', '앱이 뚫리는 순간 호스트 관리자 권한까지 같이 넘어간다.'],
      note: '꼭 필요하지 않으면 넣지 않는다. 넣었다면 그 컨테이너는 호스트와 같은 등급으로 본다.'
    },
    priv: {
      label: 'privileged로 실행 중',
      rows: ['privileged는 격리를 대부분 풀어주는 설정이다.', '컨테이너 안에서 호스트 장치와 커널 설정에 닿을 수 있다.', '탈출에 필요한 단계가 그만큼 줄어든다.'],
      note: '필요한 권한만 따로 주는 쪽이 낫다. 전체를 여는 설정은 마지막 수단이다.'
    },
    vm: {
      label: 'VM 하나가 뚫렸다',
      rows: ['공격자는 그 VM의 운영체제 안에 들어온 상태다.', '다른 VM으로 가려면 하이퍼바이저의 빈틈이 추가로 필요하다.', '피해 범위가 그 VM에서 멈출 가능성이 컨테이너보다 크다.'],
      note: '대신 VM은 무겁고 느리게 뜬다. 격리의 두께와 가벼움을 맞바꾸는 구조다.'
    }
  };
  var label = root.querySelector('.docker-label');
  var rows = root.querySelector('.docker-rows');
  var note = root.querySelector('.docker-note');
  var btns = root.querySelectorAll('.docker-btn');
  function reset() {
    label.textContent = '상황을 골라보자.';
    rows.innerHTML = '';
    note.textContent = '';
    btns.forEach(function (b) { b.setAttribute('aria-pressed', 'false'); });
  }
  btns.forEach(function (b) {
    b.addEventListener('click', function () {
      var d = data[b.dataset.mode];
      if (!d) return;
      reset();
      b.setAttribute('aria-pressed', 'true');
      label.textContent = d.label;
      d.rows.forEach(function (r) {
        var li = document.createElement('li');
        li.textContent = r;
        rows.appendChild(li);
      });
      note.textContent = d.note;
    });
  });
  root.querySelector('.docker-reset').addEventListener('click', reset);
})();
</script>

## 관제에서는 어디를 볼까

컨테이너 환경에서 기록은 한곳에 모이지 않는다. 층마다 남는 곳이 다르다.

- **앱 로그**: 로그인 실패, 오류, 평소와 다른 경로 요청이 남는다. 침해의 시작은 여기서 보이는 경우가 많다.
- **컨테이너 로그와 상태**: 컨테이너가 재시작됐는지, 낯선 프로세스가 떴는지 본다. 컨테이너가 지워지면 안의 기록도 같이 사라질 수 있어 밖으로 내보내는 편이 좋다.
- **호스트 기록**: 로그인, sudo 사용, 그룹 변경, 낯선 파일 접근이 남는다. 탈출이 있었는지는 여기서 확인한다.
- **이미지 기록**: 어떤 이미지로 컨테이너를 만들었는지, 이미지가 바뀐 적이 있는지 본다. 이미지가 오염되면 새로 띄울 때마다 같은 문제가 반복된다.

탐지 지점도 이 층을 따라간다. 앱에서 이상한 요청이 보이고, 컨테이너에서 낯선 프로세스가 뜨고, 호스트에서 권한 변경이 이어지면 하나의 사건으로 연결된다. 한 층만 보면 각각은 작은 신호로 지나치기 쉽다.

차단 지점은 설정 쪽에 있다. privileged를 끄고, docker.sock을 넣지 않고, 호스트 폴더 마운트는 읽기 전용으로 좁히고, docker 그룹에 누가 들었는지 확인하는 것이다. 전부 사고 전에 정하는 것들이다.

## 내가 챙길 것

- 컨테이너는 커널을 공유한다. 가벼운 대신 경계가 얇다는 것을 먼저 기억한다.
- privileged와 docker.sock 마운트는 호스트 권한을 주는 설정으로 취급한다.
- docker 그룹 멤버를 관리자 목록처럼 관리한다.
- 로그는 컨테이너 밖으로 내보낸다. 컨테이너가 사라져도 기록은 남아야 한다.
- 이상 신호는 앱, 컨테이너, 호스트 세 층을 이어서 본다. 한 층만으로 판단하지 않는다.
- 이미지가 어디서 왔고 바뀐 적이 있는지 확인한다.
- CPU·메모리 제한을 건다. 제한이 없으면 컨테이너 하나가 자원을 다 써서 옆 컨테이너까지 느려진다.
- 호스트 커널도 같이 업데이트한다. 이미지만 새로 올려도 같이 쓰는 커널이 옛것이면 그 구멍은 그대로 남는다.

컨테이너가 나쁘다는 이야기가 아니다. 구조를 알면 어디가 얇은지 보이고, 얇은 곳을 설정으로 보완하고 기록으로 지켜보면 된다. AWS 글에서 Docker를 실행하면서 지나쳤던 부분을 이번에 따로 정리한 이유다.
