# GAMMA Minimal Loading Screen

- The patch owns only `ui_actor_loadgame_screen.dds` and `loadscreen.script`.
- Keep the black backdrop, grey progress bar, and hidden tips fixed. The engine requires both tip selector functions and skips the tip when they return zero.
- The DDS is the exact loading atlas from `G.A.M.M.A. UI - Expand`. It also matches the atlas in Expand's CS Eden sepia variant.
- Keep level screenshot assets (`gamedata/textures/intro/`), main-menu logos, and option strings outside this patch.
- For in-game verification, load a save and change levels. Check the black backdrop, grey progress bar, absence of tips, and normal display of level screenshots.
