# Mod Menu Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `modmenu` (`https://github.com/MarrowMC/modmenu`)
- **Upstream:** `TerraformersMC/ModMenu` `v22.0.0-rc.3` (branch `26.4`, commit `81db609420eef64418b83971da2e6c0ef0c10d2f`, `MIT`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`snap-a7483680`, `marrow 0.3.7` post-release / `v0.3.8` line, `SDK_SCHEMA_HASH = 0x6406B20C1156427D`)
- **Status:** `SHIPPED` (`v0.0.2`, 101/101 rows `done`, 0 remaining, 0 blocked)

## Upstream Surface Counts (N/A Check)

| Surface | Upstream Count | Notes |
|---|---|---|
| Blocks / Items / Creative Tabs | 0 / 0 / 0 | Client-only UI mod |
| Recipes / Tags / Loot / Advancements / Worldgen | 0 | Client-only UI mod |
| Entities / Effects / Fluids / Particles | 0 | Client-only UI mod |
| Custom Sounds (`.ogg` / `sounds.json`) | 0 | Uses vanilla `minecraft:ui.button.click` via `Ui.play_client_sound` (`AUD-01`) |
| Networking (C2S / S2C) | 0 | Client-only; update info reads offline host-cached `MUP1` via `Core.mod_update_info` (zero `NetRaw`) |
| Screens | 2 (+ 4 vanilla screens) | `ModsScreen`, `ModMenuOptionsScreen` (+ `ConfirmLinkScreen`, `ConfirmScreen`, `OptionsScreen`, `CreditsAndAttributionScreen`) |
| Keybinds | 1 | `key.modmenu.open_menu` (unbound by default, `KeyMapping.Category.MISC`) |
| Commands | 0 upstream (+ 1 Marrow) | `/modmenu [open\|config\|reload\|reset\|status\|help]` client command (with declarative `commands:` `MCMD` v1 Brigadier tab-completion) |
| Config options | 29 | 21 UI-visible + 8 `@FileOnlyConfig` (persisted in `config/modmenu.bcfg`) |
| Translations | 71 | All 71 `assets/modmenu/lang/*.json` files included (`en_us.json`: 195 keys; `mloc2`: 10,833 entries) |
| Textures / Sprites | 36 PNGs | 29 upstream MIT PNGs (`fabric.png` excluded) + 6 exact 16x16 center crops (`mods_16`, `mods_16_hc`) + 1 MIT `marrow_icon.png` (107 total assets) |

