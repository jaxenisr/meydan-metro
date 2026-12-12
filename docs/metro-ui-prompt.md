# Prompt: build a blank Metro 3DS frontend on the Azahar core

Paste the text below into your coding assistant. It describes a new Android app,
written from blank, that uses only the Azahar emulator core. Adapt class names
to your code. Do not change a number without a measurement.

The measured evidence for every number here is in `docs/frame-logs.md`, one log
for each reference video. Read it when a value looks wrong.

---

## 0. Goal and limits

Build "meydan": an Android 3DS frontend. It looks and moves like a native
Windows Phone 8.1 app. It is lighter and faster to start than Azahar.

Reference apps: Photos, Xbox Music, Settings, Calendar and People on Windows
Phone 7 and 8.

Hard rules:

- The app is written from blank. Nothing comes from the Azahar Android app: no
  its Activities, Compose theme, navigation, settings screens, drawables,
  strings or build script.
- Only the emulator core comes from Azahar: CPU, JIT, GPU, audio, input, save
  states, file loading. It is used as a library behind one interface.
- No Material, no AppCompat, no Android dialogs, no bottom sheets, no
  snackbars, no ripples, no elevation, no shadows, no overscroll glow, no
  Android context menus, no Material progress or switch widgets. If a
  platform widget forces one, write your own.
- All user-visible text is English.
- All numbers live in one file: `ui-metro/MetroTokens.kt`. All strings live in
  one file: `ui-metro/res/values/strings.xml`.
- Every size is scaled by one factor `s = screenWidthDp / 480`. Never use raw
  dp in a page.
- Do not guess. Measure the reference, set the token, then take a screenshot.

## 1. Stack and project layout

Stack:

- Kotlin, one Activity, no Fragments.
- Jetpack Compose, foundation and animation only. `androidx.compose.material3`
  and `material` must not be on the classpath.
- `SurfaceView` or `TextureView` in an `AndroidView` only for the emulator
  picture. Nothing else from the Android view system.
- No DI framework on the UI side: a small manual graph. No reflection.
- No third-party UI library. Image loading may use Coil, nothing else.

Modules:

```
app/                 one Activity, process setup, splash
ui-metro/            tokens, widgets, pages, navigation, strings
core-bridge/         the only place that knows the Azahar core
core/                Azahar core as a git submodule, unmodified
```

Rules:

- `ui-metro` must not import the core.
- `core-bridge` must not import Compose.
- `app` wires the two and does nothing else.

## 2. Core contract

One interface, one file:

```
StartGame(path) -> session
session.frame(): bitmap surface
session.input(state)
session.pause() / resume()
session.stop()
```

- The core is untouched. Keep a patch folder for the small changes you truly
  need (for example a smaller log buffer or a headless option), and document
  each patch in `core-patches/`.
- The core compiles with `-O3`, LTO and `-DNDEBUG`. Logging is off in release.
- One ABI: `arm64-v8a`. No `armeabi-v7a`, no `x86_64` in release.
- The core starts only when a game starts. The shell must open with no core
  thread running.
- GPLv3+: add the license texts, the Azahar notices, and a link to the source
  of your own build. A public build without the source is not allowed.

## 3. Screen model

A page has three fixed zones. They never scroll as one:

1. Header zone:
   - line 1: app name, uppercase, `appNameSize` 20 sp, `appNameAlphaRest`
     white, tracking 0.1 em. It becomes `appNameAlphaActive` white when the
     title collapses.
   - line 2: page title, `titleSize` 60 sp, Light, lowercase, 100 % white.
2. Content zone: tiles, lists or a game picture. It scrolls inside itself and
   is clipped to the screen.
3. App bar: `appBarHeight`, fill `appBarFill` (one step lighter than the
   page, not the page colour, not white), no divider, no elevation.

**Hard rule:** during a swipe, only the neighbour page's *title* may become
visible, at `neighbourTitleAlpha` white, same size. Its content stays clipped.
No page content is ever visible at the edge.

## 4. Tokens

Geometry, dp at 480 dp wide:

| Element | Value |
|---|---|
| Header left margin | `contentMargin = 24` |
| Header top, below status bar | `headerTop = 24` |
| App name to title gap | `appNameGap = 12` |
| Header to first content | `headerGap = 24` |
| Content side margin | `contentMargin = 24` |
| Section header, top gap | 24, bottom 8 |
| Tile gap | `tileGap = 12` |
| Tile size, 2 columns | `(480 - 2*contentMargin - tileGap) / 2` = 210 |
| Wide tile | 2:1, same gap |
| Tile padding | 12 |
| Tile icon | 28, top left |
| Tile label | `tileLabel = 20 sp`, bottom left `tileLabelInset = 12`, one line, ellipsis |
| List row | `listRow = 76` tall, 12 side padding |
| List primary | `listPrimary = 30 sp` |
| List secondary | `listSecondary = 20 sp`, 60 % white, max 2 lines |
| List left image | 48 circle |
| Section label | `sectionLabel = 20 sp`, uppercase, 0.1 em, 60 % white |
| App bar height | `appBarHeight = 72` |
| App bar fill | `appBarFill = #1F1F1F`, `appBarOpacity = 1.0` |
| App bar label | `appBarLabel = 13`, `appBarLabelGap = 4` |
| Overflow dots | `appBarDots = 5`, `appBarDotsGap = 5` |
| Bar menu row | `menuRow = 60`, `menuLabel = 30`, `menuLeft = 24`, `menuBottomInset = 10` |
| Bar menu max height | `appBarMenuMax = 0.7` of the screen |
| App bar circle | `appBarCircle = 40`, `appBarStroke = 1.5`, icon 20 |
| App bar gap | `appBarGap = 48` (clear space between two circles) |
| App bar side margin | `appBarSide = 24` |
| App bar top padding | `appBarPadTop = 12`, open bar only |
| Open bar height, two circles and one item | 166 (measured) |
| Dropdown item | `dropdownRow = 64`, `dropdownText = 20 sp black` |
| Dropdown set | `dropdownMax = 5` items |
| Dropdown colors | `dropdownFill = #FFFFFF`, `dropdownBorder = 2` white on the field, `dropdownText = #000000`, selected = accent fill with white text |
| Loading dots | `loadingDots = 5`, `loadingDot = 4`, `loadingDotGap = 20`, `loadingDotRise = 15`, `loadingText = 20 sp` |
| Page progress bar | `progressBarH = 32`, `progressDim = 0.75`, `progressDots = 3`, `progressDot = 4`, `progressDotGap = 8`, `progressPad = 10` |
| Volume panel | `volumeRow = 72`, `volumeBig = 40 sp`, `volumeMax = 20 sp` at 60 % white |
| Volume fill | `volumeFill = #000000`, no border, no shadow |
| Settings row label | `rowLabel = 20 sp` gray |
| Settings row value | `rowValue = 30 sp` white |
| Settings row description | `rowDescription = 20 sp` at `rowDescriptionAlpha = 0.6` |
| Settings row pitch | `rowPitch = 86` from one value line to the next |
| Settings row gap | `rowGap = 16`, no divider |
| Button | min 48 tall, 1 dp border, 24 side padding, 20 sp |
| Text box | 48 tall, 1 dp border, 12 padding |
| Accent swatch | 4 columns, side `contentMargin`, gap `swatchGap = 8`, square, no radius |
| Accent swatch size | `(480 - 2*contentMargin - 3*swatchGap) / 4` = 102 |
| Accent field | 56 tall, 1 dp white border, swatch 20 square, `fieldText` white |
| Field text | `fieldText = 20 sp` white |
| Toggle | `toggleWidth = 89`, `toggleHeight = 29`, `toggleBorder = 2`, `toggleKnob = 21` |
| Toggle fills | on: `toggleOnFill` accent, off: `toggleOffFill` black |
| Radio | 20 circle, 1.5 stroke, accent dot when on |
| Check | 20 square, 1.5 stroke, white tick on accent |
| Slider track | `sliderTrack = 10` tall, no radius, `sliderRest = #454545` |
| Slider thumb | `sliderThumbW = 14`, `sliderThumbH = 24`, white, square, no radius |
| Slider row | icon 24 at the left, `sliderGap = 12` to the track, track to the right edge |
| Slider value | `sliderValue = 40 sp` Light white, `/` and max at 20 sp 60 % white |
| Progress bar | see `progressBar` above, `progressBarH` with `progressDots` |
| App list row | `appRow = 72` (measured 70, +-3), `appTile = 62` at x 86, `appLabelGap = 20`, label 30 sp |
| App list letter | same 62 square, `letterStroke = 3` accent, black inside, `letterSize = 30 sp` Light accent |
| App list search | `appSearch = 40` circle, `appSearchStroke = 2`, magnifier 20, x 24, y 56 |
| Path line | `crumbSize = 20 sp`, `crumbChevron = 14`, `crumbGap = 8`, ink top 100, x 24 |
| Context menu item | 48 tall, 20 sp, 12 side padding |
| Dialog width | screen minus 48 |
| Toast | see section 7 |

