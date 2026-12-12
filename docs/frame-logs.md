# Frame logs: the ten reference videos

This is section 18 of the Metro UI prompt in `docs/metro-ui-prompt.md`. Read the
prompt first. Every number here is measured from the frames.

Ten videos, 480 x 800, 30 fps or less. One video px is one dp.

How to read a log:

- Times are the source time, in seconds. `t1.73` means 1.73 s into the video.
- The source shows a 60 fps screen at 30 fps, so one source frame is 33 ms and
  the same move has half the step in each frame at 60 fps. A log line gives the
  step per 30 fps frame; when the app runs at 60 fps it shows half that step per
  frame, and the total time stays the same.
- A speed in dp/s is the step times 30. Do not copy the glare, the camera shake
  or a stutter of the recorder: several videos repeat a frame, and that repeat
  is not part of the move.
- `diff` values are measured, not seen: a cut or a whole-page swap reads above
  12, a row scroll reads below 6.
- The logs are the evidence. Where a log and a token disagree, the log wins and
  the token gets the measured value; 18k lists every such case.

## 18a. `Office example`: 8.97 s

The full launch, from a tile to a hub page with a white background.

- **t0.00–1.73:** the Start grid at rest. Photo tile at the top left, orange
  tile at the bottom right, small tiles between. No pixel moves (`diff` 0).
  The grid is the normal one: 24 margin, `tileGap` 12, 210 square tiles.
- **t1.73–2.07:** a tap lands on the orange tile, cell x 246, y 487. Every
  other tile fades out where it is, and the whole grid turns about 2° clockwise
  around the screen centre. 0.34 s, one move. The pressed tile keeps its cell:
  its corners stay at (246, 487) and (458, 697). The top left tile edge reads
  x 12 here instead of 24, which fits a grid about 4 % larger, not smaller.
  See 18k on `launchScale`.
- **t2.07–2.37:** only the pressed tile is left, still tilted 2°, still on its
  cell. The status bar stays white on black. 0.3 s.
- **t2.37–3.00:** the tile fades to black in 0.3 s and the screen is pure black
  for the rest of the second. No spinner, no logo, no white flash yet.
- **t3.00:** one frame cuts to a full white screen (`diff` 253). That is the
  app's own splash page, not the shell. The shell has done its part.
- **t3.10–5.27:** the app's white splash holds: a centred logo, a small line
  under it. Small movements every 5 frames.
- **t5.30–8.67:** the hub page, white background: a 60 tall logo above the
  wordmark `office` at `wordmarkSize` 120, ink top 96, x 24. Section title
  `locations` at 40 sp, then rows at 30 sp, `rowPitch` 86. The app bar is light
  grey `#DEDEDE` with black circles and black dots.
- **t6.30–8.50:** a horizontal pan to the next section. The wordmark and the
  rows travel left together at about 20 dp per source frame (600 dp/s), and the
  row that leaves the right edge sits at 0.3 alpha until it is gone. The pan
  ends exactly on the next section start, no overshoot.

What to copy: the 2° clockwise grid turn on a launch, the pressed tile that
keeps its cell, the black gap under the tile, and the white page as the app's
own colour. What not to copy: the app's logo animation and its sign-in line.
Those belong to that app, not to the shell.

## 18b. `Xbox music example`: 7.47 s

A launch from a row, then a black hub page with a wordmark that runs off the
screen.

- **t0.00–1.60:** the app list at rest. Letter tile `a`, then rows; letter tile
  `b`; letter tile `d`. Rows are `appRow` 72 apart.
- **t1.60–2.73:** a hard vertical fling up the list. The content moves about
  40 to 55 dp per source frame at the peak, so 1200 to 1650 dp/s; at 60 fps
  that is 20 to 27 dp per frame. The letter tiles travel with their group.
- **t2.80–3.10:** the list stops. No bounce at the end, no glow, one small
  settle of 2 frames.
