下面交付完整可运行项目。它是**单文件 HTML**（Three.js 通过 CDN 加载），包含 3 张地图（其中 Dust2 为按经典拓扑重做的测试复刻图）、完整爆破模式、经济、Bot、道具、UI 与结算。

**先说明一个重要事实**：本环境没有可用的浏览器/命令行工具，我无法在这里真正启动游戏跑测试。为弥补这一点，我在游戏里内置了自检模式（`?selftest=1`）：自动检查 3 张地图的导航连通性，并用纯 Bot 快速模拟对局。它同样需要你在浏览器里运行。代码没有经过实机验证，可能存在需要修复的缺陷。

### 运行方式

1. 把下方代码块保存为 `index.html`。
2. 用 Chrome / Edge / Firefox 直接打开（需要联网访问 jsdelivr 或 unpkg 加载 three.js）。
3. 选择地图、阵营、Bot 数量与难度后开始。点击画面锁定鼠标。
4. 自检：打开 `index.html?selftest=1`。

### 完整代码（index.html）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>CS · 战术射击 浏览器版</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;overflow:hidden;background:#0b0d0c;color:#e9e6dc;font-family:"Segoe UI","Microsoft YaHei","PingFang SC",sans-serif;user-select:none;-webkit-user-select:none}
#c{position:fixed;inset:0;width:100%;height:100%;display:block}
.ly{position:fixed;inset:0;pointer-events:none}
.hide{display:none!important}
#hud{font-weight:600;text-shadow:0 1px 2px #000}
#radar{position:absolute;left:14px;top:14px;width:200px;height:200px;border-radius:50%;border:2px solid rgba(220,210,180,.5);background:rgba(8,10,9,.6)}
#loc{position:absolute;left:14px;top:218px;width:200px;text-align:center;font-size:14px;color:#f0e6c8;letter-spacing:1px}
#money{position:absolute;left:16px;top:242px;font-size:20px;color:#8fd16a}
#top{position:absolute;top:10px;left:50%;transform:translateX(-50%);text-align:center}
#top .r{display:flex;align-items:center;gap:8px;font-size:26px}
#top .s{min-width:56px;text-align:center;padding:2px 10px;background:rgba(10,12,11,.6);border-radius:3px}
#top .t{color:#e2a54a}#top .ct{color:#6aa7e0}
#clock{font-size:28px;min-width:96px;text-align:center;background:rgba(10,12,11,.7);padding:2px 12px;border-radius:3px;font-variant-numeric:tabular-nums}
#clock.red{color:#ff5a4a}
#alive{font-size:12px;opacity:.8;margin-top:3px}
#feed{position:absolute;right:14px;top:14px;display:flex;flex-direction:column;align-items:flex-end;gap:4px;font-size:14px}
#feed div{background:rgba(10,12,11,.65);padding:3px 9px;border-radius:3px;border-left:3px solid #888}
#feed .t{border-color:#e2a54a}#feed .ct{border-color:#6aa7e0}#feed i{font-style:normal;color:#ffd35a;margin:0 5px}
#vit{position:absolute;left:18px;bottom:16px;display:flex;gap:20px;align-items:flex-end;font-size:34px}
#vit small{font-size:12px;opacity:.7;margin-right:4px}
#vit .low{color:#ff5a4a}
#ammo{position:absolute;right:18px;bottom:16px;text-align:right;font-size:34px}
#ammo small{font-size:18px;opacity:.75}#wname{font-size:14px;opacity:.85}
#inv{position:absolute;right:18px;bottom:100px;text-align:right;font-size:13px;line-height:1.6}
#inv div{opacity:.5}#inv div.on{opacity:1;color:#ffd35a}
#inv span{display:inline-block;width:16px;height:16px;line-height:16px;text-align:center;background:rgba(255,255,255,.14);border-radius:2px;margin-left:6px;font-size:11px}
#xh{position:absolute;left:50%;top:50%;width:0;height:0}
#xh i{position:absolute;background:#3f6;box-shadow:0 0 1px #000}
#xh .l,#xh .r{width:9px;height:2px;top:-1px}#xh .u,#xh .d{width:2px;height:9px;left:-1px}#xh .dot{width:2px;height:2px;left:-1px;top:-1px}
#dmg{position:absolute;left:50%;top:50%;width:360px;height:360px;margin:-180px}
#hint{position:absolute;left:50%;top:62%;transform:translateX(-50%);font-size:16px;background:rgba(10,12,11,.6);padding:5px 14px;border-radius:3px}
#prog{position:absolute;left:50%;top:68%;transform:translateX(-50%);width:300px;height:14px;background:rgba(0,0,0,.6);border:1px solid rgba(255,255,255,.4)}
#progf{height:100%;width:0;background:#ffd35a}#progt{position:absolute;left:0;right:0;top:-20px;text-align:center;font-size:13px}
#banner{position:absolute;left:50%;top:19%;transform:translateX(-50%);text-align:center}
#b1{font-size:34px;letter-spacing:3px}#b2{font-size:16px;opacity:.9;margin-top:6px}
#spec{position:absolute;left:50%;bottom:72px;transform:translateX(-50%);font-size:15px;background:rgba(10,12,11,.6);padding:5px 14px;border-radius:3px}
#buyhint{position:absolute;left:16px;bottom:72px;font-size:14px;color:#f0e6c8}
#c4ico{position:absolute;left:50%;top:70px;transform:translateX(-50%);color:#ff5a4a;font-size:14px;letter-spacing:2px}
#scope{background:radial-gradient(circle at 50% 50%,transparent 0,transparent 34vh,#000 34.5vh)}
#scope:before,#scope:after{content:"";position:absolute;background:#000}
#scope:before{left:0;right:0;top:50%;height:1.5px}#scope:after{top:0;bottom:0;left:50%;width:1.5px}
#flash{background:#fff;opacity:0}#smokeov{background:#b9bcbd;opacity:0}
#hurt{background:radial-gradient(ellipse at center,transparent 45%,rgba(190,10,0,.6) 100%);opacity:0}
.panel{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(6,8,7,.74);z-index:20}
.box{background:linear-gradient(#1d221f,#131715);border:1px solid #3b423c;border-top:3px solid #c79a3c;padding:20px 26px;max-width:96vw;max-height:94vh;overflow:auto;box-shadow:0 12px 50px #000}
h1{font-size:30px;letter-spacing:3px}h1 small{font-size:13px;opacity:.6;letter-spacing:1px;margin-left:8px}
h2{font-size:16px;color:#c79a3c;margin:10px 0 6px;letter-spacing:2px}
h2.t{color:#e2a54a}h2.ct{color:#6aa7e0}
button{font:inherit;color:#e9e6dc;background:#2a322d;border:1px solid #4a544c;padding:7px 16px;cursor:pointer;border-radius:2px}
button:hover{background:#3a463e;border-color:#c79a3c}
button.pri{background:#c79a3c;color:#111;border-color:#e8bd5a;font-weight:700}
button.on{background:#4a5a3c;border-color:#c79a3c}
button:disabled{opacity:.35;cursor:not-allowed}
select,input[type=range]{font:inherit;background:#10130f;color:#e9e6dc;border:1px solid #4a544c;padding:4px 6px}
.row{display:flex;flex-wrap:wrap;gap:14px;align-items:center;margin:10px 0}
.row label{font-size:13px;opacity:.85}
#maps{display:flex;gap:12px;margin:14px 0}
.map{width:250px;background:#171b18;border:2px solid #333a35;padding:8px;cursor:pointer}
.map.on{border-color:#c79a3c;background:#222a22}
.map canvas{width:100%;height:190px;display:block;background:#0c0f0d}
.map b{display:block;margin-top:6px;font-size:15px}.map p{font-size:12px;opacity:.75;margin-top:4px;line-height:1.5}
.help{font-size:12px;opacity:.8;line-height:1.8;margin-top:10px;border-top:1px solid #333a35;padding-top:10px}
.help kbd{background:#2a322d;border:1px solid #4a544c;border-radius:3px;padding:0 5px;font-family:inherit}
table{border-collapse:collapse;width:100%;font-size:14px}
th,td{padding:4px 8px;text-align:center;border-bottom:1px solid #2a302c}
th{font-size:12px;opacity:.7;font-weight:400}td:first-child,th:first-child{text-align:left}
tr.me td{color:#ffd35a}tr.dead td{opacity:.5}
#bgrid{display:grid;grid-template-columns:repeat(6,1fr);gap:10px}
#bgrid h3{font-size:13px;color:#c79a3c;margin-bottom:6px;font-weight:600}
#bgrid button{display:flex;justify-content:space-between;width:100%;margin-bottom:5px;padding:6px 8px;font-size:13px;text-align:left}
#bgrid button i{font-style:normal;color:#8fd16a}#bgrid button.no i{color:#c66}
#bgrid .cat{outline:1px solid #c79a3c;padding:6px;margin:-6px}
#boot{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:#0b0d0c;z-index:50;font-size:15px;text-align:center;line-height:1.9;padding:30px}
#lockhint{position:fixed;left:50%;top:40%;transform:translate(-50%,-50%);background:rgba(10,12,11,.75);padding:12px 26px;font-size:18px;border:1px solid #c79a3c;z-index:15;pointer-events:none}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="hud" class="ly hide">
  <canvas id="radar" width="220" height="220"></canvas>
  <div id="loc"></div><div id="money"></div>
  <div id="top"><div class="r"><span id="sT" class="s t">0</span><span id="clock">1:55</span><span id="sCT" class="s ct">0</span></div><div id="alive"></div></div>
  <div id="c4ico"></div>
  <div id="feed"></div>
  <div id="vit"><div><small>HP</small><span id="hp">100</span></div><div><small>护甲</small><span id="ap">0</span></div></div>
  <div id="ammo"><span id="am">30</span> <small id="ar">/ 90</small><div id="wname"></div></div>
  <div id="inv"></div>
  <div id="xh"><i class="l"></i><i class="r"></i><i class="u"></i><i class="d"></i><i class="dot"></i></div>
  <canvas id="dmg" width="360" height="360"></canvas>
  <div id="hint" class="hide"></div>
  <div id="prog" class="hide"><div id="progf"></div><span id="progt"></span></div>
  <div id="banner" class="hide"><div id="b1"></div><div id="b2"></div></div>
  <div id="spec" class="hide"></div>
  <div id="buyhint" class="hide"></div>
</div>
<div id="scope" class="ly hide"></div>
<div id="flash" class="ly"></div>
<div id="smokeov" class="ly"></div>
<div id="hurt" class="ly"></div>
<div id="lockhint" class="hide">点击画面继续</div>
<div id="buy" class="panel hide"><div class="box" style="width:900px"><h2>购买菜单 <span id="bmoney" style="float:right;color:#8fd16a"></span></h2><div id="bgrid"></div><p style="margin-top:10px;font-size:12px;opacity:.7">先按分类数字键，再按物品数字键；或直接点击。B / Esc 关闭</p></div></div>
<div id="score" class="panel hide" style="background:rgba(6,8,7,.45)"><div class="box" style="width:760px"><div id="sbody"></div></div></div>
<div id="pause" class="panel hide"><div class="box" style="width:460px"><h1>暂停</h1>
  <div class="row"><button id="resume" class="pri">继续</button><button id="restart">重新开始</button><button id="tomenu">返回主菜单</button></div>
  <h2>设置</h2>
  <div class="row"><label>鼠标灵敏度 <input id="sens" type="range" min="0.2" max="3" step="0.05"></label><span id="sensv"></span></div>
  <div class="row"><label>音量 <input id="vol" type="range" min="0" max="1" step="0.05"></label><span id="volv"></span></div>
  <div class="row"><button id="fsbtn">全屏</button></div>
  <div class="help" id="phelp"></div></div></div>
<div id="main" class="panel hide"><div class="box" style="width:860px">
  <h1>CS · 战术射击 <small>浏览器完整版 · 爆破模式</small></h1>
  <div id="maps"></div>
  <div class="row"><label>阵营</label><span id="sides"><button data-s="T">进攻方 T</button> <button data-s="CT">防守方 CT</button> <button data-s="rand">随机</button> <button data-s="spec">纯 Bot 观战</button></span></div>
  <div class="row"><label>每队人数 <select id="size"><option>2</option><option>3</option><option>4</option><option selected>5</option><option>6</option></select></label>
    <label>敌方 Bot <select id="diff"><option value="easy">简单</option><option value="normal" selected>普通</option><option value="hard">困难</option><option value="expert">专家</option></select></label>
    <label>队友 Bot <select id="ally"><option value="easy">简单</option><option value="normal" selected>普通</option><option value="hard">困难</option><option value="expert">专家</option></select></label>
    <label>赛制 <select id="win"><option value="4">先赢 4 回合</option><option value="8" selected>先赢 8 回合</option><option value="13">先赢 13 回合</option></select></label></div>
  <div class="row"><button id="startBtn" class="pri">开始对局</button></div>
  <div class="help" id="mhelp"></div></div></div>
<div id="end" class="panel hide"><div class="box" style="width:780px"><h1 id="etitle"></h1><div id="ebody"></div><div class="row"><button id="again" class="pri">再来一局</button><button id="endmenu">返回主菜单</button></div></div></div>
<div id="boot">加载中…</div>
<script type="module">
const CDNS=['https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js','https://unpkg.com/three@0.160.0/build/three.module.js'];
let THREE=null;
for(const u of CDNS){try{THREE=await import(u);break;}catch(e){console.warn('CDN 失败',u);}}
const $=id=>document.getElementById(id);
function fatal(e){const b=$('boot');b.classList.remove('hide');b.style.zIndex=99;b.innerHTML='<div><h2 style="color:#ff6a5a">运行出错</h2><p>'+String(e&&e.stack||e).replace(/</g,'&lt;')+'</p></div>';console.error(e);}
window.addEventListener('error',e=>fatal(e.error||e.message));
if(!THREE){$('boot').innerHTML='<div><h2>无法加载 three.js</h2><p>本游戏通过 CDN 加载 three.js 渲染库。<br>请确认网络可访问 cdn.jsdelivr.net 或 unpkg.com，然后刷新页面。</p></div>';throw new Error('three.js 加载失败');}

// ===== 0. 基础工具 =====
const TAU=Math.PI*2,DEG=Math.PI/180;
const clamp=(v,a,b)=>v<a?a:v>b?b:v,lerp=(a,b,t)=>a+(b-a)*t,rnd=(a=1,b)=>b===undefined?Math.random()*a:a+Math.random()*(b-a),pick=a=>a[(Math.random()*a.length)|0],hypot=Math.hypot;
const angDiff=(a,b)=>{let d=(a-b)%TAU;if(d>Math.PI)d-=TAU;else if(d<-Math.PI)d+=TAU;return d;};
const fmt=t=>{t=Math.max(0,Math.ceil(t));return((t/60)|0)+':'+String(t%60).padStart(2,'0');};
const setT=(el,s)=>{if(el._t!==s){el._t=s;el.textContent=s;}};

// ===== 1. 音频（全部程序合成）=====
const AU={ctx:null,bufs:{},vol:.7,listener:{x:0,y:0,z:0,yaw:0},
 init(){if(this.ctx)return;const C=window.AudioContext||window.webkitAudioContext;if(!C)return;const c=this.ctx=new C();this.master=c.createGain();this.master.gain.value=this.vol;const comp=c.createDynamicsCompressor();this.master.connect(comp);comp.connect(c.destination);const sr=c.sampleRate;
  const mk=(dur,fn)=>{const n=Math.max(1,(sr*dur)|0),b=c.createBuffer(1,n,sr);fn(b.getChannelData(0),n,sr);return b;};
  const N=n=>{const a=new Float32Array(n);for(let i=0;i<n;i++)a[i]=Math.random()*2-1;return a;};
  const lp=(d,fc)=>{const a=1-Math.exp(-TAU*fc/sr);let y=0;for(let i=0;i<d.length;i++){y+=a*(d[i]-y);d[i]=y;}return d;};
  const hp=(d,fc)=>{const a=1-Math.exp(-TAU*fc/sr);let y=0;for(let i=0;i<d.length;i++){y+=a*(d[i]-y);d[i]-=y;}return d;};
  const norm=d=>{let m=0;for(let i=0;i<d.length;i++)m=Math.max(m,Math.abs(d[i]));if(m>0)for(let i=0;i<d.length;i++)d[i]=d[i]/m*.9;return d;};
  const shot=o=>mk(o.dur,(d,n)=>{const t=i=>i/sr,nz=N(n),a=hp(new Float32Array(nz),1800),b=lp(lp(new Float32Array(nz),o.bright),o.bright),c2=lp(new Float32Array(nz),900);let ph=0;for(let i=0;i<n;i++){ph+=TAU*o.body*(1+2.5*Math.exp(-t(i)/.02))/sr;d[i]=a[i]*o.crack*2.5*Math.exp(-t(i)/.016)+b[i]*2.2*Math.exp(-t(i)/(o.dur*.16))+Math.sin(ph)*o.thud*Math.exp(-t(i)/(o.dur*.14))+c2[i]*o.tail*1.5*Math.exp(-t(i)/(o.dur*.45));}norm(d);});
  const step=(fc,dec,dur,th)=>mk(dur,(d,n)=>{const a=lp(N(n),fc);let ph=0;for(let i=0;i<n;i++){const t=i/sr;d[i]=a[i]*Math.exp(-t/dec)*2;if(th){ph+=TAU*th/sr;d[i]+=Math.sin(ph)*.5*Math.exp(-t/(dec*1.5));}}norm(d);});
  const tone=(dur,f,dec,vol=1)=>mk(dur,(d,n)=>{for(let i=0;i<n;i++){const t=i/sr;d[i]=Math.sin(TAU*f*t)*vol*Math.exp(-t/dec);}});
  const seq=(dur,notes)=>mk(dur,(d,n)=>{for(let i=0;i<n;i++){const t=i/sr;let v=0;for(const [f,st,dec] of notes)if(t>=st)v+=Math.sin(TAU*f*(t-st))*(f>3000?1:.8)*Math.exp(-(t-st)/dec);d[i]=v;}norm(d);});
  const B=this.bufs;
  B.pistol=shot({dur:.35,crack:.9,body:160,bright:5200,thud:.7,tail:.25});B.usp=shot({dur:.3,crack:.35,body:140,bright:2600,thud:.5,tail:.2});B.deagle=shot({dur:.55,crack:1,body:110,bright:4200,thud:1.1,tail:.45});
  B.smg=shot({dur:.3,crack:.8,body:190,bright:6000,thud:.6,tail:.2});B.rifle=shot({dur:.5,crack:1,body:130,bright:4800,thud:1,tail:.4});B.ak=shot({dur:.55,crack:1.1,body:105,bright:4200,thud:1.2,tail:.45});B.m4=shot({dur:.48,crack:1,body:150,bright:5600,thud:.9,tail:.38});
  B.awp=shot({dur:1,crack:1.3,body:70,bright:3600,thud:1.6,tail:.7});B.scout=shot({dur:.7,crack:1.1,body:95,bright:5000,thud:1.2,tail:.5});B.nova=shot({dur:.6,crack:.9,body:90,bright:3000,thud:1.4,tail:.5});
  B.step_sand=[step(900,.03,.16),step(1100,.025,.16),step(800,.035,.16)];B.step_stone=[step(2400,.014,.12,140),step(2000,.016,.12,120),step(2800,.012,.12,160)];B.step_wood=[step(1400,.02,.16,95),step(1200,.024,.16,85)];B.step_metal=[step(3600,.03,.2,320),step(3200,.035,.2,280)];B.step_snow=[step(1600,.045,.2),step(1300,.05,.2)];
  B.click=mk(.07,(d,n)=>{const a=hp(N(n),2500);for(let i=0;i<n;i++){const t=i/sr;d[i]=a[i]*Math.exp(-t/.006)*2+Math.sin(TAU*1900*t)*.5*Math.exp(-t/.01);}norm(d);});
  B.magout=seq(.2,[[900,0,.03],[420,0,.05]]);B.magin=seq(.22,[[600,.06,.04],[1500,.1,.02]]);B.bolt=seq(.26,[[1200,0,.02],[800,.1,.03]]);B.dry=mk(.05,(d,n)=>{const a=hp(N(n),3000);for(let i=0;i<n;i++)d[i]=a[i]*Math.exp(-(i/sr)/.004);norm(d);});
  B.knife=mk(.2,(d,n)=>{const a=hp(N(n),1200);for(let i=0;i<n;i++)d[i]=a[i]*Math.sin(Math.PI*Math.min(1,(i/sr)/.18));norm(d);});B.knifehit=step(700,.03,.14,80);
  B.explode=mk(1.7,(d,n)=>{const t=i=>i/sr,a=lp(N(n),500),b=lp(N(n),2500);let ph=0;for(let i=0;i<n;i++){ph+=TAU*55*(1+1.5*Math.exp(-t(i)/.08))/sr;d[i]=a[i]*3*Math.exp(-t(i)/.5)+b[i]*1.2*Math.exp(-t(i)/.06)+Math.sin(ph)*1.5*Math.exp(-t(i)/.3);}norm(d);});
  B.flashbang=shot({dur:.5,crack:1.6,body:300,bright:8000,thud:.3,tail:.3});B.ring=mk(3,(d,n)=>{for(let i=0;i<n;i++){const t=i/sr;d[i]=Math.sin(TAU*3900*t)*.25*Math.exp(-t/1.1)+Math.sin(TAU*5200*t)*.12*Math.exp(-t/.8);}});
  B.smoke=mk(2.2,(d,n)=>{const a=hp(N(n),3000);for(let i=0;i<n;i++){const t=i/sr;d[i]=a[i]*Math.min(1,t/.15)*Math.exp(-t/.9)*.6;}});
  B.fire=mk(1.6,(d,n)=>{const a=lp(N(n),1800);let p=0;for(let i=0;i<n;i++){const t=i/sr;if(Math.random()<.006)p=1;d[i]=a[i]*.5*(.6+.4*Math.sin(TAU*3*t))+p*(Math.random()*2-1)*.9;p*=.985;}norm(d);});
  B.beep=tone(.09,1050,.03,.8);B.plant=seq(.6,[[1050,0,.03],[1050,.12,.03],[1050,.24,.03],[300,.4,.05]]);B.defuse=seq(.5,[[2000,0,.02],[2000,.1,.02],[700,.25,.08]]);
  B.hit=step(500,.02,.1);B.dink=mk(.25,(d,n)=>{for(let i=0;i<n;i++){const t=i/sr;d[i]=(Math.sin(TAU*2300*t)+Math.sin(TAU*3450*t)*.6)*Math.exp(-t/.05)*.7;}});B.impact=step(3000,.008,.06);B.land=step(400,.04,.2,60);
  B.shell=mk(.08,(d,n)=>{for(let i=0;i<n;i++){const t=i/sr;d[i]=Math.sin(TAU*5200*t)*Math.exp(-t/.015)*.4+Math.sin(TAU*7400*t)*Math.exp(-t/.01)*.3;}});
  B.buy=seq(.25,[[1320,0,.05],[1980,.06,.07]]);B.err=mk(.18,(d,n)=>{for(let i=0;i<n;i++){const t=i/sr;d[i]=(Math.sin(TAU*180*t)>0?.4:-.4)*Math.exp(-t/.1);}});B.pick=seq(.12,[[500,0,.03],[1400,.03,.02]]);
  B.round=seq(.9,[[440,0,.25],[660,.18,.35]]);B.win=seq(1.4,[[523,0,.2],[659,.14,.2],[784,.28,.2],[1047,.42,.5]]);B.lose=seq(1.4,[[440,0,.25],[392,.2,.25],[330,.4,.25],[262,.6,.6]]);
  B.wind=mk(4,(d,n)=>{const a=lp(N(n),420);for(let i=0;i<n;i++){const t=i/sr;d[i]=a[i]*(.6+.4*Math.sin(TAU*t/4));}norm(d);});
 },
 setVol(v){this.vol=v;if(this.master)this.master.gain.value=v;},
 play(name,o={}){if(!this.ctx)return;const B=this.bufs[name];if(!B)return;const s=this.ctx.createBufferSource();s.buffer=Array.isArray(B)?pick(B):B;s.playbackRate.value=o.rate||1;const g=this.ctx.createGain();let v=o.vol??1,pan=0,node=s;const L=this.listener;
  if(o.pos){const dx=o.pos.x-L.x,dz=o.pos.z-L.z,dy=(o.pos.y||0)-L.y,d=hypot(dx,dy,dz),mx=o.range||65;if(d>mx)return;v*=Math.pow(1-d/mx,1.7);pan=clamp((dx*Math.cos(L.yaw)-dz*Math.sin(L.yaw))/Math.max(d,1),-1,1)*.85;if(d>7){const f=this.ctx.createBiquadFilter();f.type='lowpass';f.frequency.value=clamp(20000*Math.exp(-d/26),800,20000);node.connect(f);node=f;}}
  g.gain.value=v;node.connect(g);if(pan&&this.ctx.createStereoPanner){const p=this.ctx.createStereoPanner();p.pan.value=pan;g.connect(p);p.connect(this.master);}else g.connect(this.master);s.start(this.ctx.currentTime+(o.delay||0));},
 loop(name,vol){if(!this.ctx)return null;const s=this.ctx.createBufferSource();s.buffer=this.bufs[name];s.loop=true;const g=this.ctx.createGain();g.gain.value=vol;s.connect(g);g.connect(this.master);s.start();return{s,g};}
};

// ===== 2. 程序纹理 =====
const TEX={};
function vnoise(s,octs){const out=new Float32Array(s*s);let amp=1,tot=0;for(const per of octs){const g=new Float32Array(per*per);for(let i=0;i<g.length;i++)g[i]=Math.random();for(let y=0;y<s;y++)for(let x=0;x<s;x++){const fx=x/s*per,fy=y/s*per,x0=fx|0,y0=fy|0,tx=fx-x0,ty=fy-y0,sx=tx*tx*(3-2*tx),sy=ty*ty*(3-2*ty),x1=(x0+1)%per,y1=(y0+1)%per,a=g[y0*per+x0],b=g[y0*per+x1],c=g[y1*per+x0],d=g[y1*per+x1];out[y*s+x]+=amp*(a+(b-a)*sx+(c-a)*sy+(a-b-c+d)*sx*sy);}tot+=amp;amp*=.5;}for(let i=0;i<out.length;i++)out[i]/=tot;return out;}
function mkTex(name,s,fn){const c=document.createElement('canvas');c.width=c.height=s;fn(c.getContext('2d'),s);const t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.colorSpace=THREE.SRGBColorSpace;t.anisotropy=8;TEX[name]=t;return t;}
function fillNoise(g,s,col,amp,octs=[4,8,16,32,64],col2,amp2=.6){const n=vnoise(s,octs),n2=col2?vnoise(s,[2,4,8]):null,img=g.createImageData(s,s),d=img.data;for(let i=0;i<s*s;i++){const v=(n[i]-.5)*amp,w=n2?(n2[i]-.5)*amp2:0;d[i*4]=clamp(col[0]+v+w*(col2[0]-col[0]),0,255);d[i*4+1]=clamp(col[1]+v+w*(col2[1]-col[1]),0,255);d[i*4+2]=clamp(col[2]+v+w*(col2[2]-col[2]),0,255);d[i*4+3]=255;}g.putImageData(img,0,0);}
function dots(g,s,n,cols,r0,r1,a){for(let i=0;i<n;i++){g.globalAlpha=a*(.4+Math.random()*.6);g.fillStyle=pick(cols);const r=rnd(r0,r1);g.fillRect(rnd(s),rnd(s),r,r);}g.globalAlpha=1;}
function cracks(g,s,n,col){g.strokeStyle=col;g.lineWidth=1;for(let i=0;i<n;i++){let x=rnd(s),y=rnd(s);g.globalAlpha=.2+Math.random()*.3;g.beginPath();g.moveTo(x,y);for(let k=0;k<7;k++){x+=rnd(-14,14);y+=rnd(4,16);g.lineTo(x,y);}g.stroke();}g.globalAlpha=1;}
function bricks(g,s,x,y,w,h,cols,mortar){const bh=h/6,bw=w/3;g.fillStyle=mortar;g.fillRect(x,y,w,h);for(let r=0;r<6;r++)for(let c=-1;c<3;c++){g.fillStyle=pick(cols);g.fillRect(x+c*bw+(r%2)*bw/2+1.5,y+r*bh+1.5,bw-3,bh-3);}}
function buildTextures(){
 mkTex('sand',512,(g,s)=>{fillNoise(g,s,[201,177,131],34,[4,8,16,32,64],[224,202,152],.5);dots(g,s,3000,['#8a744a','#e6d6ac','#a8936a'],1,2.5,.22);});
 mkTex('plaster',512,(g,s)=>{fillNoise(g,s,[208,188,144],38,[4,8,16,32,64],[176,150,108],.65);dots(g,s,1500,['#a08a60','#e8dcc0'],1,3,.2);cracks(g,s,9,'#6e5c3c');for(let i=0;i<3;i++){g.globalAlpha=.5;bricks(g,s,rnd(s-90),rnd(s-70),90,70,['#b08a62','#c49a70','#9c7852'],'#d6c8a4');}g.globalAlpha=1;});
 mkTex('plaster2',512,(g,s)=>{fillNoise(g,s,[214,208,192],30,[4,8,16,32,64],[186,170,140],.7);dots(g,s,1200,['#9a927e','#f2eee2'],1,3,.2);cracks(g,s,7,'#7c7462');});
 mkTex('brick',512,(g,s)=>{bricks(g,s,0,0,s,s,['#b08a62','#c49a70','#9c7852','#b89468','#a8825a'],'#cdbf9c');dots(g,s,2500,['#6e5438','#e0c8a0'],1,3,.18);});
 mkTex('cobble',512,(g,s)=>{fillNoise(g,s,[112,100,84],20);const n=8,c=s/n;for(let j=0;j<n;j++)for(let i=0;i<n;i++){const p=rnd(3,6);g.fillStyle=pick(['#a39a88','#948b7a','#b0a792','#8c8474','#9e9480']);g.beginPath();if(g.roundRect)g.roundRect(i*c+p,j*c+p,c-p*2,c-p*2,9);else g.rect(i*c+p,j*c+p,c-p*2,c-p*2);g.fill();}dots(g,s,2500,['#5e5648','#d0c8b4'],1,2.5,.2);});
 mkTex('paving',512,(g,s)=>{fillNoise(g,s,[186,172,146],26,[4,8,16,32,64],[160,146,120],.5);g.strokeStyle='rgba(90,78,58,.7)';g.lineWidth=3;for(let i=0;i<=2;i++){g.beginPath();g.moveTo(i*s/2,0);g.lineTo(i*s/2,s);g.moveTo(0,i*s/2);g.lineTo(s,i*s/2);g.stroke();}dots(g,s,2500,['#8c7c60','#d8ccb0'],1,3,.18);cracks(g,s,5,'#6e6048');});
 mkTex('concrete',512,(g,s)=>{fillNoise(g,s,[150,150,146],30,[4,8,16,32,64],[120,122,126],.5);dots(g,s,2500,['#70706c','#c8c8c2'],1,3,.2);cracks(g,s,6,'#55554f');for(let i=0;i<10;i++){g.fillStyle='rgba(60,60,56,.12)';g.fillRect(rnd(s),0,rnd(3,10),rnd(s));}});
 mkTex('asphalt',512,(g,s)=>{fillNoise(g,s,[62,64,68],22);dots(g,s,5000,['#3c3e42','#8a8c90'],1,2.5,.3);});
 mkTex('snow',512,(g,s)=>{fillNoise(g,s,[236,241,248],12,[4,8,16,32,64],[208,220,238],.6);dots(g,s,1200,['#ffffff','#c8d6e8'],1,3,.25);});
 mkTex('ice',512,(g,s)=>{fillNoise(g,s,[168,200,222],18,[4,8,16,32],[208,226,238],.6);cracks(g,s,16,'#f2f8fc');});
 mkTex('rock',512,(g,s)=>{fillNoise(g,s,[112,110,106],80,[2,4,8,16,32,64],[150,150,152],.5);cracks(g,s,14,'#3c3a38');});
 mkTex('log',512,(g,s)=>{const n=8,h=s/n;for(let j=0;j<n;j++){const gr=g.createLinearGradient(0,j*h,0,(j+1)*h);gr.addColorStop(0,'#3a2a1a');gr.addColorStop(.25,'#7a5a3a');gr.addColorStop(.6,'#8a6844');gr.addColorStop(1,'#2e2014');g.fillStyle=gr;g.fillRect(0,j*h,s,h);}dots(g,s,2000,['#4a3622','#a08058'],1,3,.2);});
 mkTex('bunker',512,(g,s)=>{fillNoise(g,s,[128,130,126],24,[4,8,16,32,64],[104,106,104],.5);g.fillStyle='rgba(50,52,50,.5)';for(let i=0;i<4;i++)g.fillRect(0,i*s/4,s,2);g.fillStyle='rgba(40,42,40,.6)';for(let j=0;j<4;j++)for(let i=0;i<4;i++){g.beginPath();g.arc(i*s/4+s/8,j*s/4+s/8,3,0,TAU);g.fill();}dots(g,s,2000,['#6a6c68','#a8aaa4'],1,3,.2);});
 mkTex('roof',512,(g,s)=>{fillNoise(g,s,[170,150,118],30,[4,8,16,32,64],[140,120,92],.6);dots(g,s,1500,['#8a7654','#d8c8a4'],1,3,.2);});
 mkTex('tile',512,(g,s)=>{const n=4,c=s/n;for(let j=0;j<n;j++)for(let i=0;i<n;i++){g.fillStyle=(i+j)%2?'#8e908c':'#7c7e7a';g.fillRect(i*c,j*c,c,c);}dots(g,s,2500,['#5a5c58','#b4b6b0'],1,2.5,.18);g.strokeStyle='rgba(40,42,40,.6)';g.lineWidth=2;for(let i=0;i<=n;i++){g.beginPath();g.moveTo(i*c,0);g.lineTo(i*c,s);g.moveTo(0,i*c);g.lineTo(s,i*c);g.stroke();}});
 mkTex('metal',512,(g,s)=>{fillNoise(g,s,[122,126,130],16);g.strokeStyle='rgba(60,64,68,.55)';g.lineWidth=3;for(let i=-s;i<s;i+=22){g.beginPath();g.moveTo(i,0);g.lineTo(i+s,s);g.moveTo(i+s,0);g.lineTo(i,s);g.stroke();}dots(g,s,1500,['#5a3a26','#d0d4d8'],1,3,.22);});
 mkTex('plank',512,(g,s)=>{const n=6,h=s/n;for(let j=0;j<n;j++){g.fillStyle=pick(['#7a6248','#6e5840','#86704e']);g.fillRect(0,j*h,s,h-3);g.fillStyle='#2a2018';g.fillRect(0,(j+1)*h-3,s,3);}dots(g,s,2500,['#4a3a28','#a08c68'],1,3,.2);});
 mkTex('crate',512,(g,s)=>{const n=5,h=s/n;for(let j=0;j<n;j++){g.fillStyle=pick(['#9a7446','#8c683c','#a67e4e']);g.fillRect(0,j*h,s,h-2);g.fillStyle='#4e381e';g.fillRect(0,(j+1)*h-2,s,2);}g.strokeStyle='#6a4c28';g.lineWidth=42;g.strokeRect(21,21,s-42,s-42);g.lineWidth=34;g.beginPath();g.moveTo(40,40);g.lineTo(s-40,s-40);g.stroke();g.strokeStyle='#3e2c16';g.lineWidth=3;g.strokeRect(42,42,s-84,s-84);g.strokeRect(2,2,s-4,s-4);g.fillStyle='#2a2a2a';for(const [x,y] of [[20,20],[s-20,20],[20,s-20],[s-20,s-20],[s/2,20],[s/2,s-20],[20,s/2],[s-20,s/2]]){g.beginPath();g.arc(x,y,5,0,TAU);g.fill();}dots(g,s,2500,['#5a4024','#c09a64'],1,3,.2);});
 mkTex('door',512,(g,s)=>{const n=6,w=s/n;for(let i=0;i<n;i++){g.fillStyle=pick(['#6a4a2c','#5e4026','#74522e']);g.fillRect(i*w,0,w-3,s);g.fillStyle='#2a1c10';g.fillRect((i+1)*w-3,0,3,s);}g.fillStyle='#2c2c2e';for(const y of [70,250,430]){g.fillRect(0,y,s,34);g.fillStyle='#55585c';for(let x=20;x<s;x+=60){g.beginPath();g.arc(x,y+17,7,0,TAU);g.fill();}g.fillStyle='#2c2c2e';}dots(g,s,2500,['#3a2816','#96744a'],1,3,.22);});
 mkTex('container',512,(g,s)=>{fillNoise(g,s,[200,200,200],18);for(let x=0;x<s;x+=32){const gr=g.createLinearGradient(x,0,x+32,0);gr.addColorStop(0,'rgba(0,0,0,.34)');gr.addColorStop(.3,'rgba(255,255,255,.1)');gr.addColorStop(.7,'rgba(255,255,255,.1)');gr.addColorStop(1,'rgba(0,0,0,.34)');g.fillStyle=gr;g.fillRect(x,0,32,s);}dots(g,s,900,['#6a3a22','#5a2a18'],2,7,.35);});
 const soft=(name,fn)=>mkTex(name,128,(g,s)=>{fn(g,s);});
 soft('soft',(g,s)=>{const r=g.createRadialGradient(s/2,s/2,0,s/2,s/2,s/2);r.addColorStop(0,'rgba(255,255,255,1)');r.addColorStop(.4,'rgba(255,255,255,.6)');r.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=r;g.fillRect(0,0,s,s);});
 soft('smoke',(g,s)=>{for(let i=0;i<26;i++){const x=rnd(30,s-30),y=rnd(30,s-30),rr=rnd(14,34),r=g.createRadialGradient(x,y,0,x,y,rr);r.addColorStop(0,'rgba(255,255,255,.5)');r.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=r;g.fillRect(x-rr,y-rr,rr*2,rr*2);}});
 soft('flame',(g,s)=>{const r=g.createRadialGradient(s/2,s*.6,0,s/2,s*.55,s*.5);r.addColorStop(0,'rgba(255,255,235,1)');r.addColorStop(.3,'rgba(255,200,90,.9)');r.addColorStop(.65,'rgba(255,90,20,.5)');r.addColorStop(1,'rgba(255,40,0,0)');g.fillStyle=r;g.fillRect(0,0,s,s);});
 soft('star',(g,s)=>{g.translate(s/2,s/2);for(let i=0;i<6;i++){g.rotate(TAU/6);const r=g.createLinearGradient(0,0,s/2,0);r.addColorStop(0,'rgba(255,250,220,1)');r.addColorStop(1,'rgba(255,170,60,0)');g.fillStyle=r;g.beginPath();g.moveTo(0,-7);g.lineTo(s/2,0);g.lineTo(0,7);g.fill();}const r=g.createRadialGradient(0,0,0,0,0,s*.28);r.addColorStop(0,'rgba(255,255,240,1)');r.addColorStop(1,'rgba(255,190,80,0)');g.fillStyle=r;g.fillRect(-s/2,-s/2,s,s);});
 soft('hole',(g,s)=>{const r=g.createRadialGradient(s/2,s/2,0,s/2,s/2,s/2);r.addColorStop(0,'rgba(8,8,8,1)');r.addColorStop(.28,'rgba(14,12,10,.95)');r.addColorStop(.45,'rgba(40,34,28,.55)');r.addColorStop(1,'rgba(60,50,40,0)');g.fillStyle=r;g.fillRect(0,0,s,s);});
}
function mkSky(top,hor,cloud){const c=document.createElement('canvas');c.width=1024;c.height=512;const g=c.getContext('2d'),gr=g.createLinearGradient(0,0,0,512);gr.addColorStop(0,top);gr.addColorStop(.5,hor);gr.addColorStop(.56,hor);gr.addColorStop(1,'#6b6257');g.fillStyle=gr;g.fillRect(0,0,1024,512);if(cloud)for(let i=0;i<70;i++){const x=rnd(1024),y=rnd(30,235),r=rnd(18,70),rg=g.createRadialGradient(x,y,0,x,y,r);rg.addColorStop(0,`rgba(255,255,255,${rnd(.1,.35)})`);rg.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=rg;g.fillRect(x-r,y-r,r*2,r*2);}const t=new THREE.CanvasTexture(c);t.colorSpace=THREE.SRGBColorSpace;return t;}

// ===== 3. 几何构建器 =====
const _m=new THREE.Matrix4(),_m2=new THREE.Matrix4(),_m3=new THREE.Matrix4(),_v1=new THREE.Vector3(),_v2=new THREE.Vector3(),_q=new THREE.Quaternion(),_e=new THREE.Euler(),_one=new THREE.Vector3(1,1,1),_up=new THREE.Vector3(0,1,0);
const _c3=h=>{const c=new THREE.Color(h);return[c.r,c.g,c.b];};
const sub=(p,q)=>[p[0]-q[0],p[1]-q[1],p[2]-q[2]];
class Geo{
  constructor(rgba){this.p=[];this.n=[];this.u=[];this.c=[];this.i=[];this.k=rgba?4:3;}
  get vc(){return this.p.length/3;}
  v(x,y,z,nx,ny,nz,u,v,c){this.p.push(x,y,z);this.n.push(nx,ny,nz);this.u.push(u,v);this.c.push(c[0],c[1],c[2]);if(this.k===4)this.c.push(c[3]??1);}
  quad(P,U,V,c0,c1,c2,c3,uvs){const ux=U[1]*V[2]-U[2]*V[1],uy=U[2]*V[0]-U[0]*V[2],uz=U[0]*V[1]-U[1]*V[0],l=hypot(ux,uy,uz)||1,nx=ux/l,ny=uy/l,nz=uz/l,b=this.vc;
    const pts=[P,[P[0]+U[0],P[1]+U[1],P[2]+U[2]],[P[0]+U[0]+V[0],P[1]+U[1]+V[1],P[2]+U[2]+V[2]],[P[0]+V[0],P[1]+V[1],P[2]+V[2]]],cs=[c0,c1||c0,c2||c1||c0,c3||c0];
    for(let k=0;k<4;k++){const q=pts[k];let u,v;if(uvs){u=uvs[k][0];v=uvs[k][1];}else if(Math.abs(ny)>.7){u=q[0];v=q[2];}else if(Math.abs(nx)>.7){u=q[2];v=q[1];}else{u=q[0];v=q[1];}this.v(q[0],q[1],q[2],nx,ny,nz,u,v,cs[k]);}
    this.i.push(b,b+1,b+2,b,b+2,b+3);}
  tri(a,b,c,col,out){let ux=b[0]-a[0],uy=b[1]-a[1],uz=b[2]-a[2],vx=c[0]-a[0],vy=c[1]-a[1],vz=c[2]-a[2],nx=uy*vz-uz*vy,ny=uz*vx-ux*vz,nz=ux*vy-uy*vx;if(out&&nx*out[0]+ny*out[1]+nz*out[2]<0){const t=b;b=c;c=t;nx=-nx;ny=-ny;nz=-nz;}const l=hypot(nx,ny,nz)||1,n0=[nx/l,ny/l,nz/l],b0=this.vc;for(const q of[a,b,c])this.v(q[0],q[1],q[2],n0[0],n0[1],n0[2],0,0,col);this.i.push(b0,b0+1,b0+2);}
  aabox(x1,y1,z1,x2,y2,z2,s,c,cb,m=31){const T=c,B=cb||c,dx=x2-x1,dy=y2-y1,dz=z2-z1;
    if(m&1)this.quad([x2,y1,z1],[0,dy,0],[0,0,dz],B,T,T,B,[[z1*s,y1*s],[z1*s,y2*s],[z2*s,y2*s],[z2*s,y1*s]]);
    if(m&2)this.quad([x1,y1,z1],[0,0,dz],[0,dy,0],B,B,T,T,[[z1*s,y1*s],[z2*s,y1*s],[z2*s,y2*s],[z1*s,y2*s]]);
    if(m&4)this.quad([x1,y1,z2],[dx,0,0],[0,dy,0],B,B,T,T,[[x1*s,y1*s],[x2*s,y1*s],[x2*s,y2*s],[x1*s,y2*s]]);
    if(m&8)this.quad([x1,y1,z1],[0,dy,0],[dx,0,0],B,T,T,B,[[x1*s,y1*s],[x1*s,y2*s],[x2*s,y2*s],[x2*s,y1*s]]);
    if(m&16)this.quad([x1,y2,z1],[0,0,dz],[dx,0,0],T,[[x1*s,z1*s],[x1*s,z2*s],[x2*s,z2*s],[x2*s,z1*s]]);
    if(m&32)this.quad([x1,y1,z1],[dx,0,0],[0,0,dz],B,[[x1*s,z1*s],[x2*s,z1*s],[x2*s,z2*s],[x1*s,z2*s]]);}
  tbox(m,x,y,z,sx,sy,sz,col,rx=0,ry=0,rz=0){_e.set(rx,ry,rz);_q.setFromEuler(_e);_m.compose(_v1.set(x,y,z),_q,_one);if(m)_m.premultiply(m);
    const hx=sx/2,hy=sy/2,hz=sz/2,P=(a,b,c)=>{_v2.set(a,b,c).applyMatrix4(_m);return[_v2.x,_v2.y,_v2.z];},a=P(-hx,-hy,-hz),b=P(hx,-hy,-hz),c=P(hx,hy,-hz),d=P(-hx,hy,-hz),e=P(-hx,-hy,hz),f=P(hx,-hy,hz),g=P(hx,hy,hz),h=P(-hx,hy,hz);
    this.quad(b,sub(c,b),sub(f,b),col);this.quad(a,sub(e,a),sub(d,a),col);this.quad(e,sub(f,e),sub(h,e),col);this.quad(a,sub(d,a),sub(b,a),col);this.quad(d,sub(h,d),sub(c,d),col);this.quad(a,sub(b,a),sub(e,a),col);}
  lathe(m,x,y,z,prof,col,seg=8){_m.makeTranslation(x,y,z);if(m)_m.premultiply(m);const ring=(r,y,a)=>{_v2.set(Math.cos(a)*r,y,Math.sin(a)*r).applyMatrix4(_m);return[_v2.x,_v2.y,_v2.z];},n=prof.length,da=TAU/seg;
    for(let j=0;j<n-1;j++){const r0=prof[j][0],y0=prof[j][1],r1=prof[j+1][0],y1=prof[j+1][1];for(let i=0;i<seg;i++){const a0=i*da,a1=a0+da,A=ring(r0,y0,a1),B=ring(r0,y0,a0),C=ring(r1,y1,a1);this.quad(A,sub(B,A),sub(C,A),col);}}
    for(const[idx,up]of[[0,false],[n-1,true]]){const r=prof[idx][0],y=prof[idx][1];if(r<1e-4)continue;const c0=ring(0,y,0);for(let i=0;i<seg;i++){const p0=ring(r,y,i*da),p1=ring(r,y,(i+1)*da);if(up)this.tri(c0,p1,p0,col);else this.tri(c0,p0,p1,col);}}}
  tcyl(m,x,y,z,r1,r2,len,col,axis=2,seg=8){_e.set(axis===2?Math.PI/2:0,0,axis===0?-Math.PI/2:0);_q.setFromEuler(_e);_m2.compose(_v1.set(x,y,z),_q,_one);if(m)_m2.premultiply(m);this.lathe(_m2,0,0,0,[[r1,-len/2],[r2,len/2]],col,seg);}
  ball(x,y,z,r,col,sy=1,seg=10){const pr=[];for(let j=0;j<=6;j++){const t=Math.PI*j/6;pr.push([r*Math.sin(t),-r*Math.cos(t)*sy]);}this.lathe(null,x,y,z,pr,col,seg);}
  limb(a,b,th,col){const d=new THREE.Vector3(b[0]-a[0],b[1]-a[1],b[2]-a[2]),len=d.length();_q.setFromUnitVectors(_up,d.normalize());_m3.compose(_v1.set((a[0]+b[0])/2,(a[1]+b[1])/2,(a[2]+b[2])/2),_q,_one);this.tbox(_m3,0,0,0,th,len,th,col);}
  build(){const g=new THREE.BufferGeometry();g.setAttribute('position',new THREE.Float32BufferAttribute(this.p,3));g.setAttribute('normal',new THREE.Float32BufferAttribute(this.n,3));g.setAttribute('uv',new THREE.Float32BufferAttribute(this.u,2));g.setAttribute('color',new THREE.Float32BufferAttribute(this.c,this.k));g.setIndex(this.i);g.computeBoundingSphere();return g;}
}

// ===== 4. 材质表 =====
const MATS=[],MI={};
function defMat(name,tex,s,o={}){MI[name]=MATS.length;MATS.push({name,tex,s,pen:o.pen||0,rc:o.rc||'#666',snd:o.snd||'stone'});}
defMat('sand','sand',.25,{rc:'#b9a67c',snd:'sand'});defMat('cobble','cobble',.33,{rc:'#8f8a7c'});defMat('paving','paving',.25,{rc:'#a39a86'});defMat('concrete','concrete',.25,{rc:'#8a8d8f'});defMat('asphalt','asphalt',.25,{rc:'#55585c'});
defMat('snow','snow',.2,{rc:'#dfe6ee',snd:'snow'});defMat('ice','ice',.2,{rc:'#a9c7dc'});defMat('tile','tile',.5,{rc:'#9a9a94'});defMat('plank','plank',.5,{rc:'#8a6f52',snd:'wood',pen:1});defMat('rock','rock',.2,{rc:'#6f6e6b'});
defMat('log','log',.4,{rc:'#7a5a3c',snd:'wood',pen:1});defMat('bunker','bunker',.25,{rc:'#77797a'});defMat('crate','crate',1/1.2,{rc:'#9a7446',snd:'wood',pen:1});defMat('wood','door',.5,{rc:'#6a4a2c',snd:'wood',pen:1});
defMat('container','container',1/2.6,{rc:'#4a6a8a',snd:'metal'});defMat('metal','metal',.5,{rc:'#7c8088',snd:'metal'});defMat('plaster','plaster',.25,{rc:'#c9b88c'});defMat('plaster2','plaster2',.25,{rc:'#d4cdb8'});defMat('brick','brick',.3,{rc:'#a8785a'});defMat('roof','roof',.25,{rc:'#000'});

// ===== 5. 物理：碰撞世界 / 射线 =====
const STEP=.55,GRAV=17,JUMP_V=6.3,EYE=1.62,EYE_C=1.12,H_STAND=1.8,H_CROUCH=1.25;
let WORLD=null;const _c=[],_g=[],_q1=[];
class World{
  constructor(half){this.half=half;this.nb=Math.ceil(half*2/4);this.b=[];for(let i=0;i<this.nb*this.nb;i++)this.b.push([]);this.cols=[];this.stamp=0;}
  add(c){c.stamp=0;c.id=this.cols.length;this.cols.push(c);const i1=this.bi(c.x1),i2=this.bi(c.x2),j1=this.bj(c.z1),j2=this.bj(c.z2);for(let j=j1;j<=j2;j++)for(let i=i1;i<=i2;i++)this.b[j*this.nb+i].push(c);return c;}
  bi(x){return clamp(Math.floor((x+this.half)/4),0,this.nb-1);}bj(z){return clamp(Math.floor((z+this.half)/4),0,this.nb-1);}
  q(x1,z1,x2,z2,out){out.length=0;const st=++this.stamp;for(let j=this.bj(z1);j<=this.bj(z2);j++)for(let i=this.bi(x1);i<=this.bi(x2);i++){const bk=this.b[j*this.nb+i];for(let k=0;k<bk.length;k++){const c=bk[k];if(c.stamp!==st){c.stamp=st;out.push(c);}}}return out;}
}
function rampH(c,x,z){let t=c.axis===0?(x-c.x1)/(c.x2-c.x1):(z-c.z1)/(c.z2-c.z1);t=t<0?0:t>1?1:t;return c.y2+c.rise*(c.dir>0?t:1-t);}
const topAt=(c,x,z)=>c.rise?rampH(c,x,z):c.y2;
function free(x,y,z,r=.3,h=1.7){WORLD.q(x-r,z-r,x+r,z+r,_q1);for(const c of _q1){if(x+r<=c.x1||x-r>=c.x2||z+r<=c.z1||z-r>=c.z2)continue;if(c.y1<y+h&&topAt(c,x,z)>y+.05)return false;}return true;}
function moveEntity(e,dt){
  const steps=Math.max(1,Math.ceil(hypot(e.vel.x,e.vel.z)*dt/.2)),sdt=dt/steps,r=e.r;let grounded=false;
  for(let s=0;s<steps;s++){
    e.pos.x+=e.vel.x*sdt;WORLD.q(e.pos.x-r,e.pos.z-r,e.pos.x+r,e.pos.z+r,_c);
    for(const c of _c){if(e.pos.x+r<=c.x1||e.pos.x-r>=c.x2||e.pos.z+r<=c.z1||e.pos.z-r>=c.z2)continue;const top=topAt(c,e.pos.x,e.pos.z);if(top<=e.pos.y+STEP||c.y1>=e.pos.y+e.h)continue;
      e.pos.x=e.pos.x<(c.x1+c.x2)/2?c.x1-r-1e-4:c.x2+r+1e-4;e.vel.x=0;}
    e.pos.z+=e.vel.z*sdt;WORLD.q(e.pos.x-r,e.pos.z-r,e.pos.x+r,e.pos.z+r,_c);
    for(const c of _c){if(e.pos.x+r<=c.x1||e.pos.x-r>=c.x2||e.pos.z+r<=c.z1||e.pos.z-r>=c.z2)continue;const top=topAt(c,e.pos.x,e.pos.z);if(top<=e.pos.y+STEP||c.y1>=e.pos.y+e.h)continue;
      e.pos.z=e.pos.z<(c.z1+c.z2)/2?c.z1-r-1e-4:c.z2+r+1e-4;e.vel.z=0;}
    e.vel.y-=GRAV*sdt;let ny=e.pos.y+e.vel.y*sdt;let g=-100,gs=null;for(const c of _c){if(e.pos.x+r<=c.x1||e.pos.x-r>=c.x2||e.pos.z+r<=c.z1||e.pos.z-r>=c.z2)continue;const top=topAt(c,e.pos.x,e.pos.z);if(top<=e.pos.y+STEP&&top>g){g=top;gs=c;}}
    if(e.vel.y<=0){if(ny<=g){ny=g;e.vel.y=0;grounded=true;}else if(e.onGround&&ny-g<.6){ny=g;e.vel.y=0;grounded=true;}if(gs)e.surf=gs.surf;}
    else for(const c of _c){if(e.pos.x+r<=c.x1||e.pos.x-r>=c.x2||e.pos.z+r<=c.z1||e.pos.z-r>=c.z2)continue;if(c.y1>=e.pos.y+e.h-.01&&c.y1<ny+e.h){ny=c.y1-e.h;e.vel.y=0;}}
    e.pos.y=ny;e.onGround=grounded;
  }
}
const HIT={t:0,c:null,nx:0,ny:1,nz:0,te:0};
function raycast(ox,oy,oz,dx,dy,dz,maxT){
  let best=maxT,bc=null,bnx=0,bny=1,bnz=0,bte=0;const cols=WORLD.cols;
  for(let k=0;k<cols.length;k++){const c=cols[k];let t0=0,t1=best,ax=-1,sg=0,ta,tb,s,inv;
    if(dx>1e-9||dx<-1e-9){inv=1/dx;ta=(c.x1-ox)*inv;tb=(c.x2-ox)*inv;s=-1;if(ta>tb){const q=ta;ta=tb;tb=q;s=1;}if(ta>t0){t0=ta;ax=0;sg=s;}if(tb<t1)t1=tb;if(t0>t1)continue;}else if(ox<c.x1||ox>c.x2)continue;
    const yt=c.y2+(c.rise||0);
    if(dy>1e-9||dy<-1e-9){inv=1/dy;ta=(c.y1-oy)*inv;tb=(yt-oy)*inv;s=-1;if(ta>tb){const q=ta;ta=tb;tb=q;s=1;}if(ta>t0){t0=ta;ax=1;sg=s;}if(tb<t1)t1=tb;if(t0>t1)continue;}else if(oy<c.y1||oy>yt)continue;
    if(dz>1e-9||dz<-1e-9){inv=1/dz;ta=(c.z1-oz)*inv;tb=(c.z2-oz)*inv;s=-1;if(ta>tb){const q=ta;ta=tb;tb=q;s=1;}if(ta>t0){t0=ta;ax=2;sg=s;}if(tb<t1)t1=tb;if(t0>t1)continue;}else if(oz<c.z1||oz>c.z2)continue;
    let t=t0,nx=ax===0?sg:0,ny=ax===1?sg:0,nz=ax===2?sg:0;
    if(c.rise){const len=c.axis===0?c.x2-c.x1:c.z2-c.z1,u0=c.axis===0?(ox-c.x1)/len:(oz-c.z1)/len,du=(c.axis===0?dx:dz)/len,f0=oy-c.y2-c.rise*(c.dir>0?u0:1-u0),fd=dy-c.rise*du*c.dir;
      if(f0+fd*t0>0){if(fd>=0)continue;const ts=-f0/fd;if(ts>t1)continue;t=ts;const g=c.rise/len*c.dir,l=hypot(g,1);nx=c.axis===0?-g/l:0;ny=1/l;nz=c.axis===2?-g/l:0;}}
    if(t<best){best=t;bc=c;bnx=nx;bny=ny;bnz=nz;bte=t1;}}
  if(!bc)return null;HIT.t=best;HIT.c=bc;HIT.nx=bnx;HIT.ny=bny;HIT.nz=bnz;HIT.te=bte;return HIT;
}
const los=(ax,ay,az,bx,by,bz)=>{const dx=bx-ax,dy=by-ay,dz=bz-az,d=hypot(dx,dy,dz);if(d<.05)return true;return!raycast(ax,ay,az,dx/d,dy/d,dz/d,d-.05);};
function groundY(x,z){WORLD.q(x-.05,z-.05,x+.05,z+.05,_q1);let g=-100;for(const c of _q1){if(x<c.x1||x>c.x2||z<c.z1||z>c.z2)continue;const t=topAt(c,x,z);if(t>g)g=t;}return g;}

// ===== 6. 地图构建器 =====
class MapB{
  constructor(key,title,size,o){this.key=key;this.title=title;this.n=size;this.h=size/2;this.o=o;this.wallH=o.wallH;this.top=new Float32Array(size*size).fill(o.wallH);this.tm=new Uint8Array(size*size).fill(MI[o.roof]);this.sm=new Uint8Array(size*size).fill(MI[o.wall]);this.tn=new Uint8Array(size*size);this.tints=[[1,1,1]];this.ramps=[];this.boxes=[];this.zones=[];this.spawns={T:[],CT:[]};this.sites={};this.holds={};this.routes={};this.nades=[];this.lights=[];this.props=new Geo();}
  ti(t){if(!t)return 0;if(typeof t==='number')return t;this.tints.push(t);return this.tints.length-1;}
  _f(x1,z1,x2,z2,y,mt,ms,tn){const n=this.n,h=this.h,a=clamp(Math.round(x1+h),0,n),b=clamp(Math.round(x2+h),0,n),c=clamp(Math.round(z1+h),0,n),d=clamp(Math.round(z2+h),0,n);for(let j=c;j<d;j++)for(let i=a;i<b;i++){const k=j*n+i;this.top[k]=y;this.tm[k]=mt;this.sm[k]=ms;this.tn[k]=tn;}}
  fill(x1,z1,x2,z2,y,top,side,tint){this._f(x1,z1,x2,z2,y,MI[top],MI[side||this.o.wall],this.ti(tint));return this;}
  wall(x1,z1,x2,z2,h,side,tint){this._f(x1,z1,x2,z2,h??this.wallH,MI[this.o.roof],MI[side||this.o.wall],this.ti(tint));return this;}
  ramp(x1,z1,x2,z2,lo,hi,axis,dir,top,side,tint){this.fill(x1,z1,x2,z2,lo,top,side,tint);this.ramps.push({x1,z1,x2,z2,lo,hi,axis,dir,top,side,tint:this.ti(tint)});return this;}
  box(x1,y1,z1,x2,y2,z2,mat,tint,o={}){this.boxes.push({x1,y1,z1,x2,y2,z2,mat,tint:this.ti(tint),...o});return this;}
  zone(name,x1,z1,x2,z2,area,indoor){this.zones.push({name,x1,z1,x2,z2,area,indoor});return this;}
  spawn(team,x,z,yaw){this.spawns[team].push({x,z,yaw});}
  site(k,x1,z1,x2,z2,y,spots){this.sites[k]={k,x1,z1,x2,z2,y,spots};}
  hold(area,x,z,fx,fz){(this.holds[area]||(this.holds[area]=[])).push({x,z,fx,fz});}
  route(name,pts){this.routes[name]=pts;}
  nade(team,type,from,to,cond){this.nades.push({team,type,from,to,cond});}
  light(x,y,z,color,inten,dist){this.lights.push({x,y,z,color,inten,dist});}
  finish(){
    const n=this.n,h=this.h,wd=new World(h),gs={},geo=k=>gs[k]||(gs[k]=new Geo(k==='ao')),used=new Uint8Array(n*n),TOP=this.top,TM=this.tm,SM=this.sm,TN=this.tn;
    for(let j=0;j<n;j++)for(let i=0;i<n;i++){const k=j*n+i;if(used[k])continue;const t=TOP[k],tm=TM[k],sm=SM[k],tn=TN[k];const same=q=>!used[q]&&TOP[q]===t&&TM[q]===tm&&SM[q]===sm&&TN[q]===tn;
      let i2=i+1;while(i2<n&&same(j*n+i2))i2++;let j2=j+1;outer:while(j2<n){for(let a=i;a<i2;a++)if(!same(j2*n+a))break outer;j2++;}
      for(let b=j;b<j2;b++)for(let a=i;a<i2;a++)used[b*n+a]=1;
      const x1=i-h,x2=i2-h,z1=j-h,z2=j2-h,mt=MATS[tm],ms=MATS[sm],c=this.tints[tn];
      wd.add({x1,x2,z1,z2,y1:-14,y2:t,rise:0,pen:mt.pen||0,surf:tm});geo(mt.name).aabox(x1,t,z1,x2,t,z2,mt.s,c,c,16);geo(ms.name).aabox(x1,-14,z1,x2,t,z2,ms.s,c,c,15);}
    // 墙脚/地面接触阴影
    const ao=geo('ao'),H=.9,F=.55,q=(P,U,V,a0,a1)=>ao.quad(P,U,V,[0,0,0,a0],[0,0,0,a0],[0,0,0,a1],[0,0,0,a1]);
    for(let j=0;j<n;j++)for(let i=0;i<n;i++){const t=TOP[j*n+i];if(t>this.wallH-.01)continue;const x0=i-h,x1=x0+1,z0=j-h,z1=z0+1,y=t+.02;
      const N4=(di,dj)=>{const ni=i+di,nj=j+dj;if(ni<0||nj<0||ni>=n||nj>=n)return;const hn=TOP[nj*n+ni];if(hn<=t+.45||hn-t>25)return;
        if(di===1){q([x1-.02,t,z0],[0,0,1],[0,H,0],.45,0);q([x1-F,y,z0],[0,0,1],[F,0,0],0,.3);}
        else if(di===-1){q([x0+.02,t,z1],[0,0,-1],[0,H,0],.45,0);q([x0,y,z1],[0,0,-1],[-F,0,0],.3,0);}
        else if(dj===1){q([x1,t,z1-.02],[-1,0,0],[0,H,0],.45,0);q([x1,y,z1-F],[-1,0,0],[0,0,F],0,.3);}
        else{q([x0,t,z0+.02],[1,0,0],[0,H,0],.45,0);q([x1,y,z0],[-1,0,0],[0,0,F],.3,0);}};
      N4(1,0);N4(-1,0);N4(0,1);N4(0,-1);}
    for(const r of this.ramps){const mt=MATS[MI[r.top]],ms=MATS[MI[r.side||this.o.wall]],c=this.tints[r.tint],dx=r.x2-r.x1,dz=r.z2-r.z1,dy=r.hi-r.lo,g=geo(mt.name),g2=geo(ms.name);
      wd.add({x1:r.x1,x2:r.x2,z1:r.z1,z2:r.z2,y1:r.lo-1,y2:r.lo,rise:dy,axis:r.axis,dir:r.dir,pen:mt.pen||0,surf:MI[r.top]});
      if(r.axis===0){if(r.dir>0)g.quad([r.x1,r.lo,r.z1],[0,0,dz],[dx,dy,0],c);else g.quad([r.x1,r.hi,r.z1],[0,0,dz],[dx,-dy,0],c);
        for(const z of[r.z1,r.z2])g2.tri([r.x1,r.lo,z],[r.x2,r.lo,z],[r.dir>0?r.x2:r.x1,r.hi,z],c,[0,0,z===r.z1?-1:1]);
        const xb=r.dir>0?r.x2:r.x1,zz=r.dir>0?r.z2:r.z1;g2.quad([xb,r.lo,zz],[0,0,r.dir>0?-dz:dz],[0,dy,0],c);}
      else{if(r.dir>0)g.quad([r.x2,r.lo,r.z1],[-dx,0,0],[0,dy,dz],c);else g.quad([r.x2,r.hi,r.z1],[-dx,0,0],[0,-dy,dz],c);
        for(const x of[r.x1,r.x2])g2.tri([x,r.lo,r.z1],[x,r.lo,r.z2],[x,r.hi,r.dir>0?r.z2:r.z1],c,[x===r.x1?-1:1,0,0]);
        const zb=r.dir>0?r.z2:r.z1,xx=r.dir>0?r.x1:r.x2;g2.quad([xx,r.lo,zb],[r.dir>0?dx:-dx,0,0],[0,dy,0],c);}}
    for(const b of this.boxes){const mt=MATS[MI[b.mat]],c=this.tints[b.tint];wd.add({x1:b.x1,x2:b.x2,z1:b.z1,z2:b.z2,y1:b.y1,y2:b.y2,rise:0,pen:mt.pen||0,surf:MI[b.mat]});geo(mt.name).aabox(b.x1,b.y1,b.z1,b.x2,b.y2,b.z2,mt.s,c,c,b.bottom?63:47);}
    geo('props').p=this.props.p;geo('props').n=this.props.n;geo('props').u=this.props.u;geo('props').c=this.props.c;geo('props').i=this.props.i;
    this.group=new THREE.Group();
    for(const k in gs){const m=new THREE.Mesh(gs[k].build(),k==='ao'?new THREE.MeshBasicMaterial({vertexColors:true,transparent:true,depthWrite:false,polygonOffset:true,polygonOffsetFactor:-2,polygonOffsetUnits:-2}):k==='props'?new THREE.MeshLambertMaterial({vertexColors:true}):new THREE.MeshLambertMaterial({map:TEX[MATS[MI[k]].tex],vertexColors:true}));m.castShadow=k!=='ao';m.receiveShadow=true;this.group.add(m);}
    for(const l of this.lights){const pl=new THREE.PointLight(l.color,l.inten,l.dist,2);pl.position.set(l.x,l.y,l.z);this.group.add(pl);}
    this.zones.sort((a,b)=>(a.x2-a.x1)*(a.z2-a.z1)-(b.x2-b.x1)*(b.z2-b.z1));
    // 雷达底图
    const rc=document.createElement('canvas');rc.width=rc.height=n*3;const g=rc.getContext('2d');
    for(let j=0;j<n;j++)for(let i=0;i<n;i++){const k=j*n+i;if(TOP[k]>this.wallH-.01)continue;g.fillStyle=MATS[TM[k]].rc;g.fillRect(i*3,j*3,3,3);}
    g.fillStyle='rgba(30,30,30,.85)';for(const b of this.boxes)if(b.y2-b.y1>=.8&&b.y1<3)g.fillRect((b.x1+h)*3,(b.z1+h)*3,(b.x2-b.x1)*3,(b.z2-b.z1)*3);
    this.radar=rc;this.world=wd;this.skyTex=mkSky(this.o.sky[0],this.o.sky[1],this.o.sky[2]);
    return this;
  }
  zoneAt(x,z){for(const zn of this.zones)if(x>=zn.x1&&x<zn.x2&&z>=zn.z1&&z<zn.z2)return zn;return null;}
  siteAt(x,z){for(const k in this.sites){const s=this.sites[k];if(x>=s.x1&&x<s.x2&&z>=s.z1&&z<s.z2)return s;}return null;}
}

// ===== 7. 三张地图 =====
// ---- Dust2 测试复刻：按经典拓扑重建（T 出生点南、CT 出生点北、A 东北、B 西北、中路居中）----
function buildDust2(){
  const m=new MapB('dust2','炙热沙城 II · 测试复刻',96,{wallH:9,wall:'plaster',roof:'roof',ctSeq:['A','B','LONG','A','B','MID'],sky:['#3d7ccc','#ecdfbb',1],fog:['#dccda6',55,240],sun:[0xfff0d4,3.3,[.5,.8,.3]],hemi:[0xd8e6ff,0xb59c6c,2.0],desc:'经典三线结构复刻：A 大 / A 小 / 中路 / B 洞四路进攻，警家连接 A、B 回防；长距离狙击线、斜坡高低差与狭窄转角。'});
  const S='sand',P='paving',C='cobble',W='plaster';
  // T 出生点 / 通往 A 大
  m.fill(-10,34,10,46,3.5,S);m.ramp(10,36,26,42,2,3.5,0,1,S);m.fill(26,26,42,42,2,S);m.fill(32,21,42,26,2,S);m.fill(35,20,38,21,2,P);
  // A 大 / A 坑 / A 斜坡 / A 包点
  m.fill(32,14,42,20,2,S);m.fill(34,-8,42,14,2,S);m.fill(42,6,47,16,.7,S);m.ramp(42,6,44.5,16,.7,2,0,-1,S);m.ramp(34,-16,42,-8,2,4.5,2,-1,P);m.fill(20,-44,44,-16,4.5,P);
  // 中路 / 中门 / Xbox / A 小
  m.fill(-3,26,3,34,3.5,S);m.fill(-5,14,5,26,2.5,S);m.ramp(-5,6,5,14,0,2.5,2,1,S);m.fill(-5,-6,5,6,0,S);m.fill(-2,-7,1,-6,0,P);m.fill(3,-5,5,-3,1,'crate',W);
  m.fill(5,-6,28,-2,1.9,P,'brick');m.ramp(24,-12,28,-6,1.9,4.5,2,-1,P);m.fill(24,-16,28,-12,4.5,P);
  // 警家 / 警家斜坡
  m.fill(-6,-16,6,-6,0,S);m.fill(-12,-40,6,-16,0,S);m.ramp(6,-28,20,-22,0,4.5,0,1,P);
  // B 包点 / B 门 / B 窗口 / B 平台
  m.fill(-44,-44,-20,-18,.6,S);m.fill(-20,-33,-19,-30,.6,P);m.fill(-20,-26,-19,-24,1.4,P,'brick');m.box(-20,3.5,-26,-19,9,-24,W,0,{bottom:1});
  m.fill(-19,-29,-12,-22,0,S);m.fill(-15,-34,-12,-29,0,S);m.fill(-19,-26,-18,-24,.9,'crate',W);m.ramp(-19,-34,-15,-29,0,.6,0,-1,P);m.fill(-44,-44,-34,-30,1.8,P,'brick');m.ramp(-34,-36,-31,-30,.6,1.8,0,-1,P);
  // B 洞 / 下 B 洞
  m.ramp(-30,-18,-24,-8,.6,2,2,1,C);m.fill(-30,-8,-18,8,2,C);m.fill(-30,8,-22,22,2,C);m.fill(-34,22,-26,42,2,S);m.fill(-26,22,-22,36,2,S);m.ramp(-26,36,-10,42,2,3.5,0,1,S);m.fill(-12,-3,-5,1,0,C);m.ramp(-18,-3,-12,1,0,2,0,-1,C);
  // 箱体掩体
  m.fill(30,-32,32,-30,5.6,'crate',W);m.fill(32,-31,33,-30,6.7,'crate',W);m.fill(20,-44,27,-37,5.2,P,'brick');m.ramp(27,-44,29,-38,4.5,5.2,0,-1,P);m.fill(30,-19,32,-17,5.6,'crate',W);m.fill(40,-30,42,-27,5.7,'crate',W);m.fill(22,-24,23,-23,5.6,'crate',W);
  m.fill(27,-15,28,-14,5.6,'crate',W);m.fill(33,15,35,17,3.3,'crate',W);m.fill(39,-3,41,-1,3.1,'crate',W);m.fill(34,3,35,5,3.1,'crate',W);m.fill(28,30,30,32,3.1,'crate',W);m.fill(39,27,41,29,3.1,'crate',W);
  m.fill(-5,17,-4,19,3.6,'crate',W);m.fill(4,2,5,3,1,'crate',W);m.fill(-5,-2,-4,-1,1.1,'crate',W);m.fill(4,-12,5,-11,1.1,'crate',W);m.fill(-10,-24,-9,-23,1.1,'crate',W);
  m.fill(-31,-33,-29,-31,1.9,'crate',W);m.fill(-24,-27,-23,-26,1.7,'crate',W);m.fill(-38,-27,-36,-25,1.6,'crate',W);m.fill(-44,-44,-42,-42,2.9,'crate',W);m.fill(-34,-22,-33,-21,1.7,'crate',W);
  m.wall(-25,-2,-24,-1,9,'brick');m.fill(-29,5,-28,6,3.1,'crate',W);m.fill(-8,44,-6,46,4.6,'crate',W);m.fill(6,35,8,37,4.6,'crate',W);m.fill(-33,30,-31,32,3.1,'crate',W);
  // 隧道顶 / 门楣 / 双门门扇
  m.box(-30,6,-18,-18,7,22,W,0,{bottom:1});m.box(-30,5.6,-18,-24,6.6,-8,W,0,{bottom:1});m.box(-18,4.4,-3,-5,5.2,1,W,0,{bottom:1});
  m.box(-2,3.4,-7,1,9,-6,W);m.box(35,3.6,20,38,9,21,W);m.box(-20,3.6,-33,-19,9,-30,W);
  m.box(-2,0,-6.6,-1.88,3.3,-5.3,'wood');m.box(.88,0,-7.7,1,3.3,-6.4,'wood');m.box(35,2,19.2,35.12,5.6,20.5,'wood');m.box(37.88,2,20.5,38,5.6,21.8,'wood');m.box(-20.6,.6,-33,-19.3,3.9,-32.88,'wood');m.box(-19.7,.6,-30.12,-18.4,3.9,-30,'wood');
  m.light(-24,5,0,0xffc98a,70,17);m.light(-26,5,15,0xffc98a,60,15);m.light(-27,5,-13,0xffc98a,50,13);m.light(-11,3.8,-1,0xffc98a,35,10);
  // 区域
  m.zone('A包点',20,-44,44,-16,'A').zone('B包点',-44,-44,-20,-18,'B').zone('警家',-12,-40,6,-16,'CT').zone('中路警侧',-6,-16,6,-6,'MID').zone('中门',-2,-7,1,-6,'MID').zone('A斜坡',34,-16,42,-8,'A').zone('A大',34,-8,42,14,'A').zone('A坑',42,6,47,16,'A').zone('长门',35,20,38,21,'A').zone('A门外',26,21,42,42,'A');
  m.zone('A小',24,-16,28,-12,'A').zone('短楼梯',24,-12,28,-6,'A').zone('Xbox',3,-5,5,-3,'MID').zone('A小道',5,-6,28,-2,'MID').zone('中路',-5,-6,5,26,'MID').zone('T出生点',-10,34,10,46,'T').zone('B洞口',-30,-18,-24,-8,'B').zone('B洞',-30,-8,-18,8,'B',1).zone('B洞通道',-30,8,-22,22,'B',1).zone('下B洞',-18,-3,-5,1,'MID',1).zone('B洞外',-34,22,-22,42,'B');
  m.zone('B门',-20,-33,-19,-30,'B').zone('B窗口',-20,-26,-19,-24,'B').zone('B平台',-44,-44,-34,-30,'B').zone('B门通道',-19,-34,-12,-22,'B').zone('警家斜坡',6,-28,20,-22,'A');
  for(const[x,z]of[[-5,40],[0,42],[5,40],[-8,37],[8,37],[2,36],[-3,44],[6,44]])m.spawn('T',x,z,0);
  for(const[x,z]of[[-3,-28],[2,-30],[-8,-32],[0,-36],[4,-24],[-6,-22],[1,-20],[-9,-26]])m.spawn('CT',x,z,Math.PI);
  m.site('A',20,-44,44,-16,4.5,[[31,-29],[24,-34],[36,-36],[26,-40]]);m.site('B',-44,-44,-20,-18,.6,[[-30,-30],[-26,-36],[-36,-32],[-40,-38]]);
  for(const[x,z,fx,fz]of[[26,-31,38,-10],[33,-33,38,-14],[23,-40,36,-16],[38,-40,38,-12],[24,-20,26,-14],[22,-30,10,-25],[40,-22,38,-6],[30,-40,26,-16]])m.hold('A',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[38,8,36.5,22],[44,12,38,-14]])m.hold('LONG',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[-3,-12,0,10],[4,-10,-1,4]])m.hold('MID',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[-37,-38,-27,-16],[-24,-36,-27,-18],[-40,-24,-22,-30],[-30,-29.5,-27,-17],[-22,-22,-27,-17],[-42,-40,-20,-31],[-16,-31,-28,-30],[-22,-40,-27,-18]])m.hold('B',x,z,fx,fz);
  m.route('A_LONG',[[16,39],[30,30],[36.5,23],[36.5,17],[38,5],[38,-10],[38,-18],[30,-28]]);m.route('A_SHORT',[[0,30],[0,16],[2,2],[4,-4],[14,-4],[26,-4],[26,-14],[26,-18],[30,-28]]);
  m.route('B_TUN',[[-18,39],[-30,30],[-26,15],[-24,0],[-27,-10],[-27,-20],[-30,-28]]);m.route('B_MID',[[0,30],[0,5],[0,-9],[-8,-20],[-15,-31],[-23,-31],[-30,-28]]);m.route('B_LOW',[[0,10],[-3,-1],[-10,-1],[-18,-1],[-24,-4],[-27,-14],[-27,-20],[-30,-28]]);
  m.nade('T','smoke',[38,4],[27,-25],'A_LONG').nade('T','flash',[38,2],[37,-20],'A_LONG').nade('T','smoke',[20,-4],[26,-24],'A_SHORT').nade('T','flash',[14,-4],[26,-10],'A_SHORT').nade('T','smoke',[-27,-6],[-21,-31],'B_TUN').nade('T','flash',[-26,-9],[-28,-24],'B_TUN').nade('T','smoke',[0,16],[0,-8],'B_MID');
  m.nade('CT','smoke',[38,6],[36.5,20],'LONG').nade('CT','molotov',[37,0],[36.5,15],'LONG').nade('CT','smoke',[-29,-26],[-27,-17],'B').nade('CT','molotov',[-33,-24],[-27,-13],'B').nade('CT','smoke',[2,-11],[0,0],'MID').nade('CT','flash',[-3,-10],[0,-2],'MID').nade('CT','smoke',[26,-20],[26,-8],'A').nade('CT','he',[27,-24],[27,-4],'A');
  // 装饰：拱门、窗洞、穹顶、棕榈、遮阳棚
  const P2=m.props,pb=(x1,y1,z1,x2,y2,z2,c)=>P2.aabox(x1,y1,z1,x2,y2,z2,1,_c3(c),_c3(c),47),cc=_c3(0xd9c9a0),e=.1,t=.3;
  const arch=(a,b,c,d,y,ax,h)=>{if(ax===0){P2.aabox(a-t,y,c-e,a,y+h+t,d+e,1,cc,cc);P2.aabox(b,y,c-e,b+t,y+h+t,d+e,1,cc,cc);P2.aabox(a-t,y+h,c-e,b+t,y+h+t,d+e,1,cc,cc);for(let k=0;k<3;k++){const s=t*(3-k)*.45;P2.aabox(a,y+h-t*(k+1)*.9,c-e,a+s,y+h-t*k*.9,d+e,1,cc,cc);P2.aabox(b-s,y+h-t*(k+1)*.9,c-e,b,y+h-t*k*.9,d+e,1,cc,cc);}}
    else{P2.aabox(c-e,y,a,d+e,y+h+t,b,1,cc,cc);P2.aabox(c-e,y,b,d+e,y+h+t,b+t,1,cc,cc);P2.aabox(c-e,y+h,a,d+e,y+h+t,b+t,1,cc,cc);for(let k=0;k<3;k++){const s=t*(3-k)*.45;P2.aabox(c-e,y+h-t*(k+1)*.9,a,d+e,y+h-t*k*.9,a+s,1,cc,cc);P2.aabox(c-e,y+h-t*(k+1)*.9,b-s,d+e,y+h-t*k*.9,b,1,cc,cc);}}};
  arch(-2,1,-7,-6,0,0,3.4);arch(35,38,20,21,2,0,3.6);arch(-33,-30,-20,-19,.6,1,3.6);arch(-26,-24,-20,-19,1.4,1,2);arch(-30,-22,8,9,2,0,3.4);arch(-22,-18,22,23,2,0,3.4);arch(-3,3,26,27,2.5,0,3.2);
  for(let x=22;x<42;x+=4)pb(x,6.6,-44.06,x+1.4,8.2,-44,0x2b241b);for(let z=-6;z<12;z+=5){pb(33.94,4.6,z,34,6.2,z+1.3,0x2b241b);pb(42,4.6,z,42.06,6.2,z+1.3,0x2b241b);}
  for(let x=-42;x<-22;x+=4)pb(x,3.4,-18.06,x+1.4,5,-18,0x2b241b);for(let z=-40;z<-20;z+=5)pb(-20,3.6,z,-19.94,5.2,z+1.3,0x2b241b);for(let x=-10;x<4;x+=4)pb(x,3.2,46,x+1.4,4.8,46.06,0x2b241b);for(let z=28;z<40;z+=4)pb(42,4.2,z,42.06,5.8,z+1.3,0x2b241b);
  const dome=(x,z,r)=>P2.lathe(null,x,9,z,[[r,0],[r,.9],[r*.86,r*.5],[r*.5,r*.85],[0,r]],_c3(0xdccfa8),12);
  dome(18,8,3.4);dome(-14,10,2.8);dome(16,-46,2.4);dome(-10,-2,2.2);dome(38,30,2.6);
  pb(40,9,-47,42,16,-45,0xd4c49a);P2.ball(41,16.6,-46,.9,_c3(0xc8a85a));
  pb(-47,9,-6,-45,15,-4,0xd4c49a);P2.ball(-46,15.6,-5,.9,_c3(0xc8a85a));
  const palm=(x,y,z)=>{P2.tcyl(null,x,y+3,z,.16,.12,6,_c3(0x6b5334),1,6);for(let k=0;k<7;k++){const a=k/7*TAU;P2.tbox(null,x+Math.cos(a)*1.1,y+6,z+Math.sin(a)*1.1,2.4,.05,.5,_c3(0x3f6b2c),0,-a,.35);}};
  palm(-9,3.5,45);palm(43,4.5,-20);palm(-43,.6,-20);palm(8,3.5,45);
  const aw=(x,y,z,sx,sz,c,rx,ry=0)=>P2.tbox(null,x,y,z,sx,.06,sz,_c3(c),rx,ry);
  aw(-4,6.3,45.4,4,1.7,0xa33a2a,.35);aw(4,6.3,45.4,4,1.7,0x2f5f8a,.35);aw(43.4,6.6,-22,1.7,5,0xb88a2a,0,.35);aw(-43.4,3.4,-28,1.7,5,0x8a3a6a,0,-.35);aw(33.5,6.4,6,1.7,5,0x3a7a5a,0,.35);
  for(let i=0;i<26;i++){const x=rnd(-46,46),z=rnd(-46,46),k=(Math.floor(z+48))*96+Math.floor(x+48);if(m.top[k]<8.9)continue;pb(x,9,z,x+rnd(.8,2.4),9+rnd(.5,1.8),z+rnd(.8,2.4),pick([0xcdbb92,0xb8a47c,0xd8c8a0]));}
  return m;
}
// ---- 货运港：近距离、密集掩体、集装箱堆场 + 仓库，天桥横跨中路 ----
function buildPort(){
  const m=new MapB('port','货运港',88,{wallH:7.5,wall:'concrete',roof:'concrete',ctSeq:['A','B','MID','A','B'],sky:['#4f6078','#d2bfa4',1],fog:['#9aa3ad',40,200],sun:[0xffe0bc,2.5,[.6,.55,-.45]],hemi:[0xc8d6e8,0x6a6660,1.9],desc:'近距离快节奏：集装箱堆场（A）与仓库（B）双包点，中路被天桥横跨，掩体密集、交火距离短。'});
  const A='asphalt',C='concrete',T='tile',K='crate',R=[.78,.26,.2],Bl=[.25,.42,.7],Gn=[.3,.55,.36],Or=[.85,.5,.2],Gy=[.6,.62,.64];
  m.fill(-8,28,8,40,0,A);m.fill(8,20,30,32,0,A);m.fill(24,-4,34,20,0,A);m.fill(16,-32,40,-4,0,C);m.fill(10,-32,16,-24,0,C);
  m.fill(-4,-28,4,28,0,A);m.wall(-4,12,2,14);m.wall(-2,-14,4,-12);m.fill(4,-9,16,-3,0,C);
  m.fill(-30,20,-8,32,0,A);m.fill(-36,0,-26,20,0,A);m.fill(-40,-32,-14,0,0,T,'concrete');m.box(-40,6,-32,-14,6.5,0,'metal',0,{bottom:1});m.wall(-33,0,-29,1);m.fill(-14,-32,-10,-24,0,C);m.fill(-14,-10,-4,-4,0,T);m.fill(-10,-40,10,-28,0,C);
  // 天桥
  m.ramp(-22,-8,-14,-5,0,3.4,0,1,'metal');m.box(-14,3,-8,16,3.4,-5,'metal',0,{bottom:1});m.fill(16,-8,19,-5,3.4,'container',Bl);m.ramp(16,-14,19,-8,0,3.4,2,1,'metal');
  // 集装箱与货箱
  const ct=(x1,z1,x2,z2,h,c,y=0)=>m.box(x1,y,z1,x2,y+h,z2,'container',c);
  ct(20,-28,22,-22,2.6,R);ct(27,-22,29,-16,2.6,Bl);ct(27,-22,29,-16,2.6,Bl,2.6);ct(33,-30,39,-28,2.6,Gn);ct(34,-14,36,-8,2.6,Or);ct(24,-12,26,-10,2.6,Gy);
  ct(-3,2,-1,8,2.6,Gy);ct(1,-8,3,-2,2.6,R);ct(14,22,20,24,2.6,Gn);ct(22,26,24,32,2.6,Or);ct(24,6,26,12,2.6,Bl);ct(32,10,34,16,2.6,R);
  ct(-20,22,-14,24,2.6,Bl);ct(-28,26,-26,32,2.6,R);ct(-36,8,-34,14,2.6,Or);ct(-28,4,-26,10,2.6,Gn);ct(-30,-24,-24,-22,2.6,Gy);
  m.fill(-34,-28,-33,-12,2.4,K,C);m.fill(-26,-20,-25,-8,2.4,K,C);m.fill(-22,-30,-20,-28,1.1,K,C);m.fill(-38,-6,-36,-4,1.1,K,C);m.fill(-18,-16,-17,-15,1.1,K,C);m.fill(-30,-14,-29,-13,1.1,K,C);
  m.fill(-6,30,-4,32,1.1,K,C);m.fill(4,-38,6,-36,1.1,K,C);m.fill(-8,-36,-6,-34,1.1,K,C);m.fill(30,-26,31,-25,1.1,K,C);m.fill(21,-20,22,-19,1.1,K,C);
  m.light(-30,5,-20,0xfff0d0,90,22);m.light(-22,5,-8,0xfff0d0,70,18);
  m.zone('T出生点',-8,28,8,40,'T').zone('CT出生点',-10,-40,10,-28,'CT').zone('A货场',16,-32,40,-4,'A').zone('A长巷',24,-4,34,20,'A').zone('A连接',10,-32,16,-24,'A').zone('A小道',4,-9,16,-3,'MID').zone('中路',-4,-28,4,28,'MID').zone('B仓库',-40,-32,-14,0,'B',1).zone('B巷',-36,0,-26,20,'B').zone('B小道',-14,-10,-4,-4,'MID').zone('T东院',8,20,30,32,'T').zone('T西院',-30,20,-8,32,'T');
  for(const[x,z]of[[-4,34],[0,36],[4,34],[-6,31],[6,31],[2,30],[-2,38],[5,38]])m.spawn('T',x,z,0);
  for(const[x,z]of[[-4,-34],[0,-36],[4,-34],[-7,-31],[7,-31],[2,-30],[-2,-38],[6,-38]])m.spawn('CT',x,z,Math.PI);
  m.site('A',18,-30,38,-8,0,[[30,-20],[25,-26],[35,-24],[24,-16]]);m.site('B',-38,-28,-18,-6,0,[[-30,-16],[-24,-26],[-36,-22],[-30,-10]]);
  for(const[x,z,fx,fz]of[[24,-30,29,0],[30,-24,29,0],[36,-26,34,10],[21,-14,10,-6],[18,-27,10,-28],[34,-6,29,-4]])m.hold('A',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[-36,-30,-31,2],[-24,-30,-31,2],[-22,-8,-10,-7],[-38,-6,-31,2],[-20,-20,-12,-7],[-12,-28,-24,-28]])m.hold('B',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[3,-20,3,10],[-3,-16,-3,6]])m.hold('MID',x,z,fx,fz);
  m.route('A_LONG',[[14,26],[28,16],[29,-2],[30,-10]]);m.route('A_SHORT',[[0,24],[3,14],[3,0],[10,-6],[20,-12]]);m.route('B_ALLEY',[[-14,26],[-31,16],[-31,2],[-32,-4]]);m.route('B_SHORT',[[0,24],[-3,14],[-3,-6],[-12,-7],[-22,-12]]);m.route('GANTRY',[[0,20],[3,0],[10,-6],[17.5,-12],[17.5,-6.5],[-12,-6.5],[-18,-10]]);
  m.nade('T','smoke',[29,2],[22,-24],'A_LONG').nade('T','flash',[29,-2],[30,-18],'A_LONG').nade('T','flash',[3,0],[10,-6],'A_SHORT').nade('T','smoke',[10,-6],[20,-20],'A_SHORT').nade('T','smoke',[-31,4],[-24,-28],'B_ALLEY').nade('T','flash',[-31,2],[-30,-10],'B_ALLEY').nade('T','flash',[-3,-4],[-12,-7],'B_SHORT').nade('T','smoke',[-12,-7],[-20,-16],'B_SHORT');
  m.nade('CT','smoke',[30,-10],[29,10],'A').nade('CT','molotov',[30,-8],[29,4],'A').nade('CT','smoke',[-32,-6],[-31,8],'B').nade('CT','smoke',[-22,-12],[-10,-7],'B').nade('CT','flash',[0,-18],[0,0],'MID').nade('CT','smoke',[18,-12],[10,-6],'A');
  const P=m.props,pb=(x1,y1,z1,x2,y2,z2,c)=>P.aabox(x1,y1,z1,x2,y2,z2,1,_c3(c),_c3(c),47);
  // 龙门吊 / 灯杆 / 护栏
  for(const[x,z]of[[30,36],[-34,-38],[36,-38]]){const c=0xd8a020;pb(x-1,0,z-1,x+1,26,z+1,c);pb(x-9,24,z-1,x+9,26,z+1,c);pb(x-9,22,z-.4,x-8,24,z+.4,c);pb(x+8,22,z-.4,x+9,24,z+.4,c);}
  for(const[x,z]of[[-9,-20],[9,4],[-10,16],[12,-10]]){pb(x-.12,0,z-.12,x+.12,9,z+.12,0x3a3e42);pb(x-.5,9,z-.2,x+.5,9.3,z+.2,0xe8e4d0);}
  for(let x=-14;x<16;x+=2){pb(x,3.4,-8.06,x+.08,4.4,-8,0xd8a020);pb(x,3.4,-5,x+.08,4.4,-4.94,0xd8a020);}pb(-14,4.3,-8.06,16,4.4,-8,0xd8a020);pb(-14,4.3,-5,16,4.4,-4.94,0xd8a020);
  for(let i=0;i<40;i++){const x=rnd(-43,43),z=rnd(-43,43),k=(Math.floor(z+44))*88+Math.floor(x+44);if(m.top[k]<7.4)continue;const c=pick([0x8a2a22,0x2a4a7a,0x3a6a44,0xa86a22,0x777a7e]);P.aabox(x,7.5,z,x+rnd(2,6),7.5+rnd(2.6,5.2),z+rnd(2,3),1,_c3(c),_c3(c),47);}
  return m;
}
// ---- 雪岭哨所：远距离、高低差、瞭望塔与冰河中路 ----
function buildAlpine(){
  const m=new MapB('alpine','雪岭哨所',96,{wallH:10,wall:'rock',roof:'snow',ctSeq:['A','B','MID','A','B'],sky:['#3a74c8','#e2ecf6',1],fog:['#dde7f1',45,230],sun:[0xffffff,2.9,[.4,.75,-.5]],hemi:[0xe2efff,0x9aa6b6,2.2],desc:'远距离与高低差：A 高地（公路 / 木桥两路）、B 地下掩体（沟 / 阶梯两路），冰河中路贯穿南北，瞭望塔俯瞰中路。'});
  const S='snow',I='ice',R='rock',P='plank',B='bunker',K='crate',L='log';
  m.fill(-12,30,12,44,0,S);m.fill(-6,10,6,30,0,S);m.ramp(-6,-4,6,10,-2,0,2,1,S);m.fill(-6,-20,6,-4,-2,I);m.ramp(-4,-28,4,-20,-2,0,2,-1,S);m.fill(-10,-44,10,-28,0,S);
  m.fill(20,-34,42,-4,4,S);m.fill(12,22,38,34,0,S);m.fill(32,-8,40,22,0,S);m.ramp(32,-8,40,10,0,4,2,-1,S);m.ramp(6,-10,20,-5,-2,4,0,1,P);m.fill(10,-40,20,-34,0,S);m.ramp(20,-40,28,-34,0,4,0,1,S);m.fill(28,-40,32,-34,4,S);
  m.fill(-40,-34,-18,-8,-3,B);m.box(-40,1.6,-34,-18,2.2,-8,B,0,{bottom:1});m.fill(-38,22,-12,34,0,S);m.ramp(-38,-8,-30,22,-3,0,2,1,R);m.ramp(-18,-14,-6,-9,-3,-2,0,1,R);m.fill(-18,-40,-10,-34,0,S);m.ramp(-24,-40,-18,-34,-3,0,0,-1,R);m.fill(-28,-40,-24,-34,-3,B);
  m.fill(6,10,10,14,3,P,L);m.ramp(6,14,10,22,0,3,2,-1,P);m.fill(6,22,12,26,0,S);
  // 掩体
  m.fill(-1,-13,1,-11,-1,R);m.fill(3,16,4,17,1.1,K,L);m.fill(-5,4,-4,5,1.1,K,L);m.fill(3,-24,4,-23,1.1,K,L);m.fill(-6,-18,-5,-17,-.9,K,L);m.fill(0,36,2,38,1.1,K,L);m.fill(-9,-38,-8,-37,1.1,K,L);m.fill(8,-36,9,-35,1.1,K,L);
  m.fill(30,-30,36,-26,7.5,L,L);m.fill(26,-22,28,-20,5.1,K,L);m.fill(34,-14,36,-12,5.1,K,L);m.fill(22,-8,24,-6,5.1,K,L);m.fill(38,-24,40,-22,5.1,K,L);m.fill(34,2,36,4,1.1,K,L);m.fill(20,-26,21,-25,5.1,K,L);
  m.wall(-30,-22,-28,-20,10,B);m.wall(-24,-14,-23,-13,10,B);m.fill(-34,-18,-32,-16,-1.9,K,B);m.fill(-26,-26,-24,-24,-1.9,K,B);m.fill(-36,-28,-34,-26,-1.9,K,B);m.fill(-22,-20,-21,-19,-1.9,K,B);m.fill(-38,-12,-37,-11,-1.9,K,B);
  m.fill(-34,6,-32,8,1.1,K,L);m.fill(-20,26,-18,28,1.1,K,L);
  m.light(-30,1,-21,0xdfeaff,80,20);m.light(-24,1,-11,0xdfeaff,70,18);m.light(-36,1,-30,0xdfeaff,50,12);
  m.zone('T出生点',-12,30,12,44,'T').zone('CT出生点',-10,-44,10,-28,'CT').zone('冰河',-6,-20,6,-4,'MID').zone('中路',-6,-4,6,30,'MID').zone('瞭望塔',6,10,10,22,'MID').zone('A高地',20,-34,42,-4,'A').zone('A公路',32,-8,40,22,'A').zone('东侧公路',12,22,38,34,'T').zone('A木桥',6,-10,20,-5,'MID').zone('警家A坡',10,-40,32,-34,'A');
  m.zone('B掩体',-40,-34,-18,-8,'B',1).zone('B沟',-38,-8,-30,22,'B').zone('西侧公路',-38,22,-12,34,'T').zone('B阶梯',-18,-14,-6,-9,'MID').zone('警家B坡',-28,-40,-10,-34,'B');
  for(const[x,z]of[[-5,37],[0,39],[5,37],[-9,34],[9,34],[2,33],[-3,42],[7,42]])m.spawn('T',x,z,0);
  for(const[x,z]of[[-4,-36],[0,-38],[4,-36],[-7,-32],[7,-32],[2,-30],[-2,-42],[6,-42]])m.spawn('CT',x,z,Math.PI);
  m.site('A',22,-32,40,-6,4,[[27,-20],[38,-20],[30,-12],[26,-28]]);m.site('B',-38,-32,-20,-10,-3,[[-33,-20],[-25,-22],[-34,-30],[-24,-16]]);
  for(const[x,z,fx,fz]of[[24,-30,36,0],[38,-8,36,8],[22,-12,8,-8],[30,-24,30,-36],[37,-20,36,0],[26,-8,8,-8]])m.hold('A',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[-36,-30,-34,-8],[-22,-30,-34,-10],[-22,-12,-8,-11],[-36,-12,-34,0],[-30,-26,-26,-36],[-20,-20,-10,-12]])m.hold('B',x,z,fx,fz);
  for(const[x,z,fx,fz]of[[-3,-24,0,10],[4,-22,0,0]])m.hold('MID',x,z,fx,fz);
  m.route('A_ROAD',[[16,28],[36,24],[36,6],[36,-10],[30,-16]]);m.route('A_BRIDGE',[[0,24],[0,4],[2,-8],[14,-7.5],[24,-14]]);m.route('B_TRENCH',[[-16,28],[-34,22],[-34,2],[-34,-12],[-30,-18]]);m.route('B_STAIRS',[[0,24],[0,2],[-2,-10],[-12,-11.5],[-22,-16]]);
  m.nade('T','smoke',[36,4],[28,-22],'A_ROAD').nade('T','flash',[36,2],[36,-16],'A_ROAD').nade('T','flash',[2,-6],[14,-7],'A_BRIDGE').nade('T','smoke',[14,-7.5],[24,-24],'A_BRIDGE').nade('T','smoke',[-34,0],[-24,-30],'B_TRENCH').nade('T','flash',[-34,-2],[-32,-16],'B_TRENCH').nade('T','flash',[-2,-8],[-12,-11],'B_STAIRS').nade('T','smoke',[-12,-11.5],[-22,-22],'B_STAIRS');
  m.nade('CT','smoke',[36,-6],[36,8],'A').nade('CT','molotov',[36,-8],[36,2],'A').nade('CT','smoke',[22,-12],[12,-7.5],'A').nade('CT','smoke',[-32,-10],[-34,0],'B').nade('CT','molotov',[-33,-12],[-34,-2],'B').nade('CT','flash',[0,-22],[0,-6],'MID').nade('CT','smoke',[-22,-14],[-12,-11.5],'B');
  const P2=m.props,pb=(x1,y1,z1,x2,y2,z2,c)=>P2.aabox(x1,y1,z1,x2,y2,z2,1,_c3(c),_c3(c),47),pine=(x,y,z,s)=>{P2.tcyl(null,x,y+.9*s,z,.12*s,.1*s,1.8*s,_c3(0x4a3626),1,5);for(let k=0;k<3;k++)P2.tcyl(null,x,y+(1.6+k*1.3)*s,z,(1.7-k*.45)*s,0,2*s,_c3(k%2?0x2f4a33:0x38573c),1,7);P2.tcyl(null,x,y+(3.9)*s,z,.9*s,0,.9*s,_c3(0xeef3f8),1,7);};
  for(let i=0;i<150;i++){const x=rnd(-47,47),z=rnd(-47,47),k=(Math.floor(z+48))*96+Math.floor(x+48);if(m.top[k]<9.9)continue;pine(x,10,z,.8+Math.random()*.8);}
  for(let i=0;i<10;i++){const a=i/10*TAU,r=140+Math.random()*60,h=40+Math.random()*50;P2.tcyl(null,Math.cos(a)*r,0,Math.sin(a)*r,60+Math.random()*40,0,h,_c3(0x8a94a2),1,7);P2.tcyl(null,Math.cos(a)*r,h*.55,Math.sin(a)*r,26,0,h*.5,_c3(0xf2f6fa),1,7);}
  // 瞭望塔 / 小屋屋顶 / 桥栏
  for(const[x,z]of[[6,10],[10,10],[6,14],[10,14]])pb(x-.1,3,z-.1,x+.1,5.6,z+.1,0x4a3626);pb(5.7,5.6,9.7,10.3,5.8,14.3,0x3a2a1c);P2.aabox(5.6,5.8,9.6,10.4,6,14.4,1,_c3(0xeef3f8),_c3(0xeef3f8),47);pb(6,3,10,10,3.9,10.08,0x4a3626);pb(6,3,13.92,10,3.9,14,0x4a3626);pb(9.92,3,10,10,3.9,14,0x4a3626);
  P2.aabox(29.6,7.5,-30.4,36.4,7.9,-25.6,1,_c3(0xeef3f8),_c3(0xeef3f8),47);for(let x=6;x<20;x+=2){pb(x,-.2,-10.08,x+.1,1.6,-10,0x4a3626);pb(x,-.2,-5,x+.1,1.6,-4.92,0x4a3626);}
  return m;
}
const MAPS={dust2:buildDust2(),port:buildPort(),alpine:buildAlpine()};
for(const k in MAPS){MAPS[k].finish();MAPS[k].nav=buildNav(MAPS[k]);}

// ===== 8. 导航网格与 A* =====
function buildNav(mp){
  const n=mp.n,h=mp.h,wd=mp.world,NX=[],NY=[],NZ=[],first=new Int32Array(n*n).fill(-1),cnt=new Uint8Array(n*n),tmp=[];WORLD=wd;
  for(let j=0;j<n;j++)for(let i=0;i<n;i++){const cx=i-h+.5,cz=j-h+.5,k=j*n+i;wd.q(cx-.05,cz-.05,cx+.05,cz+.05,tmp);const hs=[];for(const c of tmp){if(cx<c.x1||cx>c.x2||cz<c.z1||cz>c.z2)continue;const t=topAt(c,cx,cz);if(t<-13)continue;let f=false;for(const v of hs)if(Math.abs(v-t)<.05)f=true;if(!f)hs.push(t);}
    for(const y of hs)if(free(cx,y,cz)){if(first[k]<0)first[k]=NX.length;cnt[k]++;NX.push(cx);NY.push(y);NZ.push(cz);}}
  const N=NX.length,adj=new Array(N),pen=new Float32Array(N);
  const at=(i,j,y)=>{if(i<0||j<0||i>=n||j>=n)return-1;const k=j*n+i;for(let a=first[k];a>=0&&a<first[k]+cnt[k];a++)if(Math.abs(NY[a]-y)<=.6)return a;return-1;};
  for(let a=0;a<N;a++){const e=[],i=Math.floor(NX[a]+h),j=Math.floor(NZ[a]+h),y=NY[a];for(let dj=-1;dj<=1;dj++)for(let di=-1;di<=1;di++){if(!di&&!dj)continue;const ni=i+di,nj=j+dj;if(ni<0||nj<0||ni>=n||nj>=n)continue;const k=nj*n+ni;if(!cnt[k])continue;const diag=di&&dj;if(diag&&(at(i+di,j,y)<0||at(i,j+dj,y)<0))continue;
      for(let b=first[k];b<first[k]+cnt[k];b++){const dy=NY[b]-y;let c;if(Math.abs(dy)<=.6)c=diag?1.414:1;else if(dy>0&&dy<=1.25)c=(diag?1.414:1)+3;else if(dy<0&&dy>=-4.5)c=(diag?1.414:1)+1.5;else continue;e.push(b,c);}}adj[a]=e;}
  for(let a=0;a<N;a++){const i=Math.floor(NX[a]+h),j=Math.floor(NZ[a]+h),y=NY[a];let p=0;for(let dj=-1;dj<=1;dj++)for(let di=-1;di<=1;di++)if((di||dj)&&at(i+di,j+dj,y)<0)p=1;pen[a]=p?.9:0;}
  const pen2=pen.slice();for(let a=0;a<N;a++)if(pen[a])for(let q=0;q<adj[a].length;q+=2){const b=adj[a][q];if(!pen[b])pen2[b]=.35;}
  for(let a=0;a<N;a++)for(let q=1;q<adj[a].length;q+=2)adj[a][q]+=pen2[a];
  return{n,N,NX,NY,NZ,adj,first,cnt,at,h,g:new Float32Array(N),f:new Float32Array(N),came:new Int32Array(N),st:new Int32Array(N),gen:0};
}
function hpush(h,f,id){let i=h.length;h.push(id);while(i>0){const p=(i-1)>>1;if(f[h[p]]<=f[id])break;h[i]=h[p];i=p;}h[i]=id;}
function hpop(h,f){const top=h[0],last=h.pop(),n=h.length;if(n>0){let i=0;for(;;){let c=2*i+1;if(c>=n)break;if(c+1<n&&f[h[c+1]]<f[h[c]])c++;if(f[h[c]]>=f[last])break;h[i]=h[c];i=c;}h[i]=last;}return top;}
function findPath(nv,s,t){if(s<0||t<0)return null;const{N,NX,NZ,adj,g,f,came,st}=nv,gen=++nv.gen,O=gen*2,Cl=O+1,heap=[];
  const hf=a=>{const dx=Math.abs(NX[a]-NX[t]),dz=Math.abs(NZ[a]-NZ[t]);return dx+dz+(1.414-2)*Math.min(dx,dz);};
  g[s]=0;f[s]=hf(s);came[s]=-1;st[s]=O;hpush(heap,f,s);
  while(heap.length){const a=hpop(heap,f);if(st[a]===Cl)continue;st[a]=Cl;if(a===t)break;
    for(let q=0;q<adj[a].length;q+=2){const b=adj[a][q];if(st[b]===Cl)continue;if(G&&G.cellFire[Math.floor(NZ[b]+nv.h)*nv.n+Math.floor(NX[b]+nv.h)])continue;const ng=g[a]+adj[a][q+1];if(st[b]!==O||ng<g[b]){g[b]=ng;f[b]=ng+hf(b);came[b]=a;st[b]=O;hpush(heap,f,b);}}}
  if(st[t]!==Cl)return null;const path=[];for(let a=t;a>=0;a=came[a])path.push(a);return path.reverse();}
function nearestNode(nv,x,y,z){const n=nv.n,h=nv.h,i0=clamp(Math.floor(x+h),0,n-1),j0=clamp(Math.floor(z+h),0,n-1);let best=-1,bd=1e9;
  for(let r=0;r<=5&&best<0;r++)for(let dj=-r;dj<=r;dj++)for(let di=-r;di<=r;di++){if(Math.max(Math.abs(di),Math.abs(dj))!==r)continue;const i=i0+di,j=j0+dj;if(i<0||j<0||i>=n||j>=n)continue;const k=j*n+i;for(let a=nv.first[k];a>=0&&a<nv.first[k]+nv.cnt[k];a++){const d=Math.abs(nv.NY[a]-y)+hypot(nv.NX[a]-x,nv.NZ[a]-z)*.5;if(d<bd){bd=d;best=a;}}}
  return best;}
function lineOK(nv,ax,ay,az,bx,by,bz){const d=hypot(bx-ax,bz-az),n=Math.ceil(d/.5);let y=ay;for(let s=1;s<=n;s++){const t=s/n,a=nv.at(Math.floor(ax+(bx-ax)*t+nv.h),Math.floor(az+(bz-az)*t+nv.h),y);if(a<0)return false;y=nv.NY[a];}return Math.abs(y-by)<.8;}

// ===== 9. 武器数据 =====
const W={
 knife:{name:'匕首',slot:2,type:'knife',price:0,speed:250,reward:1500,model:'knife',draw:.35,vm:[.2,-.2,-.36]},
 glock:{name:'Glock-18',slot:1,type:'gun',team:'T',price:200,dmg:30,pen:.47,rmod:.75,rpm:400,mag:20,res:120,reload:2.2,draw:.45,speed:240,reward:300,model:'pistol',snd:'pistol',kickV:.02,kickH:.006,inacc:.008,moveInacc:.02,jumpInacc:.1,fireInacc:.012,vm:[.12,-.15,-.34],cat:'pistol',desc:'T 默认手枪'},
 usp:{name:'USP-S',slot:1,type:'gun',team:'CT',price:200,dmg:35,pen:.505,rmod:.76,rpm:352,mag:12,res:24,reload:2.2,draw:.45,speed:240,reward:300,model:'usp',snd:'usp',kickV:.022,kickH:.006,inacc:.007,moveInacc:.02,jumpInacc:.1,fireInacc:.014,vm:[.12,-.15,-.34],cat:'pistol',desc:'CT 默认消音手枪'},
 p250:{name:'P250',slot:1,type:'gun',price:300,dmg:38,pen:.64,rmod:.8,rpm:400,mag:13,res:26,reload:2.2,draw:.45,speed:240,reward:300,model:'pistol',snd:'pistol',kickV:.024,kickH:.007,inacc:.008,moveInacc:.02,jumpInacc:.1,fireInacc:.014,vm:[.12,-.15,-.34],cat:'pistol',desc:'高穿甲手枪'},
 deagle:{name:'沙漠之鹰',slot:1,type:'gun',price:700,dmg:63,pen:.932,rmod:.81,rpm:267,mag:7,res:35,reload:2.2,draw:.55,speed:230,reward:300,model:'deagle',snd:'deagle',kickV:.055,kickH:.012,inacc:.005,moveInacc:.035,jumpInacc:.14,fireInacc:.03,vm:[.13,-.16,-.36],cat:'pistol',desc:'一发爆头'},
 mac10:{name:'MAC-10',slot:0,type:'gun',team:'T',price:1050,dmg:33,pen:.575,rmod:.82,rpm:800,auto:1,mag:30,res:100,reload:2.6,draw:.6,speed:240,reward:600,model:'mac10',snd:'smg',kickV:.016,kickH:.008,inacc:.011,moveInacc:.018,jumpInacc:.1,fireInacc:.006,vm:[.14,-.17,-.3],cat:'smg',desc:'高射速冲锋枪'},
 mp9:{name:'MP9',slot:0,type:'gun',team:'CT',price:1250,dmg:26,pen:.6,rmod:.87,rpm:857,auto:1,mag:30,res:120,reload:2.1,draw:.55,speed:240,reward:600,model:'mp9',snd:'smg',kickV:.015,kickH:.007,inacc:.009,moveInacc:.016,jumpInacc:.1,fireInacc:.005,vm:[.14,-.17,-.3],cat:'smg',desc:'高射速冲锋枪'},
 ump:{name:'UMP-45',slot:0,type:'gun',price:1200,dmg:35,pen:.65,rmod:.75,rpm:666,auto:1,mag:25,res:100,reload:3.4,draw:.6,speed:230,reward:600,model:'ump',snd:'smg',kickV:.017,kickH:.007,inacc:.009,moveInacc:.02,jumpInacc:.1,fireInacc:.006,vm:[.15,-.18,-.34],cat:'smg',desc:'中距离冲锋枪'},
 nova:{name:'Nova',slot:0,type:'gun',price:1050,dmg:26,pellets:9,pen:.5,rmod:.7,rpm:68,mag:8,res:32,reload:3.2,draw:.7,speed:220,reward:900,model:'nova',snd:'nova',kickV:.07,kickH:.01,inacc:.012,moveInacc:.03,jumpInacc:.08,fireInacc:.01,spread:.045,vm:[.16,-.19,-.36],cat:'smg',desc:'泵动霰弹枪'},
 galil:{name:'Galil AR',slot:0,type:'gun',team:'T',price:1800,dmg:30,pen:.775,rmod:.96,rpm:666,auto:1,mag:30,res:90,reload:3,draw:.7,speed:215,reward:300,model:'galil',snd:'rifle',kickV:.022,kickH:.008,inacc:.005,moveInacc:.05,jumpInacc:.18,fireInacc:.004,vm:[.16,-.19,-.36],cat:'rifle',desc:'T 经济步枪'},
 famas:{name:'FAMAS',slot:0,type:'gun',team:'CT',price:2050,dmg:30,pen:.7,rmod:.96,rpm:666,auto:1,mag:25,res:90,reload:3.3,draw:.7,speed:220,reward:300,model:'famas',snd:'m4',kickV:.02,kickH:.007,inacc:.0045,moveInacc:.05,jumpInacc:.18,fireInacc:.004,vm:[.16,-.19,-.34],cat:'rifle',desc:'CT 经济步枪'},
 ak:{name:'AK-47',slot:0,type:'gun',team:'T',price:2700,dmg:36,pen:.775,rmod:.98,rpm:600,auto:1,mag:30,res:90,reload:2.45,draw:.75,speed:215,reward:300,model:'ak',snd:'ak',kickV:.027,kickH:.01,inacc:.0045,moveInacc:.06,jumpInacc:.2,fireInacc:.0045,vm:[.16,-.19,-.36],cat:'rifle',desc:'T 主力步枪，一发爆头'},
 m4:{name:'M4A4',slot:0,type:'gun',team:'CT',price:3100,dmg:33,pen:.7,rmod:.97,rpm:666,auto:1,mag:30,res:90,reload:3.1,draw:.75,speed:225,reward:300,model:'m4',snd:'m4',kickV:.022,kickH:.008,inacc:.0038,moveInacc:.055,jumpInacc:.2,fireInacc:.004,vm:[.16,-.19,-.36],cat:'rifle',desc:'CT 主力步枪，弹道稳定'},
 ssg:{name:'SSG 08',slot:0,type:'gun',price:1700,dmg:88,pen:.85,rmod:.98,rpm:48,mag:10,res:90,reload:3.7,draw:.8,speed:230,reward:300,model:'ssg',snd:'scout',kickV:.05,kickH:.005,inacc:.002,unscoped:.035,moveInacc:.1,jumpInacc:.3,fireInacc:.01,scope:1,scopeSlow:.85,vm:[.16,-.2,-.34],cat:'sniper',desc:'轻型狙击枪'},
 awp:{name:'AWP',slot:0,type:'gun',price:4750,dmg:115,pen:.975,rmod:.99,rpm:41,mag:5,res:30,reload:3.7,draw:1,speed:200,reward:100,model:'awp',snd:'awp',kickV:.075,kickH:.008,inacc:.0008,unscoped:.06,moveInacc:.14,jumpInacc:.4,fireInacc:.02,scope:1,scopeSlow:.5,vm:[.16,-.2,-.34],cat:'sniper',desc:'重型狙击枪'},
 he:{name:'高爆手雷',slot:3,type:'nade',nade:'he',price:300,reward:300,model:'he',draw:.4},flash:{name:'闪光弹',slot:3,type:'nade',nade:'flash',price:200,reward:300,model:'flash',draw:.4},
 smoke:{name:'烟雾弹',slot:3,type:'nade',nade:'smoke',price:300,reward:300,model:'smoke',draw:.4},molotov:{name:'燃烧瓶',slot:3,type:'nade',nade:'molotov',price:400,reward:300,model:'molotov',draw:.4},
 bomb:{name:'C4 炸弹',slot:4,type:'bomb',price:0,reward:0,model:'c4',draw:.5}};
const GEAR={vest:{name:'防弹衣',price:650},vesthelm:{name:'防弹衣+头盔',price:1000},kit:{name:'拆弹器',price:400,team:'CT'}};
const SKILL={easy:{react:.75,aim:.085,turn:3.2,fov:1.4,head:.1,nade:.25,recoil:1,strafe:.2,eco:0},normal:{react:.48,aim:.05,turn:5,fov:1.6,head:.3,nade:.5,recoil:.8,strafe:.5,eco:.5},hard:{react:.3,aim:.028,turn:7.5,fov:1.8,head:.55,nade:.75,recoil:.6,strafe:.8,eco:.8},expert:{react:.18,aim:.015,turn:11,fov:2,head:.8,nade:.95,recoil:.45,strafe:1,eco:1}};
const NAMES=['Viper','Ghost','Raven','Wolf','Hawk','Cobra','Titan','Jinx','Onyx','Blaze','Frost','Echo','Sable','Reaper','Lynx','Kodiak','Mantis','Rook','Vandal','Bishop','Dagger','Ember'];

// ===== 10. 枪械 / 角色模型 =====
const GC={m:0x2a2c2f,s:0x62666b,w:0x7b4a24,p:0x1a1b1d,t:0x8c7b59,o:0x4b5a3c};
let MATGUN=null,MATCH=null;
function buildGun(d,world,team){
  const B=new Geo(),Mg=new Geo(),Sl=new Geo(),g=new THREE.Group(),a=world?null:new Geo(),col=_c3,m=d.model;
  const bx=(G,x,y,z,sx,sy,sz,c,rx=0,ry=0,rz=0)=>G.tbox(null,x,y,z,sx,sy,sz,col(c),rx,ry,rz),cy=(G,x,y,z,r,l,c,ax=2,r2)=>G.tcyl(null,x,y,z,r,r2??r,l,col(c),ax,8);
  let mz=-.5;
  const arms=(hx,hy,hz)=>{if(!a)return;const sl=col(team==='T'?0x8a7350:0x27364d),gl=col(0x1b1b1b);a.limb([.01,hy,hz],[.16,-.34,.5],.085,sl);a.limb([-.01,hy-.01,hz+.01],[.2,-.3,.46],.075,gl);if(hx!==null){a.limb([-.02,hy+.03,hx],[-.26,-.34,.34],.08,sl);a.limb([-.02,hy+.03,hx],[-.04,hy+.02,hx+.02],.07,gl);}};
  switch(m){
   case 'knife':bx(B,0,0,-.11,.006,.036,.2,GC.s);bx(B,0,0,-.215,.006,.02,.03,GC.s);bx(B,0,0,0,.02,.05,.02,GC.m);bx(B,0,-.005,.075,.022,.03,.13,GC.p);mz=-.22;arms(null,-.02,.08);break;
   case 'pistol':case 'usp':case 'deagle':{const D=m==='deagle',L=D?.25:.19,Wd=D?.038:.03,H=D?.048:.036,cc=D?GC.s:GC.m,sup=m==='usp';
     bx(Sl,0,.045,-.06,Wd,H,L,cc);bx(B,0,.016,-.055,Wd-.004,.026,L-.03,GC.p);bx(B,0,-.055,.03,Wd-.004,.12,.05,GC.p,.25);bx(B,0,-.022,-.03,Wd-.01,.008,.06,GC.p);bx(B,0,-.01,-.062,Wd-.01,.03,.008,GC.p);
     bx(B,0,.045+H/2+.004,-.06-L/2+.012,.006,.01,.012,GC.m);bx(B,0,.045+H/2+.004,-.06+L/2-.012,.014,.01,.01,GC.m);cy(B,0,.04,-.06-L/2-.01,.009,.03,GC.m);if(sup)cy(B,0,.045,-.06-L/2-.085,.019,.17,GC.m);mz=-.06-L/2-(sup?.17:.02);arms(null,-.06,.05);break;}
   case 'mac10':bx(B,0,.02,-.06,.05,.07,.26,GC.m);cy(B,0,.03,-.22,.014,.08,GC.m);bx(B,0,-.06,.02,.035,.12,.045,GC.p,.2);bx(Mg,0,-.14,.025,.028,.2,.04,GC.m,.2);bx(B,0,.065,-.06,.02,.02,.2,GC.m);bx(B,0,.01,.2,.012,.012,.26,GC.m);bx(B,0,-.03,.32,.03,.07,.02,GC.m);mz=-.26;arms(-.12,0,.03);break;
   case 'mp9':bx(B,0,.02,-.05,.045,.065,.3,GC.p);cy(B,0,.03,-.24,.013,.1,GC.m);bx(B,0,-.07,.03,.034,.12,.045,GC.p,.18);bx(Mg,0,-.16,.035,.026,.2,.04,GC.m,.18);bx(B,0,.06,-.05,.022,.018,.24,GC.m);bx(B,0,-.03,-.16,.03,.07,.035,GC.p);bx(B,0,.01,.2,.014,.014,.22,GC.m);bx(B,0,-.02,.31,.035,.08,.02,GC.p);mz=-.29;arms(-.16,-.04,.03);break;
   case 'ump':bx(B,0,.02,-.04,.05,.075,.34,GC.p);cy(B,0,.03,-.27,.013,.14,GC.m);bx(B,0,-.07,.06,.035,.12,.045,GC.p,.25);bx(Mg,0,-.12,-.07,.03,.2,.045,GC.m,.08);bx(B,0,.066,-.04,.024,.02,.3,GC.m);bx(B,0,.01,.26,.035,.09,.26,GC.p);bx(B,0,-.02,.39,.04,.12,.03,GC.p);mz=-.34;arms(-.2,-.03,.06);break;
   case 'ak':case 'galil':{const wd=m==='ak'?GC.w:GC.p;bx(B,0,.02,-.02,.046,.075,.3,GC.m);bx(B,0,.066,-.03,.034,.02,.24,GC.m);bx(B,0,.022,-.28,.054,.058,.22,wd);cy(B,0,.03,-.49,.011,.22,GC.m);cy(B,0,.052,-.38,.009,.2,GC.m);bx(B,0,.06,-.4,.014,.05,.02,GC.m);bx(B,0,.07,-.585,.01,.045,.014,GC.m);bx(B,0,0,.25,.042,.085,.26,wd,-.13);bx(B,0,-.075,.07,.034,.11,.045,wd,.3);
     bx(Mg,0,-.09,-.06,.03,.12,.06,GC.m,-.15);bx(Mg,0,-.17,-.085,.03,.1,.06,GC.m,-.42);bx(Sl,0,.075,-.1,.012,.012,.03,GC.s);mz=-.6;arms(-.28,-.01,.07);break;}
   case 'm4':bx(B,0,.02,-.02,.046,.078,.3,GC.m);bx(B,0,.07,-.02,.03,.022,.28,GC.m);cy(B,0,.03,-.3,.03,.24,GC.p);cy(B,0,.03,-.49,.011,.16,GC.m);cy(B,0,.03,-.58,.014,.05,GC.m);bx(B,0,.085,-.02,.02,.03,.12,GC.m);bx(B,0,0,.25,.04,.07,.24,GC.p);bx(B,0,-.02,.37,.045,.12,.03,GC.p);bx(B,0,-.075,.07,.034,.11,.045,GC.p,.3);bx(Mg,0,-.1,-.06,.03,.17,.058,GC.m,-.12);bx(B,0,0,-.22,.03,.09,.03,GC.p);mz=-.61;arms(-.3,-.02,.07);break;
   case 'famas':bx(B,0,.02,-.08,.05,.085,.5,GC.p);bx(B,0,.1,-.06,.03,.035,.3,GC.p);bx(B,0,.085,-.22,.03,.05,.03,GC.p);bx(B,0,.085,.1,.03,.05,.03,GC.p);cy(B,0,.03,-.38,.012,.12,GC.m);bx(B,0,-.07,.02,.034,.11,.045,GC.p,.3);bx(Mg,0,-.1,.19,.03,.17,.058,GC.m,-.1);bx(B,0,.01,.26,.045,.11,.2,GC.p);mz=-.44;arms(-.2,-.03,.02);break;
   case 'ssg':case 'awp':{const A=m==='awp',bd=A?GC.o:GC.t,L=.44+A*.24,zc=-.3-A*.12-L/2;bx(B,0,.01,-.02,.05,.07,.36,bd);bx(B,0,.02,-.3,.05,.055,.24,bd);cy(B,0,.035,zc,.012,L,GC.m);bx(B,0,0,.26,.045,.1,.26,bd,-.08);bx(B,0,.04,.28,.04,.04,.16,GC.p);bx(B,0,-.075,.07,.034,.11,.045,bd,.3);bx(Mg,0,-.08,-.06,.03,.1,.06,GC.m);
     cy(B,0,.105,-.06,.028,.3,GC.m);cy(B,0,.105,-.22,.034,.05,GC.m);cy(B,0,.105,.1,.03,.04,GC.m);bx(B,0,.07,-.06,.014,.04,.03,GC.m);if(A){bx(B,0,-.06,-.4,.01,.01,.03,GC.m);bx(B,.03,-.05,-.36,.01,.1,.01,GC.m);bx(B,-.03,-.05,-.36,.01,.1,.01,GC.m);}bx(Sl,.035,.04,.02,.04,.012,.012,GC.s);mz=zc-L/2;arms(-.3,-.02,.07);break;}
   case 'nova':bx(B,0,.02,-.02,.05,.075,.3,GC.m);cy(B,0,.04,-.42,.014,.5,GC.m);cy(B,0,.005,-.38,.015,.42,GC.m);bx(Sl,0,.005,-.3,.055,.05,.16,GC.w);bx(B,0,0,.26,.042,.09,.26,GC.w,-.15);bx(B,0,-.06,.08,.034,.1,.045,GC.w,.35);mz=-.67;arms(-.3,-.03,.08);break;
   case 'he':cy(B,0,0,0,.034,.07,GC.o,1);cy(B,0,.045,0,.012,.025,GC.m,1);bx(B,.03,.02,0,.01,.05,.014,GC.m);mz=-.05;arms(null,-.02,.03);break;
   case 'flash':cy(B,0,0,0,.026,.1,GC.s,1);cy(B,0,.06,0,.014,.02,GC.m,1);bx(B,.028,.02,0,.01,.05,.014,GC.m);mz=-.05;arms(null,-.02,.03);break;
   case 'smoke':cy(B,0,0,0,.03,.11,GC.g,1);cy(B,0,.065,0,.016,.02,GC.m,1);bx(B,.03,.02,0,.01,.05,.014,GC.m);mz=-.05;arms(null,-.02,.03);break;
   case 'molotov':cy(B,0,-.02,0,.032,.1,0x2f5a2c,1);cy(B,0,.05,0,.014,.05,0x2f5a2c,1);bx(B,0,.085,0,.02,.03,.02,0xc9c2a8);mz=-.05;arms(null,-.02,.03);break;
   case 'c4':bx(B,0,0,-.03,.2,.06,.13,0x4a4638);bx(B,.04,.035,-.03,.07,.012,.06,0x222);bx(B,-.05,.035,-.02,.04,.012,.03,0x8a2a22);cy(B,-.06,.07,-.02,.004,.09,GC.m,1);cy(B,.07,.06,0,.004,.07,GC.m,1);mz=-.1;arms(null,-.02,.06);break;}
  const mk=G=>{const me=new THREE.Mesh(G.build(),MATGUN);me.castShadow=!!world;return me;};
  if(B.p.length)g.add(mk(B));if(Mg.p.length){g