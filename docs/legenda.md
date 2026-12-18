---
title: Legenda
nav_order: 4
---

# Legenda
{: .no_toc }

## Inhoud
{: .no_toc .text-delta }
1. TOC
{:toc}

De conceptuele informatiemodellen op deze website gebruiken eenvoudige diagrammen om te laten zien _welke begrippen er zijn_ en _hoe die met elkaar samenhangen_. Hieronder leggen we de belangrijkste elementen uit.

## Entiteiten

Een **entiteit** is iets uit de werkelijkheid waarover we informatie vastleggen, bijvoorbeeld een aansluiting, een meter of een klant. In het diagram zie je entiteiten als **rechthoeken** met een naam erin.

![Entiteit]({{ site.baseurl }}/assets/images/legenda1.drawio.svg)

## Eigenschappen

Elke entiteit heeft eigenschappen: kenmerken die beschrijven wat iets is of hoe het zich gedraagt. Die staan in het model onder de entiteitsnaam. Voorbeeld: een `Aansluiting` heeft een `EAN-code` en een `energiedrager` (elektriciteit, gas of waterstof).

![Eigenschappen]({{ site.baseurl }}/assets/images/legenda2.drawio.svg)

Elke eigenschap begint met een symbool:

- `#` identificerend
- `●` altijd bekend
- `○` niet altijd bekend

Hieruit kun je aflezen dat aansluitingen van elkaar worden onderscheiden middels hun `EAN-code`; dat een aansluiting zonder `energiedrager` geen aansluiting is; terwijl een aansluiting zonder `weekmax` nog steeds een aansluiting kan zijn (want deze eigenschap komt alleen voor bij grote elektriciteitsaansluitingen).

Als een eigenschap begint met `/` dan is deze afleidbaar uit een ander gegeven in het model. In dit geval is de `grootte` van de aansluiting afleidbaar uit de `aansluitcapaciteit` van het gerelateerde `Overdrachtspunt` (niet afgebeeld).

Een doorgestreepte eigenschap, zoals `weekmax`, zal in een toekomstige versie vervallen.

Een eigenschap die eindigt met `[n]` kan meerdere waarden bevatten.

## Relaties

Entiteiten hangen vaak met elkaar samen. Zo liggen `Aansluitingen` in een `Netgebied`. Dat zie je als een lijn tussen twee entiteiten, met een naam erbij.

![Relaties]({{ site.baseurl }}/assets/images/legenda3.drawio.svg)

De positie van het label laat de richting van de relatie zien: een `Aansluiting` is `deel van` een `Netgebied`.

## Multipliciteit

De kraaienpootnotatie gebruikt symbolen om aan te geven hoeveel elementen aan elke kant van de relatie voorkomen. Daarbij staat een cirkel voor 0, een streep voor 1 en een driepoot voor veel. In paren geven zij het minimum en maximum aan:

- Elke `Aansluiting` kan deel zijn van één `Netgebied`
- Elk `Netgebied` kan een groepering zijn van één of meer `Aansluitingen`
- Elke `Overdrachtspunt` moet deel zijn van exact één `Aansluiting`
- Elke `Aansluiting` moet de groepering zijn van één of meer `Overdrachtspunten`

## OF-bogen

Een boog met daarop het woord `OF` geeft aan dat óf de ene óf de andere relatie geldt, maar nooit beide. Zo is een `Overdrachtspunt` óf deel van een `Aansluiting` óf deel van een `Netkoppeling` maar nooit deel van beide.

![OF-bogen]({{ site.baseurl }}/assets/images/legenda4.drawio.svg)

## Overerving

Een entiteit die wordt omsloten door een andere entiteit is daarvan een specialisatie en overerft daarom alle eigenschappen en relaties. `Spanningsmeettransformator` en `Stroommeettransformator` zijn beide voorbeelden van `Meettransformator` en overerven daarom beide de eigenschappen `serienummer` en `fabrikant`. Maar de eigenschappen `thermisch grensvermogen` en `overstroomfactor` zijn dan weer uniek per type meettransformator.

![Overerving]({{ site.baseurl }}/assets/images/legenda5.drawio.svg)

Standaard geldt dat de combinatie van identificerende eigenschappen en relaties (`#`) op de omvattende entiteit uniek is over alle specialisaties heen. Soms is die combinatie echter alleen uniek binnen elke afzonderlijke specialisatie. In dat geval spreken we van lokale identificatie en beginnen de namen van de specialisaties met een `#`.

## Tijdlijnen

Sommige entiteiten veranderen in de tijd, zoals de verzwaring van een aansluiting. Dat moment in de werkelijkheid valt vaak niet samen met het moment waarop de wijziging wordt geregistreerd. Als het van belang is om die werkelijke overgangen vast te leggen, staat er een kloksymbool (`⏲`) achter de entiteitnaam. Dit heet een geldigheidstijdlijn. Daarmee kunnen we situaties in het verleden met terugwerkende kracht corrigeren en verwachte toekomstige situaties alvast vastleggen.

Staat het `⏲`-symbool bij een relatienaam, dan verwijst die relatie naar een specifieke toestand in de tijd en niet naar het object als geheel.

Daarnaast kent elke entiteit in het stelsel altijd impliciet een registratietijdlijn. Daardoor kunnen we voor rapportage en verantwoording altijd reconstrueren wat er op een bepaald moment in het register stond, ook bij entiteiten zonder `⏲`.

## Verouderde elementen

Een entiteit, eigenschap of relatie met het teken `†` is verouderd en vervalt mogelijk in een volgende versie. Deze is nu nog opgenomen om de betekenis van huidige implementaties vast te leggen, maar hoort conceptueel niet (meer) in het model thuis.

## Kleuren

Elke entiteit heeft een kleur die de relatie naar [NBility](https://nbility-model.github.io/) weergeeft.

Zo behoort de `Aangeslotene` bij **Klant**, de `Aansluiting` en het `Overdrachtspunt` bij **Aansluiting** (binnen de **Energiemarkt**) en het `Primair deel meetinrichting` bij **Netcomponent** (binnen het **Energienet**).

![Kleuren]({{ site.baseurl }}/assets/images/legenda6.drawio.svg)
