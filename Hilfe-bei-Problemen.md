<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Troubleshooting) · **Deutsch** · [Übersicht](Startseite)

<a name="hilfe"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-troubleshooting.de.jpg?v=5" alt="Hilfe bei Problemen" width="100%">

### Der Mod startet nicht

1. Öffne `vise.log` im `bin`-Ordner des Runners (bei Vodka neben `vodka.exe`). Dort stehen die Plugins, die VISE geladen
   hat.
2. Gibt es keine `vise.log`, ist VISE in diesem Runner nicht installiert. Starte das Setup noch einmal und wähle die
   Installation von VISE.
3. Steht `ExtendedShops.asi` nicht in der Liste, liegt der Mod im falschen Ordner. Verschiebe ihn in den Ordner
   `plugins` neben der `vise.ini`.
4. Steht er in der Liste, funktioniert aber nicht, prüfe den Build des Spiels. Der Mod läuft nur auf 1.0.2.1.

### Das Setup findet deinen Runner nicht

Drück **Add folder** und wähl den Ordner mit dem Programm des Runners, bei Vodka den mit `vodka.exe`. AmericasLauncher
legt seine Runner in `%LOCALAPPDATA%\AmericasLauncher\sources\` ab; hat er Vodka selbst gebaut, liegt das Programm im
Unterordner `target\release`.

### ExtendedShops fehlt im Pause-Menü

Öffne das Menü mit <kbd>Strg</kbd> + <kbd>M</kbd> oder <kbd>R3</kbd> + Steuerkreuz rechts. Die Zeile im Pause-Menü braucht
VISE 0.9.7 oder neuer.

### Shops und Styles

| Was du siehst | Was du tun kannst |
|---|---|
| Ein Tab ist leer oder kurz | NPC-Styles werden geladen, wenn der Shop sie zeigt. Warte einige Sekunden, schließe dann das Menü und öffne es wieder |
| Keine NPC-Kleidung im Laden | NPC-Kleidung hängt an den Ständern bei den Teilen des Ladens, siehe [Wo du NPC-Kleidung findest](NPC-Kleidung-Staender). Prüfe, ob **NPC clothing** an ist (Menüseite **Shops**) und dass Wardrobe Studio nicht geladen ist |
| Ein Shop hat nur einen Teil der Styles | In der Voreinstellung Immersive hat jeder Shop sein eigenes Sortiment. Schalte auf der Seite **Shops** **Everything in every shop** ein |
| Ein Style schwebt oder sitzt an der falschen Stelle | Prüfe, ob **Fit NPC styles** an ist; die Voreinstellung Lite schaltet es aus. Passt der Style trotzdem nicht, melde ihn im Shop mit <kbd>Strg</kbd> + <kbd>Umschalt</kbd> + <kbd>C</kbd> oder <kbd>R3</kbd> + Steuerkreuz runter. Der Mod passt ihn dann neu an |

### Deine Figur

| Was du siehst | Was du tun kannst |
|---|---|
| Ein gekaufter Style ist weg | Wahrscheinlich hat ein anderer Mod ihn durch einen eigenen Style ersetzt. Der gekaufte Style gehört dir weiter. Ziehe ihn in einem Shop wieder an |
| Angepasste Styles sind nach einem Absturz aus | Der Mod schaltet sie aus, wenn das Spiel beim Laden eines angepassten Styles abstürzt. Um sie wieder einzuschalten, öffne die Menüseite **Fit NPC styles** und drücke **Use fitted styles again** |
| Jason oder Lucia ist unsichtbar oder hat keinen Kopf | Warte nach dem Laden ein paar Sekunden. Ändert sich nichts, nimm **Repair invisible character** auf der Menüseite **Help** und speichere danach |
| Styles fehlen, seit der Mod weg ist | Ohne den Mod kann das Spiel NPC-Styles nicht zeigen. Installiere den Mod wieder, oder halte beim Entfernen die Reihenfolge unter [Deinstallieren](Installieren#deinstallieren) ein |

### Einen Spielstand zurückholen

1. Spiel schließen und `%LOCALAPPDATA%\ExtendedShops\Save backups` öffnen.
2. Den Ordner deines Runners öffnen, darin den Ordner mit dem gewünschten Datum. Die Datei `from.txt` darin nennt den
   ursprünglichen Ort der Spielstände.
3. Die aktuellen Spielstände an diesem Ort kopieren und dann durch die Sicherung ersetzen.

Besteht das Problem weiter, prüfe die [bekannten Probleme](Bekannte-Probleme) und [melde es](Fehler-melden).
