下面交付完整的浏览器战术射击项目。零外部依赖（不使用 CDN / 第三方库），全部模型、贴图、音效均为程序化生成，离线双击即可运行。

## 项目结构

```
cs-web/
├── index.html
├── css/style.css
└── js/
    ├── core.js      数学 / 矩阵栈
    ├── audio.js     合成音效引擎
    ├── gfx.js       WebGL2 渲染器、程序贴图、阴影、粒子
    ├── world.js     碰撞世界、射线、角色物理、导航网格 + A*
    ├── maps.js      地图构建器 + 3 张地图（含 Dust2）
    ├── models.js    枪械 / 角色 / 道具模型
    ├── weapons.js   武器数据
    ├── game.js      对局、经济、射击、投掷物、炸弹
    ├── bots.js      Bot AI（感知 / 瞄准 / 战术 / 道具）
    ├── ui.js        HUD、雷达、购买、菜单
    └── main.js      输入、主循环、第一人称视角
```

---

## `index.html`

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<title>战术行动 · CS 风格爆破模式</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<canvas id="gl"></canvas>
<canvas id="ov"></canvas>
<div id="scope"><i></i><b></b></div>
<div id="hud" class="hidden">
  <div id="tl"><canvas id="radar" width="210" height="210"></canvas><div id="loc"></div><div id="money">$800</div></div>
  <div id="top">
    <div class="tm t"><span id="alT" class="al"></span><span id="scT">0</span></div>
    <div id="clock">1:55</div>
    <div class="tm ct"><span id="scCT">0</span><span id="alCT" class="al"></span></div>
    <div id="bombico"></div>
  </div>
  <div id="feed"></div>
  <div id="ann"></div>
  <div id="chat"></div>
  <div id="vit"><div class="v"><i class="ic">✚</i><span id="hp">100</span></div><div class="v"><i class="ic">⛨</i><span id="ar">0</span></div></div>
  <div id="wp"><div id="inv"></div><div id="wname"></div><div id="ammo"><span id="clip">0</span><span id="res">/ 0</span></div></div>
  <div id="hint"></div>
  <div id="prog" class="hidden"><div id="progtxt"></div><div class="bar"><div id="progbar"></div></div></div>
  <div id="spec" class="hidden"></div>
  <div id="buy" class="hidden"></div>
  <div id="board" class="hidden"></div>
