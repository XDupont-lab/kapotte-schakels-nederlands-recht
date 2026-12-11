# Kapotte Schakels in het Nederlandse Rechtsstelsel

Publiek bewijs- en verificatiearchief bij het onderzoek **Kapotte Schakels in het Nederlandse Rechtsstelsel** (peildatum **10 december 2026**).

---

## 1. Wat is onderzocht en op welke peildatum?

Op peildatum **10 december 2026** zijn de officiële Nederlandse en Europese openbare wetgevings- en rechtspraakregisters integraal doorgemeten over vijf formele rechtslagen heen:

- **Laag 1 — Rijkswetgeving (KOOP Basiswettenbestand, BWB):** 7.117 actieve rijksregelingen met artikelstructuur uit de actieve BWB-catalogus van 22.379 regelingen (183.594 artikelrecords), gekoppeld aan 701.566 formele verwijzingsregels (waarvan 581.286 getagde verwijzingen met gevulde doelwet).
- **Laag 2 — Europees recht (EUR-Lex Cellar / SPARQL):** alle 2.585 unieke vormcorrecte EU-CELEX-verwijzingen uit geldende Nederlandse rijksregelingen, getoetst op geldigheidsstatus (`in-force`) en einddatum.
- **Laag 3 — Decentrale regelgeving (KOOP CVDR):** alle 105.304 als geldend gepubliceerde decentrale regelingen (90.077 gemeente, 3.748 provincie, 1.783 waterschap en 9.696 overig), waarvan 105.287 XML-documenten volledig zijn verwerkt (`99,984%`; 17 HTTP 404).
- **Laag 4 — Nationale hoogste rechtspraak (Rechtspraak.nl Open Data, 1 jan 2024 t/m 10 dec 2026):** alle 29.953 gepubliceerde uitspraken van ABRvS (16.016), Hoge Raad (5.912), CRvB (5.845) en CBb (2.180).
- **Laag 5 — Supranationale rechtspraak (EUR-Lex Sector 6 & EHRM HUDOC):** 2.878 Nederlandse HvJ EU-dossiers (met 1.937 toetsingskoppelingen en 25 ongeldig-/nietigverklaringen) en 2.102 unieke EHRM-zaken tegen Nederland (ontdubbeld uit 3.612 HUDOC-taalrecords, waarvan 203 schendingsarresten).

---

## 2. Wat de cijfers precies betekenen

Alle kerncijfers in dit archief zijn opgebouwd via sluitende filtertrechters en vormen **conservatieve ondergrenzen**, geen ruwe bovengrenzen:

- **Rijkswetgeving (`01_LAAG1_RIJKSWETTEN_ZUIVER_2070.csv`):** na aftrek van overgangsrecht, wijzigingswetten, afgebouwde kaderwetten, opsommingslijsten en 370 parser-misattributies blijven **1.572** zuivere actieve verwijzingen naar vervallen doelartikelen over, plus **345** naar ontbrekende artikelen, **33** intern ontbrekende schakels en **120** naar nog niet in werking getreden artikelen (samen **2.070**). Dat `1.572` een ondergrens is blijkt uit een controle op artikellidniveau over de 154 weggefilterde opsommingsartikelen: alleen al daarin zitten 20 extra actieve wetsfouten (zoals Opiumwet art. 2a lid 2 naar het vervallen art. 2.19 Wet dieren). Strikt buiten 135 Omgevingsrecht-regelingen groeit het netwerk van 1.320 (hop-1) naar 991 (hop-2; 311 inter-wet) en 1.490 (hop-3; 754 inter-wet = 50,6%).
- **Europees recht (`02_LAAG2_EU_CELEX_ZUIVER_609.csv`):** van 2.585 unieke vormcorrecte CELEX-codes zijn er 1.158 niet meer van kracht (`44,8%`). Na aftrek van bijlagen, intrekkingstitels, verdragen, selectielijsten en overgangsrecht blijven **609** zuivere actieve `BWBR`-artikelen (over 205 wetten naar 269 vervallen EU-besluiten) over — plus 2.251 misvormde CELEX-attributen en letterlijke tikfouten in de wettekst.
- **Decentrale overheden (`03_LAAG3_DECENTRAAL_GEBOREN_DOOD_914_EN_795.csv` & `04_LAAG3_OPGEHEVEN_GEMEENTEN_1569.csv`):** bij actieve organen liggen 10.186 verwijzingen naar vervallen artikelen in nog bestaande rijkswetten (6.475 Omgevingsrecht; 3.711 hard Niet-Omgevingsrecht). De gemeentelijke mediaan van `12,6%` besmette regelingen wordt voor `11,7` procentpunt verklaard door 123 gedeelde VNG-modelclusters. Buiten het Omgevingsrecht zijn **914** treffers (verspreid over **792** unieke besluiten: 347 naar een vervallen artikel in een levende wet en 567 naar een al geheel vervallen wet) vastgesteld op of ná het vervallen van het rijksdoel zonder enig overgangsrechtwoord in het hele XML-document (naast **795** in 539 besluiten binnen het Omgevingsrecht). Daarnaast staan onder **34** vóór 2023 opgeheven gemeenten nog **1.569** als geldend gemarkeerde regelingen online.
- **Rechtspraakbotsingen (`05_LAAG4_5_RECHTSPRAAK_BOTSINGEN_17.csv`):** 2 nationale bepalingen staan nog actief in het register na uitdrukkelijke onverbindendverklaring (512 en 681 dagen na uitspraak van ABRvS en CBb), en **15** zuivere actieve Nederlandse artikelen raken EU-besluiten die door het HvJ EU geheel (2x bij Verordening 32012R0601) of partieel (13x) ongeldig zijn verklaard.

