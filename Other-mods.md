<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Andere-Mods) · [Overview](Home)

<a name="other-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.jpg" alt="Other mods" width="100%">

- **Character editors and trainers**: work side by side. ExtendedShops
  puts its styles on only at fixed moments (loading a save, switching characters, buying one) and never checks on a
  timer whether they are still on. When another mod or the game changes your look afterwards, that look stays: the
  NPC styles it takes off simply stay off. When another mod puts a look on you (a wardrobe or inventory menu, for
  example to put on glasses), your bought styles stay on wherever its look leaves the spot empty. A spot another mod
  fills with something of its own belongs to that mod from then on, also after loading the save: ExtendedShops no
  longer puts its style there and keeps looking after all other spots. The style stays yours; put it on or buy it in a
  shop again and the spot is ExtendedShops' again.
- **Protagonist Swap** (play as another story character in place of Lucia or Jason): works with these settings in
  its F5 menu, under the character:
  - **Body: Lucia's own** (or Jason's own): their body in the character's look. With **Body: theirs** Protagonist Swap does not
    use the game's wardrobe, barber and shops at all, so nothing can be bought or previewed there.
  - **Wardrobe: On**. With Off, Protagonist Swap keeps its menu's outfit on and the shops' previews don't show.
  - After picking a character or changing Body, save once and load that save under **Load Game** (Continue loads the
    autosave). Only then do the wardrobe and the shops work for the new character.

  Bought styles go back on right after a character is picked and stay on through saving and loading. When the
  character has a face of their own, ExtendedShops asks once whether to fit its styles to that face (the **Faces**
  page of the mod's menu).
- **Modmee Character Editor**: support is expected and depends on Modmee's developer. Modmee keeps putting its own
  saved look back on, so a style bought while it dresses you can come off again. ExtendedShops offers the
  [mod API](Mod-API) for this; once Modmee reads the bought styles from it, they stay on.
- **Other look mods** that only add things and never take off one of your NPC styles are not noticed, and they don't
  get in each other's way either.
- **Other mods that hook the game's text lookup** (and other hooks other mods placed) are chained, not replaced.
- **vise-menu** is optional: with VISE 0.5.0 the mod's menu opens from the pause menu.
