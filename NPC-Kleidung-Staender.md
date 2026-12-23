<!-- Written by tools/sync_wiki.py from docs/guide.de.md. Edit that file in the repository, not this page. -->
[English](NPC-clothing-racks) · **Deutsch** · [Übersicht](Startseite)

<a name="npc-kleidung-staender"></a>

## Wo du NPC-Kleidung findest

NPC-Kleidung hängt an den Ständern der Kleidungsgeschäfte, zusammen mit den Teilen des Ladens von derselben Art
(Schalter `npc_clothing`). NPC-Poloshirts hängen zum Beispiel am T-Shirt-Ständer und NPC-Helme am Army-Cap-Ständer.
Jasons und Lucias Ständer enthalten nur Teile, die für ihren Körper gemacht sind.

- **Accessoires** (Taschen, Handschuhe, Hüte, Brillen, Schmuck, Uhren, Masken) stehen in der ersten Tabelle jeder
  Figur. Sie nennt für jede Art den Ständer und die Läden, die ihn haben. Arten, für die das Spiel keinen Ständer hat,
  hängen am Ständer einer ähnlichen Art: Handschuhe bei den Armbändern, Kopfhörer bei den Mützen und Hüten.
- **Kleidung und Schuhe** stehen in den Tabellen danach. Sie zeigen jeden Ständer nach Art, mit seinen Läden.
- **Standorte** stehen in der letzten Tabelle. Sie zeigt, in welchen Gegenden jede Kette Läden hat.

Die Zahl ist die Gesamtzahl der NPC-Teile für diesen Ständer. Mit `all_styles_everywhere=1` verkauft jeder dieser
Läden alle davon. Mit `all_styles_everywhere=0` verkauft jeder Laden etwa die Hälfte der Teile, die zu seinem Stil
passen, und die Auswahl ist in jedem Laden anders. 247 und die meisten Souvenir- und Waffenläden verkaufen dann keine
NPC-Kleidung. Die Ladennamen sind die der englischen Spielversion.

<!-- npc-racks:start (written by tools/gen_npc_garments.py, do not edit by hand) -->
#### Accessoires und Besonderes für Jason

