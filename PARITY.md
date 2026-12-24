# Mod Menu Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `modmenu` (`https://github.com/MarrowMC/modmenu`)
- **Upstream:** `TerraformersMC/ModMenu` `v22.0.0-rc.3` (branch `26.4`, commit `81db609420eef64418b83971da2e6c0ef0c10d2f`, `MIT`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`snap-f2ab81b0`, `marrow 0.3.6`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)
- **Status:** `BLOCKED_ON_CORE` (no `v0.0.1` tag yet; every non-blocked surface is implemented and tested with zero fake mod lists or workarounds)

## Upstream Surface Counts (N/A Check)

| Surface | Upstream Count | Notes |
|---|---|---|
| Blocks / Items / Creative Tabs | 0 / 0 / 0 | Client-only UI mod |
| Recipes / Tags / Loot / Advancements / Worldgen | 0 | Client-only UI mod |
| Entities / Effects / Fluids / Particles | 0 | Client-only UI mod |
| Custom Sounds (`.ogg` / `sounds.json`) | 0 | Uses vanilla UI button click sound only (`AUD-01`) |
| Networking (C2S / S2C) | 0 | Client-only; upstream HTTP update checker adapted via `GAP-MM-08` (no `NetRaw`) |
| Screens | 2 (+ 3 vanilla dialogs) | `ModsScreen`, `ModMenuOptionsScreen` (+ `ConfirmLinkScreen`, `ConfirmScreen`, `CreditsAndAttributionScreen`) |
| Keybinds | 1 | `key.modmenu.open_menu` (unbound, `KeyMapping.Category.MISC`) |
| Commands | 0 upstream (+ 1 Marrow) | `/modmenu [open|config|reload|reset|status|help]` client command |
| Config options | 29 | 21 UI-visible + 8 `@FileOnlyConfig` (persisted in `config/modmenu.bcfg`) |
| Translations | 71 | All 71 `assets/modmenu/lang/*.json` files included |
| Textures / Sprites | 30 PNGs | 29 upstream MIT PNGs (`fabric.png` excluded) + 1 MIT `marrow_icon.png` |

## 1. Mod Catalog & Metadata (`CAT`, `META`)

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `CAT-01` | Enumerate all loaded Marrow mods (including disabled pure mods) | `ModMenu.onInitializeClient` | `blocked:GAP-MM-01` | Scans `Core.mod_meta(0..256)` honestly; lacks `Core.mod_count` / `id` / `self_slot` |
| `CAT-02` | Include `Library` and `Kit` packages (zero hook slots) | `FabricMod` | `blocked:GAP-MM-01` | `ModKind.Library`/`Kit` modeled; `marrow fuse` omits them from `SECT_MOD_TABLE` |
| `CAT-03` | Built-in `minecraft` entry (version from `Core.mc_code`, EULA, Mojang Studios, icon) | `FabricMod` | `done` | `mc.stable` flag for snapshot vs release feedback URL awaits `GAP-MM-01` |
| `CAT-04` | Built-in `marrow` runtime entry (replaces Fabric/Quilt loader entry) | `FabricMod` | `blocked:GAP-MM-01` | Entry + `marrow_icon.png` done; exact `marrow.version` awaits `GAP-MM-01` |
| `CAT-05` | Built-in `java` entry (version, vendor, vendor URL, `Running: <vm>`, `random_java_colors`) | `FabricMod` | `blocked:GAP-MM-01` | Entry + `java_icon.png` + LCG color done; `java.*` host props await `GAP-MM-01` |
| `CAT-06` | `modmenu` self entry (full metadata, icon, links, credits, permissions, config screen) | `fabric.mod.json` | `done` | Uniquely binds live slot when `caps_mask` + `hooks_mask` match |
| `CAT-07` | Live `quarantined` flag, `traps`, `trap_reason`, `enabled`, `last_us`, `origin` | Marrow adaptation | `blocked:GAP-MM-01` | Modeled & rendered; `build_mod_info` currently folds `quarantined` into `enabled` |
| `CAT-08` | `MMET` v1 bounded, fail-closed binary catalog codec | Marrow adaptation | `done` | `encode_mmet_v1` / `decode_mmet_v1` tested against every prefix truncation & corruption |
| `META-01` | `id`, `name`, `version`, `description`, `authors`, `license`, `side`, `kind` | `Mod` | `blocked:GAP-MM-01` | Modeled & rendered; awaits `MMET` in `.clot` + `Core.mod_catalog` |
| `META-02` | `website`, `issues`, `source`, custom `links` (23 built-in keys + custom) | `FabricMod` | `blocked:GAP-MM-01` | Modeled & rendered; awaits `ModManifest` + `MMET` |
| `META-03` | `contributors` / role-grouped `credits` with `email` and `homepage` contacts | `FabricMod.getCredits` | `blocked:GAP-MM-01` | Modeled & rendered; awaits `ModManifest` + `MMET` |
| `META-04` | `parent` (ID or dummy parent object, `inherit` icon, multi-hop flatten, cycle break) | `ModMenu`, `FabricDummyParentMod` | `blocked:GAP-MM-01` | Full tree resolver done & unit-tested; awaits `ModManifest.parent` |
| `META-05` | Badges: `Library`, `Client`, `Server`, `Deprecated`, `Modpack`, `Minecraft`, `Marrow`, `Quarantined`, `Sideloaded`, custom | `Mod.Badge` | `blocked:GAP-MM-01` | All 9 + custom rendered in exact `0xRRGGBBAA`; `ModManifest.badges` awaits `GAP-MM-01` |
| `META-06` | `deps`, `optional_deps`, `breaks`, `provides`, `namespaces`, `icon` path, `caps_mask` permissions | Marrow adaptation | `blocked:GAP-MM-01` | Full renderer done; `Core.mod_meta.caps_mask` currently returns `SVC_*` bits instead of `manifest.CAP_*` (`GAP-MM-01`), so partial slots stay undecoded |
| `META-07` | Square PNG `IHDR` validation + VFS icon loading + deterministic fallback icon | `FabricIconHandler` | `done` | `probe_square_icon` + `Ui.sprite` + `unknown_icon.png` / monogram tile |
| `META-08` | `VersionUtil` (`stripPrefix`, `getPrefixedVersion`, `removeBuildMetadata`) & `Locale.ROOT` number grouping | `VersionUtil`, `ModMenu` | `done` | Unit-tested in `tests.blood` |
| `META-09` | Safe QuickText description formatting + plain-text summary stripping | `TextPlaceholderApiCompat` | `done` | `quicktext.blood` (named colors, bold/italic/underline/strikethrough, `<br>`, `\<`) |

