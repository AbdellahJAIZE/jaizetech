---
title: "Tweede AI-feature bouwen: waarom de helft korting een mythe is"
description: "Bij het tweede AI-feature bouwen wordt vaak gerekend op halve kosten door hergebruik. Deze analyse laat zien waarom dat zelden klopt en wat écht op nul terugvalt."
published: "2026-12-26"
tags: ["AI-feature bouwen", "AI infrastructuur", "LLM development", "softwarescope", "SaaS"]
ogImage: "/images/blog/second-ai-feature-build-cost/cover.jpg"
primaryService: "ai-features"
---
Infrastructuur hergebruiken is echt. Alleen zat daar bijna nooit de tijd.

De claim komt elke keer in vrijwel identieke bewoording binnen zodra een bedrijf terugkomt voor ronde twee: we hebben de eval-harness al, de monitoring, de deploy-pipeline, dus deze zou op ongeveer de helft moeten uitkomen. Soms komt hij van de leverancier die de eerste feature bouwde en het vervolgwerk wil. Soms van de CTO zelf, die de eigen repo doorleest en optelt wat er al staat. Hoe dan ook krijgt het **tweede AI-feature bouwen** een getal opgeplakt voordat iemand heeft gekeken waar de eerste build zijn tijd daadwerkelijk aan kwijt was, en de statement of work gaat de deur uit tegen dat getal.

Ik heb genoeg vervolgbuilds gescopet om te zeggen dat die halvering vrijwel nooit standhoudt. Niet omdat leveranciers padden, en niet omdat de tweede feature stiekem moeilijker is. Het komt doordat de herbruikbare onderdelen en de dure onderdelen twee verschillende verzamelingen zijn met nauwelijks overlap. Hieronder staat een uitgewerkte vergelijking voor één hypothetisch bedrijf, van het soort dat ik vaak genoeg zie om de vorm te herkennen: een Nederlandse logistieke SaaS met zo'n 200 zakelijke klanten, die negen maanden geleden een AI-supportassistent live zette en nu automatische extractie wil van binnenkomende transportopdrachten uit e-mail en PDF.

## Waar het getal "de helft" vandaan komt

Niemand verzint die halvering uit het niets. Hij wordt afgeleid uit een reële inventarisatie. Feature één liet een eval-runner achter die aan CI hangt, een prompt store met versiebeheer, tokenkostendashboards uitgesplitst per endpoint, gestructureerde request-logging met trace-ID's, een staging-omgeving die productie spiegelt, een auth-laag die al weet bij welke klant een request hoort, en een providerclient met retries en timeouts die over een paar maanden echt verkeer zijn bijgeslepen.

Dat is een serieuze lijst. Dat allemaal vanaf nul bouwen is misschien drie weken senior engineering, en drie weken is niet niks. De fout zit in het behandelen van die drie weken alsof het de helft was van de tien die de eerste build kostte. Dat waren ze niet. Het was het deel van de eerste build dat het snelst ging, omdat dat werk goed begrepen is, fatsoenlijke libraries onder zich heeft en geen onbekenden bevat. De weken die pijn deden gingen ergens totaal anders heen, en de vervolgofferte zegt daar meestal niets over.

## Tweede AI-feature bouwen: wat je werkelijk erft

Begin bij de eerlijke kant van het grootboek, want AI infrastructure reuse levert wel degelijk op. Voor de extractiefeature kan ons hypothetische team echt overslaan: de providerclient met zijn retry- en timeoutgedrag, request- en responselogging met correlatie-ID's, kostentoerekening per klant, de secrets- en omgevingsinrichting, de CI-job die evals draait bij elke promptwijziging, het alerting-kanaal en de piketregeling, en het grootste deel van het deploy-pad. Daarnaast erven ze iets minder tastbaars maar wel echts: een team dat al één keer ruzie heeft gemaakt over streaming, caching en rate limits en weet waar dat uitkwam.

![Tweede AI-feature bouwen: waarom de helft korting een mythe is](/images/blog/second-ai-feature-build-cost/1.jpg)

