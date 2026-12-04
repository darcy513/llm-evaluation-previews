## 说明：关于「搜索并阅读」与还原度

需要先如实说明两点：

1. **我当前没有联网检索工具，也没有小说全文**，因此无法真正「搜索并阅读」。我按公开资料中对 Kim Stanley Robinson《Aurora》（2015，中译常作《极光》）的通行描述来建模：约 4 km 长、1 km 直径的旋转居住圆柱、24 个生态区、中央零重力脊柱、舰艏冰盾、尾部推进段。
2. **不能声称「百分百还原」**。小说没有给出工程图纸；外部航行灯、散热翼、喷口数量与外形、舱内植被和建筑的分布属于合理示意。模型里的「设定与还原说明」面板也标明了哪些是设定、哪些是艺术化处理。

如果你指的是另一部同名作品，请告诉我作者，我可以按文本调整。

---

## 可运行产物：`aurora.html`

把下面内容保存为 `aurora.html`（单文件，Three.js 从 CDN 加载，需要联网）。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
<title>极光号 AURORA · 世代飞船模型</title>
<style>
:root{--accent:#7fe3c0;--panel:rgba(8,14,22,.74);--line:rgba(127,227,192,.28)}
*{box-sizing:border-box}
html,body{margin:0;height:100%;overflow:hidden;background:#02040a;color:#d7e6f2;
  font:13px/1.5 "Segoe UI","PingFang SC","Microsoft YaHei",system-ui,sans-serif;
  -webkit-user-select:none;user-select:none}
#c{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none}
.panel{position:fixed;background:var(--panel);border:1px solid var(--line);border-radius:10px;
  backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);padding:12px 14px;z-index:5}
#title{left:16px;top:14px;width:300px}
#title h1{margin:0;font-size:18px;letter-spacing:.1em;color:#fff}
#title .sub{color:var(--accent);font-size:12px}
#status{margin-top:6px;color:#9fb4c6;font-size:12px;min-height:18px}
#panel{left:16px;top:118px;width:300px;max-height:calc(100vh - 180px);overflow:auto}
#info{right:16px;top:14px;width:320px;max-height:calc(100vh - 120px);overflow:auto;font-size:12px;color:#c4d5e3}
#info p{margin:6px 0}
#hint{left:50%;bottom:14px;transform:translateX(-50%);padding:8px 14px;font-size:12px;color:#b9cbd9;
  max-width:calc(100vw - 32px);text-align:center}
.sec{margin-bottom:10px}
.sec:last-child{margin-bottom:0}
.h{color:var(--accent);font-size:12px;letter-spacing:.08em;margin-bottom:5px;display:flex;
  justify-content:space-between;align-items:center}
.row{display:flex;gap:6px;margin-top:5px;flex-wrap:wrap;align-items:center}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:5px}
button{background:rgba(127,227,192,.08);color:#d7e6f2;border:1px solid var(--line);border-radius:6px;
  padding:5px 6px;font:inherit;font-size:12px;cursor:pointer;flex:1;white-space:nowrap}
button:hover{background:rgba(127,227,192,.2)}
button.on{background:rgba(127,227,192,.32);color:#fff;border-color:var(--accent)}
#biomes button{font-size:11px;padding:4px 2px}
#labels{position:fixed;inset:0;pointer-events:none;z-index:3}
.hs{position:absolute;left:0;top:0;pointer-events:auto;cursor:pointer;padding:2px 8px;
  border:1px solid var(--line);border-radius:12px;background:rgba(6,12,20,.7);color:#dff6ee;
  font-size:12px;white-space:nowrap}
.hs:hover{background:rgba(127,227,192,.3)}
#loading{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:#02040a;
  color:var(--accent);font-size:16px;letter-spacing:.2em;z-index:20}
