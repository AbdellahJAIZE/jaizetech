---
title: "Ai-agent Bouwen Scope: Waarom 'Antwoorden' Nooit 'Handelen' Is"
description: "Ai-agent bouwen scope die lezen en schrijven als één categorie behandelt, mist het write-pad dat tien weken in zestien verandert. Zo herken je het verschil."
published: "2026-12-26"
tags: ["ai-agent bouwen", "scope bepalen", "AI-implementatie", "software-engineering", "SOW"]
ogImage: "/images/blog/ai-agent-build-actions-vs-chat/cover.jpg"
primaryService: "ai-features"
---
Zes weken. Dat is het gat tussen twee statements of work die ik hier naast elkaar heb gelegd, allebei met de omschrijving "een AI-agent" voor hetzelfde hypothetische Nederlandse boekingsplatform van middelgrote omvang, allebei gescopet door dezelfde engineer, dezelfde stack, dezelfde auth-laag, ongeveer evenveel schermen. De één beantwoordt vragen over boekingen. De ander wijzigt boekingen. Dat ene werkwoord is het hele verschil.

Als je **ai-agent bouwen scope** "antwoorden" en "handelen" als één categorie behandelt, teken je de offerte van tien weken en ontdek je rond week elf dat je het project van zestien weken hebt gekocht. De uitloop krijgt dan de schuld van het model, van integratieverrassingen, of van requirements die verschoven. In mijn ervaring is het bijna nooit een van die drie. Het is het write-pad, en dat was zichtbaar op de dag dat de scope werd geschreven.

Hieronder staat de vergelijking die ik vaker zou willen zien vóór ondertekening: waar de weken werkelijk heen gaan zodra een agent state mag veranderen in een systeem van registratie, en hoe je uit de SOW zelf opmaakt welke van de twee builds een leverancier heeft geprijsd.

## Twee SOW's, hetzelfde team, en een getal dat gelijk had moeten zijn

Noem ze SOW A en SOW B. Beide voor een boekingsplatform met ongeveer 40.000 actieve klanten, een Postgres-database, een betaalprovider en een supportinbox.

**SOW A, de assistent.** Antwoorden in natuurlijke taal over de boekingskennisbank en de eigen boekingshistorie van een klant. "Wanneer is mijn afspraak?" "Wat is jullie annuleringsbeleid voor groepen?" "Is mijn betaling doorgekomen?" Read-only databasetoegang via een view, retrieval over beleidsdocumenten, een chatwidget, escalatie naar een mens als de confidence zakt.

**SOW B, de agent.** Alles uit A, plus: een boeking verzetten, annuleren, een deelrestitutie uitvoeren, het klantrecord in het CRM bijwerken. Dezelfde widget, dezelfde retrieval, dezelfde escalatie.

Een inkoper die die twee lijstjes leest ziet vier extra bullets en prijst ze als vier extra toolintegraties. Een week of twee. Het werkelijke verschil is dat SOW A fout kan zitten en dat het ergste gevolg een verwarde klant is die nog eens vraagt. SOW B kan fout zitten en dan is het ergste gevolg een geannuleerde boeking op zaterdag die niemand kan reconstrueren, een restitutie die twee keer uitgaat, en een CRM-record dat niet meer klopt met de boekhouding. Die twee faalklassen kosten niet hetzelfde om tegen te engineeren, en dat engineeren is het grootste deel van die extra zes weken.

## Wat een ai-agent bouwen scope moet tellen: weken, geen features

De bruikbare eenheid voor dit gesprek is niet "aantal tools dat de agent kan aanroepen". Het is "aantal state-overgangen dat de agent kan veroorzaken, maal het aantal manieren waarop elk daarvan mis kan gaan". Een featurelijst verbergt die vermenigvuldiging. Een eerlijke ai agent build timeline legt hem bloot.

![Ai-agent Bouwen Scope: Waarom 'Antwoorden' Nooit 'Handelen' Is](/images/blog/ai-agent-build-actions-vs-chat/1.jpg)

