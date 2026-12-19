<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Features) · **Deutsch** · [Übersicht](Startseite)

<a name="funktionen"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-features.de.jpg" alt="Funktionen" width="100%">

### In den Shops

In den Shop gehen, hinsetzen und stöbern. Alles, was du kaufst, steckt in den normalen Shop-Menüs, und neue Tabs und
Kacheln sehen aus wie die des Spiels.

| Shop | Was neu ist |
|---|---|
| **Friseur / Haarsalon** | Jede Frisur, jeder Bart, jede Farbe und jedes Make-up des Spiels, die NPC-Frisuren nach Länge und Art (Short ... Mohawk) und ein Tab **Variants**, NPC-Haarfarben nach Farbfamilie, NPC-Make-up, NPC-Bärte und -Schnurrbärte mit ihren Farben, ein Tab **Jason** bzw. **Lucia** für die Styles der anderen Figur, **Remove Mod Styles** in der Hauptliste |
| **Tattoostudio** | Jedes Tattoo, Piercing und Grillz, ein NPC-Tab für jede Tattoo-Zone und für Piercings, die Gang-Gesichtstattoos unter Kopf & Hals, NPC-Grillz, die Tattoos der anderen Figur, **Remove Mod Tattoos / Piercings / Grillz** neben Grillz |
| **Nagelstudio** | Jeder Nagel-Style, dazu die Tabs **Fingernails** und **Toenails** mit den NPC-Nägeln |

- **Volle Shop-Listen:** jede Filiale bietet alles, was irgendein Shop dieser Art verkauft. Oder, wenn du willst,
  Shops mit eigenem Sortiment wie im Originalspiel (`all_styles_everywhere=0`): jeder verkauft seinen eigenen, festen
  Teil der neuen Styles, und eine andere Filiale desselben Shops hat andere
- **Gesperrte Styles offen:** Styles, die ein Magazin, ein Story-Kapitel, eine Edition oder ein Pack brauchen, sind
  sofort kaufbar
- **Styles beider Figuren:** Jasons Styles in Lucias Shops und umgekehrt, mit den Tabs, die nur der Shop der anderen
  Figur hat (Lucia bekommt Bart und Rasur, Jason Make-up), und einem eigenen Tab **Jason** / **Lucia** pro Reihe,
  damit die Styles der anderen Figur nicht zwischen deinen eigenen landen
- **Gekauft wie die Styles des Spiels:** ein Kauf braucht deinen Bestätigen-Druck, die Kachel bekommt den Haken des
  Spiels, und der Style landet im Inventar und im Spielstand. NPC-Styles kosten so viel wie der spieleigene Style, auf
  dem sie aufsetzen (oder nichts, wenn du willst)
- **Dein Look bleibt:** gekaufte Styles stehen wie die Items des Spiels im Spielstand, und der Mod zieht sie nach dem
  Laden eines Spielstands und nach einem Figurenwechsel wieder an
- **Passende Kamera und Optik:** NPC-Styles bekommen Kamera und Pose der Styles ihrer Art. Bei einem NPC-Tattoo kannst
  du mit <kbd>Bild auf</kbd> / <kbd>Bild ab</kbd> (Steuerkreuz hoch / runter) eine andere Kamera wählen, und der Mod
  merkt sich deine Wahl. In den Vorschauen von Kopf & Hals bindet <kbd>T</kbd> (<kbd>L3</kbd>) die Haare zurück, damit
  Gesicht, Hals und Ohren zu sehen sind
- **Frisuren-Varianten auf einer Kachel:** Frisuren mit demselben 3D-Modell liegen auf einer Kachel; Steuerkreuz
  hoch / runter wechselt zwischen den Varianten

### NPC-Styles

- **5.171 NPC-Styles als Shop-Artikel:** Frisuren, Bärte und Schnurrbärte, Haar- und Bartfarben, Make-up, Tattoos,
  Piercings, Nägel und Grillz, die das Spiel nur NPCs anzieht, jeweils neben den Artikeln derselben Art
