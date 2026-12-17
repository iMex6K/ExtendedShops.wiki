<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Other-mods) · **Deutsch** · [Übersicht](Startseite)

<a name="andere-mods"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-other-mods.de.jpg" alt="Andere Mods" width="100%">

- **Charakter-Editoren und Trainer**: laufen nebeneinander. ExtendedShops
  zieht seine Styles nur zu festen Zeitpunkten an (Spielstand laden, Figur wechseln, einen Style kaufen) und prüft nie
  in Abständen, ob sie noch an sind. Ändert danach ein anderer Mod oder das Spiel dein Aussehen, bleibt es so: Die
  NPC-Styles, die dabei abgenommen werden, bleiben einfach weg. Legt ein anderer Mod dir einen Look an (ein Kleider-
  oder Inventar-Menü, zum Beispiel für eine Brille), bleiben deine gekauften Styles überall dort an, wo sein Look den
  Platz frei lässt. Einen Platz, den ein anderer Mod mit etwas Eigenem belegt, übernimmt dieser Mod ab dann, auch nach
  dem Laden des Spielstands: ExtendedShops zieht dort nichts mehr an und kümmert sich weiter um alle anderen Plätze.
  Der Style bleibt deiner; ziehst du ihn im Shop wieder an oder kaufst ihn neu, gehört der Platz wieder ExtendedShops.
- **Protagonist Swap** (eine andere Story-Figur statt Lucia oder Jason spielen): läuft mit diesen Einstellungen in
  seinem F5-Menü, unter der Figur:
  - **Body: Lucia's own** (oder Jason's own): ihr Körper im Look der Figur. Mit **Body: theirs** benutzt Protagonist Swap den
    Kleiderschrank, den Friseur und die Shops des Spiels gar nicht, dort lässt sich dann nichts kaufen oder ansehen.
  - **Wardrobe: On**. Mit Off lässt Protagonist Swap das Outfit aus seinem Menü an und die Vorschauen der Shops
    erscheinen nicht.
  - Nach dem Wählen einer Figur oder dem Ändern von Body einmal speichern und diesen Spielstand unter **Spiel laden**
    laden („Fortsetzen“ lädt den Autosave). Erst dann gehen Kleiderschrank und Shops für die neue Figur.

  Gekaufte Styles kommen gleich nach dem Wählen einer Figur wieder dran und bleiben beim Speichern und Laden an. Hat
  die Figur ein eigenes Gesicht, fragt ExtendedShops einmal, ob es seine Styles daran anpassen soll (Seite **Faces**
  im Menü des Mods).
- **Modmee Character Editor**: Unterstützung wird erwartet und hängt vom Entwickler von Modmee ab. Modmee legt
  immer wieder seinen eigenen gespeicherten Look an, deshalb kann ein Style, den du kaufst, während es dich anzieht,
  wieder abgehen. ExtendedShops bietet dafür die [Mod-Schnittstelle](Mod-Schnittstelle); sobald Modmee die gekauften Styles
  dort liest, bleiben sie an.
- **Andere Look-Mods,** die nur etwas hinzufügen und nie einen deiner NPC-Styles abnehmen, werden nicht erkannt, und
  sie kommen sich auch nicht in die Quere.
- **Andere Mods, die die Textsuche des Spiels hooken** (und andere Hooks anderer Mods), werden verkettet, nicht
  ersetzt.
- **vise-menu** ist optional: mit VISE 0.5.0 öffnet sich das Menü des Mods aus dem Pause-Menü.
