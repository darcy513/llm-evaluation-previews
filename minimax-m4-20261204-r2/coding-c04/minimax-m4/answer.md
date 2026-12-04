## 产物：`giraffe-car.svg`

单文件、零依赖，动画全部由 SVG 内嵌 CSS 实现，保存后即可在浏览器中运行。

```xml
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 800 600" role="img" aria-labelledby="gc-title gc-desc" style="background:#d9f2ff">
  <title id="gc-title">长颈鹿开小车</title>
  <desc id="gc-desc">一只长颈鹿坐在红色小敞篷车里，长长的脖子伸出车外，围巾随风飘动，在乡间公路上兜风。</desc>

  <style>
    /* 背景视差：每层平移一个平铺周期后无缝循环 */
    @keyframes gc-scroll900 { to { transform: translateX(-900px); } }
    @keyframes gc-scroll160 { to { transform: translateX(-160px); } }
    .gc-clouds     { animation: gc-scroll900 80s linear infinite; }
    .gc-hills-far  { animation: gc-scroll900 40s linear infinite; }
    .gc-hills-near { animation: gc-scroll900 18s linear infinite; }
    .gc-trees      { animation: gc-scroll900 5s linear infinite; }
    .gc-dashes     { animation: gc-scroll160 .45s linear infinite; }
    .gc-foreground { animation: gc-scroll900 2.6s linear infinite; }

    /* 太阳与飞鸟 */
    @keyframes gc-spin { to { transform: rotate(360deg); } }
    .gc-sun-rays { animation: gc-spin 60s linear infinite; }
    @keyframes gc-fly  { from { transform: translateX(860px); } to { transform: translateX(-80px); } }
    @keyframes gc-flap { from { transform: scaleY(1); } to { transform: scaleY(-.6); } }
    .gc-bird   { transform: translateX(600px); animation: gc-fly 32s linear infinite; }
    .gc-bird-b { animation-duration: 44s; animation-delay: -20s; }
    .gc-wing   { animation: gc-flap .45s ease-in-out infinite alternate; }
    .gc-bird-b .gc-wing { animation-duration: .6s; }

    /* 小车：车轮转动、整车微颤、车身随悬挂起伏 */
    .gc-wheel { animation: gc-spin .45s linear infinite; }
    .gc-car-vibe { animation: gc-vibe .28s ease-in-out infinite alternate; }
    @keyframes gc-vibe { from { transform: translateY(0); } to { transform: translateY(-1.2px); } }
    .gc-body-bounce { animation: gc-bounce .8s ease-in-out infinite; }
    @keyframes gc-bounce {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      30%  { transform: translateY(-3px) rotate(-.6deg); }
      60%  { transform: translateY(.6px) rotate(.35deg); }
      80%  { transform: translateY(-1.5px) rotate(.5deg); }
    }

    /* 长颈鹿：脖子轻摆、点头、抖耳、眨眼、围巾飘动、摇尾巴、扶方向盘 */
    .gc-neck { transform: rotate(10deg); animation: gc-sway 2.4s ease-in-out infinite; }
    @keyframes gc-sway { 0%, 100% { transform: rotate(7deg); } 50% { transform: rotate(12deg); } }
    .gc-head { transform: rotate(-5deg); animation: gc-nod 1.2s ease-in-out infinite; }
    @keyframes gc-nod { 0%, 100% { transform: rotate(-8deg); } 50% { transform: rotate(-2deg); } }
    .gc-ear { animation: gc-flick 3.4s ease-in-out infinite; }
    .gc-ear-far { animation-delay: -1.7s; }
    @keyframes gc-flick {
      0%, 78%, 100% { transform: rotate(0deg); }
      84% { transform: rotate(-20deg); }
      90% { transform: rotate(8deg); }
      95% { transform: rotate(-6deg); }
    }
    .gc-blink { animation: gc-blink 4.2s ease-in-out infinite; }
    @keyframes gc-blink {
      0%, 90%, 97%, 100% { transform: scaleY(1); }
      94% { transform: scaleY(.08); }
    }
    .gc-scarf-a { animation: gc-flutter-a .32s ease-in-out infinite alternate; }
    .gc-scarf-b { animation: gc-flutter-b .4s ease-in-out infinite alternate; }
    @keyframes gc-flutter-a { from { transform: skewY(9deg) scaleX(.92); } to { transform: skewY(-8deg) scaleX(1.05); } }
    @keyframes gc-flutter-b { from { transform: skewY(-7deg) scaleX(1.04); } to { transform: skewY(10deg) scaleX(.9); } }
    .gc-tail { animation: gc-wag .7s ease-in-out infinite alternate; }
    @keyframes gc-wag { from { transform: rotate(-10deg); } to { transform: rotate(16deg); } }
    .gc-arm { animation: gc-steer 1.1s ease-in-out infinite alternate; }
    @keyframes gc-steer { from { transform: rotate(-5deg); } to { transform: rotate(6deg); } }

    /* 尾气与速度线 */
    .gc-puff   { opacity: 0; animation: gc-puff 1.2s ease-out infinite; }
    .gc-puff-2 { animation-delay: -.4s; }
    .gc-puff-3 { animation-delay: -.8s; }
    @keyframes gc-puff {
      0%   { transform: translate(0, 0) scale(.4); opacity: .85; }
      100% { transform: translate(-78px, -30px) scale(2.4); opacity: 0; }
    }
    .gc-speed   { opacity: 0; animation: gc-whoosh .9s linear infinite; }
    .gc-speed-2 { animation-delay: -.3s; }
    .gc-speed-3 { animation-delay: -.6s; }
    .gc-speed-4 { animation-delay: -.45s; }
    .gc-speed-5 { animation-delay: -.15s; }
    @keyframes gc-whoosh {
      0%   { transform: translateX(30px); opacity: 0; }
      30%  { opacity: .85; }
      100% { transform: translateX(-70px); opacity: 0; }
    }

    /* 尊重系统“减少动态效果”设置：开启时显示静态画面 */
    @media (prefers-reduced-motion: reduce) {
      * { animation: none !important; }
    }
  </style>

  <defs>
    <linearGradient id="gc-sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#5fb4f5"/>
      <stop offset=".72" stop-color="#d9f2ff"/>
      <stop offset="1" stop-color="#eefaff"/>
    </linearGradient>
    <radialGradient id="gc-sunGlow">
      <stop offset="0" stop-color="#fff6c2" stop-opacity=".95"/>
      <stop offset=".5" stop-color="#ffe98a" stop-opacity=".4"/>
      <stop offset="1" stop-color="#ffe98a" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="gc-grass" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#a2e06f"/>
      <stop offset="1" stop-color="#6dbb4c"/>
    </linearGradient>
    <linearGradient id="gc-road" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#6a6f7a"/>
      <stop offset="1" stop-color="#4a4e57"/>
    </linearGradient>
    <linearGradient id="gc-car" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#ff7466"/>
      <stop offset="1" stop-color="#d62839"/>
    </linearGradient>

    <clipPath id="gc-neckClip">
      <path d="M-22,12 C-22,-80 -18,-180 -15,-266 L15,-266 C18,-180 22,-80 22,12 Z"/>
    </clipPath>

    <!-- 云：平铺宽度 900 -->
    <g id="gc-cloud" fill="#fff">
      <ellipse cx="0" cy="10" rx="46" ry="14"/>
      <circle cx="-18" cy="0" r="18"/>
      <circle cx="6" cy="-8" r="24"/>
      <circle cx="28" cy="2" r="15"/>
    </g>
    <g id="gc-cloudSet" opacity=".95">
      <use xlink:href="#gc-cloud" transform="translate(80 95)"/>
      <use xlink:href="#gc-cloud" transform="translate(330 55) scale(.7)"/>
      <use xlink:href="#gc-cloud" transform="translate(560 120) scale(1.2)"/>
      <use xlink:href="#gc-cloud" transform="translate(780 70) scale(.8)"/>
    </g>

    <!-- 远山、近山：首尾各多画 4px 防止拼接缝 -->
    <g id="gc-farSet">
      <path d="M-4,352.1 L0,350 Q112.5,290 225,350 T450,350 T675,350 T900,350 L904,352.1 V480 H-4 Z" fill="#bfe6d2"/>
      <g fill="#a5d6b8">
        <circle cx="112.5" cy="311" r="11"/>
        <circle cx="225" cy="341" r="8"/>
        <circle cx="450" cy="342" r="9"/>
        <circle cx="562.5" cy="311" r="11"/>
        <circle cx="675" cy="341" r="8"/>
      </g>
    </g>
    <g id="gc-nearSet">
      <path d="M-4,392.9 L0,395 Q112.5,455 225,395 T450,395 T675,395 T900,395 L904,392.9 V480 H-4 Z" fill="#9bd99a"/>
    </g>

    <!-- 路边树与灌木 -->
    <g id="gc-tree">
      <rect x="-5" y="-52" width="10" height="52" rx="3" fill="#8d5a3b"/>
      <circle cx="0" cy="-72" r="28" fill="#3fa34d"/>
      <circle cx="-20" cy="-56" r="20" fill="#4cb35a"/>
      <circle cx="20" cy="-56" r="20" fill="#379646"/>
      <circle cx="-8" cy="-80" r="12" fill="#68c873" opacity=".8"/>
    </g>
    <g id="gc-bush">
      <ellipse cx="0" cy="-10" rx="24" ry="14" fill="#379646"/>
      <ellipse cx="-12" cy="-7" rx="14" ry="10" fill="#4cb35a"/>
    </g>
    <g id="gc-treeSet">
      <use xlink:href="#gc-tree" transform="translate(70 444)"/>
      <use xlink:href="#gc-bush" transform="translate(190 446)"/>
      <use xlink:href="#gc-tree" transform="translate(310 444) scale(.8)"/>
      <use xlink:href="#gc-bush" transform="translate(430 446) scale(1.2)"/>
      <use xlink:href="#gc-tree" transform="translate(540 444) scale(1.15)"/>
      <use xlink:href="#gc-bush" transform="translate(680 446) scale(.9)"/>
      <use xlink:href="#gc-tree" transform="translate(800 444) scale(.9)"/>
    </g>

    <!-- 前景草丛与小花 -->
    <g id="gc-tuft" fill="none" stroke="#4c9a38" stroke-width="2.5" stroke-linecap="round">
      <path d="M-8,0 L-11,-10 M-3,0 L-3,-14 M2,0 L4,-12 M7,0 L11,-8"/>
    </g>
    <g id="gc-flower">
      <path d="M0,0 V-12" stroke="#4c9a38" stroke-width="2"/>
      <circle cy="-15" r="5.5" fill="#fff"/>
      <circle cy="-15" r="2.2" fill="#ffb703"/>
    </g>
    <g id="gc-flowerPink">
      <path d="M0,0 V-12" stroke="#4c9a38" stroke-width="2"/>
      <circle cy="-15" r="5.5" fill="#ff9ebb"/>
      <circle cy="-15" r="2.2" fill="#fff3b0"/>
    </g>
    <g id="gc-fgSet">
      <use xlink:href="#gc-tuft" transform="translate(40 594)"/>
      <use xlink:href="#gc-flower" transform="translate(115 588)"/>
      <use xlink:href="#gc-tuft" transform="translate(190 596)"/>
      <use xlink:href="#gc-tuft" transform="translate(330 594)"/>
      <use xlink:href="#gc-flowerPink" transform="translate(420 590)"/>
      <use xlink:href="#gc-tuft" transform="translate(500 596)"/>
      <use xlink:href="#gc-tuft" transform="translate(640 594)"/>
      <use xlink:href="#gc-flower" transform="translate(705 588)"/>
      <use xlink:href="#gc-tuft" transform="translate(770 596)"/>
      <use xlink:href="#gc-flowerPink" transform="translate(835 590)"/>
      <use xlink:href="#gc-tuft" transform="translate(880 594)"/>
    </g>
  </defs>

  <!-- 天空 -->
  <rect width="800" height="600" fill="url(#gc-sky)"/>

  <!-- 太阳 -->
  <g transform="translate(690 92)">
    <circle r="92" fill="url(#gc-sunGlow)"/>
    <g class="gc-sun-rays" stroke="#ffd54a" stroke-width="5" stroke-linecap="round">
      <path d="M0,-52V-66M0,52V66M-52,0H-66M52,0H66M-36.8,-36.8L-46.7,-46.7M36.8,36.8L46.7,46.7M-36.8,36.8L-46.7,46.7M36.8,-36.8L46.7,-46.7"/>
    </g>
    <circle r="40" fill="#ffd54a"/>
    <circle cx="-12" cy="-12" r="14" fill="#ffe98a" opacity=".7"/>
  </g>

  <!-- 飞鸟 -->
  <g class="gc-bird">
    <g transform="translate(0 150)">
      <g class="gc-wing">
        <path d="M-13,0 Q-6,-8 0,0 Q6,-8 13,0" fill="none" stroke="#3c4a5e" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
      </g>
    </g>
  </g>
  <g class="gc-bird gc-bird-b">
    <g transform="translate(0 108) scale(.7)">
      <g class="gc-wing">
        <path d="M-13,0 Q-6,-8 0,0 Q6,-8 13,0" fill="none" stroke="#3c4a5e" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
      </g>
    </g>
  </g>

  <!-- 云、远山、近山：每层铺两份实现无缝滚动 -->
  <g class="gc-clouds">
    <use xlink:href="#gc-cloudSet"/>
    <use xlink:href="#gc-cloudSet" x="900"/>
  </g>
  <g class="gc-hills-far">
    <use xlink:href="#gc-farSet"/>
    <use xlink:href="#gc-farSet" x="900"/>
  </g>
  <g class="gc-hills-near">
    <use xlink:href="#gc-nearSet"/>
    <use xlink:href="#gc-nearSet" x="900"/>
  </g>

  <!-- 草地 -->
  <rect y="425" width="800" height="175" fill="url(#gc-grass)"/>

  <!-- 路边树 -->
  <g class="gc-trees">
    <use xlink:href="#gc-treeSet"/>
    <use xlink:href="#gc-treeSet" x="900"/>
  </g>

  <!-- 公路 -->
  <rect y="455" width="800" height="105" fill="url(#gc-road)"/>
  <path d="M0,461H800M0,554H800" stroke="#fff" stroke-width="2.5" opacity=".55"/>
  <g class="gc-dashes" fill="#f6f1de">
    <rect x="20" y="504" width="70" height="6" rx="3"/>
    <rect x="180" y="504" width="70" height="6" rx="3"/>
    <rect x="340" y="504" width="70" height="6" rx="3"/>
    <rect x="500" y="504" width="70" height="6" rx="3"/>
    <rect x="660" y="504" width="70" height="6" rx="3"/>
    <rect x="820" y="504" width="70" height="6" rx="3"/>
    <rect x="980" y="504" width="70" height="6" rx="3"/>
  </g>

  <!-- 车身投影 -->
  <ellipse cx="414" cy="507" rx="112" ry="7" fill="#000" opacity=".25"/>

  <!-- 尾气 -->
  <g transform="translate(294 474)" fill="#eef1f4">
    <g class="gc-puff"><circle r="7"/></g>
    <g class="gc-puff gc-puff-2"><circle r="7"/></g>
    <g class="gc-puff gc-puff-3"><circle r="7"/></g>
  </g>

  <!-- 速度线 -->
  <g stroke="#fff" stroke-width="3" stroke-linecap="round">
    <line class="gc-speed" x1="350" y1="196" x2="405" y2="196"/>
    <line class="gc-speed gc-speed-2" x1="322" y1="238" x2="388" y2="238"/>
    <line class="gc-speed gc-speed-3" x1="346" y1="280" x2="398" y2="280"/>
    <line class="gc-speed gc-speed-4" x1="226" y1="418" x2="286" y2="418"/>
    <line class="gc-speed gc-speed-5" x1="200" y1="442" x2="262" y2="442"/>
  </g>

  <!-- 小车与长颈鹿：整体以两轮轴线中点为支点 -->
  <g transform="translate(414 482)">
    <g class="gc-car-vibe">
      <g transform="translate(-414 -482)">

        <!-- 尾巴 -->
        <g transform="translate(316 452)">
          <g class="gc-tail">
            <path d="M2,0 C-12,2 -24,12 -28,28" fill="none" stroke="#ffd166" stroke-width="6" stroke-linecap="round"/>
            <ellipse cx="-29" cy="35" rx="6" ry="10" transform="rotate(12 -29 35)" fill="#7a4a21"/>
          </g>
        </g>

        <!-- 排气管 -->
        <rect x="294" y="471" width="20" height="6" rx="3" fill="#9aa7ad"/>

        <!-- 车身与长颈鹿（随悬挂起伏） -->
        <g class="gc-body-bounce">
          <!-- 座椅 -->
          <rect x="350" y="392" width="28" height="50" rx="10" fill="#3d405b"/>

          <!-- 身体 -->
          <ellipse cx="398" cy="434" rx="40" ry="31" fill="#ffd166"/>
          <g fill="#b5651d" stroke="#b5651d" stroke-width="3" stroke-linejoin="round">
            <path d="M371,424 L381,420 L384,430 L375,434 Z"/>
            <path d="M384,409 L393,407 L395,416 L387,419 Z"/>
          </g>

          <!-- 脖子（以脖子根部为支点摆动） -->
          <g transform="translate(412 442)">
            <g class="gc-neck">
              <!-- 鬃毛 -->
              <path d="M-25,4 C-25,-80 -21,-180 -18,-266" fill="none" stroke="#9c5a22" stroke-width="10" stroke-dasharray="8 3"/>
              <!-- 脖子 -->
              <path d="M-22,12 C-22,-80 -18,-180 -15,-266 L15,-266 C18,-180 22,-80 22,12 Z" fill="#ffd166"/>
              <path d="M-22,12 C-22,-80 -18,-180 -15,-266 L-6,-266 C-9,-180 -12,-80 -12,12 Z" fill="#f0a93a" opacity=".5"/>
              <!-- 斑纹 -->
              <g clip-path="url(#gc-neckClip)" fill="#b5651d" stroke="#b5651d" stroke-width="3" stroke-linejoin="round">
                <path d="M-18,-38 L-8,-41 L-4,-30 L-10,-22 L-19,-25 Z"/>
                <path d="M4,-62 L16,-64 L19,-52 L10,-46 L3,-52 Z"/>
                <path d="M-17,-96 L-5,-98 L-2,-86 L-9,-79 L-18,-84 Z"/>
                <path d="M3,-126 L14,-128 L17,-116 L9,-110 L2,-116 Z"/>
                <path d="M-15,-158 L-4,-160 L-1,-149 L-8,-142 L-16,-146 Z"/>
                <path d="M3,-188 L13,-190 L16,-179 L9,-173 L2,-179 Z"/>
                <path d="M-14,-219 L-4,-221 L-1,-210 L-7,-204 L-15,-208 Z"/>
                <path d="M3,-247 L12,-248 L14,-238 L8,-233 L2,-238 Z"/>
                <path d="M-6,-4 L6,-8 L10,4 L0,10 L-8,6 Z"/>
              </g>

              <!-- 围巾 -->
              <g transform="translate(-20 -206)">
                <g class="gc-scarf-b">
                  <path d="M0,-1 C-14,8 -26,-6 -40,5 C-46,10 -52,9 -56,13 L-50,23 C-46,19 -42,19 -38,15 C-26,5 -14,19 0,11 Z" fill="#5e3fb5"/>
                </g>
                <g class="gc-scarf-a">
                  <path d="M0,-7 C-16,-17 -32,5 -48,-5 C-56,-10 -64,-3 -70,1 L-66,13 C-60,9 -54,3 -46,8 C-30,18 -16,-2 0,7 Z" fill="#7b5cd6"/>
                  <path d="M-58,-4 L-55,8" stroke="#f3ecff" stroke-width="3" stroke-linecap="round"/>
                </g>
              </g>
              <rect x="-20" y="-216" width="40" height="19" rx="7" fill="#7b5cd6"/>
              <path d="M-17,-206 H17" stroke="#5e3fb5" stroke-width="2" stroke-linecap="round"/>
              <circle cx="-19" cy="-206" r="7.5" fill="#6a4bc4"/>

              <!-- 头（以脖子顶端为支点点头） -->
              <g transform="translate(0 -264)">
                <g class="gc-head">
                  <!-- 远侧耳朵、远侧角 -->
                  <g transform="translate(-2 -38) scale(.85)">
                    <g class="gc-ear gc-ear-far">
                      <path d="M0,0 C-8,-18 -26,-22 -34,-14 C-30,0 -14,10 0,6 Z" fill="#e9a93a"/>
                    </g>
                  </g>
                  <path d="M10,-40 L14,-64" stroke="#e9a93a" stroke-width="7" stroke-linecap="round"/>
                  <circle cx="14.5" cy="-66" r="6" fill="#6b4226"/>
                  <!-- 近侧角 -->
                  <path d="M-6,-42 L-10,-66" stroke="#ffd166" stroke-width="7" stroke-linecap="round"/>
                  <circle cx="-10.5" cy="-68" r="6.5" fill="#7a4a21"/>
                  <!-- 近侧耳朵 -->
                  <g transform="translate(-13 -30)">
                    <g class="gc-ear">
                      <path d="M0,0 C-8,-18 -26,-22 -34,-14 C-30,0 -14,10 0,6 Z" fill="#ffd166"/>
                      <path d="M-5,-1 C-12,-12 -23,-15 -28,-12 C-25,-3 -15,3 -5,3 Z" fill="#f7a8a0"/>
                    </g>
                  </g>
                  <!-- 头 -->
                  <path d="M-20,-6 C-27,-30 -13,-47 8,-45 C22,-44 30,-37 40,-33 C52,-29 66,-29 70,-17 C74,-5 65,7 52,7 C40,7 30,3 20,5 C6,9 -14,8 -20,-6 Z" fill="#ffd166"/>
                  <!-- 吻部 -->
                  <ellipse cx="55" cy="-11" rx="14" ry="14" fill="#fff1cf"/>
                  <ellipse cx="63" cy="-18" rx="3" ry="2.2" transform="rotate(-25 63 -18)" fill="#7a4a21"/>
                  <path d="M47,-2 Q57,5 65,-4" fill="none" stroke="#7a4a21" stroke-width="2.2" stroke-linecap="round"/>
                  <!-- 腮红 -->
                  <ellipse cx="27" cy="-11" rx="7" ry="4.5" fill="#ff8fa3" opacity=".55"/>
                  <!-- 眼睛 -->
                  <path d="M3,-37 Q13,-43 22,-36" fill="none" stroke="#9c5a22" stroke-width="2.2" stroke-linecap="round"/>
                  <g transform="translate(13 -27)">
                    <g class="gc-blink">
                      <circle r="8.5" fill="#fff"/>
                      <circle cx="2" cy="1" r="5" fill="#2b2d33"/>
                      <circle cx="3.6" cy="-1.2" r="1.8" fill="#fff"/>
                    </g>
                  </g>
                </g>
              </g>
            </g>
          </g>

          <!-- 方向盘 -->
          <line x1="454" y1="438" x2="446" y2="417" stroke="#3d405b" stroke-width="4" stroke-linecap="round"/>
          <ellipse cx="445" cy="415" rx="4.5" ry="13" transform="rotate(-18 445 415)" fill="none" stroke="#3d405b" stroke-width="4"/>
          <!-- 前腿（以肩部为支点轻转方向盘） -->
          <g transform="translate(420 430)">
            <g class="gc-arm">
              <path d="M0,0 Q12,-10 24,-15" fill="none" stroke="#ffd166" stroke-width="12" stroke-linecap="round"/>
              <path d="M9,-7 L12,-11" fill="none" stroke="#b5651d" stroke-width="5" stroke-linecap="round"/>
              <circle cx="25" cy="-16" r="6.5" fill="#7a4a21"/>
            </g>
          </g>

          <!-- 车身 -->
          <path d="M312,480 L312,458 C312,444 322,432 338,432 L376,432 C380,432 382,434 384,438 L388,442 L450,442 L456,434 C458,431 462,430 466,430 L492,433 C508,435 516,447 516,460 L516,480 Z" fill="url(#gc-car)"/>
          <path d="M312,470 H516 V480 H312 Z" fill="#8f1a26" opacity=".4"/>
          <path d="M313,460 H515" stroke="#fff3d6" stroke-width="5"/>
          <path d="M336,437 H372 M468,435 L492,438" stroke="#ffc2bb" stroke-width="3" stroke-linecap="round"/>
          <path d="M392,446 V469 Q392,476 399,476 H445 Q452,476 452,469 V446" fill="none" stroke="#8f1a26" stroke-width="2"/>
          <rect x="399" y="451" width="13" height="4.5" rx="2.2" fill="#e6edf1"/>
          <rect x="309" y="446" width="6" height="13" rx="3" fill="#ffd166" stroke="#b8860b" stroke-width="1"/>
          <ellipse cx="509" cy="451" rx="5" ry="8" fill="#ffe680" stroke="#b8860b" stroke-width="1.5"/>
          <rect x="303" y="467" width="17" height="10" rx="5" fill="#e6edf1" stroke="#8d99a3" stroke-width="1.5"/>
          <rect x="507" y="467" width="17" height="10" rx="5" fill="#e6edf1" stroke="#8d99a3" stroke-width="1.5"/>
          <!-- 轮拱 -->
          <path d="M320,480 A28,28 0 0 1 376,480 Z M440,480 A28,28 0 0 1 496,480 Z" fill="#1f2126"/>
          <!-- 挡风玻璃与后视镜 -->
          <path d="M464,434 L452,397 L462,395 L478,432 Z" fill="#d6f3ff" fill-opacity=".75" stroke="#7d8c93" stroke-width="2.5" stroke-linejoin="round"/>
          <path d="M458,402 L466,427" stroke="#fff" stroke-width="2" stroke-linecap="round" opacity=".85"/>
          <ellipse cx="475" cy="427" rx="5" ry="4" fill="#e6edf1" stroke="#8d99a3" stroke-width="1.5"/>
        </g>

        <!-- 车轮（始终贴地） -->
        <g transform="translate(348 482)">
          <g class="gc-wheel">
            <circle r="23" fill="#26282e"/>
            <circle r="19" fill="none" stroke="#3d4049" stroke-width="2"/>
            <circle r="13" fill="#e6edf1"/>
            <path d="M-10,0 H10 M0,-10 V10 M-7,-7 L7,7 M-7,7 L7,-7" stroke="#8d99a3" stroke-width="2.6" stroke-linecap="round"/>
            <circle r="4" fill="#e63946"/>
            <path d="M-17,-8 A18.6,18.6 0 0 1 -7,-17.2" fill="none" stroke="#6b6f7b" stroke-width="2.5" stroke-linecap="round"/>
          </g>
        </g>
        <g transform="translate(468 482)">
          <g class="gc-wheel">
            <circle r="23" fill="#26282e"/>
            <circle r="19" fill="none" stroke="#3d4049" stroke-width="2"/>
            <circle r="13" fill="#e6edf1"/>
            <path d="M-10,0 H10 M0,-10 V10 M-7,-7 L7,7 M-7,7 L7,-7" stroke="#8d99a3" stroke-width="2.6" stroke-linecap="round"/>
            <circle r="4" fill="#e63946"/>
            <path d="M-17,-8 A18.6,18.6 0 0 1 -7,-17.2" fill="none" stroke="#6b6f7b" stroke-width="2.5" stroke-linecap="round"/>
          </g>
        </g>

      </g>
    </g>
  </g>

  <!-- 前景草地 -->
  <rect y="560" width="800" height="40" fill="#5fae42"/>
  <g class="gc-foreground">
    <use xlink:href="#gc-fgSet"/>
    <use xlink:href="#gc-fgSet" x="900"/>
  </g>
</svg>
```

