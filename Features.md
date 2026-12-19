<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Funktionen) · [Overview](Home)

<a name="features"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-features.jpg" alt="Features" width="100%">

### In the shops

Walk into a shop, sit down and browse. Everything you buy is inside the normal shop menus, and new tabs and tiles look
like the game's own.

| Shop | What's new |
|---|---|
| **Barber / hair salon** | Every hairstyle, beard, colour and make-up of the game, the NPC hairstyles by length and style (Short ... Mohawk) and a **Variants** tab, NPC hair colours by colour family, NPC make-up, NPC beards and moustaches and their colours, a **Jason** or **Lucia** tab for the other character's styles, **Remove Mod Styles** in the main list |
| **Tattoo studio** | Every tattoo, piercing and grillz, an NPC tab for every tattoo zone and for piercings, the gang face tattoos under Head & Neck, NPC grillz, the other character's tattoos, **Remove Mod Tattoos / Piercings / Grillz** beside Grillz |
| **Nail salon** | Every nail style, plus **Fingernails** and **Toenails** tabs with the NPC nails |

- **Whole shop lists:** every branch offers everything any shop of its kind sells. Or, if you prefer, shops with their
  own range like in the original game (`all_styles_everywhere=0`): each sells its own fixed part of the new styles, and
  another branch of the same shop has others
- **Locked styles open:** styles that need a magazine, a story chapter, an edition or a pack can be bought right away
- **Both characters' styles:** Jason's styles in Lucia's shops and the other way round, with the menu tabs only the
  other character's shop has (Lucia gets Facial Hair and Shaves, Jason gets Makeup) and an extra **Jason** / **Lucia**
  tab per row, so the other character's styles don't get mixed into your own lists
- **Bought like the game's own:** a purchase needs your confirm press, the tile gets the game's own tick, and the style
  is booked into the inventory and the save. NPC styles cost what the game's own style they are based on costs (or
  nothing, if you prefer)
- **Your look stays:** bought styles are kept in the save like the game's own items, and the mod puts them back on after a
  save is loaded and after a character switch
- **The right camera and look:** NPC styles get the camera and pose of the game's styles of their kind. For an NPC
  tattoo you can pick another camera with <kbd>Page Up</kbd> / <kbd>Page Down</kbd> (D-pad up / down on a controller),
  and the mod remembers your choice. In the Head & Neck previews <kbd>T</kbd> (<kbd>L3</kbd>) ties the hair back so
  face, neck and ears can be seen
- **Hairstyle variants on one tile:** hairstyles that share a 3D model sit on one tile; D-pad up / down switches
  between the variants

### NPC styles

- **5,171 NPC styles as shop items:** hairstyles, beards and moustaches, hair and beard colours, make-up, tattoos,
  piercings, nails and grillz that the game only puts on NPCs, each next to the shop items of the same kind
- **NPC tabs for each kind:** the barber's NPC hairstyles are in **Short**, **Medium**, **Long**, **Braids**,
  **Buns**, **Ponytails**, **Dreads**, **Afro** and **Mohawk**, NPC beards and moustaches (and their colours) have a
  tab each, NPC hair colours one per colour family (**Blonde**, **Bleach Blonde**, **Platinum**, **Brown**, **Black**,
  **Red & Fantasy**, **Other Colors**), NPC make-up one tab per kind, one of each kind worn at once (**Lipstick**, **Eyeshadow**, **Eyeliner**, **Blush**,
  **Brows**, **Lashes**, **Other Makeup**; Brows and Lashes also hold the brows and lashes of all NPCs). The nail salon has **Fingernails** and **Toenails**, both worn at once, the tattoo
  studio **Piercing Sets**, **Earrings**, **Nose Piercings**, **Lip Piercings**, **Brow Piercings** and **Other Piercings**, and every tattoo zone an
  **NPCs** tab. Facial Hair Color and Grillz, lists without tabs in the game, get one tab for the game's
  own items and one for the NPC styles
- **Grillz in more colours:** every grill design of the game (Panels, Bejeweled, Window Frame, Canine Panels, Gem
  Bejeweled, for Jason and Lucia) in White, Gunmetal, Orange, Pink, Cyan, Lime, Red and Beige, 80 grillz in the
  tattoo studio's NPC grillz tab
- **Variants tab:** NPC hairstyles that use the 3D model of a hairstyle the game sells are in a **Variants** tab
  behind the hair kind tabs, so those show the hairstyles only the mod brings
- **Gang face tattoos:** the NPC face tattoos in the tattoo studio under Head & Neck
- **Names, logo and badge:** NPC styles get readable names ("NPC Hairstyle 12"), the ExtendedShops logo on their tile
  instead of an empty picture, and the mod's name where the game shows a pack name, so you can always tell them from
  the game's own. NPC piercings, which the game leaves without a metal (the studio shows them black), are silver like
  most piercings the studios sell
