# Third-Party Notices and Provenance

This repository is an **unofficial Marrow port** of **Mod Menu** for standalone
vanilla Minecraft `26.4.1`, written in clean-room Blood. It is not made by,
endorsed by, or affiliated with Prospector, haykam821, gniftygnome,
TerraformersMC, or Mojang Studios.

## 1. Upstream: TerraformersMC/ModMenu

- **Repository:** https://github.com/TerraformersMC/ModMenu
- **Branch / Tag:** `26.4` / `v22.0.0-rc.3`
- **Pinned commit SHA:** `81db609420eef64418b83971da2e6c0ef0c10d2f` (2026-12-19)
- **License:** MIT License (`Copyright (c) 2018-2020 Prospector`)
- **License blob SHA-1:** `908c5894fe508d02cbccb1e1117c497519a2e835`
- **Verbatim license copy:** `LICENSE-UPSTREAM`
- **Nested license audit:** Full recursive scan of all 182 files at the pinned
  commit found only root `LICENSE` and `README.md`; zero nested `LICENSE*`,
  `COPYING*`, `NOTICE*`, `CREDITS*`, font, or sound files, and zero conflicting
  copyright headers in `src/`.
- **Upstream authors:** Prospector, haykam821, gniftygnome, TerraformersMC (plus
  the contributors listed in upstream `fabric.mod.json` and credited in the
  in-game Mod Menu entry).

### Imported and derived upstream static assets (MIT)

Total bundled assets: **107 files** (**36 PNGs** + **71 translation JSONs**).

- `assets/modmenu/icon.png` (16x16), `icon_large.png` (512x512),
  `java_icon.png` (16x16), `minecraft_icon.png` (9x9 original stylized grass
  icon), `unknown_icon.png` (16x16), `unknown_parent.png` (16x16).
- `assets/modmenu/textures/gui/mod_configuration.png` (256x256) and
  `parent_mod.png` (256x256).
- `assets/modmenu/textures/gui/sprites/{configure,filters,mods}/{disabled,enabled,focused}.png`
  (9 files, 20x20 each).
- `assets/modmenu/textures/gui/sprites/mods_16/{disabled,enabled,focused}.png`
  (3 files, 16x16 each): exact `crop=16:16:2:2` center crops of upstream's
  20x20 `mods/*.png` (preserving the centered 13x13 glyph without
  nearest-neighbor scaling distortion inside vanilla's 16x16 `ScaledWidgetSprites`
  menu icon buttons).
- `assets/modmenu/textures/gui/sprites/mods_16_hc/{disabled,enabled,focused}.png`
  (3 files, 16x16 each): exact `crop=16:16:2:2` center crops of upstream's
  20x20 `high_contrast` `mods/*.png` for the `high_contrast` resource pack.
- `assets/modmenu/textures/gui/overlays/high_contrast/{configure,filters,mods}/{disabled,enabled,focused}.png`
  (9 files, copied from upstream `src/main/resources/high_contrast/...`).
- `assets/modmenu/textures/gui/overlays/programmer_art/configure/{disabled,enabled,focused}.png`
  (3 files, copied from upstream `src/main/resources/programmer_art/...`).
- `assets/modmenu/lang/*.json` (all 71 upstream translation files).
  - `en_us.json` (195 keys) retains every upstream key verbatim and appends
    Marrow-specific keys (`modmenu.badge.serverOnly`, `modmenu.badge.marrow`,
    `modmenu.badge.quarantined`, `modmenu.badge.sideloaded`,
    `modmenu.permissions*`, `modmenu.dependencies`, `modmenu.link.*`, etc.).
  - `tt_ru.json` and `uz_uz.json` each had a single `U+2014` character in
    `modmenu.experimental` normalized to ASCII `-` to satisfy repository
    punctuation rules.

### Excluded upstream files

- `src/main/resources/assets/modmenu/fabric.png`: excluded (Fabric-specific
  branding, unused on standalone Marrow).
- `src/main/resources/fabric.mod.json`, `mixins.modmenu.json`, all `.java`
  sources, `build.gradle`, `settings.gradle`, `gradle.properties`, `gradlew*`,
  `gradle/wrapper/*`, `.github/*`, and `res/screenshot1.jpg`: excluded (never
  executed; all runtime code is clean-room Blood on standalone Marrow with zero
  Fabric, Quilt, Forge, or Mixin dependencies).
- Zero Mojang-owned vanilla PNGs (such as `minecraft:icon/trial_available`,
  `minecraft:world_list/error`, or `textures/misc/unknown_pack.png`) are
  bundled; vanilla sprites are referenced by resource identifier at runtime only.

## 2. Marrow Brand Icon

- **Source:** `MarrowMC/marrow` (`assets/brand/marrow-icon-256.png`), resized to
  64x64 RGBA PNG at `assets/modmenu/marrow_icon.png` (1 file).
- **License:** MIT License (`Copyright (c) 2026 MarrowMC contributors`).
