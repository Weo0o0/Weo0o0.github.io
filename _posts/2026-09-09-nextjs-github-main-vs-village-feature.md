---
layout: post
title: "Next.js와 GitHub: main 안정본과 3D 마을 실험 브랜치를 나눈 기록"
description: "새 저장소에 main 안정본과 3D 마을 실험 브랜치를 나누고, 질문과 답을 주고받으며 Git 개념을 정리한 기록이다."
categories: [git]
tags: [git, main, branch, pr, revert, feature-flag, interview]
toc: true
mermaid: true
date: 2026-09-09 21:00:00 +0900
---

## 1. 도입

> 새 GitHub 저장소에 안정본(`main`)과 3D 마을 실험본(브랜치)을 나눠 올렸다. 그 과정에서 Git 용어, PR, revert, 404 원인을 질문하고 답하면서 정리했다.
{: .wn-lede }

### 당시 목표
- 옛 저장소(`Reptilia_MS`)에서 새 저장소 `Reptilia_Management_System`으로 옮기기
- 기존 이용자 페이지는 그대로 두고, `/village` 3D 마을만 따로 실험하기
- GitHub가 낯설어서, "올렸으면 끝"이 아니라 의심하고 확인한 뒤 조치하는 습관을 들이기

기존 페이지는 그대로 운영하고, 3D 마을은 별도 브랜치에서만 작업하는 방식이다.

```mermaid
flowchart TB
  subgraph done [이번_작업]
    NewRepo[새_GitHub_저장소]
    Main[main_안정본]
    Feat[feature_gecko_village_3d]
    NewRepo --> Main
    NewRepo --> Feat
  end
  subgraph learn [이번_학습]
    Q[질문]
    A[내_답변]
    F[점수와_모범_답]
    Q --> A --> F
  end
  done --> learn
```

---

## 2. 막혔던 지점

막힌 이유는 명령어를 몰라서가 아니라, 개념이 서로 섞여 있어서였다.

| 증상처럼 보이는 것 | 실제 원인에 가까운 것 |
|-------------------|----------------------|
| 새 저장소가 비어 있음 | 비교 기준인 `main`이 없으면 PR이 흔들린다 |
| 브랜치 이름에 village가 있음 | 안에 다른 커밋과 파일이 섞여 있을 수 있다 |
| `/village` 404 | 코드 버그보다 브랜치와 플래그를 먼저 확인해야 한다 |
| `git add .` 후 커밋 | push 전이면 커밋을 취소하고 다시 고르는 게 안전하다 |
| Merge 후 revert | 원격만 바뀌고, pull하지 않은 PC는 옛 상태 그대로다 |

```mermaid
flowchart LR
  Suspect[의심]
  Check[확인]
  Act[조치]
  Suspect --> Check --> Act
```

---

## 3. 해결 과정

### 3-1. 실제로 한 일

**이전 — 옛 저장소**

```text
origin  https://github.com/Weo0o0/Reptilia_MS.git
```

**이후 — 새 저장소, 브랜치 분리**

```text
origin  https://github.com/Weo0o0/Reptilia_Management_System.git
```

순서:
1. `main`을 push해 빈 저장소에 기준을 만든다.
2. 마을 파일만 커밋한다. (`feat(village): add isolated /village 3D lab behind feature flag`)
3. `feature/gecko-village-3d` 브랜치를 push한다.

마을 페이지를 켜고 끄는 환경 변수는 이렇다.

```bash
NEXT_PUBLIC_ENABLE_VILLAGE_3D=1
```

```ts
export function isVillage3dEnabled(): boolean {
  return process.env.NEXT_PUBLIC_ENABLE_VILLAGE_3D === "1";
}
```

---

### 3-2. 질문과 답 정리

아래는 이 과정에서 주고받은 질문과 답이다.

#### 라운드 A — 왜 `main`을 먼저 올리는가, 마을만 합치려면?

