# AGENTS.md: Xenon

Read this before touching the slice reader (what Arena writes, and when), the rig (the
bank's law, the exposure, the chase's moments), the light pass (its inside test is the
one the harness holds every pixel to), or the light buffer's format.

## The idea

Every slice in the operator's Advanced Output is a xenon strobe head, and a lighting
desk's chase fires them. Each head is a capacitor bank charged through a resistor and
dumped through its tube when its step fires. Nothing is animated: the chase decides who
fires when, the capacitor how much light there is, the tube how long it lasts.

Three models in sequence, each in its own file:

- **The slices** (`SliceMap.{h,cpp}`): FFGL never tells an effect about Advanced Output,
  so the plugin reads the operator's saved preset, following
  `Preferences/AdvancedOutput.xml`'s `presetFile`, or the Preset File parameter, or a
  Rows x Columns grid. Re-read on mtime, because Arena writes it only at Save & Close.
- **The rig** (`Rig.{h,cpp}`): the chase's steps on the host's bar phase (the crossing
  interpolated inside the frame), an onset or a press; each head's bank
  `v <- 1 - (1 - v) e^(-T/RC)`, `E = q^2`; each flash's light `(E/tau) e^(-(t - t_f)/tau)`
  integrated over the frame's own interval in closed form.
- **The picture** (`Shaders.{h,cpp}`, `Xenon.cpp`): one quad per lit head (its bounding
  box, padded a pixel) drawn additively into an R32F light buffer; each fragment decides
  whether its pixel centre is inside the head's region by an even-odd crossing count over
  the head's edges (and its mask's) in an edge texture; then the clip and the light are
  composited in linear light (Fill, Outline, Gate).

Public at github.com/stoatworks-labs/xenon, released at **v0.1.0** on 2026-11-16.
**v0.1.1** adds the fleet's repeat-draw guard (a repeat of an instant redraws its light and
advances nothing), a follower fix for frames of no time, `ScopedGLState` round InitGL and
DeInitGL, a shell-free log folder, and five Arena-native presets (see *Arena-native presets*).
On macOS Resolume has only driven v0.1.1 through its REST API (the presets); v0.1.1 on
Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 5 presets exactly; the gate passed 8 checks and failed none (2 skipped), though the gate couldn't exercise the controls (nothing loaded into Preset File).

## Decisions taken without asking (the brief says decide and write it down)

- **`XN01`, `SW Xenon`.** The id was free across `~/Projects/resolume` and `~/dev`; the
  name is eight characters, well inside FFGL's unterminated sixteen.
- **`E = q^2`, not IDEAS.md's `q`.** IDEAS wrote `E0 (1 - e^(-dt/RC))`, which is the
  voltage (or the charge) fraction. A capacitor holds `C V^2 / 2`, so the energy is the
  square. The harness checks the square and its negative control is the unsquared law.
- **A head that has never fired is full**, and a new map (different regions) gives every
  head a full bank and puts the chase back at step 0. A re-read that finds the same
  regions is NOT a new map: Arena rewrites both files on every Save & Close, changed or
  not, and resetting the chase on each would be a visible glitch for nothing.
