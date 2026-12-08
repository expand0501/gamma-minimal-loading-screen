# GAMMA Minimal Loading Screen

- The patch owns the loading atlas, the widescreen side panels (`ui_actor_widescreen_sidepanels.dds`, solid black), the engine's tip selector, and the mod's MCM page and translations.
- The backdrop and progress bar are fixed. The single-player tip toggle is off by default. The engine requires both tip selector functions and skips the tip when they return zero.
- The enabled selector uses Anomaly's range of 101 single-player tips, present in both languages in the supported GAMMA profiles. The supplied tables have no multiplayer tip entries.
- The loading atlas is the one from `G.A.M.M.A. UI - Expand` with the backdrop alpha set to opaque (DXT5 blocks of pixel rows 0-1539, except the progress bar slot at x 516-1535, y 1196-1207). Colours are unchanged.
- The engine draws the side panels from their own texture on screens wider than 4:3; the atlas does not cover them.
- Related installed mods: `G.A.M.M.A. UI`, `G.A.M.M.A. UI - Expand` (atlas and side panels), both `282- GAMMA Loading Screens - CS Eden` variants (atlas, screenshots), `Main Menu & MCM UI Tweaks - LCKR` (`loadscreen.script`).
- Keep level screenshot assets (`gamedata/textures/intro/`), main-menu logos, and option strings outside this patch.
- For in-game verification, load the same save with Show loading tips on and off, clicking Apply after each change. Check the black backdrop, grey progress bar, and level screenshot in both states. Check the MCM label and hint in English and Russian and confirm Default restores the off state.
