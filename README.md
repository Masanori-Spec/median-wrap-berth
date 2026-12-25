# MedianWrapBerth · seamless median-filter apron planner

[配布ZIPをダウンロード](./MedianWrapBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A tiny offline tool for pixel-art tiles and miniature repeating material swatches. A median/percentile filter sees the neighboring tile across a repeat seam, but GEGL's Median Blur operation offers Clamp and None, rather than a periodic boundary. Manually expanding every edge by the whole radius always suffices mathematically, but can waste working pixels and produce many different manual recipes.

MedianWrapBerth finds the smallest total **temporary apron area** that reproduces the exact periodic-filter RGB output, subject to a limit on distinct left/right/top/bottom apron recipes, individual canvas limits and optional locked side widths. Its independent GIMP 3 adapter then checks the actual filter result before emitting an accepted derivative folder. Source pixels are not retouched or resampled. This is not texture synthesis or mip-border generation.

## Quick start

Use Python 3.10+ (stdlib only for planning and PNG export). GIMP 3 with its standard local Python batch interpreter and command `gimp-console` is needed for the native guard, not for the planner. Pillow is needed only for optional PNG import. Everything runs locally, without accounts or web services.

    python3 median_wrap.py plan examples/main.spec.json my-plan.json --native-safe
    python3 median_wrap.py export examples/main.spec.json my-plan.json model-output
    python3 native_guard.py apply examples/main.spec.json my-plan.json verified-output

Both output names must be new; do not overwrite source. `plan` exits 3 with an infeasibility receipt, 2 with invalid input. `export` gives model-only PNGs. `apply` recomputes and verifies the exact plan, applies actual Median Blur to the full-radius periodic apron, selected apron and direct Clamp input, checks the full and chosen crops against the model, and reopens every selected XCF. A mismatch refuses the entire requested output folder. Direct Clamp is a diagnostic path; model-vs-native differences there are recorded separately. The accepted `native-output.png` is the central RGB crop.

For GIMP 3.0.4, prefer `--native-safe`: it excludes a single-column processing canvas with nonzero radius and height ≥3. This is a conservative guard derived from actual native disagreement, not a claim that all such images fail or that other versions are free of issues. The mathematical optimum without that restriction is available by omitting the option. Even native-safe plans still require actual verification.

    python3 median_wrap.py import-png original.png

Copy the printed array into a tile's `rows` field. Import accepts only single-image RGB8 PNG, no alpha/palette/ICC, either sRGB-tagged or untagged (assumed sRGB); no implicit profile conversion. The original manifest always contains explicit RGB byte codes, not paths.

## Manifest and workflow

See `examples/main.spec.json`. Schema `median-wrap-1`, 1–8 tiles, side lengths 1–32, radius 0–3, shapes square/circle/diamond, percentile 0/25/50/75/100. Each row is a string of six hex digits per pixel (sRGB RRGGBB); equal length. IDs are unique safe names. `recipe_limit` limits distinct exact (L,R,T,B) tuples, including zero. `canvas_limit` = maximum padded width and height (up to 38). `pad_lock` is four integers 0–3 or null, in L,R,T,B order. A lock is exact, not a minimum.

Each tile export contains:
- source.png: unmodified source
- apron.png: periodic copy rectangle (the source begins at x=L, y=T)
- naive-clamp.png: model-only unpadded filter result
- reference.png: periodic reference
- native-naive-clamp.png: actual unpadded GIMP diagnostic (native only)
- apron-filtered.xcf: actual GIMP result on padded canvas, visible filtered layer and hidden raw apron (native only)
- native-output.png: exact cropped derivative (native only)

The XCF is a useful inspection asset, not a live editable filter stack. To repeat manually, open apron.png in GIMP 3, choose Filters → Blur → Median Blur, matching radius/neighborhood/percentile, Clamp edge handling, high precision off. Keep opaque data and built-in sRGB/U8 nonlinear. Crop at (L,T) to original dimensions; use native-output.png to avoid a manual crop. Do not add another blur after cropping unless you repeat the periodic procedure.

## Exact model and optimization

For original W×H opaque RGB, sample positions outside the tile use x mod W, y mod H. For a finite apron, first clamp coordinates to [-L,W+R−1] and [-T,H+B−1], then wrap. For radius r, square uses max(|dx|,|dy|)≤r, diamond |dx|+|dy|≤r, circle dx²+dy²≤(r+0.5)². The kth order statistic of each RGB channel is selected independently, k=max(1,ceil(N×percentile/100)). Pixel values are compared exactly, including unprotected/interior pixels. A radius-sized apron on every side contains every required sample. Wider-than-radius pads can only help share a recipe or meet an explicit lock, so the finite search caps each side at max declared radius/lock, ≤3. Never assume adding one pad pixel preserves equality: the 2×2 counterexample in examples/nonmonotone.json shows a larger apron can fail.

Enumerate all at most 256 tuples. For each tile test every edge pixel whose neighborhood reaches beyond its padded rectangle; interior samples are identical by construction. Test canvas/lock/native-safe restrictions. For each nonempty subset, compute its minimum-sum common feasible recipe. A subset partition DP then minimizes total extra allocated pixels Σ[(W+L+R)(H+T+B)−WH] under the recipe limit, then fewer recipes, then a stable lexicographic tie-break. It is exact only in this scope. Total allocated pixels is not actual runtime or RAM consumption. Native-safe is a deliberately restricted feasible set, so mathematical and GIMP-safe optima may differ.

## Evidence / sources

- [GEGL Median Blur operation](https://www.gegl.org/operations/gegl-median-blur.html)
- [GEGL upstream median-blur implementation](https://raw.githubusercontent.com/GNOME/gegl/master/operations/common/median-blur.c) (public source inspected: supported policies, circle outline, percentile rank and U8 binning; independently implemented mathematics, no copied source)
- [GEGL buffer abyss policies](https://www.gegl.org/abyss_policy.html) (buffer Loop policy exists, but median-blur exposes only Clamp/None)
- [GIMP 3 drawable filter construction](https://developer.gimp.org/api/3.0/libgimp/ctor.DrawableFilter.new.html), [config update](https://testing.developer.gimp.org/api/3.0/libgimp/method.DrawableFilter.update.html), [merge filter](https://developer.gimp.org/api/3.0/libgimp/method.Drawable.merge_filter.html)

Actual native version GIMP 3.0.4, headless. All assets in examples are synthetic. Calibration includes all supported operation settings, especially single-column and radius larger than tile; diagnostic deviations remain visible. See examples/oracle_report.json, examples/calibration/calibration.json, and per-case native-report.json. Review OVERVIEW.pdf.

    bash tests/verify_release.sh /new/absolute/proof-dir

Limitations: no alpha/partial opacity, wide-gamut/profile conversion, grayscale/palette, HDR/high-precision, off-canvas layer, masks, multi-filter chains, larger radius or tiles, arbitrary source XCF edits, or runtime/quality claims beyond exact static RGB codes in this bounded operation. Exact periodic filtering is not a guarantee of visually seamless source textures. GIMP GUI, other GIMP/GEGL versions and operating systems, and real customer artwork are not tested. No publication or paid services. MIT applies to original project code/assets only; GIMP, GEGL, Pillow retain their own licenses.

### Measured calibration
Main batch: 6 tiles, three recipes, 225 added pixels versus 506 for each tile's full-radius apron (55.5% less temporary apron area), 90 pixels differ under direct Clamp. The locked fixture is feasible with two recipes and infeasible with one. Across main/locked/micro, 39 actual filter runs and 1,635 cropped RGB pixel comparisons (all match), 13 selected XCF reopen checks. Independent random and fixture tests in both modes: 71,798 explicit apron checks, 650,038 independent RGB pixel evaluations, and 3,044 partitions. A separate native nonmonotone witness matches full with (0,0,1,0) and fails with (0,1,1,0).

Calibration of 180 native filters / 2,700 crop pixels found seven direct Clamp cases (16 pixels), all on width-one, height-five inputs. The model-optimal C18 (0,0,0,1) was actually refused. The explicit native-safe C18 plan (0,1,0,1) adds 7 pixels instead of 1, passes both reference and chosen native checks, and retains two naive-clamp mismatches in the diagnostic receipt. It is protected by the same strict gate. No claim that the implementation of all native versions behaves identically.
