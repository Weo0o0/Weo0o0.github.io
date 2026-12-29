---
layout: post
title: "AWS 수동 배포 정리, 콘솔 로그인부터 토큰 없이 호출까지"
description: "AWS 관리 콘솔 로그인부터 VPC와 서브넷, 보안 그룹, EC2와 RDS, Parameter Store와 IAM 역할, ECR 이미지 배포, 토큰 없이 호출해 401을 확인하는 과정까지 수업 순서대로 애니메이션과 오디오 내레이션으로 정리했다."
categories: [security]
tags: [aws, 클라우드, vpc, iam, ec2, rds, ecr, parameter-store, 보안-관제, 네트워크]
toc: true
mermaid: true
date: 2026-12-29 01:10:00 +0900
---

> 서버 한 대를 올리는 일인데, 실제로는 구역을 나누고, 문 규칙을 정하고, 비밀값을 따로 두고, 마지막에 막히는 것까지 확인하는 일이었다.
{:.wn-lede}

이 글은 AWS를 아예 처음 접하는 사람을 기준으로, 수업에서 한 순서를 그대로 따라가며 정리했다. 콘솔 로그인부터 시작해 네트워크를 만들고, 서버와 데이터베이스를 올리고, 비밀값과 권한을 분리하고, 이미지를 배포한 뒤, 토큰 없이 호출했을 때 401이 돌아오는 것까지 확인한다. 용어에 점선 밑줄이 있으면 아래 화면에서 마우스를 올리거나 눌러 원리와 이유를 볼 수 있다.

## 애니메이션과 오디오로 먼저 보기

아래 화면에서 핵심 문장 10개를 오디오로 듣고, 단계별 애니메이션과 네트워크 구성도의 길을 골라 보고, 접속 판정을 눌러보며 확인할 수 있다. 전체보기 버튼을 누르면 화면에 꽉 차게 크게 볼 수 있다.

<div id="aws-animation-wrap" style="position:relative;width:100%;max-width:100%;background:#0e1219;border:1px solid #2a303a;border-radius:6px;overflow:hidden;">
  <button id="aws-animation-fullscreen" type="button" aria-label="애니메이션 전체보기" style="position:absolute;top:10px;right:10px;z-index:3;min-height:44px;padding:0 16px;border:1px solid #2a303a;border-radius:6px;background:#161a20;color:#e6e8eb;font:600 14px/1 system-ui,sans-serif;cursor:pointer;">전체보기</button>
  <iframe id="aws-animation-frame" src="{{ '/assets/posts/aws-manual-deploy-animation.html' | relative_url }}" title="AWS 수동 배포 정리 애니메이션" style="display:block;width:100%;max-width:100%;height:min(900px,85dvh);min-height:560px;border:0;background:#0e1219;" loading="lazy" scrolling="yes" allow="fullscreen" allowfullscreen></iframe>
