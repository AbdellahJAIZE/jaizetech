---
title: "Fraudedetectie POC-audit: waarom 99% recall niets zegt"
description: "Een fraudedetectie POC-audit toont wat een confusion matrix verbergt: kosten, driftrisico en reviewvolume die go-live kunnen vertragen."
published: "2026-12-14"
tags: ["fraudedetectie", "POC-audit", "machine learning", "AI-compliance", "modelgovernance"]
ogImage: "/images/blog/ai-fraud-detection-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
99,2% recall bij een false-positive rate van 0,4%, gemeten over achttien maanden historische transactiedata. Dat is het getal op de slide die ik meestal toegestuurd krijg vlak voordat een fraudemodel live gaat, en het is niet het getal dat over go-live zou moeten beslissen. Wat dat wel bepaalt: hoeveel legitieme betalingen je model per dag blokkeert, wat elk van die blokkades je kost aan supportcontacten en klantverloop, en of je analisten de wachtrij leeg krijgen voordat de volgende batch binnenkomt. Een fraudedetectie POC-audit bestaat om die tweede set cijfers te produceren, omdat de confusion matrix uit de backtest dat structureel niet kan.

Het gat ontstaat niet door slordigheid. Een backtest beantwoordt een nette vraag: hoe goed scheidt dit model, gegeven gelabelde historie, de fraude die uiteindelijk bevestigd is van al het andere? Productie stelt een andere vraag: hoe gedraagt dit systeem zich als beslismechanisme, gegeven live verkeer waarin fraudeurs actief je huidige regels aftasten, labels die weken te laat en incompleet binnenkomen, en een toezichthouder die verwacht dat je elke geautomatiseerde blokkade kunt uitleggen? Dat zijn verschillende vragen, en een model kan prima scoren op de eerste en onleverbaar zijn op de tweede.

Hieronder de technische reden waarom die twee uit elkaar lopen, met de rekensom die het concreet maakt.

## Wat een fraudedetectie POC-audit toetst en een confusion matrix nooit laat zien

Een confusion matrix is een samenvatting van een statische evaluatie op een bevroren dataset. Over drie dingen die bepalen of het systeem het contact met echte transactiestromen overleeft, zegt hij niets.

![Fraudedetectie POC-audit: waarom 99% recall niets zegt](/images/blog/ai-fraud-detection-poc-audit/1.jpg)

Het eerste is kostenasymmetrie. Een confusion matrix telt false positives, maar beprijst ze niet. Het blokkeren van een abonnementsverlenging van €12 bij een klant die daarna je servicedesk belt kost iets heel anders dan het blokkeren van een leveranciersbetaling van €40.000 op de middag van een deadline. Als je evaluatie beide als "één FP" behandelt, heb je geen enkele grond om een drempelwaarde te kiezen.

Het tweede is de tegenstander. De fraudevoorbeelden in je backtest zijn geproduceerd door fraudeurs die de controles aanvielen die je toen had, niet het model dat je straks deployt. Vanaf het moment dat het model live staat, begint de aanvalsverdeling daarop te reageren. Geen enkele historische holdout bevat die reactie.

Het derde is de beslisketen ná de score. Een modeloutput is geen blokkade. Tussen score en blokkade zitten een drempelwaarde, een rules-laag, meestal een step-up authenticatiepad, een wachtrij voor menselijke review, een bericht richting de klant en een auditregistratie. De meeste POC's die ik beoordeel hebben het model en een drempelwaarde. Alles daarna is een slide met de titel "operationele inbedding, nader te bepalen".

Een auditweek gaat grotendeels over die drie. Ik draai het model opnieuw op recent verkeer onder verschoven condities, beprijs de fouten met de echte kostencijfers van de klant, en belast de wachtrij met realistische volumes. Het model zelf krijgt meestal een paar uur. Diezelfde scheefheid zie ik in andere verticals terug: mijn overzicht van [terugkerende POC-auditbevindingen](/blog/ai-poc-audit-recurring-findings) noemt de gaten die zich over opdrachten heen herhalen, en "de beslisketen na het model" staat daar elke keer bovenaan.

## Waarom accuracy en zelfs F1 liegen bij een positieve klasse van 0,3%