Colors, dark theme:

- background `#000000`; text `#FFFFFF`; secondary `#A6A6A6`;
- border `#3F3F3F`; menu fill `#1F1F1F`;
- tile fill `#2B2B2B`; tile selected = accent; tile label white;
- app bar fill `#1F1F1F`, above all page content, circles and dots white;
- accent default `#0050EF` (cobalt), and the full 20 colour list is in 6c;
- links and the accent word inside a paragraph use the accent, no underline;
- pressed: white at `pressDim` over the element, or the element at 80 %
  opacity. A widget with its own press token (tiles, 6b) uses that token;
- error text `#E81123`; success text `#5DBB63` (use both rarely).

Type ramp. These sizes come from the 480 x 800 reference videos, where 1 px
is 1 dp. I read the ink height of the glyphs and divided by the Segoe ratios
(cap 0.70 em, ascender 0.75 em, cap plus descender 0.91 em):

| Role | Token | Size | Seen in | Ink height |
|---|---|---|---|---|
| Page title | `titleSize` | 60 | the settings title and the hub titles | 52 |
| Hub wordmark | `wordmarkSize` | 120 | the hub wordmark | 111 |
| Pivot title | `pivotSize` | 40 | the pivot titles | 27 |
| Row value, list primary | `rowValue`, `listPrimary` | 30 | a settings row value | 28 |
| Caps app name, section label | `appNameSize`, `sectionLabel` | 20 | the caps app name | 16 |
| Description, secondary, tile label | `rowDescription`, `listSecondary`, `tileLabel` | 20 | one description and one tile label | 14, 15 |
| Dialog and menu title | `menuLabel`, dialog title | 30 | bar menu | 28 |
| Field, dropdown, body | `fieldText`, `dropdownText`, body | 20 | the two dropdown items | 14 |
| Caption | caption | 15 | status bar text | 11 |

So the ramp is 120 / 60 / 40 / 30 / 20 / 15. Use only these steps. Do not
invent an in-between size, and do not let a layout scale a font.

Measured positions, 480 x 800, status bar 32 tall:

- caps app name ink: top 56, so `headerTop = 24` under the status bar;
- page title ink: top 96, bottom 159;
- first list row ink: top 202, so `headerGap = 24` under the title line;
- settings rows: value ink top at 202, 287, 373, 458, so `rowPitch = 86`;
  value ink 28 tall, description ink 14 tall, 12 under the value;
- text left edge 24 for the caps, the title and the rows. Swatch, tile and
  field all start at `contentMargin` 24 too;
- tiles: 24 margin, 12 gap, 210 square, label ink bottom 12 above the tile
  bottom.

Rules:

- Title, wordmark, pivot title, dialog title, the big volume value and the
  settings value use Light. Everything else uses Regular.
- A page title is never called a section.
- Never auto-fit a title. If it does not fit, clip it or scroll the header.
- Do not bold. Use size and colour for hierarchy, never weight.

## 5. Motion

Each row names its tokens. The values are in the one token list below, not in
this table.

| Animation | Curve | Motion |
|---|---|---|
| Page in | `pageInCurve` | translateX `pageInOffset`→0, opacity `pageInAlpha`→1, `pageInDuration` |
| Page out | `pageOutCurve` | translateX 0→`-pageOutOffset`, opacity 1→`pageOutAlpha`, rotationY `pageTilt`, dark overlay `pageOutDim`, `pageOutDuration` |
| Page pop | the page in, played backwards | same curve, same offset, same tilt |
| App open | `launchCurve` | other tiles fade first, then the pressed tile tilts and fades to black, `launchFade` |
| App close | the page pop, then the grid fades in | tiles from `launchDim` to 1, `launchFade` |
| Pivot header | `pivotCurve` | the title line slides its own width plus `pivotTitleGap` and loops forever, the list follows after `pivotStagger` and travels one page width, both go from `pivotGhost` to 1, `pivotSlide` |
| Panorama pan | linear with the finger | strip follows one to one, wordmark at `panoramaParallax` (5h) |
| Panorama snap | decelerate | nearest section start, `panoramaSnap`, no overshoot (5h) |
| Page turn squish | `pageOutCurve` | the old page squeezes to `pageTurnSqueeze` while it tilts and leaves |
| Volume panel in | decelerate | panel translateY `-its own height` to 0, `volumeIn` |
| Volume panel out | decelerate | the same, backwards, `volumeOut` |
| Header snap | decelerate | offset only, `headerSnap` |
| Header swipe | linear with the finger | neighbour title opacity `neighbourTitleAlpha` |
| Tile press | linear | scale `tileScalePressed`, tilt toward the finger (6b), `tilePress` |
| Tile tilt return | decelerate | tilt and scale back to rest, `tileTiltReturn` |
| List press | linear | overlay 0 to `pressDim`, `listPress` |
| Context menu in | decelerate | opacity 0 to 1, scale `contextMenuScale` to 1, `contextMenuIn` |
| Toggle | linear | knob position and fill cross to the new state, `toggle` |
| Slider tap | decelerate | thumb to the tap point, `sliderSnap` |
| Bar menu in | decelerate | panel translateY `panelHeight - appBarHeight` to 0, circle row and dots travel with it, labels fade with the grown part, page not dimmed, `overflowIn` |
| Bar menu out | decelerate | the same, backwards, `overflowIn` |
| Dropdown in | decelerate | height from the field to the panel, fade 0 to 1, `dropdownIn` |
| Loading in | linear | black page, dots and text fade in, no logo, `splashFade` |
| Progress dots | linear | five dots flow right above the word, one pass per `progressLoop`, then again |
| Header collapse | linear | title up and fade out, tied to scroll (5b) |
| Scroll tilt in | linear | rotationX 0 to `tiltMax`, lift 0 to `liftMax`, tied to speed (5b) |
| Scroll tilt out | decelerate | back to 0, `tiltReturn` |
| Scroll squeeze | linear | scale 1 to `squeezeMax`, lift 0 to `squeezeLift`, tied to scroll (5c) |
| Fast squeeze | linear | scale to `squeezeFastMax` at high speed, tied to speed (5c) |
| Overscroll pull | linear with the finger | content moves `overscrollFactor` of the pull, capped (5d) |
| Overscroll return | `overscrollReturn` | content returns to 0, decelerate, no overshoot |

Rules:

- No spring, no bounce, no overshoot. If an animation overshoots, it is wrong.
- Durations are longer than Android defaults on purpose. `pageInDuration`
  for a page, not 150 ms.
- The header follows the finger one to one. No easing while the finger is down.
- The title strip loops: after the last title comes the first. The last page
  must swipe on to the first page. Use a modular index on a large virtual page
  count.
- Never animate layout properties. Animate translation, alpha, rotation and
  the one page scale only, with `graphicsLayer`.
- No allocation in the draw or scroll path. Cache measures and lambdas.
- Turn off the Android edge glow and any stretch effect.

### Motion tokens (one list)

All of these go in `MetroTokens.kt`. No other file holds a motion number.
Numbers that describe a widget in section 4 stay in the geometry table; this
list holds only motion and state.
Sections 5b, 5c and 6b, and the MetroToggle in section 6, use only these names.
Every token here is used by the table above, by one of those sections, or by
section 7.

Pages and header:

- `pageInDuration = 320 ms`, `pageInCurve = cubic-bezier(0.13, 0.75, 0.35, 1)`.
- `pageInOffset = 0.20` (20 % of the page width), `pageInAlpha = 0.4`.
- `pageOutDuration = 300 ms`, `pageOutCurve = cubic-bezier(0.5, 0, 0.65, 0.4)`.
- `pageOutOffset = 0.20`, `pageOutAlpha = 0.4`, `pageOutDim = 0.15`.
- `pageTilt = 4°` (used by page out only).
- `headerSnap = 250 ms`, `neighbourTitleAlpha = 0.4`.

Menus and press:

