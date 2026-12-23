<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](For-modders) · **Deutsch** · [Übersicht](Startseite)

<a name="für-modder"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-modders.de.jpg?v=5" alt="Für Modder" width="100%">

Dieses Kapitel beschreibt, wie der Mod funktioniert und wie man ihn baut.

### Wie es funktioniert

Die Shops fragen das Spiel über Natives: Welche Artikel hat diese Liste, wird dieser Artikel hier verkauft, ist er
freigeschaltet. ExtendedShops hookt diese Natives, lässt das Spiel zuerst antworten und macht dann bei Style-Artikeln
aus einem "Nein" ein "Ja" oder gibt eine längere Liste zurück.

**NPC-Styles** sind Styles (Kits), die kein Shop verkauft. Der Schlüssel eines Artikels ist in diesem Spiel sein
Kit-Hash, also zeigt ein Artikel mit dem Hash eines NPC-Kits diesen NPC-Style, wenn die Item-Datenbank ihn annimmt.
Dafür beantwortet der Mod jede Item-, Inventar- und Unlock-Native für einen echten Artikel derselben Art (die Vorlage)
und kopiert beim Spielstart deren Einträge in den Item-Tabellen für jeden NPC-Style mit geändertem Schlüssel. Ab dann
bucht, speichert und zieht das Inventar einen NPC-Style an wie einen echten.

**NPC-Outfits:** viele NPC-Styles gibt es im Kit-Speicher des Spiels nur, solange ein NPC, der sie trägt, geladen ist.
Zeigt ein Shop einen NPC-Style oder trägt die Figur einen, lässt der Mod ein Outfit eines passenden NPC-Modells laden
und behält es für die Sitzung. Welches Kit zu welchem Modell und welcher Kategorie gehört, steht in erzeugten Tabellen,
Listen und Tabs brauchen also kein geladenes Kit. Es wird kein NPC erzeugt.

Details, alle Quelldateien und die Notizen für andere Modder mit allen Hashes und Offsets stehen in der
[englischen Fassung](For-modders#how-it-works) und in [`docs/modding-notes.md`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/modding-notes.md).

**Für andere Modder:** [`docs/modding-notes.md`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/modding-notes.md) beschreibt (auf Englisch), wie wir das Logo
auf die Kacheln gebracht, eigene Tabs gebaut, Namen und Badges ersetzt und NPC-Styles ohne NPCs geladen haben.
[`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles) listet jeden Style-Artikel des Spiels
([`shop_items.csv`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/shop_items.csv)), 1.630 NPC-Styles ([`npc_styles.csv`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/npc_styles.csv), eine ältere Liste
ohne die seitdem ergänzten Styles und Namen) und den Vergleich von 4.768 NPC-Styles mit denen des Spiels ([`style_check.csv`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.csv)).

**Mod-API:** Ein anderer Mod (etwa ein Look-Editor) kann ein laufendes ExtendedShops nach Name und Art jedes
NPC-Styles und nach den gekauften Styles einer Figur fragen, über einen kleinen C-Header:
[Mod-API](Mod-Schnittstelle).

### Alle Styles im Überblick

[`docs/styles`](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles) listet die Styles, die der Mod anbietet, erzeugt aus den Dateien des Spiels: die Style-Artikel
des Spiels (mit den Shops, die sie verkaufen, und denen, die der Mod ergänzt), die NPC-Styles (Art, Shop und welche
NPC-Modelle sie tragen), die [Style-Prüfung](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/style_check.md) von 4.768 NPC-Styles (einzigartig, Variante oder
nicht prüfbar) und die [Frisuren-Gruppen](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/hair_duplicates.md) nach 3D-Modell und die [Styles mit identischen Kit-Daten](https://github.com/iMex6K/ExtendedShops/blob/main/docs/styles/identical_styles.md). GitHub zeigt die
CSV-Dateien als durchsuchbare Tabellen.

### Selbst bauen

Mit MinGW-w64 (Linux, WSL oder MSYS2):

```bash
sudo apt install g++-mingw-w64-x86-64-posix   # Debian/Ubuntu
./build.sh                                     # -> build/ExtendedShops.asi
```

Der Konverter ist ein Rust-Programm (`tools/esconvert`, `cargo build --release --target x86_64-pc-windows-gnu`), und
`tools/installer/build.sh` baut das Setup-Programm und den Uninstaller.

GitHub Actions baut jeden Push und Pull Request und lädt einen fertigen `bin`-Ordner (mit Logo und Symbol) als
Artefakt hoch.

