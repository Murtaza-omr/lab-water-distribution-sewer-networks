# LAB 70 — Test log (builder self-test)

المطور مرتضى / Developer Mortada · 2026-12-31 slot build.
Parent runs the 20-agent test after integration; this log is the builder
self-test only. iPhone rendering not verified by builder.

## Method
- Extracted all 3 inline `<script>` blocks; `node --check` on each: **pass**.
- Extracted the pure calculation block (`/*PURE-START*/…/*PURE-END*/`) and
  ran it headlessly in Node with default inputs and edge cases.

## Default-input KPI values (14, exact from compute())
| KPI | Value |
|---|---|
| Future population | 74,297.370 capita |
| Average demand | 154.78619 L/s |
| Peak-hour demand | 340.52961 L/s |
| Total simplified storage | 7,885.1014 m³ |
| Pipe velocity | 1.2732395 m/s |
| Hazen–Williams head loss | 5.8233421 m |
| Downstream pressure (DW) | 388.70485 kPa |
| Hardy–Cross residual Σh | −3.24e-7 m |
| Pump operating flow | 232.04774 L/s |
| Pump operating head | 58.461538 m |
| Outlet chlorine | 1.1782408 mg/L |
| Sewer Q/Qfull (d/D=0.6) | 0.67184020 |
| Peak wet-weather flow | 462.50000 L/s |
| Lift-pump starts | 16.363636 /h |

Supporting defaults: max-day 232.179 L/s; storage parts eq 5,015.07 +
fire 864 + emergency 2,006.03 m³; Re 634,083, Colebrook f 0.016028,
DW hf 5.297 m, pressure head 39.703 m; pump hydraulic 132.82 kW, shaft
177.09 kW, simplified NPSHa 5.67 m, tank fill 2.315 h; chlorine kT
0.62908 /day, residence 0.698 h, CT 49.35 mg·min/L (not disinfection
credit), flushing 1,130.97 m³ in 2.5 h; sewer Qfull 0.43417 m³/s,
Vfull 1.5356 m/s, solved d/D for 0.7 = 0.61649; I/I infiltration 12.5 L/s,
wet-well fill 100 s + drain 120 s = 220 s cycle.

## Checks (all pass)
- Defaults validate with zero invalid fields.
- Hardy–Cross converges in 3 iterations, Σh −3.24e-7 m; final flows
  [0.228138, 0.148138, −0.051862, −0.171862] m³/s preserve node demands
  B/C/D = 0.08/0.20/0.12 and supply A = 0.40 m³/s. Zero-flow initial pipe
  (Q₁=0) still converges (derivative guard), Σh −3.0e-5 m.
- Partial flow at d/D=0.5 gives Q/Qfull = 0.5 exactly and V/Vfull = 1
  exactly. Q/Qfull at d/D=0.938 = 1.075706 (the documented maximum).
  Target 1.05 solves to lower root d/D=0.87398 with two-roots flag;
  target 1.2 returns honest no-solution.
- Colebrook sanity: smooth pipe Re=1e5 → f=0.017990; laminar Re=1000 →
  f=64/Re=0.064.
- Pump operating point: Q=√((80−45)/(400+250))=0.23205 m³/s,
  H=58.4615 m. H₀≤static → no-intersection state (ok=false). Tank
  inflow<outflow → fill=null (never fills), drain 3.472 h.
- Pump capacity = inflow → wet well never drains (no drain/cycle/starts).
- CSV: SYNTHETIC sample parses (25 rows; avg demand 468.2 m³/h, peak 700,
  peak factor 1.4951, min pressure 382 kPa, avg 433.8 kPa, trapezoidal
  volume 11,380 m³ over 24 h). BOM + fully quoted file accepted.
  Rejected whole-file with bilingual reasons: non-numeric row, wrong
  header, non-monotonic time, negative demand, unterminated quote,
  extra column.
- Text checks: no API-key field, no external CDN/library, no provider
  mention; Sabouna name only «صابونة AI / Sabouna AI»; contacts @hd34,
  +17633422732, +447576061496 present; SYNTHETIC labelling in UI/export.

## Not verified by builder
- Real iPhone rendering/animation (parent/user verdict after publish).
- Live Sabouna general-question endpoint (code posts and shows server
  error/unavailable honestly; not called during build).
- 20-agent test (parent, after integration).

## 20-agent test (parent) + fix pass — 2026-12-31

Parent 20-agent result: **14 PASS, 6 FAIL** — agents 8 (CSV), 9
(dashboard/export), 10 (bilingual), 13 (mobile), 14 (validation),
16 (accessibility), plus minors. Fix pass applied to `index.html`
only (no publish, no LOG/schedule/queue edits); 20-agent retest is
the parent's to run.

