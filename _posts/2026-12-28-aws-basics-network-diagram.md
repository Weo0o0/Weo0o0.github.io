---
layout: post
title: "AWS 기초와 네트워크 구성도, 왕초보를 위한 정리"
description: "AWS와 클라우드 인프라를 처음 접하는 사람을 위해 IAM, VPC, 서브넷, 라우팅, 보안 그룹, EC2, RDS, Parameter Store, ECR을 네트워크 구성도와 애니메이션, 오디오 내레이션으로 풀어 정리했다."
categories: [security]
tags: [aws, 클라우드, vpc, iam, ec2, rds, ecr, parameter-store, 보안-관제, 네트워크]
toc: true
mermaid: true
date: 2026-12-28 21:31:00 +0900
---

> AWS를 처음 보면 서버를 만드는 일처럼 보이지만, 실제로는 권한, 네트워크 구역, 문 규칙, 기록이 남는 자리를 차례로 정하는 일이다.
{:.wn-lede}

이 글은 AWS와 클라우드 인프라를 아예 처음 접하는 사람을 기준으로 썼다. 용어를 이미 안다고 가정하지 않는다. 각 파트마다 먼저 쉬운 말로 원리를 설명하고, 네트워크 구성도에서 그 개념이 어디에 있는지 보여주고, 마지막에 보안 관제에서 무엇을 보고 어디서 막는지를 정리한다.

글의 우선순위는 세 가지다.

1. **AWS 기초 개념**을 이해한다.
2. **네트워크 구성도**를 보면서 개념의 위치와 연결을 이해한다.
3. **보안 관제 지점**에서 탐지, 로그, 차단, 방어를 연결한다.

## 애니메이션과 오디오로 먼저 보기

아래 화면에서 핵심 문장 10개를 오디오로 듣고, 네트워크 구성도에서 여섯 가지 길을 골라 보고, 용어에 마우스를 올려 원리와 이유를 확인할 수 있다.

<div id="aws-animation-wrap" style="position:relative;width:100%;max-width:100%;background:#0e1219;border:1px solid #2a303a;border-radius:6px;overflow:hidden;">
  <button id="aws-animation-fullscreen" type="button" aria-label="애니메이션 전체보기" style="position:absolute;top:10px;right:10px;z-index:3;min-height:44px;padding:0 16px;border:1px solid #2a303a;border-radius:6px;background:#161a20;color:#e6e8eb;font:600 14px/1 system-ui,sans-serif;cursor:pointer;">전체보기</button>
  <iframe id="aws-animation-frame" src="{{ '/assets/posts/aws-network-animation.html' | relative_url }}" title="AWS 기초와 네트워크 구성도 애니메이션" style="display:block;width:100%;max-width:100%;height:min(900px,85dvh);min-height:560px;border:0;background:#0e1219;" loading="lazy" scrolling="yes" allow="fullscreen" allowfullscreen></iframe>