## 2. Title & Pause Screen Buttons (`BTN`) and Screen Hosting (`SCR`)

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `SCR-01` | Open `ModsScreen` on `TitleScreen` (`mc.level == null`) and restore `TitleScreen` | `ModsScreen` | `blocked:GAP-MM-03` | `applyOpenScreen` gates `MarrowScreen` on `mc.level != null` |
| `SCR-02` | Open `ModsScreen` over `PauseScreen`, keep pause state, restore `PauseScreen` | `ModsScreen` | `blocked:GAP-MM-03` | `rtw_open_local_screen` rejects when `HF_MC_SCREEN_OPEN != 0` |
| `SCR-03` | Open `ModsScreen` in-world with no ghost screen on reload/shutdown | `ModsScreen` | `done` | Session-only `ActiveView`, never persisted in `.bcfg` |
| `BTN-01` | `TitleScreen` `icon` style (20x20 in centered 26.4 icon row, default) | `MixinTitleScreen` | `blocked:GAP-MM-04` | `plan_title_button` + `title_icon_horizontal_pos` done & tested |
| `BTN-02` | `TitleScreen` `classic` style (200x20 below Realms, `+-12px` shift, Realms `-51`) | `ModMenuEventHandler` | `blocked:GAP-MM-04` | Pure planner done & tested |
| `BTN-03` | `TitleScreen` `replace_realms` style (replaces `menu.online`, hides Realms notif) | `ModMenuEventHandler` | `blocked:GAP-MM-04` | Pure planner done & tested |
| `BTN-04` | `TitleScreen` `shrink` style (98px Realms + 98px Mods, hides Realms notif) | `ModMenuEventHandler` | `blocked:GAP-MM-04` | Pure planner done & tested |
| `BTN-05` | `PauseScreen` `icon` style (20x20 in `iconButtonRow`, default) | `MixinPauseScreen` | `blocked:GAP-MM-04` | `plan_pause_button` done & tested |
| `BTN-06` | `PauseScreen` `insert` style (204x20 full-width row) | `MixinPauseScreen` | `blocked:GAP-MM-04` | `plan_pause_button` done & tested |
| `BTN-07` | `TitleScreen` bottom-left version-line mod count + `69`/`420` easter eggs | `MixinTitleScreen` | `blocked:GAP-MM-04` | `create_title_count_suffix` done & tested |
| `BTN-08` | Mods button count label (long/short + `69`/`420` easter eggs) & update badge | `ModMenu`, `ModMenuButtonWidget` | `blocked:GAP-MM-04` | `create_mods_button_text` done & tested |

