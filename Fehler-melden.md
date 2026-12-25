<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Report-a-bug) · **Deutsch** · [Übersicht](Startseite)

<a name="fehler-gefunden"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-bug.de.jpg?v=5" alt="Fehler gefunden?" width="100%">

> [!TIP]
> Schau zuerst unter [Hilfe bei Problemen](Hilfe-bei-Problemen) und in die [bekannten Probleme](Bekannte-Probleme).

### Aus dem Menü des Mods

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-help.jpg?v=3" alt="Die Seite Help mit Report a problem on GitHub" width="100%"><br>
  <sub>Die Seite Help mit Report a problem on GitHub</sub>
</p>

1. Auf der Menüseite **Help** **Debug logs** einschalten und das Problem noch einmal nachstellen.
2. Auf derselben Seite **Report a problem on GitHub** drücken. Der Mod speichert deine Logs in einer Zip-Datei
   und öffnet ihren Ordner. Außerdem öffnet er im Browser das Fehlerformular, in dem Version, Runner und Start schon
   ausgefüllt sind.
3. Die Zip ins Formular ziehen oder mit <kbd>Strg</kbd> + <kbd>V</kbd> einfügen.
4. Schreib, was du gemacht hast, was passiert ist und was du erwartet hast. Ist das Problem im Spiel zu sehen, füge
   einen Screenshot hinzu. Sende das Formular ab.

Du brauchst ein GitHub-Konto. Der Mod verschickt den Bericht nicht selbst.

<details>
<summary><b>Was in der Zip ist</b></summary>

Die Datei heißt `plugins\ExtendedShops\reports\ExtendedShops_report_<Zeit>.zip`. Darin sind:

- `report.txt`: Version, Runner, Einstellungen, getragene Styles und das Ende der `vise.log`
- die Logs dieser und der letzten Sitzung, `summary.txt` und `install_check.txt`; ältere Sitzungen bleiben draußen

Dein Windows-Benutzername in Pfaden und der Computername werden durch `<user>` und `<pc>` ersetzt.

</details>

### Von Hand

[Issue öffnen](https://github.com/iMex6K/ExtendedShops/issues/new?template=bug_report.yml) und dazulegen:

1. `ExtendedShops.log` und den Ordner `logs` aus `bin\plugins\ExtendedShops\`, dazu `bin\vise.log`. Nach einem Absturz
   auch die `.previous.log`-Dateien, weil der nächste Start neue Logs beginnt.
2. Die Version des Mods (erste Zeile im Log) und welche anderen Mods und Skripte du nutzt.
3. Was du gemacht hast, was du erwartet hast, und einen Screenshot, wenn das Problem im Spiel zu sehen ist.