Neem het verzetten van een boeking. Als feature is het één functie: `reschedule_booking(booking_id, new_slot)`. Als build is het een beschikbaarheidscheck die kan verouderen tussen de read en de write, een agendasync die eventually consistent is, een bevestigingsmail die niet twee keer mag afgaan, een betalingscorrectie als het nieuwe slot anders geprijsd is, een annuleringstermijnregel die afhangt van het oorspronkelijke boekingstijdstip, en een klant die zich halverwege het gesprek bedenkt. Stuk voor stuk testcases die de antwoord-only build domweg niet heeft, omdat een assistent die het annuleringsbeleid beschrijft dat beleid nooit hoeft te toetsen aan een specifieke boeking op een specifiek uur.

Dat is de vorm van het hele probleem. Read-features schalen lineair met het aantal vragen dat je ondersteunt. Write-features schalen met het aantal manieren waarop de wereld kan veranderen tussen het besluit van het model en de commit in de database.

## Het write-pad verdrievoudigt je testoppervlak

Dit is wat één write-pad elke keer de scope in sleept, en wat elk onderdeel kost in het plan.

**Idempotentie.** Agents proberen opnieuw. De LLM-call loopt in een timeout, de orchestratielaag doet de stap over, en de restitutie gaat twee keer de deur uit. Dit goed krijgen betekent idempotency keys op elke muterende tool, een dedupe-store met een verstandige TTL, en tests die dezelfde tool call expres opnieuw afspelen. Ik heb uitgebreid geschreven over [waarom je agent twee keer betaalt](/blog/ai-agent-retry-idempotency); voor scoping-doeleinden: begroot het als echt engineeringwerk op elke write-tool, niet als een vlaggetje dat je één keer aanzet.

**Rollback.** Als stap drie van een reeks van vier faalt, moet iets stap één en twee terugdraaien, of het systeem moet zo ontworpen zijn dat gedeeltelijke afronding veilig is. De meeste boekings- en CRM-API's geven je geen transacties over services heen. Dat betekent compenserende acties, met de hand geschreven, per tool, en getest door bij elke stap een fout te injecteren.

**Audit trail.** Voor een read-only assistent is het loggen van het gesprek genoeg. Voor een agent die geld verplaatst heb je het besluitdossier nodig: welke tool is aangeroepen, met welke argumenten, namens wie, onder welke promptversie, met welk model, en wat het systeem teruggaf. Iemand gaat om dat dossier vragen, een klant die een restitutie betwist of een auditor die wil weten hoe het besluit tot stand kwam. Het er achteraf in bouwen is pijnlijk, omdat de context die je nodig hebt niet meer in scope is op de plek waar je wilt loggen.

**Write-path testing.** Dit is de regel die de meeste offertes overslaan. Een antwoord testen is tekst scoren. Een write testen betekent een fixture-omgeving neerzetten waar de agent echt records mag muteren, de reeks draaien, de eindtoestand asserteren en resetten. Die harness bouwen is op zichzelf een week werk, en het is de week met de meeste hefboom in de hele build.

## Permissiegates prijs je in de scope, niet als security-toevoeging op het eind

Het gangbare patroon is: bouw de agent met brede service-account credentials, krijg de demo werkend, en plan om "de permissies dicht te zetten voor livegang". Dat plan overleeft het contact met week acht niet, want tegen die tijd leunt het gedrag van de agent op toegang die hij nooit had mogen hebben, en het versmallen van die toegang verandert wat de agent kan doen.

Permissieontwerp hoort in de SOW als benoemde deliverable: welke tools er zijn, welke rollen ze mogen aanroepen, wat de limieten per call zijn, en wat de agent nooit mag, ongeacht wat het gesprek vraagt. Een restitutietool die is afgetopt op een vast bedrag per call en per uur is een andere build dan een restitutietool met de volledige API-key van de betaalprovider erachter, en dat verschil is een week ontwerp en leidingwerk. De [blast radius van agentpermissies](/blog/ai-agent-tool-permissions-blast-radius) is iets om te scopen, niet iets om te reviewen.

## Menselijke goedkeuring is een deliverable, geen beleid voor de launchweek

Vrijwel elke handelende agent gaat live met minstens één checkpoint waar een mens bevestigt voordat de write commit. Restituties boven een drempel. Annuleringen binnen de boeteperiode. Alles wat een gemarkeerd account raakt.

