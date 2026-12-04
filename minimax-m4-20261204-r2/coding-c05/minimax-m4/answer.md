下面交付一个**零依赖、单文件、可离线运行**的 3D 双时区腕表。直接保存为 `watch3d.html` 用浏览器打开即可。

> 说明：当前对话环境没有浏览器，我无法在这里实际运行它，因此没有“已实测”的结论。为此我在文件里内置了自检（`?selftest=1`），可以一键验证渲染、时区换算、指针角度和日期翻转。

## 文件：`watch3d.html`

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>3D 双时区腕表</title>
<style>
:root{--bg:#0a0c11;--panel:rgba(16,20,28,.76);--line:rgba(255,255,255,.09);--txt:#e9edf3;--muted:#8e9bb0;--acc:#5b9dff;--red:#ff5a52}
*{box-sizing:border-box}
html,body{margin:0;height:100%;background:var(--bg);color:var(--txt);overflow:hidden;
  font:14px/1.45 system-ui,-apple-system,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei","Noto Sans CJK SC",sans-serif;
  -webkit-user-select:none;user-select:none;-webkit-tap-highlight-color:transparent}
#gl{position:fixed;left:0;top:0;width:100%;height:100%;display:block;touch-action:none;cursor:grab;outline:none}
#gl.drag{cursor:grabbing}
#panel{position:fixed;left:14px;top:14px;bottom:14px;width:318px;padding:16px;display:flex;flex-direction:column;gap:10px;
  background:var(--panel);border:1px solid var(--line);border-radius:16px;-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px);
  overflow:auto;box-shadow:0 10px 40px rgba(0,0,0,.35)}