- `listPress = 100 ms`, `pressDim = 0.10`.
- `contextMenuIn = 200 ms`, `contextMenuScale = 0.96`.
- `overflowIn = 300 ms`, `overlayDim = 0.20` (long press only, never the bar
  menu).
- `panelHeight` = the height of the open bar menu, measured from its content
  and capped by `appBarMenuMax`. It is computed, not typed by hand.
- `splashFade = 200 ms`, `progressLoop = 1200 ms`, `toastLife = 4000 ms`.
- `progressLoop` is also the repeat time of the dots on the bottom bar.
- `toggle = 100 ms` (the MetroToggle knob), `dropdownIn = 150 ms`.
- `sliderSnap = 120 ms` (a tap on the slider track).
- `launchFade = 140 ms`, `launchHold = 80 ms`, `launchTilt = 8°`,
  `launchDim = 0.4`, `launchScale = 0.9`.
- `pivotGhostRows = 0.3`, `pageCount` = the number of tabs on the page (not a
  pixel value).
- `launchCurve = cubic-bezier(0.13, 0.75, 0.35, 1)`.
- `pivotSlide = 280 ms`, `pivotCurve = cubic-bezier(0.13, 0.75, 0.35, 1)`,
  `pivotStagger = 60 ms`, `pivotGhost = 0.3`, `pivotTitleGap = 24` (the clear
  space after the current title, which holds at rest and while the finger
  moves).
- `volumeIn = 200 ms`, `volumeOut = 180 ms`.
- `pageTurnSqueeze = 0.94` (the old page, while it leaves on a page change).

Panorama (5h):

- `panoramaParallax = 0.5`, `panoramaSnap = 300 ms`,
  `panoramaCurve = cubic-bezier(0.13, 0.75, 0.35, 1)`.
- `panoramaFactor = 0.45`, `panoramaMax = 96 dp` (the pull at the two ends).

Collapse (5b):

- `titleHeight` = the height of one title line at the real font metrics.
  Measure it once at 480 dp and write the number in the tokens file. Do not
  guess it from the 60 sp size.
- `headerGap = 12`, `headerGapCollapsed = 4`.
- `collapseDistance = titleHeight`.
- `collapseFade = 0.6` (the title is gone at 60 % of the travel).
- `appNameAlphaRest = 0.6`, `appNameAlphaActive = 1.0`.

Tilt and lift, from the scroll speed (5b):

- `tiltMax = 5°`, `liftMax = -6 dp`.
- `tiltStartSpeed = 1200 dp/s`, `tiltFullSpeed = 6000 dp/s`.
- `tiltReturn = 300 ms`.

Squeeze, from the scroll offset (5c):

- `squeezeMax = 0.96`, `squeezeAtTop = 1.0`.
- `squeezeDistance = 240 dp`.
- `squeezeLift = -4 dp`, `squeezePivot = centre of the content zone`.
- `squeezeFastMax = 0.94` (extra squeeze at full fling speed).

Overscroll (5d):

- `overscrollFactor = 0.45` (the content moves this much of the finger).
- `overscrollMax = 96 dp` (the most it can move).
- `overscrollReturn = 350 ms`.

Tile press (6b):

- `tileTiltMax = 6°`, `tileTiltStart = 60 ms`, `tilePress = 120 ms`,
  `tileTiltReturn = 180 ms`.
- `tileScalePressed = 0.98`, `tileDimPressed = 0.92`.
- `cameraDistance = 20 * density`.

The tilt and the squeeze share one `graphicsLayer`. The combined transform is
`scale = squeeze`, `rotationX = tilt`, `translationY = tilt lift + squeeze lift`.

## 5b. Scroll behaviour: collapse and tilt

This is the detail that makes a flat list feel like Windows Phone. It is
native: the big title shrinks away, and a fast scroll lifts and tilts the
content a little. Build both. Numbers are starting values; verify them on the
device with a screen recording.

Tokens: the collapse, tilt and squeeze names in the one list under section 5.

### Collapse (all list pages, and the game library)

- The scroll offset drives it one to one. No timer, no animation of its own.
- `p = clamp(scrollOffset / collapseDistance, 0, 1)`.
- The big title moves up by `p * collapseDistance` and its alpha goes to 0 at
  `p = collapseFade`. Do not scale the font.
- The small caps app name stays where it is and moves from
  `appNameAlphaRest` to `appNameAlphaActive` by `p = collapseFade`. It is the
  only header left when the page is scrolled.
- The gap to the content shrinks from `headerGap` to `headerGapCollapsed`.
- Tiles and list rows do not change size on their own. Their only size change
  is the uniform page scale in 5c, which the whole content zone shares. They
  slide under the header edge, and the header has no background, so they
  disappear behind the page top only when the list scrolls past it. Do not add
  a blur, a shadow or a divider.
- Scrolling back restores the title with the same rule. No snap, no bounce.
- On a page that does not scroll, the title never moves.

### Tilt and lift (fast fling only)

- The whole content layer gets a 3D tilt while the scroll velocity is high:
  `k = clamp((|v| - tiltStartSpeed) / (tiltFullSpeed - tiltStartSpeed), 0, 1)`.
- `rotationX = tiltMax * k`, pivot at the top edge of the content zone, and
  `translationY = liftMax * k`. The content lifts up and leans away at the top.
- Direction: a downward drag (content moves up) tilts the top edge away. An
  upward drag tilts the same way, so the page always leans back, never forward.
- When the velocity drops below `tiltStartSpeed`, return to 0 in `tiltReturn`
  with the decelerate curve. Never overshoot, never spring.
- Apply this with `graphicsLayer` on one container. Do not animate each row,
  each tile or each icon separately. One layer keeps it cheap.
- The app bar does not tilt and does not move. The header does not tilt.
- Disable the tilt when the system asks for reduced motion.

### What not to do

- Do not scale one tile, icon, row or label on its own. The only size change
  while scrolling is the uniform page scale in 5c.
- Do not fade rows in and out per item.
- Do not use a stretch or a parallax background.
- Do not add the effect to the emulator picture.

## 5c. Scroll squeeze (subtle zoom out)

The page pulls back a little while it scrolls, so the tiles press together.
Keep it small. It is a hint, not a zoom.

Tokens: the squeeze names in the one list under section 5. This scale is the
only size change during a scroll, and it applies to the whole content zone.

Rule:

- `q = clamp(scrollOffset / squeezeDistance, 0, 1)`.
- `scale = squeezeAtTop - (squeezeAtTop - squeezeMax) * q`, pivot at
  `squeezePivot`. `translationY = squeezeLift * q`.
- Because it is one scale on one layer, the tiles, the gaps and the labels
  squeeze together. This agrees with 5b: single items never scale, the page
  does. Do not scale each tile by itself.
- At the top of the list, `q` is 0 and the page is exactly `squeezeAtTop`.
  Never let the page be smaller at rest.
- Scrolling back returns it with the same rule, one to one. No timer.
- Combine the tilt (5b) and the squeeze (5c) in the same `graphicsLayer`, so
  the page has one transform and one draw cost.
- A hard fling adds the speed part from 5d to this same scale. It is still one
  scale on one layer, not a second effect.
- The header and the app bar do not scale.
- Do not scale the emulator picture.
- Disable the squeeze when the system asks for reduced motion.

## 5d. Overscroll: the pull at the ends

The native list does not stop dead at the top. The content follows the finger
a little past the edge, then comes back.

Rule, at the top of a list:

- When the finger pulls down past the first item, the content moves down by
  `min(pull * overscrollFactor, overscrollMax)`. The header stays fixed, so an
  empty black gap opens between the header and the first row.
- The resistance grows with the pull: the first `48 dp` follows the finger at
  `overscrollFactor`, after that at `overscrollFactor / 2`.
- The content only moves. It does not scale during a pull, and the rows keep
  their size.
- On release, the content returns to 0 in `overscrollReturn` with the
  decelerate curve. It stops at 0 and never overshoots or springs.
- At the bottom of a list the same rule runs the other way: the last row moves
  up and a gap opens under the app bar.
- No glow, no stretch effect, no bounce past the start.
- Nothing happens when the list is shorter than the screen.

### Page turn squeeze (horizontal)

When one page leaves for another, it does not only slide. From the `vianium
circle menu and page squish` video:

- The old page squeezes to `pageTurnSqueeze` and tilts `pageTilt` while it
  slides out. It does not shrink more than that, and it does not fade to zero
  before it is gone.
- The new page comes in at `pageInAlpha` and reaches 1 as it lands. It never
  scales.
