<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Settings) · **Deutsch** · [Übersicht](Startseite)

<a name="einstellungen"></a>

<img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/images/readme/section-settings.de.jpg" alt="Einstellungen" width="100%">

### Das Menü des Mods

Pause-Menü öffnen und **ExtendedShops** wählen (braucht VISE 0.7.1 oder neuer; das Pause-Menü schließt sich und
das Spiel ist in der Mitte des Menüs zu sehen), irgendwo im Spiel <kbd>Strg</kbd> + <kbd>M</kbd> drücken oder
<kbd>R3</kbd> halten und Steuerkreuz rechts drücken, oder <kbd>F4</kbd> (vise-menu) drücken und dort
**ExtendedShops** wählen. Die Seiten stehen in der Leiste links, die Zeilen links und rechts von deiner Figur, und
das Feld unten rechts erklärt die Zeile unter dem Cursor mit ihrem empfohlenen Wert.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/pause-menu.jpg" alt="Die ExtendedShops-Zeile im Pause-Menü des Spiels"><br><sub>Die ExtendedShops-Zeile im Pause-Menü des Spiels</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-conversion.jpg?v=3" alt="Die Seite Fit NPC styles"><br><sub>Die Seite Fit NPC styles</sub></td>
  </tr>
</table>

| Seite | Was dort steht |
|---|---|
| **Start** | Die vier Voreinstellungen: Immersive, Complete, Lite, Custom. Rechts: der Zufalls-Look und seine Kombinationen, deine Spielstatistik (Spielzeit gesamt und als Jason und als Lucia, gekaufte Styles, Zufalls-Looks, die Art Shop, in der du am meisten kaufst) |
| **Settings** | Links: was Friseure, Tattoostudios und Nagelstudios verkaufen (gesperrte Styles, NPC-Styles, Styles der anderen Figur, Preise, jeder Shop alles oder eigenes Sortiment). Rechts: wie viele Meldungen der Mod zeigt und wo (in einem eigenen kleinen Fenster), Tastensymbole, Menü-Töne, Updates (suchen, laden, installieren) |
| **Controls** | Die Tasten und Controller-Knöpfe des Mods: die Kombinationen, die dieses Menü und den Zufalls-Look öffnen, falschen Style im Shop melden, die Tasten in den Shops und im Panel des Zufalls-Looks |
| **Fit NPC styles** | Links: warum und wie, "Fit styles" (As needed oder All in the background) und welche Arten angepasst werden. Rechts: Fit all now, die eigenen Modelle des Spiels nutzen, alle neu anpassen oder die angepassten Dateien löschen, der Fortschritt, und die Gesichter, die eine andere Mod (z. B. Modmee) Jason oder Lucia gegeben hat, mit einem Start für jedes |
| **Styles** | Links: alle Styles des Mods oder eine Art abnehmen, ohne Shop. Rechts: NPC-Styles in die richtigen Tabs sortieren, gleich aussehende Styles finden, die Sortierung exportieren (siehe [Styles sortieren helfen](Styles-sortieren-helfen)) |
| **Help** | **Report a problem on GitHub** (Logs als Zip, öffnet das Fehlerformular), die Anleitung, die Website; Version, Probleme dieser Sitzung, was gerade läuft, ob der Mod so installiert ist, dass er läuft; die neuesten Log-Zeilen, die Log-Dateien, Logs leeren; Mod-Info, Panel mit getragenen Styles, **Open the mod folder**, alles auf die empfohlenen Werte zurücksetzen |

Die unterste Zeile zeigt die Tasten für das Gerät, das du benutzt:

| | Controller | Tastatur |
|---|---|---|
| Durch Zeilen und Spalten bewegen | Steuerkreuz | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> |
| Schalter umlegen, Knopf drücken, Auswahl ändern | <kbd>A</kbd> / <kbd>✕</kbd> | <kbd>Enter</kbd> |
| Während eine Auswahl geändert wird | Steuerkreuz links / rechts, dann <kbd>A</kbd> oder <kbd>B</kbd> | <kbd>←</kbd> <kbd>→</kbd>, dann <kbd>Enter</kbd> oder <kbd>Esc</kbd> |
| Seite wechseln | Steuerkreuz links aus der linken Spalte in die Seitenleiste, dann hoch / runter | <kbd>←</kbd>, dann <kbd>↑</kbd> <kbd>↓</kbd> |
| Zurück | <kbd>B</kbd> / <kbd>○</kbd> | <kbd>Esc</kbd> |

