---
title: "AI verzekeringsacceptatie audit: wat AUC je nooit vertelt"
description: "Een AI verzekeringsacceptatie audit test logging, uitlegbaarheid en menselijk toezicht, niet modelkwaliteit. Zo voorkom je een pilot die klachten niet overleeft."
published: "2026-12-26"
tags: ["AI verzekeringsacceptatie audit", "EU AI Act", "verzekeringstechnologie", "algoritmische bias", "AI governance"]
ogImage: "/images/blog/insurance-underwriting-ai-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Wat zegt jouw model eigenlijk tegen de persoon die het afwijst? Niet de score, niet de SHAP-waterfall, niet de feature importance grafiek in de notebook. De zin. Een acceptatiemodel in pilotfase met een AUC van 0,84 kan risico werkelijk goed rangschikken en tegelijk geen enkel mechanisme hebben om een 34-jarige aanvrager in Rotterdam te vertellen waarom haar premie 41% boven het basistarief uitkwam, of waarom de lening waarvoor ze dinsdag voorlopig groen licht kreeg donderdag werd geweigerd.

Het grootste deel van een week **AI verzekeringsacceptatie audit** gaat naar dat gat, niet naar de metric. De metric is meestal prima. Teams die tot een pilot komen zijn competent: ze splitsen netjes, ze controleren op leakage, ze rapporteren Gini tegen de bestaande rules engine en ze kunnen je de lift in het bovenste deciel noemen. Wat ze doorgaans niet kunnen vertellen is welke van hun 180 features een plaatsvervanger is voor etniciteit, waar het besluitrecord leeft, en wie het model mag overrulen voordat de offerte de klant bereikt.

Dus hier is een hypothetische casus die ik er doorheen gebruik, omdat die het patroon samenvat dat ik blijf tegenkomen. Een middelgrote Nederlandse verzekeraar heeft een gradient boosted model dat auto- en woonpolissen prijst, getraind op acht jaar schadehistorie, gevalideerd door twee data scientists en intern afgetekend in een slide met AUC en kalibratiecurves. Ze willen in Q1 live op 5% van het verkeer. Alles hieronder is wat een week meten met dat plan doet.

## De pilot prijsde goed. Niemand klokte de afwijzingsbrief.

Het eerste dat de moeite van het meten waard is, is niet statistisch maar procedureel: neem twintig aanvragen met realistische vorm, haal ze door de pilot, en probeer voor elk een schriftelijke uitleg te produceren die een niet-technische medewerker van de klantenservice aan de aanvrager kan voorlezen binnen de twee weken die een klachtbehandeling normaal toelaat. Noteer vervolgens hoe lang elke uitleg duurde en hoeveel er een data scientist nodig hadden.

In de hypothetische casus duren vijftien ervan minder dan een minuut (het model was het eens met de oude rules engine, dus het bestaande briefsjabloon werkt nog), drie kosten elk ongeveer een half uur, en twee zijn zonder het opnieuw draaien van de notebook helemaal niet te maken. Die laatste twee zijn het hele probleem. Dat zijn precies de gevallen waarin het model afweek van de rules engine, en dus precies de waarde die het model geacht werd toe te voegen. De pilot is het sterkst op het punt waar hij het minst uitlegbaar is.

Die asymmetrie zie je in geen enkel goodness-of-fit-getal terug. AUC meet rangschikkingskwaliteit over een populatie. Een klacht is één rij, maanden later opgevraagd, met een specifieke aanvrager eraan vast en een specifieke toezichthoudersvraag erachter. Dezelfde mismatch tussen aggregaat en individueel geval duikt op in fraudewerk, waar [een confusion matrix juist de gevallen verbergt die escalaties veroorzaken](/blog/ai-fraud-detection-poc-audit). Acceptatie heeft alleen een kortere lont, omdat het onderwerp van het besluit een klant met naam en toenaam is die voor een antwoord betaalde.

## Wat een AI verzekeringsacceptatie audit toetst en AUC nooit laat zien

De audit is een blast-radius-oefening, geen modelleeroefening. Ik probeer het model van het team niet te verslaan en hun validatie niet over te doen. Ik probeer vast te stellen wat er gebeurt op de slechtste realistische dag, en dat is in dit domein een formele klacht van een afgewezen of zwaar opgeslagen aanvrager, doorgestuurd via Kifid of binnenkomend via de AFM, met de eis het besluit uit te leggen en aan te tonen dat het niet discriminerend was.

![AI verzekeringsacceptatie audit: wat AUC je nooit vertelt](/images/blog/insurance-underwriting-ai-poc-audit/1.jpg)

Concreet dekt de week zes dingen. Of elk besluit een onveranderlijk record oplevert met modelversie, de exacte inputvector, de score, de band en de acceptatieversie die op dat moment gold. Of reason codes worden gegenereerd op inferentiemoment of achteraf gereconstrueerd (reconstructie is geen bewijs, want het model is meestal al verschoven). Of er een proxy-analyse bestaat voor beschermde kenmerken, en wat de gemeten ongelijkheid feitelijk is. Of er een menselijke reviewstap bestaat vóórdat de prijs de deur uit gaat, en wat die stap mag wijzigen. Of iemand heeft opgeschreven bij welke drempels het model als gefaald geldt. En of de technische documentatie die een Annex III-systeem vereist bestaat als iets anders dan een slidedeck.