- **An onset or a press fires at the start of the frame that heard it**, so that frame
  shows it; a beat fires where it fell inside its frame (zoetrope's rule).
- **The camera is a 360-degree shutter**: a frame sees all the light in its own interval.
  There is no Shutter control: a strobe chase wants every flash seen, and the exposure
  then conserves light exactly (a flash summed over its frames is E, whatever tau).
- **The light buffer is R32F**, not RGBA16F. The light is one number per pixel; R32F is
  half the bytes of RGBA16F and holds it to float precision. RGBA16F was the first choice
  and was measured wrong: see the traps.
- **Hard edges.** A pixel is inside a region when its centre is. Arena crops a slice
  exactly, and a hard edge is what the harness can count. No antialiasing.
- **Alpha.** Fill and Outline make a lit pixel opaque as far as its light goes
  (`max(src.a, min(1, max(Colour x X)))`): a lamp in front of the clip puts light where
  there was none. Gate keeps the clip's alpha: lighting a surface adds no matter. Output
  premultiplied, as the input is taken to be.
- **Outline is inside the region**, a band of Width from its edge. Width is in
  composition pixels (the units Arena shows a slice in), turned into output pixels by
  the output's height over the composition's. Where the output's aspect is not the
  composition's (a layer squeezed in Arena) the band is still a distance in output
  pixels, so it is Width composition pixels vertically and not exactly horizontally. In
  Arena the effect renders at the composition's size, where it is exact. On a grid there
  is no composition and Width is output pixels.
- **Masks.** Invert 1 (Arena's default) shows the slice inside the mask, 0 outside. Read
  from the Advanced Output editor (it shades the inside as shown), NOT from a picture of
  Arena's output: see "Verified, and assumed".
- **Ignored in 0.1.0:** screen-level Output Masks and DMX fixtures/lumiverses (they are
  not slices of the composition; DMX fixtures sample the composition too and are a
  candidate for later), and disabled slices, screens and masks.
- **Identical regions collapse** to one head (every point within 0.01 composition pixel,
  same mask). unmaptest has a full-frame slice on each of Screens 1 to 4. LPP slicer
  proof B's two right-hand slices are 0.001 px apart and stay two heads.
- **Overlapping heads add** their light, as two lamps on one wall do.
- **Head order:** As Listed is Arena's panel order (screens in file order, each screen's
  slices REVERSED from the file, which lists them bottom-up); Left to Right and Top to
  Bottom sort area centroids.
- **Limits:** 256 heads and 8192 edges from a preset (more are dropped and logged). The
  grid is Rows x Columns, 1 to 32 each, up to 1024 cells, not capped at 256: a cell is
  four edges and a quad, and the SPEC's 256 is about presets.
- **Poll every 0.5 s of the plugin's own clock** (two `stat` calls), at once when the
  clock runs backwards or a setting changes. The file is read on the render thread and
  never in a setter or the constructor (jackpot's rule: Arena constructs every plugin at
  its startup scan). From v0.1.1 the constructor does touch the disk once, inside Resolume
  only: the first instance in the process runs `installBundled` (the Arena presets), whose
  logger `presetLog` opens the log itself so the line is not lost. Do not write that the
  constructor touches no disk.
- **Random** is Fisher-Yates per cycle of N steps on PCG's hash of (Seed, cycle): every
  head once a cycle, the order reproducible.
- **No host beat:** the plugin's own clock at the host's BPM (120 if none) drives the bar
  phase, so a host that never moves it still has beats.
- **A frame fires at most 64 steps.** More is a seek or a stall, not music.
- **Colour is FF_TYPE_RED/GREEN/BLUE**, which Arena shows as one colour picker (tinsel's
  "Colour", "Colour_Green", "Colour_Blue"); taken as sRGB codes and decoded.

## The traps actually hit

- **A frame of no time makes the light zero, by design.** The exposure covers (t0, t1], so
  a draw at the instant already drawn integrates over nothing and shows no light. Resolume
  draws each instant two or more times (preview, output, thumbnails) at the same SetTime,
  so before v0.1.1 every second draw of a frame was dark and the preview and output
  disagreed on flashes. **The repeat guard in `ProcessOpenGL` is load-bearing here, not
  tidiness**: a host time that moved by under `kRepeatSeconds` (0.0005) and not backwards
  is a repeat, for up to `kMaxRepeats` (8) in a row (more is a stopped clock, and every
  draw counts again). A repeat redraws the last exposure and advances nothing: not the
  clock or its vote, the audio, the beat, a pending Fire (a press between two draws of one
  instant waits for the next instant), the chase or any bank. A map change on a repeat
  zeroes the exposure, sized to the new heads. Never let a
  repeat reach `rig.Advance`/`rig.Exposure`.
- **The onset followers snapped on a frame of no time.** `coefficient()` returned 1 for
  dt <= 0, a whole release in no time: the kick dropped to nothing and the onset floor
  reset, so repeats made Onset fire 40 flashes for 34 kicks. Now only the very first frame
  (nothing to filter from) snaps; after it, dt == 0 is no change. `--follower` (no GL)
  holds it, with `Analyser::snapOnNoTime` as its negative control.
- **SliceMap polls from ProcessOpenGL, never the constructor.** Every 0.5 s of plugin time
  it stats the preset and re-reads the small `AdvancedOutput.xml` pointer; the preset
  itself is re-read only when it changed. The poll runs on repeats too (it is keyed to
  plugin time, which a repeat does not move).
- **InitGL left the host's vertex array and array buffer at 0** (compiling through ffglex
  and building the quad). InitGL and DeInitGL now run inside `ScopedGLState`, as
  ProcessOpenGL already did; `--state`'s second check binds a host VAO, buffer, texture,
  blend, viewport and clear colour round them.