</div>
<div id="flash"></div><div id="hurt"></div>
<div id="menu"></div>
<div id="pause" class="hidden"></div>
<div id="end" class="hidden"></div>
<div id="loading" class="hidden">正在构建地图…</div>
<script src="js/core.js"></script>
<script src="js/audio.js"></script>
<script src="js/gfx.js"></script>
<script src="js/world.js"></script>
<script src="js/maps.js"></script>
<script src="js/models.js"></script>
<script src="js/weapons.js"></script>
<script src="js/game.js"></script>
<script src="js/bots.js"></script>
<script src="js/ui.js"></script>
<script src="js/main.js"></script>
</body>
</html>
```

## `css/style.css`

```css
*{box-sizing:border-box;margin:0;padding:0}
html,body{width:100%;height:100%;overflow:hidden;background:#000;color:#e8e6df;font-family:"Segoe UI","Microsoft YaHei","PingFang SC",sans-serif;user-select:none;-webkit-user-select:none}
#gl,#ov{position:fixed;left:0;top:0;width:100%;height:100%;display:block}
#ov{pointer-events:none}
.hidden{display:none!important}
#hud{position:fixed;inset:0;pointer-events:none;text-shadow:0 1px 2px #000}
#tl{position:absolute;left:14px;top:14px}
#radar{width:210px;height:210px;border-radius:50%;background:rgba(10,12,10,.55);border:2px solid rgba(255,255,255,.28)}
#loc{margin-top:4px;font-size:14px;opacity:.92;padding-left:6px}
#money{margin-top:2px;font-size:22px;font-weight:700;color:#b8e986;padding-left:6px}
#top{position:absolute;top:10px;left:50%;transform:translateX(-50%);display:flex;align-items:center;gap:6px}
.tm{display:flex;align-items:center;gap:8px;font-size:28px;font-weight:800;padding:2px 12px;min-width:118px}
.tm.t{background:rgba(190,140,60,.78);justify-content:flex-end;border-radius:4px 0 0 4px}
.tm.ct{background:rgba(70,110,170,.78);justify-content:flex-start;border-radius:0 4px 4px 0}
.al{font-size:12px;font-weight:600;letter-spacing:1px;opacity:.95}
#clock{font-size:26px;font-weight:700;min-width:88px;text-align:center;background:rgba(0,0,0,.6);padding:3px 10px;border-radius:4px}
#clock.red{color:#ff5a4a}
#bombico{position:absolute;top:46px;left:50%;transform:translateX(-50%);font-size:13px;color:#ffcf5a;letter-spacing:2px;white-space:nowrap}
#feed{position:absolute;right:14px;top:14px;display:flex;flex-direction:column;align-items:flex-end;gap:4px;font-size:14px}
.kf{background:rgba(0,0,0,.58);padding:3px 9px;border-radius:3px;border:1px solid rgba(255,255,255,.14)}
.kf b.t{color:#e8b866}.kf b.ct{color:#86b6f0}.kf i{color:#ff7a66;font-style:normal;margin:0 6px}.kf em{color:#ffd24a;font-style:normal;margin-left:5px}
#ann{position:absolute;top:16%;left:50%;transform:translateX(-50%);text-align:center;font-size:26px;font-weight:700;padding:8px 28px;background:rgba(0,0,0,.55);border-radius:4px;opacity:0;transition:opacity .35s;white-space:nowrap}
#ann small{display:block;font-size:15px;font-weight:500;opacity:.9;margin-top:3px}
#ann.t{color:#f0c070}#ann.ct{color:#8fbcf5}
#chat{position:absolute;left:14px;bottom:110px;font-size:14px;display:flex;flex-direction:column;gap:2px}
#chat div{background:rgba(0,0,0,.45);padding:2px 8px;border-radius:3px;transition:opacity .5s}
#vit{position:absolute;left:16px;bottom:14px;display:flex;gap:22px;font-size:36px;font-weight:800}
#vit .v{display:flex;align-items:center;gap:6px}
#vit .ic{font-style:normal;font-size:22px;opacity:.85}
#hp.low{color:#ff5a4a}
#wp{position:absolute;right:18px;bottom:12px;text-align:right}
#inv{display:flex;flex-direction:column;align-items:flex-end;gap:2px;font-size:13px;margin-bottom:8px}
#inv span{background:rgba(0,0,0,.4);padding:1px 8px;border-radius:2px;opacity:.7}
#inv span.on{opacity:1;background:rgba(255,255,255,.22);outline:1px solid rgba(255,255,255,.5)}
#wname{font-size:15px;opacity:.9}
#ammo{font-size:38px;font-weight:800;line-height:1}
#res{font-size:20px;font-weight:600;opacity:.8;margin-left:6px}
#hint{position:absolute;left:50%;bottom:86px;transform:translateX(-50%);font-size:15px;background:rgba(0,0,0,.5);padding:4px 14px;border-radius:3px;white-space:nowrap}
#hint:empty{display:none}
#prog{position:absolute;left:50%;top:62%;transform:translateX(-50%);width:300px;text-align:center;font-size:15px}
#prog .bar{height:10px;background:rgba(0,0,0,.6);border:1px solid rgba(255,255,255,.4);margin-top:5px;border-radius:2px;overflow:hidden}
#progbar{height:100%;width:0;background:#f0c040}
#spec{position:absolute;left:50%;bottom:120px;transform:translateX(-50%);font-size:17px;background:rgba(0,0,0,.55);padding:6px 18px;border-radius:4px;text-align:center}
#spec small{display:block;font-size:13px;opacity:.8;margin-top:2px}
#flash{position:fixed;inset:0;background:#fff;opacity:0;pointer-events:none}
#hurt{position:fixed;inset:0;pointer-events:none;opacity:0;background:radial-gradient(ellipse at center,rgba(255,0,0,0) 45%,rgba(190,0,0,.75) 100%)}
#scope{position:fixed;inset:0;display:none;pointer-events:none;background:radial-gradient(circle at center,rgba(0,0,0,0) 0,rgba(0,0,0,0) 44vh,#000 44.4vh)}
#scope i,#scope b{position:absolute;background:#000}
#scope i{left:0;right:0;top:50%;height:1px}
#scope b{top:0;bottom:0;left:50%;width:1px}
#buy{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);background:rgba(14,16,18,.93);border:1px solid rgba(255,255,255,.25);border-radius:6px;padding:14px 18px;pointer-events:auto;min-width:640px}
#buy h3{font-size:18px;margin-bottom:10px}#buy h3 small{font-size:12px;opacity:.6;margin-left:10px;font-weight:400}
#buy .cats{display:flex;gap:14px}
#buy .cat{min-width:140px}#buy .cat h4{font-size:14px;color:#f0c070;margin-bottom:6px;border-bottom:1px solid rgba(255,255,255,.2);padding-bottom:4px}
#buy .it{display:flex;align-items:center;gap:8px;padding:5px 8px;margin-bottom:3px;background:rgba(255,255,255,.06);border-radius:3px;cursor:pointer;font-size:14px}
#buy .it:hover{background:rgba(255,255,255,.18)}
#buy .it span{flex:1}#buy .it em{font-style:normal;color:#b8e986}
kbd{display:inline-block;min-width:18px;text-align:center;background:#e8e6df;color:#111;border-radius:3px;font-size:12px;font-weight:700;padding:0 4px;text-shadow:none}
#buymsg{margin-top:8px;height:18px;font-size:13px;color:#ffcf5a}
#board{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);background:rgba(10,12,14,.88);border-radius:6px;padding:14px 20px;min-width:560px}
#board table{border-collapse:collapse;width:100%;font-size:14px;margin-bottom:10px}
#board th{font-weight:600;opacity:.7;text-align:left;padding:3px 10px;font-size:12px}
#board td{padding:4px 10px;border-top:1px solid rgba(255,255,255,.08)}
#board tr.t td:first-child{color:#e8b866}#board tr.ct td:first-child{color:#86b6f0}
#board tr.dead{opacity:.45}#board tr.me td{background:rgba(255,255,255,.1)}
#board h4{font-size:15px;margin:4px 0}
#menu,#pause,#end{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(6,8,10,.72);z-index:10}
.mwrap{width:min(1100px,95vw);max-height:95vh;overflow:auto;background:rgba(16,18,20,.94);border:1px solid rgba(255,255,255,.16);border-radius:8px;padding:20px 26px}
.mwrap h1{font-size:30px;letter-spacing:2px;margin-bottom:14px}
.mwrap h1 span{font-size:14px;font-weight:400;opacity:.7;margin-left:10px;letter-spacing:0}
.mwrap h3{font-size:14px;color:#f0c070;margin:12px 0 6px;font-weight:600}
.cols{display:flex;gap:28px}.col{flex:1}.side{width:330px;flex:none}
#maps{display:flex;gap:10px}
.map{width:168px;background:rgba(255,255,255,.06);border:2px solid transparent;border-radius:5px;padding:6px;cursor:pointer}
.map canvas{width:100%;display:block;border-radius:3px}
.map b{display:block;font-size:14px;margin-top:5px}.map small{display:block;font-size:11px;opacity:.7;line-height:1.35;margin-top:2px}
.map.on{border-color:#f0c070;background:rgba(240,192,112,.14)}
.row{display:flex;gap:6px;flex-wrap:wrap}
.opt{padding:6px 14px;background:rgba(255,255,255,.07);border-radius:4px;cursor:pointer;font-size:14px;border:1px solid transparent}
.opt:hover{background:rgba(255,255,255,.16)}.opt.on{background:rgba(240,192,112,.22);border-color:#f0c070}
.set{display:flex;align-items:center;gap:10px;font-size:13px;margin-bottom:7px}.set span{width:74px;opacity:.85}.set input{flex:1}.set em{width:40px;text-align:right;font-style:normal;opacity:.8}
button.big{display:block;width:100%;margin-top:14px;padding:13px;font-size:19px;font-weight:700;letter-spacing:3px;background:#d9a441;color:#15110a;border:0;border-radius:5px;cursor:pointer}
button.big:hover{background:#f0c060}
button.sec{display:block;width:100%;margin-top:8px;padding:9px;font-size:15px;background:rgba(255,255,255,.1);color:#e8e6df;border:1px solid rgba(255,255,255,.2);border-radius:5px;cursor:pointer}
button.sec:hover{background:rgba(255,255,255,.2)}
.keys{font-size:12px;line-height:1.75;opacity:.85;margin-top:12px;border-top:1px solid rgba(255,255,255,.14);padding-top:10px}
.keys kbd{margin-right:3px}
.pbox{background:rgba(16,18,20,.95);border:1px solid rgba(255,255,255,.18);border-radius:8px;padding:22px 30px;width:340px;text-align:center}
.pbox h2{font-size:24px;margin-bottom:12px}
#loading{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,.8);font-size:20px;z-index:20}
#end .pbox{width:min(760px,94vw)}#end h2{font-size:28px;margin-bottom:6px}
```

## `js/core.js`

```js
'use strict';
window.CS = { T: 0, CT: 1, TEAM: ['恐怖分子', '反恐精英'], TSHORT: ['T', 'CT'] };
const M = CS.M = {};
M.clamp = (v, a, b) => v < a ? a : (v > b ? b : v);
M.lerp = (a, b, t) => a + (b - a) * t;
M.rnd = (a, b) => a + Math.random() * (b - a);
M.rndi = (a, b) => a + Math.floor(Math.random() * (b - a + 1));
M.pick = a => a[Math.floor(Math.random() * a.length)];
M.shuffle = a => { for (let i = a.length - 1; i > 0; i--) { const j = Math.floor(Math.random() * (i + 1)), t = a[i]; a[i] = a[j]; a[j] = t; } return a; };
M.angd = (a, b) => { let d = (b - a) % 6.283185307179586; if (d > Math.PI) d -= 6.283185307179586; else if (d < -Math.PI) d += 6.283185307179586; return d; };
M.gauss = () => (Math.random() + Math.random() + Math.random() + Math.random() - 2) * 1.7320508;
M.hex = h => [((h >> 16) & 255) / 255, ((h >> 8) & 255) / 255, (h & 255) / 255];

const m4 = M.m4 = {
  create() { const m = new Float32Array(16); m[0] = m[5] = m[10] = m[15] = 1; return m; },
  ident(m) { m.fill(0); m[0] = m[5] = m[10] = m[15] = 1; return m; },
  mul(o, a, b) {
    const a00 = a[0], a01 = a[1], a02 = a[2], a03 = a[3], a10 = a[4], a11 = a[5], a12 = a[6], a13 = a[7],
      a20 = a[8], a21 = a[9], a22 = a[10], a23 = a[11], a30 = a[12], a31 = a[13], a32 = a[14], a33 = a[15];
    for (let i = 0; i < 16; i += 4) {
      const b0 = b[i], b1 = b[i + 1], b2 = b[i + 2], b3 = b[i + 3];
      o[i] = b0 * a00 + b1 * a10 + b2 * a20 + b3 * a30; o[i + 1] = b0 * a01 + b1 * a11 + b2 * a21 + b3 * a31;
      o[i + 2] = b0 * a02 + b1 * a12 + b2 * a22 + b3 * a32; o[i + 3] = b0 * a03 + b1 * a13 + b2 * a23 + b3 * a33;
    }
    return o;
  },
  persp(o, fovy, asp, n, f) { const t = 1 / Math.tan(fovy / 2); o.fill(0); o[0] = t / asp; o[5] = t; o[10] = (f + n) / (n - f); o[11] = -1; o[14] = 2 * f * n / (n - f); return o; },
  ortho(o, l, r, b, t, n, f) { o.fill(0); o[0] = 2 / (r - l); o[5] = 2 / (t - b); o[10] = -2 / (f - n); o[12] = -(r + l) / (r - l); o[13] = -(t + b) / (t - b); o[14] = -(f + n) / (f - n); o[15] = 1; return o; },
  view(o, ex, ey, ez, yaw, pitch) {
    const cy = Math.cos(yaw), sy = Math.sin(yaw), cp = Math.cos(pitch), sp = Math.sin(pitch);
    const rx = cy, ry = 0, rz = -sy, fx = -sy * cp, fy = sp, fz = -cy * cp;
    const ux = sy * sp, uy = cp, uz = cy * sp;
    o[0] = rx; o[1] = ux; o[2] = -fx; o[3] = 0; o[4] = ry; o[5] = uy; o[6] = -fy; o[7] = 0; o[8] = rz; o[9] = uz; o[10] = -fz; o[11] = 0;
    o[12] = -(rx * ex + ry * ey + rz * ez); o[13] = -(ux * ex + uy * ey + uz * ez); o[14] = fx * ex + fy * ey + fz * ez; o[15] = 1;
    return o;
  },
  camWorld(o, ex, ey, ez, yaw, pitch) {
    const cy = Math.cos(yaw), sy = Math.sin(yaw), cp = Math.cos(pitch), sp = Math.sin(pitch);
    o[0] = cy; o[1] = 0; o[2] = -sy; o[3] = 0; o[4] = sy * sp; o[5] = cp; o[6] = cy * sp; o[7] = 0;
    o[8] = sy * cp; o[9] = -sp; o[10] = cy * cp; o[11] = 0; o[12] = ex; o[13] = ey; o[14] = ez; o[15] = 1;
    return o;
  }
};

class Stack {
  constructor() { this.m = m4.create(); this.s = []; }
  push() { this.s.push(this.m.slice()); return this; }
  pop() { this.m = this.s.pop(); return this; }
  load(m) { this.m = m.slice(); return this; }
  tr(x, y, z) { const m = this.m; m[12] += m[0] * x + m[4] * y + m[8] * z; m[13] += m[1] * x + m[5] * y + m[9] * z; m[14] += m[2] * x + m[6] * y + m[10] * z; return this; }
  rx(a) { const c = Math.cos(a), s = Math.sin(a), m = this.m; for (let i = 0; i < 3; i++) { const y = m[4 + i], z = m[8 + i]; m[4 + i] = y * c + z * s; m[8 + i] = z * c - y * s; } return this; }
  ry(a) { const c = Math.cos(a), s = Math.sin(a), m = this.m; for (let i = 0; i < 3; i++) { const x = m[i], z = m[8 + i]; m[i] = x * c - z * s; m[8 + i] = x * s + z * c; } return this; }
  rz(a) { const c = Math.cos(a), s = Math.sin(a), m = this.m; for (let i = 0; i < 3; i++) { const x = m[i], y = m[4 + i]; m[i] = x * c + y * s; m[4 + i] = y * c - x * s; } return this; }
  sc(x, y, z) { const m = this.m; for (let i = 0; i < 3; i++) { m[i] *= x; m[4 + i] *= y; m[8 + i] *= z; } return this; }
}
CS.Stack = Stack;
```

## `js/audio.js`

```js
(function () {
  'use strict';
  const CS = window.CS, M = CS.M;
  const S = CS.audio = { buf: {}, ready: false, vol: 0.8, lis: { x: 0, y: 0, z: 0, rx: 1, rz: 0, occ: null } };
  let ctx, SR = 44100, master;

  function mk(dur, fn) {
    const n = Math.max(8, (dur * SR) | 0), d = new Float32Array(n); fn(d, n);
    let pk = 0; for (let i = 0; i < n; i++) { const v = Math.abs(d[i]); if (v > pk) pk = v; }
    const k = pk > 0 ? 1 / pk : 1, tn = Math.tanh(1.8);
    for (let i = 0; i < n; i++) d[i] = Math.tanh(d[i] * k * 1.8) / tn * 0.9;
    return d;
  }
  // 噪声脉冲
  function N(d, t0, dur, amp, dec, lp, hp, att) {
    const s = (t0 * SR) | 0, e = Math.min(d.length, s + ((dur * SR) | 0)); let y = 0, y2 = 0;
    const a = lp ? 1 - Math.exp(-6.2832 * lp / SR) : 1, b = hp ? 1 - Math.exp(-6.2832 * hp / SR) : 0;
    for (let i = s; i < e; i++) {
      const t = (i - s) / SR; let x = (Math.random() * 2 - 1) * amp * Math.exp(-t / dec) * (att ? Math.min(1, t / att) : 1);
      y += a * (x - y); if (hp) { y2 += b * (y - y2); x = y - y2; } else x = y; d[i] += x;
    }
  }
  // 正弦扫频
  function T(d, t0, dur, f0, f1, amp, dec, att) {
    const s = (t0 * SR) | 0, e = Math.min(d.length, s + ((dur * SR) | 0)); let ph = 0;
    for (let i = s; i < e; i++) { const t = (i - s) / SR; ph += 6.2832 * (f0 + (f1 - f0) * Math.min(1, t / dur)) / SR; d[i] += Math.sin(ph) * amp * Math.exp(-t / dec) * (att ? Math.min(1, t / att) : 1); }
  }
  function C(d, t0, amp) { const s = (t0 * SR) | 0; if (s < d.length) d[s] += amp; }
  function loopFade(d) { const n = d.length, f = Math.min(n >> 2, (0.25 * SR) | 0); for (let i = 0; i < f; i++) { const k = i / f; d[i] *= k; d[n - 1 - i] *= k; } }

  const DEF = {
    pistol: [0.5, d => { N(d, 0, .3, 1, .03, 7000, 400); N(d, 0, .5, .4, .12, 1800); T(d, 0, .1, 200, 70, .5, .03); }],
    deagle: [0.8, d => { N(d, 0, .4, 1.2, .05, 5500, 200); N(d, 0, .8, .6, .2, 1200); T(d, 0, .15, 150, 45, .9, .05); }],
    smg: [0.4, d => { N(d, 0, .25, 1, .022, 8000, 500); N(d, 0, .4, .3, .09, 2500); T(d, 0, .08, 240, 100, .4, .02); }],
    ak: [0.9, d => { N(d, 0, .35, 1.3, .045, 5000, 150); N(d, 0, .9, .6, .22, 1000); T(d, 0, .14, 160, 50, 1, .05); }],
    m4: [0.8, d => { N(d, 0, .35, 1.2, .04, 7000, 250); N(d, 0, .8, .5, .18, 1500); T(d, 0, .12, 200, 80, .8, .04); }],
    awp: [1.6, d => { N(d, 0, .6, 1.5, .07, 3800, 80); N(d, 0, 1.6, .9, .5, 700); T(d, 0, .3, 120, 32, 1.4, .12); }],
    scout: [1.0, d => { N(d, 0, .4, 1.3, .05, 5500, 200); N(d, 0, 1, .6, .25, 1200); T(d, 0, .18, 170, 55, 1, .06); }],
    shotgun: [1.2, d => { N(d, 0, .5, 1.5, .09, 3200, 60); N(d, 0, 1.2, .7, .35, 800); T(d, 0, .2, 110, 38, 1.2, .09); }],
    dry: [0.05, d => { C(d, 0, 1); N(d, 0, .03, .3, .008, 5000, 1500); }],
    swing: [0.2, d => { N(d, 0, .18, .5, .05, 6000, 1500, .02); }],
    knifehit: [0.12, d => { N(d, 0, .1, .8, .02, 2500, 300); T(d, 0, .08, 160, 80, .6, .03); }],
    magout: [0.15, d => { C(d, 0, .6); N(d, 0, .08, .5, .02, 4500, 1200); N(d, .05, .08, .3, .02, 2500, 500); }],
    magin: [0.12, d => { N(d, 0, .06, .6, .015, 3500, 600); C(d, .03, .8); N(d, .03, .06, .4, .02, 5000, 1500); }],
    bolt: [0.18, d => { N(d, 0, .05, .6, .012, 5000, 1200); C(d, 0, .7); N(d, .09, .06, .7, .02, 4000, 900); C(d, .09, .9); }],
    draw: [0.2, d => { N(d, 0, .2, .35, .07, 3500, 900, .02); }],
    step: [0.14, d => { N(d, 0, .12, .9, .028, 700); N(d, 0, .05, .25, .012, 5000, 2200); }],
    step2: [0.14, d => { N(d, 0, .12, .9, .03, 550); N(d, .01, .05, .2, .012, 4500, 2000); }],
    land: [0.2, d => { N(d, 0, .18, 1, .04, 420); N(d, 0, .06, .3, .015, 3500, 1500); }],
    jump: [0.1, d => { N(d, 0, .1, .5, .03, 900, 100); }],
    impact: [0.07, d => { N(d, 0, .06, .8, .012, 6000, 1800); T(d, 0, .04, 900, 400, .3, .01); }],
    flesh: [0.1, d => { T(d, 0, .09, 190, 90, .9, .03); N(d, 0, .06, .5, .015, 1200, 200); }],
    dink: [0.28, d => { T(d, 0, .25, 2500, 1900, .7, .07); T(d, 0, .2, 3800, 3000, .3, .05); N(d, 0, .03, .5, .008, 8000, 3000); }],
    hurt: [0.14, d => { T(d, 0, .12, 150, 90, .8, .04); N(d, 0, .08, .4, .02, 900, 100); }],
    death: [0.35, d => { T(d, 0, .3, 150, 60, .8, .1); N(d, 0, .25, .5, .08, 700, 80); }],
    bounce: [0.06, d => { T(d, 0, .05, 900, 600, .5, .012); N(d, 0, .03, .4, .008, 6000, 2000); }],
    pin: [0.06, d => { C(d, 0, .5); N(d, 0, .05, .3, .015, 7000, 3000); }],
    throw: [0.16, d => { N(d, 0, .15, .4, .05, 2500, 600, .02); }],
    he: [1.6, d => { N(d, 0, 1.6, 2, .3, 1500); N(d, 0, 1.2, .8, .6, 400); T(d, 0, .6, 90, 26, 1.8, .22); }],
    nuke: [3.5, d => { N(d, 0, 3.5, 2, .9, 900); N(d, 0, 2.5, 1, 1.4, 250); T(d, 0, 1.2, 70, 20, 2.5, .5); }],
    flash: [0.6, d => { N(d, 0, .5, 1.6, .05, 7000, 300); T(d, 0, .2, 220, 70, 1, .06); N(d, 0, .6, .4, .2, 2500, 500); }],
    ring: [3.0, d => { T(d, 0, 3, 3700, 3700, .5, 1.1, .02); T(d, 0, 3, 3740, 3740, .3, 1.1, .02); }],
    smoke: [1.2, d => { N(d, 0, 1.2, .6, .4, 5000, 900, .03); }],
    ignite: [0.9, d => { N(d, 0, .9, 1, .3, 1800, 100, .05); T(d, 0, .3, 120, 60, .5, .1); }],
    fire: [2.0, d => { for (let i = 0; i < d.length; i++) { const t = i / SR; d[i] = (Math.random() * 2 - 1) * (0.5 + 0.5 * Math.sin(t * 9) * Math.sin(t * 23.7)); } N(d, 0, 2, 0, 1e9, 1200, 120); loopFade(d); }],
    beep: [0.1, d => { T(d, 0, .1, 1040, 1040, .8, .05); T(d, 0, .1, 2080, 2080, .3, .04); }],
    plant: [0.35, d => { T(d, 0, .06, 1400, 1400, .6, .03); T(d, .12, .06, 1400, 1400, .6, .03); T(d, .24, .08, 1900, 1900, .7, .04); }],
    defuse: [0.25, d => { N(d, 0, .05, .5, .012, 5000, 1500); C(d, 0, .6); T(d, .1, .12, 880, 880, .5, .06); }],
    pickup: [0.12, d => { N(d, 0, .1, .5, .03, 4000, 1000); C(d, .02, .4); }],
    scope: [0.08, d => { N(d, 0, .08, .3, .02, 6000, 2500); }],
    buy: [0.2, d => { T(d, 0, .07, 880, 880, .5, .04); T(d, .07, .12, 1320, 1320, .5, .06); }],
    deny: [0.18, d => { T(d, 0, .16, 170, 150, .7, .08); }],
    tick: [0.05, d => { T(d, 0, .05, 1000, 1000, .6, .02); }],
    start: [0.5, d => { T(d, 0, .15, 523, 523, .6, .1); T(d, .14, .3, 784, 784, .6, .2); }],
    win: [1.05, d => { T(d, 0, .2, 523, 523, .6, .12); T(d, .15, .2, 659, 659, .6, .12); T(d, .3, .2, 784, 784, .6, .12); T(d, .45, .6, 1047, 1047, .7, .3); }],
    lose: [1.0, d => { T(d, 0, .25, 392, 392, .6, .15); T(d, .2, .25, 330, 330, .6, .15); T(d, .4, .6, 262, 262, .7, .3); }],
    alarm: [0.7, d => { T(d, 0, .18, 880, 880, .6, .1); T(d, .2, .18, 660, 660, .6, .1); T(d, .4, .3, 880, 880, .6, .2); }],
    wind: [6.0, d => { N(d, 0, 6, .8, 1e9, 380, 60, .5); for (let i = 0; i < d.length; i++) { const t = i / SR; d[i] *= 0.6 + 0.4 * Math.sin(t * 1.05) * Math.sin(t * 0.37 + 1); } loopFade(d); }]
  };

  S.init = function () {
    try {
      const AC = window.AudioContext || window.webkitAudioContext; ctx = new AC(); SR = ctx.sampleRate;
      master = ctx.createGain(); master.gain.value = S.vol;
      const comp = ctx.createDynamicsCompressor(); master.connect(comp); comp.connect(ctx.destination);
      for (const k in DEF) { const b = ctx.createBuffer(1, Math.max(8, (DEF[k][0] * SR) | 0), SR); b.copyToChannel(mk(DEF[k][0], DEF[k][1]), 0); S.buf[k] = b; }
      S.ready = true;
    } catch (e) { S.ready = false; }
  };
  S.resume = function () { if (ctx && ctx.state === 'suspended') ctx.resume(); };
  S.setVol = function (v) { S.vol = v; if (master) master.gain.value = v; };
  // 播放：给定坐标则做距离衰减 / 声像 / 遮挡低通
  S.play = function (name, x, y, z, vol, noPos) {
    if (!S.ready) return; const b = S.buf[name]; if (!b) return;
    let g = vol === undefined ? 1 : vol, pan = 0, lpf = 0;
    if (x !== undefined && !noPos) {
      const L = S.lis, dx = x - L.x, dy = y - L.y, dz = z - L.z, d = Math.hypot(dx, dy, dz);
      g *= 1 / (1 + Math.pow(d / 7, 1.7)); if (g < 0.004) return;
      pan = M.clamp((dx * L.rx + dz * L.rz) / (d + 0.5), -1, 1) * 0.85;
      if (d > 18) lpf = 16000 / (1 + (d - 18) / 14);
      if (L.occ && L.occ(x, y, z)) { g *= 0.6; lpf = Math.min(lpf || 16000, 1100); }
    }
    const src = ctx.createBufferSource(); src.buffer = b; src.playbackRate.value = 0.96 + Math.random() * 0.08;
    const gn = ctx.createGain(); gn.gain.value = g; let node = src;
    if (lpf) { const f = ctx.createBiquadFilter(); f.type = 'lowpass'; f.frequency.value = lpf; node.connect(f); node = f; }
    node.connect(gn);
    if (pan && ctx.createStereoPanner) { const p = ctx.createStereoPanner(); p.pan.value = pan; gn.connect(p); p.connect(master); } else gn.connect(master);
    src.start();
  };
  S.loop = function (name, vol) {
    if (!S.ready) return; const src = ctx.createBufferSource(); src.buffer = S.buf[name]; src.loop = true;
    const gn = ctx.createGain(); gn.gain.value = vol; src.connect(gn); gn.connect(master); src.start(); return src;
  };
})();
```

## `js/gfx.js`

```js
(function () {
  'use strict';
  const CS = window.CS, M = CS.M, m4 = M.m4;
  const G = CS.gfx = {};
  let gl, canvas, ibo, shSize = 2048, progLit, progSpr, progSky, progDepth, texArr, sprTex, shTex, shFbo;
  const U = {}, V = m4.create(), P = m4.create(), VP = m4.create(), SVP = m4.create();
  G.VP = VP;

  const TEX = ['white', 'sandwall', 'plaster', 'sand', 'cobble', 'crate', 'door', 'concrete', 'rock', 'brick', 'corr', 'asphalt', 'tile', 'window', 'ammo', 'planks', 'hazard', 'roof', 'awning', 'signA', 'signB', 'snow', 'log', 'panel', 'grate', 'ice', 'mudwall', 'metal'];
  const TS = [1, 3.2, 3.2, 4, 3, 2, 2, 4, 4, 2.4, 2.4, 4, 2.4, 1.5, 2, 2, 1.6, 2.4, 2, 1.5, 1.5, 4, 2.4, 3, 1.2, 4, 3.2, 2];
  G.texIndex = n => { const i = TEX.indexOf(n); return i < 0 ? 0 : i; };

  // ---------- 着色器 ----------
  const LIT_V = `#version 300 es
layout(location=0) in vec3 aP;layout(location=1) in vec3 aN;layout(location=2) in vec3 aT;layout(location=3) in vec3 aC;
uniform mat4 uVP,uSVP;out vec3 vP,vN,vT,vC,vS;
void main(){vP=aP;vN=aN;vT=aT;vC=aC;vS=(uSVP*vec4(aP+aN*0.05,1.)).xyz*0.5+0.5;gl_Position=uVP*vec4(aP,1.);}`;
  const LIT_F = `#version 300 es
precision highp float;precision highp sampler2DArray;precision highp sampler2DShadow;
uniform sampler2DArray uTex;uniform sampler2DShadow uSh;
uniform vec3 uCam,uSun,uSunC,uSky,uGnd,uFog;uniform float uFogD,uAmb;uniform vec4 uLight;
in vec3 vP,vN,vT,vC,vS;out vec4 o;
void main(){
 vec3 t=texture(uTex,vT).rgb;vec3 n=normalize(vN);
 float ndl=max(dot(n,uSun),0.),sh=0.;
 if(ndl>0.){vec2 px=vec2(1./float(textureSize(uSh,0).x));float z=vS.z-.0006;
  sh=(texture(uSh,vec3(vS.xy+px*vec2(-.5,-.5),z))+texture(uSh,vec3(vS.xy+px*vec2(.5,-.5),z))+texture(uSh,vec3(vS.xy+px*vec2(-.5,.5),z))+texture(uSh,vec3(vS.xy+px*vec2(.5,.5),z)))*.25;}
 vec3 c=t*vC*(mix(uGnd,uSky,n.y*.5+.5)*uAmb+uSunC*ndl*sh);
 vec3 L=uLight.xyz-vP;float d2=dot(L,L);
 c+=t*vC*uLight.w*max(dot(n,L*inversesqrt(d2+.001)),0.)/(1.+d2*.12);
 c=mix(c,uFog,1.-exp(-length(vP-uCam)*uFogD));
 o=vec4(c,1.);}`;
  const DEPTH_V = `#version 300 es
layout(location=0) in vec3 aP;uniform mat4 uVP;void main(){gl_Position=uVP*vec4(aP,1.);}`;
  const DEPTH_F = `#version 300 es
precision mediump float;void main(){}`;
  const SKY_V = `#version 300 es
out vec2 vN;void main(){vec2 p=vec2(float((gl_VertexID<<1)&2),float(gl_VertexID&2));vN=p*2.-1.;gl_Position=vec4(vN,1.,1.);}`;
  const SKY_F = `#version 300 es
precision highp float;uniform vec3 uR,uU,uF,uSun,uZen,uHor,uFog,uSunC;uniform vec2 uTan;uniform float uTime,uCloud;
in vec2 vN;out vec4 o;
float h(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453);}
float n(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);return mix(mix(h(i),h(i+vec2(1,0)),f.x),mix(h(i+vec2(0,1)),h(i+vec2(1,1)),f.x),f.y);}
float fbm(vec2 p){float a=.5,s=0.;for(int i=0;i<4;i++){s+=a*n(p);p*=2.03;a*=.5;}return s;}
void main(){vec3 d=normalize(uF+uR*vN.x*uTan.x+uU*vN.y*uTan.y);float y=max(d.y,0.);
 vec3 c=mix(uHor,uZen,pow(y,.55));float s=max(dot(d,uSun),0.);c+=uSunC*(pow(s,900.)*6.+pow(s,10.)*.22);
 if(d.y>.01){float cl=fbm(d.xz/(d.y+.12)*1.3+vec2(uTime*.006,0.));c=mix(c,vec3(1.),smoothstep(.48,.78,cl)*uCloud*smoothstep(.01,.2,d.y));}
 o=vec4(mix(uFog,c,smoothstep(-.03,.1,d.y)),1.);}`;
  const SPR_V = `#version 300 es
layout(location=0) in vec3 aP;layout(location=1) in vec2 aUV;layout(location=2) in vec4 aC;uniform mat4 uVP;out vec2 vUV;out vec4 vC;
void main(){vUV=aUV;vC=aC;gl_Position=uVP*vec4(aP,1.);}`;
  const SPR_F = `#version 300 es
precision highp float;uniform sampler2D uTex;in vec2 vUV;in vec4 vC;out vec4 o;void main(){float a=texture(uTex,vUV).a;o=vec4(vC.rgb*a,vC.a*a);}`;

  function mkProg(vs, fs) {
    const p = gl.createProgram();
    for (const [t, s] of [[gl.VERTEX_SHADER, vs], [gl.FRAGMENT_SHADER, fs]]) { const sh = gl.createShader(t); gl.shaderSource(sh, s); gl.compileShader(sh); if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) console.error(gl.getShaderInfoLog(sh)); gl.attachShader(p, sh); }
    gl.linkProgram(p); if (!gl.getProgramParameter(p, gl.LINK_STATUS)) console.error(gl.getProgramInfoLog(p));
    return p;
  }
  function uni(p, names) { const o = {}; for (const n of names) o[n] = gl.getUniformLocation(p, n); return o; }

  // ---------- 程序化贴图 ----------
  const S = 512, NT = new Float32Array(65536);
  (function () {
    for (let i = 0; i < 65536; i++) NT[i] = Math.random();
    for (let p = 0; p < 5; p++) { const t = new Float32Array(65536); for (let y = 0; y < 256; y++) for (let x = 0; x < 256; x++) { let s = 0; for (let j = -1; j <= 1; j++) for (let i = -1; i <= 1; i++) s += NT[(((y + j + 256) & 255) << 8) | ((x + i + 256) & 255)]; t[(y << 8) | x] = s / 9; } NT.set(t); }
    let mn = 1, mx = 0; for (let i = 0; i < 65536; i++) { if (NT[i] < mn) mn = NT[i]; if (NT[i] > mx) mx = NT[i]; }
    for (let i = 0; i < 65536; i++) NT[i] = (NT[i] - mn) / (mx - mn);
  })();
  const R = (a, b) => a + Math.random() * (b - a);
  function shade(hex, k) { return `rgb(${Math.min(255, (hex >> 16 & 255) * k) | 0},${Math.min(255, (hex >> 8 & 255) * k) | 0},${Math.min(255, (hex & 255) * k) | 0})`; }
  function grain(c, amt, sc, fine) {
    const g = c.getContext('2d'), im = g.getImageData(0, 0, S, S), d = im.data;
    for (let y = 0; y < S; y++) for (let x = 0; x < S; x++) {
      const n = NT[(((y * sc) & 255) << 8) | ((x * sc) & 255)] * 0.65 + NT[(((y * sc * 4) & 255) << 8) | ((x * sc * 4) & 255)] * 0.35;
      const k = 1 + (n - 0.5) * amt + (Math.random() - 0.5) * (fine || 0), i = (y * S + x) * 4;
      d[i] = Math.min(255, d[i] * k); d[i + 1] = Math.min(255, d[i + 1] * k); d[i + 2] = Math.min(255, d[i + 2] * k);
    }
    g.putImageData(im, 0, 0);
  }
  function blot(g, n, cols, rmax, alpha) {
    for (let i = 0; i < n; i++) {
      const x = R(0, S), y = R(0, S), r = R(rmax * 0.3, rmax), c = M.pick(cols);
      for (let ox = -S; ox <= S; ox += S) for (let oy = -S; oy <= S; oy += S) {
        if (x + ox + r < 0 || x + ox - r > S || y + oy + r < 0 || y + oy - r > S) continue;
        const gr = g.createRadialGradient(x + ox, y + oy, 0, x + ox, y + oy, r); gr.addColorStop(0, c); gr.addColorStop(1, 'rgba(0,0,0,0)');
        g.fillStyle = gr; g.globalAlpha = alpha; g.fillRect(x + ox - r, y + oy - r, 2 * r, 2 * r);
      }
    }
    g.globalAlpha = 1;
  }
  function crack(g, n, col, w) { g.strokeStyle = col; g.lineWidth = w; for (let i = 0; i < n; i++) { let x = R(0, S), y = R(0, S); g.beginPath(); g.moveTo(x, y); for (let k = 0; k < 6; k++) { x += R(-32, 32); y += R(-32, 32); g.lineTo(x, y); } g.stroke(); } }
  const sign = ch => g => { g.fillStyle = '#d9c9a0'; g.fillRect(0, 0, S, S); g.strokeStyle = '#7a2318'; g.lineWidth = 22; g.strokeRect(24, 24, S - 48, S - 48); g.fillStyle = '#7a2318'; g.font = 'bold 400px Arial'; g.textAlign = 'center'; g.textBaseline = 'middle'; g.fillText(ch, S / 2, S / 2 + 20); };
  const PAINT = [
    g => { g.fillStyle = '#fff'; g.fillRect(0, 0, S, S); },
    g => { g.fillStyle = '#8f7a58'; g.fillRect(0, 0, S, S); for (let r = 0; r < 8; r++) for (let x = -64 * (r % 2); x < S; x += 128) { g.fillStyle = shade(0xc9b183, R(0.86, 1.1)); g.fillRect(x + 2, r * 64 + 2, 124, 60); g.fillStyle = 'rgba(255,240,210,.10)'; g.fillRect(x + 2, r * 64 + 2, 124, 5); g.fillStyle = 'rgba(0,0,0,.10)'; g.fillRect(x + 2, r * 64 + 56, 124, 6); } },
    g => { g.fillStyle = '#d6c49a'; g.fillRect(0, 0, S, S); blot(g, 50, ['rgba(255,245,215,.5)', 'rgba(120,95,60,.45)'], 110, .35); crack(g, 7, 'rgba(70,55,35,.5)', 1); },
    g => { g.fillStyle = '#cdb27e'; g.fillRect(0, 0, S, S); g.strokeStyle = 'rgba(120,95,55,.16)'; g.lineWidth = 2; for (let y = 0; y < S; y += 9) { g.beginPath(); for (let x = 0; x <= S; x += 16) g.lineTo(x, y + Math.sin(x * 0.049 + y * 0.07) * 3); g.stroke(); } },
    g => { g.fillStyle = '#6f6352'; g.fillRect(0, 0, S, S); for (let r = 0; r < 8; r++) for (let c = 0; c < 8; c++) { g.fillStyle = shade(0xa39479, R(0.82, 1.12)); g.fillRect(c * 64 + 2, r * 64 + 2, 60, 60); } },
    g => { g.fillStyle = '#9b6b3a'; g.fillRect(0, 0, S, S); for (let i = 0; i < 6; i++) { g.fillStyle = shade(0x9b6b3a, R(0.85, 1.12)); g.fillRect(0, i * 86 + 2, S, 82); } g.fillStyle = '#7a5128'; g.fillRect(0, 0, S, 46); g.fillRect(0, S - 46, S, 46); g.fillRect(0, 0, 46, S); g.fillRect(S - 46, 0, 46, S); g.save(); g.translate(S / 2, S / 2); g.rotate(Math.PI / 4); g.fillRect(-S * 0.62, -22, S * 1.24, 44); g.restore(); g.strokeStyle = 'rgba(0,0,0,.35)'; g.lineWidth = 2; g.strokeRect(46, 46, S - 92, S - 92); g.strokeRect(1, 1, S - 2, S - 2); g.fillStyle = '#2a2018'; for (const [x, y] of [[23, 23], [S - 23, 23], [23, S - 23], [S - 23, S - 23], [S / 2, 23], [S / 2, S - 23], [23, S / 2], [S - 23, S / 2]]) { g.beginPath(); g.arc(x, y, 5, 0, 7); g.fill(); } },
    g => { g.fillStyle = '#4f6b5c'; g.fillRect(0, 0, S, S); for (let r = 0; r < 3; r++) for (let c = 0; c < 2; c++) { const x = c * 256 + 26, y = r * 170 + 22; g.fillStyle = 'rgba(0,0,0,.28)'; g.fillRect(x, y, 204, 132); g.fillStyle = '#587a68'; g.fillRect(x + 5, y + 5, 194, 122); g.fillStyle = 'rgba(255,255,255,.10)'; g.fillRect(x + 5, y + 5, 194, 6); } g.fillStyle = 'rgba(90,50,25,.55)'; for (let i = 0; i < 40; i++) g.fillRect(R(0, S), R(S * 0.6, S), R(4, 40), R(2, 10)); g.fillStyle = '#26332c'; for (let x = 20; x < S; x += 40) { g.beginPath(); g.arc(x, 10, 4, 0, 7); g.fill(); g.beginPath(); g.arc(x, S - 10, 4, 0, 7); g.fill(); } },
    g => { g.fillStyle = '#8e8d88'; g.fillRect(0, 0, S, S); g.fillStyle = 'rgba(0,0,0,.25)'; for (let i = 0; i < S; i += 256) { g.fillRect(i, 0, 3, S); g.fillRect(0, i, S, 3); } g.fillStyle = 'rgba(255,255,255,.08)'; for (let i = 0; i < S; i += 256) { g.fillRect(i + 3, 0, 2, S); g.fillRect(0, i + 3, S, 2); } for (let i = 0; i < 30; i++) { g.fillStyle = `rgba(40,40,38,${R(.03, .1)})`; g.fillRect(R(0, S), R(0, S), R(3, 14), R(40, 200)); } },
    g => { g.fillStyle = '#6a5d4f'; g.fillRect(0, 0, S, S); blot(g, 70, ['rgba(40,32,24,.55)', 'rgba(150,132,110,.5)', 'rgba(90,76,62,.5)'], 90, .5); crack(g, 10, 'rgba(20,15,10,.6)', 2); },
    g => { g.fillStyle = '#5e4a3e'; g.fillRect(0, 0, S, S); for (let r = 0; r < 16; r++) for (let x = -48 * (r % 2); x < S; x += 96) { g.fillStyle = shade(0x8c4a36, R(0.8, 1.15)); g.fillRect(x + 2, r * 32 + 2, 92, 28); } },
    g => { g.fillStyle = '#d4d4d4'; g.fillRect(0, 0, S, S); for (let x = 0; x < S; x += 32) { g.fillStyle = 'rgba(0,0,0,.30)'; g.fillRect(x, 0, 7, S); g.fillStyle = 'rgba(255,255,255,.35)'; g.fillRect(x + 12, 0, 8, S); g.fillStyle = 'rgba(0,0,0,.12)'; g.fillRect(x + 26, 0, 6, S); } g.fillStyle = 'rgba(0,0,0,.35)'; g.fillRect(0, 0, S, 16); g.fillRect(0, S - 16, S, 16); },
    g => { g.fillStyle = '#3a3a3c'; g.fillRect(0, 0, S, S); for (let i = 0; i < 5000; i++) { const v = R(30, 110) | 0; g.fillStyle = `rgba(${v},${v},${v},.5)`; g.fillRect(R(0, S), R(0, S), R(1, 3), R(1, 3)); } },
    g => { g.fillStyle = '#7d786c'; g.fillRect(0, 0, S, S); for (let r = 0; r < 4; r++) for (let c = 0; c < 4; c++) { g.fillStyle = shade(0xc9c2b0, R(0.9, 1.06)); g.fillRect(c * 128 + 3, r * 128 + 3, 122, 122); } },
    g => { g.fillStyle = '#5a3d22'; g.fillRect(0, 0, S, S); for (let y = 0; y < S; y += 14) { g.fillStyle = 'rgba(0,0,0,.3)'; g.fillRect(0, y, S, 3); } g.fillStyle = '#141a22'; g.fillRect(96, 40, 320, 432); const gr = g.createLinearGradient(96, 40, 416, 472); gr.addColorStop(0, 'rgba(120,160,200,.35)'); gr.addColorStop(.5, 'rgba(0,0,0,0)'); gr.addColorStop(1, 'rgba(90,120,160,.2)'); g.fillStyle = gr; g.fillRect(96, 40, 320, 432); g.fillStyle = '#5a3d22'; g.fillRect(250, 40, 12, 432); g.fillRect(96, 250, 320, 12); },
    g => { g.fillStyle = '#59633a'; g.fillRect(0, 0, S, S); for (let i = 0; i < 6; i++) { g.fillStyle = shade(0x59633a, R(0.86, 1.1)); g.fillRect(0, i * 86 + 2, S, 82); } g.fillStyle = '#3f4728'; g.fillRect(0, 0, S, 40); g.fillRect(0, S - 40, S, 40); g.fillRect(0, 0, 40, S); g.fillRect(S - 40, 0, 40, S); g.fillStyle = 'rgba(230,225,190,.75)'; g.font = 'bold 84px Arial'; g.textAlign = 'center'; g.fillText('AMMO', S / 2, S / 2 + 28); g.font = 'bold 44px Arial'; g.fillText('7.62 x 39', S / 2, S / 2 + 96); },
    g => { g.fillStyle = '#4a3219'; g.fillRect(0, 0, S, S); for (let x = 0; x < S; x += 64) { g.fillStyle = shade(0x6b4a2a, R(0.82, 1.15)); g.fillRect(x + 2, 0, 60, S); } },
    g => { g.fillStyle = '#d6a81e'; g.fillRect(0, 0, S, S); g.fillStyle = '#1c1c1c'; for (let x = -S; x < S * 2; x += 128) { g.beginPath(); g.moveTo(x, 0); g.lineTo(x + 64, 0); g.lineTo(x + 64 + S, S); g.lineTo(x + S, S); g.fill(); } },
    g => { g.fillStyle = '#a8553a'; g.fillRect(0, 0, S, S); for (let r = 0; r < 8; r++) for (let x = -(r % 2) * 32; x < S; x += 64) { g.fillStyle = shade(0xa8553a, R(0.82, 1.12)); g.fillRect(x + 1, r * 64, 62, 32); g.beginPath(); g.arc(x + 32, r * 64 + 32, 31, 0, Math.PI); g.fill(); } },
    g => { for (let x = 0; x < S; x += 64) { g.fillStyle = (x / 64) % 2 ? '#d8c9a8' : '#a33a2c'; g.fillRect(x, 0, 64, S); } },
    sign('A'), sign('B'),
    g => { g.fillStyle = '#e9eef5'; g.fillRect(0, 0, S, S); blot(g, 40, ['rgba(190,210,235,.5)', 'rgba(255,255,255,.6)'], 100, .4); },
    g => { g.fillStyle = '#3d2713'; g.fillRect(0, 0, S, S); for (let y = 0; y < S; y += 64) { const gr = g.createLinearGradient(0, y, 0, y + 64); gr.addColorStop(0, '#8a6038'); gr.addColorStop(.5, '#6e4a2c'); gr.addColorStop(1, '#4a301a'); g.fillStyle = gr; g.fillRect(0, y, S, 62); } },
    g => { g.fillStyle = '#aab0b5'; g.fillRect(0, 0, S, S); g.fillStyle = 'rgba(0,0,0,.3)'; for (let i = 0; i < S; i += 256) { g.fillRect(i, 0, 3, S); g.fillRect(0, i, S, 3); } g.fillStyle = '#5c6166'; for (let x = 14; x < S; x += 256) for (let y = 14; y < S; y += 256) { g.beginPath(); g.arc(x, y, 4, 0, 7); g.fill(); g.beginPath(); g.arc(x + 228, y + 228, 4, 0, 7); g.fill(); } },
    g => { g.fillStyle = '#3c4046'; g.fillRect(0, 0, S, S); g.strokeStyle = 'rgba(160,170,180,.35)'; g.lineWidth = 3; for (let i = -S; i < S; i += 32) { g.beginPath(); g.moveTo(i, 0); g.lineTo(i + S, S); g.stroke(); g.beginPath(); g.moveTo(i + S, 0); g.lineTo(i, S); g.stroke(); } },
    g => { g.fillStyle = '#a9cfe0'; g.fillRect(0, 0, S, S); blot(g, 30, ['rgba(255,255,255,.5)', 'rgba(80,130,170,.4)'], 110, .4); crack(g, 14, 'rgba(255,255,255,.7)', 1.5); },
    g => { g.fillStyle = '#b39366'; g.fillRect(0, 0, S, S); for (let y = 0; y < S; y += 42) { g.fillStyle = `rgba(${Math.random() < .5 ? '255,235,200' : '60,40,20'},.08)`; g.fillRect(0, y, S, 40); } },
    g => { g.fillStyle = '#8f9499'; g.fillRect(0, 0, S, S); for (let y = 0; y < S; y += 2) { const c = Math.random() < .5 ? 'rgba(255,255,255,.05)' : 'rgba(0,0,0,.05)'; g.fillStyle = c; g.fillRect(0, y, S, 2); } }
  ];
  const GRAIN = [0, .22, .16, .2, .2, .22, .2, .18, .4, .2, .12, .25, .1, .12, .2, .28, .15, .22, .15, .14, .14, .06, .3, .08, .12, .12, .22, .1];
  function mkTexArray() {
    texArr = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D_ARRAY, texArr);
    gl.texImage3D(gl.TEXTURE_2D_ARRAY, 0, gl.RGBA8, S, S, PAINT.length, 0, gl.RGBA, gl.UNSIGNED_BYTE, null);
    const buf = new Uint8Array(S * S * 4);
    PAINT.forEach((fn, li) => {
      const c = document.createElement('canvas'); c.width = c.height = S; const g = c.getContext('2d'); fn(g); if (GRAIN[li]) grain(c, GRAIN[li], li % 3 === 0 ? 2 : 1, 0.04);
      const d = g.getImageData(0, 0, S, S).data;
      for (let y = 0; y < S; y++) buf.set(d.subarray((S - 1 - y) * S * 4, (S - y) * S * 4), y * S * 4); // 翻转行，保证 v 向上
      gl.texSubImage3D(gl.TEXTURE_2D_ARRAY, 0, 0, 0, li, S, S, 1, gl.RGBA, gl.UNSIGNED_BYTE, buf);
    });
    gl.generateMipmap(gl.TEXTURE_2D_ARRAY);
    gl.texParameteri(gl.TEXTURE_2D_ARRAY, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
    gl.texParameteri(gl.TEXTURE_2D_ARRAY, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    const ext = gl.getExtension('EXT_texture_filter_anisotropic'); if (ext) gl.texParameterf(gl.TEXTURE_2D_ARRAY, ext.TEXTURE_MAX_ANISOTROPY_EXT, 8);
  }
  function mkAtlas() {
    const c = document.createElement('canvas'); c.width = c.height = 512; const g = c.getContext('2d'), im = g.createImageData(512, 512), d = im.data;
    for (let y = 0; y < 512; y++) for (let x = 0; x < 512; x++) {
      const tx = x >> 8, ty = y >> 8, px = (x & 255) - 127.5, py = (y & 255) - 127.5, r = Math.hypot(px, py) / 128, n = NT[(((y * 2) & 255) << 8) | ((x * 2) & 255)]; let a = 0;
      if (tx === 0 && ty === 0) a = Math.pow(Math.max(0, 1 - r * 1.05), 1.3) * (0.5 + 0.7 * n);
      else if (tx === 1 && ty === 0) a = Math.pow(Math.max(0, 1 - r), 2.2);
      else if (tx === 0 && ty === 1) { const an = Math.atan2(py, px); a = Math.min(1, Math.pow(Math.abs(Math.cos(an * 3)), 60) * Math.max(0, 1 - r) + Math.pow(Math.max(0, 1 - r * 2.2), 2)); }
      else a = r < 0.22 ? 1 : r < 0.55 ? Math.max(0, 1 - (r - 0.22) / 0.33) * (0.6 + 0.6 * n) : 0;
      const i = (y * 512 + x) * 4; d[i] = d[i + 1] = d[i + 2] = 255; d[i + 3] = Math.max(0, Math.min(1, a)) * 255;
    }
    g.putImageData(im, 0, 0);
    sprTex = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D, sprTex);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, c);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  }
  function mkShadow() {
    shSize = Math.min(4096, gl.getParameter(gl.MAX_TEXTURE_SIZE));
    shTex = gl.createTexture(); gl.bindTexture(gl.TEXTURE_2D, shTex);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.DEPTH_COMPONENT24, shSize, shSize, 0, gl.DEPTH_COMPONENT, gl.UNSIGNED_INT, null);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_COMPARE_MODE, gl.COMPARE_REF_TO_TEXTURE); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_COMPARE_FUNC, gl.LEQUAL);
    shFbo = gl.createFramebuffer(); gl.bindFramebuffer(gl.FRAMEBUFFER, shFbo);
    gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.DEPTH_ATTACHMENT, gl.TEXTURE_2D, shTex, 0); gl.drawBuffers([gl.NONE]); gl.readBuffer(gl.NONE);
    gl.bindFramebuffer(gl.FRAMEBUFFER, null);
  }

  // ---------- 几何批次 ----------
  const FC = [[0, 1, [5, 1, 3, 7]], [0, -1, [0, 4, 6, 2]], [2, 1, [6, 7, 3, 2]], [2, -1, [0, 1, 5, 4]], [1, 1, [4, 5, 7, 6]], [1, -1, [1, 0, 2, 3]]];
  const UVF = [[0, 0], [1, 0], [1, 1], [0, 1]];
  class Batch {
    constructor(cap) { this.cap = cap * 4; this.f = new Float32Array(this.cap * 12); this.n = 0; this.st = new CS.Stack(); this._X = new Float32Array(8); this._Y = new Float32Array(8); this._Z = new Float32Array(8); }
    init() {
      this.vao = gl.createVertexArray(); gl.bindVertexArray(this.vao); this.vbo = gl.createBuffer(); gl.bindBuffer(gl.ARRAY_BUFFER, this.vbo);
      gl.bufferData(gl.ARRAY_BUFFER, this.f.byteLength, gl.DYNAMIC_DRAW);
      for (let i = 0; i < 4; i++) { gl.enableVertexAttribArray(i); gl.vertexAttribPointer(i, 3, gl.FLOAT, false, 48, i * 12); }
      gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo); gl.bindVertexArray(null);
    }
    reset() { this.n = 0; }
    v(x, y, z, nx, ny, nz, u, v, l, r, g, b) { const n = this.n; if (n >= this.cap) return; const f = this.f, o = n * 12; f[o] = x; f[o + 1] = y; f[o + 2] = z; f[o + 3] = nx; f[o + 4] = ny; f[o + 5] = nz; f[o + 6] = u; f[o + 7] = v; f[o + 8] = l; f[o + 9] = r; f[o + 10] = g; f[o + 11] = b; this.n = n + 1; }
    q(p0, p1, p2, p3, nx, ny, nz, L, r, g, b, uv) { this.v(p0[0], p0[1], p0[2], nx, ny, nz, uv[0], uv[1], L, r, g, b); this.v(p1[0], p1[1], p1[2], nx, ny, nz, uv[2], uv[3], L, r, g, b); this.v(p2[0], p2[1], p2[2], nx, ny, nz, uv[4], uv[5], L, r, g, b); this.v(p3[0], p3[1], p3[2], nx, ny, nz, uv[6], uv[7], L, r, g, b); }
    // 以当前矩阵栈为变换的盒体（UV 贴合每个面）
    box(hx, hy, hz, L, r, g, b) {
      const m = this.st.m, X = this._X, Y = this._Y, Z = this._Z;
      for (let i = 0; i < 8; i++) { const x = i & 1 ? hx : -hx, y = i & 2 ? hy : -hy, z = i & 4 ? hz : -hz; X[i] = m[0] * x + m[4] * y + m[8] * z + m[12]; Y[i] = m[1] * x + m[5] * y + m[9] * z + m[13]; Z[i] = m[2] * x + m[6] * y + m[10] * z + m[14]; }
      for (let f = 0; f < 6; f++) {
        const F = FC[f], c0 = f < 2 ? 0 : f < 4 ? 4 : 8, sg = F[1], ci = F[2];
        let nx = m[c0] * sg, ny = m[c0 + 1] * sg, nz = m[c0 + 2] * sg; const l = Math.hypot(nx, ny, nz) || 1; nx /= l; ny /= l; nz /= l;
        for (let k = 0; k < 4; k++) { const c = ci[k]; this.v(X[c], Y[c], Z[c], nx, ny, nz, UVF[k][0], UVF[k][1], L, r, g, b); }
      }
    }
    bx(hx, hy, hz, c) { this.box(hx, hy, hz, 0, c[0], c[1], c[2]); }
    // 沿 Z 轴的圆柱（平滑法线）
    cyl(cx, cy, cz, rad, len, L, r, g, b, seg) {
      seg = seg || 8; const m = this.st.m, h = len / 2;
      const P = (x, y, z) => [m[0] * x + m[4] * y + m[8] * z + m[12], m[1] * x + m[5] * y + m[9] * z + m[13], m[2] * x + m[6] * y + m[10] * z + m[14]];
      const Nn = (x, y, z) => { const nx = m[0] * x + m[4] * y + m[8] * z, ny = m[1] * x + m[5] * y + m[9] * z, nz = m[2] * x + m[6] * y + m[10] * z, l = Math.hypot(nx, ny, nz) || 1; return [nx / l, ny / l, nz / l]; };
      const nf = Nn(0, 0, -1), nb = Nn(0, 0, 1);
      for (let i = 0; i < seg; i++) {
        const a0 = i / seg * 6.2832, a1 = (i + 1) / seg * 6.2832, c0 = Math.cos(a0), s0 = Math.sin(a0), c1 = Math.cos(a1), s1 = Math.sin(a1);
        const A = P(cx + rad * c0, cy + rad * s0, cz - h), B = P(cx + rad * c1, cy + rad * s1, cz - h), C = P(cx + rad * c1, cy + rad * s1, cz + h), D = P(cx + rad * c0, cy + rad * s0, cz + h);
        const n0 = Nn(c0, s0, 0), n1 = Nn(c1, s1, 0);
        this.v(A[0], A[1], A[2], n0[0], n0[1], n0[2], 0, 0, L, r, g, b); this.v(B[0], B[1], B[2], n1[0], n1[1], n1[2], 1, 0, L, r, g, b);
        this.v(C[0], C[1], C[2], n1[0], n1[1], n1[2], 1, 1, L, r, g, b); this.v(D[0], D[1], D[2], n0[0], n0[1], n0[2], 0, 1, L, r, g, b);
        const cF = P(cx, cy, cz - h), cB = P(cx, cy, cz + h);
        this.v(cF[0], cF[1], cF[2], nf[0], nf[1], nf[2], .5, .5, L, r, g, b); this.v(B[0], B[1], B[2], nf[0], nf[1], nf[2], 0, 0, L, r, g, b); this.v(A[0], A[1], A[2], nf[0], nf[1], nf[2], 1, 0, L, r, g, b); this.v(A[0], A[1], A[2], nf[0], nf[1], nf[2], 1, 0, L, r, g, b);
        this.v(cB[0], cB[1], cB[2], nb[0], nb[1], nb[2], .5, .5, L, r, g, b); this.v(D[0], D[1], D[2], nb[0], nb[1], nb[2], 0, 0, L, r, g, b); this.v(C[0], C[1], C[2], nb[0], nb[1], nb[2], 1, 0, L, r, g, b); this.v(C[0], C[1], C[2], nb[0], nb[1], nb[2], 1, 0, L, r, g, b);
      }
    }
    // 两点之间的方柱（肢体 / 手臂）
    seg(x0, y0, z0, x1, y1, z1, wx, wy, c) {
      const dx = x1 - x0, dy = y1 - y0, dz = z1 - z0, l = Math.hypot(dx, dy, dz); if (l < 1e-4) return; const st = this.st;
      st.push(); st.tr((x0 + x1) / 2, (y0 + y1) / 2, (z0 + z1) / 2); st.ry(Math.atan2(dx, dz)); st.rx(-Math.asin(dy / l)); this.bx(wx / 2, wy / 2, l / 2, c); st.pop();
    }
    // 世界坐标轴对齐盒（世界 UV 或贴合 UV），mask 位：1+X 2-X 4+Y 8-Y 16+Z 32-Z
    wbox(x0, y0, z0, x1, y1, z1, L, r, g, b, fit, mask, top) {
      const s = TS[L] || 2; if (mask === undefined) mask = 63;
      for (let f = 0; f < 6; f++) {
        if (!(mask & (1 << f))) continue; const F = FC[f], ax = F[0], sg = F[1], ci = F[2];
        const nx = ax === 0 ? sg : 0, ny = ax === 1 ? sg : 0, nz = ax === 2 ? sg : 0;
        const tr = f === 2 && top ? top[0] : r, tg = f === 2 && top ? top[1] : g, tb = f === 2 && top ? top[2] : b;
        for (let k = 0; k < 4; k++) {
          const c = ci[k], x = c & 1 ? x1 : x0, y = c & 2 ? y1 : y0, z = c & 4 ? z1 : z0; let u, v;
          if (fit) { u = UVF[k][0]; v = UVF[k][1]; }
          else if (ax === 0) { u = (sg > 0 ? -z : z) / s; v = y / s; }
          else if (ax === 1) { u = x / s; v = (sg > 0 ? -z : z) / s; }
          else { u = (sg > 0 ? x : -x) / s; v = y / s; }
          this.v(x, y, z, nx, ny, nz, u, v, L, tr, tg, tb);
        }
      }
    }
    wfloor(x0, z0, x1, z1, y, L, col, ao) {
      const nx = Math.max(1, Math.round((x1 - x0))), nz = Math.max(1, Math.round((z1 - z0))), s = TS[L] || 2;
      for (let j = 0; j < nz; j++) for (let i = 0; i < nx; i++) {
        const xa = x0 + (x1 - x0) * i / nx, xb = x0 + (x1 - x0) * (i + 1) / nx, za = z0 + (z1 - z0) * j / nz, zb = z0 + (z1 - z0) * (j + 1) / nz;
        const a00 = ao(xa, za), a10 = ao(xb, za), a11 = ao(xb, zb), a01 = ao(xa, zb);
        this.v(xa, y, zb, 0, 1, 0, xa / s, -zb / s, L, col[0] * a01, col[1] * a01, col[2] * a01); this.v(xb, y, zb, 0, 1, 0, xb / s, -zb / s, L, col[0] * a11, col[1] * a11, col[2] * a11);
        this.v(xb, y, za, 0, 1, 0, xb / s, -za / s, L, col[0] * a10, col[1] * a10, col[2] * a10); this.v(xa, y, za, 0, 1, 0, xa / s, -za / s, L, col[0] * a00, col[1] * a00, col[2] * a00);
      }
    }
    wramp(x0, z0, x1, z1, lo, hi, dir, L, r, g, b) {
      const s = TS[L] || 2, yb = lo - 0.6, dx = x1 - x0, dz = z1 - z0;
      const ax = dir === 1 ? 1 : dir === 2 ? -1 : 0, az = dir === 3 ? 1 : dir === 4 ? -1 : 0, ux = dir === 3 ? 1 : dir === 4 ? -1 : 0, uz = dir === 1 ? -1 : dir === 2 ? 1 : 0;
      const P = (a, bb, h) => dir === 3 ? [x0 + dx * a, h, z0 + dz * bb] : dir === 4 ? [x1 - dx * a, h, z1 - dz * bb] : dir === 1 ? [x0 + dx * bb, h, z1 - dz * a] : [x1 - dx * bb, h, z0 + dz * a];
      const g = (hi - lo) / (dir <= 2 ? dx : dz), l = Math.hypot(g, 1);
      const E = (p0, p1, p2, p3, nx, ny, nz) => { const uv = [p0[0] / s, -p0[2] / s, p1[0] / s, -p1[2] / s, p2[0] / s, -p2[2] / s, p3[0] / s, -p3[2] / s]; if (Math.abs(ny) < 0.5) for (let k = 1; k < 8; k += 2) uv[k] = [p0, p1, p2, p3][k >> 1][1] / s; this.q(p0, p1, p2, p3, nx, ny, nz, L, r, g, b, uv); };
      E(P(0, 0, lo), P(0, 1, hi), P(1, 1, hi), P(1, 0, lo), -g * ax / l, 1 / l, -g * az / l);
      E(P(0, 1, yb), P(1, 1, yb), P(1, 1, hi), P(0, 1, hi), ax, 0, az);
      E(P(0, 0, yb), P(0, 1, yb), P(0, 1, hi), P(0, 0, lo), -ux, 0, -uz);
      E(P(1, 1, yb), P(1, 0, yb), P(1, 0, lo), P(1, 1, hi), ux, 0, uz);
    }
    draw() { if (!this.n) return; gl.bindVertexArray(this.vao); gl.bindBuffer(gl.ARRAY_BUFFER, this.vbo); gl.bufferSubData(gl.ARRAY_BUFFER, 0, this.f.subarray(0, this.n * 12)); gl.drawElements(gl.TRIANGLES, this.n / 4 * 6, gl.UNSIGNED_INT, 0); }
  }
  class SprBatch {
    constructor(cap) { this.cap = cap * 4; this.f = new Float32Array(this.cap * 9); this.n = 0; this.rx = 1; this.ry = 0; this.rz = 0; this.ux = 0; this.uy = 1; this.uz = 0; this.cx = 0; this.cy = 0; this.cz = 0; }
    init() {
      this.vao = gl.createVertexArray(); gl.bindVertexArray(this.vao); this.vbo = gl.createBuffer(); gl.bindBuffer(gl.ARRAY_BUFFER, this.vbo);
      gl.bufferData(gl.ARRAY_BUFFER, this.f.byteLength, gl.DYNAMIC_DRAW);
      gl.enableVertexAttribArray(0); gl.vertexAttribPointer(0, 3, gl.FLOAT, false, 36, 0); gl.enableVertexAttribArray(1); gl.vertexAttribPointer(1, 2, gl.FLOAT, false, 36, 12);
      gl.enableVertexAttribArray(2); gl.vertexAttribPointer(2, 4, gl.FLOAT, false, 36, 20); gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo); gl.bindVertexArray(null);
    }
    reset() { this.n = 0; }
    v(x, y, z, u, v, r, g, b, a) { const n = this.n; if (n >= this.cap) return; const f = this.f, o = n * 9; f[o] = x; f[o + 1] = y; f[o + 2] = z; f[o + 3] = u; f[o + 4] = v; f[o + 5] = r; f[o + 6] = g; f[o + 7] = b; f[o + 8] = a; this.n = n + 1; }
    uv(tile) { const u0 = (tile & 1) * 0.5 + 0.004, v0 = (tile >> 1) * 0.5 + 0.004; this._u0 = u0; this._v0 = v0; this._u1 = u0 + 0.492; this._v1 = v0 + 0.492; }
    // 面向相机的公告板
    spr(x, y, z, s, tile, r, g, b, a, add, rot) {
      if (this.n >= this.cap) return; this.uv(tile); let c = 1, sn = 0; if (rot) { c = Math.cos(rot); sn = Math.sin(rot); } const h = s / 2, al = add ? 0 : a, R = this;
      const ax = (R.rx * c + R.ux * sn) * h, ay = (R.ry * c + R.uy * sn) * h, az = (R.rz * c + R.uz * sn) * h, bx = (-R.rx * sn + R.ux * c) * h, by = (-R.ry * sn + R.uy * c) * h, bz = (-R.rz * sn + R.uz * c) * h;
      R.v(x - ax - bx, y - ay - by, z - az - bz, R._u0, R._v1, r * a, g * a, b * a, al); R.v(x + ax - bx, y + ay - by, z + az - bz, R._u1, R._v1, r * a, g * a, b * a, al);
      R.v(x + ax + bx, y + ay + by, z + az + bz, R._u1, R._v0, r * a, g * a, b * a, al); R.v(x - ax + bx, y - ay + by, z - az + bz, R._u0, R._v0, r * a, g * a, b * a, al);
    }
    // 两点间光束（曳光弹）
    beam(x0, y0, z0, x1, y1, z1, w, tile, r, g, b, a) {
      if (this.n >= this.cap) return; this.uv(tile); const dx = x1 - x0, dy = y1 - y0, dz = z1 - z0, cx = this.cx - (x0 + x1) / 2, cy = this.cy - (y0 + y1) / 2, cz = this.cz - (z0 + z1) / 2;
      let sx = dy * cz - dz * cy, sy = dz * cx - dx * cz, sz = dx * cy - dy * cx; const l = Math.hypot(sx, sy, sz) || 1; sx *= w / l; sy *= w / l; sz *= w / l;
      this.v(x0 - sx, y0 - sy, z0 - sz, this._u0, this._v1, r * a, g * a, b * a, 0); this.v(x0 + sx, y0 + sy, z0 + sz, this._u1, this._v1, r * a, g * a, b * a, 0);
      this.v(x1 + sx, y1 + sy, z1 + sz, this._u1, this._v0, r * a, g * a, b * a, 0); this.v(x1 - sx, y1 - sy, z1 - sz, this._u0, this._v0, r * a, g * a, b * a, 0);
    }
    // 水平贴地（脚下阴影）
    flat(x, y, z, s, tile, r, g, b, a) { if (this.n >= this.cap) return; this.uv(tile); const h = s / 2; this.v(x - h, y, z + h, this._u0, this._v1, r * a, g * a, b * a, a); this.v(x + h, y, z + h, this._u1, this._v1, r * a, g * a, b * a, a); this.v(x + h, y, z - h, this._u1, this._v0, r * a, g * a, b * a, a); this.v(x - h, y, z - h, this._u0, this._v0, r * a, g * a, b * a, a); }
    // 沿法线朝向的贴花（弹孔）
    decal(x, y, z, nx, ny, nz, s, tile, r, g, b, a) {
      if (this.n >= this.cap) return; this.uv(tile); let tx, ty = 0, tz; if (Math.abs(ny) > 0.9) { tx = 1; tz = 0; } else { tx = -nz; tz = nx; const l = Math.hypot(tx, tz); tx /= l; tz /= l; }
      const bx = ny * tz - nz * ty, by = nz * tx - nx * tz, bz = nx * ty - ny * tx, h = s / 2, px = x + nx * 0.012, py = y + ny * 0.012, pz = z + nz * 0.012;
      this.v(px - tx * h - bx * h, py - ty * h - by * h, pz - tz * h - bz * h, this._u0, this._v1, r * a, g * a, b * a, a); this.v(px + tx * h - bx * h, py + ty * h - by * h, pz + tz * h - bz * h, this._u1, this._v1, r * a, g * a, b * a, a);
      this.v(px + tx * h + bx * h, py + ty * h + by * h, pz + tz * h + bz * h, this._u1, this._v0, r * a, g * a, b * a, a); this.v(px - tx * h + bx * h, py - ty * h + by * h, pz - tz * h + bz * h, this._u0, this._v0, r * a, g * a, b * a, a);
    }
    draw() { if (!this.n) return; gl.bindVertexArray(this.vao); gl.bindBuffer(gl.ARRAY_BUFFER, this.vbo); gl.bufferSubData(gl.ARRAY_BUFFER, 0, this.f.subarray(0, this.n * 9)); gl.drawElements(gl.TRIANGLES, this.n / 4 * 6, gl.UNSIGNED_INT, 0); }
  }

  // ---------- 粒子 ----------
  const fx = G.fx = {
    p: [],
    add(x, y, z, vx, vy, vz, life, s0, s1, r, g, b, a, add, tile, grav, drag) { if (this.p.length > 1800) return; this.p.push({ x, y, z, vx, vy, vz, life, max: life, s0, s1, r, g, b, a, add, tile, grav, drag, rot: Math.random() * 6.28 }); },
    update(dt) {
      for (let i = this.p.length - 1; i >= 0; i--) {
        const p = this.p[i]; p.life -= dt; if (p.life <= 0) { this.p[i] = this.p[this.p.length - 1]; this.p.pop(); continue; }
        p.vy -= p.grav * dt; const k = Math.max(0, 1 - p.drag * dt); p.vx *= k; p.vy *= k; p.vz *= k; p.x += p.vx * dt; p.y += p.vy * dt; p.z += p.vz * dt;
      }
    },
    draw(SB) { for (const p of this.p) { const t = 1 - p.life / p.max, s = p.s0 + (p.s1 - p.s0) * t, al = p.a * (t < 0.1 ? t * 10 : 1) * (t > 0.55 ? (1 - t) / 0.45 : 1); SB.spr(p.x, p.y, p.z, s, p.tile, p.r, p.g, p.b, al, p.add, p.rot); } },
    impact(x, y, z, nx, ny, nz, mat) {
      const c = mat === 1 ? [.5, .38, .25] : mat === 2 ? [.55, .55, .55] : [.74, .67, .54];
      for (let i = 0; i < 3; i++) this.add(x + nx * .03, y + ny * .03, z + nz * .03, nx * 1.2 + (Math.random() - .5) * 1.4, ny * 1.2 + Math.random() * .8, nz * 1.2 + (Math.random() - .5) * 1.4, .35 + Math.random() * .3, .06, .42, c[0], c[1], c[2], .55, 0, 0, 1.5, 2);
      if (mat === 2) for (let i = 0; i < 4; i++) this.add(x, y, z, nx * 3 + (Math.random() - .5) * 6, ny * 3 + Math.random() * 3, nz * 3 + (Math.random() - .5) * 6, .12 + Math.random() * .2, .05, .02, 1, .8, .4, 1, 1, 1, 9, 1);
      for (let i = 0; i < 2; i++) this.add(x, y, z, nx * 2 + (Math.random() - .5) * 3, ny * 2 + Math.random() * 2, nz * 2 + (Math.random() - .5) * 3, .4, .025, .02, c[0] * .6, c[1] * .6, c[2] * .6, .9, 0, 0, 9, .5);
    },
    blood(x, y, z, dx, dz) { for (let i = 0; i < 5; i++) this.add(x, y, z, dx * 1.5 + (Math.random() - .5) * 2.4, Math.random() * 1.6, dz * 1.5 + (Math.random() - .5) * 2.4, .3 + Math.random() * .25, .05, .24, .42, .02, .02, .85, 0, 0, 7, 1); },
    explosion(x, y, z, s) {
      this.add(x, y, z, 0, 0, 0, .12, 7 * s, 10 * s, 1, .9, .6, 1, 1, 1, 0, 0);
      for (let i = 0; i < 10; i++) this.add(x, y, z, (Math.random() - .5) * 7 * s, Math.random() * 5 * s, (Math.random() - .5) * 7 * s, .3 + Math.random() * .35, 1 * s, 3 * s, 1, .55, .15, .9, 1, 0, 0, 2);
      for (let i = 0; i < 12; i++) this.add(x, y, z, (Math.random() - .5) * 5 * s, Math.random() * 4 * s, (Math.random() - .5) * 5 * s, 1.4 + Math.random() * 1.6, 1.4 * s, 4.5 * s, .2, .2, .2, .6, 0, 0, -.6, 1.2);
      for (let i = 0; i < 16; i++) this.add(x, y, z, (Math.random() - .5) * 16, Math.random() * 10, (Math.random() - .5) * 16, .5 + Math.random() * .6, .08, .03, 1, .75, .35, 1, 1, 1, 12, .5);
    }
  };

  // ---------- 初始化 / 帧 ----------
  G.init = function (cv) {
    canvas = cv; gl = cv.getContext('webgl2', { antialias: true, alpha: false, powerPreference: 'high-performance' }); if (!gl) return false;
    progLit = mkProg(LIT_V, LIT_F); progSpr = mkProg(SPR_V, SPR_F); progSky = mkProg(SKY_V, SKY_F); progDepth = mkProg(DEPTH_V, DEPTH_F);
    U.lit = uni(progLit, ['uVP', 'uSVP', 'uCam', 'uSun', 'uSunC', 'uSky', 'uGnd', 'uFog', 'uFogD', 'uAmb', 'uLight', 'uTex', 'uSh']);
    U.spr = uni(progSpr, ['uVP', 'uTex']); U.sky = uni(progSky, ['uR', 'uU', 'uF', 'uSun', 'uZen', 'uHor', 'uFog', 'uSunC', 'uTan', 'uTime', 'uCloud']); U.dep = uni(progDepth, ['uVP']);
    const cap = 60000; ibo = gl.createBuffer(); gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, ibo);
    const idx = new Uint32Array(cap * 6); for (let i = 0; i < cap; i++) { const o = i * 6, v = i * 4; idx[o] = v; idx[o + 1] = v + 1; idx[o + 2] = v + 2; idx[o + 3] = v; idx[o + 4] = v + 2; idx[o + 5] = v + 3; } gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, idx, gl.STATIC_DRAW);
    G.staticB = new Batch(40000); G.dynB = new Batch(9000); G.vmB = new Batch(700); G.sprB = new SprBatch(4500); G.vmSprB = new SprBatch(100);
    G.staticB.init(); G.dynB.init(); G.vmB.init(); G.sprB.init(); G.vmSprB.init();
    mkTexArray(); mkAtlas(); mkShadow();
    G.env = { sun: [.5, .75, .45], sunC: [1, 1, .9], sky: [.5, .5, .55], gnd: [.35, .3, .25], amb: 1, fog: [.8, .75, .65], fogD: .003, zen: [.25, .45, .8], hor: [.8, .85, .9], cloud: .8 };
    G.light = [0, 0, 0, 0];
    return true;
  };
  G.resize = function (scale) { const d = Math.min(window.devicePixelRatio || 1, 2) * scale; canvas.width = Math.floor(innerWidth * d); canvas.height = Math.floor(innerHeight * d); };
  G.setEnv = e => { G.env = e; };
  G.uploadStatic = function () { const b = G.staticB; gl.bindBuffer(gl.ARRAY_BUFFER, b.vbo); gl.bufferData(gl.ARRAY_BUFFER, b.f.subarray(0, b.n * 12), gl.STATIC_DRAW); };
  G.bakeShadow = function (b) {
    const e = G.env, s = e.sun, l = Math.hypot(s[0], s[1], s[2]), zx = s[0] / l, zy = s[1] / l, zz = s[2] / l;
    let xx = zz, xz = -zx; const l2 = Math.hypot(xx, xz); xx /= l2; xz /= l2; const yx = zy * xz - zz * 0, yy = zz * xx - zx * xz, yz = zx * 0 - zy * xx;
    const cx = (b.x0 + b.x1) / 2, cy = (b.y0 + b.y1) / 2, cz = (b.z0 + b.z1) / 2, ex = cx + zx * 200, ey = cy + zy * 200, ez = cz + zz * 200;
    const L = m4.create(); L[0] = xx; L[1] = yx; L[2] = zx; L[4] = 0; L[5] = yy; L[6] = zy; L[8] = xz; L[9] = yz; L[10] = zz;
    L[12] = -(xx * ex + 0 * ey + xz * ez); L[13] = -(yx * ex + yy * ey + yz * ez); L[14] = -(zx * ex + zy * ey + zz * ez); L[15] = 1;
    let mnx = 1e9, mny = 1e9, mnz = 1e9, mxx = -1e9, mxy = -1e9, mxz = -1e9;
    for (let i = 0; i < 8; i++) {
      const px = i & 1 ? b.x1 : b.x0, py = i & 2 ? b.y1 : b.y0, pz = i & 4 ? b.z1 : b.z0;
      const X = L[0] * px + L[4] * py + L[8] * pz + L[12], Y = L[1] * px + L[5] * py + L[9] * pz + L[13], Z = L[2] * px + L[6] * py + L[10] * pz + L[14];
      mnx = Math.min(mnx, X); mxx = Math.max(mxx, X); mny = Math.min(mny, Y); mxy = Math.max(mxy, Y); mnz = Math.min(mnz, Z); mxz = Math.max(mxz, Z);
    }
    const O = m4.create(); m4.ortho(O, mnx - 2, mxx + 2, mny - 2, mxy + 2, -(mxz + 5), -(mnz - 5)); m4.mul(SVP, O, L);
    gl.bindFramebuffer(gl.FRAMEBUFFER, shFbo); gl.viewport(0, 0, shSize, shSize); gl.clear(gl.DEPTH_BUFFER_BIT);
    gl.enable(gl.DEPTH_TEST); gl.depthFunc(gl.LESS); gl.depthMask(true); gl.enable(gl.CULL_FACE); gl.cullFace(gl.FRONT); gl.disable(gl.BLEND);
    gl.useProgram(progDepth); gl.uniformMatrix4fv(U.dep.uVP, false, SVP); G.staticB.draw();
    gl.cullFace(gl.BACK); gl.bindFramebuffer(gl.FRAMEBUFFER, null);
  };
  G.project = function (x, y, z, out) { const m = VP, w = m[3] * x + m[7] * y + m[11] * z + m[15]; if (w < 0.05) return false; out[0] = (m[0] * x + m[4] * y + m[8] * z + m[12]) / w * 0.5 + 0.5; out[1] = 1 - ((m[1] * x + m[5] * y + m[9] * z + m[13]) / w * 0.5 + 0.5); return true; };
  G.begin = function (cam) {
    const w = canvas.width, h = canvas.height; m4.view(V, cam.x, cam.y, cam.z, cam.yaw, cam.pitch); m4.persp(P, cam.fov, w / h, 0.06, 500); m4.mul(VP, P, V);
    G.dynB.reset(); G.sprB.reset(); G.vmB.reset(); G.vmSprB.reset();
    const cy = Math.cos(cam.yaw), sy = Math.sin(cam.yaw), cp = Math.cos(cam.pitch), sp = Math.sin(cam.pitch), SB = G.sprB, VB = G.vmSprB;
    SB.rx = VB.rx = cy; SB.ry = VB.ry = 0; SB.rz = VB.rz = -sy; SB.ux = VB.ux = sy * sp; SB.uy = VB.uy = cp; SB.uz = VB.uz = cy * sp; SB.cx = VB.cx = cam.x; SB.cy = VB.cy = cam.y; SB.cz = VB.cz = cam.z;
    G.camW = m4.camWorld(G.camW || m4.create(), cam.x, cam.y, cam.z, cam.yaw, cam.pitch);
  };
  function setLit(uVP, cam) {
    const e = G.env, L = G.light; gl.useProgram(progLit);
    gl.uniformMatrix4fv(U.lit.uVP, false, uVP); gl.uniformMatrix4fv(U.lit.uSVP, false, SVP);
    gl.uniform3f(U.lit.uCam, cam.x, cam.y, cam.z); gl.uniform3fv(U.lit.uSun, e.sun); gl.uniform3fv(U.lit.uSunC, e.sunC); gl.uniform3fv(U.lit.uSky, e.sky); gl.uniform3fv(U.lit.uGnd, e.gnd);
    gl.uniform3fv(U.lit.uFog, e.fog); gl.uniform1f(U.lit.uFogD, e.fogD); gl.uniform1f(U.lit.uAmb, e.amb); gl.uniform4fv(U.lit.uLight, L);
    gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D_ARRAY, texArr); gl.uniform1i(U.lit.uTex, 0);
    gl.activeTexture(gl.TEXTURE1); gl.bindTexture(gl.TEXTURE_2D, shTex); gl.uniform1i(U.lit.uSh, 1);
  }
  G.end = function (cam) {
    const w = canvas.width, h = canvas.height, e = G.env; gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.viewport(0, 0, w, h);
    gl.clearColor(e.fog[0], e.fog[1], e.fog[2], 1); gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
    gl.enable(gl.DEPTH_TEST); gl.depthFunc(gl.LESS); gl.depthMask(true); gl.enable(gl.CULL_FACE); gl.cullFace(gl.BACK); gl.disable(gl.BLEND);
    setLit(VP, cam); G.staticB.draw(); G.dynB.draw();
    gl.depthFunc(gl.LEQUAL); gl.depthMask(false); gl.useProgram(progSky);
    const cy = Math.cos(cam.yaw), sy = Math.sin(cam.yaw), cp = Math.cos(cam.pitch), sp = Math.sin(cam.pitch), t = Math.tan(cam.fov / 2);
    gl.uniform3f(U.sky.uR, cy, 0, -sy); gl.uniform3f(U.sky.uU, sy * sp, cp, cy * sp); gl.uniform3f(U.sky.uF, -sy * cp, sp, -cy * cp);
    gl.uniform3fv(U.sky.uSun, e.sun); gl.uniform3fv(U.sky.uZen, e.zen); gl.uniform3fv(U.sky.uHor, e.hor); gl.uniform3fv(U.sky.uFog, e.fog); gl.uniform3fv(U.sky.uSunC, e.sunC);
    gl.uniform2f(U.sky.uTan, t * w / h, t); gl.uniform1f(U.sky.uTime, performance.now() / 1000); gl.uniform1f(U.sky.uCloud, e.cloud);
    gl.bindVertexArray(null); gl.drawArrays(gl.TRIANGLES, 0, 3);
    gl.enable(gl.BLEND); gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA); gl.disable(gl.CULL_FACE);
    gl.useProgram(progSpr); gl.uniformMatrix4fv(U.spr.uVP, false, VP); gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, sprTex); gl.uniform1i(U.spr.uTex, 0);
    G.sprB.draw();
    if (G.vmB.n) {
      gl.clear(gl.DEPTH_BUFFER_BIT); gl.depthMask(true); gl.disable(gl.BLEND); gl.enable(gl.CULL_FACE);
      m4.persp(P, cam.vmFov || 1.05, w / h, 0.01, 20); m4.mul(VP, P, V); setLit(VP, cam); G.vmB.draw();
      gl.enable(gl.BLEND); gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA); gl.disable(gl.CULL_FACE); gl.depthMask(false);
      gl.useProgram(progSpr); gl.uniformMatrix4fv(U.spr.uVP, false, VP); G.vmSprB.draw();
    }
    gl.depthMask(true); gl.disable(gl.BLEND);
  };
})();
```

## `js/world.js`

```js
(function () {
  'use strict';
  const CS = window.CS, M = CS.M;
  // 斜面在 (x,z) 处的高度
  function rh(b, x, z) {
    let t = b.r === 1 ? (x - b.x0) / (b.x1 - b.x0) : b.r === 2 ? (b.x1 - x) / (b.x1 - b.x0) : b.r === 3 ? (z - b.z0) / (b.z1 - b.z0) : (b.z1 - z) / (b.z1 - b.z0);
    t = t < 0 ? 0 : t > 1 ? 1 : t; return b.lo + (b.hi - b.lo) * t;
  }

  class World {
    constructor() { this.b = []; this.cs = 4; this.sn = 0; }
    // r: 0 盒体；1 x+ 升；2 x- 升；3 z+ 升；4 z- 升。m: 0 石/混凝土 1 木 2 金属
    add(x0, y0, z0, x1, y1, z1, r, lo, hi, m) { const i = this.b.length; this.b.push({ x0, y0, z0, x1, y1, z1, r: r || 0, lo: lo || 0, hi: hi || 0, s: 0, m: m || 0 }); return i; }
    finalize(x0, z0, x1, z1) {
      const cs = this.cs; this.gx0 = x0; this.gz0 = z0; this.nx = Math.ceil((x1 - x0) / cs); this.nz = Math.ceil((z1 - z0) / cs); this.cells = new Array(this.nx * this.nz);
      this.b.forEach((b, i) => {
        const cx0 = Math.max(0, Math.floor((b.x0 - x0) / cs)), cx1 = Math.min(this.nx - 1, Math.floor((b.x1 - x0 - 1e-6) / cs)), cz0 = Math.max(0, Math.floor((b.z0 - z0) / cs)), cz1 = Math.min(this.nz - 1, Math.floor((b.z1 - z0 - 1e-6) / cs));
        for (let cz = cz0; cz <= cz1; cz++) for (let cx = cx0; cx <= cx1; cx++) (this.cells[cz * this.nx + cx] || (this.cells[cz * this.nx + cx] = [])).push(i);
      });
    }
    // 射线检测（DDA 网格遍历），返回命中距离或 -1
    ray(ox, oy, oz, dx, dy, dz, maxT, hit) {
      const cs = this.cs, nx = this.nx, nz = this.nz, B = this.b, C = this.cells, stamp = ++this.sn;
      let cx = Math.floor((ox - this.gx0) / cs), cz = Math.floor((oz - this.gz0) / cs); if (cx < 0 || cz < 0 || cx >= nx || cz >= nz) return -1;
      const sx = dx > 0 ? 1 : -1, sz = dz > 0 ? 1 : -1, adx = Math.abs(dx), adz = Math.abs(dz);
      const tdx = adx > 1e-9 ? cs / adx : Infinity, tdz = adz > 1e-9 ? cs / adz : Infinity;
      let tmx = adx > 1e-9 ? (dx > 0 ? (cx + 1) * cs + this.gx0 - ox : ox - (cx * cs + this.gx0)) / adx : Infinity;
      let tmz = adz > 1e-9 ? (dz > 0 ? (cz + 1) * cs + this.gz0 - oz : oz - (cz * cs + this.gz0)) / adz : Infinity;
      let best = maxT, bi = -1, bax = -1, bsg = 0, t1b = 0;
      for (; ;) {
        const list = C[cz * nx + cx];
        if (list) for (let k = 0; k < list.length; k++) {
          const i = list[k], b = B[i]; if (b.s === stamp) continue; b.s = stamp;
          let t0 = 0, t1 = Infinity, ax = -1, sg = 0;
          if (adx > 1e-9) { const inv = 1 / dx; let a = (b.x0 - ox) * inv, c = (b.x1 - ox) * inv, s = -1; if (a > c) { const q = a; a = c; c = q; s = 1; } if (a > t0) { t0 = a; ax = 0; sg = s; } if (c < t1) t1 = c; if (t0 > t1) continue; } else if (ox < b.x0 || ox > b.x1) continue;
          if (Math.abs(dy) > 1e-9) { const inv = 1 / dy; let a = (b.y0 - oy) * inv, c = (b.y1 - oy) * inv, s = -1; if (a > c) { const q = a; a = c; c = q; s = 1; } if (a > t0) { t0 = a; ax = 1; sg = s; } if (c < t1) t1 = c; if (t0 > t1) continue; } else if (oy < b.y0 || oy > b.y1) continue;
          if (adz > 1e-9) { const inv = 1 / dz; let a = (b.z0 - oz) * inv, c = (b.z1 - oz) * inv, s = -1; if (a > c) { const q = a; a = c; c = q; s = 1; } if (a > t0) { t0 = a; ax = 2; sg = s; } if (c < t1) t1 = c; if (t0 > t1) continue; } else if (oz < b.z0 || oz > b.z1) continue;
          if (b.r) {
            const px = b.r === 1 ? 1 : b.r === 2 ? -1 : 0, pz = b.r === 3 ? 1 : b.r === 4 ? -1 : 0, g = (b.hi - b.lo) / (b.r <= 2 ? b.x1 - b.x0 : b.z1 - b.z0);
            const ex = b.r === 1 ? b.x0 : b.r === 2 ? b.x1 : 0, ez = b.r === 3 ? b.z0 : b.r === 4 ? b.z1 : 0;
            const c0 = oy - b.lo - g * ((ox - ex) * px + (oz - ez) * pz), dc = dy - g * (dx * px + dz * pz);
            if (Math.abs(dc) < 1e-9) { if (c0 > 0) continue; }
            else { const tc = -c0 / dc; if (dc > 0) { if (tc < t1) t1 = tc; } else if (tc > t0) { t0 = tc; ax = 4; } if (t0 > t1) continue; }
          }
          if (t0 < best) { best = t0; bi = i; bax = ax; bsg = sg; t1b = t1; }
        }
        const te = tmx < tmz ? tmx : tmz; if (best <= te || te > maxT) break;
        if (tmx < tmz) { cx += sx; tmx += tdx; } else { cz += sz; tmz += tdz; }
        if (cx < 0 || cz < 0 || cx >= nx || cz >= nz) break;
      }
      if (bi < 0) return -1;
      if (hit) {
        hit.b = bi; hit.t1 = t1b;
        if (bax === 4) { const b = B[bi], px = b.r === 1 ? 1 : b.r === 2 ? -1 : 0, pz = b.r === 3 ? 1 : b.r === 4 ? -1 : 0, g = (b.hi - b.lo) / (b.r <= 2 ? b.x1 - b.x0 : b.z1 - b.z0), l = Math.hypot(g, 1); hit.nx = -g * px / l; hit.ny = 1 / l; hit.nz = -g * pz / l; }
        else { hit.nx = bax === 0 ? bsg : 0; hit.ny = bax === 1 ? bsg : 0; hit.nz = bax === 2 ? bsg : 0; }
      }
      return best;
    }
    // AABB 是否与实体相交（斜面按其表面高度判定）
    blocked(x0, y0, z0, x1, y1, z1) {
      const cs = this.cs, nx = this.nx, cx0 = Math.max(0, Math.floor((x0 - this.gx0) / cs)), cx1 = Math.min(nx - 1, Math.floor((x1 - this.gx0) / cs)), cz0 = Math.max(0, Math.floor((z0 - this.gz0) / cs)), cz1 = Math.min(this.nz - 1, Math.floor((z1 - this.gz0) / cs));
      const stamp = ++this.sn, B = this.b, mx = (x0 + x1) / 2, mz = (z0 + z1) / 2;
      for (let cz = cz0; cz <= cz1; cz++) for (let cx = cx0; cx <= cx1; cx++) {
        const list = this.cells[cz * nx + cx]; if (!list) continue;
        for (let k = 0; k < list.length; k++) {
          const b = B[list[k]]; if (b.s === stamp) continue; b.s = stamp;
          if (b.x1 <= x0 || b.x0 >= x1 || b.z1 <= z0 || b.z0 >= z1 || b.y1 <= y0 || b.y0 >= y1) continue;
          if (b.r && rh(b, M.clamp(mx, b.x0, b.x1), M.clamp(mz, b.z0, b.z1)) <= y0) continue;
          return true;
        }
      }
      return false;
    }
    // 脚下不高于 yRef 的最高可站立面
    ground(x, z, r, yRef) {
      const cs = this.cs, nx = this.nx, cx0 = Math.max(0, Math.floor((x - r - this.gx0) / cs)), cx1 = Math.min(nx - 1, Math.floor((x + r - this.gx0) / cs)), cz0 = Math.max(0, Math.floor((z - r - this.gz0) / cs)), cz1 = Math.min(this.nz - 1, Math.floor((z + r - this.gz0) / cs));
      const stamp = ++this.sn, B = this.b; let best = -1e9;
      for (let cz = cz0; cz <= cz1; cz++) for (let cx = cx0; cx <= cx1; cx++) {
        const list = this.cells[cz * nx + cx]; if (!list) continue;
        for (let k = 0; k < list.length; k++) {
          const b = B[list[k]]; if (b.s === stamp) continue; b.s = stamp;
          if (b.x1 <= x - r || b.x0 >= x + r || b.z1 <= z - r || b.z0 >= z + r) continue;
          const h = b.r ? rh(b, M.clamp(x, b.x0, b.x1), M.clamp(z, b.z0, b.z1)) : b.y1; if (h <= yRef && h > best) best = h;
        }
      }
      return best;
    }
  }

  function tryAxis(w, a, ax, d, R, H, STEP) {
    if (d === 0) return;
    if (ax === 0) a.x += d; else a.z += d;
    if (!w.blocked(a.x - R, a.y + STEP, a.z - R, a.x + R, a.y + H, a.z + R)) return;
    const y0 = a.y; a.y += STEP;
    if (!w.blocked(a.x - R, a.y + 0.02, a.z - R, a.x + R, a.y + H, a.z + R)) { const g = w.ground(a.x, a.z, R, a.y + 0.01); if (g >= y0 - 0.01 && g <= a.y + 0.01) { a.y = g; return; } }
    a.y = y0; if (ax === 0) { a.x -= d; a.vx = 0; } else { a.z -= d; a.vz = 0; }
  }
  // Source 风格角色移动：摩擦 / 加速 / 台阶 / 斜面贴合 / 跳跃
  function moveActor(w, a, dt) {
    const R = 0.32, H = a.crouch ? 1.37 : 1.83, STEP = 0.5, wx = a.wx, wz = a.wz, ms = a.maxSpeed;
    if (a.onGround) {
      const sp = Math.hypot(a.vx, a.vz);
      if (sp > 0.001) { const ctl = sp < 2.03 ? 2.03 : sp, drop = ctl * 5.2 * dt, ns = sp - drop > 0 ? sp - drop : 0; a.vx *= ns / sp; a.vz *= ns / sp; }
      const add = ms - (a.vx * wx + a.vz * wz);
      if (add > 0) { const acc = Math.min(5.5 * dt * ms, add); a.vx += acc * wx; a.vz += acc * wz; }
      if (a.jump) { a.vy = 7.67; a.onGround = false; a.landed = 2; }
    } else {
      const ws = Math.min(ms, 0.76), add = ws - (a.vx * wx + a.vz * wz);
      if (add > 0) { const acc = Math.min(12 * dt * ms, add); a.vx += acc * wx; a.vz += acc * wz; }
    }
    const was = a.onGround;
    tryAxis(w, a, 0, a.vx * dt, R, H, STEP); tryAxis(w, a, 2, a.vz * dt, R, H, STEP);
    if (a.vy > 0) { a.y += a.vy * dt; if (w.blocked(a.x - R, a.y + 0.3, a.z - R, a.x + R, a.y + H, a.z + R)) { a.y -= a.vy * dt; a.vy = 0; } }
    else {
      a.vy -= 20.32 * dt; if (a.vy < -45) a.vy = -45; const ny = a.y + a.vy * dt, g = w.ground(a.x, a.z, R, Math.max(a.y, ny) + 0.3);
      if (ny <= g) { if (!was && a.vy < -5) a.landed = Math.min(1, -a.vy / 12); a.y = g; a.vy = 0; a.onGround = true; }
      else if (was && a.y - g < 0.5) { a.y = g; a.vy = 0; a.onGround = true; }
      else { a.y = ny; a.onGround = false; }
    }
  }

  // ---------- 导航网格（分层栅格 + A*） ----------
  class Nav {
    constructor(w, W, D, y0, y1, sx, sz) {
      const cs = this.cs = 0.5, nx = this.nx = Math.round(W / cs), nz = this.nz = Math.round(D / cs), N = nx * nz;
      this.c1 = new Int32Array(N).fill(-1); this.c2 = new Int32Array(N).fill(-1); const X = [], Y = [], Z = [];
      for (let iz = 0; iz < nz; iz++) for (let ix = 0; ix < nx; ix++) {
        const x = (ix + .5) * cs, z = (iz + .5) * cs, c = iz * nx + ix, list = w.cells[Math.floor(z / w.cs) * w.nx + Math.floor(x / w.cs)]; if (!list) continue;
        let h1 = 1e9, h2 = 1e9;
        for (let k = 0; k < list.length; k++) { const b = w.b[list[k]]; if (x < b.x0 || x > b.x1 || z < b.z0 || z > b.z1) continue; const h = b.r ? rh(b, x, z) : b.y1; if (h < y0 || h > y1) continue; if (h > h1) { h2 = h1; h1 = h; } else if (h < h1 - 0.01 && h > h2) h2 = h; }
        if (h1 < 1e8) { const i = this.put(w, x, z, h1, X, Y, Z); if (i >= 0) this.c1[c] = i; }
        if (h2 < 1e8) { const i = this.put(w, x, z, h2, X, Y, Z); if (i >= 0) this.c2[c] = i; }
      }
      const n = this.n = X.length; this.X = new Float32Array(X); this.Y = new Float32Array(Y); this.Z = new Float32Array(Z);
      const adj = this.adj = new Int32Array(n * 8).fill(-1), cost = this.cost = new Float32Array(n * 8);
      const DX = [1, -1, 0, 0, 1, 1, -1, -1], DZ = [0, 0, 1, -1, 1, -1, 1, -1];
      const get = (c, h, drop) => {
        for (let k = 0; k < 2; k++) { const i = k ? this.c2[c] : this.c1[c]; if (i < 0) continue; const d = this.Y[i] - h; if (Math.abs(d) <= 0.55) return i; if (drop && d < -0.55 && d > -3.2) return i; }
        return -1;
      };
      for (let i = 0; i < n; i++) {
        const cx = Math.floor(this.X[i] / cs), cz = Math.floor(this.Z[i] / cs), h = this.Y[i];
        for (let k = 0; k < 8; k++) {
          const x = cx + DX[k], z = cz + DZ[k]; if (x < 0 || z < 0 || x >= nx || z >= nz) continue; const c = z * nx + x;
          let j = get(c, h, k < 4), ct = k < 4 ? 0.5 : 0.7071;
          if (j >= 0 && k >= 4 && (get(cz * nx + x, h, false) < 0 || get(z * nx + cx, h, false) < 0)) j = -1;
          if (j < 0 && k < 4) { // 跨越一格空隙的跳落（例如 A 小道跳 A 大）
            const x2 = x + DX[k], z2 = z + DZ[k]; if (x2 < 0 || z2 < 0 || x2 >= nx || z2 >= nz) continue;
            if (this.c1[c] >= 0 || this.c2[c] >= 0) continue;
            const ax = (cx + .5) * cs, az = (cz + .5) * cs, bx = (x2 + .5) * cs, bz = (z2 + .5) * cs;
            if (w.blocked(Math.min(ax, bx) - .2, h + .3, Math.min(az, bz) - .2, Math.max(ax, bx) + .2, h + 1.8, Math.max(az, bz) + .2)) continue;
            j = get(z2 * nx + x2, h, true); if (j >= 0) ct = 1.6;
          }
          if (j >= 0) { adj[i * 8 + k] = j; cost[i * 8 + k] = ct + (this.Y[j] < h - 0.55 ? 1 : 0); }
        }
      }
      // 可达性：从 T 出生点泛洪
      const ok = this.ok = new Uint8Array(n).fill(1), seed = this.near(sx, sz, 0); ok.fill(0);
      if (seed >= 0) { const q = [seed]; ok[seed] = 1; while (q.length) { const c = q.pop(); for (let k = 0; k < 8; k++) { const j = adj[c * 8 + k]; if (j >= 0 && !ok[j]) { ok[j] = 1; q.push(j); } } } }
      for (let i = 0; i < n; i++) if (!ok[i]) for (let k = 0; k < 8; k++) adj[i * 8 + k] = -1;
      this.g = new Float32Array(n); this.par = new Int32Array(n); this.st = new Uint32Array(n); this.cl = new Uint32Array(n); this.sn = 0; this.pen = new Float32Array(n); this.hq = new Int32Array(n * 8); this.hf = new Float32Array(n * 8);
    }
    put(w, x, z, h, X, Y, Z) { if (w.blocked(x - 0.3, h + 0.02, z - 0.3, x + 0.3, h + 1.8, z + 0.3)) return -1; if (w.ground(x, z, 0.1, h + 0.01) < h - 0.03) return -1; X.push(x); Y.push(h); Z.push(z); return X.length - 1; }
    near(x, z, h) {
      const cs = this.cs, ix = Math.floor(x / cs), iz = Math.floor(z / cs); let best = -1, bd = 1e9;
      for (let dz = -4; dz <= 4; dz++) for (let dx = -4; dx <= 4; dx++) {
        const cx = ix + dx, cz = iz + dz; if (cx < 0 || cz < 0 || cx >= this.nx || cz >= this.nz) continue; const c = cz * this.nx + cx;
        for (let k = 0; k < 2; k++) { const i = k ? this.c2[c] : this.c1[c]; if (i < 0 || !this.ok[i]) continue; const dy = this.Y[i] - h; if (Math.abs(dy) > 1.4) continue; const d = (this.X[i] - x) ** 2 + (this.Z[i] - z) ** 2 + dy * dy * 4; if (d < bd) { bd = d; best = i; } }
      }
      return best;
    }
    at(x, z, h) { const ix = Math.floor(x / this.cs), iz = Math.floor(z / this.cs); if (ix < 0 || iz < 0 || ix >= this.nx || iz >= this.nz) return -1; const c = iz * this.nx + ix; let i = this.c1[c]; if (i >= 0 && Math.abs(this.Y[i] - h) < 0.6) return i; i = this.c2[c]; if (i >= 0 && Math.abs(this.Y[i] - h) < 0.6) return i; return -1; }
    // 直线上是否全程可走（用于路径拉直）
    line(x0, z0, h0, x1, z1) { const d = Math.hypot(x1 - x0, z1 - z0), n = Math.ceil(d / 0.25); let h = h0; for (let i = 0; i <= n; i++) { const t = i / n, k = this.at(x0 + (x1 - x0) * t, z0 + (z1 - z0) * t, h); if (k < 0) return false; h = this.Y[k]; } return true; }
    path(sx, sy, sz, tx, ty, tz) {
      const s = this.near(sx, sz, sy), t = this.near(tx, tz, ty); if (s < 0 || t < 0) return null; if (s === t) return [t];
      const g = this.g, par = this.par, st = this.st, cl = this.cl, adj = this.adj, cost = this.cost, X = this.X, Z = this.Z, pen = this.pen, hq = this.hq, hf = this.hf, S = ++this.sn, tx0 = X[t], tz0 = Z[t];
      const H = i => { const dx = Math.abs(X[i] - tx0), dz = Math.abs(Z[i] - tz0); return dx + dz - 0.586 * Math.min(dx, dz); };
      let hn = 0;
      const push = (i, f) => { if (hn >= hq.length) return; let k = hn++; while (k > 0) { const p = (k - 1) >> 1; if (hf[p] <= f) break; hq[k] = hq[p]; hf[k] = hf[p]; k = p; } hq[k] = i; hf[k] = f; };
      const pop = () => { const top = hq[0]; hn--; if (hn > 0) { const i = hq[hn], f = hf[hn]; let k = 0; for (; ;) { let c = 2 * k + 1; if (c >= hn) break; if (c + 1 < hn && hf[c + 1] < hf[c]) c++; if (hf[c] >= f) break; hq[k] = hq[c]; hf[k] = hf[c]; k = c; } hq[k] = i; hf[k] = f; } return top; };
      g[s] = 0; par[s] = -1; st[s] = S; push(s, H(s)); let found = false, it = 0;
      while (hn > 0 && it++ < 80000) {
        const c = pop(); if (cl[c] === S) continue; cl[c] = S; if (c === t) { found = true; break; }
        for (let k = 0; k < 8; k++) { const j = adj[c * 8 + k]; if (j < 0 || cl[j] === S) continue; const ng = g[c] + cost[c * 8 + k] + pen[j]; if (st[j] !== S || ng < g[j]) { g[j] = ng; par[j] = c; st[j] = S; push(j, ng + H(j)); } }
      }
      if (!found) return null; const out = []; for (let c = t; c >= 0; c = par[c]) out.push(c); out.reverse(); return out;
    }
  }
  CS.World = World; CS.Nav = Nav; CS.moveActor = moveActor;
})();
```

## `js/maps.js`

```js
(function () {
  'use strict';
  const CS = window.CS, M = CS.M, GFX = CS.gfx;
  const B = CS.maps = { list: [], cache: {} };

  // 道具辅助：箱子 / 汽车 / 油桶
  const cr = (x, z, y, s, h, t) => [x - s / 2, y, z - s / 2, x + s / 2, y + (h || s), z + s / 2, t || 'crate', null, 1, 1];
  const car = (x0, z0, x1, z1, y, c) => [
    [x0, y + .3, z0, x1, y + .95, z1, 'metal', c, 0, 2], [x0 + .25, y + .95, z0 + .35, x1 - .25, y + 1.48, z1 - .35, 'white', [.07, .09, .12], 0, 2],
    [x0 - .04, y + .42, z0 + .3, x0 + .2, y + .98, z0 + .75, 'white', [.05, .05, .05], 0, 2], [x0 - .04, y + .42, z1 - .75, x0 + .2, y + .98, z1 - .3, 'white', [.05, .05, .05], 0, 2],
    [x1 - .2, y + .42, z0 + .3, x1 + .04, y + .98, z0 + .75, 'white', [.05, .05, .05], 0, 2], [x1 - .2, y + .42, z1 - .75, x1 + .04, y + .98, z1 - .3, 'white', [.05, .05, .05], 0, 2]];
  const barrel = (x, z, y, c) => [x, y, z, x + .65, y + .95, z + .65, 'metal', c || [.3, .36, .5], 0, 2];
  const cont = (x0, z0, x1, z1, y, c, h) => [x0, y, z0, x1, y + (h || 2.6), z1, 'corr', c, 0, 2];
  const BL = [.22, .38, .62], RD = [.62, .22, .18], GN = [.24, .5, .32], OR = [.78, .45, .16], WH = [.82, .82, .8], GY = [.45, .47, .5];

  // ====================== Dust2 测试地图 ======================
  const DUST = {
    id: 'dust2', name: 'Dust II 测试地图', desc: '经典沙漠城镇 · A大 / A小 / 中路 / B洞 的完整攻防结构', size: [100, 112], ymin: -1.2, ymax: 2.5,
    env: { sun: [.48, .74, .47], sunC: [1.15, 1.05, .88], sky: [.52, .54, .6], gnd: [.4, .34, .26], amb: 1, fog: [.82, .76, .64], fogD: .0032, zen: [.24, .47, .84], hor: [.8, .84, .88], cloud: .85 },
    areas: [
      { n: '匪家', x0: 36, z0: 96, x1: 58, z1: 106, y: 2, tex: 'sand', wall: 'sandwall' },
      { n: '匪家坡道', x0: 46, z0: 88, x1: 50, z1: 96, lo: 1.2, hi: 2, dir: 3, tex: 'cobble', wall: 'plaster' },
      { n: '中路顶', x0: 40, z0: 78, x1: 54, z1: 88, y: 1.2, tex: 'sand', wall: 'sandwall' },
      { n: '中路', x0: 42, z0: 40, x1: 52, z1: 78, lo: 0, hi: 1.2, dir: 3, tex: 'sand', wall: 'plaster' },
      { n: '中门', x0: 42, z0: 36, x1: 52, z1: 40, y: 0, tex: 'cobble', wall: 'plaster' },
      { n: '警中', x0: 40, z0: 26, x1: 54, z1: 36, lo: -0.6, hi: 0, dir: 3, tex: 'cobble', wall: 'plaster' },
      { n: '警家', x0: 36, z0: 8, x1: 56, z1: 26, y: -0.6, tex: 'cobble', wall: 'plaster' },
      { n: 'A小楼梯', x0: 52, z0: 42, x1: 58, z1: 48, lo: .05, hi: 1.8, dir: 1, tex: 'cobble', wall: 'sandwall' },
      { n: 'A小道', x0: 58, z0: 22, x1: 64, z1: 48, y: 1.8, t: 2.6, tex: 'cobble', wall: 'sandwall' },
      { n: 'A小桥', x0: 58, z0: 4, x1: 64, z1: 22, y: 1.8, t: .3, tex: 'cobble', wall: 'sandwall' },
      { n: 'A小口', x0: 64, z0: 4, x1: 66, z1: 12, y: 1.8, t: .3, tex: 'cobble', wall: 'sandwall' },
      { n: 'A平台下', x0: 56, z0: 14, x1: 64, z1: 22, y: -0.6, tex: 'cobble', wall: 'plaster' },
      { n: '警家斜坡', x0: 64, z0: 14, x1: 74, z1: 22, lo: -0.6, hi: 1.8, dir: 1, tex: 'cobble', wall: 'sandwall' },
      { n: 'A点警坡顶', x0: 74, z0: 14, x1: 78, z1: 22, y: 1.8, tex: 'cobble', wall: 'sandwall' },
      { n: 'A包点', x0: 66, z0: 2, x1: 92, z1: 22, y: 1.8, tex: 'sand', wall: 'sandwall' },
      { n: 'A平台', x0: 80, z0: 2, x1: 92, z1: 7, y: 2.5, t: .7, tex: 'cobble', wall: 'sandwall' },
      { n: 'A平台坡', x0: 80, z0: 7, x1: 84, z1: 10, lo: 1.8, hi: 2.5, dir: 4, tex: 'cobble', wall: 'sandwall' },
      { n: 'A斜坡', x0: 78, z0: 22, x1: 90, z1: 32, lo: 0, hi: 1.8, dir: 4, tex: 'sand', wall: 'sandwall' },
      { n: 'A大', x0: 78, z0: 32, x1: 90, z1: 42, y: 0, tex: 'sand', wall: 'sandwall' },
      { n: 'A大', x0: 74, z0: 42, x1: 90, z1: 56, y: 0, tex: 'sand', wall: 'sandwall' },
      { n: 'A大', x0: 74, z0: 56, x1: 82, z1: 62, y: 0, tex: 'sand', wall: 'sandwall' },
      { n: 'A坑坡', x0: 82, z0: 56, x1: 90, z1: 62, lo: -1.2, hi: 0, dir: 4, tex: 'sand', wall: 'sandwall' },
      { n: 'A坑', x0: 82, z0: 62, x1: 90, z1: 74, y: -1.2, tex: 'sand', wall: 'sandwall' },
      { n: '长门坡', x0: 74, z0: 62, x1: 82, z1: 66, lo: 0, hi: .4, dir: 3, tex: 'cobble', wall: 'plaster' },
      { n: '长门', x0: 74, z0: 66, x1: 82, z1: 74, y: .4, tex: 'cobble', wall: 'plaster', indoor: 1, wh: 4 },
      { n: '长门外', x0: 74, z0: 74, x1: 82, z1: 78, y: .6, tex: 'cobble', wall: 'plaster' },
      { n: 'A门外', x0: 66, z0: 78, x1: 88, z1: 92, y: .6, tex: 'sand', wall: 'sandwall' },
      { n: 'A门外西', x0: 58, z0: 78, x1: 66, z1: 86, y: .6, tex: 'sand', wall: 'sandwall' },
      { n: '匪家东坡', x0: 58, z0: 86, x1: 64, z1: 94, lo: .6, hi: 2, dir: 3, tex: 'sand', wall: 'sandwall' },
      { n: '匪家东', x0: 58, z0: 94, x1: 64, z1: 102, y: 2, tex: 'sand', wall: 'sandwall' },
      { n: '小道跳A大', x0: 64, z0: 32, x1: 78, z1: 42, y: 0, tex: 'sand', wall: 'sandwall' },
      { n: 'B洞外', x0: 18, z0: 72, x1: 40, z1: 86, y: 1.2, tex: 'sand', wall: 'sandwall' },
      { n: '匪家西坡', x0: 26, z0: 86, x1: 34, z1: 96, lo: 1.2, hi: 2, dir: 3, tex: 'sand', wall: 'sandwall' },
      { n: '匪家西', x0: 26, z0: 96, x1: 36, z1: 102, y: 2, tex: 'sand', wall: 'sandwall' },
      { n: 'B洞二层', x0: 22, z0: 58, x1: 36, z1: 72, y: 1.2, tex: 'tile', wall: 'rock', indoor: 1, wh: 4.6 },
      { n: 'B洞楼梯', x0: 26, z0: 52, x1: 34, z1: 58, lo: 0, hi: 1.2, dir: 3, tex: 'tile', wall: 'rock', indoor: 1, wh: 4.6 },
      { n: 'B洞一层', x0: 24, z0: 38, x1: 41, z1: 52, y: 0, tex: 'tile', wall: 'rock', indoor: 1, wh: 3.6 },
      { n: 'B洞中门', x0: 41, z0: 46, x1: 42, z1: 50, y: 0, tex: 'tile', wall: 'rock', indoor: 1, wh: 3.6 },
      { n: 'B洞窗', x0: 41, z0: 40, x1: 42, z1: 43, y: 1.1, t: 1.1, tex: 'tile', wall: 'rock', indoor: 1, wh: 3.6 },
      { n: 'B洞口', x0: 22, z0: 28, x1: 28, z1: 38, lo: 0, hi: .6, dir: 4, tex: 'tile', wall: 'rock', indoor: 1, wh: 3.8 },
      { n: 'B包点', x0: 4, z0: 2, x1: 28, z1: 28, y: .6, tex: 'sand', wall: 'sandwall' },
      { n: 'B平台', x0: 4, z0: 2, x1: 16, z1: 10, y: 1.8, t: 1.6, tex: 'cobble', wall: 'sandwall' },
      { n: 'B平台坡', x0: 16, z0: 2, x1: 22, z1: 8, lo: .6, hi: 1.8, dir: 2, tex: 'cobble', wall: 'sandwall' },
      { n: 'B门坡', x0: 28, z0: 8, x1: 36, z1: 20, lo: -0.6, hi: .6, dir: 2, tex: 'cobble', wall: 'plaster' }
    ],
    roofs: [[60, 30, 74, 44, 7.4], [54, 60, 62, 76, 6.6], [20, 40, 40, 56, 6.4], [82, 4, 96, 20, 7.6], [40, 52, 52, 72, 6], [28, 96, 40, 112, 7.2]],
    boxes: [
      [42, 0, 37.8, 45.9, 3.2, 38.1, 'door', [.9, .85, .75], 1, 1], [48.1, 0, 37.8, 52, 3.2, 38.1, 'door', [.9, .85, .75], 1, 1], [42, 3.2, 37.6, 52, 4.4, 38.4, 'plaster'],
      [74, .4, 69.8, 76.9, 3.4, 70.1, 'door', [.85, .7, .6], 1, 1], [79.1, .4, 69.8, 82, 3.4, 70.1, 'door', [.85, .7, .6], 1, 1], [74, 3.4, 69.6, 82, 4, 70.4, 'plaster'],
      [74, 4, 66, 82, 4.4, 74, 'plaster'], [82, .4, 66, 82.6, 4, 74, 'plaster'], [82, 0, 62, 82.4, 1, 66, 'sandwall'],
      [28, .6, 8, 29, 1.6, 12, 'sandwall'], [28, 3, 8, 29, 5, 12, 'sandwall'], [28, .6, 12, 29, 5, 14, 'sandwall'], [28, 3.2, 14, 29, 5, 16.5, 'sandwall'], [28, .6, 16.5, 29, 5, 20, 'sandwall'],
      [41, 2.7, 40, 42, 3.6, 43, 'rock'], [41, 2.8, 46, 42, 3.6, 50, 'rock'],
      [22, 4.6, 58, 36, 5, 72, 'rock'], [26, 4.6, 52, 34, 5, 58, 'rock'], [24, 3.6, 38, 41, 4, 52, 'rock'], [22, 3.8, 28, 28, 4.2, 38, 'rock'], [24, 3.6, 51.5, 36, 5, 52, 'rock'], [22, 3.6, 37.5, 28, 4.2, 38, 'rock'],
      [20, 4.2, 27.5, 30, 5, 28.5, 'sandwall'],
      [64, 1.8, 14, 64.4, 2.8, 22, 'sandwall'], [64, 1.8, 32, 64.4, 2.7, 35, 'sandwall'], [64, 1.8, 39, 64.4, 2.7, 42, 'sandwall'],
      [42, 0, 40.3, 43.6, 1, 43.2, 'crate', null, 1, 1],
      cr(78.5, 12, 1.8, 2, 1.1), cr(85, 10.5, 1.8, 2, 1.1), cr(87.5, 4, 2.5, 2, 1.2), cr(71, 18, 1.8, 2, 1.1), ...car(86, 15, 89, 19.5, 1.8, [.5, .55, .6]),
      cr(80.5, 35.5, 0, 2, 1.2), cr(88, 71, -1.2, 2, 1.1), cr(75.2, 44.8, 0, 1.5, 1), cr(85, 85, .6, 2, 1.2), cr(68, 89, .6, 2, 1), cr(67, 39, 0, 2, 1.1),
      cr(50.9, 80.4, 1.2, 1.8, 1.1), cr(53.2, 30.8, -0.4, 1.5, 1.1), [46, 2, 96, 50, 3.3, 96.5, 'sandwall'], cr(39, 11, -0.6, 2, 1.1), cr(53, 21, -0.6, 2, 1.1),
      cr(7.2, 5.2, 1.8, 2.4, 1.5), cr(10.7, 3.7, 1.8, 1.5, 1.1), cr(12.7, 16.7, .6, 2.5, 1.8), cr(17.5, 12.5, .6, 2, 1), ...car(19.5, 20, 23, 25, .6, [.55, .2, .18]), [26, .6, 24, 27.8, 2.4, 27.6, 'crate', null, 1, 1],
      [31, 0, 44, 32.2, 3.6, 45.2, 'rock'], cr(25.2, 39.7, 0, 1.5, 1.1), cr(23.7, 60.7, 1.2, 1.5, 1.1), cr(34.7, 68.7, 1.2, 1.5, 1.1),
      cr(39, 104, 2, 2, 1.1), cr(56, 105, 2, 2, 1.2), cr(21, 81, 1.2, 2, 1.1),
      barrel(75, 58.6, 0), barrel(75.8, 58.6, 0, [.5, .2, .15]), barrel(66.5, 79, .6), barrel(38, 97, 2)
    ],
    decor: [
      [89.92, 1.2, 25.5, 90, 2.6, 27.1, 'signA', null, 1], [84, 3.2, 2, 85.6, 4.8, 2.08, 'signA', null, 1], [23, 4.2, 27.42, 24.6, 5, 27.5, 'signB', null, 1], [27.92, 2.2, 17.2, 28, 3.8, 18.8, 'signB', null, 1],
      [67, 3, 78, 72, 3.1, 80.6, 'awning'], [40, 3.2, 80, 42.6, 3.3, 84, 'awning'], [17.9, 3.2, 76, 20.4, 3.3, 80, 'awning'],
      [36, 4.2, 97, 36.12, 4.35, 104, 'planks'], [58, 4.4, 95, 58.12, 4.55, 101, 'planks'], [52, 3.6, 60, 52.14, 3.75, 66, 'planks'], [42, 3.4, 50, 42.14, 3.55, 58, 'planks']
    ],
    glows: [[33, 3.1, 45, 1, .75, .4, 3.2], [29, 4.1, 65, 1, .75, .4, 3.6], [25, 3.3, 33, 1, .75, .4, 2.6], [78, 3.5, 70, 1, .8, .5, 2.6]],
    sites: { A: { x0: 66, z0: 2, x1: 92, z1: 22, y: 1.8 }, B: { x0: 4, z0: 2, x1: 28, z1: 28, y: .6 } },
    buy: [[34, 94, 60, 108], [34, 6, 58, 28]],
    tac: {
      spawnT: [[42, 100], [46, 102], [50, 100], [54, 102], [40, 104], [48, 104], [52, 97], [44, 98]], spawnCT: [[40, 14], [44, 18], [48, 12], [52, 16], [42, 22], [50, 22], [46, 9], [54, 10]],
      P: {
        tSpawn: [47, 101], ctSpawn: [46, 17], outLong: [78, 84], longDoors: [78, 72], longExit: [78, 64], longMid: [82, 49], rampBot: [84, 34], rampTop: [84, 24], aSite: [79, 15], aShortTop: [68, 8],
        topMid: [46, 82], mid: [47, 56], midDoorS: [47, 42], catStairs: [55, 45], catwalk: [61, 45], short: [61, 30], shortEntry: [65, 8],
        outTun: [30, 79], upTun: [29, 65], tunStairs: [30, 55], lowTun: [33, 45], tunExit: [25, 33], bSite: [17, 16],
        ctMid: [47, 31], underpass: [60, 18], ctRampTop: [76, 18], bDoorCor: [32, 15], bDoors: [27, 15]
      },
      T: {
        ALONG: { site: 'A', wps: ['outLong', 'longDoors', 'longExit', 'longMid', 'rampBot', 'rampTop', 'aSite'], util: [{ wp: 3, type: 'smoke', from: [82, 50], to: [82, 25] }, { wp: 3, type: 'flash', from: [81, 50], to: [82, 14] }] },
        ASHORT: { site: 'A', wps: ['topMid', 'mid', 'midDoorS', 'catStairs', 'catwalk', 'short', 'shortEntry', 'aShortTop', 'aSite'], util: [{ wp: 5, type: 'smoke', from: [63, 9