Twee daarvan zijn in een pilot meestal aanwezig. De andere vier vrijwel nooit, omdat ze geen onderdeel zijn van het goed laten scoren van een model, en de pilot terecht op goed scoren was geoptimaliseerd. Dat is ook waarom een [POC-audit](/blog/what-is-a-poc-audit) een diagnostische week is en geen build: de output is een geprioriteerde punchlist tegen een livegangdatum, niet werkende code.

## Postcode, apparaattype en het naamveld waarvan je dacht dat je het had weggegooid

Het team in de casus deed het voor de hand liggende. Geen geslachtsveld, geen nationaliteit, geen etniciteit, geen gezondheidsdata buiten wat het product legitiem nodig heeft. Directe identifiers eruit vóór training. Dit is waar de meeste teams geloven dat de discriminatievraag beantwoord is, en precies waar een credit scoring AI audit of een acceptatieaudit de echte blootstelling vindt.

Vier features overleefden de anonimisering en dragen toch beschermde informatie:

- **Postcode op PC4- of PC6-niveau.** Het CBS publiceert inkomen en huishoudsamenstelling per postcode. Elke dataleverancier ook. Een zescijferige postcode valt in Nederland vaak samen met één straatsegment, en in de vier grote steden correleert dat sterk met migratieachtergrond. Het model heeft geen etniciteitskolom nodig als het een kaart heeft.
- **Apparaat en kanaal.** User agent, of de aanvraag mobiel om 23:00 binnenkwam, of de aanvrager iDEAL of een creditcard gebruikte. Die correleren met inkomen en leeftijd, en in een verzekeringscontext met schadegedrag om redenen die deels over risico gaan en deels over wie een creditcard heeft.
- **Het naamveld, uit de features gehaald maar niet uit de pipeline.** Ik heb voornamen zien overleven in een afgeleide feature (naamlengte, een uit de aanhef afgeleide geslachtsvlag, of een gevectoriseerd tekstveld waarvan iemand vergat dat het geconcateneerd was) en ik heb ze zien overleven omdat de trainingstabel gejoind was op een sleutel die ze meesleepte. Controleer de featurevector die daadwerkelijk het model bereikt, niet de featurelijst in de documentatie.
- **Type arbeidscontract en jaren op het huidige adres.** Beide zijn legitieme risicosignalen. Beide volgen verblijfsstatus en leeftijd ook dicht genoeg om de resulterende ongelijkheid te moeten meten in plaats van wegredeneren.

De meting zelf is ongemakkelijk en noodzakelijk: je hebt proxy's of zelfopgegeven bijzondere kenmerken nodig voor een testset, puur om uitkomsten op groepsniveau te berekenen. Dat betekent een gedocumenteerde grondslag om ze voor bias-onderzoek te verwerken en een harde muur tussen die dataset en alles wat richting productie gaat. Wat niemand je vertelt, is dat het EU-recht je hier geen harde grens geeft. Er is geen four-fifths rule om je achter te verschuilen. Indirect onderscheid onder de Algemene wet gelijke behandeling draait om de vraag of een neutraal criterium een beschermde groep benadeelt en of de verzekeraar dat objectief kan rechtvaardigen. Je kiest dus zelf je drempels voor een aanvaardbare uitkomst van een disparate impact AI model, schrijft op waarom, en zorgt dat je die redenering kunt verdedigen. Een pilot zonder vastgelegde drempel heeft geen keuze gemaakt, maar die doorgeschoven naar wie er toevallig in de kamer zit als de klacht binnenkomt. Dezelfde dynamiek speelt bij [cv-screeningpilots, waar hoge overeenstemming met menselijke beoordelaars verhult wie eruit wordt gefilterd](/blog/ai-recruitment-screening-poc-audit).

## Annex III-status arriveert zodra een echte aanvrager een andere prijs krijgt

Kredietwaardigheidsbeoordeling en risicoprijsstelling voor levens- en zorgverzekeringen staan expliciet in Annex III van de EU AI Act. Auto- en opstalprijsstelling mogelijk niet, afhankelijk van hoe het systeem is gebouwd en wat het raakt, en dat onderscheid is er een om door een jurist te laten bevestigen in plaats van te gokken. Maar in de casus hierboven moet hetzelfde platform meerdere branches gaan prijzen, en een verzekeraar die één modelfamilie over producten heen draait kan er beter van uitgaan dat de verplichtingen rond EU AI Act high-risk insurance op het geheel van toepassing zijn dan de grens intern uit te vechten.

Wat dat technisch betekent, los van hoe de discussies over de implementatietijdlijn uitpakken, is een set eisen die niet is veranderd: een risicomanagementsysteem, datagovernance met gedocumenteerde representativiteit en bias-onderzoek, technische documentatie, automatische logging over de levensduur van het systeem, transparantie die volstaat om de output te interpreteren, effectief menselijk toezicht, en aangetoonde nauwkeurigheid en robuustheid. Daarbovenop beperkt AVG artikel 22 nu al uitsluitend geautomatiseerde besluiten met rechtsgevolgen of vergelijkbaar aanmerkelijke gevolgen, en een verzekeringspremie zit ruim in dat gebied.

