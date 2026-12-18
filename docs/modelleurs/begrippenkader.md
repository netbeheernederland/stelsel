---
title: Begrippenkader
parent: Modelleurs
---

# Begrippenkader

Registermodellen sluiten aan bij het [begrippenkader](https://begrippen.netbeheernederland.nl) om kernbegrippen eenduidig herbruikbaar te houden over registermodellen en dataproducten heen.

## Geen lokale definities van kernbegrippen

Registermodellen mogen daarom geen eigen, lokale definities van kernbegrippen bevatten. Ontbreekt een kernbegrip in het begrippenkader, of dekt een bestaande definitie de lading niet? Dan wordt het begrip eerst toegevoegd aan of aangescherpt in het begrippenkader zodat het daar een stabiele URI krijgt. In het LinkML-schema verwijs je vervolgens naar die stabiele URI.

## Wat is een kernbegrip?

Een kernbegrip is een inhoudelijk domeinbegrip met zelfstandige betekenis in de energiesector, los van een specifiek registermodel of een technische implementatie. Je herkent een kernbegrip aan een of meer van de volgende kenmerken:

* **Modeloverstijgend:** het begrip wordt (of kan worden) gebruikt in meerdere registermodellen of dataproducten.
* **Bepalend voor afspraken of uitvoering:** het begrip is relevant voor wet- en regelgeving, marktprocessen, toezicht of transparantie richting de maatschappij.
* **Eenduidigheid vereist:** als partijen het begrip verschillend uitleggen, ontstaat er directe spraakverwarring of foutieve gegevensuitwisseling.

Geen kernbegrip zijn modeltechnische constructies zoals koppelentiteiten, hulpeigenschappen of lokale indelingen zonder zelfstandige sectorbetekenis.

## Verwijzen vanuit het LinkML-schema

We maken onderscheid tussen het doel van het registermodel als geheel en de betekenis van losse onderdelen:

### Het model als geheel

Koppel het registermodel als geheel via `related_mappings` in de root van het LinkML-schema aan de stabiele URI van het hoofdonderwerp in het begrippenkader. We gebruiken `related_mappings` (en geen `exact_mappings`) omdat het model geen synoniem is van het begrip, maar een manier van kijken naar de wereld die helpt om het bedrijfsdoel achter dat begrip te bereiken.

### De elementen van het model

Op het niveau van entiteiten, eigenschappen en waardelijsten:

**Wel opnemen:**

* **Exacte semantische match** (`exact_mappings`): verplicht voor alle kernbegrippen in het model, en verder gebruiken wanneer er in het begrippenkader een begrip bestaat dat exact dezelfde betekenis dekt.
* **Afwijkend domein** (`broad_mappings` of `related_mappings`): als een entiteit of eigenschap (zonder exacte match) onder een ander begrip valt dan het register als geheel.

**Niet opnemen:**

* **Herhaling van het registerbegrip:** herhaal de verwijzing van het registerniveau niet op afzonderlijke entiteiten, tenzij het om een exacte match (`exact_mappings`) gaat.
* **Ondergeschikte entiteiten:** entiteiten die puur dienen ter detaillering, indeling of specialisatie krijgen geen eigen verwijzing, tenzij er een exacte match bestaat.