- **t3.80:** a tap on the row `music`. Every other row fades to black in about
  3 frames (0.1 s) where it is. The pressed row does not move: its 62 tile
  stays at x 86, its label stays at x 167, its centre at y 329.
- **t4.23–5.10:** the app's own green splash page: one green fill, a white
  headphone mark at the centre, nothing else. 0.9 s.
- **t5.20–6.73:** the hub page, black background:
  - caps app name position is empty on this page;
  - wordmark `xbox music` at 120 sp, ink top 96, x 24, lowercase, and it is cut
    by the right edge mid letter. Do not shrink it;
  - section title `collection` at 40 sp, ink top 313, x 24, with a 6 wide green
    accent bar at x 6 to its left;
  - rows `artists`, `albums`, `songs`, `genres`, `playlists`, `radio` at 30 sp,
    ink pitch 38, x 24, no icon, no chevron;
  - the app bar is black with white circles and white dots; the circles are
    centred as a group.
- **t7.00–7.23:** a pan to the second section `get music`: the wordmark leaves
  left and the new section slides in from the right in about 0.2 s. The
  wordmark moves slower than the section, about half the distance
  (`panoramaParallax` 0.5), so it looks pinned to the background.

What to copy: the one-row launch, the grey letter row before each group, the
cut wordmark and the parallax pan. What not to copy: the green fill of the
other app.

## 18c. `loading and leaving the app`: 20.80 s

The app list with letter groups, a launch, ten seconds of `loading…`, an error
panel, and the return to Start.

- **t0.00–0.90:** the Start grid at rest.
- **t0.90–2.00:** the app list moves in from the right over the grid. At
  t1.00 the grid is still visible at the left edge and the list covers the
  right 3/4 of the screen, so this is one page move, not a fade. The list is
  the one from 8b: search circle 40 at x 24, y 56, letter tiles 62 at x 86, app
  names 30 sp at x 167, row pitch 72.
- **t2.00–3.00:** the grid is back at rest, so the list was closed again. No
  flicker, no rebuild.
- **t3.00–3.30:** a tap on a tile. The grid turns 2° and fades (18a).
- **t3.30–4.30:** black. Nothing on screen except the white status bar.
- **t4.30–14.90:** the loading page:
  - pure black, no header, no app bar, no logo, no ring;
  - `loading…` at 20 sp Light, white, ink x 207 to 270, ink top 398, so the
    word is centred on x 238 and its ink sits on the vertical middle of the
    screen;
  - five accent dots, 4 dp round, centres 20 dp apart, 15 dp above the ink top
    of the word, so on y 376 to 380;
  - the dots are born 70 dp left of the word and leave 70 dp right of it. The
    pack drifts at about 2 dp per source frame and the leading dot runs at about
    7 dp per source frame, so the train stretches and closes. One pass takes
    1.2 s (`progressLoop`), then it starts again with no pause.
- **t14.90–15.20:** the loading page is replaced by an error panel under the
  status bar, 24 from each side, black, no border. Title 20 sp white, message
  20 sp at 60 % white, then one button `close` with a 1.5 white outline, left
  aligned. It does not cover the page and there is no scrim.
- **t15.20–17.00:** the panel stays. The app bar at the bottom shows one
  circle and the dots.
- **t17.00–18.00:** the panel goes and the screen is black.
- **t18.00:** Start comes back: one tile first, at 1.0 scale, then the rest of
  the grid at `launchDim` goes to 1 in 0.15 s. The tapped tile is not special.
- **t19.00–20.80:** a vertical fling of the grid. Rows of tiles move about
  30 dp per source frame (900 dp/s); the tiles cut off at the top edge and no
  gap opens at the bottom.

What to copy: the long black gap with the `loading…` line and its dots, the
error panel shape, and the plain return to the grid. What not to copy: the
10 s wait; the shell shows the loading page only after 400 ms of work.