</div>
<style>
#aws-animation-wrap{width:100%!important;max-width:100%!important;}
#aws-animation-frame{width:100%!important;max-width:100%!important;height:min(900px,85dvh);min-height:560px;}
#aws-animation-wrap.aws-animation-expanded{position:fixed!important;inset:0!important;z-index:9999!important;width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;max-height:none!important;margin:0!important;border:0!important;border-radius:0!important;background:#0e1219!important;overflow:hidden!important;}
#aws-animation-wrap.aws-animation-expanded #aws-animation-frame{position:absolute!important;inset:0!important;width:100%!important;max-width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;border:0!important;overflow:auto!important;-webkit-overflow-scrolling:touch;}
#aws-animation-wrap:fullscreen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;max-height:none!important;margin:0!important;border:0!important;border-radius:0!important;background:#0e1219!important;overflow:hidden!important;}
#aws-animation-wrap:fullscreen #aws-animation-frame{position:absolute!important;inset:0!important;width:100%!important;max-width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;border:0!important;overflow:auto!important;-webkit-overflow-scrolling:touch;}
#aws-animation-wrap:-webkit-full-screen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;max-height:none!important;margin:0!important;border:0!important;border-radius:0!important;background:#0e1219!important;overflow:hidden!important;}
#aws-animation-wrap:-webkit-full-screen #aws-animation-frame{position:absolute!important;inset:0!important;width:100%!important;max-width:100%!important;height:100%!important;min-height:0!important;max-height:none!important;border:0!important;overflow:auto!important;-webkit-overflow-scrolling:touch;}
#aws-animation-frame:fullscreen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;}
#aws-animation-frame:-webkit-full-screen{width:100vw!important;max-width:100vw!important;height:100vh!important;height:100dvh!important;}
@media (max-width:640px){#aws-animation-frame{height:min(900px,85dvh);min-height:min(720px,85dvh);}#aws-animation-fullscreen{top:8px;right:8px;}}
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
  var innerOpened=false,openedByInner=false;
  function sync(){btn.textContent=isFull()?'전체보기 닫기':'전체보기';btn.setAttribute('aria-label',isFull()?'애니메이션 전체보기 닫기':'애니메이션 전체보기');btn.style.display=innerOpened?'none':'';}
  /* ESC 종료 뒤 wrap/iframe 너비를 100%로 강제 복원한다.
     px 인라인 너비를 남기지 않고, 늦게 오는 resize에도 다시 맞춘다. */
  function restoreLayout(force){
    if(!force&&(nativeFull()||frameFull()))return;
    wrap.classList.remove('aws-animation-expanded');
    innerOpened=false;openedByInner=false;
    [wrap,frame].forEach(function(el){
      ['width','max-width','height','min-height','max-height','top','left','right','bottom','position','inset','z-index','margin','border-radius'].forEach(function(k){el.style.removeProperty(k);});
    });
    wrap.style.setProperty('position','relative');
    wrap.style.setProperty('width','100%');
    wrap.style.setProperty('max-width','100%');
    frame.style.setProperty('display','block');
    frame.style.setProperty('width','100%');
    frame.style.setProperty('max-width','100%');
    frame.style.setProperty('height','min(900px,85dvh)');
    frame.style.setProperty('min-height',window.innerWidth<=640?'min(720px,85dvh)':'560px');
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
  /* 전체보기 크기를 인라인 !important로 직접 박는다.
     복원 과정에서 남은 인라인 높이(min(900px,85dvh))가 스타일시트의
     전체보기 규칙을 덮어 iframe이 900px에서 멈추고 하단이 잘리던 문제 방지. */
  function assertExpanded(){
    wrap.classList.add('aws-animation-expanded');
    [['position','fixed'],['inset','0'],['top','0'],['left','0'],['right','0'],['bottom','0'],
     ['z-index','9999'],['width','100vw'],['max-width','100vw'],
     ['height','100dvh'],['min-height','100dvh'],['max-height','none'],
     ['margin','0'],['border-radius','0'],['overflow','hidden']
    ].forEach(function(kv){wrap.style.setProperty(kv[0],kv[1],'important');});
    [['position','absolute'],['inset','0'],['top','0'],['left','0'],
     ['width','100%'],['max-width','100%'],['height','100%'],
     ['min-height','0'],['max-height','none'],['display','block']
    ].forEach(function(kv){frame.style.setProperty(kv[0],kv[1],'important');});
    sync();
  }
  function open(cssOnly){
    restoreGen++;
    prevBodyOverflow=document.body.style.overflow;
    prevHtmlOverflow=document.documentElement.style.overflow;
    document.body.style.overflow='hidden';
    document.documentElement.style.overflow='hidden';
    assertExpanded();
    requestAnimationFrame(function(){if(isFull())assertExpanded();});
    setTimeout(function(){if(isFull())assertExpanded();},120);
    var req=cssOnly?null:(wrap.requestFullscreen||wrap.webkitRequestFullscreen);
    if(req){try{var p=req.call(wrap);if(p&&p.catch)p.catch(function(){sync();});}catch(e){}}
  }
  function close(){
    var wasNative=nativeFull()||frameFull();
    innerOpened=false;openedByInner=false;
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
    if(nativeFull()){nativeEntered=true;assertExpanded();requestAnimationFrame(function(){if(isFull())assertExpanded();});setTimeout(function(){if(isFull())assertExpanded();},120);}
    else if(frameFull()){sync();}
    else{nativeEntered=false;restoreSoon();}
  }
  document.addEventListener('fullscreenchange',onFs);
  document.addEventListener('webkitfullscreenchange',onFs);
  window.addEventListener('resize',function(){if(isFull())assertExpanded();else if(!frameFull())restoreLayout();});
  window.addEventListener('orientationchange',function(){if(isFull())setTimeout(assertExpanded,120);else restoreSoon();});
  if(window.visualViewport){window.visualViewport.addEventListener('resize',function(){if(isFull())assertExpanded();else if(!frameFull())restoreLayout();});}
  window.addEventListener('message',function(e){
    if(e.data==='aws-animation-open'){innerOpened=true;if(!isFull()){openedByInner=true;open(true);}else sync();}
    else if(e.data==='aws-animation-close'){innerOpened=false;if(openedByInner){openedByInner=false;close();}else sync();}
    else if(e.data==='aws-animation-restore'&&!isFull()&&!frameFull())restoreSoon();
  });
  document.addEventListener('keydown',function(e){if(e.key!=='Escape')return;if(nativeFull()){nativeEntered=false;setTimeout(restoreSoon,0);setTimeout(restoreSoon,120);}else if(isFull())close();else restoreSoon();});
  window.addEventListener('pagehide',function(){restoreLayout(true);});
  window.addEventListener('pageshow',function(){if(!nativeFull()&&!frameFull())restoreSoon();});
  window.addEventListener('focus',function(){if(!nativeFull()&&!frameFull()&&btn.textContent!=='전체보기')restoreSoon();});
  document.addEventListener('visibilitychange',function(){if(!document.hidden&&!nativeFull()&&!frameFull())restoreSoon();});
  sync();
})();
</script>

