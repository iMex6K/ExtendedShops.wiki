<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Help-sort-styles) · **Deutsch** · [Übersicht](Startseite)

<a name="sortieren-helfen"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-sorting.de.jpg?v=5" alt="Styles sortieren helfen" width="100%">

Der Mod sortiert über 6.400 NPC-Styles anhand der Daten des Spiels in die Tabs der Shops. Einige davon stehen im
falschen Tab, zum Beispiel eine mittellange Frisur im Tab Short, und einige sehen genauso aus wie ein anderer Style.
Beides kannst du im Spiel korrigieren. Wenn du deine Sortierung einschickst, kann sie zum Standard für alle Spieler
werden. Beim Sortieren wird nichts gekauft, und dein eigener Look wird wiederhergestellt, wenn du aufhörst.

### Starten

1. Das Menü des Mods öffnen (Pause-Menü → **ExtendedShops**, oder vise-menu).
2. In der Seitenleiste links auf die Seite **Styles** gehen (Steuerkreuz / Pfeiltasten links, dann runter).
3. Ein Werkzeug wählen und <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> drücken. Das Menü schließt sich, die Kamera
   dreht sich zum Gesicht deiner Figur und das Feld des Werkzeugs geht auf. Deine Figur trägt dann einen Style nach
   dem anderen.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-styles.jpg?v=2" alt="Die Seite Styles im Menü des Mods, die beiden Werkzeuge rechts" width="100%"><br>
  <sub>Die Seite Styles im Menü des Mods, die beiden Werkzeuge rechts</sub>
</p>

Unten im Feld stehen die Tasten für den Controller oder die Tastatur, die du benutzt. Die Texte im Spiel sind
Englisch; hier stehen sie so, wie du sie siehst.

### Styles in die richtigen Tabs sortieren

Das Feld heißt **Sort styles**. Es zeigt immer einen Tab einer Liste: oben die Liste (zum Beispiel *Hairstyles*),
groß der Tab, der gerade offen ist (zum Beispiel *SHORT*), dann der Style, den deine Figur trägt ("Style 3 of 120"),
und alle Tabs der Liste. Der Cursor steht auf dem Tab, in dem der Style jetzt ist (`filed here`).

1. Den Style ansehen. Mit <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Entf</kbd> dreht sich die Kamera (vorn, links, hinten,
   rechts), zum Beispiel für einen Zopf oder einen Dutt.
2. Ist der Tab richtig, <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> drücken. Der nächste Style wird angezeigt.
3. Ist der Tab falsch, mit hoch / runter den richtigen wählen und <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd>
   drücken. Die Zeile unter der Liste beschreibt, welche Styles in den gewählten Tab gehören. Der Style wird
   verschoben und der nächste angezeigt.
4. Ist ein Tab fertig, mit <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>Bild↑</kbd>
   <kbd>Bild↓</kbd> den nächsten öffnen. Nach dem letzten Tab einer Liste öffnet sich die nächste Liste.
5. Mit <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd> aufhören. Beim nächsten Mal öffnet das Werkzeug wieder denselben
   Tab.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/sort-styles.jpg?v=3" alt="Das Feld Sort styles mit einer Frisur an der Figur" width="100%"><br>
  <sub>Das Feld Sort styles mit einer Frisur an der Figur</sub>
</p>

Weitere Tasten: links / rechts zeigt einen anderen Style, ohne etwas zu verschieben; <kbd>Y</kbd> / <kbd>△</kbd> /
<kbd>Leertaste</kbd> zeigt alle Styles des Tabs nacheinander (noch einmal drücken: Pause). Verschiebst du einen Style
zurück in den Tab mit `mod's own`, wird deine Änderung rückgängig gemacht.

| Liste | Tabs und was hineingehört |
|---|---|
| **Hairstyles** (Frisuren) | **Short**: über den Ohren · **Medium**: bis zum Kinn oder zu den Schultern · **Long**: über die Schultern hinaus · **Braids**: geflochten: Cornrows, Box Braids, französische Zöpfe, Zöpfchen · **Buns**: zu einem Knoten auf dem Kopf gebunden (auch halber Dutt, Top Knot) · **Ponytails**: nach hinten zu einem Zopf gebunden · **Dreads**: Dreadlocks · **Afro**: große runde Naturlocken (auch Afro Puffs) · **Mohawk**: ein Streifen Haar in der Mitte, die Seiten rasiert oder kurz |
| **Hair colours** (Haarfarben) | **Blonde**: golden oder gelb · **Brown**: hell- bis dunkelbraun · **Black**: schwarz · **Platinum**: sehr hell, silberweiß · **Bleach Blonde**: gebleicht, hell gelblich weiß · **Red & Fantasy**: rot, kupfer und unnatürliche Farben (blau, pink, grün ...) · **Other**: grau, gemischt, zweifarbig |
| **Beards** (Bärte) | **Beard**: an Kinn und Wangen (auch Stoppeln, Ziegenbart) · **Moustache**: nur Haar über der Oberlippe |
| **Piercings** | **Set**: mehrere Piercings in einem Style · **Earring**: Ohrläppchen oder oberes Ohr · **Nose**: Nase · **Lips**: in oder um die Lippen · **Brows**: in der Augenbraue · **Other**: nichts davon |
| **Moustache colours**, **Beard colours** (Schnurrbart- und Bartfarben) | **Black**, **Brown**, **Blonde**, **Red** (auch kupfer), **Grey & White** (auch silber), **Green**, **Blue**, **Other** (pink, lila, gemischt). Sie stehen alle zuerst in **Not sorted**: in den Daten des Spiels haben sie keinen Farbnamen |

