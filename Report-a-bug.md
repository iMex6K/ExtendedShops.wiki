<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Fehler-melden) · [Overview](Home)

<a name="found-a-bug"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-bug.jpg?v=5" alt="Found a bug?" width="100%">

> [!TIP]
> Look at [Troubleshooting](Troubleshooting) and the [known issues](Known-issues) first.

### From the mod's menu

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-help.jpg?v=3" alt="The page Help with Report a problem on GitHub" width="100%"><br>
  <sub>The page Help with Report a problem on GitHub</sub>
</p>

1. Open the menu page **Help**, turn on **Debug logs** and make the problem happen again.
2. On the same page press **Report a problem on GitHub**. The mod saves your logs in a zip file and
   opens its folder. It also opens the bug report form in your browser, with version, runner and start already filled
   in.
3. Drag the zip into the form, or paste it with <kbd>Ctrl</kbd> + <kbd>V</kbd>.
4. Write what you did, what happened and what you expected. Add a screenshot if the problem is visible in the game.
   Submit the form.

You need a GitHub account. The mod does not send the report itself.

<details>
<summary><b>What is in the zip</b></summary>

The file is `plugins\ExtendedShops\reports\ExtendedShops_report_<time>.zip`. It holds:

- `report.txt`: version, runner, settings, worn styles and the end of `vise.log`
- the logs of this and the last session, `summary.txt` and `install_check.txt`; older sessions are left out

Your Windows user name in paths and the computer name are replaced by `<user>` and `<pc>`.

</details>

### By hand

[Open an issue](https://github.com/iMex6K/ExtendedShops/issues/new?template=bug_report.yml) and add:

1. `ExtendedShops.log` and the folder `logs` from `bin\plugins\ExtendedShops\`, and `bin\vise.log`. After a crash,
   also add the `.previous.log` files, because the game writes new logs at the next start.
2. The mod's version (first line of the log) and the other mods and scripts you use.
3. What you did, what you expected, and a screenshot if the problem is visible in the game.
