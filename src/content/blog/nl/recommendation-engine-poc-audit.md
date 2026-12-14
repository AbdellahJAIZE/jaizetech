---
title: "Recommendatie-engine POC-audit: waarom NDCG online lift niet voorspelt"
description: "Een recommendatie-engine POC-audit ontleedt exposure bias, cold start en feedback loops voordat NDCG-winst je uitrolbudget stuurt."
published: "2026-12-14"
tags: ["recommendatie-engine", "poc-audit", "machine learning", "a/b-testen", "e-commerce"]
ogImage: "/images/blog/recommendation-engine-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
NDCG@10 van 0,41 tegen 0,33 voor de bestaande rules-based carrousel, gemeten op zes maanden teruggespeelde kliklogs. Dat is de slide waarmee een recommendatie-engine pilot groen licht krijgt, en het is de zwakste input in het uitrolbesluit dat je nu gaat nemen. Een offline replay vertelt je dat het nieuwe model historische kliks hoger rangschikt dan het oude systeem deed. Het vertelt je niet wat er met omzet per sessie gebeurt zodra het model gaat bepalen wát mensen te zien krijgen. Een recommendatie-engine POC-audit bestaat om die twee claims uit elkaar te trekken voordat het uitrolbudget vastligt.

Het verschil is structureel, geen kwestie van slordig evalueren. Offline ranking-metrics worden berekend op een dataset van impressies en kliks die je huidige recommender heeft geproduceerd. Het model dat je scoort heeft nooit de kans gehad om iets buiten die set te tonen, dus elk item dat het had willen laten zien en dat niemand ooit gezien heeft, telt standaard als een non-klik. Je stelt de vraag "is dit model het eens met de historie" en leest het antwoord als "verdient dit model meer geld".

Ik heb drie retailpilots de offline lat ruim zien halen en daarna vlak of negatief zien uitkomen in hun eerste echte A/B-test. De redenen herhalen zich, en ze zijn in een week te controleren.

## De offline winst en het online getal dat hij slecht voorspelt

Begin bij wat NDCG eigenlijk meet. Het beloont relevante items bovenaan een gerangschikte lijst, verdisconteerd naar positie. Relevantie betekent in een replay: "de gebruiker heeft dit item geklikt of gekocht in de gelogde sessie". De metric meet dus overeenstemming met gedrag uit het verleden, onder blootstelling uit het verleden.

Online lift is een andere grootheid: incrementele omzet, incrementele conversies, of incrementeel ontdekte items, toe te schrijven aan de nieuwe policy ten opzichte van een controlegroep. Die twee correleren zwak, en de correlatie is niet stabiel tussen verticals. In fashion en boodschappen, waar herhaalaankopen domineren, kan een model offline winnen door te leren herrangschikken wat de klant toch al elke week koopt. Dat is bijna gratis offline nauwkeurigheid en bijna nul incrementele omzet, want die items kwamen via zoeken sowieso in het mandje.

Dit is het eerste dat ik toets en het makkelijkst te ontleden. Splits de offline evaluatie op naar de vraag of het geklikte item al in de eigen historie van de gebruiker voorkwam, of in het bovenste deciel van catalogus­populariteit zat. In de meeste pilots zit een groot deel van het NDCG-verschil tussen nieuw model en baseline precies in die twee bakken. Verdwijnt het voordeel zodra je beperkt tot items die de gebruiker nooit eerder kocht en die geen bestseller zijn, dan heeft het model recency en populariteit geleerd. Dat deed je oude carrousel al.

Offline NDCG vs online lift is geen raadsel meer zodra je het zo uit elkaar trekt. Niemand doet die decompositie, omdat het getal op de slide de lat al gehaald had.

## Wat een recommendatie-engine POC-audit toetst en NDCG nooit toont

Een auditweek op een recommender is geen modelreview. Ik besteed een paar uur aan het model en de rest aan vier dingen die de replay niet kan zien: hoe scheef de trainingslogs zijn, hoe het systeem zich gedraagt voor gebruikers en items zonder historie, wat de feedback loop over weken met catalogusdekking doet, en of het serveerpad standhoudt bij volledige catalogus en echt verkeer in plaats van op pilotschaal.

![Recommendatie-engine POC-audit: waarom NDCG online lift niet voorspelt](/images/blog/recommendation-engine-poc-audit/1.jpg)

Elk van die vier levert een concreet artefact op. De exposure-bias diagnose levert een propensity-gecorrigeerde herschatting van de offline lift. De cold-start uitsplitsing levert cijfers per cohort in plaats van één gemiddelde. De feedback-loop check levert een simulatie van dekking en populariteitsconcentratie over een realistische uitrolhorizon. Het latencywerk levert een p95 en p99 onder candidate generation over de volledige catalogus. Samen vertellen ze je of het pilotgetal overeind blijft, en hoe de online test eruit moet zien om het te bevestigen.