- **The log folder came from `mkdir -p '<path>'` through `std::system`**: milliseconds in
  a constructor and broken by a quote in `$HOME`. `Diag.cpp` makes it with mkdir(2) one
  component at a time; `--diag` checks it under a path with a quote in it.

- **RGBA16F truncates on this Mac's GPU.** With the light buffer RGBA16F, every measured
  light came back LOW, by up to 9e-4 relatively, and a long flash summed over 600 frames
  came out 3.7e-4 short: half a half-float ULP on average. That is round-toward-zero, not
  round-to-nearest; GL leaves the rounding of a conversion to half to the implementation.
  The checks had been written with a 2^-11 tolerance (one round-to-nearest) and failed. A
  tolerance of one whole ULP would have passed, but R32F removed the cause, halved the
  buffer, and took the worst error to 3.5e-6.
- **An OBJECT library linked to an OBJECT library** gives its objects only to that
  library, never to that library's consumers: `xenon_core` linking `xenon_slices` left
  the bundle with undefined `MapSource::Poll`. The bundle and the harness name
  `xenon_slices` themselves.
- **`std::vector< int > perm( size_t( n ) );` is a function declaration** (the vexing
  parse); clang said so as a warning and then failed on the subscripts.
- **Arena writes the preset only at Save & Close**, and moves the pointer's mtime on
  every Save & Close even when nothing changed (measured, SPEC-xenon.md). So the plugin
  re-reads on mtime, and `MapSource::Poll` compares the new regions with the old before
  calling it a change.
- **The XML lists a screen's slices bottom-up**: Arena's panel shows the reverse.
- **A `<Polygon>`'s `<InputRect>` is only its bounding box**; the shape is the
  `<InputContour>`. A circle mask is `CCCC` with twelve points (an anchor and two
  controls per segment, the next anchor wrapping).
- **A slice's InputRect is already rotated**: unmaptest's Slice 3 at -3.107 rad has its
  first corner, its own top left, at the composition's bottom right. Nothing assumes an
  axis-aligned rectangle.
- **The even-odd test's crossing side is not a mutation target.** Counting crossings to
  the left of a point instead of the right gives the same parity for any closed polygon
  (the line crosses it an even number of times), so `p.x < ...` -> `p.x > ...` is an
  equivalent mutant everywhere off an edge. The mutants used flip the straddle test and
  the crossing's height instead.
- **The harness must never read this Mac's Documents.** Every check points the plugin at
  a Documents folder that is not there (`kNowhere`) unless it builds a scratch one, so a
  run does not depend on what Arena has active.
- **`InsidePolygon` (CPU) pairs edges in the shader's order** (point i to i + 1). It is
  not what the harness checks pixels with (that is a winding number), but it is the
  plugin-side statement of the same test, and the same form keeps the two comparable.
- **oxbow is not built in `~/Projects`**, and `~/Projects` is read-only reference. verify
  used a copy built in the session's scratch directory (`OXBOW=...`).
- **Driving Arena with computer use** (step 5): Arena's menus ignore the accessibility
  press, so it took full-screen control and real clicks; a half-scale screenshot's
  coordinates have to be doubled; LogiPluginService and Chrome steal focus between
  batches.