| Was | Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---|---:|---|
| Anhänger | Anhänger | 117 | MID (alle 3 Läden) |
| Armreifen | Armreifen | 77 | Coquina Box; Dock Ring Souvenirs; Dollar Domain; Hamlet Thrift; Island Gifts; Knick Knack Paddle Shack; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Sunshine Sally's; The Wonder Whale; Vice Style |
| Army-Caps | Army-Caps | 45 | Chuck's Tackle & Shot; Gellhorn Outfitters; Iron & Oak; Phil's Ammu-Nation; Quickscope; Vice City Firearms |
| Badeanzüge | Badeshorts | 12 | Bargain World; Billie's Key Lento Gift Shop; De'Luge Swimwear; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; MID (alle 3 Läden); Nola (alle 5 Läden); The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Waves |
| Bandanas | Bandanas | 77 | Stock 305; Suburban |
| Baseballcaps | Baseballcaps | 1527 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Beach Please; Billie's Key Lento Gift Shop; Chuck's Tackle & Shot; Coastal Souvenirs; Dirt Merchants; Dr Froogal; Drip Drops; Endzone (alle 4 Läden); Eris; Flip Flop House; Gellhorn Outfitters; Gifts A GoGo; Hamlet Thrift; Iron & Oak; Island Dreams; Key Lento Kahuna; King Gator Adventure Golf; Larry's Lagoon; Leroy's; Little Cuba Souvenir Store; Lost Mines Souvenirs; MID (alle 3 Läden); Nifty Threads Island Wear; Phil's Ammu-Nation; Podium Sports (alle 6 Läden); Poppers Convenience; Prestige Firearms; Quickscope; Sarena's Bargain Store; Slinger (alle 6 Läden); Stock 305; Telegraphe; The Rusty Anchor; The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Trotman's; Urban Legendz; Vice City Firearms; Vice Vinyl; Washed Ashore Souvenirs; Waves; Xero store (Ambrosia); Yard sale (Key Lento); Yard sale (Port Gellhorn) |
| Cat-Eye-Sonnenbrillen | Cat-Eye-Sonnenbrillen | 17 | This / That (alle 4 Läden) |
| Cowboyhüte | Cowboyhüte | 59 | Yard sale (Port Gellhorn) |
| Eckige Brillen | Eckige Brillen | 96 | This / That (alle 4 Läden) |
| Eckige Sonnenbrillen | Eckige Sonnenbrillen | 252 | 247 (alle 11 Läden); A&L Surf Mart; Aline's Thrift Store; Bargain World; De'Luge Swimwear; Dr Froogal; Flip Flop House; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Sarena's Bargain Store; Xero store (Belville) |
| Einweg-Armbänder | Einweg-Armbänder | 14 | Aline's Thrift Store |
| Elegante Uhren | Elegante Uhren | 37 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden) |
| Fedoras | Fedoras | 75 | Billie's Key Lento Gift Shop; Little Cuba Souvenir Store |
| Fischerhüte | Fischerhüte | 138 | A&L Surf Mart; Bargain World; De'Luge Swimwear; Dr Froogal; The Wonder Whale; Urban Legendz |
| Freizeituhren | Freizeituhren | 216 | Aline's Thrift Store; Bargain World; Hamlet Thrift; MID (alle 3 Läden); Nola (alle 5 Läden) |
| Fußkettchen | Kettenarmbänder | 4 | Dr Froogal; This / That (alle 4 Läden) |
| Geflochtene Armbänder | Geflochtene Armbänder | 25 | Hamlet Thrift |
| Halsketten | Halsketten | 129 | De'Luge Swimwear; This / That (alle 4 Läden) |
| Handschuhe | Perlenarmbänder | 142 | Aline's Thrift Store; Coquina Box; Dock Ring Souvenirs; Dollar Domain; Island Gifts; Knick Knack Paddle Shack; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Sunshine Sally's; The Wonder Whale; Vice Style |
| Handtücher und Duschhauben | Badeshorts | 20 | Bargain World; Billie's Key Lento Gift Shop; De'Luge Swimwear; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; MID (alle 3 Läden); Nola (alle 5 Läden); The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Waves |
| Helme, Stirnlampen, Helmkameras, Sportlichter | Army-Caps | 153 | Chuck's Tackle & Shot; Gellhorn Outfitters; Iron & Oak; Phil's Ammu-Nation; Quickscope; Vice City Firearms |
| Holster, Abzeichen, Namensschilder, Aufnäher, Werkzeuggürtel, SWAT- und Schutzausrüstung, Verbände | Arbeitshosen | 218 | Hamlet Thrift; Iron & Oak; Suburban |
| Kettenarmbänder | Kettenarmbänder | 71 | Dr Froogal; This / That (alle 4 Läden) |
| Kopfhörer | Mützen | 41 | Alpha Convenience Store (Gellhorn); Bargain World; Dr Froogal; MID (alle 3 Läden); Suburban |
| Kostüme (Tier, Dämon, Held) und ihre Teile | Kapuzenjacken | 51 | Aline's Thrift Store; Alpha Sports (alle 6 Läden) |
| Krawatten, Fliegen, Halstücher | Anzugjacken | 76 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden) |
| Mützen | Mützen | 162 | Alpha Convenience Store (Gellhorn); Bargain World; Dr Froogal; MID (alle 3 Läden); Suburban |
| Nippel-Tape | Badehosen und Bikinihosen | 2 | De'Luge Swimwear |
| Perlenarmbänder | Perlenarmbänder | 25 | Aline's Thrift Store; Coquina Box; Dock Ring Souvenirs; Dollar Domain; Island Gifts; Knick Knack Paddle Shack; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Sunshine Sally's; The Wonder Whale; Vice Style |
| Pilotenbrillen | Pilotenbrillen | 164 | Bargain World; De'Luge Swimwear; Nola (alle 5 Läden); Suburban; The Wonder Whale |
| Rechteckige Brillen | Rechteckige Brillen | 199 | Stock 305 |
| Rechteckige Sonnenbrillen | Rechteckige Sonnenbrillen | 53 | Bargain World; Dr Froogal; Ferruccio Tucci (alle 5 Läden); Hamlet Thrift; Prestige Firearms |
| Runde Sonnenbrillen | Runde Sonnenbrillen | 56 | Bargain World; Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden); The Wonder Whale; Vice City Firearms; Yard sale (Key Lento) |
| Schlauchschals | Schlauchschals | 45 | Chuck's Tackle & Shot |
| Schutz-, Sport- und Taucherbrillen | Runde Sonnenbrillen | 40 | Bargain World; Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden); The Wonder Whale; Vice City Firearms; Yard sale (Key Lento) |
| Schutz-Sonnenbrillen | Schutz-Sonnenbrillen | 17 | Stock 305 |
| Schutzbrillen | Schutzbrillen | 36 | Thrillbilly Mud Club |
| Siegelringe | Siegelringe | 156 | Bargain World |
| Socken | Sportshorts | 72 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Endzone (alle 4 Läden); Eris; Hamlet Thrift; MID (alle 3 Läden); Stock 305; Suburban |
| Spaßbrillen | Spaßbrillen | 17 | Billie's Key Lento Gift Shop |
| Sport- und taktische Masken | Sport- und taktische Masken | 140 | Bargain World; Suburban |
| Sport-Sonnenbrillen | Sport-Sonnenbrillen | 457 | Bargain World; Chuck's Tackle & Shot; Flip Flop House; Gellhorn Outfitters; Hamlet Thrift; Iron & Oak; Island Dreams; Stock 305; Suburban |
| Stirnbänder | Stirnbänder | 151 | Eris |
| Sturmhauben | Sturmhauben | 74 | Aline's Thrift Store; Quickscope; Stock 305; Suburban |
| Taschen, Rucksäcke, Bauchtaschen, Gürtelschnallen, Hosenträger | Trainingsjacken (Sportläden) | 115 | Endzone (alle 4 Läden) |

#### Kleidung für Jason

**Jacken und Kapuzenpullis**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Anzugjacken<br><sub>auch Krawatten, Fliegen, Halstücher</sub> | 188 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden) |
| Arbeitsjacken | 10 | Hamlet Thrift; MID (alle 3 Läden) |
| Baseballjacken | 12 | Aline's Thrift Store; Endzone (alle 4 Läden); Suburban |
| Blazer | 28 | This / That (alle 4 Läden) |
| Blousons | 14 | Dr Froogal |
| Bomberjacken | 143 | Eris; Nifty Threads Island Wear; Stock 305; Suburban; This / That (alle 4 Läden) |
| Coach-Jacken | 22 | Endzone (alle 4 Läden) |
| Harrington-Jacken | 11 | Bargain World; MID (alle 3 Läden) |
| Hemdjacken | 10 | This / That (alle 4 Läden) |
| Jeansjacken | 62 | Aline's Thrift Store; Bargain World; Dr Froogal; Hamlet Thrift; Slinger (alle 6 Läden); Stock 305 |
| Kapuzenjacken<br><sub>auch Kostüme (Tier, Dämon, Held) und ihre Teile</sub> | 106 | Aline's Thrift Store; Alpha Sports (alle 6 Läden) |
| Kapuzenpullis | 131 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Drip Drops; MID (alle 3 Läden); Stock 305; Suburban; The Wonder Whale; Urban Legendz |
| Leder-Racerjacken | 19 | Dr Froogal |
| Trainingsjacken | 37 | Aline's Thrift Store; Eris |
| Trainingsjacken (Sportläden)<br><sub>auch Taschen, Rucksäcke, Bauchtaschen, Gürtelschnallen, Hosenträger</sub> | 115 | Endzone (alle 4 Läden) |
| Westen | 82 | Suburban |

