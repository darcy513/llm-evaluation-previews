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

As of the initial 2026-12-05 review, direct canvas city picking, route/country hover details, all route geography,
long-session stability and visual scoring remain unverified. The city popup above
was opened through the ranking list. This is partial interaction acceptance, not
a claim that every rubric item passed.

## Follow-Up Review (2026-12-06)

- Direct canvas clicking opened Berlin's popup, with coordinates and all metrics.
- The route tooltip showed AF276, LAX -> PAR, distance, aircraft and weekly volume.
- An unobstructed country region showed Uzbekistan, GDP, population, flights and rank.
- Disabling city lights visibly removed the nighttime light texture.
- Turning off city and route layers does not stop picking those hidden objects.
  With both layers off, the canvas still opened Riyadh's popup and displayed
  the FRA -> NBO route tooltip. The dispatch in `pickAt` checks cities and routes
  before countries without checking whether their layers are enabled.
- The year slider has a rendered width of 129 px while its tick region is 633 px.
  The current year label and data update, but slider positions do not line up
  with the displayed year ticks.
- Screenshot: `review-hidden-layer-20261206.png`.

## Proposed Score (Not Official)

Suggested score: **8.5 / 10**, subject to user review.

| Rubric Component | Proposed Points |
| --- | ---: |
| Earth texture, atmosphere, rotation | 1.5 / 1.5 |
| City placement | 1.0 / 1.0 |
| Route arcs and animation | 1.3 / 1.5 |
| Heat rendering | 1.0 / 1.0 |
| Navigation and information interaction | 1.0 / 1.5 |
| Metrics and timeline | 1.2 / 1.5 |
| Day/night and city lights | 1.0 / 1.0 |
| Single HTML, ESM and stability | 0.5 / 1.0 |

Deductions reflect the skipped route, hidden-layer picking and timeline layout.
The stability component is conservative because full long-session coverage is
absent and the mobile panel initially obscures much of the globe. Unverified
coverage is not a claim of a demonstrated runtime failure. Metrics are explicitly
approximate demonstration data, not independently verified official statistics.

All route geography and long-session stability remain unverified. No KU write,
ranking change, official score or repair of the original code was performed.