## 파트 안내

1. **수업 내용 정리** — 콘솔 로그인부터 토큰 없이 호출까지 여덟 단계를 수업 순서대로 본다.
2. **기초 개념** — VPC, 서브넷, 보안 그룹, EC2, RDS, IAM 역할, Parameter Store, ECR을 쉬운 말로 푼다.
3. **네트워크 구성도** — 인터넷, 전용 VPC, 퍼블릭·프라이빗 서브넷, AWS 관리 영역에서 길이 어떻게 갈리는지 본다.
4. **보안 관제 지점** — 탐지 지점, 로그, 차단 지점, 방어 관점을 구간마다 정리한다.

# 파트 1. 수업 내용 정리

## 1단계. 콘솔 로그인과 전용 VPC 만들기

AWS 관리 콘솔에 로그인한 뒤, 서비스 전용 VPC를 새로 만든다. **VPC**는 AWS 안에 만드는 우리 전용 네트워크 공간이다. 주소 범위는 CIDR로 정하는데, 수업에서는 `10.0.0.0/16`을 썼다. 기본으로 제공되는 VPC를 쓰지 않고 새로 만들면, 무엇이 왜 열려 있는지 처음부터 내가 정할 수 있다.

## 2단계. 서브넷 나누기와 인터넷 게이트웨이

VPC 안을 퍼블릭 서브넷과 프라이빗 서브넷으로 나눈다. **서브넷**은 VPC를 나눈 구역이다. 퍼블릭 서브넷은 인터넷으로 가는 길이 있는 구역, 프라이빗 서브넷은 그 길이 없는 구역이다. 서로 다른 가용 영역에 각각 두 개씩 만들고, 인터넷 게이트웨이와 라우팅 테이블을 연결해 퍼블릭 서브넷만 외부와 통신하게 한다. 이름표가 아니라 길이 있느냐가 둘을 가른다.

