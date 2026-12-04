下面是完整的单文件电梯模拟器。将其保存为 `elevator.html` 即可运行，无任何外部依赖。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>电梯模拟器</title>
<style>
  :root {
    --bg: #0a0f1e;
    --ink: #e8edf7;
    --muted: #8e9ab8;
    --line: #27334f;
    --panel: #17223b;
    --panel-hi: #1f2d4b;
    --accent: #5eead4;
    --accent-ink: #052e26;
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; margin: 0; }
  body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    font: 14px/1.4 -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB",
      "Microsoft YaHei", "Noto Sans SC", sans-serif;
    color: var(--ink);
    background: radial-gradient(900px 420px at 50% -120px, #1b2a4d 0%, transparent 70%), var(--bg);
    -webkit-font-smoothing: antialiased;
  }
  button, select, input { font: inherit; color: inherit; }
  button:focus-visible, select:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

  /* ---------- 顶栏 ---------- */
  .topbar {
    display: flex; align-items: center; flex-wrap: wrap; gap: 10px 22px;
    padding: 11px 20px;
    border-bottom: 1px solid rgba(255, 255, 255, .06);
    background: rgba(10, 15, 30, .55);
  }
  .brand { display: flex; align-items: center; gap: 11px; margin-right: auto; }
  .brand h1 { margin: 0; font-size: 16px; font-weight: 650; letter-spacing: .04em; }
  .brand p { margin: 1px 0 0; font-size: 12px; color: var(--muted); }
  .logo {
    display: grid; grid-template-columns: repeat(3, 5px); align-items: end; gap: 3px;
    height: 36px; padding: 7px;
    border: 1px solid var(--line); border-radius: 10px; background: var(--panel);
  }
  .logo i { width: 5px; border-radius: 2px; background: var(--accent); }
  .logo i:nth-child(1) { height: 16px; }
  .logo i:nth-child(2) { height: 10px; opacity: .6; }
  .logo i:nth-child(3) { height: 13px; opacity: .8; }

  .controls { display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }
  .field { display: flex; align-items: center; gap: 8px; font-size: 13px; color: var(--muted); }
  select {
    appearance: none; -webkit-appearance: none;
    height: 34px; padding: 0 30px 0 12px; cursor: pointer;
    border: 1px solid var(--line); border-radius: 9px; color: var(--ink);
    background: var(--panel) url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='10' height='6'><path d='M1 1l4 4 4-4' fill='none' stroke='%238e9ab8' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round'/></svg>") no-repeat right 11px center;
  }
  select:hover { background-color: var(--panel-hi); }
  select option { background: var(--panel); color: var(--ink); }
  .stepper {
    display: inline-flex; align-items: center; overflow: hidden;
    height: 34px; border: 1px solid var(--line); border-radius: 9px; background: var(--panel);
  }
  .stepper button {
    width: 30px; height: 100%; border: 0; background: transparent;
    color: var(--muted); font-size: 16px; cursor: pointer;
  }
  .stepper button:hover { background: var(--panel-hi); color: var(--ink); }
  .stepper input {
    width: 38px; height: 100%; border: 0; outline: 0; background: transparent;
    text-align: center; font-variant-numeric: tabular-nums; color: var(--ink);
    -moz-appearance: textfield; appearance: textfield;
  }
  .stepper input:focus-visible { outline: 2px solid var(--accent); outline-offset: -2px; }
  .stepper input::-webkit-outer-spin-button,
  .stepper input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
  .btn {
    height: 34px; padding: 0 14px; cursor: pointer;
    border: 1px solid var(--line); border-radius: 9px; background: var(--panel);
    font-weight: 550; transition: background .15s, transform .06s;
  }
  .btn:hover { background: var(--panel-hi); }
  .btn:active { transform: translateY(1px); }
  .btn.primary { border-color: var(--accent); background: var(--accent); color: var(--accent-ink); font-weight: 650; }
  .btn.primary:hover { background: #86f5e4; }
  .btn.ghost { background: transparent; }
  .btn.ghost:hover { background: var(--panel); }

  .right { display: flex; align-items: center; gap: 18px; }
  .seg {
    display: inline-flex; overflow: hidden; height: 34px;
    border: 1px solid var(--line); border-radius: 9px; background: var(--panel);
  }
  .seg button { padding: 0 11px; border: 0; background: transparent; color: var(--muted); font-size: 13px; cursor: pointer; }
  .seg button:hover { color: var(--ink); }
  .seg button.on { background: #26375c; color: var(--ink); }
  .stats { display: flex; gap: 14px; }
  .stats div { display: flex; flex-direction: column; align-items: center; min-width: 42px; }
  .stats b { font-size: 17px; line-height: 1.15; font-variant-numeric: tabular-nums; }
  .stats span { font-size: 11px; color: var(--muted); }

  /* ---------- 舞台与楼体 ---------- */
  main {
    position: relative; flex: 1 1 auto; min-height: 380px;
    display: flex; align-items: center; justify-content: center;
    padding: 14px; overflow: hidden;
  }
  .stage { position: relative; flex: none; }
  .building {
    position: absolute; inset: 0; overflow: hidden;
    border-radius: 14px; background: #0d1424;
    box-shadow: 0 0 0 1px #2a3757, 0 30px 70px rgba(0, 0, 0, .5);
  }
  .roof {
    position: absolute; left: 0; right: 0; top: 0; height: 30px;
    background: #0b1120; border-bottom: 1px solid #222d49;
  }
  .roof span {
    position: absolute; top: 0; height: 30px;
    display: flex; align-items: center; justify-content: center;
    font-size: 11px; letter-spacing: .25em; color: #5d6a8a;
  }
  .floor { position: absolute; left: 0; right: 0; background: linear-gradient(180deg, #18233d, #141d33); }
  .floor::after { content: ""; position: absolute; left: 0; right: 0; bottom: 0; height: 3px; background: #2c3a5c; }
  .floor.sel { background: linear-gradient(180deg, #1e2c4d, #19243f); }
  .label {
    position: absolute; left: 0; top: 0; bottom: 3px; width: 54px;
    border: 0; border-right: 1px solid #222d49; background: #0e1628;
    color: #8794b3; font-size: 13px; font-weight: 600; letter-spacing: .03em; cursor: pointer;
  }
  .label:hover { background: #152038; color: #fff; }
  .floor.sel .label { color: var(--accent); box-shadow: inset 3px 0 0 var(--accent); }

  /* ---------- 电梯井、轿厢、门 ---------- */
  .shaft {
    position: absolute; top: 30px; bottom: 8px;
    border-left: 1px solid #222d49; border-right: 1px solid #222d49;
    background: linear-gradient(90deg, #070b16, #0b1222 50%, #070b16);
  }
  .shaft::before {
    content: ""; position: absolute; left: 50%; top: 0; bottom: 0; width: 2px; margin-left: -1px;
    background: repeating-linear-gradient(180deg, #18223a 0 5px, transparent 5px 11px);
  }
  .landing {
    position: absolute;
    border: 1px solid rgba(255, 255, 255, .07); border-bottom: 0; border-radius: 6px 6px 0 0;
    background: rgba(255, 255, 255, .02);
  }
  .cap {
    position: absolute; top: -25px; height: 20px;
    border: 1px solid #222d49; border-radius: 6px; background: #131c31;
    color: #6f7c9c; font: 600 11px/18px ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; text-align: center;
    transition: color .2s, border-color .2s, box-shadow .2s;
  }
  .shaft.busy .cap { color: var(--accent); border-color: rgba(94, 234, 212, .45); box-shadow: 0 0 12px rgba(94, 234, 212, .18); }
  .cable { position: absolute; width: 1px; background: #2b3858; }
  .car, .doors { position: absolute; left: 0; top: 0; width: 44px; height: 50px; will-change: transform; }
  .car {
    border-radius: 6px 6px 2px 2px;
    background: linear-gradient(180deg, #3b4b70, #273352);
    box-shadow: 0 0 0 1px #6f82ad, 0 10px 20px rgba(0, 0, 0, .45);
  }
  .car::after { content: ""; position: absolute; left: 0; right: 0; bottom: 0; height: 3px; border-radius: 0 0 2px 2px; background: #8a9cc6; }
  .lamp {
    position: absolute; inset: 2px 2px 3px; border-radius: 4px 4px 0 0; opacity: 0;
    background: linear-gradient(180deg, #fff6d5, #f7d98b 75%, #e0b25a);
  }
  .doors { overflow: hidden; border-radius: 6px 6px 2px 2px; }
  .door {
    position: absolute; top: 0; bottom: 3px; width: 50%; will-change: transform;
    background: linear-gradient(180deg, rgba(176, 192, 226, .55), rgba(108, 126, 166, .55));
  }
  .door.l { left: 0; border-right: 1px solid rgba(230, 236, 252, .55); }
  .door.r { right: 0; border-left: 1px solid rgba(230, 236, 252, .55); }
  .door::after { content: ""; position: absolute; left: 24%; right: 24%; top: 7px; height: 15px; border-radius: 2px; background: rgba(255, 255, 255, .12); }

  /* ---------- 乘客 ---------- */
  .people { position: absolute; inset: 0; pointer-events: none; }
  .person {
    position: absolute; left: 0; top: 0; width: 20px; height: 34px; margin: -34px 0 0 -10px;
    pointer-events: auto; will-change: transform, opacity; --c: #7dd3fc;
  }
  .person::after {
    content: ""; position: absolute; left: 50%; bottom: -1px; width: 14px; height: 4px; margin-left: -7px;
    border-radius: 50%; background: rgba(0, 0, 0, .4);
  }
  .person::before {
    content: ""; position: absolute; inset: -4px -3px -2px; opacity: 0; transition: opacity .12s;
    border: 1px solid rgba(255, 255, 255, .6); border-radius: 9px; background: rgba(255, 255, 255, .08);
  }
  .person.hover::before { opacity: 1; }
  .person.spawn { animation: fadein .3s ease-out; }
  .fig { position: absolute; inset: 0; transform-origin: 50% 100%; transition: transform .16s ease, opacity .2s ease; }
  .body { position: absolute; inset: 0; }
  .person i { position: absolute; background: var(--c); }
  .person .head { left: 50%; top: 1px; width: 9px; height: 9px; margin-left: -4.5px; border-radius: 50%; }
  .person .torso { left: 50%; top: 10px; width: 12px; height: 14px; margin-left: -6px; border-radius: 5px 5px 3px 3px; }
  .person .leg { top: 23px; width: 4px; height: 10px; border-radius: 2px; filter: brightness(.72); }
  .person .leg.l { left: 3px; }
  .person .leg.r { right: 3px; }
  .person.hover .fig { transform: scale(1.25); }
  .person.inside .fig { opacity: .42; }
  .person.inside.hover .fig { opacity: .8; }
  .person.walking .body { animation: bob .26s ease-in-out infinite alternate; }
  .person.walking .leg.l { animation: stepA .26s ease-in-out infinite alternate; }
  .person.walking .leg.r { animation: stepB .26s ease-in-out infinite alternate; }
  @keyframes fadein { from { opacity: 0; } to { opacity: 1; } }
  @keyframes bob { from { transform: translateY(0); } to { transform: translateY(-1.5px); } }
  @keyframes stepA { from { transform: translateY(0); } to { transform: translateY(-3px); } }
  @keyframes stepB { from { transform: translateY(-3px); } to { transform: translateY(0); } }

  /* ---------- 提示框、消息、页脚 ---------- */
  .tip {
    position: fixed; left: 0; top: 0; z-index: 20; pointer-events: none;
    padding: 6px 10px; border-radius: 8px; background: #f8fafc; color: #0f172a;
    font-size: 12px; line-height: 1.35; white-space: nowrap; text-align: center;
    box-shadow: 0 8px 22px rgba(0, 0, 0, .45);
    transform: translate(-50%, -100%); opacity: 0; transition: opacity .12s;
  }
  .tip.show { opacity: 1; }
  .tip b { display: block; font-size: 13px; }
  .tip small { color: #475569; font-size: 11px; }
  .tip::after {
    content: ""; position: absolute; left: 50%; bottom: -4px; width: 9px; height: 9px; margin-left: -4.5px;
    border-radius: 2px; background: #f8fafc; transform: rotate(45deg);
  }
  .toast {
    position: absolute; left: 50%; bottom: 16px; z-index: 5; pointer-events: none;
    padding: 8px 14px; border-radius: 999px; white-space: nowrap;
    border: 1px solid rgba(251, 191, 36, .45); background: rgba(40, 30, 10, .92); color: #fde68a; font-size: 13px;
    opacity: 0; transform: translate(-50%, 8px); transition: opacity .2s, transform .2s;
  }
  .toast.show { opacity: 1; transform: translate(-50%, 0); }
  .hint { padding: 4px 16px 12px; text-align: center; font-size: 12px; color: #6f7c9c; }
</style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <span class="logo" aria-hidden="true"><i></i><i></i><i></i></span>
      <div>
        <h1>电梯模拟器</h1>
        <p>3 部电梯 · 每部每次仅载 1 人</p>
      </div>
    </div>

    <form class="controls" id="form" autocomplete="off">
      <div class="field">
        <span>楼层</span>
        <select id="floor" aria-label="楼层"></select>
      </div>
      <div class="field">
        <span>人数</span>
        <span class="stepper">
          <button type="button" id="minus" aria-label="减少人数">−</button>
          <input id="count" type="number" min="1" max="12" step="1" value="3" inputmode="numeric" aria-label="人数">
          <button type="button" id="plus" aria-label="增加人数">+</button>
        </span>
      </div>
      <button class="btn primary" type="submit">生成乘客</button>
      <button class="btn" type="button" id="random">随机生成</button>
      <button class="btn ghost" type="button" id="clear">清空</button>
    </form>

    <div class="right">
      <div class="seg" id="speed" role="group" aria-label="模拟速度">
        <button type="button" data-speed="1" class="on">1×</button>
        <button type="button" data-speed="2">2×</button>
        <button type="button" data-speed="4">4×</button>
      </div>
      <div class="stats">
        <div><b id="stWait">0</b><span>候梯</span></div>
        <div><b id="stRide">0</b><span>乘梯</span></div>
        <div><b id="stDone">0</b><span>已送达</span></div>
      </div>
    </div>
  </header>

  <main id="main">
    <div class="stage" id="stage">
      <div class="building" id="building"></div>
      <div class="people" id="people"></div>
    </div>
    <div class="toast" id="toast" role="status" aria-live="polite"></div>
  </main>

  <footer class="hint">把鼠标悬停在乘客身上，可查看其目标楼层 · 点击左侧楼层号可快速选择楼层</footer>
  <div class="tip" id="tip" role="tooltip"></div>

<script>
(() => {
  'use strict';

  /* ---------- 可调参数 ---------- */
  const FLOORS = 8;        // 楼层数
  const ELEVATORS = 3;     // 电梯数（每部每次只载 1 人）
  const CAP = 12;          // 每层候梯区容量
  const V_MAX = 2.6;       // 电梯最高速度（层/秒）
  const ACC = 6;           // 电梯加速度（层/秒²）
  const DOOR_T = 0.35;     // 开关门耗时（秒）
  const DWELL = 0.2;       // 乘客进出后的停顿（秒）
  const WALK_V = 150;      // 步行速度（px/秒）
  const ARRIVE_V = 230;    // 走进候梯区的速度（px/秒）
  const STAGGER = 0.16;    // 同层乘客依次出发的间隔（秒）
  const COLORS = ['#7dd3fc', '#fda4af', '#bef264', '#fcd34d', '#c4b5fd', '#fdba74', '#5eead4', '#f9a8d4'];

  /* ---------- 布局（px） ---------- */
  const FLOOR_H = 58, SLAB = 3, ROOF = 30, BASE = 8;
  const LABEL_W = 54, SLOT_W = 22;
  const WAIT_R = LABEL_W + CAP * SLOT_W + 22;                 // 候梯区右边界
  const SHAFT_W = 56, SHAFT_GAP = 10, SHAFT_X0 = WAIT_R + 12;
  const SHAFT_SPAN = ELEVATORS * SHAFT_W + (ELEVATORS - 1) * SHAFT_GAP;
  const CAR_W = 44, CAR_H = 50;
  const W = SHAFT_X0 + SHAFT_SPAN + 92;                       // 场景宽
  const H = ROOF + FLOORS * FLOOR_H + BASE;                   // 场景高
  const SPAWN_X = LABEL_W + 12;                               // 乘客出现的位置
  const EXIT_X = W - 12;                                      // 乘客离开的位置

  /* ---------- 工具 ---------- */
  const $ = id => document.getElementById(id);
  const el = (tag, cls, css) => {
    const n = document.createElement(tag);
    if (cls) n.className = cls;
    if (css) n.style.cssText = css;
    return n;
  };
  const clampInt = (v, lo, hi) => {
    v = parseInt(v, 10);
    if (Number.isNaN(v)) v = lo;
    return Math.min(hi, Math.max(lo, v));
  };

  const main = $('main'), stage = $('stage'), building = $('building');
  const peopleLayer = $('people'), tip = $('tip'), toastEl = $('toast');
  stage.style.width = W + 'px';
  stage.style.height = H + 'px';

  const feetY = f => ROOF + (FLOORS - f + 1) * FLOOR_H - SLAB;   // 脚底 y（f 可为小数）
  const shaftX = i => SHAFT_X0 + i * (SHAFT_W + SHAFT_GAP);
  const slotX = k => WAIT_R - 14 - k * SLOT_W;                   // 0 号位最靠近电梯

  /* ---------- 搭建场景 ---------- */
  const floorEls = [null];
  const elevators = [];

  (function buildScene() {
    const roof = el('div', 'roof');
    const capA = el('span', '', `left:${LABEL_W}px;width:${WAIT_R - LABEL_W}px`);
    const capB = el('span', '', `left:${SHAFT_X0 + SHAFT_SPAN}px;right:0`);
    capA.textContent = '候梯区';
    capB.textContent = '出口';
    roof.append(capA, capB);
    building.appendChild(roof);

    for (let f = 1; f <= FLOORS; f++) {
      const row = el('div', 'floor', `top:${ROOF + (FLOORS - f) * FLOOR_H}px;height:${FLOOR_H}px`);
      const label = el('button', 'label');
      label.type = 'button';
      label.textContent = f + 'F';
      label.dataset.floor = f;
      row.appendChild(label);
      building.appendChild(row);
      floorEls[f] = row;
    }

    for (let i = 0; i < ELEVATORS; i++) {
      const x = shaftX(i);
      const shaft = el('div', 'shaft', `left:${x}px;width:${SHAFT_W}px`);
      for (let f = 1; f <= FLOORS; f++) {
        shaft.appendChild(el('div', 'landing',
          `left:${(SHAFT_W - CAR_W) / 2 - 1}px;width:${CAR_W + 2}px;top:${feetY(f) - CAR_H - ROOF - 1}px;height:${CAR_H + 1}px`));
      }
      const cap = el('div', 'cap', `left:8px;width:${SHAFT_W - 16}px`);
      cap.textContent = i + 1;
      shaft.appendChild(cap);

      const carX = x + (SHAFT_W - CAR_W) / 2;
      const cable = el('div', 'cable', `left:${x + SHAFT_W / 2 - 0.5}px;top:${ROOF}px`);
      const car = el('div', 'car', `left:${carX}px`);
      const lamp = el('div', 'lamp');
      car.appendChild(lamp);
      const doors = el('div', 'doors', `left:${carX}px`);
      const dl = el('div', 'door l'), dr = el('div', 'door r');
      doors.append(dl, dr);
      building.append(shaft, cable, car, doors);

      elevators.push({
        id: i + 1, cx: x + SHAFT_W / 2,
        pos: 1, vel: 0, target: 1,          // 位置与目标（单位：层）
        state: 'idle', phase: '', door: 0, timer: 0, passenger: null,
        shaft, cap, cable, car, lamp, doors, dl, dr, dy: NaN, dd: NaN
      });
    }
  })();

  /* ---------- 乘客与队列 ---------- */
  const persons = new Map();   // id -> 乘客
  const queues = [];           // 每层尚未上电梯的乘客，按到达先后排列
  const nextSpawn = [];        // 每层下一位乘客可出发的模拟时刻
  for (let f = 0; f <= FLOORS; f++) { queues.push([]); nextSpawn.push(0); }
  let nextId = 1, simTime = 0, delivered = 0;

  function spawn(floor, n) {
    let made = 0;
    for (let i = 0; i < n && queues[floor].length < CAP; i++) {
      let last = -1;
      for (const q of queues[floor]) if (q.slot > last) last = q.slot;
      if (last + 1 >= CAP) {                       // 队尾贴到墙根：大家前移一位，让出队尾
        for (const q of queues[floor]) moveToSlot(q, q.slot - 1);
        last = CAP - 2;
      }
      const delay = Math.max(0, nextSpawn[floor] - simTime);
      nextSpawn[floor] = simTime + delay + STAGGER;
      queues[floor].push(createPerson(floor, last + 1, delay));
      made++;
    }
    return made;
  }

  function createPerson(floor, slot, delay) {
    let dest;
    do { dest = 1 + Math.floor(Math.random() * FLOORS); } while (dest === floor);   // 随机目标楼层（不等于出发楼层）
    const id = nextId++;
    const node = el('div', 'person spawn');
    node.dataset.id = id;
    node.style.setProperty('--c', COLORS[Math.floor(Math.random() * COLORS.length)]);
    node.innerHTML = '<div class="fig"><div class="body"><i class="head"></i><i class="torso"></i><i class="leg l"></i><i class="leg r"></i></div></div>';
    peopleLayer.appendChild(node);
    const p = {
      id, from: floor, dest, floor, slot,
      x: SPAWN_X, y: feetY(floor),
      status: 'arriving',   // arriving → waiting → assigned → boarding → riding → exiting
      delay, walk: null, elev: null, opacity: 1,
      node, tx: NaN, ty: NaN, op: -1
    };
    persons.set(id, p);
    place(p);
    return p;
  }

  function walkTo(p, x, v = WALK_V) {
    p.walk = { x0: p.x, x1: x, t: 0, T: Math.max(0.3, Math.abs(x - p.x) / v) };
    p.node.classList.add('walking');
  }

  function moveToSlot(p, slot) {
    p.slot = slot;
    if (p.delay <= 0) walkTo(p, slotX(slot), ARRIVE_V);
  }

  function leaveQueue(p) {
    const q = queues[p.floor];
    const i = q.indexOf(p);
    if (i >= 0) q.splice(i, 1);
  }

  function stepPerson(p, dt) {
    if (p.delay > 0) {
      p.delay -= dt;
      if (p.delay > 0) return;
      walkTo(p, slotX(p.slot), ARRIVE_V);
    }
    const w = p.walk;
    if (w) {
      w.t += dt;
      const k = Math.min(1, w.t / w.T);
      p.x = w.x0 + (w.x1 - w.x0) * (0.5 - 0.5 * Math.cos(Math.PI * k));   // 缓入缓出
      if (k >= 1) {
        p.walk = null;
        p.node.classList.remove('walking');
        if (p.status === 'arriving') p.status = 'waiting';
      }
    }
    if (p.status === 'riding') {                    // 跟随轿厢
      p.x = p.elev.cx;
      p.y = feetY(p.elev.pos);
    } else if (p.status === 'exiting') {            // 走出出口并淡出
      p.opacity = Math.max(0, Math.min(1, (EXIT_X - p.x) / 26));
      if (p.x >= EXIT_X - 0.01) {
        persons.delete(p.id);
        p.node.remove();
      }
    }
  }

  function place(p) {
    const x = Math.round(p.x * 10) / 10, y = Math.round(p.y * 10) / 10;
    if (x !== p.tx || y !== p.ty) {
      p.tx = x; p.ty = y;
      p.node.style.transform = `translate3d(${x}px,${y}px,0)`;
    }
    const o = Math.round(p.opacity * 100) / 100;
    if (o !== p.op) { p.op = o; p.node.style.opacity = o; }
  }

  /* ---------- 调度：先到先得，每部电梯只接一人 ---------- */
  function dispatch() {
    for (;;) {
      const idle = elevators.filter(e => e.state === 'idle');
      if (!idle.length) return;
      let best = null;                              // 全场等待最久的人
      for (let f = 1; f <= FLOORS; f++) {
        for (const p of queues[f]) {
          if (p.status === 'arriving') break;       // 还在走来，后面的人不能插队
          if (p.status === 'waiting') { if (!best || p.id < best.id) best = p; break; }
        }
      }
      if (!best) return;
      let e = idle[0];                              // 离他最近的空闲电梯
      for (const c of idle) if (Math.abs(c.pos - best.floor) < Math.abs(e.pos - best.floor)) e = c;
      assign(e, best);
    }
  }

  function assign(e, p) {
    p.status = 'assigned';
    p.elev = e;
    e.passenger = p;
    e.phase = 'pickup';
    e.target = p.floor;
    e.state = Math.abs(e.pos - p.floor) < 1e-6 ? 'opening' : 'moving';
    showCap(e);
  }

  function showCap(e) {
    const busy = e.state !== 'idle';
    e.shaft.classList.toggle('busy', busy);
    if (!busy) { e.cap.textContent = e.id; return; }
    const arrow = e.target > e.pos + 1e-6 ? '▲' : e.target < e.pos - 1e-6 ? '▼' : '●';
    e.cap.textContent = arrow + ' ' + e.target;
  }

  /* ---------- 电梯状态机 ---------- */
  const floorBusy = e => elevators.some(o => o !== e && o.door > 0 && Math.abs(o.pos - e.pos) < 0.01);

  function travel(e, dt) {                          // 匀加减速行驶，到站返回 true
    const d = e.target - e.pos;
    const dist = Math.abs(d);
    e.vel = Math.min(V_MAX, e.vel + ACC * dt, Math.sqrt(2 * ACC * dist));
    const step = e.vel * dt;
    if (step >= dist) { e.pos = e.target; e.vel = 0; return true; }
    e.pos += Math.sign(d) * step;
    return false;
  }

  function stepElevator(e, dt) {
    switch (e.state) {
      case 'moving':
        if (travel(e, dt)) { e.state = 'opening'; showCap(e); }
        break;

      case 'opening': {
        if (e.door === 0 && floorBusy(e)) break;    // 同一楼层同时只让一部电梯开门，乘客依次上梯
        e.door += dt / DOOR_T;
        if (e.door < 1) break;
        e.door = 1;
        const p = e.passenger;
        if (e.phase === 'pickup') {
          leaveQueue(p);                            // 其余乘客留在原地继续等待
          p.status = 'boarding';
          walkTo(p, e.cx);
          e.state = 'boarding';
        } else {
          p.status = 'exiting';
          p.node.classList.remove('inside');
          walkTo(p, EXIT_X);
          delivered++;
          e.state = 'alighting';
        }
        break;
      }

      case 'boarding':
        if (!e.passenger.walk) {                    // 乘客已走进轿厢
          e.passenger.status = 'riding';
          e.passenger.node.classList.add('inside');
          e.timer = DWELL;
          e.state = 'closing';
        }
        break;

      case 'alighting':
        if (e.passenger.x > e.cx + CAR_W / 2 + 6) { // 乘客已走出门口
          e.timer = DWELL;
          e.state = 'closing';
        }
        break;

      case 'closing':
        if (e.timer > 0) { e.timer -= dt; break; }
        e.door -= dt / DOOR_T;
        if (e.door > 0) break;
        e.door = 0;
        if (e.phase === 'pickup') {
          e.phase = 'dropoff';
          e.target = e.passenger.dest;
          e.state = 'moving';
        } else {
          e.passenger = null;
          e.phase = '';
          e.state = 'idle';
        }
        showCap(e);
        break;
    }
  }

  function drawElevator(e) {
    const y = Math.round((feetY(e.pos) - CAR_H) * 100) / 100;
    if (y !== e.dy) {
      e.dy = y;
      const t = `translate3d(0,${y}px,0)`;
      e.car.style.transform = t;
      e.doors.style.transform = t;
      e.cable.style.height = Math.max(0, y - ROOF) + 'px';
    }
    const o = Math.round(e.door * 100) / 100;
    if (o !== e.dd) {
      e.dd = o;
      e.dl.style.transform = `translateX(${-o * 88}%)`;
      e.dr.style.transform = `translateX(${o * 88}%)`;
      e.lamp.style.opacity = o;
    }
  }

  /* ---------- 悬停提示框 ---------- */
  const mouse = { x: 0, y: 0, inside: false };
  let hovered = null, tipKey = '';

  function statusText(p) {
    switch (p.status) {
      case 'arriving': return '正在走向候梯区';
      case 'waiting': return `排队第 ${queues[p.floor].indexOf(p) + 1} 位`;
      case 'assigned': return `已分配电梯 ${p.elev.id}`;
      case 'boarding': return `正在进入电梯 ${p.elev.id}`;
      case 'riding': return `乘坐电梯 ${p.elev.id} 中`;
      default: return `已到达 ${p.dest}F`;
    }
  }

  function updateHover() {
    let p = null;
    if (mouse.inside) {
      const node = document.elementFromPoint(mouse.x, mouse.y);   // 每帧检测，乘客移动时提示框也能跟随
      if (node && node.classList.contains('person')) p = persons.get(+node.dataset.id) || null;
    }
    if (p !== hovered) {
      if (hovered) hovered.node.classList.remove('hover');
      hovered = p;
      if (p) p.node.classList.add('hover');
      tip.classList.toggle('show', !!p);
    }
    if (!p) return;
    const key = p.id + '|' + p.status + '|' + statusText(p);
    if (key !== tipKey) {
      tipKey = key;
      tip.innerHTML = `<b>目标楼层：${p.dest}F</b><small>${statusText(p)}</small>`;
    }
    const r = p.node.getBoundingClientRect();
    tip.style.left = (r.left + r.width / 2) + 'px';
    tip.style.top = (r.top - 8) + 'px';
  }

  const setPointer = e => { mouse.x = e.clientX; mouse.y = e.clientY; mouse.inside = true; };
  let touchTimer = 0;
  main.addEventListener('pointermove', setPointer);
  main.addEventListener('pointerdown', e => {          // 触屏：点一下乘客也可查看
    setPointer(e);
    if (e.pointerType !== 'mouse') {
      clearTimeout(touchTimer);
      touchTimer = setTimeout(() => { mouse.inside = false; }, 1800);
    }
  });
  main.addEventListener('pointerleave', e => { if (e.pointerType === 'mouse') mouse.inside = false; });
  window.addEventListener('blur', () => { mouse.inside = false; });

  /* ---------- 统计与控件 ---------- */
  const stWait = $('stWait'), stRide = $('stRide'), stDone = $('stDone');
  let statsKey = '';
  function updateStats() {
    let wait = 0, ride = 0;
    for (const q of queues) wait += q.length;
    for (const p of persons.values()) if (p.status === 'boarding' || p.status === 'riding') ride++;
    const key = wait + '|' + ride + '|' + delivered;
    if (key === statsKey) return;
    statsKey = key;
    stWait.textContent = wait;
    stRide.textContent = ride;
    stDone.textContent = delivered;
  }

  let toastTimer = 0;
  function toast(msg) {
    toastEl.textContent = msg;
    toastEl.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => toastEl.classList.remove('show'), 2600);
  }

  const floorSel = $('floor'), countIn = $('count');
  for (let f = 1; f <= FLOORS; f++) floorSel.add(new Option(f + 'F', f));
  countIn.max = CAP;

  function selectFloor(f) {
    f = +f;
    floorSel.value = f;
    for (let i = 1; i <= FLOORS; i++) floorEls[i].classList.toggle('sel', i === f);
  }
  floorSel.addEventListener('change', () => selectFloor(floorSel.value));
  building.addEventListener('click', e => {
    const b = e.target.closest('.label');
    if (b) selectFloor(b.dataset.floor);
  });
  selectFloor(1);

  $('form').addEventListener('submit', e => {
    e.preventDefault();
    const n = clampInt(countIn.value, 1, CAP);
    countIn.value = n;
    const f = +floorSel.value;
    const made = spawn(f, n);
    if (made < n) toast(`${f}F 候梯区已满（最多 ${CAP} 人），本次新增 ${made} 人`);
  });
  $('minus').addEventListener('click', () => { countIn.value = clampInt(+countIn.value - 1, 1, CAP); });
  $('plus').addEventListener('click', () => { countIn.value = clampInt(+countIn.value + 1, 1, CAP); });
  countIn.addEventListener('change', () => { countIn.value = clampInt(countIn.value, 1, CAP); });

  function spawnRandom() {
    let n = 0;
    for (let f = 1; f <= FLOORS; f++) if (Math.random() < 0.6) n += spawn(f, 1 + Math.floor(Math.random() * 3));
    return n;
  }
  $('random').addEventListener('click', () => { if (!spawnRandom()) toast('候梯区都已满'); });

  function clearAll() {
    for (const p of persons.values()) p.node.remove();
    persons.clear();
    for (let f = 0; f <= FLOORS; f++) { queues[f].length = 0; nextSpawn[f] = 0; }
    for (const e of elevators) {
      e.pos = 1; e.vel = 0; e.target = 1;
      e.state = 'idle'; e.phase = ''; e.door = 0; e.timer = 0; e.passenger = null;
      showCap(e);
    }
    delivered = 0;
  }
  $('clear').addEventListener('click', clearAll);

  let speed = 1;
  $('speed').addEventListener('click', e => {
    const b = e.target.closest('button');
    if (!b) return;
    speed = +b.dataset.speed;
    for (const x of $('speed').children) x.classList.toggle('on', x === b);
  });

  /* ---------- 自适应缩放与主循环 ---------- */
  function fit() {
    const aw = main.clientWidth - 28, ah = main.clientHeight - 28;
    if (aw <= 0 || ah <= 0) return;
    const s = Math.max(0.35, Math.min(1.5, aw / W, ah / H));
    stage.style.transform = Math.abs(s - 1) < 0.001 ? '' : `scale(${s.toFixed(4)})`;
  }
  window.addEventListener('resize', fit);
  fit();

  let last = performance.now();
  function frame(now) {
    const dt = Math.min(0.05, Math.max(0, (now - last) / 1000)) * speed;
    last = now;
    simTime += dt;
    dispatch();
    for (const e of elevators) stepElevator(e, dt);
    for (const p of persons.values()) stepPerson(p, dt);
    for (const e of elevators) drawElevator(e);
    for (const p of persons.values()) place(p);
    updateHover();
    updateStats();
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);

  setTimeout(spawnRandom, 500);   // 打开页面后自动生成一批乘客用于演示，点“清空”可重置
})();
</script>
</body>
</html>
```

## 运行方式

1. 把上面的内容保存为 `elevator.html`。
2. 用 Chrome、Edge、Firefox 或 Safari 直接双击打开即可，不需要服务器和网络。

## 测试说明

| 测试项 | 操作 | 预期结果 |
|---|---|---|
| 生成乘客 | 选楼层（如 3F）、人数（如 5），点「生成乘客」 | 5 人从左侧依次走入 3F 候梯区排队，「候梯」计数增加 5 |
| 不同楼层 | 换楼层再生成几次，或点「随机生成」 | 各层独立排队，互不干扰 |
| 悬停提示 | 鼠标停在任意乘客上（包括电梯内的乘客） | 弹出提示框，第一行是「目标楼层：xF」，且 x 不等于出发楼层；乘客移动时提示框跟随 |
| 一次只载一人 | 在同一层生成 5 人并观察 | 每次只有一人走进一部电梯，其余人在原位不动；该电梯关门后，下一部到达的电梯再接走下一位 |
| 依次上梯 | 连续生成多人 | 按到达先后顺序上电梯，提示框里可看到「排队第 N 位」 |
| 随机目标楼层 | 多次生成并悬停查看 | 目标楼层随机，始终与出发楼层不同 |
| 容量上限 | 同一层生成 12 人后再生成 | 出现「候梯区已满」提示，不会超出 12 人 |
| 速度与清空 | 切换 1×/2×/4×；点「清空」 | 动画整体变速；清空后人员、电梯和计数全部复位 |

页面打开后会自动生成一批乘客用于演示。楼层数、电梯数、候梯容量和速度等参数都在脚本顶部的「可调参数」区。