- Both pages share one `graphicsLayer` each. Do not add a third effect.
- This squeeze is not the scroll squeeze and it is not the panorama. It runs
  once, during the page change, and ends at 0.

### Fast squeeze

The squeeze in 5c grows with the scroll distance. Add a second, smaller part
that grows with the speed, so a hard fling squeezes the page a little more:

- `k` is the same speed factor as the tilt in 5b.
- `scale = squeezeAtTop - (squeezeAtTop - squeezeMax) * q - (squeezeAtTop - squeezeFastMax) * k`.
- Clamp `scale` to `squeezeFastMax` at the lowest. When the fling slows, `k`
  falls to 0 and the page returns to the scroll squeeze on its own.
- Both parts use the one `graphicsLayer` with the tilt. Single rows still never
  scale.

## 5e. App open and close: the tile stays

This is the Windows Phone launch, taken from the videos (`loading and leaving
the app`, `Office example`, `vianium circle menu and page squish`). The tapped
tile is the only thing that moves. There is no splash picture and no logo.

Tokens: the launch names in the one list under section 5.

Rule, on release of a tap on a tile:

- The launch starts at once. Do not wait for the 6b tilt to return.
- Every other tile, the wallpaper and the tile labels fade out where they are
  in `launchFade`, linear. The whole grid also shrinks a little to
  `launchScale` around the screen centre, so the pressed tile seems to move
  inwards while it keeps its own cell. Do not slide a tile.
- The pressed tile stays on its grid cell for `launchHold`, then it tilts
  `launchTilt` around its own centre and fades out in `launchFade`.
- The screen is black for the rest of the time. The status bar stays.
- The new page slides in with the normal page in. Do not add a second effect on
  top of the page in.
- The same rule runs for a row of the app list (18b, 18d, 18i): every other
  row fades where it is in 0.1 s, the pressed row stays at its place with its
  62 tile and its label, and nothing slides.
- An app that brings its own white splash page plays the tilted card of 18i:
  the card arrives at `splashCardScale` 0.75 and `splashCardTurn` 9° and
  straightens in `splashCardIn` 400 ms. The shell never draws that card and
  never fades it.
- Total black between the tile and the page: at most 120 ms. If the work is
  longer than that, show the loading screen (5g) on the black page. Never a
  white flash, never a splash picture, never a zoom of the icon.
- Close (Back or the close button): the page leaves with the page pop rule.
  The Start grid returns on black: all tiles appear at `launchDim` opacity at
  once and go to 1 in `launchFade`. The tapped tile is not special on the way
  back. The page below the grid does not slide in.
- While the grid fades in, it does not scroll and it does not accept a tap
  until it is at full opacity.
- Disable the tilt parts when the system asks for reduced motion. Keep the
  fades.

What the videos show, and what not to copy:

- The tapped tile tilts only a few degrees, and only at the end. Do not spin
  it, do not flip it, do not grow it.
- The status bar is visible during the whole launch. Do not hide it.
- The neighbour page never shows during the launch.

## 5f. Pivot: titles that swap inside one page

A page with tabs (for example `audio`: `volume`, `output`) uses the native
pivot, not a tab bar. From the `settings example` and `Settings` videos.

Tokens: the pivot names in the one list under section 5.

Rule:

- At rest the header shows the current title at full white on
  `contentMargin`, and the next title after `pivotTitleGap` 24 clear, at
  `pivotGhost` 0.3 of the same size (18i t2.20, 18e t1.23). If the next title
  does not fit, it is cut by the screen edge. Never shrink a title to make the
  next one fit, and never fill the rest of the line with a subtitle, a date, a
  count or a logo.
- The two words are one line. The gap between them is `pivotTitleGap` at rest
  and while the finger moves: the next title does not come in from a page
  away, and the gap never closes.
- While the finger moves, the line follows it one to one. The current title
  stays white and the next stays at `pivotGhost`; only the position changes.
- On release the line travels the ink width of the current title plus
  `pivotTitleGap`, in `pivotSlide` with `pivotCurve`. The next title lands on
  `contentMargin`, the old one leaves to the left, and the word that lands
  goes from `pivotGhost` to white in the same time. The third title then shows
  at 0.3 after the same 24 clear.
- While they move, a 1 dp line in `border` colour sits between the two titles.
  It is part of the move and goes away when the title settles.
- The content below follows the title after `pivotStagger`: the rows are a
  page of their own, so they travel one page width, land a little later than
  the title line, and fade from `pivotGhostRows` to 1. The list is never
  visible outside the screen. The rules below hold the details.
- A tap on a title does the same move without a follow swipe.
- Do not add a tab bar, an underline, a pill, a page indicator or a scrollable
  title strip. The title strip only moves when the page moves.
- The app bar does not move or change.
- A vertical scroll inside a tab never moves the titles.

### The loop (from the `settings example` and `settings pop up menu` videos)

- The pivot is endless in both directions. Swipe left forever and the tabs go
  round: after the last one comes the first, then the second, and so on.
  Swipe right and the same happens backwards. The finger never reaches an end,
  and there is never a hard edge, a gap or a stop.
- Build it as one long strip with a virtual page index that wraps by
  `pageCount`. Do not rebuild the page list and do not jump the scroll back to
  0 at the end: at the seam, the only thing that changes is which tab index
  the strip shows.
- The list is one page of that strip and is exactly one screen wide, so the
  same rows land in the same place every time. The title line is not a page:
  it holds two words only, 24 apart, so a loop reads as two titles that
  alternate forever.

### The grey text while it moves

- The incoming page is grey, not white: its title sits at `pivotGhost` 0.3 and
  its rows at `pivotGhostRows` 0.3 too, and both reach 1 as the page lands.
- The leaving page goes the other way: full white, then down to
  `pivotGhostRows` and out. Do not fade it to black and do not fade it to 0
  before it is off the screen.
- The title line and the rows take the same alpha change at the same time.
  Do not fade row by row and do not fade the title before the rows.

### The rows lag behind the title

- On a swipe, the title line starts to move at once and travels its own width
  plus `pivotTitleGap`. The rows start a little later (`pivotStagger`), travel
  one page width, and land after the title.
- In the `settings pop up menu` video the title had already landed while the
  rows still sat about 220 dp to the right, then slid in. That is the look:
  the title leads, the list follows.
- The rows never show outside the screen and never overlap the next tab.
- Do not move the rows with a different curve. Same `pivotCurve`, only a
  later start.
- On a tap of a title, the same rule runs: title first, rows after the
  stagger.
- When the app is opened directly on tab 3, the rows are already in place and
  nothing runs.

## 5g. Loading and the volume panel

The two dark overlays that the videos show (`loading and leaving the app`,
`sound bar`). Both are native: no spinner ring, no card, no scrim.

### Loading screen (from `loading and leaving the app`)

- Black page, no header, no app bar. The status bar is visible.
- Show it only for work that is longer than 400 ms. Below that, stay black
  (5e) and go on.
- The word `loading…` in `loadingText` 20 sp Light, white, centred on the
  screen. The ellipsis is part of the string, so the word never shows alone.
- On the line above: `loadingDots` accent dots, `loadingDot` 4 dp round,
  `loadingDotGap` 20 dp between centres, sitting `loadingDotRise` 15 dp above
  the top of the word's capital letters. The dots do not sit on the text line
  and do not touch the word.
- The dots are born 70 dp left of the word's left edge, ease into a pack of
  `loadingDots`, and leave 70 dp right of the word's right edge. Inside the
  pack the gap stays 20 dp; it opens only at the two ends of the pack.
- One pass per `progressLoop` 1200 ms, linear, then the pass starts again. The
  leading dots run ahead and the rest catch up, so the group looks like a
  short train. Do not blink, bounce, reverse, grow a dot or pulse its alpha.
- The word and the dots never move up, down or sideways. Only the dots
  travel.
- Nothing else is on screen. No ring, no percentage, no logo, no cancel
  button, no bar.
- With reduced motion the dots stay still at full accent and the word stays
  centred.

### Progress at the bottom of a page (from `redirection for installation …`)

When a page does work and keeps its content visible (a file copy, an install,
a download), the progress sits on the bottom edge. Not a spinner, not a dialog,
not a percent in the middle of the page.

- The bar is full width on the bottom edge, `progressBarH` 32 dp tall, filled
  with the accent at `progressDim` 0.75 over black. No border, no shadow, no
  rounded corner, no gap above the screen edge.
- Indeterminate: `progressDots` white dots, `progressDot` 4 dp,
  `progressDotGap` 8 dp, `progressPad` 10 dp in from the right edge, on the
  vertical centre of the bar. They step to the right, one step per
  `progressLoop`, and a new one enters on the left as one leaves on the right.