- **NPC-Tabs pro Art:** die NPC-Frisuren stehen beim Friseur in **Short**, **Medium**, **Long**, **Braids**,
  **Buns**, **Ponytails**, **Dreads**, **Afro** und **Mohawk**, NPC-Bärte und -Schnurrbärte (und ihre Farben) haben je
  einen Tab, NPC-Haarfarben einen pro Farbfamilie (**Blonde**, **Bleach Blonde**, **Platinum**, **Brown**, **Black**,
  **Red & Fantasy**, **Other Colors**), NPC-Make-up einen Tab pro Art, je eins pro Art gleichzeitig tragbar (**Lipstick**, **Eyeshadow**, **Eyeliner**,
  **Blush**, **Brows**, **Lashes**, **Other Makeup**; Brows und Lashes enthalten auch die Brauen und Wimpern aller NPCs). Das Nagelstudio hat **Fingernails** und **Toenails**, beide gleichzeitig tragbar, das
  Tattoostudio **Piercing Sets**, **Earrings**, **Nose Piercings**, **Lip Piercings**, **Brow Piercings** und **Other Piercings**, jede Tattoo-Zone
  einen Tab **NPCs**. Facial Hair Color und Grillz, im Spiel Listen ohne Tabs, bekommen einen Tab für die Artikel des
  Spiels und einen für die NPC-Styles
- **Grillz in mehr Farben:** jedes Grill-Design des Spiels (Panels, Bejeweled, Window Frame, Canine Panels, Gem
  Bejeweled, für Jason und Lucia) in White, Gunmetal, Orange, Pink, Cyan, Lime, Red und Beige, 80 Grillz im NPC-Tab
  der Grillz im Tattoostudio
- **Tab für Varianten:** NPC-Frisuren, die das 3D-Modell einer Frisur aus dem Shop nutzen, stehen in einem Tab
  **Variants** hinter den Tabs nach Haarart, so zeigen diese die Frisuren, die nur der Mod bringt
- **Gang-Gesichtstattoos:** die Gesichtstattoos der NPCs im Tattoostudio unter Kopf & Hals
- **Namen, Logo und Badge:** NPC-Styles bekommen lesbare Namen ("NPC Hairstyle 12"), das ExtendedShops-Logo auf der
  Kachel statt eines leeren Bildes und den Mod-Namen dort, wo das Spiel einen Pack-Namen zeigt, so erkennst du sie
  immer. NPC-Piercings, die das Spiel ohne Metall lässt (das Studio zeigt sie schwarz), sind silbern wie die meisten
  Piercings aus dem Studio
- **Geladen, wenn gebraucht:** das Spiel hat einen NPC-Style nur, solange ein NPC-Outfit damit geladen ist. Sobald ein
  Style im Shop gezeigt oder getragen wird, lädt der Mod ein Outfit eines NPC-Modells, das ihn mitbringt (dafür wird
  kein NPC erzeugt)

<details>
<summary><b>In Zahlen</b></summary>

| | |
|---|---:|
| **NPC-Styles als neue Shop-Artikel** | **5.171** |
| &nbsp;&nbsp;Tattoos (einschließlich der Gang-Gesichtstattoos) | 1.759 |
| &nbsp;&nbsp;Frisuren | 1.290 |
| &nbsp;&nbsp;Bartfarben | 907 |
| &nbsp;&nbsp;Haarfarben | 376 |
| &nbsp;&nbsp;Piercings | 301 |
| &nbsp;&nbsp;Make-up | 219 |
| &nbsp;&nbsp;Nägel | 201 |
| &nbsp;&nbsp;Bärte und Schnurrbärte | 100 |
| &nbsp;&nbsp;Grillz | 18 |
| **Styles des Spiels in Shops, die sie vorher nicht hatten** (Styles der anderen Figur, Styles ohne Shop) | **1.337** |
| **Neu in den Shops, insgesamt** | **rund 6.500** |

Dazu jeder Magazin-, Kapitel-, Editions- und Pack-Style freigeschaltet, und die Brauen und Wimpern aller NPCs (371 Brauen,
37 Wimpern; `npc_brows=0` lässt sie weg).
Frisuren mit demselben 3D-Modell liegen im Shop auf einer Kachel, die Frisuren-Tabs zeigen also weniger Kacheln als
Styles.

**Wie neu sind die NPC-Styles?** Wir haben 4.768 davon mit den Styles des Spiels verglichen
([Style-Prüfung](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md); die seitdem ergänzten Frisuren fehlen dort noch): **849 sind
einzigartig**, mit einem 3D-Modell oder Texturen, die kein Style des Spiels hat, und **383 sind Varianten**, die das
Modell eines Styles aus dem Shop in anderer Farbe, Musterung oder anderem Material nutzen. Bei den übrigen 3.536, vor
allem Tattoos, Make-up und Farben, verraten die Spieldateien es nicht, weil ihr Aussehen am Namen des Kits hängt. Die
vollständigen Listen stehen in [`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles).

</details>

### Passend für deinen Körper

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/shots/feat-same-hair.jpg" alt="Jason und Lucia mit derselben NPC-Frisur" width="100%"><br>
  <sub>Jason und Lucia mit derselben NPC-Frisur, jeweils an den eigenen Körper angepasst</sub>
</p>

- **Jeder Körper seine eigene Kopie:** ein Style, der an den anderen Körper angepasst wurde, wird ein eigenes Modell.
  Jason, Lucia und NPCs können dieselbe Frisur, denselben Bart, dieselben Brauen oder Wimpern zugleich tragen, und
  jeder zeigt die Fassung für seinen Körper. Mit "Styles other than clothes: All in advance" passt ein Update mit neuen
  Kopien sie einmal im Hintergrund nach
- **NPC-Styles anpassen (Fit NPC styles):** viele NPC-Frisuren, -Bärte, -Piercings und -Grillz sind nur für einen Kopf
  gemacht und würden an der anderen Figur schweben oder falsch sitzen. Der Mod formt sie aus deinen eigenen
  Spieldateien auf Jasons und Lucias Kopf um. Kleidung gehört nicht dazu: spielst du als andere Figur, wird deine
  Kleidung von selbst an deren Körper angepasst
- **Zwei Einstellungen:** Mod-Menü > Fit NPC styles hat einen Schalter **Fit NPC styles** (an oder aus) und eine
  Auswahl, **Styles other than clothes**: On demand oder All in advance. Um alles andere (welche Arten, Gesichter
  anderer Mods, das eigene Modell des Spiels für deinen Körper, den Spielordner) kümmert sich der Mod selbst. **Fit all
  again** (bei All in advance) und **Delete fitted files** sind die einzigen Knöpfe
- **On demand (empfohlen, Standard):** der Style, den deine Figur trägt, und der Style, den du dir im Shop ansiehst,
  werden dann angepasst, in wenigen Sekunden. Die Kachel im Shop sagt "Being fitted to Jason" (oder Lucia) und zeigt
  den angepassten Style von selbst, sobald er fertig ist
- **All in advance:** jeder Style wird einmal angepasst, im Hintergrund mit niedriger Priorität; nach einem Neustart
  geht es dort weiter, wo es aufgehört hat, und nach einem Update, das das Anpassen verbessert, läuft es noch einmal.
  Solange du in einem Shop bist, wartet das Anpassen, damit der Shop flüssig läuft; danach geht es weiter
- **Gesichter anderer Mods:** gibt ein anderer Mod Jason oder Lucia ein anderes Gesicht, werden die Styles von selbst
  auch an dieses Gesicht angepasst: bei On demand die getragenen und angesehenen, bei All in advance alle
- **Anpassen vor dem Spielen:** auf einem langsameren PC dauert das Anpassen aller Styles lange und kostet das Spiel
  Bilder. Die letzte Seite des Setups hat "Fit NPC styles" mit denselben zwei Einstellungen; bei All in advance kann sie dort
  alle Styles anpassen (freiwillig). Später öffnet `ExtendedShops Converter.exe` in
  `plugins\ExtendedShops\converter\` (oder ein Doppelklick auf `esconvert.exe` dort) dieselbe Seite. Sie zeigt den
  Fortschritt und die Restzeit. Du kannst sie jederzeit schließen, und startest du das Spiel während des Anpassens,
  übernimmt das Spiel an derselben Stelle. Den Spielordner kennt sie vom Mod (er notiert ihn in `game_folder.txt`,
  wenn das Spiel läuft), aus `[Convert] game_folder=` oder den üblichen Installationsorten; "Game folder" auf der Seite
  wählt ihn von Hand. Gesichter, die ein anderer Mod Jason oder Lucia gegeben hat, stehen darunter, sobald das Spiel
  sie einmal gesehen hat, und werden mit angepasst
- **Falschen Style melden:** ein Style, der noch falsch aussieht, lässt sich im Shop melden (<kbd>R3</kbd> +
  Steuerkreuz runter oder <kbd>Strg</kbd> + <kbd>Umschalt</kbd> + <kbd>C</kbd>); er wird dann sorgfältiger neu angepasst
- **Nach einem Absturz:** stürzt das Spiel ab, während es einen umgewandelten Style lädt, schaltet der nächste Start
  die umgewandelten Styles für diese Mod-Version ab und sagt das im kleinen Fenster. Wieder einschalten im
  Mod-Fenster unter Fit NPC styles, "Use fitted styles again" (nur dann zu sehen); die nächste Mod-Version schaltet sie
  auch wieder ein. Ein Absturz an anderer Stelle lässt sie an, und das Fenster sagt, wo er passiert ist

### Zufalls-Look

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/random-panel.jpg" alt="Das Zufalls-Look-Panel" width="100%">

- **Ein neuer Look auf Knopfdruck,** aus allen Styles des Spiels, kostenlos. Dein eigener Look wird vorher gesichert
  und kommt zurück, wenn du den Modus verlässt
- **Öffnen** mit <kbd>R3</kbd> + Steuerkreuz hoch, <kbd>Strg</kbd> + <kbd>Umschalt</kbd> + <kbd>R</kbd> oder aus dem
  Menü des Mods. <kbd>B</kbd> / <kbd>Esc</kbd> beendet ihn
- **Bewegen** mit Steuerkreuz oder Pfeiltasten, Wert ändern mit links / rechts, bestätigen mit <kbd>A</kbd> /
  <kbd>Enter</kbd>. <kbd>R3</kbd> + Steuerkreuz runter oder <kbd>H</kbd> blendet das Panel für Screenshots aus
- **Die Halte-Taste bleibt beim Spiel:** <kbd>R3</kbd> (oder die Halte-Taste, die du eingestellt hast) gehört dem Mod
  nur zusammen mit einer Steuerkreuz-Taste einer Kombination, der Fokus-Modus (<kbd>L3</kbd> + <kbd>R3</kbd>) geht also
  wie gewohnt (behoben in 1.1.0)

<details>
<summary><b>Alle Zeilen des Panels</b></summary>

| Zeile | Was sie macht |
|---|---|
| **Randomize** | Ein neuer Look. Ist **Loop** gesetzt (alle 3 bis 30 Sekunden), startet und stoppt die Zeile stattdessen die Schleife |
| **Previous look**, **Save this look** | Einen Look zurück, oder den Look behalten, der dir gefällt |
| **Randomizes** | Was ein neuer Look ändert: Everything, Hair, Hair color, Beard, Beard color, Makeup, Tattoos, Piercings, Grillz oder Brows |
| **Underwear** | Zeigt den Look in Unterwäsche: ein Set aus dem Studio oder ein eigenes |
| **Camera** | Free (die Kamera des Spiels) oder eine feste Ansicht für Screenshots: Auto, Face, Upper body, Full body, Back, Left side, Right side |
| **Only ES styles** | Nur die Styles, die ExtendedShops bringt, keine des Spiels |
| **Style** | **Random** (Standard: jeder neue Look nimmt einen anderen Stil) oder einer von 15 Stilen: Clean, Natural, Balanced, Glam, Bold, Inked, Punk, Wild, Gang, 80s, Hip-hop, Rockabilly, Raver, Biker, Max ink. Aufgeklappt zeigt die Zeile, was der Stil setzt, und jeder Wert lässt sich ändern: Tattoos, Face tattoos, Piercings, Brows (wie oft ein Look andere Brauen statt der eigenen bekommt), Makeup (wie oft ein Look Make-up bekommt) mit einer Chance für jede Make-up-Art des Friseurs (Lipstick, Eyeshadow, Eyeliner, Blush, Brow makeup, Lashes, Other makeup; höchstens eins pro Art, sie kombinieren sich), Grillz, Hair length (Any, Short, Medium, Long) und Dreads (Allowed, None, Only dreads) |
| **Categories** | Welche Arten "Everything" ändert: Haare, Bart, Make-up, jede Tattoo-Zone, Piercings, Grillz. <kbd>X</kbd> / <kbd>Entf</kbd> auf einer Kategorie nimmt sie sofort ab |
| **More** | Better randomness (ein gerade getragener Style setzt die nächsten 10 bis 20 Looks aus) und den getragenen Bikini als eigenes Set speichern |

</details>

### Mod-Styles wieder entfernen

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-remove.jpg" alt="Die Seite Remove styles im Menü des Mods nimmt die Styles des Mods ohne Shop ab" width="100%"><br>
  <sub>Die Seite Remove styles im Menü des Mods nimmt die Styles des Mods ohne Shop ab</sub>
</p>

Am schnellsten geht es im Menü des Mods: **Remove styles** nimmt alle Styles des Mods oder eine Art sofort ab, ohne Shop. Die
Shops haben außerdem eigene Menüpunkte des Mods mit Kacheln zum Abnehmen (`remove_entry=0` schaltet sie ab dem nächsten
Spielstart ab):

| Shop | Menüpunkt | Nimmt ab |
|---|---|---|
| Friseur / Haarsalon | **Remove Mod Styles**, in der Hauptliste | je Kachel eine Art: **Remove Mod Hairstyles**, **Remove Mod Beards**, **Remove Mod Make-up** (Make-up und Brauen) |
| Tattoostudio | **Remove Mod Tattoos**, **Remove Mod Piercings**, **Remove Mod Grillz**, neben Grillz | je eine Art; Tattoos und Piercings haben eine zweite Kachel, die **alle** abnimmt, auch die des Spiels |

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/remove-makeup.jpg" alt="Remove Mod Make-up beim Friseur" width="100%"><br>
  <sub>Remove Mod Make-up beim Friseur</sub>
</p>
| Nagelstudio | **Remove Mod Nails**, ein Tab | Nägel |

Markieren zeigt dich in der Vorschau ohne diese Styles, Kaufen (kostenlos) nimmt sie ab.

Das **Remove Makeup** des Spiels beim Friseur gilt pro Make-up-Tab: Es erscheint in einem Tab (Lipstick, Eyeshadow,
...) nur, solange du ein Make-up dieses Tabs trägst, und nimmt nur dieses ab. Danach zeigt die Kachel dich ohne es, bis
du weitergehst.

<details>
<summary><b>Was genau abgenommen wird</b></summary>

NPC-Styles verschwinden aus der Liste des Mods für diese Figur; die Styles der anderen Figur bleiben in deinem
Inventar, werden aber abgenommen (das Spiel löscht nie einen Style, den es dir verkauft hat). NPC-Styles, die deine
Figur trägt, ohne dass der Mod sie kennt (etwa aus einem älteren Spielstand), gehen auch mit ab. Echte Shop-Artikel
deiner eigenen Figur nimmt nur die zweite Kachel im Tattoostudio ab (**Remove All Tattoos**, **Remove All
Piercings**); sie bleiben dein Besitz.

</details>
