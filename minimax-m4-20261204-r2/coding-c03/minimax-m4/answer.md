下面是完整的单文件实现，保存为 `index.html` 即可运行。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="color-scheme" content="light" />
<title>隐形眼镜盒 · Three.js 3D 模型</title>
<link rel="icon" href="data:," />
<style>
  :root {
    --l: #2563eb;
    --r: #ea580c;
    --ink: #1c2733;
    --muted: #56657a;
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; margin: 0; }
  body {
    overflow: hidden;
    color: var(--ink);
    font-family: system-ui, -apple-system, "Segoe UI", "PingFang SC", "Hiragino Sans GB",
      "Microsoft YaHei", "Noto Sans SC", sans-serif;
    background: radial-gradient(120% 95% at 50% 38%, #dfe7f1 0%, #c3cfdf 52%, #9fb0c7 100%);
    -webkit-user-select: none;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
  }
  #scene {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    display: block;
    touch-action: none;
    cursor: grab;
    outline: none;
  }

  .title {
    position: fixed;
    top: max(18px, env(safe-area-inset-top));
    left: max(22px, env(safe-area-inset-left));
    pointer-events: none;
  }
  .title h1 { margin: 0; font-size: 22px; font-weight: 700; letter-spacing: 0.06em; }
  .title p { margin: 6px 0 0; font-size: 13px; color: var(--muted); }

  .panel {
    position: fixed;
    left: 50%;
    bottom: max(16px, env(safe-area-inset-bottom));
    transform: translateX(-50%);
    width: max-content;
    max-width: calc(100vw - 20px);
    padding: 12px 14px 10px;
    border-radius: 18px;
    background: rgba(255, 255, 255, 0.76);
    -webkit-backdrop-filter: blur(14px) saturate(1.2);
    backdrop-filter: blur(14px) saturate(1.2);
    box-shadow: 0 12px 32px rgba(28, 45, 72, 0.16), inset 0 0 0 1px rgba(255, 255, 255, 0.75);
    text-align: center;
  }
  .row { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 8px; }
  .sep { width: 1px; height: 24px; margin: 0 2px; background: rgba(28, 39, 51, 0.14); }

  button {
    font: inherit;
    color: inherit;
    cursor: pointer;
    border: 0;
    border-radius: 12px;
    transition: transform 0.12s, background 0.2s, box-shadow 0.2s;
  }
  button:active { transform: scale(0.97); }
  button:focus-visible { outline: 2px solid #111827; outline-offset: 2px; }

  .cap-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 7px 12px 7px 7px;
    font-size: 14px;
    background: #fff;
    box-shadow: 0 1px 2px rgba(28, 45, 72, 0.12), inset 0 0 0 1px rgba(28, 39, 51, 0.08);
  }
  .badge {
    display: inline-grid;
    place-items: center;
    width: 28px;
    height: 28px;
    border-radius: 9px;
    color: #fff;
    font-size: 16px;
    font-weight: 800;
  }
  .badge.l { background: var(--l); }
  .badge.r { background: var(--r); }
  .cap-btn[data-cap="0"][aria-pressed="true"] { background: #eaf1ff; }
  .cap-btn[data-cap="1"][aria-pressed="true"] { background: #fff0e6; }

  .ghost { padding: 8px 12px; font-size: 14px; background: rgba(28, 39, 51, 0.06); }
  .ghost:hover { background: rgba(28, 39, 51, 0.12); }

  .hint { margin: 9px 2px 0; font-size: 12px; line-height: 1.5; color: var(--muted); }

  .tooltip {
    position: fixed;
    left: 0;
    top: 0;
    z-index: 5;
    padding: 6px 10px;
    border-radius: 9px;
    background: rgba(17, 24, 39, 0.88);
    color: #fff;
    font-size: 12.5px;
    white-space: nowrap;
    pointer-events: none;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);
  }

  .loading {
    position: fixed;
    inset: 0;
    z-index: 10;
    display: grid;
    place-content: center;
    justify-items: center;
    gap: 14px;
    background: rgba(223, 231, 241, 0.92);
    transition: opacity 0.45s ease, visibility 0.45s;
  }
  .loading.done { opacity: 0; visibility: hidden; pointer-events: none; }
  .spinner {
    width: 34px;
    height: 34px;
    border-radius: 50%;
    border: 3px solid rgba(37, 99, 235, 0.2);
    border-top-color: var(--l);
    animation: spin 0.9s linear infinite;
  }
  .loading.error .spinner { display: none; }
  #loadingText {
    max-width: min(520px, 86vw);
    font-size: 14px;
    line-height: 1.7;
    text-align: center;
    white-space: pre-line;
    color: var(--muted);
  }
  @keyframes spin { to { transform: rotate(360deg); } }
