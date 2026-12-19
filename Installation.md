<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Installieren) · [Overview](Home)

<a name="installation"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-installation.jpg" alt="Installation" width="100%">

<p align="center">
  <a href="https://github.com/iMex6K/ExtendedShops/releases/latest"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/download.png" alt="Download" width="310"></a>
</p>

> [!IMPORTANT]
> **Download:** [**latest release**](https://github.com/iMex6K/ExtendedShops/releases/latest). Take `ExtendedShops-Setup-<version>.exe` (recommended, installs
> everything for you). The `ExtendedShops-<version>.zip` is only for installing by hand.

> [!WARNING]
> **Back up your saves first.** The mod should not harm them, but you never know. The setup does it for you before
> it installs, see [Install](#install). With the zip, copy your save games somewhere safe yourself.

### Requirements

| | |
|---|---|
| **Game** | GTA VI, Xbox Series build **1.0.2.1**. Only this build: the mod checks every address it touches and switches the affected feature off when the code does not match, so on other builds it does nothing useful |
| **Runner** | A larp-based runner: LarpCity (tested with CNF / LarpCity v1.2.6) or [Vodka](https://github.com/Viztay/vodka-Copia) (tested with 0.4.14). The setup also finds other larp forks and marks them as untested |
| **[VISE](https://github.com/letilav0/VISE)** | **0.5.0** or newer recommended: it brings the ExtendedShops row in the game's pause menu. 0.4.0 still loads the mod, the menu then opens through vise-menu only. The setup program can install VISE for you |
| **Optional** | `vise-menu.asi` (comes with VISE): its <kbd>F4</kbd> menu has an entry that opens the mod's menu too |
| **Disk space** | For the conversion: room for the fitted copies (the menu shows the size per kind before you start) |

### Install

> [!TIP]
> **Easiest way:** run `ExtendedShops-Setup-<version>.exe` from the [latest release](https://github.com/iMex6K/ExtendedShops/releases/latest). It finds your runner folders by
> itself (or lets you pick one), shows an overview first (every other mod in the folder and whether it works with
> ExtendedShops, the game still running, missing rights or space, a newer VISE), backs up your saves, installs VISE if
> you want, copies the files, adds an uninstaller and then checks the folder (VISE, the mod's files, other mods known
> to get in the way). See
> [tools/installer](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md). The steps below are the same thing by hand.
>
> Saves go to
> `%LOCALAPPDATA%\ExtendedShops\Save backups` (the newest three per save folder stay; **Save backups** on the last page
> opens the folder). If the setup finds no saves, it asks for their folder when you press Install: type or paste it,
> or pick it with **Browse** (the `data` folder, the number folder in it or `saves` itself), or install without a
> backup. **Set save folder** on a runner's row does the same at any time, and **Change save folder** shows the folder
> the setup found and lets you pick another; the setup remembers the folder for the next install. Runner missing? **Runner settings (runners.ini)** on the Runner folders page opens your own runner list in Notepad: add a
> runner or a folder to search, save, then **Search again**. [How runners.ini reads](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md#finding-runners-runnersini)

> [!NOTE]
> **Virus scanner warnings on the setup program.** A few scanners flag `ExtendedShops-Setup-<version>.exe` and the
> uninstaller. When we last checked, these were Microsoft Defender (a machine-learning hit, the name ends in `!ml`),
> SecureAge and Skyhigh. All of them were heuristic hits: the scanner judges how the program behaves, it has not
> recognised a known piece of malware. The setup does things such scanners are wary of: it carries other programs
> inside it, writes them into your runner folder, can download VISE from GitHub, and the uninstaller deletes itself
> when it is done. It is also not code-signed, so Windows SmartScreen may ask before it starts.
>
> You don't have to take our word for it. The source is in this repository
> ([tools/installer](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer)), the release files are built from it by
> [GitHub Actions](https://github.com/iMex6K/ExtendedShops/blob/main/.github/workflows/release.yml), the release page shows each file's SHA-256 to compare your
> download against, and the release notes link the VirusTotal results. If you would rather not run the setup, take the
> zip and install by hand with the steps below: you get the same files.

<details>
<summary><b>Install by hand</b></summary>

1. Download the latest [release](https://github.com/iMex6K/ExtendedShops/releases/latest) (or build it yourself,
   see [Building](For-modders#building)).
2. Copy the contents of the `bin` folder into your emulator's `bin` folder, the folder with `vise.ini` (on Vodka the
   folder with `vodka.exe`, where VISE goes too):

   ```
   bin\plugins\ExtendedShops.asi                 the mod, loaded by VISE
   bin\plugins\ExtendedShops\logo.png            picture for the tiles of NPC styles
   bin\plugins\ExtendedShops\symbol.png          optional small symbol over the logo
   bin\plugins\ExtendedShops\converter\esconvert.exe       the converter that fits styles to your body
   bin\plugins\ExtendedShops\converter\convert_models.txt  the list of models it converts
   bin\plugins\ExtendedShops\converter\ExtendedShops Converter.exe  fits the styles without the game running
   bin\scripts\ExtendedShops_pause_icon.luau     VISE script: the logo on the pause menu row
   bin\scripts\ExtendedShops\pause_icon.png      its picture
   ```

3. Start the game (see below).

</details>

**First start:** the mod's setup opens and asks how you want to play (see [Your choice](Presets)),
`bin\plugins\ExtendedShops\ExtendedShops.log` starts with the version number, and the mod writes a commented
`ExtendedShops.ini` into the same folder. If neither the setup nor the log appears, check `bin\vise.log`: it lists the
plugins VISE loaded, so you can see whether `ExtendedShops.asi` was among them.

Then visit a barber, hair salon, nail salon or tattoo studio. NPC styles are loaded as the shop shows them, so a new tab
can take a few seconds to fill; if a list looks short, leave the menu and open it again.

> [!TIP]
> Something not working? `ExtendedShops.log` says what the mod did and why. See [Found a bug?](Report-a-bug) for what
> to send.

### Updating

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/update-popup.jpg" alt="The mod's update window at game start" width="100%"><br>
  <sub>The mod's update window at game start</sub>
</p>

Run the setup program; it keeps your settings and asks before it would install an older version over a newer
one. At its start the setup asks GitHub for a newer setup and offers to update itself first (**Update** / **Cancel**;
the download is checked against GitHub's SHA-256 and size). By hand: close the game and copy the release's `bin` folder over the old files. With `enable_plugin_watch = true`
in `vise.ini` you can also replace `ExtendedShops.asi` while the game runs; VISE swaps the new version in. The
new copy takes over the shop visit of the old one: make-up you just bought keeps its
tick and **Remove Makeup**, unbought previews still come off, and the other character's styles keep their names and
badges. A shop menu that is open during the swap does not redraw by itself; leave the shop and enter it again.

**Updates in game:** when a newer release is out, a window of the mod asks at game start:
**Start update**, **Later** (asks again at the next start) or **Open changelog** (full screen as on GitHub; X / square or Tab opens the release page). **Start update** downloads the
setup from the GitHub release, checks it against the SHA-256 GitHub lists for it, backs up your files into
`plugins\ExtendedShops\update\backup-<version>\` and installs it: right away by hot reload, or when you close the
game if the release needs a restart or VISE's plugin watch is off. If the install fails, your old files are put back.
**Settings** has the same buttons under Updates; the switches are `check_updates`, `update_check_minutes` and
`auto_update` (see [Switches](Settings#switches)). Nothing is installed without your pick.

**Version numbers** follow [Semantic Versioning](https://semver.org): a release is `MAJOR.MINOR.PATCH` (1.1.0); the
middle number goes up for new features, the last one for fixes only, the first one when something old stops working.
A test build between two releases carries the coming release's number and a build number, such as `1.1.0-dev.51`, and
counts as older than that release. The update check and the setup only ever offer releases, never test builds.

> [!IMPORTANT]
> The game's item tables are only extended once per session, so new styles and new menu entries from an update need a
> game restart either way.

### Uninstalling

1. **Recommended first:** in game, open the mod's menu, go to **Remove styles** and use **Remove all styles of the mod** for
   Jason and for Lucia, then save, so your saves don't keep NPC styles that the game can't show without the mod.
2. Close the game and run **Uninstall ExtendedShops** (in Windows under *Installed apps*, or
   `bin\plugins\ExtendedShops\Uninstall ExtendedShops.exe`). It keeps your settings unless you tell it otherwise.
   Installed by hand: delete `bin\plugins\ExtendedShops.asi`, the folder `bin\plugins\ExtendedShops\`,
   `bin\scripts\ExtendedShops_pause_icon.luau` and the folder `bin\scripts\ExtendedShops\`.