**질문 A1.** 새 저장소가 비었을 때 왜 `main`을 먼저 push하는가?
**내 답.** `main`을 먼저 올려 기준을 만들어야 안전하다.
**점수.** 약 70 — 방향은 맞다. "비교 기준"까지 말하면 더 좋다.
**모범 답.** 빈 저장소에서는 `main`을 공식 기준선으로 둔다. 그래야 이후 PR에서 실험 브랜치와 차이를 비교할 수 있다.

**질문 A2.** 브랜치에 마을과 다른 커밋이 섞이면 PR에서 무엇을 보고, 마을만 합치려면 어떻게 하는가?
**내 답.** PR에서 다른 브랜치 작업을 볼 수 있다. 마을만 합치려면 다른 브랜치에서 마을을 PR해 `main`에 푸시한다.
**점수.** 약 45 — PR과 push를 혼동했다. "다른 브랜치에서 PR"은 마을만 합치는 방법이 아니다.
**모범 답.** PR은 `main`과 비교한 이 브랜치 전체의 차이를 보여준다. 섞였으면 Files changed를 확인한 뒤, `main`에서 마을만 담은 새 브랜치를 만들어 다시 PR한다.

---

#### 라운드 B — Files changed에 파일이 수백 개, 이미 통째로 Merge한 경우

**질문 B1.** 마을 말고 관리자·홈 파일이 수백 개 보이면?
**내 답.** 수백 개가 정말 `/village` 관련인지 의심한다.
**점수.** 약 65 — 의심하는 건 좋다. `git log`와 `git diff`로 확인하고 Merge를 보류하는 것까지 말해야 한다.
**모범 답.** 다른 기능 커밋이 섞인 것으로 의심하고, log와 diff로 확인한다. Merge하지 말고 마을만 담은 브랜치로 다시 PR한다.

**질문 B2.** 이미 통째로 Merge한 뒤 마을만 남기고 싶으면?
**내 답.** 서비스가 안 돌고 파일 연결이 끊겨 프로젝트가 망할 확률이 매우 높다.
**점수.** 약 40 — 너무 단정적이다. 항상 망하는 게 아니라, 원치 않은 변경이 정식본에 남는 게 문제다.
**모범 답.** 로그로 합쳐진 범위를 확인하고, 가능하면 Merge를 revert한 뒤 마을만 다시 PR한다. 감으로 파일을 대량 삭제부터 하지 않는다.

---

#### 라운드 C — revert 후 다른 컴퓨터

**질문 C.** `git revert`로 Merge를 되돌리면, 이미 그 `main`을 pull한 사람 PC는 어떻게 되는가? 팀에 뭐라고 알려야 하는가?
**내 답.** 여러 경로 파일이 섞여 있어 영향을 줄 수 있다. Merge 전에 미리 되돌릴 테니 며칠, 몇 시간 전까지 준비하라고 한다.
**점수.** 약 60 — 공지와 시간 여유는 좋다. 다만 질문은 revert 이후인데 답은 Merge 전 공지에 가깝다.
**모범 답.** revert는 GitHub의 `main`만 최신으로 바꾼다. pull하지 않은 로컬은 옛 상태 그대로다. 즉시 pull하라고 알리고, 진행 중인 작업과 충돌할 수 있음을 공유한다. 앞으로는 그 Merge를 기준으로 새 작업을 시작하지 않게 한다.

공지 예시:

```text
main에서 해당 Merge를 revert 했습니다.
지금 main을 pull 받아 주세요.
실험 브랜치 위 작업이 있으면 알려 주세요.
마을만 다시 깔끔한 PR로 올릴 예정입니다.
```

---

#### 라운드 D — 잘못된 커밋(push 전), `/village` 404