- **Loaded when needed:** the game only has an NPC style while an NPC outfit with it is loaded. As soon as a style is
  shown in a shop or worn, the mod loads one outfit of an NPC model that brings it (no NPC is spawned)

<details>
<summary><b>In numbers</b></summary>

| | |
|---|---:|
| **NPC styles as new shop items** | **5,171** |
| &nbsp;&nbsp;Tattoos (the gang face tattoos included) | 1,759 |
| &nbsp;&nbsp;Hairstyles | 1,290 |
| &nbsp;&nbsp;Beard colours | 907 |
| &nbsp;&nbsp;Hair colours | 376 |
| &nbsp;&nbsp;Piercings | 301 |
| &nbsp;&nbsp;Make-up | 219 |
| &nbsp;&nbsp;Nails | 201 |
| &nbsp;&nbsp;Beards and moustaches | 100 |
| &nbsp;&nbsp;Grillz | 18 |
| **Game styles added to shops that did not sell them** (other character's styles, styles no shop sells) | **1,337** |
| **New in the shops, in all** | **about 6,500** |

Plus every magazine, chapter, edition and pack style unlocked, and the brows and lashes of all NPCs (371 brows, 37 lashes;
`npc_brows=0` leaves them out).
Hairstyles that share a 3D model sit on one tile in the shop, so the hairstyle tabs show fewer tiles than styles.

**How new are the NPC styles?** We compared 4,768 of them with the game's own styles
([style check](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md); the hairstyles added since are not in it yet): **849 are unique**, with a
3D model or textures no style of the game has, and **383 are variants** that use the model of a style the game sells
in another colour, pattern or material. For the other 3,536, mostly tattoos, make-up and colours, the game files
can't tell, because their look goes by the kit's name. The full lists are in [`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles).

</details>

### Fitted to your body

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/shots/feat-same-hair.jpg" alt="Jason and Lucia in the same NPC hairstyle" width="100%"><br>
  <sub>Jason and Lucia in the same NPC hairstyle, each fitted to their own body</sub>
</p>

- **Each body its own copy:** a style fitted to the other body becomes a model of its own. Jason, Lucia and NPCs can
  wear the same hairstyle, beard, brows or lashes at the same time, and each shows the version made for their body.
  With "Styles other than clothes: All in advance", an update that brings new copies fits them once more in the background
- **Fit NPC styles:** many NPC hairstyles, beards, piercings and grillz are made for one head only and would float or
  sit in the wrong place on the other character. The mod reshapes them from your own game files to Jason's and
  Lucia's heads. Clothes are not part of this: when you play as another character, your clothes are fitted to that
  body by themselves
- **Two settings:** mod menu > Fit NPC styles has a switch **Fit NPC styles** (on or off) and one choice, **Styles
  other than clothes**: On demand or All in advance. Everything else (which kinds, faces from other mods, the game's
  own model for your body, the game folder) the mod takes care of by itself. **Fit all again** (with All in advance)
  and **Delete fitted files** are the only buttons
- **On demand (recommended, default):** a style your character wears and the style you look at in a shop are fitted
  then, in a few seconds. The shop tile says "Being fitted to Jason" (or Lucia) and shows the fitted style by itself
  once it is ready
- **All in advance:** every style is fitted once, in the background at low priority; it picks up where it stopped
  after a restart and runs once more after an update that improves the fitting. While you are in a shop the fitting
  waits, so the shop runs smoothly; it goes on when you leave
- **Faces from other mods:** when another mod gives Jason or Lucia another face, the styles are fitted to that face
  too, by themselves: on demand the styles worn or looked at, with All in advance all of them
- **Fitting before you play:** on a slower PC fitting every style can take a long while and costs the game frames.
  The Setup's last page has "Fit NPC styles" with the same two settings; with All in advance it can fit every style
  there (optional). Later, `ExtendedShops Converter.exe` in `plugins\ExtendedShops\converter\`
  (or a double click on `esconvert.exe` there) opens the same page. It shows the progress and the time left. You can
  close it at any time, and if you start the game during the fitting, the game takes it over where it stopped. The
  game folder comes from the mod (it notes it in `game_folder.txt` when the game runs), from `[Convert] game_folder=`
  or the usual install places; "Game folder" on the page picks it by hand. Faces another mod gave Jason or Lucia
  are listed below the runner once the game has seen them and are fitted with it
- **Report a wrong style:** a style that still looks wrong can be reported in the shop (<kbd>R3</kbd> + D-pad down,
  or <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd>); it is fitted again with more care
- **After a crash:** if the game crashed while it was loading a converted style, the next start switches converted
  styles off for this version of the mod and says so in the small window. Switch them on again in the mod window
  under Fit NPC styles, "Use fitted styles again" (shown only then); the next mod version also switches them on
  again. A crash anywhere else leaves them on, and the window says where it happened

### Random look

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/random-panel.jpg" alt="The random look panel" width="100%">

- **A new look at the press of a button,** from every style in the game, free. Your own look is saved first and comes
  back when you leave the mode
- **Open it** with <kbd>R3</kbd> + D-pad up, <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> or from the mod's
  menu. <kbd>B</kbd> / <kbd>Esc</kbd> ends it
- **Move** with the D-pad or the arrow keys, change a value with left / right, confirm with <kbd>A</kbd> /
  <kbd>Enter</kbd>. <kbd>R3</kbd> + D-pad down or <kbd>H</kbd> hides the panel for screenshots
- **The hold button stays the game's:** <kbd>R3</kbd> (or whichever hold button you set) only belongs to the mod
  together with a D-pad button of a combo, so Focus mode (<kbd>L3</kbd> + <kbd>R3</kbd>) works as usual (fixed in
  1.1.0)

<details>
<summary><b>Every row of the panel</b></summary>

| Row | What it does |
|---|---|
| **Randomize** | A new look. With **Loop** set (every 3 to 30 seconds) it starts and stops the loop instead |
| **Previous look**, **Save this look** | Go one look back, or keep the look you like |
| **Randomizes** | What a new look changes: Everything, Hair, Hair color, Beard, Beard color, Makeup, Tattoos, Piercings, Grillz or Brows |
| **Underwear** | Shows the look in underwear: a studio set or a set of your own |
| **Camera** | Free (the game's camera) or a fixed view for screenshots: Auto, Face, Upper body, Full body, Back, Left side, Right side |
| **Only ES styles** | Only the styles ExtendedShops brings, none of the game's own |
| **Style** | **Random** (the default: every new look takes another preset) or one of 15 style presets: Clean, Natural, Balanced, Glam, Bold, Inked, Punk, Wild, Gang, 80s, Hip-hop, Rockabilly, Raver, Biker, Max ink. Opened, it shows what the preset sets, and you can change each: Tattoos, Face tattoos, Piercings, Brows (how often a look gets other brows instead of the character's own), Makeup (how often a look gets make-up) with a chance for each make-up kind of the barber (Lipstick, Eyeshadow, Eyeliner, Blush, Brow makeup, Lashes, Other makeup; one of each at most, so they combine), Grillz, Hair length (Any, Short, Medium, Long) and Dreads (Allowed, None, Only dreads) |
| **Categories** | Which kinds "Everything" changes: hair, beard, make-up, every tattoo zone, piercings, grillz. <kbd>X</kbd> / <kbd>Delete</kbd> on a category takes it off right now |
| **More** | Better randomness (a style just worn sits out the next 10 to 20 looks) and saving the bikini you wear as a set |

</details>

### Removing the mod's styles again

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-remove.jpg" alt="The Remove styles page of the mod's menu takes the mod's styles off without a shop" width="100%"><br>
  <sub>The Remove styles page of the mod's menu takes the mod's styles off without a shop</sub>
</p>

The quickest way is the mod's menu: **Remove styles** takes off all styles of the mod, or one kind, right away and without a
shop. The shops also get entries of the mod's own with tiles that take styles off (`remove_entry=0` switches them off from
the next game start):

| Shop | Entry | Takes off |
|---|---|---|
| Barber / hair salon | **Remove Mod Styles**, in the main list | one kind per tile: **Remove Mod Hairstyles**, **Remove Mod Beards**, **Remove Mod Make-up** (make-up and brows) |
| Tattoo studio | **Remove Mod Tattoos**, **Remove Mod Piercings**, **Remove Mod Grillz**, beside Grillz | one kind each; tattoos and piercings have a second tile that takes off **all** of them, the game's own too |

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/remove-makeup.jpg" alt="Remove Mod Make-up at the barber" width="100%"><br>
  <sub>Remove Mod Make-up at the barber</sub>
</p>
| Nail salon | **Remove Mod Nails**, a tab | nails |

Highlight the tile to preview yourself without those styles, buy it (free) to take them off.

The game's own **Remove Makeup** at the barber works per make-up tab: it shows in a tab (Lipstick, Eyeshadow, ...)
only while you wear a make-up of that tab, and it removes only that one. Afterwards the tile shows you without it
until you move on.

<details>
<summary><b>What exactly comes off</b></summary>

NPC styles leave the mod's list for this character; the other character's styles stay in your inventory but are taken
off (the game never deletes a style it sold you). NPC styles your character wears without the mod knowing them (from
an older save, for example) come off too. Real shop items of your own character are only taken off by the second tile
in the tattoo studio (**Remove All Tattoos**, **Remove All Piercings**); they stay yours.

</details>
