# Context and handoff

Read this first, then `docs/metro-ui-prompt.md`, then `docs/frame-logs.md`.
This file holds what the prompt cannot: how the project got here, what is
decided, what is still open, and how a new session should work.

## The product

- Name: meydan. An Android 3DS frontend.
- Look: Windows Phone 8.1 Metro. Motion: native WP 8.1, not Android.
- Lighter and faster to start than the Azahar Android app.
- Written from blank. Only the Azahar C++ core is borrowed.
- User rule: "optimize every part possible while being more lightweight".
- User rule: no Android things. No popup menus, no Material, no dialogs,
  no switches, no spinners, no ripple, no glow, no elevation.
- All text is English.

## How the user works

- Say what changed, what was checked and what could not be checked. No filler.
- Do not claim a thing works unless it was seen working.
- Commit as `jaxenisr <jaxenisr@gmail.com>`. No bot or AI line in a commit.
- Do not ask for permission for work already asked for. Pick the sensible
  option, say it, and go.
- The user sends short messages and expects short answers.

## What is decided

- Modules: `app`, `ui-metro`, `core-bridge`, `core` (Azahar as a submodule).
- `ui-metro` never imports the core. `core-bridge` never imports Compose.
- Kotlin, one Activity, Compose foundation and animation only.
- All numbers in `MetroTokens.kt`. All strings in one `strings.xml`.
- One scale factor `s = screenWidthDp / 480`. The videos are 480 x 800, so one
  video px is one dp.
- Accent palette: the 20 standard WP 8.1 colours, default cobalt `#0050EF`.
- Type ramp: 120 / 60 / 40 / 30 / 20 / 15. No other size.
- The app bar menu grows in place. It is never a sheet or a popup.
- Dark theme first. Light theme is a later pass.

## What the prompt covers

Sections 0 to 17: rules, stack, core contract, screen model, tokens, motion,
scroll behaviour, squeeze, overscroll, launch, pivot, loading and volume panel,
panorama, big text, widgets, accent, menus, pages, app list, path line,
lightweight rules, targets, Back, accessibility, build, verification, checklist,
order of work, English names.

Section 18 in `docs/frame-logs.md`: a frame log for each of the ten videos,
with the measured times, positions and speeds. 18k lists every value that the
prompt tokens must take from the logs.

## Watch the videos, do not only read the logs

The ten reference videos are in `media/` in this repo. Use them.

- A log is one reading of a frame. If a number looks wrong, open the video and
  measure the frame again with the method below.
- Watch a whole video before you build its page, so you see what moves and what
  stays still.
- Check any motion on the device against the video, frame by frame, at 60 fps.
- The same videos also sit in `jaxenisr/vianiumLoL` at the root, as a backup.

## How the numbers were measured

Repeat this when a number is in doubt. Do not guess.

1. `ffmpeg` reads the video as raw frames at 480 x 800.
2. A per-frame mean difference finds the start and the stop of every move, and
   a global shift per frame finds the speed in px per 30 fps frame. A speed in
   dp/s is the step times 30. At 60 fps the step halves.
3. A row and column scan of one frame finds ink tops, ink heights, edges and
   card sizes.
4. The source is 30 fps or lower. Write every move for 60 fps.

## Open items

- `launchScale`: the Office video reads the grid a little larger, the vianium
  video reads 0.9 (smaller). Keep 0.9 until one frame of the second video is
  measured at the same point. The 2° grid turn is in both.
- Numbers to check on a real phone: `appRow` 72, the 166 open bar height,
  the 86 settings row pitch, 60 title size, 0.45 pull factor, 1200 ms
  `progressLoop`, and the 1200 to 1650 dp/s fling speed.
- Segoe WP is licensed. The build must use Roboto Light or a free look-alike.
  The user has to choose.
- The old `meydan` repo holds code written from an earlier prompt. It needs the
  values from 18k, the 24 `pivotTitleGap`, and the split 5f rule.
- Not yet written in the prompt: the light theme on every page, the app's own
  status bar, the 3DS two screen layout, the in-game menu items, and the thin
  widgets (splash, text field, keyboard).
- No device and no emulator are available in the cloud. A visual or motion
  check needs the user's phone and a screen recording.
