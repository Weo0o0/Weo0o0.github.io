---
title: 오디오북
icon: fas fa-headphones
permalink: /audiobook/
order: 1
---

<style>
.ab-wrap{word-break:keep-all;overflow-wrap:break-word;line-height:1.65}
.ab-filters{display:flex;flex-wrap:wrap;gap:8px;margin:18px 0 12px}
.ab-chip{border:1px solid var(--main-border-color,#2a303a);border-radius:6px;background:transparent;color:inherit;padding:6px 12px;cursor:pointer;font-size:.92em}
.ab-chip[aria-pressed="true"]{border-color:#6ea8fe;color:#6ea8fe}
.ab-list{display:flex;flex-direction:column;gap:12px;margin:12px 0 24px}
.ab-card{display:flex;gap:20px;align-items:center;background:var(--wn-card,#161a20);border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;padding:24px;color:inherit;text-decoration:none;transition:border-color .15s ease}
.ab-card:hover{border-color:#6ea8fe;color:inherit;text-decoration:none}
.ab-card:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-card h3{margin:0;font-size:1.3em;font-weight:400;line-height:1.45}
.ab-meta{display:flex;flex-wrap:wrap;gap:8px 28px;color:var(--text-muted-color,#8b93a1);font-size:.9em;margin-top:18px}
.ab-meta i{margin-right:7px}
.ab-detail-meta{margin:14px 0 4px}
.ab-card p{margin:10px 0 0;color:var(--text-muted-color,#8b93a1);line-height:1.65}
.ab-back{display:inline-block;margin:4px 0 18px;color:var(--text-muted-color,#8b93a1);text-decoration:none}
.ab-back:hover{color:#6ea8fe;text-decoration:none}
.ab-back:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-player{margin:0 0 24px}
.ab-player h2{margin:0;font-size:1.55em;font-weight:600;line-height:1.4}
.ab-player .ab-summary{margin:10px 0 0;font-size:.95em;color:var(--text-muted-color,#8b93a1);line-height:1.65}
.ab-stage{margin-top:22px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:22px}
.ab-current-wrap{background:var(--wn-card-hover,#1c2129);border-radius:6px;padding:24px 24px 20px}
.ab-current{font-size:clamp(1.15em,2.4vw,1.5em);font-weight:600;line-height:1.55;word-break:keep-all;overflow-wrap:break-word}
.ab-current .ab-key{color:#6ea8fe}
.ab-underline{height:3px;background:rgb(var(--wn-line-rgb,255 255 255)/14%);border-radius:2px;margin-top:26px;overflow:hidden}
.ab-underline span{display:block;height:100%;width:0;background:#6ea8fe;transition:width .2s linear}
.ab-playerbar{margin-top:16px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:20px 22px}
.ab-time-row{display:flex;align-items:center;gap:16px;color:var(--text-muted-color,#8b93a1);font-variant-numeric:tabular-nums}
.ab-progress{flex:1;accent-color:#6ea8fe;min-width:0}
.ab-controls-row{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;margin-top:18px}
.ab-controls{display:flex;gap:10px;align-items:center}
.ab-controls button,.ab-speeds button{border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:transparent;color:inherit;padding:10px 16px;cursor:pointer;font-size:.95em}
.ab-controls button:focus-visible,.ab-speeds button:focus-visible,.ab-progress:focus-visible{outline:2px solid #6ea8fe;outline-offset:2px}
.ab-controls .ab-play{background:#6ea8fe;border-color:#6ea8fe;color:#0f1115;font-weight:600;min-width:150px;padding:14px 22px}
.ab-speeds{display:flex;gap:8px;flex-wrap:wrap}
.ab-speeds button[aria-pressed="true"]{border-color:#6ea8fe;color:#6ea8fe}
.ab-count{margin-top:14px;color:var(--text-muted-color,#8b93a1);font-size:.9em}
.ab-count strong{color:#6ea8fe;font-weight:600}
.ab-all{margin-top:16px;border:1px solid var(--wn-line,var(--main-border-color,#2a303a));border-radius:6px;background:var(--wn-card,#161a20);padding:14px 18px}
.ab-all summary{cursor:pointer;color:var(--text-muted-color,#8b93a1)}
.ab-sentences{max-height:260px;overflow-y:auto;padding:10px 4px 2px;scroll-behavior:smooth}
.ab-sentence{display:block;width:100%;text-align:left;background:transparent;border:0;color:inherit;cursor:pointer;padding:8px 6px;font-size:.95em;line-height:1.65;opacity:.62}
.ab-sentence span{position:relative}
.ab-sentence.active{opacity:1;font-weight:600;color:#6ea8fe}
.ab-sentence.active span{box-shadow:inset 0 -3px 0 #6ea8fe}
.ab-visual{margin-top:22px;background:#1c2129;border:1px solid #2a303a;border-radius:6px;padding:12px;overflow:hidden}
.ab-visual h3{margin:0 0 8px;font-size:12px;font-weight:600;color:#8b93a1}
.ab-titlecard{font-size:clamp(20px,4vw,27px);font-weight:700;color:#6ea8fe;line-height:1.4;word-break:keep-all;overflow-wrap:break-word}
.ab-titlecard-line{height:3px;background:#6ea8fe;border-radius:2px;margin:8px 0 12px;transform-origin:left center;transform:scaleX(0);animation:abSweep calc(.7s/var(--speed,1)) ease calc(.7s/var(--speed,1)) forwards}
.ab-svg{width:100%;height:auto;display:block;--speed:1}
.ab-svg text{fill:#e6e8eb;font-family:inherit;word-break:keep-all}
.ab-svg .txt{font-size:22px;font-weight:600}.ab-svg .txt-s{font-size:19px;font-weight:600}
.ab-svg .chip-t{font-size:18.5px;font-weight:600}.ab-svg .sub{font-size:17px;fill:#8b93a1}
.ab-svg .mono{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:18px}
.ab-svg .big-t{font-size:46px;font-weight:700}
.ab-svg .mut{fill:#8b93a1}.ab-svg .acc{fill:#6ea8fe}.ab-svg .red{fill:#e5736b}.ab-svg .amber{fill:#d9a441}.ab-svg .green{fill:#6fbf73}
.ab-svg .dev{fill:#1c2129;stroke:#3d4655;stroke-width:1.5}
.ab-svg .screen{fill:#10141a;stroke:#3d4655;stroke-width:1.5}
.ab-svg .port{fill:#0a0d11;stroke:#4c5768;stroke-width:1.5}
.ab-svg .port-hot{fill:#0a0d11;stroke:#6ea8fe;stroke-width:2}
.ab-svg .cable{fill:none;stroke:#6ea8fe;stroke-width:5;stroke-linecap:round}
.ab-svg .link{stroke:#4c5768;stroke-width:2.5;fill:none}
.ab-svg .link-acc{stroke:#6ea8fe;stroke-width:2.5;fill:none}
.ab-svg .chip{fill:#161a20;stroke:#3d4655;stroke-width:1.5}
.ab-svg .chip-acc{fill:#161a20;stroke:#6ea8fe;stroke-width:1.5}
.ab-svg .chip-red{fill:#161a20;stroke:#e5736b;stroke-width:1.5}
.ab-svg .chip-amber{fill:#161a20;stroke:#d9a441;stroke-width:1.5}
.ab-svg .chip-green{fill:#161a20;stroke:#6fbf73;stroke-width:1.5}
.ab-svg .zone{fill:#161a20;stroke:#4c5768;stroke-width:1.5;stroke-dasharray:6 5}
.ab-svg .zone-red{fill:#161a20;stroke:#e5736b;stroke-width:1.5;stroke-dasharray:6 5}
.ab-svg .panel{fill:#12161c;stroke:#3d4655;stroke-width:1.5}
.ab-svg .panel-acc{fill:#12161c;stroke:#6ea8fe;stroke-width:1.5}
.ab-svg .panel-red{fill:#12161c;stroke:#e5736b;stroke-width:1.5}
.ab-svg .shield{fill:rgba(110,168,254,.18);stroke:#6ea8fe;stroke-width:2}
.ab-svg .bell{fill:none;stroke:#d9a441;stroke-width:3}
.ab-svg .led{fill:#8b93a1}
.ab-svg .a-rise{opacity:0;animation:abRise calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-slideL{opacity:0;animation:abSlideL calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-slideR{opacity:0;animation:abSlideR calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-drop{opacity:0;animation:abDrop calc(.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-pop{opacity:0;transform-box:fill-box;transform-origin:center;animation:abPop calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-packet{opacity:0;animation:abPacket calc(.95s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-packetY{opacity:0;animation:abPacketY calc(.95s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-bounce{opacity:0;animation:abBounce calc(1.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-plug{opacity:0;animation:abPlug calc(1.05s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-led{fill:#8b93a1;animation:abLed calc(.35s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-scan{opacity:0;animation:abScan calc(1.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-dim{animation:abDim calc(.85s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-sweep{transform-box:fill-box;transform-origin:left center;transform:scaleX(0);animation:abSweep calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-draw{stroke-dasharray:700;stroke-dashoffset:700;animation:abDraw calc(1s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-gate{transform-box:fill-box;transform-origin:top center;transform:scaleY(0);animation:abGate calc(.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
.ab-svg .a-bell{transform-box:fill-box;transform-origin:top center;animation:abBell calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) 2}
.ab-svg .a-alarm{animation:abAlarm calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) 2}
.ab-svg .a-check{opacity:0;transform-box:fill-box;transform-origin:center;animation:abCheck calc(1.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) forwards}
@keyframes abRise{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
@keyframes abSlideL{from{opacity:0;transform:translateX(-48px)}to{opacity:1;transform:translateX(0)}}
@keyframes abSlideR{from{opacity:0;transform:translateX(48px)}to{opacity:1;transform:translateX(0)}}
@keyframes abDrop{from{opacity:0;transform:translateY(-28px)}to{opacity:1;transform:translateY(0)}}
@keyframes abPop{from{opacity:0;transform:scale(.82)}to{opacity:1;transform:scale(1)}}
@keyframes abPacket{0%{opacity:0;transform:translateX(var(--dx,0px))}20%{opacity:1}100%{opacity:1;transform:translateX(0)}}
@keyframes abPacketY{0%{opacity:0;transform:translateY(var(--dy,0px))}20%{opacity:1}100%{opacity:1;transform:translateY(0)}}
@keyframes abBounce{0%{opacity:0;transform:translateX(0)}20%{opacity:1}55%{opacity:1;transform:translateX(var(--dx,0px))}78%{transform:translateX(calc(var(--dx,0px)*.72))}100%{opacity:1;transform:translateX(0)}}
@keyframes abPlug{0%{opacity:0;transform:translateX(-74px)}65%{opacity:1;transform:translateX(5px)}100%{opacity:1;transform:translateX(0)}}
@keyframes abLed{to{fill:#6fbf73}}
@keyframes abScan{0%{opacity:0;transform:translateY(0)}20%{opacity:1}100%{opacity:0;transform:translateY(var(--dy,66px))}}
@keyframes abDim{to{opacity:.42}}
@keyframes abSweep{to{transform:scaleX(1)}}
@keyframes abDraw{to{stroke-dashoffset:0}}
@keyframes abGate{to{transform:scaleY(1)}}
@keyframes abBell{0%,100%{transform:rotate(0)}25%{transform:rotate(9deg)}55%{transform:rotate(-9deg)}80%{transform:rotate(5deg)}}
@keyframes abAlarm{0%,100%{transform:translateX(0)}25%{transform:translateX(4px)}55%{transform:translateX(-4px)}80%{transform:translateX(2px)}}
@keyframes abCheck{0%{opacity:0;transform:scale(.82)}18%{opacity:1;transform:scale(1)}80%{opacity:1}100%{opacity:0}}

.ab-svg .big-t-c{font-size:40px;font-weight:700}
.ab-svg .c-anim{transform-box:fill-box;transform-origin:center}
.ab-svg .c-rise{opacity:0;animation:cRise calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-slideL{opacity:0;animation:cSlideL calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-slideR{opacity:0;animation:cSlideR calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-drop{opacity:0;animation:cDrop calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-pop{opacity:0;animation:cPop calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-packet{opacity:0;animation:cPacket calc(1.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-bounce{opacity:0;animation:cBounce calc(2.2s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-stop{opacity:0;animation:cStop calc(1.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-led{animation:cLed calc(1.1s/var(--speed,1)) ease-in-out calc(var(--d,0s)/var(--speed,1)) infinite}
.ab-svg .c-scan{opacity:0;animation:cScan calc(1.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-sweep{transform-origin:left center;transform:scaleX(0);animation:cSweep calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-draw{stroke-dasharray:var(--len,300);stroke-dashoffset:var(--len,300);animation:cDraw calc(1s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-gate-open{transform-origin:left center;animation:cGateOpen calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-gate-close{transform-origin:left center;animation:cGateClose calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-bell{transform-origin:top center;animation:cBell calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-check{opacity:0;animation:cCheck calc(.45s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-knob{animation:cKnob calc(.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-fadeout{animation:cFadeOut calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-fadein{opacity:0;animation:cFadeIn calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .c-dim{animation:cDim calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
@keyframes cRise{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
@keyframes cSlideL{from{opacity:0;transform:translateX(28px)}to{opacity:1;transform:translateX(0)}}
@keyframes cSlideR{from{opacity:0;transform:translateX(-28px)}to{opacity:1;transform:translateX(0)}}
@keyframes cDrop{from{opacity:0;transform:translateY(-18px)}to{opacity:1;transform:translateY(0)}}
@keyframes cPop{0%{opacity:0;transform:scale(.82)}70%{opacity:1;transform:scale(1.04)}100%{opacity:1;transform:scale(1)}}
@keyframes cPacket{0%{opacity:0;transform:translateX(0)}12%{opacity:1}88%{opacity:1}100%{opacity:1;transform:translateX(var(--tx,120px))}}
@keyframes cBounce{0%{opacity:0;transform:translateX(0)}10%{opacity:1}45%{opacity:1;transform:translateX(var(--tx,150px))}58%{transform:translateX(calc(var(--tx,150px) - 22px))}72%{transform:translateX(var(--tx,150px))}100%{opacity:1;transform:translateX(18px)}}
@keyframes cStop{0%{opacity:0;transform:translateX(0)}12%{opacity:1}70%{opacity:1;transform:translateX(var(--tx,120px))}82%{transform:translateX(calc(var(--tx,120px) - 14px))}100%{opacity:1;transform:translateX(calc(var(--tx,120px) - 6px))}}
@keyframes cLed{0%,100%{opacity:1}50%{opacity:.25}}
@keyframes cScan{0%{opacity:0;transform:translateY(0)}15%,85%{opacity:.85}100%{opacity:0;transform:translateY(var(--ty,110px))}}
@keyframes cDim{from{opacity:1}to{opacity:.42}}
@keyframes cSweep{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@keyframes cDraw{to{stroke-dashoffset:0}}
@keyframes cGateOpen{from{transform:rotate(0)}to{transform:rotate(-72deg)}}
@keyframes cGateClose{from{transform:rotate(-72deg)}to{transform:rotate(0)}}
@keyframes cBell{0%{transform:rotate(0)}20%{transform:rotate(9deg)}45%{transform:rotate(-8deg)}70%{transform:rotate(5deg)}100%{transform:rotate(0)}}
@keyframes cCheck{0%{opacity:0;transform:scale(.4)}70%{opacity:1;transform:scale(1.25)}100%{opacity:1;transform:scale(1)}}
@keyframes cKnob{from{transform:translateX(0)}to{transform:translateX(-44px)}}
@keyframes cFadeOut{from{opacity:1}to{opacity:0}}
@keyframes cFadeIn{from{opacity:0}to{opacity:1}}
.ab-visual.c-final svg *{animation:none!important}
.ab-visual.c-final .c-anim{opacity:1}
.ab-visual.c-final .end-dim{opacity:.42}
.ab-visual.c-final .end-hidden{opacity:0}
.ab-visual.c-final .end-shown{opacity:1}
.ab-visual.c-final .c-packet{transform:translateX(var(--tx,120px))}
.ab-visual.c-final .c-bounce{transform:translateX(18px)}
.ab-visual.c-final .c-stop{transform:translateX(calc(var(--tx,120px) - 6px))}
.ab-visual.c-final .c-knob{transform:translateX(-44px)}
.ab-visual.c-final .c-gate-open{transform:rotate(-72deg)}
.ab-visual.c-final .c-sweep{transform:scaleX(1)}
.ab-visual.c-final .c-draw{stroke-dashoffset:0}

.ab-svg .s-anim{transform-box:fill-box;transform-origin:center}
.ab-svg .s-rise{opacity:0;animation:sRise calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-slideL{opacity:0;animation:sSlideL calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-slideR{opacity:0;animation:sSlideR calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-drop{opacity:0;animation:sDrop calc(.55s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-pop{opacity:0;animation:sPop calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-packet{opacity:0;animation:sPacket calc(1.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-packetY{opacity:0;animation:sPacketY calc(1.1s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-bounce{opacity:0;animation:sBounce calc(2.2s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-stop{opacity:0;animation:sStop calc(1.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-led{animation:sLed calc(1.1s/var(--speed,1)) ease-in-out calc(var(--d,0s)/var(--speed,1)) infinite}
.ab-svg .s-scan{opacity:0;animation:sScan calc(1.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-sweep{transform-origin:left center;transform:scaleX(0);animation:sSweep calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-draw{stroke-dasharray:var(--len,300);stroke-dashoffset:var(--len,300);animation:sDraw calc(1s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-gate-open{transform-origin:left center;animation:sGateOpen calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-gate-close{transform-origin:left center;animation:sGateClose calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-bell{transform-origin:top center;animation:sBell calc(.8s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-check{opacity:0;animation:sCheck calc(.45s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-knob-strict{animation:sKnobStrict calc(3.6s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-fadeout{animation:sFadeOut calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-fadein{opacity:0;animation:sFadeIn calc(.5s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
.ab-svg .s-dim{animation:sDim calc(.7s/var(--speed,1)) ease calc(var(--d,0s)/var(--speed,1)) both}
@keyframes sRise{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
@keyframes sSlideL{from{opacity:0;transform:translateX(28px)}to{opacity:1;transform:translateX(0)}}
@keyframes sSlideR{from{opacity:0;transform:translateX(-28px)}to{opacity:1;transform:translateX(0)}}
@keyframes sDrop{from{opacity:0;transform:translateY(-18px)}to{opacity:1;transform:translateY(0)}}
@keyframes sPop{0%{opacity:0;transform:scale(.82)}70%{opacity:1;transform:scale(1.04)}100%{opacity:1;transform:scale(1)}}
@keyframes sPacket{0%{opacity:0;transform:translateX(0)}12%{opacity:1}88%{opacity:1}100%{opacity:1;transform:translateX(var(--tx,120px))}}
@keyframes sPacketY{0%{opacity:0;transform:translateY(0)}12%{opacity:1}88%{opacity:1}100%{opacity:1;transform:translateY(var(--ty,44px))}}
@keyframes sBounce{0%{opacity:0;transform:translateX(0)}10%{opacity:1}45%{opacity:1;transform:translateX(var(--tx,150px))}58%{transform:translateX(calc(var(--tx,150px) - 22px))}72%{transform:translateX(var(--tx,150px))}100%{opacity:1;transform:translateX(18px)}}
@keyframes sStop{0%{opacity:0;transform:translateX(0)}12%{opacity:1}70%{opacity:1;transform:translateX(var(--tx,120px))}82%{transform:translateX(calc(var(--tx,120px) - 14px))}100%{opacity:1;transform:translateX(calc(var(--tx,120px) - 6px))}}
@keyframes sLed{0%,100%{opacity:1}50%{opacity:.25}}
@keyframes sScan{0%{opacity:0;transform:translateY(0)}15%,85%{opacity:.85}100%{opacity:0;transform:translateY(var(--ty,110px))}}
@keyframes sDim{from{opacity:1}to{opacity:.42}}
@keyframes sSweep{from{transform:scaleX(0)}to{transform:scaleX(1)}}
@keyframes sDraw{to{stroke-dashoffset:0}}
@keyframes sGateOpen{from{transform:rotate(0)}to{transform:rotate(-72deg)}}
@keyframes sGateClose{from{transform:rotate(-72deg)}to{transform:rotate(0)}}
@keyframes sBell{0%{transform:rotate(0)}20%{transform:rotate(9deg)}45%{transform:rotate(-8deg)}70%{transform:rotate(5deg)}100%{transform:rotate(0)}}
@keyframes sCheck{0%{opacity:0;transform:scale(.4)}70%{opacity:1;transform:scale(1.25)}100%{opacity:1;transform:scale(1)}}
@keyframes sKnobStrict{0%,20%{transform:translateX(0)}35%,65%{transform:translateX(120px)}85%,100%{transform:translateX(40px)}}
@keyframes sFadeOut{from{opacity:1}to{opacity:0}}
@keyframes sFadeIn{from{opacity:0}to{opacity:1}}
.ab-visual.s-final svg *{animation:none!important}
.ab-visual.s-final .s-anim{opacity:1}
.ab-visual.s-final .end-dim{opacity:.42}
.ab-visual.s-final .end-hidden{opacity:0}
.ab-visual.s-final .end-shown{opacity:1}
.ab-visual.s-final .s-packet{transform:translateX(var(--tx,120px))}
.ab-visual.s-final .s-packetY{transform:translateY(var(--ty,44px))}
.ab-visual.s-final .s-bounce{transform:translateX(18px)}
.ab-visual.s-final .s-stop{transform:translateX(calc(var(--tx,120px) - 6px))}
.ab-visual.s-final .s-knob-strict{transform:translateX(40px)}
.ab-visual.s-final .s-gate-open{transform:rotate(-72deg)}
.ab-visual.s-final .s-sweep{transform:scaleX(1)}
.ab-visual.s-final .s-draw{stroke-dashoffset:0}
@media(prefers-reduced-motion:reduce){.ab-svg.s-svg .end-dim{opacity:.42!important}.ab-svg.s-svg .end-hidden{opacity:0!important}.ab-svg.s-svg .s-packet{transform:translateX(var(--tx,120px))!important}.ab-svg.s-svg .s-packetY{transform:translateY(var(--ty,44px))!important}.ab-svg.s-svg .s-bounce{transform:translateX(18px)!important}.ab-svg.s-svg .s-stop{transform:translateX(calc(var(--tx,120px) - 6px))!important}.ab-svg.s-svg .s-knob-strict{transform:translateX(40px)!important}.ab-svg.s-svg .s-gate-open{transform:rotate(-72deg)!important}.ab-svg.s-svg .s-sweep{transform:scaleX(1)!important}.ab-svg.s-svg .s-draw{stroke-dashoffset:0!important}}
.ab-related{margin-top:28px;padding-top:16px;border-top:1px solid var(--main-border-color,#2a303a)}
.ab-paused .ab-visual *{animation-play-state:paused!important}
.ab-card-main{flex:1;min-width:0}.ab-listen{flex:0 0 140px;box-sizing:border-box;padding:14px 12px;border-radius:6px;background:#6ea8fe;color:#0f1115;font-weight:600;text-align:center;line-height:1.4}
@media(max-width:640px){.ab-card{padding:20px;flex-direction:column;align-items:stretch}.ab-listen{flex-basis:auto;width:100%}.ab-switch{min-width:0;width:100%}.ab-stage{padding:14px}.ab-current-wrap{padding:18px 16px}.ab-controls .ab-play{min-width:120px}.ab-speeds button{padding:10px 12px}}
@media(prefers-reduced-motion:reduce){.ab-visual *,.ab-sentence{animation:none!important;transition:none!important;opacity:1!important;transform:none!important}.ab-sentences{scroll-behavior:auto}}
@media(prefers-reduced-motion:reduce){.ab-svg.c-svg .end-dim{opacity:.42!important}.ab-svg.c-svg .end-hidden{opacity:0!important}.ab-svg.c-svg .c-packet{transform:translateX(var(--tx,120px))!important}.ab-svg.c-svg .c-bounce{transform:translateX(18px)!important}.ab-svg.c-svg .c-stop{transform:translateX(calc(var(--tx,120px) - 6px))!important}.ab-svg.c-svg .c-knob{transform:translateX(-44px)!important}.ab-svg.c-svg .c-gate-open{transform:rotate(-72deg)!important}.ab-svg.c-svg .c-sweep{transform:scaleX(1)!important}.ab-svg.c-svg .c-draw{stroke-dashoffset:0!important}}

.ab-svg.h-svg{--accent:#6ea8fe;--red:#e5736b;--amber:#d9a441;--green:#6fbf73;--text:#e6e8eb;--muted:#8b93a1}
.ab-svg.h-svg .h-dev-body{fill:#1c2129;stroke:#3d4655;stroke-width:1.5}
.ab-svg.h-svg .h-dev-face{fill:#10141a;stroke:#2a303a;stroke-width:1}
.ab-svg.h-svg .h-dev-line{stroke:#39424f;stroke-width:1.5}
.ab-svg.h-svg .h-port{fill:#0a0d11;stroke:#4c5768;stroke-width:1.5}
.ab-svg.h-svg .h-port-hot{fill:none;stroke:var(--accent);stroke-width:2}
.ab-svg.h-svg .h-led{fill:#39414e}.ab-svg.h-svg .h-led-on{fill:var(--green)}.ab-svg.h-svg .h-led-amber{fill:var(--amber)}.ab-svg.h-svg .h-led-red{fill:var(--red)}.ab-svg.h-svg .h-led-blue{fill:var(--accent)}
.ab-svg.h-svg .h-txt{fill:var(--text);font-size:22px;font-weight:600}.ab-svg.h-svg .h-txt-s{fill:var(--text);font-size:19px;font-weight:600}
.ab-svg.h-svg .h-chip-t{fill:var(--text);font-size:18.5px;font-weight:600}.ab-svg.h-svg .h-sub{fill:var(--muted);font-size:17px}
.ab-svg.h-svg .h-mono{fill:#b7bdc7;font-family:ui-monospace,Menlo,monospace;font-size:18px}.ab-svg.h-svg .h-big-t{font-size:46px;font-weight:700;fill:var(--text)}
.ab-svg.h-svg .h-hot-t{fill:var(--accent)}.ab-svg.h-svg .h-bad-t{fill:var(--red)}.ab-svg.h-svg .h-ok-t{fill:var(--green)}.ab-svg.h-svg .h-amber-t{fill:var(--amber)}.ab-svg.h-svg .h-dim-t{fill:var(--muted)}
.ab-svg.h-svg .h-cable{stroke:var(--accent);stroke-width:5;fill:none;stroke-linecap:round}.ab-svg.h-svg .h-plug{fill:#2a303a;stroke:var(--accent);stroke-width:1.5}
.ab-svg.h-svg .h-link{stroke:#4c5768;stroke-width:2.5;fill:none}.ab-svg.h-svg .h-gate{stroke:var(--red);stroke-width:3;stroke-linecap:round}
.ab-svg.h-svg .h-chip-r{fill:#161a20;stroke:#3d4655;stroke-width:1.5}.ab-svg.h-svg .h-chip-hot{stroke:var(--accent)}.ab-svg.h-svg .h-chip-bad{stroke:var(--red)}.ab-svg.h-svg .h-chip-ok{stroke:var(--green)}.ab-svg.h-svg .h-chip-amber{stroke:var(--amber)}
.ab-svg.h-svg .h-zone{fill:rgba(255,255,255,.015);stroke:#39424f;stroke-width:1.5;stroke-dasharray:6 5}.ab-svg.h-svg .h-zone-bad{stroke:var(--red)}
.ab-svg.h-svg .h-panel{fill:#12161c;stroke:#2a303a;stroke-width:1.5}.ab-svg.h-svg .h-panel-hot{stroke:var(--accent)}
.ab-svg.h-svg .h-shield{fill:rgba(110,168,254,.12);stroke:var(--accent);stroke-width:2}.ab-svg.h-svg .h-bell{fill:rgba(217,164,65,.14);stroke:var(--amber);stroke-width:2}
.ab-svg.h-svg .h-underline{fill:var(--accent)}.ab-svg.h-svg .h-scanbar{fill:var(--accent);opacity:0}.ab-svg.h-svg .h-gap-row{fill:rgba(217,164,65,.08);stroke:var(--amber);stroke-width:1}
.ab-svg.h-svg .h-anim{transform-box:fill-box}.ab-svg.h-svg .h-a-sweep{transform-origin:left center}.ab-svg.h-svg .h-a-gate,.ab-svg.h-svg .h-a-bell{transform-origin:top center}.ab-svg.h-svg .h-a-bar{transform-origin:bottom center}
.ab-svg.h-svg .h-a-rise{animation:hRiseIn .55s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-slide-l{animation:hSlideL .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-slide-r{animation:hSlideR .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-drop{animation:hDropIn .6s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-pop{animation:hPopIn .5s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-packet{animation:hPacket calc(.95s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-packet-slow{animation:hPacket calc(3.1s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-bar{animation:hBarGrow calc(.8s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-wait{animation:hWaitPulse 1.1s ease 3;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-packet-y{animation:hPacketY calc(.95s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-bounce{animation:hBounceBack calc(1.5s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-plug{animation:hPlugIn calc(1.05s/var(--speed,1)) cubic-bezier(.25,.8,.3,1) both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-led{animation:hLedOn .35s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-blink{animation:hLedBlink .55s ease 3;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-scan{animation:hScanMove calc(1.5s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-dim{animation:hDimOut .85s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-sweep{animation:hSweepX .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-draw{animation:hDrawLine calc(1s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1));stroke-dasharray:700}
.ab-svg.h-svg .h-a-gate{animation:hGateIn .6s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-svg.h-svg .h-a-bell{animation:hPopIn .5s ease both,hBellShake .55s ease 2;animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + .5s)/var(--speed,1))}
.ab-svg.h-svg .h-a-alarm{animation:hPopIn .5s ease both,hShakeX .45s ease 2;animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + .5s)/var(--speed,1))}
.ab-svg.h-svg .h-a-check{animation:hPopIn .5s ease both,hDimOut .85s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + 1.75s)/var(--speed,1))}
@keyframes hRiseIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}
@keyframes hDimOut{to{opacity:.42}}@keyframes hPopIn{from{opacity:0;transform:translateX(-10px) scale(.96)}to{opacity:1;transform:none}}
@keyframes hSlideL{from{opacity:0;transform:translateX(-48px)}to{opacity:1;transform:none}}@keyframes hSlideR{from{opacity:0;transform:translateX(48px)}to{opacity:1;transform:none}}
@keyframes hDropIn{from{opacity:0;transform:translateY(-28px)}to{opacity:1;transform:none}}
@keyframes hPacket{from{opacity:0;transform:translateX(var(--dx,-180px))}18%{opacity:1}to{opacity:1;transform:none}}
@keyframes hPacketY{from{opacity:0;transform:translateY(var(--dy,-90px))}18%{opacity:1}to{opacity:1;transform:none}}
@keyframes hBarGrow{from{opacity:0;transform:scaleY(0)}to{opacity:1;transform:scaleY(1)}}@keyframes hWaitPulse{0%,100%{opacity:1}50%{opacity:.45}}
@keyframes hBounceBack{0%{opacity:0;transform:none}15%{opacity:1}52%{transform:translateX(var(--dx,60px))}68%{transform:translateX(calc(var(--dx,60px) - 16px))}100%{opacity:1;transform:none}}
@keyframes hPlugIn{from{transform:translateX(-74px)}72%{transform:translateX(5px)}to{transform:none}}
@keyframes hLedOn{from{fill:#39414e}to{fill:#6fbf73}}@keyframes hLedBlink{0%,100%{fill:#6fbf73}50%{fill:#39414e}}
@keyframes hScanMove{0%{opacity:0;transform:translateY(0)}15%,85%{opacity:.9}100%{opacity:0;transform:translateY(var(--dy,64px))}}
@keyframes hSweepX{from{transform:scaleX(0)}to{transform:scaleX(1)}}@keyframes hDrawLine{from{stroke-dashoffset:700}to{stroke-dashoffset:0}}
@keyframes hGateIn{from{opacity:0;transform:scaleY(0)}to{opacity:1;transform:scaleY(1)}}
@keyframes hBellShake{0%,100%{transform:rotate(0)}25%{transform:rotate(9deg)}75%{transform:rotate(-9deg)}}
@keyframes hShakeX{0%,100%{transform:none}25%{transform:translateX(-4px)}75%{transform:translateX(4px)}}
.ab-visual.h-final svg *{animation:none!important}.ab-visual.h-final .h-anim{opacity:1;transform:none}
.ab-visual.h-final .h-a-dim{opacity:.42}.ab-visual.h-final .h-a-draw{stroke-dashoffset:0}.ab-visual.h-final .h-a-sweep{transform:scaleX(1)}
@media (prefers-reduced-motion: reduce){.ab-svg.h-svg .h-anim{animation:none!important;opacity:1;transform:none}.ab-svg.h-svg .h-a-dim{opacity:.42}.ab-svg.h-svg .h-a-draw{stroke-dashoffset:0}}

/* score-evidence-vim (시험판 좌표·지연·칩 문구 그대로, 이름만 sc- 접두) */
  .subscene{display:none}
  .subscene.on{display:block}
  /* 새 편 장면: 전환은 짧게 페이드, 장면 안 움직임은 처음 약 1초 안에 끝나고 나머지는 정지 상태로 유지 */
  .ab-visual.ab-score .subscene.on{animation:sceneFade .3s ease both}
  .ab-visual.ab-score .subscene .anim{animation-duration:.55s}
  @keyframes sceneFade{from{opacity:0}to{opacity:1}}

.ab-visual.ab-score{--accent:#6ea8fe;--red:#e5736b;--amber:#d9a441;--green:#6fbf73;--text:#e6e8eb;--muted:#8b93a1}
.ab-visual.ab-score .sc-scene{width:100%;height:auto;display:block}
.ab-visual.ab-score .sc-titlecard{text-align:center;padding:20px 8px}
.ab-visual.ab-score .sc-titlecard .sc-big{font-size:clamp(20px,5vw,27px);font-weight:600;line-height:1.45;color:#6ea8fe;position:relative;display:inline-block;padding-bottom:8px}
.ab-visual.ab-score.k-final svg *{animation:none!important}
.ab-visual.ab-score.k-final .anim{opacity:1;transform:none}
.ab-current .hl{color:#6ea8fe}
  /* 장비 장면: 선과 면으로 그린 장비, 포트·케이블·상태등 */
.ab-visual.ab-score .sc-scene{width:100%;height:auto;display:block}
.ab-visual.ab-score .sc-scene text{font-family:inherit}
.ab-visual.ab-score .sc-dev-body{fill:#1c2129;stroke:#3d4655;stroke-width:1.5}
.ab-visual.ab-score .sc-dev-face{fill:#10141a;stroke:#2a303a;stroke-width:1}
.ab-visual.ab-score .sc-dev-line{stroke:#39424f;stroke-width:1.5}
.ab-visual.ab-score .sc-port{fill:#0a0d11;stroke:#4c5768;stroke-width:1.5}
.ab-visual.ab-score .sc-port-hot{fill:none;stroke:var(--accent);stroke-width:2}
.ab-visual.ab-score .sc-led{fill:#39414e}
.ab-visual.ab-score .sc-led-on{fill:var(--green)} .sc-led-amber{fill:var(--amber)} .sc-led-red{fill:var(--red)} .sc-led-blue{fill:var(--accent)}
.ab-visual.ab-score .sc-txt{fill:var(--text);font-size:22px;font-weight:600}
.ab-visual.ab-score .sc-txt-s{fill:var(--text);font-size:19px;font-weight:600}
.ab-visual.ab-score .sc-chip-t{fill:var(--text);font-size:18.5px;font-weight:600}
.ab-visual.ab-score .sc-sub{fill:var(--muted);font-size:17px}
.ab-visual.ab-score .sc-mono{fill:#b7bdc7;font-family:ui-monospace,Menlo,monospace;font-size:18px}
.ab-visual.ab-score .sc-big-t{font-size:46px;font-weight:700;fill:var(--text)}
.ab-visual.ab-score .sc-hot-t{fill:var(--accent)} .sc-bad-t{fill:var(--red)} .sc-ok-t{fill:var(--green)}
.ab-visual.ab-score .sc-amber-t{fill:var(--amber)} .sc-dim-t{fill:var(--muted)}
.ab-visual.ab-score .sc-cable{stroke:var(--accent);stroke-width:5;fill:none;stroke-linecap:round}
.ab-visual.ab-score .sc-plug{fill:#2a303a;stroke:var(--accent);stroke-width:1.5}
.ab-visual.ab-score .sc-link{stroke:#4c5768;stroke-width:2.5;fill:none}
.ab-visual.ab-score .sc-gate{stroke:var(--red);stroke-width:3;stroke-linecap:round}
.ab-visual.ab-score .sc-chip-r{fill:#161a20;stroke:#3d4655;stroke-width:1.5}
.ab-visual.ab-score .sc-chip-hot{stroke:var(--accent)} .sc-chip-bad{stroke:var(--red)}
.ab-visual.ab-score .sc-chip-ok{stroke:var(--green)} .sc-chip-amber{stroke:var(--amber)}
.ab-visual.ab-score .sc-zone{fill:rgba(255,255,255,.015);stroke:#39424f;stroke-width:1.5;stroke-dasharray:6 5}
.ab-visual.ab-score .sc-zone-bad{stroke:var(--red)}
.ab-visual.ab-score .sc-panel{fill:#12161c;stroke:#2a303a;stroke-width:1.5}
.ab-visual.ab-score .sc-panel-hot{stroke:var(--accent)}
.ab-visual.ab-score .sc-shield{fill:rgba(110,168,254,.12);stroke:var(--accent);stroke-width:2}
.ab-visual.ab-score .sc-bell{fill:rgba(217,164,65,.14);stroke:var(--amber);stroke-width:2}
.ab-visual.ab-score .sc-underline{fill:var(--accent)}
.ab-visual.ab-score .sc-scanbar{fill:var(--accent);opacity:0}
.ab-visual.ab-score .sc-gap-row{fill:rgba(217,164,65,.08);stroke:var(--amber);stroke-width:1}
.ab-visual.ab-score .anim{transform-box:fill-box}
.ab-visual.ab-score .a-sweep{transform-origin:left center}
.ab-visual.ab-score .a-gate,.ab-visual.ab-score .a-bell{transform-origin:top center}

.ab-visual.ab-score .a-rise{animation:riseIn .55s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-slide-l{animation:slideL .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-slide-r{animation:slideR .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-drop{animation:dropIn .6s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-pop{animation:popIn .5s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-packet{animation:packet calc(.95s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-packet-slow{animation:packet calc(3.1s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-bar{transform-origin:bottom center}
.ab-visual.ab-score .a-bar{animation:barGrow calc(.8s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-wait{animation:waitPulse 1.1s ease 3;animation-delay:calc(var(--d,0s)/var(--speed,1))}
  @keyframes barGrow{from{opacity:0;transform:scaleY(0)}to{opacity:1;transform:scaleY(1)}}
  @keyframes waitPulse{0%,100%{opacity:1}50%{opacity:.45}}
.ab-visual.ab-score .a-packet-y{animation:packetY calc(.95s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-bounce{animation:bounceBack calc(1.5s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-plug{animation:plugIn calc(1.05s/var(--speed,1)) cubic-bezier(.25,.8,.3,1) both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-led{animation:ledOn .35s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-blink{animation:ledBlink .55s ease 3;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-scan{animation:scanMove calc(1.5s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-dim{animation:dimOut .85s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-sweep{animation:sweepX .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-draw{animation:drawLine calc(1s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1));stroke-dasharray:700}
.ab-visual.ab-score .a-gate{animation:gateIn .6s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-score .a-bell{animation:popIn .5s ease both,bellShake .55s ease 2;
    animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + .5s)/var(--speed,1))}
.ab-visual.ab-score .a-alarm{animation:popIn .5s ease both,shakeX .45s ease 2;
    animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + .5s)/var(--speed,1))}
.ab-visual.ab-score .a-check{animation:popIn .5s ease both,dimOut .85s ease both;
    animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + 1.75s)/var(--speed,1))}
  @keyframes slideL{from{opacity:0;transform:translateX(-48px)}to{opacity:1;transform:none}}
  @keyframes slideR{from{opacity:0;transform:translateX(48px)}to{opacity:1;transform:none}}
  @keyframes dropIn{from{opacity:0;transform:translateY(-28px)}to{opacity:1;transform:none}}
  @keyframes packet{from{opacity:0;transform:translateX(var(--dx,-180px))}18%{opacity:1}to{opacity:1;transform:none}}
  @keyframes packetY{from{opacity:0;transform:translateY(var(--dy,-90px))}18%{opacity:1}to{opacity:1;transform:none}}
  @keyframes bounceBack{0%{opacity:0;transform:none}15%{opacity:1}52%{transform:translateX(var(--dx,60px))}
    68%{transform:translateX(calc(var(--dx,60px) - 16px))}100%{opacity:1;transform:none}}
  @keyframes plugIn{from{transform:translateX(-74px)}72%{transform:translateX(5px)}to{transform:none}}
  @keyframes ledOn{from{fill:#39414e}to{fill:var(--green)}}
  @keyframes ledBlink{0%,100%{fill:var(--green)}50%{fill:#39414e}}
  @keyframes scanMove{0%{opacity:0;transform:translateY(0)}15%,85%{opacity:.9}100%{opacity:0;transform:translateY(var(--dy,64px))}}
  @keyframes sweepX{from{transform:scaleX(0)}to{transform:scaleX(1)}}
  @keyframes drawLine{from{stroke-dashoffset:700}to{stroke-dashoffset:0}}
  @keyframes gateIn{from{opacity:0;transform:scaleY(0)}to{opacity:1;transform:scaleY(1)}}
  @keyframes bellShake{0%,100%{transform:rotate(0)}25%{transform:rotate(9deg)}75%{transform:rotate(-9deg)}}
  @keyframes shakeX{0%,100%{transform:none}25%{transform:translateX(-4px)}75%{transform:translateX(4px)}}

@media (prefers-reduced-motion: reduce){.ab-visual.ab-score .subscene.on,.ab-visual.ab-score .anim{animation:none!important;opacity:1!important;transform:none!important}}
  /* 목적 편: 초안 B 채팅 입력·응답을 그대로 옮긴 장면 (초안 CSS 값 유지) */
  .pb-chat{display:flex;flex-direction:column;background:#191d26;border:1px solid #323a4a;border-radius:6px;overflow:hidden}
  .pb-chat-head{display:flex;align-items:center;gap:8px;padding:10px 16px;border-bottom:1px solid #262c38;font-size:.85rem;color:#9aa3b4}
  .pb-cdot{width:8px;height:8px;border-radius:50%;background:#3fae6a;flex:none}
  .pb-chat-body{padding:18px;display:flex;flex-direction:column;gap:14px;overflow:hidden}
  .pb-bubble{max-width:78%;padding:11px 15px;border-radius:12px;font-size:.94rem;line-height:1.55}
  .pb-bubble.pb-user{align-self:flex-end;background:#4c8dff;color:#fff;border-bottom-right-radius:4px}
  .pb-bubble.pb-user mark{background:rgba(255,255,255,.28);color:#fff;border-radius:3px;padding:0 3px}
  .pb-bubble.pb-ai{align-self:flex-start;background:#1f242f;border:1px solid #323a4a;border-bottom-left-radius:4px;width:min(78%,560px)}
  .pb-ai-title{font-weight:700;margin-bottom:8px}
  .pb-bubble.pb-ai ol,.pb-bubble.pb-ai ul{margin:0;padding-left:1.25em;color:#9aa3b4}
  .pb-bubble.pb-ai li{margin:3px 0}
  .pb-bubble.pb-ai li b{color:#e9ecf2;font-weight:600}
  .pb-ai-note{margin-top:10px;font-size:.85rem;color:#ecc27e;border-top:1px solid #323a4a;padding-top:9px}
  .pb-ai-note.pb-muted{color:#9aa3b4}
  .pb-ai-cards{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:4px}
  .pb-ai-card{border:1px solid #323a4a;border-radius:6px;padding:10px 12px;background:#191d26}
  .pb-ai-card b{display:block;font-size:.88rem;margin-bottom:3px}
  .pb-ai-card span{font-size:.8rem;color:#9aa3b4;line-height:1.45;display:block}
  .pb-ai-rows{display:flex;flex-direction:column;gap:8px}
  .pb-ai-row{display:flex;gap:10px;align-items:baseline;font-size:.9rem}
  .pb-ai-row .pb-tag{flex:none;font-size:.78rem;font-weight:700;color:#4c8dff;border:1px solid #1c2c4a;background:#16233c;border-radius:4px;padding:2px 7px}
  .pb-ai-row span{color:#9aa3b4}
  @keyframes pbRise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
  @keyframes pbSlide{from{opacity:0;transform:translateX(26px)}to{opacity:1;transform:none}}
  .ab-visual.ab-purpose .pb-anim{animation:pbRise .65s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
  .ab-visual.ab-purpose .pb-anim-r{animation:pbSlide .65s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
  #player:not(.is-playing) .ab-visual.ab-purpose .pb-anim,
  #player:not(.is-playing) .ab-visual.ab-purpose .pb-anim-r{animation-play-state:paused}
  @media (max-width:640px){
    .pb-bubble{max-width:94%;font-size:.88rem;padding:9px 12px}
    .pb-bubble.pb-ai{width:94%}
    .pb-chat-body{padding:12px;gap:10px}
    .pb-ai-cards{grid-template-columns:repeat(3,1fr);gap:6px}
    .pb-ai-card{padding:8px}
    .pb-ai-card b{font-size:.8rem}
    .pb-ai-card span{font-size:.72rem}
  }
  @media (prefers-reduced-motion: reduce){
    .ab-visual.ab-purpose .pb-anim,.ab-visual.ab-purpose .pb-anim-r{animation:none}
  }
  /* Jev 편: 확률 게이지·선택지 분포·판단 카드 */
  .bar-track{fill:#12161c;stroke:#2a303a;stroke-width:1.5}
  .bar-fill{fill:var(--accent)}
  .bar-fill-amber{fill:var(--amber)} .bar-fill-red{fill:var(--red)} .bar-fill-green{fill:var(--green)}
  .thresh{stroke:var(--amber);stroke-width:3;stroke-dasharray:6 5;stroke-linecap:round}
  .player-summary{white-space:pre-line}


.ab-player.ab-paused .ab-visual.ab-purpose .pb-anim,.ab-player.ab-paused .ab-visual.ab-purpose .pb-anim-r{animation-play-state:paused}
.ab-visual.ab-purpose .subscene.on{animation:sceneFade .3s ease both}
.ab-visual.ab-jev .subscene.on{animation:sceneFade .3s ease both}
.ab-visual.ab-jev .subscene .anim{animation-duration:.55s}
.ab-visual.ab-jev{--accent:#6ea8fe;--red:#e5736b;--amber:#d9a441;--green:#6fbf73;--text:#e6e8eb;--muted:#8b93a1}
.ab-visual.ab-jev .sc-scene{width:100%;height:auto;display:block}
.ab-visual.ab-jev .sc-titlecard{text-align:center;padding:20px 8px}
.ab-visual.ab-jev .sc-titlecard .sc-big{font-size:clamp(20px,5vw,27px);font-weight:600;line-height:1.45;color:#6ea8fe;position:relative;display:inline-block;padding-bottom:8px}
.ab-visual.ab-jev.j-final svg *{animation:none!important}
.ab-visual.ab-jev.j-final .anim{opacity:1;transform:none}
.ab-current .hl{color:#6ea8fe}
  /* 장비 장면: 선과 면으로 그린 장비, 포트·케이블·상태등 */
.ab-visual.ab-jev .sc-scene{width:100%;height:auto;display:block}
.ab-visual.ab-jev .sc-scene text{font-family:inherit}
.ab-visual.ab-jev .sc-dev-body{fill:#1c2129;stroke:#3d4655;stroke-width:1.5}
.ab-visual.ab-jev .sc-dev-face{fill:#10141a;stroke:#2a303a;stroke-width:1}
.ab-visual.ab-jev .sc-dev-line{stroke:#39424f;stroke-width:1.5}
.ab-visual.ab-jev .sc-port{fill:#0a0d11;stroke:#4c5768;stroke-width:1.5}
.ab-visual.ab-jev .sc-port-hot{fill:none;stroke:var(--accent);stroke-width:2}
.ab-visual.ab-jev .sc-led{fill:#39414e}
.ab-visual.ab-jev .sc-led-on{fill:var(--green)} .sc-led-amber{fill:var(--amber)} .sc-led-red{fill:var(--red)} .sc-led-blue{fill:var(--accent)}
.ab-visual.ab-jev .sc-txt{fill:var(--text);font-size:22px;font-weight:600}
.ab-visual.ab-jev .sc-txt-s{fill:var(--text);font-size:19px;font-weight:600}
.ab-visual.ab-jev .sc-chip-t{fill:var(--text);font-size:18.5px;font-weight:600}
.ab-visual.ab-jev .sc-sub{fill:var(--muted);font-size:17px}
.ab-visual.ab-jev .sc-mono{fill:#b7bdc7;font-family:ui-monospace,Menlo,monospace;font-size:18px}
.ab-visual.ab-jev .sc-big-t{font-size:46px;font-weight:700;fill:var(--text)}
.ab-visual.ab-jev .sc-hot-t{fill:var(--accent)} .sc-bad-t{fill:var(--red)} .sc-ok-t{fill:var(--green)}
.ab-visual.ab-jev .sc-amber-t{fill:var(--amber)} .sc-dim-t{fill:var(--muted)}
.ab-visual.ab-jev .sc-cable{stroke:var(--accent);stroke-width:5;fill:none;stroke-linecap:round}
.ab-visual.ab-jev .sc-plug{fill:#2a303a;stroke:var(--accent);stroke-width:1.5}
.ab-visual.ab-jev .sc-link{stroke:#4c5768;stroke-width:2.5;fill:none}
.ab-visual.ab-jev .sc-gate{stroke:var(--red);stroke-width:3;stroke-linecap:round}
.ab-visual.ab-jev .sc-chip-r{fill:#161a20;stroke:#3d4655;stroke-width:1.5}
.ab-visual.ab-jev .sc-chip-hot{stroke:var(--accent)} .sc-chip-bad{stroke:var(--red)}
.ab-visual.ab-jev .sc-chip-ok{stroke:var(--green)} .sc-chip-amber{stroke:var(--amber)}
.ab-visual.ab-jev .sc-zone{fill:rgba(255,255,255,.015);stroke:#39424f;stroke-width:1.5;stroke-dasharray:6 5}
.ab-visual.ab-jev .sc-zone-bad{stroke:var(--red)}
.ab-visual.ab-jev .sc-panel{fill:#12161c;stroke:#2a303a;stroke-width:1.5}
.ab-visual.ab-jev .sc-panel-hot{stroke:var(--accent)}
.ab-visual.ab-jev .sc-shield{fill:rgba(110,168,254,.12);stroke:var(--accent);stroke-width:2}
.ab-visual.ab-jev .sc-bell{fill:rgba(217,164,65,.14);stroke:var(--amber);stroke-width:2}
.ab-visual.ab-jev .sc-underline{fill:var(--accent)}
.ab-visual.ab-jev .sc-scanbar{fill:var(--accent);opacity:0}
.ab-visual.ab-jev .sc-gap-row{fill:rgba(217,164,65,.08);stroke:var(--amber);stroke-width:1}
.ab-visual.ab-jev .anim{transform-box:fill-box}
.ab-visual.ab-jev .a-sweep{transform-origin:left center}
.ab-visual.ab-jev .a-gate,.ab-visual.ab-jev .a-bell{transform-origin:top center}

.ab-visual.ab-jev .a-rise{animation:riseIn .55s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-slide-l{animation:slideL .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-slide-r{animation:slideR .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-drop{animation:dropIn .6s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-pop{animation:popIn .5s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-packet{animation:packet calc(.95s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-packet-slow{animation:packet calc(3.1s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-bar{transform-origin:bottom center}
.ab-visual.ab-jev .a-bar{animation:barGrow calc(.8s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-wait{animation:waitPulse 1.1s ease 3;animation-delay:calc(var(--d,0s)/var(--speed,1))}
  @keyframes barGrow{from{opacity:0;transform:scaleY(0)}to{opacity:1;transform:scaleY(1)}}
  @keyframes waitPulse{0%,100%{opacity:1}50%{opacity:.45}}
.ab-visual.ab-jev .a-packet-y{animation:packetY calc(.95s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-bounce{animation:bounceBack calc(1.5s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-plug{animation:plugIn calc(1.05s/var(--speed,1)) cubic-bezier(.25,.8,.3,1) both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-led{animation:ledOn .35s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-blink{animation:ledBlink .55s ease 3;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-scan{animation:scanMove calc(1.5s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-dim{animation:dimOut .85s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-sweep{animation:sweepX .7s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-draw{animation:drawLine calc(1s/var(--speed,1)) ease both;animation-delay:calc(var(--d,0s)/var(--speed,1));stroke-dasharray:700}
.ab-visual.ab-jev .a-gate{animation:gateIn .6s ease both;animation-delay:calc(var(--d,0s)/var(--speed,1))}
.ab-visual.ab-jev .a-bell{animation:popIn .5s ease both,bellShake .55s ease 2;
    animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + .5s)/var(--speed,1))}
.ab-visual.ab-jev .a-alarm{animation:popIn .5s ease both,shakeX .45s ease 2;
    animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + .5s)/var(--speed,1))}
.ab-visual.ab-jev .a-check{animation:popIn .5s ease both,dimOut .85s ease both;
    animation-delay:calc(var(--d,0s)/var(--speed,1)),calc((var(--d,0s) + 1.75s)/var(--speed,1))}
  @keyframes slideL{from{opacity:0;transform:translateX(-48px)}to{opacity:1;transform:none}}
  @keyframes slideR{from{opacity:0;transform:translateX(48px)}to{opacity:1;transform:none}}
  @keyframes dropIn{from{opacity:0;transform:translateY(-28px)}to{opacity:1;transform:none}}
  @keyframes packet{from{opacity:0;transform:translateX(var(--dx,-180px))}18%{opacity:1}to{opacity:1;transform:none}}
  @keyframes packetY{from{opacity:0;transform:translateY(var(--dy,-90px))}18%{opacity:1}to{opacity:1;transform:none}}
  @keyframes bounceBack{0%{opacity:0;transform:none}15%{opacity:1}52%{transform:translateX(var(--dx,60px))}
    68%{transform:translateX(calc(var(--dx,60px) - 16px))}100%{opacity:1;transform:none}}
  @keyframes plugIn{from{transform:translateX(-74px)}72%{transform:translateX(5px)}to{transform:none}}
  @keyframes ledOn{from{fill:#39414e}to{fill:var(--green)}}
  @keyframes ledBlink{0%,100%{fill:var(--green)}50%{fill:#39414e}}
  @keyframes scanMove{0%{opacity:0;transform:translateY(0)}15%,85%{opacity:.9}100%{opacity:0;transform:translateY(var(--dy,64px))}}
  @keyframes sweepX{from{transform:scaleX(0)}to{transform:scaleX(1)}}
  @keyframes drawLine{from{stroke-dashoffset:700}to{stroke-dashoffset:0}}
  @keyframes gateIn{from{opacity:0;transform:scaleY(0)}to{opacity:1;transform:scaleY(1)}}
  @keyframes bellShake{0%,100%{transform:rotate(0)}25%{transform:rotate(9deg)}75%{transform:rotate(-9deg)}}
  @keyframes shakeX{0%,100%{transform:none}25%{transform:translateX(-4px)}75%{transform:translateX(4px)}}

@media (prefers-reduced-motion: reduce){.ab-visual.ab-jev .subscene.on,.ab-visual.ab-jev .anim{animation:none!important;opacity:1!important;transform:none!important}}
.ab-visual.ab-jev .bar-track{fill:#12161c;stroke:#2a303a;stroke-width:1.5}.ab-visual.ab-jev .bar-fill{fill:var(--accent)}.ab-visual.ab-jev .bar-fill-amber{fill:var(--amber)}.ab-visual.ab-jev .bar-fill-red{fill:var(--red)}.ab-visual.ab-jev .bar-fill-green{fill:var(--green)}.ab-visual.ab-jev .thresh{stroke:var(--amber);stroke-width:3;stroke-dasharray:6 5;stroke-linecap:round}.ab-visual.ab-jev .gate{stroke:var(--red);stroke-width:3;stroke-linecap:round}.ab-visual.ab-jev .strike{stroke:var(--red);stroke-width:3;stroke-linecap:round}
</style>

<div class="ab-wrap" id="ab-wrap">
  <div id="ab-list-view">
    <p>짧은 보안 이야기를 음성으로 듣는 목록이다. 편을 누르면 재생 화면으로 이동한다.</p>
    <div class="ab-filters" id="ab-filters" aria-label="주제 필터"></div>
    <div class="ab-list" id="ab-list"></div>
  </div>
  <section class="ab-player ab-paused" id="ab-player" aria-label="오디오북 재생" hidden>
    <a class="ab-back" href="/audiobook/" id="ab-back">← 오디오북 목록</a>
    <h2 id="ab-now-title"></h2>
    <p class="ab-summary" id="ab-now-summary"></p>
    <div class="ab-stage">
      <div class="ab-current-wrap">
        <div class="ab-current" id="ab-current" aria-live="polite"></div>
        <div class="ab-underline" aria-hidden="true"><span id="ab-underline-fill"></span></div>
      </div>
      <div class="ab-visual" id="ab-visual"></div>
    </div>
    <div class="ab-playerbar">
      <div class="ab-time-row">
        <span id="ab-time-cur">0:00</span>
        <input class="ab-progress" id="ab-progress" type="range" min="0" max="1000" value="0" aria-label="재생 위치">
        <span id="ab-time-dur">0:00</span>
      </div>
      <div class="ab-controls-row">
        <div class="ab-controls">
          <button type="button" id="ab-prev" aria-label="이전 문장"><i class="fas fa-step-backward" aria-hidden="true"></i></button>
          <button type="button" class="ab-play" id="ab-play">▶ 재생</button>
          <button type="button" id="ab-next" aria-label="다음 문장"><i class="fas fa-step-forward" aria-hidden="true"></i></button>
        </div>
        <div class="ab-speeds" id="ab-speeds" aria-label="재생 속도">
          <button type="button" data-speed="0.75" aria-pressed="false">0.75배</button>
          <button type="button" data-speed="1" aria-pressed="true">1배</button>
          <button type="button" data-speed="1.25" aria-pressed="false">1.25배</button>
          <button type="button" data-speed="1.5" aria-pressed="false">1.5배</button>
        </div>
      </div>
      <div class="ab-count" id="ab-count"></div>
    </div>
    <details class="ab-all">
      <summary>문장 목록에서 눌러 재생</summary>
      <div class="ab-sentences" id="ab-sentences"></div>
    </details>
    <div class="ab-related"><a id="ab-related" href="#"></a></div>
  </section>
  <noscript>자바스크립트를 켜면 오디오북 목록과 재생 화면이 나온다.</noscript>
</div>

<script>
(function(){
var TRACKS=[{"id": "jev-probability-judgment", "title": "말 대신 확률로 판단하는 AI", "summary": "클로드와 코덱스 시대가 끝났다는 주장과 Jev를, 보안 관제의 경보 분류·리스크 점수 기준으로 보기", "source": "출처: Diogo Almeida ‘What’s next after RLHF’, TypeSafe AI ‘Introducing System One Models & Jev’ (2026-09-15). 속도·비용 수치는 회사 발표이며 독립 검증 전이에요.", "date": "2027-01-01", "topic": "AI 활용", "audio": "/assets/audio/jev-probability-judgment.mp3.b64", "duration_seconds": 70.73, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "오늘은 “클로드와 코덱스의 시대는 끝났다”는 주장과, 말 대신 확률로 판단한다는 AI 이야기를 할게요.", "start": 0, "end": 7.48, "duration": 7.48, "visual": {"type": "title_card", "title": "말 대신 확률로 판단", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "말 대신 확률로 판단", "scenes": [{"title": "시대는 끝났다? 주장"}, {"title": "말 대신 확률 분포", "at": 3.74}]}}, {"index": 1, "text": "전 OpenAI 연구자 Diogo Almeida는, 오늘의 AI가 사람을 기쁘게 하도록 훈련돼 있다고 말해요.", "start": 7.83, "end": 15.07, "duration": 7.24, "visual": {"type": "diagram", "title": "사람을 기쁘게 하도록 훈련", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "사람을 기쁘게 하도록 훈련", "scenes": [{"title": "그럴듯한 답변"}, {"title": "보이는 것과 맞는 것", "at": 3.62}]}}, {"index": 2, "text": "그래서 틀린 답도 맞는 것처럼 그럴듯하게 보여서, 사람 없이 자동으로 맡기기가 어렵다는 거예요.", "start": 15.42, "end": 21.82, "duration": 6.4, "visual": {"type": "diagram", "title": "틀린 답도 그럴듯하게", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "틀린 답도 그럴듯하게", "scenes": [{"title": "맞는 것처럼 보이는 답"}, {"title": "사람 없이 맡기기 어렵다", "at": 3.2}]}}, {"index": 3, "text": "그가 만든 Jev는 문장을 쓰지 않고, 선택지마다 확률을 매겨 판단만 한다고 해요.", "start": 22.17, "end": 28.29, "duration": 6.12, "visual": {"type": "diagram", "title": "Jev, 판단만 한다", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "Jev, 판단만 한다", "scenes": [{"title": "문장 대신 확률 숫자"}, {"title": "선택지마다 확률", "at": 3.06}]}}, {"index": 4, "text": "다만 속도와 비용 수치는 회사인 TypeSafe AI의 발표이고, 독립 검증은 아직 안 됐어요.", "start": 28.64, "end": 35.36, "duration": 6.72, "visual": {"type": "diagram", "title": "회사 발표, 독립 검증 전", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "회사 발표, 독립 검증 전", "scenes": [{"title": "속도·비용 수치는 회사 발표"}, {"title": "독립 검증은 아직", "at": 3.36}]}}, {"index": 5, "text": "보안 관제에 옮기면, 경보가 정상인지 공격인지 확률로 나눠 보는 분류에 어울릴 수 있어요.", "start": 35.71, "end": 41.87, "duration": 6.16, "visual": {"type": "diagram", "title": "경보 분류에 옮기면", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "경보 분류에 옮기면", "scenes": [{"title": "정상·애매·공격 확률"}, {"title": "공격 확률 높은 순으로", "at": 3.08}]}}, {"index": 6, "text": "리스크 점수처럼 숫자로 나오면, 임계값을 넘는 경우만 자동 대응 후보로 좁힐 수 있어요.", "start": 42.22, "end": 48.3, "duration": 6.08, "visual": {"type": "diagram", "title": "리스크 점수와 임계값", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "리스크 점수와 임계값", "scenes": [{"title": "임계값을 넘으면 후보"}, {"title": "구간마다 대응 나누기", "at": 3.04}]}}, {"index": 7, "text": "하지만 확률 숫자가 곧 정답은 아니에요. 어떤 로그를 보고 판단했는지 기록이 남아야 해요.", "start": 48.65, "end": 55.53, "duration": 6.88, "visual": {"type": "diagram", "title": "확률 숫자가 정답은 아니다", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "확률 숫자가 정답은 아니다", "scenes": [{"title": "정답이라는 뜻은 아님"}, {"title": "판단 기록 남기기", "at": 3.44}]}}, {"index": 8, "text": "말로 설명하는 방식과 확률로 판단하는 방식 중 무엇이 나은지는, 실제 경보 데이터로 틀린 비율을 재 봐야 알아요.", "start": 55.88, "end": 64.2, "duration": 8.32, "visual": {"type": "diagram", "title": "실제 경보 데이터로 재 보기", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "실제 경보 데이터로 재 보기", "scenes": [{"title": "정상·공격 경보로 검증"}, {"title": "틀린 비율로 비교", "at": 4.16}]}}, {"index": 9, "text": "정리하면, 그럴듯한 말보다 틀렸을 때 얼마나 틀리는지 숫자로 확인하고 맡기는 거예요.", "start": 64.55, "end": 70.71, "duration": 6.16, "visual": {"type": "title_card", "title": "숫자로 확인하고 맡기기", "description": "확률 게이지·선택지 분포·판단 카드 애니메이션", "content": "숫자로 확인하고 맡기기", "scenes": [{"title": "말·숫자·틀린 비율"}, {"title": "확인하고 맡기기", "at": 3.08}]}}]}, {"id": "purpose-before-task", "title": "작업보다 목적을 먼저 말하기", "summary": "PPT 만들어 줘 대신 왜 만드는지, 누가 보는지, 무엇을 결정할지를 말하면 달라지는 것", "date": "2027-01-01", "topic": "AI 활용", "audio": "/assets/audio/purpose-before-task.mp3.b64", "duration_seconds": 70.69, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "오늘은 AI에게 일을 시킬 때, 작업보다 목적을 먼저 말하는 이야기를 할게요.", "start": 0, "end": 5.88, "duration": 5.88, "visual": {"type": "title_card", "title": "작업보다 목적 먼저", "description": "채팅 입력·응답 애니메이션", "content": "작업보다 목적 먼저", "scenes": [{"title": "입력창에 목적 쓰기"}, {"title": "전송하면 응답이 달라진다", "at": 2.94}]}}, {"index": 1, "text": "“PPT 만들어 줘”라고만 하면 목차와 제목은 나오지만, 누구를 설득해야 하는지는 AI가 몰라요.", "start": 6.23, "end": 13.39, "duration": 7.16, "visual": {"type": "diagram", "title": "PPT 만들어 줘만 말하면", "description": "채팅 입력·응답 애니메이션", "content": "PPT 만들어 줘만 말하면", "scenes": [{"title": "작업만 입력해 전송"}, {"title": "목차만 나오고 목적은 모름", "at": 3.4}]}}, {"index": 2, "text": "그래서 내용은 정리돼 있어도, 정작 필요한 한 장이 빠질 수 있어요.", "start": 13.74, "end": 18.1, "duration": 4.36, "visual": {"type": "diagram", "title": "필요한 한 장이 빠진다", "description": "채팅 입력·응답 애니메이션", "content": "필요한 한 장이 빠진다", "scenes": [{"title": "정리된 목차와 빠진 한 장"}]}}, {"index": 3, "text": "대신 목적까지 말해 보세요. “신규 기능 출시를 결정하는 5분짜리 발표야”처럼요.", "start": 18.45, "end": 24.57, "duration": 6.12, "visual": {"type": "diagram", "title": "목적까지 말하기", "description": "채팅 입력·응답 애니메이션", "content": "목적까지 말하기", "scenes": [{"title": "목적 문장을 입력"}, {"title": "결정에 맞춰 다시 고른다", "at": 3.0}]}}, {"index": 4, "text": "첫 장에는 고객이 겪는 문제를, 마지막 장에는 오늘 결정할 한 가지를 적어 달라고 하면 기준이 생겨요.", "start": 24.92, "end": 32.08, "duration": 7.16, "visual": {"type": "diagram", "title": "첫 장과 마지막 장 기준", "description": "채팅 입력·응답 애니메이션", "content": "첫 장과 마지막 장 기준", "scenes": [{"title": "첫 장은 고객이 겪는 문제"}, {"title": "마지막 장은 오늘 결정할 한 가지", "at": 3.5}]}}, {"index": 5, "text": "목적, 보는 사람, 시간, 결정할 것. 이 네 가지가 AI가 자료를 고르는 기준이 돼요.", "start": 32.43, "end": 39.39, "duration": 6.96, "visual": {"type": "diagram", "title": "자료를 고르는 네 가지 기준", "description": "채팅 입력·응답 애니메이션", "content": "자료를 고르는 네 가지 기준", "scenes": [{"title": "목적·보는 사람·시간·결정할 것"}, {"title": "기준으로 자료를 거른다", "at": 3.4}]}}, {"index": 6, "text": "보안 관제에서도 같아요. 탐지 룰 설명 자료 대신, 운영에 넣을지 결정하는 회의 자료라고 말해 보세요.", "start": 39.74, "end": 46.54, "duration": 6.8, "visual": {"type": "diagram", "title": "탐지 룰 회의 자료로 바꾸기", "description": "채팅 입력·응답 애니메이션", "content": "탐지 룰 회의 자료로 바꾸기", "scenes": [{"title": "설명 자료 요청은 작업만"}, {"title": "결정하는 회의 자료로", "at": 3.3}]}}, {"index": 7, "text": "그러면 오탐, 놓치는 공격, 첫 2주 판단 기준이 앞으로 오고, 승인·보류·거절 중 고를 수 있게 정리돼요.", "start": 46.89, "end": 54.29, "duration": 7.4, "visual": {"type": "diagram", "title": "회의에서 고를 수 있게", "description": "채팅 입력·응답 애니메이션", "content": "회의에서 고를 수 있게", "scenes": [{"title": "판단 카드가 앞으로"}, {"title": "승인·보류·거절 중 고르기", "at": 3.6}]}}, {"index": 8, "text": "인시던트 보고도 경영진이 읽는다고 말하면, 영향과 현재 상태, 결정할 조치가 첫 장으로 와요.", "start": 54.64, "end": 61.72, "duration": 7.08, "visual": {"type": "diagram", "title": "경영진이 읽을 인시던트 보고", "description": "채팅 입력·응답 애니메이션", "content": "경영진이 읽을 인시던트 보고", "scenes": [{"title": "보는 사람을 먼저 말하기"}, {"title": "첫 장 요약이 재배열된다", "at": 3.4}]}}, {"index": 9, "text": "정리하면, 왜 만드는지, 누가 보는지, 무엇을 결정할지를 먼저 말하세요. 결과 형식을 정하는 건 그다음이에요.", "start": 62.07, "end": 70.47, "duration": 8.4, "visual": {"type": "title_card", "title": "목적 먼저, 형식은 그다음", "description": "채팅 입력·응답 애니메이션", "content": "목적 먼저, 형식은 그다음", "scenes": [{"title": "왜·누가·무엇을 결정할지"}, {"title": "형식은 마지막에 정하기", "at": 4.1}]}}]}, {"id": "score-evidence-vim", "title": "점수는 쌓고, 증거는 남기고, 파일은 함부로 열지 않기", "summary": "리스크 스코어로 나눠 대응하기, 장애 대응에서 증거 남기기, Vim modeline 취약점 확인하기", "date": "2027-01-01", "topic": "탐지와 대응", "audio": "/assets/audio/score-evidence-vim.mp3.b64", "duration_seconds": 65.15, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "오늘은 세 가지를 이야기할게요. 점수는 쌓고, 증거는 남기고, 파일은 함부로 열지 않기예요.", "start": 0.0, "end": 7.2, "duration": 7.2, "visual": {"type": "title_card", "title": "오늘의 세 가지", "description": "내레이션 구간마다 장면이 바뀐다", "content": "점수는 쌓고, 증거는 남기고, 파일은 함부로 열지 않기", "scenes": [{"title": "세 가지 제목"}, {"title": "세 가지 한눈에", "at": 3.48}]}}, {"index": 1, "text": "먼저 리스크 스코어예요. 한 번 틀렸다고 바로 막지 않고, 이상한 신호를 하나씩 점수로 쌓아요.", "start": 7.55, "end": 13.75, "duration": 6.2, "visual": {"type": "diagram", "title": "리스크 스코어, 신호를 쌓는다", "description": "내레이션 구간마다 장면이 바뀐다", "content": "신호 → 점수", "scenes": [{"title": "한 번 틀려도 바로 막지 않기"}, {"title": "신호가 쌓여 점수가 오른다", "at": 3.09}]}}, {"index": 2, "text": "점수가 낮으면 통과, 중간이면 추가 확인, 높으면 지연과 제한, 아주 높으면 차단으로 나눠요.", "start": 14.1, "end": 20.94, "duration": 6.84, "visual": {"type": "diagram", "title": "점수 구간마다 대응이 다르다", "description": "내레이션 구간마다 장면이 바뀐다", "content": "통과 · 추가 확인 · 지연과 제한 · 차단", "scenes": [{"title": "낮으면 통과, 중간이면 추가 확인"}, {"title": "높으면 제한, 아주 높으면 차단", "at": 3.42}]}}, {"index": 3, "text": "다음은 장애 대응이에요. 급할수록 먼저 지금 상태를 기록하고, 영향 범위를 확인해요.", "start": 21.29, "end": 27.41, "duration": 6.12, "visual": {"type": "diagram", "title": "장애 대응, 먼저 기록하고 범위 확인", "description": "내레이션 구간마다 장면이 바뀐다", "content": "상태 기록 → 영향 범위", "scenes": [{"title": "장애 순간, 지금 상태 기록"}, {"title": "영향 범위 확인", "at": 3.08}]}}, {"index": 4, "text": "고친 뒤에는 무엇을 언제 바꿨는지 남겨야 해요. 증거가 없으면 같은 장애를 또 겪어요.", "start": 27.76, "end": 33.92, "duration": 6.16, "visual": {"type": "diagram", "title": "무엇을 언제 바꿨는지 남기기", "description": "내레이션 구간마다 장면이 바뀐다", "content": "변경 기록 = 증거", "scenes": [{"title": "언제 무엇을 바꿨나"}, {"title": "증거를 남겨 반복 막기", "at": 3.08}]}}, {"index": 5, "text": "대응 순서를 미리 적어 두면, 당황한 순간에도 빠뜨리지 않고 움직일 수 있어요.", "start": 34.27, "end": 40.39, "duration": 6.12, "visual": {"type": "diagram", "title": "대응 순서를 미리 적어 두기", "description": "내레이션 구간마다 장면이 바뀐다", "content": "체크리스트", "scenes": [{"title": "미리 적어 둔 대응 순서"}, {"title": "단계대로 빠뜨리지 않기", "at": 3.07}]}}, {"index": 6, "text": "마지막은 Vim이에요. 모르는 파일을 터미널 Vim으로 열면, 파일 안 설정이 명령을 실행할 수 있어요.", "start": 40.74, "end": 47.9, "duration": 7.16, "visual": {"type": "diagram", "title": "모르는 파일을 Vim으로 열면", "description": "내레이션 구간마다 장면이 바뀐다", "content": "파일 열기 → 명령 실행", "scenes": [{"title": "모르는 파일을 Vim으로 열면 명령 실행"}]}}, {"index": 7, "text": "modeline이 켜져 있으면 README 같은 이름이어도 안심할 수 없어요.", "start": 48.25, "end": 52.77, "duration": 4.52, "visual": {"type": "diagram", "title": "modeline이 켜져 있으면", "description": "내레이션 구간마다 장면이 바뀐다", "content": "README여도 안심 금지", "scenes": [{"title": "modeline이 켜져 있으면 README도 안심 금지"}]}}, {"index": 8, "text": ":set modeline? 로 확인하고, 켜져 있으면 set nomodeline으로 꺼 두세요.", "start": 53.12, "end": 58.92, "duration": 5.8, "visual": {"type": "diagram", "title": "modeline 확인하고 끄기", "description": "내레이션 구간마다 장면이 바뀐다", "content": ":set modeline? → set nomodeline", "scenes": [{"title": "확인하고 nomodeline으로 끄기"}]}}, {"index": 9, "text": "정리하면, 점수는 쌓고 증거는 남기고 파일은 함부로 열지 않기예요.", "start": 59.27, "end": 64.91, "duration": 5.64, "visual": {"type": "title_card", "title": "오늘 핵심 정리", "description": "내레이션 구간마다 장면이 바뀐다", "content": "점수 · 증거 · 파일", "scenes": [{"title": "점수 · 증거 · 파일 한눈에 정리"}]}}], "related": "", "related_title": ""}, {"id": "slow-hidden-erased", "title": "느린 요청, 가려진 숫자, 지워진 이름", "summary": "슬로우로리스의 느린 연결, 헬스 체크가 가린 p95 숫자, sudo 뒤에 지워지는 원래 사용자 이름", "date": "2026-12-28", "topic": "탐지와 대응", "audio": "/assets/audio/slow-hidden-erased.mp3.b64", "duration_seconds": 88.05, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 오늘은 느린 요청, 가려진 숫자, 지워진 이름, 세 가지를 이야기할게요. 전부 눈에 잘 안 보여서 놓치기 쉬워요.", "keywords": ["느린 요청", "가려진 숫자", "지워진 이름"], "start": 0.0, "end": 9.4, "duration": 9.4, "visual": {"type": "title_card", "title": "느린 요청, 가려진 숫자, 지워진 이름", "description": "세 패널이 순서대로 등장한다", "content": "느린 요청 · 가려진 숫자 · 지워진 이름"}}, {"index": 1, "text": "먼저 슬로우로리스예요. 연결만 열어 두고 요청 헤더를 아주 천천히 한 줄씩 보내요. 요청이 안 끝나니 서버는 계속 기다려요.", "keywords": ["슬로우로리스", "요청 헤더", "계속 기다려요"], "start": 9.75, "end": 19.39, "duration": 9.64, "visual": {"type": "diagram", "title": "슬로우로리스, 헤더를 천천히 보낸다", "description": "헤더 칩이 느린 패킷으로 이동하고 서버가 기다린다", "content": "헤더 한 줄씩 → 서버 대기"}}, {"index": 2, "text": "이런 연결이 쌓이면 서버 자리가 차서 정상 사용자가 못 들어와요. 오래 열려 있는데 끝나지 않은 연결 수를 봐야 해요.", "keywords": ["정상 사용자", "오래 열려 있는데 끝나지 않은 연결"], "start": 19.74, "end": 27.18, "duration": 7.44, "visual": {"type": "diagram", "title": "느린 연결이 서버 자리를 채운다", "description": "연결 슬롯이 차고 정상 사용자가 튕긴다", "content": "느린 연결 누적 → 자리 없음"}}, {"index": 3, "text": "다음은 숫자예요. p95는 응답 시간을 줄 세웠을 때 95% 지점의 값인데, 빠른 헬스 체크 요청이 자주 섞여 들어와요.", "keywords": ["p95", "헬스 체크"], "start": 27.53, "end": 36.73, "duration": 9.2, "visual": {"type": "diagram", "title": "헬스 체크가 p95에 섞인다", "description": "빠른 헬스 체크 막대 사이에 느린 사용자 막대", "content": "헬스 체크 반복 + 사용자 요청"}}, {"index": 4, "text": "그러면 p95는 괜찮아 보여도 실제 사용자의 느린 요청은 가려져요. 헬스 체크는 빼고 따로 재야 해요.", "keywords": ["p95", "가려져요", "따로 재야"], "start": 37.08, "end": 44.56, "duration": 7.48, "visual": {"type": "diagram", "title": "p95는 괜찮아 보여도 사용자는 느리다", "description": "포함과 실제 사용자 패널 비교", "content": "헬스 체크 빼고 따로 재기"}}, {"index": 5, "text": "마지막은 이름이에요. sudo su -로 root 셸을 열면 원래 사용자 이름이 지워지고, sudo -i로 열면 이름이 남아요.", "keywords": ["sudo su -", "sudo -i", "원래 사용자 이름"], "start": 44.91, "end": 53.55, "duration": 8.64, "visual": {"type": "diagram", "title": "sudo su -와 sudo -i, 이름이 남는가", "description": "SUDO_USER가 지워지는 쪽과 남는 쪽", "content": "sudo su - 지워짐 / sudo -i 남음"}}, {"index": 6, "text": "그런데 둘 다 root 셸 안에서 친 명령은 하나씩 로그에 남지 않아요. 셸을 열었다는 기록만 남아요.", "keywords": ["root 셸", "로그에 남지 않아요"], "start": 53.9, "end": 61.18, "duration": 7.28, "visual": {"type": "log_screen", "title": "root 셸 안 명령은 로그에 없다", "description": "셸 열림 기록과 명령 기록 없음 구간", "content": "셸 열림 기록만 남음"}}, {"index": 7, "text": "명령까지 남기려면 sudo 뒤에 명령을 붙여 쓰는 편이 나아요. root 셸이 꼭 필요하면 이름이 남는 sudo -i가 나아요.", "keywords": ["sudo 뒤에 명령", "sudo -i"], "start": 61.53, "end": 69.53, "duration": 8.0, "visual": {"type": "diagram", "title": "sudo 뒤에 명령을 붙이면 남는다", "description": "명령마다 로그 체크가 쌓인다", "content": "sudo + 명령 → 명령마다 기록"}}, {"index": 8, "text": "정리하면 세 가지 다 같은 문제예요. 느려서, 숫자에 가려서, 이름이 지워져서 안 보여요. 안 보이는 구간부터 찾아야 해요.", "keywords": ["안 보이는 구간"], "start": 69.88, "end": 78.84, "duration": 8.96, "visual": {"type": "diagram", "title": "안 보이는 구간이 어디인지 찾기", "description": "느려서, 가려서, 지워져서 안 보이는 세 패널", "content": "안 보이는 구간부터 찾기"}}, {"index": 9, "text": "오늘 핵심은 하나예요. 경보가 조용하다고 안전한 게 아니에요. 느린 연결, 가려진 숫자, 지워진 이름을 확인해 보세요.", "keywords": ["느린 연결", "가려진 숫자", "지워진 이름"], "start": 79.19, "end": 87.83, "duration": 8.64, "visual": {"type": "title_card", "title": "조용하다고 안전한 게 아니다", "description": "세 가지 확인 칩과 종", "content": "느린 연결 · p95 · sudo 이름 확인"}}], "related": "", "related_title": ""}, {"id": "seen-and-left", "title": "보이는 것과 남는 것", "summary": "IDS와 IPS가 무엇을 보고 막는지, 그리고 HTTPS 주소에 넣은 토큰이 왜 로그에 남는지 짧게 정리한다.", "date": "2026-12-25", "topic": "탐지와 대응", "audio": "/assets/audio/seen-and-left.mp3.b64", "duration_seconds": 83.21, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 오늘은 보이는 것과 남는 것, 두 가지를 이야기할게요. 경보를 보는 장비와, 로그에 남는 토큰 이야기예요.", "keywords": ["보이는 것", "남는 것", "경보", "토큰"], "start": 0.0, "end": 8.56, "duration": 8.56, "visual": {"type": "title_card", "title": "보이는 것과 남는 것", "description": "제목 카드 아래 왼쪽에는 관제 모니터와 경보 종, 오른쪽에는 터미널 로그 화면이 나란히 rise로 등장한다. 가운데 보이는 것 칩과 남는 것 칩이 순서대로 pop으로 뜨고 밑줄이 sweep으로 그어진다. 작은 원형 흐름 점은 쓰지 않는다.", "content": "보이는 것과 남는 것"}}, {"index": 1, "text": "먼저 아이디에스예요. 네트워크를 지나가는 트래픽을 복사해서 보고, 이상한 패턴이 있으면 경보를 울려요. 직접 막지는 않아요.", "keywords": ["아이디에스", "복사해서 보고", "경보", "직접 막지는 않아요"], "start": 8.91, "end": 17.35, "duration": 8.44, "visual": {"type": "diagram", "title": "IDS는 보고 경보를 울린다", "description": "왼쪽 노트북에서 서버로 가는 연결선 옆에 IDS 장비 박스가 붙고, 복사된 트래픽 칩이 packet으로 IDS 화면으로 이동한다. 탐지 룰 칩이 뜨고 종이 bell 애니메이션으로 흔들리며 경보 칩이 pop으로 등장한다. 원래 연결선은 그대로 이어진다.", "content": "트래픽 복사 → 패턴 확인 → 경보"}}, {"index": 2, "text": "아이피에스는 다릅니다. 트래픽이 지나가는 길목에 서서, 공격으로 판단하면 그 자리에서 바로 차단해요.", "keywords": ["아이피에스", "길목", "바로 차단"], "start": 17.7, "end": 24.98, "duration": 7.28, "visual": {"type": "diagram", "title": "IPS는 길목에서 차단한다", "description": "노트북과 웹 서버 사이 길목에 IPS 방패 장비가 서 있다. 침입 시도 칩이 packet으로 IPS 쪽으로 이동하다가 bounce로 튕겨 돌아오고, 차단 칩이 빨갛게 pop으로 뜬다. 정상 요청 칩은 게이트를 지나 서버로 통과한다.", "content": "침입 시도 → IPS 판단 → 차단"}}, {"index": 3, "text": "그래서 아이피에스는 잘못 판단하면 정상 업무까지 끊을 수 있어요. 어디에 두고, 얼마나 엄격하게 막을지가 중요해요.", "keywords": ["잘못 판단", "정상 업무", "엄격하게"], "start": 25.33, "end": 33.29, "duration": 7.96, "visual": {"type": "diagram", "title": "잘못 막으면 업무도 끊긴다", "description": "IPS 게이트 앞에서 정상 업무 칩과 침입 시도 칩이 나란히 멈춘다. 기준선 슬라이더가 엄격 쪽으로 이동하자 정상 업무 칩까지 빨간 X와 함께 막히고, 업무 중단 칩이 amber로 뜬다. 슬라이더를 되돌리면 정상 칩만 초록 체크와 함께 통과한다.", "content": "너무 엄격하면 정상 업무도 차단"}}, {"index": 4, "text": "야간 근무 중인 관제 분석가는 이 경보를 보고 판단해요. 진짜 공격인지, 평소와 다른 정상인지 맥락을 같이 확인하죠.", "keywords": ["야간 근무", "관제 분석가", "맥락"], "start": 33.64, "end": 41.92, "duration": 8.28, "visual": {"type": "log_screen", "title": "야간 근무와 경보 판단", "description": "어두운 관제 모니터 화면에 경보 로그 줄이 차례로 쌓이고, 분석가 자리 옆 시계 칩이 새벽 시간을 가리킨다. 경보 줄 아래 평소 접속 기록 줄이 나타나 두 줄이 나란히 강조되며, 맥락 확인 칩이 pop으로 뜬다.", "content": "02:13 경보 발생\n평소 접속 기록과 비교"}}, {"index": 5, "text": "이제 남는 것 이야기예요. 에이치티티피에스 주소 뒤에 붙는 쿼리스트링은, 오가는 동안에는 암호화돼서 중간에서 읽을 수 없어요.", "keywords": ["쿼리스트링", "암호화", "중간에서 읽을 수 없어요"], "start": 42.27, "end": 50.75, "duration": 8.48, "visual": {"type": "diagram", "title": "오가는 동안은 암호화된다", "description": "브라우저 노트북에서 웹 서버로 주소 칩이 packet 이동하고, 연결선 위에 자물쇠 방패가 pop으로 뜬다. 중간 지점의 눈 모양 대신 읽기 불가 칩이 회색으로 흐려지며 dim 처리되고, 주소 칩은 그대로 서버에 도착한다.", "content": "브라우저 → 암호화된 연결 → 웹 서버"}}, {"index": 6, "text": "그런데 주소 전체는 서버 접근 로그와 브라우저 기록에 그대로 남아요. 암호화는 오가는 동안만 지켜 주거든요.", "keywords": ["접근 로그", "브라우저 기록", "그대로 남아요"], "start": 51.1, "end": 58.42, "duration": 7.32, "visual": {"type": "log_screen", "title": "주소는 로그에 남는다", "description": "웹 서버 터미널 로그 화면에 접근 로그 줄이 mono로 나타나고, 주소 전체가 들어간 부분이 파란 밑줄 sweep으로 강조된다. 아래 브라우저 기록 패널에도 같은 주소 줄이 복사되어 쌓인다.", "content": "GET /callback?token=... 200\n브라우저 기록에도 같은 주소"}}, {"index": 7, "text": "그래서 토큰을 쿼리에 넣으면, 로그를 볼 수 있는 사람에게는 토큰이 그대로 보여요. 암호화와 상관없는 문제예요.", "keywords": ["토큰을 쿼리", "그대로 보여요", "암호화와 상관없는"], "start": 58.77, "end": 66.21, "duration": 7.44, "visual": {"type": "log_screen", "title": "토큰이 로그에 보인다", "description": "터미널 접근 로그 줄에서 token 뒤 값이 빨갛게 강조되고 확대 칩으로 pop 등장한다. 옆 관제 모니터의 로그 조회 화면에도 같은 토큰 값이 그대로 표시되며, 토큰 노출 칩이 amber로 뜬다.", "content": "?token=abc123... → 로그에서 그대로 보임"}}, {"index": 8, "text": "토큰은 주소가 아니라 헤더에 넣는 편이 나아요. 로그에 주소를 남길 때도 토큰 부분은 가려서 기록해야 해요.", "keywords": ["헤더", "가려서 기록"], "start": 66.56, "end": 73.92, "duration": 7.36, "visual": {"type": "diagram", "title": "토큰은 헤더에, 로그는 가려서", "description": "요청 패널이 주소 줄과 헤더 줄로 나뉘어 등장한다. 토큰 칩이 주소 줄에서 헤더 줄로 slide 이동하고, 아래 로그 줄의 토큰 값은 별표로 바뀌며 가려짐 칩이 초록으로 뜬다.", "content": "Authorization 헤더에 토큰 / 로그에서는 마스킹"}}, {"index": 9, "text": "정리하면, 경보가 무엇을 봤는지와 로그에 무엇이 남았는지를 같이 봐야 해요. 보이는 것과 남는 것, 둘 다 확인해 보세요.", "keywords": ["무엇을 봤는지", "무엇이 남았는지", "둘 다 확인"], "start": 74.27, "end": 82.99, "duration": 8.72, "visual": {"type": "title_card", "title": "보이는 것과 남는 것, 둘 다 보기", "description": "관제 모니터 왼쪽에는 경보 목록, 오른쪽에는 접근 로그가 나란히 뜨고 두 패널 사이 연결선이 draw로 그어진다. 마지막에 보이는 것과 남는 것 칩이 pop으로 등장하고 제목 밑줄이 sweep으로 그어진다.", "content": "경보가 본 것 + 로그에 남은 것"}}], "related": "", "related_title": ""}, {"id": "christmas-share-link", "title": "크리스마스 특집: 사진 공유 링크를 보냈을 뿐인데, 왜 누구나 볼 수 있을까", "summary": "가족 사진 앨범 링크를 보낼 때 나만 보기, 정한 사람만, 링크가 있는 누구나 설정이 어떻게 다른지 짧게 정리한다.", "date": "2026-12-25", "topic": "탐지와 대응", "audio": "/assets/audio/christmas-share-link.mp3.b64", "duration_seconds": 81.97, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 크리스마스에 가족 사진을 찍고 앨범 링크를 단톡방에 보내는 일, 많죠. 오늘은 그 링크 하나에 숨어 있는 공유 설정을 이야기할게요.", "keywords": ["가족 사진", "앨범 링크", "공유 설정"], "start": 0.0, "end": 9.76, "duration": 9.76, "visual": {"type": "title_card", "title": "크리스마스 가족 사진 링크", "description": "제목 카드 아래 스마트폰 채팅 화면이 뜨고, 가족 사진 앨범 카드와 링크 칩이 순서대로 나타난 뒤 단톡방 말풍선 쪽으로 slideR 이동한다. 작은 원형 점은 쓰지 않고 칩과 말풍선만 움직인다.", "content": "사진 공유 링크를 보냈을 뿐인데, 왜 누구나 볼 수 있을까"}}, {"index": 1, "text": "링크를 보냈다는 것과 볼 수 있는 사람을 정했다는 건 다른 일이에요. 공유 권한은 보통 나만 보기, 정한 사람만, 링크가 있는 누구나로 나뉘어요.", "keywords": ["볼 수 있는 사람", "나만 보기", "정한 사람만", "링크가 있는 누구나"], "start": 10.11, "end": 20.31, "duration": 10.2, "visual": {"type": "diagram", "title": "공유 권한 세 가지", "description": "관제 모니터 안에 세 패널이 왼쪽부터 pop으로 등장한다. 나만 보기에는 자물쇠 방패, 정한 사람만에는 초대 계정 칩 두 개, 링크가 있는 누구나에는 링크 칩과 열린 게이트가 그려진다.", "content": "나만 보기 / 정한 사람만 / 링크가 있는 누구나"}}, {"index": 2, "text": "나만 보기는 내 계정으로 로그인해야 열려요. 링크를 다른 사람에게 보내도 그 사람은 막히죠.", "keywords": ["나만 보기", "로그인", "막히죠"], "start": 20.66, "end": 27.42, "duration": 6.76, "visual": {"type": "diagram", "title": "나만 보기에서 막히는 링크", "description": "왼쪽 노트북에서 링크 칩이 packet으로 앨범 서버 쪽으로 이동하다가 빨간 게이트 앞에서 bounce로 튕겨 돌아온다. 서버 화면에는 내 계정만 허용 칩이 뜬다.", "content": "링크 전달 → 로그인 확인 → 차단"}}, {"index": 3, "text": "정한 사람만은 초대받은 계정만 열 수 있어요. 링크가 전달돼도 초대받지 않은 사람은 들어오지 못해요.", "keywords": ["정한 사람만", "초대받은 계정", "들어오지 못해요"], "start": 27.77, "end": 34.89, "duration": 7.12, "visual": {"type": "diagram", "title": "초대 계정만 통과", "description": "앨범 서버 앞에 계정 칩 세 개가 차례로 packet 이동한다. 초대받은 두 칩은 초록 체크와 함께 통과하고, 초대받지 않은 칩은 빨간 게이트에서 멈춘다.", "content": "초대 계정 ✓ / 초대받지 않은 계정 ✕"}}, {"index": 4, "text": "문제는 링크가 있는 누구나예요. 로그인하지 않아도 링크만 있으면 열리고, 전달받은 사람도 그대로 볼 수 있어요.", "keywords": ["링크가 있는 누구나", "로그인하지 않아도", "전달받은 사람"], "start": 35.24, "end": 42.6, "duration": 7.36, "visual": {"type": "diagram", "title": "링크만 있으면 열리는 앨범", "description": "링크 칩이 단톡방 노트북에서 다른 노트북, 또 다른 스마트폰으로 packet 이동하며 각 화면에 같은 가족 사진 앨범이 열린다. 마지막 화면 아래 어디까지 퍼졌는지 알 수 없음 칩이 amber로 뜬다.", "content": "링크 전달 → 로그인 없이 열림 → 또 전달"}}, {"index": 5, "text": "링크 주소가 길고 복잡해도 마찬가지예요. 맞히기 어렵다는 뜻이지, 권한을 확인한다는 뜻은 아니거든요.", "keywords": ["길고 복잡", "권한을 확인"], "start": 42.95, "end": 50.35, "duration": 7.4, "visual": {"type": "log_screen", "title": "긴 링크와 권한 확인은 다르다", "description": "터미널 화면에 긴 공유 주소 줄이 mono로 나타나고, 아래 권한 확인 없음 줄이 빨갛게 강조된다. 주소 줄은 흐려지고 권한 확인 줄 아래 파란 밑줄이 sweep으로 그어진다.", "content": "https://example.com/a/very-long-random-link\n권한 확인: 없음"}}, {"index": 6, "text": "보기 권한과 편집 권한도 나눠야 해요. 필요한 만큼만 여는 최소 권한이 핵심이에요. 볼 사람에게는 보기만 주세요.", "keywords": ["보기 권한", "편집 권한", "최소 권한"], "start": 50.7, "end": 59.1, "duration": 8.4, "visual": {"type": "diagram", "title": "보기와 편집 나누기", "description": "왼쪽 패널에는 눈 모양 대신 보기 칩과 사진 앨범, 오른쪽 패널에는 편집 칩과 삭제 경고가 나뉘어 등장한다. 가운데 최소 권한 칩이 pop으로 뜨고 편집 쪽 게이트가 닫힌다.", "content": "보기만 / 편집은 고칠 사람에게만 / 최소 권한"}}, {"index": 7, "text": "다 쓴 공유는 끄는 게 좋아요. 다만 이미 내려받은 파일은 공유를 꺼도 회수할 수 없어요.", "keywords": ["공유는 끄는", "내려받은 파일", "회수할 수 없어요"], "start": 59.45, "end": 65.45, "duration": 6.0, "visual": {"type": "diagram", "title": "공유를 꺼도 남은 파일", "description": "공유 스위치 칩이 켜짐에서 꺼짐으로 바뀌고 링크 게이트가 gate 애니메이션으로 닫힌다. 오른쪽 노트북 안 내려받은 사진 파일 칩은 그대로 남아 amber 밑줄이 그어진다.", "content": "공유 끄기 → 링크 차단 / 내려받은 파일은 남음"}}, {"index": 8, "text": "누가 언제 열었는지 볼 수 있는 기록을 접근 로그라고 해요. 정한 사람만으로 열면 이 기록을 확인하기 쉬워요.", "keywords": ["접근 로그", "누가 언제"], "start": 65.8, "end": 73.24, "duration": 7.44, "visual": {"type": "log_screen", "title": "접근 로그 확인", "description": "터미널 로그 화면에 계정과 시간 줄이 차례로 쌓인다. 초대 계정 줄은 초록 체크, 알 수 없는 접근 줄은 amber로 강조되고 아래 접근 로그 칩이 뜬다.", "content": "19:02 family-account 열람 ✓\n19:05 family-account 열람 ✓\n19:11 unknown 열람 ⚠"}}, {"index": 9, "text": "관제에서는 외부 공유가 켜진 파일과 접근 기록을 함께 봐요. 크리스마스 사진도 보내기 전에 설정 한 번만 확인해 보세요.", "keywords": ["외부 공유", "접근 기록", "설정 한 번만 확인"], "start": 73.59, "end": 81.75, "duration": 8.16, "visual": {"type": "title_card", "title": "보내기 전에 설정 확인", "description": "관제 모니터 왼쪽에는 외부 공유 파일 목록, 오른쪽에는 접근 로그가 나란히 뜨고 두 패널 사이 연결선이 draw로 그어진다. 마지막에 보내기 전에 설정 확인 칩이 pop으로 등장한다.", "content": "외부 공유 + 접근 기록을 함께 보기"}}], "related": "/security/share-link-permission/", "related_title": "관련 글: 사진 공유 링크를 보냈을 뿐인데, 왜 누구나 볼 수 있을까"}, {"id": "open-door-is-quiet", "title": "열린 문은 조용하다", "summary": "관리자 경로 로그에서 404 반복보다 200 성공 접근을 먼저 봐야 하는 이유와 NAC 격리, 셀프호스팅 탐지 도구", "date": "2026-12-24", "topic": "탐지와 대응", "audio": "/assets/audio/open-door-is-quiet.mp3.b64", "duration_seconds": 85.73, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 오늘은 웹 서버 로그를 볼 때, 시끄러운 기록보다 조용한 기록이 더 위험할 수 있다는 이야기를 할게요.", "start": 0.0, "end": 7.32, "duration": 7.32, "visual": {"type": "title_card", "title": "열린 문은 조용하다", "description": "제목 카드와 함께 오늘 주제를 한 줄로 보여준다.", "content": "404 반복보다 200 성공 접근을 먼저 보자"}}, {"index": 1, "text": "공격자는 관리자 페이지를 찾으려고 여러 주소를 두드려요. 없는 주소는 404, 즉 찾을 수 없다는 기록이 남아요.", "start": 7.67, "end": 15.95, "duration": 8.28, "visual": {"type": "log_screen", "title": "관리자 경로 탐색 로그", "description": "실제 웹 로그처럼 관리자 경로 요청과 404 응답이 반복되는 화면을 보여준다.", "content": "GET /admin/ 404\nGET /phpmyadmin/ 404\nGET /wp-admin/ 404\nGET /manager.html 404"}}, {"index": 2, "text": "그런데 그 사이에 200, 즉 성공했다는 기록이 섞여 있으면 이야기가 달라져요. 두드린 문은 울리고, 열린 문은 조용하거든요.", "start": 16.3, "end": 25.18, "duration": 8.88, "visual": {"type": "log_screen", "title": "404 사이에 섞인 200", "description": "404 목록 중간에 200 응답 한 줄을 강조해서 보여준다.", "content": "GET /admin/ 404\nGET /setup.php 200  ← 성공\nGET /wp-admin/ 404\nGET /setup.php 200  ← 또 성공"}}, {"index": 3, "text": "404가 반복되는 것만으로 경보를 만들면, 정작 성공한 접근을 놓칠 수 있어요. 경로와 상태 코드를 같이 봐야 해요.", "start": 25.53, "end": 34.01, "duration": 8.48, "visual": {"type": "table", "title": "경로와 상태 코드를 같이 보기", "description": "상태 코드만 볼 때와 경로까지 같이 볼 때의 차이를 표로 비교한다.", "content": "보는 방식 | 놓치는 것\n404 반복만 | 성공한 200 접근\n경로 + 상태 코드 | 없음"}}, {"index": 4, "text": "비슷한 생각은 회사 네트워크 입구에서도 써요. 랜 포트에 아무 기기나 꽂으면, 그 기기가 누구인지부터 확인하는 거예요.", "start": 34.36, "end": 42.36, "duration": 8.0, "visual": {"type": "diagram", "title": "랜 포트에 기기를 꽂는 순간", "description": "노트북이 랜 포트에 연결되고 확인 절차로 이어지는 그림을 보여준다.", "content": "기기 연결 → 신원 확인 → 허용 또는 격리"}}, {"index": 5, "text": "이 확인을 맡는 게 NAC예요. 직원, 협력사, 방문객을 나눠서, 기준에 못 미치면 격리된 네트워크로 보내요.", "start": 42.71, "end": 50.63, "duration": 7.92, "visual": {"type": "diagram", "title": "NAC가 기기를 나누는 방식", "description": "직원, 협력사, 방문객, 기준 미달 기기를 서로 다른 네트워크로 나누는 도식을 보여준다.", "content": "직원 → 업무 네트워크\n협력사 → 제한 네트워크\n방문객 → 인터넷만\n기준 미달 → 격리"}}, {"index": 6, "text": "미인가 기기가 붙은 것 자체가 탐지의 시작이고, 격리하는 게 곧 대응이에요. 탐지와 대응이 한 자리에서 이어지는 거죠.", "start": 50.98, "end": 59.06, "duration": 8.08, "visual": {"type": "diagram", "title": "탐지에서 대응까지 한 번에", "description": "미인가 기기 발견, 경보, 격리로 이어지는 흐름을 보여준다.", "content": "미인가 기기 발견 → 경보 → 자동 격리"}}, {"index": 7, "text": "이런 탐지 도구를 직접 운영하는 방법도 있어요. Wazuh는 로그를 모아 경보를 만들고, CrowdSec은 침입 시도를 찾아 차단해요.", "start": 59.41, "end": 68.89, "duration": 9.48, "visual": {"type": "table", "title": "Wazuh와 CrowdSec 역할 나누기", "description": "두 도구의 역할을 표로 나눠 보여준다.", "content": "도구 | 역할\nWazuh | 로그 수집, 탐지, 경보\nCrowdSec | 침입 탐지, 차단"}}, {"index": 8, "text": "다만 직접 운영하면 업데이트와 장애 대응까지 내 몫이에요. 테스트할 땐 빌리고, 돈이 되면 소유하라는 말이 그래서 나와요.", "start": 69.24, "end": 77.48, "duration": 8.24, "visual": {"type": "table", "title": "빌리기와 소유하기", "description": "유료 서비스를 빌릴 때와 직접 운영할 때의 부담 차이를 표로 보여준다.", "content": "방식 | 장점 | 부담\n빌리기 | 바로 시작 | 구독 비용\n소유하기 | 비용 절감 | 운영 책임"}}, {"index": 9, "text": "오늘 핵심은 하나예요. 시끄러운 404보다, 조용히 성공한 200을 먼저 보세요. 열린 문은 조용하니까요.", "start": 77.83, "end": 85.51, "duration": 7.68, "visual": {"type": "title_card", "title": "조용히 성공한 200을 먼저 보자", "description": "핵심 문장을 크게 보여주며 마무리한다.", "content": "열린 문은 조용하다"}}], "related": "/security/detection-rule-prove-it-wrong/", "related_title": "관련 글: 탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기"}, {"id": "detection-rule-prove-it-wrong", "title": "탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기", "summary": "탐지 룰을 오탐, 미탐, 우회라는 반례 세 가지로 일부러 깨보며 검증하는 방법", "date": "2026-12-24", "topic": "탐지 룰", "audio": "/assets/audio/detection-rule-prove-it-wrong.mp3.b64", "duration_seconds": 80.13, "pause_seconds": 0.35, "sentences": [{"index": 0, "text": "안녕하세요. 오늘은 보안 관제에서 쓰는 탐지 룰을, 만들었다고 끝내지 않고 틀렸다고 증명해보는 방법을 짧게 이야기할게요.", "start": 0.0, "end": 9.32, "duration": 9.32, "visual": {"type": "title_card", "title": "탐지 룰, 틀렸다고 증명해보기", "description": "제목 카드와 함께 탐지 룰이 무엇인지 한 줄로 보여준다.", "content": "탐지 룰 = 로그에서 이상한 패턴을 찾아 경보를 울리는 규칙"}}, {"index": 1, "text": "탐지 룰은 로그에서 이상한 패턴을 찾아 경보를 울리는 규칙이에요. 예를 들어 로그인 실패가 짧은 시간에 여러 번 반복되면 경보를 울리는 식이죠.", "start": 9.67, "end": 20.47, "duration": 10.8, "visual": {"type": "log_screen", "title": "로그인 실패 로그 예시", "description": "실제 로그 화면처럼 시간, 계정, 실패 기록이 줄줄이 쌓이는 모습을 보여준다.", "content": "09:01:12 login failed user=admin\n09:01:15 login failed user=admin\n09:01:18 login failed user=admin\n→ 경보: 로그인 실패 반복"}}, {"index": 2, "text": "그런데 룰을 만들었다고 바로 믿으면 안 돼요. 먼저 정상적인 행동에도 경보가 울리는지, 오탐부터 확인해야 해요.", "start": 20.82, "end": 29.14, "duration": 8.32, "visual": {"type": "diagram", "title": "오탐이 생기는 흐름", "description": "정상 행동이 룰에 걸려 경보가 울리는 흐름을 화살표 도식으로 보여준다.", "content": "정상 로그인 → 룰 조건 일치 → 경보 (오탐)"}}, {"index": 3, "text": "오탐이 많으면 진짜 경보가 와도 무시하게 돼요. 그래서 정상 로그를 넣어보고, 경보가 울리면 조건을 좁혀야 해요.", "start": 29.49, "end": 36.85, "duration": 7.36, "visual": {"type": "table", "title": "오탐 줄이기 전후", "description": "조건을 좁히기 전과 후의 경보 개수를 표로 비교한다.", "content": "조건 | 하루 경보 수\n실패 3회 이상 | 120건\n실패 10회 이상 + 외부 IP | 4건"}}, {"index": 4, "text": "다음은 반대쪽이에요. 공격이 있었는데 경보가 안 울리는 미탐을 찾아야 해요.", "start": 37.2, "end": 42.6, "duration": 5.4, "visual": {"type": "diagram", "title": "미탐이 생기는 흐름", "description": "공격 로그가 룰을 지나쳐 경보 없이 통과하는 흐름을 보여준다.", "content": "공격 시도 → 룰 조건 불일치 → 경보 없음 (미탐)"}}, {"index": 5, "text": "미탐은 로그가 아예 안 남을 때도 생겨요. 룰이 조용하다고 안전한 게 아니라, 볼 로그 자체가 없을 수도 있어요.", "start": 42.95, "end": 50.31, "duration": 7.36, "visual": {"type": "log_screen", "title": "로그가 비어 있는 구간", "description": "시간 순서 로그에서 중간 구간이 비어 있는 화면을 보여주며 수집 누락을 짚는다.", "content": "09:00 정상 로그\n09:05 (기록 없음)\n09:10 (기록 없음)\n09:15 정상 로그"}}, {"index": 6, "text": "세 번째는 우회예요. 공격자가 모양만 살짝 바꿔서 룰을 피하는 경우죠.", "start": 50.66, "end": 55.98, "duration": 5.32, "visual": {"type": "table", "title": "같은 공격, 다른 모양", "description": "원래 공격 문자열과 대소문자, 인코딩으로 바꾼 변형을 나란히 보여준다.", "content": "원래 | UNION SELECT\n변형 1 | union select\n변형 2 | %55NION %53ELECT"}}, {"index": 7, "text": "대문자만 찾는 룰은 소문자로 바꾸면 그냥 지나가요. 그래서 같은 뜻인데 모양이 다른 입력도 넣어봐야 해요.", "start": 56.33, "end": 63.65, "duration": 7.32, "visual": {"type": "log_screen", "title": "룰을 지나간 변형 입력", "description": "소문자 변형 입력이 경보 없이 통과한 로그 화면을 보여준다.", "content": "GET /search?q=union select ... 200\n경보: 없음"}}, {"index": 8, "text": "정리하면 순서는 세 가지예요. 정상 로그로 오탐을 보고, 공격 로그로 미탐을 보고, 변형 입력으로 우회를 보는 거예요.", "start": 64.0, "end": 72.6, "duration": 8.6, "visual": {"type": "diagram", "title": "검증 순서 세 가지", "description": "오탐, 미탐, 우회 세 단계를 순서 도식으로 한눈에 보여준다.", "content": "1. 정상 로그 → 오탐 확인\n2. 공격 로그 → 미탐 확인\n3. 변형 입력 → 우회 확인"}}, {"index": 9, "text": "이렇게 일부러 깨보면서 고친 룰이, 그냥 만든 룰보다 훨씬 믿을 만해요. 오늘 이야기는 여기까지예요.", "start": 72.95, "end": 79.91, "duration": 6.96, "visual": {"type": "title_card", "title": "깨보면서 고친 룰이 믿을 만하다", "description": "핵심 문장을 크게 보여주며 마무리한다.", "content": "탐지 룰은 만들었다고 끝이 아니다"}}], "related": "/security/detection-rule-prove-it-wrong/", "related_title": "관련 글: 탐지 룰은 만들었다고 끝이 아니다, 틀렸다고 증명해보기"}];
var list=document.getElementById('ab-list'),filters=document.getElementById('ab-filters');
var audio=new Audio();audio.preload='metadata';
var current=null,activeIndex=-1,blobCache={},loading=false,speed=1;
function fmt(s){s=Math.max(0,Math.floor(s||0));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0');}
function fmtDur(s){s=Math.max(0,Math.round(s||0));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0');}
function esc(s){return String(s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
function metaHTML(t){return '<div class="ab-meta"><span><i class="far fa-calendar" aria-hidden="true"></i>'+esc(t.date.replace(/-/g,'/'))+'</span><span><i class="far fa-folder-open" aria-hidden="true"></i>'+esc(t.topic)+'</span><span><i class="far fa-clock" aria-hidden="true"></i>'+fmtDur(t.duration_seconds)+'</span></div>';}
var topics=['전체'];TRACKS.forEach(function(t){if(topics.indexOf(t.topic)<0)topics.push(t.topic);});
topics.forEach(function(topic){
  var n=topic==='전체'?TRACKS.length:TRACKS.filter(function(t){return t.topic===topic;}).length;
  var b=document.createElement('button');b.type='button';b.className='ab-chip';b.textContent=topic+' '+n;
  b.setAttribute('aria-pressed',topic==='전체'?'true':'false');
  b.onclick=function(){filters.querySelectorAll('.ab-chip').forEach(function(x){x.setAttribute('aria-pressed','false');});b.setAttribute('aria-pressed','true');renderList(topic);};
  filters.appendChild(b);
});
function renderList(topic){
  list.innerHTML='';
  TRACKS.filter(function(t){return topic==='전체'||t.topic===topic;}).forEach(function(t){
    var card=document.createElement('a');card.className='ab-card';card.href='#'+t.id;
    card.setAttribute('aria-label','오디오북 '+t.title+' 듣기');
    card.innerHTML='<span class="ab-card-main"><h3>'+esc(t.title)+'</h3><p>'+esc(t.summary)+'</p>'+metaHTML(t)+'</span><span class="ab-listen" aria-hidden="true">듣기</span>';
    list.appendChild(card);
  });
  if(!list.children.length)list.textContent='이 주제의 오디오북이 아직 없다.';
}
function svgS(h,inner,label,cls){return '<svg class="ab-svg'+(cls?' '+cls:'')+'" viewBox="0 0 640 '+h+'" role="img" aria-label="'+esc(label||'')+'">'+inner+'</svg>';}
function tx(x,y,s,cls,anchor){return '<text x="'+x+'" y="'+y+'" class="'+(cls||'txt')+'" text-anchor="'+(anchor||'middle')+'">'+esc(s)+'</text>';}
function grp(inner,anim,d,extra){return '<g class="'+(anim||'a-rise')+'" style="--d:'+(d||0)+'s;'+(extra||'')+'">'+inner+'</g>';}
function chip(x,y,w,label,cls,anim,d,extra){return grp('<rect class="'+(cls||'chip')+'" x="'+x+'" y="'+y+'" width="'+w+'" height="37" rx="6"/>'+tx(x+w/2,y+25,label,'chip-t'),anim||'a-pop',d,extra);}
function arrowH(x1,x2,y,d,cls){return '<g class="a-rise" style="--d:'+(d||0)+'s"><line class="'+(cls||'link')+'" x1="'+x1+'" y1="'+y+'" x2="'+x2+'" y2="'+y+'"/><path d="M'+x2+' '+y+' l-12 -7 v14 z" fill="#4c5768"/></g>';}
function laptop(x,y,label,anim,d){
  return grp('<rect class="dev" x="'+x+'" y="'+y+'" width="150" height="94" rx="6"/>'
  +'<rect class="screen" x="'+(x+8)+'" y="'+(y+8)+'" width="134" height="78" rx="3"/>'
  +'<polygon points="'+(x-8)+','+(y+100)+' '+(x+158)+','+(y+100)+' '+(x+146)+','+(y+112)+' '+(x+4)+','+(y+112)+'" fill="#1c2129" stroke="#3d4655" stroke-width="1.5"/>'
  +(label?tx(x+75,y+134,label,'sub'):''),anim||'a-slideL',d);
}
function serverDev(x,y,w,h,label,anim,d){
  var u='',unitH=Math.min(34,(h-64)/3),cols=['#6fbf73','#6ea8fe','#8b93a1'];
  for(var i=0;i<3;i++){var uy=y+44+i*(unitH+8);u+='<rect class="screen" x="'+(x+14)+'" y="'+uy+'" width="'+(w-28)+'" height="'+unitH+'" rx="3"/><rect x="'+(x+24)+'" y="'+(uy+unitH/2-4)+'" width="8" height="8" fill="'+cols[i]+'"/><line class="link" x1="'+(x+44)+'" y1="'+(uy+unitH/2)+'" x2="'+(x+w-26)+'" y2="'+(uy+unitH/2)+'"/>';}
  return grp('<rect class="dev" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>'+(label?tx(x+w/2,y+30,label,'txt-s'):'')+u,anim||'a-slideR',d);
}
function switchDev(x,y,w,h,label,hotPort,ledDelay,anim,d){
  var p='',pw=(w-36)/6;
  for(var i=0;i<6;i++){var px=x+18+i*pw,hot=(i===hotPort);
    p+='<rect class="'+(hot?'port-hot':'port')+'" x="'+px+'" y="'+(y+h-76)+'" width="'+(pw-8)+'" height="34" rx="3"/>'
    +'<rect class="'+(hot?'a-led':'led')+'" style="--d:'+(ledDelay||0)+'s" x="'+(px+(pw-8)/2-8)+'" y="'+(y+h-92)+'" width="16" height="8"/>'
    +tx(px+(pw-8)/2,y+h-16,String(i+1),'sub');}
  return grp('<rect class="dev" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>'+(label?tx(x+18,y+32,label,'txt-s','start'):'')+p,anim||'a-rise',d);
}
function monitorDev(x,y,w,h,label,anim,d){
  return grp('<rect class="dev" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>'
  +'<rect class="screen" x="'+(x+10)+'" y="'+(y+10)+'" width="'+(w-20)+'" height="'+(h-20)+'" rx="3"/>'
  +'<rect class="dev" x="'+(x+w/2-8)+'" y="'+(y+h)+'" width="16" height="18"/>'
  +'<rect class="dev" x="'+(x+w/2-52)+'" y="'+(y+h+18)+'" width="104" height="8" rx="3"/>'
  +(label?tx(x+w/2,y+40,label,'txt-s'):''),anim||'a-rise',d);
}
function terminalDev(x,y,w,h,title,lines,anim,d){
  var s=grp('<rect class="dev" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>'
  +'<rect x="'+(x+16)+'" y="'+(y+14)+'" width="22" height="10" rx="5" fill="#e5736b"/>'
  +'<rect x="'+(x+46)+'" y="'+(y+14)+'" width="22" height="10" rx="5" fill="#d9a441"/>'
  +'<rect x="'+(x+76)+'" y="'+(y+14)+'" width="22" height="10" rx="5" fill="#6fbf73"/>'
  +tx(x+w-16,y+26,title||'웹 서버 로그','sub','end')
  +'<line class="link" x1="'+x+'" y1="'+(y+40)+'" x2="'+(x+w)+'" y2="'+(y+40)+'"/>',anim||'a-rise',d);
  lines.forEach(function(l,i){
    var ly=y+78+i*38;
    if(l.gap){s+=grp('<rect x="'+(x+12)+'" y="'+(ly-24)+'" width="'+(w-24)+'" height="34" rx="3" fill="rgba(217,164,65,.16)"/>'+tx(x+20,ly,l.t,'mono amber','start'),'a-rise',l.d);}
    else if(l.dim){s+='<g class="a-dim" style="--d:'+l.d+'s">'+grp(tx(x+20,ly,l.t,'mono '+(l.cls||''),'start'),'a-rise',l.d)+'</g>';}
    else{s+=grp(tx(x+20,ly,l.t,'mono '+(l.cls||''),'start'),'a-rise',l.d);}
    if(l.hot)s+='<rect class="a-sweep" style="--d:'+(l.d+0.5)+'s" x="'+(x+20)+'" y="'+(ly+8)+'" width="'+(w-70)+'" height="3" fill="#6ea8fe"/>';
  });
  return s;
}
function shieldAt(cx,cy,r,anim,d){
  return grp('<path class="shield" d="M'+cx+' '+(cy-r)+' l'+(r*0.82)+' '+(r*0.32)+' v'+(r*0.72)+' q0 '+(r*0.78)+' '+(-r*0.82)+' '+(r*1.05)+' q'+(-r*0.82)+' '+(-r*0.27)+' '+(-r*0.82)+' '+(-r*1.05)+' v'+(-r*0.72)+' z"/>'
  +'<path d="M'+(cx-r*0.38)+' '+cy+' l'+(r*0.28)+' '+(r*0.3)+' l'+(r*0.52)+' '+(-r*0.58)+'" fill="none" stroke="#6ea8fe" stroke-width="4" stroke-linecap="round"/>',anim||'a-pop',d);
}
function bellAt(cx,cy,r,anim,d){
  return grp('<path class="bell" d="M'+(cx-r*0.62)+' '+(cy+r*0.55)+' q0 '+(-r*1.25)+' '+(r*0.62)+' '+(-r*1.25)+' q'+(r*0.62)+' 0 '+(r*0.62)+' '+(r*1.25)+' l'+(r*0.22)+' '+(r*0.42)+' h'+(-r*1.68)+' z"/>'
  +'<rect x="'+(cx-r*0.2)+'" y="'+(cy+r*1.05)+'" width="'+(r*0.4)+'" height="'+(r*0.4)+'" fill="#d9a441"/>',anim||'a-bell',d);
}
function ruleBox(x,y,w,h,label,anim,d){
  return grp('<rect class="dev" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>',anim||'a-rise',d)
  +shieldAt(x+w/2,y+h/2-16,Math.min(34,w/4),'a-pop',(d||0)+0.3)
  +grp(tx(x+w/2,y+h-16,label,'txt-s'),'a-rise',(d||0)+0.3);
}
function panel(x,y,w,h,title,sub,cls,anim,d){
  return grp('<rect class="'+(cls||'panel')+'" x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6"/>'
  +tx(x+w/2,y+h/2-8,title,'txt')+(sub?tx(x+w/2,y+h/2+30,sub,'sub'):''),anim||'a-pop',d);
}

function cGrp(inner,cls,d,extra){return '<g class="c-anim '+(cls||'c-rise')+'" style="--d:'+(d||0)+'s;'+(extra||'')+'">'+inner+'</g>';}
function cTx(x,y,str,cls,anchor,fill,extra){return '<text x="'+x+'" y="'+y+'" class="'+(cls||'txt-s')+'" text-anchor="'+(anchor||'middle')+'"'+(fill?' fill="'+fill+'"':'')+(extra?' '+extra:'')+'>'+esc(str)+'</text>';}
function cChip(x,y,w,label,color,cls,d,extra){
  return cGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="37" rx="6" fill="#161a20" stroke="'+(color||'#2a303a')+'" stroke-width="1.5"/>'
  +cTx(x+w/2,y+25,label,'chip-t','middle',color||null),cls||'c-pop',d,extra);
}
function cAlbum(x,y,w,h,cls,d){
  var tw=w*0.34,tx0=x+w/2-tw/2,ty=y+h*0.18,th=h*0.62,cx=x+w/2;
  return cGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6" fill="#0f1115" stroke="#2a303a" stroke-width="1.5"/>'
  +'<polygon points="'+cx+','+ty+' '+(tx0+tw)+','+(ty+th)+' '+tx0+','+(ty+th)+'" fill="#6fbf73" opacity="0.8"/>'
  +'<rect x="'+(cx-4)+'" y="'+(ty+th)+'" width="8" height="'+(h*0.12)+'" fill="#8b93a1"/>'
  +'<polygon points="'+cx+','+(ty-9)+' '+(cx+5)+','+(ty+2)+' '+(cx-5)+','+(ty+2)+'" fill="#d9a441"/>',cls||'c-pop',d);
}
function cPhone(x,y,w,h,cls,d){
  return cGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="12" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'
  +'<rect x="'+(x+w/2-18)+'" y="'+(y+8)+'" width="36" height="6" rx="3" fill="#2a303a"/>',cls||'c-rise',d);
}
function cLaptop(x,y,w,cls,d){
  var h=w*0.62;
  return cGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'
  +'<rect x="'+(x-8)+'" y="'+(y+h)+'" width="'+(w+16)+'" height="9" rx="4" fill="#2a303a"/>',cls||'c-rise',d);
}
function cServer(x,y,w,cls,d){
  var u='';
  for(var i=0;i<3;i++){var uy=y+i*46;
    u+='<rect x="'+x+'" y="'+uy+'" width="'+w+'" height="38" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'
    +'<rect class="c-anim c-led" style="--d:'+(i*0.35)+'s" x="'+(x+12)+'" y="'+(uy+14)+'" width="18" height="9" rx="4" fill="#6fbf73"/>'
    +'<rect x="'+(x+40)+'" y="'+(uy+14)+'" width="'+(w-58)+'" height="9" rx="4" fill="#2a303a"/>';}
  return cGrp(u,cls||'c-rise',d);
}
function cGate(x,y,h,color,cls,d,len){
  len=len||86;
  return cGrp('<rect x="'+(x-5)+'" y="'+(y-8)+'" width="10" height="'+(h+16)+'" rx="4" fill="#2a303a"/>'
  +'<rect x="'+x+'" y="'+(y+h/2-5)+'" width="'+len+'" height="10" rx="5" fill="'+color+'"/>'
  +'<rect x="'+(x+len-8)+'" y="'+(y+h/2-13)+'" width="9" height="26" rx="4" fill="'+color+'"/>',cls,d);
}
function cShield(x,y,sz,color,cls,d){
  return cGrp('<path d="M'+(x+sz/2)+' '+y+' L'+(x+sz)+' '+(y+sz*0.18)+' V'+(y+sz*0.55)+' Q'+(x+sz)+' '+(y+sz*0.88)+' '+(x+sz/2)+' '+(y+sz)+' Q'+x+' '+(y+sz*0.88)+' '+x+' '+(y+sz*0.55)+' V'+(y+sz*0.18)+' Z" fill="#161a20" stroke="'+color+'" stroke-width="2.5"/>',cls||'c-pop',d);
}
function cCheck(x,y,color,cls,d){
  return cGrp('<path d="M'+x+' '+y+' l9 10 l17 -20" fill="none" stroke="'+color+'" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>',cls||'c-check',d);
}
function cCross(x,y,color,cls,d){
  return cGrp('<path d="M'+x+' '+y+' l18 18 M'+(x+18)+' '+y+' l-18 18" fill="none" stroke="'+color+'" stroke-width="5" stroke-linecap="round"/>',cls||'c-check',d);
}
function cTerminal(x,y,w,h,cls,d){
  return cGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6" fill="#0f1115" stroke="#2a303a" stroke-width="1.5"/>'
  +'<rect x="'+x+'" y="'+y+'" width="'+w+'" height="30" rx="6" fill="#161a20"/>'
  +'<rect x="'+(x+12)+'" y="'+(y+11)+'" width="18" height="9" rx="4" fill="#e5736b"/>'
  +'<rect x="'+(x+38)+'" y="'+(y+11)+'" width="18" height="9" rx="4" fill="#d9a441"/>'
  +'<rect x="'+(x+64)+'" y="'+(y+11)+'" width="18" height="9" rx="4" fill="#6fbf73"/>',cls||'c-rise',d);
}

function sGrp(inner,cls,d,extra){return '<g class="s-anim '+(cls||'s-rise')+'" style="--d:'+(d||0)+'s;'+(extra||'')+'">'+inner+'</g>';}
function sTx(x,y,str,cls,anchor,fill,extra){return '<text x="'+x+'" y="'+y+'" class="'+(cls||'txt-s')+'" text-anchor="'+(anchor||'middle')+'"'+(fill?' fill="'+fill+'"':'')+(extra?' '+extra:'')+'>'+esc(str)+'</text>';}
function sChip(x,y,w,label,color,cls,d,extra){return sGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="37" rx="6" fill="#161a20" stroke="'+(color||'#2a303a')+'" stroke-width="1.5"/>'+sTx(x+w/2,y+25,label,'chip-t','middle',color||null),cls||'s-pop',d,extra);}
function sLaptop(x,y,w,label,cls,d){var h=w*0.62;return sGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/><rect x="'+(x+8)+'" y="'+(y+8)+'" width="'+(w-16)+'" height="'+(h-16)+'" rx="3" fill="#10141a" stroke="#2a303a" stroke-width="1.5"/><rect x="'+(x-8)+'" y="'+(y+h)+'" width="'+(w+16)+'" height="9" rx="4" fill="#2a303a"/>'+(label?sTx(x+w/2,y+h+32,label,'sub'):''),cls||'s-slideR',d);}
function sServer(x,y,w,label,cls,d){var u='';for(var i=0;i<3;i++){var uy=y+i*46;u+='<rect x="'+x+'" y="'+uy+'" width="'+w+'" height="38" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/><rect class="s-anim s-led" style="--d:'+(i*0.35)+'s" x="'+(x+12)+'" y="'+(uy+14)+'" width="18" height="9" rx="4" fill="#6fbf73"/><rect x="'+(x+40)+'" y="'+(uy+14)+'" width="'+(w-58)+'" height="9" rx="4" fill="#2a303a"/>';}return sGrp(u+(label?sTx(x+w/2,y+164,label,'sub'):''),cls||'s-slideL',d);}
function sMonitor(x,y,w,h,label,cls,d){return sGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/><rect x="'+(x+10)+'" y="'+(y+10)+'" width="'+(w-20)+'" height="'+(h-20)+'" rx="3" fill="#10141a" stroke="#2a303a" stroke-width="1.5"/>'+(label?sTx(x+26,y+40,label,'txt-s','start','#8b93a1'):''),cls||'s-rise',d);}
function sTerminal(x,y,w,h,cls,d){return sGrp('<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" rx="6" fill="#0f1115" stroke="#2a303a" stroke-width="1.5"/><rect x="'+x+'" y="'+y+'" width="'+w+'" height="30" rx="6" fill="#161a20"/><rect x="'+(x+12)+'" y="'+(y+11)+'" width="18" height="9" rx="4" fill="#e5736b"/><rect x="'+(x+38)+'" y="'+(y+11)+'" width="18" height="9" rx="4" fill="#d9a441"/><rect x="'+(x+64)+'" y="'+(y+11)+'" width="18" height="9" rx="4" fill="#6fbf73"/>',cls||'s-rise',d);}
function sGate(x,y,h,color,cls,d,len){len=len||86;return sGrp('<rect x="'+(x-5)+'" y="'+(y-8)+'" width="10" height="'+(h+16)+'" rx="4" fill="#2a303a"/><rect x="'+x+'" y="'+(y+h/2-5)+'" width="'+len+'" height="10" rx="5" fill="'+color+'"/><rect x="'+(x+len-8)+'" y="'+(y+h/2-13)+'" width="9" height="26" rx="4" fill="'+color+'"/>',cls,d);}
function sShield(x,y,sz,color,cls,d){return sGrp('<path d="M'+(x+sz/2)+' '+y+' L'+(x+sz)+' '+(y+sz*0.18)+' V'+(y+sz*0.55)+' Q'+(x+sz)+' '+(y+sz*0.88)+' '+(x+sz/2)+' '+(y+sz)+' Q'+x+' '+(y+sz*0.88)+' '+x+' '+(y+sz*0.55)+' V'+(y+sz*0.18)+' Z" fill="#161a20" stroke="'+color+'" stroke-width="2.5"/>',cls||'s-pop',d);}
function sBell(cx,cy,r,cls,d){return sGrp('<path d="M'+(cx-r*0.62)+' '+(cy+r*0.55)+' q0 '+(-r*1.25)+' '+(r*0.62)+' '+(-r*1.25)+' q'+(r*0.62)+' 0 '+(r*0.62)+' '+(r*1.25)+' l'+(r*0.22)+' '+(r*0.42)+' h'+(-r*1.68)+' z" fill="rgba(217,164,65,.14)" stroke="#d9a441" stroke-width="3"/><rect x="'+(cx-r*0.2)+'" y="'+(cy+r*1.05)+'" width="'+(r*0.4)+'" height="'+(r*0.4)+'" rx="3" fill="#d9a441"/>',cls||'s-bell',d);}
function sCheck(x,y,color,cls,d){return sGrp('<path d="M'+x+' '+y+' l9 10 l17 -20" fill="none" stroke="'+color+'" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>',cls||'s-check',d);}
function sCross(x,y,color,cls,d){return sGrp('<path d="M'+x+' '+y+' l18 18 M'+(x+18)+' '+y+' l-18 18" fill="none" stroke="'+color+'" stroke-width="5" stroke-linecap="round"/>',cls||'s-check',d);}
function sLine(x1,x2,y,cls,d,extra){return '<path class="s-anim '+(cls||'s-draw')+'" style="--d:'+(d||0)+'s;'+(extra||'')+'" d="M'+x1+' '+y+' H'+x2+'" fill="none" stroke="#6ea8fe" stroke-width="3" stroke-linecap="round"/>';}
function hRc(x, y, w, h, cls, rx){
  return '<rect x="' + x + '" y="' + y + '" width="' + w + '" height="' + h + '" rx="' + (rx == null ? 6 : rx) + '" class="' + cls + '"/>';
}
function hTx(x, y, s, cls, anchor){
  return '<text x="' + x + '" y="' + y + '" class="' + (cls || 'h-txt') + '" text-anchor="' + (anchor || 'middle') + '">' + esc(s) + '</text>';
}
function hGrp(cls, d, inner, extra){
  return '<g class="anim ' + cls + '" style="--d:' + d + 's' + (extra ? ';' + extra : '') + '">' + inner + '</g>';
}
function hChip(x, y, w, s, cls, tcls){
  return hRc(x, y, w, 37, 'h-chip-r ' + (cls || '')) + hTx(x + w / 2, y + 25, s, tcls || 'h-chip-t');
}
function hLaptop(x, y, label, sub, tcls){
  return hRc(x, y, 150, 94, 'h-dev-body') + hRc(x + 8, y + 8, 134, 78, 'h-dev-face', 3) +
    hTx(x + 75, y + (sub ? 42 : 54), label, 'h-txt ' + (tcls || '')) +
    (sub ? hTx(x + 75, y + 68, sub, 'h-sub') : '') +
    '<polygon points="' + (x - 9) + ',' + (y + 102) + ' ' + (x + 159) + ',' + (y + 102) + ' ' +
      (x + 146) + ',' + (y + 115) + ' ' + (x + 4) + ',' + (y + 115) + '" class="dev-body"/>';
}
function hServerDev(x, y, w, h, label){
  var rows = '', unitH = (h - 58) / 3, i, uy;
  for (i = 0; i < 3; i++) {
    uy = y + 44 + i * unitH;
    rows += hRc(x + 12, uy, w - 24, unitH - 8, 'h-dev-face', 3) +
      '<line x1="' + (x + 22) + '" y1="' + (uy + (unitH - 8) / 2) + '" x2="' + (x + w - 52) + '" y2="' + (uy + (unitH - 8) / 2) + '" class="dev-line"/>' +
      hRc(x + w - 40, uy + (unitH - 8) / 2 - 4, 16, 8, 'h-led ' + (i === 0 ? 'h-led-on' : i === 1 ? 'h-led-blue' : ''), 3);
  }
  return hRc(x, y, w, h, 'h-dev-body') + hTx(x + w / 2, y + 30, label, 'h-txt') + rows;
}
function hMonitorDev(x, y, w, h, label){
  return hRc(x, y, w, h, 'h-dev-body') + hRc(x + 10, y + 10, w - 20, h - 20, 'h-dev-face', 3) +
    hTx(x + 26, y + 40, label, 'h-txt-s h-dim-t', 'start') +
    '<polygon points="' + (x + w / 2 - 34) + ',' + (y + h + 22) + ' ' + (x + w / 2 + 34) + ',' + (y + h + 22) + ' ' +
      (x + w / 2 + 12) + ',' + (y + h) + ' ' + (x + w / 2 - 12) + ',' + (y + h) + '" class="dev-body"/>';
}
function hTerminalDev(x, y, w, h, title, lines){
  var body = lines.map(function(ln, i){
    var ly = y + 78 + i * 38;
    var inner = '';
    if (ln.gap) inner += hGrp('h-a-pop', ln.d + 0.4, hRc(x + 14, ly - 24, w - 28, 34, 'h-gap-row', 4));
    inner += hTx(x + 22, ly, ln.t, 'h-mono ' + (ln.cls || ''), 'start');
    if (ln.hot) inner += '<rect x="' + (x + 20) + '" y="' + (ly + 9) + '" width="' + (w - 40) + '" height="3" rx="2" class="underline h-anim a-sweep" style="--d:' + (ln.d + 0.55) + 's"/>';
    var g = hGrp('h-a-rise', ln.d, inner);
    if (ln.dim) g = hGrp('h-a-dim', ln.d + 2.3, g);
    return g;
  }).join('');
  return hRc(x, y, w, h, 'h-dev-body') +
    '<line x1="' + x + '" y1="' + (y + 40) + '" x2="' + (x + w) + '" y2="' + (y + 40) + '" class="dev-line"/>' +
    hRc(x + 16, y + 15, 22, 9, 'h-led h-led-red', 3) + hRc(x + 46, y + 15, 22, 9, 'h-led h-led-amber', 3) +
    hRc(x + 76, y + 15, 22, 9, 'h-led h-led-on', 3) +
    hTx(x + w - 18, y + 27, title, 'h-sub', 'end') + body;
}
function hBellAt(cx, cy, s){
  return '<path d="M' + cx + ' ' + (cy - s) + ' C' + (cx + s * 0.62) + ' ' + (cy - s) + ' ' + (cx + s * 0.72) + ' ' + (cy - s * 0.3) +
    ' ' + (cx + s * 0.72) + ' ' + (cy + s * 0.35) + ' L' + (cx + s * 0.95) + ' ' + (cy + s * 0.78) +
    ' H' + (cx - s * 0.95) + ' L' + (cx - s * 0.72) + ' ' + (cy + s * 0.35) +
    ' C' + (cx - s * 0.72) + ' ' + (cy - s * 0.3) + ' ' + (cx - s * 0.62) + ' ' + (cy - s) + ' ' + cx + ' ' + (cy - s) + ' Z" class="bell"/>' +
    hRc(cx - 9, cy + s * 0.86, 18, 9, 'h-led h-led-amber', 4);
}
function hScene(t,sent){var trackId=t.id,idx=sent.index,v=sent.visual,s='';
  if (trackId === 'slow-hidden-erased') {
    if (idx === 0) {
      var cards0 = [
        { x: 24, t: '느린 요청', sub: '슬로우로리스', cls: 'h-chip-amber', tcls: 'h-amber-t' },
        { x: 232, t: '가려진 숫자', sub: '헬스 체크 · p95', cls: 'h-chip-hot', tcls: 'h-hot-t' },
        { x: 440, t: '지워진 이름', sub: 'sudo 흔적', cls: 'h-chip-bad', tcls: 'h-bad-t' }
      ];
      cards0.forEach(function(c, i){
        s += hGrp('h-a-rise', 0.3 + i * 0.9, hRc(c.x, 28, 176, 128, 'h-panel', 6) +
          hTx(c.x + 88, 72, c.t, 'h-txt') + hTx(c.x + 88, 102, c.sub, 'h-sub') +
          hChip(c.x + 28, 114, 120, '안 보임', c.cls, 'h-chip-t ' + c.tcls));
      });
      s += hGrp('h-a-pop', 3.4, hChip(140, 186, 360, '눈에 잘 안 보여서 놓치기 쉬움', '', 'h-chip-t'));
      return svgS(252,s,v.title,'h-svg');
    }
    if (idx === 1) {
      s = hGrp('h-a-slide-l', 0.1, hLaptop(18, 96, '공격자', '연결만 열어 둠', 'h-bad-t')) +
        '<path d="M168 150 H196" class="link h-anim a-draw" style="--d:.6s"/>' +
        hGrp('h-a-packet-slow', 0.8, hChip(196, 36, 132, '헤더 한 줄', 'h-chip-amber', 'h-chip-t h-amber-t'), '--dx:-28px') +
        hGrp('h-a-packet-slow', 2.6, hChip(196, 84, 132, '또 한 줄…', 'h-chip-amber', 'h-chip-t h-amber-t'), '--dx:-28px') +
        hGrp('h-a-packet-slow', 4.4, hChip(196, 132, 132, '아직 안 끝남', 'h-chip-amber', 'h-chip-t h-amber-t'), '--dx:-28px') +
        '<path d="M328 150 H472" class="link h-anim a-draw" style="--d:1.2s"/>' +
        hGrp('h-a-slide-r', 0.4, hServerDev(472, 62, 150, 178, '웹 서버')) +
        hGrp('h-a-wait', 2.0, hChip(472, 252, 150, '기다리는 중…', 'h-chip-amber', 'h-chip-t h-amber-t')) +
        hGrp('h-a-pop', 5.6, hChip(182, 196, 180, '요청이 안 끝남', 'h-chip-bad', 'h-chip-t h-bad-t'));
      return svgS(308,s,v.title,'h-svg');
    }
    if (idx === 2) {
      s = hGrp('h-a-slide-l', 0.1, hLaptop(18, 36, '정상 사용자', '')) +
        hGrp('h-a-bounce', 3.6, hChip(18, 168, 150, '정상 사용자', '', 'h-chip-t'), '--dx:44px') +
        hGrp('h-a-pop', 4.6, hChip(18, 216, 150, '자리 없음', 'h-chip-bad', 'h-chip-t h-bad-t')) +
        hGrp('h-a-rise', 0.4, hRc(228, 28, 184, 220, 'h-panel', 6) + hTx(320, 62, '웹 서버', 'h-txt'));
      [0, 1, 2].forEach(function(i){
        s += hGrp('h-a-packet-y', 0.9 + i * 0.9, hChip(248, 80 + i * 46, 144, '느린 연결 ' + (i + 1), 'h-chip-amber', 'h-chip-t h-amber-t'), '--dy:-52px');
      });
      s += hGrp('h-a-rise', 0.7, hRc(440, 28, 176, 220, 'h-panel h-panel-hot', 6) + hTx(528, 62, '봐야 할 숫자', 'h-txt-s')) +
        hGrp('h-a-pop', 3.0, hChip(458, 92, 140, '오래 열린 연결', 'h-chip-hot', 'h-chip-t h-hot-t')) +
        hGrp('h-a-pop', 3.9, hChip(458, 142, 140, '안 끝난 요청', 'h-chip-hot', 'h-chip-t h-hot-t')) +
        hGrp('h-a-pop', 5.2, hChip(228, 262, 184, '자리가 찬 상태', 'h-chip-bad', 'h-chip-t h-bad-t'));
      return svgS(312,s,v.title,'h-svg');
    }
    if (idx === 3) {
      s = hGrp('h-a-rise', 0.2, hMonitorDev(70, 24, 500, 214, '응답 시간')) +
        hGrp('h-a-packet', 0.8, hChip(110, 74, 150, '헬스 체크 요청', 'h-chip-hot', 'h-chip-t h-hot-t'), '--dx:-60px') +
        hGrp('h-a-pop', 1.8, hChip(286, 74, 130, '빠르게 반복', '', 'h-chip-t')) +
        hGrp('h-a-pop', 2.8, hChip(442, 74, 110, 'p95', 'h-chip-hot', 'h-chip-t h-hot-t')) +
        '<line x1="110" y1="190" x2="530" y2="190" class="dev-line"/>';
      [130, 190, 250, 310, 370].forEach(function(x, i){
        s += hGrp('h-a-bar', 1.0 + i * 0.45, hRc(x, 156, 40, 34, 'h-chip-r h-chip-hot', 3));
      });
      s += hGrp('h-a-bar', 3.6, hRc(452, 112, 44, 78, 'h-chip-r h-chip-bad', 3)) +
        hGrp('h-a-rise', 2.2, hTx(270, 216, '헬스 체크', 'h-sub')) +
        hGrp('h-a-rise', 4.0, hTx(474, 216, '사용자', 'h-sub h-bad-t')) +
        hGrp('h-a-pop', 4.8, hChip(220, 252, 200, '숫자에 섞여 들어감', 'h-chip-amber', 'h-chip-t h-amber-t'));
      return svgS(304,s,v.title,'h-svg');
    }
    if (idx === 4) {
      s = hGrp('h-a-packet', 0.6, hChip(250, 8, 140, '사용자 요청', 'h-chip-bad', 'h-chip-t h-bad-t'), '--dx:-180px') +
        hGrp('h-a-slide-l', 0.3, hRc(28, 56, 262, 196, 'h-panel', 6) + hTx(159, 96, '헬스 체크 포함', 'h-txt-s') +
          hTx(159, 152, 'p95', 'h-big-t h-ok-t') + hChip(81, 176, 156, '괜찮아 보임', 'h-chip-ok', 'h-chip-t h-ok-t')) +
        hGrp('h-a-slide-r', 1.6, hRc(350, 56, 262, 196, 'h-panel', 6) + hTx(481, 96, '실제 사용자', 'h-txt-s') +
          hTx(481, 152, '느림', 'h-big-t h-bad-t') + hChip(403, 176, 156, '가려져 있음', 'h-chip-amber', 'h-chip-t h-amber-t')) +
        hGrp('h-a-pop', 3.4, hChip(190, 266, 260, '헬스 체크 빼고 따로 재기', 'h-chip-hot', 'h-chip-t h-hot-t'));
      return svgS(318,s,v.title,'h-svg');
    }
    if (idx === 5) {
      s = hGrp('h-a-packet', 0.6, hChip(260, 8, 120, '원래 이름', '', 'h-chip-t'), '--dx:-160px') +
        hGrp('h-a-slide-l', 0.3, hRc(24, 56, 284, 200, 'h-panel', 6) + hTx(166, 98, 'sudo su -', 'h-txt h-mono') +
          hGrp('h-a-dim', 2.6, hChip(64, 118, 204, 'SUDO_USER', '', 'h-mono')) +
          hChip(64, 172, 204, '이름 지워짐', 'h-chip-bad', 'h-chip-t h-bad-t')) +
        hGrp('h-a-slide-r', 1.5, hRc(332, 56, 284, 200, 'h-panel h-panel-hot', 6) + hTx(474, 98, 'sudo -i', 'h-txt h-mono') +
          hChip(372, 118, 204, 'SUDO_USER', 'h-chip-hot', 'h-mono h-hot-t') +
          hChip(372, 172, 204, '이름 남음', 'h-chip-ok', 'h-chip-t h-ok-t')) +
        hGrp('h-a-pop', 3.6, hChip(170, 270, 300, '누가 열었는지 따라갈 수 있는가', '', 'h-chip-t'));
      return svgS(322,s,v.title,'h-svg');
    }
    if (idx === 6) {
      s = hGrp('h-a-rise', 0.3, hTerminalDev(70, 24, 500, 228, 'sudo 로그', [
          { t: 'sudo -i  ← 셸 열림', d: 0.8, cls: 'h-hot-t', hot: true },
          { t: 'root 셸 안에서 명령 실행', d: 1.9 },
          { t: '(명령 기록 없음)', d: 3.0, cls: 'h-amber-t', gap: true },
          { t: '셸 종료', d: 4.1, dim: true }
        ])) +
        hGrp('h-a-pop', 4.9, hChip(205, 266, 230, '안에서 한 일은 안 보임', 'h-chip-amber', 'h-chip-t h-amber-t'));
      return svgS(318,s,v.title,'h-svg');
    }
    if (idx === 7) {
      s = hGrp('h-a-packet', 0.6, hChip(240, 8, 160, 'sudo + 명령', 'h-chip-hot', 'h-chip-t h-hot-t'), '--dx:-140px') +
        hGrp('h-a-slide-l', 0.3, hTerminalDev(24, 56, 340, 188, '터미널', [
          { t: 'sudo 명령 1', d: 1.0 }, { t: 'sudo 명령 2', d: 2.0 },
          { t: 'sudo -i (필요할 때)', d: 3.0, cls: 'h-hot-t' }
        ])) +
        hGrp('h-a-rise', 0.6, hRc(388, 56, 228, 188, 'h-panel h-panel-hot', 6) + hTx(502, 90, '로그에 남음', 'h-txt-s')) +
        hGrp('h-a-pop', 1.5, hChip(418, 104, 168, '명령 1 ✓', 'h-chip-ok', 'h-chip-t h-ok-t')) +
        hGrp('h-a-pop', 2.5, hChip(418, 148, 168, '명령 2 ✓', 'h-chip-ok', 'h-chip-t h-ok-t')) +
        hGrp('h-a-pop', 3.5, hChip(418, 192, 168, '이름 ✓', 'h-chip-ok', 'h-chip-t h-ok-t')) +
        hGrp('h-a-pop', 4.4, hChip(190, 258, 260, '명령마다 기록이 남음', '', 'h-chip-t'));
      return svgS(310,s,v.title,'h-svg');
    }
    if (idx === 8) {
      var cards8 = [
        { x: 24, t: '느려서', sub: '슬로우로리스', cls: 'h-chip-amber', tcls: 'h-amber-t' },
        { x: 232, t: '숫자에 가려서', sub: '헬스 체크 · p95', cls: 'h-chip-hot', tcls: 'h-hot-t' },
        { x: 440, t: '이름이 지워져서', sub: 'sudo 흔적', cls: 'h-chip-bad', tcls: 'h-bad-t' }
      ];
      cards8.forEach(function(c, i){
        s += hGrp('h-a-rise', 0.3 + i * 0.9, hRc(c.x, 28, 176, 140, 'h-panel', 6) +
          hTx(c.x + 88, 76, c.t, 'h-txt-s') + hTx(c.x + 88, 106, c.sub, 'h-sub') +
          hChip(c.x + 28, 120, 120, '안 보임', c.cls, 'h-chip-t ' + c.tcls));
      });
      s += '<path d="M112 182 H528" class="link h-anim a-draw" style="--d:3.2s"/>' +
        hGrp('h-a-pop', 3.8, hChip(180, 196, 280, '안 보이는 구간부터 찾기', 'h-chip-hot', 'h-chip-t h-hot-t'));
      return svgS(248,s,v.title,'h-svg');
    }
    if (idx === 9) {
      s = hGrp('h-a-rise', 0.2, hMonitorDev(120, 20, 400, 180, '관제 화면') + hTx(320, 66, '같이 확인하기', 'h-txt')) +
        hGrp('h-a-pop', 0.9, hChip(146, 92, 104, '느린 연결', 'h-chip-amber', 'h-chip-t h-amber-t')) +
        hGrp('h-a-pop', 1.8, hChip(268, 92, 104, 'p95 숫자', 'h-chip-hot', 'h-chip-t h-hot-t')) +
        hGrp('h-a-pop', 2.7, hChip(390, 92, 104, 'sudo 이름', 'h-chip-bad', 'h-chip-t h-bad-t')) +
        hGrp('h-a-rise', 3.6, hTx(320, 168, '경보가 조용해도 확인', 'h-sub')) +
        hGrp('h-a-bell', 4.2, hBellAt(562, 62, 26)) +
        hGrp('h-a-pop', 4.8, hChip(190, 216, 260, '조용하다고 안전하지 않음', '', 'h-chip-t'));
      return svgS(268,s,v.title,'h-svg');
    }
  }

  return '';
}
function scTx(x, y, s, cls, anchor){
  return '<text x="' + x + '" y="' + y + '" class="' + (cls || 'sc-txt') + '" text-anchor="' + (anchor || 'middle') + '">' + esc(s) + '</text>';
}
function scRc(x, y, w, h, cls, rx){
  return '<rect x="' + x + '" y="' + y + '" width="' + w + '" height="' + h + '" rx="' + (rx == null ? 6 : rx) + '" class="' + cls + '"/>';
}
function scGrp(cls, d, inner, extra){
  return '<g class="anim ' + cls + '" style="--d:' + d + 's' + (extra ? ';' + extra : '') + '">' + inner + '</g>';
}
function scChip(x, y, w, s, cls, tcls){
  return scRc(x, y, w, 37, 'scChip-r ' + (cls || '')) + scTx(x + w / 2, y + 25, s, tcls || 'scChip-t');
}
function scArrowH(x1, x2, y, d){
  return scGrp('a-rise', d == null ? 0.5 : d,
    '<line x1="' + x1 + '" y1="' + y + '" x2="' + (x2 - 9) + '" y2="' + y + '" class="sc-link"/>' +
    '<polygon points="' + x2 + ',' + y + ' ' + (x2 - 11) + ',' + (y - 6) + ' ' + (x2 - 11) + ',' + (y + 6) + '" fill="#4c5768"/>');
}
function scLaptop(x, y, label, sub, tcls){
  return scRc(x, y, 150, 94, 'sc-dev-body') + scRc(x + 8, y + 8, 134, 78, 'sc-dev-face', 3) +
    scTx(x + 75, y + (sub ? 42 : 54), label, 'sc-txt ' + (tcls || '')) +
    (sub ? scTx(x + 75, y + 68, sub, 'sc-sub') : '') +
    '<polygon points="' + (x - 9) + ',' + (y + 102) + ' ' + (x + 159) + ',' + (y + 102) + ' ' +
      (x + 146) + ',' + (y + 115) + ' ' + (x + 4) + ',' + (y + 115) + '" class="sc-dev-body"/>';
}
function scServerDev(x, y, w, h, label){
  var rows = '', unitH = (h - 58) / 3, i, uy;
  for (i = 0; i < 3; i++) {
    uy = y + 44 + i * unitH;
    rows += scRc(x + 12, uy, w - 24, unitH - 8, 'sc-dev-face', 3) +
      '<line x1="' + (x + 22) + '" y1="' + (uy + (unitH - 8) / 2) + '" x2="' + (x + w - 52) + '" y2="' + (uy + (unitH - 8) / 2) + '" class="sc-dev-line"/>' +
      scRc(x + w - 40, uy + (unitH - 8) / 2 - 4, 16, 8, 'sc-led ' + (i === 0 ? 'sc-led-on' : i === 1 ? 'sc-led-blue' : ''), 3);
  }
  return scRc(x, y, w, h, 'sc-dev-body') + scTx(x + w / 2, y + 30, label, 'sc-txt') + rows;
}
function scSwitchDev(x, y, w, h, label, hotPort, ledDelay){
  var ports = '', pw = (w - 44 - 50) / 6, i, px;
  for (i = 0; i < 6; i++) {
    px = x + 22 + i * (pw + 10);
    var led = (i === hotPort)
      ? '<rect x="' + (px + pw / 2 - 8) + '" y="' + (y + 58) + '" width="16" height="8" rx="3" class="sc-led sc-led-on anim a-led" style="--d:' + ledDelay + 's"/>'
      : scRc(px + pw / 2 - 8, y + 58, 16, 8, 'sc-led' + (i < 2 ? ' sc-led-on' : ''), 3);
    ports += sc-led + scRc(px, y + 74, pw, 34, 'sc-port', 3) +
      '<line x1="' + (px + 5) + '" y1="' + (y + 82) + '" x2="' + (px + pw - 5) + '" y2="' + (y + 82) + '" class="sc-dev-line"/>';
    if (i === hotPort) ports += scGrp('a-pop', ledDelay, scRc(px - 4, y + 70, pw + 8, 42, 'sc-port-hot', 5));
  }
  var nums = '';
  if (h >= 140) for (i = 0; i < 6; i++) nums += scTx(x + 22 + i * (pw + 10) + pw / 2, y + 128, String(i + 1), 'sc-sub');
  return scRc(x, y, w, h, 'sc-dev-body') + scTx(x + 22, y + 34, label, 'sc-txt', 'start') +
    scTx(x + w - 22, y + 34, 'LAN', 'sc-sub', 'end') + ports + nums;
}
function scMonitorDev(x, y, w, h, label){
  return scRc(x, y, w, h, 'sc-dev-body') + scRc(x + 10, y + 10, w - 20, h - 20, 'sc-dev-face', 3) +
    scTx(x + 26, y + 40, label, 'sc-txt-s sc-dim-t', 'start') +
    '<polygon points="' + (x + w / 2 - 34) + ',' + (y + h + 22) + ' ' + (x + w / 2 + 34) + ',' + (y + h + 22) + ' ' +
      (x + w / 2 + 12) + ',' + (y + h) + ' ' + (x + w / 2 - 12) + ',' + (y + h) + '" class="sc-dev-body"/>';
}
function scTerminalDev(x, y, w, h, title, lines){
  var body = lines.map(function(ln, i){
    var ly = y + 78 + i * 38;
    var inner = '';
    if (ln.gap) inner += scGrp('a-pop', ln.d + 0.4, scRc(x + 14, ly - 24, w - 28, 34, 'sc-gap-row', 4));
    inner += scTx(x + 22, ly, ln.t, 'sc-mono ' + (ln.cls || ''), 'start');
    if (ln.hot) inner += '<rect x="' + (x + 20) + '" y="' + (ly + 9) + '" width="' + (w - 40) + '" height="3" rx="2" class="sc-underline anim a-sweep" style="--d:' + (ln.d + 0.55) + 's"/>';
    var g = scGrp('a-rise', ln.d, inner);
    if (ln.dim) g = scGrp('a-dim', ln.d + 2.3, g);
    return g;
  }).join('');
  return scRc(x, y, w, h, 'sc-dev-body') +
    '<line x1="' + x + '" y1="' + (y + 40) + '" x2="' + (x + w) + '" y2="' + (y + 40) + '" class="sc-dev-line"/>' +
    scRc(x + 16, y + 15, 22, 9, 'sc-led sc-led-red', 3) + scRc(x + 46, y + 15, 22, 9, 'sc-led sc-led-amber', 3) +
    scRc(x + 76, y + 15, 22, 9, 'sc-led sc-led-on', 3) +
    scTx(x + w - 18, y + 27, title, 'sc-sub', 'end') + body;
}
function scShieldAt(cx, cy, s){
  return '<path d="M' + cx + ' ' + (cy - s) + ' L' + (cx + s * 0.78) + ' ' + (cy - s * 0.62) +
    ' V' + (cy + s * 0.15) + ' C' + (cx + s * 0.78) + ' ' + (cy + s * 0.62) + ' ' + (cx + s * 0.4) + ' ' + (cy + s * 0.88) +
    ' ' + cx + ' ' + (cy + s) + ' C' + (cx - s * 0.4) + ' ' + (cy + s * 0.88) + ' ' + (cx - s * 0.78) + ' ' + (cy + s * 0.62) +
    ' ' + (cx - s * 0.78) + ' ' + (cy + s * 0.15) + ' V' + (cy - s * 0.62) + ' Z" class="sc-shield"/>' +
    '<path d="M' + (cx - s * 0.34) + ' ' + cy + ' L' + (cx - s * 0.08) + ' ' + (cy + s * 0.3) +
    ' L' + (cx + s * 0.38) + ' ' + (cy - s * 0.28) + '" fill="none" stroke="var(--accent)" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>';
}
function scBellAt(cx, cy, s){
  return '<path d="M' + cx + ' ' + (cy - s) + ' C' + (cx + s * 0.62) + ' ' + (cy - s) + ' ' + (cx + s * 0.72) + ' ' + (cy - s * 0.3) +
    ' ' + (cx + s * 0.72) + ' ' + (cy + s * 0.35) + ' L' + (cx + s * 0.95) + ' ' + (cy + s * 0.78) +
    ' H' + (cx - s * 0.95) + ' L' + (cx - s * 0.72) + ' ' + (cy + s * 0.35) +
    ' C' + (cx - s * 0.72) + ' ' + (cy - s * 0.3) + ' ' + (cx - s * 0.62) + ' ' + (cy - s) + ' ' + cx + ' ' + (cy - s) + ' Z" class="sc-bell"/>' +
    scRc(cx - 9, cy + s * 0.86, 18, 9, 'sc-led sc-led-amber', 4);
}
function scRuleBox(x, y, w, h, label, sub){
  return scRc(x, y, w, h, 'sc-dev-body') + scShieldAt(x + w / 2, y + 42, 26) +
    scTx(x + w / 2, y + h - (sub ? 34 : 18), label, 'sc-txt') +
    (sub ? scTx(x + w / 2, y + h - 12, sub, 'sc-sub') : '');
}
function scSceneSVG(inner, h, label){
  return '<svg class="sc-scene" viewBox="0 0 640 ' + (h || 300) + '" role="img" aria-label="' + esc(label || '') + '">' + inner + '</svg>';
}

/* ---- 새 편 장면: 문장마다 최대 2장면, 짧은 문장은 1장면. 장면 최소 유지 약 3초(1배속 기준) ---- */
function scBars(x, y, hs, cls){
  return hs.map(function(h, i){
    return scGrp('a-bar', 0.1 + i * 0.1, scRc(x + i * 44, y - h, 30, h, cls || 'scChip-r scChip-hot', 3));
  }).join('');
}
function scDocFile(x, y, w, h, name, hotLine){
  var lines = '';
  for (var i = 0; i < 4; i++) {
    var ly = y + 62 + i * 34;
    lines += scGrp('a-rise', 0.15 + i * 0.1,
      scRc(x + 22, ly, w - 44 - (i % 2) * 46, 12, i === hotLine ? 'sc-led sc-led-red' : 'sc-led', 3));
  }
  return '<polygon points="' + x + ',' + y + ' ' + (x + w - 34) + ',' + y + ' ' + (x + w) + ',' + (y + 34) +
    ' ' + (x + w) + ',' + (y + h) + ' ' + x + ',' + (y + h) + '" class="sc-dev-body"/>' +
    '<polygon points="' + (x + w - 34) + ',' + y + ' ' + (x + w - 34) + ',' + (y + 34) + ' ' +
    (x + w) + ',' + (y + 34) + '" class="sc-dev-face"/>' +
    scTx(x + 22, y + 38, name, 'sc-mono', 'start') + lines;
}
function scFolderBox(x, y, w, h, label){
  return '<path d="M' + x + ' ' + (y + 22) + ' H' + (x + w * 0.42) + ' L' + (x + w * 0.52) + ' ' + y +
    ' H' + (x + w) + ' V' + (y + h) + ' H' + x + ' Z" class="sc-dev-body"/>' +
    scRc(x + 18, y + 48, w - 36, h - 66, 'sc-dev-face', 4) + scTx(x + w / 2, y + h - 34, label, 'sc-txt-s');
}
function scToggleSwitch(x, y, on){
  return scRc(x, y, 150, 62, 'sc-dev-body', 31) +
    scGrp(on ? 'a-slide-r' : 'a-slide-l', 0.3,
      scRc(on ? x + 84 : x + 8, y + 8, 58, 46, on ? 'sc-led sc-led-red' : 'sc-led sc-led-on', 23)) +
    scTx(x + 75, y + 98, on ? 'ON · 켜짐' : 'OFF · 꺼짐', 'sc-txt-s ' + (on ? 'sc-bad-t' : 'sc-ok-t'));
}
function scScoreScene(idx, sc){
  var s = '', H = 280;
  if (idx === 0 && sc === 0) {
    s = scGrp('a-rise', 0.05, scTx(320, 100, '점수는 쌓고', 'sc-big-t')) +
      scGrp('a-rise', 0.2, scTx(320, 158, '증거는 남기고', 'sc-big-t sc-hot-t')) +
      scGrp('a-rise', 0.35, scTx(320, 216, '파일은 함부로 열지 않기', 'sc-txt')) +
      '<rect x="170" y="238" width="300" height="4" rx="2" class="sc-underline anim a-sweep" style="--d:.45s"/>';
  } else if (idx === 0 && sc === 1) {
    s = scGrp('a-slide-l', 0.05, scRc(28, 52, 180, 176, 'sc-panel sc-panel-hot') + scTx(118, 92, '점수', 'sc-txt')) + scBars(58, 196, [34, 62, 96]) +
      scGrp('a-drop', 0.2, scFolderBox(232, 72, 176, 140, '증거')) +
      scGrp('a-slide-r', 0.3, scDocFile(452, 52, 150, 176, 'README', -1)) +
      scGrp('a-pop', 0.45, scChip(452, 238, 150, '열기 전 확인', 'scChip-bad', 'scChip-t sc-bad-t'));
    H = 292;
  } else if (idx === 1 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scChip(40, 108, 190, '로그인 1회 실패', 'scChip-amber', 'scChip-t sc-amber-t')) +
      scArrowH(244, 330, 126, 0.25) +
      scGrp('a-pop', 0.35, scRc(344, 62, 230, 128, 'sc-panel') + scTx(459, 112, '바로 차단?', 'sc-txt') + scTx(459, 156, '아직 아니에요', 'sc-txt-s sc-ok-t'));
  } else if (idx === 1 && sc === 1) {
    ['낯선 기기', '새벽 접속', '실패 반복', '낯선 지역'].forEach(function(t, i){
      s += scGrp('a-drop', 0.05 + i * 0.1, scChip(36, 28 + i * 56, 196, '+ ' + t, 'scChip-amber', 'scChip-t sc-amber-t'));
    });
    s += scArrowH(248, 300, 140, 0.3) +
      scGrp('a-rise', 0.3, '<path d="M300 210 A130 130 0 0 1 560 210" fill="none" stroke="#39424f" stroke-width="24" stroke-linecap="round"/>' +
      '<path d="M300 210 A130 130 0 0 1 513 110" fill="none" stroke="var(--amber)" stroke-width="24" stroke-linecap="round" class="anim a-draw" style="--d:.35s"/>' +
      scTx(430, 196, '72', 'sc-big-t sc-amber-t') + scTx(430, 232, '리스크 스코어', 'sc-sub'));
  } else if (idx === 2 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scRc(36, 62, 264, 156, 'sc-panel') + scTx(168, 108, '낮은 점수', 'sc-txt-s sc-ok-t') +
      scTx(168, 168, '통과', 'sc-big-t sc-ok-t') + scTx(168, 200, '그대로 지나가기', 'sc-sub')) +
      scGrp('a-slide-r', 0.25, scRc(340, 62, 264, 156, 'sc-panel sc-panel-hot') + scTx(472, 108, '중간 점수', 'sc-txt-s sc-amber-t') +
      scTx(472, 168, '추가 확인', 'sc-big-t sc-hot-t') + scTx(472, 200, '본인인지 한 번 더', 'sc-sub'));
  } else if (idx === 2 && sc === 1) {
    s = scGrp('a-slide-l', 0.05, scRc(36, 52, 264, 176, 'sc-panel') + scTx(168, 100, '높은 점수', 'sc-txt-s sc-amber-t') +
      scTx(168, 158, '지연 · 제한', 'sc-txt sc-amber-t') + scTx(168, 196, '천천히, 좁게 허용', 'sc-sub')) +
      scGrp('a-slide-r', 0.25, scRc(340, 52, 264, 176, 'sc-panel') + scTx(472, 92, '아주 높으면', 'sc-txt-s sc-bad-t')) +
      scGrp('a-pop', 0.35, '<line x1="432" y1="112" x2="512" y2="178" class="sc-gate"/>' +
      '<line x1="512" y1="112" x2="432" y2="178" class="sc-gate"/>') +
      scGrp('a-rise', 0.45, scTx(472, 214, '차단', 'sc-txt sc-bad-t'));
  } else if (idx === 3 && sc === 0) {
    s = scGrp('a-pop', 0.05, '<circle cx="150" cy="140" r="84" class="sc-dev-body"/>' +
      '<line x1="150" y1="140" x2="150" y2="86" stroke="var(--red)" stroke-width="7" stroke-linecap="round"/>' +
      '<line x1="150" y1="140" x2="192" y2="162" stroke="#e6e8eb" stroke-width="7" stroke-linecap="round"/>') +
      scGrp('a-rise', 0.2, scTx(150, 256, '장애 발생', 'sc-txt sc-bad-t')) +
      scArrowH(246, 280, 140, 0.25) +
      scGrp('a-slide-r', 0.3, scRc(286, 56, 300, 168, 'sc-dev-body') + scTx(436, 116, '지금 상태 기록', 'sc-txt') +
      scTx(436, 156, '시간 · 증상 · 수치', 'sc-sub')) +
      scGrp('a-pop', 0.45, scChip(346, 176, 180, '기록 먼저', 'scChip-hot', 'scChip-t sc-hot-t'));
  } else if (idx === 3 && sc === 1) {
    s = scGrp('a-pop', 0.05, '<circle cx="250" cy="142" r="104" fill="none" stroke="#39424f" stroke-width="2" stroke-dasharray="7 6"/>' +
      '<circle cx="250" cy="142" r="68" fill="rgba(217,164,65,.08)" stroke="var(--amber)" stroke-width="2"/>' +
      '<circle cx="250" cy="142" r="32" fill="rgba(229,115,107,.14)" stroke="var(--red)" stroke-width="2"/>' +
      scTx(250, 150, '장애', 'sc-txt-s sc-bad-t')) +
      scGrp('a-slide-r', 0.3, scChip(430, 84, 170, '영향 범위', 'scChip-amber', 'scChip-t sc-amber-t')) +
      scGrp('a-rise', 0.45, scTx(515, 172, '어디까지 번졌나', 'sc-sub'));
  } else if (idx === 4 && sc === 0) {
    s = '<line x1="70" y1="150" x2="570" y2="150" class="sc-link anim a-draw" style="--d:.1s"/>';
    [['14:02', '증상 확인', 120], ['14:10', '설정 변경', 320], ['14:18', '복구 확인', 500]].forEach(function(it, i){
      s += scGrp('a-drop', 0.15 + i * 0.12, scRc(it[2] - 11, 139, 22, 22, 'sc-led sc-led-blue', 5) +
        scTx(it[2], 104, it[0], 'sc-mono sc-hot-t') + scTx(it[2], 202, it[1], 'sc-txt-s'));
    });
  } else if (idx === 4 && sc === 1) {
    s = scGrp('a-slide-l', 0.05, scFolderBox(56, 62, 240, 168, '증거 보관')) +
      scGrp('a-pop', 0.35, scChip(56, 244, 240, '로그 · 변경 기록', 'scChip-hot', 'scChip-t sc-hot-t')) +
      scGrp('a-rise', 0.25, '<path d="M510 92 A62 62 0 1 1 398 172" fill="none" stroke="var(--amber)" stroke-width="6" stroke-linecap="round" class="anim a-draw" style="--d:.3s"/>' +
      '<polygon points="386,154 422,166 394,192" fill="var(--amber)"/>') +
      scGrp('a-pop', 0.4, '<line x1="420" y1="96" x2="484" y2="160" class="sc-gate"/>' +
      '<line x1="484" y1="96" x2="420" y2="160" class="sc-gate"/>') +
      scGrp('a-rise', 0.45, scTx(452, 232, '같은 장애 반복 막기', 'sc-txt sc-ok-t'));
    H = 296;
  } else if (idx === 5 && sc === 0) {
    s = scGrp('a-rise', 0.05, scRc(190, 30, 260, 224, 'sc-dev-body') + scRc(286, 16, 68, 30, 'scChip-r scChip-hot', 6));
    ['상태 기록', '영향 확인', '조치 실행', '복구 확인'].forEach(function(t, i){
      s += scGrp('a-slide-l', 0.15 + i * 0.1, scRc(224, 74 + i * 44, 22, 22, 'sc-led sc-led-on', 4) +
        scTx(262, 92 + i * 44, t, 'sc-txt-s', 'start'));
    });
    H = 272;
  } else if (idx === 5 && sc === 1) {
    [['1', '기록', 60, 176], ['2', '확인', 205, 128], ['3', '조치', 350, 80], ['4', '검증', 495, 36]].forEach(function(it, i){
      s += scGrp('a-pop', 0.05 + i * 0.1, scRc(it[2], it[3], 118, 72, 'sc-panel' + (i === 3 ? ' sc-panel-hot' : '')) +
        scTx(it[2] + 59, it[3] + 32, it[0], 'sc-txt sc-hot-t') + scTx(it[2] + 59, it[3] + 60, it[1], 'sc-txt-s'));
    });
    s += scGrp('a-pop', 0.45, scChip(60, 36, 190, '빠뜨리지 않기', 'scChip-ok', 'scChip-t sc-ok-t'));
    H = 272;
  } else if (idx === 6 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scDocFile(48, 52, 160, 176, 'README.md', 2)) +
      scGrp('a-pop', 0.4, scChip(48, 240, 160, '모르는 파일', 'scChip-amber', 'scChip-t sc-amber-t')) +
      scArrowH(224, 282, 140, 0.25) +
      scGrp('a-slide-r', 0.3, scRc(298, 52, 294, 176, 'sc-dev-body') +
      '<line x1="298" y1="108" x2="592" y2="108" class="sc-dev-line"/>' +
      scTx(326, 88, '터미널 Vim', 'sc-mono', 'start') +
      scTx(326, 144, 'vim: set ...', 'sc-mono sc-bad-t', 'start') +
      scTx(445, 196, '명령 실행 가능', 'sc-txt sc-bad-t')) +
      scGrp('a-rise', 0.45, scTx(445, 256, '연 사용자 권한으로', 'sc-sub'));
    H = 292;
  } else if (idx === 7 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scDocFile(64, 44, 280, 192, 'README.md', 1)) +
      scGrp('a-pop', 0.4, scChip(64, 248, 280, '이름만으로 안심 금지', 'scChip-bad', 'scChip-t sc-bad-t')) +
      scGrp('a-rise', 0.2, scTx(470, 84, 'modeline', 'sc-txt')) +
      scGrp('a-pop', 0.3, scToggleSwitch(395, 108, true)) +
      scGrp('a-rise', 0.45, scTx(470, 256, '파일 설정을 따라가요', 'sc-sub'));
    H = 300;
  } else if (idx === 8 && sc === 0) {
    s = scGrp('a-rise', 0.05, scRc(70, 36, 500, 72, 'sc-dev-body', 36) +
      scTx(320, 82, ':set modeline?', 'sc-mono sc-hot-t')) +
      scGrp('a-rise', 0.25, '<line x1="320" y1="116" x2="320" y2="140" class="sc-link"/>' +
      '<polygon points="320,150 312,136 328,136" fill="#4c5768"/>') +
      scGrp('a-slide-l', 0.3, scRc(56, 164, 300, 84, 'sc-dev-body') +
      scTx(206, 214, 'set nomodeline', 'sc-mono sc-ok-t')) +
      scGrp('a-rise', 0.35, scTx(475, 150, 'modeline', 'sc-txt-s')) +
      scGrp('a-pop', 0.4, scToggleSwitch(400, 164, false)) +
      scGrp('a-rise', 0.45, scTx(206, 280, '설정으로 꺼 두기', 'sc-txt-s sc-ok-t'));
    H = 296;
  } else if (idx === 9 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scRc(28, 52, 180, 176, 'sc-panel sc-panel-hot') + scTx(118, 92, '점수는 쌓고', 'sc-txt-s sc-hot-t')) +
      scBars(58, 196, [34, 62, 96]) +
      scGrp('a-drop', 0.2, scFolderBox(232, 72, 176, 140, '증거는 남기고')) +
      scGrp('a-slide-r', 0.3, scDocFile(452, 52, 150, 176, '모르는 파일', -1)) +
      scGrp('a-pop', 0.45, scChip(432, 238, 180, '함부로 열지 않기', 'scChip-bad', 'scChip-t sc-bad-t'));
    H = 292;
  }
  return scSceneSVG(s, H, '');
}

/* 장면 최소 유지 시간: 약 3초(1배속 기준). 이보다 짧게 나눠야 하는 문장은 1장면만 쓴다.
   전환 지점(at)은 뜻이 바뀌는 곳에 두되, 양쪽 장면 모두 최소 유지 시간을 지키도록 맞춘다. */
var MIN_SCENE_HOLD = 2.9;
function sceneIndexFor(s, t){
  var scenes = s.visual.scenes;
  if (!scenes || scenes.length < 2) return 0;
  var dur = s.end - s.start;
  if (dur < MIN_SCENE_HOLD * 2) return 0;
  if (t < s.start) return 0;
  if (t >= s.end) return scenes.length - 1;
  var at = scenes[1].at;
  if (typeof at !== 'number') at = dur / 2;
  at = Math.max(MIN_SCENE_HOLD, Math.min(dur - MIN_SCENE_HOLD, at));
  return (t - s.start) >= at ? 1 : 0;
}

function deviceScene(t,s){
  if(t.id==='slow-hidden-erased')return hScene(t,s);
  var k=t.id+':'+s.index;
  var scenes={
  'open-door-is-quiet:0':function(){return svgS(245,
    laptop(25,70,'사용자 기기','a-slideL',0.2)
    +'<line class="link a-draw" style="--d:.7s" x1="184" y1="128" x2="248" y2="128"/>'
    +switchDev(248,72,165,118,'스위치',-1,0,'a-rise',0.5)
    +'<line class="link a-draw" style="--d:1.2s" x1="413" y1="128" x2="468" y2="128"/>'
    +serverDev(468,42,145,175,'웹 서버','a-slideR',0.9),s.visual.title);},
  'open-door-is-quiet:1':function(){return svgS(285,
    laptop(20,88,'공격자','a-slideL',0.1)
    +arrowH(178,306,140,0.6)
    +chip(196,78,96,'/admin','chip-red','a-packet',0.9,'--dx:-80px;')
    +terminalDev(310,32,308,228,'웹 서버 로그',[
      {t:'GET /admin/ 404',dim:1,d:1.1},{t:'GET /phpmyadmin/ 404',dim:1,d:1.9},
      {t:'GET /wp-admin/ 404',dim:1,d:2.7},{t:'GET /manager.html 404',dim:1,d:3.5}],'a-rise',0.4),s.visual.title);},
  'open-door-is-quiet:2':function(){return svgS(312,
    laptop(8,92,'공격자','a-slideL',0.1)
    +terminalDev(178,28,442,228,'웹 서버 로그',[
      {t:'GET /admin/ 404',dim:1,d:0.7},{t:'GET /setup.php 200',cls:'acc',hot:1,d:1.6},
      {t:'GET /wp-admin/ 404',dim:1,d:2.5},{t:'GET /setup.php 200',cls:'acc',hot:1,d:3.4}],'a-rise',0.3)
    +chip(408,262,150,'성공한 접근','chip-green','a-pop',4.2),s.visual.title);},
  'open-door-is-quiet:3':function(){return svgS(278,
    monitorDev(70,26,500,212,'관제 화면','a-rise',0.2)
    +panel(98,82,205,128,'404 반복만','✕ 성공 접근 놓침','panel-red','a-pop',0.8)
    +panel(337,82,205,128,'경로 + 상태 코드','✓ 200 발견','panel-acc','a-pop',2.1),s.visual.title);},
  'open-door-is-quiet:4':function(){return svgS(285,
    laptop(25,82,'새 기기','a-slideL',0.1)
    +switchDev(330,52,285,152,'네트워크 스위치',1,2.35,'a-slideR',0.2)
    +chip(196,182,104,'랜 케이블','chip','a-pop',0.6)
    +'<g class="a-plug" style="--d:1.15s"><path class="cable" d="M148 142 C225 158,300 150,367.8 143"/><rect class="dev" x="367.8" y="131" width="27" height="24" rx="3"/></g>'
    +grp('<rect class="port-hot" x="372" y="128" width="39" height="34" rx="3"/>','a-pop',2.35)
    +'<rect class="a-scan" style="--d:2.6s;--dy:66px" x="38" y="92" width="124" height="4" fill="#6ea8fe"/>'
    +chip(322,224,140,'기기 확인 중…','chip-amber','a-check',2.6)
    +arrowH(464,480,242,4.0)
    +chip(482,224,133,'✓ 직원 기기','chip-green','a-pop',4.25),s.visual.title);},
  'open-door-is-quiet:5':function(){
    var zones=[['업무','직원','zone'],['제한','협력사','zone'],['인터넷만','방문객','zone'],['격리','기준 미달','zone-red']];
    var out=grp('<rect class="dev" x="242" y="22" width="156" height="66" rx="6"/>'+tx(320,64,'NAC','txt'),'a-drop',0.2);
    zones.forEach(function(z,i){var x=18+i*155;
      out+='<line class="link a-draw" style="--d:'+(0.7+i*0.35)+'s" x1="320" y1="88" x2="'+(x+70)+'" y2="168"/>';
      out+=grp('<rect class="'+z[2]+'" x="'+x+'" y="168" width="140" height="104" rx="6"/>'+tx(x+70,258,z[0],'txt-s'),'a-rise',0.8+i*0.35);
      out+=chip(x+16,196,108,z[1],i===3?'chip-red':'chip','a-packetY',1.5+i*0.8,'--dy:-105px;');
    });
    return svgS(292,out,s.visual.title);},
  'open-door-is-quiet:6':function(){return svgS(298,
    laptop(18,84,'미인가 기기','a-slideL',0.1)
    +grp('<rect class="dev" x="255" y="74" width="132" height="116" rx="6"/>'+tx(321,140,'NAC','txt'),'a-rise',0.5)
    +chip(268,22,106,'⚠ 경보','chip-amber','a-alarm',1.5)
    +grp('<rect class="zone-red" x="445" y="58" width="178" height="176" rx="6"/>'+tx(534,92,'격리 구역','txt-s red'),'a-rise',1.0)
    +chip(478,128,112,'미인가 기기','chip-red','a-packet',2.7,'--dx:-185px;')
    +'<rect class="a-gate" style="--d:3.9s" x="466" y="104" width="4" height="118" fill="#e5736b"/>'
    +'<rect class="a-gate" style="--d:3.9s" x="532" y="104" width="4" height="118" fill="#e5736b"/>'
    +'<rect class="a-gate" style="--d:3.9s" x="598" y="104" width="4" height="118" fill="#e5736b"/>'
    +chip(476,244,116,'격리 완료','chip-green','a-pop',4.5),s.visual.title);},
  'open-door-is-quiet:7':function(){return svgS(304,
    serverDev(38,52,192,188,'Wazuh','a-slideL',0.2)
    +chip(84,150,100,'로그','chip','a-packetY',0.8,'--dy:-44px;')
    +chip(84,196,100,'로그','chip','a-packetY',1.5,'--dy:-44px;')
    +chip(38,252,192,'로그 수집 · 경보','chip-acc','a-pop',2.2)
    +grp('<rect class="panel" x="382" y="52" width="222" height="188" rx="6"/>'+tx(493,84,'CrowdSec','txt'),'a-slideR',0.5)
    +shieldAt(493,152,44,'a-pop',0.9)
    +chip(248,128,104,'침입 시도','chip-red','a-bounce',2.7,'--dx:52px;')
    +chip(438,252,110,'차단','chip-green','a-pop',3.9),s.visual.title);},
  'open-door-is-quiet:8':function(){return svgS(268,
    grp('<rect class="panel" x="28" y="34" width="262" height="212" rx="6"/>'
      +'<path d="M92 108 a30 24 0 0 1 52-18 a34 26 0 0 1 58 8 a26 20 0 0 1-8 36 h-92 a24 20 0 0 1-10-26z" fill="#161a20" stroke="#6ea8fe" stroke-width="2"/>'
      +tx(159,178,'빌리기','txt')+tx(159,212,'바로 시작 · 구독 비용','sub'),'a-slideL',0.3)
    +grp('<rect class="panel" x="350" y="34" width="262" height="212" rx="6"/>'
      +'<rect class="dev" x="421" y="66" width="120" height="76" rx="6"/>'
      +'<rect class="screen" x="435" y="80" width="92" height="20" rx="3"/><rect x="443" y="86" width="8" height="8" fill="#6fbf73"/>'
      +'<rect class="screen" x="435" y="108" width="92" height="20" rx="3"/><rect x="443" y="114" width="8" height="8" fill="#6ea8fe"/>'
      +tx(481,178,'소유하기','txt')+tx(481,212,'비용 절감 · 운영 책임','sub'),'a-slideR',1.7),s.visual.title);},
  'open-door-is-quiet:9':function(){return svgS(282,
    terminalDev(118,18,404,196,'웹 서버 로그',[
      {t:'GET /admin/ 404',dim:1,d:0.6},{t:'GET /setup.php 200',cls:'acc',hot:1,d:1.5},
      {t:'GET /wp-admin/ 404',dim:1,d:2.4}],'a-rise',0.2)
    +chip(238,228,164,'200 먼저 보기','chip-acc','a-pop',3.2),s.visual.title);},
  'detection-rule-prove-it-wrong:0':function(){return svgS(248,
    monitorDev(148,22,344,188,'관제 화면','a-rise',0.2)
    +grp('<rect class="screen" x="182" y="82" width="276" height="18" rx="3"/><rect class="screen" x="182" y="112" width="276" height="18" rx="3"/><rect class="screen" x="182" y="142" width="276" height="18" rx="3"/>','a-rise',0.8)
    +chip(182,172,118,'탐지 룰','chip-acc','a-pop',1.4)
    +bellAt(428,118,34,'a-bell',1.8),s.visual.title);},
  'detection-rule-prove-it-wrong:1':function(){return svgS(312,
    laptop(8,92,'로그인 시도','a-slideL',0.1)
    +terminalDev(178,28,442,228,'로그인 로그',[
      {t:'09:01:12 login failed admin',d:0.8},{t:'09:01:15 login failed admin',d:1.6},
      {t:'09:01:18 login failed admin',d:2.4},{t:'→ 경보: 로그인 실패 반복',cls:'amber',d:3.4}],'a-rise',0.3)
    +bellAt(592,268,24,'a-bell',3.7),s.visual.title);},
  'detection-rule-prove-it-wrong:2':function(){return svgS(228,
    laptop(18,86,'정상 사용자','a-slideL',0.1)
    +chip(188,14,118,'정상 로그인','chip-green','a-packet',1.0,'--dx:-95px;')
    +ruleBox(255,72,132,124,'탐지 룰','a-rise',0.5)
    +chip(452,84,152,'경보 울림','chip-amber','a-alarm',2.4)
    +chip(474,136,108,'오탐','chip-amber','a-pop',3.3),s.visual.title);},
  'detection-rule-prove-it-wrong:3':function(){return svgS(280,
    monitorDev(70,26,500,214,'관제 화면','a-rise',0.2)
    +grp(tx(196,112,'실패 3회 이상','sub'),'a-rise',0.8)
    +'<g class="a-dim" style="--d:2.7s">'+grp(tx(196,172,'120건','big-t red'),'a-pop',0.8)+'</g>'
    +grp('<path d="M286 84 h68 l-24 44 v40 h-20 v-40 z" fill="#161a20" stroke="#6ea8fe" stroke-width="2"/>'+tx(320,212,'조건 좁히기','sub'),'a-pop',2.0)
    +grp(tx(444,112,'실패 10회 + 외부 IP','sub'),'a-rise',3.0)
    +grp(tx(444,172,'4건','big-t green'),'a-pop',3.0),s.visual.title);},
  'detection-rule-prove-it-wrong:4':function(){return svgS(270,
    laptop(18,86,'공격자','a-slideL',0.1)
    +ruleBox(255,72,132,124,'조건 불일치','a-rise',0.5)
    +serverDev(476,52,140,178,'서버','a-slideR',0.8)
    +chip(398,8,104,'공격 시도','chip-red','a-packet',1.2,'--dx:-210px;')
    +chip(252,214,138,'경보 없음','chip-amber','a-pop',3.0)
    +chip(408,214,96,'미탐','chip-amber','a-pop',3.7),s.visual.title);},
  'detection-rule-prove-it-wrong:5':function(){return svgS(282,
    grp('<rect class="dev" x="22" y="104" width="92" height="76" rx="6"/>'+tx(68,148,'기기','txt-s'),'a-slideL',0.1)
    +grp('<path class="cable" d="M114 142 H196"/>'
      +'<line x1="140" y1="122" x2="172" y2="162" stroke="#e5736b" stroke-width="5" stroke-linecap="round"/>'
      +'<line x1="172" y1="122" x2="140" y2="162" stroke="#e5736b" stroke-width="5" stroke-linecap="round"/>','a-pop',0.7)
    +terminalDev(196,28,424,228,'수집 로그',[
      {t:'09:00 정상 로그',d:0.9},{t:'09:05 (기록 없음)',gap:1,d:1.8},
      {t:'09:10 (기록 없음)',gap:1,d:2.6},{t:'09:15 정상 로그',d:3.4}],'a-rise',0.4),s.visual.title);},
  'detection-rule-prove-it-wrong:6':function(){
    var rows=[['UNION SELECT','chip',0.6],['union select','chip-amber',1.6],['%55NION %53ELECT','chip-amber',2.6]];
    var out='';
    rows.forEach(function(r,i){out+=chip(52,44+i*56,232,r[0],r[1],'a-slideL',r[2]);});
    out+=arrowH(296,424,122,1.2);
    out+=ruleBox(428,52,176,150,'탐지 룰','a-slideR',0.4);
    out+=grp(tx(320,248,'같은 뜻인데 모양만 다르게','sub'),'a-rise',3.6);
    return svgS(270,out,s.visual.title);},
  'detection-rule-prove-it-wrong:7':function(){return svgS(298,
    laptop(18,86,'공격자','a-slideL',0.1)
    +ruleBox(255,72,132,124,'대문자만 찾음','a-rise',0.5)
    +serverDev(476,52,140,178,'웹 서버','a-slideR',0.8)
    +chip(392,8,150,'union select','chip-amber','a-packet',1.2,'--dx:-215px;')
    +chip(428,244,188,'200 · 경보 없음','chip-amber','a-pop',3.1),s.visual.title);},
  'detection-rule-prove-it-wrong:8':function(){
    var cards=[['1','정상 로그','오탐 확인',0.8],['2','공격 로그','미탐 확인',2.0],['3','변형 입력','우회 확인',3.2]];
    var out=monitorDev(45,24,550,228,'룰 검증','a-rise',0.2);
    cards.forEach(function(c,i){var x=72+i*172;
      out+=grp('<rect class="panel-acc" x="'+x+'" y="92" width="148" height="124" rx="6"/>'
      +tx(x+74,138,c[0],'big-t acc')+tx(x+74,176,c[1],'txt-s')+tx(x+74,204,c[2],'sub'),'a-pop',c[3]);
    });
    return svgS(288,out,s.visual.title);},
  'detection-rule-prove-it-wrong:9':function(){return svgS(288,
    serverDev(242,30,156,186,'탐지 룰','a-rise',0.2)
    +shieldAt(320,138,46,'a-pop',1.2)
    +chip(226,232,188,'깨보면서 고친 룰','chip-acc','a-pop',2.2),s.visual.title);},
  'christmas-share-link:0':function(){return svgS(312,
    cGrp(cTx(320,52,'사진 공유 링크를 보냈을 뿐인데,','big-t-c'),'c-rise',0.1)
    +cGrp(cTx(320,102,'왜 누구나 볼 수 있을까','big-t-c'),'c-rise',0.45)
    +'<rect class="c-anim c-sweep" style="--d:0.9s" x="150" y="120" width="340" height="4" rx="2" fill="#6ea8fe"/>'
    +cPhone(70,150,140,150,'c-rise',1.2)
    +cAlbum(88,178,104,82,'c-pop',1.55)
    +cGrp(cTx(140,288,'가족 사진 앨범','sub'),'c-rise',1.8)
    +cGrp('<rect x="330" y="158" width="230" height="52" rx="10" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'+cTx(350,191,'단톡방에 링크 보냈어!','txt-s','start'),'c-slideR',2.1)
    +cGrp('<rect x="380" y="224" width="180" height="46" rx="10" fill="#161a20" stroke="#6ea8fe" stroke-width="1.5"/>'+cTx(398,253,'앨범 링크 열기','txt-s','start'),'c-slideR',2.5)
    +cChip(212,196,112,'앨범 링크','#6ea8fe','c-packet',2.9,'--tx:0px;'),s.visual.title,'c-svg');},
  'christmas-share-link:1':function(){return svgS(280,
    cGrp('<rect x="40" y="24" width="560" height="212" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'
      +'<rect x="40" y="24" width="560" height="30" rx="6" fill="#1c2129"/>'
      +'<rect x="56" y="35" width="18" height="9" rx="4" fill="#6ea8fe"/>'
      +cTx(86,46,'공유 설정','sub','start')
      +'<rect x="292" y="236" width="56" height="10" rx="4" fill="#2a303a"/>'
      +'<rect x="252" y="246" width="136" height="9" rx="4" fill="#2a303a"/>','c-rise',0.1)
    +cGrp('<rect x="64" y="70" width="156" height="150" rx="6" fill="#0f1115" stroke="#6ea8fe" stroke-width="1.5"/>'+cTx(142,202,'나만 보기','txt-s'),'c-pop',0.5)
    +cGrp('<rect x="242" y="70" width="156" height="150" rx="6" fill="#0f1115" stroke="#6fbf73" stroke-width="1.5"/>'+cTx(320,202,'정한 사람만','txt-s'),'c-pop',1.05)
    +cGrp('<rect x="420" y="70" width="156" height="150" rx="6" fill="#0f1115" stroke="#d9a441" stroke-width="1.5"/>'+cTx(498,202,'링크가 있는 누구나','txt-s'),'c-pop',1.6)
    +cShield(107,92,70,'#6ea8fe','c-pop',0.9)
    +cGrp('<rect x="128" y="118" width="28" height="24" rx="5" fill="#6ea8fe"/><path d="M134 118 v-7 a8 8 0 0 1 16 0 v7" fill="none" stroke="#6ea8fe" stroke-width="4"/>','c-pop',1.15)
    +cChip(266,96,108,'초대 계정','#6fbf73','c-pop',1.5)
    +cChip(266,142,108,'초대 계정','#6fbf73','c-pop',1.8)
    +cChip(444,92,108,'링크','#d9a441','c-pop',2.1)
    +cGate(430,140,24,'#d9a441','c-gate-open',2.45,44),s.visual.title,'c-svg');},
  'christmas-share-link:2':function(){return svgS(268,
    cLaptop(48,84,170,'c-slideR',0.2)
    +cAlbum(78,102,110,74,'c-pop',0.55)
    +cGrp(cTx(133,222,'링크를 받은 사람','sub'),'c-rise',0.8)
    +cServer(452,66,140,'c-slideL',0.35)
    +cGrp(cTx(522,222,'앨범 서버','sub'),'c-rise',0.7)
    +cGate(300,84,110,'#e5736b','c-pop',1.0,86)
    +cChip(196,112,118,'앨범 링크','#6ea8fe','c-bounce',1.35,'--tx:96px;')
    +cCross(338,84,'#e5736b','c-check',2.5)
    +cChip(430,222,184,'내 계정만 허용','#6fbf73','c-pop',2.9),s.visual.title,'c-svg');},
  'christmas-share-link:3':function(){return svgS(280,
    cServer(470,58,132,'c-slideL',0.2)
    +cGrp(cTx(536,212,'앨범 서버','sub'),'c-rise',0.5)
    +cGate(356,64,140,'#6fbf73','c-pop',0.6,86)
    +cChip(40,52,128,'초대 계정','#6fbf73','c-packet',1.0,'--tx:318px;')
    +cCheck(496,60,'#6fbf73','c-check',2.35)
    +cChip(40,118,128,'초대 계정','#6fbf73','c-packet',1.9,'--tx:318px;')
    +cCheck(496,126,'#6fbf73','c-check',3.25)
    +cChip(40,184,196,'초대받지 않은 계정','#e5736b','c-stop',2.8,'--tx:118px;')
    +cCross(368,192,'#e5736b','c-check',4.25),s.visual.title,'c-svg');},
  'christmas-share-link:4':function(){return svgS(296,
    cLaptop(36,96,160,'c-rise',0.2)
    +cAlbum(64,112,104,72,'c-pop',0.6)
    +cGrp(cTx(116,228,'단톡방','sub'),'c-rise',0.85)
    +cLaptop(240,96,160,'c-rise',1.5)
    +cAlbum(268,112,104,72,'c-pop',1.95)
    +cGrp(cTx(320,228,'전달받은 사람','sub'),'c-rise',2.2)
    +cPhone(486,84,104,140,'c-rise',2.8)
    +cAlbum(500,112,76,64,'c-pop',3.25)
    +cGrp(cTx(538,248,'또 전달','sub'),'c-rise',3.5)
    +cChip(150,44,118,'앨범 링크','#d9a441','c-packet',1.0,'--tx:150px;')
    +cChip(392,44,118,'앨범 링크','#d9a441','c-packet',2.35,'--tx:60px;')
    +cChip(150,248,340,'어디까지 퍼졌는지 알 수 없음','#d9a441','c-pop',3.9),s.visual.title,'c-svg');},
  'christmas-share-link:5':function(){return svgS(252,
    cTerminal(48,34,544,184,'c-rise',0.15)
    +cGrp(cTx(76,102,'$ share-link','mono','start','#8b93a1'),'c-rise',0.55)
    +cGrp(cTx(76,140,'https://example.com/a/very-long-random-link','mono','start'),'c-rise end-dim c-dim',2.2)
    +'<rect class="c-anim c-scan" style="--d:1.1s;--ty:64px" x="68" y="82" width="504" height="3" rx="2" fill="#6ea8fe" opacity="0"/>'
    +cGrp(cTx(76,182,'권한 확인: 없음','mono','start','#e5736b','font-weight="700"'),'c-rise',1.7)
    +'<rect class="c-anim c-sweep" style="--d:2.5s" x="76" y="194" width="172" height="4" rx="2" fill="#6ea8fe"/>',s.visual.title,'c-svg');},
  'christmas-share-link:6':function(){return svgS(272,
    cGrp('<rect x="48" y="44" width="208" height="176" rx="6" fill="#161a20" stroke="#6fbf73" stroke-width="1.5"/>','c-slideR',0.2)
    +cAlbum(92,72,120,84,'c-pop',0.55)
    +cChip(92,172,120,'보기만','#6fbf73','c-pop',0.9)
    +cGrp('<rect x="384" y="44" width="208" height="176" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>','c-slideL',0.45)
    +cAlbum(428,72,120,84,'c-pop end-dim c-dim',0.8)
    +cChip(410,172,156,'삭제까지 가능','#e5736b','c-pop',1.15)
    +cGate(408,96,60,'#e5736b','c-gate-close',2.2,86)
    +cChip(246,112,148,'최소 권한','#6ea8fe','c-pop',1.7)
    +cGrp(cTx(320,252,'볼 사람에게는 보기만','sub'),'c-rise',2.6),s.visual.title,'c-svg');},
  'christmas-share-link:7':function(){return svgS(272,
    cGrp(cTx(70,72,'공유','txt-s','start'),'c-rise',0.2)
    +cGrp('<rect x="140" y="44" width="84" height="40" rx="20" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>','c-pop',0.45)
    +'<rect class="c-anim c-knob" style="--d:1.5s" x="192" y="52" width="24" height="24" rx="8" fill="#6ea8fe"/>'
    +cGrp(cTx(248,70,'켜짐','chip-t','start','#6fbf73'),'c-fadeout end-hidden',1.5)
    +cGrp(cTx(248,70,'꺼짐','chip-t','start','#8b93a1'),'c-fadein end-shown',1.85)
    +cGate(120,128,86,'#e5736b','c-gate-close',2.1,86)
    +cChip(70,228,168,'링크 차단','#e5736b','c-pop',2.7)
    +cLaptop(392,78,190,'c-slideL',0.6)
    +cChip(416,108,142,'사진 파일','#d9a441','c-pop',1.0)
    +'<rect class="c-anim c-sweep" style="--d:3.1s" x="416" y="152" width="142" height="4" rx="2" fill="#d9a441"/>'
    +cGrp(cTx(487,238,'내려받은 파일은 남음','sub'),'c-rise',3.3),s.visual.title,'c-svg');},
  'christmas-share-link:8':function(){return svgS(268,
    cTerminal(48,30,544,190,'c-rise',0.15)
    +cGrp(cTx(76,104,'19:02  family-account  열람','mono','start',null,'xml:space="preserve"'),'c-rise',0.6)
    +cCheck(470,86,'#6fbf73','c-check',1.05)
    +cGrp(cTx(76,146,'19:05  family-account  열람','mono','start',null,'xml:space="preserve"'),'c-rise',1.3)
    +cCheck(470,128,'#6fbf73','c-check',1.75)
    +cGrp(cTx(76,188,'19:11  unknown  열람','mono','start','#d9a441','xml:space="preserve"'),'c-rise',2.0)
    +cGrp('<path d="M478 164 l16 26 h-32 Z" fill="none" stroke="#d9a441" stroke-width="3" stroke-linejoin="round"/><rect x="476" y="174" width="4" height="9" rx="2" fill="#d9a441"/>','c-bell',2.45)
    +cChip(246,228,148,'접근 로그','#6ea8fe','c-pop',2.9),s.visual.title,'c-svg');},
  'christmas-share-link:9':function(){return svgS(296,
    cGrp('<rect x="40" y="22" width="560" height="196" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'
      +'<rect x="40" y="22" width="560" height="30" rx="6" fill="#1c2129"/>'
      +'<rect x="56" y="33" width="18" height="9" rx="4" fill="#6ea8fe"/>'
      +cTx(86,44,'관제 모니터','sub','start'),'c-rise',0.1)
    +cGrp('<rect x="64" y="66" width="232" height="132" rx="6" fill="#0f1115" stroke="#d9a441" stroke-width="1.5"/>'+cTx(84,96,'외부 공유 파일','txt-s','start'),'c-slideR',0.5)
    +cGrp('<rect x="344" y="66" width="232" height="132" rx="6" fill="#0f1115" stroke="#6ea8fe" stroke-width="1.5"/>'+cTx(364,96,'접근 기록','txt-s','start'),'c-slideL',0.8)
    +cGrp('<rect x="84" y="112" width="14" height="14" rx="4" fill="#d9a441"/>'+cTx(108,125,'가족 사진 앨범','sub','start'),'c-rise',1.1)
    +cGrp('<rect x="84" y="150" width="14" height="14" rx="4" fill="#d9a441"/>'+cTx(108,163,'공유 문서','sub','start'),'c-rise',1.5)
    +cGrp(cTx(364,126,'19:02 열람','mono','start',null,'font-size="17"'),'c-rise',1.3)
    +cCheck(520,108,'#6fbf73','c-check',1.7)
    +cGrp(cTx(364,164,'19:11 열람','mono','start',null,'font-size="17"'),'c-rise',1.7)
    +cCheck(520,146,'#d9a441','c-check',2.1)
    +'<path class="c-anim c-draw" style="--d:2.2s;--len:60" d="M296 132 H344" fill="none" stroke="#6ea8fe" stroke-width="3" stroke-linecap="round"/>'
    +cChip(196,234,248,'보내기 전에 설정 확인','#6ea8fe','c-pop',2.7),s.visual.title,'c-svg');}
  ,'seen-and-left:0':function(){return svgS(312,
    sGrp(sTx(320,58,'보이는 것과 남는 것','big-t'),'s-rise',0.1)
    +'<rect class="s-anim s-sweep" style="--d:0.5s" x="150" y="76" width="340" height="4" rx="2" fill="#6ea8fe"/>'
    +sMonitor(56,112,232,128,'관제 모니터','s-rise',0.8)
    +sChip(84,158,104,'경보','#d9a441','s-pop',1.3)
    +sBell(216,148,52,'s-bell',1.7)
    +sTerminal(352,112,232,128,'s-rise',1.0)
    +sGrp(sTx(372,164,'GET /callback?token=...','mono','start'),'s-rise',1.6)
    +sGrp(sTx(372,202,'200 OK','mono','start','#6fbf73'),'s-rise',2.0)
    +sChip(120,272,132,'보이는 것','#6ea8fe','s-pop',2.4)
    +sChip(400,272,132,'남는 것','#d9a441','s-pop',2.8),s.visual.title,'s-svg');},
  'seen-and-left:1':function(){return svgS(308,
    sLaptop(36,64,150,null,'s-slideR',0.1)
    +sGrp(sTx(111,190,'사용자','sub'),'s-rise',0.55)
    +sServer(466,52,138,null,'s-slideL',0.3)
    +sGrp(sTx(535,206,'웹 서버','sub'),'s-rise',0.7)
    +sLine(196,458,104,'s-draw',0.7,'--len:262')
    +sGrp(sTx(327,88,'원래 트래픽은 그대로','sub'),'s-rise',0.9)
    +sMonitor(232,196,200,84,'IDS 장비','s-rise',1.2)
    +'<path class="s-anim s-draw" style="--d:1.35s;--len:50" d="M327 108 V150" fill="none" stroke="#6ea8fe" stroke-width="3" stroke-linecap="round"/>'
    +sChip(261,118,132,'복사된 트래픽','#6ea8fe','s-packetY',1.5,'--ty:34px;')
    +sChip(56,240,116,'탐지 룰','#6ea8fe','s-pop',2.3)
    +sBell(444,232,34,'s-bell',2.8)
    +sChip(512,242,104,'경보','#d9a441','s-pop',3.2),s.visual.title,'s-svg');},
  'seen-and-left:2':function(){return svgS(284,
    sLaptop(32,88,160,'사용자 기기','s-slideR',0.1)
    +sServer(470,66,140,null,'s-slideL',0.3)
    +sGrp(sTx(540,216,'웹 서버','sub'),'s-rise',0.7)
    +sShield(282,72,76,'#6ea8fe','s-pop',0.8)
    +sGrp(sTx(320,172,'IPS','txt'),'s-rise',1.1)
    +sGate(292,196,44,'#e5736b','s-pop',1.3,86)
    +sChip(150,32,118,'침입 시도','#e5736b','s-bounce',1.6,'--tx:118px;')
    +sChip(356,32,104,'차단','#e5736b','s-pop',4.2)
    +sChip(150,228,118,'정상 요청','#6fbf73','s-packet',4.6,'--tx:308px;')
    +sCheck(586,236,'#6fbf73','s-check',6.0),s.visual.title,'s-svg');},
  'seen-and-left:3':function(){return svgS(300,
    sShield(292,40,76,'#6ea8fe','s-pop',0.2)
    +sGrp(sTx(326,140,'IPS 게이트','txt-s'),'s-rise',0.5)
    +sGate(310,150,44,'#e5736b','s-pop',0.8,86)
    +sChip(120,108,132,'정상 업무','#6fbf73','s-stop',1.1,'--tx:92px;')
    +sChip(120,48,118,'침입 시도','#e5736b','s-stop',1.4,'--tx:92px;')
    +sGrp('<rect x="180" y="196" width="280" height="12" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'+sTx(180,232,'느슨하게','sub','start')+sTx(460,232,'엄격하게','sub','end'),'s-rise',1.8)
    +'<rect class="s-anim s-knob-strict" style="--d:2.2s" x="196" y="188" width="28" height="28" rx="6" fill="#6ea8fe"/>'
    +sCross(264,74,'#e5736b','s-check',3.2)
    +sChip(392,48,132,'업무 중단','#d9a441','s-pop',3.6)
    +sChip(392,108,132,'침입 차단','#e5736b','s-pop',3.9)
    +sChip(232,248,196,'기준을 되돌리면 통과','#6fbf73','s-pop',5.2),s.visual.title,'s-svg');},
  'seen-and-left:4':function(){return svgS(292,
    sMonitor(64,36,400,196,'야간 관제 화면','s-rise',0.2)
    +sChip(478,44,104,'02:13','#d9a441','s-pop',0.7)
    +sChip(478,96,104,'야간 근무','#6ea8fe','s-pop',1.0)
    +sGrp(sTx(92,116,'02:13  경보  해외 IP 로그인','mono','start','#d9a441'),'s-rise',1.3)
    +sGrp(sTx(92,156,'02:10  평소 접속 기록','mono','start'),'s-rise',2.0)
    +sGrp(sTx(92,196,'기기·시간·장소 비교','mono','start','#8b93a1'),'s-rise',2.7)
    +sCheck(478,164,'#6fbf73','s-check',3.2)
    +sChip(232,252,176,'맥락 확인','#6ea8fe','s-pop',3.6),s.visual.title,'s-svg');},
  'seen-and-left:5':function(){return svgS(272,
    sLaptop(36,84,160,'브라우저','s-slideR',0.1)
    +sServer(468,62,140,'웹 서버','s-slideL',0.3)
    +sShield(296,66,72,'#6ea8fe','s-pop',0.9)
    +sGrp('<rect x="314" y="96" width="36" height="30" rx="5" fill="#6ea8fe"/><path d="M322 96 v-9 a10 10 0 0 1 20 0 v9" fill="none" stroke="#6ea8fe" stroke-width="4"/>','s-pop',1.3)
    +sChip(150,24,196,'주소 ?token=...','#6ea8fe','s-packet',1.7,'--tx:96px;')
    +sGrp('<rect x="232" y="168" width="196" height="37" rx="6" fill="#161a20" stroke="#8b93a1" stroke-width="1.5"/>'+sTx(330,193,'중간에서 읽기 불가','chip-t','middle','#8b93a1'),'s-pop end-dim s-dim',2.8)
    +sCheck(524,244,'#6fbf73','s-check',3.8),s.visual.title,'s-svg');},
  'seen-and-left:6':function(){return svgS(288,
    sTerminal(48,28,544,128,'s-rise',0.15)
    +sGrp(sTx(150,52,'서버 접근 로그','sub','start'),'s-rise',0.5)
    +sGrp(sTx(76,104,'GET /callback?token=abc123 200','mono','start'),'s-rise',0.9)
    +'<rect class="s-anim s-sweep" style="--d:1.6s" x="76" y="116" width="330" height="4" rx="2" fill="#6ea8fe"/>'
    +sGrp('<rect x="48" y="176" width="340" height="72" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'+sTx(76,206,'브라우저 기록','txt-s','start')+sTx(76,236,'/callback?token=abc123','mono','start','#8b93a1'),'s-rise',2.1)
    +sChip(440,196,164,'그대로 남음','#d9a441','s-pop',2.8),s.visual.title,'s-svg');},
  'seen-and-left:7':function(){return svgS(292,
    sTerminal(40,36,330,168,'s-rise',0.15)
    +sGrp(sTx(136,60,'접근 로그','sub','start'),'s-rise',0.5)
    +sGrp(sTx(64,104,'GET /callback','mono','start'),'s-rise',0.7)
    +sGrp(sTx(64,142,'?token=abc123','mono','start','#e5736b','font-weight="700"'),'s-rise',1.2)
    +'<rect class="s-anim s-sweep" style="--d:1.9s" x="64" y="154" width="150" height="4" rx="2" fill="#e5736b"/>'
    +sChip(120,222,180,'?token=abc123','#e5736b','s-pop',2.4)
    +sMonitor(404,36,200,168,'로그 조회','s-rise',0.9)
    +sGrp(sTx(428,116,'token=abc123','mono','start','#e5736b'),'s-rise',2.0)
    +sGrp(sTx(428,156,'그대로 보임','txt-s','start'),'s-rise',2.6)
    +sChip(420,232,176,'토큰 노출','#d9a441','s-pop',3.2),s.visual.title,'s-svg');},
  'seen-and-left:8':function(){return svgS(296,
    sGrp('<rect x="64" y="32" width="512" height="132" rx="6" fill="#161a20" stroke="#2a303a" stroke-width="1.5"/>'+sTx(92,66,'주소 줄  /callback','mono','start')+sTx(92,128,'헤더 줄  Authorization','mono','start','#6ea8fe'),'s-rise',0.2)
    +sChip(316,78,132,'토큰','#6ea8fe','s-packetY',1.0,'--ty:42px;')
    +sCheck(500,116,'#6fbf73','s-check',2.3)
    +sTerminal(64,188,340,76,'s-rise',1.6)
    +sGrp(sTx(92,238,'GET /callback?token=******','mono','start'),'s-rise',2.4)
    +sChip(428,222,164,'가려짐','#6fbf73','s-pop',3.0),s.visual.title,'s-svg');},
  'seen-and-left:9':function(){return svgS(312,
    sGrp(sTx(320,56,'보이는 것과 남는 것','txt'),'s-rise',0.1)
    +'<rect class="s-anim s-sweep" style="--d:0.5s" x="170" y="72" width="300" height="4" rx="2" fill="#6ea8fe"/>'
    +sMonitor(48,96,252,132,'경보 목록','s-rise',0.8)
    +sGrp(sTx(76,156,'IDS 경보','mono','start','#d9a441'),'s-rise',1.3)
    +sGrp(sTx(76,194,'IPS 차단','mono','start'),'s-rise',1.8)
    +sTerminal(344,96,248,132,'s-rise',1.0)
    +sGrp(sTx(440,156,'접근 로그','mono','start'),'s-rise',1.6)
    +sGrp(sTx(368,194,'token=******','mono','start','#6fbf73'),'s-rise',2.1)
    +sLine(300,340,162,'s-draw',2.6,'--len:40')
    +sChip(120,264,132,'보이는 것','#6ea8fe','s-pop',3.2)
    +sChip(400,264,132,'남는 것','#d9a441','s-pop',3.6),s.visual.title,'s-svg');}

  };
  return scenes[k]?scenes[k]():svgS(240,grp(tx(320,126,(s.visual||{}).title||t.title,'txt'),'a-rise',0),s.visual.title);
}
function pbChat(userHTML, aiHTML, aiDelay){
  return '<div class="pb-chat"><div class="pb-chat-head"><span class="pb-cdot"></span>AI 채팅</div>' +
    '<div class="pb-chat-body">' +
    '<div class="pb-bubble pb-user pb-anim-r" style="--d:0s">' + userHTML + '</div>' +
    (aiHTML ? '<div class="pb-bubble pb-ai pb-anim" style="--d:' + aiDelay + 's">' + aiHTML + '</div>' : '') +
    '</div></div>';
}
var PB_B0_USER = 'PPT 만들어 줘';
var PB_B0_AI = '<div class="pb-ai-title">발표 자료를 만들었어요</div>' +
  '<ol><li>배경</li><li>현황</li><li>정리</li></ol>';
var PB_B0_NOTE = '<div class="pb-ai-note">누가 보고, 끝나고 무엇을 결정하는지는 모른 채 정리만 됐다</div>';
var PB_B1_USER = '<mark>신규 기능 출시를 결정하는</mark> <mark>5분짜리</mark> 발표야. 첫 장에서 고객이 겪는 문제를 실제 사례로 보여 줘. 마지막 장에는 <mark>오늘 결정할 한 가지</mark>를 적어 줘.';
var PB_B1_AI = '<div class="pb-ai-title">결정에 맞춰 다시 골랐어요</div>' +
  '<ol><li><b>고객이 겪는 문제</b> — 실제 사례부터</li>' +
  '<li><b>결정에 필요한 근거</b> — 덜 중요한 내용은 줄임</li>' +
  '<li><b>오늘 결정할 한 가지</b> — 마지막 장</li></ol>';
var PB_B2_USER = '새 탐지 룰을 <mark>운영에 넣을지 결정하는</mark> 회의 자료야. 오탐, 놓치는 공격, 첫 2주 판단 기준을 보여 줘.';
var PB_B2_AI = '<div class="pb-ai-title">회의에서 고를 수 있게 정리했어요</div>' +
  '<div class="pb-ai-cards">' +
  '<div class="pb-ai-card"><b>오탐</b><span>얼마나 늘 수 있는지</span></div>' +
  '<div class="pb-ai-card"><b>놓치는 공격</b><span>안 넣으면 무엇을 놓치는지</span></div>' +
  '<div class="pb-ai-card"><b>판단 기준</b><span>첫 2주 동안 볼 것</span></div></div>';
var PB_B2_NOTE = '<div class="pb-ai-note pb-muted">마지막에는 승인 · 보류 · 거절 중 하나를 고를 수 있게 붙였다</div>';
var PB_B3_USER = '<mark>경영진이 읽을</mark> 인시던트 보고서야. 영향, 현재 상태, 결정할 조치를 첫 장에 보여 줘.';
var PB_B3_AI = '<div class="pb-ai-title">첫 장 요약</div>' +
  '<div class="pb-ai-rows">' +
  '<div class="pb-ai-row"><span class="pb-tag">영향</span><span>고객 데이터가 나갔는지</span></div>' +
  '<div class="pb-ai-row"><span class="pb-tag">현재</span><span>지금 막혔는지</span></div>' +
  '<div class="pb-ai-row"><span class="pb-tag">결정</span><span>추가로 돈과 시간이 드는 조치</span></div></div>' +
  '<div class="pb-ai-note pb-muted">기술 세부 내용과 시간 순서는 뒤에 붙였다</div>';
function purposeScene(idx, sc){
  if (idx === 0) return sc === 0
    ? pbChat('작업보다 목적을 먼저 말하기', '', 0)
    : pbChat('작업보다 목적을 먼저 말하기',
        '<div class="pb-ai-title">목적부터 말하면 답이 달라져요</div>' +
        '<div class="pb-ai-note pb-muted">왜 만드는지부터 말해 보세요</div>', 0.18);
  if (idx === 1) return sc === 0
    ? pbChat(PB_B0_USER, '', 0)
    : pbChat(PB_B0_USER, PB_B0_AI, 0.15);
  if (idx === 2) return pbChat(PB_B0_USER, PB_B0_AI + PB_B0_NOTE, 0.15);
  if (idx === 3) return sc === 0
    ? pbChat(PB_B1_USER, '', 0)
    : pbChat(PB_B1_USER, PB_B1_AI, 0.18);
  if (idx === 4) return sc === 0
    ? pbChat(PB_B1_USER, PB_B1_AI, 0.18)
    : pbChat(PB_B1_USER, PB_B1_AI +
        '<div class="pb-ai-note pb-muted">첫 장과 마지막 장, 끝나는 지점까지 정해 주기</div>', 0.18);
  if (idx === 5) return sc === 0
    ? pbChat('목적, 보는 사람, 시간, 결정할 것.', '', 0)
    : pbChat('목적, 보는 사람, 시간, 결정할 것.',
        '<div class="pb-ai-rows">' +
        '<div class="pb-ai-row"><span class="pb-tag">목적</span><span>왜 만드는지</span></div>' +
        '<div class="pb-ai-row"><span class="pb-tag">보는 사람</span><span>누가 읽는지</span></div>' +
        '<div class="pb-ai-row"><span class="pb-tag">시간</span><span>얼마나 길게</span></div>' +
        '<div class="pb-ai-row"><span class="pb-tag">결정할 것</span><span>끝나고 무엇을</span></div></div>' +
        '<div class="pb-ai-note pb-muted">이 네 가지가 자료를 고르는 기준이 돼요</div>', 0.18);
  if (idx === 6) return sc === 0
    ? pbChat(PB_B2_USER, '', 0)
    : pbChat(PB_B2_USER, PB_B2_AI, 0.18);
  if (idx === 7) return sc === 0
    ? pbChat(PB_B2_USER, PB_B2_AI, 0.18)
    : pbChat(PB_B2_USER, PB_B2_AI + PB_B2_NOTE, 0.18);
  if (idx === 8) return sc === 0
    ? pbChat(PB_B3_USER, '', 0)
    : pbChat(PB_B3_USER, PB_B3_AI, 0.18);
  return sc === 0
    ? pbChat('왜 만드는지, 누가 보는지, 무엇을 결정할지 먼저 말하기', '', 0)
    : pbChat('왜 만드는지, 누가 보는지, 무엇을 결정할지 먼저 말하기',
        '<div class="pb-ai-title">목적 먼저, 형식은 그다음</div>' +
        '<div class="pb-ai-note pb-muted">결과 형식을 정하는 건 그다음이에요</div>', 0.18);
}

function jvMiniCard(x, y, w, h, title, sub, cls, d, animCls, tcls){
  return scGrp(animCls || 'a-pop', d, scRc(x, y, w, h, 'sc-panel ' + (cls || '')) +
    scTx(x + w / 2, y + (sub ? 40 : h / 2 + 8), title, 'sc-txt-s ' + (tcls || '')) +
    (sub ? scTx(x + w / 2, y + 70, sub, 'sc-sub') : ''));
}
/* ---- Jev 편 장면: 확률 게이지·선택지 분포·판단 카드.
   숫자는 전부 예시이며 장면 안에 예시라고 적는다. ---- */
function jvProbH(x, y, w, pct, cls, d){
  return scRc(x, y, w, 26, 'bar-track') +
    scGrp('a-sweep', d, scRc(x, y, Math.round(w * pct), 26, cls || 'bar-fill'));
}
function jvDistBar(x, base, w, hgt, cls, d){
  return scGrp('a-bar', d, scRc(x, base - hgt, w, hgt, cls || 'bar-fill'));
}
function jvScene(idx, sc){
  var s = '', H = 264;
  if (idx === 0 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scChip(120, 56, 150, '클로드', '', 'chip-t sc-dim-t')) +
      scGrp('a-slide-r', 0.15, scChip(370, 56, 150, '코덱스', '', 'chip-t sc-dim-t')) +
      scGrp('a-pop', 0.3, '<line x1="128" y1="88" x2="262" y2="66" class="strike"/>' +
        '<line x1="378" y1="88" x2="512" y2="66" class="strike"/>') +
      scGrp('a-rise', 0.35, scTx(320, 176, '시대는 끝났다?', 'sc-big-t')) +
      scGrp('a-rise', 0.45, scTx(320, 222, '오늘의 주장', 'sc-sub'));
  } else if (idx === 0 && sc === 1) {
    s = scGrp('a-rise', 0.05, scTx(36, 46, '말 대신 확률로 판단', 'sc-txt sc-hot-t', 'start') +
        scTx(604, 46, '예시', 'sc-sub', 'end')) +
      jvDistBar(110, 216, 84, 54, 'bar-fill-green', 0.15) +
      jvDistBar(278, 216, 84, 81, 'bar-fill-amber', 0.25) +
      jvDistBar(446, 216, 84, 165, 'bar-fill', 0.35) +
      scGrp('a-rise', 0.3, scTx(152, 148, '0.18', 'sc-txt-s') + scTx(320, 121, '0.27', 'sc-txt-s') +
        scTx(488, 37, '0.55', 'sc-txt-s sc-hot-t')) +
      scGrp('a-rise', 0.4, scTx(152, 246, '정상', 'sc-txt-s') + scTx(320, 246, '애매', 'sc-txt-s') +
        scTx(488, 246, '공격', 'sc-txt-s'));
    H = 272;
  } else if (idx === 1 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scRc(36, 40, 420, 120, 'bub-ai', 12) +
        scTx(60, 92, '그럴듯한 답변', 'sc-txt-s', 'start') +
        scRc(60, 112, 300, 10, 'sc-dev-face', 5) + scRc(60, 132, 210, 10, 'sc-dev-face', 5)) +
      scGrp('a-pop', 0.3, scChip(472, 82, 140, '좋아 보임', 'sc-chip-amber', 'chip-t sc-amber-t')) +
      scGrp('a-rise', 0.4, scChip(190, 192, 260, '사람을 기쁘게 하도록 훈련', 'sc-chip-amber', 'chip-t sc-amber-t'));
  } else if (idx === 1 && sc === 1) {
    s = scGrp('a-rise', 0.05, scTx(36, 58, '기분 좋게 보이기', 'sc-txt-s', 'start')) +
      jvProbH(36, 72, 460, 0.9, 'bar-fill', 0.15) +
      scGrp('a-rise', 0.3, scTx(516, 92, '높음', 'sc-txt-s sc-hot-t', 'start')) +
      scGrp('a-rise', 0.2, scTx(36, 148, '실제로 맞는지', 'sc-txt-s', 'start')) +
      jvProbH(36, 162, 460, 0.35, 'bar-fill-amber', 0.3) +
      scGrp('a-rise', 0.45, scTx(516, 182, '?', 'sc-txt-s sc-amber-t', 'start') +
        scTx(320, 238, '보이는 것과 맞는 것은 다르다', 'sc-sub'));
  } else if (idx === 2 && sc === 0) {
    s = scGrp('a-rise', 0.05, scRc(120, 36, 400, 140, 'sc-panel', 6) +
        scTx(320, 92, '맞는 것처럼 보이는 답', 'sc-txt') +
        scRc(170, 116, 300, 10, 'sc-dev-face', 5) + scRc(170, 138, 220, 10, 'sc-dev-face', 5)) +
      scGrp('a-pop', 0.35, '<line x1="140" y1="160" x2="500" y2="56" class="strike"/>') +
      scGrp('a-pop', 0.45, scChip(240, 200, 160, '실제로는 틀린 답', 'sc-chip-bad', 'chip-t sc-bad-t'));
  } else if (idx === 2 && sc === 1) {
    s = jvMiniCard(36, 76, 170, 96, '자동 실행', '', '', 0.05, 'a-slide-l') +
      scArrowH(216, 256, 124, 0.25) +
      scGrp('a-pop', 0.35, '<line x1="286" y1="56" x2="286" y2="192" class="gate"/>') +
      jvMiniCard(330, 76, 220, 96, '사람 없이 맡기기', '', '', 0.3, 'a-slide-r', 'sc-dim-t') +
      scGrp('a-pop', 0.45, scChip(230, 208, 180, '사람 확인 필요', 'sc-chip-amber', 'chip-t sc-amber-t'));
  } else if (idx === 3 && sc === 0) {
    s = scGrp('a-slide-l', 0.05, scRc(36, 84, 150, 72, 'bub-ai', 12) +
        scTx(111, 128, '문장', 'sc-txt-s sc-dim-t')) +
      scGrp('a-pop', 0.3, '<line x1="48" y1="146" x2="174" y2="96" class="strike"/>') +
      scArrowH(196, 224, 120, 0.25) +
      scGrp('a-pop', 0.2, scRc(230, 56, 180, 128, 'sc-panel sc-panel-hot', 6) +
        scTx(320, 122, 'Jev', 'sc-big-t sc-hot-t') + scTx(320, 158, '판단만 한다', 'sc-sub')) +
      scArrowH(416, 444, 120, 0.35) +
      scGrp('a-slide-r', 0.4, scChip(454, 102, 150, '확률 숫자', 'sc-chip-hot', 'chip-t sc-hot-t')) +
      scGrp('a-rise', 0.45, scTx(320, 228, '말을 쓰지 않는다', 'sc-sub'));
    H = 256;
  } else if (idx === 3 && sc === 1) {
    var rows = [['선택지 A', 0.72, 'bar-fill'], ['선택지 B', 0.21, 'bar-fill-amber'], ['선택지 C', 0.07, 'bar-fill-green']];
    rows.forEach(function(r, i){
      var y = 56 + i * 60;
      s += scGrp('a-rise', 0.05 + i * 0.1, scTx(36, y + 20, r[0], 'sc-txt-s', 'start')) +
        jvProbH(170, y, 360, r[1], r[2], 0.15 + i * 0.1) +
        scGrp('a-rise', 0.3 + i * 0.05, scTx(546, y + 20, r[1].toFixed(2), 'sc-txt-s', 'start'));
    });
    s += scGrp('a-rise', 0.45, scTx(320, 252, '선택지마다 확률을 매긴다 · 예시 숫자', 'sc-sub'));
    H = 276;
  } else if (idx === 4 && sc === 0) {
    s = scGrp('a-rise', 0.05, scRc(96, 44, 448, 150, 'sc-panel', 6) +
        scTx(320, 96, '속도 · 비용 수치', 'sc-txt') + scTx(320, 132, 'TypeSafe AI 발표', 'sc-sub')) +
      scGrp('a-pop', 0.3, scChip(240, 150, 160, '회사 발표', 'sc-chip-amber', 'chip-t sc-amber-t')) +
      scGrp('a-rise', 0.45, scTx(320, 236, '숫자만 보고 믿으면 안 돼요', 'sc-sub'));
  } else if (idx === 4 && sc === 1) {
    s = scGrp('a-rise', 0.05, scRc(96, 52, 448, 130, 'missing', 6) +
        scTx(320, 108, '독립 검증', 'sc-txt sc-amber-t') + scTx(320, 144, '아직 안 됐어요', 'sc-sub')) +
      scGrp('a-pop', 0.35, scChip(220, 208, 200, '확인하고 믿기', 'sc-chip-hot', 'chip-t sc-hot-t'));
  } else if (idx === 5 && sc === 0) {
    s = jvMiniCard(36, 84, 170, 110, '경보 1건', '정상? 공격?', 'sc-chip-amber', 0.05, 'a-slide-l', 'sc-amber-t') +
      scArrowH(216, 252, 140, 0.25) +
      scGrp('a-rise', 0.1, scTx(36, 42, '예시', 'sc-sub', 'start')) +
      jvDistBar(280, 216, 72, 45, 'bar-fill-green', 0.2) +
      jvDistBar(400, 216, 72, 75, 'bar-fill-amber', 0.3) +
      jvDistBar(520, 216, 72, 180, 'bar-fill-red', 0.4) +
      scGrp('a-rise', 0.35, scTx(316, 157, '0.15', 'sc-txt-s') + scTx(436, 127, '0.25', 'sc-txt-s') +
        scTx(556, 22, '0.60', 'sc-txt-s sc-bad-t')) +
      scGrp('a-rise', 0.45, scTx(316, 246, '정상', 'sc-txt-s') + scTx(436, 246, '애매', 'sc-txt-s') +
        scTx(556, 246, '공격', 'sc-txt-s'));
    H = 272;
  } else if (idx === 5 && sc === 1) {
    s = scGrp('a-rise', 0.05, scTx(36, 46, '공격 확률 높은 순으로', 'sc-txt-s', 'start') +
        scTx(604, 46, '예시', 'sc-sub', 'end'));
    [['경보 A', 0.86, 'bar-fill-red'], ['경보 B', 0.57, 'bar-fill-amber'], ['경보 C', 0.22, 'bar-fill-green']]
    .forEach(function(r, i){
      var y = 72 + i * 56;
      s += scGrp('a-rise', 0.1 + i * 0.1, scTx(36, y + 20, r[0], 'sc-txt-s', 'start')) +
        jvProbH(150, y, 380, r[1], r[2], 0.15 + i * 0.1) +
        scGrp('a-rise', 0.3 + i * 0.05, scTx(546, y + 20, r[1].toFixed(2), 'sc-txt-s', 'start'));
    });
    s += scGrp('a-rise', 0.45, scTx(320, 252, '먼저 볼 경보를 고른다', 'sc-sub'));
    H = 276;
  } else if (idx === 6 && sc === 0) {
    s = scGrp('a-rise', 0.05, scTx(36, 58, '리스크 점수', 'sc-txt-s', 'start') +
        scTx(490, 58, '임계값 80', 'sc-txt-s sc-amber-t')) +
      jvProbH(36, 84, 568, 0.86, 'bar-fill', 0.15) +
      scGrp('a-pop', 0.35, '<line x1="490" y1="72" x2="490" y2="130" class="thresh"/>') +
      scGrp('a-rise', 0.4, scTx(604, 160, '86점 · 예시', 'sc-txt-s sc-hot-t', 'end')) +
      scGrp('a-pop', 0.45, scChip(200, 192, 240, '자동 대응 후보', 'sc-chip-hot', 'chip-t sc-hot-t'));
  } else if (idx === 6 && sc === 1) {
    s = jvMiniCard(36, 64, 180, 120, '낮음', '통과', 'sc-chip-ok', 0.05, 'a-drop', 'sc-ok-t') +
      jvMiniCard(230, 64, 180, 120, '중간', '사람 확인', 'sc-chip-amber', 0.18, 'a-drop', 'sc-amber-t') +
      jvMiniCard(424, 64, 180, 120, '높음', '자동 대응 후보', 'sc-panel-hot', 0.3, 'a-drop', 'sc-hot-t') +
      scGrp('a-rise', 0.45, scTx(320, 232, '구간마다 대응을 나눈다', 'sc-sub'));
  } else if (idx === 7 && sc === 0) {
    s = scGrp('a-rise', 0.05, scTx(604, 42, '예시', 'sc-sub', 'end')) +
      scGrp('a-pop', 0.15, scTx(320, 124, '0.86', 'sc-big-t sc-hot-t')) +
      scGrp('a-pop', 0.35, scChip(190, 156, 260, '정답이라는 뜻은 아님', 'sc-chip-amber', 'chip-t sc-amber-t')) +
      scGrp('a-rise', 0.45, scTx(320, 240, '확률은 판단 재료일 뿐', 'sc-sub'));
  } else if (idx === 7 && sc === 1) {
    s = scGrp('a-rise', 0.05, scRc(56, 36, 528, 190, 'sc-panel', 6)) +
      scGrp('a-rise', 0.15, scTx(84, 84, 'time   09:12:04', 'sc-mono', 'start')) +
      scGrp('a-rise', 0.25, scTx(84, 120, 'input  경보 로그', 'sc-mono', 'start')) +
      scGrp('a-rise', 0.35, scTx(84, 156, 'prob   0.86', 'sc-mono sc-hot-t', 'start')) +
      scGrp('a-rise', 0.45, scTx(84, 192, 'action 사람 확인', 'sc-mono', 'start')) +
      scGrp('a-rise', 0.45, scTx(320, 258, '어떤 로그를 보고 판단했는지 남긴다', 'sc-sub'));
    H = 284;
  } else if (idx === 8 && sc === 0) {
    s = jvMiniCard(56, 56, 240, 120, '정상 경보', '실제 데이터로', '', 0.05, 'a-slide-l') +
      jvMiniCard(344, 56, 240, 120, '공격 경보', '실제 데이터로', 'sc-chip-bad', 0.18, 'a-slide-r', 'sc-bad-t') +
      scGrp('a-pop', 0.4, scChip(190, 208, 260, '틀린 비율을 잰다', 'sc-chip-hot', 'chip-t sc-hot-t'));
  } else if (idx === 8 && sc === 1) {
    s = jvMiniCard(36, 64, 250, 130, '말로 설명', '그럴듯한 답', '', 0.05, 'a-slide-l') +
      jvMiniCard(354, 64, 250, 130, '확률로 판단', '숫자로 나옴', 'sc-panel-hot', 0.18, 'a-slide-r', 'sc-hot-t') +
      scGrp('a-pop', 0.35, scChip(288, 112, 64, '비교', 'sc-chip-amber', 'chip-t sc-amber-t')) +
      scGrp('a-rise', 0.45, scTx(320, 242, '틀린 비율로 비교한다', 'sc-sub'));
  } else if (idx === 9 && sc === 0) {
    s = jvMiniCard(36, 64, 180, 120, '그럴듯한 말', '보이는 것', '', 0.05, 'a-drop') +
      jvMiniCard(230, 64, 180, 120, '확률 숫자', '판단 재료', '', 0.18, 'a-drop') +
      jvMiniCard(424, 64, 180, 120, '틀린 비율', '확인할 것', 'sc-panel-hot', 0.3, 'a-drop', 'sc-hot-t') +
      scGrp('a-rise', 0.45, scTx(320, 232, '확인하고 맡기는 순서', 'sc-sub'));
  } else if (idx === 9 && sc === 1) {
    s = scGrp('a-rise', 0.05, scTx(36, 58, '리스크 점수', 'sc-txt-s', 'start') +
        scTx(490, 58, '임계값 80', 'sc-txt-s sc-amber-t')) +
      jvProbH(36, 84, 568, 0.62, 'bar-fill-amber', 0.15) +
      scGrp('a-pop', 0.35, '<line x1="490" y1="72" x2="490" y2="130" class="thresh"/>') +
      scGrp('a-rise', 0.4, scTx(604, 160, '62점 · 예시', 'sc-txt-s sc-amber-t', 'end')) +
      scGrp('a-pop', 0.45, scChip(180, 192, 280, '숫자로 확인하고 맡기기', 'sc-chip-hot', 'chip-t sc-hot-t'));
  }
  return scSceneSVG(s, H, '');
}

function visualHTML(t,s){
  if(t.id==='purpose-before-task'||t.id==='jev-probability-judgment'){
    var v=s.visual,head='<h3>'+esc(v.title||'')+'</h3>';
    var fn=t.id==='purpose-before-task'?purposeScene:jvScene;
    var body=(v.scenes?v.scenes.map(function(sc,j){return '<div class="subscene'+(j===0?' on':'')+'" data-scene="'+j+'">'+fn(s.index,j)+'</div>';}).join(''):'');
    return head+body+(s.source?'':'')+(t.source&&s.index===9?'<p class="ab-summary">'+esc(t.source)+'</p>':'');
  }
  if(t.id==='score-evidence-vim'){
    var v=s.visual,head='<h3>'+esc(v.title||'')+'</h3>';
    var body=(v.type==='title_card'?'<div class="sc-titlecard"><div class="sc-big anim anim-title" style="--d:0s">'+esc(v.content)+'</div></div>':'')
      +(v.scenes?v.scenes.map(function(sc,j){return '<div class="subscene'+(j===0?' on':'')+'" data-scene="'+j+'">'+scScoreScene(s.index,j)+'</div>';}).join(''):'');
    return head+body;
  }

  var titles={'slow-hidden-erased:0':'느린 요청 · 가려진 숫자 · 지워진 이름','slow-hidden-erased:9':'느린 연결 · p95 · sudo 이름 확인','open-door-is-quiet:0':'404 반복보다 200 성공 접근을 먼저 보자','open-door-is-quiet:9':'열린 문은 조용하다','detection-rule-prove-it-wrong:0':'탐지 룰 = 로그에서 이상한 패턴을 찾아 경보를 울리는 규칙','detection-rule-prove-it-wrong:9':'탐지 룰은 만들었다고 끝이 아니다'};
  var head='<h3>'+esc((s.visual||{}).title||'')+'</h3>';
  var tc=titles[t.id+':'+s.index];
  if(tc)head+='<div class="ab-titlecard">'+esc(tc).replace(/\n/g,'<br>')+'</div><div class="ab-titlecard-line"></div>';
  return head+deviceScene(t,s);
}
function setFinal(on){var v=document.getElementById('ab-visual');v.classList.toggle('c-final',!!on&&current&&current.id==='christmas-share-link');v.classList.toggle('s-final',!!on&&current&&current.id==='seen-and-left');v.classList.toggle('h-final',!!on&&current&&current.id==='slow-hidden-erased');v.classList.toggle('k-final',!!on&&current&&current.id==='score-evidence-vim');v.classList.toggle('ab-score',!!current&&current.id==='score-evidence-vim');v.classList.toggle('ab-purpose',!!current&&current.id==='purpose-before-task');v.classList.toggle('p-final',!!on&&current&&current.id==='purpose-before-task');v.classList.toggle('ab-jev',!!current&&current.id==='jev-probability-judgment');v.classList.toggle('j-final',!!on&&current&&current.id==='jev-probability-judgment');}
function restartScene(){if(!current||activeIndex<0)return;var v=document.getElementById('ab-visual');v.style.setProperty('--speed',speed);v.innerHTML=visualHTML(current,current.sentences[activeIndex]);setFinal(audio.paused);}
function renderSentences(){
  var box=document.getElementById('ab-sentences');box.innerHTML='';
  current.sentences.forEach(function(s,i){
    var b=document.createElement('button');b.type='button';b.className='ab-sentence';b.dataset.index=i;
    b.innerHTML='<span>'+esc(s.text)+'</span>';
    b.onclick=function(){seekSentence(i,true);};
    box.appendChild(b);
  });
}
function highlightKeys(text,keywords){
  var out=esc(text);
  var keys=(keywords||[]).slice().sort(function(a,b){return b.length-a.length;});
  keys.forEach(function(k){out=out.split(esc(k)).join('<span class="ab-key">'+esc(k)+'</span>');});
  if(!keys.length)out=out.replace(/(set nomodeline|:set modeline\?|modeline|리스크 스코어|장애 대응|Vim|증거|점수|차단|404|200|NAC|Wazuh|CrowdSec|오탐|미탐|우회|관리자|격리|경보)/g,'<span class="hl">$1</span>');
  return out;
}
function setActive(i,scroll){
  if(i===activeIndex&&scroll===false)return;
  activeIndex=i;
  document.getElementById('ab-current').innerHTML=highlightKeys(current.sentences[i].text,current.sentences[i].keywords);
  document.querySelectorAll('.ab-sentence').forEach(function(el,j){el.classList.toggle('active',j===i);});
  var el=document.querySelector('.ab-sentence[data-index="'+i+'"]');
  if(el&&scroll!==false)el.scrollIntoView({block:'center',behavior:'smooth'});
  var vis=document.getElementById('ab-visual');vis.style.setProperty('--speed',speed);vis.innerHTML=visualHTML(current,current.sentences[i]);
  document.getElementById('ab-count').innerHTML='지금 <strong>'+(i+1)+' / '+current.sentences.length+' 문장</strong>'+(current.sentences[i].visual&&current.sentences[i].visual.title?' · '+esc(current.sentences[i].visual.title):'');
}
function loadAudio(t){
  if(blobCache[t.id])return Promise.resolve(blobCache[t.id]);
  return fetch(t.audio).then(function(r){if(!r.ok)throw new Error('audio load failed');return r.text();}).then(function(b64){
    var bin=atob(b64.replace(/\s/g,'')),bytes=new Uint8Array(bin.length);
    for(var i=0;i<bin.length;i++)bytes[i]=bin.charCodeAt(i);
    var url=URL.createObjectURL(new Blob([bytes],{type:'audio/mpeg'}));
    blobCache[t.id]=url;return url;
  });
}
function selectTrack(t,autoplay){
  current=t;activeIndex=-1;audio.pause();
  document.getElementById('ab-now-title').textContent=t.title;
  document.getElementById('ab-now-summary').textContent=t.summary;
  var rel=document.getElementById('ab-related');rel.href=t.related||'#';rel.textContent=t.related_title||'';rel.parentNode.style.display=t.related?'':'none';
  renderSentences();setActive(0,false);updateUI();
  loading=true;document.getElementById('ab-play').textContent='불러오는 중';
  loadAudio(t).then(function(url){
    if(current!==t)return;
    audio.src=url;audio.playbackRate=speed;loading=false;updateUI();
    if(autoplay)audio.play();
  }).catch(function(){loading=false;document.getElementById('ab-play').textContent='다시 시도';});
}
function seekSentence(i,play){
  i=Math.max(0,Math.min(current.sentences.length-1,i));
  setActive(i);setFinal(!play);
  if(audio.src){audio.currentTime=current.sentences[i].start+0.01;if(play)audio.play();}
  else if(play){selectTrack(current,false);loadAudio(current).then(function(){audio.currentTime=current.sentences[i].start+0.01;audio.play();});}
}
function updateUI(){
  var play=document.getElementById('ab-play');
  if(!loading)play.textContent=audio.paused?'▶ 재생':'❚❚ 일시정지';
  document.getElementById('ab-player').classList.toggle('ab-paused',audio.paused);
  if(!audio.paused)setFinal(false);else if(current&&audio.currentTime<0.05)setFinal(true);
  var dur=audio.duration||(current?current.duration_seconds:0);
  document.getElementById('ab-time-cur').textContent=fmt(audio.currentTime);
  document.getElementById('ab-time-dur').textContent=fmtDur(current?current.duration_seconds:0);
  var sent=current&&activeIndex>=0?current.sentences[activeIndex]:null;
  var pct=sent?Math.max(0,Math.min(100,(audio.currentTime-sent.start)/Math.max(.1,sent.end-sent.start)*100)):0;
  document.getElementById('ab-underline-fill').style.width=pct+'%';
  document.getElementById('ab-progress').value=dur?Math.round(audio.currentTime/dur*1000):0;
}
document.getElementById('ab-play').onclick=function(){
  if(!audio.src){selectTrack(current,true);return;}
  if(audio.paused)audio.play();else audio.pause();
};
document.getElementById('ab-prev').onclick=function(){seekSentence(activeIndex-1,!audio.paused);};
document.getElementById('ab-next').onclick=function(){seekSentence(activeIndex+1,!audio.paused);};
document.getElementById('ab-speeds').addEventListener('click',function(e){var b=e.target.closest('button[data-speed]');if(!b)return;speed=parseFloat(b.dataset.speed);audio.playbackRate=speed;document.querySelectorAll('#ab-speeds button').forEach(function(x){x.setAttribute('aria-pressed',x===b?'true':'false');});restartScene();});
document.getElementById('ab-progress').onchange=function(){restartScene();};
document.getElementById('ab-progress').oninput=function(e){
  var dur=audio.duration||current.duration_seconds;
  if(audio.src)audio.currentTime=dur*e.target.value/1000;
};
audio.addEventListener('timeupdate',function(){
  var t=audio.currentTime,idx=0;
  current.sentences.forEach(function(s,i){if(t>=s.start)idx=i;});
  if(idx!==activeIndex)setActive(idx);
  if(current&&(current.id==='score-evidence-vim'||current.id==='purpose-before-task'||current.id==='jev-probability-judgment')&&activeIndex>=0){
    var sent=current.sentences[activeIndex],si=sceneIndexFor(sent,t);
    var vis=document.getElementById('ab-visual'),cur=vis.querySelector('.subscene.on');
    var curSi=cur?parseInt(cur.dataset.scene,10):-1;
    if(curSi!==si){
      vis.querySelectorAll('.subscene').forEach(function(x,j){x.classList.toggle('on',j===si);});
      var sc=sent.visual.scenes&&sent.visual.scenes[si];
      document.getElementById('ab-count').innerHTML='지금 <strong>'+(activeIndex+1)+' / '+current.sentences.length+' 문장</strong> · '+esc(sent.visual.title)+(sent.visual.scenes&&sent.visual.scenes.length>1?' · 장면 '+(si+1)+'/'+sent.visual.scenes.length+' '+esc(sc.title):'');
    }
  }
  updateUI();
});
audio.addEventListener('play',updateUI);
audio.addEventListener('pause',updateUI);
audio.addEventListener('ended',function(){audio.pause();setFinal(true);updateUI();});
function trackFromHash(){
  var id=decodeURIComponent((location.hash||'').replace(/^#/,''));
  return TRACKS.filter(function(t){return t.id===id;})[0]||null;
}
function showList(){
  audio.pause();updateUI();
  var pt=document.querySelector('.dynamic-title');if(pt)pt.style.display='';
  document.getElementById('ab-player').hidden=true;
  document.getElementById('ab-list-view').hidden=false;
}
function showDetail(t){
  var pt=document.querySelector('.dynamic-title');if(pt)pt.style.display='none';
  document.getElementById('ab-list-view').hidden=true;
  document.getElementById('ab-player').hidden=false;
  if(!current||current.id!==t.id||!audio.src)selectTrack(t,false);
  else updateUI();
  window.scrollTo(0,0);
}
function route(){
  var t=trackFromHash();
  if(t)showDetail(t);else showList();
}
document.getElementById('ab-back').onclick=function(e){
  e.preventDefault();
  history.pushState(null,'',location.pathname);
  showList();
};
renderList('전체');
route();
window.addEventListener('hashchange',route);
})();
</script>