Een checkpoint is geen bevestigingsdialoog. Het is een wachtrij, een notificatiepad naar degene die eigenaar is van het besluit, een hold op de openstaande actie met een timeout, een hervatpad dat de wereldtoestand opnieuw valideert (want het slot kan weg zijn tegen de tijd dat de manager op goedkeuren klikt), en een UI voor de goedkeurder met genoeg context om in tien seconden te beslissen. Teams die dit zien als een beleidskeuze voor na de livegang bouwen het uiteindelijk in alle haast, met de agent geblokkeerd tot het er is. Zet het in het plan, met de twee weken die het nodig heeft.

De bijbehorende afweging, welke acties überhaupt een mens nodig hebben, maak je het best vroeg, omdat hij de build verandert. Agents die alleen intern draaien kunnen vaak een paar van deze gates overslaan, en dat is een van de redenen dat [interne tools en klantfeatures anders geprijsd worden](/blog/internal-ai-tool-vs-customer-feature-build), zelfs als het modelwerk identiek is.

## De uitgewerkte schatting: tien weken om te antwoorden, zestien om te verzetten

Grove vorm van de twee plannen voor het boekingsplatform hierboven. Illustratief bedoeld, geen prijslijst.

SOW A, rond tien weken: twee weken data en retrieval over het beleidscorpus, twee op de read-tools en de gesprekslaag, twee op evals en het escalatiepad, twee op de widget en zijn states, twee op hardening, monitoring en livegang.

SOW B, rond zestien weken: diezelfde tien, plus ongeveer een week voor de write-path testharness en de fixture-omgeving, een week voor idempotentie en dedupe over vier muterende tools, anderhalve week voor compenserende acties en failure injection, een week voor permissieontwerp en limieten per call, anderhalve week voor de goedkeuringswachtrij en de UI voor de goedkeurder, en het grootste deel van nog een week verspreid over de audit trail en de extra observability die write-paden nodig hebben. Niets exotisch. Geen research. Alleen de prijs van het mogen veranderen van dingen.

De doorlopende ai agent production cost loopt daarna ook uiteen, vooral omdat handelende agents meer tool-calling-beurten per gesprek draaien en rond elke beurt meer validatie nodig hebben, maar het verschil in de build is waar inkopers als eerste geraakt worden.

## Drie vragen die verraden welke build een leverancier offreert

Stel deze vóór ondertekening, op schrift.

1. **"Noem elke tool in deze agent en markeer per stuk read of write."** Komt er een alinea in plaats van een lijst, dan zijn de write-paden niet geïnventariseerd, en dus niet geschat. Die lijst is de ruggengraat van de hele ai agent SOW.
2. **"Hoe test je dat een write daadwerkelijk correct is uitgevoerd, en waar draait dat?"** Je zoekt een fixture-omgeving en asserties op de eindtoestand. "We testen de prompts" betekent dat het write-pad ongetest is.
3. **"Welke acties vereisen menselijke goedkeuring, en zit de goedkeuringswachtrij in deze scope?"** Bestaat goedkeuring wel in het ontwerp maar niet in de deliverables, dan betaal je er later voor, op een slechter moment.

Een leverancier die alle drie concreet beantwoordt, offreert de build die jij denkt te kopen. Een leverancier die alleen de eerste beantwoordt, offreert een assistent en noemt het een agent. Oogt de offerte zelf dun, dan zijn de [zeven lagen die elke offerte verzwijgt](/blog/full-ai-feature-build-scope-cost) een redelijke checklist om hem tegenaan te houden.

Als ik een **Full Build** aanneem, zes tot twaalf weken end to end, gaan de write-paden, permissiegates en goedkeuringscheckpoints het scopedocument in vóór week één, omdat dat de weken zijn die bepalen of de agent live gaat. Hoe ik die builds scope en draai lees je op de [servicespagina](/services). Sta je op het punt een SOW te tekenen voor een agent die echte acties gaat uitvoeren, stuur hem via [contact](/contact) en ik vertel je welke van de twee builds erin geprijsd zit.
