下面交付完整可运行项目：单文件 `index.html`（Three.js 渲染 + 全部程序化贴图/模型/音效，无任何外部素材）。保存后直接用浏览器打开即可。

> 说明：我无法在当前对话环境里实际启动浏览器做运行验证，因此代码是按“一次成型、零占位”的标准编写的，但**未经实机测试**；文末给出了完整的自测清单，若遇到报错请把控制台信息发回。

## 完整源码（保存为 `index.html`）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>战术行动 TACTICAL OPS — 浏览器战术射击</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;overflow:hidden;background:#0b0d10;color:#e8e6e0;font-family:"Segoe UI","Microsoft YaHei","PingFang SC",sans-serif;user-select:none;-webkit-user-select:none}
#gl{position:fixed;inset:0;width:100%;height:100%;display:block}
.hud{position:fixed;pointer-events:none;z-index:5;text-shadow:0 1px 3px #000}
.scr{position:fixed;inset:0;z-index:20;display:flex;align-items:center;justify-content:center;background:rgba(8,10,13,.82);overflow:auto}
#top{top:8px;left:50%;transform:translateX(-50%);display:flex;align-items:flex-start;gap:10px}
.sc{min-width:74px;padding:4px 10px 6px;text-align:center;font-size:30px;font-weight:800;border-radius:4px;background:rgba(10,12,15,.6)}
.sc.t{color:#e9a13b;border-bottom:3px solid #e9a13b}.sc.ct{color:#6fb0e8;border-bottom:3px solid #6fb0e8}
.al{font-size:10px;letter-spacing:2px;margin-top:1px;opacity:.9}
#tm{min-width:96px;text-align:center;padding:5px 10px;background:rgba(10,12,15,.6);border-radius:4px}
#timer{font-size:26px;font-weight:700;font-variant-numeric:tabular-nums}
#rno{font-size:11px;opacity:.75}
#rb{top:10px;left:10px}
#radar{display:block;border-radius:6px;border:2px solid rgba(255,255,255,.18);background:rgba(8,10,12,.5)}
#zone{margin-top:4px;font-size:13px;font-weight:600;padding-left:4px}
#money{margin-top:2px;font-size:20px;font-weight:700;color:#8fd16a;padding-left:4px}
#gear{font-size:12px;padding-left:4px;opacity:.9}
#feed{top:10px;right:10px;text-align:right;font-size:13px}
#feed div{margin-bottom:3px;padding:3px 8px;background:rgba(10,12,15,.62);border-radius:3px;display:inline-block;clear:both;float:right}
#feed .t{color:#e9a13b}#feed .ct{color:#6fb0e8}#feed .w{color:#ddd;margin:0 6px;font-size:12px}#feed .hs{color:#ff5a4a}
#bl{left:14px;bottom:12px;display:flex;gap:16px;align-items:flex-end}
.big{font-size:44px;font-weight:800;line-height:1;font-variant-numeric:tabular-nums}
.lab{font-size:11px;opacity:.75;letter-spacing:2px}
#br{right:14px;bottom:12px;text-align:right}
#wname{font-size:14px;opacity:.9}
#am{font-size:44px;font-weight:800;line-height:1;font-variant-numeric:tabular-nums}
#ar2{font-size:20px;opacity:.8}
#slots{font-size:12px;margin-top:4px;line-height:1.5}
#slots span{margin-left:8px;opacity:.55}#slots span.on{opacity:1;color:#ffd27a}
#cross{left:50%;top:50%;--g:5px}
#cross i{position:absolute;background:#3dff6a;box-shadow:0 0 1px #000}
#cross i:nth-child(1){left:-1px;top:calc(-9px - var(--g));width:2px;height:9px}
#cross i:nth-child(2){left:-1px;top:var(--g);width:2px;height:9px}
#cross i:nth-child(3){top:-1px;left:calc(-9px - var(--g));width:9px;height:2px}
#cross i:nth-child(4){top:-1px;left:var(--g);width:9px;height:2px}
#cross b{position:absolute;left:-1px;top:-1px;width:2px;height:2px;background:#3dff6a}
#hitm{left:50%;top:50%;width:26px;height:26px;margin:-13px 0 0 -13px;opacity:0;background:
 linear-gradient(45deg,transparent 46%,#fff 46%,#fff 54%,transparent 54%),linear-gradient(-45deg,transparent 46%,#fff 46%,#fff 54%,transparent 54%)}
#scope{inset:0;display:none;background:radial-gradient(circle at 50% 50%,transparent 0,transparent 33vh,rgba(0,0,0,.96) 33.6vh)}
#scope:before,#scope:after{content:"";position:absolute;background:#000}
#scope:before{left:0;right:0;top:50%;height:1.5px}#scope:after{top:0;bottom:0;left:50%;width:1.5px}
#flash{inset:0;background:#fff;opacity:0}
#hurt{inset:0;opacity:0;background:radial-gradient(circle at 50% 50%,transparent 45%,rgba(190,10,0,.75) 100%)}
#dmg{left:50%;top:50%;width:0;height:0}
#dmg i{position:absolute;left:-90px;top:-150px;width:180px;height:34px;border-top:5px solid rgba(255,40,20,.9);border-radius:50%/100% 100% 0 0;transform-origin:90px 150px}
#msg{left:0;right:0;top:19%;text-align:center;opacity:0;transition:opacity .25s}
#msg1{font-size:34px;font-weight:800;letter-spacing:3px}#msg2{font-size:16px;margin-top:6px;opacity:.9}
#bar{left:50%;bottom:22%;width:280px;margin-left:-140px;display:none;text-align:center}
#barl{font-size:13px;margin-bottom:4px}
#barw{height:9px;background:rgba(0,0,0,.6);border:1px solid rgba(255,255,255,.35);border-radius:2px}
#barf{height:100%;width:0;background:#ffd27a}
#hint{left:0;right:0;bottom:13%;text-align:center;font-size:15px}
#spec{left:0;right:0;bottom:6%;text-align:center;font-size:15px;display:none}
#score{left:50%;top:50%;transform:translate(-50%,-50%);display:none;gap:14px;background:rgba(8,10,13,.88);padding:16px;border-radius:6px}
.sbT{min-width:360px}.sbh{display:flex;justify-content:space-between;font-size:18px;font-weight:800;padding:4px 8px}
.sbT.t0 .sbh{background:#8a5a17}.sbT.t1 .sbh{background:#23507a}
.sbT table{width:100%;border-collapse:collapse;font-size:13px}
.sbT th,.sbT td{padding:4px 8px;text-align:left;border-bottom:1px solid rgba(255,255,255,.08)}
.sbT tr.me td{color:#ffe08a}.sbT tr.dead td{opacity:.45}
#fps{left:6px;bottom:2px;font-size:10px;opacity:.5}
#click{inset:0;display:none;align-items:center;justify-content:center;font-size:20px;background:rgba(0,0,0,.35);pointer-events:none}
#click div{background:rgba(0,0,0,.7);padding:12px 26px;border-radius:4px}
.mw{width:min(1180px,96vw);padding:18px 22px}
.mt h1{font-size:38px;letter-spacing:4px;font-weight:900}#menu h1 span{color:#e9a13b;font-size:20px;letter-spacing:6px;margin-left:8px}
.mt p{opacity:.75;margin:4px 0 14px;font-size:13px}
.cols{display:flex;gap:18px;flex-wrap:wrap}
.col{flex:1;min-width:270px;background:rgba(20,24,30,.85);border:1px solid rgba(255,255,255,.08);border-radius:6px;padding:14px}
.col h3{font-size:14px;color:#e9a13b;letter-spacing:2px;margin:4px 0 8px}
label{display:flex;justify-content:space-between;align-items:center;font-size:13px;margin:7px 0;gap:10px}
select,input[type=range]{background:#11151b;color:#eee;border:1px solid #39424e;border-radius:3px;padding:4px 6px;font-size:13px}
input[type=range]{padding:0;width:150px}
.btn{pointer-events:auto;cursor:pointer;background:#2a3340;color:#eee;border:1px solid #4a5666;border-radius:4px;padding:8px 16px;font-size:14px}
.btn:hover{background:#3a4758}.btn.big{width:100%;margin-top:12px;padding:13px;font-size:18px;font-weight:800;background:#a86a14;border-color:#e9a13b;letter-spacing:4px}
.btn.big:hover{background:#c8811c}
.mcard{display:flex;gap:10px;padding:8px;margin-bottom:8px;border:2px solid transparent;border-radius:5px;background:#11151b;cursor:pointer}
.mcard:hover{border-color:#4a5666}.mcard.sel{border-color:#e9a13b}
.mcard img{width:132px;height:116px;object-fit:contain;background:#0a0c0f;border-radius:3px}
.mcard b{font-size:15px}.mcard p{font-size:12px;opacity:.75;margin-top:4px;line-height:1.5}
.keys{font-size:12.5px;line-height:1.85;opacity:.92}
.keys kbd{background:#2a3340;border:1px solid #4a5666;border-radius:3px;padding:0 5px;font-family:inherit;font-size:12px}
#buy .bw{width:min(900px,96vw);background:rgba(14,17,22,.95);border:1px solid #4a5666;border-radius:6px;padding:16px}
#buy h2{font-size:20px;margin-bottom:4px}#buy .sub{font-size:12px;opacity:.75;margin-bottom:10px}
.bcat{font-size:13px;color:#e9a13b;margin:10px 0 5px;letter-spacing:2px}
.bitems{display:flex;flex-wrap:wrap;gap:7px}
.bitem{pointer-events:auto;cursor:pointer;min-width:150px;background:#1b222b;border:1px solid #39424e;border-radius:4px;padding:7px 10px;font-size:13px}
.bitem:hover{border-color:#e9a13b}.bitem.no{opacity:.35}.bitem.own{border-color:#8fd16a}
.bitem b{display:block;font-size:14px}.bitem i{font-style:normal;color:#8fd16a}
.bitem kbd{float:right;background:#2a3340;border-radius:3px;padding:0 5px;font-size:11px}
#end .ew{width:min(760px,94vw);background:rgba(14,17,22,.95);border:1px solid #4a5666;border-radius:6px;padding:20px;text-align:center}
#end h1{font-size:40px;letter-spacing:6px;margin-bottom:6px}
#end .es{font-size:22px;margin-bottom:14px}
#end table{width:100%;border-collapse:collapse;font-size:13px;margin-bottom:14px}
#end th,#end td{padding:4px 8px;border-bottom:1px solid rgba(255,255,255,.08);text-align:left}
#loading{background:#0b0d10;font-size:16px;z-index:50}
#loadmsg{text-align:center;line-height:1.8;padding:20px}
</style>
</head>
<body>
<canvas id="gl"></canvas>

<div id="hud" class="hud" style="display:none">
 <div id="top"><div class="sc t"><span id="sT">0</span><div id="aT" class="al"></div></div><div id="tm"><div id="timer">1:55</div><div id="rno">第 1 回合</div></div><div class="sc ct"><span id="sCT">0</span><div id="aCT" class="al"></div></div></div>
 <div id="rb"><canvas id="radar" width="210" height="210"></canvas><div id="zone"></div><div id="money">$800</div><div id="gear"></div></div>
 <div id="feed"></div>
 <div id="bl"><div><div class="big" id="hp">100</div><div class="lab">生命</div></div><div><div class="big" id="ar">0</div><div class="lab" id="arl">护甲</div></div></div>
 <div id="br"><div id="wname"></div><div><span id="am">30</span><span id="ar2"> / 90</span></div><div id="slots"></div></div>
 <div id="cross"><i></i><i></i><i></i><i></i><b></b></div>
 <div id="hitm"></div>
 <div id="scope"></div><div id="flash"></div><div id="hurt"></div><div id="dmg"></div>
 <div id="msg"><div id="msg1"></div><div id="msg2"></div></div>
 <div id="bar"><div id="barl"></div><div id="barw"><div id="barf"></div></div></div>
 <div id="hint"></div><div id="spec"></div>
 <div id="score"></div><div id="fps"></div>
 <div id="click" class="hud"><div>点击画面继续</div></div>
</div>

<div id="menu" class="scr">
 <div class="mw">
  <div class="mt"><h1>战术行动<span>TACTICAL OPS</span></h1><p>浏览器第一人称战术射击 · 经典爆破模式 · 3 张地图 · 团队经济 · 智能 Bot</p></div>
  <div class="cols">
   <div class="col"><h3>地图</h3><div id="maps"></div></div>
   <div class="col"><h3>对局设置</h3>
    <label>阵营<select id="oTeam"><option value="2">随机</option><option value="0">恐怖分子 (T)</option><option value="1">反恐精英 (CT)</option></select></label>
    <label>每队人数<select id="oBots"><option>1</option><option>2</option><option>3</option><option>4</option><option selected>5</option></select></label>
    <label>Bot 难度<select id="oSkill"><option value="0">新手</option><option value="1" selected>普通</option><option value="2">困难</option><option value="3">专家</option></select></label>
    <label>赛制<select id="oNeed"><option value="4">先赢 4 回合（快速）</option><option value="7" selected>先赢 7 回合（标准）</option><option value="10">先赢 10 回合（长局）</option></select></label>
    <h3 style="margin-top:14px">设置</h3>
    <label>鼠标灵敏度<input type="range" id="oSens" min="0.3" max="5" step="0.1"></label>
    <label>音量<input type="range" id="oVol" min="0" max="1" step="0.05"></label>
    <label>画质<select id="oQ"><option value="0">低</option><option value="1">中</option><option value="2">高</option></select></label>
    <label>语音播报<input type="checkbox" id="oVoice" checked></label>
    <button id="bStart" class="btn big">开始对局</button>
   </div>
   <div class="col"><h3>操作</h3><div class="keys">
    <kbd>W A S D</kbd> 移动　<kbd>空格</kbd> 跳跃　<kbd>Ctrl</kbd>/<kbd>C</kbd> 下蹲<br>
    <kbd>Shift</kbd> 静步　<kbd>鼠标左键</kbd> 开火　<kbd>右键</kbd> 开镜/重刀<br>
    <kbd>R</kbd> 换弹　<kbd>1</kbd>主武器 <kbd>2</kbd>手枪 <kbd>3</kbd>匕首 <kbd>4</kbd>投掷物 <kbd>5</kbd>C4<br>
    <kbd>Q</kbd> 上一把　<kbd>滚轮</kbd> 切枪　<kbd>G</kbd> 丢枪　<kbd>E</kbd> 拾取/下包/拆包<br>
    <kbd>B</kbd> 购买菜单（购买区内）　<kbd>Tab</kbd> 计分板　<kbd>M</kbd> 雷达缩放<br>
    <kbd>Esc</kbd> 暂停　<kbd>P</kbd> 暂停<br>
    <span style="opacity:.7">提示：Ctrl+W 会关闭浏览器标签页，建议用 <kbd>C</kbd> 下蹲。</span>
   </div></div>
  </div>
 </div>
</div>

<div id="pause" class="scr" style="display:none"><div class="ew" style="width:420px;background:rgba(14,17,22,.96);border:1px solid #4a5666;border-radius:6px;padding:20px;text-align:center">
 <h2 style="margin-bottom:14px;letter-spacing:4px">已暂停</h2>
 <label>鼠标灵敏度<input type="range" id="pSens" min="0.3" max="5" step="0.1"></label>
 <label>音量<input type="range" id="pVol" min="0" max="1" step="0.05"></label>
 <button class="btn big" id="bResume">继续</button>
 <button class="btn" id="bRestart" style="width:100%;margin-top:8px">重新开始</button>
 <button class="btn" id="bQuit" style="width:100%;margin-top:8px">返回主菜单</button>
</div></div>
<div id="buy" class="scr" style="display:none"></div>
<div id="end" class="scr" style="display:none"></div>
<div id="loading" class="scr"><div id="loadmsg">正在加载…</div></div>

<script>
(function(){var urls=['https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js','https://unpkg.com/three@0.128.0/build/three.min.js','https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js'],i=0;
function next(){if(window.THREE){window.__boot&&window.__boot();return;}if(i>=urls.length){document.getElementById('loadmsg').innerHTML='无法加载 Three.js（需要联网）。<br>请检查网络后刷新，或把 three.min.js (r128) 下载到本地并修改脚本地址。';return;}var s=document.createElement('script');s.src=urls[i++];s.onload=next;s.onerror=next;document.head.appendChild(s);}
next();})();
</script>

<script>
'use strict';
/* =====================================================================
   战术行动 TACTICAL OPS — 单文件浏览器战术 FPS
   渲染: Three.js r128；贴图/模型/音效全部程序化生成
   ===================================================================== */
const $=id=>document.getElementById(id);
const TAU=Math.PI*2,DEG=Math.PI/180;
const clamp=(v,a,b)=>v<a?a:v>b?b:v,lerp=(a,b,t)=>a+(b-a)*t,smooth=t=>{t=clamp(t,0,1);return t*t*(3-2*t);};
const rnd=(a=1,b)=>b===undefined?Math.random()*a:a+Math.random()*(b-a),rndi=(a,b)=>Math.floor(rnd(a,b+1)),pick=a=>a[Math.floor(Math.random()*a.length)];
const angd=(a,b)=>{let d=(b-a)%TAU;if(d>Math.PI)d-=TAU;else if(d<-Math.PI)d+=TAU;return d;};
const hash2=(x,y)=>{let h=(x*374761393+y*668265263)|0;h=Math.imul(h^(h>>>13),1274126177);return((h^(h>>>16))>>>0)/4294967296;};
const shuffle=a=>{for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));const t=a[i];a[i]=a[j];a[j]=t;}return a;};
const C=hex=>new THREE.Color(hex).convertSRGBToLinear();
const V3=(x,y,z)=>new THREE.Vector3(x,y,z);
const TNAME=['恐怖分子','反恐精英'];
const R_BODY=0.3,H_STAND=1.8,H_CROUCH=1.25,STEP_H=0.45,GRAV=20,JUMP_V=7.0,THROW_V=17,NADE_G=14;

/* ---------- 1. 音频（WebAudio 合成） ---------- */
const Snd={
 ctx:null,master:null,lp:null,nb:null,vol:0.7,ambNode:null,
 init(){if(this.ctx){if(this.ctx.state==='suspended')this.ctx.resume();return;}const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return;
  try{const c=this.ctx=new AC();this.master=c.createGain();this.master.gain.value=this.vol;this.lp=c.createBiquadFilter();this.lp.type='lowpass';this.lp.frequency.value=20000;
   const comp=c.createDynamicsCompressor();comp.threshold.value=-14;comp.ratio.value=6;this.master.connect(this.lp);this.lp.connect(comp);comp.connect(c.destination);
   const n=c.sampleRate*2,b=c.createBuffer(1,n,c.sampleRate),d=b.getChannelData(0);for(let i=0;i<n;i++)d[i]=Math.random()*2-1;this.nb=b;}catch(e){this.ctx=null;}},
 setVol(v){this.vol=v;if(this.master)this.master.gain.value=v;},
 tone(f,dur,o){const c=this.ctx;if(!c)return;const t=c.currentTime+(o.delay||0),os=c.createOscillator(),g=c.createGain();os.type=o.type||'sine';os.frequency.setValueAtTime(f,t);if(o.f2)os.frequency.exponentialRampToValueAtTime(Math.max(1,o.f2),t+dur);
  const a=o.attack||0.003,v=o.gain||0.2;g.gain.setValueAtTime(0.0001,t);g.gain.linearRampToValueAtTime(v,t+a);g.gain.exponentialRampToValueAtTime(0.0001,t+dur);os.connect(g);g.connect(o.dest||this.master);os.start(t);os.stop(t+dur+0.03);},
 noise(dur,o){const c=this.ctx;if(!c)return;const t=c.currentTime+(o.delay||0),s=c.createBufferSource();s.buffer=this.nb;s.loop=true;const f=c.createBiquadFilter();f.type=o.type||'bandpass';f.frequency.setValueAtTime(o.freq||1000,t);if(o.f2)f.frequency.exponentialRampToValueAtTime(o.f2,t+dur);f.Q.value=o.q||0.8;
  const g=c.createGain(),a=o.attack||0.002,v=o.gain||0.2;g.gain.setValueAtTime(0.0001,t);g.gain.linearRampToValueAtTime(v,t+a);g.gain.exponentialRampToValueAtTime(0.0001,t+dur);s.connect(f);f.connect(g);g.connect(o.dest||this.master);s.start(t,Math.random()*1.5);s.stop(t+dur+0.03);},
 at(x,y,z,vol,maxD,occl){const c=this.ctx;if(!c)return null;const L=G.lis,dx=x-L.x,dy=y-L.y,dz=z-L.z,d=Math.hypot(dx,dy,dz);maxD=maxD||90;if(d>maxD)return null;
  let g=vol/(1+Math.pow(d/10,1.5));if(occl)g*=0.55;if(g<0.004)return null;const gn=c.createGain();gn.gain.value=g;let node=gn;
  if(c.createStereoPanner){const p=c.createStereoPanner();p.pan.value=clamp((dx*Math.cos(L.yaw)-dz*Math.sin(L.yaw))/Math.max(d,0.5),-1,1)*0.85;gn.connect(p);node=p;}
  const f=c.createBiquadFilter();f.type='lowpass';f.frequency.value=occl?900:clamp(15000-d*130,2200,15000);node.connect(f);f.connect(this.master);return gn;},
 gun(def,x,y,z,own,occl){const d=own?this.master:this.at(x,y,z,1,120,occl);if(!d)return;const s=def.snd,g=own?0.5:1;this.noise(s.dur,{freq:s.crack,q:0.6,gain:s.g*g,dest:d});this.noise(0.035,{type:'highpass',freq:4500,gain:s.g*0.7*g,dest:d});this.tone(s.body,s.dur*1.3,{type:'triangle',f2:s.body*0.4,gain:s.g*g,dest:d});this.noise(s.tail,{type:'lowpass',freq:1100,gain:s.g*0.35*g,attack:0.03,dest:d});},
 step(a){const own=a===viewActor(),d=own?this.master:this.at(a.x,a.y,a.z,0.9);if(!d)return;this.noise(0.07,{type:'lowpass',freq:rnd(380,620),gain:own?0.1:0.3,dest:d});this.tone(rnd(70,95),0.05,{gain:own?0.05:0.14,dest:d});},
 click(a){const d=this.at(a.x,a.y+1.2,a.z,0.8);if(d)this.noise(0.03,{freq:2600,q:3,gain:0.25,dest:d});},
 reload(a){const d=a===viewActor()?this.master:this.at(a.x,a.y+1.2,a.z,0.9);if(!d)return;this.noise(0.05,{freq:1800,q:2,gain:0.3,dest:d});this.noise(0.06,{freq:1200,q:2,gain:0.3,dest:d,delay:a.reloadDur*0.5});this.noise(0.08,{freq:2400,q:1.5,gain:0.3,dest:d,delay:a.reloadDur*0.8});},
 boom(x,y,z){const d=this.at(x,y,z,3,0,160);if(!d)return;this.noise(0.9,{type:'lowpass',freq:500,f2:60,gain:1,dest:d});this.tone(70,0.6,{f2:25,gain:0.9,dest:d});this.noise(0.15,{type:'highpass',freq:2000,gain:0.5,dest:d});},
 beep(x,y,z){const d=this.at(x,y,z,1.8,0,70);if(d)this.tone(1250,0.07,{type:'square',gain:0.12,dest:d});},
 ring(){if(!this.ctx)return;this.tone(3800,2.6,{gain:0.1,attack:0.05});this.lp.frequency.setValueAtTime(500,this.ctx.currentTime);this.lp.frequency.linearRampToValueAtTime(20000,this.ctx.currentTime+2.8);},
 ui(f){this.tone(f||880,0.06,{type:'square',gain:0.05});},
 buy(){this.tone(1320,0.05,{type:'triangle',gain:0.12});this.tone(1760,0.09,{type:'triangle',gain:0.12,delay:0.06});},
 hit(hs){this.noise(0.05,{freq:hs?2400:900,q:hs?4:1,gain:0.22});if(hs)this.tone(1900,0.08,{type:'triangle',f2:1300,gain:0.14});},
 hurt(){this.noise(0.12,{type:'lowpass',freq:300,gain:0.5});this.tone(110,0.12,{f2:70,gain:0.3});},
 sting(win){const n=win?[523,659,784,1047]:[392,330,262,196];for(let i=0;i<n.length;i++)this.tone(n[i],0.35,{type:'triangle',gain:0.14,delay:i*0.14});},
 go(){this.tone(660,0.1,{type:'square',gain:0.06});this.tone(880,0.16,{type:'square',gain:0.06,delay:0.12});},
 plant(){for(let i=0;i<3;i++)this.tone(900+i*220,0.06,{type:'square',gain:0.08,delay:i*0.09});},
 defuse(){this.noise(0.08,{freq:3000,q:3,gain:0.25});this.noise(0.05,{freq:1500,q:3,gain:0.25,delay:0.12});},
 whiz(){this.noise(0.09,{freq:rnd(2500,4000),f2:900,q:2,gain:0.16});},
 nadeBounce(x,y,z){const d=this.at(x,y,z,0.8);if(d)this.tone(rnd(1500,2100),0.04,{type:'triangle',gain:0.2,dest:d});},
 whoosh(x,y,z){const d=this.at(x,y,z,0.8);if(d)this.noise(0.18,{freq:700,f2:1600,q:1,gain:0.2,dest:d});},
 hiss(x,y,z){const d=this.at(x,y,z,1.2,0,60);if(d)this.noise(1.6,{type:'highpass',freq:3000,gain:0.25,attack:0.1,dest:d});},
 ignite(x,y,z){const d=this.at(x,y,z,1.2,0,60);if(d){this.noise(0.5,{type:'lowpass',freq:900,f2:200,gain:0.6,dest:d});this.noise(7,{freq:1400,q:0.5,gain:0.12,attack:0.4,dest:d});}},
 flashbang(x,y,z){const d=this.at(x,y,z,2.5,0,120);if(d){this.noise(0.25,{type:'highpass',freq:1500,gain:0.9,dest:d});this.tone(140,0.2,{f2:50,gain:0.6,dest:d});}},
 voice(t){if(!G.cfg.voice)return;try{const u=new SpeechSynthesisUtterance(t);u.lang='en-US';u.rate=1.05;u.volume=0.7;speechSynthesis.cancel();speechSynthesis.speak(u);}catch(e){}},
 amb(type){if(!this.ctx)return;if(this.ambNode){try{this.ambNode.stop();}catch(e){}this.ambNode=null;}const c=this.ctx,s=c.createBufferSource();s.buffer=this.nb;s.loop=true;const f=c.createBiquadFilter();f.type='lowpass';f.frequency.value=type==='wind2'?700:type==='wind'?420:260;const g=c.createGain();g.gain.value=type==='harbor'?0.05:0.07;
  const l=c.createOscillator(),lg=c.createGain();l.frequency.value=0.13;lg.gain.value=140;l.connect(lg);lg.connect(f.frequency);s.connect(f);f.connect(g);g.connect(this.master);s.start();l.start();this.ambNode=s;}
};

/* ---------- 2. 程序化贴图 ---------- */
function canvasTex(S,paint){const c=document.createElement('canvas');c.width=c.height=S;const g=c.getContext('2d');paint(g,S);const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.encoding=THREE.sRGBEncoding;t.anisotropy=4;return t;}
function speckle(g,S,n,amp,rmin,rmax){for(let i=0;i<n;i++){const x=rnd(S),y=rnd(S),r=rnd(rmin,rmax);g.fillStyle=rnd()<0.5?'rgba(0,0,0,'+rnd(amp)+')':'rgba(255,255,255,'+rnd(amp)+')';for(let ox=-S;ox<=S;ox+=S)for(let oy=-S;oy<=S;oy+=S){if(x+ox+r<0||x+ox-r>S||y+oy+r<0||y+oy-r>S)continue;g.beginPath();g.arc(x+ox,y+oy,r,0,TAU);g.fill();}}}
function grain(g,S,a){const id=g.getImageData(0,0,S,S),d=id.data;for(let i=0;i<d.length;i+=4){const n=(Math.random()-0.5)*a;d[i]+=n;d[i+1]+=n;d[i+2]+=n;}g.putImageData(id,0,0);}
function streaks(g,S,n,rgb,a){for(let i=0;i<n;i++){const x=rnd(S),w=rnd(3,14)*S/256,gr=g.createLinearGradient(0,0,0,S);gr.addColorStop(0,'rgba('+rgb+',0)');gr.addColorStop(rnd(0.3,0.7),'rgba('+rgb+','+rnd(a*0.4,a)+')');gr.addColorStop(1,'rgba('+rgb+',0)');g.fillStyle=gr;g.fillRect(x,0,w,S);}}
const K=S=>S/256;
const PAINT={
 sandWall(g,S){g.fillStyle='#c9b083';g.fillRect(0,0,S,S);speckle(g,S,70*K(S)*K(S),0.06,8*K(S),50*K(S));streaks(g,S,10,'60,42,20',0.09);g.strokeStyle='rgba(70,48,24,0.3)';g.lineWidth=1;for(let i=0;i<3;i++){let x=rnd(S),y=rnd(S*0.3);g.beginPath();g.moveTo(x,y);for(let k=0;k<5;k++){x+=rnd(-10,10)*K(S);y+=rnd(8,20)*K(S);g.lineTo(x,y);}g.stroke();}grain(g,S,18);},
 sandBrick(g,S){const r=8,c=4,bh=S/r,bw=S/c;g.fillStyle='#8f7a58';g.fillRect(0,0,S,S);for(let j=0;j<r;j++)for(let i=-1;i<c+1;i++){const o=(j%2)*bw/2,l=rnd(-14,14);g.fillStyle='rgb('+(198+l)+','+(172+l)+','+(126+l)+')';g.fillRect(i*bw+o+1.5*K(S),j*bh+1.5*K(S),bw-3*K(S),bh-3*K(S));}speckle(g,S,40*K(S)*K(S),0.06,3,16*K(S));grain(g,S,16);},
 sandGround(g,S){g.fillStyle='#bfa678';g.fillRect(0,0,S,S);speckle(g,S,110*K(S)*K(S),0.07,6*K(S),60*K(S));speckle(g,S,160*K(S)*K(S),0.18,0.6*K(S),1.8*K(S));grain(g,S,20);},
 cobble(g,S){g.fillStyle='#6f6656';g.fillRect(0,0,S,S);const n=6,cs=S/n;for(let j=0;j<n;j++)for(let i=0;i<n;i++){const l=rnd(-18,18);g.fillStyle='rgb('+(168+l)+','+(156+l)+','+(132+l)+')';g.fillRect(i*cs+2*K(S)+rnd(-2,2)*K(S),j*cs+2*K(S)+rnd(-2,2)*K(S),cs-4*K(S),cs-4*K(S));}speckle(g,S,60*K(S)*K(S),0.08,3,14*K(S));grain(g,S,18);},
 wood(g,S,dark){const n=6,pw=S/n;for(let i=0;i<n;i++){const l=rnd(-12,12),b=dark?0.55:1;g.fillStyle='rgb('+((126+l)*b|0)+','+((90+l)*b|0)+','+((52+l)*b|0)+')';g.fillRect(i*pw,0,pw,S);g.strokeStyle='rgba(50,30,12,0.25)';for(let k=0;k<5;k++){g.beginPath();const x=i*pw+rnd(pw);g.moveTo(x,0);g.bezierCurveTo(x+rnd(-4,4),S*0.3,x+rnd(-4,4),S*0.6,x+rnd(-3,3),S);g.stroke();}}g.fillStyle='rgba(30,18,8,0.55)';for(let i=0;i<n;i++)g.fillRect(i*pw,0,1.5*K(S),S);grain(g,S,14);},
 darkWood(g,S){PAINT.wood(g,S,true);},
 crate(g,S){PAINT.wood(g,S);g.strokeStyle='#4a3219';g.lineWidth=S*0.07;g.strokeRect(S*0.035,S*0.035,S*0.93,S*0.93);g.lineWidth=S*0.055;g.beginPath();g.moveTo(S*0.06,S*0.06);g.lineTo(S*0.94,S*0.94);g.stroke();g.fillStyle='rgba(30,20,10,0.5)';const q=[[0.06,0.06],[0.94,0.06],[0.06,0.94],[0.94,0.94]];for(const p of q){g.beginPath();g.arc(p[0]*S,p[1]*S,S*0.012,0,TAU);g.fill();}g.fillStyle='rgba(20,14,8,0.55)';g.font='bold '+(S*0.11)+'px sans-serif';g.fillText('TAC-OPS',S*0.12,S*0.3);},
 metalCrate(g,S){g.fillStyle='#4d5a44';g.fillRect(0,0,S,S);g.fillStyle='rgba(0,0,0,0.25)';for(let i=0;i<6;i++)g.fillRect(S*0.1,S*(0.14+i*0.13),S*0.8,S*0.035);g.strokeStyle='#2c3527';g.lineWidth=S*0.05;g.strokeRect(S*0.025,S*0.025,S*0.95,S*0.95);g.fillStyle='rgba(220,220,200,0.5)';g.font='bold '+(S*0.09)+'px sans-serif';g.fillText('7.62 NATO',S*0.14,S*0.9);speckle(g,S,30,0.1,2,10*K(S));grain(g,S,14);},
 concrete(g,S){g.fillStyle='#8d8d88';g.fillRect(0,0,S,S);speckle(g,S,80*K(S)*K(S),0.07,6*K(S),50*K(S));streaks(g,S,8,'40,40,40',0.1);g.strokeStyle='rgba(40,40,40,0.35)';g.lineWidth=1.5*K(S);g.strokeRect(0,0,S,S);grain(g,S,20);},
 asphalt(g,S){g.fillStyle='#3d3f42';g.fillRect(0,0,S,S);speckle(g,S,300*K(S)*K(S),0.2,0.5*K(S),1.6*K(S));speckle(g,S,30,0.06,10,40*K(S));grain(g,S,18);},
 container(g,S){g.fillStyle='#c9c9c6';g.fillRect(0,0,S,S);const n=16,pw=S/n;for(let i=0;i<n;i++){const gr=g.createLinearGradient(i*pw,0,(i+1)*pw,0);gr.addColorStop(0,'rgba(0,0,0,0.28)');gr.addColorStop(0.5,'rgba(255,255,255,0.1)');gr.addColorStop(1,'rgba(0,0,0,0.28)');g.fillStyle=gr;g.fillRect(i*pw,0,pw,S);}streaks(g,S,10,'90,45,20',0.14);grain(g,S,12);},
 snow(g,S){g.fillStyle='#e4e9ee';g.fillRect(0,0,S,S);speckle(g,S,70*K(S)*K(S),0.05,10*K(S),70*K(S));speckle(g,S,120*K(S)*K(S),0.35,0.5*K(S),1.5*K(S));grain(g,S,8);},
 rock(g,S){g.fillStyle='#6e6a64';g.fillRect(0,0,S,S);for(let i=0;i<40;i++){const l=rnd(-30,30);g.fillStyle='rgba('+(120+l)+','+(114+l)+','+(106+l)+',0.8)';g.beginPath();const x=rnd(S),y=rnd(S),r=rnd(10,40)*K(S);for(let k=0;k<5;k++){const a=k/5*TAU,rr=r*rnd(0.6,1.1);g.lineTo(x+Math.cos(a)*rr,y+Math.sin(a)*rr);}g.fill();}grain(g,S,22);},
 redBrick(g,S){const r=10,c=5,bh=S/r,bw=S/c;g.fillStyle='#5a4a42';g.fillRect(0,0,S,S);for(let j=0;j<r;j++)for(let i=-1;i<c+1;i++){const o=(j%2)*bw/2,l=rnd(-16,16);g.fillStyle='rgb('+(150+l)+','+(72+l)+','+(56+l)+')';g.fillRect(i*bw+o+1.2*K(S),j*bh+1.2*K(S),bw-2.4*K(S),bh-2.4*K(S));}grain(g,S,16);},
 metalPlate(g,S){g.fillStyle='#5a6066';g.fillRect(0,0,S,S);g.strokeStyle='rgba(200,210,220,0.25)';g.lineWidth=2*K(S);for(let j=0;j<8;j++)for(let i=0;i<8;i++){const x=(i+0.5)*S/8,y=(j+0.5)*S/8;g.beginPath();g.moveTo(x-5*K(S),y-5*K(S));g.lineTo(x+5*K(S),y+5*K(S));g.stroke();}g.strokeStyle='rgba(0,0,0,0.5)';g.lineWidth=2*K(S);g.strokeRect(1,1,S-2,S-2);grain(g,S,14);},
 roofTile(g,S){g.fillStyle='#5a3a2c';g.fillRect(0,0,S,S);const r=6,cs=S/6;for(let j=0;j<r;j++)for(let i=-1;i<7;i++){const l=rnd(-12,12);g.fillStyle='rgb('+(150+l)+','+(84+l)+','+(60+l)+')';g.beginPath();g.arc(i*cs+(j%2)*cs/2+cs/2,j*S/r+cs/2,cs/2,0,Math.PI);g.fill();}grain(g,S,16);},
 tiles(g,S){const n=4,cs=S/n;for(let j=0;j<n;j++)for(let i=0;i<n;i++){const l=rnd(-8,8),b=(i+j)%2?150:118;g.fillStyle='rgb('+(b+l)+','+(b-6+l)+','+(b-18+l)+')';g.fillRect(i*cs,j*cs,cs,cs);}g.strokeStyle='rgba(40,36,30,0.6)';g.lineWidth=2*K(S);for(let i=0;i<=n;i++){g.beginPath();g.moveTo(i*cs,0);g.lineTo(i*cs,S);g.moveTo(0,i*cs);g.lineTo(S,i*cs);g.stroke();}speckle(g,S,30,0.08,3,20*K(S));grain(g,S,12);},
 plaster(g,S){g.fillStyle='#b9ad94';g.fillRect(0,0,S,S);speckle(g,S,60*K(S)*K(S),0.06,10*K(S),60*K(S));streaks(g,S,8,'50,40,25',0.1);grain(g,S,14);}
};
const TEXDEF={sandWall:[4,512],sandBrick:[3.2,512],sandGround:[5,512],cobble:[4,512],wood:[3,256],crate:[1,256],metalCrate:[1,256],concrete:[4,512],asphalt:[5,512],container:[2.6,256],snow:[6,512],rock:[5,512],redBrick:[3,512],metalPlate:[2,256],roofTile:[3,256],darkWood:[3,256],tiles:[3,256],plaster:[4,512]};
const MATS=Object.keys(TEXDEF);
const TEX={};
function buildTex(){for(const n of MATS){if(TEX[n])continue;const d=TEXDEF[n];const tex=canvasTex(d[1],PAINT[n]);TEX[n]={s:d[0],tex:tex,mat:new THREE.MeshLambertMaterial({map:tex,vertexColors:true,shadowSide:THREE.DoubleSide})};}}
let SMOKE_TEX,FLASH_TEX,HOLE_TEX;
function buildFxTex(){
 SMOKE_TEX=canvasTex(128,g=>{const S=128,gr=g.createRadialGradient(64,64,4,64,64,62);gr.addColorStop(0,'rgba(255,255,255,0.95)');gr.addColorStop(0.5,'rgba(255,255,255,0.6)');gr.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=gr;g.fillRect(0,0,S,S);speckle(g,S,40,0.12,6,22);});
 FLASH_TEX=canvasTex(64,g=>{const S=64;g.translate(32,32);for(let i=0;i<8;i++){g.rotate(TAU/8);const gr=g.createLinearGradient(0,0,30,0);gr.addColorStop(0,'rgba(255,240,180,1)');gr.addColorStop(1,'rgba(255,140,20,0)');g.fillStyle=gr;g.beginPath();g.moveTo(0,-4);g.lineTo(30,0);g.lineTo(0,4);g.fill();}const gr=g.createRadialGradient(0,0,0,0,0,14);gr.addColorStop(0,'rgba(255,255,230,1)');gr.addColorStop(1,'rgba(255,200,80,0)');g.fillStyle=gr;g.beginPath();g.arc(0,0,14,0,TAU);g.fill();});
 HOLE_TEX=canvasTex(32,g=>{const gr=g.createRadialGradient(16,16,1,16,16,15);gr.addColorStop(0,'rgba(8,6,4,0.95)');gr.addColorStop(0.4,'rgba(20,16,12,0.7)');gr.addColorStop(1,'rgba(30,24,18,0)');g.fillStyle=gr;g.fillRect(0,0,32,32);});
}

/* ---------- 3. 几何合并器 / 枪械与角色模型 ---------- */
class GB{
 constructor(){this.p=[];this.n=[];this.c=[];this.base=null;}
 add(geo,m,col){if(this.base)m=this.base.clone().multiply(m);const g=geo.index?geo.toNonIndexed():geo,p=g.attributes.position,n=g.attributes.normal,v=new THREE.Vector3(),nm=new THREE.Matrix3().getNormalMatrix(m),c=new THREE.Color(col).convertSRGBToLinear();
  for(let i=0;i<p.count;i++){v.fromBufferAttribute(p,i).applyMatrix4(m);this.p.push(v.x,v.y,v.z);v.fromBufferAttribute(n,i).applyMatrix3(nm).normalize();this.n.push(v.x,v.y,v.z);this.c.push(c.r,c.g,c.b);}
  if(g!==geo)g.dispose();geo.dispose();return this;}
 _m(x,y,z,rx,ry,rz,sx,sy,sz){return new THREE.Matrix4().compose(new THREE.Vector3(x,y,z),new THREE.Quaternion().setFromEuler(new THREE.Euler(rx||0,ry||0,rz||0)),new THREE.Vector3(sx||1,sy||1,sz||1));}
 box(w,h,d,x,y,z,col,rx,ry,rz){return this.add(new THREE.BoxGeometry(w,h,d),this._m(x,y,z,rx,ry,rz),col);}
 cyl(r1,r2,h,x,y,z,col,rx,ry,rz,seg){return this.add(new THREE.CylinderGeometry(r1,r2,h,seg||10),this._m(x,y,z,rx,ry,rz),col);}
 sph(r,x,y,z,col,sx,sy,sz){return this.add(new THREE.SphereGeometry(r,12,9),this._m(x,y,z,0,0,0,sx,sy,sz),col);}
 build(){const g=new THREE.BufferGeometry();g.setAttribute('position',new THREE.Float32BufferAttribute(this.p,3));g.setAttribute('normal',new THREE.Float32BufferAttribute(this.n,3));g.setAttribute('color',new THREE.Float32BufferAttribute(this.c,3));g.computeBoundingSphere();return g;}
}
const MAT={metal:null,poly:null,char:null,prop:null};
function buildMats(){MAT.metal=new THREE.MeshPhongMaterial({vertexColors:true,shininess:55,specular:0x555555});MAT.poly=new THREE.MeshLambertMaterial({vertexColors:true});MAT.char=new THREE.MeshLambertMaterial({vertexColors:true});MAT.prop=new THREE.MeshLambertMaterial({vertexColors:true});}
const GM=0x2a2c2f,GM2=0x44474b,GM3=0x7a7d82,WD=0x7b4a25,WD2=0x5a3417,PL=0x1b1c1e,PL2=0x2c2e31,TN=0x8b7b58,GRN=0x3d4a35,HP=Math.PI/2;
const GUNPOS={};
function gunGeo(id){if(GUNPOS[id])return GUNPOS[id];const m=new GB(),p=new GB(),mg=new GB(),b=new GB();let mz=[0,0.03,-0.3],ej=[0.03,0.05,-0.05],rh=[0,-0.07,0.06],lh=[0,-0.01,-0.27],base=[0.15,-0.165,-0.3],bt=0.05;
 switch(id){
  case 'ak':m.box(0.042,0.062,0.27,0,0.03,-0.045,GM);m.box(0.036,0.018,0.25,0,0.07,-0.045,GM2);m.cyl(0.0095,0.0095,0.36,0,0.036,-0.36,GM,HP);m.cyl(0.008,0.008,0.2,0,0.06,-0.28,GM2,HP);m.box(0.012,0.03,0.012,0,0.058,-0.52,GM);m.box(0.02,0.012,0.02,0,0.04,-0.515,GM);m.box(0.03,0.014,0.04,0,0.082,0.03,GM);m.cyl(0.007,0.007,0.05,0,0.036,-0.56,GM2,HP);
   p.box(0.046,0.05,0.2,0,0.028,-0.25,WD);p.box(0.04,0.022,0.17,0,0.066,-0.25,WD2);p.box(0.034,0.1,0.042,0,-0.06,0.055,WD2,0.3);p.box(0.038,0.055,0.22,0,0.012,0.2,WD);p.box(0.04,0.085,0.03,0,0,0.315,WD2);
   mg.box(0.03,0.17,0.06,0,-0.09,-0.085,GM2,-0.28);b.box(0.014,0.014,0.05,0.027,0.045,-0.06,GM3);mz=[0,0.036,-0.59];break;
  case 'm4':m.box(0.044,0.07,0.22,0,0.03,-0.02,GM);m.box(0.03,0.02,0.2,0,0.076,-0.02,GM2);m.cyl(0.009,0.009,0.3,0,0.04,-0.28,GM,HP);m.box(0.05,0.052,0.2,0,0.038,-0.25,GM2);m.cyl(0.011,0.011,0.05,0,0.04,-0.455,GM,HP);m.box(0.012,0.035,0.014,0,0.075,-0.4,GM);m.box(0.03,0.03,0.03,0,0.09,0.05,GM2);
   p.box(0.032,0.1,0.04,0,-0.06,0.05,PL,0.3);p.box(0.036,0.05,0.18,0,0.03,0.19,PL);p.box(0.04,0.1,0.05,0,0.005,0.29,PL);mg.box(0.028,0.15,0.055,0,-0.085,-0.06,GM2,-0.12);b.box(0.012,0.014,0.04,0.027,0.05,-0.03,GM3);mz=[0,0.04,-0.48];break;
  case 'awp':p.box(0.05,0.07,0.36,0,0.02,-0.05,GRN);m.cyl(0.011,0.012,0.5,0,0.045,-0.5,GM,HP);m.cyl(0.016,0.016,0.04,0,0.045,-0.76,GM,HP);m.cyl(0.02,0.02,0.2,0,0.095,-0.05,GM,HP);m.cyl(0.026,0.026,0.06,0,0.095,-0.17,GM,HP);m.cyl(0.024,0.024,0.05,0,0.095,0.07,GM,HP);m.box(0.014,0.03,0.02,0,0.068,-0.1,GM);m.box(0.014,0.03,0.02,0,0.068,0.02,GM);
   p.box(0.045,0.06,0.24,0,0,0.25,GRN);p.box(0.04,0.1,0.04,0,-0.01,0.38,GRN);p.box(0.036,0.09,0.04,0,-0.055,0.06,PL,0.3);p.box(0.04,0.045,0.16,0,0,-0.3,GRN);mg.box(0.03,0.07,0.07,0,-0.04,-0.07,GM2);b.box(0.03,0.014,0.02,0.035,0.06,0,GM3);mz=[0,0.045,-0.79];bt=0.07;break;
  case 'ssg':p.box(0.042,0.06,0.34,0,0.02,-0.05,PL2);m.cyl(0.009,0.01,0.46,0,0.04,-0.46,GM,HP);m.cyl(0.017,0.017,0.16,0,0.085,-0.04,GM,HP);m.cyl(0.022,0.022,0.05,0,0.085,-0.14,GM,HP);m.box(0.012,0.028,0.018,0,0.062,-0.08,GM);m.box(0.012,0.028,0.018,0,0.062,0.02,GM);
   p.box(0.04,0.055,0.22,0,0,0.24,PL);p.box(0.036,0.095,0.035,0,-0.01,0.36,PL);p.box(0.034,0.085,0.038,0,-0.055,0.06,PL,0.3);mg.box(0.028,0.06,0.06,0,-0.04,-0.07,GM2);b.box(0.03,0.012,0.018,0.032,0.055,0,GM3);mz=[0,0.04,-0.7];bt=0.07;break;
  case 'mp5':m.box(0.04,0.06,0.24,0,0.03,-0.03,GM);m.cyl(0.009,0.009,0.14,0,0.04,-0.22,GM,HP);p.box(0.044,0.045,0.13,0,0.025,-0.2,PL);m.box(0.012,0.02,0.012,0,0.066,-0.27,GM);m.box(0.02,0.014,0.03,0,0.068,0.05,GM);
   p.box(0.032,0.095,0.038,0,-0.055,0.05,PL,0.3);p.box(0.03,0.03,0.2,0,0.035,0.17,PL);p.box(0.034,0.09,0.03,0,0.01,0.28,PL);mg.box(0.024,0.15,0.04,0,-0.085,-0.07,GM2,-0.15);b.box(0.012,0.012,0.04,0.025,0.05,-0.1,GM3);mz=[0,0.04,-0.3];break;
  case 'p90':p.box(0.05,0.09,0.3,0,0.02,-0.05,PL);p.box(0.04,0.03,0.2,0,0.085,-0.05,PL2);m.box(0.02,0.02,0.04,0,0.11,0.03,GM);m.cyl(0.008,0.008,0.06,0,0.03,-0.23,GM,HP);
   mg.box(0.045,0.02,0.2,0,0.076,-0.06,TN);p.box(0.034,0.09,0.04,0,-0.055,0.06,PL,0.3);p.box(0.04,0.05,0.12,0,0,0.16,PL);b.box(0.01,0.012,0.03,0.03,0.05,-0.08,GM3);mz=[0,0.03,-0.27];lh=[0,-0.02,-0.16];break;
  case 'nova':m.box(0.045,0.065,0.26,0,0.03,-0.02,GM);m.cyl(0.012,0.012,0.5,0,0.05,-0.4,GM,HP);m.cyl(0.011,0.011,0.42,0,0.022,-0.36,GM2,HP);p.box(0.04,0.06,0.26,0,0.005,0.2,WD);p.box(0.04,0.1,0.03,0,-0.01,0.335,WD2);p.box(0.034,0.09,0.04,0,-0.055,0.06,WD2,0.35);
   b.box(0.05,0.05,0.16,0,0.022,-0.3,PL);mz=[0,0.05,-0.66];bt=0.09;lh=[0,-0.01,-0.3];break;
  case 'glock':p.box(0.03,0.035,0.12,0,0,0,PL);p.box(0.03,0.09,0.035,0,-0.045,0.035,PL,0.2);mg.box(0.022,0.1,0.035,0,-0.06,0.02,PL,0.15);b.box(0.03,0.03,0.17,0,0.03,-0.03,GM2);m.box(0.008,0.008,0.012,0,0.03,-0.125,GM);
   mz=[0,0.03,-0.135];ej=[0.02,0.04,0];rh=[0,-0.06,0.04];lh=[-0.025,-0.075,0.035];base=[0.13,-0.15,-0.36];bt=0.04;break;
  case 'usp':p.box(0.03,0.035,0.13,0,0,0,PL2);p.box(0.03,0.09,0.035,0,-0.045,0.035,PL2,0.2);mg.box(0.022,0.1,0.035,0,-0.06,0.02,GM2,0.15);b.box(0.03,0.032,0.19,0,0.03,-0.04,GM);m.cyl(0.014,0.014,0.13,0,0.03,-0.2,GM2,HP);
   mz=[0,0.03,-0.27];ej=[0.02,0.04,0];rh=[0,-0.06,0.04];lh=[-0.025,-0.075,0.035];base=[0.13,-0.15,-0.36];bt=0.04;break;
  case 'deagle':p.box(0.032,0.036,0.14,0,0,0,PL);p.box(0.032,0.1,0.04,0,-0.05,0.04,PL,0.2);mg.box(0.024,0.1,0.038,0,-0.06,0.025,GM2,0.15);b.box(0.034,0.042,0.23,0,0.035,-0.06,GM3);m.box(0.01,0.01,0.014,0,0.035,-0.18,GM);
   mz=[0,0.035,-0.19];ej=[0.02,0.045,0];rh=[0,-0.065,0.045];lh=[-0.025,-0.08,0.04];base=[0.13,-0.15,-0.36];bt=0.05;break;
  case 'knife':m.box(0.004,0.034,0.17,0,0.005,-0.11,0xb9bcc0);m.box(0.012,0.05,0.012,0,0,-0.02,GM);p.box(0.022,0.03,0.11,0,0,0.04,PL);mz=[0,0,-0.2];rh=[0,-0.01,0.05];lh=null;base=[0.17,-0.15,-0.34];bt=0;break;
  case 'he':p.sph(0.045,0,0,0,GRN,1,1.15,1);m.cyl(0.012,0.012,0.03,0,0.06,0,GM);m.box(0.012,0.07,0.02,0.03,0.03,0,GM2,0,0,-0.3);mz=[0,0,0];rh=[0,-0.03,0.03];lh=null;base=[0.16,-0.17,-0.38];bt=0;break;
  case 'flash':m.cyl(0.03,0.03,0.11,0,0,0,GM3);m.cyl(0.032,0.032,0.02,0,0.03,0,GM);p.cyl(0.012,0.012,0.03,0,0.07,0,PL);m.box(0.012,0.08,0.02,0.03,0.02,0,GM2,0,0,-0.3);mz=[0,0,0];rh=[0,-0.03,0.03];lh=null;base=[0.16,-0.17,-0.38];bt=0;break;
  case 'smoke':m.cyl(0.032,0.032,0.13,0,0,0,0x5c6660);p.cyl(0.034,0.034,0.02,0,0.02,0,0x3a423e);p.cyl(0.012,0.012,0.03,0,0.075,0,PL);m.box(0.012,0.08,0.02,0.03,0.02,0,GM2,0,0,-0.3);mz=[0,0,0];rh=[0,-0.03,0.03];lh=null;base=[0.16,-0.17,-0.38];bt=0;break;
  case 'molotov':p.cyl(0.032,0.036,0.14,0,0,0,0x5a3a1c);p.cyl(0.014,0.02,0.07,0,0.1,0,0x5a3a1c);p.box(0.03,0.05,0.03,0,0.15,0,0xc9c2a8);mz=[0,0,0];rh=[0,-0.03,0.03];lh=null;base=[0.16,-0.17,-0.38];bt=0;break;
  case 'c4':p.box(0.24,0.07,0.15,0,0,0,0x8a7a55);m.box(0.09,0.012,0.07,-0.05,0.04,0,0x222426);m.box(0.06,0.014,0.03,0.06,0.04,-0.03,0x7a1c14);p.box(0.2,0.02,0.1,0,0.04,0.01,0x3b3f36);p.box(0.03,0.03,0.12,0.1,0.045,0,0xb03a20);p.box(0.03,0.03,0.12,-0.1,0.045,0,0x2a4a8a);
   mz=[0,0,0];rh=[0.13,-0.03,0.05];lh=[-0.13,-0.03,0.05];base=[0.02,-0.2,-0.42];bt=0;break;
 }
 return GUNPOS[id]={m,p,mg,b,mz,ej,rh,lh,base,bt};}
const GG={};
function gunModel(id){let g=GG[id];if(!g){const d=gunGeo(id);g=GG[id]={d:d,metal:d.m.build(),poly:d.p.build(),mag:d.mg.build(),bolt:d.b.build()};}
 const grp=new THREE.Group(),add=(geo,mat)=>{if(geo.attributes.position.count){const m=new THREE.Mesh(geo,mat);grp.add(m);return m;}return null;};
 const o={group:grp,mag:add(g.mag,MAT.poly),bolt:add(g.bolt,MAT.metal),muzzle:g.d.mz};add(g.metal,MAT.metal);add(g.poly,MAT.poly);return o;}
const ARM={};
function armGeo(team){if(ARM[team])return ARM[team];const g=new GB(),gl=team===0?0x3a3228:0x16181b,sl=team===0?0x6e6146:0x2b384b;g.box(0.085,0.05,0.1,0,0,0,gl);g.box(0.08,0.04,0.06,0,-0.012,-0.07,gl,0.5);g.box(0.026,0.03,0.07,0.045,0.008,-0.03,gl);g.box(0.105,0.09,0.04,0,-0.005,0.07,0x222222);g.box(0.1,0.09,0.44,0,-0.01,0.3,sl);return ARM[team]=g.build();}
const CHAR={};
function charGeo(team){if(CHAR[team])return CHAR[team];const c=team===0?{cl:0x6e6146,cl2:0x4b4130,vest:0x3a3124,pouch:0x54472f,skin:0xc0946c,head:0x2a2521,band:0x8a2a20,boot:0x2a231c,gl:0x2f2a25}:{cl:0x2b384b,cl2:0x1e2836,vest:0x15191f,pouch:0x232a33,skin:0xc0946c,head:0x222c38,band:0x1b2531,boot:0x14161a,gl:0x14161a};
 const P={},G_=(n,f)=>{const g=new GB();f(g);P[n]=g.build();};
 G_('pelvis',g=>{g.box(0.34,0.2,0.21,0,0,0,c.cl2);g.box(0.37,0.055,0.23,0,0.1,0,c.vest);g.box(0.1,0.12,0.06,0.12,-0.02,-0.12,c.pouch);g.box(0.1,0.12,0.06,-0.12,-0.02,-0.12,c.pouch);});
 G_('torso',g=>{g.box(0.4,0.36,0.22,0,0.2,0,c.cl);g.box(0.43,0.3,0.27,0,0.21,0,c.vest);g.box(0.12,0.11,0.05,-0.11,0.13,-0.155,c.pouch);g.box(0.12,0.11,0.05,0.11,0.13,-0.155,c.pouch);g.box(0.1,0.08,0.05,0,0.27,-0.155,c.pouch);g.box(0.3,0.3,0.09,0,0.22,0.17,c.vest);g.box(0.13,0.07,0.13,0,0.4,0,c.cl);g.box(0.13,0.11,0.16,-0.255,0.33,0,c.cl);g.box(0.13,0.11,0.16,0.255,0.33,0,c.cl);if(team===1)g.box(0.1,0.04,0.012,0.1,0.31,-0.14,0xd8d8c8);});
 G_('head',g=>{g.sph(0.1,0,0.1,0,c.skin,1,1.18,1.05);if(team===0){g.sph(0.108,0,0.105,0.008,c.head,1,1.12,1.03);g.box(0.15,0.035,0.03,0,0.125,-0.09,c.skin);g.cyl(0.112,0.112,0.04,0,0.17,0,c.band,0,0,0,12);}else{g.sph(0.125,0,0.15,0.005,c.head,1.04,0.82,1.1);g.box(0.19,0.05,0.05,0,0.115,-0.085,0x0e1216);g.box(0.03,0.09,0.08,-0.12,0.1,0,c.head);g.box(0.03,0.09,0.08,0.12,0.1,0,c.head);g.box(0.16,0.03,0.05,0,0.06,-0.095,0x3a3f46);}});
 G_('arm',g=>{g.box(0.1,0.1,0.3,0,0,-0.14,c.cl);g.box(0.085,0.085,0.26,0,-0.01,-0.4,c.cl,0.12);g.box(0.09,0.09,0.1,0,-0.03,-0.56,c.gl);});
 G_('thigh',g=>{g.box(0.15,0.46,0.17,0,-0.22,0,c.cl2);});
 G_('shin',g=>{g.box(0.125,0.42,0.14,0,-0.2,0,c.cl2);if(team===1)g.box(0.135,0.1,0.06,0,-0.06,-0.08,0x15191f);g.box(0.13,0.1,0.27,0,-0.43,-0.05,c.boot);});
 return CHAR[team]=P;}
function buildChar(team){const P=charGeo(team),root=new THREE.Group(),mk=(n,par,x,y,z)=>{const m=new THREE.Mesh(P[n],MAT.char);m.position.set(x,y,z);m.castShadow=true;par.add(m);return m;};
 const hips=new THREE.Group();hips.position.y=0.95;root.add(hips);mk('pelvis',hips,0,0,0);
 const torso=new THREE.Group();torso.position.y=0.1;hips.add(torso);mk('torso',torso,0,0,0);
 const head=mk('head',torso,0,0.46,0);
 const aL=new THREE.Group(),aR=new THREE.Group();aL.position.set(-0.255,0.33,0);aR.position.set(0.255,0.33,0);torso.add(aL,aR);mk('arm',aL,0,0,0);mk('arm',aR,0,0,0);
 const thL=new THREE.Group(),thR=new THREE.Group();thL.position.set(-0.1,-0.02,0);thR.position.set(0.1,-0.02,0);hips.add(thL,thR);mk('thigh',thL,0,0,0);mk('thigh',thR,0,0,0);
 const shL=new THREE.Group(),shR=new THREE.Group();shL.position.y=-0.45;shR.position.y=-0.45;thL.add(shL);thR.add(shR);mk('shin',shL,0,0,0);mk('shin',shR,0,0,0);
 const gun=new THREE.Group();gun.position.set(0.1,0.2,-0.5);torso.add(gun);
 aR.rotation.set(-0.22,0.32,0);aL.rotation.set(-0.3,-0.62,0);aL.scale.z=1.12;
 return {root:root,hips:hips,torso:torso,head:head,thL:thL,thR:thR,shL:shL,shR:shR,gun:gun,phase:0,id:null};}
function animChar(a,dt){const m=a.model;if(!m)return;m.root.position.set(a.x,a.y,a.z);
 if(!a.alive){const t=Math.min(1,(G.time-a.deathT)/0.5);m.root.rotation.set(a.deathRoll*t,a.yaw,0);m.root.position.y=a.y+0.12*t;return;}
 m.root.rotation.set(0,a.yaw,0);const sp=Math.hypot(a.vx,a.vz);m.phase+=dt*sp*2.3;const amp=Math.min(0.75,sp*0.16),c=a.crouchT,s=Math.sin(m.phase),co=Math.cos(m.phase);
 m.hips.position.y=lerp(0.95,0.6,c)-Math.abs(co)*0.02*amp;
 m.thL.rotation.x=lerp(s*amp,1.15,c);m.thR.rotation.x=lerp(-s*amp,0.35,c);m.shL.rotation.x=lerp(-Math.max(0,co)*amp*1.3-0.05,-1.75,c);m.shR.rotation.x=lerp(-Math.max(0,-co)*amp*1.3-0.05,-1.75,c);
 const p=clamp(a.pitch,-1.2,1.2);m.torso.rotation.x=p*0.75-c*0.28;m.head.rotation.x=p*0.25+c*0.2;}

/* ---------- 4. 世界：高度场网格 + 盒体，碰撞 / 射线 / 寻路 ---------- */
let _ax=0;
function rayBox(b,ox,oy,oz,dx,dy,dz){let tn=-Infinity,tf=Infinity,ax=0,t1,t2;
 if(dx!==0){t1=(b.x0-ox)/dx;t2=(b.x1-ox)/dx;if(t1>t2){const s=t1;t1=t2;t2=s;}tn=t1;tf=t2;}else if(ox<b.x0||ox>b.x1)return -1;
 if(dy!==0){t1=(b.y0-oy)/dy;t2=(b.y1-oy)/dy;if(t1>t2){const s=t1;t1=t2;t2=s;}if(t1>tn){tn=t1;ax=1;}if(t2<tf)tf=t2;}else if(oy<b.y0||oy>b.y1)return -1;
 if(dz!==0){t1=(b.z0-oz)/dz;t2=(b.z1-oz)/dz;if(t1>t2){const s=t1;t1=t2;t2=s;}if(t1>tn){tn=t1;ax=2;}if(t2<tf)tf=t2;}else if(oz<b.z0||oz>b.z1)return -1;
 if(tn>tf||tf<0||tn<0)return -1;_ax=ax;return tn;}
function raySph(ox,oy,oz,dx,dy,dz,cx,cy,cz,r){const lx=cx-ox,ly=cy-oy,lz=cz-oz,tc=lx*dx+ly*dy+lz*dz;if(tc<0)return -1;const d2=lx*lx+ly*ly+lz*lz-tc*tc;if(d2>r*r)return -1;const t=tc-Math.sqrt(r*r-d2);return t>=0?t:-1;}
class World{
 constructor(w,d){this.w=w;this.d=d;this.ox=-w/2;this.oz=-d/2;const n=w*d;this.fl=new Float32Array(n).fill(NaN);this.rdir=new Uint8Array(n);this.slope=new Float32Array(n);this.fm=new Uint8Array(n);this.wm=new Uint8Array(n);
  this.top=new Float32Array(n);this.stairs=new Uint8Array(n);this.boxes=[];this.bg=new Array(n);this.zones=[];this.links=[];this.lights=[];this.signs=[];this.arches=[];this.propGBs=[];this.tops=[];this.wallH=9;this.seed=1;this._st=0;}
 inb(i,j){return i>=0&&j>=0&&i<this.w&&j<this.d;}
 ci(x){return Math.floor(x-this.ox);}cj(z){return Math.floor(z-this.oz);}
 floor(x0,z0,x1,z1,h,fm,wm){for(let z=z0;z<z1;z++)for(let x=x0;x<x1;x++){const i=x-this.ox,j=z-this.oz;if(!this.inb(i,j))continue;const k=j*this.w+i;this.fl[k]=h;this.rdir[k]=0;this.slope[k]=0;this.fm[k]=fm;this.wm[k]=wm;this.stairs[k]=0;}}
 ramp(x0,z0,x1,z1,hl,hh,dir,fm,wm,st){const len=dir<=2?x1-x0:z1-z0,s=(hh-hl)/len;for(let z=z0;z<z1;z++)for(let x=x0;x<x1;x++){const i=x-this.ox,j=z-this.oz;if(!this.inb(i,j))continue;const k=j*this.w+i;this.fl[k]=hl;this.rdir[k]=dir;this.slope[k]=s;this.fm[k]=fm;this.wm[k]=wm;this.stairs[k]=st?1:0;}}
 setTop(x0,z0,x1,z1,h){this.tops.push([x0,z0,x1,z1,h]);}
 zone(name,x0,z0,x1,z1,side){this.zones.push({name:name,x0:x0,z0:z0,x1:x1,z1:z1,side:side||'M'});}
 box(x0,y0,z0,x1,y1,z1,mat,o){o=o||{};const b={x0:x0,y0:y0,z0:z0,x1:x1,y1:y1,z1:z1,mat:mat,pen:o.pen||0,fit:!!o.fit,tint:o.tint||null,vis:o.vis!==false};const idx=this.boxes.length;this.boxes.push(b);
  const i0=this.ci(x0),i1=this.ci(x1-1e-6),j0=this.cj(z0),j1=this.cj(z1-1e-6);for(let j=j0;j<=j1;j++)for(let i=i0;i<=i1;i++){if(!this.inb(i,j))continue;const k=j*this.w+i;(this.bg[k]||(this.bg[k]=[])).push(idx);}return b;}
 link(from,to,pts,cost){this.links.push({f:this.ci(from[0])+this.cj(from[1])*this.w,t:this.ci(to[0])+this.cj(to[1])*this.w,pts:pts,cost:cost});}
 pg(){const g=new GB();this.propGBs.push(g);return g;}
 car(x,z,alongZ,col){const g=this.pg();g.base=new THREE.Matrix4().makeRotationY(alongZ?0:HP).setPosition(x,0,z);g.box(1.75,0.55,4.2,0,0.62,0,col);g.box(1.6,0.5,2.1,0,1.12,0.15,col);g.box(1.62,0.36,1.9,0,1.13,0.15,0x1a2228);g.box(1.7,0.18,0.2,0,0.5,-2.15,0x222222);g.box(1.7,0.18,0.2,0,0.5,2.15,0x222222);
  const ws=[[-0.85,-1.35],[0.85,-1.35],[-0.85,1.35],[0.85,1.35]];for(const q of ws)g.cyl(0.33,0.33,0.24,q[0],0.33,q[1],0x151515,0,0,HP);const w=alongZ?1.8:4.3,d=alongZ?4.3:1.8;this.box(x-w/2,0,z-d/2,x+w/2,1.42,z+d/2,'crate',{vis:false,pen:0.4});}
 barrel(x,z,col,y){y=y||0;const g=this.pg();g.cyl(0.3,0.3,0.9,x,y+0.45,z,col,0,0,0,12);g.cyl(0.31,0.31,0.04,x,y+0.3,z,0x222222,0,0,0,12);g.cyl(0.31,0.31,0.04,x,y+0.62,z,0x222222,0,0,0,12);this.box(x-0.28,y,z-0.28,x+0.28,y+0.9,z+0.28,'metalCrate',{vis:false});}
 door2(a0,a1,c,axis,side,col){col=col||0x6a4a2c;const L=(a1-a0)/2+0.08,ang=1.35;for(let k=0;k<2;k++){const h=k?a1:a0,dir=k?-1:1;let hx,hz,ux,uz;if(axis===0){hx=h;hz=c;ux=dir*Math.cos(ang);uz=side*Math.sin(ang);}else{hx=c;hz=h;ux=side*Math.sin(ang);uz=dir*Math.cos(ang);}
   const g=this.pg();g.base=new THREE.Matrix4().makeRotationY(Math.atan2(-uz,ux)).setPosition(hx,0,hz);g.box(L,3.1,0.1,L/2,1.55,0,col);g.box(L,0.12,0.13,L/2,0.9,0,0x2a2a2a);g.box(L,0.12,0.13,L/2,2.2,0,0x2a2a2a);
   const ex=hx+ux*L,ez=hz+uz*L;this.box(Math.min(hx,ex)-0.07,0,Math.min(hz,ez)-0.07,Math.max(hx,ex)+0.07,3.1,Math.max(hz,ez)+0.07,'wood',{vis:false,pen:0.9});}}
 arch(x,y,z,w,axis,depth){this.arches.push({x:x,y:y,z:z,w:w,axis:axis,depth:depth||0.5});}
 sign(text,x,y,z,face,w,h,col){this.signs.push({text:text,x:x,y:y,z:z,face:face,w:w,h:h,col:col||'#7a1c14'});}
 finalize(){const w=this.w,d=this.d,fl=this.fl,top=this.top;for(let j=0;j<d;j++)for(let i=0;i<w;i++){const k=j*w+i;if(fl[k]===fl[k])continue;let m=-1e9;for(let dj=-1;dj<=1;dj++)for(let di=-1;di<=1;di++){const ii=i+di,jj=j+dj;if(this.inb(ii,jj)){const f=fl[jj*w+ii];if(f===f&&f>m)m=f;}}top[k]=(m<-1e8?0:m)+this.wallH;}
  for(const t of this.tops)for(let z=t[1];z<t[3];z++)for(let x=t[0];x<t[2];x++){const i=x-this.ox,j=z-this.oz;if(this.inb(i,j)){const k=j*w+i;if(fl[k]!==fl[k])top[k]=t[4];}}
  this.bst=new Int32Array(this.boxes.length);}
 hAt(i,j,x,z){const k=j*this.w+i,f=this.fl[k],rd=this.rdir[k];if(!rd)return f;let t=rd===1?x-(this.ox+i):rd===2?this.ox+i+1-x:rd===3?z-(this.oz+j):this.oz+j+1-z;t=t<0?0:t>1?1:t;return f+t*this.slope[k];}
 cH(i,j,cx,cz){const k=j*this.w+i,f=this.fl[k],rd=this.rdir[k];if(!rd)return f;const t=rd===1?cx:rd===2?1-cx:rd===3?cz:1-cz;return f+t*this.slope[k];}
 collides(x,y,z,r,h,step){const x0=this.ci(x-r),x1=this.ci(x+r),z0=this.cj(z-r),z1=this.cj(z+r);
  for(let j=z0;j<=z1;j++)for(let i=x0;i<=x1;i++){if(!this.inb(i,j))return true;const k=j*this.w+i,f=this.fl[k];if(f!==f)return true;
   if(this.hAt(i,j,clamp(x,this.ox+i,this.ox+i+1),clamp(z,this.oz+j,this.oz+j+1))>y+step)return true;
   const bl=this.bg[k];if(bl)for(let q=0;q<bl.length;q++){const b=this.boxes[bl[q]];if(x+r>b.x0&&x-r<b.x1&&z+r>b.z0&&z-r<b.z1&&y+h>b.y0&&y<b.y1)return true;}}
  return false;}
 ground(x,z,y,r,step){let g=-1e9;const x0=this.ci(x-r),x1=this.ci(x+r),z0=this.cj(z-r),z1=this.cj(z+r);
  for(let j=z0;j<=z1;j++)for(let i=x0;i<=i1;i++){if(!this.inb(i,j))continue;const k=j*this.w+i,f=this.fl[k];if(f!==f)continue;const ch=this.hAt(i,j,clamp(x,this.ox+i,this.ox+i+1),clamp(z,this.oz+j,this.oz+j+1));if(ch<=y+step&&ch>g)g=ch;
   const bl=this.bg[k];if(bl)for(let q=0;q<bl.length;q++){const b=this.boxes[bl[q]];if(x+r>b.x0&&x-r<b.x1&&z+r>b.z0&&z-r<b.z1&&b.y1<=y+step&&b.y1>g)g=b.y1;}}
  return g;}
 solid(x,y,z){const i=this.ci(x),j=this.cj(z);if(!this.inb(i,j))return true;const k=j*this.w+i,f=this.fl[k];if(f!==f)return y<this.top[k];if(y<this.hAt(i,j,x,z))return true;const bl=this.bg[k];if(bl)for(let q=0;q<bl.length;q++){const b=this.boxes[bl[q]];if(x>b.x0&&x<b.x1&&z>b.z0&&z<b.z1&&y>b.y0&&y<b.y1)return true;}return false;}
 move(a,dt,H){const R=R_BODY,step=a.onGround?STEP_H:0.05;let dx=a.vx*dt,dz=a.vz*dt;const n=Math.max(1,Math.ceil(Math.hypot(dx,dz)/0.15));dx/=n;dz/=n;
  for(let s=0;s<n;s++){if(dx){const nx=a.x+dx;if(this.collides(nx,a.y,a.z,R,H,step)){if(!(a.onGround&&!this.collides(nx,a.y+STEP_H,a.z,R,H,0.01)))a.vx=0;else a.x=nx;}else a.x=nx;}
   if(dz){const nz=a.z+dz;if(this.collides(a.x,a.y,nz,R,H,step)){if(!(a.onGround&&!this.collides(a.x,a.y+STEP_H,nz,R,H,0.01)))a.vz=0;else a.z=nz;}else a.z=nz;}}
  const was=a.onGround;a.vy-=GRAV*dt;let ny=a.y+a.vy*dt;
  if(a.vy<=0){const g=this.ground(a.x,a.z,a.y,R,was?STEP_H:0.05);
   if(ny<=g){if(!was)a.landV=-a.vy;ny=g;a.vy=0;a.onGround=true;}
   else if(was&&a.y-g<=STEP_H+0.02&&a.vy>-2){ny=g;a.vy=0;a.onGround=true;}
   else a.onGround=false;}
  else{if(this.collides(a.x,ny,a.z,R,H,0)){a.vy=0;ny=a.y;}a.onGround=false;}
  a.y=ny;}
 raycast(ox,oy,oz,dx,dy,dz,maxT,hit){
  let i=this.ci(ox),j=this.cj(oz);if(!this.inb(i,j))return Infinity;
  const sx=dx>0?1:-1,sz=dz>0?1:-1,tdx=dx!==0?Math.abs(1/dx):Infinity,tdz=dz!==0?Math.abs(1/dz):Infinity,x0=this.ox+i,z0=this.oz+j;
  let tmx=dx!==0?(dx>0?x0+1-ox:ox-x0)*tdx:Infinity,tmz=dz!==0?(dz>0?z0+1-oz:oz-z0)*tdz:Infinity,t=0,best=Infinity,bb=null,axis=0;
  const stamp=++this._st,st=this.bst,boxes=this.boxes;
  for(let it=0;it<600;it++){const k=j*this.w+i,f=this.fl[k],tX=tmx<tmz?tmx:tmz;
   if(f!==f){if(oy+dy*t<this.top[k]){hit.nx=dx>0?-1:1;hit.ny=0;hit.nz=0;hit.box=null;return t;}}
   else{const bl=this.bg[k];
    if(bl)for(let q=0;q<bl.length;q++){const bi=bl[q];if(st[bi]===stamp)continue;st[bi]=stamp;const tb=rayBox(boxes[bi],ox,oy,oz,dx,dy,dz);if(tb>=0&&tb<best){best=tb;bb=boxes[bi];axis=_ax;}}
    if(best<=tX){hit.box=bb;hit.nx=axis===0?(dx>0?-1:1):0;hit.ny=axis===1?(dy>0?-1:1):0;hit.nz=axis===2?(dz>0?-1:1):0;return best;}
    const hE=this.hAt(i,j,ox+dx*t,oz+dz*t);
    if(oy+dy*t<hE-1e-4){if(tmx<tmz){hit.nx=dx>0?-1:1;hit.nz=0;}else{hit.nz=dz>0?-1:1;hit.nx=0;}hit.ny=0;hit.box=null;return t;}
    if(tX===Infinity)break;
    const hX=this.hAt(i,j,ox+dx*tX,oz+dz*tX);
    if(oy+dy*tX<hX){let tf;const rd=this.rdir[k];if(!rd)tf=(f-oy)/dy;else{const s=this.slope[k]*(rd===1?dx:rd===2?-dx:rd===3?dz:-dz),den=dy-s;tf=den!==0?(hE-oy+s*t)/den:t;}tf=tf<t?t:tf>tX?tX:tf;hit.nx=0;hit.ny=1;hit.nz=0;hit.box=null;return tf;}}
   if(tmx<tmz){t=tmx;tmx+=tdx;i+=sx;}else{t=tmz;tmz+=tdz;j+=sz;}
   if(t>maxT||t>best||!this.inb(i,j))break;}
  return Infinity;}
 zoneAt(x,z){for(const zn of this.zones)if(x>=zn.x0&&x<zn.x1&&z>=zn.z0&&z<zn.z1)return zn;return null;}
 buildMeshes(sc){const B={},batch=m=>B[m]||(B[m]={p:[],n:[],u:[],c:[],i:[]});
  const quad=(m,P,N,UV,Cs,T)=>{const b=batch(m),base=b.p.length/3,T3=T||[1,1,1];for(let v=0;v<4;v++){b.p.push(P[v*3],P[v*3+1],P[v*3+2]);b.n.push(N[0],N[1],N[2]);b.u.push(UV[v*2],UV[v*2+1]);b.c.push(T3[0]*Cs[v],T3[1]*Cs[v],T3[2]*Cs[v]);}b.i.push(base,base+1,base+2,base,base+2,base+3);};
  const {w,d,ox,oz,fl,fm,wm,top}=this;
  const tint=(i,j)=>{const x=Math.floor((ox+i)/7),z=Math.floor((oz+j)/7);return 0.84+0.22*hash2(x*3+this.seed,z*5+1);};
  const ao=(i,j,cx,cz)=>{let v=0;for(let dj=-1;dj<=0;dj++)for(let di=-1;di<=0;di++){const ii=i+cx+di,jj=j+cz+dj;if(!this.inb(ii,jj)||fl[jj*w+ii]!==fl[jj*w+ii])v++;}return v===0?1:v===1?0.84:v===2?0.72:0.62;};
  const boxGeo=(m,x0,y0,z0,x1,y1,z1,fit,T,skipB)=>{const S=TEX[m].s,dx=x1-x0,dy=y1-y0,dz=z1-z0,uv=(a,b)=>fit?[0,0,1,0,1,1,0,1]:[0,0,a/S,0,a/S,b/S,0,b/S],C4=[1,1,1,1];
   quad(m,[x1,y0,z1,x1,y0,z0,x1,y1,z0,x1,y1,z1],[1,0,0],uv(dz,dy),C4,T);quad(m,[x0,y0,z0,x0,y0,z1,x0,y1,z1,x0,y1,z0],[-1,0,0],uv(dz,dy),C4,T);
   quad(m,[x0,y1,z1,x1,y1,z1,x1,y1,z0,x0,y1,z0],[0,1,0],uv(dx,dz),C4,T);if(!skipB)quad(m,[x0,y0,z0,x1,y0,z0,x1,y0,z1,x0,y0,z1],[0,-1,0],uv(dx,dz),[0.55,0.55,0.55,0.55],T);
   quad(m,[x0,y0,z1,x1,y0,z1,x1,y1,z1,x0,y1,z1],[0,0,1],uv(dx,dy),C4,T);quad(m,[x1,y0,z0,x0,y0,z0,x0,y1,z0,x1,y1,z0],[0,0,-1],uv(dx,dy),C4,T);};
  for(let j=0;j<d;j++)for(let i=0;i<w;i++){const k=j*w+i,f=fl[k];if(f!==f)continue;const x0=ox+i,x1=x0+1,z0=oz+j,z1=z0+1,mn=MATS[fm[k]],S=TEX[mn].s;
   const h00=this.cH(i,j,0,0),h10=this.cH(i,j,1,0),h11=this.cH(i,j,1,1),h01=this.cH(i,j,0,1);
   quad(mn,[x0,h00,z0,x0,h01,z1,x1,h11,z1,x1,h10,z0],[0,1,0],[x0/S,z0/S,x0/S,z1/S,x1/S,z1/S,x1/S,z0/S],[ao(i,j,0,0),ao(i,j,0,1),ao(i,j,1,1),ao(i,j,1,0)]);
   for(let dir=0;dir<4;dir++){const ni=i+(dir===0?1:dir===1?-1:0),nj=j+(dir===2?1:dir===3?-1:0);let ax,az,bx,bz,bA,bB,nA,nB,nx=0,nz=0;
    if(dir===0){ax=x1;az=z0;bx=x1;bz=z1;bA=h10;bB=h01;nA=0;nB=1;nx=-1;}else if(dir===1){ax=x0;az=z1;bx=x0;bz=z0;bA=h01;bB=h00;nA=1;nB=0;nx=1;}else if(dir===2){ax=x1;az=z1;bx=x0;bz=z1;bA=h11;bB=h01;nA=1;nB=0;nz=-1;}else{ax=x0;az=z0;bx=x1;bz=z0;bA=h00;bB=h10;nA=0;nB=1;nz=1;}
    let HA,HB,tn=1;if(!this.inb(ni,nj)){HA=bA+9;HB=bB+9;}else{const nk=nj*w+ni,nf=fl[nk];if(nf!==nf){HA=HB=top[nk];tn=tint(ni,nj);}else{const czA=(dir===0||dir===1)?nA:(dir===2?0:1),czB=(dir===0||dir===1)?nB:(dir===2?0:1),cA=this.cH(ni,nj,nA,czA),cB=this.cH(ni,nj,nB,czB);if(cA<=bA+0.02&&cB<=bB+0.02)continue;HA=cA;HB=cB;}}
    const ua=Math.max(HA,bA),ub=Math.max(HB,bB),wn=MATS[wm[k]],S2=TEX[wn].s,T=[tn,tn,tn],uA=(dir<2?az:ax)/S2,uB=(dir<2?bz:bx)/S2;
    if(ua-bA>3&&ub-bB>3){const ma=bA+1.5,mb=bB+1.5;quad(wn,[ax,bA,az,bx,bB,bz,bx,mb,bz,ax,ma,az],[nx,0,nz],[uA,bA/S2,uB,bB/S2,uB,mb/S2,uA,ma/S2],[0.68,0.68,1,1],T);quad(wn,[ax,ma,az,bx,mb,bz,bx,ub,bz,ax,ua,az],[nx,0,nz],[uA,ma/S2,uB,mb/S2,uB,ub/S2,uA,ua/S2],[1,1,1,1],T);}
    else quad(wn,[ax,bA,az,bx,bB,bz,bx,ub,bz,ax,ua,az],[nx,0,nz],[uA,bA/S2,uB,bB/S2,uB,ub/S2,uA,ua/S2],[0.68,0.68,1,1],T);}
   if(this.stairs[k]){const rd=this.rdir[k],sl=this.slope[k];for(let s=0;s<3;s++){const t0=s/3,t1=(s+1)/3;let xa=x0,xb=x1,za=z0,zb=z1;if(rd===1){xa=x0+t0;xb=x0+t1;}else if(rd===2){xa=x1-t1;xb=x1-t0;}else if(rd===3){za=z0+t0;zb=z0+t1;}else{za=z1-t1;zb=z1-t0;}boxGeo(mn,xa,f-0.02,za,xb,f+t1*sl+0.005,zb,false,null,true);}}}
  for(const b of this.boxes){if(!b.vis)continue;boxGeo(b.mat,b.x0,b.y0,b.z0,b.x1,b.y1,b.z1,b.fit,b.tint);}
  for(const m in B){const b=B[m],g=new THREE.BufferGeometry();g.setAttribute('position',new THREE.Float32BufferAttribute(b.p,3));g.setAttribute('normal',new THREE.Float32BufferAttribute(b.n,3));g.setAttribute('uv',new THREE.Float32BufferAttribute(b.u,2));g.setAttribute('color',new THREE.Float32BufferAttribute(b.c,3));g.setIndex(b.i);
   const mesh=new THREE.Mesh(g,TEX[m].mat);mesh.castShadow=true;mesh.receiveShadow=true;mesh.matrixAutoUpdate=false;sc.add(mesh);}
  const all=new GB();for(const g of this.propGBs)for(let i=0;i<g.p.length;i++){all.p.push(g.p[i]);all.n.push(g.n[i]);all.c.push(g.c[i]);}
  if(all.p.length){const m=new THREE.Mesh(all.build(),MAT.prop);m.castShadow=true;m.receiveShadow=true;sc.add(m);}
  for(const a of this.arches){const r1=a.w/2,r2=r1+0.4,sh=new THREE.Shape();sh.moveTo(r1,0);sh.absarc(0,0,r1,0,Math.PI,false);sh.lineTo(-r2,0);sh.absarc(0,0,r2,Math.PI,0,true);sh.closePath();
   const g=new THREE.ExtrudeGeometry(sh,{depth:a.depth,bevelEnabled:false,curveSegments:10}),uv=g.attributes.uv;for(let i=0;i<uv.count;i++)uv.setXY(i,uv.getX(i)/3.2,uv.getY(i)/3.2);
   const m=new THREE.Mesh(g,TEX.sandBrick.mat);m.position.set(a.x,a.y,a.z);if(a.axis===1)m.rotation.y=HP;m.castShadow=true;sc.add(m);
   const pil=(px)=>{const b=new THREE.Mesh(new THREE.BoxGeometry(0.4,a.y,0.5),TEX.sandBrick.mat);if(a.axis===1){b.position.set(a.x,a.y/2,a.z+px);b.rotation.y=HP;}else b.position.set(a.x+px,a.y/2,a.z);sc.add(b);};pil(r1+0.2);pil(-r1-0.2);}
  for(const s of this.signs){const c=document.createElement('canvas');c.width=256;c.height=128;const g=c.getContext('2d');g.fillStyle=s.col;g.font='900 96px sans-serif';g.textAlign='center';g.textBaseline='middle';g.fillText(s.text,128,68);g.globalAlpha=0.85;g.fillRect(8,8,240,112);g.globalAlpha=1;g.fillStyle='#e8dcc0';g.fillText(s.text,128,68);
   const t=new THREE.CanvasTexture(c);t.encoding=THREE.sRGBEncoding;const m=new THREE.Mesh(new THREE.PlaneGeometry(s.w,s.h),new THREE.MeshLambertMaterial({map:t,transparent:true,depthWrite:false,polygonOffset:true,polygonOffsetFactor:-4}));
   m.position.set(s.x,s.y,s.z);m.rotation.y=s.face==='s'?0:s.face==='n'?Math.PI:s.face==='e'?HP:-HP;sc.add(m);}
  for(const l of this.lights){const pl=new THREE.PointLight(C(l[3]),l[4],l[5],1.5);pl.position.set(l[0],l[1],l[2]);sc.add(pl);}}
 buildNav(){const w=this.w,d=this.d,fl=this.fl;this.nav=new Uint8Array(w*d);this.nh=new Float32Array(w*d);this.xc=new Float32Array(w*d);
  for(let j=0;j<d;j++)for(let i=0;i<w;i++){const k=j*w+i,f=fl[k];if(f!==f)continue;let ok=1;const bl=this.bg[k];
   if(bl)for(let q=0;q<bl.length;q++){const b=this.boxes[bl[q]];if(b.x0<this.ox+i+0.8&&b.x1>this.ox+i+0.2&&b.z0<this.oz+j+0.8&&b.z1>this.oz+j+0.2&&b.y0<f+1.6&&b.y1>f+0.5){ok=0;break;}}
   this.nav[k]=ok;this.nh[k]=f+this.slope[k]*0.5;}
  this.lm=new Map();for(const l of this.links){if(!this.lm.has(l.f))this.lm.set(l.f,[]);this.lm.get(l.f).push(l);}
  this.g=new Float32Array(w*d);this.from=new Int32Array(w*d);this.mark=new Uint32Array(w*d);this.sid=0;this.viaS=new Uint32Array(w*d);this.viaL=new Array(w*d);}
 nearNav(x,z){const i=this.ci(x),j=this.cj(z);if(this.inb(i,j)&&this.nav[j*this.w+i])return j*this.w+i;let best=-1,bd=1e9;for(let dj=-3;dj<=3;dj++)for(let di=-3;di<=3;di++){const ii=i+di,jj=j+dj;if(!this.inb(ii,jj)||!this.nav[jj*this.w+ii])continue;const dd=di*di+dj*dj;if(dd<bd){bd=dd;best=jj*this.w+ii;}}return best;}
 navH(x,z){const r=0.34;let m=null;for(let q=0;q<4;q++){const i=this.ci(x+(q&1?r:-r)),j=this.cj(z+(q&2?r:-r));if(!this.inb(i,j))return null;const k=j*this.w+i;if(!this.nav[k])return null;const h=this.nh[k];if(m===null||Math.abs(h-m)>0.5)return null;m=h;}return m;}
 walkLine(p,q){const dx=q.x-p.x,dz=q.z-p.z,L=Math.hypot(dx,dz),n=Math.max(1,Math.ceil(L/0.4));let ph=null;for(let s=0;s<=n;s++){const t=s/n,h=this.navH(p.x+dx*t,p.z+dz*t);if(h===null)return false;if(ph!==null&&Math.abs(h-ph)>0.5)return false;ph=h;}return true;}
 findPath(sx,sz,gx,gz){const s=this.nearNav(sx,sz),g=this.nearNav(gx,gz);if(s<0||g<0)return null;const W=this.w,nh=this.nh,nav=this.nav,xc=this.xc,sid=++this.sid,GA=this.g,from=this.from,mark=this.mark,viaS=this.viaS,viaL=this.viaL,heap=[];
  const gi=g%W,gj=(g/W)|0,hfn=k=>{const dx=Math.abs(k%W-gi),dz=Math.abs(((k/W)|0)-gj);return dx+dz-0.5858*Math.min(dx,dz);};
  const push=(k,f)=>{heap.push([f,k]);let i=heap.length-1;while(i>0){const p=(i-1)>>1;if(heap[p][0]<=heap[i][0])break;const t=heap[p];heap[p]=heap[i];heap[i]=t;i=p;}};
  const pop=()=>{const top=heap[0],last=heap.pop();if(heap.length){heap[0]=last;let i=0;for(;;){const l=i*2+1,r=l+1;let m=i;if(l<heap.length&&heap[l][0]<heap[m][0])m=l;if(r<heap.length&&heap[r][0]<heap[m][0])m=r;if(m===i)break;const t=heap[m];heap[m]=heap[i];heap[i]=t;i=m;}}return top;};
  GA[s]=0;from[s]=-1;mark[s]=sid;push(s,hfn(s));let found=false;
  const D8=[[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]];
  while(heap.length){const e=pop(),k=e[1];if(k===g){found=true;break;}if(e[0]>GA[k]+hfn(k)+0.01)continue;const i=k%W,j=(k/W)|0,hk=nh[k];
   for(let q=0;q<8;q++){const di=D8[q][0],dj=D8[q][1],ni=i+di,nj=j+dj;if(!this.inb(ni,nj))continue;const nk=nj*W+ni;if(!nav[nk]||mark[nk]===sid)continue;const dh=nh[nk]-hk;let cost=di&&dj?1.4142:1,ok;
    if(di&&dj){const a=j*W+ni,b=nj*W+i;if(!nav[a]||!nav[b])continue;ok=Math.abs(dh)<=0.75&&Math.abs(nh[a]-hk)<=0.5&&Math.abs(nh[b]-hk)<=0.5;}else ok=Math.abs(dh)<=0.5||(dh<-0.5&&dh>=-3.2);
    if(!ok)continue;if(dh<-0.5)cost+=3;GA[nk]=GA[k]+cost*(1+xc[nk]);from[nk]=k;mark[nk]=sid;push(nk,GA[nk]+hfn(nk));}
   const ls=this.lm.get(k);if(ls)for(const l of ls){if(mark[l.t]===sid)continue;mark[l.t]=sid;GA[l.t]=GA[k]+l.cost;from[l.t]=k;viaS[l.t]=sid;viaL[l.t]=l;push(l.t,GA[l.t]+hfn(l.t));}}
  if(!found)return null;const pts=[];let k=g;while(k!==-1){if(viaS[k]===sid&&viaL[k])for(const q of viaL[k].pts)pts.push({x:q[0],z:q[1],y:q[2],jump:1});pts.push({x:this.ox+(k%W)+0.5,z:this.oz+((k/W)|0)+0.5});k=from[k];}
  pts.reverse();const out=[pts[0]];let a=0;while(a<pts.length-1){let b=Math.min(pts.length-1,a+12);while(b>a+1&&(pts[b].jump||pts[b-1].jump||!this.walkLine(pts[a],pts[b])))b--;out.push(pts[b]);a=b;}
  return out;}
}
function radarCanvas(w,scale,th){const c=document.createElement('canvas');c.width=w.w*scale;c.height=w.d*scale;const g=c.getContext('2d');g.fillStyle=th.bg;g.fillRect(0,0,c.width,c.height);
 for(let j=0;j<w.d;j++)for(let i=0;i<w.w;i++){const k=j*w.w+i,f=w.fl[k];if(f!==f)continue;const t=clamp(0.66+f*0.07,0.4,1.05);g.fillStyle='rgb('+(th.f[0]*t|0)+','+(th.f[1]*t|0)+','+(th.f[2]*t|0)+')';g.fillRect(i*scale,j*scale,scale,scale);}return c;}

/* ---------- 5. 三张地图 ---------- */
function finTactics(m){const t=m.tactics;for(const s in t.CT.posts)t.CT.posts[s].forEach(p=>{p.side=s;});for(const s in t.CT.post)t.CT.post[s]=t.CT.post[s].map(p=>({p:[p[0],p[1]],look:[[p[2],p[3]]],side:s}));return m;}
function mapDust2(){
 const W=new World(144,128),SG=2,CB=3,TL=16,SW=0,SB=1;
 const F=(a,b,c,d,h,fm,wm)=>W.floor(a,b,c,d,h,fm===undefined?SG:fm,wm===undefined?SW:wm),R=(a,b,c,d,hl,hh,dir,fm,wm,st)=>W.ramp(a,b,c,d,hl,hh,dir,fm===undefined?SG:fm,wm===undefined?SW:wm,st),B=(a,y0,b,c,y1,d,m,o)=>W.box(a,y0,b,c,y1,d,m,o);
 const cr=(x,z,s,h,m,y)=>B(x,y||0,z,x+s,(y||0)+h,z+s,m||'crate',{fit:1,pen:1}),ceil=(a,b,c,d,y)=>B(a,y,b,c,y+0.6,d,'plaster',{});
 // T 出生点 / 中路
 F(-32,44,14,54,1.5);R(-3,12,3,44,0,1.5,3);F(-3,-6,3,12,0);F(-1,-8,2,-6,0,SG,SB);
 // 警家 / CT 中路 / 狙击窗
 F(-4,-24,6,-8,0,CB,SB);F(-7,-13,-3,-8,0,TL,17);F(-5,-8,-3,-6,0,TL,17);F(-8,-38,12,-24,0,CB,SB);R(12,-38,22,-32,0,2.4,1,CB,SB,1);
 // CT → B
 F(-18,-22,-4,-16,0,CB,SB);F(-26,-30,-18,-14,0,CB,SB);F(-28,-24,-26,-20,0,CB,SB);F(-28,-29,-26,-26,0,CB,SB);
 // B 包点 / 平台
 F(-52,-40,-28,-14,0);F(-52,-40,-44,-22,1.2,CB);R(-52,-22,-44,-18,0,1.2,4,CB,SW,1);
 // B 洞
 F(-38,-14,-32,-2,0,TL,17);F(-40,-2,-24,8,0,TL,17);R(-34,8,-28,16,0,1.5,3,TL,17,1);F(-38,16,-22,34,1.5,TL,17);F(-32,34,-24,44,1.5);F(-24,0,-3,5,0,TL,17);
 // 长门 / A 大 / A 坑
 F(14,44,26,52,1.5);R(20,32,26,44,0,1.5,3);F(16,18,26,32,0,TL,17);F(26,22,28,25,0,SG,SB);F(28,-14,44,30,0);F(44,20,56,38,-1.4);R(44,24,48,30,-1.4,0,2);
 // A 斜坡 / A 包点 / 鹅位
 R(34,-26,44,-14,0,2.4,4,CB,SW,1);F(22,-48,44,-26,2.4,CB,SB);F(40,-52,44,-48,2.4,CB,SB);
 // A 小道 (catwalk)
 F(3,-4,6,8,1.6,CB);F(6,0,20,5,1.6,CB);F(16,-16,20,0,1.6,CB);R(16,-24,20,-16,1.6,2.4,4,CB,SW,1);F(16,-30,22,-24,2.4,CB,SB);
 ceil(-38,16,-22,34,5.6);ceil(-34,8,-28,16,5.6);ceil(-40,-2,-24,8,4.2);ceil(-38,-14,-32,-2,4.2);ceil(-24,0,-3,5,4.2);ceil(16,18,26,32,4.4);
 B(-1,3.2,-8,2,9,-6,'sandBrick',{});B(26,3.2,22,28,9,25,'sandBrick',{});B(-28,3.2,-24,-26,9,-20,'sandBrick',{});
 B(-5,0,-8,-3,1.0,-6,'plaster',{});B(-5,2.8,-8,-3,9,-6,'plaster',{});B(-28,0,-29,-26,1.0,-26,'sandBrick',{});B(-28,2.8,-29,-26,9,-26,'sandBrick',{});
 // Xbox 与中路掩体
 B(1.3,0,1.5,3.0,1.1,4.2,'crate',{fit:1,pen:1});B(1.3,0,4.2,2.3,0.55,5.4,'crate',{fit:1,pen:1});B(-2.9,0.2,20,-1.5,1.7,22,'crate',{fit:1,pen:1});
 // A 大：蓝色集装箱、车、箱
 B(28.2,0,9,31.2,2.6,15,'container',{tint:[0.22,0.4,0.78]});W.car(42.3,-9.5,1,0x7a2f22);cr(28.3,27,1.5,1.3);cr(17,19,1.6,1.4);cr(52,33,2,1.3,'crate',-1.4);
 // A 包点箱体
 B(28,2.4,-41,31,3.9,-38,'crate',{fit:1,pen:1});B(28.4,3.9,-40.6,30.6,5.0,-38.4,'crate',{fit:1,pen:1});cr(24,-34.5,2,1.3,'metalCrate',2.4);cr(42.6,-51.8,1.2,1.1,'crate',2.4);W.barrel(43.3,-27,0x7c3b22,2.4);W.barrel(42.6,-26.5,0x3a5a7a,2.4);
 // B 包点箱体 / 车
 B(-51.6,1.2,-39.6,-48.6,2.9,-36.6,'crate',{fit:1,pen:1});B(-43,0,-31,-40,1.2,-28,'crate',{fit:1,pen:1});B(-42.6,1.2,-30.6,-40.4,2.2,-28.4,'crate',{fit:1,pen:1});B(-39,0,-37,-36.5,1.3,-34.5,'metalCrate',{fit:1,pen:1});W.car(-30.3,-16.6,1,0x3d4f5c);cr(-22,-29.5,2,1.2);
 // 其它掩体 / 柱子
 B(-31,1.5,21,-29.6,5.6,22.4,'plaster',{});B(-31,1.5,28,-29.6,5.6,29.4,'plaster',{});B(-33.2,0,2.2,-31.8,4.2,3.6,'plaster',{});
 B(3,1.6,-4,3.3,2.25,1.0,'sandBrick',{});B(3,1.6,5,3.3,2.25,8,'sandBrick',{});
 cr(-6,50,2.5,1.3,'crate',1.5);cr(7,45,2,1.2,'metalCrate',1.5);cr(3,-30,2.5,1.3);cr(-7.5,-37.5,2,1.3,'metalCrate');
 W.door2(-1,2,-8,0,-1);W.door2(22,25,28,1,1,0x5a6048);W.door2(-24,-20,-26,1,1);
 W.arch(0.5,3.2,-6.25,3,0,0.5);W.arch(23.5,3.2,27.75,3,1,0.5);W.arch(-22,3.2,-26.25,4,1,0.5);W.arch(-28,2.9,-34,6,1,0.5);
 W.setTop(6,-6,28,18,13);W.setTop(-70,-64,-52,-14,12);W.setTop(-22,-14,-3,16,11);W.setTop(28,18,70,64,12);
 const Z=(n,a,b,c,d,s)=>W.zone(n,a,b,c,d,s);
 Z('T 出生点',-32,44,14,54);Z('T 中路',-3,12,3,44);Z('中路',-3,-6,3,12);Z('中门',-1,-8,2,-6);Z('Xbox',0,0,3,6);Z('A 小道',3,-4,20,8,'A');Z('A 小道',16,-16,20,0,'A');Z('A 小道楼梯',16,-24,20,-16,'A');Z('A 小道平台',16,-30,22,-24,'A');
 Z('警家',-8,-38,12,-24);Z('CT 中路',-4,-24,6,-8);Z('狙击窗',-7,-13,-3,-6);Z('CT 斜坡',12,-38,22,-32,'A');Z('B 门外',-26,-30,-4,-14,'B');Z('B 双门',-28,-24,-26,-20,'B');Z('B 窗',-28,-29,-26,-26,'B');Z('B 平台',-52,-40,-44,-22,'B');Z('B 包点',-52,-40,-28,-14,'B');
 Z('B 洞出口',-38,-14,-32,-2,'B');Z('B 洞下层',-40,-2,-24,8,'B');Z('B 洞楼梯',-34,8,-28,16,'B');Z('B 洞上层',-38,16,-22,34,'B');Z('B 洞外',-32,34,-24,44,'B');Z('中路过洞',-24,0,-3,5);
 Z('长门房',16,18,26,32,'A');Z('长门',26,22,28,25,'A');Z('A 大',28,-14,44,30,'A');Z('A 坑',44,20,56,38,'A');Z('A 斜坡',34,-26,44,-14,'A');Z('鹅位',40,-52,44,-48,'A');Z('A 包点',22,-48,44,-26,'A');Z('T 东街',14,44,26,52,'A');
 W.sign('A',43.98,3.4,-4,'w',2.2,1.1);W.sign('A',28.02,3.2,-2,'e',2.2,1.1);W.sign('B',-2.98,3.4,30,'e',2.2,1.1,'#1c3f7a');W.sign('B',-22.02,3.3,25,'e',2.2,1.1,'#1c3f7a');W.sign('A',21.98,2.4,3,'e',1.8,0.9);W.sign('B',-37.98,3,3,'e',2.2,1.1,'#1c3f7a');W.sign('B',-52+0.02,3.4,-30,'e',2.4,1.2,'#1c3f7a');W.sign('A',44-0.02,4.6,-40,'w',2.6,1.3);
 W.lights.push([-30,5,25,0xffd9a0,5,24],[-32,3.8,3,0xffd9a0,5,22],[-35,3.8,-8,0xffd9a0,4,20],[-14,3.8,2.5,0xffd9a0,4,20],[21,4,25,0xffe2b0,5,22]);
 W.link([0.4,4.9],[4.4,3.4],[[1.8,4.8,0.55],[2.2,3.3,1.1]],7);
 const P={ts:[0,49],tmid:[0,30],mid:[0,4],xbox:[0.4,4.9],cat:[10,2.5],sst:[18,-20],lh:[21,25],ld:[31,23.5],al:[36,8],ar:[39,-20],as:[33,-37],ctm:[1,-16],cts:[2,-31],ctr:[17,-35],bdo:[-22,-22],bs:[-40,-27],bte:[-35,-8],lt:[-32,3],ut:[-30,25],ot:[-28,39],mc:[-14,2.5],md:[0,-7]};
 return finTactics({id:'dust2',name:'Dust2 复刻测试地图',world:W,env:{fog:0xd9c8a4,fn:60,ff:260,top:0x5d8fc4,hor:0xdccfae,sun:0xfff0c8,hs:0xdfe8f5,hg:0x9c8a66,hi:0.62,si:0.72,dir:[0.45,0.8,0.35],radar:{bg:'#15130f',f:[196,178,140]},amb:'wind'},
  spawns:{T:[[-4,49,0],[4,48,0],[-12,50,0],[10,50,0],[-20,49,0]],CT:[[0,-31,Math.PI],[4,-29,Math.PI],[-4,-30,Math.PI],[8,-33,Math.PI],[-6,-33,Math.PI]]},
  buy:{T:[-32,44,14,54],CT:[-8,-38,12,-24]},sites:{A:{x0:24,z0:-46,x1:42,z1:-28},B:{x0:-50,z0:-38,x1:-30,z1:-16}},plant:{A:[33,-37.5],B:[-41.5,-33]},
  tactics:{pts:P,
   T:{plans:[
    {site:'A',groups:[{r:['lh','ld','al','ar','as'],n:3,stage:'lh',nades:[{t:'smoke',to:[39,-27]},{t:'flash',to:[36,-22]}]},{r:['tmid','mid','xbox','cat','sst','as'],n:2,stage:'mid'}]},
    {site:'A',groups:[{r:['tmid','mid','xbox','cat','sst','as'],n:4,stage:'mid',nades:[{t:'flash',to:[30,-36]}]},{r:['lh','ld','al','ar','as'],n:1,stage:'lh'}]},
    {site:'B',groups:[{r:['ot','ut','lt','bte','bs'],n:5,stage:'ut',nades:[{t:'flash',to:[-38,-22]},{t:'smoke',to:[-36,-26]}]}]},
    {site:'B',groups:[{r:['ot','ut','lt','bte','bs'],n:3,stage:'ut',nades:[{t:'smoke',to:[-36,-26]}]},{r:['tmid','mid','md','ctm','bdo','bs'],n:2,stage:'mid'}]},
    {site:'A',groups:[{r:['tmid','mid','md','ctm','ctr','as'],n:3,stage:'mid',nades:[{t:'flash',to:[30,-34]}]},{r:['lh','ld','al','ar','as'],n:2,stage:'lh',nades:[{t:'smoke',to:[38,-26]}]}]},
    {site:'B',groups:[{r:['ot','ut','lt','mc','mid','md','ctm','bdo','bs'],n:3,stage:'lt'},{r:['tmid','mid','md','ctm','bdo','bs'],n:2,stage:'mid'}]}]},
   CT:{posts:{
    A:[{p:[41.5,-50],look:[[39,-20],[18,-27]],nade:{t:'smoke',to:[38,-20],when:'contact'}},{p:[32.5,-42.2],look:[[39,-18],[18,-27]]},{p:[24.6,-35.2],look:[[18,-26],[17,-34]]},{p:[42.8,-28.6],look:[[36,0],[31,23]]}],
    B:[{p:[-49.5,-32],look:[[-35,-12],[-27,-22]]},{p:[-37.5,-38.6],look:[[-35,-12],[-27,-22]]},{p:[-30.5,-37.5],look:[[-35,-13],[-27,-24]]},{p:[-31.5,-20.5],look:[[-35,-13],[-27,-22]],nade:{t:'molotov',to:[-35,-13],when:'B 洞下层'}}],
    M:[{p:[0.5,-10.5],look:[[0,30]]},{p:[-5.5,-10],look:[[-2,40]]},{p:[3.5,-18],look:[[0,-6],[-5,-19]],nade:{t:'smoke',to:[0,-4],when:'contact'}}]},
    post:{A:[[30.5,-45.5,16,-35],[41.5,-49.5,18,-27],[37,-29,16,-35],[24.5,-45,18,-27],[39,-36,39,-16]],B:[[-50,-37.5,-27,-22],[-37.5,-38.8,-35,-13],[-31,-38,-27,-23],[-46,-24,-35,-13],[-31.5,-20,-27,-22]]}}}});}
function mapDepot(){
 const W=new World(96,88),AS=8,CO=7,TL=16,RB=12;
 const F=(a,b,c,d,h,fm,wm)=>W.floor(a,b,c,d,h,fm===undefined?AS:fm,wm===undefined?CO:wm),R=(a,b,c,d,hl,hh,dir,fm,wm,st)=>W.ramp(a,b,c,d,hl,hh,dir,fm===undefined?AS:fm,wm===undefined?CO:wm,st),B=(a,y0,b,c,y1,d,m,o)=>W.box(a,y0,b,c,y1,d,m,o);
 F(-12,26,12,36,0);F(-3,-8,3,26,0);F(-40,-8,36,-2,0);F(-3,-20,3,-8,0);F(-8,-30,8,-20,0);
 F(22,-30,40,-10,0,TL);F(30,-10,36,-8,0,TL);F(8,-20,22,-14,0);F(20,-18,22,-14,0,TL);F(22,-30,40,-27,2.5,TL);R(14,-30,22,-27,0,2.5,1,TL,CO,1);F(8,-27,16,-20,0);
 F(12,22,34,30,0);F(28,-2,34,22,0);F(-40,-30,-22,-12,0,AS,RB);F(-34,-12,-26,-8,0,AS,RB);F(-22,-22,-8,-18,0);F(-34,22,-12,30,0);F(-36,-2,-30,22,0);F(-40,-30,-36,-12,1.2,CO,RB);R(-40,-12,-36,-8,0,1.2,4,CO,RB,1);
 B(22,7,-30,40,7.6,-10,'metalPlate',{});
 const cn=(a,b,c,d,t)=>B(a,0,b,c,2.6,d,'container',{tint:t}),cr=(x,z,s,h,m,y)=>B(x,y||0,z,x+s,(y||0)+h,z+s,m||'crate',{fit:1,pen:1});
 cn(-3,8,0.2,10.4,[0.7,0.25,0.2]);cn(-0.2,14,3,16.4,[0.22,0.4,0.78]);cn(10,-5.4,16,-3,[0.25,0.55,0.35]);cn(-16,-7,-10,-4.6,[0.75,0.6,0.2]);cn(0.2,-16,3,-10,[0.6,0.3,0.2]);cn(28,6,30.4,12,[0.22,0.4,0.78]);cn(-33.4,4,-31,10,[0.7,0.25,0.2]);
 cr(30,-22,2,1.4);B(30,1.4,-22,31.5,2.6,-20.5,'crate',{fit:1,pen:1});cr(36,-16,2.5,1.5,'metalCrate');cr(33,-14,2,1.3);cr(24,-12,2,1.2,'metalCrate');
 cr(-32,-24,2,1.3);cn(-38,-20,-36,-18,[0.85,0.85,0.82]);cr(-27,-28,2,1.4,'metalCrate');W.barrel(-25,-14,0x7c3b22);W.barrel(-24.3,-14.6,0x3a5a7a);W.barrel(-37,-26,0x7c3b22,1.2);W.barrel(-26.5,-27.3,0x3a5a7a);
 cr(-9,31,2,1.3);cr(8,27,2,1.3,'metalCrate');cr(-2,-27,2,1.3);cr(5,-22,1.6,1.2,'metalCrate');
 const Z=(n,a,b,c,d,s)=>W.zone(n,a,b,c,d,s);
 Z('T 出生点',-12,26,12,36);Z('中路',-3,-20,3,26);Z('横向通道',-40,-8,36,-2);Z('警家',-8,-30,8,-20);Z('仓库夹层',22,-30,40,-27,'A');Z('仓库',22,-30,40,-10,'A');Z('仓库南门',30,-10,36,-8,'A');Z('仓库西门',8,-20,22,-14,'A');Z('东巷',12,22,34,30,'A');Z('东侧通道',28,-2,34,22,'A');Z('B 码头',-40,-30,-22,-12,'B');Z('B 大门',-34,-12,-26,-8,'B');Z('B 通道',-22,-22,-8,-18,'B');Z('西巷',-34,22,-12,30,'B');Z('西侧通道',-36,-2,-30,22,'B');
 W.lights.push([31,6,-20,0xffe2b0,6,26],[0,4,4,0xffd9a0,3,18]);
 W.sign('A',33,-9.98,2.6,'s',2.4,1.2);W.sign('B',-30,-11.98,2.6,'s',2.4,1.2,'#1c3f7a');W.sign('A',27.98,2.6,8,'e',2,1);W.sign('B',-35.98,2.6,8,'w',2,1,'#1c3f7a');
 const P={ts:[0,31],mid:[1.5,12],cross:[0,-5],cts:[0,-25],ea:[31,10],wa:[-33,10],ag:[33,-9],as:[31,-19],bg:[-30,-10],bs:[-31,-21],wh:[24,-16]};
 return finTactics({id:'depot',name:'货场 Depot',world:W,env:{fog:0x8f9aa6,fn:40,ff:200,top:0x5a6b80,hor:0xb9a48c,sun:0xffc890,hs:0xc4d0e0,hg:0x55504a,hi:0.62,si:0.6,dir:[-0.5,0.45,0.6],radar:{bg:'#0f1216',f:[150,158,166]},amb:'harbor'},
  spawns:{T:[[-6,31,0],[0,32,0],[6,31,0],[-3,34,0],[3,34,0]],CT:[[0,-25,Math.PI],[4,-26,Math.PI],[-4,-26,Math.PI],[2,-28,Math.PI],[-2,-23,Math.PI]]},
  buy:{T:[-12,26,12,36],CT:[-8,-30,8,-20]},sites:{A:{x0:24,z0:-26,x1:38,z1:-12},B:{x0:-38,z0:-28,x1:-24,z1:-14}},plant:{A:[31,-18],B:[-31,-19]},
  tactics:{pts:P,
   T:{plans:[{site:'A',groups:[{r:['ts','mid','cross','ag','as'],n:3,stage:'cross',nades:[{t:'flash',to:[33,-12]}]},{r:['ts','ea','ag','as'],n:2,stage:'ea'}]},
    {site:'A',groups:[{r:['ts','ea','ag','as'],n:4,stage:'ea',nades:[{t:'smoke',to:[33,-11]}]},{r:['ts','mid','cross','wh','as'],n:1,stage:'cross'}]},
    {site:'B',groups:[{r:['ts','wa','bg','bs'],n:4,stage:'wa',nades:[{t:'flash',to:[-30,-13]}]},{r:['ts','mid','cross','bg','bs'],n:1,stage:'cross'}]},
    {site:'B',groups:[{r:['ts','mid','cross','bg','bs'],n:3,stage:'cross',nades:[{t:'smoke',to:[-30,-11]}]},{r:['ts','wa','bg','bs'],n:2,stage:'wa'}]}]},
   CT:{posts:{A:[{p:[25,-24],look:[[33,-9],[22,-16]]},{p:[38,-13],look:[[33,-9],[22,-16]]},{p:[24,-12.5],look:[[33,-8]]},{p:[37,-25],look:[[33,-10],[22,-16]]}],
    B:[{p:[-25,-25],look:[[-30,-10],[-22,-20]]},{p:[-38,-14.5],look:[[-30,-11],[-22,-20]]},{p:[-26,-15],look:[[-30,-11]]},{p:[-33,-27.5],look:[[-30,-12],[-22,-20]]}],
    M:[{p:[0,-13],look:[[1.5,12]]},{p:[-1.5,-6],look:[[-20,-5],[20,-5]]}]},
    post:{A:[[26,-25,33,-9],[38,-13,22,-16],[24,-12.5,33,-9],[37,-25,22,-16]],B:[[-25,-25,-30,-10],[-38,-14,-30,-11],[-26,-15,-22,-20],[-33,-27.5,-30,-12]]}}}});}
function mapSummit(){
 const W=new World(112,96),SN=10,RK=11,CO=7,TL=16,RB=12;
 const F=(a,b,c,d,h,fm,wm)=>W.floor(a,b,c,d,h,fm===undefined?SN:fm,wm===undefined?RK:wm),R=(a,b,c,d,hl,hh,dir,fm,wm,st)=>W.ramp(a,b,c,d,hl,hh,dir,fm===undefined?SN:fm,wm===undefined?RK:wm,st),B=(a,y0,b,c,y1,d,m,o)=>W.box(a,y0,b,c,y1,d,m,o);
 F(-10,30,10,38,0);F(-4,-10,4,30,0);R(-4,-18,4,-10,0,3,4);F(-14,-30,14,-18,3,CO);R(-4,-34,4,-30,0,3,3);F(-8,-40,8,-34,0);
 F(-30,26,30,32,0);F(-38,-12,-30,32,0);F(-46,-28,-22,-12,0);R(-22,-24,-14,-20,0,3,1);F(-22,-36,-8,-32,0);F(-40,-32,-22,-28,0);
 F(30,-6,38,32,0);F(22,-28,44,-12,3,TL,RB);R(30,-12,38,-6,0,3,4,SN,RB);F(14,-24,22,-20,3,CO);F(8,-36,30,-32,0);R(30,-32,36,-28,0,3,3,SN,RB);
 B(22,7.2,-28,44,7.8,-12,'metalPlate',{});
 const cr=(x,z,s,h,m,y)=>B(x,y||0,z,x+s,(y||0)+h,z+s,m||'crate',{fit:1,pen:1});
 B(-4,0,6,-1,1.6,9,'rock',{});B(1,0,16,4,1.8,19,'rock',{});B(-4,0,22,-1.5,1.4,24,'rock',{});B(-38,0,8,-35,1.7,11,'rock',{});B(34,0,2,37,1.5,5,'rock',{});
 B(-3,3,-27,3,4.6,-23,'metalCrate',{fit:1});cr(-13,-22,2.5,1.2,'crate',3);cr(9,-29,2,1.3,'metalCrate',3);
 B(-38,0,-24,-34,2.6,-20,'container',{tint:[0.85,0.87,0.9]});cr(-30,-16,3,1.4);cr(-44,-18,2,1.4,'metalCrate');W.barrel(-26,-24,0x7c3b22);W.barrel(-25.3,-24.6,0x3a5a7a);
 B(28,3,-22,34,4.1,-20.8,'metalCrate',{});cr(38,-18,2,1.2,'crate',3);cr(26,-15,2,1.1,'crate',3);
 cr(-6,35,2,1.3);cr(5,34,2,1.3,'metalCrate');cr(-4,-39,2,1.3);cr(4,-37,1.6,1.2,'metalCrate');
 const Z=(n,a,b,c,d,s)=>W.zone(n,a,b,c,d,s);
 Z('T 出生点',-10,30,10,38);Z('中路谷地',-4,-18,4,30);Z('站前高台',-14,-34,14,-18);Z('警家',-8,-40,8,-34);Z('南侧公路',-30,26,30,32);Z('西侧山谷