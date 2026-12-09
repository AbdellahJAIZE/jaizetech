---
title: "Documentextractie POC audit: waarom 98% niets bewijst"
description: "Een documentextractie POC audit test je pipeline tegen echte, vuile documenten in plaats van een schone demoset en legt zo de echte risico's bloot."
published: "2026-12-09"
tags: ["documentextractie", "POC audit", "OCR", "AI compliance", "crediteurenadministratie"]
ogImage: "/images/blog/document-extraction-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Nee. Een nauwkeurigheid van 98% op een testbatch die je zelf hebt samengesteld, is bewijs dat je pipeline werkt op documenten die je al begreep. Het zegt vrijwel niets over wat er gebeurt als diezelfde pipeline een gescande creditnota tegenkomt van een leverancier die het btw-nummer in de voettekst zet, een factuur van twee pagina's waarbij de regels op pagina twee staan, of een PDF die eigenlijk een foto van een beeldscherm is. Dat gat tussen nauwkeurigheid-op-papier en nauwkeurigheid-op-jouw-documenten is precies de reden dat een documentextractie POC audit een eigen categorie is, los van "het model doet het goed, zet het live".

Deze pilotvorm zie ik vaker dan welke andere ook bij Nederlandse finance- en operationsteams: OCR aan de voorkant, een LLM die de velden extraheert, een nette JSON-schema aan de achterkant, en een demo die goed valt in een stuurgroep. Dan vraagt iemand wat het kost om 10.000 documenten per maand te verwerken en of de crediteurenadministratie de output nog moet nakijken, en wordt het stil.

Hieronder staan de vragen die een koper hoort te stellen voordat hij een auditor inhuurt, een leverancierscontract tekent of nog een kwartaal budget vastlegt. Elke vraag is te beantwoorden. Een paar kun je deze week zelf beantwoorden.

## Is 98% op je eigen testset bewijs van iets?

Van iets smals: de pipeline kan om met de documenttypes in die set. Het probleem is bijna nooit het getal zelf, het is dat niemand opschreef wat er gemeten is.

Drie vragen slopen de meeste gerapporteerde cijfers over invoice extraction accuracy:

- **Nauwkeurigheid van wát?** Veldniveau-nauwkeurigheid over twaalf velden waarvan acht makkelijk zijn (factuurnummer, datum, totaal) gemiddelt juist de velden weg die tellen. Als het IBAN 99% van de tijd klopt en de regelspecificatie 71%, dan verbergt een gemengde 94% precies de fout waar geld door wegloopt.
- **Gemeten tegen welke ground truth?** Als dezelfde persoon die de prompt tunede ook de verwachte waarden intypte, heb je overeenstemming met één lezer gemeten, niet juistheid. Laat een steekproef dubbel invoeren. Het meningsverschil tussen twee mensen op je eigen documenten is het eerlijke plafond voor elk model.
- **Welke documenten zijn weggelaten?** Vrijwel elke demoset die ik heb bekeken liet stilletjes de handgeschreven aantekeningen vallen, de scans van faxkwaliteit, die ene leverancier die Excel naar PDF print. Dat zijn geen edge cases. In crediteurenbeheer zijn ze een voorspelbaar deel van het maandvolume.

De bruikbare versie van het getal is nauwkeurigheid per veld per documenttype, met daarbij hoeveel documenten in elk type vielen. Die uitsplitsing is meestal het eerste dat ik in een auditweek opbouw, en ze verschuift "98%" routinematig naar iets als "97% op de vier schoonste types, die 60% van het volume zijn, en ongemeten op de rest".

## Wat breekt er tussen twintig schone PDF's en tienduizend echte?

Volume verslechtert het model niet. Volume onthult de documentpopulatie die je nooit hebt bemonsterd, en het legt alles bloot wat rond het model nooit gebouwd is.

![Documentextractie POC audit: waarom 98% niets bewijst](/images/blog/document-extraction-poc-audit/1.jpg)

De fouten die ik vind, komen vaak genoeg terug om op te sommen.