#panel h1{margin:0;font-size:18px;letter-spacing:.5px}
#panel header p{margin:2px 0 0;color:var(--muted);font-size:12px}
.card{background:rgba(255,255,255,.035);border:1px solid var(--line);border-radius:12px;padding:10px 12px}
.tag{display:flex;align-items:center;gap:8px;font-weight:600;font-size:13px}
.tag small{margin-left:auto;color:var(--muted);font-weight:400;font-size:11px}
.dot{width:8px;height:8px;border-radius:50%;display:inline-block}
.dot.a{background:#cfd6e2}.dot.b{background:var(--red)}
select{width:100%;margin:8px 0 6px;padding:7px 9px;border-radius:8px;border:1px solid var(--line);background:rgba(0,0,0,.35);color:var(--txt);font:inherit;outline:none}
select option{background:#141923;color:#e9edf3}
.time{font-size:30px;font-weight:650;letter-spacing:.5px;font-variant-numeric:tabular-nums;line-height:1.15;display:flex;align-items:baseline;gap:8px}
.time em{font-style:normal;font-size:12px;font-weight:500;color:var(--acc);background:rgba(91,157,255,.12);padding:2px 6px;border-radius:6px}
.date{color:var(--muted);font-size:12.5px;font-variant-numeric:tabular-nums}
.legend{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;text-align:center;font-size:12px;color:var(--muted)}
.legend b{display:block;color:var(--txt);font-weight:600}
.row{display:flex;align-items:center;gap:8px;margin:4px 0}
.row>span{color:var(--muted);font-size:12px;white-space:nowrap}
.seg{display:flex;flex:1;background:rgba(0,0,0,.35);border:1px solid var(--line);border-radius:8px;overflow:hidden}
.seg button{flex:1;border:0;background:none;color:var(--muted);padding:6px 0;font:inherit;font-size:12px;cursor:pointer}
.seg button.on{background:var(--acc);color:#06101f;font-weight:600}
.btns{flex-wrap:wrap}
.btns button{flex:1 1 30%;white-space:nowrap;border:1px solid var(--line);background:rgba(255,255,255,.05);color:var(--txt);border-radius:8px;padding:7px 6px;font:inherit;font-size:12px;cursor:pointer}
.btns button:hover{background:rgba(255,255,255,.1)}
.btns button.on{border-color:var(--acc);color:var(--acc)}
footer{color:var(--muted);font-size:11.5px;text-align:center;margin-top:auto}
#ff{position:fixed;top:14px;left:calc(50% + 170px);transform:translateX(-50%);display:flex;align-items:center;gap:10px;
  background:rgba(255,170,40,.14);border:1px solid rgba(255,170,40,.5);color:#ffd58a;padding:7px 12px;border-radius:999px;font-size:12.5px;white-space:nowrap}
#ff button{border:0;background:#ffaa28;color:#1b1200;border-radius:999px;padding:4px 10px;font:inherit;font-size:12px;cursor:pointer;font-weight:600}
.hidden{display:none!important}
#st{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);width:min(560px,92vw);max-height:84vh;overflow:auto;z-index:8;
  background:rgba(14,18,26,.96);border:1px solid var(--line);border-radius:14px;padding:18px 20px;box-shadow:0 20px 60px rgba(0,0,0,.6)}
#st h2{margin:0 0 10px;font-size:16px}
#st .it{display:flex;gap:8px;padding:5px 0;border-bottom:1px solid rgba(255,255,255,.06);font-size:13px}
#st .it b{flex:none;width:18px}
#st .it.ok b{color:#4ade80}#st .it.ng b{color:#ff6b6b}
#st .it small{margin-left:auto;color:var(--muted);text-align:right;padding-left:10px}
#st button{margin-top:12px;border:1px solid var(--line);background:rgba(255,255,255,.06);color:var(--txt);border-radius:8px;padding:6px 16px;font:inherit;cursor:pointer}
#err{position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);max-width:82vw;z-index:9;display:none;white-space:pre-wrap;
  background:#2a1215;border:1px solid #a33;color:#ffd9d9;padding:16px 20px;border-radius:12px;font-size:13px}
@media (max-width:820px){
  #panel{left:8px;right:8px;top:auto;bottom:8px;width:auto;max-height:46vh;padding:12px;gap:8px}
  #panel header p,footer{display:none}
  .time{font-size:24px}
  #ff{left:50%;top:8px}
}
</style>
</head>
<body>
<canvas id="gl"></canvas>

<div id="ff" class="hidden"><span id="ffText"></span><button id="ffBack">回到当前时间</button></div>

<aside id="panel">
  <header>
    <h1>3D 双时区腕表</h1>
    <p>按系统当前时间运行 · WebGL2 实时渲染 · 无外部依赖</p>
  </header>
  <section class="card">
    <div class="tag"><i class="dot a"></i>主时区<small>时针 · 分针 · 秒针</small></div>
    <select id="tz1"></select>
    <div class="time"><span id="t1">--:--:--</span><em id="o1"></em></div>
    <div class="date" id="d1">----</div>
  </section>
  <section class="card">
    <div class="tag"><i class="dot b"></i>第二时区<small>红色 GMT 指针 · 6 点位小表盘</small></div>
    <select id="tz2"></select>
    <div class="time"><span id="t2">--:--:--</span><em id="o2"></em></div>
    <div class="date" id="d2">----</div>
  </section>
  <section class="card legend">
    <div><b>12 点位</b>星期</div><div><b>3 点位</b>日期</div><div><b>9 点位</b>月份</div>
  </section>
  <section class="card">
    <div class="row"><span>时间流速</span>
      <div class="seg" id="speed">
        <button data-speed="1" class="on">实时</button>
        <button data-speed="60">60×</button>
        <button data-speed="3600">3600×</button>
        <button data-speed="86400">86400×</button>
      </div>
    </div>
    <div class="row btns">
      <button id="bSway">自动摆动：开</button>
      <button id="bNight">夜光：关</button>
      <button id="bReset">重置视角</button>
    </div>
    <div class="row btns">
      <button id="bLang">表盘语言：中文</button>
      <button id="bTest">运行自检</button>
    </div>
  </section>
  <footer>拖动旋转 · 滚轮/双指缩放 · 双击复位 · <span id="fps">-- FPS</span></footer>
</aside>

<div id="st" class="hidden"></div>
<div id="err"></div>

<script>
(() => {
'use strict';
const $ = id => document.getElementById(id);
const qs = new URLSearchParams(location.search);
const DEG = Math.PI / 180;
const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
const smooth = (a, b, x) => { const t = clamp((x - a) / (b - a), 0, 1); return t * t * (3 - 2 * t); };
const pad2 = n => (n < 10 ? '0' : '') + n;

function showError(msg){ const e = $('err'); e.textContent = msg; e.style.display = 'block'; }
window.addEventListener('error', e => showError('脚本错误：' + (e.message || (e.error && e.error.message) || e.error)));
window.addEventListener('unhandledrejection', e => showError('脚本错误：' + ((e.reason && e.reason.message) || e.reason)));

/* ===================== WebGL2 初始化 ===================== */
const canvas = $('gl');
const gl = canvas.getContext('webgl2', { antialias: true, alpha: false, depth: true, stencil: false, powerPreference: 'high-performance' });
if (!gl){ showError('当前浏览器不支持 WebGL2，无法渲染 3D 腕表。\n请使用最新版 Chrome / Edge / Firefox / Safari。'); return; }
const anisoExt = gl.getExtension('EXT_texture_filter_anisotropic');
const MAX_ANISO = anisoExt ? Math.min(8, gl.getParameter(anisoExt.MAX_TEXTURE_MAX_ANISOTROPY_EXT)) : 0;

function compile(type, src, label){
  const s = gl.createShader(type);
  gl.shaderSource(s, src); gl.compileShader(s);
  if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) throw new Error('着色器编译失败 [' + label + ']：\n' + gl.getShaderInfoLog(s));
  return s;
}
function makeProgram(name, vs, fs){
  const p = gl.createProgram();
  gl.attachShader(p, compile(gl.VERTEX_SHADER, vs, name + '.vs'));
  gl.attachShader(p, compile(gl.FRAGMENT_SHADER, fs, name + '.fs'));
  gl.linkProgram(p);
  if (!gl.getProgramParameter(p, gl.LINK_STATUS)) throw new Error('着色器链接失败 [' + name + ']：' + gl.getProgramInfoLog(p));
  const u = {};
  const n = gl.getProgramParameter(p, gl.ACTIVE_UNIFORMS);
  for (let i = 0; i < n; i++){ const info = gl.getActiveUniform(p, i); u[info.name.replace(/\[0\]$/, '')] = gl.getUniformLocation(p, info.name); }
  return { p, u, name };
}

/* ===================== 着色器 ===================== */
const GLSL_COMMON = `
const float PI = 3.14159265359;
float hash21(vec2 p){ p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); }
float vnoise(vec2 p){
  vec2 i = floor(p), f = fract(p);
  f = f * f * (3.0 - 2.0 * f);
  float a = hash21(i), b = hash21(i + vec2(1.0, 0.0)), c = hash21(i + vec2(0.0, 1.0)), d = hash21(i + vec2(1.0, 1.0));
  return mix(mix(a, b, f.x), mix(c, d, f.x), f.y);
}
float fbm(vec2 p){
  float s = 0.0, a = 0.5;
  for (int i = 0; i < 4; i++){ s += a * vnoise(p); p = p * 2.03 + vec2(17.0, 9.0); a *= 0.5; }
  return s;
}
float softbox(vec3 d, vec3 c, vec3 u, vec3 v, vec2 hs, float soft){
  float dc = dot(d, c);
  vec2 p = vec2(dot(d, u), dot(d, v)) / max(dc, 1e-3);
  vec2 q = vec2(1.0) - smoothstep(hs - soft, hs + soft, abs(p));
  return q.x * q.y * step(0.0, dc);
}
// 程序化“摄影棚”环境：用于金属反射
vec3 envMap(vec3 d, float blur){
  float y = d.y;
  vec3 col = mix(vec3(0.035, 0.037, 0.045), vec3(0.30, 0.31, 0.34), smoothstep(-0.9, 0.25, y));
  col = mix(col, vec3(0.62, 0.64, 0.69), smoothstep(0.15, 1.0, y));
  col += vec3(0.22, 0.23, 0.25) * smoothstep(0.1, 1.0, d.z);
  float soft = 0.05 + blur * 0.55;
  vec3 c1 = normalize(vec3(-0.50, 0.70, 0.55));
  vec3 u1 = normalize(cross(vec3(0.0, 1.0, 0.0), c1));
  vec3 v1 = cross(c1, u1);
  col += vec3(1.0, 0.97, 0.93) * 5.0 * softbox(d, c1, u1, v1, vec2(0.50, 0.30), soft) * (1.0 - 0.3 * blur);
  vec3 c2 = normalize(vec3(0.88, 0.10, 0.32));
  vec3 u2 = normalize(cross(vec3(0.0, 1.0, 0.0), c2));
  vec3 v2 = cross(c2, u2);
  col += vec3(0.80, 0.90, 1.0) * 3.2 * softbox(d, c2, u2, v2, vec2(0.10, 0.75), soft) * (1.0 - 0.3 * blur);
  vec3 c3 = normalize(vec3(0.25, 0.55, -0.80));
  vec3 u3 = normalize(cross(vec3(0.0, 1.0, 0.0), c3));
  vec3 v3 = cross(c3, u3);
  col += vec3(1.0, 0.98, 0.95) * 3.0 * softbox(d, c3, u3, v3, vec2(0.55, 0.35), soft) * (1.0 - 0.3 * blur);
  return col;
}
vec3 toneMap(vec3 c){
  c = (c * (2.51 * c + 0.03)) / (c * (2.43 * c + 0.59) + 0.14);
  return pow(clamp(c, 0.0, 1.0), vec3(1.0 / 2.2));
}
`;

const VS_MAIN = `#version 300 es
layout(location=0) in vec3 aPos;
layout(location=1) in vec3 aNormal;
layout(location=2) in vec2 aUV;
layout(location=3) in vec3 aTangent;
uniform mat4 uModel; uniform mat4 uViewProj; uniform mat4 uLightVP; uniform mat3 uNormalMat;
out vec3 vWorld; out vec3 vNormal; out vec3 vTangent; out vec3 vLocal; out vec2 vUV; out vec4 vShadowPos;
void main(){
  vec4 w = uModel * vec4(aPos, 1.0);
  vWorld = w.xyz; vLocal = aPos;
  vec3 n = uNormalMat * aNormal;
  vNormal = n;
  vTangent = mat3(uModel) * aTangent;
  vUV = aUV;
  vShadowPos = uLightVP * vec4(w.xyz + normalize(n) * 0.05, 1.0);
  gl_Position = uViewProj * w;
}`;

const FS_MAIN = `#version 300 es
precision highp float;
precision highp sampler2DShadow;
in vec3 vWorld; in vec3 vNormal; in vec3 vTangent; in vec3 vLocal; in vec2 vUV; in vec4 vShadowPos;
uniform vec3 uCamPos; uniform vec3 uLightDir; uniform vec3 uColor; uniform vec4 uParams;
uniform int uMat; uniform float uUseTex; uniform float uNight; uniform float uShadowTexel;
uniform sampler2D uTex; uniform sampler2DShadow uShadow;
out vec4 fragColor;
${GLSL_COMMON}
const vec3 KEY = vec3(1.0, 0.97, 0.92) * 2.4;
const vec2 PCF[9] = vec2[9](vec2(-1.0,-1.0), vec2(0.0,-1.0), vec2(1.0,-1.0), vec2(-1.0,0.0), vec2(0.0,0.0), vec2(1.0,0.0), vec2(-1.0,1.0), vec2(0.0,1.0), vec2(1.0,1.0));

float shadowTerm(){
  vec3 p = vShadowPos.xyz * 0.5 + 0.5;
  if (p.x <= 0.0 || p.x >= 1.0 || p.y <= 0.0 || p.y >= 1.0 || p.z >= 1.0 || p.z <= 0.0) return 1.0;
  float z = p.z - 0.0012;
  float s = 0.0;
  for (int i = 0; i < 9; i++) s += texture(uShadow, vec3(p.xy + PCF[i] * uShadowTexel * 1.3, z));
  return s / 9.0;
}
float D_GGX(float NoH, float a){ float a2 = a * a; float d = NoH * NoH * (a2 - 1.0) + 1.0; return a2 / (PI * d * d); }
float V_Smith(float NoV, float NoL, float a){
  float a2 = a * a;
  float gv = NoL * sqrt(NoV * NoV * (1.0 - a2) + a2);
  float gw = NoV * sqrt(NoL * NoL * (1.0 - a2) + a2);
  return 0.5 / max(gv + gw, 1e-5);
}
vec3 F_Schlick(vec3 F0, float VoH){ float f = pow(1.0 - VoH, 5.0); return F0 + (1.0 - F0) * f; }
vec3 envBRDF(vec3 F0, float rough, float NoV){
  const vec4 c0 = vec4(-1.0, -0.0275, -0.572, 0.022);
  const vec4 c1 = vec4(1.0, 0.0425, 1.04, -0.04);
  vec4 r = rough * c0 + c1;
  float a004 = min(r.x * r.x, exp2(-9.28 * NoV)) * r.x + r.y;
  vec2 AB = vec2(-1.04, 1.04) * a004 + r.zw;
  return F0 * AB.x + AB.y;
}

void main(){
  vec3 N = normalize(vNormal);
  if (!gl_FrontFacing) N = -N;
  vec3 V = normalize(uCamPos - vWorld);
  vec3 T = vTangent - N * dot(N, vTangent);
  float tl = length(T);
  T = tl > 1e-4 ? T / tl : normalize(cross(N, vec3(0.31, 0.52, 0.79)));
  vec3 B = cross(N, T);
  vec3 L = uLightDir;
  float dim = 1.0 - 0.94 * uNight;
  vec3 lightCol = KEY * dim;
  vec3 col;
  float alpha = 1.0;
  vec3 base = uColor;
  float rough = uParams.x, metal = uParams.y;

  if (uMat == 2) {            // 皮革表带：颗粒 + 缝线 + 孔
    vec2 p = vec2(vUV.x * 20.0, vUV.y);
    float top = step(0.0, vUV.x) * step(vUV.x, 1.0);
    float g0 = fbm(p * 4.0);
    float gx = fbm((p + vec2(0.06, 0.0)) * 4.0) - g0;
    float gy = fbm((p + vec2(0.0, 0.06)) * 4.0) - g0;
    float sx = abs(abs(p.x) - 8.2);
    float along = mod(p.y, 3.4) - 1.7;
    float sd = length(vec2(sx, max(abs(along) - 1.0, 0.0)));
    float stitch = (1.0 - smoothstep(0.24, 0.34, sd)) * top;
    float groove = (1.0 - smoothstep(0.35, 0.75, sx)) * top;
    base *= (0.78 + 0.5 * fbm(p * 0.9 + 3.1)) * (0.86 + 0.28 * g0);
    base *= 1.0 - 0.30 * groove;
    base = mix(base, base * 0.42, smoothstep(9.15, 9.95, abs(p.x)));
    base = mix(base, vec3(0.78, 0.72, 0.60), stitch);
    if (uParams.z > 0.5) {
      float hv = p.y - (uParams.w - 24.0);
      vec2 hq = vec2(p.x, mod(hv, 6.0) - 0.8);
      float hole = (1.0 - smoothstep(0.7, 0.92, length(hq))) * step(0.0, hv) * step(hv, 19.0) * top;
      base = mix(base, vec3(0.012), hole);
    }
    N = normalize(N - (B * gx + T * gy) * 2.4);
  }

  float NoV = clamp(dot(N, V), 1e-3, 1.0);
  float NoL = max(dot(N, L), 0.0);
  vec3 H = normalize(L + V);
  float NoH = max(dot(N, H), 0.0);
  float VoH = max(dot(V, H), 0.0);
  vec3 R = reflect(-V, N);
  float sh = shadowTerm();
  vec3 amb = (mix(vec3(0.10, 0.10, 0.12), vec3(0.46, 0.48, 0.52), N.y * 0.5 + 0.5) + 0.22 * max(N.z, 0.0)) * dim;

  if (uMat == 1) {            // 太阳纹表盘
    vec3 tex = pow(texture(uTex, vUV).rgb, vec3(2.2));
    vec2 dir = vLocal.xy / max(length(vLocal.xy), 1e-4);
    float streak = 0.72 + 0.56 * vnoise(dir * 90.0);
    vec2 hp = H.xy - N.xy * dot(H, N);
    float t1 = dot(dir, hp) / max(length(hp), 1e-4);
    float s1 = pow(max(1.0 - t1 * t1, 0.0), 60.0);
    vec2 rp = R.xy - N.xy * dot(R, N);
    float t2 = dot(dir, rp) / max(length(rp), 1e-4);
    float s2 = pow(max(1.0 - t2 * t2, 0.0), 30.0);
    float sheen = (s1 * 1.5 * sh + s2 * 0.5) * streak;
    col = tex * (amb + NoL * sh * lightCol);
    col += (tex * 2.2 + 0.035) * sheen * vec3(0.80, 0.90, 1.0) * dim;
    float F = 0.04 + 0.96 * pow(1.0 - NoV, 5.0);
    col += envMap(R, 0.05) * F * 0.6 * dim;
  } else if (uMat == 2) {
    vec3 F0 = vec3(0.04);
    float a = rough * rough;
    vec3 spec = D_GGX(NoH, a) * V_Smith(NoV, max(NoL, 1e-3), a) * F_Schlick(F0, VoH) * NoL * sh * lightCol;
    col = base * (amb + NoL * sh * lightCol) + spec + envMap(R, 0.5) * envBRDF(F0, rough, NoV) * dim;
  } else {
    if (uMat == 7) {          // 贴花：1 = 彩色纹理，2 = 透明度蒙版
      vec4 t = texture(uTex, vUV);
      if (uUseTex > 1.5) alpha = t.a;
      else base *= pow(t.rgb, vec3(2.2));
      rough = 0.55; metal = 0.0;
    } else if (uUseTex > 0.5) {
      base *= pow(texture(uTex, vUV).rgb, vec3(2.2));
    }
    if (uMat == 4) rough = 0.07;
    vec3 F0 = mix(vec3(0.04), base, metal);
    vec3 diff = base * (1.0 - metal);
    float a = max(rough * rough, 0.003);
    vec3 env; float D;
    if (uMat == 5) {          // 拉丝金属：沿垂直于纹理方向多次采样环境
      float at = 0.20, ab = max(rough, 0.3);
      float ToH = dot(T, H), BoH = dot(B, H);
      float a2 = at * ab;
      vec3 v3 = vec3(ab * ToH, at * BoH, a2 * NoH);
      float w2 = a2 / max(dot(v3, v3), 1e-7);
      D = a2 * w2 * w2 / PI;
      env = vec3(0.0);
      for (int i = 0; i < 7; i++){ float o = (float(i) - 3.0) / 3.0; env += envMap(normalize(R + B * o * 0.28), 0.10); }
      env /= 7.0;
      a = 0.25;
    } else {
      D = D_GGX(NoH, a);
      env = envMap(R, rough * 0.6);
    }
    vec3 spec = D * V_Smith(NoV, max(NoL, 1e-3), a) * F_Schlick(F0, VoH) * NoL * sh * lightCol;
    col = diff * (amb + NoL * sh * lightCol) + spec + env * envBRDF(F0, rough, NoV) * dim;
    if (uMat == 3) col += base * uParams.w * mix(0.06, 2.6, uNight) * vec3(0.42, 1.0, 0.76);   // 夜光
  }
  col = toneMap(col);
  col += (hash21(gl_FragCoord.xy + 0.37) - 0.5) / 255.0;
  fragColor = vec4(col, alpha);
}`;

const VS_DEPTH = `#version 300 es
layout(location=0) in vec3 aPos;
uniform mat4 uModel; uniform mat4 uLightVP;
void main(){ gl_Position = uLightVP * uModel * vec4(aPos, 1.0); }`;
const FS_DEPTH = `#version 300 es
precision mediump float;
void main(){}`;

const VS_GLASS = `#version 300 es
layout(location=0) in vec3 aPos;
layout(location=1) in vec3 aNormal;
uniform mat4 uModel; uniform mat4 uViewProj; uniform mat3 uNormalMat;
out vec3 vWorld; out vec3 vNormal;
void main(){
  vec4 w = uModel * vec4(aPos, 1.0);
  vWorld = w.xyz; vNormal = uNormalMat * aNormal;
  gl_Position = uViewProj * w;
}`;
const FS_GLASS = `#version 300 es
precision highp float;
in vec3 vWorld; in vec3 vNormal;
uniform vec3 uCamPos; uniform float uNight;
out vec4 fragColor;
${GLSL_COMMON}
void main(){
  vec3 N = normalize(vNormal);
  if (!gl_FrontFacing) N = -N;
  vec3 V = normalize(uCamPos - vWorld);
  float NoV = clamp(dot(N, V), 0.0, 1.0);
  float F = 0.015 + 0.985 * pow(1.0 - NoV, 5.0);
  vec3 refl = envMap(reflect(-V, N), 0.0) * F * vec3(0.85, 0.93, 1.0) * (1.0 - 0.94 * uNight);
  fragColor = vec4(toneMap(refl), clamp(F * 0.8, 0.0, 0.6));
}`;

const VS_BG = `#version 300 es
layout(location=0) in vec2 aPos;
out vec2 vUV;
void main(){ vUV = aPos * 0.5 + 0.5; gl_Position = vec4(aPos, 0.0, 1.0); }`;
const FS_BG = `#version 300 es
precision highp float;
in vec2 vUV;
uniform float uAspect; uniform float uNight; uniform vec2 uShift;
out vec4 fragColor;
float hash21(vec2 p){ p = fract(p * vec2(123.34, 456.21)); p += dot(p, p + 45.32); return fract(p.x * p.y); }
void main(){
  vec2 p = vUV - 0.5 - uShift; p.x *= uAspect;
  vec3 col = mix(vec3(0.118, 0.135, 0.170), vec3(0.022, 0.026, 0.036), smoothstep(0.0, 0.9, length(p)));
  col *= 1.0 - 0.55 * uNight;
  col += (hash21(gl_FragCoord.xy) - 0.5) / 255.0;
  fragColor = vec4(col, 1.0);
}`;

let progMain, progDepth, progGlass, progBg, progOK = false;
try {
  progMain = makeProgram('main', VS_MAIN, FS_MAIN);
  progDepth = makeProgram('depth', VS_DEPTH, FS_DEPTH);
  progGlass = makeProgram('glass', VS_GLASS, FS_GLASS);
  progBg = makeProgram('bg', VS_BG, FS_BG);
  progOK = true;
} catch (e){ showError(e.message); return; }
gl.useProgram(progMain.p);
gl.uniform1i(progMain.u.uTex, 0);
gl.uniform1i(progMain.u.uShadow, 1);

/* ===================== 矩阵 ===================== */
const M4 = {
  create(){ const m = new Float32Array(16); m[0] = m[5] = m[10] = m[15] = 1; return m; },
  identity(m){ m.fill(0); m[0] = m[5] = m[10] = m[15] = 1; return m; },
  mul(o, a, b){
    const a00 = a[0], a01 = a[1], a02 = a[2], a03 = a[3], a10 = a[4], a11 = a[5], a12 = a[6], a13 = a[7],
          a20 = a[8], a21 = a[9], a22 = a[10], a23 = a[11], a30 = a[12], a31 = a[13], a32 = a[14], a33 = a[15];
    for (let i = 0; i < 16; i += 4){
      const b0 = b[i], b1 = b[i + 1], b2 = b[i + 2], b3 = b[i + 3];
      o[i]     = b0 * a00 + b1 * a10 + b2 * a20 + b3 * a30;
      o[i + 1] = b0 * a01 + b1 * a11 + b2 * a21 + b3 * a31;
      o[i + 2] = b0 * a02 + b1 * a12 + b2 * a22 + b3 * a32;
      o[i + 3] = b0 * a03 + b1 * a13 + b2 * a23 + b3 * a33;
    }
    return o;
  },
  perspective(o, fovy, aspect, near, far){
    const f = 1 / Math.tan(fovy / 2), nf = 1 / (near - far);
    o.fill(0); o[0] = f / aspect; o[5] = f; o[10] = (far + near) * nf; o[11] = -1; o[14] = 2 * far * near * nf;
    return o;
  },
  ortho(o, l, r, b, t, n, f){
    o.fill(0); o[0] = 2 / (r - l); o[5] = 2 / (t - b); o[10] = -2 / (f - n);
    o[12] = -(r + l) / (r - l); o[13] = -(t + b) / (t - b); o[14] = -(f + n) / (f - n); o[15] = 1;
    return o;
  },
  lookAt(o, eye, center, up){
    let zx = eye[0] - center[0], zy = eye[1] - center[1], zz = eye[2] - center[2];
    let l = Math.hypot(zx, zy, zz); zx /= l; zy /= l; zz /= l;
    let xx = up[1] * zz - up[2] * zy, xy = up[2] * zx - up[0] * zz, xz = up[0] * zy - up[1] * zx;
    l = Math.hypot(xx, xy, xz); xx /= l; xy /= l; xz /= l;
    const yx = zy * xz - zz * xy, yy = zz * xx - zx * xz, yz = zx * xy - zy * xx;
    o[0] = xx; o[1] = yx; o[2] = zx; o[3] = 0;
    o[4] = xy; o[5] = yy; o[6] = zy; o[7] = 0;
    o[8] = xz; o[9] = yz; o[10] = zz; o[11] = 0;
    o[12] = -(xx * eye[0] + xy * eye[1] + xz * eye[2]);
    o[13] = -(yx * eye[0] + yy * eye[1] + yz * eye[2]);
    o[14] = -(zx * eye[0] + zy * eye[1] + zz * eye[2]);
    o[15] = 1;
    return o;
  },
  translation(o, x, y, z){ M4.identity(o); o[12] = x; o[13] = y; o[14] = z; return o; },
  rotationY(o, a){ M4.identity(o); const c = Math.cos(a), s = Math.sin(a); o[0] = c; o[2] = -s; o[8] = s; o[10] = c; return o; },
  // 法线矩阵 = 模型矩阵左上 3x3 的逆转置
  normalMat3(o, m){
    const a00 = m[0], a01 = m[1], a02 = m[2], a10 = m[4], a11 = m[5], a12 = m[6], a20 = m[8], a21 = m[9], a22 = m[10];
    const b01 = a22 * a11 - a12 * a21, b11 = -a22 * a10 + a12 * a20, b21 = a21 * a10 - a11 * a20;
    let det = a00 * b01 + a01 * b11 + a02 * b21;
    det = det ? 1 / det : 0;
    o[0] = b01 * det; o[1] = b11 * det; o[2] = b21 * det;
    o[3] = (-a22 * a01 + a02 * a21) * det; o[4] = (a22 * a00 - a02 * a20) * det; o[5] = (-a21 * a00 + a01 * a20) * det;
    o[6] = (a12 * a01 - a02 * a11) * det; o[7] = (-a12 * a00 + a02 * a10) * det; o[8] = (a11 * a00 - a01 * a10) * det;
    return o;
  }
};
function frameMat(o, p, X, Y, Z){
  o[0] = X[0]; o[1] = X[1]; o[2] = X[2]; o[3] = 0;
  o[4] = Y[0]; o[5] = Y[1]; o[6] = Y[2]; o[7] = 0;
  o[8] = Z[0]; o[9] = Z[1]; o[10] = Z[2]; o[11] = 0;
  o[12] = p[0]; o[13] = p[1]; o[14] = p[2]; o[15] = 1;
  return o;
}

/* ===================== 几何体构建 ===================== */
// 顶点格式：位置3 法线3 UV2 切线3
const STRIDE = 11;
class Geo {
  constructor(){ this.v = []; this.i = []; this.n = 0; }
  vert(px, py, pz, nx, ny, nz, u, v, tx, ty, tz){ this.v.push(px, py, pz, nx, ny, nz, u, v, tx, ty, tz); return this.n++; }
  // 自动修正绕序，使三角形正面与顶点法线一致（配合双面渲染）
  tri(a, b, c){
    const v = this.v, A = a * STRIDE, B = b * STRIDE, C = c * STRIDE;
    const e1x = v[B] - v[A], e1y = v[B + 1] - v[A + 1], e1z = v[B + 2] - v[A + 2];
    const e2x = v[C] - v[A], e2y = v[C + 1] - v[A + 1], e2z = v[C + 2] - v[A + 2];
    const gx = e1y * e2z - e1z * e2y, gy = e1z * e2x - e1x * e2z, gz = e1x * e2y - e1y * e2x;
    if (gx * gx + gy * gy + gz * gz < 1e-18) return;
    const nx = v[A + 3] + v[B + 3] + v[C + 3], ny = v[A + 4] + v[B + 4] + v[C + 4], nz = v[A + 5] + v[B + 5] + v[C + 5];
    if (gx * nx + gy * ny + gz * nz < 0) this.i.push(a, c, b); else this.i.push(a, b, c);
  }
  quad(a, b, c, d){ this.tri(a, b, c); this.tri(a, c, d); }
}
function setUV(geo, u, v){ for (let i = 0; i < geo.n; i++){ geo.v[i * STRIDE + 6] = u; geo.v[i * STRIDE + 7] = v; } }

// 绕 Z 轴旋转成型。pts: [[r,z],...]
function lathe(geo, pts, opt = {}){
  const segs = opt.segs || 96, thr = Math.cos((opt.smoothDeg == null ? 40 : opt.smoothDeg) * DEG);
  const planarR = opt.planarR || 0, ox = opt.cx || 0, oy = opt.cy || 0;
  const n = pts.length, sn = [], cum = [0];
  for (let j = 0; j < n - 1; j++){
    const dr = pts[j + 1][0] - pts[j][0], dz = pts[j + 1][1] - pts[j][1], l = Math.hypot(dr, dz) || 1;
    sn.push([dz / l, -dr / l]);
    cum.push(cum[j] + l);
  }
  const cosA = [], sinA = [];
  for (let i = 0; i <= segs; i++){ const a = i / segs * Math.PI * 2; cosA.push(Math.cos(a)); sinA.push(Math.sin(a)); }
  for (let j = 0; j < n - 1; j++){
    let n0 = sn[j], n1 = sn[j];
    if (j > 0){ const p = sn[j - 1]; if (p[0] * sn[j][0] + p[1] * sn[j][1] > thr){ const x = p[0] + sn[j][0], y = p[1] + sn[j][1], l = Math.hypot(x, y) || 1; n0 = [x / l, y / l]; } }
    if (j < n - 2){ const q = sn[j + 1]; if (q[0] * sn[j][0] + q[1] * sn[j][1] > thr){ const x = q[0] + sn[j][0], y = q[1] + sn[j][1], l = Math.hypot(x, y) || 1; n1 = [x / l, y / l]; } }
    const base = geo.n;
    for (let i = 0; i <= segs; i++){
      const c = cosA[i], s = sinA[i];
      for (let k = 0; k < 2; k++){
        const p = pts[j + k], nn = k ? n1 : n0, x = ox + p[0] * c, y = oy + p[0] * s;
        let u, v;
        if (planarR){ u = x / (2 * planarR) + 0.5; v = y / (2 * planarR) + 0.5; }
        else { u = i / segs; v = cum[j + k] / cum[n - 1]; }
        geo.vert(x, y, p[1], nn[0] * c, nn[0] * s, nn[1], u, v, -s, c, 0);
      }
    }
    for (let i = 0; i < segs; i++){
      const a = base + i * 2, b = a + 1, c = a + 3, d = a + 2;
      geo.quad(a, d, c, b);
    }
  }
}

// 圆角矩形截面：返回若干条独立折线（避免 UV 在侧面插值）
function roundedRectSection(w, th, rc, nArc){
  const hw = w / 2, ht = th / 2, cx = hw - rc, cy = ht - rc, top = [], bottom = [];
  for (let k = 0; k <= nArc; k++){ const a = Math.PI - (Math.PI / 2) * k / nArc; top.push({ x: -cx + rc * Math.cos(a), y: cy + rc * Math.sin(a), nx: Math.cos(a), ny: Math.sin(a) }); }
  for (let k = 0; k <= nArc; k++){ const a = Math.PI / 2 - (Math.PI / 2) * k / nArc; top.push({ x: cx + rc * Math.cos(a), y: cy + rc * Math.sin(a), nx: Math.cos(a), ny: Math.sin(a) }); }
  for (let k = 0; k <= nArc; k++){ const a = -(Math.PI / 2) * k / nArc; bottom.push({ x: cx + rc * Math.cos(a), y: -cy + rc * Math.sin(a), nx: Math.cos(a), ny: Math.sin(a) }); }
  for (let k = 0; k <= nArc; k++){ const a = -Math.PI / 2 - (Math.PI / 2) * k / nArc; bottom.push({ x: -cx + rc * Math.cos(a), y: -cy + rc * Math.sin(a), nx: Math.cos(a), ny: Math.sin(a) }); }
  for (const q of top) q.u = q.x / w + 0.5;
  for (const q of bottom) q.u = -(q.x / w + 0.5) - 2;
  const right = [{ x: hw, y: cy, nx: 1, ny: 0, u: 1 }, { x: hw, y: -cy, nx: 1, ny: 0, u: 1 }];
  const left = [{ x: -hw, y: -cy, nx: -1, ny: 0, u: 0 }, { x: -hw, y: cy, nx: -1, ny: 0, u: 0 }];
  return { strips: [{ pts: top }, { pts: bottom }, { pts: right }, { pts: left }], outline: top.concat(bottom) };
}

// 沿路径扫掠截面。frames: [{p,n,b,t,sx,sy}]
function sweep(geo, frames, strips, opt = {}){
  let vAcc = 0;
  for (let i = 0; i < frames.length; i++){
    const f = frames[i];
    if (i > 0){ const q = frames[i - 1].p; vAcc += Math.hypot(f.p[0] - q[0], f.p[1] - q[1], f.p[2] - q[2]); }
    const sx = f.sx == null ? 1 : f.sx, sy = f.sy == null ? 1 : f.sy;
    for (const st of strips){
      const base = geo.n, m = st.pts.length;
      for (const q of st.pts){
        geo.vert(
          f.p[0] + f.b[0] * q.x * sx + f.n[0] * q.y * sy,
          f.p[1] + f.b[1] * q.x * sx + f.n[1] * q.y * sy,
          f.p[2] + f.b[2] * q.x * sx + f.n[2] * q.y * sy,
          f.b[0] * q.nx + f.n[0] * q.ny, f.b[1] * q.nx + f.n[1] * q.ny, f.b[2] * q.nx + f.n[2] * q.ny,
          q.u, vAcc, f.t[0], f.t[1], f.t[2]);
      }
      for (let k = 0; k < m - 1; k++) geo.quad(base + k, base + k + 1, base + m + k + 1, base + m + k);
    }
  }
  const cap = (f, sign) => {
    const nx = f.t[0] * sign, ny = f.t[1] * sign, nz = f.t[2] * sign;
    const sx = f.sx == null ? 1 : f.sx, sy = f.sy == null ? 1 : f.sy;
    const c = geo.vert(f.p[0], f.p[1], f.p[2], nx, ny, nz, 0.5, 0.5, 1, 0, 0);
    const ids = opt.outline.map(q => geo.vert(
      f.p[0] + f.b[0] * q.x * sx + f.n[0] * q.y * sy,
      f.p[1] + f.b[1] * q.x * sx + f.n[1] * q.y * sy,
      f.p[2] + f.b[2] * q.x * sx + f.n[2] * q.y * sy, nx, ny, nz, 0.5, 0.5, 1, 0, 0));
    for (let k = 0; k < ids.length; k++) geo.tri(c, ids[k], ids[(k + 1) % ids.length]);
  };
  if (opt.capStart) cap(frames[0], -1);
  if (opt.capEnd) cap(frames[frames.length - 1], 1);
  return vAcc;
}

function catmull(pts, samples){
  const out = [], n = pts.length;
  const f = (a, b, c, d, t) => 0.5 * ((2 * b) + (-a + c) * t + (2 * a - 5 * b + 4 * c - d) * t * t + (-a + 3 * b - 3 * c + d) * t * t * t);
  for (let i = 0; i < n - 1; i++){
    const p0 = pts[Math.max(i - 1, 0)], p1 = pts[i], p2 = pts[i + 1], p3 = pts[Math.min(i + 2, n - 1)];
    for (let s = 0; s < samples; s++){ const t = s / samples; out.push([f(p0[0], p1[0], p2[0], p3[0], t), f(p0[1], p1[1], p2[1], p3[1], t)]); }
  }
  out.push(pts[n - 1].slice());
  return out;
}
// YZ 平面内的路径 → 扫掠标架。sgn 决定“外侧”法线朝向
function planarFrames(path, x0, sgn, scaleFn){
  const frames = [], n = path.length;
  for (let i = 0; i < n; i++){
    const a = path[Math.max(i - 1, 0)], b = path[Math.min(i + 1, n - 1)];
    let ty = b[0] - a[0], tz = b[1] - a[1];
    const l = Math.hypot(ty, tz) || 1; ty /= l; tz /= l;
    const sc = scaleFn ? scaleFn(i / (n - 1)) : {};
    frames.push({ p: [x0, path[i][0], path[i][1]], n: [0, -tz * sgn, ty * sgn], b: [1, 0, 0], t: [0, ty, tz], sx: sc.sx, sy: sc.sy });
  }
  return frames;
}

function box(geo, cx, cy, cz, hx, hy, hz, rot = 0){
  const c = Math.cos(rot), s = Math.sin(rot);
  const faces = [
    [[1, 0, 0], [0, 1, 0], [0, 0, 1], hx, hy, hz],
    [[-1, 0, 0], [0, 0, 1], [0, 1, 0], hx, hz, hy],
    [[0, 1, 0], [0, 0, 1], [1, 0, 0], hy, hz, hx],
    [[0, -1, 0], [1, 0, 0], [0, 0, 1], hy, hx, hz],
    [[0, 0, 1], [1, 0, 0], [0, 1, 0], hz, hx, hy],
    [[0, 0, -1], [0, 1, 0], [1, 0, 0], hz, hy, hx]
  ];
  for (const [n, u, v, hn, hu, hv] of faces){
    const base = geo.n;
    for (const [a, b] of [[-1, -1], [1, -1], [1, 1], [-1, 1]]){
      const lx = n[0] * hn + u[0] * hu * a + v[0] * hv * b;
      const ly = n[1] * hn + u[1] * hu * a + v[1] * hv * b;
      const lz = n[2] * hn + u[2] * hu * a + v[2] * hv * b;
      geo.vert(cx + lx * c - ly * s, cy + lx * s + ly * c, cz + lz,
        n[0] * c - n[1] * s, n[0] * s + n[1] * c, n[2],
        0.5 + 0.5 * a, 0.5 + 0.5 * b,
        u[0] * c - u[1] * s, u[0] * s + u[1] * c, u[2]);
    }
    geo.quad(base, base + 1, base + 2, base + 3);
  }
}
// 星形多边形棱柱（表冠）
function starPrism(geo, pts, z0, z1){
  const n = pts.length;
  for (let i = 0; i < n; i++){
    const a = pts[i], b = pts[(i + 1) % n];
    const dx = b[0] - a[0], dy = b[1] - a[1], l = Math.hypot(dx, dy) || 1, nx = dy / l, ny = -dx / l;
    const v0 = geo.vert(a[0], a[1], z0, nx, ny, 0, i / n, 0, 0, 0, 1);
    const v1 = geo.vert(b[0], b[1], z0, nx, ny, 0, (i + 1) / n, 0, 0, 0, 1);
    const v2 = geo.vert(b[0], b[1], z1, nx, ny, 0, (i + 1) / n, 1, 0, 0, 1);
    const v3 = geo.vert(a[0], a[1], z1, nx, ny, 0, i / n, 1, 0, 0, 1);
    geo.quad(v0, v1, v2, v3);
  }
  for (const [z, nz] of [[z0, -1], [z1, 1]]){
    const c = geo.vert(0, 0, z, 0, 0, nz, 0.5, 0.5, 1, 0, 0);
    const ids = pts.map(p => geo.vert(p[0], p[1], z, 0, 0, nz, 0.5, 0.5, 1, 0, 0));
    for (let i = 0; i < n; i++) geo.tri(c, ids[i], ids[(i + 1) % n]);
  }
}
function flatPoly(geo, pts, z){
  let cx = 0, cy = 0;
  for (const p of pts){ cx += p[0]; cy += p[1]; }
  cx /= pts.length; cy /= pts.length;
  const c = geo.vert(cx, cy, z, 0, 0, 1, 0.5, 0.5, 0, 1, 0);
  const ids = pts.map(p => geo.vert(p[0], p[1], z, 0, 0, 1, 0.5, 0.5, 0, 1, 0));
  for (let i = 0; i < pts.length; i++) geo.tri(c, ids[i], ids[(i + 1) % pts.length]);
}
function quadXY(geo, cx, cy, w, h, z){
  const b = geo.n, hw = w / 2, hh = h / 2;
  geo.vert(cx - hw, cy - hh, z, 0, 0, 1, 0, 0, 0, 1, 0);
  geo.vert(cx + hw, cy - hh, z, 0, 0, 1, 1, 0, 0, 1, 0);
  geo.vert(cx + hw, cy + hh, z, 0, 0, 1, 1, 1, 0, 1, 0);
  geo.vert(cx - hw, cy + hh, z, 0, 0, 1, 0, 1, 0, 1, 0);
  geo.quad(b, b + 1, b + 2, b + 3);
}
// 屋脊形指针。prof: [[y, 半宽], ...]，从尾端到针尖
function ridgedHand(geo, prof, z0, z1, ridge){
  const n = prof.length;
  const nrm = (w, sgn) => { const l = Math.hypot(ridge, w) || 1; return [sgn * ridge / l, 0, w / l]; };
  for (let j = 0; j < n - 1; j++){
    const ya = prof[j][0], wa = prof[j][1], yb = prof[j + 1][0], wb = prof[j + 1][1];
    const dy = yb - ya, dw = wb - wa;
    let na = nrm(wa, -1), nb = nrm(wb, -1);
    geo.quad(
      geo.vert(-wa, ya, z1, na[0], na[1], na[2], 0, ya, 0, 1, 0),
      geo.vert(0, ya, z1 + ridge, na[0], na[1], na[2], 0.5, ya, 0, 1, 0),
      geo.vert(0, yb, z1 + ridge, nb[0], nb[1], nb[2], 0.5, yb, 0, 1, 0),
      geo.vert(-wb, yb, z1, nb[0], nb[1], nb[2], 0, yb, 0, 1, 0));
    na = nrm(wa, 1); nb = nrm(wb, 1);
    geo.quad(
      geo.vert(0, ya, z1 + ridge, na[0], na[1], na[2], 0.5, ya, 0, 1, 0),
      geo.vert(wa, ya, z1, na[0], na[1], na[2], 1, ya, 0, 1, 0),
      geo.vert(wb, yb, z1, nb[0], nb[1], nb[2], 1, yb, 0, 1, 0),
      geo.vert(0, yb, z1 + ridge, nb[0], nb[1], nb[2], 0.5, yb, 0, 1, 0));
    if (Math.abs(dy) > 1e-9 || Math.abs(dw) > 1e-9){
      const l = Math.hypot(dy, dw) || 1;
      geo.quad(
        geo.vert(wa, ya, z1, dy / l, -dw / l, 0, 1, ya, 0, 1, 0),
        geo.vert(wb, yb, z1, dy / l, -dw / l, 0, 1, yb, 0, 1, 0),
        geo.vert(wb, yb, z0, dy / l, -dw / l, 0, 1, yb, 0, 1, 0),
        geo.vert(wa, ya, z0, dy / l, -dw / l, 0, 1, ya, 0, 1, 0));
      geo.quad(
        geo.vert(-wa, ya, z1, -dy / l, -dw / l, 0, 0, ya, 0, 1, 0),
        geo.vert(-wb, yb, z1, -dy / l, -dw / l, 0, 0, yb, 0, 1, 0),
        geo.vert(-wb, yb, z0, -dy / l, -dw / l, 0, 0, yb, 0, 1, 0),
        geo.vert(-wa, ya, z0, -dy / l, -dw / l, 0, 0, ya, 0, 1, 0));
    }
    geo.quad(
      geo.vert(-wa, ya, z0, 0, 0, -1, 0, ya, 0, 1, 0),
      geo.vert(wa, ya, z0, 0, 0, -1, 1, ya, 0, 1, 0),
      geo.vert(wb, yb, z0, 0, 0, -1, 1, yb, 0, 1, 0),
      geo.vert(-wb, yb, z0, 0, 0, -1, 0, yb, 0, 1, 0));
  }
  const y0 = prof[0][0], w0 = prof[0][1];
  if (w0 > 0){
    geo.quad(
      geo.vert(-w0, y0, z0, 0, -1, 0, 0, 0, 0, 1, 0),
      geo.vert(w0, y0, z0, 0, -1, 0, 1, 0, 0, 1, 0),
      geo.vert(w0, y0, z1, 0, -1, 0, 1, 1, 0, 1, 0),
      geo.vert(-w0, y0, z1, 0, -1, 0, 0, 1, 0, 1, 0));
    if (ridge > 0) geo.tri(
      geo.vert(-w0, y0, z1, 0, -1, 0, 0, 1, 0, 1, 0),
      geo.vert(w0, y0, z1, 0, -1, 0, 1, 1, 0, 1, 0),
      geo.vert(0, y0, z1 + ridge, 0, -1, 0, 0.5, 1, 0, 1, 0));
  }
}

/* ===================== 尺寸（毫米） ===================== */
const RD = 16.6;                                                  // 表盘半径
const SUB = { x: 0, y: -8.2, r: 4.5, wall: 0.35, depth: 0.45 };   // 6 点位小表盘（下沉）
const BR = 21.2;                                                  // 表圈贴图平面半径
const WIN = {
  date:  { x: 10.6, y: 0, w: 4.4, h: 3.2 },
  day:   { x: 0, y: 9.6, w: 8.0, h: 3.0 },
  month: { x: -10.6, y: 0, w: 4.4, h: 3.2 }
};
// 表带路径：绕“手腕”的椭圆
const SA = 29, SB = 21, SPHI0 = Math.asin(23.5 / SA), SZC = 5.2 + SB * Math.cos(SPHI0);
function strapPos(phi, off){
  const s = Math.sin(phi), c = Math.cos(phi);
  let ny = s / SA, nz = c / SB;
  const l = Math.hypot(ny, nz); ny /= l; nz /= l;
  return { p: [0, SA * s + ny * off, -SZC + SB * c + nz * off], n: [0, ny, nz] };
}
function strapFrames(phiA, phiB, steps, offFn){
  const fr = [];
  for (let i = 0; i <= steps; i++){ const phi = phiA + (phiB - phiA) * i / steps; const o = strapPos(phi, offFn ? offFn(phi) : 0); fr.push({ p: o.p, n: o.n, b: [1, 0, 0] }); }
  for (let i = 0; i < fr.length; i++){
    const a = fr[Math.max(i - 1, 0)].p, b = fr[Math.min(i + 1, fr.length - 1)].p;
    let ty = b[1] - a[1], tz = b[2] - a[2];
    const l = Math.hypot(ty, tz) || 1;
    fr[i].t = [0, ty / l, tz / l];
  }
  return fr;
}

// 表盘：以小表盘为极坐标中心、外边界为表盘圆的网格，小表盘真实下沉
function buildDial(geo){
  const NA = 192, floorR = SUB.r - SUB.wall, rings = [];
  const NF = 8, NW = 6, NM = 26;
  for (let i = 0; i <= NF; i++) rings.push({ k: 0, t: i / NF });
  for (let i = 1; i <= NW; i++) rings.push({ k: 1, t: i / NW });
  for (let i = 1; i <= NM; i++) rings.push({ k: 2, t: i / NM });
  const base = geo.n;
  for (let i = 0; i <= NA; i++){
    const a = i / NA * Math.PI * 2, c = Math.cos(a), s = Math.sin(a);
    const cd = SUB.x * c + SUB.y * s;
    const D = -cd + Math.sqrt(cd * cd - (SUB.x * SUB.x + SUB.y * SUB.y) + RD * RD);
    for (const rg of rings){
      let r, z, nr = 0;
      if (rg.k === 0){ r = floorR * rg.t; z = -SUB.depth; }
      else if (rg.k === 1){ const u = rg.t; r = floorR + SUB.wall * u; z = -SUB.depth * (1 - u * u * (3 - 2 * u)); nr = SUB.depth * 6 * u * (1 - u) / SUB.wall; }
      else { r = SUB.r + (D - SUB.r) * rg.t; z = 0; }
      const x = SUB.x + r * c, y = SUB.y + r * s, l = Math.hypot(nr, 1), tr = Math.hypot(x, y) || 1;
      geo.vert(x, y, z, -nr * c / l, -nr * s / l, 1 / l, x / (2 * RD) + 0.5, y / (2 * RD) + 0.5, x / tr, y / tr, 0);
    }
  }
  const m = rings.length;
  for (let i = 0; i < NA; i++) for (let j = 0; j < m - 1; j++){
    const a = base + i * m + j;
    geo.quad(a, a + 1, base + (i + 1) * m + j + 1, base + (i + 1) * m + j);
  }
}

function makeMesh(geo){
  const vao = gl.createVertexArray();
  gl.bindVertexArray(vao);
  gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(geo.v), gl.STATIC_DRAW);
  const B = STRIDE * 4;
  gl.enableVertexAttribArray(0); gl.vertexAttribPointer(0, 3, gl.FLOAT, false, B, 0);
  gl.enableVertexAttribArray(1); gl.vertexAttribPointer(1, 3, gl.FLOAT, false, B, 12);
  gl.enableVertexAttribArray(2); gl.vertexAttribPointer(2, 2, gl.FLOAT, false, B, 24);
  gl.enableVertexAttribArray(3); gl.vertexAttribPointer(3, 3, gl.FLOAT, false, B, 32);
  gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, gl.createBuffer());
  const big = geo.n > 65535;
  gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, big ? new Uint32Array(geo.i) : new Uint16Array(geo.i), gl.STATIC_DRAW);
  gl.bindVertexArray(null);
  return { vao, count: geo.i.length, type: big ? gl.UNSIGNED_INT : gl.UNSIGNED_SHORT, tris: geo.i.length / 3 };
}