## Verified, and assumed

Verified offline, on this Mac (M4 Max, and Apple's software renderer at 320x180):

- the reader on all four presets and the 7.28.1 save, to the corners Arena wrote (1e-12);
  the circle mask's 64 points to an independent evaluation of its four cubics;
- the pointer, the override, the Avenue fallback and the three ways to end on the grid;
- the re-read within one poll interval, nothing read while nothing changes, and an
  unchanged Save & Close leaving the chase running;
- the bank's law over dt/RC from 0.13 to 4 (3.5e-6), a flash's light over all its frames
  (to the stated tail of the light below kDark), the frame-to-frame fall e^(-T/tau);
- every head's light on every frame of 24 beats at 128 BPM, for every pattern, both head
  orders, and Random's cycle and Seed;
- every pixel of every head, lit alone, on every map and the grid, Fill and Outline;
- alpha in all three looks over opaque, half and clear clip; a resize keeping the
  banks; the host's GL state.

Added for v0.1.1 (2026-12-05, same machine; `tools/verify.sh` all green, oxbow and the
Arena presets step included):

- `--repeats` (3 checks): each frame drawn three times at the same host time against once,
  on Eighth Beat with a 2 ms tube, Beat with a 50 ms tube and Fire every 37 frames, and
  Onset on the harness's kicks: 0 frames differ, every repeat draw equal to its instant's
  first, every flash and step counted once. v0.1.0's code: 284 and 470 repeat draws
  differing from their instant's first, and Onset 40 flashes for 34.
- `--follower` (2, no GL, also under `--offline`): a latched kick survives a frame of no
  time; 300 frames of kicks give the same onsets on the same frames with a no-time frame
  after every frame (v0.1.0: 42 against 51).
- `--diag` (2): the first constructor under 2 ms and touching no disk outside Resolume;
  InitGL makes the nested log folder under a path with a quote in it.
- `--clock` (2, real time, about 2.5 s): milliseconds an hour in (Resolume) and seconds
  from 0 (a harness), each instant drawn twice on the wall's pace: the switch from the
  wall clock to the host's takes no step on its frame, at most one step a frame. A
  regression guard: v0.1.0's code passed it too.
- `--state` is 2 checks (was 1): the second wraps InitGL and DeInitGL.
- verify.sh's **Repeat draws** step: `--film 240` against `--film 240 --repeat 3`, byte
  for byte, on Eighth Beat Bounce and on Onset with `--kicks`.
- verify.sh's **Arena presets** step (the kit's `build . --check`).
- **In Arena 7.29 on macOS**, through its REST API: it loaded, all five presets are listed
  and each recalls exactly (`arena_presets.py check`), and each was drawn there as a still
  on a test picture (`arena_presets.py shots`). The stills landed between flashes, so they
  show Room Light, not a flash: do not describe a preset from them. None was watched
  moving.

Assumed, not verified:

- **Which side of an Input Mask Arena shows.** The editor shades the inside for Invert 1;
  the plugin follows that. Step 5's result is under "In Arena".
- **Windows.** v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 5 presets exactly; the gate passed 8 checks and failed none (2 skipped), though the gate couldn't exercise the controls (nothing loaded into Preset File). The Documents folder through `SHGetKnownFolderPath`, `_wfopen` and
  `_wstat64`: MSVC compiled them clean, with no warnings, on ci.yml's first run
  (2026-11-16). Running them is under "In Arena".
- **Avenue** writes the same files under `Resolume Avenue`. Not seen; the path is
  Arena's with the product name changed.
- **A preset Arena wrote in another version.** The fixtures are 7.27.1 and 7.28.1 saves.

## Would this hold on another rasteriser, at another raster?

