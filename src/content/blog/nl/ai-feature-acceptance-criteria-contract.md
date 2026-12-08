---
title: "Acceptatiecriteria AI-feature: waarom 'naar tevredenheid' faalt"
description: "Vage acceptatiecriteria AI-feature zorgen voor ruzie bij oplevering. Lees hoe je testbare drempels per mijlpaal schrijft, vóór ondertekening."
published: "2026-12-08"
tags: ["acceptatiecriteria", "AI-contracten", "SOW", "eval-set", "mijlpaalbetaling"]
ogImage: "/images/blog/ai-feature-acceptance-criteria-contract/cover.jpg"
primaryService: "ai-features"
---
De acceptatiecriteria-clausule in de meeste AI-build SOW's die ik toegestuurd krijg, zegt één van twee dingen: "conform de bijgevoegde specificatie" of "naar redelijke tevredenheid van Opdrachtgever". Beide zijn prima tot er een mijlpaalbetaling wordt vastgehouden, en dan beslecht geen van de twee iets. De spec zegt dat de assistent vragen "accuraat uit de kennisbank moet beantwoorden". Accuraat op welke vragen? Gemeten hoe, door wie, tegen welke baseline? Acceptatiecriteria AI-feature die op die hoogte zijn geschreven, zijn geen criteria. Het is een afspraak om later ruzie te maken.

Ik schrijf deze clausules voor elke Full Build die ik aanneem, vóór week één, en ik heb het gesprek vaak genoeg van beide kanten gehad om te weten wat het overleeft. Het patroon is altijd hetzelfde: de onenigheid gaat nooit over of de feature werkt. Het gaat over of hij goed genoeg werkt, en niemand heeft opgeschreven wat genoeg betekende toen iedereen nog vriendelijk was.

Hieronder staan de redactiefouten die ik het meest zie in AI-buildcontracten, en de clausuletekst die elke fout oplost. Ik ben engineer, geen jurist, dus behandel dit als de technische inhoud die je jurist nodig heeft, niet als juridisch advies.

## "Conform de spec" is niet testbaar, en beide partijen weten dat

Een specificatie beschrijft intentie. Acceptatiecriteria beschrijven een meting. Dat zijn twee documenten met twee taken, en ze op één hoop gooien is de kernfout.

Dit is de toets die ik op elke acceptatieregel leg: zou een competente derde partij, met alleen de repo en de clausule in handen, de check kunnen draaien en tot hetzelfde oordeel komen als ik? Als het antwoord een gesprek vereist, faalt de clausule. "Behandelt klantvragen correct" faalt. "Retourneert voor 100% van de 240 inputs in `eval-set-v1.jsonl` een gestructureerd antwoord dat matcht met het gedocumenteerde schema, zonder onafgehandelde excepties" slaagt, want de enige manier om het ermee oneens te zijn, is oneens zijn over rekenen.

"Naar redelijke tevredenheid van Opdrachtgever" is erger dan vaag, omdat het de volledige definitie van klaar overdraagt aan wie er bij de oplevering in de kamer zit. Op een goed project kost dat een week herwerk. Op een slecht project betekent het dat de laatste 30% van de fee afhangt van een stakeholder die in maand twee is aangeschoven en iets verwachtte dat nooit is gespecificeerd. Als je [specdocument](/blog/ai-feature-spec-template-vendor-quotes) solide is, mag de acceptatieclausule kort zijn, want die hoeft alleen te benoemen wat er gemeten wordt en welk getal gehaald moet worden.

## Acceptatiecriteria AI-feature zijn een redactieprobleem, geen opleverprobleem

De reden dat dit vóór ondertekening moet gebeuren, is geen juridische netheid. Het is dat het schrijven van testbare criteria het technische gesprek forceert dat anders in week vijf opduikt, wanneer de eval-set opgebouwd moet worden uit de data die toevallig bestaat en beide partijen zich al aan een datum hebben gecommitteerd.

![Acceptatiecriteria AI-feature: waarom 'naar tevredenheid' faalt](/images/blog/ai-feature-acceptance-criteria-contract/1.jpg)