## 3단계. 보안 그룹 나누기

**보안 그룹**은 자원 문 앞에서 출발지와 포트를 검사하는 규칙이다. API 서버용 보안 그룹에는 서비스 포트와 SSH(22)를 허용하고, DB용 보안 그룹은 API 서버 보안 그룹에서 오는 5432만 허용한다. 출발지를 IP가 아니라 보안 그룹으로 지정하면, 서버 주소가 바뀌어도 규칙이 따라간다. 데이터베이스를 외부에 직접 노출하지 않는 것이 핵심이다.

## 4단계. EC2와 RDS 올리기

퍼블릭 서브넷에 **EC2** 인스턴스를 만들고 키페어를 발급받아 SSH로 접속한다. 고정 주소가 필요해 탄력적 IP를 할당해 연결한다. 프라이빗 서브넷에는 PostgreSQL **RDS**를 만들고 DB 서브넷 그룹과 DB 보안 그룹을 지정한다. 애플리케이션은 EC2에서, 데이터베이스는 외부 접근이 차단된 RDS에서 운영되는 구조다.

## 5단계. 비밀값과 권한 분리하기

DB 접속 정보와 앱 비밀키 같은 민감한 값은 코드나 서버 파일에 직접 넣지 않고 **Parameter Store**에 등록한다. EC2가 Parameter Store와 ECR에 접근할 수 있도록 **IAM 역할**을 만들어 인스턴스에 연결한다. 덕분에 서버 안에 장기 액세스 키를 저장하지 않고도 비밀값 조회와 이미지 가져오기가 가능하다. 내 PC와 EC2 양쪽에서 등록 여부를 확인하는 단계도 거쳤다.

## 6단계. ECR에 이미지 올리고 배포하기

**ECR** 리포지토리를 만들고, 로컬에서 빌드한 API·웹 이미지를 push한다. EC2에서 ECR에 로그인해 이미지를 pull하고, 운영용 Compose 파일로 컨테이너를 실행한다. 운영 구성에서는 DB 컨테이너를 띄우지 않고 RDS를 사용하며, 환경변수는 Parameter Store에서 가져온 값으로 주입한다. 단독 컨테이너로 먼저 실행해 확인한 뒤 삭제하고, Compose로 다시 띄우는 순서도 거쳤다.

## 7단계. 서비스 호출로 검증하기

헬스 체크와 도서 목록 조회로 서비스가 응답하는지 확인한다. 일반 사용자로 로그인해 액세스 토큰을 발급받고, 토큰을 Authorization 헤더에 넣어 본인 정보 조회를 성공시킨다. 관리자로 로그인해 저자와 도서를 등록하고, 일반 사용자 토큰으로 도서 대여와 반납까지 확인한다. 쓰기 권한이 필요한 작업과 일반 사용자 작업이 실제 배포 환경에서 모두 동작하는지 보는 단계다.

## 8단계. 토큰 없이 호출해 401 확인하기

마지막으로 토큰 없이 본인 정보 API를 호출하면 HTTP 401 Unauthorized와 로그인이 필요하다는 오류가 돌아온다. **인증**은 누구인지 확인하는 일이다. 401은 신원이 확인되지 않았다는 뜻이고, 신원은 확인됐지만 권한이 없으면 403이다. 인증이 필요한 엔드포인트가 비인증 요청을 제대로 거부하는지 확인하는 마무리 검증이다.

# 파트 2. 기초 개념

