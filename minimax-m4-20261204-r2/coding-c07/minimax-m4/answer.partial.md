## 交付物

单个文件 `globe.html`（Three.js r160 + importmap + ESM）。包含：真实地球纹理（昼、夜间灯光、法线、海洋高光、云层）、大气光晕、日夜分界线、国家热力着色（Natural Earth 边界）、约 160 个城市发光标记、约 1700 条流动航线弧线、控制面板、时间轴播放、悬停/点击交互。

> 数据说明：GDP / 人口 / 人均 GDP 是按世界银行公开数据量级整理的**近似值**（8 个锚点年份，之间插值）；航班量由内置航线网络**模拟**生成，不是真实航班数据。界面右下角有同样的说明。

## 完整代码（globe.html）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>3D 数据可视化地球仪 · Three.js</title>
<style>
:root{--bg:#02050c;--panel:rgba(8,14,27,.80);--line:rgba(130,175,255,.18);--text:#dce7ff;--muted:#8ea2c7;--accent:#4cc9f0;--warm:#ffd166}
*{box-sizing:border-box}
html,body{margin:0;height:100%;overflow:hidden;background:var(--bg);color:var(--text);font:13px/1.5 system-ui,-apple-system,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei","Noto Sans SC",sans-serif;-webkit-font-smoothing:antialiased}
#globe{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;cursor:grab;outline:none}
#globe.dragging{cursor:grabbing}
#globe.pointer{cursor:pointer}
#labels{position:fixed;inset:0;pointer-events:none;overflow:hidden}
.city-label{position:absolute;left:0;top:0;display:none;padding:0 6px;font-size:11px;line-height:16px;white-space:nowrap;color:#eef6ff;background:rgba(5,10,22,.55);border:1px solid rgba(150,195,255,.28);border-radius:9px;text-shadow:0 1px 2px #000;will-change:transform}
.city-label.on{display:block}
.title{position:fixed;left:20px;top:16px;pointer-events:none}
.title h1{margin:0;font-size:20px;font-weight:650;letter-spacing:.5px}
.title p{margin:2px 0 0;color:var(--muted);font-size:12px}
#yearBig{position:fixed;left:22px;bottom:44px;font-size:56px;font-weight:700;letter-spacing:2px;line-height:1;color:rgba(220,235,255,.92);text-shadow:0 0 24px rgba(76,201,240,.45);pointer-events:none;font-variant-numeric:tabular-nums}
.hint{position:fixed;left:22px;bottom:16px;color:var(--muted);font-size:12px;pointer-events:none}
#panel{position:fixed;top:14px;right:14px;bottom:14px;width:340px;overflow-y:auto;padding:12px 16px 16px;background:var(--panel);border:1px solid var(--line);border-radius:16px;backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);scrollbar-width:thin;scrollbar-color:rgba(140,180,255,.3) transparent}
#panel section{padding:10px 0 12px;border-bottom:1px solid rgba(130,175,255,.1)}
#panel section:last-child{border-bottom:0;padding-bottom:0}
#panel h3{margin:0 0 8px;font-size:12px;font-weight:600;color:var(--muted);letter-spacing:1px;display:flex;align-items:baseline;justify-content:space-between}
#panel h3 small{font-weight:400;letter-spacing:0;opacity:.8}
button,select,input{font:inherit;color:inherit}
button{cursor:pointer}
.seg{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.seg button,.chips button,.mini{background:rgba(120,160,255,.08);border:1px solid var(--line);border-radius:9px;padding:6px 4px;color:var(--text);transition:background .15s,border-color .15s,color .15s}
.seg button:hover,.chips button:hover,.mini:hover{background:rgba(120,160,255,.18)}
.seg button.on{background:linear-gradient(180deg,rgba(76,201,240,.35),rgba(76,201,240,.18));border-color:rgba(76,201,240,.7);color:#fff}
.stat{display:flex;justify-content:space-between;align-items:baseline;margin-top:10px;color:var(--muted)}
.stat b{color:var(--warm);font-size:15px;font-variant-numeric:tabular-nums}
.timeline{display:flex;align-items:center;gap:8px}
.icon{flex:none;width:34px;height:34px;border-radius:50%;border:1px solid rgba(76,201,240,.6);background:rgba(76,201,240,.16);color:#fff;font-size:13px;line-height:1}
.icon:hover{background:rgba(76,201,240,.32)}
input[type=range]{flex:1;min-width:0;accent-color:var(--accent);height:22px}
select{background:rgba(20,30,55,.9);border:1px solid var(--line);border-radius:8px;padding:4px 6px}
.ticks{display:flex;justify-content:space-between;color:var(--muted);font-size:11px;margin-top:2px;padding:0 2px}
#legendBar{height:10px;border-radius:5px;border:1px solid rgba(255,255,255,.15)}
.legend-ends{display:flex;justify-content:space-between;color:var(--muted);font-size:11px;margin-top:4px}
#rankList{list-style:none;margin:10px 0 0;padding:0;display:grid;gap:5px}
#rankList li{display:grid;grid-template-columns:92px 1fr 100px;align-items:center;gap:8px;font-size:12px}
#rankList .nm{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#rankList .bar{height:6px;border-radius:3px;background:rgba(120,160,255,.12);overflow:hidden}
#rankList .bar i{display:block;height:100%;border-radius:3px}
#rankList b{text-align:right;font-weight:500;font-variant-numeric:tabular-nums;white-space:nowrap}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chips button{padding:4px 10px;font-size:12px}
.chips button.on{background:rgba(76,201,240,.22);border-color:rgba(76,201,240,.6);color:#fff}
.row{display:flex;align-items:center;gap:8px;margin-top:10px}
.row label{flex:none;width:58px;color:var(--muted)}
.row .val{flex:none;width:38px;text-align:right;font-variant-numeric:tabular-nums;color:var(--muted)}
.mini{padding:4px 10px;font-size:12px;margin-left:auto}
.note{color:var(--muted);font-size:11.5px;line-height:1.65}
.note b{color:var(--text);font-weight:600}
#tooltip{position:fixed;left:0;top:0;z-index:20;min-width:190px;max-width:300px;padding:9px 11px;background:rgba(6,11,22,.92);border:1px solid rgba(130,190,255,.35);border-radius:10px;pointer-events:none;box-shadow:0 8px 28px rgba(0,0,0,.45);font-size:12px;will-change:transform}
.tt-title{font-weight:650;font-size:13px;margin-bottom:5px;color:#fff}
.tt-title small{font-weight:400;color:var(--muted);font-size:11px;margin-left:4px}
.tt-row{display:flex;justify-content:space-between;gap:14px;color:var(--muted);line-height:1.75}
.tt-row b{color:var(--text);font-weight:500;text-align:right}
.tt-hint{margin-top:5px;color:var(--accent);font-size:11px}
#cityCard{position:fixed;left:20px;top:84px;z-index:15;width:300px;padding:14px 16px 12px;background:rgba(8,14,27,.9);border:1px solid rgba(130,190,255,.35);border-radius:14px;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);box-shadow:0 12px 40px rgba(0,0,0,.5)}
.close{position:absolute;right:8px;top:6px;width:26px;height:26px;border-radius:50%;border:0;background:transparent;color:var(--muted);font-size:18px;line-height:1}
.close:hover{background:rgba(120,160,255,.18);color:#fff}
.card-title{font-size:18px;font-weight:700;color:#fff}
.card-title small{font-size:12px;font-weight:400;color:var(--muted);margin-left:6px}
.card-sub{color:var(--muted);font-size:12px;margin-top:2px}
.card-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px 12px;margin:12px 0 10px}
.card-grid label{display:block;color:var(--muted);font-size:11px}
.card-grid b{font-weight:600;font-size:13px;font-variant-numeric:tabular-nums}
.card-sub2{color:var(--muted);font-size:11px;border-top:1px solid rgba(130,175,255,.14);padding-top:8px}
#cRoutes{list-style:none;margin:6px 0 0;padding:0;display:grid;gap:3px;font-size:12px}
#cRoutes li{display:flex;justify-content:space-between;gap:10px}
#cRoutes em{font-style:normal;color:var(--muted);font-size:11px}
#cRoutes b{font-weight:500;color:var(--warm);font-variant-numeric:tabular-nums;white-space:nowrap}
#toast{position:fixed;left:50%;bottom:26px;transform:translate(-50%,20px);z-index:40;max-width:min(560px,90vw);padding:9px 14px;background:rgba(60,20,20,.92);border:1px solid rgba(255,150,120,.5);border-radius:10px;color:#ffe2d6;font-size:12.5px;opacity:0;pointer-events:none;transition:opacity .3s,transform .3s}
#toast.show{opacity:1;transform:translate(-50%,0)}
#loading{position:fixed;inset:0;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;background:var(--bg);transition:opacity .6s}
#loading.hide{opacity:0;pointer-events:none}
.spinner{width:38px;height:38px;border-radius:50%;border:3px solid rgba(76,201,240,.2);border-top-color:var(--accent);animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
#loadingText{color:var(--muted);max-width:80vw;text-align:center}
#loadingText.error{color:#ffb4a2}
.hidden{display:none!important}
@media (max-width:860px){
  #panel{top:auto;left:0;right:0;bottom:0;width:auto;max-height:46vh;border-radius:16px 16px 0 0;padding:10px 14px 14px}
  .title{left:14px;top:10px}.title h1{font-size:16px}.title p{display:none}
  #yearBig{font-size:34px;left:14px;bottom:calc(46vh + 14px)}
  .hint{display:none}
  #cityCard{left:10px;right:10px;top:48px;width:auto}
}
</style>

<!-- importmap：three 核心与 addons 均来自同一版本（r160）的 ESM 构建 -->
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>
</head>
<body>
<canvas id="globe" tabindex="0" aria-label="3D 地球"></canvas>
<div id="labels"></div>

<div class="title">
  <h1>全球数据可视化地球仪</h1>
  <p>Three.js · 真实地球纹理 · 1960–2023</p>
</div>

<div id="yearBig">2023</div>
<div class="hint">拖拽旋转 · 滚轮缩放 · 点击城市查看详情 · 悬停航线或国家查看数据</div>

<aside id="panel">
  <section>
    <h3>数据指标</h3>
    <div class="seg" id="metricSeg">
      <button data-m="gdp" class="on">GDP</button>
      <button data-m="pop">人口</button>
      <button data-m="gdpPc">人均 GDP</button>
      <button data-m="flights">航班量</button>
    </div>
    <div class="stat"><span id="statLabel">样本合计</span><b id="statValue">—</b></div>
  </section>

  <section>
    <h3>时间轴</h3>
    <div class="timeline">
      <button id="playBtn" class="icon" title="播放 / 暂停" aria-label="播放">▶</button>
      <input id="yearRange" type="range" min="1960" max="2023" step="1" value="2023" aria-label="年份">
      <select id="speedSel" title="播放速度" aria-label="播放速度">
        <option value="2">慢</option><option value="5" selected>中</option><option value="10">快</option>
      </select>
    </div>
    <div class="ticks"><span>1960</span><span>1980</span><span>2000</span><span>2023</span></div>
  </section>

  <section>
    <h3><span>图例 · <span id="legendName">GDP</span></span><small id="legendNote">对数刻度</small></h3>
    <div id="legendBar"></div>
    <div class="legend-ends"><span id="legendMin"></span><span id="legendMax"></span></div>
    <ol id="rankList"></ol>
  </section>

  <section>
    <h3>图层与显示</h3>
    <div class="chips" id="layerChips">
      <button data-k="heat" class="on">国家热力</button>
      <button data-k="cities" class="on">城市标记</button>
      <button data-k="routes" class="on">航线</button>
      <button data-k="labels" class="on">城市标签</button>
      <button data-k="clouds" class="on">云层</button>
      <button data-k="dayNight" class="on">昼夜 / 灯光</button>
      <button data-k="autoRotate" class="on">地球自转</button>
    </div>
    <div class="row"><label for="sunRange">太阳方位</label><input id="sunRange" type="range" min="0" max="360" step="1" value="260"><span id="sunVal" class="val">260°</span></div>
    <div class="row"><label for="rotSel">自转速度</label>
      <select id="rotSel"><option value="0.8">慢</option><option value="2" selected>中</option><option value="5">快</option></select>
      <button id="resetBtn" class="mini">重置视角</button>
    </div>
  </section>

  <section class="note">
    <b>数据说明</b><br>
    GDP / 人口 / 人均 GDP：按世界银行公开数据量级整理的<b>近似值</b>（锚点年份 1960/70/80/90/2000/10/20/23，之间插值），仅供演示。<br>
    航班量：由内置航线网络<b>模拟</b>生成（以 2019 年为基准，按全球航空客流指数随年份缩放），并非真实航班数据。<br>
    边界：Natural Earth（公有领域）。纹理：NASA Blue Marble / three.js 示例纹理。
  </section>
</aside>

<div id="tooltip" class="hidden"></div>

<div id="cityCard" class="hidden">
  <button id="cardClose" class="close" aria-label="关闭">×</button>
  <div class="card-title"><span id="cZh"></span><small id="cEn"></small></div>
  <div class="card-sub" id="cSub"></div>
  <div class="card-grid">
    <div><label>坐标</label><b id="cCoord"></b></div>
    <div><label>都市圈人口</label><b id="cPop"></b></div>
    <div><label>通航城市</label><b id="cLinks"></b></div>
    <div><label>周航班量</label><b id="cFlights"></b></div>
  </div>
  <div class="card-sub2">主要航线 · <span id="cYear"></span></div>
  <ul id="cRoutes"></ul>
</div>

<div id="toast"></div>
<div id="loading"><div class="spinner"></div><div id="loadingText">正在加载地球纹理与国家边界…</div></div>
<noscript>需要启用 JavaScript 与 WebGL。</noscript>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

/* =====================================================================
 * 0. 工具函数
 * ===================================================================== */
const $ = (id) => document.getElementById(id);
const DEG = Math.PI / 180, TAU = Math.PI * 2;
const clamp = (v, a, b) => (v < a ? a : v > b ? b : v);
const lerp = (a, b, t) => a + (b - a) * t;
const smoothstep = (a, b, x) => { const t = clamp((x - a) / (b - a), 0, 1); return t * t * (3 - 2 * t); };
const hash1 = (n) => { const s = Math.sin(n * 127.1 + 311.7) * 43758.5453123; return s - Math.floor(s); };
const isMobile = /Android|iPhone|iPad|iPod|Mobile/i.test(navigator.userAgent);
const fmtInt = (v) => Math.round(v).toLocaleString('en-US');

function fmtBig(v) {
  if (v == null || !isFinite(v)) return '—';
  const a = Math.abs(v);
  if (a >= 1e12) return (v / 1e12).toFixed(2) + ' 万亿';
  if (a >= 1e8) return (v / 1e8).toFixed(2) + ' 亿';
  if (a >= 1e4) return (v / 1e4).toFixed(1) + ' 万';
  return v.toFixed(0);
}
function fmtDur(h) {
  const H = Math.floor(h), M = Math.round((h - H) * 60);
  return H > 0 ? `${H}h${String(M).padStart(2, '0')}m` : `${M}m`;
}
/* 经纬度 → 球面坐标（与 SphereGeometry 的 UV 朝向一致：lon=0 → +X，lon=-90 → +Z） */
function lonLatToVec3(lon, lat, r = 1, out = new THREE.Vector3()) {
  const p = lon * DEG, t = lat * DEG;
  return out.set(Math.cos(t) * Math.cos(p), Math.sin(t), -Math.cos(t) * Math.sin(p)).multiplyScalar(r);
}
function toast(msg, ms = 6000) {
  const el = $('toast');
  el.textContent = msg; el.classList.add('show');
  clearTimeout(toast._t); toast._t = setTimeout(() => el.classList.remove('show'), ms);
}
function fatal(msg) {
  $('loading').classList.remove('hide');
  $('loadingText').textContent = msg; $('loadingText').classList.add('error');
  const sp = document.querySelector('.spinner'); if (sp) sp.style.display = 'none';
}
const hideLoading = () => $('loading').classList.add('hide');

/* =====================================================================
 * 1. 内置数据
 *    国家：ISO3|中文名|GDP(十亿美元)|人口(百万)，锚点年见 ANCHORS，'_' 表示缺失
 * ===================================================================== */
const ANCHORS = [1960, 1970, 1980, 1990, 2000, 2010, 2020, 2023];
const YEAR_MIN = 1960, YEAR_MAX = 2023;

const COUNTRY_RAW = `
CHN|中国|59.7,92.6,191.1,394.6,1211.3,6087.2,14687.7,17794.8|667,818,981,1135,1263,1338,1411,1410
JPN|日本|44.3,212.6,1105.6,3132.8,4968.4,5759.1,5055.6,4212.9|92.5,104.3,116.8,123.5,126.8,128.1,126.3,124.5
KOR|韩国|3.96,9.0,65.5,283.4,576.2,1144.5,1644.7,1760.9|25.3,32.2,38.1,42.9,47.0,49.6,51.8,51.7
TWN|中国台湾|3.9,12.0,42.0,164.0,331.0,446.0,673.0,755.0|10.7,14.6,17.8,20.3,22.2,23.1,23.6,23.4
HKG|中国香港|1.0,3.8,28.9,76.9,171.7,228.6,344.1,407.8|3.08,3.96,5.06,5.70,6.66,7.05,7.48,7.53
MAC|中国澳门|_,_,_,2.6,5.4,22.6,26.0,47.0|0.17,0.25,0.32,0.35,0.43,0.54,0.68,0.70
MNG|蒙古|0.3,0.6,1.3,2.9,1.1,7.2,13.1,21.9|0.96,1.28,1.66,2.18,2.39,2.71,3.29,3.48
AUS|澳大利亚|18.6,41.2,150.0,311.0,415.2,1148.6,1356.2,1728.0|10.3,12.5,14.7,17.1,19.0,22.0,25.7,26.6
NZL|新西兰|5.2,6.6,23.5,45.4,52.6,146.3,212.5,253.5|2.37,2.82,3.11,3.37,3.86,4.35,5.09,5.22
PNG|巴布亚新几内亚|0.2,0.3,2.3,3.2,3.9,11.7,23.6,31.7|1.97,2.48,3.10,3.86,4.81,6.03,7.55,8.03
FJI|斐济|0.1,0.2,0.6,1.3,1.7,3.4,5.0,5.8|0.39,0.52,0.63,0.73,0.81,0.86,0.89,0.94
SLB|所罗门群岛|_,_,0.2,0.3,0.4,0.7,1.5,1.7|0.12,0.16,0.23,0.31,0.41,0.53,0.70,0.76
VUT|瓦努阿图|_,_,0.1,0.2,0.3,0.7,1.0,1.2|0.06,0.09,0.12,0.15,0.19,0.24,0.30,0.33
WSM|萨摩亚|_,_,0.1,0.2,0.3,0.7,0.9,1.0|0.11,0.14,0.16,0.18,0.20,0.21,0.22,0.23
TON|汤加|_,_,0.05,0.1,0.2,0.4,0.5,0.5|0.06,0.09,0.09,0.10,0.10,0.11,0.11,0.11
KIR|基里巴斯|0.02,0.03,0.05,0.07,0.07,0.15,0.2,0.3|0.04,0.05,0.06,0.07,0.08,0.10,0.12,0.13
FSM|密克罗尼西亚|_,_,0.1,0.15,0.2,0.3,0.4,0.5|0.04,0.06,0.08,0.10,0.11,0.11,0.11,0.11
MHL|马绍尔群岛|_,_,0.05,0.1,0.1,0.15,0.2,0.3|0.02,0.02,0.03,0.05,0.05,0.05,0.05,0.05
PLW|帕劳|_,_,0.05,0.1,0.15,0.2,0.25,0.3|0.01,0.01,0.01,0.02,0.02,0.02,0.02,0.02
PYF|法属波利尼西亚|_,_,0.7,1.3,1.8,4.5,5.8,6.1|0.08,0.11,0.15,0.19,0.24,0.27,0.28,0.31
NCL|新喀里多尼亚|_,_,0.9,2.5,2.7,9.4,9.6,9.6|0.08,0.11,0.14,0.17,0.21,0.25,0.27,0.29
GUM|关岛|_,_,0.6,1.0,1.6,3.2,5.8,6.9|0.07,0.09,0.11,0.13,0.16,0.16,0.17,0.17
MMR|缅甸|1.3,2.0,6.0,5.2,8.9,49.5,78.7,68.0|21.0,26.4,33.0,41.3,46.7,50.6,53.7,54.6
THA|泰国|2.76,7.1,32.3,85.3,126.4,341.1,500.5,514.9|27.4,36.9,47.4,56.6,63.0,68.3,71.5,71.8
LAO|老挝|0.1,0.2,0.4,0.9,1.7,7.1,15.9,16.0|2.12,2.69,3.25,4.13,5.29,6.24,7.38,7.63
KHM|柬埔寨|0.5,0.7,0.9,0.9,3.7,11.3,25.8,45.2|5.72,6.94,8.48,9.97,12.1,14.4,16.3,17.1
VNM|越南|4.1,6.4,14.9,24.7,39.0,147.2,346.6,433.7|32.7,42.7,53.7,66.0,79.9,88.0,96.6,99.5
MYS|马来西亚|2.4,4.3,26.8,44.0,93.8,255.0,337.5,439.7|8.16,10.8,13.8,17.9,23.2,28.2,33.2,35.1
SGP|新加坡|0.7,1.9,12.0,37.7,96.1,240.0,348.4,501.4|1.63,2.07,2.41,3.05,4.03,5.08,5.69,5.92
BRN|文莱|0.1,0.2,4.9,3.5,6.0,12.4,12.0,15.9|0.08,0.13,0.19,0.26,0.33,0.39,0.44,0.46
IDN|印度尼西亚|18.6,30.0,78.0,114.4,165.5,755.1,1059.1,1371.2|87.8,114.8,148.2,182.2,216.1,244.0,271.9,277.5
PHL|菲律宾|6.7,7.4,36.8,49.0,83.7,208.4,361.8,471.5|26.3,35.8,47.4,61.9,78.0,94.6,112.2,115.6
TLS|东帝汶|_,_,_,_,0.4,0.9,1.9,2.2|0.5,0.6,0.6,0.7,0.9,1.1,1.3,1.4
IND|印度|37.0,62.4,186.3,320.9,468.4,1675.6,2671.6,3549.9|450,555,698,873,1056,1234,1396,1438
PAK|巴基斯坦|4.6,10.0,23.7,40.0,82.0,177.4,300.4,337.9|44.9,59.3,80.6,115.4,154.4,194.5,227.2,240.5
BGD|孟加拉国|4.3,6.2,18.1,31.6,53.4,115.3,373.9,437.4|50.4,65.0,81.5,107.1,129.2,148.4,167.4,173.0
LKA|斯里兰卡|1.4,2.3,4.0,8.0,16.3,56.7,81.4,84.4|9.9,12.5,15.0,17.2,18.8,20.2,21.9,22.0
NPL|尼泊尔|0.5,0.9,1.9,3.1,5.7,16.0,33.4,44.2|10.1,11.4,14.4,19.6,24.5,27.0,30.9,31.1
BTN|不丹|0.01,0.03,0.1,0.3,0.4,1.6,2.4,3.1|0.22,0.29,0.41,0.53,0.59,0.71,0.79,0.79
MDV|马尔代夫|0.01,0.02,0.05,0.2,0.6,2.3,4.6,7.2|0.09,0.12,0.16,0.22,0.28,0.37,0.52,0.52
AFG|阿富汗|0.5,1.2,3.6,3.6,3.5,15.9,20.1,17.2|8.9,11.1,13.4,12.4,20.1,28.2,39.0,41.5
KAZ|哈萨克斯坦|_,_,_,26.9,18.3,148.0,171.1,261.4|_,_,_,16.3,14.9,16.3,18.8,19.9
UZB|乌兹别克斯坦|_,_,_,13.4,13.8,49.7,60.2,100.9|_,_,_,20.5,24.7,28.6,34.2,36.4
TKM|土库曼斯坦|_,_,_,16.9,4.9,22.6,45.2,81.9|_,_,_,3.7,4.5,5.3,6.3,6.5
KGZ|吉尔吉斯斯坦|_,_,_,9.3,1.4,4.9,7.8,15.2|_,_,_,4.4,4.9,5.4,6.6,7.1
TJK|塔吉克斯坦|_,_,_,7.7,0.9,5.6,8.1,13.0|_,_,_,5.3,6.2,7.6,9.3,10.1
TUR|土耳其|14.0,24.2,68.8,150.7,274.3,776.5,720.3,1118.6|27.4,35.3,44.0,54.0,64.1,72.3,84.1,85.3
IRN|伊朗|4.4,11.3,93.4,116.0,110.0,486.5,239.7,434.8|21.9,28.4,39.3,56.2,65.6,75.4,87.3,89.8
IRQ|伊拉克|1.5,4.3,48.0,48.5,36.6,138.5,180.9,250.8|7.3,9.9,13.7,18.1,24.6,30.8,39.3,42.2
SAU|沙特阿拉伯|12.6,28.4,164.3,117.3,189.5,528.2,734.3,1067.6|4.1,5.8,9.6,16.0,21.5,29.4,36.0,36.9
ARE|阿联酋|1.2,4.7,43.5,51.0,104.3,290.4,358.9,514.1|0.12,0.25,1.0,1.8,3.5,8.5,9.3,10.6
QAT|卡塔尔|_,0.3,7.8,7.4,17.8,125.1,144.4,244.7|0.05,0.11,0.22,0.48,0.59,1.86,2.76,2.98
KWT|科威特|2.9,3.7,28.6,18.5,37.7,115.9,105.9,161.8|0.3,0.75,1.37,2.1,1.95,2.99,4.36,4.82
BHR|巴林|0.2,0.4,3.1,4.2,9.0,25.7,34.6,46.8|0.15,0.22,0.36,0.49,0.66,1.21,1.48,1.58
OMN|阿曼|0.5,0.6,6.3,12.4,21.3,58.6,63.4,114.7|0.54,0.72,1.15,1.8,2.4,3.0,4.5,5.1
YEM|也门|_,_,_,12.4,10.7,30.9,21.6,21.6|5.5,6.8,8.5,12.4,18.6,24.7,32.3,35.2
SYR|叙利亚|0.9,1.8,13.0,12.3,19.9,60.7,18.0,19.9|4.6,6.3,8.9,12.4,16.4,22.3,21.0,23.6
JOR|约旦|0.6,0.8,3.9,4.2,8.5,26.4,43.4,53.6|0.93,1.5,2.2,3.5,4.8,7.2,10.2,11.3
LBN|黎巴嫩|0.9,1.5,4.1,2.8,16.6,38.4,31.7,22.4|1.8,2.3,2.8,2.8,3.2,4.1,5.7,5.4
ISR|以色列|2.4,6.9,23.3,59.4,132.3,238.3,413.3,513.6|2.1,3.0,3.9,4.7,6.3,7.6,9.2,9.8
PSE|巴勒斯坦|_,_,_,1.8,4.1,9.7,15.5,17.4|1.1,1.1,1.5,2.0,2.9,3.6,4.8,5.4
EGY|埃及|6.0,9.0,22.9,43.1,100.0,219.1,365.3,380.0|27.0,35.0,44.0,57.2,71.4,87.3,107.5,114.5
LBY|利比亚|0.5,3.9,35.4,28.9,38.3,75.4,21.8,48.2|1.4,2.0,3.0,4.4,5.4,6.2,6.7,7.3
TUN|突尼斯|0.9,1.4,8.7,12.3,21.5,44.1,39.2,53.3|4.2,5.1,6.4,8.2,9.7,10.6,11.9,12.5
DZA|阿尔及利亚|2.7,4.9,42.3,62.0,54.8,177.2,164.9,247.6|11.0,14.5,19.3,25.8,31.0,36.0,43.9,46.2
MAR|摩洛哥|2.0,4.0,18.9,29.2,38.9,93.2,121.4,152.4|12.3,16.0,20.0,24.8,28.6,32.3,36.7,38.1
ZAF|南非|8.4,18.4,83.8,116.0,151.2,417.3,337.6,377.8|17.1,22.1,29.5,37.8,45.7,51.8,58.8,62.0
NGA|尼日利亚|4.2,12.4,64.2,54.0,69.4,361.2,432.2,362.8|45.1,56.0,73.4,95.3,122.9,160.9,208.3,227.9
ETH|埃塞俄比亚|1.8,2.5,5.0,12.1,8.2,29.9,107.6,163.7|22.2,28.4,35.1,47.9,67.0,89.2,117.2,126.5
KEN|肯尼亚|0.79,1.6,7.3,8.6,12.7,45.4,100.7,109.0|8.1,11.4,16.3,23.4,31.9,41.5,52.0,55.1
TZA|坦桑尼亚|0.7,1.3,4.1,4.3,12.9,32.4,62.4,80.9|10.0,13.6,18.7,25.4,34.4,44.3,58.1,66.6
UGA|乌干达|0.5,1.3,1.2,4.3,6.2,20.2,37.7,55.6|6.8,9.5,12.6,17.5,24.0,32.4,44.4,49.9
RWA|卢旺达|0.1,0.2,1.2,2.6,2.2,5.8,10.2,14.7|2.9,3.8,5.1,7.2,8.2,10.0,13.1,14.1
BDI|布隆迪|0.1,0.2,0.9,1.1,0.7,2.0,3.1,3.8|2.3,2.8,3.5,5.4,6.3,8.2,11.0,12.0
GHA|加纳|1.2,2.2,4.5,6.5,7.7,32.2,70.9,76.6|6.7,8.8,11.4,15.4,19.7,25.5,32.2,34.1
CIV|科特迪瓦|0.6,1.4,10.2,11.8,10.7,26.4,61.4,86.9|3.6,5.4,8.5,12.4,16.8,22.4,28.2,31.1
SEN|塞内加尔|0.6,0.9,2.6,3.7,4.7,12.9,24.5,33.7|3.2,4.3,5.8,7.5,9.8,12.7,16.3,18.2
MLI|马里|0.3,0.4,1.8,2.7,2.9,9.4,17.5,21.7|5.4,6.2,7.2,8.5,11.2,15.1,21.1,24.0
BFA|布基纳法索|0.3,0.4,1.7,3.1,2.9,9.0,17.9,21.9|4.6,5.6,6.9,8.8,11.7,15.6,21.5,23.8
NER|尼日尔|0.2,0.4,2.5,3.5,2.2,5.7,13.7,18.8|3.4,4.5,6.0,7.8,11.6,16.6,24.3,27.2
TCD|乍得|0.2,0.3,1.0,1.7,1.4,10.7,10.8,13.5|3.0,3.6,4.5,5.8,8.3,11.9,16.6,19.3
CMR|喀麦隆|0.6,1.1,6.7,11.2,10.1,26.1,40.8,49.8|5.2,6.5,8.8,12.0,15.5,20.3,26.5,29.1
COG|刚果（布）|0.2,0.3,2.1,2.8,3.2,12.0,12.1,15.5|1.0,1.3,1.8,2.4,3.1,4.1,5.7,6.2
COD|刚果（金）|0.4,0.9,2.1,9.3,19.1,21.6,48.7,66.4|15.3,20.1,26.4,36.0,48.6,66.4,92.9,105.6
AGO|安哥拉|2.0,3.1,5.9,11.3,9.1,83.8,53.6,85.0|5.4,6.4,8.2,11.8,16.4,23.4,33.4,37.8
GAB|加蓬|0.2,0.4,3.9,5.5,5.1,14.4,15.2,20.9|0.5,0.6,0.8,1.0,1.3,1.7,2.2,2.5
GNQ|赤道几内亚|0.03,0.05,0.1,0.1,1.1,12.5,10.0,12.4|0.25,0.3,0.35,0.4,0.6,0.9,1.4,1.6
CAF|中非|0.1,0.2,0.6,0.9,0.9,2.0,2.4,2.8|1.5,1.8,2.3,3.0,3.8,4.8,5.7,6.2
SDN|苏丹|1.2,1.7,5.0,12.4,12.4,51.7,27.0,26.9|7.5,10.1,14.1,20.0,26.3,34.5,44.4,49.4
SSD|南苏丹|_,_,_,_,_,15.2,6.5,7.2|_,_,_,_,_,9.2,11.1,12.2
ERI|厄立特里亚|_,_,_,0.6,0.6,1.2,2.1,2.5|0.8,1.1,1.5,2.1,2.9,3.5,3.9,4.2
DJI|吉布提|0.03,0.06,0.2,0.4,0.6,1.1,2.4,4.1|0.08,0.16,0.36,0.58,0.74,0.89,1.1,1.15
SOM|索马里|0.2,0.3,0.6,0.9,2.1,5.7,6.9,12.1|2.8,3.7,5.1,7.1,8.7,12.0,16.5,18.7
MOZ|莫桑比克|0.5,0.8,2.0,2.5,3.9,10.1,14.0,22.9|7.6,9.5,11.9,13.6,17.8,23.5,31.2,34.6
MWI|马拉维|0.2,0.3,1.2,2.4,2.4,5.4,11.2,13.1|3.7,4.6,6.2,9.4,11.3,14.5,19.7,22.2
ZMB|赞比亚|0.7,1.3,3.8,3.3,3.6,20.3,18.1,28.3|3.1,4.2,5.8,8.0,10.5,13.6,18.9,21.1
ZWE|津巴布韦|1.0,1.9,7.7,8.8,6.7,12.0,21.9,35.2|3.8,5.2,7.2,10.4,12.5,13.3,15.7,16.9
BWA|博茨瓦纳|0.04,0.1,0.7,3.0,4.9,12.8,15.8,21.4|0.5,0.6,0.9,1.3,1.7,2.0,2.3,2.5
NAM|纳米比亚|0.2,0.4,1.5,2.8,3.9,11.3,10.6,13.4|0.6,0.8,1.1,1.4,1.8,2.1,2.4,2.7
LSO|莱索托|0.04,0.07,0.4,0.6,0.9,2.4,2.2,2.4|0.7,0.9,1.2,1.6,1.9,2.0,2.1,2.2
SWZ|斯威士兰|0.05,0.1,0.4,1.1,1.5,4.5,4.1,4.9|0.3,0.4,0.5,0.8,1.0,1.2,1.2,1.2
MUS|毛里求斯|0.1,0.2,1.2,2.7,4.7,10.0,11.4,16.4|0.66,0.83,0.97,1.09,1.17,1.25,1.27,1.26
MDG|马达加斯加|0.5,0.6,2.0,3.1,3.9,9.9,13.0,16.5|5.1,6.4,8.6,11.9,16.4,21.7,28.4,31.1
COM|科摩罗|0.02,0.03,0.1,0.3,0.4,0.9,1.2,1.5|0.19,0.24,0.33,0.44,0.54,0.71,0.83,0.87
SYC|塞舌尔|_,_,0.1,0.3,0.6,1.0,1.2,2.2|0.04,0.05,0.06,0.07,0.08,0.09,0.10,0.11
CPV|佛得角|0.01,0.03,0.1,0.3,0.5,1.7,1.7,2.6|0.2,0.27,0.32,0.36,0.45,0.52,0.56,0.60
STP|圣多美和普林西比|_,_,0.05,0.1,0.1,0.3,0.5,0.75|0.06,0.07,0.09,0.12,0.14,0.17,0.21,0.23
GMB|冈比亚|0.03,0.05,0.2,0.3,0.4,1.3,1.8,2.6|0.37,0.46,0.6,0.86,1.2,1.7,2.4,2.8
GIN|几内亚|0.2,0.3,1.1,2.7,3.7,6.9,15.7,25.4|3.6,4.5,5.6,7.1,8.9,11.0,13.5,14.8
GNB|几内亚比绍|0.03,0.04,0.1,0.2,0.4,0.8,1.4,2.0|0.54,0.59,0.8,1.0,1.3,1.6,2.0,2.2
LBR|利比里亚|0.2,0.3,0.9,0.4,0.5,1.3,3.4,4.7|1.1,1.4,1.9,2.2,2.9,3.9,5.1,5.4
SLE|塞拉利昂|0.3,0.4,1.1,0.9,1.1,2.6,4.1,4.6|2.3,2.8,3.5,4.4,4.6,6.4,8.2,8.9
TGO|多哥|0.1,0.2,1.1,1.6,1.3,3.4,7.6,9.8|1.6,2.1,2.8,3.8,5.0,6.6,8.5,9.3
BEN|贝宁|0.2,0.3,1.4,2.0,2.3,6.5,15.2,20.3|2.4,3.0,3.9,5.2,7.0,9.5,12.6,14.0
MRT|毛里塔尼亚|0.1,0.2,0.7,1.2,1.3,4.3,7.5,10.9|0.85,1.1,1.5,2.0,2.6,3.4,4.5,5.0
GBR|英国|73.2,131.0,565.0,1093.2,1665.5,2486.1,2706.8,3380.9|52.4,55.6,56.3,57.2,58.9,62.8,67.1,68.3
FRA|法国|62.2,148.0,702.0,1269.3,1365.6,2645.3,2639.2,3030.9|46.6,50.8,53.9,58.0,60.9,65.0,67.6,68.2
DEU|德国|85.0,215.8,950.0,1771.0,1947.0,3400.0,3887.0,4456.1|72.8,78.2,78.3,79.4,82.2,81.3,83.2,84.5
ITA|意大利|40.4,113.0,477.0,1181.0,1146.0,2134.0,1897.0,2300.9|50.2,53.7,56.4,56.7,56.9,59.8,59.4,58.9
ESP|西班牙|12.4,41.1,232.0,536.0,598.0,1422.0,1278.0,1580.7|30.5,33.8,37.5,38.9,40.6,46.6,47.4,48.3
NLD|荷兰|13.1,38.5,195.0,318.0,417.0,847.0,910.0,1118.1|11.5,13.0,14.1,14.9,15.9,16.6,17.4,17.9
BEL|比利时|11.6,26.4,127.0,206.0,236.0,481.0,525.0,655.2|9.1,9.6,9.8,10.0,10.3,10.9,11.5,11.8
CHE|瑞士|10.1,24.3,120.0,258.0,279.0,583.0,742.0,884.9|5.3,6.2,6.3,6.7,7.2,7.8,8.6,8.9
AUT|奥地利|6.6,15.4,82.9,166.0,197.0,392.0,435.0,516.0|7.0,7.5,7.5,7.7,8.0,8.4,8.9,9.1
SWE|瑞典|14.8,38.0,140.0,259.0,262.0,495.0,547.0,593.3|7.5,8.0,8.3,8.6,8.9,9.4,10.4,10.5
NOR|挪威|6.0,13.0,64.4,119.0,171.0,429.0,362.0,485.5|3.6,3.9,4.1,4.2,4.5,4.9,5.4,5.5
DNK|丹麦|6.3,17.0,71.1,138.0,164.0,321.0,355.0,409.0|4.6,4.9,5.1,5.1,5.3,5.5,5.8,5.9
FIN|芬兰|5.2,11.3,53.7,141.0,126.0,249.0,271.0,308.0|4.4,4.6,4.8,5.0,5.2,5.4,5.5,5.6
IRL|爱尔兰|1.9,4.3,21.4,49.3,100.0,222.0,425.0,545.6|2.8,3.0,3.4,3.5,3.8,4.6,5.0,5.3
PRT|葡萄牙|3.2,8.1,32.4,77.8,118.0,238.0,229.0,287.1|8.9,8.7,9.8,10.0,10.3,10.6,10.3,10.5
GRC|希腊|4.3,13.1,56.8,97.9,130.0,297.0,189.0,238.2|8.3,8.8,9.6,10.2,10.8,11.1,10.7,10.4
POL|波兰|20.0,38.0,65.0,66.0,172.0,479.0,599.0,845.6|29.6,32.6,35.6,38.1,38.3,38.0,37.9,36.8
CZE|捷克|11.9,21.3,41.3,41.4,61.8,209.0,246.0,343.2|9.6,9.8,10.3,10.3,10.3,10.5,10.7,10.9
SVK|斯洛伐克|_,_,_,19.7,29.1,91.2,106.0,141.0|_,_,_,5.3,5.4,5.4,5.5,5.4
HUN|匈牙利|5.9,11.3,23.0,34.0,47.2,132.0,157.0,212.4|10.0,10.3,10.7,10.4,10.2,10.0,9.8,9.6
ROU|罗马尼亚|8.0,16.0,36.2,38.3,37.4,166.0,251.0,351.1|18.4,20.2,22.2,23.2,22.4,20.2,19.3,19.1
BGR|保加利亚|4.0,9.0,20.0,20.7,13.2,50.6,70.2,108.4|7.9,8.5,8.9,8.7,8.2,7.4,6.9,6.4
HRV|克罗地亚|_,_,_,25.2,22.0,59.5,57.5,88.1|_,_,_,4.8,4.4,4.3,4.0,3.9
SVN|斯洛文尼亚|_,_,_,20.3,20.4,48.2,53.6,72.1|_,_,_,2.0,2.0,2.0,2.1,2.1
SRB|塞尔维亚|_,_,_,28.3,7.1,42.4,53.3,82.6|_,_,_,7.8,7.5,7.3,6.9,6.6
BIH|波黑|_,_,_,7.8,5.5,17.2,20.2,28.4|_,_,_,4.5,3.7,3.7,3.3,3.2
MNE|黑山|_,_,_,2.1,1.1,4.1,5.6,8.0|_,_,_,0.61,0.61,0.62,0.62,0.62
MKD|北马其顿|_,_,_,4.5,3.8,9.4,12.3,15.9|_,_,_,2.0,2.0,2.1,2.1,1.8
ALB|阿尔巴尼亚|0.3,0.8,1.9,2.1,3.5,12.0,15.2,25.4|1.6,2.1,2.7,3.3,3.1,2.9,2.8,2.7
XKX|科索沃|_,_,_,1.9,1.8,5.8,7.6,11.3|_,_,_,1.9,1.7,1.8,1.8,1.7
UKR|乌克兰|_,_,_,91.3,32.4,141.0,156.0,188.9|_,_,_,51.9,49.2,45.9,44.1,37.0
RUS|俄罗斯|_,_,_,570.0,260.0,1525.0,1489.0,2021.4|_,_,_,148.0,146.6,142.8,144.1,143.8
BLR|白俄罗斯|_,_,_,21.9,12.7,57.2,61.3,73.1|_,_,_,10.2,10.0,9.5,9.4,9.2
MDA|摩尔多瓦|_,_,_,13.6,1.3,7.1,11.9,17.2|_,_,_,4.4,3.6,2.9,2.6,2.5
LTU|立陶宛|_,_,_,16.5,11.5,37.1,57.0,81.2|_,_,_,3.7,3.5,3.1,2.8,2.9
LVA|拉脱维亚|_,_,_,12.4,7.9,24.0,34.3,45.5|_,_,_,2.7,2.4,2.1,1.9,1.9
EST|爱沙尼亚|_,_,_,12.1,5.7,19.5,31.4,43.0|_,_,_,1.6,1.4,1.3,1.3,1.37
ISL|冰岛|0.25,0.5,3.4,6.5,8.9,13.7,21.7,32.9|0.18,0.20,0.23,0.25,0.28,0.32,0.37,0.39
LUX|卢森堡|1.2,2.4,6.2,13.2,21.9,53.3,65.8,89.1|0.31,0.34,0.36,0.38,0.44,0.51,0.63,0.67
MLT|马耳他|0.1,0.2,1.2,2.4,4.4,8.7,15.7,22.7|0.33,0.33,0.32,0.36,0.39,0.41,0.52,0.55
CYP|塞浦路斯|0.2,0.5,2.4,5.6,10.0,25.8,25.4,34.8|0.57,0.61,0.69,0.77,0.94,1.11,1.24,1.26
AND|安道尔|_,_,0.4,1.0,1.4,3.4,2.9,3.9|0.01,0.02,0.04,0.05,0.07,0.08,0.08,0.08
MCO|摩纳哥|_,_,_,_,2.6,5.4,6.8,9.2|0.02,0.02,0.03,0.03,0.03,0.04,0.04,0.04
SMR|圣马力诺|_,_,0.3,0.6,0.9,1.9,1.5,2.0|0.02,0.02,0.02,0.02,0.03,0.03,0.03,0.03
LIE|列支敦士登|_,_,0.5,1.4,2.5,5.7,6.4,7.8|0.02,0.02,0.03,0.03,0.03,0.04,0.04,0.04
GRL|格陵兰|_,_,0.6,1.1,1.1,2.5,3.0,3.3|0.03,0.05,0.05,0.06,0.06,0.06,0.06,0.06
USA|美国|543.3,1073.3,2857.3,5963.1,10250.9,15049.0,21060.5,27720.7|180.7,205.1,227.2,249.6,282.2,309.3,331.5,334.9
CAN|加拿大|40.5,87.8,276.0,596.0,744.0,1622.0,1655.0,2142.5|17.9,21.3,24.5,27.7,30.7,34.0,38.0,40.1
MEX|墨西哥|13.0,35.5,205.0,261.0,707.0,1058.0,1121.0,1788.9|38.1,52.1,67.7,84.0,97.9,113.4,126.0,129.9
GTM|危地马拉|1.0,1.7,7.8,7.7,19.4,41.3,77.7,110.0|4.2,5.4,7.0,8.9,11.2,14.4,17.4,18.4
BLZ|伯利兹|0.03,0.06,0.2,0.4,0.8,1.4,1.6,3.3|0.09,0.12,0.15,0.19,0.25,0.32,0.40,0.41
HND|洪都拉斯|0.4,0.7,2.5,3.1,7.1,15.8,23.8,36.7|2.0,2.8,3.9,5.1,6.6,8.3,10.2,10.7
SLV|萨尔瓦多|0.5,1.0,3.6,4.8,11.7,18.4,25.2,35.3|2.8,3.7,4.7,5.4,5.9,6.0,6.3,6.4
NIC|尼加拉瓜|0.3,0.6,2.1,1.0,5.1,8.8,12.6,18.8|1.5,2.0,2.8,3.9,4.9,5.8,6.7,7.1
CRI|哥斯达黎加|0.5,1.0,4.9,7.2,15.9,36.3,62.2,95.1|1.3,1.8,2.4,3.1,4.0,4.7,5.1,5.2
PAN|巴拿马|0.5,0.9,3.6,6.4,12.5,29.4,53.8,87.3|1.1,1.5,2.0,2.5,3.0,3.6,4.3,4.5
CUB|古巴|5.0,5.7,19.9,28.3,30.7,64.3,107.4,107.4|7.1,8.7,9.8,10.6,11.1,11.3,11.3,11.0
DOM|多米尼加|1.5,2.9,6.8,7.1,25.4,53.8,78.9,121.4|3.3,4.5,5.8,7.1,8.6,9.8,11.0,11.3
HTI|海地|0.3,0.4,1.5,2.9,3.5,11.9,20.2,20.2|3.9,4.9,5.9,7.0,8.4,9.8,11.4,11.7
JAM|牙买加|0.7,1.4,2.6,4.6,9.0,13.2,13.8,20.1|1.6,1.9,2.1,2.4,2.7,2.8,2.8,2.8
PRI|波多黎各|2.7,5.7,14.4,30.6,61.7,98.4,103.9,117.9|2.3,2.7,3.2,3.5,3.8,3.7,3.3,3.2
BHS|巴哈马|0.2,0.5,1.3,3.6,5.8,10.1,11.2,14.3|0.11,0.17,0.21,0.26,0.30,0.36,0.39,0.41
TTO|特立尼达和多巴哥|0.4,0.8,6.2,5.1,8.2,22.8,24.5,28.4|0.85,0.96,1.08,1.22,1.27,1.33,1.40,1.53
BRB|巴巴多斯|0.1,0.2,0.5,0.9,1.5,2.4,2.3,3.2|0.23,0.24,0.25,0.26,0.27,0.28,0.29,0.28
LCA|圣卢西亚|_,_,0.1,0.3,0.7,1.2,1.7,2.6|0.09,0.10,0.12,0.14,0.16,0.17,0.18,0.18
GRD|格林纳达|_,_,0.1,0.2,0.4,0.8,1.0,1.4|0.09,0.09,0.09,0.09,0.10,0.10,0.11,0.11
VCT|圣文森特和格林纳丁斯|_,_,0.05,0.2,0.3,0.7,0.9,1.1|0.08,0.08,0.10,0.11,0.11,0.11,0.11,0.11
ATG|安提瓜和巴布达|_,_,0.1,0.4,0.8,1.2,1.4,2.1|0.05,0.06,0.06,0.06,0.08,0.09,0.09,0.09
DMA|多米尼克|_,_,0.05,0.15,0.3,0.5,0.5,0.7|0.06,0.07,0.07,0.07,0.07,0.07,0.07,0.07
KNA|圣基茨和尼维斯|_,_,0.05,0.15,0.3,0.7,1.0,1.1|0.05,0.05,0.05,0.04,0.05,0.05,0.05,0.05
BMU|百慕大|_,_,0.6,1.6,3.4,5.8,6.9,8.1|0.04,0.05,0.05,0.06,0.06,0.06,0.06,0.06
CYM|开曼群岛|_,_,0.1,0.7,2.0,4.3,5.6,7.1|0.01,0.01,0.02,0.03,0.04,0.06,0.07,0.07
ABW|阿鲁巴|_,_,0.5,0.8,1.8,2.7,2.6,3.8|0.05,0.06,0.06,0.07,0.09,0.10,0.11,0.11
CUW|库拉索|_,_,_,1.5,2.1,3.0,2.6,3.1|_,_,_,0.15,0.14,0.15,0.15,0.15
BRA|巴西|17.0,42.3,237.0,462.0,655.0,2208.0,1476.0,2173.7|72.8,95.3,121.7,149.4,175.9,196.4,208.7,211.1
ARG|阿根廷|24.5,38.0,82.0,141.0,284.0,423.0,389.0,640.6|20.5,23.9,28.0,32.6,36.9,40.8,45.4,46.7
CHL|智利|4.1,9.1,29.0,33.4,77.8,218.0,254.0,344.8|8.1,9.8,11.4,13.3,15.3,17.0,19.3,19.7
COL|哥伦比亚|4.0,7.1,33.4,48.2,99.9,286.0,270.0,363.5|16.0,21.4,26.9,33.1,39.6,44.8,50.9,52.3
PER|秘鲁|2.9,7.4,20.7,29.4,51.0,147.0,201.0,267.6|10.2,13.4,17.4,22.0,26.4,29.0,32.8,34.1
VEN|委内瑞拉|8.0,14.0,69.4,48.4,117.0,318.0,95.0,102.3|8.1,11.3,15.2,19.7,24.2,28.4,28.4,28.4
ECU|厄瓜多尔|2.1,2.9,11.7,15.2,18.3,69.6,99.3,121.6|4.5,5.9,8.0,10.4,12.6,14.9,17.5,18.2
BOL|玻利维亚|0.6,1.0,3.6,4.9,8.4,19.6,36.9,48.4|3.7,4.6,5.7,7.0,8.5,10.0,11.8,12.4
PRY|巴拉圭|0.5,0.9,4.1,5.7,7.1,20.0,35.3,45.8|2.0,2.5,3.2,4.2,5.3,6.2,7.1,7.5
URY|乌拉圭|1.2,2.2,10.2,14.1,20.1,40.3,53.6,82.6|2.5,2.8,2.9,3.1,3.3,3.4,3.4,3.4
GUY|圭亚那|0.2,0.3,0.5,0.4,1.1,2.9,5.5,21.2|0.57,0.71,0.76,0.75,0.75,0.75,0.79,0.82
SUR|苏里南|0.1,0.2,1.0,0.4,0.9,4.4,2.9,4.3|0.29,0.37,0.36,0.41,0.47,0.53,0.60,0.63
`.trim();

/* 城市：代码|中文|英文|国家ISO3|纬度|经度|都市圈人口(百万)|枢纽权重|枢纽启用年份(模拟)|主要航司(示意) */
const CITY_RAW = `
PEK|北京|Beijing|CHN|39.90|116.41|21.5|9.5|1980|中国国航 CA
PVG|上海|Shanghai|CHN|31.23|121.47|29.2|9.5|1990|东方航空 MU
CAN|广州|Guangzhou|CHN|23.13|113.26|14.3|9|1985|南方航空 CZ
CTU|成都|Chengdu|CHN|30.57|104.07|9.6|7.5|1990|四川航空 3U
HKG|香港|Hong Kong|HKG|22.32|114.17|7.5|8.5|1970|国泰航空 CX
TPE|台北|Taipei|TWN|25.03|121.57|7.0|6.5|1975|长荣航空 BR
NRT|东京|Tokyo|JPN|35.77|140.39|37.4|9|1970|全日空 NH
KIX|大阪|Osaka|JPN|34.43|135.23|19.1|6.5|1975|日本航空 JL
ICN|首尔|Seoul|KOR|37.46|126.44|26.0|9|1985|大韩航空 KE
SIN|新加坡|Singapore|SGP|1.36|103.99|6.0|8.5|1975|新加坡航空 SQ
BKK|曼谷|Bangkok|THA|13.69|100.75|11.2|8.5|1975|泰国国际航空 TG
KUL|吉隆坡|Kuala Lumpur|MYS|2.75|101.71|8.8|7.5|1975|马来西亚航空 MH
CGK|雅加达|Jakarta|IDN|-6.13|106.66|11.2|8|1975|印尼鹰航 GA
MNL|马尼拉|Manila|PHL|14.51|121.02|14.7|6|1975|菲律宾航空 PR
DEL|德里|Delhi|IND|28.56|77.10|32.9|8.5|1980|印度航空 AI
BOM|孟买|Mumbai|IND|19.09|72.87|21.3|7.5|1975|印度航空 AI
DXB|迪拜|Dubai|ARE|25.25|55.36|3.6|9.5|1985|阿联酋航空 EK
DOH|多哈|Doha|QAT|25.27|51.61|2.4|8|1995|卡塔尔航空 QR
IST|伊斯坦布尔|Istanbul|TUR|41.28|28.75|15.8|9.5|1985|土耳其航空 TK
TLV|特拉维夫|Tel Aviv|ISR|32.01|34.89|4.2|5|1980|以色列航空 LY
RUH|利雅得|Riyadh|SAU|24.71|46.68|7.8|5.5|1985|沙特航空 SV
JED|吉达|Jeddah|SAU|21.67|39.15|4.7|6|1975|沙特航空 SV
KWI|科威特城|Kuwait City|KWT|29.23|47.97|3.1|4|1975|科威特航空 KU
BAH|麦纳麦|Manama|BHR|26.27|50.63|0.7|4|1980|海湾航空 GF
MCT|马斯喀特|Muscat|OMN|23.59|58.41|1.6|4|1990|阿曼航空 WY
AMM|安曼|Amman|JOR|31.72|35.99|2.2|3.5|1980|约旦皇家航空 RJ
BEY|贝鲁特|Beirut|LBN|33.82|35.49|2.4|3.5|1980|中东航空 ME
THR|德黑兰|Tehran|IRN|35.69|51.31|9.5|4.5|1980|伊朗航空 IR
BAG|巴格达|Baghdad|IRQ|33.26|44.23|7.9|3|1990|伊拉克航空 IA
SYD|悉尼|Sydney|AUS|-33.95|151.18|5.4|7|1970|澳洲航空 QF
MEL|墨尔本|Melbourne|AUS|-37.67|144.84|5.3|6.5|1975|澳洲航空 QF
PER|珀斯|Perth|AUS|-31.94|115.97|2.2|4.5|1980|澳洲航空 QF
BNE|布里斯班|Brisbane|AUS|-27.38|153.12|2.6|4.5|1980|澳洲航空 QF
AKL|奥克兰|Auckland|NZL|-37.01|174.79|1.7|4.5|1975|新西兰航空 NZ
HAN|河内|Hanoi|VNM|21.22|105.81|5.2|5.5|1990|越南航空 VN
SGN|胡志明市|Ho Chi Minh City|VNM|10.82|106.66|9.3|5.5|1990|越南航空 VN
DAC|达卡|Dhaka|BGD|23.84|90.40|23.2|4|1985|孟加拉航空 BG
KHI|卡拉奇|Karachi|PAK|24.91|67.01|17.2|4|1980|巴基斯坦国际航空 PK
LHE|拉合尔|Lahore|PAK|31.52|74.36|14.0|3.5|1980|巴基斯坦国际航空 PK
ISB|伊斯兰堡|Islamabad|PAK|33.55|72.83|1.2|3.5|198