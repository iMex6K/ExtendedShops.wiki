<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Andere-Mods) · [Overview](Home)

<a name="other-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.jpg" alt="Other mods" width="100%">

- **Character editors and trainers** (for example the Modmee Character Editor): work side by side. As soon as another
  mod dresses the player, ExtendedShops notices it, stops putting its own styles back on for the rest of the session
  instead of fighting it, and shows a short message. It notices it in two ways: the other mod uses the game's dressing
  natives, or a bought NPC style is taken off again three times within a minute after ExtendedShops put it back on.
  Set `other_look_mods=0` if you want ExtendedShops to keep re-dressing.
- **Other look mods** that only add things and never take off one of your NPC styles are not noticed, and they don't
  get in each other's way either.
- **Other mods that hook the game's text lookup** (and other hooks other mods placed) are chained, not replaced.
- **vise-menu** is optional: with VISE 0.5.0 the mod's menu opens from the pause menu.
