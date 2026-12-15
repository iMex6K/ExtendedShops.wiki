<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Einstellungen) · [Overview](Home)

<a name="settings"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-settings.jpg" alt="Settings" width="100%">

### The mod's menu

Open the pause menu and choose **ExtendedShops** (needs VISE 0.5.0 or newer), or press <kbd>F4</kbd> (vise-menu) and
pick **ExtendedShops** there. Every row shows an explanation and its recommended value.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/pause-menu.jpg" alt="The ExtendedShops row in the game's pause menu"><br><sub>The ExtendedShops row in the game's pause menu</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-conversion.jpg?v=2" alt="The NPC style conversion page"><br><sub>The NPC style conversion page</sub></td>
  </tr>
</table>

| Page | What it holds |
|---|---|
| **Start** | The four presets: Immersive, Complete, Lite, Custom |
| **Settings** | What the barbers, tattoo studios and nail salons sell: locked styles, NPC styles, the other character's styles, prices, every shop or a range per shop |
| **Controls** | The keys and controller buttons of the mod: the combo that opens Random look, the keys inside its panel, reporting a wrong style in a shop |
| **NPC style conversion** | Which kinds are fitted to your body, start and progress, how to report a wrong style |
| **Messages** | How many messages the mod shows and where (in a small window of the mod's own), button symbols, a check for new releases at game start |
| **Help** | Take off all styles of the mod, or one kind, without a shop |
| **Status** | What runs right now (shops, NPC style loader, kept styles, random look, conversion ...), problems of this session, the newest log lines |
| **Logs** | The log files with their sizes, open the log folder, remove old logs, clear all logs |
| **Install** | Whether the mod is installed so that it runs (VISE, the mod's files, the fitted styles), mods known to clash with it, the other mods VISE and the runner loaded, check again |
| **About** | Version, **Report a problem** (a report file for bug reports), worn styles panel, the first-start setup again, reset to the recommended settings |

**Status**, **Logs** and **Install** come with release 1.1.0.

The bottom row shows the keys for the device you use:

| | Controller | Keyboard |
|---|---|---|
| Move | D-pad up / down | <kbd>↑</kbd> <kbd>↓</kbd> |
| Change value | D-pad left / right | <kbd>←</kbd> <kbd>→</kbd> |
| Confirm | <kbd>A</kbd> / <kbd>✕</kbd> | <kbd>Enter</kbd> |
| Switch tab | <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> | <kbd>Q</kbd> <kbd>E</kbd> |
| Back | <kbd>B</kbd> / <kbd>○</kbd> | <kbd>Esc</kbd> |

### Switches

Everything else is in `bin\plugins\ExtendedShops\ExtendedShops.ini`, section `[ExtendedShops]`. `1` = on, `0` = off.
Changes in the ini are read at the next game start.

> [!NOTE]
> "Default" is what the mod writes into a new ini. On a new install the setup then applies the **Complete** preset:
> the other character's styles in the shops, every shop sells everything, NPC styles have prices.

<details>
<summary><b>All switches</b></summary>

| Key | Default | Meaning |
|---|:---:|---|
| `enabled` | 1 | `0` switches the whole mod off |
| `unlock_locked_styles` | 1 | Magazine, chapter, edition and pack styles can be bought |
| `whole_shop_lists` | 1 | Every branch offers every style of its kind |
| `all_styles_everywhere` | 1 | 1: every shop sells all the styles the mod adds. 0: like in the game itself, every shop has its own range, a fixed part (about 40 %) chosen by where the shop is, the same in every session. The game's own styles are not changed |
| `cross_character` | 1 | Jason's styles in Lucia's shops and the other way round. Some styles are made for one body and can look wrong |
| `missing_tabs` | 1 | With `cross_character`: a shop also gets the tabs only the other character's shop has |
| `partner_tab` | 1 | With `missing_tabs`: the other character's styles go into an extra tab per row (**Jason** / **Lucia**) instead of being mixed in |
| `npc_styles` | 1 | NPC styles as extra shop items |
| `npc_tab` | 1 | NPC hairstyles (barber) and NPC nails (nail salon) get a tab of their own; `0` puts them into *Special* and the salon's own tabs |
| `hair_variant_tiles` | 1 | NPC hairstyles with the same 3D model are one tile; D-pad up / down (arrow keys) step through its variants. `0`: every hairstyle a tile of its own. Needs a game restart |
| `hair_variant_native` | 1 | With `hair_variant_tiles`: the variant tiles use the game's own variant groups, as in the tattoo studio |
| `hair_variants_tab` | 1 | NPC hairstyles that use the 3D model of a game hairstyle go into a **Variants** tab behind the NPC tab. Needs `npc_tab` and a game restart |
| `npc_kind_tabs` | 1 | NPC hair colours and make-up (barber), NPC tattoos of each body zone and NPC piercings (tattoo studio) get tabs of their own; `0` mixes them into the game's tabs |
| `npc_list_tabs` | 1 | With `npc_kind_tabs`: Facial Hair Color and Grillz get two tabs, the game's own items and the NPC styles |
| `npc_brows` | 0 | `1` also lists the 158 NPC brows at the barbers (the game itself lets no one choose brows) |
| `npc_body_tattoos` | 1 | NPC tattoos below the head as well; `0`: only head and neck |
| `other_studio_zones` | 1 | An NPC tattoo of a kind only the other character's studio sells still goes into the right zone tab |
| `piercing_metal` | 1 | NPC piercings, which come without a metal (black in the studio), are silver |
| `compare_hair` | 0 | For sorting out duplicates: NPC hairstyle tabs sorted by 3D model, tiles named with their group. Needs a game restart |
| `compare_identical` | 0 | For sorting out copies: NPC styles whose kit data is identical to another style's stand together at the front of their tab, tiles named with the group (`· D12`, plus `= <name>` when a style the game sells has the same data). List: [identical_styles.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/identical_styles.md). Also adds **Check copies** on top of the random look panel: each group's styles put on you in turn (left / right), groups up / down, A same, X different, Y (Space) plays the group round and round until paused; the first lists hold one style of each beard colour group whose colour the game never sells, to compare across groups: U1 the moustache colours, U2 the beard colours (X there marks the style shown as different from the rest, A marks every other one of those groups same; outliers go to `Outliers (U1/U2):` in `copy_check.txt`); about a second after each switch the panel says whether the style shown is really worn and whether another style of the check is still on; verdicts go to `copy_check.txt`, the look comes back when random mode ends. Needs a game restart |
| `prices` | 1 | An NPC style costs what the shop item it is based on costs. 0: NPC styles are free. The game's own styles keep their prices |
| `price_range` | 0 | Experimental. With prices on, an NPC style costs what one fixed game style of the same kind costs, so prices differ |
| `npc_outfits` | 1 | Loads one outfit of an NPC model when one of its styles is shown in a shop or worn, so the style is there. `0`: only the face tattoos' outfits |
| `face_tattoos` | 1 | Keeps the outfits of nine NPC models loaded that hold the gang face tattoos |
| `list_outfits_body_tattoos` | 0 | In test: NPC body tattoos in a studio list also load their NPC outfits (about 400 models) |
| `preload_npc_outfits` | 0 | `1` loads every NPC outfit (about 500) right after the game start instead of when needed. Not recommended |
| `npc_tiles_always` | 1 | The shop menus list every NPC style from the start, also while its NPC outfit is not loaded yet; the outfit is loaded when the tile is shown |
| `book_npc_styles` | 1 | A bought NPC style goes into the inventory like a real one |
| `redress_after_load` | 1 | The mod remembers bought NPC styles itself and puts them back on after loading a save |
| `remove_entry` | 1 | Menu entries that take the mod's styles off the current character again, one at the barbers (hair, beards, brows, make-up) and three in the tattoo studios (tattoos, piercings, grillz) |
| `remove_all_tiles` | 1 | With `remove_entry`: **Remove Mod Tattoos** and **Remove Mod Piercings** get a second tile that takes off every tattoo or piercing, the game's own too (they stay in your inventory) |
| `remove_nails_entry` | 1 | With `remove_entry` on, the nail salon gets such an entry too (a tab with one tile) |
| `remove_alert` | 0 | In test: the message after a removal is the game's alert screen with a button instead of a message card |
| `other_look_mods` | 1 | Steps back when another mod dresses the player (see [Other mods](Other-mods)) |
| `logo` | 1 | Tiles of NPC styles show `logo.png` |
| `mod_symbol` | 0 | Lays `symbol.png` over the logo's bottom right corner |
| `random_beard` | 0 | Random look also gives Jason a random beard with a random colour |
| `start_message` | 1 | A message a few seconds after loading that says the mod is loaded (not on the first start, when the setup opens) |
| `ready_message` | 1 | With `preload_npc_outfits=1`: a second message once all NPC styles are loaded |
| `developer` | 0 | For development: extra log lines and a menu action that writes data for the generators in `tools/` |
| `groups` | all | Kinds of styles to open: `Hair,FacialHair,Brows,Makeup,Nails,Tattoos,Grills,Piercings` |

</details>

<details>
<summary><b>More keys</b> (the mod's menu sets most of them)</summary>

| Key | Default | Meaning |
|---|:---:|---|
| `notifications` | 2 | How many messages the mod shows: 0 none, 1 problems only, 2 problems and actions. A message that fitted styles are off is always a box to close with OK |
| `shop_notices` | 1 | Messages show in the mod's own small window; `0`: the game's hint box |
| `notice_corner` | 0 | Corner of that window: 0 top right, 1 top left, 2 bottom right, 3 bottom left |
| `check_updates` | 1 | Asks GitHub whether a newer release exists: at game start a newer one is offered in a popup (Start update, Later, Open changelog), later in the game only a small message points to About > Updates |
| `update_check_minutes` | 30 | How often the check runs again while you play (0 = only at game start) |
| `auto_update` | 0 | 1: a newer release's Setup is downloaded at game start and checked against GitHub's SHA-256. It is installed only when you pick **Install when the game closes** (mod window > About > Updates) |
| `pause_icon` | 1 | The ExtendedShops row in the pause menu shows the mod's logo |
| `npc_guard` | 1 | An NPC of the other body never shows a style file fitted for your character: it gets a matching style of its own body |
| `body_fit` | 1 | Where the game already has the same style for your body, that model is used |
| `tattoo_hair` | 1 | The Head & Neck previews of the mod's tattoos and piercings can tie the hair back |
| `logo_size` | 75 | Size of the logo on the tiles, in percent |
| `npc_outfit_keep_seconds`, `npc_outfits_max` | 90, 60 | How long an NPC outfit stays loaded after its styles were last shown, and how many at most |

Section `[Random]` holds what the random look panel sets (style, loop time, sound volume, categories, the controller
buttons), and `[Convert] game_folder=` names the game folder for the conversion, should the mod not find it by itself.

</details>

### Texts

Section `[Texts]`. The names of the mod's tabs, menu entries and tiles and a few messages can be changed here, for
example to translate them or to give the mod another name. The mod's own menu and the random look panel are English.

<details>
<summary><b>All texts and their defaults</b></summary>

| Key | Default |
|---|---|
| `mod_name` | `ExtendedShops` (badge and source line of NPC styles, title of the start message) |
| `npc_tab` | `NPCs` |
| `variants_tab` | `Variants` (tab of the hairstyle variants) |
| `own_tab` | `Standard` (tab of the game's own items in Facial Hair Color and Grillz) |
| `jason_tab`, `lucia_tab` | `Jason`, `Lucia` |
| `remove_entry`, `remove_tile` | `Remove Mod Styles` (barber's menu entry), `Remove all mod styles` (its tile) |
| `remove_tattoos`, `remove_piercings`, `remove_grillz` | `Remove Mod Tattoos`, `Remove Mod Piercings`, `Remove Mod Grillz` (tattoo studio's menu entries) |
| `remove_nails` | `Remove Mod Nails` (nail salon's tab) |
| `remove_all_tattoos`, `remove_all_piercings` | `Remove All Tattoos`, `Remove All Piercings` (the second tiles) |
| `removed_message` | `The mod's styles were taken off this character.` |
| `start_message` | `Version {version} loaded` (`{version}` = the mod's version) |
| `ready_message` | `All {count} NPC styles are ready` (only with `preload_npc_outfits=1`; `{count}` = number of NPC styles loaded) |
| `hair_variant` | `Variant` (name of a hairstyle tile's variants: Variant 1, 2, 3 ...) |
| `remove_beard_tile` | `Clean Shaven` |
| `alert_button` | `OK` (button of the alert screen with `remove_alert=1`) |
| `other_mod_message` | `Another mod changes the character's look. Bought NPC styles are not put back on until the game is restarted.` |

</details>

### Logo and symbol

`logo.png` and `symbol.png` in `bin\plugins\ExtendedShops\` can be replaced with your own pictures (PNG, square,
transparent, at most 512 × 512). A changed file is used from the next game start. The logo's source and generator are
in [`assets/logo`](https://github.com/iMex6K/ExtendedShops/blob/main/assets/logo).

### Files

All in `bin\plugins\ExtendedShops\`:

<details>
<summary><b>All files</b></summary>

| File | Purpose |
|---|---|
| `ExtendedShops.ini` | Settings |
| `ExtendedShops.log`, `ExtendedShops.previous.log` | Log of this and the last session: its header, the mod's core and every warning and error. **Please attach it to bug reports.** |
| folder `logs\` | One log per part of the mod (`shop`, `styles`, `random`, `convert`, `fit`, `ui`, `update`, `dev`, `reload`, `install`), `summary.txt` (counts and codes of the session), `install_check.txt` (the result of the install check, as on the menu's Install page), `archive\` (older logs, deleted after 14 days). See [Logs](#logs) |
| `install_check_seen.txt` | The clashing mods the install check has already told you about (each is told once) |
| `KeptStyles.txt` | NPC styles you bought, per character (for putting them back on after loading) |
| `TattooCameras.txt` | The cameras you picked for NPC tattoos |
| `catalog.txt` | Shop lists and items the mod learned while you played |
| `RandomLookBackup.txt`, `UnderwearBackup.txt` | Your own look while the random look or underwear mode is on, so it comes back even after a crash |
| `UnderwearLook.txt` | The underwear sets for the random look |
| `esconvert.exe`, `convert_models.txt` | The converter and the list of models it converts |
| `converted.txt`, `convert_*.txt`, folder `converted\` | What the converter fitted, its progress and its errors, and the fitted copies |
| `reported_styles.txt` | Styles you reported as looking wrong |
| `reports\ExtendedShops_report_<time>.txt`, `ExtendedShops_worn_styles.txt` | Written from the About page, for bug reports |
| `logo.png`, `symbol.png` | Tile picture and symbol |
| `installed.txt`, `Uninstall ExtendedShops.exe` | From the setup program: the list of installed files and the uninstaller |

</details>

<a name="logs"></a>

### Logs

This way of logging comes with release 1.1.0; 1.0.31 writes everything into `ExtendedShops.log`.

`ExtendedShops.log` holds the header (version, runner, game, character, settings), the core and every warning and
error of all parts. Each part writes its own file in `logs\`: `shop`, `styles`, `random`, `convert`, `fit`, `ui`,
`update`, `dev`, `reload` (hot reloads) and `install` (the install check). `logs\summary.txt` counts the lines and codes of each session and says how
it ended; it is written when the game closes, a second after any warning or error, and at a crash, with the place
where it crashed. A crash it could not see is named at the next start.

Every line has the same columns: `time | level | area | code | text | key=value`. Levels are `ERROR`, `WARN`,
`INFO` (always written) and `DEBUG`, `TRACE` (only with `developer=1`). Every warning and error has a fixed code such as
`CONV-E01`; [logging.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/logging.md) lists them with their meaning and likely cause. The same line many times in a row
is written once, followed by `same as above xN`. Logs rotate by themselves: a full file goes to `logs\archive\`, the last
session's files are kept as `.previous.log`, and archived files are deleted after 14 days. The mod's menu shows them on
the **Logs** page. Section `[Log]` of the ini: `level` (`info`, `warn`, `error`), `debug_areas` / `trace_areas` (with
`developer=1`: `all` or a list such as `styles,convert`), `archive_days`, `archive_mb`.
