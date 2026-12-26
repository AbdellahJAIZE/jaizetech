---
title: "AI build opleverclausule: wat je écht moet vastleggen"
description: "Een AI build opleverclausule is pas afdwingbaar met naam, data en sanctie. Dit artikel laat zien welke deliverables, periodes en credentials je moet benoemen."
published: "2026-12-26"
tags: ["AI build opleverclausule", "kennisoverdracht", "SOW", "contractonderhandeling", "AI-projecten"]
ogImage: "/images/blog/ai-build-handover-clause-sow/cover.jpg"
primaryService: "ai-features"
---
"Leverancier zal bij afronding van de Werkzaamheden redelijke kennisoverdracht aan Opdrachtgever verzorgen." Die zin, of iets wat er dicht bij komt, heb ik in veel statements of work gelezen. In de meeste is dat de complete opleverbepaling. Een build van zes tot twaalf weken loopt af, de laatste factuur wordt betaald, en wat je contract zegt over het in handen krijgen van het ding is één woord dat niemand hetzelfde uitlegt.

Een AI build opleverclausule moet meer werk verzetten dan de opleverclausule van een gewone webapplicatie, omdat een groter deel van wat ertoe doet niet in de repository staat. De prompts die zes herschrijvingen hebben overleefd. De reden dat de chunk size 480 tokens is en geen 1.000. Welke eval-cases in week drie faalden en waarom dat de retrieval-strategie veranderde. Het besluit om het pad voor lange documenten naar een ander model te routeren omdat het goedkope model stilletjes afkapte. Niets daarvan is leesbaar uit een `git clone`, en niets daarvan valt onder "redelijk".

Onderhandel het dus voordat je tekent. De onderhandelingspositie die je de week voor ondertekening hebt is enorm, en verdampt op de dag dat de laatste mijlpaal wordt geaccepteerd. Hieronder gaat het clausule voor clausule: wat je moet benoemen, wat je moet definiëren, en de vragen waarmee je snel merkt of een leverancier hier iets van op papier wil zetten.

## "Redelijke kennisoverdracht" is de zin die je later geld kost

Het probleem met "redelijk" zit dieper dan de zwakte van het woord. Je komt er niet uit zonder conflict. Als de leverancier een screen-share van twee uur draait en een README stuurt, heeft hij een volstrekt verdedigbare claim dat hij redelijk is geweest. Is jouw team daarna vijf weken bezig om de ingestion-pipeline te reverse-engineeren, dan heb je geen clausule om naar te wijzen. Je staat te ruziën over een bijvoeglijk naamwoord terwijl het geld al weg is.

Hetzelfde geldt voor de neefjes van die zin: "passende documentatie", "commercieel redelijke inspanningen ter ondersteuning van de transitie", "kennisoverdrachtsessies in onderling overleg". Stuk voor stuk stellen ze de echte onderhandeling uit tot het moment waarop één partij geen enkele prikkel meer heeft om te onderhandelen. Ik heb een klant zes weken zien verliezen omdat "in onderling overleg" bleek te betekenen dat de lead engineer van de leverancier al op een ander project zat en donderdagmiddagen kon aanbieden.

Afdwingbaar wordt een clausule pas op het punt waar hij artefacten, data, mensen en reactietijden bij naam noemt. Alles hieronder is die lijst, uitgeschreven.

## Vijf deliverables die je AI build opleverclausule moet benoemen, niet impliceren

Zet deze als expliciete deliverables op papier, niet als beschrijving van een oplevermoment. Wat niet op de lijst staat, krijg je niet.

![AI build opleverclausule: wat je écht moet vastleggen](/images/blog/ai-build-handover-clause-sow/1.jpg)

**1. De repository, met historie.** Een zip of een gesquashte initial commit telt niet. Je wilt de volledige git-historie in het account van jouw organisatie, want de commit messages en de branchnamen zijn onderdeel van de documentatie. Ik heb meer ontwerpredenering gereconstrueerd uit een commit log van zes maanden dan uit welk opleverdeck dan ook.