**Hemden, Shirts und Oberteile**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Basketballtrikots | 81 | Aline's Thrift Store; Endzone (alle 4 Läden); Eris |
| Businesshemden | 253 | Ferruccio Tucci (alle 5 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Diensthemden | 87 | Hamlet Thrift |
| Freizeithemden | 445 | Aline's Thrift Store; Alpha Convenience Store (Gellhorn); Bargain World; De'Luge Swimwear; Dr Froogal; Ferruccio Tucci (alle 5 Läden); Hamlet Thrift; Little Cuba Souvenir Store; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Phil's Ammu-Nation; Slinger (alle 6 Läden); Suburban; This / That (alle 4 Läden); Yard sale (Port Gellhorn) |
| Henley-Shirts | 27 | This / That (alle 4 Läden) |
| Kubahemden | 282 | Aline's Thrift Store; Bargain World; Nola (alle 5 Läden) |
| Poloshirts | 300 | Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Suburban; This / That (alle 4 Läden) |
| Sport-Basisoberteile | 36 | Eris; Nifty Threads Island Wear |
| Sporttrikots | 66 | Aline's Thrift Store; Endzone (alle 4 Läden); Eris; MID (alle 3 Läden) |
| Sweatshirts | 45 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Billie's Key Lento Gift Shop; Drip Drops; Eris; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; Nifty Threads Island Wear; Slinger (alle 6 Läden); Stock 305; The Wonder Whale; Urban Legendz; Vice Vinyl; Waves |
| Sweatshirts mit Reißverschluss | 2 | Alpha Sports (alle 6 Läden); Suburban; This / That (alle 4 Läden) |
| Sweatshirts mit V-Ausschnitt | 19 | This / That (alle 4 Läden) |
| T-Shirts | 1164 | 247 (Bayside, Downtown, Millport, Washington Beach); Ajax Gym; Aline's Thrift Store; Alpha Convenience Store (Gellhorn); Alpha Sports (alle 6 Läden); Bargain World; Beach Please; Billie's Key Lento Gift Shop; Chuck's Tackle & Shot; Coastal Auto Care; Coastal Souvenirs; Coquina Box; De'Luge Swimwear; Delgado & Sons; Dirt Merchants; Dock Ring Souvenirs; Dollar Domain; Dr Froogal; Drip Drops; Dynamix Fitness; Endzone (alle 4 Läden); Eris; Ferruccio Tucci (alle 5 Läden); Frontier Adventure Golf; Gellhorn Outfitters; Gifts A GoGo; Hamlet Thrift; Hollow Earth Stall; Iron & Oak; Island Dreams; Island Gifts; Key Lento Kahuna; Knick Knack Paddle Shack; Larry's Lagoon; Leroy's; Little Cuba Souvenir Store; Lost Mines Souvenirs; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Phil's Ammu-Nation; Poppers Convenience; Prestige Firearms; Quickscope; Sarena's Bargain Store; Sea Swell Gifts; Slinger (alle 6 Läden); Souvenir Shop; Starboard Souvenirs; Stock 305; Suburban; Sunshine Sally's; Telegraphe; The Rusty Anchor; The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Trotman's; Urban Legendz; Venus Fitness; Vice City Firearms; Vice Style; Vice Vinyl; Washed Ashore Souvenirs; Waves; Xero store (Ambrosia); Xero store (Belville); XYZ Market; Yard sale (Key Lento); Zenith |
| Taktische Hemden | 22 | Hamlet Thrift; Iron & Oak |
| Tanktops | 266 | 247 (Emerald Springs, Hamlet, Key Lento, Ocean Beach, Port Gellhorn, West Kalaga, West Vice-Dale County); A&L Surf Mart; Alpha Sports (alle 6 Läden); Beach Please; Billie's Key Lento Gift Shop; Chuck's Tackle & Shot; Coastal Auto Care; Coastal Souvenirs; De'Luge Swimwear; Dirt Merchants; Dr Froogal; Eris; Ferruccio Tucci (alle 5 Läden); Gellhorn Outfitters; Gifts A GoGo; Hamlet Thrift; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Leroy's; Little Cuba Souvenir Store; Lost Mines Souvenirs; Nifty Threads Island Wear; Nola (alle 5 Läden); Phil's Ammu-Nation; Prestige Firearms; Quickscope; Rico's Convenience Store; Sarena's Bargain Store; Slinger (alle 6 Läden); Suburban; Telegraphe; The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Vice City Firearms; Washed Ashore Souvenirs; Waves; Xero store (Belville) |

**Hosen, Shorts und Röcke**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Anzughosen | 206 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Arbeitshosen<br><sub>auch Holster, Abzeichen, Namensschilder, Aufnäher, Werkzeuggürtel, SWAT- und Schutzausrüstung, Verbände</sub> | 284 | Hamlet Thrift; Iron & Oak; Suburban |
| Arbeitsshorts | 38 | Thrillbilly Mud Club |
| Badeshorts<br><sub>auch Badeanzüge; Handtücher und Duschhauben</sub> | 406 | Bargain World; Billie's Key Lento Gift Shop; De'Luge Swimwear; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; MID (alle 3 Läden); Nola (alle 5 Läden); The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Waves |
| Boardshorts | 56 | Bargain World |
| Cargohosen | 274 | Dr Froogal; MID (alle 3 Läden); Nifty Threads Island Wear; Phil's Ammu-Nation; Suburban |
| Cargoshorts | 156 | Bargain World; Chuck's Tackle & Shot; Gellhorn Outfitters; MID (alle 3 Läden); Nifty Threads Island Wear; Phil's Ammu-Nation; Quickscope; Suburban; The Wonder Whale; Vice City Firearms |
| Chinos | 137 | De'Luge Swimwear; Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Chinoshorts | 85 | De'Luge Swimwear; Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Jeans | 487 | Aline's Thrift Store; Bargain World; Dr Froogal; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear; Slinger (alle 6 Läden); Stock 305; This / That (alle 4 Läden) |
| Jeansshorts | 99 | Dr Froogal; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear; Slinger (alle 6 Läden) |
| Jogginghosen | 285 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Drip Drops; Endzone (alle 4 Läden); Eris; Suburban; This / That (alle 4 Läden); Urban Legendz |
| Leggings (Unterschicht) | 5 | Eris |
| Sportshorts<br><sub>auch Socken</sub> | 220 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Endzone (alle 4 Läden); Eris; Hamlet Thrift; MID (alle 3 Läden); Stock 305; Suburban |
| Sportshorts (wenige) | 2 | Suburban |
| Taktische Shorts | 7 | Nifty Threads Island Wear |
| Trainingsshorts | 55 | Alpha Sports (alle 6 Läden); Eris |

**Unterwäsche und Bademode**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Badehosen und Bikinihosen<br><sub>auch Nippel-Tape</sub> | 170 | De'Luge Swimwear |

**Schuhe**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Arbeitsstiefel | 32 | Callus (alle 5 Läden); Hamlet Thrift; Nifty Threads Island Wear; WHS (alle 5 Läden) |
| Budapester | 314 | Callus (alle 5 Läden); Ferruccio Tucci (alle 5 Läden) |
| Chelsea-Boots | 100 | Ferruccio Tucci (alle 5 Läden) |
| Clogs und Espadrilles | 58 | Flip Flop House; WHS (alle 5 Läden) |
| Flip-Flops | 186 | A&L Surf Mart; Aline's Thrift Store; Billie's Key Lento Gift Shop; Callus (alle 5 Läden); Coquina Box; De'Luge Swimwear; Delgado & Sons; Dock Ring Souvenirs; Dollar Domain; Eris; Flip Flop House; Island Gifts; Key Lento Kahuna; Knick Knack Paddle Shack; Larry's Lagoon; Lost Mines Souvenirs; Nifty Threads Island Wear; Podium Sports (alle 6 Läden); Rico's Convenience Store; Sarena's Bargain Store; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Suburban; Sunshine Sally's; The Wonder Whale; Vice Style; Waves; WHS (alle 5 Läden); XYZ Market |
| Holzfällerstiefel | 59 | Dr Froogal; Stock 305; This / That (alle 4 Läden); WHS (alle 5 Läden) |
| Loafer | 180 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Mokassins | 18 | Flip Flop House; WHS (alle 5 Läden) |
| Sandalen | 91 | De'Luge Swimwear; Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Sneaker | 563 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Callus (alle 5 Läden); Dr Froogal; Endzone (alle 4 Läden); Eris; Flip Flop House; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Podium Sports (alle 6 Läden); Slinger (alle 6 Läden); Stock 305; Suburban; This / That (alle 4 Läden); WHS (alle 5 Läden); Yard sale (Key Lento); Yard sale (Port Gellhorn) |
| Stoffschuhe | 107 | Aline's Thrift Store; Bargain World; Dr Froogal; Flip Flop House; MID (alle 3 Läden); Nifty Threads Island Wear |
| Taktische Stiefel | 137 | Iron & Oak |

#### Accessoires und Besonderes für Lucia

| Was | Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---|---:|---|
| Anhänger | Anhänger | 216 | Bargain World |
| Anzugjacken | Blazer | 23 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Armreifen | Armreifen | 150 | Bargain World; Coquina Box; Dock Ring Souvenirs; Dollar Domain; Ferruccio Tucci (alle 5 Läden); Hamlet Thrift; Island Gifts; Knick Knack Paddle Shack; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Stock 305; Sunshine Sally's; The Wonder Whale; Vice Style |
| Army-Caps | Army-Caps | 20 | Bargain World; Chuck's Tackle & Shot; Gellhorn Outfitters; Iron & Oak; Phil's Ammu-Nation; Quickscope; Vice City Firearms |
| Badeanzüge | Sport-Badeanzüge | 19 | Alpha Sports (alle 6 Läden); Billie's Key Lento Gift Shop; Eris; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; Suburban; The Wonder Whale; This / That (alle 4 Läden); Waves |
| Bandanas | Bandanas | 44 | Stock 305; Suburban |
| Baseballcaps | Baseballcaps | 669 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Beach Please; Billie's Key Lento Gift Shop; Chuck's Tackle & Shot; Coastal Souvenirs; Dirt Merchants; Dr Froogal; Drip Drops; Endzone (alle 4 Läden); Eris; Flip Flop House; Gellhorn Outfitters; Gifts A GoGo; Hamlet Thrift; Iron & Oak; Island Dreams; Key Lento Kahuna; King Gator Adventure Golf; Larry's Lagoon; Leroy's; Little Cuba Souvenir Store; Lost Mines Souvenirs; MID (alle 3 Läden); Nifty Threads Island Wear; Phil's Ammu-Nation; Podium Sports (alle 6 Läden); Poppers Convenience; Prestige Firearms; Quickscope; Sarena's Bargain Store; Slinger (alle 6 Läden); Telegraphe; The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club; Trotman's; Urban Legendz; Vice City Firearms; Vice Vinyl; Washed Ashore Souvenirs; Waves; Xero store (Ambrosia); Yard sale (Port Gellhorn) |
| Cat-Eye-Sonnenbrillen | Cat-Eye-Sonnenbrillen | 238 | Ferruccio Tucci (alle 5 Läden); Flip Flop House; MID (alle 3 Läden) |
| Cowboyhüte | Cowboyhüte | 10 | Yard sale (Port Gellhorn) |
| Creolen | Creolen | 4 | MID (alle 3 Läden); Stock 305; This / That (alle 4 Läden) |
| Eckige Brillen | Rechteckige Brillen | 66 | Stock 305; Suburban; This / That (alle 4 Läden) |
| Eckige Sonnenbrillen | Eckige Sonnenbrillen | 215 | 247 (alle 11 Läden); A&L Surf Mart; Bargain World; Dr Froogal; Ferruccio Tucci (alle 5 Läden); Flip Flop House; Sarena's Bargain Store; Stock 305; Xero store (Belville) |
| Einweg-Armbänder | Einweg-Armbänder | 53 | Aline's Thrift Store |
| Elegante Uhren | Elegante Uhren | 6 | Ferruccio Tucci (alle 5 Läden) |
| Fedoras | Fedoras | 23 | Billie's Key Lento Gift Shop; Little Cuba Souvenir Store |
| Fischerhüte | Fischerhüte | 91 | A&L Surf Mart; Bargain World; De'Luge Swimwear; Dr Froogal; Stock 305; Suburban; The Wonder Whale; Urban Legendz |
| Freizeituhren | Freizeituhren | 144 | Aline's Thrift Store; Hamlet Thrift; MID (alle 3 Läden) |
| Fußkettchen | Kettenarmbänder | 15 | Dr Froogal; Nola (alle 5 Läden); Stock 305 |
| Geflochtene Armbänder | Geflochtene Armbänder | 29 | Hamlet Thrift |
| Haarbänder und Perücken | Fischerhüte | 19 | A&L Surf Mart; Bargain World; De'Luge Swimwear; Dr Froogal; Stock 305; Suburban; The Wonder Whale; Urban Legendz |
| Halsketten | Halsketten | 68 | De'Luge Swimwear; Stock 305 |
| Handschuhe | Perlenarmbänder | 121 | Aline's Thrift Store; Coquina Box; Dock Ring Souvenirs; Dollar Domain; Island Gifts; Knick Knack Paddle Shack; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Sunshine Sally's; The Wonder Whale; Vice Style |
| Handtücher und Duschhauben | Sport-Badeanzüge | 8 | Alpha Sports (alle 6 Läden); Billie's Key Lento Gift Shop; Eris; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; Suburban; The Wonder Whale; This / That (alle 4 Läden); Waves |
| Helme, Stirnlampen, Helmkameras, Sportlichter | Army-Caps | 110 | Bargain World; Chuck's Tackle & Shot; Gellhorn Outfitters; Iron & Oak; Phil's Ammu-Nation; Quickscope; Vice City Firearms |
| Holster, Abzeichen, Namensschilder, Aufnäher, Werkzeuggürtel, SWAT- und Schutzausrüstung, Verbände | Bomberjacken | 95 | Aline's Thrift Store; Endzone (alle 4 Läden); Eris; Stock 305 |
| Kettenarmbänder | Kettenarmbänder | 97 | Dr Froogal; Nola (alle 5 Läden); Stock 305 |
| Kopfhörer | Fischerhüte | 29 | A&L Surf Mart; Bargain World; De'Luge Swimwear; Dr Froogal; Stock 305; Suburban; The Wonder Whale; Urban Legendz |
| Kopftücher | Kopftücher | 55 | Aline's Thrift Store; De'Luge Swimwear |
| Kostüme (Tier, Dämon, Held) und ihre Teile | Bodys und Ganzkörperanzüge | 13 | Eris; Ferruccio Tucci (alle 5 Läden) |
| Krawatten, Fliegen, Halstücher | Blazer | 31 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Körperketten | Perlen-Halsketten | 4 | MID (alle 3 Läden) |
| Mützen | Mützen | 43 | Suburban |
| Nippel-Tape | Balconette-BHs | 9 | Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden) |
| Perlenarmbänder | Perlenarmbänder | 46 | Aline's Thrift Store; Coquina Box; Dock Ring Souvenirs; Dollar Domain; Island Gifts; Knick Knack Paddle Shack; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Sunshine Sally's; The Wonder Whale; Vice Style |
| Perlenketten | Perlenketten | 109 | De'Luge Swimwear; The Wonder Whale |
| Pilotenbrillen | Pilotenbrillen | 140 | Bargain World; Nola (alle 5 Läden); The Wonder Whale |
| Rechteckige Brillen | Rechteckige Brillen | 208 | Stock 305; Suburban; This / That (alle 4 Läden) |
| Rechteckige Sonnenbrillen | Rechteckige Sonnenbrillen | 78 | Bargain World; Dr Froogal; Hamlet Thrift; MID (alle 3 Läden); Prestige Firearms |
| Ringe | Ringe | 167 | Bargain World |
| Runde Sonnenbrillen | Runde Sonnenbrillen | 70 | Bargain World; De'Luge Swimwear; Nifty Threads Island Wear; Nola (alle 5 Läden); The Wonder Whale; Vice City Firearms; Yard sale (Key Lento) |
| Schlauchschals | Schlauchschals | 33 | Chuck's Tackle & Shot |
| Schutz-, Sport- und Taucherbrillen | Runde Sonnenbrillen | 19 | Bargain World; De'Luge Swimwear; Nifty Threads Island Wear; Nola (alle 5 Läden); The Wonder Whale; Vice City Firearms; Yard sale (Key Lento) |
| Schutzbrillen | Schutzbrillen | 17 | Thrillbilly Mud Club |
| Socken | Sport-Leggings und Basis-Shorts | 16 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Eris |
| Sonnenhüte | Sonnenhüte | 17 | De'Luge Swimwear |
| Spaßbrillen | Spaßbrillen | 6 | Billie's Key Lento Gift Shop |
| Sport- und taktische Masken | Sport- und taktische Masken | 71 | Bargain World; Suburban |
| Sport-Sonnenbrillen | Sport-Sonnenbrillen | 203 | Aline's Thrift Store; Bargain World; Chuck's Tackle & Shot; De'Luge Swimwear; Flip Flop House; Gellhorn Outfitters; Hamlet Thrift; Iron & Oak; Island Dreams; MID (alle 3 Läden); Nola (alle 5 Läden); Stock 305; Suburban; This / That (alle 4 Läden) |
| Stirnbänder | Stirnbänder | 87 | Eris |
| Sturmhauben | Sturmhauben | 14 | Aline's Thrift Store; Quickscope; Stock 305; Suburban |
| Taschen, Rucksäcke, Bauchtaschen, Gürtelschnallen, Hosenträger | Trainingsjacken | 117 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Endzone (alle 4 Läden); Eris; MID (alle 3 Läden); Suburban |
| Visoren | Visoren | 181 | Bargain World; Dr Froogal; Endzone (alle 4 Läden); Flip Flop House |

