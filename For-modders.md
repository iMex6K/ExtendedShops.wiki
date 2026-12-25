<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Für-Modder) · [Overview](Home)

<a name="for-modders"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-modders.jpg?v=5" alt="For modders" width="100%">

This chapter describes how the mod works, what is known about the game's shops and how to build the mod.

### How it works

The shops use natives to query which items a list contains, whether a shop sells an item and whether it is unlocked.
ExtendedShops hooks these natives. The game's own function runs first. For style items, the hook then changes a "no"
to a "yes" or returns a longer list.

**NPC styles** are styles (kits) no shop sells. In this game an item's key is its kit hash, so an item with an NPC
kit's hash as key shows that NPC style, if the item database accepts it. The mod makes it accept it in two ways:

1. Every ITEMDATABASE, INVENTORY and UNLOCK native that gets an NPC style's key is answered for a real item of the
   same kind (the template) instead, and item info handed back names the NPC key again.
2. At game start, before a saved game is loaded, the mod copies the template's entries in the game's item tables for
   every NPC style, with the key changed. From then on the inventory books, saves and dresses an NPC style like a
   real one.

**NPC outfits:** many NPC styles are only in the game's kit store while an NPC that wears them is loaded. Loading the
first outfit of an NPC model brings all its kits along, so when a shop shows an NPC style or the player wears one, the
mod asks the game to load one outfit of a model that holds it and keeps it for the session. Which kit belongs to which
model and category is in generated tables, so lists and tabs need no loaded kit. No NPC is created.

**The logo** is a texture of the mod's own with an asset entry of its own; the mod answers the tile picture's size,
loaded and lookup questions for its key.

**Own tabs and entries** (NPCs, Jason / Lucia, Remove Mod Styles) are extra nodes in the shop's menu tree, answered in
the hooks of the menu natives; their titles and item names come from a hook on the game's text lookup.

**Putting styles back on** after loading works like the game's own shops do it: copy the player's look into an outfit
collection, put the kept styles into it, let the game load it and apply it to the player.

<details>
<summary><b>Source files</b></summary>

The sources are in `src/<module>/`: `plugin` (entry point, ini, menu pages), `shop` (shop lists, hooks, item tables),
`styles` (kept styles, random look, tattoo camera), `fit` (fitting styles to the body), `ui` (the mod's window,
messages, input), `game` (game calls and helpers), `dev` (research tools) and `generated` (tables written by the
scripts in `tools/`).