/* ===================== 纹理（Canvas 2D 绘制） ===================== */
function newTex(){
  const t = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, t);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR_MIPMAP_LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  if (anisoExt) gl.texParameterf(gl.TEXTURE_2D, anisoExt.TEXTURE_MAX_ANISOTROPY_EXT, MAX_ANISO);
  return t;
}
function uploadCanvas(tex, c){
  gl.bindTexture(gl.TEXTURE_2D, tex);
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, c);
  gl.generateMipmap(gl.TEXTURE_2D);
}
function mkCanvas(w, h){ const c = document.createElement('canvas'); c.width = w; c.height = h; return { c, ctx: c.getContext('2d') }; }

const INK = '#eef1f4';
const FONT_ZH = '700 SIZEpx "PingFang SC","Hiragino Sans GB","Microsoft YaHei","Noto Sans CJK SC","Source Han Sans SC",sans-serif';
const FONT_EN = '700 SIZEpx Arial, Helvetica, sans-serif';
const FONT_SERIF = '700 SIZEpx Georgia, "Times New Roman", serif';

function spaced(ctx, str, x, y, font, sp){
  ctx.save();
  ctx.font = font; ctx.textBaseline = 'middle'; ctx.textAlign = 'left'; ctx.fillStyle = INK;
  const chars = [...str], ws = chars.map(ch => ctx.measureText(ch).width);
  let px = x - (ws.reduce((a, b) => a + b, 0) + sp * (ws.length - 1)) / 2;
  chars.forEach((ch, i) => { ctx.fillText(ch, px, y); px += ws[i] + sp; });
  ctx.restore();
}

