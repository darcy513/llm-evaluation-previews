# MiniMax M4 C07 Original Artifact Review

Reviewed on 2026-12-05, Asia/Shanghai. No official score or KU write.
The original HTML was not repaired or edited.

## Response And Provenance

- Official Anthropic Messages recovery finished at 00:38:10 with `end_turn`.
- Run: `20261204T161243869073Z-cc3d8bed`.
- Response SHA256: `c68aad27219034340a2b8bc21a2630a2572b9d10873e8d90aff654f959713374`.
- HTML SHA256: `fbd54ccf13d946317f5b46029462e36c2964214298e895f0010ad5c4018943ea`.
- Complete HTML and module syntax checks passed.
- Browser review used the published original artifact, not a repaired copy.

## Observed Browser Behavior

- Earth texture, atmosphere, city markers and animated route arcs load.
- GDP, population and flight metric controls change legends, totals and rankings.
- Population at year 2000 shows total 6.154 billion and Tokyo at 34.5 million.
- Selecting Tokyo in the city ranking opens a popup with coordinates, all three
  metrics, a trend chart and ten connected routes.
- Switching to flights at year 2024 shows total 31.39 million movements.
- Timeline playback advances the slider; pause and manual year selection work.
- Dragging rotates the globe and scrolling changes the visible scale.
- Heat and route layers can be hidden and restored. The day/night toggle controls
  the solar slider; changing solar direction changes the illuminated side.
- At 390 x 844, the globe and timeline render. The control panel initially covers
  much of the globe but can be collapsed.
- Screenshots: `review-desktop.png`, `review-mobile.png`.

## Confirmed Limitation

The browser emitted `[globe]` warning for route `YUL -> PAR`: `YUL` is not in the
city table. The original route builder skips this route. The independent literal
data check in `review-checks.js` records the same missing endpoint.

The page explicitly labels city metrics as approximate demonstration data, not
official statistics. Successful switching is not verification of those values.

## Remaining Review

Direct canvas city picking, route/country hover details, all route geography,
long-session stability and visual scoring remain unverified. The city popup above
was opened through the ranking list. This is partial interaction acceptance, not
a claim that every rubric item passed.