Niets daarvan is modelwerk. Het is engineering- en proceswerk, en het kost weken, en daarom moet het begroot worden vóórdat de livegangdatum wordt aangekondigd en niet erna. Ik heb uitgebreider beschreven [wat de verordening van Nederlandse softwareteams vraagt](/blog/eu-ai-act-checklist-dutch-software-teams); de korte versie voor acceptatie is dat logging en menselijk toezicht de twee punten zijn waarop pilots het hardst zakken.

## Een uitleg die de toezichthouder accepteert versus een uitleg van een data scientist

Een data scientist legt een besluit uit met feature-attributies: postcode droeg +0,08 bij, voertuigleeftijd +0,03, eerdere schades +0,21. Dat klopt, is nuttig voor debuggen, en is als klantgerichte uitleg vrijwel waardeloos. Het beschrijft de interne rekenkunde van het model, niet de redenering waarvoor de verzekeraar verantwoording aflegt.

De uitleg die standhoudt benoemt de factoren in de eigen omstandigheden van de aanvrager, verwoordt ze in bedrijfstaal, is maanden later reproduceerbaar uit opgeslagen data, en is consistent met het gepubliceerde acceptatiebeleid. Iets als: de opslag weerspiegelt twee schades in de afgelopen drie jaar, de diefstalklasse van het voertuig, en een adres in een gebied met hogere schadefrequentie, met de bijbehorende weging vastgelegd in acceptatiekader versie 4.2.

Daar komen vraagt om explainability AI underwriting op inferentiemoment, niet op analysemoment. Reason codes moeten bij het besluit worden gegenereerd en opgeslagen, gekoppeld aan een onderhouden catalogus van formuleringen in bedrijfstaal, en meeversioneerd met het model. Het minimumrecord waar ik teams naartoe duw ziet er zo uit:
decision_id
applicant_ref (gepseudonimiseerd, herleidbaar onder toegangscontrole)
model_id + model_version + training_data_snapshot_id
feature_vector (opgeslagen, niet herberekend)
score, band, price_impact
reason_codes[]  -> gekoppeld aan explanation_catalogue_version
policy_version
human_review: {required: bool, reviewer_id, action, rationale}
timestamp, retention_class

Als de featurevector op klachtmoment wordt herberekend in plaats van opgeslagen, is de uitleg een benadering van een besluit dat je niet meer kunt reproduceren. Hertraining, een gewijzigde bronkoppeling of een stilletjes bijgewerkte verrijkingsfeed van een derde partij breken het allemaal. Dat is een [loggingprobleem en geen modelprobleem](/blog/ai-audit-trail-production-logging), en het is goedkoop te regelen in week één en duur te retrofitten na zes maanden live besluiten.

## Waar de beoordelaar moet zitten

Menselijk toezicht is waar de meeste pilots stilletjes valsspelen. Het ontwerp op papier zegt dat een mens de output van het model beoordeelt. De implementatie zegt dat een mens in een wachtrij met besluiten kan kijken nadat die zijn verstuurd, en dat is monitoring, geen toezicht. De aanvrager heeft de prijs al.

De bruikbare vraag is smal: welke besluiten moet een mens zien voordat de offerte het pand verlaat, en wat mag die persoon daadwerkelijk doen? Een werkbare poort voor de verzekeraar uit de casus legt een verplichte pre-issue review op afwijzingen, op opslagen boven een vastgesteld percentage van het basistarief, op elk geval waarin het model verder dan een vastgestelde marge afwijkt van de rules engine, en op elke aanvrager die door de eigen onzekerheidsschatting van het model wordt gemarkeerd. Dat is in een typische portefeuille grofweg 3 tot 6% van het volume, waarmee het een bezettingsgesprek met een echt getal wordt in plaats van een governance-abstractie.

De beoordelaar heeft bovendien bevoegdheid nodig om te overrulen, een verplichte vrije-tekstmotivatie als dat gebeurt, en geen prestatie-indicator die overrulen afstraft. Een toezichtfunctie die op doorlooptijd wordt afgerekend is binnen een kwartaal een stempelmachine. En de overrulingsdata zijn het waardevolste monitoringsignaal dat je krijgt: een beoordelaar die hetzelfde patroon steeds opnieuw terugdraait vertelt je iets over het model dat geen offline eval je gaat vertellen.

Loopt jouw acceptatie- of kredietscoringpilot komend kwartaal op een echte aanvrager af, dan is een POC Audit van één week de opdracht die deze vragen beantwoordt vóór de eerste polis geprijsd wordt: proxy-analyse, besluitlogging, uitlegpipeline, reviewpoort, en een 90-dagenplan met de fixes geprioriteerd tegen jouw livegangdatum. De [servicespagina](/services) beschrijft wat die week dekt, en je kunt de pilot en de launchdatum bij me neerleggen via [contact](/contact).
