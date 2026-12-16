<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Help-sort-styles) · **Deutsch** · [Übersicht](Startseite)

<a name="sortieren-helfen"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-sorting.de.jpg" alt="Styles sortieren helfen" width="100%">

Der Mod ordnet tausende NPC-Styles selbst in die Tabs der Shops ein, nach den Daten des Spiels. Manche landen im
falschen Tab (eine mittellange Frisur bei den kurzen, ein Ohrring bei den Nasenpiercings), und manche sehen genauso
aus wie ein anderer Style. Beides korrigierst du im Spiel in ein paar Minuten, und wenn du deine Sortierung
einschickst, wird sie der Standard für alle Spieler. Es wird nichts gekauft, und dein eigener Look kommt zurück,
wenn du aufhörst.

### Starten

1. Das Menü des Mods öffnen (Pause-Menü → **ExtendedShops**, oder vise-menu).
2. Mit <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>Q</kbd> <kbd>E</kbd> auf die Seite
   **Sort & check** gehen.
3. Ein Werkzeug wählen und <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> drücken. Das Menü schließt sich, die Kamera
   dreht sich zum Gesicht deiner Figur und das Feld des Werkzeugs geht auf. Deine Figur trägt einen Style nach dem
   anderen.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-sort-check.jpg" alt="Die Seite Sort & check im Menü des Mods" width="100%"><br>
  <sub>Die Seite Sort & check im Menü des Mods</sub>
</p>

Das Feld zeigt unten immer seine Tasten, für den Controller oder die Tastatur, die du benutzt. Die Texte im Spiel
sind Englisch; hier stehen sie so, wie du sie siehst.

### Styles in die richtigen Tabs sortieren

Das Feld heißt **Sort styles**. Es zeigt immer einen Tab einer Liste: oben die Liste (zum Beispiel *Hairstyles*),
groß der Tab, der gerade offen ist (zum Beispiel *SHORT*), dann der Style, den deine Figur trägt ("Style 3 of 120"),
und alle Tabs der Liste. Der Cursor steht auf dem Tab, in dem der Style jetzt ist (`filed here`).

1. Den Style ansehen. Mit <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Entf</kbd> dreht sich die Kamera (vorn, links, hinten,
   rechts), zum Beispiel für einen Zopf oder einen Dutt.
2. Richtiger Tab? <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> drücken: der nächste Style kommt.
3. Falscher Tab? Mit hoch / runter den richtigen wählen, dann <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>. Die
   Zeile unter der Liste sagt in einfachen Worten, was in den gewählten Tab gehört. Der Style wird verschoben und der
   nächste kommt.
4. Ist ein Tab fertig, mit <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>Bild↑</kbd>
   <kbd>Bild↓</kbd> den nächsten öffnen. Nach dem letzten Tab einer Liste kommt die nächste Liste.
5. Mit <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd> aufhören. Beim nächsten Mal geht es im zuletzt offenen Tab weiter.

<!-- Bild: das Feld Sort styles mit einer Frisur an der Figur (docs/screenshots/sort-styles.jpg) -->

Weitere Tasten: links / rechts zeigt einen anderen Style, ohne etwas zu verschieben; <kbd>Y</kbd> / <kbd>△</kbd> /
<kbd>Leertaste</kbd> spielt den Tab von selbst durch (noch einmal: Pause). Wer einen Style zurück in den Tab mit
`mod's own` schiebt, nimmt seine Änderung zurück.

| Liste | Tabs und was hineingehört |
|---|---|
| **Hairstyles** (Frisuren) | **Short**: über den Ohren · **Medium**: bis zum Kinn oder zu den Schultern · **Long**: über die Schultern hinaus · **Braids**: geflochten: Cornrows, Box Braids, französische Zöpfe, Zöpfchen · **Buns**: zu einem Knoten auf dem Kopf gebunden (auch halber Dutt, Top Knot) · **Ponytails**: nach hinten zu einem Zopf gebunden · **Dreads**: Dreadlocks · **Afro**: große runde Naturlocken (auch Afro Puffs) · **Mohawk**: ein Streifen Haar in der Mitte, die Seiten rasiert oder kurz |
| **Hair colours** (Haarfarben) | **Blonde**: golden oder gelb · **Brown**: hell- bis dunkelbraun · **Black**: schwarz · **Platinum**: sehr hell, silberweiß · **Bleach Blonde**: gebleicht, hell gelblich weiß · **Red & Fantasy**: rot, kupfer und unnatürliche Farben (blau, pink, grün ...) · **Other**: grau, gemischt, zweifarbig |
| **Beards** (Bärte) | **Beard**: an Kinn und Wangen (auch Stoppeln, Ziegenbart) · **Moustache**: nur Haar über der Oberlippe |
| **Piercings** | **Set**: mehrere Piercings in einem Style · **Earring**: Ohrläppchen oder oberes Ohr · **Nose**: Nase · **Lips**: in oder um die Lippen · **Brows**: in der Augenbraue · **Other**: nichts davon |
| **Moustache colours**, **Beard colours** (Schnurrbart- und Bartfarben) | **Black**, **Brown**, **Blonde**, **Red** (auch kupfer), **Grey & White** (auch silber), **Green**, **Blue**, **Other** (pink, lila, gemischt). Sie stehen alle zuerst in **Not sorted**: in den Daten des Spiels haben sie keinen Farbnamen |

