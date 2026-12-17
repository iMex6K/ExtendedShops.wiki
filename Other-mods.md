<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Andere-Mods) · [Overview](Home)

<a name="other-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.jpg" alt="Other mods" width="100%">

- **Character editors and trainers** (for example the Modmee Character Editor): work side by side. ExtendedShops
  puts its styles on only at fixed moments (loading a save, switching characters, buying one) and never checks on a
  timer whether they are still on. When another mod or the game changes your look afterwards, that look stays: the
  NPC styles it takes off simply stay off. When another mod puts a look on you (a wardrobe or inventory menu, for
  example to put on glasses), your bought styles stay on wherever its look leaves the spot empty. When the other mod dresses you through the game's dressing natives, ExtendedShops also stops putting its
  styles on for the rest of the session and shows a short message. Set `other_look_mods=0` if you want ExtendedShops to
  keep dressing at those moments anyway.
- **Other look mods** that only add things and never take off one of your NPC styles are not noticed, and they don't
  get in each other's way either.
- **Other mods that hook the game's text lookup** (and other hooks other mods placed) are chained, not replaced.
- **vise-menu** is optional: with VISE 0.5.0 the mod's menu opens from the pause menu.
