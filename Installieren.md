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
> **Sichere zuerst deine Speicherstände.** Ich empfehle, deine Spielstände vor der Installation an einen sicheren Ort
> zu kopieren. Der Mod sollte ihnen nicht schaden, aber man weiß ja nie.

### Voraussetzungen

| | |
|---|---|
| **Spiel** | GTA VI, Xbox-Series-Build **1.0.2.1**. Nur dieser Build: der Mod prüft jede Adresse, die er anfasst, und schaltet die betroffene Funktion ab, wenn der Code nicht passt, auf anderen Builds tut er also nichts Sinnvolles |
| **Runner** | Ein larp-basierter Runner: LarpCity (getestet mit CNF / LarpCity v1.2.6) oder [Vodka](https://github.com/Viztay/vodka-Copia) (getestet mit 0.4.14) |
| **[VISE](https://github.com/letilav0/VISE)** | Empfohlen **0.5.0** oder neuer: damit gibt es die ExtendedShops-Zeile im Pause-Menü des Spiels. Mit 0.4.0 lädt der Mod auch noch, das Menü öffnet sich dann nur über vise-menu. Das Setup-Programm kann VISE für dich installieren |
| **Optional** | `vise-menu.asi` (gehört zu VISE): dessen <kbd>F4</kbd>-Menü hat ebenfalls einen Eintrag, der das Menü des Mods öffnet |
| **Speicherplatz** | Für die Umwandlung: Platz für die angepassten Kopien (das Menü zeigt die Größe pro Art vor dem Start) |

### Installieren

> [!TIP]
> **Am einfachsten:** `ExtendedShops-Setup-<version>.exe` aus dem [neuesten Release](https://github.com/iMex6K/ExtendedShops/releases/latest) starten. Es findet deine Runner-Ordner
> selbst (oder du wählst einen aus), sichert zuerst deine Spielstände, installiert auf Wunsch VISE, kopiert die
> Dateien, legt einen Uninstaller an und prüft danach den Ordner (VISE, die Dateien der Mod, bekannte störende Mods).
> Siehe [tools/installer](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md). Die Schritte unten sind dasselbe von Hand.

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
   bin\plugins\ExtendedShops\esconvert.exe       der Konverter, der Styles an deinen Körper anpasst
   bin\plugins\ExtendedShops\convert_models.txt  die Liste der Modelle, die er umwandelt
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

Das neue Setup-Programm starten; es behält deine Einstellungen und fragt nach, bevor es eine ältere Version über eine
neuere installieren würde. Von Hand: Spiel schließen und den `bin`-Ordner des Releases über die alten Dateien kopieren.
Mit `enable_plugin_watch = true` in der `vise.ini` geht das auch bei laufendem Spiel; VISE tauscht die Version dann aus.

> [!IMPORTANT]
> Die Item-Tabellen des Spiels werden nur einmal pro Sitzung erweitert, neue Styles und neue Menüpunkte aus einem
> Update brauchen also in jedem Fall einen Neustart.

### Deinstallieren

1. **Zuerst empfohlen:** im Spiel das Menü des Mods öffnen, auf **Help** gehen, für Jason und für Lucia
   **Remove all styles of the mod** benutzen und speichern, damit deine Spielstände keine NPC-Styles behalten, die das
   Spiel ohne den Mod nicht zeigen kann.
2. Spiel schließen und **Uninstall ExtendedShops** starten (in Windows unter *Installierte Apps* oder
   `bin\plugins\ExtendedShops\Uninstall ExtendedShops.exe`). Deine Einstellungen bleiben, wenn du nichts anderes
   wählst. Von Hand installiert: `bin\plugins\ExtendedShops.asi`, den Ordner `bin\plugins\ExtendedShops\`,
   `bin\scripts\ExtendedShops_pause_icon.luau` und den Ordner `bin\scripts\ExtendedShops\` löschen.