- Determinate: the accent part grows from the left edge. The three dots sit at
  its right end and stop moving. No number on the bar; the number, if a page
  needs one, is body text on the page.
- The bar lies over the bottom of the list. It does not push the content up
  and it does not hide the last row: the list keeps its bottom inset.
- When the work ends, the bar is gone in the next frame. Do not fade it, do
  not slide it, do not turn it green.

### Volume panel

- It drops from the top edge over everything, the app bar included, and it
  covers the status bar. Fill `volumeFill`, full width, no border, no shadow,
  no rounded corner.
- The page behind keeps its brightness and does not move.
- One group per stream, `volumeRow` per line:
  - line 1: the value in `volumeBig` Light, then ` / ` and the max in
    `volumeMax` at 60 % white, then the stream label 20 sp white, then a
    chevron at the right edge on the first group only;
  - line 2: the slider row from section 6 with its icon.
- Below the groups, one caps row (`vibrate`) with a chevron, as in section 8.
- The panel height is the height of its content. Do not stretch it.
- Motion: the panel is drawn at full height, anchored to the top, and starts
  translated up by its own height. It moves to 0 in `volumeIn`, decelerate,
  and back up in `volumeOut`. The rows do not animate one by one.
- A tap outside the panel, on the page, closes it. Back closes it. The chevron
  opens the `audio` page, which uses the same two groups and no panel.
- Changing a value updates the number and the track at once. No snap until
  the finger is up.

## 5h. Panorama: one wide page

Some pages are wider than the screen (the hub pages in `Xbox music` and
`Office example`). They are one page with several sections, not several pages.

Tokens: the panorama names in the one list under section 5.

Rule:

- The panorama holds one section per screen width, side by side in one
  horizontal strip. Section 1 starts at `contentMargin`; every section after
  it starts one page width further.
- The finger drags the strip one to one, with no easing. Only one axis moves:
  a vertical drag scrolls the current section (5b, 5c), a horizontal drag pans
  the strip.
- The big wordmark and the background picture pan at `panoramaParallax`, so
  they move slower than the sections and can run past both screen edges. They
  are clipped to the screen. Do not fade them, do not scale them.
- The page title of a section is its pivot title (5f) and it sits above the
  section's content. A section that is not the current one shows its title
  only when it comes onto the screen.
- Snap on release: the strip goes to the nearest section start in
  `panoramaSnap` with `panoramaCurve`. It stops exactly on the start, and it
  never overshoots.
- At the first and last section the strip resists like 5d: the content moves
  `panoramaFactor` of the pull, up to `panoramaMax`, and returns on release.
  No glow, no bounce, no rubber band past the edges.
- The app bar, the caps app name and the status bar do not move.
- The squeeze from 5c applies to the current section only, and it is not used
  during a horizontal pan.
- Back leaves the whole panorama, not one section.
- No dots, no page indicator, no arrows, no scroll bar for the horizontal axis.
- With reduced motion, the snap still runs, but the parallax is off.

What not to do:

- Do not build a panorama out of a horizontal pager of separate pages with
  their own app bars. One page, one app bar, one strip.
- Do not animate the section widths. The strip moves, nothing resizes.
- Do not let a section be half shown at rest. At rest, a section starts at
  `contentMargin`.

## 5i. The big text above: scale and place

The size of the header is the part that makes a page look like Windows Phone.
The videos give two sizes, and only two (measured in section 4):

- Page title, `titleSize` 60 sp Light: ink 52 tall, ink top at 96, left edge
  at `contentMargin` 24. One line, lowercase.
- Hub wordmark, `wordmarkSize` 120 sp Light: ink 111 tall, same 24 left edge.
  In `xbox music` the word is wider than the screen and is cut by the screen
  edge, mid letter. That is correct.

Rules:

- Left aligned at `contentMargin`, never centred, never justified.
- No wrap, no auto-fit, no squeeze to the screen, no letter spacing added or
  removed to fill a line.
- A word longer than the screen is clipped at the screen edge. Do not shrink
  it to fit and do not break it onto a second line.
- A short word leaves the rest of the line empty. Nothing fills that space.
  The empty right side is part of the look, not a gap to fix.
- The baseline sits where section 4 measured it: ink top 96 for the page
  title, with the caps app name 20 sp above it at ink top 56. Do not move the
  title up when it is short and do not push it down when it is long.
- One big line per page. Do not stack a title and a subtitle in big type. The
  second line, if a page needs one, is body text at 20 sp.
- The big text does not move when the content scrolls (the collapse rule in
  5b is the only thing that touches it).

## 6. Widget catalogue

Write these once, in `ui-metro/widgets`, and use them everywhere. No page may
hand-roll a control.

- **MetroButton**: square, 1 dp white border, lowercase label, accent fill on
  press, disabled = 40 % white text and border.
- **MetroTextBox**: square, 1 dp border, 2 dp accent border on focus, label in
  small caps above, placeholder in 60 % white, no floating label. If it holds
  a choice, it opens the white dropdown panel in place (section 7), not a
  spinner and not a dialog.
- **MetroToggle**: the native Windows Phone switch, not a pill and not an
  Android switch. Track `toggleWidth` x `toggleHeight`, square corners, a
  `toggleBorder` white outline, no rounding, no shadow. A square white knob
  `toggleKnob` wide and the height of the track minus the border, with 1 dp of
  air around it. Off: black fill, knob at the left end. On: `toggleOnFill`
  accent fill from the left edge to the knob, knob at the right end, the white
  outline stays. The whole row is the tap target, not only the switch. Motion:
  `toggle`, linear, the knob moves and the fill changes together. No bounce,
  no grow, no ripple. The row that holds it: label in `rowLabel` gray on top,
  the value word (`on` / `off`) in `rowValue` white at the left, and the switch
  at the right edge, `contentMargin` from the side.
- **MetroCheck / MetroRadio**: as in the tokens. Whole row is the tap target.
- **MetroSlider**: the native WP volume slider, not an Android one. A row with
  an icon `24` at the left, `sliderGap`, then the track: `sliderTrack` tall, no
  radius, `sliderRest` grey for the empty part and the accent for the filled
  part from the left edge to the thumb. The thumb is a white rectangle
  `sliderThumbW` x `sliderThumbH`, square, centred on the track, no shadow, no
  circle. Tap targets 48 dp. The thumb follows the finger one to one; a tap on
  the track moves the thumb there in `sliderSnap` with the decelerate curve.
  No tick marks, no tooltip, no bounce. When the value is at 0, the icon turns
  accent and the level number is still shown.
- **Slider group** (the `audio` page uses this, from the reference picture): a
  value line `big value / max label` with the big value in `sliderValue` Light,
  then the slider row with its icon, then one `rowGap`. Two groups stack with
  a `24` gap. A caps row with a chevron may sit under them; it is the normal
  list row, uppercase, with the chevron at the right edge.
- **MetroListRow**: left image or icon, primary, secondary, optional right
  value in `listSecondary` 60 % white, optional chevron. No divider.
- **MetroTile**: square or wide, icon top left, label bottom left, optional
  counter bottom right on an accent square with a white number.
- **MetroSectionHeader**: uppercase `sectionLabel`, 60 % white.
- **MetroPivotHeader**: app name plus titles, handles the swipe and the loop.
- **MetroPanorama**: the wide page from 5h. One app bar, one strip, a
  parallax wordmark and background, snap at rest. Sections are plain content.
- **MetroProgressBar**: the bottom bar of 5g with its three dots; a page
  passes a progress from 0 to 1 or `null` for no end.
- **MetroProgressDots**: `loadingDots` dots on the line above the `loading…`
  word, as in 5g. Not a spinner, not a ring, not a bar.
- **MetroDropdown**: the white in-place select panel, with the field it
  belongs to. See section 7.
- **MetroContextMenu**, **MetroListPickerPage**, **MetroMessageDialog**,
  **MetroToast**: see section 7.
- **MetroVolumeOverlay**: the top panel from 5g, with the two slider groups
  and the caps row. It is one widget, used by the game page and by `audio`.
- **MetroEmptyState**: centered icon, title 20 sp, one line of `listSecondary` gray.
- **MetroErrorBanner**: dark strip under the header, accent left bar 4 dp,
  message 20 sp, dismiss by tap.
- **GameSurface**: the emulator picture, black letterbox, no controls.

## 6b. Tile press: the point goes in