Het opstellen van de clausule dwingt je om ongemakkelijke vragen vroeg te beantwoorden. Welke 200 echte inputs gebruiken we als meetlat, en bestaan die vandaag in een vorm die we kunnen gebruiken? Wie aan de klantzijde weet wat voor elk daarvan het juiste antwoord is? Welke latency verdraagt de echte gebruikersflow, in plaats van wat lekker klinkt? Wat is het kostenplafond per request voordat de business case omvalt? Elk van die vragen is goedkoop te beslechten in een contractonderhandeling en duur in een mijlpaalreview. Twee keer kwam bij het opstellen van de clausule naar boven dat de "kennisbank" van de klant uit vier SharePoint-sites bestond met tegenstrijdige versies van hetzelfde beleid, wat de scope veranderde voordat er één regel code was geschreven. Dat is de clausule die zijn werk doet.

Er is een tweede effect dat benoemd mag worden. Een leverancier die zich verzet tegen drempels per criterium, vertelt je iets. Of ze weten niet hoe ze moeten meten wat ze verkopen, of ze houden de definitie van klaar liever onderhandelbaar. Beide zijn nuttig om te weten vóór je tekent.

## Vijf soorten criteria, vijf soorten drempel

Teams schrijven alle acceptatiecriteria alsof het functionele checks zijn. Dat zijn ze niet, en elk type heeft een andere vorm van getal nodig.

- **Functioneel.** Binair en absoluut. Het endpoint bestaat, het schema valideert, de webhook vuurt, de audit log legt elke call vast. Dit zijn de enige criteria die op 100% mogen staan. Als gestructureerde output moet parsen, moet hij elke keer parsen, en dat betekent in de praktijk een validate-and-repair pad in plaats van hoop. Ik schreef eerder over [waarom structured output fouten zich zo goed verstoppen](/blog/llm-structured-output-failures-production).
- **Performance.** Percentiel, concurrency en payloadgrootte, anders betekent het niets. "Snel" is geen criterium. "p95 onder 4 seconden end-to-end bij 10 gelijktijdige sessies met een document van 30 pagina's" wel.
- **Kosten.** Unit economics bij een benoemd model en een benoemde prijsdatum. Kosten per afgehandeld gesprek, of per verwerkt document, gemeten als mediaan én p95. Pin de modelversie vast in de clausule, zodat een migratie halverwege de build een change request is en geen stille contractbreuk.
- **Kwaliteit en nauwkeurigheid.** Statistisch, gebonden aan een benoemde bevroren eval-set, met de beoordelingsmethode op papier. Nooit een kaal percentage op open verkeer, om de redenen in [het stuk over de SLA-nauwkeurigheidsclausule](/blog/ai-feature-sla-clause).
- **Security en isolatie.** Absoluut, net als functioneel, en adversarieel getest. Nul cross-tenant retrievals op de isolatie-testsuite. Prompt-injectiegevallen uit een benoemde lijst leveren een weigering en een gelogd event op, geen tool call.

Deze door elkaar halen levert clausules op die op de ene as onmogelijk zijn en op de andere zinloos. Een contract dat 100% antwoordnauwkeurigheid eist en niets zegt over kosten per request, heeft het precies omgedraaid.

## De fout: binair goed/fout op een probabilistisch systeem

De meest voorkomende slechte clausule in een AI-contract is een hard nauwkeurigheidsgetal op ongebonden input. "De assistent beantwoordt gebruikersvragen met minimaal 95% nauwkeurigheid." Niemand kan dat eerlijk ondertekenen. De populatie van toekomstige vragen is ongedefinieerd, dus de meting heeft geen noemer, en hetzelfde model met dezelfde prompt geeft twee keer achter elkaar toch geen identieke output. Dat is [niet puur een temperature-instelling](/blog/llm-non-determinism-production).

De fix bestaat uit drie delen. Bind het getal aan een bevroren artefact: een benoemde eval-set, met een vast aantal cases, gecommit in de repo, gehasht en door beide partijen geaccordeerd. Schrijf vervolgens de meetprocedure op, niet alleen de metriek, zodat faithfulness en recall een vastgelegde rubric en een vastgelegde judge hebben. En voeg een stabiliteitsvoorwaarde toe in plaats van te doen alsof determinisme bestaat: de drempel moet over drie opeenvolgende runs houden, en geen enkele run mag meer dan een genoemde marge eronder zakken. Daarmee wordt een niet-ondertekenbare belofte een begrensde, herhaalbare test. Welke metrics het benoemen waard zijn voor retrieval-systemen staat in [RAG evaluatie metrics](/blog/rag-evaluation-metrics-production).