## 3. `ModsScreen` & `ModMenuOptionsScreen` (`GUI`)

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `GUI-01` | Two-pane native Minecraft pixel-art layout (`0px` radius, `kit_vanilla`, recessed wells, chunky scrollbars) | `ModsScreen` | `done` | Responsive at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) |
| `GUI-02` | Live search box (name, translated name, ID, desc, summary, author, badge terms, configurable, updates, `@` tokens, RMB clear) | `ModSearch` | `done` | Relevance score `2` for `len >= 3` name/ID, `1` otherwise; parent passes if child passes |
| `GUI-03` | Collapsible filter bar (`Filters` 20x20 button, `Sort`, `Libraries`, Shift-click reverse) | `ModsScreen` | `done` | Hidden in `config_mode` |
| `GUI-04` | Responsive `Showing N mods [and M libraries]` (1-line, 2-line, ratio `vis/total`) | `ModsScreen`, `TranslationUtil` | `done` | Never overlaps filter buttons |
| `GUI-05` | Standard (`36px`, `32px` icon, 2-line summary) & compact (`23px`, `19px` icon, version) rows | `ModListEntry` | `done` | Sharp 1px selection outline, subtle hover tint |
| `GUI-06` | `ParentEntry` child-count badge, hover arrow overlay, click-icon/double-click expand | `ParentEntry` | `done` | `ChildEntry` `13px` indent + `1px` L/T connector lines |
| `GUI-07` | `quick_configure` hover icon overlay, icon click, `<250ms` double-click, `Enter` | `ModListEntry` | `done` | Works for `modmenu`; other mods await `GAP-MM-02` |
| `GUI-08` | Keyboard navigation (`Up`, `Down`, `Left`, `Right`, `Enter`, `Tab`) & two-step `Escape` | `ModListWidget`, `ModsScreen` | `done` | First `Escape` blurs search; second closes (or pops modal/options) |
| `GUI-09` | Right-pane header (32x32 icon, title + `Mod ID` tooltip, badges, version/ID, `By <authors>`, `Configure...`) | `ModsScreen` | `done` | Error state disables `Configure...` with `modmenu.configure.error` tooltip |
| `GUI-10` | `Website` / `Issues` buttons (`Send Feedback` / `Report Bugs` for `minecraft`) | `ModsScreen` | `done` | Opens safe link modal (copy-to-clipboard) until `GAP-MM-06` |
| `GUI-11` | Scrollable `DescriptionList` (description, status, updates, links, license, permissions, deps, credits) | `DescriptionListWidget` | `done` | Cached per `(id, wrap_w, state_rev)` |
| `GUI-12` | `ModMenuOptionsScreen` (all 21 UI options in 2-column scrollable well, Shift reverse, `Reset Defaults`, `Done`) | `ModMenuOptionsScreen` | `done` | Returns cleanly to `ModsScreen` when opened from it |
| `GUI-13` | `config_mode` (configurable-only list, hides filters & count, `48px` list top) | `ModsScreen`, `ModListWidget` | `done` | File-only option in `config/modmenu.bcfg` |