A Metro tile is not a flat highlight. It tilts around the finger, so the pressed
point goes into the screen and the far side comes up. Build this rule for every
tile, wide tile and counter tile.

Tokens: the tile press names in the one list under section 5. A large
`cameraDistance` keeps the tilt subtle.

Rule:

- On touch down, wait `tileTiltStart`. Then move to the pressed state in
  `tilePress`: `scale = tileScalePressed`, dim to `tileDimPressed`, and a tilt
  whose axis comes from the touch point.
- Work out the offset from the tile centre, `dx` and `dy`, as -1 to 1.
  `rotationY = -dx * tileTiltMax`, `rotationX = dy * tileTiltMax`.
  The pivot is the tile centre; the perspective makes the pressed point go in.
- Example: a touch in the bottom-left corner gives `rotationX = tileTiltMax`
  and `rotationY = tileTiltMax`, so that corner sinks and the top-right corner
  rises.
- Only the first pointer counts. If the finger leaves the tile, return to rest
  in `tileTiltReturn` and cancel the press.
- On release: return to rest in `tileTiltReturn` with decelerate. Do not snap.
- On a launch: the tilt returns while the page transition starts. Do not wait.
- On a long press: keep the tilt, then dim the whole page by `overlayDim` and
  open the context menu. Release the tilt when the menu is fully open.
- Apply it with `graphicsLayer` on the tile. No per-frame allocation, no
  recomposition per pointer move: read the pointer in a lambda and update the
  layer values directly.
- No ripple, no growing circle, no vibration.

What not to do:

- Do not tilt toward the finger (the near corner must sink, not rise).
- Do not tilt the label and the icon separately.
- Do not tilt a list row; rows only dim.
- Do not tilt when the system asks for reduced motion.

## 6c. Accent colour and theme

The accent is one colour, and it paints the app: the tile fill, the switch,
the slider, the dropdown border, the selected row, a link and the counter. The
user picks it on the `theme` page, and the choice is saved.

Palette, 4 columns x 5 rows, in this order. Use these exact values:

| Row | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | lime `#A4C400` | green `#60A917` | emerald `#008A00` | teal `#00ABA9` |
| 2 | cyan `#1BA1E2` | cobalt `#0050EF` | indigo `#6A00FF` | violet `#AA00FF` |
| 3 | pink `#F472D0` | magenta `#D80073` | crimson `#A20025` | red `#E51400` |
| 4 | orange `#FA6800` | amber `#F0A30A` | yellow `#E3C800` | brown `#825A2C` |
| 5 | olive `#6D8764` | steel `#647687` | mauve `#76608A` | taupe `#87794E` |

Page `theme`:

- The header shows only the caps app name. No big title.
- Text field `background`: black fill, 1 dp white border, the word `dark` or
  `light` in white `fieldText`, left padding 12. Tap opens the white
  dropdown (section 7) with two items.
- Text field `accent colour`: the same box, with a `20` square swatch of the
  current accent at the left, 12 from the border, then the colour name in
  white. Tap opens the full page `accent colours`.
- The label above each field is `rowLabel` gray, with `rowGap` under it.
- Short paragraph under the header: 20 sp white, 1.4 line height, one accent
  word inside it, left `contentMargin`.
- Button `choose photo`: 56 tall, 1 dp white border, black fill, white 20 sp,
  square, width to fit the text plus 24 padding on each side.
- No live tile preview, no card, no rounded corner.

Page `accent colours`:

- Caps app name only, then the grid: four columns, square swatches,
  `swatchGap` between them, `contentMargin` at the sides, no border, no radius,
  no shadow, no label.
- The selected swatch shows a 2 dp white check in the centre. No outline, no
  size change.
- A tap sets the accent and returns to `theme`. Back returns and keeps the old
  colour.
- The grid scrolls if the screen is smaller than the rows.

Rules:

- Accent text is white on the accent fill. Never black text on an accent tile.
- Changing the accent repaints the app without a restart and without a
  transition. No flash, no reload.
- The choice is one value in the settings store. Read it once at start.
- `light` inverts page background to `#FFFFFF`, text to `#000000` and the app
  bar to `#DEDEDE`. Everything else keeps its size. Build dark first.

## 7. Menus, dialogs, pickers

- **App bar** (every page): a full-width strip, `appBarHeight` 72 tall,
  filled with `appBarFill`, opacity `appBarOpacity`. It covers the content, so
  a scrolled list goes under it: the page does not reserve space and does not
  move the strip. No divider line, no shadow, no gradient, no blur. The strip
  does not hide on scroll and does not move with the tilt or the squeeze
  (5b, 5c).
  - Circles: `appBarCircle` 40 across, `appBarStroke` 1.5 white outline,
    20 sp icon inside. The circles are one **group, centred on the screen**:
    the middle of the group is the middle of the screen, with `appBarGap` of
    clear space between two circles.
  - Closed, the circle row is centred in the 72 tall strip, so the circles
    are 16 from its top and from its bottom.
  - The overflow dots sit at the right, `appBarSide` from the side, on the
    same line as the circle centres.
  - On a light page the fill is `#DEDEDE` and the circles, icons and dots are
    black. Nothing else changes.
  - A page may paint the bar with the accent instead (the file page does this
    in the videos). Then the fill is the accent and the circles, icons, labels
    and dots are white. Height, padding, spacing and motion do not change. One
    choice per page, never a gradient.
  - Pressing a circle does not ripple and does not grow. The glyph and the
    ring go to 50 % white for the length of the press, then act.
- **Circle labels**: in the closed bar, a circle has no label. In the open
  menu, each circle shows a label under it: `appBarLabel` 13 sp, centred,
  `appBarLabelGap` 4 below the circle, up to two lines, as written. The label
  is the same colour as the ring. It never appears while the bar is closed,
  and it never wraps to three lines.
- **Overflow dots**: three round dots, `appBarDots` wide, `appBarDotsGap`
  between them, on the same line as the circle centres. Not an icon, not a
  glyph with a shadow. A tap on the dots opens the bar menu.
- **App bar motion** (measured from the videos):
  - The strip is the same element in both states. Closed it is 72 tall, open
    it grows upward to the height of its content (351 for two circles and four
    items, 166 for two circles and one item). Its bottom edge never moves and
    the page below never jumps.
  - The circle row and the dots move **up with the strip**: they stay 12 under
    the strip's top edge. Do not pin them to the screen bottom and do not
    animate them on their own.
  - The labels fade in with the strip: their alpha is the panel's grown part
    over its full grown part, 0 closed and 1 open. No separate timer, no
    slide of a label.
  - The item list is drawn under the labels and moves with the strip too. Its
    rows are `menuRow` 60 tall, `menuLabel` 30, `menuLeft` 24 from the side,
    and the last row ends `menuBottomInset` 10 above the screen edge.
  - Open in `overflowIn` 300 ms, decelerate. Close in the same time, same
    curve. Not a pop, not a card that slides in from the side, not a sheet.
- **Context menu** (long press on a row): dark box `#1F1F1F`, 1 dp border,
  square corners, no shadow. Left edge at the row start, open above the finger.
  Items 48 dp, 20 sp, left margin 12. Tap outside closes the menu, and the row
  drops its pressed state.
- **Bar menu** (the "..." in the app bar): the bar itself opens up. It does
  not become an Android popup, a sheet or a floating card, and it does not
  dim the page. The grey strip grows from `appBarHeight` to the height of its
  content, up to `appBarMenuMax` of the screen. The circles stay at the top of
  the strip and get their labels. Below them sits the item list on the same
  grey fill:
  - items: `menuRow` tall, `menuLabel` text, lowercase, white, left margin
    `menuLeft`, no icon, no divider, no selection bar;
  - the last item ends `menuBottomInset` above the screen edge;
  - the page behind keeps its normal brightness and does not scroll;
  - a tap on the page closes the menu, and so does Back;
  - while the menu is open, a second tap on the dots closes it.
  Motion: the panel is drawn at full height, anchored to the bottom, and it
  starts translated down by `panelHeight - appBarHeight`. It moves to 0 in
  `overflowIn` with the decelerate curve. The circle row and the dots move up
  with it, and the labels fade in with it (see App bar motion above). The page
  above the strip never jumps.
