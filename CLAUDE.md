# GAMMA Minimal Loading Screen

- The patch owns the loading atlas, the engine's tip selector, and the mod's MCM page and translations.
- The backdrop and progress bar are fixed. The single-player tip toggle is off by default. The engine requires both tip selector functions and skips the tip when they return zero.
- The enabled selector uses Anomaly's range of 101 single-player tips, present in both languages in the supported GAMMA profiles. The supplied tables have no multiplayer tip entries.
- The DDS is the exact loading atlas from `G.A.M.M.A. UI - Expand`. It also matches the atlas in Expand's CS Eden sepia variant.
- Keep level screenshot assets (`gamedata/textures/intro/`), main-menu logos, and option strings outside this patch.
- For in-game verification, load the same save with Show loading tips on and off, clicking Apply after each change. Check the black backdrop, grey progress bar, and level screenshot in both states. Check the MCM label and hint in English and Russian and confirm Default restores the off state.
