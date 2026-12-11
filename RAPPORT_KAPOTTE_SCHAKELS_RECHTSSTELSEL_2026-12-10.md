# Kapotte Schakels in het Nederlandse Rechtsstelsel
**Integrale Vijf-Lagen Verwijzingsaudit over Nederlandse Rijkswetten, Europese Regels, Decentrale Overheden en Rechtspraak**
*Peildatum: 10 december 2026 | 7.117 actieve rijksregelingen (uit 22.379 BWB-regelingen) · 105.304 decentrale regelingen (105.287 XML's) · 2.585 unieke EU-rechtshandelingen | 34.933 unieke rechtspraakdossiers na ontdubbeling (29.953 uitspraken NL topcolleges · 2.878 HvJ EU-zaken · 2.102 unieke EHRM-zaken uit 3.612 HUDOC-records) | 3.044,7 MB lokaal geverifieerde data (6 SQLite-databases + XML-cache)*

---

## Laag 1 — Hoofdsamenvatting (Bestuur, Politiek en Publiek)

### Vier kerncijfers in één oogopslag
- **≥ 1.572 (+ 345) — Zuivere nationale ketenbreuken (ondergrens V3):** 1.572 actieve verwijzingen naar een vervallen rijksartikel (ondergrens: +20 extra bij lid-splitsing van 154 opsommingsgevallen) + 345 ontbrekend; buiten Omgevingsrecht groeit hop-1 (1.320) naar 991 hop-2 (311 inter-wet) en 1.490 hop-3 (754 inter-wet).
- **609 + 2.251 — Vervallen & defecte EU-koppelingen:** 609 zuivere actieve BWBR-artikelen (in 205 NL-wetten) wijzen naar 269 vervallen EU-besluiten; daarnaast 2.251 misvormde CELEX-attributen en echte tikfouten bij geboorte.
- **10.186 + 1.569 — Decentrale artikelbreuken & spookregelingen:** 10.186 verwijzingen vanuit actieve decentrale organen naar vervallen rijksartikelen (+270 opgeheven = 10.456; 3.711 hard Niet-Omgevingsrecht; 914 geboren-dood treffers in 792 unieke besluiten); 34 opgeheven gemeenten houden 1.569 regels open.
- **15 + 2 — Rechterlijke botsingen in actief register:** 15 zuiver actieve NL-artikelen raken door het HvJ EU geheel of deels ongeldig verklaard EU-recht; Amsterdam Vob 1.2.4 lid 3 (512 dgn) en Flitskrediet (681 dgn) staan na onverbindendverklaring nog actief.

De Nederlandse burger wordt geacht de wet te kennen. Maar wie controleert of de overheid haar eigen wetgeving nog kent? Zodra een gewone burger de officiële rijks- en gemeenteregisters systematisch doorrekent, blijkt de Nederlandse wetgeving op duizenden plekken naar leegte te verwijzen.

Dit onderzoek rust niet op een losse woordzoeker over één databank, maar op een eigen geautomatiseerde meerlaagse verwijzingsanalyse (de achterliggende methodiek kan desgewenst op aanvraag worden toegelicht). Daarmee worden niet alleen losse teksten gelezen, maar de volledige verwijzingsstructuur en onderlinge samenhang doorgemeten over vijf rechtslagen heen — van rijkswetten en Europese richtlijnen tot 105.287 decentrale verordeningen en 34.933 unieke uitspraken en dossiers van de hoogste rechters.

De uitkomst is scherp en concreet: het Wetboek van Militair Strafrecht (artikel 54) koppelt in oorlogstijd nog strafverzwaring aan artikel 248a Sr, dat sinds juli 2024 uit de geldende Sr-XML verdwenen is (geboekt bij de 345 ontbrekende artikelen); de Opiumwet (artikel 2a lid 2) zondert handelingen uit met een verwijzing naar artikel 2.19 Wet dieren, dat in de XML als vervallen gemarkeerd staat; de Wet op het notarisambt (artikel 53d) noemt richtlijn 2017/1131/EU (een geldmarktfondsverordening) naast richtlijn 2019/1151 waar vennootschapsrichtlijn 2017/1132/EU hoort; en de splinternieuwe Energiewet 2026 begint in artikel 1.1 met Europese verordeningen en richtlijnen die al vóór haar inwerkingtreding waren ingetrokken.

Onder de landelijke wetten herhaalt het patroon zich op nog grotere schaal: 10.186 verwijzingen vanuit actieve decentrale overheden wijzen naar artikelen die uit nog bestaande rijkswetten zijn verdwenen (plus 270 bij opgeheven gemeenten = 10.456 totaal) — waarvan 3.711 keiharde gevallen buiten het Omgevingsrecht (zoals Participatiewet art. 12 en Gemeentewet art. 86/139). Binnen dat niet-Omgevingsrecht zijn 914 treffers (verspreid over 792 unieke besluiten) vastgesteld op of na de vervaldatum van het rijksartikel zonder dat ergens in het hele XML-document één woord overgangsrecht voorkomt. En 34 opgeheven fusiegemeenten hebben samen nog 1.569 'geldende' regelingen in het register staan.

Zelfs wanneer de hoogste bestuursrechter een regel uitdrukkelijk onverbindend verklaart, blijft het register achter: zowel artikel 1.2.4 lid 3 van de Amsterdamse Verordening op het binnenwater (512 dagen na ABRvS 16 juli 2025) als de Regeling aanpak flitskrediet (681 dagen na CBb 28 januari 2025) stonden op 10 december 2026 nog ongewijzigd als geldend online. Alle kerncijfers in dit rapport zijn bovendien als aantoonbaar conservatieve ondergrenzen berekend, waarna in Laag 2 per blok de sluitende filtertrechters, overgangsrecht, VNG-modelbesmetting (11,7 procentpunt van de gemeentelijke mediaan van 12,6 procent) en registergrenzen volgen.

> **Kader 1 — 'Vóór saldering' vs. 'ná saldering' en vier schaalgrenzen zonder tegenboeking**  
> Het Nederlandse wetgevingslandschap is geen glad continuüm met één universele klok, maar een hiërarchie van discrete schalen (EU/EHRM, Rijk, provincie/waterschap en gemeente) plus de rechtspraak. De geconsolideerde wettekst op wetten.overheid.nl werkt als een eindsaldo zonder bijbehorend transactiejournaal: oudere artikelen worden bij een wijzigingswet weggesaldeerd, maar op geen van de vier schaalgrenzen loopt een verplichte tegenboeking mee. Daardoor blijven lokaal formeel sluitende teksten over de schaalgrens heen ontoelaatbare schakels vasthouden — zowel door latere wijzigingswetten (herleidbaar via de historische versies van Bron) als al bij geboorte in het saldo (zoals Energiewet 2026, notariële richtlijntikfouten en 914 geboren-dood treffers in 792 unieke besluiten zonder overgangsrecht).

> **Kader 2 — Waarom 1.572 aantoonbaar een conservatieve ondergrens is (het lid-niveau bewijs)**  
> Ons V3-filter keek veiligheidshalve op heel-artikelniveau: zodra één artikellid een opsomming of overgangsformule bevatte, werd het gehele artikel buiten de 1.572 gehouden. Zo belandde Opiumwet art. 2a in het afgevoerde bakje van 154 opsommingslijsten puur omdat lid 1 naar 'lijst IA' verwijst, terwijl lid 2 een actieve strafuitsluitingsgrond koppelt aan het vervallen art. 2.19 Wet dieren. Een gerichte controle op lidniveau binnen alléén die 154 afgevoerde opsommingsgevallen haalt direct 20 echte actieve wetsfouten naar boven (onder meer Opiumwet art. 2a lid 2, Wet forensische zorg art. 1.1 -> Sr art. 38c, Besluit politiegegevens art. 4:3 lid 2 -> Bta art. 21, Nadere regeling kinderarbeid art. 1:1 lid 2 -> Arbobesluit art. 9.36, Besluit eigen bijdrage rechtsbijstand art. 2 lid 7 -> Vw 2000 art. 33, Besluit register onderwijsdeelnemers art. 6 en Systeemcode elektriciteit 2026 art. 10.27 lid 5). Niemand kan dus volhouden dat het cijfer 1.572 is opgeblazen; het tegendeel is empirisch bewezen.

> **Kader 3 — Midden-Groningen en de drie opgeheven voorgangers (Zuidbroek-dossier)**  
> Gemeente Midden-Groningen (ontstaan op 1 januari 2018 uit Menterwolde, Hoogezand-Sappemeer en Slochteren) zit met 38 van 348 regelingen (10,9 procent; 19 hard Niet-Omgevingsrecht = 5,5 procent) onder de landelijke mediaan van 12,6 procent. Toch leunen actieve regelingen als de Bouwverordening Midden-Groningen 2018 nog op vervallen Wabo- en Wbb-artikelen, en actieve aanwijzingsbesluiten voor toezichthouders (zoals CVDR626610_1 en CVDR660792_1) nog op de ingetrokken Wet werk en bijstand, Wabo en Wro. Artikel 28 van de Wet algemene regels herindeling laat voorschriften van opgeheven gemeenten hooguit twee jaar na herindeling gelden (tot 1 januari 2020), maar op 10 december 2026 stonden onder de drie voorgangers nog steeds 233 regelingen als 'geldend' in het register (67 Menterwolde, 53 Hoogezand-Sappemeer en 113 Slochteren).

![Figuur 1 — Vijf-Lagen Ketenkaart](visuals/01_keten_overzicht_5lagen.png)
*Figuur 1 — Vijf-lagen ketenkaart en omvang van de gemeten schalen op peildatum 10 december 2026.*

---

## Laag 2 — Analyse per Blok (Uniform Stramien 1 t/m 6)

### Blok 1 — Rijkswetten, AMvB's en Ministeriële Regelingen

> **Samenvattingsbox:** 7.117 actieve regelingen ingeladen uit BWB en gekoppeld aan 701.566 rijen in lean_verwijzingen.db (waarvan 581.286 getagde verwijzingen met gevulde doelwet). De trechter van 3.810 directe verwijzingen naar vervallen doelartikelen sluit exact op 1.572 zuivere ongeankerde ketenbreuken als aantoonbare ondergrens — én buiten het Omgevingsrecht groeit het ketennetwerk van 1.320 (hop-1) naar 991 (hop-2) en 1.490 (hop-3) artikelen.

**Populatie en noemer:** KOOP Basiswettenbestand (BWB) peildatum 2026-12-10: 7.117 actieve regelingen uit de catalogus van 22.379 regelingen, met 183.594 artikelrecords in bwb_wetteksten.db (197,2 MB) en xml_cache (1.235,2 MB over 8.056 XML's), gekruist met 701.566 rijen in lean_verwijzingen.db (243,8 MB; waarvan 581.286 getagde koppelingen uit all-tagged-refs.csv.gz met doelwet). 937 regelingen zonder genummerde artikelen (909 circulaires/beleidsregels en 28 zonder nr) zijn apart bewaard.

**Van ruw naar zuiver (sluitende filtertrechter):** De categorie GOED_NAAR_VERVALLEN (3.810 verwijzingen van geldige artikelen naar vervallen doelartikelen) sluit exact in vijf delen: 1.580 overgangs-/wijzigingsbepalingen + 192 afgebouwde kaderwetten (Wte 1995, WAZ) + 154 opsommings-/herkomstlijsten + 312 parser-misattributies + 1.572 zuivere ketenbreuken (1.145 artikelen in 816 wetten) = 3.810. Daarnaast liggen drie nevencategorieën elk met eigen sluiting: 345 (van 625) naar ontbrekende artikelen, 33 (van 57) interne ontbrekende schakels en 120 (van 218) naar nog niet in werking getreden artikelen (samen 2.070 zuivere artikelgaten op 4.710 kandidaten), plus 6.924 (van 16.054) naar geheel vervallen regelingen.

**Belangrijkste bevindingen:**
- Strafrechtelijke leemtes (gescheiden geboekt): Wetboek van Militair Strafrecht art. 54 koppelt oorlogsstrafverzwaring aan art. 248a Sr, dat sinds 1 juli 2024 uit de geldende Sr-XML ontbreekt (alle 21 artikelen van Wet seksuele misdrijven BWBR0049509 gecontroleerd op algemene omzetting: ontbreekt) en valt daarom onder de 345 GOED_NAAR_ONTBREKEND. Opiumwet art. 2a lid 2 wijst op het in de XML van Wet dieren vervallen art. 2.19; Regeling wapens en munitie art. 8 lid 3 op het in 2005 vervallen art. 250ter Sr.
- Empirisch ondergrensbewijs binnen de 154 afgevallen opsommingslijsten: omdat V3 op heel-artikelniveau filterde, belandde Opiumwet art. 2a (vanwege 'lijst IA' in lid 1) in de 154 opsommingsgevallen. Een lid-voor-lid hercontrole haalt binnen alléén die 154 gevallen direct 20 echte actieve wetsfouten terug (o.a. Opiumwet art. 2a lid 2, Wet forensische zorg art. 1.1 -> art. 38c Sr, Besluit politiegegevens art. 4:3 lid 2 -> art. 21 Bta en Systeemcode elektriciteit 2026 art. 10.27 lid 5 -> Informatiecode).
- Bestuur, Privacy & wetsgrens-overschrijdend sneeuwbaleffect (Figuur 2): Awir art. 39 (Toeslagen) wijst naar het vervallen art. 60 Wiv 2002 (alle 174 artikelen van Wiv 2017 nagelopen: geen algemene omzetting). Strikt buiten de 135 Omgevingsrecht-regelingen (aan bron, doel en tussenstap) groeien de 1.320 hop-1 ankers (851 wetten) door naar 991 hop-2 artikelen in 434 wetten (311 inter-wet en 680 intra-wet) en 1.490 hop-3 artikelen in 463 wetten (754 inter-wet = 50,6% en 736 intra-wet). Het gaat dus aantoonbaar om doorwerking over wetsgrenzen heen, zoals Wet Nationale ombudsman art. 1a/1b -> Wet gemeenschappelijke regelingen art. 84 -> vervallen Gemeentewet art. 25, en Wet hersteloperatie toeslagen art. 3.8 -> Participatiewet art. 78f -> vervallen Participatiewet art. 34b.
- Vervalgolven & cirkels: zwaarste vervaljaren van doelwetten zijn 2015 (793), 2022 (679), 2026 (606, o.a. door intrekking oude Elektriciteitswet/Gaswet), 2020 (599) en 2024 (568). Binnen de 937 XML's zonder artikelnummer dragen 103 documenten vervallen wetstermen mee (44x Wbp, 34x Wob, 15x Wro). Van 1.187 gevonden verwijzingskringen met >=2 artikelen zijn 203 gesloten, vrijwel alle normale begripsclusters (zoals Spoorwegwet art. 26u-26z).

**Methodische nuances & grens van deze laag:** Formele BWB-tags in lean_verwijzingen missen verwijzingen die uitsluitend in lopende tekst of bijlagen staan. Van de 6.924 verwijzingen naar geheel vervallen regelingen is buiten de gecontroleerde topgevallen (Wiv 2017, Wet seksuele misdrijven) niet elke externe invoeringswet-omhanging afzonderlijk nagelopen. De 20 teruggevonden lid-gevallen tonen tegelijkertijd aan dat 1.572 een harde ondergrens is.

![Figuur 2 — Gezuiverde meerstaps-analyse (hop 1-2-3 strikt buiten Omgevingsrecht) en vervalgolven per vervaljaar van de doelwet.](visuals/05_hop123_sneeuwbaleffect_en_vervalgolven.png)
*Figuur 2 — Gezuiverde meerstaps-analyse (hop 1-2-3 strikt buiten Omgevingsrecht) en vervalgolven per vervaljaar van de doelwet.*

### Blok 2 — Europese Regels in Nederlandse Wetgeving (EUR-Lex SPARQL)

> **Samenvattingsbox:** Van alle 2.585 unieke vormcorrecte EU-CELEX-codes in Nederlandse wetgeving zijn er 1.158 niet meer van kracht (44,8 procent). De filtertrechter over alle 4.636 ontdubbelde paren sluit exact op 609 zuivere actieve BWBR-artikelen (over 205 NL-wetten naar 269 vervallen EU-besluiten) — plus 2.251 misvormde CELEX-attributen en aantoonbare tikfouten al bij geboorte.

**Populatie en noemer:** Alle 2.585 unieke form-ok CELEX-codes getoetst via EUR-Lex Cellar/SPARQL: 1.346 in-force=True, 1.158 in-force=False, 20 onbekend en 61 niet gevonden in Cellar.

**Van ruw naar zuiver (sluitende filtertrechter):** Alle 4.636 ontdubbelde (host, site, CELEX)-drietalen op vervallen EU-recht sluiten exact op zes onderdelen (Figuur 3): 2.029 niet-artikel/bijlage + 873 intrekkingstitels (zoals Vreemdelingenwet 2000 art. 1 dat het Migratiepact citeert met 'tot intrekking van Verordening 604/2013') + 753 BWBV-verdragen + 257 selectielijsten + 115 overig (105 overgangsrecht, 5 onzekere bronartikelen, 3 omzettingen onder art. 94 AVG van richtlijn 95/46/EG en 2 nog niet in werking) + 609 zuivere actieve BWBR-artikelen = 4.636.

**Belangrijkste bevindingen:**
- Energiewet (BWBR0050714) — 'al bij geboorte kapot': treedt in 2026 in werking maar telt 21 zuivere actieve verwijzingen naar ingetrokken EU-recht, waaronder direct in art. 1.1 richtlijn 2009/73/EG (einde in Cellar 3 augustus 2024) en elders in dezelfde wet verordening (EG) nr. 715/2009 (einde 4 februari 2025).
- Koplopers onder de 609: Wet op het financieel toezicht (23x), Energiewet (21x), Regeling handhaving en overige zaken Wet dieren (16x), Beleidsregel binnenvaart 2013 (13x) en Besluit activiteiten leefomgeving (9x).
- Echte tikfouten in geldende wettekst (gevonden via niet-gevonden/misvormde CELEX): Wet op het notarisambt art. 53d noemt 'richtlijn 2017/1131/EU' (de geldmarktfondsverordening) naast richtlijn 2019/1151 waar vennootschapsrichtlijn 2017/1132/EU bedoeld is; Tarievencode elektriciteit 2026 art. 1.2 noemt Verordening (EU) 2027/2196 tussen netcodes uit 2016–2019 in plaats van Verordening (EU) 2017/2196.
- KOOP-hyperlinkdefecten: los van de 609 staan in actieve Nederlandse wetten precies 2.251 form-bad CELEX-attributen in V2 (zoals verwisselde jaartallen of nummers) waarbij de zichtbare tekst vaak wel het bedoelde nummer toont.

**Methodische nuances & grens van deze laag:** Een ingetrokken EU-verordening kan via een specifiek Europees overgangsartikel nog doorwerken op oude subsidie- of vergunningaanvragen; dat is per artikellid niet enkel uit in-force=False af te lezen. De toptreffers zijn daarom inhoudelijk aan de artikeltekst getoetst.

![Figuur 3 — Sluitende filtertrechters van ruwe signalen naar harde fouten over Blok 1, Blok 2 en Blok 3.](visuals/02_filtertrechter_ruw_naar_zuiver.png)
*Figuur 3 — Sluitende filtertrechters van ruwe signalen naar harde fouten over Blok 1, Blok 2 en Blok 3.*

### Blok 3 — Decentrale Overheid: Gemeenten, Provincies, Waterschappen en GR's

> **Samenvattingsbox:** 99,984 procent van alle 105.304 geldende decentrale regelingen geanalyseerd in cvdr_decentraal.db (1.099,1 MB). De landelijke mediaan van 12,6 procent besmette regelingen per actieve gemeente wordt voor 11,7 procentpunt verklaard door 123 gedeelde VNG-modelclusters — naast 914 niet-Omgevingsrechtelijke treffers (verspreid over 792 unieke besluiten) die na het vervallen van het rijksartikel zonder enig overgangsrecht zijn vastgesteld.

**Populatie en noemer:** KOOP CVDR peildatum 2026-12-10: alle 105.304 geldende regelingen in SRU (90.077 gemeente, 3.748 provincie, 1.783 waterschap en 9.696 overig) en 105.287 verwerkte XML's (slechts 17x HTTP 404).

**Van ruw naar zuiver (sluitende filtertrechter):** Drie zuiveringen toegepast: (1) Vaststellingsdatum vanaf 2023 splitst de 376 gemeentenamen exact in 342 levende gemeenten tegenover 34 opgeheven voorgangers met 1.569 spookregelingen; (2) 2.180 post-2015 informele verkortingen van 'Wet maatschappelijke ondersteuning' apart gezet; (3) Artikelkruising bij actieve organen geeft 10.186 treffers (6.475 Omgevingsrecht + 3.711 hard Niet-Omgevingsrecht; tel je ook de 270 treffers binnen opgeheven gemeenten mee, dan kom je op de 10.456 edges van keten_kruislink_5lagen.db). Daarbovenop staan nog 10.545 (Omgevingsrecht) en 6.724 (daarbuiten) verwijzingen naar geheel vervallen wetten.

**Belangrijkste bevindingen:**
- VNG-modelbesmetting tekstueel bewezen (Figuur 4): bij Wet milieubeheer art. 8.1 (339 gemeenten) zijn 144 teksten exacte modelkopieën en 172 lokaal herschreven verordeningen waarin dezelfde dode modelzin werd behouden (samen 93,2 procent modelherkomst). Bij Participatiewet art. 12 (247 gem.) gaat het om 151 eigen formuleringen, 12 exacte kopieën en 84 behouden modelzinnen; bij Gemeentewet art. 86 (231 gem.) om 0 exacte kopieën en 108 behouden modelzinnen.
- Vastgesteld na vervaldatum zonder enig overgangsrecht in het hele XML-document (Figuur 6 rechts): 914 niet-omgevingsrechtelijke treffers (verspreid over 792 unieke besluiten: 347 naar een vervallen artikel in een nog geldende wet en 567 naar een al geheel vervallen wet; naast 653 treffers in 474 besluiten mét overgangswoord) plus 795 omgevingsrechtelijke treffers vanaf 2024 (in 539 unieke besluiten; naast 1.342 treffers in 673 besluiten mét). Ter vergelijking: de eerdere datum-/bruidsschatzeef gaf 1.567 niet-omgevingsrechtelijke treffers (o.a. Barneveld CVDR100825 nov 2023 en Bergen (L.) CVDR109891 jun 2022 op Gemw art. 139; Nissewaard CVDR769707 6 mei 2026 op Gemw art. 86) en 1.726 post-2024 omgevingsrecht-treffers zonder het woord bruidsschat.
- Provincies (3.747 XML's): 593 treffers (o.a. Utrecht 105x, Drenthe 79x, Zuid-Holland 66x, Zeeland 64x, Groningen 53x). Waterschappen (1.783 XML's): 264 treffers inclusief vervallen Waterwet-artikelen (art. 5.2 52x) en 12x de al in 2009 ingetrokken Wvo.
- Decentraal -> vervallen EU (2.133 treffers buiten richtlijn 95/46/EG en buiten opgeheven gemeenten) en vervallen CVDR (188 verwijzingen over 144 oude nummers): o.a. Aanbestedingsrichtlijn 2004/18/EG (513x in gemeenten) en oude De-minimisverordening 1407/2013.

**Methodische nuances & grens van deze laag:** Onder de 9.696 'overige' regelingen vallen in KOOP CVDR ook historische besluiten van de voormalige Nederlandse Antillen en Sint Maarten. Daarnaast kan binnen het Omgevingsrecht het tijdelijk deel van het omgevingsplan (de bruidsschat) tot uiterlijk 1 januari 2032 dragend blijven — zie Eemnes (feb 2026) met expliciete verwijzing naar art. 8.2.2 Invoeringsbesluit Omgevingswet — maar buiten het Omgevingsrecht bestaat geen bruidsschat.

![Figuur 4 — Gemeentelijke foutpercentages (mediaan 12,6% = 11,7% VNG + 0,9% lokaal) en tekstuele herkomst per artikel.](visuals/03_gemeenten_vng_decompositie.png)
*Figuur 4 — Gemeentelijke foutpercentages (mediaan 12,6% = 11,7% VNG + 0,9% lokaal) en tekstuele herkomst per artikel.*

### Blok 4 — Nederlandse Hoogste Rechtscolleges (2024 t/m 10 december 2026)

> **Samenvattingsbox:** Alle 29.953 uitspraken van ABRvS, Hoge Raad, CRvB en CBb binnengehaald zonder fouten. De nog niet aan de hoogste rechter voorgelegde straf- en AIVD-ankers (MilSr 54, Opiumwet 2a, Awir 39) geven 0 recente toparresten, maar afzonderlijke controle van onverbindendverklaringen legt pijnlijke registergaten bloot tot 681 dagen na uitspraak.

**Populatie en noemer:** Rechtspraak.nl Open Data (1 januari 2024 t/m 10 december 2026): ABRvS 16.016, HR 5.912, CRvB 5.845 en CBb 2.180 = 29.953 ECLI XML's in rechtspraak_top4.db (177,6 MB).

**Van ruw naar zuiver (sluitende filtertrechter):** Een trefwoordzeef op onverbindend, buiten toepassing en exceptieve toets raakte 1.000 uitspraken (ABRvS 490, CRvB 236, CBb 179, HR 95). Daaroverheen draaiden twee afzonderlijke leeszeven naast elkaar (geen optelsom van 49): een brede zeef zonder directe ontkenning hield 37 passages over (HR 4, ABRvS 19, CRvB 11, CBb 3) en een strikte zeef op daadwerkelijke toewijzingszinnen hield 12 passages over (ABRvS 6, CRvB 2, CBb 4), gevolgd door individuele registercontrole (Figuur 5).

**Belangrijkste bevindingen:**
- Twee onmiskenbare registerbotsingen per 10 december 2026: (1) ABRvS verklaarde op 16 juli 2025 (ECLI:NL:RVS:2025:3230) artikel 1.2.4 lid 3 Verordening op het binnenwater Amsterdam onverbindend — 512 dagen later staat die bepaling nog ongewijzigd in CVDR73996_14. (2) CBb verklaarde op 28 januari 2025 (ECLI:NL:CBB:2025:26) de Regeling aanpak flitskrediet onverbindend — 681 dagen later staat BWBR0042618 nog zonder vervaldatum in BWB.
- Gebalanceerde noemer (het wordt soms wél bijgewerkt): Zandvoorts Huisvestingsverordening 2019 art. 15 (buiten toepassing gelaten in RVS:2024:1666/1720/1721/1723) werd vervangen door een verordening 2026 (CVDR753501_1); oude Wet inburgering art. 31 lid 1 (RVS:2026:1921) was reeds opgevolgd door Wi 2021; Elektriciteitswet art. 29 lid 7 (CBB:2026:235) verviel per 2026 in de Energiewet.
- Ongetoetste actieve bepalingen (nog niet aan de hoogste rechter voorgelegd in 2024–2026): MilSr 54, art. 248a Sr, Opiumwet 2a, art. 250ter Sr, Awir 39 en de combinatie Energiewet + 715/2009 leveren 0 uitspraken op (enkel 1 historische schets van Wiv 2002 in HR:2024:814); hun rechterlijke doorwerking in concreto blijft daarmee onbewezen totdat er een zaak over wordt gevoerd.
- XML-tag bias in Open Data: vooral het CBb vult bwb-dl-tags consequent in (796 verwijzingen naar een niet-actief BWB, waarvan 539 over oude TVL-tijdvakken); bij HR, ABRvS en CRvB blijft volledige tekstlezing noodzakelijk.

**Methodische nuances & grens van deze laag:** Het tijdsvenster 2024–2026 sluit arresten van vóór 2024 uit. Een trefwoord is nog geen dictum (de 37 en 12 zijn leesresultaten naast elkaar) en oude tijdvakzaken zoals TVL zijn geen ketenbreuk in een wet die vandaag geldt.

![Figuur 5 — EHRM-wetsvermeldingen en doorwerking van rechterlijke uitspraken in de officiële registers.](visuals/06_rechtspraak_en_supranationaal.png)
*Figuur 5 — EHRM-wetsvermeldingen en doorwerking van rechterlijke uitspraken in de officiële registers.*

### Blok 5 — Supranationale Laag: Hof van Justitie EU en EHRM

> **Samenvattingsbox:** Boven Nederland kruisen 2.878 Nederlandse HvJ EU-dossiers en 2.102 unieke EHRM-zaken (uit 3.612 HUDOC-records, waarvan 203 EVRM-schendingen) het nationale recht. 25 HvJ-nietig- of ongeldigverklaringen leveren 27 Nederlandse artikelkoppelingen op: 15 in een zuiver actief wetsartikel en 12 in overgangsrecht.

**Populatie en noemer:** EUR-Lex SPARQL sector 6 (herkomst NLD: 2.878 dossiers + 1.937 toetsingskoppelingen op NL-geciteerde CELEX-codes) en HUDOC Open API (respondent NLD: 3.612 taalrecords -> ontdubbeld tot 2.102 unieke zaken met EN-voorkeur; 197 van 203 schendingsarresten volledig gedownload in supranationaal_rechtspraak.db, 87,9 MB).

**Van ruw naar zuiver (sluitende filtertrechter):** HUDOC-dubbelingen tussen Engelse en Franse taalversies zijn per ECLI/zaaknummer ontdubbeld (3.612 -> 2.102). De 25 ongeldig-/nietigverklaringen van het Hof splitsen aan Nederlandse zijde in 15 zuiver actieve artikelkoppelingen en 12 overgangsrechtelijke koppelingen (27 totaal).

**Belangrijkste bevindingen:**
- HvJ EU-ongeldigverklaringen — twee geheel ingetrokken + dertien partieel ongeldig: 2 van de 15 actieve Nederlandse artikelen (Regeling handel in emissierechten art. 1 en Regeling garanties van oorsprong art. 23) wijzen naar Verordening 32012R0601, die door het Hof ongeldig is verklaard (ECLI:EU:C:2017:29) én per 31 december 2020 is ingetrokken. De overige 13 artikelen (Tabel 1) wijzen naar besluiten die als geheel nog van kracht zijn maar op onderdelen ongeldig zijn verklaard.
- EHRM-schendingen tegen Nederland (203 zaken): vaakst geschonden zijn art. 6 (98x), art. 6-1 (92x), art. 5 (49x), art. 8 (29x) en art. 3 (17x). Meest betrokken Nederlandse wetten in die arrestteksten: Sv (52x), Sr (28x), BW (17x), Vreemdelingenwet 2000 (13x), Grondwet (12x) en Awb (6x).
- Gecorrigeerde kruischeck Martinez Alvarado (naamtreffer): de enige automatische koppeling met de nationale toprechtspraak 2024–2026 is ECLI:NL:RVS:2024:1188 (27 maart 2024), waarin de zaaknaam Martinez Alvarado tegen Nederland voorkomt. Omdat het gelijknamige EHRM-schendingsarrest pas op 10 december 2024 werd gewezen, kon de Afdeling dat latere arrest in maart nog niet toepassen; het is een naamtreffer op dezelfde lopende zaak.

**Methodische nuances & grens van deze laag:** Bij partiële ongeldigverklaring (zoals 32012L0019, 31971R1408 en 31987R2658) blijft de EU-regeling als geheel in-force=True en ontstaat pas een inhoudelijk defect als het Nederlandse artikel precies op het nietig verklaarde onderdeel steunt; Verordening 32012R0601 is wél zowel ongeldig als ingetrokken.

**Tabel 1 — Alle 15 zuiver actieve Nederlandse artikelen op door het HvJ EU geraakt EU-recht (naast 12 in overgangsrecht)**

| EU-besluit (CELEX) | Status EU-besluit | Nederlandse regeling(en) | Actieve artikelen |
|---|---|---|---|
| 32012R0601 | Ongeldig verklaard (ECLI:EU:C:2017:29) én ingetrokken (31-12-2020) | Regeling handel in emissierechten; Regeling garanties van oorsprong | 2 (art. 1; art. 23) |
| 32012L0019 | Als geheel van kracht; partieel ongeldig (ECLI:EU:C:2022:51) | Regeling afgedankte elektrische en elektronische apparatuur | 10 artikelen |
| 31971R1408 | Partieel ongeldig in arrestreeks; historische coördinatie | Pensioenwet | 1 (art. 1) |
| 31987R2658 | Gecombineerde nomenclatuur van kracht; deelposten ongeldig | Algemene douaneregeling; Regeling nationale EZ-, LVVN- en KGG-subsidies | 2 (art. 7:1; 1 subsidie-art.) |

### Blok 6 — Vijf-Lagen Koppeling en Omgekeerde Impactanalyse

> **Samenvattingsbox:** Alle vijf databronblokken zijn lokaal samengebracht en aan elkaar gekoppeld. Bovendien draait een omgekeerde impactcontrole direct op artikelniveau — en laat zien hoe één intrekking in Den Haag direct tot 1.043 decentrale artikeltreffers kan raken.

**Populatie en noemer:** Integrale kruising van de lokale kopieën voor Rijkswetgeving (BWB + verwijzingen), EU-recht (EUR-Lex), Decentrale regelgeving (CVDR), Nationale toprechtspraak en Supranationale rechtspraak op peildatum 2026-12-10.

**Van ruw naar zuiver (sluitende filtertrechter):** Geïntegreerde validatie over artikelniveau (Rijk <-> Decentraal = 10.456 koppelingen totaal, waarvan 10.186 bij actieve organen + 270 bij opgeheven fusiegemeenten), registerkoppeling (Rechtspraak <-> BWB/CVDR), EU-doorwerking en de strikte Omgevingsrecht-exclusie (135 regelingen uitgesloten).

**Belangrijkste bevindingen:**
- Omgekeerde impactanalyse op artikelniveau: Participatiewet art. 12 raakt 1 actief rijksartikel (art. 78ff) en 1.043 decentrale artikeltreffers (973 bij actieve gemeenten + 32 bij provincies, waterschappen en GR's = 1.005 bij levende decentrale overheden, plus 38 bij opgeheven gemeenten). Gemeentewet art. 86 raakt 2 rijksartikelen (art. 155g en 292) en 439 decentrale artikeltreffers (429 actieve gemeenten + 2 overig = 431 levend, plus 8 opgeheven).
- Meest geciteerde rijkswetten bij omgekeerde impact: actief (Wft 7.170x, Awb 3.579x, Bal 3.393x, Besluit SDE+ 3.167x, Omgevingswet 2.928x) en reeds vervallen doelen (WVO 557x, AWBZ 353x, BBRA 1984 322x, Wbp 297x, Elektriciteitswet 1998 294x).
- Drie concrete bestuurlijke aanbevelingen: (1) Verplichte integriteits- en verwijzingstoets bij publicatieportalen ('geboren-dood' zoals Energiewet 2026 of 914 decentrale treffers vóór vaststelling tegenhouden); (2) Centrale VNG-modelopschoning voor de 123 clusters die 11,7 procentpunt van alle gemeentefouten veroorzaken; (3) Standaard voorafgaande terugslagcontrole vóór iedere wetswijziging of intrekking (Rijk én Decentraal) plus automatische mutatiekoppeling vanuit rechterlijke onverbindendverklaringen.

**Methodische nuances & grens van deze laag:** Zonder vaste XML-tag bij decentrale regelingen blijft de automatische koppeling op artikelniveau afhankelijk van consistente naamaanhaling; alle cijfers vormen echter een volledig reproduceerbare nulmeting per 10 december 2026 op basis van openbare overheidsbronnen.

![Figuur 6 — Top 14 vervallen rijksartikelen in geldende verordeningen (actieve organen) en 100%-datumtoetsing per domein.](visuals/04_vervallen_artikelen_en_herkomst.png)
*Figuur 6 — Top 14 vervallen rijksartikelen in geldende verordeningen (actieve organen) en 100%-datumtoetsing per domein.*

---

## Laag 3 — Technische Verantwoording & Gemeentenoverzicht (Top-25 actief)
- Alle cijfers zijn rechtstreeks berekend op lokale, hash-gecontroleerde kopieën van de officiële overheidsregisters op peildatum `2026-12-10` (3.044,7 MB).
- Het volledig doorzoekbare overzicht van alle 342 actieve en 34 opgeheven gemeenten staat in `DASHBOARD_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.html` en in de bijlage van `RAPPORT_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.pdf`.

| Gemeente | Status | Laatste datum | Totaal reg. | Besmet | % Totaal | % VNG-model | % Lokaal eigen |
|---|---|---|---:|---:|---:|---:|---:|
| Boekel | Actief | 2026-11-17 | 161 | 36 | 22.4% | 21.7% | 0.6% |
| Wijdemeren | Actief | 2026-11-11 | 148 | 32 | 21.6% | 20.9% | 0.7% |
| De Wolden | Actief | 2026-11-24 | 237 | 51 | 21.5% | 19.8% | 1.7% |
| Heeze-Leende | Actief | 2026-10-12 | 156 | 33 | 21.2% | 17.9% | 3.2% |
| Zoeterwoude | Actief | 2026-11-26 | 206 | 43 | 20.9% | 18.9% | 1.9% |
| Cranendonck | Actief | 2026-11-24 | 195 | 40 | 20.5% | 17.9% | 2.6% |
| Lopik | Actief | 2026-10-27 | 187 | 38 | 20.3% | 19.3% | 1.1% |
| Beuningen | Actief | 2026-11-23 | 230 | 46 | 20.0% | 20.0% | 0.0% |
| Tiel | Actief | 2026-11-23 | 287 | 56 | 19.5% | 17.4% | 2.1% |
| Nijkerk | Actief | 2026-11-17 | 231 | 45 | 19.5% | 18.6% | 0.9% |
| Ooststellingwerf | Actief | 2026-12-01 | 191 | 37 | 19.4% | 18.3% | 1.0% |
| Olst-Wijhe | Actief | 2026-11-27 | 186 | 36 | 19.4% | 18.3% | 1.1% |
| Schiermonnikoog | Actief | 2026-11-03 | 119 | 23 | 19.3% | 18.5% | 0.8% |
| Albrandswaard | Actief | 2026-11-17 | 225 | 43 | 19.1% | 17.3% | 1.8% |
| Drimmelen | Actief | 2026-11-03 | 141 | 27 | 19.1% | 17.7% | 1.4% |
| Barneveld | Actief | 2026-11-11 | 213 | 40 | 18.8% | 16.4% | 2.3% |
| Wageningen | Actief | 2026-11-24 | 269 | 50 | 18.6% | 17.8% | 0.7% |
| Eemnes | Actief | 2026-11-10 | 243 | 45 | 18.5% | 18.5% | 0.0% |
| Valkenswaard | Actief | 2026-11-09 | 232 | 43 | 18.5% | 15.5% | 3.0% |
| Blaricum | Actief | 2026-11-10 | 218 | 40 | 18.3% | 17.0% | 1.4% |
| Eindhoven | Actief | 2026-12-01 | 532 | 97 | 18.2% | 17.3% | 0.9% |
| Almelo | Actief | 2026-11-24 | 326 | 59 | 18.1% | 15.3% | 2.8% |
| Nuenen, Gerwen en Nederwetten | Actief | 2026-11-05 | 244 | 44 | 18.0% | 16.8% | 1.2% |
| Duiven | Actief | 2026-12-08 | 228 | 41 | 18.0% | 16.2% | 1.8% |
| Goirle | Actief | 2026-11-24 | 161 | 29 | 18.0% | 16.8% | 1.2% |

*Noot bij 'Laatste datum': een ster (`*`) markeert jaartallen na 2026 (zoals `2204-04-08*`, `2088-02-26*`, `2029-10-29*` of `2027-08-18*`) die letterlijk als `dcterms:issued` in het officiële KOOP CVDR-register staan — een invoerfout in KOOP-metadata, geen toekomstige inwerkingtreding.*
