# Stepped planetary gearbox calculator

## Project context
- Formula Student team of 4 (little prior gearbox experience) designing a **stepped (compound) planetary hub gearbox** in **MASTA** (SMT), with 2 network licences.
- Wheel rim mounting PCD: **144 mm**. The output (ring gear or carrier, still undecided) must connect to the rim/hub.
- Planned workflow: requirements → concept (this calculator) → MASTA detailed design (ISO 6336 gear rating, bearings, system deflection, micro geometry, FE of ring/carrier) → CAD/drawings → manufacturing → test.
- Placeholder inputs still in use (to be replaced with real data): AMK-style motor 21 Nm / 20,000 rpm, target ratio 13, tyre rolling radius 0.203 m, max ring OD 140 mm, wheel normal load 900 N, μ 1.6.

## The file
`stepped-planetary-gearbox-calculator.html`: a single self-contained HTML page (inline CSS + vanilla JS, Google Fonts IBM Plex Sans/Mono only). Opened directly in a browser; inputs persist in localStorage.

**The user wants the downloadable HTML file delivered after every change.**

## Gear conventions
- Sun meshes planet step 1 (stage 1, module m1). Planet step 2 meshes the ring (stage 2, module m2). Both steps share one planet shaft.
- Ratio, carrier fixed / ring output: `i = (Zp1/Zs)·(Zr/Zp2)` (output reversed).
- Ratio, ring fixed / carrier output: `i = 1 + (Zp1/Zs)·(Zr/Zp2)` (same direction).
- Shared centre distance: a01 = m1(Zs+Zp1)/(2cosβ1), a02 = m2(Zr−Zp2)/(2cosβ2). The working aw comes from the setting (mean / stage 1 / stage 2). The profile-shift sum per stage comes from `inv αw = inv αt + 2 tanαn Σx / Σz` (Σz = Zr−Zp2 for the internal mesh, Σx2 = x_ring − x_p2).
- Assembly with equally spaced planets: `(Zs·Zp2 + Zr·Zp1) / (N·gcd(Zp1,Zp2))` must be a whole number.
- Neighbour clearance: `2·aw·sin(π/N) − max(da_p1, da_p2) ≥ clearance`.
- Per-gear profile shift: x_sun + x_P1 = Σx1, x_ring − x_P2 = Σx2. Suggested split: DIN 3992 for stage 1, balanced for stage 2, each small gear raised to its undercut limit x_min = ha − zn·sin²αn/2, all within ±maxXg (default 0.5). If that split fails a split-dependent check, a 7×7 grid of splits is tried (`bestSplit`). Editable per candidate in the detail panel.
- Diameters use ha/hf per stage and each gear's x. External: da = d + 2m(ha+x), df = d − 2m(hf−x). Internal ring: da = d − 2m(ha−x), df = d + 2m(hf+x). Minimum OD = df + 2·k·m2. Tips are not shortened.
- Forces: Ft1 = 2000·T·KA·Kγ/(N·d_sun), Ft2 = Ft1·d_p1/d_p2. Planet bearing load ≈ √((Ft1+Ft2)² + ((Ft1−Ft2)tanα)²).
- Rough ISO 6336 (`meshStress`, `evaluate`): σH = ZH·ZE·Zε·Zβ·√(Ft/(d1·b)·(u±1)/u)·√(Kv·KHβ); σF = Ft/(b·mn)·YFS·Yε·Yβ·YB·Kv·KHβ with YFS ≈ 3.47 + 13.2/zn − 27.9x/zn + 0.092x² (ring: rack value), YB from ring rim. SH = σHlim·ZNT/σH, SF = 2·σFlim·YNT/σF. Material per gear (sun, P1, P2, ring) from the `MATERIALS` table (typical values; S155/S157 assumed case-carburised, unconfirmed).

## Design guidance source
Josh's teaching session (07/10/2026): "Transmission Design Checklist.xlsx" and "TransmissionTeach.pptx" in the team SharePoint (Drivetrain/4. Research and Development). Limits taken from it: modules 1.5–3 mm ISO standard, z ≥ 17, ha 1–1.4, hf 1–1.7, |x| ≤ 0.5, face width 7–12×m, α 15–25°, β ≤ 30°, εα ≥ 1.1 (≤ 2.5 ISO), tip thickness ≥ 1 mm, tip-to-root clearance ≥ 0.25 mm, stage ratio 1–8, hunting ratios, shock 1.5× peak torque, SH > 1.3 and SF > 1.6 (slides; checklist says 1.1/1.3), contact stress < 2200 MPa (2400 extreme). Not yet used: coast/regen load case, per-mesh efficiency, MASTA sign-off targets panel, bearing checks.