#touch{display:none;position:fixed;right:16px;bottom:64px;z-index:6;text-align:center}
#touch .mid{display:flex;gap:6px;margin-top:6px;justify-content:center}
#touch button{width:52px;height:44px;flex:none;font-size:15px;background:rgba(8,14,22,.8)}
#mini{width:100%;height:auto;display:block;border:1px solid var(--line);border-radius:4px}
.miniLab{display:flex;justify-content:space-between;color:#8ea3b5;font-size:11px}
input[type=range]{accent-color:#7fe3c0}
@media (pointer:coarse){body.interior #touch{display:block}}
@media (max-width:900px){#info{display:none}}
#info.force{display:block!important}
</style>
<script type="importmap">
{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
} }
</script>
</head>
<body>
<canvas id="c"></canvas>
<div id="labels"></div>

<div id="title" class="panel">
  <h1>极光号 AURORA</h1>
  <div class="sub">世代飞船 · 约 4 km × 1 km · 24 生态区</div>
  <div id="status">外部视图</div>
  <div class="row" style="margin-top:4px">
    <button id="btnInfo">设定说明</button>
    <span id="fps" style="flex:1;text-align:right;color:#8ea3b5;font-size:12px"></span>
  </div>
</div>

<div id="panel" class="panel">
  <div class="sec">
    <div class="h">模式</div>
    <div class="row"><button id="btnExt" class="on">外部视图</button><button id="btnInt">进入内部</button></div>
  </div>

  <div id="extUI">
    <div class="sec">
      <div class="h">视角预设</div>
      <div class="grid" id="views"></div>
    </div>
    <div class="sec">
      <div class="h">显示</div>
      <div class="row"><button id="btnSpin" class="on">自转</button><button id="btnCut">剖视内部</button><button id="btnAuto">自动环绕</button></div>
      <div class="row"><button id="btnZoomIn">放大 ＋</button><button id="btnZoomOut">缩小 －</button><button id="btnReset">重置</button></div>
    </div>
  </div>

  <div id="intUI" style="display:none">
    <div class="sec">
      <div class="h">移动</div>
      <div class="row"><button id="btnWalk" class="on">行走</button><button id="btnFly">飞行</button><button id="btnHome">回到起点</button></div>
      <div class="row">鼠标灵敏度 <input id="sens" type="range" min="0.3" max="2.5" step="0.1" value="1" style="flex:1"></div>
    </div>
    <div class="sec">
      <div class="h">位置（展开的圆柱内表面）</div>
      <canvas id="mini" width="260" height="64"></canvas>
      <div class="miniLab"><span>← 舰艉</span><span>舰艏 →</span></div>
    </div>
    <div class="sec">
      <div class="h">传送</div>
      <div class="grid" id="biomes"></div>
      <div class="row" style="margin-top:6px"><button id="btnSpine">中央脊柱</button><button id="btnBow">舰艏</button><button id="btnStern">舰艉</button></div>
    </div>
  </div>
</div>

<div id="info" class="panel">
  <div class="h">设定与还原说明</div>
  <p><b>依据</b>：Kim Stanley Robinson《Aurora》（2015，中译常作《极光》）的公开简介与通行设定描述。</p>
  <p><b>已还原</b>：约 4 km 长、1 km 直径的旋转居住圆柱；24 个生态区沿轴向排布；中央零重力脊柱与「太阳线」；舰艏冰盾；尾部推进段。</p>
  <p><b>艺术化处理</b>：外部航行灯、散热翼、喷口数量与外形、舱内植被/建筑的分布与数量，小说没有给出工程图纸。</p>
  <p><b>局限</b>：未联网核对原文，细节以示意为主。若需逐项校订，请提供作者与文本。</p>
  <p><b>操作</b>：外部左键旋转 / 滚轮缩放 / 右键平移；内部点击画面锁定鼠标后 WASD 移动。</p>
</div>

<div id="hint" class="panel"></div>

<div id="touch">
  <button data-k="KeyW">▲</button>
  <div class="mid"><button data-k="KeyA">◀</button><button data-k="KeyS">▼</button><button data-k="KeyD">▶</button></div>
  <div class="mid"><button data-k="KeyE">升</button><button data-k="KeyQ">降</button><button data-k="ShiftLeft">加速</button></div>
</div>

<div id="loading">正在生成飞船…</div>

<script type="module"
  onerror="document.getElementById('loading').textContent='three.js 加载失败，请检查网络连接'">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

/* ================= 基本参数（单位：米） ================= */
const R = 500, L = 4000, BIOMES = 24, BAND = L / BIOMES, EYE = 1.7;
const OMEGA = Math.sqrt(9.81 / R);          // 1g 自转角速度 ≈ 0.14 rad/s（≈1.34 rpm）
const $ = (id) => document.getElementById(id);
const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
const canvas = $('c');

const BIOME_TYPES = [
  { id:'forest',  name:'森林',     base:'#2f5d2c', dark:'#1e4420', light:'#4c7a35', trees:1800 },
  { id:'grass',   name:'草原',     base:'#6f8f3a', dark:'#55742c', light:'#93a94d', trees:120 },
  { id:'wetland', name:'湿地',     base:'#2e5a4e', dark:'#1f443d', light:'#4b7a63', trees:300 },
  { id:'city',    name:'城市',     base:'#5b6068', dark:'#454a52', light:'#737982', trees:0, buildings:220 },
  { id:'farm',    name:'农田',     base:'#8a8f3c', dark:'#6d7a2c', light:'#b9a84a', trees:60, buildings:20 },
  { id:'alpine',  name:'高山',     base:'#6b6f6a', dark:'#4e524e', light:'#9a9e98', trees:100, mountains:6 },
  { id:'lake',    name:'湖泊',     base:'#2b5f7a', dark:'#1f4a63', light:'#3f7c98', trees:150 },
  { id:'rain',    name:'雨林',     base:'#1f5a2a', dark:'#14401d', light:'#2f7a36', trees:2400 },
  { id:'desert',  name:'沙漠',     base:'#c2a26a', dark:'#a8864f', light:'#dcbf88', trees:0, rocks:40 },
  { id:'tundra',  name:'苔原',     base:'#8c9a8a', dark:'#6f7d70', light:'#b4c0b0', trees:40 },
  { id:'savanna', name:'稀树草原', base:'#b09a4a', dark:'#8f7c35', light:'#cbb266', trees:200 },
  { id:'ice',     name:'冰原',     base:'#d8e6ee', dark:'#b5cddb', light:'#f2f8fb', trees:0 }
];
// 24 个生态区的类型排布（名称与顺序为本模型的示意，非小说原文命名）
const BIOME_ORDER = [0,1,2,3,4,5,6,7,8,9,10,0,3,4,2,5,11,7,1,6,8,0,3,9];

/* ================= 渲染器 / 场景 / 相机 ================= */
let renderer;
try {
  renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
} catch (err) {
  $('loading').textContent = '无法创建 WebGL 上下文：' + err.message;
  throw err;
}
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
const maxAniso = renderer.capabilities.getMaxAnisotropy();

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x01030a);
const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 5, 300000);
camera.position.set(5200, 2100, 5600);

const controls = new OrbitControls(camera, canvas);
controls.enableDamping = true;
controls.dampingFactor = 0.06;
controls.minDistance = 700;
controls.maxDistance = 30000;
controls.autoRotateSpeed = 0.5;

const interiorFog = new THREE.FogExp2(0x9cc3de, 0.00022);

/* ================= 工具 ================= */
function mulberry32(a) {
  return function () {
    a |= 0; a = a + 0x6D2B79F5 | 0;
    let t = Math.imul(a ^ a >>> 15, 1 | a);
    t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t;
    return ((t ^ t >>> 14) >>> 0) / 4294967296;
  };
}
function makeCanvas(w, h) { const c = document.createElement('canvas'); c.width = w; c.height = h; return c; }
function tex(c, o = {}) {
  const t = new THREE.CanvasTexture(c);
  if (o.srgb !== false) t.colorSpace = THREE.SRGBColorSpace;
  t.wrapS = o.rs || THREE.RepeatWrapping;
  t.wrapT = o.rt || THREE.RepeatWrapping;
  t.anisotropy = maxAniso;
  return t;
}
const Y = new THREE.Vector3(0, 1, 0);
function cylBetween(a, b, r, mat, seg = 12) {
  const d = new THREE.Vector3().subVectors(b, a), len = d.length();
  const m = new THREE.Mesh(new THREE.CylinderGeometry(r, r, len, seg), mat);
  m.position.copy(a).addScaledVector(d, 0.5);
  m.quaternion.setFromUnitVectors(Y, d.clone().normalize());
  return m;
}

/* ================= 程序化贴图 ================= */
function metalTexture(seed, base = '#4a505a') {
  const W = 512, H = 512, c = makeCanvas(W, H), g = c.getContext('2d'), rnd = mulberry32(seed);
  g.fillStyle = base; g.fillRect(0, 0, W, H);
  for (let i = 0; i < 400; i++) {
    const v = rnd();
    g.fillStyle = `rgba(${v > .5 ? 255 : 0},${v > .5 ? 255 : 0},${v > .5 ? 255 : 0},${0.03 + rnd() * 0.07})`;
    g.fillRect(rnd() * W, rnd() * H, 8 + rnd() * 80, 4 + rnd() * 40);
  }
  g.strokeStyle = 'rgba(10,12,16,.6)'; g.lineWidth = 2;
  for (let i = 0; i <= 8; i++) {
    g.beginPath(); g.moveTo(0, i * H / 8); g.lineTo(W, i * H / 8); g.stroke();
    g.beginPath(); g.moveTo(i * W / 8, 0); g.lineTo(i * W / 8, H); g.stroke();
  }
  for (let i = 0; i < 60; i++) { g.fillStyle = 'rgba(0,0,0,.25)'; g.fillRect(rnd() * W, rnd() * H, 2, 10 + rnd() * 60); }
  return tex(c);
}

function buildHullTextures() {
  const W = 2048, H = 4096, c = makeCanvas(W, H), g = c.getContext('2d'), rnd = mulberry32(7);
  g.fillStyle = '#3a3f47'; g.fillRect(0, 0, W, H);
  const bh = H / BIOMES, cols = 64, rows = 6;
  for (let i = 0; i < BIOMES; i++) {
    const y0 = H - (i + 1) * bh;
    const shade = 0.8 + rnd() * 0.45;
    const b = [52, 57, 66].map(v => Math.min(255, Math.round(v * shade)));
    g.fillStyle = `rgb(${b[0]},${b[1]},${b[2]})`; g.fillRect(0, y0, W, bh + 1);
    for (let r = 0; r < rows; r++) for (let q = 0; q < cols; q++) {
      const v = (rnd() - 0.5) * 0.16;
      g.fillStyle = v > 0 ? `rgba(255,255,255,${v})` : `rgba(0,0,0,${-v})`;
      g.fillRect(q * W / cols + 1, y0 + r * bh / rows + 1, W / cols - 2, bh / rows - 2);
    }
    g.fillStyle = 'rgba(14,16,20,0.95)'; g.fillRect(0, y0, W, 4);
    g.fillStyle = 'rgba(160,172,190,0.35)'; g.fillRect(0, y0 + 4, W, 2);
  }
  g.strokeStyle = 'rgba(12,14,18,0.6)'; g.lineWidth = 2;
  for (let q = 0; q <= cols; q++) { const x = q * W / cols; g.beginPath(); g.moveTo(x, 0); g.lineTo(x, H); g.stroke(); }
  for (let i = 0; i < 1400; i++) {
    const x = rnd() * W, y = rnd() * H, len = 20 + rnd() * 220;
    g.strokeStyle = `rgba(0,0,0,${0.03 + rnd() * 0.09})`; g.lineWidth = 1 + rnd() * 4;
    g.beginPath(); g.moveTo(x, y); g.lineTo(x + (rnd() - 0.5) * 10, y + len); g.stroke();
  }
  for (let i = 0; i < 2500; i++) { g.fillStyle = `rgba(210,225,240,${0.05 + rnd() * 0.12})`; g.fillRect(rnd() * W, rnd() * H, 1 + rnd() * 3, 1 + rnd() * 3); }

  // 外部灯光贴图（航行灯 / 观测口）
  const EW = W / 2, EH = H / 2, e = makeCanvas(EW, EH), ge = e.getContext('2d'), ernd = mulberry32(99);
  ge.fillStyle = '#000'; ge.fillRect(0, 0, EW, EH);
  for (let i = 0; i < BIOMES; i++) {
    const y0 = EH - (i + 1) * EH / BIOMES, h = EH / BIOMES;
    ge.fillStyle = 'rgba(255,214,150,0.85)';
    for (let q = 0; q < 160; q++) ge.fillRect(ernd() * EW, y0 + 1, 2, 2);
    const clusters = 2 + Math.floor(ernd() * 4);
    for (let k = 0; k < clusters; k++) {
      const cx = ernd() * EW, cy = y0 + h * (0.2 + ernd() * 0.6), n = 30 + Math.floor(ernd() * 120);
      for (let j = 0; j < n; j++) {
        const x = cx + (ernd() - 0.5) * 90, y = cy + (ernd() - 0.5) * 40;
        if (x < 0 || x > EW) continue;
        ge.fillStyle = ernd() < 0.75 ? 'rgba(255,220,160,0.95)' : 'rgba(170,225,255,0.95)';
        ge.fillRect(x, y, 2, 2);
      }
    }
  }
  return { map: tex(c), emissive: tex(e) };
}

function iceTexture() {
  const W = 1024, H = 1024, c = makeCanvas(W, H), g = c.getContext('2d'), rnd = mulberry32(99);
  g.fillStyle = '#bfe4f7'; g.fillRect(0, 0, W, H);
  for (let i = 0; i < 500; i++) {
    const x = rnd() * W, y = rnd() * H, r = 10 + rnd() * 90;
    const gr = g.createRadialGradient(x, y, 0, x, y, r);
    gr.addColorStop(0, rnd() < .5 ? 'rgba(255,255,255,.22)' : 'rgba(70,140,190,.20)');
    gr.addColorStop(1, 'rgba(255,255,255,0)');
    g.fillStyle = gr; g.beginPath(); g.arc(x, y, r, 0, 7); g.fill();
  }
  g.strokeStyle = 'rgba(255,255,255,.55)'; g.lineWidth = 1.2;
  for (let i = 0; i < 70; i++) {
    let x = rnd() * W, y = rnd() * H; g.beginPath(); g.moveTo(x, y);
    for (let k = 0; k < 6; k++) { x += (rnd() - .5) * 160; y += (rnd() - .5) * 160; g.lineTo(x, y); }
    g.stroke();
  }
  return tex(c);
}

function glowTexture(inner = 'rgba(255,255,255,1)', mid = 'rgba(160,220,255,.35)') {
  const c = makeCanvas(256, 256), g = c.getContext('2d');
  const gr = g.createRadialGradient(128, 128, 0, 128, 128, 128);
  gr.addColorStop(0, inner); gr.addColorStop(0.25, mid); gr.addColorStop(1, 'rgba(0,0,0,0)');
  g.fillStyle = gr; g.fillRect(0, 0, 256, 256);
  return tex(c, { rs: THREE.ClampToEdgeWrapping, rt: THREE.ClampToEdgeWrapping });
}

function nebulaTexture(seed, c1, c2) {
  const c = makeCanvas(512, 512), g = c.getContext('2d'), rnd = mulberry32(seed);
  g.globalCompositeOperation = 'lighter';
  for (let i = 0; i < 60; i++) {
    const x = 256 + (rnd() - 0.5) * 300, y = 256 + (rnd() - 0.5) * 300, r = 40 + rnd() * 140;
    const gr = g.createRadialGradient(x, y, 0, x, y, r), col = rnd() < 0.5 ? c1 : c2;
    gr.addColorStop(0, `rgba(${col},${0.05 + rnd() * 0.08})`); gr.addColorStop(1, `rgba(${col},0)`);
    g.fillStyle = gr; g.beginPath(); g.arc(x, y, r, 0, 7); g.fill();
  }
  return tex(c, { rs: THREE.ClampToEdgeWrapping, rt: THREE.ClampToEdgeWrapping });
}

function cloudTexture() {
  const c = makeCanvas(256, 256), g = c.getContext('2d'), rnd = mulberry32(5);
  for (let i = 0; i < 26; i++) {
    const x = 128 + (rnd() - .5) * 120, y = 128 + (rnd() - .5) * 70, r = 30 + rnd() * 60;
    const gr = g.createRadialGradient(x, y, 0, x, y, r);
    gr.addColorStop(0, 'rgba(255,255,255,.22)'); gr.addColorStop(1, 'rgba(255,255,255,0)');
    g.fillStyle = gr; g.beginPath(); g.arc(x, y, r, 0, 7); g.fill();
  }
  return tex(c, { rs: THREE.ClampToEdgeWrapping, rt: THREE.ClampToEdgeWrapping });
}

function plumeTexture() {
  const c = makeCanvas(8, 256), g = c.getContext('2d');
  const gr = g.createLinearGradient(0, 0, 0, 256);
  gr.addColorStop(0, 'rgba(190,235,255,1)'); gr.addColorStop(0.3, 'rgba(90,180,255,.55)'); gr.addColorStop(1, 'rgba(20,60,160,0)');
  g.fillStyle = gr; g.fillRect(0, 0, 8, 256);
  return tex(c, { rs: THREE.ClampToEdgeWrapping, rt: THREE.ClampToEdgeWrapping });
}

function radiatorTexture() {
  const c = makeCanvas(64, 256), g = c.getContext('2d');
  const gr = g.createLinearGradient(0, 0, 0, 256);
  gr.addColorStop(0, '#ffb36b'); gr.addColorStop(0.5, '#c2410c'); gr.addColorStop(1, '#3a0d05');
  g.fillStyle = gr; g.fillRect(0, 0, 64, 256);
  g.strokeStyle = 'rgba(0,0,0,.35)';
  for (let i = 0; i < 16; i++) { g.beginPath(); g.moveTo(0, i * 16); g.lineTo(64, i * 16); g.stroke(); }
  return tex(c, { rs: THREE.ClampToEdgeWrapping, rt: THREE.ClampToEdgeWrapping });
}

function windowTexture() {
  const W = 128, H = 256, c = makeCanvas(W, H), g = c.getContext('2d'), rnd = mulberry32(31);
  g.fillStyle = '#2a2f36'; g.fillRect(0, 0, W, H);
  for (let y = 8; y < H - 8; y += 14) for (let x = 8; x < W - 8; x += 12) {
    const lit = rnd() < 0.55;
    g.fillStyle = lit ? (rnd() < .8 ? '#ffd89a' : '#bfe8ff') : '#12161b';
    g.fillRect(x, y, 7, 8);
  }
  return tex(c, { rs: THREE.ClampToEdgeWrapping, rt: THREE.ClampToEdgeWrapping });
}

function buildGroundTexture() {
  const W = 1024, H = 4096, c = makeCanvas(W, H), g = c.getContext('2d'), rnd = mulberry32(2024);
  const bh = H / BIOMES;
  BIOME_ORDER.forEach((tIdx, i) => {
    const t = BIOME_TYPES[tIdx], y0 = H - (i + 1) * bh;
    g.fillStyle = t.base; g.fillRect(0, y0, W, bh + 1);
    for (let k = 0; k < 300; k++) {
      const x = rnd() * W, y = y0 + rnd() * bh, rx = 8 + rnd() * 70, ry = 5 + rnd() * 36, rot = rnd() * Math.PI;
      g.fillStyle = rnd() < 0.5 ? t.dark : t.light; g.globalAlpha = 0.08 + rnd() * 0.28;
      for (const ox of [0, -W, W]) {
        if (x + ox + rx < 0 || x + ox - rx > W) continue;
        g.beginPath(); g.ellipse(x + ox, y, rx, ry, rot, 0, Math.PI * 2); g.fill();
      }
    }
    g.globalAlpha = 1;
    if (t.id === 'farm') {
      g.globalAlpha = 0.35;
      for (let y = y0; y < y0 + bh; y += 6) { g.fillStyle = ((y / 6) | 0) % 2 ? '#d9c66a' : '#5f7f2e'; g.fillRect(0, y, W, 3); }
      g.globalAlpha = 1;
    }
    if (t.id === 'city') {
      g.globalAlpha = 0.5; g.fillStyle = '#2c3036';
      for (let x = 0; x < W; x += 32) g.fillRect(x, y0, 4, bh);
      for (let y = y0; y < y0 + bh; y += 32) g.fillRect(0, y, W, 4);
      g.globalAlpha = 1;
    }
    if (t.id === 'lake') {
      g.globalAlpha = 0.75; g.fillStyle = '#2f7fa8';
      for (let k = 0; k < 5; k++) {
        const x = 60 + rnd() * (W - 120), y = y0 + 20 + rnd() * (bh - 40), rx = 60 + rnd() * 120, ry = 25 + rnd() * 40;
        g.beginPath(); g.ellipse(x, y, rx, ry, 0, 0, 7); g.fill();
      }
      g.globalAlpha = 1;
    }
    if (t.id === 'desert') {
      g.globalAlpha = 0.25; g.strokeStyle = '#8a6a3a'; g.lineWidth = 2;
      for (let k = 0; k < 40; k++) {
        const y = y0 + rnd() * bh;
        g.beginPath(); g.moveTo(0, y); g.bezierCurveTo(W * 0.3, y - 10, W * 0.6, y + 10, W, y); g.stroke();
      }
      g.globalAlpha = 1;
    }
  });
  // 两条贯穿全船的河流
  for (const xs of [0.3, 0.72]) {
    let x = W * xs;
    g.strokeStyle = 'rgba(52,128,186,0.92)'; g.lineWidth = 5; g.lineJoin = 'round';
    g.beginPath();
    for (let y = H; y >= 0; y -= 6) {
      x += (rnd() - 0.5) * 5; x = Math.max(30, Math.min(W - 30, x));
      if (y === H) g.moveTo(x, y); else g.lineTo(x, y);
    }
    g.stroke();
  }
  return tex(c, { rt: THREE.ClampToEdgeWrapping });
}

/* ================= 场景分组 ================= */
const rot = new THREE.Group(); scene.add(rot);          // 随居住圆柱自转
const extRot = new THREE.Group(); rot.add(extRot);      // 外部自转部件
const fixed = new THREE.Group(); scene.add(fixed);      // 外部不自转部件
const interior = new THREE.Group(); rot.add(interior);  // 内部空间
interior.visible = false;

const ambient = new THREE.AmbientLight(0x8fa6c0, 0.35); scene.add(ambient);
const sun = new THREE.DirectionalLight(0xfff2dc, 2.6); sun.position.set(6000, 3000, 9000); scene.add(sun);
const fill = new THREE.DirectionalLight(0x4d7cff, 0.5); fill.position.set(-5000, -2000, -6000); scene.add(fill);

const metalTex = metalTexture(3);
const glowTex = glowTexture();

/* ================= 外部：舰体 ================= */
const hullTex = buildHullTextures();
const hullMat = new THREE.MeshStandardMaterial({
  map: hullTex.map, emissiveMap: hullTex.emissive, emissive: 0xffffff, emissiveIntensity: 1.5,
  metalness: 0.55, roughness: 0.55
});
const hullGeo = new THREE.CylinderGeometry(R, R, L, 192, 48, true);
hullGeo.rotateX(Math.PI / 2);
const hull = new THREE.Mesh(hullGeo, hullMat);
extRot.add(hull);

const ringMat = new THREE.MeshStandardMaterial({ color: 0x2b3038, metalness: 0.8, roughness: 0.4 });
const ringGeo = new THREE.TorusGeometry(R + 5, 8, 10, 192);
for (let i = 0; i <= BIOMES; i += 3) {
  const m = new THREE.Mesh(ringGeo, ringMat);
  m.position.z = -L / 2 + i * BAND;
  extRot.add(m);
}

const capMat = new THREE.MeshStandardMaterial({ color: 0x8a939e, metalness: 0.7, roughness: 0.45, map: metalTex });
// 舰艏穹顶
const bowCap = new THREE.Mesh(new THREE.SphereGeometry(R, 96, 24, 0, Math.PI * 2, 0, Math.PI / 2), capMat);
bowCap.scale.set(1, 0.34, 1); bowCap.rotation.x = Math.PI / 2; bowCap.position.z = L / 2;
fixed.add(bowCap);
// 舰艉封板 + 过渡锥
const sternRing = new THREE.Mesh(new THREE.RingGeometry(480, R, 96), capMat);
sternRing.rotation.y = Math.PI; sternRing.position.z = -L / 2; fixed.add(sternRing);
const adapter = new THREE.Mesh(new THREE.CylinderGeometry(300, 480, 260, 96, 1, true), capMat);
adapter.geometry.rotateX(Math.PI / 2); adapter.position.z = -L / 2 - 130; fixed.add(adapter);
const plate = new THREE.Mesh(new THREE.CircleGeometry(300, 64), capMat);
plate.rotation.y = Math.PI; plate.position.z = -L / 2 - 260; fixed.add(plate);

// 中央脊柱外露段 + 对接环
const spineMat = new THREE.MeshStandardMaterial({ color: 0x9aa4b0, metalness: 0.7, roughness: 0.45, map: metalTex });
const spineStub = new THREE.Mesh(new THREE.CylinderGeometry(55, 55, 320, 40, 1, true), spineMat);
spineStub.geometry.rotateX(Math.PI / 2); spineStub.position.z = L / 2 + 160; fixed.add(spineStub);
const collar = new THREE.Mesh(new THREE.TorusGeometry(70, 6, 10, 48), ringMat);
collar.position.z = L / 2 + 185; fixed.add(collar);

// 舰艏冰盾
const iceMat = new THREE.MeshStandardMaterial({
  color: 0xd6f0ff, map: iceTexture(), roughness: 0.22, metalness: 0, transparent: true, opacity: 0.9,
  emissive: 0x16425e, emissiveIntensity: 0.5
});
const shield = new THREE.Mesh(new THREE.CylinderGeometry(640, 640, 150, 96, 1), iceMat);
shield.geometry.rotateX(Math.PI / 2); shield.position.z = L / 2 + 400; fixed.add(shield);
{
  const chunks = new THREE.InstancedMesh(
    new THREE.IcosahedronGeometry(1, 0),
    new THREE.MeshStandardMaterial({ color: 0xcfeaff, roughness: 0.3, flatShading: true, emissive: 0x123a55, emissiveIntensity: 0.4 }),
    60);
  const d = new THREE.Object3D(), rr = mulberry32(77);
  for (let i = 0; i < 60; i++) {
    const a = rr() * Math.PI * 2, r = 600 + rr() * 70, s = 15 + rr() * 45;
    d.position.set(Math.cos(a) * r, Math.sin(a) * r, L / 2 + 400 + (rr() - 0.5) * 90);
    d.rotation.set(rr() * 6, rr() * 6, rr() * 6);
    d.scale.set(s, s * (0.6 + rr() * 0.8), s * (0.6 + rr() * 0.8));
    d.updateMatrix(); chunks.setMatrixAt(i, d.matrix);
  }
  fixed.add(chunks);
}
for (let i = 0; i < 6; i++) {
  const a = i / 6 * Math.PI * 2 + 0.3;
  fixed.add(cylBetween(
    new THREE.Vector3(Math.cos(a) * 380, Math.sin(a) * 380, L / 2 + 60),
    new THREE.Vector3(Math.cos(a) * 450, Math.sin(a) * 450, L / 2 + 325), 6, ringMat, 8));
}

// 推进段：喷口 + 尾焰
const nozzleMat = new THREE.MeshStandardMaterial({ color: 0x23272e, metalness: 0.9, roughness: 0.35, side: THREE.DoubleSide });
const plumeMat = new THREE.MeshBasicMaterial({
  map: plumeTexture(), color: 0xffffff, transparent: true, opacity: 0.34, blending: THREE.AdditiveBlending,
  depthWrite: false, side: THREE.DoubleSide, fog: false
});
const plumes = [];
const nozzlePos = [{ x: 0, y: 0 }];
for (let i = 0; i < 6; i++) { const a = i / 6 * Math.PI * 2; nozzlePos.push({ x: Math.cos(a) * 185, y: Math.sin(a) * 185 }); }
nozzlePos.forEach((n, i) => {
  const s = i === 0 ? 1.25 : 1;
  const noz = new THREE.Mesh(new THREE.CylinderGeometry(32 * s, 78 * s, 230, 40, 1, true), nozzleMat);
  noz.geometry.rotateX(Math.PI / 2); noz.position.set(n.x, n.y, -L / 2 - 375); fixed.add(noz);
  const glow = new THREE.Mesh(new THREE.CircleGeometry(74 * s, 32), new THREE.MeshBasicMaterial({ color: 0xa8dcff }));
  glow.rotation.y = Math.PI; glow.position.set(n.x, n.y, -L / 2 - 460); fixed.add(glow);
  const plume = new THREE.Mesh(new THREE.CylinderGeometry(66 * s, 5 * s, 900 * s, 24, 1, true), plumeMat);
  plume.geometry.rotateX(Math.PI / 2); plume.position.set(n.x, n.y, -L / 2 - 490 - 450 * s); fixed.add(plume);
  plumes.push(plume);
  const halo = new THREE.Sprite(new THREE.SpriteMaterial({
    map: glowTex, color: 0x7fc8ff, blending: THREE.AdditiveBlending, depthWrite: false, transparent: true, opacity: 0.8, fog: false
  }));
  halo.scale.set(380 * s, 380 * s, 1); halo.position.set(n.x, n.y, -L / 2 - 500); fixed.add(halo);
});

// 散热翼
const radMat = new THREE.MeshStandardMaterial({
  color: 0x1a1412, emissive: 0xffffff, emissiveMap: radiatorTexture(), emissiveIntensity: 1.0, metalness: 0.5, roughness: 0.6
});
for (let i = 0; i < 4; i++) {
  const a = i / 4 * Math.PI * 2 + Math.PI / 4;
  const p = new THREE.Mesh(new THREE.BoxGeometry(700, 10, 240), radMat);
  p.position.set(Math.cos(a) * 870, Math.sin(a) * 870, -L / 2 - 150); p.rotation.z = a; fixed.add(p);
}
// 贮箱
const tankMat = new THREE.MeshStandardMaterial({ color: 0x9aa3ad, metalness: 0.85, roughness: 0.3 });
for (let i = 0; i < 8; i++) {
  const a = i / 8 * Math.PI * 2 + Math.PI / 8;
  const s = new THREE.Mesh(new THREE.SphereGeometry(48, 24, 16), tankMat);
  s.position.set(Math.cos(a) * 480, Math.sin(a) * 480, -L / 2 - 100); fixed.add(s);
}
// 航行灯
const navLights = [];
function navLight(color, x, y, z, phase, size = 14) {
  const m = new THREE.Mesh(new THREE.SphereGeometry(size, 12, 8), new THREE.MeshBasicMaterial({ color }));
  m.position.set(x, y, z); fixed.add(m);
  navLights.push({ m, phase, base: new THREE.Color(color) });
}
navLight(0xff3030, 300, 0, -L / 2 - 140, 0);
navLight(0x30ff60, -300, 0, -L / 2 - 140, 0);
navLight(0xffffff, 0, 640, L / 2 + 400, 0.5, 18);
navLight(0xffffff, 862, 862, -L / 2 - 150, 0.25, 16);
navLight(0xffffff, -862, -862, -L / 2 - 150, 0.75, 16);

/* ================= 深空背景 ================= */
const stars = new THREE.Group(); scene.add(stars);
function starLayer(n, size, rnd, band) {
  const pos = new Float32Array(n * 3), col = new Float32Array(n * 3);
  const palette = [[1, 1, 1], [0.75, 0.85, 1], [1, 0.93, 0.8], [1, 0.8, 0.7], [0.8, 0.9, 1]];
  const nrm = new THREE.Vector3(0.35, 0.9, 0.25).normalize();
  let i = 0;
  while (i < n) {
    const u = rnd() * 2 - 1, ph = rnd() * Math.PI * 2, s = Math.sqrt(1 - u * u);
    const v = new THREE.Vector3(s * Math.cos(ph), u, s * Math.sin(ph));
    if (band) { const lat = v.dot(nrm); if (rnd() > Math.exp(-(lat * lat) / (2 * 0.11 * 0.11))) continue; }
    v.multiplyScalar(80000);
    pos.set([v.x, v.y, v.z], i * 3);
    const c = palette[Math.floor(rnd() * palette.length)], b = 0.45 + rnd() * 0.55;
    col.set([c[0] * b, c[1] * b, c[2] * b], i * 3);
    i++;
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.BufferAttribute(pos, 3));
  g.setAttribute('color', new THREE.BufferAttribute(col, 3));
  const p = new THREE.Points(g, new THREE.PointsMaterial({ size, sizeAttenuation: false, vertexColors: true, fog: false, depthWrite: false }));
  p.frustumCulled = false; stars.add(p);
}
{
  const srnd = mulberry32(4242);
  starLayer(9000, 1.2, srnd, false);
  starLayer(1600, 2.0, srnd, false);
  starLayer(240, 3.2, srnd, false);
  starLayer(5000, 1.4, srnd, true);   // 银河带
  const nebA = nebulaTexture(11, '60,160,220', '150,90,220'), nebB = nebulaTexture(23, '220,90,160', '60,200,170');
  const nrnd = mulberry32(808);
  for (let i = 0; i < 7; i++) {
    const sp = new THREE.Sprite(new THREE.SpriteMaterial({
      map: i % 2 ? nebA : nebB, blending: THREE.AdditiveBlending, depthWrite: false, transparent: true, opacity: 0.55, fog: false
    }));
    const u = nrnd() * 2 - 1, ph = nrnd() * Math.PI * 2, s = Math.sqrt(1 - u * u);
    sp.position.set(s * Math.cos(ph) * 70000, u * 70000, s * Math.sin(ph) * 70000);
    const sc = 30000 + nrnd() * 25000; sp.scale.set(sc, sc, 1); stars.add(sp);
  }
  // 目的地恒星（鲸鱼座 τ）
  const tau = new THREE.Sprite(new THREE.SpriteMaterial({
    map: glowTex, color: 0xfff0d0, blending: THREE.AdditiveBlending, depthWrite: false, transparent: true, fog: false
  }));
  tau.position.set(9000, 5000, 78000); tau.scale.set(5200, 5200, 1); stars.add(tau);
}

// 星际尘埃（表现航行）
const DUST_N = 500, dustPos = new Float32Array(DUST_N * 6), dustLen = new Float32Array(DUST_N);
{
  const rr = mulberry32(1234);
  for (let i = 0; i < DUST_N; i++) {
    const a = rr() * Math.PI * 2, r = 900 + rr() * 6000, x = Math.cos(a) * r, y = Math.sin(a) * r, z = (rr() * 2 - 1) * 9000;
    dustLen[i] = 80 + rr() * 500;
    dustPos.set([x, y, z, x, y, z + dustLen[i]], i * 6);
  }
}
const dustGeo = new THREE.BufferGeometry();
dustGeo.setAttribute('position', new THREE.BufferAttribute(dustPos, 3));
const dust = new THREE.LineSegments(dustGeo, new THREE.LineBasicMaterial({ color: 0x9fc8ff, transparent: true, opacity: 0.35, fog: false, depthWrite: false }));
dust.frustumCulled = false; scene.add(dust);

/* ================= 内部：居住圆柱 ================= */
const groundGeo = new THREE.CylinderGeometry(R, R, L, 192, 96, true);
groundGeo.rotateX(Math.PI / 2);
interior.add(new THREE.Mesh(groundGeo, new THREE.MeshStandardMaterial({ map: buildGroundTexture(), side: THREE.BackSide, roughness: 0.95, metalness: 0 })));

// 生态区内容布置
const treeP = [], bldP = [], mtnP = [], rockP = [];
{
  const prnd = mulberry32(2025);
  BIOME_ORDER.forEach((tIdx, b) => {
    const t = BIOME_TYPES[tIdx], z0 = -L / 2 + b * BAND;
    for (let i = 0; i < (t.trees || 0); i++) treeP.push({ th: prnd() * Math.PI * 2, z: z0 + 4 + prnd() * (BAND - 8), s: 0.6 + prnd() * 1.1 });
    for (let i = 0; i < (t.buildings || 0); i++) bldP.push({ th: prnd() * Math.PI * 2, z: z0 + 6 + prnd() * (BAND - 12), w: 8 + prnd() * 22, h: 8 + prnd() * 60, d: 8 + prnd() * 22, yaw: prnd() * Math.PI });
    const flat = ['city', 'farm', 'lake', 'ice', 'desert'].includes(t.id);
    const nm = (t.mountains || 0) + ((!flat && prnd() < 0.45) ? 1 : 0);
    for (let i = 0; i < nm; i++) mtnP.push({ th: prnd() * Math.PI * 2, z: z0 + 20 + prnd() * (BAND - 40), r: 50 + prnd() * 110, h: 70 + prnd() * 190 });
    for (let i = 0; i < (t.rocks || 0); i++) rockP.push({ th: prnd() * Math.PI * 2, z: z0 + 4 + prnd() * (BAND - 8), s: 3 + prnd() * 14 });
  });
}
const dummy = new THREE.Object3D(), qy = new THREE.Quaternion(), upv = new THREE.Vector3(), col = new THREE.Color();
function setSurface(d, th, z, h, yaw) {   // 让物体「脚」踩在圆柱内表面，+Y 指向轴心
  const c = Math.cos(th), s = Math.sin(th);
  d.position.set(c * (R - h / 2), s * (R - h / 2), z);
  upv.set(-c, -s, 0);
  d.quaternion.setFromUnitVectors(Y, upv);
  if (yaw) d.quaternion.multiply(qy.setFromAxisAngle(Y, yaw));
}

// 树木
const treeMesh = new THREE.InstancedMesh(new THREE.ConeGeometry(4, 12, 6, 1), new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.9 }), treeP.length);
{
  const trnd = mulberry32(31337);
  treeP.forEach((p, i) => {
    setSurface(dummy, p.th, p.z, 12 * p.s, trnd() * 6.28);
    dummy.scale.set(p.s, p.s, p.s); dummy.updateMatrix(); treeMesh.setMatrixAt(i, dummy.matrix);
    const g = 0.55 + trnd() * 0.5; col.setRGB(0.10 * g, 0.42 * g, 0.14 * g); treeMesh.setColorAt(i, col);
  });
  treeMesh.frustumCulled = false; interior.add(treeMesh);
}
// 山脉 + 雪顶
const mtnGeo = new THREE.ConeGeometry(1, 1, 9, 1);
const mtnMesh = new THREE.InstancedMesh(mtnGeo, new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.95, flatShading: true }), mtnP.length);
const capMesh = new THREE.InstancedMesh(mtnGeo, new THREE.MeshStandardMaterial({ color: 0xf4f8fb, roughness: 0.6, flatShading: true }), mtnP.length);
mtnP.forEach((p, i) => {
  setSurface(dummy, p.th, p.z, p.h, i * 1.3);
  dummy.scale.set(p.r, p.h, p.r); dummy.updateMatrix(); mtnMesh.setMatrixAt(i, dummy.matrix);
  const ch = p.h * 0.42, cr = p.r * 0.43;
  setSurface(dummy, p.th, p.z, 2 * p.h - ch, i * 1.3);
  dummy.scale.set(cr, ch, cr); dummy.updateMatrix(); capMesh.setMatrixAt(i, dummy.matrix);
  const v = 0.35 + (i % 5) * 0.05; col.setRGB(v * 1.05, v, v * 0.92); mtnMesh.setColorAt(i, col);
});
mtnMesh.frustumCulled = false; capMesh.frustumCulled = false; interior.add(mtnMesh, capMesh);
// 建筑
const winTex = windowTexture();
const bldMesh = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 1, 1),
  new THREE.MeshStandardMaterial({ map: winTex, emissiveMap: winTex, emissive: 0xffffff, emissiveIntensity: 0.8, roughness: 0.75, metalness: 0.1 }), bldP.length);