function drawDial(ctx, S){
  const k = S / (2 * RD), cx = S / 2, cy = S / 2;
  const X = x => cx + x * k, Y = y => cy - y * k;
  ctx.fillStyle = '#102c5e'; ctx.fillRect(0, 0, S, S);
  // 小表盘
  const fr = SUB.r - SUB.wall, sx = X(SUB.x), sy = Y(SUB.y);
  ctx.save();
  ctx.beginPath(); ctx.arc(sx, sy, fr * k, 0, Math.PI * 2); ctx.clip();
  ctx.fillStyle = '#0c2450'; ctx.fillRect(0, 0, S, S);
  for (let r = 0.3; r < fr; r += 0.1){ ctx.strokeStyle = 'rgba(255,255,255,0.05)'; ctx.lineWidth = 0.035 * k; ctx.beginPath(); ctx.arc(sx, sy, r * k, 0, Math.PI * 2); ctx.stroke(); }
  const g = ctx.createRadialGradient(sx, sy, (fr - 1.0) * k, sx, sy, fr * k);
  g.addColorStop(0, 'rgba(0,0,0,0)'); g.addColorStop(1, 'rgba(0,0,0,0.55)');
  ctx.fillStyle = g; ctx.fillRect(0, 0, S, S);
  ctx.restore();
  ctx.strokeStyle = '#081a3c'; ctx.lineWidth = SUB.wall * k;
  ctx.beginPath(); ctx.arc(sx, sy, (SUB.r - SUB.wall / 2) * k, 0, Math.PI * 2); ctx.stroke();
  for (let h = 0; h < 12; h++){
    const a = h * 30 * DEG, major = h % 3 === 0, r0 = major ? 3.2 : 3.5, r1 = 3.95;
    ctx.strokeStyle = INK; ctx.lineWidth = (major ? 0.17 : 0.09) * k;
    ctx.beginPath(); ctx.moveTo(X(SUB.x + r0 * Math.sin(a)), Y(SUB.y + r0 * Math.cos(a))); ctx.lineTo(X(SUB.x + r1 * Math.sin(a)), Y(SUB.y + r1 * Math.cos(a))); ctx.stroke();
  }
  ctx.fillStyle = INK; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  ctx.font = `700 ${0.95 * k}px Georgia, "Times New Roman", serif`;
  ctx.fillText('12', X(SUB.x), Y(SUB.y + 2.62)); ctx.fillText('3', X(SUB.x + 2.62), Y(SUB.y));
  ctx.fillText('6', X(SUB.x), Y(SUB.y - 2.62)); ctx.fillText('9', X(SUB.x - 2.62), Y(SUB.y));
  // 分钟刻度
  for (let i = 0; i < 60; i++){
    const a = i * 6 * DEG, major = i % 5 === 0, r0 = major ? 15.5 : 15.78, r1 = 16.32;
    ctx.strokeStyle = INK; ctx.lineWidth = (major ? 0.2 : 0.085) * k;
    ctx.beginPath(); ctx.moveTo(X(r0 * Math.sin(a)), Y(r0 * Math.cos(a))); ctx.lineTo(X(r1 * Math.sin(a)), Y(r1 * Math.cos(a))); ctx.stroke();
  }
  spaced(ctx, 'MERIDIAN', X(0), Y(5.45), `700 ${1.25 * k}px Georgia, "Times New Roman", serif`, 0.26 * k);
  spaced(ctx, 'DUAL TIME', X(0), Y(4.0), `600 ${0.62 * k}px Arial, Helvetica, sans-serif`, 0.3 * k);
  spaced(ctx, 'AUTOMATIC', X(0), Y(-2.75), `600 ${0.55 * k}px Arial, Helvetica, sans-serif`, 0.26 * k);
  ctx.fillStyle = '#05070c';
  for (const w of [WIN.date, WIN.day, WIN.month]) ctx.fillRect(X(w.x - w.w / 2), Y(w.y + w.h / 2), w.w * k, w.h * k);
}