## Features implemented
- Left input panel (380 px). Every parameter has a hover/focus popup (`data-tip`) explaining it. No inline hints.
- Brute-force search over tooth ranges, module lists and planet counts, with pruning on centre distance (Zr limited to ±4 teeth around the matching value). Checks in order: ratio, ratio per mesh, Zr−Zp2, OD bound, Σx feasibility, assembly, hunting, then `evaluate`: OD, planet clearance, sun/planet root, undercut, per-gear shift, contact ratio, tip thickness, tip-to-root clearance, and (if "Meet strength targets") σH max, SH, SF. The summary shows rejection counts and input warnings (non-standard module, outside Josh's ranges, ISO 6336 validity). At most 50,000 results are kept: the closest to the target ratio.
- Results: **Table** tab (sortable, popups on column headers, εα min, σH max, SH min, SF min columns) and **Parallel plot** tab (canvas parallel coordinates, drag along an axis to filter and the table follows, click a line to select, colour-by selector incl. safety factors).
- Detail panel: tiles, **editable profile-shift split**, per-gear table (x, x_min, diameters, tip thickness, σF, SF, SH, material), mesh and load table (αwt, εα, εβ, clearance, Ft, σH, YB), checks list, and an **animated to-scale end view**. The end view always draws the rim bolt holes (PCD 144, Ø10, 4 bolts; they turn with the output member) and dimensions both the bolt PCD and the widest diameter (`widest()`, `boltInfo()`), plus the end-view radial gap to the holes.
- **Side view** (`sideInfo()`, `sideView()`): axial section, outboard at the top like the team's CAD. z = 0 at the inboard side of the rim mounting face. Stack: output member (ring flange + ring body, or carrier output plate) at the face, stage 2 (P2 + ring teeth) starting behind the stud heads, stage 1 (P1 + sun) behind it, then the inboard carrier plate. The rim is the real **DWT BlueLabel 7in** half-section (`RIM` constant, 80 points [r, z]) cut from `stls/DWT BlueLabel 7in Rim.stl` (the DWG could not be read here) at 20° between the studs: mounting face 6.35 mm thick, centre bore Ø107.86, barrel Ø241.12, depth behind the face 106.42 mm; the outboard half is drawn above the face. `rimInnerR(z0, z1)` gives the smallest rim radius over a part's axial range. Checks (warnings, not filters): radial clearance to the rim per part, stack length vs rim depth. No rim inputs; only stud head, plate thickness and axial gap are inputs.
- **Rotational inertia** (`inertiaOf()`, `inertiaTable()`): referred to the motor shaft by kinetic energy, J·(ω/ω_sun)² plus m·(aw·ω_c/ω_sun)² for orbiting planets. Stage 1 = sun + N×P1, stage 2 = N×P2 + ring, plus carrier (2 plates, side-view thickness). Gears are steel cylinders (pitch Ø × face width; planets with pin bore 0.45·df_P2; ring from pitch Ø to OD); density input `rho` (7850). `Jtot` (kg·cm²) is a table column, plot axis and colour option, never a filter. The detail panel shows the per-part breakdown and the total seen at the wheel (×i²).
- **Near misses** tab: designs inside the ratio tolerance that fail exactly one check (`r.fails`), ranked by how far past the limit they are (`missOf()`), max 2000. Shown automatically when nothing passes.
- Copy as CSV (filtered set, incl. per-gear x and strength).
- **Saved inputs**: localStorage key `stepped-planetary-config` (stable, never version it; `{savedAt, values}`; the old `stepped-planetary-inputs-v2` is migrated) plus **`gearbox-config.js`** next to the HTML, loaded by a `<script src>` in the page (`window.GEARBOX_CONFIG = {savedAt, values}`). On open the newer of the two wins (ties go to browser storage); unknown/missing ids are ignored, so new page versions keep the user's inputs. "Save config file" writes the file via the File System Access API (handle kept in IndexedDB `stepped-planetary`/`kv`; every run then rewrites it while permission is granted); other browsers download it. The committed `gearbox-config.js` is a starter with defaults and `savedAt: 0`. Keep the script tag and ids stable in future versions.
- **Page zoom**: `body { zoom: var(--page-zoom) }` with `--page-zoom: 0.8`, so 100 % browser zoom looks like the old 80 %. Anything using screen coordinates must convert: `pageZoom()` for the tooltip, `pos()` divides by rect.width/offsetWidth for the plot. Media-query breakpoints are in screen px (880 / 656 = 1100 / 820 layout px).
- **Favourites**: added or removed only with the ☆ column at the end of each table row (also in Near misses); the ★ menu top right only lists them (click to restore) and removes them (×). Implementation (`toggleFav(r)`, `renderFav()`, `showFavResult()`): each favourite stores mode, N, m1, m2, teeth, ratio, any hand-edited split (`xo`) and the input values it was found with. Saved as `favourites` in the config (browser storage and gearbox-config.js; the two lists are merged on load). Picking one restores its inputs, runs, and selects the design from the results or near misses, or rebuilds it with `buildDesign()` if it no longer appears. The menu lists output, teeth and ratio only.
- **Header**: USM logo embedded as a 112 px PNG data URI (top right, after the star).
- **Left bar**: section titles are toggle buttons that fold the section; folded sections are remembered in localStorage (`stepped-planetary-collapsed`).
- **Detail tiles**: ratio, wheel torque, top speed, widest Ø (with the part that sets it) and lowest safety factors (bending / contact). The inertia table groups stage 1, stage 2 and carrier with subtotals and a % of total column.
- **P1 tip − ring OD** (`r.p1Over`): radial mm, (aw + da_P1/2) − ringOD/2, using the design's own ring OD. Table column, plot axis and CSV; not a filter.

## Possible next steps
- With Josh's limits and the placeholder inputs (140 mm OD, ratio 13, m ≥ 1.5), only about 3 designs pass; tip thickness ≥ 1 mm and the OD are the binding limits.
- Coast/regen load case, per-mesh efficiency, MASTA sign-off targets panel, planet bearing checks (items 16–22 from the proposal list).
- Replace the placeholder inputs with the real motor, rim and vehicle data.
