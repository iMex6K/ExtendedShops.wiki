<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Other-mods) · **Deutsch** · [Übersicht](Startseite)

<a name="andere-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.de.jpg" alt="Andere Mods" width="100%">

- **Charakter-Editoren und Trainer** (zum Beispiel der Modmee Character Editor): laufen nebeneinander. ExtendedShops
  zieht seine Styles nur zu festen Zeitpunkten an (Spielstand laden, Figur wechseln, einen Style kaufen) und prüft nie
  in Abständen, ob sie noch an sind. Ändert danach ein anderer Mod oder das Spiel dein Aussehen, bleibt es so: Die
  NPC-Styles, die dabei abgenommen werden, bleiben einfach weg. Legt ein anderer Mod dir einen Look an (ein Kleider-
  oder Inventar-Menü, zum Beispiel für eine Brille), bleiben deine gekauften Styles überall dort an, wo sein Look den
  Platz frei lässt. Zieht der andere Mod dich über die Umzieh-Natives des Spiels um, zieht ExtendedShops seine
  Styles für den Rest der Sitzung auch zu diesen Zeitpunkten nicht mehr an und zeigt einen kurzen Hinweis. Mit
  `other_look_mods=0` zieht ExtendedShops zu diesen Zeitpunkten trotzdem an.
- **Andere Look-Mods,** die nur etwas hinzufügen und nie einen deiner NPC-Styles abnehmen, werden nicht erkannt, und
  sie kommen sich auch nicht in die Quere.
- **Andere Mods, die die Textsuche des Spiels hooken** (und andere Hooks anderer Mods), werden verkettet, nicht
  ersetzt.
- **vise-menu** ist optional: mit VISE 0.5.0 öffnet sich das Menü des Mods aus dem Pause-Menü.