bldP.forEach((p, i) => {
  setSurface(dummy, p.th, p.z, p.h, p.yaw);
  dummy.scale.set(p.w, p.h, p.d); dummy.updateMatrix(); bldMesh.setMatrixAt(i, dummy.matrix);
  const v = 0.6 + (i % 7) * 0.06; col.setRGB(v, v, v * 1.05); bldMesh.setColorAt(i, col);
});
bldMesh.frustumCulled = false; interior.add(bldMesh);
// 岩石
const rockMesh = new THREE.InstancedMesh(new THREE.IcosahedronGeometry(1, 0), new THREE.MeshStandardMaterial({ color: 0x8a7a62, roughness: 1, flatShading: true }), rockP.length);
rockP.forEach((p, i) => {
  setSurface(dummy, p.th, p.z, p.s * 1.2, i);
  dummy.scale.set(p.s, p.s * 0.7, p.s); dummy.updateMatrix(); rockMesh.setMatrixAt(i, dummy.matrix);
});
rockMesh.frustumCulled = false; interior.add(rockMesh);
// 云
{
  const cloudTex = cloudTexture(), crnd = mulberry32(606);
  for (let i = 0; i < 140; i++) {
    const sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: cloudTex, transparent: true, opacity: 0.35 + crnd() * 0.3, depthWrite: false }));
    const th = crnd() * Math.PI * 2, r = R - 120 - crnd() * 260, z = (crnd() * 2 - 1) * (L / 2 - 100);
    sp.position.set(Math.cos(th) * r, Math.sin(th) * r, z);
    const s = 120 + crnd() * 220; sp.scale.set(s * 1.6, s, 1); interior.add(sp);
  }
}
// 中央脊柱 + 太阳线
const spine = new THREE.Mesh(new THREE.CylinderGeometry(16, 16, L, 48, 1, true), spineMat);
spine.geometry.rotateX(Math.PI / 2); interior.add(spine);
const sunline = new THREE.Mesh(new THREE.CylinderGeometry(19, 19, L, 24, 1, true),
  new THREE.MeshBasicMaterial({ color: 0xfff1cf, transparent: true, opacity: 0.55, blending: THREE.AdditiveBlending, depthWrite: false, side: THREE.DoubleSide, fog: false }));