function drawBezel(ctx, S){
  const k = S / (2 * BR), cx = S / 2, cy = S / 2;
  ctx.fillStyle = '#0b0c10'; ctx.fillRect(0, 0, S, S / 2);      // 夜（18:00–6:00）
  ctx.fillStyle = '#17479c'; ctx.fillRect(0, S / 2, S, S / 2);  // 昼（6:00–18:00）
  ctx.fillStyle = '#e9ebee'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  for (let h = 1; h <= 24; h++){
    ctx.save(); ctx.translate(cx, cy); ctx.rotate(h * 15 * DEG);
    if (h === 24){
      ctx.beginPath(); ctx.moveTo(-1.25 * k, -19.95 * k); ctx.lineTo(1.25 * k, -19.95 * k); ctx.lineTo(0, -17.95 * k); ctx.closePath(); ctx.fill();
    } else if (h % 2 === 0){
      ctx.font = `700 ${1.95 * k}px Arial, Helvetica, sans-serif`;
      ctx.fillText(String(h), 0, -19.25 * k);
    } else {
      ctx.beginPath(); ctx.arc(0, -19.25 * k, 0.26 * k, 0, Math.PI * 2); ctx.fill();
    }
    ctx.restore();
  }
}

function drawCaseback(ctx, S){
  const k = S / 36.8, cx = S / 2, cy = S / 2;
  ctx.fillStyle = '#c9cdd3'; ctx.fillRect(0, 0, S, S);
  for (let i = 0; i < 260; i++){
    const r = (0.2 + Math.random() * 18.0) * k;
    ctx.strokeStyle = `rgba(${Math.random() < 0.5 ? '255,255,255' : '40,45,55'},${0.03 + Math.random() * 0.06})`;
    ctx.lineWidth = (0.03 + Math.random() * 0.08) * k;
    ctx.beginPath(); ctx.arc(cx, cy, r, Math.random() * 6.283, Math.random() * 6.283 + 2 + Math.random() * 4); ctx.stroke();
  }
  ctx.strokeStyle = 'rgba(40,44,52,0.55)'; ctx.lineWidth = 0.12 * k;
  for (const r of [13.4, 16.9]){ ctx.beginPath(); ctx.arc(cx, cy, r * k, 0, Math.PI * 2); ctx.stroke(); }
  const txt = 'MERIDIAN  ·  DUAL TIME  ·  SAPPHIRE CRYSTAL  ·  100M  ·  STAINLESS STEEL  ·  ';
  ctx.fillStyle = 'rgba(40,44,52,0.85)'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  ctx.font = `700 ${1.25 * k}px Arial, Helvetica, sans-serif`;
  const R = 15.15 * k;
  let ang = 0;
  for (const ch of txt){
    const w = ctx.measureText(ch).width;
    ang += (w / 2) / R;
    ctx.save(); ctx.translate(cx + R * Math.sin(ang), cy - R * Math.cos(ang)); ctx.rotate(ang); ctx.fillText(ch, 0, 0); ctx.restore();
    ang += (w / 2 + 0.35 * k) / R;
  }
  spaced(ctx, 'MERIDIAN', cx, cy - 0.9 * k, `700 ${2.0 * k}px Georgia, "Times New Roman", serif`, 0.3 * k);
  spaced(ctx, 'AUTOMATIC', cx, cy + 1.5 * k, `600 ${0.9 * k}px Arial, Helvetica, sans-serif`, 0.3 * k);
}

// 日历窗：白底 + 内阴影 + 文字（自动缩放以适应窗口）
function drawAperture(ctx, w, h, text, font, sizeK){
  ctx.fillStyle = '#f2f1ea'; ctx.fillRect(0, 0, w, h);
  let g = ctx.createLinearGradient(0, 0, 0, h * 0.34);
  g.addColorStop(0, 'rgba(0,0,0,0.6)'); g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = g; ctx.fillRect(0, 0, w, h * 0.34);
  g = ctx.createLinearGradient(0, 0, w * 0.12, 0);
  g.addColorStop(0, 'rgba(0,0,0,0.35)'); g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = g; ctx.fillRect(0, 0, w * 0.12, h);
  g = ctx.createLinearGradient(w, 0, w * 0.88, 0);
  g.addColorStop(0, 'rgba(0,0,0,0.35)'); g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = g; ctx.fillRect(w * 0.88, 0, w * 0.12, h);
  g = ctx.createLinearGradient(0, h, 0, h * 0.93);
  g.addColorStop(0, 'rgba(0,0,0,0.2)'); g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = g; ctx.fillRect(0, h * 0.93, w, h * 0.07);
  ctx.fillStyle = '#15171c'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  let size = h * sizeK;
  ctx.font = font.replace('SIZE', size.toFixed(1));
  const mw = ctx.measureText(text).width, maxW = w * 0.86;
  if (mw > maxW){ size *= maxW / mw; ctx.font = font.replace('SIZE', size.toFixed(1)); }
  ctx.fillText(text, w / 2, h * 0.55);
}
function drawCity(ctx, w, h, code){
  ctx.clearRect(0, 0, w, h);
  ctx.fillStyle = '#fff'; ctx.textBaseline = 'middle'; ctx.textAlign = 'left';
  ctx.font = `700 ${h * 0.8}px Arial, Helvetica, sans-serif`;
  const chars = [...code], sp = h * 0.12, ws = chars.map(ch => ctx.measureText(ch).width);
  let x = (w - (ws.reduce((a, b) => a + b, 0) + sp * (ws.length - 1))) / 2;
  chars.forEach((ch, i) => { ctx.fillText(ch, x, h * 0.54); x += ws[i] + sp; });
}
function drawIcon(ctx, s, isDay){
  ctx.clearRect(0, 0, s, s);
  const c = s / 2;
  ctx.fillStyle = '#fff'; ctx.strokeStyle = '#fff';
  if (isDay){
    ctx.beginPath(); ctx.arc(c, c, 0.20 * s, 0, Math.PI * 2); ctx.fill();
    ctx.lineWidth = 0.055 * s; ctx.lineCap = 'round';
    for (let i = 0; i < 8; i++){
      const a = i * Math.PI / 4;
      ctx.beginPath(); ctx.moveTo(c + 0.28 * s * Math.cos(a), c + 0.28 * s * Math.sin(a)); ctx.lineTo(c + 0.40 * s * Math.cos(a), c + 0.40 * s * Math.sin(a)); ctx.stroke();
    }
  } else {
    ctx.beginPath(); ctx.arc(c, c, 0.27 * s, 0, Math.PI * 2); ctx.fill();
    ctx.globalCompositeOperation = 'destination-out';
    ctx.beginPath(); ctx.arc(c + 0.13 * s, c - 0.08 * s, 0.23 * s, 0, Math.PI * 2); ctx.fill();
    ctx.globalCompositeOperation = 'source-over';
  }
}

const cvDial = mkCanvas(2048, 2048), cvBezel = mkCanvas(2048, 2048), cvBack = mkCanvas(1024, 1024);
const cvDate = mkCanvas(352, 256), cvDay = mkCanvas(640, 240), cvMonth = mkCanvas(352, 256);
const cvCity = mkCanvas(256, 80), cvIcon = mkCanvas(128, 128);
const texDial = newTex(), texBezel = newTex(), texBack = newTex();
const texDate = newTex(), texDay = newTex(), texMonth = newTex(), texCity = newTex(), texIcon = newTex();
drawDial(cvDial.ctx, 2048); uploadCanvas(texDial, cvDial.c);
drawBezel(cvBezel.ctx, 2048); uploadCanvas(texBezel, cvBezel.c);
drawCaseback(cvBack.ctx, 1024); uploadCanvas(texBack, cvBack.c);

const MAT = {
  steel:    { id: 0, color: [0.80, 0.81, 0.82], rough: 0.10, metal: 1 },
  brushed:  { id: 5, color: [0.76, 0.77, 0.79], rough: 0.40, metal: 1 },
  caseback: { id: 5, color: [1, 1, 1], rough: 0.40, metal: 1, tex: texBack, useTex: 1 },
  lume:     { id: 3, color: [0.86, 0.90, 0.82], rough: 0.5, metal: 0, p2: 1 },
  red:      { id: 0, color: [0.70, 0.035, 0.04], rough: 0.28, metal: 0 },
  dial:     { id: 1, color: [1, 1, 1], rough: 0.3, metal: 0, tex: texDial, useTex: 1 },
  ceramic:  { id: 4, color: [1, 1, 1], rough: 0.07, metal: 0, tex: texBezel, useTex: 1 },
  leather:  { id: 2, color: [0.20, 0.105, 0.05], rough: 0.6, metal: 0 },
  leatherLong: { id: 2, color: [0.20, 0.105, 0.05], rough: 0.6, metal: 0, p1: 1, p2: 0 },
  date:     { id: 7, color: [1, 1, 1], rough: 0.55, metal: 0, tex: texDate, useTex: 1 },
  day:      { id: 7, color: [1, 1, 1], rough: 0.55, metal: 0, tex: texDay, useTex: 1 },
  month:    { id: 7, color: [1, 1, 1], rough: 0.55, metal: 0, tex: texMonth, useTex: 1 },
  city:     { id: 7, color: [0.93, 0.94, 0.96], rough: 0.55, metal: 0, tex: texCity, useTex: 2 },
  icon:     { id: 7, color: [1.0, 0.78, 0.18], rough: 0.55, metal: 0, tex: texIcon, useTex: 2 }
};