Neem een betaalstroom van 200.000 transacties per dag met een fraudepercentage van 0,3%. Dat zijn 600 frauduleuze transacties en 199.400 legitieme. Pas nu de cijfers van de slide toe: 99,2% recall, 0,4% false-positive rate.

- True positives: 595 van de 600 fraudepogingen gepakt.
- False negatives: 5 gemist.
- False positives: 0,4% van 199.400, oftewel **798 geblokkeerde legitieme transacties per dag**.
- Precision: 595 / (595 + 798) = **42,7%**.

Het model met 99,2% recall heeft dus vaker ongelijk dan gelijk op het moment dat het iets blokkeert. Zevenenvijftig van elke honderd blokkades raken een betalende klant. De accuracy is ondertussen 99,6%, slechter dan wat je zou halen door alles goed te keuren (99,7%). F1 komt rond de 0,60 uit en vertelt je vrijwel niets bruikbaars, omdat die een gemiste fraude en een geblokkeerde legitieme betaling als gelijkwaardige fouten weegt. Gelijkwaardig zijn ze in geen enkel bedrijf waar ik heb gewerkt.

Dit is de kern van imbalanced classification in AI-productie: bij een base rate van 0,3% is de noemer voor false positives 332 keer groter dan die voor true positives, waardoor een false-positive rate die oogt als een afrondingsfout de dominante operationele kostenpost wordt. Een verschuiving van 0,1 procentpunt in de FPR verandert je dagelijkse aantal blokkades met zo'n 200 transacties. Een verschuiving van 0,1 punt in recall verandert je aantal gemiste fraudes met minder dan één.

De fix in de audit is geen andere hoofdmetric. Het is een kostenmatrix met echte getallen erin. Stel dat een geblokkeerde legitieme transactie je €6 aan afhandeling kost (contactcentertijd plus de wrijving van opnieuw proberen) en een gemiste fraude gemiddeld €340 aan verlies na recovery. Dan geldt bij bovenstaande cijfers: 798 × €6 = €4.788 per dag aan wrijvingskosten tegenover 5 × €340 = €1.700 per dag aan fraudeverlies. Je model geeft bijna drie euro klantwrijving uit voor elke euro fraude die het voorkomt. Dat kan alsnog de juiste keuze zijn als je toezichtrisico of je chargeback-ratio dat eist, maar niemand hoort die verhouding na de launch te ontdekken. Die kostenaannames zijn hypothetisch, de structuur van de berekening niet, en je finance- en serviceteam kunnen je de echte cijfers in een middag geven.

Draai die berekening over de hele threshold sweep in plaats van op één punt. De curve is in het gebied dat ertoe doet meestal vlakker dan mensen verwachten, wat betekent dat je vaak een punt recall kunt inleveren voor een forse daling in fraud model false positives. Die ruil blijft onzichtbaar als je alleen naar het werkpunt kijkt dat de data scientist heeft gekozen.

## Fraudeurs lezen het model van vorig kwartaal, niet dit

Concept drift bij fraudedetectie is niet de rustige distributieverschuiving die je bij vraagvoorspelling krijgt, waar seizoenspatronen en macro-omstandigheden de grond langzaam onder je laten bewegen. Het is adversarieel. Iemand wordt betaald om de rand van je beslisgrens te vinden, en die krijgt snelle feedback: een goedgekeurde transactie vertelt hem dat de probe werkte.

Het praktische gevolg is dat je backtest-prestatie een bovengrens is met een korte halfwaardetijd. Patronen die fraude in het trainingsvenster scheidbaar maakten (velocity-bursts vanaf één device, card testing binnen een smalle bedragsrange, een geolocatie-mismatch) zijn precies de patronen die wegge-engineerd worden zodra je gaat blokkeren. Wat ervoor in de plaats komt lijkt per constructie meer op legitiem gedrag, want dat is het optimalisatiedoel.

Drie dingen die ik in de auditweek test:

**Temporele validatiediscipline.** Als de POC willekeurige k-fold splits over de volledige historie gebruikte, zijn de gerapporteerde cijfers opgeblazen en moet je ze weggooien, niet bijstellen. Fraude komt in campagnes: hetzelfde muilezelnetwerk, dezelfde BIN-range, hetzelfde uur. Willekeurige splits zetten transacties uit één campagne aan beide kanten van de scheidslijn, waardoor het model deels zit te memoriseren. Ik bouw de evaluatie om naar een forward-chaining split (trainen tot maand N, testen op maand N+1) en vergelijk. Een daling van tien tot twintig punten precision tussen een willekeurige en een temporele split is normaal, en dat is het eerlijkere getal.

**Feature staleness en leakage.** Elke feature die berekend is met kennis die het systeem op scoringsmoment niet heeft (een chargeback-vlag, een definitieve disputestatus, een verrijking die op T+2 binnenkomt) blaast de backtest op en degradeert stilletjes zodra je hem eruit haalt. Ik toets elke feature aan één vraag: is deze waarde, voor deze transactie, beschikbaar op de milliseconde dat de beslissing moet vallen?

**Verval meten, niet veronderstellen.** De bruikbare deliverable is niet "het model gaat driften". Het is een gemeten vervalcurve uit de historische data: hertrainen op maand N, evalueren op N+1 tot en met N+6, en kijken waar precision wegzakt. Halveert precision in maand drie, dan ken je nu je hertrainingscadans en je monitoringdrempels, en kun je ze begroten. Kun je het niet meten omdat de labelhistorie te dun is, dan is dat op zichzelf een bevinding die je vóór go-live wilt hebben. Diezelfde meetdiscipline geldt voor statistische modellen in het algemeen, en daarom betoog ik dat een [vraagvoorspelling POC-audit meer waard is dan een MAPE-score](/blog/demand-forecasting-poc-audit), om grotendeels dezelfde reden.

## Uitlegbaarheid is niet optioneel zodra je een transactie blokkeert

Een geautomatiseerde blokkade is een geautomatiseerd besluit met een direct effect op een klant, en bij een Nederlandse of EU-financiële instelling trekt dat meerdere verplichtingen tegelijk naar binnen: AVG artikel 22 en de informatieplichten rond geautomatiseerde besluitvorming, de verwachtingen van DNB en AFM over modelgovernance en beheersbaarheid, en de EU AI Act, waar kredietwaardigheid en toegang tot essentiële diensten in de hoogrisicocategorie vallen terwijl fraudedetectie op betaaltransacties zijn eigen uitzonderingen en zijn eigen analyse kent. Ik ben engineer, niet je compliance-jurist, en dat classificatiewerk hoort bij legal. Wat ik je wel kan vertellen is wat technisch waar moet zijn voordat welk antwoord dan ook verdedigbaar is.

AML explainability requirements landen aan de engineeringkant als concrete artefacten:

- **Een registratie per beslissing** met de inputfeaturevector zoals gescoord, de modelversie, de geldende drempelwaarde, de score en de toegepaste rule overrides. Maanden later reconstrueerbaar, niet alleen naar stdout gelogd. Mijn stuk over [AI audit trails in productie](/blog/ai-audit-trail-production-logging) behandelt wat een echte security review overleeft en wat niet.
- **Een reden-attributie** per blokkade, stabiel genoeg om aan zowel een klant als een analist voor te leggen. SHAP-waarden over een gradient-boosted model werken hier meestal prima; een vrije-tekst LLM-rationalisatie over de score niet, want die wordt achteraf gegenereerd en weerspiegelt het beslismechanisme niet.
- **Een bezwaarpad.** Iemand moet een blokkade kunnen beoordelen en terugdraaien, en die terugdraaiing moet als gelabelde gebeurtenis worden vastgelegd en terugvloeien in de evaluatie. Hier wijzen regelgeving en modelkwaliteit dezelfde kant op: je bezwaren zijn je schoonste false-positive labels.

Teams die uitlegbaarheid alleen op het gelukkige pad testen, lopen vast op de randgevallen. De lastige zijn de blokkades die vooral door een aggregatiefeature worden gedreven ("velocity over 30 dagen ten opzichte van het peersegment"), want die zijn moeilijk aan een klant uit te leggen zonder óf detectielogica naar fraudeurs te lekken óf iets betekenisloos te zeggen. Die spanning vraagt om een besluit vóór de launch, met legal erbij. Dezelfde structuur geldt voor elk gereguleerd geautomatiseerd besluit, wat ik voor werving heb uitgewerkt in de [POC-audit voor cv-screening](/blog/ai-recruitment-screening-poc-audit) en voor de bredere verplichtingen in de [EU AI Act-checklist voor Nederlandse softwareteams](/blog/eu-ai-act-checklist-dutch-software-teams).

