下面交付完整的单文件游戏。**将代码块保存为 `index.html`** 即可运行，不依赖任何外部文件、库或网络。

## 游戏内容

- 第一人称视角的射箭场，**恰好 4 个靶子**：10 m 静止靶、16 m 横移靶、24 m 高位静止靶、34 m 升降靶。
- 模拟要素：重力下坠、风力横向偏移、拉弓力度决定箭速。
- 倒计时结束后开始计时，**命中全部 4 个靶子即停表**。
- 排行榜保存在浏览器本地：按用时升序排列，用时越短名次越高；用时相同则箭数少者靠前。
- 每次脱靶都会提示偏差方向和距离，便于修正瞄准。

## `index.html`

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>四靶竞速 · 弓箭射击模拟</title>
<style>
  :root {
    --panel: rgba(13, 24, 19, 0.74);
    --line: rgba(255, 255, 255, 0.14);
    --text: #f3f6f1;
    --muted: #b7c5b9;
    --accent: #ffc94d;
    --good: #6ee7a0;
    --bad: #ff8a7a;
    --mono: ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0; height: 100%; overflow: hidden; background: #101a14; color: var(--text);
    font-family: "PingFang SC", "Microsoft YaHei", "Noto Sans SC", "Hiragino Sans GB", system-ui, -apple-system, "Segoe UI", sans-serif;
  }
  #game {
    position: fixed; inset: 0; width: 100%; height: 100%; display: block;
    touch-action: none; user-select: none; -webkit-user-select: none; -webkit-touch-callout: none;
  }
  .hidden { display: none !important; }

  /* 战斗界面 */
  #hud { position: fixed; inset: 0; z-index: 10; pointer-events: none; }
  .hud-top { position: absolute; top: 12px; left: 12px; right: 12px; display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
  .hud-box {
    background: var(--panel); border: 1px solid var(--line); border-radius: 12px; padding: 8px 12px;
    font-size: 14px; line-height: 1.55; min-width: 118px;
    -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
  }
  .hud-box.right { text-align: right; }
  .label { color: var(--muted); font-size: 12px; margin-right: 6px; }
  .hud-box b { font-variant-numeric: tabular-nums; }
  .dots { display: flex; gap: 6px; margin-top: 5px; }
  .dot {
    width: 26px; height: 26px; border-radius: 50%; border: 2px solid rgba(255, 255, 255, 0.45);
    display: grid; place-items: center; font-size: 13px; font-weight: 700;
    transition: transform 0.2s, background 0.2s;
  }
  .dot.hit { background: var(--good); border-color: var(--good); color: #0b2a17; transform: scale(1.12); }
  .hud-timer {
    font: 700 clamp(30px, 5.2vw, 52px)/1 var(--mono); font-variant-numeric: tabular-nums;
    text-shadow: 0 2px 10px rgba(0, 0, 0, 0.55); padding-top: 6px; white-space: nowrap;
  }
  .hud-bottom { position: absolute; left: 50%; bottom: 18px; transform: translateX(-50%); width: min(460px, 78vw); text-align: center; }
  #hudLast { min-height: 20px; font-size: 14px; text-shadow: 0 1px 4px rgba(0, 0, 0, 0.75); margin-bottom: 8px; }
  .power { height: 10px; border-radius: 6px; background: rgba(0, 0, 0, 0.4); border: 1px solid var(--line); overflow: hidden; }
  .power i {
    display: block; width: 100%; height: 100%; transform-origin: left center; transform: scaleX(0);
    background: linear-gradient(90deg, #ffc94d, #6ee7a0);
  }
  #hudHint { margin-top: 8px; font-size: 13px; color: #e8efe6; text-shadow: 0 1px 4px rgba(0, 0, 0, 0.85); }
  @media (max-width: 640px) {
    .hud-top { flex-wrap: wrap; }
    .hud-timer { order: -1; flex-basis: 100%; text-align: center; }
    .hud-box { min-width: 0; }
  }

  /* 浮层 */
  .overlay {
    position: fixed; inset: 0; z-index: 20; display: grid; place-items: center; padding: 16px; overflow: auto;
    background: radial-gradient(ellipse at center, rgba(8, 14, 11, 0.35), rgba(8, 14, 11, 0.72));
  }
  .card {
    width: min(920px, 100%); background: var(--panel); border: 1px solid var(--line); border-radius: 18px; padding: 24px;
    -webkit-backdrop-filter: blur(10px); backdrop-filter: blur(10px); box-shadow: 0 24px 70px rgba(0, 0, 0, 0.45);
  }
  .card.narrow { width: min(560px, 100%); }
  .cols { display: grid; grid-template-columns: 1.1fr 1fr; gap: 28px; }
  @media (max-width: 760px) { .cols { grid-template-columns: 1fr; gap: 18px; } .card { padding: 18px; } }
  h1 { margin: 0 0 4px; font-size: 34px; letter-spacing: 2px; }
  h2 { margin: 0 0 10px; font-size: 18px; }
  h2 small { font-weight: 400; font-size: 12px; color: var(--muted); margin-left: 6px; }
  .sub { margin: 0 0 18px; color: var(--muted); }
  .field { display: block; margin-bottom: 12px; font-size: 14px; color: var(--muted); }
  .field input {
    display: block; width: 100%; margin-top: 6px; padding: 10px 12px; font: inherit; font-size: 16px; color: var(--text);
    background: rgba(255, 255, 255, 0.08); border: 1px solid var(--line); border-radius: 10px; outline: none;
  }
  .field input:focus { border-color: var(--accent); }
  button { font: inherit; cursor: pointer; }
  .primary {
    width: 100%; padding: 13px 16px; font-size: 18px; font-weight: 700; color: #2a1c00;
    background: linear-gradient(180deg, #ffd978, #ffb52e); border: 0; border-radius: 12px;
    box-shadow: 0 6px 18px rgba(255, 181, 46, 0.35);
  }
  .primary:hover { filter: brightness(1.06); }
  .primary:active { transform: translateY(1px); }
  .secondary { padding: 12px 16px; color: var(--text); background: rgba(255, 255, 255, 0.08); border: 1px solid var(--line); border-radius: 12px; }
  .secondary:hover { background: rgba(255, 255, 255, 0.14); }
  .link { margin-top: 10px; padding: 4px 0; font-size: 13px; color: var(--muted); background: none; border: 0; text-decoration: underline; }
  .link.danger { color: var(--bad); }
  .help { margin: 18px 0 0; padding-left: 18px; color: var(--muted); font-size: 14px; line-height: 1.75; }
  .help b { color: var(--text); }
  kbd { padding: 1px 6px; font: 12px var(--mono); color: var(--text); background: rgba(255, 255, 255, 0.12); border: 1px solid var(--line); border-radius: 5px; }
  .actions { display: flex; gap: 12px; margin-top: 16px; }
  .actions .primary { flex: 1; }
  .mini {
    position: fixed; right: 12px; bottom: 12px; z-index: 30; padding: 6px 10px; font-size: 12px; color: var(--text);
    background: var(--panel); border: 1px solid var(--line); border-radius: 8px;
  }
  .mini:hover { background: rgba(40, 60, 50, 0.9); }

  /* 排行榜 */
  table.board { width: 100%; border-collapse: collapse; font-size: 14px; }
  .board th { padding: 4px 8px; font-weight: 400; font-size: 12px; color: var(--muted); text-align: left; border-bottom: 1px solid var(--line); }
  .board td { padding: 6px 8px; border-bottom: 1px solid rgba(255, 255, 255, 0.07); }
  .board .rank { width: 34px; color: var(--muted); }
  .board .rank.r1 { color: #ffd24d; font-weight: 700; }
  .board .rank.r2 { color: #d8dee6; font-weight: 700; }
  .board .rank.r3 { color: #e2a36b; font-weight: 700; }
  .board .name { max-width: 120px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .board .num { font-family: var(--mono); font-variant-numeric: tabular-nums; text-align: right; white-space: nowrap; }
  .board th.num { text-align: right; }
  .board .date { color: var(--muted); font-size: 12px; white-space: nowrap; }
  .board tr.me td { background: rgba(255, 201, 77, 0.18); color: #fff; }
  .empty { padding: 18px 0; color: var(--muted); text-align: center; }
  @media (max-width: 520px) { .board .date { display: none; } }

  /* 结算 */
  .result-head { text-align: center; margin-bottom: 14px; }
  .badge { display: inline-block; padding: 3px 12px; font-size: 13px; font-weight: 700; color: #0b2a17; background: var(--good); border-radius: 999px; }
  .badge.gold { color: #2a1c00; background: var(--accent); }
  .big { margin: 8px 0 4px; font: 700 clamp(40px, 9vw, 64px)/1.1 var(--mono); font-variant-numeric: tabular-nums; }
  .res-meta { color: var(--muted); font-size: 14px; }

  /* 自检 */
  .st { display: flex; gap: 10px; padding: 7px 0; border-bottom: 1px solid rgba(255, 255, 255, 0.07); font-size: 14px; }
  .st .mark { flex: none; width: 18px; font-weight: 700; }
  .st.ok .mark, .ok { color: var(--good); }
  .st.fail .mark, .fail { color: var(--bad); }
  .st .detail { font-size: 12px; color: var(--muted); }
  #selftestSummary { margin: 0 0 8px; font-weight: 700; }
</style>
</head>
<body>
<canvas id="game" aria-label="弓箭射击场"></canvas>

<div id="hud" class="hidden">
  <div class="hud-top">
    <div class="hud-box">
      <div class="label">目标（命中全部 4 个）</div>
      <div class="dots" id="hudDots"></div>
    </div>
    <div class="hud-timer" id="hudTimer">00:00.00</div>
    <div class="hud-box right">
      <div><span class="label">风</span><b id="hudWind">无风</b></div>
      <div><span class="label">箭数</span><b id="hudShots">0</b></div>
      <div><span class="label">最佳</span><b id="hudBest">--</b></div>
    </div>
  </div>
  <div class="hud-bottom">
    <div id="hudLast"></div>
    <div class="power"><i id="hudPower"></i></div>
    <div id="hudHint"></div>
  </div>
</div>

<button id="muteBtn" class="mini" type="button" title="音效开关（M）">音效：开</button>

<div id="menu" class="overlay">
  <div class="card">
    <div class="cols">
      <section>
        <h1>四靶竞速</h1>
        <p class="sub">弓箭射击模拟 · 用最短时间命中全部 4 个靶子</p>
        <label class="field">射手昵称
          <input id="nameInput" maxlength="12" autocomplete="off" spellcheck="false" placeholder="匿名射手">
        </label>
        <button id="startBtn" class="primary" type="button">开始射击</button>
        <ul class="help">
          <li><b>移动鼠标</b>瞄准，<b>按住左键</b>拉弓，<b>松开</b>射箭；触屏为按住并拖动。</li>
          <li>拉弓越满，箭速越快、下坠越小；箭受<b>重力</b>和<b>风</b>影响，远靶要瞄高一些。</li>
          <li>倒计时结束开始计时，命中全部 4 个靶子即停表；<b>用时越短，名次越高</b>。</li>
          <li><kbd>空格</kbd> 拉弓/放箭　<kbd>R</kbd> 重开　<kbd>Esc</kbd> 菜单　<kbd>M</kbd> 静音</li>
        </ul>
      </section>
      <section>
        <h2>排行榜<small id="boardNote"></small></h2>
        <div id="menuBoard"></div>
        <button id="clearBtn" class="link" type="button">清空排行榜</button>
      </section>
    </div>
  </div>
</div>

<div id="result" class="overlay hidden">
  <div class="card narrow">
    <div class="result-head">
      <div class="badge" id="resBadge">全部命中</div>
      <div class="big" id="resTime">00:00.00</div>
      <div class="res-meta" id="resMeta"></div>
    </div>
    <div id="resultBoard"></div>
    <div class="actions">
      <button id="againBtn" class="primary" type="button">再来一局（R）</button>
      <button id="backBtn" class="secondary" type="button">返回菜单</button>
    </div>
  </div>
</div>

<div id="selftest" class="overlay hidden">
  <div class="card narrow">
    <h2>自检结果</h2>
    <p id="selftestSummary"></p>
    <div id="selftestList"></div>
    <div class="actions"><button id="selftestClose" class="primary" type="button">进入游戏</button></div>
  </div>
</div>

<script>
(() => {
'use strict';

/* ===================== 1. 配置 ===================== */
const CFG = Object.freeze({
  STEP: 1 / 120,            // 物理固定步长（秒）
  GRAVITY: 9.81,            // 重力加速度 m/s²
  MIN_SPEED: 22,            // 拉力为 0 时的箭速 m/s
  MAX_SPEED: 64,            // 满弓箭速 m/s
  DRAW_TIME: 0.85,          // 拉满弓所需时间（秒）
  MIN_DRAW: 0.25,           // 拉力低于此值松手不出箭
  CAM: Object.freeze({ x: 0, y: 1.6, z: 0 }),
  BOW: Object.freeze({ x: 0.12, y: 1.5, z: 0.4 }),
  ARROW_LEN: 0.8,
  MAX_Z: 90,                // 飞出此距离即判脱靶
  WIND_MAX_SPEED: 2.5,      // 最大风速 m/s
  WIND_ACCEL_PER_MS: 0.8,   // 每 1 m/s 风速对应的横向加速度
  COUNTDOWN: 3,
  FALL_TIME: 0.7,
  LB_SIZE: 10,
  NAME_MAX: 12,
  STORAGE_KEY: 'archery4.leaderboard.v1',
  NAME_KEY: 'archery4.name.v1',
  MUTE_KEY: 'archery4.mute.v1',
});

// 四个靶子：x/y 为靶心位置（米），z 为距离，r 为半径，move 为运动方式
const TARGET_DEFS = [
  { id: 1, x: -3.0, y: 1.5, z: 10, r: 0.65, move: null },
  { id: 2, x: 3.4, y: 1.7, z: 16, r: 0.70, move: { axis: 'x', amp: 1.6, speed: 0.9, phase: 0 } },
  { id: 3, x: -5.6, y: 2.5, z: 24, r: 0.75, move: null },
  { id: 4, x: 5.6, y: 2.0, z: 34, r: 0.85, move: { axis: 'y', amp: 0.7, speed: 1.3, phase: 0 } },
];

/* ===================== 2. 工具 ===================== */
const TAU = Math.PI * 2;
const clamp = (v, lo, hi) => (v < lo ? lo : v > hi ? hi : v);
const lerp = (a, b, t) => a + (b - a) * t;

function mulberry32(seed) {
  let s = seed | 0;
  return () => {
    s = (s + 0x6D2B79F5) | 0;
    let t = Math.imul(s ^ (s >>> 15), 1 | s);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function fmtTime(sec) {
  const cs = Math.max(0, Math.round(sec * 100));
  const m = Math.floor(cs / 6000);
  const s = Math.floor((cs % 6000) / 100);
  const c = cs % 100;
  return String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0') + '.' + String(c).padStart(2, '0');
}

function fmtDate(ts) {
  const d = new Date(ts);
  const p = n => String(n).padStart(2, '0');
  return d.getFullYear() + '-' + p(d.getMonth() + 1) + '-' + p(d.getDate()) + ' ' + p(d.getHours()) + ':' + p(d.getMinutes());
}

function cleanName(s) {
  const t = String(s === null || s === undefined ? '' : s)
    .replace(/[\u0000-\u001f\u007f]/g, '')
    .replace(/\s+/g, ' ')
    .trim();
  return Array.from(t).slice(0, CFG.NAME_MAX).join('') || '匿名射手';
}

function easeOutBounce(x) {
  const n = 7.5625, d = 2.75;
  if (x < 1 / d) return n * x * x;
  if (x < 2 / d) { x -= 1.5 / d; return n * x * x + 0.75; }
  if (x < 2.5 / d) { x -= 2.25 / d; return n * x * x + 0.9375; }
  x -= 2.625 / d;
  return n * x * x + 0.984375;
}

function hexToRgb(h) {
  const n = parseInt(h.slice(1), 16);
  return [(n >> 16) & 255, (n >> 8) & 255, n & 255];
}
function mix(a, b, t) {
  const A = hexToRgb(a), B = hexToRgb(b);
  return 'rgb(' + Math.round(lerp(A[0], B[0], t)) + ',' + Math.round(lerp(A[1], B[1], t)) + ',' + Math.round(lerp(A[2], B[2], t)) + ')';
}

/* ===================== 3. 存储与排行榜 ===================== */
function memoryStorage() {
  const m = new Map();
  return {
    getItem: k => (m.has(k) ? m.get(k) : null),
    setItem: (k, v) => { m.set(k, String(v)); },
    removeItem: k => { m.delete(k); },
  };
}

function pickStorage() {
  try {
    const ls = window.localStorage;
    const probe = '__archery4_probe__';
    ls.setItem(probe, '1');
    ls.removeItem(probe);
    return { store: ls, persistent: true };
  } catch (e) {
    return { store: memoryStorage(), persistent: false };
  }
}

function sanitizeEntry(e) {
  if (!e || typeof e !== 'object') return null;
  const time = Number(e.time), arrows = Number(e.arrows), date = Number(e.date);
  if (!Number.isFinite(time) || time <= 0 || time > 36000) return null;
  if (!Number.isInteger(arrows) || arrows < 1 || arrows > 9999) return null;
  return { name: cleanName(e.name), time, arrows, date: Number.isFinite(date) && date > 0 ? date : 0 };
}

// 用时短者靠前；用时相同箭数少者靠前；再相同则先达成者靠前
function cmpEntry(a, b) {
  return (a.time - b.time) || (a.arrows - b.arrows) || (a.date - b.date);
}

class Leaderboard {
  constructor(storage, key = CFG.STORAGE_KEY, size = CFG.LB_SIZE) {
    this.storage = storage;
    this.key = key;
    this.size = size;
  }
  load() {
    let raw = null;
    try { raw = this.storage.getItem(this.key); } catch (e) { return []; }
    if (!raw) return [];
    let arr;
    try { arr = JSON.parse(raw); } catch (e) { return []; }
    if (!Array.isArray(arr)) return [];
    return arr.map(sanitizeEntry).filter(Boolean).sort(cmpEntry).slice(0, this.size);
  }
  save(list) {
    try { this.storage.setItem(this.key, JSON.stringify(list)); return true; } catch (e) { return false; }
  }
  add(entry) {
    const e = sanitizeEntry(entry);
    if (!e) return null;
    const all = this.load();
    all.push(e);
    all.sort(cmpEntry);
    const rank = all.indexOf(e) + 1;
    const list = all.slice(0, this.size);
    const saved = this.save(list);
    return { entry: e, rank, list, saved, isBest: rank === 1, onBoard: rank <= this.size };
  }
  best() {
    const l = this.load();
    return l.length ? l[0] : null;
  }
  clear() {
    try { this.storage.removeItem(this.key); } catch (e) { /* 忽略 */ }
  }
}

/* ===================== 4. 物理世界 ===================== */
class World {
  constructor(opts = {}) {
    this.wind = opts.wind || 0;                                  // 横向风加速度 m/s²
    this.motion = opts.motion === undefined ? 1 : opts.motion;   // 0 = 靶子静止（测试用）
    this.onEvent = opts.onEvent || (() => {});
    this.reset();
  }

  reset() {
    this.time = 0;
    this.shots = 0;
    this.finished = false;
    this.finalTime = null;
    this.arrows = [];
    this.ground = [];
    this.targets = TARGET_DEFS.map(d => ({
      def: d, id: d.id, x: d.x, y: d.y, z: d.z, r: d.r,
      hit: false, hitTime: 0, fallT: 0, stuck: [],
    }));
  }

  // 预测靶子在某一时刻的位置
  predict(t, time) {
    const m = t.def.move;
    if (!m || !this.motion || t.hit) return { x: t.x, y: t.y };
    const off = m.amp * Math.sin(m.speed * time + (m.phase || 0));
    return {
      x: t.def.x + (m.axis === 'x' ? off : 0),
      y: t.def.y + (m.axis === 'y' ? off : 0),
    };
  }

  updateTargets(time) {
    for (const t of this.targets) {
      if (t.hit) continue;
      const p = this.predict(t, time);
      t.x = p.x;
      t.y = p.y;
    }
  }

  shoot(dx, dy, dz, power) {
    const len = Math.hypot(dx, dy, dz) || 1;
    const speed = CFG.MIN_SPEED + (CFG.MAX_SPEED - CFG.MIN_SPEED) * clamp(power, 0, 1);
    const arrow = {
      x: CFG.BOW.x, y: CFG.BOW.y, z: CFG.BOW.z,
      vx: dx / len * speed, vy: dy / len * speed, vz: dz / len * speed,
      speed, power, t: 0, alive: true, trail: [], crossings: [],
    };
    this.arrows.push(arrow);
    this.shots++;
    return arrow;
  }

  step(dt) {
    const t0 = this.time;
    this.time = t0 + dt;
    this.updateTargets(this.time);
    for (let i = this.arrows.length - 1; i >= 0; i--) {
      if (this.stepArrow(this.arrows[i], dt, t0)) this.arrows.splice(i, 1);
    }
    for (const t of this.targets) {
      if (t.hit && t.fallT < 1) t.fallT = Math.min(1, t.fallT + dt / CFG.FALL_TIME);
    }
    while (this.ground.length && this.time - this.ground[0].born > 6) this.ground.shift();
  }

  // 返回 true 表示这支箭已结束（命中 / 落地 / 出界）
  stepArrow(a, dt, t0) {
    const px = a.x, py = a.y, pz = a.z;
    a.vx += this.wind * dt;
    a.vy -= CFG.GRAVITY * dt;
    a.x += a.vx * dt;
    a.y += a.vy * dt;
    a.z += a.vz * dt;
    a.t += dt;

    // 穿过靶面所在平面时判定是否命中
    let best = null;
    for (const t of this.targets) {
      if (t.hit || pz >= t.z || a.z < t.z) continue;
      const f = (t.z - pz) / (a.z - pz);
      const u = px + (a.x - px) * f - t.x;
      const v = py + (a.y - py) * f - t.y;
      const d = Math.hypot(u, v);
      if (d <= t.r) {
        if (!best || t.z < best.t.z) best = { t, f, u, v };
      } else {
        a.crossings.push({ id: t.id, dx: u, dy: v, gap: d - t.r });
      }
    }

    if (best) {
      const { t, f, u, v } = best;
      const sp = Math.hypot(a.vx, a.vy, a.vz) || 1;
      t.hit = true;
      t.hitTime = t0 + f * dt;
      t.stuck.push({ u, v, dx: a.vx / sp, dy: a.vy / sp, dz: a.vz / sp });
      a.alive = false;
      const remaining = this.targets.reduce((n, x) => n + (x.hit ? 0 : 1), 0);
      this.onEvent('hit', {
        target: t, time: t.hitTime, flight: a.t - (1 - f) * dt,
        speed: a.speed, dist: t.z - CFG.BOW.z, arrow: a, remaining,
      });
      if (remaining === 0 && !this.finished) {
        this.finished = true;
        this.finalTime = t.hitTime;
        this.onEvent('finish', { time: t.hitTime, shots: this.shots });
      }
      return true;
    }

    const near = a.crossings.length ? a.crossings.reduce((m, c) => (c.gap < m.gap ? c : m)) : null;

    if (a.y <= 0) {
      const f = py / (py - a.y);
      a.x = px + (a.x - px) * f;
      a.z = pz + (a.z - pz) * f;
      a.y = 0;
      const sp = Math.hypot(a.vx, a.vy, a.vz) || 1;
      this.ground.push({ x: a.x, y: 0, z: a.z, dx: a.vx / sp, dy: a.vy / sp, dz: a.vz / sp, born: this.time });
      a.alive = false;
      this.onEvent('miss', { arrow: a, near, ground: true, range: a.z - CFG.BOW.z });
      return true;
    }

    if (a.z > CFG.MAX_Z || a.t > 8 || Math.abs(a.x) > 300 || a.y > 300) {
      a.alive = false;
      this.onEvent('miss', { arrow: a, near, ground: false, range: a.z - CFG.BOW.z });
      return true;
    }
    return false;
  }
}

/* ===================== 5. 画面 ===================== */
const $ = id => document.getElementById(id);
const canvas = $('game');
const ctx = canvas.getContext('2d');
const el = {
  hud: $('hud'), dots: $('hudDots'), timer: $('hudTimer'), wind: $('hudWind'), shots: $('hudShots'), best: $('hudBest'),
  last: $('hudLast'), power: $('hudPower'), hint: $('hudHint'), mute: $('muteBtn'),
  menu: $('menu'), name: $('nameInput'), start: $('startBtn'), menuBoard: $('menuBoard'), boardNote: $('boardNote'), clear: $('clearBtn'),
  result: $('result'), resBadge: $('resBadge'), resTime: $('resTime'), resMeta: $('resMeta'), resultBoard: $('resultBoard'),
  again: $('againBtn'), back: $('backBtn'),
  selftest: $('selftest'), selftestList: $('selftestList'), selftestSummary: $('selftestSummary'), selftestClose: $('selftestClose'),
};

const view = { w: 1, h: 1, dpr: 1, f: 600, cx: 0, hy: 0 };
const aim = { x: 0, y: 0 };

function resize() {
  const w = Math.max(320, window.innerWidth || 320);
  const h = Math.max(240, window.innerHeight || 240);
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  view.w = w; view.h = h; view.dpr = dpr;
  canvas.width = Math.round(w * dpr);
  canvas.height = Math.round(h * dpr);
  view.f = Math.min(h * 0.95, w * 1.25);
  view.cx = w / 2;
  view.hy = h * 0.46;
  aim.x = clamp(aim.x || view.cx, 0, w);
  aim.y = clamp(aim.y || view.hy, 0, h);
}

// 世界坐标 → 屏幕坐标（透视投影）
function proj(x, y, z) {
  const dz = z - CFG.CAM.z;
  if (dz < 0.3) return null;
  const s = view.f / dz;
  return { x: view.cx + (x - CFG.CAM.x) * s, y: view.hy - (y - CFG.CAM.y) * s, s };
}

// 准星位置 → 射击方向
function rayFromScreen(x, y) {
  const dx = (x - view.cx) / view.f;
  const dy = -(y - view.hy) / view.f;
  const l = Math.hypot(dx, dy, 1);
  return { x: dx / l, y: dy / l, z: 1 / l };
}

// 固定种子的布景数据，保证每次打开画面一致
function makeRidge(n, base, amp, seed) {
  const r = mulberry32(seed);
  let h = base;
  const pts = [];
  for (let i = 0; i < n; i++) {
    h = clamp(h + (r() - 0.5) * amp, 0.25, 1);
    pts.push({ u: i / (n - 1), h });
  }
  return pts;
}
const ridgeFar = makeRidge(42, 0.6, 0.34, 11);
const ridgeNear = makeRidge(60, 0.5, 0.3, 23);

const clouds = (() => {
  const r = mulberry32(5);
  return Array.from({ length: 7 }, () => ({
    u: r() * 1.4, v: 0.08 + r() * 0.5, s: 0.6 + r() * 0.9, sp: 0.004 + r() * 0.006,
    puffs: Array.from({ length: 5 }, () => ({ dx: (r() - 0.5) * 1.6, dy: (r() - 0.5) * 0.3, r: 0.35 + r() * 0.35 })),
  }));
})();

const trees = (() => {
  const r = mulberry32(77);
  const list = [];
  for (let i = 0; i < 46; i++) {
    const side = i % 2 ? 1 : -1;
    const z = 14 + r() * 60;
    list.push({ x: side * (9 + r() * 16 + z * 0.12), z, h: 3.5 + r() * 3.5 });
  }
  return list.sort((a, b) => b.z - a.z);
})();

const windBits = (() => {
  const r = mulberry32(99);
  return Array.from({ length: 40 }, () => ({ u: r(), v: 0.05 + r() * 0.9, d: 0.4 + r() * 0.9 }));
})();

function drawRidge(pts, color, height) {
  const { w, hy } = view;
  ctx.fillStyle = color;
  ctx.beginPath();
  ctx.moveTo(0, hy + 1);
  for (const p of pts) ctx.lineTo(p.u * w, hy - p.h * height);
  ctx.lineTo(w, hy + 1);
  ctx.closePath();
  ctx.fill();
}

function drawSky(now) {
  const { w, hy } = view;
  let g = ctx.createLinearGradient(0, 0, 0, hy);
  g.addColorStop(0, '#3c84d4');
  g.addColorStop(0.6, '#8ec2ee');
  g.addColorStop(1, '#e6f1f6');
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, w, hy + 1);

  // 太阳
  const sx = w * 0.84, sy = hy * 0.22, sr = Math.max(w, view.h) * 0.22;
  g = ctx.createRadialGradient(sx, sy, 0, sx, sy, sr);
  g.addColorStop(0, 'rgba(255,250,220,0.95)');
  g.addColorStop(0.12, 'rgba(255,244,200,0.55)');
  g.addColorStop(1, 'rgba(255,244,200,0)');
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, w, hy);

  // 云
  ctx.fillStyle = 'rgba(255,255,255,0.82)';
  for (const c of clouds) {
    const x = ((c.u + now * c.sp) % 1.4 - 0.2) * w;
    const y = c.v * hy;
    const u = c.s * Math.max(40, w * 0.05);
    ctx.beginPath();
    for (const p of c.puffs) {
      ctx.moveTo(x + p.dx * u + p.r * u, y + p.dy * u);
      ctx.arc(x + p.dx * u, y + p.dy * u, p.r * u, 0, TAU);
    }
    ctx.fill();
  }

  drawRidge(ridgeFar, 'rgba(146,176,205,0.95)', hy * 0.45);
  drawRidge(ridgeNear, 'rgba(104,150,128,0.95)', hy * 0.2);

  // 地平线薄雾
  g = ctx.createLinearGradient(0, hy - 40, 0, hy);
  g.addColorStop(0, 'rgba(255,255,255,0)');
  g.addColorStop(1, 'rgba(255,255,255,0.35)');
  ctx.fillStyle = g;
  ctx.fillRect(0, hy - 40, w, 40);
}

function drawGround() {
  const { w, h, hy, f } = view;
  let g = ctx.createLinearGradient(0, hy, 0, h);
  g.addColorStop(0, '#b4d897');
  g.addColorStop(0.18, '#7fb961');
  g.addColorStop(1, '#3f7f36');
  ctx.fillStyle = g;
  ctx.fillRect(0, hy, w, h - hy);

  // 修剪条纹
  ctx.fillStyle = 'rgba(255,255,255,0.045)';
  for (let z = 4, i = 0; z < 80; z += 3, i++) {
    if (i % 2) continue;
    const y1 = hy + f * CFG.CAM.y / z;
    const y2 = hy + f * CFG.CAM.y / (z + 3);
    ctx.fillRect(0, y1, w, y2 - y1);
  }

  // 透视纵线
  ctx.strokeStyle = 'rgba(255,255,255,0.07)';
  ctx.lineWidth = 1;
  for (const x of [-12, -8, -4, 0, 4, 8, 12]) {
    const a = proj(x, 0, 2.2), b = proj(x, 0, 80);
    if (!a || !b) continue;
    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.stroke();
  }

  // 距离标线
  ctx.font = '600 12px ui-monospace, Menlo, Consolas, monospace';
  ctx.textBaseline = 'bottom';
  ctx.textAlign = 'left';
  for (const d of [10, 20, 30, 40]) {
    const a = proj(-7, 0, d), b = proj(7, 0, d);
    if (!a || !b) continue;
    ctx.strokeStyle = 'rgba(255,255,255,0.28)';
    ctx.setLineDash([6, 6]);
    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.stroke();
    ctx.setLineDash([]);
    ctx.fillStyle = 'rgba(255,255,255,0.7)';
    ctx.fillText(d + ' m', Math.max(6, a.x), a.y - 2);
  }
}

function drawTree(t) {
  const b = proj(t.x, 0, t.z);
  if (!b) return;
  const s = b.s, H = t.h * s, W = H * 0.44;
  if (b.x < -W || b.x > view.w + W) return;
  const haze = clamp((t.z - 12) / 80, 0, 0.6);
  ctx.fillStyle = mix('#5b3f27', '#a9c2a4', haze);
  ctx.fillRect(b.x - W * 0.07, b.y - H * 0.32, W * 0.14, H * 0.32);
  const cols = ['#2f6b3a', '#377a43', '#418a4c'];
  for (let k = 0; k < 3; k++) {
    const y0 = b.y - H * (0.2 + k * 0.23);
    const ww = W * (1 - k * 0.24);
    const hh = H * 0.44;
    ctx.fillStyle = mix(cols[k], '#a9c2a4', haze);
    ctx.beginPath();
    ctx.moveTo(b.x - ww / 2, y0);
    ctx.lineTo(b.x + ww / 2, y0);
    ctx.lineTo(b.x, y0 - hh);
    ctx.closePath();
    ctx.fill();
  }
}

function drawFence() {
  const z = 48;
  const a = proj(-40, 1, z);
  if (!a) return;
  const s = a.s;
  ctx.strokeStyle = '#8a6a48';
  ctx.lineWidth = Math.max(1, 0.09 * s);
  for (let x = -40; x <= 40; x += 2.5) {
    const p = proj(x, 0, z), q = proj(x, 1.15, z);
    if (!p || !q) continue;
    ctx.beginPath();
    ctx.moveTo(p.x, p.y);
    ctx.lineTo(q.x, q.y);
    ctx.stroke();
  }
  ctx.lineWidth = Math.max(1, 0.07 * s);
  for (const y of [1.0, 0.55]) {
    const p = proj(-40, y, z), q = proj(40, y, z);
    if (!p || !q) continue;
    ctx.beginPath();
    ctx.moveTo(p.x, p.y);
    ctx.lineTo(q.x, q.y);
    ctx.stroke();
  }
}

function drawScenery() {
  let fenceDone = false;
  for (const t of trees) {
    if (!fenceDone && t.z < 48) { drawFence(); fenceDone = true; }
    drawTree(t);
  }
  if (!fenceDone) drawFence();
}

function fallTilt(p) {
  const max = Math.PI / 2 * 0.98;
  return p >= 1 ? max : max * easeOutBounce(p);
}

function drawDisc(r) {
  const rings = [[1, '#f5f2e9'], [0.8, '#23262d'], [0.6, '#2f8fd8'], [0.4, '#e0453d'], [0.2, '#f7d531']];
  for (const [k, col] of rings) {
    ctx.fillStyle = col;
    ctx.beginPath();
    ctx.arc(0, 0, r * k, 0, TAU);
    ctx.fill();
  }
  ctx.lineWidth = Math.max(1, r * 0.05);
  ctx.strokeStyle = 'rgba(0,0,0,0.55)';
  ctx.beginPath();
  ctx.arc(0, 0, r, 0, TAU);
  ctx.stroke();
  ctx.fillStyle = 'rgba(0,0,0,0.6)';
  ctx.beginPath();
  ctx.arc(0, 0, Math.max(0.6, r * 0.03), 0, TAU);
  ctx.fill();
}

function drawStuckOnTarget(k, s) {
  const L = CFG.ARROW_LEN;
  const x1 = k.u * s, y1 = -k.v * s;
  const x0 = (k.u - k.dx * L) * s, y0 = -(k.v - k.dy * L) * s;
  const wd = clamp(0.022 * s, 1, 4);
  ctx.lineCap = 'round';
  ctx.strokeStyle = 'rgba(20,20,20,0.75)';
  ctx.lineWidth = wd + 1.5;
  ctx.beginPath(); ctx.moveTo(x0, y0); ctx.lineTo(x1, y1); ctx.stroke();
  ctx.strokeStyle = '#f4ead0';
  ctx.lineWidth = wd;
  ctx.beginPath(); ctx.moveTo(x0, y0); ctx.lineTo(x1, y1); ctx.stroke();
  ctx.strokeStyle = '#e0453d';
  ctx.lineWidth = Math.max(1, wd * 1.5);
  ctx.beginPath(); ctx.moveTo(x0, y0); ctx.lineTo(lerp(x0, x1, 0.3), lerp(y0, y1, 0.3)); ctx.stroke();
}

function drawTarget(t) {
  const p = proj(t.x, t.y, t.z);
  const g0 = proj(t.x, 0, t.z);
  if (!p || !g0) return;
  const s = p.s, pr = t.r * s;

  // 地面阴影
  ctx.fillStyle = 'rgba(0,0,0,0.20)';
  ctx.beginPath();
  ctx.ellipse(g0.x, g0.y, pr * 1.2, Math.max(1.5, pr * 0.2), 0, 0, TAU);
  ctx.fill();

  // 靶号
  const fs = clamp(0.3 * s, 9, 20);
  ctx.font = '700 ' + fs + 'px system-ui, sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'top';
  ctx.fillStyle = 'rgba(0,0,0,0.55)';
  ctx.fillText(String(t.id), g0.x + 1, g0.y + 5);
  ctx.fillStyle = '#ffffff';
  ctx.fillText(String(t.id), g0.x, g0.y + 4);

  // 命中后整体向后倒下（以地面为轴）
  const tilt = t.hit ? fallTilt(t.fallT) : 0;
  const cy = p.y - g0.y;
  ctx.save();
  ctx.translate(g0.x, g0.y);
  ctx.scale(1, Math.max(0.03, Math.cos(tilt)));

  // 支架
  const lw = pr * 0.55;
  ctx.strokeStyle = '#6e4b2a';
  ctx.lineCap = 'round';
  ctx.lineWidth = Math.max(1.2, 0.08 * s);
  ctx.beginPath();
  ctx.moveTo(-lw, 0); ctx.lineTo(-lw * 0.45, cy + pr * 0.2);
  ctx.moveTo(lw, 0); ctx.lineTo(lw * 0.45, cy + pr * 0.2);
  ctx.moveTo(-lw * 0.8, cy + pr * 1.15); ctx.lineTo(lw * 0.8, cy + pr * 1.15);
  ctx.stroke();

  // 靶面与插在上面的箭
  ctx.translate(p.x - g0.x, cy);
  drawDisc(pr);
  for (const k of t.stuck) drawStuckOnTarget(k, s);
  ctx.restore();

  // 命中标记
  if (t.hit) {
    const cp = proj(t.x, t.y + t.r + 0.45, t.z);
    if (cp) {
      const r = Math.max(5, 0.2 * cp.s);
      ctx.save();
      ctx.globalAlpha = Math.min(1, t.fallT * 2.5);
      ctx.fillStyle = '#2fbf71';
      ctx.beginPath(); ctx.arc(cp.x, cp.y, r, 0, TAU); ctx.fill();
      ctx.strokeStyle = '#ffffff';
      ctx.lineWidth = Math.max(1.5, r * 0.22);
      ctx.lineCap = 'round';
      ctx.lineJoin = 'round';
      ctx.beginPath();
      ctx.moveTo(cp.x - r * 0.45, cp.y);
      ctx.lineTo(cp.x - r * 0.1, cp.y + r * 0.35);
      ctx.lineTo(cp.x + r * 0.5, cp.y - r * 0.35);
      ctx.stroke();
      ctx.restore();
    }
  }
}

function drawArrow3D(x, y, z, dx, dy, dz, alpha) {
  const L = CFG.ARROW_LEN;
  const tip = proj(x, y, z);
  const tail = proj(x - dx * L, y - dy * L, z - dz * L);
  if (!tip || !tail) return;
  const wd = clamp(0.022 * tip.s, 1, 5);
  const ux = tip.x - tail.x, uy = tip.y - tail.y;
  const ul = Math.hypot(ux, uy) || 1;
  const fl = Math.min(ul * 0.3, wd * 5);
  ctx.save();
  ctx.globalAlpha = alpha;
  ctx.lineCap = 'round';
  ctx.strokeStyle = 'rgba(20,20,20,0.7)';
  ctx.lineWidth = wd + 1.5;
  ctx.beginPath(); ctx.moveTo(tail.x, tail.y); ctx.lineTo(tip.x, tip.y); ctx.stroke();
  ctx.strokeStyle = '#f4ead0';
  ctx.lineWidth = wd;
  ctx.beginPath(); ctx.moveTo(tail.x, tail.y); ctx.lineTo(tip.x, tip.y); ctx.stroke();
  ctx.strokeStyle = '#e0453d';
  ctx.lineWidth = Math.max(1, wd * 1.6);
  ctx.beginPath();
  ctx.moveTo(tail.x, tail.y);
  ctx.lineTo(tail.x + ux / ul * fl, tail.y + uy / ul * fl);
  ctx.stroke();
  ctx.restore();
}

function drawFlyingArrow(a) {
  if (a.trail.length > 1) {
    ctx.lineCap = 'round';
    for (let i = 1; i < a.trail.length; i++) {
      const p0 = proj(a.trail[i - 1].x, a.trail[i - 1].y, a.trail[i - 1].z);
      const p1 = proj(a.trail[i].x, a.trail[i].y, a.trail[i].z);
      if (!p0 || !p1) continue;
      ctx.strokeStyle = 'rgba(255,255,255,' + (0.35 * i / a.trail.length).toFixed(3) + ')';
      ctx.lineWidth = Math.max(1, 0.02 * p1.s);
      ctx.beginPath(); ctx.moveTo(p0.x, p0.y); ctx.lineTo(p1.x, p1.y); ctx.stroke();
    }
  }
  const sp = Math.hypot(a.vx, a.vy, a.vz) || 1;
  drawArrow3D(a.x, a.y, a.z, a.vx / sp, a.vy / sp, a.vz / sp, 1);
}

function drawWind(world) {
  const ws = world.wind / CFG.WIND_ACCEL_PER_MS;
  if (Math.abs(ws) < 0.05) return;
  const { w, h } = view;
  ctx.strokeStyle = 'rgba(255,255,255,0.35)';
  ctx.lineWidth = 1.2;
  ctx.lineCap = 'round';
  ctx.beginPath();
  for (const p of windBits) {
    let u = (p.u + game.windPhase * p.d) % 1;
    if (u < 0) u += 1;
    const x = u * w, y = p.v * h;
    const len = (4 + Math.abs(ws) * 5) * p.d * Math.sign(ws);
    ctx.moveTo(x, y);
    ctx.lineTo(x - len, y);
  }
  ctx.stroke();
}

function renderScene(world, now) {
  ctx.setTransform(view.dpr, 0, 0, view.dpr, 0, 0);
  drawSky(now);
  drawGround();
  drawScenery();
  for (const g of world.ground) {
    const alpha = clamp(6 - (world.time - g.born), 0, 1);
    drawArrow3D(g.x, g.y, g.z, g.dx, g.dy, g.dz, alpha);
  }
  const sorted = world.targets.slice().sort((a, b) => b.z - a.z);
  for (const t of sorted) drawTarget(t);
  for (const a of world.arrows) drawFlyingArrow(a);
  drawWind(world);
}

function drawCrosshair() {
  const x = aim.x, y = aim.y;
  const d = game.drawing ? game.draw : 0;
  ctx.save();
  ctx.lineCap = 'round';
  for (const [col, lw] of [['rgba(0,0,0,0.6)', 4], ['#ffffff', 2]]) {
    ctx.strokeStyle = col;
    ctx.lineWidth = lw;
    ctx.beginPath();
    ctx.moveTo(x - 20, y); ctx.lineTo(x - 8, y);
    ctx.moveTo(x + 8, y); ctx.lineTo(x + 20, y);
    ctx.moveTo(x, y - 20); ctx.lineTo(x, y - 8);
    ctx.moveTo(x, y + 8); ctx.lineTo(x, y + 20);
    ctx.stroke();
  }
  ctx.fillStyle = '#ffffff';
  ctx.beginPath(); ctx.arc(x, y, 1.6, 0, TAU); ctx.fill();
  if (d > 0) {
    ctx.lineWidth = 4;
    ctx.strokeStyle = 'rgba(0,0,0,0.35)';
    ctx.beginPath(); ctx.arc(x, y, 27, 0, TAU); ctx.stroke();
    ctx.strokeStyle = d >= 1 ? '#6ee7a0' : '#ffc94d';
    ctx.beginPath();
    ctx.arc(x, y, 27, -Math.PI / 2, -Math.PI / 2 + TAU * d);
    ctx.stroke();
  }
  ctx.restore();
}

function drawBow() {
  const { w, h, cx, hy } = view;
  const d = game.drawing ? game.draw : 0;
  const ax = aim.x - cx, ay = aim.y - hy;
  const L = clamp(h * 0.27, 90, 210);
  const gx = cx + w * 0.17 + ax * 0.08;
  const gy = h * 0.87 + ay * 0.06;
  const ang = 0.32 + ax / w * 0.35;

  ctx.save();
  ctx.translate(gx, gy);
  ctx.rotate(ang);
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';

  // 准星在弓的局部坐标系中的方向
  const c = Math.cos(-ang), s = Math.sin(-ang);
  const lx = (aim.x - gx) * c - (aim.y - gy) * s;
  const ly = (aim.x - gx) * s + (aim.y - gy) * c;
  const len = Math.hypot(lx, ly) || 1;
  const ux = lx / len, uy = ly / len;

  const tipX = L * (0.03 + 0.10 * d);
  const tipY = L * (1 - 0.08 * d);
  const vib = game.vib > 0 ? Math.sin(game.vib * 90) * 0.03 * L * (game.vib / 0.22) : 0;
  const pull = L * (0.03 + 0.5 * d) + vib;
  const nockX = -ux * pull, nockY = -uy * pull;

  const limb = ty => {
    ctx.beginPath();
    ctx.moveTo(0, Math.sign(ty) * L * 0.12);
    ctx.quadraticCurveTo(-L * 0.16, ty * 0.6, tipX, ty);
    ctx.stroke();
  };
  ctx.strokeStyle = '#3a2a1c';
  ctx.lineWidth = L * 0.075;
  limb(-tipY); limb(tipY);
  ctx.strokeStyle = '#d39a4a';
  ctx.lineWidth = L * 0.045;
  limb(-tipY); limb(tipY);

  // 握把
  ctx.strokeStyle = '#22262c';
  ctx.lineWidth = L * 0.085;
  ctx.beginPath(); ctx.moveTo(0, -L * 0.13); ctx.lineTo(0, L * 0.13); ctx.stroke();

  // 弓弦
  ctx.strokeStyle = '#f2f2f2';
  ctx.lineWidth = Math.max(1.2, L * 0.012);
  ctx.beginPath();
  ctx.moveTo(tipX, -tipY); ctx.lineTo(nockX, nockY); ctx.lineTo(tipX, tipY);
  ctx.stroke();

  // 搭在弦上的箭
  if (game.state !== 'finished' && game.vib <= 0.12) {
    const reach = L * 1.05 - pull;
    const ex = nockX + ux * reach, ey = nockY + uy * reach;
    ctx.strokeStyle = '#2a2118';
    ctx.lineWidth = L * 0.032;
    ctx.beginPath(); ctx.moveTo(nockX, nockY); ctx.lineTo(ex, ey); ctx.stroke();
    ctx.strokeStyle = '#f4ead0';
    ctx.lineWidth = L * 0.018;
    ctx.beginPath(); ctx.moveTo(nockX, nockY); ctx.lineTo(ex, ey); ctx.stroke();
    ctx.strokeStyle = '#e0453d';
    ctx.lineWidth = L * 0.04;
    ctx.beginPath();
    ctx.moveTo(nockX, nockY);
    ctx.lineTo(nockX + ux * L * 0.16, nockY + uy * L * 0.16);
    ctx.stroke();
    ctx.strokeStyle = '#3b4048';
    ctx.lineWidth = L * 0.034;
    ctx.beginPath();
    ctx.moveTo(ex - ux * L * 0.07, ey - uy * L * 0.07);
    ctx.lineTo(ex, ey);
    ctx.stroke();
  }
  ctx.restore();
}

function drawFloaters() {
  for (const f of game.floats) {
    const k = f.age / f.life;
    const a = k < 0.7 ? 1 : (1 - k) / 0.3;
    ctx.save();
    ctx.globalAlpha = clamp(a, 0, 1);
    ctx.font = '800 ' + f.size + 'px system-ui, "PingFang SC", "Microsoft YaHei", sans-serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.lineWidth = 4;
    ctx.strokeStyle = 'rgba(0,0,0,0.5)';
    ctx.strokeText(f.text, f.x, f.y - k * 40);
    ctx.fillStyle = f.color;
    ctx.fillText(f.text, f.x, f.y - k * 40);
    ctx.restore();
  }
}

function drawBigText(text, color, alpha, scale) {
  ctx.save();
  ctx.globalAlpha = alpha;
  ctx.translate(view.cx, view.h * 0.36);
  ctx.scale(scale, scale);
  ctx.font = '800 ' + Math.round(clamp(view.h * 0.14, 48, 130)) + 'px system-ui, "PingFang SC", "Microsoft YaHei", sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.lineWidth = 8;
  ctx.strokeStyle = 'rgba(0,0,0,0.45)';
  ctx.strokeText(text, 0, 0);
  ctx.fillStyle = color;
  ctx.fillText(text, 0, 0);
  ctx.restore();
}

function drawCountdown() {
  const frac = game.countdown - Math.floor(game.countdown);
  drawBigText(String(Math.ceil(game.countdown)), '#ffffff', 1, 1 + 0.35 * frac);
}

function drawGo() {
  const a = clamp(game.goFlash / 0.8, 0, 1);
  drawBigText('开始！', '#6ee7a0', a, 1 + (1 - a) * 0.4);
}

/* ===================== 6. 音效（WebAudio 合成） ===================== */
const audio = (() => {
  let ac = null, master = null, noiseBuf = null, muted = false;
  try { muted = window.localStorage.getItem(CFG.MUTE_KEY) === '1'; } catch (e) { /* 忽略 */ }

  function unlock() {
    if (!ac) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return;
      try {
        ac = new AC();
        master = ac.createGain();
        master.gain.value = muted ? 0 : 0.6;
        master.connect(ac.destination);
        const n = ac.sampleRate;
        noiseBuf = ac.createBuffer(1, n, n);
        const data = noiseBuf.getChannelData(0);
        for (let i = 0; i < n; i++) data[i] = Math.random() * 2 - 1;
      } catch (e) {
        ac = null;
        return;
      }
    }
    if (ac.state === 'suspended') ac.resume().catch(() => {});
  }

  function tone(freq, dur, o = {}) {
    if (!ac || muted) return;
    const t = ac.currentTime + (o.delay || 0);
    const osc = ac.createOscillator(), g = ac.createGain();
    osc.type = o.type || 'sine';
    osc.frequency.setValueAtTime(freq, t);
    if (o.to) osc.frequency.exponentialRampToValueAtTime(o.to, t + dur);
    const v = o.vol === undefined ? 0.3 : o.vol;
    g.gain.setValueAtTime(0.0001, t);
    g.gain.exponentialRampToValueAtTime(v, t + 0.01);
    g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
    osc.connect(g);
    g.connect(master);
    osc.start(t);
    osc.stop(t + dur + 0.02);
  }

  function noise(dur, o = {}) {
    if (!ac || muted) return;
    const t = ac.currentTime + (o.delay || 0);
    const src = ac.createBufferSource();
    src.buffer = noiseBuf;
    const f = ac.createBiquadFilter();
    f.type = o.filter || 'lowpass';
    f.frequency.value = o.freq || 1200;
    const g = ac.createGain();
    const v = o.vol === undefined ? 0.3 : o.vol;
    g.gain.setValueAtTime(v, t);
    g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
    src.connect(f);
    f.connect(g);
    g.connect(master);
    src.start(t);
    src.stop(t + dur + 0.02);
  }

  return {
    unlock,
    get muted() { return muted; },
    setMuted(m) {
      muted = m;
      if (master) master.gain.value = m ? 0 : 0.6;
      try { window.localStorage.setItem(CFG.MUTE_KEY, m ? '1' : '0'); } catch (e) { /* 忽略 */ }
    },
    draw() { tone(120, 0.5, { type: 'sawtooth', to: 200, vol: 0.03 }); },
    shoot(power) {
      noise(0.12, { filter: 'bandpass', freq: 2600, vol: 0.18 + 0.2 * power });
      tone(190 + 60 * power, 0.22, { type: 'triangle', to: 70, vol: 0.25 });
    },
    hit() {
      tone(150, 0.16, { to: 60, vol: 0.5 });
      noise(0.07, { freq: 900, vol: 0.35 });
      tone(880, 0.25, { vol: 0.18, delay: 0.03 });
    },
    miss() { noise(0.18, { freq: 500, vol: 0.12 }); },
    beep(go) { tone(go ? 988 : 494, go ? 0.35 : 0.14, { type: 'square', vol: 0.12 }); },
    finish() {
      [523, 659, 784, 1047].forEach((f, i) => tone(f, 0.28, { type: 'triangle', vol: 0.22, delay: i * 0.11 }));
    },
  };
})();

/* ===================== 7. 流程与界面 ===================== */
const picked = pickStorage();
const storage = picked.store;
let board = new Leaderboard(storage);
let world = new World({ onEvent: onWorldEvent });
let playerName = cleanName(storage.getItem(CFG.NAME_KEY) || '');

const HINT_PLAY = '按住左键拉弓，松开射箭 · R 重开 · Esc 菜单';
const game = {
  state: 'menu',        // menu | countdown | playing | finished
  clock: 0,             // 画面时钟（秒）
  countdown: 0,
  acc: 0,               // 尚未消费的物理时间
  draw: 0,
  drawing: false,
  drawSource: '',
  pointerId: -1,
  goFlash: 0,
  vib: 0,
  finishDelay: 0,
  result: null,
  windPhase: 0,
  floats: [],
};

function setText(node, text) {
  if (node.__t !== text) { node.__t = text; node.textContent = text; }
}
function setHint(t) { setText(el.hint, t); }
function setLast(t) { setText(el.last, t); }

function addFloat(x, y, text, color, life, size) {
  game.floats.push({ x: clamp(x, 60, view.w - 60), y: clamp(y, 70, view.h - 70), text, color, life, size, age: 0 });
}

function onWorldEvent(type, info) {
  if (type === 'hit') {
    audio.hit();
    el.dots.children[info.target.id - 1].classList.add('hit');
    const p = proj(info.target.x, info.target.y + info.target.r + 0.2, info.target.z);
    addFloat(p ? p.x : view.cx, p ? p.y : view.hy, '命中！', '#ffc94d', 1.1, 26);
    setLast('命中靶' + info.target.id + ' · 距离 ' + info.dist.toFixed(0) + ' m · 箭速 ' + info.speed.toFixed(0) + ' m/s · 飞行 ' + info.flight.toFixed(2) + ' s');
  } else if (type === 'miss') {
    audio.miss();
    const a = info.arrow;
    let s = '脱靶 · 箭速 ' + a.speed.toFixed(0) + ' m/s';
    const n = info.near;
    if (n) {
      const parts = [];
      if (Math.abs(n.dy) >= 0.05) parts.push('偏' + (n.dy > 0 ? '高' : '低') + ' ' + Math.abs(n.dy).toFixed(1) + ' m');
      if (Math.abs(n.dx) >= 0.05) parts.push('偏' + (n.dx > 0 ? '右' : '左') + ' ' + Math.abs(n.dx).toFixed(1) + ' m');
      s += ' · 靶' + n.id + ' ' + (parts.length ? parts.join('，') : '擦边而过');
    } else if (info.ground) {
      s += ' · 落地 ' + info.range.toFixed(0) + ' m';
    }
    setLast(s);
    addFloat(aim.x, aim.y - 46, '脱靶', '#dfe6df', 0.8, 18);
  } else if (type === 'finish') {
    finishRound();
  }
}

function refreshHud() {
  let t = 0;
  if (game.state === 'playing') t = world.time + game.acc;
  else if (game.state === 'finished') t = world.finalTime || 0;
  setText(el.timer, fmtTime(t));
  setText(el.shots, String(world.shots));
  const p = game.drawing ? game.draw : 0;
  if (el.power.__p !== p) {
    el.power.__p = p;
    el.power.style.transform = 'scaleX(' + p.toFixed(3) + ')';
  }
}

function renderBoard(container, list, highlight) {
  container.textContent = '';
  if (!list.length) {
    const d = document.createElement('div');
    d.className = 'empty';
    d.textContent = '还没有成绩，来创造第一个纪录吧！';
    container.appendChild(d);
    return;
  }
  const table = document.createElement('table');
  table.className = 'board';
  const head = table.createTHead().insertRow();
  for (const [txt, cls] of [['#', 'rank'], ['射手', ''], ['用时', 'num'], ['箭数', 'num'], ['日期', 'date']]) {
    const th = document.createElement('th');
    th.textContent = txt;
    if (cls) th.className = cls;
    head.appendChild(th);
  }
  const body = table.createTBody();
  list.forEach((e, i) => {
    const tr = body.insertRow();
    if (highlight && e === highlight) tr.className = 'me';
    const cells = [
      [String(i + 1), 'rank' + (i < 3 ? ' r' + (i + 1) : '')],
      [e.name, 'name'],
      [fmtTime(e.time), 'num'],
      [String(e.arrows), 'num'],
      [fmtDate(e.date), 'date'],
    ];
    for (const [txt, cls] of cells) {
      const td = tr.insertCell();
      td.textContent = txt;
      if (cls) td.className = cls;
    }
  });
  container.appendChild(table);
}

function refreshMenu() {
  renderBoard(el.menuBoard, board.load(), null);
  el.boardNote.textContent = picked.persistent ? '' : '（当前环境无法持久化，仅本次有效）';
}

function saveName() {
  playerName = cleanName(el.name.value);
  el.name.value = playerName;
  try { storage.setItem(CFG.NAME_KEY, playerName); } catch (e) { /* 忽略 */ }
}

function startRound() {
  audio.unlock();
  saveName();
  if (document.activeElement && document.activeElement.blur) document.activeElement.blur();

  const windSpeed = Math.round((Math.random() * 2 - 1) * CFG.WIND_MAX_SPEED * 10) / 10;
  world.wind = windSpeed * CFG.WIND_ACCEL_PER_MS;
  world.motion = 1;
  world.reset();

  game.state = 'countdown';
  game.countdown = CFG.COUNTDOWN;
  game.acc = 0;
  game.draw = 0;
  game.drawing = false;
  game.goFlash = 0;
  game.vib = 0;
  game.finishDelay = 0;
  game.result = null;
  game.floats.length = 0;

  for (const d of el.dots.children) d.classList.remove('hit');
  setText(el.wind, windSpeed === 0 ? '无风' : (windSpeed > 0 ? '→ ' : '← ') + Math.abs(windSpeed).toFixed(1) + ' m/s');
  const best = board.best();
  setText(el.best, best ? fmtTime(best.time) : '--');
  setLast('');
  setHint('准备…');

  el.menu.classList.add('hidden');
  el.result.classList.add('hidden');
  el.hud.classList.remove('hidden');
  canvas.style.cursor = 'none';
  audio.beep(false);
  refreshHud();
}

function finishRound() {
  game.state = 'finished';
  game.finishDelay = 1.1;
  game.result = board.add({ name: playerName, time: world.finalTime, arrows: world.shots, date: Date.now() });
  audio.finish();
  setHint('全部命中！');
  setLast('用时 ' + fmtTime(world.finalTime) + ' · 共 ' + world.shots + ' 箭');
}

function showResult() {
  const res = game.result;
  if (!res) return;
  const best = res.list[0];
  el.resBadge.textContent = res.isBest ? '新纪录！' : '全部命中';
  el.resBadge.className = 'badge' + (res.isBest ? ' gold' : '');
  el.resTime.textContent = fmtTime(res.entry.time);
  el.resMeta.textContent =
    (res.onBoard ? '第 ' + res.rank + ' 名' : '第 ' + res.rank + ' 名（未进入前 ' + CFG.LB_SIZE + '）') +
    ' · 共 ' + res.entry.arrows + ' 箭 · 榜首 ' + fmtTime(best.time) + '（' + best.name + '）';
  renderBoard(el.resultBoard, res.list, res.entry);
  el.result.classList.remove('hidden');
  el.hud.classList.add('hidden');
  canvas.style.cursor = 'default';
}

function toMenu() {
  game.state = 'menu';
  game.drawing = false;
  game.draw = 0;
  game.result = null;
  game.floats.length = 0;
  world.wind = 0;
  world.reset();
  el.hud.classList.add('hidden');
  el.result.classList.add('hidden');
  el.menu.classList.remove('hidden');
  canvas.style.cursor = 'default';
  refreshMenu();
}

function setAim(x, y) {
  aim.x = clamp(x, 0, view.w);
  aim.y = clamp(y, 0, view.h);
}

function beginDraw(src) {
  if (game.state !== 'playing' || game.drawing) return;
  game.drawing = true;
  game.draw = 0;
  game.drawSource = src;
  audio.draw();
}

function cancelDraw() {
  game.drawing = false;
  game.draw = 0;
}

function releaseDraw() {
  if (!game.drawing) return;
  const power = game.draw;
  game.drawing = false;
  game.draw = 0;
  if (game.state !== 'playing') return;
  if (power < CFG.MIN_DRAW) {
    setHint('拉弓时间太短，箭没有射出');
    return;
  }
  const d = rayFromScreen(aim.x, aim.y);
  world.shoot(d.x, d.y, d.z, power);
  game.vib = 0.22;
  audio.shoot(power);
  setHint(HINT_PLAY);
  refreshHud();
}

function syncMute() {
  el.mute.textContent = audio.muted ? '音效：关' : '音效：开';
}
function toggleMute() {
  audio.setMuted(!audio.muted);
  syncMute();
}

// 指针输入（鼠标 / 触屏 / 手写笔）
canvas.addEventListener('pointermove', e => setAim(e.clientX, e.clientY));
canvas.addEventListener('pointerdown', e => {
  if (game.state !== 'playing' && game.state !== 'countdown') return;
  if (e.pointerType === 'mouse' && e.button !== 0) { cancelDraw(); return; }
  e.preventDefault();
  setAim(e.clientX, e.clientY);
  if (game.drawing) return;
  game.pointerId = e.pointerId;
  try { canvas.setPointerCapture(e.pointerId); } catch (err) { /* 忽略 */ }
  beginDraw('pointer');
});
canvas.addEventListener('pointerup', e => {
  if (game.drawing && game.drawSource === 'pointer' && e.pointerId === game.pointerId) {
    setAim(e.clientX, e.clientY);
    releaseDraw();
  }
});
canvas.addEventListener('pointercancel', e => {
  if (e.pointerId === game.pointerId) cancelDraw();
});
canvas.addEventListener('contextmenu', e => e.preventDefault());
window.addEventListener('blur', cancelDraw);

// 键盘
window.addEventListener('keydown', e => {
  const tag = e.target && e.target.tagName;
  if (tag === 'INPUT') {
    if (e.key === 'Enter') { e.preventDefault(); startRound(); }
    return;
  }
  if (tag === 'BUTTON' || e.ctrlKey || e.metaKey || e.altKey) return;
  if (e.code === 'Space') {
    e.preventDefault();
    if (!e.repeat) beginDraw('key');
  } else if (e.key === 'r' || e.key === 'R') {
    if (game.state !== 'menu') startRound();
  } else if (e.key === 'Escape') {
    if (game.drawing) cancelDraw();
    else if (game.state !== 'menu') toMenu();
  } else if (e.key === 'm' || e.key === 'M') {
    toggleMute();
  } else if (e.key === 'Enter') {
    if (game.state === 'menu' || !el.result.classList.contains('hidden')) startRound();
  }
});
window.addEventListener('keyup', e => {
  if (e.code === 'Space' && game.drawing && game.drawSource === 'key') releaseDraw();
});

// 按钮
el.start.addEventListener('click', startRound);
el.again.addEventListener('click', startRound);
el.back.addEventListener('click', toMenu);
el.mute.addEventListener('click', () => { toggleMute(); el.mute.blur(); });

let clearArmed = false, clearTimer = 0;
function disarmClear() {
  clearArmed = false;
  clearTimer = 0;
  el.clear.textContent = '清空排行榜';
  el.clear.classList.remove('danger');
}
el.clear.addEventListener('click', () => {
  if (!clearArmed) {
    clearArmed = true;
    el.clear.textContent = '再点一次确认清空';
    el.clear.classList.add('danger');
    clearTimer = setTimeout(disarmClear, 3000);
    return;
  }
  clearTimeout(clearTimer);
  disarmClear();
  board.clear();
  refreshMenu();
});

function update(dt) {
  game.clock += dt;
  game.windPhase += (world.wind / CFG.WIND_ACCEL_PER_MS) * dt * 0.035;

  if (game.state === 'countdown') {
    const before = Math.ceil(game.countdown);
    game.countdown -= dt;
    if (game.countdown <= 0) {
      game.state = 'playing';
      game.acc = 0;
      world.time = 0;
      world.updateTargets(0);
      game.goFlash = 0.8;
      audio.beep(true);
      setHint(HINT_PLAY);
    } else {
      if (Math.ceil(game.countdown) !== before) audio.beep(false);
      world.updateTargets(-game.countdown);
    }
  } else if (game.state === 'playing' || game.state === 'finished') {
    game.acc += dt;
    let n = 0;
    while (game.acc >= CFG.STEP && n < 30) {
      world.step(CFG.STEP);
      game.acc -= CFG.STEP;
      n++;
    }
    if (n >= 30) game.acc = 0;
    if (game.state === 'finished' && game.finishDelay > 0) {
      game.finishDelay -= dt;
      if (game.finishDelay <= 0) showResult();
    }
  } else {
    world.updateTargets(game.clock);
  }

  if (game.drawing && game.state === 'playing') {
    game.draw = Math.min(1, game.draw + dt / CFG.DRAW_TIME);
  }
  if (game.goFlash > 0) game.goFlash -= dt;
  if (game.vib > 0) game.vib -= dt;

  for (const a of world.arrows) {
    a.trail.push({ x: a.x, y: a.y, z: a.z });
    if (a.trail.length > 12) a.trail.shift();
  }
  for (let i = game.floats.length - 1; i >= 0; i--) {
    const f = game.floats[i];
    f.age += dt;
    if (f.age >= f.life) game.floats.splice(i, 1);
  }
  refreshHud();
}

function render() {
  renderScene(world, game.clock);
  if (game.state === 'menu') return;
  drawBow();
  drawFloaters();
  if (game.state === 'countdown') drawCountdown();
  else if (game.goFlash > 0) drawGo();
  if (game.state !== 'finished') drawCrosshair();
}

let lastTs = 0;
function frame(ts) {
  requestAnimationFrame(frame);
  if (!lastTs) lastTs = ts;
  let dt = (ts - lastTs) / 1000;
  lastTs = ts;
  if (!(dt > 0)) dt = 0;
  if (dt > 0.1) dt = 0.1;   // 切到后台再回来时不追帧，相当于暂停
  try {
    update(dt);
    render();
  } catch (e) {
    if (!frame.err) { frame.err = true; console.error(e); }
  }
}

/* ===================== 8. 自检 ===================== */
function runSelfTests() {
  const out = [];
  const assert = (c, m) => { if (!c) throw new Error(m); };
  const near = (a, b, tol, m) => assert(Math.abs(a - b) <= tol, m + '（实际 ' + a.toFixed(4) + '，期望 ' + b.toFixed(4) + ' ±' + tol + '）');
  const test = (name, fn) => {
    try {
      out.push({ name, ok: true, detail: fn() || '' });
    } catch (e) {
      out.push({ name, ok: false, detail: String(e && e.message ? e.message : e) });
    }
  };
  const run = (w, sec) => { const n = Math.round(sec / CFG.STEP); for (let i = 0; i < n; i++) w.step(CFG.STEP); };
  const speedOf = p => CFG.MIN_SPEED + (CFG.MAX_SPEED - CFG.MIN_SPEED) * p;

  // 弹道解算：求能命中靶心的瞄准方向（含重力、风、靶子移动）
  function aimAt(w, t, power) {
    const v = speedOf(power), dz = t.z - CFG.BOW.z;
    let dx = 0, dy = 0, time = 0;
    for (let i = 0; i < 10; i++) {
      time = dz * Math.hypot(dx, dy, 1) / v;
      const pos = w.predict(t, w.time + time);
      dx = (pos.x - CFG.BOW.x - 0.5 * w.wind * time * time) / dz;
      dy = (pos.y - CFG.BOW.y + 0.5 * CFG.GRAVITY * time * time) / dz;
    }
    return { dx, dy, dz: 1, time };
  }
  function shootUntilDone(w, power, aimDir, maxSec) {
    const a = w.shoot(aimDir.dx, aimDir.dy, aimDir.dz, power);
    const max = Math.round((maxSec || 4) / CFG.STEP);
    let n = 0;
    while (w.arrows.includes(a) && n++ < max) w.step(CFG.STEP);
    assert(!w.arrows.includes(a), '箭在限定时间内没有落地或出界');
    return a;
  }

  test('配置：恰好 4 个靶子，编号 1–4', () => {
    assert(TARGET_DEFS.length === 4, '靶子数量不是 4');
    assert(TARGET_DEFS.every((d, i) => d.id === i + 1), '编号不连续');
    return TARGET_DEFS.map(d => d.id + ' 号靶 ' + d.z + ' m').join('，');
  });

  test('物理：重力下坠符合 g·t²/2', () => {
    const w = new World({ wind: 0, motion: 0 });
    const a = w.shoot(0, 0, 1, 1);
    run(w, 0.5);
    const cont = CFG.BOW.y - 0.5 * CFG.GRAVITY * 0.25;
    near(a.y, cont, 0.05, '0.5 s 后高度');
    near(a.z, CFG.BOW.z + CFG.MAX_SPEED * 0.5, 0.2, '0.5 s 后距离');
    return '0.5 s 后高度 ' + a.y.toFixed(3) + ' m（解析解 ' + cont.toFixed(3) + ' m）';
  });

  test('物理：侧风使箭横向偏移 ½·a·t²', () => {
    const w = new World({ wind: 1.5, motion: 0 });
    const a = w.shoot(0, 0, 1, 1);
    run(w, 0.4);
    near(a.x, CFG.BOW.x + 0.5 * 1.5 * 0.16, 0.005, '横向偏移');
    return '0.4 s 后横移 ' + (a.x - CFG.BOW.x).toFixed(3) + ' m';
  });

  test('物理：拉弓越满箭速越快', () => {
    const w = new World({ wind: 0, motion: 0 });
    const slow = w.shoot(0, 0, 1, 0.3), fast = w.shoot(0, 0, 1, 1);
    near(fast.speed, CFG.MAX_SPEED, 1e-9, '满弓箭速');
    near(slow.speed, speedOf(0.3), 1e-9, '30% 拉力箭速');
    assert(fast.speed > slow.speed + 20, '满弓与轻拉的箭速差过小');
    return '30% 拉力 ' + slow.speed.toFixed(1) + ' m/s，满弓 ' + fast.speed.toFixed(1) + ' m/s';
  });

  test('命中判定：四靶全部命中并完成计时', () => {
    const w = new World({ wind: 1.0, motion: 0 });
    let fin = null;
    w.onEvent = (type, info) => { if (type === 'finish') fin = info; };
    for (const t of w.targets) {
      shootUntilDone(w, 1, aimAt(w, t, 1));
      assert(t.hit, '靶' + t.id + ' 未命中');
    }
    assert(w.finished && fin, '没有触发完成事件');
    near(w.finalTime, w.targets[3].hitTime, 1e-9, '完成时间');
    assert(w.shots === 4, '箭数应为 4');
    assert(w.finalTime > 0.2 && w.finalTime < 6, '完成时间不合理');
    return '4 箭全部命中，完成用时 ' + fmtTime(w.finalTime);
  });

  test('命中判定：脱靶与重复命中不计数', () => {
    const w = new World({ wind: 0, motion: 0 });
    const t1 = w.targets[0];
    const bad = aimAt(w, t1, 1);
    bad.dx += 1.5 / (t1.z - CFG.BOW.z);
    shootUntilDone(w, 1, bad);
    assert(!t1.hit && !w.finished, '偏 1.5 m 的箭不应命中');
    shootUntilDone(w, 1, aimAt(w, t1, 1));
    assert(t1.hit && !w.finished, '只命中第一靶时不应完成');
    shootUntilDone(w, 1, aimAt(w, t1, 1));
    assert(w.targets.filter(t => t.hit).length === 1 && w.shots === 3, '重复命中不应重复计数');
    return '脱靶 1 箭、重复命中 1 箭均未计入';
  });

  test('移动靶：位置随时间变化，预判后可命中', () => {
    const w = new World({ wind: 0, motion: 1 });
    const t2 = w.targets[1], t4 = w.targets[3];
    const x0 = t2.x, y0 = t4.y;
    run(w, 1.0);
    assert(Math.abs(t2.x - x0) > 0.3 && Math.abs(t4.y - y0) > 0.3, '靶子没有移动');
    shootUntilDone(w, 1, aimAt(w, t2, 1));
    assert(t2.hit, '移动中的 2 号靶未命中');
    return '1 s 后 2 号靶横移 ' + (t2.x - x0).toFixed(2) + ' m，4 号靶升降 ' + (t4.y - y0).toFixed(2) + ' m';
  });

  test('计时与名次：等待越久用时越长，名次越低', () => {
    const lb = new Leaderboard(memoryStorage(), 'test', 10);
    const play = wait => {
      const w = new World({ wind: 0, motion: 0 });
      for (const t of w.targets) { run(w, wait); shootUntilDone(w, 1, aimAt(w, t, 1)); }
      return w;
    };
    const fast = play(0), slow = play(0.5);
    assert(slow.finalTime > fast.finalTime + 1.5, '等待后用时没有明显变长');
    const r1 = lb.add({ name: '慢', time: slow.finalTime, arrows: slow.shots, date: 1 });
    const r2 = lb.add({ name: '快', time: fast.finalTime, arrows: fast.shots, date: 2 });
    assert(r2.rank === 1 && r1.rank === 2 && r2.isBest && !r1.isBest, '名次不正确');
    assert(lb.load()[0].name === '快', '榜首不是用时最短者');
    return '快 ' + fmtTime(fast.finalTime) + '（第 ' + r2.rank + ' 名），慢 ' + fmtTime(slow.finalTime) + '（第 ' + r1.rank + ' 名）';
  });

  test('排行榜：用时升序、同用时箭少者靠前、仅保留前 10', () => {
    const lb = new Leaderboard(memoryStorage(), 'k', 10);
    const add = (name, time, arrows) => lb.add({ name, time, arrows, date: 1 }).rank;
    assert(add('A', 30, 5) === 1, 'A 应排第 1');
    assert(add('B', 12.5, 7) === 1, 'B 应排第 1');
    assert(add('C', 20, 4) === 3, 'C 应排第 3');
    assert(add('D', 12.5, 6) === 1, 'D 应排第 1');
    const names = lb.load().map(e => e.name).join('');
    assert(names === 'DBCA', '排序应为 D,B,C,A，实际 ' + names);
    for (let i = 0; i < 15; i++) lb.add({ name: 'X' + i, time: 100 + i, arrows: 4, date: 1 });
    const list = lb.load();
    assert(list.length === 10, '没有截断到 10 条');
    assert(list[0].name === 'D' && list[9].name === 'X5', '截断后顺序错误：' + list.map(e => e.name).join(','));
    return 'D(12.5 s/6 箭) > B(12.5 s/7 箭) > C(20 s) > A(30 s)';
  });

  test('排行榜：持久化、损坏数据容错与清空', () => {
    const st = memoryStorage();
    const lb = new Leaderboard(st, 'k', 10);
    lb.add({ name: '甲', time: 20, arrows: 4, date: 1 });
    const again = new Leaderboard(st, 'k', 10);
    assert(again.load().length === 1 && again.load()[0].name === '甲', '重新读取后数据丢失');
    st.setItem('k', '{bad json');
    assert(new Leaderboard(st, 'k').load().length === 0, '损坏的 JSON 应返回空榜');
    st.setItem('k', JSON.stringify([{ name: 'x', time: -1, arrows: 4 }, { name: 'y', time: 'abc' }, null, { name: 'z', time: 9, arrows: 5 }]));
    const l = new Leaderboard(st, 'k').load();
    assert(l.length === 1 && l[0].name === 'z', '非法条目没有被过滤');
    again.clear();
    assert(again.load().length === 0, '清空失败');
    return '读写、损坏数据、非法条目、清空均正常';
  });

  test('昵称清洗：默认值、去空白、长度限制、控制字符', () => {
    assert(cleanName('  小明  ') === '小明', '应去除首尾空格');
    assert(cleanName('') === '匿名射手', '空昵称应有默认值');
    assert(Array.from(cleanName('一二三四五六七八九十十一十二十三')).length === CFG.NAME_MAX, '应截断到 12 个字');
    assert(cleanName('a\u0000b\nc') === 'abc', '应移除控制字符');
    return '全部正常';
  });

  test('时间格式', () => {
    assert(fmtTime(0) === '00:00.00', '0 秒');
    assert(fmtTime(7.456) === '00:07.46', '7.456 秒');
    assert(fmtTime(59.999) === '01:00.00', '59.999 秒进位');
    assert(fmtTime(61.5) === '01:01.50', '61.5 秒');
    return '00:07.46 / 01:00.00 / 01:01.50';
  });

  test('渲染冒烟：命中、飞行、落地等状态各绘制一帧不报错', () => {
    const w = new World({ wind: -1.2, motion: 1 });
    shootUntilDone(w, 1, aimAt(w, w.targets[0], 1));
    run(w, 0.2);
    const flying = w.shoot(0.05, 0.25, 1, 0.6);
    run(w, 0.15);
    flying.trail.push({ x: 0.1, y: 2.2, z: 5 }, { x: 0.2, y: 2.6, z: 6.5 });
    w.shoot(0, -0.3, 1, 0.5);
    run(w, 0.3);
    assert(w.targets[0].hit, '应有已命中的靶子');
    assert(w.ground.length === 1, '应有插在地上的箭');
    assert(w.arrows.length === 1, '应有飞行中的箭');
    const keep = { state: game.state, draw: game.draw, drawing: game.drawing };
    try {
      for (const st of ['menu', 'countdown', 'playing', 'finished']) {
        game.state = st;
        game.drawing = st === 'playing';
        game.draw = st === 'playing' ? 0.6 : 0;
        renderScene(w, 1.3);
        drawBow();
        drawCrosshair();
        drawFloaters();
        drawCountdown();
        drawGo();
      }
    } finally {
      game.state = keep.state;
      game.draw = keep.draw;
      game.drawing = keep.drawing;
    }
    return '场景、靶子、箭、弓、准星、倒计时均绘制成功';
  });

  test('流程：倒计时 → 计时 → 四靶命中 → 成绩入榜 → 结算', () => {
    const keep = {
      world, board, state: game.state, draw: game.draw, drawing: game.drawing, countdown: game.countdown,
      acc: game.acc, result: game.result, finishDelay: game.finishDelay, floats: game.floats.slice(),
    };
    try {
      board = new Leaderboard(memoryStorage(), 'flow-test', 10);
      world = new World({ wind: 0, motion: 0, onEvent: onWorldEvent });
      startRound();
      assert(game.state === 'countdown', '开始后应进入倒计时');
      update(1.5);
      assert(game.state === 'countdown' && world.time === 0, '倒计时期间不应计时');
      update(1.6);
      assert(game.state === 'playing', '倒计时结束后应开始计时');
      for (const t of world.targets) {
        if (world.finished) break;
        const a = aimAt(world, t, 1);
        aim.x = view.cx + a.dx * view.f;
        aim.y = view.hy - a.dy * view.f;
        beginDraw('test');
        game.draw = 1;
        releaseDraw();
        for (let i = 0; i < 480 && world.arrows.length; i++) update(CFG.STEP * 2);
      }
      assert(game.state === 'finished' && world.finished, '四靶命中后应结束');
      const list = board.load();
      assert(list.length === 1 && list[0].name === playerName, '成绩没有入榜');
      assert(Math.abs(list[0].time - world.finalTime) < 1e-9, '入榜用时与完成时间不一致');
      update(1.5);
      assert(!el.result.classList.contains('hidden'), '结算面板没有显示');
      assert(el.timer.textContent === fmtTime(world.finalTime), '计时器没有停在完成时间');
      return '成绩 ' + fmtTime(world.finalTime) + ' 已入榜，结算面板正常显示';
    } finally {
      game.state = keep.state;
      game.draw = keep.draw;
      game.drawing = false;
      game.countdown = keep.countdown;
      game.acc = keep.acc;
      game.result = keep.result;
      game.finishDelay = keep.finishDelay;
      game.floats = keep.floats;
      world = keep.world;
      board = keep.board;
      aim.x = view.cx;
      aim.y = view.hy;
      toMenu();
    }
  });

  return out;
}

function showSelfTests() {
  const res = runSelfTests();
  el.selftestList.textContent = '';
  for (const r of res) {
    const row = document.createElement('div');
    row.className = 'st ' + (r.ok ? 'ok' : 'fail');
    const mark = document.createElement('span');
    mark.className = 'mark';
    mark.textContent = r.ok ? '✓' : '✗';
    const body = document.createElement('div');
    const name = document.createElement('div');
    name.textContent = r.name;
    body.appendChild(name);
    if (r.detail) {
      const d = document.createElement('div');
      d.className = 'detail';
      d.textContent = r.detail;
      body.appendChild(d);
    }
    row.appendChild(mark);
    row.appendChild(body);
    el.selftestList.appendChild(row);
  }
  const passed = res.filter(r => r.ok).length;
  el.selftestSummary.textContent = passed + '/' + res.length + ' 项通过' + (passed === res.length ? '，全部正常。' : '，存在失败项。');
  el.selftestSummary.className = passed === res.length ? 'ok' : 'fail';
  el.selftest.classList.remove('hidden');
  window.__archery4SelfTest = res;
  return res;
}
el.selftestClose.addEventListener('click', () => el.selftest.classList.add('hidden'));

/* ===================== 9. 启动 ===================== */
for (let i = 1; i <= TARGET_DEFS.length; i++) {
  const d = document.createElement('span');
  d.className = 'dot';
  d.textContent = String(i);
  el.dots.appendChild(d);
}
el.name.value = playerName;
resize();
window.addEventListener('resize', resize);
refreshMenu();
syncMute();
requestAnimationFrame(frame);

if (/[?&#]selftest\b/.test(location.search + location.hash)) showSelfTests();

window.__archery4 = {
  CFG, TARGET_DEFS, World, Leaderboard, runSelfTests, game, view,
  get world() { return world; },
  get board() { return board; },
};
})();
</script>
</body>
</html>
```

## 运行方式

1. 把上面的内容保存为 `index.html`。
2. 用 Chrome、Edge、Firefox 或 Safari 直接双击打开即可，不需要构建、联网或服务器。
3. 如果想用手机访问，可在文件所在目录执行 `python3 -m http.server 8000`，然后在手机浏览器打开 `http://电脑的局域网IP:8000/`。

## 测试说明

**自动自检**：打开 `index.html?selftest=1`（或 `index.html#selftest`），页面会弹出自检结果，预期为 **14/14 项通过**。也可以在浏览器控制台执行 `__archery4.runSelfTests()` 查看结果。

自检覆盖：
- 靶子数量恰为 4 个。
- 重力下坠、风力偏移、箭速与拉力的关系。
- 四个靶子全部命中并触发停表。
- 脱靶和重复命中不计数。
- 移动靶的命中判定。
- 排行榜排序、截断到前 10、持久化、损坏数据容错和清空。
- 从开始到结算的完整流程。
- 各状态渲染一帧不报错。

**手动验收清单**：
1. 主菜单显示 4 个靶子对应的场景和排行榜。
2. 点击“开始射击”，出现 3-2-1 倒计时，倒计时期间计时器为 `00:00.00`。
3. 按住左键拉弓，准星外圈和底部力量条同步增长；松开后箭飞出并下坠。
4. 每命中一个靶子，靶子倒下，左上角对应圆点变绿。
5. 4 个靶子全部命中后计时停止，弹出结算面板，本局成绩高亮显示。
6. 用更短时间再完成一局，新成绩排在更前。
7. 刷新页面，排行榜仍然保留。
8. 按 `R` 可随时重开，按 `Esc` 返回菜单。

## 说明

- 排行榜存在当前浏览器的 `localStorage` 中，只保留前 10 名；清除浏览器站点数据或在菜单点“清空排行榜”即可重置。
- 当前对话环境没有浏览器，我无法实际启动页面验证，以上自检和手动清单需要你在本地跑一遍。