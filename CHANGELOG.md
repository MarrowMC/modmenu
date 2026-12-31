# Changelog

All notable changes to the unofficial Marrow port of Mod Menu are documented here.

## 2026-12-31 v0.0.3

### Commands

#### Improvements

- `/modmenu` now offers its subcommands (`open`, `config`, `reload`, `reset`, `status`, `help`) while you type. ([#5](https://github.com/MarrowMC/modmenu/pull/5))

### Menus and Navigation

#### Bug fixes

- A short press of `Escape` in a screen opened from Mod Menu, such as Minecraft's options, goes back to Mod Menu instead of closing it too. ([#6](https://github.com/MarrowMC/modmenu/pull/6))

**Full Changelog**: https://github.com/MarrowMC/modmenu/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

- Custom mod links without a translation entry now show clean, readable labels (such as `Upstream`, `Wiki`, or `Bug Tracker`) instead of raw dotted keys like `inmis.upstream` or `artifacts.wiki`.

### Mod Catalog and Screens

#### Bug fixes

- Resolved untranslated dotted link keys (excluding URLs and plain labels) through matching localized `modmenu.<suffix>` link labels first (for example `foo.wiki` to `modmenu.wiki`), then by stripping the prefix and Title-Casing `_`/`-`-separated ASCII words, while leaving exact mod translations and plain labels like `GitHub` untouched.
- Updated `sdk` requirement to `^0.3.8` and bumped the mod version to `0.0.2` (verified on Marrow `0.3.9` / `40b25370`).

## 2026-12-25 v0.0.1

### Highlights

- First public pre-release of the unofficial, clean-room Blood port of [TerraformersMC/ModMenu](https://github.com/TerraformersMC/ModMenu) `v22.0.0-rc.3` (`81db609420eef64418b83971da2e6c0ef0c10d2f`, MIT) for standalone vanilla Minecraft `26.4.1` on Marrow (`v0.3.8+` / post-`v0.3.7` `a7483680`, `SDK_SCHEMA_HASH = 0x6406B20C1156427D`).
- Full 101/101 feature parity with `TitleScreen` and `PauseScreen` buttons, live `MCAT`/`MMET` v1 mod catalog, cross-mod config screens, vanilla confirmation dialogs, rebindable keybind, 29 config keys, and 71 translations while keeping `needs_pc_access: false` (`Input`, `Hud`, `Assets`, and `Save` only).

### Menus and Navigation

#### Improvements

- Added `TitleScreen` `Mods` button injection for all 4 styles (`Icon`, `Classic`, `Replace Realms`, and `Shrink`) plus the bottom-left version-line mod count and `69`/`420` easter eggs.
- Added `PauseScreen` `Mods` button injection for both `Icon` and `Insert` styles, returning cleanly to `PauseScreen` or `TitleScreen` (including when no world is loaded).
- Added pixel-exact 16x16 `mods_16` and `mods_16_hc` icon sprites cropped from upstream's 20x20 icons so menu icon buttons render cleanly with zero nearest-neighbor distortion.
- Registered the native `key.modmenu.open_menu` keybind (unbound by default, under `Miscellaneous` in `Options -> Controls -> Key Binds`) alongside the `/modmenu [open|config|reload|reset|status|help]` client command.

### Mod Catalog and Screens

#### Improvements

- Connected `ModsScreen` to `Core.mod_catalog` (`MMET` v1) to list loaded mods, zero-hook `Library` and `Kit` packages, built-in `Minecraft`, `Marrow`, and `Java` entries, live slot health (`Quarantined`, `Sideloaded`, trap counts), namespace icons, QuickText descriptions, parent/child trees, and granted Marrow capability permissions.
- Added live search (including `@client`, `@server`, `@library`, `@config`, `@update`, `@deprecated`, `@quarantined`, `@sideloaded`, `@marrow`, and `@minecraft`), collapsible `Sort` and `Libraries` controls (Shift-click reverses), standard (`36px`) and compact (`23px`) rows, keyboard navigation, and two-step `Escape` over vanilla's blurred menu backdrop.
- Added `ModMenuOptionsScreen` covering all 21 UI-visible options plus 8 file-only options persisted in `config/modmenu.bcfg` (including legacy `game_menu_button_style` aliases).
- Wired cross-mod `Configure...` and `quick_configure` through `Ui.open_mod_config` and `.ScreenLifecycle` (including vanilla `OptionsScreen` for `Minecraft`), with clean screen-stack return and error isolation for failing targets.

### Host Actions, Updates, and Accessibility

#### Improvements

- Replaced the temporary copy-link modal with vanilla `ConfirmLinkScreen` via `Ui.confirm_open_url` for scheme-validated `https://`, `http://`, and `mailto:` links, wired `Open Mods Folder` via `Ui.open_known_folder`, wired `View Credits` to `CreditsAndAttributionScreen`, and enabled host-side `.marrow`/`.clot` drag-and-drop while `ModsScreen` is open.
- Connected update badges, channel filtering, and `Has Update` sorting to the offline, host-cached `MUP1` index via `Core.mod_update_info` (zero `NetRaw`).
- Enabled active-locale `MLOC` v2 translations across all 71 upstream language files (including cross-mod `modmenu.{name,summary,description}Translation.<id>`), `high_contrast` and `programmer_art` sprite overlays, pointer cursor hints, and vanilla `minecraft:ui.button.click` audio.

#### Bug fixes

- Removed placeholder `Loaded Mod (Slot N)` partial-slot rows and deduplicated menu button updates by `Xxh64` fingerprint to prevent `rebuildWidgets()` loops during screen initialization.

### Credits

- Thanks to Prospector, haykam821, gniftygnome, TerraformersMC, and all upstream Mod Menu contributors for creating and maintaining Mod Menu under the MIT License. This is an unofficial port and is not affiliated with or endorsed by the upstream authors.