- **The inside test** is float32 in output pixels. The harness leaves out pixel centres
  within 1e-3 px of a boundary: four float ULPs at 2048 to 4096 px, so it holds to 4K.
  The software renderer at 320x180 passes it to the pixel. Pixels exactly ON an edge
  (output_map_1's trailer meets y = 112.5 at 1280x720) are left out and counted; the
  half-open rule decides them, the same way, on every rasteriser.
- **The light values** are R32F; the remaining error is GLSL's `pow` in the sRGB curve.
  The tolerance allows 64 float ULPs for the round trip; Apple's GPU and software
  renderer use 3.5e-6 of 7.9e-6. A GPU whose `pow` is worse than that would fail
  `--charge` without being wrong: GLSL 4.10 only promises `pow` "inherited from
  exp2(y log2 x)". If that happens, measure it and widen with a reason, do not guess.
- **R32F as a blended render target** is core in desktop GL 4.1 (float blending is only
  missing in GLES), on macOS, Mesa and Windows drivers alike.
- **The chase's moments** come from the host's float bar phase. Its rounding moves an
  interpolated beat by up to 2^-24 x 240/BPM s; `--chase` carries that term, and it
  dominates the tolerance (worst measured 0.14 of it).
- **At another raster:** every picture check runs at 1280x720 and 320x180, and the resize
  check goes from each to about half. Nothing in the plugin depends on the raster but the
  geometry, rebuilt on any change.

## The negative controls and mutants

`xntest --negative`, 18 wrong models (16 before v0.1.1), each required to fail its check:

| check | wrong model |
| --- | --- |
| reader | every duplicate kept (unmaptest gives 7) |
| reader | a slice's corners replaced by their bounding box |
| reader | heads in the file's order, not the panel's |
| reread | only the pointer watched (a preset rewritten alone is missed) |
| charge | `E = q`, the unsquared law |
| charge | the bank charging through 2 RC |
| charge | a press's flash at the end of its frame |
| chase | a beat's step at the start of its frame |
| chase | step k lights what step k - 1 should |
| inside | the head's whole quad lit (its bounding box) |
| energy | the light at the frame's end times its length, not the integral |
| audio | the onset detector unprimed (deaf for the first kicks) |
| audio | an onset's flash at the end of its frame |
| alpha | the clip's alpha passed through under Fill and Outline |
| resize | a new raster empties every bank |
| cues | every control ramps |
| repeats | every draw advances, a repeat of the same host time included (`kHookNoRepeatGuard`, v0.1.1) |
| follower | a frame of no time snaps every follower, a whole release in no time (`snapOnNoTime`, v0.1.1) |

`tools/mutate.sh`, 15 one-character mutants, all caught (13 on 2026-11-09, the last two
added for v0.1.1, all 15 on 2026-12-05):

| where | mutant | caught by |
| --- | --- | --- |
| GLSL light | the straddle test `!=` -> `==` | --inside |
| GLSL light | the crossing's height from `p.y + a.y` | --inside |
| GLSL light | Outline's band `Band + Band`, not `Band * Band` | --inside |
| GLSL light | the mask mode drawn as the light, `extra.y` -> `extra.x` | --charge |
| GLSL composite | Gate's `Room * lamp` | --alpha |
| GLSL composite | Fill's lamp subtracted | --alpha |
| Rig.cpp | `E = q + q` | --charge |
| Rig.cpp | the beat's place from `boundary + p0` | --chase |
| Rig.cpp | a frame's catch from `t0 + f.time` | --energy |
| SliceMap.cpp | y multiplied by the composition height | --reader |
| SliceMap.cpp | collapse only when x differs | --reader |
| Xenon.cpp | the map not flipped to GL's y up | --inside |
| Xenon.cpp | Outline's Width scaled the wrong way | --inside |
| Xenon.cpp | a repeat draw taken for a new instant, `<` -> `>` | --repeats |
| Audio.cpp | a frame of no time snaps the followers, `return 0` -> `return 1` | --follower |

## The sweep's honest list

`tools/sweep.py` finds all 19 swept controls live (Audio is the input Threshold is swept
through). With every context dropped (`--bare`), five go dead, each because it acts only
with another set: **Threshold** (needs Trigger Onset and music), **Seed** (Pattern
Random), **Width** (Look Outline), **Rows** and **Columns** (Slices Grid). Recharge stays
alive bare: on unmaptest's four heads a slow Recharge leaves a bank short after 2 s.

## Shape of the code

- `source/SliceMap.{h,cpp}`: the preset reader (a small XML reader of its own: entities,
  comments, CDATA), the grid, head order, the Documents folder, `MapSource`. No GL.
- `source/Rig.{h,cpp}`: the chase, the banks, the exposure. No GL.
- `source/Controls.{h,cpp}`: the parameter table and every conversion to physical units.
- `source/Shaders.{h,cpp}`: the two passes; `Assemble()` is the one place a fragment
  shader's order is written (`tools/glslc.sh` mirrors it).
- `source/Xenon.{h,cpp}`: the plugin: clock, audio, map, rig, geometry, the passes.
- `source/Audio`, `PassBuffer`, `Diag`, `GLState`: the fleet's, adapted.
- `tools/xntest/main.cpp` (the host, clips, PNG, pipe; `--repeat N` draws every frame N
  times at the same host time, with `--film`, `--pipe` and `--out`) and `checks.inc` (the
  checks, the independent models, the negative controls, the bench).
- `source/ArenaPresets.{h,cpp}`: the fleet kit's installer, vendored: Resolume's preset
  folder, once per process, only inside Arena or Avenue.
- `presets/arena.json` (the five presets, by hand), `presets/arena/` (the XML the kit
  builds from it, committed), `presets/arena-schema.json` (the control list harvested from
  Arena), `cmake/ArenaPresets.cmake` (compiles the XML in).
- `tools/slicedump`: prints what the reader finds in a preset (`--active` for this Mac's).

## In Arena (2026-11-16: 7.29.0 on this Mac, 7.27.1 on win-lab)

Recorded in README's Status. Two things a later session needs:

- **The fleet's Arena gate cannot see the light.** plugin-bench's arenaprobe grabs
  Arena's clip thumbnail, and that thumbnail never shows Xenon's light: at the defaults
  it is 0 pixels from the bare input, and Fire, Pattern All on Eighth Beat, Recharge 0
  and Decay 1 with the clip disconnected left it at Room Light alone. The light is an
  exposure (what a head gave off since the last render, `dt = now - lastNow`), and the
  thumbnail is most likely a render at a time the instance has already rendered, so it
  catches none. A screen capture of win-lab's Composition Monitor (a scheduled task
  running as the logged-on user) showed the heads lit. So `arena/expect/xenon.json`
  marks the 16 light-only controls `inert` with that reason and measures Opacity
  (under Room Light 0) and Room Light: 10 passed, 0 failed on 0.1.0.
- **Arena hands the effect a composition-sized frame.** The clip's Transform comes first
  in its chain, so on this Mac a 1280x720 clip in a 1920x1080 composition got outlines
  across the whole composition, where the slices are, not only over the clip.

## The browser demo (2026-11-16)

https://xenon-demo.stoatworks-labs.com/, from `demo/`, deployed by `wrangler.toml` (a
Worker route: the zone is at Cloudflare's 100 custom domains, so `xenon-demo` is a proxied
AAAA `100::` record made through the API) and `.github/workflows/deploy.yml` on every push
to main.