## 18d. `redirection for installation and files generally`: 28.16 s

The app list, a file page with a path line, the bottom progress bar, an install
dialog, and a page change back.

- **t0.00–1.00:** the app list at rest, group `v` then group `w`.
- **t1.00–3.00:** a vertical fling through the list: about 45 dp per source
  frame at the peak (1350 dp/s). The letter tiles pass with their groups and
  none of them sticks.
- **t3.00–3.50:** the list stops.
- **t4.00–7.00:** a tap on one row. The app list slides left and squeezes to
  `pageTurnSqueeze` 0.94 while the file page comes in from the right. Both
  pages are visible for about 0.3 s, and the old page never shows its content
  at the new page's edge.
- **t7.50:** the launch state: only the pressed row is on screen, black around
  it. The 62 tile at x 88, the label `windows explorer` at 30 sp starting at
  x 167, row centre y 547. Everything else has faded.
- **t9.00:** the file page at rest:
  - caps app name `windows explorer` at 20 sp, ink top 56, x 24;
  - path line at `crumbSize` 20 sp, ink top 100 to 118, x 24: `this phone`,
    chevron, `c:`, chevron, `downloads`, chevron. The current folder is the
    accent, the older parts are white, the chevrons 14 with 8 clear;
  - file cards: 100 tall, x 24 to 456, tops at 164 and 299, so a 135 pitch and
    a 35 gap. White page glyph on a blue square 56 at 12 from the card left,
    name 30 sp at x 108, size line `48.2 mb` at 20 sp and 60 % white under it;
  - the row under the caps is cut at the top edge when the list scrolls.
- **t12.00:** the bottom bar is on: full width, `progressBarH` 32, accent at
  0.75, three 4 dp white dots 8 apart at 10 from the right edge.
- **t12.00–13.50:** a small vertical scroll of the two cards, about 8 dp per
  source frame (240 dp/s).
- **t13.50–20.00:** rest. The bar is gone.
- **t21.00–22.50:** the install dialog: one panel, dark grey `#1A1A1A`, no
  scrim and no shadow, title 30 sp, body 20 sp at 60 % white over four lines,
  a vendor line 20 sp, then two buttons in one row at the bottom, each 56 tall
  with a 1.5 white outline, 24 from the sides and 12 apart: `install` at the
  left, `cancel` at the right. Both are always shown, none is filled.
- **t22.50–24.40:** the dialog goes and the cards are back in the same place.
  No dim to black.
- **t24.40:** the bottom bar again, at 0.75 accent, dots at the right.
- **t24.60–28.16:** the page goes up one folder: the folder list shows cards
  with a folder glyph, a name at 30 sp and a date line `18.06.2014 14:42:58
  +02:00` at 20 sp and 60 % white. Same card size and pitch. The path line
  drops its last part in one frame.

What to copy: the path line, the 100 tall card with the 135 pitch, the two
buttons of the dialog, the bottom bar. What not to copy: the long wait before
the bar shows.

## 18e. `settings example`: 6.80 s

The Settings pivot at the full page size, and one page change under it.

- **t0.00–0.27:** the Start grid. A tap on a tile.
- **t0.27–0.70:** the launch (18a): grid turns 2°, other tiles fade, 0.43 s.
- **t0.70–1.23:** black, status bar only.
- **t1.23–1.70:** the Settings page lands with the page in. The caps app name
  `settings` is at 20 sp, ink top 56, x 24. The pivot title is `system` at
  `titleSize` 60 sp Light, ink top 95, ink bottom 163 with its descender, and
  the next title `apps` follows on the same line after about 24 clear, at 0.3
  alpha, cut by the right edge. It is not a tab bar and it has no underline.
- **t1.70–2.23:** rest. Rows under the title: value 30 sp, description 20 sp at
  60 % white, pitch 86. No divider.
