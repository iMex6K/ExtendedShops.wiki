<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Mod-Schnittstelle) · [Overview](Home)

<a name="mod-api"></a>

## Mod API

Other mods can ask a running ExtendedShops about its styles. A look editor, a trainer or an outfit saver gets the
name and kind of every NPC style ExtendedShops puts into the shops, can tell whether a kit is one of them, and can see
which styles a character bought. It can then show and save "Wavy Lob" instead of an unknown kit, and leave a
bought style on instead of putting its own piece over it.

- **Reads.** The API calls nothing of the game and hooks nothing. The one thing it changes is a slot the player
  emptied or replaced in your mod's menu (`release_slot`). It costs nothing while no mod asks.
- **No hard dependency.** Without ExtendedShops (or with a version before 1.3.0) your mod simply gets no table and
  goes on as before.
- **Any language that can call C.** One header, no library to link, no export to look up.
- **Stable.** Version 1.0 keeps working in every later ExtendedShops; new functions and fields are only added at the
  end.

### What it answers

| Question | Function |
| --- | --- |
| Which version of ExtendedShops runs? | `mod_version` |
| Are the names there yet? | `is_ready` |
| How many styles are there, and which? | `style_count`, `style_at` |
| Is this kit one of ExtendedShops' styles, and what is its name? | `find_style` |
| Which styles did Jason (or Lucia, or another model) buy? | `bought_styles` |
| Is a style shop open right now? | `is_shop_open` |
| Which bought styles does ExtendedShops keep on in the save loaded now? | `active_styles` (1.1) |
| Is this style bought, kept on, or did another mod's look take its slot? | `style_state` (1.1) |
| Do two kits take the same place on the body? | `same_slot` (1.1) |
| Has any of that changed since I last asked? | `change_count` (1.1) |
| The player emptied or replaced a bought style's slot in my menu: give it to my mod | `release_slot` (1.1) |
| Which kit is this piece I read off the player really? | `original_kit` (1.2) |
| Which NPC clothing is there, and what is it called? | `garment_count`, `garment_at`, `find_garment` (1.3) |
| Which NPC clothing does Jason (or Lucia) own? | `bought_garments` (1.3) |
| Does the lead wear their own look, or does the Random Look or Play as run? | `look_state`, `played_character` (1.3) |

### Getting the files

