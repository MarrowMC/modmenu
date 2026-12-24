# Mod Menu (Unofficial Marrow Port)

An **unofficial Marrow port** of [TerraformersMC/ModMenu](https://github.com/TerraformersMC/ModMenu) (`v22.0.0-rc.3`, `MIT`) written in clean-room Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Prospector, haykam821, gniftygnome, TerraformersMC, or Mojang Studios.

## Status

In progress (not yet tagged `v0.0.1`). The full `ModsScreen`, `ModMenuOptionsScreen`, all 29 config options, search/sort/filter/parent-tree logic, QuickText formatting, `MMET` v1 catalog codec, `TBL_KEYBIND` declaration, 71 translations, and `/modmenu` client command are implemented and tested on Marrow `0.3.6` (`f2ab81b0`).

Full parity waits on 9 Marrow core primitives tracked in [`PARITY.md`](PARITY.md) (`GAP-MM-01` through `GAP-MM-09`), including rich loaded-mod metadata, `HOOK_OPEN_CONFIG` cross-mod config-screen dispatch, `TitleScreen`/`PauseScreen` button injection, `MarrowScreen` outside a world, native `TBL_KEYBIND` registration, safe user-confirmed link/folder actions, and active-locale `MLOC` v2 loading. No fake mod lists or un-suppressed overlay buttons are used.

## Features Working Today

- **Client command:** `/modmenu [open|config|reload|reset|status|help]`
- **Mods screen:** Native Minecraft pixel-art two-pane UI (`kit_vanilla`, `0px` radius, recessed wells, chunky pixel scrollbars), live search (including `@client`, `@server`, `@library`, `@config`, `@update`, `@deprecated`, `@quarantined`, `@sideloaded`, `@marrow`, `@minecraft`), collapsible `Sort` (`A-Z`, `Z-A`, `Has Update`) and `Libraries` (`Hidden`, `With Config`, `Shown`) buttons (Shift-click reverses), standard (`36px`) and compact (`23px`) rows, parent/child tree view, keyboard navigation (`Up`/`Down`/`Left`/`Right`/`Enter`/`Tab`), and two-step `Escape`.
- **Details pane:** Square-validated VFS PNG icons with deterministic fallback, notched badges, version/ID, authors, `Configure...` button (opens Mod Menu's own options screen), `Website`/`Issues` and inline links via a scheme-validated `Copy Link` modal, license, granted Marrow capability permissions (sensitive/host capabilities listed first), dependencies, and credits.
- **Options screen & config:** All 21 UI-visible options in a scrollable 2-column grid plus 8 file-only options persisted in `config/modmenu.bcfg`.
- **Minimal permissions:** `Input`, `Hud`, `Assets`, `Save` only (`needs_pc_access: false`; zero `NetRaw`, `Fs`, `Process`, or `Host`). Update checks stay offline until Marrow exposes host-cached registry metadata.

## Build and Test

```powershell
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o modmenu.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db>
```

## License and Attribution

MIT License. See [`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM), and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