/* ===================== 场景 ===================== */
let objs = [], decals = [], crystal = null;
const H = {};
function buildScene(){
  const add = (geo, mat, model, cast) => {
    const o = { geo, mesh: makeMesh(geo), model: model || M4.create(), nm: new Float32Array(9), mat, cast: cast !== false };
    M4.normalMat3(o.nm, o.model);
    return o;
  };
  let g;
  // 表盘、内影圈
  g = new Geo(); buildDial(g); objs.push(add(g, MAT.dial));
  g = new Geo(); lathe(g, [[RD, 0], [17.3, 3.45]], { segs: 128 }); objs.push(add(g, MAT.brushed));
  // 表壳：下倒角（抛光）/ 中段（拉丝）/ 上倒角（抛光）/ 底盖
  g = new Geo(); lathe(g, [[18.4, -7.25], [20.5, -6.4], [21.45, -5.0]], { segs: 128 }); objs.push(add(g, MAT.steel));
  g = new Geo(); lathe(g, [[21.45, -5.0], [21.75, -3.6], [21.65, 0.9]], { segs: 128 }); objs.push(add(g, MAT.brushed));
  g = new Geo(); lathe(g, [[21.65, 0.9], [21.25, 1.6], [20.2, 1.75]], { segs: 128 }); objs.push(add(g, MAT.steel));
  g = new Geo(); lathe(g, [[0, -8.0], [16.5, -8.0], [17.9, -7.75], [18.4, -7.25]], { segs: 128, planarR: 18.4 }); objs.push(add(g, MAT.caseback, null, false));
  // 表圈（钢）+ 24 小时双色陶瓷圈
  g = new Geo(); lathe(g, [[20.2, 1.75], [21.2, 1.75], [21.45, 2.3], [21.35, 3.2], [20.9, 3.55], [17.6, 4.05], [17.3, 3.75]], { segs: 128 }); objs.push(add(g, MAT.steel));
  g = new Geo(); lathe(g, [[17.75, 4.0], [17.75, 4.057], [20.75, 3.603], [20.75, 3.55]], { segs: 128, planarR: BR }); objs.push(add(g, MAT.ceramic));
  // 弧面蓝宝石表镜（透明通道）
  g = new Geo();
  { const cp = []; for (let i = 0; i <= 24; i++){ const r = 17.3 * i / 24; cp.push([r, 3.6 + 0.85 * (1 - (r / 17.3) * (r / 17.3))]); } lathe(g, cp, { segs: 96 }); }
  crystal = add(g, { id: 6 }, null, false);

  // 立体时标 + 夜光条
  g = new Geo();
  const glume = new Geo();
  for (let h = 0; h < 12; h++){
    const th = h * 30 * DEG, rot = Math.PI / 2 - th;
    const r0 = h % 3 === 0 ? 13.15 : 12.9, r1 = 15.3, rc = (r0 + r1) / 2, hl = (r1 - r0) / 2;
    for (const off of h === 0 ? [-0.72, 0.72] : [0]){
      const cx = rc * Math.sin(th) - off * Math.cos(th), cy = rc * Math.cos(th) + off * Math.sin(th);
      box(g, cx, cy, 0.27, hl, h === 0 ? 0.5 : 0.6, 0.27, rot);
      box(glume, cx, cy, 0.57, hl - 0.35, 0.26, 0.035, rot);
    }
  }
  objs.push(add(g, MAT.steel)); objs.push(add(glume, MAT.lume));

  // 指针
  g = new Geo();
  ridgedHand(g, [[-2.6, 0.5], [-1.2, 0.8], [0, 0.95], [2.5, 0.9], [8.6, 0.62], [10.4, 0]], 1.45, 1.72, 0.20);
  lathe(g, [[0, 1.98], [0.8, 1.98], [1.15, 1.85], [1.15, 1.45]], { segs: 48 });
  H.hour = add(g, MAT.steel);
  g = new Geo(); ridgedHand(g, [[2.9, 0.53], [8.1, 0.386]], 1.82, 1.83, 0.12); H.hourL = add(g, MAT.lume);
  g = new Geo();
  ridgedHand(g, [[-3.0, 0.42], [-1.2, 0.66], [0, 0.78], [2.5, 0.72], [13.2, 0.46], [15.2, 0]], 2.15, 2.40, 0.17);
  lathe(g, [[0, 2.62], [0.7, 2.62], [1.0, 2.5], [1.0, 2.15]], { segs: 48 });
  H.min = add(g, MAT.steel);
  g = new Geo(); ridgedHand(g, [[3.0, 0.425], [12.6, 0.285]], 2.488, 2.498, 0.102); H.minL = add(g, MAT.lume);
  g = new Geo();
  ridgedHand(g, [[-5.4, 0], [-4.4, 0.8], [-3.3, 0.8], [-2.3, 0.17], [0, 0.17], [12.2, 0.12], [16.0, 0]], 2.80, 2.93, 0);
  lathe(g, [[0, 3.0], [0.55, 3.0], [0.8, 2.93], [0.8, 2.8]], { segs: 40 });
  H.sec = add(g, MAT.steel);
  g = new Geo(); lathe(g, [[0, 2.99], [0.5, 2.99], [0.62, 2.93]], { segs: 24, cx: 0, cy: 11.3 }); H.secL = add(g, MAT.lume);
  // GMT 24 小时指针（红）+ 箭头夜光
  g = new Geo();
  ridgedHand(g, [[-1.8, 0.3], [11.2, 0.3], [11.2, 1.35], [14.4, 0]], 0.85, 1.08, 0);
  lathe(g, [[0, 1.12], [0.9, 1.12], [1.25, 1.05], [1.25, 0.85]], { segs: 48 });
  H.gmt = add(g, MAT.red);
  g = new Geo(); flatPoly(g, [[-0.7, 11.75], [0.7, 11.75], [0, 13.6]], 1.11); H.gmtL = add(g, MAT.lume);
  // 中轴
  g = new Geo(); lathe(g, [[0.5, 0], [0.5, 2.9], [0.62, 2.95], [0.62, 3.12], [0.45, 3.24], [0, 3.24]], { segs: 32 }); objs.push(add(g, MAT.steel));
  // 小表盘指针（第二时区：时针 + 分针）
  g = new Geo();
  ridgedHand(g, [[-0.55, 0.1], [0, 0.2], [2.0, 0.16], [2.9, 0]], -0.26, -0.14, 0);
  lathe(g, [[0, -0.1], [0.3, -0.1], [0.36, -0.14], [0.36, -0.26]], { segs: 24 });
  H.subH = add(g, MAT.lume);
  g = new Geo();
  ridgedHand(g, [[-0.6, 0.08], [0, 0.16], [3.0, 0.11], [3.85, 0]], -0.02, 0.10, 0);
  lathe(g, [[0, 0.16], [0.26, 0.16], [0.3, 0.1], [0.3, -0.02]], { segs: 24 });
  H.subM = add(g, MAT.lume);
  g = new Geo(); lathe(g, [[0.16, -0.45], [0.16, 0.22], [0.1, 0.3], [0, 0.3]], { segs: 20 }); objs.push(add(g, MAT.steel));

  // 表冠
  g = new Geo();
  { const N = 26, pts = [];
    for (let i = 0; i < N * 2; i++){ const a = i / (N * 2) * Math.PI * 2, r = i % 2 ? 2.28 : 2.5; pts.push([r * Math.cos(a), r * Math.sin(a)]); }
    starPrism(g, pts, 0, 3.7);
    lathe(g, [[0, 4.05], [1.2, 4.0], [2.1, 3.85], [2.45, 3.7]], { segs: 48 });
    lathe(g, [[0, -0.8], [1.5, -0.8], [1.5, 0.3]], { segs: 32 }); }
  objs.push(add(g, MAT.steel, M4.mul(M4.create(), M4.translation(M4.create(), 21.5, 0, -1.4), M4.rotationY(M4.create(), Math.PI / 2))));

  // 表耳
  const lugPath = catmull([[14.5, -1.9], [19.5, -2.0], [23.0, -3.3], [25.4, -5.4], [26.4, -7.8]], 6);
  const lugSec = roundedRectSection(3.2, 4.6, 0.7, 4);
  for (const sx of [1, -1]) for (const sy of [1, -1]){
    const frames = planarFrames(lugPath.map(p => [p[0] * sy, p[1]]), 11.85 * sx, sy, u => ({ sy: 1 - 0.38 * u }));
    g = new Geo(); sweep(g, frames, lugSec.strips, { capEnd: true, outline: lugSec.outline });
    objs.push(add(g, MAT.brushed));
  }
  // 生耳 + 表带卷边
  for (const sy of [1, -1]){
    const m = M4.mul(M4.create(), M4.translation(M4.create(), 0, sy * 23.5, -5.2), M4.rotationY(M4.create(), Math.PI / 2));
    g = new Geo(); lathe(g, [[0, -13.45], [0.65, -13.45], [0.65, 13.45], [0, 13.45]], { segs: 20 }); objs.push(add(g, MAT.steel, m, false));
    g = new Geo(); lathe(g, [[0, -10], [1.55, -10], [1.55, 10], [0, 10]], { segs: 24 }); setUV(g, 0, 0); objs.push(add(g, MAT.leather, m, false));
  }
  // 表带：12 点侧（短带）+ 6 点侧（长带，带孔）
  const strapSec = roundedRectSection(20, 3.0, 1.0, 5);
  g = new Geo(); sweep(g, strapFrames(SPHI0, 2.72, 60), strapSec.strips, { capEnd: true, outline: strapSec.outline }); objs.push(add(g, MAT.leather, null, false));
  g = new Geo();
  const len = sweep(g, strapFrames(-SPHI0, -(Math.PI + 0.5), 90, phi => 3.3 * smooth(2.15, 2.62, Math.abs(phi))), strapSec.strips, { capEnd: true, outline: strapSec.outline });
  MAT.leatherLong.p2 = len;
  objs.push(add(g, MAT.leatherLong, null, false));
  // 表扣
  { const bp = strapPos(2.80, 0);
    const tl = Math.hypot(SA * Math.cos(2.80), SB * Math.sin(2.80));
    const bT = [0, SA * Math.cos(2.80) / tl, -SB * Math.sin(2.80) / tl];
    g = new Geo();
    box(g, 10.9, 0, 3.0, 0.7, 5.0, 3.0); box(g, -10.9, 0, 3.0, 0.7, 5.0, 3.0);
    box(g, 0, 5.0, 5.5, 11.6, 0.7, 0.5); box(g, 0, -5.0, 5.5, 11.6, 0.7, 0.5);
    box(g, 0, 0, 5.5, 0.5, 5.0, 0.4);
    objs.push(add(g, MAT.steel, frameMat(M4.create(), bp.p, [1, 0, 0], bT, bp.n), false)); }
  // 表带箍
  { const kSec = roundedRectSection(21.6, 4.2, 1.2, 4);
    g = new Geo(); sweep(g, strapFrames(-(Math.PI + 0.22), -(Math.PI + 0.38), 6, () => 3.3), kSec.strips, { capStart: true, capEnd: true, outline: kSec.outline });
    objs.push(add(g, MAT.leather, null, false)); }

  // 日历窗：贴花 + 金属边框
  const mkWin = (w, mat) => {
    g = new Geo(); quadXY(g, w.x, w.y, w.w, w.h, 0.012); decals.push(add(g, mat, null, false));
    const t = 0.22, hz = 0.09;
    g = new Geo();
    box(g, w.x, w.y + w.h / 2 + t / 2, hz, w.w / 2 + t, t / 2, hz);
    box(g, w.x, w.y - w.h / 2 - t / 2, hz, w.w / 2 + t, t / 2, hz);
    box(g, w.x + w.w / 2 + t / 2, w.y, hz, t / 2, w.h / 2, hz);
    box(g, w.x - w.w / 2 - t / 2, w.y, hz, t / 2, w.h / 2, hz);
    objs.push(add(g, MAT.steel));
  };
  mkWin(WIN.date, MAT.date); mkWin(WIN.day, MAT.day); mkWin(WIN.month, MAT.month);
  // 小表盘：城市代码 + 昼夜图标
  g = new Geo(); quadXY(g, SUB.x, SUB.y + 1.45, 2.3, 0.7, -SUB.depth + 0.012); decals.push(add(g, MAT.city, null, false));
  g = new Geo(); quadXY(g, SUB.x, SUB.y - 1.35, 1.0, 1.0, -SUB.depth + 0.012); decals.push(add(g, MAT.icon, null, false));

  for (const o of objs.concat(decals)) M4.normalMat3(o.nm, o.model);
}

/* ===================== 阴影贴图 ===================== */
const SHADOW_SIZE = 2048;
const shadowTex = gl.createTexture();
gl.bindTexture(gl.TEXTURE_2D, shadowTex);
gl.texImage2D(gl.TEXTURE_2D, 0, gl.DEPTH_COMPONENT24, SHADOW_SIZE, SHADOW_SIZE, 0, gl.DEPTH_COMPONENT, gl.UNSIGNED_INT, null);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_COMPARE_MODE, gl.COMPARE_REF_TO_TEXTURE);
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_COMPARE_FUNC, gl.LEQUAL);
const shadowFBO = gl.createFramebuffer();
gl.bindFramebuffer(gl.FRAMEBUFFER, shadowFBO);
gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.DEPTH_ATTACHMENT, gl.TEXTURE_2D, shadowTex, 0);
gl.drawBuffers([gl.NONE]); gl.readBuffer(gl.NONE);
const shadowOK = gl.checkFramebufferStatus(gl.FRAMEBUFFER) === gl.FRAMEBUFFER_COMPLETE;
gl.bindFramebuffer(gl.FRAMEBUFFER, null);

// 背景全屏三角形
const bgVAO = gl.createVertexArray();
gl.bindVertexArray(bgVAO);
gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 3, -1, -1, 3]), gl.STATIC_DRAW);
gl.enableVertexAttribArray(0); gl.vertexAttribPointer(0, 2, gl.FLOAT, false, 0, 0);
gl.bindVertexArray(null);

// 主光方向（指向光源）
const LIGHT = (() => { const v = [-0.30, 0.42, 0.86], l = Math.hypot(v[0], v[1], v[2]); return [v[0] / l, v[1] / l, v[2] / l]; })();
const lightVP = M4.create();
{
  const eye = [LIGHT[0] * 120, LIGHT[1] * 120, LIGHT[2] * 120 - 2];
  const lv = M4.lookAt(M4.create(), eye, [0, 0, -2], [0, 1, 0]);
  const lp = M4.ortho(M4.create(), -28, 28, -28, 28, 80, 160);
  M4.mul(lightVP, lp, lv);
}

/* ===================== 时间与时区 ===================== */
const CITIES = [
  ['Asia/Shanghai', '上海 / 北京', 'SHA'], ['Asia/Tokyo', '东京', 'TYO'], ['Asia/Seoul', '首尔', 'SEL'],
  ['Asia/Singapore', '新加坡', 'SIN'], ['Asia/Hong_Kong', '香港', 'HKG'], ['Asia/Dubai', '迪拜', 'DXB'],
  ['Asia/Kolkata', '孟买', 'BOM'], ['Europe/Moscow', '莫斯科', 'MOW'], ['Europe/Paris', '巴黎', 'PAR'],
  ['Europe/Berlin', '柏林', 'BER'], ['Europe/London', '伦敦', 'LON'], ['UTC', '协调世界时', 'UTC'],
  ['America/New_York', '纽约', 'NYC'], ['America/Chicago', '芝加哥', 'CHI'], ['America/Denver', '丹佛', 'DEN'],
  ['America/Los_Angeles', '洛杉矶', 'LAX'], ['America/Toronto', '多伦多', 'YYZ'], ['America/Sao_Paulo', '圣保罗', 'SAO'],
  ['Australia/Sydney', '悉尼', 'SYD'], ['Pacific/Auckland', '奥克兰', 'AKL'], ['Pacific/Honolulu', '檀香山', 'HNL'],
  ['America/Anchorage', '安克雷奇', 'ANC']
];
const WD_ZH = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
const WD_EN = ['SUNDAY', 'MONDAY', 'TUESDAY', 'WEDNESDAY', 'THURSDAY', 'FRIDAY', 'SATURDAY'];
const MON_EN = ['JAN', 'FEB', 'MAR', 'APR', 'MAY', 'JUN', 'JUL', 'AUG', 'SEP', 'OCT', 'NOV', 'DEC'];

const systemZone = (() => { try { return Intl.DateTimeFormat().resolvedOptions().timeZone || null; } catch (e){ return null; } })();
const fmtCache = new Map(), offCache = new Map();

