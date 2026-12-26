---
title: "AI feature onderhoudsschema: wat elke dinsdag écht checken"
description: "Zonder ai feature onderhoudsschema degradeert je AI-feature stil. Dit artikel geeft het dagelijkse, wekelijkse en maandelijkse schema dat werkt."
published: "2026-12-26"
tags: ["AI onderhoud", "LLM evaluatie", "post-launch", "production hardening", "AI monitoring"]
ogImage: "/images/blog/ai-feature-maintenance-schedule/cover.jpg"
primaryService: "hardening"
---
Zes weken na een oplevering is de vraag die ik het vaakst krijg niet "werkt het nog?" maar "wat moeten we eigenlijk doen?" In het contract stond dat het onderhoud overgaat naar het klantteam, of naar een retainer van twee dagen per maand, en iedereen heeft getekend. Niemand heeft het **ai feature onderhoudsschema** zelf opgeschreven: wat er dagelijks gebeurt, wat wekelijks, wat één keer per kwartaal wordt bekeken, en wat degene die ervoor staat op dinsdagochtend daadwerkelijk moet openen.

Dat gat is geen omissie in het juridische werk. Het is een gat in het engineeringwerk. Een AI-feature degradeert langs assen die een gewone webservice niet kent, en die degradatie is stil. Er komt geen enkele 500. De dashboards blijven groen. De feature beantwoordt elk verzoek dat binnenkomt, en een groeiend deel van die antwoorden wordt slechter.

Hieronder staat de cadans die ik inricht wanneer ik een feature harden die iemand anders heeft gebouwd. Hij is bewust saai en bewust klein, want een schema dat vier uur per week kost, wordt in maand twee verlaten.

## Het opleveringsgesprek ging over status, niet over dinsdag

De meeste opleveringsdocumenten die ik lees zijn inventarissen. Repolocaties, environment variables, het architectuurdiagram, wie welke cloudrol heeft, een runbook om de service te herstarten. Allemaal nuttig. Allemaal statisch.

Wat er bijna nooit in staat, is een terugkerende actielijst met eigenaren en frequenties. Ik heb eerder geschreven over [wie het onderhoud bezit in maand vier](/blog/ai-feature-maintenance-after-handover) en over [waarom een opleveringsgesprek geen transitieplan is](/blog/ai-build-handover-90-day-plan). Die twee beantwoorden de bezettingsvraag. Dit is de andere helft: zodra er een naam op het organogram staat, wat doet die persoon dan met de tijd?

Als je niet kunt beantwoorden "wat opent de onderhouder als eerste op dinsdagochtend, en welk getal schrijft die op", dan heb je geen post-launch AI maintenance. Dan heb je een contactpersoon.

## Waar een ai feature onderhoudsschema je eigenlijk tegen beschermt

Vier dingen veranderen onder een feature die een maand lang geen commits heeft gehad.

![AI feature onderhoudsschema: wat elke dinsdag écht checken](/images/blog/ai-feature-maintenance-schedule/1.jpg)

**Het model verandert.** Provider-endpoints die naar een niet-gepinde alias wijzen worden bijgewerkt, en zelfs gepinde snapshots draaien achter een serving-stack die jij niet beheert. De output verschuift in toon, in breedsprakigheid, in hoe snel hij weigert. De mechaniek daarvan heb ik beschreven in [stille modelupdates](/blog/silent-model-updates-ai-feature); voor het onderhoudsschema telt alleen dat je het niet te horen krijgt, en dat je gebruikers het eerder merken dan je monitoring.

**De data verandert.** Je kennisbank krijgt nieuwe documenten. Iemand herstructureert de Confluence-ruimte. Een product hernoemt een abonnementsvorm, en nu haalt retrieval twee documenten op die elkaar tegenspreken omdat het oude nooit is gearchiveerd. De retrievalkwaliteit zakt zonder dat er één regel retrievalcode is gewijzigd.

**De gebruikers veranderen.** De vragen die mensen in de lanceerweek stelden zijn niet de vragen die ze in maand drie stellen. Vroege gebruikers vragen wat er in de demo zat. Latere gebruikers vragen wat ze echt nodig hebben, en dat ligt meestal net ernaast en vaak buiten scope. Je evalset is gebouwd uit de eerste groep.

**De prompts veranderen.** Dit is degene die mensen verrast. Iemand tweakt een system prompt om een klacht op te lossen, zet het op donderdag live, en niemand diffed het tegen de versie van vorige maand. Drie tweaks later spreekt de prompt zichzelf tegen en is de feature slechter in precies datgene waar hij oorspronkelijk goed in was.

Geen van die vier levert een alert op. Dat is de hele reden dat een agenda het instrument is en niet een pager.

