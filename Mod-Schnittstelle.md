<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](Mod-API) · **Deutsch** · [Übersicht](Startseite)

<a name="mod-api"></a>

## Mod-API

Andere Mods können ein laufendes ExtendedShops nach seinen Styles fragen. Ein Look-Editor, ein Trainer oder ein
Outfit-Speicher bekommt Name und Art jedes NPC-Styles, den ExtendedShops in die Shops bringt, erkennt, ob ein Kit
einer davon ist, und sieht, welche Styles eine Figur gekauft hat. So kann er "NPC Hairstyle 17" anzeigen und
speichern statt eines unbekannten Kits, und einen gekauften Style anlassen, statt sein eigenes Teil darüberzulegen.

- **Liest nur.** Die API ruft nichts im Spiel auf, hookt nichts und ändert nichts. Solange keine Mod fragt, kostet
  sie nichts.
- **Keine harte Abhängigkeit.** Ohne ExtendedShops (oder mit einer Version vor 1.2.2) bekommt deine Mod einfach keine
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

### Die Dateien

| Datei | Was sie ist |
| --- | --- |
| [`sdk/extendedshops_api.h`](https://github.com/iMex6K/ExtendedShops/blob/main/sdk/extendedshops_api.h) | Die API: ein C-Header, für C und C++ (C99 / C++11 oder neuer) |
| [`sdk/example/es_api_example.cpp`](https://github.com/iMex6K/ExtendedShops/blob/main/sdk/example/es_api_example.cpp) | Kurze Beispiele: Name für ein Kit, ist es unseres, gekaufte Styles, alle Styles |

Diese zwei Dateien dürfen unverändert in eine andere Mod kopiert und mit ihr verteilt werden; das steht in ihrem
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
    return api->find_style(kit, &info) ? info.name : fallback;   // "NPC Hairstyle 17"
}
```

Mehr braucht eine Mod nicht. Der Rest dieses Kapitels erklärt jeden Teil.

### Wie deine Mod ExtendedShops findet

Beim Laden schreibt ExtendedShops die Adresse seiner Funktionstabelle als Hex-Zahl in die Umgebungsvariable
`EXTENDEDSHOPS_API` des Prozesses. `es_api_get()` aus dem Header liest die Variable, prüft die Kennzahl der Tabelle
(`ES_API_MAGIC`), ihre Hauptversion und ihre Größe und gibt dir die Tabelle oder `NULL`.

- **`NULL`** heißt: ExtendedShops ist nicht installiert, älter als 1.2.2 oder noch nicht geladen. Plugins laden in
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
| `uint32_t mod_version(char* text, uint32_t size)` | Die Version von ExtendedShops (`1.2.2`, oder `1.2.2-dev.1481` bei einem Test-Build), auf `size` Bytes gekürzt und immer mit 0 abgeschlossen. Gibt die volle Länge zurück, so merkst du einen zu kleinen Puffer. |
| `int32_t is_ready(void)` | 1, sobald die Namen da sind, 0 davor und nachdem ExtendedShops beendet wurde. |
| `uint32_t style_count(void)` | Wie viele Styles es gibt. |
| `int32_t style_at(uint32_t index, ES_StyleInfo* out)` | Der Style an `index` (0 bis Anzahl - 1, nach Kit sortiert): 1 und `out` gefüllt, 0 wenn es keinen gibt. |
| `int32_t find_style(uint32_t kit, ES_StyleInfo* out)` | 1, wenn `kit` ein Style von ExtendedShops ist (und `out` gefüllt, wenn es nicht `NULL` ist), sonst 0. Mit `NULL` fragst du nur, ob ein Kit unseres ist. |
| `uint32_t bought_styles(uint32_t model, uint32_t* kits, uint32_t capacity)` | Die in den Shops gekauften Styles eines Spielermodells. Schreibt bis zu `capacity` Kits nach `kits` (darf `NULL` sein) und gibt zurück, wie viele es sind: einmal mit `NULL, 0` für die Anzahl aufrufen, dann mit einem so großen Puffer. |
| `int32_t is_shop_open(void)` | 1, solange das Menü eines Style-Shops offen ist (Friseur, Tattoostudio, Nagelstudio). Ein Look-Editor kann warten, bis es zu ist, bevor er die Figur anzieht. |

`style_at` und `find_style` schreiben nur in ein `ES_StyleInfo`, dessen `size` mindestens die ihnen bekannte Größe
hat; setze `info.size = sizeof info` vor jedem Aufruf.

`model` ist der Modell-Hash, wie `ENTITY::GET_ENTITY_MODEL` ihn liefert: Jason `0x1545B75D`, Lucia `0x3F959856`. Eine
Mod, die einer Hauptfigur ein anderes Modell gibt (zum Beispiel "Body: theirs" in einem Charakter-Editor), bekommt
die eigene Liste dieses Modells; sie ist leer, bis mit diesem Modell etwas gekauft wurde.

### Ein Style (`ES_StyleInfo`)

| Feld | Bedeutung |
| --- | --- |
| `size` | Von dir gesetzt: `sizeof(ES_StyleInfo)`. |
| `kit` | Der Kit-Hash. Die Kit- und Inventar-Natives des Spiels nehmen ihn, und er ist der Item-Schlüssel des Styles in den Shops und im Spielstand. |
| `kind` | Eine der Arten unten. |
| `page` | Die Style-Seite innerhalb der Art, unten. |
| `flags` | Was sonst für den Style gilt, unten. |
| `same_as` | Ein anderes Kit, siehe Flags; 0 = keins. |
| `name` | Der Name, den die Shops zeigen, UTF-8, höchstens 95 Bytes: `NPC Hairstyle 17`, `NPC Beard 4`, `White Panels`, `ExtendedShops Logo`. |
| `kind_name` | Die Art als Wort, UTF-8: `NPC Hairstyle`, `NPC Hair Color`, `NPC Beard`, `NPC Moustache`, `NPC Beard Color`, `NPC Brows`, `NPC Makeup`, `NPC Nails`, `NPC Face Tattoo`, `NPC Tattoo`, `NPC Grillz`, `NPC Piercing`. |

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
15-17 weitere Schichten), 18 Nägel, 19 Nagel-Extras, 20 Gesichtstattoos, 21-23 Kopftattoos nach Stelle, 24 Tattoos
unterhalb des Kopfes, 45 Grillz; Piercings haben Seite 0.

**Flags**:

| Flag | Bedeutung |
| --- | --- |
| `ES_STYLE_IN_SHOPS` | Die Shops führen ihn. |
| `ES_STYLE_COPY` | Er sieht aus wie `same_as`, das die Shops stattdessen führen. Eine gekaufte oder behaltene Kopie zählt als dieser Style. |
| `ES_STYLE_VARIANT` | Eine Frisur mit Varianten auf einer Shop-Kachel; `same_as` ist das Kit der Kachel (bei einer Kopie bleibt `same_as` das Original). |
| `ES_STYLE_MOD_MADE` | Ein Kit, das ExtendedShops selbst baut (Grill-Farben, Spezial-Frisuren wie "ExtendedShops Logo"). Es gibt ihn nur, solange ExtendedShops läuft: Eine Mod, die ihn speichert, sollte ihn per Kit speichern und damit rechnen, dass er ohne ExtendedShops fehlt. |

**Namen** sind je Art durchnummeriert und behalten ihre Nummer von Version zu Version; ein herausgenommener Style
lässt seine Nummer frei. Frisuren mit demselben 3D-Modell teilen sich eine Nummer; eine Variante bekommt
`· Variant N` dazu. Der Name folgt nicht der Einstellung `mod_name` des Spielers, derselbe Style heißt also bei
jedem Spieler gleich. Die Namen sind englisch, wie in den Shops.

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

**Einen gekauften Style anlassen**, wenn deine Mod einen Look anlegt:

```cpp
for (uint32_t kit : pieces_of_my_look) {
    ES_StyleInfo info = {};
    info.size = sizeof info;
    if (api->find_style(kit, &info) && slot_holds_bought_style(info.kind, info.page))
        continue; // der Spieler hat für diesen Platz einen Style in ExtendedShops gekauft: anlassen
    apply(kit);
}
```

**Eine Version, die du brauchst** (eine Funktion, die nach 1.0 kam): `api->version_minor` vergleichen und prüfen,
dass `api->size` über diese Funktion hinausreicht, bevor du sie aufrufst.

### Versionen der API

- Die Tabelle beginnt mit `magic`, `version_major`, `version_minor` und `size`. Eine neue Funktion oder ein neues
  Feld kommt immer nur ans Ende, mit höherer Nebenversion. Nichts aus 1.0 wird je geändert oder entfernt.
- Eine andere Hauptversion wäre eine andere Tabelle; `es_api_get()` gibt `NULL` für eine Hauptversion, die es nicht
  kennt, so ruft eine alte Mod nie in einen Aufbau, für den sie nicht gebaut ist.

| API | ExtendedShops | Was kam |
| --- | --- | --- |
| 1.0 | 1.2.2 | `mod_version`, `is_ready`, `style_count`, `style_at`, `find_style`, `bought_styles`, `is_shop_open` |

### Fragen

- **Meine Mod lädt vor ExtendedShops, die Tabelle ist `NULL`.** Später noch einmal fragen, siehe "Wie deine Mod
  ExtendedShops findet".
- **`find_style` sagt 0 für ein Kit, das ein NPC trägt.** Dann verkauft das Spiel es in einem eigenen Shop (ein
  Spiel-Item, kein NPC-Style), oder ExtendedShops bietet es nicht an (Outfits und Kleidung sind keine Styles).
- **Kann meine Mod über die API Styles kaufen oder anziehen?** Nein. Die API liest nur. Zum Anziehen die Natives
  des Spiels mit dem Kit nutzen; ExtendedShops sieht das wie jeden anderen Look-Wechsel.
- **Komme ich an die Shop-Bilder eines Styles?** Nicht über die API; die Shops zeichnen sie zur Laufzeit aus dem
  Spiel.
- **Etwas fehlt.** Mach ein Issue auf GitHub auf, mit dem, was deine Mod braucht; neue Funktionen kommen ans Ende der
  Tabelle, ohne etwas kaputt zu machen.