## 运行方式

1. 把上面的代码保存为 `giraffe-car.svg`，编码选 UTF-8。
2. 用 Chrome、Edge、Firefox 或 Safari 直接打开该文件即可，无需服务器、无需联网。
3. 嵌入网页时可用 `<img src="giraffe-car.svg" alt="长颈鹿开小车">`，也可以把整段 `<svg>…</svg>` 粘贴进 HTML。

画布比例固定为 800×600，会随窗口等比缩放。

## 测试说明

当前环境无法实际启动浏览器，以下各项请在本地执行验证。

**1. XML 语法校验**

```bash
xmllint --noout giraffe-car.svg
```

无输出即通过。没有 `xmllint` 时可用：

```bash
python -c "import xml.etree.ElementTree as ET; ET.parse('giraffe-car.svg'); print('XML OK')"
```

**2. 目视检查清单**

- 车轮顺时针转动，路面虚线向左滚动。
- 云、远山、近山、树、前景草丛以不同速度向左移动，循环处无跳变或拼接缝。
- 车身轻微起伏，长颈鹿的脖子轻摆并点头。
- 围巾飘动、耳朵抖动、眨眼、尾巴摇晃。
- 车尾有尾气团，颈部后方有速度线。

**3. 无头浏览器自动验证（可选）**

