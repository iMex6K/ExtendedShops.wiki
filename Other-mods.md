<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Andere-Mods) · [Overview](Home)

<a name="other-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.jpg?v=5" alt="Other mods" width="100%">

Most mods work together with ExtendedShops without further settings. The first part applies to every mod, the pages
below to the mods we know more about. Mods with known conflicts are also listed in the setup's overview and on the menu
page **Help**.

### Mods with their own page

| Mod | Works together | What to know |
|---|---|---|
| **[Protagonist Swap](Protagonist-Swap)** | Yes, with two settings | Play as is disabled |
| **[Modmee](Modmee)** | Partly | Can remove bought styles, Play as is disabled |
| **[Kerosene](Kerosene)** | At your own risk, it uses another mod loader | Body Shape has little or no effect while you play as another character |
| **[Wardrobe Studio](Wardrobe-Studio)** | Yes | NPC clothing is disabled |

### How ExtendedShops treats every other mod

- **Looks from other mods:** ExtendedShops does not overwrite a look that another mod gives your character. It only
  puts its styles on after you load a save, after a character switch and when you buy a style.
  - If the other mod's look has no style of a kind, your bought style of that kind stays on.
  - If the other mod's look has its own style of that kind, it replaces yours, also after loading a save.
  - You still own the replaced style. To wear it again, put it on in a shop.
- **Body sliders of other mods:** they work as usual while Jason and Lucia have their own body. If you use [Play as](Features#play-as),
  ExtendedShops keeps the body of the character you chose, so the sliders have little or no effect. This is intended.
- **Mods that change the same game functions**, such as the text lookup: ExtendedShops calls their changes as well.
- **Other mod loaders:** ExtendedShops is only tested with VISE. You use other loaders at your own risk.
- **vise-menu** is optional. Its <kbd>F4</kbd> menu has an entry that opens the mod's menu.