// 某时区在某一时刻的 UTC 偏移（毫秒），自动包含夏令时
function zoneOffset(tz, ms){
  if (!tz) return -new Date(Math.floor(ms)).getTimezoneOffset() * 60000;
  let f = fmtCache.get(tz);
  if (f === undefined){
    try { f = new Intl.DateTimeFormat('en-US', { timeZone: tz, hourCycle: 'h23', year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', second: '2-digit' }); }
    catch (e){ f = false; }
    fmtCache.set(tz, f);
  }
  if (!f) return 0;
  const parts = f.formatToParts(new Date(Math.floor(ms)));
  let y = 0, m = 0, d = 0, hh = 0, mi = 0, ss = 0;
  for (const p of parts){
    const v = +p.value;
    switch (p.type){
      case 'year': y = v; break; case 'month': m = v; break; case 'day': d = v; break;
      case 'hour': hh = v; break; case 'minute': mi = v; break; case 'second': ss = v; break;
    }
  }
  return Math.round((Date.UTC(y, m - 1, d, hh, mi, ss) - Math.floor(ms)) / 1000) * 1000;
}
function zoneInfo(tz, ms){
  const sec = Math.floor(ms / 1000);
  let c = offCache.get(tz);
  if (!c || c.sec !== sec){ c = { sec, off: zoneOffset(tz, ms) }; offCache.set(tz, c); }
  const wall = ms + c.off, wf = Math.floor(wall), frac = wall - wf;
  const d = new Date(wf);
  const S = d.getUTCSeconds() + (d.getUTCMilliseconds() + frac) / 1000;
  const Mi = d.getUTCMinutes() + S / 60;
  const hh = d.getUTCHours();
  return {
    zone: tz, off: c.off,
    year: d.getUTCFullYear(), month: d.getUTCMonth() + 1, day: d.getUTCDate(), weekday: d.getUTCDay(),
    hour: hh, minute: d.getUTCMinutes(), second: d.getUTCSeconds(), ms: d.getUTCMilliseconds() + frac,
    sec: S, min: Mi, hr: (hh % 12) + Mi / 60, gmtH: hh + Mi / 60, subH: (hh % 12) + Mi / 60
  };
}
function angles(z){
  return { second: z.sec * 6, minute: z.min * 6, hour: z.hr * 30, gmt: z.gmtH * 15, subH: z.subH * 30, subM: z.min * 6 };
}
const fmtTime = z => pad2(z.hour) + ':' + pad2(z.minute) + ':' + pad2(z.second);
const fmtDate = z => lang === 'zh'
  ? `${z.year}年${z.month}月${z.day}日 ${WD_ZH[z.weekday]}`
  : `${z.year}-${pad2(z.month)}-${pad2(z.day)} ${WD_EN[z.weekday]}`;
function fmtOffset(min){
  const a = Math.abs(min);
  return 'UTC' + (min < 0 ? '-' : '+') + Math.floor(a / 60) + (a % 60 ? ':' + pad2(a % 60) : '');
}
function cityCode(tz){
  const c = CITIES.find(x => x[0] === tz);
  if (c) return c[2];
  const last = tz.split('/').pop().replace(/_/g, '');
  return (last.length <= 3 ? last : last.slice(0, 3)).toUpperCase();
}
function zoneLabel(tz){ const c = CITIES.find(x => x[0] === tz); return c ? c[1] : tz; }

// 平滑的“当前时间”：以系统时钟为准，用 performance 时基插值
let syncWall = Date.now(), syncPerf = performance.now();
function currentTimeMs(ts){
  const est = syncWall + (ts - syncPerf);
  if (Math.abs(est - Date.now()) > 40){ syncWall = Date.now(); syncPerf = performance.now(); return syncWall; }
  return est;
}

/* ===================== 运行状态 ===================== */
let lang = qs.get('lang') === 'en' ? 'en' : 'zh';
let primarySel = qs.get('tz1') || 'SYSTEM';
let secondarySel = qs.get('tz2') || (primarySel === 'America/New_York' ? 'Europe/London' : 'America/New_York');
let primaryZone = primarySel === 'SYSTEM' ? (systemZone || 'SYSTEM') : primarySel;
let secondaryZone = secondarySel === 'SYSTEM' ? (systemZone || 'SYSTEM') : secondarySel;
let speed = 1, simOffset = 0, lastTs = null;
let night = 0, nightTarget = qs.get('night') === '1' ? 1 : 0;
let swayOn = qs.get('sway') !== '0' && !(window.matchMedia && matchMedia('(prefers-reduced-motion: reduce)').matches);
const view = { az0: -0.38, el0: 0.22, zoom: 1, sway: 0, az: 0, el: 0, dist: 140, lastInteract: -1e9 };
const FOV = 28 * DEG, TARGET = [0, 0, -4];
const layout = { shiftX: 0, shiftY: 0, fit: 140 };
const proj = M4.create(), viewM = M4.create(), viewProj = M4.create(), eye = [0, 0, 140];
const state = { sim: 0, p: null, s: null, a: null, b: null, frames: 0, fps: 0, drawCalls: 0 };
const winState = { year: 0, month: 0, day: 0, weekday: 0, dayText: '', dateText: '', monthText: '', cityCode: '', isDay: true };
let winKey = '', cityKey = '', iconKey = '';

function updateWindows(p, s){
  const k = p.year + '-' + p.month + '-' + p.day + '-' + p.weekday + '-' + lang;
  if (k !== winKey){
    winKey = k;
    const dayText = lang === 'zh' ? WD_ZH[p.weekday] : WD_EN[p.weekday];
    const monthText = lang === 'zh' ? p.month + '月' : MON_EN[p.month - 1];
    drawAperture(cvDate.ctx, 352, 256, String(p.day), FONT_SERIF, 0.66);
    drawAperture(cvDay.ctx, 640, 240, dayText, lang === 'zh' ? FONT_ZH : FONT_EN, lang === 'zh' ? 0.56 : 0.6);
    drawAperture(cvMonth.ctx, 352, 256, monthText, lang === 'zh' ? FONT_ZH : FONT_EN, 0.6);
    uploadCanvas(texDate, cvDate.c); uploadCanvas(texDay, cvDay.c); uploadCanvas(texMonth, cvMonth.c);
    winState.year = p.year; winState.month = p.month; winState.day = p.day; winState.weekday = p.weekday;
    winState.dayText = dayText; winState.dateText = String(p.day); winState.monthText = monthText;
  }
  const code = cityCode(secondaryZone);
  const ck = secondaryZone + '|' + s.off;
  if (ck !== cityKey){
    cityKey = ck;
    drawCity(cvCity.ctx, 256, 80, code); uploadCanvas(texCity, cvCity.c);
    winState.cityCode = code;
  }
  const isDay = s.hour >= 6 && s.hour < 18;
  if (isDay !== iconKey){
    iconKey = isDay;
    drawIcon(cvIcon.ctx, 128, isDay); uploadCanvas(texIcon, cvIcon.c);
    MAT.icon.color = isDay ? [1.0, 0.78, 0.18] : [0.86, 0.90, 1.0];
    winState.isDay = isDay;
  }
}
function setHand(o, deg, cx, cy){
  const m = o.model, a = -deg * DEG, c = Math.cos(a), s = Math.sin(a);
  M4.identity(m);
  m[0] = c; m[1] = s; m[4] = -s; m[5] = c; m[12] = cx || 0; m[13] = cy || 0;
  M4.normalMat3(o.nm, m);
}

/* ===================== 相机与渲染 ===================== */
const panel = $('panel');
function resize(){
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const w = Math.max(1, Math.round(canvas.clientWidth * dpr)), h = Math.max(1, Math.round(canvas.clientHeight * dpr));
  if (canvas.width !== w || canvas.height !== h){ canvas.width = w; canvas.height = h; }
}
function refreshLayout(){
  const w = window.innerWidth, h = window.innerHeight;
  if (w > 820){
    const pw = panel.getBoundingClientRect().right + 6;
    layout.shiftX = pw / w; layout.shiftY = 0;
    layout.availW = Math.max(120, w - pw); layout.availH = h;
  } else {
    const ph = h - panel.getBoundingClientRect().top + 6;
    layout.shiftX = 0; layout.shiftY = ph / h;
    layout.availW = w; layout.availH = Math.max(120, h - ph);
  }
  layout.fit = 70 / (2 * Math.tan(FOV / 2)) * Math.max(h / layout.availH, h / layout.availW);
}
function updateCamera(ts){
  const idle = (performance.now() - view.lastInteract) / 1000;
  const want = swayOn && idle > 3.5 ? 1 : 0;
  view.sway += (want - view.sway) * 0.03;
  const t = ts / 1000;
  view.az = view.az0 + view.sway * 0.33 * Math.sin(t * 0.42);
  view.el = clamp(view.el0 + view.sway * 0.10 * Math.sin(t * 0.29 + 1.2), -1.45, 1.45);
  view.dist = layout.fit * view.zoom;
  const ce = Math.cos(view.el), d = view.dist;
  eye[0] = TARGET[0] + d * ce * Math.sin(view.az);
  eye[1] = TARGET[1] + d * Math.sin(view.el);
  eye[2] = TARGET[2] + d * ce * Math.cos(view.az);
}

let drawCalls = 0;
function render(bgOnly){
  drawCalls = 0;
  M4.perspective(proj, FOV, canvas.width / canvas.height, view.dist * 0.2, view.dist * 3 + 120);
  proj[8] = -layout.shiftX; proj[9] = -layout.shiftY;
  M4.lookAt(viewM, eye, TARGET, [0, 1, 0]);
  M4.mul(viewProj, proj, viewM);

  gl.disable(gl.CULL_FACE);
  // 1) 阴影深度通道
  gl.activeTexture(gl.TEXTURE1); gl.bindTexture(gl.TEXTURE_2D, null);
  gl.bindFramebuffer(gl.FRAMEBUFFER, shadowFBO);
  gl.viewport(0, 0, SHADOW_SIZE, SHADOW_SIZE);
  gl.enable(gl.DEPTH_TEST); gl.depthMask(true); gl.disable(gl.BLEND);
  gl.clear(gl.DEPTH_BUFFER_BIT);
  gl.enable(gl.POLYGON_OFFSET_FILL); gl.polygonOffset(1.5, 3.0);
  gl.useProgram(progDepth.p);
  gl.uniformMatrix4fv(progDepth.u.uLightVP, false, lightVP);
  for (const o of objs){
    if (!o.cast) continue;
    gl.uniformMatrix4fv(progDepth.u.uModel, false, o.model);
    gl.bindVertexArray(o.mesh.vao);
    gl.drawElements(gl.TRIANGLES, o.mesh.count, o.mesh.type, 0);
    drawCalls++;
  }
  gl.disable(gl.POLYGON_OFFSET_FILL);

  // 2) 主通道
  gl.bindFramebuffer(gl.FRAMEBUFFER, null);
  gl.viewport(0, 0, canvas.width, canvas.height);
  gl.clear(gl.DEPTH_BUFFER_BIT);
  gl.disable(gl.DEPTH_TEST); gl.depthMask(false);
  gl.useProgram(progBg.p);
  gl.uniform1f(progBg.u.uAspect, canvas.width / canvas.height);
  gl.uniform1f(progBg.u.uNight, night);
  gl.uniform2f(progBg.u.uShift, layout.shiftX / 2, layout.shiftY / 2);
  gl.bindVertexArray(bgVAO);
  gl.drawArrays(gl.TRIANGLES, 0, 3);
  drawCalls++;
  if (bgOnly){ gl.depthMask(true); return; }

  gl.enable(gl.DEPTH_TEST); gl.depthMask(true); gl.depthFunc(gl.LEQUAL);
  const u = progMain.u;
  gl.useProgram(progMain.p);
  gl.uniformMatrix4fv(u.uViewProj, false, viewProj);
  gl.uniformMatrix4fv(u.uLightVP, false, lightVP);
  gl.uniform3fv(u.uCamPos, eye);
  gl.uniform3fv(u.uLightDir, LIGHT);
  gl.uniform1f(u.uNight, night);
  gl.uniform1f(u.uShadowTexel, 1 / SHADOW_SIZE);
  gl.activeTexture(gl.TEXTURE1); gl.bindTexture(gl.TEXTURE_2D, shadowTex);
  const drawObj = o => {
    const m = o.mat;
    gl.uniformMatrix4fv(u.uModel, false, o.model);
    gl.uniformMatrix3fv(u.uNormalMat, false, o.nm);
    gl.uniform3fv(u.uColor, m.color);
    gl.uniform4f(u.uParams, m.rough, m.metal, m.p1 || 0, m.p2 || 0);
    gl.uniform1i(u.uMat, m.id);
    gl.uniform1f(u.uUseTex, m.useTex || 0);
    if (m.tex){ gl.activeTexture(gl.TEXTURE0); gl.bindTexture(gl.TEXTURE_2D, m.tex); }
    gl.bindVertexArray(o.mesh.vao);
    gl.drawElements(gl.TRIANGLES, o.mesh.count, o.mesh.type, 0);
    drawCalls++;
  };
  for (const o of objs) drawObj(o);
  // 贴花（带透明度）
  gl.enable(gl.BLEND); gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA); gl.depthMask(false);
  for (const o of decals) drawObj(o);
  // 表镜
  gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA);
  const ug = progGlass.u;
  gl.useProgram(progGlass.p);
  gl.uniformMatrix4fv(ug.uViewProj, false, viewProj);
  gl.uniformMatrix4fv(ug.uModel, false, crystal.model);
  gl.uniformMatrix3fv(ug.uNormalMat, false, crystal.nm);
  gl.uniform3fv(ug.uCamPos, eye);
  gl.uniform1f(ug.uNight, night);
  gl.bindVertexArray(crystal.mesh.vao);
  gl.drawElements(gl.TRIANGLES, crystal.mesh.count, crystal.mesh.type, 0);
  drawCalls++;
  gl.disable(gl.BLEND); gl.depthMask(true);
  gl.bindVertexArray(null);
}

/* ===================== 主循环 ===================== */
let lastHud = 0, fpsT = 0, fpsN = 0;
function frame(ts){
  requestAnimationFrame(frame);
  const real = currentTimeMs(ts);
  if (lastTs !== null && speed !== 1) simOffset += clamp(ts - lastTs, 0, 100) * (speed - 1);
  lastTs = ts;
  const sim = real + simOffset;
  resize();
  night += (nightTarget - night) * 0.08;

  const p = zoneInfo(primaryZone, sim), s = zoneInfo(secondaryZone, sim);
  const a = angles(p), b = angles(s);
  setHand(H.hour, a.hour); setHand(H.hourL, a.hour);
  setHand(H.min, a.minute); setHand(H.minL, a.minute);
  setHand(H.sec, a.second); setHand(H.secL, a.second);
  setHand(H.gmt, b.gmt); setHand(H.gmtL, b.gmt);
  setHand(H.subH, b.subH, SUB.x, SUB.y); setHand(H.subM, b.subM, SUB.x, SUB.y);
  updateWindows(p, s);
  updateCamera(ts);
  render(false);

  state.sim = sim; state.p = p; state.s = s; state.a = a; state.b = b; state.frames++; state.drawCalls = drawCalls;
  fpsN++;
  if (ts - fpsT > 1000){ state.fps = Math.round(fpsN * 1000 / (ts - fpsT)); fpsN = 0; fpsT = ts; setText($('fps'), state.fps + ' FPS'); }
  if (ts - lastHud > 90){ lastHud = ts; updateHud(p, s); }
}
const setText = (el, t) => { if (el.textContent !== t) el.textContent = t; };
function updateHud(p, s){
  setText($('t1'), fmtTime(p)); setText($('d1'), fmtDate(p)); setText($('o1'), fmtOffset(p.off / 60000));
  setText($('t2'), fmtTime(s)); setText($('d2'), fmtDate(s)); setText($('o2'), fmtOffset(s.off / 60000));
  if (speed !== 1) setText($('ffText'), `快进 ×${speed} · 模拟时间 ${fmtDate(p)} ${fmtTime(p)}`);
}

/* ===================== 交互与控制 ===================== */
function setSpeed(v){
  speed = v;
  if (v === 1) simOffset = 0;                         // “实时”= 回到系统当前时间
  document.querySelectorAll('#speed button').forEach(b => b.classList.toggle('on', +b.dataset.speed === v));
  $('ff').classList.toggle('hidden', v === 1);
}
function setTime(t){
  if (t == null){ simOffset = 0; return true; }
  const ms = typeof t === 'string' ? Date.parse(t) : +t;
  if (!Number.isFinite(ms)) return false;
  simOffset = ms - Date.now();
  return true;
}
function setPrimaryZone(v){ primarySel = v; primaryZone = v === 'SYSTEM' ? (systemZone || 'SYSTEM') : v; ensureOption($('tz1'), v); $('tz1').value = v; }
function setSecondaryZone(v){ secondarySel = v; secondaryZone = v === 'SYSTEM' ? (systemZone || 'SYSTEM') : v; ensureOption($('tz2'), v); $('tz2').value = v; }
function ensureOption(sel, v){
  if ([...sel.options].some(o => o.value === v)) return;
  const o = document.createElement('option'); o.value = v; o.textContent = v; sel.appendChild(o);
}
function resetView(){ view.az0 = -0.38; view.el0 = 0.22; view.zoom = 1; }
function setNight(on){ nightTarget = on ? 1 : 0; $('bNight').textContent = '夜光：' + (on ? '开' : '关'); $('bNight').classList.toggle('on', !!on); }
function setSway(on){ swayOn = !!on; $('bSway').textContent = '自动摆动：' + (on ? '开' : '关'); $('bSway').classList.toggle('on', !!on); }
function setLang(l){ lang = l === 'en' ? 'en' : 'zh'; $('bLang').textContent = '表盘语言：' + (lang === 'zh' ? '中文' : 'English'); }

function fillSelect(sel, withSystem){
  sel.innerHTML = '';
  if (withSystem){
    const o = document.createElement('option');
    o.value = 'SYSTEM'; o.textContent = '系统时区' + (systemZone ? '（' + systemZone + '）' : '');
    sel.appendChild(o);
  }
  for (const [tz, name] of CITIES){ const o = document.createElement('option'); o.value = tz; o.textContent = `${name}（${tz}）`; sel.appendChild(o); }
}
fillSelect($('tz1'), true);
fillSelect($('tz2'), true);
setPrimaryZone(primarySel); setSecondaryZone(secondarySel);
$('tz1').addEventListener('change', e => setPrimaryZone(e.target.value));
$('tz2').addEventListener('change', e => setSecondaryZone(e.target.value));
$('speed').addEventListener('click', e => { const b = e.target.closest('button'); if (b) setSpeed(+b.dataset.speed); });
$('ffBack').addEventListener('click', () => setSpeed(1));
$('bSway').addEventListener('click', () => setSway(!swayOn));
$('bNight').addEventListener('click', () => setNight(nightTarget < 0.5));
$('bReset').addEventListener('click', resetView);
$('bLang').addEventListener('click', () => setLang(lang === 'zh' ? 'en' : 'zh'));
$('bTest').addEventListener('click', () => runSelfTest());

const pointers = new Map();
let pinch = 0;
const touch = () => { view.lastInteract = performance.now(); };
canvas.addEventListener('pointerdown', e => {
  canvas.setPointerCapture(e.pointerId);
  pointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
  canvas.classList.add('drag'); touch();
});
canvas.addEventListener('pointermove', e => {
  const p = pointers.get(e.pointerId);
  if (!p) return;
  const dx = e.clientX - p.x, dy = e.clientY - p.y;
  p.x = e.clientX; p.y = e.clientY;
  if (pointers.size === 1){
    view.az0 -= dx * 0.006;
    view.el0 = clamp(view.el0 + dy * 0.006, -1.45, 1.45);
  } else if (pointers.size === 2){
    const [a, b] = [...pointers.values()], d = Math.hypot(a.x - b.x, a.y - b.y);
    if (pinch > 0 && d > 0) view.zoom = clamp(view.zoom * pinch / d, 0.5, 2.4);
    pinch = d;
  }
  touch();
});
const endPointer = e => { pointers.delete(e.pointerId); pinch = 0; if (!pointers.size) canvas.classList.remove('drag'); };
canvas.addEventListener('pointerup', endPointer);
canvas.addEventListener('pointercancel', endPointer);
canvas.addEventListener('wheel', e => { e.preventDefault(); view.zoom = clamp(view.zoom * Math.exp(e.deltaY * 0.0012), 0.5, 2.4); touch(); }, { passive: false });
canvas.addEventListener('dblclick', resetView);
window.addEventListener('resize', () => { resize(); refreshLayout(); });
canvas.addEventListener('webglcontextlost', e => { e.preventDefault(); showError('WebGL 上下文丢失，请刷新页面。'); });

/* ===================== 状态接口（供测试） ===================== */
function zState(z){
  return {
    zone: z.zone, label: zoneLabel(z.zone), offsetMinutes: z.off / 60000,
    year: z.year, month: z.month, day: z.day, weekday: z.weekday, weekdayName: lang === 'zh' ? WD_ZH[z.weekday] : WD_EN[z.weekday],
    hour: z.hour, minute: z.minute, second: z.second, ms: z.ms, timeText: fmtTime(z), dateText: fmtDate(z)
  };
}
function getState(){
  const p = state.p || zoneInfo(primaryZone, state.sim), s = state.s || zoneInfo(secondaryZone, state.sim);
  const a = angles(p), b = angles(s);
  return {
    realTimeMs: Date.now(), simTimeMs: state.sim, speed,
    primary: zState(p), secondary: zState(s),
    hands: { hourDeg: a.hour, minuteDeg: a.minute, secondDeg: a.second, gmtDeg: b.gmt, subHourDeg: b.subH, subMinuteDeg: b.subM },
    windows: Object.assign({}, winState),
    view: { azimuth: view.az, elevation: view.el, distance: view.dist, zoom: view.zoom },
    render: { frames: state.frames, fps: state.fps, drawCalls: state.drawCalls, glVersion: gl.getParameter(gl.VERSION), shadowMap: shadowOK }
  };
}

/* ===================== 自检 ===================== */
async function selfTest(){
  const res = [];
  const ok = (name, pass, detail) => res.push({ name, pass: !!pass, detail: detail == null ? '' : String(detail) });
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const near = (a, b, tol) => Math.abs(a - b) <= tol;
  const save = { p: primarySel, s: secondarySel, speed, lang };
  try {
    ok('WebGL2 上下文', !gl.isContextLost(), gl.getParameter(gl.VERSION));
    ok('着色器编译与链接', progOK, 'main / depth / glass / bg');
    ok('阴影贴图帧缓冲', shadowOK, SHADOW_SIZE + '×' + SHADOW_SIZE);
    let bad = 0, verts = 0, tris = 0;
    for (const o of objs.concat(decals, [crystal])){
      const v = o.geo.v; verts += o.geo.n; tris += o.mesh.tris;
      for (let i = 0; i < v.length; i++) if (!Number.isFinite(v[i])){ bad++; break; }
      for (let i = 0; i < o.geo.n; i++){ if (Math.abs(Math.hypot(v[i * STRIDE + 3], v[i * STRIDE + 4], v[i * STRIDE + 5]) - 1) > 1e-3){ bad++; break; } }
    }
    ok('几何体数据（无 NaN、法线归一化）', bad === 0 && tris > 5000, `${objs.length + decals.length + 1} 网格 / ${verts} 顶点 / ${tris} 三角形`);

    // 固定时刻的时区换算
    const t0 = Date.UTC(2026, 0, 1, 0, 0, 0);              // 2026-01-01T00:00:00Z（周四）
    const sh = zoneInfo('Asia/Shanghai', t0), ny = zoneInfo('America/New_York', t0);
    ok('时区换算：上海 = 2026-01-01 08:00 周四', sh.hour === 8 && sh.day === 1 && sh.month === 1 && sh.weekday === 4, fmtDate(sh) + ' ' + fmtTime(sh));
    ok('时区换算：纽约 = 2025-12-31 19:00 周三', ny.hour === 19 && ny.day === 31 && ny.month === 12 && ny.year === 2025 && ny.weekday === 3, fmtDate(ny) + ' ' + fmtTime(ny));
    const off = (tz, ms) => zoneOffset(tz, ms) / 60000;
    ok('夏令时：纽约 2025-07-01 = UTC-4', off('America/New_York', Date.UTC(2025, 6, 1, 12)) === -240);
    ok('冬令时：纽约 2025-01-15 = UTC-5', off('America/New_York', Date.UTC(2025, 0, 15, 12)) === -300);
    ok('半小时时区：孟买 = UTC+5:30', off('Asia/Kolkata', Date.UTC(2025, 0, 15, 12)) === 330);
    ok('南半球夏令时：悉尼 1 月 = UTC+11', off('Australia/Sydney', Date.UTC(2025, 0, 15, 12)) === 660);

    // 指针角度：10:10:30.5
    const an = angles(zoneInfo('UTC', Date.UTC(2025, 0, 1, 10, 10, 30, 500)));
    ok('指针角度 10:10:30.5（秒 183° / 分 63.05° / 时 305.25°）',
      near(an.second, 183, 1e-6) && near(an.minute, 63.05, 1e-6) && near(an.hour, 305.2541667, 1e-5),
      `${an.second.toFixed(3)} / ${an.minute.toFixed(3)} / ${an.hour.toFixed(4)}`);

    // 两个时区同时追踪
    setSpeed(1); setLang('zh');
    setPrimaryZone('UTC'); setSecondaryZone('Asia/Tokyo');
    setTime('2025-06-15T20:30:00Z');
    await sleep(120);
    let st = getState();
    ok('双时区：主 UTC 20:30 / 第二时区东京 次日 05:30',
      st.primary.timeText.slice(0, 5) === '20:30' && st.secondary.timeText.slice(0, 5) === '05:30' && st.secondary.day === 16 && st.secondary.weekday === 1,
      st.primary.timeText + ' / ' + st.secondary.timeText + ' ' + st.secondary.dateText);
    ok('GMT 指针 82.5°、小表盘时针 165°、分针 180°',
      near(st.hands.gmtDeg, 82.5, 0.2) && near(st.hands.subHourDeg, 165, 0.2) && near(st.hands.subMinuteDeg, 180, 0.2),
      `${st.hands.gmtDeg.toFixed(2)} / ${st.hands.subHourDeg.toFixed(2)} / ${st.hands.subMinuteDeg.toFixed(2)}`);
    if (st.secondary.zone !== 'SYSTEM'){
      const ref = new Intl.DateTimeFormat('en-GB', { timeZone: st.secondary.zone, hourCycle: 'h23', hour: '2-digit', minute: '2-digit', second: '2-digit' }).format(new Date(st.simTimeMs));
      ok('第二时区与 Intl 独立换算一致', ref === st.secondary.timeText, ref + ' / ' + st.secondary.timeText);
    }

    // 午夜翻转：日期 / 星期 / 月份
    setPrimaryZone('UTC');
    setTime(Date.UTC(2025, 11, 31, 23, 59, 59, 300));
    await sleep(1300);
    st = getState();
    ok('午夜翻转：2026-01-01 周四，窗口显示 1 / 星期四 / 1月',
      st.primary.day === 1 && st.primary.month === 1 && st.primary.year === 2026 && st.primary.weekday === 4 &&
      st.windows.dateText === '1' && st.windows.dayText === '星期四' && st.windows.monthText === '1月',
      st.windows.dateText + ' / ' + st.windows.dayText + ' / ' + st.windows.monthText);

    // 动画在运行
    const s1 = getState().hands.secondDeg;
    await sleep(600);
    const s2 = getState().hands.secondDeg;
    ok('秒针按实时连续走动（0.6 秒 ≈ 3.6°）', s2 - s1 > 2.5 && s2 - s1 < 4.8, (s2 - s1).toFixed(2) + '°');

    // 画面确实渲染出了表盘（与纯背景比较）
    const W = canvas.width, Hh = canvas.height;
    const px = Math.round((0.5 + layout.shiftX / 2) * W), py = Math.round((0.5 + layout.shiftY / 2) * Hh);
    const a = new Uint8Array(4 * 25), b = new Uint8Array(4 * 25);
    render(true);  gl.readPixels(px - 2, py - 2, 5, 5, gl.RGBA, gl.UNSIGNED_BYTE, a);
    render(false); gl.readPixels(px - 2, py - 2, 5, 5, gl.RGBA, gl.UNSIGNED_BYTE, b);
    let diff = 0;
    for (let i = 0; i < 100; i++) if (Math.abs(a[i] - b[i]) > 6) diff++;
    ok('画面中心渲染出表盘（与背景不同）', diff > 20, diff + '/100 像素不同');
  } catch (e){
    ok('自检过程异常', false, e && e.message);
  }
  // 恢复现场
  setPrimaryZone(save.p); setSecondaryZone(save.s); setLang(save.lang);
  setSpeed(save.speed); if (save.speed === 1) setTime(null);
  return res;
}
async function runSelfTest(){
  const el = $('st');
  el.textContent = '自检中，约需 3 秒…';
  el.classList.remove('hidden');
  const res = await selfTest();
  const pass = res.filter(r => r.pass).length;
  el.innerHTML = '';
  const h = document.createElement('h2'); h.textContent = `自检结果：${pass}/${res.length} 通过`; el.appendChild(h);
  for (const r of res){
    const it = document.createElement('div'); it.className = 'it ' + (r.pass ? 'ok' : 'ng');
    const b = document.createElement('b'); b.textContent = r.pass ? '✓' : '✗';
    const s = document.createElement('span'); s.textContent = r.name;
    const d = document.createElement('small'); d.textContent = r.detail;
    it.append(b, s, d); el.appendChild(it);
  }
  const btn = document.createElement('button'); btn.textContent = '关闭'; btn.onclick = () => el.classList.add('hidden');
  el.appendChild(btn);
  return res;
}

/* ===================== 启动 ===================== */
buildScene();
setSway(swayOn);
setNight(nightTarget < 0.5);
setLang(lang);
if (qs.get('speed')){ const v = +qs.get('speed'); if (v > 1) setSpeed(v); }
if (qs.get('time')) setTime(qs.get('time'));
resize(); refreshLayout();

window.watch3d = {
  version: '1.0.0',
  getState, selfTest, setSpeed, setTime, setPrimaryZone, setSecondaryZone, resetView, setNight, setSway, setLang,
  zones: CITIES.map(c => c[0])
};
requestAnimationFrame(frame);
if (qs.get('selftest') === '1') setTimeout(runSelfTest, 600);
})();
</script>
</body>
</html>
```

## 运行方式

1. 把上面的内容保存为 `watch3d.html`。
2. 用新版 Chrome、Edge、Firefox 或 Safari 直接双击打开，不需要联网，也不需要本地服务器。
3. 如果想用 HTTP 方式访问：

```bash
cd 文件所在目录
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/watch3d.html
```

## 功能

- **3D 腕表**：表壳、表耳、表冠、弧面表镜、双色 24 小时表圈、皮革表带和表扣，支持拖动旋转、缩放和自动摆动。
- **主时区**：时针、分针、秒针都按当前时间连续转动。秒针是扫秒式。
- **日期和星期**：12 点位是星期，3 点位是日期，9 点位是月份，午夜自动翻转。
- **第二时区**：
  - 红色 GMT 指针按 24 小时制对照表圈。
  - 6 点位小表盘显示第二时区的时针和分针。
  - 小表盘内有城市代码和昼夜图标。
- **时区**：自动处理夏令时，包括 UTC+5:30 这类半小时时区。
- **其他**：夜光模式、中英文表盘切换、用于测试的时间快进。

## 测试说明

### 1. 自动自检

打开 `watch3d.html?selftest=1`，或点击面板里的“运行自检”。约 3 秒后显示逐项结果，检查内容包括：

- WebGL2、着色器、阴影贴图是否正常
- 几何体数据是否有效
- 固定时刻的时区换算
- 夏令时与半小时时区
- 指针角度
- 双时区同时显示
- 午夜日期、星期、月份翻转
- 秒针是否按实时走动
- 画面是否真的渲染出表盘

### 2. 手动对照

- 面板上的数字时间应与系统时间一致。
- 观察秒针，应连续扫动而不是跳格。
- 切换第二时区后，红色指针和小表盘应一起变化。
- 拖动旋转到背面，可以检查表底、表扣和表带。

### 3. 测试午夜翻转

打开：

```
watch3d.html?tz1=UTC&tz=Asia/Shanghai&time=2025-12-31T23:59:50Z&speed=60
```

约 10 秒后应看到：

- 主时区日期从 31 变为 1。
- 星期从星期三变为星期四。
- 月份从 12 月变为 1 月。
- 第二时区（上海）约为 08:01，日期为 1 月 1 日。

### 4. 控制台接口

```js
watch3d.getState()   // 当前时间、两个时区、各指针角度、窗口文字、渲染状态
watch3d.selfTest()   // 返回自检结果数组
```

### 5. URL 参数

| 参数 | 作用 |
|---|---|
| `tz1` | 主时区，如 `Asia/Shanghai`；`SYSTEM` 表示系统时区 |
| `tz` | 第二时区，如 `America/New_York` |
| `time` | 起始时间，ISO 格式，如 `2025-12-31T23:59:50Z` |
| `speed` | 快进倍数：60、3600、86400 |
| `lang` | `zh` 或 `en` |
| `night` | `1` 开启夜光 |
| `sway` | `0` 关闭自动摆动 |
| `selftest` | `1` 启动后自动自检 |

`watch3d.html` 没有任何外部依赖；时间换算使用浏览器自带的 `Intl` 时区数据库。