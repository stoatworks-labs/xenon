# xenon

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. Its behaviour is measured rather
> than asserted: an offline harness drives the plugin's own class in a headless GL context
> and checks each claim out of the picture. It reads the slices of four real Advanced
> Output presets, and a save with a polygon and two masks, to the corners Arena wrote; a
> flash's peak follows the capacitor's (1 − e^(−Δt/RC))² to 3.5e-6; a flash's light summed
> over every frame it lands in is its energy, whatever its length; every head lights on
> the frame its beat falls in, for every pattern; and every pixel of every head, lit
> alone, is inside its slice exactly when an independent winding number says so; and
> drawing each frame three times, as Resolume does, gives the same film byte for byte as
> drawing it once. 18 negative controls and 15 one-character mutants prove the checks can
> fail. In Resolume on macOS it's only been driven through Arena's REST API, and drawn there
> as stills. The full rundown, including what Arena has and hasn't shown, is under
> [Status](#status).

Every slice in your Advanced Output is a xenon strobe head, and a lighting desk's chase
fires them. An FFGL effect for [Resolume](https://resolume.com) Arena and Avenue.

> **Photosensitivity warning.** Xenon is a strobe: what it puts on screen flashes, and
> flashing light can trigger seizures in people with photosensitive epilepsy. Broadcast and
> web guidance draws the line at three flashes a second over a large part of the picture. At
> 120 BPM, Trigger Half Beat and faster, or Onset on busy music, goes over it on a big slice
> or with Pattern All. The [user guide](docs/USER-GUIDE.md#flashing-and-keeping-it-safe) says
> how to keep a chase inside it. Warn your audience, as you would for any strobe.

![Five white outlines over a dark striped clip: a frame round the whole picture, a rectangle tilted a little at the top right, a small triangle at the top left, a tall triangle whose apex touches the top edge and whose base lies on the bottom edge, and a circle at the bottom left](docs/hero.png)

<sub>One frame, rendered by `xntest`, the offline harness, not captured from Resolume.
An Arena 7.28.1 Advanced Output preset with a full-frame slice, a slice rotated a little,
a triangular polygon, and two slices seen through input masks (a triangle and a circle):
Pattern All, Look Outline, 35% room light,
on the frame that catches a beat at 120 BPM.</sub>

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/xenon/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`xenon-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/xenon/releases/download/v0.1.0/xenon-0.1.0-macos-universal.dmg) | 291 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`xenon-macos-universal.zip`](https://github.com/stoatworks-labs/xenon/releases/latest/download/xenon-macos-universal.zip) | 251 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`xenon-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/xenon/releases/download/v0.1.0/xenon-0.1.0-windows-x86_64-setup.exe) | 278 KB |
| x64 · .zip archive | [`xenon-windows-x86_64.zip`](https://github.com/stoatworks-labs/xenon/releases/latest/download/xenon-windows-x86_64.zip) | 157 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/xenon/releases](https://github.com/stoatworks-labs/xenon/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

> **Photosensitivity warning:** the video shows a strobe and contains flashing lights.

[![Xenon: every Advanced Output slice a strobe head, fired by a chase, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=eBeoLaYIXME)

## The one idea

**Nothing here is animated. Each slice is a strobe head with a capacitor bank behind it,
and the chase decides which heads fire when.**

- **the chase** steps on the bar, the beat or its subdivisions (from Arena's own clock),
  on onsets in the audio, or when you press Fire, and each step fires one head, or
  several, by its pattern;
- **the bank** behind each head charges through a resistor between its flashes, so a
  head that fired a moment ago has less to give: a flash carries
  (1 − e^(−Δt/RC))² of a full bank's energy, Δt since that head last fired;
- **the tube** dumps the bank as light that dies away with its own time constant;
- **the camera** sees all the light that lands inside each frame.

Nothing in the plugin is told to make any of this happen. It falls out:

- **a fast chase gets dimmer**, because the heads can't recharge in time: what real
  strobes do at high rates;
- **a Bounce chase lights its inner heads alternately weak and strong**, because they
  fire at alternating short and long intervals, and the end heads full;
- **in a Build the first head fires on every step and is always the weakest**;
- **Gate turns the clip into flashes of itself**, slice by slice.

## Where the slices come from

FFGL never tells an effect about Advanced Output, so Xenon reads the preset Arena saved:
`Documents/Resolume Arena/Preferences/AdvancedOutput.xml` names the active preset, and
the preset holds every slice's corners in composition pixels. Rotated slices, polygons
(lines and curves) and input masks are read as the shapes they are, not their bounding
boxes. Disabled slices and screens are skipped; the same region on several screens is one
head.

Arena writes the preset only when you press **Save & Close** in the Advanced Output
window. Xenon looks for a change twice a second and picks the new map up then; while
you're editing, it shows the map you last saved. A save that changes nothing doesn't
restart the chase.

If there's no map (no preset, or one with no slices), or you set **Slices** to Grid,
the heads are a Rows × Columns grid. The **Preset File** control points at any other
preset you choose.

## Controls

| Group | Control | What it does |
| --- | --- | --- |
| Chase | **Pattern** | Forward, Reverse, Bounce, Build (every head up to the step's), Random (every head once a cycle, in an order set by Seed), All (every head every step) |
| | **Trigger** | Bar, Beat, Half Beat, Quarter Beat, Eighth Beat, Onset (the Audio input), Fire Only |
| | **Fire** | A step now, in any mode |
| | **Audio**, **Threshold** | The music Onset listens to, and how loud a hit must stand out |
| | **Seed** | Random's order |
| Strobe | **Recharge** | The bank's time constant RC, 5 ms to 5 s |
| | **Decay** | The tube's time constant, 0.2 ms to 500 ms |
| | **Intensity** | A full bank's flash, 0 to 2 |
| | **Colour** | The tube's colour |
| Look | **Look** | Fill (a lamp in front of the clip), Outline (a tube bent round each slice's edge, inside it), Gate (the clip lit by the strobe) |
| | **Width** | Outline's band, 1 to 100 composition pixels |
| | **Room Light** | How much of the clip shows between flashes |
| Slices | **Slices** | Map (the Advanced Output preset) or Grid |
| | **Preset File** | Another preset instead of the active one |
| | **Order** | As Listed (Arena's panel order), Left to Right, Top to Bottom |
| | **Rows**, **Columns** | The grid, 1 to 32 each |

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel) has
five presets for SW Xenon. Xenon has no Preset control, so all five are Arena-only. Each sets
the chase (Pattern, Trigger), the strobe (Recharge, Decay, Intensity, Colour) and the look
(Look, Width, Room Light):

- **Beat Chase**: the defaults. Pattern Forward, Trigger Beat, Recharge 0.25 s, Decay 2 ms,
  white, Look Fill, Room Light 100%: one slice a beat, a sharp white flash over the clip.
- **Bar Hit**: Pattern All, Trigger Bar, Recharge 1 s, Decay 20 ms, Look Fill, Room Light
  100%: every slice at once, once a bar, with a short tail.
- **Outline Bounce**: Pattern Bounce, Trigger Beat, Recharge 0.25 s, Decay 80 ms, Intensity
  1.2, Look Outline (12 px), Room Light 100%: tubes round the slices' edges, chasing there and
  back, each flash a soft glow.
- **Blackout Reveal**: Pattern Random, Trigger Beat, Recharge 50 ms, Decay 150 ms, Intensity
  1.5, Look Gate, Room Light 0: black between flashes, and each beat shows one slice of the
  clip, fading out.
- **Warm Build**: Pattern Build, Trigger Beat, Recharge 2 s, Decay 80 ms, Intensity 1.2, a warm
  amber, Look Fill, Room Light 100%: each beat fires every head up to the step's, so the lit
  area grows across the lap; the first heads fire on every beat and are the weakest, because
  their banks never get time to refill.

`presets/arena.json` has the exact values; the [user guide](docs/USER-GUIDE.md) says what each
control does.

**The bundled presets were chosen to stay at or below 2 flashes a second per area and 0.5 Hz
full-field** (at 120 BPM; the rates scale with the tempo). Bar Hit lights every slice at once,
once a bar. That full-field figure assumes a map of four or more slices, none filling the picture: a
slice that fills it flashes the whole picture whenever its head fires, up to twice a second on
Trigger Beat. Changing Trigger to Quarter Beat or Eighth Beat
(8 and 16 steps a second at 120 BPM), or to Onset (as fast as the music's hits), flashes much
faster, well past the line the photosensitivity warning above gives.

There's nothing to install: the first time Arena or Avenue loads Xenon, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Xenon/` (Avenue's own folders in Avenue)
before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing. No preset
touches your rig or the audio: Slices, Preset File, Order, Rows, Columns, Seed, Audio,
Threshold, the Fire button and Arena's Opacity are left as they are. Xenon only replaces a
preset it wrote and you haven't changed: edit one and yours stays, delete one and it stays
gone. Delete the `SW Xenon` folder to get them all back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**Version 0.1.1.** v0.1.0 was released on 2026-11-16. v0.1.1 adds the presets above, and:

- **Every flash shows the same in the preview and the output.** Resolume draws each frame
  more than once (for its preview, its output and its thumbnails), and before, its second draw
  of a frame showed no light, so a flash could be missing from the output.
- **Trigger Onset no longer fires extra flashes.** Those repeat draws made the onset detector
  oversensitive: on the harness's kicks it fired 40 flashes where there were 34.
- **A Fire press that lands between two draws of the same frame fires once**, on the next
  frame.
- **Loading Xenon no longer resets the GL vertex array Resolume had bound.**
- **The log folder is made without a shell**, and the log works when your home folder's path
  contains a quote.

**Measured offline**, on an M4 Max and Apple's software renderer, by `xntest` (every picture
check at 1280x720 and 320x180):

- the slices of the four presets on the Mac this was written on, and an Arena 7.28.1
  save with a polygon and two masks, to the corners in the files (1e-12); a circle mask's
  curves to an independent evaluation; Arena's panel order; duplicates collapsed;
- the active preset found through `AdvancedOutput.xml`, the Preset File override, and
  the grid in each case where there's no map; a rewritten preset picked up within half
  a second, and nothing read while nothing changes;
- the bank's law over Δt/RC from 0.13 to 4, to 3.5e-6; a flash's light over all its
  frames equal to its energy; successive frames falling by e^(−T/τ);
- every head's light on every frame of 24 beats at 128 BPM, for every pattern and order;
- every pixel of every head on every map and on the grid, Fill and Outline, inside its
  slice exactly when a winding number in double says so;
- onsets stepping the chase; alpha; a resize keeping the banks; the host's GL state,
  through every draw and, from v0.1.1, through InitGL and DeInitGL;
- from v0.1.1, Resolume's repeat draws: each frame drawn three times at the same host time
  gives the same film, byte for byte, as each drawn once, on a fast chase and on the onset
  detector's kicks, with every flash and step counted once; the onset detector's followers
  unmoved by a frame of no time; the clock as Resolume sends it (milliseconds, an hour in)
  switching onto the host's time with no burst of steps; the log folder made through a path
  with a quote in it;
- 18 negative controls and 15 mutants (six in the GLSL) caught; all 19 swept controls
  live; the presets compiled in are what `presets/arena.json` says;
- GPU cost: 0.65 ms a frame at 4K with unmaptest's four heads, 0.90 ms with 256.

**In Arena on macOS** (7.29.0, M4 Max, 2026-11-16, a local build): it loads and registers
as SW Xenon, reads the preset Arena has active (`unmaptest`: five heads, 86 edges) and
draws in the composition: with Look Outline, Pattern All and Room Light 35%, the
composition monitor showed the five slices' outlines over the clip, across the whole
composition rather than only the clip's rectangle.

**v0.1.1 in Arena on macOS** (7.29, through its REST API): it loads, and every one of the five
presets is listed under SW Xenon and recalls exactly the values `presets/arena.json` asks for,
read back through the API. Each was drawn there as a still on a test picture; none was watched
moving, and the stills landed between flashes, so the flashes themselves, and the fixes above,
are proven by the harness, not in Resolume.

**v0.1.0 in Arena on Windows** (7.27.1 on Mesa llvmpipe, software rendering, 2026-11-16): the
release's own Windows build loads and registers; all 26 controls (Xenon's 25 and Arena's
Opacity) match their declared names, order, types, ranges and defaults; it reads a preset
through Preset File; Arena's log stays clean. A screen capture of Arena's Composition
Monitor showed that preset's five heads lit (Look Fill, Pattern All) over a test card.
Arena's clip thumbnail, which the fleet's automated gate reads, never shows Xenon's light,
most likely because the light is what a head gave off since the last render and the
thumbnail is a render of its own; so the gate measured only Opacity and Room Light control
by control (both change the picture) and records the other 16 as out of its reach. The
harness measures those. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 5 presets exactly; the gate passed 8 checks and failed none (2 skipped), though the gate couldn't exercise the controls (nothing loaded into Preset File).

**Not established:**

- Windows on a GPU: only software rendering has been seen.
- Onset in Resolume: no sound reached Xenon in either Arena.
- Avenue: its folder is Arena's with the name changed; never seen.
- Presets saved by Arena versions other than 7.27.1 and 7.28.1.
- Screen-level output masks and DMX fixtures are ignored in this version.

## Browser demo

[xenon-demo.stoatworks-labs.com](https://xenon-demo.stoatworks-labs.com/) runs the plugin's
own GLSL in WebGL2, unedited, fed by a JavaScript port of its CPU half (the preset reader,
the chase, the banks and the exposure) that only a reader checks, on the repository's own
Advanced Output presets, a preset file you pick, or the grid. It opens on a
photosensitivity warning and draws nothing until you press Start. No audio reaches it, so
Onset steps only on Fire. It is a demo, not the plugin, and the page lists what it leaves
out.

## Build

    git submodule update --init
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build

`cmake --install` copies `Xenon.bundle` into `~/Documents/Resolume Arena/Extra Effects`.
The release build is universal (Apple Silicon and Intel); add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a quicker development build.

## Testing

    tools/verify.sh

builds from scratch, checks the bundle, and runs every check, the repeat draws (a film
drawn once against the same film drawn three times a frame), the negative controls, the
mutants, the sweep for dead controls, the Arena presets, and the bench. `./build/xntest --help` lists the
checks one by one, and renders frames and films offline. `./build/slicedump --active`
prints the heads Xenon would find in the preset Arena has active.

## Thanks

To @CariTauGan, who asked for a strobe that fires slice by slice.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT. See [LICENSE](LICENSE).