## 1. Mod Catalog & Metadata (`CAT`, `META`)

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `CAT-01` | Enumerate all loaded Marrow mods (including disabled pure mods) | `ModMenu.onInitializeClient` | `done` | Loaded via `Core.mod_catalog` (`MMET` v1 assembled from fused `MCAT` v1 + live slot health) |
| `CAT-02` | Include `Library` and `Kit` packages (zero hook slots) | `FabricMod` | `done` | Verified live with zero-hook child `Library` (`cfgprobe-sub`) and `marrow` / `java` entries |
| `CAT-03` | Built-in `minecraft` entry (version, `mc.stable` feedback URL, EULA, Mojang Studios, icon) | `FabricMod` | `done` | Reads `mc.*` host info keys; `Configure` opens vanilla `OptionsScreen` |
| `CAT-04` | Built-in `marrow` runtime entry (replaces Fabric/Quilt loader entry) | `FabricMod` | `done` | Reads exact `marrow.version` (`0.3.7`) + `marrow_icon.png` |
| `CAT-05` | Built-in `java` entry (version, vendor, vendor URL, `Running: <vm>`, `random_java_colors`) | `FabricMod` | `done` | Reads `java.*` host info keys (verified live: `v25.0.1`, `Running: OpenJDK 64-Bit Server VM`) |
| `CAT-06` | `modmenu` self entry (full metadata, icon, links, credits, permissions, config screen) | `fabric.mod.json` | `done` | Declared in `marrow.blood` and decoded from `Core.mod_catalog` with `has_config_screen: true` |
| `CAT-07` | Live `quarantined` flag, `traps`, `trap_reason`, `enabled`, `last_us`, `origin` | Marrow adaptation | `done` | Decoded from `MMET` v1 live slot health and rendered in badges and status section |
| `CAT-08` | `MMET` v1 bounded, fail-closed binary catalog codec | Marrow adaptation | `done` | `encode_mmet_v1` / `decode_mmet_v1` tested against truncation, bad magic, and corruption |
| `META-01` | `id`, `name`, `version`, `description`, `authors`, `license`, `side`, `kind` | `Mod` | `done` | Decoded from `Core.mod_catalog`; verified live across 9 real Marrow mods + probe mods |
| `META-02` | `website`, `issues`, `source`, custom `links` (23 built-in keys + custom) | `FabricMod` | `done` | Populated from `marrow.blood` (`homepage`, `issues`, `repo`, `links`) via `MCAT` / `MMET` v1 |
| `META-03` | `contributors` / role-grouped `credits` with `email` and `homepage` contacts | `FabricMod.getCredits` | `done` | Populated from `Credit { ... }` entries and normalized by role in `catalog.blood` |
| `META-04` | `parent` (ID or dummy parent object, `inherit` icon, multi-hop flatten, cycle break) | `ModMenu`, `FabricDummyParentMod` | `done` | Full tree resolver verified in unit tests and live with `cfgprobe` -> `cfgprobe-sub` |
| `META-05` | Badges: `Library`, `Client`, `Server`, `Deprecated`, `Modpack`, `Minecraft`, `Marrow`, `Quarantined`, `Sideloaded`, custom | `Mod.Badge` | `done` | All 9 built-in + custom badges rendered in `0xRRGGBBAA` with 1px notched corners |
| `META-06` | `deps`, `optional_deps`, `breaks`, `provides`, `namespaces`, `icon` path, `caps_mask` permissions | Marrow adaptation | `done` | Decodes canonical `manifest.CAP_*` bits (sensitive/host caps first) and namespace icons (verified on `logical_zoom` and `xpbook`) |
| `META-07` | Square PNG `IHDR` validation + VFS icon loading + deterministic fallback icon | `FabricIconHandler` | `done` | `probe_square_icon` + `Ui.sprite` + `unknown_icon.png` / monogram tile |
| `META-08` | `VersionUtil` (`stripPrefix`, `getPrefixedVersion`, `removeBuildMetadata`) & `Locale.ROOT` number grouping | `VersionUtil`, `ModMenu` | `done` | Unit-tested in `tests.blood` |
| `META-09` | Safe QuickText description formatting + plain-text summary stripping | `TextPlaceholderApiCompat` | `done` | `quicktext.blood` (named colors, bold/italic/underline/strikethrough, `<br>`, `\<`); verified live with `<gold>` |

## 2. Title & Pause Screen Buttons (`BTN`) and Screen Hosting (`SCR`)

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `SCR-01` | Open `ModsScreen` on `TitleScreen` (`mc.level == null`) and restore `TitleScreen` | `ModsScreen` | `done` | Uses `SCREEN_FLAG_MENU_BG` over blurred panorama; verified live in `01_title_and_styles_720p` |
| `SCR-02` | Open `ModsScreen` over `PauseScreen`, keep pause state, restore `PauseScreen` | `ModsScreen` | `done` | Verified live in `02_inworld_pause_keybind_720p` and `demo_b_world` |
| `SCR-03` | Open `ModsScreen` in-world with no ghost screen on reload/shutdown | `ModsScreen` | `done` | Session-only `ActiveView`; verified live across `relaunch: { reuse_game_dir: true }` |
| `BTN-01` | `TitleScreen` `icon` style (20x20 in centered 26.4 icon row, default) | `MixinTitleScreen` | `done` | `Ui.set_menu_button` with pixel-exact 16x16 `modmenu:mods_16/*` (and `mods_16_hc/*`) sprites |
| `BTN-02` | `TitleScreen` `classic` style (200x20 below Realms, shifted rows) | `ModMenuEventHandler` | `done` | Verified live in `09_title_classic_720p.png` and `00c_showcase_title_classic_720p.png` |
| `BTN-03` | `TitleScreen` `replace_realms` style (replaces `menu.online`, hides Realms notif) | `ModMenuEventHandler` | `done` | Verified live in `10_title_replace_realms_720p.png` |
| `BTN-04` | `TitleScreen` `shrink` style (98px Realms + 98px Mods, hides Realms notif) | `ModMenuEventHandler` | `done` | Verified live (render + click + `Escape` return) in `11_title_shrink_720p.png` |
| `BTN-05` | `PauseScreen` `icon` style (20x20 in `iconButtonRow`, default) | `MixinPauseScreen` | `done` | Verified live at `1280x720` (`12_pause_icon_720p.png`) and `3440x1440` (`18_pause_ultrawide_1440p.png`) |
| `BTN-06` | `PauseScreen` `insert` style (204x20 full-width row) | `MixinPauseScreen` | `done` | Verified live in `16_pause_insert_720p.png` |
| `BTN-07` | `TitleScreen` bottom-left version-line mod count + `69`/`420` easter eggs | `MixinTitleScreen` | `done` | `Ui.set_title_version_suffix` + `create_title_count_suffix`; verified live (`Minecraft 26.4.1 (12 Mods)`) |
| `BTN-08` | Mods button count label (long/short + `69`/`420` easter eggs) & update badge | `ModMenu`, `ModMenuButtonWidget` | `done` | `MenuButtonSpec` label + `show_update_badge` + `Xxh64` fingerprint dedup in `sync_menu_chrome` |