- **Dropdown** (2 to 5 short options, the native Windows Phone select): the
  field opens in place, as a white panel that covers the field and drops over
  the page below it. It is not a dialog and it has no dark scrim. The page
  keeps its brightness.
  - panel: `dropdownFill` white, no border, no shadow, width equal to the
    field, top edge at the field top;
  - items: `dropdownRow` tall, `dropdownText` black, `menuLeft` from the left;
    the selected item is an accent fill with white text; a pressed item is the
    accent at 30 %;
  - the field turns white while the panel is open and shows its value in the
    accent colour. When the panel closes, the field goes back to black with
    its white outline;
  - up to `dropdownMax` items are shown; with more options use the list picker;
  - motion: the panel grows from the field height to its full height in
    `dropdownIn`, decelerate, with a 0 to 1 fade. No slide, no spring;
  - a tap on an item sets the value and closes the panel; a tap outside or
    Back closes it and keeps the old value;
  - while the panel is open, the field keeps its outline. The page below the
    panel keeps its brightness and does not dim.
- **List picker** (more than 5 options, or labels too long for a panel): a full
  page with the same header zone, rows 72 dp, radio circle on the right,
  selected value marked. Opens with the page transition. Never a dialog.
- **Message dialog**: black panel, no card, no rounded corner, no shadow.
  Title 30 sp, message 20 sp, up to two buttons in one row at the bottom, 24 dp
  from the edges.
- **Message panel** (an error on a page that is already open, from the
  `loading and leaving the app` video): it sits at the top, 24 dp under the
  status bar, `contentMargin` from each side. Black fill, no border, no
  shadow, no scrim. Title 20 sp white, message 20 sp at 60 % white, then one
  button (`close`) with a 1.5 dp white outline, left aligned. It is not
  centred and it does not cover the whole page. It goes away on the button,
  on Back, or after `toastLife`.
- **Toast**: dark box at the top under the status bar, `toastLife`, fade only,
  no slide.
- **Progress dialog**: never. Use the dots inside the page instead.

## 8. Pages

`system` — tiles: settings, graphics, controls, audio, gpu driver, system
files, theme, home.

`library` — search box, then a list of games: cover 48, title, subtitle,
last played, play count as the right value, context menu on long press (play,
favorite, remove, properties), empty state. App bar: `install cia` and
`refresh` as circles, then the overflow dots.

`about` — logo, name, version, one line of description, two wide tiles
(licenses, source code), one line of copyright.

`settings` pages — grouped rows with section headers. Each row follows the
native Settings layout of the NFC picture:

- label: `rowLabel` gray, no bold, top of the row;
- value: `rowValue` white, one line, directly under the label
  (`internal resolution` / `native`);
- the control, if any, at the right edge and vertically level with the value:
  `MetroToggle` for on and off, or a chevron for the dropdown and the picker;
- description: `rowDescription` at `rowDescriptionAlpha`, up to 4 lines,
  `rowGap` under the value;
- `rowGap` between rows, no divider line.

Use `MetroToggle` for on and off, and `MetroListPickerPage` for a choice. No
Android switch.

`in-game` — full-screen game picture, no header. Back opens the overflow menu
instead of leaving. The app bar hides after 3 s and returns on tap. A volume
key press or a tap on a volume circle opens `MetroVolumeOverlay` (5g) over
the picture, and it closes after 3 s of no touch.

`audio` — the caps app name, then two slider groups as in 5g (`volume`,
`media`), one caps row `vibrate` with a chevron, and a `select output` row.
Same order and same numbers as the volume panel, no panel.

`theme` — the caps header, one paragraph, the `background` field, the `accent
colour` field and the `choose photo` button (6c). Page `accent colours` sits on
top of it with the swatch grid.

`licenses` — plain scrollable text, 20 sp, no cards.

## 8b. App list: group letters

From `redirection for installation and files generally`. The app list is not a
plain list: the apps are grouped by their first letter, and each group opens
with a letter row.

- One app row: the 62 square icon tile at x 86, `appLabelGap` 20 clear, then
  the app name 30 sp white on one line. Row pitch `appRow` 72.
- The letter row uses the same 62 square slot, with no icon: `letterStroke`
  3 dp accent border, black inside, the capital letter 30 sp Light in the
  accent, centred. The letter is the first letter of the group.
- The letter row scrolls with its group like any other row. It is not sticky.
  When it leaves the top of the screen it is gone, and the next group brings
  its own letter.
- At the size of the videos the two vertical edges of a letter tile look like
  one hairline. That is the only vertical line in the list. Do not add a
  divider column, a sticky letter banner, an index strip on the right or a
  letter picker.
- The search button is a circle `appSearch` 40 at x 24, y 56, white,
  `appSearchStroke` 2, with a magnifier 20. It does not scroll; the list goes
  under it.
- No caps app name on this page. The list starts under the status bar.
- The list scrolls by 5b and squeezes by 5c. A letter row takes no press
  effect; a tap on it does nothing.
- A tap on an app opens it with 5e. A long press opens the app bar menu (7).
- Do not sort the list by anything but the name, and do not show the count of
  apps.

## 8c. Path line (breadcrumb)

For a page that holds folders and files, the path sits under the caps app
name. From `redirection for installation and files generally`.

- Ink top 100, x `contentMargin` 24. `crumbSize` 20 sp. One line.
- The path is a row of segments, oldest first, split by a chevron `›`
  (`crumbChevron` 14) with `crumbGap` 8 of clear space on each side.
- The current folder and its chevron are in the accent. Every older segment
  is white. No underline, no box, no fill behind a segment.
- The line never wraps. When the path is wider than the screen, cut it on the
  left and keep the current folder at the right.
- A tap on an older segment goes back to that folder in one step. The last
  chevron does nothing.
- The line does not scroll and does not collapse. The list scrolls under it and
  starts below the line.
- A folder change swaps the line in one frame. No slide, no fade, no spinner.
- No back arrow in the line. Back is the system Back (11), and it goes up one
  folder.

## 9. Lightweight rules

- Start the shell with no core, no network, no work on the main thread.
- No background service unless the user starts a game.
- No analytics, no crash reporter, no ads, no update checker in v1.
- Load settings once, lazily, from one typed store. No reflection.
- Images: decode at the size you draw. Cache covers in memory only, bounded.
- The UI must survive a 96 MB heap, not counting the core: treat a large cover
  as 48 dp, not full size.
- Pause the core when the app is not visible. Stop the render loop when paused.
- Keep the release APK free of debug symbols, unused ABI splits and unused
  resources.
- Show a first frame fast: draw the tile grid before any file scan.

## 10. Performance targets

Targets for a mid-range 2023 phone, measured, not assumed:

- Cold start to first shell frame: under 800 ms.
- Shell memory, idle: under 120 MB total.
- Release APK, arm64: under 40 MB including the core.
- Dropped frames in the shell: under 1 % of frames.
- No frame over 16.6 ms while scrolling a 200 item list.
- Game start from tap to first emulated frame: under 1.5 s, excluding shader
  build.

Method:

- Macrobenchmark for start time, Perfetto trace for frames, `dumpsys meminfo`
  for memory, the APK file size for size.
- Record the numbers in `design/bench.md` before and after each change.
- A change that does not improve a number, or that improves one and worsens
  another, is rejected.

## 11. Navigation and Back

- One page stack. Back uses the page pop row: the current page leaves to the
  right, and the page below comes in from the left. Never use page out, which
  moves left.
- Back on `system` closes the app.
- Back while an overlay is open closes the overlay only.
- Back in a picker returns to the previous page and keeps the old value.
- No double transition: the popped page is not rebuilt from scratch.

## 12. Accessibility and text

- Every icon button has a screen-reader label.
- Tap targets at least 48 dp, even if the glyph is 22.
- Text scale up to 1.3 must not clip list rows; the row grows.
- Contrast: white on black. 60 % white is only for secondary text and the
  resting app name.
- No text in images. No color as the only signal.

## 13. Build

- `minSdk` as high as the core allows, `targetSdk` current.
- Release: R8 on, resource shrink on, `arm64-v8a` only, no debug symbols.
- C++: `-O3 -flto -DNDEBUG`, no exceptions across the JNI border.
- Version code and name in one place. The about page reads them.

## 14. Verification

1. Put the reference screenshots in `design/reference/`.
2. Debug overlay: reference at 50 % over the app, plus 8 dp grid.
3. Screenshot at 768 × 1340 px and at 540 × 960 px (360 dp wide).
4. Measure: app name top, title baseline, first content row, app bar top.
   Each within 2 px of the reference.
5. Save comparisons as `design/compare/<page>-<date>.png`.
6. Check the motion with a screen recording at 60 fps: page in must last
   `pageInDuration`, and no frame may show neighbour content.

## 15. Acceptance checklist

