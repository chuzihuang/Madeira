# Ren'Py engine on Mac: what can and cannot be tried (fix33)

## Evidence
- renpy-build (engine libraries) requires Ubuntu 24.04, >=64GB disk,
  root portions, prepare.sh installs Ubuntu/LLVM packages.
  Source: https://github.com/renpy/renpy-build (README Requirements).
  => Running renpy-build itself on Codemagic Mac is unsupported; prepare.sh
  is apt-based and will fail on macOS. That is the exact blocker, not Xcode.
- Ren'Py iOS apps are created on Mac with Xcode from a generated Xcode
  project using prebuilt renios libraries; iOS support is work in progress.
  Source: https://nightly.renpy.org/doc/ios.html
  => A Mac CAN link/package prebuilt renios libs. That part is tryable free.

## Free routes (no paid cloud)
1. GitHub Actions Ubuntu (workflow renpy-engine.yml, manual dispatch):
   renpy-build --platform ios on ubuntu-24.04, upload renios artifact.
   Risk: 64GB disk / 6h job limit / root steps on hosted runner (estimate).
2. Mac prebuilt try (same workflow, mac-renios-try job, or Codemagic):
   download official Ren'Py 8.3.7 SDK, take its renios prebuilt libraries,
   link into Madeira as RenPyEngine.framework in a later patch.
   Codemagic steps: add a workflow with instance mac_mini_m2, xcode 26.5,
   script curl SDK tarball, unpack, list renios libs, publish as artifact.
   Do not run renpy-build/prepare.sh on the Mac.
3. ZScripter already plays Ren'Py natively; Madeira native engine is
   convenience (one library), not a blocker for playing.

## Acceptance for a try
- Artifact contains arm64 iOS static libs/frameworks for Ren'Py 8.3.x.
- Madeira patch links it behind env.MADEIRA_RENPY_NATIVE, Wine fallback kept.
- Goddesses' Whim cold start, touch/mouse/space, save/load, exit-restart.