- **t2.23–3.17:** a vertical scroll of the list: about 9 dp per source frame
  (270 dp/s). The big title moves up with the scroll and fades at
  `collapseFade`, the caps app name goes to full white, the gap to the rows
  closes from 24 to 4. The rows keep their size.
- **t3.63–4.60:** a tap on a row opens a page: the old page leaves to the left
  in 0.57 s with the page out curve, the new page comes in from the right at
  `pageInAlpha` and lands at 1. No second effect, no white flash.
- **t4.60–6.80:** the page `start + design`:
  - title `start + design` at 60 sp, ink top 95, x 24, cut at the right edge
    after the first letters of the second word;
  - one paragraph at 20 sp white, 1.4 line height, one accent word inside it,
    x 24, width to x 456;
  - label `background` at 20 sp and 60 % white, then a field 56 tall, 1 dp
    white border, black fill, the value `dark` at 20 sp white at 12 from the
    left;
  - label `accent colour`, then the same field with a 20 square swatch of the
    current accent at 12 from the left, then the colour name;
  - a 56 tall button `choose a photo` with a 1 dp white border at the left
    margin;
  - one square picture preview at the right of the button row, 100 square, no
    radius.

What to copy: the 60 sp pivot title with the grey next title, the 86 pitch and
the field shapes. What not to copy: the picture preview if it does not fit the
page.

## 18f. `settings pop up menu`: 22.73 s

The pivot loop, the in-place white dropdown, the accent grid, and the page pop.

- **t0.00–2.00:** the app list comes in, then a tap on a row opens Settings:
  the pressed row stays on black for about 0.2 s, then the page lands.
- **t2.00–4.00:** the Settings pivot at rest: `system` white, `apps` grey at
  0.3, cut at the right edge. Rows pitch 86.
- **t4.00–5.00:** a horizontal swipe left. The two titles swap: the old title
  travels its own ink width plus the 24 gap to the left and leaves, and the new
  one lands on the left margin. Their gap never changes on the way. The rows
  start 60 ms later and travel one page width, so the title is already in place
  while the rows still sit about 200 dp to the right, at 0.3 alpha, and slide
  in. Total 0.5 s. The vertical hairline is visible between the two titles only
  while they move.
- **t5.00–7.00:** a second swipe, back to the first title. Same numbers. The
  strip loops: after the second tab comes the first with no stop and no jump.
- **t8.00:** the page `start + design`, title cut at the right edge.
- **t9.00–10.00:** the page scrolls down about 300 dp at 25 dp per source
  frame (750 dp/s), then stops.
- **t10.00–11.50:** a tap on the `background` field:
  - the field turns white, its border stays, the value `light` shows in the
    accent colour;
  - a white panel grows from the field down, width equal to the field, no
    border, no shadow, no scrim, and the page under it keeps its brightness;
  - two items, 64 tall each: `light` first, on the accent fill with white text
    because it is the current value, then `dark` in black on white, x 24 from
    the panel left;
  - the panel covers the page below the field. It opens in about 150 ms with a
    fade and no slide.
- **t11.50–13.00:** a tap on `light` closes the panel and the field goes back
  to black with its white outline and the new value in white.
- **t13.00–14.00:** a tap on the `accent colour` field opens the full page
  `accent colours` (page in from the right, 0.5 s).
- **t14.00:** the accent page:
  - caps app name only, ink top 56, no big title;
  - the grid: 4 columns, square swatches 102, `swatchGap` 8, x 24 to 456.
    The first row ink top 95. Five rows fill the screen from y 95 to about 640;
  - the current swatch carries a 2 dp white check at its centre. No border, no
    size change, no label;
  - a tap sets the accent and pops back at once; the app repaints in the same
    frame, no flash.
- **t17.00:** the page scrolled down to the row `show more tiles` with
  `MetroToggle` at the right, value `off`, and a phone picture under it.
