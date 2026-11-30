# assets_src

The game's pictures as indexed `.aseprite` files, one file a label: the sources WarpEngine Paint exports into
the cart's `-- <TILES>` / `-- <SPRITES>` (and `-- <MAP>`) rows: store `warpengine.tic80.place` (`SPRITES:0:<first tile>`) in the source. Edit them in the WarpEngine Toolbox's Paint (or Aseprite/LibreSprite), then export
(*Export All Sprites*, or `warpengine-paint export`). `warpengine-paint check` tells whether every export is
up to date.