sunline.geometry.rotateX(Math.PI / 2); interior.add(sunline);
for (let i = 0; i < BIOMES; i++) {
  const sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: glowTex, color: 0xfff0cc, blending: THREE.AdditiveBlending, depthWrite: false, transparent: true, opacity: 0.35, fog: false }));
  sp.position.set(0, 0, -L / 2 + (i + 0.5) * BAND); sp.scale.set(160, 160, 1); interior.add(sp);
}
// 辐条 + 电梯
const spokeInfo = [];
const spokeMesh = new THREE.InstancedMesh(new THREE.CylinderGeometry(5, 5, 1, 10, 1, true), new THREE.MeshStandardMaterial({ color: 0x8792a0, metalness: 0.7, roughness: 0.5 }), 48);
const carMesh = new THREE.InstancedMesh(new THREE.BoxGeometry(14, 16, 14), new THREE.MeshStandardMaterial({ color: 0xd8e2ec, emissive: 0x88ccff, emissiveIntensity: 0.6 }), 48);
for (let zi = 0; zi < 12; zi++) for (let k = 0; k < 4; k++) {
  const z = -L / 2 + (zi * 2 + 1) * BAND, th = k * Math.PI / 2 + Math.PI / 4 + (zi % 2) * Math.PI / 4;
  const c = Math.cos(th), s = Math.sin(th);
  upv.set(c, s, 0);
  dummy.position.set(c * 257, s * 257, z); dummy.quaternion.setFromUnitVectors(Y, upv);
  dummy.scale.set(1, 486, 1); dummy.updateMatrix(); spokeMesh.setMatrixAt(zi * 4 + k, dummy.matrix);
  spokeInfo.push({ c, s, z, phase: (zi * 4 + k) * 0.37 });
}
spokeMesh.frustumCulled = false; carMesh.frustumCulled = false; interior.add(spokeMesh, carMesh);
// 生态区分界灯带
const bandRingGeo = new THREE.TorusGeometry(R - 1.2, 1.2, 6, 160), bandRingMat = new THREE.MeshBasicMaterial({ color: 0xffe9b8 });
for (let i = 0; i <= BIOMES; i++) { const m = new THREE.Mesh(bandRingGeo, bandRingMat); m.position.z = -L / 2 + i * BAND; interior.add(m); }
// 太阳线照明（沿轴线的点光源，不衰减）
for (let i = 0; i < 6; i++) {
  const pl = new THREE.PointLight(0xfff0d8, 0.55, 0, 0);
  pl.position.set(0, 0, -L / 2 + (i + 0.5) * L / 6); interior.add(pl);
}