#### Kleidung für Lucia

**Jacken und Kapuzenpullis**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Baseballjacken | 2 | Endzone (alle 4 Läden) |
| Bikerjacken | 20 | Dr Froogal; Nifty Threads Island Wear |
| Blazer<br><sub>auch Anzugjacken; Krawatten, Fliegen, Halstücher</sub> | 122 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Bomberjacken<br><sub>auch Holster, Abzeichen, Namensschilder, Aufnäher, Werkzeuggürtel, SWAT- und Schutzausrüstung, Verbände</sub> | 220 | Aline's Thrift Store; Endzone (alle 4 Läden); Eris; Stock 305 |
| Jeansjacken | 45 | Aline's Thrift Store; Bargain World; Dr Froogal; Hamlet Thrift; MID (alle 3 Läden); Slinger (alle 6 Läden); Stock 305; This / That (alle 4 Läden) |
| Kapuzenjacken | 95 | Alpha Sports (alle 6 Läden); MID (alle 3 Läden); Nifty Threads Island Wear; Suburban; Vice Vinyl |
| Kapuzenpullis | 63 | Aline's Thrift Store; Drip Drops; Eris; The Wonder Whale; Urban Legendz |
| Leder-Racerjacken | 32 | Dr Froogal |
| Pelzjacken | 7 | Stock 305 |
| Strickjacken | 30 | MID (alle 3 Läden); This / That (alle 4 Läden) |
| Trainingsjacken<br><sub>auch Taschen, Rucksäcke, Bauchtaschen, Gürtelschnallen, Hosenträger</sub> | 175 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Endzone (alle 4 Läden); Eris; MID (alle 3 Läden); Suburban |

