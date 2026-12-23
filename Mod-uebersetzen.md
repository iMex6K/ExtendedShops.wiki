<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Translate-the-mod) · **Deutsch** · [Übersicht](Startseite)

<a name="mod-uebersetzen"></a>

## Den Mod übersetzen

Menü, Meldungen, Panels, Shop-Tabs und Kacheln des Mods lassen sich in jeder Sprache anzeigen. Englisch, Deutsch und
Französisch sind enthalten. Du kannst eine weitere Sprache hinzufügen oder eine davon verbessern. Programmieren ist nicht
nötig, ein Texteditor oder [Poedit](https://poedit.net) (kostenlos) genügt.

### Eine Übersetzung anlegen

1. Öffne das Menü des Mods und wähle **Settings > Translate the mod yourself** (**Einstellungen > Mod selbst
   übersetzen**). Der Mod legt `ExtendedShops.pot`, die Datei mit allen Texten, in `plugins\ExtendedShops\languages\` ab
   und öffnet den Ordner. Spielst du in einer Sprache, die der Mod schon hat, liegt dort auch ihre `.po`-Datei. Ändere
   dann diese Datei und mache mit Schritt 4 weiter.
2. Öffne `ExtendedShops.pot` in Poedit, wähle **Neue Übersetzung erstellen** und deine Sprache, und speichere die Datei
   im selben Ordner unter dem Kürzel der Sprache, zum Beispiel `es.po`, `pl.po` oder `pt_BR.po`. Im Texteditor kopierst
   du die Datei unter diesem Namen und füllst die Zeilen `msgstr ""` aus.
3. Trage oben in der Datei bei `X-Language-Name` den Namen der Sprache in der Sprache selbst ein, zum Beispiel `Español`.
   Diesen Namen zeigt das Menü. In Poedit steht er in den Eigenschaften der Übersetzung bei den zusätzlichen Kopfzeilen.
4. Wähle deine Sprache unter **Settings > Language** (**Einstellungen > Sprache**). Solange das Menü offen ist, erscheint
   jede gespeicherte Änderung innerhalb von zwei Sekunden im Spiel. Die Namen in den Shops ändern sich beim nächsten
   Spielstart.

Du musst nicht alles übersetzen. Texte ohne Übersetzung bleiben englisch.

### Worauf du achten musst

- **Namen in geschweiften Klammern** wie `{count}` oder `{name}` füllt der Mod aus. Ändere sie nicht. Du kannst sie im Satz
  verschieben. Weichen die Klammern vom englischen Text ab, bleibt der Text englisch.
- **Länge:** Der Text sollte etwa so lang sein wie der englische. Längerer Text wird kleiner, bricht um oder endet mit „…“.
- **Sonderzeichen:** `\n` (Zeilenumbruch), `\"` und `\\` müssen erhalten bleiben.
- **Tasten, Dateien und ini-Schlüssel** wie `LB`, `R3` oder `ExtendedShops.ini` bleiben unverändert.

### Deine Übersetzung einschicken

Deine Übersetzung kann Teil des Mods werden, sodass alle Spieler sie auswählen können.

- **Mit Pull Request:** Lege die Datei in den Ordner `languages/` und öffne einen Pull Request an den Branch `dev`.
- **Ohne Pull Request:** Packe die Datei in ein Zip und hänge sie an einen [Feature
  Request](https://github.com/iMex6K/ExtendedShops/issues/new?template=feature_request.yml) an.

Schicke nur deine eigene Arbeit ein. Es gilt die [Lizenz für
Beiträge](https://github.com/iMex6K/ExtendedShops/blob/main/.github/CONTRIBUTING.md#licence-of-contributions) (englisch).

### Was englisch bleibt

Die Namen der NPC-Styles und der NPC-Kleidung, die Logs, die Einzelheiten der Installationsprüfung, das Setup, der
Uninstaller und das Fenster des Konverters lassen sich nicht übersetzen. Mehr dazu steht unter
[Translating](https://github.com/iMex6K/ExtendedShops/blob/main/docs/translating.md) (englisch).
