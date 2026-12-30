# Mod Menu (Unofficial Marrow Port)

![Mod Menu running on standalone Minecraft 26.4.1 with Marrow](docs/cover.webp)

An **unofficial Marrow port** of [TerraformersMC/ModMenu](https://github.com/TerraformersMC/ModMenu) (`v22.0.0-rc.3`, `MIT`) written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Prospector, haykam821, gniftygnome, TerraformersMC, or Mojang Studios.

## Features

- **Title and pause menu buttons:** Opens directly from `TitleScreen` (with no world loaded) and `PauseScreen`, then returns cleanly to the parent screen. Supports all 4 `TitleScreen` styles (`Icon`, `Classic`, `Replace Realms`, `Shrink`), both `PauseScreen` styles (`Icon`, `Insert`), and the bottom-left version-line mod count (plus `69`/`420` easter eggs).
- **Live Marrow mod catalog:** Reads every loaded mod, `Library`, and `Kit` from `Core.mod_catalog` (`MCAT`/`MMET` v1), plus built-in `Minecraft`, `Marrow`, and `Java` entries, live slot health (`Quarantined`, `Sideloaded`, trap counts), square-validated VFS icons (including custom namespaces), and granted Marrow capability permissions.
- **Native pixel-art mods screen:** Two-pane `kit_vanilla` UI (`0px` radius, recessed wells, chunky pixel scrollbars, blurred vanilla menu backdrop) with live search (including `@client`, `@server`, `@library`, `@config`, `@update`, `@deprecated`, `@quarantined`, `@sideloaded`, `@marrow`, `@minecraft`), collapsible `Sort` (`A-Z`, `Z-A`, `Has Update`) and `Libraries` (`Hidden`, `With Config`, `Shown`) buttons (Shift-click reverses), standard (`36px`) and compact (`23px`) rows, collapsible parent/child trees, QuickText descriptions, keyboard navigation (`Up`/`Down`/`Left`/`Right`/`Enter`/`Tab`), and two-step `Escape`.
- **Cross-mod config screens:** Opens Mod Menu's own options, vanilla `OptionsScreen` for `Minecraft`, and any Marrow mod declaring `has_config_screen: true` or `provides_config_for` via `Ui.open_mod_config` and `.ScreenLifecycle`, returning cleanly to `ModsScreen` on `Done` or `Escape` and isolating failed targets.
- **Safe vanilla host actions:** Routes `Website`, `Issues`, inline links, and `mailto:` contacts through vanilla `ConfirmLinkScreen`, opens `CreditsAndAttributionScreen` for `Minecraft`, opens the mods directory via `Ui.open_known_folder`, and enables host-mediated `.marrow`/`.clot` drag-and-drop while `ModsScreen` is open.
- **Keybind and command:** Registers `key.modmenu.open_menu` (unbound by default, under `Miscellaneous` in `Options -> Controls -> Key Binds`) and provides `/modmenu [open|config|reload|reset|status|help]`.
- **Options, localization, and accessibility:** All 21 UI-visible options in a scrollable 2-column grid plus 8 file-only options saved in `config/modmenu.bcfg`, all 71 upstream translation files (`MLOC` v2, including cross-mod `modmenu.{name,summary,description}Translation.<id>`), `high_contrast` and `programmer_art` sprite overlays, pointer cursor hints, and vanilla `minecraft:ui.button.click` audio.
- **Minimal permissions:** `Input`, `Hud`, `Assets`, and `Save` only (`needs_pc_access: false`; zero `NetRaw`, `Fs`, `Process`, or `Host`). Update indicators read the offline, host-cached `.marrow/update-cache.json` (`MUP1`) index via `Core.mod_update_info`.

## Compatibility and Known Notes

- **Minecraft:** `26.4.1` (standalone vanilla with Marrow; no Fabric, Quilt, Forge, NeoForge, or Mixin).
- **Marrow:** Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `a7483680`+, `SDK_SCHEMA_HASH = 0x6406B20C1156427D`, including `MarrowMC/marrow#608`).
- **Non-ASCII font glyphs:** All 71 translations resolve via `MLOC` v2, though Marrow's live `UiContext` currently leaves its Unicode font atlas disabled, so accented characters (such as German umlauts) render as `?` until enabled in Marrow core.
- **Command tab-completion:** Declarative `commands:` metadata (`MCMD` v1, `side: .Client`) in `marrow.blood` registers Brigadier tab-completion for `/modmenu` and its six subcommands.

## Build and Test

```powershell
marrow check . --strict-wiring --json
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o modmenu.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db>
```

See [`PARITY.md`](PARITY.md) for the full 101-row parity matrix and live E2E results (`tests/e2e/`).

## License and Attribution

MIT License. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
