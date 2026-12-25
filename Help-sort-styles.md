<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Styles-sortieren-helfen) · [Overview](Home)

<a name="help-sorting"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-sorting.jpg?v=5" alt="Help sort the styles" width="100%">

The mod sorts more than 6,400 NPC styles into the shop tabs, based on the game's data. Some of them are in the wrong
tab, for example a medium hairstyle in the Short tab, and some look exactly like another style. You can correct both
in the game. If you send in your sorting, it can become the default for all players. Nothing is bought while you sort,
and your own look is restored when you stop.

### Start

1. Open the mod's menu (pause menu → **ExtendedShops**, or vise-menu).
2. Go to the page **Styles** in the page bar on the left (D-pad / arrow keys left, then down).
3. Pick a tool and press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>. The menu closes, the camera turns to your
   character's face and the tool's panel opens. Your character then wears one style after the other.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-styles.jpg?v=2" alt="The page Styles of the mod's menu, with the two tools on the right" width="100%"><br>
  <sub>The page Styles of the mod's menu, with the two tools on the right</sub>
</p>

The bottom of the panel shows the buttons for the controller or keyboard you use.

### Sort styles into the right tabs

The panel is called **Sort styles**. It shows one tab of one list at a time: the list on top (for example
*Hairstyles*), the tab open now in capitals (for example *SHORT*), then the style your character wears ("Style 3 of
120") and every tab of the list. The cursor starts on the tab the style is in now (`filed here`).

1. Look at the style. Turn the camera with <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Del</kbd> (front, left, back, right),
   for example to see a ponytail or a bun.
2. If the tab is correct, press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>. The next style is shown.
3. If the tab is wrong, choose the correct one with up / down and press <kbd>A</kbd> / <kbd>✕</kbd> /
   <kbd>Enter</kbd>. The line under the list describes which styles belong in the chosen tab. The style is moved and
   the next one is shown.
4. When a tab is done, open the next one with <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> /
   <kbd>PgUp</kbd> <kbd>PgDn</kbd>. After the last tab of a list, the next list opens.
5. Stop with <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd>. The next time, the tool opens the same tab again.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/sort-styles.jpg?v=3" alt="The Sort styles panel with a hairstyle on the character" width="100%"><br>
  <sub>The Sort styles panel with a hairstyle on the character</sub>
</p>

Other buttons: left / right shows another style without moving anything; <kbd>Y</kbd> / <kbd>△</kbd> /
<kbd>Space</kbd> shows all styles of the tab one after the other (press again to pause). Moving a style back to the
tab marked `mod's own` undoes your change.

| List | Tabs and what belongs in them |
|---|---|
| **Hairstyles** | **Short**: above the ears · **Medium**: down to the chin or shoulders · **Long**: past the shoulders · **Braids**: cornrows, box braids, French braids, pigtails · **Buns**: tied up into a knot on the head (also half bun, top knot) · **Ponytails**: tied back into one tail · **Dreads**: dreadlocks · **Afro**: big round natural curls (also afro puffs) · **Mohawk**: a strip of hair in the middle, the sides shaved or short |
| **Hair colours** | **Blonde**: golden or yellow · **Brown**: light to dark · **Black** · **Platinum**: very light, silver-white · **Bleach Blonde**: bleached, light yellowish white · **Red & Fantasy**: red, ginger and unnatural colours (blue, pink, green ...) · **Other**: grey, mixed, two-tone |
| **Beards** | **Beard**: on chin and cheeks (also stubble, goatee) · **Moustache**: hair above the upper lip only |
| **Piercings** | **Set**: several piercings in one style · **Earring**: lobe or upper ear · **Nose** · **Lips**: in or around the lips · **Brows**: in the eyebrow · **Other**: none of these |
| **Moustache colours**, **Beard colours** | **Black**, **Brown**, **Blonde**, **Red** (also ginger), **Grey & White** (also silver), **Green**, **Blue**, **Other** (pink, purple, mixed). They all start in **Not sorted**: the game's data has no colour name for them |

How to decide:
- Sort by what you see on your character, not by the style's name.
- If a style fits two tabs, choose the tab in which a player would look for it first: long braids under **Braids**, a
  long ponytail under **Ponytails**.
- If you are not sure, leave the style in its tab and press <kbd>A</kbd>.

Your changes are saved immediately in `data\category_fixes.txt`. The shops show them **after a game restart**.

### Find styles that look the same

The panel is called **Find copies**. Some NPC styles have the same game data as another style. Most of them look the
same, a few do not. 447 hair and beard colours, hairstyles, piercings and nails that are proven copies have already
been removed from the mod. The remaining groups can only be checked by looking at them. The tool shows one group at a
time: **D** groups (styles with the same data), **H** groups (a hairstyle of the game and the NPC hairstyles made from
the same 3D model) and **U1** / **U2** (moustache and beard colours that no shop sells).

1. Switch through the styles of the group with left / right. <kbd>Y</kbd> / <kbd>△</kbd> / <kbd>Space</kbd> shows the
   styles of the group in a loop.
2. If all styles look the same, press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> (**Yes, the same**). If there is
   any difference, including the colour or a detail at the back, press <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Del</kbd>
   (**No, they differ**).
3. Up / down goes to the next or previous group.
4. Stop with <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd>. The next time, the tool continues with the same group.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/find-copies.jpg?v=3" alt="The Find copies panel with a group of hairstyles" width="100%"><br>
  <sub>The Find copies panel with a group of hairstyles</sub>
</p>

In **U1** and **U2** each row is one colour: mark every colour that looks different from the rest with <kbd>X</kbd> /
<kbd>□</kbd> / <kbd>Del</kbd> (**Outlier**, again to undo), then press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>
(**All others same**). <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>PgUp</kbd> <kbd>PgDn</kbd>
moves the style shown one place up or down, so that similar styles are next to each other.

Your answers are saved in `data\copy_check.txt`. If you marked a group as the same, the shops only list its first
style **from the next game start**. Styles of the game are never removed. The Styles page shows your progress ("12 of
485 groups checked").

### Send in your sorting

1. On the Styles page press **Export my sorting**. It writes both lists into one file,
   `plugins\ExtendedShops\reports\exports\ExtendedShops_sorting_<date>_<time>.txt`, and opens the folder with the file marked.
   The file holds only the styles' keys and names, your answers and the mod's version, nothing about you or your PC.
2. [Open a new issue on GitHub](https://github.com/iMex6K/ExtendedShops/issues/new) (a free GitHub account is needed),
   title it *Sorting export*, drag the file into the text box and submit. If a style looks broken, report it in a [bug
   report](Report-a-bug) instead.
3. After it has been checked, your sorting is added to the mod with an update. Styles you moved yourself stay in the
   tab you chose, also after updates.

The mod does not send the file itself. For all buttons and details of both tools, see [copy-check.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/copy-check.md).