**질문 D1.** `git add .`로 홈·관리자까지 커밋했는데 아직 push 전이면?
**내 답.**
1. 의심: `add .`로 마을과 무관한 파일이 섞였는지 본다.
2. 확인: 커밋한 파일이 기능에 쓰이는지 본다.
3. 조치: 불필요하면 제거하거나 수정한다.
**점수.** 약 70 — 의심하는 방향은 좋다. push 전에는 soft reset 후 다시 고르는 게 정석이다.
**모범 답.**

```bash
git reset --soft HEAD~1   # 커밋만 취소, 파일은 유지
# 마을 경로만 다시 git add
git commit -m "feat(village): ..."
```

**질문 D2.** 동료는 `main`에서 정상인데 나는 `/village`가 404이고, 코드는 feature 브랜치에 있으면?
**내 답.** 환경을 맞춘다. village에서 작업하는데 feature 환경에서 사이트가 되면 문제다.
**점수.** 약 45 — 환경을 통일하는 방향 자체는 틀리지 않지만, 여기서 핵심은 브랜치와 플래그다. 동료의 `main`이 정상인 건 자연스러울 수 있다.
**모범 답.** (1) `git branch`로 마을 브랜치인지 확인한다. (2) `.env.local`에 `NEXT_PUBLIC_ENABLE_VILLAGE_3D=1`이 있는지 확인하고 dev 서버를 재시작한다.

```mermaid
flowchart TD
  Q404["/village_404"]
  B{브랜치가_feature인가}
  F{플래그가_1인가}
  Ok[마을_페이지_표시]
  Q404 --> B
  B -->|아니오| Checkout[checkout_feature]
  B -->|예| F
  F -->|아니오| Env[env_local에_1_후_재시작]
  F -->|예| Ok
  Checkout --> F
  Env --> Ok
```

---

### 3-3. 점수 정리

| 라운드 | 주제 | 점수(대략) | 한 줄 피드백 |
|--------|------|------------|--------------|
| A1 | main 먼저 | 70 | 기준선까지 말하면 완성 |
| A2 | 마을만 PR | 45 | PR과 push 구분, 마을만 담은 새 브랜치 |
| B1 | Files 수백 개 | 65 | log/diff 확인과 Merge 보류 |
| B2 | 통째 Merge | 40 | 망한다는 단정 대신 revert 전략 |
| C | revert 공지 | 60 | pull, 옛 로컬, 충돌 가능성을 명시 |
| D1 | add . 실수 | 70 | soft reset이 정석 |
| D2 | 404 | 45 | 브랜치와 플래그를 먼저 확인 |

처음에는 용어가 섞였고, 갈수록 의심하는 방향이 좋아졌다. 남은 과제는 조치 문장에 구체적인 명령어나 설정 이름을 넣는 것이다.

---

## 4. 배운 점

### 개념 정리
`main`은 기준선, 브랜치는 따로 작업하는 공간, 커밋은 변경 기록, push는 원격에 올리기, PR은 검토 요청, Merge는 합치기, revert는 되돌리는 기록을 추가하는 것이다. Next.js에서는 `/village`를 새 경로로 추가하면 기존 페이지 경로를 깨지 않고 확장할 수 있다.

### 성능과 리스크
3D와 실험 코드는 플래그와 브랜치로 분리해 목록 페이지 성능에 영향을 주지 않게 한다. `git add .` 실수와 섞인 Merge의 비용은 실행 오류만이 아니라 리뷰, 롤백, 팀 동기화에 드는 시간이다.

### 실무 관례
PR에서는 브랜치 이름보다 Files changed를 본다. 잘못 합쳤으면 파일을 막 삭제하기보다 범위 확인, revert, 재PR 순서로 간다. 위험한 조작 뒤에는 한 줄 공지와 pull 요청이 협업의 기본이다.

### 내가 챙길 것 3가지
1. 답은 항상 의심, 확인, 조치 세 줄로 쓴다.
2. push 전 실수는 soft reset, push 후 공용 main은 revert와 공지로 처리한다.
3. "안 보여요"는 코드보다 먼저 브랜치와 환경 변수를 의심한다.
