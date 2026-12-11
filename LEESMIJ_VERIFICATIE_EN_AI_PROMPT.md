# Verificatiepakket — Kapotte Schakels in het Nederlandse Rechtsstelsel

**Peildatum gegevens:** 10 december 2026  
**Bijbehorend eindrapport:** `RAPPORT_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.pdf` en `DASHBOARD_KAPOTTE_SCHAKELS_RECHTSSTELSEL_2026-12-10.html`

Dit pakket bevat geen onderzoeksscripts en geen interne analysemethodiek. Het bevat uitsluitend de gecontroleerde, naar officiële openbare registraties herleidbare eindresultaten met cryptografische XML-hashes (`sha256`) en rechtstreekse registerlinks, zodat iedere journalist, Kamerstaf, jurist of burger elk cijfer onafhankelijk kan narekenen.

---

## Inhoud van dit pakket

| Bestand | Aantal rijen | Wat erin staat |
|---|---:|---|
| `00_ZELFTEST_25_ANKERS.csv` / `.md` | 25 | Snelle dwarsdoorsnede langs alle 5 rechtslagen (strafrecht, BSN/AIVD, Energiewet, gemeenten, waterschap, ABRvS/CBb/HvJ EU) |
| `01_LAAG1_RIJKSWETTEN_ZUIVER_2070.csv` | 2.070 | Alle zuivere actieve rijkswet-verwijzingen uit `V3`: `1.572` naar vervallen artikel + `345` naar ontbrekend artikel + `33` intern ontbrekend + `120` naar nog niet in werking |
| `02_LAAG2_EU_CELEX_ZUIVER_609.csv` | 609 | Alle zuivere actieve `BWBR`-artikelen (over `205` wetten) die naar `269` in EUR-Lex ingetrokken EU-besluiten wijzen |
| `03_LAAG3_DECENTRAAL_GEBOREN_DOOD_914_EN_795.csv` | 1.709 | Decentrale regelingen zonder enig overgangsrechtwoord in het hele XML-document die al op of ná de vervaldatum van het rijksdoel zijn vastgesteld (`914` Niet-Omgevingsrecht over `792` unieke besluiten + `795` Omgevingsrecht over `539` besluiten) |
| `04_LAAG3_OPGEHEVEN_GEMEENTEN_1569.csv` | 1.569 | Geldend gemarkeerde decentrale regelingen onder `34` vóór 2023 opgeheven gemeenten |
| `05_LAAG4_5_RECHTSPRAAK_BOTSINGEN_17.csv` | 17 | `2` actieve registerbotsingen (512 en 681 dagen na onverbindendverklaring door ABRvS en CBb) + `15` zuiver actieve Nederlandse artikelen op door het HvJ EU geraakt EU-recht |
| `MANIFEST_SHA256.json` | 10 bestanden | Bestandsgroottes, rij-aantallen en `sha256`-controlesommen |

---

## In 5 minuten zelf controleren met een willekeurig AI-model

U hoeft geen wiskundige of jurist te zijn om dit rapport op feitelijke juistheid te testen. Geef onderstaande prompt samen met het rapport (of een willekeurige selectie rijen uit `00_ZELFTEST_25_ANKERS.csv` of de andere CSV-bestanden) aan een AI-assistent met internet-/brontoegang (zoals ChatGPT, Claude, Gemini, Perplexity, Grok of DeepSeek):

```text
Hierbij krijg je een lijst concrete beweringen uit een burger-audit van Nederlandse wetgeving op peildatum 10 december 2026 (met BWB-, CVDR-, CELEX- en ECLI-nummers).

Jouw taak is SCEPTISCHE FACTCHECK op basis van uitsluitend officiële overheidsbronnen (wetten.overheid.nl, lokaleregelgeving.overheid.nl, eur-lex.europa.eu, uitspraken.rechtspraak.nl):

1. Kies 10 willekeurige rijen uit de tabel (of loop deze hele selectie na).
2. Zoek per rij de officiële actuele wettekst of uitspraak op:
   a. Bestaat de verwijzende regeling/bepaling nog als geldend op of na 10 december 2026?
   b. Is het aangewezen doelartikel, de aangewezen wet of het aangewezen EU-besluit inderdaad vervallen, afwezig, verkeerd gespeld of door de rechter onverbindend verklaard?
   c. Staat er in dat artikel of besluit een uitdrukkelijk overgangsrechtelijk anker dat deze verwijzing verklaart?
3. Rapporteer per geteste rij exact: [GESLAAGD / GEFAALD / NUANCE NODIG] met een direct citaat uit de officiële brontekst.
```

---

## Verantwoording en Intellectueel Eigendom

- De onderliggende analyse- en verwerkingsmethodiek blijft eigendom van de auteur (en kan desgewenst op aanvraag worden toegelicht); deze maakt geen deel uit van dit openbare verificatiepakket.
- Voor verificatie is vertrouwen in die code overbodig: het bewijs bevindt zich volledig in de officiële Nederlandse en Europese overheidsregisters zelf en in de meegestuurde XML-hashes (`sha256`).