</style>
</head>
<body>
  <canvas id="scene" role="img"
    aria-label="隐形眼镜盒 3D 模型：左侧蓝色盒盖标有 L，右侧橙色盒盖标有 R，点击盒盖可打开或关闭"></canvas>

  <header class="title">
    <h1>隐形眼镜盒</h1>
    <p>L 左眼 · R 右眼 —— 点击盒盖即可打开或关闭</p>
  </header>

  <section class="panel" aria-label="盒盖控制">
    <div class="row">
      <button id="btnL" class="cap-btn" type="button" data-cap="0" aria-pressed="false" title="快捷键 L">
        <span class="badge l">L</span><span>左眼 · <b class="state">已关闭</b></span>
      </button>
      <button id="btnR" class="cap-btn" type="button" data-cap="1" aria-pressed="false" title="快捷键 R">
        <span class="badge r">R</span><span>右眼 · <b class="state">已关闭</b></span>
      </button>
      <span class="sep" aria-hidden="true"></span>
      <button id="btnOpenAll" class="ghost" type="button" title="快捷键 O">全部打开</button>
      <button id="btnCloseAll" class="ghost" type="button" title="快捷键 C">全部关闭</button>
    </div>
    <p class="hint">点击盒盖：打开 / 关闭　·　拖动：旋转视角　·　滚轮或双指：缩放　·　键盘：L、R、O、C</p>
  </section>

  <div id="tooltip" class="tooltip" role="status" hidden></div>

  <div id="loading" class="loading" role="status" aria-live="polite">
    <div class="spinner" aria-hidden="true"></div>
    <div id="loadingText">正在加载 Three.js…</div>
  </div>

  <noscript><p style="padding:24px">需要启用 JavaScript 才能查看 3D 模型。</p></noscript>

  <script>
  (function () {
    'use strict';

    /* =====================================================================
     * 1. 加载 Three.js（依次尝试多个 CDN，任一成功即可）
     * ===================================================================== */
    const THREE_VERSION = '0.160.0';
    const CDN_LIST = [
      'https://cdn.jsdelivr.net/npm/three@' + THREE_VERSION + '/build/three.module.js',
      'https://unpkg.com/three@' + THREE_VERSION + '/build/three.module.js',
      'https://registry.npmmirror.com/three@' + THREE_VERSION + '/files/build/three.module.js',
      'https://npm.elemecdn.com/three@' + THREE_VERSION + '/build/three.module.js',
      'https://cdnjs.cloudflare.com/ajax/libs/three.js/' + THREE_VERSION + '/three.module.js'
    ];

    const $ = (id) => document.getElementById(id);
    const loadingEl = $('loading');
    const loadingText = $('loadingText');

    function showFatal(text) {
      loadingEl.classList.add('error');
      loadingEl.classList.remove('done');
      loadingText.textContent = text;
    }

    function withTimeout(promise, ms) {
      return new Promise((resolve, reject) => {
        const timer = setTimeout(() => reject(new Error('加载超时')), ms);
        promise.then(
          (value) => { clearTimeout(timer); resolve(value); },
          (err) => { clearTimeout(timer); reject(err); }
        );
      });
    }

    function loadThree() {
      let index = 0;
      const next = () => {
        if (index >= CDN_LIST.length) return Promise.reject(new Error('所有 CDN 均不可用'));
        const url = CDN_LIST[index++];
        loadingText.textContent = '正在加载 Three.js r160（第 ' + index + '/' + CDN_LIST.length + ' 个来源）…';
        return withTimeout(import(url), 12000).catch((err) => {
          console.warn('[隐形眼镜盒] 加载失败，尝试下一个来源：', url, err && err.message);
          return next();
        });
      };
      return next();
    }

    /* =====================================================================
     * 2. 场景
     * ===================================================================== */
    function init(THREE) {
      const canvas = $('scene');
      const tooltip = $('tooltip');

      // ---- 尺寸与动画常量 ----
      const CX = 1.45;             // 左右眼中心到盒体中心的距离
      const CAP_CLOSED_Y = 0.66;   // 盒盖关闭时底部高度
      const CAP_LIFT = 0.42;       // 旋开时上升的高度
      const CAP_TURNS = 2;         // 旋开的圈数（整数圈，保证打开后标识正向）
      const CAP_REST_Z = 2.9;      // 打开后盒盖放在盒体前方的位置
      const CAP_SIDE_SHIFT = 0.3;  // 打开后盒盖略微向外偏移
      const CAP_COLORS = [0x2563eb, 0xea580c];
      const LENS_R = 0.5, LENS_SAG = 0.2;
      const reduceMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      const OPEN_DURATION = reduceMotion ? 0.3 : 1.6;

      const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
      const clamp01 = (v) => clamp(v, 0, 1);
      const easeInOutSine = (t) => 0.5 - 0.5 * Math.cos(Math.PI * t);
      const easeInCubic = (t) => t * t * t;

      // ---- 渲染器 / 场景 / 相机 ----
      const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.setClearColor(0x000000, 0);
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;

      const scene = new THREE.Scene();
      const camera = new THREE.PerspectiveCamera(32, 1, 0.5, 80);
      scene.environment = createEnvironment(renderer);

      const hemi = new THREE.HemisphereLight(0xffffff, 0xaab6c8, 0.45);
      scene.add(hemi);

      const key = new THREE.DirectionalLight(0xffffff, 1.5);
      key.position.set(-4.5, 9, 6);
      key.target.position.set(0, 0, 0.9);
      key.castShadow = true;
      key.shadow.mapSize.set(2048, 2048);
      key.shadow.camera.left = -7;
      key.shadow.camera.right = 7;
      key.shadow.camera.top = 7;
      key.shadow.camera.bottom = -7;
      key.shadow.camera.near = 1;
      key.shadow.camera.far = 30;
      key.shadow.bias = -0.0005;
      key.shadow.normalBias = 0.02;
      scene.add(key, key.target);

      const ground = new THREE.Mesh(
        new THREE.PlaneGeometry(60, 60),
        new THREE.ShadowMaterial({ opacity: 0.24 })
      );
      ground.rotation.x = -Math.PI / 2;
      ground.position.y = -0.002;
      ground.receiveShadow = true;
      scene.add(ground);

      // ---- 材质 ----
      const plastic = (color, extra) => new THREE.MeshPhysicalMaterial(Object.assign({
        color: color,
        roughness: 0.34,
        metalness: 0,
        clearcoat: 0.5,
        clearcoatRoughness: 0.22,
        envMapIntensity: 0.9
      }, extra));

      const bodyMat = plastic(0xeef2f6);
      const whiteMat = plastic(0xffffff, { roughness: 0.45, clearcoat: 0.3 });
      const liquidMat = new THREE.MeshPhysicalMaterial({
        color: 0xcfefff, transparent: true, opacity: 0.38, roughness: 0.05,
        envMapIntensity: 1.3, depthWrite: false
      });
      const meniscusMat = new THREE.MeshPhysicalMaterial({
        color: 0xf2fbff, transparent: true, opacity: 0.6, roughness: 0.08, depthWrite: false
      });
      const lensMat = new THREE.MeshPhysicalMaterial({
        color: 0x58b7ff, transparent: true, opacity: 0.55, roughness: 0.12,
        side: THREE.DoubleSide, depthWrite: false, envMapIntensity: 1.2
      });
      const lensEdgeMat = new THREE.MeshBasicMaterial({ color: 0x2b8fe6, transparent: true, opacity: 0.85 });

      // ---- 几何体 ----
      // 盒体底座：两端圆润、中间收腰的“8”字形
      function makeBaseGeometry() {
        const c = 1.45, r = 1.3, w = 0.95, a = 0.75;
        const s = new THREE.Shape();
        s.moveTo(c, -r);
        s.absarc(c, 0, r, -Math.PI / 2, Math.PI / 2, false);
        s.bezierCurveTo(c - a, r, a, w, 0, w);
        s.bezierCurveTo(-a, w, -c + a, r, -c, r);
        s.absarc(-c, 0, r, Math.PI / 2, Math.PI * 1.5, false);
        s.bezierCurveTo(-c + a, -r, -a, -w, 0, -w);
        s.bezierCurveTo(a, -w, c - a, -r, c, -r);
        const geo = new THREE.ExtrudeGeometry(s, {
          depth: 0.3, bevelEnabled: true, bevelThickness: 0.08, bevelSize: 0.08,
          bevelSegments: 5, curveSegments: 40
        });
        geo.rotateX(-Math.PI / 2);
        geo.translate(0, 0.08, 0);
        return geo;
      }

      // 镜片仓：外沿台阶 + 螺纹颈 + 仓口 + 内壁 + 仓底
      function makeCupGeometry() {
        const pts = [];
        const P = (x, y) => pts.push(new THREE.Vector2(x, y));
        P(1.18, 0.40);
        P(1.18, 0.58);
        P(1.17, 0.61);
        P(1.14, 0.635);
        P(1.08, 0.645);
        P(0.96, 0.645);
        P(0.93, 0.66);
        P(0.92, 0.68);
        P(0.92, 0.90);
        P(0.915, 0.925);
        P(0.89, 0.94);
        P(0.85, 0.94);
        P(0.83, 0.925);
        P(0.82, 0.90);
        P(0.82, 0.52);
        for (let i = 1; i <= 8; i++) {
          const a = (i / 8) * Math.PI / 2;
          P(0.5 + 0.32 * Math.cos(a), 0.52 - 0.16 * Math.sin(a));
        }
        P(0, 0.36);
        return new THREE.LatheGeometry(pts, 72);
      }

      // 颈部外螺纹
      function makeThreadGeometry() {
        const curve = new THREE.Curve();
        curve.getPoint = function (t, target) {
          const a = t * 1.6 * Math.PI * 2;
          return (target || new THREE.Vector3()).set(
            Math.cos(a) * 0.925,
            0.70 + 0.18 * t,
            Math.sin(a) * 0.925
          );
        };
        return new THREE.TubeGeometry(curve, 160, 0.028, 6, false);
      }

      // 隐形眼镜片：球冠
      function makeLensGeometry() {
        const R = (LENS_R * LENS_R + LENS_SAG * LENS_SAG) / (2 * LENS_SAG);
        const maxA = Math.asin(LENS_R / R);
        const pts = [];
        for (let i = 0; i <= 18; i++) {
          const a = (i / 18) * maxA;
          pts.push(new THREE.Vector2(R * Math.sin(a), R * (1 - Math.cos(a))));
        }
        return new THREE.LatheGeometry(pts, 48);
      }

      // 盒盖主体：带内腔的回转体
      function makeCapBodyGeometry() {
        const pts = [];
        const P = (x, y) => pts.push(new THREE.Vector2(x, y));
        P(0, 0.32);
        P(0.98, 0.32);
        P(1.0, 0.30);
        P(1.0, 0);
        P(1.08, 0);
        P(1.08, 0.36);
        for (let i = 1; i <= 6; i++) {
          const a = (i / 6) * Math.PI / 2;
          P(1.02 + 0.06 * Math.cos(a), 0.36 + 0.06 * Math.sin(a));
        }
        P(0, 0.42);
        return new THREE.LatheGeometry(pts, 72);
      }

      // 盒盖侧面的防滑棱
      function makeRibbedBand(rBase, amp, ribs, height) {
        const shape = new THREE.Shape();
        const steps = ribs * 8;
        for (let i = 0; i <= steps; i++) {
          const a = (i / steps) * Math.PI * 2;
          const r = rBase + amp * Math.pow(0.5 + 0.5 * Math.cos(a * ribs), 0.7);
          if (i === 0) shape.moveTo(Math.cos(a) * r, Math.sin(a) * r);
          else shape.lineTo(Math.cos(a) * r, Math.sin(a) * r);
        }
        const geo = new THREE.ExtrudeGeometry(shape, { depth: height, bevelEnabled: false, curveSegments: 1 });
        geo.rotateX(-Math.PI / 2);
        return geo;
      }

      // 凸起的 L / R 立体标识
      function makeLetterGeometry(kind, height, depth) {
        const s = new THREE.Shape();
        let w;
        if (kind === 'L') {
          w = 0.8;
          s.moveTo(0, 0);
          s.lineTo(0.26, 0);
          s.lineTo(0.26, 0.94);
          s.lineTo(0.8, 0.94);
          s.lineTo(0.8, 1.2);
          s.lineTo(0, 1.2);
          s.closePath();
        } else {
          w = 0.95;
          s.moveTo(0, 0);
          s.lineTo(0, 1.2);
          s.lineTo(0.52, 1.2);
          s.bezierCurveTo(1.02, 1.2, 1.02, 0.5, 0.56, 0.5);
          s.lineTo(0.5, 0.5);
          s.lineTo(0.95, 0);
          s.lineTo(0.62, 0);
          s.lineTo(0.27, 0.46);
          s.lineTo(0.25, 0.46);
          s.lineTo(0.25, 0);
          s.closePath();
          const hole = new THREE.Path();
          hole.moveTo(0.25, 0.7);
          hole.lineTo(0.25, 0.98);
          hole.lineTo(0.5, 0.98);
          hole.bezierCurveTo(0.76, 0.98, 0.76, 0.7, 0.5, 0.7);
          hole.closePath();
          s.holes.push(hole);
        }
        const geo = new THREE.ExtrudeGeometry(s, {
          depth: depth, bevelEnabled: true, bevelThickness: 0.012, bevelSize: 0.012,
          bevelSegments: 2, curveSegments: 20
        });
        const k = height / 1.2;
        geo.translate(-w / 2, -0.6, 0);
        geo.scale(k, k, 1);
        geo.rotateX(-Math.PI / 2); // 平放，标识顶部朝向盒体后方
        return geo;
      }

      // 底座上的印字
      function makeTextTexture(text) {
        const c = document.createElement('canvas');
        c.width = 1024;
        c.height = 256;
        const g = c.getContext('2d');
        g.font = '700 110px "Helvetica Neue", Helvetica, Arial, sans-serif';
        g.textBaseline = 'middle';
        g.fillStyle = '#7f8fa6';
        const chars = Array.from(text);
        const gap = 34;
        const widths = chars.map((ch) => g.measureText(ch).width);
        const total = widths.reduce((a, b) => a + b, 0) + gap * (chars.length - 1);
        let x = (c.width - total) / 2;
        chars.forEach((ch, i) => {
          g.fillText(ch, x, c.height / 2 + 6);
          x += widths[i] + gap;
        });
        const tex = new THREE.CanvasTexture(c);
        tex.colorSpace = THREE.SRGBColorSpace;
        tex.anisotropy = Math.min(8, renderer.capabilities.getMaxAnisotropy());
        return tex;
      }

      // ---- 组装盒体 ----
      const caseGroup = new THREE.Group();
      scene.add(caseGroup);

      const addMesh = (geo, mat, cast, receive) => {
        const m = new THREE.Mesh(geo, mat);
        m.castShadow = cast !== false;
        m.receiveShadow = receive !== false;
        return m;
      };

      caseGroup.add(addMesh(makeBaseGeometry(), bodyMat));

      const cupGeo = makeCupGeometry();
      const threadGeo = makeThreadGeometry();
      const liquidGeo = new THREE.CircleGeometry(0.826, 64);
      liquidGeo.rotateX(-Math.PI / 2);
      const meniscusGeo = new THREE.TorusGeometry(0.805, 0.018, 8, 72);
      meniscusGeo.rotateX(Math.PI / 2);
      const lensGeo = makeLensGeometry();
      const lensEdgeGeo = new THREE.TorusGeometry(LENS_R, 0.014, 8, 64);
      lensEdgeGeo.rotateX(Math.PI / 2);

      [-1, 1].forEach((side) => {
        const cup = addMesh(cupGeo, bodyMat);
        cup.position.x = side * CX;
        const thread = addMesh(threadGeo, bodyMat);
        thread.position.x = side * CX;

        const lens = addMesh(lensGeo, lensMat, false, false);
        lens.position.set(side * CX + 0.03, 0.385, 0.02);
        lens.rotation.set(0.05, 0, 0.08);
        lens.renderOrder = 1;
        const edge = addMesh(lensEdgeGeo, lensEdgeMat, false, false);
        edge.position.y = LENS_SAG;
        lens.add(edge);

        const liquid = addMesh(liquidGeo, liquidMat, false, false);
        liquid.position.set(side * CX, 0.8, 0);
        liquid.renderOrder = 2;
        const meniscus = addMesh(meniscusGeo, meniscusMat, false, false);
        meniscus.position.set(side * CX, 0.8, 0);
        meniscus.renderOrder = 3;

        caseGroup.add(cup, thread, lens, liquid, meniscus);
      });

      const label = addMesh(
        new THREE.PlaneGeometry(1.15, 0.2875),
        new THREE.MeshBasicMaterial({ map: makeTextTexture('LENS CASE'), transparent: true, depthWrite: false }),
        false, false
      );
      label.rotation.x = -Math.PI / 2;
      label.position.set(0, 0.464, 0.86);
      caseGroup.add(label);

      // ---- 盒盖 ----
      const capBodyGeo = makeCapBodyGeometry();
      const bandGeo = makeRibbedBand(1.08, 0.05, 40, 0.28);
      const discGeo = new THREE.CylinderGeometry(0.8, 0.82, 0.03, 64);
      const ringGeo = new THREE.TorusGeometry(0.92, 0.016, 8, 96);
      ringGeo.rotateX(Math.PI / 2);
      const letterGeos = [makeLetterGeometry('L', 1.05, 0.06), makeLetterGeometry('R', 1.05, 0.06)];

      function makeCap(index, side, key, name) {
        const color = new THREE.Color(CAP_COLORS[index]);
        const mat = plastic(color, { roughness: 0.38, emissive: color.clone(), emissiveIntensity: 0 });
        const darkMat = plastic(color.clone().multiplyScalar(0.42), { roughness: 0.45 });
        const sideMat = plastic(color.clone().multiplyScalar(0.3), { roughness: 0.5 });

        const group = new THREE.Group();
        group.add(addMesh(capBodyGeo, mat));
        const band = addMesh(bandGeo, mat);
        band.position.y = 0.05;
        const disc = addMesh(discGeo, darkMat);
        disc.position.y = 0.428;
        const ring = addMesh(ringGeo, whiteMat, false);
        ring.position.y = 0.42;
        const letter = addMesh(letterGeos[index], [whiteMat, sideMat]);
        letter.position.y = 0.445;
        group.add(band, disc, ring, letter);
        group.userData.capIndex = index;

        return { index, side, key, name, group, mat, t: 0, open: false, hover: 0 };
      }

      const caps = [makeCap(0, -1, 'L', '左眼'), makeCap(1, 1, 'R', '右眼')];

      // 盒盖位姿：先旋转上升（旋开），再沿弧线移到盒体前方放下
      function applyCapPose(cap) {
        const t = cap.t, side = cap.side, cx = side * CX;
        const T1 = 0.36;
        if (t <= T1) {
          const u = easeInOutSine(t / T1);
          cap.group.position.set(cx, CAP_CLOSED_Y + u * CAP_LIFT, 0);
          cap.group.rotation.set(0, u * CAP_TURNS * Math.PI * 2, 0);
        } else {
          const v = (t - T1) / (1 - T1);
          const h = easeInOutSine(clamp01(v / 0.7));
          const d = easeInCubic(clamp01((v - 0.35) / 0.65));
          const hop = Math.sin(Math.PI * v) * 0.22;
          const tilt = Math.sin(Math.PI * clamp01((v - 0.3) / 0.7)) * 0.26;
          cap.group.position.set(
            cx + side * CAP_SIDE_SHIFT * h,
            (CAP_CLOSED_Y + CAP_LIFT) * (1 - d) + hop,
            CAP_REST_Z * h
          );
          cap.group.rotation.set(tilt, CAP_TURNS * Math.PI * 2, 0);
        }
      }

      caps.forEach((cap) => {
        applyCapPose(cap);
        caseGroup.add(cap.group);
      });

      /* =====================================================================
       * 3. 交互
       * ===================================================================== */
      const capButtons = [$('btnL'), $('btnR')];

      function updateUI() {
        caps.forEach((cap, i) => {
          capButtons[i].setAttribute('aria-pressed', String(cap.open));
          capButtons[i].querySelector('.state').textContent = cap.open ? '已打开' : '已关闭';
        });
      }
      function setCapOpen(i, open) {
        caps[i].open = open;
        updateUI();
        invalidate();
      }
      function toggleCap(i) { setCapOpen(i, !caps[i].open); }
      function setAll(open) { caps.forEach((cap, i) => setCapOpen(i, open)); }

      capButtons.forEach((btn, i) => btn.addEventListener('click', () => toggleCap(i)));
      $('btnOpenAll').addEventListener('click', () => setAll(true));
      $('btnCloseAll').addEventListener('click', () => setAll(false));

      window.addEventListener('keydown', (e) => {
        if (e.ctrlKey || e.metaKey || e.altKey) return;
        const k = (e.key || '').toLowerCase();
        if (k === 'l') toggleCap(0);
        else if (k === 'r') toggleCap(1);
        else if (k === 'o') setAll(true);
        else if (k === 'c') setAll(false);
      });

      // ---- 拾取：返回被点中的盒盖序号，未点中返回 -1 ----
      const raycaster = new THREE.Raycaster();
      const ndc = new THREE.Vector2();
      const pickables = [caseGroup];

      function pickCap(clientX, clientY) {
        const rect = canvas.getBoundingClientRect();
        ndc.set(
          ((clientX - rect.left) / rect.width) * 2 - 1,
          -((clientY - rect.top) / rect.height) * 2 + 1
        );
        raycaster.setFromCamera(ndc, camera);
        const hits = raycaster.intersectObjects(pickables, true);
        if (!hits.length) return -1;
        let obj = hits[0].object;
        while (obj) {
          if (obj.userData && obj.userData.capIndex !== undefined) return obj.userData.capIndex;
          obj = obj.parent;
        }
        return -1;
      }

      // ---- 悬停高亮与提示 ----
      let hovered = -1;
      function setHovered(i, x, y) {
        if (i !== hovered) {
          hovered = i;
          canvas.style.cursor = i >= 0 ? 'pointer' : 'grab';
          if (i < 0) tooltip.hidden = true;
        }
        if (i >= 0 && x !== undefined) {
          const cap = caps[i];
          tooltip.textContent = cap.key + ' · ' + cap.name + '盒盖 — 点击' + (cap.open ? '关闭' : '打开');
          tooltip.hidden = false;
          const tx = clamp(x + 16, 8, window.innerWidth - tooltip.offsetWidth - 8);
          const ty = clamp(y + 18, 8, window.innerHeight - tooltip.offsetHeight - 8);
          tooltip.style.transform = 'translate(' + tx + 'px,' + ty + 'px)';
        }
      }

      // ---- 视角控制（拖动旋转、滚轮/双指缩放、点击盒盖）----
      const PHI_MIN = 0.12, PHI_MAX = 1.45;
      const ZOOM_MIN = 0.45, ZOOM_MAX = 2.2;
      const view = { theta: 0.32, phi: 0.8, zoom: 1, focus: 0.75 };
      const goal = { theta: 0.32, phi: 0.8, zoom: 1, focus: 0.75 };
      const targetY = 0.35;
      let fitRadius = 10.5;

      const pointers = new Map();
      let press = null;
      let pinch = 0;
      const pinchDistance = () => {
        const p = Array.from(pointers.values());
        return p.length < 2 ? 0 : Math.hypot(p[0].x - p[1].x, p[0].y - p[1].y);
      };

      canvas.addEventListener('pointerdown', (e) => {
        if (e.pointerType === 'mouse' && e.button !== 0) return;
        try { canvas.setPointerCapture(e.pointerId); } catch (_) {}
        pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
        if (pointers.size === 1) {
          press = { x: e.clientX, y: e.clientY, moved: false, multi: false };
        } else {
          if (press) press.multi = true;
          pinch = pinchDistance();
        }
        setHovered(-1);
        canvas.style.cursor = 'grabbing';
      });

      canvas.addEventListener('pointermove', (e) => {
        const p = pointers.get(e.pointerId);
        if (!p) {
          if (e.pointerType === 'mouse') setHovered(pickCap(e.clientX, e.clientY), e.clientX, e.clientY);
          return;
        }
        const dx = e.clientX - p.x, dy = e.clientY - p.y;
        p.x = e.clientX;
        p.y = e.clientY;
        if (pointers.size === 1) {
          if (press && !press.moved && Math.hypot(e.clientX - press.x, e.clientY - press.y) > 5) press.moved = true;
          if (press && press.moved) {
            goal.theta -= dx * 0.006;
            goal.phi = clamp(goal.phi - dy * 0.006, PHI_MIN, PHI_MAX);
          }
        } else if (pointers.size === 2) {
          const d = pinchDistance();
          if (pinch > 0 && d > 0) goal.zoom = clamp(goal.zoom * pinch / d, ZOOM_MIN, ZOOM_MAX);
          pinch = d;
        }
      });

      function releasePointer(e) {
        if (!pointers.has(e.pointerId)) return;
        pointers.delete(e.pointerId);
        if (pointers.size > 0) {
          pinch = pinchDistance();
          return;
        }
        const wasClick = press && !press.moved && !press.multi && e.type === 'pointerup';
        press = null;
        pinch = 0;
        canvas.style.cursor = 'grab';
        if (wasClick) {
          const i = pickCap(e.clientX, e.clientY);
          if (i >= 0) toggleCap(i);
        }
        if (e.pointerType !== 'mouse') setHovered(-1);
      }
      canvas.addEventListener('pointerup', releasePointer);
      canvas.addEventListener('pointercancel', releasePointer);
      canvas.addEventListener('pointerleave', (e) => {
        if (!pointers.has(e.pointerId)) setHovered(-1);
      });

      canvas.addEventListener('wheel', (e) => {
        e.preventDefault();
        const dy = e.deltaMode === 1 ? e.deltaY * 16 : e.deltaMode === 2 ? e.deltaY * 400 : e.deltaY;
        goal.zoom = clamp(goal.zoom * Math.exp(dy * 0.0012), ZOOM_MIN, ZOOM_MAX);
      }, { passive: false });

      /* =====================================================================
       * 4. 相机、自适应与渲染循环（按需渲染）
       * ===================================================================== */
      function updateCamera() {
        const r = fitRadius * view.zoom;
        const sinPhi = Math.sin(view.phi);
        camera.position.set(
          r * sinPhi * Math.sin(view.theta),
          targetY + r * Math.cos(view.phi),
          view.focus + r * sinPhi * Math.cos(view.theta)
        );
        camera.lookAt(0, targetY, view.focus);
      }

      function resize() {
        const w = Math.max(1, window.innerWidth), h = Math.max(1, window.innerHeight);
        renderer.setSize(w, h, false);
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
        const tanHalf = Math.tan(THREE.MathUtils.degToRad(camera.fov / 2));
        fitRadius = Math.max(10.5, 3.6 / (tanHalf * camera.aspect));
        updateCamera();
        invalidate();
      }
      window.addEventListener('resize', resize);

      let dirtyFrames = 4;
      let firstFrame = true;
      let lastTime = performance.now();
      function invalidate(n) { dirtyFrames = Math.max(dirtyFrames, n || 3); }

      function animate(now) {
        requestAnimationFrame(animate);
        const dt = clamp((now - lastTime) / 1000, 0, 0.05);
        lastTime = now;
        let moving = false;

        for (const cap of caps) {
          const goalT = cap.open ? 1 : 0;
          if (cap.t !== goalT) {
            const step = dt / OPEN_DURATION;
            cap.t = goalT > cap.t ? Math.min(goalT, cap.t + step) : Math.max(goalT, cap.t - step);
            applyCapPose(cap);
            moving = true;
          }
          const goalHover = hovered === cap.index ? 1 : 0;
          if (cap.hover !== goalHover) {
            cap.hover += (goalHover - cap.hover) * (1 - Math.exp(-dt * 16));
            if (Math.abs(goalHover - cap.hover) < 0.004) cap.hover = goalHover;
            cap.mat.emissiveIntensity = cap.hover * 0.3;
            moving = true;
          }
        }

        // 盒盖打开后，视线焦点平滑前移，保证打开的盒盖也在画面内
        goal.focus = 0.75 + 0.75 * (caps[0].t + caps[1].t) / 2;
        const k = 1 - Math.exp(-dt * 12);
        for (const key of ['theta', 'phi', 'zoom', 'focus']) {
          const d = goal[key] - view[key];
          if (d !== 0) {
            view[key] = Math.abs(d) < 1e-4 ? goal[key] : view[key] + d * k;
            moving = true;
          }
        }
        if (moving) {
          updateCamera();
          invalidate(2);
        }

        if (dirtyFrames > 0) {
          renderer.render(scene, camera);
          dirtyFrames--;
          if (firstFrame) {
            firstFrame = false;
            loadingEl.classList.add('done');
          }
        }
      }

      // 用简单的“摄影棚”生成环境贴图，让塑料表面有柔和反光
      function createEnvironment(renderer) {
        const envScene = new THREE.Scene();
        envScene.add(new THREE.Mesh(
          new THREE.BoxGeometry(30, 30, 30),
          new THREE.MeshBasicMaterial({ color: new THREE.Color(0.1, 0.1, 0.11), side: THREE.BackSide })
        ));
        const addPanel = (w, h, intensity, x, y, z, tint) => {
          const mat = new THREE.MeshBasicMaterial({ side: THREE.DoubleSide });
          mat.color.setRGB(tint[0] * intensity, tint[1] * intensity, tint[2] * intensity);
          const mesh = new THREE.Mesh(new THREE.PlaneGeometry(w, h), mat);
          mesh.position.set(x, y, z);
          mesh.lookAt(0, 0, 0);
          envScene.add(mesh);
        };
        addPanel(6, 6, 1.8, 0, 10, 0, [1, 1, 1]);
        addPanel(6, 9, 2.0, -11, 4, 5, [1, 0.98, 0.95]);
        addPanel(6, 9, 1.8, 11, 3, -3, [0.9, 0.95, 1]);
        addPanel(14, 4, 1.4, 0, 2, 12, [1, 1, 1]);
        addPanel(16, 8, 0.6, 0, 7, -11, [1, 1, 1]);
        const pmrem = new THREE.PMREMGenerator(renderer);
        const rt = pmrem.fromScene(envScene, 0.035);
        pmrem.dispose();
        envScene.traverse((o) => {
          if (o.isMesh) { o.geometry.dispose(); o.material.dispose(); }
        });
        return rt.texture;
      }

      // 调试 / 自动化测试接口
      const toIndex = (k) => (k === 'L' || k === 'l' || k === 0 || k === 'left') ? 0
        : (k === 'R' || k === 'r' || k === 1 || k === 'right') ? 1 : -1;
      window.lensCase = {
        toggle: (k) => { const i = toIndex(k); if (i >= 0) toggleCap(i); },
        open: (k) => { const i = toIndex(k); if (i >= 0) setCapOpen(i, true); },
        close: (k) => { const i = toIndex(k); if (i >= 0) setCapOpen(i, false); },
        openAll: () => setAll(true),
        closeAll: () => setAll(false),
        getState: () => ({
          L: { open: caps[0].open, progress: +caps[0].t.toFixed(3) },
          R: { open: caps[1].open, progress: +caps[1].t.toFixed(3) }
        })
      };

      updateUI();
      resize();
      requestAnimationFrame(animate);
    }

    loadThree()
      .then((THREE) => {
        try {
          init(THREE);
        } catch (err) {
          console.error(err);
          showFatal('3D 场景初始化失败：' + (err && err.message ? err.message : err) + '\n请确认浏览器已启用 WebGL。');
        }
      })
      .catch((err) => {
        console.error(err);
        showFatal('无法加载 Three.js（已尝试 ' + CDN_LIST.length + ' 个 CDN）。\n请检查网络连接后刷新页面。');
      });
  })();
  </script>
