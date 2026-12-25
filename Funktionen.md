<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Features) · **Deutsch** · [Übersicht](Startseite)

<a name="funktionen"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-features.de.jpg?v=7" alt="Funktionen" width="100%">

### In den Shops

Der Mod ergänzt die Shop-Menüs des Spiels um eigene Tabs und Kacheln mit seinen Styles und seiner Kleidung.

| Shop | Was neu ist |
|---|---|
| **Friseur / Haarsalon** | Jede Frisur, jeder Bart, jede Farbe und jedes Make-up des Spiels, die NPC-Frisuren nach Länge und Art (Short ... Mohawk) und ein Tab **Variants**, NPC-Haarfarben nach Farbfamilie, NPC-Make-up, NPC-Bärte und -Schnurrbärte mit ihren Farben, ein Tab **Jason** bzw. **Lucia** für die Styles der anderen Figur, **Remove Mod Styles** in der Hauptliste |
| **Tattoostudio** | Jedes Tattoo, Piercing und Grillz, ein NPC-Tab für jede Tattoo-Zone und für Piercings, die Gang-Gesichtstattoos unter Kopf & Hals, NPC-Grillz, die Tattoos der anderen Figur, **Remove Mod Tattoos / Piercings / Grillz** neben Grillz |
| **Nagelstudio** | Jeder Nagel-Style, dazu die Tabs **Fingernails** und **Toenails** mit den NPC-Nägeln |
| **Kleidungsgeschäfte** | Die Kleidung, die nur NPCs tragen, an den Ständern ihrer Art, in allen ihren Farben (siehe [NPC-Kleidung](#npc-kleidung)) |

- **Volle Shop-Listen:** Jede Filiale verkauft alles, was irgendein Shop dieser Art verkauft. Mit
  `all_styles_everywhere=0` verkauft jeder Shop stattdessen einen eigenen, festen Teil der neuen Styles, wie im
  Originalspiel. Das lässt sich auf der Menüseite **Shops** für alle Shops, für eine Art Shop, für eine Kategorie oder
  für einen einzelnen Tab einstellen
- **Gesperrte Styles offen:** Styles, die ein Magazin, ein Story-Kapitel, eine Edition oder ein Pack voraussetzen,
  sind von Anfang an kaufbar
- **Styles beider Figuren:** Lucias Shops verkaufen auch Jasons Styles und Jasons Shops auch Lucias. Tabs, die nur der
  Shop der anderen Figur hat, kommen dazu: Lucia bekommt Bart und Rasur, Jason Make-up. Die Styles der anderen Figur
  stehen in einem eigenen Tab **Jason** oder **Lucia**
- **Kaufen:** Du bestätigst einen Kauf wie bei den Styles des Spiels. Danach zeigt die Kachel den Haken des Spiels,
  und der Style ist im Inventar und im Spielstand. Ein NPC-Style kostet so viel wie der Style des Spiels, auf dem er
  basiert. Die Preise lassen sich ausschalten
- **Speichern:** Gekaufte Styles werden wie die Artikel des Spiels gespeichert. Der Mod zieht sie nach dem Laden eines
  Spielstands und nach einem Figurenwechsel wieder an
- **Kamera:** Die Vorschau von NPC-Styles nutzt dieselbe Kamera und Pose wie die Styles des Spiels von derselben Art.
  Bei NPC-Tattoos kannst du mit <kbd>Bild auf</kbd> / <kbd>Bild ab</kbd> (Steuerkreuz hoch / runter) eine andere
  Kamera wählen. Der Mod speichert deine Wahl. In den Vorschauen von Kopf & Hals bindet <kbd>T</kbd> (<kbd>L3</kbd>)
  die Haare zurück, damit Gesicht, Hals und Ohren sichtbar sind
- **Frisuren-Varianten auf einer Kachel:** Frisuren mit demselben 3D-Modell teilen sich eine Kachel. V (Controller:
  View) wechselt zwischen den Varianten. Ist **Shop tiles** auf eine Reihe gestellt, geht das mit Steuerkreuz hoch /
  runter

### NPC-Styles

- **6.401 NPC-Styles als Shop-Artikel:** Frisuren, Bärte und Schnurrbärte, Haar- und Bartfarben, Make-up, Tattoos,
  Piercings, Nägel und Grillz, die das Spiel nur NPCs anzieht, jeweils neben den Artikeln derselben Art
- **Tabs:** NPC-Styles sind nach Art sortiert:

  | Wo | Tabs mit NPC-Styles |
  |---|---|
  | Friseur, Frisuren | **Short**, **Medium**, **Long**, **Braids**, **Buns**, **Ponytails**, **Dreads**, **Afro**, **Mohawk**, **Variants** |
  | Friseur, Haarfarben | **Blonde**, **Bleach Blonde**, **Platinum**, **Brown**, **Black**, **Red & Fantasy**, **Other Colors** |
  | Friseur, Bärte | Je ein Tab für Bärte und Schnurrbärte und für ihre Farben |
  | Friseur, Make-up | **Lipstick**, **Eyeshadow**, **Eyeliner**, **Blush**, **Brows**, **Lashes**, **Other Makeup**. Von jeder Art kannst du eins gleichzeitig tragen. In Brows und Lashes sind auch die Brauen und Wimpern aller NPCs |
  | Nagelstudio | **Fingernails**, **Toenails**. Beides geht gleichzeitig |
  | Tattoostudio, Tattoos | **NPCs** in jeder Zone |
  | Tattoostudio, Piercings | **Piercing Sets**, **Earrings**, **Nose Piercings**, **Lip Piercings**, **Brow Piercings**, **Other Piercings** |
  | Tattoostudio, Grillz | Ein Tab für die des Spiels und einer für die NPC-Grillz |

- **Grillz in mehr Farben:** jedes Grill-Design des Spiels (Panels, Bejeweled, Window Frame, Canine Panels, Gem
  Bejeweled, für Jason und Lucia) in White, Gunmetal, Orange, Pink, Cyan, Lime, Red und Beige, 80 Grillz, und 32
  zweifarbige (Gold mit farbigen Steinen, Weiß mit goldenen) im NPC-Tab der Grillz im Tattoostudio
- **Tab für Varianten:** NPC-Frisuren, die das 3D-Modell einer Frisur aus dem Shop nutzen, stehen im Tab **Variants**.
  Die anderen Tabs enthalten die Frisuren, die kein Shop des Spiels verkauft
- **Gang-Gesichtstattoos:** die Gesichtstattoos der NPCs im Tattoostudio unter Kopf & Hals
- **Namen, Logo und Badge:** Jeder NPC-Style hat einen Namen, zum Beispiel "Wavy Lob" oder "Tourist Lipstick". Seine
  Kachel zeigt das ExtendedShops-Logo, und wo das Spiel einen Pack-Namen zeigt, steht der Name des Mods. NPC-Piercings
  haben im Spiel kein Metall und wären im Studio schwarz. Der Mod macht sie silbern
- **Laden:** Das Spiel kann einen NPC-Style nur zeigen, solange ein NPC-Outfit geladen ist, das ihn enthält. Der Mod
  lädt dieses Outfit, sobald der Style im Shop gezeigt oder getragen wird. Dafür wird kein NPC erzeugt

<details>
<summary><b>In Zahlen</b></summary>

| | |
|---|---:|
| **NPC-Styles als neue Shop-Artikel** | **6.401** |
| &nbsp;&nbsp;Tattoos (einschließlich der Gang-Gesichtstattoos) | 3.009 |
| &nbsp;&nbsp;Frisuren | 1.290 |
| &nbsp;&nbsp;Bartfarben | 907 |
| &nbsp;&nbsp;Haarfarben | 376 |
| &nbsp;&nbsp;Piercings | 301 |
| &nbsp;&nbsp;Make-up | 219 |
| &nbsp;&nbsp;Nägel | 181 |
| &nbsp;&nbsp;Bärte und Schnurrbärte | 100 |
| &nbsp;&nbsp;Grillz | 18 |
| **Styles des Spiels in Shops, die sie vorher nicht hatten** (Styles der anderen Figur, Styles ohne Shop) | **1.337** |
| **Neu in den Shops, insgesamt** | **rund 7.700** |

Dazu jeder Magazin-, Kapitel-, Editions- und Pack-Style freigeschaltet, und die Brauen und Wimpern aller NPCs (371
Brauen, 37 Wimpern; `npc_brows=0` lässt sie weg). Frisuren mit demselben 3D-Modell teilen sich eine Kachel, deshalb
zeigen die Frisuren-Tabs weniger Kacheln als Styles.

**Vergleich mit den Styles des Spiels:** Wir haben 4.768 NPC-Styles mit den Styles des Spiels verglichen
([Style-Prüfung](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md); später ergänzte Frisuren sind nicht enthalten). **849 sind einzigartig**: Sie
haben ein 3D-Modell oder Texturen, die kein Style des Spiels hat. **383 sind Varianten**: Sie nutzen das Modell eines
Styles, den das Spiel verkauft, in anderer Farbe, anderem Muster oder Material. Die übrigen 3.536, vor allem Tattoos,
Make-up und Farben, ließen sich nicht vergleichen, weil ihr Aussehen nicht aus den Spieldateien hervorgeht. Die
vollständigen Listen stehen in [`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles).

</details>

### Passend für deinen Körper

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/shots/feat-same-hair.jpg?v=3" alt="Jason und Lucia mit derselben NPC-Frisur" width="100%"><br>
  <sub>Jason und Lucia mit derselben NPC-Frisur, jeweils an den eigenen Körper angepasst</sub>
</p>

Viele NPC-Frisuren, -Bärte, -Piercings und -Grillz sind für den Kopf eines bestimmten NPCs gemacht. An einem anderen
Kopf schweben sie oder sitzen an der falschen Stelle. Der Mod passt sie an Jasons und Lucias Kopf an und nutzt dafür
deine eigenen Spieldateien. Jason, Lucia und NPCs können denselben Style gleichzeitig tragen.

Die Menüseite **Fit NPC styles** hat einen Schalter, **Fit NPC styles**, und eine Auswahl, **When to fit**:

| When to fit | Was passiert |
|---|---|
| **On demand** (Standard, empfohlen) | Ein Style wird angepasst, wenn du ihn trägst oder im Shop ansiehst. Das dauert einige Sekunden. Bis der Style fertig ist, zeigt die Kachel "Being fitted to Jason" (oder Lucia) |
| **All in advance** | Jeder Style wird einmal im Hintergrund angepasst. Während du in einem Shop bist, pausiert das Anpassen. Nach einem Neustart des Spiels wird es fortgesetzt. Nach einem Update, das das Anpassen verbessert, läuft es noch einmal |

- **Gesichter anderer Mods:** Gibt ein anderer Mod Jason oder Lucia ein neues Gesicht, werden die Styles auch daran
  angepasst
- **Kleidung** ist von dieser Einstellung nicht betroffen. Wenn du [als andere Figur spielst](#play-as), wird deine
  Kleidung immer an deren Körper angepasst
- **Fit all again** (bei All in advance) passt alle Styles neu an. **Delete fitted files** löscht beim nächsten
  Spielstart alle angepassten Styles, auch die für andere Gesichter und Körper
- **Wenn ein Style trotzdem nicht passt,** melde ihn im Shop mit <kbd>R3</kbd> + Steuerkreuz runter oder
  <kbd>Strg</kbd> + <kbd>Umschalt</kbd> + <kbd>C</kbd>. Der Mod passt ihn dann auf vier verschiedene Arten neu an und
  nimmt das beste Ergebnis

<details>
<summary><b>Alle Styles vor dem Spielen anpassen</b></summary>

Auf einem langsameren PC dauert es lange, alle Styles anzupassen, und die Bildrate im Spiel sinkt. Du kannst die
Styles auch bei geschlossenem Spiel anpassen: mit **Fit NPC styles** auf der letzten Seite des Setups. Später öffnest
du diese Seite mit `ExtendedShops Converter.exe` oder `esconvert.exe` in `plugins\ExtendedShops\converter\`.

- Die Seite zeigt den Fortschritt und die Restzeit. Du kannst sie jederzeit schließen. Startest du das Spiel, bevor
  alles fertig ist, wird das Anpassen im Spiel fortgesetzt.
- Der Spielordner wird aus `game_folder.txt` gelesen (der Mod schreibt die Datei, während das Spiel läuft), aus
  `[Convert] game_folder=` oder an den üblichen Installationsorten gesucht. Mit **Game folder** wählst du einen
  anderen Ordner.
- Die Styles werden auch an Gesichter anderer Mods angepasst. Diese Gesichter stehen unter dem Runner, nachdem du sie
  einmal im Spiel benutzt hast.

</details>

<details>
<summary><b>Angepasste Styles sind nach einem Absturz aus</b></summary>

Stürzt das Spiel ab, während es einen angepassten Style lädt, werden die angepassten Styles beim nächsten Start
ausgeschaltet, und der Mod zeigt eine Meldung. Dasselbe passiert nach zwei Sitzungen hintereinander, die nicht normal
beendet wurden und für die der Mod keine Ursache gefunden hat. Mit **Use fitted styles again** auf der Seite **Fit NPC
styles** schaltest du sie wieder ein. Der Knopf ist nur zu sehen, solange sie aus sind. Auch die nächste Version des
Mods schaltet sie wieder ein. Nach jedem anderen Absturz bleiben sie an, und die Meldung nennt die Stelle des
Absturzes.

</details>

### NPC-Kleidung

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/npc-clothing.jpg?v=3" alt="NPC-Kleidung an einem T-Shirt-Ständer"><br><sub>NPC-Kleidung an einem T-Shirt-Ständer</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/npc-clothing-lucia.jpg?v=2" alt="NPC-Kleidung an einem von Lucias Ständern, hier als Jada Watts"><br><sub>NPC-Kleidung an einem von Lucias Ständern, hier als Jada Watts</sub></td>
  </tr>
</table>

- **Auswahl:** Die Kleidungsgeschäfte verkaufen über 27.800 Teile, die im Originalspiel nur NPCs tragen: 13.991 für
  Jason und 13.836 für Lucia. Jede Farbe und jedes Muster ist mitgezählt, identische Kopien nicht. Die Teile hängen an
  den Ständern bei der Kleidung des Ladens von derselben Art. [Wo du NPC-Kleidung findest](NPC-Kleidung-Staender)
  zeigt jeden Ständer und seine Läden
- **Farben:** Alle Farben eines Teils teilen sich eine Kachel. Ein Farbrad in der Ecke der Kachel bedeutet, dass es
  weitere Farben gibt. Mit <kbd>V</kbd> (Controller: View) wechselst du zwischen ihnen. Die Zeile unter dem Namen
  nennt die aktuelle Farbe
- **Kleiderschrank:** Gekaufte Teile werden mit dem Spielstand gespeichert und sind im Kleiderschrank und in Umkleiden
  verfügbar. Im Kleiderschrank hat jede Gruppe dafür ein eigenes Fach „ExtendedShops“, zum Beispiel unter Tops >
  Shirts
- **Läden:** Standardmäßig verkauft jeder Laden alle Teile für seine Ständer. Wenn du den Läden auf der Menüseite
  **Shops** ein eigenes Sortiment gibst, verkauft jeder Laden nur Teile, die zu seinem Stil passen; Uniformen und
  Arbeitskleidung gibt es dann in den Secondhandläden. Um NPC-Kleidung aus allen Läden zu entfernen, schalte **NPC
  clothing** aus
- **Preise** liegen im Preisbereich der Teile, die die Läden von derselben Art verkaufen, und richten sich nach den
  NPCs, die das Teil tragen. Kleidung reicher NPCs kostet fast so viel wie das teuerste Teil, Arbeitskleidung und
  Kleidung armer NPCs fast so wenig wie das billigste. Farben desselben Teils können verschieden viel kosten. Ohne
  Preise (Voreinstellung Lite) ist NPC-Kleidung kostenlos
- **Ausziehen:** Zieh ein anderes Teil an. **Remove all styles of the mod** im Menü des Mods zieht alle NPC-Teile aus
  und ersetzt sie durch Kleidung des Spiels, die du besitzt. Gekaufte NPC-Teile behältst du
- **Wardrobe Studio:** Solange Wardrobe Studio geladen ist, ist NPC-Kleidung deaktiviert. Bereits gekaufte Teile
  [können aus deinem Spielstand verloren gehen](Andere-Mods)
- **Darstellungsfehler:** Nicht jedes Teil wurde im Spiel geprüft. Wenn ein Teil falsch aussieht, [melde es
  bitte](Fehler-melden). Sammle dafür mehrere Teile mit Namen in einem Bericht

### Play as

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/play-as.jpg?v=3" alt="Die Seite Play as im Menü des Mods: die Liste der Story-Figuren" width="100%"><br>
  <sub>Die Seite Play as im Menü des Mods: die Liste der Story-Figuren</sub>
</p>

Du kannst als eine von über 200 Story-Figuren spielen. Für Jason stehen männliche Figuren zur Auswahl, für Lucia
weibliche.

- **Figur wählen:** Öffne die Menüseite **Play as** und wähle eine Figur. Um zurückzuwechseln, wähle Jason oder Lucia
  oben in der Liste. **Search** filtert die Liste nach Namen. Am Controller wählst du den Anfangsbuchstaben mit
  links / rechts
- **Was sich ändert:** Gesicht, Haut, Brauen und Wimpern. Ist **Body shape and height** an (Standard), ändert sich
  auch der Körper, und deine Kleidung wird an ihn angepasst
- **Was gleich bleibt:** Kleidung, Haare, gekaufte Styles, Waffen, Geld, Spielstand und Stimme. Deine Styles werden an
  das neue Gesicht angepasst
- **Nur Figuren, die du getroffen hast (Only characters you have met):** Ist diese Einstellung an, enthält die Liste
  nur Figuren, die du in der Story schon getroffen hast. Kommt eine neue Figur dazu, erscheint eine Meldung. In der
  Voreinstellung Immersive ist sie an, in den anderen aus
- Deine Wahl wird pro Spielstand gespeichert, für Jason und Lucia getrennt
- **Andere Mods:** Play as ist deaktiviert, solange Protagonist Swap oder Modmee geladen ist. Die Seite zeigt dann,
  welcher Mod der Grund ist. Neben [Kerosene](Mit-Kerosene) funktioniert es, Kerosenes Körper-Regler haben dann aber
  kaum oder keine Wirkung

### Zufalls-Look

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/random-panel.jpg?v=3" alt="Das Zufalls-Look-Panel" width="100%">

- **Funktion:** Der Zufalls-Look gibt deiner Figur eine zufällige Kombination aus allen Styles des Spiels. Das ist
  kostenlos. Dein eigener Look wird vorher gespeichert und wiederhergestellt, wenn du den Modus verlässt
- **Öffnen:** Drücke <kbd>R3</kbd> + Steuerkreuz hoch oder <kbd>Strg</kbd> + <kbd>R</kbd>, oder nutze das Menü des
  Mods. <kbd>B</kbd> / <kbd>Esc</kbd> beendet den Modus
- **Steuerung:** Wähle eine Zeile mit Steuerkreuz oder Pfeiltasten, ändere ihren Wert mit links / rechts und bestätige
  mit <kbd>A</kbd> / <kbd>Enter</kbd>. <kbd>R3</kbd> + Steuerkreuz runter oder <kbd>H</kbd> blendet das Panel für
  Screenshots aus
- **Fokus-Modus:** Der Mod nutzt <kbd>R3</kbd> (oder die Halte-Taste, die du eingestellt hast) nur zusammen mit einer
  Steuerkreuz-Taste. Der Fokus-Modus (<kbd>L3</kbd> + <kbd>R3</kbd>) funktioniert wie gewohnt

<details>
<summary><b>Alle Zeilen des Panels</b></summary>

| Zeile | Was sie macht |
|---|---|
| **Randomize** | Ein neuer Look. Ist **Loop** gesetzt (alle 3 bis 30 Sekunden), startet und stoppt die Zeile stattdessen die Schleife |
| **Previous look**, **Save this look** | Kehrt zum vorherigen Look zurück oder speichert den aktuellen Look |
| **Randomizes** | Was ein neuer Look ändert: Everything, Hair, Hair color, Beard, Beard color, Makeup, Tattoos, Piercings, Grillz oder Brows |
| **Underwear** | Zeigt den Look in Unterwäsche: ein Set aus dem Studio oder ein eigenes |
| **Camera** | Free (die Kamera des Spiels) oder eine feste Ansicht für Screenshots: Auto, Face, Upper body, Full body, Back, Left side, Right side |
| **Only ES styles** | Nutzt nur die Styles, die ExtendedShops hinzufügt |
| **Style** | **Random** (Standard: jeder neue Look nimmt einen anderen Stil) oder einer von 15 Stilen: Clean, Natural, Balanced, Glam, Bold, Inked, Punk, Wild, Gang, 80s, Hip-hop, Rockabilly, Raver, Biker, Max ink. Aufgeklappt zeigt die Zeile, was der Stil setzt, und jeder Wert lässt sich ändern: Tattoos, Face tattoos, Piercings, Brows (wie oft ein Look andere Brauen statt der eigenen bekommt), Makeup (wie oft ein Look Make-up bekommt) mit einer Chance für jede Make-up-Art des Friseurs (Lipstick, Eyeshadow, Eyeliner, Blush, Brow makeup, Lashes, Other makeup; höchstens eins pro Art, sie kombinieren sich), Grillz, Hair length (Any, Short, Medium, Long; für Männer und Frauen getrennt; bei Any bekommen Männer meist kurze oder mittlere Haare und selten lange), Women's hair (nur solange du einen Mann spielst, standardmäßig aus: On gibt Männern auch die NPC-Frisuren, die für Frauen gemacht sind) und Dreads (Allowed, None, Only dreads) |
| **Categories** | Welche Arten "Everything" ändert: Haare, Bart, Make-up, jede Tattoo-Zone, Piercings, Grillz. <kbd>X</kbd> / <kbd>Entf</kbd> auf einer Kategorie nimmt sie sofort ab |
| **More** | **Better randomness**: Ein Style wird in den nächsten 10 bis 20 Looks nicht noch einmal verwendet. Außerdem kannst du den getragenen Bikini als eigenes Set speichern |

</details>

### Mod-Styles wieder entfernen

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-styles.jpg?v=2" alt="Die Seite Styles im Menü des Mods: Styles abnehmen, sortieren, den Zufalls-Look starten" width="100%"><br>
  <sub>Die Seite Styles im Menü des Mods: Styles abnehmen, sortieren, den Zufalls-Look starten</sub>
</p>

Auf der Menüseite **Styles** nimmst du alle Styles des Mods oder alle Styles einer Art ab, ohne einen Shop zu
besuchen. Auch die Shops haben dafür Menüpunkte. `remove_entry=0` entfernt diese Menüpunkte ab dem nächsten
Spielstart:

| Shop | Menüpunkt | Nimmt ab |
|---|---|---|
| Friseur / Haarsalon | **Remove Mod Styles**, in der Hauptliste | je Kachel eine Art: **Remove Mod Hairstyles**, **Remove Mod Beards**, **Remove Mod Make-up** (Make-up und Brauen) |
| Tattoostudio | **Remove Mod Tattoos**, **Remove Mod Piercings**, **Remove Mod Grillz**, neben Grillz | je eine Art; Tattoos und Piercings haben eine zweite Kachel, die **alle** abnimmt, auch die des Spiels |
| Nagelstudio | **Remove Mod Nails**, ein Tab | Nägel |

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/remove-makeup.jpg?v=2" alt="Remove Mod Make-up beim Friseur" width="100%"><br>
  <sub>Remove Mod Make-up beim Friseur</sub>
</p>

Markiere eine Kachel, um deine Figur in der Vorschau ohne diese Styles zu sehen. Kaufe sie (kostenlos), um die Styles
abzunehmen.

Das **Remove Makeup** des Spiels beim Friseur gilt immer für einen Make-up-Tab. Es wird in einem Tab (Lipstick,
Eyeshadow, ...) angezeigt, solange du ein Make-up dieses Tabs trägst, und nimmt nur dieses Make-up ab.

<details>
<summary><b>Was genau abgenommen wird</b></summary>

NPC-Styles werden abgenommen und aus der Liste des Mods für diese Figur entfernt. Das gilt auch für NPC-Styles, die
der Mod nicht verzeichnet hat, zum Beispiel aus einem älteren Spielstand. Styles der anderen Figur werden abgenommen,
bleiben aber in deinem Inventar. Die Styles des Spiels für deine eigene Figur nimmt nur die zweite Kachel im
Tattoostudio ab (**Remove All Tattoos**, **Remove All Piercings**). Du behältst sie.

</details>