- **t18.00:** a page pop: the current page leaves to the right and the page
  below comes in from the left. Both are visible for 0.3 s.
- **t20.00:** the Settings pivot again, `apps` grey at the right of `system`.
- **t22.00–22.73:** Start returns: the grid comes back at `launchDim` and
  reaches 1 in 0.15 s. The app bar opens at the top of the grid with folder
  names, and the circles travel up with it.

What to copy: the dropdown that opens in place, the 4 x 5 swatch grid, the
pivot stagger, the page pop direction. What not to copy: the folder names in
the bar; the shell uses the items of section 7.

## 18g. `sound bar`: 11.20 s

The volume panel, measured at rest and during a drag.

- **t0.00–1.90:** the Start grid at rest. Tiles 210, gap 12, margin 24.
- **t1.97–2.10:** the panel drops in from the top edge in 0.13 s,
  decelerate, and stops dead at its own height. It covers the status bar. The
  page behind keeps its brightness and does not move.
- **t2.10–7.00:** the panel at rest, fill `#000000`, no border, no shadow:
  - group 1: value `04` at 40 sp Light at x 24, ink y 20 to 41; `/10` at 20 sp
    and 60 % white right after it; the stream label at 20 sp white after a
    12 gap, one line, to x 456;
  - slider 1: bell icon 24 at x 24, 12 clear, then the track from x 64 to 456,
    10 tall at y 64 to 74. Filled part accent to x 200, the rest `#454545`. The
    thumb is a white square 14 x 24 at the fill end, no shadow, no circle;
  - group 2: value `17` and `/30` and label, ink y 132 to 153;
  - slider 2: note icon at 24, track y 180 to 190, fill to x 280;
  - caps row: icon 24 at x 24, `vibrate off` at 20 sp caps with 0.1 em, ink
    y 262 to 277, then a chevron 14 at the right edge, x 440 to 456, pointing
    up because the panel closes upward;
  - panel bottom edge at y 300. The height is the content, not a fixed size.
- **t2.10–7.00:** a slow drag on slider 1: the fill follows the finger one to
  one, the number changes with it, no snap until the finger lifts. Then the
  same on slider 2 at t7.23 to 7.43.
- **t9.00:** the panel goes back up in 0.15 s, and the page under it never
  moved during the whole time.
- **t9.00–11.20:** the grid at rest.

What to copy: the 300 tall panel, the 112 pitch between the two groups, the
caps row with the upward chevron, and the fact that the page under it is not
dimmed. What not to copy: the label text; the shell uses the English names of
section 17.

## 18h. `switch design`: 6.83 s

The `MetroToggle` and one app bar opening.

- **t0.00–1.40:** the Settings pivot at rest. A row reads `to pay` with the
  value `off` and a switch at the right edge, x 332 to 421, 29 tall, 2 dp
  white outline, black inside, a white square knob 21 at the left end.
- **t1.47–1.57:** a tap on the switch. The knob slides to the right end, the
  accent fill grows from the left edge to the knob, and the value word changes
  to `on`. One move of 0.1 s, linear, no bounce, no grow, no ripple. The white
  outline stays in both states.
- **t2.00–4.03:** rest. The switch is on, the accent fill reaches the knob.
- **t4.03–4.87:** a tap on `...` opens the app bar:
  - the strip grows upward from 72 to 351 and its bottom edge does not move;
  - the circle row and the dots travel up with the strip, 12 under its new top
    edge, and the circles stay centred as a group: the left circle at x 175 to
    215 and the right one at x 257 to 297, so their centres are 82 apart, 42
    clear, and the middle of the pair is 236, the screen centre;
  - the labels fade in with the grown part: `select` under the left circle at
    13 sp, y 524 to 537, 4 under the ring;
  - the item rows are drawn under the labels: ink tops at 573, 640, 708, 776,
    so a pitch of 68, text 30 sp at x 24, white, lowercase, no icon, no
    divider;
  - the whole open takes 0.84 s, decelerate. The prompt token `overflowIn` is
    300 ms and is too fast: set it to 840 ms.