| File | What it is |
| --- | --- |
| [`sdk/extendedshops_api.h`](https://github.com/iMex6K/ExtendedShops/blob/main/sdk/extendedshops_api.h) | The API: one C header, for C and C++ (C99 / C++11 or newer) |
| [`sdk/example/es_api_example.cpp`](https://github.com/iMex6K/ExtendedShops/blob/main/sdk/example/es_api_example.cpp) | Short examples: a name for a kit, is it ours, bought styles, every style |

These two files may be copied unchanged into another mod and shipped with it; their own notice at the top says so.
Everything else of ExtendedShops stays under its [licence](https://github.com/iMex6K/ExtendedShops/blob/main/LICENSE) ([terms of use](https://github.com/iMex6K/ExtendedShops/blob/main/docs/TERMS.md)).

### Quick start

```cpp
#include "extendedshops_api.h"

// A name for any kit: ExtendedShops' name when it is one of its styles, else your own fallback.
std::string name_of_kit(uint32_t kit, const std::string& fallback)
{
    const ES_Api* api = es_api_get();          // NULL: ExtendedShops is not there (yet)
    if (!api || !api->is_ready())
        return fallback;
    ES_StyleInfo info = {};
    info.size = sizeof info;                   // always set before a call that fills it
    return api->find_style(kit, &info) ? info.name : fallback;   // "Wavy Lob"
}
```

The rest of this chapter explains each part.

### How your mod finds ExtendedShops

When ExtendedShops loads, it writes the address of its function table into the process environment variable
`EXTENDEDSHOPS_API`, as a hex number. `es_api_get()` from the header reads the variable, checks the table's magic
number (`ES_API_MAGIC`), its major version and its size, and gives you the table or `NULL`.

- **`NULL`** means ExtendedShops is not installed, is older than 1.3.0, or has not loaded yet. Plugins load in no
  fixed order, so do not ask only once at your own start: ask when you need an answer (when your menu opens, at your
  first tick, when you save a look). Calling `es_api_get()` each time is cheap.
- **Keeping the pointer is fine.** The table stays valid until the game closes, also over a hot reload of
  ExtendedShops (below).
- **Without the header** (another language): read the variable, parse the hex number as a pointer, check the first
  four bytes against `0x49504553`, `version_major` against 1 and `size` against the size of version 1.0's table, then
  call through the function pointers. The table's layout is in the header; all functions use the platform's C
  calling convention (on Windows x64 the only one there is).

### Hot reload, threads, timing

- **Hot reload.** VISE can swap in a new ExtendedShops while the game runs. The old copy stays in memory (it pins
  itself) and from then on hands every call on to the new copy's table. A table pointer you kept therefore keeps
  answering with current data. While no copy is loaded (between the old one's shutdown and the new one's start, or
  after the last one shut down) every call answers "not ready": `is_ready` 0, counts 0, `find_style` 0.
- **Change count.** `change_count` starts at 0 again with every copy, so after a hot reload it can be smaller than
  before: compare it for "not equal", never for "greater".
- **Threads.** Every function may be called from any thread, also while the game's script thread runs. None of them
  waits for the game.
- **Cost.** `find_style` is a binary search over about 6,300 styles; `style_count` and `style_at` are a look into a
  list; `bought_styles` copies a short list under a lock. Asking every frame is fine; asking once per kit and keeping
  the answer is better.
- **When the names are there.** The names exist right after ExtendedShops loaded (before the first save is loaded).
  `is_ready` tells you; before it says 1, `style_count` is 0 and `find_style` finds nothing.

### Functions

All functions are members of the table (`api->find_style(...)`).

| Function | Answer |
| --- | --- |
| `uint32_t mod_version(char* text, uint32_t size)` | ExtendedShops' version (`1.3.0`, or `1.3.0-dev.1481` for a test build), cut to `size` bytes and always 0-terminated. Returns the full length, so a too small buffer can be told. |
| `int32_t is_ready(void)` | 1 once the names are there, 0 before and after ExtendedShops shut down. |
| `uint32_t style_count(void)` | How many styles there are. |
| `int32_t style_at(uint32_t index, ES_StyleInfo* out)` | The style at `index` (0 to count - 1, sorted by kit): 1 and `out` filled, 0 when there is none. |
| `int32_t find_style(uint32_t kit, ES_StyleInfo* out)` | 1 when `kit` is one of ExtendedShops' styles (and `out` filled, when it is not `NULL`), else 0. Pass `NULL` to only ask whether a kit is ours. |
| `uint32_t bought_styles(uint32_t model, uint32_t* kits, uint32_t capacity)` | The styles bought in the shops for a player model. Writes up to `capacity` kits into `kits` (may be `NULL`) and returns how many there are: call it once with `NULL, 0` for the count, then with a buffer that big. |
| `int32_t is_shop_open(void)` | 1 while a shop's menu is open (a barber, a tattoo studio, a nail salon, a clothing rack), from the first tile it shows. A look editor can wait until it is closed before it dresses the player. |
| `uint32_t active_styles(uint32_t model, uint32_t* kits, uint32_t capacity)` (1.1) | The bought styles ExtendedShops puts on this model in the save loaded now: `bought_styles` without the ones this save does not hold and without the ones whose slot another mod's look took. **These are the styles to leave alone.** Same arguments as `bought_styles`. |
| `uint32_t style_state(uint32_t model, uint32_t kit)` (1.1) | Flags: `ES_STATE_BOUGHT` (in `bought_styles`), `ES_STATE_ACTIVE` (in `active_styles`), `ES_STATE_OTHER_MODS_SLOT` (bought, but another mod's look filled its slot: the slot is that mod's). 0: ExtendedShops has nothing to do with this kit on this model. |
| `int32_t same_slot(uint32_t a, uint32_t b)` (1.1) | 1 when one kit replaces the other on the body: any two hairstyles, or two styles of the same kind and page (two beards, two lip make-ups). Works for the game's own kits too. Tattoos and piercings stack: always 0. |
| `uint32_t change_count(void)` (1.1) | Goes up whenever the three answers above may have changed: a purchase, a removal, a slot given to or taken back from another mod, a loaded save, a character switch. Read it at your own events and read the lists again only when it changed. |
| `uint32_t release_slot(uint32_t model, uint32_t kit)` (1.1) | **Only when the player, in your mod's menu, removed or replaced a bought style on purpose.** The bought styles of `model` in the slot of `kit` (the bought style itself, or any kit of that slot, also one of the game's) go to your mod: ExtendedShops takes them off at its next tick and leaves the slot to your mod, also after loading, until the player chooses a style for it in a shop again. They stay owned. Returns how many bought styles that are (0: none there). |
| `uint32_t original_kit(uint32_t kit)` (1.2) | A piece fitted to the lead's body is worn under a hash of ExtendedShops' own, which exists only while it runs. Gives the game's kit that hash stands for, and `kit` itself for every other kit. **Pass every kit you read off a ped or a look through it** before you call `find_style` or `same_slot`, compare it or save it. |
| `uint32_t garment_count(void)`, `int32_t garment_at(uint32_t index, ES_GarmentInfo* out)`, `int32_t find_garment(uint32_t kit, ES_GarmentInfo* out)` (1.3) | The NPC clothing, as `style_count`, `style_at` and `find_style` are for the styles. Clothing is in none of the style functions. They answer also while the player has NPC clothing switched off, because a bought piece stays an item. |
| `uint32_t bought_garments(uint32_t model, uint32_t* kits, uint32_t capacity)` (1.3) | The NPC clothing the lead owns in the save loaded now, worn or not. Arguments as for `bought_styles`. `ES_NOT_KNOWN` until it is read: the first call asks for that and it takes some seconds of play; ask again when `change_count` changed. It is read again after a load and after a shop closed. |
| `uint32_t look_state(uint32_t model)` (1.3) | `ES_LOOK_RANDOM`: the Random Look runs, so what the lead wears is not theirs; do not save it. `ES_LOOK_PLAY_AS`: the lead plays as another character. 0: their own look. |
| `uint64_t played_character(uint32_t model, char* name, uint32_t size)` (1.3) | Who the lead plays as: the character's 64-bit model hash, 0 for themselves; the name goes into `name` (may be `NULL`). |

The 1.1 functions are there only when `api->size >= ES_API_SIZE_1_1`, `original_kit` only when
`api->size >= ES_API_SIZE_1_2`, those of 1.3 only when `api->size >= ES_API_SIZE_1_3`; check that before calling them.

`style_at` and `find_style` only write into an `ES_StyleInfo` whose `size` is at least the size they know; set
`info.size = sizeof info` before each call.

`model` is the model hash as `ENTITY::GET_ENTITY_MODEL` gives it: Jason `0x1545B75D`, Lucia `0x3F959856`. A mod that
puts another model on a lead (for example "Body: theirs" in a character editor) gets that model's own list, which is
empty until something was bought with that model. With ExtendedShops' own [Play as](Features#play-as) a lead keeps their model
and their list; `played_character` (1.3) tells who they play as.

### A style (`ES_StyleInfo`)

| Field | Meaning |
| --- | --- |
| `size` | Set by you: `sizeof(ES_StyleInfo)`. |
| `kit` | The kit hash. The game's kit and inventory natives take it, and it is the style's item key in the shops and in the save. |
| `kind` | One of the kinds below. |
| `page` | The style page within the kind, below. |
| `flags` | What else is true of the style, below. |
| `same_as` | Another kit, see the flags; 0 = none. |
| `name` | The name the shops show, UTF-8, at most 95 bytes: `Wavy Lob`, `Curly Goatee 3`, `White Panels`, `ExtendedShops Logo`. |
| `kind_name` | The kind as a word, UTF-8: `NPC Hairstyle`, `NPC Hair Color`, `NPC Beard`, `NPC Moustache`, `NPC Beard Color`, `NPC Brows`, `NPC Lashes`, `NPC Makeup`, `NPC Nails`, `NPC Face Tattoo`, `NPC Tattoo`, `NPC Grillz`, `NPC Piercing`. |

**Kinds** (`enum ES_Kind`):

| Value | Name | What |
| --- | --- | --- |
| 0 | `ES_KIND_HAIR` | Hairstyles (page 0) and hair colours (page 1) |
| 1 | `ES_KIND_FACIAL_HAIR` | Beards, moustaches and their colours |
| 2 | `ES_KIND_BROWS` | Brows, brow colours, lashes |
| 3 | `ES_KIND_MAKEUP` | Make-up layers |
| 4 | `ES_KIND_NAILS` | Fingernails and toenails |
| 5 | `ES_KIND_TATTOO` | Tattoos, face and body |
| 6 | `ES_KIND_GRILLZ` | Grillz |
| 7 | `ES_KIND_PIERCING` | Piercings |

**Pages**: 0 hairstyles, 1 hair colours, 3 beards, 4 beard colours, 5 moustaches, 6 moustache colours, 7 brows,
8 brow colours, 9 lashes, 10 brow extras, 11-17 make-up layers (11 face, 12 eyes, 13 lips, 14 cheeks, 15 brows, 16 lashes,
17 other), 18 nails, 19 nail extras, 20 face tattoos, 21-23 head tattoos by part, 24 tattoos below the head, 45 grillz;
piercings are page 0.

**Flags**:

| Flag | Meaning |
| --- | --- |
| `ES_STYLE_IN_SHOPS` | The shops list it. |
| `ES_STYLE_COPY` | It looks the same as `same_as`, which the shops list instead. A copy a player bought or kept counts as that style. |
| `ES_STYLE_VARIANT` | A hairstyle with variants on one shop tile; `same_as` is the tile's kit (for a copy, `same_as` stays the original). |
| `ES_STYLE_MOD_MADE` | A kit ExtendedShops makes itself (the grill colours). It exists only while ExtendedShops runs: a mod that saves it should save it by kit and expect it to be missing without ExtendedShops. |

**Names** say what a style is and often who wears it; styles with the same name get a number. Hairstyles of one 3D model
share a name; a variant adds `· Variant N`. Names are English in every language of the menu (only the word "Variant"
follows the player's language and the ini) and can change with a new version: save the kit, never the name.

### A piece of NPC clothing (`ES_GarmentInfo`, 1.3)

| Field | Meaning |
| --- | --- |
| `size` | Set by you: `sizeof(ES_GarmentInfo)`. |
| `kit` | The kit hash, also the item key in the shops and in the save. |
| `body` | The lead whose body it is made for: `ES_BODY_FEMALE` (Lucia) or `ES_BODY_MALE` (Jason). |
| `flags` | `ES_GARMENT_IN_SHOPS`: a clothing rack can list it. Without it another piece shows its look, or the game cannot draw it. |
| `game_item` | The game's own garment it is sold and filed like (a shirt for a shirt). |
| `name` | The name the shops show, UTF-8: `Office Loafers`. |

### Examples

**Every style into a file**, for a lookup table of your own:

```cpp
const ES_Api* api = es_api_get();
if (api && api->is_ready()) {
    for (uint32_t i = 0, n = api->style_count(); i < n; ++i) {
        ES_StyleInfo info = {};
        info.size = sizeof info;
        if (api->style_at(i, &info))
            fprintf(out, "%08X\t%s\t%s\n", info.kit, info.kind_name, info.name);
    }
}
```

**The styles Jason bought:**

```cpp
std::vector<uint32_t> kits(api->bought_styles(0x1545B75Du, nullptr, 0));
kits.resize(api->bought_styles(0x1545B75Du, kits.data(), (uint32_t)kits.size()));
```

**Leave the bought styles on** when your mod applies a look (API 1.1):

```cpp
static uint32_t seen = ~0u;
static std::vector<uint32_t> active;
if (api->change_count() != seen) {   // read the list again only when it changed
    seen = api->change_count();
    active.resize(api->active_styles(model, nullptr, 0));
    active.resize(api->active_styles(model, active.data(), (uint32_t)active.size()));
}
for (uint32_t kit : pieces_of_my_look) {
    bool taken = false;
    for (uint32_t bought : active)
        taken = taken || api->same_slot(kit, bought);
    if (taken && !player_chose_this_slot_in_my_menu(kit))
        continue; // the player bought a style for this slot in ExtendedShops: keep it
    apply(kit);
}
// and never take a kit of `active` out of your look
```

**A version you need** (a function that came after 1.0): compare `api->version_minor` and check that `api->size`
reaches past that function before you call it.

### Working together with ExtendedShops

How ExtendedShops treats styles, and what a mod that dresses the player (a look editor, a character swap, an outfit
saver) should do so that both mods work side by side.

**How ExtendedShops treats its styles**

- A style belongs to the player only when it was **bought in a shop**. ExtendedShops books it into the character's
  inventory the way the game books its own items, so the save keeps it, and remembers it per player model.
- ExtendedShops puts the bought styles on only at its own events: a loaded save, a character switch, a purchase, its
  own dressing and one check a moment after it. Nothing checks on a timer whether they are still on.
- When another mod's look drops a bought style and leaves its slot **empty**, ExtendedShops puts the style back
  (into that look before the game applies it, or right after).
- When another mod's look puts **its own piece into the slot** of a bought style, that slot is the other mod's from
  then on, also after loads and restarts. The style stays owned, `style_state` says `ES_STATE_OTHER_MODS_SLOT` and
  it leaves `active_styles`. The slot comes back to ExtendedShops when the player buys or puts on a style for it in a
  shop.
- A kit of ExtendedShops that **another mod puts on by itself** (not bought) is not the player's to ExtendedShops: it
  is never in `bought_styles` and ExtendedShops does not put it on again after a load. ExtendedShops does not take it
  off either, but NPC kits load late after a game start and the game does not put NPC tattoos back after a load, so
  such a piece usually only comes back when your mod applies its look again. NPC make-up and nails that sit in the
  inventory without being worn and were not bought are used up once after the game start.

**What your mod should do**

1. Ask `es_api_get()` when you need it. If it returns `NULL`, ExtendedShops is not loaded and your mod works without
   it.
2. Before **every** look you apply, know the bought styles: `active_styles(model)`. Read it again when
   `change_count()` changed; no polling needed.
3. **Never take a kit of `active_styles` off**, and never leave it out of a look you build.
4. **Never put a piece of your own into a slot that holds one of them** (`same_slot(your_piece, bought) == 1`).
   Leave the bought style there.
5. **Only when the player picks something for that very slot in your mod's menu** may your piece replace the bought
   style, and only then may the slot be emptied. Call `release_slot(model, kit)` right then, for a replacement and
   for a removal: ExtendedShops takes the bought style off and leaves the slot to your mod (without the call it would
   see a replacement only when your look is applied, and an emptied slot not at all: it puts the style back). A piece
   your mod only remembered, rolled or carried over from another character is not such a pick.
6. Save the game's kit, never the hash you read off the player: pass it through `original_kit` first (1.2).
   Leave styles that were not bought out of the looks your mod saves, or save them by kit and expect them to be
   missing when ExtendedShops is not there (`ES_STYLE_MOD_MADE`).
7. Do not book ExtendedShops' kits into the inventory yourself. Buying is the shops' job.
8. Wait with your own dressing while `is_shop_open()` says 1: the shop shows its previews on the player.
9. Do not save the player's look while `look_state` says `ES_LOOK_RANDOM` (1.3): it goes when the Random Look ends.
10. Treat a piece of NPC clothing (`find_garment`) like a garment of the game: leave it on unless the player picks
    something else.

### Versions of the API

- The table starts with `magic`, `version_major`, `version_minor` and `size`. A new function or field only ever comes
  at the end, with a higher minor version. Nothing of 1.0 is ever changed or removed.
- Another major version would be another table; `es_api_get()` gives `NULL` for a major it does not know, so an old
  mod never calls into a layout it was not built for.

| API | ExtendedShops | What came |
| --- | --- | --- |
| 1.0 | 1.3.0 | `mod_version`, `is_ready`, `style_count`, `style_at`, `find_style`, `bought_styles`, `is_shop_open` |
| 1.1 | 1.3.0 | `active_styles`, `style_state`, `same_slot`, `change_count`, `release_slot` |
| 1.2 | 1.3.0 | `original_kit` |
| 1.3 | 1.3.0 | `garment_count`, `garment_at`, `find_garment`, `bought_garments`, `look_state`, `played_character` |

### Questions

- **My mod loads before ExtendedShops; the table is `NULL`.** Ask again later; see "How your mod finds ExtendedShops".
- **`find_style` says 0 for a kit an NPC wears.** Then the game sells it in a shop of its own (a game item, not an NPC
  style), or it is clothing: ask `find_garment` (1.3). Or the kit is one ExtendedShops fitted to the body: ask `original_kit` first.
- **Can my mod buy or put on styles through the API?** No. It can only give a bought style's slot to your mod
  (`release_slot`). To dress the player use the game's
  own natives with the kit; ExtendedShops sees it like any other look change.
- **Can a Luau script of VISE use it?** Not directly: it needs a native plugin that reads the table.
- **Can I see the shops' pictures of a style?** Not through the API; the shops draw them from the game at runtime.
- **Something is missing.** Open an issue on GitHub with what your mod needs; new functions come at the end of the
  table without breaking anything.