**2. De eval-suite en de bijbehorende data.** Elke AI-build die echt af is, heeft een set cases waaraan hij gemeten wordt. Benoem het: de testcases, de verwachte outputs, de scoringslogica, de pass rate op het moment van oplevering, en het commando om de suite te draaien. Zonder dit kan jouw team geen prompt aanpassen zonder blind te vliegen. Zegt de leverancier dat de eval-suite interne tooling is, dan is dat precies waar de onderhandeling over gaat. [Evals die groen staan terwijl gebruikers klagen](/blog/llm-eval-pass-rate-user-complaints-gap) zijn een apart probleem, maar je komt niet eens aan dat probleem toe zonder de suite in handen.

**3. Prompt- en modelconfiguratie, met versiebeheer.** De productieprompts, de model-ID's en de parameters, in de repo en gekoppeld aan een versie, in plaats van geplakt in een dashboard dat alleen de leverancier kan zien. Leven de prompts in een tool van derden, dan moet de clausule zeggen wie het account houdt na oplevering.

**4. Architectuur- en beslissingsdocumentatie.** Specifiek de beslissingen, niet alleen het plaatje. Waarom deze vector store. Waarom de reranker eruit is gegaan. Wat de retrieval-strategie aanneemt over documentstructuur. Drie tot tien pagina's eerlijke redenering is meer waard dan veertig pagina's gegenereerde API-docs.

**5. Een runbook voor de belangrijkste faalmodi.** Wat de alerts betekenen, wat je om 02:00 doet als de latency verdrievoudigt, hoe je een promptwijziging terugdraait, wie je belt bij de modelprovider. Dit is de deliverable die leveranciers het vaakst overslaan, en hij valt samen met [het incidentrunbook dat je wilt hebben vóór de eerste alert](/blog/ai-incident-response-runbook).

Hang die lijst als bijlage aan de SOW en koppel de laatste betaling eraan. Betaling op mijlpalen maakt dit triviaal afdwingbaar, wat meteen een reden is waarom [mijlpalen het winnen van een SOW op kalenderdata](/blog/ai-feature-build-milestones-payment).

## De kennisoverdrachtsperiode heeft een lengte nodig en een definitie van klaar

Een kennisoverdrachtsperiode voor een AI-build werkt alleen als het een venster is waarin jouw engineers het werk doen terwijl de engineer van de leverancier nog bereikbaar is. Boek je het als vergadering, of als serie vergaderingen, dan levert het presentie op en verder weinig.

Leg drie dingen vast. Een lengte: voor een build van zes tot twaalf weken is twee tot vier weken na finale acceptatie realistisch. Een vorm: een afgesproken aantal werksessies, elk met jouw engineer aan het stuur en de engineer van de leverancier als vraagbaak, plus asynchrone bereikbaarheid daartussen. En een eindtoestand die waarneembaar is.

Dat laatste missen de meeste clausules volledig. Schrijf de eindtoestand op als taken die jouw team zelfstandig afrondt, onder toeziend oog van de leverancier:

- Jouw engineer zet een wijziging naar productie, van begin tot eind, via jullie eigen pipeline.
- Jouw engineer voegt een nieuwe eval-case toe, draait de suite en interpreteert een regressie.
- Jouw engineer past een productieprompt aan, zet hem live binnen het versiebeheer, en draait hem terug.
- Jouw engineer lost één gesimuleerd incident op met het runbook, terwijl de leverancier toekijkt en niet ingrijpt.

Zijn die vier gedaan, dan is de kennisoverdracht compleet en kun je dat schriftelijk vastleggen. Zijn ze niet gedaan, dan is de periode nog niet voorbij. Als definitie werkt dat beduidend beter dan een aantal sessies, en het geeft beide kanten een helder doel. Het is ook het natuurlijke scharnierpunt naar [het 90-dagenplan dat van een oplevering een echte transitie maakt](/blog/ai-build-handover-90-day-plan).

## Broncode en credentials: wat "eigendom" zwart op wit moet zeggen

IP-overdracht en operationele controle zijn verschillende clausules, en SOW's regelen standaard het eerste terwijl het tweede blijft hangen. Je kunt het auteursrecht op elke regel bezitten en alsnog buitengesloten zijn van het systeem dat die regels draait.

Benoem, op papier:

- **Overdracht bij betaling, met een uitzonderingslijst.** Het werkresultaat gaat naar jou over zodra de factuur betaald is. Bestaande bibliotheken van de leverancier die in de build zitten, moeten bij naam genoemd worden met een eeuwigdurende, onherroepelijke, overdraagbare licentie. "Leverancier behoudt rechten op zijn algemene knowhow" is prima. Bij "Leverancier behoudt rechten op de orchestratielaag" moet je stoppen met lezen en gaan onderhandelen, en de details van [wie bij oplevering wat bezit](/blog/ai-feature-build-ip-ownership) zijn een eigen leesbeurt waard.
- **Accounts op jouw naam, vanaf dag één gehouden in plaats van aan het eind overgezet.** Het OpenAI- of Anthropic-account, het cloudproject, de vector database, de monitoringtool: facturatie bij jouw organisatie, jouw organisatie als eigenaar, leverancier toegevoegd als member. Een productiesysteem na oplevering tussen accounts migreren is een vermijdbaar project.
- **Inventarisatie en rotatie van credentials.** Een lijst van elk secret, waar het staat, en een clausule die rotatie verplicht van alles wat de leverancier heeft aangeraakt, binnen een vastgelegd aantal dagen na oplevering, met schriftelijke bevestiging.
- **Fine-tuned artefacten en trainingsdata.** Is er iets fine-tuned, zeg dan expliciet wie de weights bezit, wie de trainingsset bezit, en wie het recht heeft om opnieuw te trainen. Hier vallen contracten het vaakst stil.

Source code escrow komt in AI-SOW's vooral voorbij uit gewoonte uit de enterprise-softwarewereld. Bij een build waarin je de repository en de accounts bij afronding gewoon krijgt, voegt escrow proces toe zonder bescherming toe te voegen. Het verdient zijn plek als de leverancier het systeem ook host, of als een echt proprietary component bij hem blijft. Verder wint feitelijk bezit het van een derde partij die een snapshot bewaart die je nooit hebt proberen te builden.

## De clausule met een naam erin, en wat er gebeurt als het stil blijft

"Leverancier blijft beschikbaar voor vragen" is precies even onafdwingbaar als "redelijk". Drie elementen maken het echt.

Een **persoon met naam**, mét rol, en een vervanger die ook genoemd wordt. Degene die het gebouwd heeft, dus niet een accountmanager. Wil de leverancier niemand bij naam noemen, dan weet je nu dat de engineer al elders is ingepland.

Een **venster en een reactietijd**. Bijvoorbeeld: 30 dagen na acceptatie, reactie op e-mail binnen twee werkdagen, op verzoek een gesprek van 60 minuten binnen vijf werkdagen, tot een vastgelegd totaal aantal uren. Die uren doen ertoe, want een onbegrensde toezegging gaat een leverancier stilletjes rantsoeneren.

Een **sanctie**. Dit is het deel dat bijna niemand opschrijft. Houd een deel van de laatste betaling in, vijf tot tien procent, vrij te geven aan het eind van het contactvenster. Noem je het een inhouding in plaats van een boete, dan komt er zelden veel weerstand op, en het is wel precies wat het venster echt maakt. Is de leverancier een eenmanszaak, voeg dan een incidentclausule toe: valt er tijdens het venster iets om in productie dat te herleiden is naar een gebrek in het opgeleverde werk, leg dan de reactietijd vast en of het declarabel is.

## Een uitgewerkte clausule die je in je SOW kunt plakken

Pas hem aan, laat je jurist ernaar kijken, en houd de structuur aan:
OPLEVERING EN KENNISOVERDRACHT

1. Opleverdeliverables. Uiterlijk op de Datum van Finale Acceptatie
   levert Leverancier de items uit Bijlage C (Opleverdeliverables),
   ten minste omvattend: (a) de volledige broncode-repository
   inclusief complete versiebeheerhistorie, overgedragen naar een
   account in eigendom van Opdrachtgever; (b) de evaluatiesuite,
   testdata, scoringslogica en de pass rate zoals vastgelegd bij
   Finale Acceptatie; (c) alle productieprompts en
   modelconfiguratie, geversioneerd in de repository;
   (d) architectuur- en beslissingsdocumentatie; en (e) een
   operationeel runbook dat de faalmodi uit Bijlage C afdekt.