### Fixes applied
1. **CSV source desync (critical):** `runCsv` snapshots `source` and
   the analysed text into `csvStats`; render, export and Sabouna read
   the snapshot, and editing the textarea without Analyse only shows
   a bilingual stale banner — it cannot relabel stale stats. Language
   switch no longer reparses the textarea. CSV export: null peak
   factor exports empty (not literal `null`); unit keys
   `csv_avg_demand_m3h`, `csv_peak_demand_m3h`,
   `csv_peak_factor_dimensionless`, `csv_min_pressure_kpa`,
   `csv_avg_pressure_kpa`, `csv_volume_m3`, `csv_span_h`,
   `csv_rows_count`; `credit` + `educational_only` (and lab/title/
   developer) rows added with proper CSV quoting. Negative `time_h`
   rejected bilingually. Non-finite CSV stats (avg/volume/peak
   factor, e.g. 1e308 rows) reject the whole file bilingually.
2. **Validation:** `clearResults()` also clears warn1–warn7 and
   exportStatus. `update()` finite-checks every computed output
   recursively; a non-finite result (denormal denominators such as
   inflow 1e-320 → infinite fill/cycle) shows a bilingual honest
   message and clears results instead of misleading starts/hour 0.00.
   Zero honest states still work.
3. **Accessibility:** `#sabInput` bilingual aria-label switching with
   language; csvFile input moved inside its label, `label.btn`
   `display:inline-block` + `:focus-within` visible outline;
   `#sabBtn` `aria-expanded` + `aria-controls="sabPanel"`, label
   switches Open/Close bilingually; Escape closes; closing (button,
   ×, Escape) returns focus to `#sabBtn` and never focuses the hidden
   input; `#sabClose` bilingual aria-label; `#sabMsgs`
   `role="log" aria-live="polite"`; `#sabPanel`/`#hcTable` aria-labels
   switch language; invalid inputs get `aria-invalid="true"` +
   `aria-describedby="invalidBanner"`, cleared when valid; chart
   canvases (dashboard/pump/pipe/sewer/CSV) get dynamic bilingual
   aria-labels with current key values on every render.
4. **Mobile:** `label.btn` inline-block with 44px min-height,
   `textarea.csv` font-size 16px (iOS zoom), `.kpi .kv`
   `overflow-wrap:anywhere`, language button `order:-1` first in the
   mobile nav.
5. **Bilingual strictness:** reference parentheticals are
   data-ar/data-en spans; event-log entries stored bilingual with
   timestamps and re-rendered on switch; exportStatus stored
   bilingual and retranslated on switch (fix-inputs message cleared
   once inputs are valid); hero redrawn on language switch even under
   reduced motion; server error shown with bilingual prefix + server
   text; export title/educational_only/csv_source and CSV header
   localized by current language with stable keys; chat `.msg`
   `dir="auto"`; chart8 x-axis «الزمن [ساعة] / time [h]» (not raw
   `time_h`); CSV rejection warning retranslates on switch.
6. **Minors:** wet-well inflow=0 shows distinct drain label
   (V/Qpump computable, cycle/starts «no refill», Sabouna likewise);
   greeting keyword word-boundary («which/this» no longer greet);
   canvas size cached in `setupCanvas` (resize only on dimension
   change, explicit clear so charts don't trail); KPI residual
   −0.0000 normalized to 0.0000 in `fmt`; roughness plausibility
   warning at ε/D>0.05 bilingual; sewer two-roots note also at
   target exactly 1.0 (`twoRoots: target>=1`, wording updated).

### Self-test after fixes (all pass)
- `node --check` on all 3 extracted inline scripts: pass.
- Pure compute defaults unchanged: pop 74297.37, peak-hour 340.53
  L/s, storage 7885.10 m³, HW 5.8233 m, pressure 388.70 kPa, pump
  232.05 L/s @ 58.4615 m, chlorine 1.1782 mg/L, Q/Qfull 0.67184,
  peak wet 462.5 L/s, starts 16.3636/h.
- Parser cases: negative `time_h` rejected bilingually; 1e308 demand
  rows and huge-volume case rejected as non-finite stats; zero-demand
  peak factor stays null (exports empty); SYNTHETIC sample unchanged
  (avg 468.2, peak 700, min pressure 382, volume 11380 m³).
- `solveDepth(1.0)` → d/D 0.81963 with `twoRoots:true`; wet-well
  inflow=0 → drain 54.545 s, cycle/starts undefined; denormal inflow
  1e-320 → fill Infinity in pure compute (caught by the new
  finite-check in `update()`); `fmt(-0.00001,4)` = `0.0000`;
  greeting: which/this/اسلام false, hi/hello/مرحبا/سلام عليكم true.
- Grep checks: `aria-expanded`, Escape handler, `:focus-within`,
  `textarea.csv` 16px, `order:-1`, `overflow-wrap:anywhere`,
  `aria-live="polite"`, unit CSV keys present.
- CSV snapshot verified by code inspection: the only writers of
  `csvSource` are Analyse/sample/file-load, all immediately followed
  by `runCsv` snapshotting into `csvStats.source`; textarea `input`
  handler only toggles the stale banner.
- Not verified: real iPhone rendering, live Sabouna endpoint,
  20-agent retest (parent).
