<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Modmee) · **Deutsch** · [Übersicht](Startseite)

<a name="modmee"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-modmee.de.jpg?v=5" alt="Modmee" width="100%">

Der **Modmee Character Editor** wird noch nicht vollständig unterstützt. Modmee legt immer wieder seinen eigenen
gespeicherten Look an und kann dabei Styles entfernen, die du in den Shops gekauft hast. Um das zu verhindern, muss
Modmee die gekauften Styles über die [Mod-API](Mod-Schnittstelle) von ExtendedShops lesen. Dafür ist ein Update von Modmee
nötig.

- **Frisuren-Vorschau:** Zeigt der Friseur keine Vorschau der Frisuren, während Lucia eine Modmee-Figur nutzt, trage
  in Modmees `modmee.ini` die Zeile `dress_gate=0` ein. Ohne diese Zeile ersetzt Modmee die Outfits der Vorschau-Figur
  des Shops.
- **Gesichter:** ExtendedShops [passt die Styles](Funktionen#passend-für-deinen-körper) an die Gesichter von Modmee-Figuren an.
- **[Play as](Funktionen#play-as)** ist deaktiviert, solange Modmee geladen ist.
