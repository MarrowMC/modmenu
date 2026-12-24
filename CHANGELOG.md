# Changelog

All notable changes to the unofficial Marrow port of Mod Menu are documented here.

## Unreleased

### Highlights

- Initial clean-room Blood port of `TerraformersMC/ModMenu` `v22.0.0-rc.3` (`81db609420eef64418b83971da2e6c0ef0c10d2f`) targeting standalone vanilla Minecraft `26.4.1` on Marrow `0.3.6`. Not yet released as `v0.0.1` pending Marrow core primitives `GAP-MM-01` through `GAP-MM-09` (see `PARITY.md`).

### UI and Features

#### Improvements

- Added native `kit_vanilla` `ModsScreen` with searchable, sortable, filterable mod list, standard and compact rows, parent/child tree rendering, notched badges, keyboard navigation, two-step `Escape`, and scrollable details pane (description, status, updates, links, license, Marrow permissions, dependencies, credits).
- Added `ModMenuOptionsScreen` covering all 21 UI-visible options and `config/modmenu.bcfg` persistence for all 29 upstream config keys (including legacy `game_menu_button_style` aliases).
- Added `/modmenu [open|config|reload|reset|status|help]` client command, `TBL_KEYBIND` declaration for `modmenu:open_menu`, safe scheme-validated `Copy Link` modal, QuickText description formatter, bounded `MMET` v1 codec, and all 71 upstream translation files.