/* ================= 交互状态 ================= */
let mode = 'exterior', cutaway = false, spin = true, tween = null;
const savedExt = { pos: camera.position.clone(), target: controls.target.clone() };
const fp = { pos: new THREE.Vector3(), yaw: 0, pitch: 0, up: new THREE.Vector3(0, 1, 0), mode: 'walk', sens: 1 };
const keys = {};

function biomeAt(z) { return clamp(Math.floor((z + L / 2) / BAND), 0, BIOMES - 1); }
function enterInterior(b) {
  const z = -L / 2 + (b + 0.5) * BAND, th = -Math.PI / 2;
  fp.pos.set(Math.cos(th) * (R - EYE), Math.sin(th) * (R - EYE), z);
  fp.up.set(-Math.cos(th), -Math.sin(th), 0);
  fp.yaw = 0; fp.pitch = 0.05; fp.mode = 'walk';
}
function teleport(kind, b) {
  if (kind === 'biome') enterInterior(b);
  else if (kind === 'spine') { fp.mode = 'fly'; fp.pos.set(40, 0, 0); fp.up.set(-1, 0, 0); fp.yaw = 0; fp.pitch = 0; }
  else if (kind === 'bow') { fp.mode = 'fly'; fp.pos.set(0, -200, L / 2 - 150); fp.up.set(0, 1, 0); fp.yaw = 0; fp.pitch = 0.2; }
  else if (kind === 'stern') { fp.mode = 'fly'; fp.pos.set(0, -200, -L / 2 + 150); fp.up.set(0, 1, 0); fp.yaw = Math.PI; fp.pitch = 0.2; }
  refreshUI();
}