#### Sort & check

Manche der tausenden NPC-Styles landen im falschen Tab, und manche sehen aus wie ein anderer Style. Diese Seite
korrigiert das im Spiel: **Sort styles into the right tabs**, **Find styles that look the same** und **Export my
sorting**, um deine Sortierung einzuschicken, damit sie der Standard für alle Spieler wird. Schritt für Schritt:
[Styles sortieren helfen](Styles-sortieren-helfen).

### Schalter

Alles andere steht in `bin\plugins\ExtendedShops\ExtendedShops.ini`, Abschnitt `[ExtendedShops]`. `1` = an,
`0` = aus. Änderungen in der ini gelten ab dem nächsten Spielstart.

> [!NOTE]
> "Standard" ist, was der Mod in eine neue ini schreibt. Bei einer neuen Installation wendet die Einrichtung danach
> die Voreinstellung **Complete** an: die Styles der anderen Figur in den Shops, jeder Shop verkauft alles, NPC-Styles
> haben Preise.

<details>
<summary><b>Alle Schalter</b></summary>

| Schlüssel | Standard | Bedeutung |
|---|:---:|---|
| `enabled` | 1 | `0` schaltet den ganzen Mod ab |
| `unlock_locked_styles` | 1 | Magazin-, Kapitel-, Editions- und Pack-Styles sind kaufbar |
| `whole_shop_lists` | 1 | Jede Filiale bietet jeden Style ihrer Art |
| `all_styles_everywhere` | 1 | 1: jeder Laden verkauft alle Styles, die der Mod hinzufügt. 0: wie im Spiel selbst hat jeder Laden sein eigenes Sortiment, einen festen Teil (rund 40 %), bestimmt durch den Ort des Ladens und in jeder Sitzung gleich. Die Styles des Spiels bleiben unverändert |
| `cross_character` | 1 | Jasons Styles in Lucias Shops und umgekehrt. Manche Styles sind für einen Körper gemacht und können falsch aussehen |
| `missing_tabs` | 1 | Mit `cross_character`: ein Shop bekommt auch die Tabs, die nur der Shop der anderen Figur hat |
| `partner_tab` | 1 | Mit `missing_tabs`: die Styles der anderen Figur kommen in einen eigenen Tab pro Reihe (**Jason** / **Lucia**) statt dazwischen |
| `npc_styles` | 1 | NPC-Styles als zusätzliche Shop-Artikel |
| `npc_tab` | 1 | NPC-Frisuren (Friseur: Short, Medium, Long, Dreads) und NPC-Nägel (Nagelstudio) bekommen eigene Tabs; `0` packt sie unter *Special* bzw. in die Tabs des Nagelstudios |
| `hair_variant_tiles` | 1 | NPC-Frisuren mit demselben 3D-Modell sind eine Kachel; Steuerkreuz hoch / runter (Pfeiltasten) wechselt zwischen ihren Varianten. `0`: jede Frisur eine eigene Kachel. Braucht einen Neustart |
| `hair_variant_native` | 1 | Mit `hair_variant_tiles`: die Varianten-Kacheln nutzen die Varianten-Gruppen des Spiels, wie im Tattoostudio |
| `hair_variants_tab` | 1 | NPC-Frisuren, die das 3D-Modell einer Frisur des Spiels nutzen, kommen in einen Tab **Variants** hinter dem NPC-Tab. Braucht `npc_tab` und einen Neustart |
| `npc_kind_tabs` | 1 | NPC-Haarfarben und -Make-up (Friseur), NPC-Tattoos jeder Körperzone und NPC-Piercings (Tattoostudio) bekommen eigene Tabs; `0` mischt sie in die Tabs des Spiels |
| `npc_list_tabs` | 1 | Mit `npc_kind_tabs`: Facial Hair Color und Grillz bekommen zwei Tabs, die Artikel des Spiels und die NPC-Styles |
| `npc_brows` | 1 | die Brauen und Wimpern aller NPCs in den Friseur-Tabs Brows und Lashes (das Spiel selbst lässt niemanden Brauen wählen); `0` lässt sie weg |
| `npc_body_tattoos` | 1 | Auch die NPC-Tattoos unterhalb des Kopfes; `0`: nur Kopf und Hals |
| `other_studio_zones` | 1 | Ein NPC-Tattoo einer Art, die nur das Studio der anderen Figur verkauft, kommt trotzdem in den passenden Zonen-Tab |
| `piercing_metal` | 1 | NPC-Piercings, die ohne Metall kommen (im Studio schwarz), werden silbern |
| `compare_hair` | 0 | Zum Aussortieren von Doppelten: NPC-Frisuren-Tabs nach 3D-Modell sortiert, Kacheln mit ihrer Gruppe benannt. Braucht einen Neustart |
| `compare_identical` | 0 | Entwickler-Werkzeug, nur mit `developer=1`: NPC-Styles mit identischen Kit-Daten vorne in ihrem Tab nebeneinander, jede Kachel mit ihrer Gruppe benannt (`· D12`). Braucht einen Neustart |
| `prices` | 1 | Ein NPC-Style kostet so viel wie der Shop-Artikel, auf dem er aufsetzt. 0: NPC-Styles sind kostenlos. Die Styles des Spiels behalten ihre Preise |
| `price_range` | 0 | Experimentell. Mit Preisen kostet ein NPC-Style so viel wie ein fest zugeordneter Originalartikel derselben Art, die Preise unterscheiden sich also |
| `npc_outfits` | 1 | Lädt ein Outfit eines NPC-Modells, sobald einer seiner Styles im Shop gezeigt oder getragen wird, damit der Style da ist. `0`: nur die Outfits der Gesichtstattoos |
| `face_tattoos` | 1 | Hält die Outfits von neun NPC-Modellen geladen, in denen die Gang-Gesichtstattoos stecken |
| `list_outfits_body_tattoos` | 0 | Im Test: NPC-Körpertattoos in einer Studio-Liste laden auch ihre NPC-Outfits (rund 400 Modelle) |
| `preload_npc_outfits` | 0 | `1` lädt alle NPC-Outfits (rund 500) direkt nach dem Spielstart statt bei Bedarf. Nicht empfohlen |
| `npc_tiles_always` | 1 | Die Shop-Menüs listen jeden NPC-Style von Anfang an, auch solange sein NPC-Outfit noch nicht geladen ist; das Outfit wird geladen, wenn die Kachel gezeigt wird |
| `book_npc_styles` | 1 | Ein gekaufter NPC-Style kommt wie ein echter ins Inventar |
| `play_as_body` | 1 | Spielt eine Hauptfigur als andere Figur, übernimmt sie auch deren Körperform und Größe, und die Kleidung wird an diesen Körper angepasst; 0: nur Gesicht und Haut |
| `play_as_met_only` | 0 (1 mit Immersive) | Eine Hauptfigur kann nur als Figuren spielen, die du in diesem Spielstand schon getroffen hast; die Liste wächst mit der Geschichte, und eine Meldung nennt jede neue spielbare Figur (**You met a new playable character**). 0: jede Figur |
| `redress_after_load` | 1 | Der Mod merkt sich gekaufte NPC-Styles selbst und zieht sie nach dem Laden wieder an |
| `remove_entry` | 1 | Menüpunkte, die die Styles des Mods von der aktuellen Figur wieder entfernen, einer beim Friseur (Kacheln für Frisuren, Bärte, Make-up mit Brauen) und drei im Tattoostudio (Tattoos, Piercings, Grillz) |
| `remove_all_tiles` | 1 | Mit `remove_entry`: **Remove Mod Tattoos** und **Remove Mod Piercings** bekommen eine zweite Kachel, die jedes Tattoo bzw. Piercing abnimmt, auch die des Spiels (sie bleiben im Inventar) |
| `remove_nails_entry` | 1 | Mit `remove_entry` bekommt auch das Nagelstudio so einen Eintrag (ein Reiter mit einer Kachel) |
| `remove_alert` | 0 | Im Test: die Meldung nach dem Entfernen ist der Hinweisbildschirm des Spiels mit Knopf statt einer Meldungskarte |
| `logo` | 1 | Kacheln der NPC-Styles zeigen `logo.png` |
| `mod_symbol` | 0 | Legt `symbol.png` über die rechte untere Ecke des Logos |
| `style_pictures` | 0 | Test: Zeigt ein Shop einen NPC-Style an deiner Figur, macht die Mod ein Bild davon und zeigt es statt des Logos auf der Kachel (gespeichert in `cache\pictures\`, Spiel im Fenster oder randlosen Fenster) |
| `random_beard` | 0 | Der Zufalls-Look gibt Jason auch einen zufälligen Bart mit zufälliger Farbe |
| `start_message` | 1 | Eine Meldung ein paar Sekunden nach dem Laden, dass der Mod geladen ist (nicht beim ersten Start, dann öffnet sich die Einrichtung) |
| `ready_message` | 1 | Mit `preload_npc_outfits=1`: eine zweite Meldung, sobald alle NPC-Styles geladen sind |
| `developer` | 0 | Für die Entwicklung: zusätzliche Log-Zeilen und eine Menü-Aktion, die Daten für die Generatoren in `tools/` schreibt |
| `groups` | alle | Arten von Styles, die geöffnet werden: `Hair,FacialHair,Brows,Makeup,Nails,Tattoos,Grills,Piercings` |

</details>

<details>
<summary><b>Weitere Schlüssel</b> (die meisten setzt das Menü des Mods)</summary>

| Schlüssel | Standard | Bedeutung |
|---|:---:|---|
| `menu_key_mod`, `menu_key_vk` | 3, 77 | Die Tastenkombination, die das Menü des Mods überall im Spiel öffnet: die gehaltenen Tasten (0 Strg + Umschalt, 1 Strg + Alt, 2 Umschalt + Alt, 3 Strg, 4 Alt, 5 aus) und die gedrückte Taste (77 = M; ein Buchstabe oder F1 bis F12) |
| `menu_pad` | right | Der Controller-Knopf, der das Menü des Mods öffnet, während `[Random] pad_hold` (R3) gehalten wird: `right`, `left`, `up`, `y`, `x` oder `none` |
| `notifications` | 2 | Wie viele Meldungen der Mod zeigt: 0 keine, 1 nur Probleme, 2 Probleme und Aktionen. Eine Meldung, dass angepasste Styles aus sind, ist immer ein Fenster, das man mit OK schließt |
| `shop_notices` | 1 | Meldungen erscheinen im eigenen kleinen Fenster des Mods; `0`: in der Hinweisbox des Spiels |
| `notice_corner` | 0 | Ecke dieses Fensters: 0 oben rechts, 1 oben links, 2 unten rechts, 3 unten links |
| `menu_sound_volume` | 20 | Das Menü des Mods spielt die Menü-Töne des Spiels (öffnen, schließen, bewegen, Reiter, auswählen, zurück); `0` schaltet sie aus. Wo die Töne des Spiels nicht erreichbar sind, spielt der Mod eigene kurze Töne in dieser Lautstärke (0 bis 100) |
| `menu_shade` | 1 | Wie dunkel die Seiten des Mod-Menüs über dem Spiel sind: `0` hell, `1` normal, `2` dunkel (Einstellungen > Menu shade) |
| `check_updates` | 1 | Fragt GitHub, ob es ein neueres Release gibt: beim Spielstart wird es in einem Popup angeboten (Start update, Later, Open changelog), später im Spiel nur mit einer kleinen Nachricht, die auf Settings > Updates zeigt |
| `update_check_minutes` | 30 | Wie oft die Prüfung während des Spielens wiederholt wird (0 = nur beim Spielstart) |
| `auto_update` | 0 | 1: Das Setup eines neueren Release wird beim Spielstart geladen und mit GitHubs SHA-256 geprüft. Installiert wird es erst, wenn du **Install when the game closes** wählst (Mod-Fenster > Settings > Updates) |
| `pause_icon` | 1 | Die ExtendedShops-Zeile im Pause-Menü zeigt das Logo des Mods |
| `body_fit` | 1 | Hat das Spiel denselben Style schon für deinen Körper, wird dieses Modell benutzt |
| `tattoo_hair` | 1 | Die Vorschauen von Kopf & Hals können bei Tattoos und Piercings des Mods die Haare zurückbinden |
| `logo_size` | 75 | Größe des Logos auf den Kacheln, in Prozent |
| `npc_outfit_keep_seconds`, `npc_outfits_max` | 90, 60 | Wie lange ein NPC-Outfit geladen bleibt, nachdem seine Styles zuletzt gezeigt wurden, und wie viele höchstens |

Der Abschnitt `[Random]` hält fest, was das Zufalls-Look-Panel setzt (Stil, Schleifenzeit, Lautstärke, Kategorien,
die Controller-Tasten), und `[Convert] game_folder=` nennt den Spielordner für das Anpassen der NPC-Styles. Findet der
Mod ihn nicht selbst, fragt das Anpassen beim Start in einem Ordnerfenster danach und merkt ihn sich hier; "Pick the
game folder" auf der Seite Fit NPC styles ändert ihn. `[Convert] fit_mode=` ist `as_needed` (getragene und angesehene
Styles werden dann angepasst; jedes Update stellt das einmal ein) oder `all` (jeder Style im Hintergrund, nach einem
Update, das das Anpassen verbessert, noch einmal).
`[Random] keys_off=` listet die Tasten, die im Tab Controls aus sind (zum Beispiel `panel_hide,tie_hair`); die
Controller-Kombination des Zufalls-Looks ist mit `pad_toggle=none` aus.

</details>

### Texte

Abschnitt `[Texts]`. Die Namen der Tabs, Menüpunkte und Kacheln des Mods und ein paar Meldungen lassen sich hier
ändern, zum Beispiel zum Übersetzen oder um dem Mod einen anderen Namen zu geben. Das eigene Menü des Mods und das
Zufalls-Look-Panel sind englisch.

<details>
<summary><b>Alle Texte und ihre Standardwerte</b></summary>

| Schlüssel | Standard |
|---|---|
| `mod_name` | `ExtendedShops` (Badge und Herkunftszeile der NPC-Styles, Titel der Startmeldung) |
| `npc_tab` | `NPCs` |
| `variants_tab` | `Variants` (Tab der Frisuren-Varianten) |
| `own_tab` | `Standard` (Tab der Artikel des Spiels in Facial Hair Color und Grillz) |
| `jason_tab`, `lucia_tab` | `Jason`, `Lucia` |
| `remove_entry`, `remove_tile` | `Remove Mod Styles` (Menüpunkt beim Friseur), `Remove Mod Hairstyles` (seine erste Kachel) |
| `remove_beards_tile`, `remove_makeup_tile` | `Remove Mod Beards`, `Remove Mod Make-up` (seine anderen Kacheln) |
| `remove_tattoos`, `remove_piercings`, `remove_grillz` | `Remove Mod Tattoos`, `Remove Mod Piercings`, `Remove Mod Grillz` (Menüpunkte im Tattoostudio) |
| `remove_nails` | `Remove Mod Nails` (Reiter im Nagelstudio) |
| `remove_all_tattoos`, `remove_all_piercings` | `Remove All Tattoos`, `Remove All Piercings` (die zweiten Kacheln) |
| `removed_message` | `The mod's styles were taken off this character.` |
| `start_message` | `Version {version} loaded` (`{version}` = Version des Mods) |
| `ready_message` | `All {count} NPC styles are ready` (nur mit `preload_npc_outfits=1`; `{count}` = Zahl der geladenen NPC-Styles) |
| `hair_variant` | `Variant` (Name der Varianten einer Frisuren-Kachel: Variant 1, 2, 3 ...) |
| `remove_beard_tile` | `Clean Shaven` |
| `alert_button` | `OK` (Knopf des Hinweisbildschirms mit `remove_alert=1`) |

</details>

### Logo und Symbol

`logo.png` und `symbol.png` in `bin\plugins\ExtendedShops\` lassen sich durch eigene Bilder ersetzen (PNG, quadratisch,
transparent, höchstens 512 × 512). Eine geänderte Datei gilt ab dem nächsten Spielstart. Quelle und Generator des Logos
liegen in [`assets/logo`](https://github.com/iMex6K/ExtendedShops/blob/main/assets/logo).

### Dateien

Alle in `bin\plugins\ExtendedShops\`. Oben liegen nur die Einstellungen, das Haupt-Log und die Dateien des Setups;
der Rest liegt in Ordnern (seit 1.1.0; der erste Start von 1.1.0 verschiebt die Dateien älterer Versionen dorthin,
gelöscht wird nichts). **Help > Open the mod folder** im Fenster des Mods öffnet ihn.

<details>
<summary><b>Alle Dateien</b></summary>

| Datei | Zweck |
|---|---|
| `ExtendedShops.ini` | Einstellungen |
| `ExtendedShops.log`, `ExtendedShops.previous.log` | Log dieser und der letzten Sitzung: Kopf, Kern des Mods und jede Warnung und jeder Fehler. **Bitte bei Fehlermeldungen anhängen.** |
| Ordner `logs\` | Ein Log pro Teil des Mods (`shop`, `styles`, `random`, `convert`, `fit`, `ui`, `update`, `dev`, `reload`, `install`), `summary.txt` (Zählung und Codes der Sitzung), `install_check.txt` (das Ergebnis der Installationsprüfung, wie auf der Menüseite Status), `archive\` (ältere Logs, nach 14 Tagen gelöscht). Siehe [Logs](#logs) |
| Ordner `data\` | Was du gemacht hast: `KeptStyles.txt` (gekaufte NPC-Styles pro Figur, zum Wiederanziehen nach dem Laden), `play_as.txt` (als welche Figur jede Hauptfigur spielt), `play_as_names.txt` (die Namen, die das Spiel den Figuren gibt, die du gesehen hast, für „nur getroffene Figuren“), `category_fixes.txt` und `copy_check.txt` (deine Sortierung von der Seite Styles), `TattooCameras.txt` (die Kameras, die du für NPC-Tattoos gewählt hast), `RandomLookBackup.txt` und `UnderwearBackup.txt` (dein eigener Look, solange Zufalls-Look oder Unterwäsche-Modus an sind, damit er auch nach einem Absturz zurückkommt), `UnderwearLook.txt` (die Unterwäsche-Sets für den Zufalls-Look), `install_check_seen.txt` (die störenden Mods, die dir die Installationsprüfung schon gemeldet hat), `stats.txt` (die Spielstatistik auf der Seite Start des Menüs) |
| Ordner `converter\` | Der Konverter, der Styles an deinen Körper anpasst: `esconvert.exe`, `ExtendedShops Converter.exe` (passt sie ohne das Spiel an), `convert_models.txt` (die Modelle, die er umwandelt), `game_folder.txt` (der Spielordner, für das Konverter-Fenster), `converted.txt`, `convert_*.txt` (was er angepasst hat, sein Fortschritt und seine Fehler), `convert_tidy.request` (nach einem fertigen Lauf: nicht gelistete angepasste Dateien werden beim nächsten Start gelöscht), `reported_styles.txt` (Styles, die du als falsch gemeldet hast), `body_fit_running.txt`, `body_fit_paused.txt` und `body_fit_unclear_ends.txt` (die Absturz-Sicherung: umgewandelte Styles in Gebrauch, nach einem Absturz abgeschaltet, Sitzungen ohne erkanntes Ende) und der Ordner `converted\` mit den angepassten Dateien und `copies\` mit den Kopien der Styles für den anderen Körper |
| Ordner `cache\` | Was der Mod beim Spielen vom Spiel gelernt hat (`catalog.txt` mit Shop-Listen und Artikeln, `hair_kit_models.txt`, `pictures\` mit den Style-Bildern, ...). Wird neu angelegt, wenn du ihn löschst |
| Ordner `reports\` | Für dich zum Lesen oder Senden: `ExtendedShops_report_<Zeit>.zip` und `ExtendedShops_worn_styles.txt` von der Seite Help, `exports\ExtendedShops_sorting_<Zeit>.txt` von der Seite Styles |
| Ordner `update\` | Das Update im Spiel: das geladene Setup, sein Installations-Log und `backup-<Version>\` (deine Dateien vor dem Update) |
| Ordner `dev\` | Nur mit `developer=1`: Dumps und Tabellen der Entwickler-Werkzeuge |
| `before-1.1.0\` in einem Ordner | Nur wenn das Update auf 1.1.0 eine Datei doppelt fand (die alte oben und eine neuere in ihrem Ordner): die alte liegt dort. Nichts darin wird benutzt; lösch es, wenn alles läuft |
| `logo.png`, `symbol.png` | Kachelbild und Symbol |
| `installed.txt`, `Uninstall ExtendedShops.exe` | Vom Setup-Programm: die Liste der installierten Dateien und der Uninstaller |

</details>

<a name="logs"></a>

### Logs

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-status.jpg" alt="Die Seite Status: was jeder Teil des Mods gerade tut"><br><sub>Die Seite Status: was jeder Teil des Mods gerade tut</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/iMex6K/ExtendedShops/main/docs/screenshots/menu-logs.jpg" alt="Die Seite Logs: die Logdateien und ihr Platz"><br><sub>Die Seite Logs: die Logdateien und ihr Platz</sub></td>
  </tr>
</table>

`ExtendedShops.log` enthält den Kopf (Version, Runner, Spiel, Figur, Einstellungen), den Kern und jede Warnung und
jeden Fehler aller Teile. Jeder Teil schreibt seine eigene Datei in `logs\`: `shop`, `styles`, `random`, `convert`,
`fit`, `ui`, `update`, `dev`, `reload` (Hot Reloads) und `install` (die Installationsprüfung). `logs\summary.txt` zählt die Zeilen und Codes jeder Sitzung und
sagt, wie sie endete; sie wird beim Schließen des Spiels geschrieben, eine Sekunde nach jeder Warnung oder jedem Fehler
und bei einem Absturz, mit der Stelle, an der er passierte. Einen Absturz, den sie nicht sehen konnte, nennt sie beim
nächsten Start.

Jede Zeile hat dieselben Spalten: `Zeit | Stufe | Bereich | Code | Text | Schlüssel=Wert`. Stufen sind `ERROR`, `WARN`,
`INFO` (immer geschrieben) und `DEBUG`, `TRACE` (nur mit `developer=1`). Jede Warnung und jeder Fehler hat einen festen
Code wie `CONV-E01`; [die Log-Codes](https://github.com/iMex6K/ExtendedShops/blob/main/docs/notes/log-codes.md) listen sie mit Bedeutung und wahrscheinlicher Ursache. Dieselbe Zeile
viele Male hintereinander wird einmal geschrieben, gefolgt von `same as above xN`. Die Logs räumen sich selbst auf: eine
volle Datei (4 MB bei `ExtendedShops.log`, 2 MB bei einem Teil) kommt nach `logs\archive\`, die Dateien der letzten
Sitzung bleiben als `.previous.log` und kommen beim nächsten Start ins Archiv, und archivierte Dateien werden nach 14
Tagen gelöscht oder sobald das Archiv größer als 64 MB wird (die ältesten zuerst). Nach einem Update entfernt der erste
Start außerdem Logdateien früherer Versionen, die nichts mehr schreibt. Das Menü des Mods zeigt sie auf der Seite **Logs**. Abschnitt `[Log]` der ini:
`level` (`info`, `warn`, `error`), `debug_areas` / `trace_areas` (mit `developer=1`: `all` oder eine Liste wie
`styles,convert`), `archive_days`, `archive_mb`.
