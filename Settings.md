<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Einstellungen) · [Overview](Home)

<a name="settings"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-settings.jpg" alt="Settings" width="100%">

### The mod's menu

Open the pause menu and choose **ExtendedShops** (needs VISE 0.7.1 or newer; the pause menu closes and the game shows
in the middle of the menu), press <kbd>Ctrl</kbd> + <kbd>M</kbd> or hold <kbd>R3</kbd> and press D-pad right anywhere
in the game, or press <kbd>F4</kbd> (vise-menu) and pick **ExtendedShops** there. The pages are in the bar on the
left, the rows stand left and right of your character, and the box at the bottom right explains the row under the
cursor with its recommended value.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/pause-menu.jpg" alt="The ExtendedShops row in the game's pause menu"><br><sub>The ExtendedShops row in the game's pause menu</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-conversion.jpg?v=3" alt="The page Fit NPC styles"><br><sub>The page Fit NPC styles</sub></td>
  </tr>
</table>

| Page | What it holds |
|---|---|
| **Start** | The four presets: Immersive, Complete, Lite, Custom. Right: the Random look and its combos, your play stats (play time in total and as Jason and as Lucia, styles bought, random looks, the kind of shop you buy most in) |
| **Settings** | Left: what the barbers, tattoo studios and nail salons sell (locked styles, NPC styles, the other character's styles, prices, every shop or a range per shop). Right: how many messages the mod shows and where (in a small window of the mod's own), button symbols, menu sounds, updates (look for them, download, install) |
| **Controls** | The keys and controller buttons of the mod: the combos that open this menu and Random look, reporting a wrong style in a shop, the keys in the shops and inside the Random look panel |
| **Fit NPC styles** | Left: why and how, "Fit styles" (As needed or All in the background) and which kinds are fitted. Right: Fit all now, use the game's own models, fit all again or delete the fitted files, the progress, and the faces another mod (e.g. Modmee) gave Jason or Lucia with a start for each |
| **Styles** | Left: take off all styles of the mod, or one kind, without a shop. Right: put NPC styles into the right tabs, find styles that look the same, export your sorting (see [Help sort the styles](Help-sort-styles)) |
| **Help** | **Report a problem on GitHub** (logs as a zip, opens the bug report form), the guide, the website; version, problems of this session, what runs right now, whether the mod is installed so that it runs; the newest log lines, the log files, clearing them; mod info, worn styles panel, **Open the mod folder**, reset to the recommended settings |

The bottom row shows the keys for the device you use:

| | Controller | Keyboard |
|---|---|---|
| Move through rows and columns | D-pad | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> |
| Flip a switch, press a button, change a choice | <kbd>A</kbd> / <kbd>✕</kbd> | <kbd>Enter</kbd> |
| While changing a choice | D-pad left / right, then <kbd>A</kbd> or <kbd>B</kbd> | <kbd>←</kbd> <kbd>→</kbd>, then <kbd>Enter</kbd> or <kbd>Esc</kbd> |
| Switch page | D-pad left from the left column into the page bar, then up / down | <kbd>←</kbd>, then <kbd>↑</kbd> <kbd>↓</kbd> |
| Back | <kbd>B</kbd> / <kbd>○</kbd> | <kbd>Esc</kbd> |

#### Sort & check

