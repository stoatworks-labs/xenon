# xenon

Every slice in the operator's Advanced Output a xenon strobe head, fired by a lighting
desk's chase, for Resolume Arena/Avenue, as an FFGL effect. C++/GLSL, CMake MODULE →
universal `.bundle` (macOS) + Windows `.dll`. MIT. ID `XN01`, display name `SW Xenon`.

Read `AGENTS.md` before touching the slice reader (what Arena writes, and when), the
rig (the bank's law, the exposure, the chase's moments), the light pass (its inside
test is the one the harness holds every pixel to), or the light buffer's format.
The design is `~/Projects/resolume/specs/SPEC-xenon.md`.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (writes into Arena's Extra Effects)
- Render offline: `./build/xntest --out /tmp/frame.png` (unmaptest's fixture, the
  defaults at 120 BPM on the harness's stripes, 150 frames in)
- The frame a beat lands on: `--frames 152` (the beat at 2.5 s is caught by the frame after it)
- Another map: `--preset tests/presets/output_map_1.xml`, `--preset grid` (Rows x
  Columns), `--preset active` (whatever this Mac's Arena has active)
- What the reader finds in a preset: `./build/slicedump FILE` or `./build/slicedump --active`
  (built with the harness: `XENON_BUILD_TOOLS`, on by default)
- List parameters: `./build/xntest --list`
- Set anything by name: `./build/xntest --set "Pattern=Bounce" --set "Look=Outline"`
- Press something later: `./build/xntest --at 100 "Fire=1"`; music in the Audio buffer: `--kicks`
- The harness's clips: `--clip look|black|white`
- Film: `./build/xntest --film 600 --size 1280x720 --script cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- A clip through it: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/xntest --pipe --size WxH | ffmpeg …`
- As Resolume draws: `--repeat N` draws every frame N times at the same host time (with
  `--film`, `--pipe` and `--out`)

## Verify
- Everything: `tools/verify.sh` (about three minutes on an M4 Max: fresh universal build, every
  picture check at 1280x720 and 320x180, again on Apple's software renderer, the
  offline checks, the pipe, the Repeat draws step (`--film 240` once against
  `--repeat 3`, byte for byte, on a fast chase and on Onset), the negative controls,
  15 mutants, the sweep, the Arena presets step, lipo, plist, ad-hoc signature,
  `oxbow probe` and `selftest`, the bench). oxbow is found on
  PATH or `OXBOW=/path/to/oxbow`; never build it inside `~/Projects`.
- **The slices** (no GL): `--reader` (the four presets and the 7.28.1 polygon-and-masks
  save, to the corners Arena wrote), `--pointer` (a scratch Documents tree: the
  pointer, the override, Avenue, and every way to end on the grid).
- **The re-read**: `--reread` (a Save & Close picked up within a poll; nothing read
  while nothing changes; an unchanged save leaves the chase running).
- **The strobe**: `--charge` (E = (1 - e^(-Δt/RC))² over Δt/RC 0.13–4), `--energy`
  (a flash's light over all its frames is E; frames fall by e^(-T/τ)), `--chase`
  (every head on every frame of 24 beats, every pattern), `--audio`.
- **The picture**: `--inside` (every pixel of every head, lit alone, against a
  winding number in double, Fill and Outline), `--alpha`, `--resize`, `--state` (2:
  every draw, and InitGL/DeInitGL).
- **Resolume's habits** (v0.1.1): `--repeats` (three draws a frame against one, every
  flash and step counted once), `--follower` (no GL, also under `--offline`: a frame of
  no time moves no follower), `--diag` (the log folder by mkdir(2), under a path with a
  quote), `--clock` (real time, about 2.5 s: the switch onto the host's clock takes no
  step; a regression guard, v0.1.0 passed it too).
- **The rest**: `--cues`, `--names`; `--offline` is what CI runs (no GL).
- The checks can fail: `--negative` (18 wrong models), `tools/mutate.sh` (15 mutants).
- No dead controls: `python3 tools/sweep.py` (19 swept, all live; the 20th, Audio,
  is the input Threshold is swept through; `--bare` lists the five that need a context).
- Render cost: `./build/xntest --bench`.

## Notes
- **FFGL never tells an effect about Advanced Output.** The plugin reads the saved
  preset `Preferences/AdvancedOutput.xml` points at (or the Preset File parameter),
  and falls back to a Rows x Columns grid. Arena writes both files only at Save &
  Close, so the plugin stats them every 0.5 s of its own clock and re-reads on mtime;
  a re-read that finds the same regions is not a new map.
- **The file is read on the render thread**, never in a setter or the constructor.
  SliceMap polls every 0.5 s of plugin time from ProcessOpenGL (stats the preset,
  re-reads the small `AdvancedOutput.xml` pointer). The constructor's one disk touch is
  the Arena preset installer, inside Resolume only: don't write that it touches no disk.
- **The repeat guard is load-bearing.** A frame of no time makes the light zero by design
  (the exposure covers (t0, t1]), so a repeat draw of an instant, which Resolume makes for
  its preview, output and thumbnails, would go dark. A host time that moved by under
  `kRepeatSeconds` redraws the last light and advances nothing (clock, audio, beat, Fire,
  chase, banks). See AGENTS.md's traps.
- InitGL and DeInitGL run inside `ScopedGLState`, as ProcessOpenGL does.
- **The light buffer is R32F.** RGBA16F truncated on this Mac's GPU (AGENTS.md).
- **The inside test is the shader's**: an even-odd crossing count, half-open, over
  the head's edges in an RGBA32F texture, one bbox quad per lit head, additive. The
  harness checks it with a winding number in double: keep them different.
- **Nothing absolute reaches the GPU.** Times are reduced in double on the CPU; the GPU
  gets one light value per head per frame.
- All host parameters are 0..1 and mapped in `Controls.cpp`, except Seed, Rows and
  Columns (real integers); options hold the element index; Fire acts on the rising
  edge; Colour is FF_TYPE_RED/GREEN/BLUE (one picker in Arena); Preset File is
  FF_TYPE_FILE (a text path through `SetTextParameter`).
- GLSL reserved words (`patch sample input output filter common active half
  layout flat packed`, `noise1`–`noise4`) must not be identifiers; `verify.sh`
  greps for them.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no
  host can instantiate the plugin.
- `xenon_core` and `xenon_slices` are OBJECT libraries: the plugin registers itself
  from a file-scope constructor nothing references. An OBJECT library's objects reach
  only what links it directly, so the bundle and xntest each name `xenon_slices`.
- The macOS build must be universal. Check with `lipo`, never the build log.
- `source/StoatworksAbout.h` and `ATTRIBUTIONS.md` are provisional hand copies
  (no guide button) until the project is registered with stoatworks-backend.
- Public at https://github.com/stoatworks-labs/xenon since 2026-11-16. `ci.yml`
  builds macOS (offline checks, glslc) and Windows on every push; `release.yml`
  builds both platforms, checks the DLL as a host sees it (`tools/wincheck.ps1`,
  whose `-Params` changes whenever a control or the About block does) and
  publishes on a `v*` tag. Its macOS job is unsigned: this Mac's autosign agent
  signs and notarises the published assets.

## Browser demo
- `demo/` is served at https://xenon-demo.stoatworks-labs.com/ by the Worker in
  `wrangler.toml` (a route, plus a proxied AAAA `100::` record for `xenon-demo`: delete the
  record and the page goes dark while deploys stay green). `.github/workflows/deploy.yml`
  redeploys it on every push to main; by hand: `cf-run npx wrangler deploy`.
- `demo/shaders.js` and `demo/presets/` are copies. After changing a shader or a fixture
  preset, run `python3 demo/tools/check_shaders.py --write` (shaders) or copy the preset,
  then `python3 demo/tools/check_shaders.py`; `tools/verify.sh` fails on any drift.
- `demo/port.js` is a hand port of Controls, Rig, SliceMap's reader and Xenon.cpp's CPU
  half, and nothing checks it but a reader: change it by hand with the C++.
- `demo/vendor/` is the shared kit (`stoatworks-backend/resolume-demo`); never edit it.
- The page draws nothing until the visitor presses Start under its photosensitivity
  warning. Keep it that way, and keep its presets under three flashes a second a head.

## Arena presets (v0.1.1)
- Five, Arena-only (no Preset control), in Resolume's own menu: Beat Chase, Bar Hit,
  Outline Bounce, Blackout Reveal, Warm Build. They flash: keep any new one at or below 2
  flashes a second per area and 0.5 Hz full-field at 120 BPM.
- Edit `presets/arena.json`, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  writes `presets/arena/**.xml`; `cmake/ArenaPresets.cmake` compiles them in; commit both.
  verify.sh's "Arena presets" step checks they are current. `arena_presets.py harvest`
  re-reads the control list from a running Arena into `presets/arena-schema.json`.

## Not done yet
- No OpenFX port, no Preset control.
- See README's Status for what Arena on this Mac has and hasn't shown.

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).
It says which map was read (or why the grid), every re-read, and what was dropped.

    ~/Library/Logs/xenon/xenon.YYYY-MM-DD.log
    %LOCALAPPDATA%\xenon\logs\xenon.YYYY-MM-DD.log

`XENON_LOG_DIR` overrides the folder.
