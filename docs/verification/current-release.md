# Current release

- Status — Local package verified.
- Package — CursedRelics 0.2.15
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — CursedRelics-0.2.15.zip
- ZIP SHA-256 — 8457b0530c6aa4a592d9636107b9e3983d73b4a420b55da03772fadc72fbfbd9
- DLL SHA-256 — 48a16bc4ecd27ada92d547347bb53eae5fbe5455ab05d2b978f2d77f66c0826d
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../CursedRelics.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision 1402e1eb56d0a00aa5c4ab00c5b009fa71911ef0. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