---

## 3. Inhoud van dit archief

| Bestand / Map | Inhoud |
|---|---|
| `RAPPORT_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.pdf` | Het volledige rapport (19 pagina's A4 incl. bijlage over alle 376 gemeenten) |
| `DASHBOARD_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.html` | Zelfstandig offline HTML-dashboard met doorzoekbare gemeententabel |
| `RAPPORT_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.md` | Volledige Markdown-versie van het rapport |
| `visuals/` | De 6 grafieken in hoge resolutie (PNG, 300 DPI) |
| `verificatie_data/00_ZELFTEST_25_ANKERS.csv` & `.md` | 25 snel controleerbare ankers over alle 5 lagen |
| `verificatie_data/01..05_*.csv` | Volledige exporttabellen met BWB-, CVDR-, CELEX- en ECLI-nummers, register-URL's en XML SHA-256-hashes |
| `LEESMIJ_VERIFICATIE_EN_AI_PROMPT.md` | Kant-en-klare sceptische AI-verificatieprompt voor controle in vijf minuten |
| `MANIFEST_SHA256.json` | Bestandsgroottes, rijaantallen en SHA-256-controlesommen van alle bestanden |

---

## 4. Zelfstandige broncontrole (en het onderscheid met volledige reproductie)

De onderliggende broncode en verwerkingspijplijnen maken geen deel uit van dit archief (geïnteresseerden in de analysemethode kunnen daar altijd naar vragen). Wees daar helder over:

- **Bronclaims verifiëren:** iedere individuele uitkomst in de CSV-bestanden en het rapport kan in vijf minuten onafhankelijk worden gecontroleerd in de officiële openbare registers (`wetten.overheid.nl`, `lokaleregelgeving.overheid.nl`, `eur-lex.europa.eu` en `uitspraken.rechtspraak.nl`), eventueel met behulp van een willekeurig AI-model met brontoegang (zie `LEESMIJ_VERIFICATIE_EN_AI_PROMPT.md`).
- **Volledige berekening reproduceren:** het onafhankelijk herberekenen van de volledige vijf-laagse graaf over alle 3 GB aan bronbestanden vereist toegang tot die volledige broncorpora en een eigen implementatie.

---

## 5. Wat nadrukkelijk níét wordt beweerd

- Er wordt **niet** beweerd dat elke vermelde verwijzing in een concreet geschil automatisch tot onverbindendheid leidt: een latere externe Invoerings- of Aanpassingswet kan een verwijzing elders hebben omgehangen, of binnen het Omgevingsrecht kan de bruidsschat tot 1 januari 2032 tijdelijk dragend blijven. Wel staat in de geconsolideerde tekst op de genoemde peildatum geen waarschuwing of omhanging bij het betrokken artikel.
- Er wordt **niet** beweerd dat de 914 decentrale treffers 914 unieke gemeenteverordeningen zijn: het gaat om 914 artikeltreffers verspreid over **792 unieke besluiten**.
- Er wordt **niet** beweerd dat de 342 actieve gemeenten onafhankelijk van elkaar dezelfde fouten maken: `11,7` procentpunt van de `12,6%` mediaan wordt verklaard door 123 gedeelde VNG-modelclusters.
- De strafrecht- en AIVD-ankers (MilSr art. 54, Opiumwet art. 2a lid 2, Awir art. 39) leveren in 2024–2026 **nul uitspraken** op bij de vier hoogste Nederlandse rechters: dat zijn feitelijk ongetoetste actieve bepalingen, geen reeds uitgelokte procesbotsingen.
- Toekomstig ogende jaartallen in de gemeentebijlage (zoals `2204-04-08*` of `2088-02-26*`) zijn invoerfouten in de officiële `dcterms:issued`-metadata van KOOP CVDR, geen toekomstige inwerkingtredingen.
