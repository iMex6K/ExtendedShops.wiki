<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Styles-sortieren-helfen) · [Overview](Home)

<a name="help-sorting"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-sorting.jpg" alt="Help sort the styles" width="100%">

The mod files thousands of NPC styles into the shop tabs by itself, from the game's data. Some land in the wrong tab
(a medium hairstyle among the short ones, an earring among the nose piercings), and some look exactly like another
style. You can fix both in game in a few minutes, and when you send in your sorting, it becomes the default for every
player. Nothing is bought, and your own look comes back when you stop.

### Start

1. Open the mod's menu (pause menu → **ExtendedShops**, or vise-menu).
2. Go to the page **Sort & check** with <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>Q</kbd> <kbd>E</kbd>.
3. Pick a tool and press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>. The menu closes, the camera turns to your
   character's face and the tool's panel opens. Every style is put on your character in turn.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-sort-check.jpg" alt="The Sort & check page of the mod's menu" width="100%"><br>
  <sub>The Sort & check page of the mod's menu</sub>
</p>

The panel always lists its buttons at the bottom, for the controller or keyboard you use.

### Sort styles into the right tabs

The panel is called **Sort styles**. It shows one tab of one list at a time: the list on top (for example
*Hairstyles*), the tab open now in capitals (for example *SHORT*), then the style your character wears ("Style 3 of
120") and every tab of the list. The cursor starts on the tab the style is in now (`filed here`).

1. Look at the style. Turn the camera with <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Del</kbd> (front, left, back, right),
   for example to see a ponytail or a bun.
2. Is it in the right tab? Press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>: the next style goes on.
3. Wrong tab? Pick the right one with up / down, then <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>. The line under
   the list says in plain words what belongs in the tab you picked. The style is moved and the next one goes on.
4. When a tab is done, open the next one with <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> /
   <kbd>PgUp</kbd> <kbd>PgDn</kbd>. After the last tab of a list comes the next list.
5. Stop with <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd>. Next time it opens on the tab you left.

<!-- Picture: the Sort styles panel with a hairstyle on the character (docs/screenshots/sort-styles.jpg) -->

Other buttons: left / right shows another style without moving anything; <kbd>Y</kbd> / <kbd>△</kbd> /
<kbd>Space</kbd> plays through the tab by itself (again to pause). Moving a style back to the tab marked `mod's own`
undoes your change.

| List | Tabs and what belongs in them |
|---|---|
| **Hairstyles** | **Short**: above the ears · **Medium**: down to the chin or shoulders · **Long**: past the shoulders · **Braids**: cornrows, box braids, French braids, pigtails · **Buns**: tied up into a knot on the head (also half bun, top knot) · **Ponytails**: tied back into one tail · **Dreads**: dreadlocks · **Afro**: big round natural curls (also afro puffs) · **Mohawk**: a strip of hair in the middle, the sides shaved or short |
| **Hair colours** | **Blonde**: golden or yellow · **Brown**: light to dark · **Black** · **Platinum**: very light, silver-white · **Bleach Blonde**: bleached, light yellowish white · **Red & Fantasy**: red, ginger and unnatural colours (blue, pink, green ...) · **Other**: grey, mixed, two-tone |
| **Beards** | **Beard**: on chin and cheeks (also stubble, goatee) · **Moustache**: hair above the upper lip only |
| **Piercings** | **Set**: several piercings in one style · **Earring**: lobe or upper ear · **Nose** · **Lips**: in or around the lips · **Brows**: in the eyebrow · **Other**: none of these |
| **Moustache colours**, **Beard colours** | **Black**, **Brown**, **Blonde**, **Red** (also ginger), **Grey & White** (also silver), **Green**, **Blue**, **Other** (pink, purple, mixed). They all start in **Not sorted**: the game's data has no colour name for them |

How to decide:
- Sort by what you see on your character, not by the style's name.
- A style that fits two tabs goes where a player would look for it first: long braids under **Braids**, a long
  ponytail under **Ponytails**.
- Not sure? Press <kbd>A</kbd> on the tab it is in and go on. A wrong move does more harm than none.

Your moves are saved at once in `data\category_fixes.txt`. The shops show them **after a game restart**.

### Find styles that look the same

The panel is called **Find copies**. Some NPC styles have the same game data as another style; most look the same,
a few do not (the look can come from somewhere else). Styles whose data proves the same look (336 hair and beard
colours and hairstyles) are already out of the mod; the groups here are the ones only your eyes can decide. The tool shows them group by group: **D** groups (styles with
the same data), **H** groups (a hairstyle of the game and the NPC hairstyles made from the same 3D model) and **U1**
/ **U2** (moustache and beard colours that no shop sells).

1. Switch through the styles of the group with left / right. <kbd>Y</kbd> / <kbd>△</kbd> / <kbd>Space</kbd> plays the
   group round and round.
2. All the same? Press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> (**Yes, the same**).
   Any difference, even only the colour or a detail at the back? Press <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Del</kbd>
   (**No, they differ**).
3. Up / down goes to the next or previous group.
4. Stop with <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd>. Next time it goes on where you stopped.

<!-- Picture: the Find copies panel with a group of hairstyles (docs/screenshots/find-copies.jpg) -->

In **U1** and **U2** each row is one colour: mark every colour that looks different from the rest with <kbd>X</kbd> /
<kbd>□</kbd> / <kbd>Del</kbd> (**Outlier**, again to undo), then press <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>
(**All others same**). <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>PgUp</kbd> <kbd>PgDn</kbd>
moves the style shown one place up or down, so that similar styles stand side by side.

Your answers are saved in `data\copy_check.txt`. Of a group you called the same, the shops list only the
first style **from the next game start**, in every tab (a style of the game always stays). The Sort & check page
shows how far you got ("12 of 485 groups checked").

### Send in your sorting

1. On the Sort & check page press **Export my sorting**. It writes both lists into one file,
   `plugins\ExtendedShops\reports\exports\ExtendedShops_sorting_<date>_<time>.txt`, and opens the folder with the file marked.
   The file holds only the styles' keys and names, your answers and the mod's version, nothing about you or your PC.
2. [Open a new issue on GitHub](https://github.com/iMex6K/ExtendedShops/issues/new) (a free GitHub account is
   needed), title it *Sorting export*, drag the file into the text box and submit. Add a line if a style caught your
   eye (one that looks broken goes into a [bug report](Report-a-bug) instead).
3. With the next update, your sorting is in the mod for everyone. A style you moved yourself keeps your choice, also
   after updates.

The mod sends nothing by itself. All buttons and details of both tools: [copy-check.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/copy-check.md).
