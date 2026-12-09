---
title: "AI-feature bouw op schema? Zo check je het in 90 minuten"
description: "Een demo bewijst niet dat je AI-feature bouw op schema ligt. Vijf checks in repo en tracker die binnen anderhalf uur de echte status tonen."
published: "2026-12-09"
tags: ["AI-projectmanagement", "softwareontwikkeling", "AI-feature bouw", "projectrisico", "milestone management"]
ogImage: "/images/blog/ai-feature-build-progress-check/cover.jpg"
primaryService: "ai-features"
---
Een koper huurt een senior engineer of een kleine shop in voor een AI-feature build van twaalf weken. Week zes komt, er is een statuscall, en de engineer deelt zijn scherm. Er gaat een document in, er komt een gestructureerd antwoord uit, de UI heeft nu echte styling in plaats van de Tailwind-defaults uit week twee. De koper stelt drie vragen, de engineer antwoordt vloeiend, en de call eindigt na tweeëntwintig minuten. De volgende ochtend keurt finance de mijlpaalfactuur goed.

Of de AI-feature bouw op schema ligt, weet je na zo'n call niet. Die call is het enige bewijs dat de meeste kopers hebben, en hij zegt er vrijwel niets over. Een demo op de helft heeft precies hetzelfde probleem als een demo aan het begin: hij bewijst dat één pad door het systeem werkt, onder voorwaarden die de persoon achter het toetsenbord zelf heeft gekozen. Bij de kickoff snapt iedereen dat gat, en daarom laten mensen een POC-audit doen. In week zes wordt hetzelfde gat aangezien voor voortgang.

Hieronder staat de check die ik doe als een CTO of founder me halverwege een build belt en zegt dat het ding er goed uitziet, maar dat het gevoel niet weggaat dat het achterloopt. Het kost ongeveer anderhalf uur met leesrechten op de repository en het ticketsysteem, en je hoeft de code niet te kunnen lezen.

## Een gehaalde mijlpaal bewijst niet dat je AI-feature bouw op schema ligt

De meeste build-SOW's definiëren mijlpalen als deliverables met een demo eraan vast: "week zes, end-to-end flow werkend voor de primaire use case." Een engineer kan die zin waarmaken met een flow die werkt op drie handgekozen inputs, een hardcoded functie aanroept waar de integratie zou moeten zitten, en nooit twee keer achter elkaar op dezelfde input is gedraaid.

Dat is geen fraude. Zo werkt bouwen. Je stubt de saaie delen, krijgt de vorm goed, en vult daarna in. Het probleem is dat dat invullen is waar de meeste resterende weken in zitten, en de demo verbergt hoeveel invulwerk er nog ligt. Ik heb apart geschreven over [waarom mijlpalen als meting horen te worden vastgelegd in plaats van als demo](/blog/ai-feature-build-milestones-payment), en dit is precies de faalmodus waar dat argument tegen bestaat.

De vraag in week zes is dus niet "werkt het". De vraag is: van het werk dat nog resteert, hoeveel daarvan is bekend en hoeveel is nog onverkend? Een build die halverwege gezond is heeft doorgaans de angstaanjagende delen gehad en de saaie delen over. Een build die naast het spoor loopt heeft een gepolijste buitenkant en alle angstaanjagende delen nog voor zich: de integratie met het legacy systeem, de eval set, de kosten per request op echt volume, het gedrag als het model iets onverwachts teruggeeft.

## Vijf dingen die je in de repo en de tracker checkt, niet in de demo

Vraag leesrechten op de repository en het ticketbord. Als je die niet vanaf dag één had, is dat zelf al de bevinding, en die repareer je deze week, los van wat je verder aantreft.

![AI-feature bouw op schema? Zo check je het in 90 minuten](/images/blog/ai-feature-build-progress-check/1.jpg)

**1. Commit-cadans tegen het plan.** Niet het volume. De vorm. Open de commithistorie en kijk welke delen van het systeem de afgelopen drie weken zijn aangeraakt. Bij een gezonde build in week zes zie je commits verspreid over de retrieval- of extractielogica, de datalaag, tests en infrastructuur. Wat mij zorgen baart is een historie waarin alles recent in de UI en het promptbestand zit, en de integratiemap sinds week twee niet is gewijzigd. Dat patroon zegt dat de engineer de demo beter heeft gemaakt in plaats van het systeem echt. Kijk ook naar een muur van commits op de dag voor elke statuscall. Werk dat in bursts van 36 uur rond demo's ontstaat, is werk dat door demo's wordt gevormd.

