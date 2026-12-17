---
title: "Interne AI-tool bouwen vs. klantfeature: twee totaal andere builds"
description: "Een interne AI-tool bouwen lijkt op een klantgerichte AI-feature, maar auth, support en compliance maken het een heel ander project qua tijd en kosten."
published: "2026-12-17"
tags: ["AI-tool bouwen", "AI-assistent", "SaaS development", "AVG compliance", "multi-tenancy"]
ogImage: "/images/blog/internal-ai-tool-vs-customer-feature-build/cover.jpg"
primaryService: "ai-features"
---
Voor je een opdracht voor een AI-feature tekent, beantwoord één vraag eerlijk: als het model iets fout doet, wie leest het dan als eerste? Een collega die zijn schouders ophaalt en het antwoord herschrijft, of een betalende klant? Een interne AI-tool bouwen en een klantgerichte feature bouwen lijken dezelfde opdracht, maar het zijn twee projecten. De SOW die voor je ligt is waarschijnlijk geprijsd voor de verkeerde.

De twee delen een modelcall, een prompt, meestal een retrievallaag. Daarbuiten lopen ze uit elkaar op bijna elke as die weken kost: identiteit, supportverplichtingen, audit-exposure, hoeveel lelijkheid de interface mag hebben, en hoeveel je moet opschrijven. Teams ontdekken dat in week zes, als iemand van legal vraagt waar de output gelogd wordt, of als een salescollega een klant een beschikbaarheidspercentage belooft waar niemand voor ontworpen heeft.

Ik wil één feature door beide vormen heen halen. Zelfde vraag, zelfde model, zelfde data: een assistent die antwoorden op klantmails opstelt. Eén keer als tool voor je eigen supportteam, één keer als feature die je klanten in jouw product gebruiken.

## Hetzelfde verzoek, twee totaal verschillende builds

Het verzoek landt in beide gevallen identiek. "Onze supportmensen zijn te lang bezig met dezelfde vijf antwoorden. Kan de AI het antwoord opstellen uit de ticketgeschiedenis en onze kennisbank?" De demo kost hoe dan ook een paar dagen. Een retrievalcall over het helpcentrum, een prompt met de ticketthread, een concept in een textarea. Het werkt, mensen zijn onder de indruk, budget wordt goedgekeurd.

Wat op dat moment niemand vastlegt, is de grens van het publiek. De interne versie heeft pakweg veertig bekende gebruikers die allemaal voor jou werken, in dezelfde Slack zitten en in een meeting te horen krijgen waar de tool slecht in is. De klantgerichte versie heeft een onbekend aantal gebruikers in een onbekend aantal accounts, van wie niemand je release notes leest, meerdere iets vertrouwelijks in het invoerveld plakken, en minstens één een slecht concept screenshot en op LinkedIn zet.

Dat verschil is geen UX-nuance. Het is de input voor elke architectuurbeslissing eronder, en het is de reden dat "bouw ons een AI-assistent" geen scopebare zin is zolang je het niet beslecht hebt.

## Auth is de eerste splitsing, en een interne AI-tool bouwen begint halverwege

Binnen het bedrijf is identiteit een opgelost probleem dat je mag erven. Je mensen hebben al accounts, het bedrijf heeft al SSO via Entra of Google Workspace, en groepslidmaatschap codeert al wie in welk team werkt. Je hangt de assistent aan de bestaande sessie, leest de groepen die je toch al hebt, en bent in een paar dagen klaar. Permissies zijn vooral de vraag welke mappen in de kennisbank een afdeling mag bevragen.

![Interne AI-tool bouwen vs. klantfeature: twee totaal andere builds](/images/blog/internal-ai-tool-vs-customer-feature-build/1.jpg)

De klantgerichte versie begint eerder in de keten en houdt niet op. Je hebt aanmelding nodig, invite-flows, wachtwoordherstel, rollen binnen het account van een klant, een beheerder die de feature voor zijn eigen team kan uitzetten, en uiteindelijk SSO voor de enterprise-koper die niets anders accepteert. Daarna multi-tenancy, en daar gaan de echte uren in zitten. Elke retrievalquery moet per tenant afgebakend zijn, elke cachesleutel moet de tenant bevatten, elke achtergrondjob moet de tenant meedragen, en elke eval moet bewijzen dat de afbakening standhoudt. Ik heb meer AI-datalekken zien ontstaan uit een vectorindex die de tenantfilter vergat dan uit iets wat het model zei, en de failure mode is stil: [RAG lekt tussen tenants](/blog/multi-tenant-ai-feature-data-leaks) zonder ook maar één error te gooien.

