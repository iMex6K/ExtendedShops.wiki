<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Installieren) · [Overview](Home)

<a name="installation"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-installation.jpg?v=5" alt="Installation" width="100%">

<p align="center">
  <a href="https://github.com/iMex6K/ExtendedShops/releases/latest"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/download.png" alt="Download" width="310"></a>
</p>

> [!IMPORTANT]
> **Download:** [**latest release**](https://github.com/iMex6K/ExtendedShops/releases/latest). Take `ExtendedShops-Setup-<version>.exe` (recommended, installs
> everything for you). The `ExtendedShops-<version>.zip` is for installing by hand; the
> setup is in it as well.

> [!WARNING]
> **Back up your saves first.** The setup copies your saves before it installs the mod, see [Install](#install). If
> you install the zip by hand, copy your saves to another folder first.

### Requirements

| | |
|---|---|
| **Game** | GTA VI, Xbox Series build **1.0.2.1**. On other builds the mod does not work: it compares the game's code before every change and leaves it unchanged if it does not match. Single player only |
| **Runner** | A larp-based runner: LarpCity (tested with v1.4-rc.1) or [Vodka](https://github.com/Viztay/vodka-Copia) (tested with 0.7.6). The setup also finds other larp forks and marks them as untested |
| **[VISE](https://github.com/letilav0/VISE)** | **0.9.7** or newer. With an older VISE the mod still loads and asks you to update VISE at every game start. The setup program installs or updates VISE for you |
| **Other mod loaders** | The mod is tested only with VISE. Other loaders such as ViceHook (used by Kerosene) are untested. Using them together with ExtendedShops is at your own risk and can cause bugs, for example with the controller |
| **Optional** | `vise-menu.asi` (comes with VISE): its <kbd>F4</kbd> menu has an entry that opens the mod's menu |
| **Disk space** | Fitted copies of NPC styles are saved to disk. With **On demand** (default) these are only the styles you wear or look at. **All in advance** saves every style and needs much more space |

### Install

1. Download `ExtendedShops-Setup-<version>.exe` from the [latest release](https://github.com/iMex6K/ExtendedShops/releases/latest) and start it.
2. Pick your runner. The setup searches the usual folders. To add another folder, press **Add folder**. On Vodka, pick
   the folder with `vodka.exe`.
3. Check the overview. It lists the other mods in the folder, whether they work with ExtendedShops, and anything that
   prevents the installation: the game is still running, write access is missing, there is too little disk space or
   VISE is too old.
4. Press **Install**. The setup backs up your saves, installs or updates VISE if you want, copies the files and adds an
   uninstaller. At the end it checks the folder.

<details>
<summary><b>Where the save backups go, and what to do when no saves are found</b></summary>

- The backups are in `%LOCALAPPDATA%\ExtendedShops\Save backups`; the newest three per save folder stay. **Save
  backups** on the setup's last page opens the folder.
- If the setup finds no saves, it asks for their folder when you press Install. Type it, paste it or pick it with
  **Browse** (the `data` folder, the number folder in it or `saves` itself). You can also install without a backup.
- **Set save folder** or **Change save folder** in a runner's row does the same at any time. The setup remembers the
  folder.

</details>

<details>
<summary><b>Your runner isn't in the list</b></summary>

Use **Add folder** for a single folder. To have the setup find it every time, open **Runner settings (runners.ini)** on
the Runner folders page, add the runner or a folder to search, save, and press **Search again**.
[How runners.ini works](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md#finding-runners-runnersini)

</details>

<details>
<summary><b>Install by hand</b></summary>

1. Download the latest [release](https://github.com/iMex6K/ExtendedShops/releases/latest) (or build it yourself,
   see [Building](For-modders#building)).
2. Copy the contents of the `bin` folder into your runner's `bin` folder, the folder with `vise.ini` (on Vodka the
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

**First start:** the mod asks how you want to play (see [Your choice](Presets)) and writes its settings into
`bin\plugins\ExtendedShops\ExtendedShops.ini`. Then visit a barber, hair salon, nail salon, tattoo studio or clothing
store. NPC styles load when the shop shows them, so a new tab can take a few seconds to fill.

> [!TIP]
> If the mod does not appear in the game, see [Troubleshooting](Troubleshooting).

> [!NOTE]
> **Virus scanner warnings.** A few scanners flag `ExtendedShops-Setup-<version>.exe` and the uninstaller. At our last
> check these were Microsoft Defender (a machine-learning hit, the name ends in `!ml`), SecureAge and Skyhigh. All of
> them were heuristic: the scanner judges how a program behaves and has not recognised known malware. The setup
> carries other programs inside it, writes them into your runner folder and can download VISE from GitHub, and the
> uninstaller deletes itself at the end. It also isn't code-signed, so Windows SmartScreen may ask before it starts.
>
> You can check it yourself: the [source](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer) is here, [GitHub
> Actions](https://github.com/iMex6K/ExtendedShops/blob/main/.github/workflows/release.yml) builds the release files from it, the release page shows each file's
> SHA-256, and the release notes link the VirusTotal results. If you do not want to run the setup, install the mod by
> hand from the zip. It contains the same files.

### Updating

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/update-popup.jpg?v=2" alt="The mod's update window at game start" width="100%"><br>
  <sub>The mod's update window at game start</sub>
</p>

**In the game:** when a newer release is available, the mod shows this window at game start.

| Button | What it does |
|---|---|
| **Start update** | Downloads the setup from GitHub, checks its SHA-256, backs up your files to `plugins\ExtendedShops\update\backup-<version>\` and installs |
| **Later** | Asks again at the next start |
| **Open changelog** | Shows what's new, full screen. <kbd>X</kbd> / <kbd>□</kbd> or <kbd>Tab</kbd> opens the release page |

- Some updates are installed while the game runs. If the release needs a restart, or VISE's plugin watch is off, the
  update is installed after you close the game. A small window at the top of the screen is shown during the
  installation. Wait until it closes before you start the game again. If you start the game earlier, the update is
  installed the next time you close it.
- If the installation fails, the previous files are restored.
- The same buttons are on the menu page **Settings** under Updates. The [switches](Settings#switches) are `check_updates`,
  `update_check_minutes` and `auto_update`. An update is only installed after you confirm it.

**With the setup:** run it again. It keeps your settings, offers to update itself first and asks before it puts an older
version over a newer one.

**By hand:** close the game and copy the release's `bin` folder over the old files.

> [!IMPORTANT]
> New styles and new menu entries always need a game restart, because the game's item tables can only be extended once per
> session.

<details>
<summary><b>Swapping the mod while the game runs, and version numbers</b></summary>

With `enable_plugin_watch = true` in `vise.ini` you can replace `ExtendedShops.asi` while the game runs, and VISE
loads the new version. Your shop visit continues: make-up you just bought keeps its tick and **Remove Makeup**,
previews you did not buy are removed, and the other character's styles keep their names and badges. An open shop menu
is not updated. Leave the shop and enter it again.

Version numbers follow [Semantic Versioning](https://semver.org), `MAJOR.MINOR.PATCH`: the last number goes up for
fixes, the middle one for new features, the first one for changes that are not compatible with earlier versions. A
test build carries the number of the coming release and a build number, such as `1.1.0-dev.51`, and counts as older
than that release. The update check and the setup only offer releases, never test builds.

</details>

### Uninstalling

1. **Recommended first:** in game, open the mod's menu, go to **Styles** and use **Remove all styles of the mod** for
   Jason and for Lucia. This also takes off NPC clothing and replaces it with clothes of the game that you own. If a
   piece cannot be replaced, the mod shows a message. Then save the game. Without the mod, the game cannot show NPC
   styles and clothes that are still in a save.
2. Close the game and run **Uninstall ExtendedShops** (in Windows under *Installed apps*, or
   `bin\plugins\ExtendedShops\Uninstall ExtendedShops.exe`). It backs up your saves first. Your settings and fitted
   styles are kept unless you choose to delete them. If you installed the mod by hand, delete
   `bin\plugins\ExtendedShops.asi`, the folder `bin\plugins\ExtendedShops\`,
   `bin\scripts\ExtendedShops_pause_icon.luau` and the folder `bin\scripts\ExtendedShops\`.