| File | Purpose |
|---|---|
| `plugin_main.cpp` | Plugin entry, log, reading the ini, tick |
| `folder_migration.cpp`, `mod_files.cpp` | Where the mod's files live (`data\`, `converter\`, `cache\`, `reports\`, `dev\`) and moving the files of versions before 1.1.0 there at the start |
| `hot_reload.cpp` | What one copy of the mod hands to the next on a hot reload (the shop visit, labels), its own log `logs\reload.log` |
| `plugin_menu.cpp`, `plugin_shops_page.cpp`, `plugin_controls_page.cpp`, `plugin_convert_page.cpp`, `plugin_pause_menu.cpp`, `plugin_random_settings.cpp`, `plugin_internal.hpp` | The pages of the mod's menu, the converter page, the pause menu row, the random look's settings; what these units share |
| `mod_gui.cpp`, `mod_gui_draw.cpp`, `overlay_toast.cpp`, `notify.cpp`, `input_device.cpp`, `ui_font.cpp`, `ui_look.cpp`, `markdown.cpp`, `notes_view.cpp` | The mod's own menu window (window and input; its drawing in `mod_gui_draw`), the small message window and side panels, input, their fonts (Roboto, Anton, Permanent Marker, built in) and their shared look (colours, plates, panels, chips, keys: `ui_look`, pictures from `tools/gen_gui_art.py`); the changelog full screen, read and laid out like GitHub's release page |
| `config.cpp` | The ini |
| `style_rules.cpp`, `catalog_file.cpp` | Which lists are style lists and which items they get (no game code) |
| `native_hooks.cpp` | Hooks on the shop natives, the unlock checks and the item lookup; `install_hooks` puts the hooks of the units below in place |
| `native_hooks_lists.cpp`, `native_hooks_tabs.cpp`, `native_hooks_ui.cpp`, `native_hooks_logo.cpp`, `native_hooks_internal.hpp` | What a shop list holds, the mod's own tabs in the shop tree, text lookup and item marks, the logo on the tiles |
| `native_aliases.cpp` | NPC style keys in the item natives, purchase and preview watch, other look mods |
| `item_tables.cpp` | Copies template entries into the item tables for every NPC style |
| `item_lookup_stub.cpp` | The way from the middle of the game's item lookup into the mod and back: its first bytes stay the game's, so VISE and other mods can hook it for clothing of their own |
| `unlock_check_stub.cpp` | The same for the purchase's unlock check, so clothing that other mods add through VISE can be bought beside ExtendedShops |
| `item_texts.cpp`, `item_marks.cpp` | Names, badge and source line of the mod's items |
| `category_fixes.cpp` | Kinds corrected by hand (`data\category_fixes.txt`, made with Sort styles, [copy-check.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/copy-check.md), and the shipped `generated/default_category_fixes.hpp` from `tools/gen_default_category_fixes.py`): which tab of a row lists an NPC style |
| `hair_bodies.cpp` | The body each NPC hairstyle is made for (`generated/hair_bodies.hpp` from `tools/gen_hair_bodies.py`), for the switch `hair_own_body` and the random look |
| `style_copies.cpp` | Copies left out of the shops: the proven ones (`generated/proven_copies.hpp` from `tools/gen_identical_styles.py`, [styles/proven_copies.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/proven_copies.md)) and the groups marked the same in `data\copy_check.txt`; a kept copy counts as its original |
| `list_coverage.cpp` | Developer check: which NPC styles the shop lists held this session (`reports\shop_coverage.txt`, [list-coverage.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/list-coverage.md)) |
| `shop_tabs.cpp`, `mod_actions.hpp` | Own tabs and the Remove Mod Styles entry |
| `remove_prompt.cpp` | The barber's Remove Makeup per make-up tab, the plain look on the tile after it, no leftover prompt on other tiles |
| `kept_styles.cpp` | Remembers bought NPC styles and puts them back on after loading; its tick drives the units below |
| `kept_styles_dressing.cpp`, `kept_styles_booking.cpp`, `kept_styles_npc_dressing.cpp`, `kept_styles_load_steps.cpp`, `kept_styles_character_steps.cpp`, `kept_styles_settings.cpp` | Dressing the character with the kept styles, booking them into the game's inventory, dressing an NPC for the developer tests, the tick's steps around loads and for the other character and the shop, the settings the rest of the mod sets |
| `kept_styles_purchase.cpp`, `kept_styles_removal.cpp`, `kept_styles_garments_off.cpp`, `kept_styles_tied_hair.cpp` | What a shop previews and sells, taking styles off again, hair tied back in the tattoo studio |
| `kept_styles_random.cpp`, `kept_styles_random_panel.cpp`, `kept_styles_look_backup.cpp`, `kept_styles_underwear.cpp`, `kept_styles_face_camera.cpp`, `kept_styles_copy_check.cpp` | The random look: rolling, its controls and panel, the look before it, underwear only, the face camera, the copy check of styles with identical data and Fix categories |
| `kept_styles_worn_look.cpp`, `worn_look.cpp` | The clothing each lead wears, remembered in the save and put back on after a load |
| `kept_styles_handover.cpp` | The shop visit in progress, handed to the next copy on a hot reload |
| `kept_styles_look_loss.cpp` | Writes to the log why bought styles left the character's look and what put them back on (only when something changed) |
| `kept_styles_self_test.cpp`, `kept_styles_copies_loop.cpp`, `kept_styles_inventory_test.cpp`, `kept_styles_test_dressing.cpp`, `kept_styles_skin_probe.cpp`, `kept_styles_internal.hpp` | Developer self-tests, the loop test of per-character copies ([copies-loop-test.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/copies-loop-test.md)), the inventory test ([inventory-test.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/inventory-test.md)), the skin probe ([skin-probe.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/skin-probe.md)) and the dressing they share; what the `kept_styles*` units share |
| `convert_files.cpp` | The converter's files as the game and the converter window both read them: game folder, progress, time left, the list of styles to fit first |
| `convert.cpp`, `body_fit.cpp` (and its parts `body_fit_probe`, `_load`, `_kit_store`), `body_fit_guard.cpp`, `body_fit_crash.cpp`, `tools/esconvert` (Rust) | Fitting styles to the other body: starts the converter, uses its results |
| `copies.cpp`, `copies_hooks.cpp`, `stand_ins.cpp` | Per-character copies: a converted style is its own model for the other body, and each body's look wears it; a face piece made for the other body without a copy is drawn by the body's own one |
| `kit_templates.cpp` | The game's grill templates (NPC Grillz offered by the mod) made wearable kits |
| `grill_colours.cpp`, `tools/gen_grill_colours.py` | The mod's own grill colours: a game grill's kit under a name of its own with other palette colours |
| `hair_variants.cpp` | Hairstyles of one 3D model on one tile |
| `update_check.cpp`, `portrait_refresh.cpp` | Check for a newer release, the character wheel's portrait |
| `auto_update.cpp`, `release_info.cpp`, `web_get.cpp`, `semver.hpp`, `update_test_source.cpp` | Download a newer release's Setup, check its SHA-256, back up and install when the game closes; read GitHub's release answer; one HTTPS request; version order by SemVer (shared with the setup); a local stand-in for GitHub to test the update (developer=1, [update-test.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/update-test.md)) |
| `plugin_style_tools_page.cpp` | The sorting rows of the Styles page: starts Sort styles and Find copies, their progress, the export |
| `install_check.cpp`, `install_check_lists.cpp`, `plugin_install_page.cpp` | The install check: VISE, the mod's files, the fitted styles, other mods and the clash list (the setup's `conflicts.ini`, built in), its rows on the Help page and `logs\install_check.txt` |
| `npc_outfits.cpp` | Loads the NPC outfits that bring the NPC styles shown or worn, and the face tattoos |
| `tattoo_camera.cpp` | Camera choice for NPC tattoos (Page Up / Page Down, `data\TattooCameras.txt`) |
| `safe_lock.cpp` | Locks that log instead of hanging when a hook is entered twice |
| `game_call_mark.cpp`, `thread_stop.cpp` | The last game call (named at a crash, a hang and the unload); stopping the mod's threads at an unload with a time limit |
| `process_end.cpp` | Tells a normal close of the game from a crash (hook on the process end), so converted styles stay on after a close |
| `log.cpp`, `log_codes.hpp`, `plugin_log_pages.cpp` | The one logger (levels, areas, codes, rotation, summary), its code table, the status and log rows of the Help page |
| `mod_picture.cpp`, `hud_card.cpp`, `start_message.cpp` | Logo on the tiles, the start message card |
| `tile_numbers.cpp` | The logo with each tile's place in its list, one picture per number, made while no shop menu is open |
| `game_calls.cpp`, `game_image.cpp`, `game_window.cpp`, `text.cpp`, `title_imports.cpp` | Finding the game image and its imports, calling native handlers directly, the game's window, text conversion |
| `hook_target.hpp` | What stands where a hook goes: the game's code, another mod's jump with the game's code behind it (hooked over, both run), or an unknown build (left alone) |
| `hook_code.hpp` | Puts a hook on a game function once its first bytes are checked |
| `played_body.hpp` | Who is played and on which body: the two leads' model, inventory and character, and the body of any other model from the game's "is male" answer (for mods that swap the player's look or model) |
| `virtual_items.cpp` | Which NPC style borrows from which real item |
| `style_dump.cpp`, `character_kit_scan.cpp`, `ui_research.cpp`, `hook_times.cpp` | Developer tools (only with `developer=1`) |
| `model_probe.cpp` | Developer research probe (only with `developer=1`): what a mod that swaps the player's look, head or model changes on the played ped, in `dev\model_probe.txt` ([model-probe.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/model-probe.md)) |
| `start_watch.cpp`, `hook_count.cpp` | Developer start watch (only with `developer=1`): every hook and game call of the mod from the game's start to the first loaded save, in `logs\start.log` ([start-watch.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/start-watch.md)) |
| `recorder.cpp`, `recorder_scene.cpp`, `recorder_data.cpp`, `recorder_filter.cpp`, `recorder_internal.hpp`, `tools/logq.py` | Developer recorder (only with `developer=1`): the game's native calls with their triggers, scenes (<kbd>Ctrl</kbd>+<kbd>F9</kbd>), shop tile data in `dev\`; `logq.py` searches it |
| `*_items.hpp`, `virtual_*.hpp`, `catalog_seed.hpp`, `alias_sites.hpp`, `npc_kit_models.hpp`, `npc_kit_categories.hpp`, `added_styles.hpp`, `hair_duplicates.hpp`, `identical_styles.hpp`, `tattoo_poses.hpp` | Generated tables (see `tools/`) |

</details>

### Notes for other modders

Everything we learned on the way, with the exact hashes and offsets, is in
[`docs/modding-notes.md`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/modding-notes.md), including how we did the visible parts:

- [the logo on the item tiles and the message card](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/shops.md#pictures-and-message-cards)
- [own tabs and the Remove Mod Styles tile](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/shops.md#own-menu-entries-and-action-tiles)
- [item names, badges and texts](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/shops.md#item-names-badges-and-texts)
- [loading NPC styles without NPCs](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/dressing.md#loading-an-npcs-outfit-without-the-npc) and
  [the character kit files](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/items-and-kits.md#character-kit-files)

**Mod API:** another mod (a look editor, for example) can ask a running ExtendedShops for the name and kind of
every NPC style and the styles a character bought, through a small C header: [Mod API](Mod-API).

**Style and item list:** [`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles) has every style item of the game
([`shop_items.csv`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/shop_items.csv): 1,466 items with name, kind and which shops sell them) and
1,630 NPC styles ([`npc_styles.csv`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/npc_styles.csv): kind, shop and the NPC models that wear them; an older list, without
the styles and names added since), generated from
the game files by `tools/gen_style_list.py`, plus [`style_check.md`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md) /
[`style_check.csv`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.csv) (every NPC style compared with the game's styles by model and textures,
`tools/gen_style_check.py`).

The short version:

- **Shop lists** come from `_ITEMDATABASE_GET_ITEM_SOURCE_LIST` (a span of 8-byte entries) and the menu tree from
  `_ITEMDATABASE_GET_ITEM_SET_ENTRIES` (24-byte entries, item key first). Handing back your own span works, as long as
  the memory stays alive: scripts keep the view for a while.
- **Tabs** come from `_ITEMDATABASE_GET_ITEM_SUBSETS`. A tab's title is the text whose label is the node key.
- **Kit hash == item key.** A shop previews an item by putting `0x44E21C90 << 32 | key` into an outfit collection.
- **The shop menu filters entries** whose item record does not belong to the list. A virtual item has to borrow the
  record of an item from the same list, not just of the same kind.
- **Purchases** are refused by a transaction unlock check (RVA `0x2EC3CA0`) with `B1362542` (item not unlocked) or
  `1AE73071` (required pack missing). Forcing `_INVENTORY_VALIDATE_ITEM_LIST` alone books nothing.
- **Item tables** are sorted arrays with a 16-bit count: object A (`0xABB9AA8`) +0x18 items, +0x30 item extras,
  object B (`0xABB75A0`) +0x58 item definitions. A new item needs entries in all three. Extend them once at start;
  inserting while the game runs froze it.
- **NPC-only kits** (face tattoos and more) are only in the kit store while an outfit that holds them is loaded.
  `REQUEST_MODEL` alone does not load character kits; requesting the model's first outfit does.
- **Own texts** for any number of items: answer unknown labels in the game's text lookup (RVA `0x37580D0`).
  `VISE::_SET_TEXT_LABEL` only overrides up to 64 existing labels.
- **Badges and edition lines** are labels shared by all items; to change them per item, swap the label in the menu's
  data binding step (RVA `0x100B0C0`), not in the text lookup.
- **Saved games keep NPC items** that are in the item tables, but the game only equips at load what it can dress right
  away.

### All styles at a glance

[`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles) lists the styles the mod offers, generated from the game's files: the game's own style
items (with the shops that sell them and the shops the mod adds them to), the NPC styles (kind, shop and which NPC
models wear them), the [style check](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md) of 4,768 NPC styles (unique, variant or not comparable)
and the [hairstyle groups](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/hair_duplicates.md) by 3D model and the [styles with identical kit data](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/identical_styles.md). GitHub shows the CSV files as searchable
tables.

### Building

With MinGW-w64 (Linux, WSL or MSYS2):

```bash
sudo apt install g++-mingw-w64-x86-64-posix   # Debian/Ubuntu
./build.sh                                     # -> build/ExtendedShops.asi
```

The converter is a Rust program (`tools/esconvert`, `cargo build --release --target x86_64-pc-windows-gnu`), and
`tools/installer/build.sh` builds the setup program and the uninstaller.

GitHub Actions builds every push and pull request and uploads a ready-to-copy `bin` folder (with logo and symbol) as
an artifact.

The tables in `src/generated/` are generated by the Python scripts in `tools/` from game data and from data the mod writes
with `developer=1`. Neither is part of this repository; a normal build doesn't need them.