Some of the thousands of NPC styles land in the wrong tab, and some look the same as another style. This page
fixes that in game: **Sort styles into the right tabs**, **Find styles that look the same** and **Export my
sorting**, to send your sorting in so it becomes the default for every player. How it works, step by step:
[Help sort the styles](Help-sort-styles).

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
| `npc_tab` | 1 | NPC hairstyles (barber: Short, Medium, Long, Dreads) and NPC nails (nail salon) get tabs of their own; `0` puts them into *Special* and the salon's own tabs |
| `hair_variant_tiles` | 1 | NPC hairstyles with the same 3D model are one tile; D-pad up / down (arrow keys) step through its variants. `0`: every hairstyle a tile of its own. Needs a game restart |
| `hair_variant_native` | 1 | With `hair_variant_tiles`: the variant tiles use the game's own variant groups, as in the tattoo studio |
| `hair_variants_tab` | 1 | NPC hairstyles that use the 3D model of a game hairstyle go into a **Variants** tab behind the NPC tab. Needs `npc_tab` and a game restart |
| `npc_kind_tabs` | 1 | NPC hair colours and make-up (barber), NPC tattoos of each body zone and NPC piercings (tattoo studio) get tabs of their own; `0` mixes them into the game's tabs |
| `npc_list_tabs` | 1 | With `npc_kind_tabs`: Facial Hair Color and Grillz get two tabs, the game's own items and the NPC styles |
| `npc_brows` | 1 | the brows and lashes of all NPCs in the barbers' Brows and Lashes tabs (the game itself lets no one choose brows); `0` leaves them out |
| `npc_body_tattoos` | 1 | NPC tattoos below the head as well; `0`: only head and neck |
| `other_studio_zones` | 1 | An NPC tattoo of a kind only the other character's studio sells still goes into the right zone tab |
| `piercing_metal` | 1 | NPC piercings, which come without a metal (black in the studio), are silver |
| `compare_hair` | 0 | For sorting out duplicates: NPC hairstyle tabs sorted by 3D model, tiles named with their group. Needs a game restart |
| `compare_identical` | 0 | Developer tool, only with `developer=1`: NPC styles with identical kit data side by side at the front of their tab, each tile named with its group (`· D12`). Needs a game restart |
| `prices` | 1 | An NPC style costs what the shop item it is based on costs. 0: NPC styles are free. The game's own styles keep their prices |
| `price_range` | 0 | Experimental. With prices on, an NPC style costs what one fixed game style of the same kind costs, so prices differ |
| `npc_outfits` | 1 | Loads one outfit of an NPC model when one of its styles is shown in a shop or worn, so the style is there. `0`: only the face tattoos' outfits |
| `face_tattoos` | 1 | Keeps the outfits of nine NPC models loaded that hold the gang face tattoos |
| `list_outfits_body_tattoos` | 0 | In test: NPC body tattoos in a studio list also load their NPC outfits (about 400 models) |
| `preload_npc_outfits` | 0 | `1` loads every NPC outfit (about 500) right after the game start instead of when needed. Not recommended |
| `npc_tiles_always` | 1 | The shop menus list every NPC style from the start, also while its NPC outfit is not loaded yet; the outfit is loaded when the tile is shown |
| `book_npc_styles` | 1 | A bought NPC style goes into the inventory like a real one |
| `play_as_body` | 1 | A lead that plays as another character takes its body shape and height too, and the clothes are fitted to that body; 0: only its face and skin |
| `play_as_met_only` | 0 (1 with Immersive) | A lead can only play as characters you have already met in this save; the list grows with the story, and a message names each new one (**You met a new playable character**). 0: every character |
| `redress_after_load` | 1 | The mod remembers bought NPC styles itself and puts them back on after loading a save |
| `remove_entry` | 1 | Menu entries that take the mod's styles off the current character again, one at the barbers (tiles for hairstyles, beards, make-up with brows) and three in the tattoo studios (tattoos, piercings, grillz) |
| `remove_all_tiles` | 1 | With `remove_entry`: **Remove Mod Tattoos** and **Remove Mod Piercings** get a second tile that takes off every tattoo or piercing, the game's own too (they stay in your inventory) |
| `remove_nails_entry` | 1 | With `remove_entry` on, the nail salon gets such an entry too (a tab with one tile) |
| `remove_alert` | 0 | In test: the message after a removal is the game's alert screen with a button instead of a message card |
| `logo` | 1 | Tiles of NPC styles show `logo.png` |
| `mod_symbol` | 0 | Lays `symbol.png` over the logo's bottom right corner |
| `style_pictures` | 0 | Test: a picture of an NPC style is taken when a shop shows it on your character and shown on its tile instead of the logo (kept in `cache\pictures\`, game in a window or borderless window) |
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
| `menu_key_mod`, `menu_key_vk` | 3, 77 | The keyboard combo that opens the mod menu anywhere in the game: the keys to hold (0 Ctrl + Shift, 1 Ctrl + Alt, 2 Shift + Alt, 3 Ctrl, 4 Alt, 5 off) and the key to press (77 = M; a letter or F1 to F12) |
| `menu_pad` | right | The controller button that opens the mod menu while `[Random] pad_hold` (R3) is held: `right`, `left`, `up`, `y`, `x` or `none` |
| `notifications` | 2 | How many messages the mod shows: 0 none, 1 problems only, 2 problems and actions. A message that fitted styles are off is always a box to close with OK |
| `shop_notices` | 1 | Messages show in the mod's own small window; `0`: the game's hint box |
| `notice_corner` | 0 | Corner of that window: 0 top right, 1 top left, 2 bottom right, 3 bottom left |
| `menu_sound_volume` | 20 | The mod menu plays the game's own menu sounds (open, close, move, tabs, pick, back); `0` switches them off. Where the game's sounds can't be reached the mod plays its own short tones at this volume (0 to 100) |
| `menu_shade` | 1 | How dark the mod menu's sides are over the game: `0` light, `1` normal, `2` dark (Settings > Menu shade) |
| `check_updates` | 1 | Asks GitHub whether a newer release exists: at game start a newer one is offered in a popup (Start update, Later, Open changelog), later in the game only a small message points to Settings > Updates |
| `update_check_minutes` | 30 | How often the check runs again while you play (0 = only at game start) |
| `auto_update` | 0 | 1: a newer release's Setup is downloaded at game start and checked against GitHub's SHA-256. It is installed only when you pick **Install when the game closes** (mod window > Settings > Updates) |
| `pause_icon` | 1 | The ExtendedShops row in the pause menu shows the mod's logo |
| `body_fit` | 1 | Where the game already has the same style for your body, that model is used |
| `tattoo_hair` | 1 | The Head & Neck previews of the mod's tattoos and piercings can tie the hair back |
| `logo_size` | 75 | Size of the logo on the tiles, in percent |
| `npc_outfit_keep_seconds`, `npc_outfits_max` | 90, 60 | How long an NPC outfit stays loaded after its styles were last shown, and how many at most |

Section `[Random]` holds what the random look panel sets (style, loop time, sound volume, categories, the controller
buttons), and `[Convert] game_folder=` names the game folder for fitting NPC styles. Should the mod not find it by itself, starting the
fitting asks you to pick it in a folder window and keeps it here; "Pick the game folder" on the page Fit NPC styles
changes it. `[Convert] fit_mode=` is `as_needed` (styles worn or looked at are fitted then; every update sets it once)
or `all` (every style in the background, again after an update that improves the fitting).
`[Random] keys_off=` lists the keys switched off on the Controls tab (for example `panel_hide,tie_hair`); the random
look's controller combo is off with `pad_toggle=none`.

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
| `remove_entry`, `remove_tile` | `Remove Mod Styles` (barber's menu entry), `Remove Mod Hairstyles` (its first tile) |
| `remove_beards_tile`, `remove_makeup_tile` | `Remove Mod Beards`, `Remove Mod Make-up` (its other tiles) |
| `remove_tattoos`, `remove_piercings`, `remove_grillz` | `Remove Mod Tattoos`, `Remove Mod Piercings`, `Remove Mod Grillz` (tattoo studio's menu entries) |
| `remove_nails` | `Remove Mod Nails` (nail salon's tab) |
| `remove_all_tattoos`, `remove_all_piercings` | `Remove All Tattoos`, `Remove All Piercings` (the second tiles) |
| `removed_message` | `The mod's styles were taken off this character.` |
| `start_message` | `Version {version} loaded` (`{version}` = the mod's version) |
| `ready_message` | `All {count} NPC styles are ready` (only with `preload_npc_outfits=1`; `{count}` = number of NPC styles loaded) |
| `hair_variant` | `Variant` (name of a hairstyle tile's variants: Variant 1, 2, 3 ...) |
| `remove_beard_tile` | `Clean Shaven` |
| `alert_button` | `OK` (button of the alert screen with `remove_alert=1`) |

</details>

### Logo and symbol

`logo.png` and `symbol.png` in `bin\plugins\ExtendedShops\` can be replaced with your own pictures (PNG, square,
transparent, at most 512 × 512). A changed file is used from the next game start. The logo's source and generator are
in [`assets/logo`](https://github.com/iMex6K/ExtendedShops/blob/main/assets/logo).

### Files

All in `bin\plugins\ExtendedShops\`. At the top only the settings, the main log and the setup's files; the rest is in
folders (since 1.1.0; the first start of 1.1.0 moves the files of earlier versions there, nothing is deleted).
**Help > Open the mod folder** in the mod's window opens it.

<details>
<summary><b>All files</b></summary>

| File | Purpose |
|---|---|
| `ExtendedShops.ini` | Settings |
| `ExtendedShops.log`, `ExtendedShops.previous.log` | Log of this and the last session: its header, the mod's core and every warning and error. **Please attach it to bug reports.** |
| folder `logs\` | One log per part of the mod (`shop`, `styles`, `random`, `convert`, `fit`, `ui`, `update`, `dev`, `reload`, `install`), `summary.txt` (counts and codes of the session), `install_check.txt` (the result of the install check, as on the menu's Help page), `archive\` (older logs, deleted after 14 days). See [Logs](#logs) |
| folder `data\` | What you made: `KeptStyles.txt` (NPC styles you bought, per character, for putting them back on after loading), `play_as.txt` (the character each lead plays as), `play_as_names.txt` (the names the game gives the characters you have seen, for "only characters you have met"), `category_fixes.txt` and `copy_check.txt` (your sorting from the Styles page), `TattooCameras.txt` (the cameras you picked for NPC tattoos), `RandomLookBackup.txt` and `UnderwearBackup.txt` (your own look while the random look or underwear mode is on, so it comes back even after a crash), `UnderwearLook.txt` (the underwear sets for the random look), `install_check_seen.txt` (the clashing mods the install check has already told you about), `stats.txt` (the play stats on the menu's Start page) |
| folder `converter\` | The converter that fits styles to your body: `esconvert.exe`, `ExtendedShops Converter.exe` (fits them without the game), `convert_models.txt` (the models it converts), `game_folder.txt` (the game folder, for the converter window), `converted.txt`, `convert_*.txt` (what it fitted, its progress and errors), `convert_tidy.request` (after a finished run: unlisted fitted files are deleted at the next start), `reported_styles.txt` (styles you reported as looking wrong), `body_fit_running.txt`, `body_fit_paused.txt` and `body_fit_unclear_ends.txt` (the crash guard: converted styles in use, switched off after a crash, sessions that ended unseen) and the folder `converted\` with the fitted files and `copies\` with the copies of styles for the other body |
| folder `cache\` | What the mod learned from the game while you played (`catalog.txt` with shop lists and items, `hair_kit_models.txt`, `pictures\` with the style pictures, ...). Made again when deleted |
| folder `reports\` | Written for you to read or send: `ExtendedShops_report_<time>.zip` and `ExtendedShops_worn_styles.txt` from the Help page, `exports\ExtendedShops_sorting_<time>.txt` from the Styles page |
| folder `update\` | The in-game update: the downloaded setup, its install log and `backup-<version>\` (your files before the update) |
| folder `dev\` | Only with `developer=1`: dumps and tables of the developer tools |
| `before-1.1.0\` in a folder | Only when the update to 1.1.0 found a file twice (the old one at the top and a newer one in its folder): the old one is kept there. Nothing in it is used; delete it when everything works |
| `logo.png`, `symbol.png` | Tile picture and symbol |
| `installed.txt`, `Uninstall ExtendedShops.exe` | From the setup program: the list of installed files and the uninstaller |

</details>

<a name="logs"></a>

### Logs

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-status.jpg" alt="The Status page: what each part of the mod is doing"><br><sub>The Status page: what each part of the mod is doing</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-logs.jpg" alt="The Logs page: the log files and the space they use"><br><sub>The Logs page: the log files and the space they use</sub></td>
  </tr>
</table>

`ExtendedShops.log` holds the header (version, runner, game, character, settings), the core and every warning and
error of all parts. Each part writes its own file in `logs\`: `shop`, `styles`, `random`, `convert`, `fit`, `ui`,
`update`, `dev`, `reload` (hot reloads) and `install` (the install check). `logs\summary.txt` counts the lines and codes of each session and says how
it ended; it is written when the game closes, a second after any warning or error, and at a crash, with the place
where it crashed. A crash it could not see is named at the next start.

Every line has the same columns: `time | level | area | code | text | key=value`. Levels are `ERROR`, `WARN`,
`INFO` (always written) and `DEBUG`, `TRACE` (only with `developer=1`). Every warning and error has a fixed code such as
`CONV-E01`; [the log codes](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/log-codes.md) list them with their meaning and likely cause. The same line many times in a row
is written once, followed by `same as above xN`. Logs rotate by themselves: a full file (4 MB for `ExtendedShops.log`, 2 MB for a
part) goes to `logs\archive\`, the last session's files are kept as `.previous.log` and go to the archive at the next
start, and archived files are deleted after 14 days or when the archive grows above 64 MB (oldest first). After an
update the first start also removes log files of earlier versions that nothing writes any more. The mod's menu shows them on
the **Logs** page. Section `[Log]` of the ini: `level` (`info`, `warn`, `error`), `debug_areas` / `trace_areas` (with
`developer=1`: `all` or a list such as `styles,convert`), `archive_days`, `archive_mb`.