**Hemden, Shirts und Oberteile**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Basketballtrikots | 52 | Aline's Thrift Store; Endzone (alle 4 Läden); Eris |
| Bauchfreie T-Shirts | 195 | Ajax Gym; Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Chuck's Tackle & Shot; Dr Froogal; Drip Drops; Endzone (alle 4 Läden); Hamlet Thrift; Island Dreams; MID (alle 3 Läden); Nifty Threads Island Wear; Slinger (alle 6 Läden); Stock 305; The Rusty Anchor; The Wonder Whale; Urban Legendz |
| Businesshemden | 163 | Ferruccio Tucci (alle 5 Läden) |
| Bustiers | 33 | Stock 305; This / That (alle 4 Läden) |
| Freizeithemden | 329 | Bargain World; De'Luge Swimwear; Dr Froogal; Hamlet Thrift; Little Cuba Souvenir Store; MID (alle 3 Läden); Nifty Threads Island Wear; Phil's Ammu-Nation; Slinger (alle 6 Läden); This / That (alle 4 Läden); Yard sale (Port Gellhorn) |
| Korsetts | 19 | MID (alle 3 Läden); Slinger (alle 6 Läden); This / That (alle 4 Läden) |
| Kurze Hemden | 93 | Alpha Convenience Store (Gellhorn); Bargain World; Hamlet Thrift; Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Kurze Tanktops | 357 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Dr Froogal; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Suburban; The Wonder Whale; This / That (alle 4 Läden); Thrillbilly Mud Club |
| Raglan-Shirts | 4 | MID (alle 3 Läden) |
| Sport-Basisoberteile | 70 | Alpha Sports (alle 6 Läden); Eris |
| Sporttrikots | 86 | Aline's Thrift Store; Endzone (alle 4 Läden); Eris |
| Sweatshirts | 31 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Billie's Key Lento Gift Shop; Eris; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; Nifty Threads Island Wear; The Wonder Whale; Waves |
| T-Shirts | 689 | 247 (Bayside, Downtown, Millport, Washington Beach); Ajax Gym; Aline's Thrift Store; Alpha Convenience Store (Gellhorn); Bargain World; Beach Please; Billie's Key Lento Gift Shop; Coastal Auto Care; Coastal Souvenirs; Coquina Box; De'Luge Swimwear; Delgado & Sons; Dirt Merchants; Dock Ring Souvenirs; Dollar Domain; Dr Froogal; Ferruccio Tucci (alle 5 Läden); Frontier Adventure Golf; Gellhorn Outfitters; Gifts A GoGo; Hamlet Thrift; Hollow Earth Stall; Iron & Oak; Island Gifts; Key Lento Kahuna; Knick Knack Paddle Shack; Larry's Lagoon; Leroy's; Little Cuba Souvenir Store; Lost Mines Souvenirs; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Phil's Ammu-Nation; Poppers Convenience; Prestige Firearms; Quickscope; Sarena's Bargain Store; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Suburban; Sunshine Sally's; Telegraphe; The Wonder Whale; This / That (alle 4 Läden); Trotman's; Urban Legendz; Venus Fitness; Vice City Firearms; Vice Style; Vice Vinyl; Washed Ashore Souvenirs; Waves; Xero store (Ambrosia); Xero store (Belville); XYZ Market; Yard sale (Key Lento); Zenith |
| Taktische Hemden | 3 | Iron & Oak |
| Tanktops | 436 | 247 (Emerald Springs, Hamlet, Key Lento, Ocean Beach, Port Gellhorn, West Kalaga, West Vice-Dale County); A&L Surf Mart; Beach Please; Billie's Key Lento Gift Shop; Chuck's Tackle & Shot; Coastal Auto Care; Coastal Souvenirs; Dirt Merchants; Dr Froogal; Dynamix Fitness; Gellhorn Outfitters; Gifts A GoGo; Hamlet Thrift; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Leroy's; Little Cuba Souvenir Store; Lost Mines Souvenirs; MID (alle 3 Läden); Nola (alle 5 Läden); Phil's Ammu-Nation; Prestige Firearms; Quickscope; Rico's Convenience Store; Sarena's Bargain Store; Slinger (alle 6 Läden); Stock 305; Telegraphe; The Wonder Whale; This / That (alle 4 Läden); Venus Fitness; Vice City Firearms; Washed Ashore Souvenirs; Waves; Xero store (Belville); Zenith |
| Trägerlose Tops | 100 | Aline's Thrift Store; De'Luge Swimwear; Stock 305; This / That (alle 4 Läden) |