- **VPC**: AWS 안에 만드는 전용 네트워크 공간이다. 자원을 넣기 전에 경계부터 정한다.
- **서브넷**: VPC를 나눈 구역이다. 퍼블릭은 인터넷 길이 있고, 프라이빗은 없다.
- **라우팅**: 어느 길로 보낼지 정하는 안내표다. 길과 문 규칙은 다르다.
- **보안 그룹**: 문 앞에서 출발지와 포트를 검사한다. 허용한 것만 통과한다.
- **EC2**: 빌려 쓰는 서버 한 대다. 퍼블릭 서브넷에 둔다.
- **RDS**: 관리형 데이터베이스다. 프라이빗 서브넷에 두고 외부 길을 만들지 않는다.
- **IAM 역할**: 서버가 맡는 신분이다. 장기 키를 서버에 두지 않고 권한만 빌려 쓴다.
- **Parameter Store**: 비밀값을 넣어두는 금고다. 코드와 파일에 적지 않는다.
- **ECR**: 컨테이너 이미지 창고다. 올리는 주체와 가져오는 주체를 나눈다.

# 파트 3. 네트워크 구성도

```mermaid
flowchart LR
    A["내 PC"] -->|"서비스 포트"| B["인터넷 게이트웨이"]
    B --> C["퍼블릭 서브넷<br/>EC2 · API 서버"]
    C -->|"5432, API 보안 그룹만"| D["프라이빗 서브넷<br/>RDS"]
    E["AWS 관리 영역<br/>IAM · Parameter Store · ECR"] -.-> C
    F["바깥"] -.->|"DB로 직접 길 없음"| D
```

닿는 길과 막히는 길을 나눠 보는 것이 구성도를 읽는 방법이다. 내 PC에서 API로는 닿고, API에서 DB로는 닿지만, 바깥에서 DB로 직접 가는 길은 없다. 권한과 비밀값은 관리 영역에서 IAM 역할을 통해 빌려 쓴다.

# 파트 4. 보안 관제 지점

| 구간 | 탐지 지점 | 로그 | 차단 지점 |
|---|---|---|---|
| 콘솔·IAM | 평소와 다른 로그인, 권한 변경 | CloudTrail | 최소 권한 정책 |
| 네트워크 경계 | 허용되지 않은 출발지의 반복 시도 | VPC 흐름 로그 | 라우팅, 보안 그룹 |
| EC2 접속 | 낯선 출발지의 SSH 시도 | 접속 기록 | 보안 그룹 출발지 제한 |
| 비밀값 | 평소와 다른 주체의 조회 | Parameter Store, KMS 호출 기록 | IAM 역할 범위 |
| 이미지 | 누가 어떤 이미지를 올렸는가 | ECR push, 스캔 결과 | push와 pull 권한 분리 |
| API 앱 | 로그인 실패, 401, 403이 몰리는가 | 접근 로그 | 인증, 인가 |

## 내가 챙길 것

- 전용 VPC를 먼저 만들고, 무엇이 왜 열려 있는지 내가 정한다.
- 데이터베이스는 프라이빗 서브넷에 둔다. 길이 없는 것과 규칙으로 막는 것은 다르다.
- DB 보안 그룹은 API 서버 보안 그룹에서 오는 5432만 허용한다.
- 비밀값은 코드와 글과 로그에 적지 않는다. Parameter Store에 둔다.
- 서버에 장기 액세스 키를 두지 않는다. IAM 역할로 권한만 빌린다.
- ECR에 올리는 주체와 EC2가 가져오는 주체를 나눈다.
- 배포 뒤에는 정상 호출뿐 아니라 토큰 없이 호출해 401이 나오는 것까지 확인한다.
- 구간마다 탐지 지점, 로그, 차단 지점을 적어둔다.

수업 순서를 따라가면 이유가 보인다. 구역을 나누고, 길을 정하고, 문을 검사하고, 서버와 데이터베이스를 따로 두고, 비밀값을 금고에 넣고, 이미지를 창고에서 가져온 뒤, 막히는 것까지 확인한다.

---

## 관련 글

- [AWS 기초와 네트워크 구성도, 왕초보를 위한 정리](/security/aws-basics-network-diagram/)
- [서버 주소는 왜 직접 안 보일까, 리버스 프록시가 앞에 서는 이유](/security/reverse-proxy/)
