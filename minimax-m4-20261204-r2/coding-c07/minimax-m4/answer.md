下面是一个完整的单文件实现。保存为 `index.html` 即可运行（Three.js 通过 importmap + ESM 从 CDN 加载，纹理与国界数据来自公开 CORS 资源）。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="color-scheme" content="dark">
<title>3D 数据可视化地球仪 · Three.js</title>
<style>
:root{
  --panel:rgba(11,17,34,.72); --line:rgba(130,165,255,.16); --txt:#e4ecff; --dim:#8ea2c9;
  --acc:#5ad1ff; --acc2:#7c8cff; --r:14px;
}
*{box-sizing:border-box;margin:0}
html,body{height:100%;overflow:hidden;background:#03050d;color:var(--txt);
  font:13px/1.5 "Inter","PingFang SC","Hiragino Sans GB","Microsoft YaHei","Noto Sans SC",system-ui,-apple-system,"Segoe UI",sans-serif;
  -webkit-font-smoothing:antialiased;user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent}
button,select,input{font:inherit;color:inherit}
#scene{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;cursor:grab;outline:0}
.vignette{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at 58% 50%,transparent 52%,rgba(0,0,0,.5) 100%)}
.glass{background:var(--panel);border:1px solid var(--line);border-radius:var(--r);
  -webkit-backdrop-filter:blur(14px) saturate(140%);backdrop-filter:blur(14px) saturate(140%);
  box-shadow:0 14px 40px rgba(0,0,0,.45)}

/* 加载遮罩 */
#loading{position:fixed;inset:0;z-index:50;display:grid;place-items:center;background:radial-gradient(ellipse at 50% 45%,#0b1430,#03050d 70%);transition:opacity .6s ease,visibility .6s}
#loading.hide{opacity:0;visibility:hidden}
.ld-box{width:min(380px,82vw);text-align:center}
.ld-ring{width:54px;height:54px;margin:0 auto 18px;border-radius:50%;border:3px solid rgba(90,209,255,.18);border-top-color:var(--acc);animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.ld-title{font-size:16px;letter-spacing:.08em;margin-bottom:14px}
.ld-bar{height:3px;border-radius:2px;background:rgba(255,255,255,.1);overflow:hidden}
.ld-bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--acc),var(--acc2));transition:width .3s}
.ld-text{margin-top:10px;color:var(--dim);font-size:12px;min-height:18px}

/* 标题 / 提示 */
#title{position:fixed;left:16px;top:14px;z-index:10;padding:9px 14px 10px;pointer-events:none}
#title h1{font-size:16px;font-weight:650;letter-spacing:.04em}
#title p{font-size:11.5px;color:var(--dim);margin-top:1px;font-variant-numeric:tabular-nums}
#panelToggle{position:fixed;right:16px;top:14px;z-index:12;width:36px;height:36px;cursor:pointer;display:grid;place-items:center;font-size:16px}
#hint{position:fixed;right:64px;top:14px;z-index:9;height:36px;padding:0 14px;display:flex;align-items:center;font-size:12px;color:var(--dim);
  background:rgba(11,17,34,.5);border:1px solid var(--line);border-radius:18px;pointer-events:none}

/* 控制面板 */
#panel{position:fixed;left:16px;top:74px;bottom:92px;width:292px;z-index:10;padding:12px 14px 10px;overflow-y:auto;overflow-x:hidden;
  transition:transform .35s cubic-bezier(.2,.8,.2,1),opacity .3s;scrollbar-width:thin;scrollbar-color:rgba(130,165,255,.3) transparent}
