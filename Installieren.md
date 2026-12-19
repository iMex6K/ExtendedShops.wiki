<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Installation) · **Deutsch** · [Übersicht](Startseite)

<a name="installation"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-installation.de.jpg" alt="Installation" width="100%">

<p align="center">
  <a href="https://github.com/iMex6K/ExtendedShops/releases/latest"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/download.de.png" alt="Herunterladen" width="358"></a>
</p>

> [!IMPORTANT]
> **Download:** [**neuestes Release**](https://github.com/iMex6K/ExtendedShops/releases/latest). Nimm `ExtendedShops-Setup-<version>.exe` (empfohlen, installiert
> alles für dich). Die `ExtendedShops-<version>.zip` ist nur für die Installation von Hand.

> [!WARNING]
> **Sichere zuerst deine Speicherstände.** Der Mod sollte ihnen nicht schaden, aber man weiß ja nie. Das Setup macht
> das vor der Installation für dich, siehe [Installieren](#installieren). Mit der Zip-Datei kopier deine Spielstände
> selbst an einen sicheren Ort.

### Voraussetzungen

| | |
|---|---|
| **Spiel** | GTA VI, Xbox-Series-Build **1.0.2.1**. Nur dieser Build: der Mod prüft jede Adresse, die er anfasst, und schaltet die betroffene Funktion ab, wenn der Code nicht passt, auf anderen Builds tut er also nichts Sinnvolles |
| **Runner** | Ein larp-basierter Runner: LarpCity (getestet mit CNF / LarpCity v1.2.6) oder [Vodka](https://github.com/Viztay/vodka-Copia) (getestet mit 0.4.14). Das Setup findet auch andere larp-Forks und zeigt sie als ungetestet |
| **[VISE](https://github.com/letilav0/VISE)** | Empfohlen **0.5.0** oder neuer: damit gibt es die ExtendedShops-Zeile im Pause-Menü des Spiels. Mit 0.4.0 lädt der Mod auch noch, das Menü öffnet sich dann nur über vise-menu. Das Setup-Programm kann VISE für dich installieren |
| **Optional** | `vise-menu.asi` (gehört zu VISE): dessen <kbd>F4</kbd>-Menü hat ebenfalls einen Eintrag, der das Menü des Mods öffnet |
| **Speicherplatz** | Für die Umwandlung: Platz für die angepassten Kopien (das Menü zeigt die Größe pro Art vor dem Start) |

### Installieren

> [!TIP]
> **Am einfachsten:** `ExtendedShops-Setup-<version>.exe` aus dem [neuesten Release](https://github.com/iMex6K/ExtendedShops/releases/latest) starten. Es findet deine Runner-Ordner
> selbst (oder du wählst einen aus), zeigt zuerst einen Überblick (jede andere Mod im Ordner und ob sie mit
> ExtendedShops läuft, ein noch laufendes Spiel, fehlende Rechte oder fehlender Platz, eine neuere VISE), sichert deine
> Spielstände, installiert auf Wunsch VISE, kopiert die Dateien, legt einen Uninstaller an und prüft danach den Ordner
> (VISE, die Dateien der Mod, bekannte störende Mods).
> Siehe [tools/installer](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md). Die Schritte unten sind dasselbe von Hand.
>
> Die Spielstände landen in `%LOCALAPPDATA%\ExtendedShops\Save backups` (pro Spielstand-Ordner bleiben die neuesten drei;
> **Save backups** auf der letzten Seite öffnet den Ordner). Findet das Setup keine Spielstände, fragt es beim Klick
> auf Install nach ihrem Ordner: eintippen oder einfügen, mit **Browse** auswählen (den Ordner `data`, den
> Nummern-Ordner darin oder `saves` selbst) oder ohne Sicherung installieren. **Set save folder** in der Zeile eines
> Runners geht jederzeit, und **Change save folder** zeigt den gefundenen Ordner und lässt dich einen anderen wählen; das
> Setup merkt sich den Ordner für die nächste Installation. Runner fehlt?
> **Runner settings (runners.ini)** auf der Seite Runner folders öffnet deine eigene Runner-Liste im Editor: Runner
> oder Suchordner eintragen, speichern, dann **Search again**. [So liest sich runners.ini](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md#finding-runners-runnersini)

> [!NOTE]
> **Virenscanner-Warnungen beim Setup-Programm.** Einzelne Scanner schlagen bei `ExtendedShops-Setup-<version>.exe`
> und beim Uninstaller an. Bei unserer letzten Prüfung waren das Microsoft Defender (ein Machine-Learning-Treffer,
> der Name endet auf `!ml`), SecureAge und Skyhigh. Alle waren heuristische Treffer: der Scanner bewertet, wie sich
> das Programm verhält, er hat keine bekannte Schadsoftware erkannt. Das Setup tut Dinge, bei denen solche Scanner
> misstrauisch werden: es bringt andere Programme in sich mit, schreibt sie in deinen Runner-Ordner, kann VISE von
> GitHub herunterladen, und der Uninstaller löscht sich am Ende selbst. Außerdem ist es nicht signiert, deshalb
> kann Windows SmartScreen vor dem Start nachfragen.
>
> Du musst uns das nicht einfach glauben. Der Quellcode liegt in diesem Repository
> ([tools/installer](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer)), die Release-Dateien werden daraus von
> [GitHub Actions](https://github.com/iMex6K/ExtendedShops/blob/main/.github/workflows/release.yml) gebaut, die Release-Seite zeigt zu jeder Datei ihre SHA-256, mit
> der du deinen Download vergleichen kannst, und die Release-Notes verlinken die VirusTotal-Ergebnisse. Wenn du das
> Setup lieber nicht starten willst, nimm die Zip-Datei und installiere von Hand nach den Schritten unten: du bekommst
> dieselben Dateien.

<details>
<summary><b>Von Hand installieren</b></summary>

1. Das neueste [Release](https://github.com/iMex6K/ExtendedShops/releases/latest) herunterladen (oder selbst bauen,
   siehe [Selbst bauen](Für-Modder#selbst-bauen)).
2. Den Inhalt des `bin`-Ordners in den `bin`-Ordner des Emulators kopieren, dort, wo `vise.ini` liegt (bei Vodka der
   Ordner mit `vodka.exe`, wo auch VISE hinkommt):

   ```
   bin\plugins\ExtendedShops.asi                 der Mod, wird von VISE geladen
   bin\plugins\ExtendedShops\logo.png            Bild für die Kacheln der NPC-Styles
   bin\plugins\ExtendedShops\symbol.png          optionales kleines Symbol über dem Logo
   bin\plugins\ExtendedShops\converter\esconvert.exe       der Konverter, der Styles an deinen Körper anpasst
   bin\plugins\ExtendedShops\converter\convert_models.txt  die Liste der Modelle, die er umwandelt
   bin\plugins\ExtendedShops\converter\ExtendedShops Converter.exe  passt die Styles ohne laufendes Spiel an
   bin\scripts\ExtendedShops_pause_icon.luau     VISE-Skript: das Logo an der Zeile im Pause-Menü
   bin\scripts\ExtendedShops\pause_icon.png      dessen Bild
   ```

3. Spiel starten (siehe unten).

</details>

**Erster Start:** die Einrichtung des Mods öffnet sich und fragt, wie du spielen willst (siehe
[Deine Wahl](Voreinstellungen)), `bin\plugins\ExtendedShops\ExtendedShops.log` beginnt mit der Versionsnummer, und der Mod
legt im selben Ordner eine kommentierte `ExtendedShops.ini` an. Erscheint weder die Einrichtung noch das Log, hilft
`bin\vise.log`: dort stehen die Plugins, die VISE geladen hat, also auch, ob `ExtendedShops.asi` dabei war.

Dann zu einem Friseur, Haarsalon, Nagelstudio oder Tattoostudio gehen. NPC-Styles werden geladen, sobald der Shop sie
zeigt, ein neuer Tab kann also ein paar Sekunden zum Füllen brauchen; wirkt eine Liste zu kurz, Menü schließen und neu
öffnen.

> [!TIP]
> Etwas klappt nicht? `ExtendedShops.log` sagt, was der Mod getan hat und warum. Was du uns schicken kannst, steht
> unter [Fehler gefunden?](Fehler-melden).

### Aktualisieren

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/update-popup.jpg" alt="Das Update-Fenster des Mods beim Spielstart" width="100%"><br>
  <sub>Das Update-Fenster des Mods beim Spielstart</sub>
</p>

Das Setup-Programm starten; es behält deine Einstellungen und fragt nach, bevor es eine ältere Version über eine
neuere installieren würde. Beim Start fragt das Setup GitHub nach einem neueren Setup und bietet an, sich zuerst selbst
zu aktualisieren (**Update** / **Cancel**; der Download wird gegen die SHA-256 und die Größe geprüft, die GitHub
angibt). Von Hand: Spiel schließen und den `bin`-Ordner des Releases über die alten Dateien kopieren.
Mit `enable_plugin_watch = true` in der `vise.ini` geht das auch bei laufendem Spiel; VISE tauscht die Version dann aus.
Die neue Kopie übernimmt den Shop-Besuch der alten: gerade gekauftes Make-up behält
sein Häkchen und **Remove Makeup**, nicht gekaufte Vorschauen gehen trotzdem wieder ab, und die Styles der anderen Figur
behalten Namen und Abzeichen. Ein Shop-Menü, das beim Austausch offen ist, zeichnet sich nicht selbst neu; verlass den
Shop und geh wieder hinein.

**Updates im Spiel:** ist ein neueres Release da, fragt ein Fenster des Mods beim Spielstart:
**Start update**, **Later** (fragt beim nächsten Start wieder) oder **Open changelog** (im Vollbild wie auf GitHub; X / Viereck oder Tab öffnet die Release-Seite). **Start update** lädt das
Setup aus dem GitHub-Release, prüft es gegen die SHA-256, die GitHub dafür angibt, sichert deine Dateien nach
`plugins\ExtendedShops\update\backup-<Version>\` und installiert es: sofort per Hot Reload, oder wenn du das Spiel
schließt, falls das Release einen Neustart braucht oder VISEs Plugin-Watch aus ist. Klappt die Installation nicht,
kommen deine alten Dateien zurück. **Settings** hat dieselben Knöpfe unter Updates; die Schalter sind `check_updates`,
`update_check_minutes` und `auto_update` (siehe [Schalter](Einstellungen#schalter)). Ohne deine Wahl wird nichts installiert.

**Versionsnummern** folgen [Semantic Versioning](https://semver.org): ein Release heißt `MAJOR.MINOR.PATCH` (1.1.0);
die mittlere Zahl steigt bei neuen Funktionen, die letzte nur bei Fehlerbehebungen, die erste, wenn etwas Altes nicht
mehr geht. Ein Testbuild zwischen zwei Releases trägt die Nummer des kommenden Releases und eine Build-Nummer, etwa
`1.1.0-dev.51`, und gilt als älter als dieses Release. Update-Prüfung und Setup bieten nur Releases an, nie Testbuilds.

> [!IMPORTANT]
> Die Item-Tabellen des Spiels werden nur einmal pro Sitzung erweitert, neue Styles und neue Menüpunkte aus einem
> Update brauchen also in jedem Fall einen Neustart.

### Deinstallieren

1. **Zuerst empfohlen:** im Spiel das Menü des Mods öffnen, auf **Remove styles** gehen, für Jason und für Lucia
   **Remove all styles of the mod** benutzen und speichern, damit deine Spielstände keine NPC-Styles behalten, die das
   Spiel ohne den Mod nicht zeigen kann.
2. Spiel schließen und **Uninstall ExtendedShops** starten (in Windows unter *Installierte Apps* oder
   `bin\plugins\ExtendedShops\Uninstall ExtendedShops.exe`). Deine Einstellungen bleiben, wenn du nichts anderes
   wählst. Von Hand installiert: `bin\plugins\ExtendedShops.asi`, den Ordner `bin\plugins\ExtendedShops\`,
   `bin\scripts\ExtendedShops_pause_icon.luau` und den Ordner `bin\scripts\ExtendedShops\` löschen.