</div>
<style>
#aws-animation-wrap{width:100%!important;max-width:100%!important;}
#aws-animation-frame{width:100%!important;max-width:100%!important;}
#aws-animation-wrap.aws-animation-expanded{position:fixed!important;inset:0!important;z-index:9999!important;width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;max-height:none!important;margin:0!important;border:0!important;border-radius:0!important;background:#0e1219!important;overflow:hidden!important;}
#aws-animation-wrap.aws-animation-expanded #aws-animation-frame{position:absolute!important;inset:0!important;width:100%!important;max-width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;border:0!important;overflow:auto!important;-webkit-overflow-scrolling:touch;}
#aws-animation-wrap:fullscreen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;max-height:none!important;margin:0!important;border:0!important;border-radius:0!important;background:#0e1219!important;overflow:hidden!important;}
#aws-animation-wrap:fullscreen #aws-animation-frame{position:absolute!important;inset:0!important;width:100%!important;max-width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;border:0!important;overflow:auto!important;-webkit-overflow-scrolling:touch;}
#aws-animation-wrap:-webkit-full-screen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;max-height:none!important;margin:0!important;border:0!important;border-radius:0!important;background:#0e1219!important;overflow:hidden!important;}
#aws-animation-wrap:-webkit-full-screen #aws-animation-frame{position:absolute!important;inset:0!important;width:100%!important;max-width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;border:0!important;overflow:auto!important;-webkit-overflow-scrolling:touch;}
#aws-animation-frame:fullscreen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;}
#aws-animation-frame:-webkit-full-screen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;}
@media (max-width:640px){#aws-animation-frame{min-height:min(720px,85dvh);}#aws-animation-fullscreen{top:8px;right:8px;}}
</style>
<script>
(function(){
  var wrap=document.getElementById('aws-animation-wrap');
  var frame=document.getElementById('aws-animation-frame');
  var btn=document.getElementById('aws-animation-fullscreen');
  if(!wrap||!frame||!btn)return;
  var prevBodyOverflow='',prevHtmlOverflow='',nativeEntered=false,restoreGen=0;
  function nativeFull(){return document.fullscreenElement===wrap||document.webkitFullscreenElement===wrap;}
  function frameFull(){return document.fullscreenElement===frame||document.webkitFullscreenElement===frame;}
  function isFull(){return nativeFull()||wrap.classList.contains('aws-animation-expanded');}
  function sync(){btn.textContent=isFull()?'전체보기 닫기':'전체보기';btn.setAttribute('aria-label',isFull()?'애니메이션 전체보기 닫기':'애니메이션 전체보기');}
  /* ESC 종료 뒤 wrap/iframe 너비를 100%로 강제 복원한다.
     px 인라인 너비를 남기지 않고, 늦게 오는 resize에도 다시 맞춘다. */
  function restoreLayout(force){
    if(!force&&(nativeFull()||frameFull()))return;
    wrap.classList.remove('aws-animation-expanded');
    [wrap,frame].forEach(function(el){
      ['height','min-height','max-height','top','left','right','bottom','position','inset'].forEach(function(k){el.style.removeProperty(k);});
      el.style.setProperty('width','100%','important');
      el.style.setProperty('max-width','100%','important');
    });
    wrap.style.setProperty('position','relative','important');
    frame.style.setProperty('display','block','important');
    frame.style.setProperty('height','min(900px,85dvh)','important');
    document.body.style.overflow=prevBodyOverflow;
    document.documentElement.style.overflow=prevHtmlOverflow;
    void wrap.offsetWidth; void frame.offsetWidth;
    sync();
  }
  function restoreSoon(){
    var gen=++restoreGen;
    function run(){if(gen===restoreGen)restoreLayout(true);}
    run();
    requestAnimationFrame(run);
    [60,300,1000].forEach(function(ms){setTimeout(run,ms);});
  }
  function open(){
    restoreGen++;
    prevBodyOverflow=document.body.style.overflow;
    prevHtmlOverflow=document.documentElement.style.overflow;
    document.body.style.overflow='hidden';
    document.documentElement.style.overflow='hidden';
    wrap.classList.add('aws-animation-expanded');
    sync();
    var req=wrap.requestFullscreen||wrap.webkitRequestFullscreen;
    if(req){try{var p=req.call(wrap);if(p&&p.catch)p.catch(function(){sync();});}catch(e){}}
  }
  function close(){
    var wasNative=nativeFull();
    nativeEntered=false;
    wrap.classList.remove('aws-animation-expanded');
    btn.textContent='전체보기';btn.setAttribute('aria-label','애니메이션 전체보기');
    restoreSoon();
    if(wasNative){
      if(document.exitFullscreen&&document.fullscreenElement)document.exitFullscreen().catch(function(){});
      else if(document.webkitExitFullscreen&&document.webkitFullscreenElement)document.webkitExitFullscreen();
    }
  }
  btn.addEventListener('click',function(){isFull()?close():open();});
  function onFs(){
    if(nativeFull()){nativeEntered=true;wrap.classList.add('aws-animation-expanded');sync();}
    else if(frameFull()){sync();}
    else{nativeEntered=false;restoreSoon();}
  }
  document.addEventListener('fullscreenchange',onFs);
  document.addEventListener('webkitfullscreenchange',onFs);
  window.addEventListener('resize',function(){if(!isFull()&&!frameFull())restoreLayout();});
  window.addEventListener('orientationchange',function(){if(!isFull())restoreSoon();});
  if(window.visualViewport){window.visualViewport.addEventListener('resize',function(){if(!isFull()&&!frameFull())restoreLayout();});}
  window.addEventListener('message',function(e){if(e.data==='aws-animation-restore'&&!isFull()&&!frameFull())restoreSoon();});
  document.addEventListener('keydown',function(e){if(e.key!=='Escape')return;if(nativeFull()){nativeEntered=false;setTimeout(restoreSoon,0);setTimeout(restoreSoon,120);}else if(isFull())close();else restoreSoon();});
  window.addEventListener('pagehide',function(){restoreLayout(true);});
  window.addEventListener('pageshow',function(){if(!nativeFull()&&!frameFull())restoreSoon();});
  window.addEventListener('focus',function(){if(!nativeFull()&&!frameFull()&&btn.textContent!=='전체보기')restoreSoon();});
  document.addEventListener('visibilitychange',function(){if(!document.hidden&&!nativeFull()&&!frameFull())restoreSoon();});
  sync();
})();
</script>

## 파트 안내

- **파트 0**: 클라우드와 AWS가 무엇인지
- **파트 1**: IAM, 누가 무엇을 할 수 있는가
- **파트 2**: VPC와 서브넷, 어디에 둘 것인가
- **파트 3**: 라우팅과 인터넷 게이트웨이, 길이 어떻게 정해지는가
- **파트 4**: 보안 그룹, 문 앞에서 누가 통과하는가
- **파트 5**: EC2와 Session Manager, 서버와 접속
- **파트 6**: Docker와 소스 코드, 앱을 어떻게 실행하는가
- **파트 7**: RDS, 데이터베이스를 왜 따로 두는가
- **파트 8**: Parameter Store, 비밀값을 어디에 두는가
- **파트 9**: ECR과 운영 설정, 배포와 실행 권한 나누기
- **파트 10**: API 검증과 보안 관제 지점 모아보기

---

# 파트 0. 클라우드와 AWS 기초

## 클라우드란 무엇인가

**클라우드**는 남의 큰 컴퓨터 자원을 빌려 쓰는 방식이다. 집에 서버 컴퓨터를 사서 켜두는 대신, 데이터센터에 있는 컴퓨터의 일부를 빌린다.

처음에는 “서버를 빌린다”는 말만 이해하면 된다. 그런데 실제 서비스는 서버 한 대만으로 끝나지 않는다. 사용자가 접속할 길, 데이터를 저장할 곳, 비밀값을 보관할 곳, 누가 관리할 수 있는지를 함께 정해야 한다.

**AWS**는 그런 자원과 서비스를 빌려주는 대표 클라우드다. AWS 안에는 서버를 빌리는 EC2, 데이터베이스를 맡기는 RDS, 권한을 정하는 IAM처럼 역할이 나뉜 서비스가 많다.

## 왜 서비스를 나눠서 쓰는가

한 대의 컴퓨터에 모든 것을 넣을 수도 있다. 앱도 돌리고, 데이터베이스도 두고, 파일도 저장할 수 있다. 처음에는 단순해 보인다. 하지만 문제가 생기면 어디가 원인인지 찾기 어렵고, 한 부분이 뚫리면 전체가 같이 위험해진다.

서비스를 나누는 이유는 세 가지다.

- **역할을 분명히 하기 위해**: 서버는 요청을 처리하고, 데이터베이스는 데이터를 지킨다.
- **권한을 좁히기 위해**: 앱 서버가 데이터베이스를 읽을 수는 있어도, AWS 전체를 바꿀 수는 없게 한다.
- **기록을 남기기 위해**: 누가 접속했고, 어떤 설정을 읽었고, 어떤 이미지를 올렸는지 따로 확인할 수 있다.

보안 관제에서는 이 분리가 중요하다. 구조가 나뉘어 있으면 이상한 일이 생겼을 때 어느 구간에서 시작됐는지 좁혀볼 수 있다.

## 전체 네트워크 구성도 먼저 보기

아래 구성도는 이 글 전체의 지도다. 처음부터 모든 상자를 외울 필요는 없다. 왼쪽은 인터넷, 가운데는 내가 만든 네트워크 구역, 오른쪽은 AWS가 관리하는 서비스라고만 보면 된다.

```mermaid
flowchart LR
    subgraph Internet["인터넷"]
        User["사용자 PC"]
        GitHub["GitHub<br/>소스 코드 저장소"]
    end

    subgraph VPC["VPC · 내 전용 네트워크"]
        IGW["인터넷 게이트웨이<br/>인터넷과 닿는 문"]
        subgraph Public["퍼블릭 서브넷"]
            SGAPI["보안 그룹 API<br/>TCP 8000"]
            EC2["EC2<br/>Docker · 도서 API"]
            SGAPI --> EC2
        end
        subgraph Private["프라이빗 서브넷"]
            SGRDS["보안 그룹 DB<br/>TCP 5432"]
            RDS["RDS PostgreSQL<br/>퍼블릭 액세스 끔"]
            SGRDS --> RDS
        end
        IGW --> SGAPI
        EC2 -->|"5432 · SSL"| SGRDS
    end

    subgraph AWSManaged["AWS 관리 서비스"]
        IAM["IAM 역할"]
        SSM["Session Manager"]
        PS["Parameter Store"]
        KMS["KMS"]
        ECR["ECR"]
    end

    User -->|"8000"| IGW
    EC2 -.->|"소스 복제"| GitHub
    IAM -.->|"권한 연결"| EC2
    SSM -->|"관리 접속"| EC2
    EC2 -.->|"설정 읽기"| PS
    PS -.-> KMS
    EC2 -.->|"이미지 가져오기"| ECR
```

구성도를 읽는 순서는 이렇다.

1. 사용자는 인터넷에서 들어온다.
2. 인터넷 게이트웨이를 지나 퍼블릭 서브넷의 EC2에 닿는다.
3. EC2 안의 도서 API가 프라이빗 서브넷의 RDS에 접속한다.
4. IAM, Session Manager, Parameter Store, ECR은 서버 옆에서 권한, 접속, 비밀값, 이미지를 맡는다.



### 용어 다시 보기

- **클라우드**: 인터넷 너머의 컴퓨터 자원을 빌려 쓰는 방식이다.
- **AWS**: 서버, 네트워크, 데이터베이스, 권한 서비스를 빌려주는 클라우드다.
- **구성도**: 서비스와 연결 길을 한 장으로 그린 지도다.

---

# 파트 1. IAM, 누가 무엇을 할 수 있는가

## IAM이란 무엇인가

**IAM**은 AWS의 권한 관리 서비스다. 쉽게 말해 “누가, 무엇을, 어디까지 할 수 있는가”를 정한다.

사람만 권한을 갖는 것이 아니다. 서버도 권한을 가질 수 있다. 도서 API 서버는 Parameter Store에서 설정을 읽어야 하고, ECR에서 이미지를 가져와야 한다. 이런 일을 하려면 서버에게도 허용된 행동 목록이 필요하다.

## 역할과 정책

**역할**은 권한 묶음이다. EC2에 역할을 연결하면, EC2 안에서 도는 프로그램이 그 역할의 권한으로 AWS 서비스를 부를 수 있다.

**정책**은 허용 규칙을 적은 문서다. 예를 들어 “Parameter Store 값을 읽을 수 있다”, “ECR 이미지를 가져올 수 있다” 같은 규칙이 정책에 들어간다.

이번 구성에서 EC2 역할에 붙인 권한은 크게 세 가지다.

- Session Manager로 접속할 수 있게 하는 권한
- ECR에서 이미지를 가져오기만 하는 권한
- Parameter Store에서 이 앱의 설정만 읽는 권한

여기서 중요한 말은 “만”이다. 이미지를 가져오기만 하고 올리지는 못한다. 설정을 읽기만 하고 바꾸지는 못한다. 이 앱의 설정만 읽고 다른 앱 설정은 읽지 못한다.

## 최소 권한 원리

**최소 권한**은 필요한 것만 주는 원칙이다.

처음에는 권한을 넓게 주면 편하다. 오류가 덜 나고 설정도 쉽다. 하지만 편한 만큼 위험도 커진다. 서버 하나가 잘못되면 그 서버 권한으로 할 수 있는 모든 일이 위험해진다.

그래서 권한은 질문을 바꿔서 정한다.

- 이 서버가 꼭 해야 하는 일은 무엇인가?
- 읽기로 충분한데 쓰기까지 주고 있지는 않은가?
- 이 앱 것만 필요한데 전체를 열고 있지는 않은가?
- 잠깐만 필요한 권한을 계속 열어두고 있지는 않은가?

## 보안 관제 지점

- **탐지 지점**: IAM 역할로 호출되는 AWS API다. 평소 부르지 않던 서비스를 부르면 이상 신호로 볼 수 있다.
- **로그**: **CloudTrail**에 API 호출 기록이 남는다.
- **차단 지점**: 정책 자체다. 허용 목록에 없는 행동은 처음부터 거부된다.
- **방어 관점**: 권한을 좁히면 문제가 생겨도 피해 범위를 줄일 수 있다.



### 용어 다시 보기

- **IAM**: AWS 권한 관리 서비스다.
- **역할**: 서버나 서비스가 맡는 권한 묶음이다.
- **정책**: 허용과 거부를 적은 규칙 문서다.
- **최소 권한**: 꼭 필요한 권한만 주는 원칙이다.
- **CloudTrail**: AWS API 호출 기록을 남기는 서비스다.

---

# 파트 2. VPC와 서브넷, 어디에 둘 것인가

## VPC란 무엇인가

**VPC**는 AWS 안에 만드는 전용 네트워크다. 건물로 비유하면 내가 빌린 층 전체라고 볼 수 있다. 그 안에 방을 나누고, 문을 정하고, 누가 어느 방까지 갈 수 있는지 정한다.

VPC가 없으면 자원이 어디에 놓이는지, 어떤 길로 닿는지 설명하기 어렵다. VPC를 만들면 네트워크의 경계가 생긴다.

## 서브넷이란 무엇인가

**서브넷**은 VPC 안을 나눈 구역이다.

이번 구성에서는 서브넷을 두 종류로 나눴다.

- **퍼블릭 서브넷**: 인터넷과 닿을 수 있는 구역이다. 사용자가 접속해야 하는 EC2를 둔다.
- **프라이빗 서브넷**: 인터넷에서 직접 닿을 수 없는 구역이다. 데이터베이스인 RDS를 둔다.

여기서 “퍼블릭”은 아무나 들어올 수 있다는 뜻이 아니다. 인터넷으로 가는 길이 있다는 뜻이다. 실제로 누가 통과할 수 있는지는 보안 그룹이 다시 정한다.

“프라이빗”은 길이 없다는 뜻에 가깝다. 규칙으로 막는 것보다 강하다. 길이 없으면 연결 자체가 성립하지 않는다.

## 가용 영역

**가용 영역**은 물리적으로 떨어진 데이터센터 묶음이다. 서브넷을 서로 다른 가용 영역에 나누면 한 곳의 장애 영향을 줄일 수 있다.

왕초보 단계에서는 “한 건물에만 몰아두지 않는다” 정도로 이해하면 된다. 실제 운영에서는 데이터베이스와 서버를 어느 영역에 둘지 더 꼼꼼히 정한다.

## 왜 데이터베이스를 프라이빗에 두는가

데이터베이스에는 사용자 정보, 도서 정보, 대출 기록처럼 중요한 데이터가 들어간다. 사용자는 데이터베이스에 직접 접속할 필요가 없다. 사용자는 API 서버에 요청하고, API 서버가 데이터베이스에 물어본다.

그래서 데이터베이스는 인터넷에서 직접 닿지 않는 곳에 둔다. 닿을 수 있는 길을 API 서버 하나로 줄이는 것이다.

## 보안 관제 지점

- **탐지 지점**: 인터넷에서 퍼블릭 서브넷으로 들어오는 연결이다.
- **로그**: **VPC 흐름 로그**를 켜면 연결 시도와 거부 기록을 볼 수 있다.
- **차단 지점**: 프라이빗 서브넷으로 가는 길 자체가 없는 구조다.
- **방어 관점**: 닿을 수 있는 곳을 줄이면 봐야 할 곳도 줄고, 이상한 연결도 더 잘 보인다.



### 용어 다시 보기

- **VPC**: AWS 안에 만드는 전용 네트워크다.
- **서브넷**: VPC 안을 나눈 구역이다.
- **퍼블릭 서브넷**: 인터넷으로 가는 길이 있는 구역이다.
- **프라이빗 서브넷**: 인터넷에서 직접 닿을 수 없는 구역이다.
- **가용 영역**: 물리적으로 떨어진 데이터센터 묶음이다.

---

# 파트 3. 라우팅과 인터넷 게이트웨이

## 라우팅이란 무엇인가

**라우팅**은 길을 정하는 규칙이다. 네트워크에서는 데이터가 목적지 주소를 보고 이동한다. 그때 “이 주소로 가려면 어느 문으로 나가야 하는가”를 정하는 표가 라우팅 테이블이다.

**라우팅 테이블**은 목적지와 다음 길을 적어둔 표다.

## 인터넷 게이트웨이

**인터넷 게이트웨이**는 VPC와 인터넷을 잇는 문이다.

퍼블릭 서브넷의 라우팅 테이블에는 보통 이런 규칙이 들어간다.

```text
0.0.0.0/0 → 인터넷 게이트웨이
```

`0.0.0.0/0`은 모든 주소라는 뜻이다. VPC 안에서 찾을 수 없는 주소로 갈 때는 인터넷 게이트웨이 쪽으로 보내라는 규칙이다.

프라이빗 서브넷의 라우팅 테이블에는 이 규칙이 없다. 그래서 프라이빗 구역은 인터넷과 직접 통신하지 못한다.

## 길과 문 규칙은 다르다

초보자가 자주 헷갈리는 부분이 있다. 라우팅은 길이고, 보안 그룹은 문 앞 검사다.

- 길이 없으면 아예 닿지 못한다.
- 길이 있어도 문 규칙에서 막힐 수 있다.
- 길이 있고 문 규칙도 통과해야 실제 연결이 된다.

데이터베이스를 프라이빗에 두는 것은 길 자체를 없애는 방어다. 보안 그룹으로 막는 것은 길이 있어도 통과 조건을 거는 방어다. 둘을 같이 쓰면 한 겹이 실수해도 다른 겹이 남는다.

## 보안 관제 지점

- **탐지 지점**: 인터넷 게이트웨이를 지나는 연결과 퍼블릭 서브넷 경계다.
- **로그**: VPC 흐름 로그를 켜면 출발 IP, 목적지 IP, 포트, 허용과 거부 여부를 볼 수 있다.
- **차단 지점**: 라우팅 테이블이다. 프라이빗 구역으로 가는 인터넷 길이 없으면 연결이 만들어지지 않는다.
- **방어 관점**: 길 구조를 먼저 나누면 보안 그룹 규칙을 잘못 써도 데이터베이스가 바로 인터넷에 열리지 않는다.



### 용어 다시 보기

- **라우팅**: 데이터가 갈 길을 정하는 규칙이다.
- **라우팅 테이블**: 목적지와 다음 길을 적어둔 표다.
- **인터넷 게이트웨이**: VPC와 인터넷을 잇는 문이다.
- **`0.0.0.0/0`**: 모든 주소를 뜻하는 표기다.

---

# 파트 4. 보안 그룹, 문 앞에서 검사하기

## 보안 그룹이란 무엇인가

**보안 그룹**은 서버 앞의 방화벽 규칙이다.

**포트**는 프로그램이 기다리는 문 번호다. 같은 서버라도 어떤 프로그램에 접속하는지는 포트로 구분한다.

이번 구성의 문은 두 개다.

- 도서 API: TCP 8000
- PostgreSQL 데이터베이스: TCP 5432

## 인바운드와 아웃바운드

**인바운드**는 들어오는 연결이다. **아웃바운드**는 나가는 연결이다.

API 서버 보안 그룹은 인바운드로 내 IP에서 TCP 8000만 허용한다. 내 IP 뒤에 `/32`가 붙으면 그 주소 하나만 뜻한다.

데이터베이스 보안 그룹은 TCP 5432를 API 서버 보안 그룹에서 오는 연결만 허용한다. 출발지를 IP 주소가 아니라 보안 그룹으로 지정하면, API 서버 IP가 바뀌어도 규칙이 따라간다.

## 왜 출발지를 좁히는가

문을 여는 것과 아무나 들어오게 하는 것은 다르다. API 문은 필요하지만, 실습 단계에서는 내 PC만 들어오게 좁힐 수 있다. 데이터베이스 문은 API 서버만 통과하게 좁힌다.

출발지가 좁으면 이상한 연결이 더 잘 보인다. 내 IP가 아닌 곳에서 API 문을 두드리면 그 자체로 확인할 신호가 된다. API 서버가 아닌 곳에서 데이터베이스 문을 두드려도 마찬가지다.

## 아웃바운드를 챙겨야 하는 이유

서버가 밖으로 나가는 길도 중요하다. 패키지를 내려받거나 AWS 서비스를 부르려면 아웃바운드가 필요하다. 하지만 너무 넓게 열면 서버에 문제가 생겼을 때 밖으로 데이터를 보내는 길도 넓어진다.

처음 실습에서는 편의를 위해 넓게 열 수 있다. 다만 운영으로 갈수록 목적지를 좁힐 수 있는지 확인해야 한다.

## 보안 관제 지점

- **탐지 지점**: 보안 그룹 경계에서 거부되는 연결 시도다.
- **로그**: VPC 흐름 로그에 거부 기록을 남길 수 있다. 거부 기록이 짧은 시간에 몰리면 포트 스캔 같은 정찰을 의심할 수 있다.
- **차단 지점**: 보안 그룹 규칙이다. 출발지와 포트가 맞지 않으면 서버까지 닿지 않는다.
- **방어 관점**: 허용 범위를 좁히면 정상 연결과 이상한 연결을 구분하기 쉬워진다.



### 용어 다시 보기

- **보안 그룹**: 서버 앞의 방화벽 규칙이다.
- **포트**: 프로그램이 기다리는 문 번호다.
- **인바운드**: 들어오는 연결이다.
- **아웃바운드**: 나가는 연결이다.
- **`/32`**: IP 주소 하나만 뜻하는 표기다.

---

# 파트 5. EC2와 Session Manager

## EC2란 무엇인가

**EC2**는 AWS에서 빌리는 가상 서버다. 운영체제를 고르고, 크기를 정하고, 어느 서브넷에 둘지 정해서 만든다.

이번 구성에서는 Amazon Linux 2023, `t3.micro` 크기를 썼다. 퍼블릭 서브넷에 두고 퍼블릭 IP를 켰다. 사용자가 API에 접속해야 하기 때문이다.

**퍼블릭 IP**는 인터넷에서 닿을 수 있는 주소다. 주소가 있다고 아무나 들어올 수 있는 것은 아니다. 보안 그룹이 출발지와 포트를 검사한다.

## IAM 역할 연결

EC2를 만들 때 앞에서 만든 IAM 역할을 연결한다. 이 연결을 **인스턴스 프로파일**이라고 한다.

역할을 만들었어도 EC2에 연결하지 않으면 서버 안 프로그램은 그 권한을 쓸 수 없다. 반대로 너무 큰 역할을 연결하면 서버가 할 수 있는 일이 많아진다. 그래서 역할 내용과 연결 대상을 같이 봐야 한다.

## 키 페어 없이 접속하기

보통 EC2 접속은 SSH 키 파일로 한다. SSH는 서버에 원격으로 접속하는 방식이고, 기본 포트는 22번이다.

이번 구성에서는 키 페어를 만들지 않고 **Session Manager**로 접속한다.

이 방식의 장점은 세 가지다.

- SSH 포트 22를 열지 않아도 된다.
- 접속하려면 먼저 AWS 계정 인증을 거쳐야 한다.
- 누가 언제 세션을 열었는지 기록이 남는다.

보안 관제에서는 접속 기록이 중요하다. 문제가 생기면 먼저 “누가 언제 서버에 들어갔는가”를 확인해야 하기 때문이다.

## Docker 설치와 그룹 재접속

서버에 접속한 뒤 Docker를 설치한다.

```bash
sudo dnf update -y
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker ssm-user
```

각 줄의 뜻은 이렇다.

- 패키지를 최신 상태로 맞춘다.
- Docker를 설치한다.
- Docker가 지금 켜지고, 재부팅 뒤에도 자동으로 켜지게 한다.
- `ssm-user`를 docker 그룹에 넣는다.

그룹 권한은 새로 로그인할 때 반영된다. 그래서 한 번 종료하고 다시 접속한 뒤 `id` 명령으로 docker 그룹이 붙었는지 확인한다.

**docker 그룹**은 편의를 주지만 강한 권한이다. 누가 이 그룹에 들어 있는지 알아야 한다.

## 보안 관제 지점

- **탐지 지점**: Session Manager 접속 시도, AWS 콘솔 로그인, 그룹 변경이다.
- **로그**: CloudTrail에 세션 시작 기록이 남는다. 설정을 켜면 세션 내용 기록도 남길 수 있다.
- **차단 지점**: IAM 권한과 SSH 포트 부재다. 권한 없는 계정은 세션을 열 수 없고, SSH로는 닿을 길이 없다.
- **방어 관점**: 접속 길을 하나로 모으면 기록 확인이 쉬워진다.



### 용어 다시 보기

- **EC2**: AWS에서 빌리는 가상 서버다.
- **퍼블릭 IP**: 인터넷에서 닿을 수 있는 주소다.
- **인스턴스 프로파일**: EC2에 IAM 역할을 붙이는 연결이다.
- **Session Manager**: SSH 포트 없이 EC2에 접속하는 관리 기능이다.
- **docker 그룹**: Docker 명령을 쓸 수 있는 그룹이다.

---

# 파트 6. 소스 코드와 Docker 실행

## 소스 코드를 내려받는다는 것

도서 API 소스는 비공개 GitHub 저장소에 있다. EC2에서 소스를 내려받으려면 GitHub가 “이 요청이 저장소를 읽을 수 있는가”를 확인해야 한다.

**PAT**는 비밀번호 대신 쓰는 임시 열쇠다. 이번 구성에서는 만료를 짧게 두고, 대상 저장소를 하나로 제한하고, 읽기 전용 권한만 준다.

토큰은 신분증이면서 권한 범위표다. 토큰을 가진 쪽은 그 범위만큼 행동할 수 있다. 그래서 토큰 값은 글, 코드, 로그에 적지 않는다.

## Docker란 무엇인가

**Docker**는 앱 실행 환경을 묶는 도구다.

**이미지**는 포장된 결과물이고, **컨테이너**는 이미지를 실행한 상태다.

쉽게 말하면 이미지는 설치 묶음이고, 컨테이너는 켜진 프로그램이다.

## 환경 변수와 볼륨

**환경 변수**는 프로그램 밖에서 넣는 설정이다. 데이터베이스 주소, 실행 환경, 비밀값 같은 것을 코드에 직접 적지 않고 실행할 때 넣는다.

**볼륨**은 컨테이너 밖에 두는 저장 공간이다. 컨테이너는 쉽게 지우고 다시 만들 수 있어야 하지만, 업로드 파일이나 데이터는 남아야 한다.

## 마이그레이션과 헬스체크

**마이그레이션**은 데이터베이스 구조를 순서대로 만드는 일이다. 저자, 도서, 사용자, 대출 같은 테이블을 기록된 순서대로 만든다.

**헬스체크**는 앱이 살아서 일할 수 있는지 확인하는 신호다. 컨테이너가 켜져 있어도 데이터베이스 연결이 끊기면 요청을 처리하지 못한다. 헬스체크는 그 차이를 보여준다.

## 접속이 안 될 때 보는 순서

처음에는 접속이 안 되면 어디부터 봐야 할지 막막하다. 안쪽부터 보면 된다.

1. 컨테이너가 켜져 있는가?
2. 포트 연결이 맞는가?
3. 보안 그룹 인바운드가 열려 있는가?
4. 라우팅 길이 있는가?
5. 앱 로그에 오류가 있는가?

이 순서는 보안 관제에서도 비슷하다. 바깥 기록만 보지 말고, 앱과 데이터베이스 기록까지 이어서 본다.

## 보안 관제 지점

- **탐지 지점**: GitHub 토큰 사용, API 요청 패턴, 로그인 실패, 헬스체크 실패다.
- **로그**: GitHub 감사 기록, 컨테이너 로그, 앱 로그, 로그인 실패 기록이다.
- **차단 지점**: PAT 범위와 만료, 보안 그룹 출발지 제한, 앱 인증이다.
- **방어 관점**: 토큰 범위를 좁히고, 비밀값을 코드 밖에 두고, 앱 로그를 남겨야 이상 패턴을 볼 수 있다.



### 용어 다시 보기

- **PAT**: 비밀번호 대신 쓰는 임시 열쇠다.
- **Docker**: 앱 실행 환경을 묶는 도구다.
- **이미지**: 앱과 환경을 포장한 결과물이다.
- **컨테이너**: 이미지를 실행한 상태다.
- **환경 변수**: 프로그램 밖에서 넣는 설정값이다.
- **볼륨**: 컨테이너 밖에 두는 저장 공간이다.
- **마이그레이션**: 데이터베이스 구조 변경을 순서대로 적용하는 일이다.
- **헬스체크**: 앱이 일할 수 있는지 확인하는 신호다.

---

# 파트 7. RDS, 데이터베이스를 따로 두기

## RDS란 무엇인가

**RDS**는 AWS가 관리하는 데이터베이스 서비스다.

처음에는 컨테이너 안에 데이터베이스를 같이 둘 수 있다. 하지만 운영에 가까워질수록 앱과 데이터베이스를 나누는 편이 좋다.

이유는 수명이 다르기 때문이다. 앱 컨테이너는 지우고 다시 만들 수 있다. 데이터는 남아야 한다. 앱을 새로 배포할 때마다 데이터까지 같이 흔들리면 안 된다.

## 프라이빗 배치와 퍼블릭 액세스 끄기

RDS는 프라이빗 서브넷에 둔다. 퍼블릭 액세스는 끈다. 그러면 인터넷에서 데이터베이스 주소로 직접 접속할 수 없다.

개인 PC에서 RDS 주소를 조회하면 사설 IP로 보일 수 있다. **사설 IP**는 내부에서만 쓰는 주소다.

같은 VPC 안의 EC2에서는 RDS에 접속할 수 있다. 앱은 `DATABASE_URL` 설정을 RDS 주소로 바꾸고, SSL 옵션을 넣는다.

**SSL**은 연결 내용을 암호화한다. 내부 네트워크라고 해도 데이터가 평문으로 오가면 좋지 않다.

## 데이터베이스 제약

**제약**은 데이터베이스가 지키는 규칙이다.

예를 들어 같은 책을 두 사람이 동시에 대출한 상태로 만들 수 없게 막을 수 있다. 앱 코드가 실수해도 데이터베이스가 마지막에서 막아준다.

보안 관제에서는 제약 위반 기록도 재료가 된다. 정상 흐름에서는 거의 나오지 않는 오류가 반복되면, 입력 검증이나 권한 검사를 다시 봐야 한다.

## 보안 관제 지점

- **탐지 지점**: 5432 연결 출발지, 데이터베이스 제약 위반, 로그인 실패 기록 증가다.
- **로그**: RDS 로그, VPC 흐름 로그, 앱의 데이터베이스 오류 로그다.
- **차단 지점**: 프라이빗 라우팅, 보안 그룹, 퍼블릭 액세스 끔, 데이터베이스 제약이다.
- **방어 관점**: 길이 없고, 문 조건이 좁고, 연결이 암호화되면 한 겹이 실수해도 다음 겹이 남는다.



### 용어 다시 보기

- **RDS**: AWS가 관리하는 데이터베이스 서비스다.
- **사설 IP**: 내부 네트워크에서 쓰는 주소다.
- **SSL**: 연결 내용을 암호화하는 방식이다.
- **제약**: 데이터베이스가 직접 지키는 규칙이다.

---

# 파트 8. Parameter Store, 비밀값 보관하기

## 비밀값이란 무엇인가

**비밀값**은 새면 안 되는 설정값이다. 데이터베이스 접속 정보, 앱 비밀키 같은 값이 여기에 들어간다.

처음에는 `.env` 파일에 환경 변수를 넣을 수 있다. 하지만 파일은 누가 읽었는지 기록이 남지 않는다. 서버에 들어간 사람이 파일을 읽어도 흔적이 약하다.

운영에 가까워지면 비밀값을 따로 보관하는 곳이 필요하다.

## Parameter Store란 무엇인가

**Parameter Store**는 설정값을 저장하는 AWS 서비스다.

**SecureString**은 암호화해서 저장하는 형식이다. 값을 저장할 때 암호화하고, 읽을 때 권한이 맞으면 복호화한다.

**KMS**는 암호화 키 사용을 관리하는 서비스다. Parameter Store 값을 읽는 권한과 KMS 복호화 권한이 둘 다 맞아야 값이 열린다.

## 접두사로 범위 나누기

앱은 시작할 때 `SSM_PREFIX`라는 환경 변수로 자기 설정이 모인 경로를 안다. 예를 들어 도서 API 운영 설정은 그 앱 전용 접두사 아래에 둔다.

**접두사**로 나누면 개발 설정과 운영 설정을 섞지 않을 수 있다. IAM 정책도 그 접두사 아래만 읽게 좁힌다.

앱 코드는 boto3로 Parameter Store를 읽는다. **boto3**는 파이썬용 AWS 도구다.

## 자격 증명을 받는 길

EC2 안 프로그램은 IAM 역할의 임시 자격 증명을 받아 AWS API를 부른다. 이 자격 증명을 받는 길 중 하나가 인스턴스 메타데이터 서비스다.

**IMDSv2**는 먼저 토큰을 발급받아야 메타데이터를 읽을 수 있는 방식이다. 앱에 빈틈이 있어 서버가 엉뚱한 주소로 요청을 대신 보내는 상황이 생겨도, 자격 증명을 쉽게 가져가기 어렵게 만든다.

왕초보 단계에서는 이렇게 이해하면 된다. 서버 권한을 받는 길에도 문이 있고, 그 문을 더 단단하게 잠그는 방식이 IMDSv2다.

## 보안 관제 지점

- **탐지 지점**: 평소와 다른 주체나 시간의 파라미터 읽기와 KMS 복호화 호출이다.
- **로그**: CloudTrail에 파라미터 읽기와 복호화 기록이 남는다. 값 자체는 로그에 남기지 않는다.
- **차단 지점**: IAM 정책의 경로 범위, KMS 키 정책, IMDSv2 토큰 요구다.
- **방어 관점**: 비밀값을 파일에서 금고로 옮기면 보관 위치, 읽을 수 있는 주체, 읽은 기록을 함께 관리할 수 있다.



### 용어 다시 보기

- **비밀값**: 새면 안 되는 설정값이다.
- **Parameter Store**: AWS 설정 저장소다.
- **SecureString**: 암호화해서 저장하는 파라미터 형식이다.
- **KMS**: 암호화 키 사용을 관리하는 서비스다.
- **접두사**: 설정 이름의 앞부분으로 범위를 나누는 기준이다.
- **boto3**: 파이썬에서 AWS를 부르는 라이브러리다.
- **IMDSv2**: 메타데이터를 읽을 때 토큰을 요구하는 방식이다.

---

# 파트 9. ECR과 운영 설정

## ECR이란 무엇인가

**ECR**은 컨테이너 이미지 창고다.

처음에는 EC2 안에서 이미지를 직접 만들 수 있다. 하지만 운영에서는 이미지를 창고에 올리고, EC2는 창고에서 가져오는 방식이 더 분명하다.

이유는 세 가지다.

- 어떤 버전이 운영 중인지 태그와 다이제스트로 확인할 수 있다.
- 문제가 생기면 이전 이미지로 되돌릴 수 있다.
- 운영 서버에 소스와 빌드 도구를 많이 두지 않아도 된다.

**다이제스트**는 이미지 내용의 지문이다. 태그는 이름표이고, 다이제스트는 실제 내용을 가리킨다.

## 배포 권한과 실행 권한 나누기

이미지를 올리는 쪽은 push 권한이 필요하다. EC2는 가져오기만 하면 된다. 그래서 EC2 역할에는 ECR 읽기 전용 권한을 준다.

이 구분이 중요하다. 운영 서버가 실행만 할 수 있으면, 서버에 문제가 생겨도 이미지 창고의 내용을 바꿔치기하기 어렵다.

이미지를 올릴 때 스캔도 켠다. **이미지 스캔**은 알려진 취약점이 있는지 검사하는 일이다. 스캔 결과를 보기만 하고 무시하면 방어가 되지 않는다. 심각도가 높은 항목은 배포를 멈추는 기준으로 삼아야 한다.

## 운영용 컨테이너 설정

운영용 Compose 설정에서는 컨테이너 권한을 줄인다.

- `read_only`: 컨테이너 파일시스템을 읽기 전용으로 둔다.
- `cap_drop: ALL`: 리눅스 권한 조각을 전부 뺀다.
- `no-new-privileges`: 실행 중인 프로세스가 더 높은 권한을 얻는 길을 막는다.

**capability**는 관리자 권한을 나눈 조각이다. 앱에 필요 없는 조각은 주지 않는다.

운영 환경에서는 API 문서 경로도 닫는다. 개발할 때 편한 문서가 운영에서 열려 있으면 경로 목록과 요청 형식을 그대로 보여줄 수 있다. 문서를 닫는 것만으로 안전해지지는 않지만, 불필요한 정보를 줄이는 일이다.

## 보안 관제 지점

- **탐지 지점**: 평소와 다른 주체의 이미지 push, 높은 심각도 스캔 결과, 태그는 같은데 다이제스트가 바뀐 경우다.
- **로그**: CloudTrail의 ECR 호출 기록과 스캔 결과다.
- **차단 지점**: push 권한 분리, EC2의 가져오기 전용 정책, 컨테이너 권한 제한이다.
- **방어 관점**: 배포할 수 있는 주체와 실행만 하는 주체를 나누면 공급망 길목을 좁힐 수 있다.



### 용어 다시 보기

- **ECR**: 컨테이너 이미지 창고다.
- **다이제스트**: 이미지 내용의 지문이다.
- **이미지 스캔**: 알려진 취약점이 있는지 검사하는 일이다.
- **capability**: 리눅스 관리자 권한을 나눈 조각이다.
- **`read_only`**: 컨테이너 파일시스템을 읽기 전용으로 두는 설정이다.
- **`cap_drop: ALL`**: 권한 조각을 전부 빼는 설정이다.
- **`no-new-privileges`**: 더 높은 권한을 얻는 길을 막는 설정이다.

---

# 파트 10. API 검증과 보안 관제 지점 모아보기

## 인증과 인가

API를 검증할 때는 관리자 계정과 일반 계정을 나눠 확인한다.

**인증**은 누구인지 확인하는 일이다. **인가**는 그 사람이 이 일을 해도 되는지 정하는 일이다.

예를 들어 일반 사용자는 도서를 대출하고 반납할 수 있다. 하지만 관리자 기능까지 쓸 수 있으면 안 된다. 본인 대출 기록만 다뤄야 하고, 남의 기록을 바꿀 수 없어야 한다.

인증 토큰 없이 서비스를 호출하면 401이 돌아온다. 401은 신원이 확인되지 않았다는 뜻이다. 신원은 확인됐지만 권한이 없으면 403이다.

이 둘을 나눠 기록하면 상황을 구분할 수 있다.

- 401이 몰리면 토큰 없는 호출이나 정찰을 의심한다.
- 403이 몰리면 권한을 넘는 시도를 의심한다.
- 로그인 실패가 몰리면 계정 시험을 의심한다.

## 전체 구성도를 관제 눈으로 보기

이제 전체를 다시 보면 탐지 지점이 줄지어 있다.

```mermaid
flowchart LR
    A["인터넷 경계<br/>연결 시도"] --> B["보안 그룹 8000<br/>출발지 검사"]
    B --> C["API 앱 로그<br/>로그인 실패 · 401 · 403"]
    C --> D["보안 그룹 5432<br/>API 서버만"]
    D --> E["RDS<br/>제약 · SSL"]
    F["CloudTrail<br/>IAM · 세션 · Parameter · KMS · ECR"] -.-> B
    F -.-> C
    F -.-> E
```

왼쪽에서 오른쪽으로 갈수록 안쪽이다. 바깥에서는 연결 시도를 보고, 가운데에서는 앱 행동을 보고, 안쪽에서는 데이터 규칙을 본다. CloudTrail은 누가 어떤 AWS API를 불렀는지 기록한다.

문제가 생기면 이 순서대로 거꾸로 본다.

1. 데이터베이스에 이상이 있는가?
2. 5432 문을 누가 통과했는가?
3. API 로그에 어떤 요청이 남았는가?
4. 그 전에 Session Manager 접속이 있었는가?
5. Parameter Store나 KMS 호출이 평소와 달랐는가?
6. ECR 이미지 push나 다이제스트 변경이 있었는가?

구성도가 있으면 이 질문을 순서대로 던질 수 있다.

## 층별 로그 지도

| 층 | 남는 기록 | 먼저 볼 질문 |
|---|---|---|
| 인터넷 경계 | VPC 흐름 로그 | 어느 IP가 어느 포트를 두드렸는가 |
| 보안 그룹 | 거부된 연결 기록 | 허용되지 않은 출발지가 반복되는가 |
| EC2 접속 | CloudTrail 세션 기록 | 누가 언제 서버에 들어갔는가 |
| API 앱 | 접근 로그, 로그인 실패, 401, 403 | 정상 흐름과 다른 요청이 몰리는가 |
| 데이터베이스 | RDS 로그, 제약 위반 | API 서버 아닌 곳에서 닿으려 했는가 |
| 비밀값 | Parameter Store, KMS 호출 기록 | 평소와 다른 주체가 읽었는가 |
| 이미지 | ECR push, 스캔 결과 | 누가 어떤 다이제스트를 올렸는가 |

로그는 켜야 남는 것도 있다. VPC 흐름 로그와 세션 내용 기록은 설정을 확인해야 한다. 기록이 없다고 해서 일이 없었다고 단정하면 안 된다.

## 내가 챙길 것

- AWS 기초는 서버보다 권한과 구역부터 본다.
- IAM 권한은 필요한 것만 준다. 읽기로 충분하면 쓰기를 주지 않는다.
- VPC 안에 퍼블릭과 프라이빗 구역을 나눈다.
- 데이터베이스는 프라이빗 구역에 둔다. 길이 없는 것과 규칙으로 막는 것은 다르다.
- 라우팅은 길, 보안 그룹은 문 앞 검사로 구분한다.
- API 문은 출발지를 좁히고, 데이터베이스 문은 API 서버만 통과하게 한다.
- SSH 포트를 열지 않고 Session Manager로 접속하면 기록을 남기기 쉽다.
- PAT는 저장소 하나, 읽기 전용, 짧은 만료로 제한한다.
- 비밀값은 코드와 글과 로그에 적지 않는다. Parameter Store SecureString으로 옮긴다.
- Parameter Store 읽기는 접두사 아래만 허용하고, KMS 복호화도 좁힌다.
- ECR push 권한과 EC2 pull 권한을 나눈다.
- 컨테이너 권한을 줄인다. 읽기 전용 파일시스템, 권한 조각 제거, 권한 상승 금지를 챙긴다.
- 인증과 인가를 따로 검증한다. 토큰 없으면 401, 권한 없으면 403이 나오는지 확인한다.
- 구간마다 탐지 지점, 로그, 차단 지점을 적어둔다.

AWS를 처음 보면 할 일이 많아 보인다. 하지만 순서를 나누면 이유가 보인다. 권한을 정하고, 구역을 나누고, 길을 정하고, 문을 검사하고, 서버를 띄우고, 데이터를 따로 두고, 비밀값을 금고에 넣고, 이미지를 창고에서 가져온다. 보안 관제는 이 구조 위에서 어디를 보고 어디서 막을지 정하는 일이다.



---

## 관련 글

- [탐지 룰은 만들었다고 끝이 아니다](/security/detection-rule-prove-it-wrong/)
- [서버 주소는 왜 직접 안 보일까, 리버스 프록시가 앞에 서는 이유](/security/reverse-proxy/)
- [탐지 룰 검증에 AI 써보기, 처음부터 따라하기](/security/ai-detection-rule-validation/)