**Hosen, Shorts und Röcke**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Anzughosen | 139 | Ferruccio Tucci (alle 5 Läden); This / That (alle 4 Läden) |
| Bleistiftröcke | 270 | De'Luge Swimwear; Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden); Nola (alle 5 Läden); Stock 305; Suburban; This / That (alle 4 Läden) |
| Cargohosen | 357 | Alpha Sports (alle 6 Läden); De'Luge Swimwear; Dr Froogal; Iron & Oak; MID (alle 3 Läden); Nifty Threads Island Wear; Nola (alle 5 Läden); Phil's Ammu-Nation; Stock 305; Suburban; This / That (alle 4 Läden) |
| Cargoshorts | 53 | Chuck's Tackle & Shot; Gellhorn Outfitters; Phil's Ammu-Nation; Quickscope; Thrillbilly Mud Club; Vice City Firearms |
| Chinoshorts | 49 | Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); This / That (alle 4 Läden) |
| Freizeitshorts | 16 | MID (alle 3 Läden); The Wonder Whale; This / That (alle 4 Läden) |
| Hotpants | 45 | Bargain World |
| Jeans | 378 | Aline's Thrift Store; Bargain World; Dr Froogal; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear; Slinger (alle 6 Läden); Stock 305; This / That (alle 4 Läden) |
| Jeansshorts | 195 | Bargain World; De'Luge Swimwear; Dr Froogal; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear; Slinger (alle 6 Läden); Suburban; This / That (alle 4 Läden) |
| Jogginghosen | 122 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Drip Drops; Endzone (alle 4 Läden); Eris; Hamlet Thrift; Suburban; Urban Legendz |
| Leggings | 214 | Alpha Sports (alle 6 Läden); Dr Froogal; Eris; Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden) |
| Schlauchröcke | 124 | De'Luge Swimwear; Nola (alle 5 Läden); Stock 305; This / That (alle 4 Läden) |
| Sport-Leggings und Basis-Shorts<br><sub>auch Socken</sub> | 129 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Eris |
| Sportshorts | 37 | Aline's Thrift Store; Bargain World; Eris; Suburban |
| Trainingsshorts | 57 | Endzone (alle 4 Läden) |