- **The GPU half is the plugin's.** `demo/shaders.js` is spliced from `Shaders.cpp` by
  `demo/tools/check_shaders.py --write`; the same script (run by `tools/verify.sh`) fails
  if a character drifts, if `Assemble()` or InitGL join the pieces differently, if
  `render.js` stops joining them the same way, or if a preset in `demo/presets/` stops
  being byte-identical to its fixture in `tests/presets/`. WebGL2 needs
  EXT_color_buffer_float and EXT_float_blend for the R32F light buffer; without either the
  page stops and says so.
- **The CPU half is a port, and only a reader checks it.** From v0.1.1 it carries the
  repeat guard too (the page draws each frame once, so it should never trip). `demo/port.js`: Controls.cpp
  whole, Rig.cpp whole (less the hooks), SliceMap.cpp's reader, grid, order and SameHeads
  (not the file side: Documents, the pointer, stat), and Xenon.cpp's CPU half (clock with
  declared seconds, the beat, the frame, geometry, quads, colour). It was compared once
  with the C++ when written: a scratch printer linking Controls.cpp, Rig.cpp and
  SliceMap.cpp against the same printout from port.js, over every control row and
  conversion, HashInt and HeadsForStep, the five fixture presets (whole, cut in half, and
  with a BOM), the grid, three orders, and nine 900-frame rig runs with a jittery clock, a
  stall, a restart and Fire presses. 8618 lines: every count, index, name and error
  message the same, every float the GPU is handed (the exposures) equal, and every
  double within 3e-13 relative (clang fuses multiply-adds, and V8's exp and pow are not
  Apple's). That comparison is not in the repository and nothing repeats it.
- **What the page stands in for**: Arena's saved Advanced Output is a choice among the
  fixture presets (or none, which is the plugin's grid fallback); Preset File is a file
  picker read in the page; Resolume's BPM and bar phase are a tempo menu and the page's
  clock; the composition takes a non-16:9 map's shape. No audio: Audio is not on the
  panel, Onset steps only on Fire, Threshold does nothing. Seed is 0–99 of 0–9999. Every
  gap is listed on the page.
- **Photosensitivity**: a warning at the top of the page, and nothing is mounted until
  Start. The panel's defaults are the plugin's (one slice a beat, white). The page's
  presets keep every head at or under two flashes a second at 120 BPM on its maps (the
  guide's "strobe that dies away", sixteen a second, is left out); the line under the
  picture gives the busiest head's rate and a caution past three a second.
- **Traps**: headless Chrome has no WebGL2 without SwiftShader (`SHOT_GL=1` for
  cdpshot), which does have EXT_float_blend. At the default 2 ms Decay a flash lands in
  one frame, so a screenshot of a running page almost never catches one: pause, press
  Fire, then Step (the press fires at the start of a frame that, paused, has no length,
  and the Step's frame catches the whole flash). The kit's Composition select sets
  `undefined` for an id it does not know, so the page's map-shaped entry has a listener
  of its own that puts its size back.

## Arena-native presets (v0.1.1)

Five presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): Beat Chase (the
defaults), Bar Hit, Outline Bounce, Blackout Reveal and Warm Build. Each sets Pattern,
Trigger, Recharge, Decay, Intensity, Colour, Look, Width and Room Light. The `keep` list
leaves the rig and the audio alone: Audio, Threshold, Slices, Preset File, Order, Rows,
Columns, Seed and Arena's Opacity (Fire is a button and is not stored). Ledger keyed `XN01`.

- **They flash.** They were chosen to stay at or below 2 flashes a second per area and
  0.5 Hz full-field at 120 BPM (Trigger Beat or Bar; the only Pattern All is on the
  Bar). Keep any new one there, and keep the guide's warning that Quarter/Eighth Beat and
  Onset flash much faster.
- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake` compiles that in, so
  commit both: verify.sh's "Arena presets" step fails when the XML is not what the JSON
  says. `arena_presets.py harvest` re-reads the control list from a running Arena into
  `presets/arena-schema.json`.
- Values in the JSON are Arena's 0..1 slider positions for Recharge, Decay, Intensity and
  Width (geometric or linear, `Controls.cpp`): Recharge 0.5663 is 0.25 s, Decay 0.2943 is
  2 ms, Width 0.5396 is 12 px.

## Not done

- No OpenFX port, no Preset control (the presets are Arena-only).
- No reply to the viewer who asked for it.

## Open design questions

- DMX fixtures as heads (they sample the composition, as slices do).
- A Shutter control, for a camera that misses flashes on purpose (zoetrope has one).
- Whether a Polygon slice's InputRect bounding box ever disagrees with its contour in a
  way Arena itself uses (it does not here).