## 3. `ModsScreen` & `ModMenuOptionsScreen` (`GUI`)

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `GUI-01` | Two-pane native Minecraft pixel-art layout (`0px` radius, `kit_vanilla`, recessed wells, chunky scrollbars) | `ModsScreen` | `done` | Verified live at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) |
| `GUI-02` | Live search box (name, translated name, ID, desc, summary, author, badge terms, configurable, updates, `@` tokens, RMB clear) | `ModSearch` | `done` | Relevance score `2` for `len >= 3` name/ID, `1` otherwise; parent passes if child passes |
| `GUI-03` | Collapsible filter bar (`Filters` 20x20 button, `Sort`, `Libraries`, Shift-click reverse) | `ModsScreen` | `done` | Hidden in `config_mode` |
| `GUI-04` | Responsive `Showing N mods [and M libraries]` (1-line, 2-line, ratio `vis/total`) | `ModsScreen`, `TranslationUtil` | `done` | Never overlaps filter buttons (verified in `en_us` and `de_de`) |
| `GUI-05` | Standard (`36px`, `32px` icon, 2-line summary) & compact (`23px`, `19px` icon, version) rows | `ModListEntry` | `done` | Sharp 1px selection outline, subtle hover tint |
| `GUI-06` | `ParentEntry` child-count badge, hover arrow overlay, click-icon/double-click expand | `ParentEntry` | `done` | `ChildEntry` `13px` indent + `1px` L/T connector lines; verified live in `04_mods_parent_expanded_720p.png` |
| `GUI-07` | `quick_configure` hover icon overlay, icon click, `<250ms` double-click, `Enter` | `ModListEntry` | `done` | Dispatches via `open_mod_config_request` for `modmenu`, `minecraft`, and other Marrow mods |
| `GUI-08` | Keyboard navigation (`Up`, `Down`, `Left`, `Right`, `Enter`, `Tab`) & two-step `Escape` | `ModListWidget`, `ModsScreen` | `done` | First `Escape` blurs search; second closes (or returns to parent screen) |
| `GUI-09` | Right-pane header (32x32 icon, title + `Mod ID` tooltip, badges, version/ID, `By <authors>`, `Configure...`) | `ModsScreen` | `done` | Error state disables `Configure...` with `modmenu.configure.error` tooltip |
| `GUI-10` | `Website` / `Issues` buttons (`Send Feedback` / `Report Bugs` for `minecraft`) | `ModsScreen` | `done` | Opens vanilla `ConfirmLinkScreen` via `Ui.confirm_open_url` |
| `GUI-11` | Scrollable `DescriptionList` (description, status, updates, links, license, permissions, deps, credits) | `DescriptionListWidget` | `done` | Cached per `(id, wrap_w, state_rev)` |
| `GUI-12` | `ModMenuOptionsScreen` (all 21 UI options in 2-column scrollable well, Shift reverse, `Reset Defaults`, `Done`) | `ModMenuOptionsScreen` | `done` | Returns cleanly to `ModsScreen` when opened from it |
| `GUI-13` | `config_mode` (configurable-only list, hides filters & count, `48px` list top) | `ModsScreen`, `ModListWidget` | `done` | File-only option in `config/modmenu.bcfg` |

