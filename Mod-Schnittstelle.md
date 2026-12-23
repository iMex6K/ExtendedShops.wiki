<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Mod-API) · **Deutsch** · [Übersicht](Startseite)

<a name="mod-api"></a>

## Mod-API

Andere Mods können ein laufendes ExtendedShops nach seinen Styles fragen. Ein Look-Editor, ein Trainer oder ein
Outfit-Speicher bekommt Name und Art jedes NPC-Styles, den ExtendedShops in die Shops bringt, erkennt, ob ein Kit
einer davon ist, und sieht, welche Styles eine Figur gekauft hat. So kann er "Wavy Lob" anzeigen und
speichern statt eines unbekannten Kits, und einen gekauften Style anlassen, statt sein eigenes Teil darüberzulegen.

- **Liest.** Die API ruft nichts im Spiel auf und hookt nichts. Das Einzige, was sie ändert, ist ein Platz, den der
  Spieler im Menü deines Mods geleert oder ersetzt hat (`release_slot`). Solange kein Mod fragt, kostet sie nichts.
- **Keine harte Abhängigkeit.** Ohne ExtendedShops (oder mit einer Version vor 1.3.0) bekommt dein Mod einfach keine
  Tabelle und läuft weiter wie bisher.
- **Jede Sprache, die C aufrufen kann.** Ein Header, keine Bibliothek zum Linken, kein Export zum Suchen.
- **Stabil.** Version 1.0 funktioniert in jedem späteren ExtendedShops; Neues kommt immer nur hinten dazu.

### Was sie beantwortet

| Frage | Funktion |
| --- | --- |
| Welche Version von ExtendedShops läuft? | `mod_version` |
| Sind die Namen schon da? | `is_ready` |
| Wie viele Styles gibt es, und welche? | `style_count`, `style_at` |
| Ist dieses Kit ein Style von ExtendedShops, und wie heißt er? | `find_style` |
| Welche Styles hat Jason (oder Lucia, oder ein anderes Modell) gekauft? | `bought_styles` |
| Ist gerade ein Style-Shop offen? | `is_shop_open` |
| Welche gekauften Styles lässt ExtendedShops im geladenen Spielstand an? | `active_styles` (1.1) |
| Ist dieser Style gekauft, an, oder hat der Look eines anderen Mods seinen Platz genommen? | `style_state` (1.1) |
| Nehmen zwei Kits denselben Platz am Körper ein? | `same_slot` (1.1) |
| Hat sich davon etwas geändert, seit ich zuletzt gefragt habe? | `change_count` (1.1) |
| Der Spieler hat in meinem Menü den Platz eines gekauften Styles geleert oder ersetzt: an meinen Mod geben | `release_slot` (1.1) |
| Welches Kit ist dieses Teil, das ich an der Figur gelesen habe, wirklich? | `original_kit` (1.2) |
| Welche NPC-Kleidung gibt es, und wie heißt sie? | `garment_count`, `garment_at`, `find_garment` (1.3) |
| Welche NPC-Kleidung besitzt Jason (oder Lucia)? | `bought_garments` (1.3) |
| Trägt die Hauptfigur ihren eigenen Look, oder läuft Random Look oder Play as? | `look_state`, `played_character` (1.3) |

### Die Dateien