Het patroon komt bekend voor als je mijn stuk over de [vraagvoorspelling POC-audit](/blog/demand-forecasting-poc-audit) hebt gelezen: één historische accuracy-metric is een geldig antwoord op een vraag die op het moment van uitrollen niemand stelt.

## Je logs trainen het model op de exposure bias die je al had

Elke klik in je trainingsset is geconditioneerd op een impressie, en elke impressie is gekozen door het bestaande systeem. Toont je huidige carrousel acht items en krijgen de eerste twee het leeuwendeel van de aandacht, dan bevatten je logs flinke positiebias bovenop selectiebias. Items die nooit getoond zijn hebben geen kliks, en een model dat op die data traint leert dat ze het tonen niet waard zijn.

Het praktische gevolg is cirkelredenering. Het nieuwe model wordt getraind op wat het oude systeem toonde, geëvalueerd tegen wat het oude systeem toonde, en als beter beoordeeld omdat het preciezer overeenkomt met het blootstellingspatroon van dat oude systeem. Daar kom je niet onderuit met een nettere train/test-split. Het zit in het datagenererende proces ingebakken.

Er zijn twee uitwegen, en een audit vertelt je welke van de twee voor jou beschikbaar is.

De eerste is inverse propensity weighting. Als je per getoond item de kans hebt gelogd die je bestaande systeem eraan toekende, kun je de offline evaluatie herwegen om te benaderen wat onbevooroordeelde blootstelling had opgeleverd. De meeste teams hebben geen propensities gelogd, omdat het bestaande systeem uit deterministische regels bestond. Deterministische logging betekent propensity één voor getoonde items en nul voor al het andere, en off-policy schatters met nul-propensity support zijn geen schatters maar extrapolatie.

De tweede is een exploratiebudget. Wijs een kleine schijf impressies toe, zoiets als 2 tot 5 procent, aan gerandomiseerde of epsilon-greedy plaatsing, en log die randomisatie. Die schijf is vanaf dat moment je onbevooroordeelde evaluatieset. Het kost je op korte termijn een beetje conversie en het is de enige manier om een eerlijke offline schatter te krijgen voor het model ná dit model. Mijn advies is om ermee te beginnen vóór de uitrol, niet erna, omdat je er een aantal weken van wilt hebben tegen de tijd dat het volgende model klaar is.

Wat ik terugrapporteer is meestal bot: met deterministische logging en zonder exploratieschijf is het offline getal niet te corrigeren, en is een online test het enige geldige bewijs. Daarmee verandert het uitrolplan van "ship it" naar "ship it naar 5 procent met een vastgelegde readout".

## Cold start: de gebruikers en items waarvoor de pilot nooit hoefde te scoren

Een replay evalueert het model op sessies die in het log voorkomen. Sessies van eerste bezoekers zonder historie en zonder identiteit zijn ofwel afwezig ofwel weggesneden, en net gelijste items zonder interacties vallen tijdens de dataprep uit de candidate set. De pilot heeft dus nooit hoeven aanbevelen voor de twee cohorten die commercieel het zwaarst wegen.

Trek die cohortsplitsing zelf, voordat iemand een audit draait. Groepeer sessies naar: ingelogd met meer dan twintig interacties, ingelogd met één tot twintig, anoniem terugkerend met cookiehistorie, en echt nieuw. In de retaillogs die ik heb bekeken vormen de long-tail- en nieuwe-gebruikercohorten een forse minderheid van de sessies en een kleiner aandeel van de omzet, maar het is wel waar je groeibudget landt. Als de NDCG van je pilot grotendeels op het cohort met zware historie is berekend, beschrijft dat getal je trouwste klanten en verder niets.

Recommendation engine cold start aan de itemkant is het scherpere risico voor merchandising. Een collaborative filtering-model heeft geen embedding voor een SKU die vanochtend is gelijst, dus nieuwe binnenkomers zijn structureel onzichtbaar tot ze interacties verzamelen die ze alleen kunnen krijgen door getoond te worden. Inkoop merkt dat snel, en het komt binnen als "waarom staat de nieuwe collectie in geen enkele carrousel". De oplossing is een content-based of two-tower fallback op attributen en tekst, plus een vast gereserveerd exploratieslot dat elk nieuw item zijn eerste weken krijgt. Dat is een ontwerpbeslissing, en die hoort vóór de uitrol genomen te worden in plaats van in maand twee ingelapt.

## Een lift kan een sleur worden, en niemand heeft er een dashboard voor