- [ ] No Material component or theme on the classpath.
- [ ] No Android dialog, menu, toast, switch or progress widget in the app.
- [ ] No neighbour page content visible at any point of a swipe.
- [ ] The last page swipes on to the first, and back.
- [ ] Only neighbour titles show, at `neighbourTitleAlpha` white, same size.
- [ ] The header is fixed while the content scrolls.
- [ ] The big title collapses under the caps app name when the list scrolls,
  and comes back when it returns.
- [ ] A fast fling tilts the content to `tiltMax` and lifts it `liftMax`, then
  returns in `tiltReturn` with no overshoot.
- [ ] A scrolled page squeezes to `squeezeMax` and the tiles move closer
  together, with the header and app bar unchanged.
- [ ] The tilt is one layer, and the app bar and header never tilt.
- [ ] Rows and icons never scale on their own: the only size change during a
  scroll is the uniform page squeeze.
- [ ] A pull past the top moves the content down, opens a black gap under the
  header, and returns in `overscrollReturn` with no glow and no overshoot.
- [ ] A hard fling squeezes the page to `squeezeFastMax`, then settles back to
  the scroll squeeze.
- [ ] Tiles: square, `tileGap` gap, no radius, no shadow, accent tile allowed.
- [ ] A pressed tile tilts around the finger, so the pressed corner sinks, and
  it returns in `tileTiltReturn` with no ripple and no vibration.
- [ ] App bar: 72 tall `appBarFill` strip, 40 wide circles with a 1.5 outline,
  centred as a group with 48 of clear space, "..." 24 from the right.
- [ ] The bar grows upward to 166 for two circles and one item, the circle
  row and the dots travel up with it, the labels fade in with the growth, and
  the page below never jumps.
- [ ] Page in takes `pageInDuration` with `pageInCurve`, and the old page
  tilts `pageTilt`.
- [ ] A tile tap fades the other tiles first, then the pressed tile tilts and
  fades, and the page comes in on black. No splash picture, no white flash.
- [ ] The grid comes back at `launchDim` and reaches full opacity in
  `launchFade`, and it takes no tap until it is full.
- [ ] A tab page swaps its title in `pivotSlide`, a hairline shows between the
  two titles while they cross, and the list follows after `pivotStagger`. No
  tab bar, no pill, no indicator.
- [ ] At rest the header holds the current title at the left margin and the
  next one at `pivotGhost`; the next title is never a page away.
- [ ] The big text is 60 sp on a page and 120 sp on a hub, left at 24, and a
  word wider than the screen is cut at the edge, never shrunk or wrapped.
- [ ] The tab strip loops forever in both directions, with no stop, no gap and
  no rebuild of the list at the seam.
- [ ] The incoming title and its rows are grey (`pivotGhost`,
  `pivotGhostRows`) and reach full white as the page lands; the leaving page
  goes grey and out.
- [ ] Loading is the `loading…` word with `loadingDots` dots flowing right on
  the line 15 dp above it, one pass per `progressLoop`, and nothing else.
- [ ] A busy page shows the bottom bar with three dots (or the accent fill
  with the dots at its end), never a spinner, a dialog or a percent.
- [ ] A list that groups by letter puts a 62 square letter tile (3 dp accent
  border, 30 sp letter) before each group, and that tile scrolls with its
  group and never sticks.
- [ ] The path line is 20 sp at ink top 100, white for older folders and accent
  for the current one, split by 14 chevrons with 8 clear, and it never wraps.
- [ ] The next pivot title sits `pivotTitleGap` 24 after the current one at
  0.3 alpha, at rest and while the line moves, and is cut by the screen edge
  when it does not fit.
- [ ] On a pivot swipe the title line travels its own width plus the gap, and
  the rows alone travel one page width.
- [ ] A launched row keeps its place and its 62 tile while every other row
  fades in 0.1 s, and an app splash card arrives at 0.75 scale and 9°, then
  straightens in 400 ms.
- [ ] The open app bar is 351 tall for two circles and four items, its items
  are 68 apart, and the circles are 82 apart with 42 clear.
- [ ] The volume panel is 300 tall, its two groups are 112 apart, and it drops
  in and out in 140 ms each way.
- [ ] A file card is 100 tall with a 135 pitch, a 56 glyph and a 20 sp date line.
- [ ] The volume panel drops from the top in `volumeIn`, covers the status bar,
  does not dim the page, and goes back in `volumeOut`.
- [ ] Type follows the measured ramp (120 / 60 / 40 / 30 / 20 / 15) and no
  other size appears in the app.
- [ ] Tiles sit 24 from the side, 12 apart, 210 square, with the label ink 12
  above the tile bottom.
- [ ] A panorama page is one page with one app bar: it pans, the wordmark
  moves at `panoramaParallax`, and it snaps to a section start with no
  overshoot and no dots.
- [ ] On a page change the old page squeezes to `pageTurnSqueeze` and tilts
  `pageTilt`, and the new page comes in at `pageInAlpha`, once, with no
  second effect.
- [ ] The open dropdown turns its field white with accent text, and its panel
  is white with black items and the selected item in the accent.
- [ ] Long press opens the Metro context menu, not an Android one.
- [ ] The slider is a thick flat track with a white square thumb, an icon at
  the left, and the accent only on the filled part.
- [ ] The switch is the square `MetroToggle`: white outline, white square
  knob, accent fill when on, black fill when off, no pill shape.
- [ ] The settings row reads label, value, control and description, like the
  native NFC page.
- [ ] The "..." dots open the bar menu: the grey strip grows in place, the
  circles keep their place and get labels, the page is not dimmed.
- [ ] The bar menu items are `menuRow` tall in `menuLabel` lowercase text, and
  Back closes the menu before it leaves the page.
- [ ] Two to five short options open the white dropdown panel in place, with
  no scrim and the selected item in the accent colour.
- [ ] More than five options, or long labels, open the full page picker.
- [ ] Five-dot progress for long work, no spinner ring.
- [ ] `theme` shows the two fields and the button, and the accent grid is four
  square swatches per row with no radius.
- [ ] A new accent repaints the app at once, with no restart and no flash.
- [ ] Every label is English, in one strings file.
- [ ] Cold start, memory, APK size and frame numbers recorded in `design/bench.md`.
- [ ] The core is not started until a game starts.
- [ ] GPLv3 notices and the source link are in the app and the repo.

## 16. Order of work

1. Repo skeleton, modules, license and notices.
2. Tokens and strings. No pages yet.
3. Overlay and screenshot tool, plus `design/bench.md`.
4. Widget catalogue, shown on one test page.
5. Header zone and the loop, on a page with dummy tiles.
6. Tiles, app bar, `system` page.
7. `library` page with a list of real files (no core).
8. `about` and `licenses`.
9. Settings pages and the picker.
10. Connect the core: start one game, stop it, check start time and memory.
11. In-game page and the overflow menu.
12. Motion pass with a screen recording, page by page.
13. Numbers pass against section 10.

Report after each step: the four measured points, the changed tokens, the
screenshot path, and the numbers. Do not go to the next step with a point more than
2 px off.

## 17. English names

Pages: `system`, `library`, `about`, `settings`, `graphics`, `controls`,
`audio`, `volume`, `licenses`.

Tiles and rows: `settings`, `graphics`, `controls`, `audio`, `gpu driver`,
`system files`, `theme`, `home`, `search`, `install cia`, `refresh`,
`multiplayer`, `folder`, `licenses`, `source code`.

Theme: `background`, `dark`, `light`, `accent colour`, `choose photo`.

Sections of a panorama or a page with tabs: `now playing`, `collection`,
`find music`, `volume`, `output`, `media`.

Accent names: `lime`, `green`, `emerald`, `teal`, `cyan`, `cobalt`, `indigo`,
`violet`, `pink`, `magenta`, `crimson`, `red`, `orange`, `amber`, `yellow`,
`brown`, `olive`, `steel`, `mauve`, `taupe`.

Settings: `internal resolution`, `accurate multiplication`, `texture filter`,
`system gpu driver`, `choose a user directory`, `change emulator settings`,
`use accurate multiplication in hardware shaders`.

Menus: `play`, `favorite`, `remove`, `properties`, `connect to artic base`,
`share log`, `install cia file`, `system files`, `gpu driver management`.

Text rules:

- Big page titles are lowercase (`system`, `library`, `about`).
- Section headers are uppercase (`GAMES`, `SYSTEM`, `ABOUT`).
- Menu items and labels: first letter capital, no full stop.
- One word for one thing. Do not mix "settings" and "options".
