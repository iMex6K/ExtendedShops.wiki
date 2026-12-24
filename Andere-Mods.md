<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Other-mods) · **Deutsch** · [Übersicht](Startseite)

<a name="andere-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.de.jpg?v=5" alt="Andere Mods" width="100%">

Die meisten Mods funktionieren ohne weitere Einstellungen zusammen mit ExtendedShops. Der erste Teil gilt für jeden Mod,
die Seiten darunter für die Mods, über die wir mehr wissen. Mods mit bekannten Konflikten stehen auch in der Übersicht
des Setups und auf der Menüseite **Help**.

### Mods mit eigener Seite

| Mod | Funktioniert zusammen | Was du wissen solltest |
|---|---|---|
| **[Protagonist Swap](Mit-Protagonist-Swap)** | Ja, mit zwei Einstellungen | Play as ist deaktiviert |
| **[Modmee](Mit-Modmee)** | Teilweise | Kann gekaufte Styles entfernen, Play as ist deaktiviert |
| **[Kerosene](Mit-Kerosene)** | Auf eigene Gefahr, es nutzt einen anderen Mod-Loader | Body Shape hat kaum oder keine Wirkung, solange du als andere Figur spielst |
| **[Wardrobe Studio](Mit-Wardrobe-Studio)** | Ja | NPC-Kleidung ist deaktiviert |

### Wie sich ExtendedShops bei jedem anderen Mod verhält

- **Looks anderer Mods:** ExtendedShops überschreibt keinen Look, den ein anderer Mod deiner Figur gibt. Es zieht seine
  Styles nur nach dem Laden eines Spielstands, nach einem Figurenwechsel und beim Kauf an.
  - Enthält der Look des anderen Mods keinen Style einer Art, bleibt dein gekaufter Style dieser Art an.
  - Enthält er einen eigenen Style dieser Art, ersetzt dieser deinen, auch nach dem Laden eines Spielstands.
  - Der ersetzte Style gehört dir weiter. Um ihn wieder zu tragen, ziehe ihn in einem Shop an.
- **Körper-Regler anderer Mods:** Sie funktionieren wie gewohnt, solange Jason und Lucia ihren eigenen Körper haben. Nutzt du
  [Play as](Funktionen#play-as), behält ExtendedShops den Körper der gewählten Figur bei, und die Regler haben kaum oder keine
  Wirkung. Das ist so vorgesehen.
- **Mods, die dieselben Spielfunktionen ändern**, etwa die Textsuche: ExtendedShops ruft auch deren Änderungen auf.
- **Andere Mod-Loader:** ExtendedShops ist nur mit VISE getestet. Andere Loader nutzt du auf eigene Gefahr.
- **vise-menu** ist optional. Sein <kbd>F4</kbd>-Menü hat einen Eintrag, der das Menü des Mods öffnet.