- **t4.90–6.83:** the open bar at rest. The page behind keeps its brightness
  and does not scroll. A tap on the page closes the bar in the same 0.84 s,
  and the circles and labels travel down with it.

What to copy: the switch and the 0.84 s bar. What not to copy: the label text
and the number of items.

## 18i. `vianium circle menu and page squish`: 51.33 s

The longest video: a launch, the app bar, the app list, a file page, an install
dialog and the app's own splash card.

- **t0.00–0.43:** the Start grid. A tap on a tile at the top left.
- **t0.43–1.50:** the launch: the grid turns 2° clockwise, the other tiles fade
  in 0.3 s, and the pressed tile stays on its cell. At t1.50 it is the only
  thing on screen, with its name under it.
- **t1.50–2.20:** the tile fades. Black, status bar only.
- **t2.20–6.00:** the app page:
  - caps app name at 20 sp, ink top 56, x 24;
  - title `personal` at 60 sp Light, ink top 95, x 24, and the next title
    `groups` on the same line after 24 clear, at 0.3 alpha, not cut because it
    fits. So at rest the header may hold two words: the current one white, the
    next one grey. Rule for 5f: when the next title fits on the line, it is
    visible at `pivotGhost`; when it does not fit, it is cut at the screen edge;
  - rows: a 48 circle at x 24, initials `US` in white 15 sp at its centre, the
    name at 30 sp starting at x 96, a day word at 20 sp and 60 % white at the
    right edge, x 436 to 456. Row pitch 55, no divider, no chevron. Six rows
    fill the height under the title.
- **t6.00–6.90:** a tap on `...`. The app bar opens in 0.84 s (18h): the strip
  grows from 72 to 351, top edge at y 449, the two circles travel up to 12
  under it and their labels `search` and `new chat` fade in at 13 sp, 4 under
  the ring;
  - the circles are 40 across with a 1.5 outline, the left at x 175 to 215 and
    the right at x 257 to 297, so 42 clear between them and a group centre of
    236, the screen centre. The token `appBarGap` is 48: use 42;
  - below them the items `calls`, `contacts`, `settings`, `refresh` at 30 sp,
    ink tops 573, 640, 708, 776, so a pitch of 68. `menuRow` is 60 in section
    7: use 68;
  - the area is filled `#1A1A1A` from y 449 to the bottom edge.
- **t8.90–9.70:** a tap on the page closes the bar in 0.84 s. The page did not
  move or dim while the bar was open.
- **t9.70–12.80:** the page changes back to Start. The Start grid comes in from
  the right over the app list page, and the old page slides left and squeezes
  to 0.94. At t12.40 the grid is mid move: the tiles sit a few dp off their
  cells and the whole grid is tilted about 2°, so one page move carries one
  tilt, not two effects.
- **t12.80–19.90:** the app list with letter groups, and a hard fling: group
  `b` to group `u` in 7 s, about 40 to 55 dp per source frame at the peak
  (1200 to 1650 dp/s), about 20 to 27 dp per frame at 60 fps. The letter tiles
  travel with their groups and none sticks. Rows keep their 72 pitch and their
  62 tiles.
- **t19.90–22.50:** rest at group `v`. Rows `video`, `w`, `weather`, ... The
  search circle 40 at x 24, y 56 stays fixed while the list moves under it.
- **t22.50–24.00:** a slow drag down the list, about 6 dp per source frame
  (180 dp/s). The list follows the finger one to one.
- **t24.00–27.50:** rest.
- **t27.50–28.50:** a tap on a row opens the file page: the pressed row stays
  on black for 0.2 s, then the page comes in from the right in 0.5 s.