**2. Of er al een eval set is.** Dit is de check met het hoogste signaal, en iedereen kan hem doen. Zoek in de repo naar een testmap met gelabelde voorbeelden: een JSONL-bestand, een CSV, een fixtures-map met verwachte outputs. Voor een LLM- of extractiefeature hoort daar in week zes iets te staan, al is het veertig handmatig gelabelde cases en een script dat ze scoort. Als de enige tests unittests op de HTTP-handlers zijn, heeft niemand kwaliteit gemeten, en weet niemand of de demo-output representatief was of geluk. Dat is het gat dat ik beschrijf in [de continuous eval loop die niemand draait](/blog/llm-evaluation-production-continuous-eval), en in week tien aankomen zonder eval set betekent dat de laatste twee weken giswerk worden over of het goed genoeg is om live te gaan.

**3. De review-historie van pull requests.** Bij een build door één persoon is er geen tweede reviewer, en dat is prima, maar er horen nog steeds pull requests met beschrijvingen te zijn, of minimaal commitmessages die zeggen wat er veranderde en waarom. Open de laatste vijf. Als de beschrijvingen "fixes", "wip" en "update prompt" zijn, heb je geen schriftelijk spoor van de build, en zo'n spoor is precies wat je nodig hebt als je dit ooit aan iemand anders moet overdragen. Bij een build met twee of drie mensen: check of reviews echt zijn of stempels, vier minuten na het openen goedgekeurd.

**4. Wat gestubd is versus gebouwd.** Grep de codebase op `TODO`, `FIXME`, `mock`, `hardcoded`, `NotImplemented` en `XXX`. Vraag de engineer daarna om elke hit langs te lopen, gegroepeerd naar bewust (ingepland voor week negen, in een ticket) of vergeten. Bewuste stubs met tickets zijn een teken van een plan. Een dozijn stubs waar niemand een ticket voor heeft, is de echte status van het project, en die wijkt meestal flink af van de status op de call. Let vooral op alles wat gestubd is op een write path: als de feature records moet aanmaken, mails moet sturen of een CRM moet bijwerken en die call is nog gemockt, dan is de risicovolle helft van de build niet begonnen.

**5. Vastgelegde beslissingen sinds de kickoff.** Elke AI-build neemt in de eerste zes weken beslissingen die duur zijn om terug te draaien: chunkingstrategie, embeddingmodel, of retrieval per query of per sessie draait, waar state leeft, wat er gebeurt bij een timeout van de provider. Vraag waar die staan opgeschreven. Een ADR-map, een beslissingenpagina, zelfs een doorlopend markdownbestand is goed. Is het antwoord "dat zit in mijn hoofd" of "dat kwam op een call langs", dan betaal je voor architectuur die in het geheugen van één persoon bestaat. De [vier architectuurbeslissingen die je eerst maakt](/blog/ai-feature-architecture-decisions) zijn degene die ik met naam en toenaam zoek.

## Drie vragen die je op schrift stelt

Zet deze in een mail of een gedeeld document, niet in een call. Schriftelijke antwoorden kosten meer tijd en zijn eerlijker, en je wil het papieren spoor hebben vóór de volgende factuur.

**"Welke delen van de demo zijn echt en welke zijn gestubd of hardcoded, component per component?"** Een goede engineer antwoordt dit in tien minuten met een kort lijstje, want hij weet het al. Lang wachten, of een herformulering richting "het is allemaal echt, het moet alleen nog gepolijst worden", is zelf het antwoord.

**"Wat is het ene ding dat de resterende planning het meest waarschijnlijk opblaast, en wat heb je gedaan om dat te verkleinen?"** Elke build heeft er één. In week zes noemt een competente engineer die direct: de SAP-export van de klant is ongedocumenteerd, het latencybudget is krap voor de streaming-UI, het aantal edge cases in de brondocumenten is erger dan de steekproef. Iemand die zegt dat er in week zes geen serieus risico meer over is, heeft of niet gekeken of managet jou.

**"Hoe gaan we meten of de output goed genoeg is om live te gaan, en wat is het getal vandaag?"** Dit is de vraag die een build scheidt van een prototype met momentum. Is er nog geen getal en geen plan om er een te krijgen, dan worden je acceptatiecriteria in week elf per discussie vastgesteld, en dat is exact het gevecht waartegen [acceptatiecriteria bestaan](/blog/ai-feature-acceptance-criteria-contract).