Feedback loop bias in een recommender is de traagste faalmodus en het moeilijkst te zien in een A/B-readout. Het model toont items waar het zeker over is, die items verzamelen meer interacties, de volgende trainingsronde wordt er nog zekerder over, en de catalogusdekking versmalt week na week. De click-through rate kan die hele tijd stijgen. Omzet volgt een tijdje, en vlakt dan af naarmate de aanbevelbare catalogus richting de kop krimpt.

Een A/B-test van twee weken vangt dit niet, want de loop heeft hertrainingscycli nodig om zich op te stapelen. Wat het wel vangt is monitoring die je vóór de launch definieert:

- **Catalogusdekking**: aandeel unieke SKU's dat in de afgelopen 7 dagen minstens één impressie kreeg, afgezet tegen de baseline van vóór de uitrol.
- **Populariteitsconcentratie**: Gini-coëfficiënt of het impressie-aandeel van de top 1% items, wekelijks in een trendlijn.
- **Noviteit**: aandeel aanbevolen items waar de gebruiker nog nooit interactie mee had.
- **Doorlooptijd nieuw item tot eerste impressie**: mediaan aantal dagen van listing tot eerste aanbevelingsslot.

Dit zijn guardrails, geen optimalisatiedoelen. Het punt is dat 4 procent conversielift gekocht met 30 procent minder catalogusdekking een afweging is die je merchandising- en inkoopteams bewust horen te maken, en de meesten komen er achttien maanden later achter als de leveranciersrapportages binnenkomen.

## Serveerlatency op volledige catalogusschaal

De pilot scoorde offline een paar duizend kandidaten zonder deadline. Productie moet ophalen uit de volledige catalogus, scoren, businessregels toepassen (voorraad, regionale beschikbaarheid, margeondergrenzen, uitgesloten merken, promotionele pinning) en binnen het pagina-budget terugkomen. Boven ruwweg honderdduizend items heb je approximate nearest neighbour retrieval nodig, en dan worden indexkeuze, recall at k, indexbouwtijd en geheugengebruik allemaal levende beslissingen.

Drie dingen die ik in de auditweek meet: p95 en p99 latency bij realistische concurrency met de echte candidate set, kosten per duizend aanbevelingsverzoeken inclusief de feature store-reads, en het gedrag wanneer de modelservice een timeout geeft. Dat laatste telt zwaarder dan het klinkt. Een recommender zonder gedefinieerde fallback naar een gecachete of rules-based carrousel maakt van een modelhapering een leeg schap op je homepage. Recommendation engine production readiness gaat grotendeels over dat fallbackpad en over hoe vers de features erachter werkelijk zijn, hetzelfde terrein dat ik voor retrieval-systemen beschreef in [RAG evaluatie metrics](/blog/rag-evaluation-metrics-production).

## Wat er in 90 dagen live gaat, en de test die lift echt bewijst

De opbrengst van de week is een punchlist plus een plan, en dat plan heeft meestal deze vorm. Eerste twee weken: exploratieschijf live in productie met propensity-logging, cold-start fallback voor nieuwe items en anonieme sessies, guardrail-dashboards gebouwd. Week drie tot zes: de online test, netjes gedimensioneerd, met omzet per sessie als primaire metric en dekking, latency en blootstelling van nieuwe items als guardrails. Week zeven tot twaalf: hertrainingscadans, driftmonitoring en het rollbackpad, aangenomen dat de test positief uitleest.

Over die test zelf, de details die bepalen of je hem kunt vertrouwen: randomiseer op gebruiker, niet op sessie, anders besmet je beide armen met dezelfde persoon. Controleer sample ratio mismatch op dag één, voordat je naar enige uitkomst kijkt. Dimensioneer op de variantie van omzet per sessie in plaats van die van click-through, wat er meestal op neerkomt dat de test langer loopt dan iedereen had gedacht. Leg de readout-datum en de beslisregel vooraf vast. Verkoop je op een marktplaats of is je voorraad per item eindig, voeg dan een check op interferentie tussen armen toe, want als de behandelarm de voorraad wegkoopt verandert dat waar de controlearm nog op kan converteren.

Een pilot die een offline lat haalt is goed nieuws. Het is bewijs dat er signaal zit. Het is geen bewijs dat dat signaal overleeft als het als policy wordt ingezet, en de vier checks hierboven kosten een week tegenover een uitrol die een kwartaal kost.

Zit je recommendatiepilot precies op dat beslispunt, dan is de [POC Audit](/services) een sprint van één week: ik meet de exposure bias in je logs, splits de cold-start cohorten uit, belast het serveerpad op volledige catalogusschaal, en lever een geprioriteerd rapport plus een 90-dagenplan met het A/B-ontwerp uitgeschreven. [Neem contact op](/contact) met je pilotresultaten en je logging-opzet, dan vertel ik je in het eerste gesprek of het offline getal te corrigeren is of dat een online test het enige eerlijke bewijs is dat je kunt krijgen.