**De lange staart aan layouts.** Een pilot gebouwd op je top vijf leveranciers erft vijf layouts. Echte inkoopmailboxen hebben er honderden, met een power-law verdeling: de top twintig leveranciers is het grootste deel van het volume, en in de resterende staart concentreert zich het handwerk. De extractiekwaliteit op die staart is doorgaans 15 tot 25 punten slechter, en niemand heeft het gemeten omdat de staart niet in de steekproef zat.

**Bestanden met meerdere pagina's en meerdere documenten.** Eén PDF met een factuur plus een pakbon plus een getekende afleverbon. De demo ging uit van één document per bestand. Productiemailboxen niet. Documenten splitsen en classificeren vóór de extractie is een aparte stap met een eigen foutpercentage, en als die stap ontbreekt, haalt de LLM vrolijk het referentienummer van de afleverbon op als factuurnummer.

**Variatie in OCR-kwaliteit.** Dit deel wordt overgeslagen omdat de OCR-stap "werkt". Gedraaide scans, faxen van 150 DPI, pagina's waar de tabelranden ontbreken zodat de kolomuitlijning instort. Als je pipeline geen OCR-confidence per pagina vastlegt en geen sanity check op het aantal tekens doet, kun je "het model zat ernaast" niet onderscheiden van "het model heeft de tekst nooit gezien". Ik heb pipelines gehad waar een derde van de echte fouten volledig stroomopwaarts van de LLM zat.

**Kosten en latency op een volume dat niemand gemodelleerd heeft.** Van elke pagina van elk document een volledige afbeelding naar een vision-model sturen geeft een heel andere maandrekening dan extraheren uit schone tekst. Heb je nog niet gelezen [wat een productie-LLM-feature echt kost](/blog/cost-of-production-llm-2026), doe dat dan voor het budgetgesprek, want documentpipelines zijn de ene workload waarbij kosten per document makkelijk te berekenen zijn en net zo makkelijk 5x verkeerd worden ingeschat.

**Idempotentie bij herverwerking.** Documenten worden opnieuw ingediend. Leveranciers sturen opnieuw. Als herverwerking een tweede extractierecord aanmaakt dat in een goedkeuringsflow kan belanden, heb je een pad naar dubbele betalingen gebouwd. Dat is een datamodelvraag, geen modelvraag.

## Wie beoordeelt de extracties die het model onzeker noemt, en op welk ritme?

Deze vraag doodt meer extractiepilots dan nauwkeurigheid, en hij staat vrijwel nooit in de leveranciersdeck.

Elke eerlijke pipeline produceert drie bakken: automatisch geaccepteerd, beoordeling nodig, afgekeurd. Het ontwerpwerk zit in het kiezen van de drempels en daarna het bezetten van de middelste bak. Extraction review queue design betekent dat je dit soort dingen beantwoordt:

- Op welk confidence-signaal zet je eigenlijk een drempel? Token-logprobs uit een LLM zijn geen gekalibreerde confidence voor een veldwaarde. Beter verdedigbare signalen: kruisvalidatie tussen velden (tellen de regels op tot het vermelde totaal?), opzoeken in masterdata (hoort dit IBAN bij dit leveranciersrecord?), en overeenstemming tussen twee extractiemethodes op hetzelfde veld.
- Welk percentage van het volume komt bij jouw drempel in de reviewwachtrij, en hoe lang duurt één beoordeling? Als 12% van 10.000 maandelijkse documenten een menselijke blik van 90 seconden nodig heeft, is dat 30 uur per maand. Iemand moet die uren bezitten. Die persoon vóór livegang benoemen is goedkoper dan hem in week drie ontdekken.
- Wat gebeurt er met een document dat in de wachtrij staat als vrijdag de betaalrun begint? Reviewwachtrijen hebben een SLA en een escalatie nodig, anders worden ze een achterstand die teams op een dag omzeilen door in bulk goed te keuren. Ik heb een goed gebouwde pipeline zo binnen een maand zien neutraliseren.
- Komt de correctie ergens terecht? Als een reviewer een veld corrigeert en die correctie nooit een evalset of een leverancierspecifieke regel bereikt, betaal je eeuwig voor dezelfde fout.

