# Engine status (2027-01-02, fix38 bundle)

- Unity: Wine (working, user-tested).
- RPG Maker MV/MZ + TyranoScript/HTML5: WKWebView web runner (fix22/fix34).
- Ren'Py: Wine + angle2 auto (fix31). Native renios 8.3.7 prebuilt
  archive verified by ipad-engines workflow, but RenPyEngine.framework
  host (SDL window/input/saves/exit) is NOT wired yet; skeleton route
  reports wine-no-engine / wine-host-pending and falls back to Wine.
- RPG XP/VX/VX Ace (mkxp): mkxp-z v46 prebuilt + ANGLE fetched by
  workflow; MkxpEngine.framework host not wired, same fallback.
  mkxp is GPLv3 + extra terms: bundling it needs the user's explicit
  go-ahead on the attribution/source obligations first.
- SiglusEngine: fix38 identification + log only (Scene.pck +
  Gameexe.dat gold pair), Wine launch unchanged.
- KiriKiri: dropped by user, .xp3 labelled unsupported only.
- Download page (fix38, ex-fix37): paste direct zip/7z/exe link,
  auto unzip + library import; netdisk links intercepted with a
  prompt (login wall), RAR/split/password packs stated unsupported.
