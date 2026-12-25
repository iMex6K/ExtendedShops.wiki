<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Einstellungen) · [Overview](Home)

<a name="settings"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-settings.jpg?v=5" alt="Settings" width="100%">

### The mod's menu

You can open the menu in three ways:

- Open the pause menu and choose **ExtendedShops**. This needs VISE 0.9.7 or newer.
- Press <kbd>Ctrl</kbd> + <kbd>M</kbd>, or hold <kbd>R3</kbd> and press D-pad right.
- Press <kbd>F4</kbd> (vise-menu) and choose **ExtendedShops**.

The pages are listed in the bar on the left. The settings are to the left and right of your character. The box at the
bottom right explains the selected setting and shows its recommended value. The right stick (<kbd>Z</kbd> /
<kbd>C</kbd>, <kbd>Q</kbd> / <kbd>E</kbd>) turns and zooms the view. <kbd>Y</kbd> / <kbd>△</kbd> (<kbd>H</kbd>) hides
the menu for a screenshot.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/pause-menu.jpg?v=3" alt="The ExtendedShops row in the game's pause menu"><br><sub>The ExtendedShops row in the game's pause menu</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-conversion.jpg?v=6" alt="The page Fit NPC styles"><br><sub>The page Fit NPC styles</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-shops.jpg?v=3" alt="The page Shops: all shops, then one switch for each kind"><br><sub>The page Shops: all shops, then one switch for each kind</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-shops-clothing.jpg?v=3" alt="A single kind of shop, here clothing: pink is sold in every store"><br><sub>A single kind of shop, here clothing: pink is sold in every store</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-controls.jpg?v=4" alt="The page Controls: select a line and press the new keys"><br><sub>The page Controls: select a line and press the new keys</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-help.jpg?v=3" alt="The page Help: report a problem, status and logs"><br><sub>The page Help: report a problem, status and logs</sub></td>
  </tr>
</table>

