# GraphicsClipReceipt

[配布ZIPをダウンロード](./GraphicsClipReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free offline regression and bounded repair planner for Java Graphics2D rectangular user clips, positive dyadic transforms, child graphics contexts and actual synthetic raster painting. Keep clip geometry, user bounds, visible device pixels and shared-image changes distinct.

## Why

A setClip replacement can reopen pixels that clipRect would leave excluded; in a 12×12 synthetic image with user clip (2,2,4,4), intersecting (4,4,4,4) allows 4 pixels, while replacing allows 16. Translating or scaling after setting a clip changes the clip's user-space coordinates and rounded getClipBounds even when the device-space coverage is unchanged. Empty explicit clip, positive clip outside the image, and null user clip can all behave differently. Graphics.create() or create(x,y,w,h) creates a child state, while both contexts still paint the same image. Clearing or replacing the child's user clip can paint beyond its parent's user clip; disposing restores use of the parent's state, not the earlier image. This is a local paint-state diagnostic, not a security boundary or renderer guarantee.

The standard API supplies these individual operations. This tool preserves explicit intermediate observations across alternative sequences, measures real BufferedImage pixels against mathematical device intervals and independent rational reverse coordinates, searches the smallest permitted edits, and exports replayable evidence. Different from SVG inset clipPath conversion, PDF text stencil clipping, affine order diagnosis without clip state, and compound border paint. No actual asset, GUI, or image import.

## Quick start

Linux OpenJDK 21.0.13.1 and Python 3 stdlib, tested with Debian OpenJDK 21.0.13.1/Python 3.12.16 headless and synthetic 12×12 TYPE_INT_ARGB only. No packages or network. The runtime version gate and raw/native comparison both apply. Use new paths.

```sh
python3 -B graphics_clip.py plan examples/01-intersect-not-replace.json --out receipt.json --export replay
python3 -B graphics_clip.py check examples/01-intersect-not-replace.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir actual
cmp replay/Main.final actual/Main.final
cmp replay/Main.evidence.json actual/Main.evidence.json
```

日本語（配布ZIP内: README.ja.md） · Validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE). 59 examples and prepared walkthrough. Main.final is canonical ASCII JSON plus LF, not an image. Canvas rows use . for white and R/G/B/Y for fixed opaque palette. Masks use 1 covered, . uncovered. Pixel ID y*12+x.

## Contract v1

1–4 synthetic fixtures each `clip` null or [x,y,w,h] initially at identity and `color` 1 red,2 green,3 blue,4 yellow. Rect arguments x/y -16..16, widths/heights 0..24; canvas fixed 12×12. Steps 1–8 each old and 1–5 distinct allowed choices (candidate baseline index0). Views 1–60, id, fixture, stage (0 initial), metric (trace field or state for full row), target old/candidate hard lock or soft tie-break. At least one hard observation.

Operations (`{"op":"...", "args":[...]}`):
- `set_clip` replaces user clip; `clip_rect` intersects it; `clear_clip` sets native null. `set_device_clip` is a tool wrapper: transform the given device-space rectangle back through the current inverse and call setClip(Shape). With fixed positive integer scales only, this uses exact dyadic coordinates.
- `translate` dx,dy -16..16; `scale` sx,sy each 1 or 2; `reset_transform` identity, no rotate, shear, negative/zero scale or arbitrary matrix. Current cumulative scale at most 2^8.
- `push` uses create(), `push_region` uses create(x,y,w,h), which translates the child and intersects its user clip. Stack max depth4, `pop` dispose child then use parent. Guard on invalid stack action.
- `color` one of four opaque colors; `fill` actual fillRect plus independent cloned-state scratch mask; `probe` scratch mask only (does not alter shared live image). `noop`, `restart` dispose all graphics and restore fixture/white canvas (new epoch).

Each context records current transform [sx,sy,tx,ty]; `device_clip` is normalized user clip geometry transformed to device coordinates, separate from image extent; `user_clip_q256` scaled by 256 (exact for supported transforms) and `user_bounds_int` from actual getClipBounds for positive clips. `clip_state` is none(null), empty or positive. Empty shape origin and zero dimension aspect are normalized to [0,0,0,0], because native empty representations can vary; no assertion about raw empty getClipBounds coordinates. A positive user clip may lie partly or fully outside the fixed device extent. `clip_shape_mask` samples actual getClip at inverse-transformed pixel centers; `effective_mask` renders a large rectangle on a fresh scratch image with the actual transform/clip. Both compared to independent model and live canvas operations. `ancestor_mask` is the immediate parent's user clip intersected with canvas (not a cumulative ancestry invariant). `ancestor_escape_ids` and `paint_outside_ancestor_ids` indicate child coverage/paint outside this parent's user clip in synthetic drawing. All are drawing diagnostics only. `last_fill_ids` is scratch execution coverage and `canvas_changed_ids` is actual live changed pixel set. Same-color repaints may leave bytes unchanged.

Planner minimizes changed choice sites, then changed baseline observation count, then lexicographic choice vector. Fully evaluate first feasible edit depth. Cap default/max 10,000; insufficient cap, unknown model/native mismatch, unsupported runtime, infeasible alternatives => HOLD/no recipe. Known stack guard is modeled outcome with no mutation; require status if relevant. Exit 0 match/repair, 3 HOLD, 2 invalid input/output; no existing files overwritten.

Scope: synthetic opaque indexed colors, direct fillRect, rectangular clips and exact positive dyadic scales, integer translations and fixed offscreen device. No arbitrary shapes, transforms, alpha blends, antialiasing, rendering hints, image assets, user data, display/printing, GUI callbacks, threading, real window visibility, security guarantees or other rendering pipelines. Observed pixel/coordinate behavior is limited to this runtime/configuration. No JDK source copied.

Primary references:
- [JDK 21 Graphics](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Graphics.html) (create, clipRect, setClip, dispose, user/device clip)
- [JDK 21 Graphics2D](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Graphics2D.html) (transform and clip)
- [JDK 21 AffineTransform](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/AffineTransform.html) (inverse and concatenation).