- **t28.50–31.50:** the file page (18d): caps at 56, path line at 100, two
  cards 100 tall at y 164 and 299. The bottom bar is on from t28.50: full
  width, 32 tall, accent at 0.75, three white dots at the right. The cards are
  not pushed up and the last one keeps its bottom inset.
- **t31.50–39.70:** the same page at rest. A tap on a card does nothing here.
- **t39.70–42.00:** the install dialog: one panel, `#1A1A1A`, no scrim, from
  the status bar down to the bottom edge; title `install the certificate?` at
  30 sp, x 24, ink top 60; body 20 sp at 60 % white, four lines, 24 wide, one
  accent link inside; a vendor line at 20 sp; two buttons at the bottom, each
  56 tall, 1.5 white outline, 24 from the sides and 12 apart, `install` at the
  left and `cancel` at the right, labels 20 sp. The page under the panel is
  not visible: the panel is opaque.
- **t42.00–43.50:** the dialog goes and the page moves up one folder: cards
  with a folder glyph, the name at 30 sp, and a date line at 20 sp and 60 %
  white under it. Same card 100 and same 135 pitch. At t43.00 the list scrolls
  up about 10 dp per source frame.
- **t43.50–45.30:** the page goes back to Start: the old page slides left and
  squeezes, the grid comes in from the right with the same 2° tilt.
- **t45.40–48.50:** the app list at the top: groups `#`, `a`, `b`, `d`, at
  rest. Letter tiles 62 with a 3 dp accent border.
- **t48.50–49.50:** a tap on the row `rovio`. Every other row fades to black
  in 0.1 s where it is, and the pressed row stays: 62 tile at x 88, label at
  30 sp at x 167, row centre y 547. Nothing slides.
- **t49.50–51.33:** the app's own splash card, and this is the one move to
  copy exactly:
  - a white page, full height, arrives at about 0.75 scale and turned about
    9° clockwise around its centre, with a developer credit line turned 90° at
    its left edge;
  - black is visible on all four sides of the card and the status bar stays
    white on the black above it;
  - in about 0.4 s the card goes to scale 1 and 0° with the page in curve, and
    fills the screen. It does not fade, does not slide and does not change its
    content during the move;
  - the shell does not own this card: an app that brings its own splash page
    plays this move, and a page with no splash stays black (5e).

What to copy: the open bar of 351 with 68 rows, the two-word header with the
grey second word, the row launch, and the tilted splash card. What not to
copy: the letter group content and the file names.

## 18j. `xbox circle menu`: 17.80 s

The app list at rest, a scroll, a row launch, a hub with a pan, and the way
back to Start.

- **t0.00–1.60:** the app list at rest: letter `#`, a row, letter `1`, a row,
  letter `a`, rows, letter `b`. Search circle 40 at x 24, y 56, row pitch 72,
  tile 62, label 30 sp.
- **t1.60–2.70:** a fast fling down the list: about 40 to 55 dp per source
  frame at the peak, 1200 to 1650 dp/s. It stops with no bounce.
- **t3.00:** a tap on the row `music`: every other row fades to black in about
  3 frames where it is, and the pressed row stays still: 62 green tile at
  x 88, label at x 167, row centre y 329. The screen is black around it. No
  zoom, no slide, no dim of the icon.
- **t4.00–5.00:** the app's green splash page: one fill and one white mark,
  nothing else. 1.0 s.
- **t5.20–11.00:** the hub page at rest (18b): wordmark cut at the right edge,
  section `collection`, rows 30 sp at a 38 pitch.
- **t11.00–12.00:** the app bar closed: 72 tall, black, two 40 circles
  centred as a group and the three dots at 24 from the right edge. The circles
  do not fade and do not move while the page pans.
- **t12.00–13.00:** a pan to `get music`: the wordmark leaves left at half the
  speed of the section, and the new section arrives with three green tiles,
  100 square, two on one line and one under them. The pan takes 0.5 s and
  stops on the section start. No dots, no arrows, no scroll bar.
