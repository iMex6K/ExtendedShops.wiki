<!-- Written by tools/sync_wiki.py from docs/guide.md. Edit that file in the repository, not this page. -->
**English** · [Deutsch](Fehler-melden) · [Overview](Home)

<a name="found-a-bug"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-bug.jpg" alt="Found a bug?" width="100%">

> [!TIP]
> Look at [Known issues](Known-issues) first; floating hair or misplaced grillz are known and depend on the style.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-about.jpg" alt="The About page with Report a problem on GitHub" width="100%"><br>
  <sub>The About page with Report a problem on GitHub</sub>
</p>

[Open an issue](https://github.com/iMex6K/ExtendedShops/issues/new?template=bug_report.yml). The quickest way: in the mod's menu, **About** →
**Report a problem on GitHub** packs `reports\ExtendedShops_report_<time>.zip` in `plugins\ExtendedShops\`: `report.txt` (version,
runner, settings, worn styles, the end of `vise.log`) and every log of this and the last session (`ExtendedShops.log`,
`logs\*.log`, `summary.txt`, the `.previous` files, the parts of this session that rotation moved to `logs\archive\`,
`install_check.txt`; older archived sessions stay home). Your Windows user name in paths and the
computer name are replaced by `<user>` and `<pc>`. Then the bug report form opens in your browser (version, runner and
start already filled in), the folder opens with the zip marked, and the zip is on the clipboard. The mod sends nothing:
drag the zip into the form (or paste it with Ctrl+V), write what happened and submit. A web address cannot carry a file,
and GitHub takes attachments only from your signed-in browser. Without the menu, add by hand:

1. `ExtendedShops.log` and the folder `logs` from `bin\plugins\ExtendedShops\` (after a crash also the
   `.previous.log` files, since the next start begins new logs) and `bin\vise.log`.
2. The mod's version (first line of the log) and the other mods and scripts you use.
3. What you did, what you expected, and a screenshot if it is about something you see.