## 4. Config-Screen Interop, API, Keybind, Commands, Host Actions, Updates

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `CFG-SCR-01` | Open Mod Menu's own `ModMenuOptionsScreen` and return to `ModsScreen` | `ModMenuModMenuCompat` | `done` | Live-verified via `Configure...` and `/modmenu config` |
| `CFG-SCR-02` | Open other Marrow mods' config screens (`HOOK_OPEN_CONFIG` / `Ui.open_mod_config`) | `ModMenu.getConfigScreen` | `blocked:GAP-MM-02` | Zero-reflection entrypoint + screen stack specified |
| `CFG-SCR-03` | Return cleanly to `ModsScreen` on child `Done`/`Escape` & isolate traps | `ModsScreen.safelyOpenConfigScreen` | `blocked:GAP-MM-02` | Error recording & tooltip already wired |
| `CFG-SCR-04` | Open vanilla `OptionsScreen` for `minecraft` | `ModMenuModMenuCompat` | `blocked:GAP-MM-02` | Also covered by `GAP-MM-06` `Ui.open_vanilla_screen` |
| `API-01` | Mod config-screen provider (`getModConfigScreenFactory`) | `ModMenuApi` | `blocked:GAP-MM-02` | Mapped to `HOOK_OPEN_CONFIG` |
| `API-02` | Secondary config-screen providers (`getProvidedConfigScreenFactories`) | `ModMenuApi` | `blocked:GAP-MM-02` | Mapped to `provides_config_for` in `marrow.blood` |
| `API-03` | Modpack badge attachment (`attachModpackBadges`, excluding builtins) | `ModMenuApi` | `blocked:GAP-MM-01` | Mapped to root `.Pack` membership in `MMET`; builtin guard done |
| `API-04` | `createModsButtonText` helper | `ModMenuApi` | `done` | `create_mods_button_text` in `search.blood` |
| `KEY-01` | `key.modmenu.open_menu` (unbound, `MISC`, rebindable in Controls) | `ModMenuEventHandler` | `blocked:GAP-MM-05` | Declared in `TBL_KEYBIND` (`content.blood`, `mcnt: 1`); host wiring pending |
| `CMD-01` | `/modmenu [open\|config\|reload\|reset\|status\|help]` client command | Marrow addition | `done` | Zero-alloc parser, `HOOK_CLIENT_COMMAND`, deferred open after `ChatScreen` |
| `ACT-01` | User-confirmed external URL open (`ConfirmLinkScreen`) | `ModsScreen`, `LinkEntry` | `blocked:GAP-MM-06` | Safe scheme-validated `Copy Link` modal active today |
| `ACT-02` | `mailto:` author contact confirmation | `MailableContactEntry` | `blocked:GAP-MM-06` | Validated & copyable via modal today |
| `ACT-03` | `Open Mods Folder` button (`Blaze3D.openPath`) | `ModsScreen` | `blocked:GAP-MM-06` | Disabled with honest tooltip until `Ui.open_known_folder` lands |
| `ACT-04` | `View Credits` on `minecraft` (`CreditsAndAttributionScreen`) | `MojangCreditsEntry` | `blocked:GAP-MM-06` | Shows honest tooltip/toast until `Ui.open_vanilla_screen` lands |
| `ACT-05` | Drag-and-drop `.marrow`/`.clot` install with `ConfirmScreen` + `SystemToast` | `ModsScreen.onFilesDrop` | `blocked:GAP-MM-06` | Host-side-only design (or launcher-only policy) |
| `UPD-01` | Update check data source (no `NetRaw`, `needs_pc_access: false`) | `UpdateCheckerUtil` | `blocked:GAP-MM-08` | Full `UpdateInfo` / channel / badge / sort / UI already built |
| `UPD-02` | Marrow runtime update check (replaces Fabric/Quilt loader checker) | `FabricLoaderUpdateChecker` | `blocked:GAP-MM-08` | Covered by host-cached `MarrowMC/registry` |
| `UPD-03` | `child_has_update` propagation & `update_channel` filtering | `Mod`, `FabricMod` | `done` | Unit-tested in `tests.blood` |

## 5. Configuration Options (All 29 Upstream Keys in `config/modmenu.bcfg`)

