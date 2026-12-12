# meydan-metro

A blank Metro frontend for a 3DS emulator, on the Azahar core. Windows Phone 8.1
look and motion, lighter and faster than the Azahar app.

This repo holds the design first. Code comes next.

## Read in this order

1. `docs/metro-ui-prompt.md`: the build prompt. Rules, sizes, motion tokens,
   widgets, pages, the checklist.
2. `docs/frame-logs.md`: section 18 of the prompt. One log for each of the ten
   reference videos, with the measured times and positions.

Where the two disagree, the frame log wins and the prompt token takes the
measured value. Section 18k lists every such case.

## The reference videos

Ten videos, 480 x 800, 30 fps. They sit in the private repo
`jaxenisr/vianiumLoL` at the root. The logs name them by file name.

## Licence

GPL-3.0, because the core is GPL-3.0. See `LICENSE`.