需要 Node.js，先执行 `npm i -D playwright && npx playwright install chromium`，再保存为 `gc-test.mjs` 并运行 `node gc-test.mjs`：

```js
import { chromium } from 'playwright';
import { pathToFileURL } from 'node:url';
import { resolve } from 'node:path';

const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: 800, height: 600 } });
const errors = [];
page.on('pageerror', e => errors.push(String(e)));
page.on('console', m => { if (m.type() === 'error') errors.push(m.text()); });

await page.goto(pathToFileURL(resolve('giraffe-car.svg')).href);
const f1 = await page.screenshot();
await page.waitForTimeout(600);
const f2 = await page.screenshot();

const running = await page.evaluate(() =>
  document.getAnimations().filter(a => a.playState === 'running').length);

console.log('运行中的动画数:', running);        // 预期 33
console.log('两帧是否不同:', !f1.equals(f2));   // 预期 true
console.log('错误:', errors.length ? errors : '无');
await browser.close();
```

## 已知限制

- 只支持静态显示的查看器（系统缩略图、部分聊天软件预览、导出为 PDF 等）会显示一帧静态画面。
- 系统开启“减少动态效果”时，动画会按设计静止；关闭该选项即可恢复。
- 作为 `<img>` 引用时动画照常播放，因为没有使用脚本。