## 4. Config-Screen Interop, API, Keybind, Commands, Host Actions, Updates

| ID | Feature | Upstream Ref | Status | Notes |
|---|---|---|---|---|
| `CFG-SCR-01` | Open Mod Menu's own `ModMenuOptionsScreen` and return to `ModsScreen` | `ModMenuModMenuCompat` | `done` | Live-verified via `Configure...`, `OPEN_CONFIG`, and `/modmenu config` |
| `CFG-SCR-02` | Open other Marrow mods' config screens (`Ui.open_mod_config` + `.ScreenLifecycle`) | `ModMenu.getConfigScreen` | `done` | Verified live on `TitleScreen` and in-world with `cfgprobe` (`05_cfgprobe_open_config_720p.png`) |
| `CFG-SCR-03` | Return cleanly to `ModsScreen` on child `Done`/`Escape` & isolate traps | `ModsScreen.safelyOpenConfigScreen` | `done` | Screen-stack suspend/resume verified live; failed/trapped target disables `Configure...` (tested in `sim_tests.blood`) |
| `CFG-SCR-04` | Open vanilla `OptionsScreen` for `minecraft` | `ModMenuModMenuCompat` | `done` | `Ui.open_mod_config("minecraft")`; verified live in `05b_mc_options_from_modmenu_720p.png` |
| `API-01` | Mod config-screen provider (`getModConfigScreenFactory`) | `ModMenuApi` | `done` | Mapped to `has_config_screen: true` + `HOOK_SCREEN_LIFECYCLE` (`OPEN_CONFIG`) |
| `API-02` | Secondary config-screen providers (`getProvidedConfigScreenFactories`) | `ModMenuApi` | `done` | Mapped to `provides_config_for` in `marrow.blood` and `CATALOG_FLAG_HAS_CONFIG` |
| `API-03` | Modpack badge attachment (`attachModpackBadges`, excluding builtins) | `ModMenuApi` | `done` | Mapped to `MMET` v1 `badges_mask` / `.Pack` membership with builtin guard |
| `API-04` | `createModsButtonText` helper | `ModMenuApi` | `done` | `create_mods_button_text` in `search.blood` |
| `KEY-01` | `key.modmenu.open_menu` (unbound, `MISC`, rebindable in Controls) | `ModMenuEventHandler` | `done` | Registered via `TBL_KEYBIND` (`mcnt: 1`); verified live in `Options -> Controls -> Key Binds` (`22_keybinds_720p.png`) and triggered with `M` |
| `CMD-01` | `/modmenu [open\|config\|reload\|reset\|status\|help]` client command | Marrow addition | `done` | Zero-alloc parser, `HOOK_CLIENT_COMMAND`, deferred open after `ChatScreen`, and declarative `commands:` (`MCMD` v1, `side: .Client`) Brigadier tab-completion in `marrow.blood` |
| `ACT-01` | User-confirmed external URL open (`ConfirmLinkScreen`) | `ModsScreen`, `LinkEntry` | `done` | `Ui.confirm_open_url`; verified live in `07_confirm_link_720p.png` (clean cancel back to `ModsScreen`) |
| `ACT-02` | `mailto:` author contact confirmation | `MailableContactEntry` | `done` | Scheme-validated and routed through `Ui.confirm_open_url` |
| `ACT-03` | `Open Mods Folder` button (`Blaze3D.openPath`) | `ModsScreen` | `done` | `Ui.open_known_folder(KNOWN_FOLDER_MODS)`; verified live (headless-safe, zero `Fs`/`Process`) |
| `ACT-04` | `View Credits` on `minecraft` (`CreditsAndAttributionScreen`) | `MojangCreditsEntry` | `done` | `Ui.open_vanilla_screen(VANILLA_SCREEN_CREDITS)`; verified live in `21_credits_720p.png` |
| `ACT-05` | Drag-and-drop `.marrow`/`.clot` install with `ConfirmScreen` + `SystemToast` | `ModsScreen.onFilesDrop` | `done` | Host-side drop enabled via `Ui.set_accept_mod_drop(!cfg.disable_drag_and_drop)` while `ModsScreen` is active |
| `UPD-01` | Update check data source (no `NetRaw`, `needs_pc_access: false`) | `UpdateCheckerUtil` | `done` | Reads offline host-cached `.marrow/update-cache.json` (`MUP1`) via `Core.mod_update_info` |
| `UPD-02` | Marrow runtime update check (replaces Fabric/Quilt loader checker) | `FabricLoaderUpdateChecker` | `done` | Queries `Core.mod_update_info("marrow", ...)` through the same host-cached index |
| `UPD-03` | `child_has_update` propagation & `update_channel` filtering | `Mod`, `FabricMod` | `done` | Unit-tested in `tests.blood` and `sim_tests.blood` |