| Datei | Was sie ist |
| --- | --- |
| [`sdk/extendedshops_api.h`](https://github.com/iMex6K/ExtendedShops/blob/main/sdk/extendedshops_api.h) | Die API: ein C-Header, für C und C++ (C99 / C++11 oder neuer) |
| [`sdk/example/es_api_example.cpp`](https://github.com/iMex6K/ExtendedShops/blob/main/sdk/example/es_api_example.cpp) | Kurze Beispiele: Name für ein Kit, ist es unseres, gekaufte Styles, alle Styles |

Diese zwei Dateien dürfen unverändert in einen anderen Mod kopiert und mit ihm verteilt werden; das steht in ihrem
eigenen Hinweis oben. Alles andere von ExtendedShops bleibt unter seiner [Lizenz](https://github.com/iMex6K/ExtendedShops/blob/main/LICENSE)
([Nutzungsbedingungen](https://github.com/iMex6K/ExtendedShops/blob/main/docs/TERMS.de.md)).

### Schnellstart

```cpp
#include "extendedshops_api.h"

// Ein Name für jedes Kit: der Name von ExtendedShops, wenn es einer seiner Styles ist, sonst dein eigener.
std::string name_of_kit(uint32_t kit, const std::string& fallback)
{
    const ES_Api* api = es_api_get();          // NULL: ExtendedShops ist (noch) nicht da
    if (!api || !api->is_ready())
        return fallback;
    ES_StyleInfo info = {};
    info.size = sizeof info;                   // vor jedem Aufruf setzen, der es füllt
    return api->find_style(kit, &info) ? info.name : fallback;   // "Wavy Lob"
}
```

Mehr braucht ein Mod nicht. Der Rest dieses Kapitels erklärt jeden Teil.

### Wie dein Mod ExtendedShops findet

Beim Laden schreibt ExtendedShops die Adresse seiner Funktionstabelle als Hex-Zahl in die Umgebungsvariable
`EXTENDEDSHOPS_API` des Prozesses. `es_api_get()` aus dem Header liest die Variable, prüft die Kennzahl der Tabelle
(`ES_API_MAGIC`), ihre Hauptversion und ihre Größe und gibt dir die Tabelle oder `NULL`.

- **`NULL`** heißt: ExtendedShops ist nicht installiert, älter als 1.3.0 oder noch nicht geladen. Plugins laden in
  keiner festen Reihenfolge, frag also nicht nur einmal beim eigenen Start, sondern dann, wenn du eine Antwort
  brauchst (beim Öffnen deines Menüs, im ersten Tick, beim Speichern eines Looks). `es_api_get()` jedes Mal
  aufzurufen kostet fast nichts.
- **Den Zeiger behalten ist in Ordnung.** Die Tabelle bleibt gültig, bis das Spiel schließt, auch über einen Hot
  Reload von ExtendedShops (unten).
- **Ohne den Header** (andere Sprache): Variable lesen, die Hex-Zahl als Zeiger nehmen, die ersten vier Bytes gegen
  `0x49504553`, `version_major` gegen 1 und `size` gegen die Größe der Tabelle von Version 1.0 prüfen, dann über die
  Funktionszeiger aufrufen. Der Aufbau der Tabelle steht im Header; alle Funktionen nutzen die C-Aufrufkonvention
  der Plattform (unter Windows x64 gibt es nur eine).

### Hot Reload, Threads, Zeitpunkt

- **Hot Reload.** VISE kann ein neues ExtendedShops einsetzen, während das Spiel läuft. Die alte Kopie bleibt im
  Speicher (sie hält sich selbst fest) und gibt ab dann jeden Aufruf an die Tabelle der neuen Kopie weiter. Ein
  gemerkter Tabellenzeiger antwortet also weiter mit aktuellen Daten. Solange keine Kopie geladen ist (zwischen dem
  Ende der alten und dem Start der neuen, oder nach dem Ende der letzten), antwortet jeder Aufruf "nicht bereit":
  `is_ready` 0, Anzahlen 0, `find_style` 0.
- **Änderungszähler.** `change_count` beginnt bei jeder Kopie wieder bei 0, nach einem Hot Reload kann er also
  kleiner sein als vorher: auf "ungleich" vergleichen, nie auf "größer".
- **Threads.** Jede Funktion darf aus jedem Thread aufgerufen werden, auch während der Skript-Thread des Spiels
  läuft. Keine wartet auf das Spiel.
- **Kosten.** `find_style` ist eine binäre Suche über etwa 6.300 Styles; `style_count` und `style_at` sind ein Blick
  in eine Liste; `bought_styles` kopiert eine kurze Liste unter einer Sperre. Jedes Frame fragen geht; einmal je Kit
  fragen und die Antwort behalten ist besser.
- **Wann die Namen da sind.** Die Namen gibt es direkt nach dem Laden von ExtendedShops (vor dem ersten Spielstand).
  `is_ready` sagt es dir; solange es nicht 1 sagt, ist `style_count` 0 und `find_style` findet nichts.

### Funktionen

Alle Funktionen sind Einträge der Tabelle (`api->find_style(...)`).

| Funktion | Antwort |
| --- | --- |
| `uint32_t mod_version(char* text, uint32_t size)` | Die Version von ExtendedShops (`1.3.0`, oder `1.3.0-dev.1481` bei einem Test-Build), auf `size` Bytes gekürzt und immer mit 0 abgeschlossen. Gibt die volle Länge zurück, so merkst du einen zu kleinen Puffer. |
| `int32_t is_ready(void)` | 1, sobald die Namen da sind, 0 davor und nachdem ExtendedShops beendet wurde. |
| `uint32_t style_count(void)` | Wie viele Styles es gibt. |
| `int32_t style_at(uint32_t index, ES_StyleInfo* out)` | Der Style an `index` (0 bis Anzahl - 1, nach Kit sortiert): 1 und `out` gefüllt, 0 wenn es keinen gibt. |
| `int32_t find_style(uint32_t kit, ES_StyleInfo* out)` | 1, wenn `kit` ein Style von ExtendedShops ist (und `out` gefüllt, wenn es nicht `NULL` ist), sonst 0. Mit `NULL` fragst du nur, ob ein Kit unseres ist. |
| `uint32_t bought_styles(uint32_t model, uint32_t* kits, uint32_t capacity)` | Die in den Shops gekauften Styles eines Spielermodells. Schreibt bis zu `capacity` Kits nach `kits` (darf `NULL` sein) und gibt zurück, wie viele es sind: einmal mit `NULL, 0` für die Anzahl aufrufen, dann mit einem so großen Puffer. |
| `int32_t is_shop_open(void)` | 1, solange das Menü eines Shops offen ist (Friseur, Tattoostudio, Nagelstudio, Kleiderständer), ab der ersten gezeigten Kachel. Ein Look-Editor kann warten, bis es zu ist, bevor er die Figur anzieht. |
| `uint32_t active_styles(uint32_t model, uint32_t* kits, uint32_t capacity)` (1.1) | Die gekauften Styles, die ExtendedShops diesem Modell im geladenen Spielstand anzieht: `bought_styles` ohne die, die dieser Spielstand nicht hat, und ohne die, deren Platz der Look eines anderen Mods genommen hat. **Diese Styles in Ruhe lassen.** Gleiche Argumente wie `bought_styles`. |
| `uint32_t style_state(uint32_t model, uint32_t kit)` (1.1) | Flags: `ES_STATE_BOUGHT` (in `bought_styles`), `ES_STATE_ACTIVE` (in `active_styles`), `ES_STATE_OTHER_MODS_SLOT` (gekauft, aber der Look eines anderen Mods hat seinen Platz gefüllt: der Platz gehört dieser Mod). 0: ExtendedShops hat mit diesem Kit an diesem Modell nichts zu tun. |
| `int32_t same_slot(uint32_t a, uint32_t b)` (1.1) | 1, wenn ein Kit das andere am Körper ersetzt: zwei beliebige Frisuren oder zwei Styles derselben Art und Seite (zwei Bärte, zwei Lippen-Make-ups). Geht auch mit den Kits des Spiels. Tattoos und Piercings stapeln sich: immer 0. |
| `uint32_t change_count(void)` (1.1) | Steigt, sobald sich die drei Antworten darüber geändert haben können: ein Kauf, ein Entfernen, ein Platz, der an einen anderen Mod geht oder zurückkommt, ein geladener Spielstand, ein Figurenwechsel. Bei deinen eigenen Ereignissen lesen und die Listen nur neu holen, wenn er sich geändert hat. |
| `uint32_t release_slot(uint32_t model, uint32_t kit)` (1.1) | **Nur wenn der Spieler im Menü deines Mods einen gekauften Style bewusst entfernt oder ersetzt hat.** Die gekauften Styles von `model` auf dem Platz von `kit` (der gekaufte Style selbst oder ein beliebiges Kit dieses Platzes, auch eines des Spiels) gehen an deinen Mod: ExtendedShops nimmt sie beim nächsten Tick ab und überlässt den Platz deinem Mod, auch nach dem Laden, bis der Spieler in einem Shop wieder einen Style dafür wählt. Sie bleiben gekauft. Gibt zurück, wie viele gekaufte Styles das sind (0: keiner da). |
| `uint32_t original_kit(uint32_t kit)` (1.2) | Ein an den Körper der Hauptfigur angepasstes Teil wird unter einem eigenen Hash von ExtendedShops getragen, den es nur gibt, solange es läuft. Gibt das Kit des Spiels, für das dieser Hash steht, und bei jedem anderen Kit `kit` selbst. **Jedes Kit, das du an einer Figur oder aus einem Look liest, hier durchgeben**, bevor du `find_style` oder `same_slot` fragst, es vergleichst oder speicherst. |
| `uint32_t garment_count(void)`, `int32_t garment_at(uint32_t index, ES_GarmentInfo* out)`, `int32_t find_garment(uint32_t kit, ES_GarmentInfo* out)` (1.3) | Die NPC-Kleidung, so wie `style_count`, `style_at` und `find_style` für die Styles. In den Style-Funktionen kommt Kleidung nicht vor. Sie antworten auch, wenn der Spieler NPC-Kleidung ausgeschaltet hat, denn ein gekauftes Teil bleibt ein Item. |
| `uint32_t bought_garments(uint32_t model, uint32_t* kits, uint32_t capacity)` (1.3) | Die NPC-Kleidung, die die Hauptfigur im geladenen Spielstand besitzt, getragen oder nicht. Argumente wie bei `bought_styles`. `ES_NOT_KNOWN`, bis sie gelesen ist: Der erste Aufruf stößt das an, es dauert einige Sekunden Spielzeit; neu fragen, wenn sich `change_count` geändert hat. Nach dem Laden und nach dem Schließen eines Shops wird neu gelesen. |
| `uint32_t look_state(uint32_t model)` (1.3) | `ES_LOOK_RANDOM`: Random Look läuft, was die Figur trägt, ist also nicht ihr eigener Look; nicht speichern. `ES_LOOK_PLAY_AS`: Die Hauptfigur wird als jemand anderes gespielt. 0: ihr eigener Look. |
| `uint64_t played_character(uint32_t model, char* name, uint32_t size)` (1.3) | Als wen die Hauptfigur gespielt wird: der 64-Bit-Modell-Hash der Figur, 0 für sie selbst; der Name kommt nach `name` (darf `NULL` sein). |

Die Funktionen von 1.1 gibt es nur, wenn `api->size >= ES_API_SIZE_1_1`, `original_kit` nur, wenn
`api->size >= ES_API_SIZE_1_2`, die von 1.3 nur, wenn `api->size >= ES_API_SIZE_1_3`; das vor dem Aufruf prüfen.

`style_at` und `find_style` schreiben nur in ein `ES_StyleInfo`, dessen `size` mindestens die ihnen bekannte Größe
hat; setze `info.size = sizeof info` vor jedem Aufruf.

`model` ist der Modell-Hash, wie `ENTITY::GET_ENTITY_MODEL` ihn liefert: Jason `0x1545B75D`, Lucia `0x3F959856`. Eine
Mod, die einer Hauptfigur ein anderes Modell gibt (zum Beispiel "Body: theirs" in einem Charakter-Editor), bekommt
die eigene Liste dieses Modells; sie ist leer, bis mit diesem Modell etwas gekauft wurde. Bei "Play as" von
ExtendedShops selbst behält die Hauptfigur ihr Modell und ihre Liste; als wen sie gespielt wird, sagt `played_character` (1.3).

### Ein Style (`ES_StyleInfo`)

| Feld | Bedeutung |
| --- | --- |
| `size` | Von dir gesetzt: `sizeof(ES_StyleInfo)`. |
| `kit` | Der Kit-Hash. Die Kit- und Inventar-Natives des Spiels nehmen ihn, und er ist der Item-Schlüssel des Styles in den Shops und im Spielstand. |
| `kind` | Eine der Arten unten. |
| `page` | Die Style-Seite innerhalb der Art, unten. |
| `flags` | Was sonst für den Style gilt, unten. |
| `same_as` | Ein anderes Kit, siehe Flags; 0 = keins. |
| `name` | Der Name, den die Shops zeigen, UTF-8, höchstens 95 Bytes: `Wavy Lob`, `Curly Goatee 3`, `White Panels`, `ExtendedShops Logo`. |
| `kind_name` | Die Art als Wort, UTF-8: `NPC Hairstyle`, `NPC Hair Color`, `NPC Beard`, `NPC Moustache`, `NPC Beard Color`, `NPC Brows`, `NPC Lashes`, `NPC Makeup`, `NPC Nails`, `NPC Face Tattoo`, `NPC Tattoo`, `NPC Grillz`, `NPC Piercing`. |

**Arten** (`enum ES_Kind`):

| Wert | Name | Was |
| --- | --- | --- |
| 0 | `ES_KIND_HAIR` | Frisuren (Seite 0) und Haarfarben (Seite 1) |
| 1 | `ES_KIND_FACIAL_HAIR` | Bärte, Schnurrbärte und ihre Farben |
| 2 | `ES_KIND_BROWS` | Brauen, Brauenfarben, Wimpern |
| 3 | `ES_KIND_MAKEUP` | Make-up-Schichten |
| 4 | `ES_KIND_NAILS` | Finger- und Fußnägel |
| 5 | `ES_KIND_TATTOO` | Tattoos, Gesicht und Körper |
| 6 | `ES_KIND_GRILLZ` | Grillz |
| 7 | `ES_KIND_PIERCING` | Piercings |

**Seiten**: 0 Frisuren, 1 Haarfarben, 3 Bärte, 4 Bartfarben, 5 Schnurrbärte, 6 Schnurrbartfarben, 7 Brauen,
8 Brauenfarben, 9 Wimpern, 10 Brauen-Extras, 11-17 Make-up-Schichten (11 Gesicht, 12 Augen, 13 Lippen, 14 Wangen,
15 Brauen, 16 Wimpern, 17 weitere), 18 Nägel, 19 Nagel-Extras, 20 Gesichtstattoos, 21-23 Kopftattoos nach Stelle, 24 Tattoos
unterhalb des Kopfes, 45 Grillz; Piercings haben Seite 0.

**Flags**:

| Flag | Bedeutung |
| --- | --- |
| `ES_STYLE_IN_SHOPS` | Die Shops führen ihn. |
| `ES_STYLE_COPY` | Er sieht aus wie `same_as`, das die Shops stattdessen führen. Eine gekaufte oder behaltene Kopie zählt als dieser Style. |
| `ES_STYLE_VARIANT` | Eine Frisur mit Varianten auf einer Shop-Kachel; `same_as` ist das Kit der Kachel (bei einer Kopie bleibt `same_as` das Original). |
| `ES_STYLE_MOD_MADE` | Ein Kit, das ExtendedShops selbst baut (die Grill-Farben). Es gibt ihn nur, solange ExtendedShops läuft: Ein Mod, der ihn speichert, sollte ihn per Kit speichern und damit rechnen, dass er ohne ExtendedShops fehlt. |

**Namen** sagen, was ein Style ist und oft, wer ihn trägt; Styles mit demselben Namen bekommen eine Nummer. Frisuren
mit demselben 3D-Modell teilen sich einen Namen; eine Variante bekommt `· Variant N` dazu. Die Namen sind in jeder
Menüsprache englisch (nur das Wort "Variant" folgt der Sprache des Spielers und der Ini) und können sich mit einer neuen
Version ändern: speichere das Kit, nie den Namen.

### Ein Teil NPC-Kleidung (`ES_GarmentInfo`, 1.3)

| Feld | Bedeutung |
| --- | --- |
| `size` | Von dir gesetzt: `sizeof(ES_GarmentInfo)`. |
| `kit` | Der Kit-Hash, auch der Item-Schlüssel in den Shops und im Spielstand. |
| `body` | Für wessen Körper es gemacht ist: `ES_BODY_FEMALE` (Lucia) oder `ES_BODY_MALE` (Jason). |
| `flags` | `ES_GARMENT_IN_SHOPS`: Ein Kleiderständer kann es führen. Ohne das Flag zeigt ein anderes Teil seinen Look, oder das Spiel kann es nicht zeichnen. |
| `game_item` | Das Kleidungsstück des Spiels, wie das es verkauft und einsortiert wird (ein Hemd bei einem Hemd). |
| `name` | Der Name, den die Shops zeigen, UTF-8: `Office Loafers`. |

### Beispiele

**Alle Styles in eine Datei**, für eine eigene Nachschlagetabelle:

```cpp
const ES_Api* api = es_api_get();
if (api && api->is_ready()) {
    for (uint32_t i = 0, n = api->style_count(); i < n; ++i) {
        ES_StyleInfo info = {};
        info.size = sizeof info;
        if (api->style_at(i, &info))
            fprintf(out, "%08X\t%s\t%s\n", info.kit, info.kind_name, info.name);
    }
}
```

**Die Styles, die Jason gekauft hat:**

```cpp
std::vector<uint32_t> kits(api->bought_styles(0x1545B75Du, nullptr, 0));
kits.resize(api->bought_styles(0x1545B75Du, kits.data(), (uint32_t)kits.size()));
```

**Die gekauften Styles anlassen**, wenn dein Mod einen Look anlegt (API 1.1):

```cpp
static uint32_t seen = ~0u;
static std::vector<uint32_t> active;
if (api->change_count() != seen) {   // die Liste nur neu holen, wenn sie sich geändert hat
    seen = api->change_count();
    active.resize(api->active_styles(model, nullptr, 0));
    active.resize(api->active_styles(model, active.data(), (uint32_t)active.size()));
}
for (uint32_t kit : pieces_of_my_look) {
    bool taken = false;
    for (uint32_t bought : active)
        taken = taken || api->same_slot(kit, bought);
    if (taken && !player_chose_this_slot_in_my_menu(kit))
        continue; // der Spieler hat für diesen Platz einen Style in ExtendedShops gekauft: anlassen
    apply(kit);
}
// und nie ein Kit aus `active` aus deinem Look nehmen
```

**Eine Version, die du brauchst** (eine Funktion, die nach 1.0 kam): `api->version_minor` vergleichen und prüfen,
dass `api->size` über diese Funktion hinausreicht, bevor du sie aufrufst.

### Mit ExtendedShops zusammenarbeiten

Wie ExtendedShops mit Styles umgeht, und was ein Mod, der die Figur anzieht (ein Look-Editor, ein Figurentausch,
ein Outfit-Speicher), tun sollte, damit beide Mods nebeneinander funktionieren.

**Wie ExtendedShops mit seinen Styles umgeht**

- Ein Style gehört dem Spieler nur, wenn er **in einem Shop gekauft** wurde. ExtendedShops bucht ihn wie das Spiel
  seine eigenen Items ins Inventar der Figur, so behält ihn der Spielstand, und merkt ihn sich je Spielermodell.
- ExtendedShops zieht die gekauften Styles nur bei eigenen Ereignissen an: geladener Spielstand, Figurenwechsel,
  Kauf, das eigene Anziehen und eine Prüfung kurz danach. Nichts prüft nach einem Timer, ob sie noch an sind.
- Lässt der Look eines anderen Mods einen gekauften Style weg und den Platz **leer**, legt ExtendedShops den Style
  zurück (in diesen Look, bevor das Spiel ihn anlegt, oder gleich danach).
- Legt der Look eines anderen Mods **ein eigenes Teil auf den Platz** eines gekauften Styles, gehört dieser Platz ab
  dann dem anderen Mod, auch nach Laden und Neustart. Der Style bleibt gekauft, `style_state` meldet
  `ES_STATE_OTHER_MODS_SLOT`, und er fällt aus `active_styles`. Der Platz kommt zu ExtendedShops zurück, wenn der
  Spieler in einem Shop einen Style dafür kauft oder anlegt.
- Ein Kit von ExtendedShops, das **ein anderer Mod selbst anlegt** (nicht gekauft), gehört für ExtendedShops nicht dem
  Spieler: es steht nie in `bought_styles`, und ExtendedShops legt es nach dem Laden nicht wieder an. Es nimmt es auch
  nicht ab, aber NPC-Kits laden nach dem Spielstart spät, und NPC-Tattoos legt das Spiel nach dem Laden nicht selbst
  wieder an. So ein Teil kommt meist erst zurück, wenn dein Mod seinen Look wieder anlegt. NPC-Make-up und -Nägel, die
  ungetragen und nicht gekauft im Inventar liegen, werden nach dem Spielstart einmal verbraucht.

**Was dein Mod tun sollte**

1. `es_api_get()` fragen, wenn du es brauchst. Gibt es `NULL` zurück, ist ExtendedShops nicht geladen, und dein Mod
   arbeitet ohne ihn.
2. Vor **jedem** Look, den du anlegst, die gekauften Styles kennen: `active_styles(model)`. Neu lesen, wenn sich
   `change_count()` geändert hat; Pollen ist nicht nötig.
3. **Nie ein Kit aus `active_styles` abnehmen** und es nie aus einem Look weglassen, den du baust.
4. **Nie ein eigenes Teil auf einen Platz legen, der einen davon hält** (`same_slot(dein_teil, gekauft) == 1`). Den
   gekauften Style dort lassen.
5. **Nur wenn der Spieler im Menü deines Mods etwas für genau diesen Platz wählt**, darf dein Teil den gekauften Style
   ersetzen, und nur dann darf der Platz leer werden. Genau dann `release_slot(model, kit)` aufrufen, beim Ersetzen
   und beim Entfernen: ExtendedShops nimmt den gekauften Style ab und überlässt den Platz deinem Mod (ohne den Aufruf
   sähe es ein Ersetzen erst, wenn dein Look angelegt wird, und einen geleerten Platz gar nicht: es legt den Style
   wieder an). Ein Teil, das dein Mod nur gemerkt, gewürfelt oder von einer anderen Figur übernommen hat, ist keine
   solche Wahl.
6. Das Kit des Spiels speichern, nie den Hash, den du an der Figur liest: erst durch `original_kit` geben (1.2).
   Nicht gekaufte Styles aus den Looks lassen, die dein Mod speichert, oder sie nach Kit speichern und damit rechnen,
   dass sie ohne ExtendedShops fehlen (`ES_STYLE_MOD_MADE`).
7. Keine Kits von ExtendedShops selbst ins Inventar buchen. Kaufen ist Sache der Shops.
8. Mit dem eigenen Anziehen warten, solange `is_shop_open()` 1 sagt: der Shop zeigt seine Vorschauen an der Figur.
9. Den Look nicht speichern, solange `look_state` `ES_LOOK_RANDOM` sagt (1.3): Er verschwindet, wenn Random Look endet.
10. NPC-Kleidung (`find_garment`) behandeln wie Kleidung des Spiels: anlassen, solange der Spieler nichts anderes wählt.

### Versionen der API

- Die Tabelle beginnt mit `magic`, `version_major`, `version_minor` und `size`. Eine neue Funktion oder ein neues
  Feld kommt immer nur ans Ende, mit höherer Nebenversion. Nichts aus 1.0 wird je geändert oder entfernt.
- Eine andere Hauptversion wäre eine andere Tabelle; `es_api_get()` gibt `NULL` für eine Hauptversion, die es nicht
  kennt, so greift ein alter Mod nie auf einen Aufbau zu, für den er nicht gebaut ist.

| API | ExtendedShops | Was kam |
| --- | --- | --- |
| 1.0 | 1.3.0 | `mod_version`, `is_ready`, `style_count`, `style_at`, `find_style`, `bought_styles`, `is_shop_open` |
| 1.1 | 1.3.0 | `active_styles`, `style_state`, `same_slot`, `change_count`, `release_slot` |
| 1.2 | 1.3.0 | `original_kit` |
| 1.3 | 1.3.0 | `garment_count`, `garment_at`, `find_garment`, `bought_garments`, `look_state`, `played_character` |

### Fragen

- **Mein Mod lädt vor ExtendedShops, die Tabelle ist `NULL`.** Später noch einmal fragen, siehe "Wie dein Mod
  ExtendedShops findet".
- **`find_style` sagt 0 für ein Kit, das ein NPC trägt.** Dann verkauft das Spiel es in einem eigenen Shop (ein
  Spiel-Item, kein NPC-Style), oder es ist Kleidung: `find_garment` fragen (1.3). Oder ExtendedShops hat das Kit an den Körper angepasst: erst
  `original_kit` fragen.
- **Kann mein Mod über die API Styles kaufen oder anziehen?** Nein. Die API kann nur den Platz eines gekauften Styles
  an deinen Mod geben (`release_slot`). Zum Anziehen die Natives des Spiels mit dem Kit nutzen; ExtendedShops sieht
  das wie jeden anderen Look-Wechsel.
- **Kann ein Luau-Skript von VISE sie nutzen?** Nicht direkt: Es braucht ein natives Plugin, das die Tabelle liest.
- **Komme ich an die Shop-Bilder eines Styles?** Nicht über die API; die Shops zeichnen sie zur Laufzeit aus dem
  Spiel.
- **Etwas fehlt.** Mach ein Issue auf GitHub auf, mit dem, was dein Mod braucht; neue Funktionen kommen ans Ende der
  Tabelle, bestehende bleiben unverändert.