2. Kennisoverdrachtsperiode. Gedurende twintig (20) werkdagen na
   Finale Acceptatie stelt Leverancier [ENGINEER MET NAAM] (of, bij
   verhindering, [VERVANGER MET NAAM]) beschikbaar voor maximaal
   [N] uur werksessies waarin personeel van Opdrachtgever de taken
   uitvoert en personeel van Leverancier adviseert. De
   Kennisoverdrachtsperiode is afgerond wanneer personeel van
   Opdrachtgever zelfstandig en onder observatie van Leverancier:
   een wijziging naar productie heeft gebracht; een evaluatiecase
   heeft toegevoegd en het resultaat heeft geïnterpreteerd; een
   productieprompt heeft gewijzigd en teruggedraaid; en een
   gesimuleerd incident met het runbook heeft opgelost. Afronding
   wordt door beide partijen schriftelijk bevestigd.

3. Eigendom en toegang. Alle werkresultaten gaan over op
   Opdrachtgever bij betaling van de eindfactuur. Componenten van
   derden en reeds bestaande componenten van Leverancier staan in
   Bijlage D, elk gelicentieerd aan Opdrachtgever op
   eeuwigdurende, onherroepelijke, wereldwijde en overdraagbare
   basis. Alle serviceaccounts staan gedurende de opdracht op naam
   van Opdrachtgever. Binnen tien (10) werkdagen na Finale
   Acceptatie bevestigt Leverancier schriftelijk dat alle aan
   Leverancier verstrekte credentials zijn geroteerd en dat de
   toegang van Leverancier is ingetrokken.

4. Contact na oplevering. Gedurende dertig (30) kalenderdagen na
   afronding van de Kennisoverdrachtsperiode beantwoordt
   Leverancier schriftelijke vragen van Opdrachtgever binnen twee
   (2) werkdagen en levert hij maximaal [N] uur beltijd op vijf
   (5) werkdagen aankondiging. [5-10]% van de eindfactuur wordt
   ingehouden en is betaalbaar bij afloop van deze periode.

Bijlage C is waar de specifieke zaken in gaan, en daar overlapt dit met [acceptatiecriteria die een mijlpaaldiscussie overleven](/blog/ai-feature-acceptance-criteria-contract). Schrijf beide bijlagen in dezelfde week, want ze verwijzen naar elkaar.

## Wat je vraagt aan een leverancier die dit niet wil vastleggen

Drie vragen, en de antwoorden zeggen meer dan een portfolio.

**"Welke engineer met naam is beschikbaar voor de kennisoverdrachtsperiode, en waar zit die persoon in die weken verder op?"** Een leverancier die een nette oplevering plant, antwoordt direct. Een leverancier die met een teamnaam antwoordt, vertelt je dat degene met de context ergens anders naartoe gaat.

**"Kunnen we jullie eval-suite zelf draaien, op onze eigen infrastructuur, vóór finale acceptatie?"** Dit scheidt builds die echt gemeten zijn van builds die alleen gedemonstreerd zijn. Draait de suite alleen op de laptop van de leverancier, dan erf je iets dat je niet kunt verifiëren.

**"Wat onderhoudt het engineeringteam van jullie vorige klant vandaag zonder jullie te bellen?"** De nuttige vervolgvraag is wie dat onderhoud nu betaalt, en dat is precies wat de meeste kopers te laat ontdekken. Reden genoeg om vóór ondertekening door te denken over [wie deze feature in maand vier bezit](/blog/ai-feature-maintenance-after-handover).

Een leverancier die alle drie afhoudt, kan nog steeds prima software bouwen. Wat hij je vertelt, is dat zijn verdienmodel ervan uitgaat dat je afhankelijk blijft, en dat prijs je beter nu in dan in maand vijf.

Een Full Build loopt zes tot twaalf weken en eindigt in precies de oplevering die deze clausule beschrijft: schone code, documentatie, en een walkthrough waarin jouw engineers aan het stuur zitten. Wil je dat in de SOW hebben staan voordat je tekent, dan vind je de scope op de [dienstenpagina](/services) en bereik je me via [contact](/contact).