## 5. Configuration Options (All 29 Upstream Keys in `config/modmenu.bcfg`)

| ID | Key | Type | Default | Scope | Status |
|---|---|---|---|---|---|
| `OPT-01` | `sorting` | enum (`ascending`, `descending`, `has_update`) | `ascending` | UI | `done` |
| `OPT-02` | `count_libraries` | bool | `true` | UI | `done` |
| `OPT-03` | `compact_list` | bool | `false` | UI | `done` |
| `OPT-04` | `count_children` | bool | `true` | UI | `done` |
| `OPT-05` | `mods_button_style` | enum (`classic`, `replace_realms`, `shrink`, `icon`) | `icon` | UI | `done` |
| `OPT-06` | `game_menu_button_style` | enum (`insert`, `icon`; aliases `below_bugs`, `replace`, `replace_bugs`) | `icon` | UI | `done` |
| `OPT-07` | `count_hidden_mods` | bool | `true` | UI | `done` |
| `OPT-08` | `mod_count_location` | enum (`title_screen`, `mods_button`, `title_screen_and_mods_button`, `none`) | `title_screen` | UI | `done` |
| `OPT-09` | `hide_mod_links` | bool | `false` | UI | `done` |
| `OPT-10` | `show_libraries` | enum (`false`, `with_config`, `true`) | `with_config` | UI | `done` |
| `OPT-11` | `hide_mod_license` | bool | `false` | UI | `done` |
| `OPT-12` | `hide_badges` | bool | `false` | UI | `done` |
| `OPT-13` | `hide_mod_credits` | bool | `false` | UI | `done` |
| `OPT-14` | `easter_eggs` | bool | `true` | UI | `done` |
| `OPT-15` | `random_java_colors` | bool | `false` | UI | `done` |
| `OPT-16` | `translate_names` | bool | `true` | UI | `done` |
| `OPT-17` | `translate_descriptions` | bool | `true` | UI | `done` |
| `OPT-18` | `update_checker` | bool | `true` | UI | `done` |
| `OPT-19` | `button_update_badge` | bool | `true` | UI | `done` |
| `OPT-20` | `update_channel` | enum (`alpha`, `beta`, `release`) | `release` | UI | `done` |
| `OPT-21` | `quick_configure` | bool | `true` | UI | `done` |
| `OPT-22` | `modify_title_screen` | bool | `true` | File-only | `done` |
| `OPT-23` | `modify_game_menu` | bool | `true` | File-only | `done` |
| `OPT-24` | `hide_config_buttons` | bool | `false` | File-only | `done` |
| `OPT-25` | `config_mode` | bool | `false` | File-only | `done` |
| `OPT-26` | `disable_drag_and_drop` | bool | `false` | File-only | `done` |
| `OPT-27` | `hidden_mods` | string set (CSV or JSON array) | `[]` | File-only | `done` |
| `OPT-28` | `hidden_configs` | string set (CSV or JSON array) | `[]` | File-only | `done` |
| `OPT-29` | `disable_update_checker` | string set (CSV or JSON array) | `[]` | File-only | `done` |

## 6. Localization, Visuals, Audio, and Security