## Dagelijks: één check, vijf minuten, en een getal dat je opschrijft

De dagelijkse check is geen review van het verkeer van gisteren. Het is een canary-run: een vaste set van 15 tot 30 inputs met bekend-goed verwacht gedrag, uitgevoerd tegen productie (of een pad dat identiek is aan productie), volgens schema, met de pass rate vastgelegd.

Kies die canary-set uit echt verkeer, niet uit je hoofd. De gevallen die ik er standaard in houd: de twee of drie vragen die tijdens de build kapot gingen en zijn gefixt, één input per retrievalbron, één multi-turn case, één input per ondersteunde taal, en één adversarieel geval dat moet weigeren.

yaml
schedule: "0 7 * * 1-5"
suite: production-canary.yaml
env: production
record_to: metrics/canary/{date}.json
alert_below: 0.93
notify: team-channel

Twee regels maken die vijf minuten de moeite waard. Ten eerste: de drempel triggert een bericht naar een mens, geen stille logregel. Ten tweede: iemand leest de output ook als hij slaagt, want het interessante signaal is meestal een case die nog steeds slaagt maar waarvan het antwoord langer, vager of anders gestructureerd is geworden. Pass rate alleen verbergt dat, en dat is hetzelfde faalpatroon als in [de kloof tussen groene evals en klachten van support](/blog/llm-eval-pass-rate-user-complaints-gap).

Naast de canary één blik op de operationele basis: error rate, timeout rate, en het aantal requests dat op het fallback-pad terechtkomt. Heeft je feature een escalatieroute naar een mens, dan is het dagelijkse getal dat er het meest toe doet: escalaties als aandeel van de sessies. Een sprong daar gaat vooraf aan elke kwaliteitsklacht die ik ooit heb onderzocht.

Realistische tijdsbesteding: vijf minuten, en op de meeste dagen nul, omdat het bericht in het kanaal genoeg is.

## Wekelijks: de eval-herhaling die de meeste teams na week twee stilletjes overslaan

De volledige evalsuite is groter dan de canary. Een paar honderd cases, gescoord op datgene waarop de feature daadwerkelijk wordt beoordeeld: retrievalrelevantie en faithfulness voor een RAG-assistent, taakvoltooiing voor een agent, veldnauwkeurigheid bij extractie voor een documentpipeline.

Draai hem wekelijks, tegen productieconfiguratie, met resultaten per run opgeslagen zodat je ze kunt uitzetten in de tijd. Niet "is hij geslaagd" maar "wat was het getal deze week tegenover drie weken geleden". LLM eval drift laat zich zien als een helling, niet als een failure. Een suite die over vier weken 0,91, 0,90, 0,89 en 0,88 scoort, vertelt je iets wat geen enkele losse run vertelt.

Het wekelijkse blok heeft drie onderdelen en kost minder dan een uur zodra het staat:

- Draai de suite opnieuw en vergelijk met de voorgaande vier weken.
- Triageer de nieuwe failures. Niet fixen: triageren. Bepaal per geval of het een regressie is, een case die altijd al marginaal was, of een slechte evalcase die herschreven moet worden.
- Voeg twee tot vijf nieuwe cases toe uit het echte verkeer van die week, vooral uit geëscaleerde sessies of sessies met een duim omlaag. Een evalset die niet groeit, vertegenwoordigt je gebruikers binnen een kwartaal niet meer.

Het patroon van overslaan is overal hetzelfde. Week één en twee draait hij. Week drie zit de onderhouder op iets anders, week vier faalt de suite op een dependency van de eval-harness die niemand heeft bijgewerkt, en in week zes draait de suite helemaal niet meer zonder dat iemand heeft besloten ermee te stoppen. De oplossing is weinig glamoureus: de wekelijkse run is een geplande job die luid faalt wanneer de harness zelf breekt, niet iets wat een mens zich moet herinneren.

## Maandelijks: kosten per request, p95-latency en de promptdiff die niemand las

Maandelijks is waar je kijkt naar de getallen die alleen over een langer venster betekenis hebben.

**Kosten.** Niet het factuurtotaal. Kosten per request, en kosten per request uitgesplitst naar de paden die ertoe doen. AI feature cost monitoring die alleen de maandrekening volgt, mist een stijging van 40% in gemiddeld aantal tokens per request die schuilgaat achter een daling in volume. Haal input-tokens, output-tokens en cached tokens apart op, want een cache hit rate die na een promptwijziging stilletjes van 60% naar 20% zakte, ziet er op de factuur precies hetzelfde uit als "we zijn duurder geworden". Vertekent één tenant of één workflow het gemiddelde, dan is [attributie per klant](/blog/llm-cost-attribution-per-customer) de instrumentatie waard.