**Kleider und Einteiler**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Bodys und Ganzkörperanzüge<br><sub>auch Kostüme (Tier, Dämon, Held) und ihre Teile</sub> | 71 | Eris; Ferruccio Tucci (alle 5 Läden) |
| Cocktail- und Maxikleider | 175 | De'Luge Swimwear; This / That (alle 4 Läden) |
| Jumpsuits | 42 | Ferruccio Tucci (alle 5 Läden) |
| Minikleider | 145 | Aline's Thrift Store; Bargain World; Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden); Nola (alle 5 Läden); Stock 305; Suburban; This / That (alle 4 Läden) |
| Overalls (kurz) | 40 | Alpha Sports (alle 6 Läden); Suburban |
| Sommerkleider | 113 | De'Luge Swimwear; MID (alle 3 Läden); This / That (alle 4 Läden) |
| T-Shirt-Kleider | 23 | The Wonder Whale |

**Unterwäsche und Bademode**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Badeanzüge mit tiefem Ausschnitt | 65 | De'Luge Swimwear; Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden) |
| Badehosen und Bikinihosen | 360 | De'Luge Swimwear; MID (alle 3 Läden); This / That (alle 4 Läden); Thrillbilly Mud Club |
| Balconette-BHs<br><sub>auch Nippel-Tape</sub> | 99 | Ferruccio Tucci (alle 5 Läden); MID (alle 3 Läden) |
| Bikini-Oberteile | 550 | Alpha Sports (alle 6 Läden); De'Luge Swimwear; MID (alle 3 Läden); Stock 305; Suburban; This / That (alle 4 Läden); Thrillbilly Mud Club |
| Bustier-BHs | 4 | Nola (alle 5 Läden) |
| Dessous-Bodys | 13 | Ferruccio Tucci (alle 5 Läden) |
| Neckholder-Badeanzüge | 95 | De'Luge Swimwear |
| Sport-Badeanzüge<br><sub>auch Badeanzüge; Handtücher und Duschhauben</sub> | 130 | Alpha Sports (alle 6 Läden); Billie's Key Lento Gift Shop; Eris; Island Dreams; Key Lento Kahuna; Larry's Lagoon; Lost Mines Souvenirs; Suburban; The Wonder Whale; This / That (alle 4 Läden); Waves |
| Sport-BHs | 123 | Alpha Sports (alle 6 Läden); Eris |
| Strings | 192 | De'Luge Swimwear |
| Tangas | 76 | De'Luge Swimwear; This / That (alle 4 Läden) |