| ID | Key | Type | Default | Scope | Status |
|---|---|---|---|---|---|
| `OPT-01` | `sorting` | enum (`ascending`, `descending`, `has_update`) | `ascending` | UI | `done` |
| `OPT-02` | `count_libraries` | bool | `true` | UI | `done` |
| `OPT-03` | `compact_list` | bool | `false` | UI | `done` |
| `OPT-04` | `count_children` | bool | `true` | UI | `done` |
| `OPT-05` | `mods_button_style` | enum (`classic`, `replace_realms`, `shrink`, `icon`) | `icon` | UI | `blocked:GAP-MM-04` (config+UI+planner `done`) |
| `OPT-06` | `game_menu_button_style` | enum (`insert`, `icon`; aliases `below_bugs`, `replace`, `replace_bugs`) | `icon` | UI | `blocked:GAP-MM-04` (config+UI+planner `done`) |
| `OPT-07` | `count_hidden_mods` | bool | `true` | UI | `done` |
| `OPT-08` | `mod_count_location` | enum (`title_screen`, `mods_button`, `title_screen_and_mods_button`, `none`) | `title_screen` | UI | `blocked:GAP-MM-04` (config+UI+formatter `done`) |
| `OPT-09` | `hide_mod_links` | bool | `false` | UI | `done` |
| `OPT-10` | `show_libraries` | enum (`false`, `with_config`, `true`) | `with_config` | UI | `done` |
| `OPT-11` | `hide_mod_license` | bool | `false` | UI | `done` |
| `OPT-12` | `hide_badges` | bool | `false` | UI | `done` |
| `OPT-13` | `hide_mod_credits` | bool | `false` | UI | `done` |
| `OPT-14` | `easter_eggs` | bool | `true` | UI | `done` |
| `OPT-15` | `random_java_colors` | bool | `false` | UI | `done` |
| `OPT-16` | `translate_names` | bool | `true` | UI | `blocked:GAP-MM-07` (logic+UI `done`) |
| `OPT-17` | `translate_descriptions` | bool | `true` | UI | `blocked:GAP-MM-07` (logic+UI `done`) |
| `OPT-18` | `update_checker` | bool | `true` | UI | `blocked:GAP-MM-08` (logic+UI `done`) |
| `OPT-19` | `button_update_badge` | bool | `true` | UI | `blocked:GAP-MM-04` (logic+UI `done`) |
| `OPT-20` | `update_channel` | enum (`alpha`, `beta`, `release`) | `release` | UI | `blocked:GAP-MM-08` (logic+UI `done`) |
| `OPT-21` | `quick_configure` | bool | `true` | UI | `done` |
| `OPT-22` | `modify_title_screen` | bool | `true` | File-only | `blocked:GAP-MM-04` (config+planner `done`) |
| `OPT-23` | `modify_game_menu` | bool | `true` | File-only | `blocked:GAP-MM-04` (config+planner `done`) |
| `OPT-24` | `hide_config_buttons` | bool | `false` | File-only | `done` |
| `OPT-25` | `config_mode` | bool | `false` | File-only | `done` |
| `OPT-26` | `disable_drag_and_drop` | bool | `false` | File-only | `blocked:GAP-MM-06` (config+UI `done`) |
| `OPT-27` | `hidden_mods` | string set (CSV or JSON array) | `[]` | File-only | `done` |
| `OPT-28` | `hidden_configs` | string set (CSV or JSON array) | `[]` | File-only | `done` |
| `OPT-29` | `disable_update_checker` | string set (CSV or JSON array) | `[]` | File-only | `blocked:GAP-MM-08` (config+logic `done`) |

## 6. Localization, Visuals, Audio, and Security

| ID | Feature | Status | Notes |
|---|---|---|---|
| `LOC-01` | Complete `en_us.json` (201 keys) + built-in English fallbacks | `done` | Zero raw translation keys rendered |
| `LOC-02` | All 71 upstream `assets/modmenu/lang/*.json` files bundled & compiled (`mloc2: 10839`) | `blocked:GAP-MM-07` | Runtime `clot_locate_locale` only reads `MLOC` v1 |
| `LOC-03` | `modmenu.{name,summary,description}Translation.<id>` across mods | `blocked:GAP-MM-07` | Wired via `Assets.localize`; awaits `MLOC` v2 / `Language` |
| `LOC-04` | Vanilla `gui.done`, `menu.sendFeedback`, `menu.reportBugs` in active locale | `blocked:GAP-MM-07` | English fallbacks active |
| `VIS-01` | Vanilla `minecraft:icon/trial_available` update badge sprite | `blocked:GAP-MM-09` | Clean-room 8x8 pixel-art fallback active |
| `VIS-02` | Vanilla `minecraft:world_list/error{,_highlighted}` sprite | `blocked:GAP-MM-09` | Clean-room pixel-art fallback active |
| `VIS-03` | `high_contrast` and `programmer_art` sprite overlays | `blocked:GAP-MM-09` | All 12 PNGs preserved under `assets/modmenu/textures/gui/overlays/` |
| `VIS-04` | Pointer cursor shape (`POINTING_HAND` / `NOT_ALLOWED`) on links/icons | `blocked:GAP-MM-09` | Optional polish |
| `AUD-01` | Vanilla UI button click sound on quick-configure / buttons | `blocked:GAP-MM-09` | `WorldWrite.play_sound` unavailable to `side: .Client` mods |
| `SEC-01` | `needs_pc_access: false` (only `Input`, `Hud`, `Assets`, `Save`) | `done` | Zero `Fs`, `NetRaw`, `Process`, `Host`, or `WorldWrite` |
| `SEC-02` | Strict URL allowlist (`https://`, `http://`, `mailto:`), rejects `file:`, `javascript:`, userinfo `@`, control chars | `done` | Zero-alloc, unit-tested |
| `SEC-03` | Bounded, fail-closed `MMET` v1, string-set, QuickText, PNG `IHDR`, and UTF-8 parsing | `done` | Zero traps on truncated/corrupt input |
| `SEC-04` | No ghost screen, no camera drift, no world click-through, no `PauseScreen` leak | `done` | Verified in `SimHost` and live E2E |