function setMode(m) {
  if (m === mode) return;
  if (m === 'interior') {
    savedExt.pos.copy(camera.position); savedExt.target.copy(controls.target);
    extRot.visible = false; fixed.visible = false; stars.visible = false; dust.visible = false;
    interior.visible = true; sun.visible = false; fill.visible = false;
    scene.fog = interiorFog; camera.near = 0.5; camera.far = 120000; camera.updateProjectionMatrix();
    controls.enabled = false; tween = null;
    enterInterior(3);
  } else {
    if (document.pointerLockElement) document.exitPointerLock();
    interior.visible = cutaway; extRot.visible = true; fixed.visible = true; stars.visible = true; dust.visible = true;
    sun.visible = true; fill.visible = true; scene.fog = null;
    camera.near = 5; camera.far = 300000; camera.updateProjectionMatrix();
    camera.position.copy(savedExt.pos); controls.target.copy(savedExt.target);
    controls.enabled = true; controls.update();
  }
  mode = m; refreshUI();
}

function toggleCut() {
  cutaway = !cutaway;
  hullMat.transparent = cutaway; hullMat.opacity = cutaway ? 0.2 : 1; hullMat.depthWrite = !cutaway; hullMat.needsUpdate = true;
  if (mode === 'exterior') interior.visible = cutaway;
  $('btnCut').classList.toggle('on', cutaway);
}
function zoom(k) {
  const d = camera.position.clone().sub(controls.target).multiplyScalar(k);
  d.setLength(clamp(d.length(), controls.minDistance, controls.maxDistance));
  camera.position.copy(controls.target).add(d);
}
function flyTo(target, pos, dur = 1.4) {
  tween = { t: 0, dur, t0: controls.target.clone(), p0: camera.position.clone(), t1: target.clone(), p1: pos.clone() };
}
function updateTween(dt) {
  if (!tween) return;
  tween.t += dt / tween.dur;
  const k = Math.min(1, tween.t), e = k < 0.5 ? 2 * k * k : 1 - Math.pow(-2 * k + 2, 2) / 2;
  controls.target.lerpVectors(tween.t0, tween.t1, e);
  camera.position.lerpVectors(tween.p0, tween.p1, e);
  if (k >= 1) tween = null;
}
controls.addEventListener('start', () => { tween = null; });

/* ---------- 内部第一人称（曲面重力） ---------- */
const f0 = new THREE.Vector3(0, 0, 1), right0 = new THREE.Vector3(), fwd = new THREE.Vector3(), move = new THREE.Vector3();
const dir = new THREE.Vector3(), xc = new THREE.Vector3(), yc = new THREE.Vector3(), zc = new THREE.Vector3(), tmp = new THREE.Vector3(), m4 = new THREE.Matrix4();
function updateFP(dt) {
  const k = keys;
  const mf = (k.KeyW || k.ArrowUp ? 1 : 0) - (k.KeyS || k.ArrowDown ? 1 : 0);
  const mr = (k.KeyD || k.ArrowRight ? 1 : 0) - (k.KeyA || k.ArrowLeft ? 1 : 0);
  const mu = (k.KeyE || k.Space ? 1 : 0) - (k.KeyQ ? 1 : 0);
  const sprint = (k.ShiftLeft || k.ShiftRight) ? (fp.mode === 'walk' ? 10 : 8) : 1;
  const speed = (fp.mode === 'walk' ? 10 : 60) * sprint;

  right0.crossVectors(f0, fp.up).normalize();
  fwd.copy(f0).multiplyScalar(Math.cos(fp.yaw)).addScaledVector(right0, Math.sin(fp.yaw));
  move.copy(fwd).multiplyScalar(mf).addScaledVector(right0, mr);
  if (fp.mode === 'fly') move.addScaledVector(fp.up, mu);
  if (move.lengthSq() > 1e-8) fp.pos.addScaledVector(move.normalize(), speed * dt);

  if (fp.mode === 'walk') {
    const r = Math.hypot(fp.pos.x, fp.pos.y) || 1, s = (R - EYE) / r;
    fp.pos.x *= s; fp.pos.y *= s;
    fp.up.set(-fp.pos.x, -fp.pos.y, 0).normalize();
  } else {
    const r = Math.hypot(fp.pos.x, fp.pos.y), maxR = R - 3;
    if (r > maxR) { fp.pos.x *= maxR / r; fp.pos.y *= maxR / r; }
    if (r > 30) { tmp.set(-fp.pos.x, -fp.pos.y, 0).normalize(); fp.up.lerp(tmp, 1 - Math.exp(-dt * 2.5)).normalize(); }
  }
  fp.pos.z = clamp(fp.pos.z, -L / 2 + 8, L / 2 - 8);

  right0.crossVectors(f0, fp.up).normalize();
  fwd.copy(f0).multiplyScalar(Math.cos(fp.yaw)).addScaledVector(right0, Math.sin(fp.yaw));
  dir.copy(fwd).multiplyScalar(Math.cos(fp.pitch)).addScaledVector(fp.up, Math.sin(fp.pitch)).normalize();
  xc.crossVectors(dir, fp.up).normalize(); zc.copy(dir).negate(); yc.crossVectors(zc, xc);
  m4.makeBasis(xc, yc, zc);
  camera.quaternion.setFromRotationMatrix(m4);
  camera.position.copy(fp.pos);
}