Een pipeline met 93% nauwkeurigheid en een werkende, bezette, gemonitorde reviewwachtrij gaat live. Een pipeline met 97% nauwkeurigheid en geen antwoord op "wie checkt de rest" niet, en dat is terecht.

## Wat een documentextractie POC audit echt meet

Het eerlijke korte antwoord: de dingen hierboven, in die volgorde, tegen jouw documenten in plaats van tegen de demoset. Een week [POC-audit](/blog/what-is-a-poc-audit) op een extractiepipeline ziet er ongeveer zo uit.

**Een echte documentmix, door jou aangeleverd.** Ik vraag om een gestratificeerde steekproef uit het werkelijke productievolume, inclusief de lelijke exemplaren. Meestal 200 tot 500 documenten, bemonsterd naar de echte typeverdeling en niet naar de makkelijke. Dit is de input met de hoogste waarde, en precies de input die kopers onderschatten.

**Een gemeten herrun, geen code review.** De bestaande pipeline draait over die steekproef. De output gaat voor een subset tegen dubbel ingevoerde ground truth. Het resultaat is nauwkeurigheid per veld per documenttype, met de faalgevallen gegroepeerd naar oorzaak: OCR-fout, splitsingsfout, schemafout, echte extractiefout, ambigu brondocument.

**Kosten en latency per document op doelvolume.** Gemeten, met de verdeling van paginatellingen en image tokens uit de echte steekproef, niet een schatting op basis van het gemiddelde geval. Gemiddelde kosten per document liegen op dezelfde manier als [gemiddelde kosten per verzoek liegen](/blog/llm-cost-attribution-per-customer): in de staart van documenten van veertig pagina's zit de rekening.

**Het rekenwerk achter de reviewwachtrij.** Drempelopties, volume naar review bij elke optie, geschatte minuten per beoordeling, de FTE-consequentie. Dit is vaak de bevinding die de business case verschuift, in beide richtingen.

**De review van de dataverwerking.** Waar documenten heen gaan, wie ze verwerkt, wat de bewaartermijn is. Daarover hieronder meer.

**Een 90-dagenplan met de fixes op prioriteit.** Niet een lijst van alles wat imperfect is. Een punchlist geordend naar wat livegang blokkeert versus wat tot maand drie kan wachten.

Wat het niet doet: de fixes bouwen. Een week is een meting plus een plan, en dat is exact wat je nodig hebt voordat je je aan een build of een leverancier vastlegt.

## Welke compliancevragen heeft niemand over deze documenten gesteld?

Facturen en contracten zijn geen neutrale testdata. Ze bevatten bankgegevens van leveranciers, namen van medewerkers, soms BSN-nummers in HR-documenten, soms gezondheidsinformatie in schadedossiers. Document AI compliance in Nederland hangt aan een paar specifieke punten die zelden in een pilotplan opduiken.

Vraag waar de documenten verwerkt worden en onder welke overeenkomst. Draaide de pilot op een in de VS gehoste model-API via een persoonlijk account, dan is er geen verwerkersovereenkomst die dat dekt, en loopt de pilot al maanden buiten je eigen AVG-positie. De praktische uitleg daarvan staat in [mag je bedrijfsdata naar een modelaanbieder sturen](/blog/company-data-openai-gdpr-netherlands), en bij documentpipelines hangt het antwoord minder af van de modelleverancier dan van bewaartermijnen: slaat de aanbieder het document op, hoe lang, en is training erop contractueel uitgesloten.

Dan de vragen die specifiek over documenten gaan en niet over LLM's in het algemeen:

- **Bewaring van de tussenproducten.** OCR-tekst, pagina-afbeeldingen, prompt payloads, modelresponses. Dat zijn kopieën van het brondocument, en ze belanden vaak in logs, object storage en een observability-tool met drie verschillende bewaarbeleiden, geen daarvan bewust gekozen.
- **Wie een document in de reviewwachtrij kan zien.** Een reviewer die een factuurtotaal corrigeert, ziet doorgaans de hele pagina. Zit er iets gevoeligs in je documentmix, dan is de wachtrij een access-control-oppervlak.
- **Audit trail voor financiële vastlegging.** De Nederlandse administratieplicht betekent dat de geëxtraheerde waarden die je grootboek voeden een traceerbare herkomst nodig hebben, terug naar het brondocument en naar degene die een gecorrigeerde waarde goedkeurde. Die herkomst er na zes maanden verwerking in bouwen is pijnlijk.
- **Of de use case hoog-risico is onder de EU AI Act.** De meeste factuurextractie is dat niet. Documentextractie in een sollicitatie- of kredietwaardigheidsflow kan dat wel zijn. Het is een classificatievraag van tien minuten met een heel ander antwoord, afhankelijk van waar het document over beslist.

## Wat in week één gaat, en wat wacht

De prioriteitsorde waar ik bij extractiepipelines steeds op uitkom, en zelden de orde die het team verwachtte.

**Week één krijgt het meetharnas.** Een vaste evaluatieset uit je echte documentmix, scoring per veld, en een manier om die opnieuw te draaien bij elke prompt- of modelwijziging. Zonder dat is elke latere fix een gok. Dit is ook het onderdeel dat teams overslaan en in maand vier opnieuw bouwen, na een stille regressie.

**Week één krijgt de OCR- en splitsingslaag gestabiliseerd**, als de faalanalyse die kant op wijst. De extractieprompt verbeteren terwijl een derde van de pagina's als onleesbare tekst binnenkomt, is verspilde moeite.

**Week twee of drie krijgt de reviewwachtrij en haar drempels**, want de wachtrij hangt af van confidence-signalen, die afhangen van validatieregels, die afhangen van kennis over de faalmodi.

**Wat wacht:** fine-tuning, leverancierspecifieke templates voor de lange staart, en alles wat kosten optimaliseert voordat nauwkeurigheid gemeten is. Een documentmodel fine-tunen is een redelijke zet in maand drie, zodra je een gelabeld corpus uit de reviewwachtrij hebt. Het in week één doen betekent met de hand labelen wat reviewers gratis zouden hebben gelabeld.

## Wat je team zelf kan checken voordat je iemand betaalt

Vier dingen, en alle vier zijn in een paar dagen te doen met mensen die je al in dienst hebt.

Trek 300 documenten willekeurig uit het echte volume van afgelopen kwartaal, geen gecureerde set, en laat de bestaande pipeline eroverheen lopen. Tel de fouten zelf per type. Deze ene oefening beantwoordt meer dan de meeste leveranciersevaluaties.

Laat tien documenten dubbel invoeren. Twee mensen, onafhankelijk, in het schema. Meet hun verschil. Dat is je realistische nauwkeurigheidsplafond.

Reken de reviewlast uit bij twee drempels en vraag de ops-lead of die uren er zijn. Is het antwoord nee, dan heb je een bezettingsbeslissing, geen technologiebeslissing.

Noteer elke plek waar nu een kopie van een document staat: mailbox, object storage, OCR-cache, promptlogs, monitoringtool, review-UI. Zet de bewaartermijn ernaast. De gaten vallen meteen op.

[De zelfaudit met 15 checks](/blog/ai-poc-self-audit-checklist) dekt de algemene versie hiervan, en de bouwpatronen achter OCR plus LLM-extractie staan in [mijn document intelligence-stuk](/blog/document-intelligence-ocr-llm-extraction) als je de architectuurkant wil in plaats van de auditkant.

Heb je die vier checks gedaan en is het beeld nog steeds onduidelijk, of spreken de cijfers tegen wat een leverancier je vertelt, dan is dat het punt waarop een POC Audit van één week zich terugbetaalt: je echte documentmix end-to-end gemeten, de reviewwachtrij doorgerekend, de gaten in de dataverwerking benoemd, en een 90-dagenplan dat zegt wat als eerste gefixt wordt. De scope staat op de [servicespagina](/services), en wil je bespreken of je pilot op dat punt staat, dan [neem je contact op](/contact).