So entscheidest du:
- Nach dem sortieren, was du an deiner Figur siehst, nicht nach dem Namen des Styles.
- Passt ein Style in zwei Tabs, wähle den Tab, in dem ein Spieler ihn zuerst sucht: lange Braids unter **Braids**, ein
  langer Pferdeschwanz unter **Ponytails**.
- Wenn du unsicher bist, lass den Style in seinem Tab und drücke <kbd>A</kbd>.

Deine Änderungen werden sofort in `data\category_fixes.txt` gespeichert. Die Shops zeigen es **nach einem Neustart des
Spiels**.

### Gleich aussehende Styles finden

Das Feld heißt **Find copies**. Manche NPC-Styles haben dieselben Spieldaten wie ein anderer Style. Die meisten davon
sehen gleich aus, einige nicht. 447 Haar- und Bartfarben, Frisuren, Piercings und Nägel, die nachweislich Kopien sind,
wurden bereits aus dem Mod entfernt. Die übrigen Gruppen lassen sich nur durch Ansehen prüfen. Das Werkzeug zeigt
immer eine Gruppe: **D**-Gruppen (Styles mit denselben Daten), **H**-Gruppen (eine Frisur des Spiels und die
NPC-Frisuren aus demselben 3D-Modell) und **U1** / **U2** (Schnurrbart- und Bartfarben, die kein Shop verkauft).

1. Mit links / rechts durch die Styles der Gruppe schalten. <kbd>Y</kbd> / <kbd>△</kbd> / <kbd>Leertaste</kbd> zeigt
   die Styles der Gruppe in einer Schleife.
2. Sehen alle Styles gleich aus, <kbd>A</kbd> / <kbd>✕</kbd> / <kbd>Enter</kbd> drücken (**Yes, the same**). Gibt es
   einen Unterschied, auch nur bei der Farbe oder einem Detail hinten, <kbd>X</kbd> / <kbd>□</kbd> / <kbd>Entf</kbd>
   drücken (**No, they differ**).
3. Hoch / runter geht zur nächsten oder vorigen Gruppe.
4. Mit <kbd>B</kbd> / <kbd>○</kbd> / <kbd>Esc</kbd> aufhören. Beim nächsten Mal macht das Werkzeug mit derselben
   Gruppe weiter.

<p align="center">
  <img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/find-copies.jpg?v=3" alt="Das Feld Find copies mit einer Gruppe Frisuren" width="100%"><br>
  <sub>Das Feld Find copies mit einer Gruppe Frisuren</sub>
</p>

In **U1** und **U2** ist jede Zeile eine Farbe: jede Farbe, die anders aussieht als der Rest, mit <kbd>X</kbd> /
<kbd>□</kbd> / <kbd>Entf</kbd> markieren (**Outlier**, noch einmal: zurück), dann <kbd>A</kbd> / <kbd>✕</kbd> /
<kbd>Enter</kbd> (**All others same**). <kbd>LB</kbd> <kbd>RB</kbd> / <kbd>L1</kbd> <kbd>R1</kbd> / <kbd>Bild↑</kbd>
<kbd>Bild↓</kbd> schiebt den gezeigten Style einen Platz nach oben oder unten, damit ähnliche nebeneinander stehen.

Deine Antworten werden in `data\copy_check.txt` gespeichert. Hast du eine Gruppe als gleich markiert, zeigen die Shops
**ab dem nächsten Spielstart** nur noch ihren ersten Style. Styles des Spiels werden nie entfernt. Die Seite Styles
zeigt deinen Fortschritt ("12 of 485 groups checked").

### Deine Sortierung einschicken

1. Auf der Seite Styles **Export my sorting** drücken. Das schreibt beide Listen in eine Datei,
   `plugins\ExtendedShops\reports\exports\ExtendedShops_sorting_<Datum>_<Uhrzeit>.txt`, und öffnet den Ordner mit der Datei
   markiert. In der Datei stehen nur die Schlüssel und Namen der Styles, deine Antworten und die Version des Mods,
   nichts über dich oder deinen PC.
2. [Ein neues Issue auf GitHub öffnen](https://github.com/iMex6K/ExtendedShops/issues/new) (ein kostenloses
   GitHub-Konto ist nötig), als Titel *Sorting export*, die Datei ins Textfeld ziehen und absenden. Sieht ein Style
   kaputt aus, melde ihn stattdessen in einem [Fehlerbericht](Fehler-melden).
3. Nach einer Prüfung wird deine Sortierung mit einem Update in den Mod übernommen. Styles, die du selbst verschoben
   hast, bleiben auch nach Updates in dem Tab, den du gewählt hast.

Der Mod verschickt die Datei nicht selbst. Alle Tasten und Einzelheiten beider Werkzeuge stehen in
[copy-check.md](https://github.com/iMex6K/ExtendedShops/blob/main/docs/copy-check.md) (englisch).