| Page | What it holds |
|---|---|
| **Start** | The four presets: Immersive, Complete, Lite, Custom. Right: the Random look and its combos, your play stats (play time in total and as Jason and as Lucia, styles bought, random looks, the kind of shop you buy most in) |
| **Play as** | Play as another character of the story: the list with a search on the left, what changes and what stays on the right (see [Play as](Features#play-as)) |
| **Shops** | What the shops sell. **Everything in every shop** is one switch for all; below it one for each kind of shop. LB / RB (or Tab) opens a single kind (barber, tattoo studio, nail salon, clothing): its categories on the left, the tabs of the category as tiles on the right, pink = every shop sells all of it, grey = each shop has its own range. Also here: locked styles, NPC styles, the other character's styles, prices, tile grid and numbers, NPC clothing and the look of the racks |
| **Settings** | The mod's main switch, how many messages it shows and where, updates (tell me, download, off), this menu's language, button symbols, sounds and shade, **Reset everything on every page** |
| **Controls** | The combos that open this menu and Random look or report a wrong style in a shop: select a line and press the new keys. Switches for the keys in the shops and, behind a line, for those inside the Random look panel |
| **Fit NPC styles** | Left: the switch Fit NPC styles and "When to fit" (On demand or All in advance). Right: the progress, fit all again (with All in advance) and delete the fitted files |
| **Styles** | Left: take off all styles of the mod, or one kind, without a shop. Right: put NPC styles into the right tabs, find styles that look the same, export your sorting (see [Help sort the styles](Help-sort-styles)), start Random look |
| **Help** | **Report a problem on GitHub** (logs as a zip, opens the bug report form), **Repair invisible character**, the guide, the website; version, problems of this session, the install check, what runs right now; the newest log lines, the log files, clearing them; mod info, worn styles panel, **Open the mod folder** |

A button with cut corners runs an action immediately. A row with an arrow › opens another page or list. A switch turns
a setting on or off; if it is half on, only some of the settings it controls are on. The bottom row shows the keys for
the keyboard or controller you use:

| | Controller | Keyboard |
|---|---|---|
| Move through rows and columns | D-pad | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> |
| Flip a switch, press a button, change a choice | <kbd>A</kbd> / <kbd>✕</kbd> | <kbd>Enter</kbd> |
| While changing a choice | D-pad left / right, then <kbd>A</kbd> or <kbd>B</kbd> | <kbd>←</kbd> <kbd>→</kbd>, then <kbd>Enter</kbd> or <kbd>Esc</kbd> |
| Other shop on the page Shops | <kbd>LB</kbd> / <kbd>RB</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> / <kbd>Tab</kbd> |
| Reset the open shop on the page Shops | <kbd>X</kbd> / <kbd>□</kbd> | <kbd>R</kbd> |
| Change a key combo | <kbd>A</kbd> on its line, then the new button | <kbd>Enter</kbd> on its line, then the new keys; <kbd>Esc</kbd> keeps, <kbd>Del</kbd> switches off |
| Switch page | D-pad left from the left column into the page bar, then up / down | <kbd>←</kbd>, then <kbd>↑</kbd> <kbd>↓</kbd> |
| Back | <kbd>B</kbd> / <kbd>○</kbd> | <kbd>Esc</kbd> |

#### Sorting

Some NPC styles are in the wrong tab, and some look the same as another style. You can correct this on the page Styles
with **Sort styles into the right tabs** and **Find styles that look the same**. **Export my sorting** saves your
changes to a file that you can send in, so that they can become the default for all players. For instructions, see
[Help sort the styles](Help-sort-styles).

### Switches

All settings are saved in `bin\plugins\ExtendedShops\ExtendedShops.ini`, section `[ExtendedShops]`. `1` means on, `0`
means off. Changes to the file apply from the next game start.

> [!NOTE]
> "Default" is what the mod writes into a new ini. On a new install the setup then applies the **Complete** preset:
> the other character's styles in the shops, every shop sells everything, NPC styles have prices.

<details>
<summary><b>All switches</b></summary>

| Key | Default | Meaning |
|---|:---:|---|
| `enabled` | 1 | `0` switches the whole mod off |
| `language` | auto | Language of the mod's menu, messages and shop names: `auto` = the one the game is set to, `en`, `de`, `fr`, or the name of a file in `languages\` (`es` for `es.po`). On the menu's page Settings |
| `unlock_locked_styles` | 1 | Magazine, chapter, edition and pack styles can be bought |
| `whole_shop_lists` | 1 | Every branch offers every style of its kind |
| `all_styles_everywhere` | 1 | 1: every shop sells all the styles the mod adds. 0: like in the game itself, every shop has its own range, a fixed part (about 40 %) chosen by where the shop is, the same in every session. The game's own styles are not changed |
| `own_range_tabs` | empty | With `all_styles_everywhere` `1`: the tabs that still have their own range per shop, separated by commas, for example `barber.dreads,studio.torso`. Set on the menu's page Shops |
| `cross_character` | 1 | Jason's styles in Lucia's shops and the other way round. Some styles are made for one body and can look wrong |
| `missing_tabs` | 1 | With `cross_character`: a shop also gets the tabs only the other character's shop has |
| `partner_tab` | 1 | With `missing_tabs`: the other character's styles are in a separate tab (**Jason** / **Lucia**) instead of between your own styles |
| `npc_styles` | 1 | NPC styles as extra shop items |
| `npc_clothing` | 1 | Clothing stores sell clothing that only NPCs wear, on the racks of the same kind and only for the character whose body it fits. If a rack has its own range (`all_styles_everywhere` `0` or `own_range_tabs`), a store only sells pieces that match its style; uniforms and work clothes are then sold at thrift stores. Disabled while Wardrobe Studio is loaded |
| `clothing_sort_by_cut` | 1 | Sorts NPC clothing on a rack so that all colors and prints of a piece are next to each other |
| `clothing_colours_in_tile` | 1 | All colors and prints of a piece of NPC clothing share one tile. V (controller: View) or Page Up / Page Down switches between them |
| `clothing_look_tabs` | 0 | The racks with the most NPC clothing get tabs: All (the store's own pieces, then all NPC pieces), Casual, Sport, Swim, Going Out, Work, Street and Story. The tab depends on the NPCs that wear the piece. Requires a game restart |
| `npc_tab` | 1 | NPC hairstyles (barber: Short, Medium, Long, Dreads) and NPC nails (nail salon) get tabs of their own; `0` puts them into *Special* and the salon's own tabs |
| `hair_own_body` | 0 (1 with Immersive) | `1`: the barbers list only the NPC hairstyles made for the body you play: men's for Jason, women's for Lucia. Applies from the next visit to a barber (Shops > Only hair for this body) |
| `hair_variant_tiles` | 1 | NPC hairstyles with the same 3D model are one tile; V (controller: View) steps through its variants (in the one-row view D-pad up / down). `0`: every hairstyle a tile of its own. Needs a game restart |
| `hair_variant_native` | 1 | With `hair_variant_tiles`: the variant tiles use the game's own variant groups, as in the tattoo studio |
| `hair_variants_tab` | 1 | NPC hairstyles that use the 3D model of a game hairstyle go into a **Variants** tab behind the NPC tab. Needs `npc_tab` and a game restart |
| `npc_kind_tabs` | 1 | NPC hair colours and make-up (barber), NPC tattoos of each body zone and NPC piercings (tattoo studio) get tabs of their own; `0` mixes them into the game's tabs |
| `npc_list_tabs` | 1 | With `npc_kind_tabs`: Facial Hair Color and Grillz get two tabs, the game's own items and the NPC styles |
| `npc_brows` | 1 | the brows and lashes of all NPCs in the barbers' Brows and Lashes tabs (the game itself lets no one choose brows); `0` leaves them out |
| `npc_body_tattoos` | 1 | NPC tattoos below the head as well; `0`: only head and neck |
| `other_studio_zones` | 1 | An NPC tattoo of a kind only the other character's studio sells is added to the matching zone tab |
| `piercing_metal` | 1 | NPC piercings, which come without a metal (black in the studio), are silver |
| `compare_hair` | 0 | For sorting out duplicates: NPC hairstyle tabs sorted by 3D model, tiles named with their group. Needs a game restart |
| `prices` | 1 | An NPC style costs what the shop item it is based on costs, NPC clothing what the stores' own pieces of its kind cost, from the cheapest to the dearest. 0: both are free. The game's own items keep their prices |
| `price_range` | 0 | Experimental. With prices on, an NPC style costs what one fixed game style of the same kind costs, so prices differ |
| `npc_outfits` | 1 | Loads the NPC outfit that contains a style when the style is shown in a shop or worn. `0`: loads only the outfits with the face tattoos |
| `face_tattoos` | 1 | Keeps the outfits of nine NPC models loaded that hold the gang face tattoos |
| `list_outfits_body_tattoos` | 0 | In test: NPC body tattoos in a studio list also load their NPC outfits (about 400 models) |
| `preload_npc_outfits` | 0 | `1` loads every NPC outfit (about 500) right after the game start instead of when needed. Not recommended |
| `npc_tiles_always` | 1 | The shop menus list every NPC style from the start, also while its NPC outfit is not loaded yet; the outfit is loaded when the tile is shown |
| `book_npc_styles` | 1 | A bought NPC style goes into the inventory like a real one |
| `play_as_body` | 1 | A lead that plays as another character takes its body shape and height too, and the clothes are fitted to that body; 0: only its face and skin |
| `play_as_met_only` | 0 (1 with Immersive) | A lead can only play as characters you have already met in this save; the list grows with the story, and a message names each new one (**You met a new playable character**). 0: all characters are available |
| `redress_after_load` | 1 | The mod remembers bought NPC styles itself and puts them back on after loading a save |
| `remove_entry` | 1 | Menu entries that take the mod's styles off the current character again, one at the barbers (tiles for hairstyles, beards, make-up with brows) and three in the tattoo studios (tattoos, piercings, grillz) |
| `remove_all_tiles` | 1 | With `remove_entry`: **Remove Mod Tattoos** and **Remove Mod Piercings** get a second tile that takes off every tattoo or piercing, the game's own too (they stay in your inventory) |
| `remove_nails_entry` | 1 | With `remove_entry` on, the nail salon gets such an entry too (a tab with one tile) |
| `remove_alert` | 0 | In test: the message after a removal is the game's alert screen with a button instead of a message card |
| `logo` | 1 | Tiles of NPC styles show `logo.png` |
| `mod_symbol` | 0 | Shows `symbol.png` over the logo's bottom right corner |
| `tile_numbers` | 1 | Tiles of the mod's styles show their place in the tab at the top left (drawn on `logo.png`) |
| `shop_grid` | 3 | The tiles of barbers, tattoo studios and clothing stores: `3` a grid of 3 x 3 that scrolls down, `0` one row like in the game; the wardrobe always uses one row. Requires a game restart (Shops > Shop tiles) |
| `game_tabs_first` | 0 | 1: the mod's tabs come after all of the game's tabs. 0: they start in second place. Requires a game restart (Shops > Game's tabs first) |
| `random_beard` | 0 | Random look also gives Jason a random beard with a random colour |
| `start_message` | 1 | A message a few seconds after loading that says the mod is loaded (not on the first start, when the setup opens) |
| `ready_message` | 1 | With `preload_npc_outfits=1`: a second message once all NPC styles are loaded |
| `debug_log` | 0 | 1: every part of the mod writes its own log, for a bug report. 0: only the start, warnings, errors, updates and the install check (Help > Debug logs) |
| `developer` | 0 | For development: extra log lines and a menu action that writes data for the generators in `tools/` |
| `groups` | all | Kinds of styles the mod adds to the shops: `Hair,FacialHair,Brows,Makeup,Nails,Tattoos,Grills,Piercings` |

</details>

<details>
<summary><b>More keys</b> (the mod's menu sets most of them)</summary>

| Key | Default | Meaning |
|---|:---:|---|
| `menu_key_mod`, `menu_key_vk` | 3, 77 | The keyboard combo that opens the mod menu anywhere in the game: the keys to hold (0 Ctrl + Shift, 1 Ctrl + Alt, 2 Shift + Alt, 3 Ctrl, 4 Alt, 5 off) and the key to press (77 = M; a letter or F1 to F12) |
| `menu_pad` | right | The controller button that opens the mod menu while `[Random] pad_hold` (R3) is held: `right`, `left`, `up`, `y`, `x` or `none` |
| `notifications` | 2 | How many messages the mod shows: 0 none, 1 problems only, 2 problems and actions. The message that fitted styles are off is always shown in a window with an OK button |
| `shop_notices` | 1 | Messages show in the mod's own small window; `0`: the game's hint box |
| `notice_corner` | 0 | Corner of that window: 0 top right, 1 top left, 2 bottom right, 3 bottom left |
| `menu_sound_volume` | 20 | The mod menu plays the game's own menu sounds (open, close, move, tabs, pick, back); `0` switches them off. If the game's sounds are not available, the mod plays its own sounds at this volume (0 to 100) |
| `menu_shade` | 1 | How dark the mod menu's sides are over the game: `0` light, `1` normal, `2` dark (Settings > Menu shade) |
| `check_updates` | 1 | Asks GitHub whether a newer release exists: at game start a newer one is offered in a popup (Start update, Later, Open changelog), later in the game only a small message points to Settings > Updates |
| `update_check_minutes` | 30 | How often the check runs again while you play (0 = only at game start) |
| `auto_update` | 0 | 1: a newer release's Setup is downloaded at game start and checked against GitHub's SHA-256. It is installed only when you pick **Install when the game closes** (mod menu > Settings > Updates) |
| `pause_icon` | 1 | The ExtendedShops row in the pause menu shows the mod's logo |
| `tattoo_hair` | 1 | The Head & Neck previews of the mod's tattoos and piercings can tie the hair back |
| `logo_size` | 100 | Size of the logo on the tiles, in percent |
| `npc_outfit_keep_seconds`, `npc_outfits_max` | 90, 60 | How long an NPC outfit stays loaded after its styles were last shown, and how many at most |

Section `[Random]` holds what the random look panel sets (style, loop time, sound volume, categories, the controller
buttons), and `[Convert] game_folder=` names the game folder for fitting NPC styles. If the mod does not find the game
folder, it asks you to choose it when fitting starts and saves it here. `[Convert] fitting=` is `on` or `off` (the
switch Fit NPC styles; an ini of an earlier version is moved over once: on when any of its kinds `convert_hair`, ...
was on). `[Convert] fit_mode=` is `as_needed` (On demand: styles worn or looked at are fitted then) or `all` (All in
advance: every style in the background, again after an update that improves the fitting). `[Convert]
close_up_copies=done` is set by the mod after it has added close-up copies to styles fitted by version 1.2.1.
`[Random] keys_off=` lists the keys switched off on the Controls page (for example `panel_hide,tie_hair`); the random
look's controller combo is off with `pad_toggle=none`. `[Convert] report_key_mod=` and `report_key_vk=` are the combo
that reports a wrong style in a shop, counted like `menu_key_mod` and `menu_key_vk` (0 and 67 = Ctrl + Shift + C).

</details>

### Texts

Section `[Texts]`. The names of the mod's tabs, menu entries and tiles and a few messages can be changed here, for
example to give the mod another name. A text you change here is used in every language.

**Language:** the menu's page **Settings > Language** (`language` in the ini) sets the language of the mod's menu,
messages, panels and shop tabs: Automatic (the default: the game's language), English, German or French. The names in the
shops change at the next game start; the names of NPC styles, the logs and the Setup stay English.

**Adding a language:** **Settings > Translate the mod yourself** creates a file with all texts and opens its folder.
Changes to the file appear in the game immediately. For instructions, see [Translate the mod](Translate-the-mod).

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
transparent, at most 512 × 512). A changed file is used from the next game start. Updates do not replace your own
picture. To restore the original, delete your file and install the mod again. The logo's source and generator are in
[`assets/logo`](https://github.com/iMex6K/ExtendedShops/blob/main/assets/logo).

### Files

All files of the mod are in `bin\plugins\ExtendedShops\`. The folder itself contains the settings, the main log and
the setup's files. All other files are in subfolders. Files from versions before 1.1.0 are moved there at the first
start and not deleted. To open the folder, use **Help > Open the mod folder** in the mod's menu.

<details>
<summary><b>All files</b></summary>

| File | Purpose |
|---|---|
| `ExtendedShops.ini` | Settings |
| `ExtendedShops.log`, `ExtendedShops.previous.log` | Log of this and the last session: its header, the mod's core and every warning and error. **Please attach it to bug reports.** |
| folder `logs\` | One log per part of the mod (`shop`, `styles`, `random`, `convert`, `fit`, `ui`, `update`, `dev`, `reload`, `install`), `summary.txt` (counts and codes of the session), `install_check.txt` (the result of the install check, as on the menu's Help page), `archive\` (older logs, deleted after 14 days). See [Logs](#logs) |
| folder `data\` | Your own data: `KeptStyles.txt` (NPC styles you bought, per character, for putting them back on after loading), `play_as.txt` (the character each lead plays as), `play_as_names.txt` (the names the game gives the characters you have seen, for "only characters you have met"), `category_fixes.txt` and `copy_check.txt` (your sorting from the Styles page), `TattooCameras.txt` (the cameras you picked for NPC tattoos), `RandomLookBackup.txt` and `UnderwearBackup.txt` (your own look while the random look or underwear mode is on, used to restore it, also after a crash), `UnderwearLook.txt` (the underwear sets for the random look), `install_check_seen.txt` (the incompatible mods the install check has already reported), `stats.txt` (the play stats on the menu's Start page). A `.bak` beside a file is its copy from the last start: the mod puts it back when a power cut left the file empty. To start over, delete the file itself; its copy goes with it |
| folder `converter\` | The converter that fits styles to your body: `esconvert.exe`, `ExtendedShops Converter.exe` (fits them without the game), `convert_models.txt` (the models it converts), `game_folder.txt` (the game folder, for the converter window), `converted.txt`, `convert_*.txt` (what it fitted, its progress and errors), `convert_tidy.request` (after a finished run: unlisted fitted files are deleted at the next start), `reported_styles.txt` (styles you reported as looking wrong), `body_fit_running.txt`, `body_fit_paused.txt` and `body_fit_unclear_ends.txt` (the crash guard: converted styles in use, switched off after a crash, sessions that did not end normally) and the folder `converted\` with the fitted files and `copies\` with the copies of styles for the other body |
| folder `languages\` | Your own translations (`es.po`) and `ExtendedShops.pot`, the file to translate from. Made by **Settings > Translate the mod yourself** |
| folder `cache\` | What the mod learned from the game while you played (`catalog.txt` with shop lists and items, `hair_kit_models.txt`, `pictures\` with the style pictures, ...). If you delete the folder, the mod creates it again |
| folder `reports\` | Files to read or to send in: `ExtendedShops_report_<time>.zip` and `ExtendedShops_worn_styles.txt` from the Help page, `exports\ExtendedShops_sorting_<time>.txt` from the Styles page |
| folder `update\` | The in-game update: the downloaded setup, its install log and `backup-<version>\` (a copy of your files from before the update) |
| folder `dev\` | Only with `developer=1`: dumps and tables of the developer tools |
| `before-1.1.0\` in a folder | Only when the update to 1.1.0 found a file twice (the old one at the top and a newer one in its folder): the old one is kept there. Nothing in it is used; delete it when everything works |
| `logo.png`, `symbol.png` | Tile picture and symbol |
| `installed.txt`, `Uninstall ExtendedShops.exe` | From the setup program: the list of installed files and the uninstaller |

</details>

<a name="logs"></a>

### Logs

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-help.jpg?v=3" alt="The page Help: what the mod is doing, the newest log lines and the log files" width="100%"><br>
  <sub>The page Help: what the mod is doing, the newest log lines and the log files</sub>
</p>

`ExtendedShops.log` holds the header (version, runner, game, character, settings), the core and every warning and
error of all parts. With **Debug logs** on (page **Help**, ini `debug_log`), each part writes its own file in `logs\`: `shop`, `styles`, `random`, `convert`, `fit`, `ui`,
`update`, `dev`, `reload` (hot reloads) and `install` (the install check). `logs\summary.txt` counts the lines and
codes of each session and states how the session ended. It is written when the game closes, one second after each
warning or error, and at a crash, including the place of the crash. If a crash could not be recorded, it is noted at
the next start.

Every line has the same columns: `time | level | area | code | text | key=value`. Levels are `ERROR`, `WARN`, `INFO`
(the core, `update` and `install` always, the other parts with `debug_log=1`) and `DEBUG`, `TRACE` (only with `developer=1`). Every warning and error has a fixed code such as
`CONV-E01`; [the log codes](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/log-codes.md) list them with their meaning and likely cause. The same line many
times in a row is written once, followed by `same as above xN`. Old logs are archived: a full file (4 MB for
`ExtendedShops.log`, 2 MB for a part) goes to `logs\archive\`, the last session's files are kept as `.previous.log`
and go to the archive at the next start, and archived files are deleted after 14 days or when the archive grows above
64 MB (oldest first). After an update the first start also removes log files of earlier versions that nothing writes
any more. The mod's menu shows them on the page **Help**. Section `[Log]` of the ini: `level` (`info`, `warn`,
`error`), `debug_areas` / `trace_areas` (with `developer=1`: `all` or a list such as `styles,convert`),
`archive_days`, `archive_mb`.