## De reviewwachtrij die de demo nooit heeft gemodelleerd

Terug naar die 798 blokkades per dag. Als het beleid voorschrijft dat een mens elke blokkade beoordeelt voordat die definitief wordt, en een analist een case in zes minuten afhandelt bij een effectieve werkdag van zeven uur, heb je ruwweg 1,2 analistdag aan capaciteit nodig per dag verkeer. Dat is zo'n elf FTE-uren per dag, nog vóór vakanties, vóór de volumepiek rond Black Friday, en vóór de batch van 2.000 alerts die één card-testingcampagne in veertig minuten genereert.

Hier lopen de meeste fraude-POC's daadwerkelijk vast, en dat heeft niets met AUC te maken. Het model is een volumegenerator die gericht staat op een menselijk proces met vaste capaciteit. Een audit meet drie dingen over dat proces: het huidige en piekalertvolume bij de voorgestelde drempelwaarde, de echte afhandeltijd per alerttype (niet de schatting, maar de gemeten tijd uit de bestaande handmatige review), en het backloggedrag zodra de aankomstsnelheid de verwerkingssnelheid overstijgt. Wachtrijtheorie is hier genadeloos: zodra de bezetting boven ongeveer 85% komt, lopen wachttijden steil op, en een betaling die zes uur vasthangt is een commercieel incident, ook als hij uiteindelijk wordt goedgekeurd.

De bruikbare uitkomst is een drempelwaarde die samen met operations wordt gekozen, vaak met tiering: automatisch blokkeren boven een hoge score, step-up authenticatie in de middenband, alleen monitoren daaronder. Die triagevorm snijdt het reviewvolume routinematig met een flinke factor terug terwijl het grootste deel van de verliespreventie blijft staan, en het is een gesprek van twee uur dat vrijwel nooit plaatsvindt vóór de launch, omdat het modelteam en het fraudeoperationsteam de POC los van elkaar beoordelen.

## Wat in 90 dagen oplevert, en wat alleen live verkeer je kan vertellen

Een auditweek eindigt met een punchlist, en de volgorde telt zwaarder dan de lijst. Wat écht te repareren valt vóór go-live: temporele hervalidatie, leakage eruit, een kostengewogen drempelwaarde, de auditregistratie per beslissing, reden-attributie, getrapte triage samen met operations, driftmonitors op zowel inputfeatures als scoreverdeling, en een shadow-mode run waarin het model live verkeer scoort en niets blokkeert terwijl je zijn beslissingen vergelijkt met de huidige controles. Twee tot drie maanden engineering, parallel aan het businesswerk, en ik gebruik het [prioriteitsraamwerk op vier assen](/blog/ai-poc-audit-priority-framework) om te bepalen wat eerst gaat als de lijst langer is dan de kalender.

Wat je vóór de launch niet kunt weten: hoe snel de tegenstander zich aanpast aan jouw specifieke beslisgrens, wat je werkelijke false-negative rate is totdat disputes zijn uitgerijpt, en welk legitiem klantsegment je model stilletjes niet mag. Daar is live verkeer en eerlijke monitoring voor nodig. Shadow mode plus een gefaseerde uitrol per segment koopt je het grootste deel van die veiligheid zonder te doen alsof.

Zit je op een fraudemodel met sterke backtest-cijfers en een go-livedatum, dan is een POC Audit een sprint van één week met vaste scope: ik draai je evaluatie opnieuw onder temporele en adversariële condities, beprijs de false positives met je eigen kostencijfers, belast de reviewwachtrij met echte volumes, en lever een fixplan voor 90 dagen op dat je mee kunt nemen naar je risicocommissie. De scope staat op de [dienstenpagina](/services), en als je model dicht bij een sign-off zit, [neem dan contact op](/contact) voordat de poort opengaat in plaats van erna.
