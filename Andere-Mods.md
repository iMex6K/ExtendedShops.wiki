<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Other-mods) · **Deutsch** · [Übersicht](Startseite)

<a name="andere-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.de.jpg" alt="Andere Mods" width="100%">

- **Charakter-Editoren und Trainer** (zum Beispiel der Modmee Character Editor): laufen nebeneinander. Sobald ein
  anderer Mod die Figur umzieht, merkt ExtendedShops das, zieht seine Styles für den Rest der Sitzung nicht mehr
  selbst an, statt dagegen zu arbeiten, und zeigt einen kurzen Hinweis. Das erkennt der Mod auf zwei Wegen: Der andere
  Mod benutzt die Umzieh-Natives des Spiels, oder ein gekaufter NPC-Style wird dreimal innerhalb einer Minute wieder
  abgenommen, nachdem ExtendedShops ihn angezogen hat. Mit `other_look_mods=0` zieht ExtendedShops trotzdem weiter an.
- **Andere Look-Mods,** die nur etwas hinzufügen und nie einen deiner NPC-Styles abnehmen, werden nicht erkannt, und
  sie kommen sich auch nicht in die Quere.
- **Andere Mods, die die Textsuche des Spiels hooken** (und andere Hooks anderer Mods), werden verkettet, nicht
  ersetzt.
- **vise-menu** ist optional: mit VISE 0.5.0 öffnet sich das Menü des Mods aus dem Pause-Menü.
