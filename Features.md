<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Funktionen) · [Overview](Home)

<a name="features"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-features.jpg?v=7" alt="Features" width="100%">

### In the shops

The mod adds its styles and clothes to the shop menus of the game, as additional tabs and tiles.

| Shop | What's new |
|---|---|
| **Barber / hair salon** | Every hairstyle, beard, colour and make-up of the game, the NPC hairstyles by length and style (Short ... Mohawk) and a **Variants** tab, NPC hair colours by colour family, NPC make-up, NPC beards and moustaches and their colours, a **Jason** or **Lucia** tab for the other character's styles, **Remove Mod Styles** in the main list |
| **Tattoo studio** | Every tattoo, piercing and grillz, an NPC tab for every tattoo zone and for piercings, the gang face tattoos under Head & Neck, NPC grillz, the other character's tattoos, **Remove Mod Tattoos / Piercings / Grillz** beside Grillz |
| **Nail salon** | Every nail style, plus **Fingernails** and **Toenails** tabs with the NPC nails |
| **Clothing stores** | The clothes only NPCs wear, on the racks of their kind, in all their colours (see [NPC clothing](#npc-clothing)) |

- **Whole shop lists:** every branch sells everything that any shop of its kind sells. With `all_styles_everywhere=0`,
  each shop sells its own fixed part of the new styles instead, as in the original game. You can set this on the menu
  page **Shops** for all shops, for one kind of shop, for a category or for a single tab
- **Locked styles open:** styles that need a magazine, a story chapter, an edition or a pack can be bought from the
  start
- **Both characters' styles:** Lucia's shops also sell Jason's styles, and Jason's shops sell Lucia's. Tabs that only
  the other character's shop has are added: Lucia gets Facial Hair and Shaves, Jason gets Makeup. The other
  character's styles are in a separate tab, **Jason** or **Lucia**
- **Purchases:** you confirm a purchase as with the game's own styles. The tile then shows the game's tick, and the
  style is added to your inventory and your save. An NPC style costs as much as the game style it is based on. You can
  switch prices off
- **Saved with your game:** bought styles are saved like the game's own items. The mod puts them back on after you
  load a save and after a character switch
- **Camera:** previews of NPC styles use the same camera and pose as the game's styles of that kind. For NPC tattoos
  you can choose another camera with <kbd>Page Up</kbd> / <kbd>Page Down</kbd> (D-pad up / down on a controller). The
  mod saves your choice. In the Head & Neck previews, <kbd>T</kbd> (<kbd>L3</kbd>) ties the hair back so that the
  face, neck and ears are visible
- **Hairstyle variants on one tile:** hairstyles with the same 3D model share one tile. Press V (controller: View) to
  switch between the variants. If **Shop tiles** is set to One row, use D-pad up / down

### NPC styles

- **6,401 NPC styles as shop items:** hairstyles, beards and moustaches, hair and beard colours, make-up, tattoos,
  piercings, nails and grillz that the game only puts on NPCs, each next to the shop items of the same kind
- **Tabs:** NPC styles are sorted by kind:

  | Where | Tabs with NPC styles |
  |---|---|
  | Barber, hairstyles | **Short**, **Medium**, **Long**, **Braids**, **Buns**, **Ponytails**, **Dreads**, **Afro**, **Mohawk**, **Variants** |
  | Barber, hair colours | **Blonde**, **Bleach Blonde**, **Platinum**, **Brown**, **Black**, **Red & Fantasy**, **Other Colors** |
  | Barber, beards | One tab each for beards and moustaches, and for their colours |
  | Barber, make-up | **Lipstick**, **Eyeshadow**, **Eyeliner**, **Blush**, **Brows**, **Lashes**, **Other Makeup**. You can wear one of each at once. Brows and Lashes also hold the brows and lashes of all NPCs |
  | Nail salon | **Fingernails**, **Toenails**. You can wear both at once |
  | Tattoo studio, tattoos | **NPCs** in every zone |
  | Tattoo studio, piercings | **Piercing Sets**, **Earrings**, **Nose Piercings**, **Lip Piercings**, **Brow Piercings**, **Other Piercings** |
  | Tattoo studio, grillz | One tab for the game's own and one for the NPC grillz |

- **Grillz in more colours:** every grill design of the game (Panels, Bejeweled, Window Frame, Canine Panels, Gem
  Bejeweled, for Jason and Lucia) in White, Gunmetal, Orange, Pink, Cyan, Lime, Red and Beige, 80 grillz, and 32
  two-tone ones (gold with coloured stones, white with gold stones) in the tattoo studio's NPC grillz tab
- **Variants tab:** NPC hairstyles that use the 3D model of a hairstyle the game sells are in the **Variants** tab.
  The other tabs contain the hairstyles that no shop in the game sells
- **Gang face tattoos:** the NPC face tattoos in the tattoo studio under Head & Neck
- **Names, logo and badge:** every NPC style has a name, such as "Wavy Lob" or "Tourist Lipstick". Its tile shows the
  ExtendedShops logo, and the mod's name is shown where the game shows a pack name. NPC piercings have no metal in the
  game and would be black in the studio. The mod makes them silver
- **Loading:** the game can only show an NPC style while an NPC outfit that contains it is loaded. The mod loads this
  outfit when the style is shown in a shop or worn. No NPC is spawned

<details>
<summary><b>In numbers</b></summary>

| | |
|---|---:|
| **NPC styles as new shop items** | **6,401** |
| &nbsp;&nbsp;Tattoos (the gang face tattoos included) | 3,009 |
| &nbsp;&nbsp;Hairstyles | 1,290 |
| &nbsp;&nbsp;Beard colours | 907 |
| &nbsp;&nbsp;Hair colours | 376 |
| &nbsp;&nbsp;Piercings | 301 |
| &nbsp;&nbsp;Make-up | 219 |
| &nbsp;&nbsp;Nails | 181 |
| &nbsp;&nbsp;Beards and moustaches | 100 |
| &nbsp;&nbsp;Grillz | 18 |
| **Game styles added to shops that did not sell them** (other character's styles, styles no shop sells) | **1,337** |
| **New in the shops, in all** | **about 7,700** |

Plus every magazine, chapter, edition and pack style unlocked, and the brows and lashes of all NPCs (371 brows, 37
lashes; `npc_brows=0` leaves them out). Hairstyles with the same 3D model share one tile, so the hairstyle tabs show
fewer tiles than styles.

**Comparison with the game's own styles:** we compared 4,768 NPC styles with the styles of the game ([style
check](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md); hairstyles added later are not included). **849 are unique**: they have a 3D model or
textures that no style of the game has. **383 are variants**: they use the model of a style the game sells in another
colour, pattern or material. The other 3,536, mostly tattoos, make-up and colours, could not be compared, because the
game files do not show what they look like. The full lists are in [`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles).

</details>

### Fitted to your body

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/shots/feat-same-hair.jpg?v=3" alt="Jason and Lucia in the same NPC hairstyle" width="100%"><br>
  <sub>Jason and Lucia in the same NPC hairstyle, each fitted to their own body</sub>
</p>

Many NPC hairstyles, beards, piercings and grillz are made for the head of one NPC. On another head they float or are
in the wrong place. The mod reshapes them for Jason's and Lucia's heads and uses your own game files to do so. Jason,
Lucia and NPCs can wear the same style at the same time.

The menu page **Fit NPC styles** has one switch, **Fit NPC styles**, and one choice, **When to fit**:

| When to fit | What happens |
|---|---|
| **On demand** (default, recommended) | A style is fitted when you wear it or look at it in a shop. This takes a few seconds. The tile shows "Being fitted to Jason" (or Lucia) until the style is ready |
| **All in advance** | Every style is fitted once in the background. Fitting pauses while you are in a shop and continues after a game restart. It runs again after an update that improves the fitting |

- **Faces from other mods:** if another mod gives Jason or Lucia a new face, the styles are fitted to that face too
- **Clothes** are not affected by this setting. When you [play as](#play-as) another character, your clothes are
  always fitted to that body
- **Fit all again** (with All in advance) fits every style again. **Delete fitted files** deletes all fitted styles at
  the next game start, including those for other faces and bodies
- **If a style still does not fit,** report it in the shop with <kbd>R3</kbd> + D-pad down or
  <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd>. The mod then fits it again in four different ways and uses the
  best result

<details>
<summary><b>Fitting every style before you play</b></summary>

On a slower PC, fitting every style takes a long time and lowers the frame rate. You can fit the styles while the game
is closed: use **Fit NPC styles** on the last page of the setup. To open this page later, start `ExtendedShops
Converter.exe` or `esconvert.exe` in `plugins\ExtendedShops\converter\`.

- The page shows the progress and the time left. You can close it at any time. If you start the game before it has
  finished, fitting continues in the game.
- The game folder is read from `game_folder.txt` (written by the mod while the game runs), from `[Convert]
  game_folder=` or from the usual install locations. To choose another folder, press **Game folder**.
- Styles are also fitted to faces from other mods. These faces are listed below the runner after you have used them in
  the game once.

</details>

<details>
<summary><b>Fitted styles are off after a crash</b></summary>

If the game crashes while it loads a fitted style, fitted styles are switched off at the next start and the mod shows
a message. The same happens after two sessions in a row that did not end normally and for which the mod found no
cause. To switch fitted styles on again, press **Use fitted styles again** on the page **Fit NPC styles**. The button
is only shown while they are off. The next version of the mod also switches them on again. After any other crash they
stay on, and the message names the place of the crash.

</details>

### NPC clothing

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/npc-clothing.jpg?v=3" alt="NPC clothing on a T-shirt rack"><br><sub>NPC clothing on a T-shirt rack</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/npc-clothing-lucia.jpg?v=2" alt="NPC clothing on one of Lucia's racks, here as Jada Watts"><br><sub>NPC clothing on one of Lucia's racks, here as Jada Watts</sub></td>
  </tr>
</table>

- **Selection:** clothing stores sell over 27,800 pieces that only NPCs wear in the original game: 13,991 for Jason
  and 13,836 for Lucia. Every colour and print is counted, identical copies are not. The pieces are on the racks with
  the store's own clothes of the same kind. [Where to find NPC clothing](NPC-clothing-racks) lists every rack and its
  stores
- **Colours:** all colours of a piece share one tile. A color wheel in the corner of the tile means that more colours
  are available. Press <kbd>V</kbd> (controller: View) to switch between them. The line under the name shows the
  current colour
- **Wardrobe:** bought pieces are saved with your game and are available in the wardrobe and in changing rooms. In the
  wardrobe, each group has a shelf named "ExtendedShops" for them, for example Tops > Shirts > ExtendedShops
- **Stores:** by default every store sells all pieces for its racks. If you give the stores their own range on the
  menu page **Shops**, each store only sells pieces that match its style; uniforms and work clothes are then sold at
  thrift stores. To remove NPC clothing from all stores, switch **NPC clothing** off
- **Prices** are within the price range of the store's own pieces of the same kind and depend on the NPCs that wear
  the piece. Clothes of wealthy NPCs cost close to the highest price, work clothes and clothes of poor NPCs cost close
  to the lowest. Colours of the same piece can have different prices. If prices are off (preset Lite), NPC clothing is
  free
- **Taking it off:** put on another piece. **Remove all styles of the mod** in the mod's menu takes off all NPC
  clothing and replaces it with clothes of the game that you own. You keep the NPC pieces you bought
- **Wardrobe Studio:** NPC clothing is disabled while Wardrobe Studio is loaded. Pieces you already bought [can be
  lost from your save](Other-mods)
- **Display errors:** not every piece has been checked in the game. If a piece looks wrong, please [report
  it](Report-a-bug). Collect several pieces with their names in one report

### Play as

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/play-as.jpg?v=3" alt="The page Play as in the mod's menu: a list of the story characters" width="100%"><br>
  <sub>The page Play as in the mod's menu: a list of the story characters</sub>
</p>

You can play as one of more than 200 story characters. Male characters are available for Jason, female characters for
Lucia.

- **Choosing a character:** open the menu page **Play as** and select a character. To change back, select Jason or
  Lucia at the top of the list. **Search** filters the list by name. On a controller, choose the first letter with
  left / right
- **What changes:** face, skin, brows and lashes. If **Body shape and height** is on (default), the body changes as
  well and your clothes are fitted to it
- **What does not change:** clothes, hair, bought styles, weapons, money, save and voice. Your styles are fitted to
  the new face
- **Only characters you have met:** if this setting is on, the list only contains characters you have already met in
  the story. A message appears when a new character is available. It is on in the preset Immersive and off in the
  others
- Your choice is saved per save game, separately for Jason and Lucia
- **Other mods:** Play as is disabled while Protagonist Swap or Modmee is loaded. The page then shows which mod is the
  reason. It works beside [Kerosene](Kerosene), but Kerosene's body sliders then have little or no effect

### Random look

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/random-panel.jpg?v=3" alt="The random look panel" width="100%">

- **Function:** Random look gives your character a random combination of all styles in the game, free of charge. Your
  own look is saved first and restored when you leave the mode
- **Open:** press <kbd>R3</kbd> + D-pad up, <kbd>Ctrl</kbd> + <kbd>R</kbd> or use the mod's menu. <kbd>B</kbd> /
  <kbd>Esc</kbd> closes it
- **Controls:** select a row with the D-pad or the arrow keys, change its value with left / right and confirm with
  <kbd>A</kbd> / <kbd>Enter</kbd>. <kbd>R3</kbd> + D-pad down or <kbd>H</kbd> hides the panel for screenshots
- **Focus mode:** the mod only uses <kbd>R3</kbd> (or the hold button you set) together with a D-pad button. Focus
  mode (<kbd>L3</kbd> + <kbd>R3</kbd>) works as usual

<details>
<summary><b>Every row of the panel</b></summary>

| Row | What it does |
|---|---|
| **Randomize** | A new look. With **Loop** set (every 3 to 30 seconds) it starts and stops the loop instead |
| **Previous look**, **Save this look** | Returns to the previous look, or saves the current look |
| **Randomizes** | What a new look changes: Everything, Hair, Hair color, Beard, Beard color, Makeup, Tattoos, Piercings, Grillz or Brows |
| **Underwear** | Shows the look in underwear: a studio set or a set of your own |
| **Camera** | Free (the game's camera) or a fixed view for screenshots: Auto, Face, Upper body, Full body, Back, Left side, Right side |
| **Only ES styles** | Uses only the styles that ExtendedShops adds |
| **Style** | **Random** (the default: every new look takes another preset) or one of 15 style presets: Clean, Natural, Balanced, Glam, Bold, Inked, Punk, Wild, Gang, 80s, Hip-hop, Rockabilly, Raver, Biker, Max ink. Opened, it shows what the preset sets, and you can change each: Tattoos, Face tattoos, Piercings, Brows (how often a look gets other brows instead of the character's own), Makeup (how often a look gets make-up) with a chance for each make-up kind of the barber (Lipstick, Eyeshadow, Eyeliner, Blush, Brow makeup, Lashes, Other makeup; one of each at most, so they combine), Grillz, Hair length (Any, Short, Medium, Long; kept separately for men and women; with Any, men mostly get short or medium hair and seldom long), Women's hair (only while you play a man, off by default: On also gives men the NPC hairstyles made for women) and Dreads (Allowed, None, Only dreads) |
| **Categories** | Which kinds "Everything" changes: hair, beard, make-up, every tattoo zone, piercings, grillz. <kbd>X</kbd> / <kbd>Delete</kbd> on a category takes it off immediately |
| **More** | **Better randomness**: a style is not used again for the next 10 to 20 looks. You can also save the bikini you wear as a set |

</details>

### Removing the mod's styles again

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-styles.jpg?v=2" alt="The page Styles of the mod's menu: take the mod's styles off, sort them, start the random look" width="100%"><br>
  <sub>The page Styles of the mod's menu: take the mod's styles off, sort them, start the random look</sub>
</p>

On the menu page **Styles** you can take off all styles of the mod, or all styles of one kind, without visiting a
shop. The shops also have entries for this. `remove_entry=0` removes these entries from the next game start:

| Shop | Entry | Takes off |
|---|---|---|
| Barber / hair salon | **Remove Mod Styles**, in the main list | one kind per tile: **Remove Mod Hairstyles**, **Remove Mod Beards**, **Remove Mod Make-up** (make-up and brows) |
| Tattoo studio | **Remove Mod Tattoos**, **Remove Mod Piercings**, **Remove Mod Grillz**, beside Grillz | one kind each; tattoos and piercings have a second tile that takes off **all** of them, the game's own too |
| Nail salon | **Remove Mod Nails**, a tab | nails |

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/remove-makeup.jpg?v=2" alt="Remove Mod Make-up at the barber" width="100%"><br>
  <sub>Remove Mod Make-up at the barber</sub>
</p>

Highlight a tile to preview your character without these styles. Buy it (free) to take them off.

The game's own **Remove Makeup** at the barber applies to one make-up tab at a time. It is shown in a tab (Lipstick,
Eyeshadow, ...) while you wear a make-up of that tab, and it removes only this make-up.

<details>
<summary><b>What exactly comes off</b></summary>

NPC styles are taken off and removed from the mod's list for this character. This includes NPC styles the mod has no
record of, for example from an older save. The other character's styles are taken off but stay in your inventory. The
game's own styles for your character are only taken off by the second tile in the tattoo studio (**Remove All
Tattoos**, **Remove All Piercings**). You keep them.

</details>
