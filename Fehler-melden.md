<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Report-a-bug) · **Deutsch** · [Übersicht](Startseite)

<a name="fehler-gefunden"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-bug.de.jpg" alt="Fehler gefunden?" width="100%">

> [!TIP]
> Schau vorher in die [Bekannten Probleme](Bekannte-Probleme); schwebende Haare oder falsch sitzende Grillz sind
> bekannt und hängen vom Style ab.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-about.jpg" alt="Die Seite About mit Report a problem on GitHub" width="100%"><br>
  <sub>Die Seite About mit Report a problem on GitHub</sub>
</p>

[Issue öffnen](https://github.com/iMex6K/ExtendedShops/issues/new?template=bug_report.yml). Am schnellsten: im Menü des Mods packt **About** →
**Report a problem on GitHub** `reports\ExtendedShops_report_<Zeit>.zip` in `plugins\ExtendedShops\`: `report.txt` (Version, Runner,
Einstellungen, getragene Styles, das Ende der `vise.log`) und alle Logs dieser und der letzten Sitzung (`ExtendedShops.log`,
`logs\*.log`, `summary.txt`, die `.previous`-Dateien, die Teile dieser Sitzung, die die Rotation nach `logs\archive\`
verschoben hat, `install_check.txt`; ältere archivierte Sitzungen bleiben daheim). Dein Windows-Benutzername in Pfaden und
der Computername werden durch `<user>` und `<pc>` ersetzt. Dann öffnet sich das Fehlerformular im Browser (Version,
Runner und Start schon ausgefüllt), der Ordner mit der markierten Zip, und die Zip liegt in der Zwischenablage. Der Mod
sendet nichts: zieh die Zip ins Formular (oder füg sie mit Strg+V ein), schreib, was passiert ist, und sende ab. Eine
Webadresse kann keine Datei mitnehmen, und GitHub nimmt Anhänge nur aus deinem angemeldeten Browser. Ohne das Menü leg
von Hand dazu:

1. `ExtendedShops.log` und den Ordner `logs` aus `bin\plugins\ExtendedShops\` (nach einem Absturz auch die
   `.previous.log`-Dateien, weil der nächste Start neue Logs beginnt) und `bin\vise.log`.
2. Die Version des Mods (erste Zeile im Log) und welche anderen Mods und Skripte du nutzt.
3. Was du gemacht hast, was du erwartet hast, und einen Screenshot, wenn es um etwas Sichtbares geht.