**Schuhe**

| Hängt an diesem Ständer | NPC-Teile | Läden mit diesem Ständer |
|---|---:|---|
| Arbeitsstiefel | 51 | Dr Froogal; Hamlet Thrift |
| Ballerinas | 39 | Flip Flop House |
| Clogs und Espadrilles | 72 | Flip Flop House; WHS (alle 5 Läden) |
| Cowboystiefel | 42 | Hamlet Thrift |
| Flip-Flops | 202 | A&L Surf Mart; Aline's Thrift Store; Billie's Key Lento Gift Shop; Coquina Box; De'Luge Swimwear; Delgado & Sons; Dock Ring Souvenirs; Dollar Domain; Eris; Flip Flop House; Island Gifts; Key Lento Kahuna; Knick Knack Paddle Shack; Larry's Lagoon; Lost Mines Souvenirs; Nifty Threads Island Wear; Podium Sports (alle 6 Läden); Rico's Convenience Store; Sarena's Bargain Store; Sea Swell Gifts; Souvenir Shop; Starboard Souvenirs; Stock 305; Sunshine Sally's; The Wonder Whale; This / That (alle 4 Läden); Vice Style; Waves; XYZ Market |
| Freizeitstiefel | 21 | Nifty Threads Island Wear; Stock 305 |
| Holzfällerstiefel | 72 | WHS (alle 5 Läden) |
| Kniehohe Stiefel | 39 | Callus (alle 5 Läden); Nola (alle 5 Läden) |
| Pumps | 345 | Callus (alle 5 Läden); Ferruccio Tucci (alle 5 Läden); Nola (alle 5 Läden); Stock 305 |
| Sandalen | 229 | Callus (alle 5 Läden); Flip Flop House; MID (alle 3 Läden); WHS (alle 5 Läden) |
| Sneaker | 548 | Aline's Thrift Store; Alpha Sports (alle 6 Läden); Bargain World; Callus (alle 5 Läden); Dr Froogal; Endzone (alle 4 Läden); Eris; Flip Flop House; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear; Podium Sports (alle 6 Läden); Slinger (alle 6 Läden); Stock 305; Suburban; WHS (alle 5 Läden); Yard sale (Key Lento); Yard sale (Port Gellhorn) |
| Stiefeletten | 111 | This / That (alle 4 Läden); WHS (alle 5 Läden) |
| Stoffschuhe | 124 | Flip Flop House; Hamlet Thrift; MID (alle 3 Läden); Nifty Threads Island Wear |

#### Wo die Ketten ihre Läden haben

| Kette | Gegenden |
|---|---|
| 247 | Bayside, Downtown, Emerald Springs, Hamlet, Key Lento, Millport, Ocean Beach, Port Gellhorn, Washington Beach, West Kalaga, West Vice-Dale County |
| Alpha Sports | Downtown, Ocean Beach ×4, Waning Sands |
| Callus | Capri, Decor District, Ocean Beach ×2, Waning Sands |
| Endzone | Downtown, Ocean Beach ×2, Washington Beach |
| Ferruccio Tucci | Capri, Decor District, Ocean Beach ×2, Waning Sands |
| MID | Ocean Beach ×2, Waning Sands |
| Nola | Capri, Decor District, Ocean Beach ×2, Peacock Bay |
| Podium Sports | Downtown, Ocean Beach ×2, Southside, Tequesta, Waning Sands |
| Slinger | Decor District, Downtown, Ocean Beach, Peacock Bay, Southside, Tequesta |
| This / That | Decor District, Ocean Beach ×2, Waning Sands |
| WHS | Downtown ×2, Little Cuba, Ocean Beach, Port Gellhorn |
<!-- npc-racks:end -->