</body>
</html>
```

## 运行方式

1. 将上面的内容保存为 `index.html`。
2. 用 Chrome、Edge、Firefox 或 Safari 直接双击打开即可。需要联网加载 Three.js，页面会自动在多个 CDN 之间切换。
3. 如果浏览器限制本地文件，可在该文件所在目录运行 `python3 -m http.server 8000`，然后访问 `http://localhost:8000/index.html`。

## 测试说明

- **模型与标识**：页面加载后显示白色盒体，左侧蓝色盒盖带凸起的白色 `L`，右侧橙色盒盖带凸起的白色 `R`。
- **点击打开**：点击任一盒盖，它会先旋转升起，再移到盒体前方放下，露出镜片仓、护理液和镜片。再次点击盒盖会原路旋回。
- **其他控制**：底部按钮可单独或全部开关盒盖。键盘 `L`、`R` 切换对应盒盖，`O` 全部打开，`C` 全部关闭。
- **视角**：拖动旋转，滚轮或双指缩放。拖动不会误触发盒盖。
- **状态检查**：在控制台执行 `lensCase.getState()`，可查看 `L`、`R` 的 `open` 状态和 `progress`（0 为关闭，1 为完全打开）。
- **自适应**：改变窗口大小或旋转手机后，模型应始终完整显示在画面内。