## De fout: één acceptatiemoment aan het eind

Als de SOW één acceptatiemoment bij de eindoplevering kent, komt elke onenigheid op het slechtst mogelijke moment binnen, met de hele resterende fee en de launchdatum eraan vast. Ik heb een meningsverschil over twee punten retrieval-kwaliteit een build drie weken zien bevriezen, simpelweg omdat het verknoopt zat met de eindbetaling.

Acceptatie per mijlpaal, met betaling aan elke mijlpaal gekoppeld, houdt disputen klein en lokaal. Mijlpaal 2 dekt de ingestion-pipeline en de isolatietests. Mijlpaal 3 dekt retrieval-kwaliteit tegen de eval-set. Mijlpaal 4 dekt latency en kosten onder load. Elk heeft eigen voorwaarden en een eigen sign-off, en een gefaalde voorwaarde blokkeert één betaling in plaats van het project. De mijlpaalvorm die werkt, staat in [waarom mijlpaal-SOW's beter werken dan kalenderplanningen](/blog/ai-feature-build-milestones-payment).

Eén clausule om hier toe te voegen: non-regressie. Een criterium dat bij mijlpaal 3 is geaccepteerd, moet bij de eindacceptatie nog steeds houden, geverifieerd door dezelfde eval opnieuw te draaien. Zonder dat worden vroege poortjes theater.

## De fout: niemand is benoemd als ondertekenaar, en niets als meetlat

Twee lege plekken laten meer mijlpaal sign-offs stranden dan welk drempelgeschil ook. De clausule benoemt geen persoon, en benoemt geen eval-set.

Noem een mens en een rol, niet "Opdrachtgever". Noem een plaatsvervanger. Geef een reviewtermijn in werkdagen, met een regel voor stilzwijgende acceptatie: komt er binnen de termijn geen schriftelijke afwijzing die een specifieke gefaalde voorwaarde noemt, dan is de mijlpaal geaccepteerd. Zonder dat wordt stilte een onbepaalde blokkade op je factuur, en begint de leverancier reserve in de prijs van de volgende fase te bouwen.

De eval-set verdient dezelfde behandeling. Wie bouwt hem, wie keurt hem goed, waar staat hij, en wat gebeurt er als de klant in week vier dertig nieuwe cases wil toevoegen. Mijn standaard: de klant levert echte inputs en de juiste antwoorden, ik bouw daar de harness om, beide partijen tekenen de bevroren versie vóór de mijlpaal waar hij over gaat, en toevoegingen na het bevriezen zijn een change request. Dat laatste klinkt bureaucratisch tot de eerste keer dat een sign-off vastloopt omdat iemand vragen heeft toegevoegd die het systeem nooit hoorde te kunnen beantwoorden.

## "Naar tevredenheid" herschrijven naar iets handhaafbaars

Dit is het voor, qua vorm overgenomen uit clausules die me daadwerkelijk zijn toegestuurd:

> *Acceptatie: Leverancier levert de AI-assistent conform de bijgevoegde specificatie. Acceptatie vindt plaats zodra Opdrachtgever bevestigt dat het op te leveren werk naar redelijke tevredenheid van Opdrachtgever functioneert.*

En het na, voor één mijlpaal van een document-antwoordbuild. De getallen zijn illustratief, geen benchmark; de jouwe komen uit je eigen flow en business case.
Acceptatie mijlpaal 3: retrieval- en antwoordkwaliteit

Eval-set: eval-set-v2.jsonl, 180 vraag/antwoord-paren aangeleverd
door Opdrachtgever uit eigen supporthistorie, bevroren en
schriftelijk geaccordeerd door beide partijen op <datum>, opgeslagen
op <repo-pad> (sha256 <hash>). Wijzigingen na het bevriezen vereisen
schriftelijke instemming en lopen als change request.

Meting: `make eval` op de staging-deployment, op de commit die voor
deze mijlpaal is getagd, drie keer achtereen gedraaid.
Beoordelingsrubric op /docs/eval-rubric.md.

Acceptatievoorwaarden (alle moeten gelden in elk van de drie runs):
  - Answer faithfulness >= 0,90, geen enkele run onder 0,87
  - Retrieval recall@5 >= 0,85
  - Nul antwoorden die een document buiten de vragende tenant citeren
  - Nul onparseerbare responses over alle 180 cases
  - p95 end-to-end latency <= 4,0s bij 10 gelijktijdige sessies
  - Mediane kosten <= EUR 0,04 per beantwoorde vraag, bij model
    <model-id> en de listprijs geldend op <datum>

Sign-off: <naam>, <rol>. Plaatsvervanger: <naam>.
Reviewtermijn: 5 werkdagen vanaf schriftelijke melding van
Leverancier dat de build op staging staat en het eval-rapport is
bijgevoegd. Blijft een schriftelijke afwijzing met een specifieke
gefaalde voorwaarde binnen die termijn uit, dan is de mijlpaal
geaccepteerd.

Herstel: 10 werkdagen per gefaalde voorwaarde, daarna opnieuw
draaien. Al geslaagde voorwaarden worden niet heropend, tenzij het
herstel het codepad raakte dat zij dekken.

Modelwijziging: wordt <model-id> tijdens de build uitgefaseerd of
materieel gewijzigd door de provider, dan worden de drempels in
onderling schriftelijk overleg opnieuw gebaseerd vóór de volgende
mijlpaal.

Dat is langer dan het origineel, en die lengte is het punt. Elke regel haalt één discussie weg. Het engineeringwerk verandert niet door deze clausule, maar de laatste twee weken van het project veranderen volledig, omdat de oplevering een rapport wordt in plaats van een onderhandeling. Wat in die oplevering hoort, staat in [de checklist voor acceptatiecriteria bij oplevering](/blog/ai-feature-definition-of-done).

## Vragen die ik over deze clausule krijg

**Wat is de acceptatiecriteria betekenis in een AI-buildcontract precies?**
Het zijn de specifieke, meetbare voorwaarden waaraan een oplevering moet voldoen voordat hij contractueel is geaccepteerd en de bijbehorende betaling verschuldigd is. In een conventionele software-SOW zijn dat vooral functionele checks. In een AI-build moeten ze ook statistische kwaliteit, latency, kosten per eenheid werk en isolatie dekken, want dat zijn de assen waarop een werkende demo en een leverbare feature verschillen.

**Kun je überhaupt een nauwkeurigheidspercentage in het contract zetten?**
Ja, maar alleen gebonden aan een bevroren, benoemde eval-set met een opgeschreven beoordelingsmethode en een stabiliteitsmarge over herhaalde runs. Een kaal percentage over ongebonden productieverkeer is onmeetbaar en niet te ondertekenen. Het percentage betekent precies zoveel als de noemer vastligt.

**Wie zou de eval-set moeten bezitten, de klant of de leverancier?**
De klant bezit de inputs en de ground truth, want alleen die weet hoe een correct antwoord in dat domein eruitziet. De leverancier bezit de harness die het draait. Levert de leverancier zowel de vragen als de antwoorden, dan meet de acceptatietest de aannames van de leverancier in plaats van de businesseis.

**Wat als de modelprovider het model tijdens de build verandert?**
Daarom benoemt de clausule een modelversie en een prijsdatum, met een mechanisme om opnieuw te baselinen. Wijzigingen aan providerzijde zijn reëel en ze verschuiven je getallen, dus het contract moet ze behandelen als trigger om drempels te heronderhandelen, niet als contractbreuk van een van de partijen.

**Gelden deze criteria ook na de launch?**
Niet automatisch. Acceptatiecriteria regelen de oplevering. Gedrag daarna hoort in een aparte serviceclausule met een eigen meetvenster en eigen remedies, en dat is een andere redactie-oefening met andere getallen.

Een Full Build loopt zes tot twaalf weken, mijlpaal voor mijlpaal, en de acceptatieclausule van elke mijlpaal krijgt eigen drempels, een eigen benoemde eval-set en een eigen benoemde ondertekenaar vóór ondertekening van het contract, niet geïmproviseerd in de opleververgadering. Heb je een concept-SOW in handen met "naar redelijke tevredenheid van opdrachtgever" erin, dan is die regel deze week het repareren waard: bekijk wat een [full build traject](/services) dekt, of stuur me de clausule via de [contactpagina](/contact) en ik vertel je welke delen ervan meetbaar zijn.