## Normale week-zes wrijving versus een build die van koers is

Niet elk slecht teken is een slecht teken. Builds verlopen hobbelig, en halverwege is het moment waarop het optimistische plan de echte data tegenkomt.

Normaal: een week verloren omdat de API-documentatie van de klant niet klopte en de engineer de payload moest reverse-engineeren. Normaal: de retrieval-aanpak uit week twee is vervangen omdat die niet overleefde op echte documenten, en er ligt een schriftelijke reden. Normaal: de scope is verschoven omdat iets dat je vroeg moeilijker bleek dan het leek, en je bent erover geïnformeerd met een tijdsinschatting. Normaal: de accuracy is lager dan gehoopt en er is een lijst met concrete oorzaken. Normaal: de engineer is mopperig over een dependency.

Van koers: het plan is sinds de kickoff niet veranderd, en het vertrouwen ook niet. Er is niets ontdekt, wat vrijwel altijd betekent dat er niets tegen de werkelijkheid is getest. Van koers: elk probleem wordt toegeschreven aan iets buiten de build (het model, de API, jouw data) zonder dat de aanpak meeverandert. Van koers: de scope is gegroeid en niemand heeft het geprijsd, wat stilletjes verandert in het [gesprek over scope creep](/blog/ai-feature-build-scope-creep) dat je op het slechtst mogelijke moment gaat hebben. Van koers: je stelt twee weken later dezelfde vraag en krijgt hetzelfde antwoord met dezelfde resterende weken, en dat is de duidelijkste build milestone red flag die er is. Een planning die nooit beweegt is geen stabiele planning. Het is een planning die niemand bijhoudt.

## Hoe een gezonde update in week zes eruitziet

Voor het contrast: dit is de vorm van een mid-build update die ik als koper graag zou ontvangen. Het zijn meestal twee alinea's en een lijstje, verstuurd vóór de call in plaats van opgevoerd tijdens de call.

Hij noemt wat af is en wat het in dagen kostte tegen de schatting. Hij noemt wat verschoven is en waarom, met de redenering en niet alleen de uitkomst. Hij geeft één kwaliteitsgetal, hoe grof ook, met de methode ernaast: "retrieval vindt het juiste document in 83 van 100 gelabelde queries; de 17 missers zijn vooral meerledige vragen, dat is het werk van volgende week." Hij somt op wat nog gestubd is en wanneer elke stub wordt gevuld. En hij eindigt met de open beslissingen waar de koper over moet beslissen, niet de engineer.

Niemand schrijft dat ongevraagd bij de eerste build samen. Vraag erom in dat formaat, na je AI build status check, en je hebt voor week zeven tot twaalf een veel beter signaal dan welke screenshare ook.

## Vind je een gat, blaas dan de planning niet op

Het instinct zodra de repo de demo tegenspreekt, is escaleren: betaling stilleggen, luidruchtig een replan eisen, een second opinion erbij halen. Dat kost je meestal meer dan het gat zelf. De engineer gaat in de verdediging, de volgende drie weken gaan op aan het produceren van gerustheid in plaats van code, en je hebt nog steeds geen eval set.

Wat beter werkt: financier expliciet één inhaalweek. Spreek af dat week zeven naar de drie dingen gaat die de check opleverde, doorgaans de eval set, de echte integratie in plaats van de stub, en een schriftelijk beslissingslog, en dat de mijlpaal van week acht meeschuift. Betaal ervoor. Je koopt het vermogen terug om te weten waar je staat, en op een build van twaalf weken is één week een goedkopere correctie dan hetzelfde gat ontdekken in week elf, wanneer de enige opties nog zijn: iets ongemeten live zetten of [het project helemaal overnemen](/blog/ai-feature-build-takeover-stalled-project).

Als de engineer weigert je repo-toegang te geven, geen stublijst kan produceren en in week zes geen kwaliteitsgetal heeft, dan is het gat niet technisch. Dat is het fixed-price AI-projectrisico dat niemand in het contract prijst, en dat is deze maand een hard gesprek waard in plaats van volgend kwartaal.

Als ik zelf een Full Build doe, zes tot twaalf weken end to end, zijn de week-zes artefacten hierboven onderdeel van de opdracht en geen extra: de eval set, het beslissingslog, en een getal dat je kunt nakijken zonder mij op mijn woord te geloven. Wil je een tweede paar ogen op een build die al loopt, dan is dat wat de [dienstenpagina](/services) dekt, en via de [contactpagina](/contact) heb je er het snelst een uur voor.