Er is een tweede categorie die half overdraagt en structureel te hoog wordt geteld. De eval-*harness* gaat mee; de eval-*set* niet. Het prompt-*versiebeheer* gaat mee; de prompt niet. De monitoring-*stack* gaat mee; waar je op monitort niet, want "assistent gaf een verkeerd beleidsantwoord" en "extractie zette de verkeerde ophaaldatum in een zendingsrecord" zijn niet met dezelfde checks te detecteren. Laat iemand die je een hergebruiklijst voorlegt elke regel splitsen in infrastructuur en inhoud. De infrastructuurregel is meestal dagen. De inhoudsregel is meestal weken. Het is dezelfde boekhoudfout als bij [het verplaatsen van een POC naar een volledige build](/blog/poc-to-full-build-code-reuse), waar het aantal bestanden dat overleeft geruststellend oogt en het aantal bespaarde uren dat niet is.

Eén kanttekening bij dat geërfde leidingwerk: het is afgestemd op het verkeerspatroon van feature één. Een supportassistent is burstig, laag in volume, latency-gevoelig en conversationeel. Batchextractie over de ochtendpost is hoog in volume, latency-tolerant en piekt op een compleet andere manier. Het retrybeleid dat een chatwidget beschermt, ramt vrolijk tegen een rate limit aan zodra er om 07:30 vierhonderd documenten binnenkomen. Ik heb eerder geschreven over [rate limits en capaciteitsplanning vóór de launchweek](/blog/llm-api-rate-limits-production), en juist bij de vervolgbuild bijt dat, omdat iedereen aanneemt dat de capaciteitsvraag al beslecht was.

## De onderdelen die op nul terugvallen

Hier gingen de tien weken van de eerste build werkelijk heen, en hier is waarom niets daarvan overdraagt.

**De eval-set.** De eval-set van de assistent bestaat uit een paar honderd supportvragen met beoordeelde referentieantwoorden, opgebouwd door echte tickets te trekken, met de supportlead te discussiëren over wat "correct" betekent, en opnieuw te beginnen toen de eerste versie bleek te belonen voor breedsprakigheid. De extractiefeature heeft een volledig nieuwe set nodig: echte transportopdrachten, in de formaten die klanten daadwerkelijk sturen, met veldniveau-ground truth geannoteerd door iemand die weet dat een ontbrekend referentienummer erger is dan een half verkeerd geparseerd adres. Eval set reuse tussen features is vrijwel nul, en dat annotatiewerk is de meest onderschatte regel in elke vervolgscope. Het is ook de regel die klanten het liefst zelf doen en waar ze het vaakst op vastlopen.

**De prompt en het outputcontract.** De prompt van feature één is afgesteld op een conversationele toon, een weigeringsbeleid en een citatieformaat. Feature twee heeft een strikt schema nodig, een confidence-signaal per veld, en vastgelegd gedrag voor een document dat een scheef ingescande fax blijkt te zijn. Dat is nieuw ontwerp, nieuwe faalanalyse en nieuwe iteratierondes. De [gestructureerde-outputfouten waar niemand een dashboard voor heeft](/blog/llm-structured-output-failures-production) zijn een feature-twee-probleem dat feature één nooit hoefde op te lossen.

**Het retrieval-ontwerp.** Heeft feature twee überhaupt retrieval nodig, dan zijn chunking, metadatafilters en ranking een verse set beslissingen die voortkomen uit dít documentcorpus. De indexeringsstrategie van feature één hergebruiken omdat hij er nu eenmaal staat, is hoe je eindigt met een vector store die is afgesteld op helpcenter-artikelen en nu vrachtcontracten van veertien pagina's moet bedienen.

**De domeinspecifieke faalmodi.** Elke AI-feature heeft een lijst manieren waarop hij misgaat die alleen zijn eigen domein voortbrengt. Bij de assistent was dat toondrift en over-refusal. Bij extractie is het stille veldsubstitutie, confidence die niet correleert met juistheid, en de staart van klanten die drie opdrachten in één PDF sturen. Die lijst vinden is empirisch werk. Je kunt hem niet erven, en de eerlijke versie van een [volledige build-scope](/blog/full-ai-feature-build-scope-cost) prijst het vinden, niet alleen het repareren.

## Gedeelde stack, gedeelde blast radius