Realistisch is auth en tenancy een week leidingwerk in de interne build en drie tot vier weken in de klantgerichte, inclusief de isolatietests die je nodig hebt als het securityteam van een prospect vraagt hoe je het aantoont.

## Interne tools krijgen een Slack-kanaal; klantfeatures krijgen iets wat je moet waarmaken

Het supportmodel is de tweede splitsing, en die staat vrijwel nooit in de begroting. Intern is support een kanaal dat #ai-assistent-hulp heet, waar iemand een screenshot post en een engineer dezelfde dag antwoordt. Dat is een legitiem supportmodel. Het werkt omdat de gebruikers collega's zijn, de verwachtingen informeel, en niemand een contract gaat aanhalen.

Verkoop dezelfde feature en het supportmodel wordt een set verplichtingen. Je hebt een statuspagina nodig, of op zijn minst een incidentproces waar je accountmanagers naar kunnen wijzen. Je moet "ligt het er voor iedereen uit of alleen bij ons" kunnen beantwoorden. Je hebt een piketregeling nodig die dekt dat de LLM-provider een slechte middag heeft, en dat betekent een failoverpad in plaats van een retry-loop. En iemand uit sales probeert vroeg of laat een beschikbaarheids- of nauwkeurigheidsgetal in een contract te schrijven, een gesprek dat je beter vroeg voert, want [de meeste voorgestelde AI-nauwkeurigheidsclausules zijn niet te tekenen zoals ze er staan](/blog/ai-feature-sla-clause).

Niets daarvan is modelwerk. Het is operationele engineering, en in mijn ervaring kost het twee tot drie weken extra voor een eerste klantgerichte release, zelfs als je het bewust bescheiden houdt: health checks, een degraded mode die gebruikers vertelt dat de assistent niet beschikbaar is in plaats van te blijven hangen, gestructureerde logging die je tijdens een incident daadwerkelijk kunt doorzoeken, en een runbook zodat degene met piket om 23:00 niet de code zit te lezen.

## Compliance vermenigvuldigt op het moment dat klanten de output zien

Beide versies verwerken persoonsgegevens, dus de AVG geldt voor allebei. Het verschil zit in je rol en je bewijslast. Intern ben je verwerkingsverantwoordelijke, je verwerkt gegevens van je eigen medewerkers en klanten voor je eigen doelen, en je bestaande verwerkingsregister rekt waarschijnlijk mee met een addendum en een DPIA als het gebruik gevoelig is.

Klantgericht word je verwerker voor iedere klant, en dat verandert papierwerk in deliverables. Je hebt een verwerkersovereenkomst nodig die je subverwerkers noemt, waar nu ook de LLM-provider bij hoort die je aanroept. Je moet klanten informeren als je die provider wisselt. Verwijderen moet echt werken, ook op de plekken waar AI-features graag kopieën verstoppen: embeddings, promptlogs, evaldatasets, caches. Je hebt een bewaarbeleid voor gesprekken nodig in plaats van "we bewaren alles voor het geval we later willen fine-tunen". En als de concepten van de assistent beslissingen over mensen beïnvloeden, is de classificatievraag onder de EU AI Act niet langer theoretisch.

De uren zitten hier grotendeels niet bij de jurist. Ze zitten in het bouwen van de mechanismen die het papierwerk belooft: echt verwijderen, export per tenant, een audit trail die een securityvragenlijst overleeft in plaats van een `console.log` met een request-id. [De meeste AI audit trails zakken voor die toets](/blog/ai-audit-trail-production-logging) omdat ze geschreven zijn om te debuggen, niet om te bewijzen. Reken op twee weken voor de mechanismen, plus wat je functionaris gegevensbescherming nodig heeft.

## Een tolerante pilot versus een product waar mensen over oordelen

Intern is een ruwe interface overleefbaar. Duurt het concept elf seconden, dan wachten mensen, want het alternatief is de mail zelf schrijven. Geeft de assistent af en toe iets nutteloos terug, dan leren je collega's dat herkennen en gaan verder. Je kunt een pagina opleveren zonder lege toestanden, met matige foutteksten en één onverklaarde spinner, en het na de eerste week feedback repareren, omdat die feedbackloop twee bureaus verderop zit.

Een klantgerichte feature wordt afgemeten tegen elk ander product dat de gebruiker aanraakt. Streaming is niet optioneel, en dat sleept een hele klasse failure modes mee rond [afgebroken en bevroren streams](/blog/llm-streaming-response-failures-production). Latency moet begroot worden in plaats van geobserveerd. Lege toestanden, laadtoestanden, fouttoestanden, een duidelijke retry en een manier voor de gebruiker om "dit was slecht" te zeggen, moeten allemaal ontworpen worden. Dan is er nog de documentatielaag: helpcentrumartikelen, onboarding in het product, release notes, en een interne enablementsessie zodat je eigen sales en support er vragen over kunnen beantwoorden.

