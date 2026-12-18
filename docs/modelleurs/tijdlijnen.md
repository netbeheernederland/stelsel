---
title: Tijdlijnen
parent: Modelleurs
---

# Tijdlijnen

Voor het modelleren van tijd volgen we [NEN 3610](https://www.geonovum.nl/geo-standaarden/nen-3610-basismodel-voor-informatiemodellen) (§8.3), waarin onderscheid wordt gemaakt tussen de **tijdlijn geldigheid** en de **tijdlijn registratie**.

Omdat we de tijdlijn registratie beschouwen als een generiek implementatiekader voor elk register, modelleren we deze niet in het conceptueel model. Bij conceptueel modelleren markeren we uitsluitend de tijdlijn geldigheid.

## Wanneer pas je een geldigheidstijdlijn toe?

We passen een geldigheidstijdlijn toe als het van belang is om de werkelijke overgangsmomenten tussen toestanden vast te leggen, onafhankelijk van de registratiemomenten. Zo kunnen we situaties in het verleden met terugwerkende kracht corrigeren en verwachte toekomstige situaties alvast vastleggen.

Een geldigheidstijdlijn (`⏲`) mag alleen worden toegepast onder de volgende voorwaarden:

* **Alleen op blijvende objecten die van toestand veranderen (*enduranten*):** Denk aan entiteiten zoals een aansluiting, meetinrichting of tarief, die gedurende hun levensduur hun identiteit behouden terwijl eigenschappen wijzigen.
* **Niet op gebeurtenissen, metingen of processen (*perduranten*):** Deze veranderen niet van toestand, maar vinden plaats op een tijdstip of binnen een periode. Tijd hoort daar als eigenschap bij de entiteit zelf (zoals `tijdstip`, `begintijd` of `duur`).
* **Alleen bij niet-herbruikbare identificatie:** Als een identificerend kenmerk na verloop van tijd opnieuw kan worden uitgegeven aan een ander object, ontstaan er gaten op de tijdlijn. Een geldigheidstijdlijn is dan niet bruikbaar.

## Markering in het conceptueel model

### Entiteit

Als de geldigheidstijdlijn voor een entiteit relevant is, markeer je deze als volgt:

* **In draw.io:** `⏲` achter de entiteitnaam.
* **In LinkML:** `tijdlijn_geldigheid: true` binnen `annotations`.

### Relatie

Bij een verwijzing naar een entiteit met geldigheidstijdlijn bepaal je als modelleur of de relatie geldt voor de entiteit als geheel, of voor een specifieke toestand (versie) daarvan in de tijd. Alleen in dat laatste geval markeer je de relatie:

* **In draw.io:** `⏲` voor de relatienaam, volgend op een eventueel hekje (`#`).
* **In LinkML:** `volgt_tijdlijn_geldigheid: true` binnen `annotations`.

## Doorvertaling naar het logisch gegevensmodel

De markeringen in het conceptueel model sturen een consistente versiemodellering in het logisch gegevensmodel conform NEN 3610:

* **Entiteit zonder `⏲`:** Kent alleen de registratietijdlijn (`tijdstip_registratie` / `eind_registratie`) om vast te leggen wanneer gegevens zijn geregistreerd of vervangen.
* **Entiteit met `⏲`:** Combineert de registratietijdlijn met de geldigheidstijdlijn (`begin_geldigheid` / `eind_geldigheid`).
* **Relatie zonder vs. met `⏲`:** Een relatie zonder `⏲` verwijst naar de tijdsonafhankelijke identiteit van de doelentiteit. Een relatie met `⏲` verwijst naar een specifieke versie.

In het gegevensmodel leiden tijdlijnen doorgaans tot een scheiding tussen de tijdsonafhankelijke identiteit van de entiteit en de in de tijd geldige versies ervan.

![Tijdlijnen in een gegevensmodel]({{ site.baseurl }}/assets/images/tijdlijnen.drawio.svg)
