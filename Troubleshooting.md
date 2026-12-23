<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Hilfe-bei-Problemen) · [Overview](Home)

<a name="troubleshooting"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-troubleshooting.jpg?v=5" alt="Troubleshooting" width="100%">

### The mod doesn't start

1. Open `vise.log` in the runner's `bin` folder (on Vodka, next to `vodka.exe`). It lists the plugins VISE loaded.
2. If there is no `vise.log`, VISE is not installed in this runner. Run the setup again and select the installation of
   VISE.
3. If `ExtendedShops.asi` is not in the list, the mod is in the wrong folder. Move it to the `plugins` folder next to
   `vise.ini`.
4. If it is in the list but the mod does not work, check the game build. The mod only works on 1.0.2.1.

### The setup doesn't find your runner

Press **Add folder** and pick the folder with the runner's program, on Vodka the one with `vodka.exe`.
AmericasLauncher keeps its runners in `%LOCALAPPDATA%\AmericasLauncher\sources\`; if it built Vodka itself, the
program is in the subfolder `target\release`.

### ExtendedShops is missing from the pause menu

Open the menu with <kbd>Ctrl</kbd> + <kbd>M</kbd> or <kbd>R3</kbd> + D-pad right. The pause menu row needs VISE 0.9.7 or
newer.

### Shops and styles

| What you see | What to do |
|---|---|
| A tab is empty or short | NPC styles are loaded when the shop shows them. Wait a few seconds, then close the menu and open it again |
| No NPC clothing in a store | NPC clothing is on the racks with the store's own pieces, see [Where to find NPC clothing](NPC-clothing-racks). Check that **NPC clothing** is on (menu page **Shops**) and that Wardrobe Studio isn't loaded |
| A shop has only some of the styles | Each shop has its own range in the preset Immersive. Turn on **Everything in every shop** on the page **Shops** |
| A style floats or is in the wrong place | Check that **Fit NPC styles** is on; the preset Lite turns it off. If the style still does not fit, report it in the shop with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> or <kbd>R3</kbd> + D-pad down. The mod then fits it again |

### Your character

| What you see | What to do |
|---|---|
| A bought style is gone | Another mod has probably replaced it with its own style. You still own the bought style. Put it on again in a shop |
| Fitted styles are off after a crash | The mod switches them off if the game crashes while loading one. To switch them on again, open the menu page **Fit NPC styles** and press **Use fitted styles again** |
| Jason or Lucia is invisible or has no head | Wait a few seconds after loading. If nothing changes, use **Repair invisible character** on the menu page **Help**, then save |
| Styles are missing after you removed the mod | The game cannot show NPC styles without the mod. Install the mod again, or follow the order under [Uninstalling](Installation#uninstalling) when you remove it |

### Get a save back

1. Close the game and open `%LOCALAPPDATA%\ExtendedShops\Save backups`.
2. Open the folder of your runner, then the folder with the date you want. The file `from.txt` in it contains the
   original location of the saves.
3. Make a copy of the current saves in that location, then replace them with the backup.

If the problem remains, check the [known issues](Known-issues) and [report it](Report-a-bug).