body.panel-collapsed #panel{transform:translateX(-330px);opacity:0;pointer-events:none}
#panel section{padding:2px 0 12px;margin-bottom:12px;border-bottom:1px solid var(--line)}
#panel section:last-of-type{border-bottom:0;margin-bottom:4px}
#panel h3{font-size:11.5px;font-weight:600;color:var(--dim);letter-spacing:.12em;margin-bottom:8px;display:flex;justify-content:space-between;align-items:baseline}
#panel h3 small{font-weight:500;letter-spacing:0;color:var(--acc);font-variant-numeric:tabular-nums}
.seg{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
.seg button{height:30px;border-radius:9px;border:1px solid var(--line);background:rgba(255,255,255,.03);cursor:pointer;transition:.2s}
.seg button:hover{background:rgba(255,255,255,.08)}
.seg button.on{background:linear-gradient(135deg,rgba(90,209,255,.92),rgba(124,140,255,.92));color:#04101f;font-weight:650;border-color:transparent;box-shadow:0 4px 16px rgba(90,209,255,.3)}
.legend{margin-top:10px}
.lg-bar{height:8px;border-radius:4px}
.lg-labels{display:flex;justify-content:space-between;margin-top:4px;font-size:10.5px;color:var(--dim);font-variant-numeric:tabular-nums}
.lg-note{margin-top:5px;font-size:10.5px;color:var(--dim);opacity:.85}
.total{display:flex;align-items:baseline;gap:8px;margin-top:10px;padding:7px 10px;border-radius:10px;background:rgba(255,255,255,.04)}
.total span{font-size:11px;color:var(--dim);white-space:nowrap}
.total b{flex:1;font-size:14px;font-weight:650;font-variant-numeric:tabular-nums}
.total em{font-style:normal;font-size:11px;font-variant-numeric:tabular-nums}
.total em.up{color:#5fe3a1}.total em.down{color:#ff7b7b}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chips label{position:relative;cursor:pointer}
.chips input{position:absolute;opacity:0;pointer-events:none}
.chips span{display:inline-block;padding:4px 10px;border-radius:14px;border:1px solid var(--line);font-size:12px;color:var(--dim);transition:.2s}
.chips input:checked+span{color:var(--txt);border-color:rgba(90,209,255,.55);background:rgba(90,209,255,.14)}
.chips input:disabled+span{opacity:.4;text-decoration:line-through}
.chips input:focus-visible+span{outline:2px solid var(--acc);outline-offset:2px}
.row{display:flex;align-items:center;gap:10px;height:30px}
.row>span{width:62px;flex:none;font-size:12px}
.row input[type=range]{flex:1;min-width:0}
.sw{position:relative;width:32px;height:18px;flex:none;cursor:pointer}
.sw input{position:absolute;opacity:0;inset:0;margin:0;cursor:pointer}
.sw i{position:absolute;inset:0;border-radius:9px;background:rgba(255,255,255,.14);transition:.2s}
.sw i::after{content:"";position:absolute;left:2px;top:2px;width:14px;height:14px;border-radius:50%;background:#fff;transition:.2s}
.sw input:checked+i{background:var(--acc)}
.sw input:checked+i::after{transform:translateX(14px)}
.ghost{height:28px;padding:0 12px;border-radius:8px;border:1px solid var(--line);background:rgba(255,255,255,.03);cursor:pointer;font-size:12px}
.ghost:hover{background:rgba(255,255,255,.09)}
.ranks{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.ranks h4{font-size:11px;font-weight:500;color:var(--dim);margin-bottom:5px}
.ranks ol{list-style:none;padding:0;display:grid;gap:3px}
.ranks li{position:relative;display:flex;align-items:center;gap:5px;height:22px;padding:0 5px;border-radius:6px;cursor:pointer;overflow:hidden;font-size:12px}
.ranks li i{position:absolute;left:0;top:0;bottom:0;background:linear-gradient(90deg,rgba(90,209,255,.28),rgba(124,140,255,.08));border-radius:6px}
.ranks li:hover{background:rgba(255,255,255,.08)}
.ranks li .n{position:relative;width:12px;color:var(--dim);font-size:10.5px}
.ranks li .nm{position:relative;flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ranks li .v{position:relative;color:var(--dim);font-size:10.5px;font-variant-numeric:tabular-nums}
.foot{font-size:10.5px;color:var(--dim);opacity:.8;line-height:1.55;padding-bottom:4px}

/* 滑块 */
input[type=range]{-webkit-appearance:none;appearance:none;background:transparent;height:18px;cursor:pointer;--p:50%}
input[type=range]::-webkit-slider-runnable-track{height:4px;border-radius:2px;background:linear-gradient(90deg,var(--acc) var(--p),rgba(255,255,255,.14) var(--p))}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:14px;height:14px;border-radius:50%;background:#fff;margin-top:-5px;box-shadow:0 0 0 3px rgba(90,209,255,.25),0 0 10px rgba(90,209,255,.8)}
input[type=range]::-moz-range-track{height:4px;border-radius:2px;background:rgba(255,255,255,.14)}
input[type=range]::-moz-range-progress{height:4px;border-radius:2px;background:var(--acc)}
input[type=range]::-moz-range-thumb{width:14px;height:14px;border:0;border-radius:50%;background:#fff}
input[type=range]:disabled{opacity:.4;cursor:not-allowed}

/* 时间轴 */
#timeline{position:fixed;left:50%;bottom:16px;transform:translateX(-50%);z-index:10;width:min(880px,calc(100vw - 32px));height:60px;padding:0 16px;display:flex;align-items:center;gap:14px}
#playBtn{width:38px;height:38px;flex:none;border-radius:50%;border:0;cursor:pointer;display:grid;place-items:center;background:linear-gradient(135deg,var(--acc),var(--acc2));color:#04101f;box-shadow:0 4px 18px rgba(90,209,255,.35);transition:transform .15s}
#playBtn:hover{transform:scale(1.06)}
#playBtn svg{fill:currentColor}
.tl-year{width:58px;flex:none;font-size:24px;font-weight:700;letter-spacing:.02em;font-variant-numeric:tabular-nums;text-align:center;
  background:linear-gradient(180deg,#fff,#9fd8ff);-webkit-background-clip:text;background-clip:text;color:transparent}
.tl-track{flex:1;min-width:0;padding-top:8px}
.tl-ticks{position:relative;height:14px;margin:1px 7px 0}
.tl-ticks span{position:absolute;top:0;transform:translateX(-50%);font-size:10px;color:var(--dim);font-variant-numeric:tabular-nums}
#speedSel{height:28px;border-radius:8px;border:1px solid var(--line);background:rgba(255,255,255,.04);padding:0 6px;cursor:pointer}
#speedSel option{background:#0d1426;color:#e4ecff}

/* 提示框 / 弹窗 */
#tooltip,#popup{position:fixed;left:0;top:0;z-index:20;pointer-events:none;opacity:0;visibility:hidden;transition:opacity .15s}
#tooltip.show,#popup.show{opacity:1;visibility:visible}
#popup.show{pointer-events:auto}
#tooltip{padding:9px 11px;min-width:150px;max-width:262px;font-size:12px;border-radius:11px}
.tt-title{font-weight:650;font-size:13px;display:flex;align-items:baseline;gap:6px;flex-wrap:wrap}
.tt-title small{font-weight:400;color:var(--dim);font-size:11px}
.tt-sub{color:var(--dim);font-size:11.5px;margin-top:1px}
.tt-grid{display:grid;grid-template-columns:auto 1fr;gap:2px 12px;margin-top:7px;font-variant-numeric:tabular-nums}
.tt-grid span{color:var(--dim)}
.tt-grid b{text-align:right;font-weight:600}
.tt-spark{margin-top:7px}
.tt-spark svg{display:block}
#popup{width:272px;padding:12px 14px 12px;border-radius:14px}
.pop-head{display:flex;justify-content:space-between;align-items:flex-start;gap:8px}
.pop-title{font-size:16px;font-weight:700}
.pop-title small{font-size:11.5px;font-weight:400;color:var(--dim);margin-left:6px}
.pop-sub{font-size:11.5px;color:var(--dim);margin-top:1px}
.pop-close{width:24px;height:24px;flex:none;border-radius:50%;border:1px solid var(--line);background:rgba(255,255,255,.04);cursor:pointer;line-height:1;font-size:13px}
.pop-close:hover{background:rgba(255,255,255,.12)}
.pm{display:grid;grid-template-columns:52px 1fr auto;align-items:baseline;gap:6px;padding:5px 8px;margin-top:5px;border-radius:8px;cursor:pointer;border:1px solid transparent;font-variant-numeric:tabular-nums}
.pm:hover{background:rgba(255,255,255,.06)}
.pm.on{background:rgba(90,209,255,.1);border-color:rgba(90,209,255,.35)}
.pm span{color:var(--dim);font-size:11.5px}
.pm b{font-size:13.5px;font-weight:650}
.pm i{font-style:normal;font-size:11px;color:var(--acc)}
.pop-chart{margin-top:9px}
.pop-chart svg{display:block}
.pop-foot{display:flex;justify-content:space-between;font-size:10.5px;color:var(--dim);margin-top:4px}

#toast{position:fixed;left:50%;top:64px;transform:translate(-50%,-10px);z-index:40;padding:8px 14px;border-radius:10px;background:rgba(40,20,20,.88);border:1px solid rgba(255,120,120,.35);font-size:12px;opacity:0;transition:.3s;pointer-events:none;max-width:86vw;text-align:center}
#toast.show{opacity:1;transform:translate(-50%,0)}

@media (max-width:860px){
  #hint{display:none}
  #panel{width:min(292px,calc(100vw - 32px))}
  #title p{display:none}
  .tl-year{font-size:20px;width:50px}
  #timeline{gap:10px;padding:0 12px}
}
</style>

<!-- importmap：three 主源；失败时脚本会回退到其他 CDN -->
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
  }
}
</script>
</head>
<body>
<canvas id="scene"></canvas>
<div class="vignette"></div>

<div id="loading">
  <div class="ld-box">
    <div class="ld-ring"></div>
    <div class="ld-title">正在构建 3D 地球…</div>
    <div class="ld-bar"><i id="ldFill"></i></div>
    <div class="ld-text" id="ldText">初始化</div>
  </div>
</div>

<header id="title" class="glass">
  <h1>3D 数据可视化地球仪</h1>
  <p>GDP · 人口 · 航班量　|　2000 – 2024</p>
</header>
<div id="hint">拖拽旋转 · 滚轮缩放 · 点击城市 · 悬停航线 / 国家</div>
<button id="panelToggle" class="glass" aria-label="展开或收起控制面板" title="展开 / 收起面板">☰</button>

<aside id="panel" class="glass">
  <section>
    <h3>数据指标</h3>
    <div class="seg" id="metricSeg">
      <button data-metric="gdp" class="on">GDP</button>
      <button data-metric="pop">人口</button>
      <button data-metric="fl">航班量</button>
    </div>
    <div class="legend">
      <div class="lg-bar" id="lgBar"></div>
      <div class="lg-labels"><span id="lgMin"></span><span id="lgMid"></span><span id="lgMax"></span></div>
      <div class="lg-note" id="lgNote"></div>
    </div>
    <div class="total"><span id="totalLabel">合计</span><b id="totalVal">—</b><em id="totalYoY"></em></div>
  </section>

  <section>
    <h3>图层</h3>
    <div class="chips" id="layerChips">
      <label><input type="checkbox" data-layer="cities" checked><span>城市</span></label>
      <label><input type="checkbox" data-layer="routes" checked><span>航线</span></label>
      <label><input type="checkbox" data-layer="heat" checked><span>热力</span></label>
      <label><input type="checkbox" data-layer="lights" checked><span>城市灯光</span></label>
      <label><input type="checkbox" data-layer="clouds" checked><span>云层</span></label>
      <label><input type="checkbox" data-layer="atmo" checked><span>大气</span></label>
    </div>
  </section>

  <section>
    <h3>视图</h3>
    <div class="row">
      <label class="sw"><input type="checkbox" id="tgRotate" checked><i></i></label><span>地球自转</span>
      <input type="range" id="rotSpeed" min="0" max="3" step="0.1" value="1" aria-label="自转速度" title="自转速度">
    </div>
    <div class="row">
      <label class="sw"><input type="checkbox" id="tgDayNight" checked><i></i></label><span>日夜分界</span>
      <input type="range" id="sunLon" min="-180" max="180" step="1" value="-48" aria-label="太阳方位" title="太阳方位（移动晨昏线）">
    </div>
    <div class="row"><button id="btnReset" class="ghost">重置视角</button></div>
  </section>

  <section>
    <h3>排名 <small id="rankYear">2024 年</small></h3>
    <div class="ranks">
      <div><h4>城市</h4><ol id="rankCity"></ol></div>
      <div><h4>国家/地区</h4><ol id="rankCountry"></ol></div>
    </div>
  </section>

  <p class="foot">演示数据：城市 GDP / 人口 / 航班量为近似估计，非官方统计；国家航班量 = 该国所列城市航班量之和。<br>纹理：NASA Blue Marble（Three.js 示例资源）；国界：Natural Earth。</p>
</aside>

<div id="timeline" class="glass">
  <button id="playBtn" aria-label="播放 / 暂停" title="播放 / 暂停（空格）"><svg viewBox="0 0 24 24" width="18" height="18"><path id="playIcon" d="M8 5v14l11-7z"/></svg></button>
  <div class="tl-year" id="yearLabel">2024</div>
  <div class="tl-track">
    <input type="range" id="yearSlider" min="2000" max="2024" step="0.01" value="2024" aria-label="年份">
    <div class="tl-ticks" id="tlTicks"></div>
  </div>
  <select id="speedSel" aria-label="播放速度" title="播放速度">
    <option value="0.5">0.5×</option><option value="1" selected>1×</option><option value="2">2×</option><option value="4">4×</option>
  </select>
</div>

<div id="tooltip" class="glass"></div>
<div id="popup" class="glass"></div>
<div id="toast" role="status"></div>

<script type="module">
/* =====================================================================
   3D 数据可视化地球仪 —— Three.js + importmap + ESM（单文件）
   ===================================================================== */

/* ---------- 0. 引导：加载 Three.js（importmap 主源，失败时切换备用 CDN） ---------- */
const $ = id => document.getElementById(id);
const setLoad = (p, text) => { $('ldFill').style.width = Math.round(p * 100) + '%'; if (text) $('ldText').textContent = text; };
const sleep = ms => new Promise(r => setTimeout(r, ms));
const withTimeout = (p, ms) => new Promise((res, rej) => {
  const t = setTimeout(() => rej(new Error('timeout')), ms);
  p.then(v => { clearTimeout(t); res(v); }, e => { clearTimeout(t); rej(e); });
});
let toastTimer = 0;
function toast(msg, ms = 7000) {
  const el = $('toast'); el.textContent = msg; el.classList.add('show');
  clearTimeout(toastTimer); toastTimer = setTimeout(() => el.classList.remove('show'), ms);
}

const THREE_FALLBACKS = [
  'https://fastly.jsdelivr.net/npm/three@0.160.0/build/three.module.js',
  'https://unpkg.com/three@0.160.0/build/three.module.js',
  'https://cdnjs.cloudflare.com/ajax/libs/three.js/0.160.0/three.module.min.js',
  'https://registry.npmmirror.com/three/0.160.0/files/build/three.module.js',
];
async function loadThree() {
  try { return await withTimeout(import('three'), 12000); }
  catch (e) {
    for (const url of THREE_FALLBACKS) {
      try { return await withTimeout(import(url), 15000); } catch (_) { /* 尝试下一个 */ }
    }
    throw e;
  }
}

let THREE;
try {
  setLoad(0.05, '加载 Three.js…');
  THREE = await loadThree();
} catch (e) {
  document.querySelector('.ld-ring').style.display = 'none';
  setLoad(0, 'Three.js 加载失败：请检查网络（需可访问 jsDelivr / unpkg 等 CDN），然后刷新页面');
  throw e;
}

/* ---------- 1. 数据（演示用近似估计，非官方统计） ---------- */
const Y0 = 2000, Y1 = 2024, NY = Y1 - Y0 + 1;
const KY = [2000, 2010, 2020, 2024];                    // GDP / 人口关键年份
const FY = [2000, 2010, 2019, 2020, 2021, 2022, 2024];  // 航班量关键年份（含疫情波动）
const COVID = { CHN: 0.62, USA: 0.52, JPN: 0.5, KOR: 0.5, RUS: 0.5, BRA: 0.5, MEX: 0.5, TUR: 0.5, IND: 0.45, IDN: 0.45,
  AUS: 0.45, CAN: 0.45, DEU: 0.4, FRA: 0.36, GBR: 0.34, ARE: 0.32, QAT: 0.3, SGP: 0.3, HKG: 0.26, THA: 0.3 };

// [id, 中文名, English, ISO3, 纬度, 经度, GDP(十亿美元)[2000,2010,2020,2024], 人口(百万)[...], 航班量(万架次/年)[2000,2010,2019,2024]]
const CITIES = [
  ['NYC','纽约','New York','USA',40.71,-74.01,[1050,1280,1560,2000],[17.8,18.4,18.9,19.0],[100,112,130,118]],
  ['LAX','洛杉矶','Los Angeles','USA',34.05,-118.24,[600,720,950,1200],[11.8,12.2,12.6,12.7],[72,68,88,72]],
  ['CHI','芝加哥','Chicago','USA',41.88,-87.63,[480,540,640,800],[9.1,9.2,9.3,9.3],[95,90,92,90]],
  ['DFW','达拉斯','Dallas','USA',32.78,-96.80,[330,420,560,720],[5.2,6.1,7.0,7.4],[62,70,80,82]],
  ['SFO','旧金山','San Francisco','USA',37.77,-122.42,[380,480,700,900],[4.1,4.3,4.6,4.6],[45,42,52,44]],
  ['MIA','迈阿密','Miami','USA',25.76,-80.19,[200,240,300,380],[4.9,5.5,6.1,6.2],[33,38,46,42]],
  ['ATL','亚特兰大','Atlanta','USA',33.75,-84.39,[200,240,300,380],[4.3,4.8,5.4,5.7],[85,88,90,92]],
  ['IAH','休斯敦','Houston','USA',29.76,-95.37,[200,260,320,400],[4.7,5.4,6.2,6.5],[40,46,58,52]],
  ['WAS','华盛顿','Washington','USA',38.91,-77.04,[260,330,420,520],[4.7,5.2,5.6,5.8],[34,36,42,38]],
  ['BOS','波士顿','Boston','USA',42.36,-71.06,[200,250,330,420],[4.4,4.6,4.9,5.0],[28,28,36,30]],
  ['SEA','西雅图','Seattle','USA',47.61,-122.33,[150,200,300,400],[3.0,3.3,3.6,3.8],[30,32,42,36]],
  ['DEN','丹佛','Denver','USA',39.74,-104.99,[110,140,190,240],[2.3,2.6,2.9,3.1],[45,52,64,62]],
  ['LAS','拉斯维加斯','Las Vegas','USA',36.17,-115.14,[70,90,110,140],[1.4,1.8,2.1,2.3],[38,44,55,52]],
  ['YYZ','多伦多','Toronto','CAN',43.65,-79.38,[210,270,330,400],[4.7,5.5,6.1,6.4],[36,42,50,46]],
  ['YVR','温哥华','Vancouver','CAN',49.28,-123.12,[100,140,180,220],[2.0,2.3,2.6,2.7],[26,30,36,32]],
  ['MEX','墨西哥城','Mexico City','MEX',19.43,-99.13,[190,250,290,380],[18.5,20.1,21.5,22.1],[36,48,55,52]],
  ['HAV','哈瓦那','Havana','CUB',23.11,-82.37,[15,25,30,25],[2.2,2.2,2.2,2.1],[4,5,6,3]],
  ['PTY','巴拿马城','Panama City','PAN',8.98,-79.52,[15,30,45,60],[1.2,1.6,2.0,2.2],[9,16,22,20]],
  ['BOG','波哥大','Bogotá','COL',4.71,-74.07,[50,90,100,140],[6.3,8.4,10.0,10.7],[16,26,34,30]],
  ['LIM','利马','Lima','PER',-12.05,-77.04,[40,70,90,120],[7.2,8.6,10.0,10.5],[9,14,20,18]],
  ['GRU','圣保罗','São Paulo','BRA',-23.55,-46.63,[180,290,240,330],[17.1,19.7,21.6,21.8],[20,28,32,30]],
  ['GIG','里约热内卢','Rio de Janeiro','BRA',-22.91,-43.17,[90,140,110,150],[11.3,12.4,13.3,13.5],[11,15,17,14]],
  ['EZE','布宜诺斯艾利斯','Buenos Aires','ARG',-34.60,-58.38,[100,150,140,200],[12.4,13.4,14.5,14.8],[13,16,18,15]],
  ['SCL','圣地亚哥','Santiago','CHL',-33.45,-70.67,[60,100,120,160],[5.3,6.2,6.8,7.0],[9,14,18,16]],
  ['LON','伦敦','London','GBR',51.51,-0.13,[480,560,700,900],[8.6,9.0,9.5,9.7],[78,82,90,88]],
  ['PAR','巴黎','Paris','FRA',48.86,2.35,[420,520,600,760],[9.7,10.4,10.8,11.0],[68,72,78,76]],
  ['FRA','法兰克福','Frankfurt','DEU',50.11,8.68,[180,230,270,330],[3.5,3.6,3.8,3.9],[44,48,51,50]],
  ['MUC','慕尼黑','Munich','DEU',48.14,11.58,[150,200,250,310],[2.4,2.6,2.8,2.9],[28,36,40,38]],
  ['BER','柏林','Berlin','DEU',52.52,13.40,[100,130,170,210],[3.4,3.5,3.7,3.8],[17,22,26,24]],
  ['AMS','阿姆斯特丹','Amsterdam','NLD',52.37,4.90,[150,190,230,290],[2.0,2.2,2.4,2.5],[40,46,52,50]],
  ['MAD','马德里','Madrid','ESP',40.42,-3.70,[160,210,220,290],[5.0,5.8,6.2,6.4],[32,40,44,42]],
  ['BCN','巴塞罗那','Barcelona','ESP',41.39,2.17,[120,160,170,220],[4.4,4.9,5.3,5.5],[22,28,32,30]],
  ['FCO','罗马','Rome','ITA',41.90,12.50,[130,170,170,210],[3.4,3.7,3.8,3.8],[26,32,34,33]],
  ['MXP','米兰','Milan','ITA',45.46,9.19,[150,200,210,260],[4.3,4.6,4.8,4.9],[18,24,28,26]],
  ['ZRH','苏黎世','Zurich','CHE',47.37,8.54,[110,150,190,240],[1.3,1.4,1.5,1.6],[22,26,30,28]],
  ['VIE','维也纳','Vienna','AUT',48.21,16.37,[80,110,130,160],[2.1,2.3,2.5,2.6],[18,24,28,26]],
  ['ARN','斯德哥尔摩','Stockholm','SWE',59.33,18.07,[100,130,160,190],[1.6,1.8,2.0,2.1],[18,22,25,23]],
  ['CPH','哥本哈根','Copenhagen','DNK',55.68,12.57,[80,110,140,170],[1.3,1.4,1.5,1.6],[17,20,23,21]],
  ['OSL','奥斯陆','Oslo','NOR',59.91,10.75,[70,100,120,150],[1.0,1.1,1.2,1.3],[13,16,19,17]],
  ['HEL','赫尔辛基','Helsinki','FIN',60.17,24.94,[60,80,100,120],[1.0,1.1,1.2,1.3],[10,13,16,14]],
  ['DUB','都柏林','Dublin','IRL',53.35,-6.26,[50,90,130,170],[1.1,1.2,1.3,1.4],[11,16,21,19]],
  ['BRU','布鲁塞尔','Brussels','BEL',50.85,4.35,[100,130,150,190],[1.7,1.8,1.9,2.0],[21,22,25,23]],
  ['LIS','里斯本','Lisbon','PRT',38.72,-9.14,[50,70,80,100],[2.4,2.6,2.7,2.8],[9,13,17,15]],
  ['ATH','雅典','Athens','GRC',37.98,23.73,[60,90,80,100],[3.0,3.1,3.1,3.1],[13,18,22,20]],
  ['WAW','华沙','Warsaw','POL',52.23,21.01,[50,100,130,180],[2.7,2.8,3.0,3.1],[9,14,20,18]],
  ['PRG','布拉格','Prague','CZE',50.08,14.44,[40,70,90,120],[1.5,1.6,1.7,1.8],[9,13,16,14]],
  ['BUD','布达佩斯','Budapest','HUN',47.50,19.04,[30,50,60,80],[1.8,1.8,1.8,1.8],[6,9,12,11]],
  ['OTP','布加勒斯特','Bucharest','ROU',44.43,26.10,[25,50,70,100],[1.9,1.9,1.8,1.8],[5,9,13,11]],
  ['SVO','莫斯科','Moscow','RUS',55.76,37.62,[150,350,330,420],[10.0,11.5,12.5,12.7],[20,30,36,32]],
  ['IST','伊斯坦布尔','Istanbul','TUR',41.01,28.98,[100,200,230,330],[10.6,12.6,14.8,15.5],[16,30,48,46]],
  ['KEF','雷克雅未克','Reykjavik','ISL',64.15,-21.94,[8,12,15,20],[0.18,0.2,0.23,0.25],[3,4,6,5]],
  ['CAI','开罗','Cairo','EGY',30.04,31.24,[60,100,130,150],[13.6,16.1,19.1,20.5],[11,15,20,17]],
  ['CMN','卡萨布兰卡','Casablanca','MAR',33.57,-7.59,[20,35,45,55],[3.0,3.4,3.8,4.0],[6,9,12,10]],
  ['ALG','阿尔及尔','Algiers','DZA',36.75,3.06,[25,50,50,70],[2.4,2.9,3.4,3.6],[5,8,10,8]],
  ['LOS','拉各斯','Lagos','NGA',6.52,3.38,[30,70,90,80],[7.3,10.4,14.0,16.0],[5,8,11,9]],
  ['ACC','阿克拉','Accra','GHA',5.60,-0.19,[8,20,30,35],[1.7,2.3,3.0,3.4],[3,5,7,6]],
  ['ABJ','阿比让','Abidjan','CIV',5.36,-4.01,[10,20,35,50],[3.0,3.8,4.8,5.4],[3,4,6,5]],
  ['ADD','亚的斯亚贝巴','Addis Ababa','ETH',9.03,38.74,[5,12,28,40],[2.4,3.2,4.4,5.0],[4,8,13,11]],
  ['NBO','内罗毕','Nairobi','KEN',-1.29,36.82,[10,20,35,45],[2.9,3.9,5.3,5.9],[7,11,15,13]],
  ['DAR','达累斯萨拉姆','Dar es Salaam','TZA',-6.79,39.21,[6,12,22,30],[2.1,3.0,4.5,5.4],[3,5,7,6]],
  ['FIH','金沙萨','Kinshasa','COD',-4.44,15.27,[8,12,20,30],[6.0,9.0,13.0,15.6],[3,4,6,5]],
  ['LAD','罗安达','Luanda','AGO',-8.84,13.23,[10,30,30,40],[2.6,3.9,5.6,6.5],[3,5,6,5]],
  ['JNB','约翰内斯堡','Johannesburg','ZAF',-26.20,28.05,[70,120,120,140],[3.1,3.8,4.6,5.0],[17,20,23,21]],
  ['CPT','开普敦','Cape Town','ZAF',-33.92,18.42,[40,70,70,85],[2.6,3.1,3.7,4.0],[9,11,13,12]],
  ['MRU','路易港','Port Louis','MUS',-20.16,57.50,[4,8,10,12],[0.5,0.55,0.6,0.6],[2,3,4,3]],
  ['DXB','迪拜','Dubai','ARE',25.20,55.27,[50,110,150,210],[0.9,1.9,2.9,3.4],[11,28,40,38]],
  ['AUH','阿布扎比','Abu Dhabi','ARE',24.45,54.38,[40,90,120,170],[0.5,1.1,1.6,1.9],[5,12,18,16]],
  ['RUH','利雅得','Riyadh','SAU',24.71,46.68,[60,110,160,220],[3.5,4.7,6.2,7.0],[9,15,22,21]],
  ['JED','吉达','Jeddah','SAU',21.49,39.19,[40,70,100,140],[2.6,3.4,4.4,4.9],[7,12,17,15]],
  ['DOH','多哈','Doha','QAT',25.29,51.53,[15,60,90,120],[0.5,1.5,2.3,2.7],[5,16,28,26]],
  ['KWI','科威特城','Kuwait City','KWT',29.38,47.98,[30,60,70,90],[1.9,2.6,3.3,3.6],[6,10,14,12]],
  ['MCT','马斯喀特','Muscat','OMN',23.59,58.41,[15,30,40,55],[0.6,0.9,1.3,1.6],[4,7,10,9]],
  ['BAH','麦纳麦','Manama','BHR',26.22,50.59,[8,16,20,28],[0.6,0.9,1.3,1.5],[4,6,9,7]],
  ['TLV','特拉维夫','Tel Aviv','ISR',32.09,34.78,[60,90,140,180],[2.9,3.3,3.8,4.1],[13,16,22,20]],
  ['AMM','安曼','Amman','JOR',31.95,35.91,[10,20,30,40],[1.6,2.1,2.6,2.9],[5,7,9,8]],
  ['IKA','德黑兰','Tehran','IRN',35.69,51.39,[60,120,100,130],[7.1,8.1,9.1,9.6],[8,12,15,13]],
  ['ALA','阿拉木图','Almaty','KAZ',43.22,76.85,[10,30,40,60],[1.2,1.5,1.9,2.1],[4,7,11,10]],
  ['TAS','塔什干','Tashkent','UZB',41.30,69.24,[8,18,25,40],[2.1,2.5,2.9,3.1],[4,6,9,8]],
  ['DEL','德里','Delhi','IND',28.61,77.21,[90,190,300,450],[15.7,19.0,22.2,23.9],[16,28,44,40]],
  ['BOM','孟买','Mumbai','IND',19.08,72.88,[100,200,310,450],[16.4,18.3,20.2,21.3],[15,24,34,31]],
  ['BLR','班加罗尔','Bengaluru','IND',12.97,77.59,[60,130,220,320],[5.6,7.5,9.8,11.0],[9,16,26,22]],
  ['KHI','卡拉奇','Karachi','PAK',24.86,67.00,[30,50,70,90],[10.0,12.6,15.5,17.2],[6,8,11,9]],
  ['DAC','达卡','Dhaka','BGD',23.81,90.41,[30,60,110,150],[10.3,12.4,15.0,16.5],[5,7,10,9]],
  ['CMB','科伦坡','Colombo','LKA',6.93,79.86,[10,20,30,35],[2.2,2.4,2.6,2.7],[4,6,8,7]],
  ['MLE','马累','Malé','MDV',4.18,73.51,[1,2.5,4,5],[0.1,0.14,0.2,0.2],[2,4,7,5]],
  ['PEK','北京','Beijing','CHN',39.90,116.41,[38,208,520,690],[10.3,13.0,16.0,17.4],[18,40,59,56]],
  ['PVG','上海','Shanghai','CHN',31.23,121.47,[55,253,560,750],[14.2,17.0,20.3,21.9],[20,45,71,68]],
  ['CAN','广州','Guangzhou','CHN',23.13,113.26,[29,158,363,430],[7.4,9.5,12.0,13.3],[13,30,48,46]],
  ['SZX','深圳','Shenzhen','CHN',22.54,114.06,[20,141,401,510],[5.5,8.3,11.2,12.5],[7,22,39,38]],
  ['CTU','成都','Chengdu','CHN',30.57,104.07,[16,82,256,325],[4.3,6.2,8.6,9.8],[7,18,40,38]],
  ['HGH','杭州','Hangzhou','CHN',30.27,120.15,[17,88,234,305],[3.9,5.2,7.0,7.8],[5,12,27,24]],
  ['WUH','武汉','Wuhan','CHN',30.59,114.31,[15,82,226,293],[6.0,7.5,9.0,9.9],[5,12,26,24]],
  ['XIY','西安',"Xi'an",'CHN',34.34,108.94,[8,48,145,185],[4.0,5.2,6.6,7.4],[5,14,39,30]],
  ['KMG','昆明','Kunming','CHN',25.04,102.71,[8,31,97,115],[2.9,3.6,4.6,5.2],[5,12,40,28]],
  ['HKG','香港','Hong Kong','HKG',22.32,114.17,[180,230,340,410],[6.7,7.0,7.5,7.5],[28,34,42,40]],
  ['TPE','台北','Taipei','TWN',25.03,121.57,[130,170,230,290],[2.6,2.7,2.8,2.8],[15,18,23,20]],
  ['ICN','首尔','Seoul','KOR',37.57,126.98,[250,350,450,560],[9.9,10.5,11.0,11.2],[23,28,34,32]],
  ['TYO','东京','Tokyo','JPN',35.68,139.69,[700,800,900,1000],[34.5,36.0,37.3,37.1],[58,66,78,72]],
  ['OSA','大阪','Osaka','JPN',34.69,135.50,[250,280,310,340],[18.0,18.3,18.5,18.4],[21,24,28,26]],
  ['BKK','曼谷','Bangkok','THA',13.76,100.50,[80,130,180,220],[6.5,7.8,9.0,9.4],[26,34,40,36]],
  ['SIN','新加坡','Singapore','SGP',1.35,103.82,[100,180,250,330],[4.0,5.1,5.7,6.0],[26,32,38,38]],
  ['KUL','吉隆坡','Kuala Lumpur','MYS',3.14,101.69,[50,90,130,170],[4.1,5.0,6.2,6.8],[15,22,29,26]],
  ['CGK','雅加达','Jakarta','IDN',-6.21,106.85,[80,160,220,300],[8.4,9.6,10.6,11.2],[13,20,28,25]],
  ['MNL','马尼拉','Manila','PHL',14.60,120.98,[50,90,130,170],[9.9,11.4,13.2,14.0],[11,16,22,19]],
  ['SGN','胡志明市','Ho Chi Minh City','VNM',10.82,106.63,[20,50,90,130],[4.6,5.6,7.0,7.6],[5,10,17,14]],
  ['HAN','河内','Hanoi','VNM',21.03,105.85,[15,35,65,95],[3.5,4.3,5.3,5.8],[4,9,14,12]],
  ['SYD','悉尼','Sydney','AUS',-33.87,151.21,[150,220,280,350],[4.0,4.5,5.1,5.4],[22,28,34,31]],
  ['MEL','墨尔本','Melbourne','AUS',-37.81,144.96,[120,180,230,290],[3.4,3.9,4.6,5.0],[17,22,28,25]],
  ['PER','珀斯','Perth','AUS',-31.95,115.86,[50,90,110,140],[1.4,1.6,1.9,2.0],[8,12,15,13]],
  ['AKL','奥克兰','Auckland','NZL',-36.85,174.76,[40,60,80,100],[1.1,1.3,1.5,1.6],[11,14,18,15]],
];

// [出发, 到达, 航空公司, 航班号, 2019 年周航班量, 机型]
const ROUTES = [
  // 跨大西洋 / 欧洲—美洲
  ['NYC','LON','英国航空','BA178',84,'B777-300ER'],['NYC','PAR','法国航空','AF007',70,'B777-300ER'],
  ['NYC','FRA','汉莎航空','LH401',56,'B747-8i'],['NYC','AMS','荷兰皇家航空','KL642',42,'B787-9'],
  ['NYC','MAD','伊比利亚航空','IB6251',35,'A350-900'],['NYC','FCO','意大利航空','AZ611',28,'A350-900'],
  ['NYC','IST','土耳其航空','TK2',28,'B777-300ER'],['NYC','DUB','爱尔兰航空','EI105',28,'A330-300'],
  ['LAX','LON','英国航空','BA282',42,'A380-800'],['LAX','PAR','法国航空','AF276',21,'B777-300ER'],
  ['SFO','FRA','汉莎航空','LH455',28,'B747-8i'],['CHI','LON','英国航空','BA296',42,'B787-10'],
  ['MIA','MAD','伊比利亚航空','IB6124',28,'A350-900'],['BOS','DUB','爱尔兰航空','EI136',21,'A330-300'],
  ['YYZ','LON','加拿大航空','AC854',35,'B777-300ER'],['YUL','PAR','法国航空','AF348',21,'A330-200'],
  ['ATL','PAR','达美航空','DL264',21,'A330-300'],['DFW','FRA','汉莎航空','LH439',14,'A340-600'],
  ['IAH','AMS','荷兰皇家航空','KL662',21,'B777-200ER'],['WAS','PAR','法国航空','AF054',21,'B777-300ER'],
  ['MEX','MAD','墨西哥航空','AM001',21,'B787-9'],['GRU','MAD','伊比利亚航空','IB6824',21,'A350-900'],
  ['EZE','MAD','伊比利亚航空','IB6844',21,'A350-900'],['GRU','LON','英国航空','BA246',14,'B777-300ER'],
  ['GRU','PAR','法国航空','AF454',14,'B777-300ER'],['GRU','FRA','汉莎航空','LH507',14,'B747-8i'],
  ['BOG','PAR','法国航空','AF423',14,'A350-900'],['LIM','MAD','欧罗巴航空','UX176',14,'B787-9'],
  ['PTY','AMS','荷兰皇家航空','KL758',14,'B777-300ER'],['SCL','LON','英国航空','BA250',7,'B787-9'],
  // 北美—亚洲 / 中东
  ['LAX','TYO','日本航空','JL043',42,'B777-300ER'],['SFO','TYO','日本航空','JL001',35,'B777-300ER'],
  ['SFO','HKG','国泰航空','CX879',28,'A350-1000'],['SFO','SIN','新加坡航空','SQ031',14,'A350-900'],
  ['SFO','PEK','中国国际航空','CA986',14,'B747-8i'],['LAX','PVG','东方航空','MU586',14,'B777-300ER'],
  ['SEA','ICN','大韩航空','KE018',21,'B747-8i'],['YVR','HKG','国泰航空','CX889',21,'A350-900'],
  ['NYC','TYO','日本航空','JL005',28,'B777-300ER'],['NYC','HKG','国泰航空','CX845',28,'A350-1000'],
  ['NYC','SIN','新加坡航空','SQ023',21,'A350-900'],['NYC','DXB','阿联酋航空','EK202',35,'A380-800'],
  ['NYC','DOH','卡塔尔航空','QR702',35,'B777-300ER'],['NYC','DEL','印度航空','AI102',21,'B777-200LR'],
  ['NYC','BOM','印度航空','AI144',14,'B777-200LR'],['NYC','TLV','以色列航空','LY8',28,'B787-9'],
  ['NYC','CAI','埃及航空','MS985',14,'B787-9'],['YYZ','DEL','加拿大航空','AC050',7,'B787-9'],
  ['LAX','ICN','大韩航空','KE024',28,'B747-8i'],['SFO','TPE','长荣航空','BR017',14,'B777-300ER'],
  // 美洲内部
  ['NYC','LAX','美国航空','AA002',210,'A321neo'],['NYC','CHI','美国航空','AA328',140,'B737-800'],
  ['NYC','ATL','达美航空','DL412',140,'B737-900ER'],['LAX','SFO','联合航空','UA300',180,'A320neo'],
  ['CHI','DEN','联合航空','UA455',105,'B737-800'],['ATL','MIA','达美航空','DL106',105,'B737-900ER'],
  ['DFW','LAS','美国航空','AA1170',105,'B737-800'],['SEA','SFO','阿拉斯加航空','AS332',105,'B737-900ER'],
  ['YYZ','YVR','加拿大航空','AC103',105,'A320neo'],['NYC','MIA','美国航空','AA2100',140,'B737-800'],
  ['LAX','MEX','墨西哥航空','AM647',35,'B737-800'],['MIA','BOG','哥伦比亚航空','AV007',28,'B787-8'],
  ['MIA','GRU','美国航空','AA905',21,'B777-300ER'],['MIA','PTY','巴拿马航空','CM312',28,'B737-800'],
  ['MEX','PTY','巴拿马航空','CM137',28,'B737-800'],['NYC','MEX','墨西哥航空','AM409',35,'B737-800'],
  ['HAV','MIA','美国航空','AA900',21,'B737-800'],['MEX','GRU','墨西哥航空','AM014',14,'B787-9'],
  ['MEX','BOG','哥伦比亚航空','AV023',21,'B787-8'],['BOG','GRU','哥伦比亚航空','AV085',14,'B787-8'],
  ['GRU','EZE','阿根廷航空','AR1241',35,'B737-800'],['GRU','SCL','智利南美航空','LA803',28,'B787-8'],
  ['LIM','SCL','智利南美航空','LA2376',21,'B787-8'],['SCL','EZE','智利南美航空','LA474',35,'B787-8'],
  ['GIG','GRU','智利南美航空','LA3210',70,'A320neo'],
  // 欧洲内部
  ['LON','PAR','法国航空','AF1681',112,'A320neo'],['LON','FRA','英国航空','BA906',84,'A320neo'],
  ['LON','AMS','英国航空','BA430',112,'A320neo'],['LON','MAD','英国航空','BA462',84,'A320neo'],
  ['LON','FCO','英国航空','BA548',56,'A320neo'],['LON','IST','英国航空','BA676',56,'A320neo'],
  ['LON','ATH','英国航空','BA632',42,'A320neo'],['LON','DUB','英国航空','BA828',112,'A320neo'],
  ['LON','LIS','英国航空','BA502',42,'A320neo'],['LON','OSL','英国航空','BA766',28,'A320neo'],
  ['LON','BRU','英国航空','BA304',56,'A320neo'],['LON','PRG','英国航空','BA852',21,'A320neo'],
  ['PAR','FRA','法国航空','AF1118',84,'A320neo'],['PAR','MAD','法国航空','AF1300',84,'A320neo'],
  ['PAR','FCO','法国航空','AF1104',84,'A320neo'],['PAR','IST','法国航空','AF1890',56,'A320neo'],
  ['PAR','ZRH','法国航空','AF1114',84,'A320neo'],['PAR','AMS','法国航空','AF1340',84,'A320neo'],
  ['PAR','BCN','法国航空','AF1448',84,'A320neo'],['PAR','SVO','法国航空','AF1944',28,'A320neo'],
  ['PAR','KEF','法国航空','AF136',7,'A320neo'],['PAR','BUD','法国航空','AF1294',21,'A320neo'],
  ['FRA','MUC','汉莎航空','LH110',84,'A320neo'],['FRA','BER','汉莎航空','LH184',84,'A320neo'],
  ['FRA','WAW','汉莎航空','LH1348',42,'A320neo'],['FRA','IST','汉莎航空','LH1304',42,'A320neo'],
  ['AMS','BCN','荷兰皇家航空','KL1663',56,'B737-800'],['AMS','ARN','荷兰皇家航空','KL1109',35,'B737-700'],
  ['MAD','BCN','伊比利亚航空','IB625',112,'A320neo'],['FCO','MXP','意大利航空','AZ2030',84,'A320neo'],
  ['ZRH','VIE','瑞士国际航空','LX1571',42,'A220-300'],['ARN','CPH','北欧航空','SK1423',56,'A320neo'],
  ['ARN','HEL','芬兰航空','AY956',56,'A220-300'],['HEL','SVO','芬兰航空','AY133',14,'A220-300'],
  ['WAW','OTP','波兰航空','LO641',14,'A320neo'],['OTP','IST','土耳其航空','TK1044',21,'A320neo'],
  ['BUD','IST','土耳其航空','TK1454',21,'A320neo'],['SVO','IST','俄罗斯航空','SU2134',35,'A330-300'],
  // 欧洲—中东 / 非洲
  ['LON','DXB','阿联酋航空','EK30',42,'A380-800'],['LON','DOH','卡塔尔航空','QR16',42,'A350-1000'],
  ['LON','RUH','沙特航空','SV120',14,'B777-300ER'],['PAR','JED','沙特航空','SV104',14,'B777-300ER'],
  ['FRA','RUH','汉莎航空','LH636',14,'A330-300'],['IST','DXB','阿联酋航空','EK124',28,'B777-300ER'],
  ['AMS','DOH','卡塔尔航空','QR273',21,'B787-8'],['ZRH','DXB','瑞士国际航空','LX160',14,'B777-300ER'],
  ['LON','JNB','英国航空','BA55',28,'A380-800'],['LON','LOS','英国航空','BA75',14,'B777-200ER'],
  ['LON','NBO','英国航空','BA65',14,'B787-8'],['LON','CAI','英国航空','BA155',14,'B787-8'],
  ['PAR','CMN','摩洛哥皇家航空','AT771',28,'B737-800'],['PAR','ADD','法国航空','AF804',14,'A350-900'],
  ['PAR','ABJ','法国航空','AF702',7,'A330-200'],['PAR','ALG','法国航空','AF1354',35,'A320neo'],
  ['PAR','MRU','毛里求斯航空','MK47',7,'A340-300'],['PAR','DAR','法国航空','AF874',7,'A330-200'],
  ['FRA','NBO','汉莎航空','LH590',7,'A340-300'],['FRA','JNB','汉莎航空','LH576',14,'A340-600'],
  ['AMS','CPT','荷兰皇家航空','KL597',7,'B787-9'],['IST','CAI','埃及航空','MS738',21,'B737-800'],
  ['IST','LOS','土耳其航空','TK625',14,'A330-300'],['MAD','CMN','摩洛哥皇家航空','AT751',21,'B737-800'],
  ['LIS','LAD','葡萄牙航空','TP237',7,'A330-200'],
  // 中东—非洲 / 亚洲
  ['DXB','JNB','阿联酋航空','EK761',28,'A380-800'],['DXB','NBO','阿联酋航空','EK719',21,'B777-300ER'],
  ['DXB','CAI','阿联酋航空','EK923',28,'B777-300ER'],['DXB','LOS','阿联酋航空','EK785',14,'B777-300ER'],
  ['DXB','CPT','阿联酋航空','EK772',14,'B777-300ER'],['DOH','JNB','卡塔尔航空','QR1367',21,'A350-1000'],
  ['ADD','DXB','埃塞俄比亚航空','ET612',21,'B787-9'],['RUH','CAI','沙特航空','SV113',21,'A320neo'],
  ['DXB','DEL','阿联酋航空','EK516',35,'B777-300ER'],['DXB','BOM','阿联酋航空','EK500',35,'B777-300ER'],
  ['DXB','SIN','阿联酋航空','EK354',28,'A380-800'],['DXB','BKK','阿联酋航空','EK372',28,'A380-800'],
  ['DXB','HKG','阿联酋航空','EK380',28,'A380-800'],['DXB','PEK','阿联酋航空','EK306',14,'B777-300ER'],
  ['DOH','BKK','卡塔尔航空','QR830',28,'B787-8'],['DOH','SIN','卡塔尔航空','QR948',21,'A350-1000'],
  ['DOH','DEL','卡塔尔航空','QR578',21,'B787-8'],['DOH','CMB','卡塔尔航空','QR654',14,'A330-300'],
  ['RUH','KHI','沙特航空','SV705',14,'A330-300'],['JED','KHI','沙特航空','SV701',14,'B777-200ER'],
  ['DXB','CGK','阿联酋航空','EK357',14,'B777-300ER'],['DXB','KUL','阿联酋航空','EK346',14,'B777-300ER'],
  ['DXB','DAC','阿联酋航空','EK585',14,'B777-300ER'],['DXB','MNL','阿联酋航空','EK334',14,'B777-300ER'],
  ['AUH','BOM','阿提哈德航空','EY204',21,'B787-9'],['KWI','DXB','科威特航空','KU671',35,'A320neo'],
  ['BAH','DXB','海湾航空','GF045',35,'A320neo'],['MCT','DXB','阿曼航空','WY165',28,'B737-800'],
  ['AMM','DXB','约旦皇家航空','RJ611',21,'B787-8'],['TLV','DXB','以色列航空','LY971',21,'B787-9'],
  ['IKA','DXB','阿联酋航空','EK980',14,'B777-300ER'],['IKA','IST','土耳其航空','TK879',28,'A330-300'],
  ['ALA','IST','阿斯塔纳航空','KC911',14,'A330-200'],['TAS','IST','乌兹别克斯坦航空','HY271',21,'A320neo'],
  ['MLE','DXB','阿联酋航空','EK652',21,'B777-300ER'],['MLE','DOH','卡塔尔航空','QR674',14,'A330-300'],
  // 非洲内部
  ['ADD','NBO','埃塞俄比亚航空','ET318',28,'B737-800'],['ADD','JNB','埃塞俄比亚航空','ET809',21,'A350-900'],
  ['ADD','LOS','埃塞俄比亚航空','ET900',14,'B787-8'],['ADD','CAI','埃塞俄比亚航空','ET453',14,'B787-8'],
  ['ADD','DAR','埃塞俄比亚航空','ET825',14,'B737-800'],['ADD','FIH','埃塞俄比亚航空','ET840',7,'B787-8'],
  ['NBO','JNB','肯尼亚航空','KQ100',14,'B737-800'],['NBO','DAR','肯尼亚航空','KQ480',14,'B737-800'],
  ['LOS','ACC','卢旺达航空','WB202',14,'A320neo'],['LOS','ABJ','卢旺达航空','WB101',14,'A320neo'],
  ['JNB','CPT','英国航空','BA6410',84,'B737-800'],['CMN','ACC','摩洛哥皇家航空','AT532',7,'B737-800'],
  // 亚洲内部
  ['PEK','PVG','中国国际航空','CA1501',140,'A330-300'],['PEK','CAN','中国国际航空','CA1315',105,'A321neo'],
  ['PEK','SZX','中国国际航空','CA1313',84,'B737-800'],['PEK','CTU','中国国际航空','CA4102',56,'A321neo'],
  ['PEK','HGH','中国国际航空','CA1702',56,'A321neo'],['PEK','XIY','中国国际航空','CA1201',56,'A321neo'],
  ['PVG','CTU','东方航空','MU5405',56,'A321neo'],['PVG','WUH','东方航空','MU2501',56,'A321neo'],
  ['CAN','KMG','南方航空','CZ3401',56,'A321neo'],['HKG','PEK','国泰航空','CX390',42,'A330-300'],
  ['HKG','PVG','国泰航空','CX368',56,'A330-300'],['HKG','TPE','国泰航空','CX400',84,'A330-300'],
  ['TPE','HKG','长荣航空','BR857',56,'A321neo'],['TPE','TYO','长荣航空','BR198',42,'B787-9'],
  ['TYO','OSA','日本航空','JL101',140,'B737-800'],['TYO','ICN','日本航空','JL029',84,'B787-8'],
  ['TYO','PEK','日本航空','JL021',28,'B787-9'],['TYO','PVG','日本航空','JL087',28,'B787-9'],
  ['ICN','PEK','大韩航空','KE853',42,'B777-300ER'],['ICN','PVG','大韩航空','KE895',42,'B747-8i'],
  ['ICN','TYO','大韩航空','KE703',84,'B777-300ER'],['BKK','ICN','泰国国际航空','TG614',42,'A380-800'],
  ['SIN','BKK','新加坡航空','SQ970',70,'A350-900'],['SIN','KUL','新加坡航空','SQ108',84,'A350-900'],
  ['SIN','CGK','新加坡航空','SQ956',70,'B777-300ER'],['SIN','MNL','新加坡航空','SQ910',42,'B787-10'],
  ['SIN','HKG','新加坡航空','SQ872',56,'B777-300ER'],['SIN','TPE','新加坡航空','SQ876',28,'B787-10'],
  ['SIN','SGN','新加坡航空','SQ185',28,'A350-900'],['BKK','HKG','泰国国际航空','TG600',56,'A350-900'],
  ['BKK','SGN','泰国国际航空','TG550',70,'A350-900'],['KUL','BKK','马来西亚航空','MH784',42,'B737-800'],
  ['KUL','CGK','马来西亚航空','MH721',84,'B737-800'],['MNL','HKG','菲律宾航空','PR300',42,'A321neo'],
  ['HAN','SGN','越南航空','VN213',140,'A321neo'],['HAN','ICN','越南航空','VN414',28,'A350-900'],
  ['DEL','BOM','印度航空','AI805',140,'A320neo'],['DEL','BLR','印度航空','AI803',105,'A320neo'],
  ['DEL','SIN','印度航空','AI380',21,'B787-8'],['DEL','DAC','印度航空','AI231',28,'A320neo'],
  ['BOM','SIN','新加坡航空','SQ421',21,'B787-8'],['DAC','DEL','孟加拉航空','BG147',14,'B787-8'],
  ['KHI','DEL','巴基斯坦航空','PK709',14,'A320neo'],['CGK','DEL','印尼鹰航','GA88',7,'B777-300ER'],
  ['CMB','SIN','斯里兰卡航空','UL308',14,'A330-300'],['MLE','SIN','新加坡航空','SQ451',7,'B787-8'],
  // 亚洲—大洋洲 / 大洋洲内部
  ['SIN','SYD','新加坡航空','SQ231',42,'A380-800'],['SIN','MEL','新加坡航空','SQ217',35,'B777-300ER'],
  ['SIN','AKL','新加坡航空','SQ282',14,'B787-9'],['SIN','PER','新加坡航空','SQ223',21,'B787-9'],
  ['HKG','SYD','国泰航空','CX101',28,'A350-1000'],['HKG','MEL','国泰航空','CX163',21,'A350-1000'],
  ['TYO','SYD','日本航空','JL771',21,'B787-9'],['BKK','SYD','泰国国际航空','TG475',14,'A350-900'],
  ['PEK','SYD','中国国际航空','CA173',7,'B777-300ER'],['DEL','SYD','印度航空','AI302',7,'B787-8'],
  ['TPE','SYD','长荣航空','BR315',7,'B787-9'],['SYD','MEL','澳洲航空','QF401',140,'B737-800'],
  ['SYD','AKL','澳洲航空','QF143',56,'B737-800'],['SYD','PER','澳洲航空','QF648',42,'A320neo'],
  ['MEL','AKL','新西兰航空','NZ124',42,'B737-800'],
];

// 国家/地区：ISO3 → [GDP(十亿美元) 2000,2010,2020,2024, 人口(百万) 2000,2010,2020,2024]
const COUNTRY_DATA = {
  USA:[10250,15049,21060,28781,282.2,309.3,331.5,340.1],CHN:[1211,6087,14688,18533,1262.6,1337.7,1411.1,1409.7],
  JPN:[4968,5759,5040,4070,126.8,128.1,126.3,123.7],DEU:[1947,3399,3887,4591,82.2,81.3,83.2,84.5],
  IND:[468,1676,2672,3937,1056.6,1234.3,1396.4,1441.7],GBR:[1665,2491,2698,3495,58.9,62.8,67.1,69.1],
  FRA:[1365,2645,2647,3130,60.9,65.0,67.6,68.4],ITA:[1146,2134,1897,2328,56.9,59.3,59.4,58.9],
  BRA:[655,2208,1476,2179,175.9,196.4,213.2,212.0],CAN:[744,1617,1655,2242,30.7,34.0,38.0,41.0],
  RUS:[260,1525,1493,2056,146.8,143.2,145.6,146.1],KOR:[576,1144,1644,1761,47.0,49.6,51.8,51.7],
  AUS:[415,1149,1326,1790,19.0,22.0,25.7,26.7],ESP:[598,1422,1278,1647,40.6,46.6,47.4,48.8],
  MEX:[707,1057,1091,1852,97.9,112.5,126.0,130.9],IDN:[166,755,1059,1396,214.1,244.0,273.5,283.5],
  NLD:[417,847,909,1143,15.9,16.6,17.4,17.9],TUR:[274,776,720,1114,64.1,73.2,84.1,87.5],
  SAU:[189,528,734,1106,21.5,29.4,36.0,33.3],CHE:[279,583,741,938,7.2,7.8,8.6,8.9],
  POL:[172,479,599,845,38.3,38.0,37.9,37.6],ARG:[284,424,389,604,37.1,40.9,45.4,46.7],
  BEL:[236,481,525,655,10.3,10.9,11.5,11.8],SWE:[262,496,547,623,8.9,9.4,10.4,10.6],
  IRL:[100,222,425,564,3.8,4.6,5.0,5.3],AUT:[197,392,435,541,8.0,8.4,8.9,9.1],
  THA:[126,341,500,548,63.0,68.3,71.5,71.7],ISR:[132,238,413,540,6.3,7.6,9.2,9.8],
  NOR:[171,429,367,526,4.5,4.9,5.4,5.5],ARE:[104,290,359,537,3.5,8.5,9.3,11.0],
  PHL:[83,208,361,471,77.9,94.6,112.2,115.8],VNM:[31,147,346,476,79.9,88.4,96.6,101.0],
  MYS:[94,255,337,440,23.2,28.2,33.2,35.6],BGD:[53,115,374,455,129.2,148.4,167.4,173.6],
  IRN:[110,486,240,464,65.6,75.4,87.3,93.2],DNK:[164,321,355,409,5.3,5.5,5.8,6.0],
  ZAF:[151,417,337,403,45.7,51.8,58.8,64.0],COL:[99,286,270,386,39.6,44.8,50.9,52.9],
  EGY:[100,219,365,348,71.4,87.3,107.5,116.5],CHL:[78,218,253,344,15.3,17.0,19.3,19.8],
  PAK:[82,177,300,374,154.4,194.5,227.2,251.3],FIN:[126,249,271,308,5.2,5.4,5.5,5.6],
  CZE:[62,209,246,345,10.3,10.5,10.7,10.9],ROU:[37,166,251,370,22.4,20.2,19.3,19.0],
  PRT:[118,238,229,299,10.3,10.6,10.3,10.6],KAZ:[18,148,171,288,14.9,16.3,18.8,20.3],
  PER:[51,147,202,282,26.4,29.0,33.0,34.2],IRQ:[35,139,184,264,24.7,31.0,42.6,46.0],
  NZL:[54,146,212,258,3.9,4.4,5.1,5.3],GRC:[130,297,189,252,10.8,11.1,10.7,10.4],
  DZA:[55,177,145,260,31.0,37.0,44.0,47.4],QAT:[18,125,144,221,0.6,1.9,2.7,3.0],
  NGA:[69,361,432,300,122.9,160.9,208.3,232.7],HUN:[47,132,157,223,10.2,10.0,9.8,9.6],
  UKR:[32,141,156,189,49.2,45.9,44.1,37.9],KWT:[38,116,106,160,2.1,3.0,4.3,4.9],
  MAR:[39,93,121,152,28.6,32.3,36.7,38.1],ETH:[12,30,108,145,67.0,89.2,117.2,132.1],
  SVK:[29,91,106,142,5.4,5.4,5.5,5.4],DOM:[24,54,79,127,8.6,10.2,11.1,11.4],
  ECU:[18,70,99,122,12.5,14.9,17.5,18.1],KEN:[13,45,100,116,31.9,41.5,52.0,56.2],
  AGO:[9,82,50,92,16.4,23.4,33.4,37.9],OMN:[20,59,64,110,2.4,3.6,4.7,5.3],
  GTM:[19,41,78,110,11.7,14.4,17.4,18.4],BGR:[13,50,70,108,8.2,7.4,6.9,6.4],
  VEN:[117,318,95,102,24.2,28.4,28.4,28.4],UZB:[14,49,60,101,24.7,28.6,34.2,37.5],
  LUX:[21,53,65,91,0.4,0.5,0.6,0.7],HRV:[22,59,58,89,4.4,4.3,4.0,3.9],
  PAN:[17,32,54,87,2.9,3.6,4.3,4.5],CRI:[16,36,62,95,4.0,4.7,5.1,5.3],
  TZA:[10,32,62,80,34.5,45.6,61.7,70.5],LKA:[16,57,81,85,18.8,20.2,21.9,22.1],
  URY:[20,40,54,82,3.3,3.4,3.4,3.4],BLR:[13,57,61,76,10.0,9.5,9.4,9.1],
  GHA:[5,32,70,75,19.7,25.5,32.2,34.4],SRB:[7,42,53,82,7.5,7.3,6.9,6.6],
  LTU:[12,37,57,82,3.5,3.1,2.8,2.9],CIV:[11,27,61,86,16.8,22.4,28.2,31.2],
  COD:[19,22,49,72,48.6,66.4,92.9,109.3],SVN:[20,48,54,72,2.0,2.1,2.1,2.1],
  AZE:[5,53,42,76,8.0,9.1,10.1,10.2],MMR:[9,50,79,68,47.4,50.6,53.7,54.6],
  TKM:[5,22,45,60,4.5,5.3,6.3,7.0],UGA:[6,20,38,55,24.0,32.9,44.4,50.0],
  TUN:[21,44,39,54,9.7,10.6,11.9,12.3],JOR:[8,27,44,53,5.1,7.3,10.2,11.5],
  CMR:[10,26,40,53,15.5,20.3,26.5,29.1],BOL:[8,20,37,48,8.5,10.0,11.8,12.4],
  PRY:[7,20,35,45,5.3,6.2,7.1,6.9],LVA:[8,24,34,45,2.4,2.1,1.9,1.9],
  BHR:[9,26,35,47,0.7,1.2,1.5,1.6],EST:[6,20,31,43,1.4,1.3,1.3,1.4],
  NPL:[6,16,33,44,24.0,27.0,29.4,29.7],LBY:[38,75,22,45,5.4,6.2,6.7,7.4],
  KHM:[4,11,26,46,12.6,14.5,16.3,17.6],ISL:[9,14,22,33,0.28,0.32,0.37,0.39],
  CYP:[10,26,25,34,0.8,1.1,1.2,1.4],PRK:[11,20,18,20,22.9,24.5,25.9,26.5],
  CUB:[31,64,107,95,11.1,11.3,11.3,11.0],MNG:[1.1,7.2,13,22,2.4,2.7,3.3,3.5],
  LAO:[1.7,7.1,15,15,5.4,6.2,7.3,7.7],ZWE:[6.7,12,21,35,12.2,13.0,15.7,16.6],
  SEN:[5,13,24,34,10.0,13.0,16.7,18.5],ZMB:[4,20,18,25,10.4,13.6,18.9,21.3],
  SDN:[12,52,27,30,26.3,34.5,44.4,50.4],AFG:[3.5,16,20,17,20.1,29.2,39.0,42.6],
  YEM:[10,31,20,16,18.6,25.2,33.3,40.3],SYR:[19,60,20,12,16.4,22.3,21.0,23.6],
  PNG:[3.5,12,24,31,5.2,7.1,9.9,10.8],ALB:[3.5,12,15,25,3.1,2.9,2.8,2.8],
  MLT:[4,9,15,22,0.39,0.41,0.52,0.55],MOZ:[4,10,14,23,17.8,23.5,31.2,34.6],
  ARM:[1.9,9.3,13,25,3.1,2.9,2.8,3.0],GEO:[3.1,11.6,15.8,33,4.4,3.8,3.7,3.7],
  MDA:[1.3,5.8,11.9,18,3.6,2.9,2.6,2.5],JAM:[9,13,14,20,2.6,2.7,2.8,2.8],
  TTO:[8,22,21,28,1.3,1.3,1.5,1.5],HND:[7,16,24,37,6.6,8.3,10.2,10.8],
  SLV:[11,18,25,35,6.3,6.1,6.3,6.3],NIC:[5,9,13,19,5.1,5.6,6.6,7.1],
  BIH:[5.5,17,20,29,3.7,3.7,3.3,3.2],MKD:[3.8,9.4,12,16,2.0,2.1,1.8,1.8],
  KGZ:[1.4,4.8,7.8,15,4.9,5.4,6.6,7.2],TJK:[0.9,5.6,8.1,13,6.2,7.6,9.3,10.5],
  MDG:[3.9,9.9,13,17,16.2,21.7,28.2,31.9],MLI:[3,10,17,21,11.2,15.3,21.2,24.0],
  BFA:[3,9,17,21,11.9,16.1,22.5,24.1],NER:[2.2,5.7,13,17,11.6,16.6,24.3,27.0],
  TCD:[1.7,11,11,13,8.4,11.9,16.6,19.3],SOM:[2,3,7,12,8.7,12.0,16.5,19.0],
  RWA:[2.2,5.8,10,14,8.2,10.5,13.1,14.3],BDI:[0.7,2,3,3,6.7,8.7,11.5,13.6],
  MWI:[2.4,5.4,11,11,11.4,15.0,19.7,21.7],MUS:[4.7,10,11,16,1.2,1.25,1.27,1.26],
  BWA:[5.7,13,15,19,1.7,2.0,2.3,2.5],NAM:[3.9,11,10,13,1.8,2.0,2.4,2.7],
  GAB:[5,15,15,21,1.3,1.7,2.2,2.5],GNQ:[1.5,12,10,12,0.5,0.7,1.0,1.2],
  COG:[3.2,12,11,15,3.1,4.1,5.7,6.5],BEN:[2.3,6.5,15,21,7.0,9.5,12.6,14.5],
  TGO:[1.3,3.4,7.6,10,5.0,6.8,8.7,9.5],SLE:[0.9,2.6,4.1,5,4.6,6.4,8.3,8.6],
  LBR:[0.5,1.3,3.4,4.7,2.9,3.9,5.1,5.6],CAF:[1,2,2.3,2.8,3.8,4.7,5.3,5.6],
  ERI:[0.6,1.2,2.1,2.5,3.2,3.5,3.6,3.5],SSD:[2.5,5,6,5,6.1,9.6,11.0,11.6],
  LBN:[17,38,31,20,4.4,5.0,5.6,5.8],PSE:[4,10,16,18,3.0,3.8,4.8,5.5],
  MNE:[1,4.1,5.5,8,0.6,0.6,0.6,0.6],BRN:[6,13,12,15,0.33,0.39,0.44,0.46],
  MDV:[0.6,2.3,3.7,7,0.3,0.37,0.54,0.53],FJI:[1.7,3.2,5.1,5.8,0.8,0.86,0.9,0.93],
  GUY:[1.1,2.3,5.5,21,0.75,0.75,0.8,0.83],SUR:[0.9,4.5,4.1,4.5,0.5,0.5,0.6,0.6],
  BTN:[0.4,1.6,2.4,3,0.6,0.7,0.77,0.79],TLS:[0.4,0.9,1.7,2,0.9,1.1,1.3,1.4],
  LSO:[0.9,2.4,2.3,2.3,1.9,2.0,2.1,2.3],SWZ:[1.5,4.5,4.7,5,1.0,1.1,1.2,1.2],
  GMB:[0.4,1.3,1.8,2.6,1.4,1.9,2.4,2.8],GNB:[0.4,0.8,1.4,2,1.2,1.5,2.0,2.2],
  MRT:[1.3,4.1,7.6,10.6,2.7,3.6,4.6,5.2],DJI:[0.6,1.1,2.4,4.1,0.7,0.85,1.1,1.2],
  BHS:[3.3,7.9,9.8,14.3,0.3,0.36,0.39,0.4],BRB:[2.5,4.5,4.7,6.9,0.27,0.28,0.28,0.28],
  BLZ:[0.8,1.4,1.6,2.5,0.25,0.32,0.39,0.42],HTI:[4,6.6,14.5,24,8.4,9.8,11.3,11.8],
  ABW:[1.9,2.5,2.6,3.6,0.09,0.1,0.107,0.108],BMU:[3.5,5.5,6.9,7.8,0.063,0.065,0.064,0.064],
  CYM:[2,4,5.6,6.6,0.04,0.05,0.066,0.07],CUW:[2,2.8,2.6,3,0.13,0.15,0.155,0.16],
  VIR:[2,3.5,4.2,4.7,0.11,0.11,0.1,0.1],GUM:[3,4.5,5.8,6.9,0.155,0.16,0.17,0.17],
  MNP:[1,1,1,1.1,0.07,0.05,0.05,0.05],ASM:[0.5,0.6,0.7,0.8,0.058,0.056,0.05,0.05],
  PYF:[3.4,5.4,5.8,6,0.24,0.27,0.28,0.28],NCL:[2.6,6.5,9.3,9.6,0.21,0.25,0.27,0.27],
  GRL:[1.1,2.5,3.1,3.3,0.056,0.057,0.056,0.057],FRO:[1.1,2.2,3.2,3.6,0.046,0.048,0.049,0.05],
  IMN:[1.5,4,6.3,7.4,0.075,0.08,0.085,0.085],CHI:[4,8,11,12,0.15,0.16,0.17,0.17],
  LIE:[2.5,5.2,6.4,7.8,0.033,0.036,0.039,0.04],AND:[1.4,2.8,2.9,3.8,0.065,0.08,0.078,0.08],
  MCO:[2.6,5.4,6.8,9.2,0.032,0.035,0.039,0.039],SMR:[0.9,1.4,1.6,1.9,0.027,0.03,0.034,0.034],
  VAT:[0.1,0.2,0.2,0.2,0.001,0.001,0.001,0.001],GIB:[0.5,1.5,2.3,2.7,0.027,0.03,0.032,0.033],
  SHN:[0.1,0.1,0.1,0.1,0.006,0.006,0.006,0.006],SPM:[0.2,0.2,0.2,0.2,0.006,0.006,0.006,0.006],
  MSR:[0.1,0.1,0.1,0.1,0.005,0.005,0.005,0.005],AIA:[0.1,0.2,0.3,0.4,0.012,0.014,0.016,0.016],
  TCA:[0.2,0.8,1.2,1.4,0.019,0.03,0.045,0.046],VGB:[0.7,1.1,1.3,1.5,0.02,0.027,0.03,0.03],
  CYN:[1,2.5,3.5,4,0.2,0.28,0.38,0.4],SAH:[0.5,0.8,0.9,1,0.3,0.4,0.5,0.6],ESH:[0.5,0.8,0.9,1,0.3,0.4,0.5,0.6],
  FLK:[0.07,0.1,0.1,0.1,0.003,0.003,0.003,0.003],ATF:[0.01,0.01,0.01,0.01,0.0002,0.0002,0.0002,0.0002],
  KOS:[2,5,8,11,1.7,1.8,1.8,1.8],SOL:[1,1.5,2.5,3.5,2.0,2.9,4.0,4.5],TWN:[331,446,673,790,22.2,23.1,23.6,23.4],
  HKG:[177,228,344,407,6.7,7.0,7.5,7.5],MAC:[6,28,26,47,0.4,0.5,0.6,0.7],PRI:[41,98,103,117,3.8,3.7,3.3,3.2],
  SGP:[96,240,348,525,4.0,5.1,5.7,6.0],GUF:[1.5,4,4.5,5,0.16,0.23,0.29,0.31],MTQ:[8,11,11,12,0.39,0.4,0.37,0.36],
  GLP:[9,12,12,13,0.42,0.41,0.39,0.38],REU:[13,20,21,24,0.72,0.83,0.86,0.88],MYT:[1.5,2.5,3,3.6,0.16,0.2,0.26,0.33],
  MAF:[0.4,0.5,0.6,0.6,0.03,0.03,0.03,0.03],SXM:[0.5,0.9,1.2,1.6,0.03,0.035,0.04,0.04],BLM:[0.3,0.5,0.6,0.7,0.01,0.01,0.01,0.01],
  GGY:[2.5,3.5,4,5,0.06,0.06,0.063,0.064],JEY:[3,4.5,5.5,6.5,0.09,0.095,0.1,0.1],ALA:[1.2,1.5,1.6,1.8,0.027,0.028,0.03,0.03],
  CXR:[0.05,0.1,0.1,0.1,0.002,0.002,0.002,0.002],CCK:[0.05,0.1,0.1,0.1,0.0006,0.0006,0.0006,0.0006],NFK:[0.05,0.1,0.1,0.1,0.002,0.002,0.002,0.002],
  HMD:[0.01,0.01,0.01,0.01,0,0,0,0],UMI:[0.01,0.01,0.01,0.01,0.0003,0.0003,0.0003,0.0003],SGS:[0.01,0.01,0.01,0.01,0.00003,0.00003,0.00003,0.00003],
  IOT:[0.05,0.1,0.1,0.1,0.003,0.003,0.003,0.003],WSM:[0.3,0.7,0.9,1.1,0.17,0.19,0.2,0.22],TON:[0.2,0.4,0.5,0.6,0.1,0.1,0.1,0.1],
  KIR:[0.07,0.15,0.2,0.25,0.08,0.1,0.12,0.13],FSM:[0.2,0.3,0.4,0.45,0.11,0.1,0.11,0.115],MHL:[0.1,0.15,0.2,0.25,0.05,0.05,0.04,0.04],
  PLW:[0.1,0.2,0.25,0.3,0.02,0.02,0.018,0.018],NRU:[0.02,0.05,0.1,0.15,0.01,0.01,0.011,0.012],VUT:[0.3,0.7,1,1.2,0.19,0.24,0.3,0.33],
  SLB:[0.4,0.9,1.5,1.8,0.43,0.53,0.7,0.76],COK:[0.1,0.2,0.3,0.3,0.018,0.02,0.015,0.015],NIU:[0.01,0.02,0.03,0.03,0.002,0.002,0.002,0.002],
  TKL:[0.01,0.01,0.01,0.01,0.0015,0.0015,0.0015,0.0015],PCN:[0.01,0.01,0.01,0.01,0.00005,0.00005,0.00005,0.00005],WLF:[0.1,0.15,0.2,0.2,0.015,0.015,0.015,0.015],
  ATG:[0.8,1.2,1.5,2.2,0.08,0.09,0.09,0.09],DMA:[0.4,0.5,0.6,0.7,0.07,0.07,0.07,0.07],GRD:[0.5,0.8,1,1.3,0.1,0.1,0.1,0.1],
  KNA:[0.4,0.7,1,1.2,0.045,0.05,0.05,0.05],LCA:[0.7,1.2,1.6,2.2,0.16,0.16,0.16,0.16],VCT:[0.4,0.7,0.9,1.1,0.11,0.11,0.11,0.11],
  GIN:[3,5,15,23,8.8,11.0,13.5,15.1],COM:[0.4,0.9,1.2,1.4,0.5,0.7,0.85,0.9],CPV:[0.6,1.6,1.7,2.6,0.45,0.5,0.52,0.53],
  STP:[0.1,0.25,0.47,0.75,0.14,0.17,0.21,0.23],SYC:[0.6,1,1.2,2.2,0.08,0.09,0.1,0.11],
};

/* ---------- 2. 工具函数 ---------- */
const DEG = Math.PI / 180;
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
const lerp = (a, b, t) => a + (b - a) * t;
function latLonToVec3(lat, lon, r = 1, out = new THREE.Vector3()) {
  const la = lat * DEG, lo = lon * DEG, c = Math.cos(la);
  return out.set(c * Math.cos(lo) * r, Math.sin(la) * r, -c * Math.sin(lo) * r);   // 与 SphereGeometry 的 UV 展开一致
}
function interp(xs, ys, x) {
  if (x <= xs[0]) return ys[0];
  for (let i = 1; i < xs.length; i++) if (x <= xs[i]) return lerp(ys[i - 1], ys[i], (x - xs[i - 1]) / (xs[i] - xs[i - 1]));
  return ys[ys.length - 1];
}
const nf = new Intl.NumberFormat('zh-CN', { maximumFractionDigits: 0 });
function fmt(metric, v) {
  if (v == null || !isFinite(v)) return '无数据';
  if (metric === 'gdp') {
    const y = v * 10;                                   // 十亿美元 → 亿美元
    return y >= 10000 ? (y / 10000).toFixed(2) + ' 万亿美元' : nf.format(Math.round(y)) + ' 亿美元';
  }
  if (metric === 'pop') {
    const w = v * 100;                                  // 百万人 → 万人
    return w >= 10000 ? (w / 10000).toFixed(2) + ' 亿人' : (w >= 100 ? nf.format(Math.round(w)) : w.toFixed(1)) + ' 万人';
  }
  return (v >= 100 ? nf.format(Math.round(v)) : v.toFixed(1)) + ' 万架次';
}
function fmtShort(metric, v) {
  if (v == null || !isFinite(v)) return '—';
  if (metric === 'gdp') { const y = v * 10; return y >= 10000 ? (y / 10000).toFixed(1) + ' 万亿' : nf.format(Math.round(y)) + ' 亿'; }
  if (metric === 'pop') { const w = v * 100; return w >= 10000 ? (w / 10000).toFixed(1) + ' 亿' : (w >= 10 ? nf.format(Math.round(w)) : w.toFixed(1)) + ' 万'; }
  return (v >= 10 ? nf.format(Math.round(v)) : v.toFixed(1)) + ' 万';
}
const fmtCoord = (lat, lon) => `${Math.abs(lat).toFixed(2)}°${lat >= 0 ? 'N' : 'S'}, ${Math.abs(lon).toFixed(2)}°${lon >= 0 ? 'E' : 'W'}`;

/* ---------- 3. 指标与数据模型 ---------- */
const METRICS = {
  gdp: { label: 'GDP', stops: [[255, 224, 138], [255, 179, 71], [255, 122, 69], [232, 65, 60]], city: [5, 2000], country: [1, 30000] },
  pop: { label: '人口', stops: [[127, 227, 255], [63, 169, 255], [91, 108, 255], [160, 75, 255]], city: [0.1, 37], country: [0.05, 1500] },
  fl: { label: '航班量', stops: [[141, 255, 176], [52, 224, 161], [18, 184, 134], [11, 114, 133]], city: [2, 130], country: [1, 900], route: [3, 150] },
};
function colorAt(metric, t) {
  const s = METRICS[metric].stops; t = clamp(t, 0, 1) * (s.length - 1);
  const i = Math.min(s.length - 2, Math.floor(t)), f = t - i;
  return [lerp(s[i][0], s[i + 1][0], f), lerp(s[i][1], s[i + 1][1], f), lerp(s[i][2], s[i + 1][2], f)];
}
function norm(metric, v, kind) {                     // 对数归一化（固定值域，跨年份可比）
  const [lo, hi] = METRICS[metric][kind];
  return clamp(Math.log(Math.max(v, lo) / lo) / Math.log(hi / lo), 0, 1);
}

const cityById = new Map();
const cities = CITIES.map(([id, zh, en, iso, lat, lon, gdp, pop, fl], index) => {
  const k = COVID[iso] ?? 0.4;
  const flKeys = [fl[0], fl[1], fl[2], fl[2] * k, fl[2] * (k + (1 - k) * 0.35), fl[2] * (k + (1 - k) * 0.75), fl[3]];
  const series = { gdp: new Float32Array(NY), pop: new Float32Array(NY), fl: new Float32Array(NY) };
  for (let y = Y0; y <= Y1; y++) {
    series.gdp[y - Y0] = interp(KY, gdp, y);
    series.pop[y - Y0] = interp(KY, pop, y);
    series.fl[y - Y0] = interp(FY, flKeys, y);
  }
  const c = { index, id, zh, en, iso, lat, lon, series, pos: latLonToVec3(lat, lon), routes: [], country: null };
  cityById.set(id, c);
  return c;
});

const countryByCode = new Map();
for (const [code, arr] of Object.entries(COUNTRY_DATA)) {
  const g = arr.slice(0, 4), p = arr.slice(4, 8);
  const s = { gdp: new Float32Array(NY), pop: new Float32Array(NY), fl: null };
  for (let y = Y0; y <= Y1; y++) { s.gdp[y - Y0] = interp(KY, g, y); s.pop[y - Y0] = interp(KY, p, y); }
  countryByCode.set(code, { code, series: s, cities: [], zh: code, en: code, center: null, path: null });
}
for (const c of cities) {
  const k = countryByCode.get(c.iso);
  if (k) { k.cities.push(c); c.country = k; }
  else c.country = { code: c.iso, zh: c.iso, en: c.iso, cities: [c], series: null };
}
for (const k of countryByCode.values()) {
  if (!k.cities.length) continue;
  const s = new Float32Array(NY);
  for (const c of k.cities) for (let i = 0; i < NY; i++) s[i] += c.series.fl[i];
  k.series.fl = s;                                   // 国家航班量 = 该国所列城市之和
}
function val(series, year) {
  const f = clamp(year - Y0, 0, NY - 1), i = Math.floor(f), j = Math.min(NY - 1, i + 1);
  return lerp(series[i], series[j], f - i);
}

const routes = [];
for (const [a, b, airline, no, weekly, aircraft] of ROUTES) {
  const A = cityById.get(a), B = cityById.get(b);
  if (!A || !B) { console.warn('[globe] 航线缺少城市：', a, b); continue; }
  const dist = A.pos.angleTo(B.pos) * 6371;
  const r = { a: A, b: B, airline, no, weekly, aircraft, dist, mins: Math.round((dist / 850 + 0.45) * 60), series: new Float32Array(NY), index: routes.length };
  for (let y = Y0; y <= Y1; y++) {
    const fy = y - Y0;
    r.series[fy] = weekly * Math.sqrt((A.series.fl[fy] / A.series.fl[2019 - Y0]) * (B.series.fl[fy] / B.series.fl[2019 - Y0]));
  }
  A.routes.push(r); B.routes.push(r); routes.push(r);
}

/* ---------- 4. 渲染器 / 场景 ---------- */
const canvas = $('scene');
let renderer;
try {
  renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
} catch (e) {
  document.querySelector('.ld-ring').style.display = 'none';
  setLoad(0, '无法创建 WebGL 上下文：请使用支持 WebGL 的现代浏览器并开启硬件加速');
  throw e;
}
renderer.setClearColor(0x03050d, 1);
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(42, 1, 0.1, 300);
const maxAniso = renderer.capabilities.getMaxAnisotropy();
const view = { w: window.innerWidth, h: window.innerHeight };
const state = {
  metric: 'gdp', year: Y1, playing: false, speed: 1,
  rotate: true, rotSpeed: 1, sunAz: -48,
  layers: { cities: true, routes: true, heat: true, lights: true, clouds: true, atmo: true },
  selected: null, fly: null,
};

/* ---------- 5. 地球 / 云层 / 大气 / 星空 ---------- */
const TEX_BASE = [
  'https://cdn.jsdelivr.net/gh/mrdoob/three.js@r160/examples/textures/planets/',
  'https://fastly.jsdelivr.net/gh/mrdoob/three.js@r160/examples/textures/planets/',
  'https://raw.githubusercontent.com/mrdoob/three.js/r160/examples/textures/planets/',
  'https://threejs.org/examples/textures/planets/',
];
const texUrls = name => TEX_BASE.map(b => b + name);
const TEX = {
  day: texUrls('earth_atmos_2048.jpg'), dayHi: texUrls('earth_atmos_4096.jpg'),
  night: texUrls('earth_lights_2048.png'), spec: texUrls('earth_specular_2048.jpg'),
  normal: texUrls('earth_normal_2048.jpg'), clouds: texUrls('earth_clouds_1024.png'),
};
const texLoader = new THREE.TextureLoader();
texLoader.setCrossOrigin('anonymous');
function loadTex(urls) {
  return new Promise((resolve, reject) => {
    let i = 0;
    const next = () => {
      if (i >= urls.length) { reject(new Error('texture failed: ' + urls[0])); return; }
      texLoader.load(urls[i++], t => { t.anisotropy = maxAniso; resolve(t); }, undefined, next);
    };
    next();
  });
}
function solidTex(r, g, b, a = 255) {
  const t = new THREE.DataTexture(new Uint8Array([r, g, b, a]), 1, 1);
  t.needsUpdate = true;
  return t;
}

const EARTH_VS = `
varying vec2 vUv; varying vec3 vNormalW; varying vec3 vPosW;
void main(){
  vUv = uv;
  vec4 wp = modelMatrix * vec4(position, 1.0);
  vPosW = wp.xyz;
  vNormalW = normalize(mat3(modelMatrix) * normal);
  gl_Position = projectionMatrix * viewMatrix * wp;
}`;
const EARTH_FS = `
uniform sampler2D uDay, uNight, uSpec, uNormalMap, uHeat;
uniform vec3 uSunDir;
uniform float uHeatOpacity, uLights, uDayNight, uAtmo, uNormalScale;
varying vec2 vUv; varying vec3 vNormalW; varying vec3 vPosW;
void main(){
  vec3 N = normalize(vNormalW);
  vec3 V = normalize(cameraPosition - vPosW);
  vec3 L = normalize(uSunDir);
  // 切线空间（经度方向 / 纬度方向）法线贴图
  vec3 T = normalize(cross(vec3(0.0, 1.0, 0.0), N) + vec3(1e-5, 0.0, 0.0));
  vec3 B = cross(N, T);
  vec3 nm = texture2D(uNormalMap, vUv).xyz * 2.0 - 1.0;
  vec3 Nd = normalize(T * nm.x * uNormalScale + B * nm.y * uNormalScale + N * max(nm.z, 0.2));

  float ndl = dot(N, L);
  float day = mix(1.0, smoothstep(-0.14, 0.24, ndl), uDayNight);       // 柔和的晨昏线
  float diff = max(dot(Nd, L), 0.0);
  float light = mix(1.0, 0.22 + 0.9 * diff, uDayNight);

  vec3 dayCol = texture2D(uDay, vUv).rgb;
  vec3 nightCol = texture2D(uNight, vUv).rgb;
  float water = texture2D(uSpec, vUv).r;

  vec3 lit = dayCol * light * 1.08;
  vec3 H = normalize(L + V);
  lit += vec3(1.0, 0.93, 0.8) * pow(max(dot(Nd, H), 0.0), 48.0) * water * 0.5 * day * uDayNight;   // 海面高光

  vec3 dark = dayCol * vec3(0.03, 0.045, 0.085) + vec3(0.004, 0.008, 0.02);
  vec3 col = mix(dark, lit, day);

  vec4 heat = texture2D(uHeat, vUv);                                       // 国家/地区热力
  col = mix(col, heat.rgb * mix(0.72, 1.0, day), heat.a * uHeatOpacity);

  float nightMask = (1.0 - smoothstep(-0.22, 0.1, ndl)) * uDayNight;
  vec3 lights = pow(nightCol, vec3(1.35)) * vec3(1.0, 0.84, 0.58) * 2.2;   // 夜晚城市灯光
  col += lights * nightMask * uLights * (1.0 - heat.a * uHeatOpacity * 0.6);

  float fres = pow(1.0 - max(dot(N, V), 0.0), 3.2);                        // 地表边缘大气
  col += vec3(0.28, 0.55, 1.0) * fres * (0.08 + 0.5 * day) * uAtmo;
  gl_FragColor = vec4(col, 1.0);
}`;
const CLOUD_FS = `
uniform sampler2D uCloud; uniform vec3 uSunDir; uniform float uOpacity, uDayNight;
varying vec2 vUv; varying vec3 vNormalW; varying vec3 vPosW;
void main(){
  vec4 c = texture2D(uCloud, vUv);
  float a = c.r * c.a * uOpacity;
  float ndl = dot(normalize(vNormalW), normalize(uSunDir));
  float day = mix(1.0, smoothstep(-0.18, 0.3, ndl), uDayNight);
  gl_FragColor = vec4(mix(vec3(0.04, 0.06, 0.11), vec3(1.0), day), a);
}`;
const ATMO_VS = `
varying vec3 vPosW;
void main(){ vec4 wp = modelMatrix * vec4(position, 1.0); vPosW = wp.xyz; gl_Position = projectionMatrix * viewMatrix * wp; }`;
const ATMO_FS = `
uniform vec3 uSunDir; uniform float uRa, uIntensity, uDayNight;
varying vec3 vPosW;
void main(){
  vec3 C = cameraPosition;
  vec3 D = normalize(vPosW - C);
  vec3 Q = C - D * dot(C, D);                    // 视线到球心的最近点
  float b = length(Q);                           // 视线到球心的距离
  float e = exp(-(uRa - 1.0) / 0.05);
  float glow = max(exp(-(b - 1.0) / 0.05) - e, 0.0) / (1.0 - e);   // 随高度指数衰减的大气光晕
  float sun = dot(Q / max(b, 1e-4), normalize(uSunDir));
  float day = mix(1.0, smoothstep(-0.4, 0.35, sun), uDayNight);
  float twilight = exp(-sun * sun * 18.0) * uDayNight;
  vec3 col = mix(vec3(0.03, 0.07, 0.2), vec3(0.28, 0.56, 1.0), day);
  col += vec3(1.0, 0.42, 0.16) * twilight * 0.35;
  gl_FragColor = vec4(col * glow * uIntensity, 1.0);
}`;

const globe = new THREE.Group();
scene.add(globe);
const sunDir = new THREE.Vector3(1, 0, 0);
const lowSpec = matchMedia('(pointer:coarse)').matches || (navigator.hardwareConcurrency || 8) <= 4;
const HEAT_W = Math.min(lowSpec ? 2048 : 4096, renderer.capabilities.maxTextureSize), HEAT_H = HEAT_W / 2;
const heatCanvas = document.createElement('canvas');
heatCanvas.width = HEAT_W; heatCanvas.height = HEAT_H;
const heatCtx = heatCanvas.getContext('2d');
const heatTex = new THREE.CanvasTexture(heatCanvas);
heatTex.anisotropy = maxAniso;

const earthU = {
  uDay: { value: solidTex(12, 34, 78) }, uNight: { value: solidTex(0, 0, 0) }, uSpec: { value: solidTex(0, 0, 0) },
  uNormalMap: { value: solidTex(128, 128, 255) }, uHeat: { value: heatTex },
  uSunDir: { value: sunDir }, uHeatOpacity: { value: 0.6 }, uLights: { value: 1 }, uDayNight: { value: 1 },
  uAtmo: { value: 1 }, uNormalScale: { value: 0.85 },
};
const earth = new THREE.Mesh(new THREE.SphereGeometry(1, 192, 96),
  new THREE.ShaderMaterial({ uniforms: earthU, vertexShader: EARTH_VS, fragmentShader: EARTH_FS }));
globe.add(earth);

const cloudU = { uCloud: { value: solidTex(0, 0, 0, 0) }, uSunDir: { value: sunDir }, uOpacity: { value: 0.82 }, uDayNight: { value: 1 } };
const clouds = new THREE.Mesh(new THREE.SphereGeometry(1.012, 96, 48),
  new THREE.ShaderMaterial({ uniforms: cloudU, vertexShader: EARTH_VS, fragmentShader: CLOUD_FS, transparent: true, depthWrite: false }));
clouds.renderOrder = 1;
globe.add(clouds);

const ATMO_R = 1.2;
const atmoU = { uSunDir: { value: sunDir }, uRa: { value: ATMO_R }, uIntensity: { value: 0.9 }, uDayNight: { value: 1 } };
const atmosphere = new THREE.Mesh(new THREE.SphereGeometry(ATMO_R, 96, 48),
  new THREE.ShaderMaterial({ uniforms: atmoU, vertexShader: ATMO_VS, fragmentShader: ATMO_FS, side: THREE.BackSide,
    transparent: true, depthWrite: false, blending: THREE.AdditiveBlending }));
atmosphere.renderOrder = 2;
scene.add(atmosphere);

// 星空
const starU = { uPR: { value: 1 } };
(function makeStars() {
  const N = 2600, pos = new Float32Array(N * 3), col = new Float32Array(N * 3), size = new Float32Array(N);
  for (let i = 0; i < N; i++) {
    const u = Math.random() * 2 - 1, th = Math.random() * Math.PI * 2, s = Math.sqrt(1 - u * u), R = 90;
    pos.set([R * s * Math.cos(th), R * u, R * s * Math.sin(th)], i * 3);
    const b = Math.pow(Math.random(), 2.2), tint = Math.random(), k = 0.35 + 0.65 * b;
    col.set([lerp(0.75, 1, tint) * k, lerp(0.82, 0.95, tint) * k, lerp(1, 0.8, tint) * k], i * 3);
    size[i] = 1 + b * 2.2;
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.BufferAttribute(pos, 3));
  g.setAttribute('aColor', new THREE.BufferAttribute(col, 3));
  g.setAttribute('aSize', new THREE.BufferAttribute(size, 1));
  const m = new THREE.ShaderMaterial({
    uniforms: starU, transparent: true, depthWrite: false, blending: THREE.AdditiveBlending,
    vertexShader: `attribute float aSize; attribute vec3 aColor; uniform float uPR; varying vec3 vColor;
      void main(){ vColor = aColor; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); gl_PointSize = aSize * uPR; }`,
    fragmentShader: `varying vec3 vColor;
      void main(){ float d = length(gl_PointCoord - 0.5) * 2.0; gl_FragColor = vec4(vColor * smoothstep(1.0, 0.0, d), 1.0); }`,
  });
  const stars = new THREE.Points(g, m);
  stars.frustumCulled = false; stars.renderOrder = -10;
  scene.add(stars);
})();

/* ---------- 6. 城市标记（发光点） ---------- */
const MARK_R = 1.004;
const cityPos = new Float32Array(cities.length * 3), citySize = new Float32Array(cities.length);
const cityCol = new Float32Array(cities.length * 3), citySel = new Float32Array(cities.length), cityPhase = new Float32Array(cities.length);
cities.forEach((c, i) => {
  cityPos.set([c.pos.x * MARK_R, c.pos.y * MARK_R, c.pos.z * MARK_R], i * 3);
  cityPhase[i] = Math.random() * 6.283;
});
const cityGeo = new THREE.BufferGeometry();
cityGeo.setAttribute('position', new THREE.BufferAttribute(cityPos, 3));
cityGeo.setAttribute('aSize', new THREE.BufferAttribute(citySize, 1));
cityGeo.setAttribute('aColor', new THREE.BufferAttribute(cityCol, 3));
cityGeo.setAttribute('aSel', new THREE.BufferAttribute(citySel, 1));
cityGeo.setAttribute('aPhase', new THREE.BufferAttribute(cityPhase, 1));
const cityU = { uScale: { value: 1 }, uTime: { value: 0 }, uMinPx: { value: 12 }, uOpacity: { value: 1 } };
const cityPoints = new THREE.Points(cityGeo, new THREE.ShaderMaterial({
  uniforms: cityU, transparent: true, depthWrite: false,
  vertexShader: `
    attribute float aSize; attribute vec3 aColor; attribute float aSel; attribute float aPhase;
    uniform float uScale, uTime, uMinPx; varying vec3 vColor; varying float vSel;
    void main(){
      vec4 mv = modelViewMatrix * vec4(position, 1.0);
      gl_Position = projectionMatrix * mv;
      float px = max(aSize * uScale / -mv.z, uMinPx);
      px *= 1.0 + 0.1 * sin(uTime * 2.6 + aPhase);
      gl_PointSize = px * (1.0 + aSel * 1.3);
      vColor = aColor; vSel = aSel;
    }`,
  fragmentShader: `
    uniform float uTime, uOpacity; varying vec3 vColor; varying float vSel;
    void main(){
      float d = length(gl_PointCoord * 2.0 - 1.0);
      if (d > 1.0) discard;
      float core = 1.0 - smoothstep(0.24, 0.36, d);
      float glow = pow(1.0 - d, 1.6);
      vec3 col = mix(vColor, vec3(1.0), core * 0.92);
      float a = max(core, glow * 0.85);
      if (vSel > 0.3) {
        float ring = smoothstep(0.06, 0.0, abs(d - 0.74));
        col = mix(col, vec3(1.0), ring);
        a = max(a, ring * vSel);
      }
      gl_FragColor = vec4(col, a * uOpacity);
    }`,
}));
cityPoints.frustumCulled = false; cityPoints.renderOrder = 5;
globe.add(cityPoints);

function updateCities() {
  const m = state.metric, y = state.year;
  for (const c of cities) {
    const t = norm(m, val(c.series[m], y), 'city');
    citySize[c.index] = lerp(0.028, 0.11, t);
    const col = colorAt(m, t), o = c.index * 3;
    cityCol[o] = col[0] / 255; cityCol[o + 1] = col[1] / 255; cityCol[o + 2] = col[2] / 255;
  }
  cityGeo.attributes.aSize.needsUpdate = true;
  cityGeo.attributes.aColor.needsUpdate = true;
}

/* ---------- 7. 航线（大圆弧 + 流动光点） ---------- */
const routeTime = { value: 0 };
const routeGroup = new THREE.Group();
globe.add(routeGroup);
const ROUTE_VS = `
varying vec2 vUv; varying float vFacing;
void main(){
  vUv = uv;
  vec4 mv = modelViewMatrix * vec4(position, 1.0);
  vFacing = abs(normalize(normalMatrix * normal).z);
  gl_Position = projectionMatrix * mv;
}`;
const ROUTE_FS = `
uniform float uTime, uDashes, uSpeed, uOpacity, uHighlight; uniform vec3 uColor;
varying vec2 vUv; varying float vFacing;
void main(){
  float f = fract(vUv.x * uDashes - uTime * uSpeed);     // 沿航线流动的相位
  float pulse = pow(f, 3.0);                              // 彗星状：头部亮、尾部渐隐
  float soft = 0.3 + 0.7 * pow(vFacing, 1.6);             // 管状几何体中心亮、边缘柔化
  float ends = smoothstep(0.0, 0.04, vUv.x) * smoothstep(1.0, 0.96, vUv.x);
  float a = (0.34 + 0.66 * pulse) * uOpacity * soft * ends;
  a = clamp(a * (1.0 + 1.3 * uHighlight), 0.0, 1.0);
  vec3 col = mix(uColor, vec3(1.0), pulse * 0.5 + uHighlight * 0.35);
  gl_FragColor = vec4(col, a);
}`;
for (const r of routes) {
  const a = r.a.pos, b = r.b.pos, omega = a.angleTo(b), sinO = Math.sin(omega);
  const h = 0.05 + 0.36 * Math.pow(omega / Math.PI, 1.1);            // 弧顶高度随距离增大
  const N = 64, pts = [];
  for (let i = 0; i <= N; i++) {
    const t = i / N;
    pts.push(new THREE.Vector3()
      .addScaledVector(a, Math.sin((1 - t) * omega) / sinO)
      .addScaledVector(b, Math.sin(t * omega) / sinO)
      .multiplyScalar(1 + h * Math.sin(Math.PI * t)));
  }
  r.samples = pts; r.len = omega;
  const tn = norm('fl', r.weekly, 'route');
  const geo = new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts), clamp(Math.round(omega * 40), 24, 72), 0.004 + 0.0045 * tn, 5, false);
  const mat = new THREE.ShaderMaterial({
    uniforms: { uTime: routeTime, uColor: { value: new THREE.Vector3(1, 1, 1) }, uDashes: { value: Math.max(1.5, omega * 2.4) },
      uSpeed: { value: 0.4 }, uOpacity: { value: 0.5 }, uHighlight: { value: 0 } },
    vertexShader: ROUTE_VS, fragmentShader: ROUTE_FS, transparent: true, depthWrite: false,
  });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.renderOrder = 4;
  r.mesh = mesh; r.mat = mat;
  routeGroup.add(mesh);
}
function updateRoutes() {
  const m = state.metric, y = state.year, c = colorAt(m, 0.6), fl = m === 'fl';
  const cr = lerp(c[0], 255, 0.4) / 255, cg = lerp(c[1], 255, 0.4) / 255, cb = lerp(c[2], 255, 0.4) / 255;
  for (const rt of routes) {
    const t = norm('fl', val(rt.series, y), 'route'), u = rt.mat.uniforms;
    u.uOpacity.value = fl ? 0.4 + 0.6 * t : 0.24 + 0.4 * t;
    u.uSpeed.value = rt.len * 2.4 * (0.1 + 0.1 * t);
    u.uColor.value.set(cr, cg, cb);
  }
}

/* ---------- 8. 国家/地区热力（Canvas 纹理） ---------- */
const ID_W = 2048, ID_H = 1024;
const idCanvas = document.createElement('canvas');
idCanvas.width = ID_W; idCanvas.height = ID_H;
const idCtx = idCanvas.getContext('2d', { willReadFrequently: true });
let geoCountries = [], idData = null, geoReady = false, heatKey = '';

function drawHeat(force) {
  if (!geoReady) return;
  const yi = Math.round(state.year), key = state.metric + '|' + yi;
  if (!force && key === heatKey) return;
  heatKey = key;
  const ctx = heatCtx, m = state.metric;
  ctx.clearRect(0, 0, HEAT_W, HEAT_H);
  for (const c of geoCountries) {
    const s = c.series && c.series[m];
    if (s) { const col = colorAt(m, norm(m, s[yi - Y0], 'country')); ctx.fillStyle = `rgba(${col[0] | 0},${col[1] | 0},${col[2] | 0},0.78)`; }
    else ctx.fillStyle = 'rgba(150,160,185,0.2)';
    ctx.fill(c.path, 'evenodd');
  }
  ctx.lineWidth = Math.max(1, HEAT_W / 4096 * 1.3); ctx.strokeStyle = 'rgba(255,255,255,0.32)'; ctx.lineJoin = 'round';
  for (const c of geoCountries) ctx.stroke(c.path);
  heatTex.needsUpdate = true;
}

function setupGeo(geo) {
  const feats = geo.features || [], sx = HEAT_W / 360, sy = HEAT_H / 180;
  idCtx.setTransform(ID_W / HEAT_W, 0, 0, ID_H / HEAT_H, 0, 0);
  idCtx.fillStyle = '#000'; idCtx.fillRect(0, 0, HEAT_W, HEAT_H);
  let n = 0;
  for (const f of feats) {
    const g = f.geometry; if (!g) continue;
    const polys = g.type === 'Polygon' ? [g.coordinates] : g.type === 'MultiPolygon' ? g.coordinates : [];
    if (!polys.length) continue;
    const path = new Path2D();
    let bestArea = -1, center = null;
    for (const poly of polys) for (const ring of poly) {
      let px = 0, py = 0;
      for (let i = 0; i < ring.length; i++) {
        const x = (ring[i][0] + 180) * sx, y = (90 - ring[i][1]) * sy;
        if (i) path.lineTo(x, y); else path.moveTo(x, y);
        px = x; py = y;
      }
      path.closePath();
      let A = 0, cx = 0, cy = 0;                                  // 面积加权质心（用于“飞往国家”）
      for (let i = 0, j = ring.length - 1; i < ring.length; j = i++) {
        const x0 = ring[j][0], y0 = ring[j][1], x1 = ring[i][0], y1 = ring[i][1], k = x0 * y1 - x1 * y0;
        A += k; cx += (x0 + x1) * k; cy += (y0 + y1) * k;
      }
      if (Math.abs(A) > bestArea && Math.abs(A) > 0) { bestArea = Math.abs(A); center = [cx / (3 * A), cy / (3 * A)]; }
    }
    const p = f.properties || {}, code = p.ADM0_A3 || p.ISO_A3;
    if (!code) continue;
    let c = countryByCode.get(code);
    if (!c) { c = { code, series: null, cities: [], zh: code, en: code, center: null, path: null }; countryByCode.set(code, c); }
    c.zh = p.NAME_ZH || p.NAME || code; c.en = p.NAME || code; c.path = path; c.center = center;
    n++;
    idCtx.fillStyle = `rgb(${n & 255},${(n >> 8) & 255},0)`;       // 国家索引编码到颜色，用于悬停拾取
    idCtx.fill(path, 'evenodd');
    geoCountries.push(c);
  }
  idCtx.setTransform(1, 0, 0, 1, 0, 0);
  idData = idCtx.getImageData(0, 0, ID_W, ID_H).data;
  geoReady = true;
  drawHeat(true);
  updateRankings();
}

const GEO_URLS = [
  'https://cdn.jsdelivr.net/gh/nvkelso/natural-earth-vector@v5.1.2/geojson/ne_110m_admin_0_countries.geojson',
  'https://fastly.jsdelivr.net/gh/nvkelso/natural-earth-vector@v5.1.2/geojson/ne_110m_admin_0_countries.geojson',
  'https://raw.githubusercontent.com/nvkelso/natural-earth-vector/v5.1.2/geojson/ne_110m_admin_0_countries.geojson',
];
async function fetchJSON(urls, ms = 25000) {
  let lastErr;
  for (const url of urls) {
    const ctl = new AbortController(), timer = setTimeout(() => ctl.abort(), ms);
    try {
      const r = await fetch(url, { signal: ctl.signal });
      if (!r.ok) throw new Error('HTTP ' + r.status);
      return await r.json();
    } catch (e) { lastErr = e; } finally { clearTimeout(timer); }
  }
  throw lastErr;
}
const geoPromise = fetchJSON(GEO_URLS).then(setupGeo).catch(err => {
  console.warn('[globe] 国界数据加载失败', err);
  toast('国家边界数据加载失败：热力图与国家排名不可用（其余功能正常）');
  const chip = document.querySelector('input[data-layer="heat"]');
  chip.checked = false; chip.disabled = true; state.layers.heat = false; applyLayers(); updateRankings();
});

/* ---------- 9. 相机控制（拖拽旋转 / 滚轮缩放 / 触摸双指缩放 / 惯性） ---------- */
function fitDist() {                                   // 地球恰好完整放入视口的相机距离
  const vHalf = camera.fov * DEG / 2, hHalf = Math.atan(Math.tan(vHalf) * camera.aspect);
  return 1.12 / Math.sin(Math.min(vHalf, hHalf));
}
class GlobeControls {
  constructor(cam, dom) {
    this.camera = cam; this.dom = dom;
    this.theta = 0; this.phi = 72 * DEG; this.radius = 3.4; this.targetRadius = 3.4;
    this.minDistance = 1.3; this.maxDistance = 9; this.minPhi = 0.1; this.maxPhi = Math.PI - 0.1;
    this.vTheta = 0; this.vPhi = 0; this.dragging = false; this.moved = 0;
    this.pointers = new Map(); this.pinch = 0; this.down = null;
    this.onClick = this.onStart = this.onEnd = this.onWheel = null;
    dom.addEventListener('pointerdown', e => this._down(e));
    dom.addEventListener('pointermove', e => this._move(e));
    dom.addEventListener('pointerup', e => this._up(e, false));
    dom.addEventListener('pointercancel', e => this._up(e, true));
    dom.addEventListener('wheel', e => this._wheel(e), { passive: false });
    dom.addEventListener('contextmenu', e => e.preventDefault());
  }
  rotPerPx() {                                         // 让地表跟随鼠标：每像素对应的转角
    const ang = Math.asin(Math.min(0.999, 1 / this.radius));
    const px = (view.h / 2) * Math.tan(ang) / Math.tan(this.camera.fov * DEG / 2);
    return 1 / Math.max(60, px);
  }
  _pinchDist() { const [a, b] = [...this.pointers.values()]; return Math.hypot(a.x - b.x, a.y - b.y); }
  _down(e) {
    try { this.dom.setPointerCapture(e.pointerId); } catch (_) {}
    this.pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
    if (this.pointers.size === 1) {
      this.dragging = true; this.moved = 0; this.vTheta = this.vPhi = 0;
      const now = performance.now();
      this.down = { t: now, lastT: now };
      this.onStart && this.onStart();
    } else if (this.pointers.size === 2) { this.pinch = this._pinchDist(); this.moved = 999; }
  }
  _move(e) {
    const p = this.pointers.get(e.pointerId); if (!p) return;
    const dx = e.clientX - p.x, dy = e.clientY - p.y;
    p.x = e.clientX; p.y = e.clientY;
    if (this.pointers.size === 1) {
      this.moved += Math.abs(dx) + Math.abs(dy);
      const k = this.rotPerPx(), dT = -dx * k, dP = -dy * k;
      this.theta += dT; this.phi = clamp(this.phi + dP, this.minPhi, this.maxPhi);
      const now = performance.now(), dt = Math.max(1, now - this.down.lastT) / 1000;
      this.down.lastT = now;
      this.vTheta = lerp(this.vTheta, dT / dt, 0.6); this.vPhi = lerp(this.vPhi, dP / dt, 0.6);
    } else if (this.pointers.size === 2) {
      const d = this._pinchDist();
      if (this.pinch > 0 && d > 0) this.targetRadius = clamp(this.targetRadius * this.pinch / d, this.minDistance, this.maxDistance);
      this.pinch = d;
    }
  }
  _up(e, cancel) {
    if (!this.pointers.has(e.pointerId)) return;
    this.pointers.delete(e.pointerId);
    try { this.dom.releasePointerCapture(e.pointerId); } catch (_) {}
    if (this.pointers.size === 0) {
      this.dragging = false;
      const d = this.down;
      if (!cancel && d && this.moved < 6 && performance.now() - d.t < 600) { this.vTheta = this.vPhi = 0; this.onClick && this.onClick(e.clientX, e.clientY); }
      else if (d && performance.now() - d.lastT > 80) this.vTheta = this.vPhi = 0;
      this.onEnd && this.onEnd();
    } else if (this.pointers.size === 1) {
      this.pinch = 0; this.vTheta = this.vPhi = 0;
      if (this.down) this.down.lastT = performance.now();
    }
  }
  _wheel(e) {
    e.preventDefault();
    const dy = e.deltaMode === 1 ? e.deltaY * 16 : e.deltaY;
    this.targetRadius = clamp(this.targetRadius * Math.exp(dy * 0.0011), this.minDistance, this.maxDistance);
    this.onWheel && this.onWheel();
  }
  update(dt) {
    if (!this.dragging) {
      this.theta += this.vTheta * dt; this.phi = clamp(this.phi + this.vPhi * dt, this.minPhi, this.maxPhi);
      const damp = Math.exp(-4.5 * dt);
      this.vTheta *= damp; this.vPhi *= damp;
      if (Math.abs(this.vTheta) < 1e-5) this.vTheta = 0;
      if (Math.abs(this.vPhi) < 1e-5) this.vPhi = 0;
    }
    this.radius += (this.targetRadius - this.radius) * (1 - Math.exp(-12 * dt));
    const sp = Math.sin(this.phi);
    this.camera.position.set(this.radius * sp * Math.sin(this.theta), this.radius * Math.cos(this.phi), this.radius * sp * Math.cos(this.theta));
    this.camera.lookAt(0, 0, 0);
  }
}
const controls = new GlobeControls(camera, canvas);

function flyTo(dir, radius) {
  const phi = Math.acos(clamp(dir.y, -1, 1)), theta = Math.atan2(dir.x, dir.z);
  let dth = theta - controls.theta; dth = Math.atan2(Math.sin(dth), Math.cos(dth));
  controls.vTheta = controls.vPhi = 0;
  const fd = fitDist();
  state.fly = { t: 0, dur: 1.15, th0: controls.theta, dth, ph0: controls.phi, ph1: clamp(phi, controls.minPhi, controls.maxPhi),
    r0: controls.radius, r1: radius ?? clamp(controls.radius, fd * 0.8, fd * 1.1) };
}
const defaultDir = () => new THREE.Vector3(Math.sin(72 * DEG), Math.cos(72 * DEG), 0);
function updateSun() {
  const az = state.sunAz * DEG, ph = 74 * DEG;
  sunDir.set(Math.sin(ph) * Math.sin(az), Math.cos(ph), Math.sin(ph) * Math.cos(az));
}

/* ---------- 10. 拾取 / 悬停 / 弹窗 ---------- */
const _v1 = new THREE.Vector3(), _v2 = new THREE.Vector3(), _ndc = new THREE.Vector3(), _s = { x: 0, y: 0 };
const raycaster = new THREE.Raycaster(), earthSphere = new THREE.Sphere(new THREE.Vector3(), 1), _ndc2 = new THREE.Vector2();
function toScreen(p) {
  _ndc.copy(p).project(camera);
  _s.x = (_ndc.x * 0.5 + 0.5) * view.w; _s.y = (0.5 - _ndc.y * 0.5) * view.h;
  return _s;
}
function occluded(p) {                                  // 相机到点的线段是否被地球遮挡
  const C = camera.position, dx = p.x - C.x, dy = p.y - C.y, dz = p.z - C.z, len = Math.hypot(dx, dy, dz);
  const ix = dx / len, iy = dy / len, iz = dz / len, t = -(C.x * ix + C.y * iy + C.z * iz);
  if (t <= 0 || t >= len) return false;
  return C.x * C.x + C.y * C.y + C.z * C.z - t * t < 0.992 * 0.992;
}
function markerPx(c, p) {
  return Math.max(cityU.uMinPx.value, citySize[c.index] * cityU.uScale.value / camera.position.distanceTo(p)) / renderer.getPixelRatio();
}
function pickCity(px, py) {
  let best = null, bestD = 1e9; const m = globe.matrixWorld;
  for (const c of cities) {
    _v1.copy(c.pos).multiplyScalar(MARK_R).applyMatrix4(m);
    if (occluded(_v1)) continue;
    const s = toScreen(_v1), d = Math.hypot(s.x - px, s.y - py), r = markerPx(c, _v1) * 0.5 + 5;
    if (d < r && d < bestD) { best = c; bestD = d; }
  }
  return best;
}
function pickRoute(px, py) {
  let best = null, bestD = 9; const m = globe.matrixWorld;
  for (const r of routes) {
    let minD = 1e9; const pts = r.samples;
    for (let i = 0; i < pts.length; i++) {
      _v1.copy(pts[i]).applyMatrix4(m);
      if (occluded(_v1)) continue;
      const s = toScreen(_v1), d = Math.hypot(s.x - px, s.y - py);
      if (d < minD) minD = d;
    }
    if (minD < bestD) { best = r; bestD = minD; }
  }
  return best;
}
function pickCountry(px, py) {
  if (!geoReady) return null;
  _ndc2.set((px / view.w) * 2 - 1, -(py / view.h) * 2 + 1);
  raycaster.setFromCamera(_ndc2, camera);
  const hit = raycaster.ray.intersectSphere(earthSphere, _v2);
  if (!hit) return null;
  globe.worldToLocal(hit);
  const lat = Math.asin(clamp(hit.y, -1, 1)) / DEG, lon = Math.atan2(-hit.z, hit.x) / DEG;
  const x = clamp(Math.floor((lon + 180) / 360 * ID_W), 0, ID_W - 1), y = clamp(Math.floor((90 - lat) / 180 * ID_H), 0, ID_H - 1);
  const o = (y * ID_W + x) * 4, idx = idData[o] + (idData[o + 1] << 8);
  return idx > 0 ? geoCountries[idx - 1] : null;
}
function pickAt(px, py) {
  const city = pickCity(px, py); if (city) return { type: 'city', city };
  const route = pickRoute(px, py); if (route) return { type: 'route', route };
  const country = pickCountry(px, py); if (country) return { type: 'country', country };
  return null;
}

function sparkline(vals, w, h, color, mark = -1) {
  let mn = Infinity, mx = -Infinity;
  for (const v of vals) { if (v < mn) mn = v; if (v > mx) mx = v; }
  const span = mx - mn || 1, pad = 5;
  const X = i => (i / (vals.length - 1)) * w, Y = v => h - pad - ((v - mn) / span) * (h - pad * 2);
  let d = '';
  vals.forEach((v, i) => { d += (i ? 'L' : 'M') + X(i).toFixed(1) + ' ' + Y(v).toFixed(1); });
  const id = 'sg' + (sparkline.n = (sparkline.n || 0) + 1);
  let mk = '';
  if (mark >= 0) mk = `<line x1="${X(mark).toFixed(1)}" y1="0" x2="${X(mark).toFixed(1)}" y2="${h}" stroke="rgba(255,255,255,.4)" stroke-dasharray="2 2"/><circle cx="${X(mark).toFixed(1)}" cy="${Y(vals[mark]).toFixed(1)}" r="3" fill="#fff"/>`;
  return `<svg width="${w}" height="${h}" viewBox="0 0 ${w} ${h}"><defs><linearGradient id="${id}" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="${color}" stop-opacity=".45"/><stop offset="1" stop-color="${color}" stop-opacity="0"/></linearGradient></defs>` +
    `<path d="${d}L${w} ${h}L0 ${h}Z" fill="url(#${id})"/><path d="${d}" fill="none" stroke="${color}" stroke-width="1.6" stroke-linejoin="round"/>${mk}</svg>`;
}

const tip = $('tooltip'), popup = $('popup');
let tipKind = null, tipRef = null, popupW = 0, popupH = 0;
function tipCity(c) {
  const yi = Math.round(state.year) - Y0, m = state.metric;
  return `<div class="tt-title">${c.zh}<small>${c.en}</small></div><div class="tt-sub">${c.country ? c.country.zh : c.iso} · 点击查看详情</div>
    <div class="tt-grid"><span>${METRICS[m].label}（${Y0 + yi}）</span><b>${fmt(m, c.series[m][yi])}</b></div>`;
}
function tipRoute(r) {
  const yi = Math.round(state.year) - Y0, w = r.series[yi], h = Math.floor(r.mins / 60), mm = r.mins % 60;
  return `<div class="tt-title">${r.no}<small>${r.airline}</small></div>
    <div class="tt-sub">${r.a.zh} ${r.a.id} → ${r.b.zh} ${r.b.id}</div>
    <div class="tt-grid"><span>航线距离</span><b>${nf.format(Math.round(r.dist))} km</b>
      <span>预计飞行</span><b>${h} 小时 ${String(mm).padStart(2, '0')} 分</b>
      <span>执飞机型</span><b>${r.aircraft}</b>
      <span>周航班量（${Y0 + yi}）</span><b>${w.toFixed(0)} 班/周</b></div>
    <div class="tt-spark">${sparkline(Array.from(r.series), 226, 34, '#7fe3ff', yi)}</div>`;
}
function tipCountry(c) {
  const yi = Math.round(state.year) - Y0, m = state.metric;
  const line = k => `<span>${METRICS[k].label}</span><b>${c.series && c.series[k] ? fmt(k, c.series[k][yi]) : '无数据'}</b>`;
  let rank = '';
  if (c.series && c.series[m]) rank = `<span>${METRICS[m].label}排名</span><b>第 ${1 + geoCountries.filter(o => o.series && o.series[m] && o.series[m][yi] > c.series[m][yi]).length} 位</b>`;
  return `<div class="tt-title">${c.zh}<small>${c.en} · ${c.code}</small></div><div class="tt-grid">${line('gdp')}${line('pop')}${line('fl')}${rank}</div>`;
}
function refreshTip() {
  if (!tipKind) return;
  tip.innerHTML = tipKind === 'city' ? tipCity(tipRef) : tipKind === 'route' ? tipRoute(tipRef) : tipCountry(tipRef);
}
function positionTip(x, y) {
  const w = tip.offsetWidth, h = tip.offsetHeight;
  let tx = x + 16, ty = y + 16;
  if (tx + w > view.w - 8) tx = x - w - 16;
  if (ty + h > view.h - 8) ty = y - h - 16;
  tip.style.transform = `translate(${clamp(tx, 8, view.w - w - 8).toFixed(1)}px,${clamp(ty, 8, view.h - h - 8).toFixed(1)}px)`;
}
function hideTip() { tip.classList.remove('show'); tipKind = null; tipRef = null; }

let hoverCity = null, hoverRoute = null, hoverCountry = null;
function setHover(hit) {
  const hc = hit && hit.type === 'city' ? hit.city : null;
  const hr = hit && hit.type === 'route' ? hit.route : null;
  if (hc !== hoverCity) {
    if (hoverCity && hoverCity !== state.selected) citySel[hoverCity.index] = 0;
    if (hc && hc !== state.selected) citySel[hc.index] = 0.6;
    cityGeo.attributes.aSel.needsUpdate = true;
    hoverCity = hc;
  }
  if (hr !== hoverRoute) {
    if (hoverRoute) hoverRoute.mat.uniforms.uHighlight.value = 0;
    if (hr) hr.mat.uniforms.uHighlight.value = 1;
    hoverRoute = hr;
  }
  hoverCountry = hit && hit.type === 'country' ? hit.country : null;
  canvas.style.cursor = hc ? 'pointer' : 'grab';
}
const pointer = { x: 0, y: 0, inside: false, dirty: false };
function updateHover() {
  if (!pointer.inside) { if (hoverCity || hoverRoute || hoverCountry) setHover(null); hideTip(); return; }
  const hit = pickAt(pointer.x, pointer.y);
  setHover(hit);
  if (!hit) { hideTip(); return; }
  const kind = hit.type, ref = hit.city || hit.route || hit.country;
  if (kind !== tipKind || ref !== tipRef) { tipKind = kind; tipRef = ref; refreshTip(); }
  tip.classList.add('show');
  positionTip(pointer.x, pointer.y);
}

function renderPopup() {
  const c = state.selected; if (!c) return;
  const yi = Math.round(state.year) - Y0, m = state.metric;
  const rank = k => 1 + cities.reduce((n, o) => n + (o.series[k][yi] > c.series[k][yi] ? 1 : 0), 0);
  const rows = ['gdp', 'pop', 'fl'].map(k => `<div class="pm${k === m ? ' on' : ''}" data-metric="${k}" title="点击切换到该指标"><span>${METRICS[k].label}</span><b>${fmt(k, c.series[k][yi])}</b><i>#${rank(k)}</i></div>`).join('');
  const col = `rgb(${colorAt(m, 0.55).map(v => v | 0).join(',')})`;
  popup.innerHTML = `
    <div class="pop-head"><div><div class="pop-title">${c.zh}<small>${c.en}</small></div>
      <div class="pop-sub">${c.country ? c.country.zh : c.iso} · ${fmtCoord(c.lat, c.lon)}</div></div>
      <button class="pop-close" aria-label="关闭">✕</button></div>
    <div class="pop-metrics">${rows}</div>
    <div class="pop-chart">${sparkline(Array.from(c.series[m]), 244, 54, col, yi)}</div>
    <div class="pop-foot"><span>${Y0} – ${Y1} 年${METRICS[m].label}趋势</span><span>连接航线 ${c.routes.length} 条</span></div>`;
  popupW = popup.offsetWidth; popupH = popup.offsetHeight;
}
function openPopup(c) {
  if (state.selected && state.selected !== c) citySel[state.selected.index] = 0;
  state.selected = c; citySel[c.index] = 1; cityGeo.attributes.aSel.needsUpdate = true;
  renderPopup(); popup.classList.add('show');
  flyTo(c.pos.clone().applyMatrix4(globe.matrixWorld).normalize());
}
function closePopup() {
  if (!state.selected) return;
  citySel[state.selected.index] = 0; state.selected = null;
  cityGeo.attributes.aSel.needsUpdate = true;
  popup.classList.remove('show');
}
function updatePopupPos() {
  const c = state.selected; if (!c) return;
  _v1.copy(c.pos).multiplyScalar(MARK_R).applyMatrix4(globe.matrixWorld);
  const s = toScreen(_v1);
  let x = s.x + 22, y = s.y - popupH * 0.35;
  if (x + popupW > view.w - 12) x = s.x - popupW - 22;
  popup.style.transform = `translate(${clamp(x, 12, view.w - popupW - 12).toFixed(1)}px,${clamp(y, 12, view.h - popupH - 12).toFixed(1)}px)`;
}

/* ---------- 11. 界面 ---------- */
function updateLegend() {
  const M = METRICS[state.metric], [lo, hi] = M.country;
  $('lgBar').style.background = `linear-gradient(90deg,${M.stops.map(s => `rgb(${s.join(',')})`).join(',')})`;
  $('lgMin').textContent = fmtShort(state.metric, lo);
  $('lgMid').textContent = fmtShort(state.metric, Math.sqrt(lo * hi));
  $('lgMax').textContent = fmtShort(state.metric, hi);
  $('lgNote').textContent = `国家/地区热力 · ${M.label}（对数色阶，灰色为无数据）；城市标记大小 = 城市${M.label}`;
}
function updateTotal() {
  const yi = Math.round(state.year) - Y0, m = state.metric;
  const list = m === 'fl' ? cities : [...countryByCode.values()].filter(c => c.series && c.series[m]);
  let sum = 0, prev = yi > 0 ? 0 : null;
  for (const c of list) { sum += c.series[m][yi]; if (prev !== null) prev += c.series[m][yi - 1]; }
  $('totalLabel').textContent = m === 'fl' ? '城市合计' : '国家/地区合计';
  $('totalVal').textContent = fmt(m, sum);
  const el = $('totalYoY');
  if (prev) { const d = (sum / prev - 1) * 100; el.textContent = (d >= 0 ? '▲ ' : '▼ ') + Math.abs(d).toFixed(1) + '%'; el.className = d >= 0 ? 'up' : 'down'; el.title = '较上年'; }
  else { el.textContent = ''; el.className = ''; }
}
function updateRankings() {
  const yi = Math.round(state.year) - Y0, m = state.metric;
  $('rankYear').textContent = (Y0 + yi) + ' 年';
  const topC = [...cities].sort((a, b) => b.series[m][yi] - a.series[m][yi]).slice(0, 5);
  const maxC = topC[0].series[m][yi];
  $('rankCity').innerHTML = topC.map((c, i) => `<li data-city="${c.id}" title="${c.en}"><i style="width:${(c.series[m][yi] / maxC * 100).toFixed(1)}%"></i><span class="n">${i + 1}</span><span class="nm">${c.zh}</span><span class="v">${fmtShort(m, c.series[m][yi])}</span></li>`).join('');
  const pool = (geoReady ? geoCountries : [...countryByCode.values()]).filter(c => c.series && c.series[m]);
  const topN = pool.sort((a, b) => b.series[m][yi] - a.series[m][yi]).slice(0, 5);
  const maxN = topN.length ? topN[0].series[m][yi] : 1;
  $('rankCountry').innerHTML = topN.map((c, i) => `<li data-code="${c.code}" title="${c.en}"><i style="width:${(c.series[m][yi] / maxN * 100).toFixed(1)}%"></i><span class="n">${i + 1}</span><span class="nm">${c.zh}</span><span class="v">${fmtShort(m, c.series[m][yi])}</span></li>`).join('');
}
let lastIntYear = -1;
function setYear(y) {
  state.year = clamp(y, Y0, Y1);
  const yi = Math.round(state.year), sl = $('yearSlider');
  $('yearLabel').textContent = yi;
  sl.value = state.year;
  sl.style.setProperty('--p', ((state.year - Y0) / (Y1 - Y0) * 100).toFixed(2) + '%');
  updateCities(); updateRoutes(); drawHeat();
  if (yi !== lastIntYear) {
    lastIntYear = yi;
    updateRankings(); updateTotal();
    if (state.selected) renderPopup();
    refreshTip();
  }
}
function setMetric(m) {
  state.metric = m;
  for (const b of $('metricSeg').children) b.classList.toggle('on', b.dataset.metric === m);
  updateLegend(); updateCities(); updateRoutes(); drawHeat(true); updateRankings(); updateTotal();
  if (state.selected) renderPopup();
  refreshTip();
}
function setPlaying(p) {
  state.playing = p;
  if (p && state.year >= Y1 - 0.01) state.year = Y0;
  $('playIcon').setAttribute('d', p ? 'M6 5h4v14H6zM14 5h4v14h-4z' : 'M8 5v14l11-7z');
}
function applyLayers() {
  const L = state.layers;
  cityPoints.visible = L.cities; routeGroup.visible = L.routes; clouds.visible = L.clouds; atmosphere.visible = L.atmo;
  earthU.uHeatOpacity.value = L.heat ? 0.6 : 0;
  earthU.uLights.value = L.lights ? 1 : 0;
  earthU.uAtmo.value = L.atmo ? 1 : 0;
}
function resize() {
  const w = window.innerWidth, h = window.innerHeight;
  view.w = w; view.h = h;
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
  renderer.setSize(w, h, false);
  camera.aspect = w / h;
  const off = (!document.body.classList.contains('panel-collapsed') && w > 900) ? ($('panel').offsetWidth + 16) / 2 : 0;
  if (off) camera.setViewOffset(w, h, -off, 0, w, h); else camera.clearViewOffset();   // 面板展开时把地球向右偏移
  camera.updateProjectionMatrix();
  const pr = renderer.getPixelRatio();
  cityU.uScale.value = (h * pr / 2) / Math.tan(camera.fov * DEG / 2);
  cityU.uMinPx.value = 12 * pr;
  starU.uPR.value = pr;
  controls.maxDistance = Math.max(9, fitDist() * 1.5);
  controls.targetRadius = clamp(controls.targetRadius, controls.minDistance, controls.maxDistance);
}

// 时间轴刻度
for (const y of [2000, 2005, 2010, 2015, 2020, 2024]) {
  const s = document.createElement('span');
  s.textContent = y; s.style.left = ((y - Y0) / (Y1 - Y0) * 100) + '%';
  $('tlTicks').appendChild(s);
}

// 事件绑定
$('metricSeg').addEventListener('click', e => { const b = e.target.closest('button'); if (b) setMetric(b.dataset.metric); });
$('layerChips').addEventListener('change', e => { const k = e.target.dataset.layer; if (!k) return; state.layers[k] = e.target.checked; applyLayers(); });
$('tgRotate').addEventListener('change', e => { state.rotate = e.target.checked; });
$('rotSpeed').addEventListener('input', e => { state.rotSpeed = +e.target.value; e.target.style.setProperty('--p', (e.target.value / 3 * 100) + '%'); });
$('tgDayNight').addEventListener('change', e => {
  const v = e.target.checked ? 1 : 0;
  earthU.uDayNight.value = cloudU.uDayNight.value = atmoU.uDayNight.value = v;
  $('sunLon').disabled = !e.target.checked;
});
$('sunLon').addEventListener('input', e => { state.sunAz = +e.target.value; e.target.style.setProperty('--p', ((+e.target.value + 180) / 360 * 100) + '%'); updateSun(); });
$('btnReset').addEventListener('click', () => { closePopup(); flyTo(defaultDir(), fitDist() * 1.12); });
$('panelToggle').addEventListener('click', () => { document.body.classList.toggle('panel-collapsed'); resize(); setTimeout(resize, 380); });
$('playBtn').addEventListener('click', () => setPlaying(!state.playing));
$('yearSlider').addEventListener('input', e => { setPlaying(false); setYear(Math.round(+e.target.value)); });
$('speedSel').addEventListener('change', e => { state.speed = +e.target.value; });
$('rankCity').addEventListener('click', e => { const li = e.target.closest('li'); if (li) openPopup(cityById.get(li.dataset.city)); });
$('rankCountry').addEventListener('click', e => {
  const li = e.target.closest('li'); if (!li) return;
  const c = countryByCode.get(li.dataset.code);
  if (c && c.center) flyTo(latLonToVec3(c.center[1], c.center[0]).applyMatrix4(globe.matrixWorld).normalize());
});
popup.addEventListener('click', e => {
  if (e.target.closest('.pop-close')) closePopup();
  else { const pm = e.target.closest('.pm'); if (pm) setMetric(pm.dataset.metric); }
});
canvas.addEventListener('pointermove', e => { pointer.x = e.clientX; pointer.y = e.clientY; pointer.inside = true; pointer.dirty = true; });
canvas.addEventListener('pointerdown', e => { pointer.x = e.clientX; pointer.y = e.clientY; pointer.inside = true; pointer.dirty = true; });
canvas.addEventListener('pointerleave', () => { pointer.inside = false; pointer.dirty = true; });
controls.onClick = (x, y) => { const c = pickCity(x, y); if (c) openPopup(c); else closePopup(); };
controls.onStart = () => { state.fly = null; canvas.style.cursor = 'grabbing'; };
controls.onEnd = () => { canvas.style.cursor = hoverCity ? 'pointer' : 'grab'; pointer.dirty = true; };
controls.onWheel = () => { state.fly = null; };
window.addEventListener('resize', resize);
window.addEventListener('keydown', e => {
  if (e.target instanceof HTMLInputElement || e.target instanceof HTMLSelectElement) return;
  if (e.code === 'Space') { e.preventDefault(); setPlaying(!state.playing); }
  else if (e.code === 'Escape') closePopup();
  else if (e.code === 'ArrowRight') { setPlaying(false); setYear(Math.round(state.year) + 1); }
  else if (e.code === 'ArrowLeft') { setPlaying(false); setYear(Math.round(state.year) - 1); }
});

/* ---------- 12. 主循环 ---------- */
let fps = 0, fpsAcc = 0, fpsN = 0, hoverTick = 0, lastT = performance.now();
function frame(now) {
  requestAnimationFrame(frame);
  const dt = Math.min(0.1, (now - lastT) / 1000); lastT = now;
  fpsAcc += dt; fpsN++;
  if (fpsAcc >= 0.5) { fps = fpsN / fpsAcc; fpsAcc = 0; fpsN = 0; }

  if (state.playing) { let y = state.year + dt * 1.4 * state.speed; if (y >= Y1) y = Y0; setYear(y); }

  // 地球自转（拖拽 / 飞行时暂停；选中城市时相机同步旋转以保持城市居中）
  const dRot = (state.rotate && !controls.dragging && !state.fly) ? dt * 0.03 * state.rotSpeed : 0;
  globe.rotation.y += dRot;
  if (state.selected && dRot) controls.theta += dRot;
  clouds.rotation.y += dt * 0.004;

  if (state.fly) {
    const f = state.fly; f.t = Math.min(1, f.t + dt / f.dur);
    const e = f.t < 0.5 ? 4 * f.t * f.t * f.t : 1 - Math.pow(-2 * f.t + 2, 3) / 2;
    controls.theta = f.th0 + f.dth * e; controls.phi = lerp(f.ph0, f.ph1, e);
    controls.radius = controls.targetRadius = lerp(f.r0, f.r1, e);
    if (f.t >= 1) state.fly = null;
  }
  controls.update(dt);
  camera.updateMatrixWorld();
  routeTime.value += dt; cityU.uTime.value += dt;
  globe.updateMatrixWorld(true);

  hoverTick = (hoverTick + 1) % 6;
  if (controls.dragging) { if (hoverCity || hoverRoute || hoverCountry) { setHover(null); hideTip(); } }
  else if (pointer.dirty || hoverTick === 0) { pointer.dirty = false; updateHover(); }

  updatePopupPos();
  renderer.render(scene, camera);
}

/* ---------- 13. 启动 ---------- */
if (window.innerWidth <= 860) document.body.classList.add('panel-collapsed');
resize();
controls.radius = controls.targetRadius = fitDist() * 1.12;
globe.rotation.y = 165 * DEG;                       // 初始视角：东亚
$('rotSpeed').style.setProperty('--p', (1 / 3 * 100) + '%');
$('sunLon').style.setProperty('--p', ((state.sunAz + 180) / 360 * 100) + '%');
updateSun();
applyLayers();
updateLegend();
setYear(Y1);
requestAnimationFrame(frame);

// 纹理加载（主源失败自动切换备用源；全部失败则使用占位纹理）
const texJobs = [
  ['地表', TEX.day, earthU.uDay], ['夜间灯光', TEX.night, earthU.uNight], ['海面高光', TEX.spec, earthU.uSpec],
  ['地形法线', TEX.normal, earthU.uNormalMap], ['云层', TEX.clouds, cloudU.uCloud],
];
let loaded = 0;
await Promise.all(texJobs.map(([name, urls, u]) => loadTex(urls).then(t => { u.value = t; })
  .catch(() => toast(`「${name}」纹理加载失败，已使用占位纹理`))
  .finally(() => { loaded++; setLoad(0.2 + 0.6 * loaded / texJobs.length, `加载地球纹理… ${loaded}/${texJobs.length}`); })));
loadTex(TEX.dayHi).then(t => { earthU.uDay.value = t; }).catch(() => {});   // 后台升级 4K 地表纹理

setLoad(0.9, '加载国家边界数据…');
await Promise.race([geoPromise, sleep(4000)]);
setLoad(1, '完成');
$('loading').classList.add('hide');

// 调试 / 测试句柄
window.__globe = {
  state, cities, routes, controls, camera, renderer, globe, setYear, setMetric, setPlaying, openPopup, closePopup,
  stats: () => ({ cities: cities.length, routes: routes.length, countries: geoCountries.length, geoReady, fps: +fps.toFixed(1),
    drawCalls: renderer.info.render.calls, triangles: renderer.info.render.triangles, year: state.year, metric: state.metric }),
};
</script>
</body>
</html>
```

## 运行方式

1. 将上面的代码保存为 `index.html`。
2. 推荐用本地静态服务器打开（避免个别浏览器对 `file://` 的限制）：
   ```bash
   cd <文件所在目录>
   python3 -m http.server 8080
   # 或：npx serve .
   ```
   然后访问 `http://localhost:8080/index.html`。
3. 直接双击 `index.html` 在 Chrome / Edge / Firefox 中通常也能运行（所有资源均为带 CORS 的远程地址）。
4. 需要联网：Three.js（jsDelivr，失败时自动回退 fastly / unpkg / cdnjs / npmmirror）、地球纹理（jsDelivr / GitHub raw / threejs.org）、国界数据（Natural Earth）。

## 测试说明

**功能验收清单**

| 功能 | 操作 | 预期 |
|---|---|---|
| 真实地球纹理 | 页面加载完成 | 可见大陆、海洋、云层、海面高光 |
| 拖拽旋转 | 鼠标左键拖动 / 单指拖动 | 地球跟随指针旋转，松手后有惯性 |
| 缩放 | 滚轮 / 双指捏合 | 平滑推拉，范围约 1.3–9 倍地球半径 |
| 地球自转 | 不操作 | 地表自西向东转动；可关闭或调速 |
| 日夜分界 / 城市灯光 | 拖动「太阳方位」滑块 | 晨昏线移动，夜侧出现城市灯光 |
| 大气光晕 | 观察地球边缘 | 蓝色辉光，晨昏线附近带橙色 |
| 城市标记 | 悬停 / 点击城市 | 悬停高亮并显示指标；点击弹出详情并飞往该城市 |
| 城市弹窗 | 点击弹窗内指标行 | 切换指标，趋势图随之更新；Esc 或点空白处关闭 |
| 航线 | 悬停弧线 | 高亮并显示航班号、航司、距离、时长、机型、周航班量及趋势 |
| 国家热力 | 悬停国家 | 显示三项指标与当前指标排名 |
| 指标切换 | 面板顶部 GDP / 人口 / 航班量 | 标记大小颜色、热力、图例、排名同步变化 |
| 时间轴 | 点击播放或拖动滑块 | 2000–2024 年数据连续变化；空格播放/暂停，←/→ 逐年 |
| 航班量指标 | 播放时间轴 | 2020 年前后航线亮度与标记明显回落，随后恢复 |
| 排名联动 | 点击城市 / 国家条目 | 相机飞往对应位置 |

**控制台自检**（F12 → Console）

```js
__globe.stats()
// 示例输出：{ cities: 110, routes: 249, countries: 177, geoReady: true, fps: 60, drawCalls: 254, triangles: ..., year: 2024, metric: 'gdp' }

__globe.setMetric('fl'); __globe.setYear(2020);   // 切换指标与年份
__globe.setPlaying(true);                          // 开始播放
```

**已知限制**

- 数据为演示用近似估计（城市 GDP / 人口 / 航班量、航线周班次），不是官方统计；国家航班量由所列城市汇总得到，无城市覆盖的国家显示为"无数据"。
- 国界数据加载失败时，热力图和国家排名不可用，其余功能不受影响；纹理全部失败时会回退为纯色占位地球并弹出提示。
- 需要支持 WebGL2 或 WebGL1 的浏览器；低配设备上热力纹理自动降到 2048×1024。