- **t13.00–14.00:** a pan back to `collection`. The rows come back at 0.3
  alpha and go to 1 as they land.
- **t14.00–16.00:** the page goes back to Start: the app list slides out left
  and the grid comes in from the right. The tiles arrive with a small 2° tilt
  and settle straight. No tile grows on its own.
- **t16.00–17.80:** a fast fling of the app list under the grid: rows pass at
  about 40 dp per source frame. The grid fades in at `launchDim` to 1 in
  0.15 s and takes no tap until it is full.

What to copy: the row launch that leaves one row, the pan that halves the
wordmark, and the grid entry with one tilt. What not to copy: the green tiles.

## 18k. What the logs change in the prompt

Every line here is a measured value that differs from a token in the prompt.
Change the token, not the log.

- `overflowIn`: 300 → 840 ms. Evidence: 18h t4.03–4.87, 18i t6.00–6.90.
- `appBarGap`: 48 → 42. Evidence: 18h and 18i, circles at x 175–215 and
  257–297, centres 82 apart.
- `menuRow`: 60 → 68. Evidence: 18h label ink tops 573, 640, 708, 776.
- `Open bar height`: 166 → 351 for two circles and four items. The height is
  still computed from the content: 12 top, 40 circle, 4 gap, 17 label row,
  then `menuRow` per item, then 10 at the bottom.
- `volumeIn`, `volumeOut`: 200 and 180 → 140 and 140 ms. Evidence: 18g
  t1.97–2.10, 0.13 s each way.
- `pageInDuration`, `pageOutDuration`: 320 and 300 → about 500 and 570 ms.
  Evidence: 18e t3.63–4.60 (0.57 s out), 18i t27.50–28.50, 18f t13.00–14.00
  (0.5 s in).
- `pivotSlide`: 280 → 500 ms, with `pivotStagger` still 60. Evidence: 18f
  t4.00–5.00.
- `pivotSize`: use `titleSize` 60 for a pivot title on a page with no wordmark
  (18e t1.23, 18f t2.00), and keep `pivotSize` 40 for a section title inside a
  panorama (18b t5.20). Both are measured; they are not the same role.
- `launchFade`: 140 → 300 ms for the other tiles, and the grid turn is
  `launchTilt = 2°` clockwise for the whole grid, not only the pressed tile.
  Evidence: 18a t1.73–2.07.
- `launchScale`: 18a reads the grid a little larger (a tile edge goes from
  x 24 to x 12), 5e reads a little smaller (0.9) from the other launch video.
  Keep 0.9 until a frame from the second video is measured at the same point;
  the tilt of 2° is in both videos and is not in doubt.
- New: `splashCardScale = 0.75`, `splashCardTurn = 9°`, `splashCardIn = 400 ms`
  for an app that brings its own white splash page (18i t49.50).
- New: `pivotTitleGap = 24` and `nextPivotAlpha = 0.3`. The next pivot title
  sits 24 clear after the current title and at 0.3, at rest and while the
  finger moves; the line travels the title width plus the gap, not one page
  width, and the rows alone travel one page width. Measured gaps are 26 and
  30 in 18e t1.30 and t1.50, and 10 in 18f t2.00 mid move; use 24. This
  replaces two older lines in 5f: "the distance is one page width" and "the
  right side of the line is empty".
- New: `fileCard = 100`, `fileCardGap = 35`, `fileCardPitch = 135`,
  `fileGlyph = 56`, `fileDate = 20 sp` (18d t9.00).
- New: `volumeGroupPitch = 112`, `volumePanelBottom = 300` (18g).
- New: `dialogButton = 56`, `dialogButtonGap = 12`, `dialogFill = #1A1A1A`
  (18d t21.00, 18i t39.70).
- `progressLoop` 1200 ms is confirmed: 18c t4.30–14.90 shows one dot pass
  every 1.2 s.