**Latency.** p50 is geruststellend en vrijwel nutteloos. Volg p95 en p99, gesplitst per requesttype, en kijk naar time-to-first-token los van de totale completion time als er iets streamt. Een p95 die in twee maanden opkroop van 3,1s naar 4,8s is precies het soort ding waar gebruikers zich aan aanpassen door de feature minder te gebruiken, wat een maand later in je engagementcijfers verschijnt dan in je latencygrafiek.

**De promptdiff.** Haal elke wijziging op aan elke prompt, system message, tooldescription en retrievaltemplate sinds de vorige review, en lees ze als één geheel. Dit is het uur met de hoogste opbrengst in het hele schema en precies het uur dat niemand neemt. Zijn je prompts niet zo geversioneerd dat die diff binnen twee minuten te produceren is, dan is dat het eerste wat je repareert. Prompts die in een leverancierconsole zonder historie zijn bewerkt, vormen een oppervlak dat je niet kunt reviewen.

**De vorm van het gebruik.** Wat vragen mensen eigenlijk? Cluster een steekproef van de inputs van die maand en vergelijk met vorige maand. Nieuwe intentclusters zijn óf een productkans óf een risico buiten scope, en allebei verdienen een beslissing in plaats van drift.

Reken op een halve dag per maand. Schrijf die vier getallen elke keer op dezelfde plek, zodat je over een half jaar een lijn hebt en geen verzameling indrukken.

## Per kwartaal: de uitfaseringsmelding en de oefening die je nooit hebt gedraaid

Twee keer ben ik erbij gehaald omdat de uitfaseringsdatum van een provider was aangebroken terwijl het team nog op het model zat dat werd uitgezet. Beide keren was de melding maanden eerder verstuurd, naar een adres dat doorstuurde naar een gedeelde inbox die niemand bijhield. Model deprecation monitoring is een kwartaaltaak van twintig minuten: loop de uitfaseringspagina van elke provider na tegen elk model-id dat je code daadwerkelijk aanroept, inclusief embeddingmodellen, rerankers en wat de eval-harness als judge gebruikt.

Embeddings verdienen een eigen regel op die lijst, want een corpus opnieuw embedden is een migratie met downtime-risico en geen configwissel. Ik heb uitgebreider beschreven [waarom uitfasering van embeddingmodellen RAG stilletjes breekt](/blog/embedding-model-deprecation-migration).

Het tweede kwartaalitem is een oefening. Kies een faalmodus en voer de respons echt uit: de provider geeft een uur lang 429's, het primaire model is onbereikbaar, de retrievalindex geeft niets terug, een promptwijziging moet worden teruggedraaid. Loop het runbook door met een stopwatch. Wat je test is niet het systeem, maar of de huidige onderhouder (vaak niet de persoon voor wie het runbook geschreven is) het onder druk kan volgen. De meeste runbooks stranden op een ontbrekende credential of een stap die toegang veronderstelt die iemand niet meer heeft.

Sluit het kwartaal af met een nieuwe nulmeting: genereer de evalset opnieuw uit het verkeer van de afgelopen drie maanden, zet cases uit die niets meer vertegenwoordigen, en leg de huidige kosten- en latencycijfers vast als nieuwe referentielijn.

## Wat dit in uren kost, en waarom "bel maar als het stuk is" geen schema is

Bij elkaar opgeteld kost deze cadans ongeveer twee tot vier uur per maand voor één feature in stabiele toestand, plus wat de fixes zelf vragen. Dat is het eerlijke getal, en het is klein genoeg dat het gebruikelijke bezwaar ("we hebben geen capaciteit voor onderhoud") in werkelijkheid een bezwaar is tegen het benoemen van een eigenaar.

"Bel maar als het stuk is" werkt niet, omdat de hierboven beschreven faalvormen niets stukmaken. Er is geen alert om op te reageren. Tegen de tijd dat iemand belt, degradeert de feature al weken, is de prompthistorie een raadsel, en moet de oorzaak worden gereconstrueerd uit de logs die er toevallig nog zijn. Reactieve support is geprijsd op incidenten, en dit is geen incident. Dit is erosie.

Staat je feature live en is het onderhoudsplan een naam in een contract, dan is een Production Hardening-traject (drie tot zes weken) waar deze cadans wordt gebouwd: evals die volgens schema draaien, promptversiebeheer dat de maandelijkse diff mogelijk maakt, instrumentatie op kosten en latency, en een runbook dat degene met dienst echt kan volgen. Hoe dat traject is afgebakend lees je op de [dienstenpagina](/services), en wil je doornemen wat je huidige opzet al meet, [neem dan contact op](/contact).