| ID | Feature | Status | Notes |
|---|---|---|---|
| `LOC-01` | Complete `en_us.json` (195 keys) + built-in English fallbacks | `done` | Zero raw translation keys rendered |
| `LOC-02` | All 71 upstream `assets/modmenu/lang/*.json` files bundled & compiled (`mloc2: 10833`) | `done` | Active-locale `MLOC` v2 verified live with `de_de` (`24_mods_de_hc_720p.png`); note: Marrow's `UiContext` currently leaves `use_unicode_atlas` off in live host rendering, so accented glyphs such as German umlauts draw as `?` until enabled in Marrow core |
| `LOC-03` | `modmenu.{name,summary,description}Translation.<id>` across mods | `done` | Verified live for `modmenu` and `appleskin` (`Adds various food-related HUD improvements`) |
| `LOC-04` | Vanilla `gui.done`, `menu.sendFeedback`, `menu.reportBugs` in active locale | `done` | Resolved via `Assets.localize` (verified live: `Fertig` in `de_de`) |
| `VIS-01` | Vanilla `minecraft:icon/trial_available` update badge sprite | `done` | Referenced via `Ui.sprite` (`minecraft:textures/gui/sprites/icon/trial_available.png`) with clean-room 8x8 fallback for `SimHost`; zero Mojang pixels bundled |
| `VIS-02` | Vanilla `minecraft:world_list/error{,_highlighted}` sprite | `done` | Referenced via `Ui.sprite` with clean-room pixel-art fallback for `SimHost`; zero Mojang pixels bundled |
| `VIS-03` | `high_contrast` and `programmer_art` sprite overlays | `done` | Wired to `ui.high_contrast` / `ui.programmer_art` + `VanillaTheme.high_contrast()` + `mods_16_hc`; verified live in `23_title_de_hc_720p.png` and `24_mods_de_hc_720p.png` |
| `VIS-04` | Pointer cursor shape (`POINTING_HAND` / `NOT_ALLOWED`) on links/icons | `done` | Wired via `Ui.request_cursor` and reset to `CURSOR_DEFAULT` on close |
| `AUD-01` | Vanilla UI button click sound on quick-configure / buttons | `done` | `Ui.play_client_sound` (`minecraft:ui.button.click`, `SOUND_SOURCE_UI`, `0.25`, `1.0`); verified live via silent OpenAL Soft WAV capture (`max_volume: -12.4 dB`) |
| `SEC-01` | `needs_pc_access: false` (only `Input`, `Hud`, `Assets`, `Save`) | `done` | Zero `Fs`, `NetRaw`, `Process`, `Host`, or `WorldWrite` |
| `SEC-02` | Strict URL allowlist (`https://`, `http://`, `mailto:`), rejects `file:`, `javascript:`, userinfo `@`, control chars | `done` | Zero-alloc, unit-tested, and verified never passed to `Ui.confirm_open_url` when invalid |
| `SEC-03` | Bounded, fail-closed `MMET` v1, `MUP1`, string-set, QuickText, PNG `IHDR`, and UTF-8 parsing | `done` | Zero traps on truncated/corrupt input |
| `SEC-04` | No ghost screen, no camera drift, no world click-through, no `PauseScreen` leak | `done` | Verified in `SimHost` and live E2E (including `relaunch: true` and `3440x1440`) |

## Verification Summary (`v0.0.1`)

- **Strict wiring check:** `marrow check . --strict-wiring --json` passed (`0` violations, `0` warnings).
- **Unit & `SimHost` tests:** `15/15` passed (`10` in `tests.blood`, `5` in `sim_tests.blood`).
- **Live E2E (`Minecraft 26.4.1`, `snap-a7483680`, `--headless --strict-input --strict-logs --require-runtime`):** `1,092/1,092` checks passed, `0` traps, `0` quarantined mods:
  - `tests/e2e/01_title_and_styles_720p.json`: `247/247` (`1280x720`, `guiScale: 2`, 10 `.clot`s / 14 entries).
  - `tests/e2e/02_inworld_pause_keybind_720p.json`: `211/211` (`1280x720`, `guiScale: 2`, `relaunch: true`).
  - `tests/e2e/03_mods_ultrawide_3440x1440.json`: `68/68` (`3440x1440`, `guiScale: 3`).
  - Key Binds + Credits + silent OpenAL Soft WAV capture: `58/58` (`max_volume: -12.4 dB`, `mean_volume: -45.2 dB`).
  - German locale (`de_de`) + `high_contrast` resource pack: `27/27`.
  - 9-mod fused showcase capture (`demo_a_title` + `demo_b_world`): `355/355` + `126/126`.
