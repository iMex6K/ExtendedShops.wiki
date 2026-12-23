<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Installation) · **Deutsch** · [Übersicht](Startseite)

<a name="installation"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-installation.de.jpg?v=5" alt="Installation" width="100%">

<p align="center">
  <a href="https://github.com/iMex6K/ExtendedShops/releases/latest"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/download.de.png" alt="Herunterladen" width="358"></a>
</p>

> [!IMPORTANT]
> **Download:** [**neuestes Release**](https://github.com/iMex6K/ExtendedShops/releases/latest). Nimm `ExtendedShops-Setup-<version>.exe` (empfohlen, installiert
> alles für dich). Die `ExtendedShops-<version>.zip` ist für die Installation von Hand;
> das Setup liegt auch darin.

> [!WARNING]
> **Sichere zuerst deine Speicherstände.** Das Setup kopiert deine Spielstände, bevor es den Mod installiert, siehe
> [Installieren](#installieren). Wenn du die Zip von Hand installierst, kopiere deine Spielstände vorher in einen
> anderen Ordner.

### Voraussetzungen

| | |
|---|---|
| **Spiel** | GTA VI, Xbox-Series-Build **1.0.2.1**. Auf anderen Builds funktioniert der Mod nicht: Er vergleicht vor jeder Änderung den Code des Spiels und lässt ihn unverändert, wenn er nicht übereinstimmt. Nur für den Einzelspieler |
| **Runner** | Ein larp-basierter Runner: LarpCity (getestet mit v1.4-rc.1) oder [Vodka](https://github.com/Viztay/vodka-Copia) (getestet mit 0.7.6). Das Setup findet auch andere larp-Forks und zeigt sie als ungetestet |
| **[VISE](https://github.com/letilav0/VISE)** | **0.9.7** oder neuer. Mit einem älteren VISE wird der Mod noch geladen, fordert dich aber bei jedem Spielstart auf, VISE zu aktualisieren. Das Setup-Programm installiert oder aktualisiert VISE für dich |
| **Andere Mod-Loader** | Der Mod ist nur mit VISE getestet. Andere Loader wie ViceHook (von Kerosene verwendet) sind ungetestet. Die Nutzung zusammen mit ExtendedShops geschieht auf eigene Gefahr und kann Fehler auslösen, zum Beispiel bei der Steuerung mit dem Controller |
| **Optional** | `vise-menu.asi` (gehört zu VISE): dessen <kbd>F4</kbd>-Menü hat einen Eintrag, der das Menü des Mods öffnet |
| **Speicherplatz** | Angepasste Kopien der NPC-Styles werden auf der Festplatte gespeichert. Bei **On demand** (Standard) sind das nur die Styles, die du trägst oder ansiehst. **All in advance** speichert alle Styles und braucht deutlich mehr Platz |

### Installieren

1. `ExtendedShops-Setup-<version>.exe` aus dem [neuesten Release](https://github.com/iMex6K/ExtendedShops/releases/latest) herunterladen und starten.
2. Deinen Runner auswählen. Das Setup durchsucht die üblichen Ordner. Einen anderen Ordner fügst du mit **Add folder**
   hinzu. Bei Vodka wählst du den Ordner mit `vodka.exe`.
3. Die Übersicht prüfen. Sie zeigt die anderen Mods im Ordner, ob sie mit ExtendedShops funktionieren, und alles, was
   die Installation verhindert: Das Spiel läuft noch, Schreibrechte fehlen, der Speicherplatz reicht nicht oder VISE
   ist zu alt.
4. **Install** drücken. Das Setup sichert deine Spielstände, installiert oder aktualisiert auf Wunsch VISE, kopiert die
   Dateien und legt einen Uninstaller an. Zum Schluss prüft es den Ordner.

<details>
<summary><b>Wo die Sicherungen liegen und was du tust, wenn keine Spielstände gefunden werden</b></summary>

- Die Sicherungen liegen in `%LOCALAPPDATA%\ExtendedShops\Save backups`; pro Spielstand-Ordner bleiben die neuesten
  drei. **Save backups** auf der letzten Seite des Setups öffnet den Ordner.
- Findet das Setup keine Spielstände, fragt es beim Klick auf Install nach ihrem Ordner. Tipp ihn ein, füg ihn ein oder
  wähl ihn mit **Browse** (den Ordner `data`, den Nummern-Ordner darin oder `saves` selbst). Du kannst auch ohne Sicherung
  installieren.
- **Set save folder** oder **Change save folder** in der Zeile eines Runners macht dasselbe, jederzeit. Das Setup merkt
  sich den Ordner.

</details>

<details>
<summary><b>Dein Runner steht nicht in der Liste</b></summary>

Für einen einzelnen Ordner nimm **Add folder**. Soll das Setup ihn jedes Mal finden, öffne **Runner settings
(runners.ini)** auf der Seite Runner folders, trag den Runner oder einen Suchordner ein, speichere und drück **Search
again**. [So funktioniert runners.ini](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer/README.md#finding-runners-runnersini) (englisch)

</details>

<details>
<summary><b>Von Hand installieren</b></summary>

1. Das neueste [Release](https://github.com/iMex6K/ExtendedShops/releases/latest) herunterladen (oder selbst bauen,
   siehe [Selbst bauen](Für-Modder#selbst-bauen)).
2. Den Inhalt des `bin`-Ordners in den `bin`-Ordner des Runners kopieren, dort, wo `vise.ini` liegt (bei Vodka der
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

**Erster Start:** Der Mod fragt, wie du spielen willst (siehe [Deine Wahl](Voreinstellungen)), und schreibt seine
Einstellungen in `bin\plugins\ExtendedShops\ExtendedShops.ini`. Dann zu einem Friseur, Haarsalon, Nagelstudio,
Tattoostudio oder Kleidungsgeschäft gehen. NPC-Styles werden geladen, wenn der Shop sie zeigt, deshalb kann es einige
Sekunden dauern, bis ein neuer Tab vollständig ist.

> [!TIP]
> Wenn der Mod im Spiel nicht erscheint, siehe [Hilfe bei Problemen](Hilfe-bei-Problemen).

> [!NOTE]
> **Virenscanner-Warnungen.** Einzelne Scanner schlagen bei `ExtendedShops-Setup-<version>.exe` und beim Uninstaller
> an. Bei unserer letzten Prüfung waren das Microsoft Defender (ein Machine-Learning-Treffer, der Name endet auf
> `!ml`), SecureAge und Skyhigh. Alle Treffer waren heuristisch: Der Scanner bewertet, wie sich ein Programm verhält,
> und hat keine bekannte Schadsoftware erkannt. Das Setup enthält andere Programme, schreibt sie in deinen
> Runner-Ordner und kann VISE von GitHub laden, und der Uninstaller löscht sich am Ende selbst. Außerdem ist es nicht
> signiert, deshalb kann Windows SmartScreen vor dem Start nachfragen.
>
> Du kannst es selbst prüfen: Der [Quellcode](https://github.com/iMex6K/ExtendedShops/blob/main/tools/installer) liegt hier, [GitHub
> Actions](https://github.com/iMex6K/ExtendedShops/blob/main/.github/workflows/release.yml) baut daraus die Release-Dateien, die Release-Seite zeigt zu jeder Datei
> ihre SHA-256, und die Release-Notes verlinken die VirusTotal-Ergebnisse. Wenn du das Setup nicht starten möchtest,
> installiere den Mod von Hand aus der Zip. Sie enthält dieselben Dateien.

### Aktualisieren

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/update-popup.jpg?v=2" alt="Das Update-Fenster des Mods beim Spielstart" width="100%"><br>
  <sub>Das Update-Fenster des Mods beim Spielstart</sub>
</p>

**Im Spiel:** Wenn ein neueres Release verfügbar ist, zeigt der Mod beim Spielstart dieses Fenster.

| Knopf | Was er macht |
|---|---|
| **Start update** | Lädt das Setup von GitHub, prüft seine SHA-256, sichert deine Dateien nach `plugins\ExtendedShops\update\backup-<Version>\` und installiert |
| **Later** | Fragt beim nächsten Start wieder |
| **Open changelog** | Zeigt im Vollbild, was neu ist. <kbd>X</kbd> / <kbd>□</kbd> oder <kbd>Tab</kbd> öffnet die Release-Seite |

- Manche Updates werden bei laufendem Spiel installiert. Wenn das Release einen Neustart braucht oder VISEs
  Plugin-Watch aus ist, wird das Update installiert, nachdem du das Spiel geschlossen hast. Währenddessen ist oben am
  Bildschirm ein kleines Fenster zu sehen. Starte das Spiel erst wieder, wenn es verschwunden ist. Startest du das
  Spiel früher, wird das Update beim nächsten Schließen installiert.
- Schlägt die Installation fehl, werden die vorherigen Dateien wiederhergestellt.
- Dieselben Knöpfe gibt es auf der Menüseite **Settings** unter Updates. Die [Schalter](Einstellungen#schalter) heißen
  `check_updates`, `update_check_minutes` und `auto_update`. Ein Update wird nur installiert, wenn du es bestätigst.

**Mit dem Setup:** Starte es noch einmal. Es behält deine Einstellungen, bietet zuerst an, sich selbst zu
aktualisieren, und fragt nach, bevor es eine ältere Version über eine neuere legt.

**Von Hand:** Spiel schließen und den `bin`-Ordner des Releases über die alten Dateien kopieren.

> [!IMPORTANT]
> Neue Styles und neue Menüpunkte brauchen immer einen Neustart, weil sich die Item-Tabellen des Spiels nur einmal pro
> Sitzung erweitern lassen.

<details>
<summary><b>Den Mod bei laufendem Spiel austauschen, und Versionsnummern</b></summary>

Mit `enable_plugin_watch = true` in der `vise.ini` kannst du `ExtendedShops.asi` bei laufendem Spiel ersetzen, und
VISE lädt die neue Version. Dein Shop-Besuch läuft weiter: Gerade gekauftes Make-up behält sein Häkchen und **Remove
Makeup**, nicht gekaufte Vorschauen werden entfernt, und die Styles der anderen Figur behalten Namen und Badges. Ein
offenes Shop-Menü wird nicht aktualisiert. Verlasse den Shop und betritt ihn wieder.

Versionsnummern folgen [Semantic Versioning](https://semver.org), `MAJOR.MINOR.PATCH`: Die letzte Zahl steigt bei
Fehlerbehebungen, die mittlere bei neuen Funktionen, die erste bei Änderungen, die nicht mit früheren Versionen
kompatibel sind. Ein Testbuild trägt die Nummer des kommenden Releases und eine Build-Nummer, etwa `1.1.0-dev.51`, und
gilt als älter als dieses Release. Update-Prüfung und Setup bieten nur Releases an, nie Testbuilds.

</details>

### Deinstallieren

1. **Zuerst empfohlen:** im Spiel das Menü des Mods öffnen, auf **Styles** gehen und für Jason und für Lucia **Remove
   all styles of the mod** benutzen. Das zieht auch NPC-Kleidung aus und ersetzt sie durch Kleidung des Spiels, die du
   besitzt. Kann ein Teil nicht ersetzt werden, erscheint eine Meldung. Danach das Spiel speichern. NPC-Styles und
   NPC-Kleidung, die noch in einem Spielstand stehen, kann das Spiel ohne den Mod nicht zeigen.
2. Spiel schließen und **Uninstall ExtendedShops** starten (in Windows unter *Installierte Apps* oder
   `bin\plugins\ExtendedShops\Uninstall ExtendedShops.exe`). Es sichert zuerst deine Spielstände. Deine Einstellungen
   und angepassten Styles bleiben erhalten, wenn du nichts anderes wählst. Nach einer Installation von Hand:
   `bin\plugins\ExtendedShops.asi`, den Ordner `bin\plugins\ExtendedShops\`,
   `bin\scripts\ExtendedShops_pause_icon.luau` und den Ordner `bin\scripts\ExtendedShops\` löschen.