/* ---------- 鼠标 / 键盘 / 触摸 ---------- */
let dragging = false;
canvas.addEventListener('mousedown', () => {
  if (mode !== 'interior') return;
  dragging = true;
  if (document.pointerLockElement !== canvas && canvas.requestPointerLock) {
    try { const p = canvas.requestPointerLock(); if (p && p.catch) p.catch(() => {}); } catch (e) {}
  }
});
addEventListener('mouseup', () => { dragging = false; });
addEventListener('mousemove', (e) => {
  if (mode !== 'interior') return;
  if (document.pointerLockElement === canvas || dragging) {
    fp.yaw += e.movementX * 0.0022 * fp.sens;
    fp.pitch = clamp(fp.pitch - e.movementY * 0.0022 * fp.sens, -1.5, 1.5);
  }
});
let lastTouch = null;
canvas.addEventListener('touchstart', (e) => { const t = e.touches[0]; lastTouch = { x: t.clientX, y: t.clientY }; }, { passive: true });
canvas.addEventListener('touchmove', (e) => {
  const t = e.touches[0]; if (!lastTouch) return;
  if (mode === 'interior') {
    fp.yaw += (t.clientX - lastTouch.x) * 0.005 * fp.sens;
    fp.pitch = clamp(fp.pitch - (t.clientY - lastTouch.y) * 0.005 * fp.sens, -1.5, 1.5);
  }
  lastTouch = { x: t.clientX, y: t.clientY };
}, { passive: true });
document.querySelectorAll('#touch button').forEach((b) => {
  const k = b.dataset.k;
  const on = (e) => { e.preventDefault(); keys[k] = true; };
  const off = (e) => { e.preventDefault(); keys[k] = false; };
  b.addEventListener('touchstart', on, { passive: false }); b.addEventListener('touchend', off, { passive: false });
  b.addEventListener('mousedown', on); b.addEventListener('mouseup', off); b.addEventListener('mouseleave', off);
});
addEventListener('keydown', (e) => {
  if (e.target && e.target.tagName === 'INPUT') return;
  keys[e.code] = true;
  if (e.code === 'Tab') { e.preventDefault(); setMode(mode === 'exterior' ? 'interior' : 'exterior'); return; }
  if (mode === 'interior') {
    if (['Space', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(e.code)) e.preventDefault();
    if (e.code === 'KeyF') {
      fp.mode = fp.mode === 'walk' ? 'fly' : 'walk';
      if (fp.mode === 'walk') { const d = fp.up.clone().negate(); fp.pos.x = d.x * (R - EYE); fp.pos.y = d.y * (R - EYE); }
      refreshUI();
    }
    if (e.code === 'BracketRight') teleport('biome', (biomeAt(fp.pos.z) + 1) % BIOMES);
    if (e.code === 'BracketLeft') teleport('biome', (biomeAt(fp.pos.z) + BIOMES - 1) % BIOMES);
  } else {
    if (e.code === 'KeyC') toggleCut();
    if (e.code === 'KeyR') { controls.autoRotate = !controls.autoRotate; $('btnAuto').classList.toggle('on', controls.autoRotate); }
    if (e.code === 'KeyI') setMode('interior');
    if (e.code === 'Equal' || e.code === 'NumpadAdd') zoom(0.8);
    if (e.code === 'Minus' || e.code === 'NumpadSubtract') zoom(1.25);
  }
});
addEventListener('keyup', (e) => { keys[e.code] = false; });
addEventListener('blur', () => { for (const k in keys) keys[k] = false; });

/* ---------- UI ---------- */
const VIEWS = [
  ['全景', [5200, 2100, 5600], [0, 0, 0]],
  ['舰艏', [1800, 800, 3900], [0, 0, L / 2 + 120]],
  ['舰艉', [-2600, 1300, -5200], [0, 0, -L / 2 - 200]],
  ['俯视', [0, 7500, 1], [0, 0, 0]],
  ['冰盾', [2600, 900, 4600], [0, 0, L / 2 + 400]],
  ['引擎', [1900, 900, -4300], [0, 0, -L / 2 - 300]]
];
VIEWS.forEach(([name, p, t]) => {
  const b = document.createElement('button'); b.textContent = name;
  b.addEventListener('click', () => flyTo(new THREE.Vector3(...t), new THREE.Vector3(...p)));
  $('views').appendChild(b);
});
BIOME_ORDER.forEach((tIdx, i) => {
  const b = document.createElement('button');
  b.textContent = String(i + 1).padStart(2, '0') + ' ' + BIOME_TYPES[tIdx].name;
  b.title = '传送到生态区 ' + (i + 1);
  b.addEventListener('click', () => { if (mode !== 'interior') setMode('interior'); teleport('biome', i); });
  $('biomes').appendChild(b);
});
const HOTSPOTS = [
  { name: '冰盾', pos: new THREE.Vector3(0, 0, L / 2 + 400), view: [2600, 900, 4600] },
  { name: '舰艏', pos: new THREE.Vector3(0, 150, L / 2 + 60), view: [1800, 800, 3900] },
  { name: '居住圆柱 · 24 生态区', pos: new THREE.Vector3(0, R, 0), view: [2600, 1500, 900] },
  { name: '中央脊柱', pos: new THREE.Vector3(0, 120, L / 2 + 150), view: [900, 500, 3100] },
  { name: '推进段', pos: new THREE.Vector3(0, 0, -L / 2 - 300), view: [1900, 900, -4300] },
  { name: '散热翼', pos: new THREE.Vector3(870, 870, -L / 2 - 150), view: [2300, 1900, -3300] }
];
const labelEls = HOTSPOTS.map((h) => {
  const el = document.createElement('div'); el.className = 'hs'; el.textContent = h.name;
  el.addEventListener('click', () => flyTo(h.pos, new THREE.Vector3(...h.view)));
  $('labels').appendChild(el); return el;
});
const projV = new THREE.Vector3();
function updateLabels() {
  const show = mode === 'exterior';
  HOTSPOTS.forEach((h, i) => {
    const el = labelEls[i];
    if (!show) { el.style.display = 'none'; return; }
    projV.copy(h.pos).project(camera);
    if (projV.z > 1 || projV.z < -1 || Math.abs(projV.x) > 1.05 || Math.abs(projV.y) > 1.05) { el.style.display = 'none'; return; }
    el.style.display = 'block';
    el.style.transform = `translate(-50%,-50%) translate(${(projV.x * 0.5 + 0.5) * innerWidth}px,${(1 - (projV.y * 0.5 + 0.5)) * innerHeight}px)`;
  });
}

const mini = $('mini'), mctx = mini.getContext('2d'), miniBg = makeCanvas(260, 64);
{
  const g = miniBg.getContext('2d');
  BIOME_ORDER.forEach((t, i) => { g.fillStyle = BIOME_TYPES[t].base; g.fillRect(i * 260 / BIOMES, 0, 260 / BIOMES + 1, 64); });
  g.strokeStyle = 'rgba(0,0,0,.35)';
  for (let i = 0; i <= BIOMES; i++) { g.beginPath(); g.moveTo(i * 260 / BIOMES, 0); g.lineTo(i * 260 / BIOMES, 64); g.stroke(); }
}
function drawMini() {
  mctx.drawImage(miniBg, 0, 0);
  const x = (fp.pos.z + L / 2) / L * 260, th = Math.atan2(fp.pos.y, fp.pos.x), y = (th + Math.PI) / (2 * Math.PI) * 64;
  mctx.fillStyle = '#fff'; mctx.beginPath(); mctx.arc(x, y, 3, 0, 7); mctx.fill();
  mctx.strokeStyle = '#000'; mctx.stroke();
}
function updateStatus() {
  if (mode === 'exterior') {
    $('status').textContent = `外部视图 · 视距 ${Math.round(camera.position.distanceTo(controls.target))} m · 剖视${cutaway ? '开' : '关'}`;
  } else {
    const b = biomeAt(fp.pos.z);
    $('status').textContent = `内部 · 生态区 ${String(b + 1).padStart(2, '0')}「${BIOME_TYPES[BIOME_ORDER[b]].name}」· 轴向 ${(fp.pos.z + L / 2).toFixed(0)} m · ${fp.mode === 'walk' ? '行走' : '飞行'}`;
  }
}
function refreshUI() {
  const ext = mode === 'exterior';
  $('extUI').style.display = ext ? 'block' : 'none';
  $('intUI').style.display = ext ? 'none' : 'block';
  $('btnExt').classList.toggle('on', ext); $('btnInt').classList.toggle('on', !ext);
  $('btnWalk').classList.toggle('on', fp.mode === 'walk'); $('btnFly').classList.toggle('on', fp.mode === 'fly');
  document.body.classList.toggle('interior', !ext);
  $('hint').innerHTML = ext
    ? '左键拖动：旋转 · 滚轮：缩放 · 右键拖动：平移 · 点击标签：聚焦部位 · <b>Tab</b>：进入内部 · <b>C</b>：剖视'
    : '点击画面锁定鼠标 · <b>WASD</b> 移动 · <b>Shift</b> 加速 · <b>F</b> 行走/飞行 · <b>空格/E</b> 上升 · <b>Q</b> 下降 · <b>[ ]</b> 切换生态区 · <b>Tab</b> 返回外部';
  updateStatus();
}

$('btnExt').onclick = () => setMode('exterior');
$('btnInt').onclick = () => setMode('interior');
$('btnSpin').onclick = () => { spin = !spin; $('btnSpin').classList.toggle('on', spin); };
$('btnCut').onclick = toggleCut;
$('btnAuto').onclick = () => { controls.autoRotate = !controls.autoRotate; $('btnAuto').classList.toggle('on', controls.autoRotate); };
$('btnZoomIn').onclick = () => zoom(0.8);
$('btnZoomOut').onclick = () => zoom(1.25);
$('btnReset').onclick = () => { controls.autoRotate = false; $('btnAuto').classList.remove('on'); flyTo(new THREE.Vector3(0, 0, 0), new THREE.Vector3(5200, 2100, 5600)); };
$('btnWalk').onclick = () => { if (fp.mode !== 'walk') { fp.mode = 'walk'; const d = fp.up.clone().negate(); fp.pos.x = d.x * (R - EYE); fp.pos.y = d.y * (R - EYE); } refreshUI(); };
$('btnFly').onclick = () => { fp.mode = 'fly'; refreshUI(); };
$('btnHome').onclick = () => teleport('biome', 3);
$('btnSpine').onclick = () => teleport('spine');
$('btnBow').onclick = () => teleport('bow');
$('btnStern').onclick = () => teleport('stern');
$('sens').oninput = (e) => { fp.sens = parseFloat(e.target.value); };
$('btnInfo').onclick = () => $('info').classList.toggle('force');

addEventListener('resize', () => {
  renderer.setSize(innerWidth, innerHeight);
  camera.aspect = innerWidth / innerHeight; camera.updateProjectionMatrix();
});

/* ================= 主循环 ================= */
const clock = new THREE.Clock();
let fpsT = 0, fpsN = 0, uiT = 0, first = true;
function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.1), t = clock.elapsedTime;

  if (mode === 'exterior') {
    updateTween(dt);
    controls.update();
    if (spin) rot.rotation.z += OMEGA * dt;
    stars.rotation.y += dt * 0.0015;
  } else {
    updateFP(dt);
  }

  plumeMat.opacity = 0.34 + 0.06 * Math.sin(t * 19) + 0.03 * Math.sin(t * 47);
  plumes.forEach((p, i) => { const s = 1 + 0.05 * Math.sin(t * 23 + i * 1.7); p.scale.set(s, s, 1); });
  radMat.emissiveIntensity = 0.95 + 0.12 * Math.sin(t * 0.8);
  navLights.forEach((n) => { const on = Math.sin(t * 2.4 + n.phase * 6.283) > 0.72; n.m.material.color.copy(n.base).multiplyScalar(on ? 1 : 0.12); });

  for (let i = 0; i < DUST_N; i++) {
    let z = dustPos[i * 6 + 2] - 2600 * dt;
    if (z < -9000) z += 18000;
    dustPos[i * 6 + 2] = z; dustPos[i * 6 + 5] = z + dustLen[i];
  }
  dustGeo.attributes.position.needsUpdate = true;

  spokeInfo.forEach((sp, i) => {
    const r = 30 + ((t * 22 + sp.phase * 90) % 450);
    dummy.position.set(sp.c * r, sp.s * r, sp.z);
    upv.set(sp.c, sp.s, 0); dummy.quaternion.setFromUnitVectors(Y, upv);
    dummy.scale.set(1, 1, 1); dummy.updateMatrix(); carMesh.setMatrixAt(i, dummy.matrix);
  });
  carMesh.instanceMatrix.needsUpdate = true;

  updateLabels();
  uiT += dt;
  if (uiT > 0.2) { uiT = 0; updateStatus(); if (mode === 'interior') drawMini(); }

  renderer.render(scene, camera);
  if (first) { first = false; $('loading').style.display = 'none'; }
  fpsT += dt; fpsN++;
  if (fpsT > 0.5) { $('fps').textContent = (fpsN / fpsT).toFixed(0) + ' FPS'; fpsT = 0; fpsN = 0; }
}