Intern is documentatie een Confluence-pagina en een demo van twintig minuten op de all-hands. Extern is het een klein contentproject met een eigenaar.

## Dezelfde assistent, twee keer gescoped

Hieronder het hypothetische geval, beide kanten op geprijsd, uitgaande van één senior engineer die het geheel bezit, met design- en legal-input waar nodig. Dit zijn de vormen waar ik telkens op uitkom, geen offerte.

**Interne AI-assistent, ruwweg 5 tot 7 weken:**

- Retrieval over helpcentrum en oude tickets, plus chunking en kwaliteitswerk: 1,5 week
- Prompt, conceptlogica, evalset voor de belangrijkste ticketcategorieën: 1,5 week
- SSO-koppeling, groepsgebaseerde toegang tot kennisbronnen: 0,5 week
- Integratie in de bestaande helpdesk-UI: 1 week
- Logging, kostenplafonds, basismonitoring: 0,5 week
- Uitrol naar een pilotgroep, feedbackronde, fixes: 1 week

**Klantgerichte versie van dezelfde assistent, ruwweg 11 tot 14 weken:**

- Hetzelfde retrieval-, prompt- en evalwerk, maar per tenant en met kwaliteitsverschil per tenant: 3 weken
- Auth, tenancy, rollen, beheerdersinstellingen, isolatietests: 3,5 week
- Operationele laag: failover, status, incidentrunbook, monitoring die piket aankan: 2 weken
- Compliancemechanismen: verwijderen, export, audit trail, subverwerkers: 2 weken
- Product-UX: streaming, toestanden, feedback vastleggen, toegankelijkheidsronde: 2 weken
- Documentatie en enablement: 1 week

Het AI-deel is bijna identiek. Het verschil is vrijwel volledig de prijs van vreemden ertoe toelaten. Wil je de volledige laag-voor-laag versie van waar die weken heen gaan, dan heb ik dat uitgesplitst in [de zeven lagen waarvan de meeste offertes er drie prijzen](/blog/full-ai-feature-build-scope-cost).

## Drie vragen die vertellen welke build je scopet

Stel ze voordat de SOW geschreven wordt, niet erna.

**Wie wordt geschaad door een slechte output, en kun je die bellen?** Is het ergste geval een collega die tien minuten verliest, dan ben je intern. Bereikt het ergste geval iemand die jij niet terug kunt bereiken, dan bouw je een product, met alles wat dat impliceert aan guardrails en reviewpaden.

**Moet iemand buiten je bedrijf akkoord gaan met voorwaarden om het te gebruiken?** Zodra het antwoord ja is, heb je een verwerkersrelatie, een supportverplichting en een change-managementplicht verworven. Dat is de compliance- en operatiesrekening die binnenkomt.

**Als deze feature op een dinsdag vier uur niet beschikbaar is, wat gebeurt er dan?** Intern: mensen pakken de oude werkwijze weer op en mopperen. Extern: iemand opent een ticket met een verwijzing naar het contract, en je accountmanager heeft een zin nodig om te versturen. Die twee antwoorden liggen weken uit elkaar in engineering.

Nog één ding dat ik maar gewoon hardop zeg. Intern beginnen is vaak de juiste keuze, en niet omdat het goedkoper is. Het levert echte gebruiksdata op, een tolerant publiek, en een eerlijk beeld van of de modeloutput goed genoeg is voordat je er een productskelet omheen hebt gebouwd. Wat misgaat is het een opstapje noemen en de externalisering vervolgens als sprint behandelen. Het is een tweede build boven op de eerste. Zit je daar al, dan zijn de [uitrolrisico's die een pilot verbergt](/blog/internal-ai-assistant-poc-audit) nuttige vervolgkost, en de vergelijking tussen [bureau, freelancer en volledige build](/blog/ai-feature-mvp-netherlands-build-options) gaat over wie het werk zou moeten doen.

Heb je besloten welke vorm je nodig hebt en wil je hem end-to-end laten bouwen, dan is dat precies wat een Full Build is: zes tot twaalf weken waarin ik de modellaag, de backend, de auth en tenancy, de infrastructuur en de deploy bezit, vanaf dag één gescoped voor het publiek dat de feature werkelijk heeft. De scope van elke opdracht staat op [services](/services), en wil je laten toetsen welke van de twee builds je eigenlijk tekent, stuur dan de featurebeschrijving via [contact](/contact) en ik vertel je welke het is.