Dit is de kostenpost die in geen enkele offerte staat die ik ooit heb gelezen. Zodra feature twee op de model router, prompt store en monitoring van feature één draait, heb je geen twee onafhankelijke features meer. Je hebt één gekoppeld systeem met twee gebruikersvlakken.
providerclient  -> assistent  (live, klantgericht)
                -> extractie  (live, schrijft naar zendingsrecords)
prompt store    -> gedeelde templates, gedeelde deploy
model router    -> één tierwijziging raakt beide paden
eval CI-gate    -> één rode suite blokkeert beide releases

Concreet: een modeldeprecatie dwingt nu twee migraties in één venster af in plaats van één. Een gedeelde system-prompt-template die je voor extractie aanpast, verandert ongemerkt het gedrag van de assistent. Een routerwijziging die de goedkope tier een trapje omhoog zet, verbetert de extractienauwkeurigheid en voegt 600ms toe aan de chat. En een rode eval-suite op de ene feature blokkeert de deploy-pipeline voor allebei, wat prima is tot de week dat iemand een hotfix nodig heeft. Niets hiervan maakt gedeelde infrastructuur verkeerd. Het maakt het een engineeringverplichting: regressiedekking die bij elke gedeelde wijziging de suites van beide features draait, en een expliciete eigenaar voor de gedeelde laag. Begroot daar een week voor, en zet hem in de SOW in plaats van hem te ontdekken tijdens de eerste [modelmigratie](/blog/llm-model-migration-canary-test).

## Twee features, naast elkaar geprijsd

Hetzelfde team, hetzelfde bedrijf, één senior engineer met productondersteuning. Dit zijn de vormen die ik in een AI feature scope estimate voor dit hypothetische geval zou zetten, geen benchmarks.

Feature één, de supportassistent, ruwweg tien weken: infrastructuur en leidingwerk 3, opbouw eval-set en ground truth 2, prompt- en retrieval-iteratie 2,5, UI en escalatiepad 1,5, hardening en launch 1.

Feature twee, de extractiefeature, ruwweg zeven: infrastructuur 0,5 (configureren, niet bouwen), eval-set en annotatie op veldniveau 2,5 (groter dan bij feature één, omdat waarheid op veldniveau fijnmaziger is dan op antwoordniveau), prompt- en schema-iteratie 2, integratie met het zendingsrecord en zijn write-pad 1, regressiewerk op de gedeelde laag 1.

Zeven tegen tien is een echte besparing en die neem je graag mee. Het is geen vijf. En merk op dat de enige regel die inzakt precies de regel is waar iedereen naar wijst, terwijl de eval-regel omhoog ging, omdat documentextractie meer geannoteerde voorbeelden nodig heeft dan een supportassistent. Wie vijf offreert, heeft het infrastructuurverschil geprijsd en stilzwijgend aangenomen dat de rest gratis is.

## De vraag die het antwoord geeft

Vraag welk percentage van de offerte eval- en ground-truth-werk is, en wie dat doet. Een vervolgofferte die eval onder de 15% van de totale inspanning zet, heeft óf de harness van feature één gekopieerd en de klus afgevinkt, óf is van plan het annotatiewerk in week drie bij jou neer te leggen zonder dat te melden. Dat ene getal vertelt je meer over de vraag of feature twee werkelijk kleiner is dan welke hergebruiklijst dan ook. Is het antwoord geloofwaardig en wordt de eval-set vers opgebouwd, dan ligt de halvering misschien dichterbij dan ik hierboven suggereerde. Is het antwoord vaag, dan is de AI feature build cost die je tekende niet degene die je gaat betalen.

Een Full Build bij Jaize Tech loopt zes tot twaalf weken met één senior engineer die de feature van begin tot eind bezit, en bij een vervolgtraject begint dat met auditen wat de stack van de eerste build je werkelijk oplevert versus wat op nul terugvalt, zodat de scope het echte verschil weerspiegelt in plaats van een aangenomen verschil. Je kunt lezen hoe de [trajecten zijn opgebouwd](/services), of stuur me de twee featurebeschrijvingen plus repo-toegang tot de eerste build en ik vertel je waar de weken heen gaan: [neem contact op](/contact).