/* ================= 自检（供测试使用） ================= */
function selfTest() {
  const r = {};
  const bb = new THREE.Box3().setFromObject(hull);
  r.hullSize = [bb.max.x - bb.min.x, bb.max.y - bb.min.y, bb.max.z - bb.min.z].map(v => Math.round(v));
  r.omega = +OMEGA.toFixed(4);
  r.rpm = +(OMEGA * 60 / (2 * Math.PI)).toFixed(2);
  r.biomes = BIOME_ORDER.length;
  r.trees = treeMesh.count; r.buildings = bldMesh.count; r.mountains = mtnMesh.count; r.rocks = rockMesh.count;
  r.triangles = renderer.info.render.triangles;
  const m0 = mode;
  setMode('interior'); r.interiorMode = mode === 'interior';
  const p0 = fp.pos.clone(); keys.KeyW = true; updateFP(0.016); keys.KeyW = false;
  r.movedInInterior = fp.pos.distanceTo(p0) > 0.01;
  setMode(m0);
  r.ok = r.hullSize[2] === 4000 && r.hullSize[0] === 1000 && r.biomes === 24 && r.interiorMode && r.movedInInterior;
  return r;
}
window.__aurora = { THREE, scene, camera, renderer, controls, setMode, teleport, toggleCut, selfTest, fp };

refreshUI();
animate();
</script>
</body>
</html>
```

---

## 运行方式

**推荐（本地静态服务器）**

```bash
# 在 aurora.html 所在目录
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/aurora.html
```

也可以直接双击打开，但部分浏览器对 `file://` 下的 ES 模块有限制，所以更推荐上面的方式。

**离线运行**（不依赖 CDN）

```bash
npm i three@0.160.0
```

然后把 importmap 里的两行改成：

```json
"three": "./node_modules/three/build/three.module.js",
"three/addons/": "./node_modules/three/examples/jsm/"
```

**国内网络**可把 `cdn.jsdelivr.net` 换成 `unpkg.com`（路径不变）。

---

## 测试说明

**外观**
- 打开后加载遮罩消失，标题显示「外部视图」，右上角有 FPS。
- 居住圆柱持续自转（1g 对应约 1.34 rpm），尾焰闪烁，航行灯闪烁，尘埃向后流动。

**外部交互**
- 左键拖动 360° 旋转；滚轮或「放大/缩小」按钮缩放；右键拖动平移。
- 点击「冰盾 / 舰艏 / 居住圆柱 / 中央脊柱 / 推进段 / 散热翼」标签，镜头聚焦到对应部位。
- 「剖视内部」：外壳变透明，可从外面看到 24 个生态区、树木、建筑、脊柱和太阳线。

**内部探索**
- 点「进入内部」或按 `Tab`；点击画面锁定鼠标，`WASD` 移动，`Shift` 加速。
- `F` 或「行走/飞行」切换；飞行时 `空格/E` 上升、`Q` 下降，可飞到中央脊柱和辐条电梯处。
- 左侧 24 个生态区按钮、`[` `]` 键、「中央脊柱/舰艏/舰艉」可传送；小地图上的白点显示当前位置。
- `Esc` 释放鼠标，`Tab` 返回外部。

**自动化自检**：浏览器控制台执行

```js
__aurora.selfTest()
```

应返回 `ok: true`，并包含 `hullSize: [1000, 1000, 4000]`、`biomes: 24`、树木/建筑数量等。若返回 `ok: false` 或控制台有报错，说明环境（WebGL、CDN）有问题。

---

## 还原度与可调项

- 已按公开设定还原：尺寸比例、旋转居住圆柱、24 生态区、中央脊柱与太阳线、舰艏冰盾、尾部推进段。
- 艺术化部分：散热翼、喷口数量与形状、外部灯光、舱内生态区的具体类型与排布。小说中的生态区名称我无法核对，所以用了通用类型名（森林、城市、湿地等），没有伪造原文名称。
- 想调整时，改文件顶部的 `R`（半径）、`L`（长度）、`BIOME_TYPES` / `BIOME_ORDER`（生态区）即可，舱内内容会随之重新生成。

如果你能提供小说的作者或文本片段，我可以据此修正舰体外形和内部布局。