So entscheidest du:
- Nach dem sortieren, was du an deiner Figur siehst, nicht nach dem Namen des Styles.
- Ein Style, der in zwei Tabs passt, kommt dahin, wo ein Spieler ihn zuerst sucht: lange Braids unter **Braids**,
  ein langer Pferdeschwanz unter **Ponytails**.
- Unsicher? <kbd>A</kbd> im Tab drücken, in dem er schon ist, und weiter. Falsch verschoben schadet mehr als gar nicht.

Was du verschiebst, wird sofort in `data\category_fixes.txt` gespeichert. Die Shops zeigen es **nach einem
Neustart des Spiels**.

### Gleich aussehende Styles finden

Das Feld heißt **Find copies**. Manche NPC-Styles haben dieselben Spieldaten wie ein anderer Style; die meisten sehen
gleich aus, ein paar nicht (der Look kann auch woanders herkommen). Styles, deren Daten denselben Look beweisen (336
Haar- und Bartfarben und Frisuren), sind schon aus dem Mod heraus; hier stehen die Gruppen, die nur deine Augen
entscheiden können. Das Werkzeug zeigt sie Gruppe für Gruppe: **D**-Gruppen (Styles mit denselben Daten),
**H**-Gruppen (eine Frisur des Spiels und die NPC-Frisuren aus demselben 3D-Modell) und **U1** / **U2**
(Schnurrbart- und Bartfarben, die kein Shop verkauft).

1. Mit links / rechts durch die Styles der Gruppe schalten. <kbd>Y</kbd> / <kbd>△</kbd> / <kbd>Leertaste</kbd> spielt
   die Gruppe immer wieder durch.
2. Alle gleich? <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> drücken (**Yes, the same**).
   Irgendein Unterschied, auch nur die Farbe oder ein Detail hinten? <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Entf</kbd>
   (**No, they differ**).
3. Hoch / runter geht zur nächsten oder vorigen Gruppe.
4. Mit <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd> aufhören. Beim nächsten Mal geht es dort weiter, wo du aufgehört hast.

<!-- Bild: das Feld Find copies mit einer Gruppe Frisuren (docs/screenshots/find-copies.jpg) -->

In **U1** und **U2** ist jede Zeile eine Farbe: jede Farbe, die anders aussieht als der Rest, mit <kbd>X</kbd> /
<kbd>□</kbd> / <kbd>Entf</kbd> markieren (**Outlier**, noch einmal: zurück), dann <kbd>A</kbd> / <kbd>✕</kbd> /
<kbd>Enter</kbd> (**All others same**). <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>Bild↑</kbd>
<kbd>Bild↓</kbd> schiebt den gezeigten Style einen Platz nach oben oder unten, damit ähnliche nebeneinander stehen.

Deine Antworten werden in `data\copy_check.txt` gespeichert. Von einer Gruppe, die du gleich genannt hast,
zeigen die Shops **ab dem nächsten Spielstart** nur noch den ersten Style, in allen Tabs (ein Style des Spiels bleibt
immer). Die Seite Sort & check zeigt, wie weit du bist ("12 of 485 groups checked").

### Deine Sortierung einschicken

1. Auf der Seite Sort & check **Export my sorting** drücken. Das schreibt beide Listen in eine Datei,
   `plugins\ExtendedShops\reports\exports\ExtendedShops_sorting_<Datum>_<Uhrzeit>.txt`, und öffnet den Ordner mit der Datei
   markiert. In der Datei stehen nur die Schlüssel und Namen der Styles, deine Antworten und die Version des Mods,
   nichts über dich oder deinen PC.
2. [Ein neues Issue auf GitHub öffnen](https://github.com/iMex6K/ExtendedShops/issues/new) (ein kostenloses
   GitHub-Konto ist nötig), als Titel *Sorting export*, die Datei ins Textfeld ziehen und absenden. Schreib gern eine
   Zeile dazu, wenn dir ein Style aufgefallen ist (einer, der kaputt aussieht, gehört in einen
   [Fehlerbericht](Fehler-melden)).
3. Mit dem nächsten Update ist deine Sortierung für alle im Mod. Ein Style, den du selbst verschoben hast, behält
   deine Wahl, auch nach Updates.

Der Mod selbst sendet nichts. Alle Tasten und Einzelheiten beider Werkzeuge: [copy-check.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/copy-check.md) (